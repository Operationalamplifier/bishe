# lxk_code 系统分析与 TA 定位改造及实测方案

初稿日期为 2026-12-11，本次复核日期为 2026-12-14。  
研究对象：现有毕业论文初稿、lxk_code 工程及 d2c_loc 定位仿真代码  
实验路线：自建、可控 LTE 基站，采集自有实验终端的 TA  
文档性质：源码分析、工程设计与实验方案。建议接口、设备拓扑和验收方法不代表已经实现或完成测试。

## 阅读说明

第一部分沿网页控制、终端接收和基站定时三条路径说明已有代码。第二部分说明如何把定时提前量（Timing Advance，TA）整理成论文中的距离差观测。第三部分按实验条件列出设备、操作和能够验证的结论。文中将已有实现、建议改造和待验证假设分开说明。

本次复核对照了论文第二至四章、协议栈与仿真源码、配置和部署产物，并用后端原有计数器离线解析了随附样例日志，结果见 3.3 节。复核没有启动 Web 服务、编译运行协议栈或连接射频设备。下文所述运行关系依据源码，设备能力和空口效果仍需实测。

全文用 UE 表示用户终端，eNB 表示 LTE 基站，EPC 表示核心网。物理层（PHY）负责信号收发和定时估计，媒体接入控制层（MAC）负责调度与命令封装。射频（RF）时间用于标记收发，传输时间间隔（TTI）用于关联子帧。普通 LTE 子帧长 1 ms。

报告中的 10 幅图使用 Mermaid 绘制，支持 Mermaid 的 Markdown 阅读器可直接显示。源码链接指向本机文件，行号对应本次复核的版本。

### 报告结论

1. 网页调用后端启动定制 srsUE，按日志前缀统计标为 MSG3、MSG5 的事件。部分标记来自通用编码分支或内部计数阈值，不能据此判定真实消息次数和接入成功率。
2. 仓库包含 srsENB 和 srsEPC。对已确定的可控基站实验，应以 eNB 侧的初始定时测量、TA 命令及上行残余定时为主要数据源。
3. 现有 Flask、SQLite、回放机制和 React 图表可以复用，但必须增加逐事件存储、终端会话管理、统一时间和独立定位模块。
4. 固定基站和静止终端可用于验证 TA 获取。要标定 TA 与距离变化的关系，还要施加已知时延或改变已知距离。论文中的卫星多时刻定位进一步要求轨迹几何随时间变化，并能分别控制两条链路。
5. 先让一台终端完成接入，记录 TA 并用已知时延标定。再增加参考端与目标端的配对、轨迹驱动实验和定位评价。

### 目录

- [第一部分：现有代码结构与功能分析](#part1)
- [第二部分：面向毕业论文的改造方案](#part2)
- [第三部分：实测设备、方法与验收](#part3)
- [附录：源码与论文依据、实施清单](#appendix)

<a id="part1"></a>

# 第一部分：现有代码结构与功能分析

## 1.1 工程副本与分析基线

工程根目录为 [lxk_code](/Users/jiaqi/Documents/毕设/lxk_code)。

| 目录或文件 | 本次核对结果 | 在后续工作中的用途 |
|---|---|---|
| [242-srsran](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran) | 包含 Web 应用和两套 srsRAN 源码 | 建议作为原始源码基线 |
| [242-srsran 2](</Users/jiaqi/Documents/毕设/lxk_code/242-srsran 2>) | 筛出的 3,453 个文件与第一份逐一比对，相对路径和内容均相同。另保留部分 Git 信息 | 历史追踪参考 |
| [242-srsran 3](</Users/jiaqi/Documents/毕设/lxk_code/242-srsran 3>) | 第一份所选文件均能找到，3,449 个内容相同。差异为根目录 `ue.conf`、Web 的 `README.md`、`backend/main.py` 和 `dashboard/package-lock.json` | 核对原 Linux 部署路径、配置与程序产物 |
| [Defence_System_Manual.md](/Users/jiaqi/Documents/毕设/lxk_code/Defence_System_Manual.md) | 描述原 Linux 主机上的运行方法与成功边界 | 操作背景，不等于当前文件包已就绪 |
| nvm-master | Node 版本管理工具 | 前端环境辅助，与 LTE TA 算法无关 |
| ZIP、TAR 归档 | 不同打包形式的工程材料 | 保存原始备份，无须作为独立系统维护 |

比较口径为按相对路径计算 SHA-256，包含 C/C++、Python、前端源码、脚本、配置和文档，排除隐藏目录、构建输出、依赖目录与缓存。上述计数以第一份选中的文件为准，第三份额外的文件不计入分母。这里比较的是各副本的**同名分支**，`master` 与 `no-msg3` 本身有功能差异。

下文行号默认对应第一份。其 [后端配置](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/242-srs/backend/main.py:14) 指向原主机的 `build/srsue/src/srsue` 和 `/home/lxk/.config/srsran/ue.conf`，不会自动使用工程根目录的同名文件。第三份的 [后端](</Users/jiaqi/Documents/毕设/lxk_code/242-srsran 3/242-srs/backend/main.py:14>) 在模块加载时执行 `sudo -v`，并改用 `output/bin/srsue` 与部署目录的 `ue.conf`。该副本有主分支的 srsUE、srsENB、srsEPC 产物，缺少切换路径指定的 `srsRAN_4G-no-msg3/output/bin/srsue`。后续在一个工作副本中构建，分别核实实际启动的二进制和配置路径。

## 1.2 模块组成与职责

| 模块 | 主要技术或内容 | 现有功能 | 对 TA 定位的价值 |
|---|---|---|---|
| srsUE | C/C++，UE PHY/MAC/RLC/PDCP/RRC/NAS | 定制随机接入、下行解析、上行发送及日志 | 可作为受控软件终端参考，但需先恢复正常协议基线 |
| srsENB | C/C++，eNB PHY/MAC/RRC/S1AP | 上行接收、终端管理、调度、TA 生成 | 推荐的 TA 采集主体 |
| srsEPC | 核心网组件 | 用户鉴权、接入与数据承载相关功能 | 支撑自有测试终端接入，提供接入核验依据 |
| 公共 lib | PHY、MAC PDU、RF、PCAP、信道等 | 信号处理、协议编码解析、硬件接口 | 提供 TA 编解码、证据记录和受控信道基础 |
| Flask 后端 | Python、Flask、flask-cors | 子进程控制、日志计数、回放、查询 | 可扩展为实验服务 |
| SQLite | summary_minutely、msg3_stat_minutely | 分钟快照，含累计计数和按 RNTI 分桶的直方图 | 定位需另存逐事件数据、会话和结果 |
| React 看板 | TypeScript、Vite、Recharts | 控制按钮、实时统计、历史查询 | 可改成 TA 曲线、配对质量和定位结果展示 |
| remote 辅助脚本 | Python | 从外部 EPC 日志统计 Attach Complete 并上报 | 辅助接入统计，不提供 TA 观测 |

上述协议栈位于 [srsRAN_4G-master](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/srsRAN_4G-master)，Web 应用位于 [242-srs](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/242-srs)。

### 图 1：现有系统的模块架构与实际运行关系

```mermaid
flowchart TB
    UI["浏览器：React 看板<br/>开发服务通常使用 5173"]
    API["Flask 后端：5001<br/>进程控制、日志计数、查询"]
    UE["定制 srsUE 进程<br/>当前 Web 的实际启动对象"]
    RF["RF 设备接口<br/>原部署使用 UHD"]
    SDR["SDR 硬件"]
    CELL["实验环境中的 LTE 基站<br/>不由当前 Web 自动启动"]
    PARSER["Counters<br/>匹配日志前缀"]
    DB["SQLite<br/>分钟快照与直方图"]
    REPLAY["TestReplayer<br/>读取已有文本日志"]
    EPCLOG["外部 EPC 日志"]
    REMOTE["remote 辅助脚本<br/>Attach Complete 计数"]
    SRC["仓库还包含 srsENB / srsEPC<br/>存在源码，未纳入当前启动链"]

    UI -->|"HTTP 查询与控制"| API
    API -->|"POST /start：sudo srsue ue.conf"| UE
    UE <--> RF
    RF <--> SDR
    SDR <-->|"LTE 射频链路"| CELL
    UE -->|"stdout / stderr"| PARSER
    REPLAY --> PARSER
    PARSER -->|"内存快照"| API
    PARSER -->|"MinuteDumper 写入快照"| DB
    DB --> API
    EPCLOG --> REMOTE
    REMOTE -->|"POST /metrics/set_attach_count"| API
    API -->|"更新 attach_count"| PARSER
    SRC -.->|"可用于后续基站侧改造"| CELL
```

图 1 中，`/start` 管理本机的 UE 进程。独立的 [remote 脚本](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/242-srs/remote/log_processor.py:24) 只统计去除首尾空白后整行等于 `UL NAS: Received Attach Complete` 的记录，默认每 5 秒推送累计数。该数值没有逐终端会话和测量时刻，无法与某次 RAR 直接对应。

## 1.3 后端关键类与接口

后端主要集中在 [main.py](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/242-srs/backend/main.py)。

### 1.3.1 内部接口

| 类或方法 | 输入 | 当前处理 | 输出与局限 |
|---|---|---|---|
| Counters.count(line) | 单行文本日志 | 按字符串前缀识别接入统计 | 更新计数，不解析 TA |
| Counters.snapshot() | 无 | 读取内存累计值 | 返回 summary，没有逐终端 TA 序列 |
| LogRunner.start(cmd, cwd, env) | 命令及运行环境 | 启动子进程，建立 stdout/stderr 读取线程 | 方法无显式返回值，进程状态由 `status()` 查询 |
| LogRunner._read_stream(which) | 输出流标识 | 写日志并调用 count | 没有补齐 RF 时间、协议事务标识 |
| LogRunner.stop(sig, kill_after) | 停止参数 | 给已记录进程发信号，必要时强制停止 | 后续需完善进程组和退出确认 |
| TestReplayer.start_once(path) | 文本日志文件 | 逐行送入同一计数器 | 返回文件名和读取行数，HTTP 层另取统计快照 |
| TestReplayer.start_replay(path, interval_ms, max_lines) | 文件及回放速度 | 逐行回放 | 回放间隔不是原始空口观测间隔 |
| MetricsDB.upsert_minutely(...) | 分钟时间及累计统计 | 写入 SQLite | 不能替代逐观测数据库 |
| MinuteDumper.dump_once(ts) | 可选落库时间 | 当前快照按分钟存储 | 时间代表统计落库，不代表 TA 测量 |

接口实现见 [Counters](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/242-srs/backend/main.py:82)、[LogRunner](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/242-srs/backend/main.py:242) 和 [TestReplayer](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/242-srs/backend/main.py:310)。统计字段的含义要回到打印日志的代码核对。

| 看板字段 | 日志实际触发条件 | 能据此判断什么 |
|---|---|---|
| `msg3_total` | [上行编码](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/srsRAN_4G-master/lib/src/phy/ue/ue_ul.c:646) 在有上行授权的分支调用 PUSCH 编码后打印，未单独判断是否为 Msg3，也未以编码成功为打印条件 | 反映带该前缀的日志计数，不能直接换算成功发送的 Msg3 数 |
| `msg3_failed` | [竞争解决处理](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/srsRAN_4G-master/srsue/src/stack/mac/proc_ra.cc:623) 在标识不相等时打印失败，同时置成功标志并调用 `complete` | 日志标签与该分支的状态处理不一致，不能直接计算接入失败率 |
| `msg5_total` | [PDCP 发送路径](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/srsRAN_4G-master/lib/src/pdcp/pdcp_entity_lte.cc:209) 在通用发送处理中打印，未单独识别 Msg5 | 不能据此确认发送了特定 RRC 消息 |
| `msg5_success` | [临时 RNTI 计数](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/srsRAN_4G-master/srsue/hdr/stack/mac_common/mac_common.h:87) 超过传入的次数阈值时打印 | 只能确认计数条件满足，不能替代鉴权或承载建立证据 |

`msg3_total` 还受缓存淘汰影响。计数器用最近使用的 RNTI 缓存保存次数，淘汰时将 5 次及以上归入同一桶，汇总时按 5 次折算。`msg3_stat` 各桶表示当前及已淘汰记录的分布，某个 RNTI 可以从低次数桶移到高次数桶，桶值之差不能直接解释为新增终端数。

### 1.3.2 已有 HTTP 接口

| 方法与路径 | 现有含义 | 后续使用边界 |
|---|---|---|
| GET /healthz | 返回服务健康标记 | 只说明 Flask 可响应 |
| GET /status | 查询 runner 的 PID、运行状态、最近输出 | 不代表无线同步或接入成功 |
| POST /start | 执行配置中的 sudo srsue ue.conf | 当前不是启动基站 |
| POST /stop | 停止 runner 管理的进程 | 需检查实际退出状态 |
| POST /toggle | 切换下一次启动采用的可执行路径 | 不切换已经运行的进程 |
| POST /reset | 重置本地消息计数、直方图和 `time_range` | 保留外部 `attach_count` 和既有数据库记录 |
| GET /summary | 读取共享计数器的当前快照 | 结果不含逐次 TA |
| GET /top、/msg3_stat、/msg3/{rnti} | 按 RNTI 查询排名、分桶与单项计数 | 单项查询受缓存淘汰影响 |
| POST /test/parse_file | 一次性解析文本，写入当前分钟的统计快照 | 多次调用会重复计数，同分钟写入会更新原快照 |
| POST /test/replay/start | 按指定间隔回放文本日志 | 可复用机制，需另建 TA 回放数据契约 |
| GET /test/replay/status、POST /test/replay/stop | 回放状态与停止 | 仅针对文本回放器 |
| POST /metrics/set_attach_count | 接收外部 attach 计数 | 不是接收终端测量 |
| POST /metrics/dump_once | 立即写入指定分钟或当前分钟的快照 | 同一时间键执行更新 |
| GET `/metrics/summary/*`、`/metrics/msg3stat/*` | 两组均提供 `range`、`interval`、`recent`，分别查区间序列、区间差值及最近记录与差值 | 缺分钟、计数重置或进程重启时，差值不宜解释为单分钟事件量 |

其中，启动和切换逻辑见 [main.py:609](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/242-srs/backend/main.py:609) 与 [main.py:687](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/242-srs/backend/main.py:687)。

[前端](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/242-srs/dashboard/src/SrsStatsDashboard.tsx:213) 默认每秒轮询一次 `http://127.0.0.1:5001/summary`，用 `Date.now()` 标注曲线。异机浏览时，回环地址指向浏览器所在主机。网页取数时刻、数据库分钟键和无线测量时刻分别属于展示、统计和观测三个环节。

实时进程和文件回放共用一个 `Counters`，分钟线程也读取同一份快照。核对旧日志时应隔离实时流，使用独立计数器和测试库。新系统按 `run_id` 分开保存实时与回放结果，避免把一次回放算成第二次实验。

## 1.4 定制 srsUE 的 TA 接收链路

随机接入响应（RAR）可携带多个响应子项。每个前导标识（RAPID）对应一组初始 TA、上行授权和临时小区无线网络标识（临时 C-RNTI）。RA-RNTI 与随机接入机会相关，不能单独确定终端身份。

### 图 2：现有 UE 侧 RAR 与后续数据处理链路

```mermaid
sequenceDiagram
    participant PHY as UE PHY
    participant MAC as UE MAC
    participant RA as ra_proc
    participant HARQ as 下行 HARQ
    participant DEMUX as demux
    participant BACK as 日志与 Counters
    PHY->>PHY: 搜索下行 DCI、解码 PDSCH
    PHY->>MAC: tb_decoded，提交解码结果
    alt RA-RNTI 分支且 ack[0] 为真
        MAC->>RA: tb_decoded_ok(cc_idx, grant.tti)
        RA->>RA: 遍历携带 RAPID 的子项
        RA->>BACK: 输出子项 TA、前导和计数
        RA->>RA: 前导匹配后请求应用 TA
        BACK->>BACK: 更新前缀计数，未提取 TA
    else 普通单播下行数据
        MAC->>HARQ: dl_harq 实体处理传输块
        alt 成功解码且 RNTI 等于本机 C-RNTI
            HARQ--xDEMUX: push_pdu 已注释
        else 成功解码且 RNTI 不同
            HARQ->>DEMUX: push_pdu_temp_crnti
            DEMUX->>DEMUX: 若含 TA CE，解析时传入 tti=0
        end
    end
```

[UE 的 `mac::tb_decoded`](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/srsRAN_4G-master/srsue/src/stack/mac/mac.cc:411) 直接将成功解码的 RAR 交给随机接入过程。图中的 `ack[0]` 表示本地解码结果，不能当成基站收到的下行 HARQ 反馈。普通单播数据才进入图示的下行 HARQ 分支。

| 位置 | 已有能力 | 已发现的限制 |
|---|---|---|
| cc_worker::decode_pdcch_dl | 搜索下行控制信息 | RA-RNTI 搜索写死为 2，并遍历临时 RNTI |
| ra_proc::tb_decoded_ok(cc_idx, tti) | 解析 RAR 子项 | 观察多个 RAR 与主动接入状态处理混合 |
| rar_subh::get_ta_cmd() | 取出初始 TA 命令 | 字段存在不等于已正确关联长期目标 |
| demux::parse_ta_cmd(subh, tti) | 解析后续 6 bit 调整命令 | 正常数据入口被截断，临时 RNTI 分支传入 tti=0 |
| ta_control | 更新本机 PHY 的时间提前状态 | 是本机共享状态，不是每个观测目标的独立记录 |

源码依据：[cc_worker.cc:438](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/srsRAN_4G-master/srsue/src/phy/lte/cc_worker.cc:438)、[proc_ra.cc:393](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/srsRAN_4G-master/srsue/src/stack/mac/proc_ra.cc:393)、[demux.cc:305](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/srsRAN_4G-master/srsue/src/stack/mac/demux.cc:305)。

阅读 RAR 日志时应区分“遍历到某个子项”和“本机采用该命令”。[遍历代码](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/srsRAN_4G-master/srsue/src/stack/mac/proc_ra.cc:414) 对每个带 RAPID 的子项先调用 `process_timeadv_cmd`，其 [默认参数](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/srsRAN_4G-master/srsue/hdr/stack/mac/proc_ra.h:84) 为 `add_ta=false`。仅在后续前导匹配分支显式传入 `true`，且 [定时器判断](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/srsRAN_4G-master/srsue/src/stack/mac/proc_ra.cc:341) 仍会影响是否调用 PHY。日志中的 `RAPID=` 打印了本机 `sel_preamble`，真实子项前导应读 `get_rapid()`。

`cur_time` 在上述遍历中逐项递增，又会在 [资源选择](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/srsRAN_4G-master/srsue/src/stack/mac/proc_ra.cc:250) 时按条件递减。后端 `time_range` 仅保存首个和最近一个解析值，既不能换算时长，也不能用于检测丢包。

可控基站实验以 eNB 记录为主。采用实体手机时可独立验证基站链路。采用软件 UE 时，应先验证随机接入、竞争解决、下行分发和 TA 应用，再用 UE 日志核对基站记录。

## 1.5 eNB 中已有的 TA 生成链路

基站从随机接入前导生成初始 TA，随后根据上行残余定时决定是否发出调整命令。记录这两个阶段的测量和命令，可以核对每条 TA 的来源及控制响应。

### 图 3：已有 eNB TA 生成与控制链路

```mermaid
flowchart TB
    PRACH["接收 PRACH"]
    DET["prach_worker::run_tti<br/>检测前导、时间偏移、峰值质量"]
    RACH["mac::rach_detected<br/>关联 TTI、前导、小区、临时 RNTI"]
    RAR["mac::assemble_rar<br/>封装初始 TA 与上行授权"]
    DL["下行调度、PHY 编码与 RF 提交"]
    UL["接收 PUSCH / PUCCH"]
    MEAS["PHY 定时估计<br/>ta_us 与质量"]
    MAC["mac::ta_info"]
    FSM["TA 控制状态机<br/>测量平均、阈值、等待"]
    QUEUE["ue::set_ta<br/>形成并排队调整命令"]
    PACK["ue::generate_pdu / allocate_ce<br/>把 TA CE 装入下行 MAC PDU"]

    PRACH --> DET -->|"偏移通过门限"| RACH --> RAR --> DL
    DL -->|"UE 成功接收并应用后"| UL
    UL --> MEAS -->|"通过通道判据"| MAC --> FSM
    TICK["get_ul_sched → ue::tic<br/>推进控制器计时"] --> FSM
    FSM -->|"满足触发条件"| QUEUE --> PACK --> DL
```

### 1.5.1 初始 TA

1. `prach_worker` 收集前导所在的一个或多个子帧，以首个子帧的 TTI 标识接收窗口。检测器返回前导编号、偏移 `prach_offsets`（秒）和峰均比 `prach_p2avg`。
2. 日志先打印检测结果。只有偏移换算成微秒后严格小于 `max_prach_offset_us` 的候选才进入 MAC。对非负偏移，`uint32_t(offset / (16 Ts))` 相当于向下取整。
3. `mac::rach_detected` 将处理任务放入队列。普通新接入分配临时 C-RNTI，匹配到基站下发的 PDCCH order 时可沿用已有 RNTI。分配或调度失败时，检测记录可能没有对应 RAR。
4. `mac::get_dl_sched` 取出调度结果，`assemble_rar` 把一个或多个子项写入同一 RAR。每项分别有前导标识、初始 TA、上行授权和临时 C-RNTI。

接口见 [prach_worker.cc:141](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/srsRAN_4G-master/srsenb/src/phy/prach_worker.cc:141)、[mac.cc:560](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/srsRAN_4G-master/srsenb/src/stack/mac/mac.cc:560)、[mac.cc:930](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/srsRAN_4G-master/srsenb/src/stack/mac/mac.cc:930)。

这里有两级离散化。当前 LTE 基站的 [PRACH 配置](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/srsRAN_4G-master/srsenb/hdr/phy/phy.h:111) 零初始化，[常规初始化路径](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/srsRAN_4G-master/srsenb/src/phy/phy.cc:92) 未开启频域偏移估计。使用长前导时，[时域估计](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/srsRAN_4G-master/lib/src/phy/phch/prach.c:847) 的偏移为峰位置索引除以 $1250\times839$，相关峰索引每增加 1，偏移约增加 $0.954\,\mu s$。再按 $16T_s\approx0.521\,\mu s$ 转成命令，峰位置索引 0、1、2、3、4 依次得到 TA 索引 0、1、3、5、7。即使平滑改变时延，也可能跳过部分 TA 档位。此例只适用于该检测分支，不能据此推断所有设备的测距分辨率。

应同时保存检测器输出、量化后的索引、RAR 子项及其计划发送时刻。PHY 日志的 `offset=… us` 是偏移微秒数，[MAC 日志](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/srsRAN_4G-master/srsenb/src/stack/mac/mac.cc:621) 的 `offset=%d` 已是 TA 索引。两处同名字段单位不同。

### 1.5.2 连接态 TA

1. PHY 对物理上行共享信道（PUSCH）或物理上行控制信道（PUCCH）的参考信号估计残余定时。[两条估计路径](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/srsRAN_4G-master/lib/src/phy/ch_estimation/chest_ul.c:311) 均将结果舍入到 0.1 μs，部分异常分支也会写入 0。因此 `ta_us=0` 需要结合估计有效性解释。
2. PUSCH 路径要求信噪比至少达到 [1 dB](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/srsRAN_4G-master/srsenb/hdr/phy/lte/cc_worker.h:67)、开启定时测量且结果为有限数。这里没有以传输块 CRC 正确作为上报前提。PUCCH 路径要求 `detected` 和 `ta_valid` 同时成立。
3. `mac::ta_info(tti, rnti, ta_us)` 检查用户是否活跃，仅将定时值传给该 UE 的控制器。载波、质量和接收时间须在上游另行保留。`mac::ue_cfg` 启动控制器。新测量通过 `push_value` 驱动判断，[上行调度](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/srsRAN_4G-master/srsenb/src/stack/mac/mac.cc:977) 还通过 `ue::tic` 推进计时。
4. 控制器触发时，[`ue::set_ta`](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/srsRAN_4G-master/srsenb/src/stack/mac/ue.cc:287) 将调整量拆成一个或多个 6 位命令并尝试入队。每次拆分允许负 31 至正 32 档，再加 31 编码。当前循环在恰好用完正 32 或负 31 档时还会再迭代一次，生成零调整编码 31。测量回调和计时路径都可能通知调度器有待发的 TA 控制单元（CE）。
5. 下行新传时，`generate_pdu` 调用 `allocate_ce` 取出命令并组装传输块（TB）。从发出调度请求到终端生效之间的核验方法见 2.4 至 2.7 节。

PUSCH 测量上报见 [cc_worker.cc:354](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/srsRAN_4G-master/srsenb/src/phy/lte/cc_worker.cc:354)，PUCCH 上报见 [cc_worker.cc:453](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/srsRAN_4G-master/srsenb/src/phy/lte/cc_worker.cc:453)。

[控制器](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/srsRAN_4G-master/srsenb/hdr/stack/mac/ta.h:64) 在测量状态下最多保留最近 16 个值。至少有 1 个值，且已积累 4 个值或内部计时达到 100 ms，才计算均值并换算为四舍五入后的档数。仅当 `abs(ta_n) > 1` 时才触发，随后清空窗口并进入 20 ms 禁止期。未越过阈值时不会因达到 100 ms 就清空窗口。禁止期内控制器暂停接纳测量，PHY 仍可能上报。上述时间均不能当成固定 TA 采样周期。

### 1.5.3 必须区分的三个 TA 量

| 名称 | 含义 | 能否直接乘以距离系数 |
|---|---|---|
| RAR TA 原始索引 | 初次随机接入时发出的调整量 | 仅在初始定时基准明确时，作相应距离等效解释 |
| MAC CE 原始命令 | 对当前状态的增量调整编码 | 不能把原始编码直接当绝对距离 |
| PHY 上行 ta_us | 接收信号相对接收定时的残余偏差 | 不是未经补偿的全传播时延，需与当前状态共同解释 |

初始 TA、后续命令和 PHY 残差同时保留，才能判断“TA 不变”是距离没有明显变化、控制器未触发、没有新上行测量，还是数据记录发生缺失。

## 1.6 已确认的问题及其影响

| 问题 | 证据或表现 | 对本课题的影响 | 处理优先级 |
|---|---|---|---|
| 当前网页启动 UE 而非基站 | /start 固定使用 srsue 与 ue.conf | 与论文角色不一致 | 第一轮处理 |
| TA 没有逐事件存储 | Counters 未提取 TA，数据库只保留统计快照 | 定位缺少原始观测 | 第一轮处理 |
| `cur_time` 会重复或回退 | RAR 遍历递增，资源选择时可递减 | 无法对齐轨迹或检出漏记 | 第一轮处理 |
| 消息标签与协议结果不一一对应 | 通用编码路径打印 MSG3、MSG5，内部计数触发成功标签 | 看板计数不能作为接入验收依据 | 第一轮处理 |
| 缺少稳定终端会话 | 统计主要以 RNTI 为键 | RNTI 复用、重接入会串接数据 | 第一轮处理 |
| 定制 UE 的正常 demux 入口被注释 | dl_harq 中 push_pdu 被注释 | 软件 UE 基线不可靠 | 使用软件 UE 时必须处理 |
| HARQ 新传判定被固定 | is_new_transmission 恒真 | 重传与新数据混淆 | 使用该 UE 分支时必须处理 |
| no-msg3 不是明确的协议模式 | 修改 pending，并在 UL 编码入口提前返回错误 | 不能作为标准测量终端基线 | 不作为主实验分支 |
| 初始量化、连接态控制与理想仿真不同 | 截断、平均、阈值与等待 | 仿真误差模型需标定 | 标定阶段处理 |
| 多个绝对路径绑定原主机 | 可执行、配置、日志路径写死 | 移植与复现实验困难 | 环境整理时处理 |
| 构建产物与本机平台不匹配 | 现有程序为 Linux x86-64，当前为 Mac ARM64 | 无法原样运行射频程序 | 在 Linux 重新构建验证 |

UE 入口与 HARQ 修改可见 [dl_harq.cc:363](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/srsRAN_4G-master/srsue/src/stack/mac/dl_harq.cc:363) 和 [dl_harq.cc:395](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/srsRAN_4G-master/srsue/src/stack/mac/dl_harq.cc:395)。

no-msg3 分支的上行编码提前返回见 [ue_ul.c:623](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/srsRAN_4G-no-msg3/lib/src/phy/ue/ue_ul.c:623)。不能从“no-msg3”目录名推导它只改变某一种消息或已经验证为纯接收程序。

## 1.7 现有系统应该怎样复用

建议以现有 LTE 基站协议栈为基础，复用 RF 接口和 MAC 抓包（PCAP）能力，另建逐事件记录和定位计算模块。Flask、SQLite 和 React 继续负责实验管理与展示。原有计数用于辅助排查，定位输入由基站观测生成。

手册所述 X300 对应 [第三份配置](</Users/jiaqi/Documents/毕设/lxk_code/242-srsran 3/ue.conf:38>)。[第一份根目录配置](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/ue.conf:42) 的有效 `device_args` 只列收发帧大小。手册的自动启动脚本未在当前解包目录中找到。正式实验前需核对实际加载的配置、国产 SDR 驱动适配、时间戳能力、采样率与固件版本。

<a id="part2"></a>

# 第二部分：面向毕业论文的改造方案

## 2.1 改造目标与论文对应关系

论文以一个可控基站、一个已知位置的参考终端和一个待定位目标终端为研究对象。目标坐标在求解时未知，实验室虚拟坐标仅供信道生成和独立评价使用。单端采集、双端差分和多时刻定位分别回答数据能否取得、公共项能否抵消、剩余几何信息能否确定位置这三个问题。

| 论文内容 | 系统必须提供的能力 | 对应改造 |
|---|---|---|
| TA 字段与状态恢复 | 区分初始 TA、增量命令、实际定时基准 | 事件记录、会话和状态恢复 |
| 公共补偿与参考端差分 | 同一服务卫星或模拟轨迹、时刻匹配且补偿可共享的双端观测 | 时间匹配、标定和差分模块 |
| 多时刻定位 | 有效变化的轨迹几何和物理观测时间 | 轨迹接口、动态信道 |
| 未知偏差联合估计 | 明确每段偏差模型及参数数量 | 可配置定位模型 |
| 量化区间与地形约束 | 保留观测区间和候选区域 | 区间求解、WGS-84/高程接口 |
| 系统实现与验证 | 实验可重复，数据可追溯 | 实验清单、原始事件、真值与结果分离 |

[第二章](/Users/jiaqi/Documents/毕设/毕业论文/chap/chap2.tex:19) 给出观测与差分模型，[第三章](/Users/jiaqi/Documents/毕设/毕业论文/chap/chap3.tex:44) 的主仿真使用理想参考距离，[地形扩展试验](/Users/jiaqi/Documents/毕设/毕业论文/chap/chap3.tex:150) 才对两端分别量化。[第四章 4.2 节](/Users/jiaqi/Documents/毕设/毕业论文/chap/chap4.tex:6) 已说明软件组成和 TA 信息来源，并将结构化记录、配对和实测定位列为待接入功能。4.1、4.3、4.4 节仍需补充实际硬件、模拟环境和测试证据。

## 2.2 建议的目标架构

### 图 4：改造后的系统架构

```mermaid
flowchart TB
    subgraph RADIO["Linux 实验机与可控无线链路"]
        EPC["srsEPC<br/>测试用户、接入和承载"]
        ENB["srsENB<br/>PHY / MAC / RRC"]
        SDR["适配后的 SDR"]
        REF["参考 UE<br/>已知位置"]
        TGT["目标 UE<br/>位置对求解器未知"]
        OBS["新增：TA 事件记录器<br/>有界队列与异步写盘"]
        EPC <--> ENB
        ENB <--> SDR
        SDR <--> REF
        SDR <--> TGT
        ENB -->|"测量、命令、会话、时间锚点"| OBS
    end
    subgraph DATA["新增的数据与定位模块"]
        RAW["事件 JSONL、独立 MAC PCAP<br/>配置与时间映射"]
        STATE["会话关联与 TA 状态恢复"]
        CAL["标定、质量过滤、双端配对"]
        GEO["轨迹、参考坐标、坐标系转换"]
        SOLVE["候选搜索与位置 / 偏差求解"]
        RESULT["结果、残差、可行域、失败原因"]
        OBS --> RAW
        ENB -->|"MAC 抓包"| RAW
        RAW --> STATE --> CAL --> SOLVE --> RESULT
        GEO --> CAL
        GEO --> SOLVE
    end
    WEB["改造后的 Flask / React<br/>实验控制、数据查询、结果展示"]
    TRUTH["独立评价数据<br/>目标位置、施加时延、参考真值"]
    EVAL["评价程序<br/>覆盖率、误差、失败率"]
    WEB -->|"运行配置"| ENB
    WEB -->|"核心网配置"| EPC
    RAW --> WEB
    RESULT --> WEB
    RESULT --> EVAL
    TRUTH --> EVAL
```

基站内的记录器随协议栈实时采集，MAC 抓包另行启用。状态恢复、配对和求解先读取归档文件，验证后再接入实时流。图 4 表示通用软件架构，动态试验还需在两条 UE 支路分别施加传播效应，见图 9。

## 2.3 改造的模块划分

下表列出建议开发的模块。C++ 记录器接入基站源码，独立的 Python 分析程序可放在 `/Users/jiaqi/Documents/毕设/ta_positioning`。该目录为规划路径。

| 建议模块 | 职责 | 主要输入 | 主要输出 |
|---|---|---|---|
| recorder，C++ | 在 PHY/MAC 记录结构化事件，异步输出 | 协议上下文、硬件时间 | 原始事件与丢失计数 |
| ingest，Python | 校验格式、去重、存储、导出 | JSONL、PCAP 辅助证据 | 规范化事件表 |
| session，Python | 管理终端身份、RNTI 变更与重接入 | RRC/MAC 会话事件、实验角色配置 | ue_session_id 与角色映射 |
| ta_state，Python | 恢复网络命令状态及连续性 | RAR、CE、发送事务、重传与缺口 | 带有效性标记的状态序列 |
| calibration，Python | 处理固定偏差、定时基准、误差范围 | 标定记录、设备配置、残余定时 | 可解释的距离等效观测 |
| pairing，Python | 按时间、服务段、补偿条件匹配两端 | 两端观测 | 配对差分及质量指标 |
| geometry，Python | 轨迹、时标、坐标和高程处理 | 轨迹文件、统一时间、参考坐标 | 同坐标系下的几何预测 |
| solver，Python | 多候选搜索、区间或加权求解 | 观测、轨迹、先验和误差模型 | 候选位置、残差及可辨识性诊断 |
| evaluation，Python | 使用独立真值评价 | 求解结果、测试真值 | 误差、覆盖率、失败率与图表 |
| experiment_api / dashboard | 运行管理、回放、查询和展示 | 固定实验配置、数据与结果 | API、曲线和状态 |

模块划分的目的，是让采集记录可以脱离网页独立工作，让定位算法可以脱离射频设备复现。

## 2.4 C++ 采集接口的具体改法

### 2.4.1 插桩位置与记录时机

| 现有接口 | 现有可取得的上下文 | 建议增加的记录 | 需要补齐的信息 |
|---|---|---|---|
| `prach_worker::run_tti(sf_buffer*)` | 起始 TTI、载波、前导、偏移秒数、峰均比 | `PRACH_MEAS` | 在门限判断前记录检测序号、窗口时间、阈值及判定结果 |
| `mac::rach_detected(tti, cc, preamble, time_adv)` | 异步任务内分配或复用 RNTI，并提交调度 | `RAR_ASSOC` | 传递检测标识，记录临时会话、是否为已有用户及调度结果 |
| `mac::assemble_rar(..., tti)` | 子项、TA、临时 RNTI、计划下行 TTI | `TA_RAR_BUILT` | 仅记录成功写入的数据，关联 RAR 标识与子项序号，RA-RNTI 从调用处的 DCI 取得 |
| PHY 的 PUSCH、PUCCH 接收处理 | `ta_us`、RNTI、接收 TTI、载波、信号质量 | `UL_TIMING` | 标注本次是否实际估计、质量判据和是否上报，分别保留通道来源 |
| `mac::ta_info`、`ta::push_value`、`ta::tick` | 上报值、窗口统计、状态与定时器 | `TA_WINDOW` | 记录窗口内测量标识、均值、取整档数、触发来源与时间，区分上报和被控制器采纳 |
| `ue::set_ta(int ta)` | 总调整档数、分拆编码、RNTI | `TA_CE_QUEUED` | 入队成功后给每个 CE 绑定独立 `command_id` 和同一窗口标识 |
| `ue::generate_pdu` 与 `allocate_ce` | 载波、HARQ 进程号、TB 序号、取出的命令 | `TA_CE_PACKED` | 子头、CE 与最终 PDU 均写入成功后，绑定命令与逻辑 TB |
| `mac::get_dl_sched(tti_tx_dl, ...)` | 计划 TTI、下行控制信息（DCI）、调度结果 | `DL_TX_SCHEDULED` | 为每次发送尝试分配 `attempt_id`，重传沿用逻辑 TB 标识 |
| `phy_common::worker_end` 与 `radio::tx` | 带发送时间的整段波形、驱动返回结果 | `RF_TX_RESULT` | 按载波、时钟段和计划 TTI 关联调度，另记迟发、欠载及异步错误 |
| `mac::ack_info` 与 `harq_entity::set_ack_info` | 反馈 TTI、RNTI、载波、TB 序号、布尔反馈及调度器匹配结果 | `DL_HARQ_RESULT` | 关联到发送尝试和原 TB，未匹配与超时分别标记 |
| `ue_cfg`、`ue_set_crnti`、`ue_rem` 及 RRC 用户更新 | 创建、重配置、标识变化与释放 | `UE_SESSION` | 补齐实验角色的绑定证据，区分初次建档与重复配置 |
| `txrx` 的 `rx_now` 调用处 | 接收时间、返回状态、本地 TTI | `TIME_ANCHOR`、`CLOCK_RESET` | 记录接收是否成功、硬件时钟段及到实验时间的映射 |

**初始接入的关联。** 在检测点生成 `prach_id`，随 [协议栈转发接口](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/srsRAN_4G-master/srsenb/hdr/stack/enb_stack_lte.h:65) 进入 `rach_detected` 的异步任务和调度记录。不能只凭打印顺序匹配。相同前导发生碰撞时，单个检测结果也不能唯一确定终端。初始 RAR 使用 `rar_id + subentry_idx` 区分子项，再用 Msg3、竞争解决与后续会话证据核实归属。RAR 不走普通单播 TB 的 HARQ 确认流程。

**会话的关联。** `ue_cfg` 也会在重配置时调用。[`ue_set_crnti`](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/srsRAN_4G-master/srsenb/src/stack/mac/mac.cc:230) 会触发配置或竞争解决调度，[`ue::process_ce`](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/srsRAN_4G-master/srsenb/src/stack/mac/ue.cc:421) 还可能通过 `rrc->upd_user` 关联旧标识。应保存同一会话下每个 RNTI 的有效区间。角色在试验端依次接入并核对测试用户后绑定，无法确定时暂存为未知。

**连接态的关联。** [`generate_pdu`](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/srsRAN_4G-master/srsenb/src/stack/mac/ue.cc:547) 有 HARQ 进程号和 TB 序号，但没有下行 TTI，应由 [调用方](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/srsRAN_4G-master/srsenb/src/stack/mac/mac.cc:684) 传入调度上下文。用会话、载波、进程号、TB 序号和新传代次标识逻辑 TB。进程号会复用，单独使用进程号或新数据指示位（NDI）均不唯一。一个 TB 可包含多条命令，一个命令可随同一 TB 有多次发送尝试。

[PHY 反馈入口](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/srsRAN_4G-master/srsenb/src/phy/phy_ue_db.cc:691) 对值为 2 的项跳过回调，因此缺少回调不能直接计为 NACK。[`mac::ack_info`](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/srsRAN_4G-master/srsenb/src/stack/mac/mac.cc:291) 仅收到布尔反馈，[调度器](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/srsRAN_4G-master/srsenb/src/stack/mac/sched_ue_ctrl/sched_harq.cc:399) 才按下行 TTI 和 FDD 反馈时序查找 HARQ 进程。可在此保留匹配结果，分别记录 ACK、NACK、未匹配和超时。反馈只能说明对应 TB 的接收证据。

### 2.4.2 时间戳应在何处取得

在 [txrx.cc:188](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/srsRAN_4G-master/srsenb/src/phy/txrx.cc:188) 中，RF 接收获得 timestamp，随后代码为了计算下行发送时间对它增加 4 ms。

`rx_now` 返回后先检查是否成功，再复制接收时间并绑定接收 TTI。当前调用处未检查返回值，失败或时间跳变要单独记录。PRACH 的 [接收缓冲区](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/srsRAN_4G-master/srsenb/src/phy/prach_worker.cc:119) 保存窗口首个 TTI，应传递同一时间锚点。PUSCH 和 PUCCH 使用各自的接收 TTI。回调执行顺序可能与采样顺序不同。

[`phy_common::worker_end`](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/srsRAN_4G-master/srsenb/src/phy/phy_common.cc:153) 将波形和计划时间提交给 `radio->tx`。该处也未检查返回值。记录驱动提交结果和设备错误后，仍应区分计划发送、已提交、终端成功解码和预计生效。缺少硬件回读时将实际发射时刻留空。

时间记录还应满足下列条件。

- LTE 的帧号和子帧号合成的 TTI 每 10,240 个子帧回绕一次。在接收线程维护连续计数，异步任务沿用原值。正常回绕保持连续，重启或时钟失去连续性时新建时钟段。单个 UE 重接入只需重建其会话，不应重置其他 UE 的基站时钟。
- 同时保存 RF 时间、本机单调时钟和经过校准的 UTC 映射。RF 时间不能默认视为 UTC。
- 保存时间映射误差和有效区间。若硬件不能提供可靠绝对 UTC，可先使用共享的实验相对时间，明确该限制。
- 记录控制器测量窗口的起止时刻。经平均后生成的命令，不能无条件视为命令打印时刻的一次瞬时距离测量。

### 2.4.3 事件记录器的建议接口

以下为设计接口，用于约束实现，不是可直接编译的最终补丁。

```cpp
struct TaEvent {
    EventHeader header;       // run、source、sequence、会话、时间
    EventType type;
    TaEventPayload payload;   // PRACH、CE、UL残差、HARQ、会话等变体
};

// PHY/MAC 只提交已经拷贝必要字段的值对象。
// 队列满时返回失败并累计丢失事件计数，不能阻塞无线线程。
bool try_emit(TaEvent event) noexcept;
```

优先采用单独的观测器，将事件采集与无线控制决策分开。后台写线程负责序列化、批量写盘和刷盘策略。必须记录序列号缺口、队列溢出和进程异常结束。丢失记录时要检查受影响的会话与时段。

[`ue::set_ta`](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/srsRAN_4G-master/srsenb/src/stack/mac/ue.cc:287) 当前未检查 `try_push` 的返回值就递增命令数。[`allocate_ce`](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/srsRAN_4G-master/srsenb/src/stack/mac/ue.cc:500) 先将编码设为 31，再尝试出队，也未检查 `try_pop` 的结果。因此只看日志或最终编码 31，无法区分真实零调整和取值失败。建议让队列元素携带 `command_id`，分别检查入队、出队、写入 CE 和最终 `write_packet` 的结果。失败时记录 `TA_COMMAND_ERROR` 及失败阶段，禁止把失败操作当成成功事件。

`seq` 在尝试投递前分配，同一来源重启时更换 `source_id`。收尾时写出最后分配序号和丢失总数，避免遗漏文件尾部的丢失。正常关闭前排空队列，异常中断的文件标明末尾完整性未知。

## 2.5 从命令到状态：必须保留完整生命周期

### 图 5：建议的 TA 命令事务链

```mermaid
sequenceDiagram
    participant PHY as 基站 PHY
    participant CTRL as TA 控制器
    participant MAC as MAC 调度与封装
    participant UE as 实验 UE
    participant OBS as 事件记录与状态恢复
    PHY->>OBS: UL_TIMING，测量时刻与质量
    PHY->>CTRL: 通过质量判据的 ta_us
    CTRL->>CTRL: 新测量或计时触发判断
    CTRL->>OBS: TA_WINDOW，记录是否触发
    opt 调整量超过阈值
        CTRL->>MAC: set_ta，拆分并尝试入队
        alt 入队及后续组包均成功
            MAC->>OBS: TA_CE_QUEUED，逐条绑定 command_id
            MAC->>OBS: TA_CE_PACKED，绑定逻辑 TB
            loop 初传及可能的重传
                MAC->>OBS: DL_TX_SCHEDULED，独立 attempt_id
                MAC->>PHY: 提交本次下行调度
                PHY->>OBS: RF_TX_RESULT，记录驱动提交结果
                opt 下行已发射
                    PHY->>UE: 携带 TA CE 的下行 TB
                    alt 反馈可匹配
                        UE-->>PHY: HARQ 反馈
                        PHY-->>MAC: ack_info
                        MAC->>OBS: DL_HARQ_RESULT，关联原 TB
                    else 无反馈或未匹配
                        MAC->>OBS: 记录超时或未匹配，保留待定状态
                    end
                end
            end
            OBS->>OBS: 核验接收证据和预计生效时刻
        else 入队、取值或写包失败
            MAC->>OBS: 保留已完成步骤并登记 TA_COMMAND_ERROR
        end
    end
    UE->>PHY: 后续上行信号
    PHY->>OBS: UL_TIMING，核对残余定时
```

图 5 追踪连接态命令。在多次传输中，若首次反馈丢失而重传收到 ACK，首次成功解码的时刻仍可能不确定。应保留可能的生效时间区间，暂不使用跨越该区间的观测。确认后的同一逻辑命令只累计一次。超时未确认或重传耗尽时，冻结受影响的绝对状态，待重新取得可信基准或独立证据后恢复。

状态表可分别保存以下标志。

| 状态 | 含义 | 定位使用方式 |
|---|---|---|
| UNINITIALIZED | 尚无可信初始基准 | 不生成绝对 TA 观测 |
| COMMAND_TRACKED | 初始基准与网络命令记录连续 | 可输出网络侧推导值，不能单凭此标志认定终端已生效 |
| PENDING_DELIVERY | 命令已封装或安排发送，接收情况未确认 | 不把未确认变化直接认定为已生效 |
| GAP | 命令、时间或关联存在缺口 | 中断绝对状态使用，保留原始记录 |
| RESET | 重接入、时钟重置或服务段变化 | 分别重建会话、时钟映射或补偿段，仅在定时基准改变或不明时重新初始化 TA |
| CALIBRATED | 当前段通过指定标定模型与质量检查 | 可作为相应定位模型输入，仍保留不确定度 |

这些状态可作为多个独立标志实现，不要求设计成单一互斥枚举。例如，一条连续命令链也可能因时间映射失效而暂时不能定位。

## 2.6 统一数据契约

### 2.6.1 原始事件公共字段

| 字段 | 含义与要求 |
|---|---|
| schema_version | 事件格式版本，解析器拒绝无法解释的版本 |
| run_id、event_id | 实验标识与事件唯一标识 |
| source_id、seq | 每个生产者实例内单调递增。文件按 `run_id + source_id + seq` 检查缺口，跨线程配对依靠事件关联和物理时间 |
| event_type | 初始测量、RAR、CE、上行残差、HARQ、会话、时间锚点等 |
| ue_session_id、role | 当前会话和参考/目标角色，未完成身份关联时允许暂缺 |
| cell_id、cc_idx、tag_id | 小区、载波与定时组，第一阶段限定单载波单定时组，并明确记录 |
| rnti、rnti_type | 标识数值及其类型，不能只记录一个无类型整数 |
| tti_ext、clock_segment_id、time_kind | 扩展 TTI、时钟段和时刻含义，例如接收测量、计划下行。回调执行时间单独记录 |
| prach_id、rar_id、subentry_idx | 关联一次检测、一次 RAR 和其中具体子项，未进入 RAR 的检测保留拒绝原因 |
| hw_time_ns、utc_time_ns | 硬件时间及已建立映射后的 UTC，无映射时 UTC 留空 |
| time_uncertainty_ns | 时间不确定度，不用主机打印时间冒充测量时间 |
| window_id、command_id、transport_block_id、attempt_id | 分别标识测量窗口、单条 CE、逻辑 TB 和某次发送，与事件类型无关的字段留空 |
| payload | 按类型保存偏移秒数、原始索引、CE 编码、残余微秒数、通道、质量、反馈或错误原因。窗口事件引用原始测量 ID |
| config_id | 当前射频、协议和控制器参数版本 |

纳秒级大整数若通过 JSON 传给 JavaScript，应使用十进制字符串或秒/纳秒拆分，避免超过安全整数范围。缺失数据使用 null 和质量标记，不能补成 0。

下面是一条模拟的封装记录，数值仅用于说明字段含义。

```json
{
  "schema_version": 1,
  "run_id": "example_run",
  "event_id": "enb0:1042",
  "source_id": "enb0",
  "seq": 1042,
  "event_type": "TA_CE_PACKED",
  "ue_session_id": "target_session_1",
  "role": "target",
  "cell_id": "lab_cell",
  "cc_idx": 0,
  "tag_id": 0,
  "rnti": 4660,
  "rnti_type": "C_RNTI",
  "tti_ext": 52010,
  "time_kind": "DL_SCHEDULED",
  "window_id": "window_18",
  "clock_segment_id": "clock_1",
  "hw_time_ns": null,
  "utc_time_ns": null,
  "time_uncertainty_ns": null,
  "command_id": "ta_cmd_37",
  "transport_block_id": "dl_tb_204",
  "payload": {
    "raw_ta_command": 33,
    "delta_nta_ts": 32,
    "harq_pid": 2,
    "tb_idx": 0
  },
  "config_id": "config_hash"
}
```

示例中的 33 是原始编码，`delta_nta_ts=32` 表示增加 32 个基本时间单位。`tti_ext` 对应计划下行子帧，此时还没有成功接收证据或轨迹时间映射。仅凭这一条记录不得更新可用于定位的状态。

### 2.6.2 派生数据与存储

| 数据表或文件 | 内容 | 保存原则 |
|---|---|---|
| runs / manifest | 软件版本、配置哈希、硬件、时间源、实验目标 | 每次实验创建独立记录 |
| ue_sessions | 实验终端、角色、RNTI 生命周期与映射证据 | 不跨重接入盲目拼接 |
| ta_events | 全部原始事件 | 只追加，保留来源和缺口 |
| ta_states | 按状态恢复版本得到的累计命令状态 | 能从原始事件重新生成 |
| calibrated_observations | 单端观测时刻、服务段、轨迹与补偿标识、标定版本、距离等效值、误差范围和状态年龄 | 保留原始状态与测量引用，记录采用命令还是经标定的联合估计 |
| paired_observations | 两端观测 ID、各自时刻、时间差、有效性、目标减参考的差值及误差预算 | 记录失败配对和拒绝原因，双端原始值可追溯 |
| solutions | 模型参数、候选位置、残差、求解诊断 | 记录算法版本和使用的观测 |
| truth / evaluation | 目标真值、施加时延、评价结果 | 与求解输入隔离 |

建议每次实验导出一个独立数据包，包含 manifest、原始事件、PCAP、时间映射、标定、配对观测、轨迹、结果与评价。不得只保存网页截图。

## 2.7 TA 状态恢复与距离模型

首轮按普通 LTE FDD、单载波、单定时提前组（TAG）、无辅助小区组（SCG）和零初始基准建模。令 $A_{\mathrm{RAR}}$ 为已确认采用的初始索引，$N_{\mathrm{TA}}$ 为以 $T_s$ 计数的网络命令状态，则

$$
T_s=\frac{1}{15000\times2048}\ \mathrm{s},\qquad
N_{\mathrm{TA},0}=16A_{\mathrm{RAR}}.
$$

对第 $k$ 条已判定有效且未重复计入的连接态命令，更新式为

$$
N_{\mathrm{TA},k}=N_{\mathrm{TA},k-1}+16(A_{\mathrm{CE},k}-31).
$$

在该协议配置下，RAR 的 TA 字段占 11 位，有效初始索引为 0 至 1282。后续 CE 的命令部分占 6 位，取值 0 至 63，其中 31 表示零调整。原始越界值须记录为异常，不能用截断后的数值掩盖解析错误。

复现这份软件 UE 时还要核对本机基准。[`prach_send`](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/srsRAN_4G-master/srsue/src/phy/phy.cc:397) 先设置基准，[`add_ta_cmd_rar`](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/srsRAN_4G-master/srsue/hdr/phy/ta_control.h:126) 将初始调整加到基准上，[后续更新函数](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/srsRAN_4G-master/lib/src/phy/common/phy_common.c:292) 将本机结果限制在 0 至 20512。应单独保存基准和是否触限。实体手机的内部状态需要另行验证。

在往返传播假设成立时，单程距离等效档宽为

$$
q=\frac{c\,16T_s}{2}\approx78.071\ \mathrm{m}.
$$

仅使用命令状态时，未标定的距离等效值为 $z^{\mathrm{cmd}}=cN_{\mathrm{TA}}T_s/2=qN_{\mathrm{TA}}/16$。例如 $N_{\mathrm{TA}}=320$ 对应 20 档，约 1,561.4 m。这个数还包含基准、设备与闭环控制的影响，不能直接解释为实际距离。

[ETSI TS 36.213 第 4.2.3 节](https://www.etsi.org/deliver/etsi_ts/136200_136299/136213/16.03.00_60/ts_136213v160300p.pdf) 规定，普通非 BL/CE 终端按子帧接收命令时，通常从接收子帧 $n$ 之后的 $n+6$ 子帧开始调整。启用短处理时间且满足指定控制信道条件时为 $n+5$。这里的 $n$ 是终端收到命令的子帧，不能从入队时刻或 ACK 回调时刻起算。软件 UE 的 [发送时间计算](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/srsRAN_4G-master/srsue/src/phy/phy_common.cc:635) 读取当时的 `ta.get_sec()`，实际生效时序仍需对照上行响应验证。

### 建议的状态恢复规则

1. 先按实验、会话、小区及 TAG 分组，按时间锚点还原事件顺序。另行管理时钟段和服务段，不以日志的写盘顺序累计。
2. 将 RAR 子项先记为候选基准。核实前导匹配、接入结果和定时器适用条件。按 [TS 36.321 第 5.2 节](https://www.etsi.org/deliver/etsi_ts/136300_136399/136321/11.00.00_60/ts_136321v110000p.pdf)，由 UE MAC 选择前导且对应定时器仍运行时，UE 会忽略该 RAR 中的 TA。碰撞、关联不明或无法判定应用条件的记录不得覆盖旧基准。
3. 按 `command_id` 去重，在预计生效时刻更新状态。尚未确认的命令单列为待定，不能在入队、封装或收到反馈时直接改写此前的上行观测。
4. 编码相同但属于不同 command_id 的命令，可能是两次有效调整，不能按数值去重。
5. 无初始基准、序列缺失、重接入、身份不确定或时钟跳变时，中断绝对状态的使用。
6. 命令累计状态与上行残余定时分别保存。将两者组合成更细的距离估计，需要先标定符号、基准和时延，不能直接相加后宣称提高了精度。
7. 长时间没有新命令不等于持续获得独立距离样本。记录最近有效上行测量和状态年龄。

用一组人工事件核对更新公式。初始索引 20 对应 320，CE 编码依次为 33、31、30，若均已生效，状态依次为 352、352、336。同一条 33 的重传不再加 32。此例用于测试解码与去重，其中 30 对应负一档，当前 eNB 的触发阈值通常不会单独产生这次调整。

## 2.8 标定、双端配对与定位接口

### 2.8.1 标定后的观测模型

先对每台 UE 的稳定区间确定观测时刻和距离映射。首版用命令等效距离减去独立标定得到的固定偏差，同时保留状态年龄与残余定时。若要加入 PHY 残余量，须在独立扫描上验证符号、增益、延迟和适用范围，再与仅用命令的结果对比。按论文第二章，单端模型为

$$
z_i=\|\mathbf p-\mathbf s_i\|-b_i+d_i+\epsilon_i+e_{q,i}.
$$

各项均以米为单位。$b_i$ 是链路已经扣除的公共补偿，$d_i$ 是标定后仍存在的设备或定时偏差，$\epsilon_i$ 表示其他误差，$e_{q,i}$ 单列量化误差。若标定模型已把量化和控制滞后合入经验残差，计算误差预算时不要重复计入。

规定所有差值均按目标端 T 减参考端 R 计算。两端对应同一卫星、同一有效时刻和可共享的补偿时，有

$$
\Delta z_i=z_{T,i}-z_{R,i}
=\|\mathbf p_T-\mathbf s_i\|-\|\mathbf p_R-\mathbf s_i\|
+\Delta d_i+\Delta\epsilon_i+\Delta e_{q,i}.
$$

两端异步时应分别计算 $\rho_T(t_T)$ 和 $\rho_R(t_R)$。即使两端使用同一个补偿函数，差分中仍会留下 $-[b(t_T)-b(t_R)]$。若该差已知，在观测差上加回，再使用各自时刻的几何。若只能给出上界，将其计入配对误差预算。无法约束时拒绝配对。允许每个时刻都有任意未知差分偏差，会使任意候选点都能解释观测。

### 2.8.2 建议的 Python 接口

下列函数为设计建议，名称可以在实现时调整，数据语义应保持稳定。

```python
def read_events(path, schema_version) -> Iterator[TaEvent]: ...
def resolve_sessions(events, role_bindings) -> SessionMap: ...
def reconstruct_ta(events, sessions, clock_mapping, protocol_profile) -> StateSeries: ...
def calibrate_states(states, ul_measurements, calibration_profile) -> ObservationSeries: ...
def pair_observations(target, reference, pairing_policy, compensation) -> PairedSeries: ...
def satellite_state(track_id, observation_time, frame, time_scale) -> SatelliteState: ...
def solve_position(pairs, reference_position, trajectory, surface, bias_model) -> SolutionSet: ...
def evaluate_solutions(solutions, withheld_truth, evaluation_policy) -> EvaluationReport: ...
```

先将 `read_events` 的迭代结果写入可重复读取的事件表，供会话识别和状态恢复共同使用。配对接口至少返回两端原始观测 ID、实际时刻、时间差、状态年龄、原始差值、补偿修正、误差模型、服务段和拒绝原因。已修正差值应有明确标记，避免求解器重复补偿。

第一版建议固定为普通 LTE FDD、静止目标、同一服务段、单载波、已知参考坐标和明确标定模型。多星、目标运动、多定时组与跨服务段偏差应作为后续扩展。

### 2.8.3 定位算法的复用与修改

| 现有实现 | 建议复用 | 必须调整 |
|---|---|---|
| [simulate.py:27](/Users/jiaqi/Documents/毕设/d2c_loc/code/simulate.py:27) | 几何函数、斜距和雅可比 | 将仿真参数从函数内部常量改为显式配置 |
| [simulate.py:55](/Users/jiaqi/Documents/毕设/d2c_loc/code/simulate.py:55) | 位置与常数/漂移偏差求解 | 去除未经证实的正确镜像侧限制，增加多初值与候选输出 |
| [sequential.py:9](/Users/jiaqi/Documents/毕设/d2c_loc/code/sequential.py:9) | 顺序服务段偏差建模 | 使用真实段标识和时间，不把不同段原始索引直接拼接 |
| [simulate_terrain_effect.py:48](/Users/jiaqi/Documents/毕设/d2c_loc/code/terrain_validation/simulate_terrain_effect.py:48) | WGS-84 地表、参考端单程光行时修正与双端区间检验 | 拆出纯函数，替换合成观测，明确轨迹和高程基准。固定高度对照组使用了目标真高，不能直接用于盲测 |

**先转换输入量。** `simulate.py` 的 `fit(z, s, t, start, ...)` 用候选点到卫星的斜距拟合 `z`。若把双端距离差直接传入，预测量和观测量会相差一整条参考斜距。令 $\Delta z_i^{\mathrm{corr}}$ 为已处理两端补偿差的观测，$\widehat{\Delta d}_{i,\mathrm{known}}$ 为尚未从观测中扣除、且已独立标定的差分偏差，则可构造

$$
y_i=\Delta z_i^{\mathrm{corr}}+\rho_R(t_{R,i})-\widehat{\Delta d}_{i,\mathrm{known}}.
$$

将 $y_i$ 与目标端时刻的卫星位置传给斜距模型。若已在单端标定中扣除该偏差，此处该项为零。未知常数或漂移留给偏差模型。也可直接改写残差为预测距离差减观测差，此时不再给输入加参考斜距。例如参考斜距为 400,000 m，修正后观测差为 120 m，剩余已知偏差为零，则斜距接口应收到 400,120 m，差分接口应收到 120 m。

**再核对坐标和多解。** `fit` 的初始水平坐标按米传入，返回的 `res.x[:2]` 以千米表示。还原横轨坐标时要乘 `branch` 的符号。现有函数使用球面沿轨、横轨坐标，不能直接输入经纬度或 WGS-84 局部东、北坐标。无可靠空间先验时检查两侧分支和多个初值，按位置聚类并保留残差接近的候选。联合估计偏差时检查消去偏差列后的水平雅可比是否有两个独立方向。局部满秩仍可能存在全局镜像。

**最后选择误差模型。** 第三章主仿真只量化目标相对理想参考的残余量，生成时加入的 20,000 m 常量在恢复时已经扣除。双端实测不要再套用这一常量。地形试验采用两端分别最近取整，在仅含量化误差时，单端误差界为 $q/2$，差分误差界为 $q$。实际 PRACH 检测、截断、连接态平均与阈值都会改变误差结构，应由独立标定确定区间及覆盖率。主仿真的正确分支误差和地形试验的可行域面积不能互换。

## 2.9 动态信道改造

### 2.9.1 现有延迟模块的能力

[`delay.c`](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/srsRAN_4G-master/lib/src/phy/channel/delay.c:26) 在 `period_s=0` 时使用 `maximum_us`，正周期时在上下限之间按正弦变化。[配置入口](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/srsRAN_4G-master/srsenb/src/main.cc:194) 为上下行分别设置总开关与延迟开关，默认关闭。以 UL 为例，`channel.ul.enable` 和 `channel.ul.delay.enable` 均需启用，且 [信道模块](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/srsRAN_4G-master/lib/src/phy/channel/channel.cc:167) 已设置有效采样率，延迟才会实际作用于波形。

每个处理块按 $n=\operatorname{round}(\tau_{\rm req} f_s)$ 选择整数采样点，名义实现时延为 $n/f_s$。当延迟变化时，环形缓冲区通过补零或丢弃样点改变长度，阶跃附近要检查瞬态。内置实现可做固定值和周期变化试验，任意阶跃序列和双端轨迹需要扩展接口或使用外部模拟器。

建议增加按统一实验时间查询的轨迹接口，下面给出返回字段。

```python
def channel_state(ue_role, sim_time):
    return {
        "dl_delay_s": ...,
        "ul_delay_s": ...,
        "dl_frequency_offset_hz": ...,
        "ul_frequency_offset_hz": ...,
        "compensation_profile_id": ...,
        "valid": ...
    }
```

每个处理块记录请求值、采样率、实际选用的样点数、块起始时间及错误标志。`delay_us` 是取整前的请求值，`delay_nsamples` 才是缓冲区使用的样点数。设备回读或独立测量另列一栏，只有软件记录时应将结果标为名义施加值，并说明未测得的链路误差。

### 2.9.2 两条 UE 链路必须可独立控制

基站内置的 [上行处理](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/srsRAN_4G-master/srsenb/src/phy/txrx.cc:190) 在各 UE 解调前运行，[下行处理](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/srsRAN_4G-master/srsenb/src/phy/phy_common.cc:155) 在整段波形提交射频前运行。信道模块按 RF 通道处理样点，同一通道中的 UE 共用这项延迟。增加天线通道数本身不能把参考 UE 和目标 UE 分离。

双端动态试验可按设备条件选择下列方案。

- 两个正常软件 UE 各用一条基带支路，上行分别处理后合路，下行先分路再分别处理。
- 两台实体 UE 分别通过独立射频支路或屏蔽耦合通道连接信道模拟器。
- 其他能够独立控制两端上下行传播效应、并记录施加真值的平台。

具体采用哪种方案由硬件能力决定，不能把第二种能力视为目前已经具备。

### 2.9.3 从地面链路到卫星模型的边界

先验证普通 LTE 能支持范围内的残余时延变化，再研究公共时延补偿和频偏。360 km 天顶路径的往返传播约 2.4 ms，而普通 LTE 初始 TA 范围对应约 0.668 ms。系统还受到 PRACH 接收窗口、HARQ 和接入时序等限制。

一种适合 E3 的简化方法是先在信道控制端扣除两端相同的距离项 $b(t)$，再加一个共同的固定余量 $L$。令 $j\in\{T,R\}$，在上下行互易、同一几何历元的近似下，两条支路分别请求

$$
\tau^{\rm DL}_j(t)=\tau^{\rm UL}_j(t)
=\frac{\rho_j(t)-b(t)+L}{c}.
$$

其中 $\rho_j,b,L$ 均以米计。可用公开的参考斜距作为 $b(t)$，则参考支路保留 $L/c$，目标支路保留 $(\rho_T-\rho_R+L)/c$。同一时刻作差后 $L$ 和 $b$ 同时消失。若求单端斜距，则在标定后的距离等效值上加回 $b(t)-L$。基带、线缆和耦合器已有延迟另行标定，避免重复施加。

正式运行前用允许的候选范围和整段轨迹检查两端请求值是否非负、是否落在设备及接入、跟踪窗口内，预留固定延迟和误差余量。超限时改选窗口或明确声明缩放模型，不要逐点裁剪后仍按原几何求解。例如第三章主仿真中用于保持索引非负的 20,000 m 若直接用作 $L$，仅这一项就会引入约 133.4 μs 的往返延迟，超过 3.5 节的默认 PRACH 偏移门限。应根据可测范围另选 $L$。上述简化模型只模拟补偿后的残余时延，未覆盖真实卫星上下行各自的传播历元和全部协议时序。

## 2.10 后端与前端接口改造

建议保留旧接口作历史统计，新建 /api/ta 前缀，避免把旧 summary 的字段含义直接改变。

| 建议接口 | 请求或参数 | 返回或动作 |
|---|---|---|
| POST /api/ta/runs | 实验配置标识、终端角色、标定与轨迹标识 | 创建 run_id，检查必需配置 |
| POST /api/ta/runs/{id}/start | 预定义运行配置 | 启动所需采集服务，报告实际进程和接入状态 |
| POST /api/ta/runs/{id}/stop | 实验标识 | 停止采集、刷盘、保存结束状态 |
| GET /api/ta/runs/{id}/status | 实验标识 | 设备连接、接入、时间同步、队列丢失、数据年龄等 |
| GET /api/ta/events | run、session、时间范围、游标 | 逐事件分页数据 |
| GET /api/ta/states | run、session、时间范围 | 累计命令状态、预计生效时间和质量标记 |
| GET /api/ta/pairs | run、服务段、时间范围、配对规则版本 | 双端时刻、修正前后差值、质量及拒绝原因 |
| POST /api/ta/replay | 已归档实验包、回放速度 | 新建回放任务，保留原始时间并引用原 run_id |
| POST /api/ta/solutions | 观测范围、算法和误差模型配置 | 创建定位计算任务 |
| GET /api/ta/solutions/{id} | 任务标识 | 状态、候选区域、残差、诊断 |
| GET /api/ta/runs/{id}/export | 实验标识 | 完整数据包与清单 |

启动参数应引用已经保存的实验配置。eNB、EPC 与采集服务应有清楚的进程职责，不能仅把旧 exec_file 改成 srsenb 后继续使用 ue.conf。

前端可按实验流程组织四个视图。

1. 实验状态：基站、终端、时钟、数据记录器和当前实验配置。
2. TA 观测：原始 RAR/CE、累计状态、上行残余定时、失效区间。
3. 双端配对：两端时间、状态年龄、差分曲线、拒绝配对原因。
4. 定位结果：轨迹几何、候选区域、残差和独立评价结果。

前端查询频率只影响显示刷新，不能改变科研数据采样频率。显示端可降采样，原始事件不能随之丢弃。

## 2.11 数据与真值的分离

### 图 6：建议的实验数据流与评价边界

```mermaid
flowchart TB
    CONFIG["实验配置与统一时间"]
    CHANNEL["信道控制 / 实际设备"]
    RAW["原始协议与定时事件"]
    STATE["状态恢复与标定"]
    PAIR["双端配对"]
    SOLVER["定位求解器"]
    OUTPUT["候选位置、区域、残差"]
    TRUTH["独立真值文件<br/>目标坐标、施加时延"]
    EVAL["评价程序"]
    GEO["允许使用的输入<br/>参考坐标、轨迹、公开先验"]

    CONFIG --> CHANNEL --> RAW --> STATE --> PAIR --> SOLVER --> OUTPUT --> EVAL
    CONFIG --> TRUTH
    CHANNEL -->|"记录实际施加情况"| TRUTH
    TRUTH --> EVAL
    GEO --> SOLVER
```

真实目标位置仅供信道生成与评价使用。传给求解器的文件只包含观测、时间映射、参考坐标、轨迹、允许使用的先验和补偿信息。目标支路的施加时延可直接泄露几何差，因此与目标坐标一同隔离。标定与评价按完整运行或独立扫描划分，避免把同一段相邻样本拆到两组。

## 2.12 建议实施顺序

| 批次 | 改造内容 | 完成标志 |
|---|---|---|
| A | 核实软件副本、编译产物和 eNB/EPC 配置，同时用人工事件固定 E0 输入与预期结果 | 可重复完成地面接入，离线样例有独立期望值 |
| B | 加入接收锚点、PRACH、RAR、UL_TIMING、TA_WINDOW、CE 和会话事件 | 可导出带来源标识的原始文件，保留拒绝和未关联记录 |
| C | 补齐 TB、发送尝试和反馈关联，验证离线恢复后执行 E1 | 通过 E0 状态用例，单端实测可追溯，缺口会被标记 |
| D | 完成已知延迟标定、两端配对与差分 | 观测量含义和误差预算明确 |
| E | 从现有仿真中抽出定位接口，建立统一回放链 | 相同实验包可重复得到相同结果 |
| F | 独立双支路动态信道及轨迹驱动 | 实际协议观测随已知几何变化 |
| G | 接入看板、完善论文实验材料 | 有数据、图表、失败案例和复现实验说明 |

批次按开发依赖排列，E0 至 E3 按验证对象分级。E0 的计数与状态用例可在接设备前完成，配对和定位用例在 D、E 批次补验。E1 可先用命令日志、抓包和已知会话核对单端基线，静态段没有 CE 时将动态响应验证留到 E2-A。

<a id="part3"></a>

# 第三部分：实测设备、方法与验收

## 3.1 实验分级及各级能够证明什么

实测应逐级推进，上一层通过后再增加新的误差来源。各级实验的结论范围不同。

| 级别 | 实验内容 | 能够证明 | 不能据此证明 |
|---|---|---|---|
| E0 | 无射频日志与事件回放 | 旧日志可验证前缀计数，带期望值的结构化用例可验证相应状态与求解逻辑 | SDR 可用、真实 TA 获取成功 |
| E1 | 地面单终端接入与静态记录 | 该终端初始 TA、会话和有效上行测量可追溯 | 未触发过的 CE 链路已实测、单基站可作二维定位 |
| E2 | 已知延迟标定与双端配对 | 给定配置下的初始映射、连接态响应、双端差分误差 | 已适配真实卫星时序 |
| E3 | 双链路轨迹驱动的协议实验 | 在声明的补偿、轨迹及信道条件下，实际协议观测可用于定位 | 真实卫星实测或任意网络终端定位 |
| E4 | 条件具备后的扩展试验 | 真实设备、更复杂误差或真实卫星条件的适用性 | 不应在尚未完成时提前写成论文成果 |

本项目应首先保证 E1、E2 的证据完整，并以 E3 作为连接论文模型与协议实测的目标。是否能开展 E3，取决于独立双链路时延控制能力。

## 3.2 设备与软件清单

下表按实验阶段列出功能需求。第三份副本中的 X300 参数属于原 UE 部署，基站使用的国产 SDR 型号及驱动兼容性仍待现场核实。

| 项目 | 建议数量 | 设备上运行什么或承担什么功能 | 必要程度 |
|---|---:|---|---|
| Linux 实验主机 | 1 台起 | srsEPC、srsENB、事件记录器、原始数据存储 | E1 起必需 |
| 适配的 SDR | 1 套基站收发能力起 | LTE 射频收发、稳定采样、时间戳 | E1 起必需，是否多通道按双工与平台配置确定 |
| 实验 UE | E1 为 1 台，双端为 2 台 | 正常 LTE 接入，维持可控制的上行业务 | 必需 |
| 测试用户配置与 SIM | 每台 UE 分配独立测试用户 | 真实手机使用匹配的测试 SIM，软件 UE 可使用对应的软件 USIM | 两种方式均需与核心网测试用户一致 |
| 分析电脑 | 现有 Mac 可承担 | 事件解析、定位、评价、报告和浏览器 | 可与实验主机分离 |
| 屏蔽箱或受控射频连接 | 按终端支路配置 | 构成稳定、可重复的授权实验链路 | 射频实验必需的环境条件 |
| 衰减器、合分路器、耦合器、负载和连接线 | 按链路预算配置 | 控制功率，形成可重复链路 | 按射频方案确定 |
| 可控延迟或信道实现 | E2-A 需 1 路，E2-B 完整对照和 E3 需 2 条独立支路 | 施加可核实的上下行时延，动态试验再加入频偏 | 仅静态双端记录可不配独立延迟控制 |
| 时间参考与同步能力 | 依平台配置 | 共享时钟或建立可靠的 RF 时间到实验时间映射 | 精确动态实验所需 |
| 位置/轨迹真值来源 | 1 套 | 实际参考坐标、目标评价真值或明确标记的虚拟轨迹 | 定位评价所需 |
| 备用记录工具 | 软件即可 | MAC PCAP、日志、设备状态监测 | 建议保留 |

普通手机通常没有可直接使用的射频测试连接口。使用真实手机时，屏蔽箱和射频耦合路径需要与手机接口条件匹配，不能把“线缆直连 UE”当成所有手机都适用的方法。

同一 eNB 接收的两端观测可以先共享基站时间轴，不要求每台普通手机都具有 GNSS 授时接口。但 eNB 时间与轨迹/信道控制时间之间仍需可验证的对应关系。

## 3.3 E0：无射频回放与数据链验证

### 图 7：E0 的设备、软件与产物

```mermaid
flowchart TB
    OLD["随附 test.log"] --> COUNT["原有 Counters"]
    COUNT --> SUMMARY["前缀计数快照"]
    SYN["人工事件与独立预期值"] --> REPLAY["新增结构化回放器"]
    subgraph HOST["Mac 或 Linux 分析主机"]
        REPLAY --> STATE["会话与 TA 状态恢复"]
        STATE --> PAIR["标定及双端配对"]
        PAIR --> SOLVE["定位求解"]
        SOLVE --> CHECK["与独立预期结果比较"]
    end
    SIM["仿真输出的距离差与轨迹"] -->|"仅检查求解接口"| SOLVE
    CHECK --> OUT["状态表、配对表、异常和误差报告"]
    SUMMARY --> UI["看板或离线统计表"]
    OUT --> UI
```

### 操作方法

1. 从空计数器开始，单独解析随附文本。复核时只加载第一份后端的 `LRUCache`、`Counters` 和 `TestReplayer`，调用 `start_once` 读取 [test.log](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/242-srs/data/test.log)，没有启动无线进程或写入原数据库。
2. 对照下表核实原始文本和统计快照的差别。后续第 3 至 5 步用于验证待开发的 TA 功能。
3. 另行构造结构化事件及独立期望值。按原顺序导入，再以不同速度回放，逐项比较会话、状态、拒绝原因与配对结果。
4. 从仿真程序导出逐时刻轨迹与观测，按 2.8.3 节的接口核对位置解。试验汇总表中只有误差或估计坐标时，需重新导出逐时刻输入。
5. 注入缺口、重复、乱序和错误时间，检查异常能否被识别。

| 随附样例的离线复核项 | 本次结果 |
|---|---|
| 文件与读取行数 | `242-srs/data/test.log`，3,987 行 |
| 消息前缀计数 | `msg3_total=276`，`msg3_failed=1`，`msg5_total=1`，`msg5_success=0` |
| `cur_time:` 行数与 `time_range` | 276 行，快照为 `[1, 256]`。两者不能互相换算 |
| 以 `TA=` 开头的行 | 21 行。`snapshot()` 没有 TA 字段，无法由快照恢复这 21 行的记录 |

上述结果只验证了原计数器对这份文件的解析。下列结构化用例尚待实施。

### 建议验证用例

| 输入情况 | 期望结果 |
|---|---|
| RAR=20，CE 依次为 33、31、30，均有可信应用证据 | 在相应生效时刻，累计值依次为 320、352、352、336，单位为 $T_s$ |
| 只有入队或封装事件，或下行反馈缺失 | 将相关命令标为待定，不能提前把增量写进可用于定位的状态 |
| 首传反馈缺失，重传确认成功 | 只累计一次，将首次生效时刻不确定的区间标记出来 |
| 同一 RAR 含多个子项或重接入出现同一前导 | 分开关联各子项，角色未核实前不更新已有状态 |
| 重放同一 event_id 或同一 command_id 的重传 | 不重复累计 |
| 两条不同 command_id 的 CE 均为 33 | 分别累计，不按数值误去重 |
| 缺少初始 RAR | 不生成绝对 TA 距离 |
| event seq 缺失 | 显示缺口并使相关状态失效或带明确不确定性 |
| 同一 RNTI 在新会话复用 | 不承接旧会话状态 |
| 帧号回绕但时钟连续 | 扩展 TTI 连续 |
| 设备重启造成时间重置 | 新建时钟段，不跨段匹配轨迹 |
| 回放速度改变 | 原始观测时间与定位结果不变 |
| 同一时刻两端共享补偿，参考斜距 400,000 m，距离差 120 m | 差分残差模型与转换后的斜距模型在同一候选处残差一致 |
| 异步观测中公共补偿变化已知或无法约束 | 已知时按目标减参考的方向加回补偿差，未知且无界时拒绝 |
| 仅向求解器提供允许的输入，另存两份不同评价真值 | 两次候选和残差一致，只有评价结果随真值改变 |

E0 的正式产物是数据契约、人工可核对用例、解析和状态恢复结果。旧日志缺少物理时间及实验真值，不能靠后期补造时间将其变成卫星定位实测数据。

## 3.4 E1：地面单终端接入与 TA 采集

### 图 8：E1/E2 地面平台的设备部署

```mermaid
flowchart TB
    subgraph LINUX["Linux 实验主机"]
        EPC["srsEPC<br/>测试用户与承载"]
        ENB["srsENB<br/>LTE 基站"]
        REC["新增 TA recorder<br/>原始事件与时间映射"]
        FILE["事件文件、PCAP、运行日志"]
        EPC <--> ENB
        ENB --> REC --> FILE
        ENB -->|"独立 MAC PCAP"| FILE
    end
    SDR["基站 SDR<br/>适配驱动、采样与 RF 时间"]
    RF["屏蔽或受控射频网络<br/>衰减、耦合、合分路"]
    CH1["支路 1<br/>E1 旁路，E2-A 可控延迟"]
    CH2["支路 2<br/>E2-B 独立可控延迟"]
    UE1["UE 1：单端标定或参考端"]
    UE2["UE 2：E2-B 目标端"]
    CTRL["延迟控制与施加值记录<br/>E2 使用"]
    CLOCK["时间参考或经过验证的时间映射"]
    MAC["分析 Mac<br/>导入、状态恢复、配对、画图"]
    OUT["产物<br/>TA 时序、残余定时、有效性统计"]

    ENB <--> SDR
    SDR <--> RF
    RF <--> CH1 <--> UE1
    RF <--> CH2 <--> UE2
    CTRL -.-> CH1
    CTRL -.-> CH2
    CTRL -->|"档位与时间"| MAC
    CLOCK -.-> CTRL
    CLOCK -.-> SDR
    CLOCK -.-> LINUX
    FILE -->|"文件传输或受控数据接口"| MAC --> OUT
```

### 实验准备

图 8 中，E1 只需支路 1 和一台终端。E2-A 可使用基站内置单通道延迟，或在支路 1 上接外部延迟设备。E2-B 的独立变化试验才需要两条隔离支路。图中的延迟控制表示功能位置，不要求 E1 另购信道模拟器。

- 记录实际 SDR 型号、驱动及固件、频段、双工方式、带宽、采样率、增益、时钟源和射频连接。
- 预先核对 eNB、EPC 和测试 SIM 的配置。待记录器就绪后再允许终端接入，以免漏掉初始 RAR。
- 使用匹配的 eNB 配置，不能沿用 UE 配置文件。
- 记录源码版本和二进制哈希。重新构建后确认运行的是该产物。
- 启用适当日志与 MAC PCAP。PCAP 是协议辅助证据，其记录时间和发送侧标记不等于接收端已经成功解码。
- 建立终端角色与当前接入会话的映射，不能仅按两个 RNTI 数值大小判断参考与目标。

### 操作步骤

1. 启动核心网及带记录器的基站，确认接收锚点有效、队列可写、抓包已开启。
2. 只接入一台 UE。关联 PRACH、RAR 子项、Msg3、竞争解决与会话，核对核心网接入记录并验证测试数据承载。
3. 保持可重复的上行业务，记录业务模式和吞吐量，分别统计实际出现的 PUSCH 与 PUCCH 测量。持续上行业务可能主要产生 PUSCH，不能要求每个子帧同时出现两类测量。
4. 保持链路不变，连续记录静态状态。
5. 主动结束该终端连接并重新接入，验证新会话边界。
6. 停止实验，刷盘并保存配置、事件文件和完整性报告。

可采用“静态记录 60–120 s、重复接入约 20 次”作为初始采集规模，之后依据失败率和稳定性调整。这是建议的试验安排，不是已经完成的测量。

### 需要得到的数据

| 数据 | 用途 |
|---|---|
| PRACH 原始到达偏移与检测质量 | 检查初始测量来源 |
| RAR TA、前导、临时 RNTI、接收窗口及计划发送时刻 | 对照 RAR 子项和后续接入结果，区分检测、调度与接收 |
| 会话建立与 RNTI 变更 | 防止跨接入串接 |
| 连接态 UL_TIMING、质量、测量间隔 | 观察闭环残余和数据可用性 |
| CE 编码、命令事务、TB 和 HARQ 反馈 | 验证命令链 |
| 时间锚点、序列缺口、驱动提交结果与设备错误 | 判定记录是否完整 |

### 验收条件

每个使用的数据段都能够说明对应的终端、会话、物理时段和 TA 类型。记录完整的区间内，原始事件可以重建相同的命令状态。重接入或时钟异常应有明确标记。

若有新的有效上行测量、残余定时稳定且未达到控制阈值，静态段没有新 CE 仍可通过 E1 的采集验收。此时将 CE 传输和生效验证记为“未触发”，在 E2-A 通过受控阶跃补验。完全没有有效上行测量时，应先检查业务、测量开关、质量判据和记录链。

## 3.5 E2-A：已知延迟与 TA 关系标定

分别测量初始 TA 的档位映射、连接态的控制响应和设备固定偏差。初始映射需要重复随机接入，连接态响应需要维持同一次连接。两组数据分开统计。

### 延迟变化的物理解释

普通 LTE 的下行定时作为终端上行发送的基准。在补偿固定、定时跟踪稳定时，理想调整时间的变化近似为

$$
\Delta T_{\mathrm{TA}}\approx
\Delta\tau_{\mathrm{DL}}+\Delta\tau_{\mathrm{UL}}.
$$

若上下行各增加 $\delta\tau$，理想往返变化为 $2\delta\tau$。若只增加一个方向，则为 $\delta\tau$。统一把施加的往返变化换算为单程距离等效变化 $c(\Delta\tau_{\rm DL}+\Delta\tau_{\rm UL})/2$，并注明两个方向各自的数值。

上下行各增加约 0.2604 μs 或仅一个方向增加约 0.5208 μs，理想往返变化都约为一个 TA 档位。该数值用于设计输入。实际初始检测可能跳档，连接态也可能因触发阈值而没有新 CE。

### 操作方法

1. 固定终端、连接、功率和业务配置。先测量旁路或最小延迟基线，保存设备固有延迟、采样率和读回方式。若没有绝对延迟参考，只报告相对变化与合并偏差。
2. **初始 TA 扫描** 在每个档位先设置并稳定延迟，再让 UE 重新随机接入多次。按尝试编号记录检测结果、拒绝原因、RAR 索引和接入结果。扫描顺序可正反各一次。
3. **连接态扫描** 在基准档完成接入并保持同一会话，逐级增加再减小延迟。分别记录施加时刻、有效上行测量、控制器窗口、CE 事务和残余定时。若意外重接入，结束当前段并另建记录。
4. **阶跃响应** 在已验证的跟踪范围内，分别施加低于触发阈值和足以触发调整的阶跃。预先规定稳定带与持续时间，分别统计首次入队、计划发送和首次持续进入稳定带的时间。未触发或未稳定单列。
5. 重复完整扫描，按运行批次划分标定和验证数据。用标定批次估计偏差与误差范围，用验证批次报告分位数及有效率。
6. 若只能在启动时设置固定延迟，每档重启后可以验证初始 TA。要测同一连接内的阶跃响应，须使用可在运行中变更的延迟支路，或先完成 2.9 节的动态改造。

先在小范围内覆盖若干 TA 档位，设备精度允许时再缩小步长。连接态扫描可先试用每档 2–5 s，再依据稳定时间调整。初始扫描按每档完整接入尝试次数安排，不能套用连接态的停留时间。

[`expert.max_prach_offset_us`](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/srsRAN_4G-master/srsenb/src/main.cc:259) 的命令行默认值为 30 μs，实际值由 [PHY 初始化](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/srsRAN_4G-master/srsenb/src/phy/phy.cc:199) 传给检测器。在 1.5.1 节的长前导时域分支下，若只考虑这个默认门限，允许的最大峰位置索引为 31，偏移约 29.56 μs，对应初始 TA 索引 56。该计算仅说明这一级筛选的上界，实际接入还受前导窗口与其他时序约束。若要统计未检出次数，需要 UE 侧的前导发送记录或其他独立的尝试计数，仅靠基站检测日志无法区分漏检和未发送。门限针对接收偏移总量，不能把它当作每个方向可额外添加的延迟或连接态跟踪上限。

### 应生成的图与指标

- 单独绘制实际施加时延、PRACH 偏移和 RAR 索引的关系，标出跳档、未检出、超门限和接入失败的尝试。
- 施加时延、累计命令状态和 UL 残余定时的叠加时序。
- 延迟阶跃到命令排队、发送、稳定上行响应之间的延迟分布。
- 正向与反向扫描曲线。
- 标定后误差分布、分位数、有效样本率和失败段。

单纯增加普通同轴线长度往往难以方便地跨越足够多的 TA 档位，而且线缆传播速度不等于真空光速。室内移动几米到几十米也可能看不到稳定档位变化。因此优先使用可记录实际施加值的延迟控制，而不是仅凭手机位置变化判断系统是否正确。

## 3.6 E2-B：双端配对与公共项抵消

### 操作方法

1. 两台 UE 同时接入同一受控小区，固定参考/目标角色。
2. 先保持两条支路稳定，记录两端差分基线及其波动。若支路本身的时延差未知，基线只代表设备与支路的合并偏差。
3. 对两条支路施加同一公共时延变化。分别报告单端变化量、稳态差分变化和过渡峰值。两端控制器可能在不同子帧触发，瞬时差分不要求恒为零。
4. 只改变目标支路，参考支路保持不变。设两支路往返施加变化分别为 $\Delta\tau_T$ 和 $\Delta\tau_R$，期望差分变化为 $c(\Delta\tau_T-\Delta\tau_R)/2$。与基线比较时保留目标减参考的符号。
5. 保持两台 UE 的角色不变，互换物理支路并重新接入。在固定偏差可加且稳定的前提下，扣除已知几何差后，交换前后差值分别为 $D_1=d_{\rm UE}+d_{\rm path}$、$D_2=d_{\rm UE}-d_{\rm path}$。两者半和估计设备差，半差估计支路差。重复互换不稳定时只报告合并误差。
6. 引入受控的配对时间偏差、丢失事件和重接入，验证拒绝或降级机制。

若缺少可独立控制的支路，仍可做静态双终端记录，但不能把它当作完成了全部公共补偿抵消验证。

### 配对规则

- 先按实验编号、角色、会话有效区间、轨迹标识、服务段及补偿配置筛选。两端会话 ID 各自独立，共享的是有效时间轴。
- 第一版以目标端有效上行测量为锚，匹配同一时间段内最近且未使用的参考测量。提前规定最大时间差、最大状态年龄、同距时的选择顺序，保存未匹配记录与原因。
- 分别记录距离上次有效测量、最近一次已确认命令生效和控制窗口中心的时间。没有新 CE 时可保留状态，网页重复读取不增加独立样本数。
- 有命令生效时刻不明、时钟异常、跨重接入、未恢复缺口或超出误差预算的记录不参与求解。

若将参考端观测近似移到目标端时刻，设被移动的参考端有效距离量变化率上界为 $v_R>0$，分给这项近似的距离预算为 $\varepsilon_t$，则要求 $|t_T-t_R|\leq\varepsilon_t/v_R$。这里需包含参考端未校正的补偿变化，不能用可能接近零的同步差分变化率替代。若按 2.8.1 节分别计算两端几何并修正补偿差，则只对剩余时钟误差、控制滞后和模型误差计入预算。

### 应得到的结果

| 输出 | 检查问题 |
|---|---|
| 两端 TA 与残余定时曲线 | 是否同处有效工作状态 |
| 差分观测与施加距离差曲线 | 是否保留目标支路相对变化 |
| 公共变化前后的残差 | 公共项是否确实可抵消 |
| 配对时间差与观测年龄分布 | 异步误差是否受控 |
| 支路/终端互换结果 | 偏差来自设备还是传播支路 |
| 缺口与重接入记录 | 是否会生成错误的跨段差分 |

## 3.7 E3：轨迹驱动的双链路动态定位

### 图 9：双链路动态实验所需的设备与程序

```mermaid
flowchart TB
    TRAJ["轨迹生成与信道控制主机<br/>统一仿真时间、已知几何、补偿配置"]
    CLOCK["共享时间参考或经过校验的时间映射"]
    subgraph BS["Linux 基站主机"]
        EPC["srsEPC"]
        ENB["srsENB + TA 记录器"]
        STORE["原始事件与 PCAP"]
        EPC <--> ENB
        ENB --> STORE
    end
    SDR["基站 SDR"]
    SPLIT["匹配的双向合分路 / 耦合网络"]
    CHR["参考端独立支路<br/>DL / UL 时延与频偏"]
    CHT["目标端独立支路<br/>DL / UL 时延与频偏"]
    REF["参考 UE<br/>正常 LTE 协议"]
    TARGET["目标 UE<br/>正常 LTE 协议"]
    APPLY["实际施加值与真值记录"]
    ANALYSIS["分析主机<br/>状态恢复、差分、定位"]
    EVAL["独立评价<br/>真值覆盖、误差、失败率"]

    ENB <--> SDR
    SDR <--> SPLIT
    SPLIT <--> CHR
    SPLIT <--> CHT
    CHR <--> REF
    CHT <--> TARGET
    TRAJ -->|"参考支路控制"| CHR
    TRAJ -->|"目标支路控制"| CHT
    CHR --> APPLY
    CHT --> APPLY
    CLOCK -.-> SDR
    CLOCK -.-> TRAJ
    TRAJ -->|"仅轨迹、参考位置和公开补偿"| ANALYSIS
    TRAJ -->|"虚拟目标真值"| EVAL
    STORE --> ANALYSIS --> EVAL
    APPLY --> EVAL
```

图 9 展示各设备的功能关系。实体手机需要相互隔离的耦合通道，软件 UE 可用独立基带支路实现相同功能。实际射频端口、双工器、采样时钟和合路方案应按设备确定。

### 动态实验应分成两步

**第一步：协议与残余时延闭环。**

在正常 LTE 可承受范围内施加缓慢变化的双端残余时延，验证接入、TA 跟踪、数据完整性和双端差分。先固定频偏，再逐渐增加频偏，避免同时改变多个因素而无法定位失败原因。

**第二步：与论文几何模型一致的定位闭环。**

采用明确轨迹、参考位置和目标位置生成双链路效应，按 2.9.3 节核算全时段的时延范围，先在离线数据上验证补偿与反算互相一致。随后运行 LTE 协议并采集 TA。求解器读取观测、参考位置、轨迹和允许使用的补偿信息，评价器另行读取目标真值与实际施加记录。

如果平台只支持缩放后的延迟或低速变化，应把结果称为相应条件下的受控验证，并说明尺度变化。不能用缩放后的协议结果直接替代真实卫星条件。

### 操作步骤

1. 选择固定目标、已知参考位置和明确的轨迹时段，记录坐标系与时标。
2. 检查轨迹覆盖时间、插值范围、光行时处理和服务段定义。
3. 计算两端上下行传播效应，选择平台可支持且物理含义明确的补偿方式。
4. 在独立支路中施加效应并记录实际值，同步采集协议事件。
5. 标记接入未完成、失步、时间映射失效和状态不连续的时段。原始记录全部保留，排除的比例与原因另行统计。
6. 进行状态恢复、标定和双端配对。用相同轨迹分别运行理想参考仿真、双端独立量化仿真和真实协议观测三组对照，统一比较窗口与坐标系。若观测时刻不同，分别报告实际有效时刻。
7. 检查消去偏差参数后的几何秩，执行多候选定位，输出所有不能排除的候选区域。只有预先确定且不依赖真值的选解规则才能给出单点结果。
8. 使用独立真值评价，并检查对初值、偏差模型和观测窗口的敏感性。
9. 保留失败、无解、多解和边界解，不能只保留成功样本。

### 必须明确“定位的是什么”

在轨迹驱动的实验室信道中，目标几何位置由信道配置定义。此时求解得到的是该受控信道对应的虚拟目标坐标，手机本体可能一直放在实验台上。

这可以验证“真实 LTE 协议观测能否支持所声明模型下的定位”，但不能写成已经在真实空间定位了实验台上的手机，也不能写成真实卫星 TA 实测。若要定位真实地面手机的二维坐标，需要多个独立几何约束，例如多个已知锚点或已知移动锚点，并另行处理偏差与可辨识性。

## 3.8 实验矩阵与指标

下表是建议的首轮矩阵，具体档位和次数应在完成设备能力核查与预实验后固定。它不是已有测量结果。

| 试验 | 固定项 | 改变量 | 主要评价指标 |
|---|---|---|---|
| 接入重复性 | 射频连接、带宽、功率 | 重接入次数 | 初始 TA 分布、关联成功率、记录完整率 |
| 静态稳定性 | 距离/延迟、业务 | 观测时间 | 残余定时分布、状态漂移、有效测量率 |
| 延迟扫描 | 功率、业务、补偿 | 已知延迟 | 档位映射、偏差、非线性与迟滞 |
| 延迟阶跃 | 初始状态 | 阶跃幅度、方向 | 命令与上行响应时延、过渡误差 |
| 公共变化 | 两端几何差 | 相同公共时延 | 差分残差、公共项抵消效果 |
| 单支路变化 | 参考支路 | 目标支路时延 | 距离差恢复误差 |
| 异常鲁棒性 | 基准数据 | 丢失、重传、重接入、时钟重置 | 错误状态检出率、错误累计次数 |
| 动态几何 | 模型与平台配置 | 轨迹方向、观测窗口 | 候选面积、多解率、位置误差 |
| 偏差敏感性 | 几何与数据 | 常数、漂移、未建模偏差 | 偏差估计、条件数、失败率 |
| 量化/控制器比较 | 同一输入几何 | 理想量化模型与实测控制响应 | 模型失配、真实候选覆盖 |
| 高程扩展 | 已验证基础模型 | 高程或 DEM 误差 | 可行域变化与真值覆盖 |

### 指标定义与报告要求

- **记录完整性**按来源统计分配序号总数、成功写入的唯一事件数和队列丢失数。有完整收尾计数时才能计算写入率。该分母只覆盖已尝试记录的事件。
- **TA 一致性**按逻辑命令统计已封装、已确认、反馈不明和重复累计数。将预计生效前后的有效上行残余定时与调整方向对照。
- **配对质量**以预定窗口内进入配对流程的目标端锚点数为分母，以通过全部规则的配对数为分子。另报有测量的时间覆盖率、时间差、状态年龄和拒绝原因。
- **标定误差**在留出的扫描中计算观测变化减已知施加变化，报告偏置、标准差及绝对误差分位数。初始和连接态分开统计。
- **定位误差**仅对有独立真值且按预定规则给出单点结果的运行，计算水平误差 P50、P95 和 RMSE，同时报告该类运行数占全部评价运行的比例。不得事后选取离真值最近的候选作为算法输出。
- **候选区域**报告面积、网格间距、连通分量、是否触边及真值覆盖率。覆盖率以有独立真值的预定评价运行为分母，空集和未输出按未覆盖计。直接在真值坐标检验约束，另列最近网格点的结果。
- **失败与多解**保留无有效观测、无解、未收敛、几何退化和多解等分类。多解但包含真值时，可计入区域覆盖，不能自动记为唯一定位成功。
- **可辨识性**在相同单位和列尺度下报告偏差消除后的雅可比秩、奇异值或条件数，并检查不同初值是否得到分离候选。

重复读取同一 TA 状态不会增加独立试验次数。不同实验、轨迹和时段的样本数量应分开报告。置信区间可按独立实验段进行重采样，避免忽略时间相关性。

## 3.9 一次完整实验的运行顺序

### 图 10：从设备准备到论文结果的实验链路

```mermaid
flowchart TB
    A["填写实验清单<br/>设备、配置、版本、角色、真值来源"]
    B["验证设备与时间<br/>驱动、采样、时钟、链路"]
    C["启动 EPC、eNB、记录器"]
    D["终端接入并确认会话关联"]
    E["采集静态基线"]
    F["执行预定延迟 / 动态输入<br/>同步保存实际施加记录"]
    G["停止并归档原始数据"]
    H{"数据完整性与时间检查"}
    I["状态恢复、单端标定或双端配对"]
    J["多候选求解与独立评价"]
    K["归档本级结果、失败案例与复现说明"]
    L["保留失败记录，查明缺口原因"]
    M{"本次达到哪一级验证条件"}

    A --> B --> C --> D --> E
    E -->|"E1 静态记录"| G
    E -->|"E2 或 E3"| F --> G
    G --> H
    H -->|"有效段可用"| I --> M
    M -->|"E1 或 E2"| K
    M -->|"E3 且有足够几何信息"| J --> K
    M -->|"观测不足或几何退化"| K
    H -->|"无有效段"| L
    L -->|"新建实验编号"| A
```

图 10 适用于 E1 至 E3。E0 直接按图 7 运行。先启动核心网，再启动带记录器的基站，确认记录器已经就绪后才允许终端接入。结束时先停止实验业务与动态输入，记录末尾状态，再关闭无线进程并刷盘。失败重试新建 `run_id`，不覆盖首次运行。

## 3.10 每次实验应归档什么

建议实验数据保存根目录为 /Users/jiaqi/Documents/毕设/ta_experiments，每次运行采用独立子目录。此目录结构为建议，尚未由本报告创建。

| 文件或内容 | 必须回答的问题 |
|---|---|
| manifest.json | 何时、何人操作、实验目标、设备和软件版本是什么 |
| radio_config、core_config、control_config | 无线、用户、业务与信道参数是什么，鉴权秘密单独受控保存 |
| ta_events.jsonl | 实际记录了哪些测量和协议事件 |
| mac.pcap、运行日志 | 能否交叉核对协议和设备状态 |
| clock_mapping.json | 时间怎样映射、误差和有效区间是什么 |
| calibration.json | 标定版本、拟合与留出批次、适用设备、有效范围和误差模型是什么 |
| ue_sessions.csv、ta_states.csv | 每段如何绑定角色，哪些命令已经确认、哪些存在缺口 |
| calibrated_observations.csv、paired_observations.csv | 从哪些单端状态得到哪些配对差值，何时、为何拒绝使用 |
| trajectory 与坐标元数据 | 轨迹来源、覆盖区间、坐标系和时标是什么 |
| applied_channel.csv | 各方向的请求值、样点数、读回或独立测量值及其时间和不确定度是什么 |
| truth.json | 评价真值是什么，哪些是实际坐标、哪些是虚拟坐标 |
| solutions.json、evaluation.json | 求解条件、候选、残差、误差和失败情况是什么 |
| figures | 用于报告和论文的正式图表 |
| checksums.json | 文件完整性和版本是否可核对 |

各级只归档实际产生的文件，未开展或不适用的项目在清单中注明。E1 提供设备图、软件接口图和有效 TA 时序，E2 增加标定与差分曲线，E3 再提供动态候选区域图和带样本量、失败率的评价表。原始数据与派生结果一并保存。

## 3.11 首轮可交付成果与后续边界

第一轮先完成 E0 的计数与状态验证以及 E1，再开始 E2-A。建议保留下列五项成果。

1. 一套可重复启动、停止的 eNB/EPC/记录器配置。
2. 一份单终端完整接入和连接态 TA 原始事件文件。
3. 一张 RAR、累计命令状态和上行残余定时的对齐曲线。实际出现 CE 时再逐条标记，未触发时明确注明。
4. 一组已知延迟扫描或阶跃数据，说明字段单位、符号、固定偏差和控制响应。
5. 一份记录完整性与会话边界检查结果。

第二轮完成 E2-A、E2-B 及定位接口的 E0 回放验证。第三轮在独立双支路动态能力就绪后开展 E3。若动态平台暂不具备，应分别报告地面协议实测和卫星几何仿真能够支持的结论。

<a id="appendix"></a>

# 附录：源码与论文依据、实施清单

## A. 关键依据索引

| 编号 | 来源 | 支持的主要结论 |
|---|---|---|
| A01 | [工程操作手册](/Users/jiaqi/Documents/毕设/lxk_code/Defence_System_Manual.md:1) | 原部署角色、设备配置线索与成功边界 |
| A02 | [后端 main.py](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/242-srs/backend/main.py:138) | 计数器、运行器、回放、统计库与 HTTP API |
| A03 | [前端 SrsStatsDashboard.tsx](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/242-srs/dashboard/src/SrsStatsDashboard.tsx:213) | 前端轮询、控制与显示时间 |
| A04 | [UE proc_ra.cc](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/srsRAN_4G-master/srsue/src/stack/mac/proc_ra.cc:393) | RAR TA 解析、事件计数和身份关联限制 |
| A05 | [UE dl_harq.cc](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/srsRAN_4G-master/srsue/src/stack/mac/dl_harq.cc:325) | demux 入口和 HARQ 新传判断修改 |
| A06 | [eNB prach_worker.cc](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/srsRAN_4G-master/srsenb/src/phy/prach_worker.cc:141) | 初始定时测量与 TA 索引生成 |
| A07 | [eNB mac.cc](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/srsRAN_4G-master/srsenb/src/stack/mac/mac.cc:560) | 初始身份关联、RAR 及调度链 |
| A08 | [eNB cc_worker.cc](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/srsRAN_4G-master/srsenb/src/phy/lte/cc_worker.cc:354) | 连接态 PUSCH/PUCCH 定时测量 |
| A09 | [eNB ta.h](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/srsRAN_4G-master/srsenb/hdr/stack/mac/ta.h:64) | 测量平均、阈值和等待控制 |
| A10 | [eNB ue.cc](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/srsRAN_4G-master/srsenb/src/stack/mac/ue.cc:287) | TA 命令队列、MAC CE 与 PDU 封装 |
| A11 | [eNB txrx.cc](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/srsRAN_4G-master/srsenb/src/phy/txrx.cc:188) | 接收时间及发送时间转换 |
| A12 | [信道 delay.c](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/srsRAN_4G-master/lib/src/phy/channel/delay.c:26) | 固定/正弦延迟及采样点实现 |
| A13 | [论文第二章](/Users/jiaqi/Documents/毕设/毕业论文/chap/chap2.tex:11) | 实验角色、观测模型、差分与可辨识性 |
| A14 | [论文第三章](/Users/jiaqi/Documents/毕设/毕业论文/chap/chap3.tex:32) | 仿真条件和评价边界 |
| A15 | [论文第四章 4.2 节](/Users/jiaqi/Documents/毕设/毕业论文/chap/chap4.tex:6) | 已有软件组成、协议接口、待接入的定位观测与计算接口 |
| A16 | [仿真 simulate.py](/Users/jiaqi/Documents/毕设/d2c_loc/code/simulate.py:55) | 已有求解器及正确镜像侧假设 |
| A17 | [地形扩展代码](/Users/jiaqi/Documents/毕设/d2c_loc/code/terrain_validation/simulate_terrain_effect.py:48) | WGS-84、差分区间及合成地形方法 |
| A18 | [ETSI TS 36.213 V16.3.0](https://www.etsi.org/deliver/etsi_ts/136200_136299/136213/16.03.00_60/ts_136213v160300p.pdf) | 普通 LTE 初始及增量 TA 映射、生效时序 |
| A19 | [ETSI TS 36.321 V11.0.0](https://www.etsi.org/deliver/etsi_ts/136300_136399/136321/11.00.00_60/ts_136321v110000p.pdf) | 第 5.2 节的定时器条件、第 6.1.3.5 与 6.2.3 节的 CE 和 RAR 字段 |
| A20 | [PRACH 时域估计](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/srsRAN_4G-master/lib/src/phy/phch/prach.c:847)、[偏移计算分支](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/srsRAN_4G-master/lib/src/phy/phch/prach.c:958) | 前导相关峰位置与初始 TA 命令的两级离散化 |
| A21 | [PUSCH](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/srsRAN_4G-master/lib/src/phy/ch_estimation/chest_ul.c:311)、[PUCCH](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/srsRAN_4G-master/lib/src/phy/ch_estimation/chest_ul.c:514) | 上行定时估计的单位、舍入与零值处理 |
| A22 | [反馈转发](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/srsRAN_4G-master/srsenb/src/phy/phy_ue_db.cc:691)、[HARQ 匹配](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/srsRAN_4G-master/srsenb/src/stack/mac/sched_ue_ctrl/sched_harq.cc:399) | 回调缺失的含义及 TB 关联位置 |
| A23 | [上行调度](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/srsRAN_4G-master/srsenb/src/stack/mac/mac.cc:977)、[控制器计时](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/srsRAN_4G-master/srsenb/src/stack/mac/ue.cc:691) | 测量与计时两条触发路径 |
| A24 | [发送提交](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/srsRAN_4G-master/srsenb/src/phy/phy_common.cc:153)、[RF 驱动接口](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/srsRAN_4G-master/lib/src/radio/radio.cc:427) | 下行信道位置、计划时间与提交结果 |
| A25 | [旧日志样例](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/242-srs/data/test.log)、[快照计算](/Users/jiaqi/Documents/毕设/lxk_code/242-srsran/242-srs/backend/main.py:208) | 第 3.3 节已有解析器离线复核的输入和输出口径 |

标准引用用于核对本报告讨论的普通 LTE 字段，不代表已经覆盖所有后续 Release、特殊终端或 NR NTN 机制。实际实验应固定协议配置，并保留对应规范版本。

## B. 必须先确认的现场条件

这些是进入设备实施前要填写的信息，不影响本报告的源码与方案结论。

| 待确认项 | 为什么影响实施 |
|---|---|
| 实际 SDR 型号、驱动和国产硬件适配方式 | 决定 RF、采样和时间戳接口 |
| eNB/EPC 的运行主机与可构建版本 | 决定部署和可重复编译 |
| 使用真实手机还是正常软件 UE | 决定 SIM、真值获取和独立信道实现方式 |
| 两台 UE 的型号及测试用户配置 | 决定会话关联、设备偏差与重复性 |
| RF 时间是否可与外部参考关联 | 决定动态轨迹时刻精度 |
| 是否有可独立控制的双向双支路 | 决定 E2 完整标定及 E3 是否可做 |
| 可施加延迟、频偏及其精度、更新率 | 决定轨迹和误差模型 |
| 参考坐标、高程和真值来源 | 决定定位与评价基准 |

## C. 首轮开发检查表

- [ ] 确定唯一源码工作副本，记录版本。
- [ ] 建立 eNB/EPC 与测试终端正常接入基线。
- [ ] 在 RF 接收时保存原始时间，避免误用增加 4 ms 后的发送时间。
- [ ] 输出 PRACH、RAR 子项、UL_TIMING、控制器窗口、CE、会话和时间锚点。
- [ ] 分开记录逻辑命令、TB、每次发送尝试与反馈，验证失败、重传和生效时刻不确定的处理。
- [ ] 保存原始事件与丢失计数，不只保存分钟统计。
- [ ] 实现离线状态恢复和异常段标记。
- [ ] 分别完成重新接入的初始 TA 扫描和保持连接的阶跃试验，核对检测峰位置、量化、阈值及响应。
- [ ] 建立参考/目标角色与重接入会话管理。
- [ ] 接入双端配对与现有定位几何函数。
- [ ] 真值只进入信道生成与独立评价。
- [ ] 每个结果均可追溯到实验配置和原始观测。

## D. 当前成果与未完成工作

已复核三份解包目录中的相关源码、原有日志解析和论文模型，旧样例的离线解析结果见 3.3 节。第四章 4.2 节已有软件设计正文。报告提出的 C++ 记录器、逐事件存储、会话和配对程序、实测求解接口及 `/api/ta` 服务仍待实现。

下一步是核实附录 B 的设备与配置，先建立自有终端正常接入的基站基线，再完成单端记录和两种延迟试验。现阶段没有据此确认国产 SDR 已适配、真实 TA 已采集或双端动态定位已完成。
