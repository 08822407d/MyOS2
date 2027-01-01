---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-PCI-BRIDGE-BUS-NUMBERS-253
batch: 253
phase: 2
record_type: pci_bridge_bus_numbers_explained
evidence_class: 固定原件、普通给值及有界静态模型
produced_by: gpt-6.2-sol
model_per_owner: gpt-6.2-sol / max
date: '2026-12-29'
date_timezone: Asia/Shanghai
status: final
base_snapshot: time（分支名）
source_pin_short12: a039d9803ade
release_short12: 2c9f6ef2068c
exec_parent_short12: 89d77ef909b3
inputs_read:
- path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bridge-bus-numbers-253/facts-and-boundaries.yaml
  edition: 第253批作者签冻
  file_five:
  - 211096
  - 1443
  - 0
  - 0
  - 75d97f1dfac1
  blob: 006814fab794
  last:
    lines:
    - 1443
    - 1443
    byte_range:
    - 209020
    - 211096
    five:
    - 2076
    - 1
    - 0
    - 0
    - 23754573c216
  lines:
  - 1
  - 1443
  byte_range:
  - 0
  - 211096
  five:
  - 211096
  - 1443
  - 0
  - 0
  - 75d97f1dfac1
  key: /case_cells
  used_at: 18案表、全格取值摘要及本件四案样
- path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bridge-bus-numbers-253/kernel-pci-bridge-bus-numbers-paths.dot
  edition: 第253批作者签冻
  file_five:
  - 247826
  - 1442
  - 0
  - 0
  - 322e7f4f8954
  blob: dea43b0a4179
  last:
    lines:
    - 1442
    - 1442
    byte_range:
    - 247824
    - 247826
    five:
    - 2
    - 1
    - 0
    - 0
    - 412ca345ccf7
  lines:
  - 1
  - 1442
  byte_range:
  - 0
  - 247826
  five:
  - 247826
  - 1442
  - 0
  - 0
  - 322e7f4f8954
  key: edge.case
  used_at: 18案表、全格取值摘要及本件四案样
- path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bridge-bus-numbers-253/deferred-findings.yaml
  edition: 第253批作者签冻
  file_five:
  - 1546227
  - 2035
  - 0
  - 0
  - 9bc347a59e16
  blob: 43c08a41257b
  last:
    lines:
    - 2035
    - 2035
    byte_range:
    - 1545462
    - 1546227
    five:
    - 765
    - 1
    - 0
    - 0
    - 5738b7df604e
  lines:
  - 1
  - 2035
  byte_range:
  - 0
  - 1546227
  five:
  - 1546227
  - 2035
  - 0
  - 0
  - 9bc347a59e16
  key: /repair_252、/new_gate_record、/historical_technical_editions
  used_at: 待证范围及文档补证状态
- path: agent-workspace/lead/MYOS2-LEAD-002/323-kernel-pci-bridge-bus-numbers-contract.md
  ref: refs/heads/agent/MYOS2-LEAD-002
  version_short12: 2c9f6ef2068c
  blob: bcc83b30d5ea
  lines:
  - 197
  - 241
  byte_range:
  - 14147
  - 19185
  five:
  - 5038
  - 45
  - 0
  - 0
  - f2d98a850839
  used_at: 18案观察、布局和边的限制
- path: agent-workspace/lead/MYOS2-LEAD-002/323-kernel-pci-bridge-bus-numbers-contract.md
  ref: refs/heads/agent/MYOS2-LEAD-002
  version_short12: 2c9f6ef2068c
  blob: bcc83b30d5ea
  lines:
  - 243
  - 345
  byte_range:
  - 19186
  - 33707
  five:
  - 14521
  - 103
  - 0
  - 13
  - e63b769534f3
  used_at: 两文档修订与技术重开
- path: mykernel/include/uapi/asm-generic/pci_regs.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: c94ea649681d
  symbol: PCI_HEADER_TYPE
  lines:
  - 78
  - 78
  byte_range:
  - 3412
  - 3458
  five:
  - 46
  - 1
  - 0
  - 6
  - c8c21370b9cc
  macro_value: 14
  definition:
    lines:
    - 78
    - 78
    byte_range:
    - 3412
    - 3458
    five:
    - 46
    - 1
    - 0
    - 6
    - c8c21370b9cc
  source_slot: Q01
  used_at: 字段解释表、类型与适用边界
- path: mykernel/include/uapi/asm-generic/pci_regs.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: c94ea649681d
  symbol: PCI_HEADER_TYPE_MASK
  lines:
  - 79
  - 79
  byte_range:
  - 3458
  - 3495
  five:
  - 37
  - 1
  - 0
  - 5
  - 86d10b4749c3
  macro_value: 127
  definition:
    lines:
    - 79
    - 79
    byte_range:
    - 3458
    - 3495
    five:
    - 37
    - 1
    - 0
    - 5
    - 86d10b4749c3
  source_slot: Q02
  used_at: 字段解释表、类型与适用边界
- path: mykernel/include/uapi/asm-generic/pci_regs.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: c94ea649681d
  symbol: PCI_HEADER_TYPE_NORMAL
  lines:
  - 80
  - 80
  byte_range:
  - 3495
  - 3531
  five:
  - 36
  - 1
  - 0
  - 5
  - 6319303acb34
  macro_value: 0
  definition:
    lines:
    - 80
    - 80
    byte_range:
    - 3495
    - 3531
    five:
    - 36
    - 1
    - 0
    - 5
    - 6319303acb34
  source_slot: Q03
  used_at: 字段解释表、类型与适用边界
- path: mykernel/include/uapi/asm-generic/pci_regs.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: c94ea649681d
  symbol: PCI_HEADER_TYPE_BRIDGE
  lines:
  - 81
  - 81
  byte_range:
  - 3531
  - 3567
  five:
  - 36
  - 1
  - 0
  - 5
  - 3a9bf7b829a5
  macro_value: 1
  definition:
    lines:
    - 81
    - 81
    byte_range:
    - 3531
    - 3567
    five:
    - 36
    - 1
    - 0
    - 5
    - 3a9bf7b829a5
  source_slot: Q04
  used_at: 字段解释表、类型与适用边界
- path: mykernel/include/uapi/asm-generic/pci_regs.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: c94ea649681d
  symbol: PCI_HEADER_TYPE_CARDBUS
  lines:
  - 82
  - 82
  byte_range:
  - 3567
  - 3604
  five:
  - 37
  - 1
  - 0
  - 5
  - 13f06b1a8b51
  macro_value: 2
  definition:
    lines:
    - 82
    - 82
    byte_range:
    - 3567
    - 3604
    five:
    - 37
    - 1
    - 0
    - 5
    - 13f06b1a8b51
  source_slot: Q05
  used_at: 字段解释表、类型与适用边界
- path: mykernel/include/uapi/asm-generic/pci_regs.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: c94ea649681d
  symbol: PCI_BASE_ADDRESS_2
  lines:
  - 97
  - 97
  byte_range:
  - 4158
  - 4223
  five:
  - 65
  - 1
  - 0
  - 6
  - d88d6522dde4
  macro_value: 24
  definition:
    lines:
    - 97
    - 97
    byte_range:
    - 4158
    - 4223
    five:
    - 65
    - 1
    - 0
    - 6
    - d88d6522dde4
  source_slot: Q06
  used_at: 字段解释表、类型与适用边界
- path: mykernel/include/uapi/asm-generic/pci_regs.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: c94ea649681d
  symbol: PCI_PRIMARY_BUS
  lines:
  - 130
  - 130
  byte_range:
  - 5603
  - 5659
  five:
  - 56
  - 1
  - 0
  - 4
  - fd44b78f94d0
  macro_value: 24
  definition:
    lines:
    - 130
    - 130
    byte_range:
    - 5603
    - 5659
    five:
    - 56
    - 1
    - 0
    - 4
    - fd44b78f94d0
  source_slot: Q07
  used_at: 字段解释表、类型与适用边界
- path: mykernel/include/uapi/asm-generic/pci_regs.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: c94ea649681d
  symbol: PCI_SECONDARY_BUS
  lines:
  - 131
  - 131
  byte_range:
  - 5659
  - 5718
  five:
  - 59
  - 1
  - 0
  - 3
  - fd88bac4f587
  macro_value: 25
  definition:
    lines:
    - 131
    - 131
    byte_range:
    - 5659
    - 5718
    five:
    - 59
    - 1
    - 0
    - 3
    - fd88bac4f587
  source_slot: Q08
  used_at: 字段解释表、类型与适用边界
- path: mykernel/include/uapi/asm-generic/pci_regs.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: c94ea649681d
  symbol: PCI_SUBORDINATE_BUS
  lines:
  - 132
  - 132
  byte_range:
  - 5718
  - 5795
  five:
  - 77
  - 1
  - 0
  - 3
  - 2ebf0abb2361
  macro_value: 26
  definition:
    lines:
    - 132
    - 132
    byte_range:
    - 5718
    - 5795
    five:
    - 77
    - 1
    - 0
    - 3
    - 2ebf0abb2361
  source_slot: Q09
  used_at: 字段解释表、类型与适用边界
- path: mykernel/include/uapi/asm-generic/pci_regs.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: c94ea649681d
  symbol: PCI_SEC_LATENCY_TIMER
  lines:
  - 133
  - 133
  byte_range:
  - 5795
  - 5875
  five:
  - 80
  - 1
  - 0
  - 3
  - dc1fbf1ad54f
  macro_value: 27
  definition:
    lines:
    - 133
    - 133
    byte_range:
    - 5795
    - 5875
    five:
    - 80
    - 1
    - 0
    - 3
    - dc1fbf1ad54f
  source_slot: Q10
  used_at: 字段解释表、类型与适用边界
- path: mykernel/include/uapi/asm-generic/pci_regs.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: c94ea649681d
  symbol: PCI_CB_PRIMARY_BUS
  lines:
  - 173
  - 173
  byte_range:
  - 7853
  - 7907
  five:
  - 54
  - 1
  - 0
  - 3
  - dd7f2ec1d459
  macro_value: 24
  definition:
    lines:
    - 173
    - 173
    byte_range:
    - 7853
    - 7907
    five:
    - 54
    - 1
    - 0
    - 3
    - dd7f2ec1d459
  source_slot: Q11
  used_at: 字段解释表、类型与适用边界
- path: mykernel/include/uapi/asm-generic/pci_regs.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: c94ea649681d
  symbol: PCI_CB_CARD_BUS
  lines:
  - 174
  - 174
  byte_range:
  - 7907
  - 7963
  five:
  - 56
  - 1
  - 0
  - 4
  - 6478b59d0bd4
  macro_value: 25
  definition:
    lines:
    - 174
    - 174
    byte_range:
    - 7907
    - 7963
    five:
    - 56
    - 1
    - 0
    - 4
    - 6478b59d0bd4
  source_slot: Q12
  used_at: 字段解释表、类型与适用边界
- path: mykernel/include/uapi/asm-generic/pci_regs.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: c94ea649681d
  symbol: PCI_CB_SUBORDINATE_BUS
  lines:
  - 175
  - 175
  byte_range:
  - 7963
  - 8029
  five:
  - 66
  - 1
  - 0
  - 3
  - 3760e3d724dc
  macro_value: 26
  definition:
    lines:
    - 175
    - 175
    byte_range:
    - 7963
    - 8029
    five:
    - 66
    - 1
    - 0
    - 3
    - 3760e3d724dc
  source_slot: Q13
  used_at: 字段解释表、类型与适用边界
- path: mykernel/include/uapi/asm-generic/pci_regs.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: c94ea649681d
  symbol: PCI_CB_LATENCY_TIMER
  lines:
  - 176
  - 176
  byte_range:
  - 8029
  - 8092
  five:
  - 63
  - 1
  - 0
  - 3
  - 7848cef489a2
  macro_value: 27
  definition:
    lines:
    - 176
    - 176
    byte_range:
    - 8029
    - 8092
    five:
    - 63
    - 1
    - 0
    - 3
    - 7848cef489a2
  source_slot: Q14
  used_at: 字段解释表、类型与适用边界
- path: mykernel/drivers/pci/probe.c
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: e808a2e9aa98
  symbol: pci_hdr_type
  lines:
  - 93
  - 97
  byte_range:
  - 2449
  - 2578
  five:
  - 129
  - 5
  - 0
  - 3
  - 7f0542d0c079
  definition:
    lines:
    - 93
    - 98
    byte_range:
    - 2449
    - 2580
    five:
    - 131
    - 6
    - 0
    - 3
    - d2315a23fdfb
  source_slot: Q15
  used_at: 字段解释表、类型与适用边界
- path: mykernel/drivers/pci/probe.c
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: e808a2e9aa98
  symbol: pci_setup_device
  lines:
  - 120
  - 120
  byte_range:
  - 3155
  - 3186
  five:
  - 31
  - 1
  - 0
  - 1
  - d958037d0240
  definition:
    lines:
    - 111
    - 283
    byte_range:
    - 3005
    - 8343
    five:
    - 5338
    - 173
    - 0
    - 323
    - 93159289fe22
  source_slot: Q16
  used_at: 字段解释表、类型与适用边界
- path: mykernel/drivers/pci/probe.c
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: e808a2e9aa98
  symbol: pci_setup_device
  lines:
  - 125
  - 126
  byte_range:
  - 3299
  - 3376
  five:
  - 77
  - 2
  - 0
  - 2
  - 305e06f0ea9e
  definition:
    lines:
    - 111
    - 283
    byte_range:
    - 3005
    - 8343
    five:
    - 5338
    - 173
    - 0
    - 323
    - 93159289fe22
  source_slot: Q17
  used_at: 字段解释表、类型与适用边界
- path: mykernel/include/linux/device/pci.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: ea7f708f9879
  symbol: pci_dev
  lines:
  - 516
  - 516
  byte_range:
  - 14567
  - 14635
  five:
  - 68
  - 1
  - 0
  - 9
  - c134aaf00a6f
  definition:
    lines:
    - 500
    - 709
    byte_range:
    - 13866
    - 23240
    five:
    - 9374
    - 210
    - 0
    - 864
    - 29386b845a38
  source_slot: Q18
  used_at: 字段解释表、类型与适用边界
- path: mykernel/include/linux/device/pci.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: ea7f708f9879
  symbol: pci_dev
  lines:
  - 599
  - 599
  byte_range:
  - 18519
  - 18580
  five:
  - 61
  - 1
  - 0
  - 5
  - 96667057eacf
  definition:
    lines:
    - 500
    - 709
    byte_range:
    - 13866
    - 23240
    five:
    - 9374
    - 210
    - 0
    - 864
    - 29386b845a38
  source_slot: Q19
  used_at: 字段解释表、类型与适用边界
- path: mykernel/include/uapi/asm-generic/pci_regs.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: c94ea649681d
  symbol: layout-1 caption
  lines:
  - 129
  - 129
  byte_range:
  - 5561
  - 5603
  five:
  - 42
  - 1
  - 0
  - 1
  - ee15693c7064
  source_slot: O01
  used_at: 字段解释表、类型与适用边界
- path: mykernel/include/uapi/asm-generic/pci_regs.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: c94ea649681d
  symbol: layout-2 caption
  lines:
  - 169
  - 169
  byte_range:
  - 7701
  - 7740
  five:
  - 39
  - 1
  - 0
  - 1
  - 5b4e368bfba9
  source_slot: O02
  used_at: 字段解释表、类型与适用边界
- path: mykernel/include/uapi/asm-generic/pci_regs.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: c94ea649681d
  symbol: primary latency contrast
  lines:
  - 77
  - 77
  byte_range:
  - 3365
  - 3412
  five:
  - 47
  - 1
  - 0
  - 5
  - 4400adacf9bb
  source_slot: O03
  used_at: 字段解释表、类型与适用边界
- path: mykernel/include/uapi/asm-generic/pci_regs.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: c94ea649681d
  symbol: I/O windows adjacent
  lines:
  - 134
  - 135
  byte_range:
  - 5875
  - 5964
  five:
  - 89
  - 2
  - 0
  - 7
  - cd7d911fc147
  source_slot: O04
  used_at: 字段解释表、类型与适用边界
- path: mykernel/include/uapi/asm-generic/pci_regs.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: c94ea649681d
  symbol: CardBus memory base/limit
  lines:
  - 177
  - 178
  byte_range:
  - 8092
  - 8163
  five:
  - 71
  - 2
  - 0
  - 4
  - d0db7dfc1420
  source_slot: O05
  used_at: 字段解释表、类型与适用边界
- path: mykernel/include/linux/device/pci.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: ea7f708f9879
  symbol: software bus members
  lines:
  - 840
  - 841
  byte_range:
  - 28420
  - 28520
  five:
  - 100
  - 2
  - 0
  - 11
  - 818653b89a33
  source_slot: O06
  used_at: 字段解释表、类型与适用边界
- path: mykernel/include/linux/device/pci.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: ea7f708f9879
  symbol: commented busn_res
  lines:
  - 834
  - 834
  byte_range:
  - 28157
  - 28225
  five:
  - 68
  - 1
  - 0
  - 3
  - 3ceb53c38d6c
  source_slot: O07
  used_at: 字段解释表、类型与适用边界
- path: mykernel/drivers/pci/probe.c
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: e808a2e9aa98
  symbol: comment context
  lines:
  - 127
  - 128
  byte_range:
  - 3376
  - 3451
  five:
  - 75
  - 2
  - 0
  - 2
  - 7e6780a624cb
  source_slot: O08
  used_at: 字段解释表、类型与适用边界
- path: mykernel/include/linux/kernel/asm-generic/int-ll64.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 101d49bbd30f
  symbol: 类型声明
  lines:
  - 15
  - 15
  byte_range:
  - 306
  - 325
  five:
  - 19
  - 1
  - 0
  - 3
  - 4e780d090f6e
  source_slot: O09
  used_at: 字段解释表、类型与适用边界
- path: mykernel/include/uapi/asm-generic/int-ll64.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 14802a5ae5f4
  symbol: 类型声明
  lines:
  - 21
  - 21
  byte_range:
  - 471
  - 501
  five:
  - 30
  - 1
  - 0
  - 3
  - a6024bffdfca
  source_slot: O10
  used_at: 字段解释表、类型与适用边界
- path: mykernel/scripts/options_flags.cmake
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 6019436417ad
  lines:
  - 41
  - 41
  byte_range:
  - 1339
  - 1381
  five:
  - 42
  - 1
  - 0
  - 1
  - cbbe2a0a6613
  key: OPT
  used_at: 来源鉴别
- path: mykernel/scripts/options_flags.cmake
  ref: refs/remotes/origin/master
  version_short12: 265f8a5a04cd
  blob: 6019436417ad
  lines:
  - 41
  - 41
  byte_range:
  - 1339
  - 1381
  five:
  - 42
  - 1
  - 0
  - 1
  - cbbe2a0a6613
  key: OPT
  used_at: 来源鉴别
- path: mykernel/scripts/options_flags.cmake
  ref: refs/heads/master
  version_short12: e8e60cd19540
  blob: 69f129d529fe
  lines:
  - 40
  - 40
  byte_range:
  - 1317
  - 1346
  five:
  - 29
  - 1
  - 0
  - 1
  - c507a180ec1d
  key: OPT
  used_at: 来源鉴别
- path: mykernel/debug/panic.c
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 2e9d5b195559
  lines:
  - 79
  - 79
  byte_range:
  - 2285
  - 2317
  five:
  - 32
  - 1
  - 0
  - 1
  - fbc05cdd7f27
  key: PAN
  used_at: 来源鉴别
- path: mykernel/debug/panic.c
  ref: refs/remotes/origin/master
  version_short12: 265f8a5a04cd
  blob: 2e9d5b195559
  lines:
  - 79
  - 79
  byte_range:
  - 2285
  - 2317
  five:
  - 32
  - 1
  - 0
  - 1
  - fbc05cdd7f27
  key: PAN
  used_at: 来源鉴别
- path: mykernel/debug/panic.c
  ref: refs/heads/master
  version_short12: e8e60cd19540
  blob: a66882bf491d
  lines:
  - 79
  - 79
  byte_range:
  - 2285
  - 2321
  five:
  - 36
  - 1
  - 0
  - 1
  - 274d8814828a
  key: PAN
  used_at: 来源鉴别
open_questions:
- R252-01、R252-02 和 D00-252 的补证待具名独审。
- 实际 PCI 功能、配置读序、总线对象与消费者需要另授后的同次证据。
signed_by: MYOS2-LEAD-002-CODEX-EXEC-113
author_task_id: 01a2bfa4-5209-7821-9da1-dd9f1b2a574a
turn_id: 01a2bfa4-5e18-70d0-b9dd-f511d4051d41
signed_at: '2026-12-29T10:53:17.548595+08:00'
client_model: gpt-6.2-sol
client_reasoning_effort: max
subscription: existing_only
backend_attestation: UNATTESTED
P13:
  native: &id001
    ordinal: 735
    physical: 736
    utc: '2026-12-29T02:53:14.638Z'
    sha256_short12: 940f5c055af4
  order:
  - input_tokens
  - cached_input_tokens
  - cache_write_input_tokens
  - output_tokens
  - reasoning_output_tokens
  - total_tokens
  last:
  - 396155
  - 395933
  - 0
  - 105
  - 0
  - 396260
  total:
  - 31746473
  - 31348973
  - 0
  - 72879
  - 14824
  - 31819352
  peak_native: *id001
  peak_last:
  - 396155
  - 395933
  - 0
  - 105
  - 0
  - 396260
  peak_total:
  - 31746473
  - 31348973
  - 0
  - 72879
  - 14824
  - 31819352
  context_window: 475000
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
graph_totals:
- 432
- 326
- 106
- 326
sample_totals:
- 96
- 76
- 20
- 76
signed_author_sample:
  take: T
  short12: e32d76a9303c
  acquired_at: '2026-12-29T10:53:14.620148+08:00'
  native:
    ordinal: 734
    physical: 735
    utc: '2026-12-29T02:53:14.637Z'
    sha256_short12: 49ca6b0ef33b
  physical_total: 96
  side_counts:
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
  step_tallies:
    A:
      GOT: 128
      UNVISITED: 46
      VISITED_EMPTY: 6
    B:
      GOT: 128
      UNVISITED: 46
      VISITED_EMPTY: 6
D_freeze:
- 1546227
- 2035
- 0
- 0
- 9bc347a59e16
---
# PCI 桥总线编号与同址字段解释

先取同一视图的 0x0e。pci_hdr_type 在读取成功且写出普通有效字节的条件下交出 u8。pci_setup_device 将低七位存入 u8，双逻辑非的 int 0/1 存入 unsigned int 一位成员。在本次普通数值模型中，两次位运算的 u8 操作数先提升为 int。与多功能位相关的高位只影响该一位存值，低七位决定下面的解释。

| 布局 | 0x18 | 0x19 | 0x1a | 0x1b |
| --- | --- | --- | --- | --- |
| 普通桥 | PCI_PRIMARY_BUS | PCI_SECONDARY_BUS | PCI_SUBORDINATE_BUS | PCI_SEC_LATENCY_TIMER |
| CardBus | PCI_CB_PRIMARY_BUS | PCI_CB_CARD_BUS | PCI_CB_SUBORDINATE_BUS | PCI_CB_LATENCY_TIMER |
| 0 型 | BAR2 最低字节 | BAR2 第二字节 | BAR2 第三字节 | BAR2 最高字节 |

R 对应槽由 Q01–Q14 定位，P 的读取、局部变量和两次保存见 Q15–Q19、O09–O10。0 型的四个普通字节按低位到高位组成无符号 32 位原字。IRQ、地址资源及编程采用留待相应专题。普通桥第 0x1b 字节是次级接口原始延迟值。CardBus 同址给 CardBus 延迟值。两者均保留原字节，时间单位换算待证。O03 的主延迟在 0x0d。O04/O05 在上述四字节之后。H 的 number/primary 是软件对象成员，O06/O07 给出声明和注释；模型的 U、Q 是同视图独立输入。

给定 primary、secondary、subordinate 后，先各自登记读取。E09 比较 primary 与 U。E10 计算包含式编号个数，倒序为零。E11 在空区间直接给 false；非空区间先比较下界，下界通过后比较上界。E12 桥路线在首项缺证处停。独立网格保留每个中间边的实际有值、访空和未访。

| 案 | 选中视图 | 原 H/18/19/1a/1b/U/Q | 每侧实值 | E12 | E12 首因 | A / B E12 物理行 |
| --- | --- | --- | ---: | --- | --- | --- |
| C01 | V0 | 1/0/1/4/32/0/1 | 12 | ["BRIDGE",0,1,4,32,true,4,true] | — | L1222 / L1424 |
| C02 | V0 | 129/2/3/7/128/2/7 | 12 | ["BRIDGE",2,3,7,128,true,5,true] | — | L1235 / L1425 |
| C03 | V0 | 1/2/3/7/0/9/2 | 12 | ["BRIDGE",2,3,7,0,false,5,false] | — | L1248 / L1426 |
| C04 | V0 | 2/4/5/5/16/4/5 | 12 | ["CARDBUS",4,5,5,16,true,1,true] | — | L1261 / L1427 |
| C05 | V0 | 130/9/10/12/42/9/13 | 12 | ["CARDBUS",9,10,12,42,true,3,false] | — | L1274 / L1428 |
| C06 | V0 | 1/1/8/4/0/1/∅ | 12 | ["BRIDGE",1,8,4,0,true,0,false] | — | L1287 / L1429 |
| C07 | V0 | 1/7/0/255/255/7/128 | 12 | ["BRIDGE",7,0,255,255,true,256,true] | — | L1300 / L1430 |
| C08 | V0 | 0/120/86/52/18/10/10 | 5 | ["BAR2",305419896] | — | L1313 / L1431 |
| C09 | V0 | 128/0/192/254/202/1/1 | 5 | ["BAR2",3405692928] | — | L1326 / L1432 |
| C10 | V0 | 3/0/1/8/4/0/1 | 5 | ["OTHER",3] | — | L1339 / L1433 |
| C11 | V0 | ∅/0/1/4/32/0/1 | 1 | ∅ | E02 0x0e | L1352 / L1434 |
| C12 | V0 | 1/0/1/4/∅/0/2 | 10 | ∅ | E08 0x1b | L1365 / L1435 |
| C13 | V0 | 2/∅/1/3/17/0/3 | 9 | ∅ | E05 0x18 | L1378 / L1436 |
| C14 | V0 | 129/2/∅/5/20/2/5 | 8 | ∅ | E06 0x19 | L1391 / L1437 |
| C15 | V0 | 0/52/∅/120/86/0/7 | 4 | ∅ | E12 0x19 | L1404 / L1438 |
| C16 | V1 | 130/8/9/11/0/8/8 | 12 | ["CARDBUS",8,9,11,0,true,3,false] | — | L1417 / L1439 |
| C17 | V0 | 1/2/3/5/8/∅/3 | 10 | ∅ | E09 U | L1430 / L1440 |
| C18 | V1 | 2/5/6/7/32/5/∅ | 10 | ∅ | E11 Q | L1443 / L1441 |

C02 的目标7等于上界，C04 的 [5,5] 宽度为1；C06 在缺 Q 时仍得空区间的 false，C07 的 [0,255] 宽度为256。C12 的延迟缺证只阻断依赖它的合成，独立的 E11 仍为 true。C13 缺主号，E10 仍给 [1,3,3]；C14 缺 secondary，E10 自首个未得的 E06 停。C15 的 0 型在已读 0x18 后停在 0x19。C16/V1 的目标8低于9，E11 上界未访。C18/V1 在区间已得时缺目标号。

两个来源探针均按三版各自对象读取。直接 master 与 time 的探针 Blob 均相同，历史 master 分别给 large/FPIE 行与 raw_smp_processor_id 行。以提交对象及完整 ref 辨明此次实际来源，编译和项目运行均记 NOT_RUN。

两项第252批文档补证一并交独审。原索引保留在历史固定件。E 的40处纠正分别对应先退、错误分支和正常观察截断。当前 R252-01、R252-02 和 D00-252 都待独审。102个旧技术门逐门复核后，另记 U253-01 的同次证据要求。

~~~yaml
main_table_actual_reads:
  "C01": {"source_view":"V0","view_origin":{"A":{"line":{"lines":[1178,1178],"byte_range":[19376,19732],"five":[356,1,0,0,"d80c05a61d3e"]},"value":{"lines":[1178,1178],"byte_range":[19385,19731],"five":[346,0,0,0,"450512640ddd"]},"decoded_value_short12":"450512640ddd"},"B":{"line":{"lines":[1196,1196],"byte_range":[20222,20652],"five":[430,1,0,0,"0dad9231c3cf"]},"value":{"lines":[1196,1196],"byte_range":[20241,20649],"five":[408,0,0,0,"35d090d2a050"]},"decoded_value_short12":"450512640ddd"}},"ordered_cells":{"E01":{"value":"V0","status":"VALUE","cause":null,"visited":["selected"],"skipped":[],"A":{"key":"/case_cells/C01/E01","line":{"lines":[1211,1211],"byte_range":[31846,32279],"five":[433,1,0,0,"84254223d044"]},"value":{"lines":[1211,1211],"byte_range":[31855,32278],"five":[423,0,0,0,"aae61d4b174e"]},"decoded_value_short12":"aae61d4b174e"},"B":{"key":"edge[E01].case_C01","line":{"lines":[1215,1215],"byte_range":[28390,28919],"five":[529,1,0,0,"1f9fec74929d"]},"value":{"lines":[1215,1215],"byte_range":[28403,28917],"five":[514,0,0,0,"0569db7706bc"]},"decoded_value_short12":"9e3d2c2a0cbf"}},"E02":{"value":1,"status":"VALUE","cause":null,"visited":["E01","0x0e"],"skipped":[],"A":{"key":"/case_cells/C01/E02","line":{"lines":[1212,1212],"byte_range":[32279,32840],"five":[561,1,0,0,"8b34fc7f3e24"]},"value":{"lines":[1212,1212],"byte_range":[32288,32839],"five":[551,0,0,0,"51534afbed94"]},"decoded_value_short12":"51534afbed94"},"B":{"key":"edge[E02].case_C01","line":{"lines":[1234,1234],"byte_range":[38446,39124],"five":[678,1,0,0,"dadf095fcbc6"]},"value":{"lines":[1234,1234],"byte_range":[38459,39122],"five":[663,0,0,0,"16b8ff45db49"]},"decoded_value_short12":"d3a28f23b5d8"}},"E03":{"value":[1,0],"status":"VALUE","cause":null,"visited":["E02","low7","multifunction"],"skipped":[],"A":{"key":"/case_cells/C01/E03","line":{"lines":[1213,1213],"byte_range":[32840,33668],"five":[828,1,0,0,"39de719a8aca"]},"value":{"lines":[1213,1213],"byte_range":[32849,33667],"five":[818,0,0,0,"c82f42f5fff1"]},"decoded_value_short12":"c82f42f5fff1"},"B":{"key":"edge[E03].case_C01","line":{"lines":[1253,1253],"byte_range":[51323,52290],"five":[967,1,0,0,"fc0543b20e8b"]},"value":{"lines":[1253,1253],"byte_range":[51336,52288],"five":[952,0,0,0,"4fbbba176255"]},"decoded_value_short12":"bb4a78b4f0f1"}},"E04":{"value":"BRIDGE","status":"VALUE","cause":null,"visited":["E03","classify"],"skipped":[],"A":{"key":"/case_cells/C01/E04","line":{"lines":[1214,1214],"byte_range":[33668,34243],"five":[575,1,0,0,"b17e5f7c9a39"]},"value":{"lines":[1214,1214],"byte_range":[33677,34242],"five":[565,0,0,0,"af5a283e282a"]},"decoded_value_short12":"af5a283e282a"},"B":{"key":"edge[E04].case_C01","line":{"lines":[1272,1272],"byte_range":[69334,70021],"five":[687,1,0,0,"e1b56c0543aa"]},"value":{"lines":[1272,1272],"byte_range":[69347,70019],"five":[672,0,0,0,"f52ad835036a"]},"decoded_value_short12":"5754a1b8b103"}},"E05":{"value":0,"status":"VALUE","cause":null,"visited":["E04","bridge_layout","0x18"],"skipped":[],"A":{"key":"/case_cells/C01/E05","line":{"lines":[1215,1215],"byte_range":[34243,34941],"five":[698,1,0,0,"28aa3f242b72"]},"value":{"lines":[1215,1215],"byte_range":[34252,34940],"five":[688,0,0,0,"f16bb72179fa"]},"decoded_value_short12":"f16bb72179fa"},"B":{"key":"edge[E05].case_C01","line":{"lines":[1291,1291],"byte_range":[82261,83097],"five":[836,1,0,0,"a6cd86ec6c08"]},"value":{"lines":[1291,1291],"byte_range":[82274,83095],"five":[821,0,0,0,"8e26422cebf6"]},"decoded_value_short12":"1f7ac4e68874"}},"E06":{"value":1,"status":"VALUE","cause":null,"visited":["E04","bridge_layout","0x19"],"skipped":[],"A":{"key":"/case_cells/C01/E06","line":{"lines":[1216,1216],"byte_range":[34941,35639],"five":[698,1,0,0,"5fd16d18e627"]},"value":{"lines":[1216,1216],"byte_range":[34950,35638],"five":[688,0,0,0,"2f606573e1f9"]},"decoded_value_short12":"2f606573e1f9"},"B":{"key":"edge[E06].case_C01","line":{"lines":[1310,1310],"byte_range":[98196,99032],"five":[836,1,0,0,"af5e3d61437b"]},"value":{"lines":[1310,1310],"byte_range":[98209,99030],"five":[821,0,0,0,"8e6866fdd9aa"]},"decoded_value_short12":"f13a857d234e"}},"E07":{"value":4,"status":"VALUE","cause":null,"visited":["E04","bridge_layout","0x1a"],"skipped":[],"A":{"key":"/case_cells/C01/E07","line":{"lines":[1217,1217],"byte_range":[35639,36337],"five":[698,1,0,0,"6cc1c8b0a03b"]},"value":{"lines":[1217,1217],"byte_range":[35648,36336],"five":[688,0,0,0,"8bd15bff42fc"]},"decoded_value_short12":"8bd15bff42fc"},"B":{"key":"edge[E07].case_C01","line":{"lines":[1329,1329],"byte_range":[114137,114973],"five":[836,1,0,0,"4e280c661163"]},"value":{"lines":[1329,1329],"byte_range":[114150,114971],"five":[821,0,0,0,"2a878a865b79"]},"decoded_value_short12":"512b6b0e20ff"}},"E08":{"value":32,"status":"VALUE","cause":null,"visited":["E04","bridge_layout","0x1b"],"skipped":[],"A":{"key":"/case_cells/C01/E08","line":{"lines":[1218,1218],"byte_range":[36337,37060],"five":[723,1,0,0,"9380d6c37439"]},"value":{"lines":[1218,1218],"byte_range":[36346,37059],"five":[713,0,0,0,"2b6d63e656e7"]},"decoded_value_short12":"2b6d63e656e7"},"B":{"key":"edge[E08].case_C01","line":{"lines":[1348,1348],"byte_range":[130028,130889],"five":[861,1,0,0,"d3697427c531"]},"value":{"lines":[1348,1348],"byte_range":[130041,130887],"five":[846,0,0,0,"fa13df380e7a"]},"decoded_value_short12":"78e79ffe819c"}},"E09":{"value":true,"status":"VALUE","cause":null,"visited":["E05","U","parent_equal"],"skipped":[],"A":{"key":"/case_cells/C01/E09","line":{"lines":[1219,1219],"byte_range":[37060,37725],"five":[665,1,0,0,"bc4a38000124"]},"value":{"lines":[1219,1219],"byte_range":[37069,37724],"five":[655,0,0,0,"a519c8fa4c76"]},"decoded_value_short12":"a519c8fa4c76"},"B":{"key":"edge[E09].case_C01","line":{"lines":[1367,1367],"byte_range":[146312,147107],"five":[795,1,0,0,"4819770be6dd"]},"value":{"lines":[1367,1367],"byte_range":[146325,147105],"five":[780,0,0,0,"03cbfb943944"]},"decoded_value_short12":"d062a2028b02"}},"E10":{"value":[1,4,4],"status":"VALUE","cause":null,"visited":["E06","E07","interval_width"],"skipped":[],"A":{"key":"/case_cells/C01/E10","line":{"lines":[1220,1220],"byte_range":[37725,38474],"five":[749,1,0,0,"fc20f0c77f6c"]},"value":{"lines":[1220,1220],"byte_range":[37734,38473],"five":[739,0,0,0,"8639f0f899c5"]},"decoded_value_short12":"8639f0f899c5"},"B":{"key":"edge[E10].case_C01","line":{"lines":[1386,1386],"byte_range":[161922,162810],"five":[888,1,0,0,"b1671cd0e768"]},"value":{"lines":[1386,1386],"byte_range":[161935,162808],"five":[873,0,0,0,"22e8b0407c23"]},"decoded_value_short12":"439f03616813"}},"E11":{"value":true,"status":"VALUE","cause":null,"visited":["E10","interval_nonempty","Q","lower_comparison","upper_comparison"],"skipped":[],"A":{"key":"/case_cells/C01/E11","line":{"lines":[1221,1221],"byte_range":[38474,39467],"five":[993,1,0,0,"b73bc2662b2c"]},"value":{"lines":[1221,1221],"byte_range":[38483,39466],"five":[983,0,0,0,"e09ebc2f8474"]},"decoded_value_short12":"e09ebc2f8474"},"B":{"key":"edge[E11].case_C01","line":{"lines":[1405,1405],"byte_range":[178793,179954],"five":[1161,1,0,0,"a6a9ac5d5b70"]},"value":{"lines":[1405,1405],"byte_range":[178806,179952],"five":[1146,0,0,0,"507c386a504a"]},"decoded_value_short12":"40e414b05b29"}},"E12":{"value":["BRIDGE",0,1,4,32,true,4,true],"status":"VALUE","cause":null,"visited":["E04","E05","E06","E07","E08","E09","E10","E11"],"skipped":["E03","0x18","0x19","0x1a","0x1b","raw32"],"A":{"key":"/case_cells/C01/E12","line":{"lines":[1222,1222],"byte_range":[39467,41683],"five":[2216,1,0,0,"c01f17aa613f"]},"value":{"lines":[1222,1222],"byte_range":[39476,41682],"five":[2206,0,0,0,"c9660aaf2f2b"]},"decoded_value_short12":"c9660aaf2f2b"},"B":{"key":"edge[E12].case_C01","line":{"lines":[1424,1424],"byte_range":[202039,204669],"five":[2630,1,0,0,"33a64259f1d4"]},"value":{"lines":[1424,1424],"byte_range":[202052,204667],"five":[2615,0,0,0,"f6156613028f"]},"decoded_value_short12":"c6d45487683f"}}}}
  "C02": {"source_view":"V0","view_origin":{"A":{"line":{"lines":[1179,1179],"byte_range":[19732,20091],"five":[359,1,0,0,"369e5489d6e6"]},"value":{"lines":[1179,1179],"byte_range":[19741,20090],"five":[349,0,0,0,"aad7a317535f"]},"decoded_value_short12":"aad7a317535f"},"B":{"line":{"lines":[1197,1197],"byte_range":[20652,21085],"five":[433,1,0,0,"0d1b8da42322"]},"value":{"lines":[1197,1197],"byte_range":[20671,21082],"five":[411,0,0,0,"7ddca7acdab7"]},"decoded_value_short12":"aad7a317535f"}},"ordered_cells":{"E01":{"value":"V0","status":"VALUE","cause":null,"visited":["selected"],"skipped":[],"A":{"key":"/case_cells/C02/E01","line":{"lines":[1224,1224],"byte_range":[41690,42123],"five":[433,1,0,0,"ea44f8a8dfec"]},"value":{"lines":[1224,1224],"byte_range":[41699,42122],"five":[423,0,0,0,"a168fa61f948"]},"decoded_value_short12":"a168fa61f948"},"B":{"key":"edge[E01].case_C02","line":{"lines":[1216,1216],"byte_range":[28919,29448],"five":[529,1,0,0,"147736117431"]},"value":{"lines":[1216,1216],"byte_range":[28932,29446],"five":[514,0,0,0,"e9589485f8d8"]},"decoded_value_short12":"5f72ab3e4c74"}},"E02":{"value":129,"status":"VALUE","cause":null,"visited":["E01","0x0e"],"skipped":[],"A":{"key":"/case_cells/C02/E02","line":{"lines":[1225,1225],"byte_range":[42123,42690],"five":[567,1,0,0,"15b3ffe0358b"]},"value":{"lines":[1225,1225],"byte_range":[42132,42689],"five":[557,0,0,0,"68855d23db23"]},"decoded_value_short12":"68855d23db23"},"B":{"key":"edge[E02].case_C02","line":{"lines":[1235,1235],"byte_range":[39124,39808],"five":[684,1,0,0,"b77482bb5efb"]},"value":{"lines":[1235,1235],"byte_range":[39137,39806],"five":[669,0,0,0,"7fe39218ecc5"]},"decoded_value_short12":"06d8a0991cf7"}},"E03":{"value":[1,1],"status":"VALUE","cause":null,"visited":["E02","low7","multifunction"],"skipped":[],"A":{"key":"/case_cells/C02/E03","line":{"lines":[1226,1226],"byte_range":[42690,43520],"five":[830,1,0,0,"d33a2e375169"]},"value":{"lines":[1226,1226],"byte_range":[42699,43519],"five":[820,0,0,0,"4c9c335b00c4"]},"decoded_value_short12":"4c9c335b00c4"},"B":{"key":"edge[E03].case_C02","line":{"lines":[1254,1254],"byte_range":[52290,53259],"five":[969,1,0,0,"fece6915558c"]},"value":{"lines":[1254,1254],"byte_range":[52303,53257],"five":[954,0,0,0,"f8f9d4d9239f"]},"decoded_value_short12":"6ceed6868bfb"}},"E04":{"value":"BRIDGE","status":"VALUE","cause":null,"visited":["E03","classify"],"skipped":[],"A":{"key":"/case_cells/C02/E04","line":{"lines":[1227,1227],"byte_range":[43520,44095],"five":[575,1,0,0,"62d22de00dfb"]},"value":{"lines":[1227,1227],"byte_range":[43529,44094],"five":[565,0,0,0,"cd024914aa68"]},"decoded_value_short12":"cd024914aa68"},"B":{"key":"edge[E04].case_C02","line":{"lines":[1273,1273],"byte_range":[70021,70708],"five":[687,1,0,0,"2eecf68b23b9"]},"value":{"lines":[1273,1273],"byte_range":[70034,70706],"five":[672,0,0,0,"3aaa686e8f30"]},"decoded_value_short12":"0074a0d12b87"}},"E05":{"value":2,"status":"VALUE","cause":null,"visited":["E04","bridge_layout","0x18"],"skipped":[],"A":{"key":"/case_cells/C02/E05","line":{"lines":[1228,1228],"byte_range":[44095,44793],"five":[698,1,0,0,"375a9cdf53d3"]},"value":{"lines":[1228,1228],"byte_range":[44104,44792],"five":[688,0,0,0,"6df79458ec3c"]},"decoded_value_short12":"6df79458ec3c"},"B":{"key":"edge[E05].case_C02","line":{"lines":[1292,1292],"byte_range":[83097,83933],"five":[836,1,0,0,"b2409b398ae8"]},"value":{"lines":[1292,1292],"byte_range":[83110,83931],"five":[821,0,0,0,"9c9f117f2765"]},"decoded_value_short12":"51b73ccb83f8"}},"E06":{"value":3,"status":"VALUE","cause":null,"visited":["E04","bridge_layout","0x19"],"skipped":[],"A":{"key":"/case_cells/C02/E06","line":{"lines":[1229,1229],"byte_range":[44793,45491],"five":[698,1,0,0,"8d940a835f0a"]},"value":{"lines":[1229,1229],"byte_range":[44802,45490],"five":[688,0,0,0,"4323ae1e210b"]},"decoded_value_short12":"4323ae1e210b"},"B":{"key":"edge[E06].case_C02","line":{"lines":[1311,1311],"byte_range":[99032,99868],"five":[836,1,0,0,"ff3887ce9acf"]},"value":{"lines":[1311,1311],"byte_range":[99045,99866],"five":[821,0,0,0,"1f241f1e16d8"]},"decoded_value_short12":"41a8d6c8b909"}},"E07":{"value":7,"status":"VALUE","cause":null,"visited":["E04","bridge_layout","0x1a"],"skipped":[],"A":{"key":"/case_cells/C02/E07","line":{"lines":[1230,1230],"byte_range":[45491,46189],"five":[698,1,0,0,"25f5f3e2c7e4"]},"value":{"lines":[1230,1230],"byte_range":[45500,46188],"five":[688,0,0,0,"d27a5572882e"]},"decoded_value_short12":"d27a5572882e"},"B":{"key":"edge[E07].case_C02","line":{"lines":[1330,1330],"byte_range":[114973,115809],"five":[836,1,0,0,"ba4976783e7b"]},"value":{"lines":[1330,1330],"byte_range":[114986,115807],"five":[821,0,0,0,"df9ce3bd5c0c"]},"decoded_value_short12":"3060512c7688"}},"E08":{"value":128,"status":"VALUE","cause":null,"visited":["E04","bridge_layout","0x1b"],"skipped":[],"A":{"key":"/case_cells/C02/E08","line":{"lines":[1231,1231],"byte_range":[46189,46915],"five":[726,1,0,0,"16a7838fade6"]},"value":{"lines":[1231,1231],"byte_range":[46198,46914],"five":[716,0,0,0,"6847164a29ba"]},"decoded_value_short12":"6847164a29ba"},"B":{"key":"edge[E08].case_C02","line":{"lines":[1349,1349],"byte_range":[130889,131753],"five":[864,1,0,0,"69445c7b0ea8"]},"value":{"lines":[1349,1349],"byte_range":[130902,131751],"five":[849,0,0,0,"743be009cf9a"]},"decoded_value_short12":"e327ec93c4f5"}},"E09":{"value":true,"status":"VALUE","cause":null,"visited":["E05","U","parent_equal"],"skipped":[],"A":{"key":"/case_cells/C02/E09","line":{"lines":[1232,1232],"byte_range":[46915,47580],"five":[665,1,0,0,"b226436d3edc"]},"value":{"lines":[1232,1232],"byte_range":[46924,47579],"five":[655,0,0,0,"123eec0ba5c5"]},"decoded_value_short12":"123eec0ba5c5"},"B":{"key":"edge[E09].case_C02","line":{"lines":[1368,1368],"byte_range":[147107,147902],"five":[795,1,0,0,"7a81e2ff50af"]},"value":{"lines":[1368,1368],"byte_range":[147120,147900],"five":[780,0,0,0,"067502f3dc8e"]},"decoded_value_short12":"7906ce8eca1b"}},"E10":{"value":[3,7,5],"status":"VALUE","cause":null,"visited":["E06","E07","interval_width"],"skipped":[],"A":{"key":"/case_cells/C02/E10","line":{"lines":[1233,1233],"byte_range":[47580,48329],"five":[749,1,0,0,"5dcb8293429d"]},"value":{"lines":[1233,1233],"byte_range":[47589,48328],"five":[739,0,0,0,"82f98817b1cd"]},"decoded_value_short12":"82f98817b1cd"},"B":{"key":"edge[E10].case_C02","line":{"lines":[1387,1387],"byte_range":[162810,163698],"five":[888,1,0,0,"60c1bcf6458b"]},"value":{"lines":[1387,1387],"byte_range":[162823,163696],"five":[873,0,0,0,"7202a96ea4e8"]},"decoded_value_short12":"e96d84e88ad6"}},"E11":{"value":true,"status":"VALUE","cause":null,"visited":["E10","interval_nonempty","Q","lower_comparison","upper_comparison"],"skipped":[],"A":{"key":"/case_cells/C02/E11","line":{"lines":[1234,1234],"byte_range":[48329,49322],"five":[993,1,0,0,"fe462e87bdd9"]},"value":{"lines":[1234,1234],"byte_range":[48338,49321],"five":[983,0,0,0,"687d7a9d068e"]},"decoded_value_short12":"687d7a9d068e"},"B":{"key":"edge[E11].case_C02","line":{"lines":[1406,1406],"byte_range":[179954,181115],"five":[1161,1,0,0,"8a4063219b7b"]},"value":{"lines":[1406,1406],"byte_range":[179967,181113],"five":[1146,0,0,0,"35f7e5eb975b"]},"decoded_value_short12":"8fe265539d49"}},"E12":{"value":["BRIDGE",2,3,7,128,true,5,true],"status":"VALUE","cause":null,"visited":["E04","E05","E06","E07","E08","E09","E10","E11"],"skipped":["E03","0x18","0x19","0x1a","0x1b","raw32"],"A":{"key":"/case_cells/C02/E12","line":{"lines":[1235,1235],"byte_range":[49322,51541],"five":[2219,1,0,0,"7f06695fa777"]},"value":{"lines":[1235,1235],"byte_range":[49331,51540],"five":[2209,0,0,0,"063e2d18b5c7"]},"decoded_value_short12":"063e2d18b5c7"},"B":{"key":"edge[E12].case_C02","line":{"lines":[1425,1425],"byte_range":[204669,207302],"five":[2633,1,0,0,"41dac24c8e04"]},"value":{"lines":[1425,1425],"byte_range":[204682,207300],"five":[2618,0,0,0,"17a0f10887f0"]},"decoded_value_short12":"504765d178d6"}}}}
  "C03": {"source_view":"V0","view_origin":{"A":{"line":{"lines":[1180,1180],"byte_range":[20091,20446],"five":[355,1,0,0,"01c10ad54036"]},"value":{"lines":[1180,1180],"byte_range":[20100,20445],"five":[345,0,0,0,"e1a11d9d17f1"]},"decoded_value_short12":"e1a11d9d17f1"},"B":{"line":{"lines":[1198,1198],"byte_range":[21085,21514],"five":[429,1,0,0,"984aabc36506"]},"value":{"lines":[1198,1198],"byte_range":[21104,21511],"five":[407,0,0,0,"2ec19c970746"]},"decoded_value_short12":"e1a11d9d17f1"}},"ordered_cells":{"E01":{"value":"V0","status":"VALUE","cause":null,"visited":["selected"],"skipped":[],"A":{"key":"/case_cells/C03/E01","line":{"lines":[1237,1237],"byte_range":[51548,51981],"five":[433,1,0,0,"51b94f078ef8"]},"value":{"lines":[1237,1237],"byte_range":[51557,51980],"five":[423,0,0,0,"c35dbac43b6c"]},"decoded_value_short12":"c35dbac43b6c"},"B":{"key":"edge[E01].case_C03","line":{"lines":[1217,1217],"byte_range":[29448,29977],"five":[529,1,0,0,"27f0605d357d"]},"value":{"lines":[1217,1217],"byte_range":[29461,29975],"five":[514,0,0,0,"8f37ff67a558"]},"decoded_value_short12":"fc7f446b8c7c"}},"E02":{"value":1,"status":"VALUE","cause":null,"visited":["E01","0x0e"],"skipped":[],"A":{"key":"/case_cells/C03/E02","line":{"lines":[1238,1238],"byte_range":[51981,52542],"five":[561,1,0,0,"ed2933c53264"]},"value":{"lines":[1238,1238],"byte_range":[51990,52541],"five":[551,0,0,0,"c88245728a6e"]},"decoded_value_short12":"c88245728a6e"},"B":{"key":"edge[E02].case_C03","line":{"lines":[1236,1236],"byte_range":[39808,40486],"five":[678,1,0,0,"3f4fea0aac37"]},"value":{"lines":[1236,1236],"byte_range":[39821,40484],"five":[663,0,0,0,"7ad99ac48c73"]},"decoded_value_short12":"99d3e28c11b2"}},"E03":{"value":[1,0],"status":"VALUE","cause":null,"visited":["E02","low7","multifunction"],"skipped":[],"A":{"key":"/case_cells/C03/E03","line":{"lines":[1239,1239],"byte_range":[52542,53370],"five":[828,1,0,0,"689492ee2d95"]},"value":{"lines":[1239,1239],"byte_range":[52551,53369],"five":[818,0,0,0,"7a2f62e350e4"]},"decoded_value_short12":"7a2f62e350e4"},"B":{"key":"edge[E03].case_C03","line":{"lines":[1255,1255],"byte_range":[53259,54226],"five":[967,1,0,0,"dc95f7af7a42"]},"value":{"lines":[1255,1255],"byte_range":[53272,54224],"five":[952,0,0,0,"10d28177ffdd"]},"decoded_value_short12":"a909aa850fa4"}},"E04":{"value":"BRIDGE","status":"VALUE","cause":null,"visited":["E03","classify"],"skipped":[],"A":{"key":"/case_cells/C03/E04","line":{"lines":[1240,1240],"byte_range":[53370,53945],"five":[575,1,0,0,"f8e7819db507"]},"value":{"lines":[1240,1240],"byte_range":[53379,53944],"five":[565,0,0,0,"b4b9221c889b"]},"decoded_value_short12":"b4b9221c889b"},"B":{"key":"edge[E04].case_C03","line":{"lines":[1274,1274],"byte_range":[70708,71395],"five":[687,1,0,0,"b6f0ff085ff8"]},"value":{"lines":[1274,1274],"byte_range":[70721,71393],"five":[672,0,0,0,"9559139e4da6"]},"decoded_value_short12":"1edbc3bdcf05"}},"E05":{"value":2,"status":"VALUE","cause":null,"visited":["E04","bridge_layout","0x18"],"skipped":[],"A":{"key":"/case_cells/C03/E05","line":{"lines":[1241,1241],"byte_range":[53945,54643],"five":[698,1,0,0,"62f15f1a7961"]},"value":{"lines":[1241,1241],"byte_range":[53954,54642],"five":[688,0,0,0,"af5e263af595"]},"decoded_value_short12":"af5e263af595"},"B":{"key":"edge[E05].case_C03","line":{"lines":[1293,1293],"byte_range":[83933,84769],"five":[836,1,0,0,"60110a4e8820"]},"value":{"lines":[1293,1293],"byte_range":[83946,84767],"five":[821,0,0,0,"a03ee0518260"]},"decoded_value_short12":"8658f09dbdee"}},"E06":{"value":3,"status":"VALUE","cause":null,"visited":["E04","bridge_layout","0x19"],"skipped":[],"A":{"key":"/case_cells/C03/E06","line":{"lines":[1242,1242],"byte_range":[54643,55341],"five":[698,1,0,0,"87c796eb07b3"]},"value":{"lines":[1242,1242],"byte_range":[54652,55340],"five":[688,0,0,0,"019b158d2042"]},"decoded_value_short12":"019b158d2042"},"B":{"key":"edge[E06].case_C03","line":{"lines":[1312,1312],"byte_range":[99868,100704],"five":[836,1,0,0,"cb279acc6630"]},"value":{"lines":[1312,1312],"byte_range":[99881,100702],"five":[821,0,0,0,"41b9c8263d9b"]},"decoded_value_short12":"ee492f2222e6"}},"E07":{"value":7,"status":"VALUE","cause":null,"visited":["E04","bridge_layout","0x1a"],"skipped":[],"A":{"key":"/case_cells/C03/E07","line":{"lines":[1243,1243],"byte_range":[55341,56039],"five":[698,1,0,0,"0dfd8b6c8a03"]},"value":{"lines":[1243,1243],"byte_range":[55350,56038],"five":[688,0,0,0,"0fd74b0a34fc"]},"decoded_value_short12":"0fd74b0a34fc"},"B":{"key":"edge[E07].case_C03","line":{"lines":[1331,1331],"byte_range":[115809,116645],"five":[836,1,0,0,"2d524e30bd87"]},"value":{"lines":[1331,1331],"byte_range":[115822,116643],"five":[821,0,0,0,"843dd1e2ffa0"]},"decoded_value_short12":"cc1d4b1caf7d"}},"E08":{"value":0,"status":"VALUE","cause":null,"visited":["E04","bridge_layout","0x1b"],"skipped":[],"A":{"key":"/case_cells/C03/E08","line":{"lines":[1244,1244],"byte_range":[56039,56759],"five":[720,1,0,0,"f206c14bbd3b"]},"value":{"lines":[1244,1244],"byte_range":[56048,56758],"five":[710,0,0,0,"d2148287b3d2"]},"decoded_value_short12":"d2148287b3d2"},"B":{"key":"edge[E08].case_C03","line":{"lines":[1350,1350],"byte_range":[131753,132611],"five":[858,1,0,0,"1f04e43ea1d0"]},"value":{"lines":[1350,1350],"byte_range":[131766,132609],"five":[843,0,0,0,"b78d6dcf4499"]},"decoded_value_short12":"bd3293d0d306"}},"E09":{"value":false,"status":"VALUE","cause":null,"visited":["E05","U","parent_equal"],"skipped":[],"A":{"key":"/case_cells/C03/E09","line":{"lines":[1245,1245],"byte_range":[56759,57427],"five":[668,1,0,0,"b92d81835f57"]},"value":{"lines":[1245,1245],"byte_range":[56768,57426],"five":[658,0,0,0,"fc10306d14f1"]},"decoded_value_short12":"fc10306d14f1"},"B":{"key":"edge[E09].case_C03","line":{"lines":[1369,1369],"byte_range":[147902,148700],"five":[798,1,0,0,"adf9d18b4f9c"]},"value":{"lines":[1369,1369],"byte_range":[147915,148698],"five":[783,0,0,0,"b8be79b250b8"]},"decoded_value_short12":"59d4a6f6cce6"}},"E10":{"value":[3,7,5],"status":"VALUE","cause":null,"visited":["E06","E07","interval_width"],"skipped":[],"A":{"key":"/case_cells/C03/E10","line":{"lines":[1246,1246],"byte_range":[57427,58176],"five":[749,1,0,0,"ca673e53fcfc"]},"value":{"lines":[1246,1246],"byte_range":[57436,58175],"five":[739,0,0,0,"e5ec55b7ff74"]},"decoded_value_short12":"e5ec55b7ff74"},"B":{"key":"edge[E10].case_C03","line":{"lines":[1388,1388],"byte_range":[163698,164586],"five":[888,1,0,0,"1e9b0537a956"]},"value":{"lines":[1388,1388],"byte_range":[163711,164584],"five":[873,0,0,0,"a863bcde922b"]},"decoded_value_short12":"254b4597a2c5"}},"E11":{"value":false,"status":"VALUE","cause":null,"visited":["E10","interval_nonempty","Q","lower_comparison"],"skipped":["upper_comparison"],"A":{"key":"/case_cells/C03/E11","line":{"lines":[1247,1247],"byte_range":[58176,59178],"five":[1002,1,0,0,"8dcd88f8a991"]},"value":{"lines":[1247,1247],"byte_range":[58185,59177],"five":[992,0,0,0,"8002a2a5969c"]},"decoded_value_short12":"8002a2a5969c"},"B":{"key":"edge[E11].case_C03","line":{"lines":[1407,1407],"byte_range":[181115,182285],"five":[1170,1,0,0,"ea085882fa33"]},"value":{"lines":[1407,1407],"byte_range":[181128,182283],"five":[1155,0,0,0,"867d827dc36f"]},"decoded_value_short12":"d00cb8098825"}},"E12":{"value":["BRIDGE",2,3,7,0,false,5,false],"status":"VALUE","cause":null,"visited":["E04","E05","E06","E07","E08","E09","E10","E11"],"skipped":["E03","0x18","0x19","0x1a","0x1b","raw32"],"A":{"key":"/case_cells/C03/E12","line":{"lines":[1248,1248],"byte_range":[59178,61397],"five":[2219,1,0,0,"2fe3a2b95482"]},"value":{"lines":[1248,1248],"byte_range":[59187,61396],"five":[2209,0,0,0,"1de2b4af5bbc"]},"decoded_value_short12":"1de2b4af5bbc"},"B":{"key":"edge[E12].case_C03","line":{"lines":[1426,1426],"byte_range":[207302,209935],"five":[2633,1,0,0,"f98a9ca92b54"]},"value":{"lines":[1426,1426],"byte_range":[207315,209933],"five":[2618,0,0,0,"43ceae698526"]},"decoded_value_short12":"4adb8e4f96b9"}}}}
  "C04": {"source_view":"V0","view_origin":{"A":{"line":{"lines":[1181,1181],"byte_range":[20446,20802],"five":[356,1,0,0,"a527f19de146"]},"value":{"lines":[1181,1181],"byte_range":[20455,20801],"five":[346,0,0,0,"a96111d01700"]},"decoded_value_short12":"a96111d01700"},"B":{"line":{"lines":[1199,1199],"byte_range":[21514,21944],"five":[430,1,0,0,"926ce1b2f411"]},"value":{"lines":[1199,1199],"byte_range":[21533,21941],"five":[408,0,0,0,"43e73c46d866"]},"decoded_value_short12":"a96111d01700"}},"ordered_cells":{"E01":{"value":"V0","status":"VALUE","cause":null,"visited":["selected"],"skipped":[],"A":{"key":"/case_cells/C04/E01","line":{"lines":[1250,1250],"byte_range":[61404,61837],"five":[433,1,0,0,"55042a9918eb"]},"value":{"lines":[1250,1250],"byte_range":[61413,61836],"five":[423,0,0,0,"95bbfa8e5f55"]},"decoded_value_short12":"95bbfa8e5f55"},"B":{"key":"edge[E01].case_C04","line":{"lines":[1218,1218],"byte_range":[29977,30506],"five":[529,1,0,0,"57d466efc9ee"]},"value":{"lines":[1218,1218],"byte_range":[29990,30504],"five":[514,0,0,0,"c168a1746dc8"]},"decoded_value_short12":"6e2be62b0ab2"}},"E02":{"value":2,"status":"VALUE","cause":null,"visited":["E01","0x0e"],"skipped":[],"A":{"key":"/case_cells/C04/E02","line":{"lines":[1251,1251],"byte_range":[61837,62398],"five":[561,1,0,0,"d4cc1816c42e"]},"value":{"lines":[1251,1251],"byte_range":[61846,62397],"five":[551,0,0,0,"4ccdad0d5b35"]},"decoded_value_short12":"4ccdad0d5b35"},"B":{"key":"edge[E02].case_C04","line":{"lines":[1237,1237],"byte_range":[40486,41164],"five":[678,1,0,0,"c8beb64194cc"]},"value":{"lines":[1237,1237],"byte_range":[40499,41162],"five":[663,0,0,0,"2d7eb8bb1e41"]},"decoded_value_short12":"007d1a5d6d70"}},"E03":{"value":[2,0],"status":"VALUE","cause":null,"visited":["E02","low7","multifunction"],"skipped":[],"A":{"key":"/case_cells/C04/E03","line":{"lines":[1252,1252],"byte_range":[62398,63226],"five":[828,1,0,0,"d25f031ba3db"]},"value":{"lines":[1252,1252],"byte_range":[62407,63225],"five":[818,0,0,0,"9cd97437752d"]},"decoded_value_short12":"9cd97437752d"},"B":{"key":"edge[E03].case_C04","line":{"lines":[1256,1256],"byte_range":[54226,55193],"five":[967,1,0,0,"45e21ad69624"]},"value":{"lines":[1256,1256],"byte_range":[54239,55191],"five":[952,0,0,0,"82cfaee0e4ba"]},"decoded_value_short12":"243f44e2c310"}},"E04":{"value":"CARDBUS","status":"VALUE","cause":null,"visited":["E03","classify"],"skipped":[],"A":{"key":"/case_cells/C04/E04","line":{"lines":[1253,1253],"byte_range":[63226,63804],"five":[578,1,0,0,"11ee93533a8b"]},"value":{"lines":[1253,1253],"byte_range":[63235,63803],"five":[568,0,0,0,"f08064aca93b"]},"decoded_value_short12":"f08064aca93b"},"B":{"key":"edge[E04].case_C04","line":{"lines":[1275,1275],"byte_range":[71395,72085],"five":[690,1,0,0,"e7a9809b2bac"]},"value":{"lines":[1275,1275],"byte_range":[71408,72083],"five":[675,0,0,0,"39e3431449c8"]},"decoded_value_short12":"54ab84c11ab1"}},"E05":{"value":4,"status":"VALUE","cause":null,"visited":["E04","bridge_layout","0x18"],"skipped":[],"A":{"key":"/case_cells/C04/E05","line":{"lines":[1254,1254],"byte_range":[63804,64503],"five":[699,1,0,0,"455078820e69"]},"value":{"lines":[1254,1254],"byte_range":[63813,64502],"five":[689,0,0,0,"831a19c3809d"]},"decoded_value_short12":"831a19c3809d"},"B":{"key":"edge[E05].case_C04","line":{"lines":[1294,1294],"byte_range":[84769,85606],"five":[837,1,0,0,"ff4ada9b2ce9"]},"value":{"lines":[1294,1294],"byte_range":[84782,85604],"five":[822,0,0,0,"8d725bb02233"]},"decoded_value_short12":"c380374cda58"}},"E06":{"value":5,"status":"VALUE","cause":null,"visited":["E04","bridge_layout","0x19"],"skipped":[],"A":{"key":"/case_cells/C04/E06","line":{"lines":[1255,1255],"byte_range":[64503,65202],"five":[699,1,0,0,"5b01b7669ebc"]},"value":{"lines":[1255,1255],"byte_range":[64512,65201],"five":[689,0,0,0,"1935645bde4f"]},"decoded_value_short12":"1935645bde4f"},"B":{"key":"edge[E06].case_C04","line":{"lines":[1313,1313],"byte_range":[100704,101541],"five":[837,1,0,0,"8d77e6402a41"]},"value":{"lines":[1313,1313],"byte_range":[100717,101539],"five":[822,0,0,0,"619cba7711c0"]},"decoded_value_short12":"64a2f9512352"}},"E07":{"value":5,"status":"VALUE","cause":null,"visited":["E04","bridge_layout","0x1a"],"skipped":[],"A":{"key":"/case_cells/C04/E07","line":{"lines":[1256,1256],"byte_range":[65202,65901],"five":[699,1,0,0,"f0a92e0e752b"]},"value":{"lines":[1256,1256],"byte_range":[65211,65900],"five":[689,0,0,0,"a9b9b7ced582"]},"decoded_value_short12":"a9b9b7ced582"},"B":{"key":"edge[E07].case_C04","line":{"lines":[1332,1332],"byte_range":[116645,117482],"five":[837,1,0,0,"09a5cf94269f"]},"value":{"lines":[1332,1332],"byte_range":[116658,117480],"five":[822,0,0,0,"1a7b47be70e2"]},"decoded_value_short12":"b3901f8dd6f7"}},"E08":{"value":16,"status":"VALUE","cause":null,"visited":["E04","bridge_layout","0x1b"],"skipped":[],"A":{"key":"/case_cells/C04/E08","line":{"lines":[1257,1257],"byte_range":[65901,66625],"five":[724,1,0,0,"43cffb31a02d"]},"value":{"lines":[1257,1257],"byte_range":[65910,66624],"five":[714,0,0,0,"cffdaed49ea9"]},"decoded_value_short12":"cffdaed49ea9"},"B":{"key":"edge[E08].case_C04","line":{"lines":[1351,1351],"byte_range":[132611,133473],"five":[862,1,0,0,"e139763e570a"]},"value":{"lines":[1351,1351],"byte_range":[132624,133471],"five":[847,0,0,0,"9a1b6602bff9"]},"decoded_value_short12":"7075b239c553"}},"E09":{"value":true,"status":"VALUE","cause":null,"visited":["E05","U","parent_equal"],"skipped":[],"A":{"key":"/case_cells/C04/E09","line":{"lines":[1258,1258],"byte_range":[66625,67290],"five":[665,1,0,0,"5e51d3d6a83e"]},"value":{"lines":[1258,1258],"byte_range":[66634,67289],"five":[655,0,0,0,"83782a884476"]},"decoded_value_short12":"83782a884476"},"B":{"key":"edge[E09].case_C04","line":{"lines":[1370,1370],"byte_range":[148700,149495],"five":[795,1,0,0,"3658ce71cd78"]},"value":{"lines":[1370,1370],"byte_range":[148713,149493],"five":[780,0,0,0,"37841dd28024"]},"decoded_value_short12":"beb012fca2ad"}},"E10":{"value":[5,5,1],"status":"VALUE","cause":null,"visited":["E06","E07","interval_width"],"skipped":[],"A":{"key":"/case_cells/C04/E10","line":{"lines":[1259,1259],"byte_range":[67290,68039],"five":[749,1,0,0,"f3d31f986ffc"]},"value":{"lines":[1259,1259],"byte_range":[67299,68038],"five":[739,0,0,0,"a490436099ed"]},"decoded_value_short12":"a490436099ed"},"B":{"key":"edge[E10].case_C04","line":{"lines":[1389,1389],"byte_range":[164586,165474],"five":[888,1,0,0,"01234269c980"]},"value":{"lines":[1389,1389],"byte_range":[164599,165472],"five":[873,0,0,0,"a3920bb11112"]},"decoded_value_short12":"83a4930c718c"}},"E11":{"value":true,"status":"VALUE","cause":null,"visited":["E10","interval_nonempty","Q","lower_comparison","upper_comparison"],"skipped":[],"A":{"key":"/case_cells/C04/E11","line":{"lines":[1260,1260],"byte_range":[68039,69032],"five":[993,1,0,0,"f5365ac89719"]},"value":{"lines":[1260,1260],"byte_range":[68048,69031],"five":[983,0,0,0,"d6b4b88dc595"]},"decoded_value_short12":"d6b4b88dc595"},"B":{"key":"edge[E11].case_C04","line":{"lines":[1408,1408],"byte_range":[182285,183446],"five":[1161,1,0,0,"6c9e05cb3369"]},"value":{"lines":[1408,1408],"byte_range":[182298,183444],"five":[1146,0,0,0,"668cf442c690"]},"decoded_value_short12":"b752c4692ea6"}},"E12":{"value":["CARDBUS",4,5,5,16,true,1,true],"status":"VALUE","cause":null,"visited":["E04","E05","E06","E07","E08","E09","E10","E11"],"skipped":["E03","0x18","0x19","0x1a","0x1b","raw32"],"A":{"key":"/case_cells/C04/E12","line":{"lines":[1261,1261],"byte_range":[69032,71251],"five":[2219,1,0,0,"5e28cd4e74dd"]},"value":{"lines":[1261,1261],"byte_range":[69041,71250],"five":[2209,0,0,0,"303c8c9c6a99"]},"decoded_value_short12":"303c8c9c6a99"},"B":{"key":"edge[E12].case_C04","line":{"lines":[1427,1427],"byte_range":[209935,212568],"five":[2633,1,0,0,"d05b4f173341"]},"value":{"lines":[1427,1427],"byte_range":[209948,212566],"five":[2618,0,0,0,"7cfa8be15057"]},"decoded_value_short12":"9e504c98af47"}}}}
  "C05": {"source_view":"V0","view_origin":{"A":{"line":{"lines":[1182,1182],"byte_range":[20802,21163],"five":[361,1,0,0,"77d006fa03bb"]},"value":{"lines":[1182,1182],"byte_range":[20811,21162],"five":[351,0,0,0,"12bcf6f04a4b"]},"decoded_value_short12":"12bcf6f04a4b"},"B":{"line":{"lines":[1200,1200],"byte_range":[21944,22379],"five":[435,1,0,0,"f3975c28f1c0"]},"value":{"lines":[1200,1200],"byte_range":[21963,22376],"five":[413,0,0,0,"5e1f498af1ed"]},"decoded_value_short12":"12bcf6f04a4b"}},"ordered_cells":{"E01":{"value":"V0","status":"VALUE","cause":null,"visited":["selected"],"skipped":[],"A":{"key":"/case_cells/C05/E01","line":{"lines":[1263,1263],"byte_range":[71258,71691],"five":[433,1,0,0,"6b8836b3b5a1"]},"value":{"lines":[1263,1263],"byte_range":[71267,71690],"five":[423,0,0,0,"07088280e89e"]},"decoded_value_short12":"07088280e89e"},"B":{"key":"edge[E01].case_C05","line":{"lines":[1219,1219],"byte_range":[30506,31035],"five":[529,1,0,0,"149ef75f30a0"]},"value":{"lines":[1219,1219],"byte_range":[30519,31033],"five":[514,0,0,0,"3484cc776115"]},"decoded_value_short12":"f4127b493a9b"}},"E02":{"value":130,"status":"VALUE","cause":null,"visited":["E01","0x0e"],"skipped":[],"A":{"key":"/case_cells/C05/E02","line":{"lines":[1264,1264],"byte_range":[71691,72258],"five":[567,1,0,0,"33ebcf5e8e7e"]},"value":{"lines":[1264,1264],"byte_range":[71700,72257],"five":[557,0,0,0,"c8c5cfdb132b"]},"decoded_value_short12":"c8c5cfdb132b"},"B":{"key":"edge[E02].case_C05","line":{"lines":[1238,1238],"byte_range":[41164,41848],"five":[684,1,0,0,"2ed5a87089d3"]},"value":{"lines":[1238,1238],"byte_range":[41177,41846],"five":[669,0,0,0,"6e4b5e18dee9"]},"decoded_value_short12":"ab0d9fb0b6d1"}},"E03":{"value":[2,1],"status":"VALUE","cause":null,"visited":["E02","low7","multifunction"],"skipped":[],"A":{"key":"/case_cells/C05/E03","line":{"lines":[1265,1265],"byte_range":[72258,73088],"five":[830,1,0,0,"fc035eeaf657"]},"value":{"lines":[1265,1265],"byte_range":[72267,73087],"five":[820,0,0,0,"26e82036cdf7"]},"decoded_value_short12":"26e82036cdf7"},"B":{"key":"edge[E03].case_C05","line":{"lines":[1257,1257],"byte_range":[55193,56162],"five":[969,1,0,0,"a767003e5f05"]},"value":{"lines":[1257,1257],"byte_range":[55206,56160],"five":[954,0,0,0,"4436ec52b202"]},"decoded_value_short12":"edfcdbaaba90"}},"E04":{"value":"CARDBUS","status":"VALUE","cause":null,"visited":["E03","classify"],"skipped":[],"A":{"key":"/case_cells/C05/E04","line":{"lines":[1266,1266],"byte_range":[73088,73666],"five":[578,1,0,0,"2816a82b1bb4"]},"value":{"lines":[1266,1266],"byte_range":[73097,73665],"five":[568,0,0,0,"bb0b68c579d1"]},"decoded_value_short12":"bb0b68c579d1"},"B":{"key":"edge[E04].case_C05","line":{"lines":[1276,1276],"byte_range":[72085,72775],"five":[690,1,0,0,"95740b606493"]},"value":{"lines":[1276,1276],"byte_range":[72098,72773],"five":[675,0,0,0,"3de3d83e3fca"]},"decoded_value_short12":"fc7919dd8649"}},"E05":{"value":9,"status":"VALUE","cause":null,"visited":["E04","bridge_layout","0x18"],"skipped":[],"A":{"key":"/case_cells/C05/E05","line":{"lines":[1267,1267],"byte_range":[73666,74365],"five":[699,1,0,0,"a8f3a495cee7"]},"value":{"lines":[1267,1267],"byte_range":[73675,74364],"five":[689,0,0,0,"6296937f93e9"]},"decoded_value_short12":"6296937f93e9"},"B":{"key":"edge[E05].case_C05","line":{"lines":[1295,1295],"byte_range":[85606,86443],"five":[837,1,0,0,"40db36c554bf"]},"value":{"lines":[1295,1295],"byte_range":[85619,86441],"five":[822,0,0,0,"18ef9356e9be"]},"decoded_value_short12":"42b7796ae7d2"}},"E06":{"value":10,"status":"VALUE","cause":null,"visited":["E04","bridge_layout","0x19"],"skipped":[],"A":{"key":"/case_cells/C05/E06","line":{"lines":[1268,1268],"byte_range":[74365,75067],"five":[702,1,0,0,"e9db18435d0b"]},"value":{"lines":[1268,1268],"byte_range":[74374,75066],"five":[692,0,0,0,"6df62862ca9e"]},"decoded_value_short12":"6df62862ca9e"},"B":{"key":"edge[E06].case_C05","line":{"lines":[1314,1314],"byte_range":[101541,102381],"five":[840,1,0,0,"bfd2a5eac07c"]},"value":{"lines":[1314,1314],"byte_range":[101554,102379],"five":[825,0,0,0,"49bb8c87b2d9"]},"decoded_value_short12":"8bd16f894deb"}},"E07":{"value":12,"status":"VALUE","cause":null,"visited":["E04","bridge_layout","0x1a"],"skipped":[],"A":{"key":"/case_cells/C05/E07","line":{"lines":[1269,1269],"byte_range":[75067,75769],"five":[702,1,0,0,"1a5139769baf"]},"value":{"lines":[1269,1269],"byte_range":[75076,75768],"five":[692,0,0,0,"6f4f43bfff74"]},"decoded_value_short12":"6f4f43bfff74"},"B":{"key":"edge[E07].case_C05","line":{"lines":[1333,1333],"byte_range":[117482,118322],"five":[840,1,0,0,"2b42a5fb0713"]},"value":{"lines":[1333,1333],"byte_range":[117495,118320],"five":[825,0,0,0,"b145f244732c"]},"decoded_value_short12":"94b1ebebb1d3"}},"E08":{"value":42,"status":"VALUE","cause":null,"visited":["E04","bridge_layout","0x1b"],"skipped":[],"A":{"key":"/case_cells/C05/E08","line":{"lines":[1270,1270],"byte_range":[75769,76493],"five":[724,1,0,0,"70f0882550fd"]},"value":{"lines":[1270,1270],"byte_range":[75778,76492],"five":[714,0,0,0,"9ce8a7ad9fcb"]},"decoded_value_short12":"9ce8a7ad9fcb"},"B":{"key":"edge[E08].case_C05","line":{"lines":[1352,1352],"byte_range":[133473,134335],"five":[862,1,0,0,"0295bab43915"]},"value":{"lines":[1352,1352],"byte_range":[133486,134333],"five":[847,0,0,0,"94038a1f4eb9"]},"decoded_value_short12":"99b524cd952d"}},"E09":{"value":true,"status":"VALUE","cause":null,"visited":["E05","U","parent_equal"],"skipped":[],"A":{"key":"/case_cells/C05/E09","line":{"lines":[1271,1271],"byte_range":[76493,77158],"five":[665,1,0,0,"a4dfadb4a275"]},"value":{"lines":[1271,1271],"byte_range":[76502,77157],"five":[655,0,0,0,"37b5c8fb59b8"]},"decoded_value_short12":"37b5c8fb59b8"},"B":{"key":"edge[E09].case_C05","line":{"lines":[1371,1371],"byte_range":[149495,150290],"five":[795,1,0,0,"9424a1c35f2e"]},"value":{"lines":[1371,1371],"byte_range":[149508,150288],"five":[780,0,0,0,"554303e30392"]},"decoded_value_short12":"af1404b6f155"}},"E10":{"value":[10,12,3],"status":"VALUE","cause":null,"visited":["E06","E07","interval_width"],"skipped":[],"A":{"key":"/case_cells/C05/E10","line":{"lines":[1272,1272],"byte_range":[77158,77913],"five":[755,1,0,0,"2a335b97c314"]},"value":{"lines":[1272,1272],"byte_range":[77167,77912],"five":[745,0,0,0,"bbfe3078c7f7"]},"decoded_value_short12":"bbfe3078c7f7"},"B":{"key":"edge[E10].case_C05","line":{"lines":[1390,1390],"byte_range":[165474,166368],"five":[894,1,0,0,"bb7c0940f0d8"]},"value":{"lines":[1390,1390],"byte_range":[165487,166366],"five":[879,0,0,0,"0e8684c4ed67"]},"decoded_value_short12":"4f4aa4979b18"}},"E11":{"value":false,"status":"VALUE","cause":null,"visited":["E10","interval_nonempty","Q","lower_comparison","upper_comparison"],"skipped":[],"A":{"key":"/case_cells/C05/E11","line":{"lines":[1273,1273],"byte_range":[77913,78912],"five":[999,1,0,0,"a33f76e0011f"]},"value":{"lines":[1273,1273],"byte_range":[77922,78911],"five":[989,0,0,0,"8d7d6743ede9"]},"decoded_value_short12":"8d7d6743ede9"},"B":{"key":"edge[E11].case_C05","line":{"lines":[1409,1409],"byte_range":[183446,184613],"five":[1167,1,0,0,"bc32f553aba1"]},"value":{"lines":[1409,1409],"byte_range":[183459,184611],"five":[1152,0,0,0,"9a8f3728559b"]},"decoded_value_short12":"123a56fa1da2"}},"E12":{"value":["CARDBUS",9,10,12,42,true,3,false],"status":"VALUE","cause":null,"visited":["E04","E05","E06","E07","E08","E09","E10","E11"],"skipped":["E03","0x18","0x19","0x1a","0x1b","raw32"],"A":{"key":"/case_cells/C05/E12","line":{"lines":[1274,1274],"byte_range":[78912,81142],"five":[2230,1,0,0,"8cb85e3c107c"]},"value":{"lines":[1274,1274],"byte_range":[78921,81141],"five":[2220,0,0,0,"63f217883ddf"]},"decoded_value_short12":"63f217883ddf"},"B":{"key":"edge[E12].case_C05","line":{"lines":[1428,1428],"byte_range":[212568,215212],"five":[2644,1,0,0,"1cf7db62fd33"]},"value":{"lines":[1428,1428],"byte_range":[212581,215210],"five":[2629,0,0,0,"61a25b197509"]},"decoded_value_short12":"142d05b297b4"}}}}
  "C06": {"source_view":"V0","view_origin":{"A":{"line":{"lines":[1183,1183],"byte_range":[21163,21521],"five":[358,1,0,0,"e2fabf26af31"]},"value":{"lines":[1183,1183],"byte_range":[21172,21520],"five":[348,0,0,0,"87304b287cf4"]},"decoded_value_short12":"87304b287cf4"},"B":{"line":{"lines":[1201,1201],"byte_range":[22379,22811],"five":[432,1,0,0,"c79eed6f0f32"]},"value":{"lines":[1201,1201],"byte_range":[22398,22808],"five":[410,0,0,0,"cda769c8e903"]},"decoded_value_short12":"87304b287cf4"}},"ordered_cells":{"E01":{"value":"V0","status":"VALUE","cause":null,"visited":["selected"],"skipped":[],"A":{"key":"/case_cells/C06/E01","line":{"lines":[1276,1276],"byte_range":[81149,81582],"five":[433,1,0,0,"9ad29bf96de6"]},"value":{"lines":[1276,1276],"byte_range":[81158,81581],"five":[423,0,0,0,"b303bce08cd9"]},"decoded_value_short12":"b303bce08cd9"},"B":{"key":"edge[E01].case_C06","line":{"lines":[1220,1220],"byte_range":[31035,31564],"five":[529,1,0,0,"38963b8b9152"]},"value":{"lines":[1220,1220],"byte_range":[31048,31562],"five":[514,0,0,0,"0219d4b01b93"]},"decoded_value_short12":"fc22a16a258a"}},"E02":{"value":1,"status":"VALUE","cause":null,"visited":["E01","0x0e"],"skipped":[],"A":{"key":"/case_cells/C06/E02","line":{"lines":[1277,1277],"byte_range":[81582,82143],"five":[561,1,0,0,"73b278e036ed"]},"value":{"lines":[1277,1277],"byte_range":[81591,82142],"five":[551,0,0,0,"6d16fa8fb07a"]},"decoded_value_short12":"6d16fa8fb07a"},"B":{"key":"edge[E02].case_C06","line":{"lines":[1239,1239],"byte_range":[41848,42526],"five":[678,1,0,0,"0d778cd04bfa"]},"value":{"lines":[1239,1239],"byte_range":[41861,42524],"five":[663,0,0,0,"ffd9ff0da890"]},"decoded_value_short12":"567ae6b5d07e"}},"E03":{"value":[1,0],"status":"VALUE","cause":null,"visited":["E02","low7","multifunction"],"skipped":[],"A":{"key":"/case_cells/C06/E03","line":{"lines":[1278,1278],"byte_range":[82143,82971],"five":[828,1,0,0,"d967de9a8208"]},"value":{"lines":[1278,1278],"byte_range":[82152,82970],"five":[818,0,0,0,"ea24647a484b"]},"decoded_value_short12":"ea24647a484b"},"B":{"key":"edge[E03].case_C06","line":{"lines":[1258,1258],"byte_range":[56162,57129],"five":[967,1,0,0,"5eea20037d82"]},"value":{"lines":[1258,1258],"byte_range":[56175,57127],"five":[952,0,0,0,"d408a23104fc"]},"decoded_value_short12":"baba6150fa6b"}},"E04":{"value":"BRIDGE","status":"VALUE","cause":null,"visited":["E03","classify"],"skipped":[],"A":{"key":"/case_cells/C06/E04","line":{"lines":[1279,1279],"byte_range":[82971,83546],"five":[575,1,0,0,"6981e68b4b7f"]},"value":{"lines":[1279,1279],"byte_range":[82980,83545],"five":[565,0,0,0,"891010fdfe80"]},"decoded_value_short12":"891010fdfe80"},"B":{"key":"edge[E04].case_C06","line":{"lines":[1277,1277],"byte_range":[72775,73462],"five":[687,1,0,0,"aae7b1374f5e"]},"value":{"lines":[1277,1277],"byte_range":[72788,73460],"five":[672,0,0,0,"897a96998bfc"]},"decoded_value_short12":"3cbe6c11d2bc"}},"E05":{"value":1,"status":"VALUE","cause":null,"visited":["E04","bridge_layout","0x18"],"skipped":[],"A":{"key":"/case_cells/C06/E05","line":{"lines":[1280,1280],"byte_range":[83546,84244],"five":[698,1,0,0,"5b55fce231f3"]},"value":{"lines":[1280,1280],"byte_range":[83555,84243],"five":[688,0,0,0,"9d593a9da5dd"]},"decoded_value_short12":"9d593a9da5dd"},"B":{"key":"edge[E05].case_C06","line":{"lines":[1296,1296],"byte_range":[86443,87279],"five":[836,1,0,0,"74c6401d6fb3"]},"value":{"lines":[1296,1296],"byte_range":[86456,87277],"five":[821,0,0,0,"b30f173ba57f"]},"decoded_value_short12":"c045b6c326a7"}},"E06":{"value":8,"status":"VALUE","cause":null,"visited":["E04","bridge_layout","0x19"],"skipped":[],"A":{"key":"/case_cells/C06/E06","line":{"lines":[1281,1281],"byte_range":[84244,84942],"five":[698,1,0,0,"965c37d52e61"]},"value":{"lines":[1281,1281],"byte_range":[84253,84941],"five":[688,0,0,0,"2c6d0a72fbc4"]},"decoded_value_short12":"2c6d0a72fbc4"},"B":{"key":"edge[E06].case_C06","line":{"lines":[1315,1315],"byte_range":[102381,103217],"five":[836,1,0,0,"f0384cf5c019"]},"value":{"lines":[1315,1315],"byte_range":[102394,103215],"five":[821,0,0,0,"c53200767691"]},"decoded_value_short12":"a0fc57c5981c"}},"E07":{"value":4,"status":"VALUE","cause":null,"visited":["E04","bridge_layout","0x1a"],"skipped":[],"A":{"key":"/case_cells/C06/E07","line":{"lines":[1282,1282],"byte_range":[84942,85640],"five":[698,1,0,0,"e32d9b1cf810"]},"value":{"lines":[1282,1282],"byte_range":[84951,85639],"five":[688,0,0,0,"b69b5c22c3b3"]},"decoded_value_short12":"b69b5c22c3b3"},"B":{"key":"edge[E07].case_C06","line":{"lines":[1334,1334],"byte_range":[118322,119158],"five":[836,1,0,0,"17aadd154779"]},"value":{"lines":[1334,1334],"byte_range":[118335,119156],"five":[821,0,0,0,"f0911f001b78"]},"decoded_value_short12":"f777db4cfc47"}},"E08":{"value":0,"status":"VALUE","cause":null,"visited":["E04","bridge_layout","0x1b"],"skipped":[],"A":{"key":"/case_cells/C06/E08","line":{"lines":[1283,1283],"byte_range":[85640,86360],"five":[720,1,0,0,"479e2fac1886"]},"value":{"lines":[1283,1283],"byte_range":[85649,86359],"five":[710,0,0,0,"8b3c0d3639f5"]},"decoded_value_short12":"8b3c0d3639f5"},"B":{"key":"edge[E08].case_C06","line":{"lines":[1353,1353],"byte_range":[134335,135193],"five":[858,1,0,0,"9ab35426a684"]},"value":{"lines":[1353,1353],"byte_range":[134348,135191],"five":[843,0,0,0,"8876d3443f40"]},"decoded_value_short12":"d235ecf48069"}},"E09":{"value":true,"status":"VALUE","cause":null,"visited":["E05","U","parent_equal"],"skipped":[],"A":{"key":"/case_cells/C06/E09","line":{"lines":[1284,1284],"byte_range":[86360,87025],"five":[665,1,0,0,"ad0343a6489c"]},"value":{"lines":[1284,1284],"byte_range":[86369,87024],"five":[655,0,0,0,"2c67c3ab33a4"]},"decoded_value_short12":"2c67c3ab33a4"},"B":{"key":"edge[E09].case_C06","line":{"lines":[1372,1372],"byte_range":[150290,151085],"five":[795,1,0,0,"51aa59ece329"]},"value":{"lines":[1372,1372],"byte_range":[150303,151083],"five":[780,0,0,0,"457317dde7d3"]},"decoded_value_short12":"5240609f548b"}},"E10":{"value":[8,4,0],"status":"VALUE","cause":null,"visited":["E06","E07","interval_width"],"skipped":[],"A":{"key":"/case_cells/C06/E10","line":{"lines":[1285,1285],"byte_range":[87025,87774],"five":[749,1,0,0,"b8ef6a85e137"]},"value":{"lines":[1285,1285],"byte_range":[87034,87773],"five":[739,0,0,0,"c559c612a00f"]},"decoded_value_short12":"c559c612a00f"},"B":{"key":"edge[E10].case_C06","line":{"lines":[1391,1391],"byte_range":[166368,167256],"five":[888,1,0,0,"89d9e572261e"]},"value":{"lines":[1391,1391],"byte_range":[166381,167254],"five":[873,0,0,0,"37dd8b8c7f8b"]},"decoded_value_short12":"a8026f7e841e"}},"E11":{"value":false,"status":"VALUE","cause":null,"visited":["E10","interval_nonempty"],"skipped":["Q","lower_comparison","upper_comparison"],"A":{"key":"/case_cells/C06/E11","line":{"lines":[1286,1286],"byte_range":[87774,88791],"five":[1017,1,0,0,"7578328515a1"]},"value":{"lines":[1286,1286],"byte_range":[87783,88790],"five":[1007,0,0,0,"74f58d09d7d6"]},"decoded_value_short12":"74f58d09d7d6"},"B":{"key":"edge[E11].case_C06","line":{"lines":[1410,1410],"byte_range":[184613,185798],"five":[1185,1,0,0,"6108573da789"]},"value":{"lines":[1410,1410],"byte_range":[184626,185796],"five":[1170,0,0,0,"69afc1840cee"]},"decoded_value_short12":"df0b5c1e5bb2"}},"E12":{"value":["BRIDGE",1,8,4,0,true,0,false],"status":"VALUE","cause":null,"visited":["E04","E05","E06","E07","E08","E09","E10","E11"],"skipped":["E03","0x18","0x19","0x1a","0x1b","raw32"],"A":{"key":"/case_cells/C06/E12","line":{"lines":[1287,1287],"byte_range":[88791,91007],"five":[2216,1,0,0,"981844f47e08"]},"value":{"lines":[1287,1287],"byte_range":[88800,91006],"five":[2206,0,0,0,"bd70a4a32438"]},"decoded_value_short12":"bd70a4a32438"},"B":{"key":"edge[E12].case_C06","line":{"lines":[1429,1429],"byte_range":[215212,217842],"five":[2630,1,0,0,"e1a3f2888136"]},"value":{"lines":[1429,1429],"byte_range":[215225,217840],"five":[2615,0,0,0,"659a9b09e33b"]},"decoded_value_short12":"78296c081ab1"}}}}
  "C07": {"source_view":"V0","view_origin":{"A":{"line":{"lines":[1184,1184],"byte_range":[21521,21882],"five":[361,1,0,0,"4b54a79888a5"]},"value":{"lines":[1184,1184],"byte_range":[21530,21881],"five":[351,0,0,0,"ccef60313018"]},"decoded_value_short12":"ccef60313018"},"B":{"line":{"lines":[1202,1202],"byte_range":[22811,23246],"five":[435,1,0,0,"a75b804e0bfb"]},"value":{"lines":[1202,1202],"byte_range":[22830,23243],"five":[413,0,0,0,"e920306ecba6"]},"decoded_value_short12":"ccef60313018"}},"ordered_cells":{"E01":{"value":"V0","status":"VALUE","cause":null,"visited":["selected"],"skipped":[],"A":{"key":"/case_cells/C07/E01","line":{"lines":[1289,1289],"byte_range":[91014,91447],"five":[433,1,0,0,"7c3e89a5d64b"]},"value":{"lines":[1289,1289],"byte_range":[91023,91446],"five":[423,0,0,0,"b80fe285c21f"]},"decoded_value_short12":"b80fe285c21f"},"B":{"key":"edge[E01].case_C07","line":{"lines":[1221,1221],"byte_range":[31564,32093],"five":[529,1,0,0,"2b43a381c893"]},"value":{"lines":[1221,1221],"byte_range":[31577,32091],"five":[514,0,0,0,"cb0ff01886c0"]},"decoded_value_short12":"6ec629d8f83f"}},"E02":{"value":1,"status":"VALUE","cause":null,"visited":["E01","0x0e"],"skipped":[],"A":{"key":"/case_cells/C07/E02","line":{"lines":[1290,1290],"byte_range":[91447,92008],"five":[561,1,0,0,"64f4ca1dd4bd"]},"value":{"lines":[1290,1290],"byte_range":[91456,92007],"five":[551,0,0,0,"123fe2f05b21"]},"decoded_value_short12":"123fe2f05b21"},"B":{"key":"edge[E02].case_C07","line":{"lines":[1240,1240],"byte_range":[42526,43204],"five":[678,1,0,0,"09215b38e283"]},"value":{"lines":[1240,1240],"byte_range":[42539,43202],"five":[663,0,0,0,"fa801d1ca2cf"]},"decoded_value_short12":"b9a2a1340fd7"}},"E03":{"value":[1,0],"status":"VALUE","cause":null,"visited":["E02","low7","multifunction"],"skipped":[],"A":{"key":"/case_cells/C07/E03","line":{"lines":[1291,1291],"byte_range":[92008,92836],"five":[828,1,0,0,"66523103f4d2"]},"value":{"lines":[1291,1291],"byte_range":[92017,92835],"five":[818,0,0,0,"f4a892ee0c58"]},"decoded_value_short12":"f4a892ee0c58"},"B":{"key":"edge[E03].case_C07","line":{"lines":[1259,1259],"byte_range":[57129,58096],"five":[967,1,0,0,"f5eb0998aada"]},"value":{"lines":[1259,1259],"byte_range":[57142,58094],"five":[952,0,0,0,"681d3fadb26c"]},"decoded_value_short12":"48f90e901962"}},"E04":{"value":"BRIDGE","status":"VALUE","cause":null,"visited":["E03","classify"],"skipped":[],"A":{"key":"/case_cells/C07/E04","line":{"lines":[1292,1292],"byte_range":[92836,93411],"five":[575,1,0,0,"89686d68d279"]},"value":{"lines":[1292,1292],"byte_range":[92845,93410],"five":[565,0,0,0,"d4cc9351505b"]},"decoded_value_short12":"d4cc9351505b"},"B":{"key":"edge[E04].case_C07","line":{"lines":[1278,1278],"byte_range":[73462,74149],"five":[687,1,0,0,"efcdedd0e0e6"]},"value":{"lines":[1278,1278],"byte_range":[73475,74147],"five":[672,0,0,0,"3c6fb7a8f9a3"]},"decoded_value_short12":"c6aa20f6b549"}},"E05":{"value":7,"status":"VALUE","cause":null,"visited":["E04","bridge_layout","0x18"],"skipped":[],"A":{"key":"/case_cells/C07/E05","line":{"lines":[1293,1293],"byte_range":[93411,94109],"five":[698,1,0,0,"ab9f85e0320f"]},"value":{"lines":[1293,1293],"byte_range":[93420,94108],"five":[688,0,0,0,"52941c229d23"]},"decoded_value_short12":"52941c229d23"},"B":{"key":"edge[E05].case_C07","line":{"lines":[1297,1297],"byte_range":[87279,88115],"five":[836,1,0,0,"0cba8a176325"]},"value":{"lines":[1297,1297],"byte_range":[87292,88113],"five":[821,0,0,0,"4c9063907562"]},"decoded_value_short12":"180c3f6e8580"}},"E06":{"value":0,"status":"VALUE","cause":null,"visited":["E04","bridge_layout","0x19"],"skipped":[],"A":{"key":"/case_cells/C07/E06","line":{"lines":[1294,1294],"byte_range":[94109,94807],"five":[698,1,0,0,"1180167dab8c"]},"value":{"lines":[1294,1294],"byte_range":[94118,94806],"five":[688,0,0,0,"efaed38271fb"]},"decoded_value_short12":"efaed38271fb"},"B":{"key":"edge[E06].case_C07","line":{"lines":[1316,1316],"byte_range":[103217,104053],"five":[836,1,0,0,"b5d9c631288f"]},"value":{"lines":[1316,1316],"byte_range":[103230,104051],"five":[821,0,0,0,"d86e2813f52c"]},"decoded_value_short12":"6495aa4ba706"}},"E07":{"value":255,"status":"VALUE","cause":null,"visited":["E04","bridge_layout","0x1a"],"skipped":[],"A":{"key":"/case_cells/C07/E07","line":{"lines":[1295,1295],"byte_range":[94807,95511],"five":[704,1,0,0,"86c325d97951"]},"value":{"lines":[1295,1295],"byte_range":[94816,95510],"five":[694,0,0,0,"d4287157be38"]},"decoded_value_short12":"d4287157be38"},"B":{"key":"edge[E07].case_C07","line":{"lines":[1335,1335],"byte_range":[119158,120000],"five":[842,1,0,0,"f4d1f930a728"]},"value":{"lines":[1335,1335],"byte_range":[119171,119998],"five":[827,0,0,0,"7e8648f321f0"]},"decoded_value_short12":"cbd45bf6d07a"}},"E08":{"value":255,"status":"VALUE","cause":null,"visited":["E04","bridge_layout","0x1b"],"skipped":[],"A":{"key":"/case_cells/C07/E08","line":{"lines":[1296,1296],"byte_range":[95511,96237],"five":[726,1,0,0,"30a9d9fd2324"]},"value":{"lines":[1296,1296],"byte_range":[95520,96236],"five":[716,0,0,0,"f59dd0f8741a"]},"decoded_value_short12":"f59dd0f8741a"},"B":{"key":"edge[E08].case_C07","line":{"lines":[1354,1354],"byte_range":[135193,136057],"five":[864,1,0,0,"7b0c2452dfed"]},"value":{"lines":[1354,1354],"byte_range":[135206,136055],"five":[849,0,0,0,"0ed2b2cfef63"]},"decoded_value_short12":"7e0cc449de46"}},"E09":{"value":true,"status":"VALUE","cause":null,"visited":["E05","U","parent_equal"],"skipped":[],"A":{"key":"/case_cells/C07/E09","line":{"lines":[1297,1297],"byte_range":[96237,96902],"five":[665,1,0,0,"3209d2a3512b"]},"value":{"lines":[1297,1297],"byte_range":[96246,96901],"five":[655,0,0,0,"72f9b95b0a91"]},"decoded_value_short12":"72f9b95b0a91"},"B":{"key":"edge[E09].case_C07","line":{"lines":[1373,1373],"byte_range":[151085,151880],"five":[795,1,0,0,"60062ee2c224"]},"value":{"lines":[1373,1373],"byte_range":[151098,151878],"five":[780,0,0,0,"ad46e77576d7"]},"decoded_value_short12":"73f8b5f00e2e"}},"E10":{"value":[0,255,256],"status":"VALUE","cause":null,"visited":["E06","E07","interval_width"],"skipped":[],"A":{"key":"/case_cells/C07/E10","line":{"lines":[1298,1298],"byte_range":[96902,97663],"five":[761,1,0,0,"fcc0f78a2627"]},"value":{"lines":[1298,1298],"byte_range":[96911,97662],"five":[751,0,0,0,"0e3dce3f9c67"]},"decoded_value_short12":"0e3dce3f9c67"},"B":{"key":"edge[E10].case_C07","line":{"lines":[1392,1392],"byte_range":[167256,168156],"five":[900,1,0,0,"44728a2cf4af"]},"value":{"lines":[1392,1392],"byte_range":[167269,168154],"five":[885,0,0,0,"bb4ec1856147"]},"decoded_value_short12":"6bbcf586397e"}},"E11":{"value":true,"status":"VALUE","cause":null,"visited":["E10","interval_nonempty","Q","lower_comparison","upper_comparison"],"skipped":[],"A":{"key":"/case_cells/C07/E11","line":{"lines":[1299,1299],"byte_range":[97663,98662],"five":[999,1,0,0,"7f9792be22cb"]},"value":{"lines":[1299,1299],"byte_range":[97672,98661],"five":[989,0,0,0,"3bc79f488d17"]},"decoded_value_short12":"3bc79f488d17"},"B":{"key":"edge[E11].case_C07","line":{"lines":[1411,1411],"byte_range":[185798,186965],"five":[1167,1,0,0,"81da32d8418a"]},"value":{"lines":[1411,1411],"byte_range":[185811,186963],"five":[1152,0,0,0,"61e49156f2d9"]},"decoded_value_short12":"69c425e7e96a"}},"E12":{"value":["BRIDGE",7,0,255,255,true,256,true],"status":"VALUE","cause":null,"visited":["E04","E05","E06","E07","E08","E09","E10","E11"],"skipped":["E03","0x18","0x19","0x1a","0x1b","raw32"],"A":{"key":"/case_cells/C07/E12","line":{"lines":[1300,1300],"byte_range":[98662,100895],"five":[2233,1,0,0,"0dd63b13ca69"]},"value":{"lines":[1300,1300],"byte_range":[98671,100894],"five":[2223,0,0,0,"56bfd39174e8"]},"decoded_value_short12":"56bfd39174e8"},"B":{"key":"edge[E12].case_C07","line":{"lines":[1430,1430],"byte_range":[217842,220489],"five":[2647,1,0,0,"5a3e17046823"]},"value":{"lines":[1430,1430],"byte_range":[217855,220487],"five":[2632,0,0,0,"6a94a84c885a"]},"decoded_value_short12":"31cd39744e2f"}}}}
  "C08": {"source_view":"V0","view_origin":{"A":{"line":{"lines":[1185,1185],"byte_range":[21882,22244],"five":[362,1,0,0,"14d2892ff18c"]},"value":{"lines":[1185,1185],"byte_range":[21891,22243],"five":[352,0,0,0,"3774fd47df0a"]},"decoded_value_short12":"3774fd47df0a"},"B":{"line":{"lines":[1203,1203],"byte_range":[23246,23682],"five":[436,1,0,0,"fbd371a6c594"]},"value":{"lines":[1203,1203],"byte_range":[23265,23679],"five":[414,0,0,0,"d0f1fdb139c6"]},"decoded_value_short12":"3774fd47df0a"}},"ordered_cells":{"E01":{"value":"V0","status":"VALUE","cause":null,"visited":["selected"],"skipped":[],"A":{"key":"/case_cells/C08/E01","line":{"lines":[1302,1302],"byte_range":[100902,101335],"five":[433,1,0,0,"191a8a22b872"]},"value":{"lines":[1302,1302],"byte_range":[100911,101334],"five":[423,0,0,0,"be7a54e2c028"]},"decoded_value_short12":"be7a54e2c028"},"B":{"key":"edge[E01].case_C08","line":{"lines":[1222,1222],"byte_range":[32093,32622],"five":[529,1,0,0,"6c1d770e4e75"]},"value":{"lines":[1222,1222],"byte_range":[32106,32620],"five":[514,0,0,0,"4645ab101398"]},"decoded_value_short12":"77b2dc1e1720"}},"E02":{"value":0,"status":"VALUE","cause":null,"visited":["E01","0x0e"],"skipped":[],"A":{"key":"/case_cells/C08/E02","line":{"lines":[1303,1303],"byte_range":[101335,101896],"five":[561,1,0,0,"b7c0f511bb20"]},"value":{"lines":[1303,1303],"byte_range":[101344,101895],"five":[551,0,0,0,"82b2a1218195"]},"decoded_value_short12":"82b2a1218195"},"B":{"key":"edge[E02].case_C08","line":{"lines":[1241,1241],"byte_range":[43204,43882],"five":[678,1,0,0,"d9c5e497a6e3"]},"value":{"lines":[1241,1241],"byte_range":[43217,43880],"five":[663,0,0,0,"10df342bdc71"]},"decoded_value_short12":"69982445e43a"}},"E03":{"value":[0,0],"status":"VALUE","cause":null,"visited":["E02","low7","multifunction"],"skipped":[],"A":{"key":"/case_cells/C08/E03","line":{"lines":[1304,1304],"byte_range":[101896,102724],"five":[828,1,0,0,"2336f59a9183"]},"value":{"lines":[1304,1304],"byte_range":[101905,102723],"five":[818,0,0,0,"457821f42107"]},"decoded_value_short12":"457821f42107"},"B":{"key":"edge[E03].case_C08","line":{"lines":[1260,1260],"byte_range":[58096,59063],"five":[967,1,0,0,"572a15f4e815"]},"value":{"lines":[1260,1260],"byte_range":[58109,59061],"five":[952,0,0,0,"74a81bb07615"]},"decoded_value_short12":"670b9821b051"}},"E04":{"value":"BAR2","status":"VALUE","cause":null,"visited":["E03","classify"],"skipped":[],"A":{"key":"/case_cells/C08/E04","line":{"lines":[1305,1305],"byte_range":[102724,103293],"five":[569,1,0,0,"b1031ba8cb30"]},"value":{"lines":[1305,1305],"byte_range":[102733,103292],"five":[559,0,0,0,"4486208df82e"]},"decoded_value_short12":"4486208df82e"},"B":{"key":"edge[E04].case_C08","line":{"lines":[1279,1279],"byte_range":[74149,74830],"five":[681,1,0,0,"c838615abcd1"]},"value":{"lines":[1279,1279],"byte_range":[74162,74828],"five":[666,0,0,0,"8b6b93ee73b2"]},"decoded_value_short12":"7dc1ac3cfda6"}},"E05":{"value":null,"status":"LAYOUT_GUARD","cause":{"reason":"LAYOUT_GUARD","origin_edge":"E05","field":"bridge_layout","source_key":"/case_cells/C08/E05/calculation/bridge_layout"},"visited":["E04","bridge_layout"],"skipped":["0x18"],"A":{"key":"/case_cells/C08/E05","line":{"lines":[1306,1306],"byte_range":[103293,104054],"five":[761,1,0,0,"4f71cabf20a3"]},"value":{"lines":[1306,1306],"byte_range":[103302,104053],"five":[751,0,0,0,"d5cd289c3f42"]},"decoded_value_short12":"d5cd289c3f42"},"B":{"key":"edge[E05].case_C08","line":{"lines":[1298,1298],"byte_range":[88115,89009],"five":[894,1,0,0,"b191c09e46bd"]},"value":{"lines":[1298,1298],"byte_range":[88128,89007],"five":[879,0,0,0,"6b25c99a3845"]},"decoded_value_short12":"0a122c91945e"}},"E06":{"value":null,"status":"LAYOUT_GUARD","cause":{"reason":"LAYOUT_GUARD","origin_edge":"E06","field":"bridge_layout","source_key":"/case_cells/C08/E06/calculation/bridge_layout"},"visited":["E04","bridge_layout"],"skipped":["0x19"],"A":{"key":"/case_cells/C08/E06","line":{"lines":[1307,1307],"byte_range":[104054,104815],"five":[761,1,0,0,"3d35dd832500"]},"value":{"lines":[1307,1307],"byte_range":[104063,104814],"five":[751,0,0,0,"95373ec632ff"]},"decoded_value_short12":"95373ec632ff"},"B":{"key":"edge[E06].case_C08","line":{"lines":[1317,1317],"byte_range":[104053,104947],"five":[894,1,0,0,"517a028f7435"]},"value":{"lines":[1317,1317],"byte_range":[104066,104945],"five":[879,0,0,0,"fc72b6a3b63e"]},"decoded_value_short12":"4b37d87948cf"}},"E07":{"value":null,"status":"LAYOUT_GUARD","cause":{"reason":"LAYOUT_GUARD","origin_edge":"E07","field":"bridge_layout","source_key":"/case_cells/C08/E07/calculation/bridge_layout"},"visited":["E04","bridge_layout"],"skipped":["0x1a"],"A":{"key":"/case_cells/C08/E07","line":{"lines":[1308,1308],"byte_range":[104815,105576],"five":[761,1,0,0,"dda34e2651bf"]},"value":{"lines":[1308,1308],"byte_range":[104824,105575],"five":[751,0,0,0,"d633eccdcb2b"]},"decoded_value_short12":"d633eccdcb2b"},"B":{"key":"edge[E07].case_C08","line":{"lines":[1336,1336],"byte_range":[120000,120894],"five":[894,1,0,0,"413709df121f"]},"value":{"lines":[1336,1336],"byte_range":[120013,120892],"five":[879,0,0,0,"2326b606787e"]},"decoded_value_short12":"71b072068613"}},"E08":{"value":null,"status":"LAYOUT_GUARD","cause":{"reason":"LAYOUT_GUARD","origin_edge":"E08","field":"bridge_layout","source_key":"/case_cells/C08/E08/calculation/bridge_layout"},"visited":["E04","bridge_layout"],"skipped":["0x1b"],"A":{"key":"/case_cells/C08/E08","line":{"lines":[1309,1309],"byte_range":[105576,106348],"five":[772,1,0,0,"e94079012060"]},"value":{"lines":[1309,1309],"byte_range":[105585,106347],"five":[762,0,0,0,"7e6083f00459"]},"decoded_value_short12":"7e6083f00459"},"B":{"key":"edge[E08].case_C08","line":{"lines":[1355,1355],"byte_range":[136057,136962],"five":[905,1,0,0,"59712c8317d4"]},"value":{"lines":[1355,1355],"byte_range":[136070,136960],"five":[890,0,0,0,"17696dde26eb"]},"decoded_value_short12":"8a3a01690dcd"}},"E09":{"value":null,"status":"LAYOUT_GUARD","cause":{"reason":"LAYOUT_GUARD","origin_edge":"E05","field":"bridge_layout","source_key":"/case_cells/C08/E05/calculation/bridge_layout","via":"E05"},"visited":["E05"],"skipped":["U","parent_equal"],"A":{"key":"/case_cells/C08/E09","line":{"lines":[1310,1310],"byte_range":[106348,107123],"five":[775,1,0,0,"78387bb9e1e0"]},"value":{"lines":[1310,1310],"byte_range":[106357,107122],"five":[765,0,0,0,"d79372e7b03f"]},"decoded_value_short12":"d79372e7b03f"},"B":{"key":"edge[E09].case_C08","line":{"lines":[1374,1374],"byte_range":[151880,152790],"five":[910,1,0,0,"4f8435a0e612"]},"value":{"lines":[1374,1374],"byte_range":[151893,152788],"five":[895,0,0,0,"d6fbdae71087"]},"decoded_value_short12":"8f5bc1b744f1"}},"E10":{"value":null,"status":"LAYOUT_GUARD","cause":{"reason":"LAYOUT_GUARD","origin_edge":"E06","field":"bridge_layout","source_key":"/case_cells/C08/E06/calculation/bridge_layout","via":"E06"},"visited":["E06"],"skipped":["E07","interval_width"],"A":{"key":"/case_cells/C08/E10","line":{"lines":[1311,1311],"byte_range":[107123,107939],"five":[816,1,0,0,"aade9d393ba0"]},"value":{"lines":[1311,1311],"byte_range":[107132,107938],"five":[806,0,0,0,"e790f451731e"]},"decoded_value_short12":"e790f451731e"},"B":{"key":"edge[E10].case_C08","line":{"lines":[1393,1393],"byte_range":[168156,169108],"five":[952,1,0,0,"c80929742f9c"]},"value":{"lines":[1393,1393],"byte_range":[168169,169106],"five":[937,0,0,0,"8580e4edad9c"]},"decoded_value_short12":"c6848824c5c0"}},"E11":{"value":null,"status":"LAYOUT_GUARD","cause":{"reason":"LAYOUT_GUARD","origin_edge":"E06","field":"bridge_layout","source_key":"/case_cells/C08/E06/calculation/bridge_layout","via":"E10"},"visited":["E10"],"skipped":["interval_nonempty","Q","lower_comparison","upper_comparison"],"A":{"key":"/case_cells/C08/E11","line":{"lines":[1312,1312],"byte_range":[107939,109046],"five":[1107,1,0,0,"627dc1813ddd"]},"value":{"lines":[1312,1312],"byte_range":[107948,109045],"five":[1097,0,0,0,"f884064e6fd4"]},"decoded_value_short12":"f884064e6fd4"},"B":{"key":"edge[E11].case_C08","line":{"lines":[1412,1412],"byte_range":[186965,188245],"five":[1280,1,0,0,"a31bfddaca9d"]},"value":{"lines":[1412,1412],"byte_range":[186978,188243],"five":[1265,0,0,0,"052e0b63c5c9"]},"decoded_value_short12":"20faa780a38e"}},"E12":{"value":["BAR2",305419896],"status":"VALUE","cause":null,"visited":["E04","0x18","0x19","0x1a","0x1b","raw32"],"skipped":["E03","E05","E06","E07","E08","E09","E10","E11"],"A":{"key":"/case_cells/C08/E12","line":{"lines":[1313,1313],"byte_range":[109046,111162],"five":[2116,1,0,0,"92f3c3996809"]},"value":{"lines":[1313,1313],"byte_range":[109055,111161],"five":[2106,0,0,0,"3bff36d55359"]},"decoded_value_short12":"3bff36d55359"},"B":{"key":"edge[E12].case_C08","line":{"lines":[1431,1431],"byte_range":[220489,222997],"five":[2508,1,0,0,"05b83fec539a"]},"value":{"lines":[1431,1431],"byte_range":[220502,222995],"five":[2493,0,0,0,"66a0bab323eb"]},"decoded_value_short12":"5ae84d448f11"}}}}
  "C09": {"source_view":"V0","view_origin":{"A":{"line":{"lines":[1186,1186],"byte_range":[22244,22607],"five":[363,1,0,0,"7bd8df1cb4a0"]},"value":{"lines":[1186,1186],"byte_range":[22253,22606],"five":[353,0,0,0,"21098ea549ec"]},"decoded_value_short12":"21098ea549ec"},"B":{"line":{"lines":[1204,1204],"byte_range":[23682,24119],"five":[437,1,0,0,"8022e9b8c87f"]},"value":{"lines":[1204,1204],"byte_range":[23701,24116],"five":[415,0,0,0,"c7a9aeb7a705"]},"decoded_value_short12":"21098ea549ec"}},"ordered_cells":{"E01":{"value":"V0","status":"VALUE","cause":null,"visited":["selected"],"skipped":[],"A":{"key":"/case_cells/C09/E01","line":{"lines":[1315,1315],"byte_range":[111169,111602],"five":[433,1,0,0,"eac436b472f0"]},"value":{"lines":[1315,1315],"byte_range":[111178,111601],"five":[423,0,0,0,"e6773ad1bf2b"]},"decoded_value_short12":"e6773ad1bf2b"},"B":{"key":"edge[E01].case_C09","line":{"lines":[1223,1223],"byte_range":[32622,33151],"five":[529,1,0,0,"2246e06c3143"]},"value":{"lines":[1223,1223],"byte_range":[32635,33149],"five":[514,0,0,0,"093adc305ca8"]},"decoded_value_short12":"ca2f566e859d"}},"E02":{"value":128,"status":"VALUE","cause":null,"visited":["E01","0x0e"],"skipped":[],"A":{"key":"/case_cells/C09/E02","line":{"lines":[1316,1316],"byte_range":[111602,112169],"five":[567,1,0,0,"d591da8ce0d6"]},"value":{"lines":[1316,1316],"byte_range":[111611,112168],"five":[557,0,0,0,"bbb85be3bbc1"]},"decoded_value_short12":"bbb85be3bbc1"},"B":{"key":"edge[E02].case_C09","line":{"lines":[1242,1242],"byte_range":[43882,44566],"five":[684,1,0,0,"b0d1a6b434b9"]},"value":{"lines":[1242,1242],"byte_range":[43895,44564],"five":[669,0,0,0,"49a30db5784e"]},"decoded_value_short12":"7eceb2deff35"}},"E03":{"value":[0,1],"status":"VALUE","cause":null,"visited":["E02","low7","multifunction"],"skipped":[],"A":{"key":"/case_cells/C09/E03","line":{"lines":[1317,1317],"byte_range":[112169,112999],"five":[830,1,0,0,"15b9704828b1"]},"value":{"lines":[1317,1317],"byte_range":[112178,112998],"five":[820,0,0,0,"84c2375600b7"]},"decoded_value_short12":"84c2375600b7"},"B":{"key":"edge[E03].case_C09","line":{"lines":[1261,1261],"byte_range":[59063,60032],"five":[969,1,0,0,"0769a7cb1fbd"]},"value":{"lines":[1261,1261],"byte_range":[59076,60030],"five":[954,0,0,0,"100814f2adf5"]},"decoded_value_short12":"fdb018f8093f"}},"E04":{"value":"BAR2","status":"VALUE","cause":null,"visited":["E03","classify"],"skipped":[],"A":{"key":"/case_cells/C09/E04","line":{"lines":[1318,1318],"byte_range":[112999,113568],"five":[569,1,0,0,"a5c58f41d060"]},"value":{"lines":[1318,1318],"byte_range":[113008,113567],"five":[559,0,0,0,"65cf88b497c4"]},"decoded_value_short12":"65cf88b497c4"},"B":{"key":"edge[E04].case_C09","line":{"lines":[1280,1280],"byte_range":[74830,75511],"five":[681,1,0,0,"c853d86b5c6d"]},"value":{"lines":[1280,1280],"byte_range":[74843,75509],"five":[666,0,0,0,"a00801e95bfc"]},"decoded_value_short12":"ce463fbda602"}},"E05":{"value":null,"status":"LAYOUT_GUARD","cause":{"reason":"LAYOUT_GUARD","origin_edge":"E05","field":"bridge_layout","source_key":"/case_cells/C09/E05/calculation/bridge_layout"},"visited":["E04","bridge_layout"],"skipped":["0x18"],"A":{"key":"/case_cells/C09/E05","line":{"lines":[1319,1319],"byte_range":[113568,114329],"five":[761,1,0,0,"a419af32204d"]},"value":{"lines":[1319,1319],"byte_range":[113577,114328],"five":[751,0,0,0,"cdd384a9562c"]},"decoded_value_short12":"cdd384a9562c"},"B":{"key":"edge[E05].case_C09","line":{"lines":[1299,1299],"byte_range":[89009,89903],"five":[894,1,0,0,"d7055fa9139a"]},"value":{"lines":[1299,1299],"byte_range":[89022,89901],"five":[879,0,0,0,"03ef30145bd7"]},"decoded_value_short12":"20bff085ac72"}},"E06":{"value":null,"status":"LAYOUT_GUARD","cause":{"reason":"LAYOUT_GUARD","origin_edge":"E06","field":"bridge_layout","source_key":"/case_cells/C09/E06/calculation/bridge_layout"},"visited":["E04","bridge_layout"],"skipped":["0x19"],"A":{"key":"/case_cells/C09/E06","line":{"lines":[1320,1320],"byte_range":[114329,115090],"five":[761,1,0,0,"54a250b2e4fc"]},"value":{"lines":[1320,1320],"byte_range":[114338,115089],"five":[751,0,0,0,"c0502cb2f008"]},"decoded_value_short12":"c0502cb2f008"},"B":{"key":"edge[E06].case_C09","line":{"lines":[1318,1318],"byte_range":[104947,105841],"five":[894,1,0,0,"dc3d792dfda0"]},"value":{"lines":[1318,1318],"byte_range":[104960,105839],"five":[879,0,0,0,"ba98a91831b1"]},"decoded_value_short12":"0144a5c40372"}},"E07":{"value":null,"status":"LAYOUT_GUARD","cause":{"reason":"LAYOUT_GUARD","origin_edge":"E07","field":"bridge_layout","source_key":"/case_cells/C09/E07/calculation/bridge_layout"},"visited":["E04","bridge_layout"],"skipped":["0x1a"],"A":{"key":"/case_cells/C09/E07","line":{"lines":[1321,1321],"byte_range":[115090,115851],"five":[761,1,0,0,"3945155bdee3"]},"value":{"lines":[1321,1321],"byte_range":[115099,115850],"five":[751,0,0,0,"58062a500d93"]},"decoded_value_short12":"58062a500d93"},"B":{"key":"edge[E07].case_C09","line":{"lines":[1337,1337],"byte_range":[120894,121788],"five":[894,1,0,0,"a490b07b1cff"]},"value":{"lines":[1337,1337],"byte_range":[120907,121786],"five":[879,0,0,0,"5dbf679d7ca1"]},"decoded_value_short12":"0da3b4a7412e"}},"E08":{"value":null,"status":"LAYOUT_GUARD","cause":{"reason":"LAYOUT_GUARD","origin_edge":"E08","field":"bridge_layout","source_key":"/case_cells/C09/E08/calculation/bridge_layout"},"visited":["E04","bridge_layout"],"skipped":["0x1b"],"A":{"key":"/case_cells/C09/E08","line":{"lines":[1322,1322],"byte_range":[115851,116623],"five":[772,1,0,0,"8ab83206e2a1"]},"value":{"lines":[1322,1322],"byte_range":[115860,116622],"five":[762,0,0,0,"15599bd3e653"]},"decoded_value_short12":"15599bd3e653"},"B":{"key":"edge[E08].case_C09","line":{"lines":[1356,1356],"byte_range":[136962,137867],"five":[905,1,0,0,"9b87b5fb9c5a"]},"value":{"lines":[1356,1356],"byte_range":[136975,137865],"five":[890,0,0,0,"03de1297296a"]},"decoded_value_short12":"24e24976a7d6"}},"E09":{"value":null,"status":"LAYOUT_GUARD","cause":{"reason":"LAYOUT_GUARD","origin_edge":"E05","field":"bridge_layout","source_key":"/case_cells/C09/E05/calculation/bridge_layout","via":"E05"},"visited":["E05"],"skipped":["U","parent_equal"],"A":{"key":"/case_cells/C09/E09","line":{"lines":[1323,1323],"byte_range":[116623,117398],"five":[775,1,0,0,"4eb3c462b9d3"]},"value":{"lines":[1323,1323],"byte_range":[116632,117397],"five":[765,0,0,0,"97a9e3942982"]},"decoded_value_short12":"97a9e3942982"},"B":{"key":"edge[E09].case_C09","line":{"lines":[1375,1375],"byte_range":[152790,153700],"five":[910,1,0,0,"7a6497cac949"]},"value":{"lines":[1375,1375],"byte_range":[152803,153698],"five":[895,0,0,0,"a3952ec9de2d"]},"decoded_value_short12":"29cac1aae23a"}},"E10":{"value":null,"status":"LAYOUT_GUARD","cause":{"reason":"LAYOUT_GUARD","origin_edge":"E06","field":"bridge_layout","source_key":"/case_cells/C09/E06/calculation/bridge_layout","via":"E06"},"visited":["E06"],"skipped":["E07","interval_width"],"A":{"key":"/case_cells/C09/E10","line":{"lines":[1324,1324],"byte_range":[117398,118214],"five":[816,1,0,0,"506796d3172e"]},"value":{"lines":[1324,1324],"byte_range":[117407,118213],"five":[806,0,0,0,"23558f15a47b"]},"decoded_value_short12":"23558f15a47b"},"B":{"key":"edge[E10].case_C09","line":{"lines":[1394,1394],"byte_range":[169108,170060],"five":[952,1,0,0,"19329b371dae"]},"value":{"lines":[1394,1394],"byte_range":[169121,170058],"five":[937,0,0,0,"27579bd4057b"]},"decoded_value_short12":"04df0b5b790e"}},"E11":{"value":null,"status":"LAYOUT_GUARD","cause":{"reason":"LAYOUT_GUARD","origin_edge":"E06","field":"bridge_layout","source_key":"/case_cells/C09/E06/calculation/bridge_layout","via":"E10"},"visited":["E10"],"skipped":["interval_nonempty","Q","lower_comparison","upper_comparison"],"A":{"key":"/case_cells/C09/E11","line":{"lines":[1325,1325],"byte_range":[118214,119321],"five":[1107,1,0,0,"03f21d7c0073"]},"value":{"lines":[1325,1325],"byte_range":[118223,119320],"five":[1097,0,0,0,"ba9e9013fc1d"]},"decoded_value_short12":"ba9e9013fc1d"},"B":{"key":"edge[E11].case_C09","line":{"lines":[1413,1413],"byte_range":[188245,189525],"five":[1280,1,0,0,"90d60ca31bd8"]},"value":{"lines":[1413,1413],"byte_range":[188258,189523],"five":[1265,0,0,0,"7d5ef37451b7"]},"decoded_value_short12":"e1c4279b955c"}},"E12":{"value":["BAR2",3405692928],"status":"VALUE","cause":null,"visited":["E04","0x18","0x19","0x1a","0x1b","raw32"],"skipped":["E03","E05","E06","E07","E08","E09","E10","E11"],"A":{"key":"/case_cells/C09/E12","line":{"lines":[1326,1326],"byte_range":[119321,121441],"five":[2120,1,0,0,"8071f27af468"]},"value":{"lines":[1326,1326],"byte_range":[119330,121440],"five":[2110,0,0,0,"5b8523e028e9"]},"decoded_value_short12":"5b8523e028e9"},"B":{"key":"edge[E12].case_C09","line":{"lines":[1432,1432],"byte_range":[222997,225509],"five":[2512,1,0,0,"8b98c9fb6ab9"]},"value":{"lines":[1432,1432],"byte_range":[223010,225507],"five":[2497,0,0,0,"172b3013ec47"]},"decoded_value_short12":"37ff68480789"}}}}
  "C10": {"source_view":"V0","view_origin":{"A":{"line":{"lines":[1187,1187],"byte_range":[22607,22962],"five":[355,1,0,0,"4c139d171bbe"]},"value":{"lines":[1187,1187],"byte_range":[22616,22961],"five":[345,0,0,0,"5214f3da0d1a"]},"decoded_value_short12":"5214f3da0d1a"},"B":{"line":{"lines":[1205,1205],"byte_range":[24119,24548],"five":[429,1,0,0,"cca2a5e2126b"]},"value":{"lines":[1205,1205],"byte_range":[24138,24545],"five":[407,0,0,0,"4137b9db8c53"]},"decoded_value_short12":"5214f3da0d1a"}},"ordered_cells":{"E01":{"value":"V0","status":"VALUE","cause":null,"visited":["selected"],"skipped":[],"A":{"key":"/case_cells/C10/E01","line":{"lines":[1328,1328],"byte_range":[121448,121881],"five":[433,1,0,0,"ec1a05803d11"]},"value":{"lines":[1328,1328],"byte_range":[121457,121880],"five":[423,0,0,0,"db3b8afb37bb"]},"decoded_value_short12":"db3b8afb37bb"},"B":{"key":"edge[E01].case_C10","line":{"lines":[1224,1224],"byte_range":[33151,33680],"five":[529,1,0,0,"4b75a54b9635"]},"value":{"lines":[1224,1224],"byte_range":[33164,33678],"five":[514,0,0,0,"a37832ffdaa1"]},"decoded_value_short12":"552df2ea0a7f"}},"E02":{"value":3,"status":"VALUE","cause":null,"visited":["E01","0x0e"],"skipped":[],"A":{"key":"/case_cells/C10/E02","line":{"lines":[1329,1329],"byte_range":[121881,122442],"five":[561,1,0,0,"d5c6dcb5096d"]},"value":{"lines":[1329,1329],"byte_range":[121890,122441],"five":[551,0,0,0,"bce4d9b8c1bd"]},"decoded_value_short12":"bce4d9b8c1bd"},"B":{"key":"edge[E02].case_C10","line":{"lines":[1243,1243],"byte_range":[44566,45244],"five":[678,1,0,0,"1733cab5a84b"]},"value":{"lines":[1243,1243],"byte_range":[44579,45242],"five":[663,0,0,0,"51dc17745e3e"]},"decoded_value_short12":"405d0f43cd04"}},"E03":{"value":[3,0],"status":"VALUE","cause":null,"visited":["E02","low7","multifunction"],"skipped":[],"A":{"key":"/case_cells/C10/E03","line":{"lines":[1330,1330],"byte_range":[122442,123270],"five":[828,1,0,0,"d4039fb5e1f1"]},"value":{"lines":[1330,1330],"byte_range":[122451,123269],"five":[818,0,0,0,"a9aa5ebe13b9"]},"decoded_value_short12":"a9aa5ebe13b9"},"B":{"key":"edge[E03].case_C10","line":{"lines":[1262,1262],"byte_range":[60032,60999],"five":[967,1,0,0,"4a6366f83bd2"]},"value":{"lines":[1262,1262],"byte_range":[60045,60997],"five":[952,0,0,0,"10f749cfa4c6"]},"decoded_value_short12":"d8388044ed6c"}},"E04":{"value":"OTHER","status":"VALUE","cause":null,"visited":["E03","classify"],"skipped":[],"A":{"key":"/case_cells/C10/E04","line":{"lines":[1331,1331],"byte_range":[123270,123841],"five":[571,1,0,0,"0f1e7116fbe6"]},"value":{"lines":[1331,1331],"byte_range":[123279,123840],"five":[561,0,0,0,"5b90d812f7fc"]},"decoded_value_short12":"5b90d812f7fc"},"B":{"key":"edge[E04].case_C10","line":{"lines":[1281,1281],"byte_range":[75511,76192],"five":[681,1,0,0,"d4629fea6da6"]},"value":{"lines":[1281,1281],"byte_range":[75524,76190],"five":[666,0,0,0,"4598da6a84d8"]},"decoded_value_short12":"7ec5764cc6c4"}},"E05":{"value":null,"status":"LAYOUT_GUARD","cause":{"reason":"LAYOUT_GUARD","origin_edge":"E05","field":"bridge_layout","source_key":"/case_cells/C10/E05/calculation/bridge_layout"},"visited":["E04","bridge_layout"],"skipped":["0x18"],"A":{"key":"/case_cells/C10/E05","line":{"lines":[1332,1332],"byte_range":[123841,124603],"five":[762,1,0,0,"c7bb61b57b77"]},"value":{"lines":[1332,1332],"byte_range":[123850,124602],"five":[752,0,0,0,"db43d534c949"]},"decoded_value_short12":"db43d534c949"},"B":{"key":"edge[E05].case_C10","line":{"lines":[1300,1300],"byte_range":[89903,90798],"five":[895,1,0,0,"3ff57d9b121f"]},"value":{"lines":[1300,1300],"byte_range":[89916,90796],"five":[880,0,0,0,"83d5bd1686f3"]},"decoded_value_short12":"0c6ecd1f89a3"}},"E06":{"value":null,"status":"LAYOUT_GUARD","cause":{"reason":"LAYOUT_GUARD","origin_edge":"E06","field":"bridge_layout","source_key":"/case_cells/C10/E06/calculation/bridge_layout"},"visited":["E04","bridge_layout"],"skipped":["0x19"],"A":{"key":"/case_cells/C10/E06","line":{"lines":[1333,1333],"byte_range":[124603,125365],"five":[762,1,0,0,"e8f1fad6cc51"]},"value":{"lines":[1333,1333],"byte_range":[124612,125364],"five":[752,0,0,0,"5492ed437e2c"]},"decoded_value_short12":"5492ed437e2c"},"B":{"key":"edge[E06].case_C10","line":{"lines":[1319,1319],"byte_range":[105841,106736],"five":[895,1,0,0,"38a9a276e401"]},"value":{"lines":[1319,1319],"byte_range":[105854,106734],"five":[880,0,0,0,"563dee44ad85"]},"decoded_value_short12":"a97c62fddb9e"}},"E07":{"value":null,"status":"LAYOUT_GUARD","cause":{"reason":"LAYOUT_GUARD","origin_edge":"E07","field":"bridge_layout","source_key":"/case_cells/C10/E07/calculation/bridge_layout"},"visited":["E04","bridge_layout"],"skipped":["0x1a"],"A":{"key":"/case_cells/C10/E07","line":{"lines":[1334,1334],"byte_range":[125365,126127],"five":[762,1,0,0,"07d773766dd8"]},"value":{"lines":[1334,1334],"byte_range":[125374,126126],"five":[752,0,0,0,"68f74733134e"]},"decoded_value_short12":"68f74733134e"},"B":{"key":"edge[E07].case_C10","line":{"lines":[1338,1338],"byte_range":[121788,122683],"five":[895,1,0,0,"75d591f6891d"]},"value":{"lines":[1338,1338],"byte_range":[121801,122681],"five":[880,0,0,0,"cf6d68de8a0e"]},"decoded_value_short12":"1e22b3d6fc41"}},"E08":{"value":null,"status":"LAYOUT_GUARD","cause":{"reason":"LAYOUT_GUARD","origin_edge":"E08","field":"bridge_layout","source_key":"/case_cells/C10/E08/calculation/bridge_layout"},"visited":["E04","bridge_layout"],"skipped":["0x1b"],"A":{"key":"/case_cells/C10/E08","line":{"lines":[1335,1335],"byte_range":[126127,126900],"five":[773,1,0,0,"fefd91044e8f"]},"value":{"lines":[1335,1335],"byte_range":[126136,126899],"five":[763,0,0,0,"30750abb8f08"]},"decoded_value_short12":"30750abb8f08"},"B":{"key":"edge[E08].case_C10","line":{"lines":[1357,1357],"byte_range":[137867,138773],"five":[906,1,0,0,"91a18e259ecb"]},"value":{"lines":[1357,1357],"byte_range":[137880,138771],"five":[891,0,0,0,"4a267dfe4c52"]},"decoded_value_short12":"cb409881c32e"}},"E09":{"value":null,"status":"LAYOUT_GUARD","cause":{"reason":"LAYOUT_GUARD","origin_edge":"E05","field":"bridge_layout","source_key":"/case_cells/C10/E05/calculation/bridge_layout","via":"E05"},"visited":["E05"],"skipped":["U","parent_equal"],"A":{"key":"/case_cells/C10/E09","line":{"lines":[1336,1336],"byte_range":[126900,127675],"five":[775,1,0,0,"2a2adb74f23c"]},"value":{"lines":[1336,1336],"byte_range":[126909,127674],"five":[765,0,0,0,"13c5344264b3"]},"decoded_value_short12":"13c5344264b3"},"B":{"key":"edge[E09].case_C10","line":{"lines":[1376,1376],"byte_range":[153700,154610],"five":[910,1,0,0,"70c4fb9d45e7"]},"value":{"lines":[1376,1376],"byte_range":[153713,154608],"five":[895,0,0,0,"e5fecc3a27a1"]},"decoded_value_short12":"003260e556b1"}},"E10":{"value":null,"status":"LAYOUT_GUARD","cause":{"reason":"LAYOUT_GUARD","origin_edge":"E06","field":"bridge_layout","source_key":"/case_cells/C10/E06/calculation/bridge_layout","via":"E06"},"visited":["E06"],"skipped":["E07","interval_width"],"A":{"key":"/case_cells/C10/E10","line":{"lines":[1337,1337],"byte_range":[127675,128491],"five":[816,1,0,0,"58b7c25c3a06"]},"value":{"lines":[1337,1337],"byte_range":[127684,128490],"five":[806,0,0,0,"fb41aab29de6"]},"decoded_value_short12":"fb41aab29de6"},"B":{"key":"edge[E10].case_C10","line":{"lines":[1395,1395],"byte_range":[170060,171012],"five":[952,1,0,0,"0bf4e94e5b20"]},"value":{"lines":[1395,1395],"byte_range":[170073,171010],"five":[937,0,0,0,"e7c555b5e9ec"]},"decoded_value_short12":"e6ae9cf45122"}},"E11":{"value":null,"status":"LAYOUT_GUARD","cause":{"reason":"LAYOUT_GUARD","origin_edge":"E06","field":"bridge_layout","source_key":"/case_cells/C10/E06/calculation/bridge_layout","via":"E10"},"visited":["E10"],"skipped":["interval_nonempty","Q","lower_comparison","upper_comparison"],"A":{"key":"/case_cells/C10/E11","line":{"lines":[1338,1338],"byte_range":[128491,129598],"five":[1107,1,0,0,"24855027c647"]},"value":{"lines":[1338,1338],"byte_range":[128500,129597],"five":[1097,0,0,0,"27c7d9f464be"]},"decoded_value_short12":"27c7d9f464be"},"B":{"key":"edge[E11].case_C10","line":{"lines":[1414,1414],"byte_range":[189525,190805],"five":[1280,1,0,0,"538bf0f919d4"]},"value":{"lines":[1414,1414],"byte_range":[189538,190803],"five":[1265,0,0,0,"7e4f0e1aa683"]},"decoded_value_short12":"afc1149c5877"}},"E12":{"value":["OTHER",3],"status":"VALUE","cause":null,"visited":["E04","E03"],"skipped":["0x18","0x19","0x1a","0x1b","raw32","E05","E06","E07","E08","E09","E10","E11"],"A":{"key":"/case_cells/C10/E12","line":{"lines":[1339,1339],"byte_range":[129598,131588],"five":[1990,1,0,0,"b0bdb92086ed"]},"value":{"lines":[1339,1339],"byte_range":[129607,131587],"five":[1980,0,0,0,"3332544142ed"]},"decoded_value_short12":"3332544142ed"},"B":{"key":"edge[E12].case_C10","line":{"lines":[1433,1433],"byte_range":[225509,227865],"five":[2356,1,0,0,"ff997d7be816"]},"value":{"lines":[1433,1433],"byte_range":[225522,227863],"five":[2341,0,0,0,"ff58f0a5fafe"]},"decoded_value_short12":"6a61e2a1a5c4"}}}}
  "C11": {"source_view":"V0","view_origin":{"A":{"line":{"lines":[1188,1188],"byte_range":[22962,23321],"five":[359,1,0,0,"6582bda8701d"]},"value":{"lines":[1188,1188],"byte_range":[22971,23320],"five":[349,0,0,0,"1ab93919a7c7"]},"decoded_value_short12":"1ab93919a7c7"},"B":{"line":{"lines":[1206,1206],"byte_range":[24548,24981],"five":[433,1,0,0,"6effe86d8566"]},"value":{"lines":[1206,1206],"byte_range":[24567,24978],"five":[411,0,0,0,"c93605c4e95b"]},"decoded_value_short12":"1ab93919a7c7"}},"ordered_cells":{"E01":{"value":"V0","status":"VALUE","cause":null,"visited":["selected"],"skipped":[],"A":{"key":"/case_cells/C11/E01","line":{"lines":[1341,1341],"byte_range":[131595,132028],"five":[433,1,0,0,"096b668cad76"]},"value":{"lines":[1341,1341],"byte_range":[131604,132027],"five":[423,0,0,0,"8ee7b0ba4c7e"]},"decoded_value_short12":"8ee7b0ba4c7e"},"B":{"key":"edge[E01].case_C11","line":{"lines":[1225,1225],"byte_range":[33680,34209],"five":[529,1,0,0,"e88c3c0ad37e"]},"value":{"lines":[1225,1225],"byte_range":[33693,34207],"five":[514,0,0,0,"fce6ce772944"]},"decoded_value_short12":"530b9854c1e3"}},"E02":{"value":null,"status":"RAW_NOT_GIVEN","cause":{"reason":"RAW_NOT_GIVEN","origin_edge":"E02","field":"0x0e","source_key":"/inputs/C11/views/V0/0x0e"},"visited":["E01","0x0e"],"skipped":[],"A":{"key":"/case_cells/C11/E02","line":{"lines":[1342,1342],"byte_range":[132028,132643],"five":[615,1,0,0,"b370317a7299"]},"value":{"lines":[1342,1342],"byte_range":[132037,132642],"five":[605,0,0,0,"48f727c60eef"]},"decoded_value_short12":"48f727c60eef"},"B":{"key":"edge[E02].case_C11","line":{"lines":[1244,1244],"byte_range":[45244,45982],"five":[738,1,0,0,"6b8c196f3040"]},"value":{"lines":[1244,1244],"byte_range":[45257,45980],"five":[723,0,0,0,"eaee3b2a5f2b"]},"decoded_value_short12":"26c0b7063651"}},"E03":{"value":null,"status":"RAW_NOT_GIVEN","cause":{"reason":"RAW_NOT_GIVEN","origin_edge":"E02","field":"0x0e","source_key":"/inputs/C11/views/V0/0x0e","via":"E02"},"visited":["E02"],"skipped":["low7","multifunction"],"A":{"key":"/case_cells/C11/E03","line":{"lines":[1343,1343],"byte_range":[132643,133505],"five":[862,1,0,0,"6f5d29a6e59c"]},"value":{"lines":[1343,1343],"byte_range":[132652,133504],"five":[852,0,0,0,"fcf98da329fd"]},"decoded_value_short12":"fcf98da329fd"},"B":{"key":"edge[E03].case_C11","line":{"lines":[1263,1263],"byte_range":[60999,62006],"five":[1007,1,0,0,"9046b9f048da"]},"value":{"lines":[1263,1263],"byte_range":[61012,62004],"five":[992,0,0,0,"90b46ce8f544"]},"decoded_value_short12":"533b01b6658d"}},"E04":{"value":null,"status":"RAW_NOT_GIVEN","cause":{"reason":"RAW_NOT_GIVEN","origin_edge":"E02","field":"0x0e","source_key":"/inputs/C11/views/V0/0x0e","via":"E03"},"visited":["E03"],"skipped":["classify"],"A":{"key":"/case_cells/C11/E04","line":{"lines":[1344,1344],"byte_range":[133505,134134],"five":[629,1,0,0,"4f16847918e5"]},"value":{"lines":[1344,1344],"byte_range":[133514,134133],"five":[619,0,0,0,"688cc42811f4"]},"decoded_value_short12":"688cc42811f4"},"B":{"key":"edge[E04].case_C11","line":{"lines":[1282,1282],"byte_range":[76192,76935],"five":[743,1,0,0,"6076bddf2eb4"]},"value":{"lines":[1282,1282],"byte_range":[76205,76933],"five":[728,0,0,0,"0269bcc1daa4"]},"decoded_value_short12":"686cb9f4fe9d"}},"E05":{"value":null,"status":"RAW_NOT_GIVEN","cause":{"reason":"RAW_NOT_GIVEN","origin_edge":"E02","field":"0x0e","source_key":"/inputs/C11/views/V0/0x0e","via":"E04"},"visited":["E04"],"skipped":["bridge_layout","0x18"],"A":{"key":"/case_cells/C11/E05","line":{"lines":[1345,1345],"byte_range":[134134,134893],"five":[759,1,0,0,"d28bef68189a"]},"value":{"lines":[1345,1345],"byte_range":[134143,134892],"five":[749,0,0,0,"01f650ee612b"]},"decoded_value_short12":"01f650ee612b"},"B":{"key":"edge[E05].case_C11","line":{"lines":[1301,1301],"byte_range":[90798,91697],"five":[899,1,0,0,"1041ab059b42"]},"value":{"lines":[1301,1301],"byte_range":[90811,91695],"five":[884,0,0,0,"f829cd2530ea"]},"decoded_value_short12":"cb2bce762462"}},"E06":{"value":null,"status":"RAW_NOT_GIVEN","cause":{"reason":"RAW_NOT_GIVEN","origin_edge":"E02","field":"0x0e","source_key":"/inputs/C11/views/V0/0x0e","via":"E04"},"visited":["E04"],"skipped":["bridge_layout","0x19"],"A":{"key":"/case_cells/C11/E06","line":{"lines":[1346,1346],"byte_range":[134893,135652],"five":[759,1,0,0,"cd4acbe681d8"]},"value":{"lines":[1346,1346],"byte_range":[134902,135651],"five":[749,0,0,0,"cd0200032e1b"]},"decoded_value_short12":"cd0200032e1b"},"B":{"key":"edge[E06].case_C11","line":{"lines":[1320,1320],"byte_range":[106736,107635],"five":[899,1,0,0,"7f212346240d"]},"value":{"lines":[1320,1320],"byte_range":[106749,107633],"five":[884,0,0,0,"eac8533c92e3"]},"decoded_value_short12":"bc6fdd58602b"}},"E07":{"value":null,"status":"RAW_NOT_GIVEN","cause":{"reason":"RAW_NOT_GIVEN","origin_edge":"E02","field":"0x0e","source_key":"/inputs/C11/views/V0/0x0e","via":"E04"},"visited":["E04"],"skipped":["bridge_layout","0x1a"],"A":{"key":"/case_cells/C11/E07","line":{"lines":[1347,1347],"byte_range":[135652,136411],"five":[759,1,0,0,"017adff21665"]},"value":{"lines":[1347,1347],"byte_range":[135661,136410],"five":[749,0,0,0,"e10bf0c7ceeb"]},"decoded_value_short12":"e10bf0c7ceeb"},"B":{"key":"edge[E07].case_C11","line":{"lines":[1339,1339],"byte_range":[122683,123582],"five":[899,1,0,0,"6f0b253a85d6"]},"value":{"lines":[1339,1339],"byte_range":[122696,123580],"five":[884,0,0,0,"d05cb86f4ef0"]},"decoded_value_short12":"7c4e5a8b7a16"}},"E08":{"value":null,"status":"RAW_NOT_GIVEN","cause":{"reason":"RAW_NOT_GIVEN","origin_edge":"E02","field":"0x0e","source_key":"/inputs/C11/views/V0/0x0e","via":"E04"},"visited":["E04"],"skipped":["bridge_layout","0x1b"],"A":{"key":"/case_cells/C11/E08","line":{"lines":[1348,1348],"byte_range":[136411,137181],"five":[770,1,0,0,"4ce458cf3ea7"]},"value":{"lines":[1348,1348],"byte_range":[136420,137180],"five":[760,0,0,0,"4f455cae2f21"]},"decoded_value_short12":"4f455cae2f21"},"B":{"key":"edge[E08].case_C11","line":{"lines":[1358,1358],"byte_range":[138773,139683],"five":[910,1,0,0,"c322f1351e5a"]},"value":{"lines":[1358,1358],"byte_range":[138786,139681],"five":[895,0,0,0,"2b1cc80ded60"]},"decoded_value_short12":"737795592054"}},"E09":{"value":null,"status":"RAW_NOT_GIVEN","cause":{"reason":"RAW_NOT_GIVEN","origin_edge":"E02","field":"0x0e","source_key":"/inputs/C11/views/V0/0x0e","via":"E05"},"visited":["E05"],"skipped":["U","parent_equal"],"A":{"key":"/case_cells/C11/E09","line":{"lines":[1349,1349],"byte_range":[137181,137929],"five":[748,1,0,0,"db78d7dfd11b"]},"value":{"lines":[1349,1349],"byte_range":[137190,137928],"five":[738,0,0,0,"7c65ad5e1530"]},"decoded_value_short12":"7c65ad5e1530"},"B":{"key":"edge[E09].case_C11","line":{"lines":[1377,1377],"byte_range":[154610,155498],"five":[888,1,0,0,"b48a05614b20"]},"value":{"lines":[1377,1377],"byte_range":[154623,155496],"five":[873,0,0,0,"c47d2ff225e0"]},"decoded_value_short12":"24465526828f"}},"E10":{"value":null,"status":"RAW_NOT_GIVEN","cause":{"reason":"RAW_NOT_GIVEN","origin_edge":"E02","field":"0x0e","source_key":"/inputs/C11/views/V0/0x0e","via":"E06"},"visited":["E06"],"skipped":["E07","interval_width"],"A":{"key":"/case_cells/C11/E10","line":{"lines":[1350,1350],"byte_range":[137929,138718],"five":[789,1,0,0,"f5e352fc3ad7"]},"value":{"lines":[1350,1350],"byte_range":[137938,138717],"five":[779,0,0,0,"25d9a636d6d0"]},"decoded_value_short12":"25d9a636d6d0"},"B":{"key":"edge[E10].case_C11","line":{"lines":[1396,1396],"byte_range":[171012,171942],"five":[930,1,0,0,"4a4d50110b49"]},"value":{"lines":[1396,1396],"byte_range":[171025,171940],"five":[915,0,0,0,"59dae6a3f02c"]},"decoded_value_short12":"d7665586fa99"}},"E11":{"value":null,"status":"RAW_NOT_GIVEN","cause":{"reason":"RAW_NOT_GIVEN","origin_edge":"E02","field":"0x0e","source_key":"/inputs/C11/views/V0/0x0e","via":"E10"},"visited":["E10"],"skipped":["interval_nonempty","Q","lower_comparison","upper_comparison"],"A":{"key":"/case_cells/C11/E11","line":{"lines":[1351,1351],"byte_range":[138718,139798],"five":[1080,1,0,0,"794aa926bc67"]},"value":{"lines":[1351,1351],"byte_range":[138727,139797],"five":[1070,0,0,0,"9471f0960b13"]},"decoded_value_short12":"9471f0960b13"},"B":{"key":"edge[E11].case_C11","line":{"lines":[1415,1415],"byte_range":[190805,192063],"five":[1258,1,0,0,"9a31ae9f089d"]},"value":{"lines":[1415,1415],"byte_range":[190818,192061],"five":[1243,0,0,0,"9f8c62d0a20e"]},"decoded_value_short12":"5a11bbf4afe4"}},"E12":{"value":null,"status":"RAW_NOT_GIVEN","cause":{"reason":"RAW_NOT_GIVEN","origin_edge":"E02","field":"0x0e","source_key":"/inputs/C11/views/V0/0x0e","via":"E04"},"visited":["E04"],"skipped":["E03","0x18","0x19","0x1a","0x1b","raw32","E05","E06","E07","E08","E09","E10","E11"],"A":{"key":"/case_cells/C11/E12","line":{"lines":[1352,1352],"byte_range":[139798,141799],"five":[2001,1,0,0,"226b71714871"]},"value":{"lines":[1352,1352],"byte_range":[139807,141798],"five":[1991,0,0,0,"f09b719873d1"]},"decoded_value_short12":"f09b719873d1"},"B":{"key":"edge[E12].case_C11","line":{"lines":[1434,1434],"byte_range":[227865,230228],"five":[2363,1,0,0,"31c447010a50"]},"value":{"lines":[1434,1434],"byte_range":[227878,230226],"five":[2348,0,0,0,"d8c0c2c1398c"]},"decoded_value_short12":"cdc9af7ab788"}}}}
  "C12": {"source_view":"V0","view_origin":{"A":{"line":{"lines":[1189,1189],"byte_range":[23321,23679],"five":[358,1,0,0,"cbbdf8ada891"]},"value":{"lines":[1189,1189],"byte_range":[23330,23678],"five":[348,0,0,0,"c2b508cc031b"]},"decoded_value_short12":"c2b508cc031b"},"B":{"line":{"lines":[1207,1207],"byte_range":[24981,25413],"five":[432,1,0,0,"3875f71ccc2e"]},"value":{"lines":[1207,1207],"byte_range":[25000,25410],"five":[410,0,0,0,"f677238b6c3c"]},"decoded_value_short12":"c2b508cc031b"}},"ordered_cells":{"E01":{"value":"V0","status":"VALUE","cause":null,"visited":["selected"],"skipped":[],"A":{"key":"/case_cells/C12/E01","line":{"lines":[1354,1354],"byte_range":[141806,142239],"five":[433,1,0,0,"90d7e45a0bfc"]},"value":{"lines":[1354,1354],"byte_range":[141815,142238],"five":[423,0,0,0,"548bc253c3f6"]},"decoded_value_short12":"548bc253c3f6"},"B":{"key":"edge[E01].case_C12","line":{"lines":[1226,1226],"byte_range":[34209,34738],"five":[529,1,0,0,"b30c6644f1d3"]},"value":{"lines":[1226,1226],"byte_range":[34222,34736],"five":[514,0,0,0,"e871fe039a19"]},"decoded_value_short12":"04a99ff3ef87"}},"E02":{"value":1,"status":"VALUE","cause":null,"visited":["E01","0x0e"],"skipped":[],"A":{"key":"/case_cells/C12/E02","line":{"lines":[1355,1355],"byte_range":[142239,142800],"five":[561,1,0,0,"08d2d3040ad9"]},"value":{"lines":[1355,1355],"byte_range":[142248,142799],"five":[551,0,0,0,"f8c379128bd9"]},"decoded_value_short12":"f8c379128bd9"},"B":{"key":"edge[E02].case_C12","line":{"lines":[1245,1245],"byte_range":[45982,46660],"five":[678,1,0,0,"4c417f5923ef"]},"value":{"lines":[1245,1245],"byte_range":[45995,46658],"five":[663,0,0,0,"bf387af309f8"]},"decoded_value_short12":"82428e792669"}},"E03":{"value":[1,0],"status":"VALUE","cause":null,"visited":["E02","low7","multifunction"],"skipped":[],"A":{"key":"/case_cells/C12/E03","line":{"lines":[1356,1356],"byte_range":[142800,143628],"five":[828,1,0,0,"8756703a0dd2"]},"value":{"lines":[1356,1356],"byte_range":[142809,143627],"five":[818,0,0,0,"b38b5d98af11"]},"decoded_value_short12":"b38b5d98af11"},"B":{"key":"edge[E03].case_C12","line":{"lines":[1264,1264],"byte_range":[62006,62973],"five":[967,1,0,0,"eac576ab7842"]},"value":{"lines":[1264,1264],"byte_range":[62019,62971],"five":[952,0,0,0,"4c2a830daada"]},"decoded_value_short12":"569fec055118"}},"E04":{"value":"BRIDGE","status":"VALUE","cause":null,"visited":["E03","classify"],"skipped":[],"A":{"key":"/case_cells/C12/E04","line":{"lines":[1357,1357],"byte_range":[143628,144203],"five":[575,1,0,0,"056c9075f43b"]},"value":{"lines":[1357,1357],"byte_range":[143637,144202],"five":[565,0,0,0,"86c13073b5d1"]},"decoded_value_short12":"86c13073b5d1"},"B":{"key":"edge[E04].case_C12","line":{"lines":[1283,1283],"byte_range":[76935,77622],"five":[687,1,0,0,"b1e1101f706b"]},"value":{"lines":[1283,1283],"byte_range":[76948,77620],"five":[672,0,0,0,"2a30b6673dd5"]},"decoded_value_short12":"54bf91c132fe"}},"E05":{"value":0,"status":"VALUE","cause":null,"visited":["E04","bridge_layout","0x18"],"skipped":[],"A":{"key":"/case_cells/C12/E05","line":{"lines":[1358,1358],"byte_range":[144203,144901],"five":[698,1,0,0,"40acbd06f831"]},"value":{"lines":[1358,1358],"byte_range":[144212,144900],"five":[688,0,0,0,"d91ba14ff2a3"]},"decoded_value_short12":"d91ba14ff2a3"},"B":{"key":"edge[E05].case_C12","line":{"lines":[1302,1302],"byte_range":[91697,92533],"five":[836,1,0,0,"849efa013ac7"]},"value":{"lines":[1302,1302],"byte_range":[91710,92531],"five":[821,0,0,0,"dd94f158b493"]},"decoded_value_short12":"9d174511e4a9"}},"E06":{"value":1,"status":"VALUE","cause":null,"visited":["E04","bridge_layout","0x19"],"skipped":[],"A":{"key":"/case_cells/C12/E06","line":{"lines":[1359,1359],"byte_range":[144901,145599],"five":[698,1,0,0,"3e62780ac093"]},"value":{"lines":[1359,1359],"byte_range":[144910,145598],"five":[688,0,0,0,"937ca29e7f32"]},"decoded_value_short12":"937ca29e7f32"},"B":{"key":"edge[E06].case_C12","line":{"lines":[1321,1321],"byte_range":[107635,108471],"five":[836,1,0,0,"42261c2ebbcb"]},"value":{"lines":[1321,1321],"byte_range":[107648,108469],"five":[821,0,0,0,"17918c87b584"]},"decoded_value_short12":"3c7861ed1411"}},"E07":{"value":4,"status":"VALUE","cause":null,"visited":["E04","bridge_layout","0x1a"],"skipped":[],"A":{"key":"/case_cells/C12/E07","line":{"lines":[1360,1360],"byte_range":[145599,146297],"five":[698,1,0,0,"e25523d7bb15"]},"value":{"lines":[1360,1360],"byte_range":[145608,146296],"five":[688,0,0,0,"4a2a577cd8ce"]},"decoded_value_short12":"4a2a577cd8ce"},"B":{"key":"edge[E07].case_C12","line":{"lines":[1340,1340],"byte_range":[123582,124418],"five":[836,1,0,0,"1192ae467364"]},"value":{"lines":[1340,1340],"byte_range":[123595,124416],"five":[821,0,0,0,"b8f38c689566"]},"decoded_value_short12":"7d12e450c71f"}},"E08":{"value":null,"status":"RAW_NOT_GIVEN","cause":{"reason":"RAW_NOT_GIVEN","origin_edge":"E08","field":"0x1b","source_key":"/inputs/C12/views/V0/0x1b"},"visited":["E04","bridge_layout","0x1b"],"skipped":[],"A":{"key":"/case_cells/C12/E08","line":{"lines":[1361,1361],"byte_range":[146297,147068],"five":[771,1,0,0,"46e79a28fb33"]},"value":{"lines":[1361,1361],"byte_range":[146306,147067],"five":[761,0,0,0,"b3262e6bd1f7"]},"decoded_value_short12":"b3262e6bd1f7"},"B":{"key":"edge[E08].case_C12","line":{"lines":[1359,1359],"byte_range":[139683,140598],"five":[915,1,0,0,"ae2e5dac58c8"]},"value":{"lines":[1359,1359],"byte_range":[139696,140596],"five":[900,0,0,0,"f89ec9c725e7"]},"decoded_value_short12":"fad6facf9eb6"}},"E09":{"value":true,"status":"VALUE","cause":null,"visited":["E05","U","parent_equal"],"skipped":[],"A":{"key":"/case_cells/C12/E09","line":{"lines":[1362,1362],"byte_range":[147068,147733],"five":[665,1,0,0,"54e222421ef9"]},"value":{"lines":[1362,1362],"byte_range":[147077,147732],"five":[655,0,0,0,"6c36fe909af4"]},"decoded_value_short12":"6c36fe909af4"},"B":{"key":"edge[E09].case_C12","line":{"lines":[1378,1378],"byte_range":[155498,156293],"five":[795,1,0,0,"22247b643818"]},"value":{"lines":[1378,1378],"byte_range":[155511,156291],"five":[780,0,0,0,"91f398d4c361"]},"decoded_value_short12":"3a7e133e95e2"}},"E10":{"value":[1,4,4],"status":"VALUE","cause":null,"visited":["E06","E07","interval_width"],"skipped":[],"A":{"key":"/case_cells/C12/E10","line":{"lines":[1363,1363],"byte_range":[147733,148482],"five":[749,1,0,0,"5fdef16f8e70"]},"value":{"lines":[1363,1363],"byte_range":[147742,148481],"five":[739,0,0,0,"d47092a8b533"]},"decoded_value_short12":"d47092a8b533"},"B":{"key":"edge[E10].case_C12","line":{"lines":[1397,1397],"byte_range":[171942,172830],"five":[888,1,0,0,"41c0339dfc0a"]},"value":{"lines":[1397,1397],"byte_range":[171955,172828],"five":[873,0,0,0,"4d70ad8721d2"]},"decoded_value_short12":"f22ece6b195c"}},"E11":{"value":true,"status":"VALUE","cause":null,"visited":["E10","interval_nonempty","Q","lower_comparison","upper_comparison"],"skipped":[],"A":{"key":"/case_cells/C12/E11","line":{"lines":[1364,1364],"byte_range":[148482,149475],"five":[993,1,0,0,"01815a3d8e5e"]},"value":{"lines":[1364,1364],"byte_range":[148491,149474],"five":[983,0,0,0,"424cd454a2b5"]},"decoded_value_short12":"424cd454a2b5"},"B":{"key":"edge[E11].case_C12","line":{"lines":[1416,1416],"byte_range":[192063,193224],"five":[1161,1,0,0,"2fa50a7f2acd"]},"value":{"lines":[1416,1416],"byte_range":[192076,193222],"five":[1146,0,0,0,"4d23a101abb3"]},"decoded_value_short12":"b4ea5323f376"}},"E12":{"value":null,"status":"RAW_NOT_GIVEN","cause":{"reason":"RAW_NOT_GIVEN","origin_edge":"E08","field":"0x1b","source_key":"/inputs/C12/views/V0/0x1b","via":"E08"},"visited":["E04","E05","E06","E07","E08"],"skipped":["E03","0x18","0x19","0x1a","0x1b","raw32","E09","E10","E11"],"A":{"key":"/case_cells/C12/E12","line":{"lines":[1365,1365],"byte_range":[149475,151573],"five":[2098,1,0,0,"99b6fe50bd79"]},"value":{"lines":[1365,1365],"byte_range":[149484,151572],"five":[2088,0,0,0,"7beb55057022"]},"decoded_value_short12":"7beb55057022"},"B":{"key":"edge[E12].case_C12","line":{"lines":[1435,1435],"byte_range":[230228,232718],"five":[2490,1,0,0,"aeb9b4ba3971"]},"value":{"lines":[1435,1435],"byte_range":[230241,232716],"five":[2475,0,0,0,"d6a2e265d6ef"]},"decoded_value_short12":"0238e4fe0864"}}}}
  "C13": {"source_view":"V0","view_origin":{"A":{"line":{"lines":[1190,1190],"byte_range":[23679,24038],"five":[359,1,0,0,"64acefc93852"]},"value":{"lines":[1190,1190],"byte_range":[23688,24037],"five":[349,0,0,0,"9e37a3284cc0"]},"decoded_value_short12":"9e37a3284cc0"},"B":{"line":{"lines":[1208,1208],"byte_range":[25413,25846],"five":[433,1,0,0,"1eb45a308838"]},"value":{"lines":[1208,1208],"byte_range":[25432,25843],"five":[411,0,0,0,"cb1964156cc9"]},"decoded_value_short12":"9e37a3284cc0"}},"ordered_cells":{"E01":{"value":"V0","status":"VALUE","cause":null,"visited":["selected"],"skipped":[],"A":{"key":"/case_cells/C13/E01","line":{"lines":[1367,1367],"byte_range":[151580,152013],"five":[433,1,0,0,"1a3db1dfd156"]},"value":{"lines":[1367,1367],"byte_range":[151589,152012],"five":[423,0,0,0,"5dfa9004ba78"]},"decoded_value_short12":"5dfa9004ba78"},"B":{"key":"edge[E01].case_C13","line":{"lines":[1227,1227],"byte_range":[34738,35267],"five":[529,1,0,0,"90c85831c234"]},"value":{"lines":[1227,1227],"byte_range":[34751,35265],"five":[514,0,0,0,"b43253fb3025"]},"decoded_value_short12":"a5593b01315c"}},"E02":{"value":2,"status":"VALUE","cause":null,"visited":["E01","0x0e"],"skipped":[],"A":{"key":"/case_cells/C13/E02","line":{"lines":[1368,1368],"byte_range":[152013,152574],"five":[561,1,0,0,"c4223cbc5b30"]},"value":{"lines":[1368,1368],"byte_range":[152022,152573],"five":[551,0,0,0,"ffd46251b080"]},"decoded_value_short12":"ffd46251b080"},"B":{"key":"edge[E02].case_C13","line":{"lines":[1246,1246],"byte_range":[46660,47338],"five":[678,1,0,0,"ba67f59a54d9"]},"value":{"lines":[1246,1246],"byte_range":[46673,47336],"five":[663,0,0,0,"a7b4f88e95ef"]},"decoded_value_short12":"c439f102b0c3"}},"E03":{"value":[2,0],"status":"VALUE","cause":null,"visited":["E02","low7","multifunction"],"skipped":[],"A":{"key":"/case_cells/C13/E03","line":{"lines":[1369,1369],"byte_range":[152574,153402],"five":[828,1,0,0,"e32a7918880e"]},"value":{"lines":[1369,1369],"byte_range":[152583,153401],"five":[818,0,0,0,"1b8db3458436"]},"decoded_value_short12":"1b8db3458436"},"B":{"key":"edge[E03].case_C13","line":{"lines":[1265,1265],"byte_range":[62973,63940],"five":[967,1,0,0,"33215e84802a"]},"value":{"lines":[1265,1265],"byte_range":[62986,63938],"five":[952,0,0,0,"e5fa6ea0ff40"]},"decoded_value_short12":"312160b71e3e"}},"E04":{"value":"CARDBUS","status":"VALUE","cause":null,"visited":["E03","classify"],"skipped":[],"A":{"key":"/case_cells/C13/E04","line":{"lines":[1370,1370],"byte_range":[153402,153980],"five":[578,1,0,0,"2d0a5ef21b7b"]},"value":{"lines":[1370,1370],"byte_range":[153411,153979],"five":[568,0,0,0,"6fee2b23e81c"]},"decoded_value_short12":"6fee2b23e81c"},"B":{"key":"edge[E04].case_C13","line":{"lines":[1284,1284],"byte_range":[77622,78312],"five":[690,1,0,0,"02262064b96d"]},"value":{"lines":[1284,1284],"byte_range":[77635,78310],"five":[675,0,0,0,"7eddd065dcee"]},"decoded_value_short12":"c8415a4b31a2"}},"E05":{"value":null,"status":"RAW_NOT_GIVEN","cause":{"reason":"RAW_NOT_GIVEN","origin_edge":"E05","field":"0x18","source_key":"/inputs/C13/views/V0/0x18"},"visited":["E04","bridge_layout","0x18"],"skipped":[],"A":{"key":"/case_cells/C13/E05","line":{"lines":[1371,1371],"byte_range":[153980,154741],"five":[761,1,0,0,"e79716283999"]},"value":{"lines":[1371,1371],"byte_range":[153989,154740],"five":[751,0,0,0,"a0e03b7bb6e2"]},"decoded_value_short12":"a0e03b7bb6e2"},"B":{"key":"edge[E05].case_C13","line":{"lines":[1303,1303],"byte_range":[92533,93438],"five":[905,1,0,0,"e51bdda608c2"]},"value":{"lines":[1303,1303],"byte_range":[92546,93436],"five":[890,0,0,0,"9013426eaea7"]},"decoded_value_short12":"985653ca8237"}},"E06":{"value":1,"status":"VALUE","cause":null,"visited":["E04","bridge_layout","0x19"],"skipped":[],"A":{"key":"/case_cells/C13/E06","line":{"lines":[1372,1372],"byte_range":[154741,155440],"five":[699,1,0,0,"7f4ff361e167"]},"value":{"lines":[1372,1372],"byte_range":[154750,155439],"five":[689,0,0,0,"9a7ec5935e50"]},"decoded_value_short12":"9a7ec5935e50"},"B":{"key":"edge[E06].case_C13","line":{"lines":[1322,1322],"byte_range":[108471,109308],"five":[837,1,0,0,"9b33a32b4fb8"]},"value":{"lines":[1322,1322],"byte_range":[108484,109306],"five":[822,0,0,0,"ce89d1b49c4e"]},"decoded_value_short12":"9c3de8fab382"}},"E07":{"value":3,"status":"VALUE","cause":null,"visited":["E04","bridge_layout","0x1a"],"skipped":[],"A":{"key":"/case_cells/C13/E07","line":{"lines":[1373,1373],"byte_range":[155440,156139],"five":[699,1,0,0,"4ee10ab164d8"]},"value":{"lines":[1373,1373],"byte_range":[155449,156138],"five":[689,0,0,0,"c81d21dfb709"]},"decoded_value_short12":"c81d21dfb709"},"B":{"key":"edge[E07].case_C13","line":{"lines":[1341,1341],"byte_range":[124418,125255],"five":[837,1,0,0,"c4e3be8062f5"]},"value":{"lines":[1341,1341],"byte_range":[124431,125253],"five":[822,0,0,0,"3ff0f1cb84e0"]},"decoded_value_short12":"065ebe8ab24b"}},"E08":{"value":17,"status":"VALUE","cause":null,"visited":["E04","bridge_layout","0x1b"],"skipped":[],"A":{"key":"/case_cells/C13/E08","line":{"lines":[1374,1374],"byte_range":[156139,156863],"five":[724,1,0,0,"d8329e15b684"]},"value":{"lines":[1374,1374],"byte_range":[156148,156862],"five":[714,0,0,0,"0856bcd5479c"]},"decoded_value_short12":"0856bcd5479c"},"B":{"key":"edge[E08].case_C13","line":{"lines":[1360,1360],"byte_range":[140598,141460],"five":[862,1,0,0,"27fe9ba4eedc"]},"value":{"lines":[1360,1360],"byte_range":[140611,141458],"five":[847,0,0,0,"8370548cf12e"]},"decoded_value_short12":"7dfe214361f7"}},"E09":{"value":null,"status":"RAW_NOT_GIVEN","cause":{"reason":"RAW_NOT_GIVEN","origin_edge":"E05","field":"0x18","source_key":"/inputs/C13/views/V0/0x18","via":"E05"},"visited":["E05"],"skipped":["U","parent_equal"],"A":{"key":"/case_cells/C13/E09","line":{"lines":[1375,1375],"byte_range":[156863,157611],"five":[748,1,0,0,"1f714df3bd23"]},"value":{"lines":[1375,1375],"byte_range":[156872,157610],"five":[738,0,0,0,"96516ec856c9"]},"decoded_value_short12":"96516ec856c9"},"B":{"key":"edge[E09].case_C13","line":{"lines":[1379,1379],"byte_range":[156293,157181],"five":[888,1,0,0,"707cb82d81d7"]},"value":{"lines":[1379,1379],"byte_range":[156306,157179],"five":[873,0,0,0,"5a30341c6e47"]},"decoded_value_short12":"49bba623f335"}},"E10":{"value":[1,3,3],"status":"VALUE","cause":null,"visited":["E06","E07","interval_width"],"skipped":[],"A":{"key":"/case_cells/C13/E10","line":{"lines":[1376,1376],"byte_range":[157611,158360],"five":[749,1,0,0,"e3186acd646d"]},"value":{"lines":[1376,1376],"byte_range":[157620,158359],"five":[739,0,0,0,"3546bfba3505"]},"decoded_value_short12":"3546bfba3505"},"B":{"key":"edge[E10].case_C13","line":{"lines":[1398,1398],"byte_range":[172830,173718],"five":[888,1,0,0,"0a6309eac0a6"]},"value":{"lines":[1398,1398],"byte_range":[172843,173716],"five":[873,0,0,0,"10bfba425471"]},"decoded_value_short12":"8f12b058458e"}},"E11":{"value":true,"status":"VALUE","cause":null,"visited":["E10","interval_nonempty","Q","lower_comparison","upper_comparison"],"skipped":[],"A":{"key":"/case_cells/C13/E11","line":{"lines":[1377,1377],"byte_range":[158360,159353],"five":[993,1,0,0,"587888ab6749"]},"value":{"lines":[1377,1377],"byte_range":[158369,159352],"five":[983,0,0,0,"727d27bb69ed"]},"decoded_value_short12":"727d27bb69ed"},"B":{"key":"edge[E11].case_C13","line":{"lines":[1417,1417],"byte_range":[193224,194385],"five":[1161,1,0,0,"3623d7229595"]},"value":{"lines":[1417,1417],"byte_range":[193237,194383],"five":[1146,0,0,0,"3e9aa917294f"]},"decoded_value_short12":"5e94021aff0b"}},"E12":{"value":null,"status":"RAW_NOT_GIVEN","cause":{"reason":"RAW_NOT_GIVEN","origin_edge":"E05","field":"0x18","source_key":"/inputs/C13/views/V0/0x18","via":"E05"},"visited":["E04","E05"],"skipped":["E03","0x18","0x19","0x1a","0x1b","raw32","E06","E07","E08","E09","E10","E11"],"A":{"key":"/case_cells/C13/E12","line":{"lines":[1378,1378],"byte_range":[159353,161479],"five":[2126,1,0,0,"41e1c82a6914"]},"value":{"lines":[1378,1378],"byte_range":[159362,161478],"five":[2116,0,0,0,"6d1c96fc4ad3"]},"decoded_value_short12":"6d1c96fc4ad3"},"B":{"key":"edge[E12].case_C13","line":{"lines":[1436,1436],"byte_range":[232718,235236],"five":[2518,1,0,0,"fbbb14f4230a"]},"value":{"lines":[1436,1436],"byte_range":[232731,235234],"five":[2503,0,0,0,"8490a00b47b3"]},"decoded_value_short12":"3fff5391a706"}}}}
  "C14": {"source_view":"V0","view_origin":{"A":{"line":{"lines":[1191,1191],"byte_range":[24038,24399],"five":[361,1,0,0,"d2c12c65414a"]},"value":{"lines":[1191,1191],"byte_range":[24047,24398],"five":[351,0,0,0,"aaf05e775409"]},"decoded_value_short12":"aaf05e775409"},"B":{"line":{"lines":[1209,1209],"byte_range":[25846,26281],"five":[435,1,0,0,"2d6d3b8cff12"]},"value":{"lines":[1209,1209],"byte_range":[25865,26278],"five":[413,0,0,0,"651a44c5e5e8"]},"decoded_value_short12":"aaf05e775409"}},"ordered_cells":{"E01":{"value":"V0","status":"VALUE","cause":null,"visited":["selected"],"skipped":[],"A":{"key":"/case_cells/C14/E01","line":{"lines":[1380,1380],"byte_range":[161486,161919],"five":[433,1,0,0,"d88822aa4094"]},"value":{"lines":[1380,1380],"byte_range":[161495,161918],"five":[423,0,0,0,"3b264db8e400"]},"decoded_value_short12":"3b264db8e400"},"B":{"key":"edge[E01].case_C14","line":{"lines":[1228,1228],"byte_range":[35267,35796],"five":[529,1,0,0,"6921615a495d"]},"value":{"lines":[1228,1228],"byte_range":[35280,35794],"five":[514,0,0,0,"276270b27583"]},"decoded_value_short12":"172b6f014179"}},"E02":{"value":129,"status":"VALUE","cause":null,"visited":["E01","0x0e"],"skipped":[],"A":{"key":"/case_cells/C14/E02","line":{"lines":[1381,1381],"byte_range":[161919,162486],"five":[567,1,0,0,"ea577239d378"]},"value":{"lines":[1381,1381],"byte_range":[161928,162485],"five":[557,0,0,0,"cbf05289d021"]},"decoded_value_short12":"cbf05289d021"},"B":{"key":"edge[E02].case_C14","line":{"lines":[1247,1247],"byte_range":[47338,48022],"five":[684,1,0,0,"c6eaa2ffd39d"]},"value":{"lines":[1247,1247],"byte_range":[47351,48020],"five":[669,0,0,0,"1b8311422c15"]},"decoded_value_short12":"1df5a39860f6"}},"E03":{"value":[1,1],"status":"VALUE","cause":null,"visited":["E02","low7","multifunction"],"skipped":[],"A":{"key":"/case_cells/C14/E03","line":{"lines":[1382,1382],"byte_range":[162486,163316],"five":[830,1,0,0,"f7a080c7d376"]},"value":{"lines":[1382,1382],"byte_range":[162495,163315],"five":[820,0,0,0,"3769d677adc6"]},"decoded_value_short12":"3769d677adc6"},"B":{"key":"edge[E03].case_C14","line":{"lines":[1266,1266],"byte_range":[63940,64909],"five":[969,1,0,0,"266c29bd9b78"]},"value":{"lines":[1266,1266],"byte_range":[63953,64907],"five":[954,0,0,0,"0144588e2fed"]},"decoded_value_short12":"dffa1a6ef81f"}},"E04":{"value":"BRIDGE","status":"VALUE","cause":null,"visited":["E03","classify"],"skipped":[],"A":{"key":"/case_cells/C14/E04","line":{"lines":[1383,1383],"byte_range":[163316,163891],"five":[575,1,0,0,"517fa200247e"]},"value":{"lines":[1383,1383],"byte_range":[163325,163890],"five":[565,0,0,0,"7597e20ceec4"]},"decoded_value_short12":"7597e20ceec4"},"B":{"key":"edge[E04].case_C14","line":{"lines":[1285,1285],"byte_range":[78312,78999],"five":[687,1,0,0,"7f1ee18ec9c2"]},"value":{"lines":[1285,1285],"byte_range":[78325,78997],"five":[672,0,0,0,"b55f5f2345ba"]},"decoded_value_short12":"4823e7875f49"}},"E05":{"value":2,"status":"VALUE","cause":null,"visited":["E04","bridge_layout","0x18"],"skipped":[],"A":{"key":"/case_cells/C14/E05","line":{"lines":[1384,1384],"byte_range":[163891,164589],"five":[698,1,0,0,"3b30267b8796"]},"value":{"lines":[1384,1384],"byte_range":[163900,164588],"five":[688,0,0,0,"03486d0d1459"]},"decoded_value_short12":"03486d0d1459"},"B":{"key":"edge[E05].case_C14","line":{"lines":[1304,1304],"byte_range":[93438,94274],"five":[836,1,0,0,"8f878605a194"]},"value":{"lines":[1304,1304],"byte_range":[93451,94272],"five":[821,0,0,0,"48cc90d9b71e"]},"decoded_value_short12":"bfbe07ee3b5d"}},"E06":{"value":null,"status":"RAW_NOT_GIVEN","cause":{"reason":"RAW_NOT_GIVEN","origin_edge":"E06","field":"0x19","source_key":"/inputs/C14/views/V0/0x19"},"visited":["E04","bridge_layout","0x19"],"skipped":[],"A":{"key":"/case_cells/C14/E06","line":{"lines":[1385,1385],"byte_range":[164589,165349],"five":[760,1,0,0,"f78ca0973a98"]},"value":{"lines":[1385,1385],"byte_range":[164598,165348],"five":[750,0,0,0,"a678cd9f446f"]},"decoded_value_short12":"a678cd9f446f"},"B":{"key":"edge[E06].case_C14","line":{"lines":[1323,1323],"byte_range":[109308,110212],"five":[904,1,0,0,"e199893cd5f8"]},"value":{"lines":[1323,1323],"byte_range":[109321,110210],"five":[889,0,0,0,"c2dce6cafa15"]},"decoded_value_short12":"321b99c871f9"}},"E07":{"value":5,"status":"VALUE","cause":null,"visited":["E04","bridge_layout","0x1a"],"skipped":[],"A":{"key":"/case_cells/C14/E07","line":{"lines":[1386,1386],"byte_range":[165349,166047],"five":[698,1,0,0,"f0867a8cd65d"]},"value":{"lines":[1386,1386],"byte_range":[165358,166046],"five":[688,0,0,0,"4ff68eb0381d"]},"decoded_value_short12":"4ff68eb0381d"},"B":{"key":"edge[E07].case_C14","line":{"lines":[1342,1342],"byte_range":[125255,126091],"five":[836,1,0,0,"41606cd6ddb4"]},"value":{"lines":[1342,1342],"byte_range":[125268,126089],"five":[821,0,0,0,"b7cf34451e6d"]},"decoded_value_short12":"0c3aa990f1d0"}},"E08":{"value":20,"status":"VALUE","cause":null,"visited":["E04","bridge_layout","0x1b"],"skipped":[],"A":{"key":"/case_cells/C14/E08","line":{"lines":[1387,1387],"byte_range":[166047,166770],"five":[723,1,0,0,"5dbd5e98504e"]},"value":{"lines":[1387,1387],"byte_range":[166056,166769],"five":[713,0,0,0,"e86489dd8433"]},"decoded_value_short12":"e86489dd8433"},"B":{"key":"edge[E08].case_C14","line":{"lines":[1361,1361],"byte_range":[141460,142321],"five":[861,1,0,0,"d907d8a335cb"]},"value":{"lines":[1361,1361],"byte_range":[141473,142319],"five":[846,0,0,0,"3efacdb99613"]},"decoded_value_short12":"1c83cc9ce2b9"}},"E09":{"value":true,"status":"VALUE","cause":null,"visited":["E05","U","parent_equal"],"skipped":[],"A":{"key":"/case_cells/C14/E09","line":{"lines":[1388,1388],"byte_range":[166770,167435],"five":[665,1,0,0,"faa0b0618f75"]},"value":{"lines":[1388,1388],"byte_range":[166779,167434],"five":[655,0,0,0,"bf361de1d342"]},"decoded_value_short12":"bf361de1d342"},"B":{"key":"edge[E09].case_C14","line":{"lines":[1380,1380],"byte_range":[157181,157976],"five":[795,1,0,0,"219a427e9783"]},"value":{"lines":[1380,1380],"byte_range":[157194,157974],"five":[780,0,0,0,"7ffe4a90ca77"]},"decoded_value_short12":"dcf43a0d46fe"}},"E10":{"value":null,"status":"RAW_NOT_GIVEN","cause":{"reason":"RAW_NOT_GIVEN","origin_edge":"E06","field":"0x19","source_key":"/inputs/C14/views/V0/0x19","via":"E06"},"visited":["E06"],"skipped":["E07","interval_width"],"A":{"key":"/case_cells/C14/E10","line":{"lines":[1389,1389],"byte_range":[167435,168224],"five":[789,1,0,0,"3d1399ef0a9c"]},"value":{"lines":[1389,1389],"byte_range":[167444,168223],"five":[779,0,0,0,"1649d2649967"]},"decoded_value_short12":"1649d2649967"},"B":{"key":"edge[E10].case_C14","line":{"lines":[1399,1399],"byte_range":[173718,174648],"five":[930,1,0,0,"96a491425970"]},"value":{"lines":[1399,1399],"byte_range":[173731,174646],"five":[915,0,0,0,"a5770cadce54"]},"decoded_value_short12":"5070a6157eac"}},"E11":{"value":null,"status":"RAW_NOT_GIVEN","cause":{"reason":"RAW_NOT_GIVEN","origin_edge":"E06","field":"0x19","source_key":"/inputs/C14/views/V0/0x19","via":"E10"},"visited":["E10"],"skipped":["interval_nonempty","Q","lower_comparison","upper_comparison"],"A":{"key":"/case_cells/C14/E11","line":{"lines":[1390,1390],"byte_range":[168224,169304],"five":[1080,1,0,0,"340677c14eb1"]},"value":{"lines":[1390,1390],"byte_range":[168233,169303],"five":[1070,0,0,0,"89f12a767a52"]},"decoded_value_short12":"89f12a767a52"},"B":{"key":"edge[E11].case_C14","line":{"lines":[1418,1418],"byte_range":[194385,195643],"five":[1258,1,0,0,"47054a77ed84"]},"value":{"lines":[1418,1418],"byte_range":[194398,195641],"five":[1243,0,0,0,"3a6921d2b301"]},"decoded_value_short12":"26b68f9f0a75"}},"E12":{"value":null,"status":"RAW_NOT_GIVEN","cause":{"reason":"RAW_NOT_GIVEN","origin_edge":"E06","field":"0x19","source_key":"/inputs/C14/views/V0/0x19","via":"E06"},"visited":["E04","E05","E06"],"skipped":["E03","0x18","0x19","0x1a","0x1b","raw32","E07","E08","E09","E10","E11"],"A":{"key":"/case_cells/C14/E12","line":{"lines":[1391,1391],"byte_range":[169304,171420],"five":[2116,1,0,0,"8fcd49f484a5"]},"value":{"lines":[1391,1391],"byte_range":[169313,171419],"five":[2106,0,0,0,"4860b502c5d6"]},"decoded_value_short12":"4860b502c5d6"},"B":{"key":"edge[E12].case_C14","line":{"lines":[1437,1437],"byte_range":[235236,237744],"five":[2508,1,0,0,"370e7cb509e4"]},"value":{"lines":[1437,1437],"byte_range":[235249,237742],"five":[2493,0,0,0,"9436d0e7bc40"]},"decoded_value_short12":"51fe2074585a"}}}}
  "C15": {"source_view":"V0","view_origin":{"A":{"line":{"lines":[1192,1192],"byte_range":[24399,24761],"five":[362,1,0,0,"b88b4636a3fc"]},"value":{"lines":[1192,1192],"byte_range":[24408,24760],"five":[352,0,0,0,"0b1e570d8b24"]},"decoded_value_short12":"0b1e570d8b24"},"B":{"line":{"lines":[1210,1210],"byte_range":[26281,26717],"five":[436,1,0,0,"8d15f94d269d"]},"value":{"lines":[1210,1210],"byte_range":[26300,26714],"five":[414,0,0,0,"1d434cccf452"]},"decoded_value_short12":"0b1e570d8b24"}},"ordered_cells":{"E01":{"value":"V0","status":"VALUE","cause":null,"visited":["selected"],"skipped":[],"A":{"key":"/case_cells/C15/E01","line":{"lines":[1393,1393],"byte_range":[171427,171860],"five":[433,1,0,0,"c1370d38ad8c"]},"value":{"lines":[1393,1393],"byte_range":[171436,171859],"five":[423,0,0,0,"8edbcf897875"]},"decoded_value_short12":"8edbcf897875"},"B":{"key":"edge[E01].case_C15","line":{"lines":[1229,1229],"byte_range":[35796,36325],"five":[529,1,0,0,"a4dcf506d5a6"]},"value":{"lines":[1229,1229],"byte_range":[35809,36323],"five":[514,0,0,0,"56c4a63c7685"]},"decoded_value_short12":"4dc723dd9b65"}},"E02":{"value":0,"status":"VALUE","cause":null,"visited":["E01","0x0e"],"skipped":[],"A":{"key":"/case_cells/C15/E02","line":{"lines":[1394,1394],"byte_range":[171860,172421],"five":[561,1,0,0,"441ca59aebe8"]},"value":{"lines":[1394,1394],"byte_range":[171869,172420],"five":[551,0,0,0,"4342866c887e"]},"decoded_value_short12":"4342866c887e"},"B":{"key":"edge[E02].case_C15","line":{"lines":[1248,1248],"byte_range":[48022,48700],"five":[678,1,0,0,"620d9837be2f"]},"value":{"lines":[1248,1248],"byte_range":[48035,48698],"five":[663,0,0,0,"b3f71d5da6c0"]},"decoded_value_short12":"14dc17732749"}},"E03":{"value":[0,0],"status":"VALUE","cause":null,"visited":["E02","low7","multifunction"],"skipped":[],"A":{"key":"/case_cells/C15/E03","line":{"lines":[1395,1395],"byte_range":[172421,173249],"five":[828,1,0,0,"306f77016118"]},"value":{"lines":[1395,1395],"byte_range":[172430,173248],"five":[818,0,0,0,"4dc1fff2ca3f"]},"decoded_value_short12":"4dc1fff2ca3f"},"B":{"key":"edge[E03].case_C15","line":{"lines":[1267,1267],"byte_range":[64909,65876],"five":[967,1,0,0,"104d7e98da85"]},"value":{"lines":[1267,1267],"byte_range":[64922,65874],"five":[952,0,0,0,"6dc762c6d0f6"]},"decoded_value_short12":"65c542559d6b"}},"E04":{"value":"BAR2","status":"VALUE","cause":null,"visited":["E03","classify"],"skipped":[],"A":{"key":"/case_cells/C15/E04","line":{"lines":[1396,1396],"byte_range":[173249,173818],"five":[569,1,0,0,"82e56e4aa823"]},"value":{"lines":[1396,1396],"byte_range":[173258,173817],"five":[559,0,0,0,"0e58796ce7d1"]},"decoded_value_short12":"0e58796ce7d1"},"B":{"key":"edge[E04].case_C15","line":{"lines":[1286,1286],"byte_range":[78999,79680],"five":[681,1,0,0,"266f2622bdaf"]},"value":{"lines":[1286,1286],"byte_range":[79012,79678],"five":[666,0,0,0,"739e1adbe67e"]},"decoded_value_short12":"3afcd5a55b26"}},"E05":{"value":null,"status":"LAYOUT_GUARD","cause":{"reason":"LAYOUT_GUARD","origin_edge":"E05","field":"bridge_layout","source_key":"/case_cells/C15/E05/calculation/bridge_layout"},"visited":["E04","bridge_layout"],"skipped":["0x18"],"A":{"key":"/case_cells/C15/E05","line":{"lines":[1397,1397],"byte_range":[173818,174579],"five":[761,1,0,0,"5880bb68ae02"]},"value":{"lines":[1397,1397],"byte_range":[173827,174578],"five":[751,0,0,0,"3efed692fe00"]},"decoded_value_short12":"3efed692fe00"},"B":{"key":"edge[E05].case_C15","line":{"lines":[1305,1305],"byte_range":[94274,95168],"five":[894,1,0,0,"903ffbff230c"]},"value":{"lines":[1305,1305],"byte_range":[94287,95166],"five":[879,0,0,0,"0fd153b0352c"]},"decoded_value_short12":"30ece5b3f13e"}},"E06":{"value":null,"status":"LAYOUT_GUARD","cause":{"reason":"LAYOUT_GUARD","origin_edge":"E06","field":"bridge_layout","source_key":"/case_cells/C15/E06/calculation/bridge_layout"},"visited":["E04","bridge_layout"],"skipped":["0x19"],"A":{"key":"/case_cells/C15/E06","line":{"lines":[1398,1398],"byte_range":[174579,175340],"five":[761,1,0,0,"8aeb260f7fb0"]},"value":{"lines":[1398,1398],"byte_range":[174588,175339],"five":[751,0,0,0,"92f68015250d"]},"decoded_value_short12":"92f68015250d"},"B":{"key":"edge[E06].case_C15","line":{"lines":[1324,1324],"byte_range":[110212,111106],"five":[894,1,0,0,"7d8b6663d433"]},"value":{"lines":[1324,1324],"byte_range":[110225,111104],"five":[879,0,0,0,"7feedbf8ce6d"]},"decoded_value_short12":"15e4ef786f7c"}},"E07":{"value":null,"status":"LAYOUT_GUARD","cause":{"reason":"LAYOUT_GUARD","origin_edge":"E07","field":"bridge_layout","source_key":"/case_cells/C15/E07/calculation/bridge_layout"},"visited":["E04","bridge_layout"],"skipped":["0x1a"],"A":{"key":"/case_cells/C15/E07","line":{"lines":[1399,1399],"byte_range":[175340,176101],"five":[761,1,0,0,"f386f18a0f9c"]},"value":{"lines":[1399,1399],"byte_range":[175349,176100],"five":[751,0,0,0,"c1d45817415b"]},"decoded_value_short12":"c1d45817415b"},"B":{"key":"edge[E07].case_C15","line":{"lines":[1343,1343],"byte_range":[126091,126985],"five":[894,1,0,0,"b65ca400d1ce"]},"value":{"lines":[1343,1343],"byte_range":[126104,126983],"five":[879,0,0,0,"ac6c078987bf"]},"decoded_value_short12":"8a46c62e6579"}},"E08":{"value":null,"status":"LAYOUT_GUARD","cause":{"reason":"LAYOUT_GUARD","origin_edge":"E08","field":"bridge_layout","source_key":"/case_cells/C15/E08/calculation/bridge_layout"},"visited":["E04","bridge_layout"],"skipped":["0x1b"],"A":{"key":"/case_cells/C15/E08","line":{"lines":[1400,1400],"byte_range":[176101,176873],"five":[772,1,0,0,"d7f73e02f305"]},"value":{"lines":[1400,1400],"byte_range":[176110,176872],"five":[762,0,0,0,"34006a74f0f9"]},"decoded_value_short12":"34006a74f0f9"},"B":{"key":"edge[E08].case_C15","line":{"lines":[1362,1362],"byte_range":[142321,143226],"five":[905,1,0,0,"ae015c1b1107"]},"value":{"lines":[1362,1362],"byte_range":[142334,143224],"five":[890,0,0,0,"3af84d87c69e"]},"decoded_value_short12":"cb866ee2c16d"}},"E09":{"value":null,"status":"LAYOUT_GUARD","cause":{"reason":"LAYOUT_GUARD","origin_edge":"E05","field":"bridge_layout","source_key":"/case_cells/C15/E05/calculation/bridge_layout","via":"E05"},"visited":["E05"],"skipped":["U","parent_equal"],"A":{"key":"/case_cells/C15/E09","line":{"lines":[1401,1401],"byte_range":[176873,177648],"five":[775,1,0,0,"80168031c59e"]},"value":{"lines":[1401,1401],"byte_range":[176882,177647],"five":[765,0,0,0,"de78771af7af"]},"decoded_value_short12":"de78771af7af"},"B":{"key":"edge[E09].case_C15","line":{"lines":[1381,1381],"byte_range":[157976,158886],"five":[910,1,0,0,"17064fd331a9"]},"value":{"lines":[1381,1381],"byte_range":[157989,158884],"five":[895,0,0,0,"0d7b91632f2c"]},"decoded_value_short12":"189e9f9c22bf"}},"E10":{"value":null,"status":"LAYOUT_GUARD","cause":{"reason":"LAYOUT_GUARD","origin_edge":"E06","field":"bridge_layout","source_key":"/case_cells/C15/E06/calculation/bridge_layout","via":"E06"},"visited":["E06"],"skipped":["E07","interval_width"],"A":{"key":"/case_cells/C15/E10","line":{"lines":[1402,1402],"byte_range":[177648,178464],"five":[816,1,0,0,"999821c3663c"]},"value":{"lines":[1402,1402],"byte_range":[177657,178463],"five":[806,0,0,0,"0947f98a98ae"]},"decoded_value_short12":"0947f98a98ae"},"B":{"key":"edge[E10].case_C15","line":{"lines":[1400,1400],"byte_range":[174648,175600],"five":[952,1,0,0,"bb1d4619dcdf"]},"value":{"lines":[1400,1400],"byte_range":[174661,175598],"five":[937,0,0,0,"ab176c412ef1"]},"decoded_value_short12":"5581b7f557f9"}},"E11":{"value":null,"status":"LAYOUT_GUARD","cause":{"reason":"LAYOUT_GUARD","origin_edge":"E06","field":"bridge_layout","source_key":"/case_cells/C15/E06/calculation/bridge_layout","via":"E10"},"visited":["E10"],"skipped":["interval_nonempty","Q","lower_comparison","upper_comparison"],"A":{"key":"/case_cells/C15/E11","line":{"lines":[1403,1403],"byte_range":[178464,179571],"five":[1107,1,0,0,"5143be8ef00d"]},"value":{"lines":[1403,1403],"byte_range":[178473,179570],"five":[1097,0,0,0,"0856ea9c8373"]},"decoded_value_short12":"0856ea9c8373"},"B":{"key":"edge[E11].case_C15","line":{"lines":[1419,1419],"byte_range":[195643,196923],"five":[1280,1,0,0,"43829a8d82fd"]},"value":{"lines":[1419,1419],"byte_range":[195656,196921],"five":[1265,0,0,0,"3d12fe36c9ef"]},"decoded_value_short12":"7de27247f9a3"}},"E12":{"value":null,"status":"RAW_NOT_GIVEN","cause":{"reason":"RAW_NOT_GIVEN","origin_edge":"E12","field":"0x19","source_key":"/inputs/C15/views/V0/0x19"},"visited":["E04","0x18","0x19"],"skipped":["E03","0x1a","0x1b","raw32","E05","E06","E07","E08","E09","E10","E11"],"A":{"key":"/case_cells/C15/E12","line":{"lines":[1404,1404],"byte_range":[179571,181682],"five":[2111,1,0,0,"fc0a863ae6d4"]},"value":{"lines":[1404,1404],"byte_range":[179580,181681],"five":[2101,0,0,0,"1e8e064fa845"]},"decoded_value_short12":"1e8e064fa845"},"B":{"key":"edge[E12].case_C15","line":{"lines":[1438,1438],"byte_range":[237744,240243],"five":[2499,1,0,0,"79b9c54f641d"]},"value":{"lines":[1438,1438],"byte_range":[237757,240241],"five":[2484,0,0,0,"6a6356f08333"]},"decoded_value_short12":"b14cd89e908e"}}}}
  "C16": {"source_view":"V1","view_origin":{"A":{"line":{"lines":[1193,1193],"byte_range":[24761,25119],"five":[358,1,0,0,"f8bf3635ff2f"]},"value":{"lines":[1193,1193],"byte_range":[24770,25118],"five":[348,0,0,0,"363a47e596f0"]},"decoded_value_short12":"363a47e596f0"},"B":{"line":{"lines":[1211,1211],"byte_range":[26717,27149],"five":[432,1,0,0,"f37477ac1bd8"]},"value":{"lines":[1211,1211],"byte_range":[26736,27146],"five":[410,0,0,0,"8707bb1546b6"]},"decoded_value_short12":"363a47e596f0"}},"ordered_cells":{"E01":{"value":"V1","status":"VALUE","cause":null,"visited":["selected"],"skipped":[],"A":{"key":"/case_cells/C16/E01","line":{"lines":[1406,1406],"byte_range":[181689,182122],"five":[433,1,0,0,"082d282464fa"]},"value":{"lines":[1406,1406],"byte_range":[181698,182121],"five":[423,0,0,0,"478fbe1dbbb7"]},"decoded_value_short12":"478fbe1dbbb7"},"B":{"key":"edge[E01].case_C16","line":{"lines":[1230,1230],"byte_range":[36325,36854],"five":[529,1,0,0,"a257b117cf13"]},"value":{"lines":[1230,1230],"byte_range":[36338,36852],"five":[514,0,0,0,"2f8bdc19b87f"]},"decoded_value_short12":"ca048e38523c"}},"E02":{"value":130,"status":"VALUE","cause":null,"visited":["E01","0x0e"],"skipped":[],"A":{"key":"/case_cells/C16/E02","line":{"lines":[1407,1407],"byte_range":[182122,182689],"five":[567,1,0,0,"380141253549"]},"value":{"lines":[1407,1407],"byte_range":[182131,182688],"five":[557,0,0,0,"fe1797d7c83f"]},"decoded_value_short12":"fe1797d7c83f"},"B":{"key":"edge[E02].case_C16","line":{"lines":[1249,1249],"byte_range":[48700,49384],"five":[684,1,0,0,"377a6c259120"]},"value":{"lines":[1249,1249],"byte_range":[48713,49382],"five":[669,0,0,0,"225f9f1e8ca0"]},"decoded_value_short12":"4522bcf2aae8"}},"E03":{"value":[2,1],"status":"VALUE","cause":null,"visited":["E02","low7","multifunction"],"skipped":[],"A":{"key":"/case_cells/C16/E03","line":{"lines":[1408,1408],"byte_range":[182689,183519],"five":[830,1,0,0,"90f1fc3aae32"]},"value":{"lines":[1408,1408],"byte_range":[182698,183518],"five":[820,0,0,0,"922ba10e6f7d"]},"decoded_value_short12":"922ba10e6f7d"},"B":{"key":"edge[E03].case_C16","line":{"lines":[1268,1268],"byte_range":[65876,66845],"five":[969,1,0,0,"7b99b9cd9f15"]},"value":{"lines":[1268,1268],"byte_range":[65889,66843],"five":[954,0,0,0,"f944cd208123"]},"decoded_value_short12":"9024b2d49d14"}},"E04":{"value":"CARDBUS","status":"VALUE","cause":null,"visited":["E03","classify"],"skipped":[],"A":{"key":"/case_cells/C16/E04","line":{"lines":[1409,1409],"byte_range":[183519,184097],"five":[578,1,0,0,"054d3b5d9f56"]},"value":{"lines":[1409,1409],"byte_range":[183528,184096],"five":[568,0,0,0,"dacba50c1336"]},"decoded_value_short12":"dacba50c1336"},"B":{"key":"edge[E04].case_C16","line":{"lines":[1287,1287],"byte_range":[79680,80370],"five":[690,1,0,0,"cc3435e063ca"]},"value":{"lines":[1287,1287],"byte_range":[79693,80368],"five":[675,0,0,0,"b399ff7c511b"]},"decoded_value_short12":"b055b58d9522"}},"E05":{"value":8,"status":"VALUE","cause":null,"visited":["E04","bridge_layout","0x18"],"skipped":[],"A":{"key":"/case_cells/C16/E05","line":{"lines":[1410,1410],"byte_range":[184097,184796],"five":[699,1,0,0,"dbaad22989b0"]},"value":{"lines":[1410,1410],"byte_range":[184106,184795],"five":[689,0,0,0,"e6f32dc770f1"]},"decoded_value_short12":"e6f32dc770f1"},"B":{"key":"edge[E05].case_C16","line":{"lines":[1306,1306],"byte_range":[95168,96005],"five":[837,1,0,0,"7a4a5e688863"]},"value":{"lines":[1306,1306],"byte_range":[95181,96003],"five":[822,0,0,0,"52c55ac80a7d"]},"decoded_value_short12":"ef3b029ab967"}},"E06":{"value":9,"status":"VALUE","cause":null,"visited":["E04","bridge_layout","0x19"],"skipped":[],"A":{"key":"/case_cells/C16/E06","line":{"lines":[1411,1411],"byte_range":[184796,185495],"five":[699,1,0,0,"f999dd2cb588"]},"value":{"lines":[1411,1411],"byte_range":[184805,185494],"five":[689,0,0,0,"7de8ba943b8b"]},"decoded_value_short12":"7de8ba943b8b"},"B":{"key":"edge[E06].case_C16","line":{"lines":[1325,1325],"byte_range":[111106,111943],"five":[837,1,0,0,"5d4b8d7b56eb"]},"value":{"lines":[1325,1325],"byte_range":[111119,111941],"five":[822,0,0,0,"5645aa4fee05"]},"decoded_value_short12":"e9316aa5e08f"}},"E07":{"value":11,"status":"VALUE","cause":null,"visited":["E04","bridge_layout","0x1a"],"skipped":[],"A":{"key":"/case_cells/C16/E07","line":{"lines":[1412,1412],"byte_range":[185495,186197],"five":[702,1,0,0,"703af97fe9b6"]},"value":{"lines":[1412,1412],"byte_range":[185504,186196],"five":[692,0,0,0,"61768db05d5a"]},"decoded_value_short12":"61768db05d5a"},"B":{"key":"edge[E07].case_C16","line":{"lines":[1344,1344],"byte_range":[126985,127825],"five":[840,1,0,0,"80f81e03e234"]},"value":{"lines":[1344,1344],"byte_range":[126998,127823],"five":[825,0,0,0,"9b0811fd2705"]},"decoded_value_short12":"da3081f9fe4a"}},"E08":{"value":0,"status":"VALUE","cause":null,"visited":["E04","bridge_layout","0x1b"],"skipped":[],"A":{"key":"/case_cells/C16/E08","line":{"lines":[1413,1413],"byte_range":[186197,186918],"five":[721,1,0,0,"59cb7260ef1f"]},"value":{"lines":[1413,1413],"byte_range":[186206,186917],"five":[711,0,0,0,"2b4eb468e44f"]},"decoded_value_short12":"2b4eb468e44f"},"B":{"key":"edge[E08].case_C16","line":{"lines":[1363,1363],"byte_range":[143226,144085],"five":[859,1,0,0,"e7ad30ac9e85"]},"value":{"lines":[1363,1363],"byte_range":[143239,144083],"five":[844,0,0,0,"f7c8ff084665"]},"decoded_value_short12":"678d02972a08"}},"E09":{"value":true,"status":"VALUE","cause":null,"visited":["E05","U","parent_equal"],"skipped":[],"A":{"key":"/case_cells/C16/E09","line":{"lines":[1414,1414],"byte_range":[186918,187583],"five":[665,1,0,0,"e45aa7a7c02f"]},"value":{"lines":[1414,1414],"byte_range":[186927,187582],"five":[655,0,0,0,"93fa4445e22f"]},"decoded_value_short12":"93fa4445e22f"},"B":{"key":"edge[E09].case_C16","line":{"lines":[1382,1382],"byte_range":[158886,159681],"five":[795,1,0,0,"7850a9b25db3"]},"value":{"lines":[1382,1382],"byte_range":[158899,159679],"five":[780,0,0,0,"595eb63f1b21"]},"decoded_value_short12":"436113b9de75"}},"E10":{"value":[9,11,3],"status":"VALUE","cause":null,"visited":["E06","E07","interval_width"],"skipped":[],"A":{"key":"/case_cells/C16/E10","line":{"lines":[1415,1415],"byte_range":[187583,188335],"five":[752,1,0,0,"ac4134026521"]},"value":{"lines":[1415,1415],"byte_range":[187592,188334],"five":[742,0,0,0,"a60613ec0b1a"]},"decoded_value_short12":"a60613ec0b1a"},"B":{"key":"edge[E10].case_C16","line":{"lines":[1401,1401],"byte_range":[175600,176491],"five":[891,1,0,0,"5ff79aa8fd0e"]},"value":{"lines":[1401,1401],"byte_range":[175613,176489],"five":[876,0,0,0,"b00c2c76de61"]},"decoded_value_short12":"367530ad8855"}},"E11":{"value":false,"status":"VALUE","cause":null,"visited":["E10","interval_nonempty","Q","lower_comparison"],"skipped":["upper_comparison"],"A":{"key":"/case_cells/C16/E11","line":{"lines":[1416,1416],"byte_range":[188335,189338],"five":[1003,1,0,0,"e2cd082ca635"]},"value":{"lines":[1416,1416],"byte_range":[188344,189337],"five":[993,0,0,0,"76d0ae489ef1"]},"decoded_value_short12":"76d0ae489ef1"},"B":{"key":"edge[E11].case_C16","line":{"lines":[1420,1420],"byte_range":[196923,198094],"five":[1171,1,0,0,"10a4903a1102"]},"value":{"lines":[1420,1420],"byte_range":[196936,198092],"five":[1156,0,0,0,"af17df502f46"]},"decoded_value_short12":"17d846c79310"}},"E12":{"value":["CARDBUS",8,9,11,0,true,3,false],"status":"VALUE","cause":null,"visited":["E04","E05","E06","E07","E08","E09","E10","E11"],"skipped":["E03","0x18","0x19","0x1a","0x1b","raw32"],"A":{"key":"/case_cells/C16/E12","line":{"lines":[1417,1417],"byte_range":[189338,191561],"five":[2223,1,0,0,"07db1ac300dd"]},"value":{"lines":[1417,1417],"byte_range":[189347,191560],"five":[2213,0,0,0,"e018ee6b670f"]},"decoded_value_short12":"e018ee6b670f"},"B":{"key":"edge[E12].case_C16","line":{"lines":[1439,1439],"byte_range":[240243,242880],"five":[2637,1,0,0,"9ae5b8ffc1e7"]},"value":{"lines":[1439,1439],"byte_range":[240256,242878],"five":[2622,0,0,0,"60fd39ce7cb3"]},"decoded_value_short12":"a04ae33ba748"}}}}
  "C17": {"source_view":"V0","view_origin":{"A":{"line":{"lines":[1194,1194],"byte_range":[25119,25477],"five":[358,1,0,0,"6bbc715a64d6"]},"value":{"lines":[1194,1194],"byte_range":[25128,25476],"five":[348,0,0,0,"415141642847"]},"decoded_value_short12":"415141642847"},"B":{"line":{"lines":[1212,1212],"byte_range":[27149,27581],"five":[432,1,0,0,"89920d25d05d"]},"value":{"lines":[1212,1212],"byte_range":[27168,27578],"five":[410,0,0,0,"d3a4ecdc8e08"]},"decoded_value_short12":"415141642847"}},"ordered_cells":{"E01":{"value":"V0","status":"VALUE","cause":null,"visited":["selected"],"skipped":[],"A":{"key":"/case_cells/C17/E01","line":{"lines":[1419,1419],"byte_range":[191568,192001],"five":[433,1,0,0,"365136caa8f4"]},"value":{"lines":[1419,1419],"byte_range":[191577,192000],"five":[423,0,0,0,"9975ee52b61e"]},"decoded_value_short12":"9975ee52b61e"},"B":{"key":"edge[E01].case_C17","line":{"lines":[1231,1231],"byte_range":[36854,37383],"five":[529,1,0,0,"887506d8f4d3"]},"value":{"lines":[1231,1231],"byte_range":[36867,37381],"five":[514,0,0,0,"22f5763d9ce1"]},"decoded_value_short12":"bb5c6b5757b1"}},"E02":{"value":1,"status":"VALUE","cause":null,"visited":["E01","0x0e"],"skipped":[],"A":{"key":"/case_cells/C17/E02","line":{"lines":[1420,1420],"byte_range":[192001,192562],"five":[561,1,0,0,"70d4a158f893"]},"value":{"lines":[1420,1420],"byte_range":[192010,192561],"five":[551,0,0,0,"be042ceecee0"]},"decoded_value_short12":"be042ceecee0"},"B":{"key":"edge[E02].case_C17","line":{"lines":[1250,1250],"byte_range":[49384,50062],"five":[678,1,0,0,"b8043b837315"]},"value":{"lines":[1250,1250],"byte_range":[49397,50060],"five":[663,0,0,0,"209b55ab9829"]},"decoded_value_short12":"8ba354fc7ad2"}},"E03":{"value":[1,0],"status":"VALUE","cause":null,"visited":["E02","low7","multifunction"],"skipped":[],"A":{"key":"/case_cells/C17/E03","line":{"lines":[1421,1421],"byte_range":[192562,193390],"five":[828,1,0,0,"4abb99ec57d3"]},"value":{"lines":[1421,1421],"byte_range":[192571,193389],"five":[818,0,0,0,"52a67f5b75ee"]},"decoded_value_short12":"52a67f5b75ee"},"B":{"key":"edge[E03].case_C17","line":{"lines":[1269,1269],"byte_range":[66845,67812],"five":[967,1,0,0,"813662485239"]},"value":{"lines":[1269,1269],"byte_range":[66858,67810],"five":[952,0,0,0,"9b113bc7f92c"]},"decoded_value_short12":"2bf6b8a362c6"}},"E04":{"value":"BRIDGE","status":"VALUE","cause":null,"visited":["E03","classify"],"skipped":[],"A":{"key":"/case_cells/C17/E04","line":{"lines":[1422,1422],"byte_range":[193390,193965],"five":[575,1,0,0,"a3bfd5dcda8d"]},"value":{"lines":[1422,1422],"byte_range":[193399,193964],"five":[565,0,0,0,"88c45e05ca55"]},"decoded_value_short12":"88c45e05ca55"},"B":{"key":"edge[E04].case_C17","line":{"lines":[1288,1288],"byte_range":[80370,81057],"five":[687,1,0,0,"137d9280bbf1"]},"value":{"lines":[1288,1288],"byte_range":[80383,81055],"five":[672,0,0,0,"dd38d875bb2d"]},"decoded_value_short12":"9897a469a9e9"}},"E05":{"value":2,"status":"VALUE","cause":null,"visited":["E04","bridge_layout","0x18"],"skipped":[],"A":{"key":"/case_cells/C17/E05","line":{"lines":[1423,1423],"byte_range":[193965,194663],"five":[698,1,0,0,"f6044260d688"]},"value":{"lines":[1423,1423],"byte_range":[193974,194662],"five":[688,0,0,0,"9ba793e31889"]},"decoded_value_short12":"9ba793e31889"},"B":{"key":"edge[E05].case_C17","line":{"lines":[1307,1307],"byte_range":[96005,96841],"five":[836,1,0,0,"76738f528841"]},"value":{"lines":[1307,1307],"byte_range":[96018,96839],"five":[821,0,0,0,"fc128e1cd6cd"]},"decoded_value_short12":"86b2dd5660ce"}},"E06":{"value":3,"status":"VALUE","cause":null,"visited":["E04","bridge_layout","0x19"],"skipped":[],"A":{"key":"/case_cells/C17/E06","line":{"lines":[1424,1424],"byte_range":[194663,195361],"five":[698,1,0,0,"f85bc35ae56a"]},"value":{"lines":[1424,1424],"byte_range":[194672,195360],"five":[688,0,0,0,"550019c5821e"]},"decoded_value_short12":"550019c5821e"},"B":{"key":"edge[E06].case_C17","line":{"lines":[1326,1326],"byte_range":[111943,112779],"five":[836,1,0,0,"4e8fe89c4543"]},"value":{"lines":[1326,1326],"byte_range":[111956,112777],"five":[821,0,0,0,"8bc5c8ced343"]},"decoded_value_short12":"dd2fdac99118"}},"E07":{"value":5,"status":"VALUE","cause":null,"visited":["E04","bridge_layout","0x1a"],"skipped":[],"A":{"key":"/case_cells/C17/E07","line":{"lines":[1425,1425],"byte_range":[195361,196059],"five":[698,1,0,0,"998ecf75a465"]},"value":{"lines":[1425,1425],"byte_range":[195370,196058],"five":[688,0,0,0,"c4b7fdd7232a"]},"decoded_value_short12":"c4b7fdd7232a"},"B":{"key":"edge[E07].case_C17","line":{"lines":[1345,1345],"byte_range":[127825,128661],"five":[836,1,0,0,"4d2a39e89e72"]},"value":{"lines":[1345,1345],"byte_range":[127838,128659],"five":[821,0,0,0,"e34b4b0ac61a"]},"decoded_value_short12":"9c88bbce7b14"}},"E08":{"value":8,"status":"VALUE","cause":null,"visited":["E04","bridge_layout","0x1b"],"skipped":[],"A":{"key":"/case_cells/C17/E08","line":{"lines":[1426,1426],"byte_range":[196059,196779],"five":[720,1,0,0,"0a403711990a"]},"value":{"lines":[1426,1426],"byte_range":[196068,196778],"five":[710,0,0,0,"0b9d1aeda5ce"]},"decoded_value_short12":"0b9d1aeda5ce"},"B":{"key":"edge[E08].case_C17","line":{"lines":[1364,1364],"byte_range":[144085,144943],"five":[858,1,0,0,"a844857c66db"]},"value":{"lines":[1364,1364],"byte_range":[144098,144941],"five":[843,0,0,0,"6139eb024635"]},"decoded_value_short12":"3eb8c84a2d5c"}},"E09":{"value":null,"status":"RAW_NOT_GIVEN","cause":{"reason":"RAW_NOT_GIVEN","origin_edge":"E09","field":"U","source_key":"/inputs/C17/views/V0/U"},"visited":["E05","U"],"skipped":["parent_equal"],"A":{"key":"/case_cells/C17/E09","line":{"lines":[1427,1427],"byte_range":[196779,197500],"five":[721,1,0,0,"dce6d0d9e680"]},"value":{"lines":[1427,1427],"byte_range":[196788,197499],"five":[711,0,0,0,"458cc3e2872b"]},"decoded_value_short12":"458cc3e2872b"},"B":{"key":"edge[E09].case_C17","line":{"lines":[1383,1383],"byte_range":[159681,160538],"five":[857,1,0,0,"bead0d925b98"]},"value":{"lines":[1383,1383],"byte_range":[159694,160536],"five":[842,0,0,0,"33be7da32cf5"]},"decoded_value_short12":"6f5a8d49d04e"}},"E10":{"value":[3,5,3],"status":"VALUE","cause":null,"visited":["E06","E07","interval_width"],"skipped":[],"A":{"key":"/case_cells/C17/E10","line":{"lines":[1428,1428],"byte_range":[197500,198249],"five":[749,1,0,0,"c0ab5f631e68"]},"value":{"lines":[1428,1428],"byte_range":[197509,198248],"five":[739,0,0,0,"3e78ed30a5c7"]},"decoded_value_short12":"3e78ed30a5c7"},"B":{"key":"edge[E10].case_C17","line":{"lines":[1402,1402],"byte_range":[176491,177379],"five":[888,1,0,0,"c0fdb3920d89"]},"value":{"lines":[1402,1402],"byte_range":[176504,177377],"five":[873,0,0,0,"02bfd4010940"]},"decoded_value_short12":"16e29a6ce397"}},"E11":{"value":true,"status":"VALUE","cause":null,"visited":["E10","interval_nonempty","Q","lower_comparison","upper_comparison"],"skipped":[],"A":{"key":"/case_cells/C17/E11","line":{"lines":[1429,1429],"byte_range":[198249,199242],"five":[993,1,0,0,"5bf68e16f1b9"]},"value":{"lines":[1429,1429],"byte_range":[198258,199241],"five":[983,0,0,0,"40883abb8549"]},"decoded_value_short12":"40883abb8549"},"B":{"key":"edge[E11].case_C17","line":{"lines":[1421,1421],"byte_range":[198094,199255],"five":[1161,1,0,0,"b85695435f0c"]},"value":{"lines":[1421,1421],"byte_range":[198107,199253],"five":[1146,0,0,0,"7d7417890779"]},"decoded_value_short12":"62062d224253"}},"E12":{"value":null,"status":"RAW_NOT_GIVEN","cause":{"reason":"RAW_NOT_GIVEN","origin_edge":"E09","field":"U","source_key":"/inputs/C17/views/V0/U","via":"E09"},"visited":["E04","E05","E06","E07","E08","E09"],"skipped":["E03","0x18","0x19","0x1a","0x1b","raw32","E10","E11"],"A":{"key":"/case_cells/C17/E12","line":{"lines":[1430,1430],"byte_range":[199242,201325],"five":[2083,1,0,0,"4c5216f7d619"]},"value":{"lines":[1430,1430],"byte_range":[199251,201324],"five":[2073,0,0,0,"c43e1be2b599"]},"decoded_value_short12":"c43e1be2b599"},"B":{"key":"edge[E12].case_C17","line":{"lines":[1440,1440],"byte_range":[242880,245355],"five":[2475,1,0,0,"1e3296efc2bf"]},"value":{"lines":[1440,1440],"byte_range":[242893,245353],"five":[2460,0,0,0,"a1626f7f9ed1"]},"decoded_value_short12":"b7ddbaeb2c04"}}}}
  "C18": {"source_view":"V1","view_origin":{"A":{"line":{"lines":[1195,1195],"byte_range":[25477,25836],"five":[359,1,0,0,"b65dba5c91ca"]},"value":{"lines":[1195,1195],"byte_range":[25486,25835],"five":[349,0,0,0,"ae1e3d5a097a"]},"decoded_value_short12":"ae1e3d5a097a"},"B":{"line":{"lines":[1213,1213],"byte_range":[27581,28014],"five":[433,1,0,0,"ae5855645ebb"]},"value":{"lines":[1213,1213],"byte_range":[27600,28011],"five":[411,0,0,0,"6633000ca744"]},"decoded_value_short12":"ae1e3d5a097a"}},"ordered_cells":{"E01":{"value":"V1","status":"VALUE","cause":null,"visited":["selected"],"skipped":[],"A":{"key":"/case_cells/C18/E01","line":{"lines":[1432,1432],"byte_range":[201332,201765],"five":[433,1,0,0,"0bf22d585030"]},"value":{"lines":[1432,1432],"byte_range":[201341,201764],"five":[423,0,0,0,"6062a15c9872"]},"decoded_value_short12":"6062a15c9872"},"B":{"key":"edge[E01].case_C18","line":{"lines":[1232,1232],"byte_range":[37383,37913],"five":[530,1,0,0,"c5abc1f8f68c"]},"value":{"lines":[1232,1232],"byte_range":[37396,37910],"five":[514,0,0,0,"6c9700feae96"]},"decoded_value_short12":"9a73e3698ec3"}},"E02":{"value":2,"status":"VALUE","cause":null,"visited":["E01","0x0e"],"skipped":[],"A":{"key":"/case_cells/C18/E02","line":{"lines":[1433,1433],"byte_range":[201765,202326],"five":[561,1,0,0,"104ac4d9a82c"]},"value":{"lines":[1433,1433],"byte_range":[201774,202325],"five":[551,0,0,0,"1b865f8bea5b"]},"decoded_value_short12":"1b865f8bea5b"},"B":{"key":"edge[E02].case_C18","line":{"lines":[1251,1251],"byte_range":[50062,50741],"five":[679,1,0,0,"80b426110854"]},"value":{"lines":[1251,1251],"byte_range":[50075,50738],"five":[663,0,0,0,"c9a4154a57da"]},"decoded_value_short12":"e43fed4afc07"}},"E03":{"value":[2,0],"status":"VALUE","cause":null,"visited":["E02","low7","multifunction"],"skipped":[],"A":{"key":"/case_cells/C18/E03","line":{"lines":[1434,1434],"byte_range":[202326,203154],"five":[828,1,0,0,"402f19519ea6"]},"value":{"lines":[1434,1434],"byte_range":[202335,203153],"five":[818,0,0,0,"7ed72d8482af"]},"decoded_value_short12":"7ed72d8482af"},"B":{"key":"edge[E03].case_C18","line":{"lines":[1270,1270],"byte_range":[67812,68780],"five":[968,1,0,0,"dc0533155684"]},"value":{"lines":[1270,1270],"byte_range":[67825,68777],"five":[952,0,0,0,"70d3b38a9752"]},"decoded_value_short12":"e90a692e11b6"}},"E04":{"value":"CARDBUS","status":"VALUE","cause":null,"visited":["E03","classify"],"skipped":[],"A":{"key":"/case_cells/C18/E04","line":{"lines":[1435,1435],"byte_range":[203154,203732],"five":[578,1,0,0,"ddeea4dea64d"]},"value":{"lines":[1435,1435],"byte_range":[203163,203731],"five":[568,0,0,0,"d861652b9269"]},"decoded_value_short12":"d861652b9269"},"B":{"key":"edge[E04].case_C18","line":{"lines":[1289,1289],"byte_range":[81057,81748],"five":[691,1,0,0,"64506b1c888d"]},"value":{"lines":[1289,1289],"byte_range":[81070,81745],"five":[675,0,0,0,"2955cb8f5ad2"]},"decoded_value_short12":"0a7c0af15786"}},"E05":{"value":5,"status":"VALUE","cause":null,"visited":["E04","bridge_layout","0x18"],"skipped":[],"A":{"key":"/case_cells/C18/E05","line":{"lines":[1436,1436],"byte_range":[203732,204431],"five":[699,1,0,0,"855ffa537a06"]},"value":{"lines":[1436,1436],"byte_range":[203741,204430],"five":[689,0,0,0,"68db1b75acd6"]},"decoded_value_short12":"68db1b75acd6"},"B":{"key":"edge[E05].case_C18","line":{"lines":[1308,1308],"byte_range":[96841,97679],"five":[838,1,0,0,"ea37314fd792"]},"value":{"lines":[1308,1308],"byte_range":[96854,97676],"five":[822,0,0,0,"dbb829505c5d"]},"decoded_value_short12":"feac993337d2"}},"E06":{"value":6,"status":"VALUE","cause":null,"visited":["E04","bridge_layout","0x19"],"skipped":[],"A":{"key":"/case_cells/C18/E06","line":{"lines":[1437,1437],"byte_range":[204431,205130],"five":[699,1,0,0,"baea71e78c6a"]},"value":{"lines":[1437,1437],"byte_range":[204440,205129],"five":[689,0,0,0,"f440da951bc2"]},"decoded_value_short12":"f440da951bc2"},"B":{"key":"edge[E06].case_C18","line":{"lines":[1327,1327],"byte_range":[112779,113617],"five":[838,1,0,0,"0ec0118e9340"]},"value":{"lines":[1327,1327],"byte_range":[112792,113614],"five":[822,0,0,0,"09433430cc0d"]},"decoded_value_short12":"8e85e57b8497"}},"E07":{"value":7,"status":"VALUE","cause":null,"visited":["E04","bridge_layout","0x1a"],"skipped":[],"A":{"key":"/case_cells/C18/E07","line":{"lines":[1438,1438],"byte_range":[205130,205829],"five":[699,1,0,0,"37c3df169340"]},"value":{"lines":[1438,1438],"byte_range":[205139,205828],"five":[689,0,0,0,"2e5693ff5be1"]},"decoded_value_short12":"2e5693ff5be1"},"B":{"key":"edge[E07].case_C18","line":{"lines":[1346,1346],"byte_range":[128661,129499],"five":[838,1,0,0,"7168d0c2de13"]},"value":{"lines":[1346,1346],"byte_range":[128674,129496],"five":[822,0,0,0,"3fed699e7df7"]},"decoded_value_short12":"cb1ce3b7c57d"}},"E08":{"value":32,"status":"VALUE","cause":null,"visited":["E04","bridge_layout","0x1b"],"skipped":[],"A":{"key":"/case_cells/C18/E08","line":{"lines":[1439,1439],"byte_range":[205829,206553],"five":[724,1,0,0,"159c6c8669ff"]},"value":{"lines":[1439,1439],"byte_range":[205838,206552],"five":[714,0,0,0,"98eb0782f0e5"]},"decoded_value_short12":"98eb0782f0e5"},"B":{"key":"edge[E08].case_C18","line":{"lines":[1365,1365],"byte_range":[144943,145806],"five":[863,1,0,0,"d2bd016d72e2"]},"value":{"lines":[1365,1365],"byte_range":[144956,145803],"five":[847,0,0,0,"68cea40e17b0"]},"decoded_value_short12":"64f58431c71d"}},"E09":{"value":true,"status":"VALUE","cause":null,"visited":["E05","U","parent_equal"],"skipped":[],"A":{"key":"/case_cells/C18/E09","line":{"lines":[1440,1440],"byte_range":[206553,207218],"five":[665,1,0,0,"030353bf691b"]},"value":{"lines":[1440,1440],"byte_range":[206562,207217],"five":[655,0,0,0,"cfaf66f98159"]},"decoded_value_short12":"cfaf66f98159"},"B":{"key":"edge[E09].case_C18","line":{"lines":[1384,1384],"byte_range":[160538,161334],"five":[796,1,0,0,"34929890a2b7"]},"value":{"lines":[1384,1384],"byte_range":[160551,161331],"five":[780,0,0,0,"bfbac585a59d"]},"decoded_value_short12":"68399f833308"}},"E10":{"value":[6,7,2],"status":"VALUE","cause":null,"visited":["E06","E07","interval_width"],"skipped":[],"A":{"key":"/case_cells/C18/E10","line":{"lines":[1441,1441],"byte_range":[207218,207967],"five":[749,1,0,0,"fc6401293d5b"]},"value":{"lines":[1441,1441],"byte_range":[207227,207966],"five":[739,0,0,0,"5c75851c0af5"]},"decoded_value_short12":"5c75851c0af5"},"B":{"key":"edge[E10].case_C18","line":{"lines":[1403,1403],"byte_range":[177379,178268],"five":[889,1,0,0,"d2be81d19866"]},"value":{"lines":[1403,1403],"byte_range":[177392,178265],"five":[873,0,0,0,"a102bcf98a42"]},"decoded_value_short12":"3272d723d1ee"}},"E11":{"value":null,"status":"RAW_NOT_GIVEN","cause":{"reason":"RAW_NOT_GIVEN","origin_edge":"E11","field":"Q","source_key":"/inputs/C18/views/V1/Q"},"visited":["E10","interval_nonempty","Q"],"skipped":["lower_comparison","upper_comparison"],"A":{"key":"/case_cells/C18/E11","line":{"lines":[1442,1442],"byte_range":[207967,209020],"five":[1053,1,0,0,"82eb1895cc91"]},"value":{"lines":[1442,1442],"byte_range":[207976,209019],"five":[1043,0,0,0,"af4bb50fc2e5"]},"decoded_value_short12":"af4bb50fc2e5"},"B":{"key":"edge[E11].case_C18","line":{"lines":[1422,1422],"byte_range":[199255,200483],"five":[1228,1,0,0,"1f12103250f9"]},"value":{"lines":[1422,1422],"byte_range":[199268,200480],"five":[1212,0,0,0,"d9cfd830a8b1"]},"decoded_value_short12":"8882ba268630"}},"E12":{"value":null,"status":"RAW_NOT_GIVEN","cause":{"reason":"RAW_NOT_GIVEN","origin_edge":"E11","field":"Q","source_key":"/inputs/C18/views/V1/Q","via":"E11"},"visited":["E04","E05","E06","E07","E08","E09","E10","E11"],"skipped":["E03","0x18","0x19","0x1a","0x1b","raw32"],"A":{"key":"/case_cells/C18/E12","line":{"lines":[1443,1443],"byte_range":[209020,211096],"five":[2076,1,0,0,"23754573c216"]},"value":{"lines":[1443,1443],"byte_range":[209029,211095],"five":[2066,0,0,0,"6c8482bc09a3"]},"decoded_value_short12":"6c8482bc09a3"},"B":{"key":"edge[E12].case_C18","line":{"lines":[1441,1441],"byte_range":[245355,247824],"five":[2469,1,0,0,"223fe9f47d15"]},"value":{"lines":[1441,1441],"byte_range":[245368,247821],"five":[2453,0,0,0,"dce296b08a75"]},"decoded_value_short12":"3a383fbab2a4"}}}}
T_source_bindings:
  "Q01": {"source_key":"Q01","path":"mykernel/include/uapi/asm-generic/pci_regs.h","ref":"refs/remotes/origin/time","version_short12":"a039d9803ade","blob":"c94ea649681d","lines":[78,78],"five":[46,1,0,6,"c8c21370b9cc"],"consumed_in":"头读与存储类型段"}
  "Q02": {"source_key":"Q02","path":"mykernel/include/uapi/asm-generic/pci_regs.h","ref":"refs/remotes/origin/time","version_short12":"a039d9803ade","blob":"c94ea649681d","lines":[79,79],"five":[37,1,0,5,"86d10b4749c3"],"consumed_in":"头读与存储类型段"}
  "Q03": {"source_key":"Q03","path":"mykernel/include/uapi/asm-generic/pci_regs.h","ref":"refs/remotes/origin/time","version_short12":"a039d9803ade","blob":"c94ea649681d","lines":[80,80],"five":[36,1,0,5,"6319303acb34"],"consumed_in":"头部布局和四字节字段表"}
  "Q04": {"source_key":"Q04","path":"mykernel/include/uapi/asm-generic/pci_regs.h","ref":"refs/remotes/origin/time","version_short12":"a039d9803ade","blob":"c94ea649681d","lines":[81,81],"five":[36,1,0,5,"3a9bf7b829a5"],"consumed_in":"头部布局和四字节字段表"}
  "Q05": {"source_key":"Q05","path":"mykernel/include/uapi/asm-generic/pci_regs.h","ref":"refs/remotes/origin/time","version_short12":"a039d9803ade","blob":"c94ea649681d","lines":[82,82],"five":[37,1,0,5,"13f06b1a8b51"],"consumed_in":"头部布局和四字节字段表"}
  "Q06": {"source_key":"Q06","path":"mykernel/include/uapi/asm-generic/pci_regs.h","ref":"refs/remotes/origin/time","version_short12":"a039d9803ade","blob":"c94ea649681d","lines":[97,97],"five":[65,1,0,6,"d88d6522dde4"],"consumed_in":"头部布局和四字节字段表"}
  "Q07": {"source_key":"Q07","path":"mykernel/include/uapi/asm-generic/pci_regs.h","ref":"refs/remotes/origin/time","version_short12":"a039d9803ade","blob":"c94ea649681d","lines":[130,130],"five":[56,1,0,4,"fd44b78f94d0"],"consumed_in":"头部布局和四字节字段表"}
  "Q08": {"source_key":"Q08","path":"mykernel/include/uapi/asm-generic/pci_regs.h","ref":"refs/remotes/origin/time","version_short12":"a039d9803ade","blob":"c94ea649681d","lines":[131,131],"five":[59,1,0,3,"fd88bac4f587"],"consumed_in":"头部布局和四字节字段表"}
  "Q09": {"source_key":"Q09","path":"mykernel/include/uapi/asm-generic/pci_regs.h","ref":"refs/remotes/origin/time","version_short12":"a039d9803ade","blob":"c94ea649681d","lines":[132,132],"five":[77,1,0,3,"2ebf0abb2361"],"consumed_in":"头部布局和四字节字段表"}
  "Q10": {"source_key":"Q10","path":"mykernel/include/uapi/asm-generic/pci_regs.h","ref":"refs/remotes/origin/time","version_short12":"a039d9803ade","blob":"c94ea649681d","lines":[133,133],"five":[80,1,0,3,"dc1fbf1ad54f"],"consumed_in":"头部布局和四字节字段表"}
  "Q11": {"source_key":"Q11","path":"mykernel/include/uapi/asm-generic/pci_regs.h","ref":"refs/remotes/origin/time","version_short12":"a039d9803ade","blob":"c94ea649681d","lines":[173,173],"five":[54,1,0,3,"dd7f2ec1d459"],"consumed_in":"头部布局和四字节字段表"}
  "Q12": {"source_key":"Q12","path":"mykernel/include/uapi/asm-generic/pci_regs.h","ref":"refs/remotes/origin/time","version_short12":"a039d9803ade","blob":"c94ea649681d","lines":[174,174],"five":[56,1,0,4,"6478b59d0bd4"],"consumed_in":"头部布局和四字节字段表"}
  "Q13": {"source_key":"Q13","path":"mykernel/include/uapi/asm-generic/pci_regs.h","ref":"refs/remotes/origin/time","version_short12":"a039d9803ade","blob":"c94ea649681d","lines":[175,175],"five":[66,1,0,3,"3760e3d724dc"],"consumed_in":"头部布局和四字节字段表"}
  "Q14": {"source_key":"Q14","path":"mykernel/include/uapi/asm-generic/pci_regs.h","ref":"refs/remotes/origin/time","version_short12":"a039d9803ade","blob":"c94ea649681d","lines":[176,176],"five":[63,1,0,3,"7848cef489a2"],"consumed_in":"头部布局和四字节字段表"}
  "Q15": {"source_key":"Q15","path":"mykernel/drivers/pci/probe.c","ref":"refs/remotes/origin/time","version_short12":"a039d9803ade","blob":"e808a2e9aa98","lines":[93,97],"five":[129,5,0,3,"7f0542d0c079"],"consumed_in":"头读与存储类型段"}
  "Q16": {"source_key":"Q16","path":"mykernel/drivers/pci/probe.c","ref":"refs/remotes/origin/time","version_short12":"a039d9803ade","blob":"e808a2e9aa98","lines":[120,120],"five":[31,1,0,1,"d958037d0240"],"consumed_in":"头读与存储类型段"}
  "Q17": {"source_key":"Q17","path":"mykernel/drivers/pci/probe.c","ref":"refs/remotes/origin/time","version_short12":"a039d9803ade","blob":"e808a2e9aa98","lines":[125,126],"five":[77,2,0,2,"305e06f0ea9e"],"consumed_in":"头读与存储类型段"}
  "Q18": {"source_key":"Q18","path":"mykernel/include/linux/device/pci.h","ref":"refs/remotes/origin/time","version_short12":"a039d9803ade","blob":"ea7f708f9879","lines":[516,516],"five":[68,1,0,9,"c134aaf00a6f"],"consumed_in":"头读与存储类型段"}
  "Q19": {"source_key":"Q19","path":"mykernel/include/linux/device/pci.h","ref":"refs/remotes/origin/time","version_short12":"a039d9803ade","blob":"ea7f708f9879","lines":[599,599],"five":[61,1,0,5,"96667057eacf"],"consumed_in":"头读与存储类型段"}
  "O01": {"source_key":"O01","path":"mykernel/include/uapi/asm-generic/pci_regs.h","ref":"refs/remotes/origin/time","version_short12":"a039d9803ade","blob":"c94ea649681d","lines":[129,129],"five":[42,1,0,1,"ee15693c7064"],"consumed_in":"头部布局和四字节字段表"}
  "O02": {"source_key":"O02","path":"mykernel/include/uapi/asm-generic/pci_regs.h","ref":"refs/remotes/origin/time","version_short12":"a039d9803ade","blob":"c94ea649681d","lines":[169,169],"five":[39,1,0,1,"5b4e368bfba9"],"consumed_in":"头部布局和四字节字段表"}
  "O03": {"source_key":"O03","path":"mykernel/include/uapi/asm-generic/pci_regs.h","ref":"refs/remotes/origin/time","version_short12":"a039d9803ade","blob":"c94ea649681d","lines":[77,77],"five":[47,1,0,5,"4400adacf9bb"],"consumed_in":"偏移对照、注释与软件对象边界"}
  "O04": {"source_key":"O04","path":"mykernel/include/uapi/asm-generic/pci_regs.h","ref":"refs/remotes/origin/time","version_short12":"a039d9803ade","blob":"c94ea649681d","lines":[134,135],"five":[89,2,0,7,"cd7d911fc147"],"consumed_in":"偏移对照、注释与软件对象边界"}
  "O05": {"source_key":"O05","path":"mykernel/include/uapi/asm-generic/pci_regs.h","ref":"refs/remotes/origin/time","version_short12":"a039d9803ade","blob":"c94ea649681d","lines":[177,178],"five":[71,2,0,4,"d0db7dfc1420"],"consumed_in":"偏移对照、注释与软件对象边界"}
  "O06": {"source_key":"O06","path":"mykernel/include/linux/device/pci.h","ref":"refs/remotes/origin/time","version_short12":"a039d9803ade","blob":"ea7f708f9879","lines":[840,841],"five":[100,2,0,11,"818653b89a33"],"consumed_in":"偏移对照、注释与软件对象边界"}
  "O07": {"source_key":"O07","path":"mykernel/include/linux/device/pci.h","ref":"refs/remotes/origin/time","version_short12":"a039d9803ade","blob":"ea7f708f9879","lines":[834,834],"five":[68,1,0,3,"3ceb53c38d6c"],"consumed_in":"偏移对照、注释与软件对象边界"}
  "O08": {"source_key":"O08","path":"mykernel/drivers/pci/probe.c","ref":"refs/remotes/origin/time","version_short12":"a039d9803ade","blob":"e808a2e9aa98","lines":[127,128],"five":[75,2,0,2,"7e6780a624cb"],"consumed_in":"偏移对照、注释与软件对象边界"}
  "O09": {"source_key":"O09","path":"mykernel/include/linux/kernel/asm-generic/int-ll64.h","ref":"refs/remotes/origin/time","version_short12":"a039d9803ade","blob":"101d49bbd30f","lines":[15,15],"five":[19,1,0,3,"4e780d090f6e"],"consumed_in":"头读与存储类型段"}
  "O10": {"source_key":"O10","path":"mykernel/include/uapi/asm-generic/int-ll64.h","ref":"refs/remotes/origin/time","version_short12":"a039d9803ade","blob":"14802a5ae5f4","lines":[21,21],"five":[30,1,0,3,"a6024bffdfca"],"consumed_in":"头读与存储类型段"}
signed_graph_sample_cells:
  "A.C02.E01": {"key":"/case_cells/C02/E01","definition":"/edges/E01","definition_value":{"lines":[1197,1197],"byte_range":[25852,26139],"five":[287,0,0,0,"529ede120c56"]},"location":{"lines":[1224,1224],"byte_range":[41690,42123],"five":[433,1,0,0,"ea44f8a8dfec"]},"original_value_segment":{"lines":[1224,1224],"byte_range":[41699,42122],"five":[423,0,0,0,"a168fa61f948"]},"expected_type":"view_id","unit":"identity","returned":"V0","result_events":1,"first_cause":null,"final":"VALUE"}
  "A.C02.E02": {"key":"/case_cells/C02/E02","definition":"/edges/E02","definition_value":{"lines":[1198,1198],"byte_range":[26149,26570],"five":[421,0,0,0,"fef30bb8c0b1"]},"location":{"lines":[1225,1225],"byte_range":[42123,42690],"five":[567,1,0,0,"15b3ffe0358b"]},"original_value_segment":{"lines":[1225,1225],"byte_range":[42132,42689],"five":[557,0,0,0,"68855d23db23"]},"expected_type":"u8","unit":"configuration_byte","returned":129,"result_events":1,"first_cause":null,"final":"VALUE"}
  "A.C02.E03": {"key":"/case_cells/C02/E03","definition":"/edges/E03","definition_value":{"lines":[1199,1199],"byte_range":[26580,27039],"five":[459,0,0,0,"e779bfd684ce"]},"location":{"lines":[1226,1226],"byte_range":[42690,43520],"five":[830,1,0,0,"d33a2e375169"]},"original_value_segment":{"lines":[1226,1226],"byte_range":[42699,43519],"five":[820,0,0,0,"4c9c335b00c4"]},"expected_type":["u8","unsigned_int_bitfield_1"],"unit":["header_type_code","boolean_bit"],"returned":[1,1],"result_events":1,"first_cause":null,"final":"VALUE"}
  "A.C02.E04": {"key":"/case_cells/C02/E04","definition":"/edges/E04","definition_value":{"lines":[1200,1200],"byte_range":[27049,27486],"five":[437,0,0,0,"3ff062dc6a89"]},"location":{"lines":[1227,1227],"byte_range":[43520,44095],"five":[575,1,0,0,"62d22de00dfb"]},"original_value_segment":{"lines":[1227,1227],"byte_range":[43529,44094],"five":[565,0,0,0,"cd024914aa68"]},"expected_type":"layout_id","unit":"layout","returned":"BRIDGE","result_events":1,"first_cause":null,"final":"VALUE"}
  "A.C02.E05": {"key":"/case_cells/C02/E05","definition":"/edges/E05","definition_value":{"lines":[1201,1201],"byte_range":[27496,27904],"five":[408,0,0,0,"a46e3aef939b"]},"location":{"lines":[1228,1228],"byte_range":[44095,44793],"five":[698,1,0,0,"375a9cdf53d3"]},"original_value_segment":{"lines":[1228,1228],"byte_range":[44104,44792],"five":[688,0,0,0,"6df79458ec3c"]},"expected_type":"u8","unit":"bus_number","returned":2,"result_events":1,"first_cause":null,"final":"VALUE"}
  "A.C02.E06": {"key":"/case_cells/C02/E06","definition":"/edges/E06","definition_value":{"lines":[1202,1202],"byte_range":[27914,28324],"five":[410,0,0,0,"938a2f00e3f9"]},"location":{"lines":[1229,1229],"byte_range":[44793,45491],"five":[698,1,0,0,"8d940a835f0a"]},"original_value_segment":{"lines":[1229,1229],"byte_range":[44802,45490],"five":[688,0,0,0,"4323ae1e210b"]},"expected_type":"u8","unit":"bus_number","returned":3,"result_events":1,"first_cause":null,"final":"VALUE"}
  "A.C02.E07": {"key":"/case_cells/C02/E07","definition":"/edges/E07","definition_value":{"lines":[1203,1203],"byte_range":[28334,28745],"five":[411,0,0,0,"c764730fe64a"]},"location":{"lines":[1230,1230],"byte_range":[45491,46189],"five":[698,1,0,0,"25f5f3e2c7e4"]},"original_value_segment":{"lines":[1230,1230],"byte_range":[45500,46188],"five":[688,0,0,0,"d27a5572882e"]},"expected_type":"u8","unit":"bus_number","returned":7,"result_events":1,"first_cause":null,"final":"VALUE"}
  "A.C02.E08": {"key":"/case_cells/C02/E08","definition":"/edges/E08","definition_value":{"lines":[1204,1204],"byte_range":[28755,29179],"five":[424,0,0,0,"7963fa2c214f"]},"location":{"lines":[1231,1231],"byte_range":[46189,46915],"five":[726,1,0,0,"16a7838fade6"]},"original_value_segment":{"lines":[1231,1231],"byte_range":[46198,46914],"five":[716,0,0,0,"6847164a29ba"]},"expected_type":"u8","unit":"unscaled_latency_byte","returned":128,"result_events":1,"first_cause":null,"final":"VALUE"}
  "A.C02.E09": {"key":"/case_cells/C02/E09","definition":"/edges/E09","definition_value":{"lines":[1205,1205],"byte_range":[29189,29588],"five":[399,0,0,0,"1b89380a6a19"]},"location":{"lines":[1232,1232],"byte_range":[46915,47580],"five":[665,1,0,0,"b226436d3edc"]},"original_value_segment":{"lines":[1232,1232],"byte_range":[46924,47579],"five":[655,0,0,0,"123eec0ba5c5"]},"expected_type":"bool","unit":"equality","returned":true,"result_events":1,"first_cause":null,"final":"VALUE"}
  "A.C02.E10": {"key":"/case_cells/C02/E10","definition":"/edges/E10","definition_value":{"lines":[1206,1206],"byte_range":[29598,30070],"five":[472,0,0,0,"051187f34c29"]},"location":{"lines":[1233,1233],"byte_range":[47580,48329],"five":[749,1,0,0,"5dcb8293429d"]},"original_value_segment":{"lines":[1233,1233],"byte_range":[47589,48328],"five":[739,0,0,0,"82f98817b1cd"]},"expected_type":["u8","u8","int"],"unit":["bus_number","bus_number","bus_count"],"returned":[3,7,5],"result_events":1,"first_cause":null,"final":"VALUE"}
  "A.C02.E11": {"key":"/case_cells/C02/E11","definition":"/edges/E11","definition_value":{"lines":[1207,1207],"byte_range":[30080,30503],"five":[423,0,0,0,"b0a90f3f4925"]},"location":{"lines":[1234,1234],"byte_range":[48329,49322],"five":[993,1,0,0,"fe462e87bdd9"]},"original_value_segment":{"lines":[1234,1234],"byte_range":[48338,49321],"five":[983,0,0,0,"687d7a9d068e"]},"expected_type":"bool","unit":"membership","returned":true,"result_events":1,"first_cause":null,"final":"VALUE"}
  "A.C02.E12": {"key":"/case_cells/C02/E12","definition":"/edges/E12","definition_value":{"lines":[1208,1208],"byte_range":[30513,31826],"five":[1313,0,0,0,"4f0373a20dcf"]},"location":{"lines":[1235,1235],"byte_range":[49322,51541],"five":[2219,1,0,0,"7f06695fa777"]},"original_value_segment":{"lines":[1235,1235],"byte_range":[49331,51540],"five":[2209,0,0,0,"063e2d18b5c7"]},"expected_type":["layout_id","u8","u8","u8","u8","bool","int","bool"],"unit":["layout","bus_number","bus_number","bus_number","unscaled_latency_byte","equality","bus_count","membership"],"returned":["BRIDGE",2,3,7,128,true,5,true],"result_events":1,"first_cause":null,"final":"VALUE"}
  "A.C06.E01": {"key":"/case_cells/C06/E01","definition":"/edges/E01","definition_value":{"lines":[1197,1197],"byte_range":[25852,26139],"five":[287,0,0,0,"529ede120c56"]},"location":{"lines":[1276,1276],"byte_range":[81149,81582],"five":[433,1,0,0,"9ad29bf96de6"]},"original_value_segment":{"lines":[1276,1276],"byte_range":[81158,81581],"five":[423,0,0,0,"b303bce08cd9"]},"expected_type":"view_id","unit":"identity","returned":"V0","result_events":1,"first_cause":null,"final":"VALUE"}
  "A.C06.E02": {"key":"/case_cells/C06/E02","definition":"/edges/E02","definition_value":{"lines":[1198,1198],"byte_range":[26149,26570],"five":[421,0,0,0,"fef30bb8c0b1"]},"location":{"lines":[1277,1277],"byte_range":[81582,82143],"five":[561,1,0,0,"73b278e036ed"]},"original_value_segment":{"lines":[1277,1277],"byte_range":[81591,82142],"five":[551,0,0,0,"6d16fa8fb07a"]},"expected_type":"u8","unit":"configuration_byte","returned":1,"result_events":1,"first_cause":null,"final":"VALUE"}
  "A.C06.E03": {"key":"/case_cells/C06/E03","definition":"/edges/E03","definition_value":{"lines":[1199,1199],"byte_range":[26580,27039],"five":[459,0,0,0,"e779bfd684ce"]},"location":{"lines":[1278,1278],"byte_range":[82143,82971],"five":[828,1,0,0,"d967de9a8208"]},"original_value_segment":{"lines":[1278,1278],"byte_range":[82152,82970],"five":[818,0,0,0,"ea24647a484b"]},"expected_type":["u8","unsigned_int_bitfield_1"],"unit":["header_type_code","boolean_bit"],"returned":[1,0],"result_events":1,"first_cause":null,"final":"VALUE"}
  "A.C06.E04": {"key":"/case_cells/C06/E04","definition":"/edges/E04","definition_value":{"lines":[1200,1200],"byte_range":[27049,27486],"five":[437,0,0,0,"3ff062dc6a89"]},"location":{"lines":[1279,1279],"byte_range":[82971,83546],"five":[575,1,0,0,"6981e68b4b7f"]},"original_value_segment":{"lines":[1279,1279],"byte_range":[82980,83545],"five":[565,0,0,0,"891010fdfe80"]},"expected_type":"layout_id","unit":"layout","returned":"BRIDGE","result_events":1,"first_cause":null,"final":"VALUE"}
  "A.C06.E05": {"key":"/case_cells/C06/E05","definition":"/edges/E05","definition_value":{"lines":[1201,1201],"byte_range":[27496,27904],"five":[408,0,0,0,"a46e3aef939b"]},"location":{"lines":[1280,1280],"byte_range":[83546,84244],"five":[698,1,0,0,"5b55fce231f3"]},"original_value_segment":{"lines":[1280,1280],"byte_range":[83555,84243],"five":[688,0,0,0,"9d593a9da5dd"]},"expected_type":"u8","unit":"bus_number","returned":1,"result_events":1,"first_cause":null,"final":"VALUE"}
  "A.C06.E06": {"key":"/case_cells/C06/E06","definition":"/edges/E06","definition_value":{"lines":[1202,1202],"byte_range":[27914,28324],"five":[410,0,0,0,"938a2f00e3f9"]},"location":{"lines":[1281,1281],"byte_range":[84244,84942],"five":[698,1,0,0,"965c37d52e61"]},"original_value_segment":{"lines":[1281,1281],"byte_range":[84253,84941],"five":[688,0,0,0,"2c6d0a72fbc4"]},"expected_type":"u8","unit":"bus_number","returned":8,"result_events":1,"first_cause":null,"final":"VALUE"}
  "A.C06.E07": {"key":"/case_cells/C06/E07","definition":"/edges/E07","definition_value":{"lines":[1203,1203],"byte_range":[28334,28745],"five":[411,0,0,0,"c764730fe64a"]},"location":{"lines":[1282,1282],"byte_range":[84942,85640],"five":[698,1,0,0,"e32d9b1cf810"]},"original_value_segment":{"lines":[1282,1282],"byte_range":[84951,85639],"five":[688,0,0,0,"b69b5c22c3b3"]},"expected_type":"u8","unit":"bus_number","returned":4,"result_events":1,"first_cause":null,"final":"VALUE"}
  "A.C06.E08": {"key":"/case_cells/C06/E08","definition":"/edges/E08","definition_value":{"lines":[1204,1204],"byte_range":[28755,29179],"five":[424,0,0,0,"7963fa2c214f"]},"location":{"lines":[1283,1283],"byte_range":[85640,86360],"five":[720,1,0,0,"479e2fac1886"]},"original_value_segment":{"lines":[1283,1283],"byte_range":[85649,86359],"five":[710,0,0,0,"8b3c0d3639f5"]},"expected_type":"u8","unit":"unscaled_latency_byte","returned":0,"result_events":1,"first_cause":null,"final":"VALUE"}
  "A.C06.E09": {"key":"/case_cells/C06/E09","definition":"/edges/E09","definition_value":{"lines":[1205,1205],"byte_range":[29189,29588],"five":[399,0,0,0,"1b89380a6a19"]},"location":{"lines":[1284,1284],"byte_range":[86360,87025],"five":[665,1,0,0,"ad0343a6489c"]},"original_value_segment":{"lines":[1284,1284],"byte_range":[86369,87024],"five":[655,0,0,0,"2c67c3ab33a4"]},"expected_type":"bool","unit":"equality","returned":true,"result_events":1,"first_cause":null,"final":"VALUE"}
  "A.C06.E10": {"key":"/case_cells/C06/E10","definition":"/edges/E10","definition_value":{"lines":[1206,1206],"byte_range":[29598,30070],"five":[472,0,0,0,"051187f34c29"]},"location":{"lines":[1285,1285],"byte_range":[87025,87774],"five":[749,1,0,0,"b8ef6a85e137"]},"original_value_segment":{"lines":[1285,1285],"byte_range":[87034,87773],"five":[739,0,0,0,"c559c612a00f"]},"expected_type":["u8","u8","int"],"unit":["bus_number","bus_number","bus_count"],"returned":[8,4,0],"result_events":1,"first_cause":null,"final":"VALUE"}
  "A.C06.E11": {"key":"/case_cells/C06/E11","definition":"/edges/E11","definition_value":{"lines":[1207,1207],"byte_range":[30080,30503],"five":[423,0,0,0,"b0a90f3f4925"]},"location":{"lines":[1286,1286],"byte_range":[87774,88791],"five":[1017,1,0,0,"7578328515a1"]},"original_value_segment":{"lines":[1286,1286],"byte_range":[87783,88790],"five":[1007,0,0,0,"74f58d09d7d6"]},"expected_type":"bool","unit":"membership","returned":false,"result_events":1,"first_cause":null,"final":"VALUE"}
  "A.C06.E12": {"key":"/case_cells/C06/E12","definition":"/edges/E12","definition_value":{"lines":[1208,1208],"byte_range":[30513,31826],"five":[1313,0,0,0,"4f0373a20dcf"]},"location":{"lines":[1287,1287],"byte_range":[88791,91007],"five":[2216,1,0,0,"981844f47e08"]},"original_value_segment":{"lines":[1287,1287],"byte_range":[88800,91006],"five":[2206,0,0,0,"bd70a4a32438"]},"expected_type":["layout_id","u8","u8","u8","u8","bool","int","bool"],"unit":["layout","bus_number","bus_number","bus_number","unscaled_latency_byte","equality","bus_count","membership"],"returned":["BRIDGE",1,8,4,0,true,0,false],"result_events":1,"first_cause":null,"final":"VALUE"}
  "A.C15.E01": {"key":"/case_cells/C15/E01","definition":"/edges/E01","definition_value":{"lines":[1197,1197],"byte_range":[25852,26139],"five":[287,0,0,0,"529ede120c56"]},"location":{"lines":[1393,1393],"byte_range":[171427,171860],"five":[433,1,0,0,"c1370d38ad8c"]},"original_value_segment":{"lines":[1393,1393],"byte_range":[171436,171859],"five":[423,0,0,0,"8edbcf897875"]},"expected_type":"view_id","unit":"identity","returned":"V0","result_events":1,"first_cause":null,"final":"VALUE"}
  "A.C15.E02": {"key":"/case_cells/C15/E02","definition":"/edges/E02","definition_value":{"lines":[1198,1198],"byte_range":[26149,26570],"five":[421,0,0,0,"fef30bb8c0b1"]},"location":{"lines":[1394,1394],"byte_range":[171860,172421],"five":[561,1,0,0,"441ca59aebe8"]},"original_value_segment":{"lines":[1394,1394],"byte_range":[171869,172420],"five":[551,0,0,0,"4342866c887e"]},"expected_type":"u8","unit":"configuration_byte","returned":0,"result_events":1,"first_cause":null,"final":"VALUE"}
  "A.C15.E03": {"key":"/case_cells/C15/E03","definition":"/edges/E03","definition_value":{"lines":[1199,1199],"byte_range":[26580,27039],"five":[459,0,0,0,"e779bfd684ce"]},"location":{"lines":[1395,1395],"byte_range":[172421,173249],"five":[828,1,0,0,"306f77016118"]},"original_value_segment":{"lines":[1395,1395],"byte_range":[172430,173248],"five":[818,0,0,0,"4dc1fff2ca3f"]},"expected_type":["u8","unsigned_int_bitfield_1"],"unit":["header_type_code","boolean_bit"],"returned":[0,0],"result_events":1,"first_cause":null,"final":"VALUE"}
  "A.C15.E04": {"key":"/case_cells/C15/E04","definition":"/edges/E04","definition_value":{"lines":[1200,1200],"byte_range":[27049,27486],"five":[437,0,0,0,"3ff062dc6a89"]},"location":{"lines":[1396,1396],"byte_range":[173249,173818],"five":[569,1,0,0,"82e56e4aa823"]},"original_value_segment":{"lines":[1396,1396],"byte_range":[173258,173817],"five":[559,0,0,0,"0e58796ce7d1"]},"expected_type":"layout_id","unit":"layout","returned":"BAR2","result_events":1,"first_cause":null,"final":"VALUE"}
  "A.C15.E05": {"key":"/case_cells/C15/E05","definition":"/edges/E05","definition_value":{"lines":[1201,1201],"byte_range":[27496,27904],"five":[408,0,0,0,"a46e3aef939b"]},"location":{"lines":[1397,1397],"byte_range":[173818,174579],"five":[761,1,0,0,"5880bb68ae02"]},"original_value_segment":{"lines":[1397,1397],"byte_range":[173827,174578],"five":[751,0,0,0,"3efed692fe00"]},"expected_type":"u8","unit":"bus_number","returned":null,"result_events":0,"first_cause":{"reason":"LAYOUT_GUARD","origin_edge":"E05","field":"bridge_layout","source_key":"/case_cells/C15/E05/calculation/bridge_layout"},"final":"LAYOUT_GUARD"}
  "A.C15.E06": {"key":"/case_cells/C15/E06","definition":"/edges/E06","definition_value":{"lines":[1202,1202],"byte_range":[27914,28324],"five":[410,0,0,0,"938a2f00e3f9"]},"location":{"lines":[1398,1398],"byte_range":[174579,175340],"five":[761,1,0,0,"8aeb260f7fb0"]},"original_value_segment":{"lines":[1398,1398],"byte_range":[174588,175339],"five":[751,0,0,0,"92f68015250d"]},"expected_type":"u8","unit":"bus_number","returned":null,"result_events":0,"first_cause":{"reason":"LAYOUT_GUARD","origin_edge":"E06","field":"bridge_layout","source_key":"/case_cells/C15/E06/calculation/bridge_layout"},"final":"LAYOUT_GUARD"}
  "A.C15.E07": {"key":"/case_cells/C15/E07","definition":"/edges/E07","definition_value":{"lines":[1203,1203],"byte_range":[28334,28745],"five":[411,0,0,0,"c764730fe64a"]},"location":{"lines":[1399,1399],"byte_range":[175340,176101],"five":[761,1,0,0,"f386f18a0f9c"]},"original_value_segment":{"lines":[1399,1399],"byte_range":[175349,176100],"five":[751,0,0,0,"c1d45817415b"]},"expected_type":"u8","unit":"bus_number","returned":null,"result_events":0,"first_cause":{"reason":"LAYOUT_GUARD","origin_edge":"E07","field":"bridge_layout","source_key":"/case_cells/C15/E07/calculation/bridge_layout"},"final":"LAYOUT_GUARD"}
  "A.C15.E08": {"key":"/case_cells/C15/E08","definition":"/edges/E08","definition_value":{"lines":[1204,1204],"byte_range":[28755,29179],"five":[424,0,0,0,"7963fa2c214f"]},"location":{"lines":[1400,1400],"byte_range":[176101,176873],"five":[772,1,0,0,"d7f73e02f305"]},"original_value_segment":{"lines":[1400,1400],"byte_range":[176110,176872],"five":[762,0,0,0,"34006a74f0f9"]},"expected_type":"u8","unit":"unscaled_latency_byte","returned":null,"result_events":0,"first_cause":{"reason":"LAYOUT_GUARD","origin_edge":"E08","field":"bridge_layout","source_key":"/case_cells/C15/E08/calculation/bridge_layout"},"final":"LAYOUT_GUARD"}
  "A.C15.E09": {"key":"/case_cells/C15/E09","definition":"/edges/E09","definition_value":{"lines":[1205,1205],"byte_range":[29189,29588],"five":[399,0,0,0,"1b89380a6a19"]},"location":{"lines":[1401,1401],"byte_range":[176873,177648],"five":[775,1,0,0,"80168031c59e"]},"original_value_segment":{"lines":[1401,1401],"byte_range":[176882,177647],"five":[765,0,0,0,"de78771af7af"]},"expected_type":"bool","unit":"equality","returned":null,"result_events":0,"first_cause":{"reason":"LAYOUT_GUARD","origin_edge":"E05","field":"bridge_layout","source_key":"/case_cells/C15/E05/calculation/bridge_layout","via":"E05"},"final":"LAYOUT_GUARD"}
  "A.C15.E10": {"key":"/case_cells/C15/E10","definition":"/edges/E10","definition_value":{"lines":[1206,1206],"byte_range":[29598,30070],"five":[472,0,0,0,"051187f34c29"]},"location":{"lines":[1402,1402],"byte_range":[177648,178464],"five":[816,1,0,0,"999821c3663c"]},"original_value_segment":{"lines":[1402,1402],"byte_range":[177657,178463],"five":[806,0,0,0,"0947f98a98ae"]},"expected_type":["u8","u8","int"],"unit":["bus_number","bus_number","bus_count"],"returned":null,"result_events":0,"first_cause":{"reason":"LAYOUT_GUARD","origin_edge":"E06","field":"bridge_layout","source_key":"/case_cells/C15/E06/calculation/bridge_layout","via":"E06"},"final":"LAYOUT_GUARD"}
  "A.C15.E11": {"key":"/case_cells/C15/E11","definition":"/edges/E11","definition_value":{"lines":[1207,1207],"byte_range":[30080,30503],"five":[423,0,0,0,"b0a90f3f4925"]},"location":{"lines":[1403,1403],"byte_range":[178464,179571],"five":[1107,1,0,0,"5143be8ef00d"]},"original_value_segment":{"lines":[1403,1403],"byte_range":[178473,179570],"five":[1097,0,0,0,"0856ea9c8373"]},"expected_type":"bool","unit":"membership","returned":null,"result_events":0,"first_cause":{"reason":"LAYOUT_GUARD","origin_edge":"E06","field":"bridge_layout","source_key":"/case_cells/C15/E06/calculation/bridge_layout","via":"E10"},"final":"LAYOUT_GUARD"}
  "A.C15.E12": {"key":"/case_cells/C15/E12","definition":"/edges/E12","definition_value":{"lines":[1208,1208],"byte_range":[30513,31826],"five":[1313,0,0,0,"4f0373a20dcf"]},"location":{"lines":[1404,1404],"byte_range":[179571,181682],"five":[2111,1,0,0,"fc0a863ae6d4"]},"original_value_segment":{"lines":[1404,1404],"byte_range":[179580,181681],"five":[2101,0,0,0,"1e8e064fa845"]},"expected_type":["layout_id","uint32_model"],"unit":["layout","raw_little_endian_word"],"returned":null,"result_events":0,"first_cause":{"reason":"RAW_NOT_GIVEN","origin_edge":"E12","field":"0x19","source_key":"/inputs/C15/views/V0/0x19"},"final":"RAW_NOT_GIVEN"}
  "A.C18.E01": {"key":"/case_cells/C18/E01","definition":"/edges/E01","definition_value":{"lines":[1197,1197],"byte_range":[25852,26139],"five":[287,0,0,0,"529ede120c56"]},"location":{"lines":[1432,1432],"byte_range":[201332,201765],"five":[433,1,0,0,"0bf22d585030"]},"original_value_segment":{"lines":[1432,1432],"byte_range":[201341,201764],"five":[423,0,0,0,"6062a15c9872"]},"expected_type":"view_id","unit":"identity","returned":"V1","result_events":1,"first_cause":null,"final":"VALUE"}
  "A.C18.E02": {"key":"/case_cells/C18/E02","definition":"/edges/E02","definition_value":{"lines":[1198,1198],"byte_range":[26149,26570],"five":[421,0,0,0,"fef30bb8c0b1"]},"location":{"lines":[1433,1433],"byte_range":[201765,202326],"five":[561,1,0,0,"104ac4d9a82c"]},"original_value_segment":{"lines":[1433,1433],"byte_range":[201774,202325],"five":[551,0,0,0,"1b865f8bea5b"]},"expected_type":"u8","unit":"configuration_byte","returned":2,"result_events":1,"first_cause":null,"final":"VALUE"}
  "A.C18.E03": {"key":"/case_cells/C18/E03","definition":"/edges/E03","definition_value":{"lines":[1199,1199],"byte_range":[26580,27039],"five":[459,0,0,0,"e779bfd684ce"]},"location":{"lines":[1434,1434],"byte_range":[202326,203154],"five":[828,1,0,0,"402f19519ea6"]},"original_value_segment":{"lines":[1434,1434],"byte_range":[202335,203153],"five":[818,0,0,0,"7ed72d8482af"]},"expected_type":["u8","unsigned_int_bitfield_1"],"unit":["header_type_code","boolean_bit"],"returned":[2,0],"result_events":1,"first_cause":null,"final":"VALUE"}
  "A.C18.E04": {"key":"/case_cells/C18/E04","definition":"/edges/E04","definition_value":{"lines":[1200,1200],"byte_range":[27049,27486],"five":[437,0,0,0,"3ff062dc6a89"]},"location":{"lines":[1435,1435],"byte_range":[203154,203732],"five":[578,1,0,0,"ddeea4dea64d"]},"original_value_segment":{"lines":[1435,1435],"byte_range":[203163,203731],"five":[568,0,0,0,"d861652b9269"]},"expected_type":"layout_id","unit":"layout","returned":"CARDBUS","result_events":1,"first_cause":null,"final":"VALUE"}
  "A.C18.E05": {"key":"/case_cells/C18/E05","definition":"/edges/E05","definition_value":{"lines":[1201,1201],"byte_range":[27496,27904],"five":[408,0,0,0,"a46e3aef939b"]},"location":{"lines":[1436,1436],"byte_range":[203732,204431],"five":[699,1,0,0,"855ffa537a06"]},"original_value_segment":{"lines":[1436,1436],"byte_range":[203741,204430],"five":[689,0,0,0,"68db1b75acd6"]},"expected_type":"u8","unit":"bus_number","returned":5,"result_events":1,"first_cause":null,"final":"VALUE"}
  "A.C18.E06": {"key":"/case_cells/C18/E06","definition":"/edges/E06","definition_value":{"lines":[1202,1202],"byte_range":[27914,28324],"five":[410,0,0,0,"938a2f00e3f9"]},"location":{"lines":[1437,1437],"byte_range":[204431,205130],"five":[699,1,0,0,"baea71e78c6a"]},"original_value_segment":{"lines":[1437,1437],"byte_range":[204440,205129],"five":[689,0,0,0,"f440da951bc2"]},"expected_type":"u8","unit":"bus_number","returned":6,"result_events":1,"first_cause":null,"final":"VALUE"}
  "A.C18.E07": {"key":"/case_cells/C18/E07","definition":"/edges/E07","definition_value":{"lines":[1203,1203],"byte_range":[28334,28745],"five":[411,0,0,0,"c764730fe64a"]},"location":{"lines":[1438,1438],"byte_range":[205130,205829],"five":[699,1,0,0,"37c3df169340"]},"original_value_segment":{"lines":[1438,1438],"byte_range":[205139,205828],"five":[689,0,0,0,"2e5693ff5be1"]},"expected_type":"u8","unit":"bus_number","returned":7,"result_events":1,"first_cause":null,"final":"VALUE"}
  "A.C18.E08": {"key":"/case_cells/C18/E08","definition":"/edges/E08","definition_value":{"lines":[1204,1204],"byte_range":[28755,29179],"five":[424,0,0,0,"7963fa2c214f"]},"location":{"lines":[1439,1439],"byte_range":[205829,206553],"five":[724,1,0,0,"159c6c8669ff"]},"original_value_segment":{"lines":[1439,1439],"byte_range":[205838,206552],"five":[714,0,0,0,"98eb0782f0e5"]},"expected_type":"u8","unit":"unscaled_latency_byte","returned":32,"result_events":1,"first_cause":null,"final":"VALUE"}
  "A.C18.E09": {"key":"/case_cells/C18/E09","definition":"/edges/E09","definition_value":{"lines":[1205,1205],"byte_range":[29189,29588],"five":[399,0,0,0,"1b89380a6a19"]},"location":{"lines":[1440,1440],"byte_range":[206553,207218],"five":[665,1,0,0,"030353bf691b"]},"original_value_segment":{"lines":[1440,1440],"byte_range":[206562,207217],"five":[655,0,0,0,"cfaf66f98159"]},"expected_type":"bool","unit":"equality","returned":true,"result_events":1,"first_cause":null,"final":"VALUE"}
  "A.C18.E10": {"key":"/case_cells/C18/E10","definition":"/edges/E10","definition_value":{"lines":[1206,1206],"byte_range":[29598,30070],"five":[472,0,0,0,"051187f34c29"]},"location":{"lines":[1441,1441],"byte_range":[207218,207967],"five":[749,1,0,0,"fc6401293d5b"]},"original_value_segment":{"lines":[1441,1441],"byte_range":[207227,207966],"five":[739,0,0,0,"5c75851c0af5"]},"expected_type":["u8","u8","int"],"unit":["bus_number","bus_number","bus_count"],"returned":[6,7,2],"result_events":1,"first_cause":null,"final":"VALUE"}
  "A.C18.E11": {"key":"/case_cells/C18/E11","definition":"/edges/E11","definition_value":{"lines":[1207,1207],"byte_range":[30080,30503],"five":[423,0,0,0,"b0a90f3f4925"]},"location":{"lines":[1442,1442],"byte_range":[207967,209020],"five":[1053,1,0,0,"82eb1895cc91"]},"original_value_segment":{"lines":[1442,1442],"byte_range":[207976,209019],"five":[1043,0,0,0,"af4bb50fc2e5"]},"expected_type":"bool","unit":"membership","returned":null,"result_events":0,"first_cause":{"reason":"RAW_NOT_GIVEN","origin_edge":"E11","field":"Q","source_key":"/inputs/C18/views/V1/Q"},"final":"RAW_NOT_GIVEN"}
  "A.C18.E12": {"key":"/case_cells/C18/E12","definition":"/edges/E12","definition_value":{"lines":[1208,1208],"byte_range":[30513,31826],"five":[1313,0,0,0,"4f0373a20dcf"]},"location":{"lines":[1443,1443],"byte_range":[209020,211096],"five":[2076,1,0,0,"23754573c216"]},"original_value_segment":{"lines":[1443,1443],"byte_range":[209029,211095],"five":[2066,0,0,0,"6c8482bc09a3"]},"expected_type":["layout_id","u8","u8","u8","u8","bool","int","bool"],"unit":["layout","bus_number","bus_number","bus_number","unscaled_latency_byte","equality","bus_count","membership"],"returned":null,"result_events":0,"first_cause":{"reason":"RAW_NOT_GIVEN","origin_edge":"E11","field":"Q","source_key":"/inputs/C18/views/V1/Q","via":"E11"},"final":"RAW_NOT_GIVEN"}
  "B.C02.E01": {"key":"edge[E01].case_C02","definition":"edge[E01].definition","definition_value":{"lines":[1214,1214],"byte_range":[28055,28388],"five":[333,0,0,0,"716cdc149727"]},"location":{"lines":[1216,1216],"byte_range":[28919,29448],"five":[529,1,0,0,"147736117431"]},"original_value_segment":{"lines":[1216,1216],"byte_range":[28932,29446],"five":[514,0,0,0,"e9589485f8d8"]},"expected_type":"view_id","unit":"identity","returned":"V0","result_events":1,"first_cause":null,"final":"VALUE"}
  "B.C02.E02": {"key":"edge[E02].case_C02","definition":"edge[E02].definition","definition_value":{"lines":[1233,1233],"byte_range":[37956,38444],"five":[488,0,0,0,"4ed5acfdc1d7"]},"location":{"lines":[1235,1235],"byte_range":[39124,39808],"five":[684,1,0,0,"b77482bb5efb"]},"original_value_segment":{"lines":[1235,1235],"byte_range":[39137,39806],"five":[669,0,0,0,"7fe39218ecc5"]},"expected_type":"u8","unit":"configuration_byte","returned":129,"result_events":1,"first_cause":null,"final":"VALUE"}
  "B.C02.E03": {"key":"edge[E03].case_C02","definition":"edge[E03].definition","definition_value":{"lines":[1252,1252],"byte_range":[50793,51321],"five":[528,0,0,0,"ff1db76fd392"]},"location":{"lines":[1254,1254],"byte_range":[52290,53259],"five":[969,1,0,0,"fece6915558c"]},"original_value_segment":{"lines":[1254,1254],"byte_range":[52303,53257],"five":[954,0,0,0,"f8f9d4d9239f"]},"expected_type":["u8","unsigned_int_bitfield_1"],"unit":["header_type_code","boolean_bit"],"returned":[1,1],"result_events":1,"first_cause":null,"final":"VALUE"}
  "B.C02.E04": {"key":"edge[E04].case_C02","definition":"edge[E04].definition","definition_value":{"lines":[1271,1271],"byte_range":[68828,69332],"five":[504,0,0,0,"9a5b4f28c9e6"]},"location":{"lines":[1273,1273],"byte_range":[70021,70708],"five":[687,1,0,0,"2eecf68b23b9"]},"original_value_segment":{"lines":[1273,1273],"byte_range":[70034,70706],"five":[672,0,0,0,"3aaa686e8f30"]},"expected_type":"layout_id","unit":"layout","returned":"BRIDGE","result_events":1,"first_cause":null,"final":"VALUE"}
  "B.C02.E05": {"key":"edge[E05].case_C02","definition":"edge[E05].definition","definition_value":{"lines":[1290,1290],"byte_range":[81790,82259],"five":[469,0,0,0,"81e1b4fdfe6a"]},"location":{"lines":[1292,1292],"byte_range":[83097,83933],"five":[836,1,0,0,"b2409b398ae8"]},"original_value_segment":{"lines":[1292,1292],"byte_range":[83110,83931],"five":[821,0,0,0,"9c9f117f2765"]},"expected_type":"u8","unit":"bus_number","returned":2,"result_events":1,"first_cause":null,"final":"VALUE"}
  "B.C02.E06": {"key":"edge[E06].case_C02","definition":"edge[E06].definition","definition_value":{"lines":[1309,1309],"byte_range":[97723,98194],"five":[471,0,0,0,"c3c954d556b8"]},"location":{"lines":[1311,1311],"byte_range":[99032,99868],"five":[836,1,0,0,"ff3887ce9acf"]},"original_value_segment":{"lines":[1311,1311],"byte_range":[99045,99866],"five":[821,0,0,0,"1f241f1e16d8"]},"expected_type":"u8","unit":"bus_number","returned":3,"result_events":1,"first_cause":null,"final":"VALUE"}
  "B.C02.E07": {"key":"edge[E07].case_C02","definition":"edge[E07].definition","definition_value":{"lines":[1328,1328],"byte_range":[113663,114135],"five":[472,0,0,0,"94151a27c101"]},"location":{"lines":[1330,1330],"byte_range":[114973,115809],"five":[836,1,0,0,"ba4976783e7b"]},"original_value_segment":{"lines":[1330,1330],"byte_range":[114986,115807],"five":[821,0,0,0,"df9ce3bd5c0c"]},"expected_type":"u8","unit":"bus_number","returned":7,"result_events":1,"first_cause":null,"final":"VALUE"}
  "B.C02.E08": {"key":"edge[E08].case_C02","definition":"edge[E08].definition","definition_value":{"lines":[1347,1347],"byte_range":[129541,130026],"five":[485,0,0,0,"34a8b4580bbd"]},"location":{"lines":[1349,1349],"byte_range":[130889,131753],"five":[864,1,0,0,"69445c7b0ea8"]},"original_value_segment":{"lines":[1349,1349],"byte_range":[130902,131751],"five":[849,0,0,0,"743be009cf9a"]},"expected_type":"u8","unit":"unscaled_latency_byte","returned":128,"result_events":1,"first_cause":null,"final":"VALUE"}
  "B.C02.E09": {"key":"edge[E09].case_C02","definition":"edge[E09].definition","definition_value":{"lines":[1366,1366],"byte_range":[145854,146310],"five":[456,0,0,0,"60017674c5a0"]},"location":{"lines":[1368,1368],"byte_range":[147107,147902],"five":[795,1,0,0,"7a81e2ff50af"]},"original_value_segment":{"lines":[1368,1368],"byte_range":[147120,147900],"five":[780,0,0,0,"067502f3dc8e"]},"expected_type":"bool","unit":"equality","returned":true,"result_events":1,"first_cause":null,"final":"VALUE"}
  "B.C02.E10": {"key":"edge[E10].case_C02","definition":"edge[E10].definition","definition_value":{"lines":[1385,1385],"byte_range":[161380,161920],"five":[540,0,0,0,"80dad50374db"]},"location":{"lines":[1387,1387],"byte_range":[162810,163698],"five":[888,1,0,0,"60c1bcf6458b"]},"original_value_segment":{"lines":[1387,1387],"byte_range":[162823,163696],"five":[873,0,0,0,"7202a96ea4e8"]},"expected_type":["u8","u8","int"],"unit":["bus_number","bus_number","bus_count"],"returned":[3,7,5],"result_events":1,"first_cause":null,"final":"VALUE"}
  "B.C02.E11": {"key":"edge[E11].case_C02","definition":"edge[E11].definition","definition_value":{"lines":[1404,1404],"byte_range":[178311,178791],"five":[480,0,0,0,"58017c06ba2a"]},"location":{"lines":[1406,1406],"byte_range":[179954,181115],"five":[1161,1,0,0,"8a4063219b7b"]},"original_value_segment":{"lines":[1406,1406],"byte_range":[179967,181113],"five":[1146,0,0,0,"35f7e5eb975b"]},"expected_type":"bool","unit":"membership","returned":true,"result_events":1,"first_cause":null,"final":"VALUE"}
  "B.C02.E12": {"key":"edge[E12].case_C02","definition":"edge[E12].definition","definition_value":{"lines":[1423,1423],"byte_range":[200529,202037],"five":[1508,0,0,0,"5d8a3df8f732"]},"location":{"lines":[1425,1425],"byte_range":[204669,207302],"five":[2633,1,0,0,"41dac24c8e04"]},"original_value_segment":{"lines":[1425,1425],"byte_range":[204682,207300],"five":[2618,0,0,0,"17a0f10887f0"]},"expected_type":["layout_id","u8","u8","u8","u8","bool","int","bool"],"unit":["layout","bus_number","bus_number","bus_number","unscaled_latency_byte","equality","bus_count","membership"],"returned":["BRIDGE",2,3,7,128,true,5,true],"result_events":1,"first_cause":null,"final":"VALUE"}
  "B.C06.E01": {"key":"edge[E01].case_C06","definition":"edge[E01].definition","definition_value":{"lines":[1214,1214],"byte_range":[28055,28388],"five":[333,0,0,0,"716cdc149727"]},"location":{"lines":[1220,1220],"byte_range":[31035,31564],"five":[529,1,0,0,"38963b8b9152"]},"original_value_segment":{"lines":[1220,1220],"byte_range":[31048,31562],"five":[514,0,0,0,"0219d4b01b93"]},"expected_type":"view_id","unit":"identity","returned":"V0","result_events":1,"first_cause":null,"final":"VALUE"}
  "B.C06.E02": {"key":"edge[E02].case_C06","definition":"edge[E02].definition","definition_value":{"lines":[1233,1233],"byte_range":[37956,38444],"five":[488,0,0,0,"4ed5acfdc1d7"]},"location":{"lines":[1239,1239],"byte_range":[41848,42526],"five":[678,1,0,0,"0d778cd04bfa"]},"original_value_segment":{"lines":[1239,1239],"byte_range":[41861,42524],"five":[663,0,0,0,"ffd9ff0da890"]},"expected_type":"u8","unit":"configuration_byte","returned":1,"result_events":1,"first_cause":null,"final":"VALUE"}
  "B.C06.E03": {"key":"edge[E03].case_C06","definition":"edge[E03].definition","definition_value":{"lines":[1252,1252],"byte_range":[50793,51321],"five":[528,0,0,0,"ff1db76fd392"]},"location":{"lines":[1258,1258],"byte_range":[56162,57129],"five":[967,1,0,0,"5eea20037d82"]},"original_value_segment":{"lines":[1258,1258],"byte_range":[56175,57127],"five":[952,0,0,0,"d408a23104fc"]},"expected_type":["u8","unsigned_int_bitfield_1"],"unit":["header_type_code","boolean_bit"],"returned":[1,0],"result_events":1,"first_cause":null,"final":"VALUE"}
  "B.C06.E04": {"key":"edge[E04].case_C06","definition":"edge[E04].definition","definition_value":{"lines":[1271,1271],"byte_range":[68828,69332],"five":[504,0,0,0,"9a5b4f28c9e6"]},"location":{"lines":[1277,1277],"byte_range":[72775,73462],"five":[687,1,0,0,"aae7b1374f5e"]},"original_value_segment":{"lines":[1277,1277],"byte_range":[72788,73460],"five":[672,0,0,0,"897a96998bfc"]},"expected_type":"layout_id","unit":"layout","returned":"BRIDGE","result_events":1,"first_cause":null,"final":"VALUE"}
  "B.C06.E05": {"key":"edge[E05].case_C06","definition":"edge[E05].definition","definition_value":{"lines":[1290,1290],"byte_range":[81790,82259],"five":[469,0,0,0,"81e1b4fdfe6a"]},"location":{"lines":[1296,1296],"byte_range":[86443,87279],"five":[836,1,0,0,"74c6401d6fb3"]},"original_value_segment":{"lines":[1296,1296],"byte_range":[86456,87277],"five":[821,0,0,0,"b30f173ba57f"]},"expected_type":"u8","unit":"bus_number","returned":1,"result_events":1,"first_cause":null,"final":"VALUE"}
  "B.C06.E06": {"key":"edge[E06].case_C06","definition":"edge[E06].definition","definition_value":{"lines":[1309,1309],"byte_range":[97723,98194],"five":[471,0,0,0,"c3c954d556b8"]},"location":{"lines":[1315,1315],"byte_range":[102381,103217],"five":[836,1,0,0,"f0384cf5c019"]},"original_value_segment":{"lines":[1315,1315],"byte_range":[102394,103215],"five":[821,0,0,0,"c53200767691"]},"expected_type":"u8","unit":"bus_number","returned":8,"result_events":1,"first_cause":null,"final":"VALUE"}
  "B.C06.E07": {"key":"edge[E07].case_C06","definition":"edge[E07].definition","definition_value":{"lines":[1328,1328],"byte_range":[113663,114135],"five":[472,0,0,0,"94151a27c101"]},"location":{"lines":[1334,1334],"byte_range":[118322,119158],"five":[836,1,0,0,"17aadd154779"]},"original_value_segment":{"lines":[1334,1334],"byte_range":[118335,119156],"five":[821,0,0,0,"f0911f001b78"]},"expected_type":"u8","unit":"bus_number","returned":4,"result_events":1,"first_cause":null,"final":"VALUE"}
  "B.C06.E08": {"key":"edge[E08].case_C06","definition":"edge[E08].definition","definition_value":{"lines":[1347,1347],"byte_range":[129541,130026],"five":[485,0,0,0,"34a8b4580bbd"]},"location":{"lines":[1353,1353],"byte_range":[134335,135193],"five":[858,1,0,0,"9ab35426a684"]},"original_value_segment":{"lines":[1353,1353],"byte_range":[134348,135191],"five":[843,0,0,0,"8876d3443f40"]},"expected_type":"u8","unit":"unscaled_latency_byte","returned":0,"result_events":1,"first_cause":null,"final":"VALUE"}
  "B.C06.E09": {"key":"edge[E09].case_C06","definition":"edge[E09].definition","definition_value":{"lines":[1366,1366],"byte_range":[145854,146310],"five":[456,0,0,0,"60017674c5a0"]},"location":{"lines":[1372,1372],"byte_range":[150290,151085],"five":[795,1,0,0,"51aa59ece329"]},"original_value_segment":{"lines":[1372,1372],"byte_range":[150303,151083],"five":[780,0,0,0,"457317dde7d3"]},"expected_type":"bool","unit":"equality","returned":true,"result_events":1,"first_cause":null,"final":"VALUE"}
  "B.C06.E10": {"key":"edge[E10].case_C06","definition":"edge[E10].definition","definition_value":{"lines":[1385,1385],"byte_range":[161380,161920],"five":[540,0,0,0,"80dad50374db"]},"location":{"lines":[1391,1391],"byte_range":[166368,167256],"five":[888,1,0,0,"89d9e572261e"]},"original_value_segment":{"lines":[1391,1391],"byte_range":[166381,167254],"five":[873,0,0,0,"37dd8b8c7f8b"]},"expected_type":["u8","u8","int"],"unit":["bus_number","bus_number","bus_count"],"returned":[8,4,0],"result_events":1,"first_cause":null,"final":"VALUE"}
  "B.C06.E11": {"key":"edge[E11].case_C06","definition":"edge[E11].definition","definition_value":{"lines":[1404,1404],"byte_range":[178311,178791],"five":[480,0,0,0,"58017c06ba2a"]},"location":{"lines":[1410,1410],"byte_range":[184613,185798],"five":[1185,1,0,0,"6108573da789"]},"original_value_segment":{"lines":[1410,1410],"byte_range":[184626,185796],"five":[1170,0,0,0,"69afc1840cee"]},"expected_type":"bool","unit":"membership","returned":false,"result_events":1,"first_cause":null,"final":"VALUE"}
  "B.C06.E12": {"key":"edge[E12].case_C06","definition":"edge[E12].definition","definition_value":{"lines":[1423,1423],"byte_range":[200529,202037],"five":[1508,0,0,0,"5d8a3df8f732"]},"location":{"lines":[1429,1429],"byte_range":[215212,217842],"five":[2630,1,0,0,"e1a3f2888136"]},"original_value_segment":{"lines":[1429,1429],"byte_range":[215225,217840],"five":[2615,0,0,0,"659a9b09e33b"]},"expected_type":["layout_id","u8","u8","u8","u8","bool","int","bool"],"unit":["layout","bus_number","bus_number","bus_number","unscaled_latency_byte","equality","bus_count","membership"],"returned":["BRIDGE",1,8,4,0,true,0,false],"result_events":1,"first_cause":null,"final":"VALUE"}
  "B.C15.E01": {"key":"edge[E01].case_C15","definition":"edge[E01].definition","definition_value":{"lines":[1214,1214],"byte_range":[28055,28388],"five":[333,0,0,0,"716cdc149727"]},"location":{"lines":[1229,1229],"byte_range":[35796,36325],"five":[529,1,0,0,"a4dcf506d5a6"]},"original_value_segment":{"lines":[1229,1229],"byte_range":[35809,36323],"five":[514,0,0,0,"56c4a63c7685"]},"expected_type":"view_id","unit":"identity","returned":"V0","result_events":1,"first_cause":null,"final":"VALUE"}
  "B.C15.E02": {"key":"edge[E02].case_C15","definition":"edge[E02].definition","definition_value":{"lines":[1233,1233],"byte_range":[37956,38444],"five":[488,0,0,0,"4ed5acfdc1d7"]},"location":{"lines":[1248,1248],"byte_range":[48022,48700],"five":[678,1,0,0,"620d9837be2f"]},"original_value_segment":{"lines":[1248,1248],"byte_range":[48035,48698],"five":[663,0,0,0,"b3f71d5da6c0"]},"expected_type":"u8","unit":"configuration_byte","returned":0,"result_events":1,"first_cause":null,"final":"VALUE"}
  "B.C15.E03": {"key":"edge[E03].case_C15","definition":"edge[E03].definition","definition_value":{"lines":[1252,1252],"byte_range":[50793,51321],"five":[528,0,0,0,"ff1db76fd392"]},"location":{"lines":[1267,1267],"byte_range":[64909,65876],"five":[967,1,0,0,"104d7e98da85"]},"original_value_segment":{"lines":[1267,1267],"byte_range":[64922,65874],"five":[952,0,0,0,"6dc762c6d0f6"]},"expected_type":["u8","unsigned_int_bitfield_1"],"unit":["header_type_code","boolean_bit"],"returned":[0,0],"result_events":1,"first_cause":null,"final":"VALUE"}
  "B.C15.E04": {"key":"edge[E04].case_C15","definition":"edge[E04].definition","definition_value":{"lines":[1271,1271],"byte_range":[68828,69332],"five":[504,0,0,0,"9a5b4f28c9e6"]},"location":{"lines":[1286,1286],"byte_range":[78999,79680],"five":[681,1,0,0,"266f2622bdaf"]},"original_value_segment":{"lines":[1286,1286],"byte_range":[79012,79678],"five":[666,0,0,0,"739e1adbe67e"]},"expected_type":"layout_id","unit":"layout","returned":"BAR2","result_events":1,"first_cause":null,"final":"VALUE"}
  "B.C15.E05": {"key":"edge[E05].case_C15","definition":"edge[E05].definition","definition_value":{"lines":[1290,1290],"byte_range":[81790,82259],"five":[469,0,0,0,"81e1b4fdfe6a"]},"location":{"lines":[1305,1305],"byte_range":[94274,95168],"five":[894,1,0,0,"903ffbff230c"]},"original_value_segment":{"lines":[1305,1305],"byte_range":[94287,95166],"five":[879,0,0,0,"0fd153b0352c"]},"expected_type":"u8","unit":"bus_number","returned":null,"result_events":0,"first_cause":{"reason":"LAYOUT_GUARD","origin_edge":"E05","field":"bridge_layout","source_key":"edge[E05].case_C15.calculation.bridge_layout"},"final":"LAYOUT_GUARD"}
  "B.C15.E06": {"key":"edge[E06].case_C15","definition":"edge[E06].definition","definition_value":{"lines":[1309,1309],"byte_range":[97723,98194],"five":[471,0,0,0,"c3c954d556b8"]},"location":{"lines":[1324,1324],"byte_range":[110212,111106],"five":[894,1,0,0,"7d8b6663d433"]},"original_value_segment":{"lines":[1324,1324],"byte_range":[110225,111104],"five":[879,0,0,0,"7feedbf8ce6d"]},"expected_type":"u8","unit":"bus_number","returned":null,"result_events":0,"first_cause":{"reason":"LAYOUT_GUARD","origin_edge":"E06","field":"bridge_layout","source_key":"edge[E06].case_C15.calculation.bridge_layout"},"final":"LAYOUT_GUARD"}
  "B.C15.E07": {"key":"edge[E07].case_C15","definition":"edge[E07].definition","definition_value":{"lines":[1328,1328],"byte_range":[113663,114135],"five":[472,0,0,0,"94151a27c101"]},"location":{"lines":[1343,1343],"byte_range":[126091,126985],"five":[894,1,0,0,"b65ca400d1ce"]},"original_value_segment":{"lines":[1343,1343],"byte_range":[126104,126983],"five":[879,0,0,0,"ac6c078987bf"]},"expected_type":"u8","unit":"bus_number","returned":null,"result_events":0,"first_cause":{"reason":"LAYOUT_GUARD","origin_edge":"E07","field":"bridge_layout","source_key":"edge[E07].case_C15.calculation.bridge_layout"},"final":"LAYOUT_GUARD"}
  "B.C15.E08": {"key":"edge[E08].case_C15","definition":"edge[E08].definition","definition_value":{"lines":[1347,1347],"byte_range":[129541,130026],"five":[485,0,0,0,"34a8b4580bbd"]},"location":{"lines":[1362,1362],"byte_range":[142321,143226],"five":[905,1,0,0,"ae015c1b1107"]},"original_value_segment":{"lines":[1362,1362],"byte_range":[142334,143224],"five":[890,0,0,0,"3af84d87c69e"]},"expected_type":"u8","unit":"unscaled_latency_byte","returned":null,"result_events":0,"first_cause":{"reason":"LAYOUT_GUARD","origin_edge":"E08","field":"bridge_layout","source_key":"edge[E08].case_C15.calculation.bridge_layout"},"final":"LAYOUT_GUARD"}
  "B.C15.E09": {"key":"edge[E09].case_C15","definition":"edge[E09].definition","definition_value":{"lines":[1366,1366],"byte_range":[145854,146310],"five":[456,0,0,0,"60017674c5a0"]},"location":{"lines":[1381,1381],"byte_range":[157976,158886],"five":[910,1,0,0,"17064fd331a9"]},"original_value_segment":{"lines":[1381,1381],"byte_range":[157989,158884],"five":[895,0,0,0,"0d7b91632f2c"]},"expected_type":"bool","unit":"equality","returned":null,"result_events":0,"first_cause":{"reason":"LAYOUT_GUARD","origin_edge":"E05","field":"bridge_layout","source_key":"edge[E05].case_C15.calculation.bridge_layout","via":"E05"},"final":"LAYOUT_GUARD"}
  "B.C15.E10": {"key":"edge[E10].case_C15","definition":"edge[E10].definition","definition_value":{"lines":[1385,1385],"byte_range":[161380,161920],"five":[540,0,0,0,"80dad50374db"]},"location":{"lines":[1400,1400],"byte_range":[174648,175600],"five":[952,1,0,0,"bb1d4619dcdf"]},"original_value_segment":{"lines":[1400,1400],"byte_range":[174661,175598],"five":[937,0,0,0,"ab176c412ef1"]},"expected_type":["u8","u8","int"],"unit":["bus_number","bus_number","bus_count"],"returned":null,"result_events":0,"first_cause":{"reason":"LAYOUT_GUARD","origin_edge":"E06","field":"bridge_layout","source_key":"edge[E06].case_C15.calculation.bridge_layout","via":"E06"},"final":"LAYOUT_GUARD"}
  "B.C15.E11": {"key":"edge[E11].case_C15","definition":"edge[E11].definition","definition_value":{"lines":[1404,1404],"byte_range":[178311,178791],"five":[480,0,0,0,"58017c06ba2a"]},"location":{"lines":[1419,1419],"byte_range":[195643,196923],"five":[1280,1,0,0,"43829a8d82fd"]},"original_value_segment":{"lines":[1419,1419],"byte_range":[195656,196921],"five":[1265,0,0,0,"3d12fe36c9ef"]},"expected_type":"bool","unit":"membership","returned":null,"result_events":0,"first_cause":{"reason":"LAYOUT_GUARD","origin_edge":"E06","field":"bridge_layout","source_key":"edge[E06].case_C15.calculation.bridge_layout","via":"E10"},"final":"LAYOUT_GUARD"}
  "B.C15.E12": {"key":"edge[E12].case_C15","definition":"edge[E12].definition","definition_value":{"lines":[1423,1423],"byte_range":[200529,202037],"five":[1508,0,0,0,"5d8a3df8f732"]},"location":{"lines":[1438,1438],"byte_range":[237744,240243],"five":[2499,1,0,0,"79b9c54f641d"]},"original_value_segment":{"lines":[1438,1438],"byte_range":[237757,240241],"five":[2484,0,0,0,"6a6356f08333"]},"expected_type":["layout_id","uint32_model"],"unit":["layout","raw_little_endian_word"],"returned":null,"result_events":0,"first_cause":{"reason":"RAW_NOT_GIVEN","origin_edge":"E12","field":"0x19","source_key":"graph.input_C15.views.V0.0x19"},"final":"RAW_NOT_GIVEN"}
  "B.C18.E01": {"key":"edge[E01].case_C18","definition":"edge[E01].definition","definition_value":{"lines":[1214,1214],"byte_range":[28055,28388],"five":[333,0,0,0,"716cdc149727"]},"location":{"lines":[1232,1232],"byte_range":[37383,37913],"five":[530,1,0,0,"c5abc1f8f68c"]},"original_value_segment":{"lines":[1232,1232],"byte_range":[37396,37910],"five":[514,0,0,0,"6c9700feae96"]},"expected_type":"view_id","unit":"identity","returned":"V1","result_events":1,"first_cause":null,"final":"VALUE"}
  "B.C18.E02": {"key":"edge[E02].case_C18","definition":"edge[E02].definition","definition_value":{"lines":[1233,1233],"byte_range":[37956,38444],"five":[488,0,0,0,"4ed5acfdc1d7"]},"location":{"lines":[1251,1251],"byte_range":[50062,50741],"five":[679,1,0,0,"80b426110854"]},"original_value_segment":{"lines":[1251,1251],"byte_range":[50075,50738],"five":[663,0,0,0,"c9a4154a57da"]},"expected_type":"u8","unit":"configuration_byte","returned":2,"result_events":1,"first_cause":null,"final":"VALUE"}
  "B.C18.E03": {"key":"edge[E03].case_C18","definition":"edge[E03].definition","definition_value":{"lines":[1252,1252],"byte_range":[50793,51321],"five":[528,0,0,0,"ff1db76fd392"]},"location":{"lines":[1270,1270],"byte_range":[67812,68780],"five":[968,1,0,0,"dc0533155684"]},"original_value_segment":{"lines":[1270,1270],"byte_range":[67825,68777],"five":[952,0,0,0,"70d3b38a9752"]},"expected_type":["u8","unsigned_int_bitfield_1"],"unit":["header_type_code","boolean_bit"],"returned":[2,0],"result_events":1,"first_cause":null,"final":"VALUE"}
  "B.C18.E04": {"key":"edge[E04].case_C18","definition":"edge[E04].definition","definition_value":{"lines":[1271,1271],"byte_range":[68828,69332],"five":[504,0,0,0,"9a5b4f28c9e6"]},"location":{"lines":[1289,1289],"byte_range":[81057,81748],"five":[691,1,0,0,"64506b1c888d"]},"original_value_segment":{"lines":[1289,1289],"byte_range":[81070,81745],"five":[675,0,0,0,"2955cb8f5ad2"]},"expected_type":"layout_id","unit":"layout","returned":"CARDBUS","result_events":1,"first_cause":null,"final":"VALUE"}
  "B.C18.E05": {"key":"edge[E05].case_C18","definition":"edge[E05].definition","definition_value":{"lines":[1290,1290],"byte_range":[81790,82259],"five":[469,0,0,0,"81e1b4fdfe6a"]},"location":{"lines":[1308,1308],"byte_range":[96841,97679],"five":[838,1,0,0,"ea37314fd792"]},"original_value_segment":{"lines":[1308,1308],"byte_range":[96854,97676],"five":[822,0,0,0,"dbb829505c5d"]},"expected_type":"u8","unit":"bus_number","returned":5,"result_events":1,"first_cause":null,"final":"VALUE"}
  "B.C18.E06": {"key":"edge[E06].case_C18","definition":"edge[E06].definition","definition_value":{"lines":[1309,1309],"byte_range":[97723,98194],"five":[471,0,0,0,"c3c954d556b8"]},"location":{"lines":[1327,1327],"byte_range":[112779,113617],"five":[838,1,0,0,"0ec0118e9340"]},"original_value_segment":{"lines":[1327,1327],"byte_range":[112792,113614],"five":[822,0,0,0,"09433430cc0d"]},"expected_type":"u8","unit":"bus_number","returned":6,"result_events":1,"first_cause":null,"final":"VALUE"}
  "B.C18.E07": {"key":"edge[E07].case_C18","definition":"edge[E07].definition","definition_value":{"lines":[1328,1328],"byte_range":[113663,114135],"five":[472,0,0,0,"94151a27c101"]},"location":{"lines":[1346,1346],"byte_range":[128661,129499],"five":[838,1,0,0,"7168d0c2de13"]},"original_value_segment":{"lines":[1346,1346],"byte_range":[128674,129496],"five":[822,0,0,0,"3fed699e7df7"]},"expected_type":"u8","unit":"bus_number","returned":7,"result_events":1,"first_cause":null,"final":"VALUE"}
  "B.C18.E08": {"key":"edge[E08].case_C18","definition":"edge[E08].definition","definition_value":{"lines":[1347,1347],"byte_range":[129541,130026],"five":[485,0,0,0,"34a8b4580bbd"]},"location":{"lines":[1365,1365],"byte_range":[144943,145806],"five":[863,1,0,0,"d2bd016d72e2"]},"original_value_segment":{"lines":[1365,1365],"byte_range":[144956,145803],"five":[847,0,0,0,"68cea40e17b0"]},"expected_type":"u8","unit":"unscaled_latency_byte","returned":32,"result_events":1,"first_cause":null,"final":"VALUE"}
  "B.C18.E09": {"key":"edge[E09].case_C18","definition":"edge[E09].definition","definition_value":{"lines":[1366,1366],"byte_range":[145854,146310],"five":[456,0,0,0,"60017674c5a0"]},"location":{"lines":[1384,1384],"byte_range":[160538,161334],"five":[796,1,0,0,"34929890a2b7"]},"original_value_segment":{"lines":[1384,1384],"byte_range":[160551,161331],"five":[780,0,0,0,"bfbac585a59d"]},"expected_type":"bool","unit":"equality","returned":true,"result_events":1,"first_cause":null,"final":"VALUE"}
  "B.C18.E10": {"key":"edge[E10].case_C18","definition":"edge[E10].definition","definition_value":{"lines":[1385,1385],"byte_range":[161380,161920],"five":[540,0,0,0,"80dad50374db"]},"location":{"lines":[1403,1403],"byte_range":[177379,178268],"five":[889,1,0,0,"d2be81d19866"]},"original_value_segment":{"lines":[1403,1403],"byte_range":[177392,178265],"five":[873,0,0,0,"a102bcf98a42"]},"expected_type":["u8","u8","int"],"unit":["bus_number","bus_number","bus_count"],"returned":[6,7,2],"result_events":1,"first_cause":null,"final":"VALUE"}
  "B.C18.E11": {"key":"edge[E11].case_C18","definition":"edge[E11].definition","definition_value":{"lines":[1404,1404],"byte_range":[178311,178791],"five":[480,0,0,0,"58017c06ba2a"]},"location":{"lines":[1422,1422],"byte_range":[199255,200483],"five":[1228,1,0,0,"1f12103250f9"]},"original_value_segment":{"lines":[1422,1422],"byte_range":[199268,200480],"five":[1212,0,0,0,"d9cfd830a8b1"]},"expected_type":"bool","unit":"membership","returned":null,"result_events":0,"first_cause":{"reason":"RAW_NOT_GIVEN","origin_edge":"E11","field":"Q","source_key":"graph.input_C18.views.V1.Q"},"final":"RAW_NOT_GIVEN"}
  "B.C18.E12": {"key":"edge[E12].case_C18","definition":"edge[E12].definition","definition_value":{"lines":[1423,1423],"byte_range":[200529,202037],"five":[1508,0,0,0,"5d8a3df8f732"]},"location":{"lines":[1441,1441],"byte_range":[245355,247824],"five":[2469,1,0,0,"223fe9f47d15"]},"original_value_segment":{"lines":[1441,1441],"byte_range":[245368,247821],"five":[2453,0,0,0,"dce296b08a75"]},"expected_type":["layout_id","u8","u8","u8","u8","bool","int","bool"],"unit":["layout","bus_number","bus_number","bus_number","unscaled_latency_byte","equality","bus_count","membership"],"returned":null,"result_events":0,"first_cause":{"reason":"RAW_NOT_GIVEN","origin_edge":"E11","field":"Q","source_key":"graph.input_C18.views.V1.Q","via":"E11"},"final":"RAW_NOT_GIVEN"}
~~~
