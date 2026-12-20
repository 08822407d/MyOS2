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
date: '2026-12-21'
date_timezone: Asia/Shanghai
base_snapshot: time @ a039d9803ade（短12）
source_pin_short12: a039d9803ade
phase: 2
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/300-kernel-fat-entry-cursor-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-entry-cursor-230/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-entry-cursor-230/kernel-fat-entry-cursor.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-entry-cursor-230/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-entry-cursor-230/kernel-fat-entry-cursor-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-entry-cursor-230/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-entry-cursor-230/evidence.md
open_questions:
- R230-01 待从 D230 的现有签名索引与固定 D229 文件头原键分别补录并复核。
- 80 个技术门依各自原权限和条件续证。U230-01 待指定构建、同一游标及实际编号和 bool 消费原证。
followup_id: CORE-KERNEL-FAT-ENTRY-CURSOR-230
role_instances:
  coordinator:
    task_id: 01a291e4-a608-7b33-b178-45ff34624829
    canonical: MYOS2-A-X17
    client_model: gpt-6.3-astra
    client_effort: ultra
    backend_attestation: UNATTESTED
  author:
    task_id: 01a294c2-3080-7433-97fa-760762b0b96e
    canonical: MYOS2-LEAD-002-CODEX-EXEC-90
    client_model: gpt-6.2-sol
    client_effort: max
    backend_attestation: UNATTESTED
  review:
    task_id: 01a294d0-e160-7513-9ed7-da2d0ee67d63
    canonical: MYOS2-LEAD-002-CODEX-REVIEW-230
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
  design:
    task_id: 01a294dc-14b7-72f2-9268-c051c0c60b4e
    canonical: MYOS2-LEAD-002-CODEX-DESIGN-231
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
author: MYOS2-LEAD-002-CODEX-EXEC-90
independent_review_by: MYOS2-LEAD-002-CODEX-REVIEW-230
successor_design_by: MYOS2-LEAD-002-CODEX-DESIGN-231
published_by: MYOS2-A-X17
reviewed_exec_short12: a17d072bca0f
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
author_P6: 8/8/0
independent_recheck_P6: 8/8/0
independent_report_sha256_short12: 14c1d321eb04
designed_contract_sha256_short12: 3981a2e6e5e9
D00:
- R230-01
closed_items:
- R229-01
actual_exec_G04: PASS
lead_G04_at_publication: PENDING_POST_PUBLICATION
full_local_P9: NOT_RUN
---

# 第230批独立技术裁定与主线采纳

第 230 批有界源码模型通过。两图各 168/74/94/81，三样各 42/19/23/22，独审 P6 为 8/8/0。D229 与 FIRST229 两个原入口补正均成立，R229-01、D00-229 已分别签闭。D230 的 D229 署名索引缺少文件头原键，开 R230-01 和 D00-230，正式文档退回。审后 122 闭、1 文档开、80 技术待证，共 203。

本席具名原件交 MYOS2-A-X17 核验采纳。

MYOS2-LEAD-002-CODEX-EXEC-90 已完成本人 G04 并 STOP_WRITING。[唯一作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7892552159)

技术裁定原文由 MYOS2-LEAD-002-CODEX-REVIEW-230 提交。MYOS2-A-X17 核验版本、署名及范围后采纳。MYOS2-LEAD-002-CODEX-DESIGN-231 提交[后继合同](../301-kernel-vfs-inode-superblock-flags-contract.md)。

以下为独审原件，SHA-256 短12 为 `14c1d321eb04`。

---
task_id: "MYOS2-LEAD-002-CORE-CHECK-01"
track_id: "MYOS2-LEAD-002"
followup_id: "CORE-KERNEL-FAT-ENTRY-CURSOR-230"
batch: 230
record_type: "signed_independent_review"
evidence_class: "固定源码、执行发表六件、语句与最后赋值双推导、原键原窗及原生回读"
phase: 2
status: "final"
produced_by: "gpt-6.2-astra"
reviewed_by: "MYOS2-LEAD-002-CODEX-REVIEW-230"
reviewer_task_id: "01a294d0-e160-7513-9ed7-da2d0ee67d63"
client_model: "gpt-6.2-astra"
client_reasoning_effort: "max"
model_per_owner: "gpt-6.2-astra / max"
backend_attestation: "UNATTESTED"
subscription: "existing_only"
date: "2026-12-21T03:08:36.961+08:00"
date_timezone: "Asia/Shanghai"
base_snapshot: "refs/remotes/origin/time @ a039d9803ade"
reviewed_exec: "a17d072bca0f"
exec_parent: "bbab61ed8fc5"
released_lead: "4196f1a33f6c"
technical_acceptance: "PASS_BOUNDED_SOURCE_MODEL"
formal_acceptance: "RETURN_DOCUMENTATION"
closed_items: ["R229-01"]
D00: ["R230-01"]
D00_229: "CLOSED_BY_REVIEW_230"
D00_230: "OPEN"
author_P6: "8/8/0"
recheck_P6: "8/8/0"
P1: 0
full_local_P9: "NOT_RUN"
project_runtime: "NOT_RUN"
open_questions: ["R230-01 待从 D230 的现有签名索引与固定 D229 文件头原键分别补录并复核。","80 个技术门依各自原权限和条件续证。U230-01 待指定构建、同一游标及实际编号和 bool 消费原证。"]
inputs_read: ["agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-entry-cursor-230/MANIFEST.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-entry-cursor-230/kernel-fat-entry-cursor.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-entry-cursor-230/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-entry-cursor-230/kernel-fat-entry-cursor-paths.dot","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-entry-cursor-230/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-entry-cursor-230/evidence.md","agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md","第230批作者实读账 read-ledger.json","agent-workspace/README.md","agent-workspace/conventions.md","agent-workspace/tasks/00-gpt-task-protocol-v2.md","agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md","agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md","agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md","agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md","agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md","agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md","agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md","agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md","agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md","agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md","agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md","agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md","reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/06-independent-design/49-common-guidance-1.1-r10.359-release.md","reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/04-pack.md","reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/05-distribution.md","current/behavior-guidance-entry.md","agent-guidance/model-registry.md","README.md","commands/receive-mnemosyne-handoff.md","current/human-approved-spec.md","notes/registries/project-research-display-name-registry-v0.1.md","07-review-kit.tar.gz!README.md","07-review-kit.tar.gz!archive/agent-guidance/norm-candidates/README.md","07-review-kit.tar.gz!FULL-RULES.md","agent-workspace/lead/MYOS2-LEAD-002/300-kernel-fat-entry-cursor-contract.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-KTIME-ORDER-PREDICATES-229-review.md","agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-21-ktime-order-predicates229-reviewed-fat-entry-cursor230.md","mykernel/scripts/options_flags.cmake","canary-comparison.json","mykernel/debug/panic.c","第230批作者首次 G00 verified.json","exec-tree.json","lead-tree.json","time-tree.json","master-tree.json","facts-and-boundaries.yaml","kernel-fat-entry-cursor-paths.dot","deferred-findings.yaml","kernel-fat-entry-cursor.md","evidence.md","agent-workspace/lead/MYOS2-LEAD-002/299-kernel-ktime-order-predicates-contract.md","第229批本人实际停笔 author-stop.json","第229批协调发表回读 verified.json","Owner 十批原令与后决 owner-resume.json","第230批作者实派 author.json","mykernel/include/linux/fs/fat.h","mykernel/include/linux/fs/msdos_fs.h","mykernel/include/uapi/linux/msdos_fs.h","mykernel/include/linux/kernel/stddef.h","mykernel/include/linux/kernel/types.h","mykernel/fs/fat/inode.c","agent-workspace/lead/MYOS2-LEAD-002/86-user-fat-directory-mutation-contract.md","agent-workspace/lead/MYOS2-LEAD-002/257-kernel-fat-alias-checksum-contract.md","agent-workspace/lead/MYOS2-LEAD-002/288-kernel-fat-mode-attrs-contract.md","agent-workspace/lead/MYOS2-LEAD-002/294-kernel-fat-first-cluster-fields-contract.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228-review.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ktime-order-predicates-229/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-integer-rounding-177/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bit-rotation-sign-extension-178/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-device-number-fields-181/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-cache-settings-199/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-count-page-orders-201/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fs-type-registry-206/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-mode-attrs-218/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/deferred-findings.yaml","U226-first-record.json","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/evidence.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/kernel-workqueue-idle-threshold-paths.dot","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/deferred-findings.yaml","U227-first-record.json","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/evidence.md","agent-workspace/lead/MYOS2-LEAD-002/297-kernel-e820-map-labels-contract.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/kernel-e820-map-labels-paths.dot","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-clocksource-conversion-span-228/deferred-findings.yaml","U228-first-record.json","agent-workspace/lead/MYOS2-LEAD-002/298-kernel-clocksource-conversion-span-contract.md","U229-first-record.json","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ktime-order-predicates-229/kernel-ktime-order-predicates.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ktime-order-predicates-229/evidence.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-LIST-RANGE-DEQUEUE-216-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-E820-MAP-LABELS-227-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-HEADER-FIELDS-217-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-MODE-ATTRS-218-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-UID-GID-PROJECTIONS-219-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-NICE-PRIORITY-SCALES-220-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-FUNCTION-COORDINATES-222-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PENDING-SIGNAL-SELECTION-223-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-FIRST-CLUSTER-FIELDS-224-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-SIGNAL-MASK-WORD-EDITS-225-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226-review.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-clocksource-conversion-span-228/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ktime-order-predicates-229/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/kernel-pending-signal-selection-paths.dot","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/kernel-fat-first-cluster-fields-paths.dot","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/kernel-signal-mask-word-edits-paths.dot","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-clocksource-conversion-span-228/kernel-clocksource-conversion-span-paths.dot","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ktime-order-predicates-229/kernel-ktime-order-predicates-paths.dot","U230-first-record.json"]
source_range_basis: "物理行从 1 起、含两端及原行尾。原件给 Git Blob 短12 和 SHA-256 短12。键值摘要采用保序紧凑 UTF-8 JSON。"
---

# 第 230 批具名独审 · FAT 表项游标

第 230 批有界源码模型通过。两图各 168/74/94/81，三样各 42/19/23/22，独审 P6 为 8/8/0。D229 与 FIRST229 两个原入口补正均成立，R229-01、D00-229 已分别签闭。D230 的 D229 署名索引缺少文件头原键，开 R230-01 和 D00-230，正式文档退回。审后 122 闭、1 文档开、80 技术待证，共 203。

技术签词 PASS_BOUNDED_SOURCE_MODEL。正式签词 RETURN_DOCUMENTATION。本席在执行实发和作者本人停笔后完成复核。文档退回所涉 D229 的两组署名值已从原件核同，缺口在 D230 记录的来源。

## 退回项 R230-01

本席首次登记 CORE-KERNEL-FAT-ENTRY-CURSOR-230::R230-01。C300 L408 明定“D229 自身以 /author_signature 与实头各键独立登记。”D230 L384 的 /original_source_signatures/D229/signature_fields 是两项列表，值摘要 9ac562890ca4。它登记 /author_signature（dict，7 键，80c457f9760e）及 /author_signature/signed_at（str，4e4fb3e1c14b）。两项都指 D229 L397。逐项检索 D230 对 D229 的所有消费指针和登记窗，以下十个真实头键没有独立出处。

| D229 实头原键 | 原行 | 类型与实际值 | 含尾原行 SHA | 键值 SHA |
| --- | --- | --- | --- | --- |
| /produced_by | L9 | str · gpt-6.2-sol | c13cde7ce7a2 | b6e3e7135ae9 |
| /authored_by | L10 | str · MYOS2-LEAD-002-CODEX-EXEC-89 | 40013d21c2ba | e1cfa90b926d |
| /author_task_id | L11 | str · 01a29493-df40-7b93-a245-220a81502201 | aeee116c6a40 | fefc8c64f799 |
| /client_model | L12 | str · gpt-6.2-sol | 53efdf15a6f7 | b6e3e7135ae9 |
| /client_reasoning_effort | L13 | str · max | 7174ddb2fe0e | 9f8bce6a0f46 |
| /model_per_owner | L14 | str · gpt-6.2-sol / max | 51d0b0358b29 | 4d7041ad297f |
| /backend_attestation | L15 | str · UNATTESTED | aba00bd6905e | b34aae2a3a1a |
| /sole_publisher | L16 | str · MYOS2-A-X17 | 81f879d066ff | 87863135a73c |
| /date | L17 | str · 2026-12-21T02:05:11.326682+08:00 | 9dd9ccbbcc11 | 4e4fb3e1c14b |
| /date_timezone | L18 | str · Asia/Shanghai | fad35e907e27 | 368378ead383 |

D229 固定于 bbab61ed8fc5，Blob fd3b4d568a2e，文件 SHA 5da6ab1ea563。D229 L9–18 合计 358/10/0/0、SHA cb965c4811ef。尾签 D229 L397 为 293/1/0/0、SHA a8a9028fab5d。D230 L384 含尾 SHA 0d882b9d0948。表中作者、UUID、客户端、推理档、后端状态及日期均与原尾签相应值一致。U229-01 的首笔另在 FIRST229 L7。旧 55 件的 448 项实签计数保持原值。

判闭条件为在后继件中回到 D230 L384 的有类型原列表，保全两笔原值，再从 D229 固定版本逐键登记真实头部身份、配置、日期与来源。应给独立物理窗、原类型、原值、含尾字节摘要及对应尾签比较，分别绑定 C300 L408 和原 D229。另一具名独审核同该首件、旧索引及补录后可签闭 R230-01，再单决 D00-230。

## 固定发表、角色与阅读

| 角色 | 席名 | 原生 UUID | 可见配置 |
| --- | --- | --- | --- |
| 协调与唯一发表 | MYOS2-A-X17 | 01a291e4-a608-7b33-b178-45ff34624829 | gpt-6.3-astra / ultra |
| 300 合同设计 | MYOS2-LEAD-002-CODEX-DESIGN-230 | 01a294b5-350a-73d3-832c-5cc1796ee7f0 | gpt-6.2-astra / max |
| 执行 | MYOS2-LEAD-002-CODEX-EXEC-90 | 01a294c2-3080-7433-97fa-760762b0b96e | gpt-6.2-sol / max |
| 独审 | MYOS2-LEAD-002-CODEX-REVIEW-230 | 01a294d0-e160-7513-9ed7-da2d0ee67d63 | gpt-6.2-astra / max |

工作令第 31 条，原订阅。四席后端绑定均为 UNATTESTED。Owner 在 X17 的十批原令 01a29243-74e3-7e83-8d01-99d330fcbf12 覆盖至 230，后决 01a292e0-9c08-7712-8a1e-d523b46a25ff 办理命名。以实发 lead 4196f1a33f6c、执行父 bbab61ed8fc5、执行提交 a17d072bca0f 和固定 time a039d9803ade 为准。设计时未派状态由本轮原生派单及停笔记录更新。

上海时间，作者首次 G00 2026-12-21T02:43:11+08:00，X17 发表回读 2026-12-21T02:55:29+08:00，同一作者独立 G04 2026-12-21T02:56:25+08:00，本人停笔 2026-12-21T02:57:01.978+08:00。执行提交只有上述一父，原树 2704 项逐项保全，六件新增后 2710 项。执行、lead、time、直接 master 分别 2710、2079、1107、1256 个非树条目。实发六件共 2000136 字节。PR17 唯一作者回执为 7892552159。

两次 G04 均以活动 Contents、固定 Contents 与 API Blob 逐字核六件。D 的两个 Contents 都返回 encoding=none，其 raw 原件与 Blob 一致。逐类分页至空，PR16 有 67 个 issue 评论、1 个评审、0 行评，PR17 从 461 个 issue 评论增至 462，30 个评审、0 行评。两 PR 正文、旧评论四字段均复核。正一次／负零次标记从 732/1882 变为 733/1881。

| 文件 | 实际文件名 | 行／字节 | Git Blob | 含尾文件 SHA | 来源／窗口 | 上海签时 |
| --- | --- | --- | --- | --- | --- | --- |
| M | MANIFEST.md | 77/72507 | f089bb25243f | f4ea22ca3f00 | 56/111 | 02:53:19.609980+08:00 |
| T | kernel-fat-entry-cursor.md | 109/40028 | 907e8d2122cf | 137c5ca215b5 | 17/55 | 02:51:50.702479+08:00 |
| A | facts-and-boundaries.yaml | 233/106386 | ab639fdb29da | 5116dd453604 | 7/51 | 02:48:58.086717+08:00 |
| B | kernel-fat-entry-cursor-paths.dot | 221/119274 | 80668f1f5ce2 | 4975253fcf45 | 7/51 | 02:48:58.093475+08:00 |
| D | deferred-findings.yaml | 402/1578730 | 459cf9b5ac2b | 46d728d0b888 | 112/2942 | 02:51:50.465187+08:00 |
| E | evidence.md | 209/83211 | b08bb40b6ae5 | 892caaec13fc | 11/150 | 02:51:50.734542+08:00 |

六件相对目录为 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-entry-cursor-230/。重取 162 个来源身份、逐件登记窗共 3360 个，FIRST230 另核 227 窗。对六件和首笔的 3034 个不同有类型引用重新开键、验值。上节退回是缺登字段，已登记两项的值均相符。

工作令及第 31 条指定的 28 项规范全文，含正式 MA 和 Mne 配套，均由本席依原件逐段读回。规范版本 MA 1.1-r10.359。十三段的本席原生返回为 40/45/50/55/60/65/70/75/80/85/90/95/100，终确认序号 105。下表为同一 4196f1a33f6c 实发三件的本席完整原生返回。

| 来源 | 实际行段与原生序号 |
| --- | --- |
| C300 | L1–291（126）、L292–516（131） |
| AD229 | L1–295（138）、L296–548（143）、L549–868（148） |
| K229 | L1–183（153） |

作者的十三段原生返回与读账逐段重验，终确认 98。300 合同原生返回 110、115，采纳含 I229 为 115、120、125、130，检查点 130。逐行剥离工具行号复核完整内容，均在首次 G00 前。作者两组分支比较的冻结原件与原生 245 返回的文件摘要相同。

## 源码、两条推导与十二组输入

F 为 mykernel/include/linux/fs/fat.h。F L336–346 给 int entry、int nr_bhs、u32 * 的 u.ent32_p 和 inode_s * 的 fat_inode。F L74 的 max_cluster 是 unsigned long，超级块另一个 fat_inode 在 F L93。H L2–5 引入 U，U L61 将 FAT_START_ENT 定为 2。P、J 是有效符号指针，Ø 是所示成员类型的空指针。观测限普通、有效、稳定对象。

按源码顺序，I 从 F L350、351、352、354 依次写计数、编号、联合指针、inode 指针。S 从 F L359、360 写新编号、清联合指针。R 从 F L366、369、371 清联合指针、计数、inode 指针，原编号保留。三个函数各返回 void。F L365 为声明，F L367–368、370 及相邻缓冲接口为注释。V 只取按值 int 参数。F L376 先测 2≤e，左项落空即短路，进入右项才读一次 max_cluster 并作 e<max_cluster。此域中通过左项的 e 非负，转换保持其值。V 返回 bool，游标成员写数为零。

本席另一推导对每个操作前缀反向寻找各成员最后一次赋值，若无写则用初值。entry 由最近 I 或 S 确定，计数与 inode 指针由最近 I 或 R 清零，联合指针遇 I、S、R 均清零。V 的结果另外按半开区间求值。两条路线各自核对 29 个中间步骤和冻结 YAML/DOT 全部坐标。T L71–99 的 29 个前后态、写序、布尔与 void 逐行核同。

| 案 | 初态 | 上界 | 操作 | 终态 | V 结果／上界读取 | 成员写 | 每图四数 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| V01 | (7,2,P,J) | 8 | I V | (0,0,Ø,Ø) | 假／短路 | 4 | 14/5/9/5 |
| V02 | (7,2,P,J) | 3 | S2 V | (2,2,Ø,J) | 真／读 | 2 | 14/6/8/6 |
| V03 | (7,2,P,J) | 7 | R V | (7,0,Ø,Ø) | 假／读 | 3 | 14/6/8/6 |
| V04 | (7,2,P,J) | 8 | S-1 V | (-1,2,Ø,J) | 假／短路 | 2 | 14/5/9/5 |
| V05 | (7,2,P,J) | 8 | S1 V S2 V | (2,2,Ø,J) | 假／短路、真／读 | 4 | 14/8/6/11 |
| V06 | (7,2,P,J) | 8 | S7 R V | (7,0,Ø,Ø) | 真／读 | 5 | 14/8/6/8 |
| V07 | (7,2,P,J) | 8 | R S7 V | (7,0,Ø,Ø) | 真／读 | 5 | 14/8/6/8 |
| V08 | (7,2,P,J) | 2 | I S2 V | (2,0,Ø,Ø) | 假／读 | 6 | 14/8/6/8 |
| V09 | (3,0,Ø,Ø) | 4 | S3 S3 V | (3,0,Ø,Ø) | 真／读 | 4 | 14/6/8/8 |
| V10 | (5,1,P,J) | 8 | R R V | (5,0,Ø,Ø) | 真／读 | 6 | 14/6/8/8 |
| V11 | (2,0,Ø,J) | 0 | V | (2,0,Ø,J) | 假／读 | 0 | 14/4/10/4 |
| V12 | (9,1,P,J) | 8 | V | (9,1,P,J) | 假／读 | 0 | 14/4/10/4 |

V06 第一步 S7 保留计数 2 和 J，V07 第一步 R 已清两者。二者第二步后均为 (7,0,Ø,Ø)。V09 两次 S3 都写两个成员，V10 两次 R 都写三个成员。V11 和 V12 的对象各保持初值，各取一次右项并返回假。V05 两次按值编号为 1、2，分别短路和读取上界 8。总计 I 两次、S 九次、R 五次、V 十三次，41 次成员写，10 次上界读、3 次短路、6 真 7 假。

## 成品图与三样索引

四数按坐标数、非零格、零格、边经过次数排列。A 从成品 YAML 重开定义与格。B 分解真实 DOT 箭头及其 case 属性，独立校端点、ID、类型、可能来源、逐次读取、写入前后和返回。零格保留原因，实际来源和观察序列均为空。以 1 起坐标 i、j 表案件号、边号，A 定义行 38+j，格行 54+15×(i−1)+j。B 箭头行 39+13×(j−1)，格属性在该行之后第 i 行。

| 边 | 方向 | 可能源 | A 定义／B 箭头 | 每图四数 |
| --- | --- | --- | --- | --- |
| E01 | entry → init | F.L348-349 | 39/39 | 12/2/10/2 |
| E02 | init → state | F.L350-355 | 40/52 | 12/2/10/2 |
| E03 | entry → set | F.L357-358 | 41/65 | 12/7/5/9 |
| E04 | set → state | F.L359-361 | 42/78 | 12/7/5/9 |
| E05 | entry → release | F.L363-364 | 43/91 | 12/4/8/5 |
| E06 | release → state | F.L365-372 | 44/104 | 12/4/8/5 |
| E07 | entry → valid | F.L374-377 | 45/117 | 12/12/0/13 |
| E08 | valid → low_false | F.L376、U.L61 | 46/130 | 12/3/9/3 |
| E09 | valid → upper | F.L376、F.L74、U.L61 | 47/143 | 12/10/2/10 |
| E10 | upper → yes | F.L376 | 48/156 | 12/6/6/6 |
| E11 | upper → no | F.L376 | 49/169 | 12/4/8/4 |
| E12 | low_false → result | F.L374-377 | 50/182 | 12/3/9/3 |
| E13 | no → result | F.L374-377 | 51/195 | 12/4/8/4 |
| E14 | yes → result | F.L374-377 | 52/208 | 12/6/6/6 |

两图各 168/74/94/81，V01、V03、V05 各图合计 42/19/23/22。下表逐列给冻结 A 格及 B 实箭头属性的物理原行与各自含尾原行摘要。两件中同一语义格的紧凑值摘要相同。E L32 的 84 项样本、L45–128 可见样表，与 D230 L43 和 FIRST230 /graph_origins 的冻结格、定义及事件序号逐项对合。

| 例 | 边 | A 原格／SHA | B 属性／SHA | 次数 | 实际序号 | 有类型值 SHA |
| --- | --- | --- | --- | --- | --- | --- |
| V01 | E01 | A230.L55 8f3841555113 | B230.L40 716610f7164e | 1 | 1 | 7e933b39fad1 |
| V01 | E02 | A230.L56 ddde4bca2cb5 | B230.L53 8cf56c7a4541 | 1 | 1 | ccd447fb89df |
| V01 | E03 | A230.L57 ba8186282c0c | B230.L66 bef0af37a779 | 0 | 空 | 295506fe022b |
| V01 | E04 | A230.L58 ba9e825a8ee1 | B230.L79 40e127af1b49 | 0 | 空 | 4ed8b7db3da2 |
| V01 | E05 | A230.L59 3702bbc31609 | B230.L92 66a2c200a1c9 | 0 | 空 | 9ddb383409f7 |
| V01 | E06 | A230.L60 ca143e1f2d11 | B230.L105 456001f5aa90 | 0 | 空 | 2809c10caea5 |
| V01 | E07 | A230.L61 a60afb6d47c9 | B230.L118 eb2501f22732 | 1 | 2 | fdedd5bda4b2 |
| V01 | E08 | A230.L62 e429b9d87f81 | B230.L131 10c28ca75ef5 | 1 | 2 | 27bed09ac37a |
| V01 | E09 | A230.L63 b5c1463ea4f6 | B230.L144 64ae0b663a97 | 0 | 空 | 0a2d812fc14b |
| V01 | E10 | A230.L64 7ed2abba6a48 | B230.L157 db91738c7067 | 0 | 空 | 0ad2a164b906 |
| V01 | E11 | A230.L65 225835f3b5e4 | B230.L170 0bf5a5db8a8f | 0 | 空 | 76c38a82d663 |
| V01 | E12 | A230.L66 df7aee405d9b | B230.L183 7fe8c4bcc52c | 1 | 2 | 65a032a5e4f4 |
| V01 | E13 | A230.L67 93600e85942f | B230.L196 7b60432e1d8b | 0 | 空 | aeb0ed395854 |
| V01 | E14 | A230.L68 61b2fe0dbf64 | B230.L209 134ac7caa391 | 0 | 空 | 845aa644783e |
| V03 | E01 | A230.L85 daa83030c80b | B230.L42 33e66e275b2a | 0 | 空 | 5c37a45e6a8f |
| V03 | E02 | A230.L86 ae5906987efc | B230.L55 57264b1de57c | 0 | 空 | 6aa87e264798 |
| V03 | E03 | A230.L87 0ac7f90ce255 | B230.L68 ec4a8ff7d894 | 0 | 空 | 2caafddcf49b |
| V03 | E04 | A230.L88 204abb96e297 | B230.L81 be959f839813 | 0 | 空 | e680066fe0e3 |
| V03 | E05 | A230.L89 92814060d7d3 | B230.L94 04a5de9510a6 | 1 | 1 | c1d974f26bbb |
| V03 | E06 | A230.L90 9fa915741db7 | B230.L107 4caf0cc15d2e | 1 | 1 | 49205307b75e |
| V03 | E07 | A230.L91 abaa7aa8e83b | B230.L120 6b63d0d6c1a2 | 1 | 2 | 1b3b2a7279df |
| V03 | E08 | A230.L92 37f769fa6460 | B230.L133 312b433c7665 | 0 | 空 | a3ef6b05b5b0 |
| V03 | E09 | A230.L93 c4e198bb9003 | B230.L146 417dc4ea7b9b | 1 | 2 | de191253e494 |
| V03 | E10 | A230.L94 b3413945df64 | B230.L159 0c435be238fc | 0 | 空 | 89323c179ac2 |
| V03 | E11 | A230.L95 6d77a5c5a043 | B230.L172 9388a30b88ba | 1 | 2 | 7f011a41486f |
| V03 | E12 | A230.L96 59479be3c8d7 | B230.L185 3313f4386500 | 0 | 空 | 43c18cb57be7 |
| V03 | E13 | A230.L97 561053dfe446 | B230.L198 a90d8d52459f | 1 | 2 | 1fb01485416e |
| V03 | E14 | A230.L98 e3709755293d | B230.L211 8336df210c08 | 0 | 空 | 36bd13bc63d2 |
| V05 | E01 | A230.L115 aa8c401f8fb8 | B230.L44 544fb0189d3d | 0 | 空 | d2b345121ec3 |
| V05 | E02 | A230.L116 2fd33d1d1511 | B230.L57 680f2989955d | 0 | 空 | 9e9eebdca7d1 |
| V05 | E03 | A230.L117 eae7d2995777 | B230.L70 98cf3ec8eb14 | 2 | 1/3 | 10574ca2ae48 |
| V05 | E04 | A230.L118 8b74cfde99bb | B230.L83 116e37742bdc | 2 | 1/3 | aabc23968cc8 |
| V05 | E05 | A230.L119 277b49d44185 | B230.L96 f364fa14ad86 | 0 | 空 | e325ce28c015 |
| V05 | E06 | A230.L120 8ba7487c111c | B230.L109 fb812bf06a01 | 0 | 空 | 0f00db03a0b1 |
| V05 | E07 | A230.L121 885073b97778 | B230.L122 735e62c4cfb4 | 2 | 2/4 | 254467493cd9 |
| V05 | E08 | A230.L122 6b9eec1468ee | B230.L135 6fc8e3be68d4 | 1 | 2 | e7827effb26e |
| V05 | E09 | A230.L123 a74b38a3733f | B230.L148 6b32a72bbe76 | 1 | 4 | 392d89061b7b |
| V05 | E10 | A230.L124 0ca0bdd77725 | B230.L161 11b4e2ab98f6 | 1 | 4 | 49c4321712a6 |
| V05 | E11 | A230.L125 c76c19107512 | B230.L174 a1ef1b05dd49 | 0 | 空 | fca795a808c7 |
| V05 | E12 | A230.L126 7fa22ac120c4 | B230.L187 448d739d5efa | 1 | 2 | 6249e9b722b4 |
| V05 | E13 | A230.L127 203f6f79f0a6 | B230.L200 58cd943d464e | 0 | 空 | 69843e6df625 |
| V05 | E14 | A230.L128 16fcaf3a0f01 | B230.L213 859e6feb3f48 | 1 | 4 | 64ba90221a70 |

## 八个原引文与限定检索

| 槽 | 实际符号 | 定义范围 | 引文范围 | E 首行 | B/LF/CR/TAB | 含尾 SHA | 命题 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Q01 | fatent_init | F.L348-355 | F.L350-352 | 138 | 71/3/0/6 | dd0117b6c73a | 依次把计数、编号置零并清 ent32_p。 |
| Q02 | fatent_init | F.L348-355 | F.L354 | 149 | 28/1/0/2 | 5567459b982c | 初始化的最后一次实际赋值清 fat_inode。 |
| Q03 | fatent_set_entry | F.L357-361 | F.L359-360 | 158 | 53/2/0/4 | 1c5dfda5f39e | 写入给定编号，随后清 ent32_p。 |
| Q04 | fatent_brelse | F.L363-372 | F.L366 | 168 | 28/1/0/2 | 3c4aeb5a88e0 | 清理入口首先清 ent32_p。 |
| Q05 | fatent_brelse | F.L363-372 | F.L369 | 177 | 22/1/0/2 | 15fee3525b40 | 清理入口把 nr_bhs 写成零。 |
| Q06 | fatent_brelse | F.L363-372 | F.L371 | 186 | 28/1/0/2 | 5567459b982c | 清理入口把 fat_inode 写为空指针。 |
| Q07 | fat_valid_entry | F.L374-377 | F.L376 | 195 | 61/1/0/2 | b8645b9634d5 | 左项检查含下界，只有通过才比较严格上界。 |
| Q08 | FAT_START_ENT | U.L61 | U.L61 | 204 | 26/1/0/3 | f57651fb0bc7 | 该快照的数据表项起始编号为 2。 |

逐字重切固定定义体，每段 1–3 行。E 八处，其余五件各零，作者与本席复核 P6 均为 8/8/0。公约 CONV L6 启动引句及 PROTOCOL L22 的标题摘要已另回切。

| 整词 | 前 lead | G00 lead | 执行父 | time | time 定义 |
| --- | --- | --- | --- | --- | --- |
| fatent_init | 0/0 | 1/4 | 0/0 | 1/1 | 349 |
| fatent_set_entry | 0/0 | 1/3 | 0/0 | 1/1 | 358 |
| fatent_brelse | 0/0 | 1/5 | 0/0 | 1/1 | 364 |
| fat_valid_entry | 0/0 | 1/3 | 0/0 | 1/1 | 375 |

前三面分别固定 4ebd588472de、4196f1a33f6c、bbab61ed8fc5，域为 agent-workspace。time 域为 mykernel，四处全是 F 定义；G00 lead 命中 300 合同。声明、注释及真调用的分类已逐物理行复核。F L2–3、379–388 和 INODE L549–562 明确头守卫及注释范围。C57 的旧题为目录与缓冲消费者，C187 为别名与槽，C218 为 mode、attrs 与 inode，C224 为短项半字及 size。

## R229-01 两个原入口与 D00-229

本席分别从固定 D229 及逻辑首笔 FIRST229 起读各自原键。D230 L41 登记了两个入口对象，各自独立重开固定 C299 @ 4ebd588472de。下表给每侧的原键、原值类型及值摘要。

| 入口 | 原键 | 物理原窗 | 原类型 | 值 SHA |
| --- | --- | --- | --- | --- |
| D229 | /new_technical_gap/related_prior_scope/common_evidence | D229.L44 | str | fc63058e9797 |
| D229 | /source_ranges/C299.L817-824 | D229.L26 | dict | 327f5eaed76f |
| D229 | /source_ranges/C299.L817-824/uses/0 | D229.L26 | str | 99ca0a21741e |
| D229 | /first_recorded_at | FIRST229.L7 | str | 494c2e7f7644 |
| D229 | /related_prior_scope | FIRST229.L23-687 | dict | 64e528778795 |
| D229 | /new_technical_first_original/fields/related_prior_scope | D229.L45 | dict | 20cdc057e7ca |
| D229 | /consumption_index/current_first_original/fields/related_prior_scope | D229.L27 | dict | 20cdc057e7ca |
| FIRST229 | /related_prior_scope/common_evidence | FIRST229.L686 | str | fc63058e9797 |
| FIRST229 | /source_ranges/C299.L817-824 | FIRST229.L46450-46464 | dict | 327f5eaed76f |
| FIRST229 | /source_ranges/C299.L817-824/uses/0 | FIRST229.L46462 | str | 99ca0a21741e |
| FIRST229 | /first_recorded_at | FIRST229.L7 | str | 494c2e7f7644 |
| FIRST229 | /related_prior_scope | FIRST229.L23-687 | dict | 64e528778795 |

| 各自重切的 C299 窗 | B/LF/CR/TAB | 含尾 SHA | 所证 |
| --- | --- | --- | --- |
| C299.L817-824 | 2331/8/0/0 | 976f50f947e1 | 旧两卡都止于 824 |
| C299.L820 | 243/1/0/0 | 24aed10ebb5b | 交付导航 |
| C299.L825 | 634/1/0/0 | 8e251f3b2ed7 | 78 旧根、七邻门与同次构建调用消费条件 |
| C299.L817-825 | 2965/9/0/0 | c45bf13bd5ae | 纳入实质条款的补正窗 |

D229 L44 和 FIRST229 L686 均原存 C299.L817-824。两张卡及 uses/0 原值一致，D229 L45 和 L27 的两个投影回到真正 FIRST229 L23–687。首时为 2026-12-21T02:05:11.210493+08:00。T229、E229 原卡 C299 L817–826 的 SHA 6658479219c6 已含 L825。当前 M L45、T L35、E L34 的两入口各回 D230 L41，并核尾签 L402。D230 与 FIRST230 各自有 C299 L825，U230 新门另有 C300 L416 的实际授权及同次消费条件。

两侧原门的 20 字段、原权限、三个阻断布尔、78 原根及 KD112-GAP-05 至 08、TS113-GAP-06 至 08 的七个邻门，均按各自原件重开。两图原冻结样本及提出者和首时核同。签词为 D229 入口补正成立、FIRST229 入口补正成立，本席签闭 R229-01。原 D00-229 仅此一项，本席另签 D00-229 已闭。U229-01 继续技术待证。

## 历史原根、账与本次新技术门

I229 为 96363 字节、782 行，Git Blob 814dd452b816，文件 SHA bf3a63f294f9。AD229 L87–868 从字节偏移 3831 原样嵌入，公开行号等于原行加 86。I229 L489–689 共 201 个完整限定 ID，六列签词原窗共 26375 字节，SHA 3719a2bd777e，I229 L782 为实签。前 199 行另核 D229 L47–245、I228 L379–577 对应的 AD228 L467–665。末两项各沿 U229、R229 首登。

旧技术门 79 项、56 个发布原件、968 个原根字段。前 55 件 448 个实签字段，原角色 312 处，显式布尔／零／空 730 处，旁证 106 处、父节点 2 处，逐键核原型、值和窗。本表以原限定 ID 定位，每行给固定来源、根键、原窗含尾 SHA、字段数和 D230 的有类型索引行。

| 原技术门 | 原件 @ 固定版 | 根键 | 含尾窗与 SHA | 字段数 | D230 行 |
| --- | --- | --- | --- | --- | --- |
| CORE-KERNEL-PACKED-BCD-174::U174-01 | OD174 @ b1399c949365 | /evidence_boundaries/0 | OD174.L51-67 56456540ca82 | 10 | 249 |
| CORE-KERNEL-PACKED-BCD-174::U174-02 | OD174 @ b1399c949365 | /evidence_boundaries/1 | OD174.L68-82 4777fd42503f | 10 | 250 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | OD175 @ 3221fd6694e9 | /evidence_boundaries/0 | OD175.L527-546 f9ae19f9c959 | 11 | 251 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | OD175 @ 3221fd6694e9 | /evidence_boundaries/1 | OD175.L547-562 c29f337548a2 | 10 | 252 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01 | OD176 @ bebc77514916 | /evidence_boundaries/0 | OD176.L474-493 81d43d608ab2 | 10 | 253 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02 | OD176 @ bebc77514916 | /evidence_boundaries/1 | OD176.L494-508 3cbbccd83692 | 10 | 254 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-01 | OD177 @ b96fa017a84c | /evidence_boundaries/0 | OD177.L841-875 1adf4dc58399 | 11 | 255 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-02 | OD177 @ b96fa017a84c | /evidence_boundaries/1 | OD177.L876-898 9202cfcf5af9 | 11 | 256 |
| MyOS2:178:U178-01 | OD178 @ 44222d7c168a | /evidence_boundaries/0 | OD178.L472-506 588cf47ee207 | 12 | 257 |
| MyOS2:178:U178-02 | OD178 @ 44222d7c168a | /evidence_boundaries/1 | OD178.L507-540 a8b895ad6c59 | 12 | 258 |
| MyOS2:178:U178-03 | OD178 @ 44222d7c168a | /evidence_boundaries/2 | OD178.L541-569 8cabcfcb68b4 | 12 | 259 |
| MyOS2:178:U178-04 | OD178 @ 44222d7c168a | /evidence_boundaries/3 | OD178.L570-602 8660d3953c3f | 12 | 260 |
| MyOS2:179:U179-01 | OD179 @ 6ffe327fdab7 | /current_evidence_boundaries/0 | OD179.L733-773 b693c5f7f138 | 11 | 261 |
| MyOS2:179:U179-02 | OD179 @ 6ffe327fdab7 | /current_evidence_boundaries/1 | OD179.L774-814 731c3e534b2f | 11 | 262 |
| MyOS2:180:U180-01 | OD180 @ 341c0ed276d6 | /new_technical_items/0 | OD180.L507-545 697552d90a76 | 11 | 263 |
| MyOS2:180:U180-02 | OD180 @ 341c0ed276d6 | /new_technical_items/1 | OD180.L546-568 26e503ca2de4 | 11 | 264 |
| MyOS2:181:U181-01 | OD181 @ f604678d9ef1 | /new_technical_gaps/0 | OD181.L799-853 1ec50249dd4a | 12 | 265 |
| MyOS2:181:U181-02 | OD181 @ f604678d9ef1 | /new_technical_gaps/1 | OD181.L854-904 589d566503fe | 11 | 266 |
| MyOS2:182:U182-01 | OD182 @ 792c5000c8c5 | /new_technical_gaps/0 | OD182.L777-793 2b2c5cde6d76 | 11 | 267 |
| MyOS2:182:U182-02 | OD182 @ 792c5000c8c5 | /new_technical_gaps/1 | OD182.L794-809 111b38787c92 | 11 | 268 |
| MyOS2:183:U183-01 | OD183 @ e6afac9fce0a | /new_technical_gaps/0 | OD183.L736-754 416366a97e86 | 11 | 269 |
| MyOS2:183:U183-02 | OD183 @ e6afac9fce0a | /new_technical_gaps/1 | OD183.L755-770 f4db8f7a5d4a | 11 | 270 |
| MyOS2:184:U184-01 | OD184 @ 2c5f2b3a0c4c | /new_technical_gaps/0 | OD184.L1088-1098 f067e1e05d03 | 11 | 271 |
| MyOS2:184:U184-02 | OD184 @ 2c5f2b3a0c4c | /new_technical_gaps/1 | OD184.L1099-1109 ecd7329838b4 | 11 | 272 |
| MyOS2:184:U184-03 | OD184 @ 2c5f2b3a0c4c | /new_technical_gaps/2 | OD184.L1110-1120 7955c3a7a7f2 | 11 | 273 |
| MyOS2:185:U185-01 | OD185 @ 3e453ef865ee | /new_technical_gaps/0 | OD185.L1869-1892 bcd81c7cf655 | 11 | 274 |
| MyOS2:185:U185-02 | OD185 @ 3e453ef865ee | /new_technical_gaps/1 | OD185.L1893-1908 3e5c74b88cf8 | 11 | 275 |
| MyOS2:186:U186-01 | OD186 @ a920ec4d1014 | /new_technical_gaps/0 | OD186.L3733-3748 559cc037ee23 | 11 | 276 |
| MyOS2:186:U186-02 | OD186 @ a920ec4d1014 | /new_technical_gaps/1 | OD186.L3749-3764 742018361e7a | 11 | 277 |
| MyOS2:186:U186-03 | OD186 @ a920ec4d1014 | /new_technical_gaps/2 | OD186.L3765-3781 deff99067b86 | 11 | 278 |
| MyOS2:187:U187-01 | OD187 @ c7ec472fb901 | /new_technical_gaps/0 | OD187.L908-923 171c4102cb71 | 11 | 279 |
| MyOS2:187:U187-02 | OD187 @ c7ec472fb901 | /new_technical_gaps/1 | OD187.L924-939 7017848c1caf | 11 | 280 |
| MyOS2:188:U188-01 | OD188 @ 40460128d004 | /new_technical_gaps/0 | OD188.L930-940 61798bf7a2ff | 11 | 281 |
| MyOS2:188:U188-02 | OD188 @ 40460128d004 | /new_technical_gaps/1 | OD188.L941-951 52a8c694e7f2 | 11 | 282 |
| MyOS2:189:U189-01 | OD189 @ e8a607809191 | /new_technical_gaps/0 | OD189.L2126-2160 7d91989865cc | 11 | 283 |
| MyOS2:189:U189-02 | OD189 @ e8a607809191 | /new_technical_gaps/1 | OD189.L2161-2189 1bdccdb849c3 | 11 | 284 |
| MyOS2:190:U190-01 | OD190 @ 06c13a4e7176 | /new_technical_gaps/0 | OD190.L913-928 cf4b5504dec9 | 11 | 285 |
| MyOS2:190:U190-02 | OD190 @ 06c13a4e7176 | /new_technical_gaps/1 | OD190.L929-943 e1e5e305c849 | 11 | 286 |
| MyOS2:191:U191-01 | OD191 @ bca848e9ff22 | /new_technical_gaps/0 | OD191.L1920-1936 b6d773508bb7 | 11 | 287 |
| MyOS2:191:U191-02 | OD191 @ bca848e9ff22 | /new_technical_gaps/1 | OD191.L1937-1951 a0a4c1a9adc5 | 11 | 288 |
| MyOS2:192:U192-01 | OD192 @ 5d728b2a17cd | /new_technical_gaps/0 | OD192.L3353-3399 61ecd11e0dca | 11 | 289 |
| MyOS2:192:U192-02 | OD192 @ 5d728b2a17cd | /new_technical_gaps/1 | OD192.L3400-3434 e9505acc85e7 | 11 | 290 |
| MyOS2:193:U193-01 | OD193 @ 6d5a42f56122 | /new_technical_gaps/0 | OD193.L266 a9a5c78a2bc6 | 11 | 291 |
| MyOS2:194:U194-01 | OD194 @ 1c334a46913b | /new_technical_gaps/0 | OD194.L315 68bcd3d05fbc | 11 | 292 |
| MyOS2:195:U195-01 | OD195 @ 5609a30d6b6b | /new_technical_gaps/0 | OD195.L233 3ac724bd08d8 | 11 | 293 |
| MyOS2:196:U196-01 | OD196 @ c1f4a50dcee0 | /new_technical_gaps/0 | OD196.L175 93e9c6b2e554 | 11 | 294 |
| MyOS2:197:U197-01 | OD197 @ cc6afad68774 | /new_technical_gaps/0 | OD197.L252 44a31fb5f001 | 12 | 295 |
| MyOS2:198:U198-01 | OD198 @ b726e21576be | /new_technical_gaps/0 | OD198.L418 9850985475bc | 14 | 296 |
| MyOS2:199:U199-01 | OD199 @ e0e958f2f59d | /new_technical_gaps/0 | OD199.L170 48c16976fc83 | 13 | 297 |
| MyOS2:200:U200-01 | OD200 @ 1e3cea1b4afd | /new_technical_gaps/0 | OD200.L166 cbcc3514c58f | 9 | 298 |
| MyOS2:201:U201-01 | OD201 @ 98129d5da5ed | /new_technical_gaps/0 | OD201.L174 c6c452515dd3 | 10 | 299 |
| MyOS2:202:U202-01 | OD202 @ 477102a8ac40 | /new_technical_gaps/0 | OD202.L148 871cf9a129ed | 9 | 300 |
| MyOS2:203:U203-01 | OD203 @ a057d8d960e4 | /new_technical_gaps/0 | OD203.L152 e3c29607255d | 11 | 301 |
| MyOS2:204:U204-01 | OD204 @ 37f4f7283f87 | /new_technical_gaps/0 | OD204.L158 84abf0e32ef0 | 12 | 302 |
| MyOS2:205:U205-01 | OD205 @ 8a36a195b4bd | /new_technical_gaps/0 | OD205.L167 e8652db29612 | 12 | 303 |
| MyOS2:206:U206-01 | OD206 @ f0a53e9be8cc | /new_technical_gaps/0 | OD206.L683 7e915d0869d8 | 12 | 304 |
| MyOS2:207:U207-01 | OD207 @ b95a7b943914 | /new_technical_gaps/0 | OD207.L1209-1328 8ed20b9ab9c6 | 10 | 305 |
| MyOS2:208:U208-01 | OD208 @ 00c3e397cfe8 | /history_records/129 | OD208.L5841 dfd7258f4f33 | 10 | 306 |
| MyOS2:209:U209-01 | OD209 @ c1aa06f3db5c | /new_technical_gaps/0 | OD209.L1210 3e8e152ad43e | 9 | 307 |
| MyOS2:210:U210-01 | OD210 @ 70ec23a6e021 | /new_technical_gaps/0 | OD210.L187 dc942d988a7c | 10 | 308 |
| MyOS2:211:U211-01 | OD211 @ 65bdd0f9361d | /new_technical_gap | OD211.L201 21e8c5561356 | 10 | 309 |
| MyOS2:212:U212-01 | OD212 @ 3c125777367a | /new_technical_gap | OD212.L505 619b032fd771 | 11 | 310 |
| MyOS2:213:U213-01 | OD213 @ ec37b2660cd3 | /new_technical_gap | OD213.L1976 3bf4e4068767 | 10 | 311 |
| MyOS2:214:U214-01 | OD214 @ ab5082b86f47 | /new_technical_gap/gates | OD214.L3200 7c7ff8eb5892 | 10 | 312 |
| MyOS2:215:U215-01 | D215 @ db74f81d30f9 | /new_technical_gap/gate | D215.L4917 694ff0864d25 | 10 | 313 |
| MyOS2:216:U216-01 | D216 @ d4b4805b5cd6 | /new_technical_gap | D216.L3735 f5251389869a | 11 | 314 |
| MyOS2:217:U217-01 | D217 @ aac6ed240413 | /new_technical_gap | D217.L117 7bfa733e546e | 14 | 315 |
| MyOS2:218:U218-01 | D218 @ de0a3519c60a | /new_technical_gap | D218.L461 4f0134a95f8c | 15 | 316 |
| MyOS2:219:U219-01 | D219 @ 10f03c00a907 | /new_technical_gap | D219.L469 c4fbd28055fc | 15 | 317 |
| MyOS2:220:U220-01 | D220 @ b66fb134d84a | /new_technical_gap | D220.L118 1f37f2fb67bd | 15 | 318 |
| MyOS2:221:U221-01 | D221 @ 9810123f7254 | /new_technical_gap | D221.L302 f2f9f8742b97 | 20 | 319 |
| MyOS2:222:U222-01 | D222 @ bff88e261b48 | /new_technical_gap | D222.L367 83d85f2133a7 | 20 | 320 |
| MyOS2:223:U223-01 | D223 @ f87b6085b1a0 | /new_technical_gap | D223.L395 7aa15f6b03a5 | 22 | 321 |
| MyOS2:224:U224-01 | D224 @ 1031eea0aeac | /new_technical_gap | D224.L416 6e3d503a5491 | 22 | 322 |
| MyOS2:225:U225-01 | D225 @ edd14796a535 | /new_technical_gap | D225.L40 f7ae2f8afa7d | 22 | 323 |
| MyOS2:226:U226-01 | D226 @ 24f58445072b | /new_technical_gap | D226.L43 bc1f93b071ab | 22 | 324 |
| MyOS2:227:U227-01 | D227 @ 4e2486c25b41 | /new_technical_gap | D227.L41 5a277a45ec9c | 20 | 325 |
| MyOS2:228:U228-01 | D228 @ 653a77340578 | /new_technical_gap | D228.L43 b6be043c02b3 | 20 | 326 |
| MyOS2:229:U229-01 | D229 @ bbab61ed8fc5 | /new_technical_gap | D229.L44 982ee9bada3a | 20 | 327 |

上表原件的仓库路径与固定 Blob 由 D230 /original_source_signatures 的 56 个来源卡独立回取。D230 物理行 329–384 依原件顺序存放。D229 自身的实头签词另见 R230-01。

| 批 | 作者冻结 | 具名审后 | 冻结原窗 | 逐项签词原窗 | 签署原窗 |
| --- | --- | --- | --- | --- | --- |
| 216 | 89/6/66/161 | 94/3/66/163 | D216.L3480 | AD216.L311-473 | AD216.L477 |
| 217 | 94/3/67/164 | 97/3/67/167 | D217.L25 | AD217.L300-466 | AD217.L470 |
| 218 | 97/3/68/168 | 100/3/68/171 | D218.L202 | AD218.L322-492 | AD218.L496 |
| 219 | 100/3/69/172 | 103/3/69/175 | D219.L201 | AD219.L254-428 | AD219.L432 |
| 220 | 103/3/70/176 | 106/3/70/179 | D220.L33 | AD220.L371-549 | AD220.L557 |
| 221 | 106/3/71/180 | 109/2/71/182 | D221.L37 | AD221.L373-554 | AD221.L562 |
| 222 | 109/2/72/183 | 111/1/72/184 | D222.L39 | AD222.L405-588 | AD222.L738 |
| 223 | 111/1/73/185 | 112/1/73/186 | D223.L39 | AD223.L407-592 | AD223.L747 |
| 224 | 112/1/74/187 | 113/1/74/188 | D224.L38 | AD224.L425-612 | AD224.L790 |
| 225 | 113/1/75/189 | 114/1/75/190 | D225.L32 | AD225.L469-658 | AD225.L763 |
| 226 | 114/1/76/191 | 115/2/76/193 | D226.L337 | AD226.L455-647 | AD226.L772 |
| 227 | 115/2/77/194 | 117/1/77/195 | D227.L380 | AD227.L410-604 | AD227.L765 |
| 228 | 117/1/78/196 | 118/3/78/199 | D228.L389 | AD228.L467-665 | AD228.L868 |
| 229 | 118/3/79/200 | 121/1/79/201 | D229.L396 | I229.L489-689 | I229.L782 |

| 历史图 | A 原窗 | B 原窗 | 各图全量 | 各图三样 |
| --- | --- | --- | --- | --- |
| original_223 | A223.L46-127 | B223.L57-146 | 72/32/40/32 | 27/12/15/12 |
| correction_224_of_223 | A224.L130-154 | B224.L154-172 | 72/32/40/32 | 27/12/15/12 |
| original_224 | A224.L48-129 | B224.L58-147 | 72/36/36/36 | 27/13/14/13 |
| original_225 | A225.L44-123 | B225.L44-133 | 72/30/42/30 | 27/11/16/11 |
| original_226 | A226.L50-151 | B226.L52-161 | 90/54/36/54 | 30/19/11/19 |
| original_227 | A227.L64-187 | B227.L52-186 | 120/54/66/81 | 45/25/20/44 |
| original_228 | A228.L54-151 | B228.L52-141 | 80/61/19/61 | 30/23/7/23 |
| original_229 | A229.L70-199 | B229.L65-209 | 120/95/25/125 | 36/29/7/39 |

224 对 223 的补正每图重开 16 个真实格，分别再并入各自旧图。226、227、228、229 两图冻结样本分别复开 60、90、60、72 个格。229 实图 A 的定义 56+j、格 70+13×(i−1)+j，B 箭头 65+12×(j−1)、格在对应箭头后第 i 行。

U230-01 由 MYOS2-LEAD-002-CODEX-EXEC-90 于 2026-12-21T02:51:28.323760+08:00 首登。已核 FIRST230 L2–22 的身份、首时、布尔值、所需权限与重开条件，L23 起为先前 79 个真实原根与邻门，L722 起为当时已签 A/B 六个样本。L3098 的 sample_count 为 6。D230 L43 的新门与完整首笔逐字段相等。187 两门、218 和 224 各自归属既有对象。同一实际构建中四入口的选体、同一内存游标的调用次序、成员值及返回消费需要 Owner 另授范围和可归属的非敏感同次原证。技术待证数从 79 增为 80。

## 逐项具名签词

前 201 项按 I229 原顺序逐行给本席签词、前签、原行及 D230 冻结位置。原行摘要含尾 LF。R229-01 两侧的签闭与 D00-229 另签见上文。最后两行分别是作者首登技术门及本席首登文档退回。

| 限定 ID | 本次签词 | 前签／来源 | I229 / AD229 | D230 | 复核依据 |
| --- | --- | --- | --- | --- | --- |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-01 | 维持已闭 | 维持已闭 | 489 / 575 | 47 | I229 L489 六列原签 b4684b3e0dda |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-02 | 维持已闭 | 维持已闭 | 490 / 576 | 48 | I229 L490 六列原签 e33eeda95618 |
| CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173::R173-01 | 维持已闭 | 维持已闭 | 491 / 577 | 49 | I229 L491 六列原签 12f757c30555 |
| CORE-KERNEL-PACKED-BCD-174::R174-01 | 维持已闭 | 维持已闭 | 492 / 578 | 50 | I229 L492 六列原签 b441b1d2b50c |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-01 | 维持已闭 | 维持已闭 | 493 / 579 | 51 | I229 L493 六列原签 358f94b7a846 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-02 | 维持已闭 | 维持已闭 | 494 / 580 | 52 | I229 L494 六列原签 c1ebf7bf1634 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-01 | 维持已闭 | 维持已闭 | 495 / 581 | 53 | I229 L495 六列原签 41b17ae4ed4f |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-02 | 维持已闭 | 维持已闭 | 496 / 582 | 54 | I229 L496 六列原签 2b4769333979 |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-01 | 维持已闭 | 维持已闭 | 497 / 583 | 55 | I229 L497 六列原签 2fef3297e6f9 |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-02 | 维持已闭 | 维持已闭 | 498 / 584 | 56 | I229 L498 六列原签 98094e2b943c |
| CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183::R183-01 | 维持已闭 | 维持已闭 | 499 / 585 | 57 | I229 L499 六列原签 673a8cb5f64b |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-01 | 维持已闭 | 维持已闭 | 500 / 586 | 58 | I229 L500 六列原签 1c9bf1f7074f |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-02 | 维持已闭 | 维持已闭 | 501 / 587 | 59 | I229 L501 六列原签 1124b757c828 |
| CORE-KERNEL-ERRNO-NAME-LOOKUP-185::R185-01 | 维持已闭 | 维持已闭 | 502 / 588 | 60 | I229 L502 六列原签 e43a99c8d438 |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-01 | 维持已闭 | 维持已闭 | 503 / 589 | 61 | I229 L503 六列原签 b03b23f99f88 |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-02 | 维持已闭 | 维持已闭 | 504 / 590 | 62 | I229 L504 六列原签 4731ccf3d48d |
| CORE-KERNEL-FAT-ALIAS-CHECKSUM-187::R187-01 | 维持已闭 | 维持已闭 | 505 / 591 | 63 | I229 L505 六列原签 069df914ccf4 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-01 | 维持已闭 | 维持已闭 | 506 / 592 | 64 | I229 L506 六列原签 49715f399382 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-02 | 维持已闭 | 维持已闭 | 507 / 593 | 65 | I229 L507 六列原签 d11d1383b17e |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-03 | 维持已闭 | 维持已闭 | 508 / 594 | 66 | I229 L508 六列原签 ebf18e789a46 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-01 | 维持已闭 | 维持已闭 | 509 / 595 | 67 | I229 L509 六列原签 a1a22a6ae4a1 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-02 | 维持已闭 | 维持已闭 | 510 / 596 | 68 | I229 L510 六列原签 779bbd4607c3 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-03 | 维持已闭 | 维持已闭 | 511 / 597 | 69 | I229 L511 六列原签 d138e445883d |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-01 | 维持已闭 | 维持已闭 | 512 / 598 | 70 | I229 L512 六列原签 231cbf0a5032 |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-02 | 维持已闭 | 维持已闭 | 513 / 599 | 71 | I229 L513 六列原签 cb89a270201c |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-01 | 维持已闭 | 维持已闭 | 514 / 600 | 72 | I229 L514 六列原签 3503d319d9f4 |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-02 | 维持已闭 | 维持已闭 | 515 / 601 | 73 | I229 L515 六列原签 13c6e6f3c5f3 |
| CORE-KERNEL-ATA-FLUSH-CAPABILITY-193::R193-01 | 维持已闭 | 维持已闭 | 516 / 602 | 74 | I229 L516 六列原签 f6c5b666fbb1 |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-01 | 维持已闭 | 维持已闭 | 517 / 603 | 75 | I229 L517 六列原签 27707e860553 |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-02 | 维持已闭 | 维持已闭 | 518 / 604 | 76 | I229 L518 六列原签 23db1e2585da |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-01 | 维持已闭 | 维持已闭 | 519 / 605 | 77 | I229 L519 六列原签 8f1080811976 |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-02 | 维持已闭 | 维持已闭 | 520 / 606 | 78 | I229 L520 六列原签 d98ceff28e9c |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-01 | 维持已闭 | 维持已闭 | 521 / 607 | 79 | I229 L521 六列原签 9eb69b827c25 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-02 | 维持已闭 | 维持已闭 | 522 / 608 | 80 | I229 L522 六列原签 0be7c9257260 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-03 | 维持已闭 | 维持已闭 | 523 / 609 | 81 | I229 L523 六列原签 d3b83828e501 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-01 | 维持已闭 | 维持已闭 | 524 / 610 | 82 | I229 L524 六列原签 f2cd50eab990 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-02 | 维持已闭 | 维持已闭 | 525 / 611 | 83 | I229 L525 六列原签 251f61605a50 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-03 | 维持已闭 | 维持已闭 | 526 / 612 | 84 | I229 L526 六列原签 bc6c8d0169ac |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-04 | 维持已闭 | 维持已闭 | 527 / 613 | 85 | I229 L527 六列原签 a05cca4908ec |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-05 | 维持已闭 | 维持已闭 | 528 / 614 | 86 | I229 L528 六列原签 387abbe3d4e0 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-01 | 维持已闭 | 维持已闭 | 529 / 615 | 87 | I229 L529 六列原签 6eb7d7edd568 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-02 | 维持已闭 | 维持已闭 | 530 / 616 | 88 | I229 L530 六列原签 faae0d60f536 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-03 | 维持已闭 | 维持已闭 | 531 / 617 | 89 | I229 L531 六列原签 73ade60e7172 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-04 | 维持已闭 | 维持已闭 | 532 / 618 | 90 | I229 L532 六列原签 7dc749520f27 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-01 | 维持已闭 | 维持已闭 | 533 / 619 | 91 | I229 L533 六列原签 d7fbbe2cafe8 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-02 | 维持已闭 | 维持已闭 | 534 / 620 | 92 | I229 L534 六列原签 8cd943edb3a6 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-03 | 维持已闭 | 维持已闭 | 535 / 621 | 93 | I229 L535 六列原签 44c60ade4aa7 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-04 | 维持已闭 | 维持已闭 | 536 / 622 | 94 | I229 L536 六列原签 2e31276890bc |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-05 | 维持已闭 | 维持已闭 | 537 / 623 | 95 | I229 L537 六列原签 19ce156e8ded |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-01 | 维持已闭 | 维持已闭 | 538 / 624 | 96 | I229 L538 六列原签 07be988819c6 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-02 | 维持已闭 | 维持已闭 | 539 / 625 | 97 | I229 L539 六列原签 cea86af7d3cc |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-03 | 维持已闭 | 维持已闭 | 540 / 626 | 98 | I229 L540 六列原签 ae7d14535f18 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-04 | 维持已闭 | 维持已闭 | 541 / 627 | 99 | I229 L541 六列原签 46d3726ca4b5 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-01 | 维持已闭 | 维持已闭 | 542 / 628 | 100 | I229 L542 六列原签 087ba80ce878 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-02 | 维持已闭 | 维持已闭 | 543 / 629 | 101 | I229 L543 六列原签 4af93d311407 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-03 | 维持已闭 | 维持已闭 | 544 / 630 | 102 | I229 L544 六列原签 c65131372b14 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-04 | 维持已闭 | 维持已闭 | 545 / 631 | 103 | I229 L545 六列原签 327aff080aee |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-05 | 维持已闭 | 维持已闭 | 546 / 632 | 104 | I229 L546 六列原签 b1f294e84009 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-01 | 维持已闭 | 维持已闭 | 547 / 633 | 105 | I229 L547 六列原签 43876eb9c2d5 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-02 | 维持已闭 | 维持已闭 | 548 / 634 | 106 | I229 L548 六列原签 16118a33a915 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-03 | 维持已闭 | 维持已闭 | 549 / 635 | 107 | I229 L549 六列原签 c937709ad936 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-01 | 维持已闭 | 维持已闭 | 550 / 636 | 108 | I229 L550 六列原签 00aaf540c614 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-02 | 维持已闭 | 维持已闭 | 551 / 637 | 109 | I229 L551 六列原签 06d8c74559fd |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-03 | 维持已闭 | 维持已闭 | 552 / 638 | 110 | I229 L552 六列原签 bc6524a3ce22 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-04 | 维持已闭 | 维持已闭 | 553 / 639 | 111 | I229 L553 六列原签 f4dba4a24e63 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-05 | 维持已闭 | 维持已闭 | 554 / 640 | 112 | I229 L554 六列原签 89430aa85064 |
| CORE-KERNEL-CPU-CAPABILITY-WORDS-204::R204-01 | 维持已闭 | 维持已闭 | 555 / 641 | 113 | I229 L555 六列原签 7f02d4c5a0d5 |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-01 | 维持已闭 | 维持已闭 | 556 / 642 | 114 | I229 L556 六列原签 8688e1fe1878 |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-02 | 维持已闭 | 维持已闭 | 557 / 643 | 115 | I229 L557 六列原签 babf1685c619 |
| CORE-KERNEL-PACKED-BCD-174::U174-01 | 维持技术待证 | 维持技术待证 | 558 / 644 | 116 | I229 L558 六列原签 90392a8d888e |
| CORE-KERNEL-PACKED-BCD-174::U174-02 | 维持技术待证 | 维持技术待证 | 559 / 645 | 117 | I229 L559 六列原签 3cb7ea006721 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | 维持技术待证 | 维持技术待证 | 560 / 646 | 118 | I229 L560 六列原签 d99fbd4f4b0f |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | 维持技术待证 | 维持技术待证 | 561 / 647 | 119 | I229 L561 六列原签 f14a080fd30a |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01 | 维持技术待证 | 维持技术待证 | 562 / 648 | 120 | I229 L562 六列原签 87e56543391e |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02 | 维持技术待证 | 维持技术待证 | 563 / 649 | 121 | I229 L563 六列原签 cba59155f8fb |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-01 | 维持技术待证 | 维持技术待证 | 564 / 650 | 122 | I229 L564 六列原签 27bfcf8a3b5c |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-02 | 维持技术待证 | 维持技术待证 | 565 / 651 | 123 | I229 L565 六列原签 2a65325740a0 |
| MyOS2:178:U178-01 | 维持技术待证 | 维持技术待证 | 566 / 652 | 124 | I229 L566 六列原签 49f822247ec6 |
| MyOS2:178:U178-02 | 维持技术待证 | 维持技术待证 | 567 / 653 | 125 | I229 L567 六列原签 ac8a672c63a1 |
| MyOS2:178:U178-03 | 维持技术待证 | 维持技术待证 | 568 / 654 | 126 | I229 L568 六列原签 4ba4cdf3d088 |
| MyOS2:178:U178-04 | 维持技术待证 | 维持技术待证 | 569 / 655 | 127 | I229 L569 六列原签 58b1a679b479 |
| MyOS2:179:U179-01 | 维持技术待证 | 维持技术待证 | 570 / 656 | 128 | I229 L570 六列原签 4b8aef35391f |
| MyOS2:179:U179-02 | 维持技术待证 | 维持技术待证 | 571 / 657 | 129 | I229 L571 六列原签 3ab33fdb7a4b |
| MyOS2:180:U180-01 | 维持技术待证 | 维持技术待证 | 572 / 658 | 130 | I229 L572 六列原签 a2ef8b77b276 |
| MyOS2:180:U180-02 | 维持技术待证 | 维持技术待证 | 573 / 659 | 131 | I229 L573 六列原签 8caaeaf2e2d7 |
| MyOS2:181:U181-01 | 维持技术待证 | 维持技术待证 | 574 / 660 | 132 | I229 L574 六列原签 afbe61aa61d1 |
| MyOS2:181:U181-02 | 维持技术待证 | 维持技术待证 | 575 / 661 | 133 | I229 L575 六列原签 203f48e58836 |
| MyOS2:182:U182-01 | 维持技术待证 | 维持技术待证 | 576 / 662 | 134 | I229 L576 六列原签 5520683a4b86 |
| MyOS2:182:U182-02 | 维持技术待证 | 维持技术待证 | 577 / 663 | 135 | I229 L577 六列原签 8143c1948bb4 |
| MyOS2:183:U183-01 | 维持技术待证 | 维持技术待证 | 578 / 664 | 136 | I229 L578 六列原签 d9aecbf36b8e |
| MyOS2:183:U183-02 | 维持技术待证 | 维持技术待证 | 579 / 665 | 137 | I229 L579 六列原签 d6d4a9551054 |
| MyOS2:184:U184-01 | 维持技术待证 | 维持技术待证 | 580 / 666 | 138 | I229 L580 六列原签 8161340e2999 |
| MyOS2:184:U184-02 | 维持技术待证 | 维持技术待证 | 581 / 667 | 139 | I229 L581 六列原签 c223a38d96c1 |
| MyOS2:184:U184-03 | 维持技术待证 | 维持技术待证 | 582 / 668 | 140 | I229 L582 六列原签 f4b114086672 |
| MyOS2:185:U185-01 | 维持技术待证 | 维持技术待证 | 583 / 669 | 141 | I229 L583 六列原签 f0371442fcb4 |
| MyOS2:185:U185-02 | 维持技术待证 | 维持技术待证 | 584 / 670 | 142 | I229 L584 六列原签 e6f07bd5b94b |
| MyOS2:186:U186-01 | 维持技术待证 | 维持技术待证 | 585 / 671 | 143 | I229 L585 六列原签 804a89e3c2bf |
| MyOS2:186:U186-02 | 维持技术待证 | 维持技术待证 | 586 / 672 | 144 | I229 L586 六列原签 f5ee12606341 |
| MyOS2:186:U186-03 | 维持技术待证 | 维持技术待证 | 587 / 673 | 145 | I229 L587 六列原签 d18e151ef4b3 |
| MyOS2:187:U187-01 | 维持技术待证 | 维持技术待证 | 588 / 674 | 146 | I229 L588 六列原签 5db5fdf54d71 |
| MyOS2:187:U187-02 | 维持技术待证 | 维持技术待证 | 589 / 675 | 147 | I229 L589 六列原签 fa0e4a951f8b |
| MyOS2:188:U188-01 | 维持技术待证 | 维持技术待证 | 590 / 676 | 148 | I229 L590 六列原签 ae02fbf9528f |
| MyOS2:188:U188-02 | 维持技术待证 | 维持技术待证 | 591 / 677 | 149 | I229 L591 六列原签 094dfee406db |
| MyOS2:189:U189-01 | 维持技术待证 | 维持技术待证 | 592 / 678 | 150 | I229 L592 六列原签 2faa1c112955 |
| MyOS2:189:U189-02 | 维持技术待证 | 维持技术待证 | 593 / 679 | 151 | I229 L593 六列原签 08bc6a47105c |
| MyOS2:190:U190-01 | 维持技术待证 | 维持技术待证 | 594 / 680 | 152 | I229 L594 六列原签 eb6d763ce266 |
| MyOS2:190:U190-02 | 维持技术待证 | 维持技术待证 | 595 / 681 | 153 | I229 L595 六列原签 95c23145bb31 |
| MyOS2:191:U191-01 | 维持技术待证 | 维持技术待证 | 596 / 682 | 154 | I229 L596 六列原签 c598c6164191 |
| MyOS2:191:U191-02 | 维持技术待证 | 维持技术待证 | 597 / 683 | 155 | I229 L597 六列原签 8a2fd9a86cb3 |
| MyOS2:192:U192-01 | 维持技术待证 | 维持技术待证 | 598 / 684 | 156 | I229 L598 六列原签 aa067254e203 |
| MyOS2:192:U192-02 | 维持技术待证 | 维持技术待证 | 599 / 685 | 157 | I229 L599 六列原签 c1bedbe039de |
| MyOS2:193:U193-01 | 维持技术待证 | 维持技术待证 | 600 / 686 | 158 | I229 L600 六列原签 67b98c1ff6e8 |
| MyOS2:194:U194-01 | 维持技术待证 | 维持技术待证 | 601 / 687 | 159 | I229 L601 六列原签 103337f905c9 |
| MyOS2:195:U195-01 | 维持技术待证 | 维持技术待证 | 602 / 688 | 160 | I229 L602 六列原签 8c597b98ac60 |
| MyOS2:196:U196-01 | 维持技术待证 | 维持技术待证 | 603 / 689 | 161 | I229 L603 六列原签 b566f0a20fba |
| MyOS2:197:U197-01 | 维持技术待证 | 维持技术待证 | 604 / 690 | 162 | I229 L604 六列原签 b47a8c55acf6 |
| MyOS2:198:U198-01 | 维持技术待证 | 维持技术待证 | 605 / 691 | 163 | I229 L605 六列原签 0d461f98ef0e |
| MyOS2:199:U199-01 | 维持技术待证 | 维持技术待证 | 606 / 692 | 164 | I229 L606 六列原签 da5adc7dbec6 |
| MyOS2:200:U200-01 | 维持技术待证 | 维持技术待证 | 607 / 693 | 165 | I229 L607 六列原签 e7a9d18b4d44 |
| MyOS2:201:U201-01 | 维持技术待证 | 维持技术待证 | 608 / 694 | 166 | I229 L608 六列原签 1e091b48eefe |
| MyOS2:202:U202-01 | 维持技术待证 | 维持技术待证 | 609 / 695 | 167 | I229 L609 六列原签 27ae5f6da296 |
| MyOS2:203:U203-01 | 维持技术待证 | 维持技术待证 | 610 / 696 | 168 | I229 L610 六列原签 aceb135fbb63 |
| MyOS2:204:U204-01 | 维持技术待证 | 维持技术待证 | 611 / 697 | 169 | I229 L611 六列原签 18bb43e59539 |
| MyOS2:205:U205-01 | 维持技术待证 | 维持技术待证 | 612 / 698 | 170 | I229 L612 六列原签 5e49ec90fe60 |
| MyOS2:206:U206-01 | 维持技术待证 | 维持技术待证 | 613 / 699 | 171 | I229 L613 六列原签 ffe6600d785c |
| MyOS2:207:U207-01 | 维持技术待证 | 维持技术待证 | 614 / 700 | 172 | I229 L614 六列原签 ad7c7575a630 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-01 | 维持已闭 | 维持已闭 | 615 / 701 | 173 | I229 L615 六列原签 d31b298f6866 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-02 | 维持已闭 | 维持已闭 | 616 / 702 | 174 | I229 L616 六列原签 53a5c6191e38 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-03 | 维持已闭 | 维持已闭 | 617 / 703 | 175 | I229 L617 六列原签 9cc6023ab2d2 |
| MyOS2:208:U208-01 | 维持技术待证 | 维持技术待证 | 618 / 704 | 176 | I229 L618 六列原签 c5c67de9d62e |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-01 | 维持已闭 | 维持已闭 | 619 / 705 | 177 | I229 L619 六列原签 117186c058d2 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-02 | 维持已闭 | 维持已闭 | 620 / 706 | 178 | I229 L620 六列原签 4cefd1047263 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-03 | 维持已闭 | 维持已闭 | 621 / 707 | 179 | I229 L621 六列原签 fd7dd48e40cf |
| MyOS2:209:U209-01 | 维持技术待证 | 维持技术待证 | 622 / 708 | 180 | I229 L622 六列原签 72adef4d5701 |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-01 | 维持已闭 | 维持已闭 | 623 / 709 | 181 | I229 L623 六列原签 2abb21fb83c0 |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-02 | 维持已闭 | 维持已闭 | 624 / 710 | 182 | I229 L624 六列原签 fc8e60068b33 |
| MyOS2:210:U210-01 | 维持技术待证 | 维持技术待证 | 625 / 711 | 183 | I229 L625 六列原签 a493a1cd8ca4 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-01 | 维持已闭 | 维持已闭 | 626 / 712 | 184 | I229 L626 六列原签 398d107cf635 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-02 | 维持已闭 | 维持已闭 | 627 / 713 | 185 | I229 L627 六列原签 c99ff300623b |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-03 | 维持已闭 | 维持已闭 | 628 / 714 | 186 | I229 L628 六列原签 e3587ea535dc |
| MyOS2:211:U211-01 | 维持技术待证 | 维持技术待证 | 629 / 715 | 187 | I229 L629 六列原签 70f87c8ec311 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-01 | 维持已闭 | 维持已闭 | 630 / 716 | 188 | I229 L630 六列原签 faa874d0c197 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-02 | 维持已闭 | 维持已闭 | 631 / 717 | 189 | I229 L631 六列原签 8f20f9a5dbb6 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-03 | 维持已闭 | 维持已闭 | 632 / 718 | 190 | I229 L632 六列原签 4583e3d9b202 |
| MyOS2:212:U212-01 | 维持技术待证 | 维持技术待证 | 633 / 719 | 191 | I229 L633 六列原签 3d53ae6d139f |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-01 | 维持已闭 | 维持已闭 | 634 / 720 | 192 | I229 L634 六列原签 9c21f14bc09a |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-02 | 维持已闭 | 维持已闭 | 635 / 721 | 193 | I229 L635 六列原签 194444099491 |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-03 | 维持已闭 | 维持已闭 | 636 / 722 | 194 | I229 L636 六列原签 9e877257ec94 |
| MyOS2:213:U213-01 | 维持技术待证 | 维持技术待证 | 637 / 723 | 195 | I229 L637 六列原签 f223a2433ed2 |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-01 | 维持已闭 | 维持已闭 | 638 / 724 | 196 | I229 L638 六列原签 fe4a727a5640 |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-02 | 维持已闭 | 维持已闭 | 639 / 725 | 197 | I229 L639 六列原签 41660d54a8fb |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-03 | 维持已闭 | 维持已闭 | 640 / 726 | 198 | I229 L640 六列原签 10eecee0edbb |
| MyOS2:214:U214-01 | 维持技术待证 | 维持技术待证 | 641 / 727 | 199 | I229 L641 六列原签 51c788e60d3c |
| CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-01 | 维持已闭 | 维持已闭 | 642 / 728 | 200 | I229 L642 六列原签 95546c88730c |
| CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-02 | 维持已闭 | 维持已闭 | 643 / 729 | 201 | I229 L643 六列原签 11a56eaac869 |
| MyOS2:215:U215-01 | 维持技术待证 | 维持技术待证 | 644 / 730 | 202 | I229 L644 六列原签 f15e73e9b9c8 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-01 | 维持已闭 | 维持已闭 | 645 / 731 | 203 | I229 L645 六列原签 846332bd5c21 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-02 | 维持已闭 | 维持已闭 | 646 / 732 | 204 | I229 L646 六列原签 92674a0519a1 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-03 | 维持已闭 | 维持已闭 | 647 / 733 | 205 | I229 L647 六列原签 67ffdf57d44c |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-04 | 维持已闭 | 维持已闭 | 648 / 734 | 206 | I229 L648 六列原签 8694657cdd3a |
| MyOS2:216:U216-01 | 维持技术待证 | 维持技术待证 | 649 / 735 | 207 | I229 L649 六列原签 55be1aafdb0a |
| CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-01 | 维持已闭 | 维持已闭 | 650 / 736 | 208 | I229 L650 六列原签 9226bf2d92c1 |
| CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-02 | 维持已闭 | 维持已闭 | 651 / 737 | 209 | I229 L651 六列原签 f2c875434367 |
| MyOS2:217:U217-01 | 维持技术待证 | 维持技术待证 | 652 / 738 | 210 | I229 L652 六列原签 338b2038aecf |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-01 | 维持已闭 | 维持已闭 | 653 / 739 | 211 | I229 L653 六列原签 3bacbc712ea2 |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-02 | 维持已闭 | 维持已闭 | 654 / 740 | 212 | I229 L654 六列原签 08a18b58b443 |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-03 | 维持已闭 | 维持已闭 | 655 / 741 | 213 | I229 L655 六列原签 b664c26dd974 |
| MyOS2:218:U218-01 | 维持技术待证 | 维持技术待证 | 656 / 742 | 214 | I229 L656 六列原签 ca327cf89668 |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-01 | 维持已闭 | 维持已闭 | 657 / 743 | 215 | I229 L657 六列原签 39647702ed89 |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-02 | 维持已闭 | 维持已闭 | 658 / 744 | 216 | I229 L658 六列原签 7a6f8406326c |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-03 | 维持已闭 | 维持已闭 | 659 / 745 | 217 | I229 L659 六列原签 f9d8c3fb2b5b |
| MyOS2:219:U219-01 | 维持技术待证 | 维持技术待证 | 660 / 746 | 218 | I229 L660 六列原签 f594b76005c5 |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-01 | 维持已闭 | 维持已闭 | 661 / 747 | 219 | I229 L661 六列原签 48123d237965 |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-02 | 维持已闭 | 维持已闭 | 662 / 748 | 220 | I229 L662 六列原签 fe5df0a3a3f8 |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-03 | 维持已闭 | 维持已闭 | 663 / 749 | 221 | I229 L663 六列原签 f616ada637f8 |
| MyOS2:220:U220-01 | 维持技术待证 | 维持技术待证 | 664 / 750 | 222 | I229 L664 六列原签 75be20ee6a25 |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-01 | 维持已闭 | 维持已闭 | 665 / 751 | 223 | I229 L665 六列原签 a9198194803e |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-02 | 维持已闭 | 维持已闭 | 666 / 752 | 224 | I229 L666 六列原签 cffd963a849c |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-03 | 维持已闭 | 维持已闭 | 667 / 753 | 225 | I229 L667 六列原签 ce5b6b7bebf3 |
| MyOS2:221:U221-01 | 维持技术待证 | 维持技术待证 | 668 / 754 | 226 | I229 L668 六列原签 9b3b60f3b615 |
| CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221::R221-01 | 维持已闭 | 维持已闭 | 669 / 755 | 227 | I229 L669 六列原签 c4e0d7254f8a |
| CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221::R221-02 | 维持已闭 | 维持已闭 | 670 / 756 | 228 | I229 L670 六列原签 424735787960 |
| MyOS2:222:U222-01 | 维持技术待证 | 维持技术待证 | 671 / 757 | 229 | I229 L671 六列原签 99dde8698814 |
| CORE-KERNEL-PCI-FUNCTION-COORDINATES-222::R222-01 | 维持已闭 | 维持已闭 | 672 / 758 | 230 | I229 L672 六列原签 7598b7ac8735 |
| MyOS2:223:U223-01 | 维持技术待证 | 维持技术待证 | 673 / 759 | 231 | I229 L673 六列原签 0ea1c1ef1b62 |
| CORE-KERNEL-PENDING-SIGNAL-SELECTION-223::R223-01 | 维持已闭 | 维持已闭 | 674 / 760 | 232 | I229 L674 六列原签 889ade0549bf |
| MyOS2:224:U224-01 | 维持技术待证 | 维持技术待证 | 675 / 761 | 233 | I229 L675 六列原签 c02d6776d703 |
| CORE-KERNEL-FAT-FIRST-CLUSTER-FIELDS-224::R224-01 | 维持已闭 | 维持已闭 | 676 / 762 | 234 | I229 L676 六列原签 9d0b7a7e1fbd |
| MyOS2:225:U225-01 | 维持技术待证 | 维持技术待证 | 677 / 763 | 235 | I229 L677 六列原签 6cb4db3cea6e |
| CORE-KERNEL-SIGNAL-MASK-WORD-EDITS-225::R225-01 | 维持已闭 | 维持已闭 | 678 / 764 | 236 | I229 L678 六列原签 46c1798f7dc0 |
| MyOS2:226:U226-01 | 维持技术待证 | 维持技术待证 | 679 / 765 | 237 | I229 L679 六列原签 72060373c689 |
| CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226::R226-01 | 维持已闭 | 维持已闭 | 680 / 766 | 238 | I229 L680 六列原签 bd0ca60233c4 |
| CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226::R226-02 | 维持已闭 | 维持已闭 | 681 / 767 | 239 | I229 L681 六列原签 65016e7cfa9b |
| MyOS2:227:U227-01 | 维持技术待证 | 维持技术待证 | 682 / 768 | 240 | I229 L682 六列原签 fe021602fc95 |
| CORE-KERNEL-E820-MAP-LABELS-227::R227-01 | 维持已闭 | 维持已闭 | 683 / 769 | 241 | I229 L683 六列原签 4950be7704b9 |
| MyOS2:228:U228-01 | 维持技术待证 | 维持技术待证 | 684 / 770 | 242 | I229 L684 六列原签 12a4013c4b36 |
| CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-01 | 维持已闭 | 本次签闭 | 685 / 771 | 243 | I229 L685 六列原签 346607d5e033 |
| CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-02 | 维持已闭 | 本次签闭 | 686 / 772 | 244 | I229 L686 六列原签 ba7ae384cc7d |
| CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-03 | 维持已闭 | 本次签闭 | 687 / 773 | 245 | I229 L687 六列原签 81f2e930f37e |
| MyOS2:229:U229-01 | 维持技术待证 | 本批新增技术待证 | 688 / 774 | 246 | I229 L688 六列原签 c26d81050a09 |
| CORE-KERNEL-KTIME-ORDER-PREDICATES-229::R229-01 | 本次签闭 | 本批新增开放文档 | 689 / 775 | 247 | D230 L41 双原键、C299 L825、I229 L689 a2fdcb98dfdb |
| MyOS2:230:U230-01 | 本批新增技术待证 | 作者首登 | — | 43 | FIRST230 L7、16–22、722 起双图及同次消费者条件 |
| CORE-KERNEL-FAT-ENTRY-CURSOR-230::R230-01 | 本批新增开放文档 | 本席首登 | — | 384 | D229 L9–18 与 L397 分立，C300 L408 实头原键欠登 |

D00-229 单签已闭。D00-230 的开放项为 R230-01。229 审后 121/1/79/201，230 作者冻结 121/1/80/202，本席审后 122/1/80/203。

## 分支、固定源及本人用量

| 金丝雀 | 实际分支与固定版 | 路径与物理行 | Git Blob | 含尾原行 B/LF/CR/TAB | 原行 SHA |
| --- | --- | --- | --- | --- | --- |
| flags TIME | refs/remotes/origin/time @ a039d9803ade | mykernel/scripts/options_flags.cmake L41 | 6019436417ad | 42/1/0/1 | cbbe2a0a6613 |
| flags DIRECT | refs/remotes/origin/master @ 265f8a5a04cd | mykernel/scripts/options_flags.cmake L41 | 6019436417ad | 42/1/0/1 | cbbe2a0a6613 |
| flags HIST | source-master:HEAD @ e8e60cd19540 | mykernel/scripts/options_flags.cmake L40 | 69f129d529fe | 29/1/0/1 | c507a180ec1d |
| panic TIME | refs/remotes/origin/time @ a039d9803ade | mykernel/debug/panic.c L79 | 2e9d5b195559 | 32/1/0/1 | fbc05cdd7f27 |
| panic DIRECT | refs/remotes/origin/master @ 265f8a5a04cd | mykernel/debug/panic.c L79 | 2e9d5b195559 | 32/1/0/1 | fbc05cdd7f27 |
| panic HIST | source-master:HEAD @ e8e60cd19540 | mykernel/debug/panic.c L79 | a66882bf491d | 36/1/0/1 | 274d8814828a |

| 比较人 | flags 上海时刻 | panic 上海时刻 | 整行交叉计数 |
| --- | --- | --- | --- |
| 300 设计 | 2026-12-21T02:31:23.656521+08:00 | 2026-12-21T02:31:23.661234+08:00 | C300 L422 |
| 230 作者 | 2026-12-21T02:44:58.533672+08:00 | 2026-12-21T02:44:58.542113+08:00 | 各 1/1/0/0 |
| 本席独审 | 2026-12-21T03:05:34.157319+08:00 | 2026-12-21T03:05:34.161203+08:00 | 各 1/1/0/0 |

对每组的 time 与直接 master 分别比较历史 master。计数次序为当前行在当前、历史行在历史、历史行在当前、当前行在历史。本席真实时间取自该组三原件与交叉计数完成之时。

| 源键 | 仓库相对路径或冻结逻辑名 | 固定身份 | Git Blob | 字节 SHA |
| --- | --- | --- | --- | --- |
| C300 | agent-workspace/lead/MYOS2-LEAD-002/300-kernel-fat-entry-cursor-contract.md | refs/remotes/origin/agent/MYOS2-LEAD-002 @ 4196f1a33f6c | 9c75ce530e8f | 90515d13c2a4 |
| AD229 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-KTIME-ORDER-PREDICATES-229-review.md | refs/remotes/origin/agent/MYOS2-LEAD-002 @ 4196f1a33f6c | 2258dbcbfac9 | 75a5be18c328 |
| K229 | agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-21-ktime-order-predicates229-reviewed-fat-entry-cursor230.md | refs/remotes/origin/agent/MYOS2-LEAD-002 @ 4196f1a33f6c | a532716e66c8 | 46d9a534b627 |
| I229 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-KTIME-ORDER-PREDICATES-229-review.md | refs/remotes/origin/agent/MYOS2-LEAD-002 @ 4196f1a33f6c | 814dd452b816 | bf3a63f294f9 |
| C299 | agent-workspace/lead/MYOS2-LEAD-002/299-kernel-ktime-order-predicates-contract.md | refs/remotes/origin/agent/MYOS2-LEAD-002 @ 4ebd588472de | 4d2bfcf3f76b | dcd229f9b021 |
| D229 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ktime-order-predicates-229/deferred-findings.yaml | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ bbab61ed8fc5 | fd3b4d568a2e | 5da6ab1ea563 |
| T229 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ktime-order-predicates-229/kernel-ktime-order-predicates.md | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ bbab61ed8fc5 | 87e71e03ac3f | c1c8166718fa |
| E229 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ktime-order-predicates-229/evidence.md | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ bbab61ed8fc5 | 9219f405a37e | aea294b88568 |
| A229 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ktime-order-predicates-229/facts-and-boundaries.yaml | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ bbab61ed8fc5 | 57830d111610 | 5836e23da4f4 |
| B229 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ktime-order-predicates-229/kernel-ktime-order-predicates-paths.dot | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ bbab61ed8fc5 | 5c028e70db94 | 0d505ae747d8 |
| AD228 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228-review.md | refs/remotes/origin/agent/MYOS2-LEAD-002 @ 4ebd588472de | 06d5971f2012 | 72cf842b7267 |
| F | mykernel/include/linux/fs/fat.h | refs/remotes/origin/time @ a039d9803ade | 2e27019fd65d | 14bde1c6a4a9 |
| H | mykernel/include/linux/fs/msdos_fs.h | refs/remotes/origin/time @ a039d9803ade | 92f00aea9803 | bb8ed7308dc4 |
| U | mykernel/include/uapi/linux/msdos_fs.h | refs/remotes/origin/time @ a039d9803ade | bab4f2fcbc97 | fb6501783613 |
| N | mykernel/include/linux/kernel/stddef.h | refs/remotes/origin/time @ a039d9803ade | 73e39f650fb0 | 9095ea85270e |
| BOOL | mykernel/include/linux/kernel/types.h | refs/remotes/origin/time @ a039d9803ade | ef531baa8317 | 455ddf978d1c |
| INODE | mykernel/fs/fat/inode.c | refs/remotes/origin/time @ a039d9803ade | bd107a4e31a2 | df61f4e8397e |
| C57 | agent-workspace/lead/MYOS2-LEAD-002/86-user-fat-directory-mutation-contract.md | refs/remotes/origin/agent/MYOS2-LEAD-002 @ 4ebd588472de | 0908e699b1da | decc26df73ff |
| C187 | agent-workspace/lead/MYOS2-LEAD-002/257-kernel-fat-alias-checksum-contract.md | refs/remotes/origin/agent/MYOS2-LEAD-002 @ 4ebd588472de | bac242a091f9 | 9dac460c2c29 |
| C218 | agent-workspace/lead/MYOS2-LEAD-002/288-kernel-fat-mode-attrs-contract.md | refs/remotes/origin/agent/MYOS2-LEAD-002 @ 4ebd588472de | 8c69b05cae85 | b5bd3cffb820 |
| C224 | agent-workspace/lead/MYOS2-LEAD-002/294-kernel-fat-first-cluster-fields-contract.md | refs/remotes/origin/agent/MYOS2-LEAD-002 @ 4ebd588472de | 20b9aafc998c | 231eb994b5f5 |
| OWNER | Owner 十批原令与后决 owner-resume.json | Owner 十批原令与后决 | b727cfe64f9c | 7dbd69b39837 |
| DISPATCH | 第230批作者实派 author.json | 第230批作者实派 | 9d9bafdd534d | dcb4e5ac497d |
| G00 | 第230批作者首次 G00 verified.json | 第230批作者首次 G00 | 401105e265cc | c4a15539b288 |
| READ | 第230批作者实读账 read-ledger.json | 第230批作者实读账 | a56f32a90021 | 8245f1bf843c |
| CANARY | canary-comparison.json | 第230批作者 flags 与 panic 原比 | 0ae0dc54a82e | b362f9f6844b |
| FIRST229 | U229-first-record.json | 第229批独立冻结首笔 | 586fbe7291e5 | 2ee86b6d5b7f |
| FIRST230 | U230-first-record.json | 第230批独立冻结首笔 | 4a91b94e7cb3 | 54ec80368e08 |
| CONV | agent-workspace/conventions.md | refs/remotes/origin/master @ 265f8a5a04cd | ca21465d1319 | 78cf52c177ed |
| PROTOCOL | agent-workspace/tasks/00-gpt-task-protocol-v2.md | refs/remotes/origin/agent/MYOS2-LEAD-002 @ 4196f1a33f6c | ebb0e304cf48 | 3a38f239f4a8 |
| TIME_FLAGS | mykernel/scripts/options_flags.cmake | refs/remotes/origin/time @ a039d9803ade | 6019436417ad | 67d64e8ae02f |
| DIRECT_FLAGS | mykernel/scripts/options_flags.cmake | refs/remotes/origin/master @ 265f8a5a04cd | 6019436417ad | 67d64e8ae02f |
| HIST_FLAGS | mykernel/scripts/options_flags.cmake | source-master:HEAD @ e8e60cd19540 | 69f129d529fe | fb42dce04a4a |
| TIME_PANIC | mykernel/debug/panic.c | refs/remotes/origin/time @ a039d9803ade | 2e9d5b195559 | 08104a5fa836 |
| DIRECT_PANIC | mykernel/debug/panic.c | refs/remotes/origin/master @ 265f8a5a04cd | 2e9d5b195559 | 08104a5fa836 |
| HIST_PANIC | mykernel/debug/panic.c | source-master:HEAD @ e8e60cd19540 | a66882bf491d | 45f2862ffa29 |

| 本人读取项 | 原件或来源 | 物理窗 | 含尾字节 SHA | 本人原生返回 |
| --- | --- | --- | --- | --- |
| 1 | agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md | 1/610 | 199d80aca4e3 | 40/45/50 |
| 2 | agent-workspace/README.md | 1/52 | 3eacc59b473a | 50/55 |
| 3 | agent-workspace/conventions.md | 1/63 | 78cf52c177ed | 55 |
| 4 | agent-workspace/tasks/00-gpt-task-protocol-v2.md | 1/117 | 3a38f239f4a8 | 55 |
| 5 | agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md | 1/108 | 87611ad53e68 | 55 |
| 6 | agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md | 1/41 | 9fbdaf9a174b | 55/60 |
| 7 | agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md | 1/45 | 3c4665950f27 | 60 |
| 8 | agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md | 1/79 | a60f26834a71 | 60 |
| 9 | agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md | 1/68 | 4170527390d2 | 60 |
| 10 | agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md | 1/58 | e2f8e1ad062d | 60 |
| 11 | agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md | 1/65 | 256e51a561a5 | 60 |
| 12 | agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md | 1/68 | 94610f2cbccc | 60/65 |
| 13 | agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md | 1/140 | b48ecd092860 | 65 |
| 14 | agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md | 1/59 | 078c013e797e | 65 |
| 15 | agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md | 1/67 | 15df133f06ce | 65/70 |
| 16 | agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md | 1/122 | 5663f6a293fe | 70 |
| 17 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/06-independent-design/49-common-guidance-1.1-r10.359-release.md | 1/17 | 747381e11a89 | 70 |
| 18 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/04-pack.md | 1/35 | d93ef66c34dc | 70/75 |
| 19 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/05-distribution.md | 1/33 | 2895ff5b585b | 75 |
| 20 | current/behavior-guidance-entry.md | 1/49 | b6f90a7ded46 | 75 |
| 21 | agent-guidance/model-registry.md | 1/94 | d028276fd654 | 75/80 |
| 22 | README.md | 1/44 | 6470d9888f7e | 80 |
| 23 | commands/receive-mnemosyne-handoff.md | 1/86 | 27c9c8ae49f3 | 80 |
| 24 | current/human-approved-spec.md | 186/205 | 2bdde7d5727a | 80 |
| 25 | notes/registries/project-research-display-name-registry-v0.1.md | 445/595 | cac638b16b60 | 80/85 |
| 26 | 07-review-kit.tar.gz!README.md | 1/19 | 2022395d8ee4 | 85 |
| 27 | 07-review-kit.tar.gz!archive/agent-guidance/norm-candidates/README.md | 1/94 | 8a04c2610fe0 | 85 |
| 28 | 07-review-kit.tar.gz!FULL-RULES.md | 1/572 | c875594cc212 | 85/90/95/100 |

P13 取本席已发生的 token_count 序号 371，UTC 2026-12-20T19:06:52.461Z，事件 SHA 40b62c15de75。累计输入 5622709（含缓存 5284869），累计输出 28958（含推理 5613），总数 5651667，已见单次输入峰值 236357，原生上下文窗口 258400。M/E 的作者采样亦分别核回原生 394/386。

P1 对实发六件、作者评论与本席原件、公示摘要的命中均为零。完整本地 P9 和项目运行均为 NOT_RUN。X17 核验采纳后，由后继设计据实制作 231 合同。230 裁定、检查点及 231 合同同轮发表并实际回读后，本窗 5/5、本代 10/20、X17=10，231 作者派发前 FIVE_BATCH_HOLD，231 执行 HOLD_UNTIL_OWNER_RESUMES。

独审签署　MYOS2-LEAD-002-CODEX-REVIEW-230　01a294d0-e160-7513-9ed7-da2d0ee67d63　gpt-6.2-astra / max　UNATTESTED　2026-12-21T03:08:36.961+08:00（上海）。
