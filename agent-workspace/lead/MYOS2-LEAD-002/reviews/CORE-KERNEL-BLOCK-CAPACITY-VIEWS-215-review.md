---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
record_type: adopted_independent_review
produced_by: MYOS2-A-X16
evidence_class: 固定发表回读、独审原件与设计交接
status: final
publication_assignment: MYOS2-A-X16（流程核验、采纳和发表）
model_per_owner: gpt-6.3-astra / ultra
backend_attestation: UNATTESTED
date: '2026-12-19'
date_timezone: Asia/Shanghai
base_snapshot: time @ a039d9803ade（短12）
source_pin_short12: a039d9803ade
phase: 2
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/285-kernel-block-capacity-views-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/kernel-block-capacity-views.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/kernel-block-capacity-views-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/evidence.md
open_questions:
- R214-01 在本轮 T 展开四个操作数，并分别注明物理槽和经 const 头指针访问的 C 左值、取址类型、读值与 int 返回。
- R214-02 为 E 的十二个简表逐项注明自己的省略字段与全件键，沿两路原动作和状态重算。
- R215-01 从 ERR 的宏表达式复核 A、B 各七个 macro_result，分别登记 int 比较值和 bool 函数返回。
- R215-02 按 C02 的事件和 GH 定义，将 T 中的包装器参数与内部查询参数分别归属。
- R215-03 从旧批实际技术登记复核 64 个来源和字段路径，补 U197-01 的原记录，校正 U209-01 等授权、阻断与见证字段的分类。
- R215-04 给 T 的补正摘要和本批新增技术门逐断言补当批有值来源，分开历史要求、当批证据和原件交叉核对。
- 65 项技术待证各依本人原登记所需的授权和同实例证据重开。
followup_id: CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215
role_instances:
  coordinator:
    task_id: 01a2774a-a608-7312-9911-47c115a34886
    canonical: MYOS2-A-X16
    client_model: gpt-6.3-astra
    client_effort: ultra
    backend_attestation: UNATTESTED
  author:
    task_id: 01a28e9e-51c4-7ad3-951b-80f1fa028263
    canonical: MYOS2-LEAD-002-CODEX-EXEC-75
    client_model: gpt-6.2-sol
    client_effort: max
    backend_attestation: UNATTESTED
  review:
    task_id: 01a28eb9-aac8-7c22-9a5c-09bd0269b5f1
    canonical: MYOS2-LEAD-002-CODEX-REVIEW-215
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
  design:
    task_id: 01a28ed0-f5b2-7912-a5d2-42aa5d2d8035
    canonical: MYOS2-LEAD-002-CODEX-DESIGN-216
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
author: MYOS2-LEAD-002-CODEX-EXEC-75
independent_review_by: MYOS2-LEAD-002-CODEX-REVIEW-215
successor_design_by: MYOS2-LEAD-002-CODEX-DESIGN-216
published_by: MYOS2-A-X16
reviewed_exec_short12: db74f81d30f9
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
author_P6: 6/6/0
independent_recheck_P6: 6/6/0
independent_report_sha256_short12: f32bd6017059
designed_contract_sha256_short12: 630dbcf04ae1
D00:
- R214-01
- R214-02
- R215-01
- R215-02
- R215-03
- R215-04
closed_items:
- R211-02
actual_exec_G04: PASS
lead_G04_at_publication: PENDING_POST_PUBLICATION
full_local_P9: NOT_RUN
---

# 第215批独立技术裁定与主线采纳

215 固定容量、字段写入和条件扫描的有界模型通过，正式文档退回。每图 64/36/28/36，样本 24/13/11/13。签闭 R211-02，续开 R214-01/02，新开 R215-01 至 R215-04。审后 89/6/65，共 160 项。

具名独审原件供 MYOS2-A-X16 核稿采纳。

MYOS2-LEAD-002-CODEX-EXEC-75 已完成本人 G04 并 STOP_WRITING。[唯一作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7868840967)

技术裁定原文由 MYOS2-LEAD-002-CODEX-REVIEW-215 提交。MYOS2-A-X16 核验版本、署名及范围后采纳。MYOS2-LEAD-002-CODEX-DESIGN-216 提交[后继合同](../286-kernel-list-range-dequeue-contract.md)。

以下为独审原件，SHA-256 短12 为 `f32bd6017059`。

---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215
batch: 215
record_type: independent_technical_review
evidence_class: 阶段 2 固定源码、发表原件、原始讨论及按案复算
produced_by: gpt-6.2-astra
authored_by: MYOS2-LEAD-002-CODEX-REVIEW-215
reviewer_task_id: 01a28eb9-aac8-7c22-9a5c-09bd0269b5f1
client_model: gpt-6.2-astra
client_reasoning_effort: max
model_per_owner: gpt-6.2-astra / max
backend_attestation: UNATTESTED
subscription: existing
publication_assignment: MYOS2-A-X16
phase: 2
date: '2026-12-19'
date_timezone: Asia/Shanghai
reviewed_at: '2026-12-19T22:58:44+08:00'
status: final
base_snapshot: refs/remotes/origin/time @ a039d9803ade
source_pin_short12: a039d9803ade
lead_release_short12: 37b5348b63c1
exec_parent_short12: ab5082b86f47
reviewed_exec_short12: db74f81d30f9
reviewed_author: MYOS2-LEAD-002-CODEX-EXEC-75
reviewed_author_task_id: 01a28e9e-51c4-7ad3-951b-80f1fa028263
author_frozen_P6: 6/6/0
independent_recheck_P6: 6/6/0
actual_author_G04: PASS
actual_author_G04_at: '2026-12-19T22:33:00+08:00'
actual_author_G04_marker: https://github.com/08822407d/MyOS2/pull/17#issuecomment-7868840967
author_stop: true
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
D00:
- R214-01
- R214-02
- R215-01
- R215-02
- R215-03
- R215-04
closed_this_review:
- R211-02
author_215_freeze:
- 88
- 3
- 65
review_215_disposition:
- 89
- 6
- 65
full_local_P9: NOT_RUN
runtime: NOT_RUN
inputs_read:
- Owner 本窗原令及工作令、本人 28 项规范实读、正式派单和停笔原件
- 285 与同提交 214 独审采纳及检查点、215 正式发表六件、两次 G04 与原 PR
- 固定容量、设备登记、访问类型和 hlist 原定义，历史签署、分时台账及每个限定 ID 的原件
open_questions:
- R214-01 在本轮 T 展开四个操作数，并分别注明物理槽和经 const 头指针访问的 C 左值、取址类型、读值与 int 返回。
- R214-02 为 E 的十二个简表逐项注明自己的省略字段与全件键，沿两路原动作和状态重算。
- R215-01 从 ERR 的宏表达式复核 A、B 各七个 macro_result，分别登记 int 比较值和 bool 函数返回。
- R215-02 按 C02 的事件和 GH 定义，将 T 中的包装器参数与内部查询参数分别归属。
- R215-03 从旧批实际技术登记复核 64 个来源和字段路径，补 U197-01 的原记录，校正 U209-01 等授权、阻断与见证字段的分类。
- R215-04 给 T 的补正摘要和本批新增技术门逐断言补当批有值来源，分开历史要求、当批证据和原件交叉核对。
- 65 项技术待证各依本人原登记所需的授权和同实例证据重开。
---

# 第 215 批块设备容量、inode 大小与条件扫描独立审查

**技术裁定 PASS_BOUNDED_SOURCE_MODEL。正式裁定 RETURN_DOCUMENTATION。** 固定夹具的字段写入、两种字节观察、分支和各函数返回均可复演。签闭 R211-02，续开 R214-01、R214-02，新开 R215-01 至 R215-04。作者冻结为 88 项已闭文档、3 项开放文档、65 项技术待证。本审为 **89 / 6 / 65，共 160 个限定 ID**。本审的技术通过范围是固定输入下的值与控制流。宏中间表达式类型、正文参数归属和分项出处按下列文档问题处置。

## 执行依据、原件与停笔

Owner 在 X16 的原生轮 01a28dbb-f36d-7af1-837b-1b74b87df415 恢复本窗口。本人按工作令第 31 条接受第 215 批独审，实际派单绑定 MYOS2-LEAD-002-CODEX-REVIEW-215，原生任务 01a28eb9-aac8-7c22-9a5c-09bd0269b5f1，可见 gpt-6.2-astra / max，后端 UNATTESTED。作者 MYOS2-LEAD-002-CODEX-EXEC-75 的独立原生任务为 01a28e9e-51c4-7ad3-951b-80f1fa028263，可见 gpt-6.2-sol / max。主线 X16 负责采纳和远端发表。本审亲读 28 项规约、13 段，逐段确认至末段。本人只在独审私有区留下签署与复核凭据。

从主线提交 37b5348b63c1 取 285 合同、同轮 214 裁定与检查点。214 原笔共 46,221 字节、339 LF，SHA-256 短 12 为 d3e6b8bd40ba。公开采纳件内逐字出现一次，嵌入偏移 +91 行。已核独审签署、X16 外签及同次发表。[285 合同](https://github.com/08822407d/MyOS2/blob/37b5348b63c1/agent-workspace/lead/MYOS2-LEAD-002/285-kernel-block-capacity-views-contract.md#L763-L780) [214 具名裁定与采纳](https://github.com/08822407d/MyOS2/blob/37b5348b63c1/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-HLIST-MEMBERSHIP-214-review.md) [214 检查点](https://github.com/08822407d/MyOS2/blob/37b5348b63c1/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-19-hlist-membership214-reviewed-block-capacity-views215.md)

执行提交 db74f81d30f9 的唯一父提交为 ab5082b86f47。逐条比较两棵树的非目录条目，旧 2,614 条的模式、路径、类型与对象均相同，仅新增本批六件，共 2,620 条。按 Git 原 Blob、活动分支 Contents、固定提交 Contents 和独立 Blob API 逐字比对九件。D、E 的两种 Contents 另取原始响应字节，分别复核四份私有原件。下表 SHA-256 和 Git Blob 均取短 12。

| 成品或原件 | 字节 | LF | Git Blob | SHA-256 |
| --- | --- | --- | --- | --- |
| M 交付索引 | 20948 | 246 | 3c555792fc49 | 90559be2ca68 |
| T 正文 | 28977 | 363 | d4b45de10e8d | 626905dab866 |
| A YAML 图 | 198386 | 997 | e4e68921edce | ebb26c94906d |
| B DOT 图 | 205773 | 966 | 4df985434574 | 563ce91fd1d7 |
| D 待证与补正 | 1721828 | 4930 | a7db623e07f0 | 57a495c5ff25 |
| E 引文与证据 | 1188993 | 4772 | ae77a65ab32c | 4c47b32963b6 |
| 285 合同 | 70049 | 1040 | 88b176c2957b | cdad2bb81e0c |
| 214 采纳件 | 50279 | 430 | 31535ef4d036 | 1048e946d243 |
| 214 检查点 | 11292 | 182 | 6c9f1e52c3ae | 62423f1072f0 |

作者 G00 在上海 22:05:36，PR16 / PR17 的讨论分别为 52 / 431，标记正 572、应缺 1,102。X16 的执行 G04 在 22:32:05。作者 G04 在 22:33:00，停笔签署在 22:33:52.797205。本人核到停笔所引证据 SHA-256 短 12 为 f457efe483fa，并从原 PR 另读两路 PR 元数据、讨论、行内评论和 reviews 至各自空页。PR16 讨论页为 52、0，PR17 为 100、100、100、100、32、0。两处行内评论均为空，reviews 分别为 1、0 和 30、0。作者交付标记仅命中一次，正标记 573、应缺标记 1,101。原有讨论与两处 G04 的归属、原文和时间一致。[作者正式交付](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7868840967) [214 采纳与 215 放行](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7868439938) [主线导航](https://github.com/08822407d/MyOS2/pull/16#issuecomment-7868442863)

P3 以 origin/time 的 a039d9803ade 为固定源码。直接 origin/master 为 265f8a5a04cd，历史 master 为 e8e60cd19540。M L169–184 的编译选项、panic CPU 读取两处哨兵已回固定对象。活动 PR 所报 base 元数据为 de3bb1df906a，单列于上述实际远端 ref 之外。P1 六件公开标识和绝对私有路径检查通过，P5 作者及本审身份、档位、阶段、固定源与公开元信息已核。P8 保留作者签交、发表、作者回读、停笔及独审签署五个时点。P9 与项目运行均为 NOT_RUN。

## 两种容量写法与实际取边

GH L35–43 从 G.part0 取 B0，仅给 B0.bd_nr_sectors 赋值。PC L93–99 的静态 helper 接收指定块设备，先按 loff_t 移位后写对应 inode.i_size，再写该块设备的扇区数。两次写之间可观察到不同的旧、新值。GHd L199–213 分别读起始扇区、扇区数、按数换算的字节和 G.part0 的容量。FS L801–803 读取 inode 自身大小。固定模型按扇区 512 字节和可表示的有符号 loff_t 计算。[整盘赋值](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/genhd.c#L35-L43) [直接设置](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/part_core.c#L93-L99) [四个扇区访问器](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/block/genhd.h#L199-L213) [inode 读写](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L801-L812)

登记夹具从 device_add 返回、局部 int ret 已存 −22 处开始。入口 G.major=8、first_minor=3、minors=16，ddev 为 &B0.bd_device，dev_t 为 8×2²⁰+3=8388611。BD L153–155 依次给 B0.bd_dev、I0.i_rdev、I0.i_ino 赋相同设备号，末项字段类型为 ulong。GH L113 测整盘扇区数。非零时 GH L114 调包装器，包装器内部 GH L56 形成 dev_t 与 mode 的查询。普通结果 &Q 返回扫描 int 0，错误 ERR_PTR(−ENXIO) 经 PTR_ERR 返回 long −6，再形成扫描 int −6。GH L114 弃用扫描返回，GH L117 返回原 int −22。对并列实参只核求值依赖。[登记后缀](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/genhd.c#L108-L117) [登记三笔写](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/bdev.c#L151-L157) [包装器的运行路径](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/genhd.c#L46-L61) [设备号形成](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/kdev_t.h#L7-L12) [错误值和函数返回类型](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/err.h#L15-L39)

每案重新从 GH、PC、GHd、FS、BD 及所给入口构造状态，独立解码 A 的邻接与 B 的 DOT 有向箭头和逐案属性。B 的节点、方向与值均从文本取，未运行 Graphviz。四元组顺序为起始扇区 / 扇区数 / 据扇区数算出的字节 / inode 字节。

| 案 | B0 | P | 查询 | 扫描 int | 登记 int | 依序取边 | 准备写 / 同值 | 快照 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| W01 | 7/4/2048/3072 | 11/3/1536/17 | &Q | 0 | -22 | E1 E2 E4 E5 E7 | 0/0 | 2 |
| W02 | 7/0/0/3072 | 11/3/1536/17 | 未调用 | 未调用 | -22 | E1 E2 E3 | 1/0 | 3 |
| W03 | 7/1/512/3072 | 11/3/1536/17 | &Q | 0 | -22 | E1 E2 E4 E5 E7 | 1/0 | 3 |
| W04 | 7/33/16896/3072 | 11/3/1536/17 | ERR_PTR(-ENXIO) | -6 | -22 | E1 E2 E4 E6 E8 | 1/0 | 3 |
| W05 | 7/0/0/0 | 11/3/1536/17 | 未调用 | 未调用 | -22 | E1 E2 E3 | 2/0 | 4 |
| W06 | 7/17179869185/8796093022720/8796093022720 | 11/3/1536/17 | ERR_PTR(-ENXIO) | -6 | -22 | E1 E2 E4 E6 E8 | 2/0 | 4 |
| W07 | 7/4/2048/3072 | 11/16/8192/8192 | &Q | 0 | -22 | E1 E2 E4 E5 E7 | 2/0 | 4 |
| W08 | 7/7/3584/3584 | 11/3/1536/17 | &Q | 0 | -22 | E1 E2 E4 E5 E7 | 3/1 | 5 |

每图八条边的到达数依次为 8、8、8、8、6、6、4、2，实取数为 8、8、2、6、4、2、4、2。64 格中 36 格实取、28 格为零，共 36 次。逐案核见证中的取边次序、是否曾到达源节点、测试、事件范围、内返归属和外层丢弃。E 的两套 W02、W04、W07 全八边样本各 24 格、13 个实取格、11 个零格、13 次取边。两图 W 准备各 40 个事件、12 写、1 同值，登记各 194 个事件、24 写、无同值。28 个快照各有 9 个外部观察返回，共 252。W06 大数换算为 8,796,093,022,720 字节，W07 只改分区，W08 第二次写 B0 的 7→7 确实执行。M 的八个分母行及 T 的八案数表已和两图逐案复算对照。[A 全格与对照](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/facts-and-boundaries.yaml#L877-L997) [B 真实箭头](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/kernel-block-capacity-views-paths.dot#L835-L915) [E 两路样本](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/evidence.md#L4034-L4096) [M 汇总](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/MANIFEST.md#L201-L210)

C01 从公共初态依次整盘置 0、直接置 P 为 9、直接置 B0 为 4、整盘置 5。7 个快照均逐字段复开，20 个准备事件、6 写、6 个异值。终值 B0=7/5/2560/2048，P=11/9/4608/4608。C02 从 W02 准备后状态直接以 &G、FMODE_READ 调包装器，15 个事件、两张快照，直接扫描返回 −6，无登记返回。W02 正常登记跳过包装器，登记返回 −22。两对照均在 W 格分母之外。D 的 U215-01 在两图各六案逐一核了最终对象、观察、完整事件键和实际 W 格。[A 的两项独立对照](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/facts-and-boundaries.yaml#L940-L997) [B 的直接查询](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/kernel-block-capacity-views-paths.dot#L946-L964) [D 的新证据门与见证](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/deferred-findings.yaml#L4917-L4930)

## P2 与 P6 的原字节核验

六个正式标签全部在 E。分别核函数名、原定义、短窗和围栏内容，保留制表符及最后一个 LF。另复开 214 六段原围栏及固定 HL 定义。215 作者冻结与独审重算均为 6/6/0，214 复核亦为 6/6/0。

| E 标签行 | 源码窗 | 字节 | LF | TAB | SHA-256 短 12 |
| --- | --- | --- | --- | --- | --- |
| 3965 | GH:41 | 32 | 1 | 1 | 943a70e0e57c |
| 3976 | PC:96-97 | 96 | 2 | 2 | df2846d20967 |
| 3988 | GHd:208 | 56 | 1 | 2 | 0e765793a24d |
| 3999 | GHd:212 | 39 | 1 | 2 | 5063f0200900 |
| 4010 | GH:112-114 | 103 | 3 | 4 | 4a975e157b60 |
| 4023 | GH:56-60 | 132 | 5 | 6 | 0622bc0c4b83 |

214 原 E 标签位于 L2246、2257、2266、2275、2284、2291，六个含行尾摘要依次为 052861c8a615、37fe573a6958、219f09e3e1f0、e0d758a9ef30、a6d0f193f4f7、cff0438ff091。逐件对来源版本的固定 Blob 和内容摘要、每个源窗的实际行、字节、LF、内容摘要及来源类型编码做机械比对。M/T/A/B/D/E 的版本数为 25/23/15/15/156/172，窗数为 42/224/102/102/4220/3143，本件消费键数为 46/24/400/400/253/605。字节相合，来源是否实际承载相应断言另依下列各项裁定。[六段正式引文](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/evidence.md#L3961-L4032)

## 三项旧文档的具名处置

**R211-02 本次签闭。** 对 D L4845–4881 与 E L4106–4142 各自的 37 个位置，分别从 M213 八处、T213 二十九处原索引和原消费行逆查。两件各自把 A213 案键的七字节原字作为直接证，把同一键对相邻 result 的作用登记为导航，再从 A 有值 result 与 B 有值 case 独立提取各处点名的字段。旧 D 能证明的 evidence_projection 与新 D 的直接取字、E 回核均有单独出处。冻结声明沿原词保留。下表每行都是两条独立消费关系。

| 序 | 案 | 旧索引 / 旧消费 | A 键 / A 值 / B 值 | E214 索引 / 行 | D214 索引 / 行 | D215 / E215 |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | W01 | M213:136 / M213:207 | 2608 / 2609 / 2604 | 1850 / 2358 | 2853 / 3122 | 4845 / 4106 |
| 2 | W02 | M213:136 / M213:207 | 2641 / 2642 / 2635 | 1851 / 2359 | 2854 / 3123 | 4846 / 4107 |
| 3 | W03 | M213:136 / M213:207 | 2674 / 2675 / 2666 | 1852 / 2360 | 2855 / 3124 | 4847 / 4108 |
| 4 | W04 | M213:136 / M213:207 | 2707 / 2708 / 2697 | 1853 / 2361 | 2856 / 3125 | 4848 / 4109 |
| 5 | W05 | M213:136 / M213:207 | 2762 / 2763 / 2750 | 1854 / 2362 | 2857 / 3126 | 4849 / 4110 |
| 6 | W06 | M213:136 / M213:207 | 2811 / 2812 / 2797 | 1855 / 2363 | 2858 / 3127 | 4850 / 4111 |
| 7 | W07 | M213:136 / M213:207 | 2914 / 2915 / 2898 | 1856 / 2364 | 2859 / 3128 | 4851 / 4112 |
| 8 | W08 | M213:136 / M213:207 | 2947 / 2948 / 2929 | 1857 / 2365 | 2860 / 3129 | 4852 / 4113 |
| 9 | S1 | T213:412 / T213:482 | 2399 / 2400 / 2403 | 1858 / 2366 | 2861 / 3130 | 4853 / 4114 |
| 10 | W01 | T213:412 / T213:482 | 2608 / 2609 / 2604 | 1859 / 2367 | 2862 / 3131 | 4854 / 4115 |
| 11 | W02 | T213:412 / T213:482 | 2641 / 2642 / 2635 | 1860 / 2368 | 2863 / 3132 | 4855 / 4116 |
| 12 | C01 | T213:412 / T213:482 | 2964 / 2965 / 2944 | 1861 / 2369 | 2864 / 3133 | 4856 / 4117 |
| 13 | C02 | T213:412 / T213:482 | 2974 / 2975 / 2952 | 1862 / 2370 | 2865 / 3134 | 4857 / 4118 |
| 14 | S0 | T213:419 / T213:495 | 1611 / 1612 / 1617 | 1863 / 2371 | 2866 / 3135 | 4858 / 4119 |
| 15 | S1 | T213:420 / T213:496 | 2399 / 2400 / 2403 | 1864 / 2372 | 2867 / 3136 | 4859 / 4120 |
| 16 | S2 | T213:421 / T213:497 | 2463 / 2464 / 2465 | 1865 / 2373 | 2868 / 3137 | 4860 / 4121 |
| 17 | S3 | T213:422 / T213:498 | 2508 / 2509 / 2508 | 1866 / 2374 | 2869 / 3138 | 4861 / 4122 |
| 18 | S4 | T213:423 / T213:499 | 2553 / 2554 / 2551 | 1867 / 2375 | 2870 / 3139 | 4862 / 4123 |
| 19 | S3 | T213:425 / T213:502 | 2508 / 2509 / 2508 | 1868 / 2376 | 2871 / 3140 | 4863 / 4124 |
| 20 | S4 | T213:425 / T213:502 | 2553 / 2554 / 2551 | 1869 / 2377 | 2872 / 3141 | 4864 / 4125 |
| 21 | W01 | T213:427 / T213:508 | 2608 / 2609 / 2604 | 1870 / 2378 | 2873 / 3142 | 4865 / 4126 |
| 22 | W02 | T213:428 / T213:509 | 2641 / 2642 / 2635 | 1871 / 2379 | 2874 / 3143 | 4866 / 4127 |
| 23 | W03 | T213:429 / T213:510 | 2674 / 2675 / 2666 | 1872 / 2380 | 2875 / 3144 | 4867 / 4128 |
| 24 | W04 | T213:430 / T213:511 | 2707 / 2708 / 2697 | 1873 / 2381 | 2876 / 3145 | 4868 / 4129 |
| 25 | W05 | T213:431 / T213:512 | 2762 / 2763 / 2750 | 1874 / 2382 | 2877 / 3146 | 4869 / 4130 |
| 26 | W06 | T213:432 / T213:513 | 2811 / 2812 / 2797 | 1875 / 2383 | 2878 / 3147 | 4870 / 4131 |
| 27 | W07 | T213:433 / T213:514 | 2914 / 2915 / 2898 | 1876 / 2384 | 2879 / 3148 | 4871 / 4132 |
| 28 | W08 | T213:434 / T213:515 | 2947 / 2948 / 2929 | 1877 / 2385 | 2880 / 3149 | 4872 / 4133 |
| 29 | W01 | T213:436 / T213:518 | 2608 / 2609 / 2604 | 1878 / 2386 | 2881 / 3150 | 4873 / 4134 |
| 30 | W02 | T213:436 / T213:518 | 2641 / 2642 / 2635 | 1879 / 2387 | 2882 / 3151 | 4874 / 4135 |
| 31 | W04 | T213:436 / T213:518 | 2707 / 2708 / 2697 | 1880 / 2388 | 2883 / 3152 | 4875 / 4136 |
| 32 | W05 | T213:436 / T213:518 | 2762 / 2763 / 2750 | 1881 / 2389 | 2884 / 3153 | 4876 / 4137 |
| 33 | W07 | T213:436 / T213:518 | 2914 / 2915 / 2898 | 1882 / 2390 | 2885 / 3154 | 4877 / 4138 |
| 34 | W06 | T213:437 / T213:519 | 2811 / 2812 / 2797 | 1883 / 2391 | 2886 / 3155 | 4878 / 4139 |
| 35 | W08 | T213:437 / T213:519 | 2947 / 2948 / 2929 | 1884 / 2392 | 2887 / 3156 | 4879 / 4140 |
| 36 | C01 | T213:439 / T213:523 | 2964 / 2965 / 2944 | 1885 / 2393 | 2888 / 3157 | 4880 / 4141 |
| 37 | C02 | T213:439 / T213:523 | 2974 / 2975 / 2952 | 1886 / 2394 | 2889 / 3158 | 4881 / 4142 |

T214 L1088–1102 的索引与 L1165–1179 的 15 个正文位置已逐一核对。D L4883–4897、E L4150–4164 各自只把实际调用的定义列为直证。两图分别有 10 次 singular、4 次 empty、1 次 move。短路的右比较逐次按实际有无读数核对，最后两次来自独立 S1。迁移取 A214 L925–933、B214 L891–899 的第 29–37 步，从 &J、&K 入口重算 &K.first 的 NULL→&C、&C.pprev 的 &J.first→&K.first、&J.first 的 &C→NULL，末步返回 void。整案其余 56 步单独保留。上述判闭针对旧 74 条关系及 15 个调用位置。T215 自己对当批结果的出处另列 R215-04。[本项合同及十五个范围](https://github.com/08822407d/MyOS2/blob/37b5348b63c1/agent-workspace/lead/MYOS2-LEAD-002/285-kernel-block-capacity-views-contract.md#L859-L930) [D 的 37 条与十五个实际调用](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/deferred-findings.yaml#L4845-L4897) [E 的独立 37 条及调用](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/evidence.md#L4106-L4164)

历史交叉项已复核。211 的五处 dcache 消费逐源窗重开，W02/W03 每图分别消费 14/27 条传播事件，各路七个旧见证，W04 的 −12 从夹具给定回调原位追到外层。212 两图各四处导航、E 两组 26+3 条关系、每路各六案 errno 和 27 个样本均保持原时点用途。213 每案各九格，八案两图的实际取边依次 5、5、5、11、9、24、5、4。两路时序各八段独立取 6、8、22、32、41、8、5、12 条，跨号 W04/W07 复开 T213 L482。R213-02 签闭原证的 690 个写事件每图重算为 595 个旧值可比、25 个分配前旧值未明、70 个首次赋值。[既有关系与时序](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/evidence.md#L4197-L4375) [前批签闭与分母](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/evidence.md#L4420-L4609)

**R214-01 续开。** 四次真正传入 READ_ONCE 的表达式均为 h->first。J/K 的读值依次为 &C、NULL、NULL、&C，取反 int 依次为 0、1、1、0。D L4899–4902、E L4172–4175 保留旧 T 原句作为历史引述，修正了宏实参拼写。T L363 只写表达式和四个 int，没有分别列出四个头指针、绑定字段、宏内地址及实际读值，未完成 C285 L933 对 T 的逐层要求。另有一处合同字面与固定源码须同校。实体 J.first 的字段声明为 HList_s *，对可写实体直接取 &J.first 得 HList_s **。HL 的形参为 const HList_hdr_s *，故 C 表达式 h->first 的左值类型为 HList_s * const，RO 中 &(h->first) 在强制转换前为 HList_s * const *，加载出的指针值为 HList_s *。D/E 的“宏内字段地址”记为 HList_s **，把物理槽的直接取址类型移到有 const 的表达式路径。签闭须在四组逐一分开表达式、实体字段、实际取址、加载及返回，同时修正合同用语的歧义。[有 const 的头指针](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/hash_list.h#L118-L121) [字段声明](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/hash_list_types.h#L8-L10) [宏内取址](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/rwonce.h#L45-L52) [四组宏记录](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/deferred-findings.yaml#L4899-L4902) [T 的实际复述](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/kernel-block-capacity-views.md#L361-L363)

**R214-02 续开。** D 的十二个完整见证均可独立复演。每图六案原有 85 步、旧摘录 54 步、省略 31 步。下列实际数、旧收录数及旧缺步号来自各自 A214、B214 的动作及旧 D214 原行。三 W 案每图各七格，逐案五个实取、两个零格。

| 图 | 案 | 全步 | 旧收录 | 旧省略步号 | W 格 | 本轮 D / E |
| --- | --- | --- | --- | --- | --- | --- |
| A214 | S3 | 9 | 6 | 1,3,5 | 0 | 4904 / 4183 |
| A214 | S4 | 9 | 7 | 1,5 | 0 | 4905 / 4184 |
| A214 | S5 | 10 | 8 | 1,7 | 0 | 4906 / 4185 |
| A214 | W04 | 19 | 11 | 1,2,5,6,8,10,12,15 | 7 | 4907 / 4186 |
| A214 | W06 | 19 | 11 | 1,2,5,6,8,10,12,15 | 7 | 4908 / 4187 |
| A214 | W07 | 19 | 11 | 1,2,5,6,8,10,12,15 | 7 | 4909 / 4188 |
| B214 | S3 | 9 | 6 | 1,3,5 | 0 | 4910 / 4189 |
| B214 | S4 | 9 | 7 | 1,5 | 0 | 4911 / 4190 |
| B214 | S5 | 10 | 8 | 1,7 | 0 | 4912 / 4191 |
| B214 | W04 | 19 | 11 | 1,2,5,6,8,10,12,15 | 7 | 4913 / 4192 |
| B214 | W06 | 19 | 11 | 1,2,5,6,8,10,12,15 | 7 | 4914 / 4193 |
| B214 | W07 | 19 | 11 | 1,2,5,6,8,10,12,15 | 7 | 4915 / 4194 |

E L4183–4194 的十二个简表均提供“215补正全文”回到 D，也提供原图完整事件、状态的键。简表实际省掉 D 的完整事件数组、状态对象和实际 W 格内容，却逐行填 omitted_fields=[]、omitted_steps=[]。这两个空列准确描述 D 的全步投影，E 自身没有单列本简表的省略字段，C285 L963 对另给简表有明确要求。签闭条件为十二行分别标记 D 全步投影与 E 简表的字段作用域，并实际取回两图事件与状态。[十二个见证及简表规则](https://github.com/08822407d/MyOS2/blob/37b5348b63c1/agent-workspace/lead/MYOS2-LEAD-002/285-kernel-block-capacity-views-contract.md#L945-L965) [D 十二份全步见证](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/deferred-findings.yaml#L4904-L4915) [E 的十二个简表](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/evidence.md#L4178-L4194)

## 本批新开文档及判闭条件

**R215-01 本批新增开放文档。** 两图把 IS_ERR_VALUE 的 macro_result 类型填 bool。A 的直接位置为 L602、667、706、779、823、870、986，B 为 L590、647、682、747、787、830、955。每图六个非零 W 案和独立 C02 共七处。ERR L18–20 展开为两个 size_t 的关系比较 >=，C 关系运算结果为 int 0 或 1。ERR L36–39 的 IS_ERR 才按函数返回类型转换为 bool，TYP L46 将 bool 定义为 _Bool。普通 &Q 与错误指针两条分支的真值正确，long −6 和包装器 int −6 也正确。签闭须从两份冻结事件逐项分开比较结果与函数返回，核普通、错误、独立 C02 的索引与实际复述。[ERR 比较与函数返回](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/err.h#L15-L39) [bool 定义](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/types.h#L46-L46) [A 普通分支实例](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/facts-and-boundaries.yaml#L601-L604) [B 独立 C02 实例](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/kernel-block-capacity-views-paths.dot#L954-L957)

**R215-02 本批新增开放文档。** T L350 把 dev_t 8388611、fmode_t 1 写成 C02 调用 disk_scan_partitions 的实参。GH L46 的第一个形参是 gendisk_s *disk，C285 L838 给出 &G；到 GH L56 才以 disk_devt(disk)、mode 调 blkdev_get_by_dev。A L978/L982、B L947/L951 分别载有外层调用和内层查询的实际参数。签闭须逐行区分包装器的 &G/1、查询的 8388611/1、查询指针、long 和两层 int，继续保留 C02 无登记返回、W02 未调用。[T 的 C02 陈述](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/kernel-block-capacity-views.md#L349-L350) [两层不同的调用签名](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/genhd.c#L46-L58) [A 的两次调用](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/facts-and-boundaries.yaml#L977-L983) [B 的两次调用](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/kernel-block-capacity-views-paths.dot#L946-L952)

**R215-03 本批新增开放文档。** 旧 64 个技术 ID 已逐项重新打开。U197-01 的 D L4797 与 E L4732 都把 OD197 L40 指作原技术待证，路径是 source_uses/new_gap_contract/data。L40 的 592 字节内嵌的是合同数据，其中只有 qualified_id 与 reopen_when。实际冻结登记在 197 原 D L251–252 的 new_technical_gaps[0]，L252 为 974 字节、1 LF、SHA-256 短 12 为 44a31fb5f001，登记了 12 个字段，含 status、current_disposition、premises、known、unknown、impact 和两个阻断布尔值。另有 U209-01 的 D L4815 把见证内 H_and_cursor_neighbors.C.next（值 a）列入 individual_gate_fields，漏列原根字段 authority 和两个运行/有界推断的阻断字段。其余原字节保全不消除指定索引的归属缺口。签闭须逐个从 64 个旧 ID 实际技术登记提取原键，分层注明授权、证据、阻断、重开与见证，记录真实缺键及物理行，对 D 与 E 各自重开。计数与原技术门继续有效。[197 合同摘录](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/deferred-findings.yaml#L40-L40) [197 原始技术登记](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/deferred-findings.yaml#L251-L252) [209 的根授权与见证](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/deferred-findings.yaml#L1210-L1210) [D 的 197 指针](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/deferred-findings.yaml#L4797-L4797) [E 的 197 指针](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/evidence.md#L4732-L4732)

**R215-04 本批新增开放文档。** T L363 陈述当批已分别取案名、结果、十五个调用、十二个完整动作补正，并陈述新增 U215-01。T L308 的 historic_items 只列 C285 L859–977、I214 L143–147/L171–179 和 E L4172–4175 的四个宏记录。对来源用途查得前者是“历史状态与判闭条件”，后者是“本次四次宏实参的实物与值”。历史合同与上一批裁定可证要求，四个宏记录可证该四次读取。本轮的 37+37 条有值关系、十五个调用、十二个补正及 U215 门各有不同的已冻实物，T 的这个消费位置缺它们的当批来源和用途。签闭须给各个断言补现行冻结对象键及实际范围，分开历史条件、当批数据与交叉核对。[T 的消费索引](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/kernel-block-capacity-views.md#L308-L308) [T 的复述](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/kernel-block-capacity-views.md#L361-L363) [当批 D 的实际对象](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/deferred-findings.yaml#L4845-L4917) [E 的逐处证据](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/evidence.md#L4106-L4194)

## 逐项台账与适用边界

I214 L183–337 的 155 个限定 ID 逐项回到作者冻结对象、独审裁定原字及公开嵌入行，155 个均唯一。旧批公开审查文件中各 ID 的首个实际出现行也已逐个反查。I206/210/211/212/213/214 在公开件的原笔偏移依次为 +85/+89/+91/+93/+94/+91。保留 211、212、213、214、215 各自作者冻结和独审时点。八个早期限定 ID 的字段层和两项 R205 决定均按原层次读取。D210 的 decision 缺键，D211 有原 decision，历史计数各一次。

| 时点 | 已闭文档 | 开放文档 | 技术待证 | 总数 |
| --- | --- | --- | --- | --- |
| 211 作者冻结 | 77 | 3 | 61 | 141 |
| 211 独审后 | 79 | 4 | 61 | 144 |
| 212 作者冻结 | 79 | 4 | 62 | 145 |
| 212 独审后 | 81 | 5 | 62 | 148 |
| 213 作者冻结 | 81 | 5 | 63 | 149 |
| 213 独审后 | 84 | 5 | 63 | 152 |
| 214 作者冻结 | 84 | 5 | 64 | 153 |
| 214 独审后 | 88 | 3 | 64 | 155 |
| 215 作者冻结 | 88 | 3 | 65 | 156 |
| 215 本人独审 | 89 | 6 | 65 | 160 |

下表采用本次正文的物理行。每个旧 ID 的 D/E 行与原 I214、公开 AD214 按项对应。表中“维持技术待证”保留每个原件各自的授权、对象、证据要求和缺键。本轮独审只对文档补正签闭。

| 限定 ID | 215 独审 | 214 独审原词 | D215 / E215 | I214 / AD214 |
| --- | --- | --- | --- | --- |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-01 | 维持已闭 | 维持已闭 | 4682 / 4617 | 183 / 274 |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-02 | 维持已闭 | 维持已闭 | 4683 / 4618 | 184 / 275 |
| CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173::R173-01 | 维持已闭 | 维持已闭 | 4684 / 4619 | 185 / 276 |
| CORE-KERNEL-PACKED-BCD-174::R174-01 | 维持已闭 | 维持已闭 | 4685 / 4620 | 186 / 277 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-01 | 维持已闭 | 维持已闭 | 4686 / 4621 | 187 / 278 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-02 | 维持已闭 | 维持已闭 | 4687 / 4622 | 188 / 279 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-01 | 维持已闭 | 维持已闭 | 4688 / 4623 | 189 / 280 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-02 | 维持已闭 | 维持已闭 | 4689 / 4624 | 190 / 281 |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-01 | 维持已闭 | 维持已闭 | 4690 / 4625 | 191 / 282 |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-02 | 维持已闭 | 维持已闭 | 4691 / 4626 | 192 / 283 |
| CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183::R183-01 | 维持已闭 | 维持已闭 | 4692 / 4627 | 193 / 284 |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-01 | 维持已闭 | 维持已闭 | 4693 / 4628 | 194 / 285 |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-02 | 维持已闭 | 维持已闭 | 4694 / 4629 | 195 / 286 |
| CORE-KERNEL-ERRNO-NAME-LOOKUP-185::R185-01 | 维持已闭 | 维持已闭 | 4695 / 4630 | 196 / 287 |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-01 | 维持已闭 | 维持已闭 | 4696 / 4631 | 197 / 288 |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-02 | 维持已闭 | 维持已闭 | 4697 / 4632 | 198 / 289 |
| CORE-KERNEL-FAT-ALIAS-CHECKSUM-187::R187-01 | 维持已闭 | 维持已闭 | 4698 / 4633 | 199 / 290 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-01 | 维持已闭 | 维持已闭 | 4699 / 4634 | 200 / 291 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-02 | 维持已闭 | 维持已闭 | 4700 / 4635 | 201 / 292 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-03 | 维持已闭 | 维持已闭 | 4701 / 4636 | 202 / 293 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-01 | 维持已闭 | 维持已闭 | 4702 / 4637 | 203 / 294 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-02 | 维持已闭 | 维持已闭 | 4703 / 4638 | 204 / 295 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-03 | 维持已闭 | 维持已闭 | 4704 / 4639 | 205 / 296 |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-01 | 维持已闭 | 维持已闭 | 4705 / 4640 | 206 / 297 |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-02 | 维持已闭 | 维持已闭 | 4706 / 4641 | 207 / 298 |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-01 | 维持已闭 | 维持已闭 | 4707 / 4642 | 208 / 299 |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-02 | 维持已闭 | 维持已闭 | 4708 / 4643 | 209 / 300 |
| CORE-KERNEL-ATA-FLUSH-CAPABILITY-193::R193-01 | 维持已闭 | 维持已闭 | 4709 / 4644 | 210 / 301 |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-01 | 维持已闭 | 维持已闭 | 4710 / 4645 | 211 / 302 |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-02 | 维持已闭 | 维持已闭 | 4711 / 4646 | 212 / 303 |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-01 | 维持已闭 | 维持已闭 | 4712 / 4647 | 213 / 304 |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-02 | 维持已闭 | 维持已闭 | 4713 / 4648 | 214 / 305 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-01 | 维持已闭 | 维持已闭 | 4714 / 4649 | 215 / 306 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-02 | 维持已闭 | 维持已闭 | 4715 / 4650 | 216 / 307 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-03 | 维持已闭 | 维持已闭 | 4716 / 4651 | 217 / 308 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-01 | 维持已闭 | 维持已闭 | 4717 / 4652 | 218 / 309 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-02 | 维持已闭 | 维持已闭 | 4718 / 4653 | 219 / 310 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-03 | 维持已闭 | 维持已闭 | 4719 / 4654 | 220 / 311 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-04 | 维持已闭 | 维持已闭 | 4720 / 4655 | 221 / 312 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-05 | 维持已闭 | 维持已闭 | 4721 / 4656 | 222 / 313 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-01 | 维持已闭 | 维持已闭 | 4722 / 4657 | 223 / 314 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-02 | 维持已闭 | 维持已闭 | 4723 / 4658 | 224 / 315 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-03 | 维持已闭 | 维持已闭 | 4724 / 4659 | 225 / 316 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-04 | 维持已闭 | 维持已闭 | 4725 / 4660 | 226 / 317 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-01 | 维持已闭 | 维持已闭 | 4726 / 4661 | 227 / 318 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-02 | 维持已闭 | 维持已闭 | 4727 / 4662 | 228 / 319 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-03 | 维持已闭 | 维持已闭 | 4728 / 4663 | 229 / 320 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-04 | 维持已闭 | 维持已闭 | 4729 / 4664 | 230 / 321 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-05 | 维持已闭 | 维持已闭 | 4730 / 4665 | 231 / 322 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-01 | 维持已闭 | 维持已闭 | 4731 / 4666 | 232 / 323 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-02 | 维持已闭 | 维持已闭 | 4732 / 4667 | 233 / 324 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-03 | 维持已闭 | 维持已闭 | 4733 / 4668 | 234 / 325 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-04 | 维持已闭 | 维持已闭 | 4734 / 4669 | 235 / 326 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-01 | 维持已闭 | 维持已闭 | 4735 / 4670 | 236 / 327 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-02 | 维持已闭 | 维持已闭 | 4736 / 4671 | 237 / 328 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-03 | 维持已闭 | 维持已闭 | 4737 / 4672 | 238 / 329 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-04 | 维持已闭 | 维持已闭 | 4738 / 4673 | 239 / 330 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-05 | 维持已闭 | 维持已闭 | 4739 / 4674 | 240 / 331 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-01 | 维持已闭 | 维持已闭 | 4740 / 4675 | 241 / 332 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-02 | 维持已闭 | 维持已闭 | 4741 / 4676 | 242 / 333 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-03 | 维持已闭 | 维持已闭 | 4742 / 4677 | 243 / 334 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-01 | 维持已闭 | 维持已闭 | 4743 / 4678 | 244 / 335 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-02 | 维持已闭 | 维持已闭 | 4744 / 4679 | 245 / 336 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-03 | 维持已闭 | 维持已闭 | 4745 / 4680 | 246 / 337 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-04 | 维持已闭 | 维持已闭 | 4746 / 4681 | 247 / 338 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-05 | 维持已闭 | 维持已闭 | 4747 / 4682 | 248 / 339 |
| CORE-KERNEL-CPU-CAPABILITY-WORDS-204::R204-01 | 维持已闭 | 维持已闭 | 4748 / 4683 | 249 / 340 |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-01 | 维持已闭 | 维持已闭 | 4749 / 4684 | 250 / 341 |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-02 | 维持已闭 | 维持已闭 | 4750 / 4685 | 251 / 342 |
| CORE-KERNEL-PACKED-BCD-174::U174-01 | 维持技术待证 | 继续技术待证 | 4751 / 4686 | 252 / 343 |
| CORE-KERNEL-PACKED-BCD-174::U174-02 | 维持技术待证 | 继续技术待证 | 4752 / 4687 | 253 / 344 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | 维持技术待证 | 继续技术待证 | 4753 / 4688 | 254 / 345 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | 维持技术待证 | 继续技术待证 | 4754 / 4689 | 255 / 346 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01 | 维持技术待证 | 继续技术待证 | 4755 / 4690 | 256 / 347 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02 | 维持技术待证 | 继续技术待证 | 4756 / 4691 | 257 / 348 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-01 | 维持技术待证 | 继续技术待证 | 4757 / 4692 | 258 / 349 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-02 | 维持技术待证 | 继续技术待证 | 4758 / 4693 | 259 / 350 |
| MyOS2:178:U178-01 | 维持技术待证 | 继续技术待证 | 4759 / 4694 | 260 / 351 |
| MyOS2:178:U178-02 | 维持技术待证 | 继续技术待证 | 4760 / 4695 | 261 / 352 |
| MyOS2:178:U178-03 | 维持技术待证 | 继续技术待证 | 4761 / 4696 | 262 / 353 |
| MyOS2:178:U178-04 | 维持技术待证 | 继续技术待证 | 4762 / 4697 | 263 / 354 |
| MyOS2:179:U179-01 | 维持技术待证 | 继续技术待证 | 4763 / 4698 | 264 / 355 |
| MyOS2:179:U179-02 | 维持技术待证 | 继续技术待证 | 4764 / 4699 | 265 / 356 |
| MyOS2:180:U180-01 | 维持技术待证 | 继续技术待证 | 4765 / 4700 | 266 / 357 |
| MyOS2:180:U180-02 | 维持技术待证 | 继续技术待证 | 4766 / 4701 | 267 / 358 |
| MyOS2:181:U181-01 | 维持技术待证 | 继续技术待证 | 4767 / 4702 | 268 / 359 |
| MyOS2:181:U181-02 | 维持技术待证 | 继续技术待证 | 4768 / 4703 | 269 / 360 |
| MyOS2:182:U182-01 | 维持技术待证 | 继续技术待证 | 4769 / 4704 | 270 / 361 |
| MyOS2:182:U182-02 | 维持技术待证 | 继续技术待证 | 4770 / 4705 | 271 / 362 |
| MyOS2:183:U183-01 | 维持技术待证 | 继续技术待证 | 4771 / 4706 | 272 / 363 |
| MyOS2:183:U183-02 | 维持技术待证 | 继续技术待证 | 4772 / 4707 | 273 / 364 |
| MyOS2:184:U184-01 | 维持技术待证 | 继续技术待证 | 4773 / 4708 | 274 / 365 |
| MyOS2:184:U184-02 | 维持技术待证 | 继续技术待证 | 4774 / 4709 | 275 / 366 |
| MyOS2:184:U184-03 | 维持技术待证 | 继续技术待证 | 4775 / 4710 | 276 / 367 |
| MyOS2:185:U185-01 | 维持技术待证 | 继续技术待证 | 4776 / 4711 | 277 / 368 |
| MyOS2:185:U185-02 | 维持技术待证 | 继续技术待证 | 4777 / 4712 | 278 / 369 |
| MyOS2:186:U186-01 | 维持技术待证 | 继续技术待证 | 4778 / 4713 | 279 / 370 |
| MyOS2:186:U186-02 | 维持技术待证 | 继续技术待证 | 4779 / 4714 | 280 / 371 |
| MyOS2:186:U186-03 | 维持技术待证 | 继续技术待证 | 4780 / 4715 | 281 / 372 |
| MyOS2:187:U187-01 | 维持技术待证 | 继续技术待证 | 4781 / 4716 | 282 / 373 |
| MyOS2:187:U187-02 | 维持技术待证 | 继续技术待证 | 4782 / 4717 | 283 / 374 |
| MyOS2:188:U188-01 | 维持技术待证 | 继续技术待证 | 4783 / 4718 | 284 / 375 |
| MyOS2:188:U188-02 | 维持技术待证 | 继续技术待证 | 4784 / 4719 | 285 / 376 |
| MyOS2:189:U189-01 | 维持技术待证 | 继续技术待证 | 4785 / 4720 | 286 / 377 |
| MyOS2:189:U189-02 | 维持技术待证 | 继续技术待证 | 4786 / 4721 | 287 / 378 |
| MyOS2:190:U190-01 | 维持技术待证 | 继续技术待证 | 4787 / 4722 | 288 / 379 |
| MyOS2:190:U190-02 | 维持技术待证 | 继续技术待证 | 4788 / 4723 | 289 / 380 |
| MyOS2:191:U191-01 | 维持技术待证 | 继续技术待证 | 4789 / 4724 | 290 / 381 |
| MyOS2:191:U191-02 | 维持技术待证 | 继续技术待证 | 4790 / 4725 | 291 / 382 |
| MyOS2:192:U192-01 | 维持技术待证 | 继续技术待证 | 4791 / 4726 | 292 / 383 |
| MyOS2:192:U192-02 | 维持技术待证 | 继续技术待证 | 4792 / 4727 | 293 / 384 |
| MyOS2:193:U193-01 | 维持技术待证 | 继续技术待证 | 4793 / 4728 | 294 / 385 |
| MyOS2:194:U194-01 | 维持技术待证 | 继续技术待证 | 4794 / 4729 | 295 / 386 |
| MyOS2:195:U195-01 | 维持技术待证 | 继续技术待证 | 4795 / 4730 | 296 / 387 |
| MyOS2:196:U196-01 | 维持技术待证 | 继续技术待证 | 4796 / 4731 | 297 / 388 |
| MyOS2:197:U197-01 | 维持技术待证 | 继续技术待证 | 4797 / 4732 | 298 / 389 |
| MyOS2:198:U198-01 | 维持技术待证 | 继续技术待证 | 4798 / 4733 | 299 / 390 |
| MyOS2:199:U199-01 | 维持技术待证 | 继续技术待证 | 4799 / 4734 | 300 / 391 |
| MyOS2:200:U200-01 | 维持技术待证 | 继续技术待证 | 4800 / 4735 | 301 / 392 |
| MyOS2:201:U201-01 | 维持技术待证 | 继续技术待证 | 4801 / 4736 | 302 / 393 |
| MyOS2:202:U202-01 | 维持技术待证 | 继续技术待证 | 4802 / 4737 | 303 / 394 |
| MyOS2:203:U203-01 | 维持技术待证 | 继续技术待证 | 4803 / 4738 | 304 / 395 |
| MyOS2:204:U204-01 | 维持技术待证 | 继续技术待证 | 4804 / 4739 | 305 / 396 |
| MyOS2:205:U205-01 | 维持技术待证 | 继续技术待证 | 4805 / 4740 | 306 / 397 |
| MyOS2:206:U206-01 | 维持技术待证 | 继续技术待证 | 4806 / 4741 | 307 / 398 |
| MyOS2:207:U207-01 | 维持技术待证 | 继续技术待证 | 4807 / 4742 | 308 / 399 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-01 | 维持已闭 | 维持已闭 | 4808 / 4743 | 309 / 400 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-02 | 维持已闭 | 维持已闭 | 4809 / 4744 | 310 / 401 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-03 | 维持已闭 | 维持已闭 | 4810 / 4745 | 311 / 402 |
| MyOS2:208:U208-01 | 维持技术待证 | 继续技术待证 | 4811 / 4746 | 312 / 403 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-01 | 维持已闭 | 维持已闭 | 4812 / 4747 | 313 / 404 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-02 | 维持已闭 | 维持已闭 | 4813 / 4748 | 314 / 405 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-03 | 维持已闭 | 维持已闭 | 4814 / 4749 | 315 / 406 |
| MyOS2:209:U209-01 | 维持技术待证 | 继续技术待证 | 4815 / 4750 | 316 / 407 |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-01 | 维持已闭 | 维持已闭 | 4816 / 4751 | 317 / 408 |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-02 | 维持已闭 | 维持已闭 | 4817 / 4752 | 318 / 409 |
| MyOS2:210:U210-01 | 维持技术待证 | 继续技术待证 | 4818 / 4753 | 319 / 410 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-01 | 维持已闭 | 维持已闭 | 4819 / 4754 | 320 / 411 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-02 | 维持已闭 | 维持已闭 | 4820 / 4755 | 321 / 412 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-03 | 维持已闭 | 维持已闭 | 4821 / 4756 | 322 / 413 |
| MyOS2:211:U211-01 | 维持技术待证 | 继续技术待证 | 4822 / 4757 | 323 / 414 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-01 | 维持已闭 | 维持已闭 | 4823 / 4758 | 324 / 415 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-02 | 本次签闭 | 继续开放文档 | 4824 / 4759 | 325 / 416 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-03 | 维持已闭 | 本次签闭 | 4825 / 4760 | 326 / 417 |
| MyOS2:212:U212-01 | 维持技术待证 | 继续技术待证 | 4826 / 4761 | 327 / 418 |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-01 | 维持已闭 | 维持已闭 | 4827 / 4762 | 328 / 419 |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-02 | 维持已闭 | 维持已闭 | 4828 / 4763 | 329 / 420 |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-03 | 维持已闭 | 维持已闭 | 4829 / 4764 | 330 / 421 |
| MyOS2:213:U213-01 | 维持技术待证 | 继续技术待证 | 4830 / 4765 | 331 / 422 |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-01 | 维持已闭 | 本次签闭 | 4831 / 4766 | 332 / 423 |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-02 | 维持已闭 | 本次签闭 | 4832 / 4767 | 333 / 424 |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-03 | 维持已闭 | 本次签闭 | 4833 / 4768 | 334 / 425 |
| MyOS2:214:U214-01 | 维持技术待证 | 本批新增技术待证 | 4834 / 4769 | 335 / 426 |
| CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-01 | 续开文档 | 本批新增开放文档 | 4835 / 4770 | 336 / 427 |
| CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-02 | 续开文档 | 本批新增开放文档 | 4836 / 4771 | 337 / 428 |
| MyOS2:215:U215-01 | 本批新增技术待证 | 作者新开 | 4917 / — | — |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-01 | 本批新增开放文档 | 本独审首开 | 本审原笔 | — |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-02 | 本批新增开放文档 | 本独审首开 | 本审原笔 | — |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-03 | 本批新增开放文档 | 本独审首开 | 本审原笔 | — |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-04 | 本批新增开放文档 | 本独审首开 | 本审原笔 | — |

P7 保留全部 65 项技术待证。U214-01 须按同一构建、配置、装入实例、表头/节点/前驱槽和原始操作记录的授权门重开。U215-01 须取得另授范围、同一实例的磁盘/分区/inode 身份、扇区与字节原值及同次查询、扫描、登记返回的可归属记录。本审只签固定源码与纸面模型。第 215 批正式采纳、后继合同及窗口停点由 MYOS2-A-X16 按 Owner 原令办理。

独审签署　MYOS2-LEAD-002-CODEX-REVIEW-215　01a28eb9-aac8-7c22-9a5c-09bd0269b5f1　gpt-6.2-astra / max　UNATTESTED　2026-12-19T22:58:44+08:00。
