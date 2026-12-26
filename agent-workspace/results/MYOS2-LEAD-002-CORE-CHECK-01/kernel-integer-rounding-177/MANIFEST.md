---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-INTEGER-ROUNDING-177
record_type: kernel_integer_rounding_manifest
evidence_class: 本人接收、固定 Git 来源、首次 G00 和候选冻结自检
produced_by: gpt-6.2-sol
model_per_owner: gpt-6.2-sol / max
date: '2026-12-02'
date_timezone: Asia/Shanghai
base_snapshot: time（分支名）
source_pin_short12: a039d9803ade
direct_master_short12: e8e60cd19540
lead_release_short12: 1e1ef89a2ac8
exec_parent_short12: bebc77514916
phase: 2
authored_by: MYOS2-LEAD-002-CODEX-EXEC-37
author_instance_id: 01a23612-48c1-77f3-b65f-7003f448af23
author_agent_path: /root/author_177
client_selected_effort: max
publisher_designated: MYOS2-A-X14
actual_backend_model: UNATTESTED
actual_reasoning_effort: UNATTESTED
backend_attestation: UNATTESTED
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
- agent-workspace/lead/MYOS2-LEAD-002/247-kernel-integer-rounding-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-WIDE-PRODUCT-SCALING-176-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-02-wide-product176-reviewed-integer-rounding177.md
- agent-workspace/lead/MYOS2-LEAD-002/246-kernel-wide-product-scaling-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-RTC-CALENDAR-FIELDS-175-review.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/kernel-wide-product-scaling-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-direct-map-range-82/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-percpu-bootstrap-86/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-percpu-bootstrap-86/facts-and-boundaries.yaml
- mykernel/include/linux/kernel/math.h
- mykernel/include/linux/kernel/asm-generic/div64.h
- mykernel/include/linux/kernel/math64.h
- mykernel/include/linux/kernel/types.h
- mykernel/include/linux/kernel/asm-generic/int-ll64.h
- mykernel/include/uapi/asm-generic/int-ll64.h
- mykernel/drivers/rtc/lib.c
- mykernel/include/linux/kernel/kernel.h
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
input_identities:
- key: project_rule_01
  path: agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: 1e1ef89a2ac8
  blob_short12: ddc6117ded77
  read_lines:
  - - 1
    - 610
- key: project_rule_02
  path: agent-workspace/README.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: 1e1ef89a2ac8
  blob_short12: 1deef3891013
  read_lines:
  - - 1
    - 52
- key: project_rule_03
  path: agent-workspace/conventions.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: 1e1ef89a2ac8
  blob_short12: ca21465d1319
  read_lines:
  - - 1
    - 63
- key: project_rule_04
  path: agent-workspace/tasks/00-gpt-task-protocol-v2.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: 1e1ef89a2ac8
  blob_short12: ebb0e304cf48
  read_lines:
  - - 1
    - 117
- key: project_rule_05
  path: agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: 1e1ef89a2ac8
  blob_short12: 4d22d565ab9e
  read_lines:
  - - 1
    - 108
- key: project_rule_06
  path: agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: 1e1ef89a2ac8
  blob_short12: a0156f00594d
  read_lines:
  - - 1
    - 41
- key: project_rule_07
  path: agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: 1e1ef89a2ac8
  blob_short12: 9a8b0d039cef
  read_lines:
  - - 1
    - 45
- key: project_rule_08
  path: agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: 1e1ef89a2ac8
  blob_short12: 2dd70d822b3b
  read_lines:
  - - 1
    - 79
- key: project_rule_09
  path: agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: 1e1ef89a2ac8
  blob_short12: 3b92828411e5
  read_lines:
  - - 1
    - 68
- key: project_rule_10
  path: agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: 1e1ef89a2ac8
  blob_short12: ae8f04daa248
  read_lines:
  - - 1
    - 58
- key: project_rule_11
  path: agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: 1e1ef89a2ac8
  blob_short12: c84b0e04c524
  read_lines:
  - - 1
    - 65
- key: project_rule_12
  path: agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: 1e1ef89a2ac8
  blob_short12: a66d24912f6f
  read_lines:
  - - 1
    - 68
- key: project_rule_13
  path: agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: 1e1ef89a2ac8
  blob_short12: 9ad1f8667620
  read_lines:
  - - 1
    - 140
- key: project_rule_14
  path: agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: 1e1ef89a2ac8
  blob_short12: 5f2b12f75534
  read_lines:
  - - 1
    - 59
- key: project_rule_15
  path: agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: 1e1ef89a2ac8
  blob_short12: 56dddd4d796d
  read_lines:
  - - 1
    - 67
- key: project_rule_16
  path: agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: 1e1ef89a2ac8
  blob_short12: 968a986742bb
  read_lines:
  - - 1
    - 122
- key: contract177
  path: agent-workspace/lead/MYOS2-LEAD-002/247-kernel-integer-rounding-contract.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: 1e1ef89a2ac8
  blob_short12: b8299bdda6bf
  read_lines:
  - - 1
    - 282
- key: review176
  path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-WIDE-PRODUCT-SCALING-176-review.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: 1e1ef89a2ac8
  blob_short12: faa7e197ef6c
  read_lines:
  - - 1
    - 316
- key: checkpoint176
  path: agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-02-wide-product176-reviewed-integer-rounding177.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: 1e1ef89a2ac8
  blob_short12: a87174a7e24c
  read_lines:
  - - 1
    - 120
- key: contract176
  path: agent-workspace/lead/MYOS2-LEAD-002/246-kernel-wide-product-scaling-contract.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: a2dbc69c5058
  blob_short12: b826b0f04ff8
  read_lines:
  - - 154
    - 183
  - - 250
    - 263
- key: review175
  path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-RTC-CALENDAR-FIELDS-175-review.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: a2dbc69c5058
  blob_short12: a4b8ad10abdf
  read_lines:
  - - 74
    - 94
  - - 226
    - 228
  - - 251
    - 274
  - - 280
    - 306
  - - 336
    - 354
- key: facts176
  path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/facts-and-boundaries.yaml
  branch: claude/dazzling-cori-q0dnyt
  commit_short12: bebc77514916
  blob_short12: ee09154ccf62
  read_lines:
  - - 330
    - 350
  - - 727
    - 774
- key: dot176
  path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/kernel-wide-product-scaling-paths.dot
  branch: claude/dazzling-cori-q0dnyt
  commit_short12: bebc77514916
  blob_short12: 5ca2d2d50424
  read_lines:
  - - 267
    - 282
  - - 681
    - 690
- key: evidence176
  path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/evidence.md
  branch: claude/dazzling-cori-q0dnyt
  commit_short12: bebc77514916
  blob_short12: 75b999bf0d6e
  read_lines:
  - - 414
    - 531
  - - 533
    - 559
  - - 596
    - 615
- key: deferred176
  path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/deferred-findings.yaml
  branch: claude/dazzling-cori-q0dnyt
  commit_short12: bebc77514916
  blob_short12: 77c1375c5c4a
  read_lines:
  - - 1
    - 145
  - - 340
    - 511
- key: evidence175
  path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/evidence.md
  branch: claude/dazzling-cori-q0dnyt
  commit_short12: 3221fd6694e9
  blob_short12: 795418c125bc
  read_lines:
  - - 232
    - 256
  - - 323
    - 397
  - - 399
    - 408
  - - 410
    - 419
  - - 433
    - 459
- key: deferred175
  path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/deferred-findings.yaml
  branch: claude/dazzling-cori-q0dnyt
  commit_short12: 3221fd6694e9
  blob_short12: a66a6c581707
  read_lines:
  - - 218
    - 250
  - - 526
    - 562
- key: deferred174
  path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/deferred-findings.yaml
  branch: claude/dazzling-cori-q0dnyt
  commit_short12: b1399c949365
  blob_short12: c81b9a45724b
  read_lines:
  - - 51
    - 84
- key: evidence82
  path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-direct-map-range-82/evidence.md
  branch: claude/dazzling-cori-q0dnyt
  commit_short12: bebc77514916
  blob_short12: 6dbfe3a74983
  read_lines:
  - - 215
    - 227
- key: evidence86
  path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-percpu-bootstrap-86/evidence.md
  branch: claude/dazzling-cori-q0dnyt
  commit_short12: bebc77514916
  blob_short12: 250bcc6f94bd
  read_lines:
  - - 325
    - 358
- key: facts86
  path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-percpu-bootstrap-86/facts-and-boundaries.yaml
  branch: claude/dazzling-cori-q0dnyt
  commit_short12: bebc77514916
  blob_short12: 669a3224bb38
  read_lines:
  - - 788
    - 788
- key: math_h
  path: mykernel/include/linux/kernel/math.h
  branch: time
  commit_short12: a039d9803ade
  blob_short12: a83a89133d87
  read_lines:
  - - 5
    - 6
  - - 16
    - 34
  - - 48
    - 97
- key: div64_h
  path: mykernel/include/linux/kernel/asm-generic/div64.h
  branch: time
  commit_short12: a039d9803ade
  blob_short12: 0bfc03b66e5f
  read_lines:
  - - 26
    - 27
  - - 30
    - 50
- key: math64_h
  path: mykernel/include/linux/kernel/math64.h
  branch: time
  commit_short12: a039d9803ade
  blob_short12: 597ff38492e5
  read_lines:
  - - 5
    - 7
- key: types_h
  path: mykernel/include/linux/kernel/types.h
  branch: time
  commit_short12: a039d9803ade
  blob_short12: ef531baa8317
  read_lines:
  - - 122
    - 125
- key: int_ll64_h
  path: mykernel/include/linux/kernel/asm-generic/int-ll64.h
  branch: time
  commit_short12: a039d9803ade
  blob_short12: 101d49bbd30f
  read_lines:
  - - 11
    - 11
  - - 18
    - 21
- key: uapi_int_ll64_h
  path: mykernel/include/uapi/asm-generic/int-ll64.h
  branch: time
  commit_short12: a039d9803ade
  blob_short12: 14802a5ae5f4
  read_lines:
  - - 26
    - 35
- key: rtc
  path: mykernel/drivers/rtc/lib.c
  branch: time
  commit_short12: a039d9803ade
  blob_short12: 7403f071caae
  read_lines:
  - - 42
    - 45
  - - 48
    - 54
  - - 55
    - 144
- key: rtc_word_h
  path: mykernel/include/linux/kernel/kernel.h
  branch: time
  commit_short12: a039d9803ade
  blob_short12: 427f61c87a95
  read_lines:
  - - 77
    - 83
- key: startup
  path: agent-workspace/conventions.md
  branch: master
  commit_short12: e8e60cd19540
  blob_short12: ca21465d1319
  read_lines:
  - - 6
    - 6
- key: options_time
  path: mykernel/scripts/options_flags.cmake
  branch: time
  commit_short12: a039d9803ade
  blob_short12: 6019436417ad
  read_lines:
  - - 41
    - 41
- key: options_master
  path: mykernel/scripts/options_flags.cmake
  branch: master
  commit_short12: e8e60cd19540
  blob_short12: 69f129d529fe
  read_lines:
  - - 40
    - 40
- key: panic_time
  path: mykernel/debug/panic.c
  branch: time
  commit_short12: a039d9803ade
  blob_short12: 2e9d5b195559
  read_lines:
  - - 79
    - 79
- key: panic_master
  path: mykernel/debug/panic.c
  branch: master
  commit_short12: e8e60cd19540
  blob_short12: a66882bf491d
  read_lines:
  - - 79
    - 79
status: final
open_questions:
- R176-01 和 R176-02 已提交定点补录，分别待第 177 批独立裁定。
- 活动头、实际预处理选路、编译器诊断、ABI 和生成产物待证。
- 范围为合同十个普通输入。题外实参和真实运行效果待证。
conversation_display_name: MYOS2-A-X14-author177 整数取整分析
read_channel: 本人读取隔离副本的固定 Git 对象与规范原件。首次 G00 通过只读 GitHub CLI 获取原始讨论页及 refs。
task_reception:
  status: TASK_RECEIVED
  author_instance: 01a23612-48c1-77f3-b65f-7003f448af23
  client_model: gpt-6.2-sol
  client_effort: max
  parent_instance: 01a22f30-ddbe-7641-aeca-413102bb53f7
  naming: 按父席 X14 派生命名，作为本地导航显示名。正式身份取派单。
  authorization: 00 工作令第 31 条与 247 合同，唯一实际执行作者派单。
  publication_marker: MYOS2-LEAD-002 / CORE-KERNEL-INTEGER-ROUNDING-177 / TASK_RELEASE
  publication_url: https://github.com/08822407d/MyOS2/pull/17#issuecomment-7340837772
  published_lead_short12: 1e1ef89a2ac8
  matching_frozen_commit_active_contents_api_blob: 9
  original_review_sha256_short12: 454de2fd7e12
  preexisting_non_tree_entries: 2386
  refs: &id001
    lead: 1e1ef89a2ac8
    exec: bebc77514916
    time: a039d9803ade
    master: e8e60cd19540
  g00_at: '2026-12-02T17:27:00+08:00'
  g00_digest: d901514ee462
  author_marker_prepublication_count: 0
guidance_refresh:
  status: COMPLETED_IN_SCOPE
  project_guidance: required
  meta_agent_guidance: required
  mnemosyne_guidance: 'no'
  mnemosyne_receive_format: task_local_only
  mnemosyne_naming: required
  project_rule_count: 16
  work_order_last_owner_section: 31
  MA_combined_version: 1.1-r10.359
  MA_combined_sha256_short12: c875594cc212
  MA_combined_read_lines:
  - - 1
    - 572
  MA_archive_rules_match:
    '01':
      physical_lines:
      - 5
      - 43
      blob_short12: 0fd89393e7b9
    '02':
      physical_lines:
      - 45
      - 70
      blob_short12: b3597be4724d
    '03':
      physical_lines:
      - 72
      - 97
      blob_short12: 0f2ac5db285b
    '04':
      physical_lines:
      - 99
      - 122
      blob_short12: c2fb8a578845
    '05':
      physical_lines:
      - 124
      - 155
      blob_short12: 8dbb948ced74
    '06':
      physical_lines:
      - 157
      - 187
      blob_short12: 6109977fac25
    '07':
      physical_lines:
      - 189
      - 265
      blob_short12: 31aad69c2def
    08:
      physical_lines:
      - 267
      - 307
      blob_short12: bf8af66f83aa
    09:
      physical_lines:
      - 309
      - 343
      blob_short12: 896ab875e96f
    '10':
      physical_lines:
      - 345
      - 371
      blob_short12: c320d667b68b
    '11':
      physical_lines:
      - 373
      - 403
      blob_short12: ac902465dc8c
    '12':
      physical_lines:
      - 405
      - 454
      blob_short12: b3a1cebd573e
    '13':
      physical_lines:
      - 456
      - 496
      blob_short12: 39c9e2cf274e
    '14':
      physical_lines:
      - 498
      - 530
      blob_short12: 804526e61d66
    '16':
      physical_lines:
      - 532
      - 572
      blob_short12: ba90e36f787c
  external_sources_read:
  - repository: Meta-Agent
    path: reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/06-independent-design/49-common-guidance-1.1-r10.359-release.md
    commit_short12: 016ab9422da4
    blob_short12: 5118bd5f0696
    read_lines:
    - - 1
      - 17
    sha256_short12: 747381e11a89
  - repository: Meta-Agent
    path: reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/04-pack.md
    commit_short12: 590e4eb16508
    blob_short12: adf45318ba17
    read_lines:
    - - 1
      - 35
    sha256_short12: d93ef66c34dc
  - repository: Meta-Agent
    path: reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/05-distribution.md
    commit_short12: 590e4eb16508
    blob_short12: a2ba14792c3d
    read_lines:
    - - 1
      - 33
    sha256_short12: 2895ff5b585b
  - repository: Meta-Agent
    path: current/behavior-guidance-entry.md
    commit_short12: b234c6c91a2e
    blob_short12: 881fd8c1076e
    read_lines:
    - - 1
      - 49
    sha256_short12: b6f90a7ded46
  - repository: Meta-Agent
    path: agent-guidance/model-registry.md
    commit_short12: b234c6c91a2e
    blob_short12: 0924de22a54d
    read_lines:
    - - 1
      - 94
    sha256_short12: d028276fd654
  - repository: Mnemosyne
    path: README.md
    commit_short12: 273f02080353
    blob_short12: 03e50b9c9723
    read_lines:
    - - 1
      - 44
    sha256_short12: 6470d9888f7e
  - repository: Mnemosyne
    path: commands/receive-mnemosyne-handoff.md
    commit_short12: 273f02080353
    blob_short12: 4db4a5ceaaff
    read_lines:
    - - 1
      - 86
    sha256_short12: 27c9c8ae49f3
  - repository: Mnemosyne
    path: current/human-approved-spec.md
    commit_short12: 273f02080353
    blob_short12: 058bdbbe3ccb
    read_lines:
    - - 186
      - 205
    sha256_short12: 6565dda20b88
  - repository: Mnemosyne
    path: notes/registries/project-research-display-name-registry-v0.1.md
    commit_short12: 273f02080353
    blob_short12: 725d789916fb
    read_lines:
    - - 445
      - 595
    sha256_short12: 44623fc0b5cd
  - repository: Meta-Agent review-kit
    path: reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/07-review-kit.tar.gz!README.md
    commit_short12: 590e4eb16508
    blob_short12: 674f0eddb672
    read_lines:
    - - 1
      - 19
    sha256_short12: 2022395d8ee4
  - repository: Meta-Agent review-kit
    path: reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/07-review-kit.tar.gz!archive/agent-guidance/norm-candidates/README.md
    commit_short12: 590e4eb16508
    blob_short12: bf1aa1bcdd26
    read_lines:
    - - 1
      - 94
    sha256_short12: 8a04c2610fe0
  - repository: Meta-Agent review-kit
    path: reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/07-review-kit.tar.gz!FULL-RULES.md
    commit_short12: 590e4eb16508
    blob_short12: f418cf329390
    read_lines:
    - - 1
      - 572
    sha256_short12: c875594cc212
  indices_short12:
    reading-ranges.json: a2489297cf4c
    verification.json: 19cb715bf67f
G00:
  status: PASS
  at: '2026-12-02T17:27:00+08:00'
  raw_sha256_short12: d901514ee462
  four_fixed_refs_short12: *id001
  worktrees_clean:
  - lead
  - exec
  - time
  - master
  new_result_directory_empty: true
  sole_publisher_lock_free: true
  preexisting_exec_non_tree_entries: 2386
  author_marker_prepublication_count: 0
  open_prs:
    '16': Open/Ready
    '17': Open/Draft
  prs:
    '16':
      body_utf16_length: 65532
      body_fingerprint: 3c8e3dd980873053
      fourfield_fingerprint: cc37ade3eea29ea6
      pages:
        issue-comments:
        - 14
        - 0
        inline-comments:
        - 0
        reviews:
        - 1
        - 0
      counts:
        issue-comments: 14
        inline-comments: 0
        reviews: 1
    '17':
      body_utf16_length: 65507
      body_fingerprint: e242a2cbaab799f2
      fourfield_fingerprint: cf4e87b9882b4b36
      pages:
        issue-comments:
        - 100
        - 100
        - 100
        - 55
        - 0
        inline-comments:
        - 0
        reviews:
        - 30
        - 0
      counts:
        issue-comments: 355
        inline-comments: 0
        reviews: 30
  prior_discussion_equal: true
  present_unique_markers: 171
  absent_markers: 71
startup_selfcheck_quote: 2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。
branch_canary_quotes:
  options_flags: "\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\"
  panic: "\tthis_cpu = smp_processor_id();"
branch_canary_comparison:
- object: options_time
  symbol: CMAKE_C_FLAGS
  physical_lines:
  - 41
  - 41
  quote_with_lf: "\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\\n"
  sha256_short12: cbbe2a0a6613
  own_full_line_hits: 1
  other_full_line_hits: 0
- object: options_master
  symbol: CMAKE_C_FLAGS
  physical_lines:
  - 40
  - 40
  quote_with_lf: "\t-m64 -mcmodel=large -fPIE \\\n"
  sha256_short12: c507a180ec1d
  own_full_line_hits: 1
  other_full_line_hits: 0
- object: panic_time
  symbol: panic
  physical_lines:
  - 79
  - 79
  quote_with_lf: "\tthis_cpu = smp_processor_id();\n"
  sha256_short12: fbc05cdd7f27
  own_full_line_hits: 1
  other_full_line_hits: 0
- object: panic_master
  symbol: panic
  physical_lines:
  - 79
  - 79
  quote_with_lf: "\tthis_cpu = raw_smp_processor_id();\n"
  sha256_short12: 274d8814828a
  own_full_line_hits: 1
  other_full_line_hits: 0
self_check:
  verified_claims: 6
  quotes_reconfirmed: 6
  downgraded_to_inferred: 0
P1_count_by_file:
  MANIFEST.md: 0
  kernel-integer-rounding.md: 0
  facts-and-boundaries.yaml: 0
  kernel-integer-rounding-paths.dot: 0
  deferred-findings.yaml: 0
  evidence.md: 0
formal_labels_by_file:
  MANIFEST.md: 0
  kernel-integer-rounding.md: 0
  facts-and-boundaries.yaml: 0
  kernel-integer-rounding-paths.dot: 0
  deferred-findings.yaml: 0
  evidence.md: 6
historical_P6:
  author_176: 13/13/0
  independent_recheck_176: 13/13/0
  independent_report_new_176: 0/0/0
  new_177_credit: 0
bounded_P9_readback:
  P9-01: PASS，六件大小写连续四十位十六进制均零命中
  P9-02: PASS，六个标签后的定义内引文逐字节回源
  P9-03: PASS，逐件固定分支、短提交、对象与输入路径可回源
  P9-04: PASS，实际物理行范围在各固定对象内
  P9-05: PASS，六件标签数与自检一致
  P9-06: PASS，外部事实标签和内部检索句柄均为零
  P9-07: PASS，两个文件按双方整行比较各为本侧一、对侧零
  P9-08: PASS，直接 master 公约 L6 与读通道登记
  P9-09: N/A，交付为静态分析材料，源码符号按本件定位核对
  P9-10: N/A，六件为分析交付，补丁形态未触发
  P9-11: PASS，运行和工具链结果记待证
  P9-12: N/A，六个独立文件按正式路径交付
  P9-13: PASS，合同指定六个强制窗口齐全
full_local_P9: NOT_RUN
actual_execution: NOT_RUN
staged_publication:
  publisher: MYOS2-A-X14
  author_remote_write_attempts: 0
  author_write_retry_log: not_needed
  actual_G04_at_freeze: PENDING_POST_PUBLICATION
  mainline_acceptance: PENDING
---

# 第 177 批交付清单

本批交付三个整数取整专题，含十例和六个定义内引文窗。A 的两个入口返回原单位倍数，B 返回按符号及类型分支所得的最近商，C 返回本地 64 位写回商。读者可以从正文走一例，再到事实件查完整数值和控制条件。R176-01 的五条边及双出处存证据件，R176-02 的三个旧行段存待证件，均待第 177 批独审逐项裁定。

| 文件 | 如何消费 | P1 | 正式窗 |
| --- | --- | --- | --- |
| `MANIFEST.md` | 本人接收、读账、启动原句、分支金丝雀、首次 G00 与自检 | 0 | 0 |
| `kernel-integer-rounding.md` | 三个宏组的源码推导，各带读一例 | 0 | 0 |
| `facts-and-boundaries.yaml` | 十例主数表、类型、范围及图边 | 0 | 0 |
| `kernel-integer-rounding-paths.dot` | 同一组独立可解析的具名边与源锚 | 0 | 0 |
| `deferred-findings.yaml` | 两个 R176 的补录状态、三处来源补段及待证项 | 0 | 0 |
| `evidence.md` | 六个定义内原窗、十例验算、五条旧边及双出处 | 0 | 6 |

## 本人接收及静态边界

MYOS2-LEAD-002-CODEX-EXEC-37（`01a23612-48c1-77f3-b65f-7003f448af23`）在本人任务中接收 247 合同、同次 176 主审与检查点。三件在 `lead@1e1ef89a2ac8` 的 Git 文件与归档中固定提交 Contents、当时活动分支 Contents、Git Blob API 的九份解码字节分别相同，发令标记在 PR17 唯一。本人另逐一读取来源表的 16 项项目规则，从工作令 L1 读至第 31 条 L610。Meta-Agent 共用 1.1-r10.359 的 01–14 和 16 全读，合本与归档成员逐件同字节。Mnemosyne 的局部读取见头部行界，仅用于接收格式与命名。项目、MA、Mne 原文读取范围及实际派单分列。 [正式发令](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7340837772)

首次 G00 在 `2026-12-02T17:27:00+08:00`。PR16 顶评 14、review 1、行评 0，PR17 顶评 355、review 30、行评 0，正文与三类讨论分别核回，各类分页至空。四个 ref 与正式发令一致。新目录为空，发表锁空闲，作者回执标记零命中。原执行树有 2,386 个非树条目。发布由 X14 串行执行。作者本人的 G04 待取得真实提交、API 物证和唯一作者回执后完成。

作者从序列化成品与另取固定源核对。正式 P6 是 `6/6/0`，六窗的原字节合计 856 B、26 LF、180 TAB。两种新图各 43 节点、60 边，缺、增、字段差量均为 0。两支金丝雀和直接 master 启动原句的双向比较见头部及证据件。176 作者与独审复核各 `13/13/0`，保留为历史。

阶段 2 以 Git、文本、原字节与普通整数验算取证。完整本地 P9、项目程序和项目脚本、预处理、编译、链接、Graphviz、QEMU、实机及真实 I/O 均记录 `NOT_RUN`。U174、U175、U176 的重启条件在待证件中逐项保留。U177-01、U177-02 记录活动工具链与题外实参的待证范围。
