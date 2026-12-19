---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-RTC-CALENDAR-FIELDS-175
record_type: rtc_calendar_fields_manifest
evidence_class: 实际接收、静态模型、逐件回源与交接状态
produced_by: gpt-6.2-sol
model_per_owner: gpt-6.2-sol / max
date: '2026-12-02'
date_timezone: Asia/Shanghai
base_snapshot: time（分支名）
phase: 2
source_pin_short12: a039d9803ade
lead_release_short12: 1f892c961e2c
exec_parent_short12: b1399c949365
direct_master_short12: e8e60cd19540
authored_by: MYOS2-LEAD-002-CODEX-EXEC-35
author_instance_id: 01a235ba-0fb1-7d93-a5eb-d3a5dfae9a76
author_agent_path: /root/author_175
publisher_designated: MYOS2-A-X14
client_selected_effort: max
actual_backend_model: UNATTESTED
actual_reasoning_effort: UNATTESTED
backend_attestation: UNATTESTED
read_channel: 隔离副本的固定本地 Git 对象。本人采集的 Git/GitHub CLI 只读 API 原页及 174 留存 API 原件
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/245-kernel-rtc-calendar-fields-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-endian-arith-arrays-173/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-endian-arith-arrays-173/kernel-endian-arith-arrays-paths.dot
- agent-workspace/README.md
- agent-workspace/conventions.md
- agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
- agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md
- agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md
- agent-workspace/lead/MYOS2-LEAD-002/148-user-rtc-wall-clock-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md
- agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md
- agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md
- agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md
- agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md
- agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md
- agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md
- agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md
- agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md
- agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-02-bcd174-reviewed-calendar175.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PACKED-BCD-174-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-USER-SHELL-DATETIME-FORMAT-129-review.md
- agent-workspace/tasks/00-gpt-task-protocol-v2.md
- mykernel/debug/panic.c
- mykernel/drivers/rtc/lib.c
- mykernel/include/linux/kernel/asm-generic/int-ll64.h
- mykernel/include/linux/kernel/bcd.h
- mykernel/include/linux/kernel/kernel.h
- mykernel/include/linux/kernel/math64.h
- mykernel/include/linux/kernel/rtc.h
- mykernel/include/linux/kernel/time_type_declaration.h
- mykernel/include/linux/kernel/types.h
- mykernel/include/uapi/asm-generic/int-ll64.h
- mykernel/include/uapi/linux/rtc.h
- mykernel/lib/bcd.c
- mykernel/scripts/options_flags.cmake
- mykernel/time/time_type_declaration.h
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/facts-and-boundaries.yaml
- agent-workspace/lead/MYOS2-LEAD-002/244-kernel-packed-bcd-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-USER-RTC-WALL-CLOCK-104-review.md
input_identities:
- path: agent-workspace/lead/MYOS2-LEAD-002/245-kernel-rtc-calendar-fields-contract.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: 1f892c961e2c
  blob_short12: 84a88ebb67ff
  source_eof_lines: 255
- path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-endian-arith-arrays-173/facts-and-boundaries.yaml
  branch: claude/dazzling-cori-q0dnyt
  commit_short12: 1cd9d0d67812
  blob_short12: 67436182e088
  source_eof_lines: 6482
- path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-endian-arith-arrays-173/kernel-endian-arith-arrays-paths.dot
  branch: claude/dazzling-cori-q0dnyt
  commit_short12: 1cd9d0d67812
  blob_short12: eccc04d24dc0
  source_eof_lines: 398
- path: agent-workspace/README.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: 1f892c961e2c
  blob_short12: 1deef3891013
  source_eof_lines: 52
- path: agent-workspace/conventions.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: 1f892c961e2c
  blob_short12: ca21465d1319
  source_eof_lines: 63
- path: agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: 1f892c961e2c
  blob_short12: ddc6117ded77
  source_eof_lines: 610
- path: agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: 1f892c961e2c
  blob_short12: ae8f04daa248
  source_eof_lines: 58
- path: agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: 1f892c961e2c
  blob_short12: c84b0e04c524
  source_eof_lines: 65
- path: agent-workspace/lead/MYOS2-LEAD-002/148-user-rtc-wall-clock-contract.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: 1f892c961e2c
  blob_short12: 6c46cca7c91f
  source_eof_lines: 150
- path: agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: 1f892c961e2c
  blob_short12: 4d22d565ab9e
  source_eof_lines: 108
- path: agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: 1f892c961e2c
  blob_short12: a66d24912f6f
  source_eof_lines: 68
- path: agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: 1f892c961e2c
  blob_short12: 9ad1f8667620
  source_eof_lines: 140
- path: agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: 1f892c961e2c
  blob_short12: 5f2b12f75534
  source_eof_lines: 59
- path: agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: 1f892c961e2c
  blob_short12: 56dddd4d796d
  source_eof_lines: 67
- path: agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: 1f892c961e2c
  blob_short12: 968a986742bb
  source_eof_lines: 122
- path: agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: 1f892c961e2c
  blob_short12: a0156f00594d
  source_eof_lines: 41
- path: agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: 1f892c961e2c
  blob_short12: 9a8b0d039cef
  source_eof_lines: 45
- path: agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: 1f892c961e2c
  blob_short12: 2dd70d822b3b
  source_eof_lines: 79
- path: agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: 1f892c961e2c
  blob_short12: 3b92828411e5
  source_eof_lines: 68
- path: agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-02-bcd174-reviewed-calendar175.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: 1f892c961e2c
  blob_short12: 625b0e730039
  source_eof_lines: 112
- path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PACKED-BCD-174-review.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: 1f892c961e2c
  blob_short12: 0adca1c82aec
  source_eof_lines: 413
- path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-USER-SHELL-DATETIME-FORMAT-129-review.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: 1f892c961e2c
  blob_short12: 0efb1b0ae64b
  source_eof_lines: 74
- path: agent-workspace/tasks/00-gpt-task-protocol-v2.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: 1f892c961e2c
  blob_short12: ebb0e304cf48
  source_eof_lines: 117
- path: mykernel/debug/panic.c
  branch: time
  commit_short12: a039d9803ade
  blob_short12: 2e9d5b195559
  source_eof_lines: 214
- path: mykernel/drivers/rtc/lib.c
  branch: time
  commit_short12: a039d9803ade
  blob_short12: 7403f071caae
  source_eof_lines: 200
- path: mykernel/include/linux/kernel/asm-generic/int-ll64.h
  branch: time
  commit_short12: a039d9803ade
  blob_short12: 101d49bbd30f
  source_eof_lines: 42
- path: mykernel/include/linux/kernel/bcd.h
  branch: time
  commit_short12: a039d9803ade
  blob_short12: bd6628b4b74c
  source_eof_lines: 26
- path: mykernel/include/linux/kernel/kernel.h
  branch: time
  commit_short12: a039d9803ade
  blob_short12: 427f61c87a95
  source_eof_lines: 510
- path: mykernel/include/linux/kernel/math64.h
  branch: time
  commit_short12: a039d9803ade
  blob_short12: 597ff38492e5
  source_eof_lines: 319
- path: mykernel/include/linux/kernel/rtc.h
  branch: time
  commit_short12: a039d9803ade
  blob_short12: 3a509442e3e7
  source_eof_lines: 264
- path: mykernel/include/linux/kernel/time_type_declaration.h
  branch: time
  commit_short12: a039d9803ade
  blob_short12: d00774717c6c
  source_eof_lines: 1
- path: mykernel/include/linux/kernel/types.h
  branch: time
  commit_short12: a039d9803ade
  blob_short12: ef531baa8317
  source_eof_lines: 241
- path: mykernel/include/uapi/asm-generic/int-ll64.h
  branch: time
  commit_short12: a039d9803ade
  blob_short12: 14802a5ae5f4
  source_eof_lines: 39
- path: mykernel/include/uapi/linux/rtc.h
  branch: time
  commit_short12: a039d9803ade
  blob_short12: 193dee902701
  source_eof_lines: 152
- path: mykernel/lib/bcd.c
  branch: time
  commit_short12: a039d9803ade
  blob_short12: 34d7c90a9361
  source_eof_lines: 11
- path: mykernel/scripts/options_flags.cmake
  branch: time
  commit_short12: a039d9803ade
  blob_short12: 6019436417ad
  source_eof_lines: 85
- path: mykernel/time/time_type_declaration.h
  branch: time
  commit_short12: a039d9803ade
  blob_short12: 6e3f96d148ec
  source_eof_lines: 41
- path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/MANIFEST.md
  branch: claude/dazzling-cori-q0dnyt
  commit_short12: b1399c949365
  blob_short12: 9b070f41adbf
  source_eof_lines: 271
- path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/deferred-findings.yaml
  branch: claude/dazzling-cori-q0dnyt
  commit_short12: b1399c949365
  blob_short12: c81b9a45724b
  source_eof_lines: 84
- path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/evidence.md
  branch: claude/dazzling-cori-q0dnyt
  commit_short12: b1399c949365
  blob_short12: f72e71770127
  source_eof_lines: 481
- path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/facts-and-boundaries.yaml
  branch: claude/dazzling-cori-q0dnyt
  commit_short12: b1399c949365
  blob_short12: f5d096a1b3f5
  source_eof_lines: 3084
- path: agent-workspace/lead/MYOS2-LEAD-002/244-kernel-packed-bcd-contract.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: cdd563294349
  blob_short12: 9b289dcf8025
  source_eof_lines: 70
- path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173-review.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: cdd563294349
  blob_short12: a4396779acd4
  source_eof_lines: 287
- path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-USER-RTC-WALL-CLOCK-104-review.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: cdd563294349
  blob_short12: f50c9a10ec95
  source_eof_lines: 155
- path: agent-workspace/conventions.md
  branch: master
  commit_short12: e8e60cd19540
  blob_short12: ca21465d1319
  source_eof_lines: 63
- path: mykernel/debug/panic.c
  branch: master
  commit_short12: e8e60cd19540
  blob_short12: a66882bf491d
  source_eof_lines: 214
- path: mykernel/scripts/options_flags.cmake
  branch: master
  commit_short12: e8e60cd19540
  blob_short12: 69f129d529fe
  source_eof_lines: 79
branch_canary_ref:
  O15: MyOS2:175:O15
  O16: MyOS2:175:O16
  O17: MyOS2:175:O17
  O18: MyOS2:175:O18
status: final
open_questions:
- R174-01 补录由 175 独审判定、X14 采纳。
- 实际 C 工具链对余数指针形参的诊断、接受状态和产物待证。
- 真实 RTC、时区、负秒和全域年代映射在此包模型之外。
full_local_P9: NOT_RUN
runtime: NOT_RUN
startup_selfcheck_quote: 2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。
startup_protocol_heading:
  path: agent-workspace/tasks/00-gpt-task-protocol-v2.md
  commit_short12: 1f892c961e2c
  line: 22
branch_canary_quotes:
  options_flags: "\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\"
  panic: "\tthis_cpu = smp_processor_id();"
branch_canary_comparison:
  refs:
  - MyOS2:175:O15
  - MyOS2:175:O16
  - MyOS2:175:O17
  - MyOS2:175:O18
  same_side_full_line_hits: 1
  opposite_side_full_line_hits: 0
  rule: 按原始整行含 LF 和制表符核同侧、对侧。
self_check:
  verified_claims: 16
  quotes_reconfirmed: 16
  downgraded_to_inferred: 0
p1_hex40_hits_by_file:
  MANIFEST.md: 0
  kernel-rtc-calendar-fields.md: 0
  facts-and-boundaries.yaml: 0
  kernel-rtc-calendar-fields-paths.dot: 0
  deferred-findings.yaml: 0
  evidence.md: 0
reception:
  report_kind: MYOS2_TASK_LOCAL_HANDOFF_RECEPTION
  task_received: true
  contract: agent-workspace/lead/MYOS2-LEAD-002/245-kernel-rtc-calendar-fields-contract.md
  release_comment: https://github.com/08822407d/MyOS2/pull/17#issuecomment-7338618258
  contract_release_status: RELEASED_AND_READ_BACK
  receiving_task_id: 01a235ba-0fb1-7d93-a5eb-d3a5dfae9a76
  receiving_role: MYOS2-LEAD-002-CODEX-EXEC-35
  receiving_model_tier_declared: next_tier_default
  receiving_model_tier_actual: next_tier
  client_model: gpt-6.2-sol
  client_effort: max
  actual_backend: UNATTESTED
  re_tier_on_arrival: adequate
  current_task_preserved: true
  task_local_display_name: MYOS2-A-X14-exec35 RTC 历法字段分析
  parent_display_name: MYOS2-A-X14
  sidebar_title_changed: false
receiver_guidance_load:
  project_guidance: required
  ma_common_guidance: required
  ma_common_version: 1.1-r10.359
  mnemosyne_guidance: 'no'
  mnemosyne_receive: task_local_only
  mnemosyne_naming: required
  refresh_completed: true
  source_of_authority: MyOS2 工作令及实际发表的 245 号合同、真实后台派单
G00:
  status: PASS
  initial_capture: '2026-12-02T15:50:12+08:00'
  raw_entry: snapshots/window-174-178/round-175/author-g00/verified.json
  entry_sha256_short12: aaef137b91ed
  refs:
    lead: 1f892c961e2c
    exec: b1399c949365
    time: a039d9803ade
    master: e8e60cd19540
  open_prs:
    '16': Open/Ready
    '17': Open/Draft
  full_pages:
    '16':
      issue-comments:
      - 12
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
      - 51
      - 0
      inline-comments:
      - 0
      reviews:
      - 30
      - 0
  body_fingerprints:
    '16': 3c8e3dd980873053
    '17': e242a2cbaab799f2
  pr17_expected_positive_unique: 153
  pr17_expected_negative_absent: 69
  result_directory_empty: true
  author_marker_occurrences: 0
  publisher_lock_free: true
  single_publisher: MYOS2-A-X14
  old_discussion_matches_baseline: true
writer:
  recipient: MYOS2-A-X14
  candidate_state: FROZEN_AT_HANDOFF
  publication: PENDING_AT_FREEZE
  actual_G04: PENDING_POST_PUBLICATION
  mainline_acceptance: PENDING
  write_retry_log: not_needed
  write_retry_scope: 作者本地封存前。远端发表记录由 X14 按实登记
---

# 第 175 批交付清单

十个正常正秒值的星期、时分秒、年月日和两种年内日均能按固定表达式与独立公历累计重建。R174-01 已交逐件补录，仍待独审和主线裁定。当前为作者候选冻结视图，发表后的实际 G04 由作者的实际回读收据登记。

## 文件与消费顺序

| 文件 | 用途 |
| --- | --- |
| `MANIFEST.md` | 本清单，含本人接收、实读、首检、来源与状态 |
| `kernel-rtc-calendar-fields.md` | 三专题结果、十例及六例中间量，先看范围和补录指针 |
| `facts-and-boundaries.yaml` | 数值主表、计算历差量、类型、证据定位与图记录 |
| `kernel-rtc-calendar-fields-paths.dot` | 图的同一节点和边，守卫及各定位可独立解析 |
| `deferred-findings.yaml` | 先核 R174-01 的可独取旧件补录，再看新证据缺口 |
| `evidence.md` | 十六个正式窗、普通定位、旧件回读和逐件静态自检 |

接收方从本清单进入待证，再用正文及 facts 重算十例。图中可独取 47 节点和 66 边，结构化 facts 给出相同记录。最后按证据件重取十六个正式窗。六件头所列 `inputs_read` 为仓库内路径，`input_identities` 对应实际分支和固定短提交／Blob。同名文件可逐侧定位。外仓规则和本地留存原页另列。合同、174 主审及同次检查点由下列真实发令绑定。 [第 175 批正式入口](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7338618258)

## 接收、规范刷新与命名

本人以固定 245 合同、174 主审、检查点及真实派单接收。实录 `MYOS2-LEAD-002-CODEX-EXEC-35`、实例 `01a235ba-0fb1-7d93-a5eb-d3a5dfae9a76`，选择 Codex `gpt-6.2-sol / max`。主线 `MYOS2-A-X14` 为唯一远端发表人。后台模型和推理档均为 `UNATTESTED`。本席按父名追加角色后缀作为任务局部导航名 `MYOS2-A-X14-exec35 RTC 历法字段分析`，canonical 以派单为准。显示名不占 X14 主线的代数。

接收与规范刷新分别完成。本席另读 174 原勘误链及固定 245 合同全文。MA 在本项目现行规则下采用共用版 1.1-r10.359。Mne 只借用接收及命名，保持本任务的工程边界。下面的行范围由本人读原文与固定字节交叉确认。 `snapshots/guidance/reading-ranges.json` 和 `verification.json` 用作来源定位。工作令本次实读至 L610 即第 31 条，旧索引前 574 行摘要仍为 `e841e581de7c`。公约启动原句取直接 master L6，协议 P2 标题定位为 L22。

| 本人实读的合同与接续材料（全文） | 短提交／短 Blob | 行 |
| --- | --- | --- |
| `agent-workspace/lead/MYOS2-LEAD-002/245-kernel-rtc-calendar-fields-contract.md` | 1f892c961e2c／84a88ebb67ff | L1–255 |
| `agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PACKED-BCD-174-review.md` | 1f892c961e2c／0adca1c82aec | L1–413 |
| `agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-02-bcd174-reviewed-calendar175.md` | 1f892c961e2c／625b0e730039 | L1–112 |
| `agent-workspace/lead/MYOS2-LEAD-002/244-kernel-packed-bcd-contract.md` | cdd563294349／9b289dcf8025 | L1–70 |

| 本人所读项目文件 | 固定提交／Blob 短12 | 实读行 | SHA-256 短12 |
| --- | --- | --- | --- |
| `agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md` | 1f892c961e2c／ddc6117ded77 | L1–610 | 199d80aca4e3 |
| `agent-workspace/README.md` | 1f892c961e2c／1deef3891013 | L1–52 | 3eacc59b473a |
| `agent-workspace/conventions.md` | 1f892c961e2c／ca21465d1319 | L1–63 | 78cf52c177ed |
| `agent-workspace/tasks/00-gpt-task-protocol-v2.md` | 1f892c961e2c／ebb0e304cf48 | L1–117 | 3a38f239f4a8 |
| `agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md` | 1f892c961e2c／4d22d565ab9e | L1–108 | 87611ad53e68 |
| `agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md` | 1f892c961e2c／a0156f00594d | L1–41 | 9fbdaf9a174b |
| `agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md` | 1f892c961e2c／9a8b0d039cef | L1–45 | 3c4665950f27 |
| `agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md` | 1f892c961e2c／2dd70d822b3b | L1–79 | a60f26834a71 |
| `agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md` | 1f892c961e2c／3b92828411e5 | L1–68 | 4170527390d2 |
| `agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md` | 1f892c961e2c／ae8f04daa248 | L1–58 | e2f8e1ad062d |
| `agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md` | 1f892c961e2c／c84b0e04c524 | L1–65 | 256e51a561a5 |
| `agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md` | 1f892c961e2c／a66d24912f6f | L1–68 | 94610f2cbccc |
| `agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md` | 1f892c961e2c／9ad1f8667620 | L1–140 | b48ecd092860 |
| `agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md` | 1f892c961e2c／5f2b12f75534 | L1–59 | 078c013e797e |
| `agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md` | 1f892c961e2c／56dddd4d796d | L1–67 | 15df133f06ce |
| `agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md` | 1f892c961e2c／968a986742bb | L1–122 | 5663f6a293fe |

| 本人所读 MA／Mne 固定文件或归档成员 | 固定提交／Blob 短12 | 实读行 | SHA-256 短12 |
| --- | --- | --- | --- |
| `reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/06-independent-design/49-common-guidance-1.1-r10.359-release.md` | 016ab9422da4／5118bd5f0696 | L1–17 | 747381e11a89 |
| `reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/04-pack.md` | 590e4eb16508／adf45318ba17 | L1–35 | d93ef66c34dc |
| `reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/05-distribution.md` | 590e4eb16508／a2ba14792c3d | L1–33 | 2895ff5b585b |
| `current/behavior-guidance-entry.md` | b234c6c91a2e／881fd8c1076e | L1–49 | b6f90a7ded46 |
| `agent-guidance/model-registry.md` | b234c6c91a2e／0924de22a54d | L1–94 | d028276fd654 |
| `README.md` | 273f02080353／03e50b9c9723 | L1–44 | 6470d9888f7e |
| `commands/receive-mnemosyne-handoff.md` | 273f02080353／4db4a5ceaaff | L1–86 | 27c9c8ae49f3 |
| `current/human-approved-spec.md` | 273f02080353／058bdbbe3ccb | L186–205 | 6565dda20b88 |
| `notes/registries/project-research-display-name-registry-v0.1.md` | 273f02080353／725d789916fb | L445–595 | 44623fc0b5cd |
| `reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/07-review-kit.tar.gz!README.md` | 590e4eb16508／674f0eddb672 | L1–19 | 2022395d8ee4 |
| `reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/07-review-kit.tar.gz!archive/agent-guidance/norm-candidates/README.md` | 590e4eb16508／bf1aa1bcdd26 | L1–94 | 8a04c2610fe0 |
| `reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/07-review-kit.tar.gz!FULL-RULES.md` | 590e4eb16508／f418cf329390 | L1–572 | c875594cc212 |

共用合本 `FULL-RULES.md` 本人读 L1–572，103,946 B，短摘要 `c875594cc212`。15 份分件与下列区间核为相同字节。

| 共用条文 | 合本行 | 原成员 Blob 短12 |
| --- | --- | --- |
| 01 | L5–43 | 0fd89393e7b9 |
| 02 | L45–70 | b3597be4724d |
| 03 | L72–97 | 0f2ac5db285b |
| 04 | L99–122 | c2fb8a578845 |
| 05 | L124–155 | 8dbb948ced74 |
| 06 | L157–187 | 6109977fac25 |
| 07 | L189–265 | 31aad69c2def |
| 08 | L267–307 | bf8af66f83aa |
| 09 | L309–343 | 896ab875e96f |
| 10 | L345–371 | c320d667b68b |
| 11 | L373–403 | ac902465dc8c |
| 12 | L405–454 | b3a1cebd573e |
| 13 | L456–496 | 39c9e2cf274e |
| 14 | L498–530 | 804526e61d66 |
| 16 | L532–572 | ba90e36f787c |

## 逐件静态自检与状态

协议 v2 的 P1–P13 适用。P1 每件四十位十六进制命中为零。P2、P6 依证据件 16 个强制窗核为 16/16/0。P3 记录真实读取通道、启动原句和分支原行。P4 的配置出处见 O15/O16，范围限局部源码表达式。P5 本包没有外部结论标签。P7 不确定性入待证。P8 通过新件的 `supersedes` 补录。P10 未交代码或修改块，P11 未取首轮缺陷成果，P12 交齐本合同六件，P13 用登记档位署名。P9 的静态适用部分逐件核，9、10、12 因分析件形态不适用，11 按正文表述核对。完整本地 P9 仍为 `NOT_RUN`。

首次 G00 具体时点和两 PR 分页在首部 YAML。原 174 数据和旧件作为固定输入。作者交候选六件与本人自检，实际发表按原分支及原 PR17，正式作者标记为 `MYOS2-LEAD-002-CODEX-EXEC-35 / CORE-KERNEL-RTC-CALENDAR-FIELDS-175 / FORMAL_DELIVERY`。工作令第 31 条要求由同一作者在取得实际回读后签 `STOP_WRITING`。

范围为固定源码、十例纯算术和文本。项目程序、脚本、预处理、编译、链接、Graphviz、QEMU、设备与真实 I/O 的执行次数均为零。工具链实际诊断与真实运行待证。
