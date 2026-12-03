# 05. 主机侧商用 RoCEv2 网卡与 OS 软件栈复用指南

> **摘要**：GigE Vision 3.0 的一大工程红利是**主机侧（Stream Receiver）无需任何定制网卡或私有内核滤包驱动**——直接复用标准商用 RoCEv2 RNIC 和操作系统标准 RDMA 软件栈（Linux `rdma-core` / Windows `NDSPI`），甚至在没有 RoCEv2 硬件时可复用 Linux 内核 **Soft-RoCE（`rdma_rxe`）** 完成协议开发与对测。本文梳理主机侧软件栈映射、GVRSP 动作↔Verbs API 精确对照表，并给出零拷贝 GenDC 拆分接收与双轨编程骨架。
>
> **双边规范出处**：
> - GigE Vision 3.0：`§11.1`（R-615ca, p.82）、`§29.3–29.4`（p.214–219）、`§30.1–30.2`（p.221–222）、`§31–34`（p.223–241）、`§35.1–35.2`（Table 35-1/35-2, p.242–244）
> - IBTA Vol.1：`§10`（p.460–582）、`§11`（p.583–706）、`§A17.4–A17.5`（p.1936–1942）
> - 关联知识库：[Rocev2_Learning: 03-verbs-and-resources/05-verbs-roce-specifics-and-programming.md](https://github.com/percyff-go/Rocev2_Learning/blob/main/03-verbs-and-resources/05-verbs-roce-specifics-and-programming.md)、[07-engineering-practice/01-linux-rdma-stack.md](https://github.com/percyff-go/Rocev2_Learning/blob/main/07-engineering-practice/01-linux-rdma-stack.md)、[07-engineering-practice/03-performance-tuning.md](https://github.com/percyff-go/Rocev2_Learning/blob/main/07-engineering-practice/03-performance-tuning.md)

---

## 1. 商用 RoCEv2 网卡与 OS 软件栈支持现状

与 GVSP 需要依赖定制 Filter Driver 或 DPDK 才能在 25G/100G 跑满不同，GVRSP 主机侧完全建立在操作系统原生的标准化 RDMA 接口之上〔GEV §35.1, Table 35-1/35-2, p.242〕：

| 操作系统 | 标准 RDMA API | 典型商用 RNIC 驱动支持（GEV 3.0 表 35-2） | 备注与工程提示 |
|---|---|---|---|
| **Linux** | **`libibverbs` + `librdmacm`**（`rdma-core` 用户态 + `ib_core`/`ib_uverbs`/`rdma_cm`/`ib_cm` 内核态） | NVIDIA ConnectX（`mlx5_ib`）、Broadcom P150P（`bnxt_re`）、Intel E810（`irdma`）、Marvell QL45611 等；以及**纯软件 Soft-RoCE（`rdma_rxe`）** | 生态最完善；`rdma_rxe` 可挂在任意普通以太网口上做开发调试与 CI 自动化对测〔RoCEv2-KB `07/01`〕 |
| **Windows** | **NDSPI**（NetworkDirect Service Provider Interface，NDv2） | Windows Server：ConnectX、Broadcom P150P、Intel E810；Windows Client：ConnectX、Broadcom P150P（撰稿时 E810 Client / QL45611 暂不支持） | 需使用支持 NDv2 的 NIC 驱动；NDSPI 通过 `IND2Connector` 完成与 IB CM 相同的底层 REQ/REP/RTU |
| **macOS** | **不支持 RoCEv2** | 无 | 按 `R-615ca`，若发现仅支持 GVRSP 的相机，应用必须明确告知用户因 OS/硬件限制无法使用 |

### Linux 主机侧双路径架构（控制走内核、像素走用户态内核旁路）

```mermaid
%%{init: {"theme": "base", "themeVariables": {"darkMode": true, "background": "#0d1117", "primaryColor": "#1e293b", "primaryTextColor": "#f8fafc", "primaryBorderColor": "#38bdf8", "secondaryColor": "#1e3a5f", "secondaryTextColor": "#f8fafc", "secondaryBorderColor": "#60a5fa", "tertiaryColor": "#0f172a", "tertiaryTextColor": "#e2e8f0", "tertiaryBorderColor": "#64748b", "lineColor": "#38bdf8", "textColor": "#f8fafc", "titleColor": "#f8fafc", "edgeLabelBackground": "#1e293b", "clusterBkg": "#0f172a", "clusterBorder": "#475569"}}}%%
flowchart TB
    subgraph US["用户态（视觉应用 / GenTL Producer）"]
        APP["应用图像缓冲区（已注册 MR）+ SDK 描述符缓冲池"]
        GVCP_C["GVCP 客户端（标准 POSIX UDP Socket）"]
        GVRSP_C["GVRSP 流引擎（BLT / Credit / 块重组）"]
        RCMLIB["librdmacm（建链 / 拆链 / A11 封装）"]
        VERBS["libibverbs + 厂商 Provider（如 libmlx5）"]
        APP <--> GVRSP_C
        GVRSP_C --> RCMLIB
        GVRSP_C --> VERBS
    end
    subgraph KS["Linux 内核态（仅控制面与 GVCP 经过）"]
        SOCK["IPv4 / UDP 栈（端口 3956）"]
        CMA["rdma_cm + ib_cm（ARP/路由/GID 表/QP1 MAD）"]
        UV["ib_uverbs + ib_core + 驱动（mlx5_ib / irdma / rdma_rxe）"]
    end
    HW["商用 RoCEv2 RNIC 硬件（DMA 直写用户态 MR）"]

    GVCP_C --> SOCK --> HW
    RCMLIB --> CMA --> UV --> HW
    VERBS -. "控制面（仅初始化一次）：reg_mr / create_qp" .-> UV
    VERBS ==>|"数据面（完全内核旁路）：ibv_post_recv / ibv_post_send / ibv_poll_cq + UAR Doorbell"| HW
    HW ==>|"零拷贝 PCIe DMA 直写图像像素到用户 MR"| APP
```

---

## 2. GVRSP 协议操作 ↔ Linux `rdma-core` / Windows `NDSPI` 精确映射表

这张表直接指导主机侧 SDK / GenTL Producer 工程师如何 100% 复用标准 RDMA API，无需触碰任何底层 RoCEv2 报头细节：

| GVRSP 协议步骤 / 需求 | Linux `librdmacm` + `libibverbs` 精确用法 | Windows `NDSPI (NDv2)` 对应思路 | 关键参数与合规注意点 |
|---|---|---|---|
| **构造 GigE Vision ServiceID**（`CR-634sr`） | `rdma_create_id(ec, &cm_id, ctx, RDMA_PS_TCP)` + 目的地址端口设 `htons(3956)` | `IND2Connector::Connect()` 目标地址填相机 IP + 端口 `3956` | `RDMA_PS_TCP`（`0x0106`）+ `3956`（`0x0F74`）自动生成 `ServiceID = 0x0000000001060F74`，**线上无 TCP 报文** |
| **地址/GID/路由/DMAC 解析** | `rdma_resolve_addr()` → `rdma_set_option(TOS)` → `rdma_resolve_route()` | 驱动自动查系统路由与 ARP | 自动匹配 RoCEv2 GID（`::ffff:a.b.c.d`）、查 ARP 得到相机 DMAC、设定 DSCP（如 `tos = dscp << 2`）与 Path MTU |
| **创建独立 Flow QP，禁用 SRQ**（`CR-639sr`, `CR-662sr`） | `rdma_create_qp(cm_id, pd, &qp_attr)`，其中 `qp_type = IBV_QPT_RC`、**`srq = NULL`** | `IND2Adapter::CreateQueuePair()`（不绑定 SRQ） | 每个 GenDC Flow 一条独立 `cm_id` 与 QP；**所有 Flow 可共享同一个 PD 和同一个 CQ**（用 `wc.qp_num` 或 `wc.wr_id` 区分 Flow） |
| **注册接收/上行内存（零拷贝）** | `ibv_reg_mr(pd, buf, len, IBV_ACCESS_LOCAL_WRITE)` | `IND2Adapter::CreateMemoryRegion()` + `Register()` | **只需 `IBV_ACCESS_LOCAL_WRITE`**！因不使用 RDMA WRITE/READ，**切勿**开启 `REMOTE_WRITE/REMOTE_READ`（最小权限原则）；务必在建流前一次性预注册缓冲池，避免每帧注册的毫秒级内核锁页开销 |
| **发 CM REQ（带 20B `GEV_RDMA`）**（`§31.3`） | `rdma_connect(cm_id, &conn_param)`：`private_data` 指向 20B `GEV_RDMA` 结构、`private_data_len = 20` | `Connect(..., pPrivateData, 20, ...)` | `librdmacm` 自动在 20B 前拼装 36B A11 IP CM 头；建议 `responder_resources = 0`, `initiator_depth = 0`, `retry_count = 7`, `rnr_retry_count = 7` |
| **处理 CM REJ（`§31.4`, `CR-645s`）** | 收到 `RDMA_CM_EVENT_REJECTED`：检查 `ev->status`（`8`=ServiceID、`26`=MTU、`28`=Consumer Reject）；`status==28` 时解析 `ev->param.conn.private_data`（12B `GEV_RDMA`） | `GetConnectionData` / 错误回调读取私有数据 | 按 `CCC → ISCI → IFID → 其他` 优先级解码 9 标志位 |
| **按 BLT 顺序挂接收缓冲**（`CR-661sr`） | 对每个 Flow QP，严格按 BLT 顺序调用 `ibv_post_recv(qp, &wr, &bad_wr)`；`buffer[0].duplicate=1` 时 Flow 0 多挂一个同长 WQE | `IND2QueuePair::Receive()` | **可批量链表提交**（把整块同 Flow 的多个 `ibv_recv_wr` 串成 `next` 链表，一次 MMIO 门铃提交以压低开销！） |
| **Flow 0 发上行 `MSG_CREDITS` / `MSG_TRIGGER`**（`CR-650sr`） | 在 Flow 0 QP 上 `ibv_post_send(qp0, &swr, &bad)`：`opcode = IBV_WR_SEND`，4B 大端载荷；建议加 **`IBV_SEND_INLINE`** 标志 | `IND2QueuePair::Send()`（支持 Inline） | 4 字节消息用 `IBV_SEND_INLINE` 可省去网卡一次 PCIe DMA 读，显著降低上行延迟！**必须在 `RSCCTLx.stream_enable = 1` 且 `ibv_post_recv` 之后发送** |
| **收图与块完整性判定**（`§29.4`） | `ibv_poll_cq(cq, batch, wc_arr)`：检查 `wc.status == IBV_WC_SUCCESS`，读取 **`wc.byte_len`** | `IND2CompletionQueue::GetResults()` | `d=0` 时所有 `wc.byte_len == 配置大小` 才完整；`d=1` 时看 duplicate 对应的 `wc.byte_len > 0`（`=0` 表示块中止） |
| **优雅断开与 Flush QP**（`表 31-2/31-3`） | 停发上行 → `rdma_disconnect(cm_id)`（或收到 `RDMA_CM_EVENT_DISCONNECTED`）→ 循环 `ibv_poll_cq` 收尽所有 **`IBV_WC_WR_FLUSH_ERR`** | `IND2Connector::Disconnect()` + 排空 CQ | 必须等所有挂起 WQE 均以 Flush 完成并回收后，再 `ibv_dereg_mr` / `rdma_destroy_qp`，防止内存释放悬空 |

---

## 3. 零拷贝实战技巧：按 Buffer Layout Table 拆分 GenDC 描述符与像素

GigE Vision 3.0 §35.2.2（p.243）提出了一个极佳的工程模式：即便上层传统视觉算法只认“从偏移 0 开始的纯图像像素缓冲”、不认 GenDC 容器，只要相机采用 **示例 2 / 示例 3 / 示例 4 / 示例 5 的多 Buffer 布局**（把 GenDC 描述符放在 `buffer[0]`，图像负载放在 `buffer[1..n]`），主机 GenTL Producer 就能利用 `RC SEND` 的 **WQE 级落点控制**实现**完全零拷贝的“硬件去壳”**！

```text
相机按 Buffer Layout Table 发出（以示例 3，duplicate=1 为例）：
  Flow 0 消息 1: [1,000 B 初步 GenDC 描述符] ──▶ WQE #0 ──▶ DMA 直写 → SDK 内部描述符缓冲 A
  Flow 0 消息 2: [9,000 B 纯图像像素负载   ] ──▶ WQE #1 ──▶ DMA 直写 → 用户图像 Buffer 偏移 0！（零拷贝！）
  Flow 0 消息 3: [1,000 B 最终 GenDC 描述符] ──▶ WQE #2 ──▶ DMA 直写 → SDK 内部描述符缓冲 A（覆盖）或 B
```

### 关键设计细节（C 伪代码骨架，面向 Linux `libibverbs` + `librdmacm`）

```c
/* GVRSP REQ 20 字节 Consumer Private Data（大端序，对应 GEV Fig 31-2） */
struct __attribute__((packed)) gev_rdma_req_priv {
    char     signature[8];     /* "GEV_RDMA" */
    uint8_t  version;          /* 0x01 */
    uint8_t  rsvd0[3];         /* 0 */
    uint16_t sc_index_be;      /* 高 7 位为 0，低 9 位为 stream_channel_index */
    uint16_t flow_id_be;       /* GenDC flow_id */
    uint32_t conn_key_be;      /* 与写入 RSCCKEYx 的非零密钥一致 */
};

/* 1. 为某个容器（块）按 BLT 投递所有 Flow 的接收 WQE（必须先于 MSG_CREDITS，CR-661sr） */
int post_container_wqes(struct gvrsp_stream *st, struct user_frame *frm) {
    /* 1a. 遍历 BLT 条目，为每个 flow 组装 ibv_recv_wr 链表 */
    for (uint32_t i = 0; i < st->blt_count; i++) {
        uint16_t fid = st->blt[i].flow_id;
        uint32_t sz  = st->blt[i].size;
        /* 若 i==0 指向 SDK 内部描述符缓冲（已注册 MR），否则指向用户图像缓冲偏移 */
        void    *dst = (i == 0) ? frm->desc_buf : (frm->img_buf + frm->img_off[i]);
        uint32_t lkey = (i == 0) ? st->desc_mr->lkey : frm->img_mr->lkey;
        append_recv_wr(&st->flow[fid], dst, sz, lkey, encode_wr_id(frm->slot, i, /*is_dup=*/0));
    }
    /* 1b. 若 buffer[0].duplicate == 1，在 Flow 0 末尾额外追加 1 个同长 WQE（R-626st） */
    if (st->blt[0].duplicate) {
        append_recv_wr(&st->flow[0], frm->final_desc_buf, st->blt[0].size,
                       st->desc_mr->lkey, encode_wr_id(frm->slot, 0, /*is_dup=*/1));
    }
    /* 1c. 每个 Flow 一次性提交 WQE 链表（单次 Doorbell） */
    for (uint16_t fid = 0; fid < st->flow_count; fid++) {
        if (ibv_post_recv(st->flow[fid].qp, st->flow[fid].head_wr, &bad_wr) != 0)
            return -1;
    }
    return 0;
}

/* 2. 在 Flow 0 上发送 4 字节 MSG_CREDITS（确保 outstanding + add <= RSCCMAXx，CR-659sr） */
int send_credits(struct gvrsp_stream *st, uint32_t add) {
    uint32_t msg_be = htonl((0x01u << 24) | (add & 0x00FFFFFFu));
    struct ibv_sge sge = { .addr = (uintptr_t)&msg_be, .length = 4, .lkey = 0 };
    struct ibv_send_wr swr = {
        .opcode     = IBV_WR_SEND,
        .sg_list    = &sge,
        .num_sge    = 1,
        .send_flags = IBV_SEND_INLINE | IBV_SEND_SIGNALED, /* Inline 免 MR 注册与 DMA 读 */
    };
    return ibv_post_send(st->flow[0].qp, &swr, &bad_swr);
}
```

> [!TIP]
> **批量轮询与核绑定性能调优（复用 `RoCEv2-KB/07/03-performance-tuning.md` 经验）**：
> - **NUMA 亲和**：用户图像缓冲（MR）分配、采集线程、RNIC 所在 PCIe Root Complex 必须位于同一 NUMA 节点，否则 100G 流量跨 QPI/UPI 总线会导致严重带宽衰减。
> - **轮询 vs 中断**：高帧率低抖动视觉采集优先用用户态忙轮询 `ibv_poll_cq()`（零内核唤醒延迟，数十 ns）；若需省 CPU，可结合 `ibv_req_notify_cq` + `ibv_get_cq_event` 事件模式，并在每个块最后一个 buffer 上由相机置 `BTH.SE` 减少中断频率。
> - **用 Soft-RoCE（`rdma_rxe`）零成本做原型验证**：在任意 Linux PC 上执行 `sudo rdma link add rxe0 type rxe netdev eth0`，即可用完全相同的 `libibverbs`/`librdmacm` 代码与 FPGA 相机对测 GVRSP 协议状态机、CM 握手、BLT 与 Credit 流控，无需昂贵的 100G RNIC 即可跑通功能验证！

---

## 4. 要点回顾与自测

1. 主机侧对 RoCEv2 的复用率接近 **100%**：直接跑在标准商用 RNIC 与 `rdma-core` / `NDSPI` 之上，应用层只需实现 GVRSP 的 GVCP 控制、20B `GEV_RDMA` 私有数据、BLT WQE 编排与 Flow 0 Credit 记账。
2. 接收缓冲只需注册 `IBV_ACCESS_LOCAL_WRITE`（保护主机内存）；`MSG_CREDITS`/`MSG_TRIGGER` 等 4 字节上行消息应使用 `IBV_SEND_INLINE` 最小化延迟。
3. 借助 `RC SEND` 的 WQE 落点控制，主机可直接将 GenDC 描述符与像素负载零拷贝分离到不同缓冲区。

<details><summary>自测：在 Linux 上用 librdmacm 连接一台 GigE Vision 3.0 相机（IP 192.168.10.50）的 GVRSP 流，应该把 rdma_create_id 的 port_space 和 sockaddr_in.sin_port 设成什么？是否需要自己在 private_data 前面拼 36 字节的 Annex A11 IP CM 头？</summary>

- `port_space` 必须设为 **`RDMA_PS_TCP`**（`0x0106`），`sin_port` 设为 **`htons(3956)`**（`0x0F74`），这样内核 `rdma_cm` 会自动生成符合 GEV §31.1 的 ServiceID `0x0000000001060F74`。
- **不需要**自己拼 36 字节 IP CM 头！`rdma_cm` 内核模块会自动在 `rdma_conn_param.private_data` 前面构造符合 IBTA Annex A11 Table 596 的 36 字节 IP CM 头；应用只需把 20 字节的 `GEV_RDMA` Consumer Private Data 传入 `private_data` 即可。

</details>
