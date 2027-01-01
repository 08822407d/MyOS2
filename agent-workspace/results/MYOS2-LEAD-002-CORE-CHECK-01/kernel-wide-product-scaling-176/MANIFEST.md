---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-WIDE-PRODUCT-SCALING-176
record_type: wide_product_scaling_manifest
evidence_class: 真实接收、逐件读账、固定出处与静态自检
produced_by: gpt-6.2-sol
model_per_owner: gpt-6.2-sol / max
date: '2026-12-02'
date_timezone: Asia/Shanghai
base_snapshot: time（分支名）
phase: 2
source_pin_short12: a039d9803ade
lead_release_short12: a2dbc69c5058
exec_parent_short12: 3221fd6694e9
direct_master_short12: e8e60cd19540
authored_by: MYOS2-LEAD-002-CODEX-EXEC-36
author_instance_id: 01a235e6-b118-7e41-bbda-3a254d9d0298
author_agent_path: /root/author_176
client_selected_effort: max
publisher_designated: MYOS2-A-X14
actual_backend_model: UNATTESTED
actual_reasoning_effort: UNATTESTED
backend_attestation: UNATTESTED
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/246-kernel-wide-product-scaling-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-RTC-CALENDAR-FIELDS-175-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-02-calendar175-reviewed-wide-product176.md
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
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/kernel-rtc-calendar-fields.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/kernel-rtc-calendar-fields-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/evidence.md
- mykernel/drivers/rtc/lib.c
- agent-workspace/lead/MYOS2-LEAD-002/147-user-timekeeping-readout-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/149-user-sched-clock-boot-offset-contract.md
input_identities:
- path: agent-workspace/lead/MYOS2-LEAD-002/246-kernel-wide-product-scaling-contract.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: a2dbc69c5058
  blob_short12: b826b0f04ff8
  read_lines:
  - - 1
    - 275
- path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-RTC-CALENDAR-FIELDS-175-review.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: a2dbc69c5058
  blob_short12: a4b8ad10abdf
  read_lines:
  - - 74
    - 94
  - - 251
    - 274
  - - 280
    - 306
  - - 336
    - 354
- path: agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-02-calendar175-reviewed-wide-product176.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: a2dbc69c5058
  blob_short12: 1ab1d30a3daf
  read_lines:
  - - 1
    - 118
- path: agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: a2dbc69c5058
  blob_short12: ddc6117ded77
  read_lines:
  - - 1
    - 610
  sha256_short12: 199d80aca4e3
  bytes: 90690
- path: agent-workspace/README.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: a2dbc69c5058
  blob_short12: 1deef3891013
  read_lines:
  - - 1
    - 52
  sha256_short12: 3eacc59b473a
  bytes: 4893
- path: agent-workspace/conventions.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: a2dbc69c5058
  blob_short12: ca21465d1319
  read_lines:
  - - 1
    - 63
  sha256_short12: 78cf52c177ed
  bytes: 6041
- path: agent-workspace/tasks/00-gpt-task-protocol-v2.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: a2dbc69c5058
  blob_short12: ebb0e304cf48
  read_lines:
  - - 1
    - 117
  sha256_short12: 3a38f239f4a8
  bytes: 10239
- path: agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: a2dbc69c5058
  blob_short12: 4d22d565ab9e
  read_lines:
  - - 1
    - 108
  sha256_short12: 87611ad53e68
  bytes: 9294
- path: agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: a2dbc69c5058
  blob_short12: a0156f00594d
  read_lines:
  - - 1
    - 41
  sha256_short12: 9fbdaf9a174b
  bytes: 3542
- path: agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: a2dbc69c5058
  blob_short12: 9a8b0d039cef
  read_lines:
  - - 1
    - 45
  sha256_short12: 3c4665950f27
  bytes: 3392
- path: agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: a2dbc69c5058
  blob_short12: 2dd70d822b3b
  read_lines:
  - - 1
    - 79
  sha256_short12: a60f26834a71
  bytes: 6281
- path: agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: a2dbc69c5058
  blob_short12: 3b92828411e5
  read_lines:
  - - 1
    - 68
  sha256_short12: 4170527390d2
  bytes: 6476
- path: agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: a2dbc69c5058
  blob_short12: ae8f04daa248
  read_lines:
  - - 1
    - 58
  sha256_short12: e2f8e1ad062d
  bytes: 4821
- path: agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: a2dbc69c5058
  blob_short12: c84b0e04c524
  read_lines:
  - - 1
    - 65
  sha256_short12: 256e51a561a5
  bytes: 5479
- path: agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: a2dbc69c5058
  blob_short12: a66d24912f6f
  read_lines:
  - - 1
    - 68
  sha256_short12: 94610f2cbccc
  bytes: 7060
- path: agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: a2dbc69c5058
  blob_short12: 9ad1f8667620
  read_lines:
  - - 1
    - 140
  sha256_short12: b48ecd092860
  bytes: 15159
- path: agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: a2dbc69c5058
  blob_short12: 5f2b12f75534
  read_lines:
  - - 1
    - 59
  sha256_short12: 078c013e797e
  bytes: 4714
- path: agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: a2dbc69c5058
  blob_short12: 56dddd4d796d
  read_lines:
  - - 1
    - 67
  sha256_short12: 15df133f06ce
  bytes: 10466
- path: agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: a2dbc69c5058
  blob_short12: 968a986742bb
  read_lines:
  - - 1
    - 122
  sha256_short12: 5663f6a293fe
  bytes: 14981
- path: mykernel/scripts/options_flags.cmake
  branch: time
  commit_short12: a039d9803ade
  blob_short12: 6019436417ad
  read_lines:
  - - 38
    - 51
- path: mykernel/scripts/options_flags.cmake
  branch: master
  commit_short12: e8e60cd19540
  blob_short12: 69f129d529fe
  read_lines:
  - - 40
    - 40
- path: mykernel/debug/panic.c
  branch: time
  commit_short12: a039d9803ade
  blob_short12: 2e9d5b195559
  read_lines:
  - - 79
    - 79
- path: mykernel/debug/panic.c
  branch: master
  commit_short12: e8e60cd19540
  blob_short12: a66882bf491d
  read_lines:
  - - 79
    - 79
- path: agent-workspace/conventions.md
  branch: master
  commit_short12: e8e60cd19540
  blob_short12: ca21465d1319
  read_lines:
  - - 6
    - 6
- path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/MANIFEST.md
  branch: claude/dazzling-cori-q0dnyt
  commit_short12: 3221fd6694e9
  blob_short12: eb33f48db5d2
  read_lines:
  - - 1
    - 25
  - - 319
    - 438
- path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/kernel-rtc-calendar-fields.md
  branch: claude/dazzling-cori-q0dnyt
  commit_short12: 3221fd6694e9
  blob_short12: 5e0f29fcbda5
  read_lines:
  - - 204
    - 240
- path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/facts-and-boundaries.yaml
  branch: claude/dazzling-cori-q0dnyt
  commit_short12: 3221fd6694e9
  blob_short12: fd7e9221dc2d
  read_lines:
  - - 493
    - 514
  - - 533
    - 554
  - - 613
    - 634
  - - 733
    - 754
  - - 774
    - 799
  - - 800
    - 825
  - - 852
    - 877
  - - 904
    - 929
  - - 1517
    - 1532
  - - 1567
    - 1602
  - - 1621
    - 1629
- path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/kernel-rtc-calendar-fields-paths.dot
  branch: claude/dazzling-cori-q0dnyt
  commit_short12: 3221fd6694e9
  blob_short12: 7cf9387634c3
  read_lines:
  - - 208
    - 209
  - - 214
    - 217
  - - 220
    - 220
- path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/deferred-findings.yaml
  branch: claude/dazzling-cori-q0dnyt
  commit_short12: 3221fd6694e9
  blob_short12: a66a6c581707
  read_lines:
  - - 218
    - 250
  - - 507
    - 562
- path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/evidence.md
  branch: claude/dazzling-cori-q0dnyt
  commit_short12: 3221fd6694e9
  blob_short12: 795418c125bc
  read_lines:
  - - 232
    - 256
  - - 323
    - 397
  - - 433
    - 459
- path: mykernel/drivers/rtc/lib.c
  branch: time
  commit_short12: a039d9803ade
  blob_short12: 7403f071caae
  read_lines:
  - - 55
    - 144
- path: agent-workspace/lead/MYOS2-LEAD-002/147-user-timekeeping-readout-contract.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: a2dbc69c5058
  blob_short12: 48e225935302
  read_lines:
  - - 145
    - 151
- path: agent-workspace/lead/MYOS2-LEAD-002/149-user-sched-clock-boot-offset-contract.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: a2dbc69c5058
  blob_short12: 08a37b9700c8
  read_lines:
  - - 86
    - 92
status: final
open_questions:
- R175-01、R175-02 待本批独审。
- 实际构建选路、联合体布局、工具链产物及题外输入待证。
read_channel: 隔离副本的固定 Git 对象。首次 G00 及发表资料取 Git/GitHub CLI 的只读原页。
startup_selfcheck_quote: 2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。
branch_canary_quotes:
  options_flags: "\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\"
  panic: "\tthis_cpu = smp_processor_id();"
branch_canary_comparison:
- path: mykernel/scripts/options_flags.cmake
  symbol: CMAKE_C_FLAGS
  branch: time
  commit_short12: a039d9803ade
  blob_short12: 6019436417ad
  physical_lines:
  - 41
  - 41
  quote_with_lf: "\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\\n"
  tab_bytes: 1
  lf_bytes: 1
  sha256_short12: cbbe2a0a6613
  own_full_line_hits: 1
  other_full_line_hits: 0
- path: mykernel/scripts/options_flags.cmake
  symbol: CMAKE_C_FLAGS
  branch: master
  commit_short12: e8e60cd19540
  blob_short12: 69f129d529fe
  physical_lines:
  - 40
  - 40
  quote_with_lf: "\t-m64 -mcmodel=large -fPIE \\\n"
  tab_bytes: 1
  lf_bytes: 1
  sha256_short12: c507a180ec1d
  own_full_line_hits: 1
  other_full_line_hits: 0
- path: mykernel/debug/panic.c
  symbol: panic
  branch: time
  commit_short12: a039d9803ade
  blob_short12: 2e9d5b195559
  physical_lines:
  - 79
  - 79
  quote_with_lf: "\tthis_cpu = smp_processor_id();\n"
  tab_bytes: 1
  lf_bytes: 1
  sha256_short12: fbc05cdd7f27
  own_full_line_hits: 1
  other_full_line_hits: 0
- path: mykernel/debug/panic.c
  symbol: panic
  branch: master
  commit_short12: e8e60cd19540
  blob_short12: a66882bf491d
  physical_lines:
  - 79
  - 79
  quote_with_lf: "\tthis_cpu = raw_smp_processor_id();\n"
  tab_bytes: 1
  lf_bytes: 1
  sha256_short12: 274d8814828a
  own_full_line_hits: 1
  other_full_line_hits: 0
self_check:
  verified_claims: 13
  quotes_reconfirmed: 13
  downgraded_to_inferred: 0
p1_hex40_hits_by_file:
  MANIFEST.md: 0
  kernel-wide-product-scaling.md: 0
  facts-and-boundaries.yaml: 0
  kernel-wide-product-scaling-paths.dot: 0
  deferred-findings.yaml: 0
  evidence.md: 0
reception:
  report_kind: MYOS2_TASK_LOCAL_HANDOFF_RECEPTION
  task_received: true
  contract: agent-workspace/lead/MYOS2-LEAD-002/246-kernel-wide-product-scaling-contract.md
  contract_release_status: RELEASED_AND_READ_BACK
  release_comment: https://github.com/08822407d/MyOS2/pull/17#issuecomment-7339683645
  receiving_task_id: 01a235e6-b118-7e41-bbda-3a254d9d0298
  receiving_role: MYOS2-LEAD-002-CODEX-EXEC-36
  dispatch_registry_observed_at: '2026-12-02T16:37:20.801+08:00'
  dispatch_original_sha256_short12: fdfed8c4cf4f
  parent_task_id: 01a22f30-ddbe-7641-aeca-413102bb53f7
  parent_display_name: MYOS2-A-X14
  task_local_display_name: MYOS2-A-X14-exec36 宽乘积缩放分析
  naming_scope: 按 Mne 登记 §7 的父名派生法，主线仍为 X14；仅在本工单记录。
  receiving_model_tier_declared: next_tier_default
  receiving_model_tier_actual: next_tier
  re_tier_on_arrival: adequate
  current_task_preserved: true
  execution_source: agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
  evidence_paths_missing_or_unchecked: []
  safe_next_action: 将六件冻结交 X14 并由本实例在发表后实取 G04。
receiver_guidance_load:
  project_guidance: required
  ma_common_guidance: required
  ma_common_version: 1.1-r10.359
  mnemosyne_guidance: 'no'
  mnemosyne_receive: task_local_only
  mnemosyne_naming: required
  refresh_completed: true
  adoption_basis: 工作令第26、29与31条及真实派单。Mne 仅借用接收与命名。
G00:
  status: PASS
  initial_capture: '2026-12-02T16:39:46+08:00'
  raw_entry: snapshots/window-174-178/round-176/author-g00/verified.json
  entry_sha256_short12: 394838be6e87
  refs:
    lead: a2dbc69c5058
    exec: 3221fd6694e9
    time: a039d9803ade
    master: e8e60cd19540
  open_prs:
    '16': Open/Ready
    '17': Open/Draft
  full_pages:
    '16':
      issue-comments:
      - 13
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
      - 53
      - 0
      inline-comments:
      - 0
      reviews:
      - 30
      - 0
  body_signatures:
    '16':
    - 65532
    - 3c8e3dd980873053
    '17':
    - 65507
    - e242a2cbaab799f2
  pr17_expected_positive_unique: 161
  pr17_expected_negative_absent: 70
  all_prior_discussion_equal: true
  result_directory_empty: true
  old_exec_nontree_entries: 2380
  publisher_lock_free: true
  author_marker_occurrences: 0
  author_marker: MYOS2-LEAD-002-CODEX-EXEC-36 / CORE-KERNEL-WIDE-PRODUCT-SCALING-176 / FORMAL_DELIVERY
  single_publisher: MYOS2-A-X14
writer:
  candidate_state: FROZEN_AT_HANDOFF
  publication: PENDING_AT_FREEZE
  actual_G04: PENDING_POST_PUBLICATION
  mainline_acceptance: PENDING
  write_retry_log: not_needed
  recipient: MYOS2-A-X14
full_local_P9: NOT_RUN
runtime: NOT_RUN
---

# 第 176 批交付清单

本批按固定源码重建宽乘积右移、符号恢复与两步除法，共 11 个普通整数例。R175-01 的两支闰年谓词和 R175-02 的年份布尔加数已提交定点补正，两项等候独审裁定。 [第 176 批实际发令](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7339683645)

| 文件 | 内容 | 正式窗 | P1 长串 |
| --- | --- | --- | --- |
| `MANIFEST.md` | 实际接收、逐份读账、首次 G00、自检及边界 | 0 | 0 |
| `kernel-wide-product-scaling.md` | 两处勘误及三专题 11 例 | 0 | 0 |
| `facts-and-boundaries.yaml` | 主数表、共享迹、题设、两份图之一及定位 | 0 | 0 |
| `kernel-wide-product-scaling-paths.dot` | 带来源头、旧边和三专题的 DOT 图 | 0 | 0 |
| `deferred-findings.yaml` | 提交独审的两项及继承、新增待证项 | 0 | 0 |
| `evidence.md` | 逐窗原文、两个图的独取检查和算术复核 | 13 | 0 |

先读[正文](kernel-wide-product-scaling.md)重算样例，再按[证据件](evidence.md)取 13 个固定窗口和两份图的独取结果。[待证件](deferred-findings.yaml)保留旧 ID、原处和后续重启条件。逐件的 `input_identities` 给出实际分支、短提交、短 Blob 和所用物理行。文件总字节和六枚 Blob 同冻结版一并记在本地作者交接收据。

## 本席接到的任务及适用规范

本席为 `MYOS2-LEAD-002-CODEX-EXEC-36`，实例 `01a235e6-b118-7e41-bbda-3a254d9d0298`，登记 `/root/author_176`。客户端所见型号与档位为 `gpt-6.2-sol / max`。后台值 `UNATTESTED`。派单依第 31 条分配 X14 为唯一发表人，实际发令的 lead 为 `a2dbc69c5058`。本人采用父名派生的本地导航名「MYOS2-A-X14-exec36 宽乘积缩放分析」，canonical 和席位以真实派单为准。

以下十六份现行项目规范由本人从 `lead@a2dbc69c5058` 取固定对象实读到末行。工作令原索引止于 L574，本次从开头读到 L610，覆盖新增第 30、31 条。MA 及 Mne 接收和命名的读取如下。

| 仓库内路径 | 物理行 | Blob 短12 | SHA-256 短12 |
| --- | --- | --- | --- |
| `agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md` | L1–610 | `ddc6117ded77` | `199d80aca4e3` |
| `agent-workspace/README.md` | L1–52 | `1deef3891013` | `3eacc59b473a` |
| `agent-workspace/conventions.md` | L1–63 | `ca21465d1319` | `78cf52c177ed` |
| `agent-workspace/tasks/00-gpt-task-protocol-v2.md` | L1–117 | `ebb0e304cf48` | `3a38f239f4a8` |
| `agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md` | L1–108 | `4d22d565ab9e` | `87611ad53e68` |
| `agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md` | L1–41 | `a0156f00594d` | `9fbdaf9a174b` |
| `agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md` | L1–45 | `9a8b0d039cef` | `3c4665950f27` |
| `agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md` | L1–79 | `2dd70d822b3b` | `a60f26834a71` |
| `agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md` | L1–68 | `3b92828411e5` | `4170527390d2` |
| `agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md` | L1–58 | `ae8f04daa248` | `e2f8e1ad062d` |
| `agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md` | L1–65 | `c84b0e04c524` | `256e51a561a5` |
| `agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md` | L1–68 | `a66d24912f6f` | `94610f2cbccc` |
| `agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md` | L1–140 | `9ad1f8667620` | `b48ecd092860` |
| `agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md` | L1–59 | `5f2b12f75534` | `078c013e797e` |
| `agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md` | L1–67 | `56dddd4d796d` | `15df133f06ce` |
| `agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md` | L1–122 | `968a986742bb` | `5663f6a293fe` |

| 上游仓及固定路径或包成员 | 短提交／短 Blob | 本人读段 | 原件 SHA-256 短12 |
| --- | --- | --- | --- |
| `Meta-Agent/reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/06-independent-design/49-common-guidance-1.1-r10.359-release.md` | `016ab9422da4`／`5118bd5f0696` | L1–17 | `747381e11a89` |
| `Meta-Agent/reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/04-pack.md` | `590e4eb16508`／`adf45318ba17` | L1–35 | `d93ef66c34dc` |
| `Meta-Agent/reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/05-distribution.md` | `590e4eb16508`／`a2ba14792c3d` | L1–33 | `2895ff5b585b` |
| `Meta-Agent/current/behavior-guidance-entry.md` | `b234c6c91a2e`／`881fd8c1076e` | L1–49 | `b6f90a7ded46` |
| `Meta-Agent/agent-guidance/model-registry.md` | `b234c6c91a2e`／`0924de22a54d` | L1–94 | `d028276fd654` |
| `Mnemosyne/README.md` | `273f02080353`／`03e50b9c9723` | L1–44 | `6470d9888f7e` |
| `Mnemosyne/commands/receive-mnemosyne-handoff.md` | `273f02080353`／`4db4a5ceaaff` | L1–86 | `27c9c8ae49f3` |
| `Mnemosyne/current/human-approved-spec.md` | `273f02080353`／`058bdbbe3ccb` | L186–205 | `6565dda20b88` |
| `Mnemosyne/notes/registries/project-research-display-name-registry-v0.1.md` | `273f02080353`／`725d789916fb` | L445–595 | `44623fc0b5cd` |
| `Meta-Agent/reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/07-review-kit.tar.gz!README.md` | `590e4eb16508`／`674f0eddb672` | L1–19 | `2022395d8ee4` |
| `Meta-Agent/reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/07-review-kit.tar.gz!archive/agent-guidance/norm-candidates/README.md` | `590e4eb16508`／`bf1aa1bcdd26` | L1–94 | `8a04c2610fe0` |
| `Meta-Agent/reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/07-review-kit.tar.gz!FULL-RULES.md` | `590e4eb16508`／`f418cf329390` | L1–572 | `c875594cc212` |

共用版 1.1-r10.359 的合本 L1–572 共 103,946 B，SHA-256 短12 `c875594cc212`。本人逐字节对照归档原成员 01–14、16，它们合计 103,696 B。归档短摘要 `080cfc388d09`。本地原件索引 `snapshots/guidance/reading-ranges.json` 与 `snapshots/guidance/verification.json` 的 SHA-256 短12 依次为 `a2489297cf4c`、`19cb715bf67f`。Mnemosyne 的批准规范与命名登记按表中段落读取，局部接收沿用 MyOS2 工作令。Meta-Agent 的采用及模型登记用于核此次适用规则与可见角色配置。

| 原归档成员 | 合本行 | B | SHA-256 短12 |
| --- | --- | --- | --- |
| `archive/agent-guidance/rules/01.md` | L5–43 | 8473 | `77836a1ee9bf` |
| `archive/agent-guidance/rules/02.md` | L45–70 | 2056 | `3136277560dc` |
| `archive/agent-guidance/rules/03.md` | L72–97 | 2637 | `bd296c818400` |
| `archive/agent-guidance/rules/04.md` | L99–122 | 2218 | `f235c5996cea` |
| `archive/agent-guidance/rules/05.md` | L124–155 | 3539 | `e7b6e7eb5726` |
| `archive/agent-guidance/rules/06.md` | L157–187 | 4637 | `1c031c146af7` |
| `archive/agent-guidance/rules/07.md` | L189–265 | 18609 | `8997980080a8` |
| `archive/agent-guidance/rules/08.md` | L267–307 | 8980 | `a2ba9bc6fdbf` |
| `archive/agent-guidance/rules/09.md` | L309–343 | 5440 | `df0ba35c0603` |
| `archive/agent-guidance/rules/10.md` | L345–371 | 3695 | `2ac0575a0067` |
| `archive/agent-guidance/rules/11.md` | L373–403 | 5152 | `4dd3f5667223` |
| `archive/agent-guidance/rules/12.md` | L405–454 | 15164 | `9ebcc4bc6729` |
| `archive/agent-guidance/rules/13.md` | L456–496 | 8020 | `096fac5f27b6` |
| `archive/agent-guidance/rules/14.md` | L498–530 | 6877 | `8c57a52f6a89` |
| `archive/agent-guidance/rules/16.md` | L532–572 | 8199 | `abab7948b685` |

## 首次 G00 与 175 固定交接

本人首次 G00 在 `2026-12-02T16:39:46+08:00` 冻结，两 PR 的正文及顶评、review、行评分别逐页到空，#16 为 Open/Ready，#17 为 Open/Draft。#16 顶评 13，reviews 1，行评 0。#17 顶评 353，reviews 30，行评 0。预期交付标记零命中，新目录为空，发表锁空闲，四个固定 ref 与发布基线一致。直接 master 公约启动原句及两路分支金丝雀见来源头和证据件。

175 两项退回的采纳从同一 lead 的 175 主审及检查点定位。作者回读 exec 的六个固定旧 Blob，分别同 175 留存的固定提交 Contents、活动分支 Contents 及 Git Blob API 解码字节相合。旧证据的 P6 保持 16/16/0，新件 P6 为 13/13/0。历史批次 103 的加偏置缩放、105 的 32 位倍率缩放提供题域定位。

| 175 原文件 | 短 Blob | SHA-256 短12 | B | 固定／活动／Blob 原页 |
| --- | --- | --- | --- | --- |
| `MANIFEST.md` | `eb33f48db5d2` | `2b0dd692437e` | 25475 | 同字节／同字节／同字节 |
| `kernel-rtc-calendar-fields.md` | `5e0f29fcbda5` | `7fceb988f456` | 14385 | 同字节／同字节／同字节 |
| `facts-and-boundaries.yaml` | `fd7e9221dc2d` | `d079d27e33e1` | 75197 | 同字节／同字节／同字节 |
| `kernel-rtc-calendar-fields-paths.dot` | `7cf9387634c3` | `9f7abb59d2d8` | 23015 | 同字节／同字节／同字节 |
| `deferred-findings.yaml` | `a66a6c581707` | `5ecce74e398f` | 19412 | 同字节／同字节／同字节 |
| `evidence.md` | `795418c125bc` | `b8619ed2b190` | 25792 | 同字节／同字节／同字节 |

## 范围与交接点

A 的宽类型与分字结果、B 的有符号数学值和返回 u64 编码、C 的两级商余与最终恒等式均已按给定模型重算。R174-01 的闭合沿 175 采纳。本席交付状态停在冻结稿，实际 G04 在发表后由本席回读取证，独立技术裁定由后续独审给出。

项目程序、项目脚本、预处理、编译、链接、Graphviz、QEMU、实机及真实 I/O 登记 `NOT_RUN`。本批只作固定资料读取、纯算术与文本核对。完整本地 P9 为 `NOT_RUN`。
