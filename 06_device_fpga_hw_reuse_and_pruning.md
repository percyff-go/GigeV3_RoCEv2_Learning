# 06. 设备/相机侧 FPGA 与 ASIC 硬件复用与极致裁剪指南

> **摘要**：如果说主机侧可以买现成商用 RNIC，那么**相机/发送端（GVRSP Transmitter，通常基于 FPGA 或视觉 SoC）**才是决定成本、功耗与开发周期的关键战场。GigE Vision 3.0 的设计目标之一就是“让 RoCEv2 对设备端硬件实现的影响最小”〔GEV §27.2 目标 5〕。本文对照标准 RNIC 架构与 [Open_RDMA_Learning](https://github.com/percyff-go/Open_RDMA_Learning) 所剖析的四大开源 FPGA 仓库（`corundum-RDMA-`、`fpga-network-stack`、`100G-verilog-RoCEv2-lite`、`open-rdma-rtl`），逐模块给出**相机侧的复用清单、大刀阔斧的裁剪清单、必须新增的 4 个 GVRSP 模块**，以及直接可落地的源码级改造路线。
>
> **参考依据**：
> - GigE Vision 3.0：`§27.2`（p.206）、`§29–33`（p.211–240）、`§36.71–36.78`（p.341–347）
> - RoCEv2-KB：`06-hardware-implementation/01-rnic-architecture.md`、`05-fpga-implementation-notes.md`
> - Open_RDMA 知识库：`06_from_corundum_to_rdma_rocev2.md`、`08_rocev2_rtl_protocol_stack_fpga_network_stack.md`、`09_rocev2_systemverilog_icrc_dcqcn_cm.md`、`10_open_rdma_modern_rnic_architecture.md`

---

## 1. 通用 RNIC vs GVRSP 相机 FPGA：为什么可以砍掉 60%+ 硬件复杂度？

一张全功能商用 RoCEv2 RNIC（如 NVIDIA ConnectX）之所以极其庞大，是因为它必须同时支撑主机侧数万条 QP、PCIe Gen4/5 复杂 DMA、离散 4KB 虚拟内存页表（MPT/MTT/TLB）、双向 `WRITE`/`READ`/`ATOMIC`、`SRQ`、`XRC`、多租户虚拟化。

而一台 **GigE Vision 3.0 相机（GVRSP Transmitter）** 是高度特化的嵌入式流媒体发送设备：
1. **单向高速推流 + 极低速上行**：数据面 99.99% 带宽是相机→主机的 **`RC SEND`**；反向只有极低速率、4 字节为主的上行消息（`MSG_CREDITS`/`MSG_TRIGGER`）和主机回传的 66B `ACK/NAK/CNP`；
2. **数据来自传感器/ISP/片外 DDR 帧缓存，而非 PCIe 主机离散虚拟页**；
3. **QP 数量极少**：通常仅 1～16 个 GenDC Flow（即 1～16 条 QP），全部 QPC 放进几块片上 BRAM/寄存器即可，根本不需要复杂的片外 ICM Context Cache！

```mermaid
%%{init: {"theme": "base", "themeVariables": {"darkMode": true, "background": "#0d1117", "primaryColor": "#1e293b", "primaryTextColor": "#f8fafc", "primaryBorderColor": "#38bdf8", "secondaryColor": "#1e3a5f", "secondaryTextColor": "#f8fafc", "secondaryBorderColor": "#60a5fa", "tertiaryColor": "#0f172a", "tertiaryTextColor": "#e2e8f0", "tertiaryBorderColor": "#64748b", "lineColor": "#38bdf8", "textColor": "#f8fafc", "titleColor": "#f8fafc", "edgeLabelBackground": "#1e293b", "clusterBkg": "#0f172a", "clusterBorder": "#475569"}}}%%
flowchart LR
    subgraph CAM_APP["➕ GVRSP 专属新增层（硬件 + 嵌入式 MCU/软核）"]
        SENSOR["Sensor / ISP / DDR 帧缓冲"]
        GENDC["1. GenDC 封装 + BLT 切片器<br/>Container Id / 短包补齐 / Duplicate"]
        CREDIT["2. GVRSP 状态机 + Container Credit<br/>SE 门控 / Flow 0 上行解码"]
        GVCP_FW["3. MCU/软核：GVCP(UDP 3956) + Bootstrap(RSCxxx)<br/>+ 4. QP1 IB CM(A11 + GEV_RDMA) 状态机"]
    end

    subgraph ROCE_CORE["✅ 复用精简 RoCEv2 硬件核（仅 RC SEND + ACK + QP1 旁路）"]
        QPC["片上微型 QPC 表（BRAM, 4~32 条 QP）"]
        TX_SEG["TX PMTU 切片 + BTH 生成（0x00/01/02/04）<br/>PSN 递增 / AckReq / LSN 信用门控"]
        RETX["Go-Back-N 重传缓冲（URAM/DDR）<br/>+ 传输定时器 + RNR 退避"]
        TX_ICRC["IPv4/UDP(4791) 封装 + 并行 ICRC 生成"]
        RX_PAR["RX 解析 + 并行 ICRC 校验 + 分流器<br/>（UDP 3956 → GVCP / QP1 → CM / Data QP → RC）"]
        RX_RC["精简 RX RC 引擎：<br/>① ACK/NAK/AETH 信用提取 → 驱动 RETX<br/>② 极简 SEND Responder → 收上行消息回正面 ACK<br/>③ 可选 ECN/CNP → DCQCN 限速"]
    end

    MAC["✅ 复用：10G/25G/100G MAC/PCS + 802.1Qbb PFC + 1588 PTP"]

    SENSOR --> GENDC --> TX_SEG
    CREDIT -. "允许发块 / 减 Credit" .-> GENDC
    GVCP_FW -. "Modify QP / RSCCKEYx / SE / 心跳释放" .-> QPC
    GVCP_FW <-->|"UDP 3956 & QP1 MAD"| RX_PAR
    GVCP_FW -->|"UDP 3956 & QP1 REP/REJ/DREQ"| MAC
    QPC <--> TX_SEG
    QPC <--> RX_RC
    TX_SEG --> RETX --> TX_ICRC --> MAC
    MAC --> RX_PAR --> RX_RC
    RX_RC -->|"ACK/NAK/RNR"| RETX
    RX_RC -->|"Flow 0 上行载荷"| CREDIT
    RX_RC -->|"生成上行正面 ACK"| TX_ICRC
```

---

## 2. RNIC 硬件模块逐项评估：复用 vs 彻底裁剪 vs 新增

对照 `RoCEv2-KB/06-hardware-implementation/01-rnic-architecture.md` 的全功能 RNIC 框图，对每个模块做出明确的相机侧工程裁决：

### 2.1 ✅ 必须复用/保留的 RoCEv2 硬件模块

| 模块 | 相机侧实现要求 | 硬件要点（来自 `RoCEv2-KB/06` & `Open_RDMA`） |
|---|---|---|
| **以太网 MAC/PCS + PFC** | 复用 10G/25G/100G 硬核 MAC（如 CMAC/MRMAC/E-Tile）+ **802.1Qbb PFC** | 共享给 GVCP 与 GVRSP；按 UDP dport `3956` vs `4791` 分流；建议支持 IEEE 1588 PTP 硬件时间戳（复用给 GenDC/GVCP 时间戳） |
| **并行 ICRC 生成与校验** | 必须满足 CA17-22（64-bit 全 1 前缀种子 `0xDEBB20E3` + 可变字段置 1 掩码） | 100G 用 512-bit 并行 XOR 树 + **补零回卷处理 `tkeep` 尾拍**；**切记按 IP/UDP 长度截断，排除 62B 空 SEND Only 的 2B Eth Pad**！ |
| **微型片上 QPC 表** | 仅需 4～32 条 QP（每 Flow 一条），每条约 64～128 B | 全放片上 BRAM/寄存器，零片外访问延迟；保存 `State`、`DestQP`、`AV(DMAC/DIP/UDP Sport/DSCP/PCP/PMTU)`、`SQ_PSN`、`Unacked_PSN`、`ePSN`、`MSN`、`LSN`、`Timeout/Retry/RNR` |
| **TX PMTU 分段与 BTH 生成** | 仅需 `RC SEND First/Middle/Last/Only`（`0x00/01/02/04`） | **无 RETH/ImmDt/IETH/AtomicETH**！First/Middle 严格等长 `PMTU`，Last/Only 按需填 0..3B Pad 并置 `BTH.PadCnt`；按间隔与末包置 `AckReq` |
| **Go-Back-N 重传与定时器** | 维护未确认 PSN 窗口，处理 `NAK-PSN Seq Error`、传输超时与 `RNR NAK` 32 档退避 | **相机天然优势**：重传数据可直接从相机片外帧缓存 DDR 重读（记下每包对应帧缓地址即可），或放专用 URAM/HBM 环形重传缓存（只需覆盖 `2 × BDP`，100G @ 50 µs 约需 1～2 MB！） |
| **AETH 解析与 L4 端到端信用** | RX 解析主机发回的 `OpCode 0x11`（ACK/NAK/RNR NAK），提取 `PSN`、`MSN` 与 `Syndrome[4:0]` 信用编码 | 按 IBTA `C9-161` 计算 `LSN = MSN + Credit`，满足 GEV Table 31-1 两端支持端到端流控的要求 |
| **极简 RX SEND Responder** | 仅用于接收各 Flow 上 `≤ RSCUMAXx` 的上行消息并回正面 ACK（`CR-653st`） | 无需复杂主机 DMA！片上配一个小环形缓冲（如每 Flow 16～64 槽 × `RSCUMAXx` 字节，典型仅几 KB BRAM），永远保持充足空槽，收到即写槽 + 更新 `ePSN`/`MSN` + 回正面 ACK；Flow 0 交上行解析器，其他 Flow 直接丢弃回收槽位 |
| **QP1（GSI）异常旁路通道** | 把 `UDP 4791 + OpCode 0x64 + DestQP=1 + Q_Key=0x80010000` 的 256B MAD 送到 MCU/软核，并允许软核注入发送 | 低速控制面（每秒最多几十包），走 AXI-Lite/FIFO 交嵌入式 CPU 跑 CM 状态机最划算 |
| **RCM（ECN/CNP/DCQCN）** *(可选但强推)* | 若多相机汇聚经交换机，强烈建议保留 RP（收 CNP `0x81` 按 QP 降速与定时升速） | 仅几百 LUT（如 `RoCE_dcqcn.sv` 10-bit 定点电路）；若完全裁剪，按 CA17-5 **必须**把出站 IP ECN 恒置 `00` |

### 2.2 ✂️ 可以在相机侧彻底裁剪的复杂 RNIC 模块（巨大收益！）

| 被裁剪的通用 RNIC 模块 | 为何 GVRSP 相机完全不需要 | 节省的 FPGA 资源与工期 |
|---|---|---|
| ❌ **RDMA WRITE / READ / ATOMIC 全套引擎** | GVRSP 只用 `RC + SEND`；不需 `RETH`/`AtomicETH`/`AtomicAckETH`、不需 Read Responder 队列、不需 Atomic 8B 重复结果缓存、不需 READ 宽松排序门控 | 省掉 ~40% 传输层状态机与缓存逻辑 |
| ❌ **MPT / MTT / MW / 多级虚拟页表 TLB / R_Key 树** | 相机发图直接读连续/线性物理帧缓（Sensor→DDR→AXI-Stream），不向对端暴露主机 VA/R_Key，也不处理对端发来的远端 VA 写/读请求 | 省掉海量片上 BRAM/CAM、TLB 缺失处理与复杂内存权限流水线 |
| ❌ **PCIe Host DMA / UAR Doorbell / Linux `ib_uverbs`** | 独立工业相机无 PCIe 主机接口（若是 PCIe 采集卡/仿真发图卡另算）；由内部流控与帧同步信号直接驱动发包 | 省掉整套 PCIe TLP/Segmented RAM/MSI-X/门铃解析子系统 |
| ❌ **SRQ（共享接收队列）与 XRC / UC / RD** | GVRSP 显式禁用 SRQ（CR-662sr），且仅用 RC（及 QP1 UD） | 省掉 SRQ 信用特殊分支、RD EE 上下文、XRC 域查找 |
| ❌ **片外 ICM 上下文缓存与淘汰机制** | 相机仅需个位数～数十条 QP，无需数万 QP 的 LRU Cache 与 DDR 换入换出 | 省掉最容易出死锁和读写冒险的 QPC Cache 一致性逻辑 |
| ❌ **CM 主动建链、Peer-to-Peer、SIDR、APM** | 相机在建链阶段永远是 CM **被动方**（只收 REQ 回 REP/REJ，但建链后需能发 DREQ），无需 SIDR 与 LAP/APR/SAP/SPR 路径迁移 | CM 固件代码量缩减 >60% |

### 2.3 ➕ 相机侧必须新增的 4 个 GVRSP 专属适配模块

1. **GVCP 扩展引导寄存器与协议互斥控制器**：实现 `0x092C`/`0x0960` 协议选择（有流打开返 `BUSY`）、`SCEBAx` 间接区（`SCGDAx/S`, `SCGFTAx/S`, `RSCCTLx`～`RSCCKEYx`）、跨模式访问返回 `ACCESS_DENIED`，以及心跳超时联动复位。
2. **GenDC 封装与 Buffer Layout Table 硬件切片器**：根据冻结的 BLT，将传感器/DDR 帧数据切分为严格数量的 SEND 消息（每消息发给 TX_SEG 一个 `(qpn, msg_len, data_stream)` 事务）；维护连接时归 0、丢块跳号的 GenDC Container `Id`；实现短/空包补齐（CR-618st）、严禁超长截断（CR-619st）与首 Buffer Duplicate / 中止发空 Duplicate（R-626st / CR-629st / CR-630st）。
3. **GVRSP Stream Channel 三态状态机与 Container Credit 控制器**：管辖 `Configuration / Stream Enabled / Stream Interrupted`；校验全部 Flow 建链才允许 `SE=1`；解析 Flow 0 上行 `MSG_CREDITS`（加计数、溢出超 `RSCCMAXx` 触发全 QP 发 DREQ，CR-660st）、`MSG_TRIGGER`（立即脉冲触发硬件 `LinkTrigger0..23`）；在块边界检查 `credit > 0` 决定发块还是整块丢弃。
4. **QP1 IB CM + Annex A11 + `GEV_RDMA` 固件代理**：监听 QP1 收到 256B CM MAD，按第 04 篇的三层校验逻辑校验 ServiceID（`0x0000000001060F74`）、A11 36B 头、`GEV_RDMA` 20B 头与 `RSCCKEYx`，驱动硬件 QPC 迁入 `INIT→RTR→RTS`，实现 `TimeWait` 与表 31-2/31-3 断开清理流程。

---

## 3. 直接对接 `Open_RDMA` 四大开源 FPGA 仓库的落地复用路线

在 [Open_RDMA_Learning](https://github.com/percyff-go/Open_RDMA_Learning) 所剖析的 4 个主流开源 FPGA 仓库中，哪一个最适合拿来改造成 **GigE Vision 3.0 相机侧（GVRSP Transmitter）**？下表给出精准选型与改造清单：

| 开源仓库 | 原始定位 | 与 GVRSP 相机的契合度 | 可直接复用的核心 RTL / 模块 | 改造为 GVRSP 相机必须做的调整 |
|---|---|---|---|---|
| **`100G-verilog-RoCEv2-lite`** *(CERN, 纯 SV)* | **高速数据采集单向流式发送**（TX-Only + RX ACK/NAK/CNP，实测互通商用 `mlx5`） | ⭐⭐⭐⭐⭐ **最高！架构基因几乎天生契合相机推流！** | • `rtl/icrc_insert/`（`axis_mask_fields_icrc.v` + `axis_RoCE_icrc_insert.v`，已验证 `mlx5` 互通）<br>• `rtl/tx_engine/`（`axis_packet_framer`、`RoCE_tx_header_producer`、`RoCE_retransmission_module` 含 URAM/HBM 重传与 32 档 RNR 定时器）<br>• `rtl/rx_engine/RoCE_udp_rx_ack_cnp`（ACK/NAK/CNP 解析）<br>• `rtl/utils/RoCE_dcqcn.sv`（10-bit 定点硬件 DCQCN） | 1. **替换 CM**：原 `udp_RoCE_connection_manager` 是自定义 UDP `0x4321`，必须替换为 **QP1 MAD 旁路 + MCU 运行标准 IB CM（A11 + `GEV_RDMA`）**；<br>2. **补齐极简 RX SEND Responder**：在 RX 侧增加对 `RC SEND`（`0x00..0x04`）上行消息的接收槽与正面 ACK 回传（满足 `CR-653st`）；<br>3. **裁掉 RETH/ImmDt** 并前端挂载 **GenDC + BLT 切片器与 Credit 控制器**；<br>4. **补齐 AETH 端到端信用门控**与 62B 空 SEND Only 的 Eth Pad 截断检查。 |
| **`fpga-network-stack`** *(ETHZ, HLS C++)* | 全双工 100G RoCEv2 硬件协议栈（实测互通 ConnectX） | ⭐⭐⭐⭐ **高**（全双工天然含 RX SEND，且代码直接注 IBTA 页码） | • `hls/crc/crc.cpp`（`0xDEBB20E3` 种子 + ICRC 掩码）<br>• `hls/ib_transport_protocol/`（`state_table`、`msn_table`、`conn_table`、`transport_timer`、`retrans_timer`、`rx_ibh_fsm`、`tx_pkg_arbiter`） | 1. 删减 `RDMA_WRITE`/`RDMA_READ`/`ATOMIC` 分支释放大量 LUT/BRAM；<br>2. 补齐 QP1 UD MAD 分流旁路，接软核运行 IB CM + GVCP；<br>3. 增加 AETH E2E Credit 门控与 DCQCN（原仓不含 DCQCN）；<br>4. 前端接 GenDC + BLT 切片器。 |
| **`corundum-RDMA-`** *(原版 Corundum NIC)* | 100G 开源 FPGA 以太网 NIC 底座（不含 RoCEv2） | ⭐⭐⭐ **适合做主机侧自研抓图卡 / PCIe GVRSP 接收卡底座** | • `mqnic_l2_egress/ingress`（**IEEE 802.1Qbb PFC**）<br>• `mqnic_ptp`（**96-bit IEEE 1588 PTP 硬件时钟**）<br>• `mqnic_app_block` 插件流式钩子（挂载 `RoCEv2-lite`）<br>• 10G/25G/100G MAC 与 PCIe DMA | 原版不含任何 RoCEv2 逻辑；可作为**底盘**，在 `mqnic_app_block` 中挂载裁剪版 `RoCEv2-lite` 或 `fpga-network-stack` 实现融合网卡（普通以太网走原生 Corundum 跑 GVCP，UDP 4791 走 App Block 跑 GVRSP）。 |
| **`open-rdma-rtl`** *(OpenRDMA-flow, BSV)* | AI 万卡集群新一代多路径乱序 RNIC（M0–M11） | ⭐⭐ **参考学习为主**（过于偏重主机端 MTT/SACK/多路径） | • `M2`（PMTU 切片）、`M9–M11` 软硬件协同重传思路 | 其核心亮点是主机侧多页表 `PgtTable(MTT)`、包级乱序 `SACK`（非标准 IBTA 行为，商用 `mlx5`/Windows `NDSPI` 主机侧并不与其私有 SACK 互通），**不适合直接用作对接商用主机的 GVRSP 相机协议栈**。 |

---

## 4. 要点回顾与自测

1. 相机侧（GVRSP Transmitter）只需实现 RoCEv2 RNIC 的一个极简子集：**RC SEND（TX + 极简 RX Responder）+ ACK/NAK/E2E Credit + ICRC + QP1 软核 CM + 可选 DCQCN**，可彻底砍掉 RDMA WRITE/READ/ATOMIC、MPT/MTT/TLB、SRQ、ICM Cache 和 PCIe Host 接口。
2. 在 `Open_RDMA` 四个开源项目中，CERN 的 **`100G-verilog-RoCEv2-lite`**（面向高速数据采集、纯 SV、自带 ICRC/重传/DCQCN 且实测互通 `mlx5`）与 ETHZ 的 **`fpga-network-stack`**（全双工 HLS）最适合作为相机侧 GVRSP 硬件起手底座。

<details><summary>自测：如果直接把 CERN 的 100G-verilog-RoCEv2-lite 移植到 GigE Vision 3.0 相机 FPGA 上，必须补齐哪两个核心协议缺口才能与标准 Linux/Windows GVRSP 主机互通？</summary>

1. **连接管理替换**：`RoCEv2-lite` 原生使用自定义 UDP 端口 `0x4321` 的建链状态机，无法与标准主机 `librdmacm` / `NDSPI` 互通；必须改为 **QP1（GSI）UD MAD 旁路 + 软核运行标准 IB CM（Annex A11 ServiceID `0x0000000001060F74` + 20B `GEV_RDMA` 私有数据）**。
2. **补齐极简 RX SEND Responder**：`RoCEv2-lite` 原生 RX 只解析 ACK/NAK/CNP，不接收对端发来的 `RC SEND`；而 GVRSP 主机必须经 Flow 0 上行发送 `RC SEND` 封装的 `MSG_CREDITS`（及 `MSG_TRIGGER`），且相机必须对所有 Flow 上 `≤ RSCUMAXx` 的上行消息回复正面 ACK（`CR-653st`）。

</details>
