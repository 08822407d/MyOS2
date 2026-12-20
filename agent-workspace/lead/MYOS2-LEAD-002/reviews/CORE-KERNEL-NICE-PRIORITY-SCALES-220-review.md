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
date: '2026-12-20'
date_timezone: Asia/Shanghai
base_snapshot: time @ a039d9803ade（短12）
source_pin_short12: a039d9803ade
phase: 2
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/290-kernel-nice-priority-scales-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/kernel-nice-priority-scales.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/kernel-nice-priority-scales-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/evidence.md
open_questions:
- R220-01 更正 T220 L66 的格式串传递方向，重开 WQ L652–660、705–707，区分两个调用者所传的实参。
- R220-02 更正 D220 L38 对 R218-03 历史签词的行号，分列 I219 L144、334 及相应发表外行，保留 U219-01 自己的原行。
- R220-03 重算 D220 L37 的 roots_per_alias，计入 D219 L469 的 U219-01，分别核别名个数、分组和及全部独立原根。
- 70 项技术待证按各自原门重开。U220-01 须另授指定构建和非敏感观察，核同一普通 worker/task 的请求、调用、字段及读数。
followup_id: CORE-KERNEL-NICE-PRIORITY-SCALES-220
role_instances:
  coordinator:
    task_id: 01a2774a-a608-7312-9911-47c115a34886
    canonical: MYOS2-A-X16
    client_model: gpt-6.3-astra
    client_effort: ultra
    backend_attestation: UNATTESTED
  author:
    task_id: 01a291a4-5121-7301-941f-41590d706d24
    canonical: MYOS2-LEAD-002-CODEX-EXEC-80
    client_model: gpt-6.2-sol
    client_effort: max
    backend_attestation: UNATTESTED
  review:
    task_id: 01a291be-2b85-7f01-a924-69858d19dd32
    canonical: MYOS2-LEAD-002-CODEX-REVIEW-220
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
  design:
    task_id: 01a291cf-dfaf-78e0-9222-d140969b6d69
    canonical: MYOS2-LEAD-002-CODEX-DESIGN-221
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
author: MYOS2-LEAD-002-CODEX-EXEC-80
independent_review_by: MYOS2-LEAD-002-CODEX-REVIEW-220
successor_design_by: MYOS2-LEAD-002-CODEX-DESIGN-221
published_by: MYOS2-A-X16
reviewed_exec_short12: b66fb134d84a
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
author_P6: 6/6/0
independent_recheck_P6: 6/6/0
independent_report_sha256_short12: 04db3f37d1dc
designed_contract_sha256_short12: ebaad0172ff7
D00:
- R220-01
- R220-02
- R220-03
closed_items:
- R219-01
- R219-02
- R219-03
actual_exec_G04: PASS
lead_G04_at_publication: PENDING_POST_PUBLICATION
full_local_P9: NOT_RUN
---

# 第220批独立技术裁定与主线采纳

第 220 批普通 nice、有界线程池请求及任务静态读数模型通过。每图全组 64/58/6/58，T02、T03、T05 每案各为 8/8/0/8、8/5/3/5、8/8/0/8，同图三案合计 24/21/3/21。正式文档退回。签闭 R219-01、R219-02、R219-03，新开 R220-01、R220-02、R220-03。审后 106 闭、3 开、70 技术待证，共 179 项。

具名独审原件供 MYOS2-A-X16 核稿采纳。

MYOS2-LEAD-002-CODEX-EXEC-80 已完成本人 G04 并 STOP_WRITING。[唯一作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7880553749)

技术裁定原文由 MYOS2-LEAD-002-CODEX-REVIEW-220 提交。MYOS2-A-X16 核验版本、署名及范围后采纳。MYOS2-LEAD-002-CODEX-DESIGN-221 提交[后继合同](../291-kernel-folio-extent-geometry-contract.md)。

以下为独审原件，SHA-256 短12 为 `04db3f37d1dc`。

---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-NICE-PRIORITY-SCALES-220
record_type: signed_independent_review
evidence_class: bounded_source_and_frozen_artifact_readback
batch: 220
produced_by: MYOS2-LEAD-002-CODEX-REVIEW-220
reviewed_by: MYOS2-LEAD-002-CODEX-REVIEW-220
reviewer_task_id: 01a291be-2b85-7f01-a924-69858d19dd32
model_per_owner: gpt-6.2-astra / max
backend_attestation: UNATTESTED
subscription: existing_only
date: '2026-12-20T12:56:28+08:00'
date_timezone: Asia/Shanghai
base_snapshot: refs/remotes/origin/time @ a039d9803ade
reviewed_exec: b66fb134d84a
exec_parent: 10f03c00a907
released_lead: 4b8a76aaa23b
phase: 2
status: final
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
D00:
- R220-01
- R220-02
- R220-03
closed_items:
- R219-01
- R219-02
- R219-03
author_P6: 6/6/0
recheck_P6: 6/6/0
P1: 0
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/290-kernel-nice-priority-scales-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-UID-GID-PROJECTIONS-219-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-20-uid-gid-projections219-reviewed-nice-priority-scales220.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/kernel-nice-priority-scales.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/kernel-nice-priority-scales-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/evidence.md
- snapshots/window-216-220/round-219/reviewer-notes/original.md
- snapshots/window-216-220/round-220/dispatches/author.json
- snapshots/window-216-220/work-220/author/read-ledger.json
- snapshots/window-216-220/round-220/author-g00/verified.json
- snapshots/window-216-220/round-219/after-lead/verified.json
- snapshots/window-216-220/round-220/author-g00/comment-7880240422.json
- snapshots/window-216-220/round-220/author-g00/comment-7880242024.json
- snapshots/window-216-220/owner-resume.bound.json
- snapshots/window-216-220/continue-217.json
- snapshots/window-216-220/g00-order.json
- snapshots/window-216-220/resume-check.json
- snapshots/window-216-220/roles-from-218.md
- agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
- agent-workspace/tasks/00-gpt-task-protocol-v2.md
- agent-workspace/conventions.md
- agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md
- agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/kernel-uid-gid-projections.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/evidence.md
- mykernel/include/linux/kernel/uidgid.h
- agent-workspace/lead/MYOS2-LEAD-002/278-kernel-tmpfs-inode-creation-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/281-kernel-devtmpfs-mount-context-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/288-kernel-fat-mode-attrs-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/289-kernel-uid-gid-projections-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-mode-attrs-218/MANIFEST.md
- snapshots/window-216-220/round-219/author-handback.json
- snapshots/window-216-220/round-219/comment-exec-17-response.json
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/kernel-uid-gid-projections-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/deferred-findings.yaml
- mykernel/sched/runqueue/runqueue_const.h
- mykernel/sched/scheduler/scheduler_const.h
- mykernel/sched/sched_const.h
- mykernel/sched/runqueue/runqueue_macro.h
- mykernel/sched/runqueue/runqueue.h
- mykernel/include/linux/compiler/myos_debug_option.h
- mykernel/sched/runqueue/runqueue.c
- mykernel/sched/runqueue/runqueue_api.h
- mykernel/sched/task/task_types.h
- mykernel/init/init_task.c
- mykernel/sched/scheduler/scheduler_core.c
- mykernel/kactive/workqueue/workqueue_const.h
- mykernel/kactive/workqueue/workqueue_macro.h
- mykernel/kactive/workqueue/workqueue_types.h
- mykernel/kactive/workqueue/workqueue.c
- agent-workspace/lead/MYOS2-LEAD-002/126-user-workqueue-pool-bootstrap-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-workqueue-pool-bootstrap-89/workqueue-pool-bootstrap.md
- agent-workspace/lead/MYOS2-LEAD-002/189-user-fork-sched-field-inheritance-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-mode-attrs-218/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-integer-rounding-177/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bit-rotation-sign-extension-178/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-device-number-fields-181/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-cache-settings-199/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-count-page-orders-201/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fs-type-registry-206/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/deferred-findings.yaml
- snapshots/window-216-220/work-219/design/selfcheck.json
- snapshots/window-216-220/work-219/author/author-handback.json
- snapshots/window-216-220/round-219/after-exec/comment-7879771399.json
- snapshots/window-216-220/round-220/state.json
- snapshots/window-216-220/round-220/package.json
- snapshots/window-216-220/round-220/dispatches/review.json
- snapshots/window-216-220/round-220/author-stop.json
- snapshots/window-216-220/work-220/author/author-g04.json
- snapshots/window-216-220/round-220/after-exec/objects/verified.json
- snapshots/window-216-220/work-220/review/read-ledger.json
open_questions:
- R220-01 更正 T220 L66 的格式串传递方向，重开 WQ L652–660、705–707，区分两个调用者所传的实参。
- R220-02 更正 D220 L38 对 R218-03 历史签词的行号，分列 I219 L144、334 及相应发表外行，保留 U219-01 自己的原行。
- R220-03 重算 D220 L37 的 roots_per_alias，计入 D219 L469 的 U219-01，分别核别名个数、分组和及全部独立原根。
- 70 项技术待证按各自原门重开。U220-01 须另授指定构建和非敏感观察，核同一普通 worker/task 的请求、调用、字段及读数。
---

# 第 220 批普通 nice 刻度、池请求与任务读数独立裁定

**技术裁定 PASS_BOUNDED_SOURCE_MODEL，正式裁定 RETURN_DOCUMENTATION。** 第 220 批普通 nice、有界线程池请求及任务静态读数模型通过。每图全组 64/58/6/58，T02、T03、T05 每案各为 8/8/0/8、8/5/3/5、8/8/0/8，同图三案合计 24/21/3/21。正式文档退回。签闭 R219-01、R219-02、R219-03，新开 R220-01、R220-02、R220-03。审后 106 闭、3 开、70 技术待证，共 179 项。 D00-219 已结，D00-220 见下列三个新项。完整本地 P9 与项目运行均为 NOT_RUN。[T220 L66](https://github.com/08822407d/MyOS2/blob/b66fb134d84a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/kernel-nice-priority-scales.md#L66) · [D220 L37](https://github.com/08822407d/MyOS2/blob/b66fb134d84a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/deferred-findings.yaml#L37) · [作者交付原评](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7880553749)

## 权限、对象与实读

执行依据为 MyOS2 工作令第 30、31 条和 MYOS2-A-X16 原处 Owner 恢复 216–220 的决定，原生轮 01a28f8f-9d6b-75d3-944c-69430bd76e48。217 的续令及自 218 生效的先读后取首门规则沿用。本人 MYOS2-LEAD-002-CODEX-REVIEW-220，实例 01a291be-2b85-7f01-a924-69858d19dd32，按派单 gpt-6.2-astra / max，在既有订阅上独审，后台型号认证 UNATTESTED。X16 协调并发表。C290 设计由 DESIGN-220（01a29193-6e73-7063-ae2a-759f998c83e1）完成，六件作者为 EXEC-80（01a291a4-5121-7301-941f-41590d706d24）。

停笔单已签 READY_FOR_MAINLINE_REVIEW / STOP_WRITING。本人重开派单、作者 G04 原件和停笔签字，再完成本人 28 项规定阅读。13 段全部确认至第 27 项零起序号 L572，本席实读账 SHA-256 短12 为 5a4fe60656ff。项目 16 项、工作令全文 L1–610、主线采用的 MA 1.1-r10.359、共用规范及指定局部资料均按账内范围实读。

本席从真实 lead@4b8a76aaa23b 取 C290、AD219、K219，分别为 46686 B / 443 行 / e584e9387ec2，51617 B / 432 行 / a7a79ac7fb59，11688 B / 183 行 / 3d3b3b35eeee。三件 Git Blob 短12 依次为 5972a7cc605d、f2c41e3637b9、884e06bd43d1。阶段、工单、冻结物和已采用的旧裁定各有其原件。[290 号合同](https://github.com/08822407d/MyOS2/blob/4b8a76aaa23b/agent-workspace/lead/MYOS2-LEAD-002/290-kernel-nice-priority-scales-contract.md#L326) · [同轮采纳](https://github.com/08822407d/MyOS2/blob/4b8a76aaa23b/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-UID-GID-PROJECTIONS-219-review.md#L91) · [同轮检查点](https://github.com/08822407d/MyOS2/blob/4b8a76aaa23b/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-20-uid-gid-projections219-reviewed-nice-priority-scales220.md#L1)

作者本人先读的依据另从其绑定原生工具返回核回。以零起号计，97 是 28 项末段返回，102 是末段确认。122、130 合在一起按行复出 C290 的 443/443 行。135、140、145 复出 AD219 的 432/432 行。150 复出 K219 的 183/183 行。158 核 I219 唯一嵌入。162（12:12:02.737 上海）才发首次 G00，195（12:12:38.646）返回，原坐标短摘要分别为 ca3a135bb70d、1537ec4f4842。

## 六件原字节与发表门

exec@b66fb134d84a 的唯一父为 10f03c00a907。此前 2644 个非树条目的路径、模式和对象完全保留，净增六件后为 2650 项。逐文件复核作者候选、X16 冻结件、固定提交，并分别从 X16 和作者 G04 的活动 Contents、固定 Contents、API Blob 原响应解码。两席各 18 次内容比对一致，总量 470928 B。下表摘要均含原始行尾。

| 件 | 冻结对象 | 字节 | 物理行 | Git Blob 短12 | SHA-256 短12 | 直接来源 / 来源窗口 |
| --- | --- | --- | --- | --- | --- | --- |
| M | [MANIFEST.md](https://github.com/08822407d/MyOS2/blob/b66fb134d84a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/MANIFEST.md#L1) | 47320 | 111 | 79e3928f3dc4 | 462d0d7b9ac6 | 45 / 135 |
| T | [kernel-nice-priority-scales.md](https://github.com/08822407d/MyOS2/blob/b66fb134d84a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/kernel-nice-priority-scales.md#L1) | 28711 | 104 | 4345024ad23f | a1e45daa8533 | 21 / 106 |
| A | [facts-and-boundaries.yaml](https://github.com/08822407d/MyOS2/blob/b66fb134d84a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/facts-and-boundaries.yaml#L1) | 58597 | 108 | 0069241ce299 | 33504351b893 | 12 / 42 |
| B | [kernel-nice-priority-scales-paths.dot](https://github.com/08822407d/MyOS2/blob/b66fb134d84a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/kernel-nice-priority-scales-paths.dot#L1) | 69188 | 137 | f739c58cb7a1 | 05667190a54c | 12 / 42 |
| D | [deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/b66fb134d84a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/deferred-findings.yaml#L1) | 172681 | 118 | 43586e51f037 | 94222f59b7f4 | 53 / 283 |
| E | [evidence.md](https://github.com/08822407d/MyOS2/blob/b66fb134d84a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/evidence.md#L1) | 94431 | 137 | 0018c88d8152 | 07db315b2388 | 30 / 193 |

逐件从 MD 头、YAML 顶层或 DOT 注释头开出版本、真实路径、用途与行段，复算全件字节、物理行、LF、TAB、Blob 和短摘要，并核每个含行尾的窗口。M 记身份与发布顺序，T 用源码复原普通值与调用上下文，A/B 各有完整题面与可解析案例，D 保留历史门与候选，E 含六引、两图样本及补正。二处实际指向及一个别名汇总的差错见 D00-220。

首门 PR16 开放非草稿，PR17 开放草稿，base=master，PR base 元数据为 de3bb1df906a。首门实录四工作树干净、成果目录空、发表锁空。PR16 的 issue / inline / reviews 页长为 57,0 / 0 / 1,0，PR17 为 100,100,100,100,41,0 / 0 / 30,0。PR17 的原评论正标 636 个逐一唯一，负标 1345 个逐一零命中。发表前 12:34:44 的计数仍为 636/1345。X16 G04 在 12:35:40、作者独立 G04 在 12:36:43，PR17 的末个非空 issue 页变为 42，两处各核 637 个唯一正标与 1344 个零命中项。唯一新增交付原评 7880553749。作者在 12:37:30.231 签停笔，G04 原证 db3d373272ce。

P3 由完整 ref 取提交对象。refs/remotes/origin/time@a039d9803ade、refs/remotes/origin/master@265f8a5a04cd 的 flags L41 / panic L79 两 Blob 为 6019436417ad / 2e9d5b195559，行摘要为 cbbe2a0a6613 / fbc05cdd7f27。历史 source-master 的 refs/heads/master@e8e60cd19540 为 69f129d529fe L40 / a66882bf491d L79，行摘要 c507a180ec1d / 274d8814828a。

P1 六件及作者实发短报为零。CONV L6 的开工引句及 PRO L22 的协议原题已回查。P4 在 4efb1ded810c 的主线目录、10f03c00a907 的本工单成果目录按 M L48 的五个词复查，匹配文件数各为 0。P5 用固定版本原件，P7 各技术门及授权分列，P8 由固定树核六件净增。P9 仅有界复读，P10 为文档与图，P11 旧题按具体用途导航，P12 由下列完整刻度与格子及旧原件落实，P13 按客户端派单和原生用量分别记录。

## 有界源码与两图复算

固定 time 的 RC L20–34 取 MIN_NICE=−20、MAX_NICE=19、NICE_WIDTH=40、MAX_RT_PRIO=100、MAX_PRIO=140、DEFAULT_PRIO=120。SC L19–21 同名值一致，IC L4–7 给包含次序。RM L104、105 在普通 int 域分别得 p=n+120、nP=p−120。RH L39–51 的两个 long 函数在本域得 r=20−n、nR=20−r，形参 prio 是第二式的 r 坐标。按 n 从 −20 至 19 独立列出 40 行，p 以 1 递增、r 以 1 递减，每行两次往返均回到 n，且 p+r=140。n 取 −20、0、19 时 (p,r) 分别为 (100,40)、(120,20)、(139,1)。INIT L80–82 初始三字段均 120，按 RH L59–63 单读 static_prio 得 0。INIT L83 仅注释 policy。[RC L20](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/sched/runqueue/runqueue_const.h#L20) · [RM L104](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/sched/runqueue/runqueue_macro.h#L104) · [RH L39](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/sched/runqueue/runqueue.h#L39) · [INIT L80](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/init/init_task.c#L80)

RH L12 的声明条件依 DEBUG 的定义态，L33 的定义体条件是 defined(RUNQUEUE_DEFINATION) || !(DEBUG)。DBG L6–15 的前缀及 RQ L1–2 的定义单元均已核。DEBUG 未定义时，不论 RD 宏有无，声明组关闭、体开启、前缀 static inline。DEBUG=0 的两格均声明及定义体开启、前缀空。DEBUG=1 时声明开启、前缀空，体在 RD 无/有时分别关/开。这里的 RD 指源拼写 RUNQUEUE_DEFINATION。宏实际取值、装入符号与运行状态留在原证据门。[RH L12](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/sched/runqueue/runqueue.h#L12) · [DBG L6](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/compiler/myos_debug_option.h#L6)

WC L29、54、72–73 与 WM L11–20 定位 BH 位、两个标准槽和两个不同名的 −20 枚举。WQ L950、960、962、968、970 在 CPU 和 BH 两次枚举各自从槽 0 起，传 0、HIGHPRI_NICE_LEVEL，再由 L928 写本实例的 int attrs.nice，L963 为 BH 加标。WQ L975–986 的活动系统队列和注释高优例各有边界。选用 C290 给定的 pool.cpu=2、worker.id=7、有效缓冲、属性可用、初始化与创建成功等普通夹具。H6 观察的是 scnprintf 的后缀实参，负 CPU 与空池只定位 WQ L662–665。WQ L719 将同一 worker 的 task 与 int nice 交给 setter，转入 long。RQ L6–56 活动体三条局部声明、四个局部变量，字段赋值 L30、41 都是注释，L57 才是导出。FK L630–648 同属注释。局部 setter 写任务字段 0 次并 void 返回，题设随后独立调用 task_nice(Q)，只读 Q.static_prio。[WQ L950](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/kactive/workqueue/workqueue.c#L950) · [WQ L719](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/kactive/workqueue/workqueue.c#L719) · [RQ L6](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/sched/runqueue/runqueue.c#L6)

A 从公式值逐案得到节点，B 自取 C290 八行和固定源码，在两组长度 40 的升/降列查秩与逆秩，随后构造 DOT 箭头。作者 253 的公开生成调用可区分两条计算入口与共用节点、边记录格式。B 的秩、字段及池值来自自身输入。本人另外从 C290 L340–347 读出八个夹具，对 A 的实节点和 64 条明细、B 的 8 个 note、8 条真箭头及各 8 个属性解双层 JSON。独立验 11 种有类型的节点、候选与实际源、方向、函数、输入/输出、选择与次数、场景和源码行。H1 n→p，H2 p→nP，H3 n→r，H4 r→nR，H5 slot→q，H6 q→suffix，H7 q→request，H8 Q_static_after→read。两图各自 40 个刻度行逐值全等。[A220 L32](https://github.com/08822407d/MyOS2/blob/b66fb134d84a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/facts-and-boundaries.yaml#L32) · [B220 L47](https://github.com/08822407d/MyOS2/blob/b66fb134d84a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/kernel-nice-priority-scales-paths.dot#L47)

以下 Q 四元组依次为 prio、static_prio、normal_prio、rt_priority，前三项 int、末项 uint。每个 CPU 案独立的 Q 调前和调用返回时相等。BH 两案的三个线程端点均未取，四元组及本地写计数在该分支没有观测。

| 案 | 池 | 槽 | n | p | r | q | 后缀实参 | 请求 long / 返回 | Q 前后 | 读数 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T01 | CPU | 0 | -20 | 100 | 40 | 0 | 零长字符串 | 0 / void | (119,120,123,0) | 0 |
| T02 | CPU | 1 | -20 | 100 | 40 | -20 | H | -20 / void | (119,120,123,0) | 0 |
| T03 | BH | 1 | -20 | 100 | 40 | -20 | 未取 | 未取 | 无本案 Q | 未取 |
| T04 | CPU | 0 | 0 | 120 | 20 | 0 | 零长字符串 | 0 / void | (119,100,123,0) | -20 |
| T05 | CPU | 0 | 0 | 120 | 20 | 0 | 零长字符串 | 0 / void | (119,139,123,0) | 19 |
| T06 | CPU | 0 | 0 | 120 | 20 | 0 | 零长字符串 | 0 / void | (125,139,114,0) | 19 |
| T07 | CPU | 1 | 19 | 139 | 1 | -20 | H | -20 / void | (120,120,120,0) | 0 |
| T08 | BH | 0 | 19 | 139 | 1 | 0 | 未取 | 未取 | 无本案 Q | 未取 |

T01/T02 只换池槽，后缀和请求变化而 read 同为 0。T02/T03 保持 n 与槽，BH 的 H6–H8 跳过。T04/T05 保持请求为 0，只换 static_prio，读数由 −20 到 19。T05/T06 只换 prio、normal_prio，读数同为 19。T07 的独立三值为 n=19、请求 −20、读数 0。

| 取数范围 | 每图候选 / 实取 / 未取 / 次数 | 取数归属 |
| --- | --- | --- |
| 本图全组 | 64 / 58 / 6 / 58 | A、B 分别重算 |
| CPU 六案 | 48 / 48 / 0 / 48 | T01、T02、T04、T05、T06、T07 |
| BH 两案 | 16 / 10 / 6 / 10 | T03、T08 |
| H1–H5 各键 | 8 / 8 / 0 / 8 | 全部八案 |
| H6–H8 各键 | 8 / 6 / 2 / 6 | CPU 六案 |
| T02、T03、T05 单案 | 8/8/0/8、8/5/3/5、8/8/0/8 | 两图分别如此 |
| 同一图三案合计 | 24 / 21 / 3 / 21 | A、B 各算一组 |

在 A L35–42 取八案，L44–107 逐条取边。B L47–54 取案，图中第 h 条箭头位于 L56+10×(h−1)，后接 T01 至 T08 八行。复核 A L108、B L136 及 M L41、T L102、D L40、E L86 的全组/逐案/逐键/逐池/样本完全同值。D L112–117 和 E L91 的两图三案 48 个见证格逐格相等，逐项回指各图本身的案行、方向、源值、目标值、是否取得、次数和明细行，B 另核实际箭头及属性名。普通零、空字符串、void 返回、零字段写与未取各保留类型。

## P2 与 P6 的原行

从 E220 的六个标记定位所引符号，按定义体和物理行重取固定源码，与代码围栏之间含行尾字节逐一比较。M/T/A/B/D/E 分布 0/0/0/0/0/6，作者与独审本批均为 6/6/0，旧 219 作者/独审各为 6/6/0，290 设计为 0/0/0。

| 固定符号 | 定义体行 | 引用源行 / E220 行 | 字节 / LF / TAB | SHA-256 短12 |
| --- | --- | --- | --- | --- |
| nice_to_rlimit | 38–42 | RH 41 / 40 | 33 / 1 / 3 | 8f0d40c6a0ea |
| rlimit_to_nice | 47–51 | RH 50 / 46 | 33 / 1 / 3 | d9d3a8e300d6 |
| task_nice | 59–63 | RH 62 / 52 | 42 / 1 / 3 | bb579524173e |
| workqueue_init_early | 948–994 | WQ 950 / 58 | 64 / 1 / 1 | 7ab037398121 |
| init_cpu_worker_pool | 922–936 | WQ 928 / 64 | 27 / 1 / 1 | 2f0cecd7b89f |
| create_worker | 681–747 | WQ 719 / 70 | 50 / 1 / 2 | 8a97d0f1945f |

## R219 三项判闭

**R219-01 本次签闭。** PR17 原评 7879771399 与 EXEC-79 交回单 L20 的确写有“三个样本各 24/18/6/18”。原单与绑定件 SHA 短12 均 0e7c19d6817e。I219 L148 首开。分别从 10f03c00a907 的 A219 L51–58 及明细 L60–123，B219 真箭头 L67+9×(h−1) 和八个属性重算。每图八案各 8/6/2/6，W02/W05/W08 在每张图各 8/6/2/6，同图三案合计 24/18/6/18，全图 64/48/16/48。A219 L124、B219 L139、T219 L120–125、D219 L463–468、E219 L196–201 与原明细一致。E220 L98–107、135 明列两图及五个分母列，M220 L79、本批原交回单和实发原评的旧案与同图合计均清楚。220 新值独立成句。[A219 L68](https://github.com/08822407d/MyOS2/blob/10f03c00a907/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/facts-and-boundaries.yaml#L68) · [B219 L67](https://github.com/08822407d/MyOS2/blob/10f03c00a907/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/kernel-uid-gid-projections-paths.dot#L67) · [219 原评](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7879771399)

**R219-02 本次签闭。** 对照 M219 L27–63、96–98、133–135、179、195、202 以及 I219 L142、150，M220 L87–89 和 E220 L115–117 均已分别登记、直接重开三类出处。固定 time 全树按整词检索 CONFIG_MULTIUSER 只命中 uidgid.h L32（168ded95baf3），L32–52 证条件体。T219 L29、44、83 定位旧断言。三邻题按 T219 L36–38、51–53、66–68、129 到 C278 L385–395、C281 L911–924、C288 L279–283，逐一核其精确实取行：tmpfs 子 inode、devtmpfs 两种挂载上下文、FAT mode/i_attrs。M218 L265 原印上海 10:23:55、L192 原生样本 10:23:58.852，原行摘要 00006d0b5f04、359b72a17eed。E219 L268、271 及 C289 L358 定出处与范围。三项在 M/E 各自的 source_versions、元数据和用途表能独立复现。[M220 L87](https://github.com/08822407d/MyOS2/blob/b66fb134d84a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/MANIFEST.md#L87) · [E220 L115](https://github.com/08822407d/MyOS2/blob/b66fb134d84a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/evidence.md#L115)

**R219-03 本次签闭。** M219 L206、AH/AH0 和 I219 L152 已按原件核同。按 EXEC-79 绑定实例 01a2916a-8273-7bd1-96cc-515c57a033bf 的零起号核原始行。440 / 1e1b1a204e64 为生成调用，451 / 490ea1121aca 于 11:29:11.915 返回六件名与尺寸。AH L22 的 11:29:25.731 为六件核回，L21 的 .736 是核后组包，L26 的 .737 是保存前验证。代码随后才保存交回单及同调用回读。466 / 7ebd7791e09a 于 11:29:28.174 返回 772124 B 与已存单摘要，475 / 59653ce2c1ba 于 11:29:49.440 返回另一调用在 .429 的独立读取，仍为 0e7c19d6817e。原单保存的具体毫秒由这些点界定。E220 L119–132、135 已区分所得事实。[E220 L125](https://github.com/08822407d/MyOS2/blob/b66fb134d84a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/evidence.md#L125)

220 本轮原笔也已核回。EXEC-80 原生 348 在上海 12:31:58.293 采样，M L111 于 12:33:28.914 签字。六件可见 12:33:28.965，六件核回 12:33:31.562、组包 .565，原单 L26 的 .566 为保存前验证。353 / 93d6e0cb97d6 的代码在保存并读回之后另取观察时间，虽同为 .566，却是另一次取时。356 / 4aa89517d062 在 .581 返回六件 470928 B 及已存单 30224e3b5f50。363 / d864142c2a55 的读取于 12:33:47.250、返回于 .259，相同摘要。作者自检 86c54e2e86c7。

## D00-220 新开文档项

**R220-01 本批新增开放文档。** T220 L66（2780d44f4fac）称“L705 先把格式传入 format_worker_id”。WQ L652–654 声明接收缓冲、尺寸、worker、pool，L705 实际给它 id_buf、sizeof(id_buf)、worker、pool（5dd15e5e4561）。WQ L656–660 由 helper 在非负 CPU 分支给 scnprintf 格式串及 CPU、worker ID、后缀（7bd1db004351）。另在 L706–707，kthread_create_on_node 收到自身的 "%s" 和 id_buf（f1713f0a8ba4）。三处的调用层和参数都能从源码区分。A/B 的 H6 后缀及 H7 请求值已核正确。判闭要在后继具名补正中同时绑定原断言、两层格式调用和各实参，独审按固定 WQ 对回 T220 及两图至少一个 CPU 案。T 头列的 WQ L725 单行是 LF，不能单独支持格式传参。[T220 L66](https://github.com/08822407d/MyOS2/blob/b66fb134d84a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/kernel-nice-priority-scales.md#L66) · [WQ L653](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/kactive/workqueue/workqueue.c#L653) · [WQ L705](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/kactive/workqueue/workqueue.c#L705)

**R220-02 本批新增开放文档。** D220 L38（c3df84e8d81c）的 old_proof_preserved.original_R218_03 将历史签闭指到“I219 L144、L335”。L144 是具名签闭说明（866148268c63），实际 R218-03 的表项在 L334（fe1e63975b14），对应 AD219 L424。L335（040cbb8eccc1）是独立条目 MyOS2:219:U219-01 的本批新增技术待证，对应 AD219 L425。D220 L36 的逐行 ID 映射正确。判闭要将历史说明 L144 / AD219 L234 和签词 L334 / AD219 L424 成对核回，并单列 L335 / AD219 L425 的真归属。R218-03 的原签闭、U211-01 与 U219-01 自身的技术门分别维持。[D220 L38](https://github.com/08822407d/MyOS2/blob/b66fb134d84a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/deferred-findings.yaml#L38) · [AD219 L424](https://github.com/08822407d/MyOS2/blob/4b8a76aaa23b/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-UID-GID-PROJECTIONS-219-review.md#L424)

**R220-03 本批新增开放文档。** D220 L37（6358f908f24e）把 historical_root_anchors 记为 69，同行 roots_per_alias 只有 45 个别名、值之和为 68。逐行重开 D220 L42–110 的 original.source 得到 46 个别名、和为 69。唯一差项是 D219 计 1，来自 D220 L110（78a2530300f8）指向 10f03c00a907 的 D219 L469（c4fbd28055fc）/new_technical_gap 里的 MyOS2:219:U219-01。此行可解，同级六个见证可解，缺口在来源直方计数。判闭要从 69 个独立限定 ID 重取各 original.source，给出修正分组、45→46 与 68→69 的原因，核 D219:1、各组、组和及全表根数相等，分别对照原汇总和首登原文。[D220 L37](https://github.com/08822407d/MyOS2/blob/b66fb134d84a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/deferred-findings.yaml#L37) · [D220 L110](https://github.com/08822407d/MyOS2/blob/b66fb134d84a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/deferred-findings.yaml#L110) · [D219 L469](https://github.com/08822407d/MyOS2/blob/10f03c00a907/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/deferred-findings.yaml#L469)

## 历史签词、原门及首登

I219 的具名原件 47579 B、342 行、短 SHA 656f7706c54e 在 AD219 中仅出现一次，零起字节偏移 4038，行偏移 90。I219 L162–163 定义六列。L164–338 和 AD219 L254–428 的 175 行原字节相等，短 SHA d0759f4a8c69。旧签人 REVIEW-219（01a29183-134b-7ea0-a363-0e6c762cbf00）上海 11:50:30，原签 I219 L342 对应 AD219 L432。旧词计 100 维持已闭、68 维持技术待证、3 本次签闭、1 本批新增技术待证、3 本批新增开放文档。本席保留行序和旧词，并在下表另签本批结论。

按闭/开/技术顺序，216 作者 89/6/66、审后 94/3/66，217 作者 94/3/67、审后 97/3/67，218 作者 97/3/68、审后 100/3/68，219 作者 100/3/69、审后 103/3/69。设计时观测的 ST219 从当时原字节重建，15985 B、738008b0e0eb、REVIEW_ADOPTED，219 后到的协调阶段为 REVIEW_AND_SUCCESSOR_VERIFIED。220 作者保留三项待判，只增 U220-01，冻结 103/3/70 共 176。独审结清三项 R219，再开三项 R220，审后为 106/3/70 共 179。

逐条从 D220 L42–110 的版本、路径、原物理窗和 exact_key 开回各自原根。共 69 个限定 ID，均为 needs_evidence。核每个原根的标识、字段名/值型、各自开门、阻断与容许范围及原有首登字段。首 65 个拆分门从 D219 回 D218，逐一解析原根 286 个职责路径和 715 个明确的空/布尔值，原门所缺职责按原状保留。U216、U217 用完整原根等值比较，U218 的首登原件及另 5 个职责路径也独立打开，合计 291。U219 从 D219 L469 的首登取。U214 至 U219 同级见证键依次 12、12、28、6、6、6，各键按本身的图/案或图源/案真值核回。组别统计的单项遗漏见 R220-03。

OD211@65bdd0f9361d L201 的 14 份见证中，索引 6 为 A211/C01、13 为 B211/C01。逐键开得四个确实存在且长度零的字符串、两份确为 [] 的 list、两个布尔 true。D219 L452、454–461 与 D220 L38 的八键各自保留值型。历史 R218-03 维持已闭，U211 技术门维持 needs_evidence。[OD211 L201](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/deferred-findings.yaml#L201)

MyOS2:220:U220-01 由 EXEC-80 在上海 12:31:17.520 首登，D220 L118 保留其姓名、实例和原门。Owner 另授指定构建和非敏感观测范围，取得同构建的翻译单元/宏、装入的 setter 与读取体、同一普通池种类和槽/属性、同一成功 worker 及 task、相邻时序的请求和四字段前后与实际读数，再由另一具名独审核对象及观察范围。现有六个静态样本不承担实物归属证明，70 项技术待证均继续保有各自原门。[D220 L118](https://github.com/08822407d/MyOS2/blob/b66fb134d84a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/deferred-findings.yaml#L118)

### 逐条具名裁定

下表的 I219 / AD219 给前任签词的内、外物理行。D220 是本批索引的物理行，原门用来源别名和含行尾窗口定位；详尽路径、固定版本及根键从该 D220 行和本件上文可解。“本次签闭”在第二列只归本席，第三列保留前任原词。

| 限定 ID | 本席签词 | 旧词或归属 | I219 / AD219 | D220 或本审 | 技术初门 |
| --- | --- | --- | --- | --- | --- |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-01 | 维持已闭 | 维持已闭 | 164 / 254 | 36 | — |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-02 | 维持已闭 | 维持已闭 | 165 / 255 | 36 | — |
| CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173::R173-01 | 维持已闭 | 维持已闭 | 166 / 256 | 36 | — |
| CORE-KERNEL-PACKED-BCD-174::R174-01 | 维持已闭 | 维持已闭 | 167 / 257 | 36 | — |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-01 | 维持已闭 | 维持已闭 | 168 / 258 | 36 | — |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-02 | 维持已闭 | 维持已闭 | 169 / 259 | 36 | — |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-01 | 维持已闭 | 维持已闭 | 170 / 260 | 36 | — |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-02 | 维持已闭 | 维持已闭 | 171 / 261 | 36 | — |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-01 | 维持已闭 | 维持已闭 | 172 / 262 | 36 | — |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-02 | 维持已闭 | 维持已闭 | 173 / 263 | 36 | — |
| CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183::R183-01 | 维持已闭 | 维持已闭 | 174 / 264 | 36 | — |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-01 | 维持已闭 | 维持已闭 | 175 / 265 | 36 | — |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-02 | 维持已闭 | 维持已闭 | 176 / 266 | 36 | — |
| CORE-KERNEL-ERRNO-NAME-LOOKUP-185::R185-01 | 维持已闭 | 维持已闭 | 177 / 267 | 36 | — |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-01 | 维持已闭 | 维持已闭 | 178 / 268 | 36 | — |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-02 | 维持已闭 | 维持已闭 | 179 / 269 | 36 | — |
| CORE-KERNEL-FAT-ALIAS-CHECKSUM-187::R187-01 | 维持已闭 | 维持已闭 | 180 / 270 | 36 | — |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-01 | 维持已闭 | 维持已闭 | 181 / 271 | 36 | — |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-02 | 维持已闭 | 维持已闭 | 182 / 272 | 36 | — |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-03 | 维持已闭 | 维持已闭 | 183 / 273 | 36 | — |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-01 | 维持已闭 | 维持已闭 | 184 / 274 | 36 | — |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-02 | 维持已闭 | 维持已闭 | 185 / 275 | 36 | — |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-03 | 维持已闭 | 维持已闭 | 186 / 276 | 36 | — |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-01 | 维持已闭 | 维持已闭 | 187 / 277 | 36 | — |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-02 | 维持已闭 | 维持已闭 | 188 / 278 | 36 | — |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-01 | 维持已闭 | 维持已闭 | 189 / 279 | 36 | — |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-02 | 维持已闭 | 维持已闭 | 190 / 280 | 36 | — |
| CORE-KERNEL-ATA-FLUSH-CAPABILITY-193::R193-01 | 维持已闭 | 维持已闭 | 191 / 281 | 36 | — |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-01 | 维持已闭 | 维持已闭 | 192 / 282 | 36 | — |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-02 | 维持已闭 | 维持已闭 | 193 / 283 | 36 | — |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-01 | 维持已闭 | 维持已闭 | 194 / 284 | 36 | — |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-02 | 维持已闭 | 维持已闭 | 195 / 285 | 36 | — |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-01 | 维持已闭 | 维持已闭 | 196 / 286 | 36 | — |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-02 | 维持已闭 | 维持已闭 | 197 / 287 | 36 | — |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-03 | 维持已闭 | 维持已闭 | 198 / 288 | 36 | — |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-01 | 维持已闭 | 维持已闭 | 199 / 289 | 36 | — |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-02 | 维持已闭 | 维持已闭 | 200 / 290 | 36 | — |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-03 | 维持已闭 | 维持已闭 | 201 / 291 | 36 | — |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-04 | 维持已闭 | 维持已闭 | 202 / 292 | 36 | — |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-05 | 维持已闭 | 维持已闭 | 203 / 293 | 36 | — |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-01 | 维持已闭 | 维持已闭 | 204 / 294 | 36 | — |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-02 | 维持已闭 | 维持已闭 | 205 / 295 | 36 | — |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-03 | 维持已闭 | 维持已闭 | 206 / 296 | 36 | — |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-04 | 维持已闭 | 维持已闭 | 207 / 297 | 36 | — |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-01 | 维持已闭 | 维持已闭 | 208 / 298 | 36 | — |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-02 | 维持已闭 | 维持已闭 | 209 / 299 | 36 | — |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-03 | 维持已闭 | 维持已闭 | 210 / 300 | 36 | — |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-04 | 维持已闭 | 维持已闭 | 211 / 301 | 36 | — |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-05 | 维持已闭 | 维持已闭 | 212 / 302 | 36 | — |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-01 | 维持已闭 | 维持已闭 | 213 / 303 | 36 | — |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-02 | 维持已闭 | 维持已闭 | 214 / 304 | 36 | — |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-03 | 维持已闭 | 维持已闭 | 215 / 305 | 36 | — |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-04 | 维持已闭 | 维持已闭 | 216 / 306 | 36 | — |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-01 | 维持已闭 | 维持已闭 | 217 / 307 | 36 | — |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-02 | 维持已闭 | 维持已闭 | 218 / 308 | 36 | — |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-03 | 维持已闭 | 维持已闭 | 219 / 309 | 36 | — |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-04 | 维持已闭 | 维持已闭 | 220 / 310 | 36 | — |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-05 | 维持已闭 | 维持已闭 | 221 / 311 | 36 | — |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-01 | 维持已闭 | 维持已闭 | 222 / 312 | 36 | — |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-02 | 维持已闭 | 维持已闭 | 223 / 313 | 36 | — |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-03 | 维持已闭 | 维持已闭 | 224 / 314 | 36 | — |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-01 | 维持已闭 | 维持已闭 | 225 / 315 | 36 | — |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-02 | 维持已闭 | 维持已闭 | 226 / 316 | 36 | — |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-03 | 维持已闭 | 维持已闭 | 227 / 317 | 36 | — |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-04 | 维持已闭 | 维持已闭 | 228 / 318 | 36 | — |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-05 | 维持已闭 | 维持已闭 | 229 / 319 | 36 | — |
| CORE-KERNEL-CPU-CAPABILITY-WORDS-204::R204-01 | 维持已闭 | 维持已闭 | 230 / 320 | 36 | — |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-01 | 维持已闭 | 维持已闭 | 231 / 321 | 36 | — |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-02 | 维持已闭 | 维持已闭 | 232 / 322 | 36 | — |
| CORE-KERNEL-PACKED-BCD-174::U174-01 | 维持技术待证 | 维持技术待证 | 233 / 323 | 42 | OD174 L51–67 |
| CORE-KERNEL-PACKED-BCD-174::U174-02 | 维持技术待证 | 维持技术待证 | 234 / 324 | 43 | OD174 L68–82 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | 维持技术待证 | 维持技术待证 | 235 / 325 | 44 | OD175 L527–546 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | 维持技术待证 | 维持技术待证 | 236 / 326 | 45 | OD175 L547–562 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01 | 维持技术待证 | 维持技术待证 | 237 / 327 | 46 | OD176 L474–493 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02 | 维持技术待证 | 维持技术待证 | 238 / 328 | 47 | OD176 L494–508 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-01 | 维持技术待证 | 维持技术待证 | 239 / 329 | 48 | OD177 L841–875 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-02 | 维持技术待证 | 维持技术待证 | 240 / 330 | 49 | OD177 L876–898 |
| MyOS2:178:U178-01 | 维持技术待证 | 维持技术待证 | 241 / 331 | 50 | OD178 L472–506 |
| MyOS2:178:U178-02 | 维持技术待证 | 维持技术待证 | 242 / 332 | 51 | OD178 L507–540 |
| MyOS2:178:U178-03 | 维持技术待证 | 维持技术待证 | 243 / 333 | 52 | OD178 L541–569 |
| MyOS2:178:U178-04 | 维持技术待证 | 维持技术待证 | 244 / 334 | 53 | OD178 L570–602 |
| MyOS2:179:U179-01 | 维持技术待证 | 维持技术待证 | 245 / 335 | 54 | OD179 L733–773 |
| MyOS2:179:U179-02 | 维持技术待证 | 维持技术待证 | 246 / 336 | 55 | OD179 L774–814 |
| MyOS2:180:U180-01 | 维持技术待证 | 维持技术待证 | 247 / 337 | 56 | OD180 L507–545 |
| MyOS2:180:U180-02 | 维持技术待证 | 维持技术待证 | 248 / 338 | 57 | OD180 L546–568 |
| MyOS2:181:U181-01 | 维持技术待证 | 维持技术待证 | 249 / 339 | 58 | OD181 L799–853 |
| MyOS2:181:U181-02 | 维持技术待证 | 维持技术待证 | 250 / 340 | 59 | OD181 L854–904 |
| MyOS2:182:U182-01 | 维持技术待证 | 维持技术待证 | 251 / 341 | 60 | OD182 L777–793 |
| MyOS2:182:U182-02 | 维持技术待证 | 维持技术待证 | 252 / 342 | 61 | OD182 L794–809 |
| MyOS2:183:U183-01 | 维持技术待证 | 维持技术待证 | 253 / 343 | 62 | OD183 L736–754 |
| MyOS2:183:U183-02 | 维持技术待证 | 维持技术待证 | 254 / 344 | 63 | OD183 L755–770 |
| MyOS2:184:U184-01 | 维持技术待证 | 维持技术待证 | 255 / 345 | 64 | OD184 L1088–1098 |
| MyOS2:184:U184-02 | 维持技术待证 | 维持技术待证 | 256 / 346 | 65 | OD184 L1099–1109 |
| MyOS2:184:U184-03 | 维持技术待证 | 维持技术待证 | 257 / 347 | 66 | OD184 L1110–1120 |
| MyOS2:185:U185-01 | 维持技术待证 | 维持技术待证 | 258 / 348 | 67 | OD185 L1869–1892 |
| MyOS2:185:U185-02 | 维持技术待证 | 维持技术待证 | 259 / 349 | 68 | OD185 L1893–1908 |
| MyOS2:186:U186-01 | 维持技术待证 | 维持技术待证 | 260 / 350 | 69 | OD186 L3733–3748 |
| MyOS2:186:U186-02 | 维持技术待证 | 维持技术待证 | 261 / 351 | 70 | OD186 L3749–3764 |
| MyOS2:186:U186-03 | 维持技术待证 | 维持技术待证 | 262 / 352 | 71 | OD186 L3765–3781 |
| MyOS2:187:U187-01 | 维持技术待证 | 维持技术待证 | 263 / 353 | 72 | OD187 L908–923 |
| MyOS2:187:U187-02 | 维持技术待证 | 维持技术待证 | 264 / 354 | 73 | OD187 L924–939 |
| MyOS2:188:U188-01 | 维持技术待证 | 维持技术待证 | 265 / 355 | 74 | OD188 L930–940 |
| MyOS2:188:U188-02 | 维持技术待证 | 维持技术待证 | 266 / 356 | 75 | OD188 L941–951 |
| MyOS2:189:U189-01 | 维持技术待证 | 维持技术待证 | 267 / 357 | 76 | OD189 L2126–2160 |
| MyOS2:189:U189-02 | 维持技术待证 | 维持技术待证 | 268 / 358 | 77 | OD189 L2161–2189 |
| MyOS2:190:U190-01 | 维持技术待证 | 维持技术待证 | 269 / 359 | 78 | OD190 L913–928 |
| MyOS2:190:U190-02 | 维持技术待证 | 维持技术待证 | 270 / 360 | 79 | OD190 L929–943 |
| MyOS2:191:U191-01 | 维持技术待证 | 维持技术待证 | 271 / 361 | 80 | OD191 L1920–1936 |
| MyOS2:191:U191-02 | 维持技术待证 | 维持技术待证 | 272 / 362 | 81 | OD191 L1937–1951 |
| MyOS2:192:U192-01 | 维持技术待证 | 维持技术待证 | 273 / 363 | 82 | OD192 L3353–3399 |
| MyOS2:192:U192-02 | 维持技术待证 | 维持技术待证 | 274 / 364 | 83 | OD192 L3400–3434 |
| MyOS2:193:U193-01 | 维持技术待证 | 维持技术待证 | 275 / 365 | 84 | OD193 L266 |
| MyOS2:194:U194-01 | 维持技术待证 | 维持技术待证 | 276 / 366 | 85 | OD194 L315 |
| MyOS2:195:U195-01 | 维持技术待证 | 维持技术待证 | 277 / 367 | 86 | OD195 L233 |
| MyOS2:196:U196-01 | 维持技术待证 | 维持技术待证 | 278 / 368 | 87 | OD196 L175 |
| MyOS2:197:U197-01 | 维持技术待证 | 维持技术待证 | 279 / 369 | 88 | OD197 L252 |
| MyOS2:198:U198-01 | 维持技术待证 | 维持技术待证 | 280 / 370 | 89 | OD198 L418 |
| MyOS2:199:U199-01 | 维持技术待证 | 维持技术待证 | 281 / 371 | 90 | OD199 L170 |
| MyOS2:200:U200-01 | 维持技术待证 | 维持技术待证 | 282 / 372 | 91 | OD200 L166 |
| MyOS2:201:U201-01 | 维持技术待证 | 维持技术待证 | 283 / 373 | 92 | OD201 L174 |
| MyOS2:202:U202-01 | 维持技术待证 | 维持技术待证 | 284 / 374 | 93 | OD202 L148 |
| MyOS2:203:U203-01 | 维持技术待证 | 维持技术待证 | 285 / 375 | 94 | OD203 L152 |
| MyOS2:204:U204-01 | 维持技术待证 | 维持技术待证 | 286 / 376 | 95 | OD204 L158 |
| MyOS2:205:U205-01 | 维持技术待证 | 维持技术待证 | 287 / 377 | 96 | OD205 L167 |
| MyOS2:206:U206-01 | 维持技术待证 | 维持技术待证 | 288 / 378 | 97 | OD206 L683 |
| MyOS2:207:U207-01 | 维持技术待证 | 维持技术待证 | 289 / 379 | 98 | OD207 L1209–1328 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-01 | 维持已闭 | 维持已闭 | 290 / 380 | 36 | — |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-02 | 维持已闭 | 维持已闭 | 291 / 381 | 36 | — |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-03 | 维持已闭 | 维持已闭 | 292 / 382 | 36 | — |
| MyOS2:208:U208-01 | 维持技术待证 | 维持技术待证 | 293 / 383 | 99 | OD208 L5841 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-01 | 维持已闭 | 维持已闭 | 294 / 384 | 36 | — |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-02 | 维持已闭 | 维持已闭 | 295 / 385 | 36 | — |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-03 | 维持已闭 | 维持已闭 | 296 / 386 | 36 | — |
| MyOS2:209:U209-01 | 维持技术待证 | 维持技术待证 | 297 / 387 | 100 | OD209 L1210 |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-01 | 维持已闭 | 维持已闭 | 298 / 388 | 36 | — |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-02 | 维持已闭 | 维持已闭 | 299 / 389 | 36 | — |
| MyOS2:210:U210-01 | 维持技术待证 | 维持技术待证 | 300 / 390 | 101 | OD210 L187 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-01 | 维持已闭 | 维持已闭 | 301 / 391 | 36 | — |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-02 | 维持已闭 | 维持已闭 | 302 / 392 | 36 | — |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-03 | 维持已闭 | 维持已闭 | 303 / 393 | 36 | — |
| MyOS2:211:U211-01 | 维持技术待证 | 维持技术待证 | 304 / 394 | 102 | OD211 L201 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-01 | 维持已闭 | 维持已闭 | 305 / 395 | 36 | — |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-02 | 维持已闭 | 维持已闭 | 306 / 396 | 36 | — |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-03 | 维持已闭 | 维持已闭 | 307 / 397 | 36 | — |
| MyOS2:212:U212-01 | 维持技术待证 | 维持技术待证 | 308 / 398 | 103 | OD212 L505 |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-01 | 维持已闭 | 维持已闭 | 309 / 399 | 36 | — |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-02 | 维持已闭 | 维持已闭 | 310 / 400 | 36 | — |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-03 | 维持已闭 | 维持已闭 | 311 / 401 | 36 | — |
| MyOS2:213:U213-01 | 维持技术待证 | 维持技术待证 | 312 / 402 | 104 | OD213 L1976 |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-01 | 维持已闭 | 维持已闭 | 313 / 403 | 36 | — |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-02 | 维持已闭 | 维持已闭 | 314 / 404 | 36 | — |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-03 | 维持已闭 | 维持已闭 | 315 / 405 | 36 | — |
| MyOS2:214:U214-01 | 维持技术待证 | 维持技术待证 | 316 / 406 | 105 | OD214 L3200 |
| CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-01 | 维持已闭 | 维持已闭 | 317 / 407 | 36 | — |
| CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-02 | 维持已闭 | 维持已闭 | 318 / 408 | 36 | — |
| MyOS2:215:U215-01 | 维持技术待证 | 维持技术待证 | 319 / 409 | 106 | D215 L4917 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-01 | 维持已闭 | 维持已闭 | 320 / 410 | 36 | — |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-02 | 维持已闭 | 维持已闭 | 321 / 411 | 36 | — |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-03 | 维持已闭 | 维持已闭 | 322 / 412 | 36 | — |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-04 | 维持已闭 | 维持已闭 | 323 / 413 | 36 | — |
| MyOS2:216:U216-01 | 维持技术待证 | 维持技术待证 | 324 / 414 | 107 | D216 L3735 |
| CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-01 | 维持已闭 | 维持已闭 | 325 / 415 | 36 | — |
| CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-02 | 维持已闭 | 维持已闭 | 326 / 416 | 36 | — |
| MyOS2:217:U217-01 | 维持技术待证 | 维持技术待证 | 327 / 417 | 108 | D217 L117 |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-01 | 维持已闭 | 维持已闭 | 328 / 418 | 36 | — |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-02 | 维持已闭 | 维持已闭 | 329 / 419 | 36 | — |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-03 | 维持已闭 | 维持已闭 | 330 / 420 | 36 | — |
| MyOS2:218:U218-01 | 维持技术待证 | 维持技术待证 | 331 / 421 | 109 | D218 L461 |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-01 | 维持已闭 | 本次签闭 | 332 / 422 | 36 | — |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-02 | 维持已闭 | 本次签闭 | 333 / 423 | 36 | — |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-03 | 维持已闭 | 本次签闭 | 334 / 424 | 36 | — |
| MyOS2:219:U219-01 | 维持技术待证 | 本批新增技术待证 | 335 / 425 | 110 | D219 L469 |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-01 | 本次签闭 | 本批新增开放文档 | 336 / 426 | 39；本审判闭 | — |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-02 | 本次签闭 | 本批新增开放文档 | 337 / 427 | 39；本审判闭 | — |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-03 | 本次签闭 | 本批新增开放文档 | 338 / 428 | 39；本审判闭 | — |
| MyOS2:220:U220-01 | 本批新增技术待证 | 作者本批首登 | — | 118 | D220 L118 |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-01 | 本批新增开放文档 | 本席首开 | — | 本审原笔 | — |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-02 | 本批新增开放文档 | 本席首开 | — | 本审原笔 | — |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-03 | 本批新增开放文档 | 本席首开 | — | 本审原笔 | — |

## 本席用量和停点

本席原生样本零起号 429，UTC 2026-12-20T04:52:56.566Z。本机累计输入 5936759（其中缓存 5595160），输出 31572（含推理 6067），合计 5968331。该样本前观测到的最大一次输入 245905，原生报告上下文窗 258400。账户实收、跨席去重与真实驻留峰值未测。作者 M L49 的本人样本为另一笔，输入 8439358（含缓存 8148058）、输出 46361、合计 8485719。

本件只提交独审原件、本人自检和交回单。由 X16 核收、决定采纳，并按原令办理 221 合同的设计、真实发表与回读。220 裁定和 221 合同发表且回读、相关席位收尾后才达五批 5/5 与 X16 20/20 停点，221 执行保持 HOLD_UNTIL_OWNER_RESUMES。

独审签署　MYOS2-LEAD-002-CODEX-REVIEW-220　01a291be-2b85-7f01-a924-69858d19dd32　gpt-6.2-astra / max　UNATTESTED　2026-12-20T12:56:28+08:00。
