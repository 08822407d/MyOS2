---
task_id: "MYOS2-LEAD-002-CORE-CHECK-01"
track_id: "MYOS2-LEAD-002"
followup_id: "CORE-KERNEL-SIGNAL-MASK-WORD-EDITS-225"
contract_number: 295
batch: 225
phase: 2
record_type: "kernel_signal_mask_word_edits_contract"
evidence_class: "固定源码、已发表执行原物、实采独审与有界书面题设"
produced_by: "gpt-6.2-astra"
designed_by: "MYOS2-LEAD-002-CODEX-DESIGN-225"
designer_task_id: "01a293c0-a569-7ae1-9886-b2daa0950e78"
signed_by: "MYOS2-LEAD-002-CODEX-DESIGN-225"
client_model: "gpt-6.2-astra"
client_reasoning_effort: "max"
model_per_owner: "gpt-6.2-astra / max"
backend_attestation: "UNATTESTED"
date: "2026-12-20T22:09:28.660+08:00"
date_timezone: "Asia/Shanghai"
base_snapshot: "refs/remotes/origin/time @ a039d9803ade"
source_pin_short12: "a039d9803ade"
exec_parent_short12: "1031eea0aeac"
preceding_release: "030112e58c5a"
adopted_review_sha256_short12: "ad0304d79eaf"
sole_publisher: "MYOS2-A-X17"
coordinator_task_id: "01a291e4-a608-7b33-b178-45ff34624829"
owner_order_turn: "01a29243-74e3-7e83-8d01-99d330fcbf12"
execution_status: "AWAITING_PUBLICATION_READBACK_AND_DISPATCH"
author_assignment: "UNASSIGNED"
independent_review_assignment: "UNASSIGNED"
first_G00: "NOT_TAKEN"
result_directory_state: "NOT_CREATED"
status: "final"
design_P6: "0/0/0"
full_local_P9: "NOT_RUN"
project_runtime: "NOT_RUN"
inputs_read: ["agent-workspace/lead/MYOS2-LEAD-002/294-kernel-fat-first-cluster-fields-contract.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PENDING-SIGNAL-SELECTION-223-review.md","agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-20-pending-signal-selection223-reviewed-fat-first-cluster-fields224.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/MANIFEST.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/kernel-fat-first-cluster-fields.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/kernel-fat-first-cluster-fields-paths.dot","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/evidence.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-FIRST-CLUSTER-FIELDS-224-review.md · 本轮具名独审原件，各处 I224 行均从内件一计","mykernel/lock_IPC/signal/signal.h","mykernel/include/uapi/asm-generic/signal.h","mykernel/arch/x86_64/include/asm/uapi_bitsperlong.h","mykernel/include/linux/kernel/types.h","mykernel/lock_IPC/signal/signal.c","mykernel/include/linux/compiler/myos_debug_option.h","mykernel/scripts/options_flags.cmake","mykernel/debug/panic.c","mykernel/lock_IPC/signal/signal_macro.h","mykernel/sched/forkexec/fork.c","mykernel/include/uapi/linux/signal.h","mykernel/arch/x86_64/include/asm/signal.h","agent-workspace/lead/MYOS2-LEAD-002/293-kernel-pending-signal-selection-contract.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/kernel-pending-signal-selection.md","agent-workspace/lead/MYOS2-LEAD-002/219-user-signal-control-consumption-contract.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-signal-control-consumption-157/evidence.md","本设计 28 项实读与原生确认，见规范索引","224 采纳、作者本人 G04 及主线实发回执","51 份首登原件和各自实有签行，见首登文件表"]
open_questions: ["R224-01 / D00-224 由另一具名独审复开三处时间字段及其五条原签关系后裁定。","74 项技术待证依各自首登原门。新题仅核普通对象，指定构建与实例证据仍待授权。"]
---

# 295 号合同 · 信号集合首字的批量增删与顺序

给定同一组初始化值、增加掩码、删除掩码和查询掩码，两个调用顺序会留下哪些编号，查询会返回什么？第 225 批在一个有效的 x86_64 单字 sigset_t 对象上比较两条编辑顺序、未编辑读取和实际赋值次数。用途是核对调用方传入一整个掩码时的集合语义，尤其是两个掩码重叠、查询同时覆盖命中与未命中位、赋值后值相同这三种情况。工程结论只依固定版本和下表给出的普通对象。

## 交接、实发与启动

Owner 在 MYOS2-A-X17 原生轮 01a29243-74e3-7e83-8d01-99d330fcbf12 授权连续十批。依工作令第 30、31 条和前令 01a277b3-3e3d-7212-8fe0-8889d75dea13，每窗五批、每二十批交接。后决核至 01a292e0-9c08-7712-8a1e-d523b46a25ff，该轮办理命名，业务授权照原令。X17（01a291e4-a608-7b33-b178-45ff34624829，gpt-6.3-astra / ultra）唯一协调及发表。仅现有订阅，各席后端 UNATTESTED。此件由 MYOS2-LEAD-002-CODEX-DESIGN-225（01a293c0-a569-7ae1-9886-b2daa0950e78，gpt-6.2-astra / max）在 224 独审采纳后签署。

224 作者 EXEC-84（01a293a2-fa5b-78f0-974c-870a76ac0865，gpt-6.2-sol / max）六件实发于 exec 1031eea0aeac，唯一父 f87b6085b1a0，旧 2668 个非树项保全至 2674。X17 G04 为上海 21:45:17，作者本人另核于 21:46:13，21:46:39.660 签停。独审 MYOS2-LEAD-002-CODEX-REVIEW-224（01a293b4-afe2-7703-b02f-032955559976，gpt-6.2-astra / max）于 21:59:10.227 签 PASS_BOUNDED_SOURCE_MODEL / RETURN_DOCUMENTATION。八案两图各 72/36/36/36，抽三案各 27/13/14/13；18 次字段赋值写到 48 字节、实变 36 字节，作者与独审 P6 各 6/6/0。I224 L40、54–65、94–126、128–162、227、231–239、336、525–527、705 可重开。 [224 作者唯一回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7887790855)

下列上轮三件已按同一发表提交逐段实读到末行。I224 是本轮已采纳的独审原字节，公开回读时须在同轮 AD224 中找出唯一逐字嵌入并实测外层偏移、外行和末签。本文不预填尚未产生的发表提交。

| 材料 | 版本 | 字节/LF/CR/TAB | Blob / SHA-256 短12 | 本人完整原生返回（零起） |
| --- | --- | --- | --- | --- |
| [C294](https://github.com/08822407d/MyOS2/blob/030112e58c5a/agent-workspace/lead/MYOS2-LEAD-002/294-kernel-fat-first-cluster-fields-contract.md) | 030112e58c5a | 81102/736/0/0 | 20b9aafc998c / 231eb994b5f5 | 124,129,134 |
| [AD223](https://github.com/08822407d/MyOS2/blob/030112e58c5a/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PENDING-SIGNAL-SELECTION-223-review.md) | 030112e58c5a | 139816/747/0/0 | 5e9a02bd6940 / 634155be48f0 | 139,144,151,156,161,178 |
| [K223](https://github.com/08822407d/MyOS2/blob/030112e58c5a/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-20-pending-signal-selection223-reviewed-fat-first-cluster-fields224.md) | 030112e58c5a | 11904/174/0/0 | 16161845b88f / 7b64a62dd01b | 183 |
| I224 / agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-FIRST-CLUSTER-FIELDS-224-review.md | 具名采纳原件 | 104160/705/0/0 | f49a2df92f3e / ad0304d79eaf | 355,360,365,370,375 |

已核 28 项、13 段，本席读账 bb484cb80f90。项目规范 16 项（工作令 L1–610），MA 1.1-r10.359 全文/接收配套及 Mne 适用段。各项的本人实际范围见下表。223 独审原文在 AD223 字节偏移 4257，外行等于内行加 85。217 原时序与退回保存；自 218 起，作者按独立原生顺序办理首次 G00。

225 尚待 224 裁定、检查点、295 合同由 X17 同轮发表并实际 G04 后另行实派。作者位依次为 MYOS2-LEAD-002-CODEX-EXEC-85，配置路线 gpt-6.2-sol / max；独审路线 gpt-6.2-astra / max，均待真实 UUID。每席独立实读 28 项并逐段确认。作者再从实际发表提交读完 295、同轮 224 裁定（含具名原件）和检查点全文，核最新决定，下一次独立调用亲取首次 G00。首次运行前目录须空，发表锁空闲；查四分支实际对象、老树、PR16/17 两正文、讨论及标记。终止于发令，不能用设计时点充当实派或 G00。

224 三件实际 G04 前为本窗 3/5、本代 3/20、X17=3；回读后才为 4/5、4/20、X17=4。225 启动无五批暂停。225 各席交回，225 裁定、检查点、226 合同同轮发表并回读后，至 5/5、5/20、X17=5，先暂停封账，在 226 作者前重核同一十批业务授权和最新后决再自动接续。230 裁定与 231 合同回读后暂停等 Owner 另令。若仍在分析，于 240、260、280 各自收尾发表回读后交接，到 300 或提前全部完成即止。C12=9、C13=1、X14=22、X15=10、X16=20。

## 选题依据和固定源码

固定正文树以区分大小写的完整单词查 agent-workspace，按含词文件去重。223 以私有/共享待选信号的优先选择为题，给定单编号插删和单独查询。157 有控制路径中的删掩码调用。两者为本批提供初始化、单编号和删除的先例。本批新增多编号联合增删对同一输出字的覆盖先后，以交换顺序及多位询问见分歧；不把初始化或现有单条删除定义另算新课题。五个接口共用一个字宽、一组对象和两条复算路线，按 79 号合为一包。

| 完整单词 | lead 030112e58c5a 命中文件 | exec 1031eea0aeac 命中文件 |
| --- | --- | --- |
| siginitset | 1 | 1 |
| siginitsetinv | 2 | 4 |
| sigaddsetmask | 0 | 0 |
| sigdelsetmask | 1 | 5 |
| sigtestsetmask | 2 | 3 |

| 既有材料 | 版本 | 比较用原行和含尾摘要 |
| --- | --- | --- |
| [C293](https://github.com/08822407d/MyOS2/blob/030112e58c5a/agent-workspace/lead/MYOS2-LEAD-002/293-kernel-pending-signal-selection-contract.md) | 030112e58c5a | L201–202 190dadddf596，L208 a505cfd22fd7，L221 b2f5ae828f16 |
| [T223](https://github.com/08822407d/MyOS2/blob/1031eea0aeac/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/kernel-pending-signal-selection.md) | 1031eea0aeac | L67 e9c8932433ff |
| [C157](https://github.com/08822407d/MyOS2/blob/030112e58c5a/agent-workspace/lead/MYOS2-LEAD-002/219-user-signal-control-consumption-contract.md) | 030112e58c5a | L185 d30b12b24042 |
| [E157](https://github.com/08822407d/MyOS2/blob/1031eea0aeac/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-signal-control-consumption-157/evidence.md) | 1031eea0aeac | L170 c58f316b4053，L628 d11ac9adf87a，L838–842 6e484de11707 |

表内版本为 time a039d9803ade。各件直接列自己使用的行；下列原窗的短摘要包含原行尾。SIG 的 _NSIG、_NSIG_BPW、_NSIG_WORDS 与 BITS 的 LP64 选择、TY 的 ulong、SIG 的数组定义各有原行。H L13、64–74 为声明；H L132 为定义选择条件；S L1–2 选择本翻译单元，DBG 给出前缀两种拼写。H L339 是描述，H L342–355 的实际形参宽度和表达式决定字内效果。S L1122 是一个活动的实际消费点；FORK L971 是注释。只核来源身份，不将其接入八个题设的调用链。

| 键 / 固定源码 | B/LF/CR/TAB | Blob / SHA-256 短12 | 实际源窗与含尾 SHA-256 短12 |
| --- | --- | --- | --- |
| [H · mykernel/lock_IPC/signal/signal.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.h) | 12523/593/0/1255 | 09a5f6ad3c48 / a1ae5836c6c7 | L4–10 a7b2ad249d3a，L13 24c79ab57d31，L64–74 8bfdacabadbd，L128–132 c89a808c9068，L339 bb154385a329，L340–344 7cfd8dc85ef9，L346–350 b9b30d73271d，L352–356 4a9e2e5a3dcb，L358–370 ba43e9212ebf，L372–384 f37404746bc4 |
| [SIG · mykernel/include/uapi/asm-generic/signal.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/signal.h) | 1411/68/0/132 | c7b7ef8cc387 / b23e9d472110 | L7–9 e5adbe0c3669，L63–65 87a992525e46 |
| [BITS · mykernel/arch/x86_64/include/asm/uapi_bitsperlong.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/include/asm/uapi_bitsperlong.h) | 350/15/0/10 | 4870cf573ea1 / 4c87313357df | L7–11 8918c084b369 |
| [TY · mykernel/include/linux/kernel/types.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/types.h) | 6524/240/0/521 | ef531baa8317 / 455ddf978d1c | L105 b5c8f805b86d |
| [S · mykernel/lock_IPC/signal/signal.c](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.c) | 32872/1235/0/1698 | 252357bc7a70 / c948a602168c | L1–2 ffbfc47a8da0，L1120–1124 46ac40a240f0 |
| [DBG · mykernel/include/linux/compiler/myos_debug_option.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/compiler/myos_debug_option.h) | 359/18/0/12 | bae21b81b371 / e2ec4a998830 | L6–16 517fd4c67f91 |
| [FLAGS · mykernel/scripts/options_flags.cmake](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake) | 2658/84/0/87 | 6019436417ad / 67d64e8ae02f | L39–42 9649524c7a3f，L58–62 58dd16def78f |
| [PANIC · mykernel/debug/panic.c](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/debug/panic.c) | 6472/213/0/210 | 2e9d5b195559 / 08104a5fa836 | L79 fbc05cdd7f27 |
| [MAC · mykernel/lock_IPC/signal/signal_macro.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal_macro.h) | 7712/206/0/771 | 2465e96c2db6 / e4875b161d7f | L19 71d0e1953916 |
| [FORK · mykernel/sched/forkexec/fork.c](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/sched/forkexec/fork.c) | 42719/1699/0/1681 | 2b705f35ced8 / c7949b0f56f1 | L967–972 9935690f6f1e |
| [UAPI · mykernel/include/uapi/linux/signal.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/linux/signal.h) | 416/16/0/15 | 5bf46f731de0 / 63057d43b768 | L5 a499f2535978 |
| [XSIG · mykernel/arch/x86_64/include/asm/signal.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/include/asm/signal.h) | 2363/105/0/223 | 4086c1b4ebd5 / 8cfe5e4a5088 | L5–10 45e78c52a023，L15–19 d23e85799096 |

## 八个有界对象

每案重建三个互相独立且有效、按字对齐、稳定的 sigset_t 对象。只选中间对象作 W，左右对象为哨兵，初值分别为 {3,31,63}、{2,34,62}。编号域 Ω={1,…,64}，编号 n 映到 1UL 左移 n−1；字节 8 位、ulong 64 位、int 32 位、x86_64 小端 LP64、__KERNEL__、非汇编和非 ILP32。所有掩码均按 ulong 值传递。W 是 sig[0] 的初值，M 是初始化掩码，A、D、Q 是增加、删除、查询掩码。∅ 是实传零，— 是未发起该操作；勿混同二者。左右哨兵全程仅由书面对照检查。

I 调 siginitset，V 调 siginitsetinv，K 保留已有 W，仅代表题设进入。AD 先 sigaddsetmask(A) 后 sigdelsetmask(D)，DA 反序，P 只查询。一律在最后一次以 sigtestsetmask(Q) 读取终字。I/V 分清首字赋值、switch 守卫、case 1 空语句、未访的第二字/清区。函数分别作用于同一有效对象；题设顺序本身不冒充源码直接调用。

| 案 | 初始化 | 旧 W | M | A | D | 编辑顺序 | Q |
| --- | --- | --- | --- | --- | --- | --- | --- |
| S01 | I | Ω | ∅ | — | — | P | ∅ |
| S02 | I | {2,63} | {1,32,64} | {32,33,64} | {1,33} | AD | {2,33} |
| S03 | I | {2,63} | {1,32,64} | {32,33,64} | {1,33} | DA | {2,33} |
| S04 | V | {1,2} | {1,32,64} | {1,64} | {2,63} | AD | {2,33,64} |
| S05 | V | {1,2} | {1,32,64} | {1,64} | {2,63} | DA | {2,33,64} |
| S06 | K | {1,32,33,64} | — | {1,64} | ∅ | AD | {33,63} |
| S07 | K | {1,32,33,64} | — | {1,64} | ∅ | DA | {33,63} |
| S08 | K | {64} | — | — | — | P | {1,32,33,64} |

作者为八案逐步给出参数全宽十六进制、每次前值、右式、后值、实际写到的对象/字下标、语义赋值数、变化位号和小端实变字节槽，以及未改变的完整左右哨兵。写整字和变化字节分别计，从源码不能推断机器存储次数。I/V 无需读取旧值求右式；A/D 是读改写，Q 只读，将非空交集投为 int 0 或 1。未发起的调用没有实际读写、实值或返回；实际交集为零则登记真实的零。

第一路以 H 原类型逐句计算；第二路以编号集合和差集、并集、补集、交集独立推演，再用八个字节各自的位权还原完整字。对 S02/S03 查出只改调用顺序后，哪一组编号产生差异，哪一次查询能看出；S04/S05 复算不相交掩码；S06/S07 对已有位、实传空掩码和写后未变分别核数；S01/S08 查空询问和只命中部分询问的整数返回。每个案例保留中间状态，独立证明差异与 A∩D 的关系。题设原料与阶段 2 结果止于普通局部值，无实时 signal、系统调用或任务状态观测。

### 两张图和证据样本

| 边 | 尾 → 首 | 条件 | 目标所需直接出处 |
| --- | --- | --- | --- |
| E1 | input → ready | I | H L360–362、368；首字 = M |
| E2 | input → ready | V | H L374–376、382；首字 = ~M |
| E3 | input → ready | K | 本合同夹具，C 写行空 |
| E4 | ready → after_add | AD | H L342–343；加 A |
| E5 | after_add → edited | AD | H L348–349；删 D |
| E6 | ready → after_del | DA | H L348–349；删 D |
| E7 | after_del → edited | DA | H L342–343；加 A |
| E8 | ready → edited | P | 本合同夹具，C 写行空 |
| E9 | edited → observed | 全部 | H L354–355；读 W、Q，返回 int |

A 独立按字运算建图，B 独立以编号集合和字节位权建图。B 用可保留同端点多边的有向 DOT，按真实箭头复核 E1/E2/E3 的 ID、尾、首和每个属性。各图各案九格同一词义，列候选端点、选择条件、实际来源、终点、取次、发生的读写/原值/结果及直接源行。未取格仅保留候选端点、原因和条件出处，实际来源/值用 null，取次 0，语句与写行空。E3、E8 属于真实走过的题设过渡，写 0。不得以导航、另一图的行号或同一行覆盖其它字段。

从两份独立成品按案、按边、总计分别重算候选格/实取格/零取格/取次。按本合同的固定拓扑每图 8×9；AD、DA 案各四条关系，P 案三条。S02、S05、S08 各图各留一份九格见证，D 和 E 都要能直接找到两图原件各自的夹具、九个属性，以及 B 的九条真实箭头。用局部表键和行窗摘要重开，免抄图身；样本、整图、两批旧图分开核算。

## R224-01 独立补正与签闭

退回原由见 I224 L229–239、527、705。时间字段本身与原签相同。225 要在新增 T/E 增补中按原消费件分别重开出典，D 登记待核。每笔最少有旧消费件相对路径、固定 exec、原消费行/字段及含尾摘要；相应前件路径、Blob、SHA-256 短12、签名键 /author_signature/signed_at、行号、B/LF/CR/TAB、含尾摘要、实发时间与原签者/UUID/配置。E 的正文同一行逐字段列两笔，正文或元数据单独查都能到原签，不用 M 的摘要或后成形的 E 替代。

| 旧消费件及行 | 消费字段 | 消费行含尾 SHA | 原签件及行 | 原签行 B/LF/CR/TAB / SHA | 原 signed_at（上海） |
| --- | --- | --- | --- | --- | --- |
| [T224 L38](https://github.com/08822407d/MyOS2/blob/1031eea0aeac/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/kernel-fat-first-cluster-fields.md#L38) | D_frozen_at | e2d4e791834c | [D224 L417](https://github.com/08822407d/MyOS2/blob/1031eea0aeac/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/deferred-findings.yaml#L417) | 290/1/0/0 / 0024dfcd7488 | 2026-12-20T21:41:06.382+08:00 |
| [E224 L36](https://github.com/08822407d/MyOS2/blob/1031eea0aeac/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/evidence.md#L36) | D_frozen_at | e2d4e791834c | [D224 L417](https://github.com/08822407d/MyOS2/blob/1031eea0aeac/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/deferred-findings.yaml#L417) | 290/1/0/0 / 0024dfcd7488 | 2026-12-20T21:41:06.382+08:00 |
| [E224 L37](https://github.com/08822407d/MyOS2/blob/1031eea0aeac/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/evidence.md#L37) | T_frozen_at | 23e3cccd8534 | [T224 L39](https://github.com/08822407d/MyOS2/blob/1031eea0aeac/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/kernel-fat-first-cluster-fields.md#L39) | 302/1/0/0 / 84d252809684 | 2026-12-20T21:41:47.116+08:00 |
| [E224 L408](https://github.com/08822407d/MyOS2/blob/1031eea0aeac/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/evidence.md#L408) | 正文 D 冻结 | 9672e64e1bff | [D224 L417](https://github.com/08822407d/MyOS2/blob/1031eea0aeac/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/deferred-findings.yaml#L417) | 290/1/0/0 / 0024dfcd7488 | 2026-12-20T21:41:06.382+08:00 |
| [E224 L408](https://github.com/08822407d/MyOS2/blob/1031eea0aeac/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/evidence.md#L408) | 正文 T 冻结 | 9672e64e1bff | [T224 L39](https://github.com/08822407d/MyOS2/blob/1031eea0aeac/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/kernel-fat-first-cluster-fields.md#L39) | 302/1/0/0 / 84d252809684 | 2026-12-20T21:41:47.116+08:00 |

校对当时 T L31–33 对 D 只引 L42 的 R223 状态，E L31–33 对 D、T 签名的版本和行窗缺列。T L181 指向稍后 E 的文字标成套内导航，保留原字并绑定 T L181。M L35 的五件冻结表作旁证。重开真实顺序 A/B → FIRST224 → D → T → E → M，FIRST224 以 D L41 的真实登记指纹、D L416 精确字段和 I224 L334 交叉核。原笔可得时另以独立原笔核身份和时间，保留实有和缺项。不得把较早的首次登记作为 D/T 已签的证明。

| 固定原件 / 实签行 | 原行 B/LF/CR/TAB | 原行含尾 SHA | 签时（上海） |
| --- | --- | --- | --- |
| [A224 L36](https://github.com/08822407d/MyOS2/blob/1031eea0aeac/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/facts-and-boundaries.yaml#L36) | 293/1/0/0 | 06356950d0f7 | 2026-12-20T21:36:08.279+08:00 |
| [B224 L36](https://github.com/08822407d/MyOS2/blob/1031eea0aeac/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/kernel-fat-first-cluster-fields-paths.dot#L36) | 312/1/0/0 | 1955779f2882 | 2026-12-20T21:36:08.393+08:00 |
| [D224 L417](https://github.com/08822407d/MyOS2/blob/1031eea0aeac/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/deferred-findings.yaml#L417) | 290/1/0/0 | 0024dfcd7488 | 2026-12-20T21:41:06.382+08:00 |
| [T224 L39](https://github.com/08822407d/MyOS2/blob/1031eea0aeac/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/kernel-fat-first-cluster-fields.md#L39) | 302/1/0/0 | 84d252809684 | 2026-12-20T21:41:47.116+08:00 |
| [E224 L39](https://github.com/08822407d/MyOS2/blob/1031eea0aeac/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/evidence.md#L39) | 279/1/0/0 | 5fcfdbfe02ed | 2026-12-20T21:41:47.146+08:00 |
| [M224 L61](https://github.com/08822407d/MyOS2/blob/1031eea0aeac/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/MANIFEST.md#L61) | 279/1/0/0 | 324f43e97312 | 2026-12-20T21:41:47.532+08:00 |

上述六件署名均为 MYOS2-LEAD-002-CODEX-EXEC-84，UUID 01a293a2-fa5b-78f0-974c-870a76ac0865，gpt-6.2-sol / max，UNATTESTED。FIRST224 原登记 21:36:28.016、短摘要 2e3fca213ea3；其 22 字段与同级六见证在 D224 L410–416，文件原签 L417。补正作者只签“已补正，待独审”；仅另一具名独审从旧六件、五条消费关系和新增各件独立核回，确认时间次序、精确原行字节、各消费件就地可复开且导航身份正确，才可签闭 R224-01 与 D00-224，否则保持 OPEN 并指明缺哪一笔。

## 可重开的历史索引

I224 六列表头 L338–339（147 B，2feb449037e1），原签 L340–527（26184 B，7849ca1a2208），末签 L705（168 B，a8f1f213ebec）。188 条限定 ID 的原来顺序、六字段及签词均按这份具名原文复开。索引以“限定 ID + I224 内行 + 行摘要”定位。下一席用 AD224 的实际发表提交、实测唯一嵌入起点换算外行，写出内外坐标。原始六列及原有空缺留在固定原件；225 在 D 仅登记可逐项重开的位置、当前处置和实际变化。

| I224 内行 | 限定 ID | 原行含尾短摘要 |
| --- | --- | --- |
| 340 | CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-01 | aa6abc7ea4fb |
| 341 | CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-02 | 21b8a27c719c |
| 342 | CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173::R173-01 | caf2069ecdde |
| 343 | CORE-KERNEL-PACKED-BCD-174::R174-01 | a33ae5721891 |
| 344 | CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-01 | e87d9830a175 |
| 345 | CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-02 | 62e94a7d9900 |
| 346 | CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-01 | 94ad14f6fca2 |
| 347 | CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-02 | 9076776afeff |
| 348 | CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-01 | 7e8f21dae6cc |
| 349 | CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-02 | d59b65fc23a8 |
| 350 | CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183::R183-01 | 0acdcc74a46a |
| 351 | CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-01 | 0b8760e0f5a1 |
| 352 | CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-02 | 48eee078be26 |
| 353 | CORE-KERNEL-ERRNO-NAME-LOOKUP-185::R185-01 | 5aa3b89e2322 |
| 354 | CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-01 | a82c4a25c5d2 |
| 355 | CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-02 | fc94bc9bb6f8 |
| 356 | CORE-KERNEL-FAT-ALIAS-CHECKSUM-187::R187-01 | d20c5ab3bdc7 |
| 357 | CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-01 | d374c2a7ed3f |
| 358 | CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-02 | a664ce6c4e1a |
| 359 | CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-03 | b9d2cb3e26c2 |
| 360 | CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-01 | 9fb26a7e64c4 |
| 361 | CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-02 | 77e080e38044 |
| 362 | CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-03 | e46c204308ac |
| 363 | CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-01 | fdf272b0b235 |
| 364 | CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-02 | d0212dc71332 |
| 365 | CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-01 | fefa03ad1cca |
| 366 | CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-02 | cf2dd0fb6e35 |
| 367 | CORE-KERNEL-ATA-FLUSH-CAPABILITY-193::R193-01 | dc1984e78cb1 |
| 368 | CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-01 | 50123444e662 |
| 369 | CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-02 | edcb9182efbf |
| 370 | CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-01 | 1884b58d96d5 |
| 371 | CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-02 | f34b024793da |
| 372 | CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-01 | cf2f6d6c7ea4 |
| 373 | CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-02 | 625cc8545ad7 |
| 374 | CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-03 | 8e9a7cb34605 |
| 375 | CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-01 | 11f730b8596c |
| 376 | CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-02 | e88d725e94b0 |
| 377 | CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-03 | 2e35f5dad357 |
| 378 | CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-04 | ee4266595a4b |
| 379 | CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-05 | b45e6c52dd1e |
| 380 | CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-01 | 4b4f21a4cf9b |
| 381 | CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-02 | 34a633fae705 |
| 382 | CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-03 | e607cc88017a |
| 383 | CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-04 | 432934f742e2 |
| 384 | CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-01 | 07491c01982c |
| 385 | CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-02 | fa3b53d4e4c3 |
| 386 | CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-03 | de49a87e8fd1 |
| 387 | CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-04 | 776c3caf4e82 |
| 388 | CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-05 | ed1051e1ec05 |
| 389 | CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-01 | 5a6512c1f0a5 |
| 390 | CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-02 | b8f4ec95f51f |
| 391 | CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-03 | d24c65277813 |
| 392 | CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-04 | a5c854aa961f |
| 393 | CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-01 | df21c150e58f |
| 394 | CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-02 | 7ff4c93eb70f |
| 395 | CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-03 | 2c103e03f39b |
| 396 | CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-04 | 00fb478ccab3 |
| 397 | CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-05 | 1c0f10924c00 |
| 398 | CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-01 | b8289a9ce1f7 |
| 399 | CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-02 | f9596409f689 |
| 400 | CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-03 | 031022143beb |
| 401 | CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-01 | bec8a62312e3 |
| 402 | CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-02 | f5614ee8da7c |
| 403 | CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-03 | e31a064ae385 |
| 404 | CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-04 | 4765332ff5ac |
| 405 | CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-05 | a19547b0741c |
| 406 | CORE-KERNEL-CPU-CAPABILITY-WORDS-204::R204-01 | 10b66dfa4bca |
| 407 | CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-01 | 5704f6d5bf78 |
| 408 | CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-02 | 2f692f963c59 |
| 409 | CORE-KERNEL-PACKED-BCD-174::U174-01 | eb2c2029c9aa |
| 410 | CORE-KERNEL-PACKED-BCD-174::U174-02 | 107d22bcc23d |
| 411 | CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | c7b1a832bb18 |
| 412 | CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | 9325a8421609 |
| 413 | CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01 | 45c0e1e5f985 |
| 414 | CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02 | 8d114210b276 |
| 415 | CORE-KERNEL-INTEGER-ROUNDING-177::U177-01 | fc0e1c0d3632 |
| 416 | CORE-KERNEL-INTEGER-ROUNDING-177::U177-02 | 20bf3eadd936 |
| 417 | MyOS2:178:U178-01 | 3a2bdec3f63b |
| 418 | MyOS2:178:U178-02 | eba51dcb08e2 |
| 419 | MyOS2:178:U178-03 | 645683537ba3 |
| 420 | MyOS2:178:U178-04 | a057f691a05a |
| 421 | MyOS2:179:U179-01 | 33b9a53f1856 |
| 422 | MyOS2:179:U179-02 | 7d58fed40524 |
| 423 | MyOS2:180:U180-01 | b61f6d469296 |
| 424 | MyOS2:180:U180-02 | 18453b88aa81 |
| 425 | MyOS2:181:U181-01 | c59d6134c344 |
| 426 | MyOS2:181:U181-02 | 51600393a440 |
| 427 | MyOS2:182:U182-01 | 0e9d32b15d9c |
| 428 | MyOS2:182:U182-02 | 33d515188cb4 |
| 429 | MyOS2:183:U183-01 | 0089b1b2a608 |
| 430 | MyOS2:183:U183-02 | 978a09d47d60 |
| 431 | MyOS2:184:U184-01 | a61276300d6e |
| 432 | MyOS2:184:U184-02 | ff5eae979ae6 |
| 433 | MyOS2:184:U184-03 | be51cb302151 |
| 434 | MyOS2:185:U185-01 | 4aa39c73abed |
| 435 | MyOS2:185:U185-02 | f29a766bd645 |
| 436 | MyOS2:186:U186-01 | 7f1a927da803 |
| 437 | MyOS2:186:U186-02 | fdc16e7b2a72 |
| 438 | MyOS2:186:U186-03 | c778924ea706 |
| 439 | MyOS2:187:U187-01 | eb0074962007 |
| 440 | MyOS2:187:U187-02 | 597f12ee2583 |
| 441 | MyOS2:188:U188-01 | c07df81610d2 |
| 442 | MyOS2:188:U188-02 | 067898799631 |
| 443 | MyOS2:189:U189-01 | 425141b94229 |
| 444 | MyOS2:189:U189-02 | 4165178dc901 |
| 445 | MyOS2:190:U190-01 | 204aab63db6a |
| 446 | MyOS2:190:U190-02 | 4a7e7763aae1 |
| 447 | MyOS2:191:U191-01 | b1ae3edebbd6 |
| 448 | MyOS2:191:U191-02 | 698616b54953 |
| 449 | MyOS2:192:U192-01 | e2a72f58d6ff |
| 450 | MyOS2:192:U192-02 | ab2ff9517d73 |
| 451 | MyOS2:193:U193-01 | 0427b297b8d8 |
| 452 | MyOS2:194:U194-01 | 814364c04e06 |
| 453 | MyOS2:195:U195-01 | ace90df6c7df |
| 454 | MyOS2:196:U196-01 | e5b0ae8d8583 |
| 455 | MyOS2:197:U197-01 | f4516c8edb59 |
| 456 | MyOS2:198:U198-01 | 67f7b7257676 |
| 457 | MyOS2:199:U199-01 | ec472f7a5cb9 |
| 458 | MyOS2:200:U200-01 | f48311dec8bf |
| 459 | MyOS2:201:U201-01 | 187e969b68ce |
| 460 | MyOS2:202:U202-01 | 6f28864ac06d |
| 461 | MyOS2:203:U203-01 | 447d37205e3e |
| 462 | MyOS2:204:U204-01 | 8f3e14e701f2 |
| 463 | MyOS2:205:U205-01 | 8c8548b47d9a |
| 464 | MyOS2:206:U206-01 | 3f301e2c313d |
| 465 | MyOS2:207:U207-01 | aae42c6f56ea |
| 466 | CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-01 | cd64fe15d6c7 |
| 467 | CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-02 | ccdaf8007240 |
| 468 | CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-03 | 3c756fb5d221 |
| 469 | MyOS2:208:U208-01 | 9a827ef68302 |
| 470 | CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-01 | 54d15e1fcaea |
| 471 | CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-02 | 140deabf5352 |
| 472 | CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-03 | 37e0ac2347b2 |
| 473 | MyOS2:209:U209-01 | cc3187094069 |
| 474 | CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-01 | f34c530a0f88 |
| 475 | CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-02 | 79d90cdbe35f |
| 476 | MyOS2:210:U210-01 | 045028e6065d |
| 477 | CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-01 | 6bf9e75a00eb |
| 478 | CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-02 | 4b6c95cfa363 |
| 479 | CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-03 | 9670c1b059ef |
| 480 | MyOS2:211:U211-01 | d92daf016079 |
| 481 | CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-01 | 3fbe076cd62d |
| 482 | CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-02 | 0ee39cde3cc8 |
| 483 | CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-03 | e42db4372522 |
| 484 | MyOS2:212:U212-01 | 97339367ef6b |
| 485 | CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-01 | b56f20728eb9 |
| 486 | CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-02 | 941e73e79fb0 |
| 487 | CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-03 | 380c334427e8 |
| 488 | MyOS2:213:U213-01 | a7497e738aeb |
| 489 | CORE-KERNEL-CDEV-RANGE-MAP-213::R213-01 | 5722340c39e0 |
| 490 | CORE-KERNEL-CDEV-RANGE-MAP-213::R213-02 | 770293553f15 |
| 491 | CORE-KERNEL-CDEV-RANGE-MAP-213::R213-03 | 4f6fd68a0d67 |
| 492 | MyOS2:214:U214-01 | b159b9501667 |
| 493 | CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-01 | 311933ec815d |
| 494 | CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-02 | de42ba8cff65 |
| 495 | MyOS2:215:U215-01 | 73490bd08cbd |
| 496 | CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-01 | 2e9f5f0f69d4 |
| 497 | CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-02 | 76d618e494da |
| 498 | CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-03 | f8d9bfa5f314 |
| 499 | CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-04 | 244ffde4a7ba |
| 500 | MyOS2:216:U216-01 | cf714476effd |
| 501 | CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-01 | 0ea42b6059cd |
| 502 | CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-02 | b3418c248d92 |
| 503 | MyOS2:217:U217-01 | 4c4bf4b17278 |
| 504 | CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-01 | acf4513a3901 |
| 505 | CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-02 | 1bf7c64721ec |
| 506 | CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-03 | 90492dd4cfaa |
| 507 | MyOS2:218:U218-01 | 0598705a2eb8 |
| 508 | CORE-KERNEL-FAT-MODE-ATTRS-218::R218-01 | 4d98a6d3f8e6 |
| 509 | CORE-KERNEL-FAT-MODE-ATTRS-218::R218-02 | 9f76c16c46b6 |
| 510 | CORE-KERNEL-FAT-MODE-ATTRS-218::R218-03 | a89f49f68c53 |
| 511 | MyOS2:219:U219-01 | 4dcc47f2b6eb |
| 512 | CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-01 | a7fbad0ae4df |
| 513 | CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-02 | e26d72468f2c |
| 514 | CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-03 | 59a7e22773bd |
| 515 | MyOS2:220:U220-01 | 8757a10cae60 |
| 516 | CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-01 | e4035c7660f6 |
| 517 | CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-02 | de3ce628661c |
| 518 | CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-03 | 407c2bfbf87b |
| 519 | MyOS2:221:U221-01 | 18ae0c4f6971 |
| 520 | CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221::R221-01 | b22e927c9337 |
| 521 | CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221::R221-02 | eeeaed098c62 |
| 522 | MyOS2:222:U222-01 | c2dd460520fa |
| 523 | CORE-KERNEL-PCI-FUNCTION-COORDINATES-222::R222-01 | 92db9df349c7 |
| 524 | MyOS2:223:U223-01 | 6fad60ef8d0f |
| 525 | CORE-KERNEL-PENDING-SIGNAL-SELECTION-223::R223-01 | 85211a2204bc |
| 526 | MyOS2:224:U224-01 | 4e744f32b8e2 |
| 527 | CORE-KERNEL-FAT-FIRST-CLUSTER-FIELDS-224::R224-01 | 3010266ebc85 |

I224 维持已闭 112、本次签闭 1、维持技术待证 73、本批新增技术待证 1、本批新增开放文档 1。224 作者冻结 112/1/74/187、签闭 0；224 审后 113/1/74/188，唯一开放文档是 R224-01。R223-01 的正式签闭在 I224 L227、525、705，32 个旧/新入口见 L183–214，六套旧样本 L220–225；D224 L370–401、403–408，E224 L243–403 分别保留证词。两旧图各 72/32/40/32、抽样各 27/12/15/12。R222-01 的已签门仍可由 AD223 L270–308、D223 L365–387、E223 L227–299 重开。作者原冻、后来审签、现在待核分别登记。

各技术门的原文件以表中别名对应完整路径。所有路径前缀为 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/，表给末两段，按版本和行号直接到原物。签行列是首登文件实有的作者、配置、日期等字段位置（各字段对应关系及原行摘要在 D224 所列索引可逐项查），D224 本件另见 L417。按原类型逐键复开，保留字段名、值、精确空值、嵌套职责、实际缺项、同级见证，不复制往期文章或递归内嵌旧表。

| 首登件 | 版本 | 相对前缀下的文件 | Blob / SHA-256 短12 | 实有签字段物理行 | D224 对照行 |
| --- | --- | --- | --- | --- | --- |
| OD174 | b1399c949365 | kernel-packed-bcd-174/deferred-findings.yaml | c81b9a45724b / 398b6196d06c | 4,5,6,7,13 | 58 |
| OD175 | 3221fd6694e9 | kernel-rtc-calendar-fields-175/deferred-findings.yaml | a66a6c581707 / 5ecce74e398f | 6,7,8,9,16,23 | 59 |
| OD176 | bebc77514916 | kernel-wide-product-scaling-176/deferred-findings.yaml | 77c1375c5c4a / 28dcd06f772c | 6,7,8,9,16,23 | 60 |
| OD177 | b96fa017a84c | kernel-integer-rounding-177/deferred-findings.yaml | 49c4f06742a6 / f79eb0bea32a | 6,7,8,9,16,23 | 61 |
| OD178 | 44222d7c168a | kernel-bit-rotation-sign-extension-178/deferred-findings.yaml | c55110b0bba0 / e3422e41eb11 | 6,7,8,9,16,23 | 62 |
| OD179 | 6ffe327fdab7 | kernel-uuid-guid-field-layout-179/deferred-findings.yaml | 0366cee79d7c / 1aa7483a310e | 5,6,7,8,42,43,44,45,48 | 63 |
| OD180 | 341c0ed276d6 | kernel-elf-info-fields-180/deferred-findings.yaml | 441fb44a45b7 / f493b3e6e9e5 | 6,7,8,9,10,11,12,16,17 | 64 |
| OD181 | f604678d9ef1 | kernel-device-number-fields-181/deferred-findings.yaml | 3dc3a8a1770b / aa103613d1de | 6,7,8,9,10,11,12,16,17 | 65 |
| OD182 | 792c5000c8c5 | kernel-pci-class-dispatch-182/deferred-findings.yaml | e4507e5d6c53 / cc9d65f15dd7 | 6,7,8,9,10,11,12,16,17 | 66 |
| OD183 | e6afac9fce0a | kernel-keyboard-scancode-consumption-183/deferred-findings.yaml | e9a32ec83af6 / f90cf6343285 | 6,7,8,9,10,11,12,16,17 | 67 |
| OD184 | 2c5f2b3a0c4c | kernel-tty-positioned-output-184/deferred-findings.yaml | 54639bb4ce70 / ecb6348da76a | 6,7,8,9,10,11,12,16,17 | 68 |
| OD185 | 3e453ef865ee | kernel-errno-name-lookup-185/deferred-findings.yaml | b0868cf01fcd / ac18921c7d91 | 6,7,8,9,10,11,12,16,17 | 69 |
| OD186 | a920ec4d1014 | kernel-bitmap-complement-186/deferred-findings.yaml | 56094b21993c / f10fc78cfaee | 6,7,8,9,10,11,12,17,18 | 70 |
| OD187 | c7ec472fb901 | kernel-fat-alias-checksum-187/deferred-findings.yaml | 9e1ff679245e / ccc0bdf06a36 | 6,7,8,9,10,11,12,18,19 | 71 |
| OD188 | 40460128d004 | kernel-ata-identify-capacity-188/deferred-findings.yaml | a7234c53395b / 40c213b784e2 | 6,7,8,9,10,11,12,18,19 | 72 |
| OD189 | e8a607809191 | kernel-ata-disk-naming-189/deferred-findings.yaml | cbf9e9cb4833 / 9a332a0f31e3 | 6,7,8,9,10,11,12,14,15 | 73 |
| OD190 | 06c13a4e7176 | kernel-ata-sector-geometry-190/deferred-findings.yaml | d96df92b3c61 / 4c0e6b702b99 | 7,8,9,10,11,12,13,15,16 | 74 |
| OD191 | bca848e9ff22 | kernel-ata-multiple-count-191/deferred-findings.yaml | d4d815625f1d / e15fc8599a69 | 7,8,9,10,11,12,13,14,15 | 75 |
| OD192 | 5d728b2a17cd | kernel-ata-taskfile-address-192/deferred-findings.yaml | 58841c9fb573 / b01ced01cebc | 7,8,9,10,11,12,13,16,17 | 76 |
| OD193 | 6d5a42f56122 | kernel-ata-flush-capability-193/deferred-findings.yaml | f88a0a4333ba / 63c4238d7a8d | 8,9,10,11,12,13,14,17,18 | 77 |
| OD194 | 1c334a46913b | kernel-ata-protocol-classification-194/deferred-findings.yaml | f7244bcd63b3 / e1bf4828b866 | 8,9,10,11,12,13,14,18,19 | 78 |
| OD195 | 5609a30d6b6b | kernel-ata-diagnostic-capabilities-195/deferred-findings.yaml | cf9118a9a75f / 920039973601 | 6,7,8,9,10,11,12,14,15 | 79 |
| OD196 | c1f4a50dcee0 | kernel-ata-sata-feature-validity-196/deferred-findings.yaml | 6a73a3eb70f8 / b2bebf2b1a83 | 7,8,9,10,11,12,13,16,17 | 80 |
| OD197 | cc6afad68774 | kernel-ata-sct-capabilities-197/deferred-findings.yaml | 76c29ce79ada / 0a54c8e9ff91 | 7,8,9,10,11,12,13,15,16 | 81 |
| OD198 | b726e21576be | kernel-ata-status-returns-198/deferred-findings.yaml | 2e987252e037 / fea5f53d413e | 7,8,9,10,11,12,13,16,17 | 82 |
| OD199 | e0e958f2f59d | kernel-ata-cache-settings-199/deferred-findings.yaml | 7ec8b1f35322 / 638b82133d74 | 7,8,9,10,11,12,13,17,18 | 83 |
| OD200 | 1e3cea1b4afd | kernel-byte-case-mapping-200/deferred-findings.yaml | beebd5fe6c80 / 6668aecdfb02 | 8,9,10,11,12,13,14,18,19 | 84 |
| OD201 | 98129d5da5ed | kernel-count-page-orders-201/deferred-findings.yaml | 3275c3664b30 / 54578677248f | 7,8,9,10,11,12,13,18,19 | 85 |
| OD202 | 477102a8ac40 | kernel-cpu-identity-fields-202/deferred-findings.yaml | 92c677039d6b / 2c80d3477f0d | 7,8,9,10,11,12,13,18,19 | 86 |
| OD203 | a057d8d960e4 | kernel-cpu-cache-geometry-203/deferred-findings.yaml | c5be26050255 / 24636fd04f4a | 7,8,9,10,11,12,13,17,18 | 87 |
| OD204 | 37f4f7283f87 | kernel-cpu-capability-words-204/deferred-findings.yaml | 0c80e8b70623 / 0ac02c128bf1 | 7,8,9,10,11,12,13,17,18 | 88 |
| OD205 | 8a36a195b4bd | kernel-dentry-type-state-205/deferred-findings.yaml | 5c86e7df9055 / 617f39ab4f3c | 7,8,9,10,11,12,13,23,24 | 89 |
| OD206 | f0a53e9be8cc | kernel-fs-type-registry-206/deferred-findings.yaml | 82d096df3a93 / 18777c307309 | 7,8,9,10,11,12,13,24,25 | 90 |
| OD207 | b95a7b943914 | kernel-superblock-statfs-207/deferred-findings.yaml | 52d13a9cc2a1 / 1e38ed4e0226 | 7,8,9,10,11,12,13,15,16 | 91 |
| OD208 | 00c3e397cfe8 | kernel-tmpfs-inode-creation-208/deferred-findings.yaml | b57b7087955b / dda1739f0f24 | 7,8,9,10,11,12,13,15,16 | 92 |
| OD209 | c1aa06f3db5c | kernel-dcache-directory-cursor-209/deferred-findings.yaml | 688599f4a9fc / 8272de7c57d6 | 7,8,9,10,11,12,13,15,16 | 93 |
| OD210 | 70ec23a6e021 | kernel-mount-tree-pathwalk-210/deferred-findings.yaml | e92eca9bbbae / 88d0507a6ab3 | 7,8,9,10,11,12,13,15,16 | 94 |
| OD211 | 65bdd0f9361d | kernel-devtmpfs-mount-context-211/deferred-findings.yaml | d9c39d4bd39f / 7614e8786fd1 | 7,8,9,10,11,12,13,15,16 | 95 |
| OD212 | 3c125777367a | kernel-block-device-inode-lookup-212/deferred-findings.yaml | 929aa725b8da / 94b0e5417ead | 6,7,8,9,10,11,12,14,15 | 96 |
| OD213 | ec37b2660cd3 | kernel-cdev-range-map-213/deferred-findings.yaml | 9353dd80a875 / f3fd0791c6dc | 7,8,9,10,11,12,13,16,17 | 97 |
| OD214 | ab5082b86f47 | kernel-hlist-membership-214/deferred-findings.yaml | 44c196272970 / 11a17f1313d4 | 7,8,9,10,11,12,13,16,17 | 98 |
| D215 | db74f81d30f9 | kernel-block-capacity-views-215/deferred-findings.yaml | a7db623e07f0 / 57a495c5ff25 | 7,8,9,10,11,12,13,16,17 | 99 |
| D216 | d4b4805b5cd6 | kernel-list-range-dequeue-216/deferred-findings.yaml | cbb2c3667c7d / 72272935a77f | 7,8,9,10,11,12,13,16,17 | 100 |
| D217 | aac6ed240413 | kernel-pci-header-fields-217/deferred-findings.yaml | 522770f17858 / c3314f23ade2 | 7,8,9,10,11,12,13,16,17,127 | 101 |
| D218 | de0a3519c60a | kernel-fat-mode-attrs-218/deferred-findings.yaml | 34dcb3a025d1 / 97c844b52a87 | 7,8,9,10,11,12,13,16,17,462 | 102 |
| D219 | 10f03c00a907 | kernel-uid-gid-projections-219/deferred-findings.yaml | 299336a5d1dc / 5a34a8435425 | 7,8,9,10,11,12,13,16,17 | 103 |
| D220 | b66fb134d84a | kernel-nice-priority-scales-220/deferred-findings.yaml | 43586e51f037 / 94222f59b7f4 | 7,8,9,10,11,12,13,16,17 | 104 |
| D221 | 9810123f7254 | kernel-folio-extent-geometry-221/deferred-findings.yaml | 1e92fd7efea2 / d35909090da6 | 8,9,10,11,12,13,14,16,17,303 | 105 |
| D222 | bff88e261b48 | kernel-pci-function-coordinates-222/deferred-findings.yaml | 6162a2c185ce / 0bf61f3694bb | 8,9,10,11,12,13,14,16,17,368 | 106 |
| D223 | f87b6085b1a0 | kernel-pending-signal-selection-223/deferred-findings.yaml | 62bc7bbd29f8 / 2ccea048c790 | 8,9,10,11,12,13,14,16,17,396 | 107 |
| D224 | 1031eea0aeac | kernel-fat-first-cluster-fields-224/deferred-findings.yaml | 03eb91bfa6d5 / 1610699ef7b1 | 417 | 417 |

| 限定 ID | 直接首登键 | 首登件和原行 | 原窗含尾短摘要 | D224 / I224 |
| --- | --- | --- | --- | --- |
| CORE-KERNEL-PACKED-BCD-174::U174-01 | /evidence_boundaries/0 | OD174 L51–67 | 56456540ca82 | 296 / 260 |
| CORE-KERNEL-PACKED-BCD-174::U174-02 | /evidence_boundaries/1 | OD174 L68–82 | 4777fd42503f | 297 / 261 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | /evidence_boundaries/0 | OD175 L527–546 | f9ae19f9c959 | 298 / 262 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | /evidence_boundaries/1 | OD175 L547–562 | c29f337548a2 | 299 / 263 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01 | /evidence_boundaries/0 | OD176 L474–493 | 81d43d608ab2 | 300 / 264 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02 | /evidence_boundaries/1 | OD176 L494–508 | 3cbbccd83692 | 301 / 265 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-01 | /evidence_boundaries/0 | OD177 L841–875 | 1adf4dc58399 | 302 / 266 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-02 | /evidence_boundaries/1 | OD177 L876–898 | 9202cfcf5af9 | 303 / 267 |
| MyOS2:178:U178-01 | /evidence_boundaries/0 | OD178 L472–506 | 588cf47ee207 | 304 / 268 |
| MyOS2:178:U178-02 | /evidence_boundaries/1 | OD178 L507–540 | a8b895ad6c59 | 305 / 269 |
| MyOS2:178:U178-03 | /evidence_boundaries/2 | OD178 L541–569 | 8cabcfcb68b4 | 306 / 270 |
| MyOS2:178:U178-04 | /evidence_boundaries/3 | OD178 L570–602 | 8660d3953c3f | 307 / 271 |
| MyOS2:179:U179-01 | /current_evidence_boundaries/0 | OD179 L733–773 | b693c5f7f138 | 308 / 272 |
| MyOS2:179:U179-02 | /current_evidence_boundaries/1 | OD179 L774–814 | 731c3e534b2f | 309 / 273 |
| MyOS2:180:U180-01 | /new_technical_items/0 | OD180 L507–545 | 697552d90a76 | 310 / 274 |
| MyOS2:180:U180-02 | /new_technical_items/1 | OD180 L546–568 | 26e503ca2de4 | 311 / 275 |
| MyOS2:181:U181-01 | /new_technical_gaps/0 | OD181 L799–853 | 1ec50249dd4a | 312 / 276 |
| MyOS2:181:U181-02 | /new_technical_gaps/1 | OD181 L854–904 | 589d566503fe | 313 / 277 |
| MyOS2:182:U182-01 | /new_technical_gaps/0 | OD182 L777–793 | 2b2c5cde6d76 | 314 / 278 |
| MyOS2:182:U182-02 | /new_technical_gaps/1 | OD182 L794–809 | 111b38787c92 | 315 / 279 |
| MyOS2:183:U183-01 | /new_technical_gaps/0 | OD183 L736–754 | 416366a97e86 | 316 / 280 |
| MyOS2:183:U183-02 | /new_technical_gaps/1 | OD183 L755–770 | f4db8f7a5d4a | 317 / 281 |
| MyOS2:184:U184-01 | /new_technical_gaps/0 | OD184 L1088–1098 | f067e1e05d03 | 318 / 282 |
| MyOS2:184:U184-02 | /new_technical_gaps/1 | OD184 L1099–1109 | ecd7329838b4 | 319 / 283 |
| MyOS2:184:U184-03 | /new_technical_gaps/2 | OD184 L1110–1120 | 7955c3a7a7f2 | 320 / 284 |
| MyOS2:185:U185-01 | /new_technical_gaps/0 | OD185 L1869–1892 | bcd81c7cf655 | 321 / 285 |
| MyOS2:185:U185-02 | /new_technical_gaps/1 | OD185 L1893–1908 | 3e5c74b88cf8 | 322 / 286 |
| MyOS2:186:U186-01 | /new_technical_gaps/0 | OD186 L3733–3748 | 559cc037ee23 | 323 / 287 |
| MyOS2:186:U186-02 | /new_technical_gaps/1 | OD186 L3749–3764 | 742018361e7a | 324 / 288 |
| MyOS2:186:U186-03 | /new_technical_gaps/2 | OD186 L3765–3781 | deff99067b86 | 325 / 289 |
| MyOS2:187:U187-01 | /new_technical_gaps/0 | OD187 L908–923 | 171c4102cb71 | 326 / 290 |
| MyOS2:187:U187-02 | /new_technical_gaps/1 | OD187 L924–939 | 7017848c1caf | 327 / 291 |
| MyOS2:188:U188-01 | /new_technical_gaps/0 | OD188 L930–940 | 61798bf7a2ff | 328 / 292 |
| MyOS2:188:U188-02 | /new_technical_gaps/1 | OD188 L941–951 | 52a8c694e7f2 | 329 / 293 |
| MyOS2:189:U189-01 | /new_technical_gaps/0 | OD189 L2126–2160 | 7d91989865cc | 330 / 294 |
| MyOS2:189:U189-02 | /new_technical_gaps/1 | OD189 L2161–2189 | 1bdccdb849c3 | 331 / 295 |
| MyOS2:190:U190-01 | /new_technical_gaps/0 | OD190 L913–928 | cf4b5504dec9 | 332 / 296 |
| MyOS2:190:U190-02 | /new_technical_gaps/1 | OD190 L929–943 | e1e5e305c849 | 333 / 297 |
| MyOS2:191:U191-01 | /new_technical_gaps/0 | OD191 L1920–1936 | b6d773508bb7 | 334 / 298 |
| MyOS2:191:U191-02 | /new_technical_gaps/1 | OD191 L1937–1951 | a0a4c1a9adc5 | 335 / 299 |
| MyOS2:192:U192-01 | /new_technical_gaps/0 | OD192 L3353–3399 | 61ecd11e0dca | 336 / 300 |
| MyOS2:192:U192-02 | /new_technical_gaps/1 | OD192 L3400–3434 | e9505acc85e7 | 337 / 301 |
| MyOS2:193:U193-01 | /new_technical_gaps/0 | OD193 L266 | a9a5c78a2bc6 | 338 / 302 |
| MyOS2:194:U194-01 | /new_technical_gaps/0 | OD194 L315 | 68bcd3d05fbc | 339 / 303 |
| MyOS2:195:U195-01 | /new_technical_gaps/0 | OD195 L233 | 3ac724bd08d8 | 340 / 304 |
| MyOS2:196:U196-01 | /new_technical_gaps/0 | OD196 L175 | 93e9c6b2e554 | 341 / 305 |
| MyOS2:197:U197-01 | /new_technical_gaps/0 | OD197 L252 | 44a31fb5f001 | 342 / 306 |
| MyOS2:198:U198-01 | /new_technical_gaps/0 | OD198 L418 | 9850985475bc | 343 / 307 |
| MyOS2:199:U199-01 | /new_technical_gaps/0 | OD199 L170 | 48c16976fc83 | 344 / 308 |
| MyOS2:200:U200-01 | /new_technical_gaps/0 | OD200 L166 | cbcc3514c58f | 345 / 309 |
| MyOS2:201:U201-01 | /new_technical_gaps/0 | OD201 L174 | c6c452515dd3 | 346 / 310 |
| MyOS2:202:U202-01 | /new_technical_gaps/0 | OD202 L148 | 871cf9a129ed | 347 / 311 |
| MyOS2:203:U203-01 | /new_technical_gaps/0 | OD203 L152 | e3c29607255d | 348 / 312 |
| MyOS2:204:U204-01 | /new_technical_gaps/0 | OD204 L158 | 84abf0e32ef0 | 349 / 313 |
| MyOS2:205:U205-01 | /new_technical_gaps/0 | OD205 L167 | e8652db29612 | 350 / 314 |
| MyOS2:206:U206-01 | /new_technical_gaps/0 | OD206 L683 | 7e915d0869d8 | 351 / 315 |
| MyOS2:207:U207-01 | /new_technical_gaps/0 | OD207 L1209–1328 | 8ed20b9ab9c6 | 352 / 316 |
| MyOS2:208:U208-01 | /history_records/129 | OD208 L5841 | dfd7258f4f33 | 353 / 317 |
| MyOS2:209:U209-01 | /new_technical_gaps/0 | OD209 L1210 | 3e8e152ad43e | 354 / 318 |
| MyOS2:210:U210-01 | /new_technical_gaps/0 | OD210 L187 | dc942d988a7c | 355 / 319 |
| MyOS2:211:U211-01 | /new_technical_gap | OD211 L201 | 21e8c5561356 | 356 / 320 |
| MyOS2:212:U212-01 | /new_technical_gap | OD212 L505 | 619b032fd771 | 357 / 321 |
| MyOS2:213:U213-01 | /new_technical_gap | OD213 L1976 | 3bf4e4068767 | 358 / 322 |
| MyOS2:214:U214-01 | /new_technical_gap/gates | OD214 L3200 | 7c7ff8eb5892 | 359 / 323 |
| MyOS2:215:U215-01 | /new_technical_gap/gate | D215 L4917 | 694ff0864d25 | 360 / 324 |
| MyOS2:216:U216-01 | /new_technical_gap | D216 L3735 | f5251389869a | 361 / 325 |
| MyOS2:217:U217-01 | /new_technical_gap | D217 L117 | 7bfa733e546e | 362 / 326 |
| MyOS2:218:U218-01 | /new_technical_gap | D218 L461 | 4f0134a95f8c | 363 / 327 |
| MyOS2:219:U219-01 | /new_technical_gap | D219 L469 | c4fbd28055fc | 364 / 328 |
| MyOS2:220:U220-01 | /new_technical_gap | D220 L118 | 1f37f2fb67bd | 365 / 329 |
| MyOS2:221:U221-01 | /new_technical_gap | D221 L302 | f2f9f8742b97 | 366 / 330 |
| MyOS2:222:U222-01 | /new_technical_gap | D222 L367 | 83d85f2133a7 | 367 / 331 |
| MyOS2:223:U223-01 | /new_technical_gap | D223 L395 | 7aa15f6b03a5 | 368 / 332 |
| MyOS2:224:U224-01 | /new_technical_gap | D224 L416 | 6e3d503a5491 | 416 / 526 |

U214 的 gates、U215 的 gate 均有外层根及各 12 个同级见证；U216 原缺独立首登时标，有 28 个同级见证。U217–U224 各六个。U223、U224 分别重开其 22 字段；U224 保留同一短项索引、两半字、size 四字节、原高位、簇号/i_size、读写顺序、同一私有对象、Owner 另行授权与另一实例复核等原门。D224 L49–56、I224 L245–256 保留 216–223 各自作者冻结/当时审后计数与原始具名签行；逐批直接重开来源，不将审后回填到原作者。新登记的技术项须针对真正缺失的实际构建及同一对象证据。若确有 U225-01，应在 A/B 实冻回读后以本人真实时间和身份首登，随后 D、T、E、M 按真实先后成形；由另一具名实例在 Owner 另授同一构建及有序非敏感原证后重核。未首登时沿用 113/1/74/188；恰新增一项时才是 113/1/75/189。

## 六件、逐件出处与验收

结果目录为 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/。每件自含自己的 task_id、track、ID、阶段、状态、实派作者规范身份、UUID、客户端型号/档位、UNATTESTED、上海签时、固定基线、实际 inputs_read、source_versions、source_ranges、确切取数键和 open_questions。源表只列本件实际消费的材料；每个引用从本件直接回到仓库相对路径/固定版本/准确行/含尾短摘要，识别定义、调用、控制、题设、旁证与导航。签时消费另列前件真实签名行，与本件作者签名区分。

| 件 | 用于验收的内容及直接出处 |
| --- | --- |
| MANIFEST.md | M 最后签；本件逐项复开前五件签名键与冻结行、B/LF/CR/TAB、Blob、SHA-256、P6、首次 G00、四分支、两 PR、原生阅读/用量和后继停点。 |
| kernel-signal-mask-word-edits.md | T 展示八案两种编辑顺序各步及差分、左右哨兵、读写/变化；本件逐项引 H/SIG/BITS/TY 的取数行、本合同夹具、T224 原消费及 D224 原签和可用证据。 |
| facts-and-boundaries.yaml | A 以类型/表达式生成 72 格与有向端点；给独立冻结签行，逐格能在本件解出夹具、实际操作、值、取次、原行及条件。 |
| kernel-signal-mask-word-edits-paths.dot | B 自建编号集合及八字节位权，逐案独立倒查相应属性与真实箭头，冻结签行单列。 |
| deferred-findings.yaml | D 记 188 已签行、74 原门及真实增量；登记 R224 补正、历史签行、独审门、两图各三份九格直接见证、两图签行与首登原笔。 |
| evidence.md | E 重开两份冻结图及各三案九格，直接核 D/T 真正消费的签时；对 E224 的两头字段及正文两个时间分别给原签。给六处逐字短引与对应完整活动定义，保全原字节、行尾、实际输出行与所有用量边界。 |

P2 正式引文仅置 E，分别在实际定义中取连续 1–5 个原始物理行（含原有制表与行尾）。正文可用逐行链接。以下六组用固定源码原字节生成；设计稿 P6=0/0/0。作者从已冻结六件独立重计正式标签/重开通过/失配，其他五件标签为零，以成品实际计数。

| 引证槽 | 源码符号 | 定义行 / 含尾摘要 | 逐字引文行 / B/LF/CR/TAB / 含尾摘要 |
| --- | --- | --- | --- |
| Q1 | H siginitset | 358–370 / ba43e9212ebf | 361–362 / 49/2/0/6 / 03c8b0e9b841 |
| Q2 | H siginitsetinv | 372–384 / f37404746bc4 | 375–376 / 50/2/0/6 / d0f02fee0611 |
| Q3 | H sigaddsetmask | 340–344 / 7cfd8dc85ef9 | 342–343 / 69/2/0/5 / 36adbe0e0b94 |
| Q4 | H sigdelsetmask | 346–350 / b9b30d73271d | 348–349 / 70/2/0/5 / ecc984a3696c |
| Q5 | H sigtestsetmask | 352–356 / 4a9e2e5a3dcb | 354–355 / 83/2/0/5 / 40c5a9c7724b |
| Q6 | S set_current_blocked | 1120–1124 / 46ac40a240f0 | 1122 / 61/1/0/1 / 5c9f2813b233 |

### 审核与发表

P1 在六件、评论和摘要扫描长十六进制串/私人路径。P2/P6 从源字节比对正式标签、短引、所属定义及每件实际计数。P3 四个实际分支核完整 ref、对象类型、提交和非树项，源固定 time；实时 direct master 两个金丝雀与 time 同 Blob，历史 master 系独立对象。P4 保留整词检索范围、命中原件及区别。P5 声明配置只作选体候选。P7/P8 保留原门、责任和授权，补正不回写旧稿。P9 仅文本原字节，完整本地 P9 和项目运行 NOT_RUN。P10 直接解析 YAML、Markdown、DOT 原文。P11 既有业务仅按本合同定位。P12 分案、边、候选、实取、零取、取次、实际赋值、实变分别计。P13 仅引本人可见原生样本，给时点、序号、输入/缓存/输出/推理/合计及可测峰值，保留实有缺项。

| 配对金丝雀 | 实际版本 | 全件 Blob | 原行 | 含尾 SHA |
| --- | --- | --- | --- | --- |
| [FLAGS](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L41) | a039d9803ade | 6019436417ad | 41 | cbbe2a0a6613 |
| [PANIC](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/debug/panic.c#L79) | a039d9803ade | 2e9d5b195559 | 79 | fbc05cdd7f27 |
| [FLAGS](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/scripts/options_flags.cmake#L41) | 265f8a5a04cd | 6019436417ad | 41 | cbbe2a0a6613 |
| [PANIC](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/debug/panic.c#L79) | 265f8a5a04cd | 2e9d5b195559 | 79 | fbc05cdd7f27 |
| [FLAGS](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/scripts/options_flags.cmake#L40) | e8e60cd19540 | 69f129d529fe | 40 | c507a180ec1d |
| [PANIC](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/debug/panic.c#L79) | e8e60cd19540 | a66882bf491d | 79 | 274d8814828a |

后继作者在真实 G00 后成形六件，冻结后交 X17；X17 独立发表及 G04。由原作者随后独立取固定/活动 Contents 与 API Blob 原字节、逐项旧树、两 PR 全部分页与唯一回执，再签 READY_FOR_MAINLINE_REVIEW / STOP_WRITING。另一具名独审独立判技术/正式/D00 并核五次签时消费、两图、历史索引和引文。X17 采纳裁定并同轮发表 226 合同和检查点，执行前五批停点如上。全程仅阶段 2 书面普通值，无项目程序、编译、Graphviz、VM、设备 I/O 或运行结论。

### 本席规范实读与签署

| 序 | 原件或归档成员 | 实读物理行 | 源件 SHA-256 短12 |
| --- | --- | --- | --- |
| 1 | agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md | 1–610 | 199d80aca4e3 |
| 2 | agent-workspace/README.md | 1–52 | 3eacc59b473a |
| 3 | agent-workspace/conventions.md | 1–63 | 78cf52c177ed |
| 4 | agent-workspace/tasks/00-gpt-task-protocol-v2.md | 1–117 | 3a38f239f4a8 |
| 5 | agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md | 1–108 | 87611ad53e68 |
| 6 | agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md | 1–41 | 9fbdaf9a174b |
| 7 | agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md | 1–45 | 3c4665950f27 |
| 8 | agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md | 1–79 | a60f26834a71 |
| 9 | agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md | 1–68 | 4170527390d2 |
| 10 | agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md | 1–58 | e2f8e1ad062d |
| 11 | agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md | 1–65 | 256e51a561a5 |
| 12 | agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md | 1–68 | 94610f2cbccc |
| 13 | agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md | 1–140 | b48ecd092860 |
| 14 | agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md | 1–59 | 078c013e797e |
| 15 | agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md | 1–67 | 15df133f06ce |
| 16 | agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md | 1–122 | 5663f6a293fe |
| 17 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/06-independent-design/49-common-guidance-1.1-r10.359-release.md | 1–17 | 747381e11a89 |
| 18 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/04-pack.md | 1–35 | d93ef66c34dc |
| 19 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/05-distribution.md | 1–33 | 2895ff5b585b |
| 20 | current/behavior-guidance-entry.md | 1–49 | b6f90a7ded46 |
| 21 | agent-guidance/model-registry.md | 1–94 | d028276fd654 |
| 22 | README.md | 1–44 | 6470d9888f7e |
| 23 | commands/receive-mnemosyne-handoff.md | 1–86 | 27c9c8ae49f3 |
| 24 | current/human-approved-spec.md | 186–205 | 6565dda20b88 |
| 25 | notes/registries/project-research-display-name-registry-v0.1.md | 445–595 | 44623fc0b5cd |
| 26 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/07-review-kit.tar.gz · README.md | 1–19 | 2022395d8ee4 |
| 27 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/07-review-kit.tar.gz · archive/agent-guidance/norm-candidates/README.md | 1–94 | 8a04c2610fe0 |
| 28 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/07-review-kit.tar.gz · FULL-RULES.md | 1–572 | c875594cc212 |

224 实发六件的目录为 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/。以下是本文消费的直接路径和物理行；实际字节与同轮发表候选逐件相等。

| 固定文件（exec 1031eea0aeac） | B/LF/CR/TAB | Blob / SHA-256 短12 | 消费原段及含尾 SHA |
| --- | --- | --- | --- |
| [M224 · MANIFEST.md](https://github.com/08822407d/MyOS2/blob/1031eea0aeac/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/MANIFEST.md) | 44563/127/0/0 | cbfb70d560c9 / 7a602be140ea | L35 5d0d2f0ce8c9，L61 324f43e97312 |
| [T224 · kernel-fat-first-cluster-fields.md](https://github.com/08822407d/MyOS2/blob/1031eea0aeac/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/kernel-fat-first-cluster-fields.md) | 53458/187/0/0 | c2f37aa85d85 / a4dc728b4cf8 | L31–33 d35aeb1f5ae6，L38–39 221d58d993fb，L181 2b93d6e900f1 |
| [A224 · facts-and-boundaries.yaml](https://github.com/08822407d/MyOS2/blob/1031eea0aeac/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/facts-and-boundaries.yaml) | 324242/154/0/0 | b3039cec8ecd / c3a620e3bc2a | L35–36 9a0c55e77526，L129 cf50ee945d71 |
| [B224 · kernel-fat-first-cluster-fields-paths.dot](https://github.com/08822407d/MyOS2/blob/1031eea0aeac/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/kernel-fat-first-cluster-fields-paths.dot) | 370092/175/0/0 | 467724c2489a / f6c63a606845 | L35–36 e0955540da4f，L39 010e489bb547 |
| [D224 · deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/1031eea0aeac/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/deferred-findings.yaml) | 1593474/417/0/0 | 03eb91bfa6d5 / 1610699ef7b1 | L37–42 18cbe2d491f2，L45–47 16d2dbd34ae8，L49–56 a6d29bf852e8，L58–107 6c96a8a12600，L109–294 530d3d1641ea，L296–368 e38cf117eb7e，L370–401 4de6c5a65f7f，L403–408 fdba7703d676，L410–417 de05f69047af |
| [E224 · evidence.md](https://github.com/08822407d/MyOS2/blob/1031eea0aeac/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/evidence.md) | 325923/410/4/16 | b7ce3b611efc / 97113776295e | L31–33 fd94bc59c9d3，L36–37 f3fd22ec6fad，L39 5fcfdbfe02ed，L243–403 90e79133a590，L408 9672e64e1bff |

设计者原生用量样本 423，UTC 2026-12-20T14:07:29.200Z，事件摘要 191a556f9f1b。截至该时，输入 6043793，其中缓存 5652550，输出 19696，其中推理 5783，合计 6063489，已见单次输入峰值 243980，可见上下文窗 258400。

后继合同设计签署　MYOS2-LEAD-002-CODEX-DESIGN-225　01a293c0-a569-7ae1-9886-b2daa0950e78　gpt-6.2-astra / max　UNATTESTED　2026-12-20T22:09:28.660+08:00（上海）。
