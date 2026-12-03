# 02. 线上报文格式、字段拼接与 GVSP 替代映射

> **摘要**：GigE Vision 3.0 规范未展开 RoCEv2 的底层字节布局，而 IBTA 规范不涉及 `GEV_RDMA` 私有数据与上行消息。本文将两本规范的报文结构**逐字节拼合**，给出 GVRSP 在以太网线路上真实传输的 **5 类报文完整帧布局**、**零长度 SEND 触发以太网 64B 填充**的跨规范联动细节、PMTU/线速效率换算，以及传统 GVSP 协议头与 Leader/Trailer 是如何被 RoCEv2 字段逐一替代的。
>
> **双边规范出处**：
> - GigE Vision 3.0：`§24`（p.172–185，GVSP 对比）、`§29.2–29.4`（p.212–219）、`§31.1–31.4`（p.223–230）、`§32.1–32.3`（p.234–237）
> - IBTA Vol.1：`§A17.3`（CA17-1…CA17-24, p.1931–1936）、`§A11.4–A11.5`（Table 596/597, p.1849–1852）、`§9.2–9.4`（Table 38, p.257–271）、`§12.6`（Table 106–113, p.717–729）、`§13.4`（p.780–784）
> - 关联知识库：[Rocev2_Learning: 01-packet-format/01-frame-layout.md](https://github.com/percyff-go/Rocev2_Learning/blob/main/01-packet-format/01-frame-layout.md)、[04-connection-management/02-ip-cm-and-rdma-cm.md](https://github.com/percyff-go/Rocev2_Learning/blob/main/04-connection-management/02-ip-cm-and-rdma-cm.md)、[04-connection-management/03-mad-and-gsi.md](https://github.com/percyff-go/Rocev2_Learning/blob/main/04-connection-management/03-mad-and-gsi.md)

---

## 1. GVRSP 实际用到的 RoCEv2 OpCode 极简集合

IBTA Vol.1 Table 38 定义了数十种 OpCode，但 **GigE Vision 3.0 GVRSP 全生命周期在线路上真正使用的 RoCEv2 OpCode 只有以下 6 个（不含拥塞控制 CNP 仅 5 个）**：

| BTH.OpCode | 名称 | 服务类型 | 扩展头 | 在 GVRSP 中的角色 |
|---|---|---|---|---|
| **`0x00`** | `RC SEND First` | RC | 无（0 B） | 多包数据 buffer 或长自定义上行消息的首包（负载 **恰好 = PMTU**，`PadCnt=0`）〔IBTA C9-69〕 |
| **`0x01`** | `RC SEND Middle` | RC | 无（0 B） | 多包数据 buffer 的中间包（负载 **恰好 = PMTU**，`PadCnt=0`）〔IBTA C9-69〕 |
| **`0x02`** | `RC SEND Last` | RC | 无（0 B） | 多包数据 buffer 的末包（负载 `1 ~ PMTU`，`PadCnt = 0..3`）〔IBTA C9-71〕 |
| **`0x04`** | `RC SEND Only` | RC | 无（0 B） | 单包数据 buffer（`0 ~ PMTU`）；**零长度空 buffer / 空 duplicate**（0 B）；**上行 `MSG_CREDITS` / `MSG_TRIGGER`**（4 B）〔IBTA C9-70; GEV §29.2, §32〕 |
| **`0x11`** | `RC Acknowledge` | RC | **AETH（4 B）** | 双向可靠性确认：ACK（捎带端到端信用 + MSN）、RNR NAK、NAK（PSN 序号错 / 非法请求等）〔IBTA §9.7.5.2〕 |
| **`0x64`** | `UD SEND Only` | UD（仅 QP1） | **DETH（8 B）** | 仅用于 **QP1（GSI）** 传输 256B IB CM MAD（`REQ/REP/RTU/REJ/MRA/DREQ/DREP`）〔IBTA C13-47〕 |
| *`0x81`（可选）* | *`CNP`* | *RoCEv2 RCM* | *16 B 保留区* | *若网口与交换机启用 ECN/DCQCN，接收端通知发送端对指定 QP 降速*〔IBTA CA17-44, Figure 349〕 |

> [!TIP]
> **硬件与抓包速记**：GVRSP 数据面**永远不会出现** RETH（16B）、ImmDt（4B）、IETH（4B）、AtomicETH（28B）、AtomicAckETH（8B）、XRCETH（4B）。因此所有 GVRSP 数据包的 BTH 之后**紧接着就是应用负载（GenDC 字节或上行消息字节）**，零额外传输扩展头开销！

---

## 2. 逐字节线上帧布局拼接（以 IPv4、无 VLAN 为例）

### 2.1 下行数据帧：GenDC Buffer（`RC SEND First / Middle / Last / Only`）

```text
帧偏移(十进制):
0      6      12   14       34      42        54                  54+P     54+P+pad  +4     +4
+------+------+----+--------+-------+---------+-------------------+--------+---------+------+
| DMAC | SMAC |0800|  IPv4  |  UDP  |   BTH   | GenDC Buffer 分片 |  Pad   |  ICRC   | FCS  |
|  6 B |  6 B | 2B |  20 B  |  8 B  |  12 B   |     P 字节        | 0..3 B |   4 B   | 4 B  |
+------+------+----+--------+-------+---------+-------------------+--------+---------+------+
                   |<-------------- IPv4 Total Length = 44 + P + pad --------------->|
                            |<------------ UDP Length = 24 + P + pad --------------->|
                                    |<--- IB Transport: BTH..Pad (PadCnt=pad) ------>|
                   |<--- ICRC 覆盖：64-bit 全 1 前缀 + IPv4..Pad（可变字段置 1）---->|
```

关键字段取值规则（合并双边规范）：
- **IPv4 头（20 B）**：`IHL = 5`（无选项，CA17-3）；`DF = 1, FragOff = 0`（严禁分片，CA17-7/8）；`Protocol = 17 (0x11, UDP)`；`DSCP` 来自 QP AV 的 Traffic Class（CA17-4）；`ECN` 未开 RCM 时必为 `00`（CA17-5），开 RCM 时置 `ECT(0)=10` 或 `ECT(1)=01`。
- **UDP 头（8 B）**：`Dst Port = 4791 (0x12B7)`（CA17-20）；`Src Port` 建议在每条 QP（即每个 GenDC Flow）内保持固定且不同 QP 哈希分散（便于 ECMP 负载均衡且不引起单 QP 乱序，§A17.3.2.1）；`Checksum` 应置 `0`（§A17.3.2.4, p.1935）。
- **BTH（12 B）**：
  - `OpCode`：`0x00/0x01/0x02/0x04`；
  - `SE`（Solicited Event）：可选在末包置 1；`M`（MigReq）：APM 不用，通常置 1；
  - `PadCnt`：`pad = (4 - P mod 4) mod 4`（First/Middle 必为 0）；
  - `P_Key`：通常为默认全成员分区 `0xFFFF`；
  - `DestQP`：接收端对应 GenDC Flow 的 24-bit QPN（CM REQ 中交换）；
  - `AckReq (A)`：末包（Last/Only）及超长 buffer 中间按间隔置 1，驱动接收端回 ACK；
  - `PSN`：24-bit 逐包递增序号（模 `2^24`）。
- **Payload（P 字节）**：纯粹的 GenDC 容器切片字节（描述符合或图像数据），**没有任何 GVSP 包头、Block ID、Packet ID、Leader 或 Trailer**〔GEV §29.2, p.212〕。

---

### 2.2 跨规范隐藏细节：零长度 `RC SEND Only` 触发以太网 64B 最小帧填充！

> [!IMPORTANT]
> **这是一个极其容易在 FPGA 硬件与接收解析器中踩坑的跨规范联动现象**：
> 1. 在 **GigE Vision 3.0** 中，零长度 buffer 不是异常，而是**正常协议机制**：
>    - 线扫提前结束或数据不足时，发送端必须发送**空 buffer** 补齐布局表剩余条目〔GEV §29.2, p.213; CR-618st〕；
>    - 启用首 buffer `duplicate` 时，发送端通过发送一个**空 duplicate buffer** 表示该块中止〔GEV §29.4, p.219; CR-629st〕。
> 2. 在 **IBTA / RoCEv2** 中，零长度消息**只能**用单包 `RC SEND Only`（OpCode `0x04`, `P = 0`, `PadCnt = 0`）发送〔IBTA C9-70, p.317〕。
> 3. 计算 IPv4 无 VLAN 下的帧长：`14(Eth) + 20(IPv4) + 8(UDP) + 12(BTH) + 0(Payload) + 4(ICRC) + 4(FCS) = 62 字节` — **小于以太网 64 字节最小帧长！**
> 4. 它是整个 RoCEv2（IPv4 无 VLAN）所有合法报文中**唯一一种短于 64 字节、必须由 MAC 在 ICRC 之后补充 2 字节以太网 Pad 的报文**〔RoCEv2-KB `01-frame-layout.md` §6〕！

```text
0     14     34     42     54     58        60     64
+-----+------+------+------+------+---------+------+
| Eth | IPv4 | UDP  | BTH  | ICRC | Eth Pad | FCS  |
| 14B | 20B  |  8B  | 12B  |  4B  |   2 B   | 4B   |
+-----+------+------+------+------+---------+------+
      |<- IP TotLen=44 ->|<- ICRC 在偏移 54..57，Eth Pad 不参与 ICRC 但参与 FCS！->|
```

**硬件实现避坑**：接收端计算 ICRC 时，必须用 `IPv4.TotalLength`（= 44）或 `UDP.Length`（= 24）截断 `tkeep`，**绝不能把以太网帧尾的 2 字节 `Eth Pad` 算进 ICRC**，否则所有“空 buffer 补齐”和“空 duplicate 中止块”都会被误判为 ICRC 校验失败而丢包重传直至断链！

---

### 2.3 上行控制帧：Flow 0 上的 `MSG_CREDITS` 与 `MSG_TRIGGER`

GVRSP 上行消息复用 **GenDC Flow 0 的同一条 RC QP 的反向通道**（接收端 SQ → 发送端 RQ），使用 `RC SEND Only`（OpCode `0x04`）封装 4 字节大端头（可选附加数据不超过 `RSCUMAXx`）〔GEV §32, p.234–237; CR-646s, CR-650sr〕：

```text
帧偏移(IPv4 无 VLAN):
0      14       34      42        54       55                58      62      66
+------+--------+-------+---------+--------+-----------------+-------+-------+
| Eth  |  IPv4  |  UDP  |   BTH   | opcode | opcode_specific | ICRC  |  FCS  |
| 14 B |  20 B  |  8 B  |  12 B   |  1 B   |      3 B        |  4 B  |  4 B  |
+------+--------+-------+---------+--------+-----------------+-------+-------+
                                  |<--- 4B GVRSP 上行消息 -->|
总帧长 = 66 B（>= 64 B，无需以太网填充；4 B 已 4 字节对齐，BTH.PadCnt = 0）
```

具体载荷编码（大端序，位号标注同时给出 GEV MSB-first 与 32 位十六进制值）：

| 上行消息 | `opcode` | `opcode_specific`（24 bit） | 典型 4 字节十六进制示例 | 备注 |
|---|---|---|---|---|
| `MSG_CREDITS` | `0x01` | 新增容器 credit 数量（`1 .. RSCCMAXx`） | `01 00 00 05`（发放 5 个容器 credit） | 收发必选〔CR-647sr, CR-648st〕；故 `RSCUMAXx ≥ 4` |
| `MSG_TRIGGER` | `0x02` | `LT23 .. LT0` 掩码（GEV bit 31 = `LT0`） | `02 00 00 01`（触发 `LinkTrigger0`） | 可选，由 `RSCUCAPx` bit 0（`0x80000000`）声明 |
| 设备自定义消息 | `0x80..0xFF` | 最高位必为 1〔CR-654sr〕+ 可选后续数据 | `80 ...`（总长 `≤ RSCUMAXx`） | 超过 PMTU 时自动按 RC SEND First/Middle/Last 分段 |

---

### 2.4 可靠性确认帧：`RC Acknowledge`（OpCode `0x11`）

```text
0      14       34      42        54         55          58      62      66
+------+--------+-------+---------+----------+-----------+-------+-------+
| Eth  |  IPv4  |  UDP  |   BTH   | Syndrome |    MSN    | ICRC  |  FCS  |
| 14 B |  20 B  |  8 B  |  12 B   |   1 B    |    3 B    |  4 B  |  4 B  |
+------+--------+-------+---------+----------+-----------+-------+-------+
                                  |<---- AETH (4 B) ---->|
总帧长 = 66 B
```

- **下行数据流（相机→主机）的确认**：由主机 RNIC 硬件自动发回给相机，携带 `BTH.PSN`（已收到的最新顺序包 PSN）、`AETH.Syndrome`（`0x00..0x1E` 携带主机 RQ 的剩余 WQE 端到端信用编码；`0x20..0x3F` RNR NAK；`0x60` PSN Sequence Error NAK）和 `AETH.MSN`（主机已完成的 SEND 消息数）。
- **上行消息（主机→相机 Flow 0）的确认**：由相机侧发回给主机，依据 `CR-653st`，只要上行消息长度 `≤ RSCUMAXx`，相机**必须**始终返回正面 ACK（Syndrome `00_CCCCC`），绝不能回 `NAK-Invalid Request` 或触发 RNR 耗尽把 QP 打进 Error 态！

---

### 2.5 连接管理帧：QP1 上的 `CM REQ`（IBTA A11 + GEV_RDMA 完整嵌套！）

这是两本规范衔接最精密的地方：**一个 CM REQ 帧里整整嵌套了 6 层协议头**（Eth → IPv4 → UDP 4791 → BTH/DETH(QP1) → MAD(CM) → A11 IP CM 36B 头 → `GEV_RDMA` 20B 私有数据）〔IBTA §12.6.5, §A11.4, §13.4; GEV §31.1–31.3〕：

```text
帧偏移(IPv4 无 VLAN，总长 326 B):
0    14     34    42    54     62       86              226            262            282        318   322   326
+----+------+-----+-----+------+--------+---------------+--------------+--------------+----------+-----+-----+
|Eth | IPv4 | UDP | BTH | DETH | MADHdr | REQ 定长字段   | A11 IP CM 头 | GEV_RDMA 私有| Rsvd(0)  |ICRC | FCS |
|14B | 20B  | 8B  | 12B | 8B   |  24 B  |    140 B      |     36 B     |     20 B     |   36 B   | 4B  | 4B  |
+----+------+-----+-----+------+--------+---------------+--------------+--------------+----------+-----+-----+
                               |<----------------- 256 B 固定长度 MAD Payload ------------------>|
                                                        |<---- 92 B REQ PrivateData (MAD 164..255) --->|
                                                                       |<-- 56 B Consumer Private Data -->|
```

逐层关键字段核对清单（用于 FPGA 硬件解析或 Wireshark 验证）：

| 帧偏移 | MAD 内偏移 | 层级 | 关键字段与 GVRSP 必须取值 | 规范依据 |
|---|---|---|---|---|
| `34..41` | — | UDP | `Dst Port = 4791 (0x12B7)`，`Length = 288`（`8+12+8+256+4`） | IBTA CA17-20/21 |
| `42..53` | — | BTH | `OpCode = 0x64`（UD SEND Only），`DestQP = 0x000001`（QP1 GSI），`P_Key = 0xFFFF` | IBTA C13-47 |
| `54..61` | — | DETH | **`Q_Key = 0x80010000`**（知名 GSI Q_Key），`SrcQP`（通常为 1） | IBTA C9-49 |
| `62..85` | `0..23` | MAD Header | `BaseVersion = 0x01`，`MgmtClass = 0x07`（CM），`ClassVersion = 0x02`，`Method = 0x03`（Send），`Status = 0x0000`，`AttributeID = 0x0010`（REQ） | IBTA C16-15.1.1; Table 372 |
| `94..101` | `32..39` | CM REQ | **`ServiceID = 0x0000000001060F74`**（前缀 `0x0000000001` + TCP `0x06` + GVCP 端口 `3956=0x0F74`） | GEV §31.1, CR-634sr; IBTA A11.5 |
| `118..136` | `56..74` | CM REQ | `Local QPN`（主机侧 QPN）、`Transport Service Type = 0`（RC）、`End-To-End Flow Control = 1`、`Starting PSN`、`Path Packet Payload MTU`（1..5 = 256..4096 B）、`Local ACK Timeout`、`Retry/RNR Retry` | GEV Table 31-1; IBTA Table 106 |
| `138..173` | `76..111` | CM REQ | `Primary Local/Remote Port LID`：**保留填 0，接收忽略**（CA17-34）；`Primary Local/Remote Port GID`：**IPv4-mapped `::ffff:a.b.c.d`**（§A17.4.1.1） | IBTA CA17-34, §A17.4.1.1 |
| `226..261` | `164..199` | **A11 IP CM 头（36 B）** | `MajV=0, MinV=0, IPV=4(IPv4), SrcPort`，`Source IP` 与 `Dest IP`（**注意：IPv4 高 96 位补 0，非 `::ffff:`！** CA11-5） | IBTA Annex A11 Table 596 |
| `262..281` | `200..219` | **GEV_RDMA（20 B）** | `+0x00`: `"GEV_RDMA"` (`47 45 56 5F 52 44 4D 41`)；`+0x08`: `version=0x01`, `Rsvd(3B)`；`+0x0C`: `Rsvd(7b) \| stream_channel_index(9b)`；`+0x0E`: `flow_id(16b)`；`+0x10`: `qp_connection_key(32b, ≠0)` | GEV §31.3, Fig 31-2, CR-639sr |

> [!WARNING]
> **同一个 CM REQ 报文里，IPv4 地址有两种不同的 128-bit 编码！**
> - 在 `CM REQ.Primary Local/Remote Port GID`（帧偏移 `142..173`）中：遵循 RoCEv2 Annex A17，编码为 **IPv4-mapped** `00..00 FF FF a b c d`；
> - 在 `A11 IP CM Header`（帧偏移 `230..261`）中：遵循 Annex A11 `CA11-5`，编码为 **高 96 位全 0** `00..00 00 00 a b c d`！
> 相机侧若自行解析 CM REQ，务必区分这两处偏移与编码，避免与 Linux `librdmacm` 或 Windows `NDSPI` 互通失败。

#### 配套：CM REJ 中的 `GEV_RDMA` 12 字节位置

当相机因 GigE Vision 特定原因拒绝 REQ 时，发出 `AttributeID = 0x0012`（REJ）：
- `Reason`（MAD Data 偏移 10，帧偏移 `96..97`）= **`0x001C`（28 = Consumer Reject）**〔GEV CR-645s; IBTA §12.6.7.2〕；
- **GEV 12 字节错误结构**放在 REJ 的 **`PrivateData` 字段**（MAD Data 偏移 84，即帧偏移 **`170..181`**，而非 72B ARI 字段）：
  - `+0x00..0x07`：`"GEV_RDMA"`；
  - `+0x08`：`version = 0x01`；
  - `+0x09..0x0B`：15 位保留 + 9 位错误标志（按 32 位大端字 `w` 在 `+0x08` 读出，`INI=0x100, CCC=0x80, ISIG=0x40, ICKEY=0x20, STENA=0x10, QPAC=0x08, IVER=0x04, ISCI=0x02, IFID=0x01`）〔GEV Fig 31-3, p.229〕。

---

## 3. GVSP 包头 / Leader / Trailer 如何被 RoCEv2 + GVRSP 逐项取代

GigE Vision 3.0 宣称“GVSP 头中的全部信息都被 RoCEv2 原生特性与 GenDC 替代”〔GEV §29.2, p.212〕。下表给出**精确的字段级替代映射**：

| 原 GVSP 机制 / 字段 | 原来在 GVSP 中的位置与开销 | 在 GVRSP over RoCEv2 中的精确替代者 | 收益 |
|---|---|---|---|
| **20B GVSP 通用包头** | 每个 UDP 数据包固定扣除 20 B 载荷 | **完全取消**（0 B 应用层包头） | 载荷纯净化，直接 DMA 落入用户图像内存无需偏移剥离 |
| **`status` / 误码检测** | GVSP 头 + UDP Checksum | **Eth FCS + 端到端 ICRC**（硬件校验） | 损坏包在传输层硬件直接拦截重传，应用层无感知 |
| **`packet_id32`（包序号与丢包检测）** | 每个 GVSP 包 32-bit 序号 | **IB `BTH.PSN`（24-bit）+ ACK/NAK** | 丢包、乱序、重复全部在网卡硬件层闭环解决 |
| **`PACKETRESEND_CMD`（重传）** | 经 GVCP 控制通道请求重发指定包范围 | **IB RC 硬件 Go-Back-N 重传 + 传输定时器** | 消除控制面重传风暴与主机重组缓冲区 |
| **`block_id64`（帧/块序号）** | 每个 GVSP 包 64-bit Block ID | **GenDC Container `Id`**（建 QP 时归 0，每块 +1，丢块跳号） | 整块丢弃可精确检出，且不再重复出现在每个分片包头 |
| **Data Leader 包** | 每帧起始发一个独立 Leader 包描述宽高/格式/时间戳 | **GenDC Container Descriptor**（通常作为 Buffer Layout Table 的 `buffer[0]`，走 Flow 0） | 统一自描述格式，支持多组件/多抽头/3D/Chunk 等任意负载 |
| **Data Trailer 包 / 提前结束 / 更新描述** | 每帧末尾发 Trailer，更新动态高度或标记块结束 | **Buffer Layout Table 计数对齐 + `ibv_wc.byte_len` + 首 Buffer `duplicate` 标志**（空 duplicate = 中止块） | 块边界由 WQE 列表精确确定，最终描述符覆盖初步描述符 |
| **`SCPSx` 与 Test Packet 包长探测** | GVCP 写 `SCPSx` 触发 `block_id=0` 测试包二分试探 | **CM REQ 的 `Path Packet Payload MTU`**（256/512/1024/2048/4096 B） | 建链阶段直接协商，与网络 MTU 严格匹配 |
| **`SCPDx` 包间延时** | 相机人为插空隙防止主机 UDP 丢包 | **IB E2E Credit + GVRSP Container Credit + PFC/DCQCN** | 无需靠“猜延时”降速，动态吃满链路带宽 |

---

## 4. PMTU、以太网 MTU 与 GVRSP 线速效率

由于 GVRSP 数据包是 **RC SEND（扩展头 `E = 0 B`）**，比 RoCEv2 中常见的 RDMA WRITE First（`E = 16 B`）还更省开销！单包固定开销（DMAC 到 FCS）为：
- **IPv4 无 VLAN**：`14 + 20 + 8 + 12 + 4 + 4 = 62 B`（线上含 8B 前导码 + 12B IFG = `82 B`）；
- **IPv4 + 802.1Q VLAN**：`66 B`（线上 `86 B`）。

按 RoCEv2 `DF=1` 约束（Linux `iboe_get_mtu()` 预留 96 B 头部空间），两种主流以太网 MTU 配置下的 GVRSP 线速效率对比如下〔IBTA §A17.3; RoCEv2-KB `01-frame-layout.md` §4–5〕：

| 以太网 MTU | 可选 IB PMTU | 单包线上总字节（IPv4 无 VLAN） | **GVRSP 有效载荷效率** | 25GbE 有效吞吐 / 包率 | 100GbE 有效吞吐 / 包率 |
|---:|---:|---:|---:|---|---|
| **1500 B**（标准帧） | **1024 B** | `1024 + 82 = 1106 B` | **92.59 %** | 23.15 Gbps / 2.83 Mpps | 92.59 Gbps / 11.30 Mpps |
| **≥ 4200 B / 9000 B**（巨帧） | **4096 B** | `4096 + 82 = 4178 B` | **98.04 %** | 24.51 Gbps / 0.75 Mpps | **98.04 Gbps / 2.99 Mpps** |

> [!TIP]
> **视觉系统 MTU 选型建议**：
> - 开启巨帧（将网卡与交换机设为 `4200` 或 `9000`，从而使 CM 协商出 **PMTU = 4096**）能把 GVRSP 有效吞吐从 `92.59%` 提升到 **`98.04%`**，同时**将每秒包率砍掉 73.5%**（11.30 Mpps → 2.99 Mpps @100G），极大降低相机 FPGA 与主机 RNIC 的每包处理压力。
> - 注意：IB PMTU 最大只能是 **`4096 B`**〔IBTA §12.7.28〕，把以太网 MTU 设成 9000 只是为了兼容常规巨帧配置，并不会产生 >4096 B 的 RoCEv2 负载包。

---

## 5. 要点回顾与自测

1. GVRSP 全程仅复用 RoCEv2 的 **5 个必选 OpCode**（`0x00/01/02/04` + `0x11` + QP1 `0x64`，合并算 6 个，加可选 CNP `0x81` 共 7 个），数据面零扩展头开销。
2. CM REQ 帧中同时包含两种 IPv4 128-bit 编码：Port GID 为 `::ffff:a.b.c.d`，A11 IP CM 头为高 96 位补 0。
3. 零长度 `RC SEND Only`（62 B）会触发以太网 64 B 最小帧填充，ICRC 必须按 IP/UDP 长度截断，严禁包含 2B Eth Pad。

<details><summary>自测：在 IPv4 无 VLAN 网络中，收到一个用于中止块的“空 duplicate buffer”帧，它的 UDP Length、IPv4 Total Length、以太网线上帧长（DMAC..FCS）各是多少字节？</summary>

空 duplicate buffer 是零长度 `RC SEND Only`（OpCode `0x04`, `P=0`, `PadCnt=0`, 扩展头 `0 B`）：
- `UDP Length` = `8(UDP) + 12(BTH) + 0 + 4(ICRC)` = **24 B**（`0x0018`）；
- `IPv4 Total Length` = `20(IPv4) + 24` = **44 B**（`0x002C`）；
- 以太网帧长 = `14(Eth) + 44 + 4(FCS) = 62 B`，因不足 64 B，MAC 在 ICRC 之后、FCS 之前补 **2 B 以太网 Pad**，故线上总帧长 = **64 B**。

</details>
