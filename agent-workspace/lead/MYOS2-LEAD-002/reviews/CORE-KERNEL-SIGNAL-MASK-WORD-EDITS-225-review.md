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
- agent-workspace/lead/MYOS2-LEAD-002/295-kernel-signal-mask-word-edits-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/kernel-signal-mask-word-edits.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/kernel-signal-mask-word-edits-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/evidence.md
open_questions:
- R225-01 由后继新增补正。重开 M L43、119 与 T L47，分别把实际作者冻结账、增量、作者签闭数及 U225 的已登记范围定位到 D 的实际字段和含尾摘要，另由具名独审核回。
- 75 项技术待证沿用各自首登条件。U225-01 需 Owner 另授指定构建及同一有效对象的有序非敏感原证，由另一具名实例核对构建选体、哨兵、实参、前后字、顺序和查询结果。
followup_id: CORE-KERNEL-SIGNAL-MASK-WORD-EDITS-225
role_instances:
  coordinator:
    task_id: 01a291e4-a608-7b33-b178-45ff34624829
    canonical: MYOS2-A-X17
    client_model: gpt-6.3-astra
    client_effort: ultra
    backend_attestation: UNATTESTED
  author:
    task_id: 01a293cd-2dde-72b1-b120-daf3a098d20e
    canonical: MYOS2-LEAD-002-CODEX-EXEC-85
    client_model: gpt-6.2-sol
    client_effort: max
    backend_attestation: UNATTESTED
  review:
    task_id: 01a293df-315e-7132-9b55-152343c92dfa
    canonical: MYOS2-LEAD-002-CODEX-REVIEW-225
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
  design:
    task_id: 01a293ec-59ba-7a20-8212-71a7ba940193
    canonical: MYOS2-LEAD-002-CODEX-DESIGN-226
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
author: MYOS2-LEAD-002-CODEX-EXEC-85
independent_review_by: MYOS2-LEAD-002-CODEX-REVIEW-225
successor_design_by: MYOS2-LEAD-002-CODEX-DESIGN-226
published_by: MYOS2-A-X17
reviewed_exec_short12: edd14796a535
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
author_P6: 6/6/0
independent_recheck_P6: 6/6/0
independent_report_sha256_short12: 860d2d1093a2
designed_contract_sha256_short12: 15ef178cf8fd
D00:
- R225-01
closed_items:
- R224-01
actual_exec_G04: PASS
lead_G04_at_publication: PENDING_POST_PUBLICATION
full_local_P9: NOT_RUN
---

# 第225批独立技术裁定与主线采纳

第 225 批八案的首字增删与查询通过有界技术复核。A、B 各 72/30/42/30，三案各 27/11/16/11。17 次语义赋值覆盖 136 字节次，实变 43 字节次。P6 为 6/6/0。签闭 R224-01 与 D00-224。正式文档退回 R225-01，M 的实际冻结账数与 T 的 U225 范围缺各消费件直接通往实际登记字段的出处。审后 114 项文档已闭、1 项开放、75 项技术待证，共 190 项。

本席具名原件供 MYOS2-A-X17 核验采纳。

MYOS2-LEAD-002-CODEX-EXEC-85 已完成本人 G04 并 STOP_WRITING。[唯一作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7888488371)

技术裁定原文由 MYOS2-LEAD-002-CODEX-REVIEW-225 提交。MYOS2-A-X17 核验版本、署名及范围后采纳。MYOS2-LEAD-002-CODEX-DESIGN-226 提交[后继合同](../296-kernel-workqueue-idle-threshold-contract.md)。

以下为独审原件，SHA-256 短12 为 `860d2d1093a2`。

---
task_id: "MYOS2-LEAD-002-CORE-CHECK-01"
track_id: "MYOS2-LEAD-002"
followup_id: "CORE-KERNEL-SIGNAL-MASK-WORD-EDITS-225"
batch: 225
record_type: "signed_independent_review"
evidence_class: "固定源字节、两条独立有界复算、具名首次原笔、两级发表回读与逐门复核"
produced_by: "gpt-6.2-astra"
reviewed_by: "MYOS2-LEAD-002-CODEX-REVIEW-225"
reviewer_task_id: "01a293df-315e-7132-9b55-152343c92dfa"
client_model: "gpt-6.2-astra"
client_reasoning_effort: "max"
model_per_owner: "gpt-6.2-astra / max"
backend_attestation: "UNATTESTED"
subscription: "existing_only"
date: "2026-12-20T22:46:44.195+08:00"
date_timezone: "Asia/Shanghai"
base_snapshot: "refs/remotes/origin/time @ a039d9803ade"
reviewed_exec: "edd14796a535"
exec_parent: "1031eea0aeac"
released_lead: "f7e839029ad0"
phase: 2
status: "final"
technical_acceptance: "PASS_BOUNDED_SOURCE_MODEL"
formal_acceptance: "RETURN_DOCUMENTATION"
D00: ["R225-01"]
closed_items: ["R224-01"]
author_P6: "6/6/0"
recheck_P6: "6/6/0"
P1: 0
full_local_P9: "NOT_RUN"
project_runtime: "NOT_RUN"
open_questions: ["R225-01 由后继新增补正。重开 M L43、119 与 T L47，分别把实际作者冻结账、增量、作者签闭数及 U225 的已登记范围定位到 D 的实际字段和含尾摘要，另由具名独审核回。","75 项技术待证沿用各自首登条件。U225-01 需 Owner 另授指定构建及同一有效对象的有序非敏感原证，由另一具名实例核对构建选体、哨兵、实参、前后字、顺序和查询结果。"]
inputs_read: ["agent-workspace/lead/MYOS2-LEAD-002/295-kernel-signal-mask-word-edits-contract.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-FIRST-CLUSTER-FIELDS-224-review.md","agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-20-fat-first-cluster-fields224-reviewed-signal-mask-word-edits225.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/kernel-signal-mask-word-edits-paths.dot","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/kernel-signal-mask-word-edits.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/evidence.md","225 作者本人首次 G00 原笔","agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md","agent-workspace/README.md","agent-workspace/conventions.md","agent-workspace/tasks/00-gpt-task-protocol-v2.md","agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md","agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md","agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md","agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md","agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md","agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md","agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md","agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md","agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md","agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md","agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md","agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md","reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/06-independent-design/49-common-guidance-1.1-r10.359-release.md","reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/04-pack.md","reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/05-distribution.md","current/behavior-guidance-entry.md","agent-guidance/model-registry.md","README.md","commands/receive-mnemosyne-handoff.md","current/human-approved-spec.md","notes/registries/project-research-display-name-registry-v0.1.md","reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/07-review-kit.tar.gz · README.md","reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/07-review-kit.tar.gz · archive/agent-guidance/norm-candidates/README.md","reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/07-review-kit.tar.gz · FULL-RULES.md","225 本人规范阅读原账","mykernel/lock_IPC/signal/signal.h","mykernel/lock_IPC/signal/signal.c","mykernel/scripts/options_flags.cmake","mykernel/debug/panic.c","mykernel/include/uapi/linux/signal.h","mykernel/arch/x86_64/include/asm/signal.h","mykernel/include/uapi/asm-generic/signal.h","mykernel/arch/x86_64/include/asm/uapi_bitsperlong.h","mykernel/include/linux/kernel/types.h","mykernel/lock_IPC/signal/signal_macro.h","mykernel/include/linux/compiler/myos_debug_option.h","mykernel/sched/forkexec/fork.c","agent-workspace/lead/MYOS2-LEAD-002/293-kernel-pending-signal-selection-contract.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/kernel-pending-signal-selection.md","agent-workspace/lead/MYOS2-LEAD-002/219-user-signal-control-consumption-contract.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-signal-control-consumption-157/evidence.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/kernel-fat-first-cluster-fields.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/MANIFEST.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/kernel-fat-first-cluster-fields-paths.dot","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/evidence.md","MyOS2:225:U225-01 本席独立首登原笔","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PENDING-SIGNAL-SELECTION-223-review.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/MANIFEST.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/evidence.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-return-signal-09/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-return-signal-09/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-return-signal-09/records/queries.json","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-signal-control-consumption-157/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-signal-control-consumption-157/signal-control-consumption-paths.dot","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/kernel-pending-signal-selection-paths.dot","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-integer-rounding-177/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bit-rotation-sign-extension-178/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-device-number-fields-181/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-cache-settings-199/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-count-page-orders-201/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fs-type-registry-206/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-mode-attrs-218/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/deferred-findings.yaml","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-LIST-RANGE-DEQUEUE-216-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-HEADER-FIELDS-217-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-MODE-ATTRS-218-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-UID-GID-PROJECTIONS-219-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-NICE-PRIORITY-SCALES-220-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-FUNCTION-COORDINATES-222-review.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/MANIFEST.md","224 具名独审原件","224 作者首次登记原笔","本批 Owner 原令及后决、两席实派、本人实读账、作者及协调发表回读原笔、225 作者停笔回执"]
source_range_basis: "各窗为含两端的实发物理行。短摘要为含实有行尾的原字节 SHA-256 前十二位。原生事件序号零起。"
---

# 第 225 批具名独审 · 信号集合首字的批量增删

第 225 批八案的首字增删与查询通过有界技术复核。A、B 各 72/30/42/30，三案各 27/11/16/11。17 次语义赋值覆盖 136 字节次，实变 43 字节次。P6 为 6/6/0。签闭 R224-01 与 D00-224。正式文档退回 R225-01，M 的实际冻结账数与 T 的 U225 范围缺各消费件直接通往实际登记字段的出处。审后 114 项文档已闭、1 项开放、75 项技术待证，共 190 项。

## 实派、已读原件与发表状态

Owner 在 MYOS2-A-X17 原生轮 01a29243-74e3-7e83-8d01-99d330fcbf12 授权 221–230。复核后决至 01a292e0-9c08-7712-8a1e-d523b46a25ff。X17 的原生身份为 01a291e4-a608-7b33-b178-45ff34624829，可见配置 gpt-6.3-astra / ultra，唯一负责协调与发表。工作令第 31 条实派本文独审。295 号合同由 MYOS2-LEAD-002-CODEX-DESIGN-225（01a293c0-a569-7ae1-9886-b2daa0950e78，gpt-6.2-astra / max）签署。225 执行作者为 MYOS2-LEAD-002-CODEX-EXEC-85（01a293cd-2dde-72b1-b120-daf3a098d20e，gpt-6.2-sol / max）。各席均为 UNATTESTED。 [C295 L43–64](https://github.com/08822407d/MyOS2/blob/f7e839029ad0/agent-workspace/lead/MYOS2-LEAD-002/295-kernel-signal-mask-word-edits-contract.md#L43-L64)。

本人 MYOS2-LEAD-002-CODEX-REVIEW-225（01a293df-315e-7132-9b55-152343c92dfa）亲读 28 项共 13 段。末段原生返回 103，另次确认 108，个人读账短摘要 87187842af49。同一实发 lead f7e839029ad0 上的三件逐行读至末行，数字为本人和作者实际完整返回事件。

| 件 | 字节/LF/CR/TAB | Blob / SHA 短12 | 本人原生返回与物理行 | 作者原生返回 |
| --- | --- | --- | --- | --- |
| [C295](https://github.com/08822407d/MyOS2/blob/f7e839029ad0/agent-workspace/lead/MYOS2-LEAD-002/295-kernel-signal-mask-word-edits-contract.md) | 64017/583/0/0 | f8c4529b228f / e20759d300f3 | 130（1–202）、135（203–506）、141（507–583） | 134、139、144、149 |
| [AD224](https://github.com/08822407d/MyOS2/blob/f7e839029ad0/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-FIRST-CLUSTER-FIELDS-224-review.md) | 108295/790/0/0 | 720915410e09 / a47587bce2f0 | 146（1–184）、151（185–399）、156（400–598）、161（599–790） | 154、159、164、169、174、179 |
| [K224](https://github.com/08822407d/MyOS2/blob/f7e839029ad0/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-20-fat-first-cluster-fields224-reviewed-signal-mask-word-edits225.md) | 11760/175/0/0 | 5e53f1494594 / 66b0b37b2284 | 141（1–175） | 184 |

作者导读末段事件 102，确认 107。三份原文后下一独立工具调用 188 亲取首次 G00，事件 225 返回。上海 2026-12-20T22:16:05+08:00，结果目录空，发表锁空闲。核四分支完整 ref 和提交对象。历史 master 为当时直接 master 的第一父。

| 分支角色 | 完整 ref 或历史定位 | 提交短12 | 非树项 |
| --- | --- | --- | --- |
| lead | refs/remotes/origin/agent/MYOS2-LEAD-002 | f7e839029ad0 | 2064 |
| exec | refs/remotes/origin/claude/dazzling-cori-q0dnyt | 1031eea0aeac | 2674 |
| time | refs/remotes/origin/time | a039d9803ade | 1107 |
| master | refs/remotes/origin/master | 265f8a5a04cd | 1256 |
| historical_master | direct master first-parent commit | e8e60cd19540 | 1171 |

固定 exec edd14796a535 的唯一父为 1031eea0aeac。父树 2674 个非树项逐路径、模式、对象相同，新树新增六件至 2680 项，总计 1779405 字节。X17 于 2026-12-20T22:31:34+08:00 回读。作者另次原生调用 456，回读返回 503，上海 2026-12-20T22:32:28+08:00。作者于 2026-12-20T22:33:05.007+08:00 签 READY_FOR_MAINLINE_REVIEW / STOP_WRITING，回读原笔短摘要 9120807aa4ec，停笔回执 2aa943b0b842。逐件核原候选、发表候选、固定与活动 Contents、API Blob 及本地固定对象。D 的两份 Contents 元数据返回 none 编码，各另取已留存的 raw 正文。 [作者唯一发表回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7888488371)。

PR16 为 Open/Ready，正文 65532 UTF-16 单元，指纹 3c8e3dd980873053。PR17 为 Open/Draft，正文 65507 单元，指纹 e242a2cbaab799f2。首次与两份发表后抓取逐条比较原讨论 ID、作者、正文和时间。仅 PR17 正常新增本批回执。

| 时点 | PR16 评论 / 行评 / 评审分页 | PR17 评论 / 行评 / 评审分页 | 唯一正项 / 零命中项 |
| --- | --- | --- | --- |
| G00 | 62/0 · 0 · 1/0 | 100/100/100/100/51/0 · 0 · 30/0 | 685 / 1600 |
| X17 | 62/0 · 0 · 1/0 | 100/100/100/100/52/0 · 0 · 30/0 | 686 / 1599 |
| EXEC85 | 62/0 · 0 · 1/0 | 100/100/100/100/52/0 · 0 · 30/0 | 686 / 1599 |

## 六件、签行与逐件出处

| 固定 exec 实物 | 字节/LF/CR/TAB | Blob / 文件 SHA 短12 | 作者上海签时 | 签行 / 含尾 SHA | 版本别名数 / 登记窗口数 |
| --- | --- | --- | --- | --- | --- |
| [M](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/MANIFEST.md) | 81661/167/0/0 | 1ad15fa59867 / aea8b8d408e1 | 2026-12-20T22:27:43.824+08:00 | 48 / e9b12185bd70 | 47 / 103 |
| [T](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/kernel-signal-mask-word-edits.md) | 81209/191/0/0 | aca20d625142 / 50e4bbf47608 | 2026-12-20T22:27:30.115+08:00 | 36 / 462bf7354aa3 | 26 / 89 |
| [A](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/facts-and-boundaries.yaml) | 134553/125/0/0 | ac3ced3f9b49 / 471b56f40846 | 2026-12-20T22:19:21.323+08:00 | 33 / 77087f0a8b6a | 11 / 60 |
| [B](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/kernel-signal-mask-word-edits-paths.dot) | 150560/136/0/0 | 79116dac9f26 / 9fbe032af91e | 2026-12-20T22:19:21.398+08:00 | 33 / ccced1e70255 | 11 / 60 |
| [D](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/deferred-findings.yaml) | 1186135/377/0/0 | 44f958b07364 / b84050d1fb73 | 2026-12-20T22:27:19.401+08:00 | 377 / 9a4967f10fda | 73 / 1899 |
| [E](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/evidence.md) | 145287/316/0/28 | 482b5662f2eb / 4f1f4067d019 | 2026-12-20T22:27:40.072+08:00 | 38 / 6b224a315dd9 | 48 / 185 |

逐件核 inputs_read、source_versions 与 source_ranges。六件合用 141 个来源别名。对每个已登记窗口核版本、范围、用途、B/LF/CR/TAB 与含尾摘要。M、T、E 的显式物理行链接分别核 11、100、150 处。样本见证另外就地解析两图的真实值和真实箭头。逐字段的语义出处见 R225-01。

作者的 A/B、首次原笔、D、T、E、M 顺序实测为 A 22:19:21.323 → B 22:19:21.398 → FIRST 22:19:23.910 → D 22:27:19.401 → T 22:27:30.115 → E 22:27:40.072 → M 22:27:43.824（上海）。本轮首次原笔共 45343 B、1768 LF，短摘要 845eebd1928f，22 项字段与已发表 D L40 相同，六份样本与 D L370–375 一致。M L47 逐项回开 A、B、D、T、E 的原签。T L34–35 与 E L31–34 所用 D、T 时标均已核到实际签行。 [D L40](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/deferred-findings.yaml#L40) [D L370–377](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/deferred-findings.yaml#L370-L377) [M L47](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/MANIFEST.md#L47)。

## 字宽、边条件与源码

在三个各自有效、稳定且按字对齐的 sigset_t 中，W 为中间对象唯一的 sig[0]。合同给定 x86_64 LP64、小端、8 位字节、64 位 unsigned long、32 位 int、__KERNEL__、非汇编和非 ILP32。SIG 的字数为 64/64=1，编号 n 的位权为 1UL 左移 n−1。左哨兵全字 0x4000000040000004，八槽 04 00 00 40 00 00 00 40。右哨兵全字 0x2000000200000002，八槽 02 00 00 00 02 00 00 20。八案内两个哨兵的前、后字逐槽相同，实际 C 读写均为零。 [C295 L104–106](https://github.com/08822407d/MyOS2/blob/f7e839029ad0/agent-workspace/lead/MYOS2-LEAD-002/295-kernel-signal-mask-word-edits-contract.md#L104-L106) [T L99–108](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/kernel-signal-mask-word-edits.md#L99-L108)。

| 固定 time 源 | B/LF/CR/TAB | Blob / SHA 短12 | 消费物理窗 / 含尾 SHA 短12 |
| --- | --- | --- | --- |
| [H](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.h) · mykernel/lock_IPC/signal/signal.h | 12523/593/0/1255 | 09a5f6ad3c48 / a1ae5836c6c7 | L4–10 a7b2ad249d3a，L13 24c79ab57d31，L64–74 8bfdacabadbd，L128–132 c89a808c9068，L339 bb154385a329，L340–344 7cfd8dc85ef9，L346–350 b9b30d73271d，L352–356 4a9e2e5a3dcb，L358–370 ba43e9212ebf，L372–384 f37404746bc4 |
| [UAPI](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/linux/signal.h) · mykernel/include/uapi/linux/signal.h | 416/16/0/15 | 5bf46f731de0 / 63057d43b768 | L5 a499f2535978 |
| [XSIG](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/include/asm/signal.h) · mykernel/arch/x86_64/include/asm/signal.h | 2363/105/0/223 | 4086c1b4ebd5 / 8cfe5e4a5088 | L5–10 45e78c52a023，L15–19 d23e85799096 |
| [SIG](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/signal.h) · mykernel/include/uapi/asm-generic/signal.h | 1411/68/0/132 | c7b7ef8cc387 / b23e9d472110 | L7–9 e5adbe0c3669，L63–65 87a992525e46 |
| [BITS](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/include/asm/uapi_bitsperlong.h) · mykernel/arch/x86_64/include/asm/uapi_bitsperlong.h | 350/15/0/10 | 4870cf573ea1 / 4c87313357df | L7–11 8918c084b369 |
| [TY](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/types.h) · mykernel/include/linux/kernel/types.h | 6524/240/0/521 | ef531baa8317 / 455ddf978d1c | L105 b5c8f805b86d |
| [MAC](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal_macro.h) · mykernel/lock_IPC/signal/signal_macro.h | 7712/206/0/771 | 2465e96c2db6 / e4875b161d7f | L19 71d0e1953916 |
| [S](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.c) · mykernel/lock_IPC/signal/signal.c | 32872/1235/0/1698 | 252357bc7a70 / c948a602168c | L1–2 ffbfc47a8da0，L1120–1124 46ac40a240f0 |
| [DBG](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/compiler/myos_debug_option.h) · mykernel/include/linux/compiler/myos_debug_option.h | 359/18/0/12 | bae21b81b371 / e2ec4a998830 | L6–16 517fd4c67f91 |
| [FLAGS](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake) · mykernel/scripts/options_flags.cmake | 2658/84/0/87 | 6019436417ad / 67d64e8ae02f | L39–42 9649524c7a3f，L58–62 58dd16def78f |
| [FORK](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/sched/forkexec/fork.c) · mykernel/sched/forkexec/fork.c | 42719/1699/0/1681 | 2b705f35ced8 / c7949b0f56f1 | L967–972 9935690f6f1e |

H L64–74 为 DEBUG 声明，H L132 为定义条件。S L1 定义 SIGNAL_DEFINATION，L2 包含该头。DBG 给出定义和未定义 DEBUG 时的前缀，FLAGS 给出候选构建参数。H L339 的低 32 位说明不改变 L342–355 形参 ulong 和表达式对整个首字的语义。S L1122 在 set_current_blocked 实传两个 sigmask 的并集，L1123 随后调用 __set_current_blocked。FORK L971 处在注释中。八个题设的调用次序来自合同。

首字 I、V 的右式分别是 M 与 64 位的 ~M，均在检查 _NSIG_WORDS 之前写回。取 case 1 后为空语句。default 清区与 case 2 的第二字写入都未发生。增加为 W |= A，删除为 W &= ~D，查询读取 W & Q，再与零比较得到 int。编号集合路线逐个编号做补、并、差、交，在每个槽内按编号求二的幂，再以八个槽各自的 256 进位恢复完整字。下表的三条 input → ready 均在非 strict 的 digraph 中独立存在。

| 边 | 方向 / 选择条件 | 固定直接定义或题设 | 本边 C 访问 | DOT 真箭头 | 两图各自候选/实取/零取/取次 |
| --- | --- | --- | --- | --- | --- |
| E1 | input → ready / I | H L360–362、368 | 写 H361 | 44 / 061b68ecf867 | 8/3/5/3 |
| E2 | input → ready / V | H L374–376、382 | 写 H375 | 54 / 705ee61bb56c | 8/2/6/2 |
| E3 | input → ready / K | C295 L106 | 题设过渡，读写零 | 64 / cd8411c11083 | 8/3/5/3 |
| E4 | ready → after_add / AD | H L342–343 | 读写 H343 | 74 / 8b5c04b6439d | 8/3/5/3 |
| E5 | after_add → edited / AD | H L348–349 | 读写 H349 | 84 / 0e224259edc8 | 8/3/5/3 |
| E6 | ready → after_del / DA | H L348–349 | 读写 H349 | 94 / 97f7a2988096 | 8/3/5/3 |
| E7 | after_del → edited / DA | H L342–343 | 读写 H343 | 104 / 628a229539f4 | 8/3/5/3 |
| E8 | ready → edited / P | C295 L106 | 题设过渡，读写零 | 114 / 1ad3963627d1 | 8/2/6/2 |
| E9 | edited → observed / 全部 | H L354–355 | 读 H355，返回 int | 124 / e6c31b5c292c | 8/8/0/8 |

## 八案的两路独立复算

以下各列直接消费 C295 L110–117。整数路线对 A 逐格核 C 语义，集合与字节位权路线对 B 的 DOT 属性逐格解码。另与 T L55–97 的输入、阶段值、实际操作及查询核同。十六进制均按 64 位显示。

| 案例 / 夹具行 | 实际路径 | 终字 | Q 实交集 / int | 语义赋值 / 覆盖字节次 / 实变字节次 / 旧字读 / 同值赋值 | 每图四数 |
| --- | --- | --- | --- | --- | --- |
| S01 / 110 | E1 → E8 → E9 | 0x0000000000000000 | 0x0000000000000000 / 0 | 1/8/8/1/0 | 9/3/6/3 |
| S02 / 111 | E1 → E4 → E5 → E9 | 0x8000000080000000 | 0x0000000000000000 / 0 | 3/24/6/3/0 | 9/4/5/4 |
| S03 / 112 | E1 → E6 → E7 → E9 | 0x8000000180000000 | 0x0000000100000000 / 1 | 3/24/5/3/0 | 9/4/5/4 |
| S04 / 113 | E2 → E4 → E5 → E9 | 0xbfffffff7ffffffd | 0x8000000100000000 / 1 | 3/24/12/3/0 | 9/4/5/4 |
| S05 / 114 | E2 → E6 → E7 → E9 | 0xbfffffff7ffffffd | 0x8000000100000000 / 1 | 3/24/12/3/0 | 9/4/5/4 |
| S06 / 115 | E3 → E4 → E5 → E9 | 0x8000000180000001 | 0x0000000100000000 / 1 | 2/16/0/3/2 | 9/4/5/4 |
| S07 / 116 | E3 → E6 → E7 → E9 | 0x8000000180000001 | 0x0000000100000000 / 1 | 2/16/0/3/2 | 9/4/5/4 |
| S08 / 117 | E3 → E8 → E9 | 0x8000000000000000 | 0x8000000000000000 / 1 | 0/0/0/1/0 | 9/3/6/3 |

S02/S03 交换同一组编辑顺序。就绪集合 X 经 AD 得 (X ∪ A) ∖ D，经 DA 得 (X ∖ D) ∪ A。D 外每个编号在两式取值相同，D 内 DA 仅将 A 所含编号加入。故 DA 比 AD 多出的集合恰为 A ∩ D。此处只差 33 号位，Q 的返回从 0 变 1。S04/S05 的 A 与 D 不相交，两案相同终字、同一非空交集。S06/S07 的 A 全在原 W，D 是实传零，各有两次真实赋值，实变字节均为零。S01 的空查询得到 int 0。S08 只命中 64 号，返回 int 1。

下表留全部 30 个实取格。列中的读与赋值数专指对象 W。E3、E8 的前后字属于题设衔接。其余 42 个格在两图逐项核为取 0、实源和实值 null、实际语句及读写行空，保有选择条件、夹具出处与未取原因。

| 案 / 边 | A / B / T 实物行 | 实际源 | 实参全字 | W 前 → 后 | 读 / 赋 | 实变槽 | 实变编号数 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| S01 E1 | 45 / 45 / 68 | H361 | 0000000000000000 | ffffffffffffffff → 0000000000000000 | 0 / 1 | 0,1,2,3,4,5,6,7 | 64 |
| S01 E8 | 52 / 115 / 69 | C295 L106 | — | 0000000000000000 → 0000000000000000 | 0 / 0 | ∅ | 0 |
| S01 E9 | 53 / 125 / 70 | H355 | 0000000000000000 | 0000000000000000 → 0000000000000000 | 1 / 0 | ∅ | 0 |
| S02 E1 | 55 / 46 / 71 | H361 | 8000000080000001 | 4000000000000002 → 8000000080000001 | 0 / 1 | 0,3,7 | 5 |
| S02 E4 | 58 / 76 / 72 | H343 | 8000000180000000 | 8000000080000001 → 8000000180000001 | 1 / 1 | 4 | 1 |
| S02 E5 | 59 / 86 / 73 | H349 | 0000000100000001 | 8000000180000001 → 8000000080000000 | 1 / 1 | 0,4 | 2 |
| S02 E9 | 63 / 126 / 74 | H355 | 0000000100000002 | 8000000080000000 → 8000000080000000 | 1 / 0 | ∅ | 0 |
| S03 E1 | 65 / 47 / 75 | H361 | 8000000080000001 | 4000000000000002 → 8000000080000001 | 0 / 1 | 0,3,7 | 5 |
| S03 E6 | 70 / 97 / 76 | H349 | 0000000100000001 | 8000000080000001 → 8000000080000000 | 1 / 1 | 0 | 1 |
| S03 E7 | 71 / 107 / 77 | H343 | 8000000180000000 | 8000000080000000 → 8000000180000000 | 1 / 1 | 4 | 1 |
| S03 E9 | 73 / 127 / 78 | H355 | 0000000100000002 | 8000000180000000 → 8000000180000000 | 1 / 0 | ∅ | 0 |
| S04 E2 | 76 / 58 / 79 | H375 | 8000000080000001 | 0000000000000003 → 7fffffff7ffffffe | 0 / 1 | 0,1,2,3,4,5,6,7 | 61 |
| S04 E4 | 78 / 78 / 80 | H343 | 8000000000000001 | 7fffffff7ffffffe → ffffffff7fffffff | 1 / 1 | 0,7 | 2 |
| S04 E5 | 79 / 88 / 81 | H349 | 4000000000000002 | ffffffff7fffffff → bfffffff7ffffffd | 1 / 1 | 0,7 | 2 |
| S04 E9 | 83 / 128 / 82 | H355 | 8000000100000002 | bfffffff7ffffffd → bfffffff7ffffffd | 1 / 0 | ∅ | 0 |
| S05 E2 | 86 / 59 / 83 | H375 | 8000000080000001 | 0000000000000003 → 7fffffff7ffffffe | 0 / 1 | 0,1,2,3,4,5,6,7 | 61 |
| S05 E6 | 90 / 99 / 84 | H349 | 4000000000000002 | 7fffffff7ffffffe → 3fffffff7ffffffc | 1 / 1 | 0,7 | 2 |
| S05 E7 | 91 / 109 / 85 | H343 | 8000000000000001 | 3fffffff7ffffffc → bfffffff7ffffffd | 1 / 1 | 0,7 | 2 |
| S05 E9 | 93 / 129 / 86 | H355 | 8000000100000002 | bfffffff7ffffffd → bfffffff7ffffffd | 1 / 0 | ∅ | 0 |
| S06 E3 | 97 / 70 / 87 | C295 L106 | — | 8000000180000001 → 8000000180000001 | 0 / 0 | ∅ | 0 |
| S06 E4 | 98 / 80 / 88 | H343 | 8000000000000001 | 8000000180000001 → 8000000180000001 | 1 / 1 | ∅ | 0 |
| S06 E5 | 99 / 90 / 89 | H349 | 0000000000000000 | 8000000180000001 → 8000000180000001 | 1 / 1 | ∅ | 0 |
| S06 E9 | 103 / 130 / 90 | H355 | 4000000100000000 | 8000000180000001 → 8000000180000001 | 1 / 0 | ∅ | 0 |
| S07 E3 | 107 / 71 / 91 | C295 L106 | — | 8000000180000001 → 8000000180000001 | 0 / 0 | ∅ | 0 |
| S07 E6 | 110 / 101 / 92 | H349 | 0000000000000000 | 8000000180000001 → 8000000180000001 | 1 / 1 | ∅ | 0 |
| S07 E7 | 111 / 111 / 93 | H343 | 8000000000000001 | 8000000180000001 → 8000000180000001 | 1 / 1 | ∅ | 0 |
| S07 E9 | 113 / 131 / 94 | H355 | 4000000100000000 | 8000000180000001 → 8000000180000001 | 1 / 0 | ∅ | 0 |
| S08 E3 | 117 / 72 / 95 | C295 L106 | — | 8000000000000000 → 8000000000000000 | 0 / 0 | ∅ | 0 |
| S08 E8 | 122 / 122 / 96 | C295 L106 | — | 8000000000000000 → 8000000000000000 | 0 / 0 | ∅ | 0 |
| S08 E9 | 123 / 132 / 97 | H355 | 8000000180000001 | 8000000000000000 → 8000000000000000 | 1 / 0 | ∅ | 0 |

两图每图候选 72、实取 30、未取 42、取次 30。S02/S05/S08 每图合计 27/11/16/11。17 次首字赋值覆盖槽 0–7 共 136 字节次，逐操作按前后值核得实变 43 字节次。读取旧首字 20 次，其中 12 次增删、8 次查询。同值赋值 4 次。式值未变时仍分开登记读和写。这里的数值是 C 字段语义与小端模型的计数。

## 六份冻结图样本

每个样本另核夹具、九个实物属性、局部键、实际方向、取次和含尾摘要。B 的九个箭头另从物理行重开。D L370–375、E L117–211 交叉复核两图。下表属性按 E1–E9 顺序给物理行和含尾摘要。箭头按前表对应顺序逐笔核实际端点。

**A · S02**　夹具 L36 478a736c9316。属性 55 3af674ed4348，56 50091dc44754，57 4e31c7391cc6，58 3bd9c21ea769，59 1aa5e3a61727，60 a02cbb0c7640，61 f917bce40a38，62 2059bbc250ea，63 2a80ec0db5d3。四数 9/4/5/4。 [D L370](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/deferred-findings.yaml#L370) [E L117–131](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/evidence.md#L117-L131)。

**A · S05**　夹具 L39 f25d20286012。属性 85 af3bfb9ad8af，86 760561dd3dfd，87 9bb8c14058ab，88 ee0cea825637，89 ebad13b19868，90 a38f6d7d13e5，91 fb8638031a88，92 9e9b457e9cf8，93 928b2d2834f0。四数 9/4/5/4。 [D L371](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/deferred-findings.yaml#L371) [E L133–147](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/evidence.md#L133-L147)。

**A · S08**　夹具 L42 4a951a63e218。属性 115 0e780a94da7a，116 ad5b8251b9ff，117 183cd06ebbbc，118 9a2edbc99236，119 b998799aa122，120 089cd62a5732，121 4a840e9a1afd，122 0cffec4a70ca，123 94025608a955。四数 9/3/6/3。 [D L372](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/deferred-findings.yaml#L372) [E L149–163](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/evidence.md#L149-L163)。

**B · S02**　夹具 L37 e80a5c5a638b。属性 46 4a9eafae6c40，56 d0a96e78b8f5，66 e7baad5bdc2e，76 c8ca040336ca，86 bf4968dee57c，96 c7be29ed6db7，106 52b63a39c077，116 0d8422abbebc，126 c3984e6e9b11。真箭头 44、54、64、74、84、94、104、114、124。四数 9/4/5/4。 [D L373](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/deferred-findings.yaml#L373) [E L165–179](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/evidence.md#L165-L179)。

**B · S05**　夹具 L40 6f78129413d8。属性 49 0e263bd41d54，59 daddd3c28393，69 454490104df5，79 bf5051893b11，89 b7c08c0f8003，99 9fa53e867cf6，109 b763db3c7976，119 2679f9ae1b01，129 c3d8d66e6dc8。真箭头 44、54、64、74、84、94、104、114、124。四数 9/4/5/4。 [D L374](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/deferred-findings.yaml#L374) [E L181–195](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/evidence.md#L181-L195)。

**B · S08**　夹具 L43 d4f8b3073a54。属性 52 d35d3bb84149，62 e2a1e458b640，72 d3c146b79f36，82 edae836b45d8，92 f1bc16864f65，102 96961c7cdbcf，112 65b99e82e230，122 1ee779cf90aa，132 86bd105cf905。真箭头 44、54、64、74、84、94、104、114、124。四数 9/3/6/3。 [D L375](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/deferred-findings.yaml#L375) [E L197–211](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/evidence.md#L197-L211)。

## 正式引文、既有选题与分支对照

仅 E 有六个正式标签。逐字比对每个实物短窗和完整活动定义，保留制表和原始换行。作者及本席各自核 P6=6/6/0。

| 符号 | 固定定义 / 含尾 SHA | 源码短引 / 成品行 | B/LF/CR/TAB / 引文 SHA |
| --- | --- | --- | --- |
| siginitset | [H L358–370](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.h#L358-L370) ba43e9212ebf | [H L361–362](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.h#L361-L362) / [E L49–50](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/evidence.md#L49-L50) | 49/2/0/6 / 03c8b0e9b841 |
| siginitsetinv | [H L372–384](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.h#L372-L384) f37404746bc4 | [H L375–376](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.h#L375-L376) / [E L59–60](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/evidence.md#L59-L60) | 50/2/0/6 / d0f02fee0611 |
| sigaddsetmask | [H L340–344](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.h#L340-L344) 7cfd8dc85ef9 | [H L342–343](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.h#L342-L343) / [E L69–70](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/evidence.md#L69-L70) | 69/2/0/5 / 36adbe0e0b94 |
| sigdelsetmask | [H L346–350](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.h#L346-L350) b9b30d73271d | [H L348–349](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.h#L348-L349) / [E L79–80](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/evidence.md#L79-L80) | 70/2/0/5 / ecc984a3696c |
| sigtestsetmask | [H L352–356](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.h#L352-L356) 4a9e2e5a3dcb | [H L354–355](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.h#L354-L355) / [E L89–90](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/evidence.md#L89-L90) | 83/2/0/5 / 40c5a9c7724b |
| set_current_blocked | [S L1120–1124](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.c#L1120-L1124) 46ac40a240f0 | [S L1122](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.c#L1122) / [E L99](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/evidence.md#L99) | 61/1/0/1 / 5c9f2813b233 |

P4 在固定 lead 030112e58c5a 和旧 exec 1031eea0aeac 的 agent-workspace 文本树分别对完整区分大小写的单词查文件、查所有实命中行。按五个词在 E L308–312 的顺序，当时命中文件数如下。223 的待选编号查找与 157 的已有删除调用可由合同的原位置回开。本批考查同一首字上多编号联合增删与交换顺序后的多位查询。 [C295 L66–85](https://github.com/08822407d/MyOS2/blob/f7e839029ad0/agent-workspace/lead/MYOS2-LEAD-002/295-kernel-signal-mask-word-edits-contract.md#L66-L85) [E L304–314](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/evidence.md#L304-L314)。

| 整词 | lead 命中文件 | exec 命中文件 |
| --- | --- | --- |
| siginitset | 1 | 1 |
| siginitsetinv | 2 | 4 |
| sigaddsetmask | 0 | 0 |
| sigdelsetmask | 1 | 5 |
| sigtestsetmask | 2 | 3 |

| 金丝雀 | 提交 | Blob | 实物行 / 含尾 SHA |
| --- | --- | --- | --- |
| FLAGS | a039d9803ade | 6019436417ad | 41 / cbbe2a0a6613 |
| PANIC | a039d9803ade | 2e9d5b195559 | 79 / fbc05cdd7f27 |
| DIRECT_FLAGS | 265f8a5a04cd | 6019436417ad | 41 / cbbe2a0a6613 |
| DIRECT_PANIC | 265f8a5a04cd | 2e9d5b195559 | 79 / fbc05cdd7f27 |
| OLD_FLAGS | e8e60cd19540 | 69f129d529fe | 40 / c507a180ec1d |
| OLD_PANIC | e8e60cd19540 | a66882bf491d | 79 / 274d8814828a |

## 224 批五笔签时消费的裁定

以固定 exec 1031eea0aeac 重开旧六件。T224 L31–33 对 D224 L42 的既有登记属于 R223 处置，E224 L31–33 对新查的 D、T 原签缺列。T224 L181 指向稍后成形的 E224，其文义是同套导航。M224 L35 冻结表是旁证。下列五笔都由本次实际消费件的元数据与正文分别定位至原签。旧签名键均为 /author_signature/signed_at，原签者均为 MYOS2-LEAD-002-CODEX-EXEC-84，UUID 01a293a2-fa5b-78f0-974c-870a76ac0865，gpt-6.2-sol / max，UNATTESTED。

| 新消费件 | 旧件 / 旧字段 | 消费行含尾 SHA | 原签 / B/LF/CR/TAB / 含尾 SHA | 原签上海时间 | 逐笔处置 |
| --- | --- | --- | --- | --- | --- |
| [T L175](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/kernel-signal-mask-word-edits.md#L175) | [T224 L38](https://github.com/08822407d/MyOS2/blob/1031eea0aeac/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/kernel-fat-first-cluster-fields.md#L38) D_frozen_at | e2d4e791834c | [D224 L417](https://github.com/08822407d/MyOS2/blob/1031eea0aeac/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/deferred-findings.yaml#L417) 290/1/0/0 / 0024dfcd7488 | 2026-12-20T21:41:06.382+08:00 | 签闭依据核同 |
| [E L272](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/evidence.md#L272) | [E224 L36](https://github.com/08822407d/MyOS2/blob/1031eea0aeac/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/evidence.md#L36) D_frozen_at | e2d4e791834c | [D224 L417](https://github.com/08822407d/MyOS2/blob/1031eea0aeac/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/deferred-findings.yaml#L417) 290/1/0/0 / 0024dfcd7488 | 2026-12-20T21:41:06.382+08:00 | 签闭依据核同 |
| [E L273](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/evidence.md#L273) | [E224 L37](https://github.com/08822407d/MyOS2/blob/1031eea0aeac/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/evidence.md#L37) T_frozen_at | 23e3cccd8534 | [T224 L39](https://github.com/08822407d/MyOS2/blob/1031eea0aeac/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/kernel-fat-first-cluster-fields.md#L39) 302/1/0/0 / 84d252809684 | 2026-12-20T21:41:47.116+08:00 | 签闭依据核同 |
| [E L274](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/evidence.md#L274) | [E224 L408](https://github.com/08822407d/MyOS2/blob/1031eea0aeac/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/evidence.md#L408) D 冻结 | 9672e64e1bff | [D224 L417](https://github.com/08822407d/MyOS2/blob/1031eea0aeac/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/deferred-findings.yaml#L417) 290/1/0/0 / 0024dfcd7488 | 2026-12-20T21:41:06.382+08:00 | 签闭依据核同 |
| [E L275](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/evidence.md#L275) | [E224 L408](https://github.com/08822407d/MyOS2/blob/1031eea0aeac/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/evidence.md#L408) T 冻结 | 9672e64e1bff | [T224 L39](https://github.com/08822407d/MyOS2/blob/1031eea0aeac/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/kernel-fat-first-cluster-fields.md#L39) 302/1/0/0 / 84d252809684 | 2026-12-20T21:41:47.116+08:00 | 签闭依据核同 |

D224 的 Blob / 文件 SHA 为 03eb91bfa6d5 / 1610699ef7b1，T224 为 c2f37aa85d85 / a4dc728b4cf8。五笔均核到同一实发提交和作者评论时标 21:44:38（上海），提交时标为 21:44:20。E224 L408 的两个时间在同一消费行分别回到 D224 L417 和 T224 L39。 [D224 L417](https://github.com/08822407d/MyOS2/blob/1031eea0aeac/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/deferred-findings.yaml#L417) [T224 L39](https://github.com/08822407d/MyOS2/blob/1031eea0aeac/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/kernel-fat-first-cluster-fields.md#L39) [224 作者发表回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7887790855)。

224 实际先后为 A 21:36:08.279 → B 21:36:08.393 → FIRST 21:36:28.016 → D 21:41:06.382 → T 21:41:47.116 → E 21:41:47.146 → M 21:41:47.532（上海）。旧首次原笔 48367 B、2010 LF、短摘要 2e3fca213ea3，与 D224 L41 的登记、L416 的 22 项及 I224 L334（AD224 L419）的具名回读一致。首次登记与后续 D、T 各有独立签时。

本席签闭 CORE-KERNEL-FAT-FIRST-CLUSTER-FIELDS-224::R224-01 及 D00-224。当前 T L35 与 E L33 能直接回到 D L377、T L36。R225-01 所涉为本批新技术项的实有登记与冻结账。

## R225-01 · M、T 的 U225 实际登记出处

**本批新增开放文档。** 固定 exec edd14796a535 的 M L43 将本批作者冻结账列为 113/1/75/189，M L119 断言作者已首登 U225-01、签闭数为零，并给出新技术门的内容。T L47 把指定二进制的实际选体归入 U225 的待证范围。这些事实经 D 和首次原笔独立复核成立。C295 L500 要求各消费件能以确切取数键、实物行和含尾摘要重新定位所用事实。 [M L43](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/MANIFEST.md#L43) [M L119](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/MANIFEST.md#L119) [T L47](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/kernel-signal-mask-word-edits.md#L47) [C295 L496–505](https://github.com/08822407d/MyOS2/blob/f7e839029ad0/agent-workspace/lead/MYOS2-LEAD-002/295-kernel-signal-mask-word-edits-contract.md#L496-L505)。

M L28 的 /consumption_index/new_technical_delta 落在 C295 L496。该行写了未首登与恰新增一项两种可能账数，需要用实际登记判定取哪一支。M L25–28 具备 D 的文件版本和签行 D L377，缺本批实际增项、关闭数和冻结账所在的 D L31–34、40、376。T L25–28 对 D 同样只列 L377。T L47 的 H、S、DBG、FLAGS 链接可证明源码与配置候选，缺 U225 原门 /new_technical_gap 的直接定位。两件均无 FIRST225 的实有指纹或原字段入口。D L377 只载该文件的作者身份和签时。E 的 FIRST225 索引在 E 本件成立。

| 消费原笔 / 键 | 消费行 B/LF/CR/TAB / SHA | 应能从消费件直接复开的原物 |
| --- | --- | --- |
| [M L43](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/MANIFEST.md#L43) /ledger_counts/frozen_by_author_225 | 83/1/0/0 / d2dd3c45ee39 | [D L32](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/deferred-findings.yaml#L32) /author_frozen_count，[D L376](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/deferred-findings.yaml#L376) /final_ledger_counts |
| [M L119](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/MANIFEST.md#L119) 首登、增量、作者签闭数和原门 | 273/1/0/0 / ab5cf0d5be43 | [D L31–34](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/deferred-findings.yaml#L31-L34) /author_closed、/author_delta，[D L40](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/deferred-findings.yaml#L40) /new_technical_gap |
| [T L47](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/kernel-signal-mask-word-edits.md#L47) U225 约束的实际选体 | 1149/1/0/0 / ce9d78b7adbb | [D L40](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/deferred-findings.yaml#L40) /new_technical_gap/scope、/evidence_needed、/reopen_when |

| 原物窗口及作用 | B/LF/CR/TAB / 含尾 SHA |
| --- | --- |
| [M L27](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/MANIFEST.md#L27) 本件 source_ranges | 17992/1/0/0 / 88afe16833bd |
| [M L28](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/MANIFEST.md#L28) 本件 consumption_index | 24562/1/0/0 / 79444f132c66 |
| [T L27](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/kernel-signal-mask-word-edits.md#L27) 本件 source_ranges | 15035/1/0/0 / 95935b706084 |
| [T L28](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/kernel-signal-mask-word-edits.md#L28) 本件 consumption_index | 22942/1/0/0 / aa8d037ffd6c |
| [C295 L496](https://github.com/08822407d/MyOS2/blob/f7e839029ad0/agent-workspace/lead/MYOS2-LEAD-002/295-kernel-signal-mask-word-edits-contract.md#L496) 条件与两个可能账数 | 912/1/0/0 / 13df7a347da1 |
| [D L31–34](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/deferred-findings.yaml#L31-L34) 继承、冻结、关闭与增量 | 185/4/0/0 / 0a4893f42f71 |
| [D L40](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/deferred-findings.yaml#L40) 本次实际登记及精确键 | 23533/1/0/0 / f7ae2f8afa7d |
| [D L370–375](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/deferred-findings.yaml#L370-L375) 两图六个实冻样本 | 20184/6/0/0 / 33d1645acade |
| [D L376](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/deferred-findings.yaml#L376) 最终冻结账 | 36/1/0/0 / 3ea92423856f |
| [D L377](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/deferred-findings.yaml#L377) 文件实签 | 290/1/0/0 / 9a4967f10fda |

后继新增补正须从 M 和 T 各自的消费原行定位实际字段。M 可用 D L31–34、40、376 说明继承、增量、作者签闭数和实有冻结账。T 可用 D L40 的已登记范围说明指定构建和同一对象的证据要求。各自给出固定版本、路径、精确键、原行及其含尾摘要，区分合同条件、作者签名与实际登记。另一具名独审从冻结六件及补正重新核同后方可签闭。原件时间与八案数值均已核同。

## 历史签账、旧图与首次技术门

AD224 的实发体 108295 B、790 LF、SHA 短12 a47587bce2f0，内嵌 I224 独审原件 104160 B、705 LF、SHA 短12 ad0304d79eaf。逐原字节唯一匹配，起点从零计 4135 B，外行=内行+85。I224 L338–339 的六列表头 147 B、2feb449037e1，L340–527 的 188 行为 26184 B、7849ca1a2208，末签 L705 为 168 B、a8f1f213ebec。I224 规范身份 MYOS2-LEAD-002-CODEX-REVIEW-224，UUID 01a293b4-afe2-7703-b02f-032955559976，gpt-6.2-astra / max，UNATTESTED。

复开原顺序的 188 个限定 ID、原六列、原签词和 295 的行摘要，逐一比较 D L54–241 的承接。I224 的原词计维持已闭 112、本次签闭 1、维持技术待证 73、本批新增技术待证 1、本批新增开放文档 1。224 作者冻结 112/1/74/187，审后为 113/1/74/188。225 作者新增一项技术首登后冻结 113/1/75/189，作者关闭 0。

| 批 | 原作者冻结 | 当时独审后 | 作者冻结原行 | 原签表窗 | 独审原签及签者 |
| --- | --- | --- | --- | --- | --- |
| 216 | 89/6/66/161 | 94/3/66/163 | D216 L3480 | AD216 L311–473 | [AD216 L477](https://github.com/08822407d/MyOS2/blob/fb4ade2a42e6/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-LIST-RANGE-DEQUEUE-216-review.md#L477) 独审签署　MYOS2-LEAD-002-CODEX-REVIEW-216　01a28fad-39db-7711-809f-7c671135caf1　gpt-6.2-astra / max　UNATTESTED　2026-12-20T03:20:23+08:00。 |
| 217 | 94/3/67/164 | 97/3/67/167 | D217 L25 | AD217 L300–466 | [AD217 L470](https://github.com/08822407d/MyOS2/blob/9f65da6ac127/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-HEADER-FIELDS-217-review.md#L470) 独审签署　MYOS2-LEAD-002-CODEX-REVIEW-217　01a28fe9-4cf1-7fc2-8541-2a74bdca7854　gpt-6.2-astra / max　UNATTESTED　2026-12-20T09:40:06+08:00。 |
| 218 | 97/3/68/168 | 100/3/68/171 | D218 L202 | AD218 L322–492 | [AD218 L496](https://github.com/08822407d/MyOS2/blob/4efb1ded810c/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-MODE-ATTRS-218-review.md#L496) 独审签署　MYOS2-LEAD-002-CODEX-REVIEW-218　01a29147-c70d-79c1-b131-26758a83ae33　gpt-6.2-astra / max　UNATTESTED　2026-12-20T10:48:08+08:00。 |
| 219 | 100/3/69/172 | 103/3/69/175 | D219 L201 | AD219 L254–428 | [AD219 L432](https://github.com/08822407d/MyOS2/blob/4b8a76aaa23b/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-UID-GID-PROJECTIONS-219-review.md#L432) 独审签署　MYOS2-LEAD-002-CODEX-REVIEW-219　01a29183-134b-7ea0-a363-0e6c762cbf00　gpt-6.2-astra / max　UNATTESTED　2026-12-20T11:50:30+08:00。 |
| 220 | 103/3/70/176 | 106/3/70/179 | D220 L33 | AD220 L371–549 | [AD220 L557](https://github.com/08822407d/MyOS2/blob/0de5284423b3/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-NICE-PRIORITY-SCALES-220-review.md#L557) 独审签署　MYOS2-LEAD-002-CODEX-REVIEW-220　01a291be-2b85-7f01-a924-69858d19dd32　gpt-6.2-astra / max　UNATTESTED　2026-12-20T12:56:28+08:00。 |
| 221 | 106/3/71/180 | 109/2/71/182 | D221 L37 | AD221 L373–554 | [AD221 L562](https://github.com/08822407d/MyOS2/blob/2fd93f4a9be7/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221-review.md#L562) 独审签署　MYOS2-LEAD-002-CODEX-REVIEW-221　01a29326-03e4-7ec2-8229-83337870442e　gpt-6.2-astra / max　UNATTESTED　2026-12-20T19:23:54.406+08:00（上海）。 |
| 222 | 109/2/72/183 | 111/1/72/184 | D222 L39 | AD222 L405–588 | [AD222 L738](https://github.com/08822407d/MyOS2/blob/d5076b113920/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-FUNCTION-COORDINATES-222-review.md#L738) 独审签署　MYOS2-LEAD-002-CODEX-REVIEW-222　01a29356-b07e-7b93-a524-53bd4e871786　gpt-6.2-astra / max　UNATTESTED　2026-12-20T20:17:57.450+08:00（上海）。 |
| 223 | 111/1/73/185 | 112/1/73/186 | D223 L39 | AD223 L407–592 | [AD223 L747](https://github.com/08822407d/MyOS2/blob/030112e58c5a/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PENDING-SIGNAL-SELECTION-223-review.md#L747) 独审签署　MYOS2-LEAD-002-CODEX-REVIEW-223　01a29388-0050-7c21-9f0f-dfa86ec67c02　gpt-6.2-astra / max　UNATTESTED　2026-12-20T21:11:26.229+08:00（上海）。 |

R223-01 与 D00-223 已由 I224 L227、525 具名签闭。另回开 223 两图、224 对 223 的 32 个 L1/L4 新旧入口和六份旧新样本，逐条核原属性与补正属性，B 核真箭头。两图的旧、补两版均为每图 72/32/40/32，三个固定样本均为每图 27/12/15/12。224 自己两图各 72/36/36/36，C03/C05/C08 抽样各 27/13/14/13。R222-01 保有前次签闭与固定入口。 [AD224 L312](https://github.com/08822407d/MyOS2/blob/f7e839029ad0/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-FIRST-CLUSTER-FIELDS-224-review.md#L312) [AD224 L610](https://github.com/08822407d/MyOS2/blob/f7e839029ad0/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-FIRST-CLUSTER-FIELDS-224-review.md#L610) [D224 L370–408](https://github.com/08822407d/MyOS2/blob/1031eea0aeac/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/deferred-findings.yaml#L370-L408) [AD223 L270–308](https://github.com/08822407d/MyOS2/blob/030112e58c5a/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PENDING-SIGNAL-SELECTION-223-review.md#L270-L308) [D223 L365–387](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/deferred-findings.yaml#L365-L387) [E223 L227–299](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/evidence.md#L227-L299)。

| 图、旧样本 | D223 原行 / E223 原行 | D224 记录 / E224 记录 | 单图四数 |
| --- | --- | --- | --- |
| A N03 | 389 / 184 | 403 / 243 | 9/4/5/4 |
| A N06 | 390 / 192 | 404 / 249 | 9/5/4/5 |
| A N08 | 391 / 200 | 405 / 255 | 9/3/6/3 |
| B N03 | 392 / 208 | 406 / 261 | 9/4/5/4 |
| B N06 | 393 / 216 | 407 / 267 | 9/5/4/5 |
| B N08 | 394 / 224 | 408 / 273 | 9/3/6/3 |

74 个历史技术门逐键重新解析 51 份首次登记文件。核原门根的各字段类型、值、复合项大小与内容短摘要，核实有签字段、确切根键、嵌套角色和显式布尔值、空值。实测所登记的角色路径合计 300 个、显式布尔/零/空项目 721 个、同级见证 100 个。U214 的 gates 与 U215 的 gate 各重开外层根及 12 份同级见证。U216 的 28 份同级见证可回开，独立首登时标在原件缺列。U217–U224 各六份。U223、U224 各 22 项根字段。

U224 原门保留同一短目录项索引、两半字、size 四字节、原高位、簇号和适用 i_size、写与读回顺序、同一私有对象及另授后他席核验的条件。U225 原门要求取得指定构建的有效宏路由、实际字宽与选体，同一有效稳定对象及左右独立哨兵的原字节、实传掩码、各步读写、先后次序和查询 int。75 条技术记录均维持待证，另一具名实例取得 Owner 另授的相应非敏感原证后按各自原门重核。 [D224 L410–417](https://github.com/08822407d/MyOS2/blob/1031eea0aeac/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/deferred-findings.yaml#L410-L417) [D L40](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/deferred-findings.yaml#L40)。

| 技术限定 ID | 首登文件、确切键与原窗 | 原窗含尾 SHA | D225 行 / 旧 D224 行 / AD224 核回行 | 根字段 / 角色 / 显式零空 / 同级见证 |
| --- | --- | --- | --- | --- |
| CORE-KERNEL-PACKED-BCD-174::U174-01 | OD174 /evidence_boundaries/0 L51–67 | 56456540ca82 | 243/296/345 | 10/3/2/0 |
| CORE-KERNEL-PACKED-BCD-174::U174-02 | OD174 /evidence_boundaries/1 L68–82 | 4777fd42503f | 244/297/346 | 10/3/2/0 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | OD175 /evidence_boundaries/0 L527–546 | f9ae19f9c959 | 245/298/347 | 11/4/2/0 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | OD175 /evidence_boundaries/1 L547–562 | c29f337548a2 | 246/299/348 | 10/3/2/0 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01 | OD176 /evidence_boundaries/0 L474–493 | 81d43d608ab2 | 247/300/349 | 10/3/2/0 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02 | OD176 /evidence_boundaries/1 L494–508 | 3cbbccd83692 | 248/301/350 | 10/3/2/0 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-01 | OD177 /evidence_boundaries/0 L841–875 | 1adf4dc58399 | 249/302/351 | 11/4/2/0 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-02 | OD177 /evidence_boundaries/1 L876–898 | 9202cfcf5af9 | 250/303/352 | 11/4/2/0 |
| MyOS2:178:U178-01 | OD178 /evidence_boundaries/0 L472–506 | 588cf47ee207 | 251/304/353 | 12/4/2/0 |
| MyOS2:178:U178-02 | OD178 /evidence_boundaries/1 L507–540 | a8b895ad6c59 | 252/305/354 | 12/4/2/0 |
| MyOS2:178:U178-03 | OD178 /evidence_boundaries/2 L541–569 | 8cabcfcb68b4 | 253/306/355 | 12/4/2/0 |
| MyOS2:178:U178-04 | OD178 /evidence_boundaries/3 L570–602 | 8660d3953c3f | 254/307/356 | 12/4/2/0 |
| MyOS2:179:U179-01 | OD179 /current_evidence_boundaries/0 L733–773 | b693c5f7f138 | 255/308/357 | 11/4/2/0 |
| MyOS2:179:U179-02 | OD179 /current_evidence_boundaries/1 L774–814 | 731c3e534b2f | 256/309/358 | 11/4/2/0 |
| MyOS2:180:U180-01 | OD180 /new_technical_items/0 L507–545 | 697552d90a76 | 257/310/359 | 11/4/2/0 |
| MyOS2:180:U180-02 | OD180 /new_technical_items/1 L546–568 | 26e503ca2de4 | 258/311/360 | 11/4/2/0 |
| MyOS2:181:U181-01 | OD181 /new_technical_gaps/0 L799–853 | 1ec50249dd4a | 259/312/361 | 12/4/2/0 |
| MyOS2:181:U181-02 | OD181 /new_technical_gaps/1 L854–904 | 589d566503fe | 260/313/362 | 11/4/2/0 |
| MyOS2:182:U182-01 | OD182 /new_technical_gaps/0 L777–793 | 2b2c5cde6d76 | 261/314/363 | 11/4/2/0 |
| MyOS2:182:U182-02 | OD182 /new_technical_gaps/1 L794–809 | 111b38787c92 | 262/315/364 | 11/4/2/0 |
| MyOS2:183:U183-01 | OD183 /new_technical_gaps/0 L736–754 | 416366a97e86 | 263/316/365 | 11/4/2/0 |
| MyOS2:183:U183-02 | OD183 /new_technical_gaps/1 L755–770 | f4db8f7a5d4a | 264/317/366 | 11/4/2/0 |
| MyOS2:184:U184-01 | OD184 /new_technical_gaps/0 L1088–1098 | f067e1e05d03 | 265/318/367 | 11/4/2/0 |
| MyOS2:184:U184-02 | OD184 /new_technical_gaps/1 L1099–1109 | ecd7329838b4 | 266/319/368 | 11/4/2/0 |
| MyOS2:184:U184-03 | OD184 /new_technical_gaps/2 L1110–1120 | 7955c3a7a7f2 | 267/320/369 | 11/4/2/0 |
| MyOS2:185:U185-01 | OD185 /new_technical_gaps/0 L1869–1892 | bcd81c7cf655 | 268/321/370 | 11/4/2/0 |
| MyOS2:185:U185-02 | OD185 /new_technical_gaps/1 L1893–1908 | 3e5c74b88cf8 | 269/322/371 | 11/4/2/0 |
| MyOS2:186:U186-01 | OD186 /new_technical_gaps/0 L3733–3748 | 559cc037ee23 | 270/323/372 | 11/4/2/0 |
| MyOS2:186:U186-02 | OD186 /new_technical_gaps/1 L3749–3764 | 742018361e7a | 271/324/373 | 11/4/2/0 |
| MyOS2:186:U186-03 | OD186 /new_technical_gaps/2 L3765–3781 | deff99067b86 | 272/325/374 | 11/4/2/0 |
| MyOS2:187:U187-01 | OD187 /new_technical_gaps/0 L908–923 | 171c4102cb71 | 273/326/375 | 11/4/2/0 |
| MyOS2:187:U187-02 | OD187 /new_technical_gaps/1 L924–939 | 7017848c1caf | 274/327/376 | 11/4/2/0 |
| MyOS2:188:U188-01 | OD188 /new_technical_gaps/0 L930–940 | 61798bf7a2ff | 275/328/377 | 11/4/2/0 |
| MyOS2:188:U188-02 | OD188 /new_technical_gaps/1 L941–951 | 52a8c694e7f2 | 276/329/378 | 11/4/2/0 |
| MyOS2:189:U189-01 | OD189 /new_technical_gaps/0 L2126–2160 | 7d91989865cc | 277/330/379 | 11/4/2/0 |
| MyOS2:189:U189-02 | OD189 /new_technical_gaps/1 L2161–2189 | 1bdccdb849c3 | 278/331/380 | 11/4/2/0 |
| MyOS2:190:U190-01 | OD190 /new_technical_gaps/0 L913–928 | cf4b5504dec9 | 279/332/381 | 11/4/2/0 |
| MyOS2:190:U190-02 | OD190 /new_technical_gaps/1 L929–943 | e1e5e305c849 | 280/333/382 | 11/4/2/0 |
| MyOS2:191:U191-01 | OD191 /new_technical_gaps/0 L1920–1936 | b6d773508bb7 | 281/334/383 | 11/4/2/0 |
| MyOS2:191:U191-02 | OD191 /new_technical_gaps/1 L1937–1951 | a0a4c1a9adc5 | 282/335/384 | 11/4/2/0 |
| MyOS2:192:U192-01 | OD192 /new_technical_gaps/0 L3353–3399 | 61ecd11e0dca | 283/336/385 | 11/4/2/0 |
| MyOS2:192:U192-02 | OD192 /new_technical_gaps/1 L3400–3434 | e9505acc85e7 | 284/337/386 | 11/4/2/0 |
| MyOS2:193:U193-01 | OD193 /new_technical_gaps/0 L266–266 | a9a5c78a2bc6 | 285/338/387 | 11/4/2/0 |
| MyOS2:194:U194-01 | OD194 /new_technical_gaps/0 L315–315 | 68bcd3d05fbc | 286/339/388 | 11/4/2/0 |
| MyOS2:195:U195-01 | OD195 /new_technical_gaps/0 L233–233 | 3ac724bd08d8 | 287/340/389 | 11/4/2/0 |
| MyOS2:196:U196-01 | OD196 /new_technical_gaps/0 L175–175 | 93e9c6b2e554 | 288/341/390 | 11/4/2/0 |
| MyOS2:197:U197-01 | OD197 /new_technical_gaps/0 L252–252 | 44a31fb5f001 | 289/342/391 | 12/4/2/0 |
| MyOS2:198:U198-01 | OD198 /new_technical_gaps/0 L418–418 | 9850985475bc | 290/343/392 | 14/4/2/0 |
| MyOS2:199:U199-01 | OD199 /new_technical_gaps/0 L170–170 | 48c16976fc83 | 291/344/393 | 13/4/40/0 |
| MyOS2:200:U200-01 | OD200 /new_technical_gaps/0 L166–166 | cbcc3514c58f | 292/345/394 | 9/5/2/0 |
| MyOS2:201:U201-01 | OD201 /new_technical_gaps/0 L174–174 | c6c452515dd3 | 293/346/395 | 10/5/2/0 |
| MyOS2:202:U202-01 | OD202 /new_technical_gaps/0 L148–148 | 871cf9a129ed | 294/347/396 | 9/6/2/0 |
| MyOS2:203:U203-01 | OD203 /new_technical_gaps/0 L152–152 | e3c29607255d | 295/348/397 | 11/7/12/0 |
| MyOS2:204:U204-01 | OD204 /new_technical_gaps/0 L158–158 | 84abf0e32ef0 | 296/349/398 | 12/7/106/0 |
| MyOS2:205:U205-01 | OD205 /new_technical_gaps/0 L167–167 | e8652db29612 | 297/350/399 | 12/7/124/0 |
| MyOS2:206:U206-01 | OD206 /new_technical_gaps/0 L683–683 | 7e915d0869d8 | 298/351/400 | 12/7/24/0 |
| MyOS2:207:U207-01 | OD207 /new_technical_gaps/0 L1209–1328 | 8ed20b9ab9c6 | 299/352/401 | 10/6/2/0 |
| MyOS2:208:U208-01 | OD208 /history_records/129 L5841–5841 | dfd7258f4f33 | 300/353/402 | 10/6/2/0 |
| MyOS2:209:U209-01 | OD209 /new_technical_gaps/0 L1210–1210 | 3e8e152ad43e | 301/354/403 | 9/6/2/0 |
| MyOS2:210:U210-01 | OD210 /new_technical_gaps/0 L187–187 | dc942d988a7c | 302/355/404 | 10/6/56/0 |
| MyOS2:211:U211-01 | OD211 /new_technical_gap L201–201 | 21e8c5561356 | 303/356/405 | 10/5/179/0 |
| MyOS2:212:U212-01 | OD212 /new_technical_gap L505–505 | 619b032fd771 | 304/357/406 | 11/6/5/0 |
| MyOS2:213:U213-01 | OD213 /new_technical_gap L1976–1976 | 3bf4e4068767 | 305/358/407 | 10/6/55/0 |
| MyOS2:214:U214-01 | OD214 /new_technical_gap/gates L3200–3200 | 7c7ff8eb5892 | 306/359/408 | 10/5/3/12 |
| MyOS2:215:U215-01 | D215 /new_technical_gap/gate L4917–4917 | 694ff0864d25 | 307/360/409 | 10/5/3/12 |
| MyOS2:216:U216-01 | D216 /new_technical_gap L3735–3735 | f5251389869a | 308/361/410 | 11/0/0/28 |
| MyOS2:217:U217-01 | D217 /new_technical_gap L117–117 | 7bfa733e546e | 309/362/411 | 14/0/0/6 |
| MyOS2:218:U218-01 | D218 /new_technical_gap L461–461 | 4f0134a95f8c | 310/363/412 | 15/5/0/6 |
| MyOS2:219:U219-01 | D219 /new_technical_gap L469–469 | c4fbd28055fc | 311/364/413 | 15/0/0/6 |
| MyOS2:220:U220-01 | D220 /new_technical_gap L118–118 | 1f37f2fb67bd | 312/365/414 | 15/0/0/6 |
| MyOS2:221:U221-01 | D221 /new_technical_gap L302–302 | f2f9f8742b97 | 313/366/415 | 20/0/0/6 |
| MyOS2:222:U222-01 | D222 /new_technical_gap L367–367 | 83d85f2133a7 | 314/367/416 | 20/0/0/6 |
| MyOS2:223:U223-01 | D223 /new_technical_gap L395–395 | 7aa15f6b03a5 | 315/368/417 | 22/6/3/6 |
| MyOS2:224:U224-01 | D224 /new_technical_gap L416–416 | 6e3d503a5491 | 316/416/611 | 22/3/3/6 |

## 225 本席逐项签词

列四给 I224 内行与 AD224 外行，原六列可由列六的含尾摘要定位并复开。列五对应 D225 对该旧项的承接，技术条目另给上表的首登原门。末两行是新登记。本人维持文档已闭 113，签闭 1，维持技术待证 74，本批新增技术待证 1，新开文档 1。

| 限定 ID | 本席签词 | 旧词或归属 | I224 / AD224 | D225 或本审 | 技术初门或文档原笔 |
| --- | --- | --- | --- | --- | --- |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-01 | 维持已闭 | 维持已闭 | 340 / 425 | 54 | I224 L340 六列原签，aa6abc7ea4fb |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-02 | 维持已闭 | 维持已闭 | 341 / 426 | 55 | I224 L341 六列原签，21b8a27c719c |
| CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173::R173-01 | 维持已闭 | 维持已闭 | 342 / 427 | 56 | I224 L342 六列原签，caf2069ecdde |
| CORE-KERNEL-PACKED-BCD-174::R174-01 | 维持已闭 | 维持已闭 | 343 / 428 | 57 | I224 L343 六列原签，a33ae5721891 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-01 | 维持已闭 | 维持已闭 | 344 / 429 | 58 | I224 L344 六列原签，e87d9830a175 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-02 | 维持已闭 | 维持已闭 | 345 / 430 | 59 | I224 L345 六列原签，62e94a7d9900 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-01 | 维持已闭 | 维持已闭 | 346 / 431 | 60 | I224 L346 六列原签，94ad14f6fca2 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-02 | 维持已闭 | 维持已闭 | 347 / 432 | 61 | I224 L347 六列原签，9076776afeff |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-01 | 维持已闭 | 维持已闭 | 348 / 433 | 62 | I224 L348 六列原签，7e8f21dae6cc |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-02 | 维持已闭 | 维持已闭 | 349 / 434 | 63 | I224 L349 六列原签，d59b65fc23a8 |
| CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183::R183-01 | 维持已闭 | 维持已闭 | 350 / 435 | 64 | I224 L350 六列原签，0acdcc74a46a |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-01 | 维持已闭 | 维持已闭 | 351 / 436 | 65 | I224 L351 六列原签，0b8760e0f5a1 |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-02 | 维持已闭 | 维持已闭 | 352 / 437 | 66 | I224 L352 六列原签，48eee078be26 |
| CORE-KERNEL-ERRNO-NAME-LOOKUP-185::R185-01 | 维持已闭 | 维持已闭 | 353 / 438 | 67 | I224 L353 六列原签，5aa3b89e2322 |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-01 | 维持已闭 | 维持已闭 | 354 / 439 | 68 | I224 L354 六列原签，a82c4a25c5d2 |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-02 | 维持已闭 | 维持已闭 | 355 / 440 | 69 | I224 L355 六列原签，fc94bc9bb6f8 |
| CORE-KERNEL-FAT-ALIAS-CHECKSUM-187::R187-01 | 维持已闭 | 维持已闭 | 356 / 441 | 70 | I224 L356 六列原签，d20c5ab3bdc7 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-01 | 维持已闭 | 维持已闭 | 357 / 442 | 71 | I224 L357 六列原签，d374c2a7ed3f |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-02 | 维持已闭 | 维持已闭 | 358 / 443 | 72 | I224 L358 六列原签，a664ce6c4e1a |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-03 | 维持已闭 | 维持已闭 | 359 / 444 | 73 | I224 L359 六列原签，b9d2cb3e26c2 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-01 | 维持已闭 | 维持已闭 | 360 / 445 | 74 | I224 L360 六列原签，9fb26a7e64c4 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-02 | 维持已闭 | 维持已闭 | 361 / 446 | 75 | I224 L361 六列原签，77e080e38044 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-03 | 维持已闭 | 维持已闭 | 362 / 447 | 76 | I224 L362 六列原签，e46c204308ac |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-01 | 维持已闭 | 维持已闭 | 363 / 448 | 77 | I224 L363 六列原签，fdf272b0b235 |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-02 | 维持已闭 | 维持已闭 | 364 / 449 | 78 | I224 L364 六列原签，d0212dc71332 |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-01 | 维持已闭 | 维持已闭 | 365 / 450 | 79 | I224 L365 六列原签，fefa03ad1cca |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-02 | 维持已闭 | 维持已闭 | 366 / 451 | 80 | I224 L366 六列原签，cf2dd0fb6e35 |
| CORE-KERNEL-ATA-FLUSH-CAPABILITY-193::R193-01 | 维持已闭 | 维持已闭 | 367 / 452 | 81 | I224 L367 六列原签，dc1984e78cb1 |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-01 | 维持已闭 | 维持已闭 | 368 / 453 | 82 | I224 L368 六列原签，50123444e662 |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-02 | 维持已闭 | 维持已闭 | 369 / 454 | 83 | I224 L369 六列原签，edcb9182efbf |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-01 | 维持已闭 | 维持已闭 | 370 / 455 | 84 | I224 L370 六列原签，1884b58d96d5 |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-02 | 维持已闭 | 维持已闭 | 371 / 456 | 85 | I224 L371 六列原签，f34b024793da |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-01 | 维持已闭 | 维持已闭 | 372 / 457 | 86 | I224 L372 六列原签，cf2f6d6c7ea4 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-02 | 维持已闭 | 维持已闭 | 373 / 458 | 87 | I224 L373 六列原签，625cc8545ad7 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-03 | 维持已闭 | 维持已闭 | 374 / 459 | 88 | I224 L374 六列原签，8e9a7cb34605 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-01 | 维持已闭 | 维持已闭 | 375 / 460 | 89 | I224 L375 六列原签，11f730b8596c |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-02 | 维持已闭 | 维持已闭 | 376 / 461 | 90 | I224 L376 六列原签，e88d725e94b0 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-03 | 维持已闭 | 维持已闭 | 377 / 462 | 91 | I224 L377 六列原签，2e35f5dad357 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-04 | 维持已闭 | 维持已闭 | 378 / 463 | 92 | I224 L378 六列原签，ee4266595a4b |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-05 | 维持已闭 | 维持已闭 | 379 / 464 | 93 | I224 L379 六列原签，b45e6c52dd1e |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-01 | 维持已闭 | 维持已闭 | 380 / 465 | 94 | I224 L380 六列原签，4b4f21a4cf9b |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-02 | 维持已闭 | 维持已闭 | 381 / 466 | 95 | I224 L381 六列原签，34a633fae705 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-03 | 维持已闭 | 维持已闭 | 382 / 467 | 96 | I224 L382 六列原签，e607cc88017a |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-04 | 维持已闭 | 维持已闭 | 383 / 468 | 97 | I224 L383 六列原签，432934f742e2 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-01 | 维持已闭 | 维持已闭 | 384 / 469 | 98 | I224 L384 六列原签，07491c01982c |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-02 | 维持已闭 | 维持已闭 | 385 / 470 | 99 | I224 L385 六列原签，fa3b53d4e4c3 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-03 | 维持已闭 | 维持已闭 | 386 / 471 | 100 | I224 L386 六列原签，de49a87e8fd1 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-04 | 维持已闭 | 维持已闭 | 387 / 472 | 101 | I224 L387 六列原签，776c3caf4e82 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-05 | 维持已闭 | 维持已闭 | 388 / 473 | 102 | I224 L388 六列原签，ed1051e1ec05 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-01 | 维持已闭 | 维持已闭 | 389 / 474 | 103 | I224 L389 六列原签，5a6512c1f0a5 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-02 | 维持已闭 | 维持已闭 | 390 / 475 | 104 | I224 L390 六列原签，b8f4ec95f51f |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-03 | 维持已闭 | 维持已闭 | 391 / 476 | 105 | I224 L391 六列原签，d24c65277813 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-04 | 维持已闭 | 维持已闭 | 392 / 477 | 106 | I224 L392 六列原签，a5c854aa961f |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-01 | 维持已闭 | 维持已闭 | 393 / 478 | 107 | I224 L393 六列原签，df21c150e58f |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-02 | 维持已闭 | 维持已闭 | 394 / 479 | 108 | I224 L394 六列原签，7ff4c93eb70f |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-03 | 维持已闭 | 维持已闭 | 395 / 480 | 109 | I224 L395 六列原签，2c103e03f39b |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-04 | 维持已闭 | 维持已闭 | 396 / 481 | 110 | I224 L396 六列原签，00fb478ccab3 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-05 | 维持已闭 | 维持已闭 | 397 / 482 | 111 | I224 L397 六列原签，1c0f10924c00 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-01 | 维持已闭 | 维持已闭 | 398 / 483 | 112 | I224 L398 六列原签，b8289a9ce1f7 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-02 | 维持已闭 | 维持已闭 | 399 / 484 | 113 | I224 L399 六列原签，f9596409f689 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-03 | 维持已闭 | 维持已闭 | 400 / 485 | 114 | I224 L400 六列原签，031022143beb |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-01 | 维持已闭 | 维持已闭 | 401 / 486 | 115 | I224 L401 六列原签，bec8a62312e3 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-02 | 维持已闭 | 维持已闭 | 402 / 487 | 116 | I224 L402 六列原签，f5614ee8da7c |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-03 | 维持已闭 | 维持已闭 | 403 / 488 | 117 | I224 L403 六列原签，e31a064ae385 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-04 | 维持已闭 | 维持已闭 | 404 / 489 | 118 | I224 L404 六列原签，4765332ff5ac |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-05 | 维持已闭 | 维持已闭 | 405 / 490 | 119 | I224 L405 六列原签，a19547b0741c |
| CORE-KERNEL-CPU-CAPABILITY-WORDS-204::R204-01 | 维持已闭 | 维持已闭 | 406 / 491 | 120 | I224 L406 六列原签，10b66dfa4bca |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-01 | 维持已闭 | 维持已闭 | 407 / 492 | 121 | I224 L407 六列原签，5704f6d5bf78 |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-02 | 维持已闭 | 维持已闭 | 408 / 493 | 122 | I224 L408 六列原签，2f692f963c59 |
| CORE-KERNEL-PACKED-BCD-174::U174-01 | 维持技术待证 | 维持技术待证 | 409 / 494 | 123 | OD174 /evidence_boundaries/0 L51–67，56456540ca82，I224 eb2c2029c9aa |
| CORE-KERNEL-PACKED-BCD-174::U174-02 | 维持技术待证 | 维持技术待证 | 410 / 495 | 124 | OD174 /evidence_boundaries/1 L68–82，4777fd42503f，I224 107d22bcc23d |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | 维持技术待证 | 维持技术待证 | 411 / 496 | 125 | OD175 /evidence_boundaries/0 L527–546，f9ae19f9c959，I224 c7b1a832bb18 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | 维持技术待证 | 维持技术待证 | 412 / 497 | 126 | OD175 /evidence_boundaries/1 L547–562，c29f337548a2，I224 9325a8421609 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01 | 维持技术待证 | 维持技术待证 | 413 / 498 | 127 | OD176 /evidence_boundaries/0 L474–493，81d43d608ab2，I224 45c0e1e5f985 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02 | 维持技术待证 | 维持技术待证 | 414 / 499 | 128 | OD176 /evidence_boundaries/1 L494–508，3cbbccd83692，I224 8d114210b276 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-01 | 维持技术待证 | 维持技术待证 | 415 / 500 | 129 | OD177 /evidence_boundaries/0 L841–875，1adf4dc58399，I224 fc0e1c0d3632 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-02 | 维持技术待证 | 维持技术待证 | 416 / 501 | 130 | OD177 /evidence_boundaries/1 L876–898，9202cfcf5af9，I224 20bf3eadd936 |
| MyOS2:178:U178-01 | 维持技术待证 | 维持技术待证 | 417 / 502 | 131 | OD178 /evidence_boundaries/0 L472–506，588cf47ee207，I224 3a2bdec3f63b |
| MyOS2:178:U178-02 | 维持技术待证 | 维持技术待证 | 418 / 503 | 132 | OD178 /evidence_boundaries/1 L507–540，a8b895ad6c59，I224 eba51dcb08e2 |
| MyOS2:178:U178-03 | 维持技术待证 | 维持技术待证 | 419 / 504 | 133 | OD178 /evidence_boundaries/2 L541–569，8cabcfcb68b4，I224 645683537ba3 |
| MyOS2:178:U178-04 | 维持技术待证 | 维持技术待证 | 420 / 505 | 134 | OD178 /evidence_boundaries/3 L570–602，8660d3953c3f，I224 a057f691a05a |
| MyOS2:179:U179-01 | 维持技术待证 | 维持技术待证 | 421 / 506 | 135 | OD179 /current_evidence_boundaries/0 L733–773，b693c5f7f138，I224 33b9a53f1856 |
| MyOS2:179:U179-02 | 维持技术待证 | 维持技术待证 | 422 / 507 | 136 | OD179 /current_evidence_boundaries/1 L774–814，731c3e534b2f，I224 7d58fed40524 |
| MyOS2:180:U180-01 | 维持技术待证 | 维持技术待证 | 423 / 508 | 137 | OD180 /new_technical_items/0 L507–545，697552d90a76，I224 b61f6d469296 |
| MyOS2:180:U180-02 | 维持技术待证 | 维持技术待证 | 424 / 509 | 138 | OD180 /new_technical_items/1 L546–568，26e503ca2de4，I224 18453b88aa81 |
| MyOS2:181:U181-01 | 维持技术待证 | 维持技术待证 | 425 / 510 | 139 | OD181 /new_technical_gaps/0 L799–853，1ec50249dd4a，I224 c59d6134c344 |
| MyOS2:181:U181-02 | 维持技术待证 | 维持技术待证 | 426 / 511 | 140 | OD181 /new_technical_gaps/1 L854–904，589d566503fe，I224 51600393a440 |
| MyOS2:182:U182-01 | 维持技术待证 | 维持技术待证 | 427 / 512 | 141 | OD182 /new_technical_gaps/0 L777–793，2b2c5cde6d76，I224 0e9d32b15d9c |
| MyOS2:182:U182-02 | 维持技术待证 | 维持技术待证 | 428 / 513 | 142 | OD182 /new_technical_gaps/1 L794–809，111b38787c92，I224 33d515188cb4 |
| MyOS2:183:U183-01 | 维持技术待证 | 维持技术待证 | 429 / 514 | 143 | OD183 /new_technical_gaps/0 L736–754，416366a97e86，I224 0089b1b2a608 |
| MyOS2:183:U183-02 | 维持技术待证 | 维持技术待证 | 430 / 515 | 144 | OD183 /new_technical_gaps/1 L755–770，f4db8f7a5d4a，I224 978a09d47d60 |
| MyOS2:184:U184-01 | 维持技术待证 | 维持技术待证 | 431 / 516 | 145 | OD184 /new_technical_gaps/0 L1088–1098，f067e1e05d03，I224 a61276300d6e |
| MyOS2:184:U184-02 | 维持技术待证 | 维持技术待证 | 432 / 517 | 146 | OD184 /new_technical_gaps/1 L1099–1109，ecd7329838b4，I224 ff5eae979ae6 |
| MyOS2:184:U184-03 | 维持技术待证 | 维持技术待证 | 433 / 518 | 147 | OD184 /new_technical_gaps/2 L1110–1120，7955c3a7a7f2，I224 be51cb302151 |
| MyOS2:185:U185-01 | 维持技术待证 | 维持技术待证 | 434 / 519 | 148 | OD185 /new_technical_gaps/0 L1869–1892，bcd81c7cf655，I224 4aa39c73abed |
| MyOS2:185:U185-02 | 维持技术待证 | 维持技术待证 | 435 / 520 | 149 | OD185 /new_technical_gaps/1 L1893–1908，3e5c74b88cf8，I224 f29a766bd645 |
| MyOS2:186:U186-01 | 维持技术待证 | 维持技术待证 | 436 / 521 | 150 | OD186 /new_technical_gaps/0 L3733–3748，559cc037ee23，I224 7f1a927da803 |
| MyOS2:186:U186-02 | 维持技术待证 | 维持技术待证 | 437 / 522 | 151 | OD186 /new_technical_gaps/1 L3749–3764，742018361e7a，I224 fdc16e7b2a72 |
| MyOS2:186:U186-03 | 维持技术待证 | 维持技术待证 | 438 / 523 | 152 | OD186 /new_technical_gaps/2 L3765–3781，deff99067b86，I224 c778924ea706 |
| MyOS2:187:U187-01 | 维持技术待证 | 维持技术待证 | 439 / 524 | 153 | OD187 /new_technical_gaps/0 L908–923，171c4102cb71，I224 eb0074962007 |
| MyOS2:187:U187-02 | 维持技术待证 | 维持技术待证 | 440 / 525 | 154 | OD187 /new_technical_gaps/1 L924–939，7017848c1caf，I224 597f12ee2583 |
| MyOS2:188:U188-01 | 维持技术待证 | 维持技术待证 | 441 / 526 | 155 | OD188 /new_technical_gaps/0 L930–940，61798bf7a2ff，I224 c07df81610d2 |
| MyOS2:188:U188-02 | 维持技术待证 | 维持技术待证 | 442 / 527 | 156 | OD188 /new_technical_gaps/1 L941–951，52a8c694e7f2，I224 067898799631 |
| MyOS2:189:U189-01 | 维持技术待证 | 维持技术待证 | 443 / 528 | 157 | OD189 /new_technical_gaps/0 L2126–2160，7d91989865cc，I224 425141b94229 |
| MyOS2:189:U189-02 | 维持技术待证 | 维持技术待证 | 444 / 529 | 158 | OD189 /new_technical_gaps/1 L2161–2189，1bdccdb849c3，I224 4165178dc901 |
| MyOS2:190:U190-01 | 维持技术待证 | 维持技术待证 | 445 / 530 | 159 | OD190 /new_technical_gaps/0 L913–928，cf4b5504dec9，I224 204aab63db6a |
| MyOS2:190:U190-02 | 维持技术待证 | 维持技术待证 | 446 / 531 | 160 | OD190 /new_technical_gaps/1 L929–943，e1e5e305c849，I224 4a7e7763aae1 |
| MyOS2:191:U191-01 | 维持技术待证 | 维持技术待证 | 447 / 532 | 161 | OD191 /new_technical_gaps/0 L1920–1936，b6d773508bb7，I224 b1ae3edebbd6 |
| MyOS2:191:U191-02 | 维持技术待证 | 维持技术待证 | 448 / 533 | 162 | OD191 /new_technical_gaps/1 L1937–1951，a0a4c1a9adc5，I224 698616b54953 |
| MyOS2:192:U192-01 | 维持技术待证 | 维持技术待证 | 449 / 534 | 163 | OD192 /new_technical_gaps/0 L3353–3399，61ecd11e0dca，I224 e2a72f58d6ff |
| MyOS2:192:U192-02 | 维持技术待证 | 维持技术待证 | 450 / 535 | 164 | OD192 /new_technical_gaps/1 L3400–3434，e9505acc85e7，I224 ab2ff9517d73 |
| MyOS2:193:U193-01 | 维持技术待证 | 维持技术待证 | 451 / 536 | 165 | OD193 /new_technical_gaps/0 L266–266，a9a5c78a2bc6，I224 0427b297b8d8 |
| MyOS2:194:U194-01 | 维持技术待证 | 维持技术待证 | 452 / 537 | 166 | OD194 /new_technical_gaps/0 L315–315，68bcd3d05fbc，I224 814364c04e06 |
| MyOS2:195:U195-01 | 维持技术待证 | 维持技术待证 | 453 / 538 | 167 | OD195 /new_technical_gaps/0 L233–233，3ac724bd08d8，I224 ace90df6c7df |
| MyOS2:196:U196-01 | 维持技术待证 | 维持技术待证 | 454 / 539 | 168 | OD196 /new_technical_gaps/0 L175–175，93e9c6b2e554，I224 e5b0ae8d8583 |
| MyOS2:197:U197-01 | 维持技术待证 | 维持技术待证 | 455 / 540 | 169 | OD197 /new_technical_gaps/0 L252–252，44a31fb5f001，I224 f4516c8edb59 |
| MyOS2:198:U198-01 | 维持技术待证 | 维持技术待证 | 456 / 541 | 170 | OD198 /new_technical_gaps/0 L418–418，9850985475bc，I224 67f7b7257676 |
| MyOS2:199:U199-01 | 维持技术待证 | 维持技术待证 | 457 / 542 | 171 | OD199 /new_technical_gaps/0 L170–170，48c16976fc83，I224 ec472f7a5cb9 |
| MyOS2:200:U200-01 | 维持技术待证 | 维持技术待证 | 458 / 543 | 172 | OD200 /new_technical_gaps/0 L166–166，cbcc3514c58f，I224 f48311dec8bf |
| MyOS2:201:U201-01 | 维持技术待证 | 维持技术待证 | 459 / 544 | 173 | OD201 /new_technical_gaps/0 L174–174，c6c452515dd3，I224 187e969b68ce |
| MyOS2:202:U202-01 | 维持技术待证 | 维持技术待证 | 460 / 545 | 174 | OD202 /new_technical_gaps/0 L148–148，871cf9a129ed，I224 6f28864ac06d |
| MyOS2:203:U203-01 | 维持技术待证 | 维持技术待证 | 461 / 546 | 175 | OD203 /new_technical_gaps/0 L152–152，e3c29607255d，I224 447d37205e3e |
| MyOS2:204:U204-01 | 维持技术待证 | 维持技术待证 | 462 / 547 | 176 | OD204 /new_technical_gaps/0 L158–158，84abf0e32ef0，I224 8f3e14e701f2 |
| MyOS2:205:U205-01 | 维持技术待证 | 维持技术待证 | 463 / 548 | 177 | OD205 /new_technical_gaps/0 L167–167，e8652db29612，I224 8c8548b47d9a |
| MyOS2:206:U206-01 | 维持技术待证 | 维持技术待证 | 464 / 549 | 178 | OD206 /new_technical_gaps/0 L683–683，7e915d0869d8，I224 3f301e2c313d |
| MyOS2:207:U207-01 | 维持技术待证 | 维持技术待证 | 465 / 550 | 179 | OD207 /new_technical_gaps/0 L1209–1328，8ed20b9ab9c6，I224 aae42c6f56ea |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-01 | 维持已闭 | 维持已闭 | 466 / 551 | 180 | I224 L466 六列原签，cd64fe15d6c7 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-02 | 维持已闭 | 维持已闭 | 467 / 552 | 181 | I224 L467 六列原签，ccdaf8007240 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-03 | 维持已闭 | 维持已闭 | 468 / 553 | 182 | I224 L468 六列原签，3c756fb5d221 |
| MyOS2:208:U208-01 | 维持技术待证 | 维持技术待证 | 469 / 554 | 183 | OD208 /history_records/129 L5841–5841，dfd7258f4f33，I224 9a827ef68302 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-01 | 维持已闭 | 维持已闭 | 470 / 555 | 184 | I224 L470 六列原签，54d15e1fcaea |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-02 | 维持已闭 | 维持已闭 | 471 / 556 | 185 | I224 L471 六列原签，140deabf5352 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-03 | 维持已闭 | 维持已闭 | 472 / 557 | 186 | I224 L472 六列原签，37e0ac2347b2 |
| MyOS2:209:U209-01 | 维持技术待证 | 维持技术待证 | 473 / 558 | 187 | OD209 /new_technical_gaps/0 L1210–1210，3e8e152ad43e，I224 cc3187094069 |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-01 | 维持已闭 | 维持已闭 | 474 / 559 | 188 | I224 L474 六列原签，f34c530a0f88 |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-02 | 维持已闭 | 维持已闭 | 475 / 560 | 189 | I224 L475 六列原签，79d90cdbe35f |
| MyOS2:210:U210-01 | 维持技术待证 | 维持技术待证 | 476 / 561 | 190 | OD210 /new_technical_gaps/0 L187–187，dc942d988a7c，I224 045028e6065d |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-01 | 维持已闭 | 维持已闭 | 477 / 562 | 191 | I224 L477 六列原签，6bf9e75a00eb |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-02 | 维持已闭 | 维持已闭 | 478 / 563 | 192 | I224 L478 六列原签，4b6c95cfa363 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-03 | 维持已闭 | 维持已闭 | 479 / 564 | 193 | I224 L479 六列原签，9670c1b059ef |
| MyOS2:211:U211-01 | 维持技术待证 | 维持技术待证 | 480 / 565 | 194 | OD211 /new_technical_gap L201–201，21e8c5561356，I224 d92daf016079 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-01 | 维持已闭 | 维持已闭 | 481 / 566 | 195 | I224 L481 六列原签，3fbe076cd62d |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-02 | 维持已闭 | 维持已闭 | 482 / 567 | 196 | I224 L482 六列原签，0ee39cde3cc8 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-03 | 维持已闭 | 维持已闭 | 483 / 568 | 197 | I224 L483 六列原签，e42db4372522 |
| MyOS2:212:U212-01 | 维持技术待证 | 维持技术待证 | 484 / 569 | 198 | OD212 /new_technical_gap L505–505，619b032fd771，I224 97339367ef6b |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-01 | 维持已闭 | 维持已闭 | 485 / 570 | 199 | I224 L485 六列原签，b56f20728eb9 |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-02 | 维持已闭 | 维持已闭 | 486 / 571 | 200 | I224 L486 六列原签，941e73e79fb0 |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-03 | 维持已闭 | 维持已闭 | 487 / 572 | 201 | I224 L487 六列原签，380c334427e8 |
| MyOS2:213:U213-01 | 维持技术待证 | 维持技术待证 | 488 / 573 | 202 | OD213 /new_technical_gap L1976–1976，3bf4e4068767，I224 a7497e738aeb |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-01 | 维持已闭 | 维持已闭 | 489 / 574 | 203 | I224 L489 六列原签，5722340c39e0 |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-02 | 维持已闭 | 维持已闭 | 490 / 575 | 204 | I224 L490 六列原签，770293553f15 |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-03 | 维持已闭 | 维持已闭 | 491 / 576 | 205 | I224 L491 六列原签，4f6fd68a0d67 |
| MyOS2:214:U214-01 | 维持技术待证 | 维持技术待证 | 492 / 577 | 206 | OD214 /new_technical_gap/gates L3200–3200，7c7ff8eb5892，I224 b159b9501667 |
| CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-01 | 维持已闭 | 维持已闭 | 493 / 578 | 207 | I224 L493 六列原签，311933ec815d |
| CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-02 | 维持已闭 | 维持已闭 | 494 / 579 | 208 | I224 L494 六列原签，de42ba8cff65 |
| MyOS2:215:U215-01 | 维持技术待证 | 维持技术待证 | 495 / 580 | 209 | D215 /new_technical_gap/gate L4917–4917，694ff0864d25，I224 73490bd08cbd |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-01 | 维持已闭 | 维持已闭 | 496 / 581 | 210 | I224 L496 六列原签，2e9f5f0f69d4 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-02 | 维持已闭 | 维持已闭 | 497 / 582 | 211 | I224 L497 六列原签，76d618e494da |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-03 | 维持已闭 | 维持已闭 | 498 / 583 | 212 | I224 L498 六列原签，f8d9bfa5f314 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-04 | 维持已闭 | 维持已闭 | 499 / 584 | 213 | I224 L499 六列原签，244ffde4a7ba |
| MyOS2:216:U216-01 | 维持技术待证 | 维持技术待证 | 500 / 585 | 214 | D216 /new_technical_gap L3735–3735，f5251389869a，I224 cf714476effd |
| CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-01 | 维持已闭 | 维持已闭 | 501 / 586 | 215 | I224 L501 六列原签，0ea42b6059cd |
| CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-02 | 维持已闭 | 维持已闭 | 502 / 587 | 216 | I224 L502 六列原签，b3418c248d92 |
| MyOS2:217:U217-01 | 维持技术待证 | 维持技术待证 | 503 / 588 | 217 | D217 /new_technical_gap L117–117，7bfa733e546e，I224 4c4bf4b17278 |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-01 | 维持已闭 | 维持已闭 | 504 / 589 | 218 | I224 L504 六列原签，acf4513a3901 |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-02 | 维持已闭 | 维持已闭 | 505 / 590 | 219 | I224 L505 六列原签，1bf7c64721ec |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-03 | 维持已闭 | 维持已闭 | 506 / 591 | 220 | I224 L506 六列原签，90492dd4cfaa |
| MyOS2:218:U218-01 | 维持技术待证 | 维持技术待证 | 507 / 592 | 221 | D218 /new_technical_gap L461–461，4f0134a95f8c，I224 0598705a2eb8 |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-01 | 维持已闭 | 维持已闭 | 508 / 593 | 222 | I224 L508 六列原签，4d98a6d3f8e6 |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-02 | 维持已闭 | 维持已闭 | 509 / 594 | 223 | I224 L509 六列原签，9f76c16c46b6 |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-03 | 维持已闭 | 维持已闭 | 510 / 595 | 224 | I224 L510 六列原签，a89f49f68c53 |
| MyOS2:219:U219-01 | 维持技术待证 | 维持技术待证 | 511 / 596 | 225 | D219 /new_technical_gap L469–469，c4fbd28055fc，I224 4dcc47f2b6eb |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-01 | 维持已闭 | 维持已闭 | 512 / 597 | 226 | I224 L512 六列原签，a7fbad0ae4df |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-02 | 维持已闭 | 维持已闭 | 513 / 598 | 227 | I224 L513 六列原签，e26d72468f2c |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-03 | 维持已闭 | 维持已闭 | 514 / 599 | 228 | I224 L514 六列原签，59a7e22773bd |
| MyOS2:220:U220-01 | 维持技术待证 | 维持技术待证 | 515 / 600 | 229 | D220 /new_technical_gap L118–118，1f37f2fb67bd，I224 8757a10cae60 |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-01 | 维持已闭 | 维持已闭 | 516 / 601 | 230 | I224 L516 六列原签，e4035c7660f6 |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-02 | 维持已闭 | 维持已闭 | 517 / 602 | 231 | I224 L517 六列原签，de3ce628661c |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-03 | 维持已闭 | 维持已闭 | 518 / 603 | 232 | I224 L518 六列原签，407c2bfbf87b |
| MyOS2:221:U221-01 | 维持技术待证 | 维持技术待证 | 519 / 604 | 233 | D221 /new_technical_gap L302–302，f2f9f8742b97，I224 18ae0c4f6971 |
| CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221::R221-01 | 维持已闭 | 维持已闭 | 520 / 605 | 234 | I224 L520 六列原签，b22e927c9337 |
| CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221::R221-02 | 维持已闭 | 维持已闭 | 521 / 606 | 235 | I224 L521 六列原签，eeeaed098c62 |
| MyOS2:222:U222-01 | 维持技术待证 | 维持技术待证 | 522 / 607 | 236 | D222 /new_technical_gap L367–367，83d85f2133a7，I224 c2dd460520fa |
| CORE-KERNEL-PCI-FUNCTION-COORDINATES-222::R222-01 | 维持已闭 | 维持已闭 | 523 / 608 | 237 | I224 L523 六列原签，92db9df349c7 |
| MyOS2:223:U223-01 | 维持技术待证 | 维持技术待证 | 524 / 609 | 238 | D223 /new_technical_gap L395–395，7aa15f6b03a5，I224 6fad60ef8d0f |
| CORE-KERNEL-PENDING-SIGNAL-SELECTION-223::R223-01 | 维持已闭 | 本次签闭 | 525 / 610 | 239 | I224 L525 六列原签，85211a2204bc |
| MyOS2:224:U224-01 | 维持技术待证 | 本批新增技术待证 | 526 / 611 | 240 | D224 /new_technical_gap L416–416，6e3d503a5491，I224 4e744f32b8e2 |
| CORE-KERNEL-FAT-FIRST-CLUSTER-FIELDS-224::R224-01 | 本次签闭 | 本批新增开放文档 | 527 / 612 | 241 | 本审 T L175、E L272–275 五笔原签，I224 3010266ebc85 |
| MyOS2:225:U225-01 | 本批新增技术待证 | 本批作者首登 | — | 40 | D /new_technical_gap，L370–375 六份见证，首次原笔 845eebd1928f |
| CORE-KERNEL-SIGNAL-MASK-WORD-EDITS-225::R225-01 | 本批新增开放文档 | 本席首登 | — | 本审 | M L43、119 与 T L47 的 U225 实有登记、原门及冻结账字段出典 |

## 来源定位、规范与资源

以下为 51 份初登文件的公开相对路径、固定版本、原件摘要与实有签字段物理行。完整相对路径的共同前缀为 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/。字段名和各自原行由 D L318–368 逐项对照实际原件。

| 件 / 固定提交 | 前缀下的相对路径 | Blob / 文件 SHA 短12 | 实有签字段行 |
| --- | --- | --- | --- |
| OD174 / b1399c949365 | kernel-packed-bcd-174/deferred-findings.yaml | c81b9a45724b / 398b6196d06c | 4、5、6、7、13 |
| OD175 / 3221fd6694e9 | kernel-rtc-calendar-fields-175/deferred-findings.yaml | a66a6c581707 / 5ecce74e398f | 6、7、8、9、16、23 |
| OD176 / bebc77514916 | kernel-wide-product-scaling-176/deferred-findings.yaml | 77c1375c5c4a / 28dcd06f772c | 6、7、8、9、16、23 |
| OD177 / b96fa017a84c | kernel-integer-rounding-177/deferred-findings.yaml | 49c4f06742a6 / f79eb0bea32a | 6、7、8、9、16、23 |
| OD178 / 44222d7c168a | kernel-bit-rotation-sign-extension-178/deferred-findings.yaml | c55110b0bba0 / e3422e41eb11 | 6、7、8、9、16、23 |
| OD179 / 6ffe327fdab7 | kernel-uuid-guid-field-layout-179/deferred-findings.yaml | 0366cee79d7c / 1aa7483a310e | 5、6、7、8、42、43、44、45、48 |
| OD180 / 341c0ed276d6 | kernel-elf-info-fields-180/deferred-findings.yaml | 441fb44a45b7 / f493b3e6e9e5 | 6、7、8、9、10、11、12、16、17 |
| OD181 / f604678d9ef1 | kernel-device-number-fields-181/deferred-findings.yaml | 3dc3a8a1770b / aa103613d1de | 6、7、8、9、10、11、12、16、17 |
| OD182 / 792c5000c8c5 | kernel-pci-class-dispatch-182/deferred-findings.yaml | e4507e5d6c53 / cc9d65f15dd7 | 6、7、8、9、10、11、12、16、17 |
| OD183 / e6afac9fce0a | kernel-keyboard-scancode-consumption-183/deferred-findings.yaml | e9a32ec83af6 / f90cf6343285 | 6、7、8、9、10、11、12、16、17 |
| OD184 / 2c5f2b3a0c4c | kernel-tty-positioned-output-184/deferred-findings.yaml | 54639bb4ce70 / ecb6348da76a | 6、7、8、9、10、11、12、16、17 |
| OD185 / 3e453ef865ee | kernel-errno-name-lookup-185/deferred-findings.yaml | b0868cf01fcd / ac18921c7d91 | 6、7、8、9、10、11、12、16、17 |
| OD186 / a920ec4d1014 | kernel-bitmap-complement-186/deferred-findings.yaml | 56094b21993c / f10fc78cfaee | 6、7、8、9、10、11、12、17、18 |
| OD187 / c7ec472fb901 | kernel-fat-alias-checksum-187/deferred-findings.yaml | 9e1ff679245e / ccc0bdf06a36 | 6、7、8、9、10、11、12、18、19 |
| OD188 / 40460128d004 | kernel-ata-identify-capacity-188/deferred-findings.yaml | a7234c53395b / 40c213b784e2 | 6、7、8、9、10、11、12、18、19 |
| OD189 / e8a607809191 | kernel-ata-disk-naming-189/deferred-findings.yaml | cbf9e9cb4833 / 9a332a0f31e3 | 6、7、8、9、10、11、12、14、15 |
| OD190 / 06c13a4e7176 | kernel-ata-sector-geometry-190/deferred-findings.yaml | d96df92b3c61 / 4c0e6b702b99 | 7、8、9、10、11、12、13、15、16 |
| OD191 / bca848e9ff22 | kernel-ata-multiple-count-191/deferred-findings.yaml | d4d815625f1d / e15fc8599a69 | 7、8、9、10、11、12、13、14、15 |
| OD192 / 5d728b2a17cd | kernel-ata-taskfile-address-192/deferred-findings.yaml | 58841c9fb573 / b01ced01cebc | 7、8、9、10、11、12、13、16、17 |
| OD193 / 6d5a42f56122 | kernel-ata-flush-capability-193/deferred-findings.yaml | f88a0a4333ba / 63c4238d7a8d | 8、9、10、11、12、13、14、17、18 |
| OD194 / 1c334a46913b | kernel-ata-protocol-classification-194/deferred-findings.yaml | f7244bcd63b3 / e1bf4828b866 | 8、9、10、11、12、13、14、18、19 |
| OD195 / 5609a30d6b6b | kernel-ata-diagnostic-capabilities-195/deferred-findings.yaml | cf9118a9a75f / 920039973601 | 6、7、8、9、10、11、12、14、15 |
| OD196 / c1f4a50dcee0 | kernel-ata-sata-feature-validity-196/deferred-findings.yaml | 6a73a3eb70f8 / b2bebf2b1a83 | 7、8、9、10、11、12、13、16、17 |
| OD197 / cc6afad68774 | kernel-ata-sct-capabilities-197/deferred-findings.yaml | 76c29ce79ada / 0a54c8e9ff91 | 7、8、9、10、11、12、13、15、16 |
| OD198 / b726e21576be | kernel-ata-status-returns-198/deferred-findings.yaml | 2e987252e037 / fea5f53d413e | 7、8、9、10、11、12、13、16、17 |
| OD199 / e0e958f2f59d | kernel-ata-cache-settings-199/deferred-findings.yaml | 7ec8b1f35322 / 638b82133d74 | 7、8、9、10、11、12、13、17、18 |
| OD200 / 1e3cea1b4afd | kernel-byte-case-mapping-200/deferred-findings.yaml | beebd5fe6c80 / 6668aecdfb02 | 8、9、10、11、12、13、14、18、19 |
| OD201 / 98129d5da5ed | kernel-count-page-orders-201/deferred-findings.yaml | 3275c3664b30 / 54578677248f | 7、8、9、10、11、12、13、18、19 |
| OD202 / 477102a8ac40 | kernel-cpu-identity-fields-202/deferred-findings.yaml | 92c677039d6b / 2c80d3477f0d | 7、8、9、10、11、12、13、18、19 |
| OD203 / a057d8d960e4 | kernel-cpu-cache-geometry-203/deferred-findings.yaml | c5be26050255 / 24636fd04f4a | 7、8、9、10、11、12、13、17、18 |
| OD204 / 37f4f7283f87 | kernel-cpu-capability-words-204/deferred-findings.yaml | 0c80e8b70623 / 0ac02c128bf1 | 7、8、9、10、11、12、13、17、18 |
| OD205 / 8a36a195b4bd | kernel-dentry-type-state-205/deferred-findings.yaml | 5c86e7df9055 / 617f39ab4f3c | 7、8、9、10、11、12、13、23、24 |
| OD206 / f0a53e9be8cc | kernel-fs-type-registry-206/deferred-findings.yaml | 82d096df3a93 / 18777c307309 | 7、8、9、10、11、12、13、24、25 |
| OD207 / b95a7b943914 | kernel-superblock-statfs-207/deferred-findings.yaml | 52d13a9cc2a1 / 1e38ed4e0226 | 7、8、9、10、11、12、13、15、16 |
| OD208 / 00c3e397cfe8 | kernel-tmpfs-inode-creation-208/deferred-findings.yaml | b57b7087955b / dda1739f0f24 | 7、8、9、10、11、12、13、15、16 |
| OD209 / c1aa06f3db5c | kernel-dcache-directory-cursor-209/deferred-findings.yaml | 688599f4a9fc / 8272de7c57d6 | 7、8、9、10、11、12、13、15、16 |
| OD210 / 70ec23a6e021 | kernel-mount-tree-pathwalk-210/deferred-findings.yaml | e92eca9bbbae / 88d0507a6ab3 | 7、8、9、10、11、12、13、15、16 |
| OD211 / 65bdd0f9361d | kernel-devtmpfs-mount-context-211/deferred-findings.yaml | d9c39d4bd39f / 7614e8786fd1 | 7、8、9、10、11、12、13、15、16 |
| OD212 / 3c125777367a | kernel-block-device-inode-lookup-212/deferred-findings.yaml | 929aa725b8da / 94b0e5417ead | 6、7、8、9、10、11、12、14、15 |
| OD213 / ec37b2660cd3 | kernel-cdev-range-map-213/deferred-findings.yaml | 9353dd80a875 / f3fd0791c6dc | 7、8、9、10、11、12、13、16、17 |
| OD214 / ab5082b86f47 | kernel-hlist-membership-214/deferred-findings.yaml | 44c196272970 / 11a17f1313d4 | 7、8、9、10、11、12、13、16、17 |
| D215 / db74f81d30f9 | kernel-block-capacity-views-215/deferred-findings.yaml | a7db623e07f0 / 57a495c5ff25 | 7、8、9、10、11、12、13、16、17 |
| D216 / d4b4805b5cd6 | kernel-list-range-dequeue-216/deferred-findings.yaml | cbb2c3667c7d / 72272935a77f | 7、8、9、10、11、12、13、16、17 |
| D217 / aac6ed240413 | kernel-pci-header-fields-217/deferred-findings.yaml | 522770f17858 / c3314f23ade2 | 7、8、9、10、11、12、13、16、17、127 |
| D218 / de0a3519c60a | kernel-fat-mode-attrs-218/deferred-findings.yaml | 34dcb3a025d1 / 97c844b52a87 | 7、8、9、10、11、12、13、16、17、462 |
| D219 / 10f03c00a907 | kernel-uid-gid-projections-219/deferred-findings.yaml | 299336a5d1dc / 5a34a8435425 | 7、8、9、10、11、12、13、16、17 |
| D220 / b66fb134d84a | kernel-nice-priority-scales-220/deferred-findings.yaml | 43586e51f037 / 94222f59b7f4 | 7、8、9、10、11、12、13、16、17 |
| D221 / 9810123f7254 | kernel-folio-extent-geometry-221/deferred-findings.yaml | 1e92fd7efea2 / d35909090da6 | 8、9、10、11、12、13、14、16、17、303 |
| D222 / bff88e261b48 | kernel-pci-function-coordinates-222/deferred-findings.yaml | 6162a2c185ce / 0bf61f3694bb | 8、9、10、11、12、13、14、16、17、368 |
| D223 / f87b6085b1a0 | kernel-pending-signal-selection-223/deferred-findings.yaml | 62bc7bbd29f8 / 2ccea048c790 | 8、9、10、11、12、13、14、16、17、396 |
| D224 / 1031eea0aeac | kernel-fat-first-cluster-fields-224/deferred-findings.yaml | 03eb91bfa6d5 / 1610699ef7b1 | 417 |

本席依项目工作令、MA 1.1-r10.359 及 Mne 适用材料执行。规范实读 28 项的物理范围按下表，由个人原生分段记录逐一确认。

| 项 | 规范材料 | 亲读行 | 来源短 SHA |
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

P1 核六件、作者摘要、实发评论及本审原件的私径与长串。P2/P6 逐引文核原字节。P3 核固定 refs、原树和金丝雀。P4 查原命中文件与物理行。P5 将构建参数限于候选。P7/P8 重开首次门和历史签词。P9 完整本地检查 NOT_RUN，项目运行 NOT_RUN。P10 直接解析 Markdown、YAML 和 DOT。P11 核旧主题消费，P12 分开计每案、每边、实取、语义赋值和实际字节变化。

P13 取各席相应原生 token_count 的已发生样本。输入含缓存，输出含推理。峰值以各自样本以前可见的单次输入计。

| 实例与成品 | 事件 / UTC | 输入 / 其中缓存 / 输出 / 其中推理 / 合计 | 单次输入峰值 / 报告上下文窗 | 原事件短 SHA |
| --- | --- | --- | --- | --- |
| EXEC-85 · E L37 | 376 / 2026-12-20T14:27:34.040Z | 12014183/11667774/51251/7356/12065434 | 345714 / 475000 | 88a11e195376 |
| EXEC-85 · M L45 | 383 / 2026-12-20T14:27:40.359Z | 12360217/12013485/51517/7409/12411734 | 346034 / 475000 | 09e452d172d5 |
| REVIEW-225 · 本审 | 415 / 2026-12-20T14:46:22.266Z | 7281302/6862264/43331/6041/7324633 | 249061 / 258400 | 932e44a4b611 |

本件交 MYOS2-A-X17 核验采纳。225 裁定、检查点、226 合同由 X17 同轮实发并完成实际 G04 后，计本窗 5/5、本代 5/20、X17=5，先封账，再核同一十批 Owner 授权与最新后决后办理 226。230 批收尾回读后等 Owner 另令。

独审签署　MYOS2-LEAD-002-CODEX-REVIEW-225　01a293df-315e-7132-9b55-152343c92dfa　gpt-6.2-astra / max　UNATTESTED　2026-12-20T22:46:44.195+08:00（上海）。
