---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-PCIE-VIRTUAL-CHANNEL-RESOURCES-248
batch: 248
record_type: pcie_virtual_channel_resources_manifest
produced_by: gpt-6.2-sol
model_per_owner: gpt-6.2-sol / max
date: '2026-12-27'
date_timezone: Asia/Shanghai
phase: 2
status: final
evidence_class: 固定原字、有限普通值、作者具名记录
base_snapshot: time @ a039d9803ade（短12）
source_pin_short12: a039d9803ade
publish_release_short12: 2d92b602ff1a
exec_base_short12: 2d007caa6834
read_channel: mixed
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/318-kernel-pcie-virtual-channel-resources-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-DIRECTORY-TIME-FIELDS-247-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-27-fat-directory-time-fields247-reviewed-pcie-virtual-channel-resources248.md
- agent-workspace/conventions.md
- agent-workspace/tasks/00-gpt-task-protocol-v2.md
- agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
- agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md
- mykernel/include/uapi/asm-generic/pci_regs.h
- mykernel/drivers/pci/pci.h
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
- kernel-pcie-virtual-channel-resources.md
- facts-and-boundaries.yaml
- kernel-pcie-virtual-channel-resources-paths.dot
- deferred-findings.yaml
- evidence.md
open_questions:
- R247-01 与 D00-247 各待具名独审。
- U247-01 的同一目录对象与后续采用待授权原证。
- U248-01 的真实 VC 配置视图及工作路径待授权原证。
signed_by: MYOS2-LEAD-002-CODEX-EXEC-108
author_task_id: 01a2b812-54cd-7193-ab70-66a65bbf1760
turn_id: 01a2b812-661c-7233-843f-3c583c3c044e
client_model: gpt-6.2-sol
client_reasoning_effort: max
backend_attestation: UNATTESTED
subscription: existing_only
signed_at: '2026-12-27T23:51:54.155404+08:00'
P13:
  native:
    ordinal: 787
    physical: 788
    utc: '2026-12-27T15:51:53.754Z'
    sha256_short12: 218230c60e47
  last:
  - 71792
  - 71132
  - 0
  - 45
  - 0
  - 71837
  total:
  - 28339950
  - 27813102
  - 0
  - 75220
  - 13244
  - 28415170
  order:
  - input_tokens
  - cached_input_tokens
  - cache_write_input_tokens
  - output_tokens
  - reasoning_output_tokens
  - total_tokens
  peak_input: 447780
  peak_native:
    ordinal: 632
    physical: 633
    utc: '2026-12-27T15:46:39.325Z'
    sha256_short12: b73b8c8a6865
  context_window: 475000
  first_observed:
    ordinal: 25
    physical: 26
    utc: '2026-12-27T15:15:52.059Z'
    sha256_short12: 6268d95ec001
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
author_delivery_status: CANDIDATE_FROZEN
mainline_acceptance: PENDING
actual_G04: PENDING_POST_PUBLICATION
graph_counts:
  matrix_order:
  - 格
  - 有值
  - 缺席
  - 事件
  A:
  - 252
  - 150
  - 102
  - 150
  B:
  - 252
  - 150
  - 102
  - 150
  total:
  - 504
  - 300
  - 204
  - 300
  A_sample:
  - 56
  - 43
  - 13
  - 43
  B_sample:
  - 56
  - 43
  - 13
  - 43
  sample_total:
  - 112
  - 86
  - 26
  - 86
graph_reopen:
  stage: M
  sample_sha256_short12: bc34bf603de0
  native_return:
    ordinal: 769
    physical: 770
    utc: '2026-12-27T15:51:24.453Z'
    sha256_short12: d4fbe48aa184
  read_started: '2026-12-27T23:51:24.214169+08:00'
  read_completed: '2026-12-27T23:51:24.434416+08:00'
  sample_cases:
  - C02
  - C04
  - C07
  - C10
  actual_counts:
    A:
    - 56
    - 43
    - 13
    - 43
    B:
    - 56
    - 43
    - 13
    - 43
  graphs:
    A:
      name: facts-and-boundaries.yaml
      blob: a9a9365af4a4
      five:
      - 476896
      - 701
      - 0
      - 0
      - 727adf43a61e
      last:
        lines:
        - 701
        - 701
        five:
        - 671
        - 1
        - 0
        - 0
        - 5faa7a9c352e
      signed_at: '2026-12-27T23:26:48.634112+08:00'
      definitions:
        E01:
          lines:
          - 416
          - 416
          five:
          - 116
          - 1
          - 0
          - 0
          - 408bb00cb750
        E02:
          lines:
          - 417
          - 417
          five:
          - 130
          - 1
          - 0
          - 0
          - 40107c5f6fcf
        E03:
          lines:
          - 418
          - 418
          five:
          - 145
          - 1
          - 0
          - 0
          - d6f6bbf03c5e
        E04:
          lines:
          - 419
          - 419
          five:
          - 170
          - 1
          - 0
          - 0
          - dcc6da1cab5a
        E05:
          lines:
          - 420
          - 420
          five:
          - 116
          - 1
          - 0
          - 0
          - 7ba2ef5c4f39
        E06:
          lines:
          - 421
          - 421
          five:
          - 120
          - 1
          - 0
          - 0
          - a74f2381e1b2
        E07:
          lines:
          - 422
          - 422
          five:
          - 168
          - 1
          - 0
          - 0
          - 8ad43c78338b
        E08:
          lines:
          - 423
          - 423
          five:
          - 209
          - 1
          - 0
          - 0
          - eb38b435572a
        E09:
          lines:
          - 424
          - 424
          five:
          - 167
          - 1
          - 0
          - 0
          - 32287b133e51
        E10:
          lines:
          - 425
          - 425
          five:
          - 137
          - 1
          - 0
          - 0
          - 94a1870b2604
        E11:
          lines:
          - 426
          - 426
          five:
          - 154
          - 1
          - 0
          - 0
          - 0ec16ffa06fc
        E12:
          lines:
          - 427
          - 427
          five:
          - 179
          - 1
          - 0
          - 0
          - 007f68aae510
        E13:
          lines:
          - 428
          - 428
          five:
          - 193
          - 1
          - 0
          - 0
          - 42d1c85b8fd4
        E14:
          lines:
          - 429
          - 429
          five:
          - 206
          - 1
          - 0
          - 0
          - 9b79074f2fe1
      tallies:
        full:
        - 252
        - 150
        - 102
        - 150
        by_edge:
          E01:
          - 18
          - 16
          - 2
          - 16
          E02:
          - 18
          - 14
          - 4
          - 14
          E03:
          - 18
          - 13
          - 5
          - 13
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
          - 13
          - 5
          - 13
          E07:
          - 18
          - 11
          - 7
          - 11
          E08:
          - 18
          - 10
          - 8
          - 10
          E09:
          - 18
          - 8
          - 10
          - 8
          E10:
          - 18
          - 8
          - 10
          - 8
          E11:
          - 18
          - 9
          - 9
          - 9
          E12:
          - 18
          - 7
          - 11
          - 7
          E13:
          - 18
          - 9
          - 9
          - 9
          E14:
          - 18
          - 6
          - 12
          - 6
        by_case:
          C01:
          - 14
          - 14
          - 0
          - 14
          C02:
          - 14
          - 14
          - 0
          - 14
          C03:
          - 14
          - 14
          - 0
          - 14
          C04:
          - 14
          - 14
          - 0
          - 14
          C05:
          - 14
          - 6
          - 8
          - 6
          C06:
          - 14
          - 6
          - 8
          - 6
          C07:
          - 14
          - 5
          - 9
          - 5
          C08:
          - 14
          - 11
          - 3
          - 11
          C09:
          - 14
          - 11
          - 3
          - 11
          C10:
          - 14
          - 10
          - 4
          - 10
          C11:
          - 14
          - 6
          - 8
          - 6
          C12:
          - 14
          - 1
          - 13
          - 1
          C13:
          - 14
          - 0
          - 14
          - 0
          C14:
          - 14
          - 1
          - 13
          - 1
          C15:
          - 14
          - 0
          - 14
          - 0
          C16:
          - 14
          - 11
          - 3
          - 11
          C17:
          - 14
          - 14
          - 0
          - 14
          C18:
          - 14
          - 12
          - 2
          - 12
        sample:
        - 56
        - 43
        - 13
        - 43
    B:
      name: kernel-pcie-virtual-channel-resources-paths.dot
      blob: 1a76299bfb92
      five:
      - 546603
      - 685
      - 0
      - 0
      - 8ceed4be263e
      last:
        lines:
        - 685
        - 685
        five:
        - 2
        - 1
        - 0
        - 0
        - 412ca345ccf7
      signed_at: '2026-12-27T23:26:48.652702+08:00'
      definitions:
        E01:
          lines:
          - 418
          - 418
          five:
          - 174
          - 1
          - 0
          - 0
          - b769d454adcb
        E02:
          lines:
          - 437
          - 437
          five:
          - 191
          - 1
          - 0
          - 0
          - 977fd0e9b0ff
        E03:
          lines:
          - 456
          - 456
          five:
          - 218
          - 1
          - 0
          - 0
          - 9c80b0682c3f
        E04:
          lines:
          - 475
          - 475
          five:
          - 252
          - 1
          - 0
          - 0
          - ac526040f4f2
        E05:
          lines:
          - 494
          - 494
          five:
          - 184
          - 1
          - 0
          - 0
          - f8e75c00b549
        E06:
          lines:
          - 513
          - 513
          five:
          - 191
          - 1
          - 0
          - 0
          - 9778ecebfaf4
        E07:
          lines:
          - 532
          - 532
          five:
          - 249
          - 1
          - 0
          - 0
          - f01addb16216
        E08:
          lines:
          - 551
          - 551
          five:
          - 301
          - 1
          - 0
          - 0
          - 67a76e3d76c9
        E09:
          lines:
          - 570
          - 570
          five:
          - 253
          - 1
          - 0
          - 0
          - cbd5e23cc21c
        E10:
          lines:
          - 589
          - 589
          five:
          - 216
          - 1
          - 0
          - 0
          - d55c4bc70785
        E11:
          lines:
          - 608
          - 608
          five:
          - 240
          - 1
          - 0
          - 0
          - c1925fb9276c
        E12:
          lines:
          - 627
          - 627
          five:
          - 271
          - 1
          - 0
          - 0
          - 50949456bb6d
        E13:
          lines:
          - 646
          - 646
          five:
          - 293
          - 1
          - 0
          - 0
          - e55ca2f06220
        E14:
          lines:
          - 665
          - 665
          five:
          - 302
          - 1
          - 0
          - 0
          - 139a32313938
      tallies:
        full:
        - 252
        - 150
        - 102
        - 150
        by_edge:
          E01:
          - 18
          - 16
          - 2
          - 16
          E02:
          - 18
          - 14
          - 4
          - 14
          E03:
          - 18
          - 13
          - 5
          - 13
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
          - 13
          - 5
          - 13
          E07:
          - 18
          - 11
          - 7
          - 11
          E08:
          - 18
          - 10
          - 8
          - 10
          E09:
          - 18
          - 8
          - 10
          - 8
          E10:
          - 18
          - 8
          - 10
          - 8
          E11:
          - 18
          - 9
          - 9
          - 9
          E12:
          - 18
          - 7
          - 11
          - 7
          E13:
          - 18
          - 9
          - 9
          - 9
          E14:
          - 18
          - 6
          - 12
          - 6
        by_case:
          C01:
          - 14
          - 14
          - 0
          - 14
          C02:
          - 14
          - 14
          - 0
          - 14
          C03:
          - 14
          - 14
          - 0
          - 14
          C04:
          - 14
          - 14
          - 0
          - 14
          C05:
          - 14
          - 6
          - 8
          - 6
          C06:
          - 14
          - 6
          - 8
          - 6
          C07:
          - 14
          - 5
          - 9
          - 5
          C08:
          - 14
          - 11
          - 3
          - 11
          C09:
          - 14
          - 11
          - 3
          - 11
          C10:
          - 14
          - 10
          - 4
          - 10
          C11:
          - 14
          - 6
          - 8
          - 6
          C12:
          - 14
          - 1
          - 13
          - 1
          C13:
          - 14
          - 0
          - 14
          - 0
          C14:
          - 14
          - 1
          - 13
          - 1
          C15:
          - 14
          - 0
          - 14
          - 0
          C16:
          - 14
          - 11
          - 3
          - 11
          C17:
          - 14
          - 14
          - 0
          - 14
          C18:
          - 14
          - 12
          - 2
          - 12
        sample:
        - 56
        - 43
        - 13
        - 43
  note: 每份以实际文件顺次重开；相同载荷分别计算来源行和含尾签。
selected_P9:
- 1
- 2
- 3
- 4
- 5
- 7
- 8
- 9
- 11
- 13
no_change_P9:
- 6
- 10
- 12
branch_canary_quotes:
- "\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\"
- "\tthis_cpu = smp_processor_id();"
branch_canary_originals:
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
      quote: "\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\\n"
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
      quote: "\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\\n"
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
      quote: "\t-m64 -mcmodel=large -fPIE \\\n"
    counts:
    - 1
    - 1
    - 0
    - 0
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
      quote: "\tthis_cpu = smp_processor_id();\n"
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
      quote: "\tthis_cpu = smp_processor_id();\n"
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
      quote: "\tthis_cpu = raw_smp_processor_id();\n"
    counts:
    - 1
    - 1
    - 0
    - 0
symbols_referenced:
- PCI_EXT_CAP_ID
- PCI_EXT_CAP_VER
- PCI_EXT_CAP_NEXT
- PCI_EXT_CAP_ID_VC
- PCI_EXT_CAP_ID_MFVC
- PCI_EXT_CAP_ID_VC9
- PCI_VC_PORT_CAP1
- PCI_VC_CAP1_EVCC
- PCI_VC_CAP1_LPEVCC
- PCI_VC_CAP1_ARB_SIZE
- PCI_VC_PORT_CAP2
- PCI_VC_CAP2_32_PHASE
- PCI_VC_CAP2_64_PHASE
- PCI_VC_CAP2_128_PHASE
- PCI_VC_CAP2_ARB_OFF
- PCI_VC_PORT_CTRL
- PCI_VC_PORT_CTRL_LOAD_TABLE
- PCI_VC_PORT_STATUS
- PCI_VC_PORT_STATUS_TABLE
- PCI_VC_RES_CAP
- PCI_VC_RES_CAP_32_PHASE
- PCI_VC_RES_CAP_64_PHASE
- PCI_VC_RES_CAP_128_PHASE
- PCI_VC_RES_CAP_128_PHASE_TB
- PCI_VC_RES_CAP_256_PHASE
- PCI_VC_RES_CAP_ARB_OFF
- PCI_VC_RES_CTRL
- PCI_VC_RES_CTRL_LOAD_TABLE
- PCI_VC_RES_CTRL_ARB_SELECT
- PCI_VC_RES_CTRL_ID
- PCI_VC_RES_CTRL_ENABLE
- PCI_VC_RES_STATUS
- PCI_VC_RES_STATUS_TABLE
- PCI_VC_RES_STATUS_NEGO
- PCI_CAP_VC_BASE_SIZEOF
- PCI_CAP_VC_PER_VC_SIZEOF
startup_selfcheck_quote: 2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。
startup_originals:
  conventions:
    path: agent-workspace/conventions.md
    version: 2d92b602ff1a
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
    quote: 2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。
  P2:
    path: agent-workspace/tasks/00-gpt-task-protocol-v2.md
    version: 2d92b602ff1a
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
    quote: '## P2 · 引文锚定（每条 ⟦VERIFIED] 的最低要求）'
    quote_encoding: U+27E6 表示原行的 U+005B，避免计为本件正式引文。
  retry:
    path: agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md
    version: 2d92b602ff1a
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
    quote: “GitHub暂态异常不因一次失败直接停工；先核远端是否已写成，再按63号间隔重试，通常首次加三次。保持expected-head/force=false；未知并行写入不覆盖。记录实际重试和回读结果，不能把工具缺失推断成没有仓库权限。”
G01_refs:
  lead:
    ref: refs/remotes/origin/agent/MYOS2-LEAD-002
    commit: 2d92b602ff1a
    actual_type: commit
  exec:
    ref: refs/remotes/origin/claude/dazzling-cori-q0dnyt
    commit: 2d007caa6834
    actual_type: commit
  time:
    ref: refs/remotes/origin/time
    commit: a039d9803ade
    actual_type: commit
  master:
    ref: refs/remotes/origin/master
    commit: 265f8a5a04cd
    actual_type: commit
config_context:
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
    - 61
    five:
    - 127
    - 4
    - 0
    - 3
    - ba2bca9d179c
self_check:
  verified_claims: 36
  quotes_reconfirmed: 36
  downgraded_to_inferred: 0
P6_by_piece:
  M: 0
  T: 0
  A: 0
  B: 0
  D: 0
  E: 36
ordinary_source_count: 1
P1_expected_zero_by_filename:
  MANIFEST.md: 0
  kernel-pcie-virtual-channel-resources.md: 0
  facts-and-boundaries.yaml: 0
  kernel-pcie-virtual-channel-resources-paths.dot: 0
  deferred-findings.yaml: 0
  evidence.md: 0
previous_247_author_P6:
- 29
- 29
- 0
previous_247_recheck_P6:
- 29
- 28
- 1
author_frozen_count:
- 142
- 1
- 98
- 241
prior_247_frozen_count:
- 139
- 3
- 97
- 239
prior_247_independent_count:
- 142
- 1
- 97
- 240
old_D00_247_status: OPEN_PENDING_INDEPENDENT_REVIEW
old_R247_01_status: OPEN_PENDING_INDEPENDENT_REVIEW
first_G00:
  at: '2026-12-27T23:21:31+08:00'
  candidate_empty: true
  unique_publisher: MYOS2-A-X18
  old_exec_non_tree: 2812
  lock_free: true
  positive_marks: 883
  negative_marks: 3111
  discussion:
    '16':
      head: 〔受限原值见原签〕
      base_metadata: 〔受限原值见原签〕
      body_utf16_length: 65532
      body_fingerprint: 3c8e3dd980873053
      pages:
        issue-comments:
        - 85
        - 0
        inline-comments:
        - 0
        reviews:
        - 1
        - 0
      counts:
        issue-comments: 85
        inline-comments: 0
        reviews: 1
      fourfield_fingerprint: ac4fd2b3beb7853f
    '17':
      head: 〔受限原值见原签〕
      base_metadata: 〔受限原值见原签〕
      body_utf16_length: 65507
      body_fingerprint: e242a2cbaab799f2
      pages:
        issue-comments:
        - 100
        - 100
        - 100
        - 100
        - 97
        - 0
        inline-comments:
        - 0
        reviews:
        - 30
        - 0
      counts:
        issue-comments: 497
        inline-comments: 0
        reviews: 30
      fourfield_fingerprint: 12da778875619fb9
actual_rule_loading:
  required_entries: 28
  complete_segments: 13
  version: MA 1.1-r10.359；Mne任务局部；MyOS2 十六项
  ledger_short12: e8814084a1dc
  last_segment: 89
  last_line: 572
  last_confirmation:
    ordinal: 94
    physical: 95
    utc: '2026-12-27T15:16:47.300Z'
    sha256_short12: 299511a33467
  fixed_release:
    contract:
      path: agent-workspace/lead/MYOS2-LEAD-002/318-kernel-pcie-virtual-channel-resources-contract.md
      commit: 2d92b602ff1a
      blob: dc1b8d3df88c
      five:
      - 43813
      - 304
      - 0
      - 0
      - ae8eb7788c7f
      last: a07bc7955a3b
      segments:
      - lines:
        - 1
        - 200
        span_short12: d110a1f1a15e
        native:
          ordinal: 159
          physical: 160
          utc: '2026-12-27T15:17:59.604Z'
          sha256_short12: 5081e980e4c4
      - lines:
        - 201
        - 304
        span_short12: 6e6aa205639d
        native:
          ordinal: 113
          physical: 114
          utc: '2026-12-27T15:17:20.231Z'
          sha256_short12: 847e3c383812
    review:
      path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-DIRECTORY-TIME-FIELDS-247-review.md
      commit: 2d92b602ff1a
      blob: b7c6bb58f22e
      five:
      - 238736
      - 589
      - 0
      - 0
      - 45db09bc585a
      last: 12ea4b764eac
      segments:
      - lines:
        - 1
        - 220
        span_short12: beab9e699992
        native:
          ordinal: 118
          physical: 119
          utc: '2026-12-27T15:17:24.343Z'
          sha256_short12: f390d3cc7732
      - lines:
        - 221
        - 340
        span_short12: 00e8f7e21a44
        native:
          ordinal: 123
          physical: 124
          utc: '2026-12-27T15:17:28.923Z'
          sha256_short12: b3762b91f798
      - lines:
        - 341
        - 394
        span_short12: d9e6a32187f4
        native:
          ordinal: 132
          physical: 133
          utc: '2026-12-27T15:17:35.535Z'
          sha256_short12: e6a82460b399
      - lines:
        - 395
        - 444
        span_short12: 3464b42aa210
        native:
          ordinal: 137
          physical: 138
          utc: '2026-12-27T15:17:39.341Z'
          sha256_short12: bfa87329b2b2
      - lines:
        - 445
        - 488
        span_short12: eb7035cc84bd
        native:
          ordinal: 142
          physical: 143
          utc: '2026-12-27T15:17:43.530Z'
          sha256_short12: 1d0dbe757e5f
      - lines:
        - 489
        - 533
        span_short12: 2db4bde6b5f1
        native:
          ordinal: 147
          physical: 148
          utc: '2026-12-27T15:17:47.689Z'
          sha256_short12: d82c30b9d50a
      - lines:
        - 534
        - 589
        span_short12: 1a6ea4086d18
        native:
          ordinal: 152
          physical: 153
          utc: '2026-12-27T15:17:51.212Z'
          sha256_short12: b9857a4eb4cf
    I247:
      AD247_outer:
      - 88
      - 589
      I247_inner:
      - 1
      - 502
      start_byte: 4329
      identity: EXACT_BYTES_UNIQUE
      five:
      - 234407
      - 502
      - 0
      - 0
      - 96634555d1c7
      first: f52d711103d5
      last: 12ea4b764eac
      ledger_span:
      - 342
      - 581
      inner_ledger_span:
      - 255
      - 494
      ledger_span_sha: fe4145249ed5
    checkpoint:
      path: agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-27-fat-directory-time-fields247-reviewed-pcie-virtual-channel-resources248.md
      commit: 2d92b602ff1a
      blob: a136fd38fe0f
      five:
      - 14723
      - 203
      - 0
      - 0
      - 7141e9d76ba8
      last: d03123dd61df
      segments:
      - lines:
        - 1
        - 203
        span_short12: 7141e9d76ba8
        native:
          ordinal: 159
          physical: 160
          utc: '2026-12-27T15:17:59.604Z'
          sha256_short12: 5081e980e4c4
  first_G00_return:
    ordinal: 258
    physical: 259
    utc: '2026-12-27T15:21:31.775Z'
    sha256_short12: ca6b2c8fddb8
independent_stages:
  FIRST:
    stage: FIRST
    sample_sha256_short12: 095b589a6db4
    native_return:
      ordinal: 360
      physical: 361
      utc: '2026-12-27T15:31:28.421Z'
      sha256_short12: 1c8b86769d37
    read_started: '2026-12-27T23:31:28.235962+08:00'
    read_completed: '2026-12-27T23:31:28.408469+08:00'
    sample_cases:
    - C02
    - C04
    - C07
    - C10
    actual_counts:
      A:
      - 56
      - 43
      - 13
      - 43
      B:
      - 56
      - 43
      - 13
      - 43
    graphs:
      A:
        name: facts-and-boundaries.yaml
        blob: a9a9365af4a4
        five:
        - 476896
        - 701
        - 0
        - 0
        - 727adf43a61e
        last:
          lines:
          - 701
          - 701
          five:
          - 671
          - 1
          - 0
          - 0
          - 5faa7a9c352e
        signed_at: '2026-12-27T23:26:48.634112+08:00'
        definitions:
          E01:
            lines:
            - 416
            - 416
            five:
            - 116
            - 1
            - 0
            - 0
            - 408bb00cb750
          E02:
            lines:
            - 417
            - 417
            five:
            - 130
            - 1
            - 0
            - 0
            - 40107c5f6fcf
          E03:
            lines:
            - 418
            - 418
            five:
            - 145
            - 1
            - 0
            - 0
            - d6f6bbf03c5e
          E04:
            lines:
            - 419
            - 419
            five:
            - 170
            - 1
            - 0
            - 0
            - dcc6da1cab5a
          E05:
            lines:
            - 420
            - 420
            five:
            - 116
            - 1
            - 0
            - 0
            - 7ba2ef5c4f39
          E06:
            lines:
            - 421
            - 421
            five:
            - 120
            - 1
            - 0
            - 0
            - a74f2381e1b2
          E07:
            lines:
            - 422
            - 422
            five:
            - 168
            - 1
            - 0
            - 0
            - 8ad43c78338b
          E08:
            lines:
            - 423
            - 423
            five:
            - 209
            - 1
            - 0
            - 0
            - eb38b435572a
          E09:
            lines:
            - 424
            - 424
            five:
            - 167
            - 1
            - 0
            - 0
            - 32287b133e51
          E10:
            lines:
            - 425
            - 425
            five:
            - 137
            - 1
            - 0
            - 0
            - 94a1870b2604
          E11:
            lines:
            - 426
            - 426
            five:
            - 154
            - 1
            - 0
            - 0
            - 0ec16ffa06fc
          E12:
            lines:
            - 427
            - 427
            five:
            - 179
            - 1
            - 0
            - 0
            - 007f68aae510
          E13:
            lines:
            - 428
            - 428
            five:
            - 193
            - 1
            - 0
            - 0
            - 42d1c85b8fd4
          E14:
            lines:
            - 429
            - 429
            five:
            - 206
            - 1
            - 0
            - 0
            - 9b79074f2fe1
        tallies:
          full:
          - 252
          - 150
          - 102
          - 150
          by_edge:
            E01:
            - 18
            - 16
            - 2
            - 16
            E02:
            - 18
            - 14
            - 4
            - 14
            E03:
            - 18
            - 13
            - 5
            - 13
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
            - 13
            - 5
            - 13
            E07:
            - 18
            - 11
            - 7
            - 11
            E08:
            - 18
            - 10
            - 8
            - 10
            E09:
            - 18
            - 8
            - 10
            - 8
            E10:
            - 18
            - 8
            - 10
            - 8
            E11:
            - 18
            - 9
            - 9
            - 9
            E12:
            - 18
            - 7
            - 11
            - 7
            E13:
            - 18
            - 9
            - 9
            - 9
            E14:
            - 18
            - 6
            - 12
            - 6
          by_case:
            C01:
            - 14
            - 14
            - 0
            - 14
            C02:
            - 14
            - 14
            - 0
            - 14
            C03:
            - 14
            - 14
            - 0
            - 14
            C04:
            - 14
            - 14
            - 0
            - 14
            C05:
            - 14
            - 6
            - 8
            - 6
            C06:
            - 14
            - 6
            - 8
            - 6
            C07:
            - 14
            - 5
            - 9
            - 5
            C08:
            - 14
            - 11
            - 3
            - 11
            C09:
            - 14
            - 11
            - 3
            - 11
            C10:
            - 14
            - 10
            - 4
            - 10
            C11:
            - 14
            - 6
            - 8
            - 6
            C12:
            - 14
            - 1
            - 13
            - 1
            C13:
            - 14
            - 0
            - 14
            - 0
            C14:
            - 14
            - 1
            - 13
            - 1
            C15:
            - 14
            - 0
            - 14
            - 0
            C16:
            - 14
            - 11
            - 3
            - 11
            C17:
            - 14
            - 14
            - 0
            - 14
            C18:
            - 14
            - 12
            - 2
            - 12
          sample:
          - 56
          - 43
          - 13
          - 43
      B:
        name: kernel-pcie-virtual-channel-resources-paths.dot
        blob: 1a76299bfb92
        five:
        - 546603
        - 685
        - 0
        - 0
        - 8ceed4be263e
        last:
          lines:
          - 685
          - 685
          five:
          - 2
          - 1
          - 0
          - 0
          - 412ca345ccf7
        signed_at: '2026-12-27T23:26:48.652702+08:00'
        definitions:
          E01:
            lines:
            - 418
            - 418
            five:
            - 174
            - 1
            - 0
            - 0
            - b769d454adcb
          E02:
            lines:
            - 437
            - 437
            five:
            - 191
            - 1
            - 0
            - 0
            - 977fd0e9b0ff
          E03:
            lines:
            - 456
            - 456
            five:
            - 218
            - 1
            - 0
            - 0
            - 9c80b0682c3f
          E04:
            lines:
            - 475
            - 475
            five:
            - 252
            - 1
            - 0
            - 0
            - ac526040f4f2
          E05:
            lines:
            - 494
            - 494
            five:
            - 184
            - 1
            - 0
            - 0
            - f8e75c00b549
          E06:
            lines:
            - 513
            - 513
            five:
            - 191
            - 1
            - 0
            - 0
            - 9778ecebfaf4
          E07:
            lines:
            - 532
            - 532
            five:
            - 249
            - 1
            - 0
            - 0
            - f01addb16216
          E08:
            lines:
            - 551
            - 551
            five:
            - 301
            - 1
            - 0
            - 0
            - 67a76e3d76c9
          E09:
            lines:
            - 570
            - 570
            five:
            - 253
            - 1
            - 0
            - 0
            - cbd5e23cc21c
          E10:
            lines:
            - 589
            - 589
            five:
            - 216
            - 1
            - 0
            - 0
            - d55c4bc70785
          E11:
            lines:
            - 608
            - 608
            five:
            - 240
            - 1
            - 0
            - 0
            - c1925fb9276c
          E12:
            lines:
            - 627
            - 627
            five:
            - 271
            - 1
            - 0
            - 0
            - 50949456bb6d
          E13:
            lines:
            - 646
            - 646
            five:
            - 293
            - 1
            - 0
            - 0
            - e55ca2f06220
          E14:
            lines:
            - 665
            - 665
            five:
            - 302
            - 1
            - 0
            - 0
            - 139a32313938
        tallies:
          full:
          - 252
          - 150
          - 102
          - 150
          by_edge:
            E01:
            - 18
            - 16
            - 2
            - 16
            E02:
            - 18
            - 14
            - 4
            - 14
            E03:
            - 18
            - 13
            - 5
            - 13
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
            - 13
            - 5
            - 13
            E07:
            - 18
            - 11
            - 7
            - 11
            E08:
            - 18
            - 10
            - 8
            - 10
            E09:
            - 18
            - 8
            - 10
            - 8
            E10:
            - 18
            - 8
            - 10
            - 8
            E11:
            - 18
            - 9
            - 9
            - 9
            E12:
            - 18
            - 7
            - 11
            - 7
            E13:
            - 18
            - 9
            - 9
            - 9
            E14:
            - 18
            - 6
            - 12
            - 6
          by_case:
            C01:
            - 14
            - 14
            - 0
            - 14
            C02:
            - 14
            - 14
            - 0
            - 14
            C03:
            - 14
            - 14
            - 0
            - 14
            C04:
            - 14
            - 14
            - 0
            - 14
            C05:
            - 14
            - 6
            - 8
            - 6
            C06:
            - 14
            - 6
            - 8
            - 6
            C07:
            - 14
            - 5
            - 9
            - 5
            C08:
            - 14
            - 11
            - 3
            - 11
            C09:
            - 14
            - 11
            - 3
            - 11
            C10:
            - 14
            - 10
            - 4
            - 10
            C11:
            - 14
            - 6
            - 8
            - 6
            C12:
            - 14
            - 1
            - 13
            - 1
            C13:
            - 14
            - 0
            - 14
            - 0
            C14:
            - 14
            - 1
            - 13
            - 1
            C15:
            - 14
            - 0
            - 14
            - 0
            C16:
            - 14
            - 11
            - 3
            - 11
            C17:
            - 14
            - 14
            - 0
            - 14
            C18:
            - 14
            - 12
            - 2
            - 12
          sample:
          - 56
          - 43
          - 13
          - 43
    note: 每份以实际文件顺次重开；相同载荷分别计算来源行和含尾签。
  D:
    stage: D
    sample_sha256_short12: a5bd3269c0f6
    native_return:
      ordinal: 733
      physical: 734
      utc: '2026-12-27T15:50:38.982Z'
      sha256_short12: 9f5a65ed1ec0
    read_started: '2026-12-27T23:50:38.768543+08:00'
    read_completed: '2026-12-27T23:50:38.939861+08:00'
    sample_cases:
    - C02
    - C04
    - C07
    - C10
    actual_counts:
      A:
      - 56
      - 43
      - 13
      - 43
      B:
      - 56
      - 43
      - 13
      - 43
    graphs:
      A:
        name: facts-and-boundaries.yaml
        blob: a9a9365af4a4
        five:
        - 476896
        - 701
        - 0
        - 0
        - 727adf43a61e
        last:
          lines:
          - 701
          - 701
          five:
          - 671
          - 1
          - 0
          - 0
          - 5faa7a9c352e
        signed_at: '2026-12-27T23:26:48.634112+08:00'
        definitions:
          E01:
            lines:
            - 416
            - 416
            five:
            - 116
            - 1
            - 0
            - 0
            - 408bb00cb750
          E02:
            lines:
            - 417
            - 417
            five:
            - 130
            - 1
            - 0
            - 0
            - 40107c5f6fcf
          E03:
            lines:
            - 418
            - 418
            five:
            - 145
            - 1
            - 0
            - 0
            - d6f6bbf03c5e
          E04:
            lines:
            - 419
            - 419
            five:
            - 170
            - 1
            - 0
            - 0
            - dcc6da1cab5a
          E05:
            lines:
            - 420
            - 420
            five:
            - 116
            - 1
            - 0
            - 0
            - 7ba2ef5c4f39
          E06:
            lines:
            - 421
            - 421
            five:
            - 120
            - 1
            - 0
            - 0
            - a74f2381e1b2
          E07:
            lines:
            - 422
            - 422
            five:
            - 168
            - 1
            - 0
            - 0
            - 8ad43c78338b
          E08:
            lines:
            - 423
            - 423
            five:
            - 209
            - 1
            - 0
            - 0
            - eb38b435572a
          E09:
            lines:
            - 424
            - 424
            five:
            - 167
            - 1
            - 0
            - 0
            - 32287b133e51
          E10:
            lines:
            - 425
            - 425
            five:
            - 137
            - 1
            - 0
            - 0
            - 94a1870b2604
          E11:
            lines:
            - 426
            - 426
            five:
            - 154
            - 1
            - 0
            - 0
            - 0ec16ffa06fc
          E12:
            lines:
            - 427
            - 427
            five:
            - 179
            - 1
            - 0
            - 0
            - 007f68aae510
          E13:
            lines:
            - 428
            - 428
            five:
            - 193
            - 1
            - 0
            - 0
            - 42d1c85b8fd4
          E14:
            lines:
            - 429
            - 429
            five:
            - 206
            - 1
            - 0
            - 0
            - 9b79074f2fe1
        tallies:
          full:
          - 252
          - 150
          - 102
          - 150
          by_edge:
            E01:
            - 18
            - 16
            - 2
            - 16
            E02:
            - 18
            - 14
            - 4
            - 14
            E03:
            - 18
            - 13
            - 5
            - 13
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
            - 13
            - 5
            - 13
            E07:
            - 18
            - 11
            - 7
            - 11
            E08:
            - 18
            - 10
            - 8
            - 10
            E09:
            - 18
            - 8
            - 10
            - 8
            E10:
            - 18
            - 8
            - 10
            - 8
            E11:
            - 18
            - 9
            - 9
            - 9
            E12:
            - 18
            - 7
            - 11
            - 7
            E13:
            - 18
            - 9
            - 9
            - 9
            E14:
            - 18
            - 6
            - 12
            - 6
          by_case:
            C01:
            - 14
            - 14
            - 0
            - 14
            C02:
            - 14
            - 14
            - 0
            - 14
            C03:
            - 14
            - 14
            - 0
            - 14
            C04:
            - 14
            - 14
            - 0
            - 14
            C05:
            - 14
            - 6
            - 8
            - 6
            C06:
            - 14
            - 6
            - 8
            - 6
            C07:
            - 14
            - 5
            - 9
            - 5
            C08:
            - 14
            - 11
            - 3
            - 11
            C09:
            - 14
            - 11
            - 3
            - 11
            C10:
            - 14
            - 10
            - 4
            - 10
            C11:
            - 14
            - 6
            - 8
            - 6
            C12:
            - 14
            - 1
            - 13
            - 1
            C13:
            - 14
            - 0
            - 14
            - 0
            C14:
            - 14
            - 1
            - 13
            - 1
            C15:
            - 14
            - 0
            - 14
            - 0
            C16:
            - 14
            - 11
            - 3
            - 11
            C17:
            - 14
            - 14
            - 0
            - 14
            C18:
            - 14
            - 12
            - 2
            - 12
          sample:
          - 56
          - 43
          - 13
          - 43
      B:
        name: kernel-pcie-virtual-channel-resources-paths.dot
        blob: 1a76299bfb92
        five:
        - 546603
        - 685
        - 0
        - 0
        - 8ceed4be263e
        last:
          lines:
          - 685
          - 685
          five:
          - 2
          - 1
          - 0
          - 0
          - 412ca345ccf7
        signed_at: '2026-12-27T23:26:48.652702+08:00'
        definitions:
          E01:
            lines:
            - 418
            - 418
            five:
            - 174
            - 1
            - 0
            - 0
            - b769d454adcb
          E02:
            lines:
            - 437
            - 437
            five:
            - 191
            - 1
            - 0
            - 0
            - 977fd0e9b0ff
          E03:
            lines:
            - 456
            - 456
            five:
            - 218
            - 1
            - 0
            - 0
            - 9c80b0682c3f
          E04:
            lines:
            - 475
            - 475
            five:
            - 252
            - 1
            - 0
            - 0
            - ac526040f4f2
          E05:
            lines:
            - 494
            - 494
            five:
            - 184
            - 1
            - 0
            - 0
            - f8e75c00b549
          E06:
            lines:
            - 513
            - 513
            five:
            - 191
            - 1
            - 0
            - 0
            - 9778ecebfaf4
          E07:
            lines:
            - 532
            - 532
            five:
            - 249
            - 1
            - 0
            - 0
            - f01addb16216
          E08:
            lines:
            - 551
            - 551
            five:
            - 301
            - 1
            - 0
            - 0
            - 67a76e3d76c9
          E09:
            lines:
            - 570
            - 570
            five:
            - 253
            - 1
            - 0
            - 0
            - cbd5e23cc21c
          E10:
            lines:
            - 589
            - 589
            five:
            - 216
            - 1
            - 0
            - 0
            - d55c4bc70785
          E11:
            lines:
            - 608
            - 608
            five:
            - 240
            - 1
            - 0
            - 0
            - c1925fb9276c
          E12:
            lines:
            - 627
            - 627
            five:
            - 271
            - 1
            - 0
            - 0
            - 50949456bb6d
          E13:
            lines:
            - 646
            - 646
            five:
            - 293
            - 1
            - 0
            - 0
            - e55ca2f06220
          E14:
            lines:
            - 665
            - 665
            five:
            - 302
            - 1
            - 0
            - 0
            - 139a32313938
        tallies:
          full:
          - 252
          - 150
          - 102
          - 150
          by_edge:
            E01:
            - 18
            - 16
            - 2
            - 16
            E02:
            - 18
            - 14
            - 4
            - 14
            E03:
            - 18
            - 13
            - 5
            - 13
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
            - 13
            - 5
            - 13
            E07:
            - 18
            - 11
            - 7
            - 11
            E08:
            - 18
            - 10
            - 8
            - 10
            E09:
            - 18
            - 8
            - 10
            - 8
            E10:
            - 18
            - 8
            - 10
            - 8
            E11:
            - 18
            - 9
            - 9
            - 9
            E12:
            - 18
            - 7
            - 11
            - 7
            E13:
            - 18
            - 9
            - 9
            - 9
            E14:
            - 18
            - 6
            - 12
            - 6
          by_case:
            C01:
            - 14
            - 14
            - 0
            - 14
            C02:
            - 14
            - 14
            - 0
            - 14
            C03:
            - 14
            - 14
            - 0
            - 14
            C04:
            - 14
            - 14
            - 0
            - 14
            C05:
            - 14
            - 6
            - 8
            - 6
            C06:
            - 14
            - 6
            - 8
            - 6
            C07:
            - 14
            - 5
            - 9
            - 5
            C08:
            - 14
            - 11
            - 3
            - 11
            C09:
            - 14
            - 11
            - 3
            - 11
            C10:
            - 14
            - 10
            - 4
            - 10
            C11:
            - 14
            - 6
            - 8
            - 6
            C12:
            - 14
            - 1
            - 13
            - 1
            C13:
            - 14
            - 0
            - 14
            - 0
            C14:
            - 14
            - 1
            - 13
            - 1
            C15:
            - 14
            - 0
            - 14
            - 0
            C16:
            - 14
            - 11
            - 3
            - 11
            C17:
            - 14
            - 14
            - 0
            - 14
            C18:
            - 14
            - 12
            - 2
            - 12
          sample:
          - 56
          - 43
          - 13
          - 43
    note: 每份以实际文件顺次重开；相同载荷分别计算来源行和含尾签。
  T:
    stage: T
    sample_sha256_short12: 95d94b20cb5c
    native_return:
      ordinal: 745
      physical: 746
      utc: '2026-12-27T15:50:55.994Z'
      sha256_short12: fc89e7bd3f9f
    read_started: '2026-12-27T23:50:55.804283+08:00'
    read_completed: '2026-12-27T23:50:55.981022+08:00'
    sample_cases:
    - C02
    - C04
    - C07
    - C10
    actual_counts:
      A:
      - 56
      - 43
      - 13
      - 43
      B:
      - 56
      - 43
      - 13
      - 43
    graphs:
      A:
        name: facts-and-boundaries.yaml
        blob: a9a9365af4a4
        five:
        - 476896
        - 701
        - 0
        - 0
        - 727adf43a61e
        last:
          lines:
          - 701
          - 701
          five:
          - 671
          - 1
          - 0
          - 0
          - 5faa7a9c352e
        signed_at: '2026-12-27T23:26:48.634112+08:00'
        definitions:
          E01:
            lines:
            - 416
            - 416
            five:
            - 116
            - 1
            - 0
            - 0
            - 408bb00cb750
          E02:
            lines:
            - 417
            - 417
            five:
            - 130
            - 1
            - 0
            - 0
            - 40107c5f6fcf
          E03:
            lines:
            - 418
            - 418
            five:
            - 145
            - 1
            - 0
            - 0
            - d6f6bbf03c5e
          E04:
            lines:
            - 419
            - 419
            five:
            - 170
            - 1
            - 0
            - 0
            - dcc6da1cab5a
          E05:
            lines:
            - 420
            - 420
            five:
            - 116
            - 1
            - 0
            - 0
            - 7ba2ef5c4f39
          E06:
            lines:
            - 421
            - 421
            five:
            - 120
            - 1
            - 0
            - 0
            - a74f2381e1b2
          E07:
            lines:
            - 422
            - 422
            five:
            - 168
            - 1
            - 0
            - 0
            - 8ad43c78338b
          E08:
            lines:
            - 423
            - 423
            five:
            - 209
            - 1
            - 0
            - 0
            - eb38b435572a
          E09:
            lines:
            - 424
            - 424
            five:
            - 167
            - 1
            - 0
            - 0
            - 32287b133e51
          E10:
            lines:
            - 425
            - 425
            five:
            - 137
            - 1
            - 0
            - 0
            - 94a1870b2604
          E11:
            lines:
            - 426
            - 426
            five:
            - 154
            - 1
            - 0
            - 0
            - 0ec16ffa06fc
          E12:
            lines:
            - 427
            - 427
            five:
            - 179
            - 1
            - 0
            - 0
            - 007f68aae510
          E13:
            lines:
            - 428
            - 428
            five:
            - 193
            - 1
            - 0
            - 0
            - 42d1c85b8fd4
          E14:
            lines:
            - 429
            - 429
            five:
            - 206
            - 1
            - 0
            - 0
            - 9b79074f2fe1
        tallies:
          full:
          - 252
          - 150
          - 102
          - 150
          by_edge:
            E01:
            - 18
            - 16
            - 2
            - 16
            E02:
            - 18
            - 14
            - 4
            - 14
            E03:
            - 18
            - 13
            - 5
            - 13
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
            - 13
            - 5
            - 13
            E07:
            - 18
            - 11
            - 7
            - 11
            E08:
            - 18
            - 10
            - 8
            - 10
            E09:
            - 18
            - 8
            - 10
            - 8
            E10:
            - 18
            - 8
            - 10
            - 8
            E11:
            - 18
            - 9
            - 9
            - 9
            E12:
            - 18
            - 7
            - 11
            - 7
            E13:
            - 18
            - 9
            - 9
            - 9
            E14:
            - 18
            - 6
            - 12
            - 6
          by_case:
            C01:
            - 14
            - 14
            - 0
            - 14
            C02:
            - 14
            - 14
            - 0
            - 14
            C03:
            - 14
            - 14
            - 0
            - 14
            C04:
            - 14
            - 14
            - 0
            - 14
            C05:
            - 14
            - 6
            - 8
            - 6
            C06:
            - 14
            - 6
            - 8
            - 6
            C07:
            - 14
            - 5
            - 9
            - 5
            C08:
            - 14
            - 11
            - 3
            - 11
            C09:
            - 14
            - 11
            - 3
            - 11
            C10:
            - 14
            - 10
            - 4
            - 10
            C11:
            - 14
            - 6
            - 8
            - 6
            C12:
            - 14
            - 1
            - 13
            - 1
            C13:
            - 14
            - 0
            - 14
            - 0
            C14:
            - 14
            - 1
            - 13
            - 1
            C15:
            - 14
            - 0
            - 14
            - 0
            C16:
            - 14
            - 11
            - 3
            - 11
            C17:
            - 14
            - 14
            - 0
            - 14
            C18:
            - 14
            - 12
            - 2
            - 12
          sample:
          - 56
          - 43
          - 13
          - 43
      B:
        name: kernel-pcie-virtual-channel-resources-paths.dot
        blob: 1a76299bfb92
        five:
        - 546603
        - 685
        - 0
        - 0
        - 8ceed4be263e
        last:
          lines:
          - 685
          - 685
          five:
          - 2
          - 1
          - 0
          - 0
          - 412ca345ccf7
        signed_at: '2026-12-27T23:26:48.652702+08:00'
        definitions:
          E01:
            lines:
            - 418
            - 418
            five:
            - 174
            - 1
            - 0
            - 0
            - b769d454adcb
          E02:
            lines:
            - 437
            - 437
            five:
            - 191
            - 1
            - 0
            - 0
            - 977fd0e9b0ff
          E03:
            lines:
            - 456
            - 456
            five:
            - 218
            - 1
            - 0
            - 0
            - 9c80b0682c3f
          E04:
            lines:
            - 475
            - 475
            five:
            - 252
            - 1
            - 0
            - 0
            - ac526040f4f2
          E05:
            lines:
            - 494
            - 494
            five:
            - 184
            - 1
            - 0
            - 0
            - f8e75c00b549
          E06:
            lines:
            - 513
            - 513
            five:
            - 191
            - 1
            - 0
            - 0
            - 9778ecebfaf4
          E07:
            lines:
            - 532
            - 532
            five:
            - 249
            - 1
            - 0
            - 0
            - f01addb16216
          E08:
            lines:
            - 551
            - 551
            five:
            - 301
            - 1
            - 0
            - 0
            - 67a76e3d76c9
          E09:
            lines:
            - 570
            - 570
            five:
            - 253
            - 1
            - 0
            - 0
            - cbd5e23cc21c
          E10:
            lines:
            - 589
            - 589
            five:
            - 216
            - 1
            - 0
            - 0
            - d55c4bc70785
          E11:
            lines:
            - 608
            - 608
            five:
            - 240
            - 1
            - 0
            - 0
            - c1925fb9276c
          E12:
            lines:
            - 627
            - 627
            five:
            - 271
            - 1
            - 0
            - 0
            - 50949456bb6d
          E13:
            lines:
            - 646
            - 646
            five:
            - 293
            - 1
            - 0
            - 0
            - e55ca2f06220
          E14:
            lines:
            - 665
            - 665
            five:
            - 302
            - 1
            - 0
            - 0
            - 139a32313938
        tallies:
          full:
          - 252
          - 150
          - 102
          - 150
          by_edge:
            E01:
            - 18
            - 16
            - 2
            - 16
            E02:
            - 18
            - 14
            - 4
            - 14
            E03:
            - 18
            - 13
            - 5
            - 13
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
            - 13
            - 5
            - 13
            E07:
            - 18
            - 11
            - 7
            - 11
            E08:
            - 18
            - 10
            - 8
            - 10
            E09:
            - 18
            - 8
            - 10
            - 8
            E10:
            - 18
            - 8
            - 10
            - 8
            E11:
            - 18
            - 9
            - 9
            - 9
            E12:
            - 18
            - 7
            - 11
            - 7
            E13:
            - 18
            - 9
            - 9
            - 9
            E14:
            - 18
            - 6
            - 12
            - 6
          by_case:
            C01:
            - 14
            - 14
            - 0
            - 14
            C02:
            - 14
            - 14
            - 0
            - 14
            C03:
            - 14
            - 14
            - 0
            - 14
            C04:
            - 14
            - 14
            - 0
            - 14
            C05:
            - 14
            - 6
            - 8
            - 6
            C06:
            - 14
            - 6
            - 8
            - 6
            C07:
            - 14
            - 5
            - 9
            - 5
            C08:
            - 14
            - 11
            - 3
            - 11
            C09:
            - 14
            - 11
            - 3
            - 11
            C10:
            - 14
            - 10
            - 4
            - 10
            C11:
            - 14
            - 6
            - 8
            - 6
            C12:
            - 14
            - 1
            - 13
            - 1
            C13:
            - 14
            - 0
            - 14
            - 0
            C14:
            - 14
            - 1
            - 13
            - 1
            C15:
            - 14
            - 0
            - 14
            - 0
            C16:
            - 14
            - 11
            - 3
            - 11
            C17:
            - 14
            - 14
            - 0
            - 14
            C18:
            - 14
            - 12
            - 2
            - 12
          sample:
          - 56
          - 43
          - 13
          - 43
    note: 每份以实际文件顺次重开；相同载荷分别计算来源行和含尾签。
  E:
    stage: E
    sample_sha256_short12: d3fac24dce6b
    native_return:
      ordinal: 757
      physical: 758
      utc: '2026-12-27T15:51:09.549Z'
      sha256_short12: 5194fc5cc3c0
    read_started: '2026-12-27T23:51:09.355973+08:00'
    read_completed: '2026-12-27T23:51:09.536412+08:00'
    sample_cases:
    - C02
    - C04
    - C07
    - C10
    actual_counts:
      A:
      - 56
      - 43
      - 13
      - 43
      B:
      - 56
      - 43
      - 13
      - 43
    graphs:
      A:
        name: facts-and-boundaries.yaml
        blob: a9a9365af4a4
        five:
        - 476896
        - 701
        - 0
        - 0
        - 727adf43a61e
        last:
          lines:
          - 701
          - 701
          five:
          - 671
          - 1
          - 0
          - 0
          - 5faa7a9c352e
        signed_at: '2026-12-27T23:26:48.634112+08:00'
        definitions:
          E01:
            lines:
            - 416
            - 416
            five:
            - 116
            - 1
            - 0
            - 0
            - 408bb00cb750
          E02:
            lines:
            - 417
            - 417
            five:
            - 130
            - 1
            - 0
            - 0
            - 40107c5f6fcf
          E03:
            lines:
            - 418
            - 418
            five:
            - 145
            - 1
            - 0
            - 0
            - d6f6bbf03c5e
          E04:
            lines:
            - 419
            - 419
            five:
            - 170
            - 1
            - 0
            - 0
            - dcc6da1cab5a
          E05:
            lines:
            - 420
            - 420
            five:
            - 116
            - 1
            - 0
            - 0
            - 7ba2ef5c4f39
          E06:
            lines:
            - 421
            - 421
            five:
            - 120
            - 1
            - 0
            - 0
            - a74f2381e1b2
          E07:
            lines:
            - 422
            - 422
            five:
            - 168
            - 1
            - 0
            - 0
            - 8ad43c78338b
          E08:
            lines:
            - 423
            - 423
            five:
            - 209
            - 1
            - 0
            - 0
            - eb38b435572a
          E09:
            lines:
            - 424
            - 424
            five:
            - 167
            - 1
            - 0
            - 0
            - 32287b133e51
          E10:
            lines:
            - 425
            - 425
            five:
            - 137
            - 1
            - 0
            - 0
            - 94a1870b2604
          E11:
            lines:
            - 426
            - 426
            five:
            - 154
            - 1
            - 0
            - 0
            - 0ec16ffa06fc
          E12:
            lines:
            - 427
            - 427
            five:
            - 179
            - 1
            - 0
            - 0
            - 007f68aae510
          E13:
            lines:
            - 428
            - 428
            five:
            - 193
            - 1
            - 0
            - 0
            - 42d1c85b8fd4
          E14:
            lines:
            - 429
            - 429
            five:
            - 206
            - 1
            - 0
            - 0
            - 9b79074f2fe1
        tallies:
          full:
          - 252
          - 150
          - 102
          - 150
          by_edge:
            E01:
            - 18
            - 16
            - 2
            - 16
            E02:
            - 18
            - 14
            - 4
            - 14
            E03:
            - 18
            - 13
            - 5
            - 13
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
            - 13
            - 5
            - 13
            E07:
            - 18
            - 11
            - 7
            - 11
            E08:
            - 18
            - 10
            - 8
            - 10
            E09:
            - 18
            - 8
            - 10
            - 8
            E10:
            - 18
            - 8
            - 10
            - 8
            E11:
            - 18
            - 9
            - 9
            - 9
            E12:
            - 18
            - 7
            - 11
            - 7
            E13:
            - 18
            - 9
            - 9
            - 9
            E14:
            - 18
            - 6
            - 12
            - 6
          by_case:
            C01:
            - 14
            - 14
            - 0
            - 14
            C02:
            - 14
            - 14
            - 0
            - 14
            C03:
            - 14
            - 14
            - 0
            - 14
            C04:
            - 14
            - 14
            - 0
            - 14
            C05:
            - 14
            - 6
            - 8
            - 6
            C06:
            - 14
            - 6
            - 8
            - 6
            C07:
            - 14
            - 5
            - 9
            - 5
            C08:
            - 14
            - 11
            - 3
            - 11
            C09:
            - 14
            - 11
            - 3
            - 11
            C10:
            - 14
            - 10
            - 4
            - 10
            C11:
            - 14
            - 6
            - 8
            - 6
            C12:
            - 14
            - 1
            - 13
            - 1
            C13:
            - 14
            - 0
            - 14
            - 0
            C14:
            - 14
            - 1
            - 13
            - 1
            C15:
            - 14
            - 0
            - 14
            - 0
            C16:
            - 14
            - 11
            - 3
            - 11
            C17:
            - 14
            - 14
            - 0
            - 14
            C18:
            - 14
            - 12
            - 2
            - 12
          sample:
          - 56
          - 43
          - 13
          - 43
      B:
        name: kernel-pcie-virtual-channel-resources-paths.dot
        blob: 1a76299bfb92
        five:
        - 546603
        - 685
        - 0
        - 0
        - 8ceed4be263e
        last:
          lines:
          - 685
          - 685
          five:
          - 2
          - 1
          - 0
          - 0
          - 412ca345ccf7
        signed_at: '2026-12-27T23:26:48.652702+08:00'
        definitions:
          E01:
            lines:
            - 418
            - 418
            five:
            - 174
            - 1
            - 0
            - 0
            - b769d454adcb
          E02:
            lines:
            - 437
            - 437
            five:
            - 191
            - 1
            - 0
            - 0
            - 977fd0e9b0ff
          E03:
            lines:
            - 456
            - 456
            five:
            - 218
            - 1
            - 0
            - 0
            - 9c80b0682c3f
          E04:
            lines:
            - 475
            - 475
            five:
            - 252
            - 1
            - 0
            - 0
            - ac526040f4f2
          E05:
            lines:
            - 494
            - 494
            five:
            - 184
            - 1
            - 0
            - 0
            - f8e75c00b549
          E06:
            lines:
            - 513
            - 513
            five:
            - 191
            - 1
            - 0
            - 0
            - 9778ecebfaf4
          E07:
            lines:
            - 532
            - 532
            five:
            - 249
            - 1
            - 0
            - 0
            - f01addb16216
          E08:
            lines:
            - 551
            - 551
            five:
            - 301
            - 1
            - 0
            - 0
            - 67a76e3d76c9
          E09:
            lines:
            - 570
            - 570
            five:
            - 253
            - 1
            - 0
            - 0
            - cbd5e23cc21c
          E10:
            lines:
            - 589
            - 589
            five:
            - 216
            - 1
            - 0
            - 0
            - d55c4bc70785
          E11:
            lines:
            - 608
            - 608
            five:
            - 240
            - 1
            - 0
            - 0
            - c1925fb9276c
          E12:
            lines:
            - 627
            - 627
            five:
            - 271
            - 1
            - 0
            - 0
            - 50949456bb6d
          E13:
            lines:
            - 646
            - 646
            five:
            - 293
            - 1
            - 0
            - 0
            - e55ca2f06220
          E14:
            lines:
            - 665
            - 665
            five:
            - 302
            - 1
            - 0
            - 0
            - 139a32313938
        tallies:
          full:
          - 252
          - 150
          - 102
          - 150
          by_edge:
            E01:
            - 18
            - 16
            - 2
            - 16
            E02:
            - 18
            - 14
            - 4
            - 14
            E03:
            - 18
            - 13
            - 5
            - 13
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
            - 13
            - 5
            - 13
            E07:
            - 18
            - 11
            - 7
            - 11
            E08:
            - 18
            - 10
            - 8
            - 10
            E09:
            - 18
            - 8
            - 10
            - 8
            E10:
            - 18
            - 8
            - 10
            - 8
            E11:
            - 18
            - 9
            - 9
            - 9
            E12:
            - 18
            - 7
            - 11
            - 7
            E13:
            - 18
            - 9
            - 9
            - 9
            E14:
            - 18
            - 6
            - 12
            - 6
          by_case:
            C01:
            - 14
            - 14
            - 0
            - 14
            C02:
            - 14
            - 14
            - 0
            - 14
            C03:
            - 14
            - 14
            - 0
            - 14
            C04:
            - 14
            - 14
            - 0
            - 14
            C05:
            - 14
            - 6
            - 8
            - 6
            C06:
            - 14
            - 6
            - 8
            - 6
            C07:
            - 14
            - 5
            - 9
            - 5
            C08:
            - 14
            - 11
            - 3
            - 11
            C09:
            - 14
            - 11
            - 3
            - 11
            C10:
            - 14
            - 10
            - 4
            - 10
            C11:
            - 14
            - 6
            - 8
            - 6
            C12:
            - 14
            - 1
            - 13
            - 1
            C13:
            - 14
            - 0
            - 14
            - 0
            C14:
            - 14
            - 1
            - 13
            - 1
            C15:
            - 14
            - 0
            - 14
            - 0
            C16:
            - 14
            - 11
            - 3
            - 11
            C17:
            - 14
            - 14
            - 0
            - 14
            C18:
            - 14
            - 12
            - 2
            - 12
          sample:
          - 56
          - 43
          - 13
          - 43
    note: 每份以实际文件顺次重开；相同载荷分别计算来源行和含尾签。
  M:
    stage: M
    sample_sha256_short12: bc34bf603de0
    native_return:
      ordinal: 769
      physical: 770
      utc: '2026-12-27T15:51:24.453Z'
      sha256_short12: d4fbe48aa184
    read_started: '2026-12-27T23:51:24.214169+08:00'
    read_completed: '2026-12-27T23:51:24.434416+08:00'
    sample_cases:
    - C02
    - C04
    - C07
    - C10
    actual_counts:
      A:
      - 56
      - 43
      - 13
      - 43
      B:
      - 56
      - 43
      - 13
      - 43
    graphs:
      A:
        name: facts-and-boundaries.yaml
        blob: a9a9365af4a4
        five:
        - 476896
        - 701
        - 0
        - 0
        - 727adf43a61e
        last:
          lines:
          - 701
          - 701
          five:
          - 671
          - 1
          - 0
          - 0
          - 5faa7a9c352e
        signed_at: '2026-12-27T23:26:48.634112+08:00'
        definitions:
          E01:
            lines:
            - 416
            - 416
            five:
            - 116
            - 1
            - 0
            - 0
            - 408bb00cb750
          E02:
            lines:
            - 417
            - 417
            five:
            - 130
            - 1
            - 0
            - 0
            - 40107c5f6fcf
          E03:
            lines:
            - 418
            - 418
            five:
            - 145
            - 1
            - 0
            - 0
            - d6f6bbf03c5e
          E04:
            lines:
            - 419
            - 419
            five:
            - 170
            - 1
            - 0
            - 0
            - dcc6da1cab5a
          E05:
            lines:
            - 420
            - 420
            five:
            - 116
            - 1
            - 0
            - 0
            - 7ba2ef5c4f39
          E06:
            lines:
            - 421
            - 421
            five:
            - 120
            - 1
            - 0
            - 0
            - a74f2381e1b2
          E07:
            lines:
            - 422
            - 422
            five:
            - 168
            - 1
            - 0
            - 0
            - 8ad43c78338b
          E08:
            lines:
            - 423
            - 423
            five:
            - 209
            - 1
            - 0
            - 0
            - eb38b435572a
          E09:
            lines:
            - 424
            - 424
            five:
            - 167
            - 1
            - 0
            - 0
            - 32287b133e51
          E10:
            lines:
            - 425
            - 425
            five:
            - 137
            - 1
            - 0
            - 0
            - 94a1870b2604
          E11:
            lines:
            - 426
            - 426
            five:
            - 154
            - 1
            - 0
            - 0
            - 0ec16ffa06fc
          E12:
            lines:
            - 427
            - 427
            five:
            - 179
            - 1
            - 0
            - 0
            - 007f68aae510
          E13:
            lines:
            - 428
            - 428
            five:
            - 193
            - 1
            - 0
            - 0
            - 42d1c85b8fd4
          E14:
            lines:
            - 429
            - 429
            five:
            - 206
            - 1
            - 0
            - 0
            - 9b79074f2fe1
        tallies:
          full:
          - 252
          - 150
          - 102
          - 150
          by_edge:
            E01:
            - 18
            - 16
            - 2
            - 16
            E02:
            - 18
            - 14
            - 4
            - 14
            E03:
            - 18
            - 13
            - 5
            - 13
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
            - 13
            - 5
            - 13
            E07:
            - 18
            - 11
            - 7
            - 11
            E08:
            - 18
            - 10
            - 8
            - 10
            E09:
            - 18
            - 8
            - 10
            - 8
            E10:
            - 18
            - 8
            - 10
            - 8
            E11:
            - 18
            - 9
            - 9
            - 9
            E12:
            - 18
            - 7
            - 11
            - 7
            E13:
            - 18
            - 9
            - 9
            - 9
            E14:
            - 18
            - 6
            - 12
            - 6
          by_case:
            C01:
            - 14
            - 14
            - 0
            - 14
            C02:
            - 14
            - 14
            - 0
            - 14
            C03:
            - 14
            - 14
            - 0
            - 14
            C04:
            - 14
            - 14
            - 0
            - 14
            C05:
            - 14
            - 6
            - 8
            - 6
            C06:
            - 14
            - 6
            - 8
            - 6
            C07:
            - 14
            - 5
            - 9
            - 5
            C08:
            - 14
            - 11
            - 3
            - 11
            C09:
            - 14
            - 11
            - 3
            - 11
            C10:
            - 14
            - 10
            - 4
            - 10
            C11:
            - 14
            - 6
            - 8
            - 6
            C12:
            - 14
            - 1
            - 13
            - 1
            C13:
            - 14
            - 0
            - 14
            - 0
            C14:
            - 14
            - 1
            - 13
            - 1
            C15:
            - 14
            - 0
            - 14
            - 0
            C16:
            - 14
            - 11
            - 3
            - 11
            C17:
            - 14
            - 14
            - 0
            - 14
            C18:
            - 14
            - 12
            - 2
            - 12
          sample:
          - 56
          - 43
          - 13
          - 43
      B:
        name: kernel-pcie-virtual-channel-resources-paths.dot
        blob: 1a76299bfb92
        five:
        - 546603
        - 685
        - 0
        - 0
        - 8ceed4be263e
        last:
          lines:
          - 685
          - 685
          five:
          - 2
          - 1
          - 0
          - 0
          - 412ca345ccf7
        signed_at: '2026-12-27T23:26:48.652702+08:00'
        definitions:
          E01:
            lines:
            - 418
            - 418
            five:
            - 174
            - 1
            - 0
            - 0
            - b769d454adcb
          E02:
            lines:
            - 437
            - 437
            five:
            - 191
            - 1
            - 0
            - 0
            - 977fd0e9b0ff
          E03:
            lines:
            - 456
            - 456
            five:
            - 218
            - 1
            - 0
            - 0
            - 9c80b0682c3f
          E04:
            lines:
            - 475
            - 475
            five:
            - 252
            - 1
            - 0
            - 0
            - ac526040f4f2
          E05:
            lines:
            - 494
            - 494
            five:
            - 184
            - 1
            - 0
            - 0
            - f8e75c00b549
          E06:
            lines:
            - 513
            - 513
            five:
            - 191
            - 1
            - 0
            - 0
            - 9778ecebfaf4
          E07:
            lines:
            - 532
            - 532
            five:
            - 249
            - 1
            - 0
            - 0
            - f01addb16216
          E08:
            lines:
            - 551
            - 551
            five:
            - 301
            - 1
            - 0
            - 0
            - 67a76e3d76c9
          E09:
            lines:
            - 570
            - 570
            five:
            - 253
            - 1
            - 0
            - 0
            - cbd5e23cc21c
          E10:
            lines:
            - 589
            - 589
            five:
            - 216
            - 1
            - 0
            - 0
            - d55c4bc70785
          E11:
            lines:
            - 608
            - 608
            five:
            - 240
            - 1
            - 0
            - 0
            - c1925fb9276c
          E12:
            lines:
            - 627
            - 627
            five:
            - 271
            - 1
            - 0
            - 0
            - 50949456bb6d
          E13:
            lines:
            - 646
            - 646
            five:
            - 293
            - 1
            - 0
            - 0
            - e55ca2f06220
          E14:
            lines:
            - 665
            - 665
            five:
            - 302
            - 1
            - 0
            - 0
            - 139a32313938
        tallies:
          full:
          - 252
          - 150
          - 102
          - 150
          by_edge:
            E01:
            - 18
            - 16
            - 2
            - 16
            E02:
            - 18
            - 14
            - 4
            - 14
            E03:
            - 18
            - 13
            - 5
            - 13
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
            - 13
            - 5
            - 13
            E07:
            - 18
            - 11
            - 7
            - 11
            E08:
            - 18
            - 10
            - 8
            - 10
            E09:
            - 18
            - 8
            - 10
            - 8
            E10:
            - 18
            - 8
            - 10
            - 8
            E11:
            - 18
            - 9
            - 9
            - 9
            E12:
            - 18
            - 7
            - 11
            - 7
            E13:
            - 18
            - 9
            - 9
            - 9
            E14:
            - 18
            - 6
            - 12
            - 6
          by_case:
            C01:
            - 14
            - 14
            - 0
            - 14
            C02:
            - 14
            - 14
            - 0
            - 14
            C03:
            - 14
            - 14
            - 0
            - 14
            C04:
            - 14
            - 14
            - 0
            - 14
            C05:
            - 14
            - 6
            - 8
            - 6
            C06:
            - 14
            - 6
            - 8
            - 6
            C07:
            - 14
            - 5
            - 9
            - 5
            C08:
            - 14
            - 11
            - 3
            - 11
            C09:
            - 14
            - 11
            - 3
            - 11
            C10:
            - 14
            - 10
            - 4
            - 10
            C11:
            - 14
            - 6
            - 8
            - 6
            C12:
            - 14
            - 1
            - 13
            - 1
            C13:
            - 14
            - 0
            - 14
            - 0
            C14:
            - 14
            - 1
            - 13
            - 1
            C15:
            - 14
            - 0
            - 14
            - 0
            C16:
            - 14
            - 11
            - 3
            - 11
            C17:
            - 14
            - 14
            - 0
            - 14
            C18:
            - 14
            - 12
            - 2
            - 12
          sample:
          - 56
          - 43
          - 13
          - 43
    note: 每份以实际文件顺次重开；相同载荷分别计算来源行和含尾签。
---

# 第 248 批 · PCIe 虚拟通道端口与资源

从固定源码和给定配置值复算了 18 案、14 边。两个方法各得到 252／150／102／150，四案各 56／43／13／43。资源坐标由物理 j 和 12 字节步距确定，控制字 ID 和两个来源的 ARB_OFF 各有独立证据。

| 文件 | 用途 | Blob／字节、LF、CR、TAB、SHA 短12／末行短12 |
| --- | --- | --- |
| MANIFEST.md | 索引、计量和逐件消费核对。 | 本索引成品全件签由同轮自检重新读取。 |
| kernel-pcie-virtual-channel-resources.md | 各例和各边的可读说明与复取。 | 444eec2709c3／301493/3325/0/0/f2b2570191e3／01ba4719c80b |
| facts-and-boundaries.yaml | 整字掩码的 YAML 事实图。 | a9a9365af4a4／476896/701/0/0/727adf43a61e／5faa7a9c352e |
| kernel-pcie-virtual-channel-resources-paths.dot | 逐字节的 DOT 图，箭头和案属性均独立复读。 | 1a76299bfb92／546603/685/0/0/8ceed4be263e／412ca345ccf7 |
| deferred-findings.yaml | 逐门比对、延后项及旧文档补正。 | 78eadfdae6f5／8538021/4691/0/0/978f5bb7840f／0e71c392384d |
| evidence.md | 各定义窗、普通定位和图及历史交叉证据。 | 7b22aedffeda／997933/2072/0/94/1d77a688ec98／47c06c561d5c |

247 作者原报 29/29/0，独审口径 29/28/1，Q27 只作普通定位并保留三项绑定。本批 E 的 36 条正式引文已逐行回到定义体，O01 是另计的普通注释。同一编号下的旧文档和集合均维持待独审。
第 248 批新记 U248-01。真实设备的同一配置视图、所选资源原字和实际采用者需要对应授权和原证。本批作者普通值定案交独审，实际 G04 由本作者在发表后核回。

## 本件实际取数和消费

下表程序字段给出同一五件的实际版本和 P6。取样行逐路显示每个事件的位置、结果和首停，省略的实格前提子值依两图定位。

```yaml
five_files_actual_readback:
  "T": {"name":"kernel-pcie-virtual-channel-resources.md","signed_by":"MYOS2-LEAD-002-CODEX-EXEC-108","task_id":"01a2b812-54cd-7193-ab70-66a65bbf1760","signed_at":"2026-12-27T23:51:03.767671+08:00","blob":"444eec2709c3","five":[301493,3325,0,0,"f2b2570191e3"],"last":{"lines":[3325,3325],"five":[1,1,0,0,"01ba4719c80b"]},"source_paths":["agent-workspace/lead/MYOS2-LEAD-002/318-kernel-pcie-virtual-channel-resources-contract.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-DIRECTORY-TIME-FIELDS-247-review.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-directory-time-fields-247/kernel-fat-directory-time-fields.md","deferred-findings.yaml","facts-and-boundaries.yaml","kernel-pcie-virtual-channel-resources-paths.dot","mykernel/drivers/pci/pci.h","mykernel/fs/fat/inode.c","mykernel/fs/fat/myos_fat32.c","mykernel/fs/fat/myos_fat32_namei.c","mykernel/fs/fat/namei_vfat.c","mykernel/include/linux/fs/fat32.h","mykernel/include/uapi/asm-generic/pci_regs.h","mykernel/include/uapi/linux/msdos_fs.h"],"original_header_first_13":{"lines":[1,13],"five":[390,13,0,0,"868432650abb"]},"p13":{"ordinal":746,"physical":747,"utc":"2026-12-27T15:50:55.994Z","sha256_short12":"434f75083dca"},"P6":0}
  "A": {"name":"facts-and-boundaries.yaml","signed_by":"MYOS2-LEAD-002-CODEX-EXEC-108","task_id":"01a2b812-54cd-7193-ab70-66a65bbf1760","signed_at":"2026-12-27T23:26:48.634112+08:00","blob":"a9a9365af4a4","five":[476896,701,0,0,"727adf43a61e"],"last":{"lines":[701,701],"five":[671,1,0,0,"5faa7a9c352e"]},"source_paths":["agent-workspace/lead/MYOS2-LEAD-002/318-kernel-pcie-virtual-channel-resources-contract.md","mykernel/include/uapi/asm-generic/pci_regs.h"],"original_header_first_13":{"lines":[1,13],"five":[418,13,0,0,"609e4f15f1ce"]},"p13":{"ordinal":295,"physical":296,"utc":"2026-12-27T15:26:23.018Z","sha256_short12":"5583bc3f5435"},"P6":0}
  "B": {"name":"kernel-pcie-virtual-channel-resources-paths.dot","signed_by":"MYOS2-LEAD-002-CODEX-EXEC-108","task_id":"01a2b812-54cd-7193-ab70-66a65bbf1760","signed_at":"2026-12-27T23:26:48.652702+08:00","blob":"1a76299bfb92","five":[546603,685,0,0,"8ceed4be263e"],"last":{"lines":[685,685],"five":[2,1,0,0,"412ca345ccf7"]},"source_paths":["agent-workspace/lead/MYOS2-LEAD-002/318-kernel-pcie-virtual-channel-resources-contract.md","mykernel/include/uapi/asm-generic/pci_regs.h"],"original_header_first_13":{"lines":[1,13],"five":[375,13,0,0,"598347cb62be"]},"p13":{"ordinal":295,"physical":296,"utc":"2026-12-27T15:26:23.018Z","sha256_short12":"5583bc3f5435"},"P6":0}
  "D": {"name":"deferred-findings.yaml","signed_by":"MYOS2-LEAD-002-CODEX-EXEC-108","task_id":"01a2b812-54cd-7193-ab70-66a65bbf1760","signed_at":"2026-12-27T23:50:47.081912+08:00","blob":"78eadfdae6f5","five":[8538021,4691,0,0,"978f5bb7840f"],"last":{"lines":[4691,4691],"five":[99,1,0,0,"0e71c392384d"]},"source_paths":["agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md","agent-workspace/lead/MYOS2-LEAD-002/307-kernel-pci-bridge-address-windows-contract.md","agent-workspace/lead/MYOS2-LEAD-002/311-kernel-pcie-power-budget-records-contract.md","agent-workspace/lead/MYOS2-LEAD-002/317-kernel-fat-directory-time-fields-contract.md","agent-workspace/lead/MYOS2-LEAD-002/318-kernel-pcie-virtual-channel-resources-contract.md","agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-27-fat-directory-time-fields247-reviewed-pcie-virtual-channel-resources248.md","agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-27-fat32-fsinfo-views242-reviewed-pci-msi-msix-layouts243.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-CACHE-SETTINGS-199-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-FLUSH-CAPABILITY-193-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-MULTIPLE-COUNT-191-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-QUEUE-DEPTH-TAGS-233-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SCT-CAPABILITIES-197-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SECTOR-GEOMETRY-190-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-STATUS-RETURNS-198-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-TASKFILE-ADDRESS-192-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BITMAP-COMPLEMENT-186-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BYTE-CASE-MAPPING-200-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-CDEV-RANGE-MAP-213-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-COUNT-PAGE-ORDERS-201-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-CPU-CACHE-GEOMETRY-203-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-CPU-CAPABILITY-WORDS-204-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-CPU-IDENTITY-FIELDS-202-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DENTRY-TYPE-STATE-205-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DEVICE-NUMBER-FIELDS-181-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-E820-MAP-LABELS-227-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ERRNO-NAME-LOOKUP-185-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-ALIAS-CHECKSUM-187-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-DIRECTORY-TIME-FIELDS-247-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-ENTRY-CURSOR-230-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-FIRST-CLUSTER-FIELDS-224-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-MODE-ATTRS-218-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT32-FSINFO-VIEWS-242-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-HLIST-MEMBERSHIP-214-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-KTIME-ORDER-PREDICATES-229-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-LIST-RANGE-DEQUEUE-216-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-MOUNT-TREE-PATHWALK-210-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-NICE-PRIORITY-SCALES-220-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PACKED-BCD-174-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-BAR-SLOT-LAYOUT-236-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-BRIDGE-ADDRESS-WINDOWS-237-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-FUNCTION-COORDINATES-222-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-HEADER-FIELDS-217-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-MSI-MSIX-LAYOUTS-243-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-PME-STATE-FIELDS-238-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-ROOT-OPS-ROUTING-232-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-EXTENDED-CAPABILITY-HEADERS-234-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-LINK-POWER-FIELDS-245-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-LINK-SPEED-WIDTH-235-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-LTR-L12-THRESHOLDS-246-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-PAYLOAD-READ-REQUEST-SIZES-239-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-POWER-BUDGET-RECORDS-241-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-REPORTING-FIELDS-244-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-SLOT-INDICATORS-240-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PENDING-SIGNAL-SELECTION-223-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-RTC-CALENDAR-FIELDS-175-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-SIGNAL-MASK-WORD-EDITS-225-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-SUPERBLOCK-STATFS-207-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-TMPFS-INODE-CREATION-208-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-TTY-POSITIONED-OUTPUT-184-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-UID-GID-PROJECTIONS-219-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-VFS-INODE-SUPERBLOCK-FLAGS-231-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-WIDE-PRODUCT-SCALING-176-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226-review.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-cache-settings-199/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-queue-depth-tags-233/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-queue-depth-tags-233/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-queue-depth-tags-233/kernel-ata-queue-depth-tags-paths.dot","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bit-rotation-sign-extension-178/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-clocksource-conversion-span-228/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-clocksource-conversion-span-228/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-clocksource-conversion-span-228/kernel-clocksource-conversion-span-paths.dot","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-count-page-orders-201/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-device-number-fields-181/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/kernel-e820-map-labels-paths.dot","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-directory-time-fields-247/MANIFEST.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-directory-time-fields-247/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-directory-time-fields-247/evidence.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-directory-time-fields-247/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-directory-time-fields-247/kernel-fat-directory-time-fields-paths.dot","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-directory-time-fields-247/kernel-fat-directory-time-fields.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-entry-cursor-230/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-entry-cursor-230/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-entry-cursor-230/kernel-fat-entry-cursor-paths.dot","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/kernel-fat-first-cluster-fields-paths.dot","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-mode-attrs-218/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat32-fsinfo-views-242/MANIFEST.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat32-fsinfo-views-242/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat32-fsinfo-views-242/evidence.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat32-fsinfo-views-242/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat32-fsinfo-views-242/kernel-fat32-fsinfo-views-paths.dot","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat32-fsinfo-views-242/kernel-fat32-fsinfo-views.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fs-type-registry-206/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-integer-rounding-177/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ktime-order-predicates-229/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ktime-order-predicates-229/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ktime-order-predicates-229/kernel-ktime-order-predicates-paths.dot","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bar-slot-layout-236/MANIFEST.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bar-slot-layout-236/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bar-slot-layout-236/evidence.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bar-slot-layout-236/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bar-slot-layout-236/kernel-pci-bar-slot-layout-paths.dot","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bar-slot-layout-236/kernel-pci-bar-slot-layout.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bridge-address-windows-237/MANIFEST.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bridge-address-windows-237/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bridge-address-windows-237/evidence.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bridge-address-windows-237/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bridge-address-windows-237/kernel-pci-bridge-address-windows-paths.dot","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bridge-address-windows-237/kernel-pci-bridge-address-windows.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-msi-msix-layouts-243/MANIFEST.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-msi-msix-layouts-243/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-msi-msix-layouts-243/evidence.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-msi-msix-layouts-243/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-msi-msix-layouts-243/kernel-pci-msi-msix-layouts-paths.dot","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-msi-msix-layouts-243/kernel-pci-msi-msix-layouts.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-pme-state-fields-238/MANIFEST.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-pme-state-fields-238/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-pme-state-fields-238/evidence.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-pme-state-fields-238/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-pme-state-fields-238/kernel-pci-pme-state-fields-paths.dot","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-pme-state-fields-238/kernel-pci-pme-state-fields.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-root-ops-routing-232/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-root-ops-routing-232/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-root-ops-routing-232/kernel-pci-root-ops-routing-paths.dot","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-extended-capability-headers-234/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-extended-capability-headers-234/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-extended-capability-headers-234/kernel-pcie-extended-capability-headers-paths.dot","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-power-fields-245/MANIFEST.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-power-fields-245/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-power-fields-245/evidence.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-power-fields-245/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-power-fields-245/kernel-pcie-link-power-fields-paths.dot","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-power-fields-245/kernel-pcie-link-power-fields.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-speed-width-235/MANIFEST.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-speed-width-235/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-speed-width-235/evidence.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-speed-width-235/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-speed-width-235/kernel-pcie-link-speed-width-paths.dot","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-speed-width-235/kernel-pcie-link-speed-width.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-ltr-l12-thresholds-246/MANIFEST.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-ltr-l12-thresholds-246/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-ltr-l12-thresholds-246/evidence.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-ltr-l12-thresholds-246/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-ltr-l12-thresholds-246/kernel-pcie-ltr-l12-thresholds-paths.dot","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-ltr-l12-thresholds-246/kernel-pcie-ltr-l12-thresholds.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-payload-read-request-sizes-239/MANIFEST.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-payload-read-request-sizes-239/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-payload-read-request-sizes-239/evidence.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-payload-read-request-sizes-239/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-payload-read-request-sizes-239/kernel-pcie-payload-read-request-sizes-paths.dot","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-payload-read-request-sizes-239/kernel-pcie-payload-read-request-sizes.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-power-budget-records-241/MANIFEST.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-power-budget-records-241/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-power-budget-records-241/evidence.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-power-budget-records-241/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-power-budget-records-241/kernel-pcie-power-budget-records-paths.dot","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-power-budget-records-241/kernel-pcie-power-budget-records.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-reporting-fields-244/MANIFEST.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-reporting-fields-244/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-reporting-fields-244/evidence.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-reporting-fields-244/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-reporting-fields-244/kernel-pcie-reporting-fields-paths.dot","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-reporting-fields-244/kernel-pcie-reporting-fields.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-slot-indicators-240/MANIFEST.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-slot-indicators-240/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-slot-indicators-240/evidence.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-slot-indicators-240/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-slot-indicators-240/kernel-pcie-slot-indicators-paths.dot","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-slot-indicators-240/kernel-pcie-slot-indicators.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/kernel-pending-signal-selection-paths.dot","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/kernel-signal-mask-word-edits-paths.dot","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-vfs-inode-superblock-flags-231/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-vfs-inode-superblock-flags-231/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-vfs-inode-superblock-flags-231/kernel-vfs-inode-superblock-flags-paths.dot","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/kernel-workqueue-idle-threshold-paths.dot","agent-workspace/tasks/00-gpt-task-protocol-v2.md","facts-and-boundaries.yaml","kernel-pcie-virtual-channel-resources-paths.dot","mykernel/drivers/pci/access.c","mykernel/drivers/pci/pci.h","mykernel/drivers/pci/probe.c","mykernel/fs/fat/inode.c","mykernel/fs/fat/myos_fat32.c","mykernel/fs/fat/myos_fat32_namei.c","mykernel/fs/fat/namei_vfat.c","mykernel/include/linux/device/pci.h","mykernel/include/linux/fs/fat32.h","mykernel/include/uapi/asm-generic/pci_regs.h","mykernel/include/uapi/linux/msdos_fs.h"],"original_header_first_13":{"lines":[1,13],"five":[441,13,0,0,"53f5e5a8378c"]},"p13":{"ordinal":734,"physical":735,"utc":"2026-12-27T15:50:38.983Z","sha256_short12":"0ffb1d80672b"},"P6":0}
  "E": {"name":"evidence.md","signed_by":"MYOS2-LEAD-002-CODEX-EXEC-108","task_id":"01a2b812-54cd-7193-ab70-66a65bbf1760","signed_at":"2026-12-27T23:51:16.056286+08:00","blob":"7b22aedffeda","five":[997933,2072,0,94,"1d77a688ec98"],"last":{"lines":[2072,2072],"five":[4,1,0,0,"47c06c561d5c"]},"source_paths":["agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md","agent-workspace/lead/MYOS2-LEAD-002/307-kernel-pci-bridge-address-windows-contract.md","agent-workspace/lead/MYOS2-LEAD-002/311-kernel-pcie-power-budget-records-contract.md","agent-workspace/lead/MYOS2-LEAD-002/317-kernel-fat-directory-time-fields-contract.md","agent-workspace/lead/MYOS2-LEAD-002/318-kernel-pcie-virtual-channel-resources-contract.md","agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-27-fat-directory-time-fields247-reviewed-pcie-virtual-channel-resources248.md","agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-27-fat32-fsinfo-views242-reviewed-pci-msi-msix-layouts243.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-CACHE-SETTINGS-199-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-FLUSH-CAPABILITY-193-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-MULTIPLE-COUNT-191-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-QUEUE-DEPTH-TAGS-233-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SCT-CAPABILITIES-197-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SECTOR-GEOMETRY-190-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-STATUS-RETURNS-198-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-TASKFILE-ADDRESS-192-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BITMAP-COMPLEMENT-186-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BYTE-CASE-MAPPING-200-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-CDEV-RANGE-MAP-213-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-COUNT-PAGE-ORDERS-201-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-CPU-CACHE-GEOMETRY-203-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-CPU-CAPABILITY-WORDS-204-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-CPU-IDENTITY-FIELDS-202-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DENTRY-TYPE-STATE-205-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DEVICE-NUMBER-FIELDS-181-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-E820-MAP-LABELS-227-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ERRNO-NAME-LOOKUP-185-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-ALIAS-CHECKSUM-187-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-DIRECTORY-TIME-FIELDS-247-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-ENTRY-CURSOR-230-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-FIRST-CLUSTER-FIELDS-224-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-MODE-ATTRS-218-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT32-FSINFO-VIEWS-242-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-HLIST-MEMBERSHIP-214-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-KTIME-ORDER-PREDICATES-229-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-LIST-RANGE-DEQUEUE-216-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-MOUNT-TREE-PATHWALK-210-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-NICE-PRIORITY-SCALES-220-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PACKED-BCD-174-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-BAR-SLOT-LAYOUT-236-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-BRIDGE-ADDRESS-WINDOWS-237-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-FUNCTION-COORDINATES-222-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-HEADER-FIELDS-217-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-MSI-MSIX-LAYOUTS-243-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-PME-STATE-FIELDS-238-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-ROOT-OPS-ROUTING-232-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-EXTENDED-CAPABILITY-HEADERS-234-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-LINK-POWER-FIELDS-245-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-LINK-SPEED-WIDTH-235-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-LTR-L12-THRESHOLDS-246-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-PAYLOAD-READ-REQUEST-SIZES-239-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-POWER-BUDGET-RECORDS-241-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-REPORTING-FIELDS-244-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-SLOT-INDICATORS-240-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PENDING-SIGNAL-SELECTION-223-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-RTC-CALENDAR-FIELDS-175-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-SIGNAL-MASK-WORD-EDITS-225-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-SUPERBLOCK-STATFS-207-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-TMPFS-INODE-CREATION-208-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-TTY-POSITIONED-OUTPUT-184-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-UID-GID-PROJECTIONS-219-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-VFS-INODE-SUPERBLOCK-FLAGS-231-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-WIDE-PRODUCT-SCALING-176-review.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226-review.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-cache-settings-199/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-queue-depth-tags-233/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bit-rotation-sign-extension-178/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-clocksource-conversion-span-228/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-clocksource-conversion-span-228/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-count-page-orders-201/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-device-number-fields-181/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-directory-time-fields-247/MANIFEST.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-directory-time-fields-247/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-directory-time-fields-247/evidence.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-directory-time-fields-247/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-directory-time-fields-247/kernel-fat-directory-time-fields-paths.dot","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-directory-time-fields-247/kernel-fat-directory-time-fields.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-entry-cursor-230/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-mode-attrs-218/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat32-fsinfo-views-242/MANIFEST.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat32-fsinfo-views-242/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat32-fsinfo-views-242/evidence.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat32-fsinfo-views-242/kernel-fat32-fsinfo-views.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fs-type-registry-206/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-integer-rounding-177/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ktime-order-predicates-229/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bar-slot-layout-236/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bridge-address-windows-237/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bridge-address-windows-237/evidence.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-msi-msix-layouts-243/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-msi-msix-layouts-243/evidence.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-msi-msix-layouts-243/kernel-pci-msi-msix-layouts.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-pme-state-fields-238/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-pme-state-fields-238/evidence.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-root-ops-routing-232/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-extended-capability-headers-234/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-power-fields-245/MANIFEST.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-power-fields-245/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-power-fields-245/evidence.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-power-fields-245/kernel-pcie-link-power-fields.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-speed-width-235/MANIFEST.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-speed-width-235/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-speed-width-235/evidence.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-speed-width-235/kernel-pcie-link-speed-width.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-ltr-l12-thresholds-246/MANIFEST.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-ltr-l12-thresholds-246/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-ltr-l12-thresholds-246/evidence.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-payload-read-request-sizes-239/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-payload-read-request-sizes-239/evidence.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-payload-read-request-sizes-239/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-payload-read-request-sizes-239/kernel-pcie-payload-read-request-sizes-paths.dot","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-payload-read-request-sizes-239/kernel-pcie-payload-read-request-sizes.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-power-budget-records-241/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-power-budget-records-241/kernel-pcie-power-budget-records.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-reporting-fields-244/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-slot-indicators-240/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-slot-indicators-240/evidence.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-slot-indicators-240/kernel-pcie-slot-indicators.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-vfs-inode-superblock-flags-231/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/facts-and-boundaries.yaml","agent-workspace/tasks/00-gpt-task-protocol-v2.md","deferred-findings.yaml","facts-and-boundaries.yaml","kernel-pcie-virtual-channel-resources-paths.dot","kernel-pcie-virtual-channel-resources.md","mykernel/drivers/pci/access.c","mykernel/drivers/pci/pci.h","mykernel/drivers/pci/probe.c","mykernel/fs/fat/inode.c","mykernel/fs/fat/myos_fat32.c","mykernel/fs/fat/myos_fat32_namei.c","mykernel/fs/fat/namei_vfat.c","mykernel/include/linux/device/pci.h","mykernel/include/linux/fs/fat32.h","mykernel/include/uapi/asm-generic/pci_regs.h","mykernel/include/uapi/linux/msdos_fs.h"],"original_header_first_13":{"lines":[1,13],"five":[390,13,0,0,"6c9121e2e5c5"]},"p13":{"ordinal":758,"physical":759,"utc":"2026-12-27T15:51:09.550Z","sha256_short12":"e2f3b02ed39f"},"P6":36}
M_sample_own:
  "A/C02/E01": {"key":"/cells/C02/E01","cell":{"lines":[447,447],"five":[1098,1,0,0,"92a91e18d8d3"]},"definition":{"lines":[416,416],"five":[116,1,0,0,"408bb00cb750"]},"actual_direction":["H","header"],"payload_fingerprint":"fdd73d9e6fcc","output":[2,1,896],"event_count":1,"first_stop":null,"ordered":["H"],"visited":["H"],"acquired":["H"],"unvisited":[],"function":"F0","consumer":"header","raw_sources":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":939589634,"raw_type":"u32"}],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]}],"bits":{"id":[0,15],"version":[16,19],"next_including_cleared_low_bits":[20,31]},"events":[{"order":1,"consumer":"header","function":"F0","value":[2,1,896]}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "A/C02/E02": {"key":"/cells/C02/E02","cell":{"lines":[448,448],"five":[1096,1,0,0,"245012d3477c"]},"definition":{"lines":[417,417],"five":[130,1,0,0,"40107c5f6fcf"]},"actual_direction":["header","vc"],"payload_fingerprint":"a82e08a1d1b9","output":["F0",384,2],"event_count":1,"first_stop":null,"ordered":["E01","id_gate"],"visited":["E01","id_gate"],"acquired":["E01","id_gate"],"unvisited":[],"function":"F0","consumer":"vc","raw_sources":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":939589634,"raw_type":"u32"}],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]}],"bits":{},"events":[{"order":1,"consumer":"vc","function":"F0","value":["F0",384,2]}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "A/C02/E03": {"key":"/cells/C02/E03","cell":{"lines":[449,449],"five":[1698,1,0,0,"6621c44ff160"]},"definition":{"lines":[418,418],"five":[145,1,0,0,"d6f6bbf03c5e"]},"actual_direction":["vc_port_cap1","counts"],"payload_fingerprint":"537a952c27ae","output":[2,1,2],"event_count":1,"first_stop":null,"ordered":["E02","P1"],"visited":["E02","P1"],"acquired":["E02","P1"],"unvisited":[],"function":"F0","consumer":"counts","raw_sources":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":939589634,"raw_type":"u32"},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[388,392],"raw":2066,"raw_type":"u32"}],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]}],"bits":{"EVCC":[0,2],"LPEVCC":[4,6],"ARB_SIZE":[10,11]},"events":[{"order":1,"consumer":"counts","function":"F0","value":[2,1,2]}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "A/C02/E04": {"key":"/cells/C02/E04","cell":{"lines":[450,450],"five":[1795,1,0,0,"e62d3a4bafb6"]},"definition":{"lines":[419,419],"five":[170,1,0,0,"dcc6da1cab5a"]},"actual_direction":["vc_port_cap2","port_phases"],"payload_fingerprint":"2f4f62db0d69","output":[true,true,true,18],"event_count":1,"first_stop":null,"ordered":["E02","P2"],"visited":["E02","P2"],"acquired":["E02","P2"],"unvisited":[],"function":"F0","consumer":"port_phases","raw_sources":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":939589634,"raw_type":"u32"},{"slot":"P2","function":"F0","relative":[8,12],"absolute":[392,396],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[392,396],"raw":301989902,"raw_type":"u32"}],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"P2","function":"F0","relative":[8,12],"absolute":[392,396],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[392,396]}],"bits":{"phase32":[1,1],"phase64":[2,2],"phase128":[3,3],"ARB_OFF":[24,31]},"events":[{"order":1,"consumer":"port_phases","function":"F0","value":[true,true,true,18]}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "A/C02/E05": {"key":"/cells/C02/E05","cell":{"lines":[451,451],"five":[1632,1,0,0,"7a8a5e2dbf6f"]},"definition":{"lines":[420,420],"five":[116,1,0,0,"7ba2ef5c4f39"]},"actual_direction":["vc_port_ctrl","port_load"],"payload_fingerprint":"e58eed506c93","output":true,"event_count":1,"first_stop":null,"ordered":["E02","PC"],"visited":["E02","PC"],"acquired":["E02","PC"],"unvisited":[],"function":"F0","consumer":"port_load","raw_sources":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":939589634,"raw_type":"u32"},{"slot":"PC","function":"F0","relative":[12,14],"absolute":[396,398],"width":2,"witness_window":[384,436],"visible_prefix_bytes":2,"visible_prefix_window":[396,398],"raw":1,"raw_type":"u16"}],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"PC","function":"F0","relative":[12,14],"absolute":[396,398],"width":2,"witness_window":[384,436],"visible_prefix_bytes":2,"visible_prefix_window":[396,398]}],"bits":{"LOAD":[0,0]},"events":[{"order":1,"consumer":"port_load","function":"F0","value":true}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "A/C02/E06": {"key":"/cells/C02/E06","cell":{"lines":[452,452],"five":[1641,1,0,0,"8e4d6dc9dd86"]},"definition":{"lines":[421,421],"five":[120,1,0,0,"a74f2381e1b2"]},"actual_direction":["vc_port_status","port_table"],"payload_fingerprint":"715f08f1a5c2","output":false,"event_count":1,"first_stop":null,"ordered":["E02","PS"],"visited":["E02","PS"],"acquired":["E02","PS"],"unvisited":[],"function":"F0","consumer":"port_table","raw_sources":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":939589634,"raw_type":"u32"},{"slot":"PS","function":"F0","relative":[14,16],"absolute":[398,400],"width":2,"witness_window":[384,436],"visible_prefix_bytes":2,"visible_prefix_window":[398,400],"raw":0,"raw_type":"u16"}],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"PS","function":"F0","relative":[14,16],"absolute":[398,400],"width":2,"witness_window":[384,436],"visible_prefix_bytes":2,"visible_prefix_window":[398,400]}],"bits":{"TABLE":[0,0]},"events":[{"order":1,"consumer":"port_table","function":"F0","value":false}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "A/C02/E07": {"key":"/cells/C02/E07","cell":{"lines":[453,453],"five":[1745,1,0,0,"0e86d3078802"]},"definition":{"lines":[422,422],"five":[168,1,0,0,"8ad43c78338b"]},"actual_direction":["counts_and_j","record"],"payload_fingerprint":"a5b2dc781388","output":[1,412,416,422],"event_count":1,"first_stop":null,"ordered":["E03","j","index_gate"],"visited":["E03","j","index_gate"],"acquired":["E03","j","index_gate"],"unvisited":[],"function":"F0","consumer":"record","raw_sources":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":939589634,"raw_type":"u32"},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[388,392],"raw":2066,"raw_type":"u32"}],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]}],"bits":{},"events":[{"order":1,"consumer":"record","function":"F0","value":[1,412,416,422]}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "A/C02/E08": {"key":"/cells/C02/E08","cell":{"lines":[454,454],"five":[2457,1,0,0,"f1172f6e28aa"]},"definition":{"lines":[423,423],"five":[209,1,0,0,"eb38b435572a"]},"actual_direction":["record_cap","resource_phases"],"payload_fingerprint":"670b055981a3","output":[false,true,true,true,false,18],"event_count":1,"first_stop":null,"ordered":["E07","Aj"],"visited":["E07","Aj"],"acquired":["E07","Aj"],"unvisited":[],"function":"F0","consumer":"resource_phases","raw_sources":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":939589634,"raw_type":"u32"},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[388,392],"raw":2066,"raw_type":"u32"},{"slot":"Aj","function":"F0","relative":[28,32],"absolute":[412,416],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[412,416],"raw":301989916,"raw_type":"u32"}],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]},{"slot":"Aj","function":"F0","relative":[28,32],"absolute":[412,416],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[412,416]}],"bits":{"phase32":[1,1],"phase64":[2,2],"phase128":[3,3],"phase128_TB":[4,4],"phase256":[5,5],"ARB_OFF":[24,31]},"events":[{"order":1,"consumer":"resource_phases","function":"F0","value":[false,true,true,true,false,18]}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "A/C02/E09": {"key":"/cells/C02/E09","cell":{"lines":[455,455],"five":[2350,1,0,0,"d09aa46128f5"]},"definition":{"lines":[424,424],"five":[167,1,0,0,"32287b133e51"]},"actual_direction":["record_ctrl","resource_control"],"payload_fingerprint":"9d1278b6df36","output":[true,3,5,true],"event_count":1,"first_stop":null,"ordered":["E07","Cj"],"visited":["E07","Cj"],"acquired":["E07","Cj"],"unvisited":[],"function":"F0","consumer":"resource_control","raw_sources":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":939589634,"raw_type":"u32"},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[388,392],"raw":2066,"raw_type":"u32"},{"slot":"Cj","function":"F0","relative":[32,36],"absolute":[416,420],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[416,420],"raw":2231828480,"raw_type":"u32"}],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]},{"slot":"Cj","function":"F0","relative":[32,36],"absolute":[416,420],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[416,420]}],"bits":{"LOAD":[16,16],"ARB_SELECT":[17,19],"ID":[24,26],"ENABLE":[31,31]},"events":[{"order":1,"consumer":"resource_control","function":"F0","value":[true,3,5,true]}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "A/C02/E10": {"key":"/cells/C02/E10","cell":{"lines":[456,456],"five":[2246,1,0,0,"f277443acda2"]},"definition":{"lines":[425,425],"five":[137,1,0,0,"94a1870b2604"]},"actual_direction":["record_status","resource_status"],"payload_fingerprint":"1129b7bbe9d9","output":[false,true],"event_count":1,"first_stop":null,"ordered":["E07","Sj"],"visited":["E07","Sj"],"acquired":["E07","Sj"],"unvisited":[],"function":"F0","consumer":"resource_status","raw_sources":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":939589634,"raw_type":"u32"},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[388,392],"raw":2066,"raw_type":"u32"},{"slot":"Sj","function":"F0","relative":[38,40],"absolute":[422,424],"width":2,"witness_window":[384,436],"visible_prefix_bytes":2,"visible_prefix_window":[422,424],"raw":2,"raw_type":"u16"}],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]},{"slot":"Sj","function":"F0","relative":[38,40],"absolute":[422,424],"width":2,"witness_window":[384,436],"visible_prefix_bytes":2,"visible_prefix_window":[422,424]}],"bits":{"TABLE":[0,0],"NEGO":[1,1]},"events":[{"order":1,"consumer":"resource_status","function":"F0","value":[false,true]}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "A/C02/E11": {"key":"/cells/C02/E11","cell":{"lines":[457,457],"five":[3083,1,0,0,"70cf6cbdcb06"]},"definition":{"lines":[426,426],"five":[154,1,0,0,"0ec16ffa06fc"]},"actual_direction":["port_and_resource_offsets","offset_codes"],"payload_fingerprint":"a521667c47b2","output":[18,18],"event_count":1,"first_stop":null,"ordered":["E04","E08"],"visited":["E04","E08"],"acquired":["E04","E08"],"unvisited":[],"function":"F0","consumer":"offset_codes","raw_sources":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":939589634,"raw_type":"u32"},{"slot":"P2","function":"F0","relative":[8,12],"absolute":[392,396],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[392,396],"raw":301989902,"raw_type":"u32"},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[388,392],"raw":2066,"raw_type":"u32"},{"slot":"Aj","function":"F0","relative":[28,32],"absolute":[412,416],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[412,416],"raw":301989916,"raw_type":"u32"}],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"P2","function":"F0","relative":[8,12],"absolute":[392,396],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[392,396]},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]},{"slot":"Aj","function":"F0","relative":[28,32],"absolute":[412,416],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[412,416]}],"bits":{"port_code":["P2",24,31],"resource_code":["Aj",24,31]},"events":[{"order":1,"consumer":"offset_codes","function":"F0","value":[18,18]}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "A/C02/E12": {"key":"/cells/C02/E12","cell":{"lines":[458,458],"five":[3748,1,0,0,"58e625bef07d"]},"definition":{"lines":[427,427],"five":[179,1,0,0,"007f68aae510"]},"actual_direction":["record_and_id","identity_state"],"payload_fingerprint":"66235b2458c4","output":[1,5,false,true,true],"event_count":1,"first_stop":null,"ordered":["E07","E09","E10"],"visited":["E07","E09","E10"],"acquired":["E07","E09","E10"],"unvisited":[],"function":"F0","consumer":"identity_state","raw_sources":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":939589634,"raw_type":"u32"},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[388,392],"raw":2066,"raw_type":"u32"},{"slot":"Cj","function":"F0","relative":[32,36],"absolute":[416,420],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[416,420],"raw":2231828480,"raw_type":"u32"},{"slot":"Sj","function":"F0","relative":[38,40],"absolute":[422,424],"width":2,"witness_window":[384,436],"visible_prefix_bytes":2,"visible_prefix_window":[422,424],"raw":2,"raw_type":"u16"}],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]},{"slot":"Cj","function":"F0","relative":[32,36],"absolute":[416,420],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[416,420]},{"slot":"Sj","function":"F0","relative":[38,40],"absolute":[422,424],"width":2,"witness_window":[384,436],"visible_prefix_bytes":2,"visible_prefix_window":[422,424]}],"bits":{"id":["Cj",24,26],"ENABLE":["Cj",31,31],"NEGO":["Sj",1,1]},"events":[{"order":1,"consumer":"identity_state","function":"F0","value":[1,5,false,true,true]}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "A/C02/E13": {"key":"/cells/C02/E13","cell":{"lines":[459,459],"five":[3169,1,0,0,"e35b763af38e"]},"definition":{"lines":[428,428],"five":[193,1,0,0,"42d1c85b8fd4"]},"actual_direction":["port_and_resource_phases","shared_phases"],"payload_fingerprint":"20f61d27e2b6","output":[false,true,true],"event_count":1,"first_stop":null,"ordered":["E04","E08"],"visited":["E04","E08"],"acquired":["E04","E08"],"unvisited":[],"function":"F0","consumer":"shared_phases","raw_sources":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":939589634,"raw_type":"u32"},{"slot":"P2","function":"F0","relative":[8,12],"absolute":[392,396],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[392,396],"raw":301989902,"raw_type":"u32"},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[388,392],"raw":2066,"raw_type":"u32"},{"slot":"Aj","function":"F0","relative":[28,32],"absolute":[412,416],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[412,416],"raw":301989916,"raw_type":"u32"}],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"P2","function":"F0","relative":[8,12],"absolute":[392,396],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[392,396]},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]},{"slot":"Aj","function":"F0","relative":[28,32],"absolute":[412,416],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[412,416]}],"bits":{"phase32":["P2","Aj",1,1],"phase64":["P2","Aj",2,2],"phase128":["P2","Aj",3,3]},"events":[{"order":1,"consumer":"shared_phases","function":"F0","value":[false,true,true]}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "A/C02/E14": {"key":"/cells/C02/E14","cell":{"lines":[460,460],"five":[4956,1,0,0,"b9a576be9819"]},"definition":{"lines":[429,429],"five":[206,1,0,0,"9b79074f2fe1"]},"actual_direction":["port_and_resource_tables","table_flags"],"payload_fingerprint":"2b174f64a48f","output":[true,false,true,false],"event_count":1,"first_stop":null,"ordered":["E05","E06","E09","E10"],"visited":["E05","E06","E09","E10"],"acquired":["E05","E06","E09","E10"],"unvisited":[],"function":"F0","consumer":"table_flags","raw_sources":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":939589634,"raw_type":"u32"},{"slot":"PC","function":"F0","relative":[12,14],"absolute":[396,398],"width":2,"witness_window":[384,436],"visible_prefix_bytes":2,"visible_prefix_window":[396,398],"raw":1,"raw_type":"u16"},{"slot":"PS","function":"F0","relative":[14,16],"absolute":[398,400],"width":2,"witness_window":[384,436],"visible_prefix_bytes":2,"visible_prefix_window":[398,400],"raw":0,"raw_type":"u16"},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[388,392],"raw":2066,"raw_type":"u32"},{"slot":"Cj","function":"F0","relative":[32,36],"absolute":[416,420],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[416,420],"raw":2231828480,"raw_type":"u32"},{"slot":"Sj","function":"F0","relative":[38,40],"absolute":[422,424],"width":2,"witness_window":[384,436],"visible_prefix_bytes":2,"visible_prefix_window":[422,424],"raw":2,"raw_type":"u16"}],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"PC","function":"F0","relative":[12,14],"absolute":[396,398],"width":2,"witness_window":[384,436],"visible_prefix_bytes":2,"visible_prefix_window":[396,398]},{"slot":"PS","function":"F0","relative":[14,16],"absolute":[398,400],"width":2,"witness_window":[384,436],"visible_prefix_bytes":2,"visible_prefix_window":[398,400]},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]},{"slot":"Cj","function":"F0","relative":[32,36],"absolute":[416,420],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[416,420]},{"slot":"Sj","function":"F0","relative":[38,40],"absolute":[422,424],"width":2,"witness_window":[384,436],"visible_prefix_bytes":2,"visible_prefix_window":[422,424]}],"bits":{"port_LOAD":["PC",0,0],"port_TABLE":["PS",0,0],"resource_LOAD":["Cj",16,16],"resource_TABLE":["Sj",0,0]},"events":[{"order":1,"consumer":"table_flags","function":"F0","value":[true,false,true,false]}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "A/C04/E01": {"key":"/cells/C04/E01","cell":{"lines":[477,477],"five":[1085,1,0,0,"26ecff2cb791"]},"definition":{"lines":[416,416],"five":[116,1,0,0,"408bb00cb750"]},"actual_direction":["H","header"],"payload_fingerprint":"62d9b639e9c6","output":[9,2,0],"event_count":1,"first_stop":null,"ordered":["H"],"visited":["H"],"acquired":["H"],"unvisited":[],"function":"F1","consumer":"header","raw_sources":[{"slot":"H","function":"F1","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":131081,"raw_type":"u32"}],"expected_input_windows":[{"slot":"H","function":"F1","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]}],"bits":{"id":[0,15],"version":[16,19],"next_including_cleared_low_bits":[20,31]},"events":[{"order":1,"consumer":"header","function":"F1","value":[9,2,0]}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "A/C04/E02": {"key":"/cells/C04/E02","cell":{"lines":[478,478],"five":[1088,1,0,0,"0a6c216a5724"]},"definition":{"lines":[417,417],"five":[130,1,0,0,"40107c5f6fcf"]},"actual_direction":["header","vc"],"payload_fingerprint":"263326a63823","output":["F1",384,9],"event_count":1,"first_stop":null,"ordered":["E01","id_gate"],"visited":["E01","id_gate"],"acquired":["E01","id_gate"],"unvisited":[],"function":"F1","consumer":"vc","raw_sources":[{"slot":"H","function":"F1","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":131081,"raw_type":"u32"}],"expected_input_windows":[{"slot":"H","function":"F1","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]}],"bits":{},"events":[{"order":1,"consumer":"vc","function":"F1","value":["F1",384,9]}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "A/C04/E03": {"key":"/cells/C04/E03","cell":{"lines":[479,479],"five":[1683,1,0,0,"483a4067b74a"]},"definition":{"lines":[418,418],"five":[145,1,0,0,"d6f6bbf03c5e"]},"actual_direction":["vc_port_cap1","counts"],"payload_fingerprint":"c42b0ff8adc2","output":[1,0,0],"event_count":1,"first_stop":null,"ordered":["E02","P1"],"visited":["E02","P1"],"acquired":["E02","P1"],"unvisited":[],"function":"F1","consumer":"counts","raw_sources":[{"slot":"H","function":"F1","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":131081,"raw_type":"u32"},{"slot":"P1","function":"F1","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[388,392],"raw":1,"raw_type":"u32"}],"expected_input_windows":[{"slot":"H","function":"F1","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"P1","function":"F1","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]}],"bits":{"EVCC":[0,2],"LPEVCC":[4,6],"ARB_SIZE":[10,11]},"events":[{"order":1,"consumer":"counts","function":"F1","value":[1,0,0]}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "A/C04/E04": {"key":"/cells/C04/E04","cell":{"lines":[480,480],"five":[1769,1,0,0,"3b5344dc98aa"]},"definition":{"lines":[419,419],"five":[170,1,0,0,"dcc6da1cab5a"]},"actual_direction":["vc_port_cap2","port_phases"],"payload_fingerprint":"d5564f79a0a0","output":[false,false,false,0],"event_count":1,"first_stop":null,"ordered":["E02","P2"],"visited":["E02","P2"],"acquired":["E02","P2"],"unvisited":[],"function":"F1","consumer":"port_phases","raw_sources":[{"slot":"H","function":"F1","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":131081,"raw_type":"u32"},{"slot":"P2","function":"F1","relative":[8,12],"absolute":[392,396],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[392,396],"raw":0,"raw_type":"u32"}],"expected_input_windows":[{"slot":"H","function":"F1","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"P2","function":"F1","relative":[8,12],"absolute":[392,396],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[392,396]}],"bits":{"phase32":[1,1],"phase64":[2,2],"phase128":[3,3],"ARB_OFF":[24,31]},"events":[{"order":1,"consumer":"port_phases","function":"F1","value":[false,false,false,0]}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "A/C04/E05": {"key":"/cells/C04/E05","cell":{"lines":[481,481],"five":[1628,1,0,0,"510b3a1c952d"]},"definition":{"lines":[420,420],"five":[116,1,0,0,"7ba2ef5c4f39"]},"actual_direction":["vc_port_ctrl","port_load"],"payload_fingerprint":"1279c1d44e44","output":false,"event_count":1,"first_stop":null,"ordered":["E02","PC"],"visited":["E02","PC"],"acquired":["E02","PC"],"unvisited":[],"function":"F1","consumer":"port_load","raw_sources":[{"slot":"H","function":"F1","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":131081,"raw_type":"u32"},{"slot":"PC","function":"F1","relative":[12,14],"absolute":[396,398],"width":2,"witness_window":[384,424],"visible_prefix_bytes":2,"visible_prefix_window":[396,398],"raw":0,"raw_type":"u16"}],"expected_input_windows":[{"slot":"H","function":"F1","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"PC","function":"F1","relative":[12,14],"absolute":[396,398],"width":2,"witness_window":[384,424],"visible_prefix_bytes":2,"visible_prefix_window":[396,398]}],"bits":{"LOAD":[0,0]},"events":[{"order":1,"consumer":"port_load","function":"F1","value":false}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "A/C04/E06": {"key":"/cells/C04/E06","cell":{"lines":[482,482],"five":[1635,1,0,0,"4f6756c8d068"]},"definition":{"lines":[421,421],"five":[120,1,0,0,"a74f2381e1b2"]},"actual_direction":["vc_port_status","port_table"],"payload_fingerprint":"783125b58d85","output":false,"event_count":1,"first_stop":null,"ordered":["E02","PS"],"visited":["E02","PS"],"acquired":["E02","PS"],"unvisited":[],"function":"F1","consumer":"port_table","raw_sources":[{"slot":"H","function":"F1","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":131081,"raw_type":"u32"},{"slot":"PS","function":"F1","relative":[14,16],"absolute":[398,400],"width":2,"witness_window":[384,424],"visible_prefix_bytes":2,"visible_prefix_window":[398,400],"raw":0,"raw_type":"u16"}],"expected_input_windows":[{"slot":"H","function":"F1","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"PS","function":"F1","relative":[14,16],"absolute":[398,400],"width":2,"witness_window":[384,424],"visible_prefix_bytes":2,"visible_prefix_window":[398,400]}],"bits":{"TABLE":[0,0]},"events":[{"order":1,"consumer":"port_table","function":"F1","value":false}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "A/C04/E07": {"key":"/cells/C04/E07","cell":{"lines":[483,483],"five":[1733,1,0,0,"af047df3fab9"]},"definition":{"lines":[422,422],"five":[168,1,0,0,"8ad43c78338b"]},"actual_direction":["counts_and_j","record"],"payload_fingerprint":"73ec051e4a5e","output":[1,412,416,422],"event_count":1,"first_stop":null,"ordered":["E03","j","index_gate"],"visited":["E03","j","index_gate"],"acquired":["E03","j","index_gate"],"unvisited":[],"function":"F1","consumer":"record","raw_sources":[{"slot":"H","function":"F1","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":131081,"raw_type":"u32"},{"slot":"P1","function":"F1","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[388,392],"raw":1,"raw_type":"u32"}],"expected_input_windows":[{"slot":"H","function":"F1","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"P1","function":"F1","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]}],"bits":{},"events":[{"order":1,"consumer":"record","function":"F1","value":[1,412,416,422]}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "A/C04/E08": {"key":"/cells/C04/E08","cell":{"lines":[484,484],"five":[2425,1,0,0,"0dfcea5f8be3"]},"definition":{"lines":[423,423],"five":[209,1,0,0,"eb38b435572a"]},"actual_direction":["record_cap","resource_phases"],"payload_fingerprint":"edf518a0f977","output":[false,false,false,false,false,0],"event_count":1,"first_stop":null,"ordered":["E07","Aj"],"visited":["E07","Aj"],"acquired":["E07","Aj"],"unvisited":[],"function":"F1","consumer":"resource_phases","raw_sources":[{"slot":"H","function":"F1","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":131081,"raw_type":"u32"},{"slot":"P1","function":"F1","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[388,392],"raw":1,"raw_type":"u32"},{"slot":"Aj","function":"F1","relative":[28,32],"absolute":[412,416],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[412,416],"raw":0,"raw_type":"u32"}],"expected_input_windows":[{"slot":"H","function":"F1","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"P1","function":"F1","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]},{"slot":"Aj","function":"F1","relative":[28,32],"absolute":[412,416],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[412,416]}],"bits":{"phase32":[1,1],"phase64":[2,2],"phase128":[3,3],"phase128_TB":[4,4],"phase256":[5,5],"ARB_OFF":[24,31]},"events":[{"order":1,"consumer":"resource_phases","function":"F1","value":[false,false,false,false,false,0]}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "A/C04/E09": {"key":"/cells/C04/E09","cell":{"lines":[485,485],"five":[2315,1,0,0,"8c1a59848842"]},"definition":{"lines":[424,424],"five":[167,1,0,0,"32287b133e51"]},"actual_direction":["record_ctrl","resource_control"],"payload_fingerprint":"b5d6922a71e0","output":[false,0,0,false],"event_count":1,"first_stop":null,"ordered":["E07","Cj"],"visited":["E07","Cj"],"acquired":["E07","Cj"],"unvisited":[],"function":"F1","consumer":"resource_control","raw_sources":[{"slot":"H","function":"F1","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":131081,"raw_type":"u32"},{"slot":"P1","function":"F1","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[388,392],"raw":1,"raw_type":"u32"},{"slot":"Cj","function":"F1","relative":[32,36],"absolute":[416,420],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[416,420],"raw":0,"raw_type":"u32"}],"expected_input_windows":[{"slot":"H","function":"F1","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"P1","function":"F1","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]},{"slot":"Cj","function":"F1","relative":[32,36],"absolute":[416,420],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[416,420]}],"bits":{"LOAD":[16,16],"ARB_SELECT":[17,19],"ID":[24,26],"ENABLE":[31,31]},"events":[{"order":1,"consumer":"resource_control","function":"F1","value":[false,0,0,false]}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "A/C04/E10": {"key":"/cells/C04/E10","cell":{"lines":[486,486],"five":[2236,1,0,0,"c85e1c148ffa"]},"definition":{"lines":[425,425],"five":[137,1,0,0,"94a1870b2604"]},"actual_direction":["record_status","resource_status"],"payload_fingerprint":"374a4f0c17b1","output":[false,false],"event_count":1,"first_stop":null,"ordered":["E07","Sj"],"visited":["E07","Sj"],"acquired":["E07","Sj"],"unvisited":[],"function":"F1","consumer":"resource_status","raw_sources":[{"slot":"H","function":"F1","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":131081,"raw_type":"u32"},{"slot":"P1","function":"F1","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[388,392],"raw":1,"raw_type":"u32"},{"slot":"Sj","function":"F1","relative":[38,40],"absolute":[422,424],"width":2,"witness_window":[384,424],"visible_prefix_bytes":2,"visible_prefix_window":[422,424],"raw":0,"raw_type":"u16"}],"expected_input_windows":[{"slot":"H","function":"F1","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"P1","function":"F1","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]},{"slot":"Sj","function":"F1","relative":[38,40],"absolute":[422,424],"width":2,"witness_window":[384,424],"visible_prefix_bytes":2,"visible_prefix_window":[422,424]}],"bits":{"TABLE":[0,0],"NEGO":[1,1]},"events":[{"order":1,"consumer":"resource_status","function":"F1","value":[false,false]}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "A/C04/E11": {"key":"/cells/C04/E11","cell":{"lines":[487,487],"five":[3036,1,0,0,"882da31ff491"]},"definition":{"lines":[426,426],"five":[154,1,0,0,"0ec16ffa06fc"]},"actual_direction":["port_and_resource_offsets","offset_codes"],"payload_fingerprint":"a4b40499673d","output":[0,0],"event_count":1,"first_stop":null,"ordered":["E04","E08"],"visited":["E04","E08"],"acquired":["E04","E08"],"unvisited":[],"function":"F1","consumer":"offset_codes","raw_sources":[{"slot":"H","function":"F1","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":131081,"raw_type":"u32"},{"slot":"P2","function":"F1","relative":[8,12],"absolute":[392,396],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[392,396],"raw":0,"raw_type":"u32"},{"slot":"P1","function":"F1","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[388,392],"raw":1,"raw_type":"u32"},{"slot":"Aj","function":"F1","relative":[28,32],"absolute":[412,416],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[412,416],"raw":0,"raw_type":"u32"}],"expected_input_windows":[{"slot":"H","function":"F1","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"P2","function":"F1","relative":[8,12],"absolute":[392,396],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[392,396]},{"slot":"P1","function":"F1","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]},{"slot":"Aj","function":"F1","relative":[28,32],"absolute":[412,416],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[412,416]}],"bits":{"port_code":["P2",24,31],"resource_code":["Aj",24,31]},"events":[{"order":1,"consumer":"offset_codes","function":"F1","value":[0,0]}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "A/C04/E12": {"key":"/cells/C04/E12","cell":{"lines":[488,488],"five":[3713,1,0,0,"12b190b3cdee"]},"definition":{"lines":[427,427],"five":[179,1,0,0,"007f68aae510"]},"actual_direction":["record_and_id","identity_state"],"payload_fingerprint":"6ad323fc15ea","output":[1,0,false,false,false],"event_count":1,"first_stop":null,"ordered":["E07","E09","E10"],"visited":["E07","E09","E10"],"acquired":["E07","E09","E10"],"unvisited":[],"function":"F1","consumer":"identity_state","raw_sources":[{"slot":"H","function":"F1","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":131081,"raw_type":"u32"},{"slot":"P1","function":"F1","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[388,392],"raw":1,"raw_type":"u32"},{"slot":"Cj","function":"F1","relative":[32,36],"absolute":[416,420],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[416,420],"raw":0,"raw_type":"u32"},{"slot":"Sj","function":"F1","relative":[38,40],"absolute":[422,424],"width":2,"witness_window":[384,424],"visible_prefix_bytes":2,"visible_prefix_window":[422,424],"raw":0,"raw_type":"u16"}],"expected_input_windows":[{"slot":"H","function":"F1","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"P1","function":"F1","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]},{"slot":"Cj","function":"F1","relative":[32,36],"absolute":[416,420],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[416,420]},{"slot":"Sj","function":"F1","relative":[38,40],"absolute":[422,424],"width":2,"witness_window":[384,424],"visible_prefix_bytes":2,"visible_prefix_window":[422,424]}],"bits":{"id":["Cj",24,26],"ENABLE":["Cj",31,31],"NEGO":["Sj",1,1]},"events":[{"order":1,"consumer":"identity_state","function":"F1","value":[1,0,false,false,false]}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "A/C04/E13": {"key":"/cells/C04/E13","cell":{"lines":[489,489],"five":[3130,1,0,0,"4011c17c311c"]},"definition":{"lines":[428,428],"five":[193,1,0,0,"42d1c85b8fd4"]},"actual_direction":["port_and_resource_phases","shared_phases"],"payload_fingerprint":"7d0aada62bd2","output":[false,false,false],"event_count":1,"first_stop":null,"ordered":["E04","E08"],"visited":["E04","E08"],"acquired":["E04","E08"],"unvisited":[],"function":"F1","consumer":"shared_phases","raw_sources":[{"slot":"H","function":"F1","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":131081,"raw_type":"u32"},{"slot":"P2","function":"F1","relative":[8,12],"absolute":[392,396],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[392,396],"raw":0,"raw_type":"u32"},{"slot":"P1","function":"F1","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[388,392],"raw":1,"raw_type":"u32"},{"slot":"Aj","function":"F1","relative":[28,32],"absolute":[412,416],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[412,416],"raw":0,"raw_type":"u32"}],"expected_input_windows":[{"slot":"H","function":"F1","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"P2","function":"F1","relative":[8,12],"absolute":[392,396],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[392,396]},{"slot":"P1","function":"F1","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]},{"slot":"Aj","function":"F1","relative":[28,32],"absolute":[412,416],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[412,416]}],"bits":{"phase32":["P2","Aj",1,1],"phase64":["P2","Aj",2,2],"phase128":["P2","Aj",3,3]},"events":[{"order":1,"consumer":"shared_phases","function":"F1","value":[false,false,false]}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "A/C04/E14": {"key":"/cells/C04/E14","cell":{"lines":[490,490],"five":[4922,1,0,0,"1c24e0b09e1c"]},"definition":{"lines":[429,429],"five":[206,1,0,0,"9b79074f2fe1"]},"actual_direction":["port_and_resource_tables","table_flags"],"payload_fingerprint":"8590c3a1a40b","output":[false,false,false,false],"event_count":1,"first_stop":null,"ordered":["E05","E06","E09","E10"],"visited":["E05","E06","E09","E10"],"acquired":["E05","E06","E09","E10"],"unvisited":[],"function":"F1","consumer":"table_flags","raw_sources":[{"slot":"H","function":"F1","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":131081,"raw_type":"u32"},{"slot":"PC","function":"F1","relative":[12,14],"absolute":[396,398],"width":2,"witness_window":[384,424],"visible_prefix_bytes":2,"visible_prefix_window":[396,398],"raw":0,"raw_type":"u16"},{"slot":"PS","function":"F1","relative":[14,16],"absolute":[398,400],"width":2,"witness_window":[384,424],"visible_prefix_bytes":2,"visible_prefix_window":[398,400],"raw":0,"raw_type":"u16"},{"slot":"P1","function":"F1","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[388,392],"raw":1,"raw_type":"u32"},{"slot":"Cj","function":"F1","relative":[32,36],"absolute":[416,420],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[416,420],"raw":0,"raw_type":"u32"},{"slot":"Sj","function":"F1","relative":[38,40],"absolute":[422,424],"width":2,"witness_window":[384,424],"visible_prefix_bytes":2,"visible_prefix_window":[422,424],"raw":0,"raw_type":"u16"}],"expected_input_windows":[{"slot":"H","function":"F1","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"PC","function":"F1","relative":[12,14],"absolute":[396,398],"width":2,"witness_window":[384,424],"visible_prefix_bytes":2,"visible_prefix_window":[396,398]},{"slot":"PS","function":"F1","relative":[14,16],"absolute":[398,400],"width":2,"witness_window":[384,424],"visible_prefix_bytes":2,"visible_prefix_window":[398,400]},{"slot":"P1","function":"F1","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]},{"slot":"Cj","function":"F1","relative":[32,36],"absolute":[416,420],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[416,420]},{"slot":"Sj","function":"F1","relative":[38,40],"absolute":[422,424],"width":2,"witness_window":[384,424],"visible_prefix_bytes":2,"visible_prefix_window":[422,424]}],"bits":{"port_LOAD":["PC",0,0],"port_TABLE":["PS",0,0],"resource_LOAD":["Cj",16,16],"resource_TABLE":["Sj",0,0]},"events":[{"order":1,"consumer":"table_flags","function":"F1","value":[false,false,false,false]}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "A/C07/E01": {"key":"/cells/C07/E01","cell":{"lines":[522,522],"five":[1098,1,0,0,"a7044c68a470"]},"definition":{"lines":[416,416],"five":[116,1,0,0,"408bb00cb750"]},"actual_direction":["H","header"],"payload_fingerprint":"2c41db9d9871","output":[2,1,896],"event_count":1,"first_stop":null,"ordered":["H"],"visited":["H"],"acquired":["H"],"unvisited":[],"function":"F0","consumer":"header","raw_sources":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":939589634,"raw_type":"u32"}],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]}],"bits":{"id":[0,15],"version":[16,19],"next_including_cleared_low_bits":[20,31]},"events":[{"order":1,"consumer":"header","function":"F0","value":[2,1,896]}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "A/C07/E02": {"key":"/cells/C07/E02","cell":{"lines":[523,523],"five":[1096,1,0,0,"742961dc026b"]},"definition":{"lines":[417,417],"five":[130,1,0,0,"40107c5f6fcf"]},"actual_direction":["header","vc"],"payload_fingerprint":"616ce4e73101","output":["F0",384,2],"event_count":1,"first_stop":null,"ordered":["E01","id_gate"],"visited":["E01","id_gate"],"acquired":["E01","id_gate"],"unvisited":[],"function":"F0","consumer":"vc","raw_sources":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":939589634,"raw_type":"u32"}],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]}],"bits":{},"events":[{"order":1,"consumer":"vc","function":"F0","value":["F0",384,2]}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "A/C07/E03": {"key":"/cells/C07/E03","cell":{"lines":[524,524],"five":[1423,1,0,0,"54cd67212522"]},"definition":{"lines":[418,418],"five":[145,1,0,0,"d6f6bbf03c5e"]},"actual_direction":["vc_port_cap1","counts"],"payload_fingerprint":"6adf7ae5db74","output":null,"event_count":0,"first_stop":{"cause":"SCALAR_WITNESS_ABSENT","check":"P1","target":{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]}},"ordered":["E02","P1"],"visited":["E02","P1"],"acquired":["E02"],"unvisited":[],"function":"F0","consumer":"counts","raw_sources":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":939589634,"raw_type":"u32"}],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]}],"bits":{"EVCC":[0,2],"LPEVCC":[4,6],"ARB_SIZE":[10,11]},"events":[],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "A/C07/E04": {"key":"/cells/C07/E04","cell":{"lines":[525,525],"five":[1795,1,0,0,"dfb6d5ed11ad"]},"definition":{"lines":[419,419],"five":[170,1,0,0,"dcc6da1cab5a"]},"actual_direction":["vc_port_cap2","port_phases"],"payload_fingerprint":"da576cf0c954","output":[true,true,true,18],"event_count":1,"first_stop":null,"ordered":["E02","P2"],"visited":["E02","P2"],"acquired":["E02","P2"],"unvisited":[],"function":"F0","consumer":"port_phases","raw_sources":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":939589634,"raw_type":"u32"},{"slot":"P2","function":"F0","relative":[8,12],"absolute":[392,396],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[392,396],"raw":301989902,"raw_type":"u32"}],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"P2","function":"F0","relative":[8,12],"absolute":[392,396],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[392,396]}],"bits":{"phase32":[1,1],"phase64":[2,2],"phase128":[3,3],"ARB_OFF":[24,31]},"events":[{"order":1,"consumer":"port_phases","function":"F0","value":[true,true,true,18]}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "A/C07/E05": {"key":"/cells/C07/E05","cell":{"lines":[526,526],"five":[1632,1,0,0,"e9a97972ead8"]},"definition":{"lines":[420,420],"five":[116,1,0,0,"7ba2ef5c4f39"]},"actual_direction":["vc_port_ctrl","port_load"],"payload_fingerprint":"459e21d19c79","output":true,"event_count":1,"first_stop":null,"ordered":["E02","PC"],"visited":["E02","PC"],"acquired":["E02","PC"],"unvisited":[],"function":"F0","consumer":"port_load","raw_sources":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":939589634,"raw_type":"u32"},{"slot":"PC","function":"F0","relative":[12,14],"absolute":[396,398],"width":2,"witness_window":[384,436],"visible_prefix_bytes":2,"visible_prefix_window":[396,398],"raw":1,"raw_type":"u16"}],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"PC","function":"F0","relative":[12,14],"absolute":[396,398],"width":2,"witness_window":[384,436],"visible_prefix_bytes":2,"visible_prefix_window":[396,398]}],"bits":{"LOAD":[0,0]},"events":[{"order":1,"consumer":"port_load","function":"F0","value":true}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "A/C07/E06": {"key":"/cells/C07/E06","cell":{"lines":[527,527],"five":[1641,1,0,0,"e1eaaed84782"]},"definition":{"lines":[421,421],"five":[120,1,0,0,"a74f2381e1b2"]},"actual_direction":["vc_port_status","port_table"],"payload_fingerprint":"038bdfc03f17","output":false,"event_count":1,"first_stop":null,"ordered":["E02","PS"],"visited":["E02","PS"],"acquired":["E02","PS"],"unvisited":[],"function":"F0","consumer":"port_table","raw_sources":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":939589634,"raw_type":"u32"},{"slot":"PS","function":"F0","relative":[14,16],"absolute":[398,400],"width":2,"witness_window":[384,436],"visible_prefix_bytes":2,"visible_prefix_window":[398,400],"raw":0,"raw_type":"u16"}],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"PS","function":"F0","relative":[14,16],"absolute":[398,400],"width":2,"witness_window":[384,436],"visible_prefix_bytes":2,"visible_prefix_window":[398,400]}],"bits":{"TABLE":[0,0]},"events":[{"order":1,"consumer":"port_table","function":"F0","value":false}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "A/C07/E07": {"key":"/cells/C07/E07","cell":{"lines":[528,528],"five":[1023,1,0,0,"c787f2bf0db7"]},"definition":{"lines":[422,422],"five":[168,1,0,0,"8ad43c78338b"]},"actual_direction":["counts_and_j","record"],"payload_fingerprint":"8910ec469861","output":null,"event_count":0,"first_stop":{"cause":"DEPENDENCY_ABSENT","check":"E03","root":{"cause":"SCALAR_WITNESS_ABSENT","check":"P1","target":{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]}}},"ordered":["E03","j","index_gate"],"visited":["E03"],"acquired":[],"unvisited":["j","index_gate"],"function":"F0","consumer":"record","raw_sources":[],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]}],"bits":{},"events":[],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "A/C07/E08": {"key":"/cells/C07/E08","cell":{"lines":[529,529],"five":[1330,1,0,0,"99fa421e6733"]},"definition":{"lines":[423,423],"five":[209,1,0,0,"eb38b435572a"]},"actual_direction":["record_cap","resource_phases"],"payload_fingerprint":"35ee43548ebf","output":null,"event_count":0,"first_stop":{"cause":"DEPENDENCY_ABSENT","check":"E07","root":{"cause":"SCALAR_WITNESS_ABSENT","check":"P1","target":{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]}}},"ordered":["E07","Aj"],"visited":["E07"],"acquired":[],"unvisited":["Aj"],"function":"F0","consumer":"resource_phases","raw_sources":[],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]},{"slot":"Aj","function":"F0","relative":[16,20],"absolute":[400,404],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[400,404]}],"bits":{"phase32":[1,1],"phase64":[2,2],"phase128":[3,3],"phase128_TB":[4,4],"phase256":[5,5],"ARB_OFF":[24,31]},"events":[],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "A/C07/E09": {"key":"/cells/C07/E09","cell":{"lines":[530,530],"five":[1251,1,0,0,"66a53c47a10c"]},"definition":{"lines":[424,424],"five":[167,1,0,0,"32287b133e51"]},"actual_direction":["record_ctrl","resource_control"],"payload_fingerprint":"b0577e336b27","output":null,"event_count":0,"first_stop":{"cause":"DEPENDENCY_ABSENT","check":"E07","root":{"cause":"SCALAR_WITNESS_ABSENT","check":"P1","target":{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]}}},"ordered":["E07","Cj"],"visited":["E07"],"acquired":[],"unvisited":["Cj"],"function":"F0","consumer":"resource_control","raw_sources":[],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]},{"slot":"Cj","function":"F0","relative":[20,24],"absolute":[404,408],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[404,408]}],"bits":{"LOAD":[16,16],"ARB_SELECT":[17,19],"ID":[24,26],"ENABLE":[31,31]},"events":[],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "A/C07/E10": {"key":"/cells/C07/E10","cell":{"lines":[531,531],"five":[1181,1,0,0,"ad4a1d62ddc4"]},"definition":{"lines":[425,425],"five":[137,1,0,0,"94a1870b2604"]},"actual_direction":["record_status","resource_status"],"payload_fingerprint":"2c0f68218a23","output":null,"event_count":0,"first_stop":{"cause":"DEPENDENCY_ABSENT","check":"E07","root":{"cause":"SCALAR_WITNESS_ABSENT","check":"P1","target":{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]}}},"ordered":["E07","Sj"],"visited":["E07"],"acquired":[],"unvisited":["Sj"],"function":"F0","consumer":"resource_status","raw_sources":[],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]},{"slot":"Sj","function":"F0","relative":[26,28],"absolute":[410,412],"width":2,"witness_window":[384,436],"visible_prefix_bytes":2,"visible_prefix_window":[410,412]}],"bits":{"TABLE":[0,0],"NEGO":[1,1]},"events":[],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "A/C07/E11": {"key":"/cells/C07/E11","cell":{"lines":[532,532],"five":[2231,1,0,0,"5784a1ac99cc"]},"definition":{"lines":[426,426],"five":[154,1,0,0,"0ec16ffa06fc"]},"actual_direction":["port_and_resource_offsets","offset_codes"],"payload_fingerprint":"e3de6e00ef9c","output":null,"event_count":0,"first_stop":{"cause":"DEPENDENCY_ABSENT","check":"E08","root":{"cause":"SCALAR_WITNESS_ABSENT","check":"P1","target":{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]}}},"ordered":["E04","E08"],"visited":["E04","E08"],"acquired":["E04"],"unvisited":[],"function":"F0","consumer":"offset_codes","raw_sources":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":939589634,"raw_type":"u32"},{"slot":"P2","function":"F0","relative":[8,12],"absolute":[392,396],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[392,396],"raw":301989902,"raw_type":"u32"}],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"P2","function":"F0","relative":[8,12],"absolute":[392,396],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[392,396]},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]},{"slot":"Aj","function":"F0","relative":[16,20],"absolute":[400,404],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[400,404]}],"bits":{"port_code":["P2",24,31],"resource_code":["Aj",24,31]},"events":[],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "A/C07/E12": {"key":"/cells/C07/E12","cell":{"lines":[533,533],"five":[1426,1,0,0,"27fb2ea422ff"]},"definition":{"lines":[427,427],"five":[179,1,0,0,"007f68aae510"]},"actual_direction":["record_and_id","identity_state"],"payload_fingerprint":"02058e778deb","output":null,"event_count":0,"first_stop":{"cause":"DEPENDENCY_ABSENT","check":"E07","root":{"cause":"SCALAR_WITNESS_ABSENT","check":"P1","target":{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]}}},"ordered":["E07","E09","E10"],"visited":["E07"],"acquired":[],"unvisited":["E09","E10"],"function":"F0","consumer":"identity_state","raw_sources":[],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]},{"slot":"Cj","function":"F0","relative":[20,24],"absolute":[404,408],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[404,408]},{"slot":"Sj","function":"F0","relative":[26,28],"absolute":[410,412],"width":2,"witness_window":[384,436],"visible_prefix_bytes":2,"visible_prefix_window":[410,412]}],"bits":{"id":["Cj",24,26],"ENABLE":["Cj",31,31],"NEGO":["Sj",1,1]},"events":[],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "A/C07/E13": {"key":"/cells/C07/E13","cell":{"lines":[534,534],"five":[2296,1,0,0,"df1a38186272"]},"definition":{"lines":[428,428],"five":[193,1,0,0,"42d1c85b8fd4"]},"actual_direction":["port_and_resource_phases","shared_phases"],"payload_fingerprint":"6e9c71629278","output":null,"event_count":0,"first_stop":{"cause":"DEPENDENCY_ABSENT","check":"E08","root":{"cause":"SCALAR_WITNESS_ABSENT","check":"P1","target":{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]}}},"ordered":["E04","E08"],"visited":["E04","E08"],"acquired":["E04"],"unvisited":[],"function":"F0","consumer":"shared_phases","raw_sources":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":939589634,"raw_type":"u32"},{"slot":"P2","function":"F0","relative":[8,12],"absolute":[392,396],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[392,396],"raw":301989902,"raw_type":"u32"}],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"P2","function":"F0","relative":[8,12],"absolute":[392,396],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[392,396]},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]},{"slot":"Aj","function":"F0","relative":[16,20],"absolute":[400,404],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[400,404]}],"bits":{"phase32":["P2","Aj",1,1],"phase64":["P2","Aj",2,2],"phase128":["P2","Aj",3,3]},"events":[],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "A/C07/E14": {"key":"/cells/C07/E14","cell":{"lines":[535,535],"five":[3267,1,0,0,"082b5c0aac5c"]},"definition":{"lines":[429,429],"five":[206,1,0,0,"9b79074f2fe1"]},"actual_direction":["port_and_resource_tables","table_flags"],"payload_fingerprint":"0c35157ae121","output":null,"event_count":0,"first_stop":{"cause":"DEPENDENCY_ABSENT","check":"E09","root":{"cause":"SCALAR_WITNESS_ABSENT","check":"P1","target":{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]}}},"ordered":["E05","E06","E09","E10"],"visited":["E05","E06","E09"],"acquired":["E05","E06"],"unvisited":["E10"],"function":"F0","consumer":"table_flags","raw_sources":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":939589634,"raw_type":"u32"},{"slot":"PC","function":"F0","relative":[12,14],"absolute":[396,398],"width":2,"witness_window":[384,436],"visible_prefix_bytes":2,"visible_prefix_window":[396,398],"raw":1,"raw_type":"u16"},{"slot":"PS","function":"F0","relative":[14,16],"absolute":[398,400],"width":2,"witness_window":[384,436],"visible_prefix_bytes":2,"visible_prefix_window":[398,400],"raw":0,"raw_type":"u16"}],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"PC","function":"F0","relative":[12,14],"absolute":[396,398],"width":2,"witness_window":[384,436],"visible_prefix_bytes":2,"visible_prefix_window":[396,398]},{"slot":"PS","function":"F0","relative":[14,16],"absolute":[398,400],"width":2,"witness_window":[384,436],"visible_prefix_bytes":2,"visible_prefix_window":[398,400]},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]},{"slot":"Cj","function":"F0","relative":[20,24],"absolute":[404,408],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[404,408]},{"slot":"Sj","function":"F0","relative":[26,28],"absolute":[410,412],"width":2,"witness_window":[384,436],"visible_prefix_bytes":2,"visible_prefix_window":[410,412]}],"bits":{"port_LOAD":["PC",0,0],"port_TABLE":["PS",0,0],"resource_LOAD":["Cj",16,16],"resource_TABLE":["Sj",0,0]},"events":[],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "A/C10/E01": {"key":"/cells/C10/E01","cell":{"lines":[567,567],"five":[1098,1,0,0,"2a96d094f347"]},"definition":{"lines":[416,416],"five":[116,1,0,0,"408bb00cb750"]},"actual_direction":["H","header"],"payload_fingerprint":"a25975169db5","output":[2,1,896],"event_count":1,"first_stop":null,"ordered":["H"],"visited":["H"],"acquired":["H"],"unvisited":[],"function":"F0","consumer":"header","raw_sources":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":939589634,"raw_type":"u32"}],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]}],"bits":{"id":[0,15],"version":[16,19],"next_including_cleared_low_bits":[20,31]},"events":[{"order":1,"consumer":"header","function":"F0","value":[2,1,896]}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "A/C10/E02": {"key":"/cells/C10/E02","cell":{"lines":[568,568],"five":[1096,1,0,0,"277c1d00f34f"]},"definition":{"lines":[417,417],"five":[130,1,0,0,"40107c5f6fcf"]},"actual_direction":["header","vc"],"payload_fingerprint":"0e18a173f423","output":["F0",384,2],"event_count":1,"first_stop":null,"ordered":["E01","id_gate"],"visited":["E01","id_gate"],"acquired":["E01","id_gate"],"unvisited":[],"function":"F0","consumer":"vc","raw_sources":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":939589634,"raw_type":"u32"}],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]}],"bits":{},"events":[{"order":1,"consumer":"vc","function":"F0","value":["F0",384,2]}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "A/C10/E03": {"key":"/cells/C10/E03","cell":{"lines":[569,569],"five":[1698,1,0,0,"a40011331a02"]},"definition":{"lines":[418,418],"five":[145,1,0,0,"d6f6bbf03c5e"]},"actual_direction":["vc_port_cap1","counts"],"payload_fingerprint":"ad7583889eda","output":[2,1,2],"event_count":1,"first_stop":null,"ordered":["E02","P1"],"visited":["E02","P1"],"acquired":["E02","P1"],"unvisited":[],"function":"F0","consumer":"counts","raw_sources":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":939589634,"raw_type":"u32"},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[388,392],"raw":2066,"raw_type":"u32"}],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]}],"bits":{"EVCC":[0,2],"LPEVCC":[4,6],"ARB_SIZE":[10,11]},"events":[{"order":1,"consumer":"counts","function":"F0","value":[2,1,2]}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "A/C10/E04": {"key":"/cells/C10/E04","cell":{"lines":[570,570],"five":[1795,1,0,0,"4d7ce237e1f0"]},"definition":{"lines":[419,419],"five":[170,1,0,0,"dcc6da1cab5a"]},"actual_direction":["vc_port_cap2","port_phases"],"payload_fingerprint":"84146050cf0f","output":[true,true,true,18],"event_count":1,"first_stop":null,"ordered":["E02","P2"],"visited":["E02","P2"],"acquired":["E02","P2"],"unvisited":[],"function":"F0","consumer":"port_phases","raw_sources":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":939589634,"raw_type":"u32"},{"slot":"P2","function":"F0","relative":[8,12],"absolute":[392,396],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[392,396],"raw":301989902,"raw_type":"u32"}],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"P2","function":"F0","relative":[8,12],"absolute":[392,396],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[392,396]}],"bits":{"phase32":[1,1],"phase64":[2,2],"phase128":[3,3],"ARB_OFF":[24,31]},"events":[{"order":1,"consumer":"port_phases","function":"F0","value":[true,true,true,18]}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "A/C10/E05": {"key":"/cells/C10/E05","cell":{"lines":[571,571],"five":[1632,1,0,0,"43ab422663ad"]},"definition":{"lines":[420,420],"five":[116,1,0,0,"7ba2ef5c4f39"]},"actual_direction":["vc_port_ctrl","port_load"],"payload_fingerprint":"cea90faa190a","output":true,"event_count":1,"first_stop":null,"ordered":["E02","PC"],"visited":["E02","PC"],"acquired":["E02","PC"],"unvisited":[],"function":"F0","consumer":"port_load","raw_sources":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":939589634,"raw_type":"u32"},{"slot":"PC","function":"F0","relative":[12,14],"absolute":[396,398],"width":2,"witness_window":[384,416],"visible_prefix_bytes":2,"visible_prefix_window":[396,398],"raw":1,"raw_type":"u16"}],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"PC","function":"F0","relative":[12,14],"absolute":[396,398],"width":2,"witness_window":[384,416],"visible_prefix_bytes":2,"visible_prefix_window":[396,398]}],"bits":{"LOAD":[0,0]},"events":[{"order":1,"consumer":"port_load","function":"F0","value":true}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "A/C10/E06": {"key":"/cells/C10/E06","cell":{"lines":[572,572],"five":[1641,1,0,0,"930af78407c2"]},"definition":{"lines":[421,421],"five":[120,1,0,0,"a74f2381e1b2"]},"actual_direction":["vc_port_status","port_table"],"payload_fingerprint":"1cf9579d6742","output":false,"event_count":1,"first_stop":null,"ordered":["E02","PS"],"visited":["E02","PS"],"acquired":["E02","PS"],"unvisited":[],"function":"F0","consumer":"port_table","raw_sources":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":939589634,"raw_type":"u32"},{"slot":"PS","function":"F0","relative":[14,16],"absolute":[398,400],"width":2,"witness_window":[384,416],"visible_prefix_bytes":2,"visible_prefix_window":[398,400],"raw":0,"raw_type":"u16"}],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"PS","function":"F0","relative":[14,16],"absolute":[398,400],"width":2,"witness_window":[384,416],"visible_prefix_bytes":2,"visible_prefix_window":[398,400]}],"bits":{"TABLE":[0,0]},"events":[{"order":1,"consumer":"port_table","function":"F0","value":false}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "A/C10/E07": {"key":"/cells/C10/E07","cell":{"lines":[573,573],"five":[1745,1,0,0,"e9572772ede7"]},"definition":{"lines":[422,422],"five":[168,1,0,0,"8ad43c78338b"]},"actual_direction":["counts_and_j","record"],"payload_fingerprint":"45033351af8f","output":[1,412,416,422],"event_count":1,"first_stop":null,"ordered":["E03","j","index_gate"],"visited":["E03","j","index_gate"],"acquired":["E03","j","index_gate"],"unvisited":[],"function":"F0","consumer":"record","raw_sources":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":939589634,"raw_type":"u32"},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[388,392],"raw":2066,"raw_type":"u32"}],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]}],"bits":{},"events":[{"order":1,"consumer":"record","function":"F0","value":[1,412,416,422]}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "A/C10/E08": {"key":"/cells/C10/E08","cell":{"lines":[574,574],"five":[2457,1,0,0,"43f6d2edf1c3"]},"definition":{"lines":[423,423],"five":[209,1,0,0,"eb38b435572a"]},"actual_direction":["record_cap","resource_phases"],"payload_fingerprint":"516e54a87cf0","output":[false,true,true,true,false,18],"event_count":1,"first_stop":null,"ordered":["E07","Aj"],"visited":["E07","Aj"],"acquired":["E07","Aj"],"unvisited":[],"function":"F0","consumer":"resource_phases","raw_sources":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":939589634,"raw_type":"u32"},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[388,392],"raw":2066,"raw_type":"u32"},{"slot":"Aj","function":"F0","relative":[28,32],"absolute":[412,416],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[412,416],"raw":301989916,"raw_type":"u32"}],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]},{"slot":"Aj","function":"F0","relative":[28,32],"absolute":[412,416],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[412,416]}],"bits":{"phase32":[1,1],"phase64":[2,2],"phase128":[3,3],"phase128_TB":[4,4],"phase256":[5,5],"ARB_OFF":[24,31]},"events":[{"order":1,"consumer":"resource_phases","function":"F0","value":[false,true,true,true,false,18]}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "A/C10/E09": {"key":"/cells/C10/E09","cell":{"lines":[575,575],"five":[2015,1,0,0,"d798f15adbf5"]},"definition":{"lines":[424,424],"five":[167,1,0,0,"32287b133e51"]},"actual_direction":["record_ctrl","resource_control"],"payload_fingerprint":"1a105f1bf09f","output":null,"event_count":0,"first_stop":{"cause":"WINDOW_INCOMPLETE","check":"Cj","target":{"slot":"Cj","function":"F0","relative":[32,36],"absolute":[416,420],"width":4,"witness_window":[384,416],"visible_prefix_bytes":0,"visible_prefix_window":null}},"ordered":["E07","Cj"],"visited":["E07","Cj"],"acquired":["E07"],"unvisited":[],"function":"F0","consumer":"resource_control","raw_sources":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":939589634,"raw_type":"u32"},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[388,392],"raw":2066,"raw_type":"u32"}],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]},{"slot":"Cj","function":"F0","relative":[32,36],"absolute":[416,420],"width":4,"witness_window":[384,416],"visible_prefix_bytes":0,"visible_prefix_window":null}],"bits":{"LOAD":[16,16],"ARB_SELECT":[17,19],"ID":[24,26],"ENABLE":[31,31]},"events":[],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "A/C10/E10": {"key":"/cells/C10/E10","cell":{"lines":[576,576],"five":[1945,1,0,0,"151ff6a4a3bd"]},"definition":{"lines":[425,425],"five":[137,1,0,0,"94a1870b2604"]},"actual_direction":["record_status","resource_status"],"payload_fingerprint":"1cbcf9853fd9","output":null,"event_count":0,"first_stop":{"cause":"WINDOW_INCOMPLETE","check":"Sj","target":{"slot":"Sj","function":"F0","relative":[38,40],"absolute":[422,424],"width":2,"witness_window":[384,416],"visible_prefix_bytes":0,"visible_prefix_window":null}},"ordered":["E07","Sj"],"visited":["E07","Sj"],"acquired":["E07"],"unvisited":[],"function":"F0","consumer":"resource_status","raw_sources":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":939589634,"raw_type":"u32"},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[388,392],"raw":2066,"raw_type":"u32"}],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]},{"slot":"Sj","function":"F0","relative":[38,40],"absolute":[422,424],"width":2,"witness_window":[384,416],"visible_prefix_bytes":0,"visible_prefix_window":null}],"bits":{"TABLE":[0,0],"NEGO":[1,1]},"events":[],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "A/C10/E11": {"key":"/cells/C10/E11","cell":{"lines":[577,577],"five":[3083,1,0,0,"7d23a08096ba"]},"definition":{"lines":[426,426],"five":[154,1,0,0,"0ec16ffa06fc"]},"actual_direction":["port_and_resource_offsets","offset_codes"],"payload_fingerprint":"2f961a39de82","output":[18,18],"event_count":1,"first_stop":null,"ordered":["E04","E08"],"visited":["E04","E08"],"acquired":["E04","E08"],"unvisited":[],"function":"F0","consumer":"offset_codes","raw_sources":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":939589634,"raw_type":"u32"},{"slot":"P2","function":"F0","relative":[8,12],"absolute":[392,396],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[392,396],"raw":301989902,"raw_type":"u32"},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[388,392],"raw":2066,"raw_type":"u32"},{"slot":"Aj","function":"F0","relative":[28,32],"absolute":[412,416],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[412,416],"raw":301989916,"raw_type":"u32"}],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"P2","function":"F0","relative":[8,12],"absolute":[392,396],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[392,396]},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]},{"slot":"Aj","function":"F0","relative":[28,32],"absolute":[412,416],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[412,416]}],"bits":{"port_code":["P2",24,31],"resource_code":["Aj",24,31]},"events":[{"order":1,"consumer":"offset_codes","function":"F0","value":[18,18]}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "A/C10/E12": {"key":"/cells/C10/E12","cell":{"lines":[578,578],"five":[2235,1,0,0,"b9bac3832cdf"]},"definition":{"lines":[427,427],"five":[179,1,0,0,"007f68aae510"]},"actual_direction":["record_and_id","identity_state"],"payload_fingerprint":"534222f73cc6","output":null,"event_count":0,"first_stop":{"cause":"DEPENDENCY_ABSENT","check":"E09","root":{"cause":"WINDOW_INCOMPLETE","check":"Cj","target":{"slot":"Cj","function":"F0","relative":[32,36],"absolute":[416,420],"width":4,"witness_window":[384,416],"visible_prefix_bytes":0,"visible_prefix_window":null}}},"ordered":["E07","E09","E10"],"visited":["E07","E09"],"acquired":["E07"],"unvisited":["E10"],"function":"F0","consumer":"identity_state","raw_sources":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":939589634,"raw_type":"u32"},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[388,392],"raw":2066,"raw_type":"u32"}],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]},{"slot":"Cj","function":"F0","relative":[32,36],"absolute":[416,420],"width":4,"witness_window":[384,416],"visible_prefix_bytes":0,"visible_prefix_window":null},{"slot":"Sj","function":"F0","relative":[38,40],"absolute":[422,424],"width":2,"witness_window":[384,416],"visible_prefix_bytes":0,"visible_prefix_window":null}],"bits":{"id":["Cj",24,26],"ENABLE":["Cj",31,31],"NEGO":["Sj",1,1]},"events":[],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "A/C10/E13": {"key":"/cells/C10/E13","cell":{"lines":[579,579],"five":[3169,1,0,0,"94af38963e9a"]},"definition":{"lines":[428,428],"five":[193,1,0,0,"42d1c85b8fd4"]},"actual_direction":["port_and_resource_phases","shared_phases"],"payload_fingerprint":"18a9862135ea","output":[false,true,true],"event_count":1,"first_stop":null,"ordered":["E04","E08"],"visited":["E04","E08"],"acquired":["E04","E08"],"unvisited":[],"function":"F0","consumer":"shared_phases","raw_sources":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":939589634,"raw_type":"u32"},{"slot":"P2","function":"F0","relative":[8,12],"absolute":[392,396],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[392,396],"raw":301989902,"raw_type":"u32"},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[388,392],"raw":2066,"raw_type":"u32"},{"slot":"Aj","function":"F0","relative":[28,32],"absolute":[412,416],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[412,416],"raw":301989916,"raw_type":"u32"}],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"P2","function":"F0","relative":[8,12],"absolute":[392,396],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[392,396]},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]},{"slot":"Aj","function":"F0","relative":[28,32],"absolute":[412,416],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[412,416]}],"bits":{"phase32":["P2","Aj",1,1],"phase64":["P2","Aj",2,2],"phase128":["P2","Aj",3,3]},"events":[{"order":1,"consumer":"shared_phases","function":"F0","value":[false,true,true]}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "A/C10/E14": {"key":"/cells/C10/E14","cell":{"lines":[580,580],"five":[3250,1,0,0,"439e4c7be4dc"]},"definition":{"lines":[429,429],"five":[206,1,0,0,"9b79074f2fe1"]},"actual_direction":["port_and_resource_tables","table_flags"],"payload_fingerprint":"d8821fcb1d49","output":null,"event_count":0,"first_stop":{"cause":"DEPENDENCY_ABSENT","check":"E09","root":{"cause":"WINDOW_INCOMPLETE","check":"Cj","target":{"slot":"Cj","function":"F0","relative":[32,36],"absolute":[416,420],"width":4,"witness_window":[384,416],"visible_prefix_bytes":0,"visible_prefix_window":null}}},"ordered":["E05","E06","E09","E10"],"visited":["E05","E06","E09"],"acquired":["E05","E06"],"unvisited":["E10"],"function":"F0","consumer":"table_flags","raw_sources":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":939589634,"raw_type":"u32"},{"slot":"PC","function":"F0","relative":[12,14],"absolute":[396,398],"width":2,"witness_window":[384,416],"visible_prefix_bytes":2,"visible_prefix_window":[396,398],"raw":1,"raw_type":"u16"},{"slot":"PS","function":"F0","relative":[14,16],"absolute":[398,400],"width":2,"witness_window":[384,416],"visible_prefix_bytes":2,"visible_prefix_window":[398,400],"raw":0,"raw_type":"u16"}],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"PC","function":"F0","relative":[12,14],"absolute":[396,398],"width":2,"witness_window":[384,416],"visible_prefix_bytes":2,"visible_prefix_window":[396,398]},{"slot":"PS","function":"F0","relative":[14,16],"absolute":[398,400],"width":2,"witness_window":[384,416],"visible_prefix_bytes":2,"visible_prefix_window":[398,400]},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]},{"slot":"Cj","function":"F0","relative":[32,36],"absolute":[416,420],"width":4,"witness_window":[384,416],"visible_prefix_bytes":0,"visible_prefix_window":null},{"slot":"Sj","function":"F0","relative":[38,40],"absolute":[422,424],"width":2,"witness_window":[384,416],"visible_prefix_bytes":0,"visible_prefix_window":null}],"bits":{"port_LOAD":["PC",0,0],"port_TABLE":["PS",0,0],"resource_LOAD":["Cj",16,16],"resource_TABLE":["Sj",0,0]},"events":[],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "B/C02/E01": {"key":"E01 case_C02","cell":{"lines":[420,420],"five":[1267,1,0,0,"13852396fc43"]},"definition":{"lines":[418,418],"five":[174,1,0,0,"b769d454adcb"]},"actual_direction":["H","header"],"payload_fingerprint":"fdd73d9e6fcc","output":[2,1,896],"event_count":1,"first_stop":null,"ordered":["H"],"visited":["H"],"acquired":["H"],"unvisited":[],"function":"F0","consumer":"header","raw_sources":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":939589634,"raw_type":"u32"}],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]}],"bits":{"id":[0,15],"version":[16,19],"next_including_cleared_low_bits":[20,31]},"events":[{"order":1,"consumer":"header","function":"F0","value":[2,1,896]}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "B/C02/E02": {"key":"E02 case_C02","cell":{"lines":[439,439],"five":[1275,1,0,0,"57be99d02013"]},"definition":{"lines":[437,437],"five":[191,1,0,0,"977fd0e9b0ff"]},"actual_direction":["header","vc"],"payload_fingerprint":"a82e08a1d1b9","output":["F0",384,2],"event_count":1,"first_stop":null,"ordered":["E01","id_gate"],"visited":["E01","id_gate"],"acquired":["E01","id_gate"],"unvisited":[],"function":"F0","consumer":"vc","raw_sources":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":939589634,"raw_type":"u32"}],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]}],"bits":{},"events":[{"order":1,"consumer":"vc","function":"F0","value":["F0",384,2]}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "B/C02/E03": {"key":"E03 case_C02","cell":{"lines":[458,458],"five":[1955,1,0,0,"b0ede77c1c92"]},"definition":{"lines":[456,456],"five":[218,1,0,0,"9c80b0682c3f"]},"actual_direction":["vc_port_cap1","counts"],"payload_fingerprint":"537a952c27ae","output":[2,1,2],"event_count":1,"first_stop":null,"ordered":["E02","P1"],"visited":["E02","P1"],"acquired":["E02","P1"],"unvisited":[],"function":"F0","consumer":"counts","raw_sources":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":939589634,"raw_type":"u32"},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[388,392],"raw":2066,"raw_type":"u32"}],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]}],"bits":{"EVCC":[0,2],"LPEVCC":[4,6],"ARB_SIZE":[10,11]},"events":[{"order":1,"consumer":"counts","function":"F0","value":[2,1,2]}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "B/C02/E04": {"key":"E04 case_C02","cell":{"lines":[477,477],"five":[2058,1,0,0,"d1df4ed64e44"]},"definition":{"lines":[475,475],"five":[252,1,0,0,"ac526040f4f2"]},"actual_direction":["vc_port_cap2","port_phases"],"payload_fingerprint":"2f4f62db0d69","output":[true,true,true,18],"event_count":1,"first_stop":null,"ordered":["E02","P2"],"visited":["E02","P2"],"acquired":["E02","P2"],"unvisited":[],"function":"F0","consumer":"port_phases","raw_sources":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":939589634,"raw_type":"u32"},{"slot":"P2","function":"F0","relative":[8,12],"absolute":[392,396],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[392,396],"raw":301989902,"raw_type":"u32"}],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"P2","function":"F0","relative":[8,12],"absolute":[392,396],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[392,396]}],"bits":{"phase32":[1,1],"phase64":[2,2],"phase128":[3,3],"ARB_OFF":[24,31]},"events":[{"order":1,"consumer":"port_phases","function":"F0","value":[true,true,true,18]}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "B/C02/E05": {"key":"E05 case_C02","cell":{"lines":[496,496],"five":[1877,1,0,0,"f4ff36c35e05"]},"definition":{"lines":[494,494],"five":[184,1,0,0,"f8e75c00b549"]},"actual_direction":["vc_port_ctrl","port_load"],"payload_fingerprint":"e58eed506c93","output":true,"event_count":1,"first_stop":null,"ordered":["E02","PC"],"visited":["E02","PC"],"acquired":["E02","PC"],"unvisited":[],"function":"F0","consumer":"port_load","raw_sources":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":939589634,"raw_type":"u32"},{"slot":"PC","function":"F0","relative":[12,14],"absolute":[396,398],"width":2,"witness_window":[384,436],"visible_prefix_bytes":2,"visible_prefix_window":[396,398],"raw":1,"raw_type":"u16"}],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"PC","function":"F0","relative":[12,14],"absolute":[396,398],"width":2,"witness_window":[384,436],"visible_prefix_bytes":2,"visible_prefix_window":[396,398]}],"bits":{"LOAD":[0,0]},"events":[{"order":1,"consumer":"port_load","function":"F0","value":true}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "B/C02/E06": {"key":"E06 case_C02","cell":{"lines":[515,515],"five":[1886,1,0,0,"b18a0c95f459"]},"definition":{"lines":[513,513],"five":[191,1,0,0,"9778ecebfaf4"]},"actual_direction":["vc_port_status","port_table"],"payload_fingerprint":"715f08f1a5c2","output":false,"event_count":1,"first_stop":null,"ordered":["E02","PS"],"visited":["E02","PS"],"acquired":["E02","PS"],"unvisited":[],"function":"F0","consumer":"port_table","raw_sources":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":939589634,"raw_type":"u32"},{"slot":"PS","function":"F0","relative":[14,16],"absolute":[398,400],"width":2,"witness_window":[384,436],"visible_prefix_bytes":2,"visible_prefix_window":[398,400],"raw":0,"raw_type":"u16"}],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"PS","function":"F0","relative":[14,16],"absolute":[398,400],"width":2,"witness_window":[384,436],"visible_prefix_bytes":2,"visible_prefix_window":[398,400]}],"bits":{"TABLE":[0,0]},"events":[{"order":1,"consumer":"port_table","function":"F0","value":false}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "B/C02/E07": {"key":"E07 case_C02","cell":{"lines":[534,534],"five":[2012,1,0,0,"c9f0387ea248"]},"definition":{"lines":[532,532],"five":[249,1,0,0,"f01addb16216"]},"actual_direction":["counts_and_j","record"],"payload_fingerprint":"a5b2dc781388","output":[1,412,416,422],"event_count":1,"first_stop":null,"ordered":["E03","j","index_gate"],"visited":["E03","j","index_gate"],"acquired":["E03","j","index_gate"],"unvisited":[],"function":"F0","consumer":"record","raw_sources":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":939589634,"raw_type":"u32"},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[388,392],"raw":2066,"raw_type":"u32"}],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]}],"bits":{},"events":[{"order":1,"consumer":"record","function":"F0","value":[1,412,416,422]}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "B/C02/E08": {"key":"E08 case_C02","cell":{"lines":[553,553],"five":[2802,1,0,0,"7ce6be75f2d5"]},"definition":{"lines":[551,551],"five":[301,1,0,0,"67a76e3d76c9"]},"actual_direction":["record_cap","resource_phases"],"payload_fingerprint":"670b055981a3","output":[false,true,true,true,false,18],"event_count":1,"first_stop":null,"ordered":["E07","Aj"],"visited":["E07","Aj"],"acquired":["E07","Aj"],"unvisited":[],"function":"F0","consumer":"resource_phases","raw_sources":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":939589634,"raw_type":"u32"},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[388,392],"raw":2066,"raw_type":"u32"},{"slot":"Aj","function":"F0","relative":[28,32],"absolute":[412,416],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[412,416],"raw":301989916,"raw_type":"u32"}],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]},{"slot":"Aj","function":"F0","relative":[28,32],"absolute":[412,416],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[412,416]}],"bits":{"phase32":[1,1],"phase64":[2,2],"phase128":[3,3],"phase128_TB":[4,4],"phase256":[5,5],"ARB_OFF":[24,31]},"events":[{"order":1,"consumer":"resource_phases","function":"F0","value":[false,true,true,true,false,18]}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "B/C02/E09": {"key":"E09 case_C02","cell":{"lines":[572,572],"five":[2683,1,0,0,"fec1a0a89c6d"]},"definition":{"lines":[570,570],"five":[253,1,0,0,"cbd5e23cc21c"]},"actual_direction":["record_ctrl","resource_control"],"payload_fingerprint":"9d1278b6df36","output":[true,3,5,true],"event_count":1,"first_stop":null,"ordered":["E07","Cj"],"visited":["E07","Cj"],"acquired":["E07","Cj"],"unvisited":[],"function":"F0","consumer":"resource_control","raw_sources":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":939589634,"raw_type":"u32"},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[388,392],"raw":2066,"raw_type":"u32"},{"slot":"Cj","function":"F0","relative":[32,36],"absolute":[416,420],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[416,420],"raw":2231828480,"raw_type":"u32"}],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]},{"slot":"Cj","function":"F0","relative":[32,36],"absolute":[416,420],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[416,420]}],"bits":{"LOAD":[16,16],"ARB_SELECT":[17,19],"ID":[24,26],"ENABLE":[31,31]},"events":[{"order":1,"consumer":"resource_control","function":"F0","value":[true,3,5,true]}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "B/C02/E10": {"key":"E10 case_C02","cell":{"lines":[591,591],"five":[2567,1,0,0,"9c39b05af5ae"]},"definition":{"lines":[589,589],"five":[216,1,0,0,"d55c4bc70785"]},"actual_direction":["record_status","resource_status"],"payload_fingerprint":"1129b7bbe9d9","output":[false,true],"event_count":1,"first_stop":null,"ordered":["E07","Sj"],"visited":["E07","Sj"],"acquired":["E07","Sj"],"unvisited":[],"function":"F0","consumer":"resource_status","raw_sources":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":939589634,"raw_type":"u32"},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[388,392],"raw":2066,"raw_type":"u32"},{"slot":"Sj","function":"F0","relative":[38,40],"absolute":[422,424],"width":2,"witness_window":[384,436],"visible_prefix_bytes":2,"visible_prefix_window":[422,424],"raw":2,"raw_type":"u16"}],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]},{"slot":"Sj","function":"F0","relative":[38,40],"absolute":[422,424],"width":2,"witness_window":[384,436],"visible_prefix_bytes":2,"visible_prefix_window":[422,424]}],"bits":{"TABLE":[0,0],"NEGO":[1,1]},"events":[{"order":1,"consumer":"resource_status","function":"F0","value":[false,true]}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "B/C02/E11": {"key":"E11 case_C02","cell":{"lines":[610,610],"five":[3504,1,0,0,"d1b4f8077c9f"]},"definition":{"lines":[608,608],"five":[240,1,0,0,"c1925fb9276c"]},"actual_direction":["port_and_resource_offsets","offset_codes"],"payload_fingerprint":"a521667c47b2","output":[18,18],"event_count":1,"first_stop":null,"ordered":["E04","E08"],"visited":["E04","E08"],"acquired":["E04","E08"],"unvisited":[],"function":"F0","consumer":"offset_codes","raw_sources":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":939589634,"raw_type":"u32"},{"slot":"P2","function":"F0","relative":[8,12],"absolute":[392,396],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[392,396],"raw":301989902,"raw_type":"u32"},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[388,392],"raw":2066,"raw_type":"u32"},{"slot":"Aj","function":"F0","relative":[28,32],"absolute":[412,416],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[412,416],"raw":301989916,"raw_type":"u32"}],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"P2","function":"F0","relative":[8,12],"absolute":[392,396],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[392,396]},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]},{"slot":"Aj","function":"F0","relative":[28,32],"absolute":[412,416],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[412,416]}],"bits":{"port_code":["P2",24,31],"resource_code":["Aj",24,31]},"events":[{"order":1,"consumer":"offset_codes","function":"F0","value":[18,18]}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "B/C02/E12": {"key":"E12 case_C02","cell":{"lines":[629,629],"five":[4277,1,0,0,"d3a3362bc3c2"]},"definition":{"lines":[627,627],"five":[271,1,0,0,"50949456bb6d"]},"actual_direction":["record_and_id","identity_state"],"payload_fingerprint":"66235b2458c4","output":[1,5,false,true,true],"event_count":1,"first_stop":null,"ordered":["E07","E09","E10"],"visited":["E07","E09","E10"],"acquired":["E07","E09","E10"],"unvisited":[],"function":"F0","consumer":"identity_state","raw_sources":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":939589634,"raw_type":"u32"},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[388,392],"raw":2066,"raw_type":"u32"},{"slot":"Cj","function":"F0","relative":[32,36],"absolute":[416,420],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[416,420],"raw":2231828480,"raw_type":"u32"},{"slot":"Sj","function":"F0","relative":[38,40],"absolute":[422,424],"width":2,"witness_window":[384,436],"visible_prefix_bytes":2,"visible_prefix_window":[422,424],"raw":2,"raw_type":"u16"}],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]},{"slot":"Cj","function":"F0","relative":[32,36],"absolute":[416,420],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[416,420]},{"slot":"Sj","function":"F0","relative":[38,40],"absolute":[422,424],"width":2,"witness_window":[384,436],"visible_prefix_bytes":2,"visible_prefix_window":[422,424]}],"bits":{"id":["Cj",24,26],"ENABLE":["Cj",31,31],"NEGO":["Sj",1,1]},"events":[{"order":1,"consumer":"identity_state","function":"F0","value":[1,5,false,true,true]}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "B/C02/E13": {"key":"E13 case_C02","cell":{"lines":[648,648],"five":[3614,1,0,0,"8e416744b562"]},"definition":{"lines":[646,646],"five":[293,1,0,0,"e55ca2f06220"]},"actual_direction":["port_and_resource_phases","shared_phases"],"payload_fingerprint":"20f61d27e2b6","output":[false,true,true],"event_count":1,"first_stop":null,"ordered":["E04","E08"],"visited":["E04","E08"],"acquired":["E04","E08"],"unvisited":[],"function":"F0","consumer":"shared_phases","raw_sources":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":939589634,"raw_type":"u32"},{"slot":"P2","function":"F0","relative":[8,12],"absolute":[392,396],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[392,396],"raw":301989902,"raw_type":"u32"},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[388,392],"raw":2066,"raw_type":"u32"},{"slot":"Aj","function":"F0","relative":[28,32],"absolute":[412,416],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[412,416],"raw":301989916,"raw_type":"u32"}],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"P2","function":"F0","relative":[8,12],"absolute":[392,396],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[392,396]},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]},{"slot":"Aj","function":"F0","relative":[28,32],"absolute":[412,416],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[412,416]}],"bits":{"phase32":["P2","Aj",1,1],"phase64":["P2","Aj",2,2],"phase128":["P2","Aj",3,3]},"events":[{"order":1,"consumer":"shared_phases","function":"F0","value":[false,true,true]}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "B/C02/E14": {"key":"E14 case_C02","cell":{"lines":[667,667],"five":[5639,1,0,0,"07a18c7dbaa4"]},"definition":{"lines":[665,665],"five":[302,1,0,0,"139a32313938"]},"actual_direction":["port_and_resource_tables","table_flags"],"payload_fingerprint":"2b174f64a48f","output":[true,false,true,false],"event_count":1,"first_stop":null,"ordered":["E05","E06","E09","E10"],"visited":["E05","E06","E09","E10"],"acquired":["E05","E06","E09","E10"],"unvisited":[],"function":"F0","consumer":"table_flags","raw_sources":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":939589634,"raw_type":"u32"},{"slot":"PC","function":"F0","relative":[12,14],"absolute":[396,398],"width":2,"witness_window":[384,436],"visible_prefix_bytes":2,"visible_prefix_window":[396,398],"raw":1,"raw_type":"u16"},{"slot":"PS","function":"F0","relative":[14,16],"absolute":[398,400],"width":2,"witness_window":[384,436],"visible_prefix_bytes":2,"visible_prefix_window":[398,400],"raw":0,"raw_type":"u16"},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[388,392],"raw":2066,"raw_type":"u32"},{"slot":"Cj","function":"F0","relative":[32,36],"absolute":[416,420],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[416,420],"raw":2231828480,"raw_type":"u32"},{"slot":"Sj","function":"F0","relative":[38,40],"absolute":[422,424],"width":2,"witness_window":[384,436],"visible_prefix_bytes":2,"visible_prefix_window":[422,424],"raw":2,"raw_type":"u16"}],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"PC","function":"F0","relative":[12,14],"absolute":[396,398],"width":2,"witness_window":[384,436],"visible_prefix_bytes":2,"visible_prefix_window":[396,398]},{"slot":"PS","function":"F0","relative":[14,16],"absolute":[398,400],"width":2,"witness_window":[384,436],"visible_prefix_bytes":2,"visible_prefix_window":[398,400]},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]},{"slot":"Cj","function":"F0","relative":[32,36],"absolute":[416,420],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[416,420]},{"slot":"Sj","function":"F0","relative":[38,40],"absolute":[422,424],"width":2,"witness_window":[384,436],"visible_prefix_bytes":2,"visible_prefix_window":[422,424]}],"bits":{"port_LOAD":["PC",0,0],"port_TABLE":["PS",0,0],"resource_LOAD":["Cj",16,16],"resource_TABLE":["Sj",0,0]},"events":[{"order":1,"consumer":"table_flags","function":"F0","value":[true,false,true,false]}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "B/C04/E01": {"key":"E01 case_C04","cell":{"lines":[422,422],"five":[1254,1,0,0,"f24d123a4135"]},"definition":{"lines":[418,418],"five":[174,1,0,0,"b769d454adcb"]},"actual_direction":["H","header"],"payload_fingerprint":"62d9b639e9c6","output":[9,2,0],"event_count":1,"first_stop":null,"ordered":["H"],"visited":["H"],"acquired":["H"],"unvisited":[],"function":"F1","consumer":"header","raw_sources":[{"slot":"H","function":"F1","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":131081,"raw_type":"u32"}],"expected_input_windows":[{"slot":"H","function":"F1","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]}],"bits":{"id":[0,15],"version":[16,19],"next_including_cleared_low_bits":[20,31]},"events":[{"order":1,"consumer":"header","function":"F1","value":[9,2,0]}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "B/C04/E02": {"key":"E02 case_C04","cell":{"lines":[441,441],"five":[1267,1,0,0,"efd1ddeed300"]},"definition":{"lines":[437,437],"five":[191,1,0,0,"977fd0e9b0ff"]},"actual_direction":["header","vc"],"payload_fingerprint":"263326a63823","output":["F1",384,9],"event_count":1,"first_stop":null,"ordered":["E01","id_gate"],"visited":["E01","id_gate"],"acquired":["E01","id_gate"],"unvisited":[],"function":"F1","consumer":"vc","raw_sources":[{"slot":"H","function":"F1","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":131081,"raw_type":"u32"}],"expected_input_windows":[{"slot":"H","function":"F1","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]}],"bits":{},"events":[{"order":1,"consumer":"vc","function":"F1","value":["F1",384,9]}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "B/C04/E03": {"key":"E03 case_C04","cell":{"lines":[460,460],"five":[1940,1,0,0,"a0c1c5ca63fb"]},"definition":{"lines":[456,456],"five":[218,1,0,0,"9c80b0682c3f"]},"actual_direction":["vc_port_cap1","counts"],"payload_fingerprint":"c42b0ff8adc2","output":[1,0,0],"event_count":1,"first_stop":null,"ordered":["E02","P1"],"visited":["E02","P1"],"acquired":["E02","P1"],"unvisited":[],"function":"F1","consumer":"counts","raw_sources":[{"slot":"H","function":"F1","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":131081,"raw_type":"u32"},{"slot":"P1","function":"F1","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[388,392],"raw":1,"raw_type":"u32"}],"expected_input_windows":[{"slot":"H","function":"F1","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"P1","function":"F1","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]}],"bits":{"EVCC":[0,2],"LPEVCC":[4,6],"ARB_SIZE":[10,11]},"events":[{"order":1,"consumer":"counts","function":"F1","value":[1,0,0]}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "B/C04/E04": {"key":"E04 case_C04","cell":{"lines":[479,479],"five":[2032,1,0,0,"4898fc2d67d2"]},"definition":{"lines":[475,475],"five":[252,1,0,0,"ac526040f4f2"]},"actual_direction":["vc_port_cap2","port_phases"],"payload_fingerprint":"d5564f79a0a0","output":[false,false,false,0],"event_count":1,"first_stop":null,"ordered":["E02","P2"],"visited":["E02","P2"],"acquired":["E02","P2"],"unvisited":[],"function":"F1","consumer":"port_phases","raw_sources":[{"slot":"H","function":"F1","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":131081,"raw_type":"u32"},{"slot":"P2","function":"F1","relative":[8,12],"absolute":[392,396],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[392,396],"raw":0,"raw_type":"u32"}],"expected_input_windows":[{"slot":"H","function":"F1","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"P2","function":"F1","relative":[8,12],"absolute":[392,396],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[392,396]}],"bits":{"phase32":[1,1],"phase64":[2,2],"phase128":[3,3],"ARB_OFF":[24,31]},"events":[{"order":1,"consumer":"port_phases","function":"F1","value":[false,false,false,0]}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "B/C04/E05": {"key":"E05 case_C04","cell":{"lines":[498,498],"five":[1873,1,0,0,"1b069dfc8eed"]},"definition":{"lines":[494,494],"five":[184,1,0,0,"f8e75c00b549"]},"actual_direction":["vc_port_ctrl","port_load"],"payload_fingerprint":"1279c1d44e44","output":false,"event_count":1,"first_stop":null,"ordered":["E02","PC"],"visited":["E02","PC"],"acquired":["E02","PC"],"unvisited":[],"function":"F1","consumer":"port_load","raw_sources":[{"slot":"H","function":"F1","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":131081,"raw_type":"u32"},{"slot":"PC","function":"F1","relative":[12,14],"absolute":[396,398],"width":2,"witness_window":[384,424],"visible_prefix_bytes":2,"visible_prefix_window":[396,398],"raw":0,"raw_type":"u16"}],"expected_input_windows":[{"slot":"H","function":"F1","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"PC","function":"F1","relative":[12,14],"absolute":[396,398],"width":2,"witness_window":[384,424],"visible_prefix_bytes":2,"visible_prefix_window":[396,398]}],"bits":{"LOAD":[0,0]},"events":[{"order":1,"consumer":"port_load","function":"F1","value":false}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "B/C04/E06": {"key":"E06 case_C04","cell":{"lines":[517,517],"five":[1880,1,0,0,"5bd2b3e6f457"]},"definition":{"lines":[513,513],"five":[191,1,0,0,"9778ecebfaf4"]},"actual_direction":["vc_port_status","port_table"],"payload_fingerprint":"783125b58d85","output":false,"event_count":1,"first_stop":null,"ordered":["E02","PS"],"visited":["E02","PS"],"acquired":["E02","PS"],"unvisited":[],"function":"F1","consumer":"port_table","raw_sources":[{"slot":"H","function":"F1","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":131081,"raw_type":"u32"},{"slot":"PS","function":"F1","relative":[14,16],"absolute":[398,400],"width":2,"witness_window":[384,424],"visible_prefix_bytes":2,"visible_prefix_window":[398,400],"raw":0,"raw_type":"u16"}],"expected_input_windows":[{"slot":"H","function":"F1","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"PS","function":"F1","relative":[14,16],"absolute":[398,400],"width":2,"witness_window":[384,424],"visible_prefix_bytes":2,"visible_prefix_window":[398,400]}],"bits":{"TABLE":[0,0]},"events":[{"order":1,"consumer":"port_table","function":"F1","value":false}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "B/C04/E07": {"key":"E07 case_C04","cell":{"lines":[536,536],"five":[2000,1,0,0,"50421aebc1de"]},"definition":{"lines":[532,532],"five":[249,1,0,0,"f01addb16216"]},"actual_direction":["counts_and_j","record"],"payload_fingerprint":"73ec051e4a5e","output":[1,412,416,422],"event_count":1,"first_stop":null,"ordered":["E03","j","index_gate"],"visited":["E03","j","index_gate"],"acquired":["E03","j","index_gate"],"unvisited":[],"function":"F1","consumer":"record","raw_sources":[{"slot":"H","function":"F1","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":131081,"raw_type":"u32"},{"slot":"P1","function":"F1","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[388,392],"raw":1,"raw_type":"u32"}],"expected_input_windows":[{"slot":"H","function":"F1","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"P1","function":"F1","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]}],"bits":{},"events":[{"order":1,"consumer":"record","function":"F1","value":[1,412,416,422]}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "B/C04/E08": {"key":"E08 case_C04","cell":{"lines":[555,555],"five":[2770,1,0,0,"eea94a6b6da1"]},"definition":{"lines":[551,551],"five":[301,1,0,0,"67a76e3d76c9"]},"actual_direction":["record_cap","resource_phases"],"payload_fingerprint":"edf518a0f977","output":[false,false,false,false,false,0],"event_count":1,"first_stop":null,"ordered":["E07","Aj"],"visited":["E07","Aj"],"acquired":["E07","Aj"],"unvisited":[],"function":"F1","consumer":"resource_phases","raw_sources":[{"slot":"H","function":"F1","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":131081,"raw_type":"u32"},{"slot":"P1","function":"F1","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[388,392],"raw":1,"raw_type":"u32"},{"slot":"Aj","function":"F1","relative":[28,32],"absolute":[412,416],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[412,416],"raw":0,"raw_type":"u32"}],"expected_input_windows":[{"slot":"H","function":"F1","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"P1","function":"F1","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]},{"slot":"Aj","function":"F1","relative":[28,32],"absolute":[412,416],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[412,416]}],"bits":{"phase32":[1,1],"phase64":[2,2],"phase128":[3,3],"phase128_TB":[4,4],"phase256":[5,5],"ARB_OFF":[24,31]},"events":[{"order":1,"consumer":"resource_phases","function":"F1","value":[false,false,false,false,false,0]}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "B/C04/E09": {"key":"E09 case_C04","cell":{"lines":[574,574],"five":[2648,1,0,0,"571d2fdf6892"]},"definition":{"lines":[570,570],"five":[253,1,0,0,"cbd5e23cc21c"]},"actual_direction":["record_ctrl","resource_control"],"payload_fingerprint":"b5d6922a71e0","output":[false,0,0,false],"event_count":1,"first_stop":null,"ordered":["E07","Cj"],"visited":["E07","Cj"],"acquired":["E07","Cj"],"unvisited":[],"function":"F1","consumer":"resource_control","raw_sources":[{"slot":"H","function":"F1","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":131081,"raw_type":"u32"},{"slot":"P1","function":"F1","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[388,392],"raw":1,"raw_type":"u32"},{"slot":"Cj","function":"F1","relative":[32,36],"absolute":[416,420],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[416,420],"raw":0,"raw_type":"u32"}],"expected_input_windows":[{"slot":"H","function":"F1","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"P1","function":"F1","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]},{"slot":"Cj","function":"F1","relative":[32,36],"absolute":[416,420],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[416,420]}],"bits":{"LOAD":[16,16],"ARB_SELECT":[17,19],"ID":[24,26],"ENABLE":[31,31]},"events":[{"order":1,"consumer":"resource_control","function":"F1","value":[false,0,0,false]}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "B/C04/E10": {"key":"E10 case_C04","cell":{"lines":[593,593],"five":[2557,1,0,0,"697e1df429b0"]},"definition":{"lines":[589,589],"five":[216,1,0,0,"d55c4bc70785"]},"actual_direction":["record_status","resource_status"],"payload_fingerprint":"374a4f0c17b1","output":[false,false],"event_count":1,"first_stop":null,"ordered":["E07","Sj"],"visited":["E07","Sj"],"acquired":["E07","Sj"],"unvisited":[],"function":"F1","consumer":"resource_status","raw_sources":[{"slot":"H","function":"F1","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":131081,"raw_type":"u32"},{"slot":"P1","function":"F1","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[388,392],"raw":1,"raw_type":"u32"},{"slot":"Sj","function":"F1","relative":[38,40],"absolute":[422,424],"width":2,"witness_window":[384,424],"visible_prefix_bytes":2,"visible_prefix_window":[422,424],"raw":0,"raw_type":"u16"}],"expected_input_windows":[{"slot":"H","function":"F1","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"P1","function":"F1","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]},{"slot":"Sj","function":"F1","relative":[38,40],"absolute":[422,424],"width":2,"witness_window":[384,424],"visible_prefix_bytes":2,"visible_prefix_window":[422,424]}],"bits":{"TABLE":[0,0],"NEGO":[1,1]},"events":[{"order":1,"consumer":"resource_status","function":"F1","value":[false,false]}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "B/C04/E11": {"key":"E11 case_C04","cell":{"lines":[612,612],"five":[3457,1,0,0,"7c3ffeaa735c"]},"definition":{"lines":[608,608],"five":[240,1,0,0,"c1925fb9276c"]},"actual_direction":["port_and_resource_offsets","offset_codes"],"payload_fingerprint":"a4b40499673d","output":[0,0],"event_count":1,"first_stop":null,"ordered":["E04","E08"],"visited":["E04","E08"],"acquired":["E04","E08"],"unvisited":[],"function":"F1","consumer":"offset_codes","raw_sources":[{"slot":"H","function":"F1","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":131081,"raw_type":"u32"},{"slot":"P2","function":"F1","relative":[8,12],"absolute":[392,396],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[392,396],"raw":0,"raw_type":"u32"},{"slot":"P1","function":"F1","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[388,392],"raw":1,"raw_type":"u32"},{"slot":"Aj","function":"F1","relative":[28,32],"absolute":[412,416],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[412,416],"raw":0,"raw_type":"u32"}],"expected_input_windows":[{"slot":"H","function":"F1","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"P2","function":"F1","relative":[8,12],"absolute":[392,396],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[392,396]},{"slot":"P1","function":"F1","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]},{"slot":"Aj","function":"F1","relative":[28,32],"absolute":[412,416],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[412,416]}],"bits":{"port_code":["P2",24,31],"resource_code":["Aj",24,31]},"events":[{"order":1,"consumer":"offset_codes","function":"F1","value":[0,0]}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "B/C04/E12": {"key":"E12 case_C04","cell":{"lines":[631,631],"five":[4242,1,0,0,"053129ae6999"]},"definition":{"lines":[627,627],"five":[271,1,0,0,"50949456bb6d"]},"actual_direction":["record_and_id","identity_state"],"payload_fingerprint":"6ad323fc15ea","output":[1,0,false,false,false],"event_count":1,"first_stop":null,"ordered":["E07","E09","E10"],"visited":["E07","E09","E10"],"acquired":["E07","E09","E10"],"unvisited":[],"function":"F1","consumer":"identity_state","raw_sources":[{"slot":"H","function":"F1","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":131081,"raw_type":"u32"},{"slot":"P1","function":"F1","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[388,392],"raw":1,"raw_type":"u32"},{"slot":"Cj","function":"F1","relative":[32,36],"absolute":[416,420],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[416,420],"raw":0,"raw_type":"u32"},{"slot":"Sj","function":"F1","relative":[38,40],"absolute":[422,424],"width":2,"witness_window":[384,424],"visible_prefix_bytes":2,"visible_prefix_window":[422,424],"raw":0,"raw_type":"u16"}],"expected_input_windows":[{"slot":"H","function":"F1","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"P1","function":"F1","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]},{"slot":"Cj","function":"F1","relative":[32,36],"absolute":[416,420],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[416,420]},{"slot":"Sj","function":"F1","relative":[38,40],"absolute":[422,424],"width":2,"witness_window":[384,424],"visible_prefix_bytes":2,"visible_prefix_window":[422,424]}],"bits":{"id":["Cj",24,26],"ENABLE":["Cj",31,31],"NEGO":["Sj",1,1]},"events":[{"order":1,"consumer":"identity_state","function":"F1","value":[1,0,false,false,false]}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "B/C04/E13": {"key":"E13 case_C04","cell":{"lines":[650,650],"five":[3575,1,0,0,"33dd5c1349c7"]},"definition":{"lines":[646,646],"five":[293,1,0,0,"e55ca2f06220"]},"actual_direction":["port_and_resource_phases","shared_phases"],"payload_fingerprint":"7d0aada62bd2","output":[false,false,false],"event_count":1,"first_stop":null,"ordered":["E04","E08"],"visited":["E04","E08"],"acquired":["E04","E08"],"unvisited":[],"function":"F1","consumer":"shared_phases","raw_sources":[{"slot":"H","function":"F1","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":131081,"raw_type":"u32"},{"slot":"P2","function":"F1","relative":[8,12],"absolute":[392,396],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[392,396],"raw":0,"raw_type":"u32"},{"slot":"P1","function":"F1","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[388,392],"raw":1,"raw_type":"u32"},{"slot":"Aj","function":"F1","relative":[28,32],"absolute":[412,416],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[412,416],"raw":0,"raw_type":"u32"}],"expected_input_windows":[{"slot":"H","function":"F1","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"P2","function":"F1","relative":[8,12],"absolute":[392,396],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[392,396]},{"slot":"P1","function":"F1","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]},{"slot":"Aj","function":"F1","relative":[28,32],"absolute":[412,416],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[412,416]}],"bits":{"phase32":["P2","Aj",1,1],"phase64":["P2","Aj",2,2],"phase128":["P2","Aj",3,3]},"events":[{"order":1,"consumer":"shared_phases","function":"F1","value":[false,false,false]}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "B/C04/E14": {"key":"E14 case_C04","cell":{"lines":[669,669],"five":[5605,1,0,0,"52ed9ec9ca72"]},"definition":{"lines":[665,665],"five":[302,1,0,0,"139a32313938"]},"actual_direction":["port_and_resource_tables","table_flags"],"payload_fingerprint":"8590c3a1a40b","output":[false,false,false,false],"event_count":1,"first_stop":null,"ordered":["E05","E06","E09","E10"],"visited":["E05","E06","E09","E10"],"acquired":["E05","E06","E09","E10"],"unvisited":[],"function":"F1","consumer":"table_flags","raw_sources":[{"slot":"H","function":"F1","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":131081,"raw_type":"u32"},{"slot":"PC","function":"F1","relative":[12,14],"absolute":[396,398],"width":2,"witness_window":[384,424],"visible_prefix_bytes":2,"visible_prefix_window":[396,398],"raw":0,"raw_type":"u16"},{"slot":"PS","function":"F1","relative":[14,16],"absolute":[398,400],"width":2,"witness_window":[384,424],"visible_prefix_bytes":2,"visible_prefix_window":[398,400],"raw":0,"raw_type":"u16"},{"slot":"P1","function":"F1","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[388,392],"raw":1,"raw_type":"u32"},{"slot":"Cj","function":"F1","relative":[32,36],"absolute":[416,420],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[416,420],"raw":0,"raw_type":"u32"},{"slot":"Sj","function":"F1","relative":[38,40],"absolute":[422,424],"width":2,"witness_window":[384,424],"visible_prefix_bytes":2,"visible_prefix_window":[422,424],"raw":0,"raw_type":"u16"}],"expected_input_windows":[{"slot":"H","function":"F1","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"PC","function":"F1","relative":[12,14],"absolute":[396,398],"width":2,"witness_window":[384,424],"visible_prefix_bytes":2,"visible_prefix_window":[396,398]},{"slot":"PS","function":"F1","relative":[14,16],"absolute":[398,400],"width":2,"witness_window":[384,424],"visible_prefix_bytes":2,"visible_prefix_window":[398,400]},{"slot":"P1","function":"F1","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]},{"slot":"Cj","function":"F1","relative":[32,36],"absolute":[416,420],"width":4,"witness_window":[384,424],"visible_prefix_bytes":4,"visible_prefix_window":[416,420]},{"slot":"Sj","function":"F1","relative":[38,40],"absolute":[422,424],"width":2,"witness_window":[384,424],"visible_prefix_bytes":2,"visible_prefix_window":[422,424]}],"bits":{"port_LOAD":["PC",0,0],"port_TABLE":["PS",0,0],"resource_LOAD":["Cj",16,16],"resource_TABLE":["Sj",0,0]},"events":[{"order":1,"consumer":"table_flags","function":"F1","value":[false,false,false,false]}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "B/C07/E01": {"key":"E01 case_C07","cell":{"lines":[425,425],"five":[1267,1,0,0,"75067402d1ea"]},"definition":{"lines":[418,418],"five":[174,1,0,0,"b769d454adcb"]},"actual_direction":["H","header"],"payload_fingerprint":"2c41db9d9871","output":[2,1,896],"event_count":1,"first_stop":null,"ordered":["H"],"visited":["H"],"acquired":["H"],"unvisited":[],"function":"F0","consumer":"header","raw_sources":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":939589634,"raw_type":"u32"}],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]}],"bits":{"id":[0,15],"version":[16,19],"next_including_cleared_low_bits":[20,31]},"events":[{"order":1,"consumer":"header","function":"F0","value":[2,1,896]}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "B/C07/E02": {"key":"E02 case_C07","cell":{"lines":[444,444],"five":[1275,1,0,0,"e07412d6c1cb"]},"definition":{"lines":[437,437],"five":[191,1,0,0,"977fd0e9b0ff"]},"actual_direction":["header","vc"],"payload_fingerprint":"616ce4e73101","output":["F0",384,2],"event_count":1,"first_stop":null,"ordered":["E01","id_gate"],"visited":["E01","id_gate"],"acquired":["E01","id_gate"],"unvisited":[],"function":"F0","consumer":"vc","raw_sources":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":939589634,"raw_type":"u32"}],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]}],"bits":{},"events":[{"order":1,"consumer":"vc","function":"F0","value":["F0",384,2]}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "B/C07/E03": {"key":"E03 case_C07","cell":{"lines":[463,463],"five":[1638,1,0,0,"653a19b31c74"]},"definition":{"lines":[456,456],"five":[218,1,0,0,"9c80b0682c3f"]},"actual_direction":["vc_port_cap1","counts"],"payload_fingerprint":"6adf7ae5db74","output":null,"event_count":0,"first_stop":{"cause":"SCALAR_WITNESS_ABSENT","check":"P1","target":{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]}},"ordered":["E02","P1"],"visited":["E02","P1"],"acquired":["E02"],"unvisited":[],"function":"F0","consumer":"counts","raw_sources":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":939589634,"raw_type":"u32"}],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]}],"bits":{"EVCC":[0,2],"LPEVCC":[4,6],"ARB_SIZE":[10,11]},"events":[],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "B/C07/E04": {"key":"E04 case_C07","cell":{"lines":[482,482],"five":[2058,1,0,0,"33f72b8b882e"]},"definition":{"lines":[475,475],"five":[252,1,0,0,"ac526040f4f2"]},"actual_direction":["vc_port_cap2","port_phases"],"payload_fingerprint":"da576cf0c954","output":[true,true,true,18],"event_count":1,"first_stop":null,"ordered":["E02","P2"],"visited":["E02","P2"],"acquired":["E02","P2"],"unvisited":[],"function":"F0","consumer":"port_phases","raw_sources":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":939589634,"raw_type":"u32"},{"slot":"P2","function":"F0","relative":[8,12],"absolute":[392,396],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[392,396],"raw":301989902,"raw_type":"u32"}],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"P2","function":"F0","relative":[8,12],"absolute":[392,396],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[392,396]}],"bits":{"phase32":[1,1],"phase64":[2,2],"phase128":[3,3],"ARB_OFF":[24,31]},"events":[{"order":1,"consumer":"port_phases","function":"F0","value":[true,true,true,18]}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "B/C07/E05": {"key":"E05 case_C07","cell":{"lines":[501,501],"five":[1877,1,0,0,"05eb362e553a"]},"definition":{"lines":[494,494],"five":[184,1,0,0,"f8e75c00b549"]},"actual_direction":["vc_port_ctrl","port_load"],"payload_fingerprint":"459e21d19c79","output":true,"event_count":1,"first_stop":null,"ordered":["E02","PC"],"visited":["E02","PC"],"acquired":["E02","PC"],"unvisited":[],"function":"F0","consumer":"port_load","raw_sources":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":939589634,"raw_type":"u32"},{"slot":"PC","function":"F0","relative":[12,14],"absolute":[396,398],"width":2,"witness_window":[384,436],"visible_prefix_bytes":2,"visible_prefix_window":[396,398],"raw":1,"raw_type":"u16"}],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"PC","function":"F0","relative":[12,14],"absolute":[396,398],"width":2,"witness_window":[384,436],"visible_prefix_bytes":2,"visible_prefix_window":[396,398]}],"bits":{"LOAD":[0,0]},"events":[{"order":1,"consumer":"port_load","function":"F0","value":true}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "B/C07/E06": {"key":"E06 case_C07","cell":{"lines":[520,520],"five":[1886,1,0,0,"b71e8e465d9b"]},"definition":{"lines":[513,513],"five":[191,1,0,0,"9778ecebfaf4"]},"actual_direction":["vc_port_status","port_table"],"payload_fingerprint":"038bdfc03f17","output":false,"event_count":1,"first_stop":null,"ordered":["E02","PS"],"visited":["E02","PS"],"acquired":["E02","PS"],"unvisited":[],"function":"F0","consumer":"port_table","raw_sources":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":939589634,"raw_type":"u32"},{"slot":"PS","function":"F0","relative":[14,16],"absolute":[398,400],"width":2,"witness_window":[384,436],"visible_prefix_bytes":2,"visible_prefix_window":[398,400],"raw":0,"raw_type":"u16"}],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"PS","function":"F0","relative":[14,16],"absolute":[398,400],"width":2,"witness_window":[384,436],"visible_prefix_bytes":2,"visible_prefix_window":[398,400]}],"bits":{"TABLE":[0,0]},"events":[{"order":1,"consumer":"port_table","function":"F0","value":false}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "B/C07/E07": {"key":"E07 case_C07","cell":{"lines":[539,539],"five":[1190,1,0,0,"57918b62764c"]},"definition":{"lines":[532,532],"five":[249,1,0,0,"f01addb16216"]},"actual_direction":["counts_and_j","record"],"payload_fingerprint":"8910ec469861","output":null,"event_count":0,"first_stop":{"cause":"DEPENDENCY_ABSENT","check":"E03","root":{"cause":"SCALAR_WITNESS_ABSENT","check":"P1","target":{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]}}},"ordered":["E03","j","index_gate"],"visited":["E03"],"acquired":[],"unvisited":["j","index_gate"],"function":"F0","consumer":"record","raw_sources":[],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]}],"bits":{},"events":[],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "B/C07/E08": {"key":"E08 case_C07","cell":{"lines":[558,558],"five":[1531,1,0,0,"0c5c88665ff4"]},"definition":{"lines":[551,551],"five":[301,1,0,0,"67a76e3d76c9"]},"actual_direction":["record_cap","resource_phases"],"payload_fingerprint":"35ee43548ebf","output":null,"event_count":0,"first_stop":{"cause":"DEPENDENCY_ABSENT","check":"E07","root":{"cause":"SCALAR_WITNESS_ABSENT","check":"P1","target":{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]}}},"ordered":["E07","Aj"],"visited":["E07"],"acquired":[],"unvisited":["Aj"],"function":"F0","consumer":"resource_phases","raw_sources":[],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]},{"slot":"Aj","function":"F0","relative":[16,20],"absolute":[400,404],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[400,404]}],"bits":{"phase32":[1,1],"phase64":[2,2],"phase128":[3,3],"phase128_TB":[4,4],"phase256":[5,5],"ARB_OFF":[24,31]},"events":[],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "B/C07/E09": {"key":"E09 case_C07","cell":{"lines":[577,577],"five":[1440,1,0,0,"f11775f0519a"]},"definition":{"lines":[570,570],"five":[253,1,0,0,"cbd5e23cc21c"]},"actual_direction":["record_ctrl","resource_control"],"payload_fingerprint":"b0577e336b27","output":null,"event_count":0,"first_stop":{"cause":"DEPENDENCY_ABSENT","check":"E07","root":{"cause":"SCALAR_WITNESS_ABSENT","check":"P1","target":{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]}}},"ordered":["E07","Cj"],"visited":["E07"],"acquired":[],"unvisited":["Cj"],"function":"F0","consumer":"resource_control","raw_sources":[],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]},{"slot":"Cj","function":"F0","relative":[20,24],"absolute":[404,408],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[404,408]}],"bits":{"LOAD":[16,16],"ARB_SELECT":[17,19],"ID":[24,26],"ENABLE":[31,31]},"events":[],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "B/C07/E10": {"key":"E10 case_C07","cell":{"lines":[596,596],"five":[1358,1,0,0,"009eb27694d8"]},"definition":{"lines":[589,589],"five":[216,1,0,0,"d55c4bc70785"]},"actual_direction":["record_status","resource_status"],"payload_fingerprint":"2c0f68218a23","output":null,"event_count":0,"first_stop":{"cause":"DEPENDENCY_ABSENT","check":"E07","root":{"cause":"SCALAR_WITNESS_ABSENT","check":"P1","target":{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]}}},"ordered":["E07","Sj"],"visited":["E07"],"acquired":[],"unvisited":["Sj"],"function":"F0","consumer":"resource_status","raw_sources":[],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]},{"slot":"Sj","function":"F0","relative":[26,28],"absolute":[410,412],"width":2,"witness_window":[384,436],"visible_prefix_bytes":2,"visible_prefix_window":[410,412]}],"bits":{"TABLE":[0,0],"NEGO":[1,1]},"events":[],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "B/C07/E11": {"key":"E11 case_C07","cell":{"lines":[615,615],"five":[2542,1,0,0,"583d0acea34f"]},"definition":{"lines":[608,608],"five":[240,1,0,0,"c1925fb9276c"]},"actual_direction":["port_and_resource_offsets","offset_codes"],"payload_fingerprint":"e3de6e00ef9c","output":null,"event_count":0,"first_stop":{"cause":"DEPENDENCY_ABSENT","check":"E08","root":{"cause":"SCALAR_WITNESS_ABSENT","check":"P1","target":{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]}}},"ordered":["E04","E08"],"visited":["E04","E08"],"acquired":["E04"],"unvisited":[],"function":"F0","consumer":"offset_codes","raw_sources":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":939589634,"raw_type":"u32"},{"slot":"P2","function":"F0","relative":[8,12],"absolute":[392,396],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[392,396],"raw":301989902,"raw_type":"u32"}],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"P2","function":"F0","relative":[8,12],"absolute":[392,396],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[392,396]},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]},{"slot":"Aj","function":"F0","relative":[16,20],"absolute":[400,404],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[400,404]}],"bits":{"port_code":["P2",24,31],"resource_code":["Aj",24,31]},"events":[],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "B/C07/E12": {"key":"E12 case_C07","cell":{"lines":[634,634],"five":[1647,1,0,0,"6340f77aeb0b"]},"definition":{"lines":[627,627],"five":[271,1,0,0,"50949456bb6d"]},"actual_direction":["record_and_id","identity_state"],"payload_fingerprint":"02058e778deb","output":null,"event_count":0,"first_stop":{"cause":"DEPENDENCY_ABSENT","check":"E07","root":{"cause":"SCALAR_WITNESS_ABSENT","check":"P1","target":{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]}}},"ordered":["E07","E09","E10"],"visited":["E07"],"acquired":[],"unvisited":["E09","E10"],"function":"F0","consumer":"identity_state","raw_sources":[],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]},{"slot":"Cj","function":"F0","relative":[20,24],"absolute":[404,408],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[404,408]},{"slot":"Sj","function":"F0","relative":[26,28],"absolute":[410,412],"width":2,"witness_window":[384,436],"visible_prefix_bytes":2,"visible_prefix_window":[410,412]}],"bits":{"id":["Cj",24,26],"ENABLE":["Cj",31,31],"NEGO":["Sj",1,1]},"events":[],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "B/C07/E13": {"key":"E13 case_C07","cell":{"lines":[653,653],"five":[2631,1,0,0,"822018ba45bd"]},"definition":{"lines":[646,646],"five":[293,1,0,0,"e55ca2f06220"]},"actual_direction":["port_and_resource_phases","shared_phases"],"payload_fingerprint":"6e9c71629278","output":null,"event_count":0,"first_stop":{"cause":"DEPENDENCY_ABSENT","check":"E08","root":{"cause":"SCALAR_WITNESS_ABSENT","check":"P1","target":{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]}}},"ordered":["E04","E08"],"visited":["E04","E08"],"acquired":["E04"],"unvisited":[],"function":"F0","consumer":"shared_phases","raw_sources":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":939589634,"raw_type":"u32"},{"slot":"P2","function":"F0","relative":[8,12],"absolute":[392,396],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[392,396],"raw":301989902,"raw_type":"u32"}],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"P2","function":"F0","relative":[8,12],"absolute":[392,396],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[392,396]},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]},{"slot":"Aj","function":"F0","relative":[16,20],"absolute":[400,404],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[400,404]}],"bits":{"phase32":["P2","Aj",1,1],"phase64":["P2","Aj",2,2],"phase128":["P2","Aj",3,3]},"events":[],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "B/C07/E14": {"key":"E14 case_C07","cell":{"lines":[672,672],"five":[3728,1,0,0,"1cd920b41a79"]},"definition":{"lines":[665,665],"five":[302,1,0,0,"139a32313938"]},"actual_direction":["port_and_resource_tables","table_flags"],"payload_fingerprint":"0c35157ae121","output":null,"event_count":0,"first_stop":{"cause":"DEPENDENCY_ABSENT","check":"E09","root":{"cause":"SCALAR_WITNESS_ABSENT","check":"P1","target":{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]}}},"ordered":["E05","E06","E09","E10"],"visited":["E05","E06","E09"],"acquired":["E05","E06"],"unvisited":["E10"],"function":"F0","consumer":"table_flags","raw_sources":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":939589634,"raw_type":"u32"},{"slot":"PC","function":"F0","relative":[12,14],"absolute":[396,398],"width":2,"witness_window":[384,436],"visible_prefix_bytes":2,"visible_prefix_window":[396,398],"raw":1,"raw_type":"u16"},{"slot":"PS","function":"F0","relative":[14,16],"absolute":[398,400],"width":2,"witness_window":[384,436],"visible_prefix_bytes":2,"visible_prefix_window":[398,400],"raw":0,"raw_type":"u16"}],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"PC","function":"F0","relative":[12,14],"absolute":[396,398],"width":2,"witness_window":[384,436],"visible_prefix_bytes":2,"visible_prefix_window":[396,398]},{"slot":"PS","function":"F0","relative":[14,16],"absolute":[398,400],"width":2,"witness_window":[384,436],"visible_prefix_bytes":2,"visible_prefix_window":[398,400]},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]},{"slot":"Cj","function":"F0","relative":[20,24],"absolute":[404,408],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[404,408]},{"slot":"Sj","function":"F0","relative":[26,28],"absolute":[410,412],"width":2,"witness_window":[384,436],"visible_prefix_bytes":2,"visible_prefix_window":[410,412]}],"bits":{"port_LOAD":["PC",0,0],"port_TABLE":["PS",0,0],"resource_LOAD":["Cj",16,16],"resource_TABLE":["Sj",0,0]},"events":[],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "B/C10/E01": {"key":"E01 case_C10","cell":{"lines":[428,428],"five":[1267,1,0,0,"d22be00e0f3b"]},"definition":{"lines":[418,418],"five":[174,1,0,0,"b769d454adcb"]},"actual_direction":["H","header"],"payload_fingerprint":"a25975169db5","output":[2,1,896],"event_count":1,"first_stop":null,"ordered":["H"],"visited":["H"],"acquired":["H"],"unvisited":[],"function":"F0","consumer":"header","raw_sources":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":939589634,"raw_type":"u32"}],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]}],"bits":{"id":[0,15],"version":[16,19],"next_including_cleared_low_bits":[20,31]},"events":[{"order":1,"consumer":"header","function":"F0","value":[2,1,896]}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "B/C10/E02": {"key":"E02 case_C10","cell":{"lines":[447,447],"five":[1275,1,0,0,"2324ed022ec1"]},"definition":{"lines":[437,437],"five":[191,1,0,0,"977fd0e9b0ff"]},"actual_direction":["header","vc"],"payload_fingerprint":"0e18a173f423","output":["F0",384,2],"event_count":1,"first_stop":null,"ordered":["E01","id_gate"],"visited":["E01","id_gate"],"acquired":["E01","id_gate"],"unvisited":[],"function":"F0","consumer":"vc","raw_sources":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":939589634,"raw_type":"u32"}],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]}],"bits":{},"events":[{"order":1,"consumer":"vc","function":"F0","value":["F0",384,2]}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "B/C10/E03": {"key":"E03 case_C10","cell":{"lines":[466,466],"five":[1955,1,0,0,"0662a508a069"]},"definition":{"lines":[456,456],"five":[218,1,0,0,"9c80b0682c3f"]},"actual_direction":["vc_port_cap1","counts"],"payload_fingerprint":"ad7583889eda","output":[2,1,2],"event_count":1,"first_stop":null,"ordered":["E02","P1"],"visited":["E02","P1"],"acquired":["E02","P1"],"unvisited":[],"function":"F0","consumer":"counts","raw_sources":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":939589634,"raw_type":"u32"},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[388,392],"raw":2066,"raw_type":"u32"}],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]}],"bits":{"EVCC":[0,2],"LPEVCC":[4,6],"ARB_SIZE":[10,11]},"events":[{"order":1,"consumer":"counts","function":"F0","value":[2,1,2]}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "B/C10/E04": {"key":"E04 case_C10","cell":{"lines":[485,485],"five":[2058,1,0,0,"3defa8fb44ce"]},"definition":{"lines":[475,475],"five":[252,1,0,0,"ac526040f4f2"]},"actual_direction":["vc_port_cap2","port_phases"],"payload_fingerprint":"84146050cf0f","output":[true,true,true,18],"event_count":1,"first_stop":null,"ordered":["E02","P2"],"visited":["E02","P2"],"acquired":["E02","P2"],"unvisited":[],"function":"F0","consumer":"port_phases","raw_sources":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":939589634,"raw_type":"u32"},{"slot":"P2","function":"F0","relative":[8,12],"absolute":[392,396],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[392,396],"raw":301989902,"raw_type":"u32"}],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"P2","function":"F0","relative":[8,12],"absolute":[392,396],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[392,396]}],"bits":{"phase32":[1,1],"phase64":[2,2],"phase128":[3,3],"ARB_OFF":[24,31]},"events":[{"order":1,"consumer":"port_phases","function":"F0","value":[true,true,true,18]}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "B/C10/E05": {"key":"E05 case_C10","cell":{"lines":[504,504],"five":[1877,1,0,0,"fb5a508c02a3"]},"definition":{"lines":[494,494],"five":[184,1,0,0,"f8e75c00b549"]},"actual_direction":["vc_port_ctrl","port_load"],"payload_fingerprint":"cea90faa190a","output":true,"event_count":1,"first_stop":null,"ordered":["E02","PC"],"visited":["E02","PC"],"acquired":["E02","PC"],"unvisited":[],"function":"F0","consumer":"port_load","raw_sources":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":939589634,"raw_type":"u32"},{"slot":"PC","function":"F0","relative":[12,14],"absolute":[396,398],"width":2,"witness_window":[384,416],"visible_prefix_bytes":2,"visible_prefix_window":[396,398],"raw":1,"raw_type":"u16"}],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"PC","function":"F0","relative":[12,14],"absolute":[396,398],"width":2,"witness_window":[384,416],"visible_prefix_bytes":2,"visible_prefix_window":[396,398]}],"bits":{"LOAD":[0,0]},"events":[{"order":1,"consumer":"port_load","function":"F0","value":true}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "B/C10/E06": {"key":"E06 case_C10","cell":{"lines":[523,523],"five":[1886,1,0,0,"4315fc80bf5f"]},"definition":{"lines":[513,513],"five":[191,1,0,0,"9778ecebfaf4"]},"actual_direction":["vc_port_status","port_table"],"payload_fingerprint":"1cf9579d6742","output":false,"event_count":1,"first_stop":null,"ordered":["E02","PS"],"visited":["E02","PS"],"acquired":["E02","PS"],"unvisited":[],"function":"F0","consumer":"port_table","raw_sources":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":939589634,"raw_type":"u32"},{"slot":"PS","function":"F0","relative":[14,16],"absolute":[398,400],"width":2,"witness_window":[384,416],"visible_prefix_bytes":2,"visible_prefix_window":[398,400],"raw":0,"raw_type":"u16"}],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"PS","function":"F0","relative":[14,16],"absolute":[398,400],"width":2,"witness_window":[384,416],"visible_prefix_bytes":2,"visible_prefix_window":[398,400]}],"bits":{"TABLE":[0,0]},"events":[{"order":1,"consumer":"port_table","function":"F0","value":false}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "B/C10/E07": {"key":"E07 case_C10","cell":{"lines":[542,542],"five":[2012,1,0,0,"de300bfa34aa"]},"definition":{"lines":[532,532],"five":[249,1,0,0,"f01addb16216"]},"actual_direction":["counts_and_j","record"],"payload_fingerprint":"45033351af8f","output":[1,412,416,422],"event_count":1,"first_stop":null,"ordered":["E03","j","index_gate"],"visited":["E03","j","index_gate"],"acquired":["E03","j","index_gate"],"unvisited":[],"function":"F0","consumer":"record","raw_sources":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":939589634,"raw_type":"u32"},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[388,392],"raw":2066,"raw_type":"u32"}],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]}],"bits":{},"events":[{"order":1,"consumer":"record","function":"F0","value":[1,412,416,422]}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "B/C10/E08": {"key":"E08 case_C10","cell":{"lines":[561,561],"five":[2802,1,0,0,"2575642cefec"]},"definition":{"lines":[551,551],"five":[301,1,0,0,"67a76e3d76c9"]},"actual_direction":["record_cap","resource_phases"],"payload_fingerprint":"516e54a87cf0","output":[false,true,true,true,false,18],"event_count":1,"first_stop":null,"ordered":["E07","Aj"],"visited":["E07","Aj"],"acquired":["E07","Aj"],"unvisited":[],"function":"F0","consumer":"resource_phases","raw_sources":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":939589634,"raw_type":"u32"},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[388,392],"raw":2066,"raw_type":"u32"},{"slot":"Aj","function":"F0","relative":[28,32],"absolute":[412,416],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[412,416],"raw":301989916,"raw_type":"u32"}],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]},{"slot":"Aj","function":"F0","relative":[28,32],"absolute":[412,416],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[412,416]}],"bits":{"phase32":[1,1],"phase64":[2,2],"phase128":[3,3],"phase128_TB":[4,4],"phase256":[5,5],"ARB_OFF":[24,31]},"events":[{"order":1,"consumer":"resource_phases","function":"F0","value":[false,true,true,true,false,18]}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "B/C10/E09": {"key":"E09 case_C10","cell":{"lines":[580,580],"five":[2306,1,0,0,"e1ef82b235c0"]},"definition":{"lines":[570,570],"five":[253,1,0,0,"cbd5e23cc21c"]},"actual_direction":["record_ctrl","resource_control"],"payload_fingerprint":"1a105f1bf09f","output":null,"event_count":0,"first_stop":{"cause":"WINDOW_INCOMPLETE","check":"Cj","target":{"slot":"Cj","function":"F0","relative":[32,36],"absolute":[416,420],"width":4,"witness_window":[384,416],"visible_prefix_bytes":0,"visible_prefix_window":null}},"ordered":["E07","Cj"],"visited":["E07","Cj"],"acquired":["E07"],"unvisited":[],"function":"F0","consumer":"resource_control","raw_sources":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":939589634,"raw_type":"u32"},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[388,392],"raw":2066,"raw_type":"u32"}],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]},{"slot":"Cj","function":"F0","relative":[32,36],"absolute":[416,420],"width":4,"witness_window":[384,416],"visible_prefix_bytes":0,"visible_prefix_window":null}],"bits":{"LOAD":[16,16],"ARB_SELECT":[17,19],"ID":[24,26],"ENABLE":[31,31]},"events":[],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "B/C10/E10": {"key":"E10 case_C10","cell":{"lines":[599,599],"five":[2224,1,0,0,"67ad370930a2"]},"definition":{"lines":[589,589],"five":[216,1,0,0,"d55c4bc70785"]},"actual_direction":["record_status","resource_status"],"payload_fingerprint":"1cbcf9853fd9","output":null,"event_count":0,"first_stop":{"cause":"WINDOW_INCOMPLETE","check":"Sj","target":{"slot":"Sj","function":"F0","relative":[38,40],"absolute":[422,424],"width":2,"witness_window":[384,416],"visible_prefix_bytes":0,"visible_prefix_window":null}},"ordered":["E07","Sj"],"visited":["E07","Sj"],"acquired":["E07"],"unvisited":[],"function":"F0","consumer":"resource_status","raw_sources":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":939589634,"raw_type":"u32"},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[388,392],"raw":2066,"raw_type":"u32"}],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]},{"slot":"Sj","function":"F0","relative":[38,40],"absolute":[422,424],"width":2,"witness_window":[384,416],"visible_prefix_bytes":0,"visible_prefix_window":null}],"bits":{"TABLE":[0,0],"NEGO":[1,1]},"events":[],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "B/C10/E11": {"key":"E11 case_C10","cell":{"lines":[618,618],"five":[3504,1,0,0,"ea818b543279"]},"definition":{"lines":[608,608],"five":[240,1,0,0,"c1925fb9276c"]},"actual_direction":["port_and_resource_offsets","offset_codes"],"payload_fingerprint":"2f961a39de82","output":[18,18],"event_count":1,"first_stop":null,"ordered":["E04","E08"],"visited":["E04","E08"],"acquired":["E04","E08"],"unvisited":[],"function":"F0","consumer":"offset_codes","raw_sources":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":939589634,"raw_type":"u32"},{"slot":"P2","function":"F0","relative":[8,12],"absolute":[392,396],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[392,396],"raw":301989902,"raw_type":"u32"},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[388,392],"raw":2066,"raw_type":"u32"},{"slot":"Aj","function":"F0","relative":[28,32],"absolute":[412,416],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[412,416],"raw":301989916,"raw_type":"u32"}],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"P2","function":"F0","relative":[8,12],"absolute":[392,396],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[392,396]},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]},{"slot":"Aj","function":"F0","relative":[28,32],"absolute":[412,416],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[412,416]}],"bits":{"port_code":["P2",24,31],"resource_code":["Aj",24,31]},"events":[{"order":1,"consumer":"offset_codes","function":"F0","value":[18,18]}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "B/C10/E12": {"key":"E12 case_C10","cell":{"lines":[637,637],"five":[2568,1,0,0,"b10981d0cddb"]},"definition":{"lines":[627,627],"five":[271,1,0,0,"50949456bb6d"]},"actual_direction":["record_and_id","identity_state"],"payload_fingerprint":"534222f73cc6","output":null,"event_count":0,"first_stop":{"cause":"DEPENDENCY_ABSENT","check":"E09","root":{"cause":"WINDOW_INCOMPLETE","check":"Cj","target":{"slot":"Cj","function":"F0","relative":[32,36],"absolute":[416,420],"width":4,"witness_window":[384,416],"visible_prefix_bytes":0,"visible_prefix_window":null}}},"ordered":["E07","E09","E10"],"visited":["E07","E09"],"acquired":["E07"],"unvisited":["E10"],"function":"F0","consumer":"identity_state","raw_sources":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":939589634,"raw_type":"u32"},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[388,392],"raw":2066,"raw_type":"u32"}],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]},{"slot":"Cj","function":"F0","relative":[32,36],"absolute":[416,420],"width":4,"witness_window":[384,416],"visible_prefix_bytes":0,"visible_prefix_window":null},{"slot":"Sj","function":"F0","relative":[38,40],"absolute":[422,424],"width":2,"witness_window":[384,416],"visible_prefix_bytes":0,"visible_prefix_window":null}],"bits":{"id":["Cj",24,26],"ENABLE":["Cj",31,31],"NEGO":["Sj",1,1]},"events":[],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "B/C10/E13": {"key":"E13 case_C10","cell":{"lines":[656,656],"five":[3614,1,0,0,"a309d15a6b24"]},"definition":{"lines":[646,646],"five":[293,1,0,0,"e55ca2f06220"]},"actual_direction":["port_and_resource_phases","shared_phases"],"payload_fingerprint":"18a9862135ea","output":[false,true,true],"event_count":1,"first_stop":null,"ordered":["E04","E08"],"visited":["E04","E08"],"acquired":["E04","E08"],"unvisited":[],"function":"F0","consumer":"shared_phases","raw_sources":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":939589634,"raw_type":"u32"},{"slot":"P2","function":"F0","relative":[8,12],"absolute":[392,396],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[392,396],"raw":301989902,"raw_type":"u32"},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[388,392],"raw":2066,"raw_type":"u32"},{"slot":"Aj","function":"F0","relative":[28,32],"absolute":[412,416],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[412,416],"raw":301989916,"raw_type":"u32"}],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"P2","function":"F0","relative":[8,12],"absolute":[392,396],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[392,396]},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]},{"slot":"Aj","function":"F0","relative":[28,32],"absolute":[412,416],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[412,416]}],"bits":{"phase32":["P2","Aj",1,1],"phase64":["P2","Aj",2,2],"phase128":["P2","Aj",3,3]},"events":[{"order":1,"consumer":"shared_phases","function":"F0","value":[false,true,true]}],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
  "B/C10/E14": {"key":"E14 case_C10","cell":{"lines":[675,675],"five":[3711,1,0,0,"b63089091ecc"]},"definition":{"lines":[665,665],"five":[302,1,0,0,"139a32313938"]},"actual_direction":["port_and_resource_tables","table_flags"],"payload_fingerprint":"d8821fcb1d49","output":null,"event_count":0,"first_stop":{"cause":"DEPENDENCY_ABSENT","check":"E09","root":{"cause":"WINDOW_INCOMPLETE","check":"Cj","target":{"slot":"Cj","function":"F0","relative":[32,36],"absolute":[416,420],"width":4,"witness_window":[384,416],"visible_prefix_bytes":0,"visible_prefix_window":null}}},"ordered":["E05","E06","E09","E10"],"visited":["E05","E06","E09"],"acquired":["E05","E06"],"unvisited":["E10"],"function":"F0","consumer":"table_flags","raw_sources":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[384,388],"raw":939589634,"raw_type":"u32"},{"slot":"PC","function":"F0","relative":[12,14],"absolute":[396,398],"width":2,"witness_window":[384,416],"visible_prefix_bytes":2,"visible_prefix_window":[396,398],"raw":1,"raw_type":"u16"},{"slot":"PS","function":"F0","relative":[14,16],"absolute":[398,400],"width":2,"witness_window":[384,416],"visible_prefix_bytes":2,"visible_prefix_window":[398,400],"raw":0,"raw_type":"u16"}],"expected_input_windows":[{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]},{"slot":"PC","function":"F0","relative":[12,14],"absolute":[396,398],"width":2,"witness_window":[384,416],"visible_prefix_bytes":2,"visible_prefix_window":[396,398]},{"slot":"PS","function":"F0","relative":[14,16],"absolute":[398,400],"width":2,"witness_window":[384,416],"visible_prefix_bytes":2,"visible_prefix_window":[398,400]},{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,416],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]},{"slot":"Cj","function":"F0","relative":[32,36],"absolute":[416,420],"width":4,"witness_window":[384,416],"visible_prefix_bytes":0,"visible_prefix_window":null},{"slot":"Sj","function":"F0","relative":[38,40],"absolute":[422,424],"width":2,"witness_window":[384,416],"visible_prefix_bytes":0,"visible_prefix_window":null}],"bits":{"port_LOAD":["PC",0,0],"port_TABLE":["PS",0,0],"resource_LOAD":["Cj",16,16],"resource_TABLE":["Sj",0,0]},"events":[],"displayed":["function","consumer","ordered","visited","acquired 检查名","unvisited","expected_input_windows","raw_sources","bits","first_stop","output","events"],"located":["edge","case","direction","cell_window","def_window","evidence_windows","output_fields","capability_base"],"omitted":["acquired 内每个前提的独立有型值和其完整来源数组，按两图原格复开"]}
```

