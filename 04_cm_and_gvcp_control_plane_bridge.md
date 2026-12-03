# 04. 控制面（GVCP）与连接管理（IB CM）三方状态机桥接

> **摘要**：RoCEv2 拥有独立的连接管理协议（IB CM + Annex A11 IP CM，走 QP1 MAD），而 GigE Vision 3.0 拥有基于 UDP 3956 的控制通道（GVCP + Bootstrap 寄存器）。本文完整拆解这两套原本独立的控制面如何通过 `RSCCKEYx`、`RSCCTLx`、心跳超时和 **三层 REJ 原因码** 严密互锁，驱动 **GVRSP 流通道三态 × IB CM 状态机 × QP 七态状态机** 协同迁移。
>
> **双边规范出处**：
> - GigE Vision 3.0：`§10.4–10.5`（p.74–76）、`§30.1–30.2`（p.220–222）、`§31.1–31.6`（p.223–233; CR-634sr–CR-645s）、`§36.71–36.78`（p.341–347; CR-672cd–CR-687st）
> - IBTA Vol.1：`§10.3.1`（p.483–492）、`§11.2.5.2`（Table 96, p.611–617）、`§12.1–12.10`（p.707–768）、`§A11.4–A11.7`（p.1849–1856）、`§A17.6.1`（CA17-34…CA17-38, p.1943–1944）
> - 关联知识库：[GigeV3_Learning: 04_gvrsp/02_connection_and_flow_control.md](https://github.com/percyff-go/GigeV3_Learning/blob/main/04_gvrsp/02_connection_and_flow_control.md)、[Rocev2_Learning: 04-connection-management/01-cm-protocol.md](https://github.com/percyff-go/Rocev2_Learning/blob/main/04-connection-management/01-cm-protocol.md)、[04-connection-management/02-ip-cm-and-rdma-cm.md](https://github.com/percyff-go/Rocev2_Learning/blob/main/04-connection-management/02-ip-cm-and-rdma-cm.md)

---

## 1. 为什么必须桥接两套控制面？

在标准 RoCEv2 数据中心应用中，只要知道服务端 IP 和端口，任何客户端都可以直接发 CM REQ 建链。但在 GigE Vision 3.0 的视觉系统中，存在一个特殊架构：**主应用（Primary Application，掌握 GVCP 控制权）与流接收端（Stream Receiver，发起 RoCEv2 CM REQ）可以是分离的两个实体**〔GEV §11, p.81; §30.1, p.220–221〕，且相机采集需要由 GVCP 统一编排。

因此，GigE Vision 3.0 设计了 **4 个跨协议锚点**，把 GVCP（UDP 3956）与 IB CM（QP1 over UDP 4791）牢牢绑定在一起：

| 跨协议锚点 | GVCP 侧载体 | IB CM / RoCEv2 侧载体 | 桥接语义 |
|---|---|---|---|
| **① 服务身份锚点** | IANA 分配给 GVCP 的知名端口 **`3956`** | Annex A11 **ServiceID = `0x0000000001060F74`**（TCP 3956） | 尽管 GVCP 跑在 UDP 3956，CM ServiceID 故意复用 IANA 登记的 **TCP 3956**（对应 `RDMA_PS_TCP` 端口空间），使主机 `librdmacm`/`NDSPI` 可直接按常规 TCP 端口空间建链〔GEV §31.1, CR-634sr; IBTA A11.5〕 |
| **② 权限鉴权锚点** | 只写寄存器 **`RSCCKEYx`**（`SCEBA(x)+0x4C`，出厂 0） | REQ 20B Consumer Private Data 中的 **`qp_connection_key`** | 主应用通过 GVCP 写入非零密钥并转交给流接收端；相机收到 CM REQ 时比对密钥，防止未授权实体连入；只写属性防止次级监控应用窃取密钥〔GEV §31.3, CR-683cd–CR-687st〕 |
| **③ 生命周期互锁** | **`RSCCTLx.stream_enable`**（`SCEBA(x)+0x30` bit 0，`0x80000000`） | CM 状态（Established / DREQ-DREP）与 QP 状态（RTS / Error） | 仅在 `Configuration`（`SE=0`）允许建链；所有 Flow 都连好 QP 才允许置 `SE=1`（否则 `BUSY`）；`SE=1` 期间拒绝一切新 REQ（`STENA`）；任意 QP 断链/出错 → `Stream Interrupted`；写 `SE=0` → 相机对所有 QP 发 DREQ〔GEV Ch30, CR-632st/633st/638st〕 |
| **④ 活性联动（心跳）** | GVCP **Heartbeat Timeout**（`0x0938`，默认 3000 ms）与 **CCP**（`0x0A00`） | 相机主动对所有关联 QP 发送 **CM DREQ** | 一旦主应用失联导致 GVCP 心跳超时或 CCP 归 0，相机必须自动按表 31-3 发起 DREQ 拆除所有 RoCEv2 QP，并将 `RSCCTLx` 与 `RSCCKEYx` 复位为 `0`〔GEV §31.5.3; R-072cd; CR-685st〕 |

---

## 2. 端到端建链全时序：三方状态机如何严丝合缝联动

下图把 **GVRSP Stream Channel 状态**、**IB CM 状态** 与 **底层 RNIC QP 状态（RESET→INIT→RTR→RTS）** 压缩在同一张全景时序图中，精确标注每个步骤跨过哪条规范边界：

```mermaid
%%{init: {"theme": "base", "themeVariables": {"darkMode": true, "background": "#0d1117", "primaryColor": "#1e3a5f", "primaryTextColor": "#f8fafc", "primaryBorderColor": "#38bdf8", "lineColor": "#38bdf8", "textColor": "#f8fafc", "actorBkg": "#1e3a5f", "actorBorder": "#38bdf8", "actorTextColor": "#f8fafc", "actorLineColor": "#60a5fa", "signalColor": "#38bdf8", "signalTextColor": "#f8fafc", "labelBoxBkgColor": "#1e293b", "labelBoxBorderColor": "#38bdf8", "labelTextColor": "#f8fafc", "loopTextColor": "#f8fafc", "noteBkgColor": "#312e81", "noteBorderColor": "#818cf8", "noteTextColor": "#f8fafc"}}}%%
sequenceDiagram
    autonumber
    participant PA as 主应用（GVCP）
    participant RX as 流接收端（CM 主动方 + Host RNIC）
    participant TX as 相机设备（GVCP + CM 被动方 + Cam RNIC）

    Note over TX: Stream Channel = Configuration, SE=0, Credit=0, CM = LISTEN
    PA->>TX: GVCP WRITEREG 0x0960 streaming_protocol=1 (启用 GVRSP)
    PA->>TX: GVCP 配置分辨率/格式 + TLParamsLocked（冻结 Flow Mapping Table）
    PA->>TX: GVCP READMEM SCGFTAx/SCGFTSx（读 FlowCount = N）
    PA->>TX: GVCP WRITEREG RSCCKEYx = K (非零密钥)
    PA-->>RX: 转交 FlowCount、设备 IP、stream_channel_index、密钥 K

    loop flow_id = 0 .. N-1（每个 GenDC Flow 独立建链一条 RC QP）
        Note over RX: 创建 RC QP (无 SRQ) → Modify QP: RESET→INIT
        RX->>TX: QP1 CM REQ（ServiceID=0x0000000001060F74, RC, PMTU, Local QPN, Starting PSN, A11+GEV_RDMA）
        Note over TX: CM: LISTEN→REQ Rcvd；执行 10 项校验（见 §3）<br/>校验通过：分配/绑定该 Flow QP，Modify QP: RESET→INIT→RTR（装入主机 QPN/AV/RQ PSN）
        TX->>RX: QP1 CM REP（Local QPN, Starting PSN, Target ACK Delay, E2E FC=1, RNR Retry）
        Note over RX: CM: REQ Sent→REP Rcvd；Modify QP: INIT→RTR→RTS（装入相机 QPN/SQ PSN/Timeout）
        RX->>TX: QP1 CM RTU（Ready To Use）
        Note over TX: CM: REP Sent→Established；Modify QP: RTR→RTS（若 RTU 丢包，收到该 QP 首包也可触发）
    end

    PA->>TX: GVCP WRITEREG RSCCTLx.stream_enable = 1
    Note over TX: 校验所有 N 个 Flow 均已 Established（否则回 BUSY）<br/>进入 Stream Enabled；冻结 BLT（CR-620st）；此后拒绝任何新 CM REQ（STENA）
    PA->>TX: GVCP READMEM RSCBLTAx/RSCBLTSx（读冻结后的 Buffer Layout Table）
    PA-->>RX: 转交 Buffer Layout Table
    Note over RX: 1. 按 BLT 分配/注册 MR，逐 Flow 顺序 post 全部 Receive WQE（CR-661sr）
    RX->>TX: 2. Flow 0 RC SEND: MSG_CREDITS(k)（须在 SE=1 之后发送！）
    PA->>TX: 3. GVCP AcquisitionStart
    TX->>RX: 各 Flow RC SEND 下行发送 GenDC 容器
```

### CM 字段到 Modify QP 属性的映射（相机侧实现速查）

收到合法 CM REQ 后，相机侧 CM 模块需按 IBTA Table 96 将 REQ 中的字段提取并写入本端硬件 QP 上下文（QPC）〔IBTA §11.2.5.2, p.611–617; GEV Table 31-1, p.224–226〕：

| CM REQ / 本地参数 | 写入相机 QPC 的字段 | Modify QP 阶段 | 易错点提醒 |
|---|---|---|---|
| `REQ.Local QPN` | `DestQP`（出站 BTH.DestQP） | `INIT → RTR` | — |
| `REQ.Starting PSN` | **相机 `SQ_PSN`（发送起始 PSN）** | `RTR → RTS` | **最易搞反！** IBTA §12.7.31 定义 REQ.Starting PSN 是**接收 REQ 一方（即相机）开始发送用的 PSN**！ |
| 相机自选随机值（写入 `REP.Starting PSN`） | **相机 `RQ_PSN`（期望接收 `ePSN`）** | `INIT → RTR` | 用于验证主机发来的上行 `MSG_CREDITS` / `MSG_TRIGGER` 的 PSN |
| `REQ.Path Packet Payload MTU` | `PMTU`（1..5 = 256..4096 B） | `INIT → RTR` | 若相机硬件不支持该 MTU，必须发 **IB 通用 REJ（Reason = 26 Invalid Path MTU）** |
| `REQ.Primary Local Port GID` | 目的 IP（取 IPv4-mapped 低 32 位）+ ARP 解析出 **DMAC** | `INIT → RTR` | CM 不传 MAC！相机必须经 ARP 解析对端 DMAC；`REQ.Primary Local/Remote Port LID` 必须**忽略**（CA17-34） |
| `REQ.Primary SL / TClass / Hop Limit` | 以太网 PCP / IP DSCP / IP TTL | `INIT → RTR` | 决定出站数据包的 QoS 队列与路由跳数 |
| `REQ.Primary Local ACK Timeout` / `Retry Count` / `RNR Retry Count` | 相机发送超时 `Ttr = 4.096 µs × 2^n`、重传上限、RNR 重试上限 | `RTR → RTS` | `RNR Retry = 7` 表示无限重试 |
| `REQ.Partition Key` | `P_Key`（通常 `0xFFFF`） | `RESET → INIT` | 与出站 BTH.P_Key 及入站校验一致 |
| `Responder Resources` / `Initiator Depth` | 置 `0`（或忽略） | `INIT → RTR` / `RTR → RTS` | GVRSP 不用 RDMA READ / ATOMIC，因此无需分配 Read Responder 资源；但为兼容标准 Linux/Windows 栈，REP 中建议按协商规则回 `0` 或不超过 REQ 值，避免触发 REJ 27 |

---

## 3. 三层 REJ 原因码体系：完整校验顺序与优先级

当相机收到一个 CM REQ 时，其拒绝原因横跨 **IBTA 通用层**、**Annex A11 IP CM 层** 和 **GigE Vision 应用层（Consumer Reject）** 三个层次〔IBTA §12.6.7.2, §A11.7; GEV §31.4, CR-645s〕。相机实现必须按清晰的层级校验并填写精确的 REJ 报文：

```mermaid
%%{init: {"theme": "base", "themeVariables": {"darkMode": true, "background": "#0d1117", "primaryColor": "#1e293b", "primaryTextColor": "#f8fafc", "primaryBorderColor": "#38bdf8", "secondaryColor": "#1e3a5f", "secondaryTextColor": "#f8fafc", "secondaryBorderColor": "#60a5fa", "tertiaryColor": "#0f172a", "tertiaryTextColor": "#e2e8f0", "tertiaryBorderColor": "#64748b", "lineColor": "#38bdf8", "textColor": "#f8fafc", "titleColor": "#f8fafc", "edgeLabelBackground": "#1e293b", "clusterBkg": "#0f172a", "clusterBorder": "#475569"}}}%%
flowchart TD
    IN["相机 QP1 收到 CM REQ（通过 GMP / Q_Key 校验）"] --> L1{"第 1 层：IBTA / RoCEv2 通用检查<br/>ServiceID = 0x0000000001060F74 ?<br/>TST = 0 (RC) ? Path MTU 支持 ? 非 Stale ?"}
    L1 -- 否 --> R1["发 CM REJ：IB 通用 Reason<br/>8=Invalid ServiceID / 9=Invalid TST<br/>26=Invalid Path MTU / 10=Stale<br/>（严禁发 LID 相关码 13/19，CA17-35）"]
    L1 -- 是 --> L2{"第 2 层：Annex A11 IP CM 头校验（36 B）<br/>MajV=0, MinV=0, IPV=4 ?<br/>目的 IP 匹配本机网口 ?"}
    L2 -- 否 --> R2["发 CM REJ：Reason = 28 (Consumer Reject)<br/>ARI[0]=0x00 (IP CM 层), ARI[1]=0x01..0x06"]
    L2 -- 是 --> L3{"第 3 层：GigE Vision 业务校验（20 B GEV_RDMA）<br/>CCC → ISIG/IVER → ISCI → IFID → INI → ICKEY → STENA → QPAC"}
    L3 -- 否 --> R3["发 CM REJ：Reason = 28 (Consumer Reject)<br/>PrivateData 填 12B GEV_RDMA + version=0x01 + 9 标志位（CR-645s）"]
    L3 -- 是 --> OK["通过！分配 QP 迁至 RTR，发送 CM REP"]
```

### 第 3 层：GEV Consumer Reject 9 标志位（32 位大端掩码与优先级）

在 REJ `PrivateData`（帧偏移 `170..181`）偏移 `+0x08` 读出 32 位大端字 `w`（高字节为 `version = 0x01`）：

| GEV 位号（MSB-first） | 32 位字掩码 | 标志缩写 | 含义 | 触发条件 / 忽略优先级 |
|---:|---|---|---|---|
| bit 23 | `0x00000100` | **INI** | `invalid_network_interface` | SC/Flow 组合无法映射到 REQ 到达的物理网口（CR-644st） |
| bit 24 | `0x00000080` | **CCC** | `control_channel_closed` | GVCP 控制通道未打开（CR-637st）；**最高优先级**（置位时忽略 ICKEY/STENA/QPAC/ISCI/IFID） |
| bit 25 | `0x00000040` | **ISIG** | `invalid_signature` | 签名不是 `"GEV_RDMA"`（CR-641st） |
| bit 26 | `0x00000020` | **ICKEY** | `invalid_qp_connection_key` | 密钥为 `0` 或与 `RSCCKEYx` 不符（CR-686st/687st）；CCC/ISCI 置位时忽略 |
| bit 27 | `0x00000010` | **STENA** | `stream_enabled` | 该流通道 `RSCCTLx.stream_enable = 1`（CR-638st）；CCC/ISCI 置位时忽略 |
| bit 28 | `0x00000008` | **QPAC** | `qp_already_connected` | 该 Flow 已有打开的 QP（CR-643st）；CCC/ISCI/IFID 置位时忽略 |
| bit 29 | `0x00000004` | **IVER** | `invalid_version` | 私有数据 `version ≠ 0x01`（CR-642st） |
| bit 30 | `0x00000002` | **ISCI** | `invalid_stream_channel_index` | `stream_channel_index` 越界（CR-640st）；CCC 置位时忽略 |
| bit 31 | `0x00000001` | **IFID** | `invalid_flow_id` | `flow_id` 无效（CR-640st）；CCC/ISCI 置位时忽略 |

> [!TIP]
> **主机排障区分 Reason = 28**：在 Linux `librdmacm` 收到 `RDMA_CM_EVENT_REJECTED` 且 `event->status == 28` 时，先检查 `event->param.conn.private_data` 前 8 字节是否为 `"GEV_RDMA"`：若是则按上表解码 GEV 9 标志位；否则说明是底层 Annex A11 IP CM 层拒绝或对端未按 GEV 协议填充。

---

## 4. 连接释放：IB CM“非优雅 DREQ”与 GVRSP 优雅停流的协同

IBTA 规范明确指出：**IB CM 的 `DREQ / DREP` 释放是“非优雅（ungraceful）”的**——无论发送还是收到 `DREQ`，双方 CM 都会立刻把 QP 迁移到 **`Error`** 状态，硬件随即把所有在途与排队的 WQE 以 `WR_FLUSH_ERR` 冲刷完成，正在传输的数据结果不可预测；若需要优雅关闭，上层协议必须先用自己的机制排空业务〔IBTA §12.10.8, p.768〕。

GigE Vision 3.0 完美地把 **GVCP 优雅停流**、**多 QP 联动中断** 与 **IB CM 非优雅 DREQ + TimeWait** 衔接了起来〔GEV §30.2, p.222; §31.5, p.230–233〕：

### 4.1 正常优雅关闭流程（推荐）

1. **GVCP 业务排空**：主应用发 `AcquisitionStop` → 相机在当前 GenDC 块边界停止采集 → 主机收完已排队的缓冲；
2. **停发上行消息**：流接收端停止在 Flow 0 上发送任何上行消息；
3. **GVCP 关流指令**：主应用写 `RSCCTLx.stream_enable = 0`；
4. **CM 逐 QP 拆链（表 31-3，发送端发起 DREQ）**：
   - 相机先置 `Stream Interrupted`、停发、忽略 Flow 0 上行、清零 Credit 并更新 `RSCCCNTx`；
   - 相机对**每个已连接的 Flow QP 分别发 `CM DREQ`** → 主机作废未完容器、回 `CM DREP`、**Flush 所有 QP 的 WQE 并收集全部 CQ 错误（`IBV_WC_WR_FLUSH_ERR`）**、解除 Local/Remote Communication ID 绑定；
   - 两端 CM 按 IBTA §12.9.8.4 将已断开的 QP 放入 **`TimeWait`**（时长 `2 × PacketLifeTime + 对端 ACK Delay`），期间**不得立刻复用同一 QPN**，防止网络残留旧包落入新连接的 24-bit PSN 窗口造成静默数据损坏〔IBTA §12.4, p.711〕！
5. **复位回 Configuration**：相机断开全部 QP 后回到 `Configuration` 态，`RSCCTLx.stream_enable` 为 `0`。

### 4.2 异常断链汇总（4 种非正常触发）

| 异常触发场景 | 谁先发起 DREQ | 双方必须执行的联动动作 |
|---|---|---|
| **① 单个 QP 异常（如 RNR/重传超时进入 QP Error）或主机主动断某一个 QP** | 主机发 DREQ（表 31-2）或硬件报错 | 只要 `SE=1` 下任一 Flow 的 QP 断开/出错，整个流通道立刻进 **`Stream Interrupted`**、停发全通道、清 Credit；**只能**由主应用写 `RSCCTLx.stream_enable = 0` 才能回到 `Configuration` 并重新建链〔GEV §30, p.220〕 |
| **② 容器 Credit 溢出（收到使计数 `> RSCCMAXx` 的 `MSG_CREDITS`）** | 相机发 DREQ（表 31-3） | 相机强制释放全部已连接 QP（CR-660st），可经 GVCP 消息通道带外上报；主机须回 `Configuration` 重连 |
| **③ GVCP 控制通道关闭 / 心跳超时** | 相机发 DREQ（表 31-3） | 相机自动释放全部 QP，**并复位 `RSCCTLx = 0` 和 `RSCCKEYx = 0`**〔GEV §31.5.3; R-072cd; CR-685st〕；主机恢复前必须重获 CCP 权限并重新写入非零密钥 |
| **④ `FORCEIP_CMD` 且 `static_IP = 0`** | 相机释放所有通道 | 相机必须先关闭所有 GVSP/GVRSP 流通道（含断开全部 GVRSP QP）和消息通道，再在所有网口重走 IP 配置〔GEV R-151cd, p.124〕 |

---

## 5. 要点回顾与自测

1. GVCP（UDP 3956）与 IB CM（QP1 MAD over UDP 4791）通过 **ServiceID（TCP 3956）**、**`RSCCKEYx` 只写密钥**、**`RSCCTLx.stream_enable`** 和 **GVCP 心跳超时** 四个锚点严密互锁。
2. 相机作为 CM 被动方，收到 REQ 后必须依次通过 **IB 通用层 → Annex A11 IP CM 层 → GEV Consumer Reject（9 标志）** 三层校验，并注意 `REQ.Starting PSN` 赋给相机自己的 `SQ_PSN`。
3. 释放连接后双方 CM 必须遵守 IBTA `TimeWait`，防止陈旧包污染后续会话的 PSN 窗口。

<details><summary>自测：主应用重启（未正常写 CCP=0），3 秒后相机 GVCP 心跳超时。此时原流接收端尝试直接重发 CM REQ（携带旧的 qp_connection_key），会发生什么？</summary>

1. 心跳超时后，相机关闭控制通道，按表 31-3 发出 DREQ 断开所有旧 QP，并把 `RSCCTLx` 与 **`RSCCKEYx` 均复位为 `0`**（§31.5.3, R-072cd, CR-685st）。
2. 当接收端用旧密钥发来新的 CM REQ 时，因控制通道已关闭（CR-637st）且密钥已归 0，相机必须回复 **CM REJ（Reason = 28 `Consumer Reject`）**，并在 12 字节 `GEV_RDMA` PrivateData 中置位 **`CCC`（掩码 `0x00000080`）**（CCC 置位时 `ICKEY` 等低优先级标志被忽略）。接收端必须等主应用重新拿到 CCP 控制权、写入新的非零 `RSCCKEYx` 后才能建链。

</details>
