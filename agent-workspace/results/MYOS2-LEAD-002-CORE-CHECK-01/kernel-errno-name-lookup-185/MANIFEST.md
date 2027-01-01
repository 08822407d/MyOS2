---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-ERRNO-NAME-LOOKUP-185
record_type: errno_name_lookup_author_manifest
evidence_class: 正式发表的固定文本、题给普通值、作者独立复算及实际成品复读
produced_by: gpt-6.2-sol
model_per_owner: gpt-6.2-sol / max
authored_by: MYOS2-LEAD-002-CODEX-EXEC-45
author_task_id: 01a26972-8eed-7430-8f08-1902a363ba85
client_model: gpt-6.2-sol
client_reasoning_effort: max
backend_attestation: UNATTESTED
publication_assignment: MYOS2-A-X14
publication_status_at_freeze: PENDING
mainline_acceptance: PENDING
date: '2026-12-12'
date_timezone: Asia/Shanghai
base_snapshot: time（分支名）
source_pin_short12: a039d9803ade
phase: 2
status: final
open_questions:
- R184-01、R184-02 已作作者候选补正，分别待独审。
- 活动翻译单元、实际配置、工具链和 ABI 待证。
- 实际进入格式化消费点的条件、错误码来源及真实输出待证。
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/255-kernel-errno-name-lookup-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-TTY-POSITIONED-OUTPUT-184-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-12-positioned-tty184-reviewed-errno185.md
- agent-workspace/lead/MYOS2-LEAD-002/254-kernel-tty-positioned-output-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/kernel-tty-positioned-output.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/kernel-tty-positioned-output-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/deferred-findings.yaml
- mykernel/lib/errname.c
- mykernel/include/linux/lib/errno.h
- mykernel/include/uapi/asm-generic/errno.h
- mykernel/include/uapi/asm-generic/errno-base.h
- mykernel/include/linux/kernel/math.h
- mykernel/lib/printf/vsprintf.c
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-return-signal-09/stdio-08-disposition.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-printf-string-pointer-93/printf-string-pointer.md
- mykernel/drivers/char/myos_tty.c
- mykernel/klib/font.c
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
- agent-workspace/conventions.md
- agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
- agent-workspace/README.md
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
input_identities:
  I185:
    path: agent-workspace/lead/MYOS2-LEAD-002/255-kernel-errno-name-lookup-contract.md
    commit_short12: ac29315d3aa9
    blob_short12: a41aa07ad79f
    physical_lines:
    - - 4
      - 4
    - - 239
      - 342
    use: 实际发令后重取原题、八窗、补正与验收条件
    original_identity:
      task_id:
        physical_line: 2
        value: MYOS2-LEAD-002-CORE-CHECK-01
      track_id:
        physical_line: 3
        value: MYOS2-LEAD-002
      followup_id:
        physical_line: 4
        value: CORE-KERNEL-ERRNO-NAME-LOOKUP-185
      record_type:
        physical_line: 5
        value: bounded_source_model_successor_contract
      authored_by:
        physical_line: 8
        value: MYOS2-LEAD-002-CODEX-DESIGN-185
  A184:
    path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-TTY-POSITIONED-OUTPUT-184-review.md
    commit_short12: ac29315d3aa9
    blob_short12: 241be1c4ed04
    physical_lines:
    - - 29
      - 29
    - - 76
      - 88
    - - 91
      - 105
    - - 189
      - 194
    - - 206
      - 244
    - - 301
      - 311
    use: 主线采纳与嵌入具名原件，分别核两项退回与 R183-01 已判闭
    original_identity:
      task_id:
        physical_line: 2
        value: MYOS2-LEAD-002-CORE-CHECK-01
      track_id:
        physical_line: 3
        value: MYOS2-LEAD-002
      record_type:
        physical_line: 4
        value: adopted_independent_review
      followup_id:
        physical_line: 29
        value: CORE-KERNEL-TTY-POSITIONED-OUTPUT-184
  C184:
    path: agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-12-positioned-tty184-reviewed-errno185.md
    commit_short12: ac29315d3aa9
    blob_short12: 330cf34298d2
    physical_lines:
    - - 31
      - 31
    - - 39
      - 77
    - - 81
      - 135
    use: 同轮发表、184 独审与 255 发令、评论标记与旧时点
    original_identity:
      task_id:
        physical_line: 2
        value: MYOS2-LEAD-002-CORE-CHECK-01
      track_id:
        physical_line: 3
        value: MYOS2-LEAD-002
      record_type:
        physical_line: 4
        value: publication_checkpoint
      followup_id:
        physical_line: 31
        value: CORE-KERNEL-TTY-POSITIONED-OUTPUT-184
  I184:
    path: agent-workspace/lead/MYOS2-LEAD-002/254-kernel-tty-positioned-output-contract.md
    commit_short12: bb6bf400ba90
    blob_short12: aa836c756007
    physical_lines:
    - - 4
      - 4
    - - 204
      - 214
    - - 232
      - 250
    - - 252
      - 273
    - - 292
      - 319
    use: 原发任务、T01–T07 题给值、模型及当轮旧暂停。
    original_identity:
      task_id:
        physical_line: 2
        value: MYOS2-LEAD-002-CORE-CHECK-01
      track_id:
        physical_line: 3
        value: MYOS2-LEAD-002
      followup_id:
        physical_line: 4
        value: CORE-KERNEL-TTY-POSITIONED-OUTPUT-184
      record_type:
        physical_line: 5
        value: bounded_source_model_successor_contract
      authored_by:
        physical_line: 8
        value: MYOS2-LEAD-002-CODEX-DESIGN-184
  M184:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/MANIFEST.md
    commit_short12: 2c5f2b3a0c4c
    blob_short12: c8d7ad097bff
    physical_lines:
    - - 4
      - 4
    - - 1081
      - 1096
    use: 作者身份、六件和作者成件时点。
    original_identity:
      task_id:
        physical_line: 2
        value: MYOS2-LEAD-002-CORE-CHECK-01
      track_id:
        physical_line: 3
        value: MYOS2-LEAD-002
      followup_id:
        physical_line: 4
        value: CORE-KERNEL-TTY-POSITIONED-OUTPUT-184
      record_type:
        physical_line: 5
        value: tty_positioned_output_author_manifest
      authored_by:
        physical_line: 9
        value: MYOS2-LEAD-002-CODEX-EXEC-44
  B184:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/kernel-tty-positioned-output.md
    commit_short12: 2c5f2b3a0c4c
    blob_short12: 0e5d397e4ccf
    physical_lines:
    - - 4
      - 4
    - - 292
      - 311
    - - 313
      - 326
    use: 七项冻结主表和 T07 说明。
    original_identity:
      task_id:
        physical_line: 2
        value: MYOS2-LEAD-002-CORE-CHECK-01
      track_id:
        physical_line: 3
        value: MYOS2-LEAD-002
      followup_id:
        physical_line: 4
        value: CORE-KERNEL-TTY-POSITIONED-OUTPUT-184
      record_type:
        physical_line: 5
        value: positioned_tty_source_report
      authored_by:
        physical_line: 9
        value: MYOS2-LEAD-002-CODEX-EXEC-44
  Y184:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/facts-and-boundaries.yaml
    commit_short12: 2c5f2b3a0c4c
    blob_short12: 443fe51e9c98
    physical_lines:
    - - 3
      - 3
    - - 530
      - 581
    - - 602
      - 603
    - - 1359
      - 1850
    - - 1851
      - 1971
    - - 2187
      - 2192
    - - 2553
      - 2566
    use: 两路明细的入口、七案汇总、末写者和原边。
    original_identity:
      task_id:
        physical_line: 1
        value: MYOS2-LEAD-002-CORE-CHECK-01
      track_id:
        physical_line: 2
        value: MYOS2-LEAD-002
      followup_id:
        physical_line: 3
        value: CORE-KERNEL-TTY-POSITIONED-OUTPUT-184
      record_type:
        physical_line: 4
        value: bounded_positioned_tty_facts_and_graph
      authored_by:
        physical_line: 8
        value: MYOS2-LEAD-002-CODEX-EXEC-44
  G184:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/kernel-tty-positioned-output-paths.dot
    commit_short12: 2c5f2b3a0c4c
    blob_short12: 5f316ede911c
    physical_lines:
    - - 4
      - 4
    - - 558
      - 559
    - - 595
      - 596
    use: 原两端节点与 t07.last_owner。
    original_identity:
      task_id:
        physical_line: 2
        value: MYOS2-LEAD-002-CORE-CHECK-01
      track_id:
        physical_line: 3
        value: MYOS2-LEAD-002
      followup_id:
        physical_line: 4
        value: CORE-KERNEL-TTY-POSITIONED-OUTPUT-184
      record_type:
        physical_line: 5
        value: bounded_positioned_tty_graph
      authored_by:
        physical_line: 9
        value: MYOS2-LEAD-002-CODEX-EXEC-44
  E184:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/evidence.md
    commit_short12: 2c5f2b3a0c4c
    blob_short12: 58825efd32d4
    physical_lines:
    - - 4
      - 4
    - - 744
      - 764
    - - 816
      - 824
    - - 1098
      - 1113
    use: 旧证据件所摘两图原文及定位。
    original_identity:
      task_id:
        physical_line: 2
        value: MYOS2-LEAD-002-CORE-CHECK-01
      track_id:
        physical_line: 3
        value: MYOS2-LEAD-002
      followup_id:
        physical_line: 4
        value: CORE-KERNEL-TTY-POSITIONED-OUTPUT-184
      record_type:
        physical_line: 5
        value: fixed_windows_and_frozen_graph_roundtrip
      authored_by:
        physical_line: 9
        value: MYOS2-LEAD-002-CODEX-EXEC-44
  D184:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/deferred-findings.yaml
    commit_short12: 2c5f2b3a0c4c
    blob_short12: 54639bb4ce70
    physical_lines:
    - - 3
      - 3
    - - 405
      - 450
    - - 451
      - 715
    - - 716
      - 1086
    - - 1087
      - 1135
    use: 184 作者冻结 D00、历史判闭和 25 项技术待证。
    original_identity:
      task_id:
        physical_line: 1
        value: MYOS2-LEAD-002-CORE-CHECK-01
      track_id:
        physical_line: 2
        value: MYOS2-LEAD-002
      followup_id:
        physical_line: 3
        value: CORE-KERNEL-TTY-POSITIONED-OUTPUT-184
      record_type:
        physical_line: 4
        value: deferred_findings_and_document_candidate
      authored_by:
        physical_line: 8
        value: MYOS2-LEAD-002-CODEX-EXEC-44
  N:
    path: mykernel/lib/errname.c
    commit_short12: a039d9803ade
    blob_short12: 8734a99a6dfa
    physical_lines:
    - - 1
      - 227
    use: 两处 E 宏、指定初始化、查表、空槽与符号视图。
  I:
    path: mykernel/include/linux/lib/errno.h
    commit_short12: a039d9803ade
    blob_short12: e58cab61b391
    physical_lines:
    - - 1
      - 35
    use: 头链、高表数字、531 定义。
  G:
    path: mykernel/include/uapi/asm-generic/errno.h
    commit_short12: a039d9803ade
    blob_short12: 300dd57bc24b
    physical_lines:
    - - 1
      - 123
    use: 普通编号、同值别名、低表最大候选。
  B:
    path: mykernel/include/uapi/asm-generic/errno-base.h
    commit_short12: a039d9803ade
    blob_short12: 8705e60aee51
    physical_lines:
    - - 1
      - 42
    use: 零和基础 errno 定义。
  AM:
    path: mykernel/include/linux/kernel/math.h
    commit_short12: a039d9803ade
    blob_short12: a83a89133d87
    physical_lines:
    - - 119
      - 140
    use: int 有限输入的 abs 选择及求值。
  FMT:
    path: mykernel/lib/printf/vsprintf.c
    commit_short12: a039d9803ade
    blob_short12: 7a3786ed49c0
    physical_lines:
    - - 565
      - 582
    - - 2305
      - 2309
    - - 2377
      - 2382
    - - 2390
      - 2393
    use: 唯一邻接消费体和带行注释的调用点。
  H09:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-return-signal-09/stdio-08-disposition.md
    commit_short12: 2c5f2b3a0c4c
    blob_short12: cdad1c19535b
    physical_lines:
    - - 4
      - 4
    - - 396
      - 402
    use: 09 的重启码名字行，仅取历史范围。
    original_identity:
      task_id:
        physical_line: 2
        value: MYOS2-LEAD-002-CORE-CHECK-01
      followup_id:
        physical_line: 4
        value: CORE-USER-RETURN-SIGNAL-09
      record_type:
        physical_line: 5
        value: stdio08_disposition
  H93:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-printf-string-pointer-93/printf-string-pointer.md
    commit_short12: 2c5f2b3a0c4c
    blob_short12: 05f97a55a0c0
    physical_lines:
    - - 4
      - 4
    - - 90
      - 96
    use: 93 的格式分派注释边界。
    original_identity:
      task_id:
        physical_line: 2
        value: MYOS2-LEAD-002-CORE-CHECK-01
      track_id:
        physical_line: 3
        value: MYOS2-LEAD-002
      followup_id:
        physical_line: 4
        value: CORE-USER-PRINTF-STRING-POINTER-93
      record_type:
        physical_line: 5
        value: bounded_printf_string_padding_character_pointer_static_report
  T:
    path: mykernel/drivers/char/myos_tty.c
    commit_short12: a039d9803ade
    blob_short12: 439f0c43b10f
    physical_lines:
    - - 86
      - 110
    - - 174
      - 234
    use: 输入消费、坐标和逐元素单色写。
  F:
    path: mykernel/klib/font.c
    commit_short12: a039d9803ade
    blob_short12: e3953c261e16
    physical_lines:
    - - 3
      - 6
    - - 44
      - 45
    - - 63
      - 63
    - - 83
      - 84
    use: 00、20、21、31、41、42 的 16 行字形。
  FLAGS:
    path: mykernel/scripts/options_flags.cmake
    commit_short12: a039d9803ade
    blob_short12: 6019436417ad
    physical_lines:
    - - 1
      - 51
    - - 57
      - 75
    use: 固定选项候选与历史时间分支金丝雀。
  PAN:
    path: mykernel/debug/panic.c
    commit_short12: a039d9803ade
    blob_short12: 2e9d5b195559
    physical_lines:
    - - 79
      - 79
    use: 固定源的第二处历史金丝雀。
  FLAGS_OLD:
    path: mykernel/scripts/options_flags.cmake
    commit_short12: e8e60cd19540
    blob_short12: 69f129d529fe
    physical_lines:
    - - 40
      - 40
    use: 历史 master 配置金丝雀
  PAN_OLD:
    path: mykernel/debug/panic.c
    commit_short12: e8e60cd19540
    blob_short12: a66882bf491d
    physical_lines:
    - - 79
      - 79
    use: 历史 master panic 金丝雀
  FLAGS_DIRECT:
    path: mykernel/scripts/options_flags.cmake
    commit_short12: 265f8a5a04cd
    blob_short12: 6019436417ad
    physical_lines:
    - - 41
      - 41
    use: 实时 direct master 配置金丝雀
  PAN_DIRECT:
    path: mykernel/debug/panic.c
    commit_short12: 265f8a5a04cd
    blob_short12: 2e9d5b195559
    physical_lines:
    - - 79
      - 79
    use: 实时 direct master panic 金丝雀
  CONV:
    path: agent-workspace/conventions.md
    commit_short12: 265f8a5a04cd
    blob_short12: ca21465d1319
    physical_lines:
    - - 6
      - 6
    use: direct master 写区自检逐字原句。
    original_identity:
      task_id:
        physical_line: 16
        value: MYOS2-DR-0NN
  rule.00-work-order.md:
    path: agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
    commit_short12: ac29315d3aa9
    blob_short12: ddc6117ded77
    physical_lines:
    - - 1
      - 610
    use: 现行工作令及角色分离、发表与暂停。
    original_identity:
      task_id:
        physical_line: 2
        value: MYOS2-LEAD-002
      track_id:
        physical_line: 3
        value: MYOS2-LEAD-002
      record_type:
        physical_line: 4
        value: work_order_with_owner_supplements
  rule.README.md:
    path: agent-workspace/README.md
    commit_short12: ac29315d3aa9
    blob_short12: 1deef3891013
    physical_lines:
    - - 1
      - 52
    use: 工作区导航与存档。
    original_identity:
      record_type:
        physical_line: 4
        value: workspace_charter
  rule.conventions.md:
    path: agent-workspace/conventions.md
    commit_short12: ac29315d3aa9
    blob_short12: ca21465d1319
    physical_lines:
    - - 1
      - 63
    use: 写区、元数据与来源。
    original_identity:
      task_id:
        physical_line: 16
        value: MYOS2-DR-0NN
  rule.00-gpt-task-protocol-v2.md:
    path: agent-workspace/tasks/00-gpt-task-protocol-v2.md
    commit_short12: ac29315d3aa9
    blob_short12: ebb0e304cf48
    physical_lines:
    - - 1
      - 117
    use: P1–P13 与正式定义体引文。
    original_identity:
      record_type:
        physical_line: 4
        value: gpt_task_protocol
      track_id:
        physical_line: 7
        value: MYOS2-LEAD-001
  rule.18-deferred-findings-and-resume.md:
    path: agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md
    commit_short12: ac29315d3aa9
    blob_short12: 4d22d565ab9e
    physical_lines:
    - - 1
      - 108
    use: 延期登记与重开。
    original_identity:
      task_id:
        physical_line: 2
        value: MYOS2-LEAD-002
      track_id:
        physical_line: 3
        value: MYOS2-LEAD-002
      record_type:
        physical_line: 4
        value: owner_supplement_deferred_findings_and_resume_entry
  rule.24-chatgpt-specialist-conversation-separation.md:
    path: agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md
    commit_short12: ac29315d3aa9
    blob_short12: a0156f00594d
    physical_lines:
    - - 1
      - 41
    use: 执行与主线职责。
    original_identity:
      task_id:
        physical_line: 2
        value: MYOS2-LEAD-002
      track_id:
        physical_line: 3
        value: MYOS2-LEAD-002
      record_type:
        physical_line: 4
        value: owner_direction_chatgpt_execution_conversation_separation
  rule.28-review-and-next-batch-same-turn.md:
    path: agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md
    commit_short12: ac29315d3aa9
    blob_short12: 9a8b0d039cef
    physical_lines:
    - - 1
      - 45
    use: 裁定与后继同轮发表。
    original_identity:
      task_id:
        physical_line: 2
        value: MYOS2-LEAD-002
      track_id:
        physical_line: 3
        value: MYOS2-LEAD-002
      record_type:
        physical_line: 4
        value: owner_direction_same_turn_acceptance_and_next_task
  rule.63-github-write-retry-and-readback.md:
    path: agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md
    commit_short12: ac29315d3aa9
    blob_short12: 2dd70d822b3b
    physical_lines:
    - - 1
      - 79
    use: 暂态失败先核效果再有限重试。
    original_identity:
      task_id:
        physical_line: 2
        value: MYOS2-LEAD-002
      track_id:
        physical_line: 3
        value: MYOS2-LEAD-002
      record_type:
        physical_line: 4
        value: owner_direction_github_transient_write_retry_and_readback
  rule.79-work-package-sizing-and-pro-review.md:
    path: agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md
    commit_short12: ac29315d3aa9
    blob_short12: 3b92828411e5
    physical_lines:
    - - 1
      - 68
    use: 工作包粒度与实质新增。
    original_identity:
      task_id:
        physical_line: 2
        value: MYOS2-LEAD-002
      track_id:
        physical_line: 3
        value: MYOS2-LEAD-002
      record_type:
        physical_line: 4
        value: workload_accounting_and_work_package_design_decision
  rule.110-owner-communication-and-delivery-continuity.md:
    path: agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md
    commit_short12: ac29315d3aa9
    blob_short12: ae8f04daa248
    physical_lines:
    - - 1
      - 58
    use: 向 Owner 沟通与交付。
    original_identity:
      task_id:
        physical_line: 2
        value: MYOS2-LEAD-002
      track_id:
        physical_line: 3
        value: MYOS2-LEAD-002
      record_type:
        physical_line: 4
        value: owner_communication_and_delivery_continuity_supplement
  rule.124-model-routing-and-pro-message-budget.md:
    path: agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md
    commit_short12: ac29315d3aa9
    blob_short12: c84b0e04c524
    physical_lines:
    - - 1
      - 65
    use: 模型及预算。
    original_identity:
      task_id:
        physical_line: 2
        value: MYOS2-LEAD-002
      track_id:
        physical_line: 3
        value: MYOS2-LEAD-002
      record_type:
        physical_line: 4
        value: owner_model_routing_and_next_message_reminder_supplement
  rule.193-mainline-context-thresholds-and-model-availability.md:
    path: agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md
    commit_short12: ac29315d3aa9
    blob_short12: a66d24912f6f
    physical_lines:
    - - 1
      - 68
    use: 历史门限和型号。
    original_identity:
      task_id:
        physical_line: 2
        value: MYOS2-LEAD-002
      track_id:
        physical_line: 3
        value: MYOS2-LEAD-002
      record_type:
        physical_line: 4
        value: owner_mainline_context_threshold_and_model_availability_supplement
  rule.194-owner-continuity-and-copyable-return.md:
    path: agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md
    commit_short12: ac29315d3aa9
    blob_short12: 9ad1f8667620
    physical_lines:
    - - 1
      - 140
    use: 接续与出处。
    original_identity:
      task_id:
        physical_line: 2
        value: MYOS2-LEAD-002
      track_id:
        physical_line: 3
        value: MYOS2-LEAD-002
      record_type:
        physical_line: 4
        value: owner_recovery_guidance_and_copyable_return_supplement
  rule.198-repository-first-compact-relay.md:
    path: agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md
    commit_short12: ac29315d3aa9
    blob_short12: 5f2b12f75534
    physical_lines:
    - - 1
      - 59
    use: 仓库成品和简短交回。
    original_identity:
      task_id:
        physical_line: 2
        value: MYOS2-LEAD-002
      track_id:
        physical_line: 3
        value: MYOS2-LEAD-002
      record_type:
        physical_line: 4
        value: owner_repository_first_compact_relay_supplement
  rule.210-mainline-c11-recovery-and-context-thresholds.md:
    path: agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md
    commit_short12: ac29315d3aa9
    blob_short12: 56dddd4d796d
    physical_lines:
    - - 1
      - 67
    use: C11 的历史阶段。
    original_identity:
      task_id:
        physical_line: 2
        value: MYOS2-LEAD-002
      track_id:
        physical_line: 3
        value: MYOS2-LEAD-002
      record_type:
        physical_line: 4
        value: owner_directed_recovery_and_context_threshold_update
  rule.223-mainline-c12-recovery-and-context-thresholds.md:
    path: agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md
    commit_short12: ac29315d3aa9
    blob_short12: 968a986742bb
    physical_lines:
    - - 1
      - 122
    use: C12 的恢复、局部规范及交接。
    original_identity:
      task_id:
        physical_line: 2
        value: MYOS2-LEAD-002
      track_id:
        physical_line: 3
        value: MYOS2-LEAD-002
      record_type:
        physical_line: 4
        value: owner_directed_mainline_recovery
read_channel: mixed
read_channel_detail: 本机固定 Git 对象、作者首次直接 GitHub 只读回执及项目指导的固定本机快照。
actual_G00:
  status: PASS
  at: '2026-12-12T16:51:11+08:00'
  direct_ref_objects_verified: 4
  exec_parent_short12: 2c5f2b3a0c4c
  exec_parent_non_tree_objects: 2434
  contract_blob_short12: a41aa07ad79f
  verified_receipt_sha256_short12: 87f63600118d
  state_at_read_sha256_short12: 70c63949b60b
  dispatch_sha256_short12: 536538d8ca2a
  package_sha256_short12: 1b4b53e0548c
  window_owner_receipt_sha256_short12: 65a6e4d9cf9b
  role_protocol_sha256_short12: 418e1dc94100
  all_prior_discussion_equal: true
  prs:
    '16':
      state: OPEN/READY
      head_short12: ac29315d3aa9
      base: master
      reported_base_object_short12: de3bb1df906a
      body_utf16_length: 65532
      body_fingerprint: 3c8e3dd980873053
      complete_pages:
        issue-comments:
        - 22
        - 0
        inline-comments:
        - 0
        reviews:
        - 1
        - 0
      totals:
        issue-comments: 22
        inline-comments: 0
        reviews: 1
      issue_comment_four_field_fingerprint: 9f12b2ea80b4812b
    '17':
      state: OPEN/DRAFT
      head_short12: 2c5f2b3a0c4c
      base: master
      reported_base_object_short12: de3bb1df906a
      body_utf16_length: 65507
      body_fingerprint: e242a2cbaab799f2
      complete_pages:
        issue-comments:
        - 100
        - 100
        - 100
        - 71
        - 0
        inline-comments:
        - 0
        reviews:
        - 30
        - 0
      totals:
        issue-comments: 371
        inline-comments: 0
        reviews: 30
      issue_comment_four_field_fingerprint: 415faa65ead9ae00
  target_directory_empty: true
  publisher_lock_free: true
  author_delivery_marker_hits: 0
  unique_required_markers: 231
  absent_required_markers: 137
actual_G04: PENDING_POST_PUBLICATION
signed_184_original:
  input_key: A184
  embedded_first_line: 88
  followup_line: 91
  sha256_short12: b85b924093c5
  prior_G04_author_stop_sha256_short12: c51afb8cc9fc
lead_release:
  commit_short12: ac29315d3aa9
  contract: agent-workspace/lead/MYOS2-LEAD-002/255-kernel-errno-name-lookup-contract.md
  review: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-TTY-POSITIONED-OUTPUT-184-review.md
  checkpoint: agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-12-positioned-tty184-reviewed-errno185.md
  release_comment: https://github.com/08822407d/MyOS2/pull/17#issuecomment-7648639740
  nav_comment: https://github.com/08822407d/MyOS2/pull/16#issuecomment-7648641047
  stage: RELEASED_AND_READ_BACK
protocol_v2: P1–P13
personal_guidance:
  project_rules: 16
  work_order_last_physical_line: 610
  MA_common_version: 1.1-r10.359（01–14、16十五条全文）
  Mne_scope: 局部接收与命名
  read_entries: 28
  personal_read_ledger_sha256_short12: 5cbc32a41465
  fixed_supplemental_guidance:
  - origin: Meta-Agent
    path: reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/06-independent-design/49-common-guidance-1.1-r10.359-release.md
    short12: 016ab9422da4
    physical_lines:
    - 1
    - 17
    sha256_short12: 747381e11a89
  - origin: Meta-Agent
    path: reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/04-pack.md
    short12: 590e4eb16508
    physical_lines:
    - 1
    - 35
    sha256_short12: d93ef66c34dc
  - origin: Meta-Agent
    path: reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/05-distribution.md
    short12: 590e4eb16508
    physical_lines:
    - 1
    - 33
    sha256_short12: 2895ff5b585b
  - origin: Meta-Agent
    path: current/behavior-guidance-entry.md
    short12: b234c6c91a2e
    physical_lines:
    - 1
    - 49
    sha256_short12: b6f90a7ded46
  - origin: Meta-Agent
    path: agent-guidance/model-registry.md
    short12: b234c6c91a2e
    physical_lines:
    - 1
    - 94
    sha256_short12: d028276fd654
  - origin: Mnemosyne
    path: README.md
    short12: 273f02080353
    physical_lines:
    - 1
    - 44
    sha256_short12: 6470d9888f7e
  - origin: Mnemosyne
    path: commands/receive-mnemosyne-handoff.md
    short12: 273f02080353
    physical_lines:
    - 1
    - 86
    sha256_short12: 27c9c8ae49f3
  - origin: Mnemosyne
    path: current/human-approved-spec.md
    short12: 273f02080353
    physical_lines:
    - 186
    - 205
    sha256_short12: 6565dda20b88
  - origin: Mnemosyne
    path: notes/registries/project-research-display-name-registry-v0.1.md
    short12: 273f02080353
    physical_lines:
    - 445
    - 595
    sha256_short12: 44623fc0b5cd
  - origin: Meta-Agent 共用 1.1-r10.359 归档
    path: README.md
    short12: 590e4eb16508
    physical_lines:
    - 1
    - 19
    sha256_short12: 2022395d8ee4
  - origin: Meta-Agent 共用 1.1-r10.359 归档
    path: archive/agent-guidance/norm-candidates/README.md
    short12: 590e4eb16508
    physical_lines:
    - 1
    - 94
    sha256_short12: 8a04c2610fe0
  - origin: Meta-Agent 共用 1.1-r10.359 归档
    path: FULL-RULES.md
    short12: 590e4eb16508
    physical_lines:
    - 1
    - 572
    sha256_short12: c875594cc212
direct_refs:
  refs/heads/agent/MYOS2-LEAD-002: ac29315d3aa9
  refs/heads/claude/dazzling-cori-q0dnyt: 2c5f2b3a0c4c
  refs/heads/time: a039d9803ade
  refs/heads/master: 265f8a5a04cd
direct_master_parents:
- e8e60cd19540
- a039d9803ade
direct_master_tree: 6573fbc8756d
workspace_first_parent_count: 149
other_entries_second_parent_count: 1107
branch_canary_quotes:
  time:
    flags: "\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\"
    panic: "\tthis_cpu = smp_processor_id();"
  historical_master:
    flags: "\t-m64 -mcmodel=large -fPIE \\"
    panic: "\tthis_cpu = raw_smp_processor_id();"
  direct_master:
    flags: "\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\"
    panic: "\tthis_cpu = smp_processor_id();"
canary_evidence:
  time:
    flags:
      input_key: FLAGS
      line: 41
      blob_short12: 6019436417ad
      sha256_short12_with_LF: cbbe2a0a6613
    panic:
      input_key: PAN
      line: 79
      blob_short12: 2e9d5b195559
      sha256_short12_with_LF: fbc05cdd7f27
  historical_master:
    flags:
      input_key: FLAGS_OLD
      line: 40
      blob_short12: 69f129d529fe
      sha256_short12_with_LF: c507a180ec1d
    panic:
      input_key: PAN_OLD
      line: 79
      blob_short12: a66882bf491d
      sha256_short12_with_LF: 274d8814828a
  direct_master:
    flags:
      input_key: FLAGS_DIRECT
      line: 41
      blob_short12: 6019436417ad
      sha256_short12_with_LF: cbbe2a0a6613
    panic:
      input_key: PAN_DIRECT
      line: 79
      blob_short12: 2e9d5b195559
      sha256_short12_with_LF: fbc05cdd7f27
whole_line_cross_counts:
  time:
    time:
      flags: 1
      panic: 1
    historical_master:
      flags: 0
      panic: 0
    direct_master:
      flags: 1
      panic: 1
  historical_master:
    time:
      flags: 0
      panic: 0
    historical_master:
      flags: 1
      panic: 1
    direct_master:
      flags: 0
      panic: 0
  direct_master:
    time:
      flags: 1
      panic: 1
    historical_master:
      flags: 0
      panic: 0
    direct_master:
      flags: 1
      panic: 1
P9_7_live_text_disjointness: NO_LONGER_DISTINGUISHES
startup_selfcheck_quote: 2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。
self_check:
  verified_claims: 8
  quotes_reconfirmed: 8
  downgraded_to_inferred: 0
artifact_index:
  kernel-errno-name-lookup.md:
    blob_short12: 342949f418a7
    sha256_short12: 2a922aecd6c1
    bytes: 23917
    physical_lines: 572
  facts-and-boundaries.yaml:
    blob_short12: f2acca16726a
    sha256_short12: b20148754341
    bytes: 110185
    physical_lines: 4414
  kernel-errno-name-lookup-paths.dot:
    blob_short12: '934038238562'
    sha256_short12: c1cc61b7d54a
    bytes: 25597
    physical_lines: 528
  deferred-findings.yaml:
    blob_short12: b0868cf01fcd
    sha256_short12: ac18921c7d91
    bytes: 62106
    physical_lines: 1921
  evidence.md:
    blob_short12: c0ff9ca7c722
    sha256_short12: f7e03abc5ef4
    bytes: 34307
    physical_lines: 1051
frozen_graph_files:
  facts-and-boundaries.yaml:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/facts-and-boundaries.yaml
    blob_short12: f2acca16726a
    sha256_short12: b20148754341
    physical_lines:
      r184_02:
        nodes:
        - 3804
        - 3809
        edges:
        - 3880
        - 3940
      errno_185:
        nodes:
        - 3810
        - 3878
        edges:
        - 3941
        - 4345
    nodes: 25
    edges: 25
    repeat_ids: 0
    dangling_endpoints: 0
    unresolved_evidence_keys: 0
    repeated_evidence_keys_within_edge: 0
  kernel-errno-name-lookup-paths.dot:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/kernel-errno-name-lookup-paths.dot
    blob_short12: '934038238562'
    sha256_short12: c1cc61b7d54a
    physical_lines:
      r184_02:
        nodes:
        - 475
        - 476
        edges:
        - 477
        - 477
        digraph_lines:
        - 474
        - 478
      errno_185:
        nodes:
        - 481
        - 503
        edges:
        - 504
        - 527
        digraph_lines:
        - 480
        - 528
    nodes: 25
    edges: 25
    repeat_ids: 0
    dangling_endpoints: 0
    unresolved_evidence_keys: 0
    repeated_evidence_keys_within_edge: 0
result_counts:
  groups: 6
  queries: 13
  named: 7
  'null': 6
  reads_low: 5
  reads_high: 5
  no_slot_read: 3
  null_in_table: 3
  null_out_of_range: 3
document_corrections:
  R184-01: OPEN / 已补正，待独审
  R184-02: OPEN / 已补正，待独审
full_local_P9: NOT_RUN
execution_scope:
  preprocessing: NOT_RUN
  project_programs: NOT_RUN
  project_scripts: NOT_RUN
  compilation: NOT_RUN
  link: NOT_RUN
  Graphviz: NOT_RUN
  device_io: NOT_RUN
  vm: NOT_RUN
  bare_metal: NOT_RUN
  project_runtime: NOT_RUN
  full_local_P9: NOT_RUN
write_retry_log: 作者不承担远端发布
---

# 第 185 批冻结候选

R184-01 七案末色与原整数键一致，R184-02 三笔按 A、空格、1 顺序覆盖同一格。两项均已补正，分别待独审。185 的十三次查询读出表长 134/19，七有名、六空，读低表/读高表/无读取为 5/5/3。

| 成品 | Blob 短12 | 字节 | 读取入口 |
| --- | --- | ---: | --- |
| [MANIFEST.md](MANIFEST.md) | 外置收据 | 外置收据 | 实际发令、首次门、读账、出件索引和执行边界。自身摘要由本机交回收据绑定。 |
| [kernel-errno-name-lookup.md](kernel-errno-name-lookup.md) | 342949f418a7 | 23917 | 维护者可读的 184 补正、十三案与两个名称表的实长及相邻消费。 |
| [facts-and-boundaries.yaml](facts-and-boundaries.yaml) | f2acca16726a | 110185 | 两路可机读查询、184 独立重演、整数键明细及两段图。 |
| [kernel-errno-name-lookup-paths.dot](kernel-errno-name-lookup-paths.dot) | 934038238562 | 25597 | 184 补正图和 185 名称查找图，节点和证据键可与事实件逐条配对。 |
| [deferred-findings.yaml](deferred-findings.yaml) | b0868cf01fcd | 62106 | 待独审的两项 184 补正、11 个文档历史判闭和技术待证。 |
| [evidence.md](evidence.md) | c0ff9ca7c722 | 34307 | 八个正式窗口、新旧图字段及成品末色和查名结果的逐案回读。 |

先读主件，再按事实件和 DOT 核对数值与路径。证据件从冻结成品读取原字段并保留八窗。拟独立判闭时使用待证件中的两套具体条件。

作者个人首次 G00 以直接完整 ref 和两 PR 全分页核验。历史与实时分支身份已分别复核，实时 master 与 time 的两种金丝雀文本分别同 Blob。完整本地 P9、Graphviz 与实际项目运行均为 NOT_RUN。本稿处于等发表和作者 G04 的阶段，主线验收仍为 PENDING。
