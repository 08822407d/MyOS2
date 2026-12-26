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
- agent-workspace/lead/MYOS2-LEAD-002/294-kernel-fat-first-cluster-fields-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/kernel-fat-first-cluster-fields.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/kernel-fat-first-cluster-fields-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/evidence.md
open_questions:
- R224-01 逐字段补正 T L38、E L36–37 和 E L408 的冻结时标来源，以 D L417、T L39 的实发签名原行绑定每个消费字段。T L181
  对后成形 E 的指引须标明导航身份。另一具名独审重开旧件和增补，核真实时序、原行字节与逐件出处后方可签闭。
- 74 项技术待证保留各自首登原门。MyOS2:224:U224-01 需 Owner 另授指定构建、同一条目及私有对象的非敏感有序原证，并由另一具名实例核实后重开。
followup_id: CORE-KERNEL-FAT-FIRST-CLUSTER-FIELDS-224
role_instances:
  coordinator:
    task_id: 01a291e4-a608-7b33-b178-45ff34624829
    canonical: MYOS2-A-X17
    client_model: gpt-6.3-astra
    client_effort: ultra
    backend_attestation: UNATTESTED
  author:
    task_id: 01a293a2-fa5b-78f0-974c-870a76ac0865
    canonical: MYOS2-LEAD-002-CODEX-EXEC-84
    client_model: gpt-6.2-sol
    client_effort: max
    backend_attestation: UNATTESTED
  review:
    task_id: 01a293b4-afe2-7703-b02f-032955559976
    canonical: MYOS2-LEAD-002-CODEX-REVIEW-224
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
  design:
    task_id: 01a293c0-a569-7ae1-9886-b2daa0950e78
    canonical: MYOS2-LEAD-002-CODEX-DESIGN-225
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
author: MYOS2-LEAD-002-CODEX-EXEC-84
independent_review_by: MYOS2-LEAD-002-CODEX-REVIEW-224
successor_design_by: MYOS2-LEAD-002-CODEX-DESIGN-225
published_by: MYOS2-A-X17
reviewed_exec_short12: 1031eea0aeac
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
author_P6: 6/6/0
independent_recheck_P6: 6/6/0
independent_report_sha256_short12: ad0304d79eaf
designed_contract_sha256_short12: e20759d300f3
D00:
- R224-01
closed_items:
- R223-01
actual_exec_G04: PASS
lead_G04_at_publication: PENDING_POST_PUBLICATION
full_local_P9: NOT_RUN
---

# 第224批独立技术裁定与主线采纳

第 224 批八案的有界首簇计算通过。两图各 72/36/36/36，三案各 27/13/14/13。18 次目录项写覆盖 48 字节，36 字节变化。P6 独核 6/6/0。签闭 R223-01 与 D00-223。正式文档退回 R224-01，T 和 E 所列前件冻结时刻缺本件可重开的签名行。审后 113 项文档已闭、1 项开放、74 项技术待证，共 188 项。

本席具名原件供 MYOS2-A-X17 核验采纳。

MYOS2-LEAD-002-CODEX-EXEC-84 已完成本人 G04 并 STOP_WRITING。[唯一作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7887790855)

技术裁定原文由 MYOS2-LEAD-002-CODEX-REVIEW-224 提交。MYOS2-A-X17 核验版本、署名及范围后采纳。MYOS2-LEAD-002-CODEX-DESIGN-225 提交[后继合同](../295-kernel-signal-mask-word-edits-contract.md)。

以下为独审原件，SHA-256 短12 为 `ad0304d79eaf`。

---
task_id: "MYOS2-LEAD-002-CORE-CHECK-01"
track_id: "MYOS2-LEAD-002"
followup_id: "CORE-KERNEL-FAT-FIRST-CLUSTER-FIELDS-224"
batch: 224
record_type: "signed_independent_review"
evidence_class: "固定源码、冻结执行对象、首登原门和具名原件直接回读"
produced_by: "gpt-6.2-astra"
reviewed_by: "MYOS2-LEAD-002-CODEX-REVIEW-224"
reviewer_task_id: "01a293b4-afe2-7703-b02f-032955559976"
client_model: "gpt-6.2-astra"
client_reasoning_effort: "max"
model_per_owner: "gpt-6.2-astra / max"
backend_attestation: "UNATTESTED"
subscription: "existing_only"
date: "2026-12-20T21:59:10.227+08:00"
date_timezone: "Asia/Shanghai"
base_snapshot: "refs/remotes/origin/time @ a039d9803ade"
reviewed_exec: "1031eea0aeac"
exec_parent: "f87b6085b1a0"
released_lead: "030112e58c5a"
phase: 2
status: "final"
technical_acceptance: "PASS_BOUNDED_SOURCE_MODEL"
formal_acceptance: "RETURN_DOCUMENTATION"
D00: ["R224-01"]
closed_items: ["R223-01"]
author_P6: "6/6/0"
recheck_P6: "6/6/0"
P1: 0
full_local_P9: "NOT_RUN"
project_runtime: "NOT_RUN"
open_questions: ["R224-01 逐字段补正 T L38、E L36–37 和 E L408 的冻结时标来源，以 D L417、T L39 的实发签名原行绑定每个消费字段。T L181 对后成形 E 的指引须标明导航身份。另一具名独审重开旧件和增补，核真实时序、原行字节与逐件出处后方可签闭。","74 项技术待证保留各自首登原门。MyOS2:224:U224-01 需 Owner 另授指定构建、同一条目及私有对象的非敏感有序原证，并由另一具名实例核实后重开。"]
inputs_read: ["agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/MANIFEST.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/kernel-fat-first-cluster-fields.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/kernel-fat-first-cluster-fields-paths.dot","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/evidence.md","agent-workspace/lead/MYOS2-LEAD-002/294-kernel-fat-first-cluster-fields-contract.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PENDING-SIGNAL-SELECTION-223-review.md","agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-20-pending-signal-selection223-reviewed-fat-first-cluster-fields224.md","agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md","agent-workspace/README.md","agent-workspace/conventions.md","agent-workspace/tasks/00-gpt-task-protocol-v2.md","agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md","agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md","agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md","agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md","agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md","agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md","agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md","agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md","agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md","agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md","agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md","agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md","reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/06-independent-design/49-common-guidance-1.1-r10.359-release.md","reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/04-pack.md","reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/05-distribution.md","current/behavior-guidance-entry.md","agent-guidance/model-registry.md","README.md","commands/receive-mnemosyne-handoff.md","current/human-approved-spec.md","notes/registries/project-research-display-name-registry-v0.1.md","reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/07-review-kit.tar.gz","Owner 原生授权及最新登记后决","224 本人实派绑定","224 本人 28 项逐段确认原账","224 本人首次 G00 复核","223 裁定、检查点、294 合同同轮发表读回","mykernel/scripts/options_flags.cmake","mykernel/debug/panic.c","MyOS2:224:U224-01 首次登记原笔","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-lookup-callback-34/evidence.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-fat-superblock-binding-38/evidence.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-fat-directory-mutation-57/fat-directory-mutation.md","agent-workspace/lead/MYOS2-LEAD-002/257-kernel-fat-alias-checksum-contract.md","agent-workspace/lead/MYOS2-LEAD-002/288-kernel-fat-mode-attrs-contract.md","mykernel/include/linux/fs/fat.h","mykernel/fs/fat/namei_vfat.c","mykernel/fs/fat/myos_fat32.c","mykernel/fs/fat/myos_fat32_namei.c","mykernel/include/uapi/linux/msdos_fs.h","mykernel/include/uapi/asm-generic/int-ll64.h","mykernel/include/uapi/linux/types.h","mykernel/include/linux/fs/fs.h","mykernel/include/linux/kernel/types.h","mykernel/include/uapi/asm-generic/posix_types.h","mykernel/include/linux/kernel/asm-generic/int-ll64.h","mykernel/include/linux/fs/fat32.h","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/kernel-pending-signal-selection-paths.dot","mykernel/lock_IPC/signal/signal.c","mykernel/lock_IPC/signal/signal_types.h","mykernel/include/uapi/asm-generic/signal.h","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/evidence.md","agent-workspace/lead/MYOS2-LEAD-002/293-kernel-pending-signal-selection-contract.md","mykernel/sched/task/task_types.h","mykernel/sched/task/pid_const.h","mykernel/arch/x86_64/include/asm/uapi_bitsperlong.h","mykernel/lock_IPC/lock_ipc_type_declaration.h","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-FUNCTION-COORDINATES-222-review.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-integer-rounding-177/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bit-rotation-sign-extension-178/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-device-number-fields-181/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-cache-settings-199/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-count-page-orders-201/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fs-type-registry-206/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-mode-attrs-218/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/deferred-findings.yaml","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-LIST-RANGE-DEQUEUE-216-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-HEADER-FIELDS-217-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-MODE-ATTRS-218-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-UID-GID-PROJECTIONS-219-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-NICE-PRIORITY-SCALES-220-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221-review.md"]
source_range_basis: "从一计物理行，范围含两端，短摘要含原行尾。"
---

# 第 224 批具名独审 · FAT32 短目录项首簇字段

第 224 批八案的有界首簇计算通过。两图各 72/36/36/36，三案各 27/13/14/13。18 次目录项写覆盖 48 字节，36 字节变化。P6 独核 6/6/0。签闭 R223-01 与 D00-223。正式文档退回 R224-01，T 和 E 所列前件冻结时刻缺本件可重开的签名行。审后 113 项文档已闭、1 项开放、74 项技术待证，共 188 项。

## 原令、实派与执行原件

Owner 在 X17 原生轮 01a29243-74e3-7e83-8d01-99d330fcbf12 授权 221–230，后决核至 01a292e0-9c08-7712-8a1e-d523b46a25ff。工作令第 31 条适用。MYOS2-A-X17（01a291e4-a608-7b33-b178-45ff34624829，gpt-6.3-astra / ultra）唯一协调及发表。294 合同设计 MYOS2-LEAD-002-CODEX-DESIGN-224，01a29395-398c-7671-835b-46c6983bcd6b，gpt-6.2-astra / max。EXEC-84 为 01a293a2-fa5b-78f0-974c-870a76ac0865，gpt-6.2-sol / max。本人 MYOS2-LEAD-002-CODEX-REVIEW-224，01a293b4-afe2-7703-b02f-032955559976，gpt-6.2-astra / max，各席后台 UNATTESTED。本人派单摘要 83fb0506d0c0。

本人实读 28 项共 13 段，含项目 16 项、MA 1.1-r10.359 与 Mne 适用段。末段原生返回 97，另次确认 102，读账 fc2711a7a1d0。同轮 lead 030112e58c5a 上三份原文逐行核至末行，见下表。EXEC-84 的导读末段原生返回 96、确认 101。三件全文后下一独立工具调用为作者首次 G00，原生 166，返回 206。表内原生序号零起。

| 实发件 | 行数 | SHA-256 短12 | 本席完整返回 | 作者完整返回 |
| --- | --- | --- | --- | --- |
| [C294](https://github.com/08822407d/MyOS2/blob/030112e58c5a/agent-workspace/lead/MYOS2-LEAD-002/294-kernel-fat-first-cluster-fields-contract.md) | 736 | 231eb994b5f5 | 124/129/134 | 115/120/125/130 |
| [AD223](https://github.com/08822407d/MyOS2/blob/030112e58c5a/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PENDING-SIGNAL-SELECTION-223-review.md) | 747 | 634155be48f0 | 139/144/149/154/172 | 142/147/152/157/162 |
| [K223](https://github.com/08822407d/MyOS2/blob/030112e58c5a/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-20-pending-signal-selection223-reviewed-fat-first-cluster-fields224.md) | 174 | 7b64a62dd01b | 172 | 137 |

作者 G00 为上海 2026-12-20T21:29:49+08:00。结果目录为空，发表锁空闲，四分支 lead/exec/time/direct master 的提交为 030112e58c5a、f87b6085b1a0、a039d9803ade、265f8a5a04cd，对应 2061/2668/1107/1256 个非树项。执行提交 1031eea0aeac 的唯一父为 f87b6085b1a0。2668 个原路径、模式和对象逐项保留，新增六件至 2674。执行原件共 2711752 B，与作者、发表候选以及两份 G04 的固定 Contents、活动 Contents 和 API Blob 一致。D 两套 Contents 均按各自 ref 补核 raw 原字节。

X17 在 2026-12-20T21:45:17+08:00 取 G04，作者另取于 2026-12-20T21:46:13+08:00，于 2026-12-20T21:46:39.660+08:00 签 READY_FOR_MAINLINE_REVIEW / STOP_WRITING。作者 G04 摘要 01c1247ae8e6，停笔原笔 9f55128037c9。G00 与两份 G04 的 PR16/17 正文长分别为 65532/65507 个 UTF-16 单位。PR16 评论 61、行评 0、评审 1。PR17 评论从 449 至 450，行评 0、评审 30，末次评论页 100/100/100/100/50/0。分页均核至空页，既有讨论和评审的身份、正文及时间原字段一致。唯一正项和零命中项从 677/1547 至 678/1546。[作者唯一回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7887790855)

| 成品 | B/LF/CR/TAB | Git Blob 短12 | SHA-256 短12 | 本件版本数 / 声明行窗数 / 核过的行窗引用次数 |
| --- | --- | --- | --- | --- |
| [M](https://github.com/08822407d/MyOS2/blob/1031eea0aeac/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/MANIFEST.md) | 44563/127/0/0 | cbfb70d560c9 | 7a602be140ea | 54/59/68 |
| [T](https://github.com/08822407d/MyOS2/blob/1031eea0aeac/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/kernel-fat-first-cluster-fields.md) | 53458/187/0/0 | c2f37aa85d85 | a4dc728b4cf8 | 26/137/139 |
| [A](https://github.com/08822407d/MyOS2/blob/1031eea0aeac/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/facts-and-boundaries.yaml) | 324242/154/0/0 | b3039cec8ecd | c3a620e3bc2a | 22/145/1282 |
| [B](https://github.com/08822407d/MyOS2/blob/1031eea0aeac/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/kernel-fat-first-cluster-fields-paths.dot) | 370092/175/0/0 | 467724c2489a | f6c63a606845 | 22/147/1300 |
| [D](https://github.com/08822407d/MyOS2/blob/1031eea0aeac/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/deferred-findings.yaml) | 1593474/417/0/0 | 03eb91bfa6d5 | 1610699ef7b1 | 68/2332/6287 |
| [E](https://github.com/08822407d/MyOS2/blob/1031eea0aeac/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/evidence.md) | 325923/410/4/16 | b7ce3b611efc | 97113776295e | 25/390/1517 |

每个明列的来源和行窗都从固定字节重算过。检查还覆盖正文、DOT 属性及 Markdown 中另存的结构化见证。下列逐字段核验给出冻结时标三处消费关系的例外。

## 有界源码与八案

题设限定两项完整有效、各 32 字节，涉及的私有 inode 对象稳定、有效且与短项分离，x86_64、小端、8 位字节、16 位无符号半字、32 位 int、LP64。目录项 0 与 1 各以 0x20+j、0x60+j 预置。再向选定项写入夹具给定的旧字段。F/W/R 三个入口和最后一次 N L74 是书面对照。[C294 L189–210](https://github.com/08822407d/MyOS2/blob/030112e58c5a/agent-workspace/lead/MYOS2-LEAD-002/294-kernel-fat-first-cluster-fields-contract.md#L189-L210) [U L171–194](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/linux/msdos_fs.h#L171-L194) [N L74](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/fat/myos_fat32_namei.c#L74)

| 字段 | 项内范围 | 宽度 | U 定义行 |
| --- | --- | --- | --- |
| name | 0–10 | 11 | 172 |
| attr | 11 | 1 | 174 |
| lcase | 12 | 1 | 176 |
| ctime_cs | 13 | 1 | 178 |
| ctime | 14–15 | 2 | 180 |
| cdate | 16–17 | 2 | 182 |
| adate | 18–19 | 2 | 184 |
| starthi | 20–21 | 2 | 186 |
| time | 22–23 | 2 | 188 |
| date | 24–25 | 2 | 188 |
| start | 26–27 | 2 | 188 |
| size | 28–31 | 4 | 192 |

非 __CHECKER__ 候选把 __le16、__le32 落到 unsigned short、unsigned int。u64 落到 unsigned long long，GNUC 路径中的 loff_t 为 signed long long。F 使用已给定的 de 和非负 int cluster。H L289 将右式先转 16 位写低字，L290 对 int 右移 16 后写高字，V L191 将 int 0 写给 size。V L153、176 属于上游导航。[LT L25–34](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/linux/types.h#L25-L34) [U64 L20–34](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/int-ll64.h#L20-L34) [I64 L21](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/int-ll64.h#L21) [F L108–110](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fat32.h#L108-L110) [FS L582](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L582) [TY L61–63](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/types.h#L61-L63) [PXT L89](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/posix_types.h#L89) [H L287–291](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fat.h#L287-L291) [V L190–191](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/fat/namei_vfat.c#L190-L191)

W L401 从有效 buf 和 u64 元素下标求 fdentry。L404 的 i_size 转为 __le32。L405 先将 0xffff 转为 u64，再取低字并窄化。L406 将原高字提升为 int 与 0xf000 相与，再转换至 u64 与右移后的 first_cluster 按位或，最后窄化。R 从既有短项直接供给公共读回。N L74 对两个半字各作 int 提升，左移、或和 0x0fffffff 掩码均在 int 范围，最后将非负值写入 u64 私有字段。所有实读高字均小于 0x8000。两个操作数以数据依赖核算，语句仅一次私有赋值。[W L383–411](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/fat/myos_fat32.c#L383-L411) [N L14–96](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/fat/myos_fat32_namei.c#L14-L96) [F L106–110](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fat32.h#L106-L110)

第一路从声明及右式求值。第二路用 64 个原始字节和小端位权独立求值。依次抽取 start 的低、高字节，starthi 的低字节及高字节低四位，以 1、256、65536、16777216 加权得同一回读值。全部八案逐字节比较完整前后数组。绝对槽号为项内偏移加 32×下标。

| 案 / 入口下标 | 原高 / 低 / 大小 | 终高 / 低 / 大小 | 移位或的 int / 掩后 u64 | 赋值绝对槽 | 实变绝对槽 | time/date 字节 | 另一项 | 64 B 原 / 终短摘要 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| C01 / F0 | 2034 / bbaa / 12345678 | 0000 / 0000 / 00000000 | 00000000 / 00000000 | 20 21 26 27 28 29 30 31 | 20 21 26 27 28 29 30 31 | 36 37 38 39 | 1，32 B 全同 | 5208ffe1ad34 / f060e3a0f566 |
| C02 / F1 | 0234 / abcd / 00000000 | 0000 / ffff / 00000000 | 0000ffff / 0000ffff | 52 53 58 59 60 61 62 63 | 52 53 58 59 | 76 77 78 79 | 0，32 B 全同 | 132986663a97 / 4ed74fa4440e |
| C03 / F1 | 4234 / abcd / 01020304 | 0001 / 0000 / 00000000 | 00010000 / 00010000 | 52 53 58 59 60 61 62 63 | 52 53 58 59 60 61 62 63 | 76 77 78 79 | 0，32 B 全同 | 4a0e08fc4c72 / 14894d9f1308 |
| C04 / W0 | 23ab / 12ab / 01020304 | 2123 / 4567 / 00012345 | 21234567 / 01234567 | 20 21 26 27 28 29 30 31 | 20 21 26 27 28 29 30 31 | 36 37 38 39 | 1，32 B 全同 | 2c18da7d26c5 / fb2c8759d1e9 |
| C05 / W0 | 53ab / 12ab / 01020304 | 5123 / 4567 / 00012345 | 51234567 / 01234567 | 20 21 26 27 28 29 30 31 | 20 21 26 27 28 29 30 31 | 36 37 38 39 | 1，32 B 全同 | 3ad5aadc2dc8 / 2007ad8d1401 |
| C06 / W1 | 0123 / 4567 / 00012345 | 0123 / 4567 / 00012345 | 01234567 / 01234567 | 52 53 58 59 60 61 62 63 | ∅ | 76 77 78 79 | 0，32 B 全同 | 00b841cf74a9 / 00b841cf74a9 |
| C07 / R1 | 0123 / 4567 / 10203040 | 0123 / 4567 / 10203040 | 01234567 / 01234567 | ∅ | ∅ | 76 77 78 79 | 0，32 B 全同 | 726dff6d9561 / 726dff6d9561 |
| C08 / R1 | 5123 / 4567 / 10203040 | 5123 / 4567 / 10203040 | 51234567 / 01234567 | ∅ | ∅ | 76 77 78 79 | 0，32 B 全同 | 3bb37a27dc44 / 3bb37a27dc44 |

| 案 | 实际语句 | 左值 | 左值旧 / RHS / 窄化结果（十六进制） | RHS 类型 | 小端原 → 终 | 写到 / 真变绝对槽 |
| --- | --- | --- | --- | --- | --- | --- |
| C01 | H L289 | start | bbaa / 0 / 0 | int | aa bb → 00 00 | 26 27 / 26 27 |
| C01 | H L290 | starthi | 2034 / 0 / 0 | int | 34 20 → 00 00 | 20 21 / 20 21 |
| C01 | V L191 | size | 12345678 / 0 / 0 | int | 78 56 34 12 → 00 00 00 00 | 28 29 30 31 / 28 29 30 31 |
| C02 | H L289 | start | abcd / ffff / ffff | int | cd ab → ff ff | 58 59 / 58 59 |
| C02 | H L290 | starthi | 234 / 0 / 0 | int | 34 02 → 00 00 | 52 53 / 52 53 |
| C02 | V L191 | size | 0 / 0 / 0 | int | 00 00 00 00 → 00 00 00 00 | 60 61 62 63 / ∅ |
| C03 | H L289 | start | abcd / 10000 / 0 | int | cd ab → 00 00 | 58 59 / 58 59 |
| C03 | H L290 | starthi | 4234 / 1 / 1 | int | 34 42 → 01 00 | 52 53 / 52 53 |
| C03 | V L191 | size | 1020304 / 0 / 0 | int | 04 03 02 01 → 00 00 00 00 | 60 61 62 63 / 60 61 62 63 |
| C04 | W L404 | size | 1020304 / 12345 / 12345 | loff_t / signed long long | 04 03 02 01 → 45 23 01 00 | 28 29 30 31 / 28 29 30 31 |
| C04 | W L405 | start | 12ab / 4567 / 4567 | u64 / unsigned long long | ab 12 → 67 45 | 26 27 / 26 27 |
| C04 | W L406 | starthi | 23ab / 2123 / 2123 | u64 / unsigned long long | ab 23 → 23 21 | 20 21 / 20 21 |
| C05 | W L404 | size | 1020304 / 12345 / 12345 | loff_t / signed long long | 04 03 02 01 → 45 23 01 00 | 28 29 30 31 / 28 29 30 31 |
| C05 | W L405 | start | 12ab / 4567 / 4567 | u64 / unsigned long long | ab 12 → 67 45 | 26 27 / 26 27 |
| C05 | W L406 | starthi | 53ab / 5123 / 5123 | u64 / unsigned long long | ab 53 → 23 51 | 20 21 / 20 21 |
| C06 | W L404 | size | 12345 / 12345 / 12345 | loff_t / signed long long | 45 23 01 00 → 45 23 01 00 | 60 61 62 63 / ∅ |
| C06 | W L405 | start | 4567 / 4567 / 4567 | u64 / unsigned long long | 67 45 → 67 45 | 58 59 / ∅ |
| C06 | W L406 | starthi | 123 / 123 / 123 | u64 / unsigned long long | 23 01 → 23 01 | 52 53 / ∅ |

C02→C03 的输入从 ffff 至 10000，低字回零、高字进一。C04 与 C05 的原高四位 2、5 分别保存在 2123、5123，N 的掩后值相同。C02 写四个原已为零的 size 字节，C06 三条赋值覆盖八个值未变的字节。C07 与 C08 的高字不同，两个已有项均无生产写入而各有一次 N L74 的私有赋值。共 18 次目录项赋值、48 字节受写、36 字节变化。选定项的 time/date 及各自相邻项完整保留。 [T L71–78](https://github.com/08822407d/MyOS2/blob/1031eea0aeac/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/kernel-fat-first-cluster-fields.md#L71-L78) [T L90–120](https://github.com/08822407d/MyOS2/blob/1031eea0aeac/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/kernel-fat-first-cluster-fields.md#L90-L120) [T L126–150](https://github.com/08822407d/MyOS2/blob/1031eea0aeac/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/kernel-fat-first-cluster-fields.md#L126-L150)

## 两张冻结图及各自的见证

| 边 | 尾 → 首 | 源行及实际动作 | B 真箭头 | 每图候选/实取/零取/取次 |
| --- | --- | --- | --- | --- |
| E1 | fresh_input → fresh_low | V190 调 H289，低字 | 58 | 8/3/5/3 |
| E2 | fresh_low → fresh_high | H290，高字 | 68 | 8/3/5/3 |
| E3 | fresh_high → ready | V191，大小零 | 78 | 8/3/5/3 |
| E4 | update_input → updated_size | W401 求地址，W404 写大小 | 88 | 8/3/5/3 |
| E5 | updated_size → updated_low | W405，低字 | 98 | 8/3/5/3 |
| E6 | updated_low → ready | W406，保留原高四位再写高字 | 108 | 8/3/5/3 |
| E7 | existing_input → ready | C294 既有项，生产写行空 | 118 | 8/2/6/2 |
| E8 | ready → two_words | N74，两个半字各读一次 | 128 | 8/8/0/8 |
| E9 | two_words → first_cluster | N74，掩码后一次私有写 | 138 | 8/8/0/8 |

| 案 | A 夹具 / 九格物理行 | B 夹具 / E1–E9 属性物理行 | 所取关系 | 每图四数 |
| --- | --- | --- | --- | --- |
| C01 | 40 / 50–58 | 50 / 59 69 79 89 99 109 119 129 139 | E1 E2 E3 E8 E9 | 9/5/4/5 |
| C02 | 41 / 60–68 | 51 / 60 70 80 90 100 110 120 130 140 | E1 E2 E3 E8 E9 | 9/5/4/5 |
| C03 | 42 / 70–78 | 52 / 61 71 81 91 101 111 121 131 141 | E1 E2 E3 E8 E9 | 9/5/4/5 |
| C04 | 43 / 80–88 | 53 / 62 72 82 92 102 112 122 132 142 | E4 E5 E6 E8 E9 | 9/5/4/5 |
| C05 | 44 / 90–98 | 54 / 63 73 83 93 103 113 123 133 143 | E4 E5 E6 E8 E9 | 9/5/4/5 |
| C06 | 45 / 100–108 | 55 / 64 74 84 94 104 114 124 134 144 | E4 E5 E6 E8 E9 | 9/5/4/5 |
| C07 | 46 / 110–118 | 56 / 65 75 85 95 105 115 125 135 145 | E7 E8 E9 | 9/3/6/3 |
| C08 | 47 / 120–128 | 57 / 66 76 86 96 106 116 126 136 146 | E7 E8 E9 | 9/3/6/3 |

两图均按真方向、候选起点、目标、取次、实际来源、实际语句和类型复核 72 格。未选格记录原因，实际来源和值均空，语句及写行列表为空。E7 实取为 1，生产写为 0。两图各 72/36/36/36，三案各 27/13/14/13。以下行号来自各自实际图。B 的箭头另见上表。

| 图 / 案 | D / E 见证行 | 夹具行 / 含尾短摘要 | 各格属性行 | 各格含尾短摘要 |
| --- | --- | --- | --- | --- |
| A C03 | 410 / 154 | 42 / 9767cd5cc8c1 | 70 71 72 73 74 75 76 77 78 | ca89b7708d1b 5cff32999163 334a64d80810 49b98691bdd8 a51090353c6b b577e7a41efe cb18bf746b82 7d34739fa3b0 b42836906931 |
| A C05 | 411 / 160 | 44 / 43b98d2a828b | 90 91 92 93 94 95 96 97 98 | 938fe3839c89 1da6c08e5c61 e81b1d8ee8c7 acb4fafe5c93 88413acc4d3c c5268ee6eeac fd596cd84ec9 e9da074b52ad e024aecab761 |
| A C08 | 412 / 166 | 47 / f795510b3ec0 | 120 121 122 123 124 125 126 127 128 | f5a6b8ab17b7 2f282e1496ee 6312882d4fcd 544a88f2beae 75b9736ed4ba 8f1b0f40cc2c 08eaaf5fe8b7 67eb5e05a6c4 cdf7ae513323 |
| B C03 | 413 / 172 | 52 / fe82ea7d6029 | 61 71 81 91 101 111 121 131 141 | ba75cd5bf936 166c4cff732d 6e9c75306464 9cb1ef4c2860 795d3595612a 1141f067a422 4aa9f5698e53 a72697262e31 369462b713ee |
| B C05 | 414 / 178 | 54 / bfb8e5675b8f | 63 73 83 93 103 113 123 133 143 | 31726a4fcab6 3c7ea9817c09 af0433639a37 cce7f4e889d9 d59d472129e2 c32640a6fde3 82f8aa5afcf8 e7e392018357 3f5bf2d53153 |
| B C08 | 415 / 184 | 57 / eb5c541ad210 | 66 76 86 96 106 116 126 136 146 | 3a8d20b29ab7 ba3680a682b5 0e194bedbf59 2e3c5190a8ca 21241b1a15de d58f3d0aa5ed 77cf09a04406 42ffc6d68e9a f5101116cb1e |

## 223 入口补正与 R223-01 签闭

从 C293 的八案原编号重建三字。同步集合为 4、5、7、8、11、31，掩码 0x400004d8。每次调用先求待选字与原屏蔽字 64 位反相的交，再按同步交优先取最低有效位的编号。私有零才进入共享。下表为独立计算，未实取的共享过滤不作部署事实。[C293 L212–219](https://github.com/08822407d/MyOS2/blob/d5076b113920/agent-workspace/lead/MYOS2-LEAD-002/293-kernel-pending-signal-selection-contract.md#L212-L219) [S L118–135](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.c#L118-L135) [S L211–218](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.c#L211-L218) [S L227–241](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.c#L227-L241)

| 案 | P / S / B（64 位原字） | 实取私有 / 实取共享过滤 | 返回 / 终点 | 取边 |
| --- | --- | --- | --- | --- |
| N01 | 0000000000000000 / 0000000000000000 / 8000000000000000 | 0000000000000000 / 0000000000000000 | 0 / no_candidate | 1 4 9 |
| N02 | 0000000000000802 / 0000000000000408 / 0000000000000000 | 0000000000000802 / 未取 | 2 / private_collect | 1 2 3 7 |
| N03 | 800000000000040a / 0000000000000010 / 0000000000000000 | 800000000000040a / 未取 | 4 / private_collect | 1 2 3 7 |
| N04 | 800000000000040a / 0000000000000010 / 0000000000000008 | 8000000000000402 / 未取 | 11 / private_collect | 1 2 3 7 |
| N05 | 800000000000040a / 0000000000000010 / 0000000000000408 | 8000000000000002 / 未取 | 2 / private_collect | 1 2 3 7 |
| N06 | 0000000000000200 / 80000000000000c2 / 7fffffffffffff3d | 0000000000000000 / 80000000000000c2 | 7 / shared_collect | 1 4 5 6 8 |
| N07 | 0000000000000000 / 80000000c0000000 / 7fffffffffffffff | 0000000000000000 / 8000000000000000 | 64 / shared_collect | 1 4 5 6 8 |
| N08 | 0000000040000002 / 8000000000000040 / 8000000040000042 | 0000000000000000 / 0000000000000000 | 0 / no_candidate | 1 4 9 |

每图八个 L1、四个已取 L4 和四个未取 L4。逐格核保留的原参数、类型、标签、原值和终点。新实取格各有 S L120 的 i、x 与指针类型，L121 的 int sig 及实际初写零，L123 和 L124 的地址赋值，L130 的两个解引用、反相、按位与及写 x。N02–N05 的 L4 无值、无本次初始化、无地址赋值、无读行。实取后 x=0 的格保留原字和零。私有/共享参数分别经 S L237 或 L240–241 到 L215，回落条件 L238。ST、TT 和 SIG 定位随格复核。L126–129 注释及随后择优/零返回的用途与本次操作分别登记。[S L120–124](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.c#L120-L124) [S L130](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.c#L130) [S L215](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.c#L215) [S L230–241](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.c#L230-L241) [ST L45](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal_types.h#L45) [ST L92](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal_types.h#L92) [TT L352–358](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/sched/task/task_types.h#L352-L358) [SIG L63–65](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/signal.h#L63-L65)

| 图·案·边 | 取次 | 旧属性行 / 短摘要 | 补正属性行 / 短摘要 | D / E 增补行 |
| --- | --- | --- | --- | --- |
| A N01 L1 | 1 | 48 / 476a78b2df11 | 132 / abdb5403f69b | 370 / 279 |
| A N01 L4 | 1 | 51 / fae48edbd5eb | 133 / 4dd207b091b8 | 371 / 283 |
| A N02 L1 | 1 | 58 / 2a39ce5e48c8 | 135 / 29d98fce896d | 372 / 287 |
| A N02 L4 | 0 | 61 / 42ed16cb9a6b | 136 / 0e81c4f9085f | 373 / 291 |
| A N03 L1 | 1 | 68 / 56932600a57a | 138 / a7ca83e2f26f | 374 / 295 |
| A N03 L4 | 0 | 71 / 4293606e6867 | 139 / 35b52d4f6e90 | 375 / 299 |
| A N04 L1 | 1 | 78 / cef65e420bf0 | 141 / 0b43e8aaff4d | 376 / 303 |
| A N04 L4 | 0 | 81 / c60649863af4 | 142 / 215453891833 | 377 / 307 |
| A N05 L1 | 1 | 88 / a656ed1f929b | 144 / b1d9b69234b1 | 378 / 311 |
| A N05 L4 | 0 | 91 / 651540c11be6 | 145 / 964b6c13b58d | 379 / 315 |
| A N06 L1 | 1 | 98 / 1588ce03a4da | 147 / 7e802347ea26 | 380 / 319 |
| A N06 L4 | 1 | 101 / 6fae47f06d9c | 148 / 6593152e7d22 | 381 / 323 |
| A N07 L1 | 1 | 108 / 09e32a06aec0 | 150 / 730dd9dab59b | 382 / 327 |
| A N07 L4 | 1 | 111 / 5d8fccd45887 | 151 / 8aaabc84940f | 383 / 331 |
| A N08 L1 | 1 | 118 / ecfbcdd3a891 | 153 / 24ea2175eeb1 | 384 / 335 |
| A N08 L4 | 1 | 121 / d7b06e3c5b93 | 154 / 591036a15361 | 385 / 339 |
| B N01 L1 | 1 | 58 / f988d278ece7 | 155 / 9d451e777748 | 386 / 343 |
| B N01 L4 | 1 | 88 / 68094e0731f7 | 165 / 1fdb4197ac2f | 387 / 347 |
| B N02 L1 | 1 | 59 / 88b33437882b | 156 / fcb3256d75db | 388 / 351 |
| B N02 L4 | 0 | 89 / c3746f30460a | 166 / 7b8fabe7adf0 | 389 / 355 |
| B N03 L1 | 1 | 60 / bf611ba23a52 | 157 / 1c4f8453015a | 390 / 359 |
| B N03 L4 | 0 | 90 / 4856a4bbfb4f | 167 / 143bc57b9258 | 391 / 363 |
| B N04 L1 | 1 | 61 / d25ba6db95a2 | 158 / 0e122272963f | 392 / 367 |
| B N04 L4 | 0 | 91 / c9f048b4e40f | 168 / 137c4c5c79a3 | 393 / 371 |
| B N05 L1 | 1 | 62 / 17a50d39830e | 159 / ca3df485921d | 394 / 375 |
| B N05 L4 | 0 | 92 / 02e39f00adf8 | 169 / 3f8071d07ed8 | 395 / 379 |
| B N06 L1 | 1 | 63 / 102b561a98aa | 160 / 443d012ad57c | 396 / 383 |
| B N06 L4 | 1 | 93 / 07a03aac3e69 | 170 / 3aaeac650b19 | 397 / 387 |
| B N07 L1 | 1 | 64 / e24fe1de8ad5 | 161 / 68cefc4eeb65 | 398 / 391 |
| B N07 L4 | 1 | 94 / a66d23759754 | 171 / 46df7004ccf5 | 399 / 395 |
| B N08 L1 | 1 | 65 / 0535de6431a7 | 162 / 46808422e045 | 400 / 399 |
| B N08 L4 | 1 | 95 / a63e703b7740 | 172 / b58a44471915 | 401 / 403 |

B223 真箭头 L57 的 private_fields → private_ready、L87 的 shared_fields → shared_ready，分别重开于 B224 L154 和 L164。旧、新按边各取 8/4/4/4/2/2/4/2/2 次。其余七种关系复用原图。两图各旧/新均为 72/32/40/32，三案均 27/12/15/12。六份样本各重开旧 D/E 的九格，逐格复核属性、方向、补正或沿用坐标。

| 图 / 案 | 旧 D 行与短摘要 | 旧 E 行与短摘要 | 本批 D/E | 九格旧行 | 九格补正/沿用行 | 四数 |
| --- | --- | --- | --- | --- | --- | --- |
| A N03 | 389 / c3ef25f82f5c | 184 / 4d2c2a1701ba | 403 / 243 | 68 69 70 71 72 73 74 75 76 | 138 69 70 139 72 73 74 75 76 | 9/4/5/4 |
| A N06 | 390 / 4d6f7d0ee40a | 192 / b42f294f8925 | 404 / 249 | 98 99 100 101 102 103 104 105 106 | 147 99 100 148 102 103 104 105 106 | 9/5/4/5 |
| A N08 | 391 / a9bdf58fa557 | 200 / ea9e00e62d5f | 405 / 255 | 118 119 120 121 122 123 124 125 126 | 153 119 120 154 122 123 124 125 126 | 9/3/6/3 |
| B N03 | 392 / 8893cbec1c4c | 208 / 1f03cccbde3d | 406 / 261 | 60 70 80 90 100 110 120 130 140 | 157 70 80 167 100 110 120 130 140 | 9/4/5/4 |
| B N06 | 393 / e9d7a17a6488 | 216 / d6920615467e | 407 / 267 | 63 73 83 93 103 113 123 133 143 | 160 73 83 170 103 113 123 133 143 | 9/5/4/5 |
| B N08 | 394 / 7edfa3909e8a | 224 / 3f38a95457cb | 408 / 273 | 65 75 85 95 105 115 125 135 145 | 162 75 85 172 105 115 125 135 145 | 9/3/6/3 |

本人签闭 CORE-KERNEL-PENDING-SIGNAL-SELECTION-223::R223-01 和 D00-223。上轮已签闭 R222-01 与 D00-222 的原门仍可在三处重开。[AD223 L270–308](https://github.com/08822407d/MyOS2/blob/030112e58c5a/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PENDING-SIGNAL-SELECTION-223-review.md#L270-L308) [D223 L365–387](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/deferred-findings.yaml#L365-L387) [E223 L227–299](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/evidence.md#L227-L299)

## 冻结时标的逐件出处与正式裁定

R224-01（本席首登，OPEN）限于报告对前件已签时刻的出典。T L38 给出 D_frozen_at，T L33 的 D 项仅登记 L42 的 R223_01_status。该原行没有冻结时标。E L36–37 分别给出 D_frozen_at、T_frozen_at，L408 复述两时标，E 的 inputs_read、source_versions、source_ranges（L31–33）均无 D224、T224 的版本和签名行。FIRST224 的时间早于 D、T。T L181 对后成形 E 的指引只能作为同套导航。[T L31–39](https://github.com/08822407d/MyOS2/blob/1031eea0aeac/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/kernel-fat-first-cluster-fields.md#L31-L39) [T L181](https://github.com/08822407d/MyOS2/blob/1031eea0aeac/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/kernel-fat-first-cluster-fields.md#L181) [D L42](https://github.com/08822407d/MyOS2/blob/1031eea0aeac/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/deferred-findings.yaml#L42) [E L31–39](https://github.com/08822407d/MyOS2/blob/1031eea0aeac/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/evidence.md#L31-L39) [E L408](https://github.com/08822407d/MyOS2/blob/1031eea0aeac/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/evidence.md#L408) [C294 L594–598](https://github.com/08822407d/MyOS2/blob/030112e58c5a/agent-workspace/lead/MYOS2-LEAD-002/294-kernel-fat-first-cluster-fields-contract.md#L594-L598)

| 消费字段 | 实发前件及精确键 | 签名物理行 | 原行 B/LF/CR/TAB | 原行 SHA-256 短12 | 上海冻结时间 |
| --- | --- | --- | --- | --- | --- |
| T L38 /D_frozen_at | D /author_signature/signed_at | [D L417](https://github.com/08822407d/MyOS2/blob/1031eea0aeac/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/deferred-findings.yaml#L417) | 290/1/0/0 | 0024dfcd7488 | 2026-12-20T21:41:06.382+08:00 |
| E L36、L408 /D_frozen_at | D /author_signature/signed_at | [D L417](https://github.com/08822407d/MyOS2/blob/1031eea0aeac/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/deferred-findings.yaml#L417) | 290/1/0/0 | 0024dfcd7488 | 2026-12-20T21:41:06.382+08:00 |
| E L37、L408 /T_frozen_at | T /author_signature/signed_at | [T L39](https://github.com/08822407d/MyOS2/blob/1031eea0aeac/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/kernel-fat-first-cluster-fields.md#L39) | 302/1/0/0 | 84d252809684 | 2026-12-20T21:41:47.116+08:00 |

这三个字段的时间值与原签、M L35 的五件冻结表逐项相合。正式退回的是各消费件缺少可以就地重开的出典。闭门要求在后继增补保留 T/E 原笔，为三个消费位置逐一绑定前件版本、相对路径、原签键、行号、原行字节指标及含尾短摘要，标清 T L181 的导航性质。独立复核 A/B → FIRST224 → D → T → E → M 的顺序、三字段值和指纹后，由另一具名实例裁定。各原件沿用冻结字节。[M L35](https://github.com/08822407d/MyOS2/blob/1031eea0aeac/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/MANIFEST.md#L35) [D L417](https://github.com/08822407d/MyOS2/blob/1031eea0aeac/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/deferred-findings.yaml#L417) [T L39](https://github.com/08822407d/MyOS2/blob/1031eea0aeac/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/kernel-fat-first-cluster-fields.md#L39) [E L39](https://github.com/08822407d/MyOS2/blob/1031eea0aeac/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/evidence.md#L39)

## 原签、首登与当前逐项签词

I223 原件 135559 B / 662 LF，66d7db4ed521。同轮 AD223 139816 B / 747 LF，634155be48f0。原文唯一逐字嵌入，自零起第 4257 字节、外层 L86 起，行偏移 85。I223 L320–321 的六列表头 147 B / 1ff458e32c91，L322–507 的 186 行 24908 B / 602f2ece3b94，L662 末签 4f71a7882651。D223 的 184 条旧行携带 I222 签词，已另核其原文。I223 原词为维持已闭 111、本次签闭 1、维持技术待证 72、新增技术待证 1、新增开放文档 1。

| 批 | 作者冻结（闭/开/技术/总） | 当时审后 | 原冻 D 行 | 具名审签及原行 |
| --- | --- | --- | --- | --- |
| 216 | 89/6/66/161 | 94/3/66/163 | 3480 | MYOS2-LEAD-002-CODEX-REVIEW-216 / 01a28fad-39db-7711-809f-7c671135caf1 / AD216 L477 |
| 217 | 94/3/67/164 | 97/3/67/167 | 25 | MYOS2-LEAD-002-CODEX-REVIEW-217 / 01a28fe9-4cf1-7fc2-8541-2a74bdca7854 / AD217 L470 |
| 218 | 97/3/68/168 | 100/3/68/171 | 202 | MYOS2-LEAD-002-CODEX-REVIEW-218 / 01a29147-c70d-79c1-b131-26758a83ae33 / AD218 L496 |
| 219 | 100/3/69/172 | 103/3/69/175 | 201 | MYOS2-LEAD-002-CODEX-REVIEW-219 / 01a29183-134b-7ea0-a363-0e6c762cbf00 / AD219 L432 |
| 220 | 103/3/70/176 | 106/3/70/179 | 33 | MYOS2-LEAD-002-CODEX-REVIEW-220 / 01a291be-2b85-7f01-a924-69858d19dd32 / AD220 L557 |
| 221 | 106/3/71/180 | 109/2/71/182 | 37 | MYOS2-LEAD-002-CODEX-REVIEW-221 / 01a29326-03e4-7ec2-8229-83337870442e / AD221 L562 |
| 222 | 109/2/72/183 | 111/1/72/184 | 39 | MYOS2-LEAD-002-CODEX-REVIEW-222 / 01a29356-b07e-7b93-a524-53bd4e871786 / AD222 L738 |
| 223 | 111/1/73/185 | 112/1/73/186 | 39 | MYOS2-LEAD-002-CODEX-REVIEW-223 / 01a29388-0050-7c21-9f0f-dfa86ec67c02 / AD223 L747 |

从 D224 的 50 份首登文件返回原署名，逐件比较实有字段、日期、配置和身份。73 个技术门的每个原根都解析到实际 YAML 键。按类型比较首登字段、原缺字段、授权、所需证据、静态阻断、实际推断边界、重开条件及同级见证。对 D223 原列 72 项，逐键核同 291 个职责路径和 715 个显式布尔、零或空值/容器定位。U214 的 gates 与 U215 的 gate 各属其外层根。U216 的原根缺独立首登时标。U223 根有 22 字段，首登实际为 20:47:01.755，六见证和文件原签在 D223 L389–396。

| 技术限定 ID | 首登文件 / 精确键 / 原行 | 原窗短摘要 | D224 索引行 | 根字段 / 职责路径 / 显式布尔零空值 / 同级见证 |
| --- | --- | --- | --- | --- |
| CORE-KERNEL-PACKED-BCD-174::U174-01 | OD174 /evidence_boundaries/0 L51–67 | 56456540ca82 | 296 | 10/3/2/0 |
| CORE-KERNEL-PACKED-BCD-174::U174-02 | OD174 /evidence_boundaries/1 L68–82 | 4777fd42503f | 297 | 10/3/2/0 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | OD175 /evidence_boundaries/0 L527–546 | f9ae19f9c959 | 298 | 11/4/2/0 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | OD175 /evidence_boundaries/1 L547–562 | c29f337548a2 | 299 | 10/3/2/0 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01 | OD176 /evidence_boundaries/0 L474–493 | 81d43d608ab2 | 300 | 10/3/2/0 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02 | OD176 /evidence_boundaries/1 L494–508 | 3cbbccd83692 | 301 | 10/3/2/0 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-01 | OD177 /evidence_boundaries/0 L841–875 | 1adf4dc58399 | 302 | 11/4/2/0 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-02 | OD177 /evidence_boundaries/1 L876–898 | 9202cfcf5af9 | 303 | 11/4/2/0 |
| MyOS2:178:U178-01 | OD178 /evidence_boundaries/0 L472–506 | 588cf47ee207 | 304 | 12/4/2/0 |
| MyOS2:178:U178-02 | OD178 /evidence_boundaries/1 L507–540 | a8b895ad6c59 | 305 | 12/4/2/0 |
| MyOS2:178:U178-03 | OD178 /evidence_boundaries/2 L541–569 | 8cabcfcb68b4 | 306 | 12/4/2/0 |
| MyOS2:178:U178-04 | OD178 /evidence_boundaries/3 L570–602 | 8660d3953c3f | 307 | 12/4/2/0 |
| MyOS2:179:U179-01 | OD179 /current_evidence_boundaries/0 L733–773 | b693c5f7f138 | 308 | 11/4/2/0 |
| MyOS2:179:U179-02 | OD179 /current_evidence_boundaries/1 L774–814 | 731c3e534b2f | 309 | 11/4/2/0 |
| MyOS2:180:U180-01 | OD180 /new_technical_items/0 L507–545 | 697552d90a76 | 310 | 11/4/2/0 |
| MyOS2:180:U180-02 | OD180 /new_technical_items/1 L546–568 | 26e503ca2de4 | 311 | 11/4/2/0 |
| MyOS2:181:U181-01 | OD181 /new_technical_gaps/0 L799–853 | 1ec50249dd4a | 312 | 12/4/2/0 |
| MyOS2:181:U181-02 | OD181 /new_technical_gaps/1 L854–904 | 589d566503fe | 313 | 11/4/2/0 |
| MyOS2:182:U182-01 | OD182 /new_technical_gaps/0 L777–793 | 2b2c5cde6d76 | 314 | 11/4/2/0 |
| MyOS2:182:U182-02 | OD182 /new_technical_gaps/1 L794–809 | 111b38787c92 | 315 | 11/4/2/0 |
| MyOS2:183:U183-01 | OD183 /new_technical_gaps/0 L736–754 | 416366a97e86 | 316 | 11/4/2/0 |
| MyOS2:183:U183-02 | OD183 /new_technical_gaps/1 L755–770 | f4db8f7a5d4a | 317 | 11/4/2/0 |
| MyOS2:184:U184-01 | OD184 /new_technical_gaps/0 L1088–1098 | f067e1e05d03 | 318 | 11/4/2/0 |
| MyOS2:184:U184-02 | OD184 /new_technical_gaps/1 L1099–1109 | ecd7329838b4 | 319 | 11/4/2/0 |
| MyOS2:184:U184-03 | OD184 /new_technical_gaps/2 L1110–1120 | 7955c3a7a7f2 | 320 | 11/4/2/0 |
| MyOS2:185:U185-01 | OD185 /new_technical_gaps/0 L1869–1892 | bcd81c7cf655 | 321 | 11/4/2/0 |
| MyOS2:185:U185-02 | OD185 /new_technical_gaps/1 L1893–1908 | 3e5c74b88cf8 | 322 | 11/4/2/0 |
| MyOS2:186:U186-01 | OD186 /new_technical_gaps/0 L3733–3748 | 559cc037ee23 | 323 | 11/4/2/0 |
| MyOS2:186:U186-02 | OD186 /new_technical_gaps/1 L3749–3764 | 742018361e7a | 324 | 11/4/2/0 |
| MyOS2:186:U186-03 | OD186 /new_technical_gaps/2 L3765–3781 | deff99067b86 | 325 | 11/4/2/0 |
| MyOS2:187:U187-01 | OD187 /new_technical_gaps/0 L908–923 | 171c4102cb71 | 326 | 11/4/2/0 |
| MyOS2:187:U187-02 | OD187 /new_technical_gaps/1 L924–939 | 7017848c1caf | 327 | 11/4/2/0 |
| MyOS2:188:U188-01 | OD188 /new_technical_gaps/0 L930–940 | 61798bf7a2ff | 328 | 11/4/2/0 |
| MyOS2:188:U188-02 | OD188 /new_technical_gaps/1 L941–951 | 52a8c694e7f2 | 329 | 11/4/2/0 |
| MyOS2:189:U189-01 | OD189 /new_technical_gaps/0 L2126–2160 | 7d91989865cc | 330 | 11/4/2/0 |
| MyOS2:189:U189-02 | OD189 /new_technical_gaps/1 L2161–2189 | 1bdccdb849c3 | 331 | 11/4/2/0 |
| MyOS2:190:U190-01 | OD190 /new_technical_gaps/0 L913–928 | cf4b5504dec9 | 332 | 11/4/2/0 |
| MyOS2:190:U190-02 | OD190 /new_technical_gaps/1 L929–943 | e1e5e305c849 | 333 | 11/4/2/0 |
| MyOS2:191:U191-01 | OD191 /new_technical_gaps/0 L1920–1936 | b6d773508bb7 | 334 | 11/4/2/0 |
| MyOS2:191:U191-02 | OD191 /new_technical_gaps/1 L1937–1951 | a0a4c1a9adc5 | 335 | 11/4/2/0 |
| MyOS2:192:U192-01 | OD192 /new_technical_gaps/0 L3353–3399 | 61ecd11e0dca | 336 | 11/4/2/0 |
| MyOS2:192:U192-02 | OD192 /new_technical_gaps/1 L3400–3434 | e9505acc85e7 | 337 | 11/4/2/0 |
| MyOS2:193:U193-01 | OD193 /new_technical_gaps/0 L266–266 | a9a5c78a2bc6 | 338 | 11/4/2/0 |
| MyOS2:194:U194-01 | OD194 /new_technical_gaps/0 L315–315 | 68bcd3d05fbc | 339 | 11/4/2/0 |
| MyOS2:195:U195-01 | OD195 /new_technical_gaps/0 L233–233 | 3ac724bd08d8 | 340 | 11/4/2/0 |
| MyOS2:196:U196-01 | OD196 /new_technical_gaps/0 L175–175 | 93e9c6b2e554 | 341 | 11/4/2/0 |
| MyOS2:197:U197-01 | OD197 /new_technical_gaps/0 L252–252 | 44a31fb5f001 | 342 | 12/4/2/0 |
| MyOS2:198:U198-01 | OD198 /new_technical_gaps/0 L418–418 | 9850985475bc | 343 | 14/4/2/0 |
| MyOS2:199:U199-01 | OD199 /new_technical_gaps/0 L170–170 | 48c16976fc83 | 344 | 13/4/40/0 |
| MyOS2:200:U200-01 | OD200 /new_technical_gaps/0 L166–166 | cbcc3514c58f | 345 | 9/5/2/0 |
| MyOS2:201:U201-01 | OD201 /new_technical_gaps/0 L174–174 | c6c452515dd3 | 346 | 10/5/2/0 |
| MyOS2:202:U202-01 | OD202 /new_technical_gaps/0 L148–148 | 871cf9a129ed | 347 | 9/6/2/0 |
| MyOS2:203:U203-01 | OD203 /new_technical_gaps/0 L152–152 | e3c29607255d | 348 | 11/7/12/0 |
| MyOS2:204:U204-01 | OD204 /new_technical_gaps/0 L158–158 | 84abf0e32ef0 | 349 | 12/7/106/0 |
| MyOS2:205:U205-01 | OD205 /new_technical_gaps/0 L167–167 | e8652db29612 | 350 | 12/7/124/0 |
| MyOS2:206:U206-01 | OD206 /new_technical_gaps/0 L683–683 | 7e915d0869d8 | 351 | 12/7/24/0 |
| MyOS2:207:U207-01 | OD207 /new_technical_gaps/0 L1209–1328 | 8ed20b9ab9c6 | 352 | 10/6/2/0 |
| MyOS2:208:U208-01 | OD208 /history_records/129 L5841–5841 | dfd7258f4f33 | 353 | 10/6/2/0 |
| MyOS2:209:U209-01 | OD209 /new_technical_gaps/0 L1210–1210 | 3e8e152ad43e | 354 | 9/6/2/0 |
| MyOS2:210:U210-01 | OD210 /new_technical_gaps/0 L187–187 | dc942d988a7c | 355 | 10/6/56/0 |
| MyOS2:211:U211-01 | OD211 /new_technical_gap L201–201 | 21e8c5561356 | 356 | 10/5/179/0 |
| MyOS2:212:U212-01 | OD212 /new_technical_gap L505–505 | 619b032fd771 | 357 | 11/6/5/0 |
| MyOS2:213:U213-01 | OD213 /new_technical_gap L1976–1976 | 3bf4e4068767 | 358 | 10/6/55/0 |
| MyOS2:214:U214-01 | OD214 /new_technical_gap/gates L3200–3200 | 7c7ff8eb5892 | 359 | 10/5/3/12 |
| MyOS2:215:U215-01 | D215 /new_technical_gap/gate L4917–4917 | 694ff0864d25 | 360 | 10/5/3/12 |
| MyOS2:216:U216-01 | D216 /new_technical_gap L3735–3735 | f5251389869a | 361 | 11/0/0/28 |
| MyOS2:217:U217-01 | D217 /new_technical_gap L117–117 | 7bfa733e546e | 362 | 14/0/0/6 |
| MyOS2:218:U218-01 | D218 /new_technical_gap L461–461 | 4f0134a95f8c | 363 | 15/5/0/6 |
| MyOS2:219:U219-01 | D219 /new_technical_gap L469–469 | c4fbd28055fc | 364 | 15/0/0/6 |
| MyOS2:220:U220-01 | D220 /new_technical_gap L118–118 | 1f37f2fb67bd | 365 | 15/0/0/6 |
| MyOS2:221:U221-01 | D221 /new_technical_gap L302–302 | f2f9f8742b97 | 366 | 20/0/0/6 |
| MyOS2:222:U222-01 | D222 /new_technical_gap L367–367 | 83d85f2133a7 | 367 | 20/0/0/6 |
| MyOS2:223:U223-01 | D223 /new_technical_gap L395–395 | 7aa15f6b03a5 | 368 | 22/6/3/6 |

MyOS2:224:U224-01 首次原笔、D224 L416 的 22 字段和六份静态见证均核同。冻结时序依上海时间为 A 21:36:08.279、B 21:36:08.393、首次原笔 21:36:28.016、D 21:41:06.382、T 21:41:47.116、E 21:41:47.146、M 21:41:47.532。首登摘要 2e3fca213ea3。Owner 须另授指定构建和非敏感观察，同一条目索引、两半字、size 四字节、原高四位、输入簇与适用的 i_size、写入和读回次序与同一私有对象原记录齐备后，由另一具名实例重核。阶段 2 的普通值结论保留。实际选体与运行待证。

下表逐项签署，列四复开 I223 内行 / AD223 外行，列五复开 D224 的本次承接。列六的技术条目给出首登根，历史已闭文档保留上次六列原行的含尾短摘要。I223 审后为 112/1/73/186，作者冻结为 112/1/74/187。本人维持已闭 112、签闭 1、维持技术待证 73、新增技术待证 1、新开文档 1，审后 113/1/74/188。

| 限定 ID | 本席签词 | 旧词或归属 | I223 / AD223 | D224 或本审 | 技术初门或文档原笔 |
| --- | --- | --- | --- | --- | --- |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-01 | 维持已闭 | 维持已闭 | 322 / 407 | 109 | I223 L322 六列原签，356cfb21752d |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-02 | 维持已闭 | 维持已闭 | 323 / 408 | 110 | I223 L323 六列原签，f0a6d0244fc7 |
| CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173::R173-01 | 维持已闭 | 维持已闭 | 324 / 409 | 111 | I223 L324 六列原签，84a934db08f4 |
| CORE-KERNEL-PACKED-BCD-174::R174-01 | 维持已闭 | 维持已闭 | 325 / 410 | 112 | I223 L325 六列原签，9884ccc53776 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-01 | 维持已闭 | 维持已闭 | 326 / 411 | 113 | I223 L326 六列原签，2dc7f98cb8ae |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-02 | 维持已闭 | 维持已闭 | 327 / 412 | 114 | I223 L327 六列原签，d89ec7c99581 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-01 | 维持已闭 | 维持已闭 | 328 / 413 | 115 | I223 L328 六列原签，237635ca5f23 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-02 | 维持已闭 | 维持已闭 | 329 / 414 | 116 | I223 L329 六列原签，baf182b23093 |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-01 | 维持已闭 | 维持已闭 | 330 / 415 | 117 | I223 L330 六列原签，76146cc4185a |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-02 | 维持已闭 | 维持已闭 | 331 / 416 | 118 | I223 L331 六列原签，cce91ddebb3a |
| CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183::R183-01 | 维持已闭 | 维持已闭 | 332 / 417 | 119 | I223 L332 六列原签，a26cdaa9613e |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-01 | 维持已闭 | 维持已闭 | 333 / 418 | 120 | I223 L333 六列原签，3323ff37a32f |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-02 | 维持已闭 | 维持已闭 | 334 / 419 | 121 | I223 L334 六列原签，79cb66779723 |
| CORE-KERNEL-ERRNO-NAME-LOOKUP-185::R185-01 | 维持已闭 | 维持已闭 | 335 / 420 | 122 | I223 L335 六列原签，6592db635e28 |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-01 | 维持已闭 | 维持已闭 | 336 / 421 | 123 | I223 L336 六列原签，02972a5a20c4 |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-02 | 维持已闭 | 维持已闭 | 337 / 422 | 124 | I223 L337 六列原签，898ee1a32e48 |
| CORE-KERNEL-FAT-ALIAS-CHECKSUM-187::R187-01 | 维持已闭 | 维持已闭 | 338 / 423 | 125 | I223 L338 六列原签，5d1dcbe32ade |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-01 | 维持已闭 | 维持已闭 | 339 / 424 | 126 | I223 L339 六列原签，2991cd54a1f1 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-02 | 维持已闭 | 维持已闭 | 340 / 425 | 127 | I223 L340 六列原签，0e8309865fbc |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-03 | 维持已闭 | 维持已闭 | 341 / 426 | 128 | I223 L341 六列原签，abb3cd7d31ea |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-01 | 维持已闭 | 维持已闭 | 342 / 427 | 129 | I223 L342 六列原签，3132549f7992 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-02 | 维持已闭 | 维持已闭 | 343 / 428 | 130 | I223 L343 六列原签，f96ee7d123ef |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-03 | 维持已闭 | 维持已闭 | 344 / 429 | 131 | I223 L344 六列原签，4db0191535be |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-01 | 维持已闭 | 维持已闭 | 345 / 430 | 132 | I223 L345 六列原签，7b750b7f8ba0 |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-02 | 维持已闭 | 维持已闭 | 346 / 431 | 133 | I223 L346 六列原签，be07fa208762 |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-01 | 维持已闭 | 维持已闭 | 347 / 432 | 134 | I223 L347 六列原签，29d4be41d007 |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-02 | 维持已闭 | 维持已闭 | 348 / 433 | 135 | I223 L348 六列原签，4f55f37763f3 |
| CORE-KERNEL-ATA-FLUSH-CAPABILITY-193::R193-01 | 维持已闭 | 维持已闭 | 349 / 434 | 136 | I223 L349 六列原签，7e4aed587e2c |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-01 | 维持已闭 | 维持已闭 | 350 / 435 | 137 | I223 L350 六列原签，1b454c7b781f |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-02 | 维持已闭 | 维持已闭 | 351 / 436 | 138 | I223 L351 六列原签，3abcab810900 |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-01 | 维持已闭 | 维持已闭 | 352 / 437 | 139 | I223 L352 六列原签，722b5ee7cc3c |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-02 | 维持已闭 | 维持已闭 | 353 / 438 | 140 | I223 L353 六列原签，c072dcc2b86b |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-01 | 维持已闭 | 维持已闭 | 354 / 439 | 141 | I223 L354 六列原签，8751b3b7cf48 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-02 | 维持已闭 | 维持已闭 | 355 / 440 | 142 | I223 L355 六列原签，cf82e7e7318b |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-03 | 维持已闭 | 维持已闭 | 356 / 441 | 143 | I223 L356 六列原签，cd74b5d66004 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-01 | 维持已闭 | 维持已闭 | 357 / 442 | 144 | I223 L357 六列原签，2b0fb0efc12e |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-02 | 维持已闭 | 维持已闭 | 358 / 443 | 145 | I223 L358 六列原签，5d5759ca5652 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-03 | 维持已闭 | 维持已闭 | 359 / 444 | 146 | I223 L359 六列原签，41efac6fd7c0 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-04 | 维持已闭 | 维持已闭 | 360 / 445 | 147 | I223 L360 六列原签，3f287ed4f50e |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-05 | 维持已闭 | 维持已闭 | 361 / 446 | 148 | I223 L361 六列原签，85ebe24bfa1e |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-01 | 维持已闭 | 维持已闭 | 362 / 447 | 149 | I223 L362 六列原签，b7efaa1d4bff |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-02 | 维持已闭 | 维持已闭 | 363 / 448 | 150 | I223 L363 六列原签，eea7e5f37363 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-03 | 维持已闭 | 维持已闭 | 364 / 449 | 151 | I223 L364 六列原签，e98843ec3231 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-04 | 维持已闭 | 维持已闭 | 365 / 450 | 152 | I223 L365 六列原签，db37af1bbded |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-01 | 维持已闭 | 维持已闭 | 366 / 451 | 153 | I223 L366 六列原签，f4d55dc9b250 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-02 | 维持已闭 | 维持已闭 | 367 / 452 | 154 | I223 L367 六列原签，54cfb8591c75 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-03 | 维持已闭 | 维持已闭 | 368 / 453 | 155 | I223 L368 六列原签，77f72ea21c24 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-04 | 维持已闭 | 维持已闭 | 369 / 454 | 156 | I223 L369 六列原签，662b7d9aa6b8 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-05 | 维持已闭 | 维持已闭 | 370 / 455 | 157 | I223 L370 六列原签，1d719b362b77 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-01 | 维持已闭 | 维持已闭 | 371 / 456 | 158 | I223 L371 六列原签，bbe00d759fc2 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-02 | 维持已闭 | 维持已闭 | 372 / 457 | 159 | I223 L372 六列原签，bf66d2013b71 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-03 | 维持已闭 | 维持已闭 | 373 / 458 | 160 | I223 L373 六列原签，afa6c118a91f |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-04 | 维持已闭 | 维持已闭 | 374 / 459 | 161 | I223 L374 六列原签，29614f0ec311 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-01 | 维持已闭 | 维持已闭 | 375 / 460 | 162 | I223 L375 六列原签，7f2c9ce7c2e0 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-02 | 维持已闭 | 维持已闭 | 376 / 461 | 163 | I223 L376 六列原签，68dbeff1275f |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-03 | 维持已闭 | 维持已闭 | 377 / 462 | 164 | I223 L377 六列原签，7ae687b83c10 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-04 | 维持已闭 | 维持已闭 | 378 / 463 | 165 | I223 L378 六列原签，08316d1c580d |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-05 | 维持已闭 | 维持已闭 | 379 / 464 | 166 | I223 L379 六列原签，8fc2825d95ff |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-01 | 维持已闭 | 维持已闭 | 380 / 465 | 167 | I223 L380 六列原签，7aade6e970fb |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-02 | 维持已闭 | 维持已闭 | 381 / 466 | 168 | I223 L381 六列原签，2cfa56b24060 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-03 | 维持已闭 | 维持已闭 | 382 / 467 | 169 | I223 L382 六列原签，bae801a475e4 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-01 | 维持已闭 | 维持已闭 | 383 / 468 | 170 | I223 L383 六列原签，d28a551926cd |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-02 | 维持已闭 | 维持已闭 | 384 / 469 | 171 | I223 L384 六列原签，3014078e4da1 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-03 | 维持已闭 | 维持已闭 | 385 / 470 | 172 | I223 L385 六列原签，3f9c539e3851 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-04 | 维持已闭 | 维持已闭 | 386 / 471 | 173 | I223 L386 六列原签，7dec2ea76632 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-05 | 维持已闭 | 维持已闭 | 387 / 472 | 174 | I223 L387 六列原签，4d824cb8d736 |
| CORE-KERNEL-CPU-CAPABILITY-WORDS-204::R204-01 | 维持已闭 | 维持已闭 | 388 / 473 | 175 | I223 L388 六列原签，44f84338939b |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-01 | 维持已闭 | 维持已闭 | 389 / 474 | 176 | I223 L389 六列原签，48a6376a3ae5 |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-02 | 维持已闭 | 维持已闭 | 390 / 475 | 177 | I223 L390 六列原签，44e9ee686dbe |
| CORE-KERNEL-PACKED-BCD-174::U174-01 | 维持技术待证 | 维持技术待证 | 391 / 476 | 178 | OD174 L51–67 /evidence_boundaries/0，56456540ca82 |
| CORE-KERNEL-PACKED-BCD-174::U174-02 | 维持技术待证 | 维持技术待证 | 392 / 477 | 179 | OD174 L68–82 /evidence_boundaries/1，4777fd42503f |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | 维持技术待证 | 维持技术待证 | 393 / 478 | 180 | OD175 L527–546 /evidence_boundaries/0，f9ae19f9c959 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | 维持技术待证 | 维持技术待证 | 394 / 479 | 181 | OD175 L547–562 /evidence_boundaries/1，c29f337548a2 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01 | 维持技术待证 | 维持技术待证 | 395 / 480 | 182 | OD176 L474–493 /evidence_boundaries/0，81d43d608ab2 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02 | 维持技术待证 | 维持技术待证 | 396 / 481 | 183 | OD176 L494–508 /evidence_boundaries/1，3cbbccd83692 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-01 | 维持技术待证 | 维持技术待证 | 397 / 482 | 184 | OD177 L841–875 /evidence_boundaries/0，1adf4dc58399 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-02 | 维持技术待证 | 维持技术待证 | 398 / 483 | 185 | OD177 L876–898 /evidence_boundaries/1，9202cfcf5af9 |
| MyOS2:178:U178-01 | 维持技术待证 | 维持技术待证 | 399 / 484 | 186 | OD178 L472–506 /evidence_boundaries/0，588cf47ee207 |
| MyOS2:178:U178-02 | 维持技术待证 | 维持技术待证 | 400 / 485 | 187 | OD178 L507–540 /evidence_boundaries/1，a8b895ad6c59 |
| MyOS2:178:U178-03 | 维持技术待证 | 维持技术待证 | 401 / 486 | 188 | OD178 L541–569 /evidence_boundaries/2，8cabcfcb68b4 |
| MyOS2:178:U178-04 | 维持技术待证 | 维持技术待证 | 402 / 487 | 189 | OD178 L570–602 /evidence_boundaries/3，8660d3953c3f |
| MyOS2:179:U179-01 | 维持技术待证 | 维持技术待证 | 403 / 488 | 190 | OD179 L733–773 /current_evidence_boundaries/0，b693c5f7f138 |
| MyOS2:179:U179-02 | 维持技术待证 | 维持技术待证 | 404 / 489 | 191 | OD179 L774–814 /current_evidence_boundaries/1，731c3e534b2f |
| MyOS2:180:U180-01 | 维持技术待证 | 维持技术待证 | 405 / 490 | 192 | OD180 L507–545 /new_technical_items/0，697552d90a76 |
| MyOS2:180:U180-02 | 维持技术待证 | 维持技术待证 | 406 / 491 | 193 | OD180 L546–568 /new_technical_items/1，26e503ca2de4 |
| MyOS2:181:U181-01 | 维持技术待证 | 维持技术待证 | 407 / 492 | 194 | OD181 L799–853 /new_technical_gaps/0，1ec50249dd4a |
| MyOS2:181:U181-02 | 维持技术待证 | 维持技术待证 | 408 / 493 | 195 | OD181 L854–904 /new_technical_gaps/1，589d566503fe |
| MyOS2:182:U182-01 | 维持技术待证 | 维持技术待证 | 409 / 494 | 196 | OD182 L777–793 /new_technical_gaps/0，2b2c5cde6d76 |
| MyOS2:182:U182-02 | 维持技术待证 | 维持技术待证 | 410 / 495 | 197 | OD182 L794–809 /new_technical_gaps/1，111b38787c92 |
| MyOS2:183:U183-01 | 维持技术待证 | 维持技术待证 | 411 / 496 | 198 | OD183 L736–754 /new_technical_gaps/0，416366a97e86 |
| MyOS2:183:U183-02 | 维持技术待证 | 维持技术待证 | 412 / 497 | 199 | OD183 L755–770 /new_technical_gaps/1，f4db8f7a5d4a |
| MyOS2:184:U184-01 | 维持技术待证 | 维持技术待证 | 413 / 498 | 200 | OD184 L1088–1098 /new_technical_gaps/0，f067e1e05d03 |
| MyOS2:184:U184-02 | 维持技术待证 | 维持技术待证 | 414 / 499 | 201 | OD184 L1099–1109 /new_technical_gaps/1，ecd7329838b4 |
| MyOS2:184:U184-03 | 维持技术待证 | 维持技术待证 | 415 / 500 | 202 | OD184 L1110–1120 /new_technical_gaps/2，7955c3a7a7f2 |
| MyOS2:185:U185-01 | 维持技术待证 | 维持技术待证 | 416 / 501 | 203 | OD185 L1869–1892 /new_technical_gaps/0，bcd81c7cf655 |
| MyOS2:185:U185-02 | 维持技术待证 | 维持技术待证 | 417 / 502 | 204 | OD185 L1893–1908 /new_technical_gaps/1，3e5c74b88cf8 |
| MyOS2:186:U186-01 | 维持技术待证 | 维持技术待证 | 418 / 503 | 205 | OD186 L3733–3748 /new_technical_gaps/0，559cc037ee23 |
| MyOS2:186:U186-02 | 维持技术待证 | 维持技术待证 | 419 / 504 | 206 | OD186 L3749–3764 /new_technical_gaps/1，742018361e7a |
| MyOS2:186:U186-03 | 维持技术待证 | 维持技术待证 | 420 / 505 | 207 | OD186 L3765–3781 /new_technical_gaps/2，deff99067b86 |
| MyOS2:187:U187-01 | 维持技术待证 | 维持技术待证 | 421 / 506 | 208 | OD187 L908–923 /new_technical_gaps/0，171c4102cb71 |
| MyOS2:187:U187-02 | 维持技术待证 | 维持技术待证 | 422 / 507 | 209 | OD187 L924–939 /new_technical_gaps/1，7017848c1caf |
| MyOS2:188:U188-01 | 维持技术待证 | 维持技术待证 | 423 / 508 | 210 | OD188 L930–940 /new_technical_gaps/0，61798bf7a2ff |
| MyOS2:188:U188-02 | 维持技术待证 | 维持技术待证 | 424 / 509 | 211 | OD188 L941–951 /new_technical_gaps/1，52a8c694e7f2 |
| MyOS2:189:U189-01 | 维持技术待证 | 维持技术待证 | 425 / 510 | 212 | OD189 L2126–2160 /new_technical_gaps/0，7d91989865cc |
| MyOS2:189:U189-02 | 维持技术待证 | 维持技术待证 | 426 / 511 | 213 | OD189 L2161–2189 /new_technical_gaps/1，1bdccdb849c3 |
| MyOS2:190:U190-01 | 维持技术待证 | 维持技术待证 | 427 / 512 | 214 | OD190 L913–928 /new_technical_gaps/0，cf4b5504dec9 |
| MyOS2:190:U190-02 | 维持技术待证 | 维持技术待证 | 428 / 513 | 215 | OD190 L929–943 /new_technical_gaps/1，e1e5e305c849 |
| MyOS2:191:U191-01 | 维持技术待证 | 维持技术待证 | 429 / 514 | 216 | OD191 L1920–1936 /new_technical_gaps/0，b6d773508bb7 |
| MyOS2:191:U191-02 | 维持技术待证 | 维持技术待证 | 430 / 515 | 217 | OD191 L1937–1951 /new_technical_gaps/1，a0a4c1a9adc5 |
| MyOS2:192:U192-01 | 维持技术待证 | 维持技术待证 | 431 / 516 | 218 | OD192 L3353–3399 /new_technical_gaps/0，61ecd11e0dca |
| MyOS2:192:U192-02 | 维持技术待证 | 维持技术待证 | 432 / 517 | 219 | OD192 L3400–3434 /new_technical_gaps/1，e9505acc85e7 |
| MyOS2:193:U193-01 | 维持技术待证 | 维持技术待证 | 433 / 518 | 220 | OD193 L266–266 /new_technical_gaps/0，a9a5c78a2bc6 |
| MyOS2:194:U194-01 | 维持技术待证 | 维持技术待证 | 434 / 519 | 221 | OD194 L315–315 /new_technical_gaps/0，68bcd3d05fbc |
| MyOS2:195:U195-01 | 维持技术待证 | 维持技术待证 | 435 / 520 | 222 | OD195 L233–233 /new_technical_gaps/0，3ac724bd08d8 |
| MyOS2:196:U196-01 | 维持技术待证 | 维持技术待证 | 436 / 521 | 223 | OD196 L175–175 /new_technical_gaps/0，93e9c6b2e554 |
| MyOS2:197:U197-01 | 维持技术待证 | 维持技术待证 | 437 / 522 | 224 | OD197 L252–252 /new_technical_gaps/0，44a31fb5f001 |
| MyOS2:198:U198-01 | 维持技术待证 | 维持技术待证 | 438 / 523 | 225 | OD198 L418–418 /new_technical_gaps/0，9850985475bc |
| MyOS2:199:U199-01 | 维持技术待证 | 维持技术待证 | 439 / 524 | 226 | OD199 L170–170 /new_technical_gaps/0，48c16976fc83 |
| MyOS2:200:U200-01 | 维持技术待证 | 维持技术待证 | 440 / 525 | 227 | OD200 L166–166 /new_technical_gaps/0，cbcc3514c58f |
| MyOS2:201:U201-01 | 维持技术待证 | 维持技术待证 | 441 / 526 | 228 | OD201 L174–174 /new_technical_gaps/0，c6c452515dd3 |
| MyOS2:202:U202-01 | 维持技术待证 | 维持技术待证 | 442 / 527 | 229 | OD202 L148–148 /new_technical_gaps/0，871cf9a129ed |
| MyOS2:203:U203-01 | 维持技术待证 | 维持技术待证 | 443 / 528 | 230 | OD203 L152–152 /new_technical_gaps/0，e3c29607255d |
| MyOS2:204:U204-01 | 维持技术待证 | 维持技术待证 | 444 / 529 | 231 | OD204 L158–158 /new_technical_gaps/0，84abf0e32ef0 |
| MyOS2:205:U205-01 | 维持技术待证 | 维持技术待证 | 445 / 530 | 232 | OD205 L167–167 /new_technical_gaps/0，e8652db29612 |
| MyOS2:206:U206-01 | 维持技术待证 | 维持技术待证 | 446 / 531 | 233 | OD206 L683–683 /new_technical_gaps/0，7e915d0869d8 |
| MyOS2:207:U207-01 | 维持技术待证 | 维持技术待证 | 447 / 532 | 234 | OD207 L1209–1328 /new_technical_gaps/0，8ed20b9ab9c6 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-01 | 维持已闭 | 维持已闭 | 448 / 533 | 235 | I223 L448 六列原签，e129509ae416 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-02 | 维持已闭 | 维持已闭 | 449 / 534 | 236 | I223 L449 六列原签，432a4ea7cda5 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-03 | 维持已闭 | 维持已闭 | 450 / 535 | 237 | I223 L450 六列原签，dda591d9e143 |
| MyOS2:208:U208-01 | 维持技术待证 | 维持技术待证 | 451 / 536 | 238 | OD208 L5841–5841 /history_records/129，dfd7258f4f33 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-01 | 维持已闭 | 维持已闭 | 452 / 537 | 239 | I223 L452 六列原签，727fc5990ef4 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-02 | 维持已闭 | 维持已闭 | 453 / 538 | 240 | I223 L453 六列原签，f7bdeee8122a |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-03 | 维持已闭 | 维持已闭 | 454 / 539 | 241 | I223 L454 六列原签，85e6a44c742a |
| MyOS2:209:U209-01 | 维持技术待证 | 维持技术待证 | 455 / 540 | 242 | OD209 L1210–1210 /new_technical_gaps/0，3e8e152ad43e |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-01 | 维持已闭 | 维持已闭 | 456 / 541 | 243 | I223 L456 六列原签，e47af9d669df |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-02 | 维持已闭 | 维持已闭 | 457 / 542 | 244 | I223 L457 六列原签，d97c5f275603 |
| MyOS2:210:U210-01 | 维持技术待证 | 维持技术待证 | 458 / 543 | 245 | OD210 L187–187 /new_technical_gaps/0，dc942d988a7c |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-01 | 维持已闭 | 维持已闭 | 459 / 544 | 246 | I223 L459 六列原签，457992e1ce71 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-02 | 维持已闭 | 维持已闭 | 460 / 545 | 247 | I223 L460 六列原签，2a86930337fc |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-03 | 维持已闭 | 维持已闭 | 461 / 546 | 248 | I223 L461 六列原签，e762e19429fd |
| MyOS2:211:U211-01 | 维持技术待证 | 维持技术待证 | 462 / 547 | 249 | OD211 L201–201 /new_technical_gap，21e8c5561356 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-01 | 维持已闭 | 维持已闭 | 463 / 548 | 250 | I223 L463 六列原签，dcf48c0d3c14 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-02 | 维持已闭 | 维持已闭 | 464 / 549 | 251 | I223 L464 六列原签，046137d3bd82 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-03 | 维持已闭 | 维持已闭 | 465 / 550 | 252 | I223 L465 六列原签，6789705387d7 |
| MyOS2:212:U212-01 | 维持技术待证 | 维持技术待证 | 466 / 551 | 253 | OD212 L505–505 /new_technical_gap，619b032fd771 |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-01 | 维持已闭 | 维持已闭 | 467 / 552 | 254 | I223 L467 六列原签，e7f13988b056 |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-02 | 维持已闭 | 维持已闭 | 468 / 553 | 255 | I223 L468 六列原签，775010d842ea |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-03 | 维持已闭 | 维持已闭 | 469 / 554 | 256 | I223 L469 六列原签，242e3875f018 |
| MyOS2:213:U213-01 | 维持技术待证 | 维持技术待证 | 470 / 555 | 257 | OD213 L1976–1976 /new_technical_gap，3bf4e4068767 |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-01 | 维持已闭 | 维持已闭 | 471 / 556 | 258 | I223 L471 六列原签，3611aaa333d4 |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-02 | 维持已闭 | 维持已闭 | 472 / 557 | 259 | I223 L472 六列原签，148fc80ea411 |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-03 | 维持已闭 | 维持已闭 | 473 / 558 | 260 | I223 L473 六列原签，53b4171f1521 |
| MyOS2:214:U214-01 | 维持技术待证 | 维持技术待证 | 474 / 559 | 261 | OD214 L3200–3200 /new_technical_gap/gates，7c7ff8eb5892 |
| CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-01 | 维持已闭 | 维持已闭 | 475 / 560 | 262 | I223 L475 六列原签，6ff6d5902126 |
| CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-02 | 维持已闭 | 维持已闭 | 476 / 561 | 263 | I223 L476 六列原签，715664eb904d |
| MyOS2:215:U215-01 | 维持技术待证 | 维持技术待证 | 477 / 562 | 264 | D215 L4917–4917 /new_technical_gap/gate，694ff0864d25 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-01 | 维持已闭 | 维持已闭 | 478 / 563 | 265 | I223 L478 六列原签，40f037602700 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-02 | 维持已闭 | 维持已闭 | 479 / 564 | 266 | I223 L479 六列原签，eba6fa5ba6a0 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-03 | 维持已闭 | 维持已闭 | 480 / 565 | 267 | I223 L480 六列原签，ca96724ee803 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-04 | 维持已闭 | 维持已闭 | 481 / 566 | 268 | I223 L481 六列原签，ce14abc4366c |
| MyOS2:216:U216-01 | 维持技术待证 | 维持技术待证 | 482 / 567 | 269 | D216 L3735–3735 /new_technical_gap，f5251389869a |
| CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-01 | 维持已闭 | 维持已闭 | 483 / 568 | 270 | I223 L483 六列原签，48ea9b88ce54 |
| CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-02 | 维持已闭 | 维持已闭 | 484 / 569 | 271 | I223 L484 六列原签，3e830ee19769 |
| MyOS2:217:U217-01 | 维持技术待证 | 维持技术待证 | 485 / 570 | 272 | D217 L117–117 /new_technical_gap，7bfa733e546e |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-01 | 维持已闭 | 维持已闭 | 486 / 571 | 273 | I223 L486 六列原签，76a9ce759ec1 |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-02 | 维持已闭 | 维持已闭 | 487 / 572 | 274 | I223 L487 六列原签，26a8cf765230 |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-03 | 维持已闭 | 维持已闭 | 488 / 573 | 275 | I223 L488 六列原签，a4f13ae4bb4f |
| MyOS2:218:U218-01 | 维持技术待证 | 维持技术待证 | 489 / 574 | 276 | D218 L461–461 /new_technical_gap，4f0134a95f8c |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-01 | 维持已闭 | 维持已闭 | 490 / 575 | 277 | I223 L490 六列原签，91b25efe531e |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-02 | 维持已闭 | 维持已闭 | 491 / 576 | 278 | I223 L491 六列原签，dcf142ae133d |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-03 | 维持已闭 | 维持已闭 | 492 / 577 | 279 | I223 L492 六列原签，37f7214f57f5 |
| MyOS2:219:U219-01 | 维持技术待证 | 维持技术待证 | 493 / 578 | 280 | D219 L469–469 /new_technical_gap，c4fbd28055fc |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-01 | 维持已闭 | 维持已闭 | 494 / 579 | 281 | I223 L494 六列原签，2a3dae735173 |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-02 | 维持已闭 | 维持已闭 | 495 / 580 | 282 | I223 L495 六列原签，ff9a186b8949 |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-03 | 维持已闭 | 维持已闭 | 496 / 581 | 283 | I223 L496 六列原签，3ad538b4d3fc |
| MyOS2:220:U220-01 | 维持技术待证 | 维持技术待证 | 497 / 582 | 284 | D220 L118–118 /new_technical_gap，1f37f2fb67bd |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-01 | 维持已闭 | 维持已闭 | 498 / 583 | 285 | I223 L498 六列原签，2ec3107805a4 |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-02 | 维持已闭 | 维持已闭 | 499 / 584 | 286 | I223 L499 六列原签，7572f890950b |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-03 | 维持已闭 | 维持已闭 | 500 / 585 | 287 | I223 L500 六列原签，2a1525f93490 |
| MyOS2:221:U221-01 | 维持技术待证 | 维持技术待证 | 501 / 586 | 288 | D221 L302–302 /new_technical_gap，f2f9f8742b97 |
| CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221::R221-01 | 维持已闭 | 维持已闭 | 502 / 587 | 289 | I223 L502 六列原签，e9a388f8e358 |
| CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221::R221-02 | 维持已闭 | 维持已闭 | 503 / 588 | 290 | I223 L503 六列原签，c897d0e604ca |
| MyOS2:222:U222-01 | 维持技术待证 | 维持技术待证 | 504 / 589 | 291 | D222 L367–367 /new_technical_gap，83d85f2133a7 |
| CORE-KERNEL-PCI-FUNCTION-COORDINATES-222::R222-01 | 维持已闭 | 本次签闭 | 505 / 590 | 292 | I223 L505 六列原签，db836d2f5f8f |
| MyOS2:223:U223-01 | 维持技术待证 | 本批新增技术待证 | 506 / 591 | 293 | D223 L395–395 /new_technical_gap，7aa15f6b03a5 |
| CORE-KERNEL-PENDING-SIGNAL-SELECTION-223::R223-01 | 本次签闭 | 本批新增开放文档 | 507 / 592 | 294 | 本审 R223 两图 32 个新旧入口及六对九格见证 |
| MyOS2:224:U224-01 | 本批新增技术待证 | 本批作者首登 | — | 416 | D224 /new_technical_gap，L410–415 六份见证 |
| CORE-KERNEL-FAT-FIRST-CLUSTER-FIELDS-224::R224-01 | 本批新增开放文档 | 本席首登 | — | 本审 | T L38 及 E L36–37、408 的冻结字段，D L417、T L39 签名出典 |

## 引文、协议及实读版本

| Q | 固定原件及定义 | 原引文 | E 成品行 | B/LF/CR/TAB | 原引文 SHA-256 短12 | 定义含尾短摘要 |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | [H L287–291](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fat.h#L287-L291) fat_set_start | [H L289–290](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fat.h#L289-L290) | 55/56 | 56/2/0/4 | dbd1dcee347c | 54f4a6341153 |
| 2 | [V L136–194](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/fat/namei_vfat.c#L136-L194) vfat_build_slots | [V L190–191](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/fat/namei_vfat.c#L190-L191) | 65/66 | 44/2/0/2 | e67afbeca25f | 2b6317c2f7cf |
| 3 | [W L383–411](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/fat/myos_fat32.c#L383-L411) fat32_write_inode | [W L401](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/fat/myos_fat32.c#L401) | 75/75 | 41/1/1/1 | 6fe361529bcc | ca270b1b1548 |
| 4 | [W L383–411](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/fat/myos_fat32.c#L383-L411) fat32_write_inode | [W L404–406](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/fat/myos_fat32.c#L404-L406) | 84/86 | 166/3/3/3 | 76672274aa7c | ca270b1b1548 |
| 5 | [N L14–96](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/fat/myos_fat32_namei.c#L14-L96) FAT32_lookup | [N L74](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/fat/myos_fat32_namei.c#L74) | 95/95 | 77/1/0/2 | a780b84bdb0b | 0397acfb05e2 |
| 6 | [S L118–162](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.c#L118-L162) next_signal | [S L120–124](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.c#L120-L124) | 104/108 | 78/5/0/4 | 31d129e85c95 | 5b510bfb0d54 |

P1 对六件、原件和供发表摘要扫描通过。P2/P6 在 E 的六个正式标签后逐字比对，W 的一行及三行引文保留四个 CR 和对应 LF。其余五件正式标签为零，作者与独审各 6/6/0。P3 对四个实际分支提交和历史 master 对象独立核过。P4 在合同 L176 的两个固定 agent-workspace 树做区分大小写整词文本匹配。

| 整词 | lead d5076b113920 命中文件 | exec f87b6085b1a0 命中文件 |
| --- | --- | --- |
| fat_set_start | 0 | 2 |
| fat32_write_inode | 1 | 1 |
| starthi | 1 | 2 |
| FAT32_lookup | 11 | 35 |
| vfat_build_slots | 3 | 11 |
| MSDOS_DOTDOT | 0 | 1 |

| 金丝雀 | 版本 | Blob 短12 | 原行 | 含行尾短摘要 |
| --- | --- | --- | --- | --- |
| FLAGS | a039d9803ade | 6019436417ad | 41 | cbbe2a0a6613 |
| PANIC | a039d9803ade | 2e9d5b195559 | 79 | fbc05cdd7f27 |
| MF | 265f8a5a04cd | 6019436417ad | 41 | cbbe2a0a6613 |
| MP | 265f8a5a04cd | 2e9d5b195559 | 79 | fbc05cdd7f27 |
| HF | e8e60cd19540 | 69f129d529fe | 40 | c507a180ec1d |
| HP | e8e60cd19540 | a66882bf491d | 79 | 274d8814828a |

FLAGS L41 和 PANIC L79 在固定 time 与 direct master 都命中，两个分支上的对应原物相同。历史 master e8e60cd19540 的两份 Blob、相应行分别复核。M 的启动引句逐字对 direct master 公约 L6，self_check 三项各为 6、6、0。P5 以给定架构、类型和 FLAGS L41、L58–62 限定源码。P7/P8 对原笔门、原签及增补分别定位。P9 只作授权的文本、定义、分支、原窗和成果回读，完整本地 P9 为 NOT_RUN。P10 读 YAML、Markdown 和原 DOT。P11 的 34、38、57、187、218 仅用于定位既有主题。P12 按六件和双方独立见证计数。项目运行、编译、Graphviz、VM、介质访问与安全测试均为 NOT_RUN。

P13 取本席原生零起序号 385，UTC 2026-12-20T13:56:36.108Z，事件短摘要 3f64656d18a6。截至该时点累计输入 7377098，含缓存输入 6973993，输出 28308，含推理输出 3843，总计 7405406，单次输入峰值 239956，客户端可见上下文窗 258400。作者原生 P13 样本 393 亦与 M 所报时点和数值核同。

来源别名仅在本原件中按下表展开。成员摘自固定版本的同一归档并按成员原字节核量。具名私有原笔仅列来源用途、字节计量和短摘要。

| 键 | 原件路径或原笔用途 | 固定版本 | B/LF/CR/TAB | Blob 短12 | SHA-256 短12 |
| --- | --- | --- | --- | --- | --- |
| G01 | agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md | 030112e58c5a | 90690/610/0/0 | ddc6117ded77 | 199d80aca4e3 |
| G02 | agent-workspace/README.md | 030112e58c5a | 4893/52/0/0 | 1deef3891013 | 3eacc59b473a |
| G03 | agent-workspace/conventions.md | 030112e58c5a | 6041/63/0/0 | ca21465d1319 | 78cf52c177ed |
| G04 | agent-workspace/tasks/00-gpt-task-protocol-v2.md | 030112e58c5a | 10239/117/0/0 | ebb0e304cf48 | 3a38f239f4a8 |
| G05 | agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md | 030112e58c5a | 9294/108/0/0 | 4d22d565ab9e | 87611ad53e68 |
| G06 | agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md | 030112e58c5a | 3542/41/0/0 | a0156f00594d | 9fbdaf9a174b |
| G07 | agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md | 030112e58c5a | 3392/45/0/0 | 9a8b0d039cef | 3c4665950f27 |
| G08 | agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md | 030112e58c5a | 6281/79/0/0 | 2dd70d822b3b | a60f26834a71 |
| G09 | agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md | 030112e58c5a | 6476/68/0/0 | 3b92828411e5 | 4170527390d2 |
| G10 | agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md | 030112e58c5a | 4821/58/0/0 | ae8f04daa248 | e2f8e1ad062d |
| G11 | agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md | 030112e58c5a | 5479/65/0/0 | c84b0e04c524 | 256e51a561a5 |
| G12 | agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md | 030112e58c5a | 7060/68/0/0 | a66d24912f6f | 94610f2cbccc |
| G13 | agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md | 030112e58c5a | 15159/140/0/0 | 9ad1f8667620 | b48ecd092860 |
| G14 | agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md | 030112e58c5a | 4714/59/0/0 | 5f2b12f75534 | 078c013e797e |
| G15 | agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md | 030112e58c5a | 10466/67/0/0 | 56dddd4d796d | 15df133f06ce |
| G16 | agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md | 030112e58c5a | 14981/122/0/0 | 968a986742bb | 5663f6a293fe |
| G17 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/06-independent-design/49-common-guidance-1.1-r10.359-release.md | 016ab9422da4 | 3703/17/0/0 | 5118bd5f0696 | 747381e11a89 |
| G18 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/04-pack.md | 590e4eb16508 | 8179/35/0/0 | adf45318ba17 | d93ef66c34dc |
| G19 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/05-distribution.md | 590e4eb16508 | 4787/33/0/0 | a2ba14792c3d | 2895ff5b585b |
| G20 | current/behavior-guidance-entry.md | b234c6c91a2e | 5777/49/0/0 | 881fd8c1076e | b6f90a7ded46 |
| G21 | agent-guidance/model-registry.md | b234c6c91a2e | 18054/94/0/0 | 0924de22a54d | d028276fd654 |
| G22 | README.md | 273f02080353 | 9030/44/0/0 | 03e50b9c9723 | 6470d9888f7e |
| G23 | commands/receive-mnemosyne-handoff.md | 273f02080353 | 5563/86/0/0 | 4db4a5ceaaff | 27c9c8ae49f3 |
| G24 | current/human-approved-spec.md | 273f02080353 | 26857/272/0/0 | 058bdbbe3ccb | 6565dda20b88 |
| G25 | notes/registries/project-research-display-name-registry-v0.1.md | 273f02080353 | 58846/595/0/0 | 725d789916fb | 44623fc0b5cd |
| G26 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/07-review-kit.tar.gz · README.md | 590e4eb16508 | 2607/19/0/0 | 674f0eddb672 | 2022395d8ee4 |
| G27 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/07-review-kit.tar.gz · archive/agent-guidance/norm-candidates/README.md | 590e4eb16508 | 7073/94/0/0 | bf1aa1bcdd26 | 8a04c2610fe0 |
| G28 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/07-review-kit.tar.gz · FULL-RULES.md | 590e4eb16508 | 103946/572/0/0 | f418cf329390 | c875594cc212 |
| C294 | agent-workspace/lead/MYOS2-LEAD-002/294-kernel-fat-first-cluster-fields-contract.md | 030112e58c5a | 81102/736/0/0 | 20b9aafc998c | 231eb994b5f5 |
| AD223 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PENDING-SIGNAL-SELECTION-223-review.md | 030112e58c5a | 139816/747/0/0 | 5e9a02bd6940 | 634155be48f0 |
| K223 | agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-20-pending-signal-selection223-reviewed-fat-first-cluster-fields224.md | 030112e58c5a | 11904/174/0/0 | 16161845b88f | 7b64a62dd01b |
| OWNER | Owner 原生授权及最新登记后决 | 本机具名原笔 | 2766/54/0/0 | 3ee01b14a7ec | 8634d134f8c5 |
| ASSIGN | 224 本人实派绑定 | 本机具名原笔 | 655/17/0/0 | fbe069242933 | df1ead7198b3 |
| READ28 | 224 本人 28 项逐段确认原账 | 本机具名原笔 | 19448/699/0/0 | b683653fd1bb | fa3e6725e898 |
| G00 | 224 本人首次 G00 复核 | 本机具名原笔 | 4961/261/0/0 | 0c1415ea4640 | 74720240a506 |
| REL223 | 223 裁定、检查点、294 合同同轮发表读回 | 本机具名原笔 | 4672/255/0/0 | ffe451c3f706 | 399db870bf7f |
| FLAGS | mykernel/scripts/options_flags.cmake | a039d9803ade | 2658/84/0/87 | 6019436417ad | 67d64e8ae02f |
| PANIC | mykernel/debug/panic.c | a039d9803ade | 6472/213/0/210 | 2e9d5b195559 | 08104a5fa836 |
| MF | mykernel/scripts/options_flags.cmake | 265f8a5a04cd | 2658/84/0/87 | 6019436417ad | 67d64e8ae02f |
| MP | mykernel/debug/panic.c | 265f8a5a04cd | 6472/213/0/210 | 2e9d5b195559 | 08104a5fa836 |
| HF | mykernel/scripts/options_flags.cmake | e8e60cd19540 | 2546/78/0/83 | 69f129d529fe | fb42dce04a4a |
| HP | mykernel/debug/panic.c | e8e60cd19540 | 6476/213/0/210 | a66882bf491d | 45f2862ffa29 |
| CM | agent-workspace/conventions.md | 265f8a5a04cd | 6041/63/0/0 | ca21465d1319 | 78cf52c177ed |
| FIRST224 | MyOS2:224:U224-01 首次登记原笔 | 本机具名原笔 | 48367/2010/0/0 | 927927632c3a | 2e3fca213ea3 |
| A | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/facts-and-boundaries.yaml | 1031eea0aeac | 324242/154/0/0 | b3039cec8ecd | c3a620e3bc2a |
| B | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/kernel-fat-first-cluster-fields-paths.dot | 1031eea0aeac | 370092/175/0/0 | 467724c2489a | f6c63a606845 |
| E34 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-lookup-callback-34/evidence.md | f87b6085b1a0 | 20263/767/42/472 | 6365f2bc7d32 | 14d21ff3a81b |
| E38 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-fat-superblock-binding-38/evidence.md | f87b6085b1a0 | 17203/727/0/327 | ec6c84983d32 | 1af080f6124b |
| T57 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-fat-directory-mutation-57/fat-directory-mutation.md | f87b6085b1a0 | 17243/105/0/0 | 7d9998ff60ca | f86aa9e841a9 |
| C187 | agent-workspace/lead/MYOS2-LEAD-002/257-kernel-fat-alias-checksum-contract.md | d5076b113920 | 43920/324/0/0 | bac242a091f9 | 9dac460c2c29 |
| C218 | agent-workspace/lead/MYOS2-LEAD-002/288-kernel-fat-mode-attrs-contract.md | d5076b113920 | 47740/395/0/0 | 8c69b05cae85 | b5bd3cffb820 |
| T | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/kernel-fat-first-cluster-fields.md | 1031eea0aeac | 53458/187/0/0 | c2f37aa85d85 | a4dc728b4cf8 |
| D | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/deferred-findings.yaml | 1031eea0aeac | 1593474/417/0/0 | 03eb91bfa6d5 | 1610699ef7b1 |
| E | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/evidence.md | 1031eea0aeac | 325923/410/4/16 | b7ce3b611efc | 97113776295e |
| H | mykernel/include/linux/fs/fat.h | a039d9803ade | 15739/463/0/1058 | 2e27019fd65d | 14bde1c6a4a9 |
| V | mykernel/fs/fat/namei_vfat.c | a039d9803ade | 7966/322/0/298 | ab8f748f3b82 | 6542e80090fd |
| W | mykernel/fs/fat/myos_fat32.c | a039d9803ade | 13764/509/509/626 | 447307aaa4b1 | 04503a4f9a52 |
| N | mykernel/fs/fat/myos_fat32_namei.c | a039d9803ade | 5258/208/0/210 | 9b834043d7c7 | 0101e46d0637 |
| U | mykernel/include/uapi/linux/msdos_fs.h | a039d9803ade | 7817/215/0/949 | bab4f2fcbc97 | fb6501783613 |
| U64 | mykernel/include/uapi/asm-generic/int-ll64.h | a039d9803ade | 874/38/0/53 | 14802a5ae5f4 | 99eec9bd74a3 |
| LT | mykernel/include/uapi/linux/types.h | a039d9803ade | 1984/66/0/105 | a4b78ee2a072 | c5be57340275 |
| FS | mykernel/include/linux/fs/fs.h | a039d9803ade | 121597/3508/0/6577 | fe527991618b | a05313d1cfc5 |
| TY | mykernel/include/linux/kernel/types.h | a039d9803ade | 6524/240/0/521 | ef531baa8317 | 455ddf978d1c |
| PXT | mykernel/include/uapi/asm-generic/posix_types.h | a039d9803ade | 2559/101/0/189 | 0246766d9a75 | 7777dfce7eee |
| I64 | mykernel/include/linux/kernel/asm-generic/int-ll64.h | a039d9803ade | 906/41/0/79 | 101d49bbd30f | e169e4f1c4f8 |
| F | mykernel/include/linux/fs/fat32.h | a039d9803ade | 4376/180/180/315 | f03f3c0c1ec7 | 663bc705798b |
| A223 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/facts-and-boundaries.yaml | f87b6085b1a0 | 644647/136/0/0 | 76dc2f7e2855 | 85ecc6e13877 |
| B223 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/kernel-pending-signal-selection-paths.dot | f87b6085b1a0 | 722678/162/0/0 | fefa87fcdca2 | cead844c6285 |
| S | mykernel/lock_IPC/signal/signal.c | a039d9803ade | 32872/1235/0/1698 | 252357bc7a70 | c948a602168c |
| ST | mykernel/lock_IPC/signal/signal_types.h | a039d9803ade | 6688/246/0/503 | e715cf681555 | e4ef9574f0c4 |
| SIG | mykernel/include/uapi/asm-generic/signal.h | a039d9803ade | 1411/68/0/132 | c7b7ef8cc387 | b23e9d472110 |
| D223 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/deferred-findings.yaml | f87b6085b1a0 | 2582941/397/0/0 | 62bc7bbd29f8 | 2ccea048c790 |
| E223 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/evidence.md | f87b6085b1a0 | 503497/304/0/66 | e482b286dad6 | f8fa637a66ff |
| C293 | agent-workspace/lead/MYOS2-LEAD-002/293-kernel-pending-signal-selection-contract.md | d5076b113920 | 134226/889/0/0 | 98cd9123bc33 | dc3ff4577e93 |
| TT | mykernel/sched/task/task_types.h | a039d9803ade | 20618/759/0/1359 | 87518a05fa49 | 4ebd33f2c690 |
| PID | mykernel/sched/task/pid_const.h | a039d9803ade | 1691/56/0/81 | 5be8a2042d12 | 7ae6537ef515 |
| W64 | mykernel/arch/x86_64/include/asm/uapi_bitsperlong.h | a039d9803ade | 350/15/0/10 | 4870cf573ea1 | 4c87313357df |
| LD | mykernel/lock_IPC/lock_ipc_type_declaration.h | a039d9803ade | 1536/57/0/44 | 6acb384801f0 | 5290d8db61c1 |
| AD222 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-FUNCTION-COORDINATES-222-review.md | d5076b113920 | 125652/738/0/0 | be1000e11558 | 2d680b93b7bb |
| OD174 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/deferred-findings.yaml | b1399c949365 | 3411/84/0/0 | c81b9a45724b | 398b6196d06c |
| OD175 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/deferred-findings.yaml | 3221fd6694e9 | 19412/562/0/0 | a66a6c581707 | 5ecce74e398f |
| OD176 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/deferred-findings.yaml | bebc77514916 | 16324/511/0/0 | 77c1375c5c4a | 28dcd06f772c |
| OD177 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-integer-rounding-177/deferred-findings.yaml | b96fa017a84c | 25375/901/0/0 | 49c4f06742a6 | f79eb0bea32a |
| OD178 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bit-rotation-sign-extension-178/deferred-findings.yaml | 44222d7c168a | 27938/952/0/0 | c55110b0bba0 | e3422e41eb11 |
| OD179 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/deferred-findings.yaml | 6ffe327fdab7 | 27675/833/0/0 | 0366cee79d7c | 1aa7483a310e |
| OD180 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/deferred-findings.yaml | 341c0ed276d6 | 16136/568/0/0 | 441fb44a45b7 | f493b3e6e9e5 |
| OD181 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-device-number-fields-181/deferred-findings.yaml | f604678d9ef1 | 31409/904/0/0 | 3dc3a8a1770b | aa103613d1de |
| OD182 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/deferred-findings.yaml | 792c5000c8c5 | 33042/821/0/0 | e4507e5d6c53 | cc9d65f15dd7 |
| OD183 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/deferred-findings.yaml | e6afac9fce0a | 35447/783/0/0 | e9a32ec83af6 | f90cf6343285 |
| OD184 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/deferred-findings.yaml | 2c5f2b3a0c4c | 47082/1135/0/0 | 54639bb4ce70 | ecb6348da76a |
| OD185 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/deferred-findings.yaml | 3e453ef865ee | 62106/1921/0/0 | b0868cf01fcd | ac18921c7d91 |
| OD186 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/deferred-findings.yaml | a920ec4d1014 | 113657/3794/0/0 | 56094b21993c | f10fc78cfaee |
| OD187 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/deferred-findings.yaml | c7ec472fb901 | 43125/951/0/0 | 9e1ff679245e | ccc0bdf06a36 |
| OD188 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/deferred-findings.yaml | 40460128d004 | 45338/955/0/0 | a7234c53395b | 40c213b784e2 |
| OD189 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/deferred-findings.yaml | e8a607809191 | 81932/2201/0/0 | cbf9e9cb4833 | 9a332a0f31e3 |
| OD190 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/deferred-findings.yaml | 06c13a4e7176 | 82973/945/0/0 | d96df92b3c61 | 4c0e6b702b99 |
| OD191 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/deferred-findings.yaml | bca848e9ff22 | 111371/1953/0/0 | d4d815625f1d | e15fc8599a69 |
| OD192 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/deferred-findings.yaml | 5d728b2a17cd | 156313/3443/0/0 | 58841c9fb573 | b01ced01cebc |
| OD193 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/deferred-findings.yaml | 6d5a42f56122 | 82024/266/0/0 | f88a0a4333ba | 63c4238d7a8d |
| OD194 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/deferred-findings.yaml | 1c334a46913b | 72021/315/0/0 | f7244bcd63b3 | e1bf4828b866 |
| OD195 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/deferred-findings.yaml | 5609a30d6b6b | 95214/233/0/0 | cf9118a9a75f | 920039973601 |
| OD196 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/deferred-findings.yaml | c1f4a50dcee0 | 68588/175/0/0 | 6a73a3eb70f8 | b2bebf2b1a83 |
| OD197 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/deferred-findings.yaml | cc6afad68774 | 132481/252/0/0 | 76c29ce79ada | 0a54c8e9ff91 |
| OD198 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/deferred-findings.yaml | b726e21576be | 100922/418/0/0 | 2e987252e037 | fea5f53d413e |
| OD199 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-cache-settings-199/deferred-findings.yaml | e0e958f2f59d | 148153/170/0/0 | 7ec8b1f35322 | 638b82133d74 |
| OD200 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/deferred-findings.yaml | 1e3cea1b4afd | 67022/166/0/0 | beebd5fe6c80 | 6668aecdfb02 |
| OD201 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-count-page-orders-201/deferred-findings.yaml | 98129d5da5ed | 55956/174/0/0 | 3275c3664b30 | 54578677248f |
| OD202 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/deferred-findings.yaml | 477102a8ac40 | 78317/149/0/0 | 92c677039d6b | 2c80d3477f0d |
| OD203 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/deferred-findings.yaml | a057d8d960e4 | 124323/152/0/0 | c5be26050255 | 24636fd04f4a |
| OD204 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/deferred-findings.yaml | 37f4f7283f87 | 121409/159/0/0 | 0c80e8b70623 | 0ac02c128bf1 |
| OD205 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/deferred-findings.yaml | 8a36a195b4bd | 198741/167/0/0 | 5c86e7df9055 | 617f39ab4f3c |
| OD206 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fs-type-registry-206/deferred-findings.yaml | f0a53e9be8cc | 405453/692/0/0 | 82d096df3a93 | 18777c307309 |
| OD207 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/deferred-findings.yaml | b95a7b943914 | 588021/1328/0/0 | 52d13a9cc2a1 | 1e38ed4e0226 |
| OD208 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/deferred-findings.yaml | 00c3e397cfe8 | 364172/5850/0/0 | b57b7087955b | dda1739f0f24 |
| OD209 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/deferred-findings.yaml | c1aa06f3db5c | 519924/1210/0/0 | 688599f4a9fc | 8272de7c57d6 |
| OD210 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/deferred-findings.yaml | 70ec23a6e021 | 834185/187/0/0 | e92eca9bbbae | 88d0507a6ab3 |
| OD211 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/deferred-findings.yaml | 65bdd0f9361d | 919946/201/0/0 | d9c39d4bd39f | 7614e8786fd1 |
| OD212 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/deferred-findings.yaml | 3c125777367a | 789007/505/0/0 | 929aa725b8da | 94b0e5417ead |
| OD213 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/deferred-findings.yaml | ec37b2660cd3 | 586728/1976/0/0 | 9353dd80a875 | f3fd0791c6dc |
| OD214 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/deferred-findings.yaml | ab5082b86f47 | 922839/3213/0/0 | 44c196272970 | 11a17f1313d4 |
| D215 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/deferred-findings.yaml | db74f81d30f9 | 1721828/4930/0/0 | a7db623e07f0 | 57a495c5ff25 |
| D216 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/deferred-findings.yaml | d4b4805b5cd6 | 2152991/3771/0/0 | cbb2c3667c7d | 72272935a77f |
| D217 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/deferred-findings.yaml | aac6ed240413 | 514834/127/0/0 | 522770f17858 | c3314f23ade2 |
| D218 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-mode-attrs-218/deferred-findings.yaml | de0a3519c60a | 392099/462/0/0 | 34dcb3a025d1 | 97c844b52a87 |
| D219 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/deferred-findings.yaml | 10f03c00a907 | 230627/469/0/0 | 299336a5d1dc | 5a34a8435425 |
| D220 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/deferred-findings.yaml | b66fb134d84a | 172681/118/0/0 | 43586e51f037 | 94222f59b7f4 |
| D221 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/deferred-findings.yaml | 9810123f7254 | 563231/303/0/0 | 1e92fd7efea2 | d35909090da6 |
| D222 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/deferred-findings.yaml | bff88e261b48 | 866918/369/0/0 | 6162a2c185ce | 0bf61f3694bb |
| AD216 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-LIST-RANGE-DEQUEUE-216-review.md | fb4ade2a42e6 | 42797/477/0/0 | 5d0b2f18055f | 4a9b0044ed38 |
| AD217 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-HEADER-FIELDS-217-review.md | 9f65da6ac127 | 45670/470/0/0 | 9121304edeb8 | da68b0cb4214 |
| AD218 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-MODE-ATTRS-218-review.md | 4efb1ded810c | 46482/496/0/0 | 436d056b89aa | b7edced5fecf |
| AD219 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-UID-GID-PROJECTIONS-219-review.md | 4b8a76aaa23b | 51617/432/0/0 | f2c41e3637b9 | a7a79ac7fb59 |
| AD220 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-NICE-PRIORITY-SCALES-220-review.md | 0de5284423b3 | 60123/557/0/0 | 64be0b268f72 | 8367dae23244 |
| AD221 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221-review.md | 2fd93f4a9be7 | 80930/562/0/0 | 263cbabaad1c | e645cd2bb246 |

本席技术裁定与正式文档裁定限此执行提交。采纳、发表和下一批派单由 X17 另行办理。

独审签署　MYOS2-LEAD-002-CODEX-REVIEW-224　01a293b4-afe2-7703-b02f-032955559976　gpt-6.2-astra / max　UNATTESTED　2026-12-20T21:59:10.227+08:00（上海）。
