# GigE Vision 3.0 与 RoCEv2 关联与复用知识库

> **定位**：面向工业视觉主机 SDK/驱动工程师、相机 FPGA/ASIC 硬件工程师与网络部署工程师的**跨规范桥接知识库**，系统剖析 **GigE Vision 3.0（GVRSP）如何运行在 RoCEv2 网卡上**——精确界定哪些能力直接复用 RoCEv2/IBTA 标准、哪些只取子集、哪些必须裁剪或禁止、哪些需新增 GVRSP 专属适配层。
>
> **一手资料与关联知识库**：
> - **GigE Vision 3.0**：《GigE Vision™ Specification, Version 3.0.00》（A3 Vision & Imaging）→ 配套知识库 [percyff-go/GigeV3_Learning](https://github.com/percyff-go/GigeV3_Learning)
> - **RoCEv2 / IBA**：《InfiniBand Architecture Specification Vol.1 Release 1.4》（Annex A17 RoCEv2、Annex A11 RDMA IP CM、Ch9/10/11/12/13/17）→ 配套知识库 [percyff-go/Rocev2_Learning](https://github.com/percyff-go/Rocev2_Learning)
> - **开源 FPGA RNIC/NIC 实现**：`corundum-RDMA-`、`fpga-network-stack`、`100G-verilog-RoCEv2-lite`、`open-rdma-rtl` → 配套知识库 [percyff-go/Open_RDMA_Learning](https://github.com/percyff-go/Open_RDMA_Learning)

---

## 一句话核心结论

**GigE Vision 3.0 并没有重造一个 RDMA 传输协议，而是采用“控制面保持原样 + 数据面精准复用 RoCEv2 子集”的架构**：
- **控制面与消息通道（GVCP）** 仍走普通以太网 + IPv4 + UDP（端口 `3956`），与 RoCEv2 解耦；
- **流数据面（GVRSP）** 直接复用标准 RoCEv2 的 **`RC（Reliable Connection）+ SEND`（双向双边语义）** + **QP1/MAD/Annex A11 IP CM**，完全复用了商用 RoCEv2 网卡的硬件分段、ICRC、PSN 保序、ACK/NAK/Go-Back-N 重传与内核旁路零拷贝，并用 **GenDC + Buffer Layout Table + Flow 0 上行容器 Credit** 取代了传统 GVSP 的 20B 包头、Leader/Trailer 与 `PACKETRESEND_CMD`；
- **主机侧**可 100% 复用现成商用 RNIC 与标准 OS RDMA 软件栈（Linux `libibverbs`/`librdmacm`、Windows `NDSPI`）；**相机/设备侧（FPGA/ASIC）**只需实现完整 RoCEv2 RNIC 的一个**极度精简子集**（无需 RDMA WRITE/READ/ATOMIC、无需复杂 MPT/MTT 页表、无需 SRQ），再叠加 GVRSP 寄存器与 GenDC 切片适配层即可互通。

---

## 全景分层与复用总览

```mermaid
%%{init: {"theme": "base", "themeVariables": {"darkMode": true, "background": "#0d1117", "primaryColor": "#1e293b", "primaryTextColor": "#f8fafc", "primaryBorderColor": "#38bdf8", "secondaryColor": "#1e3a5f", "secondaryTextColor": "#f8fafc", "secondaryBorderColor": "#60a5fa", "tertiaryColor": "#0f172a", "tertiaryTextColor": "#e2e8f0", "tertiaryBorderColor": "#64748b", "lineColor": "#38bdf8", "textColor": "#f8fafc", "titleColor": "#f8fafc", "edgeLabelBackground": "#1e293b", "clusterBkg": "#0f172a", "clusterBorder": "#475569"}}}%%
flowchart TB
    subgraph L7["L7 应用与视觉协议层（GigE Vision 3.0 新增/保留）"]
        GVCP["GVCP 控制/消息通道<br/>设备发现 / XML / CCP 心跳 / RSCxxx 寄存器"]
        GVRSP_DATA["GVRSP 下行流数据<br/>GenDC 容器 + Buffer Layout Table + 首包 Duplicate"]
        GVRSP_UP["GVRSP 上行控制（仅 Flow 0）<br/>MSG_CREDITS / MSG_TRIGGER / 自定义"]
        GVRSP_CM["GVRSP CM 私有数据<br/>GEV_RDMA 签名 + SC/FlowID + RSCCKEYx"]
    end

    subgraph RDMA["IBTA / RoCEv2 传输与连接层（直接复用标准子集）"]
        IB_RC["IB RC + SEND（OpCode 0x00/01/02/04 + 0x11 ACK）<br/>PSN / ACK-NAK / Go-Back-N / E2E Credit / ICRC"]
        IB_CM["IB CM over QP1（UD 0x64 + DETH + MAD 0x07）<br/>Annex A11 ServiceID 0x0000000001060F74"]
        HOST_SW["主机标准栈：Linux rdma-core / Windows NDSPI<br/>（内核旁路 + MR 零拷贝，禁用 SRQ）"]
    end

    subgraph NET["共享以太网 / IP / UDP 基础设施（双面共存复用）"]
        UDP_3956["UDP 端口 3956（普通 OS 协议栈）"]
        UDP_4791["UDP 端口 4791（RoCEv2 硬件卸载）"]
        IP_ETH["IPv4 / ARP / 以太网 MAC-PHY / IEEE 1588 PTP<br/>无损网络：802.1Qbb PFC + DSCP/ETS + ECN/CNP(DCQCN)"]
    end

    GVCP --> UDP_3956 --> IP_ETH
    GVRSP_DATA --> HOST_SW
    GVRSP_UP --> HOST_SW
    HOST_SW --> IB_RC --> UDP_4791 --> IP_ETH
    GVRSP_CM --> IB_CM --> UDP_4791
```

---

## 目录结构与专题导航

| 编号 | 文件 | 核心内容 | 适合读者 |
|---:|---|---|---|
| 01 | [01_architecture_and_reuse_matrix.md](01_architecture_and_reuse_matrix.md) | 总体分层架构、GVCP/GVRSP 双面共存关系、**L1–L7 复用/裁剪/禁止/新增四象限总矩阵**、多网口与共享硬件资源 | 全体工程师（必读总纲） |
| 02 | [02_packet_format_and_encapsulation.md](02_packet_format_and_encapsulation.md) | 线上逐字节封装拼接（RC SEND、空包触发以太网 64B Pad、ACK/AETH、Flow 0 上行消息、QP1 CM REQ/REJ 含 A11+`GEV_RDMA`）、PMTU 与线速效率、GVSP 头/Leader/Trailer 替代映射 | 协议/抓包/RTL 工程师 |
| 03 | [03_transport_reliability_and_flow_control.md](03_transport_reliability_and_flow_control.md) | 为何选 RC+SEND 而非 RDMA WRITE、PSN/ACK/NAK/Go-Back-N 替代应用重传、**两级流控（IB E2E Credit × GVRSP Container Credit）**、禁 SRQ 与 IBTA C9-150.2.1 闭环、CR-653st 保护 RC QP 状态机 | 协议/SDK/FPGA 工程师 |
| 04 | [04_cm_and_gvcp_control_plane_bridge.md](04_cm_and_gvcp_control_plane_bridge.md) | GVCP 引导寄存器 × IB CM 状态机 × QP 7 态三方联动、ServiceID 与 `RSCCKEYx` 鉴权桥接、**三层 REJ 原因码**（IB 通用 / A11 IP CM / GEV Consumer Reject）、优雅关闭与心跳超时释放 | SDK/相机固件工程师 |
| 05 | [05_host_nic_and_software_stack_reuse.md](05_host_nic_and_software_stack_reuse.md) | 主机侧商用 RoCEv2 网卡与 OS 栈复用（Linux `libibverbs`/`librdmacm`、Soft-RoCE `rdma_rxe`、Windows `NDSPI`）、GVRSP 动作↔Verbs API 映射、MR 预注册与零拷贝 GenDC 拆分接收骨架 | 主机 SDK / GenTL 工程师 |
| 06 | [06_device_fpga_hw_reuse_and_pruning.md](06_device_fpga_hw_reuse_and_pruning.md) | 相机/发送端 FPGA/ASIC 硬件复用与极致裁剪：逐模块评估 RNIC 复用与裁剪收益，给出 4 个新增 GVRSP 硬件模块设计，并**直接映射 `Open_RDMA` 四大开源 FPGA 仓库的落地复用路线** | FPGA / ASIC / 相机硬件工程师 |
| 07 | [07_network_qos_deployment_and_pitfalls.md](07_network_qos_deployment_and_pitfalls.md) | 补齐 GEV 3.0 规范未涵盖的 RoCEv2 实战雷区：多相机 Incast 与 802.1Qbb PFC（**GVCP 心跳隔离原则**）、ECN/CNP/DCQCN、DF=1 与 MTU 规划、LAG 乱序陷阱 vs ML/ECMP、PTP 1588 复用、IPv4/IPv6 断层、Wireshark 排障对照 | 系统集成/网络/测试工程师 |

---

## 推荐阅读路线

```mermaid
%%{init: {"theme": "base", "themeVariables": {"darkMode": true, "background": "#0d1117", "primaryColor": "#1e293b", "primaryTextColor": "#f8fafc", "primaryBorderColor": "#38bdf8", "secondaryColor": "#1e3a5f", "secondaryTextColor": "#f8fafc", "secondaryBorderColor": "#60a5fa", "tertiaryColor": "#0f172a", "tertiaryTextColor": "#e2e8f0", "tertiaryBorderColor": "#64748b", "lineColor": "#38bdf8", "textColor": "#f8fafc", "titleColor": "#f8fafc", "edgeLabelBackground": "#1e293b", "clusterBkg": "#0f172a", "clusterBorder": "#475569"}}}%%
flowchart LR
    A["01 架构与复用矩阵"] --> B["02 报文格式与封装"]
    B --> C["03 传输可靠性与两级流控"]
    C --> D["04 CM 与 GVCP 控制面桥接"]
    D --> E["05 主机网卡与软件栈复用"]
    D --> F["06 设备 FPGA 硬件复用与裁剪"]
    E --> G["07 网络 QoS 与工程避坑"]
    F --> G
```

| 角色 | 优先路线 | 核心关注 |
|---|---|---|
| **主机 SDK / GenTL 开发者** | `01` → `03` → `04` → `05` → `07` | 商用 RNIC 零修改复用、`librdmacm` + `libibverbs` / `NDSPI` 映射、零拷贝 BLT 接收、禁 SRQ、Soft-RoCE 原型开发 |
| **相机 FPGA / 嵌入式固件开发者** | `01` → `02` → `03` → `04` → `06` | 相机侧 RoCEv2 最小可运行子集、哪些 RNIC 模块可大刀阔斧裁剪、QP1 软核 CM、ICRC/PSN/重传缓存与 `Open_RDMA` 源码复用 |
| **系统架构 / 网络与测试工程师** | `01` → `02` → `07` | 多相机 Incast 下 PFC/ECN 配置、GVCP 心跳隔离、MTU(1500 vs 4200/9000) 换算、LAG 陷阱、Wireshark 抓包排障 |

---

## 跨规范阅读约定与最大易错点提醒

> [!WARNING]
> **跨规范最易踩坑点——位编号约定完全相反！**
> - **GigE Vision 3.0 规范**采用 **MSB-first**：32 位字的 **bit 0 是最高位（`0x80000000`）**，**bit 31 是最低位（`0x00000001`）**。例如 `RSCCTLx.stream_enable`（bit 0）= `0x80000000`，REJ `IFID`（bit 31）= `0x00000001`，`buffer[0].duplicate`（bit 31）= `0x00000001`。
> - **IBTA / RoCEv2 规范（含 Annex A11 / A17）**在多数字段图中采用 **LSB-first（bit 31 为 32 位字最高位，bit 0 为最低位）**，部分 MAD 表格用 `Byte[Bit]`（字节内高位起算）。
> - **字节序一致**：两套规范的线上多字节字段、引导寄存器、CM Private Data、Buffer Layout Table、GVRSP 上行消息**全部使用大端序（网络字节序）**；但 **ICRC（CRC-32）** 在以太网线上按字节反射/小端字节输出（与以太网 FCS 一致）。
> - 本知识库在涉及位号时，一律同时标明规范原位号与 **32 位十六进制掩码**，杜绝歧义。

| 标记 | 含义 |
|---|---|
| `〔GEV §X, p.Y; CR-NNN〕` | GigE Vision 3.0 规范章节、PDF 页码与需求编号（对应 [GigeV3_Learning](https://github.com/percyff-go/GigeV3_Learning)） |
| `〔IBTA §X, p.Y; CA17-N / C9-N〕` | InfiniBand Vol.1 Rel 1.4 章节、页码与合规条款（对应 [Rocev2_Learning](https://github.com/percyff-go/Rocev2_Learning)） |
| `〔Open_RDMA: ...〕` | 对照开源 FPGA NIC/RNIC 实现与知识库（[Open_RDMA_Learning](https://github.com/percyff-go/Open_RDMA_Learning)） |
| `〔工程推论〕` / `〔业界实践〕` | 基于双边规范推导出的工程落地结论或主流软硬件栈行为，非单一规范原文 |
