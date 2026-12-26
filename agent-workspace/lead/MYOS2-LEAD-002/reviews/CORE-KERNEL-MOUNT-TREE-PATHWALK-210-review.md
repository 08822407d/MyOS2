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
- agent-workspace/lead/MYOS2-LEAD-002/280-kernel-mount-tree-pathwalk-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/kernel-mount-tree-pathwalk.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/kernel-mount-tree-pathwalk-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/evidence.md
open_questions:
- R210-01 双路各 29 轮中分列 NS L62、63、66 的父、链头、首结点和锚比较，回核两图全部 E2 和两路 E 样本。
- R210-02 两图各六次命中区分 NS L70 和 L99 两个函数返回、L96 检查与 L97 局部赋值，逐份复核 E5 和 E 的两路样本。
- R210-03 按 M/T 的头部与正文逐个消费点补本件源版本、用途和带行尾摘要的窄窗，复查六件同类引用。
- MyOS2:210:U210-01 与其余 59 项技术待证按各自原门办理。
followup_id: CORE-KERNEL-MOUNT-TREE-PATHWALK-210
role_instances:
  coordinator:
    task_id: 01a2774a-a608-7312-9911-47c115a34886
    canonical: MYOS2-A-X16
    client_model: gpt-6.3-astra
    client_effort: ultra
    backend_attestation: UNATTESTED
  author:
    task_id: 01a28d7b-3a98-7651-b460-9144f1e87139
    canonical: MYOS2-LEAD-002-CODEX-EXEC-70
    client_model: gpt-6.2-sol
    client_effort: max
    backend_attestation: UNATTESTED
  review:
    task_id: 01a28d98-b018-7c02-ab4e-7d11f628096f
    canonical: MYOS2-LEAD-002-CODEX-REVIEW-210
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
  design:
    task_id: 01a28daa-d089-7ff3-979e-e73b2f9e76d4
    canonical: MYOS2-LEAD-002-CODEX-DESIGN-211
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
author: MYOS2-LEAD-002-CODEX-EXEC-70
independent_review_by: MYOS2-LEAD-002-CODEX-REVIEW-210
successor_design_by: MYOS2-LEAD-002-CODEX-DESIGN-211
published_by: MYOS2-A-X16
reviewed_exec_short12: 70ec23a6e021
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
author_P6: 6/6/0
independent_recheck_P6: 6/6/0
independent_report_sha256_short12: 9e7c827d35ab
designed_contract_sha256_short12: dc5544fabf08
D00:
- R210-01
- R210-02
- R210-03
closed_items:
- R209-01
- R209-02
actual_exec_G04: PASS
lead_G04_at_publication: PENDING_POST_PUBLICATION
full_local_P9: NOT_RUN
---

# 第210批独立技术裁定与主线采纳

第 210 批有界挂载模型通过，正式文档退回。W 的 14 轮探测到达 9 个候选，命中 6 次。两图各 64/50/14/62，样本各 24/19/5/26。R209-01、R209-02 逐项签闭。新开 R210-01 的链头与锚取址出处、R210-02 的命中赋值与返回分类、R210-03 的逐件消费证据。独审后 77/3/60。

采纳 REVIEW-210 对执行提交 70ec23a6e021 的独立裁定。技术 PASS_BOUNDED_SOURCE_MODEL，正式 RETURN_DOCUMENTATION。P 四次挂接有 12 次挂载字段写、16 次邻接写和 4 次 count 写。W/L/Y 的探测轮数为 14/10/5，命中 6/3/1。两图各 64/50/14/62，三案样本各 24/19/5/26。作者与独审 P6 均 6/6/0。R209-01 依两路 W01 拒首点的原笔、实到时间线与 W02 对照签闭。R209-02 依 15 案逐次选择与扫描、W07/E6 两图和旧 E 四处样本、W05/W08 对照签闭。新开 R210-01、R210-02、R210-03，分别补双路探测和 E2 的链头与锚来源、E5 命中时赋值与两个 typed 返回，以及 M/T 的逐件消费版本与窄窗。作者冻结 75/2/60，独审后 77/3/60，共 140 个限定 ID。60 项技术待证各凭原授权和证据门。完整本地 P9 与项目运行 NOT_RUN。210 裁定、检查点及 211 合同发表回读后暂停在 211 作者派发前。

MYOS2-LEAD-002-CODEX-EXEC-70 已完成本人 G04 并 STOP_WRITING。[唯一作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7864481969)

技术裁定原文由 MYOS2-LEAD-002-CODEX-REVIEW-210 提交。MYOS2-A-X16 核验版本、署名及范围后采纳。MYOS2-LEAD-002-CODEX-DESIGN-211 提交[后继合同](../281-kernel-devtmpfs-mount-context-contract.md)。

以下为独审原件，SHA-256 短12 为 `9e7c827d35ab`。

---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-MOUNT-TREE-PATHWALK-210
batch: 210
record_type: independent_technical_review
evidence_class: 阶段 2 固定文本、普通有效对象的有序值、真实发表原件和原始字节
produced_by: gpt-6.2-astra
authored_by: MYOS2-LEAD-002-CODEX-REVIEW-210
reviewer_task_id: 01a28d98-b018-7c02-ab4e-7d11f628096f
model_per_owner: gpt-6.2-astra / max
client_model: gpt-6.2-astra
client_reasoning_effort: max
backend_attestation: UNATTESTED
date: '2026-12-19'
date_timezone: Asia/Shanghai
reviewed_at: '2026-12-19T17:37:23+08:00'
phase: 2
status: final
read_channel: mixed
read_channel_detail: 本席原生分段返回、固定 Git 对象和本机保存的两次 G04 原字节
base_snapshot: time @ a039d9803ade
source_pin_short12: a039d9803ade
released_lead_short12: c851c1021562
reviewed_exec_short12: 70ec23a6e021
exec_parent_short12: c1aa06f3db5c
execution_source: MyOS2 工作令第 30、31 条与 Owner 本窗直接决定
owner_turn: 01a28c78-1aae-7d20-a741-3d4dbc5552d9
coordinator: MYOS2-A-X16
coordinator_task_id: 01a2774a-a608-7312-9911-47c115a34886
publication_assignment: MYOS2-A-X16
contract_designed_by: MYOS2-LEAD-002-CODEX-DESIGN-210
designer_task_id: 01a28d67-4c5f-72a1-902a-cde644683bb1
result_authored_by: MYOS2-LEAD-002-CODEX-EXEC-70
author_task_id: 01a28d7b-3a98-7651-b460-9144f1e87139
bounded_technical: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
D00:
- CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-01
- CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-02
- CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-03
closed_by_review:
- CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-01
- CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-02
author_freeze_disposition:
- 75
- 2
- 60
independent_disposition:
- 77
- 3
- 60
full_local_P9: NOT_RUN
runtime: NOT_RUN
recheck_p6: 6/6/0
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/280-kernel-mount-tree-pathwalk-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-19-dcache-directory-cursor209-reviewed-mount-tree-pathwalk210.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/kernel-mount-tree-pathwalk.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/kernel-mount-tree-pathwalk-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/evidence.md
- mykernel/fs/vfs/namespace.c
- mykernel/fs/vfs/namei.c
- mykernel/include/linux/fs/mount.h
- mykernel/lib/list/double_list.h
- mykernel/lib/list/double_list_types.h
- mykernel/include/linux/fs/fs.h
- mykernel/fs/vfs/libfs.c
- mykernel/fs/vfs/readdir.c
- mykernel/include/linux/kernel/asm-generic/rwonce.h
- mykernel/fs/vfs/dcache.c
- mykernel/scripts/options_flags.cmake
- snapshots/window-206-210/round-209/reviewer-notes/original.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/deferred-findings.yaml
open_questions:
- R210-01 双路各 29 轮中分列 NS L62、63、66 的父、链头、首结点和锚比较，回核两图全部 E2 和两路 E 样本。
- R210-02 两图各六次命中区分 NS L70 和 L99 两个函数返回、L96 检查与 L97 局部赋值，逐份复核 E5 和 E 的两路样本。
- R210-03 按 M/T 的头部与正文逐个消费点补本件源版本、用途和带行尾摘要的窄窗，复查六件同类引用。
- MyOS2:210:U210-01 与其余 59 项技术待证按各自原门办理。
---

# 第 210 批普通挂载树与路径行走独立审查

**技术裁定 PASS_BOUNDED_SOURCE_MODEL。正式裁定 RETURN_DOCUMENTATION。** 四次挂接、19 次向下调用和 6 个点点分量的普通值均能从固定源码复得。75/2/60 是作者停笔账。两项原 R209 已分别达到判闭门，本席签闭。以下三项本批文档问题各有独立补正门。本席签后为 **77 项已闭文档、3 项开放文档、60 项技术待证**。

## 具名原件与执行边界

本席 REVIEW-210 由 X16 在 Owner 第 206–210 批授权内实派。280 号合同的设计、EXEC-70 的执行和本次独审各有独立原生任务，真实身份列于文首。16 项项目规范、MA 1.1-r10.359 共用及配套全文、Mne 指定局部共 28 项，13 个完整原生返回均由本人随后确认，末段至 FULL-RULES.md 第 572 行。私有阅读凭据短摘要 935987a92fba。正式依据为工作令和 Owner 本窗原决定。

从 lead 的实际提交 c851c1021562 重取三件，父 e3dbed8061ab，树 afba570eb428。表内三件各对活动 Contents、固定 Contents、API Blob 与 Git 原字节。I209 的 410 行原卷唯一完整嵌在 AD209 第 89–498 行，实际偏移 +88。I208 和 I207 的原卷在各自发表层偏移 +89、+86。 [C280 L667–686](https://github.com/08822407d/MyOS2/blob/c851c1021562/agent-workspace/lead/MYOS2-LEAD-002/280-kernel-mount-tree-pathwalk-contract.md#L667-L686) [AD209 L77–90](https://github.com/08822407d/MyOS2/blob/c851c1021562/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209-review.md#L77-L90) [K209 L1–30](https://github.com/08822407d/MyOS2/blob/c851c1021562/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-19-dcache-directory-cursor209-reviewed-mount-tree-pathwalk210.md#L1-L30)

| lead 原件 | Git Blob 短 12 | SHA-256 短 12 | 字节 | LF |
|---|---|---|---|---|
| C280 | 06783b2c2ace | 870758e95b9b | 82961 | 851 |
| AD209 | 79ffcaaee10b | 2110fc9c618d | 50092 | 498 |
| K209 | e5581a4fc268 | 5f8a59a47b7b | 10166 | 165 |

EXEC-70 首次 G00 于上海时间 16:47:22。X16 已发表执行提交 70ec23a6e021，父 c1aa06f3db5c。Git 的唯一差异为合同给定目录新增六件。原树 2584 个非树项逐项相同，新树 2590 项。17:16:36 主线 G04 与 17:17:27 作者 G04 各有保存的活动/固定 Contents 与 API Blob。本席逐字对固定 Git、双方原始返回和作者候选。17:18:18 作者已停笔，G04 原笔短摘要 add6dab4945a，停笔件 00f7f5cc88e3。PR 16、17 的 issue、inline、review 页均查至空页，共 512 个正标记对应唯一原号、873 个负标记为零，本批作者回执仅一处。[执行发表回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7864481969)

| 本报告简称 / 执行件 | Git Blob 短 12 | SHA-256 短 12 | 字节 / LF | 逐件版本 / 已登记顶层行段 |
|---|---|---|---|---|
| M · MANIFEST.md | aedb46fa71ef | 0324c3503e58 | 56765 / 127 | 23 / 61 |
| T · kernel-mount-tree-pathwalk.md | ab4a38756d11 | 5bc46dcfb5ae | 55509 / 124 | 34 / 98 |
| A · facts-and-boundaries.yaml | 0f972fef7d0a | bfc5ae2d7877 | 567277 / 188 | 27 / 574 |
| B · kernel-mount-tree-pathwalk-paths.dot | 580b4ee51675 | a53b14814ceb | 581246 / 184 | 27 / 574 |
| D · deferred-findings.yaml | e92eca9bbbae | 88d0507a6ab3 | 834185 / 187 | 35 / 12 |
| E · evidence.md | b72b6d861a77 | e8b1d9b41d60 | 351899 / 270 | 30 / 434 |

六件合 2446881 字节。A 是 YAML 顺推，B 是以挂接登记和逐父序列反建的 DOT，D 为延期台账，E 为证据。M、T、E 的 P/W/L/Y 头部组计数、两图组计数与本次独立明细相合。六件作者头的 G04 和验收均为冻结时的 PENDING 口径，后续 G04、停笔和本次独审依各自原件登记。

固定完整 ref `refs/remotes/origin/time` 指向 a039d9803ade，树 fa8d26ffa2cf。`refs/remotes/origin/master` 指向 265f8a5a04cd，树 6573fbc8756d。两者配置 L41 与 panic L79 的 Blob 均为 6019436417ad、2e9d5b195559，行和值同为 2/2。历史 source-master 的 `refs/heads/master` 指向 e8e60cd19540，树 80e16693f6cf，其 L40、L79 分别为大模型 PIE 与 raw_smp_processor_id，Blob 为 69f129d529fe、a66882bf491d。各用对应提交、树与路径区分。 [M L41–45](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/MANIFEST.md#L41-L45) [E L39–42](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/evidence.md#L39-L42)

## P0 至 P4 的成员与写序

从全体自环及各自根开始，在纸面模型中按父分组保存孩子的插入次序，再把锚接在正序与逆序两端重建每个节点。R 根为 r，A、B 都持 SB_S 和 s，C 根为 c，D 根为 d。每次用旧尾定位 prev 和 next，先复算再对 A、B 各五个快照及各四次写表。 [C280 L692–709](https://github.com/08822407d/MyOS2/blob/c851c1021562/agent-workspace/lead/MYOS2-LEAD-002/280-kernel-mount-tree-pathwalk-contract.md#L692-L709) [A L42–55](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/facts-and-boundaries.yaml#L42-L55) [B L42–55](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/kernel-mount-tree-pathwalk-paths.dot#L42-L55)

| 步 | 接入 | 新父正向环 | 当次 prev / next | count |
|---|---|---|---|---|
| P1 | A→R，MPx / x | R锚 → A → R锚 | R锚 / R锚 | 0→1 |
| P2 | B→R，MPy / y | R锚 → A → B → R锚 | A.child / R锚 | 1→2 |
| P3 | C→A，MPu / u | A锚 → C → A锚 | A锚 / A锚 | 0→1 |
| P4 | D→C，MPc / c | C锚 → D → C锚 | C锚 / C锚 | 0→1 |

每次 NS L374 调 attach_recursive_mnt，L345 以父、mp、子调用 mnt_set_mountpoint，L151、152、153 依次写子 mountpoint、parent、mp。L154 进入尾插。LIST L163–165 的六个条件均求值为假，L167 返回 true，L190 的 !valid 为假。L193–196 依次写 next.prev、new.next、new.prev、prev.next，末项经 WRITE_ONCE。L666 才增加 count。P2 把 R 锚.prev 从 A.child 写为 B.child，把 A.child.next 从锚写为 B.child。A、B 的嵌入挂载身份各自保留。 [NS L148–155](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namespace.c#L148-L155) [NS L345–349](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namespace.c#L345-L349) [NS L367–375](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namespace.c#L367-L375) [LIST L160–167](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L160-L167) [LIST L189–196](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L189-L196) [LIST L664–667](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L664-L667)

四次挂接有 12 个挂载字段写、16 个邻接写和 4 个 count 写。每次按调用栈先返回 bool true，随后三个列表函数和一个挂载函数各返回 void，最后由 NS L349 和 L374 逐层返回 int 0。四个 mp.m_count 各保持 1，五个既有 mnt_root、mnt_sb、mnt_flags 的执行写数均为零。头文件配置门、double_list.c 的先定义后 include、DEBUG 前缀及 WRITE_ONCE 原式均为固定文本依据。实际构建选择另依 U210-01。 [LIST L138](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L138) [LC L1–2](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.c#L1-L2) [DBG L6–16](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/compiler/myos_debug_option.h#L6-L16) [ONCE L54–63](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/rwonce.h#L54-L63) [TIME_OPT L16–23](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L16-L23)

## W 的有序探测与两份图本体

每案从合同指定的 P 快照和 nd 入对开始。NI L251、252 把 nd 的 vfsmount 与单独给入的 dentry 组成局部 pair。NS L62–70 从父的子链正向扫描，先比较父的嵌入挂载，再比较挂载点 dentry，首中即返。NI L234 先换 mnt，L235 再取新根，L237 回头。末次 NS L72、99 顺序返回两种类型的空指针，NI L239、254 返回 int 0，L297 为假，L300 整对覆写 nd，L302 产生 const char * NULL。 [NS L60–73](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namespace.c#L60-L73) [NS L91–100](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namespace.c#L91-L100) [NI L223–242](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namei.c#L223-L242) [NI L248–255](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namei.c#L248-L255) [NI L293–303](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namei.c#L293-L303) [ERR L26–29](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/err.h#L26-L29)

| 案 | 树 / nd / 实参 | 各轮查询与到达候选 | E2 读取的首结点或锚 | 终对 | 走边 E 序号 |
|---|---|---|---|---|---|
| W01 | P0 / (R,r) / x | (R,x) 空链 | R.锚 | (R,x) | 1 2 4 8 |
| W02 | P1 / (R,r) / x | (R,x) A✓ → (A,s) 空链 | A.child → A.锚 | (A,s) | 1 2 3 5 7 2 4 8 |
| W03 | P2 / (R,r) / y | (R,y) A×,B✓ → (B,s) 空链 | A.child → B.锚 | (B,s) | 1 2 3 6 3 5 7 2 4 8 |
| W04 | P4 / (R,r) / z | (R,z) A×,B×→锚 | A.child | (R,z) | 1 2 3 6 3 6 4 8 |
| W05 | P3 / (A,s) / u | (A,u) C✓ → (C,c) 空链 | C.child → C.锚 | (C,c) | 1 2 3 5 7 2 4 8 |
| W06 | P4 / (A,s) / u | (A,u) C✓ → (C,c) D✓ → (D,d) 空链 | C.child → D.child → D.锚 | (D,d) | 1 2 3 5 7 2 3 5 7 2 4 8 |
| W07 | P4 / (B,s) / u | (B,u) 空链 | B.锚 | (B,u) | 1 2 4 8 |
| W08 | P4 / (C,c) / c | (C,c) D✓ → (D,d) 空链 | D.child → D.锚 | (D,d) | 1 2 3 5 7 2 4 8 |

W 共 14 轮，7 轮首结点为孩子，7 轮首结点为锚。NS L66 有 9 次候选真和 8 次锚终止，步进 3 次。9 次父等式都真，挂载点等式 6 真、3 假，9 次都求值。6 次换根后再探，8 次整对复制。W03 跳过 A 再命中 B。W04 先后检 A、B 后到锚。W05 与 W06 的差别来自 P4 在 C 根 c 接入 D。W07 即使用与 A 相同的 s 和 SB_S，当前仍为 B 的空子链。W08 直接用 c 也命中 D。 [A L57–64](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/facts-and-boundaries.yaml#L57-L64) [B L57–64](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/kernel-mount-tree-pathwalk-paths.dot#L57-L64)

分别解码 A L115–178 的 64 个 YAML 实体行，和 B 的 8 个有向边上 64 条 W 属性。逐案从 ENTRY 顺行至唯一 DONE，逐边对源访问序号、查询对、当前节点、已恢复的 mount、候选/锚、guard 左右值、求值和穿越序号、未选原因、动作以及两个终点字段。源未达无访问，同源未选分支记录该次 guard，动作为空。E1/E2 无条件，E7 依命中回 PROBE，唯一终点边是 E8。全部边的入出和各案路径均从实体再算。 [A L98–115](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/facts-and-boundaries.yaml#L98-L115) [A L179–188](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/facts-and-boundaries.yaml#L179-L188) [B L103–122](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/kernel-mount-tree-pathwalk-paths.dot#L103-L122) [B L175–184](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/kernel-mount-tree-pathwalk-paths.dot#L175-L184)

| 边 | 方向 | 每图全量 格/正/零/穿越 | 取值点 |
|---|---|---|---|
| E1 | ENTRY→PROBE | 8/8/0/8 | NI 251、252 种入 |
| E2 | PROBE→NEXT | 8/8/0/14 | NI 231 发起、NS 62/63/66 定位与取首结点 |
| E3 | NEXT→CMP | 8/6/2/9 | NS 66 非锚、68 恢复孩子 |
| E4 | NEXT→MISS | 8/8/0/8 | NS 66 到锚、72 空返回 |
| E5 | CMP→HIT | 8/5/3/6 | NS 69 复合条件真、70 命中 |
| E6 | CMP→NEXT | 8/2/6/3 | NS 69 假，66 步进 |
| E7 | HIT→PROBE | 8/5/3/6 | NI 232 真、234/235 换入、237 继续 |
| E8 | MISS→DONE | 8/8/0/8 | NI 232 假、239/254/300/302 收尾 |

每图 7 节点、8 边、无孤点。全图 64/50/14/62，50 个有走边的坐标合 12 次重复穿越。按边格合计 88 次源访问，24 格有多次访问。W03/W06/W07 每图 24/19/5/26，重复穿越 7。E 的两份各 24 行头部样本及正文 L200–223、229–252 逐格照原字节行号和摘要重解，对两图各自的 guard 与动作，包括下列须补正的原值。 [E L39](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/evidence.md#L39) [E L47–48](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/evidence.md#L47-L48) [E L200–223](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/evidence.md#L200-L223) [E L229–252](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/evidence.md#L229-L252)

## 连续 L、Y 与调用层次

L  的独立起点为 (R,r)。各步终对为 (A,s) → (D,d) → (D,h) → (D,d) → (A,s) → (R,r) → (R,r)。

Y  的独立起点为 (R,r)。各步终对为 (B,s) → (B,u) → (B,s) → (R,r)。

| 上行步 | 入对 | choose 访问/中间对 | 读父与内层实参 | 终对 |
|---|---|---|---|---|
| L4 | (D,h) | 未到挂载根 | h.d_parent=d | (D,d) |
| L5 | (D,d) | D 的 c 等于 C 根，继续 C→A，选 (A,u) 并写入 nd | u.d_parent=s | (A,s) |
| L6 | (A,s) | A→R 选 (R,x)，写入 nd | x.d_parent=r | (R,r) |
| L7 | (R,r) | R 无父，choose 返回 false，经 goto in_root | follow 返回 NULL，从当前 r 调 step_into | (R,r) |
| Y3 | (B,u) | 未到挂载根 | u.d_parent=s | (B,s) |
| Y4 | (B,s) | B→R 选 (R,y)，写入 nd | y.d_parent=r | (R,r) |

NI L387 的根相等条件成功时经 MNT L85 的 container_of 和 L90 的父比较进入 NI L202。每轮先取旧挂载点 L204，再换父 L206。本夹具每个 L207 都假，第二根条件 L208 均短路。L210 为真时才在 L212、213 写选定 pair 并于 L214 返回 true。L394 与 L397–400 的读父接在其后。L7 直接走 L392、402，再由 L417、418 取当前 dentry。六个点点分量的 IS_ERR 都假，实际根屏障、错误路径和运行环境依各自证据门。 [NI L199–218](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namei.c#L199-L218) [NI L383–403](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namei.c#L383-L403) [NI L407–425](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namei.c#L407-L425) [MNT L83–91](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/mount.h#L83-L91) [A L66–76](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/facts-and-boundaries.yaml#L66-L76) [B L66–76](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/kernel-mount-tree-pathwalk-paths.dot#L66-L76)

| 组 | step_into | probe | 候选 | 命中 / 锚终止 | 父/挂载点比较 | 局部成员写 / 整对复制 |
|---|---|---|---|---|---|---|
| W | 8 | 14 | 9 | 6 / 8 | 9 / 9 | 28 / 8 |
| L | 7 | 10 | 9 | 3 / 7 | 9 / 9 | 20 / 7 |
| Y | 4 | 5 | 4 | 1 / 4 | 4 / 4 | 10 / 4 |

L 的四个根测试三真，父循环 3 次、跳相等根 1 次、选成 2 次、选空 1 次、d_parent 读取 3 次。三次以 parent、一次以 current 作嵌套实参，嵌套探测 4 轮。Y 的两个根测试一真，父循环 1 次、选成 1 次、选空 0 次，d_parent 与嵌套探测各 2 次。

## 第 209 批两项独立签闭

本席先从固定 FS、LIB、RE 重做点项与选择器，用旧 279 合同重建八个独立入口及 S 的双 file 连续状态，再与旧 A209/B209 的原时序、旧图、旧 E 和新两路逐案比较。A/B L78–79、82–96 保留原值和补正，E L43–49、254–268 可复开。 [C280 L757–784](https://github.com/08822407d/MyOS2/blob/c851c1021562/agent-workspace/lead/MYOS2-LEAD-002/280-kernel-mount-tree-pathwalk-contract.md#L757-L784) [A L78–96](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/facts-and-boundaries.yaml#L78-L96) [B L78–96](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/kernel-mount-tree-pathwalk-paths.dot#L78-L96) [E L254–268](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/evidence.md#L254-L268)

**R209-01 本席签闭。** I209 L211、213、377 对应 AD209 L299、301、465，行摘要依次 92561c08ad87、05bd903c103f、d56cd440b9ec。旧两路 W01.timeline L645 分别为 54697e4e7a1d、07a34f0c6e29，旧序把 FS L3462 混入首点被拒之后。实算 RE L45 种入 0，FS L3457 真，L3458 投递 (W01.ctx,".",1,0,0,0) 返回 int 7，L3459 返回 bool false，第二条件未求值。LIB L235 完成外层判断，L236 返回 int 0，再于 RE L48 给 X.f_pos 等值写 0→0 一次，L51 返回 0。W02 的首个点得 0，L3460 置 1，L3462 真，第二次回调于 L3463 被拒，L3464 才返回 false。其余 13 案纵使第一比较为假也进入 L3462。15 案两路的点项时间线、回调六参、返回、位置回写和终点逐一相符。旧 W01 的 A L948–957 及 B L977 起间距 9 的十格均为 10/1/9/1。 [AD209 L299–301](https://github.com/08822407d/MyOS2/blob/c851c1021562/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209-review.md#L299-L301) [AD209 L465](https://github.com/08822407d/MyOS2/blob/c851c1021562/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209-review.md#L465) [FS L3455–3468](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L3455-L3468) [LIB L235–243](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/libfs.c#L235-L243) [RE L45–51](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/readdir.c#L45-L51) [A209 L645](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/facts-and-boundaries.yaml#L645) [B209 L645](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/kernel-dcache-directory-cursor-paths.dot#L645)

**R209-02 本席签闭。** I209 L215/217/219/378 对应 AD209 L303/305/307/466，行摘要为 76154929a59a、05d97bacce04、bfb83861a1dd、a3ffa0baecf0。原 A209/B209 L617 来源索引分别 83276fe9e650、74898627bfa1。旧稿把共同导航列成当案动作。由两路原格、旧 E 两组头和正文重切，W07/E6 的旧 A L1013 为 a125ac18b077，旧 B L1028 为 8b30c17544fe，旧 E 头 L645、646 为 f3a262368543、d523ed22c0b0，正文 L784、831 为 82e44626a2a0、01d2fee4afd8。原六处均保留旧范围。实到 C.next==C，LIST L431 真，LIB L240 的 !empty 假，L243 返回 int 0。RE L48 将 X.f_pos 等值写 5→5 一次，L51 才返回 int 0。本案走 E2/E4/E6 到 NO_CURSOR，扫描与 dput 均未调用。新 A/B 及新 E 将实际 guard、动作和导航分栏，旧图计数及窗口逐件回开。 [AD209 L303–307](https://github.com/08822407d/MyOS2/blob/c851c1021562/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209-review.md#L303-L307) [AD209 L466](https://github.com/08822407d/MyOS2/blob/c851c1021562/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209-review.md#L466) [A209 L1013](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/facts-and-boundaries.yaml#L1013) [B209 L1028](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/kernel-dcache-directory-cursor-paths.dot#L1028) [E209 L645–646](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/evidence.md#L645-L646) [E209 L784](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/evidence.md#L784) [E209 L831](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/evidence.md#L831) [E L267–268](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/evidence.md#L267-L268)

| 逐案实到组 | 案号 | 调用、条件和动作 |
|---|---|---|
| 点拒早返 2 | W01、W02 | LIB 236 早返，未到 238 和 LIST 空检 |
| 直接取 H 6 | W03、W04、W08、S1、S2、S4 | LIB 238 真、239 取 H，未调空检 |
| 空检为真 2 | W07、S7 | LIST 431 真，LIB 240 假、243 返回 |
| 空检为假 5 | W05、W06、S3、S5、S6 | LIST 431 假，LIB 240 真、241 选 cursor |

W05 从 C 先取 b，再取 c，被拒后 park。W08 从空环 H 扫描，循环体未进，返回 NULL 后 L255 detach。15 次调用共投递 24、接收 15、拒收 9，其中 W 为 10/5/5，S 为 14/10/4。20 次扫描得 16 个候选、4 个 NULL，跳过游标 4 次。7 次 park，4 次 detach，两种早返各 2 次。旧两图各 80/27/53/27，W02/W05/W08 各 30/10/20/10，增核 W07 各 10/3/7/3。W01 和 W07 的十格均与各自图本体一致。 [LIB L152–179](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/libfs.c#L152-L179) [LIB L238–258](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/libfs.c#L238-L258) [LIST L430–432](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L430-L432) [E L254–268](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/evidence.md#L254-L268)

## 本批开放文档项及独立判闭门

**R210-01 · 链头、锚和首结点的取值出处。** A/B 全部 W/L/Y 共 29 轮的 probes[].casts.anchor 把 &父.mnt_mounts.anchor 指给 NS L63。W 的 14 次 E2 又把同一标注写在 action.parent_cast.anchor，E 两组样本各复制六次。L62 从 vfsmount 的 mnt 恢复父 mount。L63 取得的是 &p->mnt_mounts，局部变量 child_lhdr 的类型是 List_hdr_s *。L66 才由 child_lhdr->anchor.next 读取 List_s * 首结点，并在循环条件中使用 &child_lhdr->anchor。LT L14 的首成员位置不足以把两种原语句和对象类型合成同一条来源。两路的 probe_cursor_or_anchor、first_candidate_or_anchor 值正确。七次非锚 E2 的 candidate_node 和 candidate_mount 均为空。首个链节点已经记录在 probe_cursor_or_anchor 及 first_candidate_or_anchor，所属 mount 随后才由 L68 恢复。14 次首结点的实际值见上表。A 的 W03/E2 L132 为 91ae7af3b4bb，B 的 L124 为 672990b62ea4。W06/E2 分别为 A L156 45255fd3c28f 与 B L127 e722d2447fdd，三次实际为 C.child、D.child、D.锚。该问题影响有界证据的取值归因。 [NS L62–68](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namespace.c#L62-L68) [LT L12–16](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list_types.h#L12-L16) [A L132](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/facts-and-boundaries.yaml#L132) [B L124](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/kernel-mount-tree-pathwalk-paths.dot#L124) [A L156](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/facts-and-boundaries.yaml#L156) [B L127](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/kernel-mount-tree-pathwalk-paths.dot#L127) [E L209](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/evidence.md#L209) [E L238](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/evidence.md#L238)

**R210-01 判闭门。** 逐路复开 210 冻结原件。每一探测分列父 mount、List_hdr_s * 链头、嵌入 List_s 锚、首个 List_s *、锚比较及非锚后的候选恢复点。实算 W/L/Y 各 14/10/5 轮，首结点非锚各 7/7/2。另从两份 W 图本体分别重走全部八个 E2 坐标、各 14 次访问。对照 E 两份头部与两份正文的 W03、W06、W07 六次访问，复核空链、非空首结点、换根后再探的对象及单行出处。对 NS L62、63、66、68 独立给值、局部用途和含行尾字节证据。旧格原样保存。

**R210-02 · E5 把局部赋值计入函数返回。** 两图在实际走 E5 时，action.returns 顺列 NS L70 的 mount_s *、L97 的 vfsmount_s *、L99 的 vfsmount_s *。固定 L97 只有 m = &child_mnt->mnt，含行尾 23 字节、短摘要 4c8f0620a391。L99 的 return m 为 11 字节、e936510a825d。内层 L70 和外层 L99 共两个函数返回，L96 判断真后 L97 给局部变量赋值一次。两路详细 probe 的 lookup_mnt_set、lookup_mnt 列可反证该角色差异。W02/03/05/06/08 的 E5 分别实际走 1/1/1/2/1 次。W03/E5 的 A L135 为 9c2d75f210f3，B L151 为 c086dfe5fb50。W06/E5 的 A L159 为 91b65dbf3903，B L154 为 a70089d6ba0e。E L47–48 的头及 L204、212、233、241 的正文照录了三项 returns。实际命中、值和穿越计数成立。 [NS L66–72](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namespace.c#L66-L72) [NS L94–99](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namespace.c#L94-L99) [A L135](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/facts-and-boundaries.yaml#L135) [B L151](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/kernel-mount-tree-pathwalk-paths.dot#L151) [A L159](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/facts-and-boundaries.yaml#L159) [B L154](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/kernel-mount-tree-pathwalk-paths.dot#L154) [E L204](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/evidence.md#L204) [E L233](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/evidence.md#L233)

**R210-02 判闭门。** 从旧 A、旧 DOT 各八个 E5 真实坐标开始，分别列源未达、已达未走以及每次真动作。保留 NS L70 的 mount_s * 返回、L96 的真实判断、L97 的局部 vfsmount_s * 赋值、L99 的 vfsmount_s * 返回及顺序。用 E4 的 NS L72、96、99 空路对照，按旧两图全部六次命中与 E 的 W03/W06/W07 两组各三次命中及未走各行分别独立核收，复核类型、值、动作来源和该格终点。

**R210-03 · M、T 的直接消费点缺本件行证。** T L64 直接声明 Debug 分支使用 -DDEBUG 并链接 TIME_OPT L16–23。T 的 L32–34 三份清单均未登记该路径，其余内嵌字段也没有该来源。原窗为 04510170d75f、242 字节、8 LF，T L64 本身短摘要 169cad34033c。T L53 用 NS L345、374 证明调用和实参次序，L62 用 NS L349 及 LIST L222 证明返回和尾插参数，L85 用 ERR 的 IS_ERR 实现，L122 引旧 E 头 L645–646。这些用途在 T 的现有 NS、LIST、ERR、E209 窗中各有缺口，ERR 仅登记 L26–29，旧 E 仅登记正文 L784、831。M L47–48 及 L92–93 列 A/B 成品的组计数、逐案/逐边与穿越结果，但 M 的版本、范围及内嵌记录中均无这两份成品的冻结摘要与取数行。M L46 的文件路径可导航。对各固定文本的独立回切支持这些数值与原命题。 [T L32–34](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/kernel-mount-tree-pathwalk.md#L32-L34) [T L53–64](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/kernel-mount-tree-pathwalk.md#L53-L64) [T L85](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/kernel-mount-tree-pathwalk.md#L85) [T L122](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/kernel-mount-tree-pathwalk.md#L122) [TIME_OPT L16–23](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L16-L23) [M L32–34](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/MANIFEST.md#L32-L34) [M L46–48](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/MANIFEST.md#L46-L48) [M L92–93](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/MANIFEST.md#L92-L93)

**R210-03 判闭门。** 自 T 正文和字段反查实际消费，至少覆盖 Debug 配置、NS 的三处调用/返回、列表实际写前的尾结点取值、ERR 的 IS_ERR 原式，以及旧证据头与正文。把整段导航和确切发生点分列，逐项登记本件使用处、原路径及版本、物理范围、含原行尾的短摘要和字节/LF。从 M 各实际引用的 A、B 原图分别取组计数、逐案/逐边、抽样与路径字段，独立复切两件原行，验证全部六件的同类引用。原 A/B/E 对旧 R209 的独立补正已按原判闭门签收，本项记录 210 发表件自身的引证缺口。

## 历史签名、技术待证和逐项签出

先复 D209 的 130 个沿用作者行、三项 R208 作者待审和 U209，实得冻结 134。I209 逐行签出 72 条维持已闭、58 条维持待证、3 条本席签闭、1 条新增技术待证、2 条新增开放，共 136。D210 L39–174 的 136 行逐号对应 I209 L243–378 与 AD209 对应原行。已实际回开作者字段、原签、当前类别和原门。D210 L187 加入 U210-01，故 210 作者冻结 137 个。 [D209 L1066–1069](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/deferred-findings.yaml#L1066-L1069) [D209 L1195–1210](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/deferred-findings.yaml#L1195-L1210) [AD209 L461–466](https://github.com/08822407d/MyOS2/blob/c851c1021562/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209-review.md#L461-L466) [D L37–41](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/deferred-findings.yaml#L37-L41) [D L168–187](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/deferred-findings.yaml#L168-L187)

| 批 | 作者冻结 已闭/开放/技术 | 独审后 已闭/开放/技术 |
|---|---|---|
| 204 | 61/5/54 | 66/1/54 |
| 205 | 66/1/55 | 67/2/55 |
| 206 | 67/2/56 | 69/0/56 |
| 207 | 69/0/57 | 69/3/57 |
| 208 | 69/3/58 | 72/3/58 |
| 209 | 72/3/59 | 75/2/59 |
| 210 | 75/2/60 | 77/3/60 |

R208-01、02、03 在 D209 L1206–1208 曾待审，I209 L373–375 / AD209 L461–463 分别依 P7 三处、F03 内外层、旧图各终点真实来源签闭。R205-01/02 在 D206 L624、625 当时开放，I206 L318、319 与 AD206 L403、404 后决签闭。D210 L176–183 的 R173-01、R174-01、R175-01/02、R176-01/02、R179-01/02 八条逐核 D209 L1197–1204，再循 D208、D207、D206 和 D204/D205 各自字段路径，核实际值、显式 null、缺键、原签名与原判。该八条订正单独计入 ID 的增量为零。 [D L175–185](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/deferred-findings.yaml#L175-L185) [D209 L1197–1208](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/deferred-findings.yaml#L1197-L1208) [AD209 L461–466](https://github.com/08822407d/MyOS2/blob/c851c1021562/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209-review.md#L461-L466)

U206-01 保留 P02.2/.5/.6/.8/.9、C02、C03，U207-01 保留 F03、C03、C06、P01.2，U208-01 保留 N05、W02、S4、S5，U209-01 两路各留 W03、W06、S4、S5 的原窗。U210-01 的 P2 更新及状态分别在 A/B 各自 L44、50，W06、W07、L5 分别在两件各自 L62、63、70。行号相符，原字节摘要按件分别复切。它们证明普通挂接与串行路径的指定字段和状态。该项重开须有另授的真实运行、对象观察权限，能将同一构建、翻译单元及装入实现与源码相联，绑定挂载树、嵌入挂载、锚和目录项、SB、nd 与生命周期，并取同一次接挂与上下行有序值。布局字节另依同构建类型和归属证据。60 项技术各维持原门。 [D L185–187](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/deferred-findings.yaml#L185-L187) [A L43–50](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/facts-and-boundaries.yaml#L43-L50) [B L62–70](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/kernel-mount-tree-pathwalk-paths.dot#L62-L70)

下表每行由本席具名签出。D210 是当前作者冻结物理行，I209 是上次逐项原行，发表层 AD209 按实测加 88。开放文档的新判闭条件见各同名段。

| 限定 ID | 具名裁定 | D210 行 | I209 行 |
|---|---|---|---|
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-01 | 维持已闭 | 39 | 243 |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-02 | 维持已闭 | 40 | 244 |
| CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173::R173-01 | 维持已闭 | 41 | 245 |
| CORE-KERNEL-PACKED-BCD-174::R174-01 | 维持已闭 | 42 | 246 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-01 | 维持已闭 | 43 | 247 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-02 | 维持已闭 | 44 | 248 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-01 | 维持已闭 | 45 | 249 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-02 | 维持已闭 | 46 | 250 |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-01 | 维持已闭 | 47 | 251 |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-02 | 维持已闭 | 48 | 252 |
| CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183::R183-01 | 维持已闭 | 49 | 253 |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-01 | 维持已闭 | 50 | 254 |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-02 | 维持已闭 | 51 | 255 |
| CORE-KERNEL-ERRNO-NAME-LOOKUP-185::R185-01 | 维持已闭 | 52 | 256 |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-01 | 维持已闭 | 53 | 257 |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-02 | 维持已闭 | 54 | 258 |
| CORE-KERNEL-FAT-ALIAS-CHECKSUM-187::R187-01 | 维持已闭 | 55 | 259 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-01 | 维持已闭 | 56 | 260 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-02 | 维持已闭 | 57 | 261 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-03 | 维持已闭 | 58 | 262 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-01 | 维持已闭 | 59 | 263 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-02 | 维持已闭 | 60 | 264 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-03 | 维持已闭 | 61 | 265 |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-01 | 维持已闭 | 62 | 266 |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-02 | 维持已闭 | 63 | 267 |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-01 | 维持已闭 | 64 | 268 |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-02 | 维持已闭 | 65 | 269 |
| CORE-KERNEL-ATA-FLUSH-CAPABILITY-193::R193-01 | 维持已闭 | 66 | 270 |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-01 | 维持已闭 | 67 | 271 |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-02 | 维持已闭 | 68 | 272 |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-01 | 维持已闭 | 69 | 273 |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-02 | 维持已闭 | 70 | 274 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-01 | 维持已闭 | 71 | 275 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-02 | 维持已闭 | 72 | 276 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-03 | 维持已闭 | 73 | 277 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-01 | 维持已闭 | 74 | 278 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-02 | 维持已闭 | 75 | 279 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-03 | 维持已闭 | 76 | 280 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-04 | 维持已闭 | 77 | 281 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-05 | 维持已闭 | 78 | 282 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-01 | 维持已闭 | 79 | 283 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-02 | 维持已闭 | 80 | 284 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-03 | 维持已闭 | 81 | 285 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-04 | 维持已闭 | 82 | 286 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-01 | 维持已闭 | 83 | 287 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-02 | 维持已闭 | 84 | 288 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-03 | 维持已闭 | 85 | 289 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-04 | 维持已闭 | 86 | 290 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-05 | 维持已闭 | 87 | 291 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-01 | 维持已闭 | 88 | 292 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-02 | 维持已闭 | 89 | 293 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-03 | 维持已闭 | 90 | 294 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-04 | 维持已闭 | 91 | 295 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-01 | 维持已闭 | 92 | 296 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-02 | 维持已闭 | 93 | 297 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-03 | 维持已闭 | 94 | 298 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-04 | 维持已闭 | 95 | 299 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-05 | 维持已闭 | 96 | 300 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-01 | 维持已闭 | 97 | 301 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-02 | 维持已闭 | 98 | 302 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-03 | 维持已闭 | 99 | 303 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-01 | 维持已闭 | 100 | 304 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-02 | 维持已闭 | 101 | 305 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-03 | 维持已闭 | 102 | 306 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-04 | 维持已闭 | 103 | 307 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-05 | 维持已闭 | 104 | 308 |
| CORE-KERNEL-CPU-CAPABILITY-WORDS-204::R204-01 | 维持已闭 | 105 | 309 |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-01 | 维持已闭 | 106 | 310 |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-02 | 维持已闭 | 107 | 311 |
| CORE-KERNEL-PACKED-BCD-174::U174-01 | 维持技术待证 | 108 | 312 |
| CORE-KERNEL-PACKED-BCD-174::U174-02 | 维持技术待证 | 109 | 313 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | 维持技术待证 | 110 | 314 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | 维持技术待证 | 111 | 315 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01 | 维持技术待证 | 112 | 316 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02 | 维持技术待证 | 113 | 317 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-01 | 维持技术待证 | 114 | 318 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-02 | 维持技术待证 | 115 | 319 |
| MyOS2:178:U178-01 | 维持技术待证 | 116 | 320 |
| MyOS2:178:U178-02 | 维持技术待证 | 117 | 321 |
| MyOS2:178:U178-03 | 维持技术待证 | 118 | 322 |
| MyOS2:178:U178-04 | 维持技术待证 | 119 | 323 |
| MyOS2:179:U179-01 | 维持技术待证 | 120 | 324 |
| MyOS2:179:U179-02 | 维持技术待证 | 121 | 325 |
| MyOS2:180:U180-01 | 维持技术待证 | 122 | 326 |
| MyOS2:180:U180-02 | 维持技术待证 | 123 | 327 |
| MyOS2:181:U181-01 | 维持技术待证 | 124 | 328 |
| MyOS2:181:U181-02 | 维持技术待证 | 125 | 329 |
| MyOS2:182:U182-01 | 维持技术待证 | 126 | 330 |
| MyOS2:182:U182-02 | 维持技术待证 | 127 | 331 |
| MyOS2:183:U183-01 | 维持技术待证 | 128 | 332 |
| MyOS2:183:U183-02 | 维持技术待证 | 129 | 333 |
| MyOS2:184:U184-01 | 维持技术待证 | 130 | 334 |
| MyOS2:184:U184-02 | 维持技术待证 | 131 | 335 |
| MyOS2:184:U184-03 | 维持技术待证 | 132 | 336 |
| MyOS2:185:U185-01 | 维持技术待证 | 133 | 337 |
| MyOS2:185:U185-02 | 维持技术待证 | 134 | 338 |
| MyOS2:186:U186-01 | 维持技术待证 | 135 | 339 |
| MyOS2:186:U186-02 | 维持技术待证 | 136 | 340 |
| MyOS2:186:U186-03 | 维持技术待证 | 137 | 341 |
| MyOS2:187:U187-01 | 维持技术待证 | 138 | 342 |
| MyOS2:187:U187-02 | 维持技术待证 | 139 | 343 |
| MyOS2:188:U188-01 | 维持技术待证 | 140 | 344 |
| MyOS2:188:U188-02 | 维持技术待证 | 141 | 345 |
| MyOS2:189:U189-01 | 维持技术待证 | 142 | 346 |
| MyOS2:189:U189-02 | 维持技术待证 | 143 | 347 |
| MyOS2:190:U190-01 | 维持技术待证 | 144 | 348 |
| MyOS2:190:U190-02 | 维持技术待证 | 145 | 349 |
| MyOS2:191:U191-01 | 维持技术待证 | 146 | 350 |
| MyOS2:191:U191-02 | 维持技术待证 | 147 | 351 |
| MyOS2:192:U192-01 | 维持技术待证 | 148 | 352 |
| MyOS2:192:U192-02 | 维持技术待证 | 149 | 353 |
| MyOS2:193:U193-01 | 维持技术待证 | 150 | 354 |
| MyOS2:194:U194-01 | 维持技术待证 | 151 | 355 |
| MyOS2:195:U195-01 | 维持技术待证 | 152 | 356 |
| MyOS2:196:U196-01 | 维持技术待证 | 153 | 357 |
| MyOS2:197:U197-01 | 维持技术待证 | 154 | 358 |
| MyOS2:198:U198-01 | 维持技术待证 | 155 | 359 |
| MyOS2:199:U199-01 | 维持技术待证 | 156 | 360 |
| MyOS2:200:U200-01 | 维持技术待证 | 157 | 361 |
| MyOS2:201:U201-01 | 维持技术待证 | 158 | 362 |
| MyOS2:202:U202-01 | 维持技术待证 | 159 | 363 |
| MyOS2:203:U203-01 | 维持技术待证 | 160 | 364 |
| MyOS2:204:U204-01 | 维持技术待证 | 161 | 365 |
| MyOS2:205:U205-01 | 维持技术待证 | 162 | 366 |
| MyOS2:206:U206-01 | 维持技术待证 | 163 | 367 |
| MyOS2:207:U207-01 | 维持技术待证 | 164 | 368 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-01 | 维持已闭 | 165 | 369 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-02 | 维持已闭 | 166 | 370 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-03 | 维持已闭 | 167 | 371 |
| MyOS2:208:U208-01 | 维持技术待证 | 168 | 372 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-01 | 维持已闭 | 169 | 373 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-02 | 维持已闭 | 170 | 374 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-03 | 维持已闭 | 171 | 375 |
| MyOS2:209:U209-01 | 维持技术待证 | 172 | 376 |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-01 | 本席签闭 | 173 | 377 |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-02 | 本席签闭 | 174 | 378 |
| MyOS2:210:U210-01 | 新增技术待证 | 187 | — |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-01 | 新增开放文档 | 本次独审 | — |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-02 | 新增开放文档 | 本次独审 | — |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-03 | 新增开放文档 | 本次独审 | — |

## 原字节证据与停点

| 本批定义符号 | 固定原窗 | 字节 / LF / TAB | SHA-256 短 12 | E 标签行 |
|---|---|---|---|---|
| mnt_set_mountpoint | [NS L151–154](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namespace.c#L151-L154) | 179 / 4 / 4 | fd7e93b16908 | 66 |
| __list_add_between | [LIST L193–196](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L193-L196) | 95 / 4 / 12 | 32207ca82e6d | 78 |
| __lookup_mnt | [NS L66–70](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namespace.c#L66-L70) | 223 / 5 / 9 | d687e171c0ae | 90 |
| traverse_mounts | [NI L234–237](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namei.c#L234-L237) | 107 / 4 / 12 | 5d96940e3225 | 103 |
| choose_mountpoint | [NI L210–214](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namei.c#L210-L214) | 111 / 5 / 13 | 675c1eaf25b2 | 115 |
| follow_dotdot | [NI L397–400](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namei.c#L397-L400) | 66 / 4 / 3 | 030bb9b448be | 128 |

六件的正式标签数依次为 0/0/0/0/0/6。本席把 E 的六个代码块逐字与上述定义体内原窗对齐。作者 P6 与本次独审核验均为 6/6/0，本原审新增标签数为零。旧 209 的作者与独审同为 6/6/0，其六窗独立回切如下。

| 209 原符号 | E209 标签 / 代码窗 | 固定原行 | SHA-256 短 12 | 字节 / LF / TAB |
|---|---|---|---|---|
| dcache_dir_open | 659 / 661–663 | [LIB L132–134](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/libfs.c#L132-L134) | 723d1515cd96 | 102 / 3 / 2 |
| d_alloc_cursor | 670 / 672–675 | [DC L226–229](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c#L226-L229) | f2bad67f5d17 | 141 / 4 / 6 |
| dir_emit_dots | 682 / 684–687 | [FS L3462–3465](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L3462-L3465) | 124e2f642593 | 112 / 4 / 12 |
| scan_positives | 694 / 696–700 | [LIB L159–163](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/libfs.c#L159-L163) | befe2ec71edd | 220 / 5 / 10 |
| dcache_readdir | 707 / 709–713 | [LIB L245–249](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/libfs.c#L245-L249) | 506e9446c6ba | 164 / 5 / 13 |
| list_move_tail | 720 / 722–723 | [LIST L369–370](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L369-L370) | 2e61f59c38f4 | 60 / 2 / 6 |

对 M、T、A、B、D、E 的版本/顶层局部行段分别重取 23/61、34/98、27/574、27/574、35/12、30/434。另递归回开各件内嵌实际定位，D 含 2465 个五元位置引用。所有已列段的字节、LF 和摘要复得，R210-03 记载未列而实际使用的出处。P1 六件私有绝对路径和连续四十位十六进制均为零。M 的启动原句回对 CONV L6，P1–P13 及 P9 的十三个限量分项逐项可读。P2/P6 原窗、P3 分支、P7 的开放证据门见前文。P9 来源完整性受三项文档退回约束。完整本地 P9、构建、预处理、Graphviz、QEMU、实机与真实 I/O 均为 NOT_RUN。

本次交回独立裁定，主线采纳和发表权属 MYOS2-A-X16。当前进度 4/5、X16 累计 9、换代 9/20。历史 C12=9、C13=1、X14=22、X15=10。第 210 批裁定、检查点与 211 合同由主线发表并回读后达到本窗 5/5、X16 累计 10、换代 10/20，停在派发 211 作者前。

签署 MYOS2-LEAD-002-CODEX-REVIEW-210，原生任务 01a28d98-b018-7c02-ab4e-7d11f628096f，gpt-6.2-astra / max，后台认证 UNATTESTED。上海时间 2026-12-19T17:37:23+08:00。
