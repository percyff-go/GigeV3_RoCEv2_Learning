# 03. 传输层可靠性、RC SEND 语义与两级流控耦合

> **摘要**：本文深入剖析 GigE Vision 3.0 与 RoCEv2 传输层之间最精妙的四个设计耦合点：① 为何选择双边 `RC + SEND` 而非单边 `RDMA WRITE`；② RoCEv2 硬件可靠性如何与 GenDC 容器语义配合；③ **IB RC 原生端到端流控**与 **GVRSP 应用层容器 Credit** 构成的两级流控闭环，以及禁用 **SRQ**（CR-662sr）如何与 IBTA `C9-150.2.1` 形成完美的规范自洽；④ 为何 `CR-653st` 要求发送端对任何 `≤ RSCUMAXx` 的上行消息都必须正面 ACK，以隔离应用层错误与 RC QP Error 状态机。
>
> **双边规范出处**：
> - GigE Vision 3.0：`§28.2`（p.209–210）、`§29.2–29.4`（p.212–219）、`§31.2`（Table 31-1, p.226）、`§32`（p.234–236; CR-651st, CR-653st）、`§33`（p.238–240; CR-655st–CR-661sr）、`§34`（p.241; CR-662sr）
> - IBTA Vol.1：`§9.4.1`（p.268–271）、`§9.7.1–9.7.7`（p.305–381; C9-60–C9-163）、`§9.9`（Table 59/61, p.428–438）、`§10.3.1`（p.483–492）
> - 关联知识库：[GigeV3_Learning: 04_gvrsp/](https://github.com/percyff-go/GigeV3_Learning/tree/main/04_gvrsp)、[Rocev2_Learning: 02-transport/02-operations.md](https://github.com/percyff-go/Rocev2_Learning/blob/main/02-transport/02-operations.md)、[02-transport/05-psn-and-ack-nak.md](https://github.com/percyff-go/Rocev2_Learning/blob/main/02-transport/05-psn-and-ack-nak.md)

---

## 1. 架构深思：为什么 GVRSP 选择双边 `RC + SEND`，而不是单边 `RDMA WRITE`？

在数据中心存储/AI 场景，RoCEv2 最广为人知的是单边 `RDMA WRITE` / `RDMA READ`（远端 CPU 零参与）。很多熟悉 RDMA 的工程师初看 GigE Vision 3.0 时会疑惑：**为什么 GVRSP 偏偏只用双边 `RC + SEND`，完全不用 `RDMA WRITE`？**

对照双边规范，这一选择有 **5 个决定性的工程理由**：

| 对比维度 | 若采用单边 `RDMA WRITE` | 实际采用双边 **`RC + SEND`** |
|---|---|---|
| **远端内存暴露与协议复杂度** | 主机必须先为每个缓冲注册 `R_Key`，再设计一套额外的上行信令把 `(VA, R_Key, Length)` 队列不断发给相机；相机端必须维护主机 VA/R_Key 环并在每条消息首包填 16B `RETH` | 相机**完全不知道**数据落在主机哪个地址〔GEV §28.2, p.210〕；主机自行按 Buffer Layout Table 挂接 Receive WQE，**大幅简化相机端硬件/固件实现**（直接服务 GEV §27.2 目标 5） |
| **主机内存安全隔离** | 相机一旦固件异常或越界写错 VA，可能破坏主机其他内存区域 | 写入目标完全由主机提前 post 的本地 RQ WQE + `L_Key` 严格约束，主机掌控绝对边界安全 |
| **完成通知与实际字节数** | 普通 `RDMA WRITE` **不消耗接收 WQE、不产生接收 CQE**〔IBTA C10-87〕！主机不知道帧何时写完、实际写了多少字节（除非额外套 `WRITE with Immediate` 或轮询内存标志） | `RC SEND` 每条消息自动消耗一个 RQ WQE 并生成一个接收 **WC/CQE**，其中天然携带**精确实收字节数 `byte_len`**〔IBTA C10-81; GEV §29.2〕 |
| **短消息 / 零长度中止支持** | `RDMA WRITE` 写短了主机难以及时察觉具体长度，不利于可变长度帧与提前中止 | `RC SEND` 天然支持短消息和 0 字节 `SEND Only`，接收端读 `WC.byte_len` 即可无缝实现 **CR-618st（补齐短/空包）** 与 **CR-629st（空 duplicate 中止块）** |
| **描述符与图像零拷贝分离** | 需多段 VA/R_Key 同步管理 | 主机只需把 `buffer[0]`（描述符）的 RQ WQE 指向 SDK 内部缓冲，把 `buffer[1]`（图像）的 RQ WQE 直接指向用户图像缓冲偏移 0，原生实现零拷贝“去壳”〔GEV §35.2.2〕 |

> [!NOTE]
> **代价与补偿**：双边 `SEND` 唯一的代价是接收端**必须提前 post 足够多的接收 WQE**，否则到达的 SEND 会触发 RoCEv2 的 **RNR NAK（Receiver Not Ready）** 甚至耗尽 `RNR Retry Count` 打死连接。GVRSP 正是通过**第 33 章容器 Credit 流控（先 post WQE 再发 Credit，CR-661sr）**彻底化解了这一代价！

---

## 2. 可靠传输层的无缝接管与职责划分

RoCEv2 端口必须完整实现 IBTA 第 9 章传输层〔IBTA CA17-25, p.1936〕。在 GVRSP 运行时，**包级可靠性**与**块级完整性**分别落在两个层次，各司其职且绝不重叠：

```mermaid
%%{init: {"theme": "base", "themeVariables": {"darkMode": true, "background": "#0d1117", "primaryColor": "#1e293b", "primaryTextColor": "#f8fafc", "primaryBorderColor": "#38bdf8", "secondaryColor": "#1e3a5f", "secondaryTextColor": "#f8fafc", "secondaryBorderColor": "#60a5fa", "tertiaryColor": "#0f172a", "tertiaryTextColor": "#e2e8f0", "tertiaryBorderColor": "#64748b", "lineColor": "#38bdf8", "textColor": "#f8fafc", "titleColor": "#f8fafc", "edgeLabelBackground": "#1e293b", "clusterBkg": "#0f172a", "clusterBorder": "#475569"}}}%%
flowchart TB
    subgraph L4["下层：RoCEv2 RC 硬件传输层（单 QP 内，包/消息级）"]
        P1["① 24-bit PSN 校验：区分新包 / 重复包 / 乱序无效包"]
        P2["② 损坏包（FCS/ICRC 错）静默丢弃 → 后续包触发 NAK-PSN Seq Error"]
        P3["③ 尾部丢包 → 请求方传输定时器超时（Ttr = 4.096 µs × 2^Timeout）"]
        P4["④ 硬件 Go-Back-N 重传，重试耗尽才上报 QP Error"]
        P1 --> P2 --> P4
        P3 --> P4
    end

    subgraph L7["上层：GVRSP 应用层（跨 QP，GenDC 容器/块级）"]
        A1["① 布局对齐：每块发满 BLT 全部 buffer（短/空补齐，CR-618st），严禁超长（CR-619st）"]
        A2["② 块完整性：无 duplicate 检查所有 buffer 实长；有 duplicate 检查其是否为空（CR-629st）"]
        A3["③ 整块丢弃检测：发送端无 credit/欠带宽丢整帧时跳过 GenDC Container Id（§29.2）"]
        A4["④ 多 Flow 并行同步：同一 Flow 内由 RC 严格保序；跨 Flow 乱序到达，收齐全部 Flow WC 才成块"]
    end

    L4 ==>|"保证单条 SEND 消息：至多一次、无损坏、单 QP 严格按序"| L7
```

### 几个关键的传输层参数联动

1. **最大单 Buffer 长度 = `2^31` 字节（2 GiB）**：
   - GigE Vision 3.0 规定 `buffer[x].size` 最大 `2^31` 字节〔GEV §29.3, p.215〕，`RSCUMAXx` 最大 `2^31` 字节〔GEV §36.77, p.346〕；
   - 这**直接继承自 IBTA RC SEND 最大消息长度上限 `2^31` 字节**〔IBTA C9-10, p.268〕！
2. **发送超长 Buffer 的致命后果（为什么有 `CR-619st`）**：
   - 在 IBTA RC 语义下，若发送端发出的一条 SEND 消息总字节数大于接收端队首 RQ WQE 所指缓冲区的容量，接收端 RNIC 会立刻回 **`NAK-Invalid Request`**（Responder Class C 致命错误）并**强制将该 QP 转入 Error 状态**〔IBTA C9-91, p.330; Table 61〕；
   - 一旦任意一个 Flow 的 QP 进入 Error 状态，整个 GVRSP Stream Channel 就会跌入 **`Stream Interrupted`** 态被迫停流重连〔GEV §30, p.220〕！
   - 反之，发得比 WQE 缓冲**短或等于 0** 是完全合法的，这也是 `CR-618st`（允许短/空包）与 `CR-619st`（严禁超长）不对称约束的底层协议根源。
3. **跨 Flow 乱序与同 Flow 保序**：
   - 单个 QP 内部，IBTA RC 保证严格按 WQE 提交顺序交付〔IBTA C9-25/C9-26, p.291〕，因此 GVRSP 规定同一 Flow 内 buffer 严格按 BLT 顺序到达；
   - 不同 GenDC Flow 对应**不同 QP**，IBTA 对不同 QP 之间**不提供任何全局保序承诺**！因此 GVRSP 显式允许 Flow 1 的图像数据甚至先于 Flow 0 的描述符到达〔GEV §29.3.1 示例 4, p.217〕，主机必须等所有 Flow 上属于同一块的 WQE 全部产生 WC 后才能交付该块。

---

## 3. 两级流控闭环：IB 原生 End-to-End Flow Control × GVRSP Container Credit

GigE Vision 3.0 在两处明确提到了 RoCEv2 的原生端到端流控：
- **表 31-1** 规定 CM REQ/REP 中的 `End-To-End Flow Control` 位必须在流发送端与接收端**两侧都得到支持**〔GEV §31.2, p.226; IBTA §12.7.26〕；
- **第 33 章** 强调：“RoCEv2 RC **原生的端到端流控仍在应用层容器 credit 机制之下继续生效**”〔GEV §33, p.238〕。

### 3.1 两级流控的精确对比与协作机制

| 维度 | 底层：IB RC 原生端到端流控（L4 硬件） | 上层：GVRSP 容器 Credit 流控（L7 应用） |
|---|---|---|
| **规范出处** | IBTA Vol.1 §9.7.7.2（p.371–381, C9-150.2.1…C9-163） | GigE Vision 3.0 Ch33（p.238–240, CR-655st…CR-661sr） |
| **控制粒度** | **1 个信用 = 1 个单 QP 上的 Receive WQE**（单个 buffer） | **1 个信用 = 1 个完整 GenDC 容器（块）**（可能跨越多个 Flow/QP、多个 buffer + duplicate） |
| **作用范围** | **单条 QP 各自独立**（Flow 0、Flow 1、Flow 2 互不知晓） | **整个 Stream Channel 统一计数**（跨该通道全部 Flow/QP） |
| **携带方式** | 硬件自动捎带在每个 **ACK 的 `AETH.Syndrome[4:0]`**（5-bit 对数编码 `0..32768`）+ `MSN`；必要时发主动 ACK | 接收端软件经 **Flow 0 的 RC SEND 上行**发送 4 字节 **`MSG_CREDITS`** 消息 |
| **发送门控公式** | 硬件比较 `SSN ≤ LSN`（`LSN = MSN + Credit`）；超限时成为“受限 WQE”，仅发首包置 AckReq 后暂停等待 | 相机固件/逻辑检查 `credit_cnt > 0`；`≤ 0` 时不得开始发新块〔CR-658st〕 |
| **信用不足时的行为** | 传输层阻塞 SQ 等待新 WQE 或触发 RNR NAK（若刚好在一帧中间卡死，会产生延迟抖动与半帧阻塞） | 相机在**完整块边界**自主决定：**整块丢弃**（跳 Container `Id`）或**整块排队**〔GEV §33.1, p.238〕 |
| **溢出/异常处理** | AETH 编码向下取整，无溢出断链语义 | 若收到使计数 `> RSCCMAXx` 的 `MSG_CREDITS`，发送端**必须立即释放所有已连接 QP**〔CR-660st〕 |

### 3.2 为什么必须同时存在两级流控？

```mermaid
%%{init: {"theme": "base", "themeVariables": {"darkMode": true, "background": "#0d1117", "primaryColor": "#1e3a5f", "primaryTextColor": "#f8fafc", "primaryBorderColor": "#38bdf8", "lineColor": "#38bdf8", "textColor": "#f8fafc", "actorBkg": "#1e3a5f", "actorBorder": "#38bdf8", "actorTextColor": "#f8fafc", "actorLineColor": "#60a5fa", "signalColor": "#38bdf8", "signalTextColor": "#f8fafc", "labelBoxBkgColor": "#1e293b", "labelBoxBorderColor": "#38bdf8", "labelTextColor": "#f8fafc", "loopTextColor": "#f8fafc", "noteBkgColor": "#312e81", "noteBorderColor": "#818cf8", "noteTextColor": "#f8fafc"}}}%%
sequenceDiagram
    participant Host as 主机接收端（应用 + RNIC）
    participant Cam as 相机发送端（GVRSP + RNIC）
    Note over Host: 1. 先按 BLT 为整块(含所有 Flow & duplicate) post Receive WQE（CR-661sr）
    Note over Host: （此时主机 RNIC 各 QP 的本地 L4 RQ 信用计数同步 +N）
    Host->>Cam: 2. Flow 0 上行 RC SEND: MSG_CREDITS(1)
    Cam-->>Host: RC ACK（正面确认上行消息）
    Note over Cam: 3. L7 容器 Credit +1（>0 允许发块）
    par 多 Flow 并行发送同一 GenDC 容器
        Cam->>Host: Flow 0 (QP a): RC SEND 描述符（L4 校验 SSN ≤ LSN）
        Cam->>Host: Flow 1 (QP b): RC SEND 图像数据（L4 校验 SSN ≤ LSN）
    end
    Host-->>Cam: Flow 0 / Flow 1 各自回 RC ACK（AETH 捎带最新 MSN + 剩余 WQE 信用）
    Note over Cam: 4. 块提交发送时 L7 Credit -1（CR-657st）
    Note over Host: 5. 所有 Flow 的 WC 到齐 → 交付整块 → 重新 post WQE → 再发新 MSG_CREDITS
```

1. **消除多 Flow“半帧卡死”**：如果主机只给 Flow 0 挂了缓冲、还没来得及给 Flow 1 挂缓冲，L4 信用允许 Flow 0 开始发，但 Flow 1 会卡在 RNR；有了 L7 容器 Credit + `CR-661sr`（**必须先把整个容器所有 Flow 的所有 buffer 全部 post 好 WQE，才能发 `MSG_CREDITS`**），确保只要相机拿到 1 个 L7 Credit，**所有关联 QP 的 L4 WQE 必然早已就绪**，正常工况下彻底消除 RNR NAK！
2. **保证实时相机“整帧丢弃”而不是背压堵死传感器**：工业相机多为恒定帧率实时流，主机偶尔处理不过来时，通过停发 `MSG_CREDITS` 让相机在帧边界干净地丢掉整帧（并递增 Container `Id` 告知主机），而非在发送队列里堆满半截数据包。
3. **L4 端到端信用作为上行与异常兜底**：在反向通道（主机→相机 Flow 0 发送 `MSG_CREDITS` / `MSG_TRIGGER`）没有 L7 Credit，完全依靠 IB RC 原生 L4 端到端信用和发送端充足的 RQ WQE 来保驾护航！

### 3.3 跨规范暗线：禁用 SRQ（`CR-662sr`）与 IBTA `C9-150.2.1` 的双重自洽！

> [!IMPORTANT]
> 仔细比对两本规范，会发现一个极其精妙的互锁关系：
> 1. **GigE Vision 3.0 侧**：`CR-662sr` 明确**禁止** GVRSP 接收端使用共享接收队列（SRQ），给出的直接理由是：SRQ 会把多个 QP 的入站消息混入同一个公共 WQE 池，无法保证各 Flow 按 Buffer Layout Table 一一顺序落盘〔GEV §34, p.241〕。
> 2. **IBTA / RoCEv2 侧**：`C9-150.2.1` 明确规定——**不关联 SRQ 的 HCA 接收队列必须产生端到端信用（CM REQ `End-To-End Flow Control = 1`），而关联了 SRQ 的接收队列不得产生端到端信用（必须置 0 并在 AETH 填 `11111` 无效信用）**〔IBTA §9.7.7.2, p.372; §12.7.26, p.736〕！
> 3. **双向闭环**：因为 GVRSP 既要求两端都支持 `End-To-End Flow Control`（表 31-1），又要求每个 Flow 按 BLT 精确对齐，**禁用 SRQ 在两本规范上同时是唯一合法解**！主机端切记：建 QP 时 `srq` 必须为 `NULL`，而 **CQ 可以按需共享**（通过 `WC.qp_num` 区分 Flow）。

---

## 4. `CR-653st` 背后的传输层硬逻辑：用“总是 ACK”隔离 RC QP 错误态

GigE Vision 3.0 §32 有一条初学者很容易忽略、但对相机固件/FPGA 极其致命的规定：

> **〔GEV CR-653st, p.236〕**：发送端在 GVRSP 模式下，必须**始终**准备好接收、接受并正面确认任何不大于 `RSCUMAXx` 的上行消息，**即使消息类型不支持、或在 Flow 0 以外的 GenDC Flow 上收到、或操作无法执行**，也**不得产生任何 IB/RoCEv2 传输层错误**；应用层错误应经 GVCP 消息通道带外报告。

为什么规范如此强调“连 Flow 1、Flow 2 上误发的上行消息都要正常接收并正面 ACK”？把 IBTA 第 9/10 章状态机摆在旁边，真相一目了然：

| 如果相机在 Flow 1/2（或 Flow 0）上偷懒不处理 | IBTA RC 传输层会发生什么？ | 对 GVRSP 流通道的连锁灾难 |
|---|---|---|
| **不给 Flow 1/2 挂 Receive WQE** | 收到误发上行消息 → 相机硬件回 **`RNR NAK`** → 主机 `RNR Retry Count` 耗尽 → 主机 QP 进入 **`Error`** | 触发单 QP 故障 → 整个 Stream Channel 跌入 **`Stream Interrupted`**，所有 Flow 图像采集全部中断！ |
| **挂的 Receive WQE 缓冲 `< RSCUMAXx`** | 主机发送合法长度（`≤ RSCUMAXx`）的消息超出缓冲 → 相机硬件回 **`NAK-Invalid Request`**（Responder Class C）→ **两端 QP 立刻进入 `Error`**〔IBTA C9-91〕 | 立刻中断整个 Stream Channel，且主应用难以区分硬件故障还是非法上行指令 |
| **正确做法（满足 CR-653st）** | **每个 Flow 的 QP（含 Flow 1..N）** 均预挂环形池中足够多、单缓冲 `≥ RSCUMAXx` 的 Receive WQE → 硬件正常收下并回 **正面 ACK** → 软件/逻辑检查：非 Flow 0 或未知 opcode 直接丢弃并回补 WQE，需要报错则发 GVCP `EVENT_CMD` | **RC QP 永远保持健康 `RTS` 状态**，数据面零抖动，错误通过 GVCP 带外优雅上报 |

---

## 5. 要点回顾与自测

1. `RC + SEND` 让相机免于管理主机 VA/`R_Key`，同时赋予接收端通过 `WC.byte_len` 精确感知短包、空包和零拷贝拆分 GenDC 描述符与图像数据的能力。
2. GVRSP 是**双级信用流控**：底层 IB RC 端到端信用管单 QP 的 WQE，上层 `MSG_CREDITS` 管跨 QP 的整块 GenDC 容器；先 post 全块 WQE 再发 Credit（CR-661sr）使正常流程永不触发 RNR NAK。
3. 禁用 SRQ（CR-662sr）不仅为了 BLT 顺序匹配，也正好满足 IBTA `C9-150.2.1` 关于端到端信用生效的前提条件。
4. 发送端在**所有 Flow 的 QP** 上都必须预挂 `≥ RSCUMAXx` 的接收缓冲并持续回补，以防 RC 传输层错误把整个流通道拖入 `Stream Interrupted`。

<details><summary>自测：一台相机有 3 个 GenDC Flow（Flow 0/1/2），但上行消息只允许走 Flow 0。请问相机在 Flow 1 和 Flow 2 的 QP 上还需要准备 Receive Queue / Receive WQE 吗？为什么？</summary>

**必须准备！** 依据 `CR-651st` 和 `CR-653st`，即便主机违反 `CR-650sr` 在 Flow 1 或 Flow 2 上误发了 `≤ RSCUMAXx` 的上行消息，相机也必须正常接收并正面 ACK，不得产生 RNR NAK 耗尽或 `NAK-Invalid Request` 等 IB/RoCEv2 传输层错误（否则会导致该 QP 进入 Error 态并中断整个 Stream Channel）。相机只需在收到后直接丢弃负载、立即重新 post WQE 即可。

</details>
