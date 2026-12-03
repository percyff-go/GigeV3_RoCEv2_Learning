# 01. 总体架构与 L1–L7 复用边界总矩阵

> **摘要**：本文回答核心架构问题——GigE Vision 3.0 运行在 RoCEv2 网卡上时，传统以太网协议栈、GVCP、GVRSP、IBTA 传输层与物理网卡之间如何分工、共存与互锁？并给出从物理层（L1）到应用层（L7）的**四象限复用总矩阵（直接复用 / 子集裁剪 / 明确不用或禁止 / GVRSP 新增）**。
>
> **双边规范出处**：
> - GigE Vision 3.0：`§1.7`（p.29–30）、`§3.1–3.3`（p.35–39）、`§11.1–11.2, §11.12–11.13`（p.81–88）、`§27.1–27.3`（p.206–207）、`§28.1–28.2`（p.208–210）、`§29.1`（p.211–212）、`§35.1`（p.242）、`Appendix C`（p.407–408）
> - IBTA Vol.1：`§A17.1–A17.7`（p.1928–1945）、`§A11.1`（p.1848）、`§17.1–17.2`（p.1187–1192）
> - 关联知识库：[GigeV3_Learning: 04_gvrsp/01_rocev2_and_streaming_model.md](https://github.com/percyff-go/GigeV3_Learning/blob/main/04_gvrsp/01_rocev2_and_streaming_model.md)、[Rocev2_Learning: 00-overview/03-architecture-and-layering.md](https://github.com/percyff-go/Rocev2_Learning/blob/main/00-overview/03-architecture-and-layering.md)

---

## 1. 为什么 GigE Vision 3.0 选择复用 RoCEv2

传统 GigE Vision 2.x 的流协议 **GVSP** 直接跑在 UDP/IPv4 上。当工业视觉迈入 **25GbE / 50GbE / 100GbE** 时代，GVSP 面临三大结构性瓶颈〔GEV §27.1–27.2, p.206; §28.1, p.208–209〕：

1. **主机 CPU 逐包处理与内存拷贝崩溃**：100GbE 线速下，1500B 帧约 8.1 Mpps、9000B 巨帧约 1.38 Mpps；操作系统内核 UDP 套接字收包、协议栈解析、内核态→用户态拷贝、GVSP 包头剥离与乱序重组会迅速耗尽 CPU 核数与内存带宽（许多厂商被迫开发定制内核滤波驱动 / DPDK 来绕过 OS 栈）。
2. **应用层重传效率低且状态复杂**：GVSP 依赖接收端检测 `packet_id32` 缺口后，反向经 GVCP 发送 `PACKETRESEND_CMD`；高码率下微秒级突发丢包会引发大量控制面重传请求与主机端重组缓冲积压。
3. **非标准化硬件加速碎片化**：各视觉厂商私有 FPGA/定制网卡滤波驱动无法通用，维护成本极高。

**RoCEv2（RDMA over Converged Ethernet v2）** 恰好精准命中上述全部痛点〔IBTA §A17.2, p.1929–1930; GEV §28.1, p.208〕：
- **标准商用网卡硬件卸载**：数据包分片、重组、校验（ICRC）、保序（PSN）、确认（ACK/NAK）、重传全部由标准 RNIC 硬件以线速完成，**彻底消除应用层重传**；
- **Kernel Bypass + Zero-Copy DMA**：主机应用通过标准 API（Linux `libibverbs` / Windows `NDSPI`）直接把用户态图像缓冲区交给网卡硬件做 DMA 写入，旁路操作系统协议栈；
- **原生以太网/IP 可路由**：RoCEv2 用 UDP/IP 封装 IB 传输层，无需昂贵的专有 InfiniBand 交换机，直接跑在标准以太网基础设施上，与传统 GVCP 共享网口、IP 与交换网。

---

## 2. 双面共存架构：同一张 RoCEv2 网卡如何同时跑 GVCP 与 GVRSP

GigE Vision 3.0 明确做出了一项关键架构决策：**控制面（GVCP）与消息通道不迁移到 RoCEv2，继续沿用原有 UDP/IPv4 实现**〔GEV §27.1, p.206; §1.7, p.30〕。因此，一张运行 GigE Vision 3.0 的 RoCEv2 网卡上，同时承载着**两套并行的协议平面**和**三类 UDP 流量**：

```mermaid
%%{init: {"theme": "base", "themeVariables": {"darkMode": true, "background": "#0d1117", "primaryColor": "#1e293b", "primaryTextColor": "#f8fafc", "primaryBorderColor": "#38bdf8", "secondaryColor": "#1e3a5f", "secondaryTextColor": "#f8fafc", "secondaryBorderColor": "#60a5fa", "tertiaryColor": "#0f172a", "tertiaryTextColor": "#e2e8f0", "tertiaryBorderColor": "#64748b", "lineColor": "#38bdf8", "textColor": "#f8fafc", "titleColor": "#f8fafc", "edgeLabelBackground": "#1e293b", "clusterBkg": "#0f172a", "clusterBorder": "#475569"}}}%%
flowchart LR
    subgraph HOST["主机侧（商用 RoCEv2 RNIC）"]
        direction TB
        H_APP["视觉应用 / GenTL Producer"]
        H_SOCK["OS Socket 协议栈<br/>(IPv4 / UDP / ARP / DHCP)"]
        H_RDMA["RDMA 栈<br/>(libibverbs + librdmacm / NDSPI)"]
        H_NIC["商用 RNIC 硬件<br/>普通 Eth 队列 + RoCEv2 卸载引擎"]
        H_APP --> H_SOCK --> H_NIC
        H_APP --> H_RDMA --> H_NIC
    end

    subgraph NET["以太网交换网（单链路 / 多链路）"]
        SW["L2/L3 以太网交换机<br/>(QoS / 802.1Qbb PFC / ECN)"]
    end

    subgraph CAM["相机侧（GVRSP Transmitter）"]
        direction TB
        C_MAC["以太网 MAC / PHY + 1588 PTP<br/>按 UDP dport 分流（3956 vs 4791）"]
        C_GVCP["MCU / 软核：GVCP + IP/ARP/DHCP/mDNS<br/>Bootstrap 寄存器（含 RSCxxx）"]
        C_CM["MCU / 软核：QP1 GSI + IB CM<br/>处理 REQ/REP/RTU/REJ/DREQ/DREP"]
        C_ROCE["硬件 RoCEv2 RC+SEND 卸载核<br/>PSN / ACK-NAK / 重传 / ICRC"]
        C_GENDC["GenDC 封包与 BLT 切片器<br/>Container Credit / Flow 0 上行处理"]
        C_MAC <-->|"UDP dport=3956 & 常规控制"| C_GVCP
        C_MAC <-->|"UDP dport=4791, DestQP=1"| C_CM
        C_MAC <-->|"UDP dport=4791, DestQP=Data QP"| C_ROCE
        C_GVCP -. "RSCCKEYx / RSCCTLx / 心跳状态互锁" .-> C_CM
        C_GVCP -. "BLT / Credit / stream_enable 互锁" .-> C_GENDC
        C_CM -. "Modify QP / Flush" .-> C_ROCE
        C_GENDC <--> C_ROCE
    end

    H_NIC <-->|"① GVCP: UDP 3956（控制/事件/心跳）<br/>② CM: RoCEv2 UDP 4791, QP1 MAD<br/>③ GVRSP 流+上行: RoCEv2 UDP 4791, RC QP"| SW
    SW <--> C_MAC
```

### 三类流量的分流标识（NIC 硬件视角的复用机制）

商用 RNIC（以及带 RoCEv2 的 FPGA 相机网口）都是**融合网卡（Converged NIC）**——同一个物理 MAC/IP 下，硬件 Rx Parser 通过 **L4 目的端口 + IB DestQP** 无缝把三类流量送往不同通路〔IBTA CA17-20, p.1934; GEV §8, §31, §32〕：

| 流量类别 | 协议封装 | 识别特征 | 主机侧通路 | 相机侧通路 | 作用 |
|---|---|---|---|---|---|
| **① GVCP 控制 & 消息通道** | Eth / IPv4 / UDP | 设备侧端口 **`3956`**（消息通道动态端口） | 标准 OS UDP Socket（内核态） | 嵌入式协议栈（MCU/软核） | 发现、读 XML、CCP 权限与心跳、读写寄存器（含 `RSCxxx`）、带外事件报错 |
| **② RoCEv2 CM 建链/拆链** | Eth / IP / UDP / BTH / DETH / MAD | UDP dport **`4791`** + `BTH.OpCode=0x64` + **`DestQP=1`** + `Q_Key=0x80010000` | 内核 `ib_cm` / `rdma_cm`（或 Windows NDSPI） | QP1 异常通路 → MCU/软核 CM 状态机 | 按 ServiceID（TCP 3956）协商并连接/释放每个 GenDC Flow 的 RC QP |
| **③ GVRSP 下行流 & 上行消息** | Eth / IP / UDP / BTH / [AETH] / Payload / ICRC | UDP dport **`4791`** + `DestQP = 已连接数据 QPN` | 用户态内核旁路（mmap UAR 门铃 + DMA 直写 MR） | 硬件 RC+SEND 卸载流水线 + GenDC 切片器 | 下行高速图像/GenDC 容器；Flow 0 反向承载 `MSG_CREDITS` / `MSG_TRIGGER` |

---

## 3. 抽象层映射：GigE Vision 对象 ↔ RoCEv2 资源

在传统 GVSP 中，Stream Channel 持有目的 IP/端口、包长等网络属性；而在 GVRSP 中，**物理网络属性整体下沉到 RoCEv2 QP**，Stream Channel 退化为纯逻辑容器分组〔GEV §29.1, p.211–212〕：

| 层次 | GigE Vision 3.0 抽象（GVRSP） | 对应的 RoCEv2 / IBTA 实体 | 映射关系与约束 |
|---|---|---|---|
| **物理接口层** | Network Interface `#0..#3`（最多 4 个） | RNIC Port + Port GID Table + MAC/IP | 仅接口 `#0` 跑 GVCP；GVRSP QP 隐式绑定到 CM REQ 到达的物理网口〔GEV §3.2, p.36; §31.3, p.227; CR-644st〕 |
| **逻辑流通道** | Stream Channel `x`（`0..511`） | **无直接对应对象**（逻辑分组） | 不含 IP/Port 寄存器（访问 `SCPx` 回 `ACCESS_DENIED`）；通过 `RSCCTLx`/`RSCCKEYx`/`RSCBLTAx` 统一管理其下所有 QP〔GEV §29.1, p.212; R-671cd〕 |
| **子流实体** | **GenDC Flow `id`** | **RoCEv2 RC Queue Pair（QP）** | **严格 1:1 映射**〔GEV §29.1, p.211; CR-639sr〕；每个 Flow 有独立 SQ/RQ、PSN 空间与 AV；Flow 0 额外承担上行消息 |
| **传输单元** | **Buffer Layout Table 中的一个 Buffer** | **一条 RC SEND 消息（1 个 Send/Recv WQE）** | 长度 `0 ~ 2^31` B（与 IBTA C9-10 上限完全一致！）；单条消息由 RNIC 按 PMTU 自动切成 `First/Middle/Last` 或 `Only` 包〔GEV §29.3, p.215; IBTA C9-10, p.268〕 |
| **数据块/帧** | **Block（= 1 个 GenDC 容器）** | **一组横跨 1..N 个 QP 的多个 RC SEND 消息** | 无硬件块边界概念，完全由双方共享的冻结 **Buffer Layout Table** 对齐；块标识改用 GenDC Container `Id`〔GEV §29.2–29.3, p.212–216〕 |
| **完成通知** | 单个 Buffer 接收完毕与实收字节数 | **CQ 中的 Work Completion（WC / CQE）** | 主机用 `ibv_wc.byte_len` 判断是否短包/空包/空 Duplicate，凑齐该块所有 Flow 的 WC 后判定块完成〔GEV §29.4, p.218–219; 图 33-1, p.239〕 |
| **内存缓冲** | 主机接收图像 Buffer / 描述符 Buffer | **Memory Region（MR）+ 本地 `L_Key`** | 仅用于主机本地 DMA 放置（SEND 语义不向相机暴露远端 VA 与 `R_Key`）〔IBTA §9.4.1, p.268; GEV §28.2, p.210〕 |

---

## 4. L1–L7 复用边界总矩阵（四象限全景）

这是整套知识库的核心总览表，按协议栈自底向上明确标注：**哪些 100% 复用 RoCEv2、哪些仅复用特定子集、哪些明确不用或被 GEV 3.0 禁止、哪些是 GEV 3.0 必须新增的逻辑**。

| 协议层 / 子系统 | ✅ 直接复用 RoCEv2 | ✂️ 仅用精确子集（相机侧可裁剪） | 🚫 不用 / 规范明确禁止 | ➕ GigE Vision 3.0 新增/特有 |
|---|---|---|---|---|
| **L1/L2 物理与链路层** | 标准 10G/25G/100G+ 以太网 PHY/MAC、802.1Q VLAN/PCP、802.1Qbb PFC、FCS、IEEE 1588 PTP 硬件时钟 | — | 传统 GVSP 的 802.3x 全局 PAUSE 不再推荐用于无损隔离；**LAG（802.1AX）与 GVRSP 组合未完成评估**，包级轮询会引发 RC 乱序灾难〔GEV §3.3.4, p.38〕 | 多网口下接口 `#0` 专职 GVCP；`Link Speed` / `Physical Link Configuration` 寄存器 |
| **L3 网络层（IP / 寻址）** | IPv4 封装（`DF=1, FragOff=0, IHL=5`）、DSCP/ECN 字段、ARP 地址解析、RoCEv2 Port GID（IPv4-mapped `::ffff:a.b.c.d`） | 实际工业视觉部署普遍**仅用 IPv4**（尽管 RoCEv2 CA17-1 要求端口同时支持 IPv4/IPv6，但 GEV 3.0 的 IP 配置与 GVCP 均为 IPv4） | **不使用 IB LID / GRH / SM / SA**（已被 Annex A17 裁剪）；不依赖 ICMP Path MTU Discovery | 设备上电 IP 获取顺序（Persistent IP → DHCP → LLA）及 `FORCEIP_CMD`（触发断开 GVRSP QP）〔GEV Ch4; R-151cd〕 |
| **L4 封装与分流** | RoCEv2 固定 **UDP 目的端口 `4791`**、源端口作为 ECMP 流熵、UDP Checksum 可置 0（由 ICRC 兜底）、端到端 **ICRC（CA17-22）** | — | — | **UDP 端口 `3956`** 与 `4791` 同网口共存；GVCP 控制/消息通道不迁移到 `4791`〔GEV §27.1, p.206〕 |
| **IB 传输服务类型** | **RC（Reliable Connection）** 点对点可靠连接〔CR-634sr〕；**UD 仅限 QP1（GSI）** 承载 CM MAD | 数据面只需 **RC**；UD 仅低速控制面 QP1，不需数据面 UD | 🚫 **不用 UC、XRC、RD**；🚫 **不支持组播**（RC 为点对点，无法像 GVSP 那样写组播 `SCDAx`）；🚫 **无 QP0（CA17-33）** | 每个 GenDC Flow 1:1 绑定一条独立 RC QP〔CR-639sr〕 |
| **IB 传输操作（OpCode）** | **`RC SEND First / Middle / Last / Only`（`0x00/01/02/04`）** + **`RC Acknowledge`（`0x11`）** + **`UD SEND Only`（`0x64`, 仅 QP1）** + 可选 **`CNP`（`0x81`）** | 仅 6 个核心 OpCode 即可跑通完整 GVRSP（不含 CNP 仅 5 个！） | 🚫 **不用 RDMA WRITE（含 Imm）、RDMA READ、ATOMIC（CmpSwap/FetchAdd）、SEND with Immediate、SEND with Invalidate** | 零长度 `SEND Only` 被赋予特殊应用语义（短块补齐 + 空 Duplicate 中止块）〔CR-618st, CR-629st〕 |
| **可靠性与重传** | 24-bit PSN、ACK 合并、AckReq、NAK（PSN Seq Error / Invalid Req / Remote Op Error）、RNR NAK、Go-Back-N 硬件重传、传输定时器 | 相机侧仅作 SEND Requester（下行）与极简 Responder（上行），无需 READ Responder 与重复 Atomic 缓存 | 🚫 **彻底取消应用层 `PACKETRESEND_CMD`**（仅 GVRSP 设备禁止置位 `PACKETRESEND` 能力位，CR-666cd） | 传输层不感知块边界；整块丢弃通过 **GenDC Container `Id` 跳号**检测〔GEV §29.2, p.212〕 |
| **流控与拥塞控制** | **IB RC 原生端到端信用流控**（AETH Syndrome[4:0] + MSN/LSN，表 31-1 要求两端支持）；底层 802.1Qbb PFC + 可选 RCM（ECN/CNP/DCQCN） | 相机若不做 RCM，按 CA17-5 必须置 IP ECN=`00` | 🚫 传统 GVSP 的 `SCPDx` 包间延时寄存器在 GVRSP 模式下不可用〔Appendix C〕 | ➕ **应用层容器级 Credit 流控**：经 Flow 0 发送 `MSG_CREDITS`；先 post 全块 WQE 再发 Credit（CR-661sr）；溢出则断全 QP（CR-660st） |
| **连接管理（CM）** | **IBTA 第 12 章 CM**（REQ/REP/RTU/REJ/MRA/DREQ/DREP/TimeWait）+ **Annex A11 RDMA IP CM**（36B IP CM 头 + ServiceID 格式） | 相机侧只做 **CM 被动方（Passive）** 接收 REQ，但建链后双方都可发起 DREQ；**无需 Peer-to-Peer、SIDR、APM（LAP/APR/SAP/SPR）** | 🚫 不使用 SIDR、APM 备用路径切换 | ➕ 固定 ServiceID **`0x0000000001060F74`**（TCP 3956）；20B `GEV_RDMA` REQ 私有数据；12B Consumer Reject（9 标志位）；与 `RSCCKEYx` / `RSCCTLx` / GVCP 心跳互锁 |
| **Verbs 资源与内存管理** | 主机侧完整复用 PD、QP（7 态状态机）、CQ、WC/CQE、MR（`L_Key`）、`libibverbs`/`librdmacm` 或 `NDSPI` | 相机侧数据直接从传感器/帧缓流式发送，**无需大规模 MR/MPT/MTT/TLB/MW/R_Key 校验树**，QP 数极少可全片上存储 | 🚫 **明确禁止接收端使用 SRQ（Shared Receive Queue）**〔CR-662sr〕；不用 MW（Memory Window）、Fast Register、Remote Invalidate | 主机按 **Buffer Layout Table** 逐 Flow 顺序 post 独立 RQ WQE；支持将 GenDC 描述符与图像 Payload 拆到不同缓冲实现零拷贝〔GEV §35.2.2〕 |
| **应用数据与控制协议** | — | — | 🚫 **GVRSP 仅支持 GenDC v1 负载**〔CR-617s〕，不支持传统 Image/Raw/Chunk；🚫 **不支持无条件流**〔CR-616cd〕；🚫 **当前版本仅定义 Transmitter 寄存器接口**〔CR-663cd〕 | GVCP 协议切换（`0x092C`/`0x0960`）、`SCEBAx` 扩展寄存器区（`RSCCTLx`～`RSCCKEYx`）、`TLParamsLocked` 冻结 BLT/FMT、Flow 0 上行 `MSG_TRIGGER` 与自定义消息 |

---

## 5. 双模设备（GVSP + GVRSP）的互斥共存规则

一台 GigE Vision 3.0 相机可以仅支持 GVSP、仅支持 GVRSP，或同时支持两者；但**同一时刻设备的所有流通道只能激活一种流协议**〔GEV §11.1, p.82; §36.38, p.304–306〕：

- **能力声明（`0x092C` Streaming Capability，只读）**：
  - bit 4 `gvsp_mode_not_supported`（掩码 `0x08000000`）：`0` 表示支持 GVSP（向后兼容 2.x 设备读出 0 的历史语义）；
  - bit 5 `gvrsp_mode_supported`（掩码 `0x04000000`）：`1` 表示支持 GVRSP；
  - bit 3 `SCEBAx_supported`（掩码 `0x10000000`）：支持 GVRSP 时必须为 `1`〔CR-665cd〕；
  - 仅支持 GVRSP 时，**不得**置位 `SCSPx_supported`（bit 0，CR-664cd）、`PACKETRESEND`（`0x0934` bit 29，CR-666cd）与 `unconditional_streaming_supported`（CR-616cd）。
- **协议切换（`0x0960` Streaming Configuration，R/W）**：
  - bits 4–5 `streaming_protocol`（`(reg >> 26) & 0x3`）：`0 = GVSP`，`1 = GVRSP`；
  - 任何 GVSP 通道打开（`SCPx ≠ 0`）或任何 GVRSP 通道使能（`RSCCTLx.stream_enable = 1`）时禁止切换，返回 `GEV_STATUS_BUSY`〔R-667cd〕。
- **寄存器互斥门禁**：
  - GVRSP 模式下（`streaming_protocol = 1`）：所有 GVSP 专用寄存器（`SCPx`/`SCPSx`/`SCPDx`/`SCDAx`/`SCSPx`/`SCCx`/`SCCFGx`/`SCMPCx`/`SCMBSx`）不可用，访问 `SCPx` 必须返回 `GEV_STATUS_ACCESS_DENIED`〔Appendix C, p.407–408; R-671cd〕；
  - GVSP 模式下（`streaming_protocol = 0`）：访问 `RSCCTLx`/`RSCCKEYx` 等 GVRSP 寄存器返回 `GEV_STATUS_ACCESS_DENIED`（或 `INVALID_ADDRESS`）〔§11.12, p.87; CR-673cd; CR-684cd〕。

---

## 6. 要点回顾与自测

- **核心联系**：GVRSP 是构建在 RoCEv2 `RC + SEND` + `QP1/A11 CM` 之上的视觉流应用层协议，与基于 UDP `3956` 的 GVCP 控制面共享同一张融合以太网网卡。
- **核心复用边界**：主机侧 100% 复用商用 RNIC 与标准 OS RDMA 栈；相机侧复用 RoCEv2 的封装、ICRC、RC SEND 传输可靠性和 QP1 CM，可大幅裁剪 RDMA WRITE/READ/ATOMIC、MTT/R_Key 内存引擎与 SRQ。

<details><summary>自测：为什么 GVRSP 流通道在 Bootstrap 寄存器里不再有 SCDAx（目的 IP）和 SCPx（目的端口）？</summary>

在 GVRSP 中，Stream Channel 只是一个 GenDC 容器的逻辑分组，不包含物理网络属性〔GEV §29.1, p.212〕；物理寻址（源/目的 IP 编码为 GID、目的 MAC、QPN、UDP 源端口、Path MTU）全部下沉到了每个 GenDC Flow 对应的 RoCEv2 RC QP 上，通过 CM 握手（REQ/REP/RTU）协商并下发到 QP 的 Address Vector 中。

</details>
