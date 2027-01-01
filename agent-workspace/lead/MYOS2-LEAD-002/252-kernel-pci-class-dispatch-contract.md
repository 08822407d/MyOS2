---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-PCI-CLASS-DISPATCH-182
record_type: bounded_source_model_successor_contract
evidence_class: 固定源码、已采纳的 181 独审、给定 PCI 配置读数的静态路径
produced_by: gpt-6.2-astra
authored_by: MYOS2-LEAD-002-CODEX-DESIGN-182
designer_task_id: 01a268d0-6948-7b31-9536-c2fee7d01745
publication_assignment: MYOS2-A-X14
coordinator_task_id: 01a22f30-ddbe-7641-aeca-413102bb53f7
client_model: gpt-6.2-astra
client_reasoning_effort: max
model_per_owner: gpt-6.2-astra / max
backend_attestation: UNATTESTED
date: '2026-12-12'
date_timezone: Asia/Shanghai
phase: 2
base_snapshot: time（分支名）
source_pin_short12: a039d9803ade
exec_parent_short12: f604678d9ef1
lead_design_base_short12: 19b18b7871fe
historical_master_short12: e8e60cd19540
direct_master_short12: 265f8a5a04cd
status: final
current_stage: REVIEW_ADOPTED / LEAD_PUBLICATION_G04_PENDING
execution_status: PENDING_RELEASE_READBACK_AND_ACTUAL_DISPATCH
future_author_assignment: UNASSIGNED
future_author_G00: NOT_TAKEN
authorized_window:
- 179
- 180
- 181
- 182
- 183
hold_before_author: 184
adopted_181_technical: PASS_BOUNDED_SOURCE_MODEL
adopted_181_formal: RETURN_DOCUMENTATION
adopted_review_sha256_short12: f5884e8ee90d
D00:
- R181-01
- R181-02
closed_in_181: []
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
result_directory: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/
six:
- MANIFEST.md
- kernel-pci-class-dispatch.md
- facts-and-boundaries.yaml
- kernel-pci-class-dispatch-paths.dot
- deferred-findings.yaml
- evidence.md
lead_publication_paths:
  contract: agent-workspace/lead/MYOS2-LEAD-002/252-kernel-pci-class-dispatch-contract.md
  review: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DEVICE-NUMBER-FIELDS-181-review.md
  checkpoint: agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-12-device-number181-reviewed-pci-class182.md
read_channel: 专用目录内按固定 Git 对象及留存的 GitHub 原始响应逐字复读，四个当前完整 ref 另取远端只读回应。
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
- agent-workspace/README.md
- agent-workspace/conventions.md
- agent-workspace/tasks/00-gpt-task-protocol-v2.md
- agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md
- agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md
- agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md
- agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md
- agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md
- agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md
- agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md
- agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md
- agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md
- agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md
- agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md
- agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-boundaries-07/user-entry-console.md
- agent-workspace/lead/MYOS2-LEAD-002/133-user-console-registration-output-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/164-user-memdev-scalar-io-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-request-handoff-54/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-memdev-scalar-io-115/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-request-handoff-54/request-handoff.md
- agent-workspace/lead/MYOS2-LEAD-002/251-kernel-device-number-fields-contract.md
- mykernel/arch/x86_64/myos/MineOS_PCI.c
- mykernel/arch/x86_64/myos/MineOS_PCI.h
- mykernel/include/linux/device/pci_ids.h
- mykernel/drivers/pci/pci_ids.c
- mykernel/include/uapi/asm-generic/pci_regs.h
- mykernel/drivers/pci/probe.c
- mykernel/include/linux/device/pci.h
- mykernel/init/main.c
- mykernel/include/linux/kernel/asm-generic/int-ll64.h
- mykernel/include/uapi/asm-generic/int-ll64.h
- mykernel/block/genhd.c
- mykernel/include/linux/kernel/kdev_t.h
- mykernel/include/linux/block/genhd.h
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-device-number-fields-181/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-device-number-fields-181/kernel-device-number-fields.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-device-number-fields-181/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-device-number-fields-181/kernel-device-number-fields-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-device-number-fields-181/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-device-number-fields-181/evidence.md
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ELF-INFO-FIELDS-180-review.md
- agent-workspace/results/MYOS2-DR-003/init-sequence.md
- agent-workspace/results/MYOS2-DR-003/trim-analysis.md
input_identities:
- lead@19b18b7871fe | agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md | Blob ddc6117ded77 | L1–610
- lead@19b18b7871fe | agent-workspace/README.md | Blob 1deef3891013 | L1–52
- lead@19b18b7871fe | agent-workspace/conventions.md | Blob ca21465d1319 | L1–63
- lead@19b18b7871fe | agent-workspace/tasks/00-gpt-task-protocol-v2.md | Blob ebb0e304cf48 | L1–117
- lead@19b18b7871fe | agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md | Blob 4d22d565ab9e | L1–108
- lead@19b18b7871fe | agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md | Blob a0156f00594d | L1–41
- lead@19b18b7871fe | agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md | Blob 9a8b0d039cef | L1–45
- lead@19b18b7871fe | agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md | Blob 2dd70d822b3b | L1–79
- lead@19b18b7871fe | agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md | Blob 3b92828411e5 | L1–68
- lead@19b18b7871fe | agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md | Blob ae8f04daa248 | L1–58
- lead@19b18b7871fe | agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md | Blob c84b0e04c524 | L1–65
- lead@19b18b7871fe | agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md | Blob a66d24912f6f | L1–68
- lead@19b18b7871fe | agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md | Blob 9ad1f8667620 | L1–140
- lead@19b18b7871fe | agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md | Blob 5f2b12f75534 | L1–59
- lead@19b18b7871fe | agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md | Blob 56dddd4d796d | L1–67
- lead@19b18b7871fe | agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md | Blob 968a986742bb | L1–122
- H07 | 341c0ed276d6 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-boundaries-07/user-entry-console.md | Blob a208e4ed3c0c | L4–5, 255–259
- H95 | ee2b7f4f92fc | agent-workspace/lead/MYOS2-LEAD-002/133-user-console-registration-output-contract.md | Blob 70f344156c84 | L6, 8, 40–49
- H115C | ee2b7f4f92fc | agent-workspace/lead/MYOS2-LEAD-002/164-user-memdev-scalar-io-contract.md | Blob 2cc6691f9206 | L4–5, 72–76
- H54 | 341c0ed276d6 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-request-handoff-54/evidence.md | Blob 829cd760da15 | L4, 183–189, 202–207
- H115E | 341c0ed276d6 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-memdev-scalar-io-115/evidence.md | Blob 7e4475968f89 | L1–3, 654–701
- O54 | f604678d9ef1 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-request-handoff-54/request-handoff.md | Blob 10c3534b70e9 | L4, 32–36
- C251 | 19b18b7871fe | agent-workspace/lead/MYOS2-LEAD-002/251-kernel-device-number-fields-contract.md | Blob 09d94413b4d8 | L1–396
- M | a039d9803ade | mykernel/arch/x86_64/myos/MineOS_PCI.c | Blob 94adb94f7e6f | L39–46, 57–85, 176–179, 183–219
- H | a039d9803ade | mykernel/arch/x86_64/myos/MineOS_PCI.h | Blob 2196214e9d7c | L16–35, 69–73
- I | a039d9803ade | mykernel/include/linux/device/pci_ids.h | Blob 337d6cd98111 | L10–161
- T | a039d9803ade | mykernel/drivers/pci/pci_ids.c | Blob 49bf00cecb6a | L1–141
- R | a039d9803ade | mykernel/include/uapi/asm-generic/pci_regs.h | Blob c94ea649681d | L38–39, 71–74
- G | a039d9803ade | mykernel/drivers/pci/probe.c | Blob e808a2e9aa98 | L80–85, 111–115, 147–150
- D | a039d9803ade | mykernel/include/linux/device/pci.h | Blob ea7f708f9879 | L500–516
- J | a039d9803ade | mykernel/init/main.c | Blob 06a900f8d509 | L261, 270–289
- Y | a039d9803ade | mykernel/include/linux/kernel/asm-generic/int-ll64.h | Blob 101d49bbd30f | L11, 13–19
- N | a039d9803ade | mykernel/include/uapi/asm-generic/int-ll64.h | Blob 14802a5ae5f4 | L14, 20–27
- C04D | a039d9803ade | mykernel/block/genhd.c | Blob 605a982b099a | L72–74, 84–94, 106–109
- C04K | a039d9803ade | mykernel/include/linux/kernel/kdev_t.h | Blob bf05dd06471e | L7–12
- C04G | a039d9803ade | mykernel/include/linux/block/genhd.h | Blob 6d9b3ba5295b | L24, 94–96, 159–161
- EXEC181 | f604678d9ef1 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-device-number-fields-181/MANIFEST.md | Blob 5e7cf0fe1ade | L1–809
- EXEC181 | f604678d9ef1 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-device-number-fields-181/kernel-device-number-fields.md | Blob e6a81cadd00f
  | L1–351
- EXEC181 | f604678d9ef1 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-device-number-fields-181/facts-and-boundaries.yaml | Blob d27f8feacdc4
  | L1–1469
- EXEC181 | f604678d9ef1 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-device-number-fields-181/kernel-device-number-fields-paths.dot |
  Blob 76e37d5e8b4f | L1–367
- EXEC181 | f604678d9ef1 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-device-number-fields-181/deferred-findings.yaml | Blob 3dc3a8a1770b
  | L1–904
- EXEC181 | f604678d9ef1 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-device-number-fields-181/evidence.md | Blob 630578d66c02 | L1–487
- CANARY | a039d9803ade | mykernel/scripts/options_flags.cmake | Blob 6019436417ad | L1–85
- CANARY | e8e60cd19540 | mykernel/scripts/options_flags.cmake | Blob 69f129d529fe | L40
- CANARY | 265f8a5a04cd | mykernel/scripts/options_flags.cmake | Blob 6019436417ad | L41
- CANARY | a039d9803ade | mykernel/debug/panic.c | Blob 2e9d5b195559 | L79
- CANARY | e8e60cd19540 | mykernel/debug/panic.c | Blob a66882bf491d | L79
- CANARY | 265f8a5a04cd | mykernel/debug/panic.c | Blob 2e9d5b195559 | L79
- STARTUP | 265f8a5a04cd | agent-workspace/conventions.md | Blob ca21465d1319 | L6
- REV180 | 19b18b7871fe | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ELF-INFO-FIELDS-180-review.md | Blob 64aa3e623e0a | L207–215, 217–226
design_rule_readback:
  short_sha256: 87c2f563b005
  project_count: 16
  work_order: §31 / L610
  profiles:
    project_guidance: required
    meta_agent_guidance: required
    mnemosyne_guidance: 'no'
    mnemosyne_receive_format: task_local_only
    mnemosyne_naming: required
  ma_release: 1.1-r10.359
  ma_body: 15 项，FULL-RULES L1–572
  selected_inputs:
  - Meta-Agent@016ab9422da4 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/06-independent-design/49-common-guidance-1.1-r10.359-release.md | L1–17 |
    文件 747381e11a89 / 选段 747381e11a89
  - Meta-Agent@590e4eb16508 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/04-pack.md | L1–35
    | 文件 d93ef66c34dc / 选段 d93ef66c34dc
  - Meta-Agent@590e4eb16508 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/05-distribution.md
    | L1–33 | 文件 2895ff5b585b / 选段 2895ff5b585b
  - Meta-Agent@b234c6c91a2e | current/behavior-guidance-entry.md | L1–49 | 文件 b6f90a7ded46 / 选段 b6f90a7ded46
  - Meta-Agent@b234c6c91a2e | agent-guidance/model-registry.md | L1–94 | 文件 d028276fd654 / 选段 d028276fd654
  - Mnemosyne@273f02080353 | README.md | L1–44 | 文件 6470d9888f7e / 选段 6470d9888f7e
  - Mnemosyne@273f02080353 | commands/receive-mnemosyne-handoff.md | L1–86 | 文件 27c9c8ae49f3 / 选段 27c9c8ae49f3
  - Mnemosyne@273f02080353 | current/human-approved-spec.md | L186–205 | 文件 6565dda20b88 / 选段 2bdde7d5727a
  - Mnemosyne@273f02080353 | notes/registries/project-research-display-name-registry-v0.1.md | L445–595 | 文件 44623fc0b5cd / 选段 cac638b16b60
  - MA 1.1-r10.359 | README.md | L1–19 | 文件 2022395d8ee4 / 选段 2022395d8ee4
  - MA 1.1-r10.359 | archive/agent-guidance/norm-candidates/README.md | L1–94 | 文件 8a04c2610fe0 / 选段 8a04c2610fe0
  - MA 1.1-r10.359 | FULL-RULES.md | L1–572 | 文件 c875594cc212 / 选段 c875594cc212
design_evidence:
  owner_turn: 01a2685d-f24d-7a82-bc58-d4b769f61f55
  owner_resume: ebf56413eaba
  dispatch: 9b6dc0daf1cd
  adoption: 57fcdb60b4aa
  actual_exec_G04: 2f39bf8d44f5
  freeze: 49e4dc2122ca
  author_final: 7af145c028a0
  raw_review_lines: L101、105、107–113
  selected_refs_utc8: '2026-12-12T14:03:54+08:00'
startup_selfcheck_quote: 2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。
branch_canary_quotes:
  historical_time_vs_master:
    flags:
      time: "\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\"
      historical_master: "\t-m64 -mcmodel=large -fPIE \\"
    panic:
      time: "\tthis_cpu = smp_processor_id();"
      historical_master: "\tthis_cpu = raw_smp_processor_id();"
  current_master_vs_time:
    flags:
      current_master: "\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\"
      time: "\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\"
    panic:
      current_master: "\tthis_cpu = smp_processor_id();"
      time: "\tthis_cpu = smp_processor_id();"
self_check:
  verified_claims: 0
  quotes_reconfirmed: 0
  downgraded_to_inferred: 0
open_questions:
- R181-01 与 R181-02 须由 182 独审分别裁定。
- 八条已判闭历史文档项与十八条原技术待证按各自依据承接。
- 实际活动定义、真实设备配置读数、表内容、已调用驱动和后续效果待证。
---

# 第 182 批合同　PCI 类别字段、名称表与驱动入口

本批回答维护 PCI 类别表时会遇到的三个问题。扫描器用哪一次配置读取决定名称？多个表项的类别值相同时，名称按什么顺序写入？哪些具体值能到达 NVMe、XHCI 的初始化调用点？作者在固定源码上重建八例，另用相同题给字对照通用 PCI 路径的字段拆分。另有 181 留下的两项文档补正，独审须分别裁定。范围限一名作者、一次独审、六件交付。[扫描器](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/MineOS_PCI.c#L193) · [名称表](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/pci/pci_ids.c#L5) · [通用 PCI 字段](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/pci/probe.c#L147)

## 181 已采纳的裁定

181 作者 MYOS2-LEAD-002-CODEX-EXEC-41（`01a268ad-2a8f-7441-9297-72e9daa2e2fb`，gpt-6.2-sol / max）的六件发表于 `f604678d9ef1`，唯一父 `341c0ed276d6`。2,410 个旧非树项原样保留，发表后共 2,416 项。X14 在 13:34:14 回读执行发表，作者本人于 13:35:41 回读并停笔。独审 MYOS2-LEAD-002-CODEX-REVIEW-181（`01a268c0-55bf-7612-96c7-f02098f66822`，gpt-6.2-astra / max）的具名原件摘要为 `f5884e8ee90d`。X14 已采纳十个案例的技术裁定 `PASS_BOUNDED_SOURCE_MODEL` 和正式裁定 `RETURN_DOCUMENTATION`。作者与独审的 P6 均为 16/16/0，两份图各 34 节点、42 边，字段相合。本批没有新判闭，当前 D00 为 R181-01、R181-02。181 作者清单中 D00 的旧值保留其交付时点。182 作者从实际发表的同轮 lead 回取具名前言及原件，记录两项裁定的发表版行段、短提交和 Blob。[181 作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7645490714) · [181 冻结目录](https://github.com/08822407d/MyOS2/tree/f604678d9ef1/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-device-number-fields-181)

### R181-01　同一 C04 的数学量与两路求值范围

源头为 C251 L273–287（输入 L282、次序 L285 与 L287）、181 主件 L329、332、340，事实件 L939–977（L962、964），证据件 L449–459（C04 行 L456）。源文件 C04D L72–74、84–94、106–109，C04G L24、94–96、159–161，C04K L7–12。原件固定身份均见本合同头。发表版 181 独审中“C04 的独立区间量”一项是补正依据。[251 输入与判据](https://github.com/08822407d/MyOS2/blob/19b18b7871fe/agent-workspace/lead/MYOS2-LEAD-002/251-kernel-device-number-fields-contract.md#L282) · [181 事实件](https://github.com/08822407d/MyOS2/blob/f604678d9ef1/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-device-number-fields-181/facts-and-boundaries.yaml#L939) · [181 证据件](https://github.com/08822407d/MyOS2/blob/f604678d9ef1/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-device-number-fields-181/evidence.md#L456)

在 **182 的 facts-and-boundaries.yaml 与 evidence.md** 各交一份可以独立读清的 C04 补正。两件分开登记原题、源守卫、原事实、原证据、原主件、已发表 181 评审的实际输入与物理行。使用相同字段键和值，逐项区别下列记录。

| 组 | 要复算、列明的字段 |
| --- | --- |
| 题给输入与无条件数学量 | major=8、first_minor=1048560、minors=0。静态记录 `input_sum=1048560`、独占容量 `capacity=1048576`、`capacity_minus_input_first=16`，标明与执行分开的数学来源。 |
| 源序 | 显式主号进入 L84，零数量触发 L85 的判断并于 L86 返回 `-EINVAL`。列 L74 已取对象、数量未写回、其字段仍为 0。其后源式和、类型比较、编号和 helper 比较均填 `NOT_EVALUATED`。分别列编号赋值与 `device_add` 调用点是否可达。 |
| 独立区间路 | 首先检验数量非零。此例在该守卫停止。把 `effective_count`、守卫后的 `remaining_capacity`、`quantity_within_remaining` 全填 `NOT_EVALUATED`，赋号可达性记 false。上组的 16 只在静态题给算术字段出现。 |

两件都要给源序与独立路的早返、两路是否到达赋号、字段差量（含未求值）及证据键。事实件和证据件冻结后逐键核等。独审从 C251 与 C04D/K/G 重新求值，从发表的**两份**新成品各取真正字段、Blob 和物理行，给 R181-01 单独的 CLOSED 或 OPEN 及理由。原始事实 L964 与证据 L456 各自保留，补正落在 182 新件。

### R181-02　三处旧任务标识及其内容

181 主件来源表 L174–225、消费映射 L232–264、旧标识实际使用 L346–349。其中三条历史标识准确，但各自的原始 `followup_id` 行在主件自己的输入范围外。182 **主件**须在自己的 `inputs_read` 及逐项 `input_identities` 登记原件，再在正文把标识、原头、旧内容和 181 实际用法连到相同输入键。每项抄录以下直接标识行并保留原有行段。历史标识为普通来源定位，不计本批正式源码引文。

| 原件 | 必须增列的本人原头 | 同件继续保留的旧输入及消费 |
| --- | --- | --- |
| H07，执行历史 `341c0ed276d6`，Blob `a208e4ed3c0c` | L4 `followup_id: CORE-USER-BOUNDARIES-07` | L5、255–259。GAP-U05 与 console (5,1)，181 主件 L346。 |
| H95，lead 历史 `ee2b7f4f92fc`，Blob `70f344156c84` | L6 `followup_id: CORE-USER-CONSOLE-REGISTRATION-OUTPUT-95` | L8、40–49。控制台输出与登记任务范围，181 主件 L348。 |
| H115C，同一历史 lead，Blob `2cc6691f9206` | L4 `followup_id: CORE-USER-MEMDEV-SCALAR-IO-115` | L5、72–76。普通读写任务范围，181 主件 L349。 |

H54 L4、183–189、202–207 保留 RH54-A14、RH54-A16 的来源。H115E L1–3、654–701 保留 MD115-E063 至 E067 原条目。二者原定位充分。独审从三个固定 Blob 分别取原头与既有内容，用 182 新主件独立还原三条，核到每条输入、引文、消费、原行与发表版行，再给 R181-02 单独的 CLOSED 或 OPEN 及理由。作者对两项只报已补正待独审。两项可得不同结论，正式与技术裁定另报。[181 来源表](https://github.com/08822407d/MyOS2/blob/f604678d9ef1/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-device-number-fields-181/kernel-device-number-fields.md#L174) · [181 历史消费](https://github.com/08822407d/MyOS2/blob/f604678d9ef1/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-device-number-fields-181/kernel-device-number-fields.md#L346)

## 本批的源码与既有覆盖

下表和合同头 `input_identities` 一起限定物理范围。固定 `time@a039d9803ade`，十件新题输入。另有 C04 三件、两处基线文件及历史材料。

| 源键 | 软件中的作用 | 关键行 |
| --- | --- | --- |
| J | `mykernel/init/main.c` 的 `kernel_init` 中扫描调用 | 261、270–289 |
| M | `mykernel/arch/x86_64/myos/MineOS_PCI.c` 的读接口、头字段、扫描及匹配循环 | 39–46、57–85、176–179、183–219 |
| H | `mykernel/arch/x86_64/myos/MineOS_PCI.h` 的头字段和函数原型 | 16–35、69–73 |
| I | `mykernel/include/linux/device/pci_ids.h` 的表类型、常量、同值别名 | 10–161 |
| T | `mykernel/drivers/pci/pci_ids.c` 的表项构造、有序初始化和终止行 | 1–141 |
| R | `mykernel/include/uapi/asm-generic/pci_regs.h` 的 ID 与 class/revision 偏移 | 38–39、71–74 |
| G | `mykernel/drivers/pci/probe.c` 的 `pci_class` 及 `pci_setup_device` 赋值 | 80–85、111–115、147–150 |
| D | `mykernel/include/linux/device/pci.h` 的 `class` 和 `revision` 成员 | 500–516 |
| Y、N | 内核别名 u8/u32 与底层候选 unsigned char/unsigned int | Y 11、13–19，N 14、20–27 |

设计时在固定 lead `19b18b7871fe` 的本主线目录（783 路径）和固定 exec `f604678d9ef1` 的本执行工单目录（1,246 路径）搜索 `CCSCPIF`、`pci_idnames`、`analysis_PCI_Config`、`scan_PCI_devices`、`pci_setup_device`、`PCI_CLASS_SERIAL_USB_UHCI`，各词在两处的文件内容均为零命中。范围限上述两树。较早 DR-003 的 `init-sequence.md` 引导读者找启动顺序，`trim-analysis.md` 给了驱动裁剪相关符号。按 P11 仅取章节或符号线索。O54 的 `request-handoff.md` L4、32–36 涉及 NVMe/XHCI 请求交接。181 分析的是字符和磁盘设备号。新工作以 M/T/I/R 的直接源码为据，对八个具体读数核名称表遍历、分派与字段对照。成果能让维护者判断增添同值名称项或调整类别常量时，哪些名称写入和调用条件会改变。[54 请求交接范围](https://github.com/08822407d/MyOS2/blob/f604678d9ef1/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-request-handoff-54/request-handoff.md#L32) · [同值 USB 与 IPMI 常量](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/device/pci_ids.h#L128)

### 给定输入及模型前提

每一例都给定一个候选 bus/device/function。`V` 是 M L193 的本次枚举的首次 ID 双字，`VH` 是 M L70 的另一次 ID 双字，`Hword` 是 M L80 的类别双字，`S` 是 M L200 再读的类别双字。表中“—”表示本次枚举已执行 continue，后续未提供输入。G 路是独立的静态字段对照，另给它与 Hword 数值相同的输入 `Gword`。设备对象有效，32 位无符号读数、16 位无符号短整型、8 位无符号字节是题设，候选类型见 H/D/Y/N。对参与的配置读只给返回的整数。通用路径按所指输出实参被写成 Gword 的条件处理。扫描路径取固定表，所遇不透明调用正常返回。后续结论限定到本循环的文字赋值、两处入口是否抵达。记录字段的数值意义，无须假定主机内存字节序。

| 案例 | V | VH | Hword（亦为独立 Gword） | S | 必须能区分 |
| --- | --- | --- | --- | --- | --- |
| P01 | `0x5678ffff` | — | — | — | 首次读低半字的 continue 与其后各步的未到达 |
| P02 | `0x56781234` | `0x56781234` | `0x01080221` | `0x01080221` | NVM I/O 的完整三字节键与入口 |
| P03 | `0x56781234` | `0x56781234` | `0x01080301` | `0x010803fe` | NVM Admin 与 I/O 的区分、同类不同 revision |
| P04 | `0xffff1234` | `0x4321abcd` | `0x01080211` | `0x0c033022` | 高半字全一仍由低半字筛选，头字段与后一次 XHCI 分派分别取数 |
| P05 | `0x12340001` | `0x12340001` | `0x0c0300ab` | `0x0c0300ab` | USB 与 UHCI 同值，两次表内名称赋值的先后 |
| P06 | `0x12340001` | `0x12340001` | `0x0c070010` | `0x0c070010` | IPMI 与 SMIC 同值，重复命中是否触发两处特殊入口 |
| P07 | `0x12340001` | `0x12340001` | `0x0c0331a5` | `0x0c0331a5` | 与 XHCI 相邻的接口值是否满足完整相等条件 |
| P08 | `0x12340001` | `0x12340001` | `0xffffff37` | `0xffffff37` | 输入键等于终止行的类别，首次检查终止条件与可消费表项的次序 |

**第一路。** 按 J/M 源序逐步记录首筛选只用 V 的哪个半字、guard 结果、VH 对应 VendorID/DeviceID、Hword 的 RevisionID/ProgIF/SubClass/ClassCode、S 的三字节查表键以及被丢弃的低字节。展示源码移位与掩码。表内按物理顺序从零逐项走到终止条件，精确列每个命中的零基序号与表行、展开常量及十六进制值、匹配名称序列、循环内最后一次赋值、NVMe/XHCI 各自满足条件的次数与到达调用点的次数。记录空序列、先前值未给定和未进入循环的不同含义。P01 的字段和循环检查标 `NOT_REACHED`，题设没有独立 Gword。P08 把终止条目与普通匹配条目分开登记。要能看出 M L217 是否在一次匹配后继续，以及这种继续对 P05/P06 的影响。

**第二路。** 对题给无符号数用整数除法、余数和按 256 的加权和分别拆与合，用独立流程重建 VH 两个半字、Hword 四字节、S 的键。以 Hword 作 Gword 的数值对照，用 G L82–84、147–150 和 D 字段重建 revision/class，与 M 对应字段按字节重组比较。P04 辨明 M 两次读取值不同，比较图单列“同一给定值”，并区分源码中真实的 G 调用和 M 调用。另从 T 的完整初始化及 I 建立每个数值对应的**有序多行**关系，为八例独立求匹配行、写名和两处入口次数，核回第一路。给出终止行物理行与零基序号、终止前条目数、不能解析的标识及其数量。全表每一项须能还原常量，报告两个具体同值组的原常量行、原表行及序号。可用精简表映射，仅展示八例相关命中或零命中的充分依据。两路给出字段、顺序、计数的逐案差异及具体来源。查找结束仅表述循环自己的最后一次名称赋值，未匹配时先前名称记题设未给。初始化函数内的状态和外设活动归入待证。

图中的来源至少包括首读、守卫、VH 与 Hword 两次配置读取、头字段、S 的独立读取、表常量与终止、按序命中与名称写入、两处特殊条件和调用点、通用路径的读取和成员赋值。每条边区分数据、控制、调用及独立数值对照。条件按精确比较与 guard 可达性填写。P04、P05/P06、P08 均须由图和证据中的实际字段复原。图止于调用点与字段赋值，YAML 和 DOT 均表达同一有界关系。

## 逐窗引文和逐件证据

E01–E12 是执行交付唯一的十二项强制源码引文，设计合同本身 P6 为 0/0/0。下表每行指向固定源码的函数体或宏定义，作者从 Git Blob 原样取字节。散列为连同各行行末 LF 的 SHA-256 短 12。制表符和空行按原样保留。头文件中的数组声明、常量表、结构成员与全局初始化是普通定位，分别列原路径、函数或标识、Blob、物理行与消费范围。G01 指本合同八行题设和前提，G02 指两个补正要求 / 发表后从实际合同对象补齐物理行。

| 窗 | 源键与定义 | 物理行 | 字节 / TAB | SHA-256 短 12 | 核对内容 |
| --- | --- | --- | --- | --- | --- |
| E01 | J / `kernel_init` | 288 | 21 / 1 | `f90b6db8a834` | 启动顺序中 scan_PCI_devices 调用点 |
| E02 | M / `scan_PCI_devices` | 193–195 | 141 / 14 | `d8abfe0a0f04` | V 的低十六位筛选、继续枚举 |
| E03 | M / `scan_PCI_devices` | 197–200 | 228 / 12 | `c4444908cd4e` | 独立的分析调用与 S 读取 |
| E04 | M / `analysis_PCI_Config` | 70–72 | 134 / 3 | `0985bb374d6b` | VH 的两个半字 |
| E05 | M / `analysis_PCI_Config` | 80–84 | 216 / 5 | `96160b3cffcc` | Hword 的四字节赋值 |
| E06 | G / `pci_class` | 82–84 | 84 / 3 | `9693d15586e8` | 通用 PCI 帮助函数读出完整字 |
| E07 | G / `pci_setup_device` | 147–150 | 108 / 5 | `12ab2ca6dfb1` | 帮助函数调用及两个不同宽度的赋值 |
| E08 | T / `PCI_ID_NAME` | 3 | 60 / 0 | `8dc4fb4a0bfb` | 表项中 class/name 的构造 |
| E09 | M / `scan_PCI_devices` | 203–206 | 132 / 17 | `b9f061ac0660` | 索引初值、终止与可匹配条件 |
| E10 | M / `scan_PCI_devices` | 208–211 | 119 / 19 | `41a329426f17` | 匹配后赋名、NVMe 条件及调用 |
| E11 | M / `scan_PCI_devices` | 213–217 | 102 / 23 | `0269aa037592` | XHCI 条件、调用与循环步进 |
| E12 | R / `PCI_CLASS_REVISION` | 71 | 80 / 5 | `1d8fb238d7a4` | 配置类别与 revision 使用的偏移定义 |

普通输入至少覆盖 H L21、26–35，I L14–18、35–36、128–137 与全表用到的定义，T L5–141（含 15–16、102–106、110–111、140），R L38–39、71–74，D L514–515，Y/N 的整数别名、M 中各读取与真实调用边，以及表中每个动作需要的控制条件。十二个窗口可共同支撑一个断言，单窗未覆盖的常量或控制依赖另引对应普通输入。更新原题 G01/G02 与发表版 181 评审的路径、短提交、Blob 及实际行号。文档补正必须引用原始 181 输入，不能用本合同的摘录替代。

### 待证、判闭及重开

以 `exec@f604678d9ef1` 的 `kernel-device-number-fields-181/deferred-findings.yaml`（完整路径在头部，Blob `3dc3a8a1770b`）为继承载体。八个历史文档项各自保持已有判闭及原判闭出处，181 无新闭项。182 两项补正各为 `OPEN / PENDING_INDEPENDENT_REVIEW` / 独审逐项对照交付两件或三处原头，给明确判闭依据或所缺原行、所在成品与下一步。不要把源模型通过当成文档项已闭。下表是各项在 181 载体的实体行段，作者逐项保留原始全限定 ID、种类、状态、前提、影响、已知／未知及重开条件。在新件登记可解回原条的有界来源。允许逐条引用完整原字段而省去重复全文。

| 项 | 各项在 181 待证件的物理行 |
| --- | --- |
| R173-01 / R174-01 / R175-01、02 / R176-01、02 | 284–314 / 315–336 / 337–360、361–384 / 385–408、409–432 |
| R179-01、02 | 433–459、460–486。另核 `19b18b7871fe` 的 180 发表版主审 L207–215、217–226，两条分别判闭。 |
| U174-01、02 / U175-01、02 / U176-01、02 / U177-01、02 | 488–507、508–527 / 528–547、548–567 / 568–587、588–607 / 608–627、628–647 |
| U178-01、02、03、04 / U179-01、02 / U180-01、02 | 648–667、668–687、688–707、708–727 / 728–747、748–767 / 768–782、783–797 |
| MyOS2:181:U181-01、MyOS2:181:U181-02 | 799–853、854–904。前者的活动类型、工具链和 ABI，后者的真实输入、设备登记与 I/O 均为 `needs_evidence`。 |

新题留下实际活动翻译单元及 ABI、真实 PCI 读值与读间一致性、运行时名称及入口活动等待证。可按共享前提合并为少量有独立重开条件的条目，用本批新 ID，给本批已知范围、影响、需要的证据与阶段停止点。D00 只列文档事项。技术待证沿用的十八条各自保留。[181 继承及新增待证](https://github.com/08822407d/MyOS2/blob/f604678d9ef1/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-device-number-fields-181/deferred-findings.yaml#L283) · [180 发表版裁定](https://github.com/08822407d/MyOS2/blob/19b18b7871fe/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ELF-INFO-FIELDS-180-review.md#L207)

### 六件交付

执行发表时仅新增 `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/` 中下列六个文件。各件有自己的 `task_id`、`track_id`、`followup_id`、`record_type`、`evidence_class`、`produced_by`、`model_per_owner`、`date`、`base_snapshot`、`inputs_read`、`status`、`open_questions`。另列本人实际角色、UUID、可见型号和档位、后端认证状态及发表经办。Markdown 用前置头，YAML 用根字段，DOT 用合法首部注释。每件仅登记自己真正消费的输入。路径、固定提交短 12、Blob 短 12、物理行段、符号或条目名与本件消费处能互相定位。一条记录同时用到历史身份与内容时，标识原行与正文原行都要登记。

| 文件 | 可验收的内容 |
| --- | --- |
| `MANIFEST.md` | 六件目录、作者实收与首次 G00、四头两 PR、真实读账、双栏金丝雀、八例及两项文档补正的交付位置、P1/P6/P9 和运行状态。最后冻结清单，以外置回执记录其自身 Blob。 |
| `kernel-pci-class-dispatch.md` | 八例结果、读取顺序、两路对照、顺序覆盖的两个别名、终止边界及维护含义。本件完成 R181-02 三处独立来源补正，保留原有五个历史输入及其作用。 |
| `facts-and-boundaries.yaml` | 结构化输入、所有评估状态、逐案数值／命中／入口、两路差量，有序多值关系、图节点边及证据键。另有 R181-01 的完整 C04 补正。 |
| `kernel-pci-class-dispatch-paths.dot` | 可读的节点与有向边、稳定 ID、类型、条件、值表达式和证据键。图中文字直接可核。Graphviz 为 `NOT_RUN`。 |
| `deferred-findings.yaml` | 独立呈现两项待裁文档补正，八项历史判闭和十八项技术待证逐项传承，新题待证按实际条件另列。 |
| `evidence.md` | 十二个强制窗、普通定位、八例两路复算与表扫描的独立证据、C04 同键同值的补正、两份冻结图的逐字段复核。 |

先冻结事实件和 DOT，再从**两个实际成品的原字节独立读取**图段。证据件自己的输入索引列二者完整结果相对路径、各自预发表成品 Blob 与确切行段。冻结前未知的新执行提交在执行 G04 用正式收据绑定，禁止提前猜提交或形成自引用。逐个比较节点 `id,label,kind` 和边 `id,source,target,kind,condition,value_expr,evidence_keys`（证据键按合同声明的顺序或集合正规化）。分别报两侧节点数、边数、缺项、多项、重号、悬空端点、未解析证据键及逐字段差异。还需把 P04 分离读数／入口、P05 的第二个名称写入、P08 终止三个例子的真实边字段、两份成品物理行及原码证据列出。图数量或共同生成器的数据本身不足以证明两份实际产物相合。清单、证据、手工例及自检引用已冻结的字节。

### 历史金丝雀、实时身份与 P9

| 检验 | 选项行 | panic 行 | 结果用途 |
| --- | --- | --- | --- |
| 固定 time `a039d9803ade` 对旧 master `e8e60cd19540` | `mykernel/scripts/options_flags.cmake`，time L41 Blob `6019436417ad`，旧 master L40 Blob `69f129d529fe` | `mykernel/debug/panic.c` L79，time Blob `2e9d5b195559`，旧 master Blob `a66882bf491d` | 合同头保存四个逐字原行。本侧各 1，对侧各 0。以旧 master 作历史排他见证。 |
| 固定 time 对现行 direct master `265f8a5a04cd` | 两侧 L41 同 Blob `6019436417ad`，同一原行各 1 | 两侧 L79 同 Blob `2e9d5b195559`，同一原行各 1 | P9 第 7 项的实时文本排他前提已经失效。现行身份按完整引用名与实际完整提交对象独立复核。 |

现行 master 的第一父为旧 master、第二父为固定 time。树 `6573fbc8756d` 中 `agent-workspace/` 的 149 个非树项逐路径、类型、模式、对象等于第一父相同子树，其余 1,107 项等于第二父相同部分。两份旧快照保留。设计复取的完整 ref 为 `refs/heads/agent/MYOS2-LEAD-002` @ `19b18b7871fe`、`refs/heads/claude/dazzling-cori-q0dnyt` @ `f604678d9ef1`、`refs/heads/time` @ `a039d9803ade`、`refs/heads/master` @ `265f8a5a04cd`。四者均为 commit。实时比对保留完整 OID 于私有原回应，公开材料取实际短 12。PR base 缓存 `de3bb1df906a` 单列。181 执行 G04 当时的 PR16 为 Open/Ready，PR17 为 Open/Draft，base 均 master。顶评／reviews／行评分别为 18/1/0 与 364/30/0。正文当时分别 65,532 与 65,507 UTF-16 单元。作者从自己首次 G00 重取同轮真实状态与实际分页。

本任务适用 `agent-workspace/tasks/00-gpt-task-protocol-v2.md` 全部十三条。P1 六件分别扫大小写十六进制连续 40 字符，计数应各为 0。P2/P6/P9 第 1–5、13 项逐个核文件存在、物理行界、符号定义体、原样引文、断言能否由该窗支持。正式标签只出现在证据件，按表中六件顺序的预期为 0、0、0、0、0、12。实测后填 P6，全部逐窗通过才记 12/12/0。P3/P9 第 7、8 项按上表分别回读历史与实时引用，并取实际 direct master 公约 L6 完整原句和真实读取通道。P4 的否定断言限固定配置输入与本批给定的条件／表，不外推到项目全局。涉及配置的否定要回取选项原文与依据。P5/P9 第 6 项核外源及具体 URL，无外源时记录零。P7 的资料缺口带查过的范围。P8 保留旧件，按本合同在新目录补正。P9 第 9、10、12 项记录纯静态交付的实际适用性，第 11 项核运行措辞。P10、P12、P13 分别落实工件形式、规模和具名来源。阶段 2 中预处理、项目代码或脚本、编译、链接、Graphviz、设备访问、VM、实机、项目运行及完整本地 P9 统一 `NOT_RUN`。允许独立的只读取证与纯文本算术。工程源码、构建文件、设备接口及外围工作区在本批写区之外。

## 发令、首次 G00、作者停笔、独审及暂停

1. 本轮设计交回为 2/5，X14 此前首发合同 12 批。X14 在现有 lead 同一提交串行发表 181 具名独审及采纳、252 合同、检查点。原 PR17 发令、PR16 导航，经真实 G04 回读后才记 3/5、X14 首发 13 批。此后才按 gpt-6.2-sol / max 路由实名派 182 作者，登记其唯一标记。183 的裁定和 184 合同均实际发表回读后停在 184 作者派单之前。上下文与角色去重用量按工作令 §30–31 的实际可见值记账。
2. 新作者按派单原生身份独立接收并实读项目 16 项（主工单至 §31 L610）、MA 共用 1.1-r10.359 全文与配套入口、Mne 局部接收与命名。本人逐文件留读账、角色映射及真实 TASK_RECEIVED。G00 在新发令后亲自取四个完整 ref、对象类型与完整值，读发表版 181 主审、252 合同、检查点，用真实 lead 和 Blob 填行号。核唯一执行父 `f604678d9ef1`、目标目录为空、发表锁可用。复读两 PR 正文／头／base／状态，顶评、reviews、行评分开从首页直至空页，核实际作者专属正式回执初始为零。发生引用变化先保留原快照，复核受影响的基线。
3. 作者完成 G01–G03，交六件冻结原字节、六个短 Blob、总字节、实际 P1/P6、自检和短回执。X14 独占正式发表，临写前重核四头、全页、标记与预期父。对照执行旧树 2,416 项逐路径、类型、模式与对象相同，新提交为唯一父并仅多六件。GitHub 写入暂态异常先核远端是否已生效，再按 63 号间隔重试（通常首次加三次）。保留 expected-head 与 force=false，遇未知并行写入停该写操作。记录每次实际尝试、等待、结果与直接回读，分别记录工具可见性和仓库权限。按 198 号以仓库原件和短回执交付。
4. 实际作者本人在发表后 G04 核固定提交、活动 Contents、固定 Contents、API Blob 原字节，重取四引用、两 PR 全页与唯一真实回执。确认 `READY_FOR_MAINLINE_REVIEW`、`mainline_acceptance=PENDING` 与 `STOP_WRITING` 后结束作者权限。另派未参与设计／创作的 Astra/max 独审，从固定源和六件原字节独立重算八例、有序别名、终止边、十二窗 P6 及成品双图，核四引用与双栏金丝雀。须分别给出 R181-01、R181-02 的裁定及每处复查的实际成品位置，再给本批有界技术与正式裁定。原技术待证及阶段状态独立记录。随后 X14 核流程与范围，按实采纳，另派具名设计者设计下一合同。

设计原件署名 `MYOS2-LEAD-002-CODEX-DESIGN-182`，实际实例 `01a268d0-6948-7b31-9536-c2fee7d01745`，派单可见 `gpt-6.2-astra / max`，后台独立认证 `UNATTESTED`。发表经办 MYOS2-A-X14。2026-12-12（上海）。
