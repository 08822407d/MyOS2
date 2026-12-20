---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
record_type: adopted_independent_review
produced_by: MYOS2-A-X17
evidence_class: 固定发表回读、独审原件与设计交接
status: final
publication_assignment: MYOS2-A-X17（流程核验、采纳和发表）
model_per_owner: gpt-6.3-astra / ultra
backend_attestation: UNATTESTED
date: '2026-12-20'
date_timezone: Asia/Shanghai
base_snapshot: time @ a039d9803ade（短12）
source_pin_short12: a039d9803ade
phase: 2
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/291-kernel-folio-extent-geometry-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/kernel-folio-extent-geometry.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/kernel-folio-extent-geometry-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/evidence.md
open_questions:
- R221-01 在两张固定图中逐案重开 H1 第四个 operation，分列 PG_head 与 flags 地址的源表达式、两原型的 long 与 const
  volatile unsigned long * 形参、两 bool 返回、条件表达式的 int 和 folio_test_head 的 bool。同步核六份
  D/E 样本的旧位置、数值和实际取用数。
- R221-02 以 D221 L302、L303 和 M221 L33、L100 的原字节分别核首登 .793、署时 .742 及后到的实物回读，保留 51 毫秒逆序。给出可以证明含首登成品的实际较晚凭据、身份、摘要及所证时点。
- 71 项技术待证按各自首登门重开。U221-01 需 Owner 另授指定构建及非敏感观测，由另一具名实例核同一稳定物理段的首槽、字段、组内页、相邻首槽和次序。
followup_id: CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221
role_instances:
  coordinator:
    task_id: 01a291e4-a608-7b33-b178-45ff34624829
    canonical: MYOS2-A-X17
    client_model: gpt-6.3-astra
    client_effort: ultra
    backend_attestation: UNATTESTED
  author:
    task_id: 01a29312-a14a-72e3-9ca0-8627791b6056
    canonical: MYOS2-LEAD-002-CODEX-EXEC-81
    client_model: gpt-6.2-sol
    client_effort: max
    backend_attestation: UNATTESTED
  review:
    task_id: 01a29326-03e4-7ec2-8229-83337870442e
    canonical: MYOS2-LEAD-002-CODEX-REVIEW-221
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
  design:
    task_id: 01a29333-1b74-7cf3-a25e-482693c903e2
    canonical: MYOS2-LEAD-002-CODEX-DESIGN-222
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
author: MYOS2-LEAD-002-CODEX-EXEC-81
independent_review_by: MYOS2-LEAD-002-CODEX-REVIEW-221
successor_design_by: MYOS2-LEAD-002-CODEX-DESIGN-222
published_by: MYOS2-A-X17
reviewed_exec_short12: 9810123f7254
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
author_P6: 6/6/0
independent_recheck_P6: 6/6/0
independent_report_sha256_short12: 6f5976eb51bf
designed_contract_sha256_short12: 2cc0622c606f
D00:
- R221-01
- R221-02
closed_items:
- R220-01
- R220-02
- R220-03
actual_exec_G04: PASS
lead_G04_at_publication: PENDING_POST_PUBLICATION
full_local_P9: NOT_RUN
---

# 第221批独立技术裁定与主线采纳

第 221 批普通 folio 的页阶、容量、组内页、相邻物理 folio 与同对象 slab 的有界值通过。每图八案 64/55/9/55，每图 F01、F04、F05 合计 24/20/4/20。六处体内引文复证 6/6/0。签闭 R220-01、R220-02、R220-03。正式文档退回两项，R221-01 为 H1 内层位测试的参数和条件表达式类型，R221-02 为 U221 首登与成品署时相差 51 毫秒。审后 109 闭、2 开、71 技术待证，共 182 项。

具名独审原件供 MYOS2-A-X17 核稿采纳。

MYOS2-LEAD-002-CODEX-EXEC-81 已完成本人 G04 并 STOP_WRITING。[唯一作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7885551075)

技术裁定原文由 MYOS2-LEAD-002-CODEX-REVIEW-221 提交。MYOS2-A-X17 核验版本、署名及范围后采纳。MYOS2-LEAD-002-CODEX-DESIGN-222 提交[后继合同](../292-kernel-pci-function-coordinates-contract.md)。

以下为独审原件，SHA-256 短12 为 `6f5976eb51bf`。

---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221
record_type: signed_independent_review
evidence_class: bounded_source_and_frozen_artifact_readback
batch: 221
produced_by: MYOS2-LEAD-002-CODEX-REVIEW-221
reviewed_by: MYOS2-LEAD-002-CODEX-REVIEW-221
reviewer_task_id: 01a29326-03e4-7ec2-8229-83337870442e
model_per_owner: gpt-6.2-astra / max
backend_attestation: UNATTESTED
subscription: existing_only
date: '2026-12-20T19:23:54.406+08:00'
date_timezone: Asia/Shanghai
base_snapshot: refs/remotes/origin/time @ a039d9803ade
reviewed_exec: 9810123f7254
exec_parent: b66fb134d84a
released_lead: 0de5284423b3
phase: 2
status: final
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
D00:
- R221-01
- R221-02
closed_items:
- R220-01
- R220-02
- R220-03
author_P6: 6/6/0
recheck_P6: 6/6/0
P1: 0
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
inputs_read:
- agent-workspace/README.md
- agent-workspace/conventions.md
- agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
- agent-workspace/lead/MYOS2-LEAD-002/107-user-allocator-entry-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md
- agent-workspace/lead/MYOS2-LEAD-002/111-user-page-allocator-lifecycle-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md
- agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md
- agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md
- agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md
- agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md
- agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md
- agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md
- agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md
- agent-workspace/lead/MYOS2-LEAD-002/271-kernel-count-page-orders-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md
- agent-workspace/lead/MYOS2-LEAD-002/290-kernel-nice-priority-scales-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/291-kernel-folio-extent-geometry-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md
- agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-20-nice-priority-scales220-reviewed-folio-extent-geometry221.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-NICE-PRIORITY-SCALES-220-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-UID-GID-PROJECTIONS-219-review.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-cache-settings-199/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bit-rotation-sign-extension-178/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-count-page-orders-201/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-device-number-fields-181/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-mode-attrs-218/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/kernel-folio-extent-geometry-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/kernel-folio-extent-geometry.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fs-type-registry-206/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-integer-rounding-177/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/kernel-nice-priority-scales-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/kernel-nice-priority-scales.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-allocator-entry-75/allocator-entry.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-page-allocator-lifecycle-77/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-slab-object-lifecycle-76/evidence.md
- agent-workspace/tasks/00-gpt-task-protocol-v2.md
- mykernel/arch/x86_64/insns/bitops_arch.h
- mykernel/arch/x86_64/mm/page/page_const_arch.h
- mykernel/debug/panic.c
- mykernel/include/linux/compiler/myos_debug_option.h
- mykernel/include/linux/kernel/types.h
- mykernel/include/uapi/linux/const.h
- mykernel/kactive/workqueue/workqueue.c
- mykernel/mm/highmem/highmem_macro.h
- mykernel/mm/kmalloc/slub.c
- mykernel/mm/kmalloc/slub.h
- mykernel/mm/kmalloc/slub_macro.h
- mykernel/mm/page_alloc/buddy.c
- mykernel/mm/page_alloc/buddy.h
- mykernel/mm/page_alloc/buddy_types.h
- mykernel/mm/page_alloc/page-flags.h
- mykernel/mm/page_alloc/page-flags_const.h
- mykernel/mm/page_alloc/page-flags_macro.h
- mykernel/mm/page_alloc/page_alloc_api.h
- mykernel/scripts/options_flags.cmake
---

# 第 221 批独立复核 · 普通 folio 的页阶、容量与相邻页

第 221 批普通 folio 的页阶、容量、组内页、相邻物理 folio 与同对象 slab 的有界值通过。每图八案 64/55/9/55，每图 F01、F04、F05 合计 24/20/4/20。六处体内引文复证 6/6/0。签闭 R220-01、R220-02、R220-03。正式文档退回两项，R221-01 为 H1 内层位测试的参数和条件表达式类型，R221-02 为 U221 首登与成品署时相差 51 毫秒。审后 109 闭、2 开、71 技术待证，共 182 项。

技术结论为 **PASS_BOUNDED_SOURCE_MODEL**，正式结论为 **RETURN_DOCUMENTATION**。判断限于合同给定的 x86_64 普通 C 整数、有效页数组和稳定持有条件。D00-220 三项已分别签闭。D00-221 为 R221-01、R221-02。[C291 L427–431](https://github.com/08822407d/MyOS2/blob/0de5284423b3/agent-workspace/lead/MYOS2-LEAD-002/291-kernel-folio-extent-geometry-contract.md#L427-L431) [C291 L448–465](https://github.com/08822407d/MyOS2/blob/0de5284423b3/agent-workspace/lead/MYOS2-LEAD-002/291-kernel-folio-extent-geometry-contract.md#L448-L465) [C291 L518–524](https://github.com/08822407d/MyOS2/blob/0de5284423b3/agent-workspace/lead/MYOS2-LEAD-002/291-kernel-folio-extent-geometry-contract.md#L518-L524)

## 人员、原令与受审对象

本人 MYOS2-LEAD-002-CODEX-REVIEW-221，原生实例 01a29326-03e4-7ec2-8229-83337870442e，客户端 gpt-6.2-astra / max，后台 UNATTESTED。作者 MYOS2-LEAD-002-CODEX-EXEC-81，原生实例 01a29312-a14a-72e3-9ca0-8627791b6056，gpt-6.2-sol / max。291 号合同由 MYOS2-LEAD-002-CODEX-DESIGN-221（01a291cf-dfaf-78e0-9222-d140969b6d69）设计。MYOS2-A-X17（01a291e4-a608-7b33-b178-45ff34624829，gpt-6.3-astra / ultra）唯一协调和发表。本人绑定派单与状态同一实例，作者停笔后进入独审。采用现有订阅。

旧检查点记载当时的 221 五批暂停。Owner 在新端原生轮 01a29243-74e3-7e83-8d01-99d330fcbf12 恢复 221–230，按两个五批窗口办理。正式资料同取 lead@0de5284423b3。本人 28 项、13 段均在原处完整接收并确认，末段返回零起 104，确认回读零起 109，读账指纹 1032890df7bb。合同 532 行的原生完整返回为 134、139、144，220 裁定 557 行为 151、156，检查点 184 行为 193。裁定内含前任独审原件。[C291 L518–520](https://github.com/08822407d/MyOS2/blob/0de5284423b3/agent-workspace/lead/MYOS2-LEAD-002/291-kernel-folio-extent-geometry-contract.md#L518-L520) [AD220 L82–91](https://github.com/08822407d/MyOS2/blob/0de5284423b3/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-NICE-PRIORITY-SCALES-220-review.md#L82-L91) [K220 L84–105](https://github.com/08822407d/MyOS2/blob/0de5284423b3/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-20-nice-priority-scales220-reviewed-folio-extent-geometry221.md#L84-L105)

作者 28 项末段/确认为零起 99/104，同次实际发表的合同全文返回 113、121、126，裁定全文 131、136、141，检查点 146。逐笔校验了原始记录指纹和原文。首次 G00 在此后单独调用 150、返回 175，上海 18:51:57。220 的旧暂停及 217 当时的时序在各自原笔留存。[M L45–49](https://github.com/08822407d/MyOS2/blob/9810123f7254/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/MANIFEST.md#L45-L49) [M L74–80](https://github.com/08822407d/MyOS2/blob/9810123f7254/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/MANIFEST.md#L74-L80) [C291 L518–520](https://github.com/08822407d/MyOS2/blob/0de5284423b3/agent-workspace/lead/MYOS2-LEAD-002/291-kernel-folio-extent-geometry-contract.md#L518-L520)

X17 在上海 19:09:11 完成执行发表 G04，作者本人另取的 G04 为 19:10:12，凭据 8e6903e509d1。19:10:49.798 的原回执具名 STOP_WRITING。原冻结时的 PENDING 与这些后到回执均可复核。exec@9810123f7254 的唯一父 b66fb134d84a。旧执行树 2650 个非树项的路径、模式、Blob 全同，新增的六件使总数到 2656。本人逐件比对固定提交、封存原件和发表留存的活动 Contents、固定 Contents、API Blob，18 份 Base64 解码均相等。[M L76–80](https://github.com/08822407d/MyOS2/blob/9810123f7254/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/MANIFEST.md#L76-L80) [作者唯一回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7885551075)

| 件 | 固定成果 | 字节 / LF / TAB | Git Blob 短12 | SHA-256 短12 | 来源数 / 物理窗数 |
| --- | --- | --- | --- | --- | --- |
| M | [MANIFEST.md](https://github.com/08822407d/MyOS2/blob/9810123f7254/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/MANIFEST.md) | 45342 / 100 / 0 | e8f8b9e1a26f | cc48aae851f8 | 55 / 67 |
| T | [kernel-folio-extent-geometry.md](https://github.com/08822407d/MyOS2/blob/9810123f7254/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/kernel-folio-extent-geometry.md) | 45057 / 112 / 0 | cf33d4b4e53d | a16e2417f244 | 23 / 131 |
| A | [facts-and-boundaries.yaml](https://github.com/08822407d/MyOS2/blob/9810123f7254/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/facts-and-boundaries.yaml) | 125287 / 119 / 0 | 5f08177a3a33 | e0b02116baaf | 15 / 99 |
| B | [kernel-folio-extent-geometry-paths.dot](https://github.com/08822407d/MyOS2/blob/9810123f7254/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/kernel-folio-extent-geometry-paths.dot) | 143830 / 144 / 0 | 3c87759a4c1f | 58c2f45e2faa | 15 / 99 |
| D | [deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/9810123f7254/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/deferred-findings.yaml) | 563231 / 303 / 0 | 1e92fd7efea2 | d35909090da6 | 59 / 478 |
| E | [evidence.md](https://github.com/08822407d/MyOS2/blob/9810123f7254/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/evidence.md) | 160517 / 245 / 32 | 501b03d2de16 | 76279175b641 | 28 / 206 |

六件共 1083264 B。逐件重开来源版本、路径、Blob、物理行和每个声明窗的原始字节、LF、TAB 与 SHA-256 短12。实际层次的类型差异见 R221-01，原时间字段另见 R221-02。

## 两路求值与可复开的源码

夹具给定不少于 64 个 page_s 描述符，mem_map 指向首元素，j、n 是槽位与相对页索引。每页 4096 B，数组内指针用符号槽位表示。数据字节坐标为 PFN×4096。每案的下个首槽属于相邻且稳定的物理 folio。上层持有引用或锁。[C291 L427](https://github.com/08822407d/MyOS2/blob/0de5284423b3/agent-workspace/lead/MYOS2-LEAD-002/291-kernel-folio-extent-geometry-contract.md#L427) [BT L205–211](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/mm/page_alloc/buddy_types.h#L205-L211) [MM L12](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/mm/page_alloc/page_alloc_api.h#L12) [BH L269–287](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/mm/page_alloc/buddy.h#L269-L287)

BC 先置 PG_head，按 i=1 到 N−1 准备尾页，再准备头。BH 检查正阶和首位后，把旧 _flags_1 的高位 U 与 k 合并，并把 1U << k 存入 uint 页数。首槽 flags 为 ulong，第二槽 _flags_1 为 ulong，_folio_nr_pages 为 uint。小页只预设 PG_head 为零。普通 C 下 _AC(1,UL) 形成 1UL，PAGE_SIZE 是 1UL << 12。[BC L57–67](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/mm/page_alloc/buddy.c#L57-L67) [PF L399–403](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/mm/page_alloc/page-flags.h#L399-L403) [BH L356–365](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/mm/page_alloc/buddy.h#L356-L365) [BT L213–218](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/mm/page_alloc/buddy_types.h#L213-L218) [BT L238–255](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/mm/page_alloc/buddy_types.h#L238-L255) [PC L9–10](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/mm/page/page_const_arch.h#L9-L10) [UC L16–22](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/linux/const.h#L16-L22)

图 A 从准备字段与函数分支计算，图 B 从合同夹具枚举独立的连续 PFN 集，用集合右端求下一首槽。上表两图分别以自己的物理字节重开。下表并列两路相同的终值。小页没有第二槽取值，无 slab 的案没有 H8 取值。[C291 L435–446](https://github.com/08822407d/MyOS2/blob/0de5284423b3/agent-workspace/lead/MYOS2-LEAD-002/291-kernel-folio-extent-geometry-contract.md#L435-L446) [A L37–44](https://github.com/08822407d/MyOS2/blob/9810123f7254/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/facts-and-boundaries.yaml#L37-L44) [B L55–62](https://github.com/08822407d/MyOS2/blob/9810123f7254/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/kernel-folio-extent-geometry-paths.dot#L55-L62) [T L74–83](https://github.com/08822407d/MyOS2/blob/9810123f7254/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/kernel-folio-extent-geometry.md#L74-L83)

| 案 | j / n | 阶 / 页 / 指数 | 容量 B | PFN 区间 | 数据字节区间 | 组内槽 / 相对 B | 下一槽 / 相对 B | slab 阶 / B |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| F01 | 32 / 0 | 0 / 1 / 12 | 4096 | [32, 33) | [131072, 135168) | 32 / 0 | 33 / 4096 | 未取 |
| F02 | 32 / 0 | 1 / 2 / 13 | 8192 | [32, 34) | [131072, 139264) | 32 / 0 | 34 / 8192 | 未取 |
| F03 | 32 / 1 | 1 / 2 / 13 | 8192 | [32, 34) | [131072, 139264) | 33 / 4096 | 34 / 8192 | 未取 |
| F04 | 32 / 3 | 2 / 4 / 14 | 16384 | [32, 36) | [131072, 147456) | 35 / 12288 | 36 / 16384 | 未取 |
| F05 | 32 / 3 | 2 / 4 / 14 | 16384 | [32, 36) | [131072, 147456) | 35 / 12288 | 36 / 16384 | 2 / 16384 |
| F06 | 40 / 3 | 2 / 4 / 14 | 16384 | [40, 44) | [163840, 180224) | 43 / 12288 | 44 / 16384 | 2 / 16384 |
| F07 | 40 / 3 | 3 / 8 / 15 | 32768 | [40, 48) | [163840, 196608) | 43 / 12288 | 48 / 32768 | 3 / 32768 |
| F08 | 48 / 0 | 0 / 1 / 12 | 4096 | [48, 49) | [196608, 200704) | 48 / 0 | 49 / 4096 | 未取 |

每个候选投影取用一次。下表的端点依据 A 的结构和 B 的真箭头分别还原。B 在每条箭头后各有八条独立案例属性。

| 键 | 有向端点 | 每图取用数 | 实参与终点 | 固定来源 |
| --- | --- | --- | --- | --- |
| H1 | head_flags → large | 8 | slot 0 的 PG_head=6。folio_flags 返回首槽 flags 地址，两个可见位测试都给同一位的 0/1，folio_test_head 返回 bool。内层类型见 R221-01。 | [PFM L250](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/mm/page_alloc/page-flags_macro.h#L250) [PF L141–147](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/mm/page_alloc/page-flags.h#L141-L147) [PF L375–382](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/mm/page_alloc/page-flags.h#L375-L382) [PFC L90–97](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/mm/page_alloc/page-flags_const.h#L90-L97) |
| H2 | slot1_flags → masked_order | 6 | 正阶从 ulong 字读取低八位。0xff 为 int，经通常算术转换后按 ulong 取掩码，folio_order 返回 uint k。 | [BT L244](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/mm/page_alloc/buddy_types.h#L244) [BH L142–148](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/mm/page_alloc/buddy.h#L142-L148) |
| H3 | slot1_count → stored_nr | 6 | 正阶从 uint 字段取 N，folio_nr_pages 转为 long 返回。 | [BT L251](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/mm/page_alloc/buddy_types.h#L251) [BH L248–254](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/mm/page_alloc/buddy.h#L248-L254) |
| H4 | branch_fields → order_nr | 8 | 小页直接返回 uint 0 和 long 1。正阶分别取 H2 和 H3 的两个字段。 | [BH L145–147](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/mm/page_alloc/buddy.h#L145-L147) [BH L251–253](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/mm/page_alloc/buddy.h#L251-L253) |
| H5 | order_page → shift_size | 8 | folio_shift 的 12 与 uint 阶相加得 uint 指数。folio_size 以 ulong PAGE_SIZE 左移 k，经 size_t 返回字节。 | [BH L300–304](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/mm/page_alloc/buddy.h#L300-L304) [BH L313–317](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/mm/page_alloc/buddy.h#L313-L317) [PC L9–10](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/mm/page/page_const_arch.h#L9-L10) |
| H6 | head_n → inside_page | 8 | folio_page 把 &folio->page 与 long n 交给 nth_page。指针差显式转 ulong，加 n 得 ulong j+n，pfn_to_page 回到 page_s *。相对数据位置 n×4096。 | [PFM L33–37](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/mm/page_alloc/page-flags_macro.h#L33-L37) [HM L11–13](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/mm/highmem/highmem_macro.h#L11-L13) [MM L12](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/mm/page_alloc/page_alloc_api.h#L12) |
| H7 | head_count → next_folio | 8 | folio_nr_pages 返回 long N；folio_page 的 n 为 N，结果为 j+N 的 page_s *。folio_next 显式转成 folio_s *。相对数据位置 N×4096。 | [BH L248–254](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/mm/page_alloc/buddy.h#L248-L254) [BH L273–286](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/mm/page_alloc/buddy.h#L273-L286) [PFM L37](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/mm/page_alloc/page-flags_macro.h#L37) [HM L11–13](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/mm/highmem/highmem_macro.h#L11-L13) |
| H8 | const_slab → slab_order_size | 3 | _Generic 从 const slab_s * 得 const folio_s *。显式转 folio_s * 后，folio_order 的 uint 阶经 slab_order 返回 int。slab_size 左移 PAGE_SIZE 并返回 size_t。 | [SM L30–33](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/mm/kmalloc/slub_macro.h#L30-L33) [SH L51–60](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/mm/kmalloc/slub.h#L51-L60) [BH L142–148](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/mm/page_alloc/buddy.h#L142-L148) |

定义体的文本条件各为 defined(BUDDY_DEFINATION) || !(DEBUG)、defined(SLUB_DEFINATION) || !(DEBUG)。BC 和 SLABC 分别先设本单元定义再包含对应头。DEBUG 未定义时，extern 门关，普通体及位测试前缀分别为 static inline 与 static __always_inline。DEBUG 定义为 0 时声明和体均开，两个前缀为空。DEBUG 定义为 1 时声明开，体须本单元定义才开，前缀仍为空。实际构建选择留给 U221-01。[BH L11](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/mm/page_alloc/buddy.h#L11) [BH L76](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/mm/page_alloc/buddy.h#L76) [PF L16](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/mm/page_alloc/page-flags.h#L16) [PF L121](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/mm/page_alloc/page-flags.h#L121) [SH L11](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/mm/kmalloc/slub.h#L11) [SH L41](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/mm/kmalloc/slub.h#L41) [BC L1–3](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/mm/page_alloc/buddy.c#L1-L3) [SLABC L1–2](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/mm/kmalloc/slub.c#L1-L2) [DBG L6–16](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/compiler/myos_debug_option.h#L6-L16)

F02→F03 只改 n，H6 从 32 到 33，H7 均到 34。F04→F05 加入同一对象的 slab 视图，H8 才取 2 与 16384 B。F05→F06 起点平移 8 页，两端点同步平移。F06→F07 加阶，H6 仍是 43，H7 从 44 到 48，容量加倍。每案均满足容量等于页数×4096，也等于 2 的指数次方。独立连续段控制以 32、36、38 起步，步长 4、2、1 页，到达 36、38、39。并集 [32,39)，数据区间 [131072,159744)，累计 28672 B。控制单列。[C291 L463–465](https://github.com/08822407d/MyOS2/blob/0de5284423b3/agent-workspace/lead/MYOS2-LEAD-002/291-kernel-folio-extent-geometry-contract.md#L463-L465) [A L118–119](https://github.com/08822407d/MyOS2/blob/9810123f7254/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/facts-and-boundaries.yaml#L118-L119) [B L143](https://github.com/08822407d/MyOS2/blob/9810123f7254/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/kernel-folio-extent-geometry-paths.dot#L143) [T L85–102](https://github.com/08822407d/MyOS2/blob/9810123f7254/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/kernel-folio-extent-geometry.md#L85-L102)

两图逐案从实取布尔与整型次数分别相加。F01、F08 各 8/5/3/5，F02、F03、F04 各 8/7/1/7，F05、F06、F07 各 8/8/0/8。两图每图全组 64/55/9/55，每图三案 24/20/4/20。外层次序为格数、取用格、未取格、取用次数。M、T、D、E 的相应汇总与各自原图一致。

| 图 / 案 | 案摘要行 | H1 至 H8 属性物理行 | D221 行 | E221 JSON 行 | 四数 |
| --- | --- | --- | --- | --- | --- |
| A / F01 | 37 | 47, 48, 49, 50, 51, 52, 53, 54 | 296 | 103–113 | 8/5/3/5 |
| A / F04 | 40 | 74, 75, 76, 77, 78, 79, 80, 81 | 297 | 121–131 | 8/7/1/7 |
| A / F05 | 41 | 83, 84, 85, 86, 87, 88, 89, 90 | 298 | 139–149 | 8/8/0/8 |
| B / F01 | 55 | 64, 74, 84, 94, 104, 114, 124, 134 | 299 | 157–167 | 8/5/3/5 |
| B / F04 | 58 | 67, 77, 87, 97, 107, 117, 127, 137 | 300 | 175–185 | 8/7/1/7 |
| B / F05 | 59 | 68, 78, 88, 98, 108, 118, 128, 138 | 301 | 193–203 | 8/8/0/8 |

A 的键为 /cases/Fxx 与 /projections/Fxx/Hx。B 的案摘要为 Fxx.case_data，按 Hx.Fxx 取属性。H1–H8 真箭头物理行分别为 63、73、83、93、103、113、123、133。六份 D 见证和 E 的六块 JSON 全字段逐个与各自原格、实参/返回、条件、次数、实际端点、属性行等值。[A L36–54](https://github.com/08822407d/MyOS2/blob/9810123f7254/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/facts-and-boundaries.yaml#L36-L54) [B L63–71](https://github.com/08822407d/MyOS2/blob/9810123f7254/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/kernel-folio-extent-geometry-paths.dot#L63-L71) [D L295–302](https://github.com/08822407d/MyOS2/blob/9810123f7254/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/deferred-findings.yaml#L295-L302) [E L98–114](https://github.com/08822407d/MyOS2/blob/9810123f7254/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/evidence.md#L98-L114) [E L188–204](https://github.com/08822407d/MyOS2/blob/9810123f7254/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/evidence.md#L188-L204)

## 引文、分支和发表凭据

从 E 中实际代码块取字节，与符号定义体内的固定源码连同 LF、TAB 比较。每处独立复证，无降级。M/T/A/B/D/E 的正式引文分别为 0/0/0/0/0/6，作者与本席 P6 均为 6/6/0。M 的开工自检引句逐字等于 CONV L6。[M L34](https://github.com/08822407d/MyOS2/blob/9810123f7254/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/MANIFEST.md#L34) [E L40–87](https://github.com/08822407d/MyOS2/blob/9810123f7254/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/evidence.md#L40-L87) [C291 L505–516](https://github.com/08822407d/MyOS2/blob/0de5284423b3/agent-workspace/lead/MYOS2-LEAD-002/291-kernel-folio-extent-geometry-contract.md#L505-L516)

| 符号 | 原行 | E 内行 | 字节 / LF / TAB | SHA-256 短12 |
| --- | --- | --- | --- | --- |
| folio_order | [BH L145–147](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/mm/page_alloc/buddy.h#L145-L147) | [E L47–49](https://github.com/08822407d/MyOS2/blob/9810123f7254/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/evidence.md#L47-L49) | 81 / 3 / 10 | 2177889c9788 |
| folio_nr_pages | [BH L251–253](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/mm/page_alloc/buddy.h#L251-L253) | [E L56–58](https://github.com/08822407d/MyOS2/blob/9810123f7254/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/evidence.md#L56-L58) | 81 / 3 / 10 | 4aa9f1858c2e |
| folio_next | [BH L286](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/mm/page_alloc/buddy.h#L286) | [E L65](https://github.com/08822407d/MyOS2/blob/9810123f7254/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/evidence.md#L65) | 63 / 1 / 3 | 05a6e8be32f2 |
| folio_shift | [BH L303](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/mm/page_alloc/buddy.h#L303) | [E L72](https://github.com/08822407d/MyOS2/blob/9810123f7254/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/evidence.md#L72) | 43 / 1 / 3 | 21d9cf2599e9 |
| folio_size | [BH L316](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/mm/page_alloc/buddy.h#L316) | [E L79](https://github.com/08822407d/MyOS2/blob/9810123f7254/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/evidence.md#L79) | 43 / 1 / 3 | 6528501bd9f0 |
| slab_size | [SH L59](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/mm/kmalloc/slub.h#L59) | [E L86](https://github.com/08822407d/MyOS2/blob/9810123f7254/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/evidence.md#L86) | 41 / 1 / 3 | 9d0d8c1b8023 |

P3 逐个打开提交对象。G00 时 lead 的 refs/heads/agent/MYOS2-LEAD-002 与 origin 对应 ref 均为 0de5284423b3，exec 的 refs/heads/claude/dazzling-cori-q0dnyt 与 origin 对应 ref 均为 b66fb134d84a。发表后 exec 两 ref 同至 9810123f7254。refs/remotes/origin/time 为 a039d9803ade，refs/remotes/origin/master 为 265f8a5a04cd，历史 refs/heads/master 为 e8e60cd19540。time 与 direct master 的 options_flags L41、panic L79 两窗指纹分别为 cbbe2a0a6613、fbc05cdd7f27，Blob 为 6019436417ad、2e9d5b195559。历史 master 的 L40、L79 指纹分别为 c507a180ec1d、274d8814828a，Blob 为 69f129d529fe、a66882bf491d。[M L35–37](https://github.com/08822407d/MyOS2/blob/9810123f7254/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/MANIFEST.md#L35-L37) [TF L41](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L41) [TP L79](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/debug/panic.c#L79) [HMF L40](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/scripts/options_flags.cmake#L40) [HMP L79](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/debug/panic.c#L79)

P4 在 lead@4b8a76aaa23b 与 exec@b66fb134d84a 两个 agent-workspace 固定树逐个整词重搜，按文件计。folio_next、folio_size、folio_shift 均为 0/0。folio_order 为 2/11，folio_nr_pages 为 0/1，folio_page 为 0/6，slab_size 为 0/3。P5 回原出典。旧 75 的释放入口、76 的局部装箱、77 的单行页数、107 的释放分流、111 的准备/释放与 271 的请求求阶各按其边界作 P11 导航。[C291 L425](https://github.com/08822407d/MyOS2/blob/0de5284423b3/agent-workspace/lead/MYOS2-LEAD-002/291-kernel-folio-extent-geometry-contract.md#L425) [M L37](https://github.com/08822407d/MyOS2/blob/9810123f7254/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/MANIFEST.md#L37) [C107 L72–74](https://github.com/08822407d/MyOS2/blob/4b8a76aaa23b/agent-workspace/lead/MYOS2-LEAD-002/107-user-allocator-entry-contract.md#L72-L74) [C111 L85–93](https://github.com/08822407d/MyOS2/blob/4b8a76aaa23b/agent-workspace/lead/MYOS2-LEAD-002/111-user-page-allocator-lifecycle-contract.md#L85-L93) [T75 L77](https://github.com/08822407d/MyOS2/blob/b66fb134d84a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-allocator-entry-75/allocator-entry.md#L77) [E76 L135–139](https://github.com/08822407d/MyOS2/blob/b66fb134d84a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-slab-object-lifecycle-76/evidence.md#L135-L139) [A77 L1413–1414](https://github.com/08822407d/MyOS2/blob/b66fb134d84a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-page-allocator-lifecycle-77/facts-and-boundaries.yaml#L1413-L1414) [C271 L242–244](https://github.com/08822407d/MyOS2/blob/4b8a76aaa23b/agent-workspace/lead/MYOS2-LEAD-002/271-kernel-count-page-orders-contract.md#L242-L244)

P8 旧树逐项校验。两 PR 的正文按原字节、评论四字段与三类分页核至空页。PR16 开放非草稿，PR17 开放草稿，base 为 master，base 元数据 de3bb1df906a，两正文 UTF-16 长度为 65532、65507。G00 时 PR16 普通评论 58、reviews 1、行评 0；PR17 为 443、30、0。执行发表后 PR17 为 444、30、0，每页普通评论 100、100、100、100、44、0。G00 标记 649 个正项各一、1395 个负项各零，发表后 650、1394，唯一新增作者回执已核到固定六件。[M L45–51](https://github.com/08822407d/MyOS2/blob/9810123f7254/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/MANIFEST.md#L45-L51) [M L74–80](https://github.com/08822407d/MyOS2/blob/9810123f7254/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/MANIFEST.md#L74-L80) [发表回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7885551075)

本席 P1 对公开原件和短报复扫。P7 原门及本次裁定见下。P9 的本地全套检查和项目运行均为 NOT_RUN。P10 从结构与 DOT 文本直接恢复两图。P12 本批覆盖八个独立输入、每图 64 格、各三份见证及独立的三个连续对象，实物配置和性能未测。P13 的人员、时间、原生用量均按各自凭据登记。

## 第 220 批三项判闭

**R220-01 本次签闭。** T220 L66 的原句把格式串放进 L705 的 helper 调用，I220 L257 / AD220 L347 记录了原退回。WQ L652–654 的形参依次为 char *buf、size_t size、worker_s *worker、worker_pool_s *pool。普通池 L705 传 id_buf、sizeof(id_buf)、worker、pool。非负 CPU 的 helper 在 L658–660 给 scnprintf 传 buf、size、"kworker/%d:%d%s"、pool->cpu、worker->id 及由 nice<0 选的后缀。外层 L706–707 给 kthread_create_on_node 传 simple_worker_thread、worker、pool->node、"%s"、id_buf，L719 独立调用 set_user_nice，L725 只有 LF。重开 T02 的 A220 L57、58 及 B220 的真箭头 L106、116 与各自属性 L108、118，两边从 q 取得后缀 H 和向 Q 发出的 long −20 setter 请求。对 T221 L106、D221 L34、E221 L210–214 核到同一条有向实参链。[T220 L66](https://github.com/08822407d/MyOS2/blob/b66fb134d84a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/kernel-nice-priority-scales.md#L66) [AD220 L347](https://github.com/08822407d/MyOS2/blob/0de5284423b3/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-NICE-PRIORITY-SCALES-220-review.md#L347) [WQ L652–660](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/kactive/workqueue/workqueue.c#L652-L660) [WQ L702–707](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/kactive/workqueue/workqueue.c#L702-L707) [WQ L719](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/kactive/workqueue/workqueue.c#L719) [WQ L725](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/kactive/workqueue/workqueue.c#L725) [A220 L57–58](https://github.com/08822407d/MyOS2/blob/b66fb134d84a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/facts-and-boundaries.yaml#L57-L58) [B220 L106–108](https://github.com/08822407d/MyOS2/blob/b66fb134d84a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/kernel-nice-priority-scales-paths.dot#L106-L108) [B220 L116–118](https://github.com/08822407d/MyOS2/blob/b66fb134d84a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/kernel-nice-priority-scales-paths.dot#L116-L118) [T L106](https://github.com/08822407d/MyOS2/blob/9810123f7254/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/kernel-folio-extent-geometry.md#L106) [D L34](https://github.com/08822407d/MyOS2/blob/9810123f7254/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/deferred-findings.yaml#L34) [E L210–214](https://github.com/08822407d/MyOS2/blob/9810123f7254/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/evidence.md#L210-L214)

**R220-02 本次签闭。** D220 L38 的 old_proof_preserved.original_R218_03 写 I219 L144、335。D220 L36 的逐行限定 ID 索引则正确。I219 原件 47579 B、342 行，656f7706c54e，在 AD219 中唯一逐字嵌入，零起字节偏移 4038、行偏移 90。L144 / 外 L234 是 R218-03 说明（866148268c63），L334 / 外 L424 是其本次签闭表项（fe1e63975b14），L335 / 外 L425 归 MyOS2:219:U219-01（040cbb8eccc1）。T221 L107、D221 L34、E221 L218–228 已分列。OD211 L201 的见证索引 6、13 分别是 A211/C01、B211/C01，各有两个确实存在的空串、一个空列表和一个 true。U211 与 U219 仍各循自身原根。[D220 L36–38](https://github.com/08822407d/MyOS2/blob/b66fb134d84a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/deferred-findings.yaml#L36-L38) [AD219 L234](https://github.com/08822407d/MyOS2/blob/4b8a76aaa23b/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-UID-GID-PROJECTIONS-219-review.md#L234) [AD219 L424–425](https://github.com/08822407d/MyOS2/blob/4b8a76aaa23b/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-UID-GID-PROJECTIONS-219-review.md#L424-L425) [OD211 L201](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/deferred-findings.yaml#L201) [AD220 L349](https://github.com/08822407d/MyOS2/blob/0de5284423b3/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-NICE-PRIORITY-SCALES-220-review.md#L349) [T L107](https://github.com/08822407d/MyOS2/blob/9810123f7254/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/kernel-folio-extent-geometry.md#L107) [E L218–228](https://github.com/08822407d/MyOS2/blob/9810123f7254/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/evidence.md#L218-L228)

**R220-03 本次签闭。** D220 L37 的 historical_root_anchors 是 69，旧 roots_per_alias 有 45 键、频数合计 68。从 D220 L42–110 的 69 个不重复限定 ID 各自取 original.source，并逐行重开原根，得到 46 键合计 69。逐键差仅增 D219:1。1、2、3、4 次的来源各有 27、16、2、1 个。D220 L110 指向 D219 L469 /new_technical_gap（c4fbd28055fc），同级六见证在 L463–468。后到的第 70 个独立门 U220-01 在 D220 L118，六见证在 L112–117。T221 L108、D221 L34 和 L42、E221 L232–241 的汇总逐项相符。[D220 L37](https://github.com/08822407d/MyOS2/blob/b66fb134d84a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/deferred-findings.yaml#L37) [D220 L42–110](https://github.com/08822407d/MyOS2/blob/b66fb134d84a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/deferred-findings.yaml#L42-L110) [D219 L463–469](https://github.com/08822407d/MyOS2/blob/10f03c00a907/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/deferred-findings.yaml#L463-L469) [D220 L112–118](https://github.com/08822407d/MyOS2/blob/b66fb134d84a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/deferred-findings.yaml#L112-L118) [T L108](https://github.com/08822407d/MyOS2/blob/9810123f7254/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/kernel-folio-extent-geometry.md#L108) [D L42](https://github.com/08822407d/MyOS2/blob/9810123f7254/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/deferred-findings.yaml#L42) [E L232–241](https://github.com/08822407d/MyOS2/blob/9810123f7254/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/evidence.md#L232-L241)

## 本批文档退回项与判闭条件

**R221-01 本批新增开放文档。** 两图 H1 在第四个 operation 把位号和地址登记为 enum pageflags、ulong *，并把整个条件式结果登记为 bool。图 A 的 H1 在 L47、56、65、74、83、92、101、110，图 B 的真箭头在 L63，八案属性在 L64–71。以 F01 为例，A L47（d4119b5c8ea1）、B L64（a0409474a17f）均如此。六份 D221 L296–301 与 E221 L105、123、141、159、177、195 的 H1 转录同样的类型字段。两张图自己的来源表没有位测试原型。[A L47](https://github.com/08822407d/MyOS2/blob/9810123f7254/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/facts-and-boundaries.yaml#L47) [B L63–71](https://github.com/08822407d/MyOS2/blob/9810123f7254/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/kernel-folio-extent-geometry-paths.dot#L63-L71) [D L296–301](https://github.com/08822407d/MyOS2/blob/9810123f7254/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/deferred-findings.yaml#L296-L301) [E L105](https://github.com/08822407d/MyOS2/blob/9810123f7254/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/evidence.md#L105) [E L195](https://github.com/08822407d/MyOS2/blob/9810123f7254/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/evidence.md#L195) [PF L375–382](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/mm/page_alloc/page-flags.h#L375-L382)

固定 bitops_arch.h L103–106 的两个原型均收 long nr 和指向 const volatile unsigned long 的指针。两处定义首部也返回 bool。枚举常量 PG_head 在给定普通 C 中为可用 int 表示的 6，folio_flags 返回 ulong *。传参时分别转成 long 和带限定的指针。bool 为 _Bool，两个调用各自返回 bool。C 条件运算符的两个算术操作数遵循通常算术转换，两个 _Bool 经整数提升，条件表达式的类型是 int，值为 0 或 1。folio_test_head 的 return 把该值转回其声明的 bool。这里用的是普通 C 条件运算及整数提升规则（C11 6.5.15、6.3.1.8、6.3.1.1）。终点 large 及八案各位值通过。原型窗 160 B、4 LF、8 TAB、542ba9a3b963。[BIT L103–106](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/insns/bitops_arch.h#L103-L106) [BIT L468–477](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/insns/bitops_arch.h#L468-L477) [TYPE L46](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/types.h#L46) [PFC L90–97](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/mm/page_alloc/page-flags_const.h#L90-L97) [PF L141–147](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/mm/page_alloc/page-flags.h#L141-L147) [PF L375–382](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/mm/page_alloc/page-flags.h#L375-L382)

判闭须按两个原型分别列出源表达式、转换后的形参和被调返回，给出 ?: 整数提升及外层 return 的独立类型层次。逐案复核两图的 H1 真端点、选支文本、原有 0/1 与终点 bool，并在可复开的补正中列明六份旧转录与相应来源、行窗、指纹。继续保留构建实际选择的证据门。

**R221-02 本批新增开放文档。** 冻结 D221 L302 的 /new_technical_gap/first_recorded_at 为上海 19:04:58.793（该行 f2f9f8742b97），下一行 author_signature 却署 19:04:58.742（4c0c411e2459）。相差 51 毫秒。M221 L33 已列含该首登的 D 的字节数、Blob 和摘要，L100 同署 .742。可回开的较晚凭据为作者成品自检 19:05:02.306、留存候选回读 19:05:20.085、实际发表及本人 G04。它们可以证实最终字节，仅凭 .742 的署时无法给 .793 的新增字段作同时点认证。U221-01 的首登人、原门、真实后到发表与停笔均有原笔，本项只退回成品署时的表述。[D L302–303](https://github.com/08822407d/MyOS2/blob/9810123f7254/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/deferred-findings.yaml#L302-L303) [M L33](https://github.com/08822407d/MyOS2/blob/9810123f7254/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/MANIFEST.md#L33) [M L100](https://github.com/08822407d/MyOS2/blob/9810123f7254/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/MANIFEST.md#L100) [较晚的发表回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7885551075)

判闭须原样保留 .742/.793 两笔和 51 毫秒差，再把准备时标、所载首登时标与较晚确能覆盖这些字节的具名回读分开。逐笔对齐主体、原行、含行尾指纹及受审 D 的整件摘要 d35909090da6。原时间不得追溯改写。

## 历史签词及各自的技术门

I220 有 55940 B、467 LF，SHA-256 短12 为 04db3f37d1dc。在实际 AD220 中仅一处完整相同，零起字节偏移 4183，物理行偏移 90。I220 L279–280 / AD220 L369–370 是六列表头，L281–459 / 外 L371–549 是 179 行、18353 B、678b918d5843。原签人 REVIEW-220（01a291be-2b85-7f01-a924-69858d19dd32）在 I220 L467 / 外 L557 署上海 12:56:28。逐条核旧六列、限定 ID、旧词、文档说明或技术原键。旧分词为维持已闭 103、维持技术待证 69、本次签闭 3、本批新增技术待证 1、本批新增开放文档 3。[AD220 L369–371](https://github.com/08822407d/MyOS2/blob/0de5284423b3/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-NICE-PRIORITY-SCALES-220-review.md#L369-L371) [AD220 L549–557](https://github.com/08822407d/MyOS2/blob/0de5284423b3/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-NICE-PRIORITY-SCALES-220-review.md#L549-L557) [D L39–45](https://github.com/08822407d/MyOS2/blob/9810123f7254/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/deferred-findings.yaml#L39-L45)

下表按闭文档 / 开文档 / 技术待证分列历史冻结及后审。

| 批 | 作者冻结 | 独审后 |
| --- | --- | --- |
| 216 | 89/6/66 | 94/3/66 |
| 217 | 94/3/67 | 97/3/67 |
| 218 | 97/3/68 | 100/3/68 |
| 219 | 100/3/69 | 103/3/69 |
| 220 | 103/3/70 | 106/3/70 |
| 221 | 106/3/71 | 109/2/71 |

70 个旧技术门分别回到 47 个首登文件和具体原键，逐 ID 对照字段集、类型、签名、原时标、阻断/允许范围、授权、所需证据与重开条件。原未给的字段按实际缺项处理。首 65 门解析 286 个拆分职责路径与 715 个明确特殊值，后段原索引另 5 个职责路径，共 291。U214–U220 的同级见证依次为 12、12、28、6、6、6、6，另开 U216–U220 各完整原根。U220 要取得另授指定构建和非敏感观测，才能核同一 worker/task 的调用、请求、前后字段与四项读数。现有签词均维持 needs_evidence。[AD220 L355–363](https://github.com/08822407d/MyOS2/blob/0de5284423b3/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-NICE-PRIORITY-SCALES-220-review.md#L355-L363) [D L40–43](https://github.com/08822407d/MyOS2/blob/9810123f7254/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/deferred-findings.yaml#L40-L43) [D L224–225](https://github.com/08822407d/MyOS2/blob/9810123f7254/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/deferred-findings.yaml#L224-L225) [D L289–294](https://github.com/08822407d/MyOS2/blob/9810123f7254/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/deferred-findings.yaml#L289-L294) [D220 L112–118](https://github.com/08822407d/MyOS2/blob/b66fb134d84a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/deferred-findings.yaml#L112-L118)

MyOS2:221:U221-01 由 EXEC-81 于上海 19:04:58.793 首登。D221 L302 的 blocks_real_execution_inference 为 true，blocks_bounded_source_model 为 false。六份静态见证分属两图 F01、F04、F05。Owner 另授指定构建及非敏感观测后，须取得实际宏及装入函数体、同一稳定物理段的首槽与相邻 folio 身份、连续时序中的头位/阶/页数、容量、组内槽和下一首槽及单位，再由另一具名实例核归属。71 个技术门均维持各自原条件。[D L295–302](https://github.com/08822407d/MyOS2/blob/9810123f7254/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/deferred-findings.yaml#L295-L302) [C291 L488–490](https://github.com/08822407d/MyOS2/blob/0de5284423b3/agent-workspace/lead/MYOS2-LEAD-002/291-kernel-folio-extent-geometry-contract.md#L488-L490)

### 逐条签词

“旧词”取自 I220 的当时签署人。I220 / AD220 给原笔内行及发表外行，D221 给本批冻结原行。以下另列本人本次裁定，实际签署主体与时点见文末。

| 限定 ID | 本席签词 | 旧词或归属 | I220 / AD220 | D221 或本审 | 技术初门或文档原笔 |
| --- | --- | --- | --- | --- | --- |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-01 | 维持已闭 | 维持已闭 | 281 / 371 | 45 | I219 L164，AD219 L254 |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-02 | 维持已闭 | 维持已闭 | 282 / 372 | 46 | I219 L165，AD219 L255 |
| CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173::R173-01 | 维持已闭 | 维持已闭 | 283 / 373 | 47 | I219 L166，AD219 L256 |
| CORE-KERNEL-PACKED-BCD-174::R174-01 | 维持已闭 | 维持已闭 | 284 / 374 | 48 | I219 L167，AD219 L257 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-01 | 维持已闭 | 维持已闭 | 285 / 375 | 49 | I219 L168，AD219 L258 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-02 | 维持已闭 | 维持已闭 | 286 / 376 | 50 | I219 L169，AD219 L259 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-01 | 维持已闭 | 维持已闭 | 287 / 377 | 51 | I219 L170，AD219 L260 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-02 | 维持已闭 | 维持已闭 | 288 / 378 | 52 | I219 L171，AD219 L261 |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-01 | 维持已闭 | 维持已闭 | 289 / 379 | 53 | I219 L172，AD219 L262 |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-02 | 维持已闭 | 维持已闭 | 290 / 380 | 54 | I219 L173，AD219 L263 |
| CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183::R183-01 | 维持已闭 | 维持已闭 | 291 / 381 | 55 | I219 L174，AD219 L264 |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-01 | 维持已闭 | 维持已闭 | 292 / 382 | 56 | I219 L175，AD219 L265 |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-02 | 维持已闭 | 维持已闭 | 293 / 383 | 57 | I219 L176，AD219 L266 |
| CORE-KERNEL-ERRNO-NAME-LOOKUP-185::R185-01 | 维持已闭 | 维持已闭 | 294 / 384 | 58 | I219 L177，AD219 L267 |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-01 | 维持已闭 | 维持已闭 | 295 / 385 | 59 | I219 L178，AD219 L268 |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-02 | 维持已闭 | 维持已闭 | 296 / 386 | 60 | I219 L179，AD219 L269 |
| CORE-KERNEL-FAT-ALIAS-CHECKSUM-187::R187-01 | 维持已闭 | 维持已闭 | 297 / 387 | 61 | I219 L180，AD219 L270 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-01 | 维持已闭 | 维持已闭 | 298 / 388 | 62 | I219 L181，AD219 L271 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-02 | 维持已闭 | 维持已闭 | 299 / 389 | 63 | I219 L182，AD219 L272 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-03 | 维持已闭 | 维持已闭 | 300 / 390 | 64 | I219 L183，AD219 L273 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-01 | 维持已闭 | 维持已闭 | 301 / 391 | 65 | I219 L184，AD219 L274 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-02 | 维持已闭 | 维持已闭 | 302 / 392 | 66 | I219 L185，AD219 L275 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-03 | 维持已闭 | 维持已闭 | 303 / 393 | 67 | I219 L186，AD219 L276 |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-01 | 维持已闭 | 维持已闭 | 304 / 394 | 68 | I219 L187，AD219 L277 |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-02 | 维持已闭 | 维持已闭 | 305 / 395 | 69 | I219 L188，AD219 L278 |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-01 | 维持已闭 | 维持已闭 | 306 / 396 | 70 | I219 L189，AD219 L279 |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-02 | 维持已闭 | 维持已闭 | 307 / 397 | 71 | I219 L190，AD219 L280 |
| CORE-KERNEL-ATA-FLUSH-CAPABILITY-193::R193-01 | 维持已闭 | 维持已闭 | 308 / 398 | 72 | I219 L191，AD219 L281 |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-01 | 维持已闭 | 维持已闭 | 309 / 399 | 73 | I219 L192，AD219 L282 |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-02 | 维持已闭 | 维持已闭 | 310 / 400 | 74 | I219 L193，AD219 L283 |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-01 | 维持已闭 | 维持已闭 | 311 / 401 | 75 | I219 L194，AD219 L284 |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-02 | 维持已闭 | 维持已闭 | 312 / 402 | 76 | I219 L195，AD219 L285 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-01 | 维持已闭 | 维持已闭 | 313 / 403 | 77 | I219 L196，AD219 L286 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-02 | 维持已闭 | 维持已闭 | 314 / 404 | 78 | I219 L197，AD219 L287 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-03 | 维持已闭 | 维持已闭 | 315 / 405 | 79 | I219 L198，AD219 L288 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-01 | 维持已闭 | 维持已闭 | 316 / 406 | 80 | I219 L199，AD219 L289 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-02 | 维持已闭 | 维持已闭 | 317 / 407 | 81 | I219 L200，AD219 L290 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-03 | 维持已闭 | 维持已闭 | 318 / 408 | 82 | I219 L201，AD219 L291 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-04 | 维持已闭 | 维持已闭 | 319 / 409 | 83 | I219 L202，AD219 L292 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-05 | 维持已闭 | 维持已闭 | 320 / 410 | 84 | I219 L203，AD219 L293 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-01 | 维持已闭 | 维持已闭 | 321 / 411 | 85 | I219 L204，AD219 L294 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-02 | 维持已闭 | 维持已闭 | 322 / 412 | 86 | I219 L205，AD219 L295 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-03 | 维持已闭 | 维持已闭 | 323 / 413 | 87 | I219 L206，AD219 L296 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-04 | 维持已闭 | 维持已闭 | 324 / 414 | 88 | I219 L207，AD219 L297 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-01 | 维持已闭 | 维持已闭 | 325 / 415 | 89 | I219 L208，AD219 L298 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-02 | 维持已闭 | 维持已闭 | 326 / 416 | 90 | I219 L209，AD219 L299 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-03 | 维持已闭 | 维持已闭 | 327 / 417 | 91 | I219 L210，AD219 L300 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-04 | 维持已闭 | 维持已闭 | 328 / 418 | 92 | I219 L211，AD219 L301 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-05 | 维持已闭 | 维持已闭 | 329 / 419 | 93 | I219 L212，AD219 L302 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-01 | 维持已闭 | 维持已闭 | 330 / 420 | 94 | I219 L213，AD219 L303 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-02 | 维持已闭 | 维持已闭 | 331 / 421 | 95 | I219 L214，AD219 L304 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-03 | 维持已闭 | 维持已闭 | 332 / 422 | 96 | I219 L215，AD219 L305 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-04 | 维持已闭 | 维持已闭 | 333 / 423 | 97 | I219 L216，AD219 L306 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-01 | 维持已闭 | 维持已闭 | 334 / 424 | 98 | I219 L217，AD219 L307 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-02 | 维持已闭 | 维持已闭 | 335 / 425 | 99 | I219 L218，AD219 L308 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-03 | 维持已闭 | 维持已闭 | 336 / 426 | 100 | I219 L219，AD219 L309 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-04 | 维持已闭 | 维持已闭 | 337 / 427 | 101 | I219 L220，AD219 L310 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-05 | 维持已闭 | 维持已闭 | 338 / 428 | 102 | I219 L221，AD219 L311 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-01 | 维持已闭 | 维持已闭 | 339 / 429 | 103 | I219 L222，AD219 L312 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-02 | 维持已闭 | 维持已闭 | 340 / 430 | 104 | I219 L223，AD219 L313 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-03 | 维持已闭 | 维持已闭 | 341 / 431 | 105 | I219 L224，AD219 L314 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-01 | 维持已闭 | 维持已闭 | 342 / 432 | 106 | I219 L225，AD219 L315 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-02 | 维持已闭 | 维持已闭 | 343 / 433 | 107 | I219 L226，AD219 L316 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-03 | 维持已闭 | 维持已闭 | 344 / 434 | 108 | I219 L227，AD219 L317 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-04 | 维持已闭 | 维持已闭 | 345 / 435 | 109 | I219 L228，AD219 L318 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-05 | 维持已闭 | 维持已闭 | 346 / 436 | 110 | I219 L229，AD219 L319 |
| CORE-KERNEL-CPU-CAPABILITY-WORDS-204::R204-01 | 维持已闭 | 维持已闭 | 347 / 437 | 111 | I219 L230，AD219 L320 |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-01 | 维持已闭 | 维持已闭 | 348 / 438 | 112 | I219 L231，AD219 L321 |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-02 | 维持已闭 | 维持已闭 | 349 / 439 | 113 | I219 L232，AD219 L322 |
| CORE-KERNEL-PACKED-BCD-174::U174-01 | 维持技术待证 | 维持技术待证 | 350 / 440 | 114 | OD174 L51–67 `/evidence_boundaries/0`，D221 L225 |
| CORE-KERNEL-PACKED-BCD-174::U174-02 | 维持技术待证 | 维持技术待证 | 351 / 441 | 115 | OD174 L68–82 `/evidence_boundaries/1`，D221 L226 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | 维持技术待证 | 维持技术待证 | 352 / 442 | 116 | OD175 L527–546 `/evidence_boundaries/0`，D221 L227 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | 维持技术待证 | 维持技术待证 | 353 / 443 | 117 | OD175 L547–562 `/evidence_boundaries/1`，D221 L228 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01 | 维持技术待证 | 维持技术待证 | 354 / 444 | 118 | OD176 L474–493 `/evidence_boundaries/0`，D221 L229 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02 | 维持技术待证 | 维持技术待证 | 355 / 445 | 119 | OD176 L494–508 `/evidence_boundaries/1`，D221 L230 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-01 | 维持技术待证 | 维持技术待证 | 356 / 446 | 120 | OD177 L841–875 `/evidence_boundaries/0`，D221 L231 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-02 | 维持技术待证 | 维持技术待证 | 357 / 447 | 121 | OD177 L876–898 `/evidence_boundaries/1`，D221 L232 |
| MyOS2:178:U178-01 | 维持技术待证 | 维持技术待证 | 358 / 448 | 122 | OD178 L472–506 `/evidence_boundaries/0`，D221 L233 |
| MyOS2:178:U178-02 | 维持技术待证 | 维持技术待证 | 359 / 449 | 123 | OD178 L507–540 `/evidence_boundaries/1`，D221 L234 |
| MyOS2:178:U178-03 | 维持技术待证 | 维持技术待证 | 360 / 450 | 124 | OD178 L541–569 `/evidence_boundaries/2`，D221 L235 |
| MyOS2:178:U178-04 | 维持技术待证 | 维持技术待证 | 361 / 451 | 125 | OD178 L570–602 `/evidence_boundaries/3`，D221 L236 |
| MyOS2:179:U179-01 | 维持技术待证 | 维持技术待证 | 362 / 452 | 126 | OD179 L733–773 `/current_evidence_boundaries/0`，D221 L237 |
| MyOS2:179:U179-02 | 维持技术待证 | 维持技术待证 | 363 / 453 | 127 | OD179 L774–814 `/current_evidence_boundaries/1`，D221 L238 |
| MyOS2:180:U180-01 | 维持技术待证 | 维持技术待证 | 364 / 454 | 128 | OD180 L507–545 `/new_technical_items/0`，D221 L239 |
| MyOS2:180:U180-02 | 维持技术待证 | 维持技术待证 | 365 / 455 | 129 | OD180 L546–568 `/new_technical_items/1`，D221 L240 |
| MyOS2:181:U181-01 | 维持技术待证 | 维持技术待证 | 366 / 456 | 130 | OD181 L799–853 `/new_technical_gaps/0`，D221 L241 |
| MyOS2:181:U181-02 | 维持技术待证 | 维持技术待证 | 367 / 457 | 131 | OD181 L854–904 `/new_technical_gaps/1`，D221 L242 |
| MyOS2:182:U182-01 | 维持技术待证 | 维持技术待证 | 368 / 458 | 132 | OD182 L777–793 `/new_technical_gaps/0`，D221 L243 |
| MyOS2:182:U182-02 | 维持技术待证 | 维持技术待证 | 369 / 459 | 133 | OD182 L794–809 `/new_technical_gaps/1`，D221 L244 |
| MyOS2:183:U183-01 | 维持技术待证 | 维持技术待证 | 370 / 460 | 134 | OD183 L736–754 `/new_technical_gaps/0`，D221 L245 |
| MyOS2:183:U183-02 | 维持技术待证 | 维持技术待证 | 371 / 461 | 135 | OD183 L755–770 `/new_technical_gaps/1`，D221 L246 |
| MyOS2:184:U184-01 | 维持技术待证 | 维持技术待证 | 372 / 462 | 136 | OD184 L1088–1098 `/new_technical_gaps/0`，D221 L247 |
| MyOS2:184:U184-02 | 维持技术待证 | 维持技术待证 | 373 / 463 | 137 | OD184 L1099–1109 `/new_technical_gaps/1`，D221 L248 |
| MyOS2:184:U184-03 | 维持技术待证 | 维持技术待证 | 374 / 464 | 138 | OD184 L1110–1120 `/new_technical_gaps/2`，D221 L249 |
| MyOS2:185:U185-01 | 维持技术待证 | 维持技术待证 | 375 / 465 | 139 | OD185 L1869–1892 `/new_technical_gaps/0`，D221 L250 |
| MyOS2:185:U185-02 | 维持技术待证 | 维持技术待证 | 376 / 466 | 140 | OD185 L1893–1908 `/new_technical_gaps/1`，D221 L251 |
| MyOS2:186:U186-01 | 维持技术待证 | 维持技术待证 | 377 / 467 | 141 | OD186 L3733–3748 `/new_technical_gaps/0`，D221 L252 |
| MyOS2:186:U186-02 | 维持技术待证 | 维持技术待证 | 378 / 468 | 142 | OD186 L3749–3764 `/new_technical_gaps/1`，D221 L253 |
| MyOS2:186:U186-03 | 维持技术待证 | 维持技术待证 | 379 / 469 | 143 | OD186 L3765–3781 `/new_technical_gaps/2`，D221 L254 |
| MyOS2:187:U187-01 | 维持技术待证 | 维持技术待证 | 380 / 470 | 144 | OD187 L908–923 `/new_technical_gaps/0`，D221 L255 |
| MyOS2:187:U187-02 | 维持技术待证 | 维持技术待证 | 381 / 471 | 145 | OD187 L924–939 `/new_technical_gaps/1`，D221 L256 |
| MyOS2:188:U188-01 | 维持技术待证 | 维持技术待证 | 382 / 472 | 146 | OD188 L930–940 `/new_technical_gaps/0`，D221 L257 |
| MyOS2:188:U188-02 | 维持技术待证 | 维持技术待证 | 383 / 473 | 147 | OD188 L941–951 `/new_technical_gaps/1`，D221 L258 |
| MyOS2:189:U189-01 | 维持技术待证 | 维持技术待证 | 384 / 474 | 148 | OD189 L2126–2160 `/new_technical_gaps/0`，D221 L259 |
| MyOS2:189:U189-02 | 维持技术待证 | 维持技术待证 | 385 / 475 | 149 | OD189 L2161–2189 `/new_technical_gaps/1`，D221 L260 |
| MyOS2:190:U190-01 | 维持技术待证 | 维持技术待证 | 386 / 476 | 150 | OD190 L913–928 `/new_technical_gaps/0`，D221 L261 |
| MyOS2:190:U190-02 | 维持技术待证 | 维持技术待证 | 387 / 477 | 151 | OD190 L929–943 `/new_technical_gaps/1`，D221 L262 |
| MyOS2:191:U191-01 | 维持技术待证 | 维持技术待证 | 388 / 478 | 152 | OD191 L1920–1936 `/new_technical_gaps/0`，D221 L263 |
| MyOS2:191:U191-02 | 维持技术待证 | 维持技术待证 | 389 / 479 | 153 | OD191 L1937–1951 `/new_technical_gaps/1`，D221 L264 |
| MyOS2:192:U192-01 | 维持技术待证 | 维持技术待证 | 390 / 480 | 154 | OD192 L3353–3399 `/new_technical_gaps/0`，D221 L265 |
| MyOS2:192:U192-02 | 维持技术待证 | 维持技术待证 | 391 / 481 | 155 | OD192 L3400–3434 `/new_technical_gaps/1`，D221 L266 |
| MyOS2:193:U193-01 | 维持技术待证 | 维持技术待证 | 392 / 482 | 156 | OD193 L266 `/new_technical_gaps/0`，D221 L267 |
| MyOS2:194:U194-01 | 维持技术待证 | 维持技术待证 | 393 / 483 | 157 | OD194 L315 `/new_technical_gaps/0`，D221 L268 |
| MyOS2:195:U195-01 | 维持技术待证 | 维持技术待证 | 394 / 484 | 158 | OD195 L233 `/new_technical_gaps/0`，D221 L269 |
| MyOS2:196:U196-01 | 维持技术待证 | 维持技术待证 | 395 / 485 | 159 | OD196 L175 `/new_technical_gaps/0`，D221 L270 |
| MyOS2:197:U197-01 | 维持技术待证 | 维持技术待证 | 396 / 486 | 160 | OD197 L252 `/new_technical_gaps/0`，D221 L271 |
| MyOS2:198:U198-01 | 维持技术待证 | 维持技术待证 | 397 / 487 | 161 | OD198 L418 `/new_technical_gaps/0`，D221 L272 |
| MyOS2:199:U199-01 | 维持技术待证 | 维持技术待证 | 398 / 488 | 162 | OD199 L170 `/new_technical_gaps/0`，D221 L273 |
| MyOS2:200:U200-01 | 维持技术待证 | 维持技术待证 | 399 / 489 | 163 | OD200 L166 `/new_technical_gaps/0`，D221 L274 |
| MyOS2:201:U201-01 | 维持技术待证 | 维持技术待证 | 400 / 490 | 164 | OD201 L174 `/new_technical_gaps/0`，D221 L275 |
| MyOS2:202:U202-01 | 维持技术待证 | 维持技术待证 | 401 / 491 | 165 | OD202 L148 `/new_technical_gaps/0`，D221 L276 |
| MyOS2:203:U203-01 | 维持技术待证 | 维持技术待证 | 402 / 492 | 166 | OD203 L152 `/new_technical_gaps/0`，D221 L277 |
| MyOS2:204:U204-01 | 维持技术待证 | 维持技术待证 | 403 / 493 | 167 | OD204 L158 `/new_technical_gaps/0`，D221 L278 |
| MyOS2:205:U205-01 | 维持技术待证 | 维持技术待证 | 404 / 494 | 168 | OD205 L167 `/new_technical_gaps/0`，D221 L279 |
| MyOS2:206:U206-01 | 维持技术待证 | 维持技术待证 | 405 / 495 | 169 | OD206 L683 `/new_technical_gaps/0`，D221 L280 |
| MyOS2:207:U207-01 | 维持技术待证 | 维持技术待证 | 406 / 496 | 170 | OD207 L1209–1328 `/new_technical_gaps/0`，D221 L281 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-01 | 维持已闭 | 维持已闭 | 407 / 497 | 171 | I219 L290，AD219 L380 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-02 | 维持已闭 | 维持已闭 | 408 / 498 | 172 | I219 L291，AD219 L381 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-03 | 维持已闭 | 维持已闭 | 409 / 499 | 173 | I219 L292，AD219 L382 |
| MyOS2:208:U208-01 | 维持技术待证 | 维持技术待证 | 410 / 500 | 174 | OD208 L5841 `/history_records/129`，D221 L282 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-01 | 维持已闭 | 维持已闭 | 411 / 501 | 175 | I219 L294，AD219 L384 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-02 | 维持已闭 | 维持已闭 | 412 / 502 | 176 | I219 L295，AD219 L385 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-03 | 维持已闭 | 维持已闭 | 413 / 503 | 177 | I219 L296，AD219 L386 |
| MyOS2:209:U209-01 | 维持技术待证 | 维持技术待证 | 414 / 504 | 178 | OD209 L1210 `/new_technical_gaps/0`，D221 L283 |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-01 | 维持已闭 | 维持已闭 | 415 / 505 | 179 | I219 L298，AD219 L388 |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-02 | 维持已闭 | 维持已闭 | 416 / 506 | 180 | I219 L299，AD219 L389 |
| MyOS2:210:U210-01 | 维持技术待证 | 维持技术待证 | 417 / 507 | 181 | OD210 L187 `/new_technical_gaps/0`，D221 L284 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-01 | 维持已闭 | 维持已闭 | 418 / 508 | 182 | I219 L301，AD219 L391 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-02 | 维持已闭 | 维持已闭 | 419 / 509 | 183 | I219 L302，AD219 L392 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-03 | 维持已闭 | 维持已闭 | 420 / 510 | 184 | I219 L303，AD219 L393 |
| MyOS2:211:U211-01 | 维持技术待证 | 维持技术待证 | 421 / 511 | 185 | OD211 L201 `/new_technical_gap`，D221 L285 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-01 | 维持已闭 | 维持已闭 | 422 / 512 | 186 | I219 L305，AD219 L395 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-02 | 维持已闭 | 维持已闭 | 423 / 513 | 187 | I219 L306，AD219 L396 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-03 | 维持已闭 | 维持已闭 | 424 / 514 | 188 | I219 L307，AD219 L397 |
| MyOS2:212:U212-01 | 维持技术待证 | 维持技术待证 | 425 / 515 | 189 | OD212 L505 `/new_technical_gap`，D221 L286 |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-01 | 维持已闭 | 维持已闭 | 426 / 516 | 190 | I219 L309，AD219 L399 |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-02 | 维持已闭 | 维持已闭 | 427 / 517 | 191 | I219 L310，AD219 L400 |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-03 | 维持已闭 | 维持已闭 | 428 / 518 | 192 | I219 L311，AD219 L401 |
| MyOS2:213:U213-01 | 维持技术待证 | 维持技术待证 | 429 / 519 | 193 | OD213 L1976 `/new_technical_gap`，D221 L287 |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-01 | 维持已闭 | 维持已闭 | 430 / 520 | 194 | I219 L313，AD219 L403 |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-02 | 维持已闭 | 维持已闭 | 431 / 521 | 195 | I219 L314，AD219 L404 |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-03 | 维持已闭 | 维持已闭 | 432 / 522 | 196 | I219 L315，AD219 L405 |
| MyOS2:214:U214-01 | 维持技术待证 | 维持技术待证 | 433 / 523 | 197 | OD214 L3200 `/new_technical_gap/gates`，D221 L288 |
| CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-01 | 维持已闭 | 维持已闭 | 434 / 524 | 198 | I219 L317，AD219 L407 |
| CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-02 | 维持已闭 | 维持已闭 | 435 / 525 | 199 | I219 L318，AD219 L408 |
| MyOS2:215:U215-01 | 维持技术待证 | 维持技术待证 | 436 / 526 | 200 | D215 L4917 `/new_technical_gap/gate`，D221 L289 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-01 | 维持已闭 | 维持已闭 | 437 / 527 | 201 | I219 L320，AD219 L410 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-02 | 维持已闭 | 维持已闭 | 438 / 528 | 202 | I219 L321，AD219 L411 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-03 | 维持已闭 | 维持已闭 | 439 / 529 | 203 | I219 L322，AD219 L412 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-04 | 维持已闭 | 维持已闭 | 440 / 530 | 204 | I219 L323，AD219 L413 |
| MyOS2:216:U216-01 | 维持技术待证 | 维持技术待证 | 441 / 531 | 205 | D216 L3735 `/new_technical_gap`，D221 L290 |
| CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-01 | 维持已闭 | 维持已闭 | 442 / 532 | 206 | I219 L325，AD219 L415 |
| CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-02 | 维持已闭 | 维持已闭 | 443 / 533 | 207 | I219 L326，AD219 L416 |
| MyOS2:217:U217-01 | 维持技术待证 | 维持技术待证 | 444 / 534 | 208 | D217 L117 `/new_technical_gap`，D221 L291 |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-01 | 维持已闭 | 维持已闭 | 445 / 535 | 209 | I219 L328，AD219 L418 |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-02 | 维持已闭 | 维持已闭 | 446 / 536 | 210 | I219 L329，AD219 L419 |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-03 | 维持已闭 | 维持已闭 | 447 / 537 | 211 | I219 L330，AD219 L420 |
| MyOS2:218:U218-01 | 维持技术待证 | 维持技术待证 | 448 / 538 | 212 | D218 L461 `/new_technical_gap`，D221 L292 |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-01 | 维持已闭 | 维持已闭 | 449 / 539 | 213 | I219 L332，AD219 L422 |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-02 | 维持已闭 | 维持已闭 | 450 / 540 | 214 | I219 L333，AD219 L423 |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-03 | 维持已闭 | 维持已闭 | 451 / 541 | 215 | I219 L334，AD219 L424 |
| MyOS2:219:U219-01 | 维持技术待证 | 维持技术待证 | 452 / 542 | 216 | D219 L469 `/new_technical_gap`，D221 L293 |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-01 | 维持已闭 | 本次签闭 | 453 / 543 | 217 | I219 L336，AD219 L426，I220 L247 |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-02 | 维持已闭 | 本次签闭 | 454 / 544 | 218 | I219 L337，AD219 L427，I220 L249 |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-03 | 维持已闭 | 本次签闭 | 455 / 545 | 219 | I219 L338，AD219 L428，I220 L251 |
| MyOS2:220:U220-01 | 维持技术待证 | 本批新增技术待证 | 456 / 546 | 220 | D220 L118 `/new_technical_gap`，D221 L294 |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-01 | 本次签闭 | 本批新增开放文档 | 457 / 547 | 221 | I220 L257，D221 L34 和本审对应裁定 |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-02 | 本次签闭 | 本批新增开放文档 | 458 / 548 | 222 | I220 L259，D221 L34 和本审对应裁定 |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-03 | 本次签闭 | 本批新增开放文档 | 459 / 549 | 223 | I220 L261，D221 L34 和本审对应裁定 |
| MyOS2:221:U221-01 | 本批新增技术待证 | 本批作者首登 | — | 302 | D221 /new_technical_gap，L296–301 六见证 |
| CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221::R221-01 | 本批新增开放文档 | 本席首登 | — | 本审 | 图 A/B 的 H1 第四层及 D/E 见证 |
| CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221::R221-02 | 本批新增开放文档 | 本席首登 | — | 本审 | D221 L302–303，M221 L33、100 及实物回读 |

## 用量及签署

截至本席零起原生样本 391（2026-12-20T11:21:28.423Z，5324b3c8929a），累计输入 6228108，其中缓存 5841897，输出 31954，其中推理 5623，合计 6260062 token。样本范围内最高单次输入 243048，报告上下文窗 258400。账户实收、跨席去重与真实驻留峰值未测。

本件是第 221 批独审原件，送 MYOS2-A-X17 核稿采纳。独审阶段止于本件和本人回单。

独审签署　MYOS2-LEAD-002-CODEX-REVIEW-221　01a29326-03e4-7ec2-8229-83337870442e　gpt-6.2-astra / max　UNATTESTED　2026-12-20T19:23:54.406+08:00（上海）。
