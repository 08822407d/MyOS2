---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194
role: author
product: MANIFEST.md
record_type: author_delivery_manifest
evidence_class: 成品、取数入口及固定发表回读
authored_by: MYOS2-LEAD-002-CODEX-EXEC-54
author_task_id: 01a26fb9-7420-7490-866e-7b90cf8c630b
produced_by: gpt-6.2-sol
client_model: gpt-6.2-sol
client_reasoning_effort: max
model_per_owner: gpt-6.2-sol / max
backend_attestation: UNATTESTED
publication_assignment: MYOS2-A-X15
coordinator_task_id: 01a26a95-55c4-74d2-9dcc-b5e70c61629d
coordinator_model_per_owner: gpt-6.3-astra / ultra
date: '2026-12-13'
date_timezone: Asia/Shanghai
phase: 2
base_snapshot: time（分支名）
source_pin_short12: a039d9803ade
historical_master_short12: e8e60cd19540
direct_master_short12: 265f8a5a04cd
lead_short12: 9fd9d54f51f3
exec_parent_short12: 6d5a42f56122
read_channel: mixed
read_channel_detail: 固定本机 Git 原字节与普通值。本人首次 G00 和固定入参另以 GitHub GET 核回。
status: final
author_state: FROZEN_CANDIDATE
publication_status: PENDING_X15_PUBLICATION
mainline_acceptance: PENDING
actual_G04: PENDING_X15_PUBLICATION
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
project_programs_and_scripts: NOT_RUN
preprocess: NOT_RUN
build: NOT_RUN
link: NOT_RUN
graphviz: NOT_RUN
vm: NOT_RUN
real_io: NOT_RUN
security_tests: NOT_RUN
open_questions:
- CORE-KERNEL-ATA-FLUSH-CAPABILITY-193::R193-01 已补正，待具名独审。
- MyOS2:194:U194-01 待能对应固定源的装入对象，以及同一命令的分支输入和去向记录。
- 延期件保留 43 个既有技术待证的完整 ID 和原重开条件。
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
- agent-workspace/conventions.md
- agent-workspace/tasks/00-gpt-task-protocol-v2.md
- agent-workspace/README.md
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
- agent-workspace/lead/MYOS2-LEAD-002/264-kernel-ata-protocol-classification-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-13-ata-flush-capability193-reviewed-ata-protocol-classification194.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-FLUSH-CAPABILITY-193-review.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/kernel-ata-flush-capability.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/kernel-ata-flush-capability-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/evidence.md
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
input_versions:
  WO:
    path: agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
    commit_short12: 9fd9d54f51f3
    git_blob_short12: ddc6117ded77
    sha256_short12: 199d80aca4e3
    bytes: 90690
    source_identity: 工作令任务号和原标头 produced_by
    source_identity_lines:
    - 2
    - 7
    uses:
    - lines:
      - 600
      - 610
      data: 第 31 条分工、本人实读与作者停点。
      url: https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L600-L610
    - lines:
      - 1
      - 610
      data: 作者本人实际接收的 MyOS2 现行规范范围。
      url: https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L1-L610
    - lines:
      - 600
      - 610
      data: 工作令第 31 条的实读和分工
      url: https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L600-L610
  CO:
    path: agent-workspace/conventions.md
    commit_short12: 9fd9d54f51f3
    git_blob_short12: ca21465d1319
    sha256_short12: 78cf52c177ed
    bytes: 6041
    source_identity: 文件标题
    source_identity_lines:
    - 1
    - 1
    uses:
    - lines:
      - 6
      - 6
      data: P6 启动原句。
      url: https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/conventions.md#L6
    - lines:
      - 1
      - 63
      data: 作者本人实际接收的 MyOS2 现行规范范围。
      url: https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/conventions.md#L1-L63
  P:
    path: agent-workspace/tasks/00-gpt-task-protocol-v2.md
    commit_short12: 9fd9d54f51f3
    git_blob_short12: ebb0e304cf48
    sha256_short12: 3a38f239f4a8
    bytes: 10239
    source_identity: 协议版本及起草人
    source_identity_lines:
    - 3
    - 11
    uses:
    - lines:
      - 15
      - 32
      data: P1 及 P2 规则。
      url: https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L15-L32
    - lines:
      - 59
      - 71
      data: P6 的字段与数字口径。
      url: https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L59-L71
    - lines:
      - 77
      - 89
      data: P9.7 分支原句及完整本地门的边界。
      url: https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L77-L89
    - lines:
      - 1
      - 117
      data: 作者本人实际接收的 MyOS2 现行规范范围。
      url: https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L1-L117
  MyOS2_01:
    path: agent-workspace/README.md
    commit_short12: 9fd9d54f51f3
    git_blob_short12: 1deef3891013
    sha256_short12: 3eacc59b473a
    bytes: 4893
    source_identity: 原件标题
    source_identity_lines:
    - 1
    - 1
    uses:
    - lines:
      - 1
      - 52
      data: 作者本人实际接收的 MyOS2 现行规范范围。
      url: https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/README.md#L1-L52
  DEF:
    path: agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md
    commit_short12: 9fd9d54f51f3
    git_blob_short12: 4d22d565ab9e
    sha256_short12: 87611ad53e68
    bytes: 9294
    source_identity: 原标头署名
    source_identity_lines:
    - 5
    - 8
    uses:
    - lines:
      - 1
      - 108
      data: 作者本人实际接收的 MyOS2 现行规范范围。
      url: https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md#L1-L108
  MyOS2_05:
    path: agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md
    commit_short12: 9fd9d54f51f3
    git_blob_short12: a0156f00594d
    sha256_short12: 9fbdaf9a174b
    bytes: 3542
    source_identity: 原标头中的 produced_by
    source_identity_lines:
    - 6
    - 6
    uses:
    - lines:
      - 1
      - 41
      data: 作者本人实际接收的 MyOS2 现行规范范围。
      url: https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md#L1-L41
  MyOS2_06:
    path: agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md
    commit_short12: 9fd9d54f51f3
    git_blob_short12: 9a8b0d039cef
    sha256_short12: 3c4665950f27
    bytes: 3392
    source_identity: 原标头中的 produced_by
    source_identity_lines:
    - 6
    - 6
    uses:
    - lines:
      - 1
      - 45
      data: 作者本人实际接收的 MyOS2 现行规范范围。
      url: https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md#L1-L45
  MyOS2_07:
    path: agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md
    commit_short12: 9fd9d54f51f3
    git_blob_short12: 2dd70d822b3b
    sha256_short12: a60f26834a71
    bytes: 6281
    source_identity: 原标头中的 produced_by
    source_identity_lines:
    - 8
    - 8
    uses:
    - lines:
      - 1
      - 79
      data: 作者本人实际接收的 MyOS2 现行规范范围。
      url: https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md#L1-L79
  MyOS2_08:
    path: agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md
    commit_short12: 9fd9d54f51f3
    git_blob_short12: 3b92828411e5
    sha256_short12: 4170527390d2
    bytes: 6476
    source_identity: 原标头中的 produced_by
    source_identity_lines:
    - 6
    - 6
    uses:
    - lines:
      - 1
      - 68
      data: 作者本人实际接收的 MyOS2 现行规范范围。
      url: https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md#L1-L68
  MyOS2_09:
    path: agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md
    commit_short12: 9fd9d54f51f3
    git_blob_short12: ae8f04daa248
    sha256_short12: e2f8e1ad062d
    bytes: 4821
    source_identity: 原标头中的 produced_by
    source_identity_lines:
    - 6
    - 6
    uses:
    - lines:
      - 1
      - 58
      data: 作者本人实际接收的 MyOS2 现行规范范围。
      url: https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md#L1-L58
  MyOS2_10:
    path: agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md
    commit_short12: 9fd9d54f51f3
    git_blob_short12: c84b0e04c524
    sha256_short12: 256e51a561a5
    bytes: 5479
    source_identity: 原标头中的 produced_by
    source_identity_lines:
    - 6
    - 6
    uses:
    - lines:
      - 1
      - 65
      data: 作者本人实际接收的 MyOS2 现行规范范围。
      url: https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md#L1-L65
  MyOS2_11:
    path: agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md
    commit_short12: 9fd9d54f51f3
    git_blob_short12: a66d24912f6f
    sha256_short12: 94610f2cbccc
    bytes: 7060
    source_identity: 原标头中的 produced_by
    source_identity_lines:
    - 6
    - 6
    uses:
    - lines:
      - 1
      - 68
      data: 作者本人实际接收的 MyOS2 现行规范范围。
      url: https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md#L1-L68
  MyOS2_12:
    path: agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md
    commit_short12: 9fd9d54f51f3
    git_blob_short12: 9ad1f8667620
    sha256_short12: b48ecd092860
    bytes: 15159
    source_identity: 原标头中的 produced_by
    source_identity_lines:
    - 7
    - 7
    uses:
    - lines:
      - 1
      - 140
      data: 作者本人实际接收的 MyOS2 现行规范范围。
      url: https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md#L1-L140
  MyOS2_13:
    path: agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md
    commit_short12: 9fd9d54f51f3
    git_blob_short12: 5f2b12f75534
    sha256_short12: 078c013e797e
    bytes: 4714
    source_identity: 原标头中的 produced_by
    source_identity_lines:
    - 6
    - 6
    uses:
    - lines:
      - 1
      - 59
      data: 作者本人实际接收的 MyOS2 现行规范范围。
      url: https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md#L1-L59
  MyOS2_14:
    path: agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md
    commit_short12: 9fd9d54f51f3
    git_blob_short12: 56dddd4d796d
    sha256_short12: 15df133f06ce
    bytes: 10466
    source_identity: 原标头中的 produced_by
    source_identity_lines:
    - 8
    - 8
    uses:
    - lines:
      - 1
      - 67
      data: 作者本人实际接收的 MyOS2 现行规范范围。
      url: https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md#L1-L67
  MyOS2_15:
    path: agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md
    commit_short12: 9fd9d54f51f3
    git_blob_short12: 968a986742bb
    sha256_short12: 5663f6a293fe
    bytes: 14981
    source_identity: 原标头中的 produced_by
    source_identity_lines:
    - 8
    - 8
    uses:
    - lines:
      - 1
      - 122
      data: 作者本人实际接收的 MyOS2 现行规范范围。
      url: https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md#L1-L122
  I:
    path: agent-workspace/lead/MYOS2-LEAD-002/264-kernel-ata-protocol-classification-contract.md
    commit_short12: 9fd9d54f51f3
    git_blob_short12: 80dd0d797328
    sha256_short12: d21473c50737
    bytes: 58588
    source_identity: 264 设计者 MYOS2-LEAD-002-CODEX-DESIGN-194 / 01a26fa9-f977-7bf1-9d3b-65731e08617c / gpt-6.2-astra / max，及协调发表人
    source_identity_lines:
    - 7
    - 16
    uses:
    - lines:
      - 663
      - 684
      data: 六件、冻结顺序、作者取证点与主线发表。
      url: https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/264-kernel-ata-protocol-classification-contract.md#L663-L684
    - lines:
      - 598
      - 600
      data: 264 正式题目和取数范围
      url: https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/264-kernel-ata-protocol-classification-contract.md#L598-L600
    - lines:
      - 620
      - 620
      data: 独立判闭条件
      url: https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/264-kernel-ata-protocol-classification-contract.md#L620
  K:
    path: agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-13-ata-flush-capability193-reviewed-ata-protocol-classification194.md
    commit_short12: 9fd9d54f51f3
    git_blob_short12: 6059139013e6
    sha256_short12: 224ad73281c1
    bytes: 8432
    source_identity: 检查点发表人 MYOS2-A-X15 / 01a26a95-55c4-74d2-9dcc-b5e70c61629d / gpt-6.3-astra / ultra，及 193 作者与独审
    source_identity_lines:
    - 30
    - 48
    uses:
    - lines:
      - 77
      - 98
      data: 第 194 批状态、执行父与窗口 3/5。
      url: https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-13-ata-flush-capability193-reviewed-ata-protocol-classification194.md#L77-L98
    - lines:
      - 77
      - 98
      data: 同轮检查点的起始断点
      url: https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-13-ata-flush-capability193-reviewed-ata-protocol-classification194.md#L77-L98
  R:
    path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-FLUSH-CAPABILITY-193-review.md
    commit_short12: 9fd9d54f51f3
    git_blob_short12: ad3a61f8b018
    sha256_short12: e45b0c7f9ca5
    bytes: 30168
    source_identity: 发表采纳人 MYOS2-A-X15 / 01a26a95-55c4-74d2-9dcc-b5e70c61629d / gpt-6.3-astra / ultra，内嵌独审 MYOS2-LEAD-002-CODEX-REVIEW-193 / 01a26f9d-59ae-7452-b80a-e823c05e2214 / gpt-6.2-astra / max
    source_identity_lines:
    - 28
    - 46
    uses:
    - lines:
      - 92
      - 99
      data: identity 的独审嵌入原行。
      url: https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-FLUSH-CAPABILITY-193-review.md#L92-L99
    - lines:
      - 167
      - 179
      data: decision_and_scope 的独审嵌入原行。
      url: https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-FLUSH-CAPABILITY-193-review.md#L167-L179
    - lines:
      - 254
      - 260
      data: signed_closures_and_accounting 的独审嵌入原行。
      url: https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-FLUSH-CAPABILITY-193-review.md#L254-L260
    - lines:
      - 264
      - 266
      data: R193_01_and_closure_conditions 的独审嵌入原行。
      url: https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-FLUSH-CAPABILITY-193-review.md#L264-L266
    - lines:
      - 76
      - 84
      data: 193 发布裁定、采纳、旧状态与独审原件边界。
      url: https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-FLUSH-CAPABILITY-193-review.md#L76-L84
    - lines:
      - 76
      - 84
      data: X15 采纳、签闭和原件摘要
      url: https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-FLUSH-CAPABILITY-193-review.md#L76-L84
    - lines:
      - 92
      - 99
      data: 内嵌独审署名原行
      url: https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-FLUSH-CAPABILITY-193-review.md#L92-L99
    - lines:
      - 254
      - 260
      data: 内嵌 R192 两条签闭
      url: https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-FLUSH-CAPABILITY-193-review.md#L254-L260
    - lines:
      - 264
      - 266
      data: 内嵌 R193-01 原退回及判闭
      url: https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-FLUSH-CAPABILITY-193-review.md#L264-L266
    - lines:
      - 92
      - 99
      data: 独审署名和实际实例的发表原段
      url: https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-FLUSH-CAPABILITY-193-review.md#L92-L99
    - lines:
      - 167
      - 179
      data: 两层裁定及静态范围的发表原段
      url: https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-FLUSH-CAPABILITY-193-review.md#L167-L179
    - lines:
      - 254
      - 260
      data: R192 两笔签闭与继承账的发表原段
      url: https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-FLUSH-CAPABILITY-193-review.md#L254-L260
    - lines:
      - 264
      - 266
      data: R193-01 退回与具名判闭条件的发表原段
      url: https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-FLUSH-CAPABILITY-193-review.md#L264-L266
  M193:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/MANIFEST.md
    commit_short12: 6d5a42f56122
    git_blob_short12: 12ce860baf0f
    sha256_short12: c064eb8b811c
    bytes: 62238
    source_identity: MYOS2-LEAD-002-CODEX-EXEC-53 / 01a26f88-aeea-7cc2-85c2-c59ab2e87268 / gpt-6.2-sol / max
    source_identity_lines:
    - 9
    - 16
    uses:
    - lines:
      - 9
      - 16
      data: 193 固定件的署名和所属实例。
      url: https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/MANIFEST.md#L9-L16
    - lines:
      - 866
      - 873
      data: 193 作者索引中核其余五件的版本。
      url: https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/MANIFEST.md#L866-L873
    - lines:
      - 866
      - 873
      data: 193 原索引的五件固定度量
      url: https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/MANIFEST.md#L866-L873
  T193:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/kernel-ata-flush-capability.md
    commit_short12: 6d5a42f56122
    git_blob_short12: a50561fda741
    sha256_short12: 66253acf8b05
    bytes: 34137
    source_identity: MYOS2-LEAD-002-CODEX-EXEC-53 / 01a26f88-aeea-7cc2-85c2-c59ab2e87268 / gpt-6.2-sol / max
    source_identity_lines:
    - 9
    - 16
    uses:
    - lines:
      - 9
      - 16
      data: 193 固定件的署名和所属实例。
      url: https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/kernel-ata-flush-capability.md#L9-L16
    - lines:
      - 195
      - 206
      data: 193 十案输出供继承边界查阅。
      url: https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/kernel-ata-flush-capability.md#L195-L206
    - lines:
      - 210
      - 214
      data: 193 三组汇总供继承范围查阅。
      url: https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/kernel-ata-flush-capability.md#L210-L214
  Y193:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/facts-and-boundaries.yaml
    commit_short12: 6d5a42f56122
    git_blob_short12: 435bfd9e7c58
    sha256_short12: 9d5997176a29
    bytes: 43818
    source_identity: MYOS2-LEAD-002-CODEX-EXEC-53 / 01a26f88-aeea-7cc2-85c2-c59ab2e87268 / gpt-6.2-sol / max
    source_identity_lines:
    - 8
    - 15
    uses:
    - lines:
      - 8
      - 15
      data: 193 固定件的署名和所属实例。
      url: https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/facts-and-boundaries.yaml#L8-L15
    - lines:
      - 491
      - 494
      data: 四条旧 YAML 边。
      url: https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/facts-and-boundaries.yaml#L491-L494
    - lines:
      - 117
      - 117
      data: 旧出处原行
      url: https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/facts-and-boundaries.yaml#L117
    - lines:
      - 469
      - 469
      data: 旧出处原行
      url: https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/facts-and-boundaries.yaml#L469
  G193:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/kernel-ata-flush-capability-paths.dot
    commit_short12: 6d5a42f56122
    git_blob_short12: f9958b8068c4
    sha256_short12: 081def53daa8
    bytes: 10808
    source_identity: MYOS2-LEAD-002-CODEX-EXEC-53 / 01a26f88-aeea-7cc2-85c2-c59ab2e87268 / gpt-6.2-sol / max
    source_identity_lines:
    - 10
    - 17
    uses:
    - lines:
      - 10
      - 17
      data: 193 固定件的署名和所属实例。
      url: https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/kernel-ata-flush-capability-paths.dot#L10-L17
    - lines:
      - 115
      - 118
      data: 同四条旧 DOT 边。
      url: https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/kernel-ata-flush-capability-paths.dot#L115-L118
    - lines:
      - 64
      - 64
      data: 旧出处原行
      url: https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/kernel-ata-flush-capability-paths.dot#L64
    - lines:
      - 96
      - 96
      data: 旧出处原行
      url: https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/kernel-ata-flush-capability-paths.dot#L96
  D193:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/deferred-findings.yaml
    commit_short12: 6d5a42f56122
    git_blob_short12: f88a0a4333ba
    sha256_short12: 63c4238d7a8d
    bytes: 82024
    source_identity: MYOS2-LEAD-002-CODEX-EXEC-53 / 01a26f88-aeea-7cc2-85c2-c59ab2e87268 / gpt-6.2-sol / max
    source_identity_lines:
    - 8
    - 15
    uses:
    - lines:
      - 8
      - 15
      data: 193 固定件的署名和所属实例。
      url: https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/deferred-findings.yaml#L8-L15
    - lines:
      - 174
      - 188
      data: 193 作者冻结时的文档与技术账。
      url: https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/deferred-findings.yaml#L174-L188
  E193:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/evidence.md
    commit_short12: 6d5a42f56122
    git_blob_short12: 11d6d23508ff
    sha256_short12: 0d52cc4f12b6
    bytes: 29230
    source_identity: MYOS2-LEAD-002-CODEX-EXEC-53 / 01a26f88-aeea-7cc2-85c2-c59ab2e87268 / gpt-6.2-sol / max
    source_identity_lines:
    - 9
    - 16
    uses:
    - lines:
      - 9
      - 16
      data: 193 固定件的署名和所属实例。
      url: https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/evidence.md#L9-L16
    - lines:
      - 430
      - 438
      data: 旧两图版本与 F06 样例。
      url: https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/evidence.md#L430-L438
    - lines:
      - 250
      - 250
      data: 旧出处原行
      url: https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/evidence.md#L250
    - lines:
      - 438
      - 438
      data: 旧出处原行
      url: https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/evidence.md#L438
  FL_time:
    path: mykernel/scripts/options_flags.cmake
    commit_short12: a039d9803ade
    git_blob_short12: 6019436417ad
    sha256_short12: 67d64e8ae02f
    bytes: 2658
    source_identity: global options 入口
    source_identity_lines:
    - 4
    - 7
    uses:
    - lines:
      - 41
      - 41
      data: flags 金丝雀原句。
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L41
    - lines:
      - 41
      - 41
      data: time flags 原句
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L41
  PA_time:
    path: mykernel/debug/panic.c
    commit_short12: a039d9803ade
    git_blob_short12: 2e9d5b195559
    sha256_short12: 08104a5fa836
    bytes: 6472
    source_identity: 文件名、许可与版权
    source_identity_lines:
    - 1
    - 6
    uses:
    - lines:
      - 79
      - 79
      data: panic 金丝雀原句。
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/debug/panic.c#L79
      symbol: panic
    - lines:
      - 79
      - 79
      data: time panic 原句
      url: https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/debug/panic.c#L79
  FL_historical:
    path: mykernel/scripts/options_flags.cmake
    commit_short12: e8e60cd19540
    git_blob_short12: 69f129d529fe
    sha256_short12: fb42dce04a4a
    bytes: 2546
    source_identity: global options 入口
    source_identity_lines:
    - 4
    - 7
    uses:
    - lines:
      - 40
      - 40
      data: flags 金丝雀原句。
      url: https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/scripts/options_flags.cmake#L40
    - lines:
      - 40
      - 40
      data: 历史 source-master flags 原句
      url: https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/scripts/options_flags.cmake#L40
  PA_historical:
    path: mykernel/debug/panic.c
    commit_short12: e8e60cd19540
    git_blob_short12: a66882bf491d
    sha256_short12: 45f2862ffa29
    bytes: 6476
    source_identity: 文件名、许可与版权
    source_identity_lines:
    - 1
    - 6
    uses:
    - lines:
      - 79
      - 79
      data: panic 金丝雀原句。
      url: https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/debug/panic.c#L79
      symbol: panic
    - lines:
      - 79
      - 79
      data: 历史 source-master panic 原句
      url: https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/debug/panic.c#L79
  FL_direct:
    path: mykernel/scripts/options_flags.cmake
    commit_short12: 265f8a5a04cd
    git_blob_short12: 6019436417ad
    sha256_short12: 67d64e8ae02f
    bytes: 2658
    source_identity: global options 入口
    source_identity_lines:
    - 4
    - 7
    uses:
    - lines:
      - 41
      - 41
      data: flags 金丝雀原句。
      url: https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/scripts/options_flags.cmake#L41
    - lines:
      - 41
      - 41
      data: direct master flags 原句
      url: https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/scripts/options_flags.cmake#L41
  PA_direct:
    path: mykernel/debug/panic.c
    commit_short12: 265f8a5a04cd
    git_blob_short12: 2e9d5b195559
    sha256_short12: 08104a5fa836
    bytes: 6472
    source_identity: 文件名、许可与版权
    source_identity_lines:
    - 1
    - 6
    uses:
    - lines:
      - 79
      - 79
      data: panic 金丝雀原句。
      url: https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/debug/panic.c#L79
      symbol: panic
    - lines:
      - 79
      - 79
      data: direct master panic 原句
      url: https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/debug/panic.c#L79
candidate_inputs:
  kernel-ata-protocol-classification.md:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/kernel-ata-protocol-classification.md
    version: 194 冻结候选原字节
    git_blob_short12: 0fb797bd171c
    sha256_short12: 09b60a6b3f52
    bytes: 32820
    uses:
    - lines:
      - 583
      - 592
      data: 八案主表
    - lines:
      - 583
      - 592
      data: 八案与九项最终输出
  deferred-findings.yaml:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/deferred-findings.yaml
    version: 194 冻结候选原字节
    git_blob_short12: f7244bcd63b3
    sha256_short12: e1bf4828b866
    bytes: 72021
    uses:
    - lines:
      - 267
      - 267
      data: 补正状态与六处入口
    - lines:
      - 235
      - 235
      data: 延期件现行计数
    - lines:
      - 235
      - 235
      data: 延期账目
  facts-and-boundaries.yaml:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/facts-and-boundaries.yaml
    version: 194 冻结候选原字节
    git_blob_short12: 6867534cb8d1
    sha256_short12: cc4f43bfa990
    bytes: 44503
    uses:
    - lines:
      - 452
      - 459
      data: 八案最终 YAML 明细
    - lines:
      - 432
      - 439
      data: 路 A 八行
    - lines:
      - 443
      - 450
      data: 路 B 八行
    - lines:
      - 463
      - 465
      data: 三组八项计数
    - lines:
      - 556
      - 560
      data: 取数键
    - lines:
      - 565
      - 568
      data: 节点字段和四节点
    - lines:
      - 570
      - 572
      data: 边字段和三有向边
    - lines:
      - 571
      - 571
      data: PIO 分支完整边
    - lines:
      - 572
      - 572
      data: DMA 分支完整边
    - lines:
      - 575
      - 575
      data: Y193-reg 的就地补正
    - lines:
      - 576
      - 576
      data: Y193-key 的就地补正
  kernel-ata-protocol-classification-paths.dot:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/kernel-ata-protocol-classification-paths.dot
    version: 194 冻结候选原字节
    git_blob_short12: bb84080d0c9a
    sha256_short12: a82ef07118c8
    bytes: 17680
    uses:
    - lines:
      - 222
      - 224
      data: 三条分派边
    - lines:
      - 209
      - 213
      data: 取数键
    - lines:
      - 216
      - 219
      data: 节点字段和四节点
    - lines:
      - 222
      - 224
      data: 边字段和三有向边
    - lines:
      - 223
      - 223
      data: PIO 分支完整边
    - lines:
      - 224
      - 224
      data: DMA 分支完整边
    - lines:
      - 227
      - 227
      data: G193-reg 的就地补正
    - lines:
      - 228
      - 228
      data: G193-key 的就地补正
  evidence.md:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/evidence.md
    version: 194 冻结候选原字节
    git_blob_short12: 3f66351ffd66
    sha256_short12: 53cf7c5e9eca
    bytes: 59001
    uses:
    - lines:
      - 1097
      - 1176
      data: 八个原字节窗与断言
    - lines:
      - 1187
      - 1188
      data: P07 样例和五个有序键
    - lines:
      - 1189
      - 1190
      data: P08 样例和五个有序键
    - lines:
      - 1196
      - 1196
      data: E193-reg 的就地补正
    - lines:
      - 1198
      - 1198
      data: E193-f06 的就地补正
    - lines:
      - 1205
      - 1210
      data: 四条旧边的双图对照和 CAPACITY 位置
    - lines:
      - 1221
      - 1228
      data: F06 旧样例与四键回取
    - lines:
      - 1097
      - 1176
      data: 正式证据窗及断言
products:
  kernel-ata-protocol-classification.md:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/kernel-ata-protocol-classification.md
    git_blob_short12: 0fb797bd171c
    sha256_short12: 09b60a6b3f52
    bytes: 32820
    entry_lines:
    - 583
    - 592
    entry_use: 八案与九项最终输出
  facts-and-boundaries.yaml:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/facts-and-boundaries.yaml
    git_blob_short12: 6867534cb8d1
    sha256_short12: cc4f43bfa990
    bytes: 44503
    entry_lines:
    - 452
    - 459
    entry_use: 八案最终 YAML 明细
  kernel-ata-protocol-classification-paths.dot:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/kernel-ata-protocol-classification-paths.dot
    git_blob_short12: bb84080d0c9a
    sha256_short12: a82ef07118c8
    bytes: 17680
    entry_lines:
    - 222
    - 224
    entry_use: 三条分派边
  deferred-findings.yaml:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/deferred-findings.yaml
    git_blob_short12: f7244bcd63b3
    sha256_short12: e1bf4828b866
    bytes: 72021
    entry_lines:
    - 235
    - 235
    entry_use: 延期账目
  evidence.md:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/evidence.md
    git_blob_short12: 3f66351ffd66
    sha256_short12: 53cf7c5e9eca
    bytes: 59001
    entry_lines:
    - 1097
    - 1176
    entry_use: 八个原字节窗与断言
frozen_graphs:
  facts-and-boundaries.yaml:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/facts-and-boundaries.yaml
    git_blob_short12: 6867534cb8d1
    sha256_short12: cc4f43bfa990
    bytes: 44503
    take_from:
      evidence_keys:
      - 556
      - 560
      node_fields:
      - 562
      - 562
      edge_fields:
      - 563
      - 563
      nodes:
      - 565
      - 568
      edges:
      - 570
      - 572
    sample_rows:
      dma_false: 571
      dma_true: 572
  kernel-ata-protocol-classification-paths.dot:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/kernel-ata-protocol-classification-paths.dot
    git_blob_short12: bb84080d0c9a
    sha256_short12: a82ef07118c8
    bytes: 17680
    take_from:
      evidence_keys:
      - 209
      - 213
      node_fields:
      - 216
      - 219
      edge_fields:
      - 222
      - 224
      nodes:
      - 216
      - 219
      edges:
      - 222
      - 224
    sample_rows:
      dma_false: 223
      dma_true: 224
first_G00:
  status: PASS
  at: '2026-12-13T22:07:05+08:00'
  refs:
    lead: 9fd9d54f51f3
    exec: 6d5a42f56122
    time: a039d9803ade
    master: 265f8a5a04cd
  full_refs:
    lead: refs/heads/agent/MYOS2-LEAD-002
    exec: refs/heads/claude/dazzling-cori-q0dnyt
    time: refs/heads/time
    master: refs/heads/master
  pull_discussions:
    '16':
      issue-comments: 31
      inline-comments: 0
      reviews: 1
    '17':
      issue-comments: 389
      inline-comments: 0
      reviews: 30
  pull_pages:
    '16':
      issue-comments:
      - 31
      - 0
      inline-comments:
      - 0
      reviews:
      - 1
      - 0
    '17':
      issue-comments:
      - 100
      - 100
      - 100
      - 89
      - 0
      inline-comments:
      - 0
      reviews:
      - 30
      - 0
  fixed_contract_and_review_and_checkpoint_and_193_execution:
    contract:
      path: agent-workspace/lead/MYOS2-LEAD-002/264-kernel-ata-protocol-classification-contract.md
      commit_short12: 9fd9d54f51f3
      fixed_content_matches: true
      git_blob_short12: 80dd0d797328
      sha256_short12: d21473c50737
      bytes: 58588
    review:
      path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-FLUSH-CAPABILITY-193-review.md
      commit_short12: 9fd9d54f51f3
      fixed_content_matches: true
      git_blob_short12: ad3a61f8b018
      sha256_short12: e45b0c7f9ca5
      bytes: 30168
    checkpoint:
      path: agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-13-ata-flush-capability193-reviewed-ata-protocol-classification194.md
      commit_short12: 9fd9d54f51f3
      fixed_content_matches: true
      git_blob_short12: 6059139013e6
      sha256_short12: 224ad73281c1
      bytes: 8432
    MANIFEST.md:
      path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/MANIFEST.md
      commit_short12: 6d5a42f56122
      fixed_content_matches: true
      git_blob_short12: 12ce860baf0f
      sha256_short12: c064eb8b811c
      bytes: 62238
    kernel-ata-flush-capability.md:
      path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/kernel-ata-flush-capability.md
      commit_short12: 6d5a42f56122
      fixed_content_matches: true
      git_blob_short12: a50561fda741
      sha256_short12: 66253acf8b05
      bytes: 34137
    facts-and-boundaries.yaml:
      path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/facts-and-boundaries.yaml
      commit_short12: 6d5a42f56122
      fixed_content_matches: true
      git_blob_short12: 435bfd9e7c58
      sha256_short12: 9d5997176a29
      bytes: 43818
    kernel-ata-flush-capability-paths.dot:
      path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/kernel-ata-flush-capability-paths.dot
      commit_short12: 6d5a42f56122
      fixed_content_matches: true
      git_blob_short12: f9958b8068c4
      sha256_short12: 081def53daa8
      bytes: 10808
    deferred-findings.yaml:
      path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/deferred-findings.yaml
      commit_short12: 6d5a42f56122
      fixed_content_matches: true
      git_blob_short12: f88a0a4333ba
      sha256_short12: 63c4238d7a8d
      bytes: 82024
    evidence.md:
      path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/evidence.md
      commit_short12: 6d5a42f56122
      fixed_content_matches: true
      git_blob_short12: 11d6d23508ff
      sha256_short12: 0d52cc4f12b6
      bytes: 29230
  execution_non_tree_objects: 2488
  result_directory_empty: true
  release_marker_count: 1
  author_delivery_marker_count: 0
previous_review_original:
  bytes: 25892
  physical_lines: 183
  sha256_short12: 0769a9790356
  published_start: 86
  mapping:
    identity:
      original_lines:
      - 7
      - 14
      published_lines:
      - 92
      - 99
      sha256_short12: 174cd1b65f8d
    decision_and_scope:
      original_lines:
      - 82
      - 94
      published_lines:
      - 167
      - 179
      sha256_short12: 70cf22b70143
    signed_closures_and_accounting:
      original_lines:
      - 169
      - 175
      published_lines:
      - 254
      - 260
      sha256_short12: b2d610a70635
    R193_01_and_closure_conditions:
      original_lines:
      - 179
      - 181
      published_lines:
      - 264
      - 266
      sha256_short12: 94d0fba19b21
  adoption_lines:
  - 76
  - 84
  checkpoint_lines:
  - 77
  - 98
D00:
- R193-01
docs_and_gaps:
  closed: 27
  pending_independent_review: 1
  technical_deferred: 44
guidance_scope:
  project_rule_documents: 16
  work_order_last_line: 610
  raw_ledger_items: 28
  MA: MyOS2 采用 1.1-r10.359 的 01–14、16 共用全文及配套
  Mne: 指定接收、交接正确性及既定命名范围
branch_canary_quotes:
  time:
    flags: "\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\"
    panic: "\tthis_cpu = smp_processor_id();"
  historical:
    flags: "\t-m64 -mcmodel=large -fPIE \\"
    panic: "\tthis_cpu = raw_smp_processor_id();"
  direct:
    flags: "\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\"
    panic: "\tthis_cpu = smp_processor_id();"
branch_canary_match_counts:
  time:
    time:
    - 1
    - 1
    historical:
    - 0
    - 0
    direct:
    - 1
    - 1
  historical:
    time:
    - 0
    - 0
    historical:
    - 1
    - 1
    direct:
    - 0
    - 0
  direct:
    time:
    - 1
    - 1
    historical:
    - 0
    - 0
    direct:
    - 1
    - 1
live_P9_7_exclusivity: NOT_MET_TIME_AND_DIRECT_MASTER_BLOBS_EQUAL
startup_selfcheck_quote: 2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。
self_check:
  verified_claims: 8
  quotes_reconfirmed: 8
  downgraded_to_inferred: 0
---

# 第 194 批交付索引

八个 ATA/ATAPI 协议按两路重算，72 个输出逐项一致。三个 DMA 真案选择 `myos_ata_dma_qc_issue`，其余五案选择 `myos_ata_pio_qc_issue`。其中三个无数据协议的 PIO 分类为假。[八案主表](kernel-ata-protocol-classification.md#L583-L592)。

R193-01 已按原记录补齐六处容量字号与位移出处，保留 OPEN 并交独审。冻结账为 27 个已闭文档、1 个待独审补正及 44 个技术待证。[补正状态与六处入口](deferred-findings.yaml#L267) · [延期件现行计数](deferred-findings.yaml#L235)。

## 固定来源和接收

264、193 裁定及同轮检查点来自 lead 短提交 `9fd9d54f51f3`。本人首次 G00 于上海时间 22:07:05 取证，另对固定 Contents 的九件逐项同本地 Git 原字节比较。四个完整 ref 及其提交对象相合，原执行树 2488 个非树对象，结果目录当时为空，194 发令唯一，本人交付标记为零。两 PR 的 issue 评论／行评／评审分别为 31/0/1 和 389/0/30，均核至空页。
[264 正式题目和取数范围](https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/264-kernel-ata-protocol-classification-contract.md#L598-L600) · [同轮检查点的起始断点](https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-13-ata-flush-capability193-reviewed-ata-protocol-classification194.md#L77-L98) · [194 的唯一发令回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7673721564)。

193 的技术裁定为 `PASS_BOUNDED_SOURCE_MODEL`，正式裁定为 `RETURN_DOCUMENTATION`。X15 采纳后保留 R193-01，独审分别签闭 R192-01 和 R192-02。原独审字节 25,892、183 个 LF，SHA-256 短 12 为 `0769a9790356`。
[X15 采纳、签闭和原件摘要](https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-FLUSH-CAPABILITY-193-review.md#L76-L84) · [内嵌独审署名原行](https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-FLUSH-CAPABILITY-193-review.md#L92-L99) · [内嵌 R192 两条签闭](https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-FLUSH-CAPABILITY-193-review.md#L254-L260) · [内嵌 R193-01 原退回及判闭](https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-FLUSH-CAPABILITY-193-review.md#L264-L266)。

| 取数用途 | 独审原行 | 发表件对应行 | 窗口 SHA-256 短 12 |
| --- | --- | --- | --- |
| 独审署名和实际实例 | L7–14 | [独审署名和实际实例的发表原段](https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-FLUSH-CAPABILITY-193-review.md#L92-L99) | 174cd1b65f8d |
| 两层裁定及静态范围 | L82–94 | [两层裁定及静态范围的发表原段](https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-FLUSH-CAPABILITY-193-review.md#L167-L179) | 70cf22b70143 |
| R192 两笔签闭与继承账 | L169–175 | [R192 两笔签闭与继承账的发表原段](https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-FLUSH-CAPABILITY-193-review.md#L254-L260) | b2d610a70635 |
| R193-01 退回与具名判闭条件 | L179–181 | [R193-01 退回与具名判闭条件的发表原段](https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-FLUSH-CAPABILITY-193-review.md#L264-L266) | 94d0fba19b21 |

## 冻结六件

索引中列本批其余五件的原字节度量。先读主表与事实件，再按需从证据件回源。

| 文件 | 取数入口 | 字节 | Git Blob 短 12 | SHA-256 短 12 |
| --- | --- | --- | --- | --- |
| `MANIFEST.md` | 本页 | 本件 | 本件 | 本件 |
| `kernel-ata-protocol-classification.md` | [八案与九项最终输出](kernel-ata-protocol-classification.md#L583-L592) | 32820 | `0fb797bd171c` | `09b60a6b3f52` |
| `facts-and-boundaries.yaml` | [八案最终 YAML 明细](facts-and-boundaries.yaml#L452-L459) | 44503 | `6867534cb8d1` | `cc4f43bfa990` |
| `kernel-ata-protocol-classification-paths.dot` | [三条分派边](kernel-ata-protocol-classification-paths.dot#L222-L224) | 17680 | `bb84080d0c9a` | `a82ef07118c8` |
| `deferred-findings.yaml` | [延期账目](deferred-findings.yaml#L235) | 72021 | `f7244bcd63b3` | `e1bf4828b866` |
| `evidence.md` | [八个原字节窗与断言](evidence.md#L1097-L1176) | 59001 | `3f66351ffd66` | `53cf7c5e9eca` |

[路 A 八行](facts-and-boundaries.yaml#L432-L439) · [路 B 八行](facts-and-boundaries.yaml#L443-L450) · [三组八项计数](facts-and-boundaries.yaml#L463-L465)。

## 新图与旧图补正入口

| 新图 | 字节 | Git Blob 短 12 | SHA-256 短 12 | 字段与样例取数 |
| --- | --- | --- | --- | --- |
| `facts-and-boundaries.yaml` | 44503 | 6867534cb8d1 | cc4f43bfa990 | [取数键](facts-and-boundaries.yaml#L556-L560) · [节点字段和四节点](facts-and-boundaries.yaml#L565-L568) · [边字段和三有向边](facts-and-boundaries.yaml#L570-L572) · [PIO 分支完整边](facts-and-boundaries.yaml#L571) · [DMA 分支完整边](facts-and-boundaries.yaml#L572) |
| `kernel-ata-protocol-classification-paths.dot` | 17680 | bb84080d0c9a | a82ef07118c8 | [取数键](kernel-ata-protocol-classification-paths.dot#L209-L213) · [节点字段和四节点](kernel-ata-protocol-classification-paths.dot#L216-L219) · [边字段和三有向边](kernel-ata-protocol-classification-paths.dot#L222-L224) · [PIO 分支完整边](kernel-ata-protocol-classification-paths.dot#L223) · [DMA 分支完整边](kernel-ata-protocol-classification-paths.dot#L224) |

[P07 样例和五个有序键](evidence.md#L1187-L1188) · [P08 样例和五个有序键](evidence.md#L1189-L1190)。

| 六处用途 | 193 固定原件 | 194 补正记录 |
| --- | --- | --- |
| 事实件 C 键下的来源登记 | [旧出处原行](https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/facts-and-boundaries.yaml#L117) | [Y193-reg 的就地补正](facts-and-boundaries.yaml#L575) |
| 事实图的 CAPACITY 键 | [旧出处原行](https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/facts-and-boundaries.yaml#L469) | [Y193-key 的就地补正](facts-and-boundaries.yaml#L576) |
| DOT 头部 C 键下的来源登记 | [旧出处原行](https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/kernel-ata-flush-capability-paths.dot#L64) | [G193-reg 的就地补正](kernel-ata-protocol-classification-paths.dot#L227) |
| DOT 注释中的 CAPACITY 键 | [旧出处原行](https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/kernel-ata-flush-capability-paths.dot#L96) | [G193-key 的就地补正](kernel-ata-protocol-classification-paths.dot#L228) |
| 证据件 C 键下的来源登记 | [旧出处原行](https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/evidence.md#L250) | [E193-reg 的就地补正](evidence.md#L1196) |
| F06 证据键序第 3 项 CAPACITY | [旧出处原行](https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/evidence.md#L438) | [E193-f06 的就地补正](evidence.md#L1198) |

[四条旧边的双图对照和 CAPACITY 位置](evidence.md#L1205-L1210) · [F06 旧样例与四键回取](evidence.md#L1221-L1228) · [独立判闭条件](https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/264-kernel-ata-protocol-classification-contract.md#L620) · [193 原索引的五件固定度量](https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/MANIFEST.md#L866-L873)。

## 分支身份与范围

time 与历史 source-master 的 flags、panic 金丝雀互为 1/1 和 0/0。实时 direct master 的两份 Blob 与 time 逐字相等。实时分支身份由完整 ref 和提交对象确认，实时 P9.7 排他条件未成立。
[time flags 原句](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L41) · [time panic 原句](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/debug/panic.c#L79) · [历史 source-master flags 原句](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/scripts/options_flags.cmake#L40) · [历史 source-master panic 原句](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/debug/panic.c#L79) · [direct master flags 原句](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/scripts/options_flags.cmake#L41) · [direct master panic 原句](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/debug/panic.c#L79)。

本人独立读取现行 MyOS2 16 项规范，工作令读至 L610。另读 MyOS2 所采用的 MA 1.1-r10.359 的 01–14、16 全文及配套，并按既定范围读取 Mne 接收、交接正确性和命名依据。
[工作令第 31 条的实读和分工](https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L600-L610)。

八窗原字节回读 P6 为 8/8/0。[正式证据窗及断言](evidence.md#L1097-L1176)。

阶段 2 固定文本、原字节和八个普通值。结论止于源码条件与被调名。完整本地 P9、项目程序和脚本、预处理、编译、链接、Graphviz、VM、真实设备 I/O、安全测试和项目运行均为 `NOT_RUN`。 冻结件待 X15 发表。发表后的作者本人 G04 待办。

作者 `MYOS2-LEAD-002-CODEX-EXEC-54`，实例 `01a26fb9-7420-7490-866e-7b90cf8c630b`，可见配置 `gpt-6.2-sol / max`。后台认证 `UNATTESTED`。协调发表人 `MYOS2-A-X15`。
