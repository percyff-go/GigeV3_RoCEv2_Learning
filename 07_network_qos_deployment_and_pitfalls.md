# 07. 网络基础设施复用、无损 QoS 与工程避坑指南

> **摘要**：GigE Vision 3.0 规范全文几乎没有讨论 PFC、ECN、DCQCN、ECMP 或全网 MTU 陷阱——规范把这些都留给了“底层 RoCEv2 网络”。然而，**工业视觉的多相机汇聚拓扑天然就是 RoCEv2 最具挑战的 Many-to-One Incast 场景**！本文结合 `RoCEv2-KB` 的拥塞控制/QoS/运维实践，补齐在真实 RoCEv2 网卡与交换机上部署 GigE Vision 3.0 的 7 大实战关键点与排障速查表。
>
> **双边规范与实践出处**：
> - GigE Vision 3.0：`§3.3.4`（LAG 对 GVRSP 影响, p.38）、`§5.2`（IPv6 仅 mDNS, p.50–55）、`§14.2`（IEEE 1588 PTP, p.98–102）、`§23.1.4`（GVSP 802.3x PAUSE, p.167）、`§31.5.3`（心跳超时, p.233）
> - IBTA Vol.1：`§A17.3.1`（CA17-1 IPv4/IPv6, CA17-7 DF=1）、`§A17.9.1–A17.9.3`（无损建议、ECN/CNP, CA17-44…46, p.1946–1948）
> - 关联知识库：[Rocev2_Learning: 05-congestion-control-and-qos/](https://github.com/percyff-go/Rocev2_Learning/tree/main/05-congestion-control-and-qos)、[07-engineering-practice/02-configuration-guide.md](https://github.com/percyff-go/Rocev2_Learning/blob/main/07-engineering-practice/02-configuration-guide.md)、[07-engineering-practice/05-troubleshooting.md](https://github.com/percyff-go/Rocev2_Learning/blob/main/07-engineering-practice/05-troubleshooting.md)

---

## 1. 工业视觉的典型雷区：多相机 Incast 与 802.1Qbb PFC

### 1.1 为什么 GVSP 的“有损以太网 + 802.3x PAUSE”方案在 GVRSP 上会出大问题？

1. **Go-Back-N 丢包放大效应**：RoCEv2 RC 遵循 Go-Back-N 重传〔IBTA C9-121/122/137〕。在 100GbE 环境下，若队列拥塞造成仅 `0.1%` 的丢包率，在途窗口 `W` 放大效应与毫秒级传输定时器（`Ttr = 4.096 µs × 2^Timeout`）超时会让吞吐断崖式暴跌，甚至触发 Retry 耗尽使 QP 进入 Error → 整个流通道 `Stream Interrupted`〔RoCEv2-KB `05/01-lossless-ethernet-pfc.md` §1.3〕。
2. **多相机汇聚天然产生 Incast**：典型机器视觉系统是“多台 10G/25G 相机 → 交换机 → 单台主机 100G RNIC”，当外部硬件触发（或 `ACTION_CMD` / `MSG_TRIGGER`）令多台相机**在同一微秒同步曝光出图**时，多条高速流瞬间冲向交换机同一个出端口，极易打爆浅缓存交换机的出口队列！
3. **802.3x 全局 PAUSE vs 802.1Qbb PFC**：GVSP 时代习惯开全端口 802.3x PAUSE（一停全停）。但在 GVRSP 中，**绝对不要用全局 PAUSE，也绝不能把 GVCP 控制流量和 GVRSP 数据流放进同一个 PFC 优先级！**

### 1.2 黄金 QoS 队列隔离设计（防止 PFC 把 GVCP 心跳“憋死”！）

> [!WARNING]
> **致命工程陷阱——GVCP 心跳被 PFC 误杀**：
> 如果把 GVCP（UDP `3956`）和 GVRSP 数据流（UDP `4791`）放在同一个开启了 PFC 的优先级队列，当多相机 Incast 引发短暂 PFC 反压（或 PFC 风暴）时，主机发往相机的 GVCP 心跳包（`READREG CCP`）会被暂停队列阻塞超过 `Heartbeat Timeout`（默认 3 s）→ **相机判定心跳超时，主动发 DREQ 拆掉所有 GVRSP QP 并清零 `RSCCKEYx`**！

**推荐的 3 队列 Trust DSCP 配置模型**〔业界实践: RoCEv2 数据中心最佳实践映射到 GigE Vision 3.0〕：

| 业务流量 | 识别条件 | 推荐 DSCP → 802.1Q 优先级（TC/Queue） | PFC（802.1Qbb） | ECN/WRED | 带宽保障（ETS） |
|---|---|---|---|---|---|
| **GVRSP 流数据 & 上行消息** | UDP dport `4791`（非 CNP） | **DSCP 26（AF31）→ Priority 3**（无损队列） | **开启**（配足 Headroom 与 PFC Watchdog） | **开启**（`Kmin/Kmax/Pmax` 远低于 PFC XOFF） | 例如 80%–90% |
| **RoCEv2 CNP（拥塞通知）** | `OpCode 0x81` | **DSCP 48（CS6）→ Priority 6**（高优不丢） | 关闭 | 关闭 | 严格高优 / 5% |
| **GVCP 控制/心跳/事件 + CM MAD + PTP 1588 + 常规管理** | UDP `3956` / PTP / 普通流量 | **DSCP 0（Best Effort）或 CS4 → Priority 0 / 4**（与数据面彻底隔离！） | **关闭**（绝不受数据面 PFC 反压！） | 关闭 | 5%–15% 独立保底 |

### 1.3 ECN + DCQCN 的双边配合边界

- 若相机 FPGA/ASIC 支持 **RCM（ECN/CNP/DCQCN）**：相机出站包置 `IP.ECN = 10 (ECT(0))`，交换机在队列未达 PFC XOFF 前提前标 `CE (11)` → 主机商用 RNIC（NP）自动回 `CNP (0x81)` → 相机（RP）平滑降速，把拥塞化解在 PFC 触发之前〔IBTA CA17-44…46〕。
- 若相机**不支持** RCM（极简 FPGA 实现）：依据 **IBTA CA17-5**，相机必须将出站 `IP.ECN` 置 **`00`（Not-ECT）**；此时网络端依靠 **交换机大缓存 + 802.1Qbb PFC + 主机合理控制并发 `MSG_CREDITS` 窗口** 共同抑制 Incast。

---

## 2. MTU 与 `DF=1` 陷阱：建链能通、一传图就断链的头号元凶

RoCEv2 强制规定 IPv4 **`DF = 1`（禁止分片）** 与 `Fragment Offset = 0`〔IBTA CA17-7/8〕，且硬件数据面不处理 ICMP `Fragmentation Needed`。

- **现象**：GVCP 发现、读 XML（≤ 536 B）、CM REQ/REP/RTU（326 B）、发 `MSG_CREDITS`（66 B）**全部正常成功**，但一旦 `AcquisitionStart` 发出第一个满 PMTU 的图像分片包，立刻卡死超时 → 重试耗尽 → QP 进入 Error → `Stream Interrupted`！
- **排查公式**：确保路径上**每一跳**（相机口、交换机入/出口、主机 RNIC）的以太网 MTU 均满足：
  - 使用 **PMTU = 1024** 时：全网以太网 MTU `≥ 1120`（常规设为 **`1500`**）；
  - 使用 **PMTU = 4096** 时：全网以太网 MTU `≥ 4192`（常规设为 **`4200` 或 `9000`**）。
- **与 GVSP 的区别**：GVSP 有 `SCPSx` + Test Packet 二分探测全网最大包长；GVRSP 取消了 Test Packet，**CM REQ 里的 `Path Packet Payload MTU` 仅代表本端接口能力，不代表中间交换机不丢大包**！必须通过运维配置或交换机一致性检查保证全路径 MTU 对齐。

---

## 3. LAG（链路聚合）陷阱 vs 多链路（ML）与 ECMP

| 多链路扩宽方案 | 在 GVSP 下的表现 | 在 GVRSP（RoCEv2）下的表现与结论 |
|---|---|---|
| **IEEE 802.1AX LAG（包级轮询分发）** | GEV `CO-011st` 鼓励 GVSP 包级轮询分摊带宽，接收端软件允许乱序重组 | 🚫 **灾难性禁用！** 同一个 RC QP 的包若被轮询打散到多条物理链路，必然乱序到达 → 接收端 RNIC 立即触发 **`NAK-PSN Sequence Error` + 丢弃后续包 + Go-Back-N 重传**，吞吐暴跌！这也是 **GEV §3.3.4（p.38）专门警告“LAG 对 GVRSP 影响尚未完全评估”** 的根本原因。 |
| **LAG（严格五元组流哈希，含 UDP 源端口）** | 单流（单一五元组）吃不满多链路 | ⚠️ 仅当单台相机开**多个 GenDC Flow（多 QP，每 QP 分配不同 UDP 源端口）**，且交换机/网卡 LAG 哈希明确纳入 **L4 UDP 源端口** 时，才能做到“单 QP 保序、多 QP 分摊”；仍需厂商实测验证。 |
| **多网口 ML（Multi-Link，每口独立 IP）** | 相机最多 4 个独立网口，接口 `#0` 跑 GVCP，其余口跑流 | ✅ **GVRSP 最稳妥的规范原生多链路方案！** 相机将不同 GenDC Flow 映射到不同物理网口（每口独立 IP / GID），主机向不同网口 IP 发起 CM REQ，规范已明确定义 `CR-644st` 与 `INI` 拒绝码予以完整支持！ |
| **L3 多路径 ECMP（跨 Spine/Leaf 交换机）** | 按五元组哈希 | ✅ **直接复用 RoCEv2 的 UDP 源端口流熵机制**〔IBTA §A17.3.2.1〕：每条 QP 固定一个由 QPN 派生的 UDP 源端口（`0xC000–0xFFFF`），既保证单 QP 永远走同一路径不乱序，又把多台相机 / 多 Flow 均匀分散到多条 Spine 链路。 |

---

## 4. 两项跨规范的硬件复用与规范断层

### 4.1 ✅ IEEE 1588 PTP 硬件时钟的天然复用

- **GigE Vision 3.0**：强推 IEEE 1588 PTP 时间同步，并新增 9 个强制 SFNC `Ptp*` 特性（`CR-612cd`, §37.7, p.364），用于多相机精准曝光同步与 GenDC 纳秒级时间戳。
- **RoCEv2 网卡 / FPGA 底座**：几乎所有商用 RoCEv2 RNIC（ConnectX、E810、P150P）以及开源 FPGA 底座（如 Corundum 的 `mqnic_ptp` 96-bit 硬件时钟）都原生内置了 **IEEE 1588v2 PTP 硬件时间戳（PHC）**！
- **复用价值**：主机与相机在同一以太网物理口上即可共享同一套硬件 PHC 完成亚微秒级多相机同步，无需额外拉同步线或增加专用同步网卡。

### 4.2 ⚠️ IPv4 vs IPv6 的规范断层（实现与互通注意点）

| 维度 | IBTA RoCEv2 Annex A17 要求 | GigE Vision 3.0 实际现状 | 工程落地处理 |
|---|---|---|---|
| **IP 版本支持** | `CA17-1` 要求 RoCEv2 端口同时支持 IPv4 与 IPv6 两种封装格式 | 除 mDNS（AAAA 记录 / `FF02::FB`）外，GEV 3.0 的 IP 配置（Ch4）、DISCOVERY/FORCEIP、GVCP、Bootstrap IP 寄存器**全部仅支持 IPv4** | 主机侧商用 RNIC 端口 GID 表中**同时存在多个 GID**（IPv6 link-local `fe80::`、RoCE v1 GID、RoCEv2 IPv4-mapped `::ffff:a.b.c.d`）；主机 SDK/CM 必须显式选用 **RoCEv2 + IPv4-mapped 对应的 `sgid_index`**（Linux 上确认 `default_roce_mode` 为 `"RoCE v2"`），切勿误选 RoCE v1 或 IPv6 link-local GID 导致建链无响应！ |

---

## 5. Wireshark 抓包过滤与跨层排障速查表

在同时运行 GVCP 与 GVRSP 的 RoCEv2 网络上排障时，一条 Wireshark 组合过滤器即可同时捕获**全部三类交互流量**：

```text
udp.port == 3956 || udp.port == 4791
```

细化过滤：
- 只看 **CM 建链/拒绝/释放**：`udp.port == 4791 && infiniband.bth.dstqp == 1`
- 只看 **GVRSP 上行消息（如 `MSG_CREDITS`）或空包**：`udp.port == 4791 && infiniband.bth.opcode == 0x04`
- 只看 **NAK / RNR NAK 异常**：`udp.port == 4791 && infiniband.bth.opcode == 0x11 && infiniband.aeth.syndrome >= 0x20`
- 只看 **拥塞通知 CNP**：`udp.port == 4791 && infiniband.bth.opcode == 0x81`

### 高频故障症状 → 跨协议根因定位表

| 观察到的现象 | 涉及层 | 最可能的跨协议根因 | 验证与修复动作 |
|---|---|---|---|
| **CM REQ 发出无任何回复（超时）** | RoCEv2 GID / ARP / CM | ① 主机选错 RoCE 模式（发成了 Ethertype `0x8915` 的 RoCE v1 而非 UDP 4791 RoCEv2）；② 选错 IPv6 GID；③ 相机未开启 QP1 监听或中间防火墙拦截 UDP `4791` | 抓包确认是 `UDP 4791` + `IPv4` + `DestQP=1`；Linux 查 `show_gids` 与 `rdma_cm` configfs 的 `default_roce_mode` |
| **CM REJ, `status = 8`（Invalid ServiceID）** | A11 ServiceID | 主机误用了 `RDMA_PS_UDP` 或填错端口，导致 ServiceID 不是 `0x0000000001060F74` | 确认 `RDMA_PS_TCP` + 端口 `3956` |
| **CM REJ, `status = 28`（Consumer Reject）** | GEV 业务校验 | 未按顺序打开：先查 `GEV_RDMA` 标志——`CCC`（未拿 CCP）、`ICKEY`（未写非零 `RSCCKEYx` 或心跳超时被清零）、`STENA`（已置 `SE=1` 后又连 QP）、`INI`（多网口连错口） | 按 `04` 篇 §3 标志位掩码表逐位核对 |
| **写 `RSCCTLx.stream_enable = 1` 返回 `GEV_STATUS_BUSY`** | GVCP × CM | 还有至少一个 GenDC Flow 没完成 CM REQ/REP/RTU | 对比 `SCGFTAx` 读出的 `FlowCount` 与已 `ESTABLISHED` 的 QP 数量 |
| **CM 建链成功、发 Credit 成功，但一开采集就卡死并断链** | MTU / `DF=1` | ① 全路径某跳交换机 MTU 小于协商的 PMTU（如 PMTU=4096 但交换机 MTU=1500）；② 初始 `MSG_CREDITS` 发在 `stream_enable = 1` **之前**被清零（`CR-655st`） | 用 `ping -M do -s 4172`（Linux）验证路径 MTU；核对时序确保先 `SE=1` 再发初始 Credit |
| **一遇到提前结束帧或中止块就立刻报 ICRC 错或 QP 进 Error** | Eth Pad / BLT | ① 接收端 ICRC 把 62B 零长度 `SEND Only` 后面的 2B 以太网 Pad 算进去了；② 相机发出的某 buffer 超过 BLT 大小触发 `NAK-Invalid Request`（违反 `CR-619st`） | 抓包看 `RC SEND Only` 长度与 ICRC；核对 BLT 各条目字节数 |
| **频繁 `RNR NAK` 或偶发 QP 进入 Error** | 两级流控 / 上行 | ① 主机违反 `CR-661sr`，先发 `MSG_CREDITS` 后 post WQE；② 相机 Flow 1..N 没挂上行接收 WQE（违反 `CR-653st`）；③ 主机不小心给 QP 绑了 SRQ（违反 `CR-662sr`） | 查 `ethtool -S` / `rdma statistic` 中的 `rnr_nak_retry_err`、`rx_icrc_encapsulated`、`out_of_sequence` 计数器 |
| **多相机同步触发时图像顿卡，甚至控制权丢失** | QoS / PFC | 多相机 Incast 触发大量 Go-Back-N 重传，或 GVCP 与 GVRSP 共用同一 PFC 队列导致心跳包被 PFC 暂停超时 | 实施 §1.2 的三队列 Trust DSCP 隔离：GVRSP 走无损队列（PFC+ECN），GVCP 走独立有损队列 |

---

## 6. 要点回顾与自测

1. 工业视觉的“多相机同步出图 → 单主机汇总”是经典 **Incast 场景**，部署 GVRSP 必须引入 RoCEv2 无损网络实践（802.1Qbb PFC + ECN/DCQCN），并且**必须将 GVCP 控制/心跳流量与 GVRSP 无损 PFC 队列严格隔离**。
2. 严禁在 GVRSP 上使用包级轮询 LAG（会引发 RC `NAK-PSN Sequence Error`）；多链路扩宽优先使用 **ML（多网口独立 IP + 多 Flow）** 或基于 UDP 源端口哈希的 ECMP。
3. 全路径 MTU 一致性（`1500 → PMTU 1024`，`≥ 4200/9000 → PMTU 4096`）与主机侧选定正确的 **RoCEv2 IPv4-mapped GID** 是首次联调必查项。

<details><summary>自测：某客户把 4 台 25G GVRSP 相机通过一台支持 PFC 的 100G 交换机汇聚到 1 台主机的 100G RoCEv2 网卡，为了省事把所有流量（含 GVCP 和 GVRSP）全放进 Priority 3 并开了 PFC。压测同步触发时，频繁出现相机主动发 DREQ 断开所有流通道且主机提示失去控制权。最可能的根因是什么？如何修复？</summary>

**根因**：4 台 25G 相机同步触发制造瞬时 Incast，交换机对 Priority 3 发送 PFC XOFF 暂停上游发送；由于 **GVCP 控制通道（UDP 3956）也被混在 Priority 3**，主机的 GVCP 心跳包（`READREG CCP`）受数据面 PFC 反压/队头阻塞未能及时送达，触发相机 **GVCP 心跳超时**（默认 3 s），相机按 §31.5.3 自动发 DREQ 断开全部 QP 并清零 `RSCCTLx`/`RSCCKEYx`！

**修复**：采用 Trust DSCP 队列隔离——仅将 GVRSP 数据流量（UDP 4791，DSCP 26）映射到开启 PFC + ECN 的 Priority 3 无损队列；将 CNP（DSCP 48）映射到高优 Priority 6；将 **GVCP（UDP 3956）保持在未开启 PFC 的独立优先级队列（如 Priority 0 或 4）** 并分配独立 ETS 保底带宽。

</details>
