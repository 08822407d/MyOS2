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
- agent-workspace/lead/MYOS2-LEAD-002/292-kernel-pci-function-coordinates-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/kernel-pci-function-coordinates.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/kernel-pci-function-coordinates-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/evidence.md
open_questions:
- R222-01 须逐案区分原前缀的实际消费和另一模板的注释导航。独立核两图六个实取 C3、两个零取，B 真箭头 L75 及八案属性，以及两图各三份 D/E 见证，再核
  64/42/22/42 与全部字符槽。
- 72 项技术待证各按原门重开。U222-01 需 Owner 另授指定构建及非敏感观察，由另一具名实例核同一 PCI 功能坐标、选体、寄存器编号、实际表示、字符及先后。
followup_id: CORE-KERNEL-PCI-FUNCTION-COORDINATES-222
role_instances:
  coordinator:
    task_id: 01a291e4-a608-7b33-b178-45ff34624829
    canonical: MYOS2-A-X17
    client_model: gpt-6.3-astra
    client_effort: ultra
    backend_attestation: UNATTESTED
  author:
    task_id: 01a29342-5f0e-78b1-b3d7-f4415bd96701
    canonical: MYOS2-LEAD-002-CODEX-EXEC-82
    client_model: gpt-6.2-sol
    client_effort: max
    backend_attestation: UNATTESTED
  review:
    task_id: 01a29356-b07e-7b93-a524-53bd4e871786
    canonical: MYOS2-LEAD-002-CODEX-REVIEW-222
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
  design:
    task_id: 01a29364-1c2d-7560-9baf-96bdd661d854
    canonical: MYOS2-LEAD-002-CODEX-DESIGN-223
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
author: MYOS2-LEAD-002-CODEX-EXEC-82
independent_review_by: MYOS2-LEAD-002-CODEX-REVIEW-222
successor_design_by: MYOS2-LEAD-002-CODEX-DESIGN-223
published_by: MYOS2-A-X17
reviewed_exec_short12: bff88e261b48
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
author_P6: 6/6/0
independent_recheck_P6: 6/6/0
independent_report_sha256_short12: 2a33ce521b1c
designed_contract_sha256_short12: dc3ff4577e93
D00:
- R222-01
closed_items:
- R221-01
- R221-02
actual_exec_G04: PASS
lead_G04_at_publication: PENDING_POST_PUBLICATION
full_local_P9: NOT_RUN
---

# 第222批独立技术裁定与主线采纳

第 222 批 PCI 坐标的有界数值通过，两图各 64/42/22/42，P02、P04、P07 同图合计 24/16/8/16，正式引文 6/6/0。独立签闭 R221-01、R221-02，D00-221 结清。正式文档退回 R222-01，两图的 C3 实际来源混入注释导航 P L143–145，四份正样本继承。审后 111 闭、1 开、72 技术待证，共 184 项。

具名独审原件供 MYOS2-A-X17 核稿采纳。

MYOS2-LEAD-002-CODEX-EXEC-82 已完成本人 G04 并 STOP_WRITING。[唯一作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7886316788)

技术裁定原文由 MYOS2-LEAD-002-CODEX-REVIEW-222 提交。MYOS2-A-X17 核验版本、署名及范围后采纳。MYOS2-LEAD-002-CODEX-DESIGN-223 提交[后继合同](../293-kernel-pending-signal-selection-contract.md)。

以下为独审原件，SHA-256 短12 为 `2a33ce521b1c`。

---
task_id: "MYOS2-LEAD-002-CORE-CHECK-01"
track_id: "MYOS2-LEAD-002"
followup_id: "CORE-KERNEL-PCI-FUNCTION-COORDINATES-222"
batch: 222
record_type: "signed_independent_review"
evidence_class: "bounded_source_and_frozen_artifact_readback"
produced_by: "MYOS2-LEAD-002-CODEX-REVIEW-222"
reviewed_by: "MYOS2-LEAD-002-CODEX-REVIEW-222"
reviewer_task_id: "01a29356-b07e-7b93-a524-53bd4e871786"
client_model: "gpt-6.2-astra"
client_reasoning_effort: "max"
model_per_owner: "gpt-6.2-astra / max"
backend_attestation: "UNATTESTED"
subscription: "existing_only"
date: "2026-12-20T20:17:57.450+08:00"
date_timezone: "Asia/Shanghai"
base_snapshot: "refs/remotes/origin/time @ a039d9803ade"
reviewed_exec: "bff88e261b48"
exec_parent: "9810123f7254"
released_lead: "2fd93f4a9be7"
phase: 2
status: "final"
technical_acceptance: "PASS_BOUNDED_SOURCE_MODEL"
formal_acceptance: "RETURN_DOCUMENTATION"
D00: ["R222-01"]
closed_items: ["R221-01","R221-02"]
recheck_P6: "6/6/0"
author_P6: "6/6/0"
P1: 0
full_local_P9: "NOT_RUN"
project_runtime: "NOT_RUN"
open_questions: ["R222-01","72 original technical evidence gates"]
inputs_read: ["221 EXEC-81 候选交回","221 EXEC-81 具名停笔","221 EXEC-81 成品自检","221 EXEC-81 本人发表后 G04","221 X17 发表对象核对","221 X17 执行发表 G04","221 裁定与合同 292 同轮发表回读","222 EXEC-82 原生绑定派单","222 EXEC-82 新技术门首次本机登记","222 EXEC-82 本人 28 项 13 段接收读账","222 EXEC-82 首次 G00","README.md","X17 原处授权及后决登记","agent-guidance/model-registry.md","agent-workspace/README.md","agent-workspace/conventions.md","agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md","agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md","agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md","agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md","agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md","agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md","agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md","agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md","agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md","agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md","agent-workspace/lead/MYOS2-LEAD-002/252-kernel-pci-class-dispatch-contract.md","agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md","agent-workspace/lead/MYOS2-LEAD-002/287-kernel-pci-header-fields-contract.md","agent-workspace/lead/MYOS2-LEAD-002/292-kernel-pci-function-coordinates-contract.md","agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md","agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md","agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-20-folio-extent-geometry221-reviewed-pci-function-coordinates222.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-MODE-ATTRS-218-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-LIST-RANGE-DEQUEUE-216-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-NICE-PRIORITY-SCALES-220-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-HEADER-FIELDS-217-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-UID-GID-PROJECTIONS-219-review.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-cache-settings-199/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bit-rotation-sign-extension-178/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-count-page-orders-201/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-device-number-fields-181/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-mode-attrs-218/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/MANIFEST.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/evidence.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/kernel-folio-extent-geometry-paths.dot","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/kernel-folio-extent-geometry.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fs-type-registry-206/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-integer-rounding-177/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/MANIFEST.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/evidence.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/kernel-pci-function-coordinates-paths.dot","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/kernel-pci-function-coordinates.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/deferred-findings.yaml","agent-workspace/tasks/00-gpt-task-protocol-v2.md","commands/receive-mnemosyne-handoff.md","current/behavior-guidance-entry.md","current/human-approved-spec.md","mykernel/arch/x86_64/insns/bitops_arch.h","mykernel/arch/x86_64/myos/MineOS_PCI.c","mykernel/arch/x86_64/myos/MineOS_PCI.h","mykernel/arch/x86_64/pci/direct.c","mykernel/debug/panic.c","mykernel/drivers/pci/probe.c","mykernel/include/linux/kernel/asm-generic/int-ll64.h","mykernel/include/linux/kernel/kernel.h","mykernel/include/linux/kernel/types.h","mykernel/include/uapi/asm-generic/errno-base.h","mykernel/include/uapi/asm-generic/int-ll64.h","mykernel/lib/digit/hexdump.c","mykernel/lib/printf/vsprintf.c","mykernel/mm/page_alloc/page-flags.h","mykernel/mm/page_alloc/page-flags_const.h","mykernel/mm/page_alloc/page-flags_macro.h","mykernel/scripts/options_flags.cmake","notes/registries/project-research-display-name-registry-v0.1.md","reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/04-pack.md","reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/05-distribution.md","reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/07-review-kit.tar.gz","reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/06-independent-design/49-common-guidance-1.1-r10.359-release.md"]
source_range_basis: "下列物理窗从 1 起，指纹计入原行尾。具名本机凭据以角色、时点和内容指纹定位。"
---

# 第 222 批独立复核 · PCI 功能坐标与显示前缀

第 222 批 PCI 坐标的有界数值通过，两图各 64/42/22/42，P02、P04、P07 同图合计 24/16/8/16，正式引文 6/6/0。独立签闭 R221-01、R221-02，D00-221 结清。正式文档退回 R222-01，两图的 C3 实际来源混入注释导航 P L143–145，四份正样本继承。审后 111 闭、1 开、72 技术待证，共 184 项。

阶段 2 只取固定源码、给定普通值及已冻结成品。本席于作者停笔后独立取证，采用 292 号合同。正式采纳和后继任务发布归 MYOS2-A-X17。 [C292 L176–192](https://github.com/08822407d/MyOS2/blob/2fd93f4a9be7/agent-workspace/lead/MYOS2-LEAD-002/292-kernel-pci-function-coordinates-contract.md#L176-L192) [C292 L312–344](https://github.com/08822407d/MyOS2/blob/2fd93f4a9be7/agent-workspace/lead/MYOS2-LEAD-002/292-kernel-pci-function-coordinates-contract.md#L312-L344) [D L33–46](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/deferred-findings.yaml#L33-L46)

## 派单、实读与提交身份

Owner 原处 01a29243-74e3-7e83-8d01-99d330fcbf12 的十批授权和原五批、二十批节奏已核。现有订阅。唯一协调发表人为 MYOS2-A-X17，01a291e4-a608-7b33-b178-45ff34624829，gpt-6.3-astra / ultra。本席派单短摘要 9ea307cefae4，第 222 批作者停笔原件 185a88145e73，具名回读 55f14d9be185。只核这一次正式执行提交。 [C292 L182–192](https://github.com/08822407d/MyOS2/blob/2fd93f4a9be7/agent-workspace/lead/MYOS2-LEAD-002/292-kernel-pci-function-coordinates-contract.md#L182-L192) [G01 L577–610](https://github.com/08822407d/MyOS2/blob/2fd93f4a9be7/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L577-L610)

本人从 28 项原文逐段实读并另次确认 13 段。末段完整原生返回零起 103，上海 20:06:00 已确认，末段末行为第 28 项 L572。个人读账摘要 8c342bcb063f。本轮同一 lead 提交的合同 484 行、221 裁定含具名原件 562 行、检查点 181 行分别读完，返回文本对三件均覆盖全部非空原行。本席使用原签及后决重新判断。 [C292 L176–192](https://github.com/08822407d/MyOS2/blob/2fd93f4a9be7/agent-workspace/lead/MYOS2-LEAD-002/292-kernel-pci-function-coordinates-contract.md#L176-L192) [AD221 L91–562](https://github.com/08822407d/MyOS2/blob/2fd93f4a9be7/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221-review.md#L91-L562) [K221 L1–181](https://github.com/08822407d/MyOS2/blob/2fd93f4a9be7/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-20-folio-extent-geometry221-reviewed-pci-function-coordinates222.md#L1-L181)

292 设计人为 MYOS2-LEAD-002-CODEX-DESIGN-222，01a29333-1b74-7cf3-a25e-482693c903e2。222 作者 MYOS2-LEAD-002-CODEX-EXEC-82，01a29342-5f0e-78b1-b3d7-f4415bd96701，gpt-6.2-sol / max。其原生末段及读完确认为零起 97、102，三件来源 C292、AD221、K221 的返回依次为 109/116/121、128/133/140/145、150。逐个原始事件的含 LF 指纹和未截断的源文均核同。下一笔工具调用 154 发起首次 G00，183 返回，实取上海 19:44:06，摘要 0d1b6f42fdcf，结果目录为空、作者回执零处。 [M L43–48](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/MANIFEST.md#L43-L48) [C292 L339–344](https://github.com/08822407d/MyOS2/blob/2fd93f4a9be7/agent-workspace/lead/MYOS2-LEAD-002/292-kernel-pci-function-coordinates-contract.md#L339-L344)

发表固定 exec 为 bff88e261b48，唯一父 9810123f7254。逐项比较父中 2656 个非树项的路径、对象、模式，本次新增六个普通文档至 2662 项。作者候选、发表候选、固定提交与两份独立 G04 各自的活动 Contents、固定 Contents、API Blob 都逐字相等。作者交付于 PR17 评论 7886316788，仅见一处。X17 的 G04 于上海 20:02:27 完成，作者本人另于 20:03:25 完成 G04，20:03:54.672 签停笔。冻结件记载的 PENDING 属于发表前时点。 [第 222 批作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7886316788)

| 冻结件 | 字节 | LF | TAB | Git Blob 短12 | SHA-256 短12 |
| --- | --- | --- | --- | --- | --- |
| [M](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/MANIFEST.md) | 62892 | 106 | 0 | 012203e8b80a | e2b979c17322 |
| [T](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/kernel-pci-function-coordinates.md) | 66424 | 121 | 0 | d6e8602050a0 | 0af89f58e774 |
| [A](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/facts-and-boundaries.yaml) | 145214 | 127 | 0 | 642f76e88940 | f235588adbd2 |
| [B](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/kernel-pci-function-coordinates-paths.dot) | 165296 | 151 | 0 | fe7ea4bbb351 | 7b4f37855df5 |
| [D](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/deferred-findings.yaml) | 866918 | 369 | 0 | 6162a2c185ce | 0bf61f3694bb |
| [E](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/evidence.md) | 168198 | 225 | 15 | 032353405d6c | 67d388a6f604 |

合计 1474942 字节。G00 的 lead、exec、time、实时 master 提交分别为 2fd93f4a9be7、9810123f7254、a039d9803ade、265f8a5a04cd，非树项依次 2055、2656、1107、1256。历史 master 为 e8e60cd19540。PR16、PR17 正文的 UTF-16 长度为 65532、65507。原讨论 ID、正文、时间及审词状态逐件核对。PR16 的评论 59、评审 1、行评 0 均至空页。PR17 评论 445 到 446，另有评审 30、行评 0，每类都核末空页。G00 标记为已见唯一 660、未见 1445，双方 G04 分别核到 661、1444。 [M L38–48](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/MANIFEST.md#L38-L48)

## 八个给定案的独立求值

从合同原八行提取总线 b、设备 d、功能 f、寄存器字节 r 和各投影开关。用整数位置重建 devfn＝8d＋f、BDF＝(256b＋devfn)×256、低双字片＝4×⌊(r mod 256)/4⌋。MineOS 在 bit 31 置位后合入 BDF 和低双字片。Type 1 再将 ⌊r/256⌋ 放入 [27:24]。随后按固定原式逐项检验类型、掩码、左移、逐级 OR 和实取路径。字符坐标按 ASCII 字节重建。 [C292 L198–215](https://github.com/08822407d/MyOS2/blob/2fd93f4a9be7/agent-workspace/lead/MYOS2-LEAD-002/292-kernel-pci-function-coordinates-contract.md#L198-L215) [S L25–28](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/MineOS_PCI.c#L25-L28) [S L39–55](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/MineOS_PCI.c#L39-L55) [S L57–68](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/MineOS_PCI.c#L57-L68) [X L17–34](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/pci/direct.c#L17-L34)

| 案 | b/d/f（十六进制） | r / 双字内索引 | BDF | devfn | 局部源及值 | Type 1 | 可见前缀（含尾随空格） | direct 状态 / 早退槽 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| P01 | 00/00/0 | 000 / 0 | 0x00000000 | 00 | R 0x80000000 | 0x80000000 | `pci 0000:00:00: ` | 通过 |
| P02 | 00/00/0 | 003 / 3 | 0x00000000 | 00 | W 0x80000000 | 0x80000000 | `pci 0000:00:00: ` | 通过 |
| P03 | 2a/11/3 | 034 / 0 | 0x002a8b00 | 8b | R 0x802a8b34 | 0x802a8b34 | `pci 002a:11:03: ` | 通过 |
| P04 | 2a/11/3 | 134 / 0 | 0x002a8b00 | 8b | R 0x802a8b34 | 0x812a8b34 | `pci 002a:11:03: ` | 通过 |
| P05 | 2a/11/4 | 134 / 0 | 0x002a8c00 | 8c | W 0x802a8c34 | 0x812a8c34 | `pci 002a:11:04: ` | 通过 |
| P06 | ff/1f/7 | ffc / 0 | 0x00ffff00 | ff | W 0x80fffffc | 0x8ffffffc | 未取 | 通过 |
| P07 | 2a/11/3 | 134 / 0 | 0x002a8b00 | 8b | 未取 | 未取 | 未取 | -22 / 0xffffffff |
| P08 | 2a/11/3 | 135 / 1 | 0x002a8b00 | 8b | 未取 | 未取 | `pci 002a:11:03: ` | 未取 |

C1 在 S L64、65、66 顺序写 bus、device、function，零值同样是三次实体写。H L18–20 为 u32，经 Y L19、UY L27 落在 unsigned int。C2 在 S L68 单独取入口的三个 unsigned int 形参，写 H L24 的 unsigned int BDF。位片分别是 [23:16]、[15:11]、[10:8]，低八位恒零。devfn 则占 [7:3]、[2:0]。三次实体写与一次独立 BDF 写均可从案内还原，每案 C1、C2 各取一个关系。 [H L16–24](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/MineOS_PCI.h#L16-L24) [Y L19](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/int-ll64.h#L19) [UY L27](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/int-ll64.h#L27) [S L57–68](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/MineOS_PCI.c#L57-L68)

C4/C5 分别取 S L41 与 L50。32 位模型中 0x80000000 取 unsigned int。坐标掩码 0xff、0x1f、0x7 及偏移掩码 0xfc 本为 int，在与无符号形参作按位与时转 unsigned int。移位量为 int，三个已掩码的左操作数及移位结果为 unsigned int，后续 OR 同型。读函数的 unsigned int 返回、写函数的 void 返回和后续 value 消费在所选局部值之外。 [S L39–55](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/MineOS_PCI.c#L39-L55) [H L69–73](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/MineOS_PCI.h#L69-L73)

C6 在 X L27 从左到右检查 seg、bus>255、devfn>255、reg>4095。seg 自身是 unsigned int。两个 255 与相应形参比较时转 unsigned int，最后一个比较保持 int，比较及逻辑 OR 的结果为 int。P07 只读 seg=1，其余三项没有实际读取。C8 在 X L28 把 int −1 写入 u32 槽得 4294967295，再在 L29 返回 int −22。六个通过案只到 X L34 的宏数值。C7 中 reg & 0xF00、其左移 16 和 reg & 0xFC 均为 int，给定最大扩展片 0x0f000000 可表示。bus 和 devfn 的移位结果是 unsigned int。与 bit 31 的常数结合时各级 OR 结果均为 unsigned int。 [X L17–34](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/pci/direct.c#L17-L34) [ERR L28](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/errno-base.h#L28) [Y L19](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/int-ll64.h#L19) [UY L27](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/int-ll64.h#L27)

C3 的 S L27 对象为 char[20]。S L28 的三个 u32 字段按 bus、device、function 顺序供无长度限定的小写 x 指定符使用。V 取 unsigned int，存入 unsigned long long num 后传 number。宽度 4/2/2，标志 ZEROPAD、SMALL 和大写数字表组合产生小写。槽 0–3 为字面前缀，4–7、9–10、12–13 为三字段，8/11/14 是冒号，15 是空格。可见 16 个字符，终止零在 16，共 17 字节，17–19 未给值。sprintf 按 INT_MAX 调 vsnprintf，纸面返回 int 16，S 舍弃其返回，L30 才将前缀交给 %s。 [S L25–30](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/MineOS_PCI.c#L25-L30) [KH L206–207](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/kernel.h#L206-L207) [V L325–331](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L325-L331) [V L368–381](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L368-L381) [V L405–427](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L405-L427) [V L455–475](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L455-L475) [V L2461–2478](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L2461-L2478) [V L2542–2548](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L2542-L2548) [V L2586–2591](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L2586-L2591) [V L2640–2644](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L2640-L2644) [V L2772–2789](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L2772-L2789) [V L2906–2916](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L2906-L2916) [HEX L19](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/hexdump.c#L19)

| 需前缀的案 | 各字段实际补零 | ASCII 字节（含尾零） |
| --- | --- | --- |
| P01 | 3/1/1 | 70 63 69 20 30 30 30 30 3a 30 30 3a 30 30 3a 20 00 |
| P02 | 3/1/1 | 70 63 69 20 30 30 30 30 3a 30 30 3a 30 30 3a 20 00 |
| P03 | 2/0/1 | 70 63 69 20 30 30 32 61 3a 31 31 3a 30 33 3a 20 00 |
| P04 | 2/0/1 | 70 63 69 20 30 30 32 61 3a 31 31 3a 30 33 3a 20 00 |
| P05 | 2/0/1 | 70 63 69 20 30 30 32 61 3a 31 31 3a 30 34 3a 20 00 |
| P08 | 2/0/1 | 70 63 69 20 30 30 32 61 3a 31 31 3a 30 33 3a 20 00 |

P01/P02 的低两位从 0 到 3，跨读写定义后两种选择字仍相等。P03/P04 仅 reg bit 8 改变，Type 1 bit 24 翻转，MineOS 相同。P04/P05 的功能号从 3 到 4，devfn 从 8b 到 8c，BDF 和两个选择字的功能片随之变化，前缀槽 13 从字符 3 到 4，局部来源由读转写。P04/P07 的坐标与偏移相同，P07 省去局部和前缀投影，只由段号 1 触发早退。P06 最大合法坐标保留扩展片 0x0f000000，P08 保留双字内索引 1，空 direct 请求的三条条件边都为零取。 [T L88–98](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/kernel-pci-function-coordinates.md#L88-L98) [C292 L234–236](https://github.com/08822407d/MyOS2/blob/2fd93f4a9be7/agent-workspace/lead/MYOS2-LEAD-002/292-kernel-pci-function-coordinates-contract.md#L234-L236)

## 两张冻结图及六份样本

A 从案映射逐格读回，B 直接解析 DOT 尾首、edge_id 与该箭头内各案属性。两套解析分别对上表计算结果。每格另检验条件、条件来源、实来源、空值、取用次数及值类型。B 的真实箭头与案例行共同确定单元格。四数按候选、实取、零取、取用次数排列。 [A L36–118](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/facts-and-boundaries.yaml#L36-L118) [B L35–134](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/kernel-pci-function-coordinates-paths.dot#L35-L134)

| 边 | 实际尾 → 首 | B 箭头行 | 每图取用案 | 每图四数 |
| --- | --- | --- | --- | --- |
| C1 | tuple → header_fields | 55 | P01、P02、P03、P04、P05、P06、P07、P08 | 8/8/0/8 |
| C2 | tuple → header_bdf | 65 | P01、P02、P03、P04、P05、P06、P07、P08 | 8/8/0/8 |
| C3 | header_fields → display_prefix | 75 | P01、P02、P03、P04、P05、P08 | 8/6/2/6 |
| C4 | tuple_reg → mine_read_selector | 85 | P01、P03、P04 | 8/3/5/3 |
| C5 | tuple_reg → mine_write_selector | 95 | P02、P05、P06 | 8/3/5/3 |
| C6 | direct_inputs → guard | 105 | P01、P02、P03、P04、P05、P06、P07 | 8/7/1/7 |
| C7 | direct_inputs → type1_selector | 115 | P01、P02、P03、P04、P05、P06 | 8/6/2/6 |
| C8 | direct_inputs → early_result | 125 | P07 | 8/1/7/1 |

| 案 | A 四数 | B 四数 |
| --- | --- | --- |
| P01 | 8/6/2/6 | 8/6/2/6 |
| P02 | 8/6/2/6 | 8/6/2/6 |
| P03 | 8/6/2/6 | 8/6/2/6 |
| P04 | 8/6/2/6 | 8/6/2/6 |
| P05 | 8/6/2/6 | 8/6/2/6 |
| P06 | 8/5/3/5 | 8/5/3/5 |
| P07 | 8/4/4/4 | 8/4/4/4 |
| P08 | 8/3/5/3 | 8/3/5/3 |

每图全组 64/42/22/42。A、B 各取 P02、P04、P07 三个完整八格样本，各图小计 24/16/8/16。在每份 D/E 样本中重开原图夹具、八个实际行、DOT 的对应八个箭头、条件及取数。两份成品全部值、次数与坐标相符。 [M L85–96](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/MANIFEST.md#L85-L96) [T L100–113](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/kernel-pci-function-coordinates.md#L100-L113) [D L360–366](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/deferred-findings.yaml#L360-L366) [E L114–163](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/evidence.md#L114-L163)

| 图 / 案 | 夹具行 | 八格属性行 | 四数 | D / E 实证行 |
| --- | --- | --- | --- | --- |
| A / P02 | 38 | 56、57、58、59、60、61、62、63 | 8/6/2/6 | 360 / 132 |
| A / P04 | 40 | 74、75、76、77、78、79、80、81 | 8/6/2/6 | 361 / 138 |
| A / P07 | 43 | 101、102、103、104、105、106、107、108 | 8/4/4/4 | 362 / 144 |
| B / P02 | 48 | 57、67、77、87、97、107、117、127 | 8/6/2/6 | 363 / 150 |
| B / P04 | 50 | 59、69、79、89、99、109、119、129 | 8/6/2/6 | 364 / 156 |
| B / P07 | 53 | 62、72、82、92、102、112、122、132 | 8/4/4/4 | 365 / 162 |

## 正式引文与出典

逐项从 time 固定 Blob 抽取原始字节，保留空行、行尾空格、反斜杠和 TAB，逐窗对 E 的实际围栏内字节及所在定义。M/T/A/B/D/E 实测正式引文为 0/0/0/0/0/6。六窗均支持所列局部断言，本席 P6＝6/6/0。Q3、Q4 的相同字节分别绑定读、写两个函数。Q1 定义在 S L177 闭合，L176 是 return。 [E L48–112](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/evidence.md#L48-L112) [S L175–177](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/MineOS_PCI.c#L175-L177)

| 项 / 符号 | 原行 | E 行 | B / LF / TAB | SHA-256 短12 |
| --- | --- | --- | --- | --- |
| Q1 analysis_PCI_Config | [S L64–68](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/MineOS_PCI.c#L64-L68) | [E L56–60](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/evidence.md#L56-L60) | 171 / 5 / 4 | 444be86e7c78 |
| Q2 Print_PCIHDR | [S L27–28](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/MineOS_PCI.c#L27-L28) | [E L69–70](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/evidence.md#L69-L70) | 118 / 2 / 2 | 6bc6c1ba1cd7 |
| Q3 Read_PCI_Config | [S L41](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/MineOS_PCI.c#L41) | [E L79](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/evidence.md#L79) | 129 / 1 / 1 | cc2857f26bb9 |
| Q4 Write_PCI_Config | [S L50](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/MineOS_PCI.c#L50) | [E L88](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/evidence.md#L88) | 129 / 1 / 1 | cc2857f26bb9 |
| Q5 pci_conf1_read | [X L27–29](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/pci/direct.c#L27-L29) | [E L97–99](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/evidence.md#L97-L99) | 93 / 3 / 5 | 65a0b1850830 |
| Q6 PCI_CONF1_ADDRESS | [X L18–19](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/pci/direct.c#L18-L19) | [E L108–109](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/evidence.md#L108-L109) | 85 / 2 / 2 | f94a23417664 |

M/T/A/B/D/E 各自 source_versions 所列来源数为 64、30、17、17、75、24，source_ranges 的声明窗分别为 83、240、54、54、1028、155。逐项按本件固定来源核全件和外层所列原窗的字节、LF、TAB 与短摘要，均可重开。源码的定义、使用及导航归属另按实际内容核，实测分类差异见 R222-01。

### R222-01 · C3 的实际来源混入注释导航

P L143–145 的三行均是行注释，使用域号和带点号的另一格式模板。该窗 157 B、3 LF、5 TAB，摘要 3d7c927a21f7。A/B 自己的 source_ranges.P 均标 navigation，T L72 亦准确说明它是注释。然而每个实取 C3 的 actual_source_lines 都含有 P L143–145。这个可机读的实际来源清单会把注释当作前缀投影的取数证据。八案的 actual_source 端点、S L28 三个真实参数、前缀数值和逐字节结果均核同。 [C292 L213–215](https://github.com/08822407d/MyOS2/blob/2fd93f4a9be7/agent-workspace/lead/MYOS2-LEAD-002/292-kernel-pci-function-coordinates-contract.md#L213-L215) [C292 L228–234](https://github.com/08822407d/MyOS2/blob/2fd93f4a9be7/agent-workspace/lead/MYOS2-LEAD-002/292-kernel-pci-function-coordinates-contract.md#L228-L234) [C292 L312–325](https://github.com/08822407d/MyOS2/blob/2fd93f4a9be7/agent-workspace/lead/MYOS2-LEAD-002/292-kernel-pci-function-coordinates-contract.md#L312-L325) [P L143–145](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/pci/probe.c#L143-L145) [S L25–30](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/MineOS_PCI.c#L25-L30) [T L72](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/kernel-pci-function-coordinates.md#L72) [A L32](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/facts-and-boundaries.yaml#L32) [B L32](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/kernel-pci-function-coordinates-paths.dot#L32)

| 图・案 | C3 实际属性行 | 含 LF 的短摘要 |
| --- | --- | --- |
| A・P01 | [A L49](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/facts-and-boundaries.yaml#L49) | 197297e9aab7 |
| A・P02 | [A L58](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/facts-and-boundaries.yaml#L58) | 7b6208cd1e4a |
| A・P03 | [A L67](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/facts-and-boundaries.yaml#L67) | 770d7ce9b7d0 |
| A・P04 | [A L76](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/facts-and-boundaries.yaml#L76) | 2ad3ef23aa8d |
| A・P05 | [A L85](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/facts-and-boundaries.yaml#L85) | 2e7d65aa0d4c |
| A・P08 | [A L112](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/facts-and-boundaries.yaml#L112) | 64991458b7e1 |
| B・P01 | [B L76](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/kernel-pci-function-coordinates-paths.dot#L76) | a3535f4e6e96 |
| B・P02 | [B L77](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/kernel-pci-function-coordinates-paths.dot#L77) | b1059bfccf71 |
| B・P03 | [B L78](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/kernel-pci-function-coordinates-paths.dot#L78) | 740c014eaf5f |
| B・P04 | [B L79](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/kernel-pci-function-coordinates-paths.dot#L79) | 67b167e1b531 |
| B・P05 | [B L80](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/kernel-pci-function-coordinates-paths.dot#L80) | 32d359464f41 |
| B・P08 | [B L83](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/kernel-pci-function-coordinates-paths.dot#L83) | ab982ab5fce0 |

两图实取的都是 P01、P02、P03、P04、P05、P08。B 的真箭头在 L75。D L361、362、364、365 与 E L132、138、150、156 各自继承对应 P02/P04 的相同实际来源，两个 P07 样本为零取。R222-01 开放。后继补正须保留 P 原窗的对照导航归属，分别核两图六个实取 C3 的实际源、两个零取 C3 及六组 D/E 样本，独立读回真实箭头、原参数与前缀各字节，再由具名独审判闭。 [B L75–83](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/kernel-pci-function-coordinates-paths.dot#L75-L83) [D L360–366](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/deferred-findings.yaml#L360-L366) [E L129–163](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/evidence.md#L129-L163) [T L70–84](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/kernel-pci-function-coordinates.md#L70-L84)

## 原门 R221-01 的独立裁定

原图顶层 parameters.bit 和 operations[3] 写 enum pageflags，地址写 ulong *，第四层返回写 bool。逐个打开旧 A 的 H1、旧 B 的 H1 真箭头和案例属性，再从新 A、B 各自的历史区回指对应旧单元格。首槽 j 和真实逻辑位取自旧夹具。PFC 的枚举常量 PG_head 是 int 6，PF 返回该首槽 flags 的 ulong *。两候选的形参为 long 与指向 const volatile unsigned long 的指针，另一声明写 volatile const unsigned long *。两个调用均返回 _Bool，条件运算的整数提升给出 int 0 或 1，外层返回转换成 _Bool，宏 folio_test_large 引用同一入口。每次仅选一支，实际编译选支仍为 NEEDS_EVIDENCE。 [PFC L90–97](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/mm/page_alloc/page-flags_const.h#L90-L97) [PF L141–147](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/mm/page_alloc/page-flags.h#L141-L147) [PF L375–382](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/mm/page_alloc/page-flags.h#L375-L382) [PFM L250](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/mm/page_alloc/page-flags_macro.h#L250) [BOP L103–106](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/insns/bitops_arch.h#L103-L106) [BOP L468–488](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/insns/bitops_arch.h#L468-L488) [TY L46](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/types.h#L46) [C292 L238–244](https://github.com/08822407d/MyOS2/blob/2fd93f4a9be7/agent-workspace/lead/MYOS2-LEAD-002/292-kernel-pci-function-coordinates-contract.md#L238-L244)

| 案 | 首槽 | bit 6 | A 旧/新行 | A 旧/新短摘要 | B 旧/新属性行 | B 旧/新短摘要 |
| --- | --- | --- | --- | --- | --- | --- |
| F01 | 32 | 0 | 47 / 120 | d4119b5c8ea1 / 3006c86db6a7 | 64 / 141 | a0409474a17f / 5c4b4c102cbd |
| F02 | 32 | 1 | 56 / 121 | a81e3231bb1c / 3c5a393a8541 | 65 / 142 | 1c9bbeef50e4 / 5d74bb243871 |
| F03 | 32 | 1 | 65 / 122 | 91ff9ea58433 / b1e34522ea2e | 66 / 143 | 21e30e924337 / 4a9f689c08ed |
| F04 | 32 | 1 | 74 / 123 | 0ceb44463239 / e73fc82e0d7b | 67 / 144 | dbd13e3472f3 / 202384f9bac9 |
| F05 | 32 | 1 | 83 / 124 | 67d57bf85e9a / 2b4c0977443a | 68 / 145 | f77de3970b0c / c8c959a6dca7 |
| F06 | 40 | 1 | 92 / 125 | 37f95ea69d79 / c81d5186be79 | 69 / 146 | efc688392544 / 113cad9579ff |
| F07 | 40 | 1 | 101 / 126 | d59b820573a0 / f0717a6916cd | 70 / 147 | 712668a7ca15 / 1fcdcbaec504 |
| F08 | 48 | 0 | 110 / 127 | 3f244269ccd6 / 82a36c838133 | 71 / 148 | 7df623bb91a2 / 587f0f583225 |

B 的旧箭头在 L63，新补正箭头在 L140，均为 head_flags → large。八案中 F01、F08 为 0，F02–F07 为 1。每案一个逻辑取用。下列六组均核旧 D 见证内的 H1 首格、旧 E 的 H1 JSON、对应两图原键、新图补正键与新 D/E 的可逆引用。 [A221 L47](https://github.com/08822407d/MyOS2/blob/9810123f7254/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/facts-and-boundaries.yaml#L47) [B221 L63–71](https://github.com/08822407d/MyOS2/blob/9810123f7254/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/kernel-folio-extent-geometry-paths.dot#L63-L71) [A L119–127](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/facts-and-boundaries.yaml#L119-L127) [B L136–149](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/kernel-pci-function-coordinates-paths.dot#L136-L149)

| 图・案 | 旧/新图行 | 旧 D/E 行 | 新 D/E 行 | 旧案四数 |
| --- | --- | --- | --- | --- |
| A・F01 | 47/120 | 296/105 | 353/172 | 8/5/3/5 |
| A・F04 | 74/123 | 297/123 | 354/178 | 8/7/1/7 |
| A・F05 | 83/124 | 298/141 | 355/184 | 8/8/0/8 |
| B・F01 | 64/141 | 299/159 | 356/190 | 8/5/3/5 |
| B・F04 | 67/144 | 300/177 | 357/196 | 8/7/1/7 |
| B・F05 | 68/145 | 301/195 | 358/202 | 8/8/0/8 |

旧两图各自的 64 格重计为 64/55/9/55，同图三案小计 24/20/4/20。给定连续段 32＋4＝36，36＋2＝38，38＋1＝39，七页×4096＝28672 B。原型、类型提升、外层 bool、逐案首槽、双图方向与六组转录均已核同。本席签闭 R221-01。U221-01 依原门保留。 [T221 L91–95](https://github.com/08822407d/MyOS2/blob/9810123f7254/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/kernel-folio-extent-geometry.md#L91-L95) [D L352–358](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/deferred-findings.yaml#L352-L358) [E L165–205](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/evidence.md#L165-L205) [D221 L302](https://github.com/08822407d/MyOS2/blob/9810123f7254/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/deferred-findings.yaml#L302)

## 原门 R221-02 的独立裁定

旧 D 的 U221 首登字段在 L302，给出 EXEC-81 的上海时标 19:04:58.793。D L303 与旧 M L100 的作者署时均为 19:04:58.742，首登晚 51 毫秒。M L33 逐件记录的 D 为 563231 B、303 LF、0 TAB，Blob 1e92fd7efea2，SHA-256 短12 d35909090da6。实取 D 全件包含 L302。另实取旧 M 全件 45342 B、100 LF、0 TAB，Blob e8f8b9e1a26f，摘要 cc48aae851f8。原署时仅证明原文所载时标。 [D221 L302–303](https://github.com/08822407d/MyOS2/blob/9810123f7254/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/deferred-findings.yaml#L302-L303) [M221 L33](https://github.com/08822407d/MyOS2/blob/9810123f7254/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/MANIFEST.md#L33) [M221 L100](https://github.com/08822407d/MyOS2/blob/9810123f7254/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/MANIFEST.md#L100) [AD221 L344–346](https://github.com/08822407d/MyOS2/blob/2fd93f4a9be7/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221-review.md#L344-L346)

| 原件及行 | 事实 | 原行字节指纹 |
| --- | --- | --- |
| [D221 L302](https://github.com/08822407d/MyOS2/blob/9810123f7254/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/deferred-findings.yaml#L302) | 首登 .793 | f2f9f8742b97 |
| [D221 L303](https://github.com/08822407d/MyOS2/blob/9810123f7254/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/deferred-findings.yaml#L303) | 署时 .742 | 4c0c411e2459 |
| [M221 L33](https://github.com/08822407d/MyOS2/blob/9810123f7254/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/MANIFEST.md#L33) | 成品 D 指纹 | 1a6ad0fc0748 |
| [M221 L100](https://github.com/08822407d/MyOS2/blob/9810123f7254/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/MANIFEST.md#L100) | 署时 .742 | 9f58fef57356 |

| 较晚具名凭据 | 上海实际时点 | 主体 | 整件短摘要 | 所证事实 / 原窗 |
| --- | --- | --- | --- | --- |
| SCK221 | 19:05:02.306 | MYOS2-LEAD-002-CODEX-EXEC-81 | 13dbe4211b46 | 作者自检已见最终 D/M 的整件计量及摘要，L7–7 a2ae54eb7501、L95–103 76e44ee6ec2e、L128–135 d4d5e64e355f |
| HBACK221 | 19:05:20.085 | MYOS2-LEAD-002-CODEX-EXEC-81 | 686a4d006690 | 候选回读核同两件 Blob 与前笔自检，交回单检查时点 .086，L6–15 36d8b2e6a7dc、L21–27 3fd876e3a2ab |
| OBJECT221 | 19:08:35 | MYOS2-A-X17 | f63e595493a9 | 发表后活动、固定 Contents 和 API Blob 均绑定含该原行的 D 与 M，L2–15 c3e94644012d、L41–45 6df3f4282539 |
| PUB221 | 19:09:11 | MYOS2-A-X17 | 4d649d5c32d3 | 发表侧 G04 绑定相同 exec 对象，L2–10 4bc65e5f2fee |
| AG04221 | 19:10:12 | MYOS2-LEAD-002-CODEX-EXEC-81 | 8e6903e509d1 | 作者亲复发表提交、对象及唯一回执，L2–7 0e63474324c5、L104–109 876b12a756ae、L120–121 a61d48a815f3 |
| STOP221 | 19:10:49.798 | MYOS2-LEAD-002-CODEX-EXEC-81 | 721f5cf9240f | 作者签停，引用同一作者 G04 短摘要，L2–15 55ac0c67782d、L110–110 0fb80f292abc |

较晚的最早覆盖凭据为 19:05:02.306 的具名自检。旧作者为 MYOS2-LEAD-002-CODEX-EXEC-81，01a29312-a14a-72e3-9ca0-8627791b6056。X17 的发表后对象核对与原作者的另次 G04 分属两人。新 D/E 时间链保留两旧时标并逐笔标明实物证据的覆盖时点。R221-02 签闭。至此 D00-221 两项均经本人分别核同签闭。 [C292 L270–289](https://github.com/08822407d/MyOS2/blob/2fd93f4a9be7/agent-workspace/lead/MYOS2-LEAD-002/292-kernel-pci-function-coordinates-contract.md#L270-L289) [D L359](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/deferred-findings.yaml#L359) [E L207–225](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/evidence.md#L207-L225) [T L118–121](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/kernel-pci-function-coordinates.md#L118-L121)

本批 U222 首登私有原件摘要 73c78b7e8fe1，逐字段等于 D L367。A/B 的时标分别为 19:55:19.378/.388，U222 于 19:55:19.464 登记，T/D/E/M 的成稿时标分别为 19:57:11.337/.373/.439/.801，随后才有 222 的执行发表与双方 G04。作者未签闭任何旧文档。 [D L33–45](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/deferred-findings.yaml#L33-L45) [D L367–369](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/deferred-findings.yaml#L367-L369) [M L51–54](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/MANIFEST.md#L51-L54) [M L104–106](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/MANIFEST.md#L104-L106)

## 历史原签、首登门及本席逐项签词

221 原独审人为 MYOS2-LEAD-002-CODEX-REVIEW-221，01a29326-03e4-7ec2-8229-83337870442e，gpt-6.2-astra / max，上海 19:23:54.406。原审 76431 B、472 LF、SHA-256 短12 6f5976eb51bf，仅一次逐字嵌入 AD221，零起第 4499 字节，行偏移 90。六列表头内 L281–282、外 L371–372，摘要 a1d99ed6750a。182 个唯一限定 ID 在内 L283–464、外 L373–554，23510 B，摘要 b7ded3b833b3。原签内 L472、外 L562，摘要 47544d5e6d73。D222 L98–279 与每一原行六列、顺序、原词、具名定位、含 LF 短指纹均核同。 [AD221 L371–372](https://github.com/08822407d/MyOS2/blob/2fd93f4a9be7/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221-review.md#L371-L372) [AD221 L373–554](https://github.com/08822407d/MyOS2/blob/2fd93f4a9be7/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221-review.md#L373-L554) [AD221 L562](https://github.com/08822407d/MyOS2/blob/2fd93f4a9be7/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221-review.md#L562) [D L97–279](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/deferred-findings.yaml#L97-L279)

| 批 | 作者冻结（闭/开/技术＝总） | 独审后（闭/开/技术＝总） | 当批具名原表 |
| --- | --- | --- | --- |
| 216 | 89/6/66＝161 | 94/3/66＝163 | [AD216 L311–473](https://github.com/08822407d/MyOS2/blob/fb4ade2a42e6/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-LIST-RANGE-DEQUEUE-216-review.md#L311-L473) |
| 217 | 94/3/67＝164 | 97/3/67＝167 | [AD217 L300–466](https://github.com/08822407d/MyOS2/blob/9f65da6ac127/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-HEADER-FIELDS-217-review.md#L300-L466) |
| 218 | 97/3/68＝168 | 100/3/68＝171 | [AD218 L322–492](https://github.com/08822407d/MyOS2/blob/4efb1ded810c/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-MODE-ATTRS-218-review.md#L322-L492) |
| 219 | 100/3/69＝172 | 103/3/69＝175 | [AD219 L254–428](https://github.com/08822407d/MyOS2/blob/4b8a76aaa23b/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-UID-GID-PROJECTIONS-219-review.md#L254-L428) |
| 220 | 103/3/70＝176 | 106/3/70＝179 | [AD220 L371–549](https://github.com/08822407d/MyOS2/blob/0de5284423b3/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-NICE-PRIORITY-SCALES-220-review.md#L371-L549) |
| 221 | 106/3/71＝180 | 109/2/71＝182 | [AD221 L373–554](https://github.com/08822407d/MyOS2/blob/2fd93f4a9be7/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221-review.md#L373-L554) |

221 原签分类为维持已闭 106、维持技术待证 70、本次签闭 3、本批新增技术待证 1、本批新增开放文档 2。222 作者冻结先承 109/2/71＝182，EXEC-82 首登 U222 后为 109/2/72＝183。以下 71 个旧技术门由本席在各自首登文件重开，核原字段、值型、首登身份或缺项、适用授权、可继续的静态工作、证据门及可逆定位。48 个文件的具名字段与实际原行可在 D222 L49–96 逐件复开。 [D L37–48](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/deferred-findings.yaml#L37-L48) [D L49–96](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/deferred-findings.yaml#L49-L96) [D L281–351](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/deferred-findings.yaml#L281-L351)

| 技术限定 ID | 首登实际窗 | 原根键 | 窗短摘要 | D222 行 | 拆分职责/显式值/同级见证 |
| --- | --- | --- | --- | --- | --- |
| CORE-KERNEL-PACKED-BCD-174::U174-01 | [OD174 L51–67](https://github.com/08822407d/MyOS2/blob/b1399c949365/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/deferred-findings.yaml#L51-L67) | /evidence_boundaries/0 | 56456540ca82 | 281 | 3/2/0 |
| CORE-KERNEL-PACKED-BCD-174::U174-02 | [OD174 L68–82](https://github.com/08822407d/MyOS2/blob/b1399c949365/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/deferred-findings.yaml#L68-L82) | /evidence_boundaries/1 | 4777fd42503f | 282 | 3/2/0 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | [OD175 L527–546](https://github.com/08822407d/MyOS2/blob/3221fd6694e9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/deferred-findings.yaml#L527-L546) | /evidence_boundaries/0 | f9ae19f9c959 | 283 | 4/2/0 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | [OD175 L547–562](https://github.com/08822407d/MyOS2/blob/3221fd6694e9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/deferred-findings.yaml#L547-L562) | /evidence_boundaries/1 | c29f337548a2 | 284 | 3/2/0 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01 | [OD176 L474–493](https://github.com/08822407d/MyOS2/blob/bebc77514916/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/deferred-findings.yaml#L474-L493) | /evidence_boundaries/0 | 81d43d608ab2 | 285 | 3/2/0 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02 | [OD176 L494–508](https://github.com/08822407d/MyOS2/blob/bebc77514916/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/deferred-findings.yaml#L494-L508) | /evidence_boundaries/1 | 3cbbccd83692 | 286 | 3/2/0 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-01 | [OD177 L841–875](https://github.com/08822407d/MyOS2/blob/b96fa017a84c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-integer-rounding-177/deferred-findings.yaml#L841-L875) | /evidence_boundaries/0 | 1adf4dc58399 | 287 | 4/2/0 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-02 | [OD177 L876–898](https://github.com/08822407d/MyOS2/blob/b96fa017a84c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-integer-rounding-177/deferred-findings.yaml#L876-L898) | /evidence_boundaries/1 | 9202cfcf5af9 | 288 | 4/2/0 |
| MyOS2:178:U178-01 | [OD178 L472–506](https://github.com/08822407d/MyOS2/blob/44222d7c168a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bit-rotation-sign-extension-178/deferred-findings.yaml#L472-L506) | /evidence_boundaries/0 | 588cf47ee207 | 289 | 4/2/0 |
| MyOS2:178:U178-02 | [OD178 L507–540](https://github.com/08822407d/MyOS2/blob/44222d7c168a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bit-rotation-sign-extension-178/deferred-findings.yaml#L507-L540) | /evidence_boundaries/1 | a8b895ad6c59 | 290 | 4/2/0 |
| MyOS2:178:U178-03 | [OD178 L541–569](https://github.com/08822407d/MyOS2/blob/44222d7c168a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bit-rotation-sign-extension-178/deferred-findings.yaml#L541-L569) | /evidence_boundaries/2 | 8cabcfcb68b4 | 291 | 4/2/0 |
| MyOS2:178:U178-04 | [OD178 L570–602](https://github.com/08822407d/MyOS2/blob/44222d7c168a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bit-rotation-sign-extension-178/deferred-findings.yaml#L570-L602) | /evidence_boundaries/3 | 8660d3953c3f | 292 | 4/2/0 |
| MyOS2:179:U179-01 | [OD179 L733–773](https://github.com/08822407d/MyOS2/blob/6ffe327fdab7/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/deferred-findings.yaml#L733-L773) | /current_evidence_boundaries/0 | b693c5f7f138 | 293 | 4/2/0 |
| MyOS2:179:U179-02 | [OD179 L774–814](https://github.com/08822407d/MyOS2/blob/6ffe327fdab7/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/deferred-findings.yaml#L774-L814) | /current_evidence_boundaries/1 | 731c3e534b2f | 294 | 4/2/0 |
| MyOS2:180:U180-01 | [OD180 L507–545](https://github.com/08822407d/MyOS2/blob/341c0ed276d6/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/deferred-findings.yaml#L507-L545) | /new_technical_items/0 | 697552d90a76 | 295 | 4/2/0 |
| MyOS2:180:U180-02 | [OD180 L546–568](https://github.com/08822407d/MyOS2/blob/341c0ed276d6/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/deferred-findings.yaml#L546-L568) | /new_technical_items/1 | 26e503ca2de4 | 296 | 4/2/0 |
| MyOS2:181:U181-01 | [OD181 L799–853](https://github.com/08822407d/MyOS2/blob/f604678d9ef1/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-device-number-fields-181/deferred-findings.yaml#L799-L853) | /new_technical_gaps/0 | 1ec50249dd4a | 297 | 4/2/0 |
| MyOS2:181:U181-02 | [OD181 L854–904](https://github.com/08822407d/MyOS2/blob/f604678d9ef1/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-device-number-fields-181/deferred-findings.yaml#L854-L904) | /new_technical_gaps/1 | 589d566503fe | 298 | 4/2/0 |
| MyOS2:182:U182-01 | [OD182 L777–793](https://github.com/08822407d/MyOS2/blob/792c5000c8c5/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/deferred-findings.yaml#L777-L793) | /new_technical_gaps/0 | 2b2c5cde6d76 | 299 | 4/2/0 |
| MyOS2:182:U182-02 | [OD182 L794–809](https://github.com/08822407d/MyOS2/blob/792c5000c8c5/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/deferred-findings.yaml#L794-L809) | /new_technical_gaps/1 | 111b38787c92 | 300 | 4/2/0 |
| MyOS2:183:U183-01 | [OD183 L736–754](https://github.com/08822407d/MyOS2/blob/e6afac9fce0a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/deferred-findings.yaml#L736-L754) | /new_technical_gaps/0 | 416366a97e86 | 301 | 4/2/0 |
| MyOS2:183:U183-02 | [OD183 L755–770](https://github.com/08822407d/MyOS2/blob/e6afac9fce0a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/deferred-findings.yaml#L755-L770) | /new_technical_gaps/1 | f4db8f7a5d4a | 302 | 4/2/0 |
| MyOS2:184:U184-01 | [OD184 L1088–1098](https://github.com/08822407d/MyOS2/blob/2c5f2b3a0c4c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/deferred-findings.yaml#L1088-L1098) | /new_technical_gaps/0 | f067e1e05d03 | 303 | 4/2/0 |
| MyOS2:184:U184-02 | [OD184 L1099–1109](https://github.com/08822407d/MyOS2/blob/2c5f2b3a0c4c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/deferred-findings.yaml#L1099-L1109) | /new_technical_gaps/1 | ecd7329838b4 | 304 | 4/2/0 |
| MyOS2:184:U184-03 | [OD184 L1110–1120](https://github.com/08822407d/MyOS2/blob/2c5f2b3a0c4c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/deferred-findings.yaml#L1110-L1120) | /new_technical_gaps/2 | 7955c3a7a7f2 | 305 | 4/2/0 |
| MyOS2:185:U185-01 | [OD185 L1869–1892](https://github.com/08822407d/MyOS2/blob/3e453ef865ee/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/deferred-findings.yaml#L1869-L1892) | /new_technical_gaps/0 | bcd81c7cf655 | 306 | 4/2/0 |
| MyOS2:185:U185-02 | [OD185 L1893–1908](https://github.com/08822407d/MyOS2/blob/3e453ef865ee/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/deferred-findings.yaml#L1893-L1908) | /new_technical_gaps/1 | 3e5c74b88cf8 | 307 | 4/2/0 |
| MyOS2:186:U186-01 | [OD186 L3733–3748](https://github.com/08822407d/MyOS2/blob/a920ec4d1014/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/deferred-findings.yaml#L3733-L3748) | /new_technical_gaps/0 | 559cc037ee23 | 308 | 4/2/0 |
| MyOS2:186:U186-02 | [OD186 L3749–3764](https://github.com/08822407d/MyOS2/blob/a920ec4d1014/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/deferred-findings.yaml#L3749-L3764) | /new_technical_gaps/1 | 742018361e7a | 309 | 4/2/0 |
| MyOS2:186:U186-03 | [OD186 L3765–3781](https://github.com/08822407d/MyOS2/blob/a920ec4d1014/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/deferred-findings.yaml#L3765-L3781) | /new_technical_gaps/2 | deff99067b86 | 310 | 4/2/0 |
| MyOS2:187:U187-01 | [OD187 L908–923](https://github.com/08822407d/MyOS2/blob/c7ec472fb901/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/deferred-findings.yaml#L908-L923) | /new_technical_gaps/0 | 171c4102cb71 | 311 | 4/2/0 |
| MyOS2:187:U187-02 | [OD187 L924–939](https://github.com/08822407d/MyOS2/blob/c7ec472fb901/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/deferred-findings.yaml#L924-L939) | /new_technical_gaps/1 | 7017848c1caf | 312 | 4/2/0 |
| MyOS2:188:U188-01 | [OD188 L930–940](https://github.com/08822407d/MyOS2/blob/40460128d004/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/deferred-findings.yaml#L930-L940) | /new_technical_gaps/0 | 61798bf7a2ff | 313 | 4/2/0 |
| MyOS2:188:U188-02 | [OD188 L941–951](https://github.com/08822407d/MyOS2/blob/40460128d004/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/deferred-findings.yaml#L941-L951) | /new_technical_gaps/1 | 52a8c694e7f2 | 314 | 4/2/0 |
| MyOS2:189:U189-01 | [OD189 L2126–2160](https://github.com/08822407d/MyOS2/blob/e8a607809191/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/deferred-findings.yaml#L2126-L2160) | /new_technical_gaps/0 | 7d91989865cc | 315 | 4/2/0 |
| MyOS2:189:U189-02 | [OD189 L2161–2189](https://github.com/08822407d/MyOS2/blob/e8a607809191/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/deferred-findings.yaml#L2161-L2189) | /new_technical_gaps/1 | 1bdccdb849c3 | 316 | 4/2/0 |
| MyOS2:190:U190-01 | [OD190 L913–928](https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/deferred-findings.yaml#L913-L928) | /new_technical_gaps/0 | cf4b5504dec9 | 317 | 4/2/0 |
| MyOS2:190:U190-02 | [OD190 L929–943](https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/deferred-findings.yaml#L929-L943) | /new_technical_gaps/1 | e1e5e305c849 | 318 | 4/2/0 |
| MyOS2:191:U191-01 | [OD191 L1920–1936](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/deferred-findings.yaml#L1920-L1936) | /new_technical_gaps/0 | b6d773508bb7 | 319 | 4/2/0 |
| MyOS2:191:U191-02 | [OD191 L1937–1951](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/deferred-findings.yaml#L1937-L1951) | /new_technical_gaps/1 | a0a4c1a9adc5 | 320 | 4/2/0 |
| MyOS2:192:U192-01 | [OD192 L3353–3399](https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/deferred-findings.yaml#L3353-L3399) | /new_technical_gaps/0 | 61ecd11e0dca | 321 | 4/2/0 |
| MyOS2:192:U192-02 | [OD192 L3400–3434](https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/deferred-findings.yaml#L3400-L3434) | /new_technical_gaps/1 | e9505acc85e7 | 322 | 4/2/0 |
| MyOS2:193:U193-01 | [OD193 L266](https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/deferred-findings.yaml#L266) | /new_technical_gaps/0 | a9a5c78a2bc6 | 323 | 4/2/0 |
| MyOS2:194:U194-01 | [OD194 L315](https://github.com/08822407d/MyOS2/blob/1c334a46913b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/deferred-findings.yaml#L315) | /new_technical_gaps/0 | 68bcd3d05fbc | 324 | 4/2/0 |
| MyOS2:195:U195-01 | [OD195 L233](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/deferred-findings.yaml#L233) | /new_technical_gaps/0 | 3ac724bd08d8 | 325 | 4/2/0 |
| MyOS2:196:U196-01 | [OD196 L175](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/deferred-findings.yaml#L175) | /new_technical_gaps/0 | 93e9c6b2e554 | 326 | 4/2/0 |
| MyOS2:197:U197-01 | [OD197 L252](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/deferred-findings.yaml#L252) | /new_technical_gaps/0 | 44a31fb5f001 | 327 | 4/2/0 |
| MyOS2:198:U198-01 | [OD198 L418](https://github.com/08822407d/MyOS2/blob/b726e21576be/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/deferred-findings.yaml#L418) | /new_technical_gaps/0 | 9850985475bc | 328 | 4/2/0 |
| MyOS2:199:U199-01 | [OD199 L170](https://github.com/08822407d/MyOS2/blob/e0e958f2f59d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-cache-settings-199/deferred-findings.yaml#L170) | /new_technical_gaps/0 | 48c16976fc83 | 329 | 4/40/0 |
| MyOS2:200:U200-01 | [OD200 L166](https://github.com/08822407d/MyOS2/blob/1e3cea1b4afd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/deferred-findings.yaml#L166) | /new_technical_gaps/0 | cbcc3514c58f | 330 | 5/2/0 |
| MyOS2:201:U201-01 | [OD201 L174](https://github.com/08822407d/MyOS2/blob/98129d5da5ed/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-count-page-orders-201/deferred-findings.yaml#L174) | /new_technical_gaps/0 | c6c452515dd3 | 331 | 5/2/0 |
| MyOS2:202:U202-01 | [OD202 L148](https://github.com/08822407d/MyOS2/blob/477102a8ac40/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/deferred-findings.yaml#L148) | /new_technical_gaps/0 | 871cf9a129ed | 332 | 6/2/0 |
| MyOS2:203:U203-01 | [OD203 L152](https://github.com/08822407d/MyOS2/blob/a057d8d960e4/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/deferred-findings.yaml#L152) | /new_technical_gaps/0 | e3c29607255d | 333 | 7/12/0 |
| MyOS2:204:U204-01 | [OD204 L158](https://github.com/08822407d/MyOS2/blob/37f4f7283f87/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/deferred-findings.yaml#L158) | /new_technical_gaps/0 | 84abf0e32ef0 | 334 | 7/106/0 |
| MyOS2:205:U205-01 | [OD205 L167](https://github.com/08822407d/MyOS2/blob/8a36a195b4bd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/deferred-findings.yaml#L167) | /new_technical_gaps/0 | e8652db29612 | 335 | 7/124/0 |
| MyOS2:206:U206-01 | [OD206 L683](https://github.com/08822407d/MyOS2/blob/f0a53e9be8cc/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fs-type-registry-206/deferred-findings.yaml#L683) | /new_technical_gaps/0 | 7e915d0869d8 | 336 | 7/24/0 |
| MyOS2:207:U207-01 | [OD207 L1209–1328](https://github.com/08822407d/MyOS2/blob/b95a7b943914/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/deferred-findings.yaml#L1209-L1328) | /new_technical_gaps/0 | 8ed20b9ab9c6 | 337 | 6/2/0 |
| MyOS2:208:U208-01 | [OD208 L5841](https://github.com/08822407d/MyOS2/blob/00c3e397cfe8/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/deferred-findings.yaml#L5841) | /history_records/129 | dfd7258f4f33 | 338 | 6/2/0 |
| MyOS2:209:U209-01 | [OD209 L1210](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/deferred-findings.yaml#L1210) | /new_technical_gaps/0 | 3e8e152ad43e | 339 | 6/2/0 |
| MyOS2:210:U210-01 | [OD210 L187](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/deferred-findings.yaml#L187) | /new_technical_gaps/0 | dc942d988a7c | 340 | 6/56/0 |
| MyOS2:211:U211-01 | [OD211 L201](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/deferred-findings.yaml#L201) | /new_technical_gap | 21e8c5561356 | 341 | 5/179/0 |
| MyOS2:212:U212-01 | [OD212 L505](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/deferred-findings.yaml#L505) | /new_technical_gap | 619b032fd771 | 342 | 6/5/0 |
| MyOS2:213:U213-01 | [OD213 L1976](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/deferred-findings.yaml#L1976) | /new_technical_gap | 3bf4e4068767 | 343 | 6/55/0 |
| MyOS2:214:U214-01 | [OD214 L3200](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/deferred-findings.yaml#L3200) | /new_technical_gap/gates | 7c7ff8eb5892 | 344 | 5/3/12 |
| MyOS2:215:U215-01 | [D215 L4917](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/deferred-findings.yaml#L4917) | /new_technical_gap/gate | 694ff0864d25 | 345 | 5/3/12 |
| MyOS2:216:U216-01 | [D216 L3735](https://github.com/08822407d/MyOS2/blob/d4b4805b5cd6/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/deferred-findings.yaml#L3735) | /new_technical_gap | f5251389869a | 346 | 0/0/28 |
| MyOS2:217:U217-01 | [D217 L117](https://github.com/08822407d/MyOS2/blob/aac6ed240413/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/deferred-findings.yaml#L117) | /new_technical_gap | 7bfa733e546e | 347 | 0/0/6 |
| MyOS2:218:U218-01 | [D218 L461](https://github.com/08822407d/MyOS2/blob/de0a3519c60a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-mode-attrs-218/deferred-findings.yaml#L461) | /new_technical_gap | 4f0134a95f8c | 348 | 5/0/6 |
| MyOS2:219:U219-01 | [D219 L469](https://github.com/08822407d/MyOS2/blob/10f03c00a907/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/deferred-findings.yaml#L469) | /new_technical_gap | c4fbd28055fc | 349 | 0/0/6 |
| MyOS2:220:U220-01 | [D220 L118](https://github.com/08822407d/MyOS2/blob/b66fb134d84a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/deferred-findings.yaml#L118) | /new_technical_gap | 1f37f2fb67bd | 350 | 0/0/6 |
| MyOS2:221:U221-01 | [D221 L302](https://github.com/08822407d/MyOS2/blob/9810123f7254/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/deferred-findings.yaml#L302) | /new_technical_gap | f2f9f8742b97 | 351 | 0/0/6 |

首 65 门的职责键 286 个，另有 U218 的 5 个，合计 291 个。715 个显式布尔、空或无值条目逐键核原值及类型，零、false、null、空集合和原无此字段分别处理。U214 至 U221 的同级见证分别为 12、12、28、6、6、6、6、6。U216 原根没有单列首登时标，U217 起逐门保留原件时标，文件署名、首登字段及同级见证均取各自原键。U221 要求另授指定构建和非敏感观察，真实对象和顺序继续待证。U222 含本轮六份静态见证，只阻断运行归属。重开须由 Owner 明确授权指定构建，取得同一非敏感 PCI 实例的选体、坐标、寄存器编号、来源、表示、前缀及有序原始证据，再由另一具名实例复核。 [C292 L293–310](https://github.com/08822407d/MyOS2/blob/2fd93f4a9be7/agent-workspace/lead/MYOS2-LEAD-002/292-kernel-pci-function-coordinates-contract.md#L293-L310) [D L343–367](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/deferred-findings.yaml#L343-L367)

本席签词表按原 182 项顺序，另列本批新技术门和新文档退改。序号沿用原内/外行，技术行可回到前表所列的各自首登。审后文档已闭 111、开放 1、技术待证 72，共 184。D00-222 仅含 R222-01。

| 限定 ID | 本席签词 | 旧词或归属 | I221 / AD221 | D222 或本审 | 技术初门或文档原笔 |
| --- | --- | --- | --- | --- | --- |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-01 | 维持已闭 | 维持已闭 | 283 / 373 | 98 | D221 L45–45，3036df1da42e |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-02 | 维持已闭 | 维持已闭 | 284 / 374 | 99 | D221 L46–46，5430c1d78062 |
| CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173::R173-01 | 维持已闭 | 维持已闭 | 285 / 375 | 100 | D221 L47–47，00d43b12d131 |
| CORE-KERNEL-PACKED-BCD-174::R174-01 | 维持已闭 | 维持已闭 | 286 / 376 | 101 | D221 L48–48，91c0e369201c |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-01 | 维持已闭 | 维持已闭 | 287 / 377 | 102 | D221 L49–49，ce6186972506 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-02 | 维持已闭 | 维持已闭 | 288 / 378 | 103 | D221 L50–50，d9c85a7c0a85 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-01 | 维持已闭 | 维持已闭 | 289 / 379 | 104 | D221 L51–51，1dd47ff6fee3 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-02 | 维持已闭 | 维持已闭 | 290 / 380 | 105 | D221 L52–52，db991883e279 |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-01 | 维持已闭 | 维持已闭 | 291 / 381 | 106 | D221 L53–53，c7e3a6c41bb0 |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-02 | 维持已闭 | 维持已闭 | 292 / 382 | 107 | D221 L54–54，bab4800fe7e2 |
| CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183::R183-01 | 维持已闭 | 维持已闭 | 293 / 383 | 108 | D221 L55–55，3710c749b98a |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-01 | 维持已闭 | 维持已闭 | 294 / 384 | 109 | D221 L56–56，5405c402af34 |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-02 | 维持已闭 | 维持已闭 | 295 / 385 | 110 | D221 L57–57，5163d74a0f65 |
| CORE-KERNEL-ERRNO-NAME-LOOKUP-185::R185-01 | 维持已闭 | 维持已闭 | 296 / 386 | 111 | D221 L58–58，5211dc6de831 |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-01 | 维持已闭 | 维持已闭 | 297 / 387 | 112 | D221 L59–59，b23e6ce6ded5 |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-02 | 维持已闭 | 维持已闭 | 298 / 388 | 113 | D221 L60–60，75a863afdce5 |
| CORE-KERNEL-FAT-ALIAS-CHECKSUM-187::R187-01 | 维持已闭 | 维持已闭 | 299 / 389 | 114 | D221 L61–61，e091f60ec6fa |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-01 | 维持已闭 | 维持已闭 | 300 / 390 | 115 | D221 L62–62，5a275e91f6bc |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-02 | 维持已闭 | 维持已闭 | 301 / 391 | 116 | D221 L63–63，e91cab9d9bf6 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-03 | 维持已闭 | 维持已闭 | 302 / 392 | 117 | D221 L64–64，d8a0619c62ea |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-01 | 维持已闭 | 维持已闭 | 303 / 393 | 118 | D221 L65–65，ffced599aeef |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-02 | 维持已闭 | 维持已闭 | 304 / 394 | 119 | D221 L66–66，240075ddd24e |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-03 | 维持已闭 | 维持已闭 | 305 / 395 | 120 | D221 L67–67，322a588ac0f2 |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-01 | 维持已闭 | 维持已闭 | 306 / 396 | 121 | D221 L68–68，822c2ed1beff |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-02 | 维持已闭 | 维持已闭 | 307 / 397 | 122 | D221 L69–69，ef93fce3ada1 |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-01 | 维持已闭 | 维持已闭 | 308 / 398 | 123 | D221 L70–70，6b48d13f9fbe |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-02 | 维持已闭 | 维持已闭 | 309 / 399 | 124 | D221 L71–71，c663c0c91dfc |
| CORE-KERNEL-ATA-FLUSH-CAPABILITY-193::R193-01 | 维持已闭 | 维持已闭 | 310 / 400 | 125 | D221 L72–72，b59bc73db016 |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-01 | 维持已闭 | 维持已闭 | 311 / 401 | 126 | D221 L73–73，32c46b54975a |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-02 | 维持已闭 | 维持已闭 | 312 / 402 | 127 | D221 L74–74，9221c0ca9fed |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-01 | 维持已闭 | 维持已闭 | 313 / 403 | 128 | D221 L75–75，142010a18076 |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-02 | 维持已闭 | 维持已闭 | 314 / 404 | 129 | D221 L76–76，e300bc94c4ec |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-01 | 维持已闭 | 维持已闭 | 315 / 405 | 130 | D221 L77–77，d79650cd0012 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-02 | 维持已闭 | 维持已闭 | 316 / 406 | 131 | D221 L78–78，c73a8f09121c |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-03 | 维持已闭 | 维持已闭 | 317 / 407 | 132 | D221 L79–79，6f24ba93c770 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-01 | 维持已闭 | 维持已闭 | 318 / 408 | 133 | D221 L80–80，8c08f69d8f6f |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-02 | 维持已闭 | 维持已闭 | 319 / 409 | 134 | D221 L81–81，461bf070f3cf |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-03 | 维持已闭 | 维持已闭 | 320 / 410 | 135 | D221 L82–82，9bc32ee88c4b |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-04 | 维持已闭 | 维持已闭 | 321 / 411 | 136 | D221 L83–83，0cf5a831601a |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-05 | 维持已闭 | 维持已闭 | 322 / 412 | 137 | D221 L84–84，89ac6dd93224 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-01 | 维持已闭 | 维持已闭 | 323 / 413 | 138 | D221 L85–85，8770bd89fab4 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-02 | 维持已闭 | 维持已闭 | 324 / 414 | 139 | D221 L86–86，bd911c2a93a1 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-03 | 维持已闭 | 维持已闭 | 325 / 415 | 140 | D221 L87–87，c105fc9170e7 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-04 | 维持已闭 | 维持已闭 | 326 / 416 | 141 | D221 L88–88，17b275895cc8 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-01 | 维持已闭 | 维持已闭 | 327 / 417 | 142 | D221 L89–89，553f7069bf54 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-02 | 维持已闭 | 维持已闭 | 328 / 418 | 143 | D221 L90–90，feea9ac6ad5a |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-03 | 维持已闭 | 维持已闭 | 329 / 419 | 144 | D221 L91–91，359c9dd33c54 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-04 | 维持已闭 | 维持已闭 | 330 / 420 | 145 | D221 L92–92，d42e9d2a5206 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-05 | 维持已闭 | 维持已闭 | 331 / 421 | 146 | D221 L93–93，67423c731ae9 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-01 | 维持已闭 | 维持已闭 | 332 / 422 | 147 | D221 L94–94，e2af652d18aa |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-02 | 维持已闭 | 维持已闭 | 333 / 423 | 148 | D221 L95–95，93b572b8344b |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-03 | 维持已闭 | 维持已闭 | 334 / 424 | 149 | D221 L96–96，c67d3049c718 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-04 | 维持已闭 | 维持已闭 | 335 / 425 | 150 | D221 L97–97，32a091f9867a |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-01 | 维持已闭 | 维持已闭 | 336 / 426 | 151 | D221 L98–98，fddff1b23e51 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-02 | 维持已闭 | 维持已闭 | 337 / 427 | 152 | D221 L99–99，052ecc4e0d40 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-03 | 维持已闭 | 维持已闭 | 338 / 428 | 153 | D221 L100–100，94db4e777ffd |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-04 | 维持已闭 | 维持已闭 | 339 / 429 | 154 | D221 L101–101，a2362baee865 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-05 | 维持已闭 | 维持已闭 | 340 / 430 | 155 | D221 L102–102，aa30aa83ab61 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-01 | 维持已闭 | 维持已闭 | 341 / 431 | 156 | D221 L103–103，4a82f4b9c4c1 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-02 | 维持已闭 | 维持已闭 | 342 / 432 | 157 | D221 L104–104，0edc49d1135b |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-03 | 维持已闭 | 维持已闭 | 343 / 433 | 158 | D221 L105–105，6c0f20ec0958 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-01 | 维持已闭 | 维持已闭 | 344 / 434 | 159 | D221 L106–106，381338977bb4 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-02 | 维持已闭 | 维持已闭 | 345 / 435 | 160 | D221 L107–107，c9e45860efb8 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-03 | 维持已闭 | 维持已闭 | 346 / 436 | 161 | D221 L108–108，2cdad7a65a7a |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-04 | 维持已闭 | 维持已闭 | 347 / 437 | 162 | D221 L109–109，b78ad383b192 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-05 | 维持已闭 | 维持已闭 | 348 / 438 | 163 | D221 L110–110，a0756238ef25 |
| CORE-KERNEL-CPU-CAPABILITY-WORDS-204::R204-01 | 维持已闭 | 维持已闭 | 349 / 439 | 164 | D221 L111–111，5ee2c98862ce |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-01 | 维持已闭 | 维持已闭 | 350 / 440 | 165 | D221 L112–112，45a17f1e7ffc |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-02 | 维持已闭 | 维持已闭 | 351 / 441 | 166 | D221 L113–113，4cc48947d594 |
| CORE-KERNEL-PACKED-BCD-174::U174-01 | 维持技术待证 | 维持技术待证 | 352 / 442 | 167 | OD174 L51–67 /evidence_boundaries/0，D222 L281 |
| CORE-KERNEL-PACKED-BCD-174::U174-02 | 维持技术待证 | 维持技术待证 | 353 / 443 | 168 | OD174 L68–82 /evidence_boundaries/1，D222 L282 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | 维持技术待证 | 维持技术待证 | 354 / 444 | 169 | OD175 L527–546 /evidence_boundaries/0，D222 L283 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | 维持技术待证 | 维持技术待证 | 355 / 445 | 170 | OD175 L547–562 /evidence_boundaries/1，D222 L284 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01 | 维持技术待证 | 维持技术待证 | 356 / 446 | 171 | OD176 L474–493 /evidence_boundaries/0，D222 L285 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02 | 维持技术待证 | 维持技术待证 | 357 / 447 | 172 | OD176 L494–508 /evidence_boundaries/1，D222 L286 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-01 | 维持技术待证 | 维持技术待证 | 358 / 448 | 173 | OD177 L841–875 /evidence_boundaries/0，D222 L287 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-02 | 维持技术待证 | 维持技术待证 | 359 / 449 | 174 | OD177 L876–898 /evidence_boundaries/1，D222 L288 |
| MyOS2:178:U178-01 | 维持技术待证 | 维持技术待证 | 360 / 450 | 175 | OD178 L472–506 /evidence_boundaries/0，D222 L289 |
| MyOS2:178:U178-02 | 维持技术待证 | 维持技术待证 | 361 / 451 | 176 | OD178 L507–540 /evidence_boundaries/1，D222 L290 |
| MyOS2:178:U178-03 | 维持技术待证 | 维持技术待证 | 362 / 452 | 177 | OD178 L541–569 /evidence_boundaries/2，D222 L291 |
| MyOS2:178:U178-04 | 维持技术待证 | 维持技术待证 | 363 / 453 | 178 | OD178 L570–602 /evidence_boundaries/3，D222 L292 |
| MyOS2:179:U179-01 | 维持技术待证 | 维持技术待证 | 364 / 454 | 179 | OD179 L733–773 /current_evidence_boundaries/0，D222 L293 |
| MyOS2:179:U179-02 | 维持技术待证 | 维持技术待证 | 365 / 455 | 180 | OD179 L774–814 /current_evidence_boundaries/1，D222 L294 |
| MyOS2:180:U180-01 | 维持技术待证 | 维持技术待证 | 366 / 456 | 181 | OD180 L507–545 /new_technical_items/0，D222 L295 |
| MyOS2:180:U180-02 | 维持技术待证 | 维持技术待证 | 367 / 457 | 182 | OD180 L546–568 /new_technical_items/1，D222 L296 |
| MyOS2:181:U181-01 | 维持技术待证 | 维持技术待证 | 368 / 458 | 183 | OD181 L799–853 /new_technical_gaps/0，D222 L297 |
| MyOS2:181:U181-02 | 维持技术待证 | 维持技术待证 | 369 / 459 | 184 | OD181 L854–904 /new_technical_gaps/1，D222 L298 |
| MyOS2:182:U182-01 | 维持技术待证 | 维持技术待证 | 370 / 460 | 185 | OD182 L777–793 /new_technical_gaps/0，D222 L299 |
| MyOS2:182:U182-02 | 维持技术待证 | 维持技术待证 | 371 / 461 | 186 | OD182 L794–809 /new_technical_gaps/1，D222 L300 |
| MyOS2:183:U183-01 | 维持技术待证 | 维持技术待证 | 372 / 462 | 187 | OD183 L736–754 /new_technical_gaps/0，D222 L301 |
| MyOS2:183:U183-02 | 维持技术待证 | 维持技术待证 | 373 / 463 | 188 | OD183 L755–770 /new_technical_gaps/1，D222 L302 |
| MyOS2:184:U184-01 | 维持技术待证 | 维持技术待证 | 374 / 464 | 189 | OD184 L1088–1098 /new_technical_gaps/0，D222 L303 |
| MyOS2:184:U184-02 | 维持技术待证 | 维持技术待证 | 375 / 465 | 190 | OD184 L1099–1109 /new_technical_gaps/1，D222 L304 |
| MyOS2:184:U184-03 | 维持技术待证 | 维持技术待证 | 376 / 466 | 191 | OD184 L1110–1120 /new_technical_gaps/2，D222 L305 |
| MyOS2:185:U185-01 | 维持技术待证 | 维持技术待证 | 377 / 467 | 192 | OD185 L1869–1892 /new_technical_gaps/0，D222 L306 |
| MyOS2:185:U185-02 | 维持技术待证 | 维持技术待证 | 378 / 468 | 193 | OD185 L1893–1908 /new_technical_gaps/1，D222 L307 |
| MyOS2:186:U186-01 | 维持技术待证 | 维持技术待证 | 379 / 469 | 194 | OD186 L3733–3748 /new_technical_gaps/0，D222 L308 |
| MyOS2:186:U186-02 | 维持技术待证 | 维持技术待证 | 380 / 470 | 195 | OD186 L3749–3764 /new_technical_gaps/1，D222 L309 |
| MyOS2:186:U186-03 | 维持技术待证 | 维持技术待证 | 381 / 471 | 196 | OD186 L3765–3781 /new_technical_gaps/2，D222 L310 |
| MyOS2:187:U187-01 | 维持技术待证 | 维持技术待证 | 382 / 472 | 197 | OD187 L908–923 /new_technical_gaps/0，D222 L311 |
| MyOS2:187:U187-02 | 维持技术待证 | 维持技术待证 | 383 / 473 | 198 | OD187 L924–939 /new_technical_gaps/1，D222 L312 |
| MyOS2:188:U188-01 | 维持技术待证 | 维持技术待证 | 384 / 474 | 199 | OD188 L930–940 /new_technical_gaps/0，D222 L313 |
| MyOS2:188:U188-02 | 维持技术待证 | 维持技术待证 | 385 / 475 | 200 | OD188 L941–951 /new_technical_gaps/1，D222 L314 |
| MyOS2:189:U189-01 | 维持技术待证 | 维持技术待证 | 386 / 476 | 201 | OD189 L2126–2160 /new_technical_gaps/0，D222 L315 |
| MyOS2:189:U189-02 | 维持技术待证 | 维持技术待证 | 387 / 477 | 202 | OD189 L2161–2189 /new_technical_gaps/1，D222 L316 |
| MyOS2:190:U190-01 | 维持技术待证 | 维持技术待证 | 388 / 478 | 203 | OD190 L913–928 /new_technical_gaps/0，D222 L317 |
| MyOS2:190:U190-02 | 维持技术待证 | 维持技术待证 | 389 / 479 | 204 | OD190 L929–943 /new_technical_gaps/1，D222 L318 |
| MyOS2:191:U191-01 | 维持技术待证 | 维持技术待证 | 390 / 480 | 205 | OD191 L1920–1936 /new_technical_gaps/0，D222 L319 |
| MyOS2:191:U191-02 | 维持技术待证 | 维持技术待证 | 391 / 481 | 206 | OD191 L1937–1951 /new_technical_gaps/1，D222 L320 |
| MyOS2:192:U192-01 | 维持技术待证 | 维持技术待证 | 392 / 482 | 207 | OD192 L3353–3399 /new_technical_gaps/0，D222 L321 |
| MyOS2:192:U192-02 | 维持技术待证 | 维持技术待证 | 393 / 483 | 208 | OD192 L3400–3434 /new_technical_gaps/1，D222 L322 |
| MyOS2:193:U193-01 | 维持技术待证 | 维持技术待证 | 394 / 484 | 209 | OD193 L266–266 /new_technical_gaps/0，D222 L323 |
| MyOS2:194:U194-01 | 维持技术待证 | 维持技术待证 | 395 / 485 | 210 | OD194 L315–315 /new_technical_gaps/0，D222 L324 |
| MyOS2:195:U195-01 | 维持技术待证 | 维持技术待证 | 396 / 486 | 211 | OD195 L233–233 /new_technical_gaps/0，D222 L325 |
| MyOS2:196:U196-01 | 维持技术待证 | 维持技术待证 | 397 / 487 | 212 | OD196 L175–175 /new_technical_gaps/0，D222 L326 |
| MyOS2:197:U197-01 | 维持技术待证 | 维持技术待证 | 398 / 488 | 213 | OD197 L252–252 /new_technical_gaps/0，D222 L327 |
| MyOS2:198:U198-01 | 维持技术待证 | 维持技术待证 | 399 / 489 | 214 | OD198 L418–418 /new_technical_gaps/0，D222 L328 |
| MyOS2:199:U199-01 | 维持技术待证 | 维持技术待证 | 400 / 490 | 215 | OD199 L170–170 /new_technical_gaps/0，D222 L329 |
| MyOS2:200:U200-01 | 维持技术待证 | 维持技术待证 | 401 / 491 | 216 | OD200 L166–166 /new_technical_gaps/0，D222 L330 |
| MyOS2:201:U201-01 | 维持技术待证 | 维持技术待证 | 402 / 492 | 217 | OD201 L174–174 /new_technical_gaps/0，D222 L331 |
| MyOS2:202:U202-01 | 维持技术待证 | 维持技术待证 | 403 / 493 | 218 | OD202 L148–148 /new_technical_gaps/0，D222 L332 |
| MyOS2:203:U203-01 | 维持技术待证 | 维持技术待证 | 404 / 494 | 219 | OD203 L152–152 /new_technical_gaps/0，D222 L333 |
| MyOS2:204:U204-01 | 维持技术待证 | 维持技术待证 | 405 / 495 | 220 | OD204 L158–158 /new_technical_gaps/0，D222 L334 |
| MyOS2:205:U205-01 | 维持技术待证 | 维持技术待证 | 406 / 496 | 221 | OD205 L167–167 /new_technical_gaps/0，D222 L335 |
| MyOS2:206:U206-01 | 维持技术待证 | 维持技术待证 | 407 / 497 | 222 | OD206 L683–683 /new_technical_gaps/0，D222 L336 |
| MyOS2:207:U207-01 | 维持技术待证 | 维持技术待证 | 408 / 498 | 223 | OD207 L1209–1328 /new_technical_gaps/0，D222 L337 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-01 | 维持已闭 | 维持已闭 | 409 / 499 | 224 | D221 L171–171，3ee211b4aaf1 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-02 | 维持已闭 | 维持已闭 | 410 / 500 | 225 | D221 L172–172，291399c48c05 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-03 | 维持已闭 | 维持已闭 | 411 / 501 | 226 | D221 L173–173，9823814d5278 |
| MyOS2:208:U208-01 | 维持技术待证 | 维持技术待证 | 412 / 502 | 227 | OD208 L5841–5841 /history_records/129，D222 L338 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-01 | 维持已闭 | 维持已闭 | 413 / 503 | 228 | D221 L175–175，62f8ef6dc286 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-02 | 维持已闭 | 维持已闭 | 414 / 504 | 229 | D221 L176–176，f5d4b429d7d9 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-03 | 维持已闭 | 维持已闭 | 415 / 505 | 230 | D221 L177–177，c4b8ee4e252c |
| MyOS2:209:U209-01 | 维持技术待证 | 维持技术待证 | 416 / 506 | 231 | OD209 L1210–1210 /new_technical_gaps/0，D222 L339 |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-01 | 维持已闭 | 维持已闭 | 417 / 507 | 232 | D221 L179–179，59a639e8c301 |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-02 | 维持已闭 | 维持已闭 | 418 / 508 | 233 | D221 L180–180，07a83a0b678b |
| MyOS2:210:U210-01 | 维持技术待证 | 维持技术待证 | 419 / 509 | 234 | OD210 L187–187 /new_technical_gaps/0，D222 L340 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-01 | 维持已闭 | 维持已闭 | 420 / 510 | 235 | D221 L182–182，ec8d5f54e6b2 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-02 | 维持已闭 | 维持已闭 | 421 / 511 | 236 | D221 L183–183，a690bdde0fe6 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-03 | 维持已闭 | 维持已闭 | 422 / 512 | 237 | D221 L184–184，14814ab263ce |
| MyOS2:211:U211-01 | 维持技术待证 | 维持技术待证 | 423 / 513 | 238 | OD211 L201–201 /new_technical_gap，D222 L341 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-01 | 维持已闭 | 维持已闭 | 424 / 514 | 239 | D221 L186–186，86dd6976a4d1 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-02 | 维持已闭 | 维持已闭 | 425 / 515 | 240 | D221 L187–187，2a63c8c9ef45 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-03 | 维持已闭 | 维持已闭 | 426 / 516 | 241 | D221 L188–188，74c7799eb8d2 |
| MyOS2:212:U212-01 | 维持技术待证 | 维持技术待证 | 427 / 517 | 242 | OD212 L505–505 /new_technical_gap，D222 L342 |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-01 | 维持已闭 | 维持已闭 | 428 / 518 | 243 | D221 L190–190，b7e7762b098e |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-02 | 维持已闭 | 维持已闭 | 429 / 519 | 244 | D221 L191–191，ba49f621ab31 |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-03 | 维持已闭 | 维持已闭 | 430 / 520 | 245 | D221 L192–192，72b52b9d392f |
| MyOS2:213:U213-01 | 维持技术待证 | 维持技术待证 | 431 / 521 | 246 | OD213 L1976–1976 /new_technical_gap，D222 L343 |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-01 | 维持已闭 | 维持已闭 | 432 / 522 | 247 | D221 L194–194，5c0963c78f74 |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-02 | 维持已闭 | 维持已闭 | 433 / 523 | 248 | D221 L195–195，e9d839d5b3dc |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-03 | 维持已闭 | 维持已闭 | 434 / 524 | 249 | D221 L196–196，b9357311a567 |
| MyOS2:214:U214-01 | 维持技术待证 | 维持技术待证 | 435 / 525 | 250 | OD214 L3200–3200 /new_technical_gap/gates，D222 L344 |
| CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-01 | 维持已闭 | 维持已闭 | 436 / 526 | 251 | D221 L198–198，2b18242f7db5 |
| CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-02 | 维持已闭 | 维持已闭 | 437 / 527 | 252 | D221 L199–199，dfcc82ca243e |
| MyOS2:215:U215-01 | 维持技术待证 | 维持技术待证 | 438 / 528 | 253 | D215 L4917–4917 /new_technical_gap/gate，D222 L345 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-01 | 维持已闭 | 维持已闭 | 439 / 529 | 254 | D221 L201–201，418f834bb413 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-02 | 维持已闭 | 维持已闭 | 440 / 530 | 255 | D221 L202–202，ad238dcf3d4e |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-03 | 维持已闭 | 维持已闭 | 441 / 531 | 256 | D221 L203–203，5f07b58cf7bc |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-04 | 维持已闭 | 维持已闭 | 442 / 532 | 257 | D221 L204–204，b988305f2c11 |
| MyOS2:216:U216-01 | 维持技术待证 | 维持技术待证 | 443 / 533 | 258 | D216 L3735–3735 /new_technical_gap，D222 L346 |
| CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-01 | 维持已闭 | 维持已闭 | 444 / 534 | 259 | D221 L206–206，8c9a5eb0698b |
| CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-02 | 维持已闭 | 维持已闭 | 445 / 535 | 260 | D221 L207–207，1a5694fdab64 |
| MyOS2:217:U217-01 | 维持技术待证 | 维持技术待证 | 446 / 536 | 261 | D217 L117–117 /new_technical_gap，D222 L347 |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-01 | 维持已闭 | 维持已闭 | 447 / 537 | 262 | D221 L209–209，7824a7739e39 |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-02 | 维持已闭 | 维持已闭 | 448 / 538 | 263 | D221 L210–210，7aca2e8f57a8 |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-03 | 维持已闭 | 维持已闭 | 449 / 539 | 264 | D221 L211–211，50ff7c4f1986 |
| MyOS2:218:U218-01 | 维持技术待证 | 维持技术待证 | 450 / 540 | 265 | D218 L461–461 /new_technical_gap，D222 L348 |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-01 | 维持已闭 | 维持已闭 | 451 / 541 | 266 | D221 L213–213，22dda6e51687 |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-02 | 维持已闭 | 维持已闭 | 452 / 542 | 267 | D221 L214–214，6af16a33afdc |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-03 | 维持已闭 | 维持已闭 | 453 / 543 | 268 | D221 L215–215，91f67896251c |
| MyOS2:219:U219-01 | 维持技术待证 | 维持技术待证 | 454 / 544 | 269 | D219 L469–469 /new_technical_gap，D222 L349 |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-01 | 维持已闭 | 维持已闭 | 455 / 545 | 270 | D221 L217–217，108854eafdf6 |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-02 | 维持已闭 | 维持已闭 | 456 / 546 | 271 | D221 L218–218，a0c37f2d2f32 |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-03 | 维持已闭 | 维持已闭 | 457 / 547 | 272 | D221 L219–219，6d230592a8ca |
| MyOS2:220:U220-01 | 维持技术待证 | 维持技术待证 | 458 / 548 | 273 | D220 L118–118 /new_technical_gap，D222 L350 |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-01 | 维持已闭 | 本次签闭 | 459 / 549 | 274 | D221 L221–221，6e9138a8c480 |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-02 | 维持已闭 | 本次签闭 | 460 / 550 | 275 | D221 L222–222，3619ddc378b9 |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-03 | 维持已闭 | 本次签闭 | 461 / 551 | 276 | D221 L223–223，4fcefb966a81 |
| MyOS2:221:U221-01 | 维持技术待证 | 本批新增技术待证 | 462 / 552 | 277 | D221 L302–302 /new_technical_gap，D222 L351 |
| CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221::R221-01 | 本次签闭 | 本批新增开放文档 | 463 / 553 | 278 | 本审 R221-01 的双图分层改述及六组转录 |
| CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221::R221-02 | 本次签闭 | 本批新增开放文档 | 464 / 554 | 279 | 本审 R221-02 的原时标及六笔覆盖凭据 |
| MyOS2:222:U222-01 | 本批新增技术待证 | 本批作者首登 | — | 367 | D222 /new_technical_gap，L361–366 六见证 |
| CORE-KERNEL-PCI-FUNCTION-COORDINATES-222::R222-01 | 本批新增开放文档 | 本席首登 | — | 本审 | C3 的 actual_source_lines 混入 P L143–145，见本审具体原行 |

## 边界及计量

P1 对六个成品、具名原稿及公开摘要实测私有绝对路径和连续 40 位十六进制命中为零。P2/P6 六窗如上。P3 核四 ref 及历史 master 的提交类型，time 与实时 master 的 options_flags L41、panic L79 两个 Blob 和行短摘要均相同，分别为 6019436417ad / cbbe2a0a6613、2e9d5b195559 / fbc05cdd7f27。历史 master 对应 L40、L79 的 Blob 为 69f129d529fe、a66882bf491d，行摘要 c507a180ec1d、274d8814828a。启动引句逐字对实时 master conventions L6。 [TF L41](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L41) [TP L79](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/debug/panic.c#L79) [HF L40](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/scripts/options_flags.cmake#L40) [HP L79](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/debug/panic.c#L79) [CM L6](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/agent-workspace/conventions.md#L6)

P4 在指定导航树 lead@0de5284423b3、exec@9810123f7254 做区分大小写的整词文件检索，PCI_CONF1_ADDRESS、Print_PCIHDR、Write_PCI_Config 均为 0/0，Read_PCI_Config 为 0/5（182 的五件），pci_conf1_read 为 1/1（同一旧导航卡）。P5 使用合同给定 C 模型，P7 按原门保留 72 项，P8 在后继增量内补正。P9 的文档适用项已核定义与行窗、实际分支、引句、外源和运行措辞，9、10 无代码或补丁对象，12 无降级项。P10 对象为 Markdown、YAML、DOT 静态文本。P11 仅借 182、217 作题源定位。P12 的范围为八案、每图 64 格、六个当前八格样本、两项旧补正。完整本地 P9、项目运行、预处理、编译、Graphviz、VM、实机和真实 I/O 均为 NOT_RUN。 [C292 L194–200](https://github.com/08822407d/MyOS2/blob/2fd93f4a9be7/agent-workspace/lead/MYOS2-LEAD-002/292-kernel-pci-function-coordinates-contract.md#L194-L200) [C292 L339–344](https://github.com/08822407d/MyOS2/blob/2fd93f4a9be7/agent-workspace/lead/MYOS2-LEAD-002/292-kernel-pci-function-coordinates-contract.md#L339-L344) [M L98–104](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/MANIFEST.md#L98-L104)

P13 以本人署前的原生计量样本为准，零起 469，UTC 2026-12-20T12:17:48.437Z，事件短摘要 8e9c812d2e1f。累计输入 6990473（含缓存 6610625），输出 40126（含推理 4980），合计 7030599 token。样本范围最高单次输入 233898，原生报告上下文窗 258400。账户实收、跨席去重与真实驻留峰值未测。

## 固定来源索引

下表列本席据以核定来源、原签、行窗与具名记录的对象身份。原行用途及含 LF 摘要见上述各表及六件各自的 source_ranges。归档包成员的计量对象是各成员原字节。获准本机凭据仅列业务名称和内容摘要。

| 别名 | 来源路径或凭据 | 固定版本 | B/LF/TAB | Blob 短12 | SHA-256 短12 |
| --- | --- | --- | --- | --- | --- |
| M | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/MANIFEST.md | bff88e261b48 | 62892/106/0 | 012203e8b80a | e2b979c17322 |
| T | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/kernel-pci-function-coordinates.md | bff88e261b48 | 66424/121/0 | d6e8602050a0 | 0af89f58e774 |
| A | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/facts-and-boundaries.yaml | bff88e261b48 | 145214/127/0 | 642f76e88940 | f235588adbd2 |
| B | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/kernel-pci-function-coordinates-paths.dot | bff88e261b48 | 165296/151/0 | fe7ea4bbb351 | 7b4f37855df5 |
| D | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/deferred-findings.yaml | bff88e261b48 | 866918/369/0 | 6162a2c185ce | 0bf61f3694bb |
| E | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/evidence.md | bff88e261b48 | 168198/225/15 | 032353405d6c | 67d388a6f604 |
| G01 | agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md | 2fd93f4a9be7 | 90690/610/0 | ddc6117ded77 | 199d80aca4e3 |
| G02 | agent-workspace/README.md | 2fd93f4a9be7 | 4893/52/0 | 1deef3891013 | 3eacc59b473a |
| G03 | agent-workspace/conventions.md | 2fd93f4a9be7 | 6041/63/0 | ca21465d1319 | 78cf52c177ed |
| G04 | agent-workspace/tasks/00-gpt-task-protocol-v2.md | 2fd93f4a9be7 | 10239/117/0 | ebb0e304cf48 | 3a38f239f4a8 |
| G05 | agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md | 2fd93f4a9be7 | 9294/108/0 | 4d22d565ab9e | 87611ad53e68 |
| G06 | agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md | 2fd93f4a9be7 | 3542/41/0 | a0156f00594d | 9fbdaf9a174b |
| G07 | agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md | 2fd93f4a9be7 | 3392/45/0 | 9a8b0d039cef | 3c4665950f27 |
| G08 | agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md | 2fd93f4a9be7 | 6281/79/0 | 2dd70d822b3b | a60f26834a71 |
| G09 | agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md | 2fd93f4a9be7 | 6476/68/0 | 3b92828411e5 | 4170527390d2 |
| G10 | agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md | 2fd93f4a9be7 | 4821/58/0 | ae8f04daa248 | e2f8e1ad062d |
| G11 | agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md | 2fd93f4a9be7 | 5479/65/0 | c84b0e04c524 | 256e51a561a5 |
| G12 | agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md | 2fd93f4a9be7 | 7060/68/0 | a66d24912f6f | 94610f2cbccc |
| G13 | agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md | 2fd93f4a9be7 | 15159/140/0 | 9ad1f8667620 | b48ecd092860 |
| G14 | agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md | 2fd93f4a9be7 | 4714/59/0 | 5f2b12f75534 | 078c013e797e |
| G15 | agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md | 2fd93f4a9be7 | 10466/67/0 | 56dddd4d796d | 15df133f06ce |
| G16 | agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md | 2fd93f4a9be7 | 14981/122/0 | 968a986742bb | 5663f6a293fe |
| G17 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/06-independent-design/49-common-guidance-1.1-r10.359-release.md | 016ab9422da4 | 3703/17/0 | 5118bd5f0696 | 747381e11a89 |
| G18 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/04-pack.md | 590e4eb16508 | 8179/35/0 | adf45318ba17 | d93ef66c34dc |
| G19 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/05-distribution.md | 590e4eb16508 | 4787/33/0 | a2ba14792c3d | 2895ff5b585b |
| G20 | current/behavior-guidance-entry.md | b234c6c91a2e | 5777/49/0 | 881fd8c1076e | b6f90a7ded46 |
| G21 | agent-guidance/model-registry.md | b234c6c91a2e | 18054/94/0 | 0924de22a54d | d028276fd654 |
| G22 | README.md | 273f02080353 | 9030/44/0 | 03e50b9c9723 | 6470d9888f7e |
| G23 | commands/receive-mnemosyne-handoff.md | 273f02080353 | 5563/86/0 | 4db4a5ceaaff | 27c9c8ae49f3 |
| G24 | current/human-approved-spec.md | 273f02080353 | 26857/272/0 | 058bdbbe3ccb | 6565dda20b88 |
| G25 | notes/registries/project-research-display-name-registry-v0.1.md | 273f02080353 | 58846/595/0 | 725d789916fb | 44623fc0b5cd |
| G26 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/07-review-kit.tar.gz · README.md | 590e4eb16508 | 2607/19/0 | 674f0eddb672 | 2022395d8ee4 |
| G27 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/07-review-kit.tar.gz · archive/agent-guidance/norm-candidates/README.md | 590e4eb16508 | 7073/94/0 | bf1aa1bcdd26 | 8a04c2610fe0 |
| G28 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/07-review-kit.tar.gz · FULL-RULES.md | 590e4eb16508 | 103946/572/0 | f418cf329390 | c875594cc212 |
| C292 | agent-workspace/lead/MYOS2-LEAD-002/292-kernel-pci-function-coordinates-contract.md | 2fd93f4a9be7 | 90401/484/0 | 07697a8febaa | 2cc0622c606f |
| AD221 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221-review.md | 2fd93f4a9be7 | 80930/562/0 | 263cbabaad1c | e645cd2bb246 |
| K221 | agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-20-folio-extent-geometry221-reviewed-pci-function-coordinates222.md | 2fd93f4a9be7 | 12280/181/0 | c62632b95ffb | b0395a1f3045 |
| BIND | 222 EXEC-82 原生绑定派单 | 具名本机原笔 | 655/17/0 | 7fe9719fa73b | 6b55f7f97f41 |
| OWNER | X17 原处授权及后决登记 | 具名本机原笔 | 2766/54/0 | 3ee01b14a7ec | 8634d134f8c5 |
| READ28 | 222 EXEC-82 本人 28 项 13 段接收读账 | 具名本机原笔 | 19448/699/0 | 0adad354391b | 841d3639a9b1 |
| G00 | 222 EXEC-82 首次 G00 | 具名本机原笔 | 4865/255/0 | 53b7f340cd8b | 0d1b6f42fdcf |
| RELEASE | 221 裁定与合同 292 同轮发表回读 | 具名本机原笔 | 4576/249/0 | 998196587e64 | 28b6a992e122 |
| FIRST222 | 222 EXEC-82 新技术门首次本机登记 | 具名本机原笔 | 1984/1/0 | 714db0b3038f | 73c78b7e8fe1 |
| C182 | agent-workspace/lead/MYOS2-LEAD-002/252-kernel-pci-class-dispatch-contract.md | 0de5284423b3 | 41953/367/0 | c52b3fdee126 | 1d1782880b42 |
| C217 | agent-workspace/lead/MYOS2-LEAD-002/287-kernel-pci-header-fields-contract.md | 0de5284423b3 | 53800/368/0 | dc995d8c48d3 | 71b935743999 |
| PRO | agent-workspace/tasks/00-gpt-task-protocol-v2.md | 2fd93f4a9be7 | 10239/117/0 | ebb0e304cf48 | 3a38f239f4a8 |
| CM | agent-workspace/conventions.md | 265f8a5a04cd | 6041/63/0 | ca21465d1319 | 78cf52c177ed |
| RETRY | agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md | 2fd93f4a9be7 | 6281/79/0 | 2dd70d822b3b | a60f26834a71 |
| TF | mykernel/scripts/options_flags.cmake | a039d9803ade | 2658/84/87 | 6019436417ad | 67d64e8ae02f |
| TP | mykernel/debug/panic.c | a039d9803ade | 6472/213/210 | 2e9d5b195559 | 08104a5fa836 |
| DF | mykernel/scripts/options_flags.cmake | 265f8a5a04cd | 2658/84/87 | 6019436417ad | 67d64e8ae02f |
| DP | mykernel/debug/panic.c | 265f8a5a04cd | 6472/213/210 | 2e9d5b195559 | 08104a5fa836 |
| HF | mykernel/scripts/options_flags.cmake | e8e60cd19540 | 2546/78/83 | 69f129d529fe | fb42dce04a4a |
| HP | mykernel/debug/panic.c | e8e60cd19540 | 6476/213/210 | a66882bf491d | 45f2862ffa29 |
| D216 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/deferred-findings.yaml | d4b4805b5cd6 | 2152991/3771/0 | cbb2c3667c7d | 72272935a77f |
| AD216 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-LIST-RANGE-DEQUEUE-216-review.md | fb4ade2a42e6 | 42797/477/0 | 5d0b2f18055f | 4a9b0044ed38 |
| D217 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/deferred-findings.yaml | aac6ed240413 | 514834/127/0 | 522770f17858 | c3314f23ade2 |
| AD217 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-HEADER-FIELDS-217-review.md | 9f65da6ac127 | 45670/470/0 | 9121304edeb8 | da68b0cb4214 |
| D218 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-mode-attrs-218/deferred-findings.yaml | de0a3519c60a | 392099/462/0 | 34dcb3a025d1 | 97c844b52a87 |
| AD218 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-MODE-ATTRS-218-review.md | 4efb1ded810c | 46482/496/0 | 436d056b89aa | b7edced5fecf |
| D219 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/deferred-findings.yaml | 10f03c00a907 | 230627/469/0 | 299336a5d1dc | 5a34a8435425 |
| AD219 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-UID-GID-PROJECTIONS-219-review.md | 4b8a76aaa23b | 51617/432/0 | f2c41e3637b9 | a7a79ac7fb59 |
| D220 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/deferred-findings.yaml | b66fb134d84a | 172681/118/0 | 43586e51f037 | 94222f59b7f4 |
| AD220 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-NICE-PRIORITY-SCALES-220-review.md | 0de5284423b3 | 60123/557/0 | 64be0b268f72 | 8367dae23244 |
| D221 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/deferred-findings.yaml | 9810123f7254 | 563231/303/0 | 1e92fd7efea2 | d35909090da6 |
| H | mykernel/arch/x86_64/myos/MineOS_PCI.h | a039d9803ade | 1703/77/99 | 2196214e9d7c | 018d336147b5 |
| Y | mykernel/include/linux/kernel/asm-generic/int-ll64.h | a039d9803ade | 906/41/79 | 101d49bbd30f | e169e4f1c4f8 |
| UY | mykernel/include/uapi/asm-generic/int-ll64.h | a039d9803ade | 874/38/53 | 14802a5ae5f4 | 99eec9bd74a3 |
| S | mykernel/arch/x86_64/myos/MineOS_PCI.c | a039d9803ade | 8235/224/299 | 94adb94f7e6f | db477a34d249 |
| KH | mykernel/include/linux/kernel/kernel.h | a039d9803ade | 17837/509/801 | 427f61c87a95 | 39a5d0d62d98 |
| P | mykernel/drivers/pci/probe.c | a039d9803ade | 8664/301/389 | e808a2e9aa98 | 95278ad0ab1f |
| V | mykernel/lib/printf/vsprintf.c | a039d9803ade | 92585/3612/4950 | 7a3786ed49c0 | 606edffe22ef |
| HEX | mykernel/lib/digit/hexdump.c | a039d9803ade | 8661/295/291 | 44e5a2adf92a | fa603e5ca8fd |
| X | mykernel/arch/x86_64/pci/direct.c | a039d9803ade | 7251/328/277 | 53d75938617a | e5a72f016dd2 |
| ERR | mykernel/include/uapi/asm-generic/errno-base.h | a039d9803ade | 1665/42/176 | 8705e60aee51 | 14ba3fde1b5a |
| BOP | mykernel/arch/x86_64/insns/bitops_arch.h | a039d9803ade | 12416/492/1635 | 87ae81db82d1 | 40b7d0f4a43e |
| PF | mykernel/mm/page_alloc/page-flags.h | a039d9803ade | 15223/563/1080 | 2f2789b1eee8 | 44c9fd66b4cc |
| PFC | mykernel/mm/page_alloc/page-flags_const.h | a039d9803ade | 8296/217/391 | a16c0843eac8 | 4481ee234da2 |
| PFM | mykernel/mm/page_alloc/page-flags_macro.h | a039d9803ade | 8318/252/1222 | c8d7612fdd55 | 0a549b1debf7 |
| TY | mykernel/include/linux/kernel/types.h | a039d9803ade | 6524/240/521 | ef531baa8317 | 455ddf978d1c |
| M221 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/MANIFEST.md | 9810123f7254 | 45342/100/0 | e8f8b9e1a26f | cc48aae851f8 |
| T221 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/kernel-folio-extent-geometry.md | 9810123f7254 | 45057/112/0 | cf33d4b4e53d | a16e2417f244 |
| SCK221 | 221 EXEC-81 成品自检 | 具名本机原笔 | 25261/1280/0 | 0ac4d121a8b6 | 13dbe4211b46 |
| HBACK221 | 221 EXEC-81 候选交回 | 具名本机原笔 | 1837/28/0 | ad7e1c888f88 | 686a4d006690 |
| OBJECT221 | 221 X17 发表对象核对 | 具名本机原笔 | 1850/54/0 | 8b4514a3eee3 | f63e595493a9 |
| PUB221 | 221 X17 执行发表 G04 | 具名本机原笔 | 4544/247/0 | cd258d26aa4c | 4d649d5c32d3 |
| AG04221 | 221 EXEC-81 本人发表后 G04 | 具名本机原笔 | 3863/124/0 | d233e06722e6 | 8e6903e509d1 |
| STOP221 | 221 EXEC-81 具名停笔 | 具名本机原笔 | 3090/129/0 | e8edff3ac350 | 721f5cf9240f |
| A221 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/facts-and-boundaries.yaml | 9810123f7254 | 125287/119/0 | 5f08177a3a33 | e0b02116baaf |
| B221 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/kernel-folio-extent-geometry-paths.dot | 9810123f7254 | 143830/144/0 | 3c87759a4c1f | 58c2f45e2faa |
| OD174 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/deferred-findings.yaml | b1399c949365 | 3411/84/0 | c81b9a45724b | 398b6196d06c |
| OD175 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/deferred-findings.yaml | 3221fd6694e9 | 19412/562/0 | a66a6c581707 | 5ecce74e398f |
| OD176 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/deferred-findings.yaml | bebc77514916 | 16324/511/0 | 77c1375c5c4a | 28dcd06f772c |
| OD177 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-integer-rounding-177/deferred-findings.yaml | b96fa017a84c | 25375/901/0 | 49c4f06742a6 | f79eb0bea32a |
| OD178 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bit-rotation-sign-extension-178/deferred-findings.yaml | 44222d7c168a | 27938/952/0 | c55110b0bba0 | e3422e41eb11 |
| OD179 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/deferred-findings.yaml | 6ffe327fdab7 | 27675/833/0 | 0366cee79d7c | 1aa7483a310e |
| OD180 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/deferred-findings.yaml | 341c0ed276d6 | 16136/568/0 | 441fb44a45b7 | f493b3e6e9e5 |
| OD181 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-device-number-fields-181/deferred-findings.yaml | f604678d9ef1 | 31409/904/0 | 3dc3a8a1770b | aa103613d1de |
| OD182 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/deferred-findings.yaml | 792c5000c8c5 | 33042/821/0 | e4507e5d6c53 | cc9d65f15dd7 |
| OD183 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/deferred-findings.yaml | e6afac9fce0a | 35447/783/0 | e9a32ec83af6 | f90cf6343285 |
| OD184 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/deferred-findings.yaml | 2c5f2b3a0c4c | 47082/1135/0 | 54639bb4ce70 | ecb6348da76a |
| OD185 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/deferred-findings.yaml | 3e453ef865ee | 62106/1921/0 | b0868cf01fcd | ac18921c7d91 |
| OD186 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/deferred-findings.yaml | a920ec4d1014 | 113657/3794/0 | 56094b21993c | f10fc78cfaee |
| OD187 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/deferred-findings.yaml | c7ec472fb901 | 43125/951/0 | 9e1ff679245e | ccc0bdf06a36 |
| OD188 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/deferred-findings.yaml | 40460128d004 | 45338/955/0 | a7234c53395b | 40c213b784e2 |
| OD189 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/deferred-findings.yaml | e8a607809191 | 81932/2201/0 | cbf9e9cb4833 | 9a332a0f31e3 |
| OD190 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/deferred-findings.yaml | 06c13a4e7176 | 82973/945/0 | d96df92b3c61 | 4c0e6b702b99 |
| OD191 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/deferred-findings.yaml | bca848e9ff22 | 111371/1953/0 | d4d815625f1d | e15fc8599a69 |
| OD192 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/deferred-findings.yaml | 5d728b2a17cd | 156313/3443/0 | 58841c9fb573 | b01ced01cebc |
| OD193 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/deferred-findings.yaml | 6d5a42f56122 | 82024/266/0 | f88a0a4333ba | 63c4238d7a8d |
| OD194 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/deferred-findings.yaml | 1c334a46913b | 72021/315/0 | f7244bcd63b3 | e1bf4828b866 |
| OD195 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/deferred-findings.yaml | 5609a30d6b6b | 95214/233/0 | cf9118a9a75f | 920039973601 |
| OD196 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/deferred-findings.yaml | c1f4a50dcee0 | 68588/175/0 | 6a73a3eb70f8 | b2bebf2b1a83 |
| OD197 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/deferred-findings.yaml | cc6afad68774 | 132481/252/0 | 76c29ce79ada | 0a54c8e9ff91 |
| OD198 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/deferred-findings.yaml | b726e21576be | 100922/418/0 | 2e987252e037 | fea5f53d413e |
| OD199 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-cache-settings-199/deferred-findings.yaml | e0e958f2f59d | 148153/170/0 | 7ec8b1f35322 | 638b82133d74 |
| OD200 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/deferred-findings.yaml | 1e3cea1b4afd | 67022/166/0 | beebd5fe6c80 | 6668aecdfb02 |
| OD201 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-count-page-orders-201/deferred-findings.yaml | 98129d5da5ed | 55956/174/0 | 3275c3664b30 | 54578677248f |
| OD202 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/deferred-findings.yaml | 477102a8ac40 | 78317/149/0 | 92c677039d6b | 2c80d3477f0d |
| OD203 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/deferred-findings.yaml | a057d8d960e4 | 124323/152/0 | c5be26050255 | 24636fd04f4a |
| OD204 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/deferred-findings.yaml | 37f4f7283f87 | 121409/159/0 | 0c80e8b70623 | 0ac02c128bf1 |
| OD205 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/deferred-findings.yaml | 8a36a195b4bd | 198741/167/0 | 5c86e7df9055 | 617f39ab4f3c |
| OD206 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fs-type-registry-206/deferred-findings.yaml | f0a53e9be8cc | 405453/692/0 | 82d096df3a93 | 18777c307309 |
| OD207 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/deferred-findings.yaml | b95a7b943914 | 588021/1328/0 | 52d13a9cc2a1 | 1e38ed4e0226 |
| OD208 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/deferred-findings.yaml | 00c3e397cfe8 | 364172/5850/0 | b57b7087955b | dda1739f0f24 |
| OD209 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/deferred-findings.yaml | c1aa06f3db5c | 519924/1210/0 | 688599f4a9fc | 8272de7c57d6 |
| OD210 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/deferred-findings.yaml | 70ec23a6e021 | 834185/187/0 | e92eca9bbbae | 88d0507a6ab3 |
| OD211 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/deferred-findings.yaml | 65bdd0f9361d | 919946/201/0 | d9c39d4bd39f | 7614e8786fd1 |
| OD212 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/deferred-findings.yaml | 3c125777367a | 789007/505/0 | 929aa725b8da | 94b0e5417ead |
| OD213 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/deferred-findings.yaml | ec37b2660cd3 | 586728/1976/0 | 9353dd80a875 | f3fd0791c6dc |
| OD214 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/deferred-findings.yaml | ab5082b86f47 | 922839/3213/0 | 44c196272970 | 11a17f1313d4 |
| D215 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/deferred-findings.yaml | db74f81d30f9 | 1721828/4930/0 | a7db623e07f0 | 57a495c5ff25 |
| E221 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/evidence.md | 9810123f7254 | 160517/245/32 | 501b03d2de16 | 76279175b641 |

独审签署　MYOS2-LEAD-002-CODEX-REVIEW-222　01a29356-b07e-7b93-a524-53bd4e871786　gpt-6.2-astra / max　UNATTESTED　2026-12-20T20:17:57.450+08:00（上海）。
