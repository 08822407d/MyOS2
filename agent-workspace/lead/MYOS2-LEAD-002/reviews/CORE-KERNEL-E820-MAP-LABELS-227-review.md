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
- agent-workspace/lead/MYOS2-LEAD-002/297-kernel-e820-map-labels-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/kernel-e820-map-labels.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/kernel-e820-map-labels-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/evidence.md
open_questions:
- R227-01 由后继新增补正重开 T227、D227 和 FIRST227 的空行消费，分别以 C297 的技术门、G00 规范及实际预检原件核准用途，再由另一具名独审裁定。
- 77 个技术待证门沿首次原件办理。U227-01 需 Owner 另授指定构建和同一有效表的类型、宏、诊断请求与接收侧原证。
followup_id: CORE-KERNEL-E820-MAP-LABELS-227
role_instances:
  coordinator:
    task_id: 01a291e4-a608-7b33-b178-45ff34624829
    canonical: MYOS2-A-X17
    client_model: gpt-6.3-astra
    client_effort: ultra
    backend_attestation: UNATTESTED
  author:
    task_id: 01a2942f-eed8-7cd1-a93d-402504678354
    canonical: MYOS2-LEAD-002-CODEX-EXEC-87
    client_model: gpt-6.2-sol
    client_effort: max
    backend_attestation: UNATTESTED
  review:
    task_id: 01a29442-8771-7ca1-9855-47910cbf057e
    canonical: MYOS2-LEAD-002-CODEX-REVIEW-227
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
  design:
    task_id: 01a29450-0f54-77f0-b1ae-07d703b141f7
    canonical: MYOS2-LEAD-002-CODEX-DESIGN-228
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
author: MYOS2-LEAD-002-CODEX-EXEC-87
independent_review_by: MYOS2-LEAD-002-CODEX-REVIEW-227
successor_design_by: MYOS2-LEAD-002-CODEX-DESIGN-228
published_by: MYOS2-A-X17
reviewed_exec_short12: 4e2486c25b41
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
author_P6: 7/7/0
independent_recheck_P6: 7/7/0
independent_report_sha256_short12: b82777a8f338
designed_contract_sha256_short12: b299d7fd79da
D00:
- R227-01
closed_items:
- R226-01
- R226-02
actual_exec_G04: PASS
lead_G04_at_publication: PENDING_POST_PUBLICATION
full_local_P9: NOT_RUN
---

# 第227批独立技术裁定与主线采纳

第 227 批有界源码模型通过，两图各 120/54/66/81，每图三样合计 45/25/20/44，P6 为 7/7/0。独审分别签闭 R226-01、R226-02 和 D00-226。R227-01 退回 T、D 所消费的 C297 L545 空行出处，D00-227 开放。审后账 117/1/77/195。

本席具名原件供 MYOS2-A-X17 核验采纳。

MYOS2-LEAD-002-CODEX-EXEC-87 已完成本人 G04 并 STOP_WRITING。[唯一作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7890153966)

技术裁定原文由 MYOS2-LEAD-002-CODEX-REVIEW-227 提交。MYOS2-A-X17 核验版本、署名及范围后采纳。MYOS2-LEAD-002-CODEX-DESIGN-228 提交[后继合同](../298-kernel-clocksource-conversion-span-contract.md)。

以下为独审原件，SHA-256 短12 为 `b82777a8f338`。

---
task_id: "MYOS2-LEAD-002-CORE-CHECK-01"
track_id: "MYOS2-LEAD-002"
followup_id: "CORE-KERNEL-E820-MAP-LABELS-227"
batch: 227
record_type: "signed_independent_review"
evidence_class: "已发表六件、固定源码、八份有效表、原始技术门与具名签词"
produced_by: "gpt-6.2-astra"
reviewed_by: "MYOS2-LEAD-002-CODEX-REVIEW-227"
reviewer_task_id: "01a29442-8771-7ca1-9855-47910cbf057e"
client_model: "gpt-6.2-astra"
client_reasoning_effort: "max"
model_per_owner: "gpt-6.2-astra / max"
backend_attestation: "UNATTESTED"
subscription: "existing_only"
date: "2026-12-21T00:35:24.641+08:00"
date_timezone: "Asia/Shanghai"
base_snapshot: "refs/remotes/origin/time @ a039d9803ade"
reviewed_exec: "4e2486c25b41"
exec_parent: "24f58445072b"
released_lead: "f136ed264db4"
phase: 2
status: "final"
technical_acceptance: "PASS_BOUNDED_SOURCE_MODEL"
formal_acceptance: "RETURN_DOCUMENTATION"
D00: ["R227-01"]
closed_items: ["R226-01","R226-02"]
author_P6: "7/7/0"
recheck_P6: "7/7/0"
P1: 0
full_local_P9: "NOT_RUN"
project_runtime: "NOT_RUN"
open_questions: ["R227-01 由后继新增补正重开 T227、D227 和 FIRST227 的空行消费，分别以 C297 的技术门、G00 规范及实际预检原件核准用途，再由另一具名独审裁定。","77 个技术待证门沿首次原件办理。U227-01 需 Owner 另授指定构建和同一有效表的类型、宏、诊断请求与接收侧原证。"]
inputs_read: ["agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/deferred-findings.yaml","U227-first-record.json","第 227 批作者 G00/verified.json","agent-workspace/lead/MYOS2-LEAD-002/297-kernel-e820-map-labels-contract.md","agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md","agent-workspace/README.md","agent-workspace/conventions.md","agent-workspace/tasks/00-gpt-task-protocol-v2.md","agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md","agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md","agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md","agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md","agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md","agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md","agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md","agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md","agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md","agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md","agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md","agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md","reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/06-independent-design/49-common-guidance-1.1-r10.359-release.md","reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/04-pack.md","reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/05-distribution.md","current/behavior-guidance-entry.md","agent-guidance/model-registry.md","README.md","commands/receive-mnemosyne-handoff.md","current/human-approved-spec.md","notes/registries/project-research-display-name-registry-v0.1.md","07-review-kit.tar.gz!README.md","07-review-kit.tar.gz!archive/agent-guidance/norm-candidates/README.md","07-review-kit.tar.gz!FULL-RULES.md","第 227 批实派 author.json","第 226–230 窗 Owner 授权绑定","第 227 批作者 read-ledger.json","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226-review.md","agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-20-workqueue-idle-threshold226-reviewed-e820-map-labels227.md","mykernel/scripts/options_flags.cmake","mykernel/debug/panic.c","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/MANIFEST.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/evidence.md","U226-first-record.json","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/kernel-e820-map-labels-paths.dot","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/kernel-e820-map-labels.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/evidence.md","agent-workspace/lead/MYOS2-LEAD-002/115-user-boot-memory-map-contract.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-boot-memory-map-80/evidence.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-boot-memory-map-80/boot-memory-map-paths.dot","mykernel/arch/x86_64/mm/early/e820.c","mykernel/arch/x86_64/mm/early/e820_const.h","mykernel/include/linux/kernel/kernel.h","mykernel/include/linux/debug/printk.h","mykernel/arch/x86_64/mm/early/earlymem_api_arch.h","mykernel/arch/x86_64/kernel/setup.c","mykernel/arch/x86_64/mm/early/e820_types.h","mykernel/arch/x86_64/mm/mm_type_declaration_arch.h","mykernel/include/linux/kernel/asm-generic/int-ll64.h","mykernel/include/uapi/asm-generic/int-ll64.h","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/kernel-workqueue-idle-threshold.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-boot-memory-map-80/deferred-findings.yaml","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-SIGNAL-MASK-WORD-EDITS-225-review.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-integer-rounding-177/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bit-rotation-sign-extension-178/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-device-number-fields-181/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-cache-settings-199/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-count-page-orders-201/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fs-type-registry-206/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-mode-attrs-218/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/kernel-workqueue-idle-threshold-paths.dot","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-LIST-RANGE-DEQUEUE-216-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-HEADER-FIELDS-217-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-MODE-ATTRS-218-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-UID-GID-PROJECTIONS-219-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-NICE-PRIORITY-SCALES-220-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-FUNCTION-COORDINATES-222-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PENDING-SIGNAL-SELECTION-223-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-FIRST-CLUSTER-FIELDS-224-review.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/kernel-pending-signal-selection-paths.dot","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/kernel-fat-first-cluster-fields-paths.dot","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/kernel-signal-mask-word-edits-paths.dot","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/kernel-fat-first-cluster-fields.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/evidence.md","第 227 批 G00 和发表后两套固定对象与讨论回读","第 226 批具名独审原笔","第 227 批独审本人逐段阅读与原生用量"]
source_range_basis: "物理原行含实际行尾。SHA 表示 SHA-256 前 12 位，Blob 单列 Git 对象前 12 位。有类型的值使用保序紧凑 UTF-8 JSON 摘要。"
---

# 第 227 批具名独审 · E820 区间及有序诊断请求

第 227 批有界源码模型通过，两图各 120/54/66/81，每图三样合计 45/25/20/44，P6 为 7/7/0。独审分别签闭 R226-01、R226-02 和 D00-226。R227-01 退回 T、D 所消费的 C297 L545 空行出处，D00-227 开放。审后账 117/1/77/195。

## 实派、范围与发表回读

工作令第 31 条和 X17 原生 Owner 轮 01a29243-74e3-7e83-8d01-99d330fcbf12 对十批的授权在案，后决 01a292e0-9c08-7712-8a1e-d523b46a25ff 办理命名。MYOS2-A-X17 01a291e4-a608-7b33-b178-45ff34624829 是协调和唯一发表人，可见 gpt-6.3-astra / ultra。本席只办理本批独审，使用原有订阅。

| 职责 | 正式身份 | 原生 UUID | 可见配置 | 实证状态 |
| --- | --- | --- | --- | --- |
| 297 合同设计 | MYOS2-LEAD-002-CODEX-DESIGN-227 | 01a29421-a97d-7941-b2fa-9731eb3b38a4 | gpt-6.2-astra / max | 已发表合同签行 L590 |
| 六件作者 | MYOS2-LEAD-002-CODEX-EXEC-87 | 01a2942f-eed8-7cd1-a93d-402504678354 | gpt-6.2-sol / max | 2026-12-21T00:21:36.782+08:00 已停笔 |
| 独立复核 | MYOS2-LEAD-002-CODEX-REVIEW-227 | 01a29442-8771-7ca1-9855-47910cbf057e | gpt-6.2-astra / max | 本件实签 |

上述配置来自本机角色绑定，后台均为 UNATTESTED。固定 lead f136ed264db4 的合同、裁定和检查点均已读到末行。第 226 批独审原笔在发表裁定中唯一嵌入，字节偏移 4338，发表行等于内行加 87。

| 同轮原件 | 实际物理行 | 字节 | Blob | SHA |
| --- | --- | --- | --- | --- |
| C297 | 590 | 97235 | 7c7f822c39db | 522a15ae87c9 |
| AD226 | 772 | 99768 | c1926bb0d6ab | eadfdf86a37e |
| K226 | 181 | 12037 | 8f2127e1efd7 | 25cbec630fe1 |
| I226，AD226 L88–772 | 685 | 95430 | e7843c302eba | d5b0b7eaff65 |

发表 exec 为 refs/remotes/origin/claude/dazzling-cori-q0dnyt，lead 为 refs/remotes/origin/agent/MYOS2-LEAD-002。父 exec 24f58445072b 的 2686 个文件对象全部保留。4e2486c25b41 唯一父为该提交，目标前缀原先为空，本次新增六个文件对象，树有 2692 项。lead、time、direct master 的文件树分别有 2070、1107、1256 项。两次发表后回读的 active、fixed Contents、Blob 及所需的 raw 字节均与本机固定 Git 对象和作者停笔候选件逐字相等。

| 件 | 实发文件 | 字节 / LF | Git Blob | SHA | 实签上海时间 | 原签行 / SHA | 本件版本 / 行窗数 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| M | MANIFEST.md | 66867/78 | c863c8cfe461 | 2e1bf360563e | 2026-12-21T00:15:36.035+08:00 | L44 e50cbd010d1b | 55/108 |
| T | kernel-e820-map-labels.md | 58127/99 | c354fa8c70ed | fa265d9dbdde | 2026-12-21T00:15:19.096+08:00 | L35 2d3eea17a1fe | 24/80 |
| A | facts-and-boundaries.yaml | 68266/188 | e68da1ed93f2 | a62995a3141f | 2026-12-21T00:08:56.065+08:00 | L33 f134d1b5b040 | 8/46 |
| B | kernel-e820-map-labels-paths.dot | 76069/187 | c366129cf989 | 92b930a12679 | 2026-12-21T00:08:56.086+08:00 | L33 bdd1d329cf5c | 8/46 |
| D | deferred-findings.yaml | 902952/381 | aea4ec745128 | c9e509f884dc | 2026-12-21T00:15:18.478+08:00 | L381 03bc4663ba9a | 86/1992 |
| E | evidence.md | 102691/266 | 8c4fbd2b27e2 | a14a42075c65 | 2026-12-21T00:15:31.287+08:00 | L34 6f346caa38a4 | 25/179 |

六件共 1274972 字节，固定原件署名与实派作者一致。A、B、独立首登、D、T、E、M 的实签时序已核。停笔原笔 SHA e2b1548cd2bd，作者 G04 原笔 SHA 9cd551859f42。两套发表后对象的六份双摘要均一致。

| 实况（上海） | PR16 讨论页 | PR17 讨论页 | 唯一在场 / 零命中标记 | 直达评论回读数 |
| --- | --- | --- | --- | --- |
| 2026-12-21T00:04:01+08:00 | [64, 0] | [100, 100, 100, 100, 55, 0] | 703/1710 | 181 |
| 2026-12-21T00:19:41+08:00 | [64, 0] | [100, 100, 100, 100, 56, 0] | 704/1709 | 182 |
| 2026-12-21T00:20:39+08:00 | [64, 0] | [100, 100, 100, 100, 56, 0] | 704/1709 | 182 |

PR16 为 open，PR17 为 open draft。两 PR 行内页均为 [0]，评审页分别为 [1,0] 与 [30,0]。本席对正文 UTF-16 长度与指纹、每页至空、逐评论四字段、原讨论不变以及新增一条作者评论逐一比对。实发评论 7890153966 含唯一作者标记。作者实发后 G04 已停笔，主线采纳由 X17 办理。 [作者实发评论](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7890153966)

## 两路有界复算

本席从 C297 L133–140 读取 who 和八张表的原顺序。MAP L82–95 从 i=0 依次读取守卫、表达式和分类参数。每次成功读取 nr_entries、两处 addr、一处 size 和一处 type，最后失败守卫再读一次 nr_entries。模型中的表稳定、已经初始化，字符串有效，容量 128。size 为正且 a+size 在 u64 内可表示。LP64、8 位字节、32 位 int 与 unsigned int 及枚举兼容 unsigned int 是这些夹具的前提。结构、别名和原型另见源表。

第一路按 C 循环产生每次边经过和三类请求，第二路按码值词典在原数组坐标上取 a 与 a+(size−1)，再用 last−a+1 还原 size，核对每项请求三元组。区间模板为 `<6>%s: [mem %#018Lx-%#018Lx] `，末尾含一个空格，参数按接口位置为 who、addr、last。同一次调用各实参内部的求值顺序未指定。分类与换行均为 CONT，后者是单独的 `<c>\n`。成功项的两处 addr 均按源表达式计数。

| 表 | who | 原序 addr+size（十六进制）/ type（十进制） | n | 最终失败 i | A 四数 | B 四数 | 请求数 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| V01 | BIOS-e820 | 空表 | 0 | 0 | 15/2/13/2 | 15/2/13/2 | 0 |
| V02 | BIOS-e820 | 1000+1 / 1, 1001+ff / 2, 1100+100 / 4026531839 | 3 | 3 | 15/8/7/14 | 15/8/7/14 | 9 |
| V03 | fixture-227 | fffff000+2000 / 1 | 1 | 1 | 15/6/9/6 | 15/6/9/6 | 3 |
| V04 | BIOS-e820 | 3000+10 / 3, 4000+1 / 4, 2000+2 / 5 | 3 | 3 | 15/8/7/14 | 15/8/7/14 | 9 |
| V05 | fixture-227 | 100000000+1000 / 7, 100001000+1000 / 7 | 2 | 2 | 15/7/8/12 | 15/7/8/12 | 6 |
| V06 | BIOS-e820 | 4080+2 / 7, 4100+40 / 12, 5000+1 / 6 | 3 | 3 | 15/9/6/16 | 15/9/6/16 | 9 |
| V07 | fixture-227 | 0+1 / 6 | 1 | 1 | 15/6/9/6 | 15/6/9/6 | 3 |
| V08 | fixture-227 | fffffffffffffff0+f / 12, 200000000+1 / 1 | 2 | 2 | 15/8/7/11 | 15/8/7/11 | 6 |


| 表 / i | 起始 | 长度 | 半开末端 | 含末字节 | type | 实际分类语句与请求 | 请求序 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| V02/0 | 0x1000 | 0x1 | 0x1001 | 0x1000 | 1 | usable | 1/2/3 |
| V02/1 | 0x1001 | 0xff | 0x1100 | 0x10ff | 2 | reserved | 4/5/6 |
| V02/2 | 0x1100 | 0x100 | 0x1200 | 0x11ff | 4026531839 | soft reserved | 7/8/9 |
| V03/0 | 0xfffff000 | 0x2000 | 0x100001000 | 0x100000fff | 1 | usable | 1/2/3 |
| V04/0 | 0x3000 | 0x10 | 0x3010 | 0x300f | 3 | ACPI data | 1/2/3 |
| V04/1 | 0x4000 | 0x1 | 0x4001 | 0x4000 | 4 | ACPI NVS | 4/5/6 |
| V04/2 | 0x2000 | 0x2 | 0x2002 | 0x2001 | 5 | unusable | 7/8/9 |
| V05/0 | 0x100000000 | 0x1000 | 0x100001000 | 0x100000fff | 7 | persistent (type %u)，unsigned int 7 | 1/2/3 |
| V05/1 | 0x100001000 | 0x1000 | 0x100002000 | 0x100001fff | 7 | persistent (type %u)，unsigned int 7 | 4/5/6 |
| V06/0 | 0x4080 | 0x2 | 0x4082 | 0x4081 | 7 | persistent (type %u)，unsigned int 7 | 1/2/3 |
| V06/1 | 0x4100 | 0x40 | 0x4140 | 0x413f | 12 | persistent (type %u)，unsigned int 12 | 4/5/6 |
| V06/2 | 0x5000 | 0x1 | 0x5001 | 0x5000 | 6 | type %u，unsigned int 6 | 7/8/9 |
| V07/0 | 0x0 | 0x1 | 0x1 | 0x0 | 6 | type %u，unsigned int 6 | 1/2/3 |
| V08/0 | 0xfffffffffffffff0 | 0xf | 0xffffffffffffffff | 0xfffffffffffffffe | 12 | persistent (type %u)，unsigned int 12 | 1/2/3 |
| V08/1 | 0x200000000 | 0x1 | 0x200000001 | 0x200000000 | 1 | usable | 4/5/6 |

MAP L70–75 的六个固定标签各自 break。L76 的 PMEM 落入 L77，L77 的 PRAM 从自身入口进入同一句，二者分别携带 7、12。L78 缺省分支携带 6。8 张表输入字段写 0 次，读共 83 次，分为 nr_entries 23、addr 30、size 15、type 15。15 次 INFO、15 次分类 CONT、15 次换行 CONT，合 45 次请求。局部 i 初始化 8 次，自增 15 次，switch break 15 次，void 返回 8 次。MAP L112–115 发布表项数、产生另一个总标题，再传入 BIOS-e820。空表仍只通过入边与末次守卫。

| 边 | 起点 → 终点 | 源语义与实际可能行 | A 与 B 各自四数 | YAML 边 / SHA | DOT 箭头 / SHA |
| --- | --- | --- | --- | --- | --- |
| E01 | entry → scan | 进入与局部 i 初始化 · MAP.L82-86 | 8/8/0/8 | L44 f2262126cd92 | L52 80cc3c7f69f7 |
| E02 | scan → range | 成功守卫及 INFO 区间 · MAP.L86-90, PRINT.L28, PRINT.L131-133, PRINT.L148-149 | 8/7/1/15 | L45 292d11df594d | L61 e0a77b0be5d6 |
| E03 | scan → done | 最终失败守卫及 void 返回 · MAP.L86, MAP.L94-95 | 8/8/0/8 | L46 2cbf46aace6b | L70 d8197df2c2e9 |
| E04 | range → classify | 按值读 type 并调用分类 · MAP.L92, MAP.L68-69 | 8/7/1/15 | L47 262e7a86894c | L79 62ecab521c1c |
| E05 | classify → label_done | RAM 标签请求 · MAP.L70, ENUM.L15-20, PRINT.L38, PRINT.L150-151 | 8/3/5/3 | L48 b8df040b3700 | L88 29c250fb7438 |
| E06 | classify → label_done | RESERVED 标签请求 · MAP.L71, ENUM.L15-20, PRINT.L38, PRINT.L150-151 | 8/1/7/1 | L49 02134a3eddc4 | L97 ed1c9c2693b2 |
| E07 | classify → label_done | SOFT_RESERVED 标签请求 · MAP.L72, ENUM.L35-42, PRINT.L38, PRINT.L150-151 | 8/1/7/1 | L50 cb60937a88f2 | L106 1d9a5a90b396 |
| E08 | classify → label_done | ACPI 标签请求 · MAP.L73, ENUM.L15-20, PRINT.L38, PRINT.L150-151 | 8/1/7/1 | L51 5a3b25437690 | L115 f26606501ce0 |
| E09 | classify → label_done | NVS 标签请求 · MAP.L74, ENUM.L15-20, PRINT.L38, PRINT.L150-151 | 8/1/7/1 | L52 3900a81d9226 | L124 62529ab7b2bf |
| E10 | classify → label_done | UNUSABLE 标签请求 · MAP.L75, ENUM.L15-20, PRINT.L38, PRINT.L150-151 | 8/1/7/1 | L53 76218437e39c | L133 21c9c2dad858 |
| E11 | classify → persistent | PMEM 入口落入共享语句 · MAP.L76-77, ENUM.L15-20 | 8/2/6/3 | L54 a88cc620a6ba | L142 2f5e4bda95f7 |
| E12 | classify → persistent | PRAM 入口选择共享语句 · MAP.L77, ENUM.L29-33 | 8/2/6/2 | L55 fce50954fa92 | L151 23fee6a74027 |
| E13 | persistent → label_done | 共享语句按传入的 type 请求 CONT · MAP.L77, PRINT.L38, PRINT.L150-151 | 8/3/5/5 | L56 00aa25616ffc | L160 fdfdf61c1b34 |
| E14 | classify → label_done | 普通值走 default 并携带 type · MAP.L78, ENUM.L9-42, PRINT.L38, PRINT.L150-151 | 8/2/6/2 | L57 0ec8a9f19eb1 | L169 f7197f0be836 |
| E15 | label_done → scan | 独立换行请求及 i++ · MAP.L93, MAP.L86, PRINT.L38, PRINT.L150-151 | 8/7/1/15 | L58 104d90227d79 | L178 89fc8259392d |

每图 120/54/66/81。全部 240 个格分别与独立生成的条件、局部转换、读取、实际来源、终点和有序请求比对，零格的实际活动为空。V05 两项 PMEM 各经 E11 和 E13。V06 同时有 E11、E12，两条路径各经 E13。V03 跨过 4 GiB，V07 显式保留地址零，V08 第一项含末字节为 0xfffffffffffffffe。V04 和 V08 都按输入下标保留顺序。各表取次满足 2+4n+p，其中 p 为持久类型数。

| 冻结样本 | 夹具行 / SHA | 本图逐格物理行 | E 原样行 | 各四数 | 首格与末格 SHA |
| --- | --- | --- | --- | --- | --- |
| A V02 | L36 4be26facb821 | 77, 78, 79, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89, 90, 91 | L138–152 | 15/8/7/14 | c012d594c628 / 0a2967ab5350 |
| A V04 | L38 7764450ffb93 | 109, 110, 111, 112, 113, 114, 115, 116, 117, 118, 119, 120, 121, 122, 123 | L160–174 | 15/8/7/14 | c012d594c628 / 0a2967ab5350 |
| A V06 | L40 32fcb173c99f | 141, 142, 143, 144, 145, 146, 147, 148, 149, 150, 151, 152, 153, 154, 155 | L182–196 | 15/9/6/16 | c012d594c628 / 1a0fff3345c6 |
| B V02 | L37 dae4c72952f4 | 54, 63, 72, 81, 90, 99, 108, 117, 126, 135, 144, 153, 162, 171, 180 | L204–218 | 15/8/7/14 | 2f8357488f39 / 2f2a7e0f7e39 |
| B V04 | L39 0d3fdac5afc1 | 56, 65, 74, 83, 92, 101, 110, 119, 128, 137, 146, 155, 164, 173, 182 | L226–240 | 15/8/7/14 | c67f1fd4727a / 0b7bfade4912 |
| B V06 | L41 3568ccf24b0d | 58, 67, 76, 85, 94, 103, 112, 121, 130, 139, 148, 157, 166, 175, 184 | L248–262 | 15/9/6/16 | ba92ee337267 / 1ae52f7faa26 |

E L127–128 的图 Blob、SHA、签时、签行及图汇总均与实发表相符。E 六个样本分别回源，90 个格的方向、标签、取次、实取值、请求模板与实参或精确零取原因逐项核对。B 的 45 个样本属性另对实际箭头行。三样每图 45/25/20/44，合取覆盖 E01–E15。D L41 中六个冻结见证的类型、按键值摘要、夹具、四数和格行均已往返。

## 引文、分支和题目范围

P1 对六件、实发评论、作者与本席摘要及本原件分别复扫，私径和连续 40 位十六进制命中为零。P2/P6 从固定源重新切取 E 的七段，含 TAB 及实际行尾。M/T/A/B/D 各零槽，E 七槽。本席复切 7/7/0。

| 槽 | E 标记 / 取文行 | 原件与符号 | 定义范围 | 原文窗 | B/LF/CR/TAB | 含尾 SHA |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | L45 / L47–51 | MAP · e820_print_type | L67–80 | L69–73 | 255/5/0/35 | 454a14a802de |
| 2 | L58 / L60–64 | MAP · e820_print_type | L67–80 | L74–78 | 280/5/0/38 | fece3de5a502 |
| 3 | L71 / L73–77 | MAP · e820__print_table | L82–95 | L86–90 | 195/5/0/12 | 8975bea1e03b |
| 4 | L84 / L86–88 | MAP · e820__print_table | L82–95 | L92–94 | 68/3/0/5 | 72f3e4b96109 |
| 5 | L95 / L97–98 | PRINT · pr_info | L148–149 | L148–149 | 76/2/0/3 | 6c8e3335dcf7 |
| 6 | L105 / L107–108 | PRINT · pr_cont | L150–151 | L150–151 | 68/2/0/3 | 008572efebc4 |
| 7 | L115 / L117–120 | MAP · e820__memory_setup | L97–116 | L112–115 | 102/4/0/3 | 909e7212708d |


| P3 金丝雀 | time 行 / SHA / Blob | direct master 行 / SHA / Blob | 历史 master 行 / SHA / Blob |
| --- | --- | --- | --- |
| FLAGS | FLAGS.L41 / cbbe2a0a6613 / 6019436417ad | DIRECT_FLAGS.L41 / cbbe2a0a6613 / 6019436417ad | HIST_FLAGS.L40 / c507a180ec1d / 69f129d529fe |
| PANIC | PANIC.L79 / fbc05cdd7f27 / 2e9d5b195559 | DIRECT_PANIC.L79 / fbc05cdd7f27 / 2e9d5b195559 | HIST_PANIC.L79 / 274d8814828a / a66882bf491d |

time 固定于 a039d9803ade，当前 direct master 固定于 265f8a5a04cd，历史配对来自 e8e60cd19540。两处当前目标行与 time 原字节、Blob 均相同，两处历史原行对侧旧串各零命中。已按 CONV L6 逐字查直接 master 公约 §1 第 2 条。

P4/P11 按区分大小写的整词重查两个旧 agent-workspace 树。189fa8eb9d48 对 e820_print_type、e820__print_table、E820_TYPE_PRAM、E820_TYPE_PMEM 均为 0/0（文件/物理行）。24f58445072b 依次为 0/0、2/3、0/0、0/0。第 80 批在 E80 L346–367、B80 L36–39 已涉及打印入口与区间表达式，D80 L206–297 保留十个 BM80 门。此次有界计算覆盖分类、共享语句、类型码及请求配对。P5 保留编译器的实际枚举表示、活动宏和后台实现为待证。P10 仅静态解析 YAML、Markdown、DOT 属性、原行和 Git/API 字节。

## 逐项签闭第 226 批退回

本席签闭 CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226::R226-01。从 M227 L37、68、70 与 T227 L34、88、92–95 两处各自开始。M226 L63 acba4cb028c3 与 T226 L121 39b978b95240 把全文摘要用于局部。旧 M/T L27 与 L28 分别保有正确行窗，新两件分别给出原文件身份和实际消费窗。FIRST226 全文 L1–2191 为 55719/2191/0/0，Blob 0b2f0e2d837e，SHA f87e69af1a46。L2–22 为 1813/21/0/0，SHA 9b2c4bd0c77a。M227 L68 f7e06b2d15e6 和 T227 L88 a9bf2adaf72d 均逐处复切。

两件 L37、L34 的 /r226_01/fields 分别重开首窗的 17 个字段，所指类型和原值均相符。FIRST226 L5–10 是 EXEC-86 的原身份、UUID、首时 2026-12-20T23:13:14.678+08:00、配置及认证。L15、16、17–21、22 是 scope、authorization_needed、evidence_needed、reopen_when。D226 L43 bc1f93b071ab 的 /new_technical_gap 与首次原笔全部 22 键一致。M227 L70 重开 D226 L34 的 0/0/1 增量。E226 L322 为全文消费。U226-01 继续技术待证。

本席另行签闭 CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226::R226-02。D227 L39 96cf54a98808 原样保有 D226 L49 旧索引对象，并给出两条新的读取路径。实际签署索引在 D227 L366 f5275d3e0464。D225 L377 的整行是 290/1/0/0，SHA 9a4967f10fda，文件固定于 edd14796a535。

| 新索引 /original_source_signatures/D225/signature_fields | key 与 original.key | 实际类型与值 | 保序值 SHA |
| --- | --- | --- | --- |
| 0 | /author_signature | dict，7 键。EXEC-85，01a293cd-2dde-72b1-b120-daf3a098d20e，gpt-6.2-sol / max，UNATTESTED，原签时，deferred-findings.yaml | d64b1e65133e |
| 1 | /author_signature/signed_at | str，2026-12-20T22:27:19.401+08:00 | 305092582883 |

原七键为 authored_by、task_id、client_model、client_reasoning_effort、backend_attestation、signed_at、document。两个新索引的自身键与 original.key 均相符。从旧 M/T 消费窗和 D 的签署索引分别核同后，本席签闭 D00-226。

## 本批正式退回与判闭条件

CORE-KERNEL-E820-MAP-LABELS-227::R227-01　开放。U227-01 的专题范围与准入条件有文字依据，其中一个标为实际合同依据的行窗只含 LF。固定合同 f136ed264db4 的 C297 L545 为 1/1/0/0，SHA 01ba4719c80b。该字节与索引摘要一致，原行没有 G00 或技术门条文。

| 实有消费位置 | 原键与用途 | 物理 SHA |
| --- | --- | --- |
| T227 L28、29 | /source_ranges/C297.L545 标注“实际 G00/门作用”。/consumption_index/scope_delta/current/1 用该行说明当前门。 | 228a477d8bf8 / 5f8d985d1aad |
| D227 L27、41 | /source_ranges/C297.L545 标注“本席首次原笔实取来源”。/new_technical_gap/related_batch80/current/1 指向同一行。 | 3d5a57fa687c / 5a277a45ec9c |
| D227 L42 | /new_technical_first_original/ranges/C297.L545 留下首登导航。 | b1321e3cea61 |
| FIRST227 L55、3743–3760 | /related_batch80/current/1 与 /source_ranges/C297.L545。原笔的用途为“实际 G00/门作用”。 | d9d2150594a9 / 4a328d991b83 |

判闭须由后继新增的 T 和 D 补正分别重开上述消费位置、固定合同和未改的 FIRST227。把首次实际留下的空行保作历史原证。以 C297 L538 bb5260a501f6 登记技术门、实证与 Owner 另授条件，以 C297 L540 befe43f226a0 登记 G00 预检要求。引用本批实际 G00 时应指向已发生的 227 作者 G00 时标与原件，涉及当前阶段和发表后停点时可重开 C297 L544 f03ff230418e。下一具名独审从新增的两个消费件逐笔核真实文字、用途、键、原行、摘要及原首时后裁定 R227-01 与 D00-227。新文档项独立于 U227-01 的技术证据门。

## 首次技术门与历批账

MyOS2:227:U227-01 于 2026-12-21T00:11:30.993+08:00 由 MYOS2-LEAD-002-CODEX-EXEC-87 首登。FIRST227 L1–3834 共 85384 字节，Blob 34bbd2345f90，SHA 8a17a3dbced3。实发 D227 L41 的 20 个根字段逐值等于首笔相应字段，L42 登记首次原件及原时。FIRST227 另保留当时实用行窗索引。A 与 B 冻结先于该首笔，D 签时在首笔之后。

U227-01 的 status 为 needs_evidence。作者签闭为 false，有界静态工作阻断为 false，实际执行推断阻断为 true。Owner 另授后须取得指定构建身份和实际位宽、枚举兼容类型、变参约定、活动的 pr_fmt/pr_info/pr_cont 与两个级别的展开。涉及实际请求时，须有同一有效表的非敏感 who、项数、原序 addr/size/type、逐请求格式实参和接收记录，由另一具名实例核回。固件图、控制台实际呈现和启动成功分别需要直接原证。

先前 193 个 I226 签行均与 AD226 对应物理行、C297 目录及 D227 单项实录相符。I226 L368–560 的 SHA 为 afdc4c48c5a5，末签 L685 e41921add542。其签词分布为维持已闭 114、本次签闭 1、维持技术待证 75、本批新增技术待证 1、本批新增开放文档 2。本席在下面另列本次逐项签词。

| 批次 | 作者冻结四数 | 具名审后四数 | 固定作者与签词来源 |
| --- | --- | --- | --- |
| 216 | 89/6/66/161 | 94/3/66/163 | D216.L3480 / AD216.L311-473 |
| 217 | 94/3/67/164 | 97/3/67/167 | D217.L25 / AD217.L300-466 |
| 218 | 97/3/68/168 | 100/3/68/171 | D218.L202 / AD218.L322-492 |
| 219 | 100/3/69/172 | 103/3/69/175 | D219.L201 / AD219.L254-428 |
| 220 | 103/3/70/176 | 106/3/70/179 | D220.L33 / AD220.L371-549 |
| 221 | 106/3/71/180 | 109/2/71/182 | D221.L37 / AD221.L373-554 |
| 222 | 109/2/72/183 | 111/1/72/184 | D222.L39 / AD222.L405-588 |
| 223 | 111/1/73/185 | 112/1/73/186 | D223.L39 / AD223.L407-592 |
| 224 | 112/1/74/187 | 113/1/74/188 | D224.L38 / AD224.L425-612 |
| 225 | 113/1/75/189 | 114/1/75/190 | D225.L32 / AD225.L469-658 |
| 226 | 114/1/76/191 | 115/2/76/193 | D226 L31–34、337，I226 L368–560 |
| 227 | 115/2/77/194 | 117/1/77/195 | D227 L31–36、380，本席逐项签词 |


| 历史图 | A 数据窗 | B 数据窗 | 各图实测四数 | 三样实测四数 |
| --- | --- | --- | --- | --- |
| original_223 | A223.L46-127 | B223.L57-146 | 72/32/40/32 | 27/12/15/12 |
| correction_224_of_223 | A224.L130-154 | B224.L154-172 | 72/32/40/32 | 27/12/15/12 |
| original_224 | A224.L48-129 | B224.L58-147 | 72/36/36/36 | 27/13/14/13 |
| original_225 | A225.L44-123 | B225.L44-133 | 72/30/42/30 | 27/11/16/11 |
| original_226 | A226.L153 | B226.L33 | 90/54/36/54 | 30/19/11/19 |

第 224 批对 223 的补正沿实发 A、B 各 16 个格回到原 72 格。226 的两图另从实际属性重算，三样 P02、P04、P05 再取 60 个历史样本格。R222 至 R225 的已闭笔分别在 AD223 L270–308、AD224 L312、AD225 L325、AD226 L270–308 有具名原证。

76 个历史技术门来自 53 份实发首次 D 文件，共核 908 个根字段及其保序值摘要、444 个签署字段。75 个较早的门另核 306 个角色定位、724 个显式布尔/零/空、106 个相邻见证。第 226 批门独立重开其 6 个冻结样本和三个布尔限制。原门缺独立首时时保留原文件签署定位。

| 技术门限定 ID | 首次原件与精确键 | 物理窗 / SHA | 根字段 | D227 技术登记行 / SHA |
| --- | --- | --- | --- | --- |
| CORE-KERNEL-PACKED-BCD-174::U174-01 | OD174 /evidence_boundaries/0 | OD174.L51-67 56456540ca82 | 10 | L238 98a5b8cc7d8e |
| CORE-KERNEL-PACKED-BCD-174::U174-02 | OD174 /evidence_boundaries/1 | OD174.L68-82 4777fd42503f | 10 | L239 f1ed638d5870 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | OD175 /evidence_boundaries/0 | OD175.L527-546 f9ae19f9c959 | 11 | L240 6d5fa076de81 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | OD175 /evidence_boundaries/1 | OD175.L547-562 c29f337548a2 | 10 | L241 12ed1d46532f |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01 | OD176 /evidence_boundaries/0 | OD176.L474-493 81d43d608ab2 | 10 | L242 465c0d5b32d0 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02 | OD176 /evidence_boundaries/1 | OD176.L494-508 3cbbccd83692 | 10 | L243 f68819a4fcd7 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-01 | OD177 /evidence_boundaries/0 | OD177.L841-875 1adf4dc58399 | 11 | L244 d2fd6d65f968 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-02 | OD177 /evidence_boundaries/1 | OD177.L876-898 9202cfcf5af9 | 11 | L245 c7db5636e277 |
| MyOS2:178:U178-01 | OD178 /evidence_boundaries/0 | OD178.L472-506 588cf47ee207 | 12 | L246 9eed32f20315 |
| MyOS2:178:U178-02 | OD178 /evidence_boundaries/1 | OD178.L507-540 a8b895ad6c59 | 12 | L247 bbcdea6f7e5c |
| MyOS2:178:U178-03 | OD178 /evidence_boundaries/2 | OD178.L541-569 8cabcfcb68b4 | 12 | L248 60e11fff88ab |
| MyOS2:178:U178-04 | OD178 /evidence_boundaries/3 | OD178.L570-602 8660d3953c3f | 12 | L249 bc09cf5a7219 |
| MyOS2:179:U179-01 | OD179 /current_evidence_boundaries/0 | OD179.L733-773 b693c5f7f138 | 11 | L250 563a30ecbe9a |
| MyOS2:179:U179-02 | OD179 /current_evidence_boundaries/1 | OD179.L774-814 731c3e534b2f | 11 | L251 640106e57b01 |
| MyOS2:180:U180-01 | OD180 /new_technical_items/0 | OD180.L507-545 697552d90a76 | 11 | L252 95e50002ce03 |
| MyOS2:180:U180-02 | OD180 /new_technical_items/1 | OD180.L546-568 26e503ca2de4 | 11 | L253 9498c26e922c |
| MyOS2:181:U181-01 | OD181 /new_technical_gaps/0 | OD181.L799-853 1ec50249dd4a | 12 | L254 556523df45c5 |
| MyOS2:181:U181-02 | OD181 /new_technical_gaps/1 | OD181.L854-904 589d566503fe | 11 | L255 6f52b4250f77 |
| MyOS2:182:U182-01 | OD182 /new_technical_gaps/0 | OD182.L777-793 2b2c5cde6d76 | 11 | L256 4802a2debcc2 |
| MyOS2:182:U182-02 | OD182 /new_technical_gaps/1 | OD182.L794-809 111b38787c92 | 11 | L257 1439d60715d6 |
| MyOS2:183:U183-01 | OD183 /new_technical_gaps/0 | OD183.L736-754 416366a97e86 | 11 | L258 0aab59d04a8c |
| MyOS2:183:U183-02 | OD183 /new_technical_gaps/1 | OD183.L755-770 f4db8f7a5d4a | 11 | L259 1c4f7d82ecba |
| MyOS2:184:U184-01 | OD184 /new_technical_gaps/0 | OD184.L1088-1098 f067e1e05d03 | 11 | L260 2f55f6d8bf13 |
| MyOS2:184:U184-02 | OD184 /new_technical_gaps/1 | OD184.L1099-1109 ecd7329838b4 | 11 | L261 b8477df4dfeb |
| MyOS2:184:U184-03 | OD184 /new_technical_gaps/2 | OD184.L1110-1120 7955c3a7a7f2 | 11 | L262 40504a7201ee |
| MyOS2:185:U185-01 | OD185 /new_technical_gaps/0 | OD185.L1869-1892 bcd81c7cf655 | 11 | L263 4ab5fb6961fa |
| MyOS2:185:U185-02 | OD185 /new_technical_gaps/1 | OD185.L1893-1908 3e5c74b88cf8 | 11 | L264 111695c90737 |
| MyOS2:186:U186-01 | OD186 /new_technical_gaps/0 | OD186.L3733-3748 559cc037ee23 | 11 | L265 f10f6f2fcbf1 |
| MyOS2:186:U186-02 | OD186 /new_technical_gaps/1 | OD186.L3749-3764 742018361e7a | 11 | L266 c7a5291feed9 |
| MyOS2:186:U186-03 | OD186 /new_technical_gaps/2 | OD186.L3765-3781 deff99067b86 | 11 | L267 1628c3ad7eb8 |
| MyOS2:187:U187-01 | OD187 /new_technical_gaps/0 | OD187.L908-923 171c4102cb71 | 11 | L268 3598c3480672 |
| MyOS2:187:U187-02 | OD187 /new_technical_gaps/1 | OD187.L924-939 7017848c1caf | 11 | L269 2735a7e2cd77 |
| MyOS2:188:U188-01 | OD188 /new_technical_gaps/0 | OD188.L930-940 61798bf7a2ff | 11 | L270 bbf09d9c585f |
| MyOS2:188:U188-02 | OD188 /new_technical_gaps/1 | OD188.L941-951 52a8c694e7f2 | 11 | L271 718666e99703 |
| MyOS2:189:U189-01 | OD189 /new_technical_gaps/0 | OD189.L2126-2160 7d91989865cc | 11 | L272 a7d04657272e |
| MyOS2:189:U189-02 | OD189 /new_technical_gaps/1 | OD189.L2161-2189 1bdccdb849c3 | 11 | L273 042e3a588b79 |
| MyOS2:190:U190-01 | OD190 /new_technical_gaps/0 | OD190.L913-928 cf4b5504dec9 | 11 | L274 ecfc1b5307fb |
| MyOS2:190:U190-02 | OD190 /new_technical_gaps/1 | OD190.L929-943 e1e5e305c849 | 11 | L275 653ec06f90a6 |
| MyOS2:191:U191-01 | OD191 /new_technical_gaps/0 | OD191.L1920-1936 b6d773508bb7 | 11 | L276 345e4b313ca5 |
| MyOS2:191:U191-02 | OD191 /new_technical_gaps/1 | OD191.L1937-1951 a0a4c1a9adc5 | 11 | L277 2ec6f7263da7 |
| MyOS2:192:U192-01 | OD192 /new_technical_gaps/0 | OD192.L3353-3399 61ecd11e0dca | 11 | L278 7dac3d3c8fb7 |
| MyOS2:192:U192-02 | OD192 /new_technical_gaps/1 | OD192.L3400-3434 e9505acc85e7 | 11 | L279 2dd82198b7ed |
| MyOS2:193:U193-01 | OD193 /new_technical_gaps/0 | OD193.L266 a9a5c78a2bc6 | 11 | L280 3aed7419da43 |
| MyOS2:194:U194-01 | OD194 /new_technical_gaps/0 | OD194.L315 68bcd3d05fbc | 11 | L281 3b3d2deabb76 |
| MyOS2:195:U195-01 | OD195 /new_technical_gaps/0 | OD195.L233 3ac724bd08d8 | 11 | L282 73d0d9337955 |
| MyOS2:196:U196-01 | OD196 /new_technical_gaps/0 | OD196.L175 93e9c6b2e554 | 11 | L283 bd10fd560f3b |
| MyOS2:197:U197-01 | OD197 /new_technical_gaps/0 | OD197.L252 44a31fb5f001 | 12 | L284 cc252b85ab04 |
| MyOS2:198:U198-01 | OD198 /new_technical_gaps/0 | OD198.L418 9850985475bc | 14 | L285 7635d58051cc |
| MyOS2:199:U199-01 | OD199 /new_technical_gaps/0 | OD199.L170 48c16976fc83 | 13 | L286 ee041268d8e5 |
| MyOS2:200:U200-01 | OD200 /new_technical_gaps/0 | OD200.L166 cbcc3514c58f | 9 | L287 ae792abeb066 |
| MyOS2:201:U201-01 | OD201 /new_technical_gaps/0 | OD201.L174 c6c452515dd3 | 10 | L288 757c1971c5c0 |
| MyOS2:202:U202-01 | OD202 /new_technical_gaps/0 | OD202.L148 871cf9a129ed | 9 | L289 216e21887c33 |
| MyOS2:203:U203-01 | OD203 /new_technical_gaps/0 | OD203.L152 e3c29607255d | 11 | L290 141309026f51 |
| MyOS2:204:U204-01 | OD204 /new_technical_gaps/0 | OD204.L158 84abf0e32ef0 | 12 | L291 747883c3e963 |
| MyOS2:205:U205-01 | OD205 /new_technical_gaps/0 | OD205.L167 e8652db29612 | 12 | L292 028dceb0c20d |
| MyOS2:206:U206-01 | OD206 /new_technical_gaps/0 | OD206.L683 7e915d0869d8 | 12 | L293 e496a60c8ce2 |
| MyOS2:207:U207-01 | OD207 /new_technical_gaps/0 | OD207.L1209-1328 8ed20b9ab9c6 | 10 | L294 596dab6ee3ab |
| MyOS2:208:U208-01 | OD208 /history_records/129 | OD208.L5841 dfd7258f4f33 | 10 | L295 5e98fab6e7bc |
| MyOS2:209:U209-01 | OD209 /new_technical_gaps/0 | OD209.L1210 3e8e152ad43e | 9 | L296 034d83dd8bf2 |
| MyOS2:210:U210-01 | OD210 /new_technical_gaps/0 | OD210.L187 dc942d988a7c | 10 | L297 ef282d8e0a71 |
| MyOS2:211:U211-01 | OD211 /new_technical_gap | OD211.L201 21e8c5561356 | 10 | L298 b0a98a4a9366 |
| MyOS2:212:U212-01 | OD212 /new_technical_gap | OD212.L505 619b032fd771 | 11 | L299 784187cb39f8 |
| MyOS2:213:U213-01 | OD213 /new_technical_gap | OD213.L1976 3bf4e4068767 | 10 | L300 7f9fdd61f09e |
| MyOS2:214:U214-01 | OD214 /new_technical_gap/gates | OD214.L3200 7c7ff8eb5892 | 10 | L301 b26ff0509d57 |
| MyOS2:215:U215-01 | D215 /new_technical_gap/gate | D215.L4917 694ff0864d25 | 10 | L302 c3d0003c8d9e |
| MyOS2:216:U216-01 | D216 /new_technical_gap | D216.L3735 f5251389869a | 11 | L303 4030c3d1dc03 |
| MyOS2:217:U217-01 | D217 /new_technical_gap | D217.L117 7bfa733e546e | 14 | L304 1d27886ed6e1 |
| MyOS2:218:U218-01 | D218 /new_technical_gap | D218.L461 4f0134a95f8c | 15 | L305 3d160bd31be0 |
| MyOS2:219:U219-01 | D219 /new_technical_gap | D219.L469 c4fbd28055fc | 15 | L306 e5d2d3b4de5b |
| MyOS2:220:U220-01 | D220 /new_technical_gap | D220.L118 1f37f2fb67bd | 15 | L307 040ee7e02f4d |
| MyOS2:221:U221-01 | D221 /new_technical_gap | D221.L302 f2f9f8742b97 | 20 | L308 b7afca2bad05 |
| MyOS2:222:U222-01 | D222 /new_technical_gap | D222.L367 83d85f2133a7 | 20 | L309 76b067143c99 |
| MyOS2:223:U223-01 | D223 /new_technical_gap | D223.L395 7aa15f6b03a5 | 22 | L310 1b257e87a081 |
| MyOS2:224:U224-01 | D224 /new_technical_gap | D224.L416 6e3d503a5491 | 22 | L311 33f140d1ec46 |
| MyOS2:225:U225-01 | D225 /new_technical_gap | D225.L40 f7ae2f8afa7d | 22 | L312 028d3fd36a36 |
| MyOS2:226:U226-01 | D226 /new_technical_gap | D226.L43 bc1f93b071ab | 22 | L313 ad92d1c9db26 |
| MyOS2:227:U227-01 | D227 /new_technical_gap，FIRST227 / | D227 L41 5a277a45ec9c | 20 | D227 L41–42 |

## 本席逐项具名签词

每行先列本席结论，再列 I226 原签词。历史行内外关系为 I226 / AD226，D227 为实发作者签词登记。四数顺序为文档已闭、文档开放、技术待证、总数。

| 限定 ID | 本席签词 | 前审原签词或来源 | I226 / AD226 | D227 行 | 本席所核原笔 |
| --- | --- | --- | --- | --- | --- |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-01 | 维持已闭 | 维持已闭 | 368 / 455 | 44 | I226 L368 六列原签 2a7ef139bf91 |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-02 | 维持已闭 | 维持已闭 | 369 / 456 | 45 | I226 L369 六列原签 e896cc7e825f |
| CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173::R173-01 | 维持已闭 | 维持已闭 | 370 / 457 | 46 | I226 L370 六列原签 7d9a3217c8ce |
| CORE-KERNEL-PACKED-BCD-174::R174-01 | 维持已闭 | 维持已闭 | 371 / 458 | 47 | I226 L371 六列原签 871e52c2a32a |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-01 | 维持已闭 | 维持已闭 | 372 / 459 | 48 | I226 L372 六列原签 85b1a8403bf0 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-02 | 维持已闭 | 维持已闭 | 373 / 460 | 49 | I226 L373 六列原签 e0d502e0624c |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-01 | 维持已闭 | 维持已闭 | 374 / 461 | 50 | I226 L374 六列原签 45e0a814835e |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-02 | 维持已闭 | 维持已闭 | 375 / 462 | 51 | I226 L375 六列原签 1827716d408e |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-01 | 维持已闭 | 维持已闭 | 376 / 463 | 52 | I226 L376 六列原签 d220e35d42c0 |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-02 | 维持已闭 | 维持已闭 | 377 / 464 | 53 | I226 L377 六列原签 f969974f2c46 |
| CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183::R183-01 | 维持已闭 | 维持已闭 | 378 / 465 | 54 | I226 L378 六列原签 754812079270 |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-01 | 维持已闭 | 维持已闭 | 379 / 466 | 55 | I226 L379 六列原签 220b15c8ff2f |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-02 | 维持已闭 | 维持已闭 | 380 / 467 | 56 | I226 L380 六列原签 b95d048fcc50 |
| CORE-KERNEL-ERRNO-NAME-LOOKUP-185::R185-01 | 维持已闭 | 维持已闭 | 381 / 468 | 57 | I226 L381 六列原签 38ee49c988bd |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-01 | 维持已闭 | 维持已闭 | 382 / 469 | 58 | I226 L382 六列原签 04ddebae44dd |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-02 | 维持已闭 | 维持已闭 | 383 / 470 | 59 | I226 L383 六列原签 c464140c42ba |
| CORE-KERNEL-FAT-ALIAS-CHECKSUM-187::R187-01 | 维持已闭 | 维持已闭 | 384 / 471 | 60 | I226 L384 六列原签 d466acf15518 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-01 | 维持已闭 | 维持已闭 | 385 / 472 | 61 | I226 L385 六列原签 b33d673fc1fe |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-02 | 维持已闭 | 维持已闭 | 386 / 473 | 62 | I226 L386 六列原签 7c840e39b722 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-03 | 维持已闭 | 维持已闭 | 387 / 474 | 63 | I226 L387 六列原签 ae119a2c28cf |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-01 | 维持已闭 | 维持已闭 | 388 / 475 | 64 | I226 L388 六列原签 6a596353c37a |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-02 | 维持已闭 | 维持已闭 | 389 / 476 | 65 | I226 L389 六列原签 a615f9f6b4dc |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-03 | 维持已闭 | 维持已闭 | 390 / 477 | 66 | I226 L390 六列原签 65f831b5dba4 |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-01 | 维持已闭 | 维持已闭 | 391 / 478 | 67 | I226 L391 六列原签 2d5098a03364 |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-02 | 维持已闭 | 维持已闭 | 392 / 479 | 68 | I226 L392 六列原签 daad19cc432e |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-01 | 维持已闭 | 维持已闭 | 393 / 480 | 69 | I226 L393 六列原签 50c769905d2e |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-02 | 维持已闭 | 维持已闭 | 394 / 481 | 70 | I226 L394 六列原签 d9ab7ab532eb |
| CORE-KERNEL-ATA-FLUSH-CAPABILITY-193::R193-01 | 维持已闭 | 维持已闭 | 395 / 482 | 71 | I226 L395 六列原签 8b6d5e80c789 |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-01 | 维持已闭 | 维持已闭 | 396 / 483 | 72 | I226 L396 六列原签 10e917f3d1e9 |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-02 | 维持已闭 | 维持已闭 | 397 / 484 | 73 | I226 L397 六列原签 2374c5e8d965 |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-01 | 维持已闭 | 维持已闭 | 398 / 485 | 74 | I226 L398 六列原签 b4eb9dd1b599 |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-02 | 维持已闭 | 维持已闭 | 399 / 486 | 75 | I226 L399 六列原签 df4392971d8a |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-01 | 维持已闭 | 维持已闭 | 400 / 487 | 76 | I226 L400 六列原签 d6e206e42239 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-02 | 维持已闭 | 维持已闭 | 401 / 488 | 77 | I226 L401 六列原签 5e1d4fc5bb68 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-03 | 维持已闭 | 维持已闭 | 402 / 489 | 78 | I226 L402 六列原签 9fa076331771 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-01 | 维持已闭 | 维持已闭 | 403 / 490 | 79 | I226 L403 六列原签 0ca36623dce9 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-02 | 维持已闭 | 维持已闭 | 404 / 491 | 80 | I226 L404 六列原签 8e06d88209ea |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-03 | 维持已闭 | 维持已闭 | 405 / 492 | 81 | I226 L405 六列原签 49419a12c9bd |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-04 | 维持已闭 | 维持已闭 | 406 / 493 | 82 | I226 L406 六列原签 9f0345772964 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-05 | 维持已闭 | 维持已闭 | 407 / 494 | 83 | I226 L407 六列原签 dc2af9102305 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-01 | 维持已闭 | 维持已闭 | 408 / 495 | 84 | I226 L408 六列原签 36efaaf5ebfb |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-02 | 维持已闭 | 维持已闭 | 409 / 496 | 85 | I226 L409 六列原签 32f3b6c269a2 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-03 | 维持已闭 | 维持已闭 | 410 / 497 | 86 | I226 L410 六列原签 cca121f16717 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-04 | 维持已闭 | 维持已闭 | 411 / 498 | 87 | I226 L411 六列原签 88a2dbea122d |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-01 | 维持已闭 | 维持已闭 | 412 / 499 | 88 | I226 L412 六列原签 911fb60c3d0f |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-02 | 维持已闭 | 维持已闭 | 413 / 500 | 89 | I226 L413 六列原签 c4003e6fb774 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-03 | 维持已闭 | 维持已闭 | 414 / 501 | 90 | I226 L414 六列原签 622b60228667 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-04 | 维持已闭 | 维持已闭 | 415 / 502 | 91 | I226 L415 六列原签 225d5cbbe948 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-05 | 维持已闭 | 维持已闭 | 416 / 503 | 92 | I226 L416 六列原签 c7e912e0ee35 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-01 | 维持已闭 | 维持已闭 | 417 / 504 | 93 | I226 L417 六列原签 419b9b1da563 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-02 | 维持已闭 | 维持已闭 | 418 / 505 | 94 | I226 L418 六列原签 cd18e6f2eec3 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-03 | 维持已闭 | 维持已闭 | 419 / 506 | 95 | I226 L419 六列原签 9776b5604146 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-04 | 维持已闭 | 维持已闭 | 420 / 507 | 96 | I226 L420 六列原签 8c1f0a32e7b2 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-01 | 维持已闭 | 维持已闭 | 421 / 508 | 97 | I226 L421 六列原签 505328c53cad |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-02 | 维持已闭 | 维持已闭 | 422 / 509 | 98 | I226 L422 六列原签 72c4f6af497d |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-03 | 维持已闭 | 维持已闭 | 423 / 510 | 99 | I226 L423 六列原签 dd650f12732f |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-04 | 维持已闭 | 维持已闭 | 424 / 511 | 100 | I226 L424 六列原签 143902c15ec5 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-05 | 维持已闭 | 维持已闭 | 425 / 512 | 101 | I226 L425 六列原签 663dba57a2e4 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-01 | 维持已闭 | 维持已闭 | 426 / 513 | 102 | I226 L426 六列原签 27f8e1db12d3 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-02 | 维持已闭 | 维持已闭 | 427 / 514 | 103 | I226 L427 六列原签 758e326d631f |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-03 | 维持已闭 | 维持已闭 | 428 / 515 | 104 | I226 L428 六列原签 92ffc18cecae |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-01 | 维持已闭 | 维持已闭 | 429 / 516 | 105 | I226 L429 六列原签 25905c9946af |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-02 | 维持已闭 | 维持已闭 | 430 / 517 | 106 | I226 L430 六列原签 177671997faf |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-03 | 维持已闭 | 维持已闭 | 431 / 518 | 107 | I226 L431 六列原签 15cead51be5e |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-04 | 维持已闭 | 维持已闭 | 432 / 519 | 108 | I226 L432 六列原签 5a7606e57b72 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-05 | 维持已闭 | 维持已闭 | 433 / 520 | 109 | I226 L433 六列原签 ef55b1e2d861 |
| CORE-KERNEL-CPU-CAPABILITY-WORDS-204::R204-01 | 维持已闭 | 维持已闭 | 434 / 521 | 110 | I226 L434 六列原签 dd78019e9a0e |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-01 | 维持已闭 | 维持已闭 | 435 / 522 | 111 | I226 L435 六列原签 96101319aee3 |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-02 | 维持已闭 | 维持已闭 | 436 / 523 | 112 | I226 L436 六列原签 029d60051c6f |
| CORE-KERNEL-PACKED-BCD-174::U174-01 | 维持技术待证 | 维持技术待证 | 437 / 524 | 113 | I226 L437 六列原签 359b19939ade，OD174.L51-67 56456540ca82 |
| CORE-KERNEL-PACKED-BCD-174::U174-02 | 维持技术待证 | 维持技术待证 | 438 / 525 | 114 | I226 L438 六列原签 683887bbdbae，OD174.L68-82 4777fd42503f |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | 维持技术待证 | 维持技术待证 | 439 / 526 | 115 | I226 L439 六列原签 c7220f1973de，OD175.L527-546 f9ae19f9c959 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | 维持技术待证 | 维持技术待证 | 440 / 527 | 116 | I226 L440 六列原签 ad2ab39c664b，OD175.L547-562 c29f337548a2 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01 | 维持技术待证 | 维持技术待证 | 441 / 528 | 117 | I226 L441 六列原签 c121f5d164c8，OD176.L474-493 81d43d608ab2 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02 | 维持技术待证 | 维持技术待证 | 442 / 529 | 118 | I226 L442 六列原签 6c1ab9b716c7，OD176.L494-508 3cbbccd83692 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-01 | 维持技术待证 | 维持技术待证 | 443 / 530 | 119 | I226 L443 六列原签 40acd93a1900，OD177.L841-875 1adf4dc58399 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-02 | 维持技术待证 | 维持技术待证 | 444 / 531 | 120 | I226 L444 六列原签 4e6a840b76a5，OD177.L876-898 9202cfcf5af9 |
| MyOS2:178:U178-01 | 维持技术待证 | 维持技术待证 | 445 / 532 | 121 | I226 L445 六列原签 66146e09bfce，OD178.L472-506 588cf47ee207 |
| MyOS2:178:U178-02 | 维持技术待证 | 维持技术待证 | 446 / 533 | 122 | I226 L446 六列原签 ad0c38844b01，OD178.L507-540 a8b895ad6c59 |
| MyOS2:178:U178-03 | 维持技术待证 | 维持技术待证 | 447 / 534 | 123 | I226 L447 六列原签 e9f2abd2416b，OD178.L541-569 8cabcfcb68b4 |
| MyOS2:178:U178-04 | 维持技术待证 | 维持技术待证 | 448 / 535 | 124 | I226 L448 六列原签 b589ab488a90，OD178.L570-602 8660d3953c3f |
| MyOS2:179:U179-01 | 维持技术待证 | 维持技术待证 | 449 / 536 | 125 | I226 L449 六列原签 abdb28084fba，OD179.L733-773 b693c5f7f138 |
| MyOS2:179:U179-02 | 维持技术待证 | 维持技术待证 | 450 / 537 | 126 | I226 L450 六列原签 0cc598c01621，OD179.L774-814 731c3e534b2f |
| MyOS2:180:U180-01 | 维持技术待证 | 维持技术待证 | 451 / 538 | 127 | I226 L451 六列原签 3133fec74338，OD180.L507-545 697552d90a76 |
| MyOS2:180:U180-02 | 维持技术待证 | 维持技术待证 | 452 / 539 | 128 | I226 L452 六列原签 1e5ac38e7ab7，OD180.L546-568 26e503ca2de4 |
| MyOS2:181:U181-01 | 维持技术待证 | 维持技术待证 | 453 / 540 | 129 | I226 L453 六列原签 fc4071036f40，OD181.L799-853 1ec50249dd4a |
| MyOS2:181:U181-02 | 维持技术待证 | 维持技术待证 | 454 / 541 | 130 | I226 L454 六列原签 a8fb768d2d54，OD181.L854-904 589d566503fe |
| MyOS2:182:U182-01 | 维持技术待证 | 维持技术待证 | 455 / 542 | 131 | I226 L455 六列原签 3837a20a6915，OD182.L777-793 2b2c5cde6d76 |
| MyOS2:182:U182-02 | 维持技术待证 | 维持技术待证 | 456 / 543 | 132 | I226 L456 六列原签 be5870827e04，OD182.L794-809 111b38787c92 |
| MyOS2:183:U183-01 | 维持技术待证 | 维持技术待证 | 457 / 544 | 133 | I226 L457 六列原签 3f01bbfacc8d，OD183.L736-754 416366a97e86 |
| MyOS2:183:U183-02 | 维持技术待证 | 维持技术待证 | 458 / 545 | 134 | I226 L458 六列原签 e30ed9816ad0，OD183.L755-770 f4db8f7a5d4a |
| MyOS2:184:U184-01 | 维持技术待证 | 维持技术待证 | 459 / 546 | 135 | I226 L459 六列原签 6f239d95a7c6，OD184.L1088-1098 f067e1e05d03 |
| MyOS2:184:U184-02 | 维持技术待证 | 维持技术待证 | 460 / 547 | 136 | I226 L460 六列原签 c60c1a7e7f35，OD184.L1099-1109 ecd7329838b4 |
| MyOS2:184:U184-03 | 维持技术待证 | 维持技术待证 | 461 / 548 | 137 | I226 L461 六列原签 6495d1c7c5c8，OD184.L1110-1120 7955c3a7a7f2 |
| MyOS2:185:U185-01 | 维持技术待证 | 维持技术待证 | 462 / 549 | 138 | I226 L462 六列原签 3e721bf4d97c，OD185.L1869-1892 bcd81c7cf655 |
| MyOS2:185:U185-02 | 维持技术待证 | 维持技术待证 | 463 / 550 | 139 | I226 L463 六列原签 070ff0ed5897，OD185.L1893-1908 3e5c74b88cf8 |
| MyOS2:186:U186-01 | 维持技术待证 | 维持技术待证 | 464 / 551 | 140 | I226 L464 六列原签 1e1352c4a0fe，OD186.L3733-3748 559cc037ee23 |
| MyOS2:186:U186-02 | 维持技术待证 | 维持技术待证 | 465 / 552 | 141 | I226 L465 六列原签 f777259e36b4，OD186.L3749-3764 742018361e7a |
| MyOS2:186:U186-03 | 维持技术待证 | 维持技术待证 | 466 / 553 | 142 | I226 L466 六列原签 57aac8c9ebc4，OD186.L3765-3781 deff99067b86 |
| MyOS2:187:U187-01 | 维持技术待证 | 维持技术待证 | 467 / 554 | 143 | I226 L467 六列原签 e99a8a471f3f，OD187.L908-923 171c4102cb71 |
| MyOS2:187:U187-02 | 维持技术待证 | 维持技术待证 | 468 / 555 | 144 | I226 L468 六列原签 8296dba5343a，OD187.L924-939 7017848c1caf |
| MyOS2:188:U188-01 | 维持技术待证 | 维持技术待证 | 469 / 556 | 145 | I226 L469 六列原签 18494559923a，OD188.L930-940 61798bf7a2ff |
| MyOS2:188:U188-02 | 维持技术待证 | 维持技术待证 | 470 / 557 | 146 | I226 L470 六列原签 460b29b1c459，OD188.L941-951 52a8c694e7f2 |
| MyOS2:189:U189-01 | 维持技术待证 | 维持技术待证 | 471 / 558 | 147 | I226 L471 六列原签 88a5866345aa，OD189.L2126-2160 7d91989865cc |
| MyOS2:189:U189-02 | 维持技术待证 | 维持技术待证 | 472 / 559 | 148 | I226 L472 六列原签 49585ce3c0ed，OD189.L2161-2189 1bdccdb849c3 |
| MyOS2:190:U190-01 | 维持技术待证 | 维持技术待证 | 473 / 560 | 149 | I226 L473 六列原签 71600c3bd0c5，OD190.L913-928 cf4b5504dec9 |
| MyOS2:190:U190-02 | 维持技术待证 | 维持技术待证 | 474 / 561 | 150 | I226 L474 六列原签 33abc2630ab7，OD190.L929-943 e1e5e305c849 |
| MyOS2:191:U191-01 | 维持技术待证 | 维持技术待证 | 475 / 562 | 151 | I226 L475 六列原签 74b2b74aad50，OD191.L1920-1936 b6d773508bb7 |
| MyOS2:191:U191-02 | 维持技术待证 | 维持技术待证 | 476 / 563 | 152 | I226 L476 六列原签 d1df1ee589c6，OD191.L1937-1951 a0a4c1a9adc5 |
| MyOS2:192:U192-01 | 维持技术待证 | 维持技术待证 | 477 / 564 | 153 | I226 L477 六列原签 47ed4a936290，OD192.L3353-3399 61ecd11e0dca |
| MyOS2:192:U192-02 | 维持技术待证 | 维持技术待证 | 478 / 565 | 154 | I226 L478 六列原签 1fd2e75fc301，OD192.L3400-3434 e9505acc85e7 |
| MyOS2:193:U193-01 | 维持技术待证 | 维持技术待证 | 479 / 566 | 155 | I226 L479 六列原签 1177e0b4c296，OD193.L266 a9a5c78a2bc6 |
| MyOS2:194:U194-01 | 维持技术待证 | 维持技术待证 | 480 / 567 | 156 | I226 L480 六列原签 ffb608b19a4d，OD194.L315 68bcd3d05fbc |
| MyOS2:195:U195-01 | 维持技术待证 | 维持技术待证 | 481 / 568 | 157 | I226 L481 六列原签 cbb9981a7d01，OD195.L233 3ac724bd08d8 |
| MyOS2:196:U196-01 | 维持技术待证 | 维持技术待证 | 482 / 569 | 158 | I226 L482 六列原签 5f25211c8204，OD196.L175 93e9c6b2e554 |
| MyOS2:197:U197-01 | 维持技术待证 | 维持技术待证 | 483 / 570 | 159 | I226 L483 六列原签 05d6d07b93e0，OD197.L252 44a31fb5f001 |
| MyOS2:198:U198-01 | 维持技术待证 | 维持技术待证 | 484 / 571 | 160 | I226 L484 六列原签 aeee7ca2d1d4，OD198.L418 9850985475bc |
| MyOS2:199:U199-01 | 维持技术待证 | 维持技术待证 | 485 / 572 | 161 | I226 L485 六列原签 60a740ef4614，OD199.L170 48c16976fc83 |
| MyOS2:200:U200-01 | 维持技术待证 | 维持技术待证 | 486 / 573 | 162 | I226 L486 六列原签 ca9b7df569f9，OD200.L166 cbcc3514c58f |
| MyOS2:201:U201-01 | 维持技术待证 | 维持技术待证 | 487 / 574 | 163 | I226 L487 六列原签 0e2374d09935，OD201.L174 c6c452515dd3 |
| MyOS2:202:U202-01 | 维持技术待证 | 维持技术待证 | 488 / 575 | 164 | I226 L488 六列原签 47756a48019d，OD202.L148 871cf9a129ed |
| MyOS2:203:U203-01 | 维持技术待证 | 维持技术待证 | 489 / 576 | 165 | I226 L489 六列原签 eef2d8b40498，OD203.L152 e3c29607255d |
| MyOS2:204:U204-01 | 维持技术待证 | 维持技术待证 | 490 / 577 | 166 | I226 L490 六列原签 3b7d2e1de297，OD204.L158 84abf0e32ef0 |
| MyOS2:205:U205-01 | 维持技术待证 | 维持技术待证 | 491 / 578 | 167 | I226 L491 六列原签 5fa8a4cf2c39，OD205.L167 e8652db29612 |
| MyOS2:206:U206-01 | 维持技术待证 | 维持技术待证 | 492 / 579 | 168 | I226 L492 六列原签 e83bac72e167，OD206.L683 7e915d0869d8 |
| MyOS2:207:U207-01 | 维持技术待证 | 维持技术待证 | 493 / 580 | 169 | I226 L493 六列原签 bc154ff5e7b3，OD207.L1209-1328 8ed20b9ab9c6 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-01 | 维持已闭 | 维持已闭 | 494 / 581 | 170 | I226 L494 六列原签 3040fc33501b |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-02 | 维持已闭 | 维持已闭 | 495 / 582 | 171 | I226 L495 六列原签 e4f27a13b39d |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-03 | 维持已闭 | 维持已闭 | 496 / 583 | 172 | I226 L496 六列原签 4c5f95d4353a |
| MyOS2:208:U208-01 | 维持技术待证 | 维持技术待证 | 497 / 584 | 173 | I226 L497 六列原签 76a7e055f1e9，OD208.L5841 dfd7258f4f33 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-01 | 维持已闭 | 维持已闭 | 498 / 585 | 174 | I226 L498 六列原签 b061a66c9510 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-02 | 维持已闭 | 维持已闭 | 499 / 586 | 175 | I226 L499 六列原签 76bab1ee7228 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-03 | 维持已闭 | 维持已闭 | 500 / 587 | 176 | I226 L500 六列原签 82587a556ccd |
| MyOS2:209:U209-01 | 维持技术待证 | 维持技术待证 | 501 / 588 | 177 | I226 L501 六列原签 3424c659a13a，OD209.L1210 3e8e152ad43e |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-01 | 维持已闭 | 维持已闭 | 502 / 589 | 178 | I226 L502 六列原签 7116b74fbfbb |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-02 | 维持已闭 | 维持已闭 | 503 / 590 | 179 | I226 L503 六列原签 483ad874d03c |
| MyOS2:210:U210-01 | 维持技术待证 | 维持技术待证 | 504 / 591 | 180 | I226 L504 六列原签 e0f674557834，OD210.L187 dc942d988a7c |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-01 | 维持已闭 | 维持已闭 | 505 / 592 | 181 | I226 L505 六列原签 ed5478c59a4d |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-02 | 维持已闭 | 维持已闭 | 506 / 593 | 182 | I226 L506 六列原签 53846cb963a2 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-03 | 维持已闭 | 维持已闭 | 507 / 594 | 183 | I226 L507 六列原签 e251f070abd8 |
| MyOS2:211:U211-01 | 维持技术待证 | 维持技术待证 | 508 / 595 | 184 | I226 L508 六列原签 85414caa3a01，OD211.L201 21e8c5561356 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-01 | 维持已闭 | 维持已闭 | 509 / 596 | 185 | I226 L509 六列原签 fe85f1d86873 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-02 | 维持已闭 | 维持已闭 | 510 / 597 | 186 | I226 L510 六列原签 d4f608a50a93 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-03 | 维持已闭 | 维持已闭 | 511 / 598 | 187 | I226 L511 六列原签 edef5d6cf496 |
| MyOS2:212:U212-01 | 维持技术待证 | 维持技术待证 | 512 / 599 | 188 | I226 L512 六列原签 4db89c94efe3，OD212.L505 619b032fd771 |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-01 | 维持已闭 | 维持已闭 | 513 / 600 | 189 | I226 L513 六列原签 e58b13c26af1 |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-02 | 维持已闭 | 维持已闭 | 514 / 601 | 190 | I226 L514 六列原签 a28e452b55af |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-03 | 维持已闭 | 维持已闭 | 515 / 602 | 191 | I226 L515 六列原签 2b692ec1fc4b |
| MyOS2:213:U213-01 | 维持技术待证 | 维持技术待证 | 516 / 603 | 192 | I226 L516 六列原签 f8fc5eb282a6，OD213.L1976 3bf4e4068767 |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-01 | 维持已闭 | 维持已闭 | 517 / 604 | 193 | I226 L517 六列原签 ed8f68cf34c1 |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-02 | 维持已闭 | 维持已闭 | 518 / 605 | 194 | I226 L518 六列原签 fc1c5f74ad19 |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-03 | 维持已闭 | 维持已闭 | 519 / 606 | 195 | I226 L519 六列原签 e339c8b703fd |
| MyOS2:214:U214-01 | 维持技术待证 | 维持技术待证 | 520 / 607 | 196 | I226 L520 六列原签 974036b923ed，OD214.L3200 7c7ff8eb5892 |
| CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-01 | 维持已闭 | 维持已闭 | 521 / 608 | 197 | I226 L521 六列原签 3c0053f4df07 |
| CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-02 | 维持已闭 | 维持已闭 | 522 / 609 | 198 | I226 L522 六列原签 c92078ff6624 |
| MyOS2:215:U215-01 | 维持技术待证 | 维持技术待证 | 523 / 610 | 199 | I226 L523 六列原签 63a1e4862f17，D215.L4917 694ff0864d25 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-01 | 维持已闭 | 维持已闭 | 524 / 611 | 200 | I226 L524 六列原签 65af301941c7 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-02 | 维持已闭 | 维持已闭 | 525 / 612 | 201 | I226 L525 六列原签 4a028e89c984 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-03 | 维持已闭 | 维持已闭 | 526 / 613 | 202 | I226 L526 六列原签 28871d2dea76 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-04 | 维持已闭 | 维持已闭 | 527 / 614 | 203 | I226 L527 六列原签 bd16c63cf93c |
| MyOS2:216:U216-01 | 维持技术待证 | 维持技术待证 | 528 / 615 | 204 | I226 L528 六列原签 93abafe08025，D216.L3735 f5251389869a |
| CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-01 | 维持已闭 | 维持已闭 | 529 / 616 | 205 | I226 L529 六列原签 dd6df1abf9b6 |
| CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-02 | 维持已闭 | 维持已闭 | 530 / 617 | 206 | I226 L530 六列原签 0d013ed126f2 |
| MyOS2:217:U217-01 | 维持技术待证 | 维持技术待证 | 531 / 618 | 207 | I226 L531 六列原签 50d9f67f38ef，D217.L117 7bfa733e546e |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-01 | 维持已闭 | 维持已闭 | 532 / 619 | 208 | I226 L532 六列原签 087023cba558 |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-02 | 维持已闭 | 维持已闭 | 533 / 620 | 209 | I226 L533 六列原签 9418577f0941 |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-03 | 维持已闭 | 维持已闭 | 534 / 621 | 210 | I226 L534 六列原签 6e587de99386 |
| MyOS2:218:U218-01 | 维持技术待证 | 维持技术待证 | 535 / 622 | 211 | I226 L535 六列原签 a9b75c9bb68a，D218.L461 4f0134a95f8c |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-01 | 维持已闭 | 维持已闭 | 536 / 623 | 212 | I226 L536 六列原签 752fb0ca5e4a |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-02 | 维持已闭 | 维持已闭 | 537 / 624 | 213 | I226 L537 六列原签 ce76bf83074d |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-03 | 维持已闭 | 维持已闭 | 538 / 625 | 214 | I226 L538 六列原签 47f2387f1e4e |
| MyOS2:219:U219-01 | 维持技术待证 | 维持技术待证 | 539 / 626 | 215 | I226 L539 六列原签 d5dc3e73f120，D219.L469 c4fbd28055fc |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-01 | 维持已闭 | 维持已闭 | 540 / 627 | 216 | I226 L540 六列原签 0a6d81190dfe |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-02 | 维持已闭 | 维持已闭 | 541 / 628 | 217 | I226 L541 六列原签 50fb2276a12b |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-03 | 维持已闭 | 维持已闭 | 542 / 629 | 218 | I226 L542 六列原签 0011da878cae |
| MyOS2:220:U220-01 | 维持技术待证 | 维持技术待证 | 543 / 630 | 219 | I226 L543 六列原签 514a355878dd，D220.L118 1f37f2fb67bd |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-01 | 维持已闭 | 维持已闭 | 544 / 631 | 220 | I226 L544 六列原签 e614630185aa |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-02 | 维持已闭 | 维持已闭 | 545 / 632 | 221 | I226 L545 六列原签 731429a4592e |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-03 | 维持已闭 | 维持已闭 | 546 / 633 | 222 | I226 L546 六列原签 669116b0a933 |
| MyOS2:221:U221-01 | 维持技术待证 | 维持技术待证 | 547 / 634 | 223 | I226 L547 六列原签 a79ef6081ea8，D221.L302 f2f9f8742b97 |
| CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221::R221-01 | 维持已闭 | 维持已闭 | 548 / 635 | 224 | I226 L548 六列原签 05f7c6efceb6 |
| CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221::R221-02 | 维持已闭 | 维持已闭 | 549 / 636 | 225 | I226 L549 六列原签 c7908ef5a827 |
| MyOS2:222:U222-01 | 维持技术待证 | 维持技术待证 | 550 / 637 | 226 | I226 L550 六列原签 bb5c490b6c67，D222.L367 83d85f2133a7 |
| CORE-KERNEL-PCI-FUNCTION-COORDINATES-222::R222-01 | 维持已闭 | 维持已闭 | 551 / 638 | 227 | I226 L551 六列原签 90802e770c5a |
| MyOS2:223:U223-01 | 维持技术待证 | 维持技术待证 | 552 / 639 | 228 | I226 L552 六列原签 6101871d5c75，D223.L395 7aa15f6b03a5 |
| CORE-KERNEL-PENDING-SIGNAL-SELECTION-223::R223-01 | 维持已闭 | 维持已闭 | 553 / 640 | 229 | I226 L553 六列原签 708230e53cb1 |
| MyOS2:224:U224-01 | 维持技术待证 | 维持技术待证 | 554 / 641 | 230 | I226 L554 六列原签 66c6fbb13f5b，D224.L416 6e3d503a5491 |
| CORE-KERNEL-FAT-FIRST-CLUSTER-FIELDS-224::R224-01 | 维持已闭 | 维持已闭 | 555 / 642 | 231 | I226 L555 六列原签 c4ac6c5915a5 |
| MyOS2:225:U225-01 | 维持技术待证 | 维持技术待证 | 556 / 643 | 232 | I226 L556 六列原签 47eede5c1d3d，D225.L40 f7ae2f8afa7d |
| CORE-KERNEL-SIGNAL-MASK-WORD-EDITS-225::R225-01 | 维持已闭 | 本次签闭 | 557 / 644 | 233 | I226 L557 六列原签 b28ac1c5bc4e |
| MyOS2:226:U226-01 | 维持技术待证 | 本批新增技术待证 | 558 / 645 | 234 | I226 L558 六列原签 1dd4551ebdfa，D226.L43 bc1f93b071ab |
| CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226::R226-01 | 本次签闭 | 本批新增开放文档 | 559 / 646 | 235 | I226 L559 六列原签 69e790e8f684，M227 L37、68、70 与 T227 L34、88、92–95 分别复切 FIRST226 和 D226 L43 |
| CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226::R226-02 | 本次签闭 | 本批新增开放文档 | 560 / 647 | 236 | I226 L560 六列原签 3d0ae9fdd067，D227 L39、366 的两条新键独立解引用到 D225 L377 七键对象与签时 |
| MyOS2:227:U227-01 | 本批新增技术待证 | 本批作者首登 | — | 41 | FIRST227 8a17a3dbced3，D227 L41–42。指定构建和同一有效表的请求与接收原证待取 |
| CORE-KERNEL-E820-MAP-LABELS-227::R227-01 | 本批新增开放文档 | 本席首登 | — | 本审 | T227 L28–29、D227 L27、41–42 与 FIRST227 L55、3743–3760 实消费 C297 L545 空行 |

本席维持已闭 115 项、本次签闭 2 项、维持技术待证 76 项、本批新增技术待证 1 项、本批新增开放文档 1 项。D00-226 已闭，D00-227 开放。

## 原件位置、实读与用量

本席逐件核实各自版本字典和实际行窗的字节、LF、CR、TAB、Blob、SHA 及用途。六件共 139 个去重来源代号，实切 2451 个按件登记的窗口。重复使用的同一物理窗在各消费件分别核验。下表给出本席用于复开的固定来源。

| 代号 | 固定版本 / 原件身份 | 原 ref 或版本定位 | 物理行 | Blob / SHA | 仓库相对文件或本机逻辑原名 |
| --- | --- | --- | --- | --- | --- |
| D | 4e2486c25b41 | refs/remotes/origin/claude/dazzling-cori-q0dnyt | 381 | aea4ec745128 / c9e509f884dc | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/4e2486c25b41/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/deferred-findings.yaml) |
| FIRST227 | 第 227 批作者独立原笔 | 第 227 批作者独立原笔 | 3834 | 34bbd2345f90 / 8a17a3dbced3 | U227-first-record.json |
| G00 | 第 227 批首次预检原笔 | 第 227 批首次预检原笔 | 270 | 22094848d963 / 9d3d52b2525a | 第 227 批作者 G00/verified.json |
| C297 | f136ed264db4 | refs/remotes/origin/agent/MYOS2-LEAD-002 | 590 | 7c7f822c39db / 522a15ae87c9 | [agent-workspace/lead/MYOS2-LEAD-002/297-kernel-e820-map-labels-contract.md](https://github.com/08822407d/MyOS2/blob/f136ed264db4/agent-workspace/lead/MYOS2-LEAD-002/297-kernel-e820-map-labels-contract.md) |
| FIRSTG00_STATE | 实派绑定 | 实派绑定 | 17 | fe80d564d2a3 / 74e11cf006cc | 第 227 批实派 author.json |
| OWNER | X17 原生 Owner 轮 | X17 原生 Owner 轮 | 54 | b727cfe64f9c / 7dbd69b39837 | 第 226–230 窗 Owner 授权绑定 |
| READ | 第 227 批个人实读原笔 | 第 227 批个人实读原笔 | 699 | 2334da0a2de1 / 15bbda3abb01 | 第 227 批作者 read-ledger.json |
| AD226 | f136ed264db4 | refs/remotes/origin/agent/MYOS2-LEAD-002 | 772 | c1926bb0d6ab / eadfdf86a37e | [agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226-review.md](https://github.com/08822407d/MyOS2/blob/f136ed264db4/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226-review.md) |
| K226 | f136ed264db4 | refs/remotes/origin/agent/MYOS2-LEAD-002 | 181 | 8f2127e1efd7 / 25cbec630fe1 | [agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-20-workqueue-idle-threshold226-reviewed-e820-map-labels227.md](https://github.com/08822407d/MyOS2/blob/f136ed264db4/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-20-workqueue-idle-threshold226-reviewed-e820-map-labels227.md) |
| CONV | 265f8a5a04cd | refs/remotes/origin/master | 63 | ca21465d1319 / 78cf52c177ed | [agent-workspace/conventions.md](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/agent-workspace/conventions.md) |
| FLAGS | a039d9803ade | refs/remotes/origin/time | 85 | 6019436417ad / 67d64e8ae02f | [mykernel/scripts/options_flags.cmake](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake) |
| DIRECT_FLAGS | 265f8a5a04cd | refs/remotes/origin/master | 85 | 6019436417ad / 67d64e8ae02f | [mykernel/scripts/options_flags.cmake](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/scripts/options_flags.cmake) |
| HIST_FLAGS | e8e60cd19540 | source-master 固定历史 HEAD | 79 | 69f129d529fe / fb42dce04a4a | [mykernel/scripts/options_flags.cmake](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/scripts/options_flags.cmake) |
| PANIC | a039d9803ade | refs/remotes/origin/time | 214 | 2e9d5b195559 / 08104a5fa836 | [mykernel/debug/panic.c](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/debug/panic.c) |
| DIRECT_PANIC | 265f8a5a04cd | refs/remotes/origin/master | 214 | 2e9d5b195559 / 08104a5fa836 | [mykernel/debug/panic.c](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/debug/panic.c) |
| HIST_PANIC | e8e60cd19540 | source-master 固定历史 HEAD | 214 | a66882bf491d / 45f2862ffa29 | [mykernel/debug/panic.c](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/debug/panic.c) |
| M226 | 24f58445072b | refs/remotes/origin/claude/dazzling-cori-q0dnyt | 141 | e81fcf6a6104 / df7324c082ff | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/MANIFEST.md](https://github.com/08822407d/MyOS2/blob/24f58445072b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/MANIFEST.md) |
| E226 | 24f58445072b | refs/remotes/origin/claude/dazzling-cori-q0dnyt | 331 | d0056e16f20f / 2f5d6a474499 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/evidence.md](https://github.com/08822407d/MyOS2/blob/24f58445072b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/evidence.md) |
| FIRST226 | 第 226 批作者独立原笔 | 第 226 批作者独立原笔 | 2191 | 0b2f0e2d837e / f87e69af1a46 | U226-first-record.json |
| D226 | 24f58445072b | refs/remotes/origin/claude/dazzling-cori-q0dnyt | 338 | bd9fe22ce6c9 / 49286b5fe879 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/24f58445072b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/deferred-findings.yaml) |
| A | 4e2486c25b41 | refs/remotes/origin/claude/dazzling-cori-q0dnyt | 188 | e68da1ed93f2 / a62995a3141f | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/facts-and-boundaries.yaml](https://github.com/08822407d/MyOS2/blob/4e2486c25b41/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/facts-and-boundaries.yaml) |
| B | 4e2486c25b41 | refs/remotes/origin/claude/dazzling-cori-q0dnyt | 187 | c366129cf989 / 92b930a12679 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/kernel-e820-map-labels-paths.dot](https://github.com/08822407d/MyOS2/blob/4e2486c25b41/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/kernel-e820-map-labels-paths.dot) |
| T | 4e2486c25b41 | refs/remotes/origin/claude/dazzling-cori-q0dnyt | 99 | c354fa8c70ed / fa265d9dbdde | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/kernel-e820-map-labels.md](https://github.com/08822407d/MyOS2/blob/4e2486c25b41/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/kernel-e820-map-labels.md) |
| E | 4e2486c25b41 | refs/remotes/origin/claude/dazzling-cori-q0dnyt | 266 | 8c4fbd2b27e2 / a14a42075c65 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/evidence.md](https://github.com/08822407d/MyOS2/blob/4e2486c25b41/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/evidence.md) |
| C80 | 189fa8eb9d48 | refs/remotes/origin/agent/MYOS2-LEAD-002 | 141 | 6183a2ef0fb6 / e2de616e7ccf | [agent-workspace/lead/MYOS2-LEAD-002/115-user-boot-memory-map-contract.md](https://github.com/08822407d/MyOS2/blob/189fa8eb9d48/agent-workspace/lead/MYOS2-LEAD-002/115-user-boot-memory-map-contract.md) |
| E80 | 24f58445072b | refs/remotes/origin/claude/dazzling-cori-q0dnyt | 895 | dbb7b9b0aef9 / 7421e77353f0 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-boot-memory-map-80/evidence.md](https://github.com/08822407d/MyOS2/blob/24f58445072b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-boot-memory-map-80/evidence.md) |
| B80 | 24f58445072b | refs/remotes/origin/claude/dazzling-cori-q0dnyt | 188 | c7566bfd8778 / 16a6470c39d0 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-boot-memory-map-80/boot-memory-map-paths.dot](https://github.com/08822407d/MyOS2/blob/24f58445072b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-boot-memory-map-80/boot-memory-map-paths.dot) |
| MAP | a039d9803ade | refs/remotes/origin/time | 193 | 542e14bc2172 / c2aa12a2d43e | [mykernel/arch/x86_64/mm/early/e820.c](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/mm/early/e820.c) |
| ENUM | a039d9803ade | refs/remotes/origin/time | 85 | 725ee7ee6539 / 1555fc55ebdd | [mykernel/arch/x86_64/mm/early/e820_const.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/mm/early/e820_const.h) |
| KERNEL | a039d9803ade | refs/remotes/origin/time | 510 | 427f61c87a95 / 39a5d0d62d98 | [mykernel/include/linux/kernel/kernel.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/kernel.h) |
| PRINT | a039d9803ade | refs/remotes/origin/time | 241 | def2a49f2b8f / f0f704c8b275 | [mykernel/include/linux/debug/printk.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/debug/printk.h) |
| API | a039d9803ade | refs/remotes/origin/time | 15 | 156098367241 / dfde6fd47e07 | [mykernel/arch/x86_64/mm/early/earlymem_api_arch.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/mm/early/earlymem_api_arch.h) |
| SETUP | a039d9803ade | refs/remotes/origin/time | 256 | 6eccf6602440 / df6865605360 | [mykernel/arch/x86_64/kernel/setup.c](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/setup.c) |
| STRUCT | a039d9803ade | refs/remotes/origin/time | 34 | 3ad1217fcfbc / 4b5e209f087c | [mykernel/arch/x86_64/mm/early/e820_types.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/mm/early/e820_types.h) |
| ALIAS | a039d9803ade | refs/remotes/origin/time | 48 | f14e048135b6 / 9f0a57ffdee7 | [mykernel/arch/x86_64/mm/mm_type_declaration_arch.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/mm/mm_type_declaration_arch.h) |
| KINT | a039d9803ade | refs/remotes/origin/time | 42 | 101d49bbd30f / e169e4f1c4f8 | [mykernel/include/linux/kernel/asm-generic/int-ll64.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/int-ll64.h) |
| INT | a039d9803ade | refs/remotes/origin/time | 39 | 14802a5ae5f4 / 99eec9bd74a3 | [mykernel/include/uapi/asm-generic/int-ll64.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/int-ll64.h) |
| T226 | 24f58445072b | refs/remotes/origin/claude/dazzling-cori-q0dnyt | 121 | c72b6f323563 / 74797504164c | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/kernel-workqueue-idle-threshold.md](https://github.com/08822407d/MyOS2/blob/24f58445072b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/kernel-workqueue-idle-threshold.md) |
| D80 | 24f58445072b | refs/remotes/origin/claude/dazzling-cori-q0dnyt | 333 | 9b564624033f / d695e4498c44 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-boot-memory-map-80/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/24f58445072b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-boot-memory-map-80/deferred-findings.yaml) |
| AD225 | 189fa8eb9d48 | 189fa8eb9d48 | 763 | 5e72aa415134 / bd0f20c8d539 | [agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-SIGNAL-MASK-WORD-EDITS-225-review.md](https://github.com/08822407d/MyOS2/blob/189fa8eb9d48/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-SIGNAL-MASK-WORD-EDITS-225-review.md) |
| OD174 | b1399c949365 | b1399c949365 | 84 | c81b9a45724b / 398b6196d06c | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/b1399c949365/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/deferred-findings.yaml) |
| OD175 | 3221fd6694e9 | 3221fd6694e9 | 562 | a66a6c581707 / 5ecce74e398f | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/3221fd6694e9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/deferred-findings.yaml) |
| OD176 | bebc77514916 | bebc77514916 | 511 | 77c1375c5c4a / 28dcd06f772c | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/bebc77514916/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/deferred-findings.yaml) |
| OD177 | b96fa017a84c | b96fa017a84c | 901 | 49c4f06742a6 / f79eb0bea32a | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-integer-rounding-177/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/b96fa017a84c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-integer-rounding-177/deferred-findings.yaml) |
| OD178 | 44222d7c168a | 44222d7c168a | 952 | c55110b0bba0 / e3422e41eb11 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bit-rotation-sign-extension-178/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/44222d7c168a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bit-rotation-sign-extension-178/deferred-findings.yaml) |
| OD179 | 6ffe327fdab7 | 6ffe327fdab7 | 833 | 0366cee79d7c / 1aa7483a310e | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/6ffe327fdab7/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/deferred-findings.yaml) |
| OD180 | 341c0ed276d6 | 341c0ed276d6 | 568 | 441fb44a45b7 / f493b3e6e9e5 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/341c0ed276d6/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/deferred-findings.yaml) |
| OD181 | f604678d9ef1 | f604678d9ef1 | 904 | 3dc3a8a1770b / aa103613d1de | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-device-number-fields-181/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/f604678d9ef1/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-device-number-fields-181/deferred-findings.yaml) |
| OD182 | 792c5000c8c5 | 792c5000c8c5 | 821 | e4507e5d6c53 / cc9d65f15dd7 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/792c5000c8c5/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/deferred-findings.yaml) |
| OD183 | e6afac9fce0a | e6afac9fce0a | 783 | e9a32ec83af6 / f90cf6343285 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/e6afac9fce0a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/deferred-findings.yaml) |
| OD184 | 2c5f2b3a0c4c | 2c5f2b3a0c4c | 1135 | 54639bb4ce70 / ecb6348da76a | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/2c5f2b3a0c4c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/deferred-findings.yaml) |
| OD185 | 3e453ef865ee | 3e453ef865ee | 1921 | b0868cf01fcd / ac18921c7d91 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/3e453ef865ee/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/deferred-findings.yaml) |
| OD186 | a920ec4d1014 | a920ec4d1014 | 3794 | 56094b21993c / f10fc78cfaee | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/a920ec4d1014/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/deferred-findings.yaml) |
| OD187 | c7ec472fb901 | c7ec472fb901 | 951 | 9e1ff679245e / ccc0bdf06a36 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/c7ec472fb901/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/deferred-findings.yaml) |
| OD188 | 40460128d004 | 40460128d004 | 955 | a7234c53395b / 40c213b784e2 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/40460128d004/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/deferred-findings.yaml) |
| OD189 | e8a607809191 | e8a607809191 | 2201 | cbf9e9cb4833 / 9a332a0f31e3 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/e8a607809191/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/deferred-findings.yaml) |
| OD190 | 06c13a4e7176 | 06c13a4e7176 | 945 | d96df92b3c61 / 4c0e6b702b99 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/deferred-findings.yaml) |
| OD191 | bca848e9ff22 | bca848e9ff22 | 1953 | d4d815625f1d / e15fc8599a69 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/deferred-findings.yaml) |
| OD192 | 5d728b2a17cd | 5d728b2a17cd | 3443 | 58841c9fb573 / b01ced01cebc | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/deferred-findings.yaml) |
| OD193 | 6d5a42f56122 | 6d5a42f56122 | 266 | f88a0a4333ba / 63c4238d7a8d | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/deferred-findings.yaml) |
| OD194 | 1c334a46913b | 1c334a46913b | 315 | f7244bcd63b3 / e1bf4828b866 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/1c334a46913b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/deferred-findings.yaml) |
| OD195 | 5609a30d6b6b | 5609a30d6b6b | 233 | cf9118a9a75f / 920039973601 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/deferred-findings.yaml) |
| OD196 | c1f4a50dcee0 | c1f4a50dcee0 | 175 | 6a73a3eb70f8 / b2bebf2b1a83 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/deferred-findings.yaml) |
| OD197 | cc6afad68774 | cc6afad68774 | 252 | 76c29ce79ada / 0a54c8e9ff91 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/deferred-findings.yaml) |
| OD198 | b726e21576be | b726e21576be | 418 | 2e987252e037 / fea5f53d413e | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/b726e21576be/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/deferred-findings.yaml) |
| OD199 | e0e958f2f59d | e0e958f2f59d | 170 | 7ec8b1f35322 / 638b82133d74 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-cache-settings-199/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/e0e958f2f59d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-cache-settings-199/deferred-findings.yaml) |
| OD200 | 1e3cea1b4afd | 1e3cea1b4afd | 166 | beebd5fe6c80 / 6668aecdfb02 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/1e3cea1b4afd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/deferred-findings.yaml) |
| OD201 | 98129d5da5ed | 98129d5da5ed | 174 | 3275c3664b30 / 54578677248f | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-count-page-orders-201/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/98129d5da5ed/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-count-page-orders-201/deferred-findings.yaml) |
| OD202 | 477102a8ac40 | 477102a8ac40 | 149 | 92c677039d6b / 2c80d3477f0d | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/477102a8ac40/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/deferred-findings.yaml) |
| OD203 | a057d8d960e4 | a057d8d960e4 | 152 | c5be26050255 / 24636fd04f4a | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/a057d8d960e4/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/deferred-findings.yaml) |
| OD204 | 37f4f7283f87 | 37f4f7283f87 | 159 | 0c80e8b70623 / 0ac02c128bf1 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/37f4f7283f87/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/deferred-findings.yaml) |
| OD205 | 8a36a195b4bd | 8a36a195b4bd | 167 | 5c86e7df9055 / 617f39ab4f3c | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/8a36a195b4bd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/deferred-findings.yaml) |
| OD206 | f0a53e9be8cc | f0a53e9be8cc | 692 | 82d096df3a93 / 18777c307309 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fs-type-registry-206/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/f0a53e9be8cc/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fs-type-registry-206/deferred-findings.yaml) |
| OD207 | b95a7b943914 | b95a7b943914 | 1328 | 52d13a9cc2a1 / 1e38ed4e0226 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/b95a7b943914/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/deferred-findings.yaml) |
| OD208 | 00c3e397cfe8 | 00c3e397cfe8 | 5850 | b57b7087955b / dda1739f0f24 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/00c3e397cfe8/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/deferred-findings.yaml) |
| OD209 | c1aa06f3db5c | c1aa06f3db5c | 1210 | 688599f4a9fc / 8272de7c57d6 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/deferred-findings.yaml) |
| OD210 | 70ec23a6e021 | 70ec23a6e021 | 187 | e92eca9bbbae / 88d0507a6ab3 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/deferred-findings.yaml) |
| OD211 | 65bdd0f9361d | 65bdd0f9361d | 201 | d9c39d4bd39f / 7614e8786fd1 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/deferred-findings.yaml) |
| OD212 | 3c125777367a | 3c125777367a | 505 | 929aa725b8da / 94b0e5417ead | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/deferred-findings.yaml) |
| OD213 | ec37b2660cd3 | ec37b2660cd3 | 1976 | 9353dd80a875 / f3fd0791c6dc | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/deferred-findings.yaml) |
| OD214 | ab5082b86f47 | ab5082b86f47 | 3213 | 44c196272970 / 11a17f1313d4 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/deferred-findings.yaml) |
| D215 | db74f81d30f9 | db74f81d30f9 | 4930 | a7db623e07f0 / 57a495c5ff25 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/deferred-findings.yaml) |
| D216 | d4b4805b5cd6 | d4b4805b5cd6 | 3771 | cbb2c3667c7d / 72272935a77f | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/d4b4805b5cd6/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/deferred-findings.yaml) |
| D217 | aac6ed240413 | aac6ed240413 | 127 | 522770f17858 / c3314f23ade2 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/aac6ed240413/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/deferred-findings.yaml) |
| D218 | de0a3519c60a | de0a3519c60a | 462 | 34dcb3a025d1 / 97c844b52a87 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-mode-attrs-218/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/de0a3519c60a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-mode-attrs-218/deferred-findings.yaml) |
| D219 | 10f03c00a907 | 10f03c00a907 | 469 | 299336a5d1dc / 5a34a8435425 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/10f03c00a907/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/deferred-findings.yaml) |
| D220 | b66fb134d84a | b66fb134d84a | 118 | 43586e51f037 / 94222f59b7f4 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/b66fb134d84a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/deferred-findings.yaml) |
| D221 | 9810123f7254 | 9810123f7254 | 303 | 1e92fd7efea2 / d35909090da6 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/9810123f7254/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/deferred-findings.yaml) |
| D222 | bff88e261b48 | bff88e261b48 | 369 | 6162a2c185ce / 0bf61f3694bb | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/deferred-findings.yaml) |
| D223 | f87b6085b1a0 | f87b6085b1a0 | 397 | 62bc7bbd29f8 / 2ccea048c790 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/deferred-findings.yaml) |
| D224 | 1031eea0aeac | 1031eea0aeac | 417 | 03eb91bfa6d5 / 1610699ef7b1 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/1031eea0aeac/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/deferred-findings.yaml) |
| D225 | edd14796a535 | edd14796a535 | 377 | 44f958b07364 / b84050d1fb73 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/deferred-findings.yaml) |
| A226 | 24f58445072b | refs/remotes/origin/claude/dazzling-cori-q0dnyt | 153 | 14adb0316843 / 3cda48268d48 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/facts-and-boundaries.yaml](https://github.com/08822407d/MyOS2/blob/24f58445072b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/facts-and-boundaries.yaml) |
| B226 | 24f58445072b | refs/remotes/origin/claude/dazzling-cori-q0dnyt | 162 | 0da279ca48d8 / ca428e74eb9e | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/kernel-workqueue-idle-threshold-paths.dot](https://github.com/08822407d/MyOS2/blob/24f58445072b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/kernel-workqueue-idle-threshold-paths.dot) |
| AD216 | fb4ade2a42e6 | fb4ade2a42e6 | 477 | 5d0b2f18055f / 4a9b0044ed38 | [agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-LIST-RANGE-DEQUEUE-216-review.md](https://github.com/08822407d/MyOS2/blob/fb4ade2a42e6/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-LIST-RANGE-DEQUEUE-216-review.md) |
| AD217 | 9f65da6ac127 | 9f65da6ac127 | 470 | 9121304edeb8 / da68b0cb4214 | [agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-HEADER-FIELDS-217-review.md](https://github.com/08822407d/MyOS2/blob/9f65da6ac127/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-HEADER-FIELDS-217-review.md) |
| AD218 | 4efb1ded810c | 4efb1ded810c | 496 | 436d056b89aa / b7edced5fecf | [agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-MODE-ATTRS-218-review.md](https://github.com/08822407d/MyOS2/blob/4efb1ded810c/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-MODE-ATTRS-218-review.md) |
| AD219 | 4b8a76aaa23b | 4b8a76aaa23b | 432 | f2c41e3637b9 / a7a79ac7fb59 | [agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-UID-GID-PROJECTIONS-219-review.md](https://github.com/08822407d/MyOS2/blob/4b8a76aaa23b/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-UID-GID-PROJECTIONS-219-review.md) |
| AD220 | 0de5284423b3 | 0de5284423b3 | 557 | 64be0b268f72 / 8367dae23244 | [agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-NICE-PRIORITY-SCALES-220-review.md](https://github.com/08822407d/MyOS2/blob/0de5284423b3/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-NICE-PRIORITY-SCALES-220-review.md) |
| AD221 | 2fd93f4a9be7 | 2fd93f4a9be7 | 562 | 263cbabaad1c / e645cd2bb246 | [agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221-review.md](https://github.com/08822407d/MyOS2/blob/2fd93f4a9be7/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221-review.md) |
| AD222 | d5076b113920 | d5076b113920 | 738 | be1000e11558 / 2d680b93b7bb | [agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-FUNCTION-COORDINATES-222-review.md](https://github.com/08822407d/MyOS2/blob/d5076b113920/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-FUNCTION-COORDINATES-222-review.md) |
| AD223 | 030112e58c5a | 030112e58c5a | 747 | 5e9a02bd6940 / 634155be48f0 | [agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PENDING-SIGNAL-SELECTION-223-review.md](https://github.com/08822407d/MyOS2/blob/030112e58c5a/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PENDING-SIGNAL-SELECTION-223-review.md) |
| AD224 | f7e839029ad0 | f7e839029ad0 | 790 | 720915410e09 / a47587bce2f0 | [agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-FIRST-CLUSTER-FIELDS-224-review.md](https://github.com/08822407d/MyOS2/blob/f7e839029ad0/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-FIRST-CLUSTER-FIELDS-224-review.md) |
| A223 | f87b6085b1a0 | f87b6085b1a0 | 136 | 76dc2f7e2855 / 85ecc6e13877 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/facts-and-boundaries.yaml](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/facts-and-boundaries.yaml) |
| A224 | 1031eea0aeac | 1031eea0aeac | 154 | b3039cec8ecd / c3a620e3bc2a | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/facts-and-boundaries.yaml](https://github.com/08822407d/MyOS2/blob/1031eea0aeac/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/facts-and-boundaries.yaml) |
| A225 | edd14796a535 | edd14796a535 | 125 | ac3ced3f9b49 / 471b56f40846 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/facts-and-boundaries.yaml](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/facts-and-boundaries.yaml) |
| B223 | f87b6085b1a0 | f87b6085b1a0 | 162 | fefa87fcdca2 / cead844c6285 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/kernel-pending-signal-selection-paths.dot](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/kernel-pending-signal-selection-paths.dot) |
| B224 | 1031eea0aeac | 1031eea0aeac | 175 | 467724c2489a / f6c63a606845 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/kernel-fat-first-cluster-fields-paths.dot](https://github.com/08822407d/MyOS2/blob/1031eea0aeac/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/kernel-fat-first-cluster-fields-paths.dot) |
| B225 | edd14796a535 | edd14796a535 | 136 | 79116dac9f26 / 9fbe032af91e | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/kernel-signal-mask-word-edits-paths.dot](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/kernel-signal-mask-word-edits-paths.dot) |
| T224 | 1031eea0aeac | 1031eea0aeac | 187 | c2f37aa85d85 / a4dc728b4cf8 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/kernel-fat-first-cluster-fields.md](https://github.com/08822407d/MyOS2/blob/1031eea0aeac/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/kernel-fat-first-cluster-fields.md) |
| E224 | 1031eea0aeac | 1031eea0aeac | 410 | b7ce3b611efc / 97113776295e | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/evidence.md](https://github.com/08822407d/MyOS2/blob/1031eea0aeac/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/evidence.md) |

本席实读现行 28 项。项目 16 项及 MA 1.1-r10.359、Mne 和配套限定段经 13 次完整原生返回、逐段确认，末行 FULL-RULES.md L572。合同、上一批发表裁定及检查点按固定字节与本人实收顺序匹配，覆盖全部 590、772、181 行。

| 项 | 规范逻辑原名 | 实际阅读物理行 | 原件 SHA |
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
| 26 | 07-review-kit.tar.gz!README.md | 1–19 | 2022395d8ee4 |
| 27 | 07-review-kit.tar.gz!archive/agent-guidance/norm-candidates/README.md | 1–94 | 8a04c2610fe0 |
| 28 | 07-review-kit.tar.gz!FULL-RULES.md | 1–572 | c875594cc212 |

13 段本人实收原生事件序号 46, 51, 56, 61, 66, 71, 76, 81, 86, 91, 96, 101, 106。独立确认事件 111。个人读账 SHA f2f832a541aa。

本席 P13 实取签署前已经产生的原生 token_count 事件 536，UTC 2026-12-20T16:35:07.990Z，事件 JSON 内容 SHA 6a67d7abee1d。累计输入 8183285（含缓存 7808031），累计输出 43469（含推理 6813），总计 8226754。截至该事件单次输入峰值 242792，报告上下文窗 258400。作者 E、M 的事件 454、463 已分别核回。

本批处于阶段 2，完整本地 P9 为 NOT_RUN，项目运行为 NOT_RUN。本席未取新 G00。正式裁定及唯一发表责任在 MYOS2-A-X17。

独审签署　MYOS2-LEAD-002-CODEX-REVIEW-227　01a29442-8771-7ca1-9855-47910cbf057e　gpt-6.2-astra / max　UNATTESTED　2026-12-21T00:35:24.641+08:00（上海）。
