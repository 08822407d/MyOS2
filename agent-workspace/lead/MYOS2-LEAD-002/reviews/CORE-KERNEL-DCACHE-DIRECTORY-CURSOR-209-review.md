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
- agent-workspace/lead/MYOS2-LEAD-002/279-kernel-dcache-directory-cursor-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/kernel-dcache-directory-cursor.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/kernel-dcache-directory-cursor-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/evidence.md
open_questions:
- R209-01 依 W01 有序事件的原行和早返复核条件另行补正。
- R209-02 依逐案真实到达、W07/E6 的动作来源及两图抽样复核条件另行补正。
- MyOS2:209:U209-01 与既有 58 项技术待证各依具名原门，完整本地 P9 与项目运行均为 NOT_RUN。
followup_id: CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209
role_instances:
  coordinator:
    task_id: 01a2774a-a608-7312-9911-47c115a34886
    canonical: MYOS2-A-X16
    client_model: gpt-6.3-astra
    client_effort: ultra
    backend_attestation: UNATTESTED
  author:
    task_id: 01a28d37-e778-7fe1-a35d-e9b3a0a833b5
    canonical: MYOS2-LEAD-002-CODEX-EXEC-69
    client_model: gpt-6.2-sol
    client_effort: max
    backend_attestation: UNATTESTED
  review:
    task_id: 01a28d53-1a81-7ec0-bedc-baffdc73a40f
    canonical: MYOS2-LEAD-002-CODEX-REVIEW-209
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
  design:
    task_id: 01a28d67-4c5f-72a1-902a-cde644683bb1
    canonical: MYOS2-LEAD-002-CODEX-DESIGN-210
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
author: MYOS2-LEAD-002-CODEX-EXEC-69
independent_review_by: MYOS2-LEAD-002-CODEX-REVIEW-209
successor_design_by: MYOS2-LEAD-002-CODEX-DESIGN-210
published_by: MYOS2-A-X16
reviewed_exec_short12: c1aa06f3db5c
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
author_P6: 6/6/0
independent_recheck_P6: 6/6/0
independent_report_sha256_short12: 1821dd9c383f
designed_contract_sha256_short12: 870758e95b9b
D00:
- R209-01
- R209-02
closed_items:
- R208-01
- R208-02
- R208-03
actual_exec_G04: PASS
lead_G04_at_publication: PENDING_POST_PUBLICATION
full_local_P9: NOT_RUN
---

# 第209批独立技术裁定与主线采纳

第 209 批独审复得 O 的两次打开和两次关闭、W/S 共 15 次读取。24 次投递中接收 15、拒收 9。每图 80 格、27 次穿越。三项 R208 逐项签闭。W01 有序事件虚列第二次点项检查，逐案实到来源及 W07/E6 动作来源混入未达语句。技术 PASS_BOUNDED_SOURCE_MODEL，正式 RETURN_DOCUMENTATION。审后 75/2/59。

采纳 REVIEW-209 对执行提交 c1aa06f3db5c 的具名独立裁定。技术 PASS_BOUNDED_SOURCE_MODEL，正式 RETURN_DOCUMENTATION。O 有两开两关。W 与 S 的投递/接收/拒收分别为 10/5/5、14/10/4；扫描合 20 次，含 16 个候选、4 次 NULL、4 次跳游标。7 次 park、4 次 detach，点拒早返与游标早返各 2 次。每图全量 80/27/53/27、W02/W05/W08 样本 30/10/20/10，另核 W07 为 10/3/7/3。作者、独审 P6 均 6/6/0。R208-01、R208-02、R208-03 分别依 P7 三处原文、两图 F03 内外层及旧图十二个终点的实到路径签闭。新开 R209-01、R209-02，由后继补 W01 两路有序事件及逐案实到/导航来源，单核 W07/E6 两图与两处 E 样本。作者冻结 72/3/59，独审后 75/2/59，136 个限定 ID。59 项技术待证各依原授权和证据门。完整本地 P9 与项目运行 NOT_RUN。

MYOS2-LEAD-002-CODEX-EXEC-69 已完成本人 G04 并 STOP_WRITING。[唯一作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7863522997)

技术裁定原文由 MYOS2-LEAD-002-CODEX-REVIEW-209 提交。MYOS2-A-X16 核验版本、署名及范围后采纳。MYOS2-LEAD-002-CODEX-DESIGN-210 提交[后继合同](../280-kernel-mount-tree-pathwalk-contract.md)。

以下为独审原件，SHA-256 短12 为 `1821dd9c383f`。

---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209
batch: 209
record_type: independent_technical_review
evidence_class: 阶段 2，固定源码、普通状态有序复算、保存的发表原件与原始字节
produced_by: gpt-6.2-astra
authored_by: MYOS2-LEAD-002-CODEX-REVIEW-209
reviewer_task_id: 01a28d53-1a81-7ec0-bedc-baffdc73a40f
model_per_owner: gpt-6.2-astra / max
client_model: gpt-6.2-astra
client_reasoning_effort: max
backend_attestation: UNATTESTED
date: '2026-12-19'
date_timezone: Asia/Shanghai
reviewed_at: '2026-12-19T16:23:01+08:00'
phase: 2
status: final
read_channel: mixed
read_channel_detail: 本人原生分段读取、固定 Git 字节、保存的两次 G04 的 API 原件、当地签署原笔
base_snapshot: time @ a039d9803ade
source_pin_short12: a039d9803ade
released_lead_short12: e3dbed8061ab
reviewed_exec_short12: c1aa06f3db5c
exec_parent_short12: 00c3e397cfe8
execution_source: MyOS2 工作令与 Owner 本窗直接决定
owner_turn: 01a28c78-1aae-7d20-a741-3d4dbc5552d9
coordinator: MYOS2-A-X16
coordinator_task_id: 01a2774a-a608-7312-9911-47c115a34886
publication_assignment: MYOS2-A-X16
contract_designed_by: MYOS2-LEAD-002-CODEX-DESIGN-209
designer_task_id: 01a28d25-b1e7-7711-a6cd-bf2a3e1a717f
result_authored_by: MYOS2-LEAD-002-CODEX-EXEC-69
author_task_id: 01a28d37-e778-7fe1-a35d-e9b3a0a833b5
bounded_technical: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
D00:
- CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-01
- CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-02
closed_by_review:
- CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-01
- CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-02
- CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-03
author_freeze_disposition:
- 72
- 3
- 59
independent_disposition:
- 75
- 2
- 59
full_local_P9: NOT_RUN
runtime: NOT_RUN
recheck_p6: 6/6/0
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/279-kernel-dcache-directory-cursor-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-TMPFS-INODE-CREATION-208-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-19-tmpfs-inode-creation208-reviewed-dcache-directory-cursor209.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/kernel-dcache-directory-cursor.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/kernel-dcache-directory-cursor-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/evidence.md
open_questions:
- R209-01 依 W01 有序事件的原行和早返复核条件另行补正。
- R209-02 依逐案真实到达、W07/E6 的动作来源及两图抽样复核条件另行补正。
- MyOS2:209:U209-01 与既有 58 项技术待证各依具名原门，完整本地 P9 与项目运行均为 NOT_RUN。
---

# 第 209 批独立裁定 · tmpfs 目录游标及两个打开文件的续读

技术裁定为 **PASS_BOUNDED_SOURCE_MODEL**。正式裁定为 **RETURN_DOCUMENTATION**。固定普通值复算得到 15 次读取、24 次投递、15 次接收、9 次拒收。A 与 DOT 本体分别有 80 格、27 次穿越。三项 R208 的本次补正满足原判闭门。新开 R209-01、R209-02，分别处理一次早返的虚列事件和逐案动作来源的误标。作者冻结 72/3/59，独审后 **75 项已闭文档、2 项开放文档、59 项技术待证，共 136 个不同限定 ID**。技术裁定限于下文按源码复得的顺序、返回和终态。

## 执行依据、原件与发表时点

Owner 原轮 01a28c78-1aae-7d20-a741-3d4dbc5552d9 恢复 206–210。MyOS2 工作令和该决定为正式执行源。工作令 §31 下，设计席 MYOS2-LEAD-002-CODEX-DESIGN-209，EXEC-69 与本独审分别有原生绑定，X16 是唯一协调与发表者。本人读完 28 项 2976 行，13 次完整返回后逐段确认，读账短摘要 ba3bb8955cf4，末处为第 28 项 L572。规范覆盖现行项目 16 项、MA 1.1-r10.359 共用及配套、Mne 采用的局部。本人仅用现有订阅，可见 gpt-6.2-astra / max，后台认证 UNATTESTED，当日用量、剩余额度与推理 token 不可得。

| 固定输入 | 提交 | Blob | SHA-256 短 12 | 字节 / 物理行 |
|---|---|---|---|---|
| C279 | e3dbed8061ab | 287cb6d09dd9 | 1e7fba543abe | 71199 / 614 |
| AD208 | e3dbed8061ab | dea239f9cca0 | a23cde6b624c | 54606 / 484 |
| K208 | e3dbed8061ab | a583d27cd593 | 58f5b29ecdd4 | 10303 / 167 |
| C278 | f29e226b2445 | 8d11722107db | 3713126bfad7 | 60743 / 496 |
| AD207 | f29e226b2445 | 3056d3feb7d0 | cee02cbdfbc7 | 38266 / 408 |
| K207 | f29e226b2445 | a3b1fa9e4e8a | f248101d1260 | 9762 / 159 |

C279、208 裁定 AD208、检查点 K208 均从 lead@e3dbed8061ab 取出；三件各对同次保存的活动 Contents、固定 Contents、API Blob、固定 Git。三个较早的 C278/AD207/K207 用 f29e226b2445，208 的六件用 00c3e397cfe8，另对六份作者冻结原笔。I208 原笔 49965 字节、395 行、25fe0e8a833b，完整且唯一地嵌在 AD208 L90–484，偏移 +89。I207 原笔 33564 字节、322 行、643094b06afe，AD207 L87–408 唯一完整嵌入，偏移 +86。两组末行和签名分别复切。 [AD208 L90–484](https://github.com/08822407d/MyOS2/blob/e3dbed8061ab/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-TMPFS-INODE-CREATION-208-review.md#L90-L484) [C279 L470–490](https://github.com/08822407d/MyOS2/blob/e3dbed8061ab/agent-workspace/lead/MYOS2-LEAD-002/279-kernel-dcache-directory-cursor-contract.md#L470-L490)

EXEC-69 本人首次 G00 在上海 15:33:49，PR17 当时 419 条 issue comments，正项 500、负项 835。实际执行提交 c1aa06f3db5c 的唯一父为 00c3e397cfe8。逐路径比 mode、type 和对象，旧树 2578 个非树项全部保持，现为 2584 个，增量恰是本目录六件。X16 发表回读 16:00:43，原作者另次 G04 于 16:01:34，16:02:08 具名停笔。停笔原件 576749994a51，所指本人 G04 9dab73cc8da6。六件在候选、提交和两轮各自保存的三种 API 对象中逐字相等，合 1421620 字节。作者冻结头保留当时 PENDING，后决依 G04 与停笔原笔。

两个 G04 的原分页均到空页。PR16 issue 为 46/0，reviews 为 1/0，inline 为 0。PR17 issue 为 100/100/100/100/20/0，reviews 为 30/0，inline 为 0。分别从 PR17 的 issue 原文重新计得 501 项各唯一、834 项均零，作者回执唯一，原单 ID 7863522997。本人用已保存的 API 原件核对，不另作远端查询或写入。 [PR17 原回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7863522997)

| 件 | 固定路径的文件名 | SHA-256 短 12 | Blob | 字节 | LF / 物理行 | 本件版本 / 去重局部坐标 |
|---|---|---|---|---|---|---|
| M | MANIFEST.md | 5875255cd84b | f4c7bdd699b5 | 42941 | 228 / 228 | 22 / 59 |
| T | kernel-dcache-directory-cursor.md | efc25d153171 | 00786400e0e5 | 60085 | 333 / 333 | 23 / 146 |
| A | facts-and-boundaries.yaml | 61504d7b21bb | 6d485acc62f4 | 244908 | 1065 / 1065 | 23 / 182 |
| B | kernel-dcache-directory-cursor-paths.dot | 48b75b980ce8 | 831f98f05dc0 | 255569 | 1066 / 1066 | 23 / 182 |
| D | deferred-findings.yaml | 8272de7c57d6 | 688599f4a9fc | 519924 | 1210 / 1210 | 35 / 992 |
| E | evidence.md | 8e0074a07d18 | cc13b5f465dc | 298193 | 860 / 860 | 79 / 391 |

M 记录冻结及协议，T 的正文 O/W/S 表与组总数均从原行对回；A 的 YAML 坐标与 B 的 DOT 边属性各自解码；D 的旧签、现状和授权逐 ID 验证；E 的六个引窗和两图抽样分别切回。六件的短摘要均按原字节含原行尾计算。固定 Git 物理行和 LF 分列，末行无 LF 的输入仍有物理行。带局部摘要的每次引用均与本件版本比对。D 保留的六处旧字段在其字段本身给出局部坐标和值而非另列于本件 source_ranges，I206 L377、AD206 L462、D206 L683 以及 I207 L77/81/85 均已从各自版本复切。

## 固定调用链与四次生命周期调用

time@a039d9803ade 的 SH L147–152 给目录 inode 赋 simple_dir_operations。夹具供应 file.f_op 和 P。LIB L267–271 的五个活动入口依次为 open、release、llseek、read、iterate_shared。对应 FS 声明给出 int 开放/关闭、loff_t seek、ssize_t read 和 int iterate_shared。此推演用 open、iterate_shared、release。standalone iterate_dir 先置 res=-ENOTDIR（-20），读取成员并置 shared，RE L45 从本 file.f_pos 种入新 ctx，L47 调给定迭代器，L48 写回位置，L51 返回 int 0。 [LIB L266–273](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/libfs.c#L266-L273) [RE L38–52](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/readdir.c#L38-L52) [FS L1858–1876](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L1858-L1876)

O1、O2 按 open(P.inode,X/Y) 各成功一次，返回 int 0，私有指针分别 NULL→C、NULL→D，两个 f_pos 均 0。同一个 P、SB、含 a/b/c 的普通目录由两个不同的新 dentry 与名字存储共享。匿名 q 长 1，源字节 2f 00，分配两字节清零空间只复制 2f，所得 2f 00。flags 0 经 OR 成 0x20000000，d_inode、d_op 为 NULL，d_sb=SB，d_parent 先指自身，dget(P) 返回 P 后改指 P，d_child 双向 self，自身 d_subdirs.anchor 双向 self、count=0。O3、O4 依次在 S7 后 release(P.inode,X/Y)，分别调用 dput(C)、dput(D)，返回 int 0。两份 private_data 分别保持 C/D，两个 f_pos 都是 5，共享环 abc、父 count=3。固定 dput 函数体内没有活动赋值；真实引用计数和释放结果留待具证。 [LIB L130–141](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/libfs.c#L130-L141) [DC L108–129](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c#L108-L129) [DC L218–232](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c#L218-L232) [DC_H L281–286](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/dcache.h#L281-L286)

每次 ctx 初值 99，K 在调用间重置。回调前 K 个 offer 返回 int 0，其后首次 offer 返回 int 7。六实参为本次 ctx、名字指针、长度、当前 offset、ino=0、d_type=0。点项 ./.. 来自字面量；a/b/c 的名字 map/note/log 分别长 3/4/3，夹具的普通 flags=0x00400000，i_ino=101/202/303。scan 的真实条件是绕过游标位后 d!=NULL；回调直接传字面 0、0。点项两个条件顺次短路，成功才写 ctx.pos。扫描从 p.next 开始；拒收的普通 next 才触发把本游标移到该项前，耗尽触发脱链复位。 [FS L3455–3468](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L3455-L3468) [LIB L152–179](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/libfs.c#L152-L179) [LIB L229–259](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/libfs.c#L229-L259)

## 八个独立入口和两份文件的七步续读

下表按独立初态和七步共用初态分别计算。环中字母为节点，H 为父锚，星号表示本趟绕过的游标。回调列记 item@offset 及返回。无扫描的两类早返各据实际终点区分。

| 案 | file / K | f_pos 入→出 | offer@offset / int | p→经过→返回 | 共享环 | 整理或早返 |
|---|---|---|---|---|---|---|
| W01 | X/0 | X 0→0 | .@0/7 | — | [a,b]→[a,b] | DOT_STOP |
| W02 | X/1 | X 0→1 | .@0/0 ..@1/7 | — | [a,b]→[a,b] | DOT_STOP |
| W03 | X/1 | X 1→2 | ..@1/0 a@2/7 | H→a→a | [a]→[C,a] | park C 在 a 前 |
| W04 | X/1 | X 2→3，Y 3→3 | a@2/0 b@3/7 | H→a→a；a→D*,b→b | [a,D,b,c]→[a,D,C,b,c] | park C 在 b 前 |
| W05 | X/1 | X 3→4 | b@3/0 c@4/7 | C→b→b；b→c→c | [a,C,b,c]→[a,b,C,c] | park C 在 c 前 |
| W06 | X/5 | X 4→5 | c@4/0 | C→c→c；c→H→NULL | [a,b,C,c]→[a,b,c] | detach C |
| W07 | X/5 | X 5→5 | — | — | [a,b,c]→[a,b,c] | NO_CURSOR |
| W08 | X/5 | X 2→2 | — | H→H→NULL | []→[] | detach C |


| 案 | file / K | f_pos 入→出 | offer@offset / int | p→经过→返回 | 共享环 | 整理或早返 |
|---|---|---|---|---|---|---|
| S1 | X/3 | X 0→3，Y 0→0 | .@0/0 ..@1/0 a@2/0 b@3/7 | H→a→a；a→b→b | [a,b,c]→[a,C,b,c] | park C 在 b 前 |
| S2 | Y/2 | X 3→3，Y 0→2 | .@0/0 ..@1/0 a@2/7 | H→a→a | [a,C,b,c]→[D,a,C,b,c] | park D 在 a 前 |
| S3 | X/1 | X 3→4，Y 2→2 | b@3/0 c@4/7 | C→b→b；b→c→c | [D,a,C,b,c]→[D,a,b,C,c] | park C 在 c 前 |
| S4 | Y/2 | X 4→4，Y 2→4 | a@2/0 b@3/0 c@4/7 | H→D*,a→a；a→b→b；b→C*,c→c | [D,a,b,C,c]→[a,b,C,D,c] | park D 在 c 前 |
| S5 | X/2 | X 4→5，Y 4→4 | c@4/0 | C→D*,c→c；c→H→NULL | [a,b,C,D,c]→[a,b,D,c] | detach C |
| S6 | Y/2 | X 5→5，Y 4→5 | c@4/0 | D→c→c；c→H→NULL | [a,b,D,c]→[a,b,c] | detach D |
| S7 | X/1 | X 5→5，Y 5→5 | — | — | [a,b,c]→[a,b,c] | NO_CURSOR |

W04 旁观文件 Y 的位置保持 3，D.next 由 b 改指 C。W08 的空环仍扫描一次并调用 list_del_init，四个指针写均等值，随后 dput(NULL)。W07 与 S7 的 own cursor 已 self，直接经 LIB L243 返回，扫描、整理、dput 均为零。S4 在 Y.pos=2 时即使 D 已连也从 H 起扫，先过 D，再在 b 后过 C。S4 终环 a,b,C,D,c，C.next=D，D.prev=C。S5 用 X 的 C 起扫并越过 D；摘 C 使 D.prev 从 C 改成 b，旁观 Y 的 f_pos 仍为 4。S6 后两文件均 pos=5，均累计接收“./../map/note/log”，两游标 self，S7 未再投递。 [T L282–313](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/kernel-dcache-directory-cursor.md#L282-L313)

每步分别回走 next、prev 至 H 并验互逆，环外 self 单列。头 count 恒为该案普通项数，S 始终为 3。list_move_tail 的两实参是 own.d_child 和被拒 next.d_child，先由 LIST L236、237 摘除，再于 L193–196 写 next.prev、own.next、own.prev、prev.next；list_del_init 经摘除后 L150、151 写自身 next、prev。每一处按执行次序与写前现场值区分值变、等值。LIST_DEFINATION、DEBUG 及前缀、独立 list 定义单元、READ_ONCE/WRITE_ONCE 与 container_of 的引用均按固定源码界定。LIST L138 的条件是 defined(LIST_DEFINATION) || !(DEBUG)，DEBUG 定义时前缀为空，未定义时为 static inline。未据此认定活动构建。 [LIST L235–238](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L235-L238) [LIST L366–371](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L366-L371) [LIST L280–283](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L280-L283) [LIST L430–432](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L430-L432)

| 组 | 迭代 | 点项投/接/拒 | 普通投/接/拒 | 全部投/接/拒 | scan/候选/NULL/跳游标 | park/detach | 点拒早返/游标早返 |
|---|---|---|---|---|---|---|---|
| W | 8 | 4/2/2 | 6/3/3 | 10/5/5 | 8/6/2/1 | 3/2 | 2/1 |
| S | 7 | 4/4/0 | 10/6/4 | 14/10/4 | 12/10/2/3 | 4/2 | 0/1 |
| W+S | 15 | 8/6/2 | 16/9/7 | 24/15/9 | 20/16/4/4 | 7/4 | 2/2 |


| 组 | ctx.pos 写 | file.f_pos 变/等值 | 位置总增量 | 链指针写/变/等值 | dput/其中 NULL | dput 实参先后 |
|---|---|---|---|---|---|---|
| W | 13 | 5/3 | 5 | 26/18/8 | 5/2 | W03→a、W04→b、W05→c、W06→NULL、W08→NULL |
| S | 17 | 6/1 | 10 | 32/28/4 | 6/2 | S1→b、S2→a、S3→c、S4→c、S5→NULL、S6→NULL |
| W+S | 30 | 11/4 | 15 | 58/46/12 | 11/4 | W03→a、W04→b、W05→c、W06→NULL、W08→NULL、S1→b、S2→a、S3→c、S4→c、S5→NULL、S6→NULL |

15 次调用各自的出口 file.f_pos 减入口 file.f_pos 均等于该次接收数；每次都发生一次 RE L48 回写。O 的 2 次打开、2 次关闭和两个释放 dput 单计，合并生命周期时共有 19 次顶层调用、13 次 dput。

## 两份成品图与独立抽样

独审依函数守卫和夹具推算路径，再从 A L948–1027 的 80 个 YAML 坐标及 B L965–1066 的 DOT 本体逐属性解析。九节点、十条有向边、孤点 0。每图到达且求值 44 格、到达无条件边 5 格、源未达 31 格。53 个零格中另取一支 22，源未达 31。核对方向、分支所需真值、实际操作数、未求值、穿越、动作实参、各层返回与终点；W07 的来源字段见 R209-02。

| 案 | 当案实到边 | 终点 | A 与 B 各自 格/正/零/穿越 |
|---|---|---|---|
| W01 | E1 | DOT_STOP | 10/1/9/1 |
| W02 | E1 | DOT_STOP | 10/1/9/1 |
| W03 | E2 → E3 → E7 → E9 | FIN | 10/4/6/4 |
| W04 | E2 → E3 → E7 → E9 | FIN | 10/4/6/4 |
| W05 | E2 → E4 → E5 → E7 → E9 | FIN | 10/5/5/5 |
| W06 | E2 → E4 → E5 → E8 → E10 | FIN | 10/5/5/5 |
| W07 | E2 → E4 → E6 | NO_CURSOR | 10/3/7/3 |
| W08 | E2 → E3 → E8 → E10 | FIN | 10/4/6/4 |


| 边 | 方向 | 判定及分支 | A 与 B 各自 格/正/零/穿越 |
|---|---|---|---|
| E1 | G→DOT_STOP | dot_result = False | 8/2/6/2 |
| E2 | G→SELECT | dot_result = True | 8/6/2/6 |
| E3 | SELECT→SCAN | pos_eq_2 = True | 8/3/5/3 |
| E4 | SELECT→LINK | pos_eq_2 = False | 8/3/5/3 |
| E5 | LINK→SCAN | self_empty = False | 8/2/6/2 |
| E6 | LINK→NO_CURSOR | self_empty = True | 8/1/7/1 |
| E7 | SCAN→PARK | ordinary_rejected = True | 8/3/5/3 |
| E8 | SCAN→DETACH | ordinary_rejected = False | 8/2/6/2 |
| E9 | PARK→FIN | unconditional = True | 8/3/5/3 |
| E10 | DETACH→FIN | unconditional = True | 8/2/6/2 |

每图全量 **80/27/53/27**。W02/W05/W08 分别复开十格，各图样本 **30/10/20/10**；另复开 W07 全十格 **10/3/7/3**。E 头的两个冻结版本分别比 SHA、Blob、字节、LF、物理行及各分区。E 的 40 个 A 样本与 40 个 B 样本的实际物理行、单行摘要、引用字段和正文行各与其图的特定坐标相符。W02/E1 拒“..”、LIB L236 后 RE L48/51；W07/E6 游标自连、LIB L243 后 RE L48/51；其余 FIN 资格按各案的 park/detach、dput、LIB L258 和 RE L48/51 核算。 [A L926–946](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/facts-and-boundaries.yaml#L926-L946) [B L965–976](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/kernel-dcache-directory-cursor-paths.dot#L965-L976) [E L743–836](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/evidence.md#L743-L836)

## 三项 R208 按原发现与原门分别裁定

**CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-01　本席签闭。** 从 M208 L641–649、L1218–1220、L1830 重开三处原引用，旧 PRO L66–68 只有 36 字节、3 LF、4afb877c4b54。固定 PRO L69 成句为 144 字节、1 LF、c7c06dcaf4b5，L67–69 为 179 字节、3 LF、8bb8b1d7e473。 M209 的 source_ranges/PRO L54–57 和按字段回指的 L138、P7.original 所在 L135、正文 L196 及旧位置 L139 分别可回取对应旧原处、协议正文和含 LF 局部签名。其用处涵盖无据列 open_questions 或停报、编造整份作废，本批同构建及对象证据不足列 U209-01。E209 的三个新物理位置为 M L57、135、196，逐处复切。 [PRO L67–69](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L67-L69) [M L54–57](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/MANIFEST.md#L54-L57) [M L135–139](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/MANIFEST.md#L135-L139) [M L196](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/MANIFEST.md#L196)

**CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-02　本席签闭。** 旧 A、旧 DOT 头各在 L1879、1880 引 I207:128、AD207:214。四个旧使用点的行摘要，A 为 24d813c45b80 / 804cc2660f55，B 为 c8876a238f65 / 433c67701fbb。两图各自由本件补正分别回到内、外层，内 L128 与外 L214 均为 1011 字节、1 LF、fdf1529a3983。外层 Blob 3056d3feb7d0；两坐标摘要相等源自同一原笔逐字嵌入，内外各自版本、用处仍能区分。R207-01 的 bd_type、shmem_fs_type 两张八成员表保持旧签，F03 选择 bdev_sops 后到 NO_CALLBACK，statfs 返回不适用。 [A L618](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/facts-and-boundaries.yaml#L618) [B L618](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/kernel-dcache-directory-cursor-paths.dot#L618) [AD207 L214](https://github.com/08822407d/MyOS2/blob/f29e226b2445/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-SUPERBLOCK-STATFS-207-review.md#L214)

**CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-03　本席签闭。** 在 208 固定原件独立复切六个 A 终点和六个 DOT 实体属性，并对该案原 returns.directory_method、call_order，及 E208 属于原样本的两个三行组。源入口均从 SH 的实际行判断。两份旧图各 48/21/27/21；W02/W05/W06 各图样本 24/9/15/9。新 A、B 各把原混写动作源保留为共享导航，再按如下实到路径重列。 [A L619](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/facts-and-boundaries.yaml#L619) [B L619](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/kernel-dcache-directory-cursor-paths.dot#L619) [SH L180–210](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/shmem.c#L180-L210)

| 208 案 | 旧 A / B 终点行 | 旧 E 对应终点样本 A / B | 构造 / 局部 error | 实际方法返回顺序 |
|---|---|---|---|---|
| W01/E5 | 2529 / 2565 | — | C1 / 0 | mknod L195 → create L210，int 0 |
| W02/E5 | 2537 / 2566 | 4218 / 4250 | C2 / 0 | mknod L195 → mkdir L204 接值、L205 返回，int 0 |
| W03/E5 | 2545 / 2567 | — | C3 / 0 | mknod L195，int 0 |
| W04/E5 | 2553 / 2568 | — | C4 / 0 | mknod L195，int 0 |
| W05/E8 | 2564 / 2590 | 4229 / 4261 | NULL / -28 | mknod L195 → create L210，int -28 |
| W06/E7 | 2571 / 2584 | 4236 / 4268 | NULL / -28 | mknod L195 → mkdir L204 接值、L205 返回，int -28 |

六案均先经 SH L185 写 -ENOSPC=-28，L187 调构造器。成功返回 C1–C4，于 L189 写 0；失败经 L155 退额函数、L156 返回空指针，W05 的 max_inodes=16 令 free_inodes 5→6，W06 的 max_inodes=0，free_inodes 7→7 且未写。独审从真实返回语句复辨 create 和 mkdir 的外层位置。

## 本批 D00、证据和各自判闭条件

**CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-01　W01 的有序事件在拒单点之后虚列第二次条件判断。** 两图明细行均为 L645，A 行短摘要 54697e4e7a1d，B 行短摘要 07a34f0c6e29。两行在 offer 0、FS L3458 后列出 dot test 1、FS L3462，然后才列 false、FS L3459。该案位置 0、K=0，第一次回调返回 int 7，源码立即在 L3459 返回 false。第二个 if 未被求值。本案 A/B L634 的第二条 dot_checks.evaluated=false、L636 的返回位置、T L291 及 E1 的单格终点均吻合源码。独立推演的时间顺序为 RE L45 种入、FS L3457 判定、L3458 投递、L3459 早返、LIB L236、RE L48 等值回写、RE L51 返回。 [FS L3457–3465](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L3457-L3465) [A L634–645](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/facts-and-boundaries.yaml#L634-L645) [B L634–645](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/kernel-dcache-directory-cursor-paths.dot#L634-L645) [T L291](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/kernel-dcache-directory-cursor.md#L291)

R209-01 判闭须分别按 A209、B209 的 W01 原行登记虚列的事件、实际短路和对应更正顺序，保留旧签。由后继独审从 FS L3457–3467、LIB L235–236、RE L45–51 重切，在两路分别把 timeline 与 dot_checks、actor、dots bool、两层 int return、等值回写及 W01 的 E1/十格核对。以 W02 的“.”接收后确实检查“..”作为相邻对照，覆盖 15 次调用的两个条件执行顺序。修正不改变 W01 的回调次数、终值、早返或图计数。

**CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-02　部分逐案实到来源及 W07 的终点动作源混入未达分支。** A/B L617 的 source_by_case 和本件 source_ranges 把 LIB L238–243、LIST L430–432 作为 W01、W02 的实到语句。两案实际均在 LIB L236 返回。W01 另把 FS L3462 标为实际到达。W03、W04、W08、S1、S2、S4 的点项结果为 true 且 pos=2，从 L239 选 H，跳过 list_is_empty_entry。这六案加 W01/W02 共八案，各图却按案列 LIST L430–432 为“实到语句与值”。例如 A/B L114–115、398、538–539、617 可对读；L637 的 W01 selection 和各案的选择实参可反证。其余七案才执行空判，其中 W07、S7 各得 true，另外五次为 false。逐案 index 和导航表用途不同。 [A L114–115](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/facts-and-boundaries.yaml#L114-L115) [A L538–539](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/facts-and-boundaries.yaml#L538-L539) [B L617](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/kernel-dcache-directory-cursor-paths.dot#L617) [LIB L235–245](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/libfs.c#L235-L245) [LIST L430–432](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L430-L432)

W07/E6 的实际动作栏还将 LIB L240–243 整段列作终点动作源，包含只有游标已连才执行的 L241。原 A L1013 的短摘要 a125ac18b077，DOT 本体 B L1028 为 8b30c17544fe，E 头的样本和正文 L784、831 亦带同一段。该案于 L240 检查空游标，LIST L431 的 next==self 为 true，故 !empty 为 false，经 L243 返回 0，再到 RE L48、51。L241 的 p=cursor 没有发生。图的守卫真值、实参、E6 穿越、NO_CURSOR、两层 int 返回均复得。 [A L1013](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/facts-and-boundaries.yaml#L1013) [B L1028](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/kernel-dcache-directory-cursor-paths.dot#L1028) [E L784](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/evidence.md#L784) [E L831](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/evidence.md#L831)

R209-02 判闭须以旧 A 与旧 DOT 分别保留实际使用点，对 15 次迭代各自列 dots 早返、直接取 H、执行空判的身份、真实条件/动作行与仅导航的范围，复核 2/6/7 分组和空判真 2 假 5。至少逐件对回 W01、W02 及六个取 H 案中的 LIST 标记，并逐案检查同类 scan/选择器导航是否标作实到。分别从两图 W07/E6 原坐标及 E 对应的两组样本切回精确来源，把共用导航和当案行明确区分。以 W05 的真实 L241 和 W08 的空环扫描、L255 实到作反向对照，再从图本体复算全量及样本。

## 历史、授权和具名逐项后决


| 批 | 当时作者 已闭/开放/技术 | 当时审后 已闭/开放/技术 |
|---|---|---|
| 204 | 61/5/54 | 66/1/54 |
| 205 | 66/1/55 | 67/2/55 |
| 206 | 67/2/56 | 69/0/56 |
| 207 | 69/0/57 | 69/3/57 |
| 208 | 69/3/58 | 72/3/58 |
| 209 | 72/3/59 | 75/2/59（本原审） |

D208 L5712–5841 共 130 个实际作者 ID，逐行/字段回到原类、字段键、旧值和重开门。I208 L259–388 同 ID 的签署分别是 69 项维持已闭、57 项维持技术待证、R207 三项签闭、U208 新增技术待证。I208 L389–391 的 R208 三项后来新增开放，作者冻结时尚无此三项。用内层与 AD208 外层的 +89 逐行验签。D209 增 U209-01，作者自闭 0。D209 的 130 个旧作者行在 L1066–1195，八条原字段订正在 L1197–1204，R208 三项在 L1206–1208，新 U 在 L1210。

八条旧订正的 R173-01、R174-01、R175-01/-02、R176-01/-02、R179-01/-02 分别循 D208 L5843–5850、D207 L880–887、D206 对应原行和 D204/D205 字段路径，核原签名键的出现、原值、null 及缺键，并对具名后决内外层。R205-01/-02 在 D206 L624/625 当时为 OPEN，I206 L318/319、AD206 L403/404 后签闭。原签与本次判闭时点分别保留。 [D L1196–1208](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/deferred-findings.yaml#L1196-L1208) [D208 L5843–5850](https://github.com/08822407d/MyOS2/blob/00c3e397cfe8/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/deferred-findings.yaml#L5843-L5850)

U206-01 的 P02.2/.5/.6/.8/.9、C02、C03 七个见证，U207-01 的 F03、C03、C06、P01.2，U208-01 的 N05/W02/S4/S5 两图分别 L2201–2220、2270–2292、2446–2462、2463–2478，均按各自固定对象复取局部原字节。U205-01 和更早的另外 54 项各保原授权与证据门。U209-01 源于本次 4 个正常见证，两图分别在 L666–685（W03）、L726–745（W06）、L846–865（S4）、L866–885（S5）；独审逐项比位置、共享环、H/C/D 邻接及投递返回。该 U 的许可门是 Owner 另授真实运行与对象观察权，将同构建、翻译单元和实际装入与源码绑定，具 P、SB、H、普通子项、同一对 file/cursor 和逐次 ctx 身份与生命周期，再得有序回调、位置/双向邻接前后值及两次关闭的原证。布局和内存字节另需同构建类型与可归属字节。59 项技术待证分别按具证成员或字段重开。 [D L1210](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/deferred-findings.yaml#L1210)

下列每行由本席签出。D 行指本批作者的冻结物理行；I208 行指上次独审内层原行，AD208 均加 89。R209 的原发现和判闭门在本原件上节。

| 限定 ID | 具名裁定 | D209 行 | I208 行 |
|---|---|---|---|
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-01 | 维持已闭 | 1066 | 259 |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-02 | 维持已闭 | 1067 | 260 |
| CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173::R173-01 | 维持已闭 | 1068 | 261 |
| CORE-KERNEL-PACKED-BCD-174::R174-01 | 维持已闭 | 1069 | 262 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-01 | 维持已闭 | 1070 | 263 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-02 | 维持已闭 | 1071 | 264 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-01 | 维持已闭 | 1072 | 265 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-02 | 维持已闭 | 1073 | 266 |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-01 | 维持已闭 | 1074 | 267 |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-02 | 维持已闭 | 1075 | 268 |
| CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183::R183-01 | 维持已闭 | 1076 | 269 |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-01 | 维持已闭 | 1077 | 270 |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-02 | 维持已闭 | 1078 | 271 |
| CORE-KERNEL-ERRNO-NAME-LOOKUP-185::R185-01 | 维持已闭 | 1079 | 272 |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-01 | 维持已闭 | 1080 | 273 |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-02 | 维持已闭 | 1081 | 274 |
| CORE-KERNEL-FAT-ALIAS-CHECKSUM-187::R187-01 | 维持已闭 | 1082 | 275 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-01 | 维持已闭 | 1083 | 276 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-02 | 维持已闭 | 1084 | 277 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-03 | 维持已闭 | 1085 | 278 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-01 | 维持已闭 | 1086 | 279 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-02 | 维持已闭 | 1087 | 280 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-03 | 维持已闭 | 1088 | 281 |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-01 | 维持已闭 | 1089 | 282 |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-02 | 维持已闭 | 1090 | 283 |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-01 | 维持已闭 | 1091 | 284 |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-02 | 维持已闭 | 1092 | 285 |
| CORE-KERNEL-ATA-FLUSH-CAPABILITY-193::R193-01 | 维持已闭 | 1093 | 286 |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-01 | 维持已闭 | 1094 | 287 |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-02 | 维持已闭 | 1095 | 288 |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-01 | 维持已闭 | 1096 | 289 |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-02 | 维持已闭 | 1097 | 290 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-01 | 维持已闭 | 1098 | 291 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-02 | 维持已闭 | 1099 | 292 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-03 | 维持已闭 | 1100 | 293 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-01 | 维持已闭 | 1101 | 294 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-02 | 维持已闭 | 1102 | 295 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-03 | 维持已闭 | 1103 | 296 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-04 | 维持已闭 | 1104 | 297 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-05 | 维持已闭 | 1105 | 298 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-01 | 维持已闭 | 1106 | 299 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-02 | 维持已闭 | 1107 | 300 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-03 | 维持已闭 | 1108 | 301 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-04 | 维持已闭 | 1109 | 302 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-01 | 维持已闭 | 1110 | 303 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-02 | 维持已闭 | 1111 | 304 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-03 | 维持已闭 | 1112 | 305 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-04 | 维持已闭 | 1113 | 306 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-05 | 维持已闭 | 1114 | 307 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-01 | 维持已闭 | 1115 | 308 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-02 | 维持已闭 | 1116 | 309 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-03 | 维持已闭 | 1117 | 310 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-04 | 维持已闭 | 1118 | 311 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-01 | 维持已闭 | 1119 | 312 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-02 | 维持已闭 | 1120 | 313 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-03 | 维持已闭 | 1121 | 314 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-04 | 维持已闭 | 1122 | 315 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-05 | 维持已闭 | 1123 | 316 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-01 | 维持已闭 | 1124 | 317 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-02 | 维持已闭 | 1125 | 318 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-03 | 维持已闭 | 1126 | 319 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-01 | 维持已闭 | 1127 | 320 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-02 | 维持已闭 | 1128 | 321 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-03 | 维持已闭 | 1129 | 322 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-04 | 维持已闭 | 1130 | 323 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-05 | 维持已闭 | 1131 | 324 |
| CORE-KERNEL-CPU-CAPABILITY-WORDS-204::R204-01 | 维持已闭 | 1132 | 325 |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-01 | 维持已闭 | 1133 | 326 |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-02 | 维持已闭 | 1134 | 327 |
| CORE-KERNEL-PACKED-BCD-174::U174-01 | 维持技术待证 | 1135 | 328 |
| CORE-KERNEL-PACKED-BCD-174::U174-02 | 维持技术待证 | 1136 | 329 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | 维持技术待证 | 1137 | 330 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | 维持技术待证 | 1138 | 331 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01 | 维持技术待证 | 1139 | 332 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02 | 维持技术待证 | 1140 | 333 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-01 | 维持技术待证 | 1141 | 334 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-02 | 维持技术待证 | 1142 | 335 |
| MyOS2:178:U178-01 | 维持技术待证 | 1143 | 336 |
| MyOS2:178:U178-02 | 维持技术待证 | 1144 | 337 |
| MyOS2:178:U178-03 | 维持技术待证 | 1145 | 338 |
| MyOS2:178:U178-04 | 维持技术待证 | 1146 | 339 |
| MyOS2:179:U179-01 | 维持技术待证 | 1147 | 340 |
| MyOS2:179:U179-02 | 维持技术待证 | 1148 | 341 |
| MyOS2:180:U180-01 | 维持技术待证 | 1149 | 342 |
| MyOS2:180:U180-02 | 维持技术待证 | 1150 | 343 |
| MyOS2:181:U181-01 | 维持技术待证 | 1151 | 344 |
| MyOS2:181:U181-02 | 维持技术待证 | 1152 | 345 |
| MyOS2:182:U182-01 | 维持技术待证 | 1153 | 346 |
| MyOS2:182:U182-02 | 维持技术待证 | 1154 | 347 |
| MyOS2:183:U183-01 | 维持技术待证 | 1155 | 348 |
| MyOS2:183:U183-02 | 维持技术待证 | 1156 | 349 |
| MyOS2:184:U184-01 | 维持技术待证 | 1157 | 350 |
| MyOS2:184:U184-02 | 维持技术待证 | 1158 | 351 |
| MyOS2:184:U184-03 | 维持技术待证 | 1159 | 352 |
| MyOS2:185:U185-01 | 维持技术待证 | 1160 | 353 |
| MyOS2:185:U185-02 | 维持技术待证 | 1161 | 354 |
| MyOS2:186:U186-01 | 维持技术待证 | 1162 | 355 |
| MyOS2:186:U186-02 | 维持技术待证 | 1163 | 356 |
| MyOS2:186:U186-03 | 维持技术待证 | 1164 | 357 |
| MyOS2:187:U187-01 | 维持技术待证 | 1165 | 358 |
| MyOS2:187:U187-02 | 维持技术待证 | 1166 | 359 |
| MyOS2:188:U188-01 | 维持技术待证 | 1167 | 360 |
| MyOS2:188:U188-02 | 维持技术待证 | 1168 | 361 |
| MyOS2:189:U189-01 | 维持技术待证 | 1169 | 362 |
| MyOS2:189:U189-02 | 维持技术待证 | 1170 | 363 |
| MyOS2:190:U190-01 | 维持技术待证 | 1171 | 364 |
| MyOS2:190:U190-02 | 维持技术待证 | 1172 | 365 |
| MyOS2:191:U191-01 | 维持技术待证 | 1173 | 366 |
| MyOS2:191:U191-02 | 维持技术待证 | 1174 | 367 |
| MyOS2:192:U192-01 | 维持技术待证 | 1175 | 368 |
| MyOS2:192:U192-02 | 维持技术待证 | 1176 | 369 |
| MyOS2:193:U193-01 | 维持技术待证 | 1177 | 370 |
| MyOS2:194:U194-01 | 维持技术待证 | 1178 | 371 |
| MyOS2:195:U195-01 | 维持技术待证 | 1179 | 372 |
| MyOS2:196:U196-01 | 维持技术待证 | 1180 | 373 |
| MyOS2:197:U197-01 | 维持技术待证 | 1181 | 374 |
| MyOS2:198:U198-01 | 维持技术待证 | 1182 | 375 |
| MyOS2:199:U199-01 | 维持技术待证 | 1183 | 376 |
| MyOS2:200:U200-01 | 维持技术待证 | 1184 | 377 |
| MyOS2:201:U201-01 | 维持技术待证 | 1185 | 378 |
| MyOS2:202:U202-01 | 维持技术待证 | 1186 | 379 |
| MyOS2:203:U203-01 | 维持技术待证 | 1187 | 380 |
| MyOS2:204:U204-01 | 维持技术待证 | 1188 | 381 |
| MyOS2:205:U205-01 | 维持技术待证 | 1189 | 382 |
| MyOS2:206:U206-01 | 维持技术待证 | 1190 | 383 |
| MyOS2:207:U207-01 | 维持技术待证 | 1191 | 384 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-01 | 维持已闭 | 1192 | 385 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-02 | 维持已闭 | 1193 | 386 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-03 | 维持已闭 | 1194 | 387 |
| MyOS2:208:U208-01 | 维持技术待证 | 1195 | 388 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-01 | 本席签闭 | 1206 | 389 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-02 | 本席签闭 | 1207 | 390 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-03 | 本席签闭 | 1208 | 391 |
| MyOS2:209:U209-01 | 新增技术待证 | 1210 | — |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-01 | 新增开放文档 | 本次独审 | — |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-02 | 新增开放文档 | 本次独审 | — |


## 逐字窗、协议自检和停点


| 新窗 | 符号 | 固定定义内行 | 含行尾字节 / LF / TAB | SHA-256 短 12 | 新 E 标签行 |
|---|---|---|---|---|---|
| V1 | dcache_dir_open | LIB L132–134 | 102 / 3 / 2 | 723d1515cd96 | 659 |
| V2 | d_alloc_cursor | DC L226–229 | 141 / 4 / 6 | f2bad67f5d17 | 670 |
| V3 | dir_emit_dots | FS L3462–3465 | 112 / 4 / 12 | 124e2f642593 | 682 |
| V4 | scan_positives | LIB L159–163 | 220 / 5 / 10 | befe2ec71edd | 694 |
| V5 | dcache_readdir | LIB L245–249 | 164 / 5 / 13 | 506e9446c6ba | 707 |
| V6 | list_move_tail | LIST L369–370 | 60 / 2 / 6 | 2e61f59c38f4 | 720 |

作者成品六件按序标签为 0/0/0/0/0/6，E 的六段定义体经原始 TAB、空格、LF 和字节逐窗比对。作者 P6 **6/6/0**，本独审对作者成品重切为 **6/6/0**，本原审新设标签数 0。E208 的六个旧证据窗分别与 SH/IN 定义体原行比对，旧作者、旧独审均 6/6/0，旧窗未并入本批分母。

| 208 旧窗符号 | 旧 E 引文范围 | 原源段 | 字节 / LF / TAB | 短摘要 |
|---|---|---|---|---|
| shmem_get_inode | L4110–4113 | SH L133–136 | 141 / 4 / 8 | 1073a225024e |
| init_special_inode | L4124–4127 | IN L380–383 | 101 / 4 / 6 | dd32c0b3f0f3 |
| shmem_free_inode | L4138–4141 | SH L116–119 | 96 / 4 / 5 | 7e82b340d681 |
| shmem_mknod | L4152–4156 | SH L189–193 | 193 / 5 / 10 | 71fea1995a1d |
| shmem_mkdir | L4167–4169 | SH L203–205 | 81 / 3 / 3 | 019c45097be1 |
| shmem_create | L4180–4180 | SH L210–210 | 53 / 1 / 1 | cfb9269a4f71 |

三组固定分支各比 ref、commit、tree 及 options_flags.cmake L41、panic L79 的原行。time refs/remotes/origin/time@a039d9803ade、树 fa8d26ffa2cf，为 kernel/fno-pie/fno-pic 和 smp_processor_id()。direct refs/remotes/origin/master@265f8a5a04cd、树 6573fbc8756d，两处均与 time 同 Blob，2/2。历史 source-master 的本地 refs/heads/master@e8e60cd19540、树 80e16693f6cf，两处是 large/fPIE 和 raw_smp_processor_id()，相对 time 0/2。分支身份分别回到 ref 与提交，不从同两行推断。 [TIME_OPT L41](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L41) [TIME_PAN L79](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/debug/panic.c#L79) [HIST_OPT L41](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/scripts/options_flags.cmake#L41) [HIST_PAN L79](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/debug/panic.c#L79)

P1 公共成品六件及本原稿的禁止形态均零；P2/P6 按实物逐窗；P3 本人读取固定 Git、原件与保存的 API 字节；P4 仅固定选项与可见定义；P5 外部技术结论零；P7/R208-01 审据见上；P8 原冻结与后决具时点；P9 完整本地 NOT_RUN；P10 本题无代码补丁；P11 保留历史原签；P12 审六件实际交付；P13 按本席原生绑定。P9 的 1–9、11、13 仅有本次逐项文本核验，10/12 的补丁与降级围栏条件不适用，来源精度和事件序列的例外依本次 D00。项目程序、编译预处理、链接、Graphviz、QEMU、实机与安全测试均 NOT_RUN。本人 Git 和远端写入为零；发表重试由原经办原笔记录，本席不占用发表动作。

本席在交回前以原成品复读身份、裁定、两项 D00、三项本席签闭、总数、各组和逐项签署。现停在 X16 核回采纳。当前最近主线已发表节点是 208 裁定和 279 合同，五批窗 3/5、X16 累计 8、换代 8/20；只有 209 裁定与后继合同实际发表回读后才到 4/5、9、9/20。历史 C12=9、C13=1、X14=22、X15=10。本窗另有 210 收尾后的停点，停在派发 211 作者前。

独立签署　MYOS2-LEAD-002-CODEX-REVIEW-209　01a28d53-1a81-7ec0-bedc-baffdc73a40f　gpt-6.2-astra / max　UNATTESTED　2026-12-19T16:23:01+08:00
