---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-PCIE-VIRTUAL-CHANNEL-RESOURCES-248
batch: 248
record_type: pcie_virtual_channel_resources_analysis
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
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-directory-time-fields-247/kernel-fat-directory-time-fields.md
- deferred-findings.yaml
- facts-and-boundaries.yaml
- kernel-pcie-virtual-channel-resources-paths.dot
- mykernel/drivers/pci/pci.h
- mykernel/fs/fat/inode.c
- mykernel/fs/fat/myos_fat32.c
- mykernel/fs/fat/myos_fat32_namei.c
- mykernel/fs/fat/namei_vfat.c
- mykernel/include/linux/fs/fat32.h
- mykernel/include/uapi/asm-generic/pci_regs.h
- mykernel/include/uapi/linux/msdos_fs.h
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
signed_at: '2026-12-27T23:51:03.767671+08:00'
P13:
  native:
    ordinal: 746
    physical: 747
    utc: '2026-12-27T15:50:55.994Z'
    sha256_short12: 434f75083dca
  last:
  - 60109
  - 59853
  - 0
  - 194
  - 103
  - 60303
  total:
  - 27864013
  - 27348885
  - 0
  - 73952
  - 12822
  - 27937965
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
P6_count: 0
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
source_views:
  time:
    version: a039d9803ade
    search_scope: 该提交跟踪的 mykernel 文本
    symbol_results:
      PCI_EXT_CAP_ID:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 704
        raw_kind: macro_definition
        uses:
        - E01
        source:
          lines:
          - 704
          - 704
          five:
          - 55
          - 1
          - 0
          - 3
          - efa5b88867b2
      PCI_EXT_CAP_VER:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 705
        raw_kind: macro_definition
        uses:
        - E01
        source:
          lines:
          - 705
          - 705
          five:
          - 57
          - 1
          - 0
          - 3
          - 8cda69b75d62
      PCI_EXT_CAP_NEXT:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 706
        raw_kind: macro_definition
        uses:
        - E01
        source:
          lines:
          - 706
          - 706
          five:
          - 59
          - 1
          - 0
          - 2
          - 68b5e0b14bcd
      PCI_EXT_CAP_ID_VC:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 709
        raw_kind: macro_definition
        uses:
        - E02
        source:
          lines:
          - 709
          - 709
          five:
          - 65
          - 1
          - 0
          - 3
          - a9ed2cee54e1
      PCI_EXT_CAP_ID_MFVC:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 715
        raw_kind: macro_definition
        uses:
        - E02
        source:
          lines:
          - 715
          - 715
          five:
          - 69
          - 1
          - 0
          - 3
          - d75be6ff8803
      PCI_EXT_CAP_ID_VC9:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 716
        raw_kind: macro_definition
        uses:
        - E02
        source:
          lines:
          - 716
          - 716
          five:
          - 51
          - 1
          - 0
          - 3
          - b860676665d1
      PCI_VC_PORT_CAP1:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 804
        raw_kind: macro_definition
        uses:
        - E03
        source:
          lines:
          - 804
          - 804
          five:
          - 31
          - 1
          - 0
          - 2
          - 8770cada9888
      PCI_VC_CAP1_EVCC:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 805
        raw_kind: macro_definition
        uses:
        - E03
        - E07
        source:
          lines:
          - 805
          - 805
          five:
          - 62
          - 1
          - 0
          - 3
          - 3cbddc7619a6
      PCI_VC_CAP1_LPEVCC:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 806
        raw_kind: macro_definition
        uses:
        - E03
        source:
          lines:
          - 806
          - 806
          five:
          - 73
          - 1
          - 0
          - 3
          - 007625bd9b0a
      PCI_VC_CAP1_ARB_SIZE:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 807
        raw_kind: macro_definition
        uses:
        - E03
        source:
          lines:
          - 807
          - 807
          five:
          - 42
          - 1
          - 0
          - 2
          - 20977f5cf886
      PCI_VC_PORT_CAP2:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 808
        raw_kind: macro_definition
        uses:
        - E04
        source:
          lines:
          - 808
          - 808
          five:
          - 31
          - 1
          - 0
          - 2
          - 4426c0088406
      PCI_VC_CAP2_32_PHASE:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 809
        raw_kind: macro_definition
        uses:
        - E04
        - E13
        source:
          lines:
          - 809
          - 809
          five:
          - 43
          - 1
          - 0
          - 3
          - ece6339b7806
      PCI_VC_CAP2_64_PHASE:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 810
        raw_kind: macro_definition
        uses:
        - E04
        - E13
        source:
          lines:
          - 810
          - 810
          five:
          - 43
          - 1
          - 0
          - 3
          - 4955c99fb99c
      PCI_VC_CAP2_128_PHASE:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 811
        raw_kind: macro_definition
        uses:
        - E04
        - E13
        source:
          lines:
          - 811
          - 811
          five:
          - 44
          - 1
          - 0
          - 3
          - 516dfd2e9b3c
      PCI_VC_CAP2_ARB_OFF:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 812
        raw_kind: macro_definition
        uses:
        - E04
        - E11
        source:
          lines:
          - 812
          - 812
          five:
          - 42
          - 1
          - 0
          - 3
          - 94d5d266dda5
      PCI_VC_PORT_CTRL:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 813
        raw_kind: macro_definition
        uses:
        - E05
        source:
          lines:
          - 813
          - 813
          five:
          - 31
          - 1
          - 0
          - 2
          - cac386ccba73
      PCI_VC_PORT_CTRL_LOAD_TABLE:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 814
        raw_kind: macro_definition
        uses:
        - E05
        - E14
        source:
          lines:
          - 814
          - 814
          five:
          - 49
          - 1
          - 0
          - 2
          - 0be9fdccf81e
      PCI_VC_PORT_STATUS:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 815
        raw_kind: macro_definition
        uses:
        - E06
        source:
          lines:
          - 815
          - 815
          five:
          - 33
          - 1
          - 0
          - 2
          - 243ab4ab038f
      PCI_VC_PORT_STATUS_TABLE:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 816
        raw_kind: macro_definition
        uses:
        - E06
        - E14
        source:
          lines:
          - 816
          - 816
          five:
          - 46
          - 1
          - 0
          - 2
          - c15691b45498
      PCI_VC_RES_CAP:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 817
        raw_kind: macro_definition
        uses:
        - E07
        - E08
        source:
          lines:
          - 817
          - 817
          five:
          - 30
          - 1
          - 0
          - 3
          - eb3ff058c1f8
      PCI_VC_RES_CAP_32_PHASE:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 818
        raw_kind: macro_definition
        uses:
        - E08
        - E13
        source:
          lines:
          - 818
          - 818
          five:
          - 45
          - 1
          - 0
          - 2
          - 288ba3d3860a
      PCI_VC_RES_CAP_64_PHASE:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 819
        raw_kind: macro_definition
        uses:
        - E08
        - E13
        source:
          lines:
          - 819
          - 819
          five:
          - 45
          - 1
          - 0
          - 2
          - b42d748f22bd
      PCI_VC_RES_CAP_128_PHASE:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 820
        raw_kind: macro_definition
        uses:
        - E08
        - E13
        source:
          lines:
          - 820
          - 820
          five:
          - 46
          - 1
          - 0
          - 2
          - 7d604aa7f1e9
      PCI_VC_RES_CAP_128_PHASE_TB:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 821
        raw_kind: macro_definition
        uses:
        - E08
        - E13
        source:
          lines:
          - 821
          - 821
          five:
          - 49
          - 1
          - 0
          - 2
          - 2e45a00fa16e
      PCI_VC_RES_CAP_256_PHASE:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 822
        raw_kind: macro_definition
        uses:
        - E08
        - E13
        source:
          lines:
          - 822
          - 822
          five:
          - 46
          - 1
          - 0
          - 2
          - 5f708ee7ae23
      PCI_VC_RES_CAP_ARB_OFF:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 823
        raw_kind: macro_definition
        uses:
        - E08
        - E11
        source:
          lines:
          - 823
          - 823
          five:
          - 45
          - 1
          - 0
          - 3
          - c0fd57074dc6
      PCI_VC_RES_CTRL:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 824
        raw_kind: macro_definition
        uses:
        - E07
        - E09
        - E12
        source:
          lines:
          - 824
          - 824
          five:
          - 31
          - 1
          - 0
          - 3
          - 08b40bab9de9
      PCI_VC_RES_CTRL_LOAD_TABLE:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 825
        raw_kind: macro_definition
        uses:
        - E09
        - E14
        source:
          lines:
          - 825
          - 825
          five:
          - 48
          - 1
          - 0
          - 2
          - 5cd9324d61ad
      PCI_VC_RES_CTRL_ARB_SELECT:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 826
        raw_kind: macro_definition
        uses:
        - E09
        source:
          lines:
          - 826
          - 826
          five:
          - 48
          - 1
          - 0
          - 2
          - 21ffe33a3d57
      PCI_VC_RES_CTRL_ID:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 827
        raw_kind: macro_definition
        uses:
        - E09
        - E12
        source:
          lines:
          - 827
          - 827
          five:
          - 41
          - 1
          - 0
          - 3
          - 4fdad6056f73
      PCI_VC_RES_CTRL_ENABLE:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 828
        raw_kind: macro_definition
        uses:
        - E09
        - E12
        source:
          lines:
          - 828
          - 828
          five:
          - 45
          - 1
          - 0
          - 3
          - f77f3aa739d6
      PCI_VC_RES_STATUS:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 829
        raw_kind: macro_definition
        uses:
        - E07
        - E10
        - E12
        source:
          lines:
          - 829
          - 829
          five:
          - 32
          - 1
          - 0
          - 2
          - e87e6aa31f9b
      PCI_VC_RES_STATUS_TABLE:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 830
        raw_kind: macro_definition
        uses:
        - E10
        - E12
        - E14
        source:
          lines:
          - 830
          - 830
          five:
          - 45
          - 1
          - 0
          - 2
          - ba024b1e8664
      PCI_VC_RES_STATUS_NEGO:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 831
        raw_kind: macro_definition
        uses:
        - E10
        - E12
        source:
          lines:
          - 831
          - 831
          five:
          - 45
          - 1
          - 0
          - 3
          - 56ec4e780332
      PCI_CAP_VC_BASE_SIZEOF:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 832
        raw_kind: macro_definition
        uses:
        - E07
        source:
          lines:
          - 832
          - 832
          five:
          - 38
          - 1
          - 0
          - 3
          - 5f9bf6aca0d9
      PCI_CAP_VC_PER_VC_SIZEOF:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 833
        raw_kind: macro_definition
        uses:
        - E07
        source:
          lines:
          - 833
          - 833
          five:
          - 39
          - 1
          - 0
          - 2
          - 6c2868ffb082
      pci_save_vc_state:
      - path: mykernel/drivers/pci/pci.h
        line: 133
        raw_kind: line_comment
        uses:
        - O01
        source:
          lines:
          - 133
          - 133
          five:
          - 43
          - 1
          - 0
          - 1
          - 1c8c6b481c89
      pci_restore_vc_state:
      - path: mykernel/drivers/pci/pci.h
        line: 134
        raw_kind: line_comment
        uses:
        - O01
        source:
          lines:
          - 134
          - 134
          five:
          - 47
          - 1
          - 0
          - 1
          - 0dc123691cb9
      pci_allocate_vc_save_buffers:
      - path: mykernel/drivers/pci/pci.h
        line: 135
        raw_kind: line_comment
        uses:
        - O01
        source:
          lines:
          - 135
          - 135
          five:
          - 55
          - 1
          - 0
          - 1
          - da0a6f469b77
    paths:
      mykernel/include/uapi/asm-generic/pci_regs.h:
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
      mykernel/drivers/pci/pci.h:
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
    word_hits: 39
  direct_master:
    version: 265f8a5a04cd
    search_scope: 该提交跟踪的 mykernel 文本
    symbol_results:
      PCI_EXT_CAP_ID:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 704
        raw_kind: macro_definition
        uses:
        - E01
        source:
          lines:
          - 704
          - 704
          five:
          - 55
          - 1
          - 0
          - 3
          - efa5b88867b2
      PCI_EXT_CAP_VER:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 705
        raw_kind: macro_definition
        uses:
        - E01
        source:
          lines:
          - 705
          - 705
          five:
          - 57
          - 1
          - 0
          - 3
          - 8cda69b75d62
      PCI_EXT_CAP_NEXT:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 706
        raw_kind: macro_definition
        uses:
        - E01
        source:
          lines:
          - 706
          - 706
          five:
          - 59
          - 1
          - 0
          - 2
          - 68b5e0b14bcd
      PCI_EXT_CAP_ID_VC:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 709
        raw_kind: macro_definition
        uses:
        - E02
        source:
          lines:
          - 709
          - 709
          five:
          - 65
          - 1
          - 0
          - 3
          - a9ed2cee54e1
      PCI_EXT_CAP_ID_MFVC:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 715
        raw_kind: macro_definition
        uses:
        - E02
        source:
          lines:
          - 715
          - 715
          five:
          - 69
          - 1
          - 0
          - 3
          - d75be6ff8803
      PCI_EXT_CAP_ID_VC9:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 716
        raw_kind: macro_definition
        uses:
        - E02
        source:
          lines:
          - 716
          - 716
          five:
          - 51
          - 1
          - 0
          - 3
          - b860676665d1
      PCI_VC_PORT_CAP1:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 804
        raw_kind: macro_definition
        uses:
        - E03
        source:
          lines:
          - 804
          - 804
          five:
          - 31
          - 1
          - 0
          - 2
          - 8770cada9888
      PCI_VC_CAP1_EVCC:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 805
        raw_kind: macro_definition
        uses:
        - E03
        - E07
        source:
          lines:
          - 805
          - 805
          five:
          - 62
          - 1
          - 0
          - 3
          - 3cbddc7619a6
      PCI_VC_CAP1_LPEVCC:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 806
        raw_kind: macro_definition
        uses:
        - E03
        source:
          lines:
          - 806
          - 806
          five:
          - 73
          - 1
          - 0
          - 3
          - 007625bd9b0a
      PCI_VC_CAP1_ARB_SIZE:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 807
        raw_kind: macro_definition
        uses:
        - E03
        source:
          lines:
          - 807
          - 807
          five:
          - 42
          - 1
          - 0
          - 2
          - 20977f5cf886
      PCI_VC_PORT_CAP2:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 808
        raw_kind: macro_definition
        uses:
        - E04
        source:
          lines:
          - 808
          - 808
          five:
          - 31
          - 1
          - 0
          - 2
          - 4426c0088406
      PCI_VC_CAP2_32_PHASE:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 809
        raw_kind: macro_definition
        uses:
        - E04
        - E13
        source:
          lines:
          - 809
          - 809
          five:
          - 43
          - 1
          - 0
          - 3
          - ece6339b7806
      PCI_VC_CAP2_64_PHASE:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 810
        raw_kind: macro_definition
        uses:
        - E04
        - E13
        source:
          lines:
          - 810
          - 810
          five:
          - 43
          - 1
          - 0
          - 3
          - 4955c99fb99c
      PCI_VC_CAP2_128_PHASE:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 811
        raw_kind: macro_definition
        uses:
        - E04
        - E13
        source:
          lines:
          - 811
          - 811
          five:
          - 44
          - 1
          - 0
          - 3
          - 516dfd2e9b3c
      PCI_VC_CAP2_ARB_OFF:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 812
        raw_kind: macro_definition
        uses:
        - E04
        - E11
        source:
          lines:
          - 812
          - 812
          five:
          - 42
          - 1
          - 0
          - 3
          - 94d5d266dda5
      PCI_VC_PORT_CTRL:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 813
        raw_kind: macro_definition
        uses:
        - E05
        source:
          lines:
          - 813
          - 813
          five:
          - 31
          - 1
          - 0
          - 2
          - cac386ccba73
      PCI_VC_PORT_CTRL_LOAD_TABLE:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 814
        raw_kind: macro_definition
        uses:
        - E05
        - E14
        source:
          lines:
          - 814
          - 814
          five:
          - 49
          - 1
          - 0
          - 2
          - 0be9fdccf81e
      PCI_VC_PORT_STATUS:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 815
        raw_kind: macro_definition
        uses:
        - E06
        source:
          lines:
          - 815
          - 815
          five:
          - 33
          - 1
          - 0
          - 2
          - 243ab4ab038f
      PCI_VC_PORT_STATUS_TABLE:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 816
        raw_kind: macro_definition
        uses:
        - E06
        - E14
        source:
          lines:
          - 816
          - 816
          five:
          - 46
          - 1
          - 0
          - 2
          - c15691b45498
      PCI_VC_RES_CAP:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 817
        raw_kind: macro_definition
        uses:
        - E07
        - E08
        source:
          lines:
          - 817
          - 817
          five:
          - 30
          - 1
          - 0
          - 3
          - eb3ff058c1f8
      PCI_VC_RES_CAP_32_PHASE:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 818
        raw_kind: macro_definition
        uses:
        - E08
        - E13
        source:
          lines:
          - 818
          - 818
          five:
          - 45
          - 1
          - 0
          - 2
          - 288ba3d3860a
      PCI_VC_RES_CAP_64_PHASE:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 819
        raw_kind: macro_definition
        uses:
        - E08
        - E13
        source:
          lines:
          - 819
          - 819
          five:
          - 45
          - 1
          - 0
          - 2
          - b42d748f22bd
      PCI_VC_RES_CAP_128_PHASE:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 820
        raw_kind: macro_definition
        uses:
        - E08
        - E13
        source:
          lines:
          - 820
          - 820
          five:
          - 46
          - 1
          - 0
          - 2
          - 7d604aa7f1e9
      PCI_VC_RES_CAP_128_PHASE_TB:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 821
        raw_kind: macro_definition
        uses:
        - E08
        - E13
        source:
          lines:
          - 821
          - 821
          five:
          - 49
          - 1
          - 0
          - 2
          - 2e45a00fa16e
      PCI_VC_RES_CAP_256_PHASE:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 822
        raw_kind: macro_definition
        uses:
        - E08
        - E13
        source:
          lines:
          - 822
          - 822
          five:
          - 46
          - 1
          - 0
          - 2
          - 5f708ee7ae23
      PCI_VC_RES_CAP_ARB_OFF:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 823
        raw_kind: macro_definition
        uses:
        - E08
        - E11
        source:
          lines:
          - 823
          - 823
          five:
          - 45
          - 1
          - 0
          - 3
          - c0fd57074dc6
      PCI_VC_RES_CTRL:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 824
        raw_kind: macro_definition
        uses:
        - E07
        - E09
        - E12
        source:
          lines:
          - 824
          - 824
          five:
          - 31
          - 1
          - 0
          - 3
          - 08b40bab9de9
      PCI_VC_RES_CTRL_LOAD_TABLE:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 825
        raw_kind: macro_definition
        uses:
        - E09
        - E14
        source:
          lines:
          - 825
          - 825
          five:
          - 48
          - 1
          - 0
          - 2
          - 5cd9324d61ad
      PCI_VC_RES_CTRL_ARB_SELECT:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 826
        raw_kind: macro_definition
        uses:
        - E09
        source:
          lines:
          - 826
          - 826
          five:
          - 48
          - 1
          - 0
          - 2
          - 21ffe33a3d57
      PCI_VC_RES_CTRL_ID:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 827
        raw_kind: macro_definition
        uses:
        - E09
        - E12
        source:
          lines:
          - 827
          - 827
          five:
          - 41
          - 1
          - 0
          - 3
          - 4fdad6056f73
      PCI_VC_RES_CTRL_ENABLE:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 828
        raw_kind: macro_definition
        uses:
        - E09
        - E12
        source:
          lines:
          - 828
          - 828
          five:
          - 45
          - 1
          - 0
          - 3
          - f77f3aa739d6
      PCI_VC_RES_STATUS:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 829
        raw_kind: macro_definition
        uses:
        - E07
        - E10
        - E12
        source:
          lines:
          - 829
          - 829
          five:
          - 32
          - 1
          - 0
          - 2
          - e87e6aa31f9b
      PCI_VC_RES_STATUS_TABLE:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 830
        raw_kind: macro_definition
        uses:
        - E10
        - E12
        - E14
        source:
          lines:
          - 830
          - 830
          five:
          - 45
          - 1
          - 0
          - 2
          - ba024b1e8664
      PCI_VC_RES_STATUS_NEGO:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 831
        raw_kind: macro_definition
        uses:
        - E10
        - E12
        source:
          lines:
          - 831
          - 831
          five:
          - 45
          - 1
          - 0
          - 3
          - 56ec4e780332
      PCI_CAP_VC_BASE_SIZEOF:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 832
        raw_kind: macro_definition
        uses:
        - E07
        source:
          lines:
          - 832
          - 832
          five:
          - 38
          - 1
          - 0
          - 3
          - 5f9bf6aca0d9
      PCI_CAP_VC_PER_VC_SIZEOF:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 833
        raw_kind: macro_definition
        uses:
        - E07
        source:
          lines:
          - 833
          - 833
          five:
          - 39
          - 1
          - 0
          - 2
          - 6c2868ffb082
      pci_save_vc_state:
      - path: mykernel/drivers/pci/pci.h
        line: 133
        raw_kind: line_comment
        uses:
        - O01
        source:
          lines:
          - 133
          - 133
          five:
          - 43
          - 1
          - 0
          - 1
          - 1c8c6b481c89
      pci_restore_vc_state:
      - path: mykernel/drivers/pci/pci.h
        line: 134
        raw_kind: line_comment
        uses:
        - O01
        source:
          lines:
          - 134
          - 134
          five:
          - 47
          - 1
          - 0
          - 1
          - 0dc123691cb9
      pci_allocate_vc_save_buffers:
      - path: mykernel/drivers/pci/pci.h
        line: 135
        raw_kind: line_comment
        uses:
        - O01
        source:
          lines:
          - 135
          - 135
          five:
          - 55
          - 1
          - 0
          - 1
          - da0a6f469b77
    paths:
      mykernel/include/uapi/asm-generic/pci_regs.h:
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
      mykernel/drivers/pci/pci.h:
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
    word_hits: 39
  historical_master:
    version: e8e60cd19540
    search_scope: 该提交跟踪的 mykernel 文本
    symbol_results:
      PCI_EXT_CAP_ID:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 704
        raw_kind: macro_definition
        uses:
        - E01
        source:
          lines:
          - 704
          - 704
          five:
          - 55
          - 1
          - 0
          - 3
          - efa5b88867b2
      PCI_EXT_CAP_VER:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 705
        raw_kind: macro_definition
        uses:
        - E01
        source:
          lines:
          - 705
          - 705
          five:
          - 57
          - 1
          - 0
          - 3
          - 8cda69b75d62
      PCI_EXT_CAP_NEXT:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 706
        raw_kind: macro_definition
        uses:
        - E01
        source:
          lines:
          - 706
          - 706
          five:
          - 59
          - 1
          - 0
          - 2
          - 68b5e0b14bcd
      PCI_EXT_CAP_ID_VC:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 709
        raw_kind: macro_definition
        uses:
        - E02
        source:
          lines:
          - 709
          - 709
          five:
          - 65
          - 1
          - 0
          - 3
          - a9ed2cee54e1
      PCI_EXT_CAP_ID_MFVC:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 715
        raw_kind: macro_definition
        uses:
        - E02
        source:
          lines:
          - 715
          - 715
          five:
          - 69
          - 1
          - 0
          - 3
          - d75be6ff8803
      PCI_EXT_CAP_ID_VC9:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 716
        raw_kind: macro_definition
        uses:
        - E02
        source:
          lines:
          - 716
          - 716
          five:
          - 51
          - 1
          - 0
          - 3
          - b860676665d1
      PCI_VC_PORT_CAP1:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 804
        raw_kind: macro_definition
        uses:
        - E03
        source:
          lines:
          - 804
          - 804
          five:
          - 31
          - 1
          - 0
          - 2
          - 8770cada9888
      PCI_VC_CAP1_EVCC:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 805
        raw_kind: macro_definition
        uses:
        - E03
        - E07
        source:
          lines:
          - 805
          - 805
          five:
          - 62
          - 1
          - 0
          - 3
          - 3cbddc7619a6
      PCI_VC_CAP1_LPEVCC:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 806
        raw_kind: macro_definition
        uses:
        - E03
        source:
          lines:
          - 806
          - 806
          five:
          - 73
          - 1
          - 0
          - 3
          - 007625bd9b0a
      PCI_VC_CAP1_ARB_SIZE:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 807
        raw_kind: macro_definition
        uses:
        - E03
        source:
          lines:
          - 807
          - 807
          five:
          - 42
          - 1
          - 0
          - 2
          - 20977f5cf886
      PCI_VC_PORT_CAP2:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 808
        raw_kind: macro_definition
        uses:
        - E04
        source:
          lines:
          - 808
          - 808
          five:
          - 31
          - 1
          - 0
          - 2
          - 4426c0088406
      PCI_VC_CAP2_32_PHASE:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 809
        raw_kind: macro_definition
        uses:
        - E04
        - E13
        source:
          lines:
          - 809
          - 809
          five:
          - 43
          - 1
          - 0
          - 3
          - ece6339b7806
      PCI_VC_CAP2_64_PHASE:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 810
        raw_kind: macro_definition
        uses:
        - E04
        - E13
        source:
          lines:
          - 810
          - 810
          five:
          - 43
          - 1
          - 0
          - 3
          - 4955c99fb99c
      PCI_VC_CAP2_128_PHASE:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 811
        raw_kind: macro_definition
        uses:
        - E04
        - E13
        source:
          lines:
          - 811
          - 811
          five:
          - 44
          - 1
          - 0
          - 3
          - 516dfd2e9b3c
      PCI_VC_CAP2_ARB_OFF:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 812
        raw_kind: macro_definition
        uses:
        - E04
        - E11
        source:
          lines:
          - 812
          - 812
          five:
          - 42
          - 1
          - 0
          - 3
          - 94d5d266dda5
      PCI_VC_PORT_CTRL:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 813
        raw_kind: macro_definition
        uses:
        - E05
        source:
          lines:
          - 813
          - 813
          five:
          - 31
          - 1
          - 0
          - 2
          - cac386ccba73
      PCI_VC_PORT_CTRL_LOAD_TABLE:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 814
        raw_kind: macro_definition
        uses:
        - E05
        - E14
        source:
          lines:
          - 814
          - 814
          five:
          - 49
          - 1
          - 0
          - 2
          - 0be9fdccf81e
      PCI_VC_PORT_STATUS:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 815
        raw_kind: macro_definition
        uses:
        - E06
        source:
          lines:
          - 815
          - 815
          five:
          - 33
          - 1
          - 0
          - 2
          - 243ab4ab038f
      PCI_VC_PORT_STATUS_TABLE:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 816
        raw_kind: macro_definition
        uses:
        - E06
        - E14
        source:
          lines:
          - 816
          - 816
          five:
          - 46
          - 1
          - 0
          - 2
          - c15691b45498
      PCI_VC_RES_CAP:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 817
        raw_kind: macro_definition
        uses:
        - E07
        - E08
        source:
          lines:
          - 817
          - 817
          five:
          - 30
          - 1
          - 0
          - 3
          - eb3ff058c1f8
      PCI_VC_RES_CAP_32_PHASE:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 818
        raw_kind: macro_definition
        uses:
        - E08
        - E13
        source:
          lines:
          - 818
          - 818
          five:
          - 45
          - 1
          - 0
          - 2
          - 288ba3d3860a
      PCI_VC_RES_CAP_64_PHASE:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 819
        raw_kind: macro_definition
        uses:
        - E08
        - E13
        source:
          lines:
          - 819
          - 819
          five:
          - 45
          - 1
          - 0
          - 2
          - b42d748f22bd
      PCI_VC_RES_CAP_128_PHASE:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 820
        raw_kind: macro_definition
        uses:
        - E08
        - E13
        source:
          lines:
          - 820
          - 820
          five:
          - 46
          - 1
          - 0
          - 2
          - 7d604aa7f1e9
      PCI_VC_RES_CAP_128_PHASE_TB:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 821
        raw_kind: macro_definition
        uses:
        - E08
        - E13
        source:
          lines:
          - 821
          - 821
          five:
          - 49
          - 1
          - 0
          - 2
          - 2e45a00fa16e
      PCI_VC_RES_CAP_256_PHASE:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 822
        raw_kind: macro_definition
        uses:
        - E08
        - E13
        source:
          lines:
          - 822
          - 822
          five:
          - 46
          - 1
          - 0
          - 2
          - 5f708ee7ae23
      PCI_VC_RES_CAP_ARB_OFF:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 823
        raw_kind: macro_definition
        uses:
        - E08
        - E11
        source:
          lines:
          - 823
          - 823
          five:
          - 45
          - 1
          - 0
          - 3
          - c0fd57074dc6
      PCI_VC_RES_CTRL:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 824
        raw_kind: macro_definition
        uses:
        - E07
        - E09
        - E12
        source:
          lines:
          - 824
          - 824
          five:
          - 31
          - 1
          - 0
          - 3
          - 08b40bab9de9
      PCI_VC_RES_CTRL_LOAD_TABLE:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 825
        raw_kind: macro_definition
        uses:
        - E09
        - E14
        source:
          lines:
          - 825
          - 825
          five:
          - 48
          - 1
          - 0
          - 2
          - 5cd9324d61ad
      PCI_VC_RES_CTRL_ARB_SELECT:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 826
        raw_kind: macro_definition
        uses:
        - E09
        source:
          lines:
          - 826
          - 826
          five:
          - 48
          - 1
          - 0
          - 2
          - 21ffe33a3d57
      PCI_VC_RES_CTRL_ID:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 827
        raw_kind: macro_definition
        uses:
        - E09
        - E12
        source:
          lines:
          - 827
          - 827
          five:
          - 41
          - 1
          - 0
          - 3
          - 4fdad6056f73
      PCI_VC_RES_CTRL_ENABLE:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 828
        raw_kind: macro_definition
        uses:
        - E09
        - E12
        source:
          lines:
          - 828
          - 828
          five:
          - 45
          - 1
          - 0
          - 3
          - f77f3aa739d6
      PCI_VC_RES_STATUS:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 829
        raw_kind: macro_definition
        uses:
        - E07
        - E10
        - E12
        source:
          lines:
          - 829
          - 829
          five:
          - 32
          - 1
          - 0
          - 2
          - e87e6aa31f9b
      PCI_VC_RES_STATUS_TABLE:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 830
        raw_kind: macro_definition
        uses:
        - E10
        - E12
        - E14
        source:
          lines:
          - 830
          - 830
          five:
          - 45
          - 1
          - 0
          - 2
          - ba024b1e8664
      PCI_VC_RES_STATUS_NEGO:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 831
        raw_kind: macro_definition
        uses:
        - E10
        - E12
        source:
          lines:
          - 831
          - 831
          five:
          - 45
          - 1
          - 0
          - 3
          - 56ec4e780332
      PCI_CAP_VC_BASE_SIZEOF:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 832
        raw_kind: macro_definition
        uses:
        - E07
        source:
          lines:
          - 832
          - 832
          five:
          - 38
          - 1
          - 0
          - 3
          - 5f9bf6aca0d9
      PCI_CAP_VC_PER_VC_SIZEOF:
      - path: mykernel/include/uapi/asm-generic/pci_regs.h
        line: 833
        raw_kind: macro_definition
        uses:
        - E07
        source:
          lines:
          - 833
          - 833
          five:
          - 39
          - 1
          - 0
          - 2
          - 6c2868ffb082
      pci_save_vc_state:
      - path: mykernel/drivers/pci/pci.h
        line: 133
        raw_kind: line_comment
        uses:
        - O01
        source:
          lines:
          - 133
          - 133
          five:
          - 43
          - 1
          - 0
          - 1
          - 1c8c6b481c89
      pci_restore_vc_state:
      - path: mykernel/drivers/pci/pci.h
        line: 134
        raw_kind: line_comment
        uses:
        - O01
        source:
          lines:
          - 134
          - 134
          five:
          - 47
          - 1
          - 0
          - 1
          - 0dc123691cb9
      pci_allocate_vc_save_buffers:
      - path: mykernel/drivers/pci/pci.h
        line: 135
        raw_kind: line_comment
        uses:
        - O01
        source:
          lines:
          - 135
          - 135
          five:
          - 55
          - 1
          - 0
          - 1
          - da0a6f469b77
    paths:
      mykernel/include/uapi/asm-generic/pci_regs.h:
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
      mykernel/drivers/pci/pci.h:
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
    word_hits: 39
historical_navigation:
  T247:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-directory-time-fields-247/kernel-fat-directory-time-fields.md
    version: 2d007caa6834
    blob: 42106b0d726d
    five:
    - 229805
    - 1192
    - 0
    - 0
    - c73378def5fe
    last:
      lines:
      - 1192
      - 1192
      five:
      - 192
      - 1
      - 0
      - 0
      - 951a88d1d0e0
    first:
      lines:
      - 1
      - 1
      five:
      - 4
      - 1
      - 0
      - 0
      - f52d711103d5
  old_count_class:
  - 29
  - 28
  - 1
  D248:
    blob: 78eadfdae6f5
    five:
    - 8538021
    - 4691
    - 0
    - 0
    - 978f5bb7840f
    last:
      lines:
      - 4691
      - 4691
      five:
      - 99
      - 1
      - 0
      - 0
      - 0e71c392384d
current_technical_deferred: MyOS2:248:U248-01
open_document: CORE-KERNEL-FAT-DIRECTORY-TIME-FIELDS-247::R247-01
---

# PCIe 虚拟通道的端口和资源记录

题设的 VC 端口先给出扩展资源数。资源序号决定记录的三个坐标，控制字给出单独的编码 ID。
本批按 18 个普通值例分别核算 14 条边。整字掩码与小端逐字节取数，两路各有 150 格有值、102 格缺席和 150 条事件，504 格的成品比较没有载荷差异。

## 读取顺序与证据

功能 F 与能力起点 b 绑定。先核父边，再检查整个窗口落在 [b,b+L) 内，最后才取具名原字。题给小端宽度依次为 H、P1、P2、Aj、Cj 的 32 位和 PC、PS、Sj 的 16 位。L 只规定题设可见字节。
在 0≤j≤EVCC 时，资源能力、控制和状态起点依次为 b+0x10+12j、b+0x14+12j、b+0x1a+12j。资源索引成立只给几何位置，三槽后续各自验证。每个有值格有一条记录事件，原值零或 false 保留事件。缺席格保留直接首停、下游可回查的根因、已访、已实取、未访及窗口。

| 边 | 主箭头 | 有序检查 | 字段顺序 | 有值／缺席／事件 |
| --- | --- | --- | --- | --- |
| E01 | H → header | H | id, version, next | 16／2／16 |
| E02 | header → vc | E01, id_gate | function, base, id | 14／4／14 |
| E03 | vc_port_cap1 → counts | E02, P1 | EVCC, LPEVCC, ARB_SIZE | 13／5／13 |
| E04 | vc_port_cap2 → port_phases | E02, P2 | phase32, phase64, phase128, ARB_OFF | 13／5／13 |
| E05 | vc_port_ctrl → port_load | E02, PC | LOAD | 13／5／13 |
| E06 | vc_port_status → port_table | E02, PS | TABLE | 13／5／13 |
| E07 | counts_and_j → record | E03, j, index_gate | j, cap, ctrl, status | 11／7／11 |
| E08 | record_cap → resource_phases | E07, Aj | phase32, phase64, phase128, phase128_TB, phase256, ARB_OFF | 10／8／10 |
| E09 | record_ctrl → resource_control | E07, Cj | LOAD, ARB_SELECT, ID, ENABLE | 8／10／8 |
| E10 | record_status → resource_status | E07, Sj | TABLE, NEGO | 8／10／8 |
| E11 | port_and_resource_offsets → offset_codes | E04, E08 | port_code, resource_code | 9／9／9 |
| E12 | record_and_id → identity_state | E07, E09, E10 | j, id, equal, ENABLE, NEGO | 7／11／7 |
| E13 | port_and_resource_phases → shared_phases | E04, E08 | phase32, phase64, phase128 | 9／9／9 |
| E14 | port_and_resource_tables → table_flags | E05, E06, E09, E10 | port_LOAD, port_TABLE, resource_LOAD, resource_TABLE | 6／12／6 |

## 十八例的各边结果

原字及绝对坐标另见两图。此处输出值以十进制展示，null 表示缺席。每案保留 E01 至 E14 的实际顺序。

### C01

基准资源 0。所选记录号与控制 ID 均为 0，两个 ARB_OFF 来源原码依次为 18、51。
输出 `{"E01":[2,1,896],"E02":["F0",384,2],"E03":[2,1,2],"E04":[true,true,true,18],"E05":true,"E06":false,"E07":[0,400,404,410],"E08":[true,false,false,false,true,51],"E09":[false,0,0,true],"E10":[true,false],"E11":[18,51],"E12":[0,0,true,true,false],"E13":[true,false,false],"E14":[true,false,false,true]}`
直接首停与因果 `{}`
计数 `[14,14,0,14]`

### C02

资源 1 从 0x19c／0x1a0／0x1a6 取值。索引 1，控制 ID 5。两码均为 18，分别来自 P2=0x1200000e 与 A1=0x1200001c。相位交集为 false／true／true。
输出 `{"E01":[2,1,896],"E02":["F0",384,2],"E03":[2,1,2],"E04":[true,true,true,18],"E05":true,"E06":false,"E07":[1,412,416,422],"E08":[false,true,true,true,false,18],"E09":[true,3,5,true],"E10":[false,true],"E11":[18,18],"E12":[1,5,false,true,true],"E13":[false,true,true],"E14":[true,false,true,false]}`
直接首停与因果 `{}`
计数 `[14,14,0,14]`

### C03

资源 2 的资源相位位 1–5 全真。索引 2 与编码 ID 2 数值相等，资源使能为 false，两个状态位为 true。
输出 `{"E01":[2,1,896],"E02":["F0",384,2],"E03":[2,1,2],"E04":[true,true,true,18],"E05":true,"E06":false,"E07":[2,424,428,434],"E08":[true,true,true,true,true,127],"E09":[false,7,2,false],"E10":[true,true],"E11":[18,127],"E12":[2,2,true,false,true],"E13":[true,true,true],"E14":[true,false,false,true]}`
直接首停与因果 `{}`
计数 `[14,14,0,14]`

### C04

F1 同样给出 0x19c／0x1a0／0x1a6，资源和端口的零都有完整原字和事件；其配置来源属 F1。
输出 `{"E01":[9,2,0],"E02":["F1",384,9],"E03":[1,0,0],"E04":[false,false,false,0],"E05":false,"E06":false,"E07":[1,412,416,422],"E08":[false,false,false,false,false,0],"E09":[false,0,0,false],"E10":[false,false],"E11":[0,0],"E12":[1,0,false,false,false],"E13":[false,false,false],"E14":[false,false,false,false]}`
直接首停与因果 `{}`
计数 `[14,14,0,14]`

### C05

j=3 超出 EVCC=2 的索引范围。端口四槽仍可读，三个资源槽保留候选位置与未访状态。
输出 `{"E01":[2,1,896],"E02":["F0",384,2],"E03":[2,1,2],"E04":[true,true,true,18],"E05":true,"E06":false,"E07":null,"E08":null,"E09":null,"E10":null,"E11":null,"E12":null,"E13":null,"E14":null}`
直接首停与因果 `{"E07":{"cause":"INDEX_OUT_OF_BOUNDS","check":"index_gate","j":3,"valid":[0,2]}}`
计数 `[14,6,8,6]`

### C06

缺少 j。端口的计数和四槽可读；资源槽保留坐标公式和对该功能的归属。
输出 `{"E01":[2,1,896],"E02":["F0",384,2],"E03":[2,1,2],"E04":[true,true,true,18],"E05":true,"E06":false,"E07":null,"E08":null,"E09":null,"E10":null,"E11":null,"E12":null,"E13":null,"E14":null}`
直接首停与因果 `{"E07":{"cause":"INDEX_WITNESS_ABSENT","check":"j","expected":"record_index"}}`
计数 `[14,6,8,6]`

### C07

P1 缺少原字。P2、PC、PS 从各自的窗取出，资源支路在 E03 截止。
输出 `{"E01":[2,1,896],"E02":["F0",384,2],"E03":null,"E04":[true,true,true,18],"E05":true,"E06":false,"E07":null,"E08":null,"E09":null,"E10":null,"E11":null,"E12":null,"E13":null,"E14":null}`
直接首停与因果 `{"E03":{"cause":"SCALAR_WITNESS_ABSENT","check":"P1","target":{"slot":"P1","function":"F0","relative":[4,8],"absolute":[388,392],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[388,392]}}}`
计数 `[14,5,9,5]`

### C08

P2 缺原字。资源 1 三槽仍取出，E11 和 E13 最先停在 E04。
输出 `{"E01":[2,1,896],"E02":["F0",384,2],"E03":[2,1,2],"E04":null,"E05":true,"E06":false,"E07":[1,412,416,422],"E08":[false,true,true,true,false,18],"E09":[true,3,5,true],"E10":[false,true],"E11":null,"E12":[1,5,false,true,true],"E13":null,"E14":[true,false,true,false]}`
直接首停与因果 `{"E04":{"cause":"SCALAR_WITNESS_ABSENT","check":"P2","target":{"slot":"P2","function":"F0","relative":[8,12],"absolute":[392,396],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[392,396]}}}`
计数 `[14,11,3,11]`

### C09

0x19a 开始的状态半字只见首字节，E10 缺席。E12 和 E14 保留各自走到 E10 的完整前缀。
输出 `{"E01":[2,1,896],"E02":["F0",384,2],"E03":[2,1,2],"E04":[true,true,true,18],"E05":true,"E06":false,"E07":[0,400,404,410],"E08":[true,false,false,false,true,51],"E09":[false,0,0,true],"E10":null,"E11":[18,51],"E12":null,"E13":[true,false,false],"E14":null}`
直接首停与因果 `{"E10":{"cause":"WINDOW_INCOMPLETE","check":"Sj","target":{"slot":"Sj","function":"F0","relative":[26,28],"absolute":[410,412],"width":2,"witness_window":[384,411],"visible_prefix_bytes":1,"visible_prefix_window":[410,411]}}}`
计数 `[14,11,3,11]`

### C10

到 0x1a0 恰止，A1 是完整末字。C1 与 S1 均超出区间；偏移原码和相位交集仍有值。
输出 `{"E01":[2,1,896],"E02":["F0",384,2],"E03":[2,1,2],"E04":[true,true,true,18],"E05":true,"E06":false,"E07":[1,412,416,422],"E08":[false,true,true,true,false,18],"E09":null,"E10":null,"E11":[18,18],"E12":null,"E13":[false,true,true],"E14":null}`
直接首停与因果 `{"E09":{"cause":"WINDOW_INCOMPLETE","check":"Cj","target":{"slot":"Cj","function":"F0","relative":[32,36],"absolute":[416,420],"width":4,"witness_window":[384,416],"visible_prefix_bytes":0,"visible_prefix_window":null}},"E10":{"cause":"WINDOW_INCOMPLETE","check":"Sj","target":{"slot":"Sj","function":"F0","relative":[38,40],"absolute":[422,424],"width":2,"witness_window":[384,416],"visible_prefix_bytes":0,"visible_prefix_window":null}}}`
计数 `[14,10,4,10]`

### C11

L=0x0f。P1、P2、PC 均完整，PS 仅一个可定位字节。E07 能生成 j=0 的三个几何坐标，实际资源字都缺席。
输出 `{"E01":[2,1,896],"E02":["F0",384,2],"E03":[2,1,2],"E04":[true,true,true,18],"E05":true,"E06":null,"E07":[0,400,404,410],"E08":null,"E09":null,"E10":null,"E11":null,"E12":null,"E13":null,"E14":null}`
直接首停与因果 `{"E06":{"cause":"WINDOW_INCOMPLETE","check":"PS","target":{"slot":"PS","function":"F0","relative":[14,16],"absolute":[398,400],"width":2,"witness_window":[384,399],"visible_prefix_bytes":1,"visible_prefix_window":[398,399]}},"E08":{"cause":"WINDOW_INCOMPLETE","check":"Aj","target":{"slot":"Aj","function":"F0","relative":[16,20],"absolute":[400,404],"width":4,"witness_window":[384,399],"visible_prefix_bytes":0,"visible_prefix_window":null}},"E09":{"cause":"WINDOW_INCOMPLETE","check":"Cj","target":{"slot":"Cj","function":"F0","relative":[20,24],"absolute":[404,408],"width":4,"witness_window":[384,399],"visible_prefix_bytes":0,"visible_prefix_window":null}},"E10":{"cause":"WINDOW_INCOMPLETE","check":"Sj","target":{"slot":"Sj","function":"F0","relative":[26,28],"absolute":[410,412],"width":2,"witness_window":[384,399],"visible_prefix_bytes":0,"visible_prefix_window":null}}}`
计数 `[14,6,8,6]`

### C12

头 ID=0x08，标识 MFVC，本合同的 VC 边界由 E02 截止。
输出 `{"E01":[8,1,0],"E02":null,"E03":null,"E04":null,"E05":null,"E06":null,"E07":null,"E08":null,"E09":null,"E10":null,"E11":null,"E12":null,"E13":null,"E14":null}`
直接首停与因果 `{"E02":{"cause":"MFVC_OUTSIDE_SCOPE","check":"id_gate","id":8}}`
计数 `[14,1,13,1]`

### C13

无头原字见证，完整几何窗与缺少原字分别记录。所有后继缺席。
输出 `{"E01":null,"E02":null,"E03":null,"E04":null,"E05":null,"E06":null,"E07":null,"E08":null,"E09":null,"E10":null,"E11":null,"E12":null,"E13":null,"E14":null}`
直接首停与因果 `{"E01":{"cause":"SCALAR_WITNESS_ABSENT","check":"H","target":{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[384,388]}}}`
计数 `[14,0,14,0]`

### C14

头 ID=0x04。该数值未通过本题的 VC 准入条件。
输出 `{"E01":[4,1,0],"E02":null,"E03":null,"E04":null,"E05":null,"E06":null,"E07":null,"E08":null,"E09":null,"E10":null,"E11":null,"E12":null,"E13":null,"E14":null}`
直接首停与因果 `{"E02":{"cause":"ID_OUTSIDE_SCOPE","check":"id_gate","id":4}}`
计数 `[14,1,13,1]`

### C15

L=0x03。尽管原题给了 H，四字节窗未完整出现，E01 先按几何截断停。
输出 `{"E01":null,"E02":null,"E03":null,"E04":null,"E05":null,"E06":null,"E07":null,"E08":null,"E09":null,"E10":null,"E11":null,"E12":null,"E13":null,"E14":null}`
直接首停与因果 `{"E01":{"cause":"WINDOW_INCOMPLETE","check":"H","target":{"slot":"H","function":"F0","relative":[0,4],"absolute":[384,388],"width":4,"witness_window":[384,387],"visible_prefix_bytes":3,"visible_prefix_window":[384,387]}}}`
计数 `[14,0,14,0]`

### C16

P1=0 仍容许基础资源 0。资源控制缺原，资源能力及状态仍有值；E12/E14 首停 E09。
输出 `{"E01":[2,1,896],"E02":["F0",384,2],"E03":[0,0,0],"E04":[true,true,true,18],"E05":true,"E06":false,"E07":[0,400,404,410],"E08":[true,false,false,false,true,51],"E09":null,"E10":[true,false],"E11":[18,51],"E12":null,"E13":[true,false,false],"E14":null}`
直接首停与因果 `{"E09":{"cause":"SCALAR_WITNESS_ABSENT","check":"Cj","target":{"slot":"Cj","function":"F0","relative":[20,24],"absolute":[404,408],"width":4,"witness_window":[384,436],"visible_prefix_bytes":4,"visible_prefix_window":[404,408]}}}`
计数 `[14,11,3,11]`

### C17

资源 7 开始于 0x2e4／0x2e8／0x2ee，状态结束于 0x2f0。控制 ID=7、选择码=7，资源 TB 与 256 各真。
输出 `{"E01":[9,1,0],"E02":["F0",640,9],"E03":[7,7,3],"E04":[true,true,true,255],"E05":true,"E06":false,"E07":[7,740,744,750],"E08":[true,true,true,true,true,255],"E09":[true,7,7,true],"E10":[true,true],"E11":[255,255],"E12":[7,7,true,true,true],"E13":[true,true,true],"E14":[true,false,true,true]}`
直接首停与因果 `{}`
计数 `[14,14,0,14]`

### C18

PC 缺原字，E14 首停 E05。资源三个零中，控制 ID=0 与 j=2 分开，资源状态 false／false 是实际有值。
输出 `{"E01":[2,1,896],"E02":["F0",384,2],"E03":[2,1,2],"E04":[true,true,true,18],"E05":null,"E06":true,"E07":[2,424,428,434],"E08":[false,false,false,false,false,0],"E09":[false,0,0,false],"E10":[false,false],"E11":[18,0],"E12":[2,0,false,false,false],"E13":[false,false,false],"E14":null}`
直接首停与因果 `{"E05":{"cause":"SCALAR_WITNESS_ABSENT","check":"PC","target":{"slot":"PC","function":"F0","relative":[12,14],"absolute":[396,398],"width":2,"witness_window":[384,436],"visible_prefix_bytes":2,"visible_prefix_window":[396,398]}}}`
计数 `[14,12,2,12]`

## 两组独立原码和状态

端口 ARB_OFF 与资源 ARB_OFF 各取自己的高字节。C02 的数值恰好相等，两份原字仍分别保存。E13 只对 32、64、128 的同名位逐位取交集。TB 和 256 保留在资源能力端。
E14 的四位依序来自 PC、PS、Cj、Sj。LOAD 是控制请求位，TABLE 是状态位。ENABLE 和 NEGO 在各自资源原字中另取。NEGO 的宏名称与位掩码支持单次原位，不足以归纳协商完成或实际传输结果。
E01 的 next 解码只处理所给头。移位与掩码保留宏的输出，题内没有沿 next 继续读。
固定头给字段掩码、偏移和尺寸。ARB_SELECT 的完整调度算法映射、ARB_OFF 的实际表地址单位、设备回调、表内容与动态调度采用均待对应真值原证。

## 各源码窗在本文的用处

| 槽 | time 宏／原行签 | 图边 | 本文实用 |
| --- | --- | --- | --- |
| V01 | PCI_EXT_CAP_ID L704 / efa5b88867b2 | E01 | 头字低 16 位是 ID。 |
| V02 | PCI_EXT_CAP_VER L705 / 8cda69b75d62 | E01 | 右移 16 后保留 4 位版本。 |
| V03 | PCI_EXT_CAP_NEXT L706 / 68b5e0b14bcd | E01 | 右移 20 后以 0xffc 取下一偏移原码。 |
| V04 | PCI_EXT_CAP_ID_VC L709 / a9ed2cee54e1 | E02 | 0x02 的命名、准入分支。 |
| V05 | PCI_EXT_CAP_ID_MFVC L715 / d75be6ff8803 | E02 | 0x08 的 MFVC 命名与本题的独立停止分支。 |
| V06 | PCI_EXT_CAP_ID_VC9 L716 / b860676665d1 | E02 | 0x09 的与 VC 同类注释与准入。 |
| V07 | PCI_VC_PORT_CAP1 L804 / 8770cada9888 | E03 | 端口能力1 位于 +04。 |
| V08 | PCI_VC_CAP1_EVCC L805 / 3cbddc7619a6 | E03, E07 | 能力1 的 EVCC 是低三位，限定资源序号。 |
| V09 | PCI_VC_CAP1_LPEVCC L806 / 007625bd9b0a | E03 | 能力1 的 LPEVCC 是 6..4，不代入资源上界。 |
| V10 | PCI_VC_CAP1_ARB_SIZE L807 / 20977f5cf886 | E03 | 能力1 的 ARB_SIZE 保存 11..10 原码。 |
| V11 | PCI_VC_PORT_CAP2 L808 / 4426c0088406 | E04 | 端口能力2 位于 +08。 |
| V12 | PCI_VC_CAP2_32_PHASE L809 / ece6339b7806 | E04, E13 | 端口 32 flag，取 bit 1 并参与同名相位交集。 |
| V13 | PCI_VC_CAP2_64_PHASE L810 / 4955c99fb99c | E04, E13 | 端口 64 flag，取 bit 2 并参与同名相位交集。 |
| V14 | PCI_VC_CAP2_128_PHASE L811 / 516dfd2e9b3c | E04, E13 | 端口 128 flag，取 bit 3 并参与同名相位交集。 |
| V15 | PCI_VC_CAP2_ARB_OFF L812 / 94d5d266dda5 | E04, E11 | P2 的高字节原码与资源高字节分别读取。 |
| V16 | PCI_VC_PORT_CTRL L813 / cac386ccba73 | E05 | 端口控制 +0c，半字宽度依题设。 |
| V17 | PCI_VC_PORT_CTRL_LOAD_TABLE L814 / 0be9fdccf81e | E05, E14 | PC 中 Load Table 的 bit 0。 |
| V18 | PCI_VC_PORT_STATUS L815 / 243ab4ab038f | E06 | 端口状态 +0e，半字宽度依题设。 |
| V19 | PCI_VC_PORT_STATUS_TABLE L816 / c15691b45498 | E06, E14 | PS 中 Table Status 的 bit 0。 |
| V20 | PCI_VC_RES_CAP L817 / eb3ff058c1f8 | E07, E08 | 第零条资源能力槽的相对地址 +10。 |
| V21 | PCI_VC_RES_CAP_32_PHASE L818 / 288ba3d3860a | E08, E13 | Aj 的 32 flag，取 bit 1 并参与交集。 |
| V22 | PCI_VC_RES_CAP_64_PHASE L819 / b42d748f22bd | E08, E13 | Aj 的 64 flag，取 bit 2 并参与交集。 |
| V23 | PCI_VC_RES_CAP_128_PHASE L820 / 7d604aa7f1e9 | E08, E13 | Aj 的 128 flag，取 bit 3 并参与交集。 |
| V24 | PCI_VC_RES_CAP_128_PHASE_TB L821 / 2e45a00fa16e | E08, E13 | Aj 独立的 128_PHASE_TB，取 bit 4。 |
| V25 | PCI_VC_RES_CAP_256_PHASE L822 / 5f708ee7ae23 | E08, E13 | Aj 独立的 256 flag，取 bit 5。 |
| V26 | PCI_VC_RES_CAP_ARB_OFF L823 / c0fd57074dc6 | E08, E11 | Aj 的 ARB_OFF 是独立高字节原码。 |
| V27 | PCI_VC_RES_CTRL L824 / 08b40bab9de9 | E07, E09, E12 | 第零条资源控制槽的地址 +14。 |
| V28 | PCI_VC_RES_CTRL_LOAD_TABLE L825 / 5cd9324d61ad | E09, E14 | Cj 的 LOAD_TABLE 取 bit 16。 |
| V29 | PCI_VC_RES_CTRL_ARB_SELECT L826 / 21ffe33a3d57 | E09 | Cj 的 ARB_SELECT 取 19..17 原码。 |
| V30 | PCI_VC_RES_CTRL_ID L827 / 4fdad6056f73 | E09, E12 | Cj 的 VC ID 取 26..24，独立于 j。 |
| V31 | PCI_VC_RES_CTRL_ENABLE L828 / f77f3aa739d6 | E09, E12 | Cj 的 ENABLE 取 bit 31。 |
| V32 | PCI_VC_RES_STATUS L829 / e87e6aa31f9b | E07, E10, E12 | 第零条资源状态槽 +1a。 |
| V33 | PCI_VC_RES_STATUS_TABLE L830 / ba024b1e8664 | E10, E12, E14 | Sj 的 Table Status 取 bit 0。 |
| V34 | PCI_VC_RES_STATUS_NEGO L831 / 56ec4e780332 | E10, E12 | Sj 的 NEGO 取 bit 1。 |
| V35 | PCI_CAP_VC_BASE_SIZEOF L832 / 5f9bf6aca0d9 | E07 | 基础块大小 0x10，首条记录由这里起。 |
| V36 | PCI_CAP_VC_PER_VC_SIZEOF L833 / 6c2868ffb082 | E07 | 后续每条资源的步距 0x0c。 |

O01 只支持 mykernel/drivers/pci/pci.h L132–135 里的注释名称 pci_save_vc_state、pci_restore_vc_state、pci_allocate_vc_save_buffers。三版均为同 Blob，整词查询各版每词一处。这是普通定位。

## 历史 R247-01 的逐窗消费

247 旧作者在 E 标 29 个，M 与自检记录 29/29/0。按原 P2 定义体范围，独审口径为物理 29、正式 28、普通 1；正式子集 28/28/0 单列。Q27 是文件级目录操作表初始化，直接保持 FAT32_create、FAT32_lookup、FAT32_mkdir 三个指针绑定，两个图的该窗映射均为空。
作者冻结时 R247-01 与 D00-247 维持 OPEN。集合的单一成员沿用原 false，等待独审对个项先单签。两种口径分别记录于 D 和 E。

| 槽 | 固定 time 源窗 | 原 T247 消费 | 本文消费 |
| --- | --- | --- | --- |
| Q01 | mykernel/include/uapi/linux/msdos_fs.h L178–179 / 3bbdfc0958a1 | L1140 / 40e0236f7297 | ／ Q01 ／ ctime_cs 声明为 __u8，注释是 0–199，槽内 +13。普通例比较原值。 ／ U.L178–179/3bbdfc0958a1 ／ E02, E09 ／ |
| Q02 | mykernel/include/uapi/linux/msdos_fs.h L180–183 / 04ff63afade3 | L1141 / 24c2677b498b | ／ Q02 ／ ctime 和 cdate 均为 __le16，槽内分别 +14 与 +16。具体去向看赋值。 ／ U.L180–183/04ff63afade3 ／ E03, E04, E12, E13 ／ |
| Q03 | mykernel/include/uapi/linux/msdos_fs.h L184–185 / 42d72355e561 | L1142 / 2caebe5a8fbd | ／ Q03 ／ adate 为 __le16，槽内 +18。访问日期在两路按同名传递。 ／ U.L184–185/42d72355e561 ／ E07, E14 ／ |
| Q04 | mykernel/include/uapi/linux/msdos_fs.h L188–191 / fa6d10f0976f | L1143 / 4fdb99e6a716 | ／ Q04 ／ time、date、start 的同一声明和跨行注释均保留。前二者 __le16，槽内 +22 与 +24。 ／ U.L188–191/fa6d10f0976f ／ E05, E06, E10, E11 ／ |
| Q05 | mykernel/include/linux/fs/fat32.h L116–118 / e2e3f2a3c935 | L1144 / c6a59eb66e2d | ／ Q05 ／ 私有 create_time_cs:u8、create_date:u16、create_time:u16 按字段名定位。 ／ F.L116–118/e2e3f2a3c935 ／ E02, E03, E04, E09, E12, E13 ／ |
| Q06 | mykernel/include/linux/fs/fat32.h L120–123 / 8ec921ad2aab | L1145 / edc2dc854858 | ／ Q06 ／ 私有 write_date、write_time 和 access_date 均为 u16。 ／ F.L120–123/8ec921ad2aab ／ E05, E06, E07, E10, E11, E14 ／ |
| Q07 | mykernel/fs/fat/myos_fat32_namei.c L58–61 / acb4a1dc6cd8 | L1146 / 89862c68ea66 | ／ Q07 ／ IS_ERR(tmpde) 时置 dest_dentry 为空并转 ent_not_found。 ／ L.L58–61/acb4a1dc6cd8 ／ E01 ／ |
| Q08 | mykernel/fs/fat/myos_fat32_namei.c L63–67 / d46adc4972b5 | L1147 / 2303b70becd6 | ／ Q08 ／ 调用 fat_build_inode 后才判 IS_ERR(p)。失败置空并转 build_inode_fail。 ／ L.L63–67/d46adc4972b5 ／ E01 ／ |
| Q09 | mykernel/fs/fat/myos_fat32_namei.c L71–72 / 7a6ccb202c6e | L1148 / c3b784346dd1 | ／ Q09 ／ p 的 private_idx_info 由 kzalloc 取得，再绑定给 finode。成功案假定对象可用。 ／ L.L71–72/7a6ccb202c6e ／ E01 ／ |
| Q10 | mykernel/fs/fat/myos_fat32_namei.c L78–80 / d4628c2aa429 | L1149 / 315b83618d68 | ／ Q10 ／ L78–80 三次写入依次为 ctime_cs 到百分秒、ctime 到 create_date、cdate 到 create_time。 ／ L.L78–80/d4628c2aa429 ／ E02, E03, E04 ／ |
| Q11 | mykernel/fs/fat/myos_fat32_namei.c L81–83 / 2e51b798c529 | L1150 / 050c8636c155 | ／ Q11 ／ L81–83 三次写入依次为 time 到 write_date、date 到 write_time、adate 到 access_date。 ／ L.L81–83/2e51b798c529 ／ E05, E06, E07 ／ |
| Q12 | mykernel/fs/fat/namei_vfat.c L141–141 / 86c0a085d9ac | L1151 / 441ea68e693f | ／ Q12 ／ finode 取自传入 dir。源码先在 V141 绑定，图序表示数据依赖。 ／ V.L141–141/86c0a085d9ac ／ E09, E10, E11, E12, E13, E14 ／ |
| Q13 | mykernel/fs/fat/namei_vfat.c L206–208 / d3e927e2da06 | L1152 / d25f08a4dc40 | ／ Q13 ／ 先取无符号长度，再判零长并返 -ENOENT。此时未取 slots 分配。 ／ V.L206–208/d3e927e2da06 ／ E08 ／ |
| Q14 | mykernel/fs/fat/namei_vfat.c L210–214 / a4691e7cb239 | L1153 / 442f57d08a7e | ／ Q14 ／ 以 MSDOS_SLOTS 个短项大小分配槽。空时 -ENOMEM，成功才调构造。 ／ V.L210–214/a4691e7cb239 ／ E08 ／ |
| Q15 | mykernel/fs/fat/namei_vfat.c L95–95 / f54f21b42178 | L1154 / d0044fb233f8 | ／ Q15 ／ 辅助函数 ret_val 的初值为 int 0。 ／ V.L95–95/f54f21b42178 ／ E08 ／ |
| Q16 | mykernel/fs/fat/namei_vfat.c L109–113 / a2d7f7cab826 | L1155 / 6f32d2365774 | ／ Q16 ／ 短名 len<=8 仍可复制字符，ret_val=1 是注释。题给普通例使用实际 0。 ／ V.L109–113/a2d7f7cab826 ／ E08 ／ |
| Q17 | mykernel/fs/fat/namei_vfat.c L124–124 / 4ea9c726edac | L1156 / abe170259a6b | ／ Q17 ／ 返回原 int ret_val。E08 独立使用这个结果。 ／ V.L124–124/4ea9c726edac ／ E08 ／ |
| Q18 | mykernel/fs/fat/namei_vfat.c L149–153 / f49c20a59eda | L1157 / 5c2e06017154 | ／ Q18 ／ 负返回转出，等于 1 时转短项基址。两守卫留在证据，当前例未取。 ／ V.L149–153/f49c20a59eda ／ E08 ／ |
| Q19 | mykernel/fs/fat/namei_vfat.c L161–164 / cb6803a39d77 | L1158 / 165e007b318e | ／ Q19 ／ 成功视图的长槽计数是 (len+12)/13，ps 每长槽前进一步。 ／ V.L161–164/cb6803a39d77 ／ E08 ／ |
| Q20 | mykernel/fs/fat/namei_vfat.c L176–180 / 69e3a4ac796a | L1159 / 43c489808889 | ／ Q20 ／ 长槽结束后把 ps 转短项指针，计数加一。输出是零基索引及总槽。 ／ V.L176–180/69e3a4ac796a ／ E08 ／ |
| Q21 | mykernel/fs/fat/namei_vfat.c L184–186 / 91039a17e99f | L1160 / 04e11a7d9ff1 | ／ Q21 ／ 新项先写 ctime_cs、time、date，右值依次是父 create_time_cs、write_time、write_date。 ／ V.L184–186/91039a17e99f ／ E09, E10, E11 ／ |
| Q22 | mykernel/fs/fat/namei_vfat.c L187–189 / a440bca8f1a4 | L1161 / e80cdb0cba5c | ／ Q22 ／ 其后写 ctime、cdate、adate，右值依次是父 create_time、create_date、access_date。 ／ V.L187–189/a440bca8f1a4 ／ E12, E13, E14 ／ |
| Q23 | mykernel/fs/fat/myos_fat32.c L491–494 / bc08f4ddcc7b | L1162 / 378df3eb6466 | ／ Q23 ／ 根这段给 create_date、create_time、write_date、write_time 四个 u16 零。另两个无局部值。 ／ S.L491–494/bc08f4ddcc7b ／ E09, E10, E11, E12, E13, E14 ／ |
| Q24 | mykernel/fs/fat/inode.c L192–196 / 2b021b8bb5a0 | L1163 / 8b25cd66a119 | ／ Q24 ／ Unix inode 换时行全是注释。I192–199 界定未导出活动换时结果。 ／ I.L192–196/2b021b8bb5a0 ／ 本件边界 ／ |
| Q25 | mykernel/fs/fat/namei_vfat.c L49–53 / f1e788f07620 | L1164 / c2ba753a670c | ／ Q25 ／ 从 qname->len 开始逐个剪尾点，内部点保留。题给是 ASCII。 ／ V.L49–53/f1e788f07620 ／ E08 ／ |
| Q26 | mykernel/include/uapi/linux/msdos_fs.h L192–194 / 5f23dec0f944 | L1165 / af93d8e5f976 | ／ Q26 ／ size 的 __le32 成员及 packed 收束给出 32 字节，size 无本期模型事件。 ／ U.L192–194/5f23dec0f944 ／ E08 ／ |
| Q27 | mykernel/fs/fat/myos_fat32_namei.c L199–203 / 635a3c265207 | L1166 / c4479b0d2209 | ／ Q27 ／ 目录操作表初始化同时绑定 create、lookup、mkdir，保留三入口身份。 ／ L.L199–203/635a3c265207 ／ 本件边界 ／ |
| Q28 | mykernel/fs/fat/myos_fat32.c L485–487 / 6802d6de241b | L1167 / 4b8ca5b9a019 | ／ Q28 ／ 根项 private_idx_info 用 kmalloc，finode 指向根 inode 的该私有对象。 ／ S.L485–487/6802d6de241b ／ E09, E10, E11, E12, E13, E14 ／ |
| Q29 | mykernel/fs/fat/namei_vfat.c L214–218 / 54b23c8bcbe0 | L1168 / 6cd2a776590b | ／ Q29 ／ 构造成功后把 dir、slots、nr_slots 交 fat_add_entries，界定缓冲区交接。 ／ V.L214–218/54b23c8bcbe0 ／ E08 ／ |

本件沿有界范围实取历史三处例。Q27 的原物是 247 的普通来源；U234-01 在 D248 的技术原门按同一功能与扩展头部分复用，U246-01 的九原字仍各自属于其他能力。实际历史 52 个原图全量及签名证据见 D 的对应原键。

## 本件独立重开样本

四案各路 56／43／13／43。下列记录展示方向、根因、原字、位和事件。两图实际定义与格行另列，前提详细载荷可从所给实格回开。
```yaml
T_independent_samples:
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

