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
- agent-workspace/lead/MYOS2-LEAD-002/296-kernel-workqueue-idle-threshold-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/kernel-workqueue-idle-threshold.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/kernel-workqueue-idle-threshold-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/evidence.md
open_questions:
- R226-01 须在后继新增的 M、T 两个补正入口，分别从 M226 L63、T226 L121 重开 FIRST226 原笔，将全文与 L2–22 的字节数、摘要和用途分列。两处须由另一具名独审从相应消费件复切后签闭。
- R226-02 须在后继 D 的历史签署索引补正 D226 L49。分别复开 D225 L377 的 /author_signature 七键对象与 /author_signature/signed_at
  字符串，核类型、值、物理行和各自摘要。由另一具名独审从新增索引实际解引用后签闭。
- 76 项技术待证保留首次原门。U226-01 的指定构建和同一稳定有效池三次有序查询的非敏感原证，待 Owner 另授并由另一具名实例核回。
followup_id: CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226
role_instances:
  coordinator:
    task_id: 01a291e4-a608-7b33-b178-45ff34624829
    canonical: MYOS2-A-X17
    client_model: gpt-6.3-astra
    client_effort: ultra
    backend_attestation: UNATTESTED
  author:
    task_id: 01a293fc-6e9b-7443-966d-da8e495a920c
    canonical: MYOS2-LEAD-002-CODEX-EXEC-86
    client_model: gpt-6.2-sol
    client_effort: max
    backend_attestation: UNATTESTED
  review:
    task_id: 01a29411-bec4-7130-8899-755562716f67
    canonical: MYOS2-LEAD-002-CODEX-REVIEW-226
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
  design:
    task_id: 01a29421-a97d-7941-b2fa-9731eb3b38a4
    canonical: MYOS2-LEAD-002-CODEX-DESIGN-227
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
author: MYOS2-LEAD-002-CODEX-EXEC-86
independent_review_by: MYOS2-LEAD-002-CODEX-REVIEW-226
successor_design_by: MYOS2-LEAD-002-CODEX-DESIGN-227
published_by: MYOS2-A-X17
reviewed_exec_short12: 24f58445072b
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
author_P6: 7/7/0
independent_recheck_P6: 7/7/0
independent_report_sha256_short12: d5b0b7eaff65
designed_contract_sha256_short12: 522a15ae87c9
D00:
- R226-01
- R226-02
closed_items:
- R225-01
actual_exec_G04: PASS
lead_G04_at_publication: PENDING_POST_PUBLICATION
full_local_P9: NOT_RUN
---

# 第226批独立技术裁定与主线采纳

第 226 批工作队列的三个查询通过有界源码复算。两图各 90/54/36/54，每图三样 30/19/11/19，63 次读、0 次输入写，七个短引全部核同。签闭 R225-01 和 D00-225。正式文档退回 R226-01、R226-02，分别涉及两处首登行窗摘要和一处历史签名精确键。审后文档已闭 115、开放 2、技术待证 76，共 193 项。

本席具名原件供 MYOS2-A-X17 核验采纳。

MYOS2-LEAD-002-CODEX-EXEC-86 已完成本人 G04 并 STOP_WRITING。[唯一作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7889335791)

技术裁定原文由 MYOS2-LEAD-002-CODEX-REVIEW-226 提交。MYOS2-A-X17 核验版本、署名及范围后采纳。MYOS2-LEAD-002-CODEX-DESIGN-227 提交[后继合同](../297-kernel-e820-map-labels-contract.md)。

以下为独审原件，SHA-256 短12 为 `d5b0b7eaff65`。

---
task_id: "MYOS2-LEAD-002-CORE-CHECK-01"
track_id: "MYOS2-LEAD-002"
followup_id: "CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226"
batch: 226
record_type: "signed_independent_review"
evidence_class: "固定源码、实际发表对象、有效池快照、首次原笔与历史签署原行"
produced_by: "gpt-6.2-astra"
reviewed_by: "MYOS2-LEAD-002-CODEX-REVIEW-226"
reviewer_task_id: "01a29411-bec4-7130-8899-755562716f67"
client_model: "gpt-6.2-astra"
client_reasoning_effort: "max"
model_per_owner: "gpt-6.2-astra / max"
backend_attestation: "UNATTESTED"
subscription: "existing_only"
date: "2026-12-20T23:44:52.419+08:00"
date_timezone: "Asia/Shanghai"
base_snapshot: "refs/remotes/origin/time @ a039d9803ade"
reviewed_exec: "24f58445072b"
exec_parent: "edd14796a535"
released_lead: "189fa8eb9d48"
phase: 2
status: "final"
technical_acceptance: "PASS_BOUNDED_SOURCE_MODEL"
formal_acceptance: "RETURN_DOCUMENTATION"
D00: ["R226-01","R226-02"]
closed_items: ["R225-01"]
author_P6: "7/7/0"
recheck_P6: "7/7/0"
P1: 0
full_local_P9: "NOT_RUN"
project_runtime: "NOT_RUN"
open_questions: ["R226-01 须在后继新增的 M、T 两个补正入口，分别从 M226 L63、T226 L121 重开 FIRST226 原笔，将全文与 L2–22 的字节数、摘要和用途分列。两处须由另一具名独审从相应消费件复切后签闭。","R226-02 须在后继 D 的历史签署索引补正 D226 L49。分别复开 D225 L377 的 /author_signature 七键对象与 /author_signature/signed_at 字符串，核类型、值、物理行和各自摘要。由另一具名独审从新增索引实际解引用后签闭。","76 项技术待证保留首次原门。U226-01 的指定构建和同一稳定有效池三次有序查询的非敏感原证，待 Owner 另授并由另一具名实例核回。"]
inputs_read: ["agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/MANIFEST.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/kernel-workqueue-idle-threshold.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/kernel-workqueue-idle-threshold-paths.dot","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/evidence.md","第226批 G00 lead 的 API 完整树原件","第226批 G00 exec 的 API 完整树原件","第226批 G00 time 的 API 完整树原件","第226批 G00 master 的 API 完整树原件","本人第226批首次 G00 原始只读预检回执","第226批本席原生派单绑定","第226批恢复授权绑定原件","agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-20-signal-mask-word-edits225-reviewed-workqueue-idle-threshold226.md","agent-workspace/lead/MYOS2-LEAD-002/296-kernel-workqueue-idle-threshold-contract.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-SIGNAL-MASK-WORD-EDITS-225-review.md","agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md","agent-workspace/README.md","agent-workspace/conventions.md","agent-workspace/tasks/00-gpt-task-protocol-v2.md","agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md","agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md","agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md","agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md","agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md","agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md","agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md","agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md","agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md","agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md","agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md","agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md","reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/06-independent-design/49-common-guidance-1.1-r10.359-release.md","reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/04-pack.md","reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/05-distribution.md","current/behavior-guidance-entry.md","agent-guidance/model-registry.md","README.md","commands/receive-mnemosyne-handoff.md","current/human-approved-spec.md","notes/registries/project-research-display-name-registry-v0.1.md","reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/07-review-kit.tar.gz 内件 README.md","reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/07-review-kit.tar.gz 内件 archive/agent-guidance/norm-candidates/README.md","reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/07-review-kit.tar.gz 内件 FULL-RULES.md","mykernel/scripts/options_flags.cmake","mykernel/debug/panic.c","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/MANIFEST.md","agent-workspace/lead/MYOS2-LEAD-002/295-kernel-signal-mask-word-edits-contract.md","MyOS2:225:U225-01 作者独立首登原笔","mykernel/kactive/workqueue/workqueue.h","mykernel/lib/list/double_list.h","MyOS2:226:U226-01 本席独立首登原笔","mykernel/kactive/workqueue/workqueue_types.h","mykernel/include/linux/kernel/types.h","mykernel/kactive/workqueue/workqueue_const.h","mykernel/lib/list/double_list_types.h","mykernel/lib/lib_type_declaration.h","mykernel/kactive/kactive_type_declaration.h","mykernel/include/linux/kernel/asm-generic/rwonce.h","mykernel/include/linux/compiler/compiler_types.h","mykernel/include/linux/compiler/compiler.h","mykernel/include/linux/compiler/myos_debug_option.h","mykernel/kactive/workqueue/workqueue.c","mykernel/lib/list/double_list.c","agent-workspace/lead/MYOS2-LEAD-002/125-user-workqueue-work-lifecycle-contract.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-workqueue-work-lifecycle-88/workqueue-work-lifecycle.md","agent-workspace/lead/MYOS2-LEAD-002/126-user-workqueue-pool-bootstrap-contract.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-workqueue-pool-bootstrap-89/workqueue-pool-bootstrap.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/kernel-signal-mask-word-edits.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-integer-rounding-177/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bit-rotation-sign-extension-178/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-device-number-fields-181/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-cache-settings-199/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-count-page-orders-201/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fs-type-registry-206/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-mode-attrs-218/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/deferred-findings.yaml","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-LIST-RANGE-DEQUEUE-216-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-HEADER-FIELDS-217-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-MODE-ATTRS-218-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-UID-GID-PROJECTIONS-219-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-NICE-PRIORITY-SCALES-220-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-FUNCTION-COORDINATES-222-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PENDING-SIGNAL-SELECTION-223-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-FIRST-CLUSTER-FIELDS-224-review.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/kernel-pending-signal-selection-paths.dot","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/kernel-fat-first-cluster-fields-paths.dot","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/kernel-signal-mask-word-edits-paths.dot","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/kernel-fat-first-cluster-fields.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/evidence.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/evidence.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/evidence.md","第225批作者发表终检原笔","第225批作者停笔原笔","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-USER-WORKQUEUE-WORK-LIFECYCLE-88-review.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-workqueue-pool-bootstrap-89/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-workqueue-pool-bootstrap-89/evidence.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-workqueue-pool-bootstrap-89/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-workqueue-pool-bootstrap-89/workqueue-pool-bootstrap-paths.dot","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-workqueue-work-lifecycle-88/evidence.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-workqueue-work-lifecycle-88/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-workqueue-work-lifecycle-88/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-workqueue-work-lifecycle-88/workqueue-work-lifecycle-paths.dot","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-USER-WORKQUEUE-POOL-BOOTSTRAP-89-review.md","第225批具名独审原件 I225"]
source_range_basis: "下文物理行含两端。行窗及全文 SHA-256 各取原字节含实有行尾前十二位，类型值摘要另标明编码。原生事件序号零起。"
---

# 第 226 批具名独审 · 工作队列空闲线程阈值

第 226 批工作队列的三个查询通过有界源码复算。两图各 90/54/36/54，每图三样 30/19/11/19，63 次读、0 次输入写，七个短引全部核同。签闭 R225-01 和 D00-225。正式文档退回 R226-01、R226-02，分别涉及两处首登行窗摘要和一处历史签名精确键。审后文档已闭 115、开放 2、技术待证 76，共 193 项。

## 实派、停笔与审阅对象

Owner 在 MYOS2-A-X17 用户轮 01a29243-74e3-7e83-8d01-99d330fcbf12 授权 221–230，五批一次封账。已绑定后决轮 01a292e0-9c08-7712-8a1e-d523b46a25ff 涉及命名。工作令第 31 条以现有订阅办理。X17 为唯一协调及发表人，实例 01a291e4-a608-7b33-b178-45ff34624829，可见 gpt-6.3-astra / ultra。作者 MYOS2-LEAD-002-CODEX-EXEC-86 的实例 01a293fc-6e9b-7443-966d-da8e495a920c，可见 gpt-6.2-sol / max。本席 MYOS2-LEAD-002-CODEX-REVIEW-226 的实例 01a29411-bec4-7130-8899-755562716f67，可见 gpt-6.2-astra / max。三席后台认证均记 UNATTESTED。

第 226 批成果的固定 exec 为 24f58445072b，唯一父为 edd14796a535。固定发行 lead 为 189fa8eb9d48，time 为 a039d9803ade，当前 master 为 265f8a5a04cd，历史 master 为 e8e60cd19540。前四支完整 ref 依次对应 refs/remotes/origin/claude/dazzling-cori-q0dnyt、refs/remotes/origin/agent/MYOS2-LEAD-002、refs/remotes/origin/time、refs/remotes/origin/master。按提交和完整树重比，exec 原有 2680 个非树项的路径、模式、类型和对象一致，新增六件后为 2686。lead、time、当前 master 分别有 2067、1107、1256 项。

独立检查首次 G00 及两份发表后回读原件。PR16 为 Open/Ready，正文 65532 个 UTF-16 单元，指纹 3c8e3dd980873053。PR17 为 Open/Draft，正文 65507 单元，指纹 e242a2cbaab799f2。两 PR 正文、讨论的身份、内容、创建和更新时间及分页均已回到原件。

| 上海时点与动作 | PR16 顶评／行评／评审 | PR17 顶评／行评／评审 | 正项唯一／负项零中 | 直取评论 |
| --- | --- | --- | --- | --- |
| 作者首次 G00 2026-12-20T23:07:57+08:00 | 63/0 · 0 · 1/0 | 100/100/100/100/53/0 · 0 · 30/0 | 694/1653 | 178 |
| X17 实发 G04 2026-12-20T23:26:52+08:00 | 63/0 · 0 · 1/0 | 100/100/100/100/54/0 · 0 · 30/0 | 695/1652 | 179 |
| 作者另次 G04 2026-12-20T23:27:47+08:00 | 63/0 · 0 · 1/0 | 100/100/100/100/54/0 · 0 · 30/0 | 695/1652 | 179 |

作者首次 G00 时结果前缀为空、发表锁空闲。发表后两个时点的活动 Contents、固定 Contents、API Blob 和 Git 对象均与作者六份冻结字节相等。D 的两种 Contents 返回 encoding=none，各自重取了原始内容。作者在 23:28:18.573（上海）留 READY_FOR_MAINLINE_REVIEW / STOP_WRITING，独立回读原笔短 SHA 为 5dc08c45b464。作者及 X17 各自的实际 G04 已完成，作者停笔时主线采纳为 PENDING。实发唯一回执见[第 226 批交付评论](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7889335791)。

实发六件相对路径的共同前缀为 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/。下表逐件核对签署原键 /author_signature/signed_at，自检以原件的物理行计。

| 件 | 文件 | B/LF/CR/TAB | Blob / 文件 SHA | 作者签时 | 签行 | 签行 SHA |
| --- | --- | --- | --- | --- | --- | --- |
| M | MANIFEST.md | 103446/141/0/0 | e81fcf6a6104 / df7324c082ff | 2026-12-20T23:22:37.374+08:00 | 43 | 55e12e12a69e |
| T | kernel-workqueue-idle-threshold.md | 66084/121/0/0 | c72b6f323563 / 74797504164c | 2026-12-20T23:19:53.323+08:00 | 32 | fe9d5d751ed9 |
| A | facts-and-boundaries.yaml | 104327/153/0/0 | 14adb0316843 / 3cda48268d48 | 2026-12-20T23:12:51.440+08:00 | 32 | c4b0b8457316 |
| B | kernel-workqueue-idle-threshold-paths.dot | 117563/162/0/0 | 0da279ca48d8 / ca428e74eb9e | 2026-12-20T23:12:51.462+08:00 | 32 | 90c7c8a5aa22 |
| D | deferred-findings.yaml | 1721572/338/0/0 | bd9fe22ce6c9 / 49286b5fe879 | 2026-12-20T23:19:03.036+08:00 | 338 | 82c4eac56fc1 |
| E | evidence.md | 213567/331/0/62 | d0056e16f20f / 2f5d6a474499 | 2026-12-20T23:21:31.851+08:00 | 36 | f1e3cdf67b89 |

六件合计 2326559 B。依次复开 A、B、FIRST226、D、T、E、M 的签时及内容。FIRST226 的首登时刻为 2026-12-20T23:13:14.678+08:00，含六份先冻图的取数依据。

## 固定源码、口径与既有工作

九案各用同一有效池完成三次独立只读查询。合同给定 x86_64 LP64、8 位字节、32 位 int 和 uint、64 位 ulong，且所有中间值可表示。W L76–80 载明调用方持有池锁的策略前提。模型要求两个表头的 count 与各自的有效链一致，且三次查询间各输入稳定。

F 是 flags，按 int 枚举值 2 掩码，因 F 为 uint，按位与的值为 unsigned 0 或 2，再赋给 _Bool 得 0 或 1。J、Q 是两张表的 ulong count。J 加上提升后的管理布尔时转为 unsigned long，给定范围内回存 int I 精确。T、R、忙人数 B 及比例表达式用 int。W L101、124、126、127 的读为普通读。L L630–631 对表头 count 使用 READ_ONCE。L L430–431 的链节点 next 是另一项接口。RW L35–38、44–52 给出该宏的访问宽度约束及默认实现。源码与行窗如下。

| 件／固定提交 | 相对路径 | Blob / 文件 SHA | 物理原窗与含尾 SHA |
| --- | --- | --- | --- |
| W / a039d9803ade | mykernel/kactive/workqueue/workqueue.h | b158bd50c8f7 / a41665215c54 | L4–8 2fa3bb74735b，L10–31 96d7d533b8bd，L55–57 fba77c508ac4，L76–80 7035a2fea978，L90–95 11e71ad0ac3e，L98–102 803a2f2d996e，L105–110 d678b096c1d6，L113–118 22c1e2284007，L121–131 50964425626c，L216–220 43267b28ee71 |
| C / a039d9803ade | mykernel/kactive/workqueue/workqueue_const.h | 6033f8865352 / 400dc5eef0bc | L29–32 e03fca144e40，L53–60 79ccc5293ba0 |
| PT / a039d9803ade | mykernel/kactive/workqueue/workqueue_types.h | e4fe4b9648f8 / 04e0d066155a | L178–184 e09aefdc118d，L188–202 599d398b674e |
| LT / a039d9803ade | mykernel/lib/list/double_list_types.h | 2ef93df3fe63 / d457017a2713 | L8–16 b2fbe231f21b |
| L / a039d9803ade | mykernel/lib/list/double_list.h | 6e3e1aa8e724 / b6922e81da76 | L5–9 d50dac3d0737，L22 24c79ab57d31，L105–106 9cfefd4f35b6，L138 f4188c94f278，L428–432 d37a0c71ca14，L628–632 92411cae2091 |
| TY / a039d9803ade | mykernel/include/linux/kernel/types.h | ef531baa8317 / 455ddf978d1c | L46 476d2340cfe1，L104–106 6064d7d8a815 |
| RW / a039d9803ade | mykernel/include/linux/kernel/asm-generic/rwonce.h | 43007188d892 / 91796959785e | L35–38 ba595cc96335，L44–52 a94164cd57c7 |
| CTYPE / a039d9803ade | mykernel/include/linux/compiler/compiler_types.h | 77c23bdeda76 / 23be454660b2 | L348–361 1140966f86cd |
| COMPILER / a039d9803ade | mykernel/include/linux/compiler/compiler.h | 776d8cf51de2 / 57b5a2318dcb | L246 e65428b6b033 |
| LIST_ALIAS / a039d9803ade | mykernel/lib/lib_type_declaration.h | 6b606cc3a7d2 / 16e6f0a09860 | L10–11 6230e9f31e1a |
| KA_ALIAS / a039d9803ade | mykernel/kactive/kactive_type_declaration.h | 973377edbbc2 / 272f20178f5a | L25–26 e9b58bd55a05 |
| WC / a039d9803ade | mykernel/kactive/workqueue/workqueue.c | a8802f845f83 / 90e24bf47964 | L1–2 9da33b5e6eb5，L259–266 ffe514426815，L331–345 0d7c758c25a3，L354–355 42452bbbac99，L379–395 c1be672e7bf6，L603–611 c0bb6c30c6a8，L627–634 5fb0a0aed85b |
| LC / a039d9803ade | mykernel/lib/list/double_list.c | 3b9ab682a5e3 / 555e8cba7a55 | L1–2 555e8cba7a55 |
| DBG / a039d9803ade | mykernel/include/linux/compiler/myos_debug_option.h | bae21b81b371 / e2ec4a998830 | L6–16 517fd4c67f91 |
| FLAGS / a039d9803ade | mykernel/scripts/options_flags.cmake | 6019436417ad / 67d64e8ae02f | L39–42 9649524c7a3f，L58–62 58dd16def78f |
| PANIC / a039d9803ade | mykernel/debug/panic.c | 2e9d5b195559 / 08104a5fa836 | L79 fbc05cdd7f27 |
| C88 / f7e839029ad0 | agent-workspace/lead/MYOS2-LEAD-002/125-user-workqueue-work-lifecycle-contract.md | 47351affcf3b / 54241e44d472 | L51 486f9de355f3，L86 48a90186d405 |
| C89 / f7e839029ad0 | agent-workspace/lead/MYOS2-LEAD-002/126-user-workqueue-pool-bootstrap-contract.md | c32e96ef205b / b3c266c8495a | L50 154c50c339c7 |
| T88 / edd14796a535 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-workqueue-work-lifecycle-88/workqueue-work-lifecycle.md | e052218e2934 / a97532d3beda | L37 9516a801f37d，L45 165de343b0aa |
| T89 / edd14796a535 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-workqueue-pool-bootstrap-89/workqueue-pool-bootstrap.md | 7d1d70cfe86c / c7bd53dc92ca | L62 91971b03a605，L66 ee57e28d8022，L203–204 7643eaedb282 |

W L10–31 和 L L105–106 给声明，定义受 W L57 及 L L138 决定。DEBUG 未定义时取 static inline，条件表达式里的未定义 DEBUG 取 0。定义为 0 时声明开启、前缀为空、!(DEBUG) 成立。定义非零时是否有定义体分别取决于 WORKQUEUE_DEFINATION、LIST_DEFINATION 等各自实际门。两个 .c 翻译单元的 L1–2 提供相应宏。FLAGS 只说明可见构建候选。WC 的 maybe_create_worker 和 worker 循环有实际创建及继续查询，管理位由 manage_workers 修改。固定 mykernel 树内 too_many_workers 的整词命中为 W L31 声明、L123 定义、L219 注释。L217 的入链语句有效，L219–220 的定时器消费为注释。线程回收可达性留在独立证据门。

88 已覆盖排队、唤醒和三个既有工作策略，89 已覆盖管理、创建及初始化。本题使用保留两人、四倍忙闲比例、管理位与空闲链两个口径。旧分析目录按区分大小写整词独立检索，表内每格为含词文件数／物理行数。

| 整词 | lead f7e839029ad0 | exec edd14796a535 |
| --- | --- | --- |
| too_many_workers | 0/0 | 0/0 |
| MAX_IDLE_WORKERS_RATIO | 0/0 | 0/0 |
| POOL_MANAGER_ACTIVE | 1/1 | 6/14 |
| need_to_create_worker | 1/3 | 4/15 |
| need_more_worker | 3/5 | 9/32 |
| may_start_working | 3/4 | 7/17 |
| keep_working | 1/1 | 4/13 |


| 分支 | FLAGS 物理行 / SHA | PANIC 物理行 / SHA | 两个 Blob |
| --- | --- | --- | --- |
| a039d9803ade | FLAGS L41 cbbe2a0a6613 | PANIC L79 fbc05cdd7f27 | 6019436417ad / 2e9d5b195559 |
| 265f8a5a04cd | DIRECT_FLAGS L41 cbbe2a0a6613 | DIRECT_PANIC L79 fbc05cdd7f27 | 6019436417ad / 2e9d5b195559 |
| e8e60cd19540 | OLD_FLAGS L40 c507a180ec1d | OLD_PANIC L79 274d8814828a | 69f129d529fe / a66882bf491d |


## 两路复算与冻结图

A 路据 W 的 C 表达式先求 I=J+bool(F&2) 及 B=T−I。仅在 I>2 时求 4(I−2)≥B。创建查询先取 Q，非空才取 R，需求成立才另取 J。继续查询重复取 Q，非空才取 R 并比较 R≤1。B 路先把 T 人分为空闲链 J 人、管理者 0 或 1 人及其余人，扣留两名空闲人员后，每名额外空闲对应四名忙者。可判比例成立的最小整数 I 为 max(3,⌈(T+8)/5⌉)。再按工作表空否及 R 的 0、1、至少 2 三个区间独立算创建与继续。三次调用的次序来自 C296 L118，E6 与 E10 另列这一出处。

| 案 | Q/R/J/T/F | 掩码及管理布尔 | I/B | C 实算乘积／比例比较 | B 路最小 I | 过多／创建／继续 | 字段读 | 候选／实取／零取／取次 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| P01 | 0/0/0/1/0 | 0 / 0 | 0/1 | 短路 | 3 | 0/0/0 | 5 | 10/5/5/5 |
| P02 | 2/0/0/3/0 | 0 / 0 | 0/3 | 短路 | 3 | 0/1/1 | 8 | 10/6/4/6 |
| P03 | 2/0/2/7/0 | 0 / 0 | 2/5 | 短路 | 3 | 0/0/1 | 8 | 10/6/4/6 |
| P04 | 2/0/2/7/2 | 2 / 1 | 3/4 | 4 / 1 | 3 | 1/0/1 | 8 | 10/7/3/7 |
| P05 | 2/1/3/8/0 | 0 / 0 | 3/5 | 4 / 0 | 4 | 0/0/1 | 7 | 10/6/4/6 |
| P06 | 2/1/3/7/0 | 0 / 0 | 3/4 | 4 / 1 | 3 | 1/0/1 | 7 | 10/6/4/6 |
| P07 | 2/2/3/6/0 | 0 / 0 | 3/3 | 4 / 1 | 3 | 1/0/0 | 7 | 10/6/4/6 |
| P08 | 2/0/0/3/2 | 2 / 1 | 1/2 | 短路 | 3 | 0/1/1 | 8 | 10/6/4/6 |
| P09 | 0/0/4/12/0 | 0 / 0 | 4/8 | 8 / 1 | 4 | 1/0/0 | 5 | 10/6/4/6 |

P03→P04 仅改变管理位，I 从 2 变为 3，4=4 取真。P02→P08 的管理位只使 I 从 0 变为 1，J=0，两案均需创建。P05 的 4<5，P06 的 4=4，P07 的 4>3 且 R=2 令继续为假。P09 即使 Q=0，第一问仍在 8=8 取真，后两问各自跳过 R。创建为真要求 J=0，于是 I 最多为 1，与过多所需的 I>2 不相容。九案共读 flags 9、idle_list.count 13、nr_workers 9、worklist.count 18、nr_running 14 次。按访问模式为普通 45、READ_ONCE 18、语义输入写 0。

A 逐物理 YAML 属性重开，B 从非 strict digraph 的箭头及九个分立属性解码。E4、E5 共端点，分别消费同一比较的真和假。每个候选的条件、端点、可能源、实际执行源、输入与实值、读模式及物理行、空取原因、写列表和返回选择均与本席模型比对。零取格的实际值及实际源为空，实际读写为空。取 E3 时用一次算术比较，后继的 E4/E5 只选择该值。E9 消费已取得的 J 非空值。

| 边 | 尾 → 首 | 实际条件／源 | B 箭头行与 SHA | A 四数 | B 四数 |
| --- | --- | --- | --- | --- | --- |
| E1 | snapshot → idle | 每案取 F/J/T，W L124–127 | L52 bc4524462c4d | 9/9/0/9 | 9/9/0/9 |
| E2 | idle → surplus_done | I≤2，W L129 | L63 149b80dbf064 | 9/4/5/4 | 9/4/5/4 |
| E3 | idle → ratio | I>2，W L129–130 | L74 a040475e9d97 | 9/5/4/5 | 9/5/4/5 |
| E4 | ratio → surplus_done | 已求的比例比较真，W L129–130 | L85 2a1129ab2b55 | 9/4/5/4 | 9/4/5/4 |
| E5 | ratio → surplus_done | 已求的比例比较假，W L129–130 | L96 7b57b02a7a07 | 9/1/8/1 | 9/1/8/1 |
| E6 | surplus_done → demand | 第二问开始，W L116、93–94 及 L L630–631 | L107 75569a771c23 | 9/9/0/9 | 9/9/0/9 |
| E7 | demand → create_done | 需求假，W L116 短路 | L118 9a2a2e584d2f | 9/5/4/5 | 9/5/4/5 |
| E8 | demand → availability | 需求真，W L117、100–101 | L129 2bbbb603b8f8 | 9/4/5/4 | 9/4/5/4 |
| E9 | availability → create_done | 对已求的可开工值取反，W L116–117 | L140 77b0cdbc88ba | 9/4/5/4 | 9/4/5/4 |
| E10 | create_done → observed | 第三问开始，W L108–109 及 L L630–631 | L151 60b0d9076baa | 9/9/0/9 | 9/9/0/9 |

以下六份分别重开图夹具和十个专属属性，并与 D226 L331–336、FIRST226 冻结来源及 E226 的实际样本表逐格核同。B 的每个属性还与上表同边箭头核同。各图三案都覆盖全部十种边的至少一次实取。

| 图／案 | 夹具行与 SHA | E1–E10 属性行与含尾 SHA | 四数 | 样本 D / E |
| --- | --- | --- | --- | --- |
| A P02 | L35 9a472474e9b5 | 66 51f614b118d7，67 7f0aa1a088e8，68 1f6d1082413a，69 a1da727c790f，70 8525a2b25534，71 4389e4ad9818，72 7939b7644029，73 137ef0efa855，74 d414e1b7f19c，75 287d72cf8ea0 | 10/6/4/6 | 331 / 121–136 |
| A P04 | L37 f308ac8ea88d | 88 7aeba70ea4dc，89 2f3acbb0c684，90 28cd325c2077，91 7fc2b01a3bb1，92 a958a0e2d4fd，93 4389e4ad9818，94 7939b7644029，95 b44da2b183ee，96 10fd7cc870ff，97 287d72cf8ea0 | 10/7/3/7 | 332 / 138–153 |
| A P05 | L38 c03d7d6e9602 | 99 a514601a2638，100 2f3acbb0c684，101 56c4b896fd87，102 ec8b92d82239，103 e89179fa5d02，104 e7a5e38007b4，105 026ca51add2d，106 69cd7e83cca8，107 31f3d07c70f6，108 e7267b0d56e2 | 10/6/4/6 | 333 / 155–170 |
| B P02 | L44 1d040cfbacc9 | 54 29f1e2a84891，65 58ba3994d13b，76 f08e44efa238，87 9adbbd41e4b0，98 cf004779af44，109 bd5002787a87，120 1964909be047，131 2e73aca9b049，142 3c2ca75d3b3d，153 e531f1b4351a | 10/6/4/6 | 334 / 172–187 |
| B P04 | L46 75aae8ec7365 | 56 aa0ced09efde，67 755fa0a8da8e，78 fa80095d81de，89 a02c578d55d0，100 68fc2ece65c1，111 4f36673040f5，122 055e3e0c379e，133 b06fbd6d0ac2，144 e2a69c581ec5，155 b48e91406fd5 | 10/7/3/7 | 335 / 189–204 |
| B P05 | L47 eb3560909d08 | 57 627e0f3c80f9，68 62f9a1f04fc5，79 f95cb7410ddf，90 e9c182b3d42c，101 b50036c35e36，112 b84fdb10cb59，123 3d7452dfade8，134 8402dcc850b3，145 b52fec75152e，156 bbf3f46d61bd | 10/6/4/6 | 336 / 206–221 |

A L153 与 B L33 的按例、按边、全图及三样聚合，经原格重新加总。两个全图均 90/54/36/54，三个样例各图 30/19/11/19。另从 T L58–66、72–80 和 E L223–249、251–277 对照实际文字表。

## 正式引文

七个槽位均从固定活动定义重切，包含每一制表与实际行尾。六件中的标签分布按 M/T/A/B/D/E 为 0/0/0/0/0/7，本席 P6 为 7/7/0。

| 槽／符号 | 完整定义行与 SHA | 源短引行 | 实发 E 行 | B/LF/CR/TAB | 短引 SHA |
| --- | --- | --- | --- | --- | --- |
| 1 too_many_workers | W L121–131 50964425626c | 124–127 | 49–52 | 186/4/0/12 | 61d72b886d82 |
| 2 too_many_workers | W L121–131 50964425626c | 129–130 | 59–60 | 81/2/0/8 | bb1c0969fd63 |
| 3 need_more_worker | W L90–95 11e71ad0ac3e | 93–94 | 67–68 | 81/2/0/9 | 44449e992d38 |
| 4 may_start_working | W L98–102 803a2f2d996e | 100–101 | 75–76 | 81/2/0/5 | 89cb21c3797a |
| 5 need_to_create_worker | W L113–118 22c1e2284007 | 116–117 | 83–84 | 67/2/0/8 | 6c33ceed0f00 |
| 6 keep_working | W L105–110 d678b096c1d6 | 108–109 | 91–92 | 83/2/0/9 | ff1330e3e364 |
| 7 list_header_is_empty | L L628–632 92411cae2091 | 630–631 | 99–100 | 92/2/0/5 | 874fef368ac0 |


## R225-01 与 D00-225 的具名签闭

第 225 批实发六件固定在 edd14796a535，前任独审为 MYOS2-LEAD-002-CODEX-REVIEW-225，实例 01a293df-315e-7132-9b55-152343c92dfa，gpt-6.2-astra / max，UNATTESTED。I225 的 111151 B、679 LF 在 AD225 中只出现一次，起始字节偏移 4126，内行加 84 得发表行。I225 L243–269 的退回、L574 的登记、L679 的签署对应 AD225 L327–353、658、763。作者原补正在两个新增消费件就地完成。本席在 C296 L214 的全数核同条件下签闭 R225-01 与 D00-225。

旧 M225 并列 D225 版本，直接原窗止于签行 L377，旧 L28 把新增技术增量指向 C295 L496 的两种可能结果。旧 T225 的 D 窗同样止于签行。新 M226 L96、100–104、108–124 和 T226 L104–115 的本件消费索引可分别直达原行。本席从两个入口各自复开固定旧证。

| 新增消费件 | 旧消费原行、字段及含尾 SHA | 实有字段 | 旧 D 或条件依据原行与含尾 SHA | 核同的实值／用途 |
| --- | --- | --- | --- | --- |
| M L96、101、104 | M225 L43 d2dd3c45ee39 /ledger_counts/frozen_by_author_225 | /author_frozen_count 与 /final_ledger_counts | D225 L32 656724f3dfcd、D225 L376 3ea92423856f | 113/1/75/189 |
| M L96、100–104 | M225 L119 ab5cf0d5be43 正文继承、增量及冻结 | /inherited_review_counts、/author_closed、/author_delta | D225 L31 939f457489a6、D225 L33 e91b6c60961e、D225 L34 e0cdf44caa1d | 113/1/74/188，空列表，文档闭 0 开 0、技术新增 1 |
| M L108–124 | M225 L119 ab5cf0d5be43 正文首登 | /new_technical_gap 及具名、时标、范围、两项许可／证据与重开 | D225 L40 f7ae2f8afa7d | U225-01。实际首登人、首时、作者未签闭及四项原门 |
| T L104–115 | T225 L47 ce9d78b7adbb 正文实际选体归属 | /new_technical_gap/scope、authorization_needed、evidence_needed、reopen_when | D225 L40 f7ae2f8afa7d | 八案静态范围、指定实际构建和同一对象原证，待另授后另一具名实例复核 |
| 旧索引核回 | M225 L28 79444f132c66 new_technical_delta | 条件分支、逐件出处要求、签时 | C295 L496 13df7a347da1、C295 L500 99f79d44a040、D225 L377 9a4967f10fda | 分别为预测、规范和随后签署时点 |

FIRST225 由 MYOS2-LEAD-002-CODEX-EXEC-85、实例 01a293cd-2dde-72b1-b120-daf3a098d20e、gpt-6.2-sol / max、UNATTESTED 首登。原笔 Blob dfee116c2d02，SHA 845eebd1928f，45343 B、1768 LF。D225 L40 的 22 个实际根字段逐一与原笔作保留类型的全值比较，冻结六份来源还分别对照 D225 L370–375，E225 L117–131、133–147、149–163、165–179、181–195、197–211 及 A225/B225 的真实夹具、54 个属性和 B225 的 27 个箭头引用。

两件旧消费行分别为 M225 L43 的 83 B、L119 的 273 B，T225 L47 为 1149 B，各含 1 LF。D225 L40 为 23533 B、1 LF。FIRST225 的原字段行窗与下表一致，两件新增消费稿的头部逐项列出自己实际使用的精确字段。

| FIRST225 原键 | 物理行与含尾 SHA |
| --- | --- |
| qualified_id、category、status | FIRST225 L2–4 17152be80f7f |
| first_recorded_by、task_id、at、client、effort、backend | FIRST225 L5–10 6d3d8bc40edd |
| author_closed、两个 blocks 字段 | FIRST225 L12–14 e7dcb38f0cc6 |
| scope | FIRST225 L15 945558a44621 |
| authorization_needed | FIRST225 L16 58cac218d5b4 |
| evidence_needed | FIRST225 L17–21 e8730c6b96b3 |
| reopen_when | FIRST225 L22 ac640d4eaec9 |
| static_witness_key、sample_count | FIRST225 L117–118 1a9bbc46f56d |
| frozen_sample_origins | FIRST225 L119–1767 54a75aa08864 |


| 225 件 | 签时／首登时刻 | 原签物理行与含尾 SHA | Blob / 文件 SHA |
| --- | --- | --- | --- |
| A | 2026-12-20T22:19:21.323+08:00 | A225 L33 77087f0a8b6a | ac3ced3f9b49 / 471b56f40846 |
| B | 2026-12-20T22:19:21.398+08:00 | B225 L33 ccced1e70255 | 79116dac9f26 / 9fbe032af91e |
| FIRST | 2026-12-20T22:19:23.910+08:00 | FIRST225 L7 db44ea529ae7 | dfee116c2d02 / 845eebd1928f |
| D | 2026-12-20T22:27:19.401+08:00 | D225 L377 9a4967f10fda | 44f958b07364 / b84050d1fb73 |
| T | 2026-12-20T22:27:30.115+08:00 | T225 L36 462bf7354aa3 | aca20d625142 / 50e4bbf47608 |
| E | 2026-12-20T22:27:40.072+08:00 | E225 L38 6b224a315dd9 | 482b5662f2eb / 4f1f4067d019 |
| M | 2026-12-20T22:27:43.824+08:00 | M225 L48 e9b12185bd70 | 1ad15fa59867 / aea8b8d408e1 |

225 执行提交于上海 22:30:35，实发评论于 22:30:54，作者 G04 于 22:32:28、停笔于 22:33:05.007。U225-01 保留原技术门。所需原证包括指定构建宏、字宽和活动选体，同一稳定对象及两个独立哨兵的前后低位字节、实传掩码、写入前后值、查询 int 与次序。原门要求 Owner 另授、另一具名实例复核。

## 本批正式退回与闭项条件

**R226-01 · 两个首登引注把全文摘要配给了局部行窗。** M226 L63 与 T226 L121 均在本批 U226-01 登记事实旁写 FIRST226 L2–22 f87e69af1a46。分别从各自的消费索引取原字节后，L2–22 为 1813 B、21 LF、0 CR、0 TAB，含尾 SHA 为 9b2c4bd0c77a。f87e69af1a46 属于整份 L1–2191（55719 B、2191 LF、0 CR、0 TAB，Blob 0b2f0e2d837e）。M 与 T 的头部 L27–28 给了正确行窗值，E L322 给了正确全文引用。正文消费点与本件索引所列摘要互相冲突。

| 226 签稿消费点 | 成品行大小、含尾 SHA | 本件精确索引 | 复开依据 |
| --- | --- | --- | --- |
| M L63 | 435 B / acba4cb028c3 | /consumption_index/new_first 与 /source_ranges | FIRST226 L2–22 9b2c4bd0c77a |
| T L121 | 586 B / 39b978b95240 | /consumption_index/first_record 与 /source_ranges | FIRST226 L2–22 9b2c4bd0c77a |
| 登记与文件边界 | D L43 bc1f93b071ab，E L322 86d30d5020c2 | /new_technical_gap、/first_recorded_at、/scope、/reopen_when | FIRST226 L1–2191 f87e69af1a46 |

R226-01 须在后继新增的 M、T 两个补正入口，分别从 M226 L63、T226 L121 重开 FIRST226 原笔，将全文与 L2–22 的字节数、摘要和用途分列。两处须由另一具名独审从相应消费件复切后签闭。

**R226-02 · 历史签署索引的精确键解析为不同类型。** D226 L49 的 /original_source_signatures/D225/signature_fields/0 把 key 写为 /author_signature，original_type 为 dict，size 为 7，value_sha256_short12 为 d64b1e65133e。同一记录的 /original/kind 为 exact_key，/original/key 却为 /author_signature/signed_at。解引用后只有字符串 2026-12-20T22:27:19.401+08:00，其值摘要为 305092582883。两个值来自 D225 同一物理行，整行摘要相同。按标出的确切键复开原签对象时会丢失身份、配置、认证及文件名。

| 消费原件与固定版 | 物理引证 | 实有键／类型 | 原值摘要及用途 |
| --- | --- | --- | --- |
| D226 · 24f58445072b | L49，229352 B / 38544bcc1a3d | /original_source_signatures/D225/signature_fields/0 | 复开 52 件首登原签时的一个索引 |
| D225 · edd14796a535 | D225 L377 9a4967f10fda，290 B，1 LF | /author_signature · dict，7 键 | d64b1e65133e，整份具名作者签署 |
| D225 · edd14796a535 | D225 L377 9a4967f10fda，290 B，1 LF | /author_signature/signed_at · str | 305092582883，签时标量 |

上述类型值摘要取对应 JSON 值的 UTF-8、保留原键顺序、无多余空格，含 JSON 字符串定界。历史原件及实际签时均可核同。R226-02 须在后继 D 的历史签署索引补正 D226 L49。分别复开 D225 L377 的 /author_signature 七键对象与 /author_signature/signed_at 字符串，核类型、值、物理行和各自摘要。由另一具名独审从新增索引实际解引用后签闭。

R226-01 和 R226-02 构成本批 D00-226。作者实际冻结仍为 114/1/76/191，作者签闭数 0。此次签闭历史开放文档 1 项，新增开放文档 2 项。具名独审后为 115/2/76/193。

## 首登原门、技术边界与旧图

本批新门 MyOS2:226:U226-01 的 22 个字段与已冻结的独立 FIRST226 原笔全值一致。六个静态样本中的夹具、实箭头和属性指纹可从先签的 A、B 重取。D226 L43 标 needs_evidence，author_closed=false，blocks_bounded_source_model=false，blocks_real_execution_inference=true。

所需实证为指定构建中 DEBUG 的定义和值、定义宏与活动实现、实际基本类型宽度，以及同一有效池及两表的身份、稳定条件、flags、nr_workers、nr_running、两个 count 和相符链。在同一顺序记录每次调用的实际短路、字段及布尔返回。线程回收另需活动调用和触发原证。须由 Owner 另授后取非敏感原证，再由另一具名实例核回。

旧 190 条六列签词逐条与 I225 L385–574、AD225 L469–658、C296 的逐行索引及 D226 L64–253 对齐。75 个技术首门在 52 份实际文件上重开，逐项对照 886 个直接字段的原键、类型、完整原值或可复开的复合值摘要，以及 441 个实际署名字段。复核 306 个角色路径、724 个布尔／零／空项目及 106 份同级见证。U214 的 gates 与 U215 的 gate 各带外层根及 12 份同级见证。U216 有 28 份，原件缺独立首登时标。U217–225 各 6 份。U223–225 各有 22 个根字段。

表内件号对应后列的实发首件表。原键以斜线开头，数组索引从零计。每门的角色、布尔零空及同级见证均已解析回实物。

| 限定 ID | 原件与原键 | 原物理行／含尾 SHA | 直接字段 | 角色路径／布尔零空／同级见证 | D226 |
| --- | --- | --- | --- | --- | --- |
| CORE-KERNEL-PACKED-BCD-174::U174-01 | OD174 /evidence_boundaries/0 | L51–67 56456540ca82 | 10 | 3/2/0 | 255 |
| CORE-KERNEL-PACKED-BCD-174::U174-02 | OD174 /evidence_boundaries/1 | L68–82 4777fd42503f | 10 | 3/2/0 | 256 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | OD175 /evidence_boundaries/0 | L527–546 f9ae19f9c959 | 11 | 4/2/0 | 257 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | OD175 /evidence_boundaries/1 | L547–562 c29f337548a2 | 10 | 3/2/0 | 258 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01 | OD176 /evidence_boundaries/0 | L474–493 81d43d608ab2 | 10 | 3/2/0 | 259 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02 | OD176 /evidence_boundaries/1 | L494–508 3cbbccd83692 | 10 | 3/2/0 | 260 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-01 | OD177 /evidence_boundaries/0 | L841–875 1adf4dc58399 | 11 | 4/2/0 | 261 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-02 | OD177 /evidence_boundaries/1 | L876–898 9202cfcf5af9 | 11 | 4/2/0 | 262 |
| MyOS2:178:U178-01 | OD178 /evidence_boundaries/0 | L472–506 588cf47ee207 | 12 | 4/2/0 | 263 |
| MyOS2:178:U178-02 | OD178 /evidence_boundaries/1 | L507–540 a8b895ad6c59 | 12 | 4/2/0 | 264 |
| MyOS2:178:U178-03 | OD178 /evidence_boundaries/2 | L541–569 8cabcfcb68b4 | 12 | 4/2/0 | 265 |
| MyOS2:178:U178-04 | OD178 /evidence_boundaries/3 | L570–602 8660d3953c3f | 12 | 4/2/0 | 266 |
| MyOS2:179:U179-01 | OD179 /current_evidence_boundaries/0 | L733–773 b693c5f7f138 | 11 | 4/2/0 | 267 |
| MyOS2:179:U179-02 | OD179 /current_evidence_boundaries/1 | L774–814 731c3e534b2f | 11 | 4/2/0 | 268 |
| MyOS2:180:U180-01 | OD180 /new_technical_items/0 | L507–545 697552d90a76 | 11 | 4/2/0 | 269 |
| MyOS2:180:U180-02 | OD180 /new_technical_items/1 | L546–568 26e503ca2de4 | 11 | 4/2/0 | 270 |
| MyOS2:181:U181-01 | OD181 /new_technical_gaps/0 | L799–853 1ec50249dd4a | 12 | 4/2/0 | 271 |
| MyOS2:181:U181-02 | OD181 /new_technical_gaps/1 | L854–904 589d566503fe | 11 | 4/2/0 | 272 |
| MyOS2:182:U182-01 | OD182 /new_technical_gaps/0 | L777–793 2b2c5cde6d76 | 11 | 4/2/0 | 273 |
| MyOS2:182:U182-02 | OD182 /new_technical_gaps/1 | L794–809 111b38787c92 | 11 | 4/2/0 | 274 |
| MyOS2:183:U183-01 | OD183 /new_technical_gaps/0 | L736–754 416366a97e86 | 11 | 4/2/0 | 275 |
| MyOS2:183:U183-02 | OD183 /new_technical_gaps/1 | L755–770 f4db8f7a5d4a | 11 | 4/2/0 | 276 |
| MyOS2:184:U184-01 | OD184 /new_technical_gaps/0 | L1088–1098 f067e1e05d03 | 11 | 4/2/0 | 277 |
| MyOS2:184:U184-02 | OD184 /new_technical_gaps/1 | L1099–1109 ecd7329838b4 | 11 | 4/2/0 | 278 |
| MyOS2:184:U184-03 | OD184 /new_technical_gaps/2 | L1110–1120 7955c3a7a7f2 | 11 | 4/2/0 | 279 |
| MyOS2:185:U185-01 | OD185 /new_technical_gaps/0 | L1869–1892 bcd81c7cf655 | 11 | 4/2/0 | 280 |
| MyOS2:185:U185-02 | OD185 /new_technical_gaps/1 | L1893–1908 3e5c74b88cf8 | 11 | 4/2/0 | 281 |
| MyOS2:186:U186-01 | OD186 /new_technical_gaps/0 | L3733–3748 559cc037ee23 | 11 | 4/2/0 | 282 |
| MyOS2:186:U186-02 | OD186 /new_technical_gaps/1 | L3749–3764 742018361e7a | 11 | 4/2/0 | 283 |
| MyOS2:186:U186-03 | OD186 /new_technical_gaps/2 | L3765–3781 deff99067b86 | 11 | 4/2/0 | 284 |
| MyOS2:187:U187-01 | OD187 /new_technical_gaps/0 | L908–923 171c4102cb71 | 11 | 4/2/0 | 285 |
| MyOS2:187:U187-02 | OD187 /new_technical_gaps/1 | L924–939 7017848c1caf | 11 | 4/2/0 | 286 |
| MyOS2:188:U188-01 | OD188 /new_technical_gaps/0 | L930–940 61798bf7a2ff | 11 | 4/2/0 | 287 |
| MyOS2:188:U188-02 | OD188 /new_technical_gaps/1 | L941–951 52a8c694e7f2 | 11 | 4/2/0 | 288 |
| MyOS2:189:U189-01 | OD189 /new_technical_gaps/0 | L2126–2160 7d91989865cc | 11 | 4/2/0 | 289 |
| MyOS2:189:U189-02 | OD189 /new_technical_gaps/1 | L2161–2189 1bdccdb849c3 | 11 | 4/2/0 | 290 |
| MyOS2:190:U190-01 | OD190 /new_technical_gaps/0 | L913–928 cf4b5504dec9 | 11 | 4/2/0 | 291 |
| MyOS2:190:U190-02 | OD190 /new_technical_gaps/1 | L929–943 e1e5e305c849 | 11 | 4/2/0 | 292 |
| MyOS2:191:U191-01 | OD191 /new_technical_gaps/0 | L1920–1936 b6d773508bb7 | 11 | 4/2/0 | 293 |
| MyOS2:191:U191-02 | OD191 /new_technical_gaps/1 | L1937–1951 a0a4c1a9adc5 | 11 | 4/2/0 | 294 |
| MyOS2:192:U192-01 | OD192 /new_technical_gaps/0 | L3353–3399 61ecd11e0dca | 11 | 4/2/0 | 295 |
| MyOS2:192:U192-02 | OD192 /new_technical_gaps/1 | L3400–3434 e9505acc85e7 | 11 | 4/2/0 | 296 |
| MyOS2:193:U193-01 | OD193 /new_technical_gaps/0 | L266 a9a5c78a2bc6 | 11 | 4/2/0 | 297 |
| MyOS2:194:U194-01 | OD194 /new_technical_gaps/0 | L315 68bcd3d05fbc | 11 | 4/2/0 | 298 |
| MyOS2:195:U195-01 | OD195 /new_technical_gaps/0 | L233 3ac724bd08d8 | 11 | 4/2/0 | 299 |
| MyOS2:196:U196-01 | OD196 /new_technical_gaps/0 | L175 93e9c6b2e554 | 11 | 4/2/0 | 300 |
| MyOS2:197:U197-01 | OD197 /new_technical_gaps/0 | L252 44a31fb5f001 | 12 | 4/2/0 | 301 |
| MyOS2:198:U198-01 | OD198 /new_technical_gaps/0 | L418 9850985475bc | 14 | 4/2/0 | 302 |
| MyOS2:199:U199-01 | OD199 /new_technical_gaps/0 | L170 48c16976fc83 | 13 | 4/40/0 | 303 |
| MyOS2:200:U200-01 | OD200 /new_technical_gaps/0 | L166 cbcc3514c58f | 9 | 5/2/0 | 304 |
| MyOS2:201:U201-01 | OD201 /new_technical_gaps/0 | L174 c6c452515dd3 | 10 | 5/2/0 | 305 |
| MyOS2:202:U202-01 | OD202 /new_technical_gaps/0 | L148 871cf9a129ed | 9 | 6/2/0 | 306 |
| MyOS2:203:U203-01 | OD203 /new_technical_gaps/0 | L152 e3c29607255d | 11 | 7/12/0 | 307 |
| MyOS2:204:U204-01 | OD204 /new_technical_gaps/0 | L158 84abf0e32ef0 | 12 | 7/106/0 | 308 |
| MyOS2:205:U205-01 | OD205 /new_technical_gaps/0 | L167 e8652db29612 | 12 | 7/124/0 | 309 |
| MyOS2:206:U206-01 | OD206 /new_technical_gaps/0 | L683 7e915d0869d8 | 12 | 7/24/0 | 310 |
| MyOS2:207:U207-01 | OD207 /new_technical_gaps/0 | L1209–1328 8ed20b9ab9c6 | 10 | 6/2/0 | 311 |
| MyOS2:208:U208-01 | OD208 /history_records/129 | L5841 dfd7258f4f33 | 10 | 6/2/0 | 312 |
| MyOS2:209:U209-01 | OD209 /new_technical_gaps/0 | L1210 3e8e152ad43e | 9 | 6/2/0 | 313 |
| MyOS2:210:U210-01 | OD210 /new_technical_gaps/0 | L187 dc942d988a7c | 10 | 6/56/0 | 314 |
| MyOS2:211:U211-01 | OD211 /new_technical_gap | L201 21e8c5561356 | 10 | 5/179/0 | 315 |
| MyOS2:212:U212-01 | OD212 /new_technical_gap | L505 619b032fd771 | 11 | 6/5/0 | 316 |
| MyOS2:213:U213-01 | OD213 /new_technical_gap | L1976 3bf4e4068767 | 10 | 6/55/0 | 317 |
| MyOS2:214:U214-01 | OD214 /new_technical_gap/gates | L3200 7c7ff8eb5892 | 10 | 5/3/12 | 318 |
| MyOS2:215:U215-01 | D215 /new_technical_gap/gate | L4917 694ff0864d25 | 10 | 5/3/12 | 319 |
| MyOS2:216:U216-01 | D216 /new_technical_gap | L3735 f5251389869a | 11 | 0/0/28 | 320 |
| MyOS2:217:U217-01 | D217 /new_technical_gap | L117 7bfa733e546e | 14 | 0/0/6 | 321 |
| MyOS2:218:U218-01 | D218 /new_technical_gap | L461 4f0134a95f8c | 15 | 5/0/6 | 322 |
| MyOS2:219:U219-01 | D219 /new_technical_gap | L469 c4fbd28055fc | 15 | 0/0/6 | 323 |
| MyOS2:220:U220-01 | D220 /new_technical_gap | L118 1f37f2fb67bd | 15 | 0/0/6 | 324 |
| MyOS2:221:U221-01 | D221 /new_technical_gap | L302 f2f9f8742b97 | 20 | 0/0/6 | 325 |
| MyOS2:222:U222-01 | D222 /new_technical_gap | L367 83d85f2133a7 | 20 | 0/0/6 | 326 |
| MyOS2:223:U223-01 | D223 /new_technical_gap | L395 7aa15f6b03a5 | 22 | 6/3/6 | 327 |
| MyOS2:224:U224-01 | D224 /new_technical_gap | L416 6e3d503a5491 | 22 | 3/3/6 | 328 |
| MyOS2:225:U225-01 | D225 /new_technical_gap | L40 f7ae2f8afa7d | 22 | 6/3/6 | 329 |

R224-01 及 D00-224 已由 I225 签闭。旧 T224 L38 → D224 L417、E224 L36 → D224 L417、E224 L37 → T224 L39，以及 E224 L408 对 D、T 的两处时标，分别经 T225 L175、E225 L272–275、D226 L50 复开。R223-01 和 D00-223 沿 AD224 原签，R222-01 沿 AD223 原签。旧图在各个版本的实际属性上另算。

| 原图时期 | A 全图／三样 | B 全图／三样 | 固定依据 |
| --- | --- | --- | --- |
| 223 | 72/32/40/32 · 27/12/15/12 | 72/32/40/32 · 27/12/15/12 | f87b6085b1a0，D226 L50 |
| 224 | 72/36/36/36 · 27/13/14/13 | 72/36/36/36 · 27/13/14/13 | 1031eea0aeac，D226 L50 |
| 225 | 72/30/42/30 · 27/11/16/11 | 72/30/42/30 · 27/11/16/11 | edd14796a535，D226 L50 |
| 224 对 223 的补正 | 72/32/40/32 · 27/12/15/12 | 72/32/40/32 · 27/12/15/12 | A224 L130–154、B224 L154–172。每图替换两条边的 16 格，其他格取原 223 图 |


| 批 | 作者当时冻结 | 当时独审后 | 冻结实物与含尾 SHA | 独审原签与含尾 SHA |
| --- | --- | --- | --- | --- |
| 216 | 89/6/66/161 | 94/3/66/163 | D216 L3480 0f8c69a23cf9 | AD216 L477 8ba3fb029ff1 |
| 217 | 94/3/67/164 | 97/3/67/167 | D217 L25 fabe5fb0a5c6 | AD217 L470 a30828a307cc |
| 218 | 97/3/68/168 | 100/3/68/171 | D218 L202 b58ed7be8cc4 | AD218 L496 eb031003a0d9 |
| 219 | 100/3/69/172 | 103/3/69/175 | D219 L201 84b56fa6e192 | AD219 L432 5b574924bdc6 |
| 220 | 103/3/70/176 | 106/3/70/179 | D220 L33 5edff3a4e1f5 | AD220 L557 b16489ed874c |
| 221 | 106/3/71/180 | 109/2/71/182 | D221 L37 f3f44c2140ef | AD221 L562 47544d5e6d73 |
| 222 | 109/2/72/183 | 111/1/72/184 | D222 L39 9f5b3c1692c8 | AD222 L738 14905e338469 |
| 223 | 111/1/73/185 | 112/1/73/186 | D223 L39 04eca9c3d612 | AD223 L747 4f71a7882651 |
| 224 | 112/1/74/187 | 113/1/74/188 | D224 L38 493a9a52dbae | AD224 L790 a8f1f213ebec |
| 225 | 113/1/75/189 | 114/1/75/190 | D225 L32 656724f3dfcd | AD225 L763 11fb54909172 |


## 本席逐项具名签词

旧原签五类实数依次为维持已闭 113、本次签闭 1、维持技术待证 74、本批新增技术待证 1、本批新增开放文档 1。本席下表共 193 条。前 190 条保留原顺序，新门及两项文档退回列在表末。独审后签词类别为维持已闭 114、本次签闭 1、维持技术待证 75、本批新增技术待证 1、本批新增开放文档 2。

| 限定 ID | 本席签词 | 旧词或归属 | I225 / AD225 | D226 或本审 | 技术初门或文档原笔 |
| --- | --- | --- | --- | --- | --- |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-01 | 维持已闭 | 维持已闭 | 385 / 469 | 64 | I225 L385 六列原签，64d68c7e4696 |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-02 | 维持已闭 | 维持已闭 | 386 / 470 | 65 | I225 L386 六列原签，24f001123e0d |
| CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173::R173-01 | 维持已闭 | 维持已闭 | 387 / 471 | 66 | I225 L387 六列原签，0164a26ba774 |
| CORE-KERNEL-PACKED-BCD-174::R174-01 | 维持已闭 | 维持已闭 | 388 / 472 | 67 | I225 L388 六列原签，130d197d9a47 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-01 | 维持已闭 | 维持已闭 | 389 / 473 | 68 | I225 L389 六列原签，06a2c047baaf |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-02 | 维持已闭 | 维持已闭 | 390 / 474 | 69 | I225 L390 六列原签，e9b1c7dd39d2 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-01 | 维持已闭 | 维持已闭 | 391 / 475 | 70 | I225 L391 六列原签，60247e80e6c9 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-02 | 维持已闭 | 维持已闭 | 392 / 476 | 71 | I225 L392 六列原签，34119b9a19b6 |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-01 | 维持已闭 | 维持已闭 | 393 / 477 | 72 | I225 L393 六列原签，66bc1f6cd43e |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-02 | 维持已闭 | 维持已闭 | 394 / 478 | 73 | I225 L394 六列原签，febbd34f9067 |
| CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183::R183-01 | 维持已闭 | 维持已闭 | 395 / 479 | 74 | I225 L395 六列原签，80208a7a40c3 |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-01 | 维持已闭 | 维持已闭 | 396 / 480 | 75 | I225 L396 六列原签，b8c904e0a7aa |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-02 | 维持已闭 | 维持已闭 | 397 / 481 | 76 | I225 L397 六列原签，5d804b11ff67 |
| CORE-KERNEL-ERRNO-NAME-LOOKUP-185::R185-01 | 维持已闭 | 维持已闭 | 398 / 482 | 77 | I225 L398 六列原签，1d6aac03fe12 |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-01 | 维持已闭 | 维持已闭 | 399 / 483 | 78 | I225 L399 六列原签，939d4929567c |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-02 | 维持已闭 | 维持已闭 | 400 / 484 | 79 | I225 L400 六列原签，aed9b839bd18 |
| CORE-KERNEL-FAT-ALIAS-CHECKSUM-187::R187-01 | 维持已闭 | 维持已闭 | 401 / 485 | 80 | I225 L401 六列原签，43a8e1d73441 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-01 | 维持已闭 | 维持已闭 | 402 / 486 | 81 | I225 L402 六列原签，938f139707df |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-02 | 维持已闭 | 维持已闭 | 403 / 487 | 82 | I225 L403 六列原签，0df987e3a7a8 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-03 | 维持已闭 | 维持已闭 | 404 / 488 | 83 | I225 L404 六列原签，fd16191962b2 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-01 | 维持已闭 | 维持已闭 | 405 / 489 | 84 | I225 L405 六列原签，46c847f73580 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-02 | 维持已闭 | 维持已闭 | 406 / 490 | 85 | I225 L406 六列原签，30ccc6c853f0 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-03 | 维持已闭 | 维持已闭 | 407 / 491 | 86 | I225 L407 六列原签，142f23f18156 |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-01 | 维持已闭 | 维持已闭 | 408 / 492 | 87 | I225 L408 六列原签，e788e02fc33e |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-02 | 维持已闭 | 维持已闭 | 409 / 493 | 88 | I225 L409 六列原签，caaf4c723f00 |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-01 | 维持已闭 | 维持已闭 | 410 / 494 | 89 | I225 L410 六列原签，7830480d66ba |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-02 | 维持已闭 | 维持已闭 | 411 / 495 | 90 | I225 L411 六列原签，24a6c0c2b66a |
| CORE-KERNEL-ATA-FLUSH-CAPABILITY-193::R193-01 | 维持已闭 | 维持已闭 | 412 / 496 | 91 | I225 L412 六列原签，212cd2fcc5cb |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-01 | 维持已闭 | 维持已闭 | 413 / 497 | 92 | I225 L413 六列原签，f7af4cc02336 |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-02 | 维持已闭 | 维持已闭 | 414 / 498 | 93 | I225 L414 六列原签，a76b16c1b781 |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-01 | 维持已闭 | 维持已闭 | 415 / 499 | 94 | I225 L415 六列原签，1345b8d7c75e |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-02 | 维持已闭 | 维持已闭 | 416 / 500 | 95 | I225 L416 六列原签，4cabfde75ef3 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-01 | 维持已闭 | 维持已闭 | 417 / 501 | 96 | I225 L417 六列原签，a1d0e9c7d494 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-02 | 维持已闭 | 维持已闭 | 418 / 502 | 97 | I225 L418 六列原签，a5967cc07ec2 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-03 | 维持已闭 | 维持已闭 | 419 / 503 | 98 | I225 L419 六列原签，720e0636dbaf |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-01 | 维持已闭 | 维持已闭 | 420 / 504 | 99 | I225 L420 六列原签，4c04f1f39806 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-02 | 维持已闭 | 维持已闭 | 421 / 505 | 100 | I225 L421 六列原签，9cc30e3e8a51 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-03 | 维持已闭 | 维持已闭 | 422 / 506 | 101 | I225 L422 六列原签，9abae9e3b089 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-04 | 维持已闭 | 维持已闭 | 423 / 507 | 102 | I225 L423 六列原签，d1218c3e3bad |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-05 | 维持已闭 | 维持已闭 | 424 / 508 | 103 | I225 L424 六列原签，c8ed58844295 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-01 | 维持已闭 | 维持已闭 | 425 / 509 | 104 | I225 L425 六列原签，050d9831120c |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-02 | 维持已闭 | 维持已闭 | 426 / 510 | 105 | I225 L426 六列原签，c3c53b88fece |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-03 | 维持已闭 | 维持已闭 | 427 / 511 | 106 | I225 L427 六列原签，5e7d96e15964 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-04 | 维持已闭 | 维持已闭 | 428 / 512 | 107 | I225 L428 六列原签，b6b88d49e3a7 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-01 | 维持已闭 | 维持已闭 | 429 / 513 | 108 | I225 L429 六列原签，d3027ccc7950 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-02 | 维持已闭 | 维持已闭 | 430 / 514 | 109 | I225 L430 六列原签，f2a27218980e |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-03 | 维持已闭 | 维持已闭 | 431 / 515 | 110 | I225 L431 六列原签，3fbe01e8eed1 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-04 | 维持已闭 | 维持已闭 | 432 / 516 | 111 | I225 L432 六列原签，7f5f98592c78 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-05 | 维持已闭 | 维持已闭 | 433 / 517 | 112 | I225 L433 六列原签，0df75475c53e |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-01 | 维持已闭 | 维持已闭 | 434 / 518 | 113 | I225 L434 六列原签，6abd6f1e527c |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-02 | 维持已闭 | 维持已闭 | 435 / 519 | 114 | I225 L435 六列原签，72a001dfcc9c |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-03 | 维持已闭 | 维持已闭 | 436 / 520 | 115 | I225 L436 六列原签，fd893f8dd972 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-04 | 维持已闭 | 维持已闭 | 437 / 521 | 116 | I225 L437 六列原签，4171aec7d53e |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-01 | 维持已闭 | 维持已闭 | 438 / 522 | 117 | I225 L438 六列原签，1db873e0c27c |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-02 | 维持已闭 | 维持已闭 | 439 / 523 | 118 | I225 L439 六列原签，753a53fa323b |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-03 | 维持已闭 | 维持已闭 | 440 / 524 | 119 | I225 L440 六列原签，33eeb7373811 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-04 | 维持已闭 | 维持已闭 | 441 / 525 | 120 | I225 L441 六列原签，f0ad880ec889 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-05 | 维持已闭 | 维持已闭 | 442 / 526 | 121 | I225 L442 六列原签，652852d97936 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-01 | 维持已闭 | 维持已闭 | 443 / 527 | 122 | I225 L443 六列原签，2a8db08d48ab |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-02 | 维持已闭 | 维持已闭 | 444 / 528 | 123 | I225 L444 六列原签，b84f5724d12d |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-03 | 维持已闭 | 维持已闭 | 445 / 529 | 124 | I225 L445 六列原签，e4f9e2af6131 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-01 | 维持已闭 | 维持已闭 | 446 / 530 | 125 | I225 L446 六列原签，3fab9879ef02 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-02 | 维持已闭 | 维持已闭 | 447 / 531 | 126 | I225 L447 六列原签，4b26223dd1a8 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-03 | 维持已闭 | 维持已闭 | 448 / 532 | 127 | I225 L448 六列原签，24393badf985 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-04 | 维持已闭 | 维持已闭 | 449 / 533 | 128 | I225 L449 六列原签，e0f84111a6eb |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-05 | 维持已闭 | 维持已闭 | 450 / 534 | 129 | I225 L450 六列原签，fbd070167124 |
| CORE-KERNEL-CPU-CAPABILITY-WORDS-204::R204-01 | 维持已闭 | 维持已闭 | 451 / 535 | 130 | I225 L451 六列原签，a3a755a76365 |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-01 | 维持已闭 | 维持已闭 | 452 / 536 | 131 | I225 L452 六列原签，915483ba4fff |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-02 | 维持已闭 | 维持已闭 | 453 / 537 | 132 | I225 L453 六列原签，b71748e6bb2b |
| CORE-KERNEL-PACKED-BCD-174::U174-01 | 维持技术待证 | 维持技术待证 | 454 / 538 | 133 | OD174 /evidence_boundaries/0 L51–67，56456540ca82，I225 3874c298e5b4 |
| CORE-KERNEL-PACKED-BCD-174::U174-02 | 维持技术待证 | 维持技术待证 | 455 / 539 | 134 | OD174 /evidence_boundaries/1 L68–82，4777fd42503f，I225 781d2e420ef3 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | 维持技术待证 | 维持技术待证 | 456 / 540 | 135 | OD175 /evidence_boundaries/0 L527–546，f9ae19f9c959，I225 99a6846a9e60 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | 维持技术待证 | 维持技术待证 | 457 / 541 | 136 | OD175 /evidence_boundaries/1 L547–562，c29f337548a2，I225 a0084e0c8e68 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01 | 维持技术待证 | 维持技术待证 | 458 / 542 | 137 | OD176 /evidence_boundaries/0 L474–493，81d43d608ab2，I225 df7ff8b026b4 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02 | 维持技术待证 | 维持技术待证 | 459 / 543 | 138 | OD176 /evidence_boundaries/1 L494–508，3cbbccd83692，I225 f415453db8e1 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-01 | 维持技术待证 | 维持技术待证 | 460 / 544 | 139 | OD177 /evidence_boundaries/0 L841–875，1adf4dc58399，I225 821e3aaa9109 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-02 | 维持技术待证 | 维持技术待证 | 461 / 545 | 140 | OD177 /evidence_boundaries/1 L876–898，9202cfcf5af9，I225 524e6c05f188 |
| MyOS2:178:U178-01 | 维持技术待证 | 维持技术待证 | 462 / 546 | 141 | OD178 /evidence_boundaries/0 L472–506，588cf47ee207，I225 2c868c8e4337 |
| MyOS2:178:U178-02 | 维持技术待证 | 维持技术待证 | 463 / 547 | 142 | OD178 /evidence_boundaries/1 L507–540，a8b895ad6c59，I225 2e4b38a51915 |
| MyOS2:178:U178-03 | 维持技术待证 | 维持技术待证 | 464 / 548 | 143 | OD178 /evidence_boundaries/2 L541–569，8cabcfcb68b4，I225 2844934c8dab |
| MyOS2:178:U178-04 | 维持技术待证 | 维持技术待证 | 465 / 549 | 144 | OD178 /evidence_boundaries/3 L570–602，8660d3953c3f，I225 e2d413c33aae |
| MyOS2:179:U179-01 | 维持技术待证 | 维持技术待证 | 466 / 550 | 145 | OD179 /current_evidence_boundaries/0 L733–773，b693c5f7f138，I225 e155dfd150e6 |
| MyOS2:179:U179-02 | 维持技术待证 | 维持技术待证 | 467 / 551 | 146 | OD179 /current_evidence_boundaries/1 L774–814，731c3e534b2f，I225 1e88a96a300c |
| MyOS2:180:U180-01 | 维持技术待证 | 维持技术待证 | 468 / 552 | 147 | OD180 /new_technical_items/0 L507–545，697552d90a76，I225 0669d8452429 |
| MyOS2:180:U180-02 | 维持技术待证 | 维持技术待证 | 469 / 553 | 148 | OD180 /new_technical_items/1 L546–568，26e503ca2de4，I225 f9db88ae7f63 |
| MyOS2:181:U181-01 | 维持技术待证 | 维持技术待证 | 470 / 554 | 149 | OD181 /new_technical_gaps/0 L799–853，1ec50249dd4a，I225 4bf08d0b86c7 |
| MyOS2:181:U181-02 | 维持技术待证 | 维持技术待证 | 471 / 555 | 150 | OD181 /new_technical_gaps/1 L854–904，589d566503fe，I225 52dde52563b3 |
| MyOS2:182:U182-01 | 维持技术待证 | 维持技术待证 | 472 / 556 | 151 | OD182 /new_technical_gaps/0 L777–793，2b2c5cde6d76，I225 f229706dbcd4 |
| MyOS2:182:U182-02 | 维持技术待证 | 维持技术待证 | 473 / 557 | 152 | OD182 /new_technical_gaps/1 L794–809，111b38787c92，I225 b32f394a9ea6 |
| MyOS2:183:U183-01 | 维持技术待证 | 维持技术待证 | 474 / 558 | 153 | OD183 /new_technical_gaps/0 L736–754，416366a97e86，I225 d986a4eddca9 |
| MyOS2:183:U183-02 | 维持技术待证 | 维持技术待证 | 475 / 559 | 154 | OD183 /new_technical_gaps/1 L755–770，f4db8f7a5d4a，I225 8c5063169902 |
| MyOS2:184:U184-01 | 维持技术待证 | 维持技术待证 | 476 / 560 | 155 | OD184 /new_technical_gaps/0 L1088–1098，f067e1e05d03，I225 99c704f9b6dc |
| MyOS2:184:U184-02 | 维持技术待证 | 维持技术待证 | 477 / 561 | 156 | OD184 /new_technical_gaps/1 L1099–1109，ecd7329838b4，I225 55c3195f0613 |
| MyOS2:184:U184-03 | 维持技术待证 | 维持技术待证 | 478 / 562 | 157 | OD184 /new_technical_gaps/2 L1110–1120，7955c3a7a7f2，I225 df9522c8bdf9 |
| MyOS2:185:U185-01 | 维持技术待证 | 维持技术待证 | 479 / 563 | 158 | OD185 /new_technical_gaps/0 L1869–1892，bcd81c7cf655，I225 7606bce02c1a |
| MyOS2:185:U185-02 | 维持技术待证 | 维持技术待证 | 480 / 564 | 159 | OD185 /new_technical_gaps/1 L1893–1908，3e5c74b88cf8，I225 dcf94858bede |
| MyOS2:186:U186-01 | 维持技术待证 | 维持技术待证 | 481 / 565 | 160 | OD186 /new_technical_gaps/0 L3733–3748，559cc037ee23，I225 9eed4775b7ec |
| MyOS2:186:U186-02 | 维持技术待证 | 维持技术待证 | 482 / 566 | 161 | OD186 /new_technical_gaps/1 L3749–3764，742018361e7a，I225 d9bc635518cf |
| MyOS2:186:U186-03 | 维持技术待证 | 维持技术待证 | 483 / 567 | 162 | OD186 /new_technical_gaps/2 L3765–3781，deff99067b86，I225 19f5214fd695 |
| MyOS2:187:U187-01 | 维持技术待证 | 维持技术待证 | 484 / 568 | 163 | OD187 /new_technical_gaps/0 L908–923，171c4102cb71，I225 f68f959bee2f |
| MyOS2:187:U187-02 | 维持技术待证 | 维持技术待证 | 485 / 569 | 164 | OD187 /new_technical_gaps/1 L924–939，7017848c1caf，I225 a994f1013c8f |
| MyOS2:188:U188-01 | 维持技术待证 | 维持技术待证 | 486 / 570 | 165 | OD188 /new_technical_gaps/0 L930–940，61798bf7a2ff，I225 b3be738fa5a3 |
| MyOS2:188:U188-02 | 维持技术待证 | 维持技术待证 | 487 / 571 | 166 | OD188 /new_technical_gaps/1 L941–951，52a8c694e7f2，I225 bb603b7bbccc |
| MyOS2:189:U189-01 | 维持技术待证 | 维持技术待证 | 488 / 572 | 167 | OD189 /new_technical_gaps/0 L2126–2160，7d91989865cc，I225 380a823c291e |
| MyOS2:189:U189-02 | 维持技术待证 | 维持技术待证 | 489 / 573 | 168 | OD189 /new_technical_gaps/1 L2161–2189，1bdccdb849c3，I225 77f74c9220b0 |
| MyOS2:190:U190-01 | 维持技术待证 | 维持技术待证 | 490 / 574 | 169 | OD190 /new_technical_gaps/0 L913–928，cf4b5504dec9，I225 d79a285cd130 |
| MyOS2:190:U190-02 | 维持技术待证 | 维持技术待证 | 491 / 575 | 170 | OD190 /new_technical_gaps/1 L929–943，e1e5e305c849，I225 7825f20fd2f8 |
| MyOS2:191:U191-01 | 维持技术待证 | 维持技术待证 | 492 / 576 | 171 | OD191 /new_technical_gaps/0 L1920–1936，b6d773508bb7，I225 4ab723123f0a |
| MyOS2:191:U191-02 | 维持技术待证 | 维持技术待证 | 493 / 577 | 172 | OD191 /new_technical_gaps/1 L1937–1951，a0a4c1a9adc5，I225 a635c74b4619 |
| MyOS2:192:U192-01 | 维持技术待证 | 维持技术待证 | 494 / 578 | 173 | OD192 /new_technical_gaps/0 L3353–3399，61ecd11e0dca，I225 8eb6b2b8312f |
| MyOS2:192:U192-02 | 维持技术待证 | 维持技术待证 | 495 / 579 | 174 | OD192 /new_technical_gaps/1 L3400–3434，e9505acc85e7，I225 079e101757d4 |
| MyOS2:193:U193-01 | 维持技术待证 | 维持技术待证 | 496 / 580 | 175 | OD193 /new_technical_gaps/0 L266，a9a5c78a2bc6，I225 6bb4fc06bf6e |
| MyOS2:194:U194-01 | 维持技术待证 | 维持技术待证 | 497 / 581 | 176 | OD194 /new_technical_gaps/0 L315，68bcd3d05fbc，I225 67e0a76191fe |
| MyOS2:195:U195-01 | 维持技术待证 | 维持技术待证 | 498 / 582 | 177 | OD195 /new_technical_gaps/0 L233，3ac724bd08d8，I225 4dfb052180ac |
| MyOS2:196:U196-01 | 维持技术待证 | 维持技术待证 | 499 / 583 | 178 | OD196 /new_technical_gaps/0 L175，93e9c6b2e554，I225 d2277c218240 |
| MyOS2:197:U197-01 | 维持技术待证 | 维持技术待证 | 500 / 584 | 179 | OD197 /new_technical_gaps/0 L252，44a31fb5f001，I225 464ed3c97862 |
| MyOS2:198:U198-01 | 维持技术待证 | 维持技术待证 | 501 / 585 | 180 | OD198 /new_technical_gaps/0 L418，9850985475bc，I225 62a43b77d20d |
| MyOS2:199:U199-01 | 维持技术待证 | 维持技术待证 | 502 / 586 | 181 | OD199 /new_technical_gaps/0 L170，48c16976fc83，I225 64c9187cddd5 |
| MyOS2:200:U200-01 | 维持技术待证 | 维持技术待证 | 503 / 587 | 182 | OD200 /new_technical_gaps/0 L166，cbcc3514c58f，I225 01f847cf5814 |
| MyOS2:201:U201-01 | 维持技术待证 | 维持技术待证 | 504 / 588 | 183 | OD201 /new_technical_gaps/0 L174，c6c452515dd3，I225 68cf45e51ad2 |
| MyOS2:202:U202-01 | 维持技术待证 | 维持技术待证 | 505 / 589 | 184 | OD202 /new_technical_gaps/0 L148，871cf9a129ed，I225 b6d553cb34af |
| MyOS2:203:U203-01 | 维持技术待证 | 维持技术待证 | 506 / 590 | 185 | OD203 /new_technical_gaps/0 L152，e3c29607255d，I225 7651957c2348 |
| MyOS2:204:U204-01 | 维持技术待证 | 维持技术待证 | 507 / 591 | 186 | OD204 /new_technical_gaps/0 L158，84abf0e32ef0，I225 a2b5b5ae0b2a |
| MyOS2:205:U205-01 | 维持技术待证 | 维持技术待证 | 508 / 592 | 187 | OD205 /new_technical_gaps/0 L167，e8652db29612，I225 8a19c11efa68 |
| MyOS2:206:U206-01 | 维持技术待证 | 维持技术待证 | 509 / 593 | 188 | OD206 /new_technical_gaps/0 L683，7e915d0869d8，I225 75f304ce4547 |
| MyOS2:207:U207-01 | 维持技术待证 | 维持技术待证 | 510 / 594 | 189 | OD207 /new_technical_gaps/0 L1209–1328，8ed20b9ab9c6，I225 58a37ffbe5a7 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-01 | 维持已闭 | 维持已闭 | 511 / 595 | 190 | I225 L511 六列原签，5ca0c3cc1d83 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-02 | 维持已闭 | 维持已闭 | 512 / 596 | 191 | I225 L512 六列原签，a7e183c5e0af |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-03 | 维持已闭 | 维持已闭 | 513 / 597 | 192 | I225 L513 六列原签，32f044b21eec |
| MyOS2:208:U208-01 | 维持技术待证 | 维持技术待证 | 514 / 598 | 193 | OD208 /history_records/129 L5841，dfd7258f4f33，I225 20bbb77dcf0c |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-01 | 维持已闭 | 维持已闭 | 515 / 599 | 194 | I225 L515 六列原签，04a4da669cc1 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-02 | 维持已闭 | 维持已闭 | 516 / 600 | 195 | I225 L516 六列原签，9239cc8fe76b |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-03 | 维持已闭 | 维持已闭 | 517 / 601 | 196 | I225 L517 六列原签，fd2ac0bd30e2 |
| MyOS2:209:U209-01 | 维持技术待证 | 维持技术待证 | 518 / 602 | 197 | OD209 /new_technical_gaps/0 L1210，3e8e152ad43e，I225 b22fe3638dd0 |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-01 | 维持已闭 | 维持已闭 | 519 / 603 | 198 | I225 L519 六列原签，c16aedfb44bb |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-02 | 维持已闭 | 维持已闭 | 520 / 604 | 199 | I225 L520 六列原签，c811a85b1df0 |
| MyOS2:210:U210-01 | 维持技术待证 | 维持技术待证 | 521 / 605 | 200 | OD210 /new_technical_gaps/0 L187，dc942d988a7c，I225 e6389f4b1488 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-01 | 维持已闭 | 维持已闭 | 522 / 606 | 201 | I225 L522 六列原签，280bc3bc4e66 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-02 | 维持已闭 | 维持已闭 | 523 / 607 | 202 | I225 L523 六列原签，2235555754d0 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-03 | 维持已闭 | 维持已闭 | 524 / 608 | 203 | I225 L524 六列原签，0643ccd35e77 |
| MyOS2:211:U211-01 | 维持技术待证 | 维持技术待证 | 525 / 609 | 204 | OD211 /new_technical_gap L201，21e8c5561356，I225 7820617ebd5b |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-01 | 维持已闭 | 维持已闭 | 526 / 610 | 205 | I225 L526 六列原签，6b70830728ca |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-02 | 维持已闭 | 维持已闭 | 527 / 611 | 206 | I225 L527 六列原签，37ca3df24906 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-03 | 维持已闭 | 维持已闭 | 528 / 612 | 207 | I225 L528 六列原签，6edf545b6575 |
| MyOS2:212:U212-01 | 维持技术待证 | 维持技术待证 | 529 / 613 | 208 | OD212 /new_technical_gap L505，619b032fd771，I225 c4164d3234d2 |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-01 | 维持已闭 | 维持已闭 | 530 / 614 | 209 | I225 L530 六列原签，c8e7fff622db |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-02 | 维持已闭 | 维持已闭 | 531 / 615 | 210 | I225 L531 六列原签，20840c5520b2 |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-03 | 维持已闭 | 维持已闭 | 532 / 616 | 211 | I225 L532 六列原签，57df9a17e575 |
| MyOS2:213:U213-01 | 维持技术待证 | 维持技术待证 | 533 / 617 | 212 | OD213 /new_technical_gap L1976，3bf4e4068767，I225 218f24ef1648 |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-01 | 维持已闭 | 维持已闭 | 534 / 618 | 213 | I225 L534 六列原签，da2313656fd1 |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-02 | 维持已闭 | 维持已闭 | 535 / 619 | 214 | I225 L535 六列原签，d948bf3e9ca7 |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-03 | 维持已闭 | 维持已闭 | 536 / 620 | 215 | I225 L536 六列原签，c7c4911dec78 |
| MyOS2:214:U214-01 | 维持技术待证 | 维持技术待证 | 537 / 621 | 216 | OD214 /new_technical_gap/gates L3200，7c7ff8eb5892，I225 5a5dd7bcc2c4 |
| CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-01 | 维持已闭 | 维持已闭 | 538 / 622 | 217 | I225 L538 六列原签，7c32fcc0bc11 |
| CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-02 | 维持已闭 | 维持已闭 | 539 / 623 | 218 | I225 L539 六列原签，fe0ca8dfc8da |
| MyOS2:215:U215-01 | 维持技术待证 | 维持技术待证 | 540 / 624 | 219 | D215 /new_technical_gap/gate L4917，694ff0864d25，I225 201febda6fc5 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-01 | 维持已闭 | 维持已闭 | 541 / 625 | 220 | I225 L541 六列原签，ebc56deb54dc |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-02 | 维持已闭 | 维持已闭 | 542 / 626 | 221 | I225 L542 六列原签，b945e2e86c0b |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-03 | 维持已闭 | 维持已闭 | 543 / 627 | 222 | I225 L543 六列原签，5959ecab59a6 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-04 | 维持已闭 | 维持已闭 | 544 / 628 | 223 | I225 L544 六列原签，aa4421c270b5 |
| MyOS2:216:U216-01 | 维持技术待证 | 维持技术待证 | 545 / 629 | 224 | D216 /new_technical_gap L3735，f5251389869a，I225 6245894bcbab |
| CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-01 | 维持已闭 | 维持已闭 | 546 / 630 | 225 | I225 L546 六列原签，2b17d1150eb2 |
| CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-02 | 维持已闭 | 维持已闭 | 547 / 631 | 226 | I225 L547 六列原签，0b080dbc05ca |
| MyOS2:217:U217-01 | 维持技术待证 | 维持技术待证 | 548 / 632 | 227 | D217 /new_technical_gap L117，7bfa733e546e，I225 e2d7a9f90d43 |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-01 | 维持已闭 | 维持已闭 | 549 / 633 | 228 | I225 L549 六列原签，47a4caf71298 |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-02 | 维持已闭 | 维持已闭 | 550 / 634 | 229 | I225 L550 六列原签，d8e026325b18 |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-03 | 维持已闭 | 维持已闭 | 551 / 635 | 230 | I225 L551 六列原签，7272587c4060 |
| MyOS2:218:U218-01 | 维持技术待证 | 维持技术待证 | 552 / 636 | 231 | D218 /new_technical_gap L461，4f0134a95f8c，I225 b5826f4ac1c3 |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-01 | 维持已闭 | 维持已闭 | 553 / 637 | 232 | I225 L553 六列原签，e390315f4710 |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-02 | 维持已闭 | 维持已闭 | 554 / 638 | 233 | I225 L554 六列原签，45dc239966e7 |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-03 | 维持已闭 | 维持已闭 | 555 / 639 | 234 | I225 L555 六列原签，5f9519b16861 |
| MyOS2:219:U219-01 | 维持技术待证 | 维持技术待证 | 556 / 640 | 235 | D219 /new_technical_gap L469，c4fbd28055fc，I225 8a9d1e11d1a9 |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-01 | 维持已闭 | 维持已闭 | 557 / 641 | 236 | I225 L557 六列原签，13cb3643043c |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-02 | 维持已闭 | 维持已闭 | 558 / 642 | 237 | I225 L558 六列原签，d2106e5acdf2 |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-03 | 维持已闭 | 维持已闭 | 559 / 643 | 238 | I225 L559 六列原签，09e9abde1759 |
| MyOS2:220:U220-01 | 维持技术待证 | 维持技术待证 | 560 / 644 | 239 | D220 /new_technical_gap L118，1f37f2fb67bd，I225 2472e425b7db |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-01 | 维持已闭 | 维持已闭 | 561 / 645 | 240 | I225 L561 六列原签，4e9c8bf3b005 |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-02 | 维持已闭 | 维持已闭 | 562 / 646 | 241 | I225 L562 六列原签，f201017191be |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-03 | 维持已闭 | 维持已闭 | 563 / 647 | 242 | I225 L563 六列原签，cf5f583b2c0b |
| MyOS2:221:U221-01 | 维持技术待证 | 维持技术待证 | 564 / 648 | 243 | D221 /new_technical_gap L302，f2f9f8742b97，I225 3f1b6ac3be57 |
| CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221::R221-01 | 维持已闭 | 维持已闭 | 565 / 649 | 244 | I225 L565 六列原签，43b5114dddb3 |
| CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221::R221-02 | 维持已闭 | 维持已闭 | 566 / 650 | 245 | I225 L566 六列原签，a17deaa5d314 |
| MyOS2:222:U222-01 | 维持技术待证 | 维持技术待证 | 567 / 651 | 246 | D222 /new_technical_gap L367，83d85f2133a7，I225 33ee07b188c1 |
| CORE-KERNEL-PCI-FUNCTION-COORDINATES-222::R222-01 | 维持已闭 | 维持已闭 | 568 / 652 | 247 | I225 L568 六列原签，2633da2f987a |
| MyOS2:223:U223-01 | 维持技术待证 | 维持技术待证 | 569 / 653 | 248 | D223 /new_technical_gap L395，7aa15f6b03a5，I225 e784e9c7964b |
| CORE-KERNEL-PENDING-SIGNAL-SELECTION-223::R223-01 | 维持已闭 | 维持已闭 | 570 / 654 | 249 | I225 L570 六列原签，d49d1fdd7eed |
| MyOS2:224:U224-01 | 维持技术待证 | 维持技术待证 | 571 / 655 | 250 | D224 /new_technical_gap L416，6e3d503a5491，I225 0dd86952f6fc |
| CORE-KERNEL-FAT-FIRST-CLUSTER-FIELDS-224::R224-01 | 维持已闭 | 本次签闭 | 572 / 656 | 251 | I225 L572 六列原签，a9e357aad04a |
| MyOS2:225:U225-01 | 维持技术待证 | 本批新增技术待证 | 573 / 657 | 252 | D225 /new_technical_gap L40，f7ae2f8afa7d，I225 d889b10bc4a8 |
| CORE-KERNEL-SIGNAL-MASK-WORD-EDITS-225::R225-01 | 本次签闭 | 本批新增开放文档 | 574 / 658 | 253 | M226 L96、100–124，T226 L104–115，FIRST225 与 D225 L31–34、40、370–377，I225 bff80e67227d |
| MyOS2:226:U226-01 | 本批新增技术待证 | 本批作者首登 | — | 43 | FIRST226 f87e69af1a46、D226 L43、331–336。六份有界图见证，指定构建与同一池有序原证待取 |
| CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226::R226-01 | 本批新增开放文档 | 本席首登 | — | 本审 | M226 L63、T226 L121 的 FIRST226 L2–22 与全文摘要错配 |
| CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226::R226-02 | 本批新增开放文档 | 本席首登 | — | 本审 | D226 L49 中 D225 L377 的七键签署对象与时间标量精确键错配 |


## 来源、阅读与用量

以下 52 份首登文件的相对路径共同前缀为 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/。各表列实际复开的签字段行。D225 在 L377 的对象和时标按 R226-02 分开取值。

| 件 / 固定提交 | 共同前缀下的路径 | Blob / 文件 SHA | 实有签字段物理行 |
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
| D225 / edd14796a535 | kernel-signal-mask-word-edits-225/deferred-findings.yaml | 44f958b07364 / b84050d1fb73 | 377 |

28 项规范覆盖 16 项项目材料、MA 1.1-r10.359 共用全文和配套、Mne 指定部分。实读记录 13 段，各段均在原生返回后另次确认，末段返回事件 107、确认返回事件 112。三份同轮发行原件分别从实际 lead 读取，逐段原生返回原字节已核同。

| 材料与发布版本 | 实际物理行／原生返回事件 | Blob / 文件 SHA |
| --- | --- | --- |
| C296 189fa8eb9d48 | L1–140 @138，L141–306 @143，L307–496 @148，L497–701 @153，L702–742 @159 | 2fe26b963206 / 15ef178cf8fd |
| AD225 189fa8eb9d48 | L1–174 @164，L175–330 @169，L331–508 @174，L509–692 @202，L693–763 @207 | 5e72aa415134 / bd0f20c8d539 |
| K225 189fa8eb9d48 | L1–175 @159 | f5a1125cdb08 / 45b7a4cbda89 |


| 项 | 规范材料（相对路径或包内件） | 亲读物理行 | 原文件 SHA |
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
| 26 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/07-review-kit.tar.gz 内件 README.md | 1–19 | 2022395d8ee4 |
| 27 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/07-review-kit.tar.gz 内件 archive/agent-guidance/norm-candidates/README.md | 1–94 | 8a04c2610fe0 |
| 28 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/07-review-kit.tar.gz 内件 FULL-RULES.md | 1–572 | c875594cc212 |

六个成品逐一解析其 inputs_read、source_versions、source_ranges 及实际消费索引，逐窗重切物理原字节。每个已列窗口的大小、LF、CR、TAB 与含尾摘要均已核同。R226-01 来自正文与窗口索引间的冲突，R226-02 来自精确键与值类型间的冲突。

| 件 | 本件来源数 | 独立物理窗记录 | 消费索引内引用数 | 规范或本件实用处 |
| --- | --- | --- | --- | --- |
| M | 56 | 142 | 143 | 实际 G00、跨件签署、旧 M、D 冻结和首登 |
| T | 28 | 95 | 89 | 字段类型、两路表、定义门、旧 T 及原门 |
| A | 12 | 59 | 27 | C 表达式、夹具及十边九案 |
| B | 12 | 59 | 27 | 人数阈值、实际箭头及九案属性 |
| D | 85 | 2715 | 4 | 190 个签词、75 个首门与六样本 |
| E | 72 | 403 | 324 | 短引、两图样本、签时及原物数值 |

P1 已扫六件、作者实发评论、作者摘要及本审原件的私径和连续长串。P2/P6 重切七槽。P3 核分支、父提交、旧树及金丝雀。P4 和 P11 核旧题整词与源码实用原窗。P5 将构建选体保留为候选。P7/P8 重开具名原门与六列签词。P10 直接解析 Markdown、YAML、DOT。P12 按候选、实取、零取、取次、字段读写分别复算。完整本地 P9 及项目运行均为 NOT_RUN。

P13 取已发生的原生用量样本。作者两笔数据从 E L35、M L42 实发字段复开，本席样本来自本席原生 token_count。输入含缓存，输出含推理。

| 签署人／消费件 | 事件／UTC | 输入／缓存／输出／推理／合计 | 单次输入峰值／上下文窗 | 原事件 SHA |
| --- | --- | --- | --- | --- |
| EXEC-86 · E L35 | 443 / 2026-12-20T15:21:30.726Z | 14903637/14522070/60471/11790/14964108 | 380663 / 475000 | fdf37fe6e5cb |
| EXEC-86 · M L42 | 471 / 2026-12-20T15:22:36.682Z | 16053686/15668059/64756/12589/16118442 | 384640 / 475000 | 869bf255213f |
| REVIEW-226 · 本审 | 740 / 2026-12-20T15:44:48.945Z | 12791265/12371140/51821/9108/12843086 | 238511 / 258400 | b7be9bab53ee |

本件交 MYOS2-A-X17 核验采纳。226 裁定、检查点及 227 合同由 X17 同轮发表并完成 G04 后计本窗 1/5、换代 6/20、X17=6。230 批收尾回读后按授权停点等 Owner 另令。

独审签署　MYOS2-LEAD-002-CODEX-REVIEW-226　01a29411-bec4-7130-8899-755562716f67　gpt-6.2-astra / max　UNATTESTED　2026-12-20T23:44:52.419+08:00（上海）。
