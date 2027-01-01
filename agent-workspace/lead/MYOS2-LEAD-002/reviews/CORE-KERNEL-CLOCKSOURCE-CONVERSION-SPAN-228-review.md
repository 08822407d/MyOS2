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
- agent-workspace/lead/MYOS2-LEAD-002/298-kernel-clocksource-conversion-span-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-clocksource-conversion-span-228/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-clocksource-conversion-span-228/kernel-clocksource-conversion-span.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-clocksource-conversion-span-228/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-clocksource-conversion-span-228/kernel-clocksource-conversion-span-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-clocksource-conversion-span-228/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-clocksource-conversion-span-228/evidence.md
open_questions:
- R228-01 的头文件守卫和 Debug／发行两分支需逐件给实际行与用途。
- R228-02 的项目规范需把完整 ref 直接绑定到十六份固定对象。
- R228-03 的两对金丝雀需具名登记实际比较时点和原证。
- 78 个技术待证门继续沿原件办理。U228-01 另需 Owner 授权指定构建及同次调用和消费的非敏感原证。
followup_id: CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228
role_instances:
  coordinator:
    task_id: 01a291e4-a608-7b33-b178-45ff34624829
    canonical: MYOS2-A-X17
    client_model: gpt-6.3-astra
    client_effort: ultra
    backend_attestation: UNATTESTED
  author:
    task_id: 01a2945f-02de-7380-96ba-63797f59c4c8
    canonical: MYOS2-LEAD-002-CODEX-EXEC-88
    client_model: gpt-6.2-sol
    client_effort: max
    backend_attestation: UNATTESTED
  review:
    task_id: 01a29474-dbe7-7302-97fe-c183f274476b
    canonical: MYOS2-LEAD-002-CODEX-REVIEW-228
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
  design:
    task_id: 01a29482-25ad-76c0-821a-6cfca0a6d1f2
    canonical: MYOS2-LEAD-002-CODEX-DESIGN-229
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
author: MYOS2-LEAD-002-CODEX-EXEC-88
independent_review_by: MYOS2-LEAD-002-CODEX-REVIEW-228
successor_design_by: MYOS2-LEAD-002-CODEX-DESIGN-229
published_by: MYOS2-A-X17
reviewed_exec_short12: 653a77340578
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
author_P6: 9/9/0
independent_recheck_P6: 9/9/0
independent_report_sha256_short12: 8c174a1b815b
designed_contract_sha256_short12: dcd229f9b021
D00:
- R228-01
- R228-02
- R228-03
closed_items:
- R227-01
actual_exec_G04: PASS
lead_G04_at_publication: PENDING_POST_PUBLICATION
full_local_P9: NOT_RUN
---

# 第228批独立技术裁定与主线采纳

第 228 批有界源码模型通过。两图各 80/61/19/61，每图三样 30/23/7/23，P6 为 9/9/0。R227-01、D00-227 签闭。R228-01、R228-02、R228-03 分别退回条件源码窗、规范完整 ref、金丝雀比较时点。D00-228 开放。审后账 118/3/78/199。

本席具名原件供 MYOS2-A-X17 核验采纳。

MYOS2-LEAD-002-CODEX-EXEC-88 已完成本人 G04 并 STOP_WRITING。[唯一作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7890996137)

技术裁定原文由 MYOS2-LEAD-002-CODEX-REVIEW-228 提交。MYOS2-A-X17 核验版本、署名及范围后采纳。MYOS2-LEAD-002-CODEX-DESIGN-229 提交[后继合同](../299-kernel-ktime-order-predicates-contract.md)。

以下为独审原件，SHA-256 短12 为 `8c174a1b815b`。

---
task_id: "MYOS2-LEAD-002-CORE-CHECK-01"
track_id: "MYOS2-LEAD-002"
followup_id: "CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228"
batch: 228
record_type: "signed_independent_review"
evidence_class: "固定源码、实发六件、八案整数核算、原生回执及历史原门"
produced_by: "gpt-6.2-astra"
reviewed_by: "MYOS2-LEAD-002-CODEX-REVIEW-228"
reviewer_task_id: "01a29474-dbe7-7302-97fe-c183f274476b"
client_model: "gpt-6.2-astra"
client_reasoning_effort: "max"
model_per_owner: "gpt-6.2-astra / max"
backend_attestation: "UNATTESTED"
subscription: "existing_only"
date: "2026-12-21T01:30:00.136+08:00"
date_timezone: "Asia/Shanghai"
base_snapshot: "refs/remotes/origin/time @ a039d9803ade"
reviewed_exec: "653a77340578"
exec_parent: "4e2486c25b41"
released_lead: "9f45df56fa73"
phase: 2
status: "final"
technical_acceptance: "PASS_BOUNDED_SOURCE_MODEL"
formal_acceptance: "RETURN_DOCUMENTATION"
D00: ["R228-01","R228-02","R228-03"]
closed_items: ["R227-01"]
author_P6: "9/9/0"
recheck_P6: "9/9/0"
P1: 0
full_local_P9: "NOT_RUN"
project_runtime: "NOT_RUN"
open_questions: ["R228-01 的头文件守卫和 Debug／发行两分支需逐件给实际行与用途。","R228-02 的项目规范需把完整 ref 直接绑定到十六份固定对象。","R228-03 的两对金丝雀需具名登记实际比较时点和原证。","78 个技术待证门继续沿原件办理。U228-01 另需 Owner 授权指定构建及同次调用和消费的非敏感原证。"]
inputs_read: ["agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md","agent-workspace/README.md","agent-workspace/conventions.md","agent-workspace/tasks/00-gpt-task-protocol-v2.md","agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md","agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md","agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md","agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md","agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md","agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md","agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md","agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md","agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md","agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md","agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md","agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md","reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/06-independent-design/49-common-guidance-1.1-r10.359-release.md","reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/04-pack.md","reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/05-distribution.md","current/behavior-guidance-entry.md","agent-guidance/model-registry.md","README.md","commands/receive-mnemosyne-handoff.md","current/human-approved-spec.md","notes/registries/project-research-display-name-registry-v0.1.md","07-review-kit.tar.gz!README.md","07-review-kit.tar.gz!archive/agent-guidance/norm-candidates/README.md","07-review-kit.tar.gz!FULL-RULES.md","agent-workspace/lead/MYOS2-LEAD-002/298-kernel-clocksource-conversion-span-contract.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-E820-MAP-LABELS-227-review.md","agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-21-e820-map-labels227-reviewed-clocksource-conversion-span228.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-clocksource-conversion-span-228/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-clocksource-conversion-span-228/kernel-clocksource-conversion-span.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-clocksource-conversion-span-228/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-clocksource-conversion-span-228/kernel-clocksource-conversion-span-paths.dot","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-clocksource-conversion-span-228/evidence.md","第 228 批作者个人 read-ledger.json","第 228 批实派 author.json","第 226–230 窗 Owner 授权及后决 owner-resume.json","第 228 批作者首次 author-g00/verified.json","mykernel/scripts/options_flags.cmake","mykernel/debug/panic.c","U228-first-record.json","mykernel/time/clocksource/clocksource.c","mykernel/time/clocksource/clocksource.h","mykernel/time/clocksource/clocksource_api.h","mykernel/include/linux/kernel/minmax.h","mykernel/include/linux/kernel/limits.h","mykernel/include/linux/kernel/asm-generic/int-ll64.h","mykernel/include/uapi/asm-generic/int-ll64.h","agent-workspace/lead/MYOS2-LEAD-002/147-user-timekeeping-readout-contract.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-USER-HPET-ENABLE-CLOCKSOURCE-102-review.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-timekeeping-readout-103/evidence.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-rtc-wall-clock-104/evidence.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-timekeeping-readout-103/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/kernel-e820-map-labels.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/deferred-findings.yaml","U227-first-record.json","agent-workspace/lead/MYOS2-LEAD-002/297-kernel-e820-map-labels-contract.md","第 227 批作者首次 author-g00/verified.json","mykernel/include/linux/kernel/asm-generic/div64.h","mykernel/include/linux/kernel/types.h","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226-review.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-integer-rounding-177/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bit-rotation-sign-extension-178/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-device-number-fields-181/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-cache-settings-199/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-count-page-orders-201/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fs-type-registry-206/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-mode-attrs-218/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/deferred-findings.yaml","U226-first-record.json","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/evidence.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/kernel-workqueue-idle-threshold-paths.dot","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/evidence.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/kernel-e820-map-labels-paths.dot","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-LIST-RANGE-DEQUEUE-216-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-HEADER-FIELDS-217-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-MODE-ATTRS-218-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-UID-GID-PROJECTIONS-219-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-NICE-PRIORITY-SCALES-220-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-FUNCTION-COORDINATES-222-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PENDING-SIGNAL-SELECTION-223-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-FIRST-CLUSTER-FIELDS-224-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-SIGNAL-MASK-WORD-EDITS-225-review.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/kernel-pending-signal-selection-paths.dot","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/kernel-fat-first-cluster-fields-paths.dot","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/kernel-signal-mask-word-edits-paths.dot","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-hpet-enable-clocksource-102/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-timekeeping-readout-103/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-clocksource-conversion-span-228/MANIFEST.md"]
source_range_basis: "物理行从 1 起，两端含入，原有行尾计入字节及 SHA-256 短 12。对象短码按 Git Blob。类型值按保序紧凑 UTF-8 JSON 计算。版本、原窗和签词见下列对应目录。"
---

# 第 228 批具名独审 · 时钟源周期上限与纳秒换算

第 228 批有界源码模型通过。两图各 80/61/19/61，每图三样 30/23/7/23，P6 为 9/9/0。R227-01、D00-227 签闭。R228-01、R228-02、R228-03 分别退回条件源码窗、规范完整 ref、金丝雀比较时点。D00-228 开放。审后账 118/3/78/199。

## 派单、固定对象与实际发表

本人 MYOS2-LEAD-002-CODEX-REVIEW-228（01a29474-dbe7-7302-97fe-c183f274476b），由 MYOS2-A-X17 派为独审。可见配置 gpt-6.2-astra / max，后端 UNATTESTED。Owner 于新端原生轮 01a29243-74e3-7e83-8d01-99d330fcbf12 授权接续十批，后续 01a292e0-9c08-7712-8a1e-d523b46a25ff 办理名称。阶段 2 以既有订阅承办。作者为 MYOS2-LEAD-002-CODEX-EXEC-88（01a2945f-02de-7380-96ba-63797f59c4c8），可见 gpt-6.2-sol / max、UNATTESTED。第 298 号合同、227 裁定及检查点同属 lead 9f45df56fa73。

exec 653a77340578 的唯一父提交为 4e2486c25b41。父树 2692 个非树对象的路径、模式、类型与对象号逐项相等，结果前缀原空，子树新增六件至 2698 个对象。实发六件共 1397781 字节。本人对发表席及作者两套固定、活动 Contents 和 API Blob 逐字节重开，与签前六件及本机 Git 原对象核同。D 超过单份内联内容上限，两个端点都按原件的 raw 内容再核。固定 lead、time、direct master 非树对象分别为 2073、1107、1256。[实发回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7890996137)

| 件 | 结果前缀内相对路径 | B/LF/CR/TAB | Blob / 文件 SHA | 来源 / 原窗数 | 上海实签 |
| --- | --- | --- | --- | --- | --- |
| M | MANIFEST.md | 55970/79/0/0 | da4b288406fc / 4fe3b8ad454f | 48 / 81 | 2026-12-21T01:09:44.799+08:00 |
| T | kernel-clocksource-conversion-span.md | 70490/91/0/0 | 416391d4cd41 / d619a257a661 | 31 / 167 | 2026-12-21T01:09:43.964+08:00 |
| A | facts-and-boundaries.yaml | 44315/152/0/0 | a5f1fdca3e7f / 55bf8f229af5 | 9 / 33 | 2026-12-21T01:08:29.669+08:00 |
| B | kernel-clocksource-conversion-span-paths.dot | 48981/142/0/0 | 40adea97009d / 0b7ed8795478 | 9 / 33 | 2026-12-21T01:08:29.670+08:00 |
| D | deferred-findings.yaml | 1100025/390/0/0 | 3dd9c3427c38 / f63fa756cd49 | 100 / 2563 | 2026-12-21T01:09:43.541+08:00 |
| E | evidence.md | 78000/256/0/63 | 601339bb3d28 / 7b18b7bdb524 | 21 / 152 | 2026-12-21T01:09:44.034+08:00 |

结果前缀为 `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-clocksource-conversion-span-228/`。M、T、A、B、D、E 在本目录分别指上述实际文件。A、B 先冻结，新门首笔在 01:08:35.453 签下，随后依 D、T、E、M 顺序签出。M L36–38 登记前五件的源键和签名，L68–72 的五份 Blob、文件 SHA、签名原键与签时均回到实际文件。全批 3029 处来源窗的 B/LF/CR/TAB 与含尾摘要逐项复切。

| 阶段 | 上海实取时间 | PR16 讨论 / 评审 / 行评 | PR17 讨论 / 评审 / 行评 | 正唯一 / 负零次 | 直接讨论数 |
| --- | --- | --- | --- | --- | --- |
| G00 | 2026-12-21T00:55:30+08:00 | [65, 0] / [1,0] / [0] | [100, 100, 100, 100, 57, 0] / [30,0] / [0] | 712/1765 | 184 |
| X17 | 2026-12-21T01:14:24+08:00 | [65, 0] / [1,0] / [0] | [100, 100, 100, 100, 58, 0] / [30,0] / [0] | 713/1764 | 185 |
| author | 2026-12-21T01:15:20+08:00 | [65, 0] / [1,0] / [0] | [100, 100, 100, 100, 58, 0] / [30,0] / [0] | 713/1764 | 185 |

三次均核 PR 正文、状态、head、UTF-16 长度与指纹，讨论逐页含末空页，比对原有 ID、正文、创建和更新时间。PR16 保持 open，PR17 保持 draft/open。两套 G04 各新增同一条 7890996137 作者回执，正标记各出现一次。首次 G00 的合同 Blob 01c7ebe70da3、空前缀及空闲发表锁属作者实取。作者原处于 2026-12-21T01:16:34.403+08:00 签 STOP_WRITING，主线验收当时为 PENDING。

## 两路源码复算和实际图格

time 固定 a039d9803ade。CS L153–156 声明四个按值标量、可选周期指针及 u64 局部。L162–163 中 U=2⁶⁴−1，d=m+a。DIV L44–50 先取 u32 除数，求余，以商覆盖局部被除数并产出余数。外层丢弃该余数。MIN L51 传给 L28 的比较号为严格小于，Q<h 取 Q，Q≥h 取 h。CS L172 传入 C、m−a、s，CY L92–96 以 u64 乘、右移、经 s64 返回；题设 H≤2⁶³−1，赋回 u64 H。CS L175–176 在非空时写出一次 u64 C，单位 cycles。CS L179–181 将 H 折半后返回 u64 N，单位 ns。

A 按源求 Q、r、C、P、H、N。B 另用无界整数在闭区间 [0,h] 二分求满足 x×d≤U 的最大 x，逐案证 C≤h、C×d≤U 且 C=h 或 (C+1)×d>U。再以 P 整除 2^(s+1) 直接得 N，检查 Qd+r=U、0≤r<d、H×2^s≤P<(H+1)×2^s、2N≤H<2N+2。0≤a≤m、m>0、d≤UINT_MAX、0≤s≤63，P≤C×d≤U，非空单元独立可写。V01、V02、V08 的 a 按 CS L133–135 的 11% 整除取商，其余取合同独立实参。V08 的 2⁶⁴ 用作数学分母。

| 案及合同原行 | m,s,a,h / 周期初值 | d | Q / r | 关系 / 取值 | C cycles | m−a / P | H ns | 周期写出 | N ns |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| V01 · C298 L200 | 100,0,11,0xffff / 17 | 111 | 166186883546932897 / 48 | > / h | 65535 | 89 / 5832615 | 5832615 | 65535 | 2916307 |
| V02 · C298 L201 | 100,0,11,0xffff / 空 | 111 | 166186883546932897 / 48 | > / h | 65535 | 89 / 5832615 | 5832615 | 无单元 | 2916307 |
| V03 · C298 L202 | 3,1,1,0x3fffffffffffffff / 17 | 4 | 4611686018427387903 / 3 | = / h | 4611686018427387903 | 2 / 9223372036854775806 | 4611686018427387903 | 4611686018427387903 | 2305843009213693951 |
| V04 · C298 L203 | 3,1,1,0xffffffffffffffff / 空 | 4 | 4611686018427387903 / 3 | < / Q | 4611686018427387903 | 2 / 9223372036854775806 | 4611686018427387903 | 无单元 | 2305843009213693951 |
| V05 · C298 L204 | 3,5,3,0xff / 0 | 6 | 3074457345618258602 / 3 | > / h | 255 | 0 / 0 | 0 | 255 | 0 |
| V06 · C298 L205 | 2147483648,0,2147483647,0xffffffffffffffff / 23 | 4294967295 | 4294967297 / 0 | < / Q | 4294967297 | 1 / 4294967297 | 4294967297 | 4294967297 | 2147483648 |
| V07 · C298 L206 | 1,1,0,0xffffffffffffffff / 17 | 1 | 18446744073709551615 / 0 | = / h | 18446744073709551615 | 1 / 18446744073709551615 | 9223372036854775807 | 18446744073709551615 | 4611686018427387903 |
| V08 · C298 L207 | 9,63,0,0xffffffff / 空 | 9 | 2049638230412172401 / 6 | > / h | 4294967295 | 9 / 38654705655 | 0 | 无单元 | 0 |

V03 相等取右操作数，V04 改为取左但得到同一 C。V05 因 m−a 为零而返回零，仍写出 255 cycles。V06 的除数正好取 UINT_MAX 且整除，Q 超过 32 位。V07 的乘积取 U，内层返回恰为 S64_MAX。V01、V02 的算术完全一致，出参写入分别为一次和零次。八案中 H 与 N 的单位均为 ns；八次返回、五次外部写、外部旧值实读零、输入标量回写零。

从 A 的实际 YAML 映射及 B 原始非 strict digraph 的十个真实有向箭头提取全部 160 格。对每格单独对比条件、次数、零因、前后值、实读实写、单位、终点、可能与实际出处。两图都保留 E03、E04 两条平行边。E07 只判指针，E09 才写；取 E08 的空指针直接流入折半。全图与三样由实格重数，再对回 M、T、D、E 及作者自检的每个总数。

| 边 | 尾 → 首 | 可能源窗 | A / B 取次 | A / B 零格 |
| --- | --- | --- | --- | --- |
| E01 | entry → numerator | CS.L153-156, CS.L162, LIMIT.L38 | 8/8 | 0/0 |
| E02 | numerator → cap | CS.L163, DIV.L44-50, TYPE.L122-126 | 8/8 | 0/0 |
| E03 | cap → cycles | CS.L171, MIN.L51, MIN.L28 | 2/2 | 6/6 |
| E04 | cap → cycles | CS.L171, MIN.L51, MIN.L28 | 6/6 | 2/2 |
| E05 | cycles → delta | CS.L172, CY.L94-95 | 8/8 | 0/0 |
| E06 | delta → scaled | CY.L93-95, CS.L156, CS.L172 | 8/8 | 0/0 |
| E07 | scaled → store | CS.L175 | 5/5 | 3/3 |
| E08 | scaled → margin | CS.L175, CS.L179 | 3/3 | 5/5 |
| E09 | store → margin | CS.L176, CS.L179 | 5/5 | 3/3 |
| E10 | margin → done | CS.L153-154, CS.L179, CS.L181 | 8/8 | 0/0 |

各案按 V01 至 V08 的格/取/零/总次为 10/8/2/8, 10/7/3/7, 10/8/2/8, 10/7/3/7, 10/8/2/8, 10/8/2/8, 10/8/2/8, 10/7/3/7。两图三样合计 60/46/14/46，合取覆盖十边。以下各行同时复核 E L33 与 D L43 及 FIRST228 的原样本，B 栏每格重新沿该属性回取所属实箭头。

| 图/案/边 | 取次 | 原格 / 含尾 SHA | 定义边或真实箭头 | E 证据行 |
| --- | --- | --- | --- | --- |
| A/V02/E01 | 1 | A.L77 / 8eceadbcc9a3 | A.L54 | E L158 |
| B/V02/E01 | 1 | B.L54 / 958899c4b704 | B.L52 | E L209 |
| A/V02/E02 | 1 | A.L78 / 2aefa704f11f | A.L55 | E L159 |
| B/V02/E02 | 1 | B.L63 / 460d825e9fab | B.L61 | E L210 |
| A/V02/E03 | 0 | A.L79 / 5b083fb5750f | A.L56 | E L160 |
| B/V02/E03 | 0 | B.L72 / 76f6e1bb1c65 | B.L70 | E L211 |
| A/V02/E04 | 1 | A.L80 / fdb4605af2cb | A.L57 | E L161 |
| B/V02/E04 | 1 | B.L81 / f357cb182167 | B.L79 | E L212 |
| A/V02/E05 | 1 | A.L81 / b7a62ce9e208 | A.L58 | E L162 |
| B/V02/E05 | 1 | B.L90 / 5eabc1891578 | B.L88 | E L213 |
| A/V02/E06 | 1 | A.L82 / 9194df0e9e4f | A.L59 | E L163 |
| B/V02/E06 | 1 | B.L99 / e76752cbf90b | B.L97 | E L214 |
| A/V02/E07 | 0 | A.L83 / 5ca78529c24c | A.L60 | E L164 |
| B/V02/E07 | 0 | B.L108 / c481d6b82efe | B.L106 | E L215 |
| A/V02/E08 | 1 | A.L84 / 0711152d9dbc | A.L61 | E L165 |
| B/V02/E08 | 1 | B.L117 / 9c2e0ed178c1 | B.L115 | E L216 |
| A/V02/E09 | 0 | A.L85 / 0e6f8bd4c2b0 | A.L62 | E L166 |
| B/V02/E09 | 0 | B.L126 / 1091c835291f | B.L124 | E L217 |
| A/V02/E10 | 1 | A.L86 / 3eb7550ea879 | A.L63 | E L167 |
| B/V02/E10 | 1 | B.L135 / 6e0b5058333a | B.L133 | E L218 |
| A/V03/E01 | 1 | A.L88 / da557f42bc72 | A.L54 | E L175 |
| B/V03/E01 | 1 | B.L55 / 943b15adbbc4 | B.L52 | E L226 |
| A/V03/E02 | 1 | A.L89 / 713e3d0ba536 | A.L55 | E L176 |
| B/V03/E02 | 1 | B.L64 / 74fb7709d440 | B.L61 | E L227 |
| A/V03/E03 | 0 | A.L90 / 5b083fb5750f | A.L56 | E L177 |
| B/V03/E03 | 0 | B.L73 / 744facc571b9 | B.L70 | E L228 |
| A/V03/E04 | 1 | A.L91 / 05f9828e730a | A.L57 | E L178 |
| B/V03/E04 | 1 | B.L82 / 8114f995f355 | B.L79 | E L229 |
| A/V03/E05 | 1 | A.L92 / e05f96c6c5c3 | A.L58 | E L179 |
| B/V03/E05 | 1 | B.L91 / 9ccac3d885fb | B.L88 | E L230 |
| A/V03/E06 | 1 | A.L93 / c4a37520178f | A.L59 | E L180 |
| B/V03/E06 | 1 | B.L100 / 31aef2891a17 | B.L97 | E L231 |
| A/V03/E07 | 1 | A.L94 / 5f6c2c145fd6 | A.L60 | E L181 |
| B/V03/E07 | 1 | B.L109 / 0e9f1d92197a | B.L106 | E L232 |
| A/V03/E08 | 0 | A.L95 / 5c55cb998dc5 | A.L61 | E L182 |
| B/V03/E08 | 0 | B.L118 / e447829d913c | B.L115 | E L233 |
| A/V03/E09 | 1 | A.L96 / e83f02631786 | A.L62 | E L183 |
| B/V03/E09 | 1 | B.L127 / 1ea54ecc5f8d | B.L124 | E L234 |
| A/V03/E10 | 1 | A.L97 / 70dc4336cca7 | A.L63 | E L184 |
| B/V03/E10 | 1 | B.L136 / 25df63c232eb | B.L133 | E L235 |
| A/V06/E01 | 1 | A.L121 / 4b2578f78818 | A.L54 | E L192 |
| B/V06/E01 | 1 | B.L58 / 074aaf262d15 | B.L52 | E L243 |
| A/V06/E02 | 1 | A.L122 / 9509136dbe95 | A.L55 | E L193 |
| B/V06/E02 | 1 | B.L67 / 37e6d54cb08f | B.L61 | E L244 |
| A/V06/E03 | 1 | A.L123 / 435ddb8caee7 | A.L56 | E L194 |
| B/V06/E03 | 1 | B.L76 / f62123f10cc6 | B.L70 | E L245 |
| A/V06/E04 | 0 | A.L124 / fa8eac33c018 | A.L57 | E L195 |
| B/V06/E04 | 0 | B.L85 / a4e4fa6ec391 | B.L79 | E L246 |
| A/V06/E05 | 1 | A.L125 / 3b564fd9923e | A.L58 | E L196 |
| B/V06/E05 | 1 | B.L94 / 36d73fd5e104 | B.L88 | E L247 |
| A/V06/E06 | 1 | A.L126 / 721fd7e4a0c6 | A.L59 | E L197 |
| B/V06/E06 | 1 | B.L103 / 0a8c1b98f7cd | B.L97 | E L248 |
| A/V06/E07 | 1 | A.L127 / 99bbb41f77aa | A.L60 | E L198 |
| B/V06/E07 | 1 | B.L112 / 89710d9fa9c9 | B.L106 | E L249 |
| A/V06/E08 | 0 | A.L128 / 5c55cb998dc5 | A.L61 | E L199 |
| B/V06/E08 | 0 | B.L121 / e23aa1781426 | B.L115 | E L250 |
| A/V06/E09 | 1 | A.L129 / a3954519c959 | A.L62 | E L200 |
| B/V06/E09 | 1 | B.L130 / e7d2bdb46edb | B.L124 | E L251 |
| A/V06/E10 | 1 | A.L130 / a5b7a4947c93 | A.L63 | E L201 |
| B/V06/E10 | 1 | B.L139 / d91fd0fb7277 | B.L133 | E L252 |

## 物理引文、整词查重与分支

| 槽 / 具名符号 | 定义原窗 | 逐字原窗 | E 逐字行 | B/LF/CR/TAB | 含尾 SHA | 消费命题 |
| --- | --- | --- | --- | --- | --- | --- |
| Q01 / clocks_calc_max_nsecs | CS.L153-182 | CS.L162-163 | L48–49 | 60/2/0/2 | 00ab1be8b3ff | 初始化最大无符号分子，do_div 只消费其回写的商。 |
| Q02 / clocks_calc_max_nsecs | CS.L153-182 | CS.L171-172 | L57–58 | 104/2/0/2 | 7ab3227d71d9 | 商与 mask 取 min，按 mult−maxadj 调用内层换算。 |
| Q03 / clocks_calc_max_nsecs | CS.L153-182 | CS.L175-176 | L66–67 | 39/2/0/3 | 92f3d91bda52 | 指针非空时写出局部周期数。 |
| Q04 / clocks_calc_max_nsecs | CS.L153-182 | CS.L179-181 | L75–77 | 38/3/0/2 | 2a0349bc5b2c | 局部纳秒值右移一位并返回。 |
| Q05 / clocksource_cyc2ns | CY.L92-96 | CY.L93-95 | L85–87 | 104/3/0/7 | 4bb40f007dee | 无符号 64 位积先形成，再右移，函数返回 s64。 |
| Q06 / do_div | DIV.L44-50 | DIV.L45-49 | L95–99 | 160/5/0/40 | fcf6bd00eea6 | 宏将 base 存为 uint32_t、求余、回写商并产出余数。 |
| Q07 / __cmp | MIN.L28 | MIN.L28 | L107–107 | 50/1/0/2 | 83f125d213cd | 条件为真返回左值，否则返回右值。 |
| Q08 / min | MIN.L51 | MIN.L51 | L115–115 | 34/1/0/2 | b10bf45d30af | 实际 min 把严格小于比较传入 __cmp。 |
| Q09 / clocksource_max_adjustment | CS.L127-136 | CS.L133-135 | L123–125 | 63/3/0/3 | 8c832f8de907 | 先以 u64 乘 11，以 100 作除数，返回商的 u32 值。 |

M/T/A/B/D/E 的实标数为 0/0/0/0/0/9，9 个连续 1–5 行源码窗含 TAB、空行及行尾逐字相等。P6 9/9/0。P1 对六件、发表回执、作者公开摘要、本具名原件和本席公开摘要均为零次。P10 限静态文本解析与不可变对象。完整本地 P9、项目运行均为 NOT_RUN。

| 固定面 / 搜索域 | clocks_calc_max_nsecs | clocksource_cyc2ns | clocksource_max_adjustment | clocksource_update_max_deferment |
| --- | --- | --- | --- | --- |
| lead_before_298 | 0/0 | 0/0 | 2/3 | 0/0 |
| lead_current | 1/7 | 1/2 | 3/5 | 1/1 |
| exec_before_228 | 0/0 | 0/0 | 3/7 | 0/0 |
| time_source | 2/3 | 2/4 | 1/4 | 1/1 |

每格给固定整词的文件数/物理行数。前两 lead 依次为 f136ed264db4、9f45df56fa73，exec 父为 4e2486c25b41，三者查 agent-workspace。time 查 mykernel。外层的三处为 CS L139 说明、L153 定义、API L20 声明。CY 的 L94–95 被 CS L172 直接使用，CS L265 的延后更新是注释。AD102 L102、245–252 和 C103 L105–111、E103 L50–56、66–70、76–79、85–87、93–95 已覆盖 11% 调整、sec、守卫与重算。当前研究对象是五参接口及同次周期与纳秒输出。

P3 本席实际比较于 2026-12-21T01:26:46.940+08:00。直接 refs/remotes/origin/master @ 265f8a5a04cd 与 refs/remotes/origin/time @ a039d9803ade 对应两文件相同。历史 source-master:HEAD @ e8e60cd19540 另取。固定 flags 的 time/direct L41 含尾 cbbe2a0a6613，历史 L40 c507a180ec1d；panic 的 time/direct L79 fbc05cdd7f27，历史 L79 274d8814828a。两对各自整行命中 1、交叉命中 0。M L31 的启动引文逐字对应 direct master 公约 L6，含尾 35a326e1d050。作者成品的时点登记列入 R228-03。

## R227-01 与 D00-227 的独立签闭

T228 L33 与 D228 L38 各自的 /repair_r227_01 为 10237 字节一行，含尾 c18511177c9a。分别用本件的版本、原窗及类型化键重开七笔消费，两个入口都能独立取得 T227、D227、FIRST227、C297、G00_227、AD227。旧 G00 在 00:04:01 实取，U227-01 于 00:11:30.993 首登，均为上海时间。

| 实有旧窗 / 含尾 SHA | 旧消费键 | 原类型 / 值 SHA | 实际旧用途 |
| --- | --- | --- | --- |
| T227.L28 / 228a477d8bf8 | `/source_ranges/C297.L545` | dict / 7ea388e4d118 | 实际 G00/门作用 |
| T227.L29 / 5f8d985d1aad | `/consumption_index/scope_delta/current/1` | str / 2b53ccc8bb59 | 与 80 批范围对照的现用导航 |
| D227.L27 / 3d5a57fa687c | `/source_ranges/C297.L545` | dict / 0df3aeb0b38d | 本席首次原笔实取来源 |
| D227.L41 / 5a277a45ec9c | `/new_technical_gap/related_batch80/current/1` | str / 2b53ccc8bb59 | 原门沿用旧导航 |
| D227.L42 / b1321e3cea61 | `/new_technical_first_original/ranges/C297.L545` | str / 2b53ccc8bb59 | 首登原件范围字典中的同名键值 |
| FIRST227.L55 / d9d2150594a9 | `/related_batch80/current/1` | str / 2b53ccc8bb59 | 首登 80 批比较原导航 |
| FIRST227.L3743-3760 / 4a328d991b83 | `/source_ranges/C297.L545` | dict / 7ea388e4d118 | 首笔保留“实际 G00/门作用”及 1/1/0/0 |

C297 L545 的原字节为一个 LF，含尾 01ba4719c80b，两件的用途均登记为旧错引。C297 L538（bb5260a501f6）规定技术门、另授和实证，L540（befe43f226a0）规定 G00，L544（f03ff230418e）规定发表和阶段。实际预检原件另取 G00_227 L2–3、4–9、249–251、264–269。正 703、负 1710、旧讨论相同；当次合同 Blob 7c7f822c39db、前缀空和锁闲。首笔另取 FIRST227 L2–14、15–22。以下 31 个键均分别从 T 与 D 核类型、原行、值与用途。

| 原字段行 / 含尾 SHA | 精确键 | 类型 | 公开读数 | 原值 SHA |
| --- | --- | --- | --- | --- |
| G00_227.L2 / 2fe95c3d01d5 | `/at` | str | "2026-12-21T00:04:01+08:00" | 27d2f784f7c7 |
| G00_227.L3 / b5c80a807857 | `/stage` | str | "initial-g00" | 5286dfe1dc17 |
| G00_227.L5 / d4d4d03f7f2a | `/refs/lead` | str | f136ed264db4 | 4924d2913c56 |
| G00_227.L6 / 7e9c00bdbd49 | `/refs/exec` | str | 24f58445072b | 676b454edf7f |
| G00_227.L7 / e980146466c4 | `/refs/time` | str | a039d9803ade | 10ab8871114d |
| G00_227.L8 / f2f2f5a7c0c6 | `/refs/master` | str | 265f8a5a04cd | 463f776b367c |
| G00_227.L264 / a6ab0d8e7bda | `/contract_git_blob_short12` | str | "7c7f822c39db" | 1f70962d2e93 |
| G00_227.L265 / f24720e0f18c | `/result_directory_empty` | bool | true | b5bea41b6c62 |
| G00_227.L266 / 1624ed9c4f43 | `/author_task_id` | str | "01a2942f-eed8-7cd1-a93d-402504678354" | 2d7d6572f609 |
| G00_227.L267 / 93e849b26811 | `/author_canonical` | str | "MYOS2-LEAD-002-CODEX-EXEC-87" | 1b962d41a85c |
| G00_227.L268 / 9cd431ae096a | `/parent_publisher` | str | "01a291e4-a608-7b33-b178-45ff34624829" | 9caf88ee5d0e |
| G00_227.L269 / ca288753d78e | `/publisher_lock_free` | bool | true | b5bea41b6c62 |
| G00_227.L249 / 061b5da88a91 | `/present_unique_markers` | int | 703 | 769e881d85fc |
| G00_227.L250 / f5c22b04d497 | `/absent_markers` | int | 1710 | 1aa3e4f8f4a3 |
| G00_227.L251 / 1a57b3f85728 | `/all_prior_discussion_equal` | bool | true | b5bea41b6c62 |
| FIRST227.L5 / 32b960a4be00 | `/first_recorded_by` | str | "MYOS2-LEAD-002-CODEX-EXEC-87" | 1b962d41a85c |
| FIRST227.L6 / 485723a36bd5 | `/first_recorded_task_id` | str | "01a2942f-eed8-7cd1-a93d-402504678354" | 2d7d6572f609 |
| FIRST227.L7 / 1e63afc83296 | `/first_recorded_at` | str | "2026-12-21T00:11:30.993+08:00" | 682cc8b829b3 |
| FIRST227.L4 / e5bb4cd04ff6 | `/status` | str | "needs_evidence" | 0246baef5688 |
| FIRST227.L12 / 5d9fa6ffbbd3 | `/author_closed` | bool | false | fcbcf165908d |
| FIRST227.L13 / 1c376017ad71 | `/blocks_bounded_source_model` | bool | false | fcbcf165908d |
| FIRST227.L14 / d15a3b254144 | `/blocks_real_execution_inference` | bool | true | b5bea41b6c62 |
| FIRST227.L15 / fdf4ebf110f6 | `/scope` | str | "八份有效稳定 E820 表的源级区间与分类请求。实证门限于指定构建和同一有效表的诊断请求接收。" | bd677820cb05 |
| FIRST227.L16 / 9a880a2e4d3f | `/authorization_needed` | str | "须 Owner 另授指定构建及非敏感诊断原证读取范围。" | 4c550bf7af15 |
| FIRST227.L17-21 / 332caac488d6 | `/evidence_needed` | list | 原 3 项 | f6c0d9393b31 |
| FIRST227.L22 / cd1d0dd76725 | `/reopen_when` | str | "另获授权且指定构建与同一有效表的类型、宏、源请求序列和接收原证齐备后，由另一具名实例按固定来源复核。" | 20b0b0da176c |
| FIRST227.L8 / 4b6cf63e9176 | `/first_recorded_client` | str | "gpt-6.2-sol" | b6e3e7135ae9 |
| FIRST227.L9 / ac56ced912a7 | `/first_recorded_effort` | str | "max" | 9f8bce6a0f46 |
| FIRST227.L10 / 40a4ecf79af7 | `/first_recorded_backend` | str | "UNATTESTED" | b34aae2a3a1a |
| FIRST227.L11 / ad75651fc4a2 | `/phase` | int | 2 | d4735e3a265e |
| FIRST227.L2 / b6c17776147b | `/qualified_id` | str | "MyOS2:227:U227-01" | 0280f61e2568 |

I227 的旧退回与独审签词在 AD227 L275–286、604、606，原件签于 L765。T228、D228 分别登记作者补正待独审。本人签闭 CORE-KERNEL-E820-MAP-LABELS-227::R227-01，并单签 D00-227 已闭。U227-01 继续技术待证，首登条件和首时均保留。

## 本批正式退回与各自判闭条件

**CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-01 · 构建条件的两处行窗。** T L28–29 的 /source_ranges/CY.L23-26、/source_ranges/TIME_FLAGS.L13-18，连到 /consumption_index/source_model 的 7、15；E L28–29 对应 /consumption_index/technical 的 7、15。D L27 登记同两张出处卡，L28、44 引 FIRST228。首笔 /first_entry_source_index/context 的 15、23 对应 L1193、1201，两张 /source_ranges 标卡在 L6060–6077、6204–6221。使用值分别写为“DEBUG 条件范围内的内层函数外部声明。”和“固定配置文字选择发行／DEBUG 标记，此窗仅支撑文本范围。”

CY L23–26（e0363a1d9a75）含声明及 #endif，打开守卫是 L12 的 #ifdef DEBUG（24c79ab57d31），C298 L165 指定 L12–26（cf871d597b38）。CY L30 的定义选择和目标修饰 L92 属另一段。TIME_FLAGS L13–18（e3ff7c5ec5ad）只走到 Debug 的 -DDEBUG，发行 else、RELEASE 信息和 -DRELEASE 赋值在 L19–21（6028465f5350），完整选择 L16–23 为 04510170d75f。技术模型所用 CY L92–96 及九个引文成立。判闭需后继新增补正逐一从 T、E、D 和 FIRST228 原消费出发，分别重切声明守卫和构建分支；收窄某项命题时须对齐所保留的实际原行、原键和精确用途。由另一个具名独审核回这些入口和原始首时。

**CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-02 · 16 项项目规范的完整 ref。** M L26（d110e4c83fe6）/source_versions/RULE01/ref 至 /source_versions/RULE16/ref 全为字符串 9f45df56fa73，与各自 /version 相同。M L28 的逐窗与 L29 /consumption_index/personal_guidance 的前 16 项已能定位字节，另行实取 16 个项目路径均属该固定 lead。C298 L663 要求对实际 Git 来源给仓库相对路径、完整 ref 与固定提交。M 对 C298 给出全名，规则项的 ref 字段却仅存短提交。判闭需逐项恢复原键、真实路径、refs/remotes/origin/agent/MYOS2-LEAD-002、9f45df56fa73、Blob、含尾源窗及实际读取条目；可在本件用一个明示公共映射再逐键引用。其余外部规约按各自已冻逻辑原件核明来源。

**CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-03 · 六条金丝雀原行的比较时点。** C298 L281（a61ea0916e08）要求登记实际比较时间。M L28–29 的六窗、/consumption_index/canaries 与 L32 /branch_canary_quotes 给出分支、原行和字节；T L28–29 /consumption_index/source_model 的 24–29、E L28–29 /consumption_index/technical 的 24–29 及 E L41 给出实际比较结论。六件中该比较没有具名操作时点或指向当时事件的对应键。M L18 的文档签时、L39 的首次 G00 和 L47 的实读／用量事件各有自己的用途。判闭需从 M、T、E 各个实际入口核对完整 ref、对象、两个同侧命中和双向零命中，并给可复开的比较人、真实比较时刻及证据。旧比较有原始时标则按原笔登记；若原时缺失，明确该缺口并署另次比较时点。上段已给本席的独立实测时间。

D00-228 开放 R228-01、R228-02、R228-03。上述补正限文档。Technical 为 PASS_BOUNDED_SOURCE_MODEL，formal 为 RETURN_DOCUMENTATION。

## 技术门、历史冻结和原始签署

I227 在 AD227 中唯一连续嵌入，偏移 3795 字节，I227 行号加 85 得发表物理行。内件 112938 字节、680 LF、Blob 61b5fad75041、SHA b82777a8f338；I227 L325–519 的六列原签含尾 SHA 26681aa606a5，L680 的具名签时为 2026-12-21T00:35:24.641+08:00，含尾 3b412a4eab3a。D228 L47–241 的 195 个 ID 和六列逐字回对，前 193 项再核 D227 L44–236 与早一轮原签。原签计 115 维持已闭、2 本次签闭、76 维持技术待证、1 本批新增技术待证、1 本批新增开放文档。

D228 L243–319 的 77 个技术根直达 54 份首件，共 928 个直接字段，所有原类型、值摘要、容器基数与键所在实际行均核实。D228 L321–374 的签署目录共 446 字段，其中前 53 件 444 个，D227 的签名及其 signed_at 两个。核对角色字段 312、显式布尔／零／空值 730、旁支见证 106、首次身份时间字段 55、直接门字段 215、原父节点 2。原门缺独立首时的沿原签时可达；OD208 的嵌套、OD214 的 gates、D215 的 gate 按原有形状保留。

| 批 | 作者冻结 | 具名审后 | 冻结原行 | 具名原签词窗 | 实签行 |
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

| 历史图版本 | A 取数窗 | B 取数窗 | 每图全量 | 每图三样 |
| --- | --- | --- | --- | --- |
| original_223 | A223.L46-127 | B223.L57-146 | 72/32/40/32 | 27/12/15/12 |
| correction_224_of_223 | A224.L130-154 | B224.L154-172 | 72/32/40/32 | 27/12/15/12 |
| original_224 | A224.L48-129 | B224.L58-147 | 72/36/36/36 | 27/13/14/13 |
| original_225 | A225.L44-123 | B225.L44-133 | 72/30/42/30 | 27/11/16/11 |
| original_226 | A226.L50-151 | B226.L52-161 | 90/54/36/54 | 30/19/11/19 |
| original_227 | A227.L188 | B227.L34 | 120/54/66/81 | 45/25/20/44 |

224 对 223 的两组各 16 格逐实格覆盖并保留旧发布原状。另回查 U226 首笔两图六样 60 格、U227 两图六样 90 格及各自 B 真箭头。D228 L388 的历史退回项回各具名原签，其中 R226-01、R226-02 和 D00-226 仍按 AD227 L262–273、601–602、606 的分别裁定。

本批 U228-01 由作者独立首笔 FIRST228 L2–22 登记，首时 L7（0a417842e98d），新门投影在 D228 L43（b6be043c02b3），L44 直达首件。首件含 70 源、198 窗，其 77 个旧根逐项对照。HC102-U03/U04/U05 原根在 D102 L231–272，TK103-U04/U06/U07 在 D103 L209–223、240–270。旧门分别处理链接选择、参数或读出；新门关注指定构建中这一个五参接口同次入口、周期出参、纳秒返回及各自消费者。原证需 Owner 另授、可核的构建类型/宏/链接、同次稳定实参和实用单位，后由另一具名实例核回。门值 author_closed=false、blocks_bounded_source_model=false、blocks_real_execution_inference=true。

下表的根键直接作用于来源目录的固定首件。D228 行是本次重新定位该根与各角色、签署、缺项及旁支见证的入口。

| 原门 | 来源/固定版本 | 直接原键 | 实有原窗 / 含尾 SHA | 原字段数 | D228 |
| --- | --- | --- | --- | --- | --- |
| CORE-KERNEL-PACKED-BCD-174::U174-01 | OD174 @ b1399c949365 | `/evidence_boundaries/0` | OD174.L51-67 / 56456540ca82 | 10 | L243 |
| CORE-KERNEL-PACKED-BCD-174::U174-02 | OD174 @ b1399c949365 | `/evidence_boundaries/1` | OD174.L68-82 / 4777fd42503f | 10 | L244 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | OD175 @ 3221fd6694e9 | `/evidence_boundaries/0` | OD175.L527-546 / f9ae19f9c959 | 11 | L245 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | OD175 @ 3221fd6694e9 | `/evidence_boundaries/1` | OD175.L547-562 / c29f337548a2 | 10 | L246 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01 | OD176 @ bebc77514916 | `/evidence_boundaries/0` | OD176.L474-493 / 81d43d608ab2 | 10 | L247 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02 | OD176 @ bebc77514916 | `/evidence_boundaries/1` | OD176.L494-508 / 3cbbccd83692 | 10 | L248 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-01 | OD177 @ b96fa017a84c | `/evidence_boundaries/0` | OD177.L841-875 / 1adf4dc58399 | 11 | L249 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-02 | OD177 @ b96fa017a84c | `/evidence_boundaries/1` | OD177.L876-898 / 9202cfcf5af9 | 11 | L250 |
| MyOS2:178:U178-01 | OD178 @ 44222d7c168a | `/evidence_boundaries/0` | OD178.L472-506 / 588cf47ee207 | 12 | L251 |
| MyOS2:178:U178-02 | OD178 @ 44222d7c168a | `/evidence_boundaries/1` | OD178.L507-540 / a8b895ad6c59 | 12 | L252 |
| MyOS2:178:U178-03 | OD178 @ 44222d7c168a | `/evidence_boundaries/2` | OD178.L541-569 / 8cabcfcb68b4 | 12 | L253 |
| MyOS2:178:U178-04 | OD178 @ 44222d7c168a | `/evidence_boundaries/3` | OD178.L570-602 / 8660d3953c3f | 12 | L254 |
| MyOS2:179:U179-01 | OD179 @ 6ffe327fdab7 | `/current_evidence_boundaries/0` | OD179.L733-773 / b693c5f7f138 | 11 | L255 |
| MyOS2:179:U179-02 | OD179 @ 6ffe327fdab7 | `/current_evidence_boundaries/1` | OD179.L774-814 / 731c3e534b2f | 11 | L256 |
| MyOS2:180:U180-01 | OD180 @ 341c0ed276d6 | `/new_technical_items/0` | OD180.L507-545 / 697552d90a76 | 11 | L257 |
| MyOS2:180:U180-02 | OD180 @ 341c0ed276d6 | `/new_technical_items/1` | OD180.L546-568 / 26e503ca2de4 | 11 | L258 |
| MyOS2:181:U181-01 | OD181 @ f604678d9ef1 | `/new_technical_gaps/0` | OD181.L799-853 / 1ec50249dd4a | 12 | L259 |
| MyOS2:181:U181-02 | OD181 @ f604678d9ef1 | `/new_technical_gaps/1` | OD181.L854-904 / 589d566503fe | 11 | L260 |
| MyOS2:182:U182-01 | OD182 @ 792c5000c8c5 | `/new_technical_gaps/0` | OD182.L777-793 / 2b2c5cde6d76 | 11 | L261 |
| MyOS2:182:U182-02 | OD182 @ 792c5000c8c5 | `/new_technical_gaps/1` | OD182.L794-809 / 111b38787c92 | 11 | L262 |
| MyOS2:183:U183-01 | OD183 @ e6afac9fce0a | `/new_technical_gaps/0` | OD183.L736-754 / 416366a97e86 | 11 | L263 |
| MyOS2:183:U183-02 | OD183 @ e6afac9fce0a | `/new_technical_gaps/1` | OD183.L755-770 / f4db8f7a5d4a | 11 | L264 |
| MyOS2:184:U184-01 | OD184 @ 2c5f2b3a0c4c | `/new_technical_gaps/0` | OD184.L1088-1098 / f067e1e05d03 | 11 | L265 |
| MyOS2:184:U184-02 | OD184 @ 2c5f2b3a0c4c | `/new_technical_gaps/1` | OD184.L1099-1109 / ecd7329838b4 | 11 | L266 |
| MyOS2:184:U184-03 | OD184 @ 2c5f2b3a0c4c | `/new_technical_gaps/2` | OD184.L1110-1120 / 7955c3a7a7f2 | 11 | L267 |
| MyOS2:185:U185-01 | OD185 @ 3e453ef865ee | `/new_technical_gaps/0` | OD185.L1869-1892 / bcd81c7cf655 | 11 | L268 |
| MyOS2:185:U185-02 | OD185 @ 3e453ef865ee | `/new_technical_gaps/1` | OD185.L1893-1908 / 3e5c74b88cf8 | 11 | L269 |
| MyOS2:186:U186-01 | OD186 @ a920ec4d1014 | `/new_technical_gaps/0` | OD186.L3733-3748 / 559cc037ee23 | 11 | L270 |
| MyOS2:186:U186-02 | OD186 @ a920ec4d1014 | `/new_technical_gaps/1` | OD186.L3749-3764 / 742018361e7a | 11 | L271 |
| MyOS2:186:U186-03 | OD186 @ a920ec4d1014 | `/new_technical_gaps/2` | OD186.L3765-3781 / deff99067b86 | 11 | L272 |
| MyOS2:187:U187-01 | OD187 @ c7ec472fb901 | `/new_technical_gaps/0` | OD187.L908-923 / 171c4102cb71 | 11 | L273 |
| MyOS2:187:U187-02 | OD187 @ c7ec472fb901 | `/new_technical_gaps/1` | OD187.L924-939 / 7017848c1caf | 11 | L274 |
| MyOS2:188:U188-01 | OD188 @ 40460128d004 | `/new_technical_gaps/0` | OD188.L930-940 / 61798bf7a2ff | 11 | L275 |
| MyOS2:188:U188-02 | OD188 @ 40460128d004 | `/new_technical_gaps/1` | OD188.L941-951 / 52a8c694e7f2 | 11 | L276 |
| MyOS2:189:U189-01 | OD189 @ e8a607809191 | `/new_technical_gaps/0` | OD189.L2126-2160 / 7d91989865cc | 11 | L277 |
| MyOS2:189:U189-02 | OD189 @ e8a607809191 | `/new_technical_gaps/1` | OD189.L2161-2189 / 1bdccdb849c3 | 11 | L278 |
| MyOS2:190:U190-01 | OD190 @ 06c13a4e7176 | `/new_technical_gaps/0` | OD190.L913-928 / cf4b5504dec9 | 11 | L279 |
| MyOS2:190:U190-02 | OD190 @ 06c13a4e7176 | `/new_technical_gaps/1` | OD190.L929-943 / e1e5e305c849 | 11 | L280 |
| MyOS2:191:U191-01 | OD191 @ bca848e9ff22 | `/new_technical_gaps/0` | OD191.L1920-1936 / b6d773508bb7 | 11 | L281 |
| MyOS2:191:U191-02 | OD191 @ bca848e9ff22 | `/new_technical_gaps/1` | OD191.L1937-1951 / a0a4c1a9adc5 | 11 | L282 |
| MyOS2:192:U192-01 | OD192 @ 5d728b2a17cd | `/new_technical_gaps/0` | OD192.L3353-3399 / 61ecd11e0dca | 11 | L283 |
| MyOS2:192:U192-02 | OD192 @ 5d728b2a17cd | `/new_technical_gaps/1` | OD192.L3400-3434 / e9505acc85e7 | 11 | L284 |
| MyOS2:193:U193-01 | OD193 @ 6d5a42f56122 | `/new_technical_gaps/0` | OD193.L266 / a9a5c78a2bc6 | 11 | L285 |
| MyOS2:194:U194-01 | OD194 @ 1c334a46913b | `/new_technical_gaps/0` | OD194.L315 / 68bcd3d05fbc | 11 | L286 |
| MyOS2:195:U195-01 | OD195 @ 5609a30d6b6b | `/new_technical_gaps/0` | OD195.L233 / 3ac724bd08d8 | 11 | L287 |
| MyOS2:196:U196-01 | OD196 @ c1f4a50dcee0 | `/new_technical_gaps/0` | OD196.L175 / 93e9c6b2e554 | 11 | L288 |
| MyOS2:197:U197-01 | OD197 @ cc6afad68774 | `/new_technical_gaps/0` | OD197.L252 / 44a31fb5f001 | 12 | L289 |
| MyOS2:198:U198-01 | OD198 @ b726e21576be | `/new_technical_gaps/0` | OD198.L418 / 9850985475bc | 14 | L290 |
| MyOS2:199:U199-01 | OD199 @ e0e958f2f59d | `/new_technical_gaps/0` | OD199.L170 / 48c16976fc83 | 13 | L291 |
| MyOS2:200:U200-01 | OD200 @ 1e3cea1b4afd | `/new_technical_gaps/0` | OD200.L166 / cbcc3514c58f | 9 | L292 |
| MyOS2:201:U201-01 | OD201 @ 98129d5da5ed | `/new_technical_gaps/0` | OD201.L174 / c6c452515dd3 | 10 | L293 |
| MyOS2:202:U202-01 | OD202 @ 477102a8ac40 | `/new_technical_gaps/0` | OD202.L148 / 871cf9a129ed | 9 | L294 |
| MyOS2:203:U203-01 | OD203 @ a057d8d960e4 | `/new_technical_gaps/0` | OD203.L152 / e3c29607255d | 11 | L295 |
| MyOS2:204:U204-01 | OD204 @ 37f4f7283f87 | `/new_technical_gaps/0` | OD204.L158 / 84abf0e32ef0 | 12 | L296 |
| MyOS2:205:U205-01 | OD205 @ 8a36a195b4bd | `/new_technical_gaps/0` | OD205.L167 / e8652db29612 | 12 | L297 |
| MyOS2:206:U206-01 | OD206 @ f0a53e9be8cc | `/new_technical_gaps/0` | OD206.L683 / 7e915d0869d8 | 12 | L298 |
| MyOS2:207:U207-01 | OD207 @ b95a7b943914 | `/new_technical_gaps/0` | OD207.L1209-1328 / 8ed20b9ab9c6 | 10 | L299 |
| MyOS2:208:U208-01 | OD208 @ 00c3e397cfe8 | `/history_records/129` | OD208.L5841 / dfd7258f4f33 | 10 | L300 |
| MyOS2:209:U209-01 | OD209 @ c1aa06f3db5c | `/new_technical_gaps/0` | OD209.L1210 / 3e8e152ad43e | 9 | L301 |
| MyOS2:210:U210-01 | OD210 @ 70ec23a6e021 | `/new_technical_gaps/0` | OD210.L187 / dc942d988a7c | 10 | L302 |
| MyOS2:211:U211-01 | OD211 @ 65bdd0f9361d | `/new_technical_gap` | OD211.L201 / 21e8c5561356 | 10 | L303 |
| MyOS2:212:U212-01 | OD212 @ 3c125777367a | `/new_technical_gap` | OD212.L505 / 619b032fd771 | 11 | L304 |
| MyOS2:213:U213-01 | OD213 @ ec37b2660cd3 | `/new_technical_gap` | OD213.L1976 / 3bf4e4068767 | 10 | L305 |
| MyOS2:214:U214-01 | OD214 @ ab5082b86f47 | `/new_technical_gap/gates` | OD214.L3200 / 7c7ff8eb5892 | 10 | L306 |
| MyOS2:215:U215-01 | D215 @ db74f81d30f9 | `/new_technical_gap/gate` | D215.L4917 / 694ff0864d25 | 10 | L307 |
| MyOS2:216:U216-01 | D216 @ d4b4805b5cd6 | `/new_technical_gap` | D216.L3735 / f5251389869a | 11 | L308 |
| MyOS2:217:U217-01 | D217 @ aac6ed240413 | `/new_technical_gap` | D217.L117 / 7bfa733e546e | 14 | L309 |
| MyOS2:218:U218-01 | D218 @ de0a3519c60a | `/new_technical_gap` | D218.L461 / 4f0134a95f8c | 15 | L310 |
| MyOS2:219:U219-01 | D219 @ 10f03c00a907 | `/new_technical_gap` | D219.L469 / c4fbd28055fc | 15 | L311 |
| MyOS2:220:U220-01 | D220 @ b66fb134d84a | `/new_technical_gap` | D220.L118 / 1f37f2fb67bd | 15 | L312 |
| MyOS2:221:U221-01 | D221 @ 9810123f7254 | `/new_technical_gap` | D221.L302 / f2f9f8742b97 | 20 | L313 |
| MyOS2:222:U222-01 | D222 @ bff88e261b48 | `/new_technical_gap` | D222.L367 / 83d85f2133a7 | 20 | L314 |
| MyOS2:223:U223-01 | D223 @ f87b6085b1a0 | `/new_technical_gap` | D223.L395 / 7aa15f6b03a5 | 22 | L315 |
| MyOS2:224:U224-01 | D224 @ 1031eea0aeac | `/new_technical_gap` | D224.L416 / 6e3d503a5491 | 22 | L316 |
| MyOS2:225:U225-01 | D225 @ edd14796a535 | `/new_technical_gap` | D225.L40 / f7ae2f8afa7d | 22 | L317 |
| MyOS2:226:U226-01 | D226 @ 24f58445072b | `/new_technical_gap` | D226.L43 / bc1f93b071ab | 22 | L318 |
| MyOS2:227:U227-01 | D227 @ 4e2486c25b41 | `/new_technical_gap` | D227.L41 / 5a277a45ec9c | 20 | L319 |

## 本席逐项具名签词

维持已闭 117 项，本次签闭 1 项，维持技术待证 77 项，本批新增技术待证 1 项，本批新增开放文档 3 项。D228 作者冻结 117/1/78/196，审后 118/3/78/199。以下保留每个限定 ID 的本席签词、前审原词和物理原件定位。D00 单独列判。

| 限定 ID | 本席签词 | I227 原签或首次来源 | I227 / AD227 | D228 行 | 本席核回原件 |
| --- | --- | --- | --- | --- | --- |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-01 | 维持已闭 | 维持已闭 | 325 / 410 | 47 | I227 L325 六列原签 3dc95fad53bb |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-02 | 维持已闭 | 维持已闭 | 326 / 411 | 48 | I227 L326 六列原签 4636bf50f61c |
| CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173::R173-01 | 维持已闭 | 维持已闭 | 327 / 412 | 49 | I227 L327 六列原签 97cf83df85b5 |
| CORE-KERNEL-PACKED-BCD-174::R174-01 | 维持已闭 | 维持已闭 | 328 / 413 | 50 | I227 L328 六列原签 257d4251892e |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-01 | 维持已闭 | 维持已闭 | 329 / 414 | 51 | I227 L329 六列原签 e9ee13aefcf9 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-02 | 维持已闭 | 维持已闭 | 330 / 415 | 52 | I227 L330 六列原签 a01208a5fb08 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-01 | 维持已闭 | 维持已闭 | 331 / 416 | 53 | I227 L331 六列原签 0b17e3baddcf |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-02 | 维持已闭 | 维持已闭 | 332 / 417 | 54 | I227 L332 六列原签 c5c7cee15eb3 |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-01 | 维持已闭 | 维持已闭 | 333 / 418 | 55 | I227 L333 六列原签 1f5d1f3ca286 |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-02 | 维持已闭 | 维持已闭 | 334 / 419 | 56 | I227 L334 六列原签 14934fd16881 |
| CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183::R183-01 | 维持已闭 | 维持已闭 | 335 / 420 | 57 | I227 L335 六列原签 34be9344fb29 |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-01 | 维持已闭 | 维持已闭 | 336 / 421 | 58 | I227 L336 六列原签 4a6a0ac3c9f8 |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-02 | 维持已闭 | 维持已闭 | 337 / 422 | 59 | I227 L337 六列原签 d68235ef0ea6 |
| CORE-KERNEL-ERRNO-NAME-LOOKUP-185::R185-01 | 维持已闭 | 维持已闭 | 338 / 423 | 60 | I227 L338 六列原签 c743e7bd9cc5 |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-01 | 维持已闭 | 维持已闭 | 339 / 424 | 61 | I227 L339 六列原签 05103f4cbc0a |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-02 | 维持已闭 | 维持已闭 | 340 / 425 | 62 | I227 L340 六列原签 61f30616f936 |
| CORE-KERNEL-FAT-ALIAS-CHECKSUM-187::R187-01 | 维持已闭 | 维持已闭 | 341 / 426 | 63 | I227 L341 六列原签 bbbe150660e8 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-01 | 维持已闭 | 维持已闭 | 342 / 427 | 64 | I227 L342 六列原签 324ca2054657 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-02 | 维持已闭 | 维持已闭 | 343 / 428 | 65 | I227 L343 六列原签 9bd2adba6721 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-03 | 维持已闭 | 维持已闭 | 344 / 429 | 66 | I227 L344 六列原签 b4b8e945e4a1 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-01 | 维持已闭 | 维持已闭 | 345 / 430 | 67 | I227 L345 六列原签 6afff4bbb8a6 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-02 | 维持已闭 | 维持已闭 | 346 / 431 | 68 | I227 L346 六列原签 0c9ec2aa5c48 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-03 | 维持已闭 | 维持已闭 | 347 / 432 | 69 | I227 L347 六列原签 5d9aea930b8c |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-01 | 维持已闭 | 维持已闭 | 348 / 433 | 70 | I227 L348 六列原签 cb83e4793936 |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-02 | 维持已闭 | 维持已闭 | 349 / 434 | 71 | I227 L349 六列原签 50dd330f7e0e |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-01 | 维持已闭 | 维持已闭 | 350 / 435 | 72 | I227 L350 六列原签 c969cd9a8b57 |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-02 | 维持已闭 | 维持已闭 | 351 / 436 | 73 | I227 L351 六列原签 8bbb70fc17e3 |
| CORE-KERNEL-ATA-FLUSH-CAPABILITY-193::R193-01 | 维持已闭 | 维持已闭 | 352 / 437 | 74 | I227 L352 六列原签 81a2cbfe1b69 |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-01 | 维持已闭 | 维持已闭 | 353 / 438 | 75 | I227 L353 六列原签 7cfecba47e2c |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-02 | 维持已闭 | 维持已闭 | 354 / 439 | 76 | I227 L354 六列原签 961ce7f0f760 |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-01 | 维持已闭 | 维持已闭 | 355 / 440 | 77 | I227 L355 六列原签 30b4a853395d |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-02 | 维持已闭 | 维持已闭 | 356 / 441 | 78 | I227 L356 六列原签 010395629189 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-01 | 维持已闭 | 维持已闭 | 357 / 442 | 79 | I227 L357 六列原签 701d378178ee |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-02 | 维持已闭 | 维持已闭 | 358 / 443 | 80 | I227 L358 六列原签 9a0f3275f038 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-03 | 维持已闭 | 维持已闭 | 359 / 444 | 81 | I227 L359 六列原签 71c095bb1ef0 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-01 | 维持已闭 | 维持已闭 | 360 / 445 | 82 | I227 L360 六列原签 8598213289d5 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-02 | 维持已闭 | 维持已闭 | 361 / 446 | 83 | I227 L361 六列原签 01321d23ab07 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-03 | 维持已闭 | 维持已闭 | 362 / 447 | 84 | I227 L362 六列原签 1670fb4992e6 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-04 | 维持已闭 | 维持已闭 | 363 / 448 | 85 | I227 L363 六列原签 52ea90515f69 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-05 | 维持已闭 | 维持已闭 | 364 / 449 | 86 | I227 L364 六列原签 c9a845618531 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-01 | 维持已闭 | 维持已闭 | 365 / 450 | 87 | I227 L365 六列原签 7b69557ce17c |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-02 | 维持已闭 | 维持已闭 | 366 / 451 | 88 | I227 L366 六列原签 45eb7ec172e1 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-03 | 维持已闭 | 维持已闭 | 367 / 452 | 89 | I227 L367 六列原签 4c380b82ceff |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-04 | 维持已闭 | 维持已闭 | 368 / 453 | 90 | I227 L368 六列原签 d58a1d4f0432 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-01 | 维持已闭 | 维持已闭 | 369 / 454 | 91 | I227 L369 六列原签 b52aa04de51c |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-02 | 维持已闭 | 维持已闭 | 370 / 455 | 92 | I227 L370 六列原签 9b3d195cb551 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-03 | 维持已闭 | 维持已闭 | 371 / 456 | 93 | I227 L371 六列原签 68cc54e08dcc |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-04 | 维持已闭 | 维持已闭 | 372 / 457 | 94 | I227 L372 六列原签 cad2b71bced7 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-05 | 维持已闭 | 维持已闭 | 373 / 458 | 95 | I227 L373 六列原签 8e5975ea40ca |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-01 | 维持已闭 | 维持已闭 | 374 / 459 | 96 | I227 L374 六列原签 4fd8eb1e5207 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-02 | 维持已闭 | 维持已闭 | 375 / 460 | 97 | I227 L375 六列原签 a7b753b75d56 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-03 | 维持已闭 | 维持已闭 | 376 / 461 | 98 | I227 L376 六列原签 273ee2f7c205 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-04 | 维持已闭 | 维持已闭 | 377 / 462 | 99 | I227 L377 六列原签 0a8ca5ef8ab2 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-01 | 维持已闭 | 维持已闭 | 378 / 463 | 100 | I227 L378 六列原签 7103138e498b |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-02 | 维持已闭 | 维持已闭 | 379 / 464 | 101 | I227 L379 六列原签 8d037297bed7 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-03 | 维持已闭 | 维持已闭 | 380 / 465 | 102 | I227 L380 六列原签 b2c74553c165 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-04 | 维持已闭 | 维持已闭 | 381 / 466 | 103 | I227 L381 六列原签 f43b3038f7a4 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-05 | 维持已闭 | 维持已闭 | 382 / 467 | 104 | I227 L382 六列原签 b1c03aeefaae |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-01 | 维持已闭 | 维持已闭 | 383 / 468 | 105 | I227 L383 六列原签 40b4fdb4981c |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-02 | 维持已闭 | 维持已闭 | 384 / 469 | 106 | I227 L384 六列原签 8fc296460645 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-03 | 维持已闭 | 维持已闭 | 385 / 470 | 107 | I227 L385 六列原签 68184baf4134 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-01 | 维持已闭 | 维持已闭 | 386 / 471 | 108 | I227 L386 六列原签 5901d6cc6bbf |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-02 | 维持已闭 | 维持已闭 | 387 / 472 | 109 | I227 L387 六列原签 f06195ca6c18 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-03 | 维持已闭 | 维持已闭 | 388 / 473 | 110 | I227 L388 六列原签 1f943e07cadc |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-04 | 维持已闭 | 维持已闭 | 389 / 474 | 111 | I227 L389 六列原签 966efd8e2f69 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-05 | 维持已闭 | 维持已闭 | 390 / 475 | 112 | I227 L390 六列原签 319ffaab6f76 |
| CORE-KERNEL-CPU-CAPABILITY-WORDS-204::R204-01 | 维持已闭 | 维持已闭 | 391 / 476 | 113 | I227 L391 六列原签 b142c2b8eb1d |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-01 | 维持已闭 | 维持已闭 | 392 / 477 | 114 | I227 L392 六列原签 7cfeef62f440 |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-02 | 维持已闭 | 维持已闭 | 393 / 478 | 115 | I227 L393 六列原签 13d427dbcd8a |
| CORE-KERNEL-PACKED-BCD-174::U174-01 | 维持技术待证 | 维持技术待证 | 394 / 479 | 116 | I227 L394 六列原签 3c08ad6e5e1e，OD174.L51-67 56456540ca82 |
| CORE-KERNEL-PACKED-BCD-174::U174-02 | 维持技术待证 | 维持技术待证 | 395 / 480 | 117 | I227 L395 六列原签 a47e01e54b59，OD174.L68-82 4777fd42503f |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | 维持技术待证 | 维持技术待证 | 396 / 481 | 118 | I227 L396 六列原签 a43805e54378，OD175.L527-546 f9ae19f9c959 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | 维持技术待证 | 维持技术待证 | 397 / 482 | 119 | I227 L397 六列原签 5e77d4b1ee36，OD175.L547-562 c29f337548a2 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01 | 维持技术待证 | 维持技术待证 | 398 / 483 | 120 | I227 L398 六列原签 9f838158ea12，OD176.L474-493 81d43d608ab2 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02 | 维持技术待证 | 维持技术待证 | 399 / 484 | 121 | I227 L399 六列原签 10aca0bdb13e，OD176.L494-508 3cbbccd83692 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-01 | 维持技术待证 | 维持技术待证 | 400 / 485 | 122 | I227 L400 六列原签 fc034deeb444，OD177.L841-875 1adf4dc58399 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-02 | 维持技术待证 | 维持技术待证 | 401 / 486 | 123 | I227 L401 六列原签 24845da83b88，OD177.L876-898 9202cfcf5af9 |
| MyOS2:178:U178-01 | 维持技术待证 | 维持技术待证 | 402 / 487 | 124 | I227 L402 六列原签 748615037304，OD178.L472-506 588cf47ee207 |
| MyOS2:178:U178-02 | 维持技术待证 | 维持技术待证 | 403 / 488 | 125 | I227 L403 六列原签 ce131666334a，OD178.L507-540 a8b895ad6c59 |
| MyOS2:178:U178-03 | 维持技术待证 | 维持技术待证 | 404 / 489 | 126 | I227 L404 六列原签 74a265259659，OD178.L541-569 8cabcfcb68b4 |
| MyOS2:178:U178-04 | 维持技术待证 | 维持技术待证 | 405 / 490 | 127 | I227 L405 六列原签 949e0be33ecd，OD178.L570-602 8660d3953c3f |
| MyOS2:179:U179-01 | 维持技术待证 | 维持技术待证 | 406 / 491 | 128 | I227 L406 六列原签 acec2d546e8c，OD179.L733-773 b693c5f7f138 |
| MyOS2:179:U179-02 | 维持技术待证 | 维持技术待证 | 407 / 492 | 129 | I227 L407 六列原签 43e88200b888，OD179.L774-814 731c3e534b2f |
| MyOS2:180:U180-01 | 维持技术待证 | 维持技术待证 | 408 / 493 | 130 | I227 L408 六列原签 a8c9157a442f，OD180.L507-545 697552d90a76 |
| MyOS2:180:U180-02 | 维持技术待证 | 维持技术待证 | 409 / 494 | 131 | I227 L409 六列原签 6237b6b9e5b9，OD180.L546-568 26e503ca2de4 |
| MyOS2:181:U181-01 | 维持技术待证 | 维持技术待证 | 410 / 495 | 132 | I227 L410 六列原签 8708df8c09da，OD181.L799-853 1ec50249dd4a |
| MyOS2:181:U181-02 | 维持技术待证 | 维持技术待证 | 411 / 496 | 133 | I227 L411 六列原签 10886b82d4ef，OD181.L854-904 589d566503fe |
| MyOS2:182:U182-01 | 维持技术待证 | 维持技术待证 | 412 / 497 | 134 | I227 L412 六列原签 9cb53cc420e1，OD182.L777-793 2b2c5cde6d76 |
| MyOS2:182:U182-02 | 维持技术待证 | 维持技术待证 | 413 / 498 | 135 | I227 L413 六列原签 17b112157892，OD182.L794-809 111b38787c92 |
| MyOS2:183:U183-01 | 维持技术待证 | 维持技术待证 | 414 / 499 | 136 | I227 L414 六列原签 96bba68bade0，OD183.L736-754 416366a97e86 |
| MyOS2:183:U183-02 | 维持技术待证 | 维持技术待证 | 415 / 500 | 137 | I227 L415 六列原签 4a447a1f99dc，OD183.L755-770 f4db8f7a5d4a |
| MyOS2:184:U184-01 | 维持技术待证 | 维持技术待证 | 416 / 501 | 138 | I227 L416 六列原签 5d267f9a7331，OD184.L1088-1098 f067e1e05d03 |
| MyOS2:184:U184-02 | 维持技术待证 | 维持技术待证 | 417 / 502 | 139 | I227 L417 六列原签 82d8bb99f68f，OD184.L1099-1109 ecd7329838b4 |
| MyOS2:184:U184-03 | 维持技术待证 | 维持技术待证 | 418 / 503 | 140 | I227 L418 六列原签 3daa2f9bf794，OD184.L1110-1120 7955c3a7a7f2 |
| MyOS2:185:U185-01 | 维持技术待证 | 维持技术待证 | 419 / 504 | 141 | I227 L419 六列原签 1c64b179dc7a，OD185.L1869-1892 bcd81c7cf655 |
| MyOS2:185:U185-02 | 维持技术待证 | 维持技术待证 | 420 / 505 | 142 | I227 L420 六列原签 cb82c8aaecec，OD185.L1893-1908 3e5c74b88cf8 |
| MyOS2:186:U186-01 | 维持技术待证 | 维持技术待证 | 421 / 506 | 143 | I227 L421 六列原签 615f821dcebd，OD186.L3733-3748 559cc037ee23 |
| MyOS2:186:U186-02 | 维持技术待证 | 维持技术待证 | 422 / 507 | 144 | I227 L422 六列原签 9e2c2dccd139，OD186.L3749-3764 742018361e7a |
| MyOS2:186:U186-03 | 维持技术待证 | 维持技术待证 | 423 / 508 | 145 | I227 L423 六列原签 47bb0d242f08，OD186.L3765-3781 deff99067b86 |
| MyOS2:187:U187-01 | 维持技术待证 | 维持技术待证 | 424 / 509 | 146 | I227 L424 六列原签 fd5f3a17922f，OD187.L908-923 171c4102cb71 |
| MyOS2:187:U187-02 | 维持技术待证 | 维持技术待证 | 425 / 510 | 147 | I227 L425 六列原签 b40a5c3d0e88，OD187.L924-939 7017848c1caf |
| MyOS2:188:U188-01 | 维持技术待证 | 维持技术待证 | 426 / 511 | 148 | I227 L426 六列原签 0f6301499924，OD188.L930-940 61798bf7a2ff |
| MyOS2:188:U188-02 | 维持技术待证 | 维持技术待证 | 427 / 512 | 149 | I227 L427 六列原签 775ee2454879，OD188.L941-951 52a8c694e7f2 |
| MyOS2:189:U189-01 | 维持技术待证 | 维持技术待证 | 428 / 513 | 150 | I227 L428 六列原签 bd5e5d541178，OD189.L2126-2160 7d91989865cc |
| MyOS2:189:U189-02 | 维持技术待证 | 维持技术待证 | 429 / 514 | 151 | I227 L429 六列原签 a8e87786d2d3，OD189.L2161-2189 1bdccdb849c3 |
| MyOS2:190:U190-01 | 维持技术待证 | 维持技术待证 | 430 / 515 | 152 | I227 L430 六列原签 167323319aef，OD190.L913-928 cf4b5504dec9 |
| MyOS2:190:U190-02 | 维持技术待证 | 维持技术待证 | 431 / 516 | 153 | I227 L431 六列原签 c101954812bb，OD190.L929-943 e1e5e305c849 |
| MyOS2:191:U191-01 | 维持技术待证 | 维持技术待证 | 432 / 517 | 154 | I227 L432 六列原签 a1548de97752，OD191.L1920-1936 b6d773508bb7 |
| MyOS2:191:U191-02 | 维持技术待证 | 维持技术待证 | 433 / 518 | 155 | I227 L433 六列原签 fc34af969454，OD191.L1937-1951 a0a4c1a9adc5 |
| MyOS2:192:U192-01 | 维持技术待证 | 维持技术待证 | 434 / 519 | 156 | I227 L434 六列原签 f2bcb561fb96，OD192.L3353-3399 61ecd11e0dca |
| MyOS2:192:U192-02 | 维持技术待证 | 维持技术待证 | 435 / 520 | 157 | I227 L435 六列原签 a55b3785cf76，OD192.L3400-3434 e9505acc85e7 |
| MyOS2:193:U193-01 | 维持技术待证 | 维持技术待证 | 436 / 521 | 158 | I227 L436 六列原签 75b0e7d2c61b，OD193.L266 a9a5c78a2bc6 |
| MyOS2:194:U194-01 | 维持技术待证 | 维持技术待证 | 437 / 522 | 159 | I227 L437 六列原签 586a4eb25f67，OD194.L315 68bcd3d05fbc |
| MyOS2:195:U195-01 | 维持技术待证 | 维持技术待证 | 438 / 523 | 160 | I227 L438 六列原签 82c8f6e035a0，OD195.L233 3ac724bd08d8 |
| MyOS2:196:U196-01 | 维持技术待证 | 维持技术待证 | 439 / 524 | 161 | I227 L439 六列原签 20d55c266cee，OD196.L175 93e9c6b2e554 |
| MyOS2:197:U197-01 | 维持技术待证 | 维持技术待证 | 440 / 525 | 162 | I227 L440 六列原签 a7d13584ed56，OD197.L252 44a31fb5f001 |
| MyOS2:198:U198-01 | 维持技术待证 | 维持技术待证 | 441 / 526 | 163 | I227 L441 六列原签 c48a49beffaf，OD198.L418 9850985475bc |
| MyOS2:199:U199-01 | 维持技术待证 | 维持技术待证 | 442 / 527 | 164 | I227 L442 六列原签 65b5b79a2265，OD199.L170 48c16976fc83 |
| MyOS2:200:U200-01 | 维持技术待证 | 维持技术待证 | 443 / 528 | 165 | I227 L443 六列原签 277747adfd1b，OD200.L166 cbcc3514c58f |
| MyOS2:201:U201-01 | 维持技术待证 | 维持技术待证 | 444 / 529 | 166 | I227 L444 六列原签 fd8a5a68ed92，OD201.L174 c6c452515dd3 |
| MyOS2:202:U202-01 | 维持技术待证 | 维持技术待证 | 445 / 530 | 167 | I227 L445 六列原签 d18a690b0985，OD202.L148 871cf9a129ed |
| MyOS2:203:U203-01 | 维持技术待证 | 维持技术待证 | 446 / 531 | 168 | I227 L446 六列原签 12880a863ead，OD203.L152 e3c29607255d |
| MyOS2:204:U204-01 | 维持技术待证 | 维持技术待证 | 447 / 532 | 169 | I227 L447 六列原签 64b172268ded，OD204.L158 84abf0e32ef0 |
| MyOS2:205:U205-01 | 维持技术待证 | 维持技术待证 | 448 / 533 | 170 | I227 L448 六列原签 5a186990b770，OD205.L167 e8652db29612 |
| MyOS2:206:U206-01 | 维持技术待证 | 维持技术待证 | 449 / 534 | 171 | I227 L449 六列原签 dae417e0f383，OD206.L683 7e915d0869d8 |
| MyOS2:207:U207-01 | 维持技术待证 | 维持技术待证 | 450 / 535 | 172 | I227 L450 六列原签 9524d6588a36，OD207.L1209-1328 8ed20b9ab9c6 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-01 | 维持已闭 | 维持已闭 | 451 / 536 | 173 | I227 L451 六列原签 99f5476c1c15 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-02 | 维持已闭 | 维持已闭 | 452 / 537 | 174 | I227 L452 六列原签 5ae5047a79e2 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-03 | 维持已闭 | 维持已闭 | 453 / 538 | 175 | I227 L453 六列原签 f9d775bfd8f0 |
| MyOS2:208:U208-01 | 维持技术待证 | 维持技术待证 | 454 / 539 | 176 | I227 L454 六列原签 39753dbf1fe5，OD208.L5841 dfd7258f4f33 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-01 | 维持已闭 | 维持已闭 | 455 / 540 | 177 | I227 L455 六列原签 691fbac680b3 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-02 | 维持已闭 | 维持已闭 | 456 / 541 | 178 | I227 L456 六列原签 d6bdea53b932 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-03 | 维持已闭 | 维持已闭 | 457 / 542 | 179 | I227 L457 六列原签 19399694c9a3 |
| MyOS2:209:U209-01 | 维持技术待证 | 维持技术待证 | 458 / 543 | 180 | I227 L458 六列原签 c9db77394405，OD209.L1210 3e8e152ad43e |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-01 | 维持已闭 | 维持已闭 | 459 / 544 | 181 | I227 L459 六列原签 9d5c377d2bdc |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-02 | 维持已闭 | 维持已闭 | 460 / 545 | 182 | I227 L460 六列原签 7a87caf089e4 |
| MyOS2:210:U210-01 | 维持技术待证 | 维持技术待证 | 461 / 546 | 183 | I227 L461 六列原签 986ea8cdf33c，OD210.L187 dc942d988a7c |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-01 | 维持已闭 | 维持已闭 | 462 / 547 | 184 | I227 L462 六列原签 540107be7202 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-02 | 维持已闭 | 维持已闭 | 463 / 548 | 185 | I227 L463 六列原签 8ed485269c00 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-03 | 维持已闭 | 维持已闭 | 464 / 549 | 186 | I227 L464 六列原签 b2e48aa0ff4b |
| MyOS2:211:U211-01 | 维持技术待证 | 维持技术待证 | 465 / 550 | 187 | I227 L465 六列原签 0c6dba779cdc，OD211.L201 21e8c5561356 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-01 | 维持已闭 | 维持已闭 | 466 / 551 | 188 | I227 L466 六列原签 14e45c68cdf5 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-02 | 维持已闭 | 维持已闭 | 467 / 552 | 189 | I227 L467 六列原签 3e9a688ec9c7 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-03 | 维持已闭 | 维持已闭 | 468 / 553 | 190 | I227 L468 六列原签 2339a43a3ade |
| MyOS2:212:U212-01 | 维持技术待证 | 维持技术待证 | 469 / 554 | 191 | I227 L469 六列原签 2ce5507a3de7，OD212.L505 619b032fd771 |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-01 | 维持已闭 | 维持已闭 | 470 / 555 | 192 | I227 L470 六列原签 504584b74557 |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-02 | 维持已闭 | 维持已闭 | 471 / 556 | 193 | I227 L471 六列原签 5d20faa6de28 |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-03 | 维持已闭 | 维持已闭 | 472 / 557 | 194 | I227 L472 六列原签 f35a9eb6baa9 |
| MyOS2:213:U213-01 | 维持技术待证 | 维持技术待证 | 473 / 558 | 195 | I227 L473 六列原签 812a350c980b，OD213.L1976 3bf4e4068767 |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-01 | 维持已闭 | 维持已闭 | 474 / 559 | 196 | I227 L474 六列原签 26822e363963 |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-02 | 维持已闭 | 维持已闭 | 475 / 560 | 197 | I227 L475 六列原签 7567b69d4466 |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-03 | 维持已闭 | 维持已闭 | 476 / 561 | 198 | I227 L476 六列原签 8d2dd6df0819 |
| MyOS2:214:U214-01 | 维持技术待证 | 维持技术待证 | 477 / 562 | 199 | I227 L477 六列原签 3d339d3f977c，OD214.L3200 7c7ff8eb5892 |
| CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-01 | 维持已闭 | 维持已闭 | 478 / 563 | 200 | I227 L478 六列原签 079e4455714a |
| CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-02 | 维持已闭 | 维持已闭 | 479 / 564 | 201 | I227 L479 六列原签 a282faf4faa6 |
| MyOS2:215:U215-01 | 维持技术待证 | 维持技术待证 | 480 / 565 | 202 | I227 L480 六列原签 9d74dd3e04b7，D215.L4917 694ff0864d25 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-01 | 维持已闭 | 维持已闭 | 481 / 566 | 203 | I227 L481 六列原签 f990047b549d |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-02 | 维持已闭 | 维持已闭 | 482 / 567 | 204 | I227 L482 六列原签 985b9b00c665 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-03 | 维持已闭 | 维持已闭 | 483 / 568 | 205 | I227 L483 六列原签 74de4f062c98 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-04 | 维持已闭 | 维持已闭 | 484 / 569 | 206 | I227 L484 六列原签 8c74e1197487 |
| MyOS2:216:U216-01 | 维持技术待证 | 维持技术待证 | 485 / 570 | 207 | I227 L485 六列原签 d7ae434a2dfc，D216.L3735 f5251389869a |
| CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-01 | 维持已闭 | 维持已闭 | 486 / 571 | 208 | I227 L486 六列原签 52ee5b53ad69 |
| CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-02 | 维持已闭 | 维持已闭 | 487 / 572 | 209 | I227 L487 六列原签 fba026328323 |
| MyOS2:217:U217-01 | 维持技术待证 | 维持技术待证 | 488 / 573 | 210 | I227 L488 六列原签 60a8ee7260a0，D217.L117 7bfa733e546e |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-01 | 维持已闭 | 维持已闭 | 489 / 574 | 211 | I227 L489 六列原签 1db0bc3f81e6 |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-02 | 维持已闭 | 维持已闭 | 490 / 575 | 212 | I227 L490 六列原签 1bb1c92f6c9d |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-03 | 维持已闭 | 维持已闭 | 491 / 576 | 213 | I227 L491 六列原签 b3882842128e |
| MyOS2:218:U218-01 | 维持技术待证 | 维持技术待证 | 492 / 577 | 214 | I227 L492 六列原签 0d3180b01eb6，D218.L461 4f0134a95f8c |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-01 | 维持已闭 | 维持已闭 | 493 / 578 | 215 | I227 L493 六列原签 1754bedf20fa |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-02 | 维持已闭 | 维持已闭 | 494 / 579 | 216 | I227 L494 六列原签 5c8ac161ad33 |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-03 | 维持已闭 | 维持已闭 | 495 / 580 | 217 | I227 L495 六列原签 653db5ee180a |
| MyOS2:219:U219-01 | 维持技术待证 | 维持技术待证 | 496 / 581 | 218 | I227 L496 六列原签 7d63f9abc4d0，D219.L469 c4fbd28055fc |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-01 | 维持已闭 | 维持已闭 | 497 / 582 | 219 | I227 L497 六列原签 d462e9876e5c |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-02 | 维持已闭 | 维持已闭 | 498 / 583 | 220 | I227 L498 六列原签 ff05dd193896 |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-03 | 维持已闭 | 维持已闭 | 499 / 584 | 221 | I227 L499 六列原签 60a21af6e938 |
| MyOS2:220:U220-01 | 维持技术待证 | 维持技术待证 | 500 / 585 | 222 | I227 L500 六列原签 bad75eb0cf4c，D220.L118 1f37f2fb67bd |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-01 | 维持已闭 | 维持已闭 | 501 / 586 | 223 | I227 L501 六列原签 dd5922753e3f |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-02 | 维持已闭 | 维持已闭 | 502 / 587 | 224 | I227 L502 六列原签 b701a9e6a23a |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-03 | 维持已闭 | 维持已闭 | 503 / 588 | 225 | I227 L503 六列原签 eb06c5f82f54 |
| MyOS2:221:U221-01 | 维持技术待证 | 维持技术待证 | 504 / 589 | 226 | I227 L504 六列原签 b826a183c389，D221.L302 f2f9f8742b97 |
| CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221::R221-01 | 维持已闭 | 维持已闭 | 505 / 590 | 227 | I227 L505 六列原签 21fc945045c2 |
| CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221::R221-02 | 维持已闭 | 维持已闭 | 506 / 591 | 228 | I227 L506 六列原签 b6303489c4e7 |
| MyOS2:222:U222-01 | 维持技术待证 | 维持技术待证 | 507 / 592 | 229 | I227 L507 六列原签 ab0b19803076，D222.L367 83d85f2133a7 |
| CORE-KERNEL-PCI-FUNCTION-COORDINATES-222::R222-01 | 维持已闭 | 维持已闭 | 508 / 593 | 230 | I227 L508 六列原签 2f1e372fc6ac |
| MyOS2:223:U223-01 | 维持技术待证 | 维持技术待证 | 509 / 594 | 231 | I227 L509 六列原签 83d577db1219，D223.L395 7aa15f6b03a5 |
| CORE-KERNEL-PENDING-SIGNAL-SELECTION-223::R223-01 | 维持已闭 | 维持已闭 | 510 / 595 | 232 | I227 L510 六列原签 cb378be0a539 |
| MyOS2:224:U224-01 | 维持技术待证 | 维持技术待证 | 511 / 596 | 233 | I227 L511 六列原签 8cea4fadc1ca，D224.L416 6e3d503a5491 |
| CORE-KERNEL-FAT-FIRST-CLUSTER-FIELDS-224::R224-01 | 维持已闭 | 维持已闭 | 512 / 597 | 234 | I227 L512 六列原签 d71ba16c21ab |
| MyOS2:225:U225-01 | 维持技术待证 | 维持技术待证 | 513 / 598 | 235 | I227 L513 六列原签 815bf55c1381，D225.L40 f7ae2f8afa7d |
| CORE-KERNEL-SIGNAL-MASK-WORD-EDITS-225::R225-01 | 维持已闭 | 维持已闭 | 514 / 599 | 236 | I227 L514 六列原签 2f618dacb08a |
| MyOS2:226:U226-01 | 维持技术待证 | 维持技术待证 | 515 / 600 | 237 | I227 L515 六列原签 9df767bf73c2，D226.L43 bc1f93b071ab |
| CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226::R226-01 | 维持已闭 | 本次签闭 | 516 / 601 | 238 | I227 L516 六列原签 74478b8bed34 |
| CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226::R226-02 | 维持已闭 | 本次签闭 | 517 / 602 | 239 | I227 L517 六列原签 af8f32f92144 |
| MyOS2:227:U227-01 | 维持技术待证 | 本批新增技术待证 | 518 / 603 | 240 | I227 L518 六列原签 8f750509a0c2，D227.L41 5a277a45ec9c |
| CORE-KERNEL-E820-MAP-LABELS-227::R227-01 | 本次签闭 | 本批新增开放文档 | 519 / 604 | 241 | I227 L519 六列原签 a9bf622e2fac，T228 L33、D228 L38 各七笔补正 |
| MyOS2:228:U228-01 | 本批新增技术待证 | 作者首登 | — | 43 | FIRST228 L7 首时、L15–22 权限实证；冻结六样 |
| CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-01 | 本批新增开放文档 | 本席首登 | — | 本审 | T/E L28–29、D L27、FIRST228 两个构建条件原窗 |
| CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-02 | 本批新增开放文档 | 本席首登 | — | 本审 | M L26 规范原件 RULE01–16 的 ref 与 version 同为短提交 |
| CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-03 | 本批新增开放文档 | 本席首登 | — | 本审 | M L28–29、32，T/E L28–29、E L41 比较时标待登记 |

本人签闭 R227-01 和 D00-227。D00-228 以三项各自的判闭条件续办；78 项技术门沿各自原证和授权条件续存。

## 固定来源目录、本人阅读与原生用量

下列实际来源按仓库、相对路径或冻结逻辑原件列出。MyOS2、Meta-Agent 等仓库名称随各条版本给出，所有精确行窗按该件的固定版本切取。首件逻辑名可与其完整字节、Blob 和文件 SHA 对照。

| 源键 | 仓库 · ref @ 固定版本 | 仓库相对路径或冻结逻辑名 | Blob / SHA | B/LF/CR/TAB |
| --- | --- | --- | --- | --- |
| RULE01 | 08822407d/MyOS2 · refs/remotes/origin/agent/MYOS2-LEAD-002 @ 9f45df56fa73 | agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md | ddc6117ded77 / 199d80aca4e3 | 90690/610/0/0 |
| RULE02 | 08822407d/MyOS2 · refs/remotes/origin/agent/MYOS2-LEAD-002 @ 9f45df56fa73 | agent-workspace/README.md | 1deef3891013 / 3eacc59b473a | 4893/52/0/0 |
| RULE03 | 08822407d/MyOS2 · refs/remotes/origin/agent/MYOS2-LEAD-002 @ 9f45df56fa73 | agent-workspace/conventions.md | ca21465d1319 / 78cf52c177ed | 6041/63/0/0 |
| RULE04 | 08822407d/MyOS2 · refs/remotes/origin/agent/MYOS2-LEAD-002 @ 9f45df56fa73 | agent-workspace/tasks/00-gpt-task-protocol-v2.md | ebb0e304cf48 / 3a38f239f4a8 | 10239/117/0/0 |
| RULE05 | 08822407d/MyOS2 · refs/remotes/origin/agent/MYOS2-LEAD-002 @ 9f45df56fa73 | agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md | 4d22d565ab9e / 87611ad53e68 | 9294/108/0/0 |
| RULE06 | 08822407d/MyOS2 · refs/remotes/origin/agent/MYOS2-LEAD-002 @ 9f45df56fa73 | agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md | a0156f00594d / 9fbdaf9a174b | 3542/41/0/0 |
| RULE07 | 08822407d/MyOS2 · refs/remotes/origin/agent/MYOS2-LEAD-002 @ 9f45df56fa73 | agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md | 9a8b0d039cef / 3c4665950f27 | 3392/45/0/0 |
| RULE08 | 08822407d/MyOS2 · refs/remotes/origin/agent/MYOS2-LEAD-002 @ 9f45df56fa73 | agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md | 2dd70d822b3b / a60f26834a71 | 6281/79/0/0 |
| RULE09 | 08822407d/MyOS2 · refs/remotes/origin/agent/MYOS2-LEAD-002 @ 9f45df56fa73 | agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md | 3b92828411e5 / 4170527390d2 | 6476/68/0/0 |
| RULE10 | 08822407d/MyOS2 · refs/remotes/origin/agent/MYOS2-LEAD-002 @ 9f45df56fa73 | agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md | ae8f04daa248 / e2f8e1ad062d | 4821/58/0/0 |
| RULE11 | 08822407d/MyOS2 · refs/remotes/origin/agent/MYOS2-LEAD-002 @ 9f45df56fa73 | agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md | c84b0e04c524 / 256e51a561a5 | 5479/65/0/0 |
| RULE12 | 08822407d/MyOS2 · refs/remotes/origin/agent/MYOS2-LEAD-002 @ 9f45df56fa73 | agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md | a66d24912f6f / 94610f2cbccc | 7060/68/0/0 |
| RULE13 | 08822407d/MyOS2 · refs/remotes/origin/agent/MYOS2-LEAD-002 @ 9f45df56fa73 | agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md | 9ad1f8667620 / b48ecd092860 | 15159/140/0/0 |
| RULE14 | 08822407d/MyOS2 · refs/remotes/origin/agent/MYOS2-LEAD-002 @ 9f45df56fa73 | agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md | 5f2b12f75534 / 078c013e797e | 4714/59/0/0 |
| RULE15 | 08822407d/MyOS2 · refs/remotes/origin/agent/MYOS2-LEAD-002 @ 9f45df56fa73 | agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md | 56dddd4d796d / 15df133f06ce | 10466/67/0/0 |
| RULE16 | 08822407d/MyOS2 · refs/remotes/origin/agent/MYOS2-LEAD-002 @ 9f45df56fa73 | agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md | 968a986742bb / 5663f6a293fe | 14981/122/0/0 |
| RULE17 | 08822407d/Meta-Agent · 已冻规约原件 @ 016ab9422da4 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/06-independent-design/49-common-guidance-1.1-r10.359-release.md | 5118bd5f0696 / 747381e11a89 | 3703/17/0/0 |
| RULE18 | 08822407d/Meta-Agent · 已冻规约原件 @ 590e4eb16508 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/04-pack.md | adf45318ba17 / d93ef66c34dc | 8179/35/0/0 |
| RULE19 | 08822407d/Meta-Agent · 已冻规约原件 @ 590e4eb16508 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/05-distribution.md | a2ba14792c3d / 2895ff5b585b | 4787/33/0/0 |
| RULE20 | 08822407d/Meta-Agent · 已冻规约原件 @ b234c6c91a2e | current/behavior-guidance-entry.md | 881fd8c1076e / b6f90a7ded46 | 5777/49/0/0 |
| RULE21 | 08822407d/Meta-Agent · 已冻规约原件 @ b234c6c91a2e | agent-guidance/model-registry.md | 0924de22a54d / d028276fd654 | 18054/94/0/0 |
| RULE22 | 08822407d/Mnemosyne · 已冻规约原件 @ 273f02080353 | README.md | 03e50b9c9723 / 6470d9888f7e | 9030/44/0/0 |
| RULE23 | 08822407d/Mnemosyne · 已冻规约原件 @ 273f02080353 | commands/receive-mnemosyne-handoff.md | 4db4a5ceaaff / 27c9c8ae49f3 | 5563/86/0/0 |
| RULE24 | 08822407d/Mnemosyne · 已冻规约原件 @ 273f02080353 | current/human-approved-spec.md | 058bdbbe3ccb / 6565dda20b88 | 26857/272/0/0 |
| RULE25 | 08822407d/Mnemosyne · 已冻规约原件 @ 273f02080353 | notes/registries/project-research-display-name-registry-v0.1.md | 725d789916fb / 44623fc0b5cd | 58846/595/0/0 |
| RULE26 | 08822407d/Meta-Agent · 已冻规约原件 @ 590e4eb16508 | 07-review-kit.tar.gz!README.md | 674f0eddb672 / 2022395d8ee4 | 2607/19/0/0 |
| RULE27 | 08822407d/Meta-Agent · 已冻规约原件 @ 590e4eb16508 | 07-review-kit.tar.gz!archive/agent-guidance/norm-candidates/README.md | bf1aa1bcdd26 / 8a04c2610fe0 | 7073/94/0/0 |
| RULE28 | 08822407d/Meta-Agent · 已冻规约原件 @ 590e4eb16508 | 07-review-kit.tar.gz!FULL-RULES.md | f418cf329390 / c875594cc212 | 103946/572/0/0 |
| C298 | 08822407d/MyOS2 · refs/remotes/origin/agent/MYOS2-LEAD-002 @ 9f45df56fa73 | agent-workspace/lead/MYOS2-LEAD-002/298-kernel-clocksource-conversion-span-contract.md | 01c7ebe70da3 / b299d7fd79da | 91537/718/0/0 |
| AD227 | 08822407d/MyOS2 · refs/remotes/origin/agent/MYOS2-LEAD-002 @ 9f45df56fa73 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-E820-MAP-LABELS-227-review.md | be16a45c9bb1 / 523d7c2a97a5 | 116733/765/0/0 |
| K227 | 08822407d/MyOS2 · refs/remotes/origin/agent/MYOS2-LEAD-002 @ 9f45df56fa73 | agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-21-e820-map-labels227-reviewed-clocksource-conversion-span228.md | 43dd5b9e6632 / 3ed8bc8b06a3 | 12140/179/0/0 |
| D | 08822407d/MyOS2 · refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 653a77340578 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-clocksource-conversion-span-228/deferred-findings.yaml | 3dd9c3427c38 / f63fa756cd49 | 1100025/390/0/0 |
| T | 08822407d/MyOS2 · refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 653a77340578 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-clocksource-conversion-span-228/kernel-clocksource-conversion-span.md | 416391d4cd41 / d619a257a661 | 70490/91/0/0 |
| A | 08822407d/MyOS2 · refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 653a77340578 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-clocksource-conversion-span-228/facts-and-boundaries.yaml | a5f1fdca3e7f / 55bf8f229af5 | 44315/152/0/0 |
| B | 08822407d/MyOS2 · refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 653a77340578 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-clocksource-conversion-span-228/kernel-clocksource-conversion-span-paths.dot | 40adea97009d / 0b7ed8795478 | 48981/142/0/0 |
| E | 08822407d/MyOS2 · refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 653a77340578 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-clocksource-conversion-span-228/evidence.md | 601339bb3d28 / 7b18b7bdb524 | 78000/256/0/63 |
| READ | MyOS2 本机原件 · 第 228 批作者个人 read-ledger.json | 第 228 批作者个人 read-ledger.json | 39d3c2fb4adc / dea318774c0e | 19448/699/0/0 |
| ROLE | MyOS2 本机原件 · 第 228 批实派 author.json | 第 228 批实派 author.json | 2a5d3ce1d60c / e3b08c36d700 | 661/17/0/0 |
| OWNER | MyOS2 本机原件 · 第 226–230 窗 Owner 授权及后决 owner-resume.json | 第 226–230 窗 Owner 授权及后决 owner-resume.json | b727cfe64f9c / 7dbd69b39837 | 2766/54/0/0 |
| G00 | MyOS2 本机原件 · 第 228 批作者首次 author-g00/verified.json | 第 228 批作者首次 author-g00/verified.json | e12c79021ff1 / c0f4a27f6095 | 5153/273/0/0 |
| TIME_FLAGS | 08822407d/MyOS2 · refs/remotes/origin/time @ a039d9803ade | mykernel/scripts/options_flags.cmake | 6019436417ad / 67d64e8ae02f | 2658/84/0/87 |
| DIRECT_FLAGS | 08822407d/MyOS2 · refs/remotes/origin/master @ 265f8a5a04cd | mykernel/scripts/options_flags.cmake | 6019436417ad / 67d64e8ae02f | 2658/84/0/87 |
| HIST_FLAGS | 08822407d/MyOS2 · source-master:HEAD @ e8e60cd19540 | mykernel/scripts/options_flags.cmake | 69f129d529fe / fb42dce04a4a | 2546/78/0/83 |
| TIME_PANIC | 08822407d/MyOS2 · refs/remotes/origin/time @ a039d9803ade | mykernel/debug/panic.c | 2e9d5b195559 / 08104a5fa836 | 6472/213/0/210 |
| DIRECT_PANIC | 08822407d/MyOS2 · refs/remotes/origin/master @ 265f8a5a04cd | mykernel/debug/panic.c | 2e9d5b195559 / 08104a5fa836 | 6472/213/0/210 |
| HIST_PANIC | 08822407d/MyOS2 · source-master:HEAD @ e8e60cd19540 | mykernel/debug/panic.c | a66882bf491d / 45f2862ffa29 | 6476/213/0/210 |
| CONV | 08822407d/MyOS2 · refs/remotes/origin/master @ 265f8a5a04cd | agent-workspace/conventions.md | ca21465d1319 / 78cf52c177ed | 6041/63/0/0 |
| FIRST228 | MyOS2 本机原件 · 第 228 批作者独立首笔 | U228-first-record.json | 0fc9d70a8bc0 / 9619a6a2ee68 | 148559/6223/0/0 |
| CS | 08822407d/MyOS2 · refs/remotes/origin/time @ a039d9803ade | mykernel/time/clocksource/clocksource.c | 437cdd2e222d / 2034d4b45559 | 12889/428/0/398 |
| CY | 08822407d/MyOS2 · refs/remotes/origin/time @ a039d9803ade | mykernel/time/clocksource/clocksource.h | 1f12101ef2d1 / 5d91b8b4efb1 | 2696/99/0/170 |
| API | 08822407d/MyOS2 · refs/remotes/origin/time @ a039d9803ade | mykernel/time/clocksource/clocksource_api.h | 2b14c7a9869a / bd7b40b761e6 | 1191/31/0/22 |
| MIN | 08822407d/MyOS2 · refs/remotes/origin/time @ a039d9803ade | mykernel/include/linux/kernel/minmax.h | d22095ba1acc / 51524c16a59a | 4681/162/0/276 |
| LIMIT | 08822407d/MyOS2 · refs/remotes/origin/time @ a039d9803ade | mykernel/include/linux/kernel/limits.h | 6cf9b01e4068 / b668ea716ab9 | 1237/40/0/102 |
| KINT | 08822407d/MyOS2 · refs/remotes/origin/time @ a039d9803ade | mykernel/include/linux/kernel/asm-generic/int-ll64.h | 101d49bbd30f / e169e4f1c4f8 | 906/41/0/79 |
| INT | 08822407d/MyOS2 · refs/remotes/origin/time @ a039d9803ade | mykernel/include/uapi/asm-generic/int-ll64.h | 14802a5ae5f4 / 99eec9bd74a3 | 874/38/0/53 |
| C103 | 08822407d/MyOS2 · refs/remotes/origin/agent/MYOS2-LEAD-002 @ f136ed264db4 | agent-workspace/lead/MYOS2-LEAD-002/147-user-timekeeping-readout-contract.md | 48e225935302 / a014260e7563 | 23596/221/0/0 |
| AD102 | 08822407d/MyOS2 · refs/remotes/origin/agent/MYOS2-LEAD-002 @ f136ed264db4 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-USER-HPET-ENABLE-CLOCKSOURCE-102-review.md | f3c64ffad77f / f1734b9e036e | 19682/294/0/38 |
| E103 | 08822407d/MyOS2 · refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 4e2486c25b41 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-timekeeping-readout-103/evidence.md | 75fe2b692f57 / 346e70626b5b | 43916/1057/0/859 |
| SEARCH_833366e1 | 08822407d/MyOS2 · refs/remotes/origin/agent/MYOS2-LEAD-002 @ 9f45df56fa73 | agent-workspace/lead/MYOS2-LEAD-002/147-user-timekeeping-readout-contract.md | 48e225935302 / a014260e7563 | 23596/221/0/0 |
| SEARCH_285ae942 | 08822407d/MyOS2 · refs/remotes/origin/agent/MYOS2-LEAD-002 @ 9f45df56fa73 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-USER-HPET-ENABLE-CLOCKSOURCE-102-review.md | f3c64ffad77f / f1734b9e036e | 19682/294/0/38 |
| SEARCH_26c79313 | 08822407d/MyOS2 · refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 4e2486c25b41 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-rtc-wall-clock-104/evidence.md | a2864eb8efe7 / bba5092a6b46 | 34875/793/0/854 |
| SEARCH_41ce7e34 | 08822407d/MyOS2 · refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 4e2486c25b41 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-timekeeping-readout-103/facts-and-boundaries.yaml | 14b62bbb8990 / 3990b7197147 | 149777/4327/0/0 |
| T227 | 08822407d/MyOS2 · refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 4e2486c25b41 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/kernel-e820-map-labels.md | c354fa8c70ed / fa265d9dbdde | 58127/99/0/0 |
| D227 | 08822407d/MyOS2 · refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 4e2486c25b41 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/deferred-findings.yaml | aea4ec745128 / c9e509f884dc | 902952/381/0/0 |
| FIRST227 | MyOS2 本机原件 · U227-first-record.json | U227-first-record.json | 34bbd2345f90 / 8a17a3dbced3 | 85384/3834/0/0 |
| C297 | 08822407d/MyOS2 · refs/remotes/origin/agent/MYOS2-LEAD-002 @ f136ed264db4 | agent-workspace/lead/MYOS2-LEAD-002/297-kernel-e820-map-labels-contract.md | 7c7f822c39db / 522a15ae87c9 | 97235/590/0/0 |
| G00_227 | MyOS2 本机原件 · 第 227 批作者首次 author-g00/verified.json | 第 227 批作者首次 author-g00/verified.json | 22094848d963 / 9d3d52b2525a | 5105/270/0/0 |
| DIV | 08822407d/MyOS2 · refs/remotes/origin/time @ a039d9803ade | mykernel/include/linux/kernel/asm-generic/div64.h | 0bfc03b66e5f / 27efb68e754f | 1392/52/0/69 |
| TYPE | 08822407d/MyOS2 · refs/remotes/origin/time @ a039d9803ade | mykernel/include/linux/kernel/types.h | ef531baa8317 / 455ddf978d1c | 6524/240/0/521 |
| AD226 | 08822407d/MyOS2 · refs/remotes/origin/agent/MYOS2-LEAD-002 @ f136ed264db4 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226-review.md | c1926bb0d6ab / eadfdf86a37e | 99768/772/0/0 |
| OD174 | 08822407d/MyOS2 · refs/remotes/origin/claude/dazzling-cori-q0dnyt @ b1399c949365 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/deferred-findings.yaml | c81b9a45724b / 398b6196d06c | 3411/84/0/0 |
| OD175 | 08822407d/MyOS2 · refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 3221fd6694e9 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/deferred-findings.yaml | a66a6c581707 / 5ecce74e398f | 19412/562/0/0 |
| OD176 | 08822407d/MyOS2 · refs/remotes/origin/claude/dazzling-cori-q0dnyt @ bebc77514916 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/deferred-findings.yaml | 77c1375c5c4a / 28dcd06f772c | 16324/511/0/0 |
| OD177 | 08822407d/MyOS2 · refs/remotes/origin/claude/dazzling-cori-q0dnyt @ b96fa017a84c | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-integer-rounding-177/deferred-findings.yaml | 49c4f06742a6 / f79eb0bea32a | 25375/901/0/0 |
| OD178 | 08822407d/MyOS2 · refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 44222d7c168a | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bit-rotation-sign-extension-178/deferred-findings.yaml | c55110b0bba0 / e3422e41eb11 | 27938/952/0/0 |
| OD179 | 08822407d/MyOS2 · refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 6ffe327fdab7 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/deferred-findings.yaml | 0366cee79d7c / 1aa7483a310e | 27675/833/0/0 |
| OD180 | 08822407d/MyOS2 · refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 341c0ed276d6 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/deferred-findings.yaml | 441fb44a45b7 / f493b3e6e9e5 | 16136/568/0/0 |
| OD181 | 08822407d/MyOS2 · refs/remotes/origin/claude/dazzling-cori-q0dnyt @ f604678d9ef1 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-device-number-fields-181/deferred-findings.yaml | 3dc3a8a1770b / aa103613d1de | 31409/904/0/0 |
| OD182 | 08822407d/MyOS2 · refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 792c5000c8c5 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/deferred-findings.yaml | e4507e5d6c53 / cc9d65f15dd7 | 33042/821/0/0 |
| OD183 | 08822407d/MyOS2 · refs/remotes/origin/claude/dazzling-cori-q0dnyt @ e6afac9fce0a | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/deferred-findings.yaml | e9a32ec83af6 / f90cf6343285 | 35447/783/0/0 |
| OD184 | 08822407d/MyOS2 · refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 2c5f2b3a0c4c | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/deferred-findings.yaml | 54639bb4ce70 / ecb6348da76a | 47082/1135/0/0 |
| OD185 | 08822407d/MyOS2 · refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 3e453ef865ee | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/deferred-findings.yaml | b0868cf01fcd / ac18921c7d91 | 62106/1921/0/0 |
| OD186 | 08822407d/MyOS2 · refs/remotes/origin/claude/dazzling-cori-q0dnyt @ a920ec4d1014 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/deferred-findings.yaml | 56094b21993c / f10fc78cfaee | 113657/3794/0/0 |
| OD187 | 08822407d/MyOS2 · refs/remotes/origin/claude/dazzling-cori-q0dnyt @ c7ec472fb901 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/deferred-findings.yaml | 9e1ff679245e / ccc0bdf06a36 | 43125/951/0/0 |
| OD188 | 08822407d/MyOS2 · refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 40460128d004 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/deferred-findings.yaml | a7234c53395b / 40c213b784e2 | 45338/955/0/0 |
| OD189 | 08822407d/MyOS2 · refs/remotes/origin/claude/dazzling-cori-q0dnyt @ e8a607809191 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/deferred-findings.yaml | cbf9e9cb4833 / 9a332a0f31e3 | 81932/2201/0/0 |
| OD190 | 08822407d/MyOS2 · refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 06c13a4e7176 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/deferred-findings.yaml | d96df92b3c61 / 4c0e6b702b99 | 82973/945/0/0 |
| OD191 | 08822407d/MyOS2 · refs/remotes/origin/claude/dazzling-cori-q0dnyt @ bca848e9ff22 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/deferred-findings.yaml | d4d815625f1d / e15fc8599a69 | 111371/1953/0/0 |
| OD192 | 08822407d/MyOS2 · refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 5d728b2a17cd | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/deferred-findings.yaml | 58841c9fb573 / b01ced01cebc | 156313/3443/0/0 |
| OD193 | 08822407d/MyOS2 · refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 6d5a42f56122 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/deferred-findings.yaml | f88a0a4333ba / 63c4238d7a8d | 82024/266/0/0 |
| OD194 | 08822407d/MyOS2 · refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 1c334a46913b | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/deferred-findings.yaml | f7244bcd63b3 / e1bf4828b866 | 72021/315/0/0 |
| OD195 | 08822407d/MyOS2 · refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 5609a30d6b6b | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/deferred-findings.yaml | cf9118a9a75f / 920039973601 | 95214/233/0/0 |
| OD196 | 08822407d/MyOS2 · refs/remotes/origin/claude/dazzling-cori-q0dnyt @ c1f4a50dcee0 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/deferred-findings.yaml | 6a73a3eb70f8 / b2bebf2b1a83 | 68588/175/0/0 |
| OD197 | 08822407d/MyOS2 · refs/remotes/origin/claude/dazzling-cori-q0dnyt @ cc6afad68774 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/deferred-findings.yaml | 76c29ce79ada / 0a54c8e9ff91 | 132481/252/0/0 |
| OD198 | 08822407d/MyOS2 · refs/remotes/origin/claude/dazzling-cori-q0dnyt @ b726e21576be | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/deferred-findings.yaml | 2e987252e037 / fea5f53d413e | 100922/418/0/0 |
| OD199 | 08822407d/MyOS2 · refs/remotes/origin/claude/dazzling-cori-q0dnyt @ e0e958f2f59d | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-cache-settings-199/deferred-findings.yaml | 7ec8b1f35322 / 638b82133d74 | 148153/170/0/0 |
| OD200 | 08822407d/MyOS2 · refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 1e3cea1b4afd | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/deferred-findings.yaml | beebd5fe6c80 / 6668aecdfb02 | 67022/166/0/0 |
| OD201 | 08822407d/MyOS2 · refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 98129d5da5ed | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-count-page-orders-201/deferred-findings.yaml | 3275c3664b30 / 54578677248f | 55956/174/0/0 |
| OD202 | 08822407d/MyOS2 · refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 477102a8ac40 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/deferred-findings.yaml | 92c677039d6b / 2c80d3477f0d | 78317/149/0/0 |
| OD203 | 08822407d/MyOS2 · refs/remotes/origin/claude/dazzling-cori-q0dnyt @ a057d8d960e4 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/deferred-findings.yaml | c5be26050255 / 24636fd04f4a | 124323/152/0/0 |
| OD204 | 08822407d/MyOS2 · refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 37f4f7283f87 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/deferred-findings.yaml | 0c80e8b70623 / 0ac02c128bf1 | 121409/159/0/0 |
| OD205 | 08822407d/MyOS2 · refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 8a36a195b4bd | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/deferred-findings.yaml | 5c86e7df9055 / 617f39ab4f3c | 198741/167/0/0 |
| OD206 | 08822407d/MyOS2 · refs/remotes/origin/claude/dazzling-cori-q0dnyt @ f0a53e9be8cc | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fs-type-registry-206/deferred-findings.yaml | 82d096df3a93 / 18777c307309 | 405453/692/0/0 |
| OD207 | 08822407d/MyOS2 · refs/remotes/origin/claude/dazzling-cori-q0dnyt @ b95a7b943914 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/deferred-findings.yaml | 52d13a9cc2a1 / 1e38ed4e0226 | 588021/1328/0/0 |
| OD208 | 08822407d/MyOS2 · refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 00c3e397cfe8 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/deferred-findings.yaml | b57b7087955b / dda1739f0f24 | 364172/5850/0/0 |
| OD209 | 08822407d/MyOS2 · refs/remotes/origin/claude/dazzling-cori-q0dnyt @ c1aa06f3db5c | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/deferred-findings.yaml | 688599f4a9fc / 8272de7c57d6 | 519924/1210/0/0 |
| OD210 | 08822407d/MyOS2 · refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 70ec23a6e021 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/deferred-findings.yaml | e92eca9bbbae / 88d0507a6ab3 | 834185/187/0/0 |
| OD211 | 08822407d/MyOS2 · refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 65bdd0f9361d | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/deferred-findings.yaml | d9c39d4bd39f / 7614e8786fd1 | 919946/201/0/0 |
| OD212 | 08822407d/MyOS2 · refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 3c125777367a | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/deferred-findings.yaml | 929aa725b8da / 94b0e5417ead | 789007/505/0/0 |
| OD213 | 08822407d/MyOS2 · refs/remotes/origin/claude/dazzling-cori-q0dnyt @ ec37b2660cd3 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/deferred-findings.yaml | 9353dd80a875 / f3fd0791c6dc | 586728/1976/0/0 |
| OD214 | 08822407d/MyOS2 · refs/remotes/origin/claude/dazzling-cori-q0dnyt @ ab5082b86f47 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/deferred-findings.yaml | 44c196272970 / 11a17f1313d4 | 922839/3213/0/0 |
| D215 | 08822407d/MyOS2 · refs/remotes/origin/claude/dazzling-cori-q0dnyt @ db74f81d30f9 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/deferred-findings.yaml | a7db623e07f0 / 57a495c5ff25 | 1721828/4930/0/0 |
| D216 | 08822407d/MyOS2 · refs/remotes/origin/claude/dazzling-cori-q0dnyt @ d4b4805b5cd6 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/deferred-findings.yaml | cbb2c3667c7d / 72272935a77f | 2152991/3771/0/0 |
| D217 | 08822407d/MyOS2 · refs/remotes/origin/claude/dazzling-cori-q0dnyt @ aac6ed240413 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/deferred-findings.yaml | 522770f17858 / c3314f23ade2 | 514834/127/0/0 |
| D218 | 08822407d/MyOS2 · refs/remotes/origin/claude/dazzling-cori-q0dnyt @ de0a3519c60a | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-mode-attrs-218/deferred-findings.yaml | 34dcb3a025d1 / 97c844b52a87 | 392099/462/0/0 |
| D219 | 08822407d/MyOS2 · refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 10f03c00a907 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/deferred-findings.yaml | 299336a5d1dc / 5a34a8435425 | 230627/469/0/0 |
| D220 | 08822407d/MyOS2 · refs/remotes/origin/claude/dazzling-cori-q0dnyt @ b66fb134d84a | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/deferred-findings.yaml | 43586e51f037 / 94222f59b7f4 | 172681/118/0/0 |
| D221 | 08822407d/MyOS2 · refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 9810123f7254 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/deferred-findings.yaml | 1e92fd7efea2 / d35909090da6 | 563231/303/0/0 |
| D222 | 08822407d/MyOS2 · refs/remotes/origin/claude/dazzling-cori-q0dnyt @ bff88e261b48 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/deferred-findings.yaml | 6162a2c185ce / 0bf61f3694bb | 866918/369/0/0 |
| D223 | 08822407d/MyOS2 · refs/remotes/origin/claude/dazzling-cori-q0dnyt @ f87b6085b1a0 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/deferred-findings.yaml | 62bc7bbd29f8 / 2ccea048c790 | 2582941/397/0/0 |
| D224 | 08822407d/MyOS2 · refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 1031eea0aeac | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/deferred-findings.yaml | 03eb91bfa6d5 / 1610699ef7b1 | 1593474/417/0/0 |
| D225 | 08822407d/MyOS2 · refs/remotes/origin/claude/dazzling-cori-q0dnyt @ edd14796a535 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/deferred-findings.yaml | 44f958b07364 / b84050d1fb73 | 1186135/377/0/0 |
| D226 | 08822407d/MyOS2 · refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 24f58445072b | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/deferred-findings.yaml | bd9fe22ce6c9 / 49286b5fe879 | 1721572/338/0/0 |
| FIRST226 | MyOS2 本机原件 · U226-first-record.json | U226-first-record.json | 0b2f0e2d837e / f87e69af1a46 | 55719/2191/0/0 |
| A226 | 08822407d/MyOS2 · refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 24f58445072b | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/facts-and-boundaries.yaml | 14adb0316843 / 3cda48268d48 | 104327/153/0/0 |
| E226 | 08822407d/MyOS2 · refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 24f58445072b | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/evidence.md | d0056e16f20f / 2f5d6a474499 | 213567/331/0/62 |
| B226 | 08822407d/MyOS2 · refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 24f58445072b | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/kernel-workqueue-idle-threshold-paths.dot | 0da279ca48d8 / ca428e74eb9e | 117563/162/0/0 |
| A227 | 08822407d/MyOS2 · refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 4e2486c25b41 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/facts-and-boundaries.yaml | e68da1ed93f2 / a62995a3141f | 68266/188/0/0 |
| E227 | 08822407d/MyOS2 · refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 4e2486c25b41 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/evidence.md | 8c4fbd2b27e2 / a14a42075c65 | 102691/266/0/99 |
| B227 | 08822407d/MyOS2 · refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 4e2486c25b41 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/kernel-e820-map-labels-paths.dot | c366129cf989 / 92b930a12679 | 76069/187/0/0 |
| AD216 | 08822407d/MyOS2 · refs/remotes/origin/agent/MYOS2-LEAD-002 @ fb4ade2a42e6 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-LIST-RANGE-DEQUEUE-216-review.md | 5d0b2f18055f / 4a9b0044ed38 | 42797/477/0/0 |
| AD217 | 08822407d/MyOS2 · refs/remotes/origin/agent/MYOS2-LEAD-002 @ 9f65da6ac127 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-HEADER-FIELDS-217-review.md | 9121304edeb8 / da68b0cb4214 | 45670/470/0/0 |
| AD218 | 08822407d/MyOS2 · refs/remotes/origin/agent/MYOS2-LEAD-002 @ 4efb1ded810c | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-MODE-ATTRS-218-review.md | 436d056b89aa / b7edced5fecf | 46482/496/0/0 |
| AD219 | 08822407d/MyOS2 · refs/remotes/origin/agent/MYOS2-LEAD-002 @ 4b8a76aaa23b | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-UID-GID-PROJECTIONS-219-review.md | f2c41e3637b9 / a7a79ac7fb59 | 51617/432/0/0 |
| AD220 | 08822407d/MyOS2 · refs/remotes/origin/agent/MYOS2-LEAD-002 @ 0de5284423b3 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-NICE-PRIORITY-SCALES-220-review.md | 64be0b268f72 / 8367dae23244 | 60123/557/0/0 |
| AD221 | 08822407d/MyOS2 · refs/remotes/origin/agent/MYOS2-LEAD-002 @ 2fd93f4a9be7 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221-review.md | 263cbabaad1c / e645cd2bb246 | 80930/562/0/0 |
| AD222 | 08822407d/MyOS2 · refs/remotes/origin/agent/MYOS2-LEAD-002 @ d5076b113920 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-FUNCTION-COORDINATES-222-review.md | be1000e11558 / 2d680b93b7bb | 125652/738/0/0 |
| AD223 | 08822407d/MyOS2 · refs/remotes/origin/agent/MYOS2-LEAD-002 @ 030112e58c5a | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PENDING-SIGNAL-SELECTION-223-review.md | 5e9a02bd6940 / 634155be48f0 | 139816/747/0/0 |
| AD224 | 08822407d/MyOS2 · refs/remotes/origin/agent/MYOS2-LEAD-002 @ f7e839029ad0 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-FIRST-CLUSTER-FIELDS-224-review.md | 720915410e09 / a47587bce2f0 | 108295/790/0/0 |
| AD225 | 08822407d/MyOS2 · refs/remotes/origin/agent/MYOS2-LEAD-002 @ 189fa8eb9d48 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-SIGNAL-MASK-WORD-EDITS-225-review.md | 5e72aa415134 / bd0f20c8d539 | 115277/763/0/0 |
| A223 | 08822407d/MyOS2 · refs/remotes/origin/claude/dazzling-cori-q0dnyt @ f87b6085b1a0 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/facts-and-boundaries.yaml | 76dc2f7e2855 / 85ecc6e13877 | 644647/136/0/0 |
| A224 | 08822407d/MyOS2 · refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 1031eea0aeac | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/facts-and-boundaries.yaml | b3039cec8ecd / c3a620e3bc2a | 324242/154/0/0 |
| A225 | 08822407d/MyOS2 · refs/remotes/origin/claude/dazzling-cori-q0dnyt @ edd14796a535 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/facts-and-boundaries.yaml | ac3ced3f9b49 / 471b56f40846 | 134553/125/0/0 |
| B223 | 08822407d/MyOS2 · refs/remotes/origin/claude/dazzling-cori-q0dnyt @ f87b6085b1a0 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/kernel-pending-signal-selection-paths.dot | fefa87fcdca2 / cead844c6285 | 722678/162/0/0 |
| B224 | 08822407d/MyOS2 · refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 1031eea0aeac | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/kernel-fat-first-cluster-fields-paths.dot | 467724c2489a / f6c63a606845 | 370092/175/0/0 |
| B225 | 08822407d/MyOS2 · refs/remotes/origin/claude/dazzling-cori-q0dnyt @ edd14796a535 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/kernel-signal-mask-word-edits-paths.dot | 79116dac9f26 / 9fbe032af91e | 150560/136/0/0 |
| D102 | 08822407d/MyOS2 · refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 4e2486c25b41 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-hpet-enable-clocksource-102/deferred-findings.yaml | 3376b31549ac / a9507f23fd52 | 13577/358/0/0 |
| D103 | 08822407d/MyOS2 · refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 4e2486c25b41 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-timekeeping-readout-103/deferred-findings.yaml | 022ffefceb6d / 84b8581a22ff | 12219/293/0/0 |
| M | 08822407d/MyOS2 · refs/remotes/origin/claude/dazzling-cori-q0dnyt @ 653a77340578 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-clocksource-conversion-span-228/MANIFEST.md | da4b288406fc / 4fe3b8ad454f | 55970/79/0/0 |

| 本人实读规约 | 对应源键 / 原行 | 文件 SHA |
| --- | --- | --- |
| 1 | RULE01 L1–610 | 199d80aca4e3 |
| 2 | RULE02 L1–52 | 3eacc59b473a |
| 3 | RULE03 L1–63 | 78cf52c177ed |
| 4 | RULE04 L1–117 | 3a38f239f4a8 |
| 5 | RULE05 L1–108 | 87611ad53e68 |
| 6 | RULE06 L1–41 | 9fbdaf9a174b |
| 7 | RULE07 L1–45 | 3c4665950f27 |
| 8 | RULE08 L1–79 | a60f26834a71 |
| 9 | RULE09 L1–68 | 4170527390d2 |
| 10 | RULE10 L1–58 | e2f8e1ad062d |
| 11 | RULE11 L1–65 | 256e51a561a5 |
| 12 | RULE12 L1–68 | 94610f2cbccc |
| 13 | RULE13 L1–140 | b48ecd092860 |
| 14 | RULE14 L1–59 | 078c013e797e |
| 15 | RULE15 L1–67 | 15df133f06ce |
| 16 | RULE16 L1–122 | 5663f6a293fe |
| 17 | RULE17 L1–17 | 747381e11a89 |
| 18 | RULE18 L1–35 | d93ef66c34dc |
| 19 | RULE19 L1–33 | 2895ff5b585b |
| 20 | RULE20 L1–49 | b6f90a7ded46 |
| 21 | RULE21 L1–94 | d028276fd654 |
| 22 | RULE22 L1–44 | 6470d9888f7e |
| 23 | RULE23 L1–86 | 27c9c8ae49f3 |
| 24 | RULE24 L186–205 | 6565dda20b88 |
| 25 | RULE25 L445–595 | 44623fc0b5cd |
| 26 | RULE26 L1–19 | 2022395d8ee4 |
| 27 | RULE27 L1–94 | 8a04c2610fe0 |
| 28 | RULE28 L1–572 | c875594cc212 |

本人 28 项分 13 段亲读，原生段回执序号 46, 51, 56, 61, 66, 71, 76, 81, 86, 91, 96, 101, 106。最后一段止于共用规约 L572，确认事件 111，个人读账 2af64a2e954f。

| 本人另读原件 | 原生完整覆盖的物理窗（事件序号） |
| --- | --- |
| C298 | L1–326（141），L327–571（148），L572–718（153） |
| AD227 | L1–191（160），L192–411（165），L412–584（170），L585–681（175），L682–765（181） |
| K227 | L1–179（181） |

C298 L128–148 在事件 148 另次重取。作者先于本批首次 G00 读完自身 13 段和三份发布原件，个人末段确认 100；C298、AD227、K227 的实际返回与 M L47 逐段复开，G00 原生返回 229。作者自己 P13 事件 451 的原值、时间与 SHA 9cf8cd4193a2 已核。

本席 P13 取已发生的 token_count 事件 421，UTC 2026-12-20T17:28:04.348Z，原生 JSON 去日志行尾 SHA 0af155101a89。累计输入 6203978（含缓存 5823973），输出 35490（含推理 10906），总计 6239468。截至该事件单次输入峰值 239583，所报上下文窗 258400。

独审签署　MYOS2-LEAD-002-CODEX-REVIEW-228　01a29474-dbe7-7302-97fe-c183f274476b　gpt-6.2-astra / max　UNATTESTED　2026-12-21T01:30:00.136+08:00（上海）。
