---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-PCIE-RESIZABLE-BAR-SIZES-249
batch: 249
record_type: pcie_resizable_bar_manifest
produced_by: gpt-6.2-sol
model_per_owner: gpt-6.2-sol / max
date: '2026-12-28'
date_timezone: Asia/Shanghai
phase: 2
status: final
evidence_class: 固定源码原字、题给普通值与具名原件
base_snapshot: time（分支名）
source_pin_short12: a039d9803ade
publish_release_short12: 22ba66977526
exec_base_short12: 773ea4f31cef
read_channel: mixed
read_channel_detail: 实际使用本机固定 Git 对象与获准的冻结原件
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/319-kernel-pcie-resizable-bar-sizes-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-VIRTUAL-CHANNEL-RESOURCES-248-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-28-pcie-virtual-channel-resources248-reviewed-pcie-resizable-bar-sizes249.md
- agent-workspace/conventions.md
- agent-workspace/tasks/00-gpt-task-protocol-v2.md
- agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
- mykernel/include/uapi/asm-generic/pci_regs.h
- mykernel/drivers/pci/pci.h
- mykernel/include/linux/device/pci.h
- facts-and-boundaries.yaml
- kernel-pcie-resizable-bar-sizes-paths.dot
- deferred-findings.yaml
- evidence.md
- kernel-pcie-resizable-bar-sizes.md
open_questions:
- R247-01 和 D00-247 各待独立签断。
- 实际构建、同一功能、配置原字、请求处理和 BAR 采用依授权原证。
signed_by: MYOS2-LEAD-002-CODEX-EXEC-109
author_task_id: 01a2b86e-3da8-7441-830b-24441adb3fbe
turn_id: 01a2b86e-4aa4-7a53-baa2-a77ad73fdd8e
client_model: gpt-6.2-sol
client_reasoning_effort: max
backend_attestation: UNATTESTED
subscription: existing_only
signed_at: '2026-12-28T01:22:44.143977+08:00'
P13:
  native: &id001
    ordinal: 634
    physical: 635
    utc: '2026-12-27T17:22:41.760Z'
    sha256_short12: bd447a46a08d
  order:
  - input_tokens
  - cached_input_tokens
  - cache_write_input_tokens
  - output_tokens
  - reasoning_output_tokens
  - total_tokens
  last:
  - 431744
  - 431266
  - 0
  - 6149
  - 516
  - 437893
  total:
  - 28176281
  - 27743078
  - 0
  - 67276
  - 12422
  - 28243557
  peak_input: 431744
  peak_native: *id001
  context_window: 475000
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
project_scripts: NOT_RUN
preprocessing: NOT_RUN
compilation: NOT_RUN
linking: NOT_RUN
graphviz: NOT_RUN
VM: NOT_RUN
hardware: NOT_RUN
physical_io: NOT_RUN
security_testing: NOT_RUN
cryptanalysis: NOT_RUN
author_delivery: AUTHOR_CANDIDATE
actual_G04: PENDING_POST_PUBLICATION
mainline_acceptance: PENDING
write_retry_log: not_needed
sole_publisher: MYOS2-A-X18
personal_reads:
  confirmed_items: 28
  confirmed_segments: 13
  entries:
  - item: 1
    original_name: 00-work-order.md
    physical_range:
    - 1
    - 610
    original_short12: 199d80aca4e3
  - item: 2
    original_name: README.md
    physical_range:
    - 1
    - 52
    original_short12: 3eacc59b473a
  - item: 3
    original_name: conventions.md
    physical_range:
    - 1
    - 63
    original_short12: 78cf52c177ed
  - item: 4
    original_name: 00-gpt-task-protocol-v2.md
    physical_range:
    - 1
    - 117
    original_short12: 3a38f239f4a8
  - item: 5
    original_name: 18-deferred-findings-and-resume.md
    physical_range:
    - 1
    - 108
    original_short12: 87611ad53e68
  - item: 6
    original_name: 24-chatgpt-specialist-conversation-separation.md
    physical_range:
    - 1
    - 41
    original_short12: 9fbdaf9a174b
  - item: 7
    original_name: 28-review-and-next-batch-same-turn.md
    physical_range:
    - 1
    - 45
    original_short12: 3c4665950f27
  - item: 8
    original_name: 63-github-write-retry-and-readback.md
    physical_range:
    - 1
    - 79
    original_short12: a60f26834a71
  - item: 9
    original_name: 79-work-package-sizing-and-pro-review.md
    physical_range:
    - 1
    - 68
    original_short12: 4170527390d2
  - item: 10
    original_name: 110-owner-communication-and-delivery-continuity.md
    physical_range:
    - 1
    - 58
    original_short12: e2f8e1ad062d
  - item: 11
    original_name: 124-model-routing-and-pro-message-budget.md
    physical_range:
    - 1
    - 65
    original_short12: 256e51a561a5
  - item: 12
    original_name: 193-mainline-context-thresholds-and-model-availability.md
    physical_range:
    - 1
    - 68
    original_short12: 94610f2cbccc
  - item: 13
    original_name: 194-owner-continuity-and-copyable-return.md
    physical_range:
    - 1
    - 140
    original_short12: b48ecd092860
  - item: 14
    original_name: 198-repository-first-compact-relay.md
    physical_range:
    - 1
    - 59
    original_short12: 078c013e797e
  - item: 15
    original_name: 210-mainline-c11-recovery-and-context-thresholds.md
    physical_range:
    - 1
    - 67
    original_short12: 15df133f06ce
  - item: 16
    original_name: 223-mainline-c12-recovery-and-context-thresholds.md
    physical_range:
    - 1
    - 122
    original_short12: 5663f6a293fe
  - item: 17
    original_name: 49-common-guidance-1.1-r10.359-release.md
    physical_range:
    - 1
    - 17
    original_short12: 747381e11a89
  - item: 18
    original_name: 04-pack.md
    physical_range:
    - 1
    - 35
    original_short12: d93ef66c34dc
  - item: 19
    original_name: 05-distribution.md
    physical_range:
    - 1
    - 33
    original_short12: 2895ff5b585b
  - item: 20
    original_name: behavior-guidance-entry.md
    physical_range:
    - 1
    - 49
    original_short12: b6f90a7ded46
  - item: 21
    original_name: model-registry.md
    physical_range:
    - 1
    - 94
    original_short12: d028276fd654
  - item: 22
    original_name: README.md
    physical_range:
    - 1
    - 44
    original_short12: 6470d9888f7e
  - item: 23
    original_name: receive-mnemosyne-handoff.md
    physical_range:
    - 1
    - 86
    original_short12: 27c9c8ae49f3
  - item: 24
    original_name: human-approved-spec.md
    physical_range:
    - 186
    - 205
    original_short12: 6565dda20b88
  - item: 25
    original_name: project-research-display-name-registry-v0.1.md
    physical_range:
    - 445
    - 595
    original_short12: 44623fc0b5cd
  - item: 26
    original_name: README.md
    physical_range:
    - 1
    - 19
    original_short12: 2022395d8ee4
  - item: 27
    original_name: README.md
    physical_range:
    - 1
    - 94
    original_short12: 8a04c2610fe0
  - item: 28
    original_name: FULL-RULES.md
    physical_range:
    - 1
    - 572
    original_short12: c875594cc212
  groups:
    '1':
      native_ordinal: 27
      physical_piece_ranges:
      - - 0
        - 1
        - 294
      returned_at: '2026-12-27T16:56:15.569Z'
      confirmed_at: '2026-12-28T00:56:19+08:00'
      rendered_short12: c0ff89c74dab
    '2':
      native_ordinal: 32
      physical_piece_ranges:
      - - 0
        - 295
        - 466
      returned_at: '2026-12-27T16:56:19.214Z'
      confirmed_at: '2026-12-28T00:56:22+08:00'
      rendered_short12: a287aa7b11cf
    '3':
      native_ordinal: 37
      physical_piece_ranges:
      - - 0
        - 467
        - 610
      - - 1
        - 1
        - 7
      returned_at: '2026-12-27T16:56:22.666Z'
      confirmed_at: '2026-12-28T00:56:25+08:00'
      rendered_short12: d357ba9002f5
    '4':
      native_ordinal: 42
      physical_piece_ranges:
      - - 1
        - 8
        - 52
      - - 2
        - 1
        - 63
      - - 3
        - 1
        - 117
      - - 4
        - 1
        - 108
      - - 5
        - 1
        - 5
      returned_at: '2026-12-27T16:56:25.774Z'
      confirmed_at: '2026-12-28T00:56:29+08:00'
      rendered_short12: 09f0c936aac8
    '5':
      native_ordinal: 47
      physical_piece_ranges:
      - - 5
        - 6
        - 41
      - - 6
        - 1
        - 45
      - - 7
        - 1
        - 79
      - - 8
        - 1
        - 68
      - - 9
        - 1
        - 58
      - - 10
        - 1
        - 65
      - - 11
        - 1
        - 14
      returned_at: '2026-12-27T16:56:29.121Z'
      confirmed_at: '2026-12-28T00:56:32+08:00'
      rendered_short12: 7f1f2742155d
    '6':
      native_ordinal: 52
      physical_piece_ranges:
      - - 11
        - 15
        - 68
      - - 12
        - 1
        - 140
      - - 13
        - 1
        - 59
      - - 14
        - 1
        - 43
      returned_at: '2026-12-27T16:56:32.753Z'
      confirmed_at: '2026-12-28T00:56:36+08:00'
      rendered_short12: fe1d1e4b4013
    '7':
      native_ordinal: 57
      physical_piece_ranges:
      - - 14
        - 44
        - 67
      - - 15
        - 1
        - 122
      - - 16
        - 1
        - 17
      - - 17
        - 1
        - 26
      returned_at: '2026-12-27T16:56:36.246Z'
      confirmed_at: '2026-12-28T00:56:39+08:00'
      rendered_short12: 40d6e190f062
    '8':
      native_ordinal: 62
      physical_piece_ranges:
      - - 17
        - 27
        - 35
      - - 18
        - 1
        - 33
      - - 19
        - 1
        - 49
      - - 20
        - 1
        - 86
      returned_at: '2026-12-27T16:56:39.559Z'
      confirmed_at: '2026-12-28T00:56:45+08:00'
      rendered_short12: 4f082a0e0e19
    '9':
      native_ordinal: 69
      physical_piece_ranges:
      - - 20
        - 87
        - 94
      - - 21
        - 1
        - 44
      - - 22
        - 1
        - 86
      - - 23
        - 186
        - 205
      - - 24
        - 445
        - 586
      returned_at: '2026-12-27T16:56:45.202Z'
      confirmed_at: '2026-12-28T00:56:49+08:00'
      rendered_short12: d6767559d96b
    '10':
      native_ordinal: 74
      physical_piece_ranges:
      - - 24
        - 587
        - 595
      - - 25
        - 1
        - 19
      - - 26
        - 1
        - 94
      - - 27
        - 1
        - 140
      returned_at: '2026-12-27T16:56:49.199Z'
      confirmed_at: '2026-12-28T00:56:53+08:00'
      rendered_short12: 7695c0f9762c
    '11':
      native_ordinal: 79
      physical_piece_ranges:
      - - 27
        - 141
        - 289
      returned_at: '2026-12-27T16:56:53.906Z'
      confirmed_at: '2026-12-28T00:56:57+08:00'
      rendered_short12: d3d1a8711b77
    '12':
      native_ordinal: 84
      physical_piece_ranges:
      - - 27
        - 290
        - 438
      returned_at: '2026-12-27T16:56:57.492Z'
      confirmed_at: '2026-12-28T00:57:01+08:00'
      rendered_short12: 1d11e592d10f
    '13':
      native_ordinal: 89
      physical_piece_ranges:
      - - 27
        - 439
        - 572
      returned_at: '2026-12-27T16:57:01.066Z'
      confirmed_at: '2026-12-28T00:57:04+08:00'
      rendered_short12: a4565c5b58f7
  ledger_short12: 07f66d4e9169
  last_confirmation:
    ordinal: 94
    physical: 95
    utc: '2026-12-27T16:57:04.481Z'
    sha256_short12: 246cbc9ec7b8
as_of_owner_turn: 01a2b5da-6da0-7641-858a-1e63906db850
initial_G00:
  at: '2026-12-28T00:59:53+08:00'
  author: 01a2b86e-3da8-7441-830b-24441adb3fbe
  native:
    ordinal: 265
    physical: 266
    utc: '2026-12-27T17:00:04.087Z'
    sha256_short12: 28d013d5ef95
  first_take: PASS
  references:
    lead: 22ba66977526
    exec: 773ea4f31cef
    time: a039d9803ade
    master: 265f8a5a04cd
  publisher_guard_free: true
  result_absent: true
  discussion_pages:
    '16':
      issue-comments:
      - 86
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
      - 100
      - 99
      - 0
      inline-comments:
      - 0
      reviews:
      - 30
      - 0
  release_three:
    contract:
      path: agent-workspace/lead/MYOS2-LEAD-002/319-kernel-pcie-resizable-bar-sizes-contract.md
      version: 22ba66977526
      blob: 7a9824dca3d2
      five:
      - 38081
      - 269
      - 0
      - 0
      - ae98463a6106
      last:
        lines:
        - 269
        - 269
        five:
        - 232
        - 1
        - 0
        - 0
        - 7be32d19fe2e
      segments:
      - lines:
        - 1
        - 269
        five:
        - 38081
        - 269
        - 0
        - 0
        - ae98463a6106
        native:
          ordinal: 118
          physical: 119
          utc: '2026-12-27T16:57:35.134Z'
          sha256_short12: 9f9d9568502b
    review:
      path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-VIRTUAL-CHANNEL-RESOURCES-248-review.md
      version: 22ba66977526
      blob: fdf994784d69
      five:
      - 191105
      - 638
      - 0
      - 0
      - d2d1ce23ba6d
      last:
        lines:
        - 638
        - 638
        five:
        - 238
        - 1
        - 0
        - 0
        - 625b6bac8547
      segments:
      - lines:
        - 1
        - 375
        five:
        - 30441
        - 375
        - 0
        - 0
        - 36feaeef83a2
        native:
          ordinal: 125
          physical: 126
          utc: '2026-12-27T16:57:42.328Z'
          sha256_short12: 8e6ba0fc6d42
      - lines:
        - 376
        - 450
        five:
        - 44238
        - 75
        - 0
        - 0
        - 4bc66b973a82
        native:
          ordinal: 130
          physical: 131
          utc: '2026-12-27T16:57:47.387Z'
          sha256_short12: 77844a96980b
      - lines:
        - 451
        - 515
        five:
        - 43879
        - 65
        - 0
        - 0
        - d7ffd87a6260
        native:
          ordinal: 135
          physical: 136
          utc: '2026-12-27T16:57:52.185Z'
          sha256_short12: a29efec4b872
      - lines:
        - 516
        - 580
        five:
        - 42820
        - 65
        - 0
        - 0
        - 6c806945646e
        native:
          ordinal: 140
          physical: 141
          utc: '2026-12-27T16:57:56.924Z'
          sha256_short12: 2b3b20af5204
      - lines:
        - 581
        - 638
        five:
        - 29727
        - 58
        - 0
        - 0
        - f8833d9a36d3
        native:
          ordinal: 145
          physical: 146
          utc: '2026-12-27T16:58:06.416Z'
          sha256_short12: a8c78f53233f
    checkpoint:
      path: agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-28-pcie-virtual-channel-resources248-reviewed-pcie-resizable-bar-sizes249.md
      version: 22ba66977526
      blob: 6dacb2c56c67
      five:
      - 14108
      - 195
      - 0
      - 0
      - c49cac66f3f6
      last:
        lines:
        - 195
        - 195
        five:
        - 95
        - 1
        - 0
        - 0
        - c877d2d256cc
      segments:
      - lines:
        - 1
        - 195
        five:
        - 14108
        - 195
        - 0
        - 0
        - c49cac66f3f6
        native:
          ordinal: 152
          physical: 153
          utc: '2026-12-27T16:58:13.515Z'
          sha256_short12: 5e9d9ebf7075
  embedded_I248:
    inner:
    - 1
    - 554
    outer:
    - 85
    - 638
    matches: 1
    blob: be16d6747d0c
    five:
    - 186674
    - 554
    - 0
    - 0
    - 7f8660e241d2
    last:
      lines:
      - 554
      - 554
      five:
      - 238
      - 1
      - 0
      - 0
      - 625b6bac8547
start_and_canaries:
  refs:
  - name: time
    ref: refs/remotes/origin/time
    commit_short12: a039d9803ade
    object_type: commit
  - name: master
    ref: refs/remotes/origin/master
    commit_short12: 265f8a5a04cd
    object_type: commit
  - name: lead
    ref: refs/remotes/origin/agent/MYOS2-LEAD-002
    commit_short12: 22ba66977526
    object_type: commit
  - name: exec
    ref: refs/remotes/origin/claude/dazzling-cori-q0dnyt
    commit_short12: 773ea4f31cef
    object_type: commit
  historical:
    commit_short12: e8e60cd19540
    object_type: commit
  two_probes:
    mykernel/scripts/options_flags.cmake:
      time:
        path: mykernel/scripts/options_flags.cmake
        version: a039d9803ade
        blob: 6019436417ad
        five:
        - 2658
        - 84
        - 0
        - 87
        - 67d64e8ae02f
        last:
          lines:
          - 85
          - 85
          five:
          - 1
          - 0
          - 0
          - 0
          - ba5ec51d07a4
        window:
          lines:
          - 41
          - 41
          five:
          - 42
          - 1
          - 0
          - 1
          - cbbe2a0a6613
      direct_master:
        path: mykernel/scripts/options_flags.cmake
        version: 265f8a5a04cd
        blob: 6019436417ad
        five:
        - 2658
        - 84
        - 0
        - 87
        - 67d64e8ae02f
        last:
          lines:
          - 85
          - 85
          five:
          - 1
          - 0
          - 0
          - 0
          - ba5ec51d07a4
        window:
          lines:
          - 41
          - 41
          five:
          - 42
          - 1
          - 0
          - 1
          - cbbe2a0a6613
      historical_master:
        path: mykernel/scripts/options_flags.cmake
        version: e8e60cd19540
        blob: 69f129d529fe
        five:
        - 2546
        - 78
        - 0
        - 83
        - fb42dce04a4a
        last:
          lines:
          - 79
          - 79
          five:
          - 1
          - 0
          - 0
          - 0
          - ba5ec51d07a4
        window:
          lines:
          - 40
          - 40
          five:
          - 29
          - 1
          - 0
          - 1
          - c507a180ec1d
      cross:
      - 1
      - 1
      - 0
      - 0
      current_equals_time: true
      time_original: "\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\\n"
      historical_original: "\t-m64 -mcmodel=large -fPIE \\\n"
    mykernel/debug/panic.c:
      time:
        path: mykernel/debug/panic.c
        version: a039d9803ade
        blob: 2e9d5b195559
        five:
        - 6472
        - 213
        - 0
        - 210
        - 08104a5fa836
        last:
          lines:
          - 214
          - 214
          five:
          - 1
          - 0
          - 0
          - 0
          - d10b36aa74a5
        window:
          lines:
          - 79
          - 79
          five:
          - 32
          - 1
          - 0
          - 1
          - fbc05cdd7f27
      direct_master:
        path: mykernel/debug/panic.c
        version: 265f8a5a04cd
        blob: 2e9d5b195559
        five:
        - 6472
        - 213
        - 0
        - 210
        - 08104a5fa836
        last:
          lines:
          - 214
          - 214
          five:
          - 1
          - 0
          - 0
          - 0
          - d10b36aa74a5
        window:
          lines:
          - 79
          - 79
          five:
          - 32
          - 1
          - 0
          - 1
          - fbc05cdd7f27
      historical_master:
        path: mykernel/debug/panic.c
        version: e8e60cd19540
        blob: a66882bf491d
        five:
        - 6476
        - 213
        - 0
        - 210
        - 45f2862ffa29
        last:
          lines:
          - 214
          - 214
          five:
          - 1
          - 0
          - 0
          - 0
          - d10b36aa74a5
        window:
          lines:
          - 79
          - 79
          five:
          - 36
          - 1
          - 0
          - 1
          - 274d8814828a
      cross:
      - 1
      - 1
      - 0
      - 0
      current_equals_time: true
      time_original: "\tthis_cpu = smp_processor_id();\n"
      historical_original: "\tthis_cpu = raw_smp_processor_id();\n"
  config_assignment:
    path: mykernel/scripts/options_flags.cmake
    version: a039d9803ade
    blob: 6019436417ad
    five:
    - 2658
    - 84
    - 0
    - 87
    - 67d64e8ae02f
    last:
      lines:
      - 85
      - 85
      five:
      - 1
      - 0
      - 0
      - 0
      - ba5ec51d07a4
    window:
      lines:
      - 58
      - 58
      five:
      - 54
      - 1
      - 0
      - 0
      - d37df831f070
  startup:
    conventions:
      path: agent-workspace/conventions.md
      version: 22ba66977526
      blob: ca21465d1319
      five:
      - 6041
      - 63
      - 0
      - 0
      - 78cf52c177ed
      last:
        lines:
        - 63
        - 63
        five:
        - 122
        - 1
        - 0
        - 0
        - 7165fbc7a47e
      window:
        lines:
        - 6
        - 6
        five:
        - 196
        - 1
        - 0
        - 0
        - 35a326e1d050
      original: '2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。

        '
    p2:
      path: agent-workspace/tasks/00-gpt-task-protocol-v2.md
      version: 22ba66977526
      blob: ebb0e304cf48
      five:
      - 10239
      - 117
      - 0
      - 0
      - 3a38f239f4a8
      last:
        lines:
        - 117
        - 117
        five:
        - 286
        - 1
        - 0
        - 0
        - 5c6189c05607
      window:
        lines:
        - 22
        - 22
        five:
        - 61
        - 1
        - 0
        - 0
        - face5cd8d85d
      original: '## P2 · 引文锚定（每条 ⟦VERIFIED] 的最低要求）

        '
    retry:
      path: agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md
      version: 22ba66977526
      blob: 2dd70d822b3b
      five:
      - 6281
      - 79
      - 0
      - 0
      - a60f26834a71
      last:
        lines:
        - 79
        - 79
        five:
        - 163
        - 1
        - 0
        - 0
        - 616473049f0d
      window:
        lines:
        - 74
        - 74
        five:
        - 289
        - 1
        - 0
        - 0
        - 5b7332ae86e9
      original: '“GitHub暂态异常不因一次失败直接停工；先核远端是否已写成，再按63号间隔重试，通常首次加三次。保持expected-head/force=false；未知并行写入不覆盖。记录实际重试和回读结果，不能把工具缺失推断成没有仓库权限。”

        '
startup_selfcheck_quote: 2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。
startup_P2_title_display: '## P2 · 引文锚定（每条 ⟦VERIFIED] 的最低要求）'
startup_P2_display_mapping: U+27E6 恢复为 U+005B；末尾 LF 后按所列原行签复算。
branch_canary_quotes:
  mykernel/scripts/options_flags.cmake: "\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\"
  mykernel/debug/panic.c: "\tthis_cpu = smp_processor_id();"
symbols_referenced:
- PCI_EXT_CAP_ID
- PCI_EXT_CAP_VER
- PCI_EXT_CAP_NEXT
- PCI_EXT_CAP_ID_REBAR
- PCI_REBAR_CAP
- PCI_REBAR_CAP_SIZES
- PCI_REBAR_CTRL
- PCI_REBAR_CTRL_BAR_IDX
- PCI_REBAR_CTRL_NBAR_MASK
- PCI_REBAR_CTRL_NBAR_SHIFT
- PCI_REBAR_CTRL_BAR_SIZE
- PCI_REBAR_CTRL_BAR_SHIFT
- PCI_HEADER_TYPE
- PCI_HEADER_TYPE_MASK
- PCI_HEADER_TYPE_NORMAL
- PCI_HEADER_TYPE_BRIDGE
- PCI_BASE_ADDRESS_0
- PCI_BASE_ADDRESS_1
- PCI_BASE_ADDRESS_2
- PCI_BASE_ADDRESS_3
- PCI_BASE_ADDRESS_4
- PCI_BASE_ADDRESS_5
self_check:
  verified_claims: 22
  quotes_reconfirmed: 22
  downgraded_to_inferred: 0
formal_per_file:
  MANIFEST.md: 0
  kernel-pcie-resizable-bar-sizes.md: 0
  facts-and-boundaries.yaml: 0
  kernel-pcie-resizable-bar-sizes-paths.dot: 0
  deferred-findings.yaml: 0
  evidence.md: 22
historical_P6:
  current: 22/22/0
  ordinary: 2
  author_247: 29/29/0
  review_247: 29/28/1
  formal_247: 28/28/0
  review_248: 36/36/0
  ordinary_248: 1
ordinary_location_count: 2
graph_inputs:
  A:
    name: facts-and-boundaries.yaml
    edition:
      blob: d4a0faf71714
      five:
      - 282372
      - 1400
      - 0
      - 0
      - 34642ebe16b4
      last:
        lines:
        - 1400
        - 1400
        five:
        - 628
        - 1
        - 0
        - 0
        - 7c2afd201cf2
    signed_by: MYOS2-LEAD-002-CODEX-EXEC-109
    sign_at: '2026-12-28T01:04:59.561957+08:00'
    item_path: /edge_definitions
    edge_definitions:
      E01:
        lines:
        - 1153
        - 1153
        five:
        - 216
        - 1
        - 0
        - 0
        - 179f2c4a9bda
      E02:
        lines:
        - 1154
        - 1154
        five:
        - 155
        - 1
        - 0
        - 0
        - 9331e490a1e3
      E03:
        lines:
        - 1155
        - 1155
        five:
        - 218
        - 1
        - 0
        - 0
        - f0caf5daf1ae
      E04:
        lines:
        - 1156
        - 1156
        five:
        - 240
        - 1
        - 0
        - 0
        - bf25885677a7
      E05:
        lines:
        - 1157
        - 1157
        five:
        - 144
        - 1
        - 0
        - 0
        - e1c896d49c84
      E06:
        lines:
        - 1158
        - 1158
        five:
        - 218
        - 1
        - 0
        - 0
        - 6a46ce4b6d3f
      E07:
        lines:
        - 1159
        - 1159
        five:
        - 203
        - 1
        - 0
        - 0
        - ed35747bf1bd
      E08:
        lines:
        - 1160
        - 1160
        five:
        - 212
        - 1
        - 0
        - 0
        - 45bde0b3d4de
      E09:
        lines:
        - 1161
        - 1161
        five:
        - 147
        - 1
        - 0
        - 0
        - 13063fdbe931
      E10:
        lines:
        - 1162
        - 1162
        five:
        - 209
        - 1
        - 0
        - 0
        - 0278851e4c47
      E11:
        lines:
        - 1163
        - 1163
        five:
        - 249
        - 1
        - 0
        - 0
        - a596d6ed4611
      E12:
        lines:
        - 1164
        - 1164
        five:
        - 196
        - 1
        - 0
        - 0
        - 357ffbd7b6f2
    cell_collection:
      full:
      - 216
      - 158
      - 58
      - 158
      sample:
      - 48
      - 38
      - 10
      - 38
      cases:
        C01:
        - 12
        - 12
        - 0
        - 12
        C02:
        - 12
        - 12
        - 0
        - 12
        C03:
        - 12
        - 12
        - 0
        - 12
        C04:
        - 12
        - 12
        - 0
        - 12
        C05:
        - 12
        - 12
        - 0
        - 12
        C06:
        - 12
        - 12
        - 0
        - 12
        C07:
        - 12
        - 10
        - 2
        - 10
        C08:
        - 12
        - 10
        - 2
        - 10
        C09:
        - 12
        - 10
        - 2
        - 10
        C10:
        - 12
        - 6
        - 6
        - 6
        C11:
        - 12
        - 4
        - 8
        - 4
        C12:
        - 12
        - 3
        - 9
        - 3
        C13:
        - 12
        - 2
        - 10
        - 2
        C14:
        - 12
        - 9
        - 3
        - 9
        C15:
        - 12
        - 9
        - 3
        - 9
        C16:
        - 12
        - 6
        - 6
        - 6
        C17:
        - 12
        - 9
        - 3
        - 9
        C18:
        - 12
        - 8
        - 4
        - 8
      edges:
        E01:
        - 18
        - 17
        - 1
        - 17
        E02:
        - 18
        - 16
        - 2
        - 16
        E03:
        - 18
        - 14
        - 4
        - 14
        E04:
        - 18
        - 13
        - 5
        - 13
        E05:
        - 18
        - 13
        - 5
        - 13
        E06:
        - 18
        - 12
        - 6
        - 12
        E07:
        - 18
        - 16
        - 2
        - 16
        E08:
        - 18
        - 12
        - 6
        - 12
        E09:
        - 18
        - 11
        - 7
        - 11
        E10:
        - 18
        - 17
        - 1
        - 17
        E11:
        - 18
        - 9
        - 9
        - 9
        E12:
        - 18
        - 8
        - 10
        - 8
    sample:
      C02:
        E01:
          lines:
          - 1180
          - 1180
          five:
          - 1766
          - 1
          - 0
          - 0
          - 8824ba716fdd
        E02:
          lines:
          - 1181
          - 1181
          five:
          - 926
          - 1
          - 0
          - 0
          - 7fb4260340a4
        E03:
          lines:
          - 1182
          - 1182
          five:
          - 1948
          - 1
          - 0
          - 0
          - 9706dce17557
        E04:
          lines:
          - 1183
          - 1183
          five:
          - 1970
          - 1
          - 0
          - 0
          - 984ab2d8b311
        E05:
          lines:
          - 1184
          - 1184
          five:
          - 646
          - 1
          - 0
          - 0
          - e8f769d86459
        E06:
          lines:
          - 1185
          - 1185
          five:
          - 960
          - 1
          - 0
          - 0
          - 2b4d8a212381
        E07:
          lines:
          - 1186
          - 1186
          five:
          - 1002
          - 1
          - 0
          - 0
          - a38e916e78ae
        E08:
          lines:
          - 1187
          - 1187
          five:
          - 950
          - 1
          - 0
          - 0
          - b70f3d9ca9f7
        E09:
          lines:
          - 1188
          - 1188
          five:
          - 856
          - 1
          - 0
          - 0
          - 3c37b1c2a5bd
        E10:
          lines:
          - 1189
          - 1189
          five:
          - 1694
          - 1
          - 0
          - 0
          - 90e3a32bbdd8
        E11:
          lines:
          - 1190
          - 1190
          five:
          - 1265
          - 1
          - 0
          - 0
          - ddcc1dd7799b
        E12:
          lines:
          - 1191
          - 1191
          five:
          - 1885
          - 1
          - 0
          - 0
          - ff26a43628ec
      C04:
        E01:
          lines:
          - 1206
          - 1206
          five:
          - 1766
          - 1
          - 0
          - 0
          - 434d86db2a33
        E02:
          lines:
          - 1207
          - 1207
          five:
          - 926
          - 1
          - 0
          - 0
          - 5cd044584a16
        E03:
          lines:
          - 1208
          - 1208
          five:
          - 2072
          - 1
          - 0
          - 0
          - 0987d92d9260
        E04:
          lines:
          - 1209
          - 1209
          five:
          - 1978
          - 1
          - 0
          - 0
          - 544cf940c79b
        E05:
          lines:
          - 1210
          - 1210
          five:
          - 660
          - 1
          - 0
          - 0
          - 6b7939a8f20d
        E06:
          lines:
          - 1211
          - 1211
          five:
          - 1086
          - 1
          - 0
          - 0
          - 82cdf679df53
        E07:
          lines:
          - 1212
          - 1212
          five:
          - 1076
          - 1
          - 0
          - 0
          - 1756fba44d6c
        E08:
          lines:
          - 1213
          - 1213
          five:
          - 1100
          - 1
          - 0
          - 0
          - 4199ca0ed218
        E09:
          lines:
          - 1214
          - 1214
          five:
          - 884
          - 1
          - 0
          - 0
          - 298222a686f9
        E10:
          lines:
          - 1215
          - 1215
          five:
          - 1698
          - 1
          - 0
          - 0
          - a096c26a75d2
        E11:
          lines:
          - 1216
          - 1216
          five:
          - 1267
          - 1
          - 0
          - 0
          - b4a77e8f4dc1
        E12:
          lines:
          - 1217
          - 1217
          five:
          - 1897
          - 1
          - 0
          - 0
          - 000869e6165e
      C10:
        E01:
          lines:
          - 1284
          - 1284
          five:
          - 1766
          - 1
          - 0
          - 0
          - 8972133db017
        E02:
          lines:
          - 1285
          - 1285
          five:
          - 926
          - 1
          - 0
          - 0
          - 3b0d01786819
        E03:
          lines:
          - 1286
          - 1286
          five:
          - 1966
          - 1
          - 0
          - 0
          - 332891d0db1a
        E04:
          lines:
          - 1287
          - 1287
          five:
          - 1135
          - 1
          - 0
          - 0
          - d8a280f92559
        E05:
          lines:
          - 1288
          - 1288
          five:
          - 613
          - 1
          - 0
          - 0
          - d189a36c6322
        E06:
          lines:
          - 1289
          - 1289
          five:
          - 914
          - 1
          - 0
          - 0
          - cb485d7ccca4
        E07:
          lines:
          - 1290
          - 1290
          five:
          - 1038
          - 1
          - 0
          - 0
          - 9782ba8c6d16
        E08:
          lines:
          - 1291
          - 1291
          five:
          - 970
          - 1
          - 0
          - 0
          - 793e056608c4
        E09:
          lines:
          - 1292
          - 1292
          five:
          - 615
          - 1
          - 0
          - 0
          - c3048d1ff8e7
        E10:
          lines:
          - 1293
          - 1293
          five:
          - 1698
          - 1
          - 0
          - 0
          - a6c0bed001a3
        E11:
          lines:
          - 1294
          - 1294
          five:
          - 717
          - 1
          - 0
          - 0
          - 0cf628674070
        E12:
          lines:
          - 1295
          - 1295
          five:
          - 664
          - 1
          - 0
          - 0
          - 1959c363154d
      C18:
        E01:
          lines:
          - 1388
          - 1388
          five:
          - 1766
          - 1
          - 0
          - 0
          - a1a1661b6ca1
        E02:
          lines:
          - 1389
          - 1389
          five:
          - 926
          - 1
          - 0
          - 0
          - 503f3e1a566e
        E03:
          lines:
          - 1390
          - 1390
          five:
          - 2072
          - 1
          - 0
          - 0
          - 0dd139dd32c0
        E04:
          lines:
          - 1391
          - 1391
          five:
          - 1978
          - 1
          - 0
          - 0
          - 1eef6cdeb528
        E05:
          lines:
          - 1392
          - 1392
          five:
          - 666
          - 1
          - 0
          - 0
          - 666ec6600248
        E06:
          lines:
          - 1393
          - 1393
          five:
          - 1086
          - 1
          - 0
          - 0
          - 3e8299212341
        E07:
          lines:
          - 1394
          - 1394
          five:
          - 698
          - 1
          - 0
          - 0
          - b0237fea4349
        E08:
          lines:
          - 1395
          - 1395
          five:
          - 1017
          - 1
          - 0
          - 0
          - 34e2aa93b818
        E09:
          lines:
          - 1396
          - 1396
          five:
          - 846
          - 1
          - 0
          - 0
          - df26433f5d42
        E10:
          lines:
          - 1397
          - 1397
          five:
          - 1698
          - 1
          - 0
          - 0
          - 6d2d9acfb725
        E11:
          lines:
          - 1398
          - 1398
          five:
          - 1267
          - 1
          - 0
          - 0
          - 63f450727bef
        E12:
          lines:
          - 1399
          - 1399
          five:
          - 1721
          - 1
          - 0
          - 0
          - d8e27ee941dd
  B:
    name: kernel-pcie-resizable-bar-sizes-paths.dot
    edition:
      blob: 67d181cb39eb
      five:
      - 327774
      - 1384
      - 0
      - 0
      - 115d9f2d30f1
      last:
        lines:
        - 1384
        - 1384
        five:
        - 2
        - 1
        - 0
        - 0
        - 412ca345ccf7
    signed_by: MYOS2-LEAD-002-CODEX-EXEC-109
    sign_at: '2026-12-28T01:05:03.418728+08:00'
    item_path: DOT attributes
    edge_definitions:
      E01:
        lines:
        - 1155
        - 1155
        five:
        - 280
        - 1
        - 0
        - 0
        - 0e8580a26288
      E02:
        lines:
        - 1174
        - 1174
        five:
        - 214
        - 1
        - 0
        - 0
        - cff973b7dc87
      E03:
        lines:
        - 1193
        - 1193
        five:
        - 286
        - 1
        - 0
        - 0
        - b28d5699255c
      E04:
        lines:
        - 1212
        - 1212
        five:
        - 316
        - 1
        - 0
        - 0
        - b8dbd2d32231
      E05:
        lines:
        - 1231
        - 1231
        five:
        - 215
        - 1
        - 0
        - 0
        - 5acfa0cc032e
      E06:
        lines:
        - 1250
        - 1250
        five:
        - 298
        - 1
        - 0
        - 0
        - 7b8f33f50ebe
      E07:
        lines:
        - 1269
        - 1269
        five:
        - 266
        - 1
        - 0
        - 0
        - ebdf7125c65a
      E08:
        lines:
        - 1288
        - 1288
        five:
        - 290
        - 1
        - 0
        - 0
        - 8c458445f816
      E09:
        lines:
        - 1307
        - 1307
        five:
        - 218
        - 1
        - 0
        - 0
        - dcb82b2bf03d
      E10:
        lines:
        - 1326
        - 1326
        five:
        - 273
        - 1
        - 0
        - 0
        - 7c3955aea2a1
      E11:
        lines:
        - 1345
        - 1345
        five:
        - 325
        - 1
        - 0
        - 0
        - be20d396db45
      E12:
        lines:
        - 1364
        - 1364
        five:
        - 253
        - 1
        - 0
        - 0
        - 642f2aba3a8b
    cell_collection:
      full:
      - 216
      - 158
      - 58
      - 158
      sample:
      - 48
      - 38
      - 10
      - 38
      cases:
        C01:
        - 12
        - 12
        - 0
        - 12
        C02:
        - 12
        - 12
        - 0
        - 12
        C03:
        - 12
        - 12
        - 0
        - 12
        C04:
        - 12
        - 12
        - 0
        - 12
        C05:
        - 12
        - 12
        - 0
        - 12
        C06:
        - 12
        - 12
        - 0
        - 12
        C07:
        - 12
        - 10
        - 2
        - 10
        C08:
        - 12
        - 10
        - 2
        - 10
        C09:
        - 12
        - 10
        - 2
        - 10
        C10:
        - 12
        - 6
        - 6
        - 6
        C11:
        - 12
        - 4
        - 8
        - 4
        C12:
        - 12
        - 3
        - 9
        - 3
        C13:
        - 12
        - 2
        - 10
        - 2
        C14:
        - 12
        - 9
        - 3
        - 9
        C15:
        - 12
        - 9
        - 3
        - 9
        C16:
        - 12
        - 6
        - 6
        - 6
        C17:
        - 12
        - 9
        - 3
        - 9
        C18:
        - 12
        - 8
        - 4
        - 8
      edges:
        E01:
        - 18
        - 17
        - 1
        - 17
        E02:
        - 18
        - 16
        - 2
        - 16
        E03:
        - 18
        - 14
        - 4
        - 14
        E04:
        - 18
        - 13
        - 5
        - 13
        E05:
        - 18
        - 13
        - 5
        - 13
        E06:
        - 18
        - 12
        - 6
        - 12
        E07:
        - 18
        - 16
        - 2
        - 16
        E08:
        - 18
        - 12
        - 6
        - 12
        E09:
        - 18
        - 11
        - 7
        - 11
        E10:
        - 18
        - 17
        - 1
        - 17
        E11:
        - 18
        - 9
        - 9
        - 9
        E12:
        - 18
        - 8
        - 10
        - 8
    sample:
      C02:
        E01:
          lines:
          - 1157
          - 1157
          five:
          - 2031
          - 1
          - 0
          - 0
          - 07bc0dbc72a4
        E02:
          lines:
          - 1176
          - 1176
          five:
          - 1115
          - 1
          - 0
          - 0
          - c9a972dd331e
        E03:
          lines:
          - 1195
          - 1195
          five:
          - 2257
          - 1
          - 0
          - 0
          - 96c98713a3df
        E04:
          lines:
          - 1214
          - 1214
          five:
          - 2291
          - 1
          - 0
          - 0
          - e3a884d082a5
        E05:
          lines:
          - 1233
          - 1233
          five:
          - 773
          - 1
          - 0
          - 0
          - 8636455a061f
        E06:
          lines:
          - 1252
          - 1252
          five:
          - 1141
          - 1
          - 0
          - 0
          - b2edd7fcd2f1
        E07:
          lines:
          - 1271
          - 1271
          five:
          - 1183
          - 1
          - 0
          - 0
          - 476da25f101e
        E08:
          lines:
          - 1290
          - 1290
          five:
          - 1129
          - 1
          - 0
          - 0
          - c4cbbbe49210
        E09:
          lines:
          - 1309
          - 1309
          five:
          - 1033
          - 1
          - 0
          - 0
          - 49587e7c22b3
        E10:
          lines:
          - 1328
          - 1328
          five:
          - 1957
          - 1
          - 0
          - 0
          - e8fa0e4dab0a
        E11:
          lines:
          - 1347
          - 1347
          five:
          - 1526
          - 1
          - 0
          - 0
          - 5535326766b9
        E12:
          lines:
          - 1366
          - 1366
          five:
          - 2190
          - 1
          - 0
          - 0
          - 9ce081f4046e
      C04:
        E01:
          lines:
          - 1159
          - 1159
          five:
          - 2031
          - 1
          - 0
          - 0
          - e771d8bdf040
        E02:
          lines:
          - 1178
          - 1178
          five:
          - 1115
          - 1
          - 0
          - 0
          - b4e3bbc884f8
        E03:
          lines:
          - 1197
          - 1197
          five:
          - 2381
          - 1
          - 0
          - 0
          - cdc60e157118
        E04:
          lines:
          - 1216
          - 1216
          five:
          - 2299
          - 1
          - 0
          - 0
          - 5325fee376eb
        E05:
          lines:
          - 1235
          - 1235
          five:
          - 787
          - 1
          - 0
          - 0
          - 35527fdf854e
        E06:
          lines:
          - 1254
          - 1254
          five:
          - 1267
          - 1
          - 0
          - 0
          - 5e83ce25bb42
        E07:
          lines:
          - 1273
          - 1273
          five:
          - 1257
          - 1
          - 0
          - 0
          - 0039d14b08f0
        E08:
          lines:
          - 1292
          - 1292
          five:
          - 1279
          - 1
          - 0
          - 0
          - ab4dee6c00c9
        E09:
          lines:
          - 1311
          - 1311
          five:
          - 1061
          - 1
          - 0
          - 0
          - 431e25706a36
        E10:
          lines:
          - 1330
          - 1330
          five:
          - 1961
          - 1
          - 0
          - 0
          - 5ab0e1cf684e
        E11:
          lines:
          - 1349
          - 1349
          five:
          - 1528
          - 1
          - 0
          - 0
          - df632e144ac1
        E12:
          lines:
          - 1368
          - 1368
          five:
          - 2202
          - 1
          - 0
          - 0
          - b9dc583cd009
      C10:
        E01:
          lines:
          - 1165
          - 1165
          five:
          - 2031
          - 1
          - 0
          - 0
          - 08c559c7c99b
        E02:
          lines:
          - 1184
          - 1184
          five:
          - 1115
          - 1
          - 0
          - 0
          - 5e33159f619e
        E03:
          lines:
          - 1203
          - 1203
          five:
          - 2275
          - 1
          - 0
          - 0
          - a6ce197a4da7
        E04:
          lines:
          - 1222
          - 1222
          five:
          - 1336
          - 1
          - 0
          - 0
          - 537a9fe63774
        E05:
          lines:
          - 1241
          - 1241
          five:
          - 728
          - 1
          - 0
          - 0
          - 3d88eadd60b4
        E06:
          lines:
          - 1260
          - 1260
          five:
          - 1079
          - 1
          - 0
          - 0
          - 35bbda517e93
        E07:
          lines:
          - 1279
          - 1279
          five:
          - 1219
          - 1
          - 0
          - 0
          - 9402cffaa055
        E08:
          lines:
          - 1298
          - 1298
          five:
          - 1149
          - 1
          - 0
          - 0
          - ac1c941c0b92
        E09:
          lines:
          - 1317
          - 1317
          five:
          - 732
          - 1
          - 0
          - 0
          - d7ed3fd7c3c3
        E10:
          lines:
          - 1336
          - 1336
          five:
          - 1961
          - 1
          - 0
          - 0
          - e991f15241ea
        E11:
          lines:
          - 1355
          - 1355
          five:
          - 846
          - 1
          - 0
          - 0
          - bbdc2e066971
        E12:
          lines:
          - 1374
          - 1374
          five:
          - 777
          - 1
          - 0
          - 0
          - 08c13cd0e4b6
      C18:
        E01:
          lines:
          - 1173
          - 1173
          five:
          - 2032
          - 1
          - 0
          - 0
          - 294f058f2a2e
        E02:
          lines:
          - 1192
          - 1192
          five:
          - 1116
          - 1
          - 0
          - 0
          - ef9c14de9675
        E03:
          lines:
          - 1211
          - 1211
          five:
          - 2382
          - 1
          - 0
          - 0
          - 90e56e8bc09e
        E04:
          lines:
          - 1230
          - 1230
          five:
          - 2300
          - 1
          - 0
          - 0
          - f6899b5a42c4
        E05:
          lines:
          - 1249
          - 1249
          five:
          - 794
          - 1
          - 0
          - 0
          - af14078f8402
        E06:
          lines:
          - 1268
          - 1268
          five:
          - 1268
          - 1
          - 0
          - 0
          - fb1df13bc529
        E07:
          lines:
          - 1287
          - 1287
          five:
          - 814
          - 1
          - 0
          - 0
          - 3b718c1bd534
        E08:
          lines:
          - 1306
          - 1306
          five:
          - 1181
          - 1
          - 0
          - 0
          - be9f69ea1802
        E09:
          lines:
          - 1325
          - 1325
          five:
          - 1012
          - 1
          - 0
          - 0
          - 8427184413df
        E10:
          lines:
          - 1344
          - 1344
          five:
          - 1962
          - 1
          - 0
          - 0
          - 1dd29f10b816
        E11:
          lines:
          - 1363
          - 1363
          five:
          - 1529
          - 1
          - 0
          - 0
          - af8329c3202b
        E12:
          lines:
          - 1382
          - 1382
          five:
          - 1997
          - 1
          - 0
          - 0
          - 3306dea02838
sample:
  native:
    ordinal: 620
    physical: 621
    utc: '2026-12-27T17:20:23.363Z'
    sha256_short12: 811f4309c4f1
  short12: 49c9a245c106
  stage: M
  graphs:
    A:
      file: facts-and-boundaries.yaml
      blob: d4a0faf71714
      five:
      - 282372
      - 1400
      - 0
      - 0
      - 34642ebe16b4
      last:
        lines:
        - 1400
        - 1400
        five:
        - 628
        - 1
        - 0
        - 0
        - 7c2afd201cf2
      signed_at: '2026-12-28T01:04:59.561957+08:00'
    B:
      file: kernel-pcie-resizable-bar-sizes-paths.dot
      blob: 67d181cb39eb
      five:
      - 327774
      - 1384
      - 0
      - 0
      - 115d9f2d30f1
      last:
        lines:
        - 1384
        - 1384
        five:
        - 2
        - 1
        - 0
        - 0
        - 412ca345ccf7
      signed_at: '2026-12-28T01:05:03.418728+08:00'
  counts:
    A:
    - 48
    - 38
    - 10
    - 38
    B:
    - 48
    - 38
    - 10
    - 38
  sample_cases:
  - C02
  - C04
  - C10
  - C18
  records:
    A:
    - case: C02
      edge: E01
      key: /cells/C02/E01
      site:
        lines:
        - 1180
        - 1180
        five:
        - 1766
        - 1
        - 0
        - 0
        - 8824ba716fdd
      definition:
        lines:
        - 1153
        - 1153
        five:
        - 216
        - 1
        - 0
        - 0
        - 179f2c4a9bda
      direction:
      - H
      - header
      result:
      - 21
      - 1
      - 672
      stop: null
      events: 1
      payload_short12: 8a09d6e2fe05
    - case: C02
      edge: E02
      key: /cells/C02/E02
      site:
        lines:
        - 1181
        - 1181
        five:
        - 926
        - 1
        - 0
        - 0
        - 7fb4260340a4
      definition:
        lines:
        - 1154
        - 1154
        five:
        - 155
        - 1
        - 0
        - 0
        - 9331e490a1e3
      direction:
      - header
      - base
      result: 384
      stop: null
      events: 1
      payload_short12: 0d9970adec10
    - case: C02
      edge: E03
      key: /cells/C02/E03
      site:
        lines:
        - 1182
        - 1182
        five:
        - 1948
        - 1
        - 0
        - 0
        - 9706dce17557
      definition:
        lines:
        - 1155
        - 1155
        five:
        - 218
        - 1
        - 0
        - 0
        - f0caf5daf1ae
      direction:
      - base
      - supported
      result:
      - 0
      - []
      stop: null
      events: 1
      payload_short12: 45010ed18d5d
    - case: C02
      edge: E04
      key: /cells/C02/E04
      site:
        lines:
        - 1183
        - 1183
        five:
        - 1970
        - 1
        - 0
        - 0
        - 984ab2d8b311
      definition:
        lines:
        - 1156
        - 1156
        five:
        - 240
        - 1
        - 0
        - 0
        - bf25885677a7
      direction:
      - base
      - control
      result:
      - 0
      - 0
      - 0
      stop: null
      events: 1
      payload_short12: 1e00946694a6
    - case: C02
      edge: E05
      key: /cells/C02/E05
      site:
        lines:
        - 1184
        - 1184
        five:
        - 646
        - 1
        - 0
        - 0
        - e8f769d86459
      definition:
        lines:
        - 1157
        - 1157
        five:
        - 144
        - 1
        - 0
        - 0
        - e1c896d49c84
      direction:
      - control
      - current_bytes
      result: 1048576
      stop: null
      events: 1
      payload_short12: d0e7a94d8f20
    - case: C02
      edge: E06
      key: /cells/C02/E06
      site:
        lines:
        - 1185
        - 1185
        five:
        - 960
        - 1
        - 0
        - 0
        - 2b4d8a212381
      definition:
        lines:
        - 1158
        - 1158
        five:
        - 218
        - 1
        - 0
        - 0
        - 6a46ce4b6d3f
      direction:
      - supported
      - current_membership
      result: CLEAR
      stop: null
      events: 1
      payload_short12: 632752b97bdc
    - case: C02
      edge: E07
      key: /cells/C02/E07
      site:
        lines:
        - 1186
        - 1186
        five:
        - 1002
        - 1
        - 0
        - 0
        - a38e916e78ae
      definition:
        lines:
        - 1159
        - 1159
        five:
        - 203
        - 1
        - 0
        - 0
        - ed35747bf1bd
      direction:
      - req
      - requested
      result:
      - 1
      - 0
      stop: null
      events: 1
      payload_short12: fe1ecf4d0b5b
    - case: C02
      edge: E08
      key: /cells/C02/E08
      site:
        lines:
        - 1187
        - 1187
        five:
        - 950
        - 1
        - 0
        - 0
        - b70f3d9ca9f7
      definition:
        lines:
        - 1160
        - 1160
        five:
        - 212
        - 1
        - 0
        - 0
        - 45bde0b3d4de
      direction:
      - supported
      - request_membership
      result: CLEAR
      stop: null
      events: 1
      payload_short12: 2f1c5aef56ec
    - case: C02
      edge: E09
      key: /cells/C02/E09
      site:
        lines:
        - 1188
        - 1188
        five:
        - 856
        - 1
        - 0
        - 0
        - 3c37b1c2a5bd
      definition:
        lines:
        - 1161
        - 1161
        five:
        - 147
        - 1
        - 0
        - 0
        - 13063fdbe931
      direction:
      - control
      - codes_equal
      result: true
      stop: null
      events: 1
      payload_short12: f9a7c308718c
    - case: C02
      edge: E10
      key: /cells/C02/E10
      site:
        lines:
        - 1189
        - 1189
        five:
        - 1694
        - 1
        - 0
        - 0
        - 90e3a32bbdd8
      definition:
        lines:
        - 1162
        - 1162
        five:
        - 209
        - 1
        - 0
        - 0
        - 0278851e4c47
      direction:
      - Y
      - layout
      result:
      - 0
      - 6
      stop: null
      events: 1
      payload_short12: 6c0cc08933fc
    - case: C02
      edge: E11
      key: /cells/C02/E11
      site:
        lines:
        - 1190
        - 1190
        five:
        - 1265
        - 1
        - 0
        - 0
        - ddcc1dd7799b
      definition:
        lines:
        - 1163
        - 1163
        five:
        - 249
        - 1
        - 0
        - 0
        - a596d6ed4611
      direction:
      - control
      - slot
      result:
      - F0
      - 16
      stop: null
      events: 1
      payload_short12: 9aada69b2fcb
    - case: C02
      edge: E12
      key: /cells/C02/E12
      site:
        lines:
        - 1191
        - 1191
        five:
        - 1885
        - 1
        - 0
        - 0
        - ff26a43628ec
      definition:
        lines:
        - 1164
        - 1164
        five:
        - 196
        - 1
        - 0
        - 0
        - 357ffbd7b6f2
      direction:
      - slot
      - word
      result: 0
      stop: null
      events: 1
      payload_short12: 0d579581e397
    - case: C04
      edge: E01
      key: /cells/C04/E01
      site:
        lines:
        - 1206
        - 1206
        five:
        - 1766
        - 1
        - 0
        - 0
        - 434d86db2a33
      definition:
        lines:
        - 1153
        - 1153
        five:
        - 216
        - 1
        - 0
        - 0
        - 179f2c4a9bda
      direction:
      - H
      - header
      result:
      - 21
      - 1
      - 672
      stop: null
      events: 1
      payload_short12: 8e4dc616654f
    - case: C04
      edge: E02
      key: /cells/C04/E02
      site:
        lines:
        - 1207
        - 1207
        five:
        - 926
        - 1
        - 0
        - 0
        - 5cd044584a16
      definition:
        lines:
        - 1154
        - 1154
        five:
        - 155
        - 1
        - 0
        - 0
        - 9331e490a1e3
      direction:
      - header
      - base
      result: 384
      stop: null
      events: 1
      payload_short12: 5844b1bb5708
    - case: C04
      edge: E03
      key: /cells/C04/E03
      site:
        lines:
        - 1208
        - 1208
        five:
        - 2072
        - 1
        - 0
        - 0
        - 0987d92d9260
      definition:
        lines:
        - 1155
        - 1155
        five:
        - 218
        - 1
        - 0
        - 0
        - f0caf5daf1ae
      direction:
      - base
      - supported
      result:
      - 1048575
      - - 0
        - 1
        - 2
        - 3
        - 4
        - 5
        - 6
        - 7
        - 8
        - 9
        - 10
        - 11
        - 12
        - 13
        - 14
        - 15
        - 16
        - 17
        - 18
        - 19
      stop: null
      events: 1
      payload_short12: ae871ca6bb7d
    - case: C04
      edge: E04
      key: /cells/C04/E04
      site:
        lines:
        - 1209
        - 1209
        five:
        - 1978
        - 1
        - 0
        - 0
        - 544cf940c79b
      definition:
        lines:
        - 1156
        - 1156
        five:
        - 240
        - 1
        - 0
        - 0
        - bf25885677a7
      direction:
      - base
      - control
      result:
      - 0
      - 3
      - 20
      stop: null
      events: 1
      payload_short12: f021fb929e9f
    - case: C04
      edge: E05
      key: /cells/C04/E05
      site:
        lines:
        - 1210
        - 1210
        five:
        - 660
        - 1
        - 0
        - 0
        - 6b7939a8f20d
      definition:
        lines:
        - 1157
        - 1157
        five:
        - 144
        - 1
        - 0
        - 0
        - e1c896d49c84
      direction:
      - control
      - current_bytes
      result: 1099511627776
      stop: null
      events: 1
      payload_short12: a9fc15089034
    - case: C04
      edge: E06
      key: /cells/C04/E06
      site:
        lines:
        - 1211
        - 1211
        five:
        - 1086
        - 1
        - 0
        - 0
        - 82cdf679df53
      definition:
        lines:
        - 1158
        - 1158
        five:
        - 218
        - 1
        - 0
        - 0
        - 6a46ce4b6d3f
      direction:
      - supported
      - current_membership
      result: OUTSIDE_MASK
      stop: null
      events: 1
      payload_short12: 23a98c2dacd0
    - case: C04
      edge: E07
      key: /cells/C04/E07
      site:
        lines:
        - 1212
        - 1212
        five:
        - 1076
        - 1
        - 0
        - 0
        - 1756fba44d6c
      definition:
        lines:
        - 1159
        - 1159
        five:
        - 203
        - 1
        - 0
        - 0
        - ed35747bf1bd
      direction:
      - req
      - requested
      result:
      - 1099511627776
      - 20
      stop: null
      events: 1
      payload_short12: 98279824cfd1
    - case: C04
      edge: E08
      key: /cells/C04/E08
      site:
        lines:
        - 1213
        - 1213
        five:
        - 1100
        - 1
        - 0
        - 0
        - 4199ca0ed218
      definition:
        lines:
        - 1160
        - 1160
        five:
        - 212
        - 1
        - 0
        - 0
        - 45bde0b3d4de
      direction:
      - supported
      - request_membership
      result: OUTSIDE_MASK
      stop: null
      events: 1
      payload_short12: ee2cc4bd5c8b
    - case: C04
      edge: E09
      key: /cells/C04/E09
      site:
        lines:
        - 1214
        - 1214
        five:
        - 884
        - 1
        - 0
        - 0
        - 298222a686f9
      definition:
        lines:
        - 1161
        - 1161
        five:
        - 147
        - 1
        - 0
        - 0
        - 13063fdbe931
      direction:
      - control
      - codes_equal
      result: true
      stop: null
      events: 1
      payload_short12: 33f4168ced5c
    - case: C04
      edge: E10
      key: /cells/C04/E10
      site:
        lines:
        - 1215
        - 1215
        five:
        - 1698
        - 1
        - 0
        - 0
        - a096c26a75d2
      definition:
        lines:
        - 1162
        - 1162
        five:
        - 209
        - 1
        - 0
        - 0
        - 0278851e4c47
      direction:
      - Y
      - layout
      result:
      - 0
      - 6
      stop: null
      events: 1
      payload_short12: 45344b05bef0
    - case: C04
      edge: E11
      key: /cells/C04/E11
      site:
        lines:
        - 1216
        - 1216
        five:
        - 1267
        - 1
        - 0
        - 0
        - b4a77e8f4dc1
      definition:
        lines:
        - 1163
        - 1163
        five:
        - 249
        - 1
        - 0
        - 0
        - a596d6ed4611
      direction:
      - control
      - slot
      result:
      - F0
      - 16
      stop: null
      events: 1
      payload_short12: c2bd7b16fa13
    - case: C04
      edge: E12
      key: /cells/C04/E12
      site:
        lines:
        - 1217
        - 1217
        five:
        - 1897
        - 1
        - 0
        - 0
        - 000869e6165e
      definition:
        lines:
        - 1164
        - 1164
        five:
        - 196
        - 1
        - 0
        - 0
        - 357ffbd7b6f2
      direction:
      - slot
      - word
      result: 4100
      stop: null
      events: 1
      payload_short12: 786663628eaf
    - case: C10
      edge: E01
      key: /cells/C10/E01
      site:
        lines:
        - 1284
        - 1284
        five:
        - 1766
        - 1
        - 0
        - 0
        - 8972133db017
      definition:
        lines:
        - 1153
        - 1153
        five:
        - 216
        - 1
        - 0
        - 0
        - 179f2c4a9bda
      direction:
      - H
      - header
      result:
      - 21
      - 1
      - 672
      stop: null
      events: 1
      payload_short12: f7469f985637
    - case: C10
      edge: E02
      key: /cells/C10/E02
      site:
        lines:
        - 1285
        - 1285
        five:
        - 926
        - 1
        - 0
        - 0
        - 3b0d01786819
      definition:
        lines:
        - 1154
        - 1154
        five:
        - 155
        - 1
        - 0
        - 0
        - 9331e490a1e3
      direction:
      - header
      - base
      result: 384
      stop: null
      events: 1
      payload_short12: ecd421fb9656
    - case: C10
      edge: E03
      key: /cells/C10/E03
      site:
        lines:
        - 1286
        - 1286
        five:
        - 1966
        - 1
        - 0
        - 0
        - 332891d0db1a
      definition:
        lines:
        - 1155
        - 1155
        five:
        - 218
        - 1
        - 0
        - 0
        - f0caf5daf1ae
      direction:
      - base
      - supported
      result:
      - 69
      - - 0
        - 2
        - 6
      stop: null
      events: 1
      payload_short12: 77770d59937b
    - case: C10
      edge: E04
      key: /cells/C10/E04
      site:
        lines:
        - 1287
        - 1287
        five:
        - 1135
        - 1
        - 0
        - 0
        - d8a280f92559
      definition:
        lines:
        - 1156
        - 1156
        five:
        - 240
        - 1
        - 0
        - 0
        - bf25885677a7
      direction:
      - base
      - control
      result: null
      stop:
        check: T.width
        cause: TRUNCATED_SCALAR
        earliest_origin:
          edge: E04
          check: T.width
          cause: TRUNCATED_SCALAR
          function: F0
      events: 0
      payload_short12: 4789bad2b98b
    - case: C10
      edge: E05
      key: /cells/C10/E05
      site:
        lines:
        - 1288
        - 1288
        five:
        - 613
        - 1
        - 0
        - 0
        - d189a36c6322
      definition:
        lines:
        - 1157
        - 1157
        five:
        - 144
        - 1
        - 0
        - 0
        - e1c896d49c84
      direction:
      - control
      - current_bytes
      result: null
      stop:
        check: E04
        cause: REQUIRED_EDGE_ABSENT
        earliest_origin:
          edge: E04
          check: T.width
          cause: TRUNCATED_SCALAR
          function: F0
      events: 0
      payload_short12: 326c9a33cb52
    - case: C10
      edge: E06
      key: /cells/C10/E06
      site:
        lines:
        - 1289
        - 1289
        five:
        - 914
        - 1
        - 0
        - 0
        - cb485d7ccca4
      definition:
        lines:
        - 1158
        - 1158
        five:
        - 218
        - 1
        - 0
        - 0
        - 6a46ce4b6d3f
      direction:
      - supported
      - current_membership
      result: null
      stop:
        check: E04
        cause: REQUIRED_EDGE_ABSENT
        earliest_origin:
          edge: E04
          check: T.width
          cause: TRUNCATED_SCALAR
          function: F0
      events: 0
      payload_short12: 00871942557b
    - case: C10
      edge: E07
      key: /cells/C10/E07
      site:
        lines:
        - 1290
        - 1290
        five:
        - 1038
        - 1
        - 0
        - 0
        - 9782ba8c6d16
      definition:
        lines:
        - 1159
        - 1159
        five:
        - 203
        - 1
        - 0
        - 0
        - ed35747bf1bd
      direction:
      - req
      - requested
      result:
      - 4194304
      - 2
      stop: null
      events: 1
      payload_short12: 0fa43e2f97d3
    - case: C10
      edge: E08
      key: /cells/C10/E08
      site:
        lines:
        - 1291
        - 1291
        five:
        - 970
        - 1
        - 0
        - 0
        - 793e056608c4
      definition:
        lines:
        - 1160
        - 1160
        five:
        - 212
        - 1
        - 0
        - 0
        - 45bde0b3d4de
      direction:
      - supported
      - request_membership
      result: SET
      stop: null
      events: 1
      payload_short12: 089d3c06e13d
    - case: C10
      edge: E09
      key: /cells/C10/E09
      site:
        lines:
        - 1292
        - 1292
        five:
        - 615
        - 1
        - 0
        - 0
        - c3048d1ff8e7
      definition:
        lines:
        - 1161
        - 1161
        five:
        - 147
        - 1
        - 0
        - 0
        - 13063fdbe931
      direction:
      - control
      - codes_equal
      result: null
      stop:
        check: E04
        cause: REQUIRED_EDGE_ABSENT
        earliest_origin:
          edge: E04
          check: T.width
          cause: TRUNCATED_SCALAR
          function: F0
      events: 0
      payload_short12: 6aa51cb66dbc
    - case: C10
      edge: E10
      key: /cells/C10/E10
      site:
        lines:
        - 1293
        - 1293
        five:
        - 1698
        - 1
        - 0
        - 0
        - a6c0bed001a3
      definition:
        lines:
        - 1162
        - 1162
        five:
        - 209
        - 1
        - 0
        - 0
        - 0278851e4c47
      direction:
      - Y
      - layout
      result:
      - 0
      - 6
      stop: null
      events: 1
      payload_short12: d12ada8de389
    - case: C10
      edge: E11
      key: /cells/C10/E11
      site:
        lines:
        - 1294
        - 1294
        five:
        - 717
        - 1
        - 0
        - 0
        - 0cf628674070
      definition:
        lines:
        - 1163
        - 1163
        five:
        - 249
        - 1
        - 0
        - 0
        - a596d6ed4611
      direction:
      - control
      - slot
      result: null
      stop:
        check: E04
        cause: REQUIRED_EDGE_ABSENT
        earliest_origin:
          edge: E04
          check: T.width
          cause: TRUNCATED_SCALAR
          function: F0
      events: 0
      payload_short12: 2c166438ae6b
    - case: C10
      edge: E12
      key: /cells/C10/E12
      site:
        lines:
        - 1295
        - 1295
        five:
        - 664
        - 1
        - 0
        - 0
        - 1959c363154d
      definition:
        lines:
        - 1164
        - 1164
        five:
        - 196
        - 1
        - 0
        - 0
        - 357ffbd7b6f2
      direction:
      - slot
      - word
      result: null
      stop:
        check: E11
        cause: REQUIRED_EDGE_ABSENT
        earliest_origin:
          edge: E04
          check: T.width
          cause: TRUNCATED_SCALAR
          function: F0
      events: 0
      payload_short12: 325ed243c6b7
    - case: C18
      edge: E01
      key: /cells/C18/E01
      site:
        lines:
        - 1388
        - 1388
        five:
        - 1766
        - 1
        - 0
        - 0
        - a1a1661b6ca1
      definition:
        lines:
        - 1153
        - 1153
        five:
        - 216
        - 1
        - 0
        - 0
        - 179f2c4a9bda
      direction:
      - H
      - header
      result:
      - 21
      - 1
      - 672
      stop: null
      events: 1
      payload_short12: 21241d9d483d
    - case: C18
      edge: E02
      key: /cells/C18/E02
      site:
        lines:
        - 1389
        - 1389
        five:
        - 926
        - 1
        - 0
        - 0
        - 503f3e1a566e
      definition:
        lines:
        - 1154
        - 1154
        five:
        - 155
        - 1
        - 0
        - 0
        - 9331e490a1e3
      direction:
      - header
      - base
      result: 768
      stop: null
      events: 1
      payload_short12: ba140353ad3d
    - case: C18
      edge: E03
      key: /cells/C18/E03
      site:
        lines:
        - 1390
        - 1390
        five:
        - 2072
        - 1
        - 0
        - 0
        - 0dd139dd32c0
      definition:
        lines:
        - 1155
        - 1155
        five:
        - 218
        - 1
        - 0
        - 0
        - f0caf5daf1ae
      direction:
      - base
      - supported
      result:
      - 1048575
      - - 0
        - 1
        - 2
        - 3
        - 4
        - 5
        - 6
        - 7
        - 8
        - 9
        - 10
        - 11
        - 12
        - 13
        - 14
        - 15
        - 16
        - 17
        - 18
        - 19
      stop: null
      events: 1
      payload_short12: 298bf075860b
    - case: C18
      edge: E04
      key: /cells/C18/E04
      site:
        lines:
        - 1391
        - 1391
        five:
        - 1978
        - 1
        - 0
        - 0
        - 1eef6cdeb528
      definition:
        lines:
        - 1156
        - 1156
        five:
        - 240
        - 1
        - 0
        - 0
        - bf25885677a7
      direction:
      - base
      - control
      result:
      - 4
      - 7
      - 31
      stop: null
      events: 1
      payload_short12: 9fb67d6b8dbb
    - case: C18
      edge: E05
      key: /cells/C18/E05
      site:
        lines:
        - 1392
        - 1392
        five:
        - 666
        - 1
        - 0
        - 0
        - 666ec6600248
      definition:
        lines:
        - 1157
        - 1157
        five:
        - 144
        - 1
        - 0
        - 0
        - e1c896d49c84
      direction:
      - control
      - current_bytes
      result: 2251799813685248
      stop: null
      events: 1
      payload_short12: f8bfa943520d
    - case: C18
      edge: E06
      key: /cells/C18/E06
      site:
        lines:
        - 1393
        - 1393
        five:
        - 1086
        - 1
        - 0
        - 0
        - 3e8299212341
      definition:
        lines:
        - 1158
        - 1158
        five:
        - 218
        - 1
        - 0
        - 0
        - 6a46ce4b6d3f
      direction:
      - supported
      - current_membership
      result: OUTSIDE_MASK
      stop: null
      events: 1
      payload_short12: 28e2c3549c05
    - case: C18
      edge: E07
      key: /cells/C18/E07
      site:
        lines:
        - 1394
        - 1394
        five:
        - 698
        - 1
        - 0
        - 0
        - b0237fea4349
      definition:
        lines:
        - 1159
        - 1159
        five:
        - 203
        - 1
        - 0
        - 0
        - ed35747bf1bd
      direction:
      - req
      - requested
      result: null
      stop:
        check: req.present
        cause: REQUEST_WITNESS_MISSING
        earliest_origin:
          edge: E07
          check: req.present
          cause: REQUEST_WITNESS_MISSING
          function: F0
      events: 0
      payload_short12: 2aaaa6b86b3e
    - case: C18
      edge: E08
      key: /cells/C18/E08
      site:
        lines:
        - 1395
        - 1395
        five:
        - 1017
        - 1
        - 0
        - 0
        - 34e2aa93b818
      definition:
        lines:
        - 1160
        - 1160
        five:
        - 212
        - 1
        - 0
        - 0
        - 45bde0b3d4de
      direction:
      - supported
      - request_membership
      result: null
      stop:
        check: E07
        cause: REQUIRED_EDGE_ABSENT
        earliest_origin:
          edge: E07
          check: req.present
          cause: REQUEST_WITNESS_MISSING
          function: F0
      events: 0
      payload_short12: a8f458dc7702
    - case: C18
      edge: E09
      key: /cells/C18/E09
      site:
        lines:
        - 1396
        - 1396
        five:
        - 846
        - 1
        - 0
        - 0
        - df26433f5d42
      definition:
        lines:
        - 1161
        - 1161
        five:
        - 147
        - 1
        - 0
        - 0
        - 13063fdbe931
      direction:
      - control
      - codes_equal
      result: null
      stop:
        check: E07
        cause: REQUIRED_EDGE_ABSENT
        earliest_origin:
          edge: E07
          check: req.present
          cause: REQUEST_WITNESS_MISSING
          function: F0
      events: 0
      payload_short12: 37862ef897d7
    - case: C18
      edge: E10
      key: /cells/C18/E10
      site:
        lines:
        - 1397
        - 1397
        five:
        - 1698
        - 1
        - 0
        - 0
        - 6d2d9acfb725
      definition:
        lines:
        - 1162
        - 1162
        five:
        - 209
        - 1
        - 0
        - 0
        - 0278851e4c47
      direction:
      - Y
      - layout
      result:
      - 0
      - 6
      stop: null
      events: 1
      payload_short12: de4f582f93b0
    - case: C18
      edge: E11
      key: /cells/C18/E11
      site:
        lines:
        - 1398
        - 1398
        five:
        - 1267
        - 1
        - 0
        - 0
        - 63f450727bef
      definition:
        lines:
        - 1163
        - 1163
        five:
        - 249
        - 1
        - 0
        - 0
        - a596d6ed4611
      direction:
      - control
      - slot
      result:
      - F0
      - 32
      stop: null
      events: 1
      payload_short12: 89887715fbe8
    - case: C18
      edge: E12
      key: /cells/C18/E12
      site:
        lines:
        - 1399
        - 1399
        five:
        - 1721
        - 1
        - 0
        - 0
        - d8e27ee941dd
      definition:
        lines:
        - 1164
        - 1164
        five:
        - 196
        - 1
        - 0
        - 0
        - 357ffbd7b6f2
      direction:
      - slot
      - word
      result: null
      stop:
        check: Z.present
        cause: SCALAR_WITNESS_MISSING
        earliest_origin:
          edge: E12
          check: Z.present
          cause: SCALAR_WITNESS_MISSING
          function: F0
      events: 0
      payload_short12: ab140ce41186
    B:
    - case: C02
      edge: E01
      key: E01/case_C02
      site:
        lines:
        - 1157
        - 1157
        five:
        - 2031
        - 1
        - 0
        - 0
        - 07bc0dbc72a4
      definition:
        lines:
        - 1155
        - 1155
        five:
        - 280
        - 1
        - 0
        - 0
        - 0e8580a26288
      direction:
      - H
      - header
      result:
      - 21
      - 1
      - 672
      stop: null
      events: 1
      payload_short12: 8a09d6e2fe05
    - case: C02
      edge: E02
      key: E02/case_C02
      site:
        lines:
        - 1176
        - 1176
        five:
        - 1115
        - 1
        - 0
        - 0
        - c9a972dd331e
      definition:
        lines:
        - 1174
        - 1174
        five:
        - 214
        - 1
        - 0
        - 0
        - cff973b7dc87
      direction:
      - header
      - base
      result: 384
      stop: null
      events: 1
      payload_short12: 0d9970adec10
    - case: C02
      edge: E03
      key: E03/case_C02
      site:
        lines:
        - 1195
        - 1195
        five:
        - 2257
        - 1
        - 0
        - 0
        - 96c98713a3df
      definition:
        lines:
        - 1193
        - 1193
        five:
        - 286
        - 1
        - 0
        - 0
        - b28d5699255c
      direction:
      - base
      - supported
      result:
      - 0
      - []
      stop: null
      events: 1
      payload_short12: 45010ed18d5d
    - case: C02
      edge: E04
      key: E04/case_C02
      site:
        lines:
        - 1214
        - 1214
        five:
        - 2291
        - 1
        - 0
        - 0
        - e3a884d082a5
      definition:
        lines:
        - 1212
        - 1212
        five:
        - 316
        - 1
        - 0
        - 0
        - b8dbd2d32231
      direction:
      - base
      - control
      result:
      - 0
      - 0
      - 0
      stop: null
      events: 1
      payload_short12: 1e00946694a6
    - case: C02
      edge: E05
      key: E05/case_C02
      site:
        lines:
        - 1233
        - 1233
        five:
        - 773
        - 1
        - 0
        - 0
        - 8636455a061f
      definition:
        lines:
        - 1231
        - 1231
        five:
        - 215
        - 1
        - 0
        - 0
        - 5acfa0cc032e
      direction:
      - control
      - current_bytes
      result: 1048576
      stop: null
      events: 1
      payload_short12: d0e7a94d8f20
    - case: C02
      edge: E06
      key: E06/case_C02
      site:
        lines:
        - 1252
        - 1252
        five:
        - 1141
        - 1
        - 0
        - 0
        - b2edd7fcd2f1
      definition:
        lines:
        - 1250
        - 1250
        five:
        - 298
        - 1
        - 0
        - 0
        - 7b8f33f50ebe
      direction:
      - supported
      - current_membership
      result: CLEAR
      stop: null
      events: 1
      payload_short12: 632752b97bdc
    - case: C02
      edge: E07
      key: E07/case_C02
      site:
        lines:
        - 1271
        - 1271
        five:
        - 1183
        - 1
        - 0
        - 0
        - 476da25f101e
      definition:
        lines:
        - 1269
        - 1269
        five:
        - 266
        - 1
        - 0
        - 0
        - ebdf7125c65a
      direction:
      - req
      - requested
      result:
      - 1
      - 0
      stop: null
      events: 1
      payload_short12: fe1ecf4d0b5b
    - case: C02
      edge: E08
      key: E08/case_C02
      site:
        lines:
        - 1290
        - 1290
        five:
        - 1129
        - 1
        - 0
        - 0
        - c4cbbbe49210
      definition:
        lines:
        - 1288
        - 1288
        five:
        - 290
        - 1
        - 0
        - 0
        - 8c458445f816
      direction:
      - supported
      - request_membership
      result: CLEAR
      stop: null
      events: 1
      payload_short12: 2f1c5aef56ec
    - case: C02
      edge: E09
      key: E09/case_C02
      site:
        lines:
        - 1309
        - 1309
        five:
        - 1033
        - 1
        - 0
        - 0
        - 49587e7c22b3
      definition:
        lines:
        - 1307
        - 1307
        five:
        - 218
        - 1
        - 0
        - 0
        - dcb82b2bf03d
      direction:
      - control
      - codes_equal
      result: true
      stop: null
      events: 1
      payload_short12: f9a7c308718c
    - case: C02
      edge: E10
      key: E10/case_C02
      site:
        lines:
        - 1328
        - 1328
        five:
        - 1957
        - 1
        - 0
        - 0
        - e8fa0e4dab0a
      definition:
        lines:
        - 1326
        - 1326
        five:
        - 273
        - 1
        - 0
        - 0
        - 7c3955aea2a1
      direction:
      - Y
      - layout
      result:
      - 0
      - 6
      stop: null
      events: 1
      payload_short12: 6c0cc08933fc
    - case: C02
      edge: E11
      key: E11/case_C02
      site:
        lines:
        - 1347
        - 1347
        five:
        - 1526
        - 1
        - 0
        - 0
        - 5535326766b9
      definition:
        lines:
        - 1345
        - 1345
        five:
        - 325
        - 1
        - 0
        - 0
        - be20d396db45
      direction:
      - control
      - slot
      result:
      - F0
      - 16
      stop: null
      events: 1
      payload_short12: 9aada69b2fcb
    - case: C02
      edge: E12
      key: E12/case_C02
      site:
        lines:
        - 1366
        - 1366
        five:
        - 2190
        - 1
        - 0
        - 0
        - 9ce081f4046e
      definition:
        lines:
        - 1364
        - 1364
        five:
        - 253
        - 1
        - 0
        - 0
        - 642f2aba3a8b
      direction:
      - slot
      - word
      result: 0
      stop: null
      events: 1
      payload_short12: 0d579581e397
    - case: C04
      edge: E01
      key: E01/case_C04
      site:
        lines:
        - 1159
        - 1159
        five:
        - 2031
        - 1
        - 0
        - 0
        - e771d8bdf040
      definition:
        lines:
        - 1155
        - 1155
        five:
        - 280
        - 1
        - 0
        - 0
        - 0e8580a26288
      direction:
      - H
      - header
      result:
      - 21
      - 1
      - 672
      stop: null
      events: 1
      payload_short12: 8e4dc616654f
    - case: C04
      edge: E02
      key: E02/case_C04
      site:
        lines:
        - 1178
        - 1178
        five:
        - 1115
        - 1
        - 0
        - 0
        - b4e3bbc884f8
      definition:
        lines:
        - 1174
        - 1174
        five:
        - 214
        - 1
        - 0
        - 0
        - cff973b7dc87
      direction:
      - header
      - base
      result: 384
      stop: null
      events: 1
      payload_short12: 5844b1bb5708
    - case: C04
      edge: E03
      key: E03/case_C04
      site:
        lines:
        - 1197
        - 1197
        five:
        - 2381
        - 1
        - 0
        - 0
        - cdc60e157118
      definition:
        lines:
        - 1193
        - 1193
        five:
        - 286
        - 1
        - 0
        - 0
        - b28d5699255c
      direction:
      - base
      - supported
      result:
      - 1048575
      - - 0
        - 1
        - 2
        - 3
        - 4
        - 5
        - 6
        - 7
        - 8
        - 9
        - 10
        - 11
        - 12
        - 13
        - 14
        - 15
        - 16
        - 17
        - 18
        - 19
      stop: null
      events: 1
      payload_short12: ae871ca6bb7d
    - case: C04
      edge: E04
      key: E04/case_C04
      site:
        lines:
        - 1216
        - 1216
        five:
        - 2299
        - 1
        - 0
        - 0
        - 5325fee376eb
      definition:
        lines:
        - 1212
        - 1212
        five:
        - 316
        - 1
        - 0
        - 0
        - b8dbd2d32231
      direction:
      - base
      - control
      result:
      - 0
      - 3
      - 20
      stop: null
      events: 1
      payload_short12: f021fb929e9f
    - case: C04
      edge: E05
      key: E05/case_C04
      site:
        lines:
        - 1235
        - 1235
        five:
        - 787
        - 1
        - 0
        - 0
        - 35527fdf854e
      definition:
        lines:
        - 1231
        - 1231
        five:
        - 215
        - 1
        - 0
        - 0
        - 5acfa0cc032e
      direction:
      - control
      - current_bytes
      result: 1099511627776
      stop: null
      events: 1
      payload_short12: a9fc15089034
    - case: C04
      edge: E06
      key: E06/case_C04
      site:
        lines:
        - 1254
        - 1254
        five:
        - 1267
        - 1
        - 0
        - 0
        - 5e83ce25bb42
      definition:
        lines:
        - 1250
        - 1250
        five:
        - 298
        - 1
        - 0
        - 0
        - 7b8f33f50ebe
      direction:
      - supported
      - current_membership
      result: OUTSIDE_MASK
      stop: null
      events: 1
      payload_short12: 23a98c2dacd0
    - case: C04
      edge: E07
      key: E07/case_C04
      site:
        lines:
        - 1273
        - 1273
        five:
        - 1257
        - 1
        - 0
        - 0
        - 0039d14b08f0
      definition:
        lines:
        - 1269
        - 1269
        five:
        - 266
        - 1
        - 0
        - 0
        - ebdf7125c65a
      direction:
      - req
      - requested
      result:
      - 1099511627776
      - 20
      stop: null
      events: 1
      payload_short12: 98279824cfd1
    - case: C04
      edge: E08
      key: E08/case_C04
      site:
        lines:
        - 1292
        - 1292
        five:
        - 1279
        - 1
        - 0
        - 0
        - ab4dee6c00c9
      definition:
        lines:
        - 1288
        - 1288
        five:
        - 290
        - 1
        - 0
        - 0
        - 8c458445f816
      direction:
      - supported
      - request_membership
      result: OUTSIDE_MASK
      stop: null
      events: 1
      payload_short12: ee2cc4bd5c8b
    - case: C04
      edge: E09
      key: E09/case_C04
      site:
        lines:
        - 1311
        - 1311
        five:
        - 1061
        - 1
        - 0
        - 0
        - 431e25706a36
      definition:
        lines:
        - 1307
        - 1307
        five:
        - 218
        - 1
        - 0
        - 0
        - dcb82b2bf03d
      direction:
      - control
      - codes_equal
      result: true
      stop: null
      events: 1
      payload_short12: 33f4168ced5c
    - case: C04
      edge: E10
      key: E10/case_C04
      site:
        lines:
        - 1330
        - 1330
        five:
        - 1961
        - 1
        - 0
        - 0
        - 5ab0e1cf684e
      definition:
        lines:
        - 1326
        - 1326
        five:
        - 273
        - 1
        - 0
        - 0
        - 7c3955aea2a1
      direction:
      - Y
      - layout
      result:
      - 0
      - 6
      stop: null
      events: 1
      payload_short12: 45344b05bef0
    - case: C04
      edge: E11
      key: E11/case_C04
      site:
        lines:
        - 1349
        - 1349
        five:
        - 1528
        - 1
        - 0
        - 0
        - df632e144ac1
      definition:
        lines:
        - 1345
        - 1345
        five:
        - 325
        - 1
        - 0
        - 0
        - be20d396db45
      direction:
      - control
      - slot
      result:
      - F0
      - 16
      stop: null
      events: 1
      payload_short12: c2bd7b16fa13
    - case: C04
      edge: E12
      key: E12/case_C04
      site:
        lines:
        - 1368
        - 1368
        five:
        - 2202
        - 1
        - 0
        - 0
        - b9dc583cd009
      definition:
        lines:
        - 1364
        - 1364
        five:
        - 253
        - 1
        - 0
        - 0
        - 642f2aba3a8b
      direction:
      - slot
      - word
      result: 4100
      stop: null
      events: 1
      payload_short12: 786663628eaf
    - case: C10
      edge: E01
      key: E01/case_C10
      site:
        lines:
        - 1165
        - 1165
        five:
        - 2031
        - 1
        - 0
        - 0
        - 08c559c7c99b
      definition:
        lines:
        - 1155
        - 1155
        five:
        - 280
        - 1
        - 0
        - 0
        - 0e8580a26288
      direction:
      - H
      - header
      result:
      - 21
      - 1
      - 672
      stop: null
      events: 1
      payload_short12: f7469f985637
    - case: C10
      edge: E02
      key: E02/case_C10
      site:
        lines:
        - 1184
        - 1184
        five:
        - 1115
        - 1
        - 0
        - 0
        - 5e33159f619e
      definition:
        lines:
        - 1174
        - 1174
        five:
        - 214
        - 1
        - 0
        - 0
        - cff973b7dc87
      direction:
      - header
      - base
      result: 384
      stop: null
      events: 1
      payload_short12: ecd421fb9656
    - case: C10
      edge: E03
      key: E03/case_C10
      site:
        lines:
        - 1203
        - 1203
        five:
        - 2275
        - 1
        - 0
        - 0
        - a6ce197a4da7
      definition:
        lines:
        - 1193
        - 1193
        five:
        - 286
        - 1
        - 0
        - 0
        - b28d5699255c
      direction:
      - base
      - supported
      result:
      - 69
      - - 0
        - 2
        - 6
      stop: null
      events: 1
      payload_short12: 77770d59937b
    - case: C10
      edge: E04
      key: E04/case_C10
      site:
        lines:
        - 1222
        - 1222
        five:
        - 1336
        - 1
        - 0
        - 0
        - 537a9fe63774
      definition:
        lines:
        - 1212
        - 1212
        five:
        - 316
        - 1
        - 0
        - 0
        - b8dbd2d32231
      direction:
      - base
      - control
      result: null
      stop:
        check: T.width
        cause: TRUNCATED_SCALAR
        earliest_origin:
          edge: E04
          check: T.width
          cause: TRUNCATED_SCALAR
          function: F0
      events: 0
      payload_short12: 4789bad2b98b
    - case: C10
      edge: E05
      key: E05/case_C10
      site:
        lines:
        - 1241
        - 1241
        five:
        - 728
        - 1
        - 0
        - 0
        - 3d88eadd60b4
      definition:
        lines:
        - 1231
        - 1231
        five:
        - 215
        - 1
        - 0
        - 0
        - 5acfa0cc032e
      direction:
      - control
      - current_bytes
      result: null
      stop:
        check: E04
        cause: REQUIRED_EDGE_ABSENT
        earliest_origin:
          edge: E04
          check: T.width
          cause: TRUNCATED_SCALAR
          function: F0
      events: 0
      payload_short12: 326c9a33cb52
    - case: C10
      edge: E06
      key: E06/case_C10
      site:
        lines:
        - 1260
        - 1260
        five:
        - 1079
        - 1
        - 0
        - 0
        - 35bbda517e93
      definition:
        lines:
        - 1250
        - 1250
        five:
        - 298
        - 1
        - 0
        - 0
        - 7b8f33f50ebe
      direction:
      - supported
      - current_membership
      result: null
      stop:
        check: E04
        cause: REQUIRED_EDGE_ABSENT
        earliest_origin:
          edge: E04
          check: T.width
          cause: TRUNCATED_SCALAR
          function: F0
      events: 0
      payload_short12: 00871942557b
    - case: C10
      edge: E07
      key: E07/case_C10
      site:
        lines:
        - 1279
        - 1279
        five:
        - 1219
        - 1
        - 0
        - 0
        - 9402cffaa055
      definition:
        lines:
        - 1269
        - 1269
        five:
        - 266
        - 1
        - 0
        - 0
        - ebdf7125c65a
      direction:
      - req
      - requested
      result:
      - 4194304
      - 2
      stop: null
      events: 1
      payload_short12: 0fa43e2f97d3
    - case: C10
      edge: E08
      key: E08/case_C10
      site:
        lines:
        - 1298
        - 1298
        five:
        - 1149
        - 1
        - 0
        - 0
        - ac1c941c0b92
      definition:
        lines:
        - 1288
        - 1288
        five:
        - 290
        - 1
        - 0
        - 0
        - 8c458445f816
      direction:
      - supported
      - request_membership
      result: SET
      stop: null
      events: 1
      payload_short12: 089d3c06e13d
    - case: C10
      edge: E09
      key: E09/case_C10
      site:
        lines:
        - 1317
        - 1317
        five:
        - 732
        - 1
        - 0
        - 0
        - d7ed3fd7c3c3
      definition:
        lines:
        - 1307
        - 1307
        five:
        - 218
        - 1
        - 0
        - 0
        - dcb82b2bf03d
      direction:
      - control
      - codes_equal
      result: null
      stop:
        check: E04
        cause: REQUIRED_EDGE_ABSENT
        earliest_origin:
          edge: E04
          check: T.width
          cause: TRUNCATED_SCALAR
          function: F0
      events: 0
      payload_short12: 6aa51cb66dbc
    - case: C10
      edge: E10
      key: E10/case_C10
      site:
        lines:
        - 1336
        - 1336
        five:
        - 1961
        - 1
        - 0
        - 0
        - e991f15241ea
      definition:
        lines:
        - 1326
        - 1326
        five:
        - 273
        - 1
        - 0
        - 0
        - 7c3955aea2a1
      direction:
      - Y
      - layout
      result:
      - 0
      - 6
      stop: null
      events: 1
      payload_short12: d12ada8de389
    - case: C10
      edge: E11
      key: E11/case_C10
      site:
        lines:
        - 1355
        - 1355
        five:
        - 846
        - 1
        - 0
        - 0
        - bbdc2e066971
      definition:
        lines:
        - 1345
        - 1345
        five:
        - 325
        - 1
        - 0
        - 0
        - be20d396db45
      direction:
      - control
      - slot
      result: null
      stop:
        check: E04
        cause: REQUIRED_EDGE_ABSENT
        earliest_origin:
          edge: E04
          check: T.width
          cause: TRUNCATED_SCALAR
          function: F0
      events: 0
      payload_short12: 2c166438ae6b
    - case: C10
      edge: E12
      key: E12/case_C10
      site:
        lines:
        - 1374
        - 1374
        five:
        - 777
        - 1
        - 0
        - 0
        - 08c13cd0e4b6
      definition:
        lines:
        - 1364
        - 1364
        five:
        - 253
        - 1
        - 0
        - 0
        - 642f2aba3a8b
      direction:
      - slot
      - word
      result: null
      stop:
        check: E11
        cause: REQUIRED_EDGE_ABSENT
        earliest_origin:
          edge: E04
          check: T.width
          cause: TRUNCATED_SCALAR
          function: F0
      events: 0
      payload_short12: 325ed243c6b7
    - case: C18
      edge: E01
      key: E01/case_C18
      site:
        lines:
        - 1173
        - 1173
        five:
        - 2032
        - 1
        - 0
        - 0
        - 294f058f2a2e
      definition:
        lines:
        - 1155
        - 1155
        five:
        - 280
        - 1
        - 0
        - 0
        - 0e8580a26288
      direction:
      - H
      - header
      result:
      - 21
      - 1
      - 672
      stop: null
      events: 1
      payload_short12: 21241d9d483d
    - case: C18
      edge: E02
      key: E02/case_C18
      site:
        lines:
        - 1192
        - 1192
        five:
        - 1116
        - 1
        - 0
        - 0
        - ef9c14de9675
      definition:
        lines:
        - 1174
        - 1174
        five:
        - 214
        - 1
        - 0
        - 0
        - cff973b7dc87
      direction:
      - header
      - base
      result: 768
      stop: null
      events: 1
      payload_short12: ba140353ad3d
    - case: C18
      edge: E03
      key: E03/case_C18
      site:
        lines:
        - 1211
        - 1211
        five:
        - 2382
        - 1
        - 0
        - 0
        - 90e56e8bc09e
      definition:
        lines:
        - 1193
        - 1193
        five:
        - 286
        - 1
        - 0
        - 0
        - b28d5699255c
      direction:
      - base
      - supported
      result:
      - 1048575
      - - 0
        - 1
        - 2
        - 3
        - 4
        - 5
        - 6
        - 7
        - 8
        - 9
        - 10
        - 11
        - 12
        - 13
        - 14
        - 15
        - 16
        - 17
        - 18
        - 19
      stop: null
      events: 1
      payload_short12: 298bf075860b
    - case: C18
      edge: E04
      key: E04/case_C18
      site:
        lines:
        - 1230
        - 1230
        five:
        - 2300
        - 1
        - 0
        - 0
        - f6899b5a42c4
      definition:
        lines:
        - 1212
        - 1212
        five:
        - 316
        - 1
        - 0
        - 0
        - b8dbd2d32231
      direction:
      - base
      - control
      result:
      - 4
      - 7
      - 31
      stop: null
      events: 1
      payload_short12: 9fb67d6b8dbb
    - case: C18
      edge: E05
      key: E05/case_C18
      site:
        lines:
        - 1249
        - 1249
        five:
        - 794
        - 1
        - 0
        - 0
        - af14078f8402
      definition:
        lines:
        - 1231
        - 1231
        five:
        - 215
        - 1
        - 0
        - 0
        - 5acfa0cc032e
      direction:
      - control
      - current_bytes
      result: 2251799813685248
      stop: null
      events: 1
      payload_short12: f8bfa943520d
    - case: C18
      edge: E06
      key: E06/case_C18
      site:
        lines:
        - 1268
        - 1268
        five:
        - 1268
        - 1
        - 0
        - 0
        - fb1df13bc529
      definition:
        lines:
        - 1250
        - 1250
        five:
        - 298
        - 1
        - 0
        - 0
        - 7b8f33f50ebe
      direction:
      - supported
      - current_membership
      result: OUTSIDE_MASK
      stop: null
      events: 1
      payload_short12: 28e2c3549c05
    - case: C18
      edge: E07
      key: E07/case_C18
      site:
        lines:
        - 1287
        - 1287
        five:
        - 814
        - 1
        - 0
        - 0
        - 3b718c1bd534
      definition:
        lines:
        - 1269
        - 1269
        five:
        - 266
        - 1
        - 0
        - 0
        - ebdf7125c65a
      direction:
      - req
      - requested
      result: null
      stop:
        check: req.present
        cause: REQUEST_WITNESS_MISSING
        earliest_origin:
          edge: E07
          check: req.present
          cause: REQUEST_WITNESS_MISSING
          function: F0
      events: 0
      payload_short12: 2aaaa6b86b3e
    - case: C18
      edge: E08
      key: E08/case_C18
      site:
        lines:
        - 1306
        - 1306
        five:
        - 1181
        - 1
        - 0
        - 0
        - be9f69ea1802
      definition:
        lines:
        - 1288
        - 1288
        five:
        - 290
        - 1
        - 0
        - 0
        - 8c458445f816
      direction:
      - supported
      - request_membership
      result: null
      stop:
        check: E07
        cause: REQUIRED_EDGE_ABSENT
        earliest_origin:
          edge: E07
          check: req.present
          cause: REQUEST_WITNESS_MISSING
          function: F0
      events: 0
      payload_short12: a8f458dc7702
    - case: C18
      edge: E09
      key: E09/case_C18
      site:
        lines:
        - 1325
        - 1325
        five:
        - 1012
        - 1
        - 0
        - 0
        - 8427184413df
      definition:
        lines:
        - 1307
        - 1307
        five:
        - 218
        - 1
        - 0
        - 0
        - dcb82b2bf03d
      direction:
      - control
      - codes_equal
      result: null
      stop:
        check: E07
        cause: REQUIRED_EDGE_ABSENT
        earliest_origin:
          edge: E07
          check: req.present
          cause: REQUEST_WITNESS_MISSING
          function: F0
      events: 0
      payload_short12: 37862ef897d7
    - case: C18
      edge: E10
      key: E10/case_C18
      site:
        lines:
        - 1344
        - 1344
        five:
        - 1962
        - 1
        - 0
        - 0
        - 1dd29f10b816
      definition:
        lines:
        - 1326
        - 1326
        five:
        - 273
        - 1
        - 0
        - 0
        - 7c3955aea2a1
      direction:
      - Y
      - layout
      result:
      - 0
      - 6
      stop: null
      events: 1
      payload_short12: de4f582f93b0
    - case: C18
      edge: E11
      key: E11/case_C18
      site:
        lines:
        - 1363
        - 1363
        five:
        - 1529
        - 1
        - 0
        - 0
        - af8329c3202b
      definition:
        lines:
        - 1345
        - 1345
        five:
        - 325
        - 1
        - 0
        - 0
        - be20d396db45
      direction:
      - control
      - slot
      result:
      - F0
      - 32
      stop: null
      events: 1
      payload_short12: 89887715fbe8
    - case: C18
      edge: E12
      key: E12/case_C18
      site:
        lines:
        - 1382
        - 1382
        five:
        - 1997
        - 1
        - 0
        - 0
        - 3306dea02838
      definition:
        lines:
        - 1364
        - 1364
        five:
        - 253
        - 1
        - 0
        - 0
        - 642f2aba3a8b
      direction:
      - slot
      - word
      result: null
      stop:
        check: Z.present
        cause: SCALAR_WITNESS_MISSING
        earliest_origin:
          edge: E12
          check: Z.present
          cause: SCALAR_WITNESS_MISSING
          function: F0
      events: 0
      payload_short12: ab140ce41186
  read_at: '2026-12-28T01:20:23.350830+08:00'
  fields_in_private:
  - typed payload
  - original LF bytes
  - actual cell and definition locators
  fields_in_native:
  - case
  - edge
  - cell line
  - definition line
  - typed output
  - direct stop
  - events
  - payload short12
  public_sample_selection:
    shown:
    - direction
    - output
    - first_stop
    - events count
    located:
    - visited
    - obtained
    - unvisited
    - output type
    - function
    - raw scalars
    - range
    - selected slot
    - event identities
    omitted_from_public:
    - original_cell
    - duplicated complete payload
    source: 保留每条原格含尾签与实际属性键；原取有全载荷和整行。
graph_totals:
  full:
  - 216
  - 158
  - 58
  - 158
  sample:
  - 48
  - 38
  - 10
  - 38
  cases:
    C01:
    - 12
    - 12
    - 0
    - 12
    C02:
    - 12
    - 12
    - 0
    - 12
    C03:
    - 12
    - 12
    - 0
    - 12
    C04:
    - 12
    - 12
    - 0
    - 12
    C05:
    - 12
    - 12
    - 0
    - 12
    C06:
    - 12
    - 12
    - 0
    - 12
    C07:
    - 12
    - 10
    - 2
    - 10
    C08:
    - 12
    - 10
    - 2
    - 10
    C09:
    - 12
    - 10
    - 2
    - 10
    C10:
    - 12
    - 6
    - 6
    - 6
    C11:
    - 12
    - 4
    - 8
    - 4
    C12:
    - 12
    - 3
    - 9
    - 3
    C13:
    - 12
    - 2
    - 10
    - 2
    C14:
    - 12
    - 9
    - 3
    - 9
    C15:
    - 12
    - 9
    - 3
    - 9
    C16:
    - 12
    - 6
    - 6
    - 6
    C17:
    - 12
    - 9
    - 3
    - 9
    C18:
    - 12
    - 8
    - 4
    - 8
  edges:
    E01:
    - 18
    - 17
    - 1
    - 17
    E02:
    - 18
    - 16
    - 2
    - 16
    E03:
    - 18
    - 14
    - 4
    - 14
    E04:
    - 18
    - 13
    - 5
    - 13
    E05:
    - 18
    - 13
    - 5
    - 13
    E06:
    - 18
    - 12
    - 6
    - 12
    E07:
    - 18
    - 16
    - 2
    - 16
    E08:
    - 18
    - 12
    - 6
    - 12
    E09:
    - 18
    - 11
    - 7
    - 11
    E10:
    - 18
    - 17
    - 1
    - 17
    E11:
    - 18
    - 9
    - 9
    - 9
    E12:
    - 18
    - 8
    - 10
    - 8
stage_samples:
  COMPARE:
    read_at: '2026-12-28T01:05:08.549728+08:00'
    native:
      ordinal: 332
      physical: 333
      utc: '2026-12-27T17:05:08.573Z'
      sha256_short12: 4c2259b91d2b
    short12: 7c404601dfcd
    counts:
      A:
      - 216
      - 158
      - 58
      - 158
      B:
      - 216
      - 158
      - 58
      - 158
    sample_cases:
    - C02
    - C04
    - C10
    - C18
    graphs:
      A:
        file: facts-and-boundaries.yaml
        blob: d4a0faf71714
        five:
        - 282372
        - 1400
        - 0
        - 0
        - 34642ebe16b4
        last:
          lines:
          - 1400
          - 1400
          five:
          - 628
          - 1
          - 0
          - 0
          - 7c2afd201cf2
        signed_at: '2026-12-28T01:04:59.561957+08:00'
      B:
        file: kernel-pcie-resizable-bar-sizes-paths.dot
        blob: 67d181cb39eb
        five:
        - 327774
        - 1384
        - 0
        - 0
        - 115d9f2d30f1
        last:
          lines:
          - 1384
          - 1384
          five:
          - 2
          - 1
          - 0
          - 0
          - 412ca345ccf7
        signed_at: '2026-12-28T01:05:03.418728+08:00'
  FIRST:
    read_at: '2026-12-28T01:09:08.160328+08:00'
    native:
      ordinal: 385
      physical: 386
      utc: '2026-12-27T17:09:08.173Z'
      sha256_short12: 812d6d51c6b9
    short12: db17dd34c252
    counts:
      A:
      - 48
      - 38
      - 10
      - 38
      B:
      - 48
      - 38
      - 10
      - 38
    sample_cases:
    - C02
    - C04
    - C10
    - C18
    graphs:
      A:
        file: facts-and-boundaries.yaml
        blob: d4a0faf71714
        five:
        - 282372
        - 1400
        - 0
        - 0
        - 34642ebe16b4
        last:
          lines:
          - 1400
          - 1400
          five:
          - 628
          - 1
          - 0
          - 0
          - 7c2afd201cf2
        signed_at: '2026-12-28T01:04:59.561957+08:00'
      B:
        file: kernel-pcie-resizable-bar-sizes-paths.dot
        blob: 67d181cb39eb
        five:
        - 327774
        - 1384
        - 0
        - 0
        - 115d9f2d30f1
        last:
          lines:
          - 1384
          - 1384
          five:
          - 2
          - 1
          - 0
          - 0
          - 412ca345ccf7
        signed_at: '2026-12-28T01:05:03.418728+08:00'
  D:
    read_at: '2026-12-28T01:12:00.236746+08:00'
    native:
      ordinal: 435
      physical: 436
      utc: '2026-12-27T17:12:00.249Z'
      sha256_short12: 570fb2e092f6
    short12: c0ca7cbf2677
    counts:
      A:
      - 48
      - 38
      - 10
      - 38
      B:
      - 48
      - 38
      - 10
      - 38
    sample_cases:
    - C02
    - C04
    - C10
    - C18
    graphs:
      A:
        file: facts-and-boundaries.yaml
        blob: d4a0faf71714
        five:
        - 282372
        - 1400
        - 0
        - 0
        - 34642ebe16b4
        last:
          lines:
          - 1400
          - 1400
          five:
          - 628
          - 1
          - 0
          - 0
          - 7c2afd201cf2
        signed_at: '2026-12-28T01:04:59.561957+08:00'
      B:
        file: kernel-pcie-resizable-bar-sizes-paths.dot
        blob: 67d181cb39eb
        five:
        - 327774
        - 1384
        - 0
        - 0
        - 115d9f2d30f1
        last:
          lines:
          - 1384
          - 1384
          five:
          - 2
          - 1
          - 0
          - 0
          - 412ca345ccf7
        signed_at: '2026-12-28T01:05:03.418728+08:00'
  T:
    read_at: '2026-12-28T01:18:17.889733+08:00'
    native:
      ordinal: 562
      physical: 563
      utc: '2026-12-27T17:18:17.902Z'
      sha256_short12: 03354837b176
    short12: c720b0d66c76
    counts:
      A:
      - 48
      - 38
      - 10
      - 38
      B:
      - 48
      - 38
      - 10
      - 38
    sample_cases:
    - C02
    - C04
    - C10
    - C18
    graphs:
      A:
        file: facts-and-boundaries.yaml
        blob: d4a0faf71714
        five:
        - 282372
        - 1400
        - 0
        - 0
        - 34642ebe16b4
        last:
          lines:
          - 1400
          - 1400
          five:
          - 628
          - 1
          - 0
          - 0
          - 7c2afd201cf2
        signed_at: '2026-12-28T01:04:59.561957+08:00'
      B:
        file: kernel-pcie-resizable-bar-sizes-paths.dot
        blob: 67d181cb39eb
        five:
        - 327774
        - 1384
        - 0
        - 0
        - 115d9f2d30f1
        last:
          lines:
          - 1384
          - 1384
          five:
          - 2
          - 1
          - 0
          - 0
          - 412ca345ccf7
        signed_at: '2026-12-28T01:05:03.418728+08:00'
  E:
    read_at: '2026-12-28T01:18:39.740566+08:00'
    native:
      ordinal: 588
      physical: 589
      utc: '2026-12-27T17:18:39.752Z'
      sha256_short12: 129b9343734c
    short12: f0590ae753f2
    counts:
      A:
      - 48
      - 38
      - 10
      - 38
      B:
      - 48
      - 38
      - 10
      - 38
    sample_cases:
    - C02
    - C04
    - C10
    - C18
    graphs:
      A:
        file: facts-and-boundaries.yaml
        blob: d4a0faf71714
        five:
        - 282372
        - 1400
        - 0
        - 0
        - 34642ebe16b4
        last:
          lines:
          - 1400
          - 1400
          five:
          - 628
          - 1
          - 0
          - 0
          - 7c2afd201cf2
        signed_at: '2026-12-28T01:04:59.561957+08:00'
      B:
        file: kernel-pcie-resizable-bar-sizes-paths.dot
        blob: 67d181cb39eb
        five:
        - 327774
        - 1384
        - 0
        - 0
        - 115d9f2d30f1
        last:
          lines:
          - 1384
          - 1384
          five:
          - 2
          - 1
          - 0
          - 0
          - 412ca345ccf7
        signed_at: '2026-12-28T01:05:03.418728+08:00'
  M:
    read_at: '2026-12-28T01:20:23.350830+08:00'
    native:
      ordinal: 620
      physical: 621
      utc: '2026-12-27T17:20:23.363Z'
      sha256_short12: 811f4309c4f1
    short12: 49c9a245c106
    counts:
      A:
      - 48
      - 38
      - 10
      - 38
      B:
      - 48
      - 38
      - 10
      - 38
    sample_cases:
    - C02
    - C04
    - C10
    - C18
    graphs:
      A:
        file: facts-and-boundaries.yaml
        blob: d4a0faf71714
        five:
        - 282372
        - 1400
        - 0
        - 0
        - 34642ebe16b4
        last:
          lines:
          - 1400
          - 1400
          five:
          - 628
          - 1
          - 0
          - 0
          - 7c2afd201cf2
        signed_at: '2026-12-28T01:04:59.561957+08:00'
      B:
        file: kernel-pcie-resizable-bar-sizes-paths.dot
        blob: 67d181cb39eb
        five:
        - 327774
        - 1384
        - 0
        - 0
        - 115d9f2d30f1
        last:
          lines:
          - 1384
          - 1384
          five:
          - 2
          - 1
          - 0
          - 0
          - 412ca345ccf7
        signed_at: '2026-12-28T01:05:03.418728+08:00'
both_full_and_subset_typed_equal: true
actual_independent_sample_cells: 480
all_observed_graph_cells: 912
five_files:
  T:
    file: kernel-pcie-resizable-bar-sizes.md
    blob: dc132caefa07
    five:
    - 118056
    - 6041
    - 0
    - 0
    - 840e2cd9f429
    last:
      lines:
      - 6041
      - 6041
      five:
      - 191
      - 1
      - 0
      - 0
      - 2d94a32c3eb1
    formal_claims: 0
    signed_by: MYOS2-LEAD-002-CODEX-EXEC-109
    task_id: 01a2b86e-3da8-7441-830b-24441adb3fbe
    turn_id: 01a2b86e-4aa4-7a53-baa2-a77ad73fdd8e
    signed_at: '2026-12-28T01:18:25.238481+08:00'
    P13:
      ordinal: 569
      physical: 570
      utc: '2026-12-27T17:18:24.167Z'
      sha256_short12: 7c6588346930
    actual_inputs:
    - agent-workspace/lead/MYOS2-LEAD-002/319-kernel-pcie-resizable-bar-sizes-contract.md
    - mykernel/include/uapi/asm-generic/pci_regs.h
    - mykernel/drivers/pci/pci.h
    - mykernel/include/linux/device/pci.h
    - facts-and-boundaries.yaml
    - kernel-pcie-resizable-bar-sizes-paths.dot
    - deferred-findings.yaml
  A:
    file: facts-and-boundaries.yaml
    blob: d4a0faf71714
    five:
    - 282372
    - 1400
    - 0
    - 0
    - 34642ebe16b4
    last:
      lines:
      - 1400
      - 1400
      five:
      - 628
      - 1
      - 0
      - 0
      - 7c2afd201cf2
    formal_claims: 0
    signed_by: MYOS2-LEAD-002-CODEX-EXEC-109
    task_id: 01a2b86e-3da8-7441-830b-24441adb3fbe
    turn_id: 01a2b86e-4aa4-7a53-baa2-a77ad73fdd8e
    signed_at: '2026-12-28T01:04:59.561957+08:00'
    P13:
      ordinal: 314
      physical: 315
      utc: '2026-12-27T17:04:44.140Z'
      sha256_short12: a7ee99d1c7a3
    actual_inputs:
    - agent-workspace/lead/MYOS2-LEAD-002/319-kernel-pcie-resizable-bar-sizes-contract.md
    - mykernel/include/uapi/asm-generic/pci_regs.h
    - mykernel/drivers/pci/pci.h
    - mykernel/include/linux/device/pci.h
  B:
    file: kernel-pcie-resizable-bar-sizes-paths.dot
    blob: 67d181cb39eb
    five:
    - 327774
    - 1384
    - 0
    - 0
    - 115d9f2d30f1
    last:
      lines:
      - 1384
      - 1384
      five:
      - 2
      - 1
      - 0
      - 0
      - 412ca345ccf7
    formal_claims: 0
    signed_by: MYOS2-LEAD-002-CODEX-EXEC-109
    task_id: 01a2b86e-3da8-7441-830b-24441adb3fbe
    turn_id: 01a2b86e-4aa4-7a53-baa2-a77ad73fdd8e
    signed_at: '2026-12-28T01:05:03.418728+08:00'
    P13:
      ordinal: 321
      physical: 322
      utc: '2026-12-27T17:04:59.599Z'
      sha256_short12: df16fc862d2d
    actual_inputs:
    - agent-workspace/lead/MYOS2-LEAD-002/319-kernel-pcie-resizable-bar-sizes-contract.md
    - mykernel/include/uapi/asm-generic/pci_regs.h
    - mykernel/drivers/pci/pci.h
    - mykernel/include/linux/device/pci.h
  D:
    file: deferred-findings.yaml
    blob: 80041aa1c29f
    five:
    - 6054844
    - 131147
    - 0
    - 0
    - ac61c24b327d
    last:
      lines:
      - 131147
      - 131147
      five:
      - 257
      - 1
      - 0
      - 0
      - 985d6305b9ae
    formal_claims: 0
    signed_by: MYOS2-LEAD-002-CODEX-EXEC-109
    task_id: 01a2b86e-3da8-7441-830b-24441adb3fbe
    turn_id: 01a2b86e-4aa4-7a53-baa2-a77ad73fdd8e
    signed_at: '2026-12-28T01:17:51.491837+08:00'
    P13:
      ordinal: 532
      physical: 533
      utc: '2026-12-27T17:17:50.483Z'
      sha256_short12: 32a095e78a82
    actual_inputs:
    - agent-workspace/lead/MYOS2-LEAD-002/319-kernel-pcie-resizable-bar-sizes-contract.md
    - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-VIRTUAL-CHANNEL-RESOURCES-248-review.md
    - mykernel/include/uapi/asm-generic/pci_regs.h
    - mykernel/drivers/pci/pci.h
    - mykernel/include/linux/device/pci.h
    - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173-review.md
    - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PACKED-BCD-174-review.md
    - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-RTC-CALENDAR-FIELDS-175-review.md
    - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-WIDE-PRODUCT-SCALING-176-review.md
    - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179-review.md
    - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DEVICE-NUMBER-FIELDS-181-review.md
    - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183-review.md
    - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-TTY-POSITIONED-OUTPUT-184-review.md
    - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ERRNO-NAME-LOOKUP-185-review.md
    - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BITMAP-COMPLEMENT-186-review.md
    - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-ALIAS-CHECKSUM-187-review.md
    - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188-review.md
    - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SECTOR-GEOMETRY-190-review.md
    - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-MULTIPLE-COUNT-191-review.md
    - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-TASKFILE-ADDRESS-192-review.md
    - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-FLUSH-CAPABILITY-193-review.md
    - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194-review.md
    - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195-review.md
    - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196-review.md
    - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SCT-CAPABILITIES-197-review.md
    - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-STATUS-RETURNS-198-review.md
    - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-CACHE-SETTINGS-199-review.md
    - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BYTE-CASE-MAPPING-200-review.md
    - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-COUNT-PAGE-ORDERS-201-review.md
    - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-CPU-IDENTITY-FIELDS-202-review.md
    - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-CPU-CACHE-GEOMETRY-203-review.md
    - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-CPU-CAPABILITY-WORDS-204-review.md
    - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DENTRY-TYPE-STATE-205-review.md
    - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-SUPERBLOCK-STATFS-207-review.md
    - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-TMPFS-INODE-CREATION-208-review.md
    - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209-review.md
    - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-MOUNT-TREE-PATHWALK-210-review.md
    - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211-review.md
    - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212-review.md
    - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-CDEV-RANGE-MAP-213-review.md
    - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-HLIST-MEMBERSHIP-214-review.md
    - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215-review.md
    - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-LIST-RANGE-DEQUEUE-216-review.md
    - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-HEADER-FIELDS-217-review.md
    - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-MODE-ATTRS-218-review.md
    - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-UID-GID-PROJECTIONS-219-review.md
    - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-NICE-PRIORITY-SCALES-220-review.md
    - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221-review.md
    - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-FUNCTION-COORDINATES-222-review.md
    - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PENDING-SIGNAL-SELECTION-223-review.md
    - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-FIRST-CLUSTER-FIELDS-224-review.md
    - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-SIGNAL-MASK-WORD-EDITS-225-review.md
    - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226-review.md
    - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-E820-MAP-LABELS-227-review.md
    - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228-review.md
    - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-KTIME-ORDER-PREDICATES-229-review.md
    - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-ENTRY-CURSOR-230-review.md
    - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-VFS-INODE-SUPERBLOCK-FLAGS-231-review.md
    - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-ROOT-OPS-ROUTING-232-review.md
    - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-QUEUE-DEPTH-TAGS-233-review.md
    - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-EXTENDED-CAPABILITY-HEADERS-234-review.md
    - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-BAR-SLOT-LAYOUT-236-review.md
    - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-BRIDGE-ADDRESS-WINDOWS-237-review.md
    - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-PAYLOAD-READ-REQUEST-SIZES-239-review.md
    - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-POWER-BUDGET-RECORDS-241-review.md
    - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT32-FSINFO-VIEWS-242-review.md
    - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-MSI-MSIX-LAYOUTS-243-review.md
    - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-REPORTING-FIELDS-244-review.md
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-power-fields-245/deferred-findings.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-ltr-l12-thresholds-246/deferred-findings.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-directory-time-fields-247/deferred-findings.yaml
    - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-LINK-POWER-FIELDS-245-review.md
    - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-LTR-L12-THRESHOLDS-246-review.md
    - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-DIRECTORY-TIME-FIELDS-247-review.md
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-virtual-channel-resources-248/deferred-findings.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/deferred-findings.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/deferred-findings.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-mode-attrs-218/deferred-findings.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/deferred-findings.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/deferred-findings.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/deferred-findings.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/deferred-findings.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/deferred-findings.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/deferred-findings.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/deferred-findings.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/deferred-findings.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/deferred-findings.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-clocksource-conversion-span-228/deferred-findings.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ktime-order-predicates-229/deferred-findings.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-entry-cursor-230/deferred-findings.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-vfs-inode-superblock-flags-231/deferred-findings.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-root-ops-routing-232/deferred-findings.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-queue-depth-tags-233/deferred-findings.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-extended-capability-headers-234/deferred-findings.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-speed-width-235/deferred-findings.yaml
    - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-LINK-SPEED-WIDTH-235-review.md
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bar-slot-layout-236/deferred-findings.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bridge-address-windows-237/deferred-findings.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-pme-state-fields-238/deferred-findings.yaml
    - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-PME-STATE-FIELDS-238-review.md
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-payload-read-request-sizes-239/deferred-findings.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-slot-indicators-240/deferred-findings.yaml
    - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-SLOT-INDICATORS-240-review.md
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-power-budget-records-241/deferred-findings.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat32-fsinfo-views-242/deferred-findings.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-msi-msix-layouts-243/deferred-findings.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-reporting-fields-244/deferred-findings.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/facts-and-boundaries.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/facts-and-boundaries.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/facts-and-boundaries.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/facts-and-boundaries.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/facts-and-boundaries.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-clocksource-conversion-span-228/facts-and-boundaries.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ktime-order-predicates-229/facts-and-boundaries.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-entry-cursor-230/facts-and-boundaries.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-vfs-inode-superblock-flags-231/facts-and-boundaries.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-root-ops-routing-232/facts-and-boundaries.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-queue-depth-tags-233/facts-and-boundaries.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-extended-capability-headers-234/facts-and-boundaries.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-speed-width-235/facts-and-boundaries.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bar-slot-layout-236/facts-and-boundaries.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bridge-address-windows-237/facts-and-boundaries.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-pme-state-fields-238/facts-and-boundaries.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-payload-read-request-sizes-239/facts-and-boundaries.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/kernel-pending-signal-selection-paths.dot
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/kernel-fat-first-cluster-fields-paths.dot
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/kernel-signal-mask-word-edits-paths.dot
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/kernel-workqueue-idle-threshold-paths.dot
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/kernel-e820-map-labels-paths.dot
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-clocksource-conversion-span-228/kernel-clocksource-conversion-span-paths.dot
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ktime-order-predicates-229/kernel-ktime-order-predicates-paths.dot
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-entry-cursor-230/kernel-fat-entry-cursor-paths.dot
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-vfs-inode-superblock-flags-231/kernel-vfs-inode-superblock-flags-paths.dot
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-root-ops-routing-232/kernel-pci-root-ops-routing-paths.dot
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-queue-depth-tags-233/kernel-ata-queue-depth-tags-paths.dot
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-extended-capability-headers-234/kernel-pcie-extended-capability-headers-paths.dot
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-speed-width-235/kernel-pcie-link-speed-width-paths.dot
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bar-slot-layout-236/kernel-pci-bar-slot-layout-paths.dot
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bridge-address-windows-237/kernel-pci-bridge-address-windows-paths.dot
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-pme-state-fields-238/kernel-pci-pme-state-fields-paths.dot
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-payload-read-request-sizes-239/kernel-pcie-payload-read-request-sizes-paths.dot
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-slot-indicators-240/facts-and-boundaries.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-slot-indicators-240/kernel-pcie-slot-indicators-paths.dot
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-power-budget-records-241/facts-and-boundaries.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-power-budget-records-241/kernel-pcie-power-budget-records-paths.dot
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat32-fsinfo-views-242/facts-and-boundaries.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat32-fsinfo-views-242/kernel-fat32-fsinfo-views-paths.dot
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-msi-msix-layouts-243/facts-and-boundaries.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-msi-msix-layouts-243/kernel-pci-msi-msix-layouts-paths.dot
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-reporting-fields-244/facts-and-boundaries.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-reporting-fields-244/kernel-pcie-reporting-fields-paths.dot
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-power-fields-245/facts-and-boundaries.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-power-fields-245/kernel-pcie-link-power-fields-paths.dot
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-ltr-l12-thresholds-246/facts-and-boundaries.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-ltr-l12-thresholds-246/kernel-pcie-ltr-l12-thresholds-paths.dot
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-directory-time-fields-247/facts-and-boundaries.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-directory-time-fields-247/kernel-fat-directory-time-fields-paths.dot
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-virtual-channel-resources-248/facts-and-boundaries.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-virtual-channel-resources-248/kernel-pcie-virtual-channel-resources-paths.dot
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bar-slot-layout-236/kernel-pci-bar-slot-layout.md
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bar-slot-layout-236/evidence.md
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bar-slot-layout-236/MANIFEST.md
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bridge-address-windows-237/kernel-pci-bridge-address-windows.md
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bridge-address-windows-237/evidence.md
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bridge-address-windows-237/MANIFEST.md
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-pme-state-fields-238/kernel-pci-pme-state-fields.md
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-pme-state-fields-238/evidence.md
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-pme-state-fields-238/MANIFEST.md
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-payload-read-request-sizes-239/kernel-pcie-payload-read-request-sizes.md
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-payload-read-request-sizes-239/evidence.md
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-payload-read-request-sizes-239/MANIFEST.md
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-slot-indicators-240/kernel-pcie-slot-indicators.md
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-slot-indicators-240/evidence.md
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-slot-indicators-240/MANIFEST.md
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-power-budget-records-241/kernel-pcie-power-budget-records.md
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-power-budget-records-241/evidence.md
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-power-budget-records-241/MANIFEST.md
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat32-fsinfo-views-242/kernel-fat32-fsinfo-views.md
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat32-fsinfo-views-242/evidence.md
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat32-fsinfo-views-242/MANIFEST.md
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-msi-msix-layouts-243/kernel-pci-msi-msix-layouts.md
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-msi-msix-layouts-243/evidence.md
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-msi-msix-layouts-243/MANIFEST.md
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-reporting-fields-244/kernel-pcie-reporting-fields.md
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-reporting-fields-244/evidence.md
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-reporting-fields-244/MANIFEST.md
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-power-fields-245/kernel-pcie-link-power-fields.md
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-power-fields-245/evidence.md
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-power-fields-245/MANIFEST.md
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/deferred-findings.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/deferred-findings.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/deferred-findings.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-integer-rounding-177/deferred-findings.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bit-rotation-sign-extension-178/deferred-findings.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/deferred-findings.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/deferred-findings.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-device-number-fields-181/deferred-findings.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/deferred-findings.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/deferred-findings.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/deferred-findings.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/deferred-findings.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/deferred-findings.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/deferred-findings.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/deferred-findings.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/deferred-findings.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/deferred-findings.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/deferred-findings.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/deferred-findings.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/deferred-findings.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/deferred-findings.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/deferred-findings.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/deferred-findings.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/deferred-findings.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/deferred-findings.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-cache-settings-199/deferred-findings.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/deferred-findings.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-count-page-orders-201/deferred-findings.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/deferred-findings.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/deferred-findings.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/deferred-findings.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/deferred-findings.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fs-type-registry-206/deferred-findings.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/deferred-findings.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/deferred-findings.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/deferred-findings.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/deferred-findings.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/deferred-findings.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/deferred-findings.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/deferred-findings.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/deferred-findings.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/deferred-findings.yaml
    - agent-workspace/lead/MYOS2-LEAD-002/311-kernel-pcie-power-budget-records-contract.md
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-speed-width-235/kernel-pcie-link-speed-width.md
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-speed-width-235/evidence.md
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-speed-width-235/MANIFEST.md
    - mykernel/drivers/pci/probe.c
    - agent-workspace/lead/MYOS2-LEAD-002/307-kernel-pci-bridge-address-windows-contract.md
    - agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-27-fat32-fsinfo-views242-reviewed-pci-msi-msix-layouts243.md
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-ltr-l12-thresholds-246/evidence.md
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-ltr-l12-thresholds-246/MANIFEST.md
    - mykernel/drivers/pci/access.c
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-ltr-l12-thresholds-246/kernel-pcie-ltr-l12-thresholds.md
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-directory-time-fields-247/kernel-fat-directory-time-fields.md
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-directory-time-fields-247/evidence.md
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-directory-time-fields-247/MANIFEST.md
    - agent-workspace/lead/MYOS2-LEAD-002/317-kernel-fat-directory-time-fields-contract.md
    - agent-workspace/tasks/00-gpt-task-protocol-v2.md
    - agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
    - agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-27-fat-directory-time-fields247-reviewed-pcie-virtual-channel-resources248.md
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-virtual-channel-resources-248/evidence.md
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-virtual-channel-resources-248/MANIFEST.md
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-virtual-channel-resources-248/kernel-pcie-virtual-channel-resources.md
  E:
    file: evidence.md
    blob: 7b62c227b4a1
    five:
    - 734540
    - 33474
    - 0
    - 110
    - d33b402fc0b7
    last:
      lines:
      - 33474
      - 33474
      five:
      - 191
      - 1
      - 0
      - 0
      - e1b19b70696a
    formal_claims: 22
    signed_by: MYOS2-LEAD-002-CODEX-EXEC-109
    task_id: 01a2b86e-3da8-7441-830b-24441adb3fbe
    turn_id: 01a2b86e-4aa4-7a53-baa2-a77ad73fdd8e
    signed_at: '2026-12-28T01:20:01.588543+08:00'
    P13:
      ordinal: 597
      physical: 598
      utc: '2026-12-27T17:19:59.377Z'
      sha256_short12: 803c7fa2a306
    actual_inputs:
    - agent-workspace/lead/MYOS2-LEAD-002/319-kernel-pcie-resizable-bar-sizes-contract.md
    - mykernel/include/uapi/asm-generic/pci_regs.h
    - mykernel/drivers/pci/pci.h
    - mykernel/include/linux/device/pci.h
    - facts-and-boundaries.yaml
    - kernel-pcie-resizable-bar-sizes-paths.dot
    - deferred-findings.yaml
    - kernel-pcie-resizable-bar-sizes.md
    - mykernel/drivers/pci/probe.c
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-directory-time-fields-247/evidence.md
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-directory-time-fields-247/kernel-fat-directory-time-fields.md
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-directory-time-fields-247/facts-and-boundaries.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-directory-time-fields-247/kernel-fat-directory-time-fields-paths.dot
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-directory-time-fields-247/MANIFEST.md
    - agent-workspace/lead/MYOS2-LEAD-002/317-kernel-fat-directory-time-fields-contract.md
    - agent-workspace/tasks/00-gpt-task-protocol-v2.md
    - agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
    - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT32-FSINFO-VIEWS-242-review.md
    - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-DIRECTORY-TIME-FIELDS-247-review.md
    - agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-27-fat-directory-time-fields247-reviewed-pcie-virtual-channel-resources248.md
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-virtual-channel-resources-248/deferred-findings.yaml
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-virtual-channel-resources-248/evidence.md
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-virtual-channel-resources-248/MANIFEST.md
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-virtual-channel-resources-248/kernel-pcie-virtual-channel-resources.md
    - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-directory-time-fields-247/deferred-findings.yaml
    - agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-VIRTUAL-CHANNEL-RESOURCES-248-review.md
quote_reconfirmation:
  Q01:
    record:
      heading: 33221
      tag: 33223
      fence:
      - 33225
      - 33225
      use: 33228
    source:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      version: a039d9803ade
      blob: c94ea649681d
      five:
      - 61841
      - 1136
      - 0
      - 2973
      - 2b63a298f700
      last:
        lines:
        - 1136
        - 1136
        five:
        - 30
        - 1
        - 0
        - 0
        - 2b3286fedfc7
      window:
        lines:
        - 704
        - 704
        five:
        - 55
        - 1
        - 0
        - 3
        - efa5b88867b2
    formal: true
    source_width_and_position: true
    literal_bytes_with_LF: true
    source_fingerprint_matches: true
  Q02:
    record:
      heading: 33230
      tag: 33232
      fence:
      - 33234
      - 33234
      use: 33237
    source:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      version: a039d9803ade
      blob: c94ea649681d
      five:
      - 61841
      - 1136
      - 0
      - 2973
      - 2b63a298f700
      last:
        lines:
        - 1136
        - 1136
        five:
        - 30
        - 1
        - 0
        - 0
        - 2b3286fedfc7
      window:
        lines:
        - 705
        - 705
        five:
        - 57
        - 1
        - 0
        - 3
        - 8cda69b75d62
    formal: true
    source_width_and_position: true
    literal_bytes_with_LF: true
    source_fingerprint_matches: true
  Q03:
    record:
      heading: 33239
      tag: 33241
      fence:
      - 33243
      - 33243
      use: 33246
    source:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      version: a039d9803ade
      blob: c94ea649681d
      five:
      - 61841
      - 1136
      - 0
      - 2973
      - 2b63a298f700
      last:
        lines:
        - 1136
        - 1136
        five:
        - 30
        - 1
        - 0
        - 0
        - 2b3286fedfc7
      window:
        lines:
        - 706
        - 706
        five:
        - 59
        - 1
        - 0
        - 2
        - 68b5e0b14bcd
    formal: true
    source_width_and_position: true
    literal_bytes_with_LF: true
    source_fingerprint_matches: true
  Q04:
    record:
      heading: 33248
      tag: 33250
      fence:
      - 33252
      - 33252
      use: 33255
    source:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      version: a039d9803ade
      blob: c94ea649681d
      five:
      - 61841
      - 1136
      - 0
      - 2973
      - 2b63a298f700
      last:
        lines:
        - 1136
        - 1136
        five:
        - 30
        - 1
        - 0
        - 0
        - 2b3286fedfc7
      window:
        lines:
        - 728
        - 728
        five:
        - 55
        - 1
        - 0
        - 3
        - 9fa19e9f9b1c
    formal: true
    source_width_and_position: true
    literal_bytes_with_LF: true
    source_fingerprint_matches: true
  Q05:
    record:
      heading: 33257
      tag: 33259
      fence:
      - 33261
      - 33261
      use: 33264
    source:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      version: a039d9803ade
      blob: c94ea649681d
      five:
      - 61841
      - 1136
      - 0
      - 2973
      - 2b63a298f700
      last:
        lines:
        - 1136
        - 1136
        five:
        - 30
        - 1
        - 0
        - 0
        - 2b3286fedfc7
      window:
        lines:
        - 1003
        - 1003
        five:
        - 52
        - 1
        - 0
        - 4
        - 364cba938e7c
    formal: true
    source_width_and_position: true
    literal_bytes_with_LF: true
    source_fingerprint_matches: true
  Q06:
    record:
      heading: 33266
      tag: 33268
      fence:
      - 33270
      - 33270
      use: 33273
    source:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      version: a039d9803ade
      blob: c94ea649681d
      five:
      - 61841
      - 1136
      - 0
      - 2973
      - 2b63a298f700
      last:
        lines:
        - 1136
        - 1136
        five:
        - 30
        - 1
        - 0
        - 0
        - 2b3286fedfc7
      window:
        lines:
        - 1004
        - 1004
        five:
        - 69
        - 1
        - 0
        - 3
        - 907ccc232c9c
    formal: true
    source_width_and_position: true
    literal_bytes_with_LF: true
    source_fingerprint_matches: true
  Q07:
    record:
      heading: 33275
      tag: 33277
      fence:
      - 33279
      - 33279
      use: 33282
    source:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      version: a039d9803ade
      blob: c94ea649681d
      five:
      - 61841
      - 1136
      - 0
      - 2973
      - 2b63a298f700
      last:
        lines:
        - 1136
        - 1136
        five:
        - 30
        - 1
        - 0
        - 0
        - 2b3286fedfc7
      window:
        lines:
        - 1005
        - 1005
        five:
        - 50
        - 1
        - 0
        - 4
        - 0ccb43d156a8
    formal: true
    source_width_and_position: true
    literal_bytes_with_LF: true
    source_fingerprint_matches: true
  Q08:
    record:
      heading: 33284
      tag: 33286
      fence:
      - 33288
      - 33288
      use: 33291
    source:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      version: a039d9803ade
      blob: c94ea649681d
      five:
      - 61841
      - 1136
      - 0
      - 2973
      - 2b63a298f700
      last:
        lines:
        - 1136
        - 1136
        five:
        - 30
        - 1
        - 0
        - 0
        - 2b3286fedfc7
      window:
        lines:
        - 1006
        - 1006
        five:
        - 62
        - 1
        - 0
        - 3
        - d4c97c579f58
    formal: true
    source_width_and_position: true
    literal_bytes_with_LF: true
    source_fingerprint_matches: true
  Q09:
    record:
      heading: 33293
      tag: 33295
      fence:
      - 33297
      - 33297
      use: 33300
    source:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      version: a039d9803ade
      blob: c94ea649681d
      five:
      - 61841
      - 1136
      - 0
      - 2973
      - 2b63a298f700
      last:
        lines:
        - 1136
        - 1136
        five:
        - 30
        - 1
        - 0
        - 0
        - 2b3286fedfc7
      window:
        lines:
        - 1007
        - 1007
        five:
        - 73
        - 1
        - 0
        - 2
        - c454fc86c591
    formal: true
    source_width_and_position: true
    literal_bytes_with_LF: true
    source_fingerprint_matches: true
  Q10:
    record:
      heading: 33302
      tag: 33304
      fence:
      - 33306
      - 33306
      use: 33309
    source:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      version: a039d9803ade
      blob: c94ea649681d
      five:
      - 61841
      - 1136
      - 0
      - 2973
      - 2b63a298f700
      last:
        lines:
        - 1136
        - 1136
        five:
        - 30
        - 1
        - 0
        - 0
        - 2b3286fedfc7
      window:
        lines:
        - 1008
        - 1008
        five:
        - 68
        - 1
        - 0
        - 3
        - c8962ae1b7b1
    formal: true
    source_width_and_position: true
    literal_bytes_with_LF: true
    source_fingerprint_matches: true
  Q11:
    record:
      heading: 33311
      tag: 33313
      fence:
      - 33315
      - 33315
      use: 33318
    source:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      version: a039d9803ade
      blob: c94ea649681d
      five:
      - 61841
      - 1136
      - 0
      - 2973
      - 2b63a298f700
      last:
        lines:
        - 1136
        - 1136
        five:
        - 30
        - 1
        - 0
        - 0
        - 2b3286fedfc7
      window:
        lines:
        - 1009
        - 1009
        five:
        - 61
        - 1
        - 0
        - 2
        - ca28e6bd4262
    formal: true
    source_width_and_position: true
    literal_bytes_with_LF: true
    source_fingerprint_matches: true
  Q12:
    record:
      heading: 33320
      tag: 33322
      fence:
      - 33324
      - 33324
      use: 33327
    source:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      version: a039d9803ade
      blob: c94ea649681d
      five:
      - 61841
      - 1136
      - 0
      - 2973
      - 2b63a298f700
      last:
        lines:
        - 1136
        - 1136
        five:
        - 30
        - 1
        - 0
        - 0
        - 2b3286fedfc7
      window:
        lines:
        - 1010
        - 1010
        five:
        - 66
        - 1
        - 0
        - 3
        - 17ce9c498d93
    formal: true
    source_width_and_position: true
    literal_bytes_with_LF: true
    source_fingerprint_matches: true
  Q13:
    record:
      heading: 33329
      tag: 33331
      fence:
      - 33333
      - 33333
      use: 33336
    source:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      version: a039d9803ade
      blob: c94ea649681d
      five:
      - 61841
      - 1136
      - 0
      - 2973
      - 2b63a298f700
      last:
        lines:
        - 1136
        - 1136
        five:
        - 30
        - 1
        - 0
        - 0
        - 2b3286fedfc7
      window:
        lines:
        - 78
        - 78
        five:
        - 46
        - 1
        - 0
        - 6
        - c8c21370b9cc
    formal: true
    source_width_and_position: true
    literal_bytes_with_LF: true
    source_fingerprint_matches: true
  Q14:
    record:
      heading: 33338
      tag: 33340
      fence:
      - 33342
      - 33342
      use: 33345
    source:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      version: a039d9803ade
      blob: c94ea649681d
      five:
      - 61841
      - 1136
      - 0
      - 2973
      - 2b63a298f700
      last:
        lines:
        - 1136
        - 1136
        five:
        - 30
        - 1
        - 0
        - 0
        - 2b3286fedfc7
      window:
        lines:
        - 79
        - 79
        five:
        - 37
        - 1
        - 0
        - 5
        - 86d10b4749c3
    formal: true
    source_width_and_position: true
    literal_bytes_with_LF: true
    source_fingerprint_matches: true
  Q15:
    record:
      heading: 33347
      tag: 33349
      fence:
      - 33351
      - 33351
      use: 33354
    source:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      version: a039d9803ade
      blob: c94ea649681d
      five:
      - 61841
      - 1136
      - 0
      - 2973
      - 2b63a298f700
      last:
        lines:
        - 1136
        - 1136
        five:
        - 30
        - 1
        - 0
        - 0
        - 2b3286fedfc7
      window:
        lines:
        - 80
        - 80
        five:
        - 36
        - 1
        - 0
        - 5
        - 6319303acb34
    formal: true
    source_width_and_position: true
    literal_bytes_with_LF: true
    source_fingerprint_matches: true
  Q16:
    record:
      heading: 33356
      tag: 33358
      fence:
      - 33360
      - 33360
      use: 33363
    source:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      version: a039d9803ade
      blob: c94ea649681d
      five:
      - 61841
      - 1136
      - 0
      - 2973
      - 2b63a298f700
      last:
        lines:
        - 1136
        - 1136
        five:
        - 30
        - 1
        - 0
        - 0
        - 2b3286fedfc7
      window:
        lines:
        - 81
        - 81
        five:
        - 36
        - 1
        - 0
        - 5
        - 3a9bf7b829a5
    formal: true
    source_width_and_position: true
    literal_bytes_with_LF: true
    source_fingerprint_matches: true
  Q17:
    record:
      heading: 33365
      tag: 33367
      fence:
      - 33369
      - 33369
      use: 33372
    source:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      version: a039d9803ade
      blob: c94ea649681d
      five:
      - 61841
      - 1136
      - 0
      - 2973
      - 2b63a298f700
      last:
        lines:
        - 1136
        - 1136
        five:
        - 30
        - 1
        - 0
        - 0
        - 2b3286fedfc7
      window:
        lines:
        - 95
        - 95
        five:
        - 50
        - 1
        - 0
        - 6
        - 2e2ebbadd17a
    formal: true
    source_width_and_position: true
    literal_bytes_with_LF: true
    source_fingerprint_matches: true
  Q18:
    record:
      heading: 33374
      tag: 33376
      fence:
      - 33378
      - 33378
      use: 33381
    source:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      version: a039d9803ade
      blob: c94ea649681d
      five:
      - 61841
      - 1136
      - 0
      - 2973
      - 2b63a298f700
      last:
        lines:
        - 1136
        - 1136
        five:
        - 30
        - 1
        - 0
        - 0
        - 2b3286fedfc7
      window:
        lines:
        - 96
        - 96
        five:
        - 67
        - 1
        - 0
        - 6
        - ca7b1d604367
    formal: true
    source_width_and_position: true
    literal_bytes_with_LF: true
    source_fingerprint_matches: true
  Q19:
    record:
      heading: 33383
      tag: 33385
      fence:
      - 33387
      - 33387
      use: 33390
    source:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      version: a039d9803ade
      blob: c94ea649681d
      five:
      - 61841
      - 1136
      - 0
      - 2973
      - 2b63a298f700
      last:
        lines:
        - 1136
        - 1136
        five:
        - 30
        - 1
        - 0
        - 0
        - 2b3286fedfc7
      window:
        lines:
        - 97
        - 97
        five:
        - 65
        - 1
        - 0
        - 6
        - d88d6522dde4
    formal: true
    source_width_and_position: true
    literal_bytes_with_LF: true
    source_fingerprint_matches: true
  Q20:
    record:
      heading: 33392
      tag: 33394
      fence:
      - 33396
      - 33396
      use: 33399
    source:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      version: a039d9803ade
      blob: c94ea649681d
      five:
      - 61841
      - 1136
      - 0
      - 2973
      - 2b63a298f700
      last:
        lines:
        - 1136
        - 1136
        five:
        - 30
        - 1
        - 0
        - 0
        - 2b3286fedfc7
      window:
        lines:
        - 98
        - 98
        five:
        - 50
        - 1
        - 0
        - 6
        - 63f61ed77789
    formal: true
    source_width_and_position: true
    literal_bytes_with_LF: true
    source_fingerprint_matches: true
  Q21:
    record:
      heading: 33401
      tag: 33403
      fence:
      - 33405
      - 33405
      use: 33408
    source:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      version: a039d9803ade
      blob: c94ea649681d
      five:
      - 61841
      - 1136
      - 0
      - 2973
      - 2b63a298f700
      last:
        lines:
        - 1136
        - 1136
        five:
        - 30
        - 1
        - 0
        - 0
        - 2b3286fedfc7
      window:
        lines:
        - 99
        - 99
        five:
        - 50
        - 1
        - 0
        - 6
        - d5320f272fb6
    formal: true
    source_width_and_position: true
    literal_bytes_with_LF: true
    source_fingerprint_matches: true
  Q22:
    record:
      heading: 33410
      tag: 33412
      fence:
      - 33414
      - 33414
      use: 33417
    source:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      version: a039d9803ade
      blob: c94ea649681d
      five:
      - 61841
      - 1136
      - 0
      - 2973
      - 2b63a298f700
      last:
        lines:
        - 1136
        - 1136
        five:
        - 30
        - 1
        - 0
        - 0
        - 2b3286fedfc7
      window:
        lines:
        - 100
        - 100
        five:
        - 50
        - 1
        - 0
        - 6
        - 87904636acee
    formal: true
    source_width_and_position: true
    literal_bytes_with_LF: true
    source_fingerprint_matches: true
  O01:
    record:
      heading: 33419
      tag: null
      fence:
      - 33422
      - 33427
      use: 33430
    source:
      path: mykernel/drivers/pci/pci.h
      version: a039d9803ade
      blob: 838b762151d2
      five:
      - 28252
      - 822
      - 0
      - 1120
      - ad143ff74cdd
      last:
        lines:
        - 822
        - 822
        five:
        - 27
        - 1
        - 0
        - 0
        - 489a57ee0d9c
      window:
        lines:
        - 615
        - 620
        five:
        - 227
        - 6
        - 0
        - 7
        - 8db7abf4f743
    formal: false
    source_width_and_position: true
    literal_bytes_with_LF: true
    source_fingerprint_matches: true
  O02:
    record:
      heading: 33432
      tag: null
      fence:
      - 33435
      - 33444
      use: 33447
    source:
      path: mykernel/include/linux/device/pci.h
      version: a039d9803ade
      blob: ea7f708f9879
      five:
      - 105777
      - 2815
      - 0
      - 5672
      - 775cc51862f7
      last:
        lines:
        - 2815
        - 2815
        five:
        - 25
        - 1
        - 0
        - 0
        - 7ca1a1370ee2
      window:
        lines:
        - 1505
        - 1514
        five:
        - 363
        - 10
        - 0
        - 11
        - 4a2af8e89ed9
    formal: false
    source_width_and_position: true
    literal_bytes_with_LF: true
    source_fingerprint_matches: true
author_ledger:
- 142
- 1
- 99
- 242
document_status:
  member: R247-01
  old_state: OPEN
  author_action: DOCUMENTATION_CORRECTION_CANDIDATE
  independent_review: PENDING
  collection: D00-247
  current_member: false
notes_for_public_comment: 第249批六件作者稿已冻结。PCIe 可调整 BAR 的支持位、当前码、请求码和传统槽分别取值。18案、12边，两图各216/158/58/158，四案各48/38/10/38。本批 P6 22/22/0，普通窗2。247 作者29/29/0、历史独审29/28/1、正式子集28/28/0，248为36/36/0加一普通窗。R247-01 的 D/E 均独取采纳原件 L8、L19–23，R247-01 和 D00-247 各待独审。旧98门347判据逐门核过，U249-01 首登；作者冻结142/1/99/242。完整本地 P9 与项目运行 NOT_RUN，发表后的作者 G04 待做。MYOS2-LEAD-002-CODEX-EXEC-109，gpt-6.2-sol / max，UNATTESTED。
---
# 第 249 批作者交付清单

在固定源码和 18 个给定普通值案例中求 PCIe 可调整 BAR 的支持集合、当前码、请求码及传统槽位置。两图各 216/158/58/158，四案各 48/38/10/38。读数四项依次为格、有值、缺席、事件。

先读报告，再从 YAML 或 DOT 的案格查值和首停。宏定义及两个普通注释窗见证据。真实设备采用取证门和第 247 批文档补正在延期件。

## 六件与读法

- [MANIFEST.md](MANIFEST.md) · 入口、各件实签、规范与统计。
- [kernel-pcie-resizable-bar-sizes.md](kernel-pcie-resizable-bar-sizes.md) · 结果、十八案、逐边原证及历史用处。
- [facts-and-boundaries.yaml](facts-and-boundaries.yaml) · 按整字重建的有型案格。
- [kernel-pcie-resizable-bar-sizes-paths.dot](kernel-pcie-resizable-bar-sizes-paths.dot) · 按配置字节重建的实际有向图。
- [deferred-findings.yaml](deferred-findings.yaml) · 具名首笔、历史账和延期补正。
- [evidence.md](evidence.md) · 原字引文、图索引及独立补正。

## 按实物复算

每个宏的标签、定义内原行和两图的使用实格已分别回开。P6 22/22/0，仅证据件有正式标签；O01 和 O02 单列。

两份图各按真实案格结果重算，先对全体 432 格，再在首笔、D、T、E、M 五个时点分别取 96 格。五次共有 480 格，同全图的比较合计 912。各次的取数结果、签前次序和字段定位见头部。

历史作者 247 与独审分别用 29/29/0 和 29/28/1，247 正式子集 28/28/0。248 为 36/36/0 和另一普通窗。本批 D 和 E 分别回开具名采纳原件 L8 与 L19–23，第 247 批的文档退回项和单员集合待独审另判。

同一实际功能配置视图、真实大小请求及采用的原证待授权后获取。98 个旧门各以首次原件比较，首登 U249-01。完整本地 P9 与项目运行均为 NOT_RUN。

作者 MYOS2-LEAD-002-CODEX-EXEC-109 · 01a2b86e-3da8-7441-830b-24441adb3fbe · 01a2b86e-4aa4-7a53-baa2-a77ad73fdd8e · gpt-6.2-sol / max · UNATTESTED · 2026-12-28T01:22:44.143977+08:00。
