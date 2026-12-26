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
- agent-workspace/lead/MYOS2-LEAD-002/277-kernel-superblock-statfs-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/kernel-superblock-statfs.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/kernel-superblock-statfs-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/evidence.md
open_questions:
- 三项 D00 各依本原件列明的静态复核条件，由后继具名独审逐项裁定。
- MyOS2:207:U207-01 依 Owner 单独权限、同构建同实例、按序完整字段和 ABI 证据重开。
- MyOS2:206:U206-01、MyOS2:205:U205-01 及其余 54 项原技术待证各依原有权限、见证与证据门。
followup_id: CORE-KERNEL-SUPERBLOCK-STATFS-207
role_instances:
  coordinator:
    task_id: 01a2774a-a608-7312-9911-47c115a34886
    canonical: MYOS2-A-X16
    client_model: gpt-6.3-astra
    client_effort: ultra
    backend_attestation: UNATTESTED
  author:
    task_id: 01a28cb6-a8a5-79d3-895b-1aea941b8084
    canonical: MYOS2-LEAD-002-CODEX-EXEC-67
    client_model: gpt-6.2-sol
    client_effort: max
    backend_attestation: UNATTESTED
  review:
    task_id: 01a28cd1-dd99-7df1-92c3-947883907685
    canonical: MYOS2-LEAD-002-CODEX-REVIEW-207
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
  design:
    task_id: 01a28ce1-f7b7-7010-bc1c-9f334a0cf41b
    canonical: MYOS2-LEAD-002-CODEX-DESIGN-208
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
author: MYOS2-LEAD-002-CODEX-EXEC-67
independent_review_by: MYOS2-LEAD-002-CODEX-REVIEW-207
successor_design_by: MYOS2-LEAD-002-CODEX-DESIGN-208
published_by: MYOS2-A-X16
reviewed_exec_short12: b95a7b943914
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
author_P6: 6/6/0
independent_recheck_P6: 6/6/0
independent_report_sha256_short12: 643094b06afe
designed_contract_sha256_short12: 3713126bfad7
D00:
- R207-01
- R207-02
- R207-03
closed_items: []
actual_exec_G04: PASS
lead_G04_at_publication: PENDING_POST_PUBLICATION
full_local_P9: NOT_RUN
---

# 第207批独立技术裁定与主线采纳

第 207 批在固定源码和给定输入下复得 81 笔直接赋值和 2 笔夹具写，15 次报告调用合计 66 写、47 变、19 等值写、174 保留槽。每图 28 格、16 正、12 零、16 次穿越。两张类型表漏列 read_super，三例 inode 原模式未给定，MANIFEST 的 P4 说明与原协议不符。技术为 PASS_BOUNDED_SOURCE_MODEL，正式为 RETURN_DOCUMENTATION。审后为 69/3/57。

采纳 REVIEW-207 对执行提交 b95a7b943914 的具名独立裁定。固定源码的选表、返回、写入及报告数解为 PASS_BOUNDED_SOURCE_MODEL，排除 F01–F03 未知原模式的无条件值变化。正式为 RETURN_DOCUMENTATION。F 组直接写 81 笔，另有 F02 的 2 笔夹具写。C、P01、P02 各得写/变/等值/保留 27/24/3/69、17/10/7/47、22/13/9/58。每图全部 28/16/12/16，C02/C03 抽样 14/8/6/8。作者与独审 P6 均为 6/6/0。D00 开 R207-01、R207-02、R207-03，分别补齐两张类型表的 read_super、三例原模式未知时的改变条件、P3–P5 逐项来源及 P4 适用边界。作者冻结 69/0/57，审后 69/3/57。旧 69 项文档维持已闭，原 56 项与新增 MyOS2:207:U207-01 维持技术待证。完整本地 P9 与项目运行均为 NOT_RUN。

MYOS2-LEAD-002-CODEX-EXEC-67 已完成本人 G04 并 STOP_WRITING。[唯一作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7861717491)

技术裁定原文由 MYOS2-LEAD-002-CODEX-REVIEW-207 提交。MYOS2-A-X16 核验版本、署名及范围后采纳。MYOS2-LEAD-002-CODEX-DESIGN-208 提交[后继合同](../278-kernel-tmpfs-inode-creation-contract.md)。

以下为独审原件，SHA-256 短12 为 `643094b06afe`。

---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-SUPERBLOCK-STATFS-207
batch: 207
record_type: independent_technical_review
evidence_class: 阶段 2 固定源码、普通值独立复算、发表原字节和保存的 API 原件
produced_by: gpt-6.2-astra
authored_by: MYOS2-LEAD-002-CODEX-REVIEW-207
reviewer_task_id: 01a28cd1-dd99-7df1-92c3-947883907685
model_per_owner: gpt-6.2-astra / max
client_model: gpt-6.2-astra
client_reasoning_effort: max
backend_attestation: UNATTESTED
date: '2026-12-19'
date_timezone: Asia/Shanghai
reviewed_at: '2026-12-19T13:56:56+08:00'
phase: 2
status: final
read_channel: mixed
base_snapshot: time @ a039d9803ade
source_pin_short12: a039d9803ade
released_lead_short12: 70b7e93051d2
reviewed_exec_short12: b95a7b943914
exec_parent_short12: f0a53e9be8cc
execution_source: MyOS2 工作令第 30、31 条和 Owner 在 X16 原处的本窗直接决定
owner_turn: 01a28c78-1aae-7d20-a741-3d4dbc5552d9
coordinator: MYOS2-A-X16
coordinator_task_id: 01a2774a-a608-7312-9911-47c115a34886
publication_assignment: MYOS2-A-X16
contract_designed_by: MYOS2-LEAD-002-CODEX-DESIGN-207
designer_task_id: 01a28ca5-8194-7e50-b2fe-e7b4732d93ce
result_authored_by: MYOS2-LEAD-002-CODEX-EXEC-67
author_task_id: 01a28cb6-a8a5-79d3-895b-1aea941b8084
bounded_technical: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
D00:
- CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-01
- CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-02
- CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-03
closed_by_review: []
author_freeze_disposition:
- 69
- 0
- 57
independent_disposition:
- 69
- 3
- 57
full_local_P9: NOT_RUN
runtime: NOT_RUN
recheck_p6: 6/6/0
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/277-kernel-superblock-statfs-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FS-TYPE-REGISTRY-206-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-19-fs-type-registry206-reviewed-superblock-statfs207.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/kernel-superblock-statfs.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/kernel-superblock-statfs-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/evidence.md
open_questions:
- 三项 D00 各依本原件列明的静态复核条件，由后继具名独审逐项裁定。
- MyOS2:207:U207-01 依 Owner 单独权限、同构建同实例、按序完整字段和 ABI 证据重开。
- MyOS2:206:U206-01、MyOS2:205:U205-01 及其余 54 项原技术待证各依原有权限、见证与证据门。
---

# 第 207 批独立裁定 · 超级块选择与 statfs 写入

正式裁定 **RETURN_DOCUMENTATION**。固定源码中的入口、表选择、填充返回、两种报告器的写和保留，以及两张图的路径，获得 **PASS_BOUNDED_SOURCE_MODEL**。F01–F03 的根 inode 在 LIB L60 接受赋值，写入前模式没有题设值，三例的无条件值变化声明排除在技术通过范围之外。D00 有三项。作者冻结为 69 项已闭文档、0 项开放文档、57 项技术待证。本人裁定后为 **69 项已闭、3 项开放、57 项技术待证**，共 129 个唯一 ID。

## D00 与复核条件

**CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-01 · 两张文件系统类型表漏列成员。** C277 L434 要求完整列出未指定成员。FS L2313 定义活动函数指针 `read_super`，BD L99–104 与 SH L431–437 都未初始化它。按合同约定的普通静态聚合规则，两表该槽均为空指针。A、B 的 bd_type 与 shmem_fs_type 成员清单均遗漏该槽，正文及两图只为这类成员登记 FS L2316–2331。该类型有 8 个活动成员。两表各有 4 个显式成员，各有 4 个未指定成员。bdev 的统计槽属于另一张 bdev_sops 表，仍止于 NO_CALLBACK。 [C277 L434](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/lead/MYOS2-LEAD-002/277-kernel-superblock-statfs-contract.md#L434) [FS L2312–2331](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L2312-L2331) [BD L99–104](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/bdev.c#L99-L104) [SH L431–437](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/shmem.c#L431-L437) [A 两表](https://github.com/08822407d/MyOS2/blob/b95a7b943914/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/facts-and-boundaries.yaml#L2164-L2208) [B 两表](https://github.com/08822407d/MyOS2/blob/b95a7b943914/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/kernel-superblock-statfs-paths.dot#L2167-L2211)

判闭须在后继新件分列 bd_type 未指定的 read_super、fs_flags、mount、next，及 shmem_fs_type 未指定的 read_super、mount、next、fs_supers。对各成员使用适合其类型的零初始化描述。逐表核完整类型、显式成员、注释和未指定成员，给出 FS L2313 与两处初始化器的固定出处、局部字节摘要、A/B 及主件的实际回指。后继独审分别取两表核 8 个字段。

**CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-02 · 三例根模式赋值的前值未知。** C277 L436 给有效 inode，L448 把 new_inode 的内部效果交给夹具。题设对未触及字段给可辨初值，inode.i_mode 却是 LIB L60 直接写的对象。A 的 F01、F02、F03 和 B 的对应三记录都把 `before` 写作“题设有效 inode 的原 mode”，把 `after` 写为 16768，却填入 `changed: true`。若原 umode_t 为八进制 040600，则等值写。若原值为 0，则写后改变。两个前值均满足该夹具。每例直接写 1 次、结果为 040600，F 组 81 笔及报告组的 47 次变化均可复现。 [C277 L434–448](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/lead/MYOS2-LEAD-002/277-kernel-superblock-statfs-contract.md#L434-L448) [LIB L50–62](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/libfs.c#L50-L62) [A 三例](https://github.com/08822407d/MyOS2/blob/b95a7b943914/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/facts-and-boundaries.yaml#L2377-L2379) [B 三例](https://github.com/08822407d/MyOS2/blob/b95a7b943914/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/kernel-superblock-statfs-paths.dot#L2344-L2346)

判闭须在后继新件对 A/B 三案共六处逐项保留目标、写点、umode_t 类型、写后值和“始终写 1 次”，将改变条件记为原值与 040600 不等。用原值 040600 和 0 各复算一次，将未知前值与现场实际值分开。逐处复核任何消费该布尔值的说明和汇总，并保留 F 直接赋值、F02 夹具写和 C/P 数量三个原分母。

**CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-03 · MANIFEST 的 P4 填成 P9 第 4 条。** P4 在协议 L44–46 规定否定断言前的配置来源、原文与快照范围。MANIFEST L849 写的是物理行端点、摘要和长度，适用于 P9 第 4 条。其协议原文使用点只列 L14–32、55–95、97–113，跨过了 L34–54 的 P3、P4、P5。三分支金丝雀与选项原行在成品中能够复开。F03 的 NO_CALLBACK 有表定义和静态初始化规则支持。当前缺口在协议适用性、原文来源与否定性表述的范围。 [PRO L34–54](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L34-L54) [PRO L79–85](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L79-L85) [C277 L483](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/lead/MYOS2-LEAD-002/277-kernel-superblock-statfs-contract.md#L483) [协议使用点](https://github.com/08822407d/MyOS2/blob/b95a7b943914/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/MANIFEST.md#L340-L366) [P3–P5 对照](https://github.com/08822407d/MyOS2/blob/b95a7b943914/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/MANIFEST.md#L846-L851)

判闭须在后继新件列出 P3 读取通道和分支判据、P4 对配置及快照否定语义的要求、P5 外引适用性。每条给出实际消费的固定协议行、摘要、覆盖证据和限制。逐项区分本案源码表的缺省空指针、夹具未到达分支与活动构建的否定断言。若认定后者适用，需按照 P4 给出选项来源、原文和限定语。若本案没有该类断言，说明其边界和依据。P9 第 4 条仍单列，不增删 207 的六个 P2 原窗。

## 实际委派、版本与停笔

Owner 于 X16 直接恢复 206–210。执行源为工作令及该决定。X16 单独协调与发表。277 的合同设计、六件编写与本轮独审分别绑定三个后台 UUID。已逐段亲读规范及 MA/Mne 指定范围 28 项、13 段，末段到条目 27 的 L572，已单独确认。读账原件短摘要 a172286e47d7。本人直接读取固定仓内对象及已保存的实际 API 响应。

| 同轮原件（lead 70b7e93051d2） | Git Blob | SHA-256 短 12 | 字节 / LF |
|---|---|---|---|
| C277 | b83b372700b6 | 01d073fd97c1 | 44688 / 514 |
| AD206 | ae0f02fc76c5 | 5e1498cbae0d | 43306 / 468 |
| K206 | ddea29f27f3f | cbceca193066 | 9181 / 154 |

AD206 外层 L86–468 唯一逐字嵌入 I206 的 383 行原稿，原稿短摘要 b44527d83335。原稿 L318–319 与实发外层 L403–404 记载 REVIEW-206 对两项 R205 的签闭。三件按同轮保存的活动 Contents、固定 Contents、API Blob 解码，与 Git 原字节相等。 [AD206 L403–404](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FS-TYPE-REGISTRY-206-review.md#L403-L404) [K206 L1–34](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-19-fs-type-registry206-reviewed-superblock-statfs207.md#L1-L34) [C277 L489–510](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/lead/MYOS2-LEAD-002/277-kernel-superblock-statfs-contract.md#L489-L510)

首次 G00 时刻 13:12:35（上海时间），执行目标目录为空、发表锁空闲，已有 480 个正标记和 758 个负探针。执行提交 b95a7b943914 的唯一父为 f0a53e9be8cc。逐路径核对 2566 个旧非树项的类型、模式和对象，新增仅以下六件，总 2572 项。作者停笔依据为 13:40:16 的亲自 G04，13:40:59 签停。冻结件内 G04 仍记录发表前状态，停笔原件另记实际 PASS。本人核了候选字节、Git、保存的活动与固定 Contents 及 API Blob。

| 文件 | Git Blob | SHA-256 短 12 | 字节 / LF | 来源版本 / 顶层使用点 | 原窗数 |
|---|---|---|---|---|---|
| MANIFEST.md | 50728ad49669 | c92b0385e43d | 27281 / 1046 | 25 / 37 | 0 |
| kernel-superblock-statfs.md | 2ce5090fcf1f | 64758fe8a4bd | 50359 / 2080 | 28 / 180 | 0 |
| facts-and-boundaries.yaml | f06b2acff7a7 | 2ab537cf8d17 | 227081 / 2452 | 25 / 176 | 0 |
| kernel-superblock-statfs-paths.dot | 6cfcfdb6a9ce | bdfa5e6214b2 | 236315 / 2435 | 25 / 176 | 0 |
| deferred-findings.yaml | 52d13a9cc2a1 | 1e38ed4e0226 | 588021 / 1328 | 14 / 23 | 0 |
| evidence.md | 1aecb722bba6 | 1095eef85560 | 44013 / 1478 | 23 / 63 | 6 |

六件共 1173070 字节。原 PR16 issue 分页 44/0，review 1/0，inline 0。原 PR17 issue 100/100/100/100/16/0，review 30/0，inline 0。G04 冻结范围内的 481 个正标记逐一定位到唯一原回执，757 个负探针均为零，EXEC-67 本批正式交付唯一位于 PR17 评论 7861717491。 [作者交付原评论](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7861717491)

## 固定源与 F 组

refs/remotes/origin/time 的提交与树为 a039d9803ade / fa8d26ffa2cf。实时 refs/remotes/origin/master 为 265f8a5a04cd / 6573fbc8756d。两分支的编译选项与 panic 原行分别来自同一 Blob 6019436417ad、2e9d5b195559。历史 source-master 的 refs/heads/master 为 e8e60cd19540 / 80e16693f6cf，两个 Blob 为 69f129d529fe、a66882bf491d。完整 ref 与提交对象区分前两支。历史选项 L40 是 large/fPIE，time 与 direct 在 L41 为 kernel/fno-pie/fno-pic。L79 的历史 raw_smp_processor_id 与后两者的 smp_processor_id 不同。 [TC1 L41](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L41) [MC1 L41](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/scripts/options_flags.cmake#L41) [HC1 L40](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/scripts/options_flags.cmake#L40) [TC2 L79](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/debug/panic.c#L79) [MC2 L79](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/debug/panic.c#L79) [HC2 L79](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/debug/panic.c#L79)

逐案从 FC 零值及独立 SB 初值开始，独立生成初态、init 后、fill 前、fill 后、get_tree 后五组投影，逐笔核对目标、类型、写点、前后值，再核各层返回。fc.ops 是指向 fs_context_operations 的指针，pctx.ops、sb.s_op 指向 super_operations，sb.s_d_op 单列。对每张实体表重新取活动初始化、注释和类型内全部活动成员。三张超级操作表各有 17 个活动类型成员，两张上下文操作表各有 6 个。文件系统类型表的 2 个漏项见 R207-01。

| 案 | fill / get_tree 返回 | 选表或停点 | 直接写 | 另外的夹具写 |
|---|---|---|---|---|
| F01 | 0 / 0 | simple_super_operations · simple_statfs | 14 | 0 |
| F02 | 0 / 0 | K · simple_statfs | 14 | 2 |
| F03 | 0 / 0 | bdev_sops · NO_CALLBACK | 16 | 0 |
| F04 | 0 / 0 | shmem_ops · shmem_statfs | 13 | 0 |
| F05 | -12 / -12 | simple_super_operations · NOT_REACHED | 9 | 0 |
| F06 | -12 / -12 | Kold · NOT_REACHED | 3 | 0 |
| F07 | -12 / -12 | shmem_ops · NOT_REACHED | 12 | 0 |

F01、F02 通过 init_pseudo 返回各自的 ctx，magic 0x4053 经 pctx.magic 写入 sb。F02 显式供应 K、Dnew。F03 的 bd_init_fs_context 返回 int 0，fc.s_iflags 写 SB_I_CGROUPWB，pctx.ops 选择 bdev_sops，sb.s_magic 为 0x62646576。BD L77 的 statfs 是注释，资格终点 NO_CALLBACK，报告器返回不适用。成功的新根由 SUP L306 写 SB_ACTIVE，L309 取得 fc.root。F04 的上下文选项 mode 为 01777，实际根助手取独立、零值 SBI.mode，操作数模式为 040000。普通 sb.s_flags、sb.s_iflags、fc.sb_flags、fc.s_iflags 保持各自类型与来源。 [LIB L45–66](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/libfs.c#L45-L66) [BD L76–90](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/bdev.c#L76-L90) [SH L284–306](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/shmem.c#L284-L306) [SUP L297–314](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/super.c#L297-L314)

F05 在 new_inode 返回 NULL 时止于 LIB L52，四笔先行 SB 写已发生。F06 在 SH L286 因私有对象分配失败提前返回，SB 投影保留。F07 在 SH L299 发生 NULL 到 NULL 的根赋值，SH L305 调清理，L273–275 释放私有对象并把有效的 sb.s_fs_info 清空。失败三例均向外返回 -12，无 SUP 的两笔成功写。委托的分配、inode、引用、d_make_root 内部效果属于题设边界。

## 15 次报告调用与两张图

按 STAT L8–21 的 12 个具名成员，将 fsid.val 展开 2 槽、spare 展开 4 槽，共 16 个有效标量。S 为 101 到 116，Z 全零。simple 在 LIB L30–32 取给定 dentry 对应 sb.s_magic、PAGE_SIZE、NAME_MAX。shmem 在 SH L163–165 写 TMPFS_MAGIC、4096、255，块数非零才写 f_blocks，inode 配额非零才写 f_files 和 f_ffree。两回调均返回 int 0。C05 的 magic 是 82，两路的 f_bsize 均取常量 4096。C06 的 sb.s_magic 与 s_blocksize 均未成为这两个结果的操作数。 [STAT L8–21](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/statfs.h#L8-L21) [FSID L81](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/posix_types.h#L81) [LIB L27–34](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/libfs.c#L27-L34) [SH L159–175](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/shmem.c#L159-L175)

| 案步 | 实际输入 | 目标 | 写 / 变 / 等值写 / 保留 | 返回 |
|---|---|---|---|---|
| C01 | C01 | OUT_C01 | 3 / 3 / 0 / 13 | 0 |
| C02 | C02 | OUT_C02 | 4 / 4 / 0 / 12 | 0 |
| C03 | C03 | OUT_C03 | 5 / 4 / 1 / 11 | 0 |
| C04 | C04 | OUT_C04 | 6 / 6 / 0 / 10 | 0 |
| C05 | C05 | OUT_C05 | 3 / 3 / 0 / 13 | 0 |
| C06 | C06 | OUT_C06 | 6 / 4 / 2 / 10 | 0 |
| P01.1 | C04 | P01.L | 6 / 6 / 0 / 10 | 0 |
| P01.2 | C01 | P01.L | 3 / 0 / 3 / 13 | 0 |
| P01.3 | C05 | P01.L | 3 / 1 / 2 / 13 | 0 |
| P01.4 | C03 | P01.L | 5 / 3 / 2 / 11 | 0 |
| P02.1 | C02 | P02.L | 4 / 4 / 0 / 12 | 0 |
| P02.2 | C04 | P02.R | 6 / 6 / 0 / 10 | 0 |
| P02.3 | C06 | P02.L | 6 / 2 / 4 / 10 | 0 |
| P02.4 | C01 | P02.R | 3 / 0 / 3 / 13 | 0 |
| P02.5 | C05 | P02.L | 3 / 1 / 2 / 13 | 0 |

单案 96 槽为 27/24/3/69，P01 四步 64 槽为 17/10/7/47，P02 五步 80 槽为 22/13/9/58。合计 240 个本次目标槽，为 66/47/19/174。9 个序列步的另一缓冲各保留 16 槽，另计 144。逐槽核对了有序操作数、类型、前后值、掩码、声明、写源和未写时的原槽。C03 的 f_ffree 明写 0→0，C06 的 f_blocks=103、f_files=106 属等值写，f_ffree 为 107→37。P01.2 两门关闭，仍读回前步留下的 4294967301、4294967299、17。正文 L2052–2069 的逐步向量、M/T/E 的最终汇总均回到上述原分母。

A 由 YAML 取其图结构，B 由实体 DOT 节点、七条有向边及各边的四组记录独立解码。逐格复核源节点是否抵达、判断、支路真假、写入目标与操作数、穿越数、落点、零因，入场三笔与边目标写数分别计。终点 R 为 int 0。基于 SH L161–175 的四条实际路径如下。

| 案 | 路径 | 格 / 正 / 零 / 穿越 |
|---|---|---|
| C01 | E → B → I → R | 7 / 3 / 4 / 3 |
| C02 | E → B → WB → I → R | 7 / 4 / 3 / 4 |
| C03 | E → B → I → WI → R | 7 / 4 / 3 / 4 |
| C04 | E → B → WB → I → WI → R | 7 / 5 / 2 / 5 |

每图 6 节点、7 边，四案合计 28/16/12/16。C02 与 C03 构成 14/8/6/8 的交叉样本。A 节点 L2401–2406、边 L2408–2414、坐标 L2417–2447、路径 L2449–2452。B 节点 L2373–2378、实体边 L2379–2434、四条路径 L2368–2371。逐个复开 E 冻结表的 28 个样本物理定位与含行尾摘要。 [A 节点与边](https://github.com/08822407d/MyOS2/blob/b95a7b943914/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/facts-and-boundaries.yaml#L2401-L2414) [B 节点与前两条实体边](https://github.com/08822407d/MyOS2/blob/b95a7b943914/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/kernel-superblock-statfs-paths.dot#L2373-L2393) [交叉抽样](https://github.com/08822407d/MyOS2/blob/b95a7b943914/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/evidence.md#L1404-L1421)

## 原文、协议和历史后决

六件逐件 P1 均为 0，P6 标签分布 0/0/0/0/0/6。以实际发布 Blob 逐一重切定义内窗口，对照相邻物理行、路径、符号、LF、TAB、空格、字节和摘要，五件的相对回指均落到实际引文。独审 P6 **6/6/0**。私有更正 724d4447d555 仅将作者自检的 evidence.md P1 计数从 6 改为 0。早版自检短摘要 e025148ba3c9，改后 e6ed45379fd0，二者仅该 JSON 字段不同。作者交回原单均为 c5e862acb9ce。六件冻结原字节一致。

| 窗 / 函数 | 源行 | 字节 / LF / TAB | SHA-256 短 12 |
|---|---|---|---|
| V1 · init_pseudo | 94–98 | 132 / 5 / 10 | 8a2db1613a38 |
| V2 · bd_init_fs_context | 85–89 | 141 / 5 / 6 | 8dca963d34af |
| V3 · pseudo_fs_fill_super | 45–49 | 177 / 5 / 5 | dd14f76f78cf |
| V4 · shmem_fill_super | 291–294 | 118 / 4 / 4 | c82d596d4cb7 |
| V5 · simple_statfs | 30–33 | 104 / 4 / 4 | 4e918b99bfd0 |
| V6 · shmem_statfs | 167–171 | 143 / 5 / 8 | 13de5ad1c276 |

逐件重新取版本和局部字节，顶层与嵌套的来源范围按六件顺序实核 43、180、176、176、1259、87 次，另核 D 的 8 个和 E 的 38 个同批物理范围。有效物理摘要与来源使用的完整性分开判断，R207-01 及 R207-03 涉及漏列原使用点。P9 静态对应中，第 1、2、5、6、8、11、13 项的计数、字节原窗、引用及用语均可重取。第 3、4 项的已列路径与行端点可重开。第 3、9 项的成员清单和协议使用点需上述补正。第 7 项按历史配对见相异，direct 与 time 同 Blob。第 10、12 项在正常文档交付中不适用。完整本地 P9、项目运行均为 **NOT_RUN**。

D204 作者冻结 61/5/54 → I204 审后 66/1/54。D205 作者冻结 66/1/55 → I205 审后 67/2/55。D206 作者冻结 67/2/56 → I206 审后 69/0/56。D207 作者冻结 69/0/57，共 126 个唯一 ID，作者签闭零项。125 个既有 ID 按 D206 实际类别与行取回，各个较早冻结项按原指针检查实值、缺项与原签。D204、D205、D206 分别命中 120、122、125 个原冻结 ID，I204、I205、I206 的逐 ID 后决分别命中 121、124、125 项。八组 R205-02 字段从其实际 D204/D205 原字段、D206 关联及 I204/I205/I206 具名后决分别核对。两项 R205 在 206 签闭，本轮继续维持。

下表逐项列本人裁定。D207 与 D206 使用各自作者冻结的物理行，I206 列同时给出独审原笔与实发外层物理行。旧项的重开授权与证据门继续取本行指向的原件。

| 限定 ID | 本次裁定 | D207 行 | D206 行 | I206 原 / 实发行 |
|---|---|---|---|---|
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-01 | 维持已闭 | 754 | 556 | 251 / 336 |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-02 | 维持已闭 | 755 | 557 | 252 / 337 |
| CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173::R173-01 | 维持已闭 | 756 | 558 | 253 / 338 |
| CORE-KERNEL-PACKED-BCD-174::R174-01 | 维持已闭 | 757 | 559 | 254 / 339 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-01 | 维持已闭 | 758 | 560 | 255 / 340 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-02 | 维持已闭 | 759 | 561 | 256 / 341 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-01 | 维持已闭 | 760 | 562 | 257 / 342 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-02 | 维持已闭 | 761 | 563 | 258 / 343 |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-01 | 维持已闭 | 762 | 564 | 259 / 344 |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-02 | 维持已闭 | 763 | 565 | 260 / 345 |
| CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183::R183-01 | 维持已闭 | 764 | 566 | 261 / 346 |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-01 | 维持已闭 | 765 | 567 | 262 / 347 |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-02 | 维持已闭 | 766 | 568 | 263 / 348 |
| CORE-KERNEL-ERRNO-NAME-LOOKUP-185::R185-01 | 维持已闭 | 767 | 569 | 264 / 349 |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-01 | 维持已闭 | 768 | 570 | 265 / 350 |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-02 | 维持已闭 | 769 | 571 | 266 / 351 |
| CORE-KERNEL-FAT-ALIAS-CHECKSUM-187::R187-01 | 维持已闭 | 770 | 572 | 267 / 352 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-01 | 维持已闭 | 771 | 573 | 268 / 353 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-02 | 维持已闭 | 772 | 574 | 269 / 354 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-03 | 维持已闭 | 773 | 575 | 270 / 355 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-01 | 维持已闭 | 774 | 576 | 271 / 356 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-02 | 维持已闭 | 775 | 577 | 272 / 357 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-03 | 维持已闭 | 776 | 578 | 273 / 358 |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-01 | 维持已闭 | 777 | 579 | 274 / 359 |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-02 | 维持已闭 | 778 | 580 | 275 / 360 |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-01 | 维持已闭 | 779 | 581 | 276 / 361 |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-02 | 维持已闭 | 780 | 582 | 277 / 362 |
| CORE-KERNEL-ATA-FLUSH-CAPABILITY-193::R193-01 | 维持已闭 | 781 | 583 | 278 / 363 |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-01 | 维持已闭 | 782 | 584 | 279 / 364 |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-02 | 维持已闭 | 783 | 585 | 280 / 365 |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-01 | 维持已闭 | 784 | 586 | 281 / 366 |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-02 | 维持已闭 | 785 | 587 | 282 / 367 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-01 | 维持已闭 | 786 | 588 | 283 / 368 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-02 | 维持已闭 | 787 | 589 | 284 / 369 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-03 | 维持已闭 | 788 | 590 | 285 / 370 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-01 | 维持已闭 | 789 | 591 | 286 / 371 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-02 | 维持已闭 | 790 | 592 | 287 / 372 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-03 | 维持已闭 | 791 | 593 | 288 / 373 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-04 | 维持已闭 | 792 | 594 | 289 / 374 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-05 | 维持已闭 | 793 | 595 | 290 / 375 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-01 | 维持已闭 | 794 | 596 | 291 / 376 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-02 | 维持已闭 | 795 | 597 | 292 / 377 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-03 | 维持已闭 | 796 | 598 | 293 / 378 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-04 | 维持已闭 | 797 | 599 | 294 / 379 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-01 | 维持已闭 | 798 | 600 | 295 / 380 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-02 | 维持已闭 | 799 | 601 | 296 / 381 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-03 | 维持已闭 | 800 | 602 | 297 / 382 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-04 | 维持已闭 | 801 | 603 | 298 / 383 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-05 | 维持已闭 | 802 | 604 | 299 / 384 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-01 | 维持已闭 | 803 | 605 | 300 / 385 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-02 | 维持已闭 | 804 | 606 | 301 / 386 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-03 | 维持已闭 | 805 | 607 | 302 / 387 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-04 | 维持已闭 | 806 | 608 | 303 / 388 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-01 | 维持已闭 | 807 | 609 | 304 / 389 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-02 | 维持已闭 | 808 | 610 | 305 / 390 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-03 | 维持已闭 | 809 | 611 | 306 / 391 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-04 | 维持已闭 | 810 | 612 | 307 / 392 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-05 | 维持已闭 | 811 | 613 | 308 / 393 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-01 | 维持已闭 | 812 | 614 | 309 / 394 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-02 | 维持已闭 | 813 | 615 | 310 / 395 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-03 | 维持已闭 | 814 | 616 | 311 / 396 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-01 | 维持已闭 | 815 | 617 | 312 / 397 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-02 | 维持已闭 | 816 | 618 | 313 / 398 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-03 | 维持已闭 | 817 | 619 | 314 / 399 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-04 | 维持已闭 | 818 | 620 | 315 / 400 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-05 | 维持已闭 | 819 | 621 | 316 / 401 |
| CORE-KERNEL-CPU-CAPABILITY-WORDS-204::R204-01 | 维持已闭 | 820 | 622 | 317 / 402 |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-01 | 维持已闭 | 821 | 624 | 318 / 403 |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-02 | 维持已闭 | 822 | 625 | 319 / 404 |
| CORE-KERNEL-PACKED-BCD-174::U174-01 | 维持技术待证 | 823 | 627 | 320 / 405 |
| CORE-KERNEL-PACKED-BCD-174::U174-02 | 维持技术待证 | 824 | 628 | 321 / 406 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | 维持技术待证 | 825 | 629 | 322 / 407 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | 维持技术待证 | 826 | 630 | 323 / 408 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01 | 维持技术待证 | 827 | 631 | 324 / 409 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02 | 维持技术待证 | 828 | 632 | 325 / 410 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-01 | 维持技术待证 | 829 | 633 | 326 / 411 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-02 | 维持技术待证 | 830 | 634 | 327 / 412 |
| MyOS2:178:U178-01 | 维持技术待证 | 831 | 635 | 328 / 413 |
| MyOS2:178:U178-02 | 维持技术待证 | 832 | 636 | 329 / 414 |
| MyOS2:178:U178-03 | 维持技术待证 | 833 | 637 | 330 / 415 |
| MyOS2:178:U178-04 | 维持技术待证 | 834 | 638 | 331 / 416 |
| MyOS2:179:U179-01 | 维持技术待证 | 835 | 639 | 332 / 417 |
| MyOS2:179:U179-02 | 维持技术待证 | 836 | 640 | 333 / 418 |
| MyOS2:180:U180-01 | 维持技术待证 | 837 | 641 | 334 / 419 |
| MyOS2:180:U180-02 | 维持技术待证 | 838 | 642 | 335 / 420 |
| MyOS2:181:U181-01 | 维持技术待证 | 839 | 643 | 336 / 421 |
| MyOS2:181:U181-02 | 维持技术待证 | 840 | 644 | 337 / 422 |
| MyOS2:182:U182-01 | 维持技术待证 | 841 | 645 | 338 / 423 |
| MyOS2:182:U182-02 | 维持技术待证 | 842 | 646 | 339 / 424 |
| MyOS2:183:U183-01 | 维持技术待证 | 843 | 647 | 340 / 425 |
| MyOS2:183:U183-02 | 维持技术待证 | 844 | 648 | 341 / 426 |
| MyOS2:184:U184-01 | 维持技术待证 | 845 | 649 | 342 / 427 |
| MyOS2:184:U184-02 | 维持技术待证 | 846 | 650 | 343 / 428 |
| MyOS2:184:U184-03 | 维持技术待证 | 847 | 651 | 344 / 429 |
| MyOS2:185:U185-01 | 维持技术待证 | 848 | 652 | 345 / 430 |
| MyOS2:185:U185-02 | 维持技术待证 | 849 | 653 | 346 / 431 |
| MyOS2:186:U186-01 | 维持技术待证 | 850 | 654 | 347 / 432 |
| MyOS2:186:U186-02 | 维持技术待证 | 851 | 655 | 348 / 433 |
| MyOS2:186:U186-03 | 维持技术待证 | 852 | 656 | 349 / 434 |
| MyOS2:187:U187-01 | 维持技术待证 | 853 | 657 | 350 / 435 |
| MyOS2:187:U187-02 | 维持技术待证 | 854 | 658 | 351 / 436 |
| MyOS2:188:U188-01 | 维持技术待证 | 855 | 659 | 352 / 437 |
| MyOS2:188:U188-02 | 维持技术待证 | 856 | 660 | 353 / 438 |
| MyOS2:189:U189-01 | 维持技术待证 | 857 | 661 | 354 / 439 |
| MyOS2:189:U189-02 | 维持技术待证 | 858 | 662 | 355 / 440 |
| MyOS2:190:U190-01 | 维持技术待证 | 859 | 663 | 356 / 441 |
| MyOS2:190:U190-02 | 维持技术待证 | 860 | 664 | 357 / 442 |
| MyOS2:191:U191-01 | 维持技术待证 | 861 | 665 | 358 / 443 |
| MyOS2:191:U191-02 | 维持技术待证 | 862 | 666 | 359 / 444 |
| MyOS2:192:U192-01 | 维持技术待证 | 863 | 667 | 360 / 445 |
| MyOS2:192:U192-02 | 维持技术待证 | 864 | 668 | 361 / 446 |
| MyOS2:193:U193-01 | 维持技术待证 | 865 | 669 | 362 / 447 |
| MyOS2:194:U194-01 | 维持技术待证 | 866 | 670 | 363 / 448 |
| MyOS2:195:U195-01 | 维持技术待证 | 867 | 671 | 364 / 449 |
| MyOS2:196:U196-01 | 维持技术待证 | 868 | 672 | 365 / 450 |
| MyOS2:197:U197-01 | 维持技术待证 | 869 | 673 | 366 / 451 |
| MyOS2:198:U198-01 | 维持技术待证 | 870 | 674 | 367 / 452 |
| MyOS2:199:U199-01 | 维持技术待证 | 871 | 675 | 368 / 453 |
| MyOS2:200:U200-01 | 维持技术待证 | 872 | 676 | 369 / 454 |
| MyOS2:201:U201-01 | 维持技术待证 | 873 | 677 | 370 / 455 |
| MyOS2:202:U202-01 | 维持技术待证 | 874 | 678 | 371 / 456 |
| MyOS2:203:U203-01 | 维持技术待证 | 875 | 679 | 372 / 457 |
| MyOS2:204:U204-01 | 维持技术待证 | 876 | 680 | 373 / 458 |
| MyOS2:205:U205-01 | 维持技术待证 | 877 | 681 | 374 / 459 |
| MyOS2:206:U206-01 | 维持技术待证 | 878 | 683 | 375 / 460 |
| MyOS2:207:U207-01 | 新增技术待证 | 1209 | — | — |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-01 | 新增开放文档 | 本次独审 | — | — |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-02 | 新增开放文档 | 本次独审 | — | — |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-03 | 新增开放文档 | 本次独审 | — | — |

MyOS2:206:U206-01 的 P02.2/.5/.6/.8/.9、C02、C03 七个冻结见证与同构建和注册表的授权门继续有效。MyOS2:205:U205-01 及其余 54 项各依原行。新增 MyOS2:207:U207-01 已核 F03、C03、C06、P01.2 四个双路见证。重开需 Owner 单独授权、同一构建与装入对象、同一 dentry/sb/s_op 和回调身份，shmem 另需同一 s_fs_info 及三项配额，再取同一目标地址的前后有效字段、调用先后与返回。字节级 ABI 还需同实例布局、宽度、填充和传输证据。

本人仅办理本批独审。后续三项文档补正各待独立签闭。发布与五批计数由 X16 据实际回读登记。现有订阅的额度、重置窗口及本人分项用量未获可核数据。

MYOS2-LEAD-002-CODEX-REVIEW-207 · 01a28cd1-dd99-7df1-92c3-947883907685 · gpt-6.2-astra / max · UNATTESTED · 2026-12-19T13:56:56+08:00
