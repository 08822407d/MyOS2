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
date: '2026-12-26'
date_timezone: Asia/Shanghai
base_snapshot: time @ a039d9803ade（短12）
source_pin_short12: a039d9803ade
phase: 2
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/301-kernel-vfs-inode-superblock-flags-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-vfs-inode-superblock-flags-231/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-vfs-inode-superblock-flags-231/kernel-vfs-inode-superblock-flags.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-vfs-inode-superblock-flags-231/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-vfs-inode-superblock-flags-231/kernel-vfs-inode-superblock-flags-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-vfs-inode-superblock-flags-231/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-vfs-inode-superblock-flags-231/evidence.md
open_questions:
- R231-01 待由后继补录 A226 的 P09/E10、A227 的 V01/E01–E03、A228 的 V08/E10。保留 D230 和 D231 冻结窗，逐格重开三份固定
  A 原图，并分别复算窗口与全图。
- U231-01 等 Owner 另授指定构建和同次有效对象原证，需定位四入口的选用、两层字段与各自返回值的实际消费者。既有 80 个技术门保留各自原条件。
followup_id: CORE-KERNEL-VFS-INODE-SUPERBLOCK-FLAGS-231
role_instances:
  coordinator:
    task_id: 01a291e4-a608-7b33-b178-45ff34624829
    canonical: MYOS2-A-X17
    client_model: gpt-6.3-astra
    client_effort: ultra
    backend_attestation: UNATTESTED
  author:
    task_id: 01a2afde-8106-77d0-bc93-a272e57ba1d5
    canonical: MYOS2-LEAD-002-CODEX-EXEC-91
    client_model: gpt-6.2-sol
    client_effort: max
    backend_attestation: UNATTESTED
  review:
    task_id: 01a2afef-fc1d-7303-889c-5a2e5740414a
    canonical: MYOS2-LEAD-002-CODEX-REVIEW-231
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
  design:
    task_id: 01a2affc-cfc9-7b80-8748-dd50f1569288
    canonical: MYOS2-LEAD-002-CODEX-DESIGN-232
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
author: MYOS2-LEAD-002-CODEX-EXEC-91
independent_review_by: MYOS2-LEAD-002-CODEX-REVIEW-231
successor_design_by: MYOS2-LEAD-002-CODEX-DESIGN-232
published_by: MYOS2-A-X17
reviewed_exec_short12: 93e971b89b89
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
author_P6: 8/8/0
independent_recheck_P6: 8/8/0
independent_report_sha256_short12: ea0b80afdeaf
designed_contract_sha256_short12: 2e006180d292
D00:
- R231-01
closed_items:
- R230-01
actual_exec_G04: PASS
lead_G04_at_publication: PENDING_POST_PUBLICATION
full_local_P9: NOT_RUN
---

# 第231批独立技术裁定与主线采纳

231 有界源码模型通过。两图各 120/75/45/75，三样各 36/23/13/23，独审 P6 为 8/8/0。R230-01 与 D00-230 分别签闭。D231 的 A226、A227、A228 历史图来源窗合计漏五格，开 R231-01 和 D00-231，正式文档退回。审后 123 闭、1 文档开、81 技术待证，共 205。

本席具名原件交 MYOS2-A-X17 核验采纳。

MYOS2-LEAD-002-CODEX-EXEC-91 已完成本人 G04 并 STOP_WRITING。[唯一作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-8081117055)

技术裁定原文由 MYOS2-LEAD-002-CODEX-REVIEW-231 提交。MYOS2-A-X17 核验版本、署名及范围后采纳。MYOS2-LEAD-002-CODEX-DESIGN-232 提交[后继合同](../302-kernel-pci-root-ops-routing-contract.md)。

以下为独审原件，SHA-256 短12 为 `ea0b80afdeaf`。

---
task_id: "MYOS2-LEAD-002-CORE-CHECK-01"
track_id: "MYOS2-LEAD-002"
followup_id: "CORE-KERNEL-VFS-INODE-SUPERBLOCK-FLAGS-231"
batch: 231
record_type: "signed_independent_review"
evidence_class: "固定源码、双算法、两种实际图结构、原始字节、署名原件与原生回读"
phase: 2
status: "final"
produced_by: "gpt-6.2-astra"
reviewed_by: "MYOS2-LEAD-002-CODEX-REVIEW-231"
reviewer_task_id: "01a2afef-fc1d-7303-889c-5a2e5740414a"
client_model: "gpt-6.2-astra"
client_reasoning_effort: "max"
model_per_owner: "gpt-6.2-astra / max"
backend_attestation: "UNATTESTED"
subscription: "existing_only"
date: "2026-12-26T09:34:04.655+08:00"
date_timezone: "Asia/Shanghai"
base_snapshot: "refs/remotes/origin/time @ a039d9803ade"
reviewed_exec: "93e971b89b89"
exec_parent: "a17d072bca0f"
released_lead: "cc53830f3725"
technical_acceptance: "PASS_BOUNDED_SOURCE_MODEL"
formal_acceptance: "RETURN_DOCUMENTATION"
closed_items: ["R230-01"]
D00: ["R231-01"]
D00_230: "CLOSED_BY_REVIEW_231"
D00_231: "OPEN"
author_P6: "8/8/0"
recheck_P6: "8/8/0"
P1: 0
full_local_P9: "NOT_RUN"
project_runtime: "NOT_RUN"
open_questions: ["R231-01 待由后继补录 A226 的 P09/E10、A227 的 V01/E01–E03、A228 的 V08/E10。保留 D230 和 D231 冻结窗，逐格重开三份固定 A 原图，并分别复算窗口与全图。","U231-01 等 Owner 另授指定构建和同次有效对象原证，需定位四入口的选用、两层字段与各自返回值的实际消费者。既有 80 个技术门保留各自原条件。"]
inputs_read: ["agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-vfs-inode-superblock-flags-231/MANIFEST.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-vfs-inode-superblock-flags-231/kernel-vfs-inode-superblock-flags.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-vfs-inode-superblock-flags-231/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-vfs-inode-superblock-flags-231/kernel-vfs-inode-superblock-flags-paths.dot","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-vfs-inode-superblock-flags-231/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-vfs-inode-superblock-flags-231/evidence.md","mykernel/include/linux/fs/fs.h","mykernel/include/linux/kernel/types.h","agent-workspace/lead/MYOS2-LEAD-002/301-kernel-vfs-inode-superblock-flags-contract.md","kernel-vfs-inode-superblock-flags.md","facts-and-boundaries.yaml","kernel-vfs-inode-superblock-flags-paths.dot","deferred-findings.yaml","evidence.md","canary-comparison.json","mykernel/scripts/options_flags.cmake","mykernel/debug/panic.c","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-ENTRY-CURSOR-230-review.md","agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-21-fat-entry-cursor230-reviewed-vfs-inode-superblock-flags231.md","agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md","agent-workspace/README.md","agent-workspace/conventions.md","agent-workspace/tasks/00-gpt-task-protocol-v2.md","agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md","agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md","agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md","agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md","agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md","agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md","agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md","agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md","agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md","agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md","agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md","agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md","reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/06-independent-design/49-common-guidance-1.1-r10.359-release.md","reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/04-pack.md","reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/05-distribution.md","current/behavior-guidance-entry.md","agent-guidance/model-registry.md","README.md","commands/receive-mnemosyne-handoff.md","current/human-approved-spec.md","notes/registries/project-research-display-name-registry-v0.1.md","07-review-kit.tar.gz!README.md","07-review-kit.tar.gz!archive/agent-guidance/norm-candidates/README.md","07-review-kit.tar.gz!FULL-RULES.md","第231批作者 read-ledger.json","第231批作者 fixed-reading.json","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-entry-cursor-230/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ktime-order-predicates-229/deferred-findings.yaml","agent-workspace/lead/MYOS2-LEAD-002/300-kernel-fat-entry-cursor-contract.md","X17 原处 231 至 235 批 Owner 原令.json","第231批作者实派 author.json","第231批作者首次 G00 verified.json","agent-workspace/lead/MYOS2-LEAD-002/277-kernel-superblock-statfs-contract.md","agent-workspace/lead/MYOS2-LEAD-002/288-kernel-fat-mode-attrs-contract.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-KTIME-ORDER-PREDICATES-229-review.md","U230-first-record.json","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-integer-rounding-177/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bit-rotation-sign-extension-178/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-device-number-fields-181/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-cache-settings-199/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-count-page-orders-201/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fs-type-registry-206/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-mode-attrs-218/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/deferred-findings.yaml","U226-first-record.json","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/deferred-findings.yaml","U227-first-record.json","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-clocksource-conversion-span-228/deferred-findings.yaml","U228-first-record.json","U229-first-record.json","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-LIST-RANGE-DEQUEUE-216-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-E820-MAP-LABELS-227-review.md","agent-workspace/lead/MYOS2-LEAD-002/298-kernel-clocksource-conversion-span-contract.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-HEADER-FIELDS-217-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-MODE-ATTRS-218-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-UID-GID-PROJECTIONS-219-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-NICE-PRIORITY-SCALES-220-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-FUNCTION-COORDINATES-222-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PENDING-SIGNAL-SELECTION-223-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-FIRST-CLUSTER-FIELDS-224-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-SIGNAL-MASK-WORD-EDITS-225-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228-review.md","第229批作者 author-stop.json","第230批作者 author-stop.json","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-clocksource-conversion-span-228/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ktime-order-predicates-229/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-entry-cursor-230/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-entry-cursor-230/evidence.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/kernel-pending-signal-selection-paths.dot","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/kernel-fat-first-cluster-fields-paths.dot","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/kernel-signal-mask-word-edits-paths.dot","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/kernel-workqueue-idle-threshold-paths.dot","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/kernel-e820-map-labels-paths.dot","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-clocksource-conversion-span-228/kernel-clocksource-conversion-span-paths.dot","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ktime-order-predicates-229/kernel-ktime-order-predicates-paths.dot","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-entry-cursor-230/kernel-fat-entry-cursor-paths.dot","U231-first-record.json","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-entry-cursor-230/MANIFEST.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-entry-cursor-230/kernel-fat-entry-cursor.md","本人实派与实读账","作者具名停笔与三路取件回读","首次 G00、执行前复核与执行 G04 的原始四 ref、树、提交及两 PR 讨论分页"]
source_versions: "六件固定于同一执行提交。本文各源表给版本与指纹；直接引用的历史键沿该批原署名文件、固定版及实际原行复开。"
source_ranges: "逐案表、边表、补正表、原门表和逐项签词均从实件另切。字节数计原行尾，JSON 用原键序和紧凑 UTF-8。"
author_frozen: [122,1,81,204]
after_review: [123,1,81,205]
first_return: "CORE-KERNEL-VFS-INODE-SUPERBLOCK-FLAGS-231::R231-01"
---

# 第 231 批 VFS inode 与超级块标志查询独立审阅

231 有界源码模型通过。两图各 120/75/45/75，三样各 36/23/13/23，独审 P6 为 8/8/0。R230-01 与 D00-230 分别签闭。D231 的 A226、A227、A228 历史图来源窗合计漏五格，开 R231-01 和 D00-231，正式文档退回。审后 123 闭、1 文档开、81 技术待证，共 205。

## R231-01　D231 三处历史图来源窗缺五格

D231 L408 的三个 /retained_historical_graphs/A/original_N/range 原样承接 D230 L400 的 origin。D231 L27 将它们登记为历史成品图的真实范围。按各案实际 YAML 坐标重切，并并入本件已列的同源样本窗后，仍有下列五格没有任何已列物理窗覆盖。C301 要求读者能从每件实际消费的原窗核各历史图全量与样本。[C301 L299–305](https://github.com/08822407d/MyOS2/blob/cc53830f3725/agent-workspace/lead/MYOS2-LEAD-002/301-kernel-vfs-inode-superblock-flags-contract.md#L299-L305) [C301 L334–349](https://github.com/08822407d/MyOS2/blob/cc53830f3725/agent-workspace/lead/MYOS2-LEAD-002/301-kernel-vfs-inode-superblock-flags-contract.md#L334-L349)

| A 原图 @ 执行版 | D231 已登记窗及原窗指纹 | 只用该窗所得四数 | 切回全图四数 | 实际首末格及窗指纹 |
| --- | --- | --- | --- | --- |
| A226 @ 24f58445072b | A226.L50-151 · 993232c3f21f | 89/53/36/53 | 90/54/36/54 | 55/152 · 68fc91667d4b |
| A227 @ 4e2486c25b41 | A227.L64-187 · a2ae9e47e23c | 117/52/65/79 | 120/54/66/81 | 61/187 · 062c80164c8b |
| A228 @ 653a77340578 | A228.L54-151 · 327dfd03d2cb | 79/60/19/60 | 80/61/19/61 | 66/152 · f4ddb727ed82 |


| 遗漏坐标 | 实际源行 | 经过 | 含行尾 B/LF/CR/TAB · SHA | 实际原件 |
| --- | --- | --- | --- | --- |
| A226 P09/E10 | A226.L152 | 1 | 1369/1/0/0 · 1c26d04463e4 | [A226 L152–152](https://github.com/08822407d/MyOS2/blob/24f58445072b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/facts-and-boundaries.yaml#L152-L152) |
| A227 V01/E01 | A227.L61 | 1 | 367/1/0/0 · c012d594c628 | [A227 L61–61](https://github.com/08822407d/MyOS2/blob/4e2486c25b41/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/facts-and-boundaries.yaml#L61-L61) |
| A227 V01/E02 | A227.L62 | 0 | 192/1/0/0 · 14d99507f24c | [A227 L62–62](https://github.com/08822407d/MyOS2/blob/4e2486c25b41/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/facts-and-boundaries.yaml#L62-L62) |
| A227 V01/E03 | A227.L63 | 1 | 431/1/0/0 · 6118b22cda2c | [A227 L63–63](https://github.com/08822407d/MyOS2/blob/4e2486c25b41/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/facts-and-boundaries.yaml#L63-L63) |
| A228 V08/E10 | A228.L152 | 1 | 321/1/0/0 · a5544a66213a | [A228 L152–152](https://github.com/08822407d/MyOS2/blob/653a77340578/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-clocksource-conversion-span-228/facts-and-boundaries.yaml#L152-L152) |

A226、A227、A228 的冻结 Blob／整件 SHA 分别为 14adb0316843／3cda48268d48，e68da1ed93f2／a62995a3141f，a5f1fdca3e7f／55bf8f229af5。D230 L400 的旧索引与 D231 L408 的原登记分别为 37144/1/0/0 · 1a31d8ccc94c 和 27924/1/0/0 · 12c863cd4c90。三处合列在一个文档项下，各自具备独立补证和回读入口。
R231-01 首登由本席签署，技术模型通过。补正时保留原窗及其历史用途，在后继件逐一登记上述五个实格所在的源键、窗、类型、经过数和物理指纹，并列三图各自全部坐标的实际范围。逐一验证补后总量且三样保持原值，再由具名独审判定此项及 D00-231。

## 授权、角色与固定交付

Owner 在 X17 原轮 01a2afdb-b5a9-7420-8285-46916593c667 直接要求推进下一个五批窗口。范围为 231–235，235 裁定及 236 合同回读后停在派下一作者前。工作令第 30、31 条适用，阶段 2，仅原订阅。合同原签时的暂停状态从本轮 Owner 新令和真实派单接续。

| 职责 | 规范身份 | 原生实例 | 客户端配置 |
| --- | --- | --- | --- |
| 唯一协调与发表 | MYOS2-A-X17 | 01a291e4-a608-7b33-b178-45ff34624829 | gpt-6.3-astra / ultra |
| 301 合同设计 | MYOS2-LEAD-002-CODEX-DESIGN-231 | 01a294dc-14b7-72f2-9268-c051c0c60b4e | gpt-6.2-astra / max |
| 作者 | MYOS2-LEAD-002-CODEX-EXEC-91 | 01a2afde-8106-77d0-bc93-a272e57ba1d5 | gpt-6.2-sol / max |
| 独审 | MYOS2-LEAD-002-CODEX-REVIEW-231 | 01a2afef-fc1d-7303-889c-5a2e5740414a | gpt-6.2-astra / max |

四席后台认证均为 UNATTESTED。首次 G00 由作者于 2026-12-26T09:05:03+08:00 取得。完整 28 项和同轮发表的 C301、AD230 含 I230、K230 均先于该次采集。G00 四 ref 为 lead cc53830f3725、执行父 a17d072bca0f、time a039d9803ade、直接 master 265f8a5a04cd。初次与写前两次核验各有原笔。
本席从执行提交 93e971b89b89 的唯一父重比树，2710 个旧非树条目的路径、模式、类型、对象逐项相同，新树 2716，仅新增下列六件。另三树 lead、time、直接 master 分别 2082、1107、1256。合计 2211740 字节。两套独立 G04 的活动 Contents、固定 Contents、API Blob 与作者冻结原稿逐字相同。D 的两路 Contents 使用各自 raw 回读；Blob 路从 base64 解码。

| 件 | 固定发表文件 | 字节 / LF | Git Blob / SHA | 本件源数 / 窗数 | 版本 / 窗 / 消费索引行 | 尾签行 · 上海签时 |
| --- | --- | --- | --- | --- | --- | --- |
| M | MANIFEST.md | 137822/77 | 86d17a294ad7 / 253cc59c4086 | 57/274 | 27 / 28 / 29 | 52 · 2026-12-26T09:16:34.692807+08:00 |
| T | kernel-vfs-inode-superblock-flags.md | 69021/79 | 7906175d682c / 04a35598582d | 12/171 | 27 / 28 / 29 | 37 · 2026-12-26T09:16:21.236894+08:00 |
| A | facts-and-boundaries.yaml | 123576/187 | 5d336f2b289e / da58d840a5ca | 3/28 | 26 / 27 / 28 | 187 · 2026-12-26T09:08:22.990816+08:00 |
| B | kernel-vfs-inode-superblock-flags-paths.dot | 144096/191 | 134ce42624ab / 6205b33650f9 | 3/28 | 26 / 27 / 28 | 32 · 2026-12-26T09:08:22.996616+08:00 |
| D | deferred-findings.yaml | 1645164/411 | 9fb8afaa2820 / 8d2acea289e4 | 111/3212 | 26 / 27 / 28 | 411 · 2026-12-26T09:16:13.177820+08:00 |
| E | evidence.md | 92061/182 | 9fa025dbfcd5 / 25124833fa41 | 11/169 | 27 / 28 / 29 | 37 · 2026-12-26T09:16:24.970540+08:00 |

源卡并集 157 个逻辑源。六件加 FIRST231 共 3138 个去重的具类型引用，均按键、原类型、值／容器摘要及指针所在行核开。FIRST231 自有 192 个含尾窗口。M L40 的五件文档指纹、十个头键各自的原位置、尾签与实际签时已逐件比对。
X17 的 G04 于 2026-12-26T09:19:13+08:00，作者独立 G04 于 2026-12-26T09:20:18+08:00。同一作者 2026-12-26T09:20:50.330110+08:00 签 READY_FOR_MAINLINE_REVIEW / STOP_WRITING。固定 G04、原作者回读和停笔均先于本席。唯一作者正式回执为 #8081117055。[PR17 作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-8081117055)
PR16 各阶段 issue 评论页为 68/0、reviews 1/0、行评 0。PR17 的 G00 为 100/100/100/100/63/0、30/0、0，执行 G04 为 100/100/100/100/64/0、30/0、0。挂接原评论四字段、正文与正式标记逐项复核，G00 正一次 741、负零次 1940；执行 G04 正一次 742、负零次 1939。X17 与作者各自重开 194 笔直接评论原件。

## 四项查询与两份图的独立复算

令 B 为超级块的 unsigned long s_flags，I 为 inode 的 uint i_flags，i_sb 指向同一个有效超级块。实参求值无副作用，快照稳定。顺序 R、S、D、N，各执行一次。R 经函数返回类型转换为 bool(B & 1)。S 的左操作数为 B & 16，左值为零才读 I & 1。D 对应 B & 144 和 I & 65。S 与 D 的逻辑或均给 int 0 或 1。N 给 unsigned long 的 B & 1025，保留两个来源位。[FS L2058–2071](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L2058-L2071)
FS L553、561、1345 定三字段，TY L46 和 L104 定 bool 与 uint。FS L1260、1264、1266–1268 给超级块 1、16、128、1024、2048，L2022、2023、2028 给 inode 1、2、64。FS L2045–2057 给设计注释，L3305 为注释中的使用形状。
A 由源定义提取常数，按表达式顺序逐步计算。B 对输入分别枚举置位编号，把超级块及 inode 的位集合与各谓词所取的位集合相交，取第一个非空层，N 按位权重加回。B 的节点方向从 DOT 本身取出，每个箭头逐一解码十案属性。两边分别对候选与实际源、原始读值和顺序、零格空读取、跳过理由、经过数、带类型终点逐格核对。E12 复用 N.2 的已读 B，额外读次数为零。

| 案 | B | I | R bool | S int | D int | N unsigned long | S 取 I | D 取 I | 非零格 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| V01 | 0 | 0 | false | 0 | 0 | 0 | true | true | 8 |
| V02 | 1 | 0 | true | 0 | 0 | 1 | true | true | 8 |
| V03 | 1024 | 0 | false | 0 | 0 | 1024 | true | true | 8 |
| V04 | 1025 | 0 | true | 0 | 0 | 1025 | true | true | 8 |
| V05 | 16 | 0 | false | 1 | 1 | 0 | false | false | 6 |
| V06 | 128 | 1 | false | 1 | 1 | 0 | true | false | 7 |
| V07 | 0 | 1 | false | 1 | 1 | 0 | true | true | 8 |
| V08 | 0 | 64 | false | 0 | 1 | 0 | true | true | 8 |
| V09 | 1168 | 65 | false | 1 | 1 | 1024 | false | false | 6 |
| V10 | 2048 | 2 | false | 0 | 0 | 0 | true | true | 8 |


| 边 | 方向 | 求值出处 | 成员、常数与类型 | 每图全十案四数 |
| --- | --- | --- | --- | --- |
| E01 | R_entry → sb_rdonly | FS.L2065 | FS.L561 | 10/10/0/10 |
| E02 | sb_rdonly → R_bool | FS.L2060-2063 FS.L2062 | FS.L1345 FS.L1260 TY.L46 | 10/10/0/10 |
| E03 | sync_sb → S_true | FS.L2066 FS.L2058 | FS.L561 FS.L1345 FS.L1264 | 10/2/8/2 |
| E04 | sync_sb → sync_inode | FS.L2066-2067 FS.L2066 FS.L2058 | FS.L561 FS.L1345 FS.L1264 | 10/8/2/8 |
| E05 | sync_inode → S_true | FS.L2067 | FS.L553 FS.L2022 TY.L104 | 10/2/8/2 |
| E06 | sync_inode → S_false | FS.L2067 | FS.L553 FS.L2022 TY.L104 | 10/6/4/6 |
| E07 | dir_sb → D_true | FS.L2068 FS.L2058 | FS.L561 FS.L1345 FS.L1264 FS.L1266 | 10/3/7/3 |
| E08 | dir_sb → dir_inode | FS.L2068-2069 FS.L2068 FS.L2058 | FS.L561 FS.L1345 FS.L1264 FS.L1266 | 10/7/3/7 |
| E09 | dir_inode → D_true | FS.L2069 | FS.L553 FS.L2022 FS.L2028 TY.L104 | 10/2/8/2 |
| E10 | dir_inode → D_false | FS.L2069 | FS.L553 FS.L2022 FS.L2028 TY.L104 | 10/5/5/5 |
| E11 | N_entry → noatime_sb | FS.L2058 FS.L2071 | FS.L561 FS.L1345 FS.L1260 FS.L1267 | 10/10/0/10 |
| E12 | noatime_sb → N_ulong | FS.L2058 FS.L2071 | FS.L1345 FS.L1260 FS.L1267 | 10/10/0/10 |

每图十案读取 i_sb 40 次、s_flags 40 次、i_flags 15 次。其中 S 读 inode 八次，D 七次。写入次数为零。V04 的 B=1025 同时保留两位，N=1025。V06 的 B=128、I=1，S 读 I 得真，D 在超级块终止。V10 只有超级块位 11、inode 位 1，两个逻辑或都求右项，四个终值分别 false、0、0、0。

| 样本 | 边 | A 实格行 | B 箭头行 | B 实格行 | 经过 | 所用读点 | 带类型终点或零格原因 | A / B 原值摘要 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| V04 | E01 | 97 | 59 | 63 | 1 | R.1 | 中间步 | ce3678aabf05 / ce3678aabf05 |
| V04 | E02 | 98 | 70 | 74 | 1 | R.2 | {"type":"bool","value":true} | 9744f3895421 / 9744f3895421 |
| V04 | E03 | 99 | 81 | 85 | 0 | 空 | 超级块同步位为零，进入右项 | ecc73d68ced9 / ecc73d68ced9 |
| V04 | E04 | 100 | 92 | 96 | 1 | S.1,S.2 | 中间步 | 2e13e3ac3c49 / 2e13e3ac3c49 |
| V04 | E05 | 101 | 103 | 107 | 0 | 空 | 已读取右项且 inode 同步位为零 | 02cf018a0f9b / 02cf018a0f9b |
| V04 | E06 | 102 | 114 | 118 | 1 | S.3 | {"type":"int","value":0} | fa166dd23372 / fa166dd23372 |
| V04 | E07 | 103 | 125 | 129 | 0 | 空 | 超级块两位掩码为零，进入右项 | 4e4d909473bb / 4e4d909473bb |
| V04 | E08 | 104 | 136 | 140 | 1 | D.1,D.2 | 中间步 | 96cd35e9bf76 / 96cd35e9bf76 |
| V04 | E09 | 105 | 147 | 151 | 0 | 空 | 已读取右项且 inode 两位掩码为零 | b7e27a9b3a59 / b7e27a9b3a59 |
| V04 | E10 | 106 | 158 | 162 | 1 | D.3 | {"type":"int","value":0} | 2bfb7f315f26 / 2bfb7f315f26 |
| V04 | E11 | 107 | 169 | 173 | 1 | N.1,N.2 | 中间步 | e98e13d798f9 / e98e13d798f9 |
| V04 | E12 | 108 | 180 | 184 | 1 | N.2 | {"type":"unsigned long","value":1025} | d4a03ff5f59b / d4a03ff5f59b |
| V06 | E01 | 123 | 59 | 65 | 1 | R.1 | 中间步 | 763fdf4fca22 / 763fdf4fca22 |
| V06 | E02 | 124 | 70 | 76 | 1 | R.2 | {"type":"bool","value":false} | 1c7ffd67ae85 / 1c7ffd67ae85 |
| V06 | E03 | 125 | 81 | 87 | 0 | 空 | 超级块同步位为零，进入右项 | f1543d5708d4 / f1543d5708d4 |
| V06 | E04 | 126 | 92 | 98 | 1 | S.1,S.2 | 中间步 | 2f74ebd8e942 / 2f74ebd8e942 |
| V06 | E05 | 127 | 103 | 109 | 1 | S.3 | {"type":"int","value":1} | ec60a02c5d38 / ec60a02c5d38 |
| V06 | E06 | 128 | 114 | 120 | 0 | 空 | 已读取右项且 inode 同步位非零 | 3515886692f1 / 3515886692f1 |
| V06 | E07 | 129 | 125 | 131 | 1 | D.1,D.2 | {"type":"int","value":1} | a1ff5b3559ed / a1ff5b3559ed |
| V06 | E08 | 130 | 136 | 142 | 0 | 空 | 超级块两位掩码非零，右项短路 | fac79e87d465 / fac79e87d465 |
| V06 | E09 | 131 | 147 | 153 | 0 | 空 | 左项非零，整个 inode 右项未求值 | 841752f86864 / 841752f86864 |
| V06 | E10 | 132 | 158 | 164 | 0 | 空 | 左项非零，整个 inode 右项未求值 | d43f5352fad5 / d43f5352fad5 |
| V06 | E11 | 133 | 169 | 175 | 1 | N.1,N.2 | 中间步 | 5a88860af1ec / 5a88860af1ec |
| V06 | E12 | 134 | 180 | 186 | 1 | N.2 | {"type":"unsigned long","value":0} | 95d8e5940cbe / 95d8e5940cbe |
| V10 | E01 | 175 | 59 | 69 | 1 | R.1 | 中间步 | 84dcadaf25e8 / 84dcadaf25e8 |
| V10 | E02 | 176 | 70 | 80 | 1 | R.2 | {"type":"bool","value":false} | 5e981f2f8980 / 5e981f2f8980 |
| V10 | E03 | 177 | 81 | 91 | 0 | 空 | 超级块同步位为零，进入右项 | 64f1bf483faf / 64f1bf483faf |
| V10 | E04 | 178 | 92 | 102 | 1 | S.1,S.2 | 中间步 | df551b624268 / df551b624268 |
| V10 | E05 | 179 | 103 | 113 | 0 | 空 | 已读取右项且 inode 同步位为零 | 31ebab07563e / 31ebab07563e |
| V10 | E06 | 180 | 114 | 124 | 1 | S.3 | {"type":"int","value":0} | 36d3e091b09f / 36d3e091b09f |
| V10 | E07 | 181 | 125 | 135 | 0 | 空 | 超级块两位掩码为零，进入右项 | cf1f14587a51 / cf1f14587a51 |
| V10 | E08 | 182 | 136 | 146 | 1 | D.1,D.2 | 中间步 | 99d35a6913d2 / 99d35a6913d2 |
| V10 | E09 | 183 | 147 | 157 | 0 | 空 | 已读取右项且 inode 两位掩码为零 | bbd39fc79a0f / bbd39fc79a0f |
| V10 | E10 | 184 | 158 | 168 | 1 | D.3 | {"type":"int","value":0} | 5988822310c0 / 5988822310c0 |
| V10 | E11 | 185 | 169 | 179 | 1 | N.1,N.2 | 中间步 | 85700f2b76d5 / 85700f2b76d5 |
| V10 | E12 | 186 | 180 | 190 | 1 | N.2 | {"type":"unsigned long","value":0} | a11fcc1dcbd4 / a11fcc1dcbd4 |

A 的定义行 32+j，格 57+13(i−1)+j。B 的第 j 个箭头为 59+11(j−1)，第 i 案属性紧随其后第 i 行。两图各 120/75/45/75，三样各 36/23/13/23。D231 L40、44、FIRST231 的 graph_origins、E231 L33 与 M231 L42 均从各自已冻结图的实格、箭头、尾签和摘要取样。T231 L33 指向两个原签，其十案取各案原结果。

## 八条引文与固定整词检索


| 槽 | 标识 | 定义窗 | 实引窗 | E 首个源码行 | 含尾 B/LF/CR/TAB · SHA | 所支持命题 |
| --- | --- | --- | --- | --- | --- | --- |
| Q01 | SB_NOATIME | FS.L1267 | FS.L1267 | 113 | 60/1/0/4 · e4420a11fe43 | 超级块访问时间位是 1024。 |
| Q02 | S_DIRSYNC | FS.L2028 | FS.L2028 | 122 | 75/1/0/4 · 17d51a70d184 | inode 的目录同步位为 1 左移 6 位。 |
| Q03 | __IS_FLG | FS.L2058 | FS.L2058 | 131 | 63/1/0/2 · c248314dc288 | 从 i_sb 指向对象的 s_flags 求掩码交集。 |
| Q04 | sb_rdonly | FS.L2060-2063 | FS.L2062 | 140 | 34/1/0/2 · 99d98357abc7 | 只读位掩码经声明为 bool 的函数返回。 |
| Q05 | IS_RDONLY | FS.L2065 | FS.L2065 | 149 | 52/1/0/3 · 838cb451aae7 | 以 inode.i_sb 为实际传入指针。 |
| Q06 | IS_SYNC | FS.L2066-2067 | FS.L2066-2067 | 158 | 103/2/0/14 · 6a6db002ee4e | 超级块同步标志先判，左值为零才读取 inode 同步位。 |
| Q07 | IS_DIRSYNC | FS.L2068-2069 | FS.L2068-2069 | 168 | 128/2/0/13 · f8982c352fd8 | 各层分别按两位取交，按逻辑或短路。 |
| Q08 | IS_NOATIME | FS.L2071 | FS.L2071 | 178 | 66/1/0/3 · ddb1ba26e905 | 直接返回超级块只读位与访问时间位组成的位交。 |

每段正文从 E 的实际代码围栏截取，含空白、TAB、续行反斜杠及行尾，与固定 FS 的对应原窗逐字一致。M/T/A/B/D 各 0/0/0，E 为 8/8/0，独审 P6 合计 8/8/0。公约启动句及协议 P2 标题另从 CONV L6、PROTO L22 取原标点，摘要分别为 196/1/0/0 · 35a326e1d050、61/1/0/0 · face5cd8d85d。P1 对六件、本次作者公开回执及本独审成品的私径与长十六进制检测均为零。

| 整词 | 合同形成前 lead 行数 | 首次 G00 lead 的 C301 行 | 执行父行数 | time 的 FS 行 |
| --- | --- | --- | --- | --- |
| sb_rdonly | 0 | 119,127,153,154,177 | 0 | 2061,2065 |
| IS_RDONLY | 0 | 119,128,178 | 0 | 2065 |
| IS_SYNC | 0 | 119,129,179 | 0 | 2066,3305 |
| IS_DIRSYNC | 0 | 119,130,180 | 0 | 2068 |
| IS_NOATIME | 0 | 119,131,181 | 0 | 2071 |
| __IS_FLG | 0 | 132,176 | 0 | 2058,2066,2068,2070,2071,2072,2077 |

前 lead 为 4196f1a33f6c，G00 lead 为 cc53830f3725，执行父为 a17d072bca0f，三者查 agent-workspace 全文本。固定 time 源的范围是 mykernel，命中文件只有 FS。2061 为内联定义，2065 同时是包装宏定义和函数调用。2066、2068、2071 分别含共享宏的实际展开表达式，2070、2072、2077 是范围外宏体。

## R230-01 双入口的实证和 D00-230

C300 L408 原句要求 “D229 自身以 /author_signature 与实头各键独立登记。”。I230 L48–65、580、582 与 AD230 对应外部行一致。D230 L384 的 /original_source_signatures/D229/signature_fields 是 list[2]，旧物理窗 964/1/0/0 · 0d882b9d0948，有序值摘要 9ac562890ca4。原下标 0、1 对象分别为 fac3be0281ff/84bd6b904f1e。二者稳定指向 D229 L397 的 /author_signature（dict[7]，80c457f9760e）以及独立的 /author_signature/signed_at（str，4e4fb3e1c14b）。D231 L42 对旧列表各内部键和原值分别建索引。

| 头原键 | D229 原行 | D229 实值 | 值 SHA | 与原尾签的关系 | D230 自身原行及值 SHA |
| --- | --- | --- | --- | --- | --- |
| produced_by | 9 | gpt-6.2-sol | b6e3e7135ae9 | 值与尾签型号相符，文件头键名保留 | 9 · b6e3e7135ae9 |
| authored_by | 10 | MYOS2-LEAD-002-CODEX-EXEC-89 | e1cfa90b926d | 作者相同 | 10 · 8d53152fe08c |
| author_task_id | 11 | 01a29493-df40-7b93-a245-220a81502201 | fefc8c64f799 | 具名实例相同 | 11 · 8e4d0ee23dc5 |
| client_model | 12 | gpt-6.2-sol | b6e3e7135ae9 | 可见型号相同 | 12 · b6e3e7135ae9 |
| client_reasoning_effort | 13 | max | 9f8bce6a0f46 | 可见档位相同 | 13 · 9f8bce6a0f46 |
| model_per_owner | 14 | gpt-6.2-sol / max | 4d7041ad297f | 组合值与两项各自相符 | 14 · 4d7041ad297f |
| backend_attestation | 15 | UNATTESTED | b34aae2a3a1a | 认证状态相同 | 15 · b34aae2a3a1a |
| sole_publisher | 16 | MYOS2-A-X17 | 87863135a73c | 发表人仅为文件头原键 | 16 · 87863135a73c |
| date | 17 | 2026-12-21T02:05:11.326682+08:00 | 4e4fb3e1c14b | 文件签时相同 | 17 · a3cb28576159 |
| date_timezone | 18 | Asia/Shanghai | 368378ead383 | 尾签按 +08:00 记偏移，Asia/Shanghai 单独取文件头 | 18 · 368378ead383 |

十个原键均为 str。D229 头 L9–18 的原窗 358/10/0/0 · cb965c4811ef，尾签 L397 为 293/1/0/0 · a8a9028fab5d。U229 首时 2026-12-21T02:05:11.210493+08:00，D229 文件签时 2026-12-21T02:05:11.326682+08:00。D230 自身头 L9–18 及尾签 L402 分别为 358/10/0/0 · b3157a32db20、293/1/0/0 · 9d4b754a7d07。对两批分别核尾签七键、文档名、署名、实例、时区偏移及头键复合取值。
T231 L34、E231 L35、M231 L44 各自取 D231 L42 的补正键与 L411 的最终尾签，再回旧 D230 两个原索引及 D229 十键。A 与 B 先签，其签时早于 D231。两个原件的补正已分别满足 C301 L196–215，R230-01 本次签闭。
另对 I230 L582、K230 的 D00、D230 作者冻结及 X17 上次裁定逐项核对。230 的文档开放集合仅含 R230-01，本席单签 D00-230 已闭。R229-01 与 D00-229 保持上次具名签闭。D00-231 的当前开放项为 R231-01。

## 80 个技术原门、历史来源与 U231-01

I230 独立原件 85928 字节、677 行，切自 AD230 的唯一完整字节匹配，零起偏移 3768，外部 L85–761。AD230 原件 89696 字节，公开内外签字字节相同。I230 L378–580 的六列 203 行 SHA 为 5b2a8e852744。前 201 行逐 ID 与 I229 L489 起、AD229 L575 起、D230 L47 起对齐。旧签分类分别为维持已闭 121、本次签闭 1、维持技术待证 79、本批新增技术待证 1、本批新增开放文档 1。
追溯 57 份初始发布文件与 80 个技术根，按原路径、根类型、原序 988 个字段和取值独立重开。前 55 份 448 项署名索引，D229 旧列表两项另核，D230 新根 20 字段。原角色 312、显式布尔／零／空值 730、旁证 106 和父节点 2 均重回原键。原件缺键与原件显式值按各自记录确认。

| 限定技术门 | 初始源 @ 执行版 | 原根指针 | 原根窗 · 窗 SHA | 根字段数 · 根值 SHA | D231 行 |
| --- | --- | --- | --- | --- | --- |
| CORE-KERNEL-PACKED-BCD-174::U174-01 | OD174 @ b1399c949365 | /evidence_boundaries/0 | OD174.L51-67 · 56456540ca82 | 10 · 8f7f3b7c4389 | 253 |
| CORE-KERNEL-PACKED-BCD-174::U174-02 | OD174 @ b1399c949365 | /evidence_boundaries/1 | OD174.L68-82 · 4777fd42503f | 10 · dd82110248ee | 254 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | OD175 @ 3221fd6694e9 | /evidence_boundaries/0 | OD175.L527-546 · f9ae19f9c959 | 11 · f61fb0ce4690 | 255 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | OD175 @ 3221fd6694e9 | /evidence_boundaries/1 | OD175.L547-562 · c29f337548a2 | 10 · 47066cde47cb | 256 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01 | OD176 @ bebc77514916 | /evidence_boundaries/0 | OD176.L474-493 · 81d43d608ab2 | 10 · 54a253f60c28 | 257 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02 | OD176 @ bebc77514916 | /evidence_boundaries/1 | OD176.L494-508 · 3cbbccd83692 | 10 · 8df9cbf6797d | 258 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-01 | OD177 @ b96fa017a84c | /evidence_boundaries/0 | OD177.L841-875 · 1adf4dc58399 | 11 · 8ca506a36211 | 259 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-02 | OD177 @ b96fa017a84c | /evidence_boundaries/1 | OD177.L876-898 · 9202cfcf5af9 | 11 · 9171b2985fd6 | 260 |
| MyOS2:178:U178-01 | OD178 @ 44222d7c168a | /evidence_boundaries/0 | OD178.L472-506 · 588cf47ee207 | 12 · 2bd643613bef | 261 |
| MyOS2:178:U178-02 | OD178 @ 44222d7c168a | /evidence_boundaries/1 | OD178.L507-540 · a8b895ad6c59 | 12 · 116441e01f78 | 262 |
| MyOS2:178:U178-03 | OD178 @ 44222d7c168a | /evidence_boundaries/2 | OD178.L541-569 · 8cabcfcb68b4 | 12 · e72d0750ef4d | 263 |
| MyOS2:178:U178-04 | OD178 @ 44222d7c168a | /evidence_boundaries/3 | OD178.L570-602 · 8660d3953c3f | 12 · bfa745a2b46e | 264 |
| MyOS2:179:U179-01 | OD179 @ 6ffe327fdab7 | /current_evidence_boundaries/0 | OD179.L733-773 · b693c5f7f138 | 11 · 4a7a30f5305e | 265 |
| MyOS2:179:U179-02 | OD179 @ 6ffe327fdab7 | /current_evidence_boundaries/1 | OD179.L774-814 · 731c3e534b2f | 11 · 39b9bd87383a | 266 |
| MyOS2:180:U180-01 | OD180 @ 341c0ed276d6 | /new_technical_items/0 | OD180.L507-545 · 697552d90a76 | 11 · 995ce3ec923b | 267 |
| MyOS2:180:U180-02 | OD180 @ 341c0ed276d6 | /new_technical_items/1 | OD180.L546-568 · 26e503ca2de4 | 11 · e924ed2b54f8 | 268 |
| MyOS2:181:U181-01 | OD181 @ f604678d9ef1 | /new_technical_gaps/0 | OD181.L799-853 · 1ec50249dd4a | 12 · 9c8e65a25001 | 269 |
| MyOS2:181:U181-02 | OD181 @ f604678d9ef1 | /new_technical_gaps/1 | OD181.L854-904 · 589d566503fe | 11 · c7e1dbd6eae1 | 270 |
| MyOS2:182:U182-01 | OD182 @ 792c5000c8c5 | /new_technical_gaps/0 | OD182.L777-793 · 2b2c5cde6d76 | 11 · f9f47b6a7550 | 271 |
| MyOS2:182:U182-02 | OD182 @ 792c5000c8c5 | /new_technical_gaps/1 | OD182.L794-809 · 111b38787c92 | 11 · 3d3788020dbc | 272 |
| MyOS2:183:U183-01 | OD183 @ e6afac9fce0a | /new_technical_gaps/0 | OD183.L736-754 · 416366a97e86 | 11 · 0afb35d5afb4 | 273 |
| MyOS2:183:U183-02 | OD183 @ e6afac9fce0a | /new_technical_gaps/1 | OD183.L755-770 · f4db8f7a5d4a | 11 · ca4b72d80ce2 | 274 |
| MyOS2:184:U184-01 | OD184 @ 2c5f2b3a0c4c | /new_technical_gaps/0 | OD184.L1088-1098 · f067e1e05d03 | 11 · 8606b5863a0a | 275 |
| MyOS2:184:U184-02 | OD184 @ 2c5f2b3a0c4c | /new_technical_gaps/1 | OD184.L1099-1109 · ecd7329838b4 | 11 · 722b5a6623c7 | 276 |
| MyOS2:184:U184-03 | OD184 @ 2c5f2b3a0c4c | /new_technical_gaps/2 | OD184.L1110-1120 · 7955c3a7a7f2 | 11 · f149f8e51306 | 277 |
| MyOS2:185:U185-01 | OD185 @ 3e453ef865ee | /new_technical_gaps/0 | OD185.L1869-1892 · bcd81c7cf655 | 11 · bb24931b2e8d | 278 |
| MyOS2:185:U185-02 | OD185 @ 3e453ef865ee | /new_technical_gaps/1 | OD185.L1893-1908 · 3e5c74b88cf8 | 11 · 1d3bf9bb6518 | 279 |
| MyOS2:186:U186-01 | OD186 @ a920ec4d1014 | /new_technical_gaps/0 | OD186.L3733-3748 · 559cc037ee23 | 11 · 59eb2c2532dc | 280 |
| MyOS2:186:U186-02 | OD186 @ a920ec4d1014 | /new_technical_gaps/1 | OD186.L3749-3764 · 742018361e7a | 11 · e186bf0abdf6 | 281 |
| MyOS2:186:U186-03 | OD186 @ a920ec4d1014 | /new_technical_gaps/2 | OD186.L3765-3781 · deff99067b86 | 11 · 4616ba43d896 | 282 |
| MyOS2:187:U187-01 | OD187 @ c7ec472fb901 | /new_technical_gaps/0 | OD187.L908-923 · 171c4102cb71 | 11 · b663144fe8c9 | 283 |
| MyOS2:187:U187-02 | OD187 @ c7ec472fb901 | /new_technical_gaps/1 | OD187.L924-939 · 7017848c1caf | 11 · 35096968716b | 284 |
| MyOS2:188:U188-01 | OD188 @ 40460128d004 | /new_technical_gaps/0 | OD188.L930-940 · 61798bf7a2ff | 11 · 38f414ec9979 | 285 |
| MyOS2:188:U188-02 | OD188 @ 40460128d004 | /new_technical_gaps/1 | OD188.L941-951 · 52a8c694e7f2 | 11 · d2ef394cb780 | 286 |
| MyOS2:189:U189-01 | OD189 @ e8a607809191 | /new_technical_gaps/0 | OD189.L2126-2160 · 7d91989865cc | 11 · 637a16f5c419 | 287 |
| MyOS2:189:U189-02 | OD189 @ e8a607809191 | /new_technical_gaps/1 | OD189.L2161-2189 · 1bdccdb849c3 | 11 · 5f438cc55ea1 | 288 |
| MyOS2:190:U190-01 | OD190 @ 06c13a4e7176 | /new_technical_gaps/0 | OD190.L913-928 · cf4b5504dec9 | 11 · b8d34f9f2787 | 289 |
| MyOS2:190:U190-02 | OD190 @ 06c13a4e7176 | /new_technical_gaps/1 | OD190.L929-943 · e1e5e305c849 | 11 · 140f472a0385 | 290 |
| MyOS2:191:U191-01 | OD191 @ bca848e9ff22 | /new_technical_gaps/0 | OD191.L1920-1936 · b6d773508bb7 | 11 · bb9c87e3c93e | 291 |
| MyOS2:191:U191-02 | OD191 @ bca848e9ff22 | /new_technical_gaps/1 | OD191.L1937-1951 · a0a4c1a9adc5 | 11 · 5e438a401f48 | 292 |
| MyOS2:192:U192-01 | OD192 @ 5d728b2a17cd | /new_technical_gaps/0 | OD192.L3353-3399 · 61ecd11e0dca | 11 · 27fa5756e9f5 | 293 |
| MyOS2:192:U192-02 | OD192 @ 5d728b2a17cd | /new_technical_gaps/1 | OD192.L3400-3434 · e9505acc85e7 | 11 · a6d53dc8e1b7 | 294 |
| MyOS2:193:U193-01 | OD193 @ 6d5a42f56122 | /new_technical_gaps/0 | OD193.L266 · a9a5c78a2bc6 | 11 · 7706402024c7 | 295 |
| MyOS2:194:U194-01 | OD194 @ 1c334a46913b | /new_technical_gaps/0 | OD194.L315 · 68bcd3d05fbc | 11 · 490b3f3690c5 | 296 |
| MyOS2:195:U195-01 | OD195 @ 5609a30d6b6b | /new_technical_gaps/0 | OD195.L233 · 3ac724bd08d8 | 11 · a0cc8aa31ed4 | 297 |
| MyOS2:196:U196-01 | OD196 @ c1f4a50dcee0 | /new_technical_gaps/0 | OD196.L175 · 93e9c6b2e554 | 11 · aedf8ebdd52e | 298 |
| MyOS2:197:U197-01 | OD197 @ cc6afad68774 | /new_technical_gaps/0 | OD197.L252 · 44a31fb5f001 | 12 · e8ee4ff11fdf | 299 |
| MyOS2:198:U198-01 | OD198 @ b726e21576be | /new_technical_gaps/0 | OD198.L418 · 9850985475bc | 14 · 2513944c48ee | 300 |
| MyOS2:199:U199-01 | OD199 @ e0e958f2f59d | /new_technical_gaps/0 | OD199.L170 · 48c16976fc83 | 13 · 343279a3e580 | 301 |
| MyOS2:200:U200-01 | OD200 @ 1e3cea1b4afd | /new_technical_gaps/0 | OD200.L166 · cbcc3514c58f | 9 · 8b256f7bd3bd | 302 |
| MyOS2:201:U201-01 | OD201 @ 98129d5da5ed | /new_technical_gaps/0 | OD201.L174 · c6c452515dd3 | 10 · 14e2fa89b303 | 303 |
| MyOS2:202:U202-01 | OD202 @ 477102a8ac40 | /new_technical_gaps/0 | OD202.L148 · 871cf9a129ed | 9 · 29f61b4e34aa | 304 |
| MyOS2:203:U203-01 | OD203 @ a057d8d960e4 | /new_technical_gaps/0 | OD203.L152 · e3c29607255d | 11 · 0bbd90029865 | 305 |
| MyOS2:204:U204-01 | OD204 @ 37f4f7283f87 | /new_technical_gaps/0 | OD204.L158 · 84abf0e32ef0 | 12 · 1a4c5948d3ad | 306 |
| MyOS2:205:U205-01 | OD205 @ 8a36a195b4bd | /new_technical_gaps/0 | OD205.L167 · e8652db29612 | 12 · 61720fa0d28d | 307 |
| MyOS2:206:U206-01 | OD206 @ f0a53e9be8cc | /new_technical_gaps/0 | OD206.L683 · 7e915d0869d8 | 12 · c32441ab899a | 308 |
| MyOS2:207:U207-01 | OD207 @ b95a7b943914 | /new_technical_gaps/0 | OD207.L1209-1328 · 8ed20b9ab9c6 | 10 · 6845e27c2a60 | 309 |
| MyOS2:208:U208-01 | OD208 @ 00c3e397cfe8 | /history_records/129 | OD208.L5841 · dfd7258f4f33 | 10 · d33f818b71f6 | 310 |
| MyOS2:209:U209-01 | OD209 @ c1aa06f3db5c | /new_technical_gaps/0 | OD209.L1210 · 3e8e152ad43e | 9 · f1b39a7eff9f | 311 |
| MyOS2:210:U210-01 | OD210 @ 70ec23a6e021 | /new_technical_gaps/0 | OD210.L187 · dc942d988a7c | 10 · 004ea9dcd936 | 312 |
| MyOS2:211:U211-01 | OD211 @ 65bdd0f9361d | /new_technical_gap | OD211.L201 · 21e8c5561356 | 10 · 8c43b93fa768 | 313 |
| MyOS2:212:U212-01 | OD212 @ 3c125777367a | /new_technical_gap | OD212.L505 · 619b032fd771 | 11 · fa51fb59e969 | 314 |
| MyOS2:213:U213-01 | OD213 @ ec37b2660cd3 | /new_technical_gap | OD213.L1976 · 3bf4e4068767 | 10 · db310495dc9a | 315 |
| MyOS2:214:U214-01 | OD214 @ ab5082b86f47 | /new_technical_gap/gates | OD214.L3200 · 7c7ff8eb5892 | 10 · 79308c4196e0 | 316 |
| MyOS2:215:U215-01 | D215 @ db74f81d30f9 | /new_technical_gap/gate | D215.L4917 · 694ff0864d25 | 10 · b66822d9a2f5 | 317 |
| MyOS2:216:U216-01 | D216 @ d4b4805b5cd6 | /new_technical_gap | D216.L3735 · f5251389869a | 11 · 7b4d3df48b24 | 318 |
| MyOS2:217:U217-01 | D217 @ aac6ed240413 | /new_technical_gap | D217.L117 · 7bfa733e546e | 14 · 60fb208fa4f6 | 319 |
| MyOS2:218:U218-01 | D218 @ de0a3519c60a | /new_technical_gap | D218.L461 · 4f0134a95f8c | 15 · a4b5f1e9db81 | 320 |
| MyOS2:219:U219-01 | D219 @ 10f03c00a907 | /new_technical_gap | D219.L469 · c4fbd28055fc | 15 · 867cf2a232e8 | 321 |
| MyOS2:220:U220-01 | D220 @ b66fb134d84a | /new_technical_gap | D220.L118 · 1f37f2fb67bd | 15 · a315c367aeaf | 322 |
| MyOS2:221:U221-01 | D221 @ 9810123f7254 | /new_technical_gap | D221.L302 · f2f9f8742b97 | 20 · 6f925db0a783 | 323 |
| MyOS2:222:U222-01 | D222 @ bff88e261b48 | /new_technical_gap | D222.L367 · 83d85f2133a7 | 20 · a6084042f26a | 324 |
| MyOS2:223:U223-01 | D223 @ f87b6085b1a0 | /new_technical_gap | D223.L395 · 7aa15f6b03a5 | 22 · 05a2b4941f9f | 325 |
| MyOS2:224:U224-01 | D224 @ 1031eea0aeac | /new_technical_gap | D224.L416 · 6e3d503a5491 | 22 · 73074900d600 | 326 |
| MyOS2:225:U225-01 | D225 @ edd14796a535 | /new_technical_gap | D225.L40 · f7ae2f8afa7d | 22 · 1084b4edd2c7 | 327 |
| MyOS2:226:U226-01 | D226 @ 24f58445072b | /new_technical_gap | D226.L43 · bc1f93b071ab | 22 · 211c5fea6056 | 328 |
| MyOS2:227:U227-01 | D227 @ 4e2486c25b41 | /new_technical_gap | D227.L41 · 5a277a45ec9c | 20 · 9251654122be | 329 |
| MyOS2:228:U228-01 | D228 @ 653a77340578 | /new_technical_gap | D228.L43 · b6be043c02b3 | 20 · 03c696df0804 | 330 |
| MyOS2:229:U229-01 | D229 @ bbab61ed8fc5 | /new_technical_gap | D229.L44 · 982ee9bada3a | 20 · b09ec91bb14f | 331 |
| MyOS2:230:U230-01 | D230 @ a17d072bca0f | /new_technical_gap | D230.L43 · 7842da0ce81f | 20 · 0055965cf4e1 | 332 |

U230-01 单独核 D230 L43 原根、L44 逐键投影及 FIRST230 本人根的同一组 20 键。独立首时 2026-12-21T02:51:28.323760+08:00，文件签于 2026-12-21T02:51:50.465187+08:00。D230 L42 与 D230 L43、FIRST230 /graph_origins、E230 各自的六个原图样本已重开。FIRST230 L722 起和 L3098 的六样原计数按原笔保存。
U231-01 的准确限定 ID 为 MyOS2:231:U231-01。独立首时 2026-12-26T09:14:53.262042+08:00，FIRST231 整件 Blob/SHA d812ad0e85cb/cb5b99874aa4。D231 L44 的 20 键分别与 FIRST231 的根键及 L45 的引用核同。D231 的文件签时 2026-12-26T09:16:13.177820+08:00。首笔取到已签两图三案各 12 格。author_closed=false，blocks_bounded_source_model=false，blocks_real_execution_inference=true。
逐一比较 80 个原门中的原授权、范围、待证与重开条件，六个本批标识在 80 个真实原根内的整词命中为零。邻项逐根比较如下。

| 邻项 | 根窗 | 前门所需事实 |
| --- | --- | --- |
| MyOS2:205:U205-01 | OD205.L167 | 目录项绑定或重绑中 inode i_flags 和 i_op等成员与目录项分类的观察。 |
| MyOS2:207:U207-01 | OD207.L1209-1328 | 同一 dentry 与超级块回调和 statfs 配额/字段消费。 |
| MyOS2:209:U209-01 | OD209.L1210 | 同一目录游标实例和双向邻接、位置及回调消费。 |
| MyOS2:210:U210-01 | OD210.L187 | 同一挂载树与路径遍历输入、链接及选择。 |
| MyOS2:218:U218-01 | D218.L461 | 同一 FAT 模式、属性和 i_mode/i_attrs 的写入及返回。 |
| MyOS2:230:U230-01 | D230.L43 | 同一 FAT 游标的编号、上界与 bool 消费。 |

statfs 回调配额及 FAT 属性模式在 C207 L428–430、C218 L281–283 有各自工程对象。U231-01 首登对应 C301 L307 的实质条件。本席签作新增技术待证。指定构建、真实入口、同一有效 inode 与超级块的当次位值以及四个有类型结果的直接消费者，均需 Owner 另授权限并提供可关联原证。

| 批 | 作者原冻结 闭／文档开／技术待证／总 | 独审后四数 | 作者原窗 | 具名签词原窗 | 签字原行 |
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
| 230 | 121/1/80/202 | 122/1/80/203 | D230.L401 | I230.L378-580 | I230.L677 |

217 原审 AD217 L189 保存 G00 发起、首段与末段完整返回的原时序。218 的 AD218 L214 单记该席实读完成后采 G00。231 以本批原生记录核认本人及作者的不同阶段。

| 留存原图 | A 全量 | B 全量 | A 三样 | B 三样 |
| --- | --- | --- | --- | --- |
| 223 | 72/32/40/32 | 72/32/40/32 | 27/12/15/12 | 27/12/15/12 |
| 224 | 72/36/36/36 | 72/36/36/36 | 27/13/14/13 | 27/13/14/13 |
| 225 | 72/30/42/30 | 72/30/42/30 | 27/11/16/11 | 27/11/16/11 |
| 226 | 90/54/36/54 | 90/54/36/54 | 30/19/11/19 | 30/19/11/19 |
| 227 | 120/54/66/81 | 120/54/66/81 | 45/25/20/44 | 45/25/20/44 |
| 228 | 80/61/19/61 | 80/61/19/61 | 30/23/7/23 | 30/23/7/23 |
| 229 | 120/95/25/125 | 120/95/25/125 | 36/29/7/39 | 36/29/7/39 |
| 230 | 168/74/94/81 | 168/74/94/81 | 42/19/23/22 | 42/19/23/22 |
| 224 修 223 | 72/32/40/32 | 72/32/40/32 | 27/12/15/12 | 27/12/15/12 |

224 对 223 各图逐一重开 16 个修补格，再合回各自 72 格。230 样案 V01、V03、V05 每图各 42 格。A230 的定义行 38+j、实际格 54+15(i−1)+j，B230 箭头 39+13(j−1) 及其后第 i 行属性分别回取。D231 L408–409 的两份 230 坐标索引、D230 L42–43、FIRST230 和 E230 实体摘要、方向与经过一致。226–228 的 A 图只用 D231 登记窗所得差量见本席 R231-01。

## 逐项具名签词

四数按已闭文档／开放文档／技术待证／总数。230 作者冻结 121/1/80/202，I230 审后 122/1/80/203。231 作者零判闭，新增技术缺口一项，冻结 122/1/81/204。以下签词由本席逐项给出。

| 限定 ID | 本次签词 | 前签／来源 | I230 / AD230 或首笔 | D231 行 | 独立复核依据 |
| --- | --- | --- | --- | --- | --- |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-01 | 维持已闭 | 维持已闭 | 378 / 462 | 49 | I230 L378 六列原签 f0a0431051dd |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-02 | 维持已闭 | 维持已闭 | 379 / 463 | 50 | I230 L379 六列原签 6deab9560737 |
| CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173::R173-01 | 维持已闭 | 维持已闭 | 380 / 464 | 51 | I230 L380 六列原签 dce708d2ad71 |
| CORE-KERNEL-PACKED-BCD-174::R174-01 | 维持已闭 | 维持已闭 | 381 / 465 | 52 | I230 L381 六列原签 15d601d560a3 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-01 | 维持已闭 | 维持已闭 | 382 / 466 | 53 | I230 L382 六列原签 f8340305ba26 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-02 | 维持已闭 | 维持已闭 | 383 / 467 | 54 | I230 L383 六列原签 6ca7222cc0af |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-01 | 维持已闭 | 维持已闭 | 384 / 468 | 55 | I230 L384 六列原签 e103a7574950 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-02 | 维持已闭 | 维持已闭 | 385 / 469 | 56 | I230 L385 六列原签 98a6624f68a6 |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-01 | 维持已闭 | 维持已闭 | 386 / 470 | 57 | I230 L386 六列原签 759cff585779 |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-02 | 维持已闭 | 维持已闭 | 387 / 471 | 58 | I230 L387 六列原签 8a08b801f7d4 |
| CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183::R183-01 | 维持已闭 | 维持已闭 | 388 / 472 | 59 | I230 L388 六列原签 929282bf1484 |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-01 | 维持已闭 | 维持已闭 | 389 / 473 | 60 | I230 L389 六列原签 c404fefbecf0 |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-02 | 维持已闭 | 维持已闭 | 390 / 474 | 61 | I230 L390 六列原签 2c59f96866f8 |
| CORE-KERNEL-ERRNO-NAME-LOOKUP-185::R185-01 | 维持已闭 | 维持已闭 | 391 / 475 | 62 | I230 L391 六列原签 b90dd0d24d4d |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-01 | 维持已闭 | 维持已闭 | 392 / 476 | 63 | I230 L392 六列原签 54e9090db5c7 |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-02 | 维持已闭 | 维持已闭 | 393 / 477 | 64 | I230 L393 六列原签 5dc9951e4b0c |
| CORE-KERNEL-FAT-ALIAS-CHECKSUM-187::R187-01 | 维持已闭 | 维持已闭 | 394 / 478 | 65 | I230 L394 六列原签 7f5d49fa99a2 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-01 | 维持已闭 | 维持已闭 | 395 / 479 | 66 | I230 L395 六列原签 ec01449a3943 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-02 | 维持已闭 | 维持已闭 | 396 / 480 | 67 | I230 L396 六列原签 136ed98e75b8 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-03 | 维持已闭 | 维持已闭 | 397 / 481 | 68 | I230 L397 六列原签 4ee109ec335d |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-01 | 维持已闭 | 维持已闭 | 398 / 482 | 69 | I230 L398 六列原签 8303c41611fd |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-02 | 维持已闭 | 维持已闭 | 399 / 483 | 70 | I230 L399 六列原签 3997b2befbe9 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-03 | 维持已闭 | 维持已闭 | 400 / 484 | 71 | I230 L400 六列原签 2e1a9056ee50 |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-01 | 维持已闭 | 维持已闭 | 401 / 485 | 72 | I230 L401 六列原签 f0c4e8a5ae48 |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-02 | 维持已闭 | 维持已闭 | 402 / 486 | 73 | I230 L402 六列原签 a30f72617c40 |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-01 | 维持已闭 | 维持已闭 | 403 / 487 | 74 | I230 L403 六列原签 0314671db7da |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-02 | 维持已闭 | 维持已闭 | 404 / 488 | 75 | I230 L404 六列原签 d84cdf0a67c9 |
| CORE-KERNEL-ATA-FLUSH-CAPABILITY-193::R193-01 | 维持已闭 | 维持已闭 | 405 / 489 | 76 | I230 L405 六列原签 b8cc7c1ed2b4 |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-01 | 维持已闭 | 维持已闭 | 406 / 490 | 77 | I230 L406 六列原签 ba44557b2a15 |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-02 | 维持已闭 | 维持已闭 | 407 / 491 | 78 | I230 L407 六列原签 305233c64e60 |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-01 | 维持已闭 | 维持已闭 | 408 / 492 | 79 | I230 L408 六列原签 583e53cfb074 |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-02 | 维持已闭 | 维持已闭 | 409 / 493 | 80 | I230 L409 六列原签 9f2f9f336d3e |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-01 | 维持已闭 | 维持已闭 | 410 / 494 | 81 | I230 L410 六列原签 ba192b96dcee |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-02 | 维持已闭 | 维持已闭 | 411 / 495 | 82 | I230 L411 六列原签 8318d8af8fff |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-03 | 维持已闭 | 维持已闭 | 412 / 496 | 83 | I230 L412 六列原签 439d73d80de5 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-01 | 维持已闭 | 维持已闭 | 413 / 497 | 84 | I230 L413 六列原签 83c326a78db2 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-02 | 维持已闭 | 维持已闭 | 414 / 498 | 85 | I230 L414 六列原签 b7a5aa2180e1 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-03 | 维持已闭 | 维持已闭 | 415 / 499 | 86 | I230 L415 六列原签 a22f6018271f |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-04 | 维持已闭 | 维持已闭 | 416 / 500 | 87 | I230 L416 六列原签 8d06b19b1c8a |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-05 | 维持已闭 | 维持已闭 | 417 / 501 | 88 | I230 L417 六列原签 3634571430aa |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-01 | 维持已闭 | 维持已闭 | 418 / 502 | 89 | I230 L418 六列原签 d466840cd176 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-02 | 维持已闭 | 维持已闭 | 419 / 503 | 90 | I230 L419 六列原签 28c5238f109b |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-03 | 维持已闭 | 维持已闭 | 420 / 504 | 91 | I230 L420 六列原签 1237c5c36e8f |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-04 | 维持已闭 | 维持已闭 | 421 / 505 | 92 | I230 L421 六列原签 ffc67219ec84 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-01 | 维持已闭 | 维持已闭 | 422 / 506 | 93 | I230 L422 六列原签 6c5b51ad86b8 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-02 | 维持已闭 | 维持已闭 | 423 / 507 | 94 | I230 L423 六列原签 2b54c265b08c |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-03 | 维持已闭 | 维持已闭 | 424 / 508 | 95 | I230 L424 六列原签 5140f17bd871 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-04 | 维持已闭 | 维持已闭 | 425 / 509 | 96 | I230 L425 六列原签 cffddd3410b7 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-05 | 维持已闭 | 维持已闭 | 426 / 510 | 97 | I230 L426 六列原签 b5bfc3494437 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-01 | 维持已闭 | 维持已闭 | 427 / 511 | 98 | I230 L427 六列原签 7d3b8fc6dfc4 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-02 | 维持已闭 | 维持已闭 | 428 / 512 | 99 | I230 L428 六列原签 53360a3e1bdd |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-03 | 维持已闭 | 维持已闭 | 429 / 513 | 100 | I230 L429 六列原签 9e4842a40e82 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-04 | 维持已闭 | 维持已闭 | 430 / 514 | 101 | I230 L430 六列原签 167c6ab950fa |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-01 | 维持已闭 | 维持已闭 | 431 / 515 | 102 | I230 L431 六列原签 0791cc7d8a40 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-02 | 维持已闭 | 维持已闭 | 432 / 516 | 103 | I230 L432 六列原签 cc4d610f3040 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-03 | 维持已闭 | 维持已闭 | 433 / 517 | 104 | I230 L433 六列原签 7a7f5ff9e3a7 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-04 | 维持已闭 | 维持已闭 | 434 / 518 | 105 | I230 L434 六列原签 73ec6826b77a |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-05 | 维持已闭 | 维持已闭 | 435 / 519 | 106 | I230 L435 六列原签 a6beca7e42ca |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-01 | 维持已闭 | 维持已闭 | 436 / 520 | 107 | I230 L436 六列原签 41600475323b |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-02 | 维持已闭 | 维持已闭 | 437 / 521 | 108 | I230 L437 六列原签 6dd92c2c7c70 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-03 | 维持已闭 | 维持已闭 | 438 / 522 | 109 | I230 L438 六列原签 4ee828977071 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-01 | 维持已闭 | 维持已闭 | 439 / 523 | 110 | I230 L439 六列原签 8866177d8398 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-02 | 维持已闭 | 维持已闭 | 440 / 524 | 111 | I230 L440 六列原签 d968cc19be46 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-03 | 维持已闭 | 维持已闭 | 441 / 525 | 112 | I230 L441 六列原签 2f0dfb0eb931 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-04 | 维持已闭 | 维持已闭 | 442 / 526 | 113 | I230 L442 六列原签 df136d0c4785 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-05 | 维持已闭 | 维持已闭 | 443 / 527 | 114 | I230 L443 六列原签 734d34d69300 |
| CORE-KERNEL-CPU-CAPABILITY-WORDS-204::R204-01 | 维持已闭 | 维持已闭 | 444 / 528 | 115 | I230 L444 六列原签 a52082945817 |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-01 | 维持已闭 | 维持已闭 | 445 / 529 | 116 | I230 L445 六列原签 5dd5b5228518 |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-02 | 维持已闭 | 维持已闭 | 446 / 530 | 117 | I230 L446 六列原签 6bd5f75ad80e |
| CORE-KERNEL-PACKED-BCD-174::U174-01 | 维持技术待证 | 维持技术待证 | 447 / 531 | 118 | OD174.L51-67 原根 8f7f3b7c4389 |
| CORE-KERNEL-PACKED-BCD-174::U174-02 | 维持技术待证 | 维持技术待证 | 448 / 532 | 119 | OD174.L68-82 原根 dd82110248ee |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | 维持技术待证 | 维持技术待证 | 449 / 533 | 120 | OD175.L527-546 原根 f61fb0ce4690 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | 维持技术待证 | 维持技术待证 | 450 / 534 | 121 | OD175.L547-562 原根 47066cde47cb |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01 | 维持技术待证 | 维持技术待证 | 451 / 535 | 122 | OD176.L474-493 原根 54a253f60c28 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02 | 维持技术待证 | 维持技术待证 | 452 / 536 | 123 | OD176.L494-508 原根 8df9cbf6797d |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-01 | 维持技术待证 | 维持技术待证 | 453 / 537 | 124 | OD177.L841-875 原根 8ca506a36211 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-02 | 维持技术待证 | 维持技术待证 | 454 / 538 | 125 | OD177.L876-898 原根 9171b2985fd6 |
| MyOS2:178:U178-01 | 维持技术待证 | 维持技术待证 | 455 / 539 | 126 | OD178.L472-506 原根 2bd643613bef |
| MyOS2:178:U178-02 | 维持技术待证 | 维持技术待证 | 456 / 540 | 127 | OD178.L507-540 原根 116441e01f78 |
| MyOS2:178:U178-03 | 维持技术待证 | 维持技术待证 | 457 / 541 | 128 | OD178.L541-569 原根 e72d0750ef4d |
| MyOS2:178:U178-04 | 维持技术待证 | 维持技术待证 | 458 / 542 | 129 | OD178.L570-602 原根 bfa745a2b46e |
| MyOS2:179:U179-01 | 维持技术待证 | 维持技术待证 | 459 / 543 | 130 | OD179.L733-773 原根 4a7a30f5305e |
| MyOS2:179:U179-02 | 维持技术待证 | 维持技术待证 | 460 / 544 | 131 | OD179.L774-814 原根 39b9bd87383a |
| MyOS2:180:U180-01 | 维持技术待证 | 维持技术待证 | 461 / 545 | 132 | OD180.L507-545 原根 995ce3ec923b |
| MyOS2:180:U180-02 | 维持技术待证 | 维持技术待证 | 462 / 546 | 133 | OD180.L546-568 原根 e924ed2b54f8 |
| MyOS2:181:U181-01 | 维持技术待证 | 维持技术待证 | 463 / 547 | 134 | OD181.L799-853 原根 9c8e65a25001 |
| MyOS2:181:U181-02 | 维持技术待证 | 维持技术待证 | 464 / 548 | 135 | OD181.L854-904 原根 c7e1dbd6eae1 |
| MyOS2:182:U182-01 | 维持技术待证 | 维持技术待证 | 465 / 549 | 136 | OD182.L777-793 原根 f9f47b6a7550 |
| MyOS2:182:U182-02 | 维持技术待证 | 维持技术待证 | 466 / 550 | 137 | OD182.L794-809 原根 3d3788020dbc |
| MyOS2:183:U183-01 | 维持技术待证 | 维持技术待证 | 467 / 551 | 138 | OD183.L736-754 原根 0afb35d5afb4 |
| MyOS2:183:U183-02 | 维持技术待证 | 维持技术待证 | 468 / 552 | 139 | OD183.L755-770 原根 ca4b72d80ce2 |
| MyOS2:184:U184-01 | 维持技术待证 | 维持技术待证 | 469 / 553 | 140 | OD184.L1088-1098 原根 8606b5863a0a |
| MyOS2:184:U184-02 | 维持技术待证 | 维持技术待证 | 470 / 554 | 141 | OD184.L1099-1109 原根 722b5a6623c7 |
| MyOS2:184:U184-03 | 维持技术待证 | 维持技术待证 | 471 / 555 | 142 | OD184.L1110-1120 原根 f149f8e51306 |
| MyOS2:185:U185-01 | 维持技术待证 | 维持技术待证 | 472 / 556 | 143 | OD185.L1869-1892 原根 bb24931b2e8d |
| MyOS2:185:U185-02 | 维持技术待证 | 维持技术待证 | 473 / 557 | 144 | OD185.L1893-1908 原根 1d3bf9bb6518 |
| MyOS2:186:U186-01 | 维持技术待证 | 维持技术待证 | 474 / 558 | 145 | OD186.L3733-3748 原根 59eb2c2532dc |
| MyOS2:186:U186-02 | 维持技术待证 | 维持技术待证 | 475 / 559 | 146 | OD186.L3749-3764 原根 e186bf0abdf6 |
| MyOS2:186:U186-03 | 维持技术待证 | 维持技术待证 | 476 / 560 | 147 | OD186.L3765-3781 原根 4616ba43d896 |
| MyOS2:187:U187-01 | 维持技术待证 | 维持技术待证 | 477 / 561 | 148 | OD187.L908-923 原根 b663144fe8c9 |
| MyOS2:187:U187-02 | 维持技术待证 | 维持技术待证 | 478 / 562 | 149 | OD187.L924-939 原根 35096968716b |
| MyOS2:188:U188-01 | 维持技术待证 | 维持技术待证 | 479 / 563 | 150 | OD188.L930-940 原根 38f414ec9979 |
| MyOS2:188:U188-02 | 维持技术待证 | 维持技术待证 | 480 / 564 | 151 | OD188.L941-951 原根 d2ef394cb780 |
| MyOS2:189:U189-01 | 维持技术待证 | 维持技术待证 | 481 / 565 | 152 | OD189.L2126-2160 原根 637a16f5c419 |
| MyOS2:189:U189-02 | 维持技术待证 | 维持技术待证 | 482 / 566 | 153 | OD189.L2161-2189 原根 5f438cc55ea1 |
| MyOS2:190:U190-01 | 维持技术待证 | 维持技术待证 | 483 / 567 | 154 | OD190.L913-928 原根 b8d34f9f2787 |
| MyOS2:190:U190-02 | 维持技术待证 | 维持技术待证 | 484 / 568 | 155 | OD190.L929-943 原根 140f472a0385 |
| MyOS2:191:U191-01 | 维持技术待证 | 维持技术待证 | 485 / 569 | 156 | OD191.L1920-1936 原根 bb9c87e3c93e |
| MyOS2:191:U191-02 | 维持技术待证 | 维持技术待证 | 486 / 570 | 157 | OD191.L1937-1951 原根 5e438a401f48 |
| MyOS2:192:U192-01 | 维持技术待证 | 维持技术待证 | 487 / 571 | 158 | OD192.L3353-3399 原根 27fa5756e9f5 |
| MyOS2:192:U192-02 | 维持技术待证 | 维持技术待证 | 488 / 572 | 159 | OD192.L3400-3434 原根 a6d53dc8e1b7 |
| MyOS2:193:U193-01 | 维持技术待证 | 维持技术待证 | 489 / 573 | 160 | OD193.L266 原根 7706402024c7 |
| MyOS2:194:U194-01 | 维持技术待证 | 维持技术待证 | 490 / 574 | 161 | OD194.L315 原根 490b3f3690c5 |
| MyOS2:195:U195-01 | 维持技术待证 | 维持技术待证 | 491 / 575 | 162 | OD195.L233 原根 a0cc8aa31ed4 |
| MyOS2:196:U196-01 | 维持技术待证 | 维持技术待证 | 492 / 576 | 163 | OD196.L175 原根 aedf8ebdd52e |
| MyOS2:197:U197-01 | 维持技术待证 | 维持技术待证 | 493 / 577 | 164 | OD197.L252 原根 e8ee4ff11fdf |
| MyOS2:198:U198-01 | 维持技术待证 | 维持技术待证 | 494 / 578 | 165 | OD198.L418 原根 2513944c48ee |
| MyOS2:199:U199-01 | 维持技术待证 | 维持技术待证 | 495 / 579 | 166 | OD199.L170 原根 343279a3e580 |
| MyOS2:200:U200-01 | 维持技术待证 | 维持技术待证 | 496 / 580 | 167 | OD200.L166 原根 8b256f7bd3bd |
| MyOS2:201:U201-01 | 维持技术待证 | 维持技术待证 | 497 / 581 | 168 | OD201.L174 原根 14e2fa89b303 |
| MyOS2:202:U202-01 | 维持技术待证 | 维持技术待证 | 498 / 582 | 169 | OD202.L148 原根 29f61b4e34aa |
| MyOS2:203:U203-01 | 维持技术待证 | 维持技术待证 | 499 / 583 | 170 | OD203.L152 原根 0bbd90029865 |
| MyOS2:204:U204-01 | 维持技术待证 | 维持技术待证 | 500 / 584 | 171 | OD204.L158 原根 1a4c5948d3ad |
| MyOS2:205:U205-01 | 维持技术待证 | 维持技术待证 | 501 / 585 | 172 | OD205.L167 原根 61720fa0d28d |
| MyOS2:206:U206-01 | 维持技术待证 | 维持技术待证 | 502 / 586 | 173 | OD206.L683 原根 c32441ab899a |
| MyOS2:207:U207-01 | 维持技术待证 | 维持技术待证 | 503 / 587 | 174 | OD207.L1209-1328 原根 6845e27c2a60 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-01 | 维持已闭 | 维持已闭 | 504 / 588 | 175 | I230 L504 六列原签 dbd749fc6a5d |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-02 | 维持已闭 | 维持已闭 | 505 / 589 | 176 | I230 L505 六列原签 43b92917fb80 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-03 | 维持已闭 | 维持已闭 | 506 / 590 | 177 | I230 L506 六列原签 07faa15748a1 |
| MyOS2:208:U208-01 | 维持技术待证 | 维持技术待证 | 507 / 591 | 178 | OD208.L5841 原根 d33f818b71f6 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-01 | 维持已闭 | 维持已闭 | 508 / 592 | 179 | I230 L508 六列原签 ba3c46398f69 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-02 | 维持已闭 | 维持已闭 | 509 / 593 | 180 | I230 L509 六列原签 bca338494efb |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-03 | 维持已闭 | 维持已闭 | 510 / 594 | 181 | I230 L510 六列原签 fdcba930cca0 |
| MyOS2:209:U209-01 | 维持技术待证 | 维持技术待证 | 511 / 595 | 182 | OD209.L1210 原根 f1b39a7eff9f |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-01 | 维持已闭 | 维持已闭 | 512 / 596 | 183 | I230 L512 六列原签 f501e0f6606d |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-02 | 维持已闭 | 维持已闭 | 513 / 597 | 184 | I230 L513 六列原签 5c1a5329fe7f |
| MyOS2:210:U210-01 | 维持技术待证 | 维持技术待证 | 514 / 598 | 185 | OD210.L187 原根 004ea9dcd936 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-01 | 维持已闭 | 维持已闭 | 515 / 599 | 186 | I230 L515 六列原签 513e102c33e4 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-02 | 维持已闭 | 维持已闭 | 516 / 600 | 187 | I230 L516 六列原签 33cc88f1295a |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-03 | 维持已闭 | 维持已闭 | 517 / 601 | 188 | I230 L517 六列原签 c4b7255e57bb |
| MyOS2:211:U211-01 | 维持技术待证 | 维持技术待证 | 518 / 602 | 189 | OD211.L201 原根 8c43b93fa768 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-01 | 维持已闭 | 维持已闭 | 519 / 603 | 190 | I230 L519 六列原签 5cf64e4b9fb5 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-02 | 维持已闭 | 维持已闭 | 520 / 604 | 191 | I230 L520 六列原签 f3a4b6efde6e |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-03 | 维持已闭 | 维持已闭 | 521 / 605 | 192 | I230 L521 六列原签 8ed70007f619 |
| MyOS2:212:U212-01 | 维持技术待证 | 维持技术待证 | 522 / 606 | 193 | OD212.L505 原根 fa51fb59e969 |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-01 | 维持已闭 | 维持已闭 | 523 / 607 | 194 | I230 L523 六列原签 8ef2d9a98100 |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-02 | 维持已闭 | 维持已闭 | 524 / 608 | 195 | I230 L524 六列原签 e3edbd911ebb |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-03 | 维持已闭 | 维持已闭 | 525 / 609 | 196 | I230 L525 六列原签 ee1716257a9c |
| MyOS2:213:U213-01 | 维持技术待证 | 维持技术待证 | 526 / 610 | 197 | OD213.L1976 原根 db310495dc9a |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-01 | 维持已闭 | 维持已闭 | 527 / 611 | 198 | I230 L527 六列原签 9a4a31ca8b01 |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-02 | 维持已闭 | 维持已闭 | 528 / 612 | 199 | I230 L528 六列原签 7bb50254086a |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-03 | 维持已闭 | 维持已闭 | 529 / 613 | 200 | I230 L529 六列原签 4b9c8df53bc5 |
| MyOS2:214:U214-01 | 维持技术待证 | 维持技术待证 | 530 / 614 | 201 | OD214.L3200 原根 79308c4196e0 |
| CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-01 | 维持已闭 | 维持已闭 | 531 / 615 | 202 | I230 L531 六列原签 16742488b555 |
| CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-02 | 维持已闭 | 维持已闭 | 532 / 616 | 203 | I230 L532 六列原签 75e46bbc164b |
| MyOS2:215:U215-01 | 维持技术待证 | 维持技术待证 | 533 / 617 | 204 | D215.L4917 原根 b66822d9a2f5 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-01 | 维持已闭 | 维持已闭 | 534 / 618 | 205 | I230 L534 六列原签 7502aa19d665 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-02 | 维持已闭 | 维持已闭 | 535 / 619 | 206 | I230 L535 六列原签 59aa00ff44f0 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-03 | 维持已闭 | 维持已闭 | 536 / 620 | 207 | I230 L536 六列原签 bbd363b84008 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-04 | 维持已闭 | 维持已闭 | 537 / 621 | 208 | I230 L537 六列原签 65ab5e2742d1 |
| MyOS2:216:U216-01 | 维持技术待证 | 维持技术待证 | 538 / 622 | 209 | D216.L3735 原根 7b4d3df48b24 |
| CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-01 | 维持已闭 | 维持已闭 | 539 / 623 | 210 | I230 L539 六列原签 cb20e8149bb7 |
| CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-02 | 维持已闭 | 维持已闭 | 540 / 624 | 211 | I230 L540 六列原签 1e437aa24114 |
| MyOS2:217:U217-01 | 维持技术待证 | 维持技术待证 | 541 / 625 | 212 | D217.L117 原根 60fb208fa4f6 |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-01 | 维持已闭 | 维持已闭 | 542 / 626 | 213 | I230 L542 六列原签 3c7f1fc606ff |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-02 | 维持已闭 | 维持已闭 | 543 / 627 | 214 | I230 L543 六列原签 74cd98f9ff46 |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-03 | 维持已闭 | 维持已闭 | 544 / 628 | 215 | I230 L544 六列原签 912152cdbaa7 |
| MyOS2:218:U218-01 | 维持技术待证 | 维持技术待证 | 545 / 629 | 216 | D218.L461 原根 a4b5f1e9db81 |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-01 | 维持已闭 | 维持已闭 | 546 / 630 | 217 | I230 L546 六列原签 712c6dcf54a9 |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-02 | 维持已闭 | 维持已闭 | 547 / 631 | 218 | I230 L547 六列原签 6708d9893017 |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-03 | 维持已闭 | 维持已闭 | 548 / 632 | 219 | I230 L548 六列原签 69b671833e0d |
| MyOS2:219:U219-01 | 维持技术待证 | 维持技术待证 | 549 / 633 | 220 | D219.L469 原根 867cf2a232e8 |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-01 | 维持已闭 | 维持已闭 | 550 / 634 | 221 | I230 L550 六列原签 0a5e8e919cfc |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-02 | 维持已闭 | 维持已闭 | 551 / 635 | 222 | I230 L551 六列原签 2f727df94a53 |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-03 | 维持已闭 | 维持已闭 | 552 / 636 | 223 | I230 L552 六列原签 ecc59d8fde9d |
| MyOS2:220:U220-01 | 维持技术待证 | 维持技术待证 | 553 / 637 | 224 | D220.L118 原根 a315c367aeaf |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-01 | 维持已闭 | 维持已闭 | 554 / 638 | 225 | I230 L554 六列原签 5e452195842a |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-02 | 维持已闭 | 维持已闭 | 555 / 639 | 226 | I230 L555 六列原签 445618692d54 |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-03 | 维持已闭 | 维持已闭 | 556 / 640 | 227 | I230 L556 六列原签 08a3302f66fb |
| MyOS2:221:U221-01 | 维持技术待证 | 维持技术待证 | 557 / 641 | 228 | D221.L302 原根 6f925db0a783 |
| CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221::R221-01 | 维持已闭 | 维持已闭 | 558 / 642 | 229 | I230 L558 六列原签 c4065f0cd194 |
| CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221::R221-02 | 维持已闭 | 维持已闭 | 559 / 643 | 230 | I230 L559 六列原签 cfd6322f4c9a |
| MyOS2:222:U222-01 | 维持技术待证 | 维持技术待证 | 560 / 644 | 231 | D222.L367 原根 a6084042f26a |
| CORE-KERNEL-PCI-FUNCTION-COORDINATES-222::R222-01 | 维持已闭 | 维持已闭 | 561 / 645 | 232 | I230 L561 六列原签 dcccd2d215d2 |
| MyOS2:223:U223-01 | 维持技术待证 | 维持技术待证 | 562 / 646 | 233 | D223.L395 原根 05a2b4941f9f |
| CORE-KERNEL-PENDING-SIGNAL-SELECTION-223::R223-01 | 维持已闭 | 维持已闭 | 563 / 647 | 234 | I230 L563 六列原签 a44de60df9f8 |
| MyOS2:224:U224-01 | 维持技术待证 | 维持技术待证 | 564 / 648 | 235 | D224.L416 原根 73074900d600 |
| CORE-KERNEL-FAT-FIRST-CLUSTER-FIELDS-224::R224-01 | 维持已闭 | 维持已闭 | 565 / 649 | 236 | I230 L565 六列原签 f0c9d573d23a |
| MyOS2:225:U225-01 | 维持技术待证 | 维持技术待证 | 566 / 650 | 237 | D225.L40 原根 1084b4edd2c7 |
| CORE-KERNEL-SIGNAL-MASK-WORD-EDITS-225::R225-01 | 维持已闭 | 维持已闭 | 567 / 651 | 238 | I230 L567 六列原签 43a2ec9a56f9 |
| MyOS2:226:U226-01 | 维持技术待证 | 维持技术待证 | 568 / 652 | 239 | D226.L43 原根 211c5fea6056 |
| CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226::R226-01 | 维持已闭 | 维持已闭 | 569 / 653 | 240 | I230 L569 六列原签 f7b0f035e067 |
| CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226::R226-02 | 维持已闭 | 维持已闭 | 570 / 654 | 241 | I230 L570 六列原签 5e3ca493d36c |
| MyOS2:227:U227-01 | 维持技术待证 | 维持技术待证 | 571 / 655 | 242 | D227.L41 原根 9251654122be |
| CORE-KERNEL-E820-MAP-LABELS-227::R227-01 | 维持已闭 | 维持已闭 | 572 / 656 | 243 | I230 L572 六列原签 0e8329e5bd61 |
| MyOS2:228:U228-01 | 维持技术待证 | 维持技术待证 | 573 / 657 | 244 | D228.L43 原根 03c696df0804 |
| CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-01 | 维持已闭 | 维持已闭 | 574 / 658 | 245 | I230 L574 六列原签 8e5d2d346b5e |
| CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-02 | 维持已闭 | 维持已闭 | 575 / 659 | 246 | I230 L575 六列原签 67df8793dad9 |
| CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-03 | 维持已闭 | 维持已闭 | 576 / 660 | 247 | I230 L576 六列原签 bbd618e6af0f |
| MyOS2:229:U229-01 | 维持技术待证 | 维持技术待证 | 577 / 661 | 248 | D229.L44 原根 b09ec91bb14f |
| CORE-KERNEL-KTIME-ORDER-PREDICATES-229::R229-01 | 维持已闭 | 本次签闭 | 578 / 662 | 249 | I230 L578 六列原签 0d3082f24d6d |
| MyOS2:230:U230-01 | 维持技术待证 | 本批新增技术待证 | 579 / 663 | 250 | D230.L43 原根 0055965cf4e1 |
| CORE-KERNEL-FAT-ENTRY-CURSOR-230::R230-01 | 本次签闭 | 本批新增开放文档 | 580 / 664 | 251 | D230 原列表与 D229 十键分别复核，D231 L42、411 及 T/E/M |
| MyOS2:231:U231-01 | 本批新增技术待证 | 独立首登 | FIRST231 L7 | 44–45 | 80 原门比较、两份已签图与当次真实消费者证据缺口 |
| CORE-KERNEL-VFS-INODE-SUPERBLOCK-FLAGS-231::R231-01 | 本批新增开放文档 | 本席首登 | 本审 R231-01 | 27、408 | A226 一格、A227 三格、A228 一格超出全部登记窗 |

D00-230 单签已闭。D00-231 的开放项为 R231-01。231 审后 123 闭、1 文档开、81 技术待证，共 205。上表 122 行维持已闭、1 行本次签闭、80 行维持技术待证、1 行本批新增技术待证、1 行本批新增开放文档。

## 本人原生阅读、分支复核与用量

同一 lead 固定提交 cc53830f3725 的 C301、AD230 含 I230、K230 逐段实读。下表列本人原生返回，含完整起止校验。作者自己的实读另以固定读账和其原生返回交叉核实。

| 固定源 | Blob / SHA | 行／本人原生序号 | 作者本人原生序号 |
| --- | --- | --- | --- |
| C301 | fc0133ef8a8f / 3981a2e6e5e9 | 1–243 / 132，244–405 / 137 | 150,155 |
| AD230 | b8d5866bdd9f / 314c8cd5b532 | 1–188 / 142，189–457 / 147，458–658 / 152，659–761 / 157 | 128,133,138,143 |
| K230 | 328a70ee45de / 43e0467198cb | 1–180 / 178 | 143 |

本人 28 项、13 段已确认；工作令实读 L1–610，MA 1.1-r10.359 的全文及配套和 Mne 指定局部均按当时物理窗核验。段终确认序号 105。作者本人序号 104 确认 13 段，原生 G00 完整返回序号 221。

| 源 | 固定版本 | 实读逻辑件 | 亲读物理行 | 整件 SHA / 切片 SHA | 本人原生序号 |
| --- | --- | --- | --- | --- | --- |
| GUIDE01 | cc53830f3725 | agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md | 1–610 | 199d80aca4e3 / 199d80aca4e3 | 40,45,50 |
| GUIDE02 | cc53830f3725 | agent-workspace/README.md | 1–52 | 3eacc59b473a / 3eacc59b473a | 50,55 |
| GUIDE03 | cc53830f3725 | agent-workspace/conventions.md | 1–63 | 78cf52c177ed / 78cf52c177ed | 55 |
| GUIDE04 | cc53830f3725 | agent-workspace/tasks/00-gpt-task-protocol-v2.md | 1–117 | 3a38f239f4a8 / 3a38f239f4a8 | 55 |
| GUIDE05 | cc53830f3725 | agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md | 1–108 | 87611ad53e68 / 87611ad53e68 | 55 |
| GUIDE06 | cc53830f3725 | agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md | 1–41 | 9fbdaf9a174b / 9fbdaf9a174b | 55,60 |
| GUIDE07 | cc53830f3725 | agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md | 1–45 | 3c4665950f27 / 3c4665950f27 | 60 |
| GUIDE08 | cc53830f3725 | agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md | 1–79 | a60f26834a71 / a60f26834a71 | 60 |
| GUIDE09 | cc53830f3725 | agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md | 1–68 | 4170527390d2 / 4170527390d2 | 60 |
| GUIDE10 | cc53830f3725 | agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md | 1–58 | e2f8e1ad062d / e2f8e1ad062d | 60 |
| GUIDE11 | cc53830f3725 | agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md | 1–65 | 256e51a561a5 / 256e51a561a5 | 60 |
| GUIDE12 | cc53830f3725 | agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md | 1–68 | 94610f2cbccc / 94610f2cbccc | 60,65 |
| GUIDE13 | cc53830f3725 | agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md | 1–140 | b48ecd092860 / b48ecd092860 | 65 |
| GUIDE14 | cc53830f3725 | agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md | 1–59 | 078c013e797e / 078c013e797e | 65 |
| GUIDE15 | cc53830f3725 | agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md | 1–67 | 15df133f06ce / 15df133f06ce | 65,70 |
| GUIDE16 | cc53830f3725 | agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md | 1–122 | 5663f6a293fe / 5663f6a293fe | 70 |
| GUIDE17 | 016ab9422da4 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/06-independent-design/49-common-guidance-1.1-r10.359-release.md | 1–17 | 747381e11a89 / 747381e11a89 | 70 |
| GUIDE18 | 590e4eb16508 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/04-pack.md | 1–35 | d93ef66c34dc / d93ef66c34dc | 70,75 |
| GUIDE19 | 590e4eb16508 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/05-distribution.md | 1–33 | 2895ff5b585b / 2895ff5b585b | 75 |
| GUIDE20 | b234c6c91a2e | current/behavior-guidance-entry.md | 1–49 | b6f90a7ded46 / b6f90a7ded46 | 75 |
| GUIDE21 | b234c6c91a2e | agent-guidance/model-registry.md | 1–94 | d028276fd654 / d028276fd654 | 75,80 |
| GUIDE22 | 273f02080353 | README.md | 1–44 | 6470d9888f7e / 6470d9888f7e | 80 |
| GUIDE23 | 273f02080353 | commands/receive-mnemosyne-handoff.md | 1–86 | 27c9c8ae49f3 / 27c9c8ae49f3 | 80 |
| GUIDE24 | 273f02080353 | current/human-approved-spec.md | 186–205 | 6565dda20b88 / 2bdde7d5727a | 80 |
| GUIDE25 | 273f02080353 | notes/registries/project-research-display-name-registry-v0.1.md | 445–595 | 44623fc0b5cd / cac638b16b60 | 80,85 |
| GUIDE26 | 590e4eb16508 | 07-review-kit.tar.gz!README.md | 1–19 | 2022395d8ee4 / 2022395d8ee4 | 85 |
| GUIDE27 | 590e4eb16508 | 07-review-kit.tar.gz!archive/agent-guidance/norm-candidates/README.md | 1–94 | 8a04c2610fe0 / 8a04c2610fe0 | 85 |
| GUIDE28 | 590e4eb16508 | 07-review-kit.tar.gz!FULL-RULES.md | 1–572 | c875594cc212 / c875594cc212 | 85,90,95,100 |


| 组 | 实际 ref | 固定版本 | Blob / 整件 SHA | 原行 | 含尾 B/LF/CR/TAB · SHA |
| --- | --- | --- | --- | --- | --- |
| flags | refs/remotes/origin/time | a039d9803ade | 6019436417ad / 67d64e8ae02f | 41 | 42/1/0/1 · cbbe2a0a6613 |
| flags | refs/remotes/origin/master | 265f8a5a04cd | 6019436417ad / 67d64e8ae02f | 41 | 42/1/0/1 · cbbe2a0a6613 |
| flags | HEAD | e8e60cd19540 | 69f129d529fe / fb42dce04a4a | 40 | 29/1/0/1 · c507a180ec1d |
| panic | refs/remotes/origin/time | a039d9803ade | 2e9d5b195559 / 08104a5fa836 | 79 | 32/1/0/1 · fbc05cdd7f27 |
| panic | refs/remotes/origin/master | 265f8a5a04cd | 2e9d5b195559 / 08104a5fa836 | 79 | 32/1/0/1 · fbc05cdd7f27 |
| panic | HEAD | e8e60cd19540 | a66882bf491d / 45f2862ffa29 | 79 | 36/1/0/1 · 274d8814828a |

time 与直接 master 按完整远端 ref 重开，历史 master 按 source-master:HEAD 取 e8e60cd19540。flags 两组四向整行计数均 1/1/0/0，panic 同样为 1/1/0/0。下列时刻均在各自比较组取完后登记。

| 组 | 设计 C301 上海时刻 | 作者上海时刻 | 本席上海时刻 |
| --- | --- | --- | --- |
| flags | 2026-12-21T03:20:14.907845+08:00 | 2026-12-26T09:06:27.794568+08:00 | 2026-12-26T09:30:36.657603+08:00 |
| panic | 2026-12-21T03:20:14.919469+08:00 | 2026-12-26T09:06:27.823822+08:00 | 2026-12-26T09:30:36.672048+08:00 |

以下来源别名从固定成品各自打开。版本和指纹取短十二位；本机原件按逻辑名索引。各门的真实入口、实引原窗和含尾指纹见对应行。对同一公开路径的历史冻结、直接 master 与历史 master 均分别核版。

| 别名 | 源路径或原件 | ref @ 版本 | Git Blob / 整件 SHA | B / LF / CR / TAB |
| --- | --- | --- | --- | --- |
| FS | mykernel/include/linux/fs/fs.h | refs/remotes/origin/time @ a039d9803ade | fe527991618b / a05313d1cfc5 | 121597/3508/0/6577 |
| TY | mykernel/include/linux/kernel/types.h | refs/remotes/origin/time @ a039d9803ade | ef531baa8317 / 455ddf978d1c | 6524/240/0/521 |
| C301 | agent-workspace/lead/MYOS2-LEAD-002/301-kernel-vfs-inode-superblock-flags-contract.md | refs/remotes/origin/agent/MYOS2-LEAD-002 @ cc53830f3725 | fc0133ef8a8f / 3981a2e6e5e9 | 49319/405/0/0 |
| T231 | kernel-vfs-inode-superblock-flags.md | 第231批具名冻结件 @ 04a35598582d | 7906175d682c / 04a35598582d | 69021/79/0/0 |
| A231 | facts-and-boundaries.yaml | 第231批具名冻结件 @ da58d840a5ca | 5d336f2b289e / da58d840a5ca | 123576/187/0/0 |
| B231 | kernel-vfs-inode-superblock-flags-paths.dot | 第231批具名冻结件 @ 6205b33650f9 | 134ce42624ab / 6205b33650f9 | 144096/191/0/0 |
| D231 | deferred-findings.yaml | 第231批具名冻结件 @ 8d2acea289e4 | 9fb8afaa2820 / 8d2acea289e4 | 1645164/411/0/0 |
| E231 | evidence.md | 第231批具名冻结件 @ 25124833fa41 | 9fa025dbfcd5 / 25124833fa41 | 92061/182/0/45 |
| CANARY | canary-comparison.json | 本批本机实际字节 @ e06ab7463bd0 | 27086142cfea / e06ab7463bd0 | 2498/108/0/0 |
| TIME_FLAGS | mykernel/scripts/options_flags.cmake | refs/remotes/origin/time @ a039d9803ade | 6019436417ad / 67d64e8ae02f | 2658/84/0/87 |
| DIRECT_FLAGS | mykernel/scripts/options_flags.cmake | refs/remotes/origin/master @ 265f8a5a04cd | 6019436417ad / 67d64e8ae02f | 2658/84/0/87 |
| HIST_FLAGS | mykernel/scripts/options_flags.cmake | source-master:HEAD @ e8e60cd19540 | 69f129d529fe / fb42dce04a4a | 2546/78/0/83 |
| TIME_PANIC | mykernel/debug/panic.c | refs/remotes/origin/time @ a039d9803ade | 2e9d5b195559 / 08104a5fa836 | 6472/213/0/210 |
| DIRECT_PANIC | mykernel/debug/panic.c | refs/remotes/origin/master @ 265f8a5a04cd | 2e9d5b195559 / 08104a5fa836 | 6472/213/0/210 |
| HIST_PANIC | mykernel/debug/panic.c | source-master:HEAD @ e8e60cd19540 | a66882bf491d / 45f2862ffa29 | 6476/213/0/210 |
| AD230 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-ENTRY-CURSOR-230-review.md | refs/remotes/origin/agent/MYOS2-LEAD-002 @ cc53830f3725 | b8d5866bdd9f / 314c8cd5b532 | 89696/761/0/0 |
| K230 | agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-21-fat-entry-cursor230-reviewed-vfs-inode-superblock-flags231.md | refs/remotes/origin/agent/MYOS2-LEAD-002 @ cc53830f3725 | 328a70ee45de / 43e0467198cb | 12232/180/0/0 |
| GUIDE01 | agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md | refs/remotes/origin/agent/MYOS2-LEAD-002 @ cc53830f3725 | ddc6117ded77 / 199d80aca4e3 | 90690/610/0/0 |
| GUIDE02 | agent-workspace/README.md | refs/remotes/origin/agent/MYOS2-LEAD-002 @ cc53830f3725 | 1deef3891013 / 3eacc59b473a | 4893/52/0/0 |
| GUIDE03 | agent-workspace/conventions.md | refs/remotes/origin/agent/MYOS2-LEAD-002 @ cc53830f3725 | ca21465d1319 / 78cf52c177ed | 6041/63/0/0 |
| GUIDE04 | agent-workspace/tasks/00-gpt-task-protocol-v2.md | refs/remotes/origin/agent/MYOS2-LEAD-002 @ cc53830f3725 | ebb0e304cf48 / 3a38f239f4a8 | 10239/117/0/0 |
| GUIDE05 | agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md | refs/remotes/origin/agent/MYOS2-LEAD-002 @ cc53830f3725 | 4d22d565ab9e / 87611ad53e68 | 9294/108/0/0 |
| GUIDE06 | agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md | refs/remotes/origin/agent/MYOS2-LEAD-002 @ cc53830f3725 | a0156f00594d / 9fbdaf9a174b | 3542/41/0/0 |
| GUIDE07 | agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md | refs/remotes/origin/agent/MYOS2-LEAD-002 @ cc53830f3725 | 9a8b0d039cef / 3c4665950f27 | 3392/45/0/0 |
| GUIDE08 | agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md | refs/remotes/origin/agent/MYOS2-LEAD-002 @ cc53830f3725 | 2dd70d822b3b / a60f26834a71 | 6281/79/0/0 |
| GUIDE09 | agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md | refs/remotes/origin/agent/MYOS2-LEAD-002 @ cc53830f3725 | 3b92828411e5 / 4170527390d2 | 6476/68/0/0 |
| GUIDE10 | agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md | refs/remotes/origin/agent/MYOS2-LEAD-002 @ cc53830f3725 | ae8f04daa248 / e2f8e1ad062d | 4821/58/0/0 |
| GUIDE11 | agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md | refs/remotes/origin/agent/MYOS2-LEAD-002 @ cc53830f3725 | c84b0e04c524 / 256e51a561a5 | 5479/65/0/0 |
| GUIDE12 | agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md | refs/remotes/origin/agent/MYOS2-LEAD-002 @ cc53830f3725 | a66d24912f6f / 94610f2cbccc | 7060/68/0/0 |
| GUIDE13 | agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md | refs/remotes/origin/agent/MYOS2-LEAD-002 @ cc53830f3725 | 9ad1f8667620 / b48ecd092860 | 15159/140/0/0 |
| GUIDE14 | agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md | refs/remotes/origin/agent/MYOS2-LEAD-002 @ cc53830f3725 | 5f2b12f75534 / 078c013e797e | 4714/59/0/0 |
| GUIDE15 | agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md | refs/remotes/origin/agent/MYOS2-LEAD-002 @ cc53830f3725 | 56dddd4d796d / 15df133f06ce | 10466/67/0/0 |
| GUIDE16 | agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md | refs/remotes/origin/agent/MYOS2-LEAD-002 @ cc53830f3725 | 968a986742bb / 5663f6a293fe | 14981/122/0/0 |
| GUIDE17 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/06-independent-design/49-common-guidance-1.1-r10.359-release.md | Meta-Agent 冻结接收版 @ 016ab9422da4 | 5118bd5f0696 / 747381e11a89 | 3703/17/0/0 |
| GUIDE18 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/04-pack.md | Meta-Agent 冻结接收版 @ 590e4eb16508 | adf45318ba17 / d93ef66c34dc | 8179/35/0/0 |
| GUIDE19 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/05-distribution.md | Meta-Agent 冻结接收版 @ 590e4eb16508 | a2ba14792c3d / 2895ff5b585b | 4787/33/0/0 |
| GUIDE20 | current/behavior-guidance-entry.md | Meta-Agent 冻结接收版 @ b234c6c91a2e | 881fd8c1076e / b6f90a7ded46 | 5777/49/0/0 |
| GUIDE21 | agent-guidance/model-registry.md | Meta-Agent 冻结接收版 @ b234c6c91a2e | 0924de22a54d / d028276fd654 | 18054/94/0/0 |
| GUIDE22 | README.md | Mnemosyne 冻结接收版 @ 273f02080353 | 03e50b9c9723 / 6470d9888f7e | 9030/44/0/0 |
| GUIDE23 | commands/receive-mnemosyne-handoff.md | Mnemosyne 冻结接收版 @ 273f02080353 | 4db4a5ceaaff / 27c9c8ae49f3 | 5563/86/0/0 |
| GUIDE24 | current/human-approved-spec.md | Mnemosyne 冻结接收版 @ 273f02080353 | 058bdbbe3ccb / 6565dda20b88 | 26857/272/0/0 |
| GUIDE25 | notes/registries/project-research-display-name-registry-v0.1.md | Mnemosyne 冻结接收版 @ 273f02080353 | 725d789916fb / 44623fc0b5cd | 58846/595/0/0 |
| GUIDE26 | 07-review-kit.tar.gz!README.md | MA 共用 1.1-r10.359 归档分件 @ 590e4eb16508 | 674f0eddb672 / 2022395d8ee4 | 2607/19/0/0 |
| GUIDE27 | 07-review-kit.tar.gz!archive/agent-guidance/norm-candidates/README.md | MA 共用 1.1-r10.359 归档分件 @ 590e4eb16508 | bf1aa1bcdd26 / 8a04c2610fe0 | 7073/94/0/0 |
| GUIDE28 | 07-review-kit.tar.gz!FULL-RULES.md | MA 共用 1.1-r10.359 归档分件 @ 590e4eb16508 | f418cf329390 / c875594cc212 | 103946/572/0/0 |
| READ | 第231批作者 read-ledger.json | 本批本机实际字节 @ 344d6a1bb5d2 | ebc68c63339f / 344d6a1bb5d2 | 19448/699/0/0 |
| FIXED_READ | 第231批作者 fixed-reading.json | 本批本机实际字节 @ d8f9392c0281 | 795e1c31371a / d8f9392c0281 | 3819/107/0/0 |
| D230 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-entry-cursor-230/deferred-findings.yaml | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ a17d072bca0f | 459cf9b5ac2b / 46d728d0b888 | 1578730/402/0/0 |
| D229 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ktime-order-predicates-229/deferred-findings.yaml | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ bbab61ed8fc5 | fd3b4d568a2e / 5da6ab1ea563 | 1270950/397/0/0 |
| C300 | agent-workspace/lead/MYOS2-LEAD-002/300-kernel-fat-entry-cursor-contract.md | refs/remotes/origin/agent/MYOS2-LEAD-002 @ 4196f1a33f6c | 9c75ce530e8f / 90515d13c2a4 | 64950/516/0/0 |
| I230 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-ENTRY-CURSOR-230-review.md | refs/remotes/origin/agent/MYOS2-LEAD-002 @ cc53830f3725 | ae1648cc8ec9 / 14c1d321eb04 | 85928/677/0/0 |
| CONV | agent-workspace/conventions.md | refs/remotes/origin/master @ 265f8a5a04cd | ca21465d1319 / 78cf52c177ed | 6041/63/0/0 |
| PROTO | agent-workspace/tasks/00-gpt-task-protocol-v2.md | refs/remotes/origin/agent/MYOS2-LEAD-002 @ cc53830f3725 | ebb0e304cf48 / 3a38f239f4a8 | 10239/117/0/0 |
| RETRY | agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md | refs/remotes/origin/agent/MYOS2-LEAD-002 @ cc53830f3725 | 2dd70d822b3b / a60f26834a71 | 6281/79/0/0 |
| OWNER | X17 原处 231 至 235 批 Owner 原令.json | 本批本机实际字节 @ 77bca7c12242 | eb9f804c7c56 / 77bca7c12242 | 1820/44/0/0 |
| ASSIGN | 第231批作者实派 author.json | 本批本机实际字节 @ a329edf9a704 | cb8e81a1bba9 / a329edf9a704 | 659/17/0/0 |
| G00 | 第231批作者首次 G00 verified.json | 本批本机实际字节 @ 200c6bb9e1f9 | 84b0298a273f / 200c6bb9e1f9 | 5297/282/0/0 |
| C207 | agent-workspace/lead/MYOS2-LEAD-002/277-kernel-superblock-statfs-contract.md | refs/remotes/origin/agent/MYOS2-LEAD-002 @ 4196f1a33f6c | b83b372700b6 / 01d073fd97c1 | 44688/514/0/0 |
| C218 | agent-workspace/lead/MYOS2-LEAD-002/288-kernel-fat-mode-attrs-contract.md | refs/remotes/origin/agent/MYOS2-LEAD-002 @ 4196f1a33f6c | 8c69b05cae85 / b5bd3cffb820 | 47740/395/0/0 |
| I229 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-KTIME-ORDER-PREDICATES-229-review.md | refs/remotes/origin/agent/MYOS2-LEAD-002 @ 4196f1a33f6c | 814dd452b816 / bf3a63f294f9 | 96363/782/0/0 |
| AD229 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-KTIME-ORDER-PREDICATES-229-review.md | refs/remotes/origin/agent/MYOS2-LEAD-002 @ 4196f1a33f6c | 2258dbcbfac9 / 75a5be18c328 | 100194/868/0/0 |
| FIRST230 | U230-first-record.json | 本批本机实际字节 @ 54ec80368e08 | 4a91b94e7cb3 / 54ec80368e08 | 195407/7706/0/0 |
| OD174 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/deferred-findings.yaml | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ b1399c949365 | c81b9a45724b / 398b6196d06c | 3411/84/0/0 |
| OD175 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/deferred-findings.yaml | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 3221fd6694e9 | a66a6c581707 / 5ecce74e398f | 19412/562/0/0 |
| OD176 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/deferred-findings.yaml | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ bebc77514916 | 77c1375c5c4a / 28dcd06f772c | 16324/511/0/0 |
| OD177 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-integer-rounding-177/deferred-findings.yaml | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ b96fa017a84c | 49c4f06742a6 / f79eb0bea32a | 25375/901/0/0 |
| OD178 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bit-rotation-sign-extension-178/deferred-findings.yaml | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 44222d7c168a | c55110b0bba0 / e3422e41eb11 | 27938/952/0/0 |
| OD179 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/deferred-findings.yaml | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 6ffe327fdab7 | 0366cee79d7c / 1aa7483a310e | 27675/833/0/0 |
| OD180 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/deferred-findings.yaml | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 341c0ed276d6 | 441fb44a45b7 / f493b3e6e9e5 | 16136/568/0/0 |
| OD181 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-device-number-fields-181/deferred-findings.yaml | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ f604678d9ef1 | 3dc3a8a1770b / aa103613d1de | 31409/904/0/0 |
| OD182 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/deferred-findings.yaml | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 792c5000c8c5 | e4507e5d6c53 / cc9d65f15dd7 | 33042/821/0/0 |
| OD183 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/deferred-findings.yaml | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ e6afac9fce0a | e9a32ec83af6 / f90cf6343285 | 35447/783/0/0 |
| OD184 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/deferred-findings.yaml | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 2c5f2b3a0c4c | 54639bb4ce70 / ecb6348da76a | 47082/1135/0/0 |
| OD185 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/deferred-findings.yaml | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 3e453ef865ee | b0868cf01fcd / ac18921c7d91 | 62106/1921/0/0 |
| OD186 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/deferred-findings.yaml | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ a920ec4d1014 | 56094b21993c / f10fc78cfaee | 113657/3794/0/0 |
| OD187 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/deferred-findings.yaml | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ c7ec472fb901 | 9e1ff679245e / ccc0bdf06a36 | 43125/951/0/0 |
| OD188 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/deferred-findings.yaml | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 40460128d004 | a7234c53395b / 40c213b784e2 | 45338/955/0/0 |
| OD189 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/deferred-findings.yaml | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ e8a607809191 | cbf9e9cb4833 / 9a332a0f31e3 | 81932/2201/0/0 |
| OD190 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/deferred-findings.yaml | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 06c13a4e7176 | d96df92b3c61 / 4c0e6b702b99 | 82973/945/0/0 |
| OD191 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/deferred-findings.yaml | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ bca848e9ff22 | d4d815625f1d / e15fc8599a69 | 111371/1953/0/0 |
| OD192 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/deferred-findings.yaml | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 5d728b2a17cd | 58841c9fb573 / b01ced01cebc | 156313/3443/0/0 |
| OD193 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/deferred-findings.yaml | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 6d5a42f56122 | f88a0a4333ba / 63c4238d7a8d | 82024/266/0/0 |
| OD194 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/deferred-findings.yaml | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 1c334a46913b | f7244bcd63b3 / e1bf4828b866 | 72021/315/0/0 |
| OD195 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/deferred-findings.yaml | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 5609a30d6b6b | cf9118a9a75f / 920039973601 | 95214/233/0/0 |
| OD196 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/deferred-findings.yaml | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ c1f4a50dcee0 | 6a73a3eb70f8 / b2bebf2b1a83 | 68588/175/0/0 |
| OD197 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/deferred-findings.yaml | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ cc6afad68774 | 76c29ce79ada / 0a54c8e9ff91 | 132481/252/0/0 |
| OD198 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/deferred-findings.yaml | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ b726e21576be | 2e987252e037 / fea5f53d413e | 100922/418/0/0 |
| OD199 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-cache-settings-199/deferred-findings.yaml | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ e0e958f2f59d | 7ec8b1f35322 / 638b82133d74 | 148153/170/0/0 |
| OD200 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/deferred-findings.yaml | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 1e3cea1b4afd | beebd5fe6c80 / 6668aecdfb02 | 67022/166/0/0 |
| OD201 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-count-page-orders-201/deferred-findings.yaml | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 98129d5da5ed | 3275c3664b30 / 54578677248f | 55956/174/0/0 |
| OD202 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/deferred-findings.yaml | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 477102a8ac40 | 92c677039d6b / 2c80d3477f0d | 78317/149/0/0 |
| OD203 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/deferred-findings.yaml | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ a057d8d960e4 | c5be26050255 / 24636fd04f4a | 124323/152/0/0 |
| OD204 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/deferred-findings.yaml | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 37f4f7283f87 | 0c80e8b70623 / 0ac02c128bf1 | 121409/159/0/0 |
| OD205 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/deferred-findings.yaml | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 8a36a195b4bd | 5c86e7df9055 / 617f39ab4f3c | 198741/167/0/0 |
| OD206 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fs-type-registry-206/deferred-findings.yaml | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ f0a53e9be8cc | 82d096df3a93 / 18777c307309 | 405453/692/0/0 |
| OD207 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/deferred-findings.yaml | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ b95a7b943914 | 52d13a9cc2a1 / 1e38ed4e0226 | 588021/1328/0/0 |
| OD208 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/deferred-findings.yaml | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 00c3e397cfe8 | b57b7087955b / dda1739f0f24 | 364172/5850/0/0 |
| OD209 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/deferred-findings.yaml | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ c1aa06f3db5c | 688599f4a9fc / 8272de7c57d6 | 519924/1210/0/0 |
| OD210 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/deferred-findings.yaml | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 70ec23a6e021 | e92eca9bbbae / 88d0507a6ab3 | 834185/187/0/0 |
| OD211 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/deferred-findings.yaml | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 65bdd0f9361d | d9c39d4bd39f / 7614e8786fd1 | 919946/201/0/0 |
| OD212 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/deferred-findings.yaml | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 3c125777367a | 929aa725b8da / 94b0e5417ead | 789007/505/0/0 |
| OD213 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/deferred-findings.yaml | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ ec37b2660cd3 | 9353dd80a875 / f3fd0791c6dc | 586728/1976/0/0 |
| OD214 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/deferred-findings.yaml | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ ab5082b86f47 | 44c196272970 / 11a17f1313d4 | 922839/3213/0/0 |
| D215 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/deferred-findings.yaml | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ db74f81d30f9 | a7db623e07f0 / 57a495c5ff25 | 1721828/4930/0/0 |
| D216 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/deferred-findings.yaml | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ d4b4805b5cd6 | cbb2c3667c7d / 72272935a77f | 2152991/3771/0/0 |
| D217 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/deferred-findings.yaml | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ aac6ed240413 | 522770f17858 / c3314f23ade2 | 514834/127/0/0 |
| D218 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-mode-attrs-218/deferred-findings.yaml | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ de0a3519c60a | 34dcb3a025d1 / 97c844b52a87 | 392099/462/0/0 |
| D219 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/deferred-findings.yaml | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 10f03c00a907 | 299336a5d1dc / 5a34a8435425 | 230627/469/0/0 |
| D220 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/deferred-findings.yaml | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ b66fb134d84a | 43586e51f037 / 94222f59b7f4 | 172681/118/0/0 |
| D221 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/deferred-findings.yaml | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 9810123f7254 | 1e92fd7efea2 / d35909090da6 | 563231/303/0/0 |
| D222 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/deferred-findings.yaml | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ bff88e261b48 | 6162a2c185ce / 0bf61f3694bb | 866918/369/0/0 |
| D223 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/deferred-findings.yaml | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ f87b6085b1a0 | 62bc7bbd29f8 / 2ccea048c790 | 2582941/397/0/0 |
| D224 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/deferred-findings.yaml | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 1031eea0aeac | 03eb91bfa6d5 / 1610699ef7b1 | 1593474/417/0/0 |
| D225 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/deferred-findings.yaml | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ edd14796a535 | 44f958b07364 / b84050d1fb73 | 1186135/377/0/0 |
| D226 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/deferred-findings.yaml | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 24f58445072b | bd9fe22ce6c9 / 49286b5fe879 | 1721572/338/0/0 |
| FIRST226 | U226-first-record.json | 本批本机实际字节 @ f87e69af1a46 | 0b2f0e2d837e / f87e69af1a46 | 55719/2191/0/0 |
| D227 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/deferred-findings.yaml | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 4e2486c25b41 | aea4ec745128 / c9e509f884dc | 902952/381/0/0 |
| FIRST227 | U227-first-record.json | 本批本机实际字节 @ 8a17a3dbced3 | 34bbd2345f90 / 8a17a3dbced3 | 85384/3834/0/0 |
| D228 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-clocksource-conversion-span-228/deferred-findings.yaml | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 653a77340578 | 3dd9c3427c38 / f63fa756cd49 | 1100025/390/0/0 |
| FIRST228 | U228-first-record.json | 本批本机实际字节 @ 9619a6a2ee68 | 0fc9d70a8bc0 / 9619a6a2ee68 | 148559/6223/0/0 |
| FIRST229 | U229-first-record.json | 本批本机实际字节 @ 2ee86b6d5b7f | 586fbe7291e5 / 2ee86b6d5b7f | 1002448/46466/0/0 |
| AD216 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-LIST-RANGE-DEQUEUE-216-review.md | refs/remotes/origin/agent/MYOS2-LEAD-002 @ fb4ade2a42e6 | 5d0b2f18055f / 4a9b0044ed38 | 42797/477/0/0 |
| AD227 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-E820-MAP-LABELS-227-review.md | refs/remotes/origin/agent/MYOS2-LEAD-002 @ 9f45df56fa73 | be16a45c9bb1 / 523d7c2a97a5 | 116733/765/0/0 |
| C298 | agent-workspace/lead/MYOS2-LEAD-002/298-kernel-clocksource-conversion-span-contract.md | refs/remotes/origin/agent/MYOS2-LEAD-002 @ 9f45df56fa73 | 01c7ebe70da3 / b299d7fd79da | 91537/718/0/0 |
| AD217 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-HEADER-FIELDS-217-review.md | refs/remotes/origin/agent/MYOS2-LEAD-002 @ 9f65da6ac127 | 9121304edeb8 / da68b0cb4214 | 45670/470/0/0 |
| AD218 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-MODE-ATTRS-218-review.md | refs/remotes/origin/agent/MYOS2-LEAD-002 @ 4efb1ded810c | 436d056b89aa / b7edced5fecf | 46482/496/0/0 |
| AD219 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-UID-GID-PROJECTIONS-219-review.md | refs/remotes/origin/agent/MYOS2-LEAD-002 @ 4b8a76aaa23b | f2c41e3637b9 / a7a79ac7fb59 | 51617/432/0/0 |
| AD220 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-NICE-PRIORITY-SCALES-220-review.md | refs/remotes/origin/agent/MYOS2-LEAD-002 @ 0de5284423b3 | 64be0b268f72 / 8367dae23244 | 60123/557/0/0 |
| AD221 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221-review.md | refs/remotes/origin/agent/MYOS2-LEAD-002 @ 2fd93f4a9be7 | 263cbabaad1c / e645cd2bb246 | 80930/562/0/0 |
| AD222 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-FUNCTION-COORDINATES-222-review.md | refs/remotes/origin/agent/MYOS2-LEAD-002 @ d5076b113920 | be1000e11558 / 2d680b93b7bb | 125652/738/0/0 |
| AD223 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PENDING-SIGNAL-SELECTION-223-review.md | refs/remotes/origin/agent/MYOS2-LEAD-002 @ 030112e58c5a | 5e9a02bd6940 / 634155be48f0 | 139816/747/0/0 |
| AD224 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-FIRST-CLUSTER-FIELDS-224-review.md | refs/remotes/origin/agent/MYOS2-LEAD-002 @ f7e839029ad0 | 720915410e09 / a47587bce2f0 | 108295/790/0/0 |
| AD225 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-SIGNAL-MASK-WORD-EDITS-225-review.md | refs/remotes/origin/agent/MYOS2-LEAD-002 @ 189fa8eb9d48 | 5e72aa415134 / bd0f20c8d539 | 115277/763/0/0 |
| AD226 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226-review.md | refs/remotes/origin/agent/MYOS2-LEAD-002 @ f136ed264db4 | c1926bb0d6ab / eadfdf86a37e | 99768/772/0/0 |
| AD228 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228-review.md | refs/remotes/origin/agent/MYOS2-LEAD-002 @ 4ebd588472de | 06d5971f2012 / 72cf842b7267 | 120484/868/0/0 |
| STOP229 | 第229批作者 author-stop.json | 本批本机实际字节 @ dd4059f2a2ba | 15331da2c9ca / dd4059f2a2ba | 3468/145/0/0 |
| STOP230 | 第230批作者 author-stop.json | 本批本机实际字节 @ 36f1f568c7a7 | 808df20659ed / 36f1f568c7a7 | 3426/143/0/0 |
| A223 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/facts-and-boundaries.yaml | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ f87b6085b1a0 | 76dc2f7e2855 / 85ecc6e13877 | 644647/136/0/0 |
| A224 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/facts-and-boundaries.yaml | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 1031eea0aeac | b3039cec8ecd / c3a620e3bc2a | 324242/154/0/0 |
| A225 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/facts-and-boundaries.yaml | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ edd14796a535 | ac3ced3f9b49 / 471b56f40846 | 134553/125/0/0 |
| A226 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/facts-and-boundaries.yaml | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 24f58445072b | 14adb0316843 / 3cda48268d48 | 104327/153/0/0 |
| A227 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/facts-and-boundaries.yaml | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 4e2486c25b41 | e68da1ed93f2 / a62995a3141f | 68266/188/0/0 |
| A228 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-clocksource-conversion-span-228/facts-and-boundaries.yaml | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 653a77340578 | a5f1fdca3e7f / 55bf8f229af5 | 44315/152/0/0 |
| A229 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ktime-order-predicates-229/facts-and-boundaries.yaml | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ bbab61ed8fc5 | 57830d111610 / 5836e23da4f4 | 71789/199/0/0 |
| A230 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-entry-cursor-230/facts-and-boundaries.yaml | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ a17d072bca0f | ab639fdb29da / 5116dd453604 | 106386/233/0/0 |
| E230 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-entry-cursor-230/evidence.md | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ a17d072bca0f | b08bb40b6ae5 / 892caaec13fc | 83211/209/0/23 |
| B223 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/kernel-pending-signal-selection-paths.dot | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ f87b6085b1a0 | fefa87fcdca2 / cead844c6285 | 722678/162/0/0 |
| B224 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/kernel-fat-first-cluster-fields-paths.dot | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 1031eea0aeac | 467724c2489a / f6c63a606845 | 370092/175/0/0 |
| B225 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/kernel-signal-mask-word-edits-paths.dot | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ edd14796a535 | 79116dac9f26 / 9fbe032af91e | 150560/136/0/0 |
| B226 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/kernel-workqueue-idle-threshold-paths.dot | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 24f58445072b | 0da279ca48d8 / ca428e74eb9e | 117563/162/0/0 |
| B227 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/kernel-e820-map-labels-paths.dot | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 4e2486c25b41 | c366129cf989 / 92b930a12679 | 76069/187/0/0 |
| B228 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-clocksource-conversion-span-228/kernel-clocksource-conversion-span-paths.dot | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 653a77340578 | 40adea97009d / 0b7ed8795478 | 48981/142/0/0 |
| B229 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ktime-order-predicates-229/kernel-ktime-order-predicates-paths.dot | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ bbab61ed8fc5 | 5c028e70db94 / 0d505ae747d8 | 80811/209/0/0 |
| B230 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-entry-cursor-230/kernel-fat-entry-cursor-paths.dot | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ a17d072bca0f | 80668f1f5ce2 / 4975253fcf45 | 119274/221/0/0 |
| FIRST231 | U231-first-record.json | 本批本机实际字节 @ cb5b99874aa4 | d812ad0e85cb / cb5b99874aa4 | 149097/6004/0/0 |
| M230 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-entry-cursor-230/MANIFEST.md | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ a17d072bca0f | f089bb25243f / f4ea22ca3f00 | 72507/77/0/0 |
| T230 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-entry-cursor-230/kernel-fat-entry-cursor.md | refs/remotes/origin/claude/dazzling-cori-q0dnyt @ a17d072bca0f | 907e8d2122cf / 137c5ca215b5 | 40028/109/0/0 |

本席 P13 取签署前原生 token_count，序号 566，UTC 2026-12-26T01:34:01.944Z，原生事件短摘要 54d72ba67409。累计输入 10836322（含缓存 10422588），输出 40334（含推理 5364），总计 10876656。至该事件单次输入峰值 244812，所报窗口 258400。
第 231 批结论限定为固定源码和给定稳定输入。编译、链接、Graphviz、VM、实机与实际 I/O 的运行以及完整本地 P9 均为 NOT_RUN。远端发表与本席后续采纳由 MYOS2-A-X17 负责。

独审签署　MYOS2-LEAD-002-CODEX-REVIEW-231　01a2afef-fc1d-7303-889c-5a2e5740414a　gpt-6.2-astra / max　UNATTESTED　2026-12-26T09:34:04.655+08:00（上海）。
