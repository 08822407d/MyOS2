---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-VFS-INODE-SUPERBLOCK-FLAGS-231
contract_number: 301
batch: 231
phase: 2
record_type: kernel_vfs_inode_superblock_flags_contract
evidence_class: 固定 VFS 定义、有效对象快照、冻结首件及具名裁定
produced_by: gpt-6.2-astra
designed_by: MYOS2-LEAD-002-CODEX-DESIGN-231
signed_by: MYOS2-LEAD-002-CODEX-DESIGN-231
designer_task_id: 01a294dc-14b7-72f2-9268-c051c0c60b4e
client_model: gpt-6.2-astra
client_reasoning_effort: max
model_per_owner: gpt-6.2-astra / max
backend_attestation: UNATTESTED
subscription: existing_only
date: '2026-12-21T03:20:19.732141+08:00'
date_timezone: Asia/Shanghai
base_snapshot: refs/remotes/origin/time @ a039d9803ade
source_pin_short12: a039d9803ade
exec_parent_short12: a17d072bca0f
preceding_release: 4196f1a33f6c
adopted_review_sha256_short12: 14c1d321eb04
sole_publisher: MYOS2-A-X17
coordinator_task_id: 01a291e4-a608-7b33-b178-45ff34624829
owner_order_turn: 01a29243-74e3-7e83-8d01-99d330fcbf12
execution_status: HOLD_UNTIL_OWNER_RESUMES
stop_marker: FIVE_BATCH_HOLD
author_assignment: UNASSIGNED
independent_review_assignment: UNASSIGNED
first_G00: NOT_TAKEN
result_directory_state: NOT_CREATED
business_writers: []
status: final
design_P6: 0/0/0
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/300-kernel-fat-entry-cursor-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-KTIME-ORDER-PREDICATES-229-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-21-ktime-order-predicates229-reviewed-fat-entry-cursor230.md
- 第230批具名独审原件
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-entry-cursor-230/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-entry-cursor-230/kernel-fat-entry-cursor.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-entry-cursor-230/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-entry-cursor-230/kernel-fat-entry-cursor-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-entry-cursor-230/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-entry-cursor-230/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ktime-order-predicates-229/deferred-findings.yaml
- U229-first-record.json
- U230-first-record.json
- mykernel/include/linux/fs/fs.h
- mykernel/include/linux/kernel/types.h
- agent-workspace/lead/MYOS2-LEAD-002/277-kernel-superblock-statfs-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/288-kernel-fat-mode-attrs-contract.md
- Owner 十批原令及后决
- 第230批后继设计实派
- 第230批独审回单
- 第301合同设计席读账
source_versions: 见固定来源表及逐份首件表。I229 为 AD229 内独立字节。
source_ranges: 正文给实质用处、切片与摘要。物理行从 1 起，含尾。
open_questions:
- R230-01、D00-230 待分别复证与独审签决。
- 80 个技术门依原授权、证据及重开条件续办。
- 第 231 批等待 Owner 在 X17 原处另令。
---

# 301　VFS 从 inode 与超级块读出四种标志结果

## 授权和封账

工作令第 30、31 条。Owner 在 X17 原生轮 01a29243-74e3-7e83-8d01-99d330fcbf12 授予 221–230 两个五批窗口，后决 01a292e0-9c08-7712-8a1e-d523b46a25ff 办理命名。MYOS2-A-X17（01a291e4-a608-7b33-b178-45ff34624829，gpt-6.3-astra / ultra）唯一协调和发表。第 230 批作者 MYOS2-LEAD-002-CODEX-EXEC-90（01a294c2-3080-7433-97fa-760762b0b96e，gpt-6.2-sol / max），独审 MYOS2-LEAD-002-CODEX-REVIEW-230（01a294d0-e160-7513-9ed7-da2d0ee67d63，gpt-6.2-astra / max），本席为本合同设计。各席沿用现有订阅和可见客户端配置，后端认证均为 UNATTESTED。

第 230 批六件 2000136 字节，执行固定 a17d072bca0f、唯一父 bbab61ed8fc5，旧 2704 个非树条目保全，新树 2710。上海时间作者首次 G00 2026-12-21T02:43:11+08:00，X17 发表回读 2026-12-21T02:55:29+08:00，作者独立 G04 2026-12-21T02:56:25+08:00，2026-12-21T02:57:01.978+08:00 具名停笔。PR16、PR17 三类讨论分别取至空页，PR17 核得 733 项各一次，1881 项各零次。

X17 采纳 I230。技术 PASS_BOUNDED_SOURCE_MODEL，文档 RETURN_DOCUMENTATION。作者、独审 P6 各为 8/8/0。R229-01 与 D00-229 已各自签闭，R230-01 和 D00-230 开放。229 审后为 121 闭、1 文档开、79 技术待证，共 201。230 作者冻结 121/1/80/202，230 审后 122/1/80/203。

第 230 批裁定 `agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-ENTRY-CURSOR-230-review.md`、检查点 `agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-21-fat-entry-cursor230-reviewed-vfs-inode-superblock-flags231.md` 和本合同同轮由 X17 实际发表并回读后，才计本窗 5/5、本代 10/20、X17=10。此前 4/5、9/20、X17=9。历史 C12=9、C13=1、X14=22、X15=10、X16=20。231 合同发表只登记合同 TASK_RELEASE，暂停类唯一正项 FIVE_BATCH_HOLD。231 作者及独审 UNASSIGNED、首次 G00 NOT_TAKEN、目录 NOT_CREATED，业务写者为空。作者序号 91 仅列零命中项。X17 在新端等 Owner 另令。若续办，保持每五批停点，240、260、280 每二十批实收尾、发表回读后交接，300 或全部分析提前完成时收束。

## 固定来源

仓库 08822407d/MyOS2。下列 ref 代号为 T = refs/remotes/origin/time，M = refs/remotes/origin/master，H = source-master:HEAD，L = refs/remotes/origin/agent/MYOS2-LEAD-002，E = refs/remotes/origin/claude/dazzling-cori-q0dnyt。表内版本、Git Blob、SHA-256 均为短十二位。B/LF/CR/TAB 分别为原字节数和三类字符数。JSON 值摘要使用原键序、UTF-8、紧凑分隔符和非 ASCII 原字，物理切片包含行尾。私有原件列可核回的逻辑名。

| 键 | 仓库相对路径或冻结原件 | ref @ 版本／原件摘要 | Blob / SHA | B/LF/CR/TAB |
| --- | --- | --- | --- | --- |
| C300 | agent-workspace/lead/MYOS2-LEAD-002/300-kernel-fat-entry-cursor-contract.md | L @ 4196f1a33f6c | 9c75ce530e8f / 90515d13c2a4 | 64950/516/0/0 |
| AD229 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-KTIME-ORDER-PREDICATES-229-review.md | L @ 4196f1a33f6c | 2258dbcbfac9 / 75a5be18c328 | 100194/868/0/0 |
| I229 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-KTIME-ORDER-PREDICATES-229-review.md | L @ 4196f1a33f6c | 814dd452b816 / bf3a63f294f9 | 96363/782/0/0 |
| K229 | agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-21-ktime-order-predicates229-reviewed-fat-entry-cursor230.md | L @ 4196f1a33f6c | a532716e66c8 / 46d9a534b627 | 12052/183/0/0 |
| I230 | 第230批具名独审原件 | 本机 @ 14c1d321eb04 | ae1648cc8ec9 / 14c1d321eb04 | 85928/677/0/0 |
| M230 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-entry-cursor-230/MANIFEST.md | E @ a17d072bca0f | f089bb25243f / f4ea22ca3f00 | 72507/77/0/0 |
| T230 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-entry-cursor-230/kernel-fat-entry-cursor.md | E @ a17d072bca0f | 907e8d2122cf / 137c5ca215b5 | 40028/109/0/0 |
| A230 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-entry-cursor-230/facts-and-boundaries.yaml | E @ a17d072bca0f | ab639fdb29da / 5116dd453604 | 106386/233/0/0 |
| B230 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-entry-cursor-230/kernel-fat-entry-cursor-paths.dot | E @ a17d072bca0f | 80668f1f5ce2 / 4975253fcf45 | 119274/221/0/0 |
| D230 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-entry-cursor-230/deferred-findings.yaml | E @ a17d072bca0f | 459cf9b5ac2b / 46d728d0b888 | 1578730/402/0/0 |
| E230 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-entry-cursor-230/evidence.md | E @ a17d072bca0f | b08bb40b6ae5 / 892caaec13fc | 83211/209/0/23 |
| D229 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ktime-order-predicates-229/deferred-findings.yaml | E @ bbab61ed8fc5 | fd3b4d568a2e / 5da6ab1ea563 | 1270950/397/0/0 |
| FIRST229 | U229-first-record.json | 本机 @ 2ee86b6d5b7f | 586fbe7291e5 / 2ee86b6d5b7f | 1002448/46466/0/0 |
| FIRST230 | U230-first-record.json | 本机 @ 54ec80368e08 | 4a91b94e7cb3 / 54ec80368e08 | 195407/7706/0/0 |
| FS | mykernel/include/linux/fs/fs.h | T @ a039d9803ade | fe527991618b / a05313d1cfc5 | 121597/3508/0/6577 |
| TY | mykernel/include/linux/kernel/types.h | T @ a039d9803ade | ef531baa8317 / 455ddf978d1c | 6524/240/0/521 |
| C207 | agent-workspace/lead/MYOS2-LEAD-002/277-kernel-superblock-statfs-contract.md | L @ 4196f1a33f6c | b83b372700b6 / 01d073fd97c1 | 44688/514/0/0 |
| C218 | agent-workspace/lead/MYOS2-LEAD-002/288-kernel-fat-mode-attrs-contract.md | L @ 4196f1a33f6c | 8c69b05cae85 / b5bd3cffb820 | 47740/395/0/0 |
| CONV | agent-workspace/conventions.md | M @ 265f8a5a04cd | ca21465d1319 / 78cf52c177ed | 6041/63/0/0 |
| PROTO | agent-workspace/tasks/00-gpt-task-protocol-v2.md | L @ 4196f1a33f6c | ebb0e304cf48 / 3a38f239f4a8 | 10239/117/0/0 |
| RETRY | agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md | L @ 4196f1a33f6c | 2dd70d822b3b / a60f26834a71 | 6281/79/0/0 |
| ORDER | Owner 十批原令及后决 | 本机 @ 7dbd69b39837 | b727cfe64f9c / 7dbd69b39837 | 2766/54/0/0 |
| ASSIGN | 第230批后继设计实派 | 本机 @ 012d2116dc77 | 2e337e65ca3a / 012d2116dc77 | 547/16/0/0 |
| G00-230 | 第230批作者首次 G00 | 本机 @ c4a15539b288 | 401105e265cc / c4a15539b288 | 5249/279/0/0 |
| G04-230 | 第230批发表回读 | 本机 @ 7c4a16cd99e0 | ed1accf82813 / 7c4a16cd99e0 | 4976/274/0/0 |
| STOP230 | 第230批作者独立回读与停笔 | 本机 @ 36f1f568c7a7 | 808df20659ed / 36f1f568c7a7 | 3426/143/0/0 |
| ACCEPT | 第230批独审回单 | 本机 @ f969db004e7b | 6a032a141456 / f969db004e7b | 1371/24/0/0 |
| READ | 第301合同设计席读账 | 本机 @ a9c092551c40 | c16c292d9525 / a9c092551c40 | 19453/699/0/0 |

## 普通功能、取值与图

固定的 FS 中，inode.i_flags 是 uint（L553），i_sb 是有效超级块指针（L561），super_block.s_flags 是 unsigned long（L1345）。TY L46、104 分别给 bool 与 uint 的实际 typedef。取一个普通、稳定、有生存期的 inode 及其关联超级块，无并发更动或带副作用实参。每案依次求 R=IS_RDONLY、S=IS_SYNC、D=IS_DIRSYNC、N=IS_NOATIME，一次各求一次。R 经 sb_rdonly 返回 bool，S、D 的逻辑或返回 int 0 或 1，N 经过通常算术转换保持 unsigned long 掩码。观察的是源码抽象读取和终点值。所有接口均无写入。

令 B 为 s_flags，I 为 i_flags。只读位 1、超级块同步位 16、目录同步位 128、访问时间位 1024、目录访问时间位 2048 见 FS L1260、1264、1266–1268。inode 同步位 1、访问时间位 2、目录同步位 64 见 FS L2022–2023、2028。R 取 B 的位 0。S 先求 B & 16，值零才读 I & 1。D 先求 B & 144，值零才读 I & 65。N 只求 B & 1025，保留 0、1、1024、1025 的原数值。FS L2045–2057 是分开读取的设计说明，L3305 的调用处于注释。具体同步、写盘、挂载、权限执行和时间戳更新需要各自运行证据。

工程问题是给定两层标志后同时判定信息来自哪层、是否读到右项、返回的类型和原值。C207 L428–430 研究 statfs 回调及额度，C218 L281–283 研究 FAT 属性到 inode 模式及私有属性写点。按六个标识在固定 L、E 的 agent-workspace 全部文本作大小写整词检索，各为零文件、零物理行。T 的 mykernel 只在 FS 命中，以下为全部物理行。[C207 L428–430](https://github.com/08822407d/MyOS2/blob/4196f1a33f6c/agent-workspace/lead/MYOS2-LEAD-002/277-kernel-superblock-statfs-contract.md#L428-L430) [C218 L281–283](https://github.com/08822407d/MyOS2/blob/4196f1a33f6c/agent-workspace/lead/MYOS2-LEAD-002/288-kernel-fat-mode-attrs-contract.md#L281-L283)

| 精确词 | T 固定 FS 行 | 定义／消费范围 |
| --- | --- | --- |
| sb_rdonly | 2061, 2065 | 内联定义、包装宏内调用 |
| IS_RDONLY | 2065 | 宏定义 |
| IS_SYNC | 2066, 3305 | 宏定义、注释中的使用 |
| IS_DIRSYNC | 2068 | 宏定义 |
| IS_NOATIME | 2071 | 宏定义 |
| __IS_FLG | 2058, 2066, 2068, 2070, 2071, 2072, 2077 | 宏定义、六个宏内展开式。其中三处为范围外旁例 |

按定义体逐句和短路求值构造 A。B 由输入的位集合及“首个非零层”独立反推经过的有向边，N 由位集合交集还原掩码数。各自产出后才相读及复算。下表是合同期望，四个终点、实读来源、求值顺序及未求值的右项均须从每份成品重取。布尔、int、unsigned long 在结果对象中分型。

| 案 | B | I | R (bool) | S (int) | D (int) | N (unsigned long) | S/D 右项求值 | 每图非零格 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| V01 | 0 | 0 | false | 0 | 0 | 0 | 1/1 | 8 |
| V02 | 1 | 0 | true | 0 | 0 | 1 | 1/1 | 8 |
| V03 | 1024 | 0 | false | 0 | 0 | 1024 | 1/1 | 8 |
| V04 | 1025 | 0 | true | 0 | 0 | 1025 | 1/1 | 8 |
| V05 | 16 | 0 | false | 1 | 1 | 0 | 0/0 | 6 |
| V06 | 128 | 1 | false | 1 | 1 | 0 | 1/0 | 7 |
| V07 | 0 | 1 | false | 1 | 1 | 0 | 1/1 | 8 |
| V08 | 0 | 64 | false | 0 | 1 | 0 | 1/1 | 8 |
| V09 | 1168 | 65 | false | 1 | 1 | 1024 | 0/0 | 6 |
| V10 | 2048 | 2 | false | 0 | 0 | 0 | 1/1 | 8 |

两图共用以下 12 个坐标名。每案分别对四个独立入口从头求值。R、N 的两个步骤均发生一次。S、D 分别在左侧结束，或再经过右侧的一个数值终点。图是给定快照的值依赖及源码求值顺序。图中入口/出口是合同观察点，FS 定义只作实际支撑的表达式出处。

| 边 | 方向 | 激活条件 | FS 原行 | 十案次数 |
| --- | --- | --- | --- | --- |
| E01 | R_entry → sb_rdonly | 四案项中的 R，总是传 i_sb | 2065 | 10 |
| E02 | sb_rdonly → R_bool | 四案项中的 R，总是返回 bool | 2060–2063 | 10 |
| E03 | sync_sb → S_true | B & 16 非零 | 2066 | 2 |
| E04 | sync_sb → sync_inode | B & 16 为零，续读 I | 2066–2067 | 8 |
| E05 | sync_inode → S_true | 已读右项且 I & 1 非零 | 2067 | 2 |
| E06 | sync_inode → S_false | 已读右项且 I & 1 为零 | 2067 | 6 |
| E07 | dir_sb → D_true | B & 144 非零 | 2068 | 3 |
| E08 | dir_sb → dir_inode | B & 144 为零，续读 I | 2068–2069 | 7 |
| E09 | dir_inode → D_true | 已读右项且 I & 65 非零 | 2069 | 2 |
| E10 | dir_inode → D_false | 已读右项且 I & 65 为零 | 2069 | 5 |
| E11 | N_entry → noatime_sb | 四案项中的 N，总是取 B | 2058、2071 | 10 |
| E12 | noatime_sb → N_ulong | 四案项中的 N，总是返回位交原值 | 2058、2071 | 10 |

每格保存边、方向、证据种类、输入、读到的字段和实际原值、候选源、实际源、经过次数与有类型终点。零格给跳过条件，实际读取序列与实际源为空。每图全量期望 120/75/45/75（坐标／非零／零／经过次数）。V04 两个访问时间位并存，V06 两种同步谓词分别读右项和短路，V10 只含旁位。三案各自手算 12 格，A/B 每图合计 36/23/13/23。每图逐案四个 B 读取和条件性的 I 读取按源码抽象机记录。同值的两个 bit 0 按对象归属。E、D、首笔及 M 消费实际已冻结图时分别登记自己的来源键、行、文件与窗口双摘要、两图的 72 个样本坐标及实际签名。

## 执行件的引文与来源

八个 P2 候选槽均在生效的函数或宏定义体内。E 按原始缩进及尾字节重切并独家承载实际逐字证据。全文版本见 FS 来源卡。定义、实际引用切片与各自命题分列。受限推断据实降级。设计 P6 为 0/0/0。

| 槽 | 符号、完整定义 | 引用窗 · B/LF/CR/TAB · SHA | 命题 |
| --- | --- | --- | --- |
| Q01 | SB_NOATIME · FS L1267–1267 | FS L1267 · 60/1/0/4 · e4420a11fe43 | 本值为 1024。 |
| Q02 | S_DIRSYNC · FS L2028–2028 | FS L2028 · 75/1/0/4 · 17d51a70d184 | 目录同步位为 1 左移 6 位。 |
| Q03 | __IS_FLG · FS L2058–2058 | FS L2058 · 63/1/0/2 · c248314dc288 | 读取 i_sb 指向对象的 s_flags，按传入掩码取交。 |
| Q04 | sb_rdonly · FS L2060–2063 | FS L2062 · 34/1/0/2 · 99d98357abc7 | 只读位的掩码结果由 bool 函数返回。 |
| Q05 | IS_RDONLY · FS L2065–2065 | FS L2065 · 52/1/0/3 · 838cb451aae7 | 实参使用 inode 的 i_sb。 |
| Q06 | IS_SYNC · FS L2066–2067 | FS L2066–2067 · 103/2/0/14 · 6a6db002ee4e | 超级块同步先判，左零时读取 inode 的同步位。 |
| Q07 | IS_DIRSYNC · FS L2068–2069 | FS L2068–2069 · 128/2/0/13 · f8982c352fd8 | 左、右各用两位，按逻辑或短路。 |
| Q08 | IS_NOATIME · FS L2071–2071 | FS L2071 · 66/1/0/3 · ddb1ba26e905 | 掩码由 SB_RDONLY 与 SB_NOATIME 组成，直接返回位交。 |

| 实质物理窗 · B/LF/CR/TAB · SHA | 用途及固定链接 |
| --- | --- |
| FS L553 · 19/1/0/6 · 9634310bf970 | inode 标志原字段 [FS L553–553](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L553-L553) |
| FS L561 · 24/1/0/4 · 8e29a6b20c06 | 超级块指针 [FS L561–561](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L561-L561) |
| FS L1260–1268 · 550/9/0/41 · 78f26b46057d | 超级块常量 [FS L1260–1268](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L1260-L1268) |
| FS L1345 · 26/1/0/4 · c21fc95d8f1e | 超级块标志原字段 [FS L1345–1345](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L1345-L1345) |
| FS L2022–2028 · 431/7/0/30 · 3b9c32a2148a | inode 常量 [FS L2022–2028](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L2022-L2028) |
| FS L2045–2057 · 673/13/0/13 · f0768eb0e920 | 来源区分的注释 [FS L2045–2057](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L2045-L2057) |
| FS L2058–2072 · 627/15/0/46 · 499c696e7c6b | 共享掩码及四个入口完整定义所在窗 [FS L2058–2072](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L2058-L2072) |
| FS L3302–3308 · 241/7/0/18 · fcd6f8b751b4 | 注释旁例 [FS L3302–3308](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L3302-L3308) |
| TY L46 · 25/1/0/6 · 476d2340cfe1 | 布尔类型 [TY L46–46](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/types.h#L46-L46) |
| TY L104 · 30/1/0/4 · 54f68f383cab | uint 类型 [TY L104–104](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/types.h#L104-L104) |

## R230-01 的独立补正与判闭

I230 L48–65 开 R230-01，L580 是本项具名签行，L582 单列 D00。旧入口 D230 L384 `/original_source_signatures/D229/signature_fields` 是 list[2]，保留原顺序和两个完整对象，值摘要 9ac562890ca4。第 0 项的 `/author_signature` 是 D229 L397 的 dict[7]，值摘要 80c457f9760e。第 1 项 `/author_signature/signed_at` 是同物理行的 str，值摘要 4e4fb3e1c14b。下表的原值与原行来自直接打开固定 D229。分别对照尾签和 C300 L408 最后一句“D229 自身以 /author_signature 与实头各键独立登记。”

| D229 实头原键 | 原行 · B/LF/CR/TAB · SHA | 原 str 值 | 值 SHA | 尾签对照（有键则核同值） |
| --- | --- | --- | --- | --- |
| /produced_by | D229 L9 · 27/1/0/0 · c13cde7ce7a2 | gpt-6.2-sol | b6e3e7135ae9 | 尾签无 /produced_by，客户端型号值相同 |
| /authored_by | D229 L10 · 44/1/0/0 · 40013d21c2ba | MYOS2-LEAD-002-CODEX-EXEC-89 | e1cfa90b926d | /author_signature/authored_by |
| /author_task_id | D229 L11 · 55/1/0/0 · aeee116c6a40 | 01a29493-df40-7b93-a245-220a81502201 | fefc8c64f799 | /author_signature/task_id |
| /client_model | D229 L12 · 28/1/0/0 · 53efdf15a6f7 | gpt-6.2-sol | b6e3e7135ae9 | /author_signature/client_model |
| /client_reasoning_effort | D229 L13 · 31/1/0/0 · 7174ddb2fe0e | max | 9f8bce6a0f46 | /author_signature/client_reasoning_effort |
| /model_per_owner | D229 L14 · 37/1/0/0 · 51d0b0358b29 | gpt-6.2-sol / max | 4d7041ad297f | 尾签无组合键，按客户端型号及档位分别复核 |
| /backend_attestation | D229 L15 · 34/1/0/0 · aba00bd6905e | UNATTESTED | b34aae2a3a1a | /author_signature/backend_attestation |
| /sole_publisher | D229 L16 · 30/1/0/0 · 81f879d066ff | MYOS2-A-X17 | 87863135a73c | 尾签无发表人键 |
| /date | D229 L17 · 41/1/0/0 · 9dd9ccbbcc11 | 2026-12-21T02:05:11.326682+08:00 | 4e4fb3e1c14b | /author_signature/signed_at |
| /date_timezone | D229 L18 · 31/1/0/0 · fad35e907e27 | Asia/Shanghai | 368378ead383 | 尾签无时区键，实签时标含 +08:00 偏移 |

补正的实质原窗如下。C300 L408 · 822/1/0/0 · 25439c75ab0c。D230 L384 · 964/1/0/0 · 0d882b9d0948。D229 L9–18 · 358/10/0/0 · cb965c4811ef。D229 L397 · 293/1/0/0 · a8a9028fab5d。I230 L48–65 · 2254/18/0/0 · b303d77709e1。I230 L580–582 · 307/3/0/0 · 0554b50d97e1。尾签还含文档名 `deferred-findings.yaml`。FIRST229 L7 为 U229 的独立首时 2026-12-21T02:05:11.210493+08:00，D229 尾签时间为 2026-12-21T02:05:11.326682+08:00。

D231 单列 R230-01，分别登记 D230 旧列表、下标 0/1 及其内部原键、原值、类型和作用，另由 D229 十个根键逐项登记原行、类型、值、值摘要、含尾物理窗及尾签对照。分别绑定 I230 首登和 C300 L408 原句。D230 自身 L9–18 的文件头与 L402 的尾签也独立登记为 D230 自己的出处。逐件准确记录是否实际消费了补正。T/E 与最后签 M 取最终 D231 的实际字段、签名和双指纹。既有 D230 及 FIRST229/230 的历史记录按原时点保全。作者冻结时 R230-01 只可标待独审，D00-230 单列开放。另一具名独审逐个重开旧列表、十个头键、尾签、合同原句和成品消费。十个键及旧列表完整相符，方可具名签闭 R230-01。之后独立核文档全体未结项，再单决 D00-230，任何一侧证据欠缺列确切键与后果。

## 203 项签词与 80 项技术原门

I230 L378–580 为 203 个有序完整限定 ID 的六列签词，26515/203/0/0、SHA 5b2a8e852744。I230 L677 为原签。X17 同轮公开 AD230 后，在真实发表版本中以 I230 的唯一完整字节匹配取精确偏移、外部起止行、外部 Blob 和切出原件的双指纹。将 I230 第 k 行映射至外部首行+k−1，按实际回读登记。I229 的对应既有原件在 AD229 L87–868，字节偏移 3831。以下分块每一行都是实际原件的逐行可逆入口。据原物理行读取每一个完整 ID、当时六列、行摘要与签者。

| I230 行 | 首 ID | 末 ID | 原段 B/LF/CR/TAB · SHA |
| --- | --- | --- | --- |
| 378–397 | CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-01 | CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-03 | 2694/20/0/0 · 0b8f2264aa02 |
| 398–417 | CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-01 | CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-05 | 2736/20/0/0 · a8a45b24d6ff |
| 418–437 | CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-01 | CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-02 | 2660/20/0/0 · 76ee46264de3 |
| 438–457 | CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-03 | MyOS2:178:U178-03 | 2721/20/0/0 · 99fd98d34aa5 |
| 458–477 | MyOS2:178:U178-04 | MyOS2:187:U187-01 | 2400/20/0/0 · 9d5b3b81eb01 |
| 478–497 | MyOS2:187:U187-02 | MyOS2:201:U201-01 | 2400/20/0/0 · 48f556510a57 |
| 498–517 | MyOS2:202:U202-01 | CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-03 | 2570/20/0/0 · 4a1990fbb432 |
| 518–537 | MyOS2:211:U211-01 | CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-04 | 2635/20/0/0 · cff45d12f781 |
| 538–557 | MyOS2:216:U216-01 | MyOS2:221:U221-01 | 2590/20/0/0 · 2c6ee2b74541 |
| 558–577 | CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221::R221-01 | MyOS2:229:U229-01 | 2638/20/0/0 · 3ebe0100f8ee |
| 578–580 | CORE-KERNEL-KTIME-ORDER-PREDICATES-229::R229-01 | CORE-KERNEL-FAT-ENTRY-CURSOR-230::R230-01 | 471/3/0/0 · 0dd90fc912fb |

前 201 项以零起偏移 j 连接 I230 L378+j、I229 L489+j、AD229 L575+j、D230 L47+j 的 `/historical_signed_rows/{限定ID}`。I230 的本次签词为 121 行维持已闭、1 行本次签闭、79 行维持技术待证、1 行本批新增技术待证、1 行本批新增开放文档。I230 L578 单签 R229-01，I230 L220–248 对开 D229 与 FIRST229 的原字段。L579 的 U230-01 来自独立首笔及 D230 L43，L580 的 R230-01 来自独审首登。D230 L33、401 记录作者冻结，L402 是作者实签。每次续证都保留历史作者当时状态、随后独审原词和 D00 独立状态。

旧 79 根以 I230 L258–336 的原限定 ID 连接 D230 L249–327 的 `/technical_gates/{限定ID}/original`。每个条目给独立真实原根 JSON 指针、类型、物理窗、根值摘要及字段数。用 D230 L329–384 的 `/original_source_signatures/{源键}/source` 重开固定首件。下表 56 份源均属 E ref，路径为 `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/` 后接目录和 `/deferred-findings.yaml`。末行 D230 为本次新增首件。原根行段中同一位置分别定位 ID 和有类型源键。

| 源 | 目录 | 执行版 | Blob / SHA | I230 原根行 | D230 根索引行 | D230 首件行 / 原索引签项数 |
| --- | --- | --- | --- | --- | --- | --- |
| OD174 | kernel-packed-bcd-174 | b1399c949365 | c81b9a45724b / 398b6196d06c | 258–259 | 249–250 | 329 / 5 |
| OD175 | kernel-rtc-calendar-fields-175 | 3221fd6694e9 | a66a6c581707 / 5ecce74e398f | 260–261 | 251–252 | 330 / 6 |
| OD176 | kernel-wide-product-scaling-176 | bebc77514916 | 77c1375c5c4a / 28dcd06f772c | 262–263 | 253–254 | 331 / 6 |
| OD177 | kernel-integer-rounding-177 | b96fa017a84c | 49c4f06742a6 / f79eb0bea32a | 264–265 | 255–256 | 332 / 6 |
| OD178 | kernel-bit-rotation-sign-extension-178 | 44222d7c168a | c55110b0bba0 / e3422e41eb11 | 266–269 | 257–260 | 333 / 6 |
| OD179 | kernel-uuid-guid-field-layout-179 | 6ffe327fdab7 | 0366cee79d7c / 1aa7483a310e | 270–271 | 261–262 | 334 / 9 |
| OD180 | kernel-elf-info-fields-180 | 341c0ed276d6 | 441fb44a45b7 / f493b3e6e9e5 | 272–273 | 263–264 | 335 / 9 |
| OD181 | kernel-device-number-fields-181 | f604678d9ef1 | 3dc3a8a1770b / aa103613d1de | 274–275 | 265–266 | 336 / 9 |
| OD182 | kernel-pci-class-dispatch-182 | 792c5000c8c5 | e4507e5d6c53 / cc9d65f15dd7 | 276–277 | 267–268 | 337 / 9 |
| OD183 | kernel-keyboard-scancode-consumption-183 | e6afac9fce0a | e9a32ec83af6 / f90cf6343285 | 278–279 | 269–270 | 338 / 9 |
| OD184 | kernel-tty-positioned-output-184 | 2c5f2b3a0c4c | 54639bb4ce70 / ecb6348da76a | 280–282 | 271–273 | 339 / 9 |
| OD185 | kernel-errno-name-lookup-185 | 3e453ef865ee | b0868cf01fcd / ac18921c7d91 | 283–284 | 274–275 | 340 / 9 |
| OD186 | kernel-bitmap-complement-186 | a920ec4d1014 | 56094b21993c / f10fc78cfaee | 285–287 | 276–278 | 341 / 9 |
| OD187 | kernel-fat-alias-checksum-187 | c7ec472fb901 | 9e1ff679245e / ccc0bdf06a36 | 288–289 | 279–280 | 342 / 9 |
| OD188 | kernel-ata-identify-capacity-188 | 40460128d004 | a7234c53395b / 40c213b784e2 | 290–291 | 281–282 | 343 / 9 |
| OD189 | kernel-ata-disk-naming-189 | e8a607809191 | cbf9e9cb4833 / 9a332a0f31e3 | 292–293 | 283–284 | 344 / 9 |
| OD190 | kernel-ata-sector-geometry-190 | 06c13a4e7176 | d96df92b3c61 / 4c0e6b702b99 | 294–295 | 285–286 | 345 / 9 |
| OD191 | kernel-ata-multiple-count-191 | bca848e9ff22 | d4d815625f1d / e15fc8599a69 | 296–297 | 287–288 | 346 / 9 |
| OD192 | kernel-ata-taskfile-address-192 | 5d728b2a17cd | 58841c9fb573 / b01ced01cebc | 298–299 | 289–290 | 347 / 9 |
| OD193 | kernel-ata-flush-capability-193 | 6d5a42f56122 | f88a0a4333ba / 63c4238d7a8d | 300–300 | 291–291 | 348 / 9 |
| OD194 | kernel-ata-protocol-classification-194 | 1c334a46913b | f7244bcd63b3 / e1bf4828b866 | 301–301 | 292–292 | 349 / 9 |
| OD195 | kernel-ata-diagnostic-capabilities-195 | 5609a30d6b6b | cf9118a9a75f / 920039973601 | 302–302 | 293–293 | 350 / 9 |
| OD196 | kernel-ata-sata-feature-validity-196 | c1f4a50dcee0 | 6a73a3eb70f8 / b2bebf2b1a83 | 303–303 | 294–294 | 351 / 9 |
| OD197 | kernel-ata-sct-capabilities-197 | cc6afad68774 | 76c29ce79ada / 0a54c8e9ff91 | 304–304 | 295–295 | 352 / 9 |
| OD198 | kernel-ata-status-returns-198 | b726e21576be | 2e987252e037 / fea5f53d413e | 305–305 | 296–296 | 353 / 9 |
| OD199 | kernel-ata-cache-settings-199 | e0e958f2f59d | 7ec8b1f35322 / 638b82133d74 | 306–306 | 297–297 | 354 / 9 |
| OD200 | kernel-byte-case-mapping-200 | 1e3cea1b4afd | beebd5fe6c80 / 6668aecdfb02 | 307–307 | 298–298 | 355 / 9 |
| OD201 | kernel-count-page-orders-201 | 98129d5da5ed | 3275c3664b30 / 54578677248f | 308–308 | 299–299 | 356 / 9 |
| OD202 | kernel-cpu-identity-fields-202 | 477102a8ac40 | 92c677039d6b / 2c80d3477f0d | 309–309 | 300–300 | 357 / 9 |
| OD203 | kernel-cpu-cache-geometry-203 | a057d8d960e4 | c5be26050255 / 24636fd04f4a | 310–310 | 301–301 | 358 / 9 |
| OD204 | kernel-cpu-capability-words-204 | 37f4f7283f87 | 0c80e8b70623 / 0ac02c128bf1 | 311–311 | 302–302 | 359 / 9 |
| OD205 | kernel-dentry-type-state-205 | 8a36a195b4bd | 5c86e7df9055 / 617f39ab4f3c | 312–312 | 303–303 | 360 / 9 |
| OD206 | kernel-fs-type-registry-206 | f0a53e9be8cc | 82d096df3a93 / 18777c307309 | 313–313 | 304–304 | 361 / 9 |
| OD207 | kernel-superblock-statfs-207 | b95a7b943914 | 52d13a9cc2a1 / 1e38ed4e0226 | 314–314 | 305–305 | 362 / 9 |
| OD208 | kernel-tmpfs-inode-creation-208 | 00c3e397cfe8 | b57b7087955b / dda1739f0f24 | 315–315 | 306–306 | 363 / 9 |
| OD209 | kernel-dcache-directory-cursor-209 | c1aa06f3db5c | 688599f4a9fc / 8272de7c57d6 | 316–316 | 307–307 | 364 / 9 |
| OD210 | kernel-mount-tree-pathwalk-210 | 70ec23a6e021 | e92eca9bbbae / 88d0507a6ab3 | 317–317 | 308–308 | 365 / 9 |
| OD211 | kernel-devtmpfs-mount-context-211 | 65bdd0f9361d | d9c39d4bd39f / 7614e8786fd1 | 318–318 | 309–309 | 366 / 9 |
| OD212 | kernel-block-device-inode-lookup-212 | 3c125777367a | 929aa725b8da / 94b0e5417ead | 319–319 | 310–310 | 367 / 9 |
| OD213 | kernel-cdev-range-map-213 | ec37b2660cd3 | 9353dd80a875 / f3fd0791c6dc | 320–320 | 311–311 | 368 / 9 |
| OD214 | kernel-hlist-membership-214 | ab5082b86f47 | 44c196272970 / 11a17f1313d4 | 321–321 | 312–312 | 369 / 9 |
| D215 | kernel-block-capacity-views-215 | db74f81d30f9 | a7db623e07f0 / 57a495c5ff25 | 322–322 | 313–313 | 370 / 9 |
| D216 | kernel-list-range-dequeue-216 | d4b4805b5cd6 | cbb2c3667c7d / 72272935a77f | 323–323 | 314–314 | 371 / 9 |
| D217 | kernel-pci-header-fields-217 | aac6ed240413 | 522770f17858 / c3314f23ade2 | 324–324 | 315–315 | 372 / 10 |
| D218 | kernel-fat-mode-attrs-218 | de0a3519c60a | 34dcb3a025d1 / 97c844b52a87 | 325–325 | 316–316 | 373 / 10 |
| D219 | kernel-uid-gid-projections-219 | 10f03c00a907 | 299336a5d1dc / 5a34a8435425 | 326–326 | 317–317 | 374 / 9 |
| D220 | kernel-nice-priority-scales-220 | b66fb134d84a | 43586e51f037 / 94222f59b7f4 | 327–327 | 318–318 | 375 / 9 |
| D221 | kernel-folio-extent-geometry-221 | 9810123f7254 | 1e92fd7efea2 / d35909090da6 | 328–328 | 319–319 | 376 / 10 |
| D222 | kernel-pci-function-coordinates-222 | bff88e261b48 | 6162a2c185ce / 0bf61f3694bb | 329–329 | 320–320 | 377 / 10 |
| D223 | kernel-pending-signal-selection-223 | f87b6085b1a0 | 62bc7bbd29f8 / 2ccea048c790 | 330–330 | 321–321 | 378 / 10 |
| D224 | kernel-fat-first-cluster-fields-224 | 1031eea0aeac | 03eb91bfa6d5 / 1610699ef7b1 | 331–331 | 322–322 | 379 / 1 |
| D225 | kernel-signal-mask-word-edits-225 | edd14796a535 | 44f958b07364 / b84050d1fb73 | 332–332 | 323–323 | 380 / 2 |
| D226 | kernel-workqueue-idle-threshold-226 | 24f58445072b | bd9fe22ce6c9 / 49286b5fe879 | 333–333 | 324–324 | 381 / 2 |
| D227 | kernel-e820-map-labels-227 | 4e2486c25b41 | aea4ec745128 / c9e509f884dc | 334–334 | 325–325 | 382 / 2 |
| D228 | kernel-clocksource-conversion-span-228 | 653a77340578 | 3dd9c3427c38 / f63fa756cd49 | 335–335 | 326–326 | 383 / 2 |
| D229 | kernel-ktime-order-predicates-229 | bbab61ed8fc5 | fd3b4d568a2e / 5da6ab1ea563 | 336–336 | 327–327 | 384 / 2 |
| D230 | kernel-fat-entry-cursor-230 | a17d072bca0f | 459cf9b5ac2b / 46d728d0b888 | 370、579 | 43 / FIRST230 | 实头 9–18、尾签 402 |

56 份既有首件中 79 个原根、968 个根字段。前 55 件 448 项原索引签词，D229 旧卡另列 2 项，对其十个文件头键另按 R230-01 补证。D230 自身新增 1 根 20 个字段，合计 57 份发布首件、80 根、988 个根字段。根字段顺序、值、类型、容器长度、权限与重开条件各循原件。D230 L39 保存旧计数的适用范围。历史原角色 312 处、显式布尔/零/空值 730 处、旁证 106、父节点 2 处依原 78 根索引逐笔保留。原键缺失、显式 false、0、空集及有类型值分别登记。各根的 first_recorded_fields、首时可知性、独立首笔、旁证和先前投影按各代原结构展开。

U230-01 的 D230 L43 `/new_technical_gap` 共 20 键。D230 L44 `/new_technical_first_original/fields/{字段}` 为索引。FIRST230 的 `/{字段}` 为独立首笔。逐项核三种对象。首时 2026-12-21T02:51:28.323760+08:00 与 D230 L402 签件时刻分别记录。FIRST230 L2–22 有作者身份、时间、布尔值、权限、所需原证与重开条件，L23 起列前门，L722 起为签过的 A/B 六样，L3098 的 sample_count 为 6。同一固定构建的 FAT 游标选体、调用次序、成员变化和编号及 bool 的实际消费仍待相应权限与直接原证。D230 `/new_technical_gap/graph_origins/{A,B}` 与 FIRST230 `/graph_origins/{A,B}` 分开回取。

216–229 历次冻结、逐项签词和署名由 I230 L342–355 按批定位 D230 L386–399 `/historical_ledger/{批}`，再按各 `source_versions`、`source_ranges` 回到原件。217 的原始阅读时序按原笔保存。230 另加 D230 L33、401–402 与 I230 L378–582、677。两图的 223 原图、224 对 223 的修正及 224–229 各原图，由 I230 L359–366、368 和 D230 L400 `/retained_historical_graphs/{A,B}/{原图键}` 取各自原窗、全量、三样与 224 对 223 每图 16 个修补格。需用时分别取真正的 A 结构与 B 箭头按案复算。

230 的 A、B 各自 L34 为汇总、L35 为原签。1 起第 i 案第 j 边，A 定义 L38+j，格 L54+15×(i−1)+j。B 真实箭头 L39+13×(j−1)，该案属性在该行后第 i 行。V01/V03/V05 两图各 42 格，原观察含真读、真写、返回、可能/实际来源及零格条件。各图 168/74/94/81，三样各 42/19/23/22。D230 L42、43，FIRST230 L722 起与 E230 的成品见证各自核实际消费。独审的逐边、逐样索引见 I230 L128–195。

后续实派作者须先对 80 门逐一看原授权和重开条件，尤其核 OD207 的 statfs 与 D218 的 FAT 属性门，再判给定 inode/sb 标志是否已有同一门。工程上缺的是指定实际构建中四入口的真实选用、同一有效 inode 与超级块当次字段以及读出值的真实消费者。若需新证，应由 Owner 另授范围并提供可关联的非敏感实物。属同门则原 ID 续证。有独立新缺口且到达实际独立首时，才由该批实派作者当场具名首登，附实际资格、时间、配置、首笔、权限/所需证据、两个阻断布尔、原门差量和已签两图六样。无新增记 0。引用这段须从本合同切出实质句，给物理行与字节来源。

## 分支交叉比对与启动引句

本席分别从 time 和直接 master 的完整 ref、历史 master 的实际 HEAD 打开文件。每组在读取三版并作四项整行计数后取上海时间。计数依次为当前行在当前、历史行在历史、历史行在当前、当前行在历史，两组的 T 对 H 与 M 对 H 均各为 1/1/0/0。flags 2026-12-21T03:20:14.907845+08:00，panic 2026-12-21T03:20:14.919469+08:00。230 作者与独审时标在 I230 L595–601。后续各席再作本人原比。

| 键 | 仓库路径 | ref @ 固定版 | 文件 Blob | 含尾原行 B/LF/CR/TAB · SHA | 逐字 JSON |
| --- | --- | --- | --- | --- | --- |
| TIME_FLAGS | mykernel/scripts/options_flags.cmake | T @ a039d9803ade | 6019436417ad | L41 · 42/1/0/1 · cbbe2a0a6613 | `"\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\\n"` |
| DIRECT_FLAGS | mykernel/scripts/options_flags.cmake | M @ 265f8a5a04cd | 6019436417ad | L41 · 42/1/0/1 · cbbe2a0a6613 | `"\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\\n"` |
| HIST_FLAGS | mykernel/scripts/options_flags.cmake | H @ e8e60cd19540 | 69f129d529fe | L40 · 29/1/0/1 · c507a180ec1d | `"\t-m64 -mcmodel=large -fPIE \\\n"` |
| TIME_PANIC | mykernel/debug/panic.c | T @ a039d9803ade | 2e9d5b195559 | L79 · 32/1/0/1 · fbc05cdd7f27 | `"\tthis_cpu = smp_processor_id();\n"` |
| DIRECT_PANIC | mykernel/debug/panic.c | M @ 265f8a5a04cd | 2e9d5b195559 | L79 · 32/1/0/1 · fbc05cdd7f27 | `"\tthis_cpu = smp_processor_id();\n"` |
| HIST_PANIC | mykernel/debug/panic.c | H @ e8e60cd19540 | a66882bf491d | L79 · 36/1/0/1 · 274d8814828a | `"\tthis_cpu = raw_smp_processor_id();\n"` |

启动时各自重新切取直接 master 公约 L6 和项目协议 v2 L22，原句与标点按原字节核。

> 2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。

> ## P2 · 引文锚定（每条 [VERIFIED] 的最低要求）

## 六件、恢复与验收

预定结果目录 `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-vfs-inode-superblock-flags-231/`。在 Owner 于 X17 另令、X17 完成核验并另行实派前，保持零业务写者。满足条件后六件才按下表形成。

| 六件 | 执行／独审时的验收对象 |
| --- | --- |
| MANIFEST.md | M 最后签。按实件登记另外五件的真实头、尾签键、物理窗、签时、Blob 和 SHA，核 D231 最终补正与两图样本。 |
| kernel-vfs-inode-superblock-flags.md | T 给四个返回类型、语句步序、两层标志实际读取、未求值原因和十案数值。取已经冻结的 A/B/D 原签。 |
| facts-and-boundaries.yaml | A 是逐句、按案优先的有类型 YAML，列 12 个边定义和 120 个坐标。 |
| kernel-vfs-inode-superblock-flags-paths.dot | B 按位集合独立生成，以实际 DOT 箭头及各案属性承载节点、来源、120 个坐标和终点。 |
| deferred-findings.yaml | D 逐行承接 203 项与 80 门，登记旧根/首笔、历史账、开放签词和本次另行补正。新门依当时实况。 |
| evidence.md | E 承载正式 P2 原引文，复读已签两图和 D231，给每图三样完整坐标及每条修正的实际消费。 |

每件含 task_id、track_id、followup_id、record_type、evidence_class、status、produced_by、model_per_owner、作者实名/UUID、客户端配置、后端认证、date、date_timezone、base_snapshot、inputs_read、open_questions。M/T/E 可解析 Markdown 头，A/D 为 YAML，B 可解析 DOT 头与真实箭头。每件逐一列出自己实际消费的 source_versions、source_ranges 和消费索引，记录原路径、完整 ref、固定提交、Blob、整件与各含尾原窗的 B/LF/CR/TAB、SHA 及真实 JSON 指针/键类型。把导航与支持断言的实际代码行分别登记。

1. 231 的恢复条件为 Owner 在 X17 原处另令并核最新后决。X17 先重开真实发表的 230 裁定、检查点、301 合同、前六件、停笔与现有锁，独立确认后才实际派人。每席逐项亲读工作令 §31 的 28 项及独立原件，先留本人进度，按实际完整原生返回逐段确认。压缩第一操作只读恢复进度、最后完整返回与最新后决，结果单独返回。作者在本人首次 G00 前还须从同一次已发表的 lead 提交亲读 301、230 裁定含 I230 全文和检查点全文。各次原件、真实返回序号与轮次独立保全。

2. G00 由已实派作者首次独立取得。核实际 lead、exec、time、直接 master 四 ref，执行父及完整树/旧非树条目、唯一绑定与锁、无在途、目标前缀为空。核 PR16、17 的状态、正文原字节及旧评论四字段。issue 评论、review、inline 各自分页至空，正式标记逐个正一次、负零次。先前暂停记录不作新的实派或首次 G00。

3. G01 直读上述源件及历史原件。G02 用两个独立方法建图，A、B 分别具名冻结后再取各自实际样本和终点。如真需新增技术门，发生时独立首登并核当时已经签出的双图原件。再依实际依赖签 D、T、E、M。早签件仅消费已经冻结的原件。T/E/M 按实际工序重开 D231。

4. G03 从两份成品分别重切全部坐标，手算 V04、V06、V10，比较逐案、逐边、两图及每类实际字段读取，重核每件来源和十个补正键。P1 扫每件及公开评论，私径和连续四十位十六进制命中为零。P2 按候选窗重新锚定原句，P6 逐件及总计 verified_claims、quotes_reconfirmed、downgraded_to_inferred。P3 原句与两组实际分支比较，P4/P11 固定范围的精确词、真正定义／调用与注释，P5 限有效稳定快照。P7/P8 识别按原时点冻结的成品与缺口，P10 限静态原文和有界普通算术，P12 记实际覆盖、降级及所欠证据。P13 取本席已发生的 token_count，分列缓存、推理、累计、单次输入峰值及上下文窗口。项目程序、脚本、编译、Graphviz、VM、实机 I/O、安全测试及密码分析均在阶段 2 范围外。项目运行与完整本地 P9 记 NOT_RUN。

5. 新令若授权推进，X17 负责发表，expected-head、force=false，执行分支只增六件，逐项比对旧非树条目及唯一正式作者回执。作者发表后另次 G04 独立核固定 Contents、API Blob、活动和两 PR 各类讨论至末空页，大件在需要时取 raw。具名 STOP_WRITING 后另派独审，逐项签词、R230-01 和 D00-230 分别判定，按新令权限衔接。此处设计冻结停在 231 作者派发前。

63 号 L74 的原句如下。

> “GitHub暂态异常不因一次失败直接停工；先核远端是否已写成，再按63号间隔重试，通常首次加三次。保持expected-head/force=false；未知并行写入不覆盖。记录实际重试和回读结果，不能把工具缺失推断成没有仓库权限。”

按实际异常和已有效果判定，通常间隔 10、20、40 秒，明确 Retry-After 优先。唯一发表人保留 logical_operation、attempt、error_kind、remote_head_before_retry、remote_effect_observed、delay_or_intervening_work、retry_action、final_readback。没有真实尝试时按原状记录。

## 本席实读与签署

工作令 §31 的 16 项本项目规范与 12 项 MA/Mne 材料均以本席原生完整返回确认。MA 采用 1.1-r10.359，审阅包内 FULL-RULES.md 为同版十五份全文。表内给整文件双指纹、实读切片与原生序号，局部材料另外核所列行。

| 序 | 来源与固定版 | 实际原件 | 整件 Blob / SHA | 亲读窗 B/LF/CR/TAB · SHA | 本席返回序号 |
| --- | --- | --- | --- | --- | --- |
| 1 | MyOS2 4196f1a33f6c | agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md | ddc6117ded77 / 199d80aca4e3 | L1–610 · 90690/610/0/0 · 199d80aca4e3 | 39/44/49 |
| 2 | MyOS2 4196f1a33f6c | agent-workspace/README.md | 1deef3891013 / 3eacc59b473a | L1–52 · 4893/52/0/0 · 3eacc59b473a | 49/54 |
| 3 | MyOS2 4196f1a33f6c | agent-workspace/conventions.md | ca21465d1319 / 78cf52c177ed | L1–63 · 6041/63/0/0 · 78cf52c177ed | 54 |
| 4 | MyOS2 4196f1a33f6c | agent-workspace/tasks/00-gpt-task-protocol-v2.md | ebb0e304cf48 / 3a38f239f4a8 | L1–117 · 10239/117/0/0 · 3a38f239f4a8 | 54 |
| 5 | MyOS2 4196f1a33f6c | agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md | 4d22d565ab9e / 87611ad53e68 | L1–108 · 9294/108/0/0 · 87611ad53e68 | 54 |
| 6 | MyOS2 4196f1a33f6c | agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md | a0156f00594d / 9fbdaf9a174b | L1–41 · 3542/41/0/0 · 9fbdaf9a174b | 54/59 |
| 7 | MyOS2 4196f1a33f6c | agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md | 9a8b0d039cef / 3c4665950f27 | L1–45 · 3392/45/0/0 · 3c4665950f27 | 59 |
| 8 | MyOS2 4196f1a33f6c | agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md | 2dd70d822b3b / a60f26834a71 | L1–79 · 6281/79/0/0 · a60f26834a71 | 59 |
| 9 | MyOS2 4196f1a33f6c | agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md | 3b92828411e5 / 4170527390d2 | L1–68 · 6476/68/0/0 · 4170527390d2 | 59 |
| 10 | MyOS2 4196f1a33f6c | agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md | ae8f04daa248 / e2f8e1ad062d | L1–58 · 4821/58/0/0 · e2f8e1ad062d | 59 |
| 11 | MyOS2 4196f1a33f6c | agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md | c84b0e04c524 / 256e51a561a5 | L1–65 · 5479/65/0/0 · 256e51a561a5 | 59 |
| 12 | MyOS2 4196f1a33f6c | agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md | a66d24912f6f / 94610f2cbccc | L1–68 · 7060/68/0/0 · 94610f2cbccc | 59/64 |
| 13 | MyOS2 4196f1a33f6c | agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md | 9ad1f8667620 / b48ecd092860 | L1–140 · 15159/140/0/0 · b48ecd092860 | 64 |
| 14 | MyOS2 4196f1a33f6c | agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md | 5f2b12f75534 / 078c013e797e | L1–59 · 4714/59/0/0 · 078c013e797e | 64 |
| 15 | MyOS2 4196f1a33f6c | agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md | 56dddd4d796d / 15df133f06ce | L1–67 · 10466/67/0/0 · 15df133f06ce | 64/69 |
| 16 | MyOS2 4196f1a33f6c | agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md | 968a986742bb / 5663f6a293fe | L1–122 · 14981/122/0/0 · 5663f6a293fe | 69 |
| 17 | Meta-Agent 016ab9422da4 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/06-independent-design/49-common-guidance-1.1-r10.359-release.md | 5118bd5f0696 / 747381e11a89 | L1–17 · 3703/17/0/0 · 747381e11a89 | 69 |
| 18 | Meta-Agent 590e4eb16508 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/04-pack.md | adf45318ba17 / d93ef66c34dc | L1–35 · 8179/35/0/0 · d93ef66c34dc | 69/74 |
| 19 | Meta-Agent 590e4eb16508 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/05-distribution.md | a2ba14792c3d / 2895ff5b585b | L1–33 · 4787/33/0/0 · 2895ff5b585b | 74 |
| 20 | Meta-Agent b234c6c91a2e | current/behavior-guidance-entry.md | 881fd8c1076e / b6f90a7ded46 | L1–49 · 5777/49/0/0 · b6f90a7ded46 | 74 |
| 21 | Meta-Agent b234c6c91a2e | agent-guidance/model-registry.md | 0924de22a54d / d028276fd654 | L1–94 · 18054/94/0/0 · d028276fd654 | 74/79 |
| 22 | Mnemosyne 273f02080353 | README.md | 03e50b9c9723 / 6470d9888f7e | L1–44 · 9030/44/0/0 · 6470d9888f7e | 79 |
| 23 | Mnemosyne 273f02080353 | commands/receive-mnemosyne-handoff.md | 4db4a5ceaaff / 27c9c8ae49f3 | L1–86 · 5563/86/0/0 · 27c9c8ae49f3 | 79 |
| 24 | Mnemosyne 273f02080353 | current/human-approved-spec.md | 058bdbbe3ccb / 6565dda20b88 | L186–205 · 3366/20/0/0 · 2bdde7d5727a | 79 |
| 25 | Mnemosyne 273f02080353 | notes/registries/project-research-display-name-registry-v0.1.md | 725d789916fb / 44623fc0b5cd | L445–595 · 14228/151/0/0 · cac638b16b60 | 79/84 |
| 26 | MA 审阅包 1.1-r10.359 | 07-review-kit.tar.gz!README.md | 674f0eddb672 / 2022395d8ee4 | L1–19 · 2607/19/0/0 · 2022395d8ee4 | 84 |
| 27 | MA 审阅包 1.1-r10.359 | 07-review-kit.tar.gz!archive/agent-guidance/norm-candidates/README.md | bf1aa1bcdd26 / 8a04c2610fe0 | L1–94 · 7073/94/0/0 · 8a04c2610fe0 | 84 |
| 28 | MA 审阅包 1.1-r10.359 | 07-review-kit.tar.gz!FULL-RULES.md | f418cf329390 / c875594cc212 | L1–572 · 103946/572/0/0 · c875594cc212 | 84/89/94/99 |

实际原件的本席完整返回如下。AD229 另在序号 147 补读 L648–682。I229 为其中 L87–868 的完整原件。读账 28 项、13 段，末段 99，其后序号 104 核认全部分段。

| 原件 | 物理行与本席返回序号 |
| --- | --- |
| C300 | L1–261（118），L262–516（123） |
| AD229 | L1–215（130），L216–477（135），L478–868（140） |
| K229 | L1–183（147） |
| I230 | L1–219（161），L220–465（166），L466–677（187） |

本席 P13 用签署前实际 token_count 序号 309，UTC 2026-12-20T19:19:23.631Z，原生 JSON 行去尾 SHA 5c91f46648bc。累计输入 4750730（含缓存 4417735），输出 30133（含推理 5771），合计 4780863。截至该事件单次输入峰值 241307，报告窗口 258400。

合同设计签署　MYOS2-LEAD-002-CODEX-DESIGN-231　01a294dc-14b7-72f2-9268-c051c0c60b4e　gpt-6.2-astra / max　UNATTESTED　2026-12-21T03:20:19.732141+08:00（上海）。
