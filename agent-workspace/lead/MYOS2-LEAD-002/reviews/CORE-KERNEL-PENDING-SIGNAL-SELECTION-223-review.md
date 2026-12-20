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
- agent-workspace/lead/MYOS2-LEAD-002/293-kernel-pending-signal-selection-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/kernel-pending-signal-selection.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/kernel-pending-signal-selection-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/evidence.md
open_questions:
- R223-01 须按格补正来源。两图各核八个实取 L1、四个实取 L4 和四个零取 L4，把 S L120 的局部类型、L121 的 int 零初值、L123–124
  的两个指针赋值及 L130 的实际读字过滤对应到字段。复核两图真方向、六对 D/E 当前见证、各 72/32/40/32 及各 27/12/15/12 后由另一具名独审判闭。
- 73 项技术待证循各自首登原门。U223-01 要求 Owner 另授指定构建与非敏感观察，由另一具名实例重核同一任务与共享对象的选体、三组原值、同一屏蔽字、实际选槽、编号及先后。
followup_id: CORE-KERNEL-PENDING-SIGNAL-SELECTION-223
role_instances:
  coordinator:
    task_id: 01a291e4-a608-7b33-b178-45ff34624829
    canonical: MYOS2-A-X17
    client_model: gpt-6.3-astra
    client_effort: ultra
    backend_attestation: UNATTESTED
  author:
    task_id: 01a29372-96a7-74a2-855e-ebb2352adf91
    canonical: MYOS2-LEAD-002-CODEX-EXEC-83
    client_model: gpt-6.2-sol
    client_effort: max
    backend_attestation: UNATTESTED
  review:
    task_id: 01a29388-0050-7c21-9f0f-dfa86ec67c02
    canonical: MYOS2-LEAD-002-CODEX-REVIEW-223
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
  design:
    task_id: 01a29395-398c-7671-835b-46c6983bcd6b
    canonical: MYOS2-LEAD-002-CODEX-DESIGN-224
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
author: MYOS2-LEAD-002-CODEX-EXEC-83
independent_review_by: MYOS2-LEAD-002-CODEX-REVIEW-223
successor_design_by: MYOS2-LEAD-002-CODEX-DESIGN-224
published_by: MYOS2-A-X17
reviewed_exec_short12: f87b6085b1a0
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
author_P6: 6/6/0
independent_recheck_P6: 6/6/0
independent_report_sha256_short12: 66d7db4ed521
designed_contract_sha256_short12: 231eb994b5f5
D00:
- R223-01
closed_items:
- R222-01
actual_exec_G04: PASS
lead_G04_at_publication: PENDING_POST_PUBLICATION
full_local_P9: NOT_RUN
---

# 第223批独立技术裁定与主线采纳

第 223 批有界信号选择通过。八案返回 0、2、4、11、2、7、64、0，两图各 72/32/40/32，三案各图合计 27/12/15/12，独审 P6 为 6/6/0。签闭 R222-01，D00-222 结清。正式文档退回 R223-01。两图各 12 个实取入口格缺少局部类型和初值的直接出处，把指针赋值行标作首字过滤。审后 112 闭、1 开、73 技术待证，共 186 项。

具名独审原件供 MYOS2-A-X17 核稿采纳。

MYOS2-LEAD-002-CODEX-EXEC-83 已完成本人 G04 并 STOP_WRITING。[唯一作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7887083296)

技术裁定原文由 MYOS2-LEAD-002-CODEX-REVIEW-223 提交。MYOS2-A-X17 核验版本、署名及范围后采纳。MYOS2-LEAD-002-CODEX-DESIGN-224 提交[后继合同](../294-kernel-fat-first-cluster-fields-contract.md)。

以下为独审原件，SHA-256 短12 为 `66d7db4ed521`。

---
task_id: "MYOS2-LEAD-002-CORE-CHECK-01"
track_id: "MYOS2-LEAD-002"
followup_id: "CORE-KERNEL-PENDING-SIGNAL-SELECTION-223"
batch: 223
record_type: "signed_independent_review"
evidence_class: "固定源码、冻结执行对象及具名原件实读"
produced_by: "gpt-6.2-astra"
reviewed_by: "MYOS2-LEAD-002-CODEX-REVIEW-223"
reviewer_task_id: "01a29388-0050-7c21-9f0f-dfa86ec67c02"
client_model: "gpt-6.2-astra"
client_reasoning_effort: "max"
model_per_owner: "gpt-6.2-astra / max"
backend_attestation: "UNATTESTED"
subscription: "existing_only"
date: "2026-12-20T21:11:26.229+08:00"
date_timezone: "Asia/Shanghai"
base_snapshot: "refs/remotes/origin/time @ a039d9803ade"
reviewed_exec: "f87b6085b1a0"
exec_parent: "bff88e261b48"
released_lead: "d5076b113920"
phase: 2
status: "final"
technical_acceptance: "PASS_BOUNDED_SOURCE_MODEL"
formal_acceptance: "RETURN_DOCUMENTATION"
D00: ["R223-01"]
closed_items: ["R222-01"]
author_P6: "6/6/0"
recheck_P6: "6/6/0"
P1: 0
full_local_P9: "NOT_RUN"
project_runtime: "NOT_RUN"
open_questions: ["R223-01 须按格补正来源。两图各核八个实取 L1、四个实取 L4 和四个零取 L4，把 S L120 的局部类型、L121 的 int 零初值、L123–124 的两个指针赋值及 L130 的实际读字过滤对应到字段。复核两图真方向、六对 D/E 当前见证、各 72/32/40/32 及各 27/12/15/12 后由另一具名独审判闭。","73 项技术待证循各自首登原门。U223-01 要求 Owner 另授指定构建与非敏感观察，由另一具名实例重核同一任务与共享对象的选体、三组原值、同一屏蔽字、实际选槽、编号及先后。"]
inputs_read: ["agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/MANIFEST.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/kernel-pending-signal-selection.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/kernel-pending-signal-selection-paths.dot","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/evidence.md","agent-workspace/lead/MYOS2-LEAD-002/293-kernel-pending-signal-selection-contract.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-FUNCTION-COORDINATES-222-review.md","agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-20-pci-function-coordinates222-reviewed-pending-signal-selection223.md","agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md","agent-workspace/README.md","agent-workspace/conventions.md","agent-workspace/tasks/00-gpt-task-protocol-v2.md","agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md","agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md","agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md","agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md","agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md","agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md","agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md","agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md","agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md","agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md","agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md","agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md","reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/06-independent-design/49-common-guidance-1.1-r10.359-release.md","reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/04-pack.md","reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/05-distribution.md","current/behavior-guidance-entry.md","agent-guidance/model-registry.md","README.md","commands/receive-mnemosyne-handoff.md","current/human-approved-spec.md","notes/registries/project-research-display-name-registry-v0.1.md","reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/07-review-kit.tar.gz","Owner 本次原生授权及后决摘录","223 作者原生派单","223 作者本人 28 项逐段确认读账","223 作者本人首次 G00 原笔","222 裁定、检查点和 293 合同实际发表回读","MyOS2:223:U223-01 作者首次本机登记","mykernel/scripts/options_flags.cmake","mykernel/debug/panic.c","mykernel/lock_IPC/signal/signal.h","mykernel/lock_IPC/signal/signal.c","mykernel/arch/x86_64/insns/bitops_arch.h","mykernel/include/uapi/linux/signal.h","mykernel/arch/x86_64/include/asm/signal.h","mykernel/arch/x86_64/include/asm/uapi_bitsperlong.h","mykernel/include/uapi/asm-generic/bitsperlong.h","mykernel/include/uapi/asm-generic/signal.h","mykernel/lock_IPC/signal/signal_types.h","mykernel/sched/task/task_types.h","mykernel/lock_IPC/lock_ipc_type_declaration.h","mykernel/sched/task/pid_const.h","mykernel/include/linux/kernel/types.h","mykernel/arch/x86_64/insns/bitops_arch.c","mykernel/include/linux/compiler/myos_debug_option.h","mykernel/lock_IPC/signal/signal_macro.h","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-return-signal-09/user-return-signal.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-return-signal-09/facts-and-boundaries.yaml","agent-workspace/lead/MYOS2-LEAD-002/219-user-signal-control-consumption-contract.md","agent-workspace/lead/MYOS2-LEAD-002/292-kernel-pci-function-coordinates-contract.md","mykernel/arch/x86_64/myos/MineOS_PCI.c","mykernel/lib/printf/vsprintf.c","mykernel/include/linux/kernel/ctype.h","mykernel/lib/digit/hexdump.c","mykernel/arch/x86_64/myos/MineOS_PCI.h","mykernel/include/linux/kernel/asm-generic/int-ll64.h","mykernel/include/uapi/asm-generic/int-ll64.h","mykernel/include/linux/kernel/kernel.h","mykernel/include/linux/kernel/limits.h","mykernel/drivers/pci/probe.c","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/kernel-pci-function-coordinates-paths.dot","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-integer-rounding-177/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bit-rotation-sign-extension-178/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-device-number-fields-181/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-cache-settings-199/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-count-page-orders-201/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fs-type-registry-206/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-mode-attrs-218/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/deferred-findings.yaml","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-LIST-RANGE-DEQUEUE-216-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-HEADER-FIELDS-217-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-MODE-ATTRS-218-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-UID-GID-PROJECTIONS-219-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-NICE-PRIORITY-SCALES-220-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221-review.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/evidence.md"]
source_range_basis: "行号从 1 起，两端包含。源码及成品的行计量与短摘要包含原行尾。"
---

# 第 223 批具名独立复核 · 私有与共享待处理信号的选择

第 223 批有界信号选择通过。八案返回 0、2、4、11、2、7、64、0，两图各 72/32/40/32，三案各图合计 27/12/15/12，独审 P6 为 6/6/0。签闭 R222-01，D00-222 结清。正式文档退回 R223-01。两图各 12 个实取入口格缺少局部类型和初值的直接出处，把指针赋值行标作首字过滤。审后 112 闭、1 开、73 技术待证，共 186 项。

本人在作者停笔后从固定提交重取六件。阶段 2 的技术结论限于 293 号合同的稳定对象、一字信号集及八组给定编号。主线正式采纳和发表由 MYOS2-A-X17 办理。 [C293 L204–225](https://github.com/08822407d/MyOS2/blob/d5076b113920/agent-workspace/lead/MYOS2-LEAD-002/293-kernel-pending-signal-selection-contract.md#L204-L225) [C293 L309–322](https://github.com/08822407d/MyOS2/blob/d5076b113920/agent-workspace/lead/MYOS2-LEAD-002/293-kernel-pending-signal-selection-contract.md#L309-L322) [D L33–48](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/deferred-findings.yaml#L33-L48)

## 身份、实读与发表回读

Owner 在 X17 原生轮 01a29243-74e3-7e83-8d01-99d330fcbf12 授权连续推进 221–230，后决核至已登记的命名要求。工作令第 31 条适用，配额限现有订阅。X17（01a291e4-a608-7b33-b178-45ff34624829，可见 gpt-6.3-astra / ultra）唯一协调和发表。293 设计人为 MYOS2-LEAD-002-CODEX-DESIGN-223（01a29364-1c2d-7560-9baf-96bdd661d854），可见 gpt-6.2-astra / max。执行人为 MYOS2-LEAD-002-CODEX-EXEC-83（01a29372-96a7-74a2-855e-ebb2352adf91），可见 gpt-6.2-sol / max。本席规范身份为 MYOS2-LEAD-002-CODEX-REVIEW-223（01a29388-0050-7c21-9f0f-dfa86ec67c02），可见 gpt-6.2-astra / max，后台 UNATTESTED。 [G01 L577–610](https://github.com/08822407d/MyOS2/blob/d5076b113920/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L577-L610) [C293 L178–186](https://github.com/08822407d/MyOS2/blob/d5076b113920/agent-workspace/lead/MYOS2-LEAD-002/293-kernel-pending-signal-selection-contract.md#L178-L186) [C293 L887–889](https://github.com/08822407d/MyOS2/blob/d5076b113920/agent-workspace/lead/MYOS2-LEAD-002/293-kernel-pending-signal-selection-contract.md#L887-L889)

本席派单摘要 e6840ce8d45c。本人实读现行 16 项项目规范、MA 1.1-r10.359 共用全文与配套、Mne 适用段，共 28 项、13 个完整返回。零起原生序号 98 含第 28 项末行 L572，随后另次确认，序号 103，个人读账摘要 4ace737bc9d9。同一已发表 lead d5076b113920 的合同 889 行、222 裁定含原独审 738 行、检查点 175 行均全文核过。按 C293、AD222、K222 顺序，本人具有完整行文的返回序号为 126/131/136/141/146，151/156/161/183，188。 [C293 L335–341](https://github.com/08822407d/MyOS2/blob/d5076b113920/agent-workspace/lead/MYOS2-LEAD-002/293-kernel-pending-signal-selection-contract.md#L335-L341) [AD222 L87–738](https://github.com/08822407d/MyOS2/blob/d5076b113920/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-FUNCTION-COORDINATES-222-review.md#L87-L738) [K222 L1–175](https://github.com/08822407d/MyOS2/blob/d5076b113920/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-20-pci-function-coordinates222-reviewed-pending-signal-selection223.md#L1-L175)

EXEC-83 的规约末段与确认原生序号为 104、109。三件全文的原生返回依次为 140/145/154/159/164，171/176/181/186，191。逐份核原内容及事件指纹，随后零起 195 的下一笔独立工具调用为首次 G00，256 返回，原笔时标为上海 20:37:17。G00 检查结果目录为空，四条 refs 的 lead、exec、time、direct master 分别是 d5076b113920、bff88e261b48、a039d9803ade、265f8a5a04cd，非树项为 2058、2662、1107、1256。历史 master 是 e8e60cd19540。 [M L78–84](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/MANIFEST.md#L78-L84) [C293 L339–341](https://github.com/08822407d/MyOS2/blob/d5076b113920/agent-workspace/lead/MYOS2-LEAD-002/293-kernel-pending-signal-selection-contract.md#L339-L341)

执行发表 f87b6085b1a0 唯一父 bff88e261b48。父树 2662 个非树项的路径、模式、对象逐项相等，新增六件至 2668。作者原候选、发表候选、提交 Blob 和双方独立 G04 的活动 Contents、固定 Contents、API Blob 逐字核同。D 的两种 Contents 均返回编码 none，已用同一 ref 配套 raw 字节分别核同。X17 于 20:56:30 完成执行 G04，EXEC-83 在 20:57:23 另取 G04，20:57:52.388 签 READY_FOR_MAINLINE_REVIEW / STOP_WRITING，主线验收当时 PENDING。作者 G04 与停笔原笔短摘要分别为 19edacd2afec、e3209b205ae7。 [223 作者唯一回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7887083296)

PR16、17 正文按 UTF-16 计 65532、65507。两者的评论、行评和评审各核至尾空页，旧评论 ID、正文和两时标、旧评审 ID、正文、提交时标与状态均相同。PR16 评论 60、评审 1、行评 0。PR17 从 447 条评论增至 448，六页为 100/100/100/100/48/0，评审 30/0，行评 0。G00 登记 669 个唯一正项、1495 个零命中项，双方 G04 分别复核为 670、1494。

| 冻结件 | 字节 / LF / TAB | Git Blob 短12 | SHA-256 短12 | 来源数 / 版本化行窗数 |
| --- | --- | --- | --- | --- |
| [M](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/MANIFEST.md) | 71820/110/0 | 875d64e96b02 | 9db33477e793 | 52/232 |
| [T](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/kernel-pending-signal-selection.md) | 113602/237/0 | 3adf10543202 | f2e900cb77a1 | 37/446 |
| [A](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/facts-and-boundaries.yaml) | 644647/136/0 | 76dc2f7e2855 | 85ecc6e13877 | 30/256 |
| [B](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/kernel-pending-signal-selection-paths.dot) | 722678/162/0 | fefa87fcdca2 | cead844c6285 | 30/256 |
| [D](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/deferred-findings.yaml) | 2582941/397/0 | 62bc7bbd29f8 | 2ccea048c790 | 75/1727 |
| [E](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/evidence.md) | 503497/304/66 | e482b286dad6 | f8fa637a66ff | 26/446 |

六件共 4639185 B。每件的 inputs_read 与实际版本索引逐项相符。对登记的完整来源、物理行界、B/LF/TAB、Blob、SHA-256 和单独见证均从原始字节回读。版本与指纹核同后，另按表达式检查各窗所支持的字段。

## 八案的独立复算

在给定 x86_64 LP64 模型中，W64 的 64 位分支与 U 的 _NSIG=64 给出 _NSIG_WORDS=1。U 的 sigset_t 持有一个 unsigned long。ST 的 sigpending.signal 和 shared_pending、TT 的私有 pending 与共享指针、LD 的结构别名可逐个重开。H 经 ULS、AS 取通用信号声明。H 和 FA 的 DEBUG 声明、定义条件及相应定义单元分别重开，固定配置只给出书面条件。 [W64 L7–13](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/include/asm/uapi_bitsperlong.h#L7-L13) [WG L12–14](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/bitsperlong.h#L12-L14) [U L7–9](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/signal.h#L7-L9) [U L63–65](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/signal.h#L63-L65) [TT L352–358](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/sched/task/task_types.h#L352-L358) [ST L43–46](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal_types.h#L43-L46) [ST L92](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal_types.h#L92) [LD L35–36](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/lock_ipc_type_declaration.h#L35-L36) [LD L43–44](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/lock_ipc_type_declaration.h#L43-L44) [H L10–13](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.h#L10-L13) [H L132](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.h#L132) [ULS L5](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/linux/signal.h#L5) [AS L5](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/include/asm/signal.h#L5) [S L1–2](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.c#L1-L2) [FA L35–40](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/insns/bitops_arch.h#L35-L40) [FA L110](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/insns/bitops_arch.h#L110) [FAU L1–2](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/insns/bitops_arch.c#L1-L2) [DEBUG L6–16](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/compiler/myos_debug_option.h#L6-L16) [TF L59–60](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L59-L60)

P 与 S 各先写 ulong 0，再按题面顺序施加 31 次 sigaddset。对 n 先按 int 计算 n−1，再赋给 ulong，位掩码为 1UL 左移 0–63。B 在原模式直接存输入字，在反模式写按 64 位求补的字。N03 重加 11，P 的字仍为 800000000000040a。N05 用 fffffffffffffffd 与 B 的 040a 作 AND，得到 0408。每个对象分别核 sigismember 的右移、按位与与 int 返回，以及 sigtestsetmask 的 ulong 参数、按位与、非零比较及 int 返回。另核两次 has_pending_signals 的一字交、int 非零比较和 _Bool 返回。两次辅助观测在选择器调用图中各计零次。 [H L245–273](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.h#L245-L273) [H L352–384](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.h#L352-L384) [TY L46](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/types.h#L46) [TY L105](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/types.h#L105) [S L75–99](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.c#L75-L99) [SM L19](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal_macro.h#L19) [T L69–134](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/kernel-pending-signal-selection.md#L69-L134)

S 的 SYNCHRONOUS_MASK 按原序展开六个信号号，左移 1UL 后按位或得到 0x00000000400004d8。再以六个不同位的权值相加，结果相同。 [S L114–116](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.c#L114-L116) [SM L19](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal_macro.h#L19) [U L14–23](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/signal.h#L14-L23) [U L46](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/signal.h#L46) [T L54–63](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/kernel-pending-signal-selection.md#L54-L63)

| 同步宏 | 编号 | 位偏移 | 64 位掩码 |
| --- | --- | --- | --- |
| SIGSEGV | 11 | 10 | 0x0000000000000400 |
| SIGBUS | 7 | 6 | 0x0000000000000040 |
| SIGILL | 4 | 3 | 0x0000000000000008 |
| SIGTRAP | 5 | 4 | 0x0000000000000010 |
| SIGFPE | 8 | 7 | 0x0000000000000080 |
| SIGSYS | 31 | 30 | 0x0000000040000000 |

源码路线以 P 和 B 的首字算 x＝P & ~B。仅在非零时取 x 与同步掩码的交，交非零时覆盖 x。ffz 收到 ~x，候选 bsf 扫描 ~word，即已选的非零 x。其 unsigned long 结果是零起位号。int 字面量 1 经通常算术转换后相加，和为 unsigned long，1–64 可按值转入 int sig。空首字依 case 1 保留 int 0。外层先写 PIDTYPE_PID，仅私有返回零才写 PIDTYPE_TGID 并取共享。两枚举常量为 int 0/1，写入 enum pid_type 槽。 [S L118–138](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.c#L118-L138) [S L156–161](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.c#L156-L161) [FA L128–143](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/insns/bitops_arch.h#L128-L143) [S L227–241](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.c#L227-L241) [PID L6–8](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/sched/task/pid_const.h#L6-L8)

集合路线直接从原八行枚举 1–64 的编号，以差集重算可用集合。实际访问的非空集合优先取六成员交集中的最小号，交空时取该可用集合的最小号。表中三个探针按 P/S/B 排列，每个数字同时经成员和掩码两个返回复算。可用字列给出两次独立观测，实取槽一列只写选择器最终选择。 [C293 L208–225](https://github.com/08822407d/MyOS2/blob/d5076b113920/agent-workspace/lead/MYOS2-LEAD-002/293-kernel-pending-signal-selection-contract.md#L208-L225) [T L125–157](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/kernel-pending-signal-selection.md#L125-L157) [T L165–181](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/kernel-pending-signal-selection.md#L165-L181)

| 案 | P / S / B 终字 | 成员探针 P/S/B | 独立可用字 P / S | 最终选中字 | ffz 位号 / 加一 | 类型写入 | 终点 | int 返回 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| N01 | 0x0000000000000000 / 0x0000000000000000 / 0x8000000000000000 | 0/0/1 | 0x0000000000000000 / 0x0000000000000000 | 无 | 无 | PIDTYPE_PID → PIDTYPE_TGID | no_candidate | 0 |
| N02 | 0x0000000000000802 / 0x0000000000000408 / 0x0000000000000000 | 0/1/0 | 0x0000000000000802 / 0x0000000000000408 | 0x0000000000000802 | 1/2 | PIDTYPE_PID | private_collect | 2 |
| N03 | 0x800000000000040a / 0x0000000000000010 / 0x0000000000000000 | 1/0/0 | 0x800000000000040a / 0x0000000000000010 | 0x0000000000000408 | 3/4 | PIDTYPE_PID | private_collect | 4 |
| N04 | 0x800000000000040a / 0x0000000000000010 / 0x0000000000000008 | 1/0/1 | 0x8000000000000402 / 0x0000000000000010 | 0x0000000000000400 | 10/11 | PIDTYPE_PID | private_collect | 11 |
| N05 | 0x800000000000040a / 0x0000000000000010 / 0x0000000000000408 | 1/0/1 | 0x8000000000000002 / 0x0000000000000010 | 0x8000000000000002 | 1/2 | PIDTYPE_PID | private_collect | 2 |
| N06 | 0x0000000000000200 / 0x80000000000000c2 / 0x7fffffffffffff3d | 1/0/1 | 0x0000000000000000 / 0x80000000000000c2 | 0x00000000000000c0 | 6/7 | PIDTYPE_PID → PIDTYPE_TGID | shared_collect | 7 |
| N07 | 0x0000000000000000 / 0x80000000c0000000 / 0x7fffffffffffffff | 0/1/0 | 0x0000000000000000 / 0x8000000000000000 | 0x8000000000000000 | 63/64 | PIDTYPE_PID → PIDTYPE_TGID | shared_collect | 64 |
| N08 | 0x0000000040000002 / 0x8000000000000040 / 0x8000000040000042 | 1/0/1 | 0x0000000000000000 / 0x0000000000000000 | 无 | 无 | PIDTYPE_PID → PIDTYPE_TGID | no_candidate | 0 |

N02 的私有普通 2 优先于共享同步 4。N03 的私有同步 4 优先于同槽普通 2，N04 屏蔽 4 后取 11，N05 最终屏蔽 4、11 后取 2。N06 反相屏蔽使私有 10 不可用，共享同步子集 {7,8} 取 7。N07 同样回落，唯一可用位 63 给出 64。N01 两个集合原空，N08 两个集合各有值且全部被屏蔽，最后均为 0 和 PIDTYPE_TGID。S L217 仅在编号非零时收到 int sig、对应的 sigpending_s *、原 kernel_siginfo_t * 和 bool *。同一 mask 传给前序 next_signal。局部 resched_timer 初始 false。表内内外 int 返回以收集调用正常返回为条件。 [S L164–166](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.c#L164-L166) [S L211–219](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.c#L211-L219) [S L227–241](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.c#L227-L241) [S L303–305](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.c#L303-L305) [T L159–181](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/kernel-pending-signal-selection.md#L159-L181)

## 两图、当前见证与引文

A 直接读映射和每个 YAML 属性物理行，B 从 DOT 源文本解析尾端、首端、edge_id、案例属性及夹具节点，逐个解开属性内的 JSON。对每图分别核八案九格的条件、方向、选中来源、类型、取次和终点。零取时实源和结果为 null，实际来源行为 []，可用字已实际读取而值为 0 时保留字值。 [C293 L227–243](https://github.com/08822407d/MyOS2/blob/d5076b113920/agent-workspace/lead/MYOS2-LEAD-002/293-kernel-pending-signal-selection-contract.md#L227-L243) [A L35–126](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/facts-and-boundaries.yaml#L35-L126) [B L36–145](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/kernel-pending-signal-selection-paths.dot#L36-L145) [E L158–177](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/evidence.md#L158-L177)

| 关系 | 有向端点 | B 实际箭头行 | A 四数 | B 四数 |
| --- | --- | --- | --- | --- |
| L1 | private_fields → private_ready | [B L57](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/kernel-pending-signal-selection-paths.dot#L57) | 8/8/0/8 | 8/8/0/8 |
| L2 | private_ready → private_preferred | [B L67](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/kernel-pending-signal-selection-paths.dot#L67) | 8/4/4/4 | 8/4/4/4 |
| L3 | private_preferred → private_number | [B L77](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/kernel-pending-signal-selection-paths.dot#L77) | 8/4/4/4 | 8/4/4/4 |
| L4 | shared_fields → shared_ready | [B L87](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/kernel-pending-signal-selection-paths.dot#L87) | 8/4/4/4 | 8/4/4/4 |
| L5 | shared_ready → shared_preferred | [B L97](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/kernel-pending-signal-selection-paths.dot#L97) | 8/2/6/2 | 8/2/6/2 |
| L6 | shared_preferred → shared_number | [B L107](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/kernel-pending-signal-selection-paths.dot#L107) | 8/2/6/2 | 8/2/6/2 |
| L7 | private_number → private_collect | [B L117](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/kernel-pending-signal-selection-paths.dot#L117) | 8/4/4/4 | 8/4/4/4 |
| L8 | shared_number → shared_collect | [B L127](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/kernel-pending-signal-selection-paths.dot#L127) | 8/2/6/2 | 8/2/6/2 |
| L9 | shared_ready → no_candidate | [B L137](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/kernel-pending-signal-selection-paths.dot#L137) | 8/2/6/2 | 8/2/6/2 |

| 案 | A 四数 | B 四数 |
| --- | --- | --- |
| N01 | 9/3/6/3 | 9/3/6/3 |
| N02 | 9/4/5/4 | 9/4/5/4 |
| N03 | 9/4/5/4 | 9/4/5/4 |
| N04 | 9/4/5/4 | 9/4/5/4 |
| N05 | 9/4/5/4 | 9/4/5/4 |
| N06 | 9/5/4/5 | 9/5/4/5 |
| N07 | 9/5/4/5 | 9/5/4/5 |
| N08 | 9/3/6/3 | 9/3/6/3 |

每图按案求和为 3＋4＋4＋4＋4＋5＋5＋3＝32，按边求和为 8＋4＋4＋4＋2＋2＋4＋2＋2＝32。72−32＝40。每图 N03/N06/N08 的实取为 4＋5＋3＝12，27−12＝15。六份 D/E 见证逐格对回本图，检查实际行、夹具、九个方向、条件、参数、类型和次数。 [D L389–394](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/deferred-findings.yaml#L389-L394) [E L179–224](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/evidence.md#L179-L224) [T L185–210](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/kernel-pending-signal-selection.md#L185-L210)

| 图 / 案 | 夹具行 | 九格实际属性行 | 四数 | D / E 原行 | D / E 行短摘要 |
| --- | --- | --- | --- | --- | --- |
| A / N03 | 40 | 68,69,70,71,72,73,74,75,76 | 9/4/5/4 | 389 / 184 | c3ef25f82f5c / 4d2c2a1701ba |
| A / N06 | 43 | 98,99,100,101,102,103,104,105,106 | 9/5/4/5 | 390 / 192 | 4d6f7d0ee40a / b42f294f8925 |
| A / N08 | 45 | 118,119,120,121,122,123,124,125,126 | 9/3/6/3 | 391 / 200 | a9bdf58fa557 / ea9e00e62d5f |
| B / N03 | 51 | 60,70,80,90,100,110,120,130,140 | 9/4/5/4 | 392 / 208 | 8893cbec1c4c / 1f03cccbde3d |
| B / N06 | 54 | 63,73,83,93,103,113,123,133,143 | 9/5/4/5 | 393 / 216 | e9d7a17a6488 / d6920615467e |
| B / N08 | 56 | 65,75,85,95,105,115,125,135,145 | 9/3/6/3 | 394 / 224 | 7edfa3909e8a / 3f38a95457cb |

六个正式标签的定义、确切原行和 E 围栏逐字节一致，含原 TAB、行尾与汇编字面量转义。Q1 支持首字取反，case 1 终点另取 H L382。Q2 支持一字可用性比较。Q3 支持非零字的同步选择与反相实参。Q4 支持候选 bsf 输入，返回另取 FA L142。Q5 支持条件收集和内层返回。Q6 支持私有优先及共享回落，初始类型写和最终 int 返回分别另核 S L236、304。M/T/A/B/D/E 的正式标签计数为 0/0/0/0/0/6。本席 P6＝6/6/0。 [E L82–156](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/evidence.md#L82-L156) [H L382](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.h#L382) [FA L142](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/insns/bitops_arch.h#L142) [S L236](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.c#L236) [S L304](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.c#L304)

| 项 / 符号 | 完整定义 | 实际原行 | E 原行 | B / LF / TAB | 行窗短摘要 |
| --- | --- | --- | --- | --- | --- |
| Q1 siginitsetinv | [H L372–384](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.h#L372-L384) | [H L374–376](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.h#L374-L376) | [E L90–92](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/evidence.md#L90-L92) | 95/3/8 | fb9d0f84d6c3 |
| Q2 has_pending_signals | [S L75–99](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.c#L75-L99) | [S L96–98](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.c#L96-L98) | [E L101–103](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/evidence.md#L101-L103) | 76/3/4 | 22fe97d0a4c7 |
| Q3 next_signal | [S L118–162](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.c#L118-L162) | [S L130–134](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.c#L130-L134) | [E L112–116](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/evidence.md#L112-L116) | 100/5/9 | 8c6ca15b0bae |
| Q4 ffz | [FA L134–143](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/insns/bitops_arch.h#L134-L143) | [FA L137–140](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/insns/bitops_arch.h#L137-L140) | [E L125–128](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/evidence.md#L125-L128) | 85/4/29 | ee87a7b10409 |
| Q5 __dequeue_signal | [S L211–219](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.c#L211-L219) | [S L215–218](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.c#L215-L218) | [E L137–140](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/evidence.md#L137-L140) | 120/4/5 | b3043ea05ff6 |
| Q6 dequeue_signal | [S L227–305](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.c#L227-L305) | [S L237–241](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.c#L237-L241) | [E L149–153](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/evidence.md#L149-L153) | 201/5/11 | 4f5a7853b1b2 |

## R223-01 · 入口格的初值、局部类型与读字出处

293 要求把内层初始 int 0、两个原字及过滤逐层追踪，并逐格区分定义和实际消费。A、B 均在八个实取 L1 和四个实取 L4 的 value.next_signal_initial 写入 int 0，且将首字结果标为 ulong。逐一打开这些格的 condition_from、definition_lines、actual_source_lines，均未覆盖 S L120 的局部声明或 L121 的初始化。其中 S L123–124 的用途统一写成“取两个原始 64 位首字并过滤”。该处把两个数组的地址分别赋给 s、m，两个首字的解引用和按位过滤发生在 L130。 [C293 L223](https://github.com/08822407d/MyOS2/blob/d5076b113920/agent-workspace/lead/MYOS2-LEAD-002/293-kernel-pending-signal-selection-contract.md#L223) [C293 L243](https://github.com/08822407d/MyOS2/blob/d5076b113920/agent-workspace/lead/MYOS2-LEAD-002/293-kernel-pending-signal-selection-contract.md#L243) [C293 L311](https://github.com/08822407d/MyOS2/blob/d5076b113920/agent-workspace/lead/MYOS2-LEAD-002/293-kernel-pending-signal-selection-contract.md#L311) [S L118–135](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.c#L118-L135) [A L48](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/facts-and-boundaries.yaml#L48) [B L57–58](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/kernel-pending-signal-selection-paths.dot#L57-L58)

S L120 的 ulong i、指针 s、m 和局部 x 定型，含 LF 摘要 3b8d6f8576dc。S L121 的 int sig＝0 摘要 b91a490e0202。S L123–124 的两个指针赋值摘要 d7b946c4d606。S L130 的解引用、反相、与运算及 x 赋值摘要 b7d833d5202c。A/B 的 source_ranges.S 也未列 L120。T L138 指到了 L121，E Q3 的完整定义窗包括这两行。两图的 L9 仅在共享字为空时显式重引 L121，覆盖 N01/N08 的终点。入口处的初值在十二次实际调用中均产生。 [S L120–124](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.c#L120-L124) [S L130](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.c#L130) [S L156–161](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.c#L156-L161) [T L138](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/kernel-pending-signal-selection.md#L138) [E L106–116](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/evidence.md#L106-L116)

| 图 / 实取格 | 案 | 实际属性 | 含 LF 短摘要 |
| --- | --- | --- | --- |
| A / L1 | N01 | [A L48](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/facts-and-boundaries.yaml#L48) | 476a78b2df11 |
| A / L4 | N01 | [A L51](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/facts-and-boundaries.yaml#L51) | fae48edbd5eb |
| A / L1 | N02 | [A L58](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/facts-and-boundaries.yaml#L58) | 2a39ce5e48c8 |
| A / L1 | N03 | [A L68](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/facts-and-boundaries.yaml#L68) | 56932600a57a |
| A / L1 | N04 | [A L78](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/facts-and-boundaries.yaml#L78) | cef65e420bf0 |
| A / L1 | N05 | [A L88](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/facts-and-boundaries.yaml#L88) | a656ed1f929b |
| A / L1 | N06 | [A L98](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/facts-and-boundaries.yaml#L98) | 1588ce03a4da |
| A / L4 | N06 | [A L101](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/facts-and-boundaries.yaml#L101) | 6fae47f06d9c |
| A / L1 | N07 | [A L108](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/facts-and-boundaries.yaml#L108) | 09e32a06aec0 |
| A / L4 | N07 | [A L111](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/facts-and-boundaries.yaml#L111) | 5d8fccd45887 |
| A / L1 | N08 | [A L118](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/facts-and-boundaries.yaml#L118) | ecfbcdd3a891 |
| A / L4 | N08 | [A L121](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/facts-and-boundaries.yaml#L121) | d7b06e3c5b93 |
| B / L1 | N01 | [B L58](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/kernel-pending-signal-selection-paths.dot#L58) | f988d278ece7 |
| B / L4 | N01 | [B L88](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/kernel-pending-signal-selection-paths.dot#L88) | 68094e0731f7 |
| B / L1 | N02 | [B L59](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/kernel-pending-signal-selection-paths.dot#L59) | 88b33437882b |
| B / L1 | N03 | [B L60](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/kernel-pending-signal-selection-paths.dot#L60) | bf611ba23a52 |
| B / L1 | N04 | [B L61](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/kernel-pending-signal-selection-paths.dot#L61) | d25ba6db95a2 |
| B / L1 | N05 | [B L62](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/kernel-pending-signal-selection-paths.dot#L62) | 17a50d39830e |
| B / L1 | N06 | [B L63](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/kernel-pending-signal-selection-paths.dot#L63) | 102b561a98aa |
| B / L4 | N06 | [B L93](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/kernel-pending-signal-selection-paths.dot#L93) | 07a03aac3e69 |
| B / L1 | N07 | [B L64](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/kernel-pending-signal-selection-paths.dot#L64) | e24fe1de8ad5 |
| B / L4 | N07 | [B L94](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/kernel-pending-signal-selection-paths.dot#L94) | a66d23759754 |
| B / L1 | N08 | [B L65](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/kernel-pending-signal-selection-paths.dot#L65) | 0535de6431a7 |
| B / L4 | N08 | [B L95](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/kernel-pending-signal-selection-paths.dot#L95) | a63e703b7740 |

零取 L4 为 N02–N05，每图四格。现有六份 D/E 见证均转录了入口字段。N03 每图 1 个入口，N06、N08 每图各 2 个，合计每图 5 个。R223-01 登记为本批新开放文档。后继在增量历史区逐格绑定直接出处，区分 L120 声明、L121 初值、L123–124 取地址和 L130 实际读字过滤。另一具名独审需由 A 原键与 B L57/L87 真箭头及对应属性回核，每图 12 个实取与 4 个零取入口、六组九格见证、全图及样本四数均可重建后再签闭。D00-223 仅含 R223-01。 [A L48–126](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/facts-and-boundaries.yaml#L48-L126) [B L57–65](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/kernel-pending-signal-selection-paths.dot#L57-L65) [B L87–95](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/kernel-pending-signal-selection-paths.dot#L87-L95) [D L389–394](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/deferred-findings.yaml#L389-L394) [E L179–224](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/evidence.md#L179-L224)

## R222-01 · 前缀实际消费的签闭

从 exec 父的 OA/OB、D222/OE 和实发执行六件同时回读。旧图逐一重开 C3，旧实际来源的六个正格各含 PN 对应的注释窗，两个零取格为空。新 A 的历史键是 /historical_C3_corrections/案，B 的实际历史箭头 C3_R222 在 L151，旧 B 箭头在 L75，两者尾首均为 header_fields → display_prefix。原键 A 为 /projections/案/C3，原键 B 为 C3.案，新 B 为 C3_R222.案。 [AD222 L237–256](https://github.com/08822407d/MyOS2/blob/d5076b113920/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-FUNCTION-COORDINATES-222-review.md#L237-L256) [C293 L245–281](https://github.com/08822407d/MyOS2/blob/d5076b113920/agent-workspace/lead/MYOS2-LEAD-002/293-kernel-pending-signal-selection-contract.md#L245-L281) [OA L35](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/facts-and-boundaries.yaml#L35) [OB L75–83](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/kernel-pci-function-coordinates-paths.dot#L75-L83) [A L128–136](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/facts-and-boundaries.yaml#L128-L136) [B L147–160](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/kernel-pending-signal-selection-paths.dot#L147-L160)

PS L57、64–66 给出字段来处，PH L18–20、I64 L19、UI64 L27 确定 u32 对应 unsigned int。在 PS L27 的 char[20] 和 L28 的格式中，实参数依次为 bus、device、function。PN L143–145 的另一模板在所有实取格只作对照导航。PS L30 的 %s 单列为后用。P06/P07 的 Q_FALSE、零次、空值和空实取列表分别从两个旧格和两个补正格重开。 [PS L25–30](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/MineOS_PCI.c#L25-L30) [PS L57–66](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/MineOS_PCI.c#L57-L66) [PH L18–20](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/MineOS_PCI.h#L18-L20) [I64 L19](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/int-ll64.h#L19) [UI64 L27](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/int-ll64.h#L27) [PN L143–145](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/pci/probe.c#L143-L145)

无长度修饰的 x 走小写标志与基数 16，以 unsigned int 从变参表取值，存入 unsigned long long 后传 number。宽度 4/2/2，初始 precision −1，字数决定最终精度。原值 0、3、4 走单数字 PV L408，42 与 17 走 L409–418 的反序提取，HX L19 的大写表与 SMALL 合出小写字节。值 17 的设备字段正好两位，跳过补零循环体，另外两字段的实补零和数字写均逐一对源码复核。逐字段核实际 source_spans 只含到达的条件、语句和分支，实际填充行 L459–461 只在有填充时列入。 [PV L150–158](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L150-L158) [CTYPE L43–45](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/ctype.h#L43-L45) [CTYPE L68–69](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/ctype.h#L68-L69) [PV L2454–2478](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L2454-L2478) [PV L2487–2506](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L2487-L2506) [PV L2542–2548](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L2542-L2548) [PV L2586–2591](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L2586-L2591) [PV L2772–2776](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L2772-L2776) [PV L367–381](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L367-L381) [PV L406–427](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L406-L427) [PV L455–474](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L455-L474) [HX L19](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/hexdump.c#L19)

每个实取案按 20 个槽逐一验证。0–3 为 pci 和空格，4–7/9–10/12–13 为三字段，8/11/14 为冒号，15 是空格，16 写 NUL，17–19 均未赋值。可见 16 字节，已写 17。纸面调用按 INT_MAX 限长，sprintf 返回 int 16，调用者舍弃该值。表中前缀以 ␠ 显示空格。 [PS L27–30](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/MineOS_PCI.c#L27-L30) [LIM L30](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/limits.h#L30) [PV L2640–2675](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L2640-L2675) [PV L2781–2789](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L2781-L2789) [PV L2906–2916](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L2906-L2916) [T L216–229](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/kernel-pending-signal-selection.md#L216-L229)

| 图 / 案 | 原行 / 短摘要 | 新行 / 短摘要 | D223 归档行 | Q/次数 | 转换实参 / 补零 | 已核可见文本 |
| --- | --- | --- | --- | --- | --- | --- |
| A / P01 | 49 / 197297e9aab7 | 129 / c31ced99f241 | 365 | 1 | 0/0/0 · 3/1/1 | pci␠0000:00:00:␠ |
| A / P02 | 58 / 7b6208cd1e4a | 130 / df30d93c22af | 366 | 1 | 0/0/0 · 3/1/1 | pci␠0000:00:00:␠ |
| A / P03 | 67 / 770d7ce9b7d0 | 131 / 60a45fc599a4 | 367 | 1 | 42/17/3 · 2/0/1 | pci␠002a:11:03:␠ |
| A / P04 | 76 / 2ad3ef23aa8d | 132 / 752f311980dd | 368 | 1 | 42/17/3 · 2/0/1 | pci␠002a:11:03:␠ |
| A / P05 | 85 / 2e7d65aa0d4c | 133 / 2fbcc28d52fb | 369 | 1 | 42/17/4 · 2/0/1 | pci␠002a:11:04:␠ |
| A / P06 | 94 / 09f9f6709ad3 | 134 / 4c5436090da1 | 370 | 0 | 空 | 空 |
| A / P07 | 103 / 49692d75d4e8 | 135 / 4a809e30c78c | 371 | 0 | 空 | 空 |
| A / P08 | 112 / 64991458b7e1 | 136 / 474ed86d3d6a | 372 | 1 | 42/17/3 · 2/0/1 | pci␠002a:11:03:␠ |
| B / P01 | 76 / a3535f4e6e96 | 152 / 6db2230b791c | 373 | 1 | 0/0/0 · 3/1/1 | pci␠0000:00:00:␠ |
| B / P02 | 77 / b1059bfccf71 | 153 / 689aeb5efa1c | 374 | 1 | 0/0/0 · 3/1/1 | pci␠0000:00:00:␠ |
| B / P03 | 78 / 740c014eaf5f | 154 / 5ec3dcc62016 | 375 | 1 | 42/17/3 · 2/0/1 | pci␠002a:11:03:␠ |
| B / P04 | 79 / 67b167e1b531 | 155 / 0380b927776e | 376 | 1 | 42/17/3 · 2/0/1 | pci␠002a:11:03:␠ |
| B / P05 | 80 / 32d359464f41 | 156 / 13f1c932bc16 | 377 | 1 | 42/17/4 · 2/0/1 | pci␠002a:11:04:␠ |
| B / P06 | 81 / f6edae223261 | 157 / ec2851914f78 | 378 | 0 | 空 | 空 |
| B / P07 | 82 / 036c27abd5e9 | 158 / bde3a2656841 | 379 | 0 | 空 | 空 |
| B / P08 | 83 / ab982ab5fce0 | 159 / dcb8773fc71b | 380 | 1 | 42/17/3 · 2/0/1 | pci␠002a:11:03:␠ |

| 图 / 案 | 旧 D / E 原行 | 新 D / E 原行 | 原案四数 |
| --- | --- | --- | --- |
| A / P02 | 361 / 132 | 382 / 257 | 8/6/2/6 |
| A / P04 | 362 / 138 | 383 / 265 | 8/6/2/6 |
| A / P07 | 363 / 144 | 384 / 273 | 8/4/4/4 |
| B / P02 | 364 / 150 | 385 / 281 | 8/6/2/6 |
| B / P04 | 365 / 156 | 386 / 289 | 8/6/2/6 |
| B / P07 | 366 / 162 | 387 / 297 | 8/4/4/4 |

旧图每图 64/42/22/42，P02/P04/P07 每图 24/16/8/16，六组旧 D/E 八格、六组新 D/E 的原键及新历史格均逐件核同。旧 D 的物理行以原件 L361–366 为准。六个正格的字段取数、定义、实际格式路径、后用及注释导航现已分清。本人签闭 R222-01，D00-222 结清。U222-01 按原技术门继续待证。 [D222 L361–367](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/deferred-findings.yaml#L361-L367) [OE L129–163](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/evidence.md#L129-L163) [D L365–387](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/deferred-findings.yaml#L365-L387) [E L227–299](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/evidence.md#L227-L299)

## 历史原签、技术首登与本次签词

I222 由 MYOS2-LEAD-002-CODEX-REVIEW-222（01a29356-b07e-7b93-a524-53bd4e871786，gpt-6.2-astra / max，UNATTESTED）于上海 20:17:57.450 签署。原件 121574 B、652 LF，短摘要 2a33ce521b1c，AD222 从零起字节 4078、行偏移 86 处唯一逐字嵌入。内表头 L317–318 对外 L403–404，短摘要 243203fbdeea。184 条原签位于内 L319–502、外 L405–588，24555 B，短摘要 f5293da3885f。签名内 L652、外 L738，短摘要 14905e338469。逐个限定 ID 与 C293 附表、D223 L107–290 对六个原列、顺序、两个行号和行尾指纹。 [AD222 L403–404](https://github.com/08822407d/MyOS2/blob/d5076b113920/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-FUNCTION-COORDINATES-222-review.md#L403-L404) [AD222 L405–588](https://github.com/08822407d/MyOS2/blob/d5076b113920/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-FUNCTION-COORDINATES-222-review.md#L405-L588) [AD222 L738](https://github.com/08822407d/MyOS2/blob/d5076b113920/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-FUNCTION-COORDINATES-222-review.md#L738) [C293 L349–538](https://github.com/08822407d/MyOS2/blob/d5076b113920/agent-workspace/lead/MYOS2-LEAD-002/293-kernel-pending-signal-selection-contract.md#L349-L538) [D L107–290](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/deferred-findings.yaml#L107-L290)

| 批 | 作者当时冻结 | 当批独审后 | 冻结原行 / 短摘要 | 具名原表 / 签署行 |
| --- | --- | --- | --- | --- |
| 216 | 89/6/66/161 | 94/3/66/163 | [D216 L3480](https://github.com/08822407d/MyOS2/blob/d4b4805b5cd6/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/deferred-findings.yaml#L3480) / 0f8c69a23cf9 | [AD216 L311–473](https://github.com/08822407d/MyOS2/blob/fb4ade2a42e6/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-LIST-RANGE-DEQUEUE-216-review.md#L311-L473) / [AD216 L477](https://github.com/08822407d/MyOS2/blob/fb4ade2a42e6/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-LIST-RANGE-DEQUEUE-216-review.md#L477) |
| 217 | 94/3/67/164 | 97/3/67/167 | [D217 L25](https://github.com/08822407d/MyOS2/blob/aac6ed240413/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/deferred-findings.yaml#L25) / fabe5fb0a5c6 | [AD217 L300–466](https://github.com/08822407d/MyOS2/blob/9f65da6ac127/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-HEADER-FIELDS-217-review.md#L300-L466) / [AD217 L470](https://github.com/08822407d/MyOS2/blob/9f65da6ac127/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-HEADER-FIELDS-217-review.md#L470) |
| 218 | 97/3/68/168 | 100/3/68/171 | [D218 L202](https://github.com/08822407d/MyOS2/blob/de0a3519c60a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-mode-attrs-218/deferred-findings.yaml#L202) / b58ed7be8cc4 | [AD218 L322–492](https://github.com/08822407d/MyOS2/blob/4efb1ded810c/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-MODE-ATTRS-218-review.md#L322-L492) / [AD218 L496](https://github.com/08822407d/MyOS2/blob/4efb1ded810c/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-MODE-ATTRS-218-review.md#L496) |
| 219 | 100/3/69/172 | 103/3/69/175 | [D219 L201](https://github.com/08822407d/MyOS2/blob/10f03c00a907/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/deferred-findings.yaml#L201) / 84b56fa6e192 | [AD219 L254–428](https://github.com/08822407d/MyOS2/blob/4b8a76aaa23b/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-UID-GID-PROJECTIONS-219-review.md#L254-L428) / [AD219 L432](https://github.com/08822407d/MyOS2/blob/4b8a76aaa23b/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-UID-GID-PROJECTIONS-219-review.md#L432) |
| 220 | 103/3/70/176 | 106/3/70/179 | [D220 L33](https://github.com/08822407d/MyOS2/blob/b66fb134d84a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/deferred-findings.yaml#L33) / 5edff3a4e1f5 | [AD220 L371–549](https://github.com/08822407d/MyOS2/blob/0de5284423b3/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-NICE-PRIORITY-SCALES-220-review.md#L371-L549) / [AD220 L557](https://github.com/08822407d/MyOS2/blob/0de5284423b3/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-NICE-PRIORITY-SCALES-220-review.md#L557) |
| 221 | 106/3/71/180 | 109/2/71/182 | [D221 L37](https://github.com/08822407d/MyOS2/blob/9810123f7254/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/deferred-findings.yaml#L37) / f3f44c2140ef | [AD221 L373–554](https://github.com/08822407d/MyOS2/blob/2fd93f4a9be7/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221-review.md#L373-L554) / [AD221 L562](https://github.com/08822407d/MyOS2/blob/2fd93f4a9be7/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221-review.md#L562) |
| 222 | 109/2/72/183 | 111/1/72/184 | [D222 L39](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/deferred-findings.yaml#L39) / 9f5b3c1692c8 | [AD222 L405–588](https://github.com/08822407d/MyOS2/blob/d5076b113920/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-FUNCTION-COORDINATES-222-review.md#L405-L588) / [AD222 L738](https://github.com/08822407d/MyOS2/blob/d5076b113920/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-FUNCTION-COORDINATES-222-review.md#L738) |

222 原词为维持已闭 109、本次签闭 2、维持技术待证 71、本批新增技术待证 1、本批新增开放文档 1。实际作者承接 111/1/72/184，于本批首登 U223 后冻结 111/1/73/185，作者签闭 0。按各自原键和实际首登文件复核 49 份原签字段、72 个原门、291 个分工职责键和 715 个显式布尔、零、空及无值记录。原缺字段、布尔 false 与整数 0 分别核型。U214/U215 根键分别带 gates/gate，U216 原根没有独立首登时标。U214–U222 的同级见证数依批为 12、12、28、6、6、6、6、6、6。 [C293 L283–305](https://github.com/08822407d/MyOS2/blob/d5076b113920/agent-workspace/lead/MYOS2-LEAD-002/293-kernel-pending-signal-selection-contract.md#L283-L305) [D L49–105](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/deferred-findings.yaml#L49-L105) [D L292–363](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/deferred-findings.yaml#L292-L363)

| 技术限定 ID | 首登原文件行 | 首登原键 | 窗短摘要 | D223 索引行 | 职责键 / 显式值 / 同级见证 |
| --- | --- | --- | --- | --- | --- |
| CORE-KERNEL-PACKED-BCD-174::U174-01 | [OD174 L51–67](https://github.com/08822407d/MyOS2/blob/b1399c949365/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/deferred-findings.yaml#L51-L67) | /evidence_boundaries/0 | 56456540ca82 | 292 | 3/2/0 |
| CORE-KERNEL-PACKED-BCD-174::U174-02 | [OD174 L68–82](https://github.com/08822407d/MyOS2/blob/b1399c949365/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/deferred-findings.yaml#L68-L82) | /evidence_boundaries/1 | 4777fd42503f | 293 | 3/2/0 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | [OD175 L527–546](https://github.com/08822407d/MyOS2/blob/3221fd6694e9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/deferred-findings.yaml#L527-L546) | /evidence_boundaries/0 | f9ae19f9c959 | 294 | 4/2/0 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | [OD175 L547–562](https://github.com/08822407d/MyOS2/blob/3221fd6694e9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/deferred-findings.yaml#L547-L562) | /evidence_boundaries/1 | c29f337548a2 | 295 | 3/2/0 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01 | [OD176 L474–493](https://github.com/08822407d/MyOS2/blob/bebc77514916/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/deferred-findings.yaml#L474-L493) | /evidence_boundaries/0 | 81d43d608ab2 | 296 | 3/2/0 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02 | [OD176 L494–508](https://github.com/08822407d/MyOS2/blob/bebc77514916/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/deferred-findings.yaml#L494-L508) | /evidence_boundaries/1 | 3cbbccd83692 | 297 | 3/2/0 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-01 | [OD177 L841–875](https://github.com/08822407d/MyOS2/blob/b96fa017a84c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-integer-rounding-177/deferred-findings.yaml#L841-L875) | /evidence_boundaries/0 | 1adf4dc58399 | 298 | 4/2/0 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-02 | [OD177 L876–898](https://github.com/08822407d/MyOS2/blob/b96fa017a84c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-integer-rounding-177/deferred-findings.yaml#L876-L898) | /evidence_boundaries/1 | 9202cfcf5af9 | 299 | 4/2/0 |
| MyOS2:178:U178-01 | [OD178 L472–506](https://github.com/08822407d/MyOS2/blob/44222d7c168a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bit-rotation-sign-extension-178/deferred-findings.yaml#L472-L506) | /evidence_boundaries/0 | 588cf47ee207 | 300 | 4/2/0 |
| MyOS2:178:U178-02 | [OD178 L507–540](https://github.com/08822407d/MyOS2/blob/44222d7c168a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bit-rotation-sign-extension-178/deferred-findings.yaml#L507-L540) | /evidence_boundaries/1 | a8b895ad6c59 | 301 | 4/2/0 |
| MyOS2:178:U178-03 | [OD178 L541–569](https://github.com/08822407d/MyOS2/blob/44222d7c168a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bit-rotation-sign-extension-178/deferred-findings.yaml#L541-L569) | /evidence_boundaries/2 | 8cabcfcb68b4 | 302 | 4/2/0 |
| MyOS2:178:U178-04 | [OD178 L570–602](https://github.com/08822407d/MyOS2/blob/44222d7c168a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bit-rotation-sign-extension-178/deferred-findings.yaml#L570-L602) | /evidence_boundaries/3 | 8660d3953c3f | 303 | 4/2/0 |
| MyOS2:179:U179-01 | [OD179 L733–773](https://github.com/08822407d/MyOS2/blob/6ffe327fdab7/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/deferred-findings.yaml#L733-L773) | /current_evidence_boundaries/0 | b693c5f7f138 | 304 | 4/2/0 |
| MyOS2:179:U179-02 | [OD179 L774–814](https://github.com/08822407d/MyOS2/blob/6ffe327fdab7/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/deferred-findings.yaml#L774-L814) | /current_evidence_boundaries/1 | 731c3e534b2f | 305 | 4/2/0 |
| MyOS2:180:U180-01 | [OD180 L507–545](https://github.com/08822407d/MyOS2/blob/341c0ed276d6/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/deferred-findings.yaml#L507-L545) | /new_technical_items/0 | 697552d90a76 | 306 | 4/2/0 |
| MyOS2:180:U180-02 | [OD180 L546–568](https://github.com/08822407d/MyOS2/blob/341c0ed276d6/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/deferred-findings.yaml#L546-L568) | /new_technical_items/1 | 26e503ca2de4 | 307 | 4/2/0 |
| MyOS2:181:U181-01 | [OD181 L799–853](https://github.com/08822407d/MyOS2/blob/f604678d9ef1/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-device-number-fields-181/deferred-findings.yaml#L799-L853) | /new_technical_gaps/0 | 1ec50249dd4a | 308 | 4/2/0 |
| MyOS2:181:U181-02 | [OD181 L854–904](https://github.com/08822407d/MyOS2/blob/f604678d9ef1/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-device-number-fields-181/deferred-findings.yaml#L854-L904) | /new_technical_gaps/1 | 589d566503fe | 309 | 4/2/0 |
| MyOS2:182:U182-01 | [OD182 L777–793](https://github.com/08822407d/MyOS2/blob/792c5000c8c5/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/deferred-findings.yaml#L777-L793) | /new_technical_gaps/0 | 2b2c5cde6d76 | 310 | 4/2/0 |
| MyOS2:182:U182-02 | [OD182 L794–809](https://github.com/08822407d/MyOS2/blob/792c5000c8c5/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/deferred-findings.yaml#L794-L809) | /new_technical_gaps/1 | 111b38787c92 | 311 | 4/2/0 |
| MyOS2:183:U183-01 | [OD183 L736–754](https://github.com/08822407d/MyOS2/blob/e6afac9fce0a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/deferred-findings.yaml#L736-L754) | /new_technical_gaps/0 | 416366a97e86 | 312 | 4/2/0 |
| MyOS2:183:U183-02 | [OD183 L755–770](https://github.com/08822407d/MyOS2/blob/e6afac9fce0a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/deferred-findings.yaml#L755-L770) | /new_technical_gaps/1 | f4db8f7a5d4a | 313 | 4/2/0 |
| MyOS2:184:U184-01 | [OD184 L1088–1098](https://github.com/08822407d/MyOS2/blob/2c5f2b3a0c4c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/deferred-findings.yaml#L1088-L1098) | /new_technical_gaps/0 | f067e1e05d03 | 314 | 4/2/0 |
| MyOS2:184:U184-02 | [OD184 L1099–1109](https://github.com/08822407d/MyOS2/blob/2c5f2b3a0c4c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/deferred-findings.yaml#L1099-L1109) | /new_technical_gaps/1 | ecd7329838b4 | 315 | 4/2/0 |
| MyOS2:184:U184-03 | [OD184 L1110–1120](https://github.com/08822407d/MyOS2/blob/2c5f2b3a0c4c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/deferred-findings.yaml#L1110-L1120) | /new_technical_gaps/2 | 7955c3a7a7f2 | 316 | 4/2/0 |
| MyOS2:185:U185-01 | [OD185 L1869–1892](https://github.com/08822407d/MyOS2/blob/3e453ef865ee/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/deferred-findings.yaml#L1869-L1892) | /new_technical_gaps/0 | bcd81c7cf655 | 317 | 4/2/0 |
| MyOS2:185:U185-02 | [OD185 L1893–1908](https://github.com/08822407d/MyOS2/blob/3e453ef865ee/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/deferred-findings.yaml#L1893-L1908) | /new_technical_gaps/1 | 3e5c74b88cf8 | 318 | 4/2/0 |
| MyOS2:186:U186-01 | [OD186 L3733–3748](https://github.com/08822407d/MyOS2/blob/a920ec4d1014/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/deferred-findings.yaml#L3733-L3748) | /new_technical_gaps/0 | 559cc037ee23 | 319 | 4/2/0 |
| MyOS2:186:U186-02 | [OD186 L3749–3764](https://github.com/08822407d/MyOS2/blob/a920ec4d1014/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/deferred-findings.yaml#L3749-L3764) | /new_technical_gaps/1 | 742018361e7a | 320 | 4/2/0 |
| MyOS2:186:U186-03 | [OD186 L3765–3781](https://github.com/08822407d/MyOS2/blob/a920ec4d1014/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/deferred-findings.yaml#L3765-L3781) | /new_technical_gaps/2 | deff99067b86 | 321 | 4/2/0 |
| MyOS2:187:U187-01 | [OD187 L908–923](https://github.com/08822407d/MyOS2/blob/c7ec472fb901/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/deferred-findings.yaml#L908-L923) | /new_technical_gaps/0 | 171c4102cb71 | 322 | 4/2/0 |
| MyOS2:187:U187-02 | [OD187 L924–939](https://github.com/08822407d/MyOS2/blob/c7ec472fb901/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/deferred-findings.yaml#L924-L939) | /new_technical_gaps/1 | 7017848c1caf | 323 | 4/2/0 |
| MyOS2:188:U188-01 | [OD188 L930–940](https://github.com/08822407d/MyOS2/blob/40460128d004/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/deferred-findings.yaml#L930-L940) | /new_technical_gaps/0 | 61798bf7a2ff | 324 | 4/2/0 |
| MyOS2:188:U188-02 | [OD188 L941–951](https://github.com/08822407d/MyOS2/blob/40460128d004/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/deferred-findings.yaml#L941-L951) | /new_technical_gaps/1 | 52a8c694e7f2 | 325 | 4/2/0 |
| MyOS2:189:U189-01 | [OD189 L2126–2160](https://github.com/08822407d/MyOS2/blob/e8a607809191/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/deferred-findings.yaml#L2126-L2160) | /new_technical_gaps/0 | 7d91989865cc | 326 | 4/2/0 |
| MyOS2:189:U189-02 | [OD189 L2161–2189](https://github.com/08822407d/MyOS2/blob/e8a607809191/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/deferred-findings.yaml#L2161-L2189) | /new_technical_gaps/1 | 1bdccdb849c3 | 327 | 4/2/0 |
| MyOS2:190:U190-01 | [OD190 L913–928](https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/deferred-findings.yaml#L913-L928) | /new_technical_gaps/0 | cf4b5504dec9 | 328 | 4/2/0 |
| MyOS2:190:U190-02 | [OD190 L929–943](https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/deferred-findings.yaml#L929-L943) | /new_technical_gaps/1 | e1e5e305c849 | 329 | 4/2/0 |
| MyOS2:191:U191-01 | [OD191 L1920–1936](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/deferred-findings.yaml#L1920-L1936) | /new_technical_gaps/0 | b6d773508bb7 | 330 | 4/2/0 |
| MyOS2:191:U191-02 | [OD191 L1937–1951](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/deferred-findings.yaml#L1937-L1951) | /new_technical_gaps/1 | a0a4c1a9adc5 | 331 | 4/2/0 |
| MyOS2:192:U192-01 | [OD192 L3353–3399](https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/deferred-findings.yaml#L3353-L3399) | /new_technical_gaps/0 | 61ecd11e0dca | 332 | 4/2/0 |
| MyOS2:192:U192-02 | [OD192 L3400–3434](https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/deferred-findings.yaml#L3400-L3434) | /new_technical_gaps/1 | e9505acc85e7 | 333 | 4/2/0 |
| MyOS2:193:U193-01 | [OD193 L266](https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/deferred-findings.yaml#L266) | /new_technical_gaps/0 | a9a5c78a2bc6 | 334 | 4/2/0 |
| MyOS2:194:U194-01 | [OD194 L315](https://github.com/08822407d/MyOS2/blob/1c334a46913b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/deferred-findings.yaml#L315) | /new_technical_gaps/0 | 68bcd3d05fbc | 335 | 4/2/0 |
| MyOS2:195:U195-01 | [OD195 L233](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/deferred-findings.yaml#L233) | /new_technical_gaps/0 | 3ac724bd08d8 | 336 | 4/2/0 |
| MyOS2:196:U196-01 | [OD196 L175](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/deferred-findings.yaml#L175) | /new_technical_gaps/0 | 93e9c6b2e554 | 337 | 4/2/0 |
| MyOS2:197:U197-01 | [OD197 L252](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/deferred-findings.yaml#L252) | /new_technical_gaps/0 | 44a31fb5f001 | 338 | 4/2/0 |
| MyOS2:198:U198-01 | [OD198 L418](https://github.com/08822407d/MyOS2/blob/b726e21576be/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/deferred-findings.yaml#L418) | /new_technical_gaps/0 | 9850985475bc | 339 | 4/2/0 |
| MyOS2:199:U199-01 | [OD199 L170](https://github.com/08822407d/MyOS2/blob/e0e958f2f59d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-cache-settings-199/deferred-findings.yaml#L170) | /new_technical_gaps/0 | 48c16976fc83 | 340 | 4/40/0 |
| MyOS2:200:U200-01 | [OD200 L166](https://github.com/08822407d/MyOS2/blob/1e3cea1b4afd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/deferred-findings.yaml#L166) | /new_technical_gaps/0 | cbcc3514c58f | 341 | 5/2/0 |
| MyOS2:201:U201-01 | [OD201 L174](https://github.com/08822407d/MyOS2/blob/98129d5da5ed/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-count-page-orders-201/deferred-findings.yaml#L174) | /new_technical_gaps/0 | c6c452515dd3 | 342 | 5/2/0 |
| MyOS2:202:U202-01 | [OD202 L148](https://github.com/08822407d/MyOS2/blob/477102a8ac40/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/deferred-findings.yaml#L148) | /new_technical_gaps/0 | 871cf9a129ed | 343 | 6/2/0 |
| MyOS2:203:U203-01 | [OD203 L152](https://github.com/08822407d/MyOS2/blob/a057d8d960e4/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/deferred-findings.yaml#L152) | /new_technical_gaps/0 | e3c29607255d | 344 | 7/12/0 |
| MyOS2:204:U204-01 | [OD204 L158](https://github.com/08822407d/MyOS2/blob/37f4f7283f87/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/deferred-findings.yaml#L158) | /new_technical_gaps/0 | 84abf0e32ef0 | 345 | 7/106/0 |
| MyOS2:205:U205-01 | [OD205 L167](https://github.com/08822407d/MyOS2/blob/8a36a195b4bd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/deferred-findings.yaml#L167) | /new_technical_gaps/0 | e8652db29612 | 346 | 7/124/0 |
| MyOS2:206:U206-01 | [OD206 L683](https://github.com/08822407d/MyOS2/blob/f0a53e9be8cc/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fs-type-registry-206/deferred-findings.yaml#L683) | /new_technical_gaps/0 | 7e915d0869d8 | 347 | 7/24/0 |
| MyOS2:207:U207-01 | [OD207 L1209–1328](https://github.com/08822407d/MyOS2/blob/b95a7b943914/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/deferred-findings.yaml#L1209-L1328) | /new_technical_gaps/0 | 8ed20b9ab9c6 | 348 | 6/2/0 |
| MyOS2:208:U208-01 | [OD208 L5841](https://github.com/08822407d/MyOS2/blob/00c3e397cfe8/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/deferred-findings.yaml#L5841) | /history_records/129 | dfd7258f4f33 | 349 | 6/2/0 |
| MyOS2:209:U209-01 | [OD209 L1210](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/deferred-findings.yaml#L1210) | /new_technical_gaps/0 | 3e8e152ad43e | 350 | 6/2/0 |
| MyOS2:210:U210-01 | [OD210 L187](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/deferred-findings.yaml#L187) | /new_technical_gaps/0 | dc942d988a7c | 351 | 6/56/0 |
| MyOS2:211:U211-01 | [OD211 L201](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/deferred-findings.yaml#L201) | /new_technical_gap | 21e8c5561356 | 352 | 5/179/0 |
| MyOS2:212:U212-01 | [OD212 L505](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/deferred-findings.yaml#L505) | /new_technical_gap | 619b032fd771 | 353 | 6/5/0 |
| MyOS2:213:U213-01 | [OD213 L1976](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/deferred-findings.yaml#L1976) | /new_technical_gap | 3bf4e4068767 | 354 | 6/55/0 |
| MyOS2:214:U214-01 | [OD214 L3200](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/deferred-findings.yaml#L3200) | /new_technical_gap/gates | 7c7ff8eb5892 | 355 | 5/3/12 |
| MyOS2:215:U215-01 | [D215 L4917](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/deferred-findings.yaml#L4917) | /new_technical_gap/gate | 694ff0864d25 | 356 | 5/3/12 |
| MyOS2:216:U216-01 | [D216 L3735](https://github.com/08822407d/MyOS2/blob/d4b4805b5cd6/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/deferred-findings.yaml#L3735) | /new_technical_gap | f5251389869a | 357 | 0/0/28 |
| MyOS2:217:U217-01 | [D217 L117](https://github.com/08822407d/MyOS2/blob/aac6ed240413/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/deferred-findings.yaml#L117) | /new_technical_gap | 7bfa733e546e | 358 | 0/0/6 |
| MyOS2:218:U218-01 | [D218 L461](https://github.com/08822407d/MyOS2/blob/de0a3519c60a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-mode-attrs-218/deferred-findings.yaml#L461) | /new_technical_gap | 4f0134a95f8c | 359 | 5/0/6 |
| MyOS2:219:U219-01 | [D219 L469](https://github.com/08822407d/MyOS2/blob/10f03c00a907/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/deferred-findings.yaml#L469) | /new_technical_gap | c4fbd28055fc | 360 | 0/0/6 |
| MyOS2:220:U220-01 | [D220 L118](https://github.com/08822407d/MyOS2/blob/b66fb134d84a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/deferred-findings.yaml#L118) | /new_technical_gap | 1f37f2fb67bd | 361 | 0/0/6 |
| MyOS2:221:U221-01 | [D221 L302](https://github.com/08822407d/MyOS2/blob/9810123f7254/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/deferred-findings.yaml#L302) | /new_technical_gap | f2f9f8742b97 | 362 | 0/0/6 |
| MyOS2:222:U222-01 | [D222 L367](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/deferred-findings.yaml#L367) | /new_technical_gap | 83d85f2133a7 | 363 | 0/0/6 |

U222 原门在 D222 L367，20 字段，作者 EXEC-82 于上海 19:55:19.464 首登，六份同级见证在 L361–366。U223 由 EXEC-83 于 20:47:01.755 首登，本机原笔摘要 80451bc00ab7，对 D223 L395 逐字段核同。A/B 成形署时为 20:46:56.917、20:46:57.252。含首登的 D、T、E、M 依次于 20:52:26.523、.640、.735、20:52:27.159 署时，再由 20:54:19.167 的自检和候选回读覆盖。U223 首登的 22 字段保留首登者、UUID、可见配置、上海原时标及证据条件。本批六份静态见证位于 D L389–394。实际选体与同实例有序观察须另获 Owner 授权并由另一具名实例核回。 [D222 L361–368](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/deferred-findings.yaml#L361-L368) [C293 L305–307](https://github.com/08822407d/MyOS2/blob/d5076b113920/agent-workspace/lead/MYOS2-LEAD-002/293-kernel-pending-signal-selection-contract.md#L305-L307) [D L389–397](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/deferred-findings.yaml#L389-L397) [E L300–304](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/evidence.md#L300-L304) [M L104–110](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/MANIFEST.md#L104-L110)

按原签顺序作本席逐项裁定。旧 184 项之后列作者新增技术门和本人新增文档项。审后 112 闭、1 开、73 技术待证，合计 186 个唯一限定 ID。旧 R222 签闭与本批 R223 开放分列。

| 限定 ID | 本席签词 | 旧词或归属 | I222 / AD222 | D223 或本审 | 技术初门或文档原笔 |
| --- | --- | --- | --- | --- | --- |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-01 | 维持已闭 | 维持已闭 | 319 / 405 | 107 | D222 L98–98，c18cb69ad50e |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-02 | 维持已闭 | 维持已闭 | 320 / 406 | 108 | D222 L99–99，ca31bee09c1c |
| CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173::R173-01 | 维持已闭 | 维持已闭 | 321 / 407 | 109 | D222 L100–100，fa834eabf30b |
| CORE-KERNEL-PACKED-BCD-174::R174-01 | 维持已闭 | 维持已闭 | 322 / 408 | 110 | D222 L101–101，1087297de2b2 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-01 | 维持已闭 | 维持已闭 | 323 / 409 | 111 | D222 L102–102，94aaa207f79e |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-02 | 维持已闭 | 维持已闭 | 324 / 410 | 112 | D222 L103–103，2312829fc3ce |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-01 | 维持已闭 | 维持已闭 | 325 / 411 | 113 | D222 L104–104，6cc22365c749 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-02 | 维持已闭 | 维持已闭 | 326 / 412 | 114 | D222 L105–105，2aa454b5cc76 |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-01 | 维持已闭 | 维持已闭 | 327 / 413 | 115 | D222 L106–106，e94f3ebbdb0a |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-02 | 维持已闭 | 维持已闭 | 328 / 414 | 116 | D222 L107–107，bd36e54cef10 |
| CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183::R183-01 | 维持已闭 | 维持已闭 | 329 / 415 | 117 | D222 L108–108，af51b340514e |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-01 | 维持已闭 | 维持已闭 | 330 / 416 | 118 | D222 L109–109，d671f75bf666 |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-02 | 维持已闭 | 维持已闭 | 331 / 417 | 119 | D222 L110–110，47f331f076a9 |
| CORE-KERNEL-ERRNO-NAME-LOOKUP-185::R185-01 | 维持已闭 | 维持已闭 | 332 / 418 | 120 | D222 L111–111，295ac25bf8a6 |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-01 | 维持已闭 | 维持已闭 | 333 / 419 | 121 | D222 L112–112，19f7d6ee5ea0 |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-02 | 维持已闭 | 维持已闭 | 334 / 420 | 122 | D222 L113–113，89aa71b7a10d |
| CORE-KERNEL-FAT-ALIAS-CHECKSUM-187::R187-01 | 维持已闭 | 维持已闭 | 335 / 421 | 123 | D222 L114–114，818cc100bed7 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-01 | 维持已闭 | 维持已闭 | 336 / 422 | 124 | D222 L115–115，4bfdec543634 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-02 | 维持已闭 | 维持已闭 | 337 / 423 | 125 | D222 L116–116，1437676de579 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-03 | 维持已闭 | 维持已闭 | 338 / 424 | 126 | D222 L117–117，65782057f11e |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-01 | 维持已闭 | 维持已闭 | 339 / 425 | 127 | D222 L118–118，b434bf1a0c10 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-02 | 维持已闭 | 维持已闭 | 340 / 426 | 128 | D222 L119–119，f79d269a9fcc |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-03 | 维持已闭 | 维持已闭 | 341 / 427 | 129 | D222 L120–120，93828aaa2f6c |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-01 | 维持已闭 | 维持已闭 | 342 / 428 | 130 | D222 L121–121，1ada61d6612e |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-02 | 维持已闭 | 维持已闭 | 343 / 429 | 131 | D222 L122–122，bfc13ef4dc7a |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-01 | 维持已闭 | 维持已闭 | 344 / 430 | 132 | D222 L123–123，6f494b9082cc |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-02 | 维持已闭 | 维持已闭 | 345 / 431 | 133 | D222 L124–124，e45d68117eb8 |
| CORE-KERNEL-ATA-FLUSH-CAPABILITY-193::R193-01 | 维持已闭 | 维持已闭 | 346 / 432 | 134 | D222 L125–125，64432d7b069b |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-01 | 维持已闭 | 维持已闭 | 347 / 433 | 135 | D222 L126–126，7f89805f4bfe |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-02 | 维持已闭 | 维持已闭 | 348 / 434 | 136 | D222 L127–127，6fcc05868949 |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-01 | 维持已闭 | 维持已闭 | 349 / 435 | 137 | D222 L128–128，063c58bed097 |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-02 | 维持已闭 | 维持已闭 | 350 / 436 | 138 | D222 L129–129，23d1c391cd81 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-01 | 维持已闭 | 维持已闭 | 351 / 437 | 139 | D222 L130–130，8d4a7baced99 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-02 | 维持已闭 | 维持已闭 | 352 / 438 | 140 | D222 L131–131，ca616271dc59 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-03 | 维持已闭 | 维持已闭 | 353 / 439 | 141 | D222 L132–132，0880d699cc0e |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-01 | 维持已闭 | 维持已闭 | 354 / 440 | 142 | D222 L133–133，fcd891612e91 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-02 | 维持已闭 | 维持已闭 | 355 / 441 | 143 | D222 L134–134，51cccdc5511a |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-03 | 维持已闭 | 维持已闭 | 356 / 442 | 144 | D222 L135–135，b0d5348c346a |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-04 | 维持已闭 | 维持已闭 | 357 / 443 | 145 | D222 L136–136，9c877629d372 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-05 | 维持已闭 | 维持已闭 | 358 / 444 | 146 | D222 L137–137，803891f55dbe |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-01 | 维持已闭 | 维持已闭 | 359 / 445 | 147 | D222 L138–138，6c53ad6e4491 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-02 | 维持已闭 | 维持已闭 | 360 / 446 | 148 | D222 L139–139，95f299246dbe |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-03 | 维持已闭 | 维持已闭 | 361 / 447 | 149 | D222 L140–140，8c960457ced7 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-04 | 维持已闭 | 维持已闭 | 362 / 448 | 150 | D222 L141–141，6bab538ae764 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-01 | 维持已闭 | 维持已闭 | 363 / 449 | 151 | D222 L142–142，f5c29d459e0f |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-02 | 维持已闭 | 维持已闭 | 364 / 450 | 152 | D222 L143–143，d648d0088f0c |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-03 | 维持已闭 | 维持已闭 | 365 / 451 | 153 | D222 L144–144，9383fdba115b |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-04 | 维持已闭 | 维持已闭 | 366 / 452 | 154 | D222 L145–145，8c945b3a8df5 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-05 | 维持已闭 | 维持已闭 | 367 / 453 | 155 | D222 L146–146，3fcfc68e4f17 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-01 | 维持已闭 | 维持已闭 | 368 / 454 | 156 | D222 L147–147，f23fad2a2057 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-02 | 维持已闭 | 维持已闭 | 369 / 455 | 157 | D222 L148–148，6b864d931c86 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-03 | 维持已闭 | 维持已闭 | 370 / 456 | 158 | D222 L149–149，c66ec42865ef |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-04 | 维持已闭 | 维持已闭 | 371 / 457 | 159 | D222 L150–150，ecef02471a26 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-01 | 维持已闭 | 维持已闭 | 372 / 458 | 160 | D222 L151–151，239f078cc2f3 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-02 | 维持已闭 | 维持已闭 | 373 / 459 | 161 | D222 L152–152，97c58d0d0623 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-03 | 维持已闭 | 维持已闭 | 374 / 460 | 162 | D222 L153–153，f4b12a233a23 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-04 | 维持已闭 | 维持已闭 | 375 / 461 | 163 | D222 L154–154，bbd5eb77f4c0 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-05 | 维持已闭 | 维持已闭 | 376 / 462 | 164 | D222 L155–155，4e1cf46b63f5 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-01 | 维持已闭 | 维持已闭 | 377 / 463 | 165 | D222 L156–156，068a14feec41 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-02 | 维持已闭 | 维持已闭 | 378 / 464 | 166 | D222 L157–157，7f66b48fdf11 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-03 | 维持已闭 | 维持已闭 | 379 / 465 | 167 | D222 L158–158，acaa0de179e4 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-01 | 维持已闭 | 维持已闭 | 380 / 466 | 168 | D222 L159–159，922c13c6c178 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-02 | 维持已闭 | 维持已闭 | 381 / 467 | 169 | D222 L160–160，2af791eac9a9 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-03 | 维持已闭 | 维持已闭 | 382 / 468 | 170 | D222 L161–161，375a1e8a7a06 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-04 | 维持已闭 | 维持已闭 | 383 / 469 | 171 | D222 L162–162，09c03cefd8f7 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-05 | 维持已闭 | 维持已闭 | 384 / 470 | 172 | D222 L163–163，19d2fd34dc78 |
| CORE-KERNEL-CPU-CAPABILITY-WORDS-204::R204-01 | 维持已闭 | 维持已闭 | 385 / 471 | 173 | D222 L164–164，91e61f4c48be |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-01 | 维持已闭 | 维持已闭 | 386 / 472 | 174 | D222 L165–165，b391a0d0773e |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-02 | 维持已闭 | 维持已闭 | 387 / 473 | 175 | D222 L166–166，5a87d88a3644 |
| CORE-KERNEL-PACKED-BCD-174::U174-01 | 维持技术待证 | 维持技术待证 | 388 / 474 | 176 | OD174 L51–67 /evidence_boundaries/0，D223 L292 |
| CORE-KERNEL-PACKED-BCD-174::U174-02 | 维持技术待证 | 维持技术待证 | 389 / 475 | 177 | OD174 L68–82 /evidence_boundaries/1，D223 L293 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | 维持技术待证 | 维持技术待证 | 390 / 476 | 178 | OD175 L527–546 /evidence_boundaries/0，D223 L294 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | 维持技术待证 | 维持技术待证 | 391 / 477 | 179 | OD175 L547–562 /evidence_boundaries/1，D223 L295 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01 | 维持技术待证 | 维持技术待证 | 392 / 478 | 180 | OD176 L474–493 /evidence_boundaries/0，D223 L296 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02 | 维持技术待证 | 维持技术待证 | 393 / 479 | 181 | OD176 L494–508 /evidence_boundaries/1，D223 L297 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-01 | 维持技术待证 | 维持技术待证 | 394 / 480 | 182 | OD177 L841–875 /evidence_boundaries/0，D223 L298 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-02 | 维持技术待证 | 维持技术待证 | 395 / 481 | 183 | OD177 L876–898 /evidence_boundaries/1，D223 L299 |
| MyOS2:178:U178-01 | 维持技术待证 | 维持技术待证 | 396 / 482 | 184 | OD178 L472–506 /evidence_boundaries/0，D223 L300 |
| MyOS2:178:U178-02 | 维持技术待证 | 维持技术待证 | 397 / 483 | 185 | OD178 L507–540 /evidence_boundaries/1，D223 L301 |
| MyOS2:178:U178-03 | 维持技术待证 | 维持技术待证 | 398 / 484 | 186 | OD178 L541–569 /evidence_boundaries/2，D223 L302 |
| MyOS2:178:U178-04 | 维持技术待证 | 维持技术待证 | 399 / 485 | 187 | OD178 L570–602 /evidence_boundaries/3，D223 L303 |
| MyOS2:179:U179-01 | 维持技术待证 | 维持技术待证 | 400 / 486 | 188 | OD179 L733–773 /current_evidence_boundaries/0，D223 L304 |
| MyOS2:179:U179-02 | 维持技术待证 | 维持技术待证 | 401 / 487 | 189 | OD179 L774–814 /current_evidence_boundaries/1，D223 L305 |
| MyOS2:180:U180-01 | 维持技术待证 | 维持技术待证 | 402 / 488 | 190 | OD180 L507–545 /new_technical_items/0，D223 L306 |
| MyOS2:180:U180-02 | 维持技术待证 | 维持技术待证 | 403 / 489 | 191 | OD180 L546–568 /new_technical_items/1，D223 L307 |
| MyOS2:181:U181-01 | 维持技术待证 | 维持技术待证 | 404 / 490 | 192 | OD181 L799–853 /new_technical_gaps/0，D223 L308 |
| MyOS2:181:U181-02 | 维持技术待证 | 维持技术待证 | 405 / 491 | 193 | OD181 L854–904 /new_technical_gaps/1，D223 L309 |
| MyOS2:182:U182-01 | 维持技术待证 | 维持技术待证 | 406 / 492 | 194 | OD182 L777–793 /new_technical_gaps/0，D223 L310 |
| MyOS2:182:U182-02 | 维持技术待证 | 维持技术待证 | 407 / 493 | 195 | OD182 L794–809 /new_technical_gaps/1，D223 L311 |
| MyOS2:183:U183-01 | 维持技术待证 | 维持技术待证 | 408 / 494 | 196 | OD183 L736–754 /new_technical_gaps/0，D223 L312 |
| MyOS2:183:U183-02 | 维持技术待证 | 维持技术待证 | 409 / 495 | 197 | OD183 L755–770 /new_technical_gaps/1，D223 L313 |
| MyOS2:184:U184-01 | 维持技术待证 | 维持技术待证 | 410 / 496 | 198 | OD184 L1088–1098 /new_technical_gaps/0，D223 L314 |
| MyOS2:184:U184-02 | 维持技术待证 | 维持技术待证 | 411 / 497 | 199 | OD184 L1099–1109 /new_technical_gaps/1，D223 L315 |
| MyOS2:184:U184-03 | 维持技术待证 | 维持技术待证 | 412 / 498 | 200 | OD184 L1110–1120 /new_technical_gaps/2，D223 L316 |
| MyOS2:185:U185-01 | 维持技术待证 | 维持技术待证 | 413 / 499 | 201 | OD185 L1869–1892 /new_technical_gaps/0，D223 L317 |
| MyOS2:185:U185-02 | 维持技术待证 | 维持技术待证 | 414 / 500 | 202 | OD185 L1893–1908 /new_technical_gaps/1，D223 L318 |
| MyOS2:186:U186-01 | 维持技术待证 | 维持技术待证 | 415 / 501 | 203 | OD186 L3733–3748 /new_technical_gaps/0，D223 L319 |
| MyOS2:186:U186-02 | 维持技术待证 | 维持技术待证 | 416 / 502 | 204 | OD186 L3749–3764 /new_technical_gaps/1，D223 L320 |
| MyOS2:186:U186-03 | 维持技术待证 | 维持技术待证 | 417 / 503 | 205 | OD186 L3765–3781 /new_technical_gaps/2，D223 L321 |
| MyOS2:187:U187-01 | 维持技术待证 | 维持技术待证 | 418 / 504 | 206 | OD187 L908–923 /new_technical_gaps/0，D223 L322 |
| MyOS2:187:U187-02 | 维持技术待证 | 维持技术待证 | 419 / 505 | 207 | OD187 L924–939 /new_technical_gaps/1，D223 L323 |
| MyOS2:188:U188-01 | 维持技术待证 | 维持技术待证 | 420 / 506 | 208 | OD188 L930–940 /new_technical_gaps/0，D223 L324 |
| MyOS2:188:U188-02 | 维持技术待证 | 维持技术待证 | 421 / 507 | 209 | OD188 L941–951 /new_technical_gaps/1，D223 L325 |
| MyOS2:189:U189-01 | 维持技术待证 | 维持技术待证 | 422 / 508 | 210 | OD189 L2126–2160 /new_technical_gaps/0，D223 L326 |
| MyOS2:189:U189-02 | 维持技术待证 | 维持技术待证 | 423 / 509 | 211 | OD189 L2161–2189 /new_technical_gaps/1，D223 L327 |
| MyOS2:190:U190-01 | 维持技术待证 | 维持技术待证 | 424 / 510 | 212 | OD190 L913–928 /new_technical_gaps/0，D223 L328 |
| MyOS2:190:U190-02 | 维持技术待证 | 维持技术待证 | 425 / 511 | 213 | OD190 L929–943 /new_technical_gaps/1，D223 L329 |
| MyOS2:191:U191-01 | 维持技术待证 | 维持技术待证 | 426 / 512 | 214 | OD191 L1920–1936 /new_technical_gaps/0，D223 L330 |
| MyOS2:191:U191-02 | 维持技术待证 | 维持技术待证 | 427 / 513 | 215 | OD191 L1937–1951 /new_technical_gaps/1，D223 L331 |
| MyOS2:192:U192-01 | 维持技术待证 | 维持技术待证 | 428 / 514 | 216 | OD192 L3353–3399 /new_technical_gaps/0，D223 L332 |
| MyOS2:192:U192-02 | 维持技术待证 | 维持技术待证 | 429 / 515 | 217 | OD192 L3400–3434 /new_technical_gaps/1，D223 L333 |
| MyOS2:193:U193-01 | 维持技术待证 | 维持技术待证 | 430 / 516 | 218 | OD193 L266–266 /new_technical_gaps/0，D223 L334 |
| MyOS2:194:U194-01 | 维持技术待证 | 维持技术待证 | 431 / 517 | 219 | OD194 L315–315 /new_technical_gaps/0，D223 L335 |
| MyOS2:195:U195-01 | 维持技术待证 | 维持技术待证 | 432 / 518 | 220 | OD195 L233–233 /new_technical_gaps/0，D223 L336 |
| MyOS2:196:U196-01 | 维持技术待证 | 维持技术待证 | 433 / 519 | 221 | OD196 L175–175 /new_technical_gaps/0，D223 L337 |
| MyOS2:197:U197-01 | 维持技术待证 | 维持技术待证 | 434 / 520 | 222 | OD197 L252–252 /new_technical_gaps/0，D223 L338 |
| MyOS2:198:U198-01 | 维持技术待证 | 维持技术待证 | 435 / 521 | 223 | OD198 L418–418 /new_technical_gaps/0，D223 L339 |
| MyOS2:199:U199-01 | 维持技术待证 | 维持技术待证 | 436 / 522 | 224 | OD199 L170–170 /new_technical_gaps/0，D223 L340 |
| MyOS2:200:U200-01 | 维持技术待证 | 维持技术待证 | 437 / 523 | 225 | OD200 L166–166 /new_technical_gaps/0，D223 L341 |
| MyOS2:201:U201-01 | 维持技术待证 | 维持技术待证 | 438 / 524 | 226 | OD201 L174–174 /new_technical_gaps/0，D223 L342 |
| MyOS2:202:U202-01 | 维持技术待证 | 维持技术待证 | 439 / 525 | 227 | OD202 L148–148 /new_technical_gaps/0，D223 L343 |
| MyOS2:203:U203-01 | 维持技术待证 | 维持技术待证 | 440 / 526 | 228 | OD203 L152–152 /new_technical_gaps/0，D223 L344 |
| MyOS2:204:U204-01 | 维持技术待证 | 维持技术待证 | 441 / 527 | 229 | OD204 L158–158 /new_technical_gaps/0，D223 L345 |
| MyOS2:205:U205-01 | 维持技术待证 | 维持技术待证 | 442 / 528 | 230 | OD205 L167–167 /new_technical_gaps/0，D223 L346 |
| MyOS2:206:U206-01 | 维持技术待证 | 维持技术待证 | 443 / 529 | 231 | OD206 L683–683 /new_technical_gaps/0，D223 L347 |
| MyOS2:207:U207-01 | 维持技术待证 | 维持技术待证 | 444 / 530 | 232 | OD207 L1209–1328 /new_technical_gaps/0，D223 L348 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-01 | 维持已闭 | 维持已闭 | 445 / 531 | 233 | D222 L224–224，e340cabd49f2 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-02 | 维持已闭 | 维持已闭 | 446 / 532 | 234 | D222 L225–225，42689a2f8853 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-03 | 维持已闭 | 维持已闭 | 447 / 533 | 235 | D222 L226–226，95e85daccda8 |
| MyOS2:208:U208-01 | 维持技术待证 | 维持技术待证 | 448 / 534 | 236 | OD208 L5841–5841 /history_records/129，D223 L349 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-01 | 维持已闭 | 维持已闭 | 449 / 535 | 237 | D222 L228–228，8435859aff23 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-02 | 维持已闭 | 维持已闭 | 450 / 536 | 238 | D222 L229–229，c3838f784a1d |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-03 | 维持已闭 | 维持已闭 | 451 / 537 | 239 | D222 L230–230，8ed7e5e86623 |
| MyOS2:209:U209-01 | 维持技术待证 | 维持技术待证 | 452 / 538 | 240 | OD209 L1210–1210 /new_technical_gaps/0，D223 L350 |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-01 | 维持已闭 | 维持已闭 | 453 / 539 | 241 | D222 L232–232，f9932338af05 |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-02 | 维持已闭 | 维持已闭 | 454 / 540 | 242 | D222 L233–233，62bcc631df4d |
| MyOS2:210:U210-01 | 维持技术待证 | 维持技术待证 | 455 / 541 | 243 | OD210 L187–187 /new_technical_gaps/0，D223 L351 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-01 | 维持已闭 | 维持已闭 | 456 / 542 | 244 | D222 L235–235，a33b8f0e6036 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-02 | 维持已闭 | 维持已闭 | 457 / 543 | 245 | D222 L236–236，40906128c37c |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-03 | 维持已闭 | 维持已闭 | 458 / 544 | 246 | D222 L237–237，d5b9cf0d3957 |
| MyOS2:211:U211-01 | 维持技术待证 | 维持技术待证 | 459 / 545 | 247 | OD211 L201–201 /new_technical_gap，D223 L352 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-01 | 维持已闭 | 维持已闭 | 460 / 546 | 248 | D222 L239–239，0ce4a3f36762 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-02 | 维持已闭 | 维持已闭 | 461 / 547 | 249 | D222 L240–240，d82b7f778190 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-03 | 维持已闭 | 维持已闭 | 462 / 548 | 250 | D222 L241–241，ae067f30d4a0 |
| MyOS2:212:U212-01 | 维持技术待证 | 维持技术待证 | 463 / 549 | 251 | OD212 L505–505 /new_technical_gap，D223 L353 |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-01 | 维持已闭 | 维持已闭 | 464 / 550 | 252 | D222 L243–243，e2d9b765ca4b |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-02 | 维持已闭 | 维持已闭 | 465 / 551 | 253 | D222 L244–244，3dd9d6dbbc41 |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-03 | 维持已闭 | 维持已闭 | 466 / 552 | 254 | D222 L245–245，07bf0ef1abbf |
| MyOS2:213:U213-01 | 维持技术待证 | 维持技术待证 | 467 / 553 | 255 | OD213 L1976–1976 /new_technical_gap，D223 L354 |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-01 | 维持已闭 | 维持已闭 | 468 / 554 | 256 | D222 L247–247，1a91d1f428ce |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-02 | 维持已闭 | 维持已闭 | 469 / 555 | 257 | D222 L248–248，1a719fd95265 |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-03 | 维持已闭 | 维持已闭 | 470 / 556 | 258 | D222 L249–249，d65ade8a3872 |
| MyOS2:214:U214-01 | 维持技术待证 | 维持技术待证 | 471 / 557 | 259 | OD214 L3200–3200 /new_technical_gap/gates，D223 L355 |
| CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-01 | 维持已闭 | 维持已闭 | 472 / 558 | 260 | D222 L251–251，8c86b3b8cf48 |
| CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-02 | 维持已闭 | 维持已闭 | 473 / 559 | 261 | D222 L252–252，1febdaa062b3 |
| MyOS2:215:U215-01 | 维持技术待证 | 维持技术待证 | 474 / 560 | 262 | D215 L4917–4917 /new_technical_gap/gate，D223 L356 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-01 | 维持已闭 | 维持已闭 | 475 / 561 | 263 | D222 L254–254，9da68a296369 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-02 | 维持已闭 | 维持已闭 | 476 / 562 | 264 | D222 L255–255，b55c76f59d33 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-03 | 维持已闭 | 维持已闭 | 477 / 563 | 265 | D222 L256–256，995ead0afc8d |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-04 | 维持已闭 | 维持已闭 | 478 / 564 | 266 | D222 L257–257，f7133864c7c4 |
| MyOS2:216:U216-01 | 维持技术待证 | 维持技术待证 | 479 / 565 | 267 | D216 L3735–3735 /new_technical_gap，D223 L357 |
| CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-01 | 维持已闭 | 维持已闭 | 480 / 566 | 268 | D222 L259–259，8dc6e9ce53c8 |
| CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-02 | 维持已闭 | 维持已闭 | 481 / 567 | 269 | D222 L260–260，6dfec9f3fa01 |
| MyOS2:217:U217-01 | 维持技术待证 | 维持技术待证 | 482 / 568 | 270 | D217 L117–117 /new_technical_gap，D223 L358 |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-01 | 维持已闭 | 维持已闭 | 483 / 569 | 271 | D222 L262–262，f7b55149f776 |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-02 | 维持已闭 | 维持已闭 | 484 / 570 | 272 | D222 L263–263，5d2d945db71c |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-03 | 维持已闭 | 维持已闭 | 485 / 571 | 273 | D222 L264–264，b2ede8ba58fe |
| MyOS2:218:U218-01 | 维持技术待证 | 维持技术待证 | 486 / 572 | 274 | D218 L461–461 /new_technical_gap，D223 L359 |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-01 | 维持已闭 | 维持已闭 | 487 / 573 | 275 | D222 L266–266，0c8598297305 |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-02 | 维持已闭 | 维持已闭 | 488 / 574 | 276 | D222 L267–267，520907d475d5 |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-03 | 维持已闭 | 维持已闭 | 489 / 575 | 277 | D222 L268–268，0b92da235aa7 |
| MyOS2:219:U219-01 | 维持技术待证 | 维持技术待证 | 490 / 576 | 278 | D219 L469–469 /new_technical_gap，D223 L360 |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-01 | 维持已闭 | 维持已闭 | 491 / 577 | 279 | D222 L270–270，f58d897819e0 |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-02 | 维持已闭 | 维持已闭 | 492 / 578 | 280 | D222 L271–271，97e7ffbd5dc8 |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-03 | 维持已闭 | 维持已闭 | 493 / 579 | 281 | D222 L272–272，1fe876f91e31 |
| MyOS2:220:U220-01 | 维持技术待证 | 维持技术待证 | 494 / 580 | 282 | D220 L118–118 /new_technical_gap，D223 L361 |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-01 | 维持已闭 | 维持已闭 | 495 / 581 | 283 | D222 L274–274，c996856a1041 |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-02 | 维持已闭 | 维持已闭 | 496 / 582 | 284 | D222 L275–275，36457a5e8426 |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-03 | 维持已闭 | 维持已闭 | 497 / 583 | 285 | D222 L276–276，1d340c5108cd |
| MyOS2:221:U221-01 | 维持技术待证 | 维持技术待证 | 498 / 584 | 286 | D221 L302–302 /new_technical_gap，D223 L362 |
| CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221::R221-01 | 维持已闭 | 本次签闭 | 499 / 585 | 287 | D222 L278–278，50f30ee053aa |
| CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221::R221-02 | 维持已闭 | 本次签闭 | 500 / 586 | 288 | D222 L279–279，aed31e9bd04f |
| MyOS2:222:U222-01 | 维持技术待证 | 本批新增技术待证 | 501 / 587 | 289 | D222 L367–367 /new_technical_gap，D223 L363 |
| CORE-KERNEL-PCI-FUNCTION-COORDINATES-222::R222-01 | 本次签闭 | 本批新增开放文档 | 502 / 588 | 290 | 本审 C3 源码、双图十六个新旧原格及六对样本 |
| MyOS2:223:U223-01 | 本批新增技术待证 | 本批作者首登 | — | 395 | D223 /new_technical_gap，L389–394 六见证 |
| CORE-KERNEL-PENDING-SIGNAL-SELECTION-223::R223-01 | 本批新增开放文档 | 本席首登 | — | 本审 | 两图 L1/L4 实取格的 S L120、121、123–124、130 对应关系 |

## 协议、范围与计量

P1 核六件、本人原稿及公开摘要，私有绝对路径和连续 40 位十六进制命中为零。P2/P6 从实际定义核六窗。P3 以完整 ref 和 commit 身份分清 time、direct master 与历史 master。前两者 flags L41、panic L79 的 Blob 分别为 6019436417ad、2e9d5b195559，行摘要 cbbe2a0a6613、fbc05cdd7f27。历史 master 的 flags L40、panic L79 分别为 Blob 69f129d529fe、a66882bf491d，行摘要 c507a180ec1d、274d8814828a。M 启动引句逐字合于 direct master 的 CM L6。 [TF L41](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L41) [TP L79](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/debug/panic.c#L79) [MF L41](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/scripts/options_flags.cmake#L41) [MP L79](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/debug/panic.c#L79) [HF L40](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/scripts/options_flags.cmake#L40) [HP L79](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/debug/panic.c#L79) [CM L6](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/agent-workspace/conventions.md#L6)

P4 仅在 2fd93f4a9be7、bff88e261b48 的 agent-workspace 树重做区分大小写的整词文件检索。按 lead/exec，next_signal 2/6、has_pending_signals 0/0、SYNCHRONOUS_MASK 0/3、__dequeue_signal 4/7、ffz 0/1、siginitsetinv 0/2、sigtestsetmask 0/0。P5 使用合同 LP64 条件。P7 保留原门，P8 增量补正。P9 适用的文档项逐件核定义、引文、原分支与运行措辞，9/10 无补丁对象，12 无降级项。P10 按 Markdown、YAML、DOT 原文本核。P11 旧 9、157 批仅作题源导航。P12 的边界为当前八案、两图各 72 格、每图三个当前样本以及旧 C3 补正。完整本地 P9、预处理、编译链接、Graphviz、VM、实机、真实 I/O 和项目运行均为 NOT_RUN。 [C293 L188–206](https://github.com/08822407d/MyOS2/blob/d5076b113920/agent-workspace/lead/MYOS2-LEAD-002/293-kernel-pending-signal-selection-contract.md#L188-L206) [C293 L322–333](https://github.com/08822407d/MyOS2/blob/d5076b113920/agent-workspace/lead/MYOS2-LEAD-002/293-kernel-pending-signal-selection-contract.md#L322-L333) [M L86–102](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/MANIFEST.md#L86-L102)

P13 采用本人签署前原生零起序号 413，UTC 2026-12-20T13:08:57.214Z，事件行短摘要 c0a832df5911。累计输入 8032418（缓存 7585002），累计输出 32573（推理 5588），总计 8064991 token。该样本以前最高单次输入 245934，客户端报告上下文窗 258400。此处只计本席可见原生事件。

## 固定来源索引

下表各原件均按本席实际读取的版本和原字节计量。六个执行成品填写实发提交。归档包成员按成员字节计量。本机具名凭据以业务名称和短摘要定位。

| 别名 | 来源文件或凭据 | 固定版本 | B / LF / TAB | Blob 短12 | SHA-256 短12 |
| --- | --- | --- | --- | --- | --- |
| M | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/MANIFEST.md | f87b6085b1a0 | 71820/110/0 | 875d64e96b02 | 9db33477e793 |
| T | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/kernel-pending-signal-selection.md | f87b6085b1a0 | 113602/237/0 | 3adf10543202 | f2e900cb77a1 |
| A | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/facts-and-boundaries.yaml | f87b6085b1a0 | 644647/136/0 | 76dc2f7e2855 | 85ecc6e13877 |
| B | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/kernel-pending-signal-selection-paths.dot | f87b6085b1a0 | 722678/162/0 | fefa87fcdca2 | cead844c6285 |
| D | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/deferred-findings.yaml | f87b6085b1a0 | 2582941/397/0 | 62bc7bbd29f8 | 2ccea048c790 |
| E | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/evidence.md | f87b6085b1a0 | 503497/304/66 | e482b286dad6 | f8fa637a66ff |
| C293 | agent-workspace/lead/MYOS2-LEAD-002/293-kernel-pending-signal-selection-contract.md | d5076b113920 | 134226/889/0 | 98cd9123bc33 | dc3ff4577e93 |
| AD222 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-FUNCTION-COORDINATES-222-review.md | d5076b113920 | 125652/738/0 | be1000e11558 | 2d680b93b7bb |
| K222 | agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-20-pci-function-coordinates222-reviewed-pending-signal-selection223.md | d5076b113920 | 11758/175/0 | 3707c0f698d5 | 12ea26c43ff0 |
| G01 | agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md | d5076b113920 | 90690/610/0 | ddc6117ded77 | 199d80aca4e3 |
| G02 | agent-workspace/README.md | d5076b113920 | 4893/52/0 | 1deef3891013 | 3eacc59b473a |
| G03 | agent-workspace/conventions.md | d5076b113920 | 6041/63/0 | ca21465d1319 | 78cf52c177ed |
| G04 | agent-workspace/tasks/00-gpt-task-protocol-v2.md | d5076b113920 | 10239/117/0 | ebb0e304cf48 | 3a38f239f4a8 |
| G05 | agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md | d5076b113920 | 9294/108/0 | 4d22d565ab9e | 87611ad53e68 |
| G06 | agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md | d5076b113920 | 3542/41/0 | a0156f00594d | 9fbdaf9a174b |
| G07 | agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md | d5076b113920 | 3392/45/0 | 9a8b0d039cef | 3c4665950f27 |
| G08 | agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md | d5076b113920 | 6281/79/0 | 2dd70d822b3b | a60f26834a71 |
| G09 | agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md | d5076b113920 | 6476/68/0 | 3b92828411e5 | 4170527390d2 |
| G10 | agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md | d5076b113920 | 4821/58/0 | ae8f04daa248 | e2f8e1ad062d |
| G11 | agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md | d5076b113920 | 5479/65/0 | c84b0e04c524 | 256e51a561a5 |
| G12 | agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md | d5076b113920 | 7060/68/0 | a66d24912f6f | 94610f2cbccc |
| G13 | agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md | d5076b113920 | 15159/140/0 | 9ad1f8667620 | b48ecd092860 |
| G14 | agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md | d5076b113920 | 4714/59/0 | 5f2b12f75534 | 078c013e797e |
| G15 | agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md | d5076b113920 | 10466/67/0 | 56dddd4d796d | 15df133f06ce |
| G16 | agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md | d5076b113920 | 14981/122/0 | 968a986742bb | 5663f6a293fe |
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
| OWNER | Owner 本次原生授权及后决摘录 | 本机具名原笔 | 2766/54/0 | 3ee01b14a7ec | 8634d134f8c5 |
| ASSIGN | 223 作者原生派单 | 本机具名原笔 | 655/17/0 | c164d7fc4afb | 72273f47a67a |
| READ28 | 223 作者本人 28 项逐段确认读账 | 本机具名原笔 | 19449/699/0 | 71b778f7de8b | 3ca254fcded2 |
| G00 | 223 作者本人首次 G00 原笔 | 本机具名原笔 | 4913/258/0 | 258fb4f28cb4 | 4c09f506dedc |
| REL222 | 222 裁定、检查点和 293 合同实际发表回读 | 本机具名原笔 | 4624/252/0 | 556fa7e6a068 | cba82741ce38 |
| FIRST223 | MyOS2:223:U223-01 作者首次本机登记 | 本机具名原笔 | 18445/1/0 | ec176ee83fbe | 80451bc00ab7 |
| TF | mykernel/scripts/options_flags.cmake | a039d9803ade | 2658/84/87 | 6019436417ad | 67d64e8ae02f |
| TP | mykernel/debug/panic.c | a039d9803ade | 6472/213/210 | 2e9d5b195559 | 08104a5fa836 |
| MF | mykernel/scripts/options_flags.cmake | 265f8a5a04cd | 2658/84/87 | 6019436417ad | 67d64e8ae02f |
| MP | mykernel/debug/panic.c | 265f8a5a04cd | 6472/213/210 | 2e9d5b195559 | 08104a5fa836 |
| HF | mykernel/scripts/options_flags.cmake | e8e60cd19540 | 2546/78/83 | 69f129d529fe | fb42dce04a4a |
| HP | mykernel/debug/panic.c | e8e60cd19540 | 6476/213/210 | a66882bf491d | 45f2862ffa29 |
| CM | agent-workspace/conventions.md | 265f8a5a04cd | 6041/63/0 | ca21465d1319 | 78cf52c177ed |
| H | mykernel/lock_IPC/signal/signal.h | a039d9803ade | 12523/593/1255 | 09a5f6ad3c48 | a1ae5836c6c7 |
| S | mykernel/lock_IPC/signal/signal.c | a039d9803ade | 32872/1235/1698 | 252357bc7a70 | c948a602168c |
| FA | mykernel/arch/x86_64/insns/bitops_arch.h | a039d9803ade | 12416/492/1635 | 87ae81db82d1 | 40b7d0f4a43e |
| ULS | mykernel/include/uapi/linux/signal.h | a039d9803ade | 416/16/15 | 5bf46f731de0 | 63057d43b768 |
| AS | mykernel/arch/x86_64/include/asm/signal.h | a039d9803ade | 2363/105/223 | 4086c1b4ebd5 | 8cfe5e4a5088 |
| W64 | mykernel/arch/x86_64/include/asm/uapi_bitsperlong.h | a039d9803ade | 350/15/10 | 4870cf573ea1 | 4c87313357df |
| WG | mykernel/include/uapi/asm-generic/bitsperlong.h | a039d9803ade | 584/16/12 | 37add8b79b1a | 6bed3b07e4d2 |
| U | mykernel/include/uapi/asm-generic/signal.h | a039d9803ade | 1411/68/132 | c7b7ef8cc387 | b23e9d472110 |
| ST | mykernel/lock_IPC/signal/signal_types.h | a039d9803ade | 6688/246/503 | e715cf681555 | e4ef9574f0c4 |
| TT | mykernel/sched/task/task_types.h | a039d9803ade | 20618/759/1359 | 87518a05fa49 | 4ebd33f2c690 |
| LD | mykernel/lock_IPC/lock_ipc_type_declaration.h | a039d9803ade | 1536/57/44 | 6acb384801f0 | 5290d8db61c1 |
| PID | mykernel/sched/task/pid_const.h | a039d9803ade | 1691/56/81 | 5be8a2042d12 | 7ae6537ef515 |
| TY | mykernel/include/linux/kernel/types.h | a039d9803ade | 6524/240/521 | ef531baa8317 | 455ddf978d1c |
| FAU | mykernel/arch/x86_64/insns/bitops_arch.c | a039d9803ade | 59/1/0 | 612d721977ef | a1046231a260 |
| DEBUG | mykernel/include/linux/compiler/myos_debug_option.h | a039d9803ade | 359/18/12 | bae21b81b371 | e2ec4a998830 |
| SM | mykernel/lock_IPC/signal/signal_macro.h | a039d9803ade | 7712/206/771 | 2465e96c2db6 | e4875b161d7f |
| Q09 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-return-signal-09/user-return-signal.md | bff88e261b48 | 120901/743/105 | 5885d136414a | a8383b4f2d77 |
| A09 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-return-signal-09/facts-and-boundaries.yaml | bff88e261b48 | 294661/8229/0 | 30fbb6511c76 | 59f31084d903 |
| C157 | agent-workspace/lead/MYOS2-LEAD-002/219-user-signal-control-consumption-contract.md | 2fd93f4a9be7 | 31790/259/0 | 6ac0c5e593ab | 722128ec7f58 |
| C292 | agent-workspace/lead/MYOS2-LEAD-002/292-kernel-pci-function-coordinates-contract.md | 2fd93f4a9be7 | 90401/484/0 | 07697a8febaa | 2cc0622c606f |
| PS | mykernel/arch/x86_64/myos/MineOS_PCI.c | a039d9803ade | 8235/224/299 | 94adb94f7e6f | db477a34d249 |
| PV | mykernel/lib/printf/vsprintf.c | a039d9803ade | 92585/3612/4950 | 7a3786ed49c0 | 606edffe22ef |
| CTYPE | mykernel/include/linux/kernel/ctype.h | a039d9803ade | 1990/77/97 | 52d748164a42 | 378d9d2301fc |
| HX | mykernel/lib/digit/hexdump.c | a039d9803ade | 8661/295/291 | 44e5a2adf92a | fa603e5ca8fd |
| PH | mykernel/arch/x86_64/myos/MineOS_PCI.h | a039d9803ade | 1703/77/99 | 2196214e9d7c | 018d336147b5 |
| I64 | mykernel/include/linux/kernel/asm-generic/int-ll64.h | a039d9803ade | 906/41/79 | 101d49bbd30f | e169e4f1c4f8 |
| UI64 | mykernel/include/uapi/asm-generic/int-ll64.h | a039d9803ade | 874/38/53 | 14802a5ae5f4 | 99eec9bd74a3 |
| KF | mykernel/include/linux/kernel/kernel.h | a039d9803ade | 17837/509/801 | 427f61c87a95 | 39a5d0d62d98 |
| LIM | mykernel/include/linux/kernel/limits.h | a039d9803ade | 1237/40/102 | 6cf9b01e4068 | b668ea716ab9 |
| PN | mykernel/drivers/pci/probe.c | a039d9803ade | 8664/301/389 | e808a2e9aa98 | 95278ad0ab1f |
| OA | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/facts-and-boundaries.yaml | bff88e261b48 | 145214/127/0 | 642f76e88940 | f235588adbd2 |
| OB | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/kernel-pci-function-coordinates-paths.dot | bff88e261b48 | 165296/151/0 | fe7ea4bbb351 | 7b4f37855df5 |
| OD174 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/deferred-findings.yaml | b1399c949365 | 3411/84/0 | c81b9a45724b | 398b6196d06c |
| D222 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/deferred-findings.yaml | bff88e261b48 | 866918/369/0 | 6162a2c185ce | 0bf61f3694bb |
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
| D216 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/deferred-findings.yaml | d4b4805b5cd6 | 2152991/3771/0 | cbb2c3667c7d | 72272935a77f |
| D217 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/deferred-findings.yaml | aac6ed240413 | 514834/127/0 | 522770f17858 | c3314f23ade2 |
| D218 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-mode-attrs-218/deferred-findings.yaml | de0a3519c60a | 392099/462/0 | 34dcb3a025d1 | 97c844b52a87 |
| D219 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/deferred-findings.yaml | 10f03c00a907 | 230627/469/0 | 299336a5d1dc | 5a34a8435425 |
| D220 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/deferred-findings.yaml | b66fb134d84a | 172681/118/0 | 43586e51f037 | 94222f59b7f4 |
| D221 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/deferred-findings.yaml | 9810123f7254 | 563231/303/0 | 1e92fd7efea2 | d35909090da6 |
| AD216 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-LIST-RANGE-DEQUEUE-216-review.md | fb4ade2a42e6 | 42797/477/0 | 5d0b2f18055f | 4a9b0044ed38 |
| AD217 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-HEADER-FIELDS-217-review.md | 9f65da6ac127 | 45670/470/0 | 9121304edeb8 | da68b0cb4214 |
| AD218 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-MODE-ATTRS-218-review.md | 4efb1ded810c | 46482/496/0 | 436d056b89aa | b7edced5fecf |
| AD219 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-UID-GID-PROJECTIONS-219-review.md | 4b8a76aaa23b | 51617/432/0 | f2c41e3637b9 | a7a79ac7fb59 |
| AD220 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-NICE-PRIORITY-SCALES-220-review.md | 0de5284423b3 | 60123/557/0 | 64be0b268f72 | 8367dae23244 |
| AD221 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221-review.md | 2fd93f4a9be7 | 80930/562/0 | 263cbabaad1c | e645cd2bb246 |
| OE | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/evidence.md | bff88e261b48 | 168198/225/15 | 032353405d6c | 67d388a6f604 |

独审签署　MYOS2-LEAD-002-CODEX-REVIEW-223　01a29388-0050-7c21-9f0f-dfa86ec67c02　gpt-6.2-astra / max　UNATTESTED　2026-12-20T21:11:26.229+08:00（上海）。
