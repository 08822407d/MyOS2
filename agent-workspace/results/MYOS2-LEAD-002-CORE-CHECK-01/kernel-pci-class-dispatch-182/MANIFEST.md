---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-PCI-CLASS-DISPATCH-182
record_type: batch_manifest
evidence_class: 本席接收、四 ref 和两 PR、固定 Git 字节、六件及静态自检
produced_by: gpt-6.2-sol
model_per_owner: gpt-6.2-sol / max
authored_by: MYOS2-LEAD-002-CODEX-EXEC-42
author_task_id: 01a268e0-ba91-7372-9b1c-cea516557d67
client_model: gpt-6.2-sol
client_reasoning_effort: max
backend_attestation: UNATTESTED
publication_assignment: MYOS2-A-X14
publication_status: PENDING_POST_PUBLICATION
mainline_acceptance: PENDING
date: '2026-12-12'
date_timezone: Asia/Shanghai
base_snapshot: time（分支名）
source_pin_short12: a039d9803ade
phase: 2
read_channel: 专用检出中的固定 Git 对象与本机作者原记录。远端基线取 GitHub GET 留存。
inputs_read:
- snapshots/window-179-183/owner-resume.json
- snapshots/window-179-183/round-182/dispatches/author.json
- snapshots/window-179-183/round-182/package.json
- snapshots/window-179-183/work-182/author/reading-account.json
- snapshots/window-179-183/round-182/author-g00/verified.json
- agent-workspace/lead/MYOS2-LEAD-002/252-kernel-pci-class-dispatch-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DEVICE-NUMBER-FIELDS-181-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-12-device-number181-reviewed-pci-class182.md
- agent-workspace/conventions.md
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
- snapshots/window-179-183/round-182/author-g00/lead-ref.json
- snapshots/window-179-183/round-182/author-g00/exec-ref.json
- snapshots/window-179-183/round-182/author-g00/time-ref.json
- snapshots/window-179-183/round-182/author-g00/master-ref.json
- snapshots/window-179-183/round-182/author-g00/pr-16/pull.json
- snapshots/window-179-183/round-182/author-g00/pr-17/pull.json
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
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/kernel-pci-class-dispatch-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/kernel-pci-class-dispatch.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/evidence.md
input_identities:
  OWNER:
    path: snapshots/window-179-183/owner-resume.json
    version: 本机当轮原记录
    sha256_short12: ebf56413eaba
    physical_lines:
    - - 1
      - 21
    symbols_or_role: OWNER 原证据
  DISPATCH:
    path: snapshots/window-179-183/round-182/dispatches/author.json
    version: 本机当轮原记录
    sha256_short12: c9de2a96d7a7
    physical_lines:
    - - 1
      - 17
    symbols_or_role: DISPATCH 原证据
  PACK:
    path: snapshots/window-179-183/round-182/package.json
    version: 本机当轮原记录
    sha256_short12: 1a0c7ab0fa91
    physical_lines:
    - - 1
      - 14
    symbols_or_role: PACK 原证据
  READING:
    path: snapshots/window-179-183/work-182/author/reading-account.json
    version: 本机当轮原记录
    sha256_short12: '900224774822'
    physical_lines:
    - - 1
      - 1464
    symbols_or_role: 作者本人逐规则与逐对象读账
  G00:
    path: snapshots/window-179-183/round-182/author-g00/verified.json
    version: 本机当轮原记录
    sha256_short12: 546e55f325d7
    physical_lines:
    - - 1
      - 134
    symbols_or_role: G00 原证据
  C252:
    path: agent-workspace/lead/MYOS2-LEAD-002/252-kernel-pci-class-dispatch-contract.md
    branch: agent/MYOS2-LEAD-002
    commit_short12: 09e2f34ac907
    blob_short12: c52b3fdee126
    physical_lines:
    - - 1
      - 367
    symbols_or_role: 发表的 252 号合同全文
  REV181:
    path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DEVICE-NUMBER-FIELDS-181-review.md
    branch: agent/MYOS2-LEAD-002
    commit_short12: 09e2f34ac907
    blob_short12: 35ba6a779da5
    physical_lines:
    - - 56
      - 86
    - - 186
      - 200
    - - 218
      - 230
    - - 267
      - 295
    symbols_or_role: 主线采纳前言，具名原件两处补正与 C04
  CP181:
    path: agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-12-device-number181-reviewed-pci-class182.md
    branch: agent/MYOS2-LEAD-002
    commit_short12: 09e2f34ac907
    blob_short12: ba8d0c5897af
    physical_lines:
    - - 58
      - 125
    symbols_or_role: 181 停笔、正式裁定与 182 发令边界
  STARTUP:
    path: agent-workspace/conventions.md
    branch: master (direct)
    commit_short12: 265f8a5a04cd
    blob_short12: ca21465d1319
    physical_lines:
    - - 6
      - 6
    symbols_or_role: §1 第 2 条整句
  FLAGS_TIME:
    path: mykernel/scripts/options_flags.cmake
    branch: time
    commit_short12: a039d9803ade
    blob_short12: 6019436417ad
    physical_lines:
    - - 1
      - 85
    symbols_or_role: CMAKE_C_FLAGS 字节金丝雀及固定配置文本
  FLAGS_HIST:
    path: mykernel/scripts/options_flags.cmake
    branch: master (historical)
    commit_short12: e8e60cd19540
    blob_short12: 69f129d529fe
    physical_lines:
    - - 40
      - 40
    symbols_or_role: CMAKE_C_FLAGS 字节金丝雀及固定配置文本
  FLAGS_DIRECT:
    path: mykernel/scripts/options_flags.cmake
    branch: master (direct)
    commit_short12: 265f8a5a04cd
    blob_short12: 6019436417ad
    physical_lines:
    - - 41
      - 41
    symbols_or_role: CMAKE_C_FLAGS 字节金丝雀及固定配置文本
  PANIC_TIME:
    path: mykernel/debug/panic.c
    branch: time
    commit_short12: a039d9803ade
    blob_short12: 2e9d5b195559
    physical_lines:
    - - 79
      - 79
    symbols_or_role: panic 的 this_cpu 赋值金丝雀
  PANIC_HIST:
    path: mykernel/debug/panic.c
    branch: master (historical)
    commit_short12: e8e60cd19540
    blob_short12: a66882bf491d
    physical_lines:
    - - 79
      - 79
    symbols_or_role: panic 的 this_cpu 赋值金丝雀
  PANIC_DIRECT:
    path: mykernel/debug/panic.c
    branch: master (direct)
    commit_short12: 265f8a5a04cd
    blob_short12: 2e9d5b195559
    physical_lines:
    - - 79
      - 79
    symbols_or_role: panic 的 this_cpu 赋值金丝雀
  REF_LEAD:
    path: snapshots/window-179-183/round-182/author-g00/lead-ref.json
    version: 本机当轮原记录
    sha256_short12: 2caf2770cacd
    physical_lines:
    - - 1
      - 10
    symbols_or_role: 完整远端引用及对象
  REF_EXEC:
    path: snapshots/window-179-183/round-182/author-g00/exec-ref.json
    version: 本机当轮原记录
    sha256_short12: 14e318187690
    physical_lines:
    - - 1
      - 10
    symbols_or_role: 完整远端引用及对象
  REF_TIME:
    path: snapshots/window-179-183/round-182/author-g00/time-ref.json
    version: 本机当轮原记录
    sha256_short12: 18e9ad6929e5
    physical_lines:
    - - 1
      - 10
    symbols_or_role: 完整远端引用及对象
  REF_MASTER:
    path: snapshots/window-179-183/round-182/author-g00/master-ref.json
    version: 本机当轮原记录
    sha256_short12: c8158acf22f3
    physical_lines:
    - - 1
      - 10
    symbols_or_role: 完整远端引用及对象
  PR16:
    path: snapshots/window-179-183/round-182/author-g00/pr-16/pull.json
    version: 本机当轮原记录
    sha256_short12: 8a7520b1d788
    physical_lines:
    - - 1
      - 363
    symbols_or_role: 原始开放状态、Draft 标志、分支头与基分支
  PR17:
    path: snapshots/window-179-183/round-182/author-g00/pr-17/pull.json
    version: 本机当轮原记录
    sha256_short12: 8c4e4ce1d4b2
    physical_lines:
    - - 1
      - 363
    symbols_or_role: 原始开放状态、Draft 标志、分支头与基分支
  RULE_00:
    path: agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
    branch: agent/MYOS2-LEAD-002
    commit_short12: 09e2f34ac907
    blob_short12: ddc6117ded77
    physical_lines:
    - - 1
      - 610
    symbols_or_role: 第 182 批本人读取的项目规则
  RULE_01:
    path: agent-workspace/README.md
    branch: agent/MYOS2-LEAD-002
    commit_short12: 09e2f34ac907
    blob_short12: 1deef3891013
    physical_lines:
    - - 1
      - 52
    symbols_or_role: 第 182 批本人读取的项目规则
  RULE_02:
    path: agent-workspace/conventions.md
    branch: agent/MYOS2-LEAD-002
    commit_short12: 09e2f34ac907
    blob_short12: ca21465d1319
    physical_lines:
    - - 1
      - 63
    symbols_or_role: 第 182 批本人读取的项目规则
  RULE_03:
    path: agent-workspace/tasks/00-gpt-task-protocol-v2.md
    branch: agent/MYOS2-LEAD-002
    commit_short12: 09e2f34ac907
    blob_short12: ebb0e304cf48
    physical_lines:
    - - 1
      - 117
    symbols_or_role: 第 182 批本人读取的项目规则
  RULE_04:
    path: agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md
    branch: agent/MYOS2-LEAD-002
    commit_short12: 09e2f34ac907
    blob_short12: 4d22d565ab9e
    physical_lines:
    - - 1
      - 108
    symbols_or_role: 第 182 批本人读取的项目规则
  RULE_05:
    path: agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md
    branch: agent/MYOS2-LEAD-002
    commit_short12: 09e2f34ac907
    blob_short12: a0156f00594d
    physical_lines:
    - - 1
      - 41
    symbols_or_role: 第 182 批本人读取的项目规则
  RULE_06:
    path: agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md
    branch: agent/MYOS2-LEAD-002
    commit_short12: 09e2f34ac907
    blob_short12: 9a8b0d039cef
    physical_lines:
    - - 1
      - 45
    symbols_or_role: 第 182 批本人读取的项目规则
  RULE_07:
    path: agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md
    branch: agent/MYOS2-LEAD-002
    commit_short12: 09e2f34ac907
    blob_short12: 2dd70d822b3b
    physical_lines:
    - - 1
      - 79
    symbols_or_role: 第 182 批本人读取的项目规则
  RULE_08:
    path: agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md
    branch: agent/MYOS2-LEAD-002
    commit_short12: 09e2f34ac907
    blob_short12: 3b92828411e5
    physical_lines:
    - - 1
      - 68
    symbols_or_role: 第 182 批本人读取的项目规则
  RULE_09:
    path: agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md
    branch: agent/MYOS2-LEAD-002
    commit_short12: 09e2f34ac907
    blob_short12: ae8f04daa248
    physical_lines:
    - - 1
      - 58
    symbols_or_role: 第 182 批本人读取的项目规则
  RULE_10:
    path: agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md
    branch: agent/MYOS2-LEAD-002
    commit_short12: 09e2f34ac907
    blob_short12: c84b0e04c524
    physical_lines:
    - - 1
      - 65
    symbols_or_role: 第 182 批本人读取的项目规则
  RULE_11:
    path: agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md
    branch: agent/MYOS2-LEAD-002
    commit_short12: 09e2f34ac907
    blob_short12: a66d24912f6f
    physical_lines:
    - - 1
      - 68
    symbols_or_role: 第 182 批本人读取的项目规则
  RULE_12:
    path: agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md
    branch: agent/MYOS2-LEAD-002
    commit_short12: 09e2f34ac907
    blob_short12: 9ad1f8667620
    physical_lines:
    - - 1
      - 140
    symbols_or_role: 第 182 批本人读取的项目规则
  RULE_13:
    path: agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md
    branch: agent/MYOS2-LEAD-002
    commit_short12: 09e2f34ac907
    blob_short12: 5f2b12f75534
    physical_lines:
    - - 1
      - 59
    symbols_or_role: 第 182 批本人读取的项目规则
  RULE_14:
    path: agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md
    branch: agent/MYOS2-LEAD-002
    commit_short12: 09e2f34ac907
    blob_short12: 56dddd4d796d
    physical_lines:
    - - 1
      - 67
    symbols_or_role: 第 182 批本人读取的项目规则
  RULE_15:
    path: agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md
    branch: agent/MYOS2-LEAD-002
    commit_short12: 09e2f34ac907
    blob_short12: 968a986742bb
    physical_lines:
    - - 1
      - 122
    symbols_or_role: 第 182 批本人读取的项目规则
  FACT182:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/facts-and-boundaries.yaml
    version: 182 作者冻结原字节
    publication_commit: PENDING_POST_PUBLICATION
    blob_short12: ad291d2c0da0
    physical_lines:
    - - 1
      - 3022
    symbols_or_role: 清单所列文件、使用范围与字节统计
    graph_physical_lines:
    - - 2370
      - 2483
    - - 2485
      - 3022
  DOT182:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/kernel-pci-class-dispatch-paths.dot
    version: 182 作者冻结原字节
    publication_commit: PENDING_POST_PUBLICATION
    blob_short12: c9097f8cd628
    physical_lines:
    - - 1
      - 268
    symbols_or_role: 清单所列文件、使用范围与字节统计
    graph_physical_lines:
    - - 176
      - 213
    - - 215
      - 267
  CAND_kernel-pci-class-dispatch.md:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/kernel-pci-class-dispatch.md
    version: 182 作者冻结原字节
    publication_commit: PENDING_POST_PUBLICATION
    blob_short12: 8b2940326458
    physical_lines:
    - - 1
      - 461
    symbols_or_role: 清单所列文件、使用范围与字节统计
  CAND_deferred-findings.yaml:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/deferred-findings.yaml
    version: 182 作者冻结原字节
    publication_commit: PENDING_POST_PUBLICATION
    blob_short12: e4507e5d6c53
    physical_lines:
    - - 1
      - 821
    symbols_or_role: 清单所列文件、使用范围与字节统计
  CAND_evidence.md:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/evidence.md
    version: 182 作者冻结原字节
    publication_commit: PENDING_POST_PUBLICATION
    blob_short12: 4196496c75bc
    physical_lines:
    - - 1
      - 648
    symbols_or_role: 清单所列文件、使用范围与字节统计
status: final
open_questions:
- R181-01 与 R181-02 已分别补正，待本批独审逐项裁定。
- 实际活动翻译单元、工具链、候选类型及 ABI 待证。
- 实际配置读值、名称表状态、入口执行与后续设备效果待证。
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
TASK_RECEIVED: true
guidance_refresh_completed: true
guidance_account:
  file: snapshots/window-179-183/work-182/author/reading-account.json
  sha256_short12: '900224774822'
  rules_index_sha256_short12: a7f6c34b74f2
  project_count: 16
  work_order_full_read: §31 / L610
  Meta_Agent: 1.1-r10.359 的 01–14、16 条全文 L1–572
  read_profile:
    project_guidance: required
    meta_agent_guidance: required
    mnemosyne_guidance: 'no'
    mnemosyne_receive_format: task_local_only
    mnemosyne_naming: required
  read_rows:
  - key: 0
    version: agent/MYOS2-LEAD-002@09e2f34ac907
    path: agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
    lines:
    - 1
    - 610
    file_sha256_short12: 199d80aca4e3
    selection_sha256_short12: 199d80aca4e3
  - key: 1
    version: agent/MYOS2-LEAD-002@09e2f34ac907
    path: agent-workspace/README.md
    lines:
    - 1
    - 52
    file_sha256_short12: 3eacc59b473a
    selection_sha256_short12: 3eacc59b473a
  - key: 2
    version: agent/MYOS2-LEAD-002@09e2f34ac907
    path: agent-workspace/conventions.md
    lines:
    - 1
    - 63
    file_sha256_short12: 78cf52c177ed
    selection_sha256_short12: 78cf52c177ed
  - key: 3
    version: agent/MYOS2-LEAD-002@09e2f34ac907
    path: agent-workspace/tasks/00-gpt-task-protocol-v2.md
    lines:
    - 1
    - 117
    file_sha256_short12: 3a38f239f4a8
    selection_sha256_short12: 3a38f239f4a8
  - key: 4
    version: agent/MYOS2-LEAD-002@09e2f34ac907
    path: agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md
    lines:
    - 1
    - 108
    file_sha256_short12: 87611ad53e68
    selection_sha256_short12: 87611ad53e68
  - key: 5
    version: agent/MYOS2-LEAD-002@09e2f34ac907
    path: agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md
    lines:
    - 1
    - 41
    file_sha256_short12: 9fbdaf9a174b
    selection_sha256_short12: 9fbdaf9a174b
  - key: 6
    version: agent/MYOS2-LEAD-002@09e2f34ac907
    path: agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md
    lines:
    - 1
    - 45
    file_sha256_short12: 3c4665950f27
    selection_sha256_short12: 3c4665950f27
  - key: 7
    version: agent/MYOS2-LEAD-002@09e2f34ac907
    path: agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md
    lines:
    - 1
    - 79
    file_sha256_short12: a60f26834a71
    selection_sha256_short12: a60f26834a71
  - key: 8
    version: agent/MYOS2-LEAD-002@09e2f34ac907
    path: agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md
    lines:
    - 1
    - 68
    file_sha256_short12: 4170527390d2
    selection_sha256_short12: 4170527390d2
  - key: 9
    version: agent/MYOS2-LEAD-002@09e2f34ac907
    path: agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md
    lines:
    - 1
    - 58
    file_sha256_short12: e2f8e1ad062d
    selection_sha256_short12: e2f8e1ad062d
  - key: 10
    version: agent/MYOS2-LEAD-002@09e2f34ac907
    path: agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md
    lines:
    - 1
    - 65
    file_sha256_short12: 256e51a561a5
    selection_sha256_short12: 256e51a561a5
  - key: 11
    version: agent/MYOS2-LEAD-002@09e2f34ac907
    path: agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md
    lines:
    - 1
    - 68
    file_sha256_short12: 94610f2cbccc
    selection_sha256_short12: 94610f2cbccc
  - key: 12
    version: agent/MYOS2-LEAD-002@09e2f34ac907
    path: agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md
    lines:
    - 1
    - 140
    file_sha256_short12: b48ecd092860
    selection_sha256_short12: b48ecd092860
  - key: 13
    version: agent/MYOS2-LEAD-002@09e2f34ac907
    path: agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md
    lines:
    - 1
    - 59
    file_sha256_short12: 078c013e797e
    selection_sha256_short12: 078c013e797e
  - key: 14
    version: agent/MYOS2-LEAD-002@09e2f34ac907
    path: agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md
    lines:
    - 1
    - 67
    file_sha256_short12: 15df133f06ce
    selection_sha256_short12: 15df133f06ce
  - key: 15
    version: agent/MYOS2-LEAD-002@09e2f34ac907
    path: agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md
    lines:
    - 1
    - 122
    file_sha256_short12: 5663f6a293fe
    selection_sha256_short12: 5663f6a293fe
  - key: 16
    version: Meta-Agent/016ab9422da4
    path: reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/06-independent-design/49-common-guidance-1.1-r10.359-release.md
    lines:
    - 1
    - 17
    file_sha256_short12: 747381e11a89
    selection_sha256_short12: 747381e11a89
  - key: 17
    version: Meta-Agent/590e4eb16508
    path: reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/04-pack.md
    lines:
    - 1
    - 35
    file_sha256_short12: d93ef66c34dc
    selection_sha256_short12: d93ef66c34dc
  - key: 18
    version: Meta-Agent/590e4eb16508
    path: reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/05-distribution.md
    lines:
    - 1
    - 33
    file_sha256_short12: 2895ff5b585b
    selection_sha256_short12: 2895ff5b585b
  - key: 19
    version: Meta-Agent/b234c6c91a2e
    path: current/behavior-guidance-entry.md
    lines:
    - 1
    - 49
    file_sha256_short12: b6f90a7ded46
    selection_sha256_short12: b6f90a7ded46
  - key: 20
    version: Meta-Agent/b234c6c91a2e
    path: agent-guidance/model-registry.md
    lines:
    - 1
    - 94
    file_sha256_short12: d028276fd654
    selection_sha256_short12: d028276fd654
  - key: 21
    version: Mnemosyne/273f02080353
    path: README.md
    lines:
    - 1
    - 44
    file_sha256_short12: 6470d9888f7e
    selection_sha256_short12: 6470d9888f7e
  - key: 22
    version: Mnemosyne/273f02080353
    path: commands/receive-mnemosyne-handoff.md
    lines:
    - 1
    - 86
    file_sha256_short12: 27c9c8ae49f3
    selection_sha256_short12: 27c9c8ae49f3
  - key: 23
    version: Mnemosyne/273f02080353
    path: current/human-approved-spec.md
    lines:
    - 186
    - 205
    file_sha256_short12: 6565dda20b88
    selection_sha256_short12: 2bdde7d5727a
  - key: 24
    version: Mnemosyne/273f02080353
    path: notes/registries/project-research-display-name-registry-v0.1.md
    lines:
    - 445
    - 595
    file_sha256_short12: 44623fc0b5cd
    selection_sha256_short12: cac638b16b60
  - key: 25
    version: Meta-Agent 1.1-r10.359 审阅包
    path: README.md
    lines:
    - 1
    - 19
    file_sha256_short12: 2022395d8ee4
    selection_sha256_short12: 2022395d8ee4
  - key: 26
    version: Meta-Agent 1.1-r10.359 审阅包
    path: archive/agent-guidance/norm-candidates/README.md
    lines:
    - 1
    - 94
    file_sha256_short12: 8a04c2610fe0
    selection_sha256_short12: 8a04c2610fe0
  - key: 27
    version: Meta-Agent 1.1-r10.359 审阅包
    path: FULL-RULES.md
    lines:
    - 1
    - 572
    file_sha256_short12: c875594cc212
    selection_sha256_short12: c875594cc212
startup_selfcheck_quote: 2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。
G00: PASS
G00_time: '2026-12-12T14:11:59+08:00'
G00_result_directory_empty: true
G00_publisher_lock_free: true
G00_actual_author_marker_hits: 0
G00_positive_marker_count: 207
G00_zero_marker_count: 99
G00_fixed_release:
  lead_short12: 09e2f34ac907
  exec_parent_short12: f604678d9ef1
  contract_blob_short12: c52b3fdee126
  release_url: https://github.com/08822407d/MyOS2/pull/17#issuecomment-7646069202
  navigation_url: https://github.com/08822407d/MyOS2/pull/16#issuecomment-7646070851
  marker_ledger: snapshots/window-179-183/round-182/author-g00/marker-ledger.json
G00_refs:
  lead:
    ref: refs/heads/agent/MYOS2-LEAD-002
    type: commit
    commit_short12: 09e2f34ac907
    non_tree_objects: 1935
  exec:
    ref: refs/heads/claude/dazzling-cori-q0dnyt
    type: commit
    commit_short12: f604678d9ef1
    non_tree_objects: 2416
  time:
    ref: refs/heads/time
    type: commit
    commit_short12: a039d9803ade
    non_tree_objects: 1107
  master:
    ref: refs/heads/master
    type: commit
    commit_short12: 265f8a5a04cd
    non_tree_objects: 1256
G00_PRs:
  '16':
    state: Open/Ready
    head_ref: agent/MYOS2-LEAD-002
    head_short12: 09e2f34ac907
    base_ref: master
    base_metadata_short12: de3bb1df906a
    body_utf16_length: 65532
    body_fingerprint: 3c8e3dd980873053
    pages:
      issue-comments:
      - 19
      - 0
      inline-comments:
      - 0
      reviews:
      - 1
      - 0
    counts:
      issue-comments: 19
      inline-comments: 0
      reviews: 1
    fourfield_fingerprint: 6deb448c2cd72764
  '17':
    state: Open/Draft
    head_ref: claude/dazzling-cori-q0dnyt
    head_short12: f604678d9ef1
    base_ref: master
    base_metadata_short12: de3bb1df906a
    body_utf16_length: 65507
    body_fingerprint: e242a2cbaab799f2
    pages:
      issue-comments:
      - 100
      - 100
      - 100
      - 65
      - 0
      inline-comments:
      - 0
      reviews:
      - 30
      - 0
    counts:
      issue-comments: 365
      inline-comments: 0
      reviews: 30
    fourfield_fingerprint: b8009cfd0cd26919
branch_canary_quotes:
  flags:
    time:
      line: 41
      blob_short12: 6019436417ad
      line_with_LF: "\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\\n"
      line_sha256_short12: cbbe2a0a6613
      own_hits: 1
      historical_opposite_hits: 0
    historical_master:
      line: 40
      blob_short12: 69f129d529fe
      line_with_LF: "\t-m64 -mcmodel=large -fPIE \\\n"
      line_sha256_short12: c507a180ec1d
      own_hits: 1
      historical_opposite_hits: 0
    direct_master:
      line: 41
      blob_short12: 6019436417ad
      line_with_LF: "\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\\n"
      line_sha256_short12: cbbe2a0a6613
      own_hits: 1
      historical_opposite_hits: 0
  panic:
    time:
      line: 79
      blob_short12: 2e9d5b195559
      line_with_LF: "\tthis_cpu = smp_processor_id();\n"
      line_sha256_short12: fbc05cdd7f27
      own_hits: 1
      historical_opposite_hits: 0
    historical_master:
      line: 79
      blob_short12: a66882bf491d
      line_with_LF: "\tthis_cpu = raw_smp_processor_id();\n"
      line_sha256_short12: 274d8814828a
      own_hits: 1
      historical_opposite_hits: 0
    direct_master:
      line: 79
      blob_short12: 2e9d5b195559
      line_with_LF: "\tthis_cpu = smp_processor_id();\n"
      line_sha256_short12: fbc05cdd7f27
      own_hits: 1
      historical_opposite_hits: 0
master_merge_tree:
  tree_short12: 6573fbc8756d
  parents_short12:
  - e8e60cd19540
  - a039d9803ade
  agent_workspace_non_tree: 149
  other_non_tree: 1107
self_check:
  verified_claims: 12
  quotes_reconfirmed: 12
  downgraded_to_inferred: 0
P1_count_by_file:
  MANIFEST.md: 0
  kernel-pci-class-dispatch.md: 0
  facts-and-boundaries.yaml: 0
  kernel-pci-class-dispatch-paths.dot: 0
  deferred-findings.yaml: 0
  evidence.md: 0
P6_by_file:
  MANIFEST.md: 0
  kernel-pci-class-dispatch.md: 0
  facts-and-boundaries.yaml: 0
  kernel-pci-class-dispatch-paths.dot: 0
  deferred-findings.yaml: 0
  evidence.md: 12
readable_P9:
  '1': PASS
  '2': PASS
  '3': PASS
  '4': PASS
  '5': PASS
  '6': PASS 零外部标签或内部检索句柄
  '7': 历史排他通过。实时文本排他条件失效，改用完整 ref 和 commit 独立识别。
  '8': PASS
  '9': N/A 纯静态资料
  '10': N/A 本批无改动块或补丁
  '11': PASS
  '12': N/A 六份常规文件
  '13': PASS
runtime:
  preprocessing: NOT_RUN
  project_programs: NOT_RUN
  project_scripts: NOT_RUN
  compilation: NOT_RUN
  link: NOT_RUN
  Graphviz: NOT_RUN
  device_io: NOT_RUN
  virtual_machine: NOT_RUN
  bare_metal: NOT_RUN
  project_runtime: NOT_RUN
  full_local_P9: NOT_RUN
symbols_referenced: []
D00_at_reception_and_handback:
- R181-01
- R181-02
author_closures: []
author_end_at_candidate: FROZEN_HANDOFF_TO_PUBLISHER
author_actual_G04: PENDING_POST_PUBLICATION
graph_counts:
  nodes: 38
  edges: 53
  field_differences: 0
requested_result_directory: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/
files:
  MANIFEST.md:
    blob: 由外置作者交回记录绑定
  kernel-pci-class-dispatch.md:
    blob_short12: 8b2940326458
    bytes: 22346
    LF: 461
    length_lines: 461
  facts-and-boundaries.yaml:
    blob_short12: ad291d2c0da0
    bytes: 76332
    LF: 3022
    length_lines: 3022
  kernel-pci-class-dispatch-paths.dot:
    blob_short12: c9097f8cd628
    bytes: 16987
    LF: 268
    length_lines: 268
  deferred-findings.yaml:
    blob_short12: e4507e5d6c53
    bytes: 33042
    LF: 821
    length_lines: 821
  evidence.md:
    blob_short12: 4196496c75bc
    bytes: 30756
    LF: 648
    length_lines: 648
---

# 第 182 批交付清单

八组给定配置字的两路复算相合。P02 到达 NVMe 入口一次，P04 以独立 S 读取到达 XHCI 入口一次。P05、P06 的同值项按原表次序各写名两次；P08 在索引 97 的终止守卫退出查表。两份冻结图均有 38 节点、53 边，逐字段相合。固定源码的十二窗 P6 为 12/12/0。[正式合同](https://github.com/08822407d/MyOS2/blob/09e2f34ac907/agent-workspace/lead/MYOS2-LEAD-002/252-kernel-pci-class-dispatch-contract.md#L278)

## 六件及取用方法

| 文件 | 内容 |
| --- | --- |
| MANIFEST.md | 本席接收、G00、固定规则、基线与交付核对 |
| kernel-pci-class-dispatch.md | 八例、类别读数区分、表序和 R181-02 的三个历史原头 |
| facts-and-boundaries.yaml | 两路模型、全表常量及次序、每例差量、R181-01 与结构化图 |
| kernel-pci-class-dispatch-paths.dot | 同一图的 DOT，止于字段写入和调用点 |
| deferred-findings.yaml | 两项待裁文档补正、八条历史文档判闭、十八条历史技术待证及两条新待证 |
| evidence.md | 十二窗、普通定位、八例算术、R181-01 及两个实际冻结图的独立取数 |

R181-01 在事实件和证据件采用同键同值的 C04 记录。首号距离独占上界的 16 只列在题给数学字段，源序与独立区间路均在数量为零处停止。R181-02 在主件直接列 H07 L4、H95 L6、H115C L4 与各自旧内容、181 主件消费位置。两项已补正，均为 OPEN / PENDING_INDEPENDENT_REVIEW。第 181 批的正式裁定、八条既有判闭和十八条原技术待证以原固定依据接续。[181 主线采纳及独审原件](https://github.com/08822407d/MyOS2/blob/09e2f34ac907/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DEVICE-NUMBER-FIELDS-181-review.md#L188) · [接续检查点](https://github.com/08822407d/MyOS2/blob/09e2f34ac907/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-12-device-number181-reviewed-pci-class182.md#L79)

## 接收与基线

作者 `MYOS2-LEAD-002-CODEX-EXEC-42`，派单可见 `gpt-6.2-sol / max`，实际后台认证为 `UNATTESTED`。本人从 X14 当前派单实际接收，上海时间 2026-12-12T14:11:59+08:00 首次 G00。亲取四个完整 refs 和 commit 身份、原两 PR 独立全分页、空目标目录和值班发表锁。正项唯一 207，负项零命中 99，本席唯一交付标记首次回读零命中。十六项项目规则（工作令至 §31 L610）、MA 1.1-r10.359 十五条全文与入口、Mne 局部接收和命名依据均由本人读完。 YAML 头可逐文件核验范围和摘要。发布由 MYOS2-A-X14 经办。正式发表后本人另取 G04。[作者接收和停笔流程](https://github.com/08822407d/MyOS2/blob/09e2f34ac907/agent-workspace/lead/MYOS2-LEAD-002/252-kernel-pci-class-dispatch-contract.md#L360)

| PR | 开放状态 | 顶评 / reviews / 行评 | 顶评分页至空 | reviews 分页至空 | 行评分页至空 | 正文 UTF-16 单元 |
| --- | --- | --- | --- | --- | --- | ---: |
| #16 | Open/Ready | 19/1/0 | 19 / 0 | 1 / 0 | 0 | 65532 |
| #17 | Open/Draft | 365/30/0 | 100 / 100 / 100 / 65 / 0 | 30 / 0 | 0 | 65507 |

旧 master 和固定 time 两个历史金丝雀各自整行命中 1、对向 0。实时 direct master 与 time 在选项行和 panic 行各同一个 Blob，各命中该 time 行一次。P9 第 7 项的实时文本排他条件失效，实时身份凭完整引用和完整 commit 验定。直接 master 树 `6573fbc8756d` 的父序是 `e8e60cd19540`、`a039d9803ade`。`agent-workspace/` 的 149 个非树项逐路径、模式、类型、对象等于第一父，其余 1107 项等于第二父。两 PR base 缓存各为 `de3bb1df906a`，分支身份取直接 ref。[当前 master 公约原句](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/agent-workspace/conventions.md#L6)

可读 P9 各项结果在清单头，完整本地 P9、预处理、项目程序与脚本、编译、链接、Graphviz、设备 I/O、虚拟机、实机和项目运行均为 NOT_RUN。固定旧件保持原始证据，由新的六文件承载本批成果。
