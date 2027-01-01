---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-PCIE-LINK-TARGET-SPEED-258
batch: 258
phase: 2
record_type: pcie_link_target_speed_explanation
evidence_class: 固定原字节与普通给值静态推导
produced_by: gpt-6.2-sol
model_per_owner: gpt-6.2-sol / max
date: '2026-12-29'
date_timezone: Asia/Shanghai
base_snapshot: time @ a039d9803ade（短12）
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/328-kernel-pcie-link-target-speed-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-target-speed-258/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-target-speed-258/kernel-pcie-link-target-speed-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-target-speed-258/deferred-findings.yaml
- mykernel/include/uapi/asm-generic/pci_regs.h
- mykernel/include/linux/kernel/asm-generic/int-ll64.h
- mykernel/include/uapi/asm-generic/int-ll64.h
status: final
open_questions:
- R254-01、R255-02、R256-01、R257-01、R257-02 与四个原 D00 待独审复判。
- 活动构建、同一端口的配置实读及采用须另有原证。
signed_by: MYOS2-LEAD-002-CODEX-EXEC-118
author_task_id: 01a2c0f2-d523-7770-83a3-244e801fdc89
turn_id: 01a2c0f2-e96c-7132-9890-dba498c7ea8f
signed_at: '2026-12-29T17:00:27.766234+08:00'
client_model: gpt-6.2-sol
client_reasoning_effort: max
backend_attestation: UNATTESTED
subscription: existing_only
sample_return:
  ordinal: 662
  physical: 663
  utc: '2026-12-29T09:00:15.118Z'
  sha256_short12: 99d0406bd34f
P13:
  native: &id001
    ordinal: 663
    physical: 664
    utc: '2026-12-29T09:00:15.120Z'
    sha256_short12: 7ebc4a6f6f54
  order:
  - input_tokens
  - cached_input_tokens
  - cache_write_input_tokens
  - output_tokens
  - reasoning_output_tokens
  - total_tokens
  last:
  - 435198
  - 435088
  - 0
  - 45
  - 0
  - 435243
  total:
  - 31063891
  - 30627325
  - 0
  - 70121
  - 10034
  - 31134012
  peak_native: *id001
  peak_last:
  - 435198
  - 435088
  - 0
  - 45
  - 0
  - 435243
  peak_total:
  - 31063891
  - 30627325
  - 0
  - 70121
  - 10034
  - 31134012
  context_window: 475000
sample_sha256_short12: 2d194baadddc
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
project_scripts: NOT_RUN
compilation: NOT_RUN
preprocessing: NOT_RUN
linking: NOT_RUN
graphviz: NOT_RUN
simulation: NOT_RUN
hardware: NOT_RUN
physical_io: NOT_RUN
security_testing: NOT_RUN
cryptanalysis: NOT_RUN
actual_graphs:
  A:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-target-speed-258/facts-and-boundaries.yaml
    version: EXEC-118 作者冻结
    blob: 9b314b0336a5
    sha256_short12: 6385403f237b
    key: 实际有向格及载荷
    used_at: 按行回读取相同作者冻结图
    lines:
    - 241
    - 480
    byte_range:
    - 22930
    - 225670
    five:
    - 202740
    - 240
    - 0
    - 0
    - 8d16cadf71b9
  B:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-target-speed-258/kernel-pcie-link-target-speed-paths.dot
    version: EXEC-118 作者冻结
    blob: 1e4787b3770e
    sha256_short12: 1db96f2c8901
    key: 实际有向格及载荷
    used_at: 按行回读取相同作者冻结图
    lines:
    - 556
    - 795
    byte_range:
    - 54732
    - 303140
    five:
    - 248408
    - 240
    - 0
    - 0
    - b90e49455746
deferred_source:
  path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-target-speed-258/deferred-findings.yaml
  version: EXEC-118 作者冻结
  blob: 2d9e4ed4b6ea
  sha256_short12: b241b6342c11
  key: 候选四数
  used_at: 本主表采用范围和延期提示
  lines:
  - 423
  - 431
  byte_range:
  - 37200
  - 37749
  five:
  - 549
  - 9
  - 0
  - 0
  - 7f4347b32a71
actual_assumption:
  path: agent-workspace/lead/MYOS2-LEAD-002/328-kernel-pcie-link-target-speed-contract.md
  ref: refs/heads/agent/MYOS2-LEAD-002
  version_short12: 9d7768a63e9a
  blob: 0736506c3bf9
  key: 合同普通值和槽序
  used_at: 20例与双图关系
  lines:
  - 259
  - 311
  byte_range:
  - 25507
  - 33005
  five:
  - 7498
  - 53
  - 0
  - 0
  - 3780eeb7a943
direct_source_predicates:
  Q01:
    path: mykernel/include/uapi/asm-generic/pci_regs.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: c94ea649681d
    key: PCI_CAP_LIST_ID
    used_at: 固定源码宏定义
    lines:
    - 209
    - 209
    byte_range:
    - 9420
    - 9468
    five:
    - 48
    - 1
    - 0
    - 4
    - 9912d3d9e0af
  Q02:
    path: mykernel/include/uapi/asm-generic/pci_regs.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: c94ea649681d
    key: PCI_CAP_ID_EXP
    used_at: 固定源码宏定义
    lines:
    - 225
    - 225
    byte_range:
    - 10348
    - 10397
    five:
    - 49
    - 1
    - 0
    - 4
    - 95506c036354
  Q03:
    path: mykernel/include/uapi/asm-generic/pci_regs.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: c94ea649681d
    key: PCI_EXP_FLAGS
    used_at: 固定源码宏定义
    lines:
    - 473
    - 473
    byte_range:
    - 23092
    - 23149
    five:
    - 57
    - 1
    - 0
    - 4
    - 3b0803b3e564
  Q04:
    path: mykernel/include/uapi/asm-generic/pci_regs.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: c94ea649681d
    key: PCI_EXP_FLAGS_VERS
    used_at: 固定源码宏定义
    lines:
    - 474
    - 474
    byte_range:
    - 23149
    - 23210
    five:
    - 61
    - 1
    - 0
    - 3
    - 710b8e200c3d
  Q05:
    path: mykernel/include/uapi/asm-generic/pci_regs.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: c94ea649681d
    key: PCI_EXP_FLAGS_TYPE
    used_at: 固定源码宏定义
    lines:
    - 475
    - 475
    byte_range:
    - 23210
    - 23269
    five:
    - 59
    - 1
    - 0
    - 3
    - a60142073d6f
  Q06:
    path: mykernel/include/uapi/asm-generic/pci_regs.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: c94ea649681d
    key: PCI_EXP_TYPE_ENDPOINT
    used_at: 固定源码宏定义
    lines:
    - 476
    - 476
    byte_range:
    - 23269
    - 23332
    five:
    - 63
    - 1
    - 0
    - 3
    - 7a77ca1d25c7
  Q07:
    path: mykernel/include/uapi/asm-generic/pci_regs.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: c94ea649681d
    key: PCI_EXP_TYPE_LEG_END
    used_at: 固定源码宏定义
    lines:
    - 477
    - 477
    byte_range:
    - 23332
    - 23393
    five:
    - 61
    - 1
    - 0
    - 3
    - c50faf8dd25b
  Q08:
    path: mykernel/include/uapi/asm-generic/pci_regs.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: c94ea649681d
    key: PCI_EXP_TYPE_ROOT_PORT
    used_at: 固定源码宏定义
    lines:
    - 478
    - 478
    byte_range:
    - 23393
    - 23449
    five:
    - 56
    - 1
    - 0
    - 2
    - 213566dcd5fa
  Q09:
    path: mykernel/include/uapi/asm-generic/pci_regs.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: c94ea649681d
    key: PCI_EXP_TYPE_UPSTREAM
    used_at: 固定源码宏定义
    lines:
    - 479
    - 479
    byte_range:
    - 23449
    - 23509
    five:
    - 60
    - 1
    - 0
    - 3
    - a307bf0a2500
  Q10:
    path: mykernel/include/uapi/asm-generic/pci_regs.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: c94ea649681d
    key: PCI_EXP_TYPE_DOWNSTREAM
    used_at: 固定源码宏定义
    lines:
    - 480
    - 480
    byte_range:
    - 23509
    - 23571
    five:
    - 62
    - 1
    - 0
    - 2
    - ee81af21f70c
  Q11:
    path: mykernel/include/uapi/asm-generic/pci_regs.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: c94ea649681d
    key: PCI_EXP_TYPE_PCI_BRIDGE
    used_at: 固定源码宏定义
    lines:
    - 481
    - 481
    byte_range:
    - 23571
    - 23642
    five:
    - 71
    - 1
    - 0
    - 2
    - e9a4df3f9761
  Q12:
    path: mykernel/include/uapi/asm-generic/pci_regs.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: c94ea649681d
    key: PCI_EXP_TYPE_PCIE_BRIDGE
    used_at: 固定源码宏定义
    lines:
    - 482
    - 482
    byte_range:
    - 23642
    - 23713
    five:
    - 71
    - 1
    - 0
    - 2
    - 4837b275734a
  Q13:
    path: mykernel/include/uapi/asm-generic/pci_regs.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: c94ea649681d
    key: PCI_EXP_TYPE_RC_END
    used_at: 固定源码宏定义
    lines:
    - 483
    - 483
    byte_range:
    - 23713
    - 23790
    five:
    - 77
    - 1
    - 0
    - 3
    - 1d9d765fb14a
  Q15:
    path: mykernel/include/uapi/asm-generic/pci_regs.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: c94ea649681d
    key: PCI_EXP_LNKSTA
    used_at: 固定源码宏定义
    lines:
    - 565
    - 565
    byte_range:
    - 29293
    - 29341
    five:
    - 48
    - 1
    - 0
    - 4
    - dd2d33f9526d
  Q16:
    path: mykernel/include/uapi/asm-generic/pci_regs.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: c94ea649681d
    key: PCI_EXP_LNKSTA_CLS
    used_at: 固定源码宏定义
    lines:
    - 566
    - 566
    byte_range:
    - 29341
    - 29402
    five:
    - 61
    - 1
    - 0
    - 3
    - 085ac78efdee
  Q17:
    path: mykernel/include/uapi/asm-generic/pci_regs.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: c94ea649681d
    key: PCI_EXP_LNKSTA_CLS_2_5GB
    used_at: 固定源码宏定义
    lines:
    - 567
    - 567
    byte_range:
    - 29402
    - 29477
    five:
    - 75
    - 1
    - 0
    - 1
    - 6e371b5f4416
  Q18:
    path: mykernel/include/uapi/asm-generic/pci_regs.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: c94ea649681d
    key: PCI_EXP_LNKSTA_CLS_5_0GB
    used_at: 固定源码宏定义
    lines:
    - 568
    - 568
    byte_range:
    - 29477
    - 29552
    five:
    - 75
    - 1
    - 0
    - 1
    - cc83f119d6e6
  Q19:
    path: mykernel/include/uapi/asm-generic/pci_regs.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: c94ea649681d
    key: PCI_EXP_LNKSTA_CLS_8_0GB
    used_at: 固定源码宏定义
    lines:
    - 569
    - 569
    byte_range:
    - 29552
    - 29627
    five:
    - 75
    - 1
    - 0
    - 1
    - ff4d2213cb60
  Q20:
    path: mykernel/include/uapi/asm-generic/pci_regs.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: c94ea649681d
    key: PCI_EXP_LNKSTA_CLS_16_0GB
    used_at: 固定源码宏定义
    lines:
    - 570
    - 570
    byte_range:
    - 29627
    - 29704
    five:
    - 77
    - 1
    - 0
    - 1
    - 124aecb39ba7
  Q21:
    path: mykernel/include/uapi/asm-generic/pci_regs.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: c94ea649681d
    key: PCI_EXP_LNKSTA_CLS_32_0GB
    used_at: 固定源码宏定义
    lines:
    - 571
    - 571
    byte_range:
    - 29704
    - 29781
    five:
    - 77
    - 1
    - 0
    - 1
    - f36172af6558
  Q22:
    path: mykernel/include/uapi/asm-generic/pci_regs.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: c94ea649681d
    key: PCI_EXP_LNKSTA_CLS_64_0GB
    used_at: 固定源码宏定义
    lines:
    - 572
    - 572
    byte_range:
    - 29781
    - 29858
    five:
    - 77
    - 1
    - 0
    - 1
    - 0e4c8f68d094
  Q23:
    path: mykernel/include/uapi/asm-generic/pci_regs.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: c94ea649681d
    key: PCI_EXP_LNKCAP2
    used_at: 固定源码宏定义
    lines:
    - 676
    - 676
    byte_range:
    - 36880
    - 36937
    five:
    - 57
    - 1
    - 0
    - 4
    - ead52d68bac5
  Q24:
    path: mykernel/include/uapi/asm-generic/pci_regs.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: c94ea649681d
    key: PCI_EXP_LNKCAP2_SLS_2_5GB
    used_at: 固定源码宏定义
    lines:
    - 677
    - 677
    byte_range:
    - 36937
    - 37014
    five:
    - 77
    - 1
    - 0
    - 2
    - fbbe4b0de16f
  Q25:
    path: mykernel/include/uapi/asm-generic/pci_regs.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: c94ea649681d
    key: PCI_EXP_LNKCAP2_SLS_5_0GB
    used_at: 固定源码宏定义
    lines:
    - 678
    - 678
    byte_range:
    - 37014
    - 37089
    five:
    - 75
    - 1
    - 0
    - 2
    - eeb8c38e2060
  Q26:
    path: mykernel/include/uapi/asm-generic/pci_regs.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: c94ea649681d
    key: PCI_EXP_LNKCAP2_SLS_8_0GB
    used_at: 固定源码宏定义
    lines:
    - 679
    - 679
    byte_range:
    - 37089
    - 37164
    five:
    - 75
    - 1
    - 0
    - 2
    - 5fe19e8b4f7f
  Q27:
    path: mykernel/include/uapi/asm-generic/pci_regs.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: c94ea649681d
    key: PCI_EXP_LNKCAP2_SLS_16_0GB
    used_at: 固定源码宏定义
    lines:
    - 680
    - 680
    byte_range:
    - 37164
    - 37241
    five:
    - 77
    - 1
    - 0
    - 2
    - 29421e33a50d
  Q28:
    path: mykernel/include/uapi/asm-generic/pci_regs.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: c94ea649681d
    key: PCI_EXP_LNKCAP2_SLS_32_0GB
    used_at: 固定源码宏定义
    lines:
    - 681
    - 681
    byte_range:
    - 37241
    - 37318
    five:
    - 77
    - 1
    - 0
    - 2
    - 193b66c776ce
  Q29:
    path: mykernel/include/uapi/asm-generic/pci_regs.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: c94ea649681d
    key: PCI_EXP_LNKCAP2_SLS_64_0GB
    used_at: 固定源码宏定义
    lines:
    - 682
    - 682
    byte_range:
    - 37318
    - 37395
    five:
    - 77
    - 1
    - 0
    - 2
    - 0b64e36f850c
  Q30:
    path: mykernel/include/uapi/asm-generic/pci_regs.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: c94ea649681d
    key: PCI_EXP_LNKCTL2
    used_at: 固定源码宏定义
    lines:
    - 684
    - 684
    byte_range:
    - 37468
    - 37520
    five:
    - 52
    - 1
    - 0
    - 4
    - 2904d312d8e6
  Q31:
    path: mykernel/include/uapi/asm-generic/pci_regs.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: c94ea649681d
    key: PCI_EXP_LNKCTL2_TLS
    used_at: 固定源码宏定义
    lines:
    - 685
    - 685
    byte_range:
    - 37520
    - 37558
    five:
    - 38
    - 1
    - 0
    - 3
    - 563408dad139
  Q32:
    path: mykernel/include/uapi/asm-generic/pci_regs.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: c94ea649681d
    key: PCI_EXP_LNKCTL2_TLS_2_5GT
    used_at: 固定源码宏定义
    lines:
    - 686
    - 686
    byte_range:
    - 37558
    - 37631
    five:
    - 73
    - 1
    - 0
    - 2
    - d6491b82a573
  Q33:
    path: mykernel/include/uapi/asm-generic/pci_regs.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: c94ea649681d
    key: PCI_EXP_LNKCTL2_TLS_5_0GT
    used_at: 固定源码宏定义
    lines:
    - 687
    - 687
    byte_range:
    - 37631
    - 37702
    five:
    - 71
    - 1
    - 0
    - 2
    - 0bdad0f4407e
  Q34:
    path: mykernel/include/uapi/asm-generic/pci_regs.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: c94ea649681d
    key: PCI_EXP_LNKCTL2_TLS_8_0GT
    used_at: 固定源码宏定义
    lines:
    - 688
    - 688
    byte_range:
    - 37702
    - 37773
    five:
    - 71
    - 1
    - 0
    - 2
    - 7fe514ce4905
  Q35:
    path: mykernel/include/uapi/asm-generic/pci_regs.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: c94ea649681d
    key: PCI_EXP_LNKCTL2_TLS_16_0GT
    used_at: 固定源码宏定义
    lines:
    - 689
    - 689
    byte_range:
    - 37773
    - 37846
    five:
    - 73
    - 1
    - 0
    - 2
    - 29db5faf8228
  Q36:
    path: mykernel/include/uapi/asm-generic/pci_regs.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: c94ea649681d
    key: PCI_EXP_LNKCTL2_TLS_32_0GT
    used_at: 固定源码宏定义
    lines:
    - 690
    - 690
    byte_range:
    - 37846
    - 37919
    five:
    - 73
    - 1
    - 0
    - 2
    - 872ba8366c49
  Q37:
    path: mykernel/include/uapi/asm-generic/pci_regs.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: c94ea649681d
    key: PCI_EXP_LNKCTL2_TLS_64_0GT
    used_at: 固定源码宏定义
    lines:
    - 691
    - 691
    byte_range:
    - 37919
    - 37992
    five:
    - 73
    - 1
    - 0
    - 2
    - fa303a59d487
  Q38:
    path: mykernel/include/uapi/asm-generic/pci_regs.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: c94ea649681d
    key: PCI_EXP_LNKCTL2_ENTER_COMP
    used_at: 固定源码宏定义
    lines:
    - 692
    - 692
    byte_range:
    - 37992
    - 38059
    five:
    - 67
    - 1
    - 0
    - 2
    - 5ecfb7413a29
  Q39:
    path: mykernel/include/uapi/asm-generic/pci_regs.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: c94ea649681d
    key: PCI_EXP_LNKCTL2_TX_MARGIN
    used_at: 固定源码宏定义
    lines:
    - 693
    - 693
    byte_range:
    - 38059
    - 38124
    five:
    - 65
    - 1
    - 0
    - 2
    - 6e1f44ff6c74
  Q40:
    path: mykernel/include/uapi/asm-generic/pci_regs.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: c94ea649681d
    key: PCI_EXP_LNKCTL2_HASD
    used_at: 固定源码宏定义
    lines:
    - 694
    - 694
    byte_range:
    - 38124
    - 38197
    five:
    - 73
    - 1
    - 0
    - 3
    - 5c8ee480ee37
  Q41:
    path: mykernel/include/uapi/asm-generic/pci_regs.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: c94ea649681d
    key: PCI_EXP_LNKSTA2
    used_at: 固定源码宏定义
    lines:
    - 695
    - 695
    byte_range:
    - 38197
    - 38248
    five:
    - 51
    - 1
    - 0
    - 4
    - 96476ce809a4
  Q42:
    path: mykernel/include/uapi/asm-generic/pci_regs.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: c94ea649681d
    key: PCI_EXP_LNKSTA2_FLIT
    used_at: 固定源码宏定义
    lines:
    - 696
    - 696
    byte_range:
    - 38248
    - 38310
    five:
    - 62
    - 1
    - 0
    - 3
    - c59a3965e7b9
  O01:
    path: mykernel/include/linux/kernel/asm-generic/int-ll64.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 101d49bbd30f
    key: O01
    used_at: 普通原文定位
    lines:
    - 11
    - 11
    byte_range:
    - 225
    - 264
    five:
    - 39
    - 1
    - 0
    - 0
    - 2074b91d0f6e
  O02:
    path: mykernel/include/linux/kernel/asm-generic/int-ll64.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 101d49bbd30f
    key: O02
    used_at: 普通原文定位
    lines:
    - 13
    - 19
    byte_range:
    - 265
    - 409
    five:
    - 144
    - 7
    - 0
    - 19
    - 32898b06262b
  O03:
    path: mykernel/include/uapi/asm-generic/int-ll64.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 14802a5ae5f4
    key: O03
    used_at: 普通原文定位
    lines:
    - 14
    - 14
    byte_range:
    - 296
    - 318
    five:
    - 22
    - 1
    - 0
    - 1
    - 740c8ad71275
  O04:
    path: mykernel/include/uapi/asm-generic/int-ll64.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 14802a5ae5f4
    key: O04
    used_at: 普通原文定位
    lines:
    - 20
    - 27
    byte_range:
    - 442
    - 624
    five:
    - 182
    - 8
    - 0
    - 20
    - 54017a85a9cc
comparison_counts:
- 480
- 366
- 114
- 366
sample:
- 96
- 66
- 30
- 66
---

# PCIe 链路目标速率、支持向量和当前状态

目标码来自控制字 T，当前速率码来自状态字 S。支持集合 K 回答同端的一个具名速率位是否置位，Z 的 Flit 位独立于目标控制读取。C05 的 S 指 16 GT/s、T 指 32 GT/s、K 的 32 GT/s 位为假，同时 Z 的 Flit 位为真。这里的原字属于同一个普通给定视图。

## 读序和类型

先核能力 ID，取得 F 后分别判断普通链路状态和第二代寄存器。后者是 LINK 且版本大于 1 的布尔门。对每个允许的槽分别核独占区间 N、再核原字是否给定。K、T、Z 互不代取。S 的读门用 LINK 且版本至少 1。F/S/T/Z 为 u16，ID 为 u8，K 为 u32。u16 的掩码表达式提升为 int，K 的投影为 unsigned int。前两控制位与 Flit 以 int 掩码结果的非零比较转为 bool。裕量值为 0 至 7 的 int 原码，物理刻度待证。GT/s 表示每秒十亿次传输。

C08 的 T=0 为已得但未命名，K 未给且 E11 不查 K。C09 两原码均为 15，同码为真，具名速率关系不可用。C11 保留当前值，C12 的二版门为已得的假。C15 缺 S 后仍可核目标集合，C17 缺 T 后仍可核 Flit。C19 在长度 0x30 处保留 K，C20 在长度 0x32 处取得 T，两案均缺 Z。头文件的 0x32 长度名保留原字，+0x32 起的两字节在本模型需要 N 至少 0x34。

## 每个普通值案

| 案 | ID／F | S 当前 | K 支持集合 | T 目标 | Z Flit | E11 成员 | E12 比较 | 每图有值 |
| --- | --- | --- | --- | --- | --- | --- | --- | ---: |
| C01 | 0x10／0x42 | int 1 · 2.5 GT/s | u32 0x2 · {2.5} GT/s · 其余位 0x0 | int 1 · 2.5 GT/s | u16 0x0 · 掩码 int 0x0 · Flit false | 集合成员布尔 true · 掩码 0x2 | 同码 true · EQUAL | 12 |
| C02 | 0x10／0x2 | int 2 · 5 GT/s | u32 0x6 · {2.5, 5} GT/s · 其余位 0x0 | int 2 · 5 GT/s | u16 0x400 · 掩码 int 0x400 · Flit true | 集合成员布尔 true · 掩码 0x4 | 同码 true · EQUAL | 12 |
| C03 | 0x10／0x52 | int 3 · 8 GT/s | u32 0x4a · {2.5, 8, 64} GT/s · 其余位 0x0 | int 3 · 8 GT/s | u16 0x401 · 掩码 int 0x400 · Flit true | 集合成员布尔 true · 掩码 0x8 | 同码 true · EQUAL | 12 |
| C04 | 0x10／0x62 | int 3 · 8 GT/s | u32 0x152 · {2.5, 16, 64} GT/s · 其余位 0x100 | int 4 · 16 GT/s | u16 0x0 · 掩码 int 0x0 · Flit false | 集合成员布尔 true · 掩码 0x10 | 同码 false · LOW | 12 |
| C05 | 0x10／0x42 | int 4 · 16 GT/s | u32 0x54 · {5, 16, 64} GT/s · 其余位 0x0 | int 5 · 32 GT/s | u16 0x401 · 掩码 int 0x400 · Flit true | 集合成员布尔 false · 掩码 0x20 | 同码 false · LOW | 12 |
| C06 | 0x10／0x12 | int 6 · 64 GT/s | u32 0x7e · {2.5, 5, 8, 16, 32, 64} GT/s · 其余位 0x0 | int 6 · 64 GT/s | u16 0x4 · 掩码 int 0x0 · Flit false | 集合成员布尔 true · 掩码 0x40 | 同码 true · EQUAL | 12 |
| C07 | 0x10／0x42 | int 3 · 8 GT/s | u32 0x0 · {} GT/s · 其余位 0x0 | int 6 · 64 GT/s | u16 0x400 · 掩码 int 0x400 · Flit true | 集合成员布尔 false · 掩码 0x40 | 同码 false · LOW | 12 |
| C08 | 0x10／0x42 | int 0 · 未命名 | 缺 · VALUE_ABSENT | int 0 · 未命名 | u16 0x0 · 掩码 int 0x0 · Flit false | 目标原码 0 未列，未访 K | 同码 true · UNNAMED_CURRENT_OR_TARGET | 11 |
| C09 | 0x10／0x72 | int 15 · 未命名 | u32 0x80000142 · {2.5, 64} GT/s · 其余位 0x80000100 | int 15 · 未命名 | u16 0xffff · 掩码 int 0x400 · Flit true | 目标原码 15 未列，未访 K | 同码 true · UNNAMED_CURRENT_OR_TARGET | 12 |
| C10 | 0x10／0x82 | int 1 · 2.5 GT/s | u32 0x2 · {2.5} GT/s · 其余位 0x0 | int 6 · 64 GT/s | u16 0x0 · 掩码 int 0x0 · Flit false | 集合成员布尔 false · 掩码 0x40 | 同码 false · LOW | 12 |
| C11 | 0x10／0x41 | int 3 · 8 GT/s | 缺 · VERSION_NOT_GT_1 | 缺 · VERSION_NOT_GT_1 | 缺 · VERSION_NOT_GT_1 | 缺 · VERSION_NOT_GT_1 | 缺 · VERSION_NOT_GT_1 | 5 |
| C12 | 0x10／0x92 | 缺 · NON_LINK_ROLE | 缺 · NON_LINK_ROLE | 缺 · NON_LINK_ROLE | 缺 · NON_LINK_ROLE | 缺 · NON_LINK_ROLE | 缺 · NON_LINK_ROLE | 3 |
| C13 | 0x7／∅ | 缺 · ID_OTHER | 缺 · ID_OTHER | 缺 · ID_OTHER | 缺 · ID_OTHER | 缺 · ID_OTHER | 缺 · ID_OTHER | 1 |
| C14 | 0x10／∅ | 缺 · VALUE_ABSENT | 缺 · VALUE_ABSENT | 缺 · VALUE_ABSENT | 缺 · VALUE_ABSENT | 缺 · VALUE_ABSENT | 缺 · VALUE_ABSENT | 1 |
| C15 | 0x10／0x42 | 缺 · VALUE_ABSENT | u32 0x10 · {16} GT/s · 其余位 0x0 | int 4 · 16 GT/s | u16 0x400 · 掩码 int 0x400 · Flit true | 集合成员布尔 true · 掩码 0x10 | 缺 · VALUE_ABSENT | 9 |
| C16 | 0x10／0x43 | int 2 · 5 GT/s | 缺 · VALUE_ABSENT | int 2 · 5 GT/s | u16 0x0 · 掩码 int 0x0 · Flit false | 缺 · VALUE_ABSENT | 同码 true · EQUAL | 10 |
| C17 | 0x10／0x42 | int 5 · 32 GT/s | u32 0x60 · {32, 64} GT/s · 其余位 0x0 | 缺 · VALUE_ABSENT | u16 0x400 · 掩码 int 0x400 · Flit true | 缺 · VALUE_ABSENT | 缺 · VALUE_ABSENT | 7 |
| C18 | 0x10／0x42 | int 5 · 32 GT/s | u32 0x20 · {32} GT/s · 其余位 0x0 | int 5 · 32 GT/s | 缺 · VALUE_ABSENT | 集合成员布尔 true · 掩码 0x20 | 同码 true · EQUAL | 11 |
| C19 | 0x10／0x42 | int 2 · 5 GT/s | u32 0x40 · {64} GT/s · 其余位 0x0 | 缺 · LENGTH | 缺 · LENGTH | 缺 · LENGTH | 缺 · LENGTH | 6 |
| C20 | 0x10／0x42 | int 2 · 5 GT/s | u32 0x40 · {64} GT/s · 其余位 0x0 | int 6 · 64 GT/s | 缺 · LENGTH | 集合成员布尔 true · 掩码 0x40 | 同码 false · LOW | 11 |


## 逐案逐边的实际出处

表中坐标是本件实际重开的两侧成品。取数与首停传播由各自原键自证。正式宏窗和普通原文见证据件。A、B 的 `direct_sources` 与 `background_sources` 分列。三版源注释、探针与长度定义不计运行支持。

| 案／边 | 带类型的主结果或首因 | A 原载荷 | B 原载荷 | 本格直接源槽 |
| --- | --- | --- | --- | --- |
| C01/E01 | u8 0x10 MATCH | C01.A.identity L241 [22943,23817) 06f34fb7cda2 | b01_identity L556 [54796,55828) ffac7e668f8d | Q01, O01, O02, O03, O04, Q02 |
| C01/E02 | u16 0x42 · v2/role 4 | C01.A.header L242 [23831,24890) 4757b7d7a3f4 | b01_header L557 [55897,57144) b7210e22d06a | Q03, O01, O02, O03, O04, Q04, Q05, Q08 |
| C01/E03 | u16 0x11 · +0x12 | C01.A.status L243 [24904,25738) d8533da626f9 | b01_status L558 [57211,58191) b5660a81f5b4 | Q15, O01, O02, O03, O04 |
| C01/E04 | int 1 · 2.5 GT/s | C01.A.current L244 [25752,26345) f17e03d1caf0 | b01_current L559 [58259,58952) ca79159cd4ea | Q16, Q17 |
| C01/E05 | bool true | C01.A.v2_gate L245 [26359,26893) 60a4c42675a0 | b01_v2_gate L560 [59020,59636) a8aaed799a9c | 合同门或前项结果 |
| C01/E06 | u32 0x2 · {2.5} GT/s · 其余位 0x0 | C01.A.advertised L246 [26907,28667) 172e123558d4 | b01_advertised L561 [59708,61792) 5303bee7ed93 | Q23, O01, O02, O03, O04, Q24, Q25, Q26, Q27, Q28, Q29 |
| C01/E07 | u16 0x1 · +0x30 | C01.A.control L247 [28681,29525) f10104a890d7 | b01_control L562 [61861,62855) ae85987d6bec | Q30, O01, O02, O03, O04 |
| C01/E08 | int 1 · 2.5 GT/s | C01.A.target L248 [29539,30129) d649fab28a84 | b01_target L563 [62923,63613) 4b4a8592c831 | Q31, Q32 |
| C01/E09 | 布尔 HASD false、ENTER_COMP false，TX_MARGIN 原码 int 0 | C01.A.control_fields L249 [30143,31015) 0ea7ab81c790 | b01_control_fields L564 [63689,64681) 00305f032aec | Q40, Q38, Q39 |
| C01/E10 | u16 0x0 · 掩码 int 0x0 · Flit false | C01.A.flit L250 [31029,32001) 12ed38e68605 | b01_flit L565 [64747,65893) 676c2b28cb04 | Q41, O01, O02, O03, O04, Q42 |
| C01/E11 | 集合成员布尔 true · 掩码 0x2 | C01.A.membership L251 [32015,32799) f524af0cdb5c | b01_membership L566 [65964,66866) 8b4adba70c41 | Q24 |
| C01/E12 | 同码 true · EQUAL | C01.A.comparison L252 [32813,33763) 6b80b3c8e2d8 | b01_comparison L567 [66937,68023) 44867a5ad214 | 合同门或前项结果 |
| C02/E01 | u8 0x10 MATCH | C02.A.identity L253 [33777,34654) e187b4820ed0 | b02_identity L568 [68090,69125) 1fe547463c5b | Q01, O01, O02, O03, O04, Q02 |
| C02/E02 | u16 0x2 · v2/role 0 | C02.A.header L254 [34668,35728) 7308ff1e18d4 | b02_header L569 [69194,70442) 33fbcc36eecb | Q03, O01, O02, O03, O04, Q04, Q05, Q06 |
| C02/E03 | u16 0x22 · +0x12 | C02.A.status L255 [35742,36579) 30b8feacfab9 | b02_status L570 [70509,71492) 3ffbf169a71a | Q15, O01, O02, O03, O04 |
| C02/E04 | int 2 · 5 GT/s | C02.A.current L256 [36593,37182) 65b821353724 | b02_current L571 [71560,72249) 579eb4c62799 | Q16, Q18 |
| C02/E05 | bool true | C02.A.v2_gate L257 [37196,37730) 4de39cce8584 | b02_v2_gate L572 [72317,72933) a624c822c143 | 合同门或前项结果 |
| C02/E06 | u32 0x6 · {2.5, 5} GT/s · 其余位 0x0 | C02.A.advertised L258 [37744,39510) 333dd4091c06 | b02_advertised L573 [73005,75099) 01102ff98c1e | Q23, O01, O02, O03, O04, Q24, Q25, Q26, Q27, Q28, Q29 |
| C02/E07 | u16 0x12 · +0x30 | C02.A.control L259 [39524,40370) 238e2f7f2f16 | b02_control L574 [75168,76164) 361d86034df5 | Q30, O01, O02, O03, O04 |
| C02/E08 | int 2 · 5 GT/s | C02.A.target L260 [40384,40970) 8617b0b5b404 | b02_target L575 [76232,76918) 2bb18fe11d08 | Q31, Q33 |
| C02/E09 | 布尔 HASD false、ENTER_COMP true，TX_MARGIN 原码 int 0 | C02.A.control_fields L261 [40984,41856) 21984b82fc14 | b02_control_fields L576 [76994,77986) bb6001cd09f9 | Q40, Q38, Q39 |
| C02/E10 | u16 0x400 · 掩码 int 0x400 · Flit true | C02.A.flit L262 [41870,42854) cc2773c85e2b | b02_flit L577 [78052,79210) 2de9bc553700 | Q41, O01, O02, O03, O04, Q42 |
| C02/E11 | 集合成员布尔 true · 掩码 0x4 | C02.A.membership L263 [42868,43648) adbe0b4c0f0c | b02_membership L578 [79281,80179) 95d98c69c9c8 | Q25 |
| C02/E12 | 同码 true · EQUAL | C02.A.comparison L264 [43662,44604) 2791a99824f0 | b02_comparison L579 [80250,81328) de6a90f973a6 | 合同门或前项结果 |
| C03/E01 | u8 0x10 MATCH | C03.A.identity L265 [44618,45492) 556891278176 | b03_identity L580 [81395,82427) 034ba58e697d | Q01, O01, O02, O03, O04, Q02 |
| C03/E02 | u16 0x52 · v2/role 5 | C03.A.header L266 [45506,46565) 5ab25912ffe2 | b03_header L581 [82496,83743) c8f58bb50aa6 | Q03, O01, O02, O03, O04, Q04, Q05, Q09 |
| C03/E03 | u16 0x43 · +0x12 | C03.A.status L267 [46579,47413) 88072276be99 | b03_status L582 [83810,84790) 3ba3674b8f87 | Q15, O01, O02, O03, O04 |
| C03/E04 | int 3 · 8 GT/s | C03.A.current L268 [47427,48016) 251e67f882b9 | b03_current L583 [84858,85547) 90589e2c707f | Q16, Q19 |
| C03/E05 | bool true | C03.A.v2_gate L269 [48030,48564) 1b67e97b51df | b03_v2_gate L584 [85615,86231) aa77062daa35 | 合同门或前项结果 |
| C03/E06 | u32 0x4a · {2.5, 8, 64} GT/s · 其余位 0x0 | C03.A.advertised L270 [48578,50357) e2c6ad71ad52 | b03_advertised L585 [86303,88414) cda7889b89e1 | Q23, O01, O02, O03, O04, Q24, Q25, Q26, Q27, Q28, Q29 |
| C03/E07 | u16 0xa3 · +0x30 | C03.A.control L271 [50371,51219) 2f94d6eeead3 | b03_control L586 [88483,89481) ccd4974e555d | Q30, O01, O02, O03, O04 |
| C03/E08 | int 3 · 8 GT/s | C03.A.target L272 [51233,51819) f62d0360221a | b03_target L587 [89549,90235) 26e9db91be1f | Q31, Q34 |
| C03/E09 | 布尔 HASD true、ENTER_COMP false，TX_MARGIN 原码 int 1 | C03.A.control_fields L273 [51833,52711) 3a92d5cf2493 | b03_control_fields L588 [90311,91309) 8aea96763105 | Q40, Q38, Q39 |
| C03/E10 | u16 0x401 · 掩码 int 0x400 · Flit true | C03.A.flit L274 [52725,53709) 826eb2f9a87d | b03_flit L589 [91375,92533) f93d3e9b9e46 | Q41, O01, O02, O03, O04, Q42 |
| C03/E11 | 集合成员布尔 true · 掩码 0x8 | C03.A.membership L275 [53723,54503) 539e2535c38d | b03_membership L590 [92604,93502) ad02b3029beb | Q26 |
| C03/E12 | 同码 true · EQUAL | C03.A.comparison L276 [54517,55459) 1e9374ff7c2f | b03_comparison L591 [93573,94651) 887454972c54 | 合同门或前项结果 |
| C04/E01 | u8 0x10 MATCH | C04.A.identity L277 [55473,56350) b46d82bcf21e | b04_identity L592 [94718,95753) be14f5b75bd6 | Q01, O01, O02, O03, O04, Q02 |
| C04/E02 | u16 0x62 · v2/role 6 | C04.A.header L278 [56364,57426) ffded169bbf5 | b04_header L593 [95822,97072) f5c95f8d7ce0 | Q03, O01, O02, O03, O04, Q04, Q05, Q10 |
| C04/E03 | u16 0x83 · +0x12 | C04.A.status L279 [57440,58279) fb3c95db1b80 | b04_status L594 [97139,98124) 0d98c8ed38ba | Q15, O01, O02, O03, O04 |
| C04/E04 | int 3 · 8 GT/s | C04.A.current L280 [58293,58882) 17b5431f74e2 | b04_current L595 [98192,98881) 1e11f88f963d | Q16, Q19 |
| C04/E05 | bool true | C04.A.v2_gate L281 [58896,59430) 02ca6f12565b | b04_v2_gate L596 [98949,99565) 116630d462e3 | 合同门或前项结果 |
| C04/E06 | u32 0x152 · {2.5, 16, 64} GT/s · 其余位 0x100 | C04.A.advertised L282 [59444,61236) 712e27c993b8 | b04_advertised L597 [99637,101761) 966f5e3a11bd | Q23, O01, O02, O03, O04, Q24, Q25, Q26, Q27, Q28, Q29 |
| C04/E07 | u16 0x124 · +0x30 | C04.A.control L283 [61250,62098) 07101319ef7d | b04_control L598 [101830,102828) 2676befe5b83 | Q30, O01, O02, O03, O04 |
| C04/E08 | int 4 · 16 GT/s | C04.A.target L284 [62112,62700) 84f9b01c8eb6 | b04_target L599 [102896,103584) 850a9c66edfe | Q31, Q35 |
| C04/E09 | 布尔 HASD true、ENTER_COMP false，TX_MARGIN 原码 int 2 | C04.A.control_fields L285 [62714,63592) 380cadba6b33 | b04_control_fields L600 [103660,104658) 1ca5e0ccafa0 | Q40, Q38, Q39 |
| C04/E10 | u16 0x0 · 掩码 int 0x0 · Flit false | C04.A.flit L286 [63606,64578) 7f51314220ad | b04_flit L601 [104724,105870) 423f5a61c83d | Q41, O01, O02, O03, O04, Q42 |
| C04/E11 | 集合成员布尔 true · 掩码 0x10 | C04.A.membership L287 [64592,65378) d1209816b6cf | b04_membership L602 [105941,106845) 5632db8caaab | Q27 |
| C04/E12 | 同码 false · LOW | C04.A.comparison L288 [65392,66333) e756b4b75a84 | b04_comparison L603 [106916,107993) 99a46069418d | 合同门或前项结果 |
| C05/E01 | u8 0x10 MATCH | C05.A.identity L289 [66347,67221) abc9d300ba60 | b05_identity L604 [108060,109092) 52bc7817eb17 | Q01, O01, O02, O03, O04, Q02 |
| C05/E02 | u16 0x42 · v2/role 4 | C05.A.header L290 [67235,68294) f0f6ab39481f | b05_header L605 [109161,110408) 01df4d333a0d | Q03, O01, O02, O03, O04, Q04, Q05, Q08 |
| C05/E03 | u16 0x64 · +0x12 | C05.A.status L291 [68308,69144) c68780d3731c | b05_status L606 [110475,111457) bf8974d49271 | Q15, O01, O02, O03, O04 |
| C05/E04 | int 4 · 16 GT/s | C05.A.current L292 [69158,69749) e239a41a6deb | b05_current L607 [111525,112216) e075339799ce | Q16, Q20 |
| C05/E05 | bool true | C05.A.v2_gate L293 [69763,70297) bdf4daac3fd7 | b05_v2_gate L608 [112284,112900) 285cea69fac2 | 合同门或前项结果 |
| C05/E06 | u32 0x54 · {5, 16, 64} GT/s · 其余位 0x0 | C05.A.advertised L294 [70311,72091) 18c9d27de83b | b05_advertised L609 [112972,115084) 55e19afa4872 | Q23, O01, O02, O03, O04, Q24, Q25, Q26, Q27, Q28, Q29 |
| C05/E07 | u16 0x395 · +0x30 | C05.A.control L295 [72105,72953) 022b3449b58d | b05_control L610 [115153,116151) 601cd46c684a | Q30, O01, O02, O03, O04 |
| C05/E08 | int 5 · 32 GT/s | C05.A.target L296 [72967,73555) 9ab00f2eaa10 | b05_target L611 [116219,116907) e41ab1f7a591 | Q31, Q36 |
| C05/E09 | 布尔 HASD false、ENTER_COMP true，TX_MARGIN 原码 int 7 | C05.A.control_fields L297 [73569,74447) 529acedbe637 | b05_control_fields L612 [116983,117981) 6af9dd189064 | Q40, Q38, Q39 |
| C05/E10 | u16 0x401 · 掩码 int 0x400 · Flit true | C05.A.flit L298 [74461,75445) 629a4b38096d | b05_flit L613 [118047,119205) 692b26094adb | Q41, O01, O02, O03, O04, Q42 |
| C05/E11 | 集合成员布尔 false · 掩码 0x20 | C05.A.membership L299 [75459,76246) cb43a43048b1 | b05_membership L614 [119276,120181) 40b839cee6ce | Q28 |
| C05/E12 | 同码 false · LOW | C05.A.comparison L300 [76260,77203) e3e28fd49a23 | b05_comparison L615 [120252,121331) 78092bb99cca | 合同门或前项结果 |
| C06/E01 | u8 0x10 MATCH | C06.A.identity L301 [77217,78094) 218c9ea5d4b2 | b06_identity L616 [121398,122433) bf0d2e3abb23 | Q01, O01, O02, O03, O04, Q02 |
| C06/E02 | u16 0x12 · v2/role 1 | C06.A.header L302 [78108,79170) 6a1cbf25267b | b06_header L617 [122502,123752) a2e3bd1fc9be | Q03, O01, O02, O03, O04, Q04, Q05, Q07 |
| C06/E03 | u16 0x86 · +0x12 | C06.A.status L303 [79184,80023) 353d6e52984b | b06_status L618 [123819,124804) c5fe80003118 | Q15, O01, O02, O03, O04 |
| C06/E04 | int 6 · 64 GT/s | C06.A.current L304 [80037,80628) ab279f80cc26 | b06_current L619 [124872,125563) cebe8acc891f | Q16, Q22 |
| C06/E05 | bool true | C06.A.v2_gate L305 [80642,81176) c74ce53bf7ed | b06_v2_gate L620 [125631,126247) 499d45be12f7 | 合同门或前项结果 |
| C06/E06 | u32 0x7e · {2.5, 5, 8, 16, 32, 64} GT/s · 其余位 0x0 | C06.A.advertised L306 [81190,82999) 1f6ac8eb2581 | b06_advertised L621 [126319,128472) e471f9e0f9d0 | Q23, O01, O02, O03, O04, Q24, Q25, Q26, Q27, Q28, Q29 |
| C06/E07 | u16 0x3b6 · +0x30 | C06.A.control L307 [83013,83861) dbf245d5edf7 | b06_control L622 [128541,129539) 08e43297967b | Q30, O01, O02, O03, O04 |
| C06/E08 | int 6 · 64 GT/s | C06.A.target L308 [83875,84463) 8a16c8d717f8 | b06_target L623 [129607,130295) 82f223ad9cf1 | Q31, Q37 |
| C06/E09 | 布尔 HASD true、ENTER_COMP true，TX_MARGIN 原码 int 7 | C06.A.control_fields L309 [84477,85355) ad6e03aeef37 | b06_control_fields L624 [130371,131369) 099f1b52d184 | Q40, Q38, Q39 |
| C06/E10 | u16 0x4 · 掩码 int 0x0 · Flit false | C06.A.flit L310 [85369,86341) 3ca14311a26b | b06_flit L625 [131435,132581) abaf18cdee52 | Q41, O01, O02, O03, O04, Q42 |
| C06/E11 | 集合成员布尔 true · 掩码 0x40 | C06.A.membership L311 [86355,87141) e57226f4939c | b06_membership L626 [132652,133556) 1e99469c23cf | Q29 |
| C06/E12 | 同码 true · EQUAL | C06.A.comparison L312 [87155,88101) 23f4710b4d3a | b06_comparison L627 [133627,134709) 897093a53ee9 | 合同门或前项结果 |
| C07/E01 | u8 0x10 MATCH | C07.A.identity L313 [88115,88989) 17acf43bd6ac | b07_identity L628 [134776,135808) ce79c8a3537e | Q01, O01, O02, O03, O04, Q02 |
| C07/E02 | u16 0x42 · v2/role 4 | C07.A.header L314 [89003,90062) f64e11235855 | b07_header L629 [135877,137124) 2c4e2149955c | Q03, O01, O02, O03, O04, Q04, Q05, Q08 |
| C07/E03 | u16 0x23 · +0x12 | C07.A.status L315 [90076,90913) abdf1a1d854f | b07_status L630 [137191,138174) 1b80c432c3ce | Q15, O01, O02, O03, O04 |
| C07/E04 | int 3 · 8 GT/s | C07.A.current L316 [90927,91516) eedb6c43dace | b07_current L631 [138242,138931) 54fee38cd547 | Q16, Q19 |
| C07/E05 | bool true | C07.A.v2_gate L317 [91530,92064) b8b726c376d4 | b07_v2_gate L632 [138999,139615) c4c872b95dd8 | 合同门或前项结果 |
| C07/E06 | u32 0x0 · {} GT/s · 其余位 0x0 | C07.A.advertised L318 [92078,93830) b85fa6238c99 | b07_advertised L633 [139687,141759) 0533a7b05774 | Q23, O01, O02, O03, O04, Q24, Q25, Q26, Q27, Q28, Q29 |
| C07/E07 | u16 0x6 · +0x30 | C07.A.control L319 [93844,94688) c81da967c941 | b07_control L634 [141828,142822) 47afedda9480 | Q30, O01, O02, O03, O04 |
| C07/E08 | int 6 · 64 GT/s | C07.A.target L320 [94702,95290) 6fb77c894eb9 | b07_target L635 [142890,143578) f86dc1ca4a5d | Q31, Q37 |
| C07/E09 | 布尔 HASD false、ENTER_COMP false，TX_MARGIN 原码 int 0 | C07.A.control_fields L321 [95304,96176) 6e777e36b482 | b07_control_fields L636 [143654,144646) cf1fb0b29867 | Q40, Q38, Q39 |
| C07/E10 | u16 0x400 · 掩码 int 0x400 · Flit true | C07.A.flit L322 [96190,97174) e5e6d213d579 | b07_flit L637 [144712,145870) b787164ec366 | Q41, O01, O02, O03, O04, Q42 |
| C07/E11 | 集合成员布尔 false · 掩码 0x40 | C07.A.membership L323 [97188,97975) 2e2c73933498 | b07_membership L638 [145941,146846) 92d4aa8d46bb | Q29 |
| C07/E12 | 同码 false · LOW | C07.A.comparison L324 [97989,98930) 4f4da71f8e5b | b07_comparison L639 [146917,147994) 6ad321985b7d | 合同门或前项结果 |
| C08/E01 | u8 0x10 MATCH | C08.A.identity L325 [98944,99821) 643d2e75dc9f | b08_identity L640 [148061,149096) 16ff7c064d74 | Q01, O01, O02, O03, O04, Q02 |
| C08/E02 | u16 0x42 · v2/role 4 | C08.A.header L326 [99835,100897) 10771f2e3000 | b08_header L641 [149165,150415) 4503e044309d | Q03, O01, O02, O03, O04, Q04, Q05, Q08 |
| C08/E03 | u16 0x0 · +0x12 | C08.A.status L327 [100911,101746) f4301a52228b | b08_status L642 [150482,151463) 52eaa87d4e20 | Q15, O01, O02, O03, O04 |
| C08/E04 | int 0 · 未命名 | C08.A.current L328 [101760,102343) 7fc2a59360ee | b08_current L643 [151531,152206) 18b2e1a747c8 | Q16 |
| C08/E05 | bool true | C08.A.v2_gate L329 [102357,102891) df95911cab57 | b08_v2_gate L644 [152274,152890) 3dd53bc8e7e9 | 合同门或前项结果 |
| C08/E06 | 缺 · VALUE_ABSENT | C08.A.advertised L330 [102905,103729) e9a11eed4688 | b08_advertised L645 [152962,153902) 579a9bb39dc1 | Q23 |
| C08/E07 | u16 0x0 · +0x30 | C08.A.control L331 [103743,104587) be99ca92bc7f | b08_control L646 [153971,154965) c0cb307b6d34 | Q30, O01, O02, O03, O04 |
| C08/E08 | int 0 · 未命名 | C08.A.target L332 [104601,105181) afa4bbd9ab1b | b08_target L647 [155033,155705) 567894e7f371 | Q31 |
| C08/E09 | 布尔 HASD false、ENTER_COMP false，TX_MARGIN 原码 int 0 | C08.A.control_fields L333 [105195,106067) 498339da0a8e | b08_control_fields L648 [155781,156773) f97b062a5c10 | Q40, Q38, Q39 |
| C08/E10 | u16 0x0 · 掩码 int 0x0 · Flit false | C08.A.flit L334 [106081,107053) 6e17c07ff57f | b08_flit L649 [156839,157985) 9cb44d0781fb | Q41, O01, O02, O03, O04, Q42 |
| C08/E11 | 目标原码 0 未列，未访 K | C08.A.membership L335 [107067,107802) dd76101ab278 | b08_membership L650 [158056,158891) 3564aea38e48 | 合同门或前项结果 |
| C08/E12 | 同码 true · UNNAMED_CURRENT_OR_TARGET | C08.A.comparison L336 [107816,108826) 6e70fde1026b | b08_comparison L651 [158962,160100) 3c2224b1fcb4 | 合同门或前项结果 |
| C09/E01 | u8 0x10 MATCH | C09.A.identity L337 [108840,109717) 922c73394b40 | b09_identity L652 [160167,161202) ed9113c6cf25 | Q01, O01, O02, O03, O04, Q02 |
| C09/E02 | u16 0x72 · v2/role 7 | C09.A.header L338 [109731,110795) 1a83db457bf7 | b09_header L653 [161271,162523) 1b2b4239bc80 | Q03, O01, O02, O03, O04, Q04, Q05, Q11 |
| C09/E03 | u16 0xf · +0x12 | C09.A.status L339 [110809,111646) d1afbdd70762 | b09_status L654 [162590,163573) 31f17c52482d | Q15, O01, O02, O03, O04 |
| C09/E04 | int 15 · 未命名 | C09.A.current L340 [111660,112246) e010b04324fb | b09_current L655 [163641,164319) 679bad9dc8ef | Q16 |
| C09/E05 | bool true | C09.A.v2_gate L341 [112260,112794) fcc58733bce5 | b09_v2_gate L656 [164387,165003) 8fc810d9b818 | 合同门或前项结果 |
| C09/E06 | u32 0x80000142 · {2.5, 64} GT/s · 其余位 0x80000100 | C09.A.advertised L342 [112808,114624) 919e006afc47 | b09_advertised L657 [165075,167219) 6f7c1e55f56a | Q23, O01, O02, O03, O04, Q24, Q25, Q26, Q27, Q28, Q29 |
| C09/E07 | u16 0x3af · +0x30 | C09.A.control L343 [114638,115486) 9063416d2a3c | b09_control L658 [167288,168286) 137d1b21d4c1 | Q30, O01, O02, O03, O04 |
| C09/E08 | int 15 · 未命名 | C09.A.target L344 [115500,116083) 4eaad1480957 | b09_target L659 [168354,169029) 1c5cd09df9f4 | Q31 |
| C09/E09 | 布尔 HASD true、ENTER_COMP false，TX_MARGIN 原码 int 7 | C09.A.control_fields L345 [116097,116975) aec665bf16f3 | b09_control_fields L660 [169105,170103) a805408305b0 | Q40, Q38, Q39 |
| C09/E10 | u16 0xffff · 掩码 int 0x400 · Flit true | C09.A.flit L346 [116989,117975) 7bec767ad20e | b09_flit L661 [170169,171329) ee3b42fe0244 | Q41, O01, O02, O03, O04, Q42 |
| C09/E11 | 目标原码 15 未列，未访 K | C09.A.membership L347 [117989,118726) 866ffd2d07a9 | b09_membership L662 [171400,172237) ab393265e647 | 合同门或前项结果 |
| C09/E12 | 同码 true · UNNAMED_CURRENT_OR_TARGET | C09.A.comparison L348 [118740,119754) 30ebc083fdeb | b09_comparison L663 [172308,173450) b4445b4b5528 | 合同门或前项结果 |
| C10/E01 | u8 0x10 MATCH | C10.A.identity L349 [119768,120642) 14476301499f | b10_identity L664 [173517,174549) 4764561cc016 | Q01, O01, O02, O03, O04, Q02 |
| C10/E02 | u16 0x82 · v2/role 8 | C10.A.header L350 [120656,121717) 3f9a6a784028 | b10_header L665 [174618,175867) 99a340900a6a | Q03, O01, O02, O03, O04, Q04, Q05, Q12 |
| C10/E03 | u16 0x1 · +0x12 | C10.A.status L351 [121731,122563) 6fa277677109 | b10_status L666 [175934,176912) 18dc172351fc | Q15, O01, O02, O03, O04 |
| C10/E04 | int 1 · 2.5 GT/s | C10.A.current L352 [122577,123170) d1dd1507669e | b10_current L667 [176980,177673) 2dcfe03b0f5c | Q16, Q17 |
| C10/E05 | bool true | C10.A.v2_gate L353 [123184,123718) 2891488a9137 | b10_v2_gate L668 [177741,178357) 940a5cd1c59f | 合同门或前项结果 |
| C10/E06 | u32 0x2 · {2.5} GT/s · 其余位 0x0 | C10.A.advertised L354 [123732,125492) 4e0c2918d3d7 | b10_advertised L669 [178429,180513) b4a6ac91e946 | Q23, O01, O02, O03, O04, Q24, Q25, Q26, Q27, Q28, Q29 |
| C10/E07 | u16 0x6 · +0x30 | C10.A.control L355 [125506,126350) 32fdfd28ec18 | b10_control L670 [180582,181576) 5c3064ebbe31 | Q30, O01, O02, O03, O04 |
| C10/E08 | int 6 · 64 GT/s | C10.A.target L356 [126364,126952) 5ff42546a571 | b10_target L671 [181644,182332) 271b0af47aea | Q31, Q37 |
| C10/E09 | 布尔 HASD false、ENTER_COMP false，TX_MARGIN 原码 int 0 | C10.A.control_fields L357 [126966,127838) 802dff76ac82 | b10_control_fields L672 [182408,183400) 65fb30cd77f0 | Q40, Q38, Q39 |
| C10/E10 | u16 0x0 · 掩码 int 0x0 · Flit false | C10.A.flit L358 [127852,128824) dc848a9a0b00 | b10_flit L673 [183466,184612) 959081c9ec57 | Q41, O01, O02, O03, O04, Q42 |
| C10/E11 | 集合成员布尔 false · 掩码 0x40 | C10.A.membership L359 [128838,129625) 88e9dc17b220 | b10_membership L674 [184683,185588) d16ab4d1ae6a | Q29 |
| C10/E12 | 同码 false · LOW | C10.A.comparison L360 [129639,130584) cc0a5f4fd144 | b10_comparison L675 [185659,186740) a0dc92329f21 | 合同门或前项结果 |
| C11/E01 | u8 0x10 MATCH | C11.A.identity L361 [130598,131472) 151be4d1fae6 | b11_identity L676 [186807,187839) 39392efc6163 | Q01, O01, O02, O03, O04, Q02 |
| C11/E02 | u16 0x41 · v1/role 4 | C11.A.header L362 [131486,132545) b2597b08eab8 | b11_header L677 [187908,189155) 8533aa5d37ff | Q03, O01, O02, O03, O04, Q04, Q05, Q08 |
| C11/E03 | u16 0x23 · +0x12 | C11.A.status L363 [132559,133393) dba26ba72708 | b11_status L678 [189222,190202) 9b2ad8a39e9c | Q15, O01, O02, O03, O04 |
| C11/E04 | int 3 · 8 GT/s | C11.A.current L364 [133407,133996) 485239e9b288 | b11_current L679 [190270,190959) 60ee69e5410f | Q16, Q19 |
| C11/E05 | bool false | C11.A.v2_gate L365 [134010,134575) d694b4586b7d | b11_v2_gate L680 [191027,191678) d883349e0477 | 合同门或前项结果 |
| C11/E06 | 缺 · VERSION_NOT_GT_1 | C11.A.advertised L366 [134589,135347) fb1b1afa695b | b11_advertised L681 [191750,192614) fd7a63e85f1d | 合同门或前项结果 |
| C11/E07 | 缺 · VERSION_NOT_GT_1 | C11.A.control L367 [135361,135970) dfab8b75323c | b11_control L682 [192683,193384) 9b9eab3c398d | 合同门或前项结果 |
| C11/E08 | 缺 · VERSION_NOT_GT_1 | C11.A.target L368 [135984,136494) dcfcca5f47e9 | b11_target L683 [193452,194030) 4cc301e47241 | 合同门或前项结果 |
| C11/E09 | 缺 · VERSION_NOT_GT_1 | C11.A.control_fields L369 [136508,137238) 58d63a77dc03 | b11_control_fields L684 [194106,194928) 9fb8bfd420ea | 合同门或前项结果 |
| C11/E10 | 缺 · VERSION_NOT_GT_1 | C11.A.flit L370 [137252,137934) 88b5dc8a8b8e | b11_flit L685 [194994,195780) c8a8dfed73c3 | 合同门或前项结果 |
| C11/E11 | 缺 · VERSION_NOT_GT_1 | C11.A.membership L371 [137948,138631) 7fd0a7f316c9 | b11_membership L686 [195851,196618) 939507ca23a0 | 合同门或前项结果 |
| C11/E12 | 缺 · VERSION_NOT_GT_1 | C11.A.comparison L372 [138645,139332) 5bb002d39ab5 | b11_comparison L687 [196689,197460) dfcc1b57f7ec | 合同门或前项结果 |
| C12/E01 | u8 0x10 MATCH | C12.A.identity L373 [139346,140223) 6bc65b2883cc | b12_identity L688 [197527,198562) 74f0459d21b4 | Q01, O01, O02, O03, O04, Q02 |
| C12/E02 | u16 0x92 · v2/role 9 | C12.A.header L374 [140237,141304) eda2f8e2262b | b12_header L689 [198631,199886) 3d69e917e699 | Q03, O01, O02, O03, O04, Q04, Q05, Q13 |
| C12/E03 | 缺 · NON_LINK_ROLE | C12.A.status L375 [141318,141934) 3984594095c4 | b12_status L690 [199953,200661) 5d30d1bd02f4 | 合同门或前项结果 |
| C12/E04 | 缺 · NON_LINK_ROLE | C12.A.current L376 [141948,142458) d0325850dacf | b12_current L691 [200729,201307) e6bc82d09cb9 | 合同门或前项结果 |
| C12/E05 | bool false | C12.A.v2_gate L377 [142472,143049) 54a0597adff4 | b12_v2_gate L692 [201375,202042) 3dc7870795e4 | 合同门或前项结果 |
| C12/E06 | 缺 · NON_LINK_ROLE | C12.A.advertised L378 [143063,143818) aaa96024095a | b12_advertised L693 [202114,202975) 4fc012e92077 | 合同门或前项结果 |
| C12/E07 | 缺 · NON_LINK_ROLE | C12.A.control L379 [143832,144438) 827f84a4dff1 | b12_control L694 [203044,203742) 64d05cf6b755 | 合同门或前项结果 |
| C12/E08 | 缺 · NON_LINK_ROLE | C12.A.target L380 [144452,144959) ef6936db8f83 | b12_target L695 [203810,204385) 86994012c79b | 合同门或前项结果 |
| C12/E09 | 缺 · NON_LINK_ROLE | C12.A.control_fields L381 [144973,145700) 44744679b02d | b12_control_fields L696 [204461,205280) d572f1aaf63f | 合同门或前项结果 |
| C12/E10 | 缺 · NON_LINK_ROLE | C12.A.flit L382 [145714,146393) 6c87ed14330e | b12_flit L697 [205346,206129) 5bca48c91e65 | 合同门或前项结果 |
| C12/E11 | 缺 · NON_LINK_ROLE | C12.A.membership L383 [146407,147087) 9dc576ef028f | b12_membership L698 [206200,206964) e9a54d870280 | 合同门或前项结果 |
| C12/E12 | 缺 · NON_LINK_ROLE | C12.A.comparison L384 [147101,147785) db4123fa709a | b12_comparison L699 [207035,207803) ca075b8e168a | 合同门或前项结果 |
| C13/E01 | u8 0x7 OTHER | C13.A.identity L385 [147799,148673) 09f83358b245 | b13_identity L700 [207870,208902) f3cbc3a4ef13 | Q01, O01, O02, O03, O04, Q02 |
| C13/E02 | 缺 · ID_OTHER | C13.A.header L386 [148687,149409) fbc54b3a9280 | b13_header L701 [208971,209801) 583c6c52557a | 合同门或前项结果 |
| C13/E03 | 缺 · ID_OTHER | C13.A.status L387 [149423,150063) 0b17cc7d4679 | b13_status L702 [209868,210604) 2726a736b28d | 合同门或前项结果 |
| C13/E04 | 缺 · ID_OTHER | C13.A.current L388 [150077,150597) 8a723d1978a3 | b13_current L703 [210672,211260) cc226ad528af | 合同门或前项结果 |
| C13/E05 | 缺 · ID_OTHER | C13.A.v2_gate L389 [150611,151109) aff5eead02a1 | b13_v2_gate L704 [211328,211900) bf5fa03130b6 | 合同门或前项结果 |
| C13/E06 | 缺 · ID_OTHER | C13.A.advertised L390 [151123,151922) 5456a2dcf254 | b13_advertised L705 [211972,212881) e283c539f09b | 合同门或前项结果 |
| C13/E07 | 缺 · ID_OTHER | C13.A.control L391 [151936,152589) ac416abf18bb | b13_control L706 [212950,213699) 197a9d6a6a22 | 合同门或前项结果 |
| C13/E08 | 缺 · ID_OTHER | C13.A.target L392 [152603,153135) 41a9b5d939b2 | b13_target L707 [213767,214367) f592a1019efe | 合同门或前项结果 |
| C13/E09 | 缺 · ID_OTHER | C13.A.control_fields L393 [153149,153901) 6370512c1a48 | b13_control_fields L708 [214443,215287) a06bbeb3103c | 合同门或前项结果 |
| C13/E10 | 缺 · ID_OTHER | C13.A.flit L394 [153915,154644) 0db746bb3290 | b13_flit L709 [215353,216190) 6a055bb70e25 | 合同门或前项结果 |
| C13/E11 | 缺 · ID_OTHER | C13.A.membership L395 [154658,155363) bbb251947068 | b13_membership L710 [216261,217050) 8d156d04fe4d | 合同门或前项结果 |
| C13/E12 | 缺 · ID_OTHER | C13.A.comparison L396 [155377,156086) e19ddb47a12e | b13_comparison L711 [217121,217914) ab1e452ace02 | 合同门或前项结果 |
| C14/E01 | u8 0x10 MATCH | C14.A.identity L397 [156100,156974) 2887fc5e8cd0 | b14_identity L712 [217981,219013) e81ad71deeb4 | Q01, O01, O02, O03, O04, Q02 |
| C14/E02 | 缺 · VALUE_ABSENT | C14.A.header L398 [156988,157779) c6021d98f377 | b14_header L713 [219082,219991) fa10d380f7ae | Q03 |
| C14/E03 | 缺 · VALUE_ABSENT | C14.A.status L399 [157793,158437) 027cf8a3a335 | b14_status L714 [220058,220798) 7fc862bd28f7 | 合同门或前项结果 |
| C14/E04 | 缺 · VALUE_ABSENT | C14.A.current L400 [158451,158975) eb70e88169b2 | b14_current L715 [220866,221458) 93630057d3ab | 合同门或前项结果 |
| C14/E05 | 缺 · VALUE_ABSENT | C14.A.v2_gate L401 [158989,159491) a8f451151825 | b14_v2_gate L716 [221526,222102) cddc6d3f323c | 合同门或前项结果 |
| C14/E06 | 缺 · VALUE_ABSENT | C14.A.advertised L402 [159505,160308) a50386f05c61 | b14_advertised L717 [222174,223087) 26112c98b6eb | 合同门或前项结果 |
| C14/E07 | 缺 · VALUE_ABSENT | C14.A.control L403 [160322,160979) 5d96cab1cff5 | b14_control L718 [223156,223909) 026dc6cf8fad | 合同门或前项结果 |
| C14/E08 | 缺 · VALUE_ABSENT | C14.A.target L404 [160993,161529) 8a93c3eff9ad | b14_target L719 [223977,224581) d98c79d5af68 | 合同门或前项结果 |
| C14/E09 | 缺 · VALUE_ABSENT | C14.A.control_fields L405 [161543,162299) 8026447c4edd | b14_control_fields L720 [224657,225505) 671be10149c0 | 合同门或前项结果 |
| C14/E10 | 缺 · VALUE_ABSENT | C14.A.flit L406 [162313,163046) 8219e3b94341 | b14_flit L721 [225571,226412) 76493637d8d2 | 合同门或前项结果 |
| C14/E11 | 缺 · VALUE_ABSENT | C14.A.membership L407 [163060,163769) 1967c77c362b | b14_membership L722 [226483,227276) ebf02a4198f9 | 合同门或前项结果 |
| C14/E12 | 缺 · VALUE_ABSENT | C14.A.comparison L408 [163783,164496) 85d000084995 | b14_comparison L723 [227347,228144) 9e9e0a00acfb | 合同门或前项结果 |
| C15/E01 | u8 0x10 MATCH | C15.A.identity L409 [164510,165387) d2e6d97df4d6 | b15_identity L724 [228211,229246) 1990568a848c | Q01, O01, O02, O03, O04, Q02 |
| C15/E02 | u16 0x42 · v2/role 4 | C15.A.header L410 [165401,166463) d8495dfa6738 | b15_header L725 [229315,230565) 38c2bf92c8bd | Q03, O01, O02, O03, O04, Q04, Q05, Q08 |
| C15/E03 | 缺 · VALUE_ABSENT | C15.A.status L411 [166477,167143) 066d014a11c1 | b15_status L726 [230632,231396) 82835b817ca3 | Q15 |
| C15/E04 | 缺 · VALUE_ABSENT | C15.A.current L412 [167157,167666) 24da0baab607 | b15_current L727 [231464,232041) b1d41a8f09d6 | 合同门或前项结果 |
| C15/E05 | bool true | C15.A.v2_gate L413 [167680,168214) 0b284761d8d6 | b15_v2_gate L728 [232109,232725) db479eb75e7f | 合同门或前项结果 |
| C15/E06 | u32 0x10 · {16} GT/s · 其余位 0x0 | C15.A.advertised L414 [168228,169991) 727c85f83246 | b15_advertised L729 [232797,234884) 2cd1b3b453fd | Q23, O01, O02, O03, O04, Q24, Q25, Q26, Q27, Q28, Q29 |
| C15/E07 | u16 0x4 · +0x30 | C15.A.control L415 [170005,170849) ef702d5b9870 | b15_control L730 [234953,235947) 057fac611064 | Q30, O01, O02, O03, O04 |
| C15/E08 | int 4 · 16 GT/s | C15.A.target L416 [170863,171451) 477410678d09 | b15_target L731 [236015,236703) a12b026dab2d | Q31, Q35 |
| C15/E09 | 布尔 HASD false、ENTER_COMP false，TX_MARGIN 原码 int 0 | C15.A.control_fields L417 [171465,172337) 68f13e3e1c6e | b15_control_fields L732 [236779,237771) 2b3fbe5726a4 | Q40, Q38, Q39 |
| C15/E10 | u16 0x400 · 掩码 int 0x400 · Flit true | C15.A.flit L418 [172351,173335) 5bf34fa40e72 | b15_flit L733 [237837,238995) 881f2c6e9368 | Q41, O01, O02, O03, O04, Q42 |
| C15/E11 | 集合成员布尔 true · 掩码 0x10 | C15.A.membership L419 [173349,174135) 26cccb1e8d42 | b15_membership L734 [239066,239970) a36cfe76a48c | Q27 |
| C15/E12 | 缺 · VALUE_ABSENT | C15.A.comparison L420 [174149,174808) d9720acf39e8 | b15_comparison L735 [240041,240782) 77a5817cc78c | 合同门或前项结果 |
| C16/E01 | u8 0x10 MATCH | C16.A.identity L421 [174822,175699) 3760e80d35a7 | b16_identity L736 [240849,241884) 012902c5e424 | Q01, O01, O02, O03, O04, Q02 |
| C16/E02 | u16 0x43 · v3/role 4 | C16.A.header L422 [175713,176775) e6a83228cc6f | b16_header L737 [241953,243203) 45db6e5b1fb1 | Q03, O01, O02, O03, O04, Q04, Q05, Q08 |
| C16/E03 | u16 0x32 · +0x12 | C16.A.status L423 [176789,177626) be7893227059 | b16_status L738 [243270,244253) 5e55e0c1e72b | Q15, O01, O02, O03, O04 |
| C16/E04 | int 2 · 5 GT/s | C16.A.current L424 [177640,178229) 79efbe8bc220 | b16_current L739 [244321,245010) 736916adcbdb | Q16, Q18 |
| C16/E05 | bool true | C16.A.v2_gate L425 [178243,178777) a235a7ce2fdf | b16_v2_gate L740 [245078,245694) fd681e499af8 | 合同门或前项结果 |
| C16/E06 | 缺 · VALUE_ABSENT | C16.A.advertised L426 [178791,179615) 99055a2408e1 | b16_advertised L741 [245766,246706) c469ec0644a4 | Q23 |
| C16/E07 | u16 0x2 · +0x30 | C16.A.control L427 [179629,180473) d947a4ee015b | b16_control L742 [246775,247769) b9917919ce0b | Q30, O01, O02, O03, O04 |
| C16/E08 | int 2 · 5 GT/s | C16.A.target L428 [180487,181073) fc4a4e42667b | b16_target L743 [247837,248523) 234bfb460193 | Q31, Q33 |
| C16/E09 | 布尔 HASD false、ENTER_COMP false，TX_MARGIN 原码 int 0 | C16.A.control_fields L429 [181087,181959) cb67c4d8037d | b16_control_fields L744 [248599,249591) e3aa519f1451 | Q40, Q38, Q39 |
| C16/E10 | u16 0x0 · 掩码 int 0x0 · Flit false | C16.A.flit L430 [181973,182945) 1599c72c777b | b16_flit L745 [249657,250803) 87d66c0ff75f | Q41, O01, O02, O03, O04, Q42 |
| C16/E11 | 缺 · VALUE_ABSENT | C16.A.membership L431 [182959,183581) fab99d7a2994 | b16_membership L746 [250874,251574) 88eef91d421d | 合同门或前项结果 |
| C16/E12 | 同码 true · EQUAL | C16.A.comparison L432 [183595,184537) 0049bb90001d | b16_comparison L747 [251645,252723) fab58d620d47 | 合同门或前项结果 |
| C17/E01 | u8 0x10 MATCH | C17.A.identity L433 [184551,185428) f8f3d15a9c8b | b17_identity L748 [252790,253825) d823a21687c3 | Q01, O01, O02, O03, O04, Q02 |
| C17/E02 | u16 0x42 · v2/role 4 | C17.A.header L434 [185442,186504) 41490ca3b85b | b17_header L749 [253894,255144) 1f06a4e9a28b | Q03, O01, O02, O03, O04, Q04, Q05, Q08 |
| C17/E03 | u16 0x65 · +0x12 | C17.A.status L435 [186518,187357) c2fc7a6437b9 | b17_status L750 [255211,256196) 408a7476b5cc | Q15, O01, O02, O03, O04 |
| C17/E04 | int 5 · 32 GT/s | C17.A.current L436 [187371,187962) 10a74efb38ca | b17_current L751 [256264,256955) f2931eebec98 | Q16, Q21 |
| C17/E05 | bool true | C17.A.v2_gate L437 [187976,188510) 0414729a46e8 | b17_v2_gate L752 [257023,257639) bd6a21fdcc4d | 合同门或前项结果 |
| C17/E06 | u32 0x60 · {32, 64} GT/s · 其余位 0x0 | C17.A.advertised L438 [188524,190298) ba3d13209f36 | b17_advertised L753 [257711,259813) 0e68165090ae | Q23, O01, O02, O03, O04, Q24, Q25, Q26, Q27, Q28, Q29 |
| C17/E07 | 缺 · VALUE_ABSENT | C17.A.control L439 [190312,190988) c193d96f8c42 | b17_control L754 [259882,260660) 0718523bd6ba | Q30 |
| C17/E08 | 缺 · VALUE_ABSENT | C17.A.target L440 [191002,191508) 5dbd5cb5daab | b17_target L755 [260728,261302) 6c7eb5d67b2e | 合同门或前项结果 |
| C17/E09 | 缺 · VALUE_ABSENT | C17.A.control_fields L441 [191522,192248) a20b0922a656 | b17_control_fields L756 [261378,262196) 13f973ee8dfd | 合同门或前项结果 |
| C17/E10 | u16 0x400 · 掩码 int 0x400 · Flit true | C17.A.flit L442 [192262,193246) b8e69741a479 | b17_flit L757 [262262,263420) 852ef27d2329 | Q41, O01, O02, O03, O04, Q42 |
| C17/E11 | 缺 · VALUE_ABSENT | C17.A.membership L443 [193260,193939) 75059c65765c | b17_membership L758 [263491,264254) c107051314b2 | 合同门或前项结果 |
| C17/E12 | 缺 · VALUE_ABSENT | C17.A.comparison L444 [193953,194636) 7afb44babfb7 | b17_comparison L759 [264325,265092) 656cb764d55c | 合同门或前项结果 |
| C18/E01 | u8 0x10 MATCH | C18.A.identity L445 [194650,195524) a7bcf31672f0 | b18_identity L760 [265159,266191) d1650929fae5 | Q01, O01, O02, O03, O04, Q02 |
| C18/E02 | u16 0x42 · v2/role 4 | C18.A.header L446 [195538,196597) 4eac104a5d9d | b18_header L761 [266260,267507) 38d614556267 | Q03, O01, O02, O03, O04, Q04, Q05, Q08 |
| C18/E03 | u16 0x15 · +0x12 | C18.A.status L447 [196611,197445) 25a9d5294135 | b18_status L762 [267574,268554) 47427e642206 | Q15, O01, O02, O03, O04 |
| C18/E04 | int 5 · 32 GT/s | C18.A.current L448 [197459,198050) 863dc67f889e | b18_current L763 [268622,269313) d1db1fc045bf | Q16, Q21 |
| C18/E05 | bool true | C18.A.v2_gate L449 [198064,198598) 6b84740c9d67 | b18_v2_gate L764 [269381,269997) 3712b8fc9dc0 | 合同门或前项结果 |
| C18/E06 | u32 0x20 · {32} GT/s · 其余位 0x0 | C18.A.advertised L450 [198612,200375) db3691174975 | b18_advertised L765 [270069,272156) 11a911c435a3 | Q23, O01, O02, O03, O04, Q24, Q25, Q26, Q27, Q28, Q29 |
| C18/E07 | u16 0x25 · +0x30 | C18.A.control L451 [200389,201235) 88e37d77ca64 | b18_control L766 [272225,273221) d2405da46cce | Q30, O01, O02, O03, O04 |
| C18/E08 | int 5 · 32 GT/s | C18.A.target L452 [201249,201837) cabbd7493b4d | b18_target L767 [273289,273977) 58c9baad41c1 | Q31, Q36 |
| C18/E09 | 布尔 HASD true、ENTER_COMP false，TX_MARGIN 原码 int 0 | C18.A.control_fields L453 [201851,202723) f984e6d3fecd | b18_control_fields L768 [274053,275045) 52d4ea7b585e | Q40, Q38, Q39 |
| C18/E10 | 缺 · VALUE_ABSENT | C18.A.flit L454 [202737,203485) 8ff5cbe95d3f | b18_flit L769 [275111,275973) d8bdfc38b6b7 | Q41 |
| C18/E11 | 集合成员布尔 true · 掩码 0x20 | C18.A.membership L455 [203499,204285) 2e8dc804a533 | b18_membership L770 [276044,276948) b97f1a559cd2 | Q28 |
| C18/E12 | 同码 true · EQUAL | C18.A.comparison L456 [204299,205245) 01be669eb912 | b18_comparison L771 [277019,278101) a2c8401fbe93 | 合同门或前项结果 |
| C19/E01 | u8 0x10 MATCH | C19.A.identity L457 [205259,206136) 9186dd46d76b | b19_identity L772 [278168,279203) 191982ea2e19 | Q01, O01, O02, O03, O04, Q02 |
| C19/E02 | u16 0x42 · v2/role 4 | C19.A.header L458 [206150,207212) b65fa833fa62 | b19_header L773 [279272,280522) e13476e97848 | Q03, O01, O02, O03, O04, Q04, Q05, Q08 |
| C19/E03 | u16 0x2 · +0x12 | C19.A.status L459 [207226,208061) 71b7494a5ce9 | b19_status L774 [280589,281570) 30d158f9ea2d | Q15, O01, O02, O03, O04 |
| C19/E04 | int 2 · 5 GT/s | C19.A.current L460 [208075,208664) d7fb11b2a2da | b19_current L775 [281638,282327) 3bea3e49098b | Q16, Q18 |
| C19/E05 | bool true | C19.A.v2_gate L461 [208678,209212) 7ee88bd91913 | b19_v2_gate L776 [282395,283011) 3a30388a9807 | 合同门或前项结果 |
| C19/E06 | u32 0x40 · {64} GT/s · 其余位 0x0 | C19.A.advertised L462 [209226,210989) 0a2e2a2415b6 | b19_advertised L777 [283083,285170) 4addf5ae483f | Q23, O01, O02, O03, O04, Q24, Q25, Q26, Q27, Q28, Q29 |
| C19/E07 | 缺 · LENGTH | C19.A.control L463 [211003,211676) 02050fcd4e75 | b19_control L778 [285239,286016) 076eb073d09f | Q30 |
| C19/E08 | 缺 · LENGTH | C19.A.target L464 [211690,212190) 561cf5d67a27 | b19_target L779 [286084,286652) 7e9cc54c6fa0 | 合同门或前项结果 |
| C19/E09 | 缺 · LENGTH | C19.A.control_fields L465 [212204,212924) f3756cda0563 | b19_control_fields L780 [286728,287540) 8caee6326eaa | 合同门或前项结果 |
| C19/E10 | 缺 · LENGTH | C19.A.flit L466 [212938,213684) d60c4a0b7892 | b19_flit L781 [287606,288468) 4bb992f77ca4 | Q41 |
| C19/E11 | 缺 · LENGTH | C19.A.membership L467 [213698,214371) 0262cac23ddc | b19_membership L782 [288539,289296) faba19050228 | 合同门或前项结果 |
| C19/E12 | 缺 · LENGTH | C19.A.comparison L468 [214385,215062) 769f3b3ebf6a | b19_comparison L783 [289367,290128) ca2654617349 | 合同门或前项结果 |
| C20/E01 | u8 0x10 MATCH | C20.A.identity L469 [215076,215953) 00d0859f2b4e | b20_identity L784 [290195,291230) 7b904c9ead90 | Q01, O01, O02, O03, O04, Q02 |
| C20/E02 | u16 0x42 · v2/role 4 | C20.A.header L470 [215967,217029) 653f58fdf0b7 | b20_header L785 [291299,292549) cc2cbf5a6d7d | Q03, O01, O02, O03, O04, Q04, Q05, Q08 |
| C20/E03 | u16 0x62 · +0x12 | C20.A.status L471 [217043,217880) 2c37b5774b4c | b20_status L786 [292616,293599) 73e986e89e11 | Q15, O01, O02, O03, O04 |
| C20/E04 | int 2 · 5 GT/s | C20.A.current L472 [217894,218483) 941b07dd4f9b | b20_current L787 [293667,294356) cc8d0890b186 | Q16, Q18 |
| C20/E05 | bool true | C20.A.v2_gate L473 [218497,219031) 5839de344219 | b20_v2_gate L788 [294424,295040) 50bb49c926fe | 合同门或前项结果 |
| C20/E06 | u32 0x40 · {64} GT/s · 其余位 0x0 | C20.A.advertised L474 [219045,220808) 39ac802fbc15 | b20_advertised L789 [295112,297199) d14918c47a47 | Q23, O01, O02, O03, O04, Q24, Q25, Q26, Q27, Q28, Q29 |
| C20/E07 | u16 0x6 · +0x30 | C20.A.control L475 [220822,221666) bbaa66515a40 | b20_control L790 [297268,298262) ea329b8f1a91 | Q30, O01, O02, O03, O04 |
| C20/E08 | int 6 · 64 GT/s | C20.A.target L476 [221680,222268) ce60405fec9d | b20_target L791 [298330,299018) 5591d50d2b3a | Q31, Q37 |
| C20/E09 | 布尔 HASD false、ENTER_COMP false，TX_MARGIN 原码 int 0 | C20.A.control_fields L477 [222282,223154) 63d3e0ebc482 | b20_control_fields L792 [299094,300086) 8c59f1303dce | Q40, Q38, Q39 |
| C20/E10 | 缺 · LENGTH | C20.A.flit L478 [223168,223914) a0d279e049bd | b20_flit L793 [300152,301014) 2246f491253c | Q41 |
| C20/E11 | 集合成员布尔 true · 掩码 0x40 | C20.A.membership L479 [223928,224714) 72993eac8d48 | b20_membership L794 [301085,301989) 2b444872fc96 | Q29 |
| C20/E12 | 同码 false · LOW | C20.A.comparison L480 [224728,225669) a3ac568cf94b | b20_comparison L795 [302060,303137) 8b0bdb420608 | 合同门或前项结果 |

两图四数为 480/366/114/366。C05、C12、C17、C20 共 96/66/30/66。四数依次为格数、有值、缺值和结果事件。

指定构建、同一次配置视图、实际字段和直接消费者是 U258-01 的待证项。文档五项补证和四组仍待具名独审。
