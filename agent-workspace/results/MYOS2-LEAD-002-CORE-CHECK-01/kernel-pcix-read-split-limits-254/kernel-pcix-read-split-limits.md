---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-PCIX-READ-SPLIT-LIMITS-254
batch: 254
phase: 2
record_type: pcix_read_split_report
evidence_class: 固定原件、普通给值及有界静态模型
produced_by: gpt-6.2-sol
model_per_owner: gpt-6.2-sol / max
date: '2026-12-29'
date_timezone: Asia/Shanghai
status: final
base_snapshot: time（分支名）
source_pin_short12: a039d9803ade
release_short12: e0837647b02d
exec_parent_short12: fdcd684858e9
inputs_read:
- path: agent-workspace/lead/MYOS2-LEAD-002/324-kernel-pcix-read-split-limits-contract.md
  ref: refs/heads/agent/MYOS2-LEAD-002
  version_short12: e0837647b02d
  blob: 04bce91d0e16
  lines:
  - 218
  - 264
  byte_range:
  - 16124
  - 22358
  five:
  - 6234
  - 47
  - 0
  - 0
  - f7af2251f073
  key: 给值、读序与两图
  used_at: 给值、类型、E01–E12 与逐案表
- path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcix-read-split-limits-254/facts-and-boundaries.yaml
  ref: refs/heads/claude/dazzling-cori-q0dnyt
  version_short12: d18be833abaf
  blob: c27b5e21bb43
  lines:
  - 1
  - 2804
  byte_range:
  - 0
  - 316413
  five:
  - 316413
  - 2804
  - 0
  - 0
  - d18be833abaf
  used_at: 逐案格、A/B 原行、摘要与签样
  version_kind: 254 作者冻结字节
  file_five:
  - 316413
  - 2804
  - 0
  - 0
  - d18be833abaf
- path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcix-read-split-limits-254/kernel-pcix-read-split-limits-paths.dot
  ref: refs/heads/claude/dazzling-cori-q0dnyt
  version_short12: 13ee5f4d0ec6
  blob: 0884b986269f
  lines:
  - 1
  - 2787
  byte_range:
  - 0
  - 388310
  five:
  - 388310
  - 2787
  - 0
  - 0
  - 13ee5f4d0ec6
  used_at: 逐案格、A/B 原行、摘要与签样
  version_kind: 254 作者冻结字节
  file_five:
  - 388310
  - 2787
  - 0
  - 0
  - 13ee5f4d0ec6
- path: mykernel/include/uapi/asm-generic/pci_regs.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: c94ea649681d
  lines:
  - 29
  - 29
  byte_range:
  - 808
  - 842
  five:
  - 34
  - 1
  - 0
  - 4
  - d0d3f92e56bf
  key: PCI_CFG_SPACE_SIZE
  kind: P2
  definition:
    lines:
    - 29
    - 29
    byte_range:
    - 808
    - 842
    five:
    - 34
    - 1
    - 0
    - 4
    - d0d3f92e56bf
  contract_window:
    lines:
    - 142
    - 142
    byte_range:
    - 11303
    - 11374
    five:
    - 71
    - 1
    - 0
    - 0
    - 7f4d264b9583
  slot: Q01
  used_at:
  - E12 说明和逐案表
- path: mykernel/include/uapi/asm-generic/pci_regs.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: c94ea649681d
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
  key: PCI_HEADER_TYPE
  kind: P2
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
  contract_window:
    lines:
    - 143
    - 143
    byte_range:
    - 11374
    - 11444
    five:
    - 70
    - 1
    - 0
    - 0
    - 399cbfa9e7b8
  slot: Q02
  used_at:
  - E02 说明和逐案表
- path: mykernel/include/uapi/asm-generic/pci_regs.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: c94ea649681d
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
  key: PCI_HEADER_TYPE_MASK
  kind: P2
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
  contract_window:
    lines:
    - 144
    - 144
    byte_range:
    - 11444
    - 11519
    five:
    - 75
    - 1
    - 0
    - 0
    - b55a84efdc1d
  slot: Q03
  used_at:
  - E02 说明和逐案表
- path: mykernel/include/uapi/asm-generic/pci_regs.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: c94ea649681d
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
  key: PCI_HEADER_TYPE_NORMAL
  kind: P2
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
  contract_window:
    lines:
    - 145
    - 145
    byte_range:
    - 11519
    - 11596
    five:
    - 77
    - 1
    - 0
    - 0
    - ee981dcd39d3
  slot: Q04
  used_at:
  - E02 说明和逐案表
- path: mykernel/include/uapi/asm-generic/pci_regs.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: c94ea649681d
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
  key: PCI_HEADER_TYPE_BRIDGE
  kind: P2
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
  contract_window:
    lines:
    - 146
    - 146
    byte_range:
    - 11596
    - 11673
    five:
    - 77
    - 1
    - 0
    - 0
    - 01fac9c0df6f
  slot: Q05
  used_at:
  - E02 说明和逐案表
- path: mykernel/include/uapi/asm-generic/pci_regs.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: c94ea649681d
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
  key: PCI_CAP_LIST_ID
  kind: P2
  definition:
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
  contract_window:
    lines:
    - 147
    - 147
    byte_range:
    - 11673
    - 11744
    five:
    - 71
    - 1
    - 0
    - 0
    - a0532643fac2
  slot: Q06
  used_at:
  - E02 说明和逐案表
- path: mykernel/include/uapi/asm-generic/pci_regs.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: c94ea649681d
  lines:
  - 216
  - 216
  byte_range:
  - 9822
  - 9865
  five:
  - 43
  - 1
  - 0
  - 3
  - cf3e5d75c927
  key: PCI_CAP_ID_PCIX
  kind: P2
  definition:
    lines:
    - 216
    - 216
    byte_range:
    - 9822
    - 9865
    five:
    - 43
    - 1
    - 0
    - 3
    - cf3e5d75c927
  contract_window:
    lines:
    - 148
    - 148
    byte_range:
    - 11744
    - 11815
    five:
    - 71
    - 1
    - 0
    - 0
    - 8d176e6efed9
  slot: Q07
  used_at:
  - E02 说明和逐案表
- path: mykernel/include/uapi/asm-generic/pci_regs.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: c94ea649681d
  lines:
  - 415
  - 415
  byte_range:
  - 19832
  - 19877
  five:
  - 45
  - 1
  - 0
  - 4
  - 17c208c280bc
  key: PCI_X_CMD
  kind: P2
  definition:
    lines:
    - 415
    - 415
    byte_range:
    - 19832
    - 19877
    five:
    - 45
    - 1
    - 0
    - 4
    - 17c208c280bc
  contract_window:
    lines:
    - 149
    - 149
    byte_range:
    - 11815
    - 11882
    five:
    - 67
    - 1
    - 0
    - 0
    - 8d9150200eb1
  slot: Q08
  used_at:
  - E03 说明和逐案表
- path: mykernel/include/uapi/asm-generic/pci_regs.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: c94ea649681d
  lines:
  - 418
  - 418
  byte_range:
  - 20014
  - 20089
  five:
  - 75
  - 1
  - 0
  - 3
  - 206f5ac91da8
  key: PCI_X_CMD_READ_512
  kind: P2
  definition:
    lines:
    - 418
    - 418
    byte_range:
    - 20014
    - 20089
    five:
    - 75
    - 1
    - 0
    - 3
    - 206f5ac91da8
  contract_window:
    lines:
    - 150
    - 150
    byte_range:
    - 11882
    - 11958
    five:
    - 76
    - 1
    - 0
    - 0
    - 8f41518ddaba
  slot: Q09
  used_at:
  - E05 说明和逐案表
- path: mykernel/include/uapi/asm-generic/pci_regs.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: c94ea649681d
  lines:
  - 419
  - 419
  byte_range:
  - 20089
  - 20161
  five:
  - 72
  - 1
  - 0
  - 3
  - 3337e3827148
  key: PCI_X_CMD_READ_1K
  kind: P2
  definition:
    lines:
    - 419
    - 419
    byte_range:
    - 20089
    - 20161
    five:
    - 72
    - 1
    - 0
    - 3
    - 3337e3827148
  contract_window:
    lines:
    - 151
    - 151
    byte_range:
    - 11958
    - 12033
    five:
    - 75
    - 1
    - 0
    - 0
    - 43c6f47a9d39
  slot: Q10
  used_at:
  - E05 说明和逐案表
- path: mykernel/include/uapi/asm-generic/pci_regs.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: c94ea649681d
  lines:
  - 420
  - 420
  byte_range:
  - 20161
  - 20233
  five:
  - 72
  - 1
  - 0
  - 3
  - fde5758f652c
  key: PCI_X_CMD_READ_2K
  kind: P2
  definition:
    lines:
    - 420
    - 420
    byte_range:
    - 20161
    - 20233
    five:
    - 72
    - 1
    - 0
    - 3
    - fde5758f652c
  contract_window:
    lines:
    - 152
    - 152
    byte_range:
    - 12033
    - 12108
    five:
    - 75
    - 1
    - 0
    - 0
    - 474390fec54b
  slot: Q11
  used_at:
  - E05 说明和逐案表
- path: mykernel/include/uapi/asm-generic/pci_regs.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: c94ea649681d
  lines:
  - 421
  - 421
  byte_range:
  - 20233
  - 20305
  five:
  - 72
  - 1
  - 0
  - 3
  - 3cbc9e311a31
  key: PCI_X_CMD_READ_4K
  kind: P2
  definition:
    lines:
    - 421
    - 421
    byte_range:
    - 20233
    - 20305
    five:
    - 72
    - 1
    - 0
    - 3
    - 3cbc9e311a31
  contract_window:
    lines:
    - 153
    - 153
    byte_range:
    - 12108
    - 12183
    five:
    - 75
    - 1
    - 0
    - 0
    - d1705b9bda24
  slot: Q12
  used_at:
  - E05 说明和逐案表
- path: mykernel/include/uapi/asm-generic/pci_regs.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: c94ea649681d
  lines:
  - 422
  - 422
  byte_range:
  - 20305
  - 20374
  five:
  - 69
  - 1
  - 0
  - 3
  - b2a610899c09
  key: PCI_X_CMD_MAX_READ
  kind: P2
  definition:
    lines:
    - 422
    - 422
    byte_range:
    - 20305
    - 20374
    five:
    - 69
    - 1
    - 0
    - 3
    - b2a610899c09
  contract_window:
    lines:
    - 154
    - 154
    byte_range:
    - 12183
    - 12259
    five:
    - 76
    - 1
    - 0
    - 0
    - c753b957dc1e
  slot: Q13
  used_at:
  - E05 说明和逐案表
- path: mykernel/include/uapi/asm-generic/pci_regs.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: c94ea649681d
  lines:
  - 424
  - 424
  byte_range:
  - 20425
  - 20472
  five:
  - 47
  - 1
  - 0
  - 3
  - fc7ff3f2103c
  key: PCI_X_CMD_SPLIT_1
  kind: P2
  definition:
    lines:
    - 424
    - 424
    byte_range:
    - 20425
    - 20472
    five:
    - 47
    - 1
    - 0
    - 3
    - fc7ff3f2103c
  contract_window:
    lines:
    - 155
    - 155
    byte_range:
    - 12259
    - 12334
    five:
    - 75
    - 1
    - 0
    - 0
    - c9489e20d4d7
  slot: Q14
  used_at:
  - E06 说明和逐案表
- path: mykernel/include/uapi/asm-generic/pci_regs.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: c94ea649681d
  lines:
  - 425
  - 425
  byte_range:
  - 20472
  - 20519
  five:
  - 47
  - 1
  - 0
  - 3
  - c57315d6e98f
  key: PCI_X_CMD_SPLIT_2
  kind: P2
  definition:
    lines:
    - 425
    - 425
    byte_range:
    - 20472
    - 20519
    five:
    - 47
    - 1
    - 0
    - 3
    - c57315d6e98f
  contract_window:
    lines:
    - 156
    - 156
    byte_range:
    - 12334
    - 12409
    five:
    - 75
    - 1
    - 0
    - 0
    - 1270bcdeb0df
  slot: Q15
  used_at:
  - E06 说明和逐案表
- path: mykernel/include/uapi/asm-generic/pci_regs.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: c94ea649681d
  lines:
  - 426
  - 426
  byte_range:
  - 20519
  - 20566
  five:
  - 47
  - 1
  - 0
  - 3
  - 3c3de0675103
  key: PCI_X_CMD_SPLIT_3
  kind: P2
  definition:
    lines:
    - 426
    - 426
    byte_range:
    - 20519
    - 20566
    five:
    - 47
    - 1
    - 0
    - 3
    - 3c3de0675103
  contract_window:
    lines:
    - 157
    - 157
    byte_range:
    - 12409
    - 12484
    five:
    - 75
    - 1
    - 0
    - 0
    - dc57839f98d9
  slot: Q16
  used_at:
  - E06 说明和逐案表
- path: mykernel/include/uapi/asm-generic/pci_regs.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: c94ea649681d
  lines:
  - 427
  - 427
  byte_range:
  - 20566
  - 20613
  five:
  - 47
  - 1
  - 0
  - 3
  - 86280df58d5b
  key: PCI_X_CMD_SPLIT_4
  kind: P2
  definition:
    lines:
    - 427
    - 427
    byte_range:
    - 20566
    - 20613
    five:
    - 47
    - 1
    - 0
    - 3
    - 86280df58d5b
  contract_window:
    lines:
    - 158
    - 158
    byte_range:
    - 12484
    - 12559
    five:
    - 75
    - 1
    - 0
    - 0
    - e7b0522f29e8
  slot: Q17
  used_at:
  - E06 说明和逐案表
- path: mykernel/include/uapi/asm-generic/pci_regs.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: c94ea649681d
  lines:
  - 428
  - 428
  byte_range:
  - 20613
  - 20660
  five:
  - 47
  - 1
  - 0
  - 3
  - 8e1474eca1a3
  key: PCI_X_CMD_SPLIT_8
  kind: P2
  definition:
    lines:
    - 428
    - 428
    byte_range:
    - 20613
    - 20660
    five:
    - 47
    - 1
    - 0
    - 3
    - 8e1474eca1a3
  contract_window:
    lines:
    - 159
    - 159
    byte_range:
    - 12559
    - 12634
    five:
    - 75
    - 1
    - 0
    - 0
    - 91c2a826aeb4
  slot: Q18
  used_at:
  - E06 说明和逐案表
- path: mykernel/include/uapi/asm-generic/pci_regs.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: c94ea649681d
  lines:
  - 429
  - 429
  byte_range:
  - 20660
  - 20709
  five:
  - 49
  - 1
  - 0
  - 3
  - 8d4f5e888dea
  key: PCI_X_CMD_SPLIT_12
  kind: P2
  definition:
    lines:
    - 429
    - 429
    byte_range:
    - 20660
    - 20709
    five:
    - 49
    - 1
    - 0
    - 3
    - 8d4f5e888dea
  contract_window:
    lines:
    - 160
    - 160
    byte_range:
    - 12634
    - 12710
    five:
    - 76
    - 1
    - 0
    - 0
    - e7da9915c38e
  slot: Q19
  used_at:
  - E06 说明和逐案表
- path: mykernel/include/uapi/asm-generic/pci_regs.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: c94ea649681d
  lines:
  - 430
  - 430
  byte_range:
  - 20709
  - 20758
  five:
  - 49
  - 1
  - 0
  - 3
  - 9e3138bdbbb3
  key: PCI_X_CMD_SPLIT_16
  kind: P2
  definition:
    lines:
    - 430
    - 430
    byte_range:
    - 20709
    - 20758
    five:
    - 49
    - 1
    - 0
    - 3
    - 9e3138bdbbb3
  contract_window:
    lines:
    - 161
    - 161
    byte_range:
    - 12710
    - 12786
    five:
    - 76
    - 1
    - 0
    - 0
    - a39eddf681ee
  slot: Q20
  used_at:
  - E06 说明和逐案表
- path: mykernel/include/uapi/asm-generic/pci_regs.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: c94ea649681d
  lines:
  - 431
  - 431
  byte_range:
  - 20758
  - 20807
  five:
  - 49
  - 1
  - 0
  - 3
  - 51138757feb5
  key: PCI_X_CMD_SPLIT_32
  kind: P2
  definition:
    lines:
    - 431
    - 431
    byte_range:
    - 20758
    - 20807
    five:
    - 49
    - 1
    - 0
    - 3
    - 51138757feb5
  contract_window:
    lines:
    - 162
    - 162
    byte_range:
    - 12786
    - 12862
    five:
    - 76
    - 1
    - 0
    - 0
    - ce24089b1b43
  slot: Q21
  used_at:
  - E06 说明和逐案表
- path: mykernel/include/uapi/asm-generic/pci_regs.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: c94ea649681d
  lines:
  - 432
  - 432
  byte_range:
  - 20807
  - 20885
  five:
  - 78
  - 1
  - 0
  - 3
  - be84168cfe81
  key: PCI_X_CMD_MAX_SPLIT
  kind: P2
  definition:
    lines:
    - 432
    - 432
    byte_range:
    - 20807
    - 20885
    five:
    - 78
    - 1
    - 0
    - 3
    - be84168cfe81
  contract_window:
    lines:
    - 163
    - 163
    byte_range:
    - 12862
    - 12939
    five:
    - 77
    - 1
    - 0
    - 0
    - 91df1e77dfa6
  slot: Q22
  used_at:
  - E06 说明和逐案表
- path: mykernel/include/uapi/asm-generic/pci_regs.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: c94ea649681d
  lines:
  - 433
  - 433
  byte_range:
  - 20885
  - 20948
  five:
  - 63
  - 1
  - 0
  - 2
  - 5411132bb279
  key: PCI_X_CMD_VERSION
  kind: P2
  definition:
    lines:
    - 433
    - 433
    byte_range:
    - 20885
    - 20948
    five:
    - 63
    - 1
    - 0
    - 2
    - 5411132bb279
  contract_window:
    lines:
    - 164
    - 164
    byte_range:
    - 12939
    - 13014
    five:
    - 75
    - 1
    - 0
    - 0
    - 1c2298f6be47
  slot: Q23
  used_at:
  - E04 说明和逐案表
- path: mykernel/include/uapi/asm-generic/pci_regs.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: c94ea649681d
  lines:
  - 434
  - 434
  byte_range:
  - 20948
  - 20998
  five:
  - 50
  - 1
  - 0
  - 4
  - 5e7f30413a3b
  key: PCI_X_STATUS
  kind: P2
  definition:
    lines:
    - 434
    - 434
    byte_range:
    - 20948
    - 20998
    five:
    - 50
    - 1
    - 0
    - 4
    - 5e7f30413a3b
  contract_window:
    lines:
    - 165
    - 165
    byte_range:
    - 13014
    - 13084
    five:
    - 70
    - 1
    - 0
    - 0
    - a1c5c5d55bf2
  slot: Q24
  used_at:
  - E07 说明和逐案表
- path: mykernel/include/uapi/asm-generic/pci_regs.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: c94ea649681d
  lines:
  - 442
  - 442
  byte_range:
  - 21462
  - 21542
  five:
  - 80
  - 1
  - 0
  - 3
  - 77258b3855b4
  key: PCI_X_STATUS_MAX_READ
  kind: P2
  definition:
    lines:
    - 442
    - 442
    byte_range:
    - 21462
    - 21542
    five:
    - 80
    - 1
    - 0
    - 3
    - 77258b3855b4
  contract_window:
    lines:
    - 166
    - 166
    byte_range:
    - 13084
    - 13163
    five:
    - 79
    - 1
    - 0
    - 0
    - 3ff3ae6333e7
  slot: Q25
  used_at:
  - E08 说明和逐案表
- path: mykernel/include/uapi/asm-generic/pci_regs.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: c94ea649681d
  lines:
  - 443
  - 443
  byte_range:
  - 21542
  - 21636
  five:
  - 94
  - 1
  - 0
  - 3
  - 485a707872b2
  key: PCI_X_STATUS_MAX_SPLIT
  kind: P2
  definition:
    lines:
    - 443
    - 443
    byte_range:
    - 21542
    - 21636
    five:
    - 94
    - 1
    - 0
    - 3
    - 485a707872b2
  contract_window:
    lines:
    - 167
    - 167
    byte_range:
    - 13163
    - 13243
    five:
    - 80
    - 1
    - 0
    - 0
    - a8f76aeb962d
  slot: Q26
  used_at:
  - E08 说明和逐案表
- path: mykernel/include/uapi/asm-generic/pci_regs.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: c94ea649681d
  lines:
  - 444
  - 444
  byte_range:
  - 21636
  - 21718
  five:
  - 82
  - 1
  - 0
  - 3
  - 8b859600d15a
  key: PCI_X_STATUS_MAX_CUM
  kind: P2
  definition:
    lines:
    - 444
    - 444
    byte_range:
    - 21636
    - 21718
    five:
    - 82
    - 1
    - 0
    - 3
    - 8b859600d15a
  contract_window:
    lines:
    - 168
    - 168
    byte_range:
    - 13243
    - 13321
    five:
    - 78
    - 1
    - 0
    - 0
    - 1294adbc49ee
  slot: Q27
  used_at:
  - E08 说明和逐案表
- path: mykernel/include/uapi/asm-generic/pci_regs.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: c94ea649681d
  lines:
  - 449
  - 449
  byte_range:
  - 21979
  - 22051
  five:
  - 72
  - 1
  - 0
  - 3
  - 03f082c83312
  key: PCI_CAP_PCIX_SIZEOF_V0
  kind: P2
  definition:
    lines:
    - 449
    - 449
    byte_range:
    - 21979
    - 22051
    five:
    - 72
    - 1
    - 0
    - 3
    - 03f082c83312
  contract_window:
    lines:
    - 169
    - 169
    byte_range:
    - 13321
    - 13401
    five:
    - 80
    - 1
    - 0
    - 0
    - b7fe495ffb45
  slot: Q28
  used_at:
  - E11 说明和逐案表
- path: mykernel/include/uapi/asm-generic/pci_regs.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: c94ea649681d
  lines:
  - 450
  - 450
  byte_range:
  - 22051
  - 22111
  five:
  - 60
  - 1
  - 0
  - 3
  - d156bc0170e4
  key: PCI_CAP_PCIX_SIZEOF_V1
  kind: P2
  definition:
    lines:
    - 450
    - 450
    byte_range:
    - 22051
    - 22111
    five:
    - 60
    - 1
    - 0
    - 3
    - d156bc0170e4
  contract_window:
    lines:
    - 170
    - 170
    byte_range:
    - 13401
    - 13481
    five:
    - 80
    - 1
    - 0
    - 0
    - c9188d7d03d7
  slot: Q29
  used_at:
  - E11 说明和逐案表
- path: mykernel/include/uapi/asm-generic/pci_regs.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: c94ea649681d
  lines:
  - 451
  - 451
  byte_range:
  - 22111
  - 22184
  five:
  - 73
  - 1
  - 0
  - 3
  - 13adf743a7ab
  key: PCI_CAP_PCIX_SIZEOF_V2
  kind: P2
  definition:
    lines:
    - 451
    - 451
    byte_range:
    - 22111
    - 22184
    five:
    - 73
    - 1
    - 0
    - 3
    - 13adf743a7ab
  contract_window:
    lines:
    - 171
    - 171
    byte_range:
    - 13481
    - 13561
    five:
    - 80
    - 1
    - 0
    - 0
    - 46aeeab9121c
  slot: Q30
  used_at:
  - E11 说明和逐案表
- path: mykernel/include/uapi/asm-generic/pci_regs.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: c94ea649681d
  lines:
  - 455
  - 455
  byte_range:
  - 22235
  - 22290
  five:
  - 55
  - 1
  - 0
  - 3
  - 7b3161f45f13
  key: PCI_X_BRIDGE_SSTATUS
  kind: P2
  definition:
    lines:
    - 455
    - 455
    byte_range:
    - 22235
    - 22290
    five:
    - 55
    - 1
    - 0
    - 3
    - 7b3161f45f13
  contract_window:
    lines:
    - 172
    - 172
    byte_range:
    - 13561
    - 13639
    five:
    - 78
    - 1
    - 0
    - 0
    - 42d7d827572f
  slot: Q31
  used_at:
  - E03 说明和逐案表
- path: mykernel/include/uapi/asm-generic/pci_regs.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: c94ea649681d
  lines:
  - 456
  - 456
  byte_range:
  - 22290
  - 22367
  five:
  - 77
  - 1
  - 0
  - 3
  - eba1ca456d7a
  key: PCI_X_SSTATUS_64BIT
  kind: P2
  definition:
    lines:
    - 456
    - 456
    byte_range:
    - 22290
    - 22367
    five:
    - 77
    - 1
    - 0
    - 3
    - eba1ca456d7a
  contract_window:
    lines:
    - 173
    - 173
    byte_range:
    - 13639
    - 13716
    five:
    - 77
    - 1
    - 0
    - 0
    - 5abf32cf3915
  slot: Q32
  used_at:
  - E10 说明和逐案表
- path: mykernel/include/uapi/asm-generic/pci_regs.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: c94ea649681d
  lines:
  - 457
  - 457
  byte_range:
  - 22367
  - 22427
  five:
  - 60
  - 1
  - 0
  - 3
  - d87ead47edd2
  key: PCI_X_SSTATUS_133MHZ
  kind: P2
  definition:
    lines:
    - 457
    - 457
    byte_range:
    - 22367
    - 22427
    five:
    - 60
    - 1
    - 0
    - 3
    - d87ead47edd2
  contract_window:
    lines:
    - 174
    - 174
    byte_range:
    - 13716
    - 13794
    five:
    - 78
    - 1
    - 0
    - 0
    - 809513f5e4fb
  slot: Q33
  used_at:
  - E10 说明和逐案表
- path: mykernel/include/uapi/asm-generic/pci_regs.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: c94ea649681d
  lines:
  - 458
  - 458
  byte_range:
  - 22427
  - 22502
  five:
  - 75
  - 1
  - 0
  - 3
  - 83333c81d90a
  key: PCI_X_SSTATUS_FREQ
  kind: P2
  definition:
    lines:
    - 458
    - 458
    byte_range:
    - 22427
    - 22502
    five:
    - 75
    - 1
    - 0
    - 3
    - 83333c81d90a
  contract_window:
    lines:
    - 175
    - 175
    byte_range:
    - 13794
    - 13870
    five:
    - 76
    - 1
    - 0
    - 0
    - dc36a47c2a0b
  slot: Q34
  used_at:
  - E10 说明和逐案表
- path: mykernel/include/uapi/asm-generic/pci_regs.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: c94ea649681d
  lines:
  - 459
  - 459
  byte_range:
  - 22502
  - 22569
  five:
  - 67
  - 1
  - 0
  - 3
  - 4163e85abb21
  key: PCI_X_SSTATUS_VERS
  kind: P2
  definition:
    lines:
    - 459
    - 459
    byte_range:
    - 22502
    - 22569
    five:
    - 67
    - 1
    - 0
    - 3
    - 4163e85abb21
  contract_window:
    lines:
    - 176
    - 176
    byte_range:
    - 13870
    - 13946
    five:
    - 76
    - 1
    - 0
    - 0
    - da663733defb
  slot: Q35
  used_at:
  - E04 说明和逐案表
- path: mykernel/include/uapi/asm-generic/pci_regs.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: c94ea649681d
  lines:
  - 462
  - 462
  byte_range:
  - 22692
  - 22752
  five:
  - 60
  - 1
  - 0
  - 3
  - 74bcca6b4330
  key: PCI_X_SSTATUS_266MHZ
  kind: P2
  definition:
    lines:
    - 462
    - 462
    byte_range:
    - 22692
    - 22752
    five:
    - 60
    - 1
    - 0
    - 3
    - 74bcca6b4330
  contract_window:
    lines:
    - 177
    - 177
    byte_range:
    - 13946
    - 14024
    five:
    - 78
    - 1
    - 0
    - 0
    - 139812ce9f84
  slot: Q36
  used_at:
  - E10 说明和逐案表
- path: mykernel/include/uapi/asm-generic/pci_regs.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: c94ea649681d
  lines:
  - 463
  - 463
  byte_range:
  - 22752
  - 22812
  five:
  - 60
  - 1
  - 0
  - 3
  - 9f159a83a369
  key: PCI_X_SSTATUS_533MHZ
  kind: P2
  definition:
    lines:
    - 463
    - 463
    byte_range:
    - 22752
    - 22812
    five:
    - 60
    - 1
    - 0
    - 3
    - 9f159a83a369
  contract_window:
    lines:
    - 178
    - 178
    byte_range:
    - 14024
    - 14102
    five:
    - 78
    - 1
    - 0
    - 0
    - a24700e05596
  slot: Q37
  used_at:
  - E10 说明和逐案表
- path: mykernel/include/uapi/asm-generic/pci_regs.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: c94ea649681d
  lines:
  - 464
  - 464
  byte_range:
  - 22812
  - 22863
  five:
  - 51
  - 1
  - 0
  - 3
  - 270f8b501ab7
  key: PCI_X_BRIDGE_STATUS
  kind: P2
  definition:
    lines:
    - 464
    - 464
    byte_range:
    - 22812
    - 22863
    five:
    - 51
    - 1
    - 0
    - 3
    - 270f8b501ab7
  contract_window:
    lines:
    - 179
    - 179
    byte_range:
    - 14102
    - 14179
    five:
    - 77
    - 1
    - 0
    - 0
    - b5a7dfbcd81b
  slot: Q38
  used_at:
  - E07 说明和逐案表
- path: mykernel/drivers/pci/probe.c
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: e808a2e9aa98
  lines:
  - 77
  - 77
  byte_range:
  - 2100
  - 2128
  five:
  - 28
  - 1
  - 0
  - 1
  - e2e26e5fff5c
  key: pci_cfg_space_size
  kind: P2
  definition:
    lines:
    - 53
    - 78
    byte_range:
    - 1491
    - 2130
    five:
    - 639
    - 26
    - 0
    - 22
    - 7ed0b9323331
  contract_window:
    lines:
    - 180
    - 180
    byte_range:
    - 14179
    - 14252
    five:
    - 73
    - 1
    - 0
    - 0
    - b4420c8269d4
  slot: Q39
  used_at:
  - E12 说明和逐案表
- path: mykernel/drivers/pci/probe.c
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: e808a2e9aa98
  lines:
  - 156
  - 156
  byte_range:
  - 4102
  - 4144
  five:
  - 42
  - 1
  - 0
  - 1
  - 517198ef590f
  key: pci_setup_device
  kind: P2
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
  contract_window:
    lines:
    - 181
    - 181
    byte_range:
    - 14252
    - 14324
    five:
    - 72
    - 1
    - 0
    - 0
    - ddf6022e28fe
  slot: Q40
  used_at:
  - E12 说明和逐案表
- path: mykernel/include/linux/device/pci.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: ea7f708f9879
  lines:
  - 583
  - 583
  byte_range:
  - 17807
  - 17856
  five:
  - 49
  - 1
  - 0
  - 10
  - a7691c7bab03
  key: pci_dev
  kind: P2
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
  contract_window:
    lines:
    - 182
    - 182
    byte_range:
    - 14324
    - 14390
    five:
    - 66
    - 1
    - 0
    - 0
    - aa49ad287e39
  slot: Q41
  used_at:
  - E12 说明和逐案表
- path: mykernel/include/uapi/asm-generic/pci_regs.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: c94ea649681d
  lines:
  - 24
  - 28
  byte_range:
  - 635
  - 808
  five:
  - 173
  - 5
  - 0
  - 5
  - 09f62adfbe8d
  key: 配置大小文义
  kind: ORDINARY
  definition: null
  contract_window:
    lines:
    - 183
    - 183
    byte_range:
    - 14390
    - 14467
    five:
    - 77
    - 1
    - 0
    - 0
    - 54ab63ad32d7
  slot: O01
  used_at:
  - E12 说明和逐案表
- path: mykernel/include/uapi/asm-generic/pci_regs.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: c94ea649681d
  lines:
  - 413
  - 413
  byte_range:
  - 19778
  - 19831
  five:
  - 53
  - 1
  - 0
  - 1
  - de3b39c23428
  key: 0型标题
  kind: ORDINARY
  definition: null
  contract_window:
    lines:
    - 184
    - 184
    byte_range:
    - 14467
    - 14535
    five:
    - 68
    - 1
    - 0
    - 0
    - 6464155f2244
  slot: O02
  used_at:
  - E02 说明和逐案表
- path: mykernel/include/uapi/asm-generic/pci_regs.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: c94ea649681d
  lines:
  - 453
  - 453
  byte_range:
  - 22185
  - 22234
  five:
  - 49
  - 1
  - 0
  - 1
  - 69e07e2a2caa
  key: 1型标题
  kind: ORDINARY
  definition: null
  contract_window:
    lines:
    - 185
    - 185
    byte_range:
    - 14535
    - 14603
    five:
    - 68
    - 1
    - 0
    - 0
    - 8547fb30ed09
  slot: O03
  used_at:
  - E02 说明和逐案表
  - E10 说明和逐案表
- path: mykernel/drivers/pci/probe.c
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: e808a2e9aa98
  lines:
  - 69
  - 75
  byte_range:
  - 1835
  - 2099
  five:
  - 264
  - 7
  - 0
  - 8
  - 652f8f1f3862
  key: 完整注释段
  kind: ORDINARY
  definition: null
  contract_window:
    lines:
    - 186
    - 186
    byte_range:
    - 14603
    - 14679
    five:
    - 76
    - 1
    - 0
    - 0
    - 8fb0f1491a06
  slot: O04
  used_at:
  - E12 说明和逐案表
- path: mykernel/drivers/pci/probe.c
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: e808a2e9aa98
  lines:
  - 45
  - 50
  byte_range:
  - 1258
  - 1488
  five:
  - 230
  - 6
  - 0
  - 7
  - 0755f3bca696
  key: 另一扩展入口
  kind: ORDINARY
  definition: null
  contract_window:
    lines:
    - 187
    - 187
    byte_range:
    - 14679
    - 14758
    five:
    - 79
    - 1
    - 0
    - 0
    - 1b08a4353f1e
  slot: O05
  used_at:
  - E12 说明和逐案表
- path: mykernel/drivers/pci/probe.c
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: e808a2e9aa98
  lines:
  - 95
  - 97
  byte_range:
  - 2490
  - 2578
  five:
  - 88
  - 3
  - 0
  - 3
  - ed6f3da387a2
  key: 头字节来源语境
  kind: ORDINARY
  definition: null
  contract_window:
    lines:
    - 188
    - 188
    byte_range:
    - 14758
    - 14839
    five:
    - 81
    - 1
    - 0
    - 0
    - 9d4b7e615b4e
  slot: O06
  used_at:
  - E02 说明和逐案表
- path: mykernel/drivers/pci/probe.c
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: e808a2e9aa98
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
  key: 头型存值语境
  kind: ORDINARY
  definition: null
  contract_window:
    lines:
    - 189
    - 189
    byte_range:
    - 14839
    - 14919
    five:
    - 80
    - 1
    - 0
    - 0
    - fc9a8dacb20c
  slot: O07
  used_at:
  - E02 说明和逐案表
- path: mykernel/include/linux/device/pci.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: ea7f708f9879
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
  key: u8头型字段
  kind: ORDINARY
  definition: null
  contract_window:
    lines:
    - 190
    - 190
    byte_range:
    - 14919
    - 14991
    five:
    - 72
    - 1
    - 0
    - 0
    - a5c40c6047d2
  slot: O08
  used_at:
  - E02 说明和逐案表
- path: mykernel/include/linux/kernel/asm-generic/int-ll64.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 101d49bbd30f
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
  key: u8声明
  kind: ORDINARY
  definition: null
  contract_window:
    lines:
    - 191
    - 191
    byte_range:
    - 14991
    - 15053
    five:
    - 62
    - 1
    - 0
    - 0
    - a295b4562178
  slot: O09
  used_at:
  - E02 说明和逐案表
- path: mykernel/include/uapi/asm-generic/int-ll64.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 14802a5ae5f4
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
  key: __u8声明
  kind: ORDINARY
  definition: null
  contract_window:
    lines:
    - 192
    - 192
    byte_range:
    - 15053
    - 15117
    five:
    - 64
    - 1
    - 0
    - 0
    - 3ed8451764df
  slot: O10
  used_at:
  - E02 说明和逐案表
- path: mykernel/include/linux/kernel/asm-generic/int-ll64.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 101d49bbd30f
  lines:
  - 17
  - 17
  byte_range:
  - 346
  - 367
  five:
  - 21
  - 1
  - 0
  - 3
  - fc42177992f4
  key: u16声明
  kind: ORDINARY
  definition: null
  contract_window:
    lines:
    - 193
    - 193
    byte_range:
    - 15117
    - 15180
    five:
    - 63
    - 1
    - 0
    - 0
    - b493fc9b48c8
  slot: O11
  used_at:
  - E03 说明和逐案表
- path: mykernel/include/uapi/asm-generic/int-ll64.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 14802a5ae5f4
  lines:
  - 24
  - 24
  byte_range:
  - 532
  - 564
  five:
  - 32
  - 1
  - 0
  - 3
  - d1c87cffe432
  key: __u16声明
  kind: ORDINARY
  definition: null
  contract_window:
    lines:
    - 194
    - 194
    byte_range:
    - 15180
    - 15245
    five:
    - 65
    - 1
    - 0
    - 0
    - 9de25ab46502
  slot: O12
  used_at:
  - E03 说明和逐案表
- path: mykernel/include/linux/kernel/asm-generic/int-ll64.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 101d49bbd30f
  lines:
  - 19
  - 19
  byte_range:
  - 388
  - 409
  five:
  - 21
  - 1
  - 0
  - 3
  - 6a95b7c2b4c7
  key: u32声明
  kind: ORDINARY
  definition: null
  contract_window:
    lines:
    - 195
    - 195
    byte_range:
    - 15245
    - 15308
    five:
    - 63
    - 1
    - 0
    - 0
    - bfe4ac063d12
  slot: O13
  used_at:
  - E07 说明和逐案表
- path: mykernel/include/uapi/asm-generic/int-ll64.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 14802a5ae5f4
  lines:
  - 27
  - 27
  byte_range:
  - 594
  - 624
  five:
  - 30
  - 1
  - 0
  - 3
  - f9ff53293ba0
  key: __u32声明
  kind: ORDINARY
  definition: null
  contract_window:
    lines:
    - 196
    - 196
    byte_range:
    - 15308
    - 15373
    five:
    - 65
    - 1
    - 0
    - 0
    - 1b3fa7410dea
  slot: O14
  used_at:
  - E07 说明和逐案表
open_questions:
- R252-01、R252-02、R253-01、D00-252 和 D00-253 的补证待具名独审。
- 实际 PCI-X 功能、能力定位、配置读序与消费者需要另授后的同次证据。
signed_by: MYOS2-LEAD-002-CODEX-EXEC-114
author_task_id: 01a2bff4-3ca3-7f40-bbbd-2e393477d9e2
turn_id: 01a2bff4-4aaf-7a73-8be8-a7d1271bf714
signed_at: '2026-12-29T12:14:08.735915+08:00'
client_model: gpt-6.2-sol
client_reasoning_effort: max
subscription: existing_only
backend_attestation: UNATTESTED
P13:
  native: &id001
    ordinal: 608
    physical: 609
    utc: '2026-12-29T04:14:05.493Z'
    sha256_short12: 05e79da08b73
  order:
  - input_tokens
  - cached_input_tokens
  - cache_write_input_tokens
  - output_tokens
  - reasoning_output_tokens
  - total_tokens
  last:
  - 383481
  - 382574
  - 0
  - 269
  - 65
  - 383750
  total:
  - 25623239
  - 25238388
  - 0
  - 48999
  - 6422
  - 25672238
  peak_native: *id001
  peak_last:
  - 383481
  - 382574
  - 0
  - 269
  - 65
  - 383750
  peak_total:
  - 25623239
  - 25238388
  - 0
  - 48999
  - 6422
  - 25672238
  context_window: 475000
stage: T
read_doc: 82c052f35936
totals:
- 96
- 50
- 46
- 50
read_return:
  ordinal: 607
  physical: 608
  utc: '2026-12-29T04:14:05.493Z'
  sha256_short12: 3436e5578d17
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
evidence_p6: 0/0/0
side_counts:
- 216
- 135
- 81
- 135
both_counts:
- 432
- 270
- 162
- 270
---
# PCI-X 读请求、拆分事务与配置长度

18 个给值案从两张独立图得到 432 格，270 有值，162 空，270 次结果事件。命令读上限为 512、1024、2048、4096 字节。拆分上限为 1、2、3、4、8、12、16、32 笔。状态三项保留设计编码。桥次级状态同址异义。到达指定调用并正常返回时，源码向 cfg_size 写入 256 字节。

## 字段和求值边界

| 边 | 实际消费 |
| --- | --- |
| E02 | I cap+0 u8；I=7 才读同一功能的 H@0x0e。H 经 int 提升取低七位，结果为布局标签。0x80 只参与掩码。 |
| E03–E07 | W u16 读保留原值；后续移位、掩码在 32 位 int。EP 与 BR 的 +2 都是 W，+4 都是原 u32 的 S，字段各有含义。状态投影独立于 W 是否给定。 |
| E08 | 三项 S 掩码均为可表示的 int 常量。与 u32 运算时转至 u32，移位的结果仍为 u32。结果单位依次为设计读码、设计拆分码、累计读码。 |
| E09 | 先 EP、E05、E08，读码超出立刻 false。仅读码不超才比较 E06 拆分码。比较产出规范布尔，累计码保留独立。给定比较是本合同模型。 |
| E10 | 仅桥。W 提升为 int，频率为编码。频率旁四项各按独立位转为布尔。桥的 +4 格继续提供原 u32。 |
| E11 | 仅 EP。版本 0/1/2 给出 8/24/24 字节，2 的宏指向 1。版本 3 为有值的尺寸未规定标签。缺 W 保持空。 |
| E12 | 每案另给有效 dev、到达调用、正常返回。pci_setup_device 调用 pci_cfg_space_size，活动 int 结果 256 写入 int cfg_size。注释中的 PCI-X 能力查询和扩展调用仅作范围对照。独立 pci_cfg_space_size_ext 的 L45–50 对应失败的 256 和成功的 4096，这条路径在 E12 未访。 |

合同的另一侧给定 I=0x05、H=0xff、W=0x5555、S=0x55aa55aa。两图各按本图所选视图取值。横线表示空，0、false 和 UNSPECIFIED 为有值。分支不适用与缺源各留首因。配置访问、硬件启用、实际排队、速度、吞吐、可读空间和真实交易须各有真实证据。

## 18 案模型摘要

| 案 | 视图 | I/H/W/S | E02 布局 | E04 版本 | E05 码/字节 | E06 码/笔 | E08 三设计码 | E09 | E10 频率/四旗 | E11 | E12 字节 | 有值格 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| C01 | V0 | 0x07/0x00/0x0000/0x00000000 | "EP" | 0 | [0,512] | [0,1] | [0,0,0] | true | — | 8 | 256 | 11 |
| C02 | V0 | 0x07/0x80/0x1014/0x44c01234 | "EP" | 1 | [1,1024] | [1,2] | [2,1,1] | true | — | 24 | 256 | 11 |
| C03 | V0 | 0x07/0x00/0x2028/0x08c00000 | "EP" | 2 | [2,2048] | [2,3] | [2,1,2] | false | — | 24 | 256 | 11 |
| C04 | V0 | 0x07/0x80/0x303c/0x8fa0abcd | "EP" | 3 | [3,4096] | [3,4] | [1,7,3] | false | — | "UNSPECIFIED" | 256 | 11 |
| C05 | V0 | 0x07/0x00/0x0043/0x12600000 | "EP" | 0 | [0,512] | [4,8] | [3,4,4] | true | — | 8 | 256 | 11 |
| C06 | V1 | 0x07/0x00/0x1054/0x17200000 | "EP" | 1 | [1,1024] | [5,12] | [1,6,5] | true | — | 24 | 256 | 11 |
| C07 | V0 | 0x07/0x80/0x2068/0x1ae00000 | "EP" | 2 | [2,2048] | [6,16] | [3,5,6] | false | — | 24 | 256 | 11 |
| C08 | V1 | 0x07/0x00/0x307c/0xfff01234 | "EP" | 3 | [3,4096] | [7,32] | [3,7,7] | true | — | "UNSPECIFIED" | 256 | 11 |
| C09 | V0 | 0x07/0x01/0x0000/0x00000000 | "BR" | 0 | — | — | — | — | [0,false,false,false,false] | — | 256 | 7 |
| C10 | V1 | 0x07/0x81/0xe3c3/0xffffffff | "BR" | 2 | — | — | — | — | [15,true,true,true,true] | — | 256 | 7 |
| C11 | V0 | 0x10/?/?/? | "OTHER_CAP" | — | — | — | — | — | — | — | 256 | 3 |
| C12 | V0 | 0x07/0x02/0x1074/0x00600000 | "OTHER_HEADER" | — | — | — | — | — | — | — | 256 | 3 |
| C13 | V1 | ?/0x00/0x0000/? | — | — | — | — | — | — | — | — | 256 | 2 |
| C14 | V0 | 0x07/?/0x0000/0x00000000 | — | — | — | — | — | — | — | — | 256 | 2 |
| C15 | V0 | 0x07/0x00/?/0x1fe00000 | "EP" | — | — | — | [3,7,7] | — | — | — | 256 | 5 |
| C16 | V1 | 0x07/0x80/0x1048/? | "EP" | 1 | [2,2048] | [4,8] | — | — | — | 24 | 256 | 8 |
| C17 | V0 | 0x07/0x01/?/0x00001234 | "BR" | — | — | — | — | — | — | — | 256 | 4 |
| C18 | V1 | 0x07/0x81/0x1082/? | "BR" | 1 | — | — | — | — | [2,false,true,false,false] | — | 256 | 6 |

C03 读码相等后比较拆分码为 false。C04 读码超出后跳过该格的拆分比较，E06 自身仍得 4 笔。C10 按桥频率码 15 和四个真旗处理。C13 首缺 I，C14 首缺 H。C15 缺 W 仍可取得 E07/E08。C16 缺 S 仍可取得命令读/拆分值和能力长度。C17 仍可读桥原状态，C18 的桥频率码为2，只有133旗为真。

## 每格实际值、顺序和两图定位

| 案.边 | 终点 | 值 | 类型 / 单位 | 首因 | 实际步骤依序 | A行 / B行 |
| --- | --- | --- | --- | --- | --- | --- |
| C01.E01 | view | "V0" | "view_id" / "identity" | · | selected(有值) | 2571/2560 |
| C01.E02 | layout | "EP" | "layout_tag" / "category" | · | E01(有值) → I(有值) → is_pcix(有值) → H(有值) → header_code(有值) → header_layout(有值) | 2572/2579 |
| C01.E03 | word | 0 | "u16" / "configuration_word" | · | E02(有值) → W(有值) | 2573/2598 |
| C01.E04 | version | 0 | "int" / "version_code" | · | E02(有值) → E03(有值) → version(有值) | 2574/2617 |
| C01.E05 | read_limit | [0,512] | ["int","int"] / ["read_code","bytes"] | · | E02(有值) → E03(有值) → selection_code(有值) → quantity(有值) | 2575/2636 |
| C01.E06 | split_limit | [0,1] | ["int","int"] / ["split_code","transactions"] | · | E02(有值) → E03(有值) → selection_code(有值) → quantity(有值) | 2576/2655 |
| C01.E07 | status | 0 | "u32" / "configuration_dword" | · | E02(有值) → S(有值) | 2577/2674 |
| C01.E08 | designed | [0,0,0] | ["u32","u32","u32"] / ["designed_read_code","designed_split_code","cumulative_read_code"] | · | E02(有值) → E07(有值) → designed_read(有值) → designed_split(有值) → cumulative_read(有值) | 2578/2693 |
| C01.E09 | fits_codes | true | "bool" / "fits_codes" | · | E02(有值) → E05(有值) → E08(有值) → read_exceeds(有值) → E06(有值) → split_fits(有值) | 2579/2712 |
| C01.E10 | bridge_secondary | — | ["int","bool","bool","bool","bool"] / ["frequency_code","64_bit_flag","133_flag","266_flag","533_flag"] | 守卫 EP | E02(有值) → E03(未访) → frequency(未访) → bit64(未访) → flag133(未访) → flag266(未访) → flag533(未访) | 2580/2731 |
| C01.E11 | cap_bytes | 8 | "int" / "capability_bytes" | · | E02(有值) → E04(有值) → size(有值) | 2581/2750 |
| C01.E12 | cfg_size | 256 | "int" / "configuration_bytes" | · | reached_call(有值) → call(有值) → return(有值) → store(有值) | 2582/2769 |
| C02.E01 | view | "V0" | "view_id" / "identity" | · | selected(有值) | 2584/2561 |
| C02.E02 | layout | "EP" | "layout_tag" / "category" | · | E01(有值) → I(有值) → is_pcix(有值) → H(有值) → header_code(有值) → header_layout(有值) | 2585/2580 |
| C02.E03 | word | 4116 | "u16" / "configuration_word" | · | E02(有值) → W(有值) | 2586/2599 |
| C02.E04 | version | 1 | "int" / "version_code" | · | E02(有值) → E03(有值) → version(有值) | 2587/2618 |
| C02.E05 | read_limit | [1,1024] | ["int","int"] / ["read_code","bytes"] | · | E02(有值) → E03(有值) → selection_code(有值) → quantity(有值) | 2588/2637 |
| C02.E06 | split_limit | [1,2] | ["int","int"] / ["split_code","transactions"] | · | E02(有值) → E03(有值) → selection_code(有值) → quantity(有值) | 2589/2656 |
| C02.E07 | status | 1153438260 | "u32" / "configuration_dword" | · | E02(有值) → S(有值) | 2590/2675 |
| C02.E08 | designed | [2,1,1] | ["u32","u32","u32"] / ["designed_read_code","designed_split_code","cumulative_read_code"] | · | E02(有值) → E07(有值) → designed_read(有值) → designed_split(有值) → cumulative_read(有值) | 2591/2694 |
| C02.E09 | fits_codes | true | "bool" / "fits_codes" | · | E02(有值) → E05(有值) → E08(有值) → read_exceeds(有值) → E06(有值) → split_fits(有值) | 2592/2713 |
| C02.E10 | bridge_secondary | — | ["int","bool","bool","bool","bool"] / ["frequency_code","64_bit_flag","133_flag","266_flag","533_flag"] | 守卫 EP | E02(有值) → E03(未访) → frequency(未访) → bit64(未访) → flag133(未访) → flag266(未访) → flag533(未访) | 2593/2732 |
| C02.E11 | cap_bytes | 24 | "int" / "capability_bytes" | · | E02(有值) → E04(有值) → size(有值) | 2594/2751 |
| C02.E12 | cfg_size | 256 | "int" / "configuration_bytes" | · | reached_call(有值) → call(有值) → return(有值) → store(有值) | 2595/2770 |
| C03.E01 | view | "V0" | "view_id" / "identity" | · | selected(有值) | 2597/2562 |
| C03.E02 | layout | "EP" | "layout_tag" / "category" | · | E01(有值) → I(有值) → is_pcix(有值) → H(有值) → header_code(有值) → header_layout(有值) | 2598/2581 |
| C03.E03 | word | 8232 | "u16" / "configuration_word" | · | E02(有值) → W(有值) | 2599/2600 |
| C03.E04 | version | 2 | "int" / "version_code" | · | E02(有值) → E03(有值) → version(有值) | 2600/2619 |
| C03.E05 | read_limit | [2,2048] | ["int","int"] / ["read_code","bytes"] | · | E02(有值) → E03(有值) → selection_code(有值) → quantity(有值) | 2601/2638 |
| C03.E06 | split_limit | [2,3] | ["int","int"] / ["split_code","transactions"] | · | E02(有值) → E03(有值) → selection_code(有值) → quantity(有值) | 2602/2657 |
| C03.E07 | status | 146800640 | "u32" / "configuration_dword" | · | E02(有值) → S(有值) | 2603/2676 |
| C03.E08 | designed | [2,1,2] | ["u32","u32","u32"] / ["designed_read_code","designed_split_code","cumulative_read_code"] | · | E02(有值) → E07(有值) → designed_read(有值) → designed_split(有值) → cumulative_read(有值) | 2604/2695 |
| C03.E09 | fits_codes | false | "bool" / "fits_codes" | · | E02(有值) → E05(有值) → E08(有值) → read_exceeds(有值) → E06(有值) → split_fits(有值) | 2605/2714 |
| C03.E10 | bridge_secondary | — | ["int","bool","bool","bool","bool"] / ["frequency_code","64_bit_flag","133_flag","266_flag","533_flag"] | 守卫 EP | E02(有值) → E03(未访) → frequency(未访) → bit64(未访) → flag133(未访) → flag266(未访) → flag533(未访) | 2606/2733 |
| C03.E11 | cap_bytes | 24 | "int" / "capability_bytes" | · | E02(有值) → E04(有值) → size(有值) | 2607/2752 |
| C03.E12 | cfg_size | 256 | "int" / "configuration_bytes" | · | reached_call(有值) → call(有值) → return(有值) → store(有值) | 2608/2771 |
| C04.E01 | view | "V0" | "view_id" / "identity" | · | selected(有值) | 2610/2563 |
| C04.E02 | layout | "EP" | "layout_tag" / "category" | · | E01(有值) → I(有值) → is_pcix(有值) → H(有值) → header_code(有值) → header_layout(有值) | 2611/2582 |
| C04.E03 | word | 12348 | "u16" / "configuration_word" | · | E02(有值) → W(有值) | 2612/2601 |
| C04.E04 | version | 3 | "int" / "version_code" | · | E02(有值) → E03(有值) → version(有值) | 2613/2620 |
| C04.E05 | read_limit | [3,4096] | ["int","int"] / ["read_code","bytes"] | · | E02(有值) → E03(有值) → selection_code(有值) → quantity(有值) | 2614/2639 |
| C04.E06 | split_limit | [3,4] | ["int","int"] / ["split_code","transactions"] | · | E02(有值) → E03(有值) → selection_code(有值) → quantity(有值) | 2615/2658 |
| C04.E07 | status | 2409671629 | "u32" / "configuration_dword" | · | E02(有值) → S(有值) | 2616/2677 |
| C04.E08 | designed | [1,7,3] | ["u32","u32","u32"] / ["designed_read_code","designed_split_code","cumulative_read_code"] | · | E02(有值) → E07(有值) → designed_read(有值) → designed_split(有值) → cumulative_read(有值) | 2617/2696 |
| C04.E09 | fits_codes | false | "bool" / "fits_codes" | · | E02(有值) → E05(有值) → E08(有值) → read_exceeds(有值) → E06(未访) → split_fits(未访) | 2618/2715 |
| C04.E10 | bridge_secondary | — | ["int","bool","bool","bool","bool"] / ["frequency_code","64_bit_flag","133_flag","266_flag","533_flag"] | 守卫 EP | E02(有值) → E03(未访) → frequency(未访) → bit64(未访) → flag133(未访) → flag266(未访) → flag533(未访) | 2619/2734 |
| C04.E11 | cap_bytes | "UNSPECIFIED" | "size_state" / "capability_size_unspecified" | · | E02(有值) → E04(有值) → size(有值) | 2620/2753 |
| C04.E12 | cfg_size | 256 | "int" / "configuration_bytes" | · | reached_call(有值) → call(有值) → return(有值) → store(有值) | 2621/2772 |
| C05.E01 | view | "V0" | "view_id" / "identity" | · | selected(有值) | 2623/2564 |
| C05.E02 | layout | "EP" | "layout_tag" / "category" | · | E01(有值) → I(有值) → is_pcix(有值) → H(有值) → header_code(有值) → header_layout(有值) | 2624/2583 |
| C05.E03 | word | 67 | "u16" / "configuration_word" | · | E02(有值) → W(有值) | 2625/2602 |
| C05.E04 | version | 0 | "int" / "version_code" | · | E02(有值) → E03(有值) → version(有值) | 2626/2621 |
| C05.E05 | read_limit | [0,512] | ["int","int"] / ["read_code","bytes"] | · | E02(有值) → E03(有值) → selection_code(有值) → quantity(有值) | 2627/2640 |
| C05.E06 | split_limit | [4,8] | ["int","int"] / ["split_code","transactions"] | · | E02(有值) → E03(有值) → selection_code(有值) → quantity(有值) | 2628/2659 |
| C05.E07 | status | 308281344 | "u32" / "configuration_dword" | · | E02(有值) → S(有值) | 2629/2678 |
| C05.E08 | designed | [3,4,4] | ["u32","u32","u32"] / ["designed_read_code","designed_split_code","cumulative_read_code"] | · | E02(有值) → E07(有值) → designed_read(有值) → designed_split(有值) → cumulative_read(有值) | 2630/2697 |
| C05.E09 | fits_codes | true | "bool" / "fits_codes" | · | E02(有值) → E05(有值) → E08(有值) → read_exceeds(有值) → E06(有值) → split_fits(有值) | 2631/2716 |
| C05.E10 | bridge_secondary | — | ["int","bool","bool","bool","bool"] / ["frequency_code","64_bit_flag","133_flag","266_flag","533_flag"] | 守卫 EP | E02(有值) → E03(未访) → frequency(未访) → bit64(未访) → flag133(未访) → flag266(未访) → flag533(未访) | 2632/2735 |
| C05.E11 | cap_bytes | 8 | "int" / "capability_bytes" | · | E02(有值) → E04(有值) → size(有值) | 2633/2754 |
| C05.E12 | cfg_size | 256 | "int" / "configuration_bytes" | · | reached_call(有值) → call(有值) → return(有值) → store(有值) | 2634/2773 |
| C06.E01 | view | "V1" | "view_id" / "identity" | · | selected(有值) | 2636/2565 |
| C06.E02 | layout | "EP" | "layout_tag" / "category" | · | E01(有值) → I(有值) → is_pcix(有值) → H(有值) → header_code(有值) → header_layout(有值) | 2637/2584 |
| C06.E03 | word | 4180 | "u16" / "configuration_word" | · | E02(有值) → W(有值) | 2638/2603 |
| C06.E04 | version | 1 | "int" / "version_code" | · | E02(有值) → E03(有值) → version(有值) | 2639/2622 |
| C06.E05 | read_limit | [1,1024] | ["int","int"] / ["read_code","bytes"] | · | E02(有值) → E03(有值) → selection_code(有值) → quantity(有值) | 2640/2641 |
| C06.E06 | split_limit | [5,12] | ["int","int"] / ["split_code","transactions"] | · | E02(有值) → E03(有值) → selection_code(有值) → quantity(有值) | 2641/2660 |
| C06.E07 | status | 387973120 | "u32" / "configuration_dword" | · | E02(有值) → S(有值) | 2642/2679 |
| C06.E08 | designed | [1,6,5] | ["u32","u32","u32"] / ["designed_read_code","designed_split_code","cumulative_read_code"] | · | E02(有值) → E07(有值) → designed_read(有值) → designed_split(有值) → cumulative_read(有值) | 2643/2698 |
| C06.E09 | fits_codes | true | "bool" / "fits_codes" | · | E02(有值) → E05(有值) → E08(有值) → read_exceeds(有值) → E06(有值) → split_fits(有值) | 2644/2717 |
| C06.E10 | bridge_secondary | — | ["int","bool","bool","bool","bool"] / ["frequency_code","64_bit_flag","133_flag","266_flag","533_flag"] | 守卫 EP | E02(有值) → E03(未访) → frequency(未访) → bit64(未访) → flag133(未访) → flag266(未访) → flag533(未访) | 2645/2736 |
| C06.E11 | cap_bytes | 24 | "int" / "capability_bytes" | · | E02(有值) → E04(有值) → size(有值) | 2646/2755 |
| C06.E12 | cfg_size | 256 | "int" / "configuration_bytes" | · | reached_call(有值) → call(有值) → return(有值) → store(有值) | 2647/2774 |
| C07.E01 | view | "V0" | "view_id" / "identity" | · | selected(有值) | 2649/2566 |
| C07.E02 | layout | "EP" | "layout_tag" / "category" | · | E01(有值) → I(有值) → is_pcix(有值) → H(有值) → header_code(有值) → header_layout(有值) | 2650/2585 |
| C07.E03 | word | 8296 | "u16" / "configuration_word" | · | E02(有值) → W(有值) | 2651/2604 |
| C07.E04 | version | 2 | "int" / "version_code" | · | E02(有值) → E03(有值) → version(有值) | 2652/2623 |
| C07.E05 | read_limit | [2,2048] | ["int","int"] / ["read_code","bytes"] | · | E02(有值) → E03(有值) → selection_code(有值) → quantity(有值) | 2653/2642 |
| C07.E06 | split_limit | [6,16] | ["int","int"] / ["split_code","transactions"] | · | E02(有值) → E03(有值) → selection_code(有值) → quantity(有值) | 2654/2661 |
| C07.E07 | status | 450887680 | "u32" / "configuration_dword" | · | E02(有值) → S(有值) | 2655/2680 |
| C07.E08 | designed | [3,5,6] | ["u32","u32","u32"] / ["designed_read_code","designed_split_code","cumulative_read_code"] | · | E02(有值) → E07(有值) → designed_read(有值) → designed_split(有值) → cumulative_read(有值) | 2656/2699 |
| C07.E09 | fits_codes | false | "bool" / "fits_codes" | · | E02(有值) → E05(有值) → E08(有值) → read_exceeds(有值) → E06(有值) → split_fits(有值) | 2657/2718 |
| C07.E10 | bridge_secondary | — | ["int","bool","bool","bool","bool"] / ["frequency_code","64_bit_flag","133_flag","266_flag","533_flag"] | 守卫 EP | E02(有值) → E03(未访) → frequency(未访) → bit64(未访) → flag133(未访) → flag266(未访) → flag533(未访) | 2658/2737 |
| C07.E11 | cap_bytes | 24 | "int" / "capability_bytes" | · | E02(有值) → E04(有值) → size(有值) | 2659/2756 |
| C07.E12 | cfg_size | 256 | "int" / "configuration_bytes" | · | reached_call(有值) → call(有值) → return(有值) → store(有值) | 2660/2775 |
| C08.E01 | view | "V1" | "view_id" / "identity" | · | selected(有值) | 2662/2567 |
| C08.E02 | layout | "EP" | "layout_tag" / "category" | · | E01(有值) → I(有值) → is_pcix(有值) → H(有值) → header_code(有值) → header_layout(有值) | 2663/2586 |
| C08.E03 | word | 12412 | "u16" / "configuration_word" | · | E02(有值) → W(有值) | 2664/2605 |
| C08.E04 | version | 3 | "int" / "version_code" | · | E02(有值) → E03(有值) → version(有值) | 2665/2624 |
| C08.E05 | read_limit | [3,4096] | ["int","int"] / ["read_code","bytes"] | · | E02(有值) → E03(有值) → selection_code(有值) → quantity(有值) | 2666/2643 |
| C08.E06 | split_limit | [7,32] | ["int","int"] / ["split_code","transactions"] | · | E02(有值) → E03(有值) → selection_code(有值) → quantity(有值) | 2667/2662 |
| C08.E07 | status | 4293923380 | "u32" / "configuration_dword" | · | E02(有值) → S(有值) | 2668/2681 |
| C08.E08 | designed | [3,7,7] | ["u32","u32","u32"] / ["designed_read_code","designed_split_code","cumulative_read_code"] | · | E02(有值) → E07(有值) → designed_read(有值) → designed_split(有值) → cumulative_read(有值) | 2669/2700 |
| C08.E09 | fits_codes | true | "bool" / "fits_codes" | · | E02(有值) → E05(有值) → E08(有值) → read_exceeds(有值) → E06(有值) → split_fits(有值) | 2670/2719 |
| C08.E10 | bridge_secondary | — | ["int","bool","bool","bool","bool"] / ["frequency_code","64_bit_flag","133_flag","266_flag","533_flag"] | 守卫 EP | E02(有值) → E03(未访) → frequency(未访) → bit64(未访) → flag133(未访) → flag266(未访) → flag533(未访) | 2671/2738 |
| C08.E11 | cap_bytes | "UNSPECIFIED" | "size_state" / "capability_size_unspecified" | · | E02(有值) → E04(有值) → size(有值) | 2672/2757 |
| C08.E12 | cfg_size | 256 | "int" / "configuration_bytes" | · | reached_call(有值) → call(有值) → return(有值) → store(有值) | 2673/2776 |
| C09.E01 | view | "V0" | "view_id" / "identity" | · | selected(有值) | 2675/2568 |
| C09.E02 | layout | "BR" | "layout_tag" / "category" | · | E01(有值) → I(有值) → is_pcix(有值) → H(有值) → header_code(有值) → header_layout(有值) | 2676/2587 |
| C09.E03 | word | 0 | "u16" / "configuration_word" | · | E02(有值) → W(有值) | 2677/2606 |
| C09.E04 | version | 0 | "int" / "version_code" | · | E02(有值) → E03(有值) → version(有值) | 2678/2625 |
| C09.E05 | read_limit | — | ["int","int"] / ["read_code","bytes"] | 守卫 BR | E02(有值) → E03(未访) → selection_code(未访) → quantity(未访) | 2679/2644 |
| C09.E06 | split_limit | — | ["int","int"] / ["split_code","transactions"] | 守卫 BR | E02(有值) → E03(未访) → selection_code(未访) → quantity(未访) | 2680/2663 |
| C09.E07 | status | 0 | "u32" / "configuration_dword" | · | E02(有值) → S(有值) | 2681/2682 |
| C09.E08 | designed | — | ["u32","u32","u32"] / ["designed_read_code","designed_split_code","cumulative_read_code"] | 守卫 BR | E02(有值) → E07(未访) → designed_read(未访) → designed_split(未访) → cumulative_read(未访) | 2682/2701 |
| C09.E09 | fits_codes | — | "bool" / "fits_codes" | 守卫 BR | E02(有值) → E05(未访) → E08(未访) → read_exceeds(未访) → E06(未访) → split_fits(未访) | 2683/2720 |
| C09.E10 | bridge_secondary | [0,false,false,false,false] | ["int","bool","bool","bool","bool"] / ["frequency_code","64_bit_flag","133_flag","266_flag","533_flag"] | · | E02(有值) → E03(有值) → frequency(有值) → bit64(有值) → flag133(有值) → flag266(有值) → flag533(有值) | 2684/2739 |
| C09.E11 | cap_bytes | — | "int" / "capability_bytes" | 守卫 BR | E02(有值) → E04(未访) → size(未访) | 2685/2758 |
| C09.E12 | cfg_size | 256 | "int" / "configuration_bytes" | · | reached_call(有值) → call(有值) → return(有值) → store(有值) | 2686/2777 |
| C10.E01 | view | "V1" | "view_id" / "identity" | · | selected(有值) | 2688/2569 |
| C10.E02 | layout | "BR" | "layout_tag" / "category" | · | E01(有值) → I(有值) → is_pcix(有值) → H(有值) → header_code(有值) → header_layout(有值) | 2689/2588 |
| C10.E03 | word | 58307 | "u16" / "configuration_word" | · | E02(有值) → W(有值) | 2690/2607 |
| C10.E04 | version | 2 | "int" / "version_code" | · | E02(有值) → E03(有值) → version(有值) | 2691/2626 |
| C10.E05 | read_limit | — | ["int","int"] / ["read_code","bytes"] | 守卫 BR | E02(有值) → E03(未访) → selection_code(未访) → quantity(未访) | 2692/2645 |
| C10.E06 | split_limit | — | ["int","int"] / ["split_code","transactions"] | 守卫 BR | E02(有值) → E03(未访) → selection_code(未访) → quantity(未访) | 2693/2664 |
| C10.E07 | status | 4294967295 | "u32" / "configuration_dword" | · | E02(有值) → S(有值) | 2694/2683 |
| C10.E08 | designed | — | ["u32","u32","u32"] / ["designed_read_code","designed_split_code","cumulative_read_code"] | 守卫 BR | E02(有值) → E07(未访) → designed_read(未访) → designed_split(未访) → cumulative_read(未访) | 2695/2702 |
| C10.E09 | fits_codes | — | "bool" / "fits_codes" | 守卫 BR | E02(有值) → E05(未访) → E08(未访) → read_exceeds(未访) → E06(未访) → split_fits(未访) | 2696/2721 |
| C10.E10 | bridge_secondary | [15,true,true,true,true] | ["int","bool","bool","bool","bool"] / ["frequency_code","64_bit_flag","133_flag","266_flag","533_flag"] | · | E02(有值) → E03(有值) → frequency(有值) → bit64(有值) → flag133(有值) → flag266(有值) → flag533(有值) | 2697/2740 |
| C10.E11 | cap_bytes | — | "int" / "capability_bytes" | 守卫 BR | E02(有值) → E04(未访) → size(未访) | 2698/2759 |
| C10.E12 | cfg_size | 256 | "int" / "configuration_bytes" | · | reached_call(有值) → call(有值) → return(有值) → store(有值) | 2699/2778 |
| C11.E01 | view | "V0" | "view_id" / "identity" | · | selected(有值) | 2701/2570 |
| C11.E02 | layout | "OTHER_CAP" | "layout_tag" / "category" | · | E01(有值) → I(有值) → is_pcix(有值) → H(未访) → header_code(未访) → header_layout(未访) | 2702/2589 |
| C11.E03 | word | — | "u16" / "configuration_word" | 守卫 OTHER_CAP | E02(有值) → W(未访) | 2703/2608 |
| C11.E04 | version | — | "int" / "version_code" | 守卫 OTHER_CAP | E02(有值) → E03(未访) → version(未访) | 2704/2627 |
| C11.E05 | read_limit | — | ["int","int"] / ["read_code","bytes"] | 守卫 OTHER_CAP | E02(有值) → E03(未访) → selection_code(未访) → quantity(未访) | 2705/2646 |
| C11.E06 | split_limit | — | ["int","int"] / ["split_code","transactions"] | 守卫 OTHER_CAP | E02(有值) → E03(未访) → selection_code(未访) → quantity(未访) | 2706/2665 |
| C11.E07 | status | — | "u32" / "configuration_dword" | 守卫 OTHER_CAP | E02(有值) → S(未访) | 2707/2684 |
| C11.E08 | designed | — | ["u32","u32","u32"] / ["designed_read_code","designed_split_code","cumulative_read_code"] | 守卫 OTHER_CAP | E02(有值) → E07(未访) → designed_read(未访) → designed_split(未访) → cumulative_read(未访) | 2708/2703 |
| C11.E09 | fits_codes | — | "bool" / "fits_codes" | 守卫 OTHER_CAP | E02(有值) → E05(未访) → E08(未访) → read_exceeds(未访) → E06(未访) → split_fits(未访) | 2709/2722 |
| C11.E10 | bridge_secondary | — | ["int","bool","bool","bool","bool"] / ["frequency_code","64_bit_flag","133_flag","266_flag","533_flag"] | 守卫 OTHER_CAP | E02(有值) → E03(未访) → frequency(未访) → bit64(未访) → flag133(未访) → flag266(未访) → flag533(未访) | 2710/2741 |
| C11.E11 | cap_bytes | — | "int" / "capability_bytes" | 守卫 OTHER_CAP | E02(有值) → E04(未访) → size(未访) | 2711/2760 |
| C11.E12 | cfg_size | 256 | "int" / "configuration_bytes" | · | reached_call(有值) → call(有值) → return(有值) → store(有值) | 2712/2779 |
| C12.E01 | view | "V0" | "view_id" / "identity" | · | selected(有值) | 2714/2571 |
| C12.E02 | layout | "OTHER_HEADER" | "layout_tag" / "category" | · | E01(有值) → I(有值) → is_pcix(有值) → H(有值) → header_code(有值) → header_layout(有值) | 2715/2590 |
| C12.E03 | word | — | "u16" / "configuration_word" | 守卫 OTHER_HEADER | E02(有值) → W(未访) | 2716/2609 |
| C12.E04 | version | — | "int" / "version_code" | 守卫 OTHER_HEADER | E02(有值) → E03(未访) → version(未访) | 2717/2628 |
| C12.E05 | read_limit | — | ["int","int"] / ["read_code","bytes"] | 守卫 OTHER_HEADER | E02(有值) → E03(未访) → selection_code(未访) → quantity(未访) | 2718/2647 |
| C12.E06 | split_limit | — | ["int","int"] / ["split_code","transactions"] | 守卫 OTHER_HEADER | E02(有值) → E03(未访) → selection_code(未访) → quantity(未访) | 2719/2666 |
| C12.E07 | status | — | "u32" / "configuration_dword" | 守卫 OTHER_HEADER | E02(有值) → S(未访) | 2720/2685 |
| C12.E08 | designed | — | ["u32","u32","u32"] / ["designed_read_code","designed_split_code","cumulative_read_code"] | 守卫 OTHER_HEADER | E02(有值) → E07(未访) → designed_read(未访) → designed_split(未访) → cumulative_read(未访) | 2721/2704 |
| C12.E09 | fits_codes | — | "bool" / "fits_codes" | 守卫 OTHER_HEADER | E02(有值) → E05(未访) → E08(未访) → read_exceeds(未访) → E06(未访) → split_fits(未访) | 2722/2723 |
| C12.E10 | bridge_secondary | — | ["int","bool","bool","bool","bool"] / ["frequency_code","64_bit_flag","133_flag","266_flag","533_flag"] | 守卫 OTHER_HEADER | E02(有值) → E03(未访) → frequency(未访) → bit64(未访) → flag133(未访) → flag266(未访) → flag533(未访) | 2723/2742 |
| C12.E11 | cap_bytes | — | "int" / "capability_bytes" | 守卫 OTHER_HEADER | E02(有值) → E04(未访) → size(未访) | 2724/2761 |
| C12.E12 | cfg_size | 256 | "int" / "configuration_bytes" | · | reached_call(有值) → call(有值) → return(有值) → store(有值) | 2725/2780 |
| C13.E01 | view | "V1" | "view_id" / "identity" | · | selected(有值) | 2727/2572 |
| C13.E02 | layout | — | "layout_tag" / "category" | E02.I | E01(有值) → I(访空) → is_pcix(未访) → H(未访) → header_code(未访) → header_layout(未访) | 2728/2591 |
| C13.E03 | word | — | "u16" / "configuration_word" | E02.I | E02(访空) → W(未访) | 2729/2610 |
| C13.E04 | version | — | "int" / "version_code" | E02.I | E02(访空) → E03(未访) → version(未访) | 2730/2629 |
| C13.E05 | read_limit | — | ["int","int"] / ["read_code","bytes"] | E02.I | E02(访空) → E03(未访) → selection_code(未访) → quantity(未访) | 2731/2648 |
| C13.E06 | split_limit | — | ["int","int"] / ["split_code","transactions"] | E02.I | E02(访空) → E03(未访) → selection_code(未访) → quantity(未访) | 2732/2667 |
| C13.E07 | status | — | "u32" / "configuration_dword" | E02.I | E02(访空) → S(未访) | 2733/2686 |
| C13.E08 | designed | — | ["u32","u32","u32"] / ["designed_read_code","designed_split_code","cumulative_read_code"] | E02.I | E02(访空) → E07(未访) → designed_read(未访) → designed_split(未访) → cumulative_read(未访) | 2734/2705 |
| C13.E09 | fits_codes | — | "bool" / "fits_codes" | E02.I | E02(访空) → E05(未访) → E08(未访) → read_exceeds(未访) → E06(未访) → split_fits(未访) | 2735/2724 |
| C13.E10 | bridge_secondary | — | ["int","bool","bool","bool","bool"] / ["frequency_code","64_bit_flag","133_flag","266_flag","533_flag"] | E02.I | E02(访空) → E03(未访) → frequency(未访) → bit64(未访) → flag133(未访) → flag266(未访) → flag533(未访) | 2736/2743 |
| C13.E11 | cap_bytes | — | "int" / "capability_bytes" | E02.I | E02(访空) → E04(未访) → size(未访) | 2737/2762 |
| C13.E12 | cfg_size | 256 | "int" / "configuration_bytes" | · | reached_call(有值) → call(有值) → return(有值) → store(有值) | 2738/2781 |
| C14.E01 | view | "V0" | "view_id" / "identity" | · | selected(有值) | 2740/2573 |
| C14.E02 | layout | — | "layout_tag" / "category" | E02.H | E01(有值) → I(有值) → is_pcix(有值) → H(访空) → header_code(未访) → header_layout(未访) | 2741/2592 |
| C14.E03 | word | — | "u16" / "configuration_word" | E02.H | E02(访空) → W(未访) | 2742/2611 |
| C14.E04 | version | — | "int" / "version_code" | E02.H | E02(访空) → E03(未访) → version(未访) | 2743/2630 |
| C14.E05 | read_limit | — | ["int","int"] / ["read_code","bytes"] | E02.H | E02(访空) → E03(未访) → selection_code(未访) → quantity(未访) | 2744/2649 |
| C14.E06 | split_limit | — | ["int","int"] / ["split_code","transactions"] | E02.H | E02(访空) → E03(未访) → selection_code(未访) → quantity(未访) | 2745/2668 |
| C14.E07 | status | — | "u32" / "configuration_dword" | E02.H | E02(访空) → S(未访) | 2746/2687 |
| C14.E08 | designed | — | ["u32","u32","u32"] / ["designed_read_code","designed_split_code","cumulative_read_code"] | E02.H | E02(访空) → E07(未访) → designed_read(未访) → designed_split(未访) → cumulative_read(未访) | 2747/2706 |
| C14.E09 | fits_codes | — | "bool" / "fits_codes" | E02.H | E02(访空) → E05(未访) → E08(未访) → read_exceeds(未访) → E06(未访) → split_fits(未访) | 2748/2725 |
| C14.E10 | bridge_secondary | — | ["int","bool","bool","bool","bool"] / ["frequency_code","64_bit_flag","133_flag","266_flag","533_flag"] | E02.H | E02(访空) → E03(未访) → frequency(未访) → bit64(未访) → flag133(未访) → flag266(未访) → flag533(未访) | 2749/2744 |
| C14.E11 | cap_bytes | — | "int" / "capability_bytes" | E02.H | E02(访空) → E04(未访) → size(未访) | 2750/2763 |
| C14.E12 | cfg_size | 256 | "int" / "configuration_bytes" | · | reached_call(有值) → call(有值) → return(有值) → store(有值) | 2751/2782 |
| C15.E01 | view | "V0" | "view_id" / "identity" | · | selected(有值) | 2753/2574 |
| C15.E02 | layout | "EP" | "layout_tag" / "category" | · | E01(有值) → I(有值) → is_pcix(有值) → H(有值) → header_code(有值) → header_layout(有值) | 2754/2593 |
| C15.E03 | word | — | "u16" / "configuration_word" | E03.W | E02(有值) → W(访空) | 2755/2612 |
| C15.E04 | version | — | "int" / "version_code" | E03.W | E02(有值) → E03(访空) → version(未访) | 2756/2631 |
| C15.E05 | read_limit | — | ["int","int"] / ["read_code","bytes"] | E03.W | E02(有值) → E03(访空) → selection_code(未访) → quantity(未访) | 2757/2650 |
| C15.E06 | split_limit | — | ["int","int"] / ["split_code","transactions"] | E03.W | E02(有值) → E03(访空) → selection_code(未访) → quantity(未访) | 2758/2669 |
| C15.E07 | status | 534773760 | "u32" / "configuration_dword" | · | E02(有值) → S(有值) | 2759/2688 |
| C15.E08 | designed | [3,7,7] | ["u32","u32","u32"] / ["designed_read_code","designed_split_code","cumulative_read_code"] | · | E02(有值) → E07(有值) → designed_read(有值) → designed_split(有值) → cumulative_read(有值) | 2760/2707 |
| C15.E09 | fits_codes | — | "bool" / "fits_codes" | E03.W | E02(有值) → E05(访空) → E08(未访) → read_exceeds(未访) → E06(未访) → split_fits(未访) | 2761/2726 |
| C15.E10 | bridge_secondary | — | ["int","bool","bool","bool","bool"] / ["frequency_code","64_bit_flag","133_flag","266_flag","533_flag"] | 守卫 EP | E02(有值) → E03(未访) → frequency(未访) → bit64(未访) → flag133(未访) → flag266(未访) → flag533(未访) | 2762/2745 |
| C15.E11 | cap_bytes | — | "int" / "capability_bytes" | E03.W | E02(有值) → E04(访空) → size(未访) | 2763/2764 |
| C15.E12 | cfg_size | 256 | "int" / "configuration_bytes" | · | reached_call(有值) → call(有值) → return(有值) → store(有值) | 2764/2783 |
| C16.E01 | view | "V1" | "view_id" / "identity" | · | selected(有值) | 2766/2575 |
| C16.E02 | layout | "EP" | "layout_tag" / "category" | · | E01(有值) → I(有值) → is_pcix(有值) → H(有值) → header_code(有值) → header_layout(有值) | 2767/2594 |
| C16.E03 | word | 4168 | "u16" / "configuration_word" | · | E02(有值) → W(有值) | 2768/2613 |
| C16.E04 | version | 1 | "int" / "version_code" | · | E02(有值) → E03(有值) → version(有值) | 2769/2632 |
| C16.E05 | read_limit | [2,2048] | ["int","int"] / ["read_code","bytes"] | · | E02(有值) → E03(有值) → selection_code(有值) → quantity(有值) | 2770/2651 |
| C16.E06 | split_limit | [4,8] | ["int","int"] / ["split_code","transactions"] | · | E02(有值) → E03(有值) → selection_code(有值) → quantity(有值) | 2771/2670 |
| C16.E07 | status | — | "u32" / "configuration_dword" | E07.S | E02(有值) → S(访空) | 2772/2689 |
| C16.E08 | designed | — | ["u32","u32","u32"] / ["designed_read_code","designed_split_code","cumulative_read_code"] | E07.S | E02(有值) → E07(访空) → designed_read(未访) → designed_split(未访) → cumulative_read(未访) | 2773/2708 |
| C16.E09 | fits_codes | — | "bool" / "fits_codes" | E07.S | E02(有值) → E05(有值) → E08(访空) → read_exceeds(未访) → E06(未访) → split_fits(未访) | 2774/2727 |
| C16.E10 | bridge_secondary | — | ["int","bool","bool","bool","bool"] / ["frequency_code","64_bit_flag","133_flag","266_flag","533_flag"] | 守卫 EP | E02(有值) → E03(未访) → frequency(未访) → bit64(未访) → flag133(未访) → flag266(未访) → flag533(未访) | 2775/2746 |
| C16.E11 | cap_bytes | 24 | "int" / "capability_bytes" | · | E02(有值) → E04(有值) → size(有值) | 2776/2765 |
| C16.E12 | cfg_size | 256 | "int" / "configuration_bytes" | · | reached_call(有值) → call(有值) → return(有值) → store(有值) | 2777/2784 |
| C17.E01 | view | "V0" | "view_id" / "identity" | · | selected(有值) | 2779/2576 |
| C17.E02 | layout | "BR" | "layout_tag" / "category" | · | E01(有值) → I(有值) → is_pcix(有值) → H(有值) → header_code(有值) → header_layout(有值) | 2780/2595 |
| C17.E03 | word | — | "u16" / "configuration_word" | E03.W | E02(有值) → W(访空) | 2781/2614 |
| C17.E04 | version | — | "int" / "version_code" | E03.W | E02(有值) → E03(访空) → version(未访) | 2782/2633 |
| C17.E05 | read_limit | — | ["int","int"] / ["read_code","bytes"] | 守卫 BR | E02(有值) → E03(未访) → selection_code(未访) → quantity(未访) | 2783/2652 |
| C17.E06 | split_limit | — | ["int","int"] / ["split_code","transactions"] | 守卫 BR | E02(有值) → E03(未访) → selection_code(未访) → quantity(未访) | 2784/2671 |
| C17.E07 | status | 4660 | "u32" / "configuration_dword" | · | E02(有值) → S(有值) | 2785/2690 |
| C17.E08 | designed | — | ["u32","u32","u32"] / ["designed_read_code","designed_split_code","cumulative_read_code"] | 守卫 BR | E02(有值) → E07(未访) → designed_read(未访) → designed_split(未访) → cumulative_read(未访) | 2786/2709 |
| C17.E09 | fits_codes | — | "bool" / "fits_codes" | 守卫 BR | E02(有值) → E05(未访) → E08(未访) → read_exceeds(未访) → E06(未访) → split_fits(未访) | 2787/2728 |
| C17.E10 | bridge_secondary | — | ["int","bool","bool","bool","bool"] / ["frequency_code","64_bit_flag","133_flag","266_flag","533_flag"] | E03.W | E02(有值) → E03(访空) → frequency(未访) → bit64(未访) → flag133(未访) → flag266(未访) → flag533(未访) | 2788/2747 |
| C17.E11 | cap_bytes | — | "int" / "capability_bytes" | 守卫 BR | E02(有值) → E04(未访) → size(未访) | 2789/2766 |
| C17.E12 | cfg_size | 256 | "int" / "configuration_bytes" | · | reached_call(有值) → call(有值) → return(有值) → store(有值) | 2790/2785 |
| C18.E01 | view | "V1" | "view_id" / "identity" | · | selected(有值) | 2792/2577 |
| C18.E02 | layout | "BR" | "layout_tag" / "category" | · | E01(有值) → I(有值) → is_pcix(有值) → H(有值) → header_code(有值) → header_layout(有值) | 2793/2596 |
| C18.E03 | word | 4226 | "u16" / "configuration_word" | · | E02(有值) → W(有值) | 2794/2615 |
| C18.E04 | version | 1 | "int" / "version_code" | · | E02(有值) → E03(有值) → version(有值) | 2795/2634 |
| C18.E05 | read_limit | — | ["int","int"] / ["read_code","bytes"] | 守卫 BR | E02(有值) → E03(未访) → selection_code(未访) → quantity(未访) | 2796/2653 |
| C18.E06 | split_limit | — | ["int","int"] / ["split_code","transactions"] | 守卫 BR | E02(有值) → E03(未访) → selection_code(未访) → quantity(未访) | 2797/2672 |
| C18.E07 | status | — | "u32" / "configuration_dword" | E07.S | E02(有值) → S(访空) | 2798/2691 |
| C18.E08 | designed | — | ["u32","u32","u32"] / ["designed_read_code","designed_split_code","cumulative_read_code"] | 守卫 BR | E02(有值) → E07(未访) → designed_read(未访) → designed_split(未访) → cumulative_read(未访) | 2799/2710 |
| C18.E09 | fits_codes | — | "bool" / "fits_codes" | 守卫 BR | E02(有值) → E05(未访) → E08(未访) → read_exceeds(未访) → E06(未访) → split_fits(未访) | 2800/2729 |
| C18.E10 | bridge_secondary | [2,false,true,false,false] | ["int","bool","bool","bool","bool"] / ["frequency_code","64_bit_flag","133_flag","266_flag","533_flag"] | · | E02(有值) → E03(有值) → frequency(有值) → bit64(有值) → flag133(有值) → flag266(有值) → flag533(有值) | 2801/2748 |
| C18.E11 | cap_bytes | — | "int" / "capability_bytes" | 守卫 BR | E02(有值) → E04(未访) → size(未访) | 2802/2767 |
| C18.E12 | cfg_size | 256 | "int" / "configuration_bytes" | · | reached_call(有值) → call(有值) → return(有值) → store(有值) | 2803/2786 |

## 本件取样

四案 C04/C10/C13/C15，双图重开 96 格，50 有值，46 空，50 个结果事件。

~~~yaml
stage: T
read_sha256_short12: 82c052f35936
scope:
- C04
- C10
- C13
- C15
totals:
- 96
- 50
- 46
- 50
graph_identity:
  A:
  - 316413
  - 2804
  - 0
  - 0
  - d18be833abaf
  B:
  - 388310
  - 2787
  - 0
  - 0
  - 13ee5f4d0ec6
~~~

### T 点样

~~~yaml
T_signed_sample_cells:
  "A.C04.E01": {"origin":{"key":"/cells/C04/E01","line":{"lines":[2610,2610],"byte_range":[92001,92525],"five":[524,1,0,0,"4ac86666ba58"]},"payload":{"lines":[2610,2610],"byte_range":[92010,92524],"five":[514,0,0,0,"d625250a2949"]},"decoded_short12":"0ed6c94c7086"},"definition":{"key":"/edges/E01","line":{"lines":[2538,2538],"byte_range":[34584,35044],"five":[460,1,0,0,"d8bc70aed264"]},"payload":{"lines":[2538,2538],"byte_range":[34593,35043],"five":[450,0,0,0,"78e7eb807fd3"]},"decoded_short12":"d8bbcc0fe90f"},"input":{"key":"/inputs/C04/selected","line":{"lines":[2554,2554],"byte_range":[43317,43612],"five":[295,1,0,0,"5329adeca6bc"]},"payload":{"lines":[2554,2554],"byte_range":[43326,43611],"five":[285,0,0,0,"2e0d93296d5d"]},"decoded_short12":"0230b8421c12"},"fields":{"output":"V0","type":"view_id","unit":"identity","view":"V0","cause":null,"order":[[1,"selected","GOT","/inputs/C04/selected","V0"]],"events":[{"event":"RESULT","tail":"case","head":"view","value":"V0","type":"view_id","unit":"identity"}]}}
  "B.C04.E01": {"origin":{"key":"edge[E01].case_C04","line":{"lines":[2563,2563],"byte_range":[51546,52209],"five":[663,1,0,0,"ff134e299091"]},"payload":{"lines":[2563,2563],"byte_range":[51559,52207],"five":[648,0,0,0,"26a567231758"]},"decoded_short12":"5f66167611e4"},"definition":{"key":"edge[E01].definition","line":{"lines":[2559,2559],"byte_range":[48988,49557],"five":[569,1,0,0,"21b41593abf6"]},"payload":{"lines":[2559,2559],"byte_range":[49025,49555],"five":[530,0,0,0,"240e3645aceb"]},"decoded_short12":"51bbc6668c35"},"input":{"key":"graph.input_C04.selected","line":{"lines":[2544,2544],"byte_range":[43848,44205],"five":[357,1,0,0,"25e1d477e6b0"]},"payload":{"lines":[2544,2544],"byte_range":[43867,44202],"five":[335,0,0,0,"0a5caee55dba"]},"decoded_short12":"0230b8421c12"},"fields":{"output":"V0","type":"view_id","unit":"identity","view":"V0","cause":null,"order":[[1,"selected","GOT","graph.input_C04.selected","V0"]],"events":[{"event":"RESULT","tail":"case","head":"view","value":"V0","type":"view_id","unit":"identity"}]}}
  "A.C04.E02": {"origin":{"key":"/cells/C04/E02","line":{"lines":[2611,2611],"byte_range":[92525,94167],"five":[1642,1,0,0,"aea92baf97e5"]},"payload":{"lines":[2611,2611],"byte_range":[92534,94166],"five":[1632,0,0,0,"b574f71755d1"]},"decoded_short12":"09f20065ee06"},"definition":{"key":"/edges/E02","line":{"lines":[2539,2539],"byte_range":[35044,35806],"five":[762,1,0,0,"c6e50a68fa2e"]},"payload":{"lines":[2539,2539],"byte_range":[35053,35805],"five":[752,0,0,0,"e6b259150baf"]},"decoded_short12":"c993da00395a"},"input":{"key":"/inputs/C04/selected","line":{"lines":[2554,2554],"byte_range":[43317,43612],"five":[295,1,0,0,"5329adeca6bc"]},"payload":{"lines":[2554,2554],"byte_range":[43326,43611],"five":[285,0,0,0,"2e0d93296d5d"]},"decoded_short12":"0230b8421c12"},"fields":{"output":"EP","type":"layout_tag","unit":"category","view":"V0","cause":null,"order":[[1,"E01","GOT","/cells/C04/E01","V0"],[2,"I","GOT","/inputs/C04/views/V0/I",7],[3,"is_pcix","GOT","/edges/E02#is_pcix",true],[4,"H","GOT","/inputs/C04/views/V0/H",128],[5,"header_code","GOT","/edges/E02#header_code",0],[6,"header_layout","GOT","/edges/E02#header_layout","EP"]],"events":[{"event":"RESULT","tail":"view","head":"layout","value":"EP","type":"layout_tag","unit":"category"}]}}
  "B.C04.E02": {"origin":{"key":"edge[E02].case_C04","line":{"lines":[2582,2582],"byte_range":[68454,70463],"five":[2009,1,0,0,"e009ce11d1d9"]},"payload":{"lines":[2582,2582],"byte_range":[68467,70461],"five":[1994,0,0,0,"e4f51a248ea7"]},"decoded_short12":"e2bae49b3ebb"},"definition":{"key":"edge[E02].definition","line":{"lines":[2578,2578],"byte_range":[61492,62431],"five":[939,1,0,0,"5cbe2f2e6f4e"]},"payload":{"lines":[2578,2578],"byte_range":[61531,62429],"five":[898,0,0,0,"58a371e31315"]},"decoded_short12":"7a050f80f605"},"input":{"key":"graph.input_C04.selected","line":{"lines":[2544,2544],"byte_range":[43848,44205],"five":[357,1,0,0,"25e1d477e6b0"]},"payload":{"lines":[2544,2544],"byte_range":[43867,44202],"five":[335,0,0,0,"0a5caee55dba"]},"decoded_short12":"0230b8421c12"},"fields":{"output":"EP","type":"layout_tag","unit":"category","view":"V0","cause":null,"order":[[1,"E01","GOT","edge[E01].case_C04","V0"],[2,"I","GOT","graph.input_C04.views.V0.I",7],[3,"is_pcix","GOT","edge[E02].definition#is_pcix",true],[4,"H","GOT","graph.input_C04.views.V0.H",128],[5,"header_code","GOT","edge[E02].definition#header_code",0],[6,"header_layout","GOT","edge[E02].definition#header_layout","EP"]],"events":[{"event":"RESULT","tail":"view","head":"layout","value":"EP","type":"layout_tag","unit":"category"}]}}
  "A.C04.E03": {"origin":{"key":"/cells/C04/E03","line":{"lines":[2612,2612],"byte_range":[94167,94882],"five":[715,1,0,0,"34e7937effe7"]},"payload":{"lines":[2612,2612],"byte_range":[94176,94881],"five":[705,0,0,0,"74c525271bb7"]},"decoded_short12":"c481487a0af4"},"definition":{"key":"/edges/E03","line":{"lines":[2540,2540],"byte_range":[35806,36378],"five":[572,1,0,0,"3bfc38e266bb"]},"payload":{"lines":[2540,2540],"byte_range":[35815,36377],"five":[562,0,0,0,"db031d655a8a"]},"decoded_short12":"9f3047c3fb70"},"input":{"key":"/inputs/C04/selected","line":{"lines":[2554,2554],"byte_range":[43317,43612],"five":[295,1,0,0,"5329adeca6bc"]},"payload":{"lines":[2554,2554],"byte_range":[43326,43611],"five":[285,0,0,0,"2e0d93296d5d"]},"decoded_short12":"0230b8421c12"},"fields":{"output":12348,"type":"u16","unit":"configuration_word","view":"V0","cause":null,"order":[[1,"E02","GOT","/cells/C04/E02","EP"],[2,"W","GOT","/inputs/C04/views/V0/W",12348]],"events":[{"event":"RESULT","tail":"layout","head":"word","value":12348,"type":"u16","unit":"configuration_word"}]}}
  "B.C04.E03": {"origin":{"key":"edge[E03].case_C04","line":{"lines":[2601,2601],"byte_range":[102084,102978],"five":[894,1,0,0,"7e977fdd3fa4"]},"payload":{"lines":[2601,2601],"byte_range":[102097,102976],"five":[879,0,0,0,"39d87c29ba88"]},"decoded_short12":"6f43f53ccbec"},"definition":{"key":"edge[E03].definition","line":{"lines":[2597,2597],"byte_range":[98709,99420],"five":[711,1,0,0,"8a2a20854763"]},"payload":{"lines":[2597,2597],"byte_range":[98748,99418],"five":[670,0,0,0,"93c258f50540"]},"decoded_short12":"8464ffcd3b26"},"input":{"key":"graph.input_C04.selected","line":{"lines":[2544,2544],"byte_range":[43848,44205],"five":[357,1,0,0,"25e1d477e6b0"]},"payload":{"lines":[2544,2544],"byte_range":[43867,44202],"five":[335,0,0,0,"0a5caee55dba"]},"decoded_short12":"0230b8421c12"},"fields":{"output":12348,"type":"u16","unit":"configuration_word","view":"V0","cause":null,"order":[[1,"E02","GOT","edge[E02].case_C04","EP"],[2,"W","GOT","graph.input_C04.views.V0.W",12348]],"events":[{"event":"RESULT","tail":"layout","head":"word","value":12348,"type":"u16","unit":"configuration_word"}]}}
  "A.C04.E04": {"origin":{"key":"/cells/C04/E04","line":{"lines":[2613,2613],"byte_range":[94882,95825],"five":[943,1,0,0,"cbdcab0001e6"]},"payload":{"lines":[2613,2613],"byte_range":[94891,95824],"five":[933,0,0,0,"1440f0ba24cc"]},"decoded_short12":"87251af3b930"},"definition":{"key":"/edges/E04","line":{"lines":[2541,2541],"byte_range":[36378,36952],"five":[574,1,0,0,"945d198935dc"]},"payload":{"lines":[2541,2541],"byte_range":[36387,36951],"five":[564,0,0,0,"8e6bcf6c1d80"]},"decoded_short12":"6c79002a0e69"},"input":{"key":"/inputs/C04/selected","line":{"lines":[2554,2554],"byte_range":[43317,43612],"five":[295,1,0,0,"5329adeca6bc"]},"payload":{"lines":[2554,2554],"byte_range":[43326,43611],"five":[285,0,0,0,"2e0d93296d5d"]},"decoded_short12":"0230b8421c12"},"fields":{"output":3,"type":"int","unit":"version_code","view":"V0","cause":null,"order":[[1,"E02","GOT","/cells/C04/E02","EP"],[2,"E03","GOT","/cells/C04/E03",12348],[3,"version","GOT","/edges/E04#version",3]],"events":[{"event":"RESULT","tail":"word","head":"version","value":3,"type":"int","unit":"version_code"}]}}
  "B.C04.E04": {"origin":{"key":"edge[E04].case_C04","line":{"lines":[2620,2620],"byte_range":[119759,120930],"five":[1171,1,0,0,"00abe1edcb55"]},"payload":{"lines":[2620,2620],"byte_range":[119772,120928],"five":[1156,0,0,0,"4fff6f93c822"]},"decoded_short12":"763d6d58e7c9"},"definition":{"key":"edge[E04].definition","line":{"lines":[2616,2616],"byte_range":[115542,116252],"five":[710,1,0,0,"b99e159682e3"]},"payload":{"lines":[2616,2616],"byte_range":[115582,116250],"five":[668,0,0,0,"d85c4a666d1e"]},"decoded_short12":"866b30986a7c"},"input":{"key":"graph.input_C04.selected","line":{"lines":[2544,2544],"byte_range":[43848,44205],"five":[357,1,0,0,"25e1d477e6b0"]},"payload":{"lines":[2544,2544],"byte_range":[43867,44202],"five":[335,0,0,0,"0a5caee55dba"]},"decoded_short12":"0230b8421c12"},"fields":{"output":3,"type":"int","unit":"version_code","view":"V0","cause":null,"order":[[1,"E02","GOT","edge[E02].case_C04","EP"],[2,"E03","GOT","edge[E03].case_C04",12348],[3,"version","GOT","edge[E04].definition#version",3]],"events":[{"event":"RESULT","tail":"word","head":"version","value":3,"type":"int","unit":"version_code"}]}}
  "A.C04.E05": {"origin":{"key":"/cells/C04/E05","line":{"lines":[2614,2614],"byte_range":[95825,97094],"five":[1269,1,0,0,"5c449058d5f3"]},"payload":{"lines":[2614,2614],"byte_range":[95834,97093],"five":[1259,0,0,0,"f02da1109327"]},"decoded_short12":"f21b2bde7d7d"},"definition":{"key":"/edges/E05","line":{"lines":[2542,2542],"byte_range":[36952,37560],"five":[608,1,0,0,"a4254534a160"]},"payload":{"lines":[2542,2542],"byte_range":[36961,37559],"five":[598,0,0,0,"9d200fcd9f46"]},"decoded_short12":"30fc548d0e1b"},"input":{"key":"/inputs/C04/selected","line":{"lines":[2554,2554],"byte_range":[43317,43612],"five":[295,1,0,0,"5329adeca6bc"]},"payload":{"lines":[2554,2554],"byte_range":[43326,43611],"five":[285,0,0,0,"2e0d93296d5d"]},"decoded_short12":"0230b8421c12"},"fields":{"output":[3,4096],"type":["int","int"],"unit":["read_code","bytes"],"view":"V0","cause":null,"order":[[1,"E02","GOT","/cells/C04/E02","EP"],[2,"E03","GOT","/cells/C04/E03",12348],[3,"selection_code","GOT","/edges/E05#selection_code",3],[4,"quantity","GOT","/edges/E05#quantity",4096]],"events":[{"event":"RESULT","tail":"word","head":"read_limit","value":[3,4096],"type":["int","int"],"unit":["read_code","bytes"]}]}}
  "B.C04.E05": {"origin":{"key":"edge[E05].case_C04","line":{"lines":[2639,2639],"byte_range":[142943,144484],"five":[1541,1,0,0,"58c30f6048e8"]},"payload":{"lines":[2639,2639],"byte_range":[142956,144482],"five":[1526,0,0,0,"e96ae7ac4488"]},"decoded_short12":"f9e762f2dd37"},"definition":{"key":"edge[E05].definition","line":{"lines":[2635,2635],"byte_range":[137572,138329],"five":[757,1,0,0,"a2beb854a7f9"]},"payload":{"lines":[2635,2635],"byte_range":[137615,138327],"five":[712,0,0,0,"1c854f65e456"]},"decoded_short12":"248d6cb6bb29"},"input":{"key":"graph.input_C04.selected","line":{"lines":[2544,2544],"byte_range":[43848,44205],"five":[357,1,0,0,"25e1d477e6b0"]},"payload":{"lines":[2544,2544],"byte_range":[43867,44202],"five":[335,0,0,0,"0a5caee55dba"]},"decoded_short12":"0230b8421c12"},"fields":{"output":[3,4096],"type":["int","int"],"unit":["read_code","bytes"],"view":"V0","cause":null,"order":[[1,"E02","GOT","edge[E02].case_C04","EP"],[2,"E03","GOT","edge[E03].case_C04",12348],[3,"selection_code","GOT","edge[E05].definition#selection_code",3],[4,"quantity","GOT","edge[E05].definition#quantity",4096]],"events":[{"event":"RESULT","tail":"word","head":"read_limit","value":[3,4096],"type":["int","int"],"unit":["read_code","bytes"]}]}}
  "A.C04.E06": {"origin":{"key":"/cells/C04/E06","line":{"lines":[2615,2615],"byte_range":[97094,98385],"five":[1291,1,0,0,"d97207147154"]},"payload":{"lines":[2615,2615],"byte_range":[97103,98384],"five":[1281,0,0,0,"11c4d9fa5ad3"]},"decoded_short12":"81e974e46731"},"definition":{"key":"/edges/E06","line":{"lines":[2543,2543],"byte_range":[37560,38221],"five":[661,1,0,0,"15afa0c564fd"]},"payload":{"lines":[2543,2543],"byte_range":[37569,38220],"five":[651,0,0,0,"45f36f6da13e"]},"decoded_short12":"350d280bfef9"},"input":{"key":"/inputs/C04/selected","line":{"lines":[2554,2554],"byte_range":[43317,43612],"five":[295,1,0,0,"5329adeca6bc"]},"payload":{"lines":[2554,2554],"byte_range":[43326,43611],"five":[285,0,0,0,"2e0d93296d5d"]},"decoded_short12":"0230b8421c12"},"fields":{"output":[3,4],"type":["int","int"],"unit":["split_code","transactions"],"view":"V0","cause":null,"order":[[1,"E02","GOT","/cells/C04/E02","EP"],[2,"E03","GOT","/cells/C04/E03",12348],[3,"selection_code","GOT","/edges/E06#selection_code",3],[4,"quantity","GOT","/edges/E06#quantity",4]],"events":[{"event":"RESULT","tail":"word","head":"split_limit","value":[3,4],"type":["int","int"],"unit":["split_code","transactions"]}]}}
  "B.C04.E06": {"origin":{"key":"edge[E06].case_C04","line":{"lines":[2658,2658],"byte_range":[171843,173406],"five":[1563,1,0,0,"88d7651794aa"]},"payload":{"lines":[2658,2658],"byte_range":[171856,173404],"five":[1548,0,0,0,"8ed512f21ff3"]},"decoded_short12":"a0c8ec0e6a7e"},"definition":{"key":"edge[E06].definition","line":{"lines":[2654,2654],"byte_range":[166341,167160],"five":[819,1,0,0,"fe888d80a671"]},"payload":{"lines":[2654,2654],"byte_range":[166385,167158],"five":[773,0,0,0,"a42185ef341d"]},"decoded_short12":"b668fbb06567"},"input":{"key":"graph.input_C04.selected","line":{"lines":[2544,2544],"byte_range":[43848,44205],"five":[357,1,0,0,"25e1d477e6b0"]},"payload":{"lines":[2544,2544],"byte_range":[43867,44202],"five":[335,0,0,0,"0a5caee55dba"]},"decoded_short12":"0230b8421c12"},"fields":{"output":[3,4],"type":["int","int"],"unit":["split_code","transactions"],"view":"V0","cause":null,"order":[[1,"E02","GOT","edge[E02].case_C04","EP"],[2,"E03","GOT","edge[E03].case_C04",12348],[3,"selection_code","GOT","edge[E06].definition#selection_code",3],[4,"quantity","GOT","edge[E06].definition#quantity",4]],"events":[{"event":"RESULT","tail":"word","head":"split_limit","value":[3,4],"type":["int","int"],"unit":["split_code","transactions"]}]}}
  "A.C04.E07": {"origin":{"key":"/cells/C04/E07","line":{"lines":[2616,2616],"byte_range":[98385,99125],"five":[740,1,0,0,"5f3bce4e18ea"]},"payload":{"lines":[2616,2616],"byte_range":[98394,99124],"five":[730,0,0,0,"466f12064330"]},"decoded_short12":"881fe7838286"},"definition":{"key":"/edges/E07","line":{"lines":[2544,2544],"byte_range":[38221,38812],"five":[591,1,0,0,"fd1b8bd7bfbf"]},"payload":{"lines":[2544,2544],"byte_range":[38230,38811],"five":[581,0,0,0,"5c16864d81b7"]},"decoded_short12":"a16933520a7b"},"input":{"key":"/inputs/C04/selected","line":{"lines":[2554,2554],"byte_range":[43317,43612],"five":[295,1,0,0,"5329adeca6bc"]},"payload":{"lines":[2554,2554],"byte_range":[43326,43611],"five":[285,0,0,0,"2e0d93296d5d"]},"decoded_short12":"0230b8421c12"},"fields":{"output":2409671629,"type":"u32","unit":"configuration_dword","view":"V0","cause":null,"order":[[1,"E02","GOT","/cells/C04/E02","EP"],[2,"S","GOT","/inputs/C04/views/V0/S",2409671629]],"events":[{"event":"RESULT","tail":"layout","head":"status","value":2409671629,"type":"u32","unit":"configuration_dword"}]}}
  "B.C04.E07": {"origin":{"key":"edge[E07].case_C04","line":{"lines":[2677,2677],"byte_range":[199330,200249],"five":[919,1,0,0,"9e1b1f682329"]},"payload":{"lines":[2677,2677],"byte_range":[199343,200247],"five":[904,0,0,0,"b4153bb6061a"]},"decoded_short12":"339d4f962698"},"definition":{"key":"edge[E07].definition","line":{"lines":[2673,2673],"byte_range":[195871,196603],"five":[732,1,0,0,"a7c95de83ae0"]},"payload":{"lines":[2673,2673],"byte_range":[195912,196601],"five":[689,0,0,0,"654bc9fa1da4"]},"decoded_short12":"340eee4c815b"},"input":{"key":"graph.input_C04.selected","line":{"lines":[2544,2544],"byte_range":[43848,44205],"five":[357,1,0,0,"25e1d477e6b0"]},"payload":{"lines":[2544,2544],"byte_range":[43867,44202],"five":[335,0,0,0,"0a5caee55dba"]},"decoded_short12":"0230b8421c12"},"fields":{"output":2409671629,"type":"u32","unit":"configuration_dword","view":"V0","cause":null,"order":[[1,"E02","GOT","edge[E02].case_C04","EP"],[2,"S","GOT","graph.input_C04.views.V0.S",2409671629]],"events":[{"event":"RESULT","tail":"layout","head":"status","value":2409671629,"type":"u32","unit":"configuration_dword"}]}}
  "A.C04.E08": {"origin":{"key":"/cells/C04/E08","line":{"lines":[2617,2617],"byte_range":[99125,100742],"five":[1617,1,0,0,"98e3fbe96bdf"]},"payload":{"lines":[2617,2617],"byte_range":[99134,100741],"five":[1607,0,0,0,"d4384f6177ac"]},"decoded_short12":"c12b46ac2d33"},"definition":{"key":"/edges/E08","line":{"lines":[2545,2545],"byte_range":[38812,39543],"five":[731,1,0,0,"ce9c12217fbb"]},"payload":{"lines":[2545,2545],"byte_range":[38821,39542],"five":[721,0,0,0,"d9a0862ef64a"]},"decoded_short12":"6d560709cb27"},"input":{"key":"/inputs/C04/selected","line":{"lines":[2554,2554],"byte_range":[43317,43612],"five":[295,1,0,0,"5329adeca6bc"]},"payload":{"lines":[2554,2554],"byte_range":[43326,43611],"five":[285,0,0,0,"2e0d93296d5d"]},"decoded_short12":"0230b8421c12"},"fields":{"output":[1,7,3],"type":["u32","u32","u32"],"unit":["designed_read_code","designed_split_code","cumulative_read_code"],"view":"V0","cause":null,"order":[[1,"E02","GOT","/cells/C04/E02","EP"],[2,"E07","GOT","/cells/C04/E07",2409671629],[3,"designed_read","GOT","/edges/E08#designed_read",1],[4,"designed_split","GOT","/edges/E08#designed_split",7],[5,"cumulative_read","GOT","/edges/E08#cumulative_read",3]],"events":[{"event":"RESULT","tail":"status","head":"designed","value":[1,7,3],"type":["u32","u32","u32"],"unit":["designed_read_code","designed_split_code","cumulative_read_code"]}]}}
  "B.C04.E08": {"origin":{"key":"edge[E08].case_C04","line":{"lines":[2696,2696],"byte_range":[219844,221825],"five":[1981,1,0,0,"a52b8bcf7507"]},"payload":{"lines":[2696,2696],"byte_range":[219857,221823],"five":[1966,0,0,0,"448d861596b5"]},"decoded_short12":"c6aba8e3084a"},"definition":{"key":"edge[E08].definition","line":{"lines":[2692,2692],"byte_range":[213031,213911],"five":[880,1,0,0,"8569cd864446"]},"payload":{"lines":[2692,2692],"byte_range":[213074,213909],"five":[835,0,0,0,"cc687f1dc3ff"]},"decoded_short12":"086450e6c119"},"input":{"key":"graph.input_C04.selected","line":{"lines":[2544,2544],"byte_range":[43848,44205],"five":[357,1,0,0,"25e1d477e6b0"]},"payload":{"lines":[2544,2544],"byte_range":[43867,44202],"five":[335,0,0,0,"0a5caee55dba"]},"decoded_short12":"0230b8421c12"},"fields":{"output":[1,7,3],"type":["u32","u32","u32"],"unit":["designed_read_code","designed_split_code","cumulative_read_code"],"view":"V0","cause":null,"order":[[1,"E02","GOT","edge[E02].case_C04","EP"],[2,"E07","GOT","edge[E07].case_C04",2409671629],[3,"designed_read","GOT","edge[E08].definition#designed_read",1],[4,"designed_split","GOT","edge[E08].definition#designed_split",7],[5,"cumulative_read","GOT","edge[E08].definition#cumulative_read",3]],"events":[{"event":"RESULT","tail":"status","head":"designed","value":[1,7,3],"type":["u32","u32","u32"],"unit":["designed_read_code","designed_split_code","cumulative_read_code"]}]}}
  "A.C04.E09": {"origin":{"key":"/cells/C04/E09","line":{"lines":[2618,2618],"byte_range":[100742,102517],"five":[1775,1,0,0,"b13873441684"]},"payload":{"lines":[2618,2618],"byte_range":[100751,102516],"five":[1765,0,0,0,"52782a15bf9f"]},"decoded_short12":"8fad68a8e714"},"definition":{"key":"/edges/E09","line":{"lines":[2546,2546],"byte_range":[39543,40363],"five":[820,1,0,0,"397fce921f12"]},"payload":{"lines":[2546,2546],"byte_range":[39552,40362],"five":[810,0,0,0,"9bd8153234c7"]},"decoded_short12":"0a251e96ad5c"},"input":{"key":"/inputs/C04/selected","line":{"lines":[2554,2554],"byte_range":[43317,43612],"five":[295,1,0,0,"5329adeca6bc"]},"payload":{"lines":[2554,2554],"byte_range":[43326,43611],"five":[285,0,0,0,"2e0d93296d5d"]},"decoded_short12":"0230b8421c12"},"fields":{"output":false,"type":"bool","unit":"fits_codes","view":"V0","cause":null,"order":[[1,"E02","GOT","/cells/C04/E02","EP"],[2,"E05","GOT","/cells/C04/E05",[3,4096]],[3,"E08","GOT","/cells/C04/E08",[1,7,3]],[4,"read_exceeds","GOT","/edges/E09#read_exceeds",true],[5,"E06","UNVISITED","/cells/C04/E06",null],[6,"split_fits","UNVISITED","/edges/E09#split_fits",null]],"events":[{"event":"RESULT","tail":"read_limit","head":"fits_codes","value":false,"type":"bool","unit":"fits_codes"}]}}
  "B.C04.E09": {"origin":{"key":"edge[E09].case_C04","line":{"lines":[2715,2715],"byte_range":[256592,258731],"five":[2139,1,0,0,"3acbb1820716"]},"payload":{"lines":[2715,2715],"byte_range":[256605,258729],"five":[2124,0,0,0,"006fb61a9946"]},"decoded_short12":"8a909d38becc"},"definition":{"key":"edge[E09].definition","line":{"lines":[2711,2711],"byte_range":[249208,250209],"five":[1001,1,0,0,"244388c94c86"]},"payload":{"lines":[2711,2711],"byte_range":[249257,250207],"five":[950,0,0,0,"9794f4cbb867"]},"decoded_short12":"52d5405d1536"},"input":{"key":"graph.input_C04.selected","line":{"lines":[2544,2544],"byte_range":[43848,44205],"five":[357,1,0,0,"25e1d477e6b0"]},"payload":{"lines":[2544,2544],"byte_range":[43867,44202],"five":[335,0,0,0,"0a5caee55dba"]},"decoded_short12":"0230b8421c12"},"fields":{"output":false,"type":"bool","unit":"fits_codes","view":"V0","cause":null,"order":[[1,"E02","GOT","edge[E02].case_C04","EP"],[2,"E05","GOT","edge[E05].case_C04",[3,4096]],[3,"E08","GOT","edge[E08].case_C04",[1,7,3]],[4,"read_exceeds","GOT","edge[E09].definition#read_exceeds",true],[5,"E06","UNVISITED","edge[E06].case_C04",null],[6,"split_fits","UNVISITED","edge[E09].definition#split_fits",null]],"events":[{"event":"RESULT","tail":"read_limit","head":"fits_codes","value":false,"type":"bool","unit":"fits_codes"}]}}
  "A.C04.E10": {"origin":{"key":"/cells/C04/E10","line":{"lines":[2619,2619],"byte_range":[102517,104570],"five":[2053,1,0,0,"684209b7b4c9"]},"payload":{"lines":[2619,2619],"byte_range":[102526,104569],"five":[2043,0,0,0,"fd40a6b4ac2e"]},"decoded_short12":"f03a98d16dda"},"definition":{"key":"/edges/E10","line":{"lines":[2547,2547],"byte_range":[40363,41163],"five":[800,1,0,0,"4bbc6bccfd04"]},"payload":{"lines":[2547,2547],"byte_range":[40372,41162],"five":[790,0,0,0,"4b0544338f81"]},"decoded_short12":"780553ab01e8"},"input":{"key":"/inputs/C04/selected","line":{"lines":[2554,2554],"byte_range":[43317,43612],"five":[295,1,0,0,"5329adeca6bc"]},"payload":{"lines":[2554,2554],"byte_range":[43326,43611],"five":[285,0,0,0,"2e0d93296d5d"]},"decoded_short12":"0230b8421c12"},"fields":{"output":null,"type":["int","bool","bool","bool","bool"],"unit":["frequency_code","64_bit_flag","133_flag","266_flag","533_flag"],"view":"V0","cause":{"kind":"NOT_APPLICABLE","edge":"E10","operand":"layout","layout":"EP","allowed":["BR"],"path":["/cells/C04/E02"]},"order":[[1,"E02","GOT","/cells/C04/E02","EP"],[2,"E03","UNVISITED","/cells/C04/E03",null],[3,"frequency","UNVISITED","/edges/E10#frequency",null],[4,"bit64","UNVISITED","/edges/E10#bit64",null],[5,"flag133","UNVISITED","/edges/E10#flag133",null],[6,"flag266","UNVISITED","/edges/E10#flag266",null],[7,"flag533","UNVISITED","/edges/E10#flag533",null]],"events":[]}}
  "B.C04.E10": {"origin":{"key":"edge[E10].case_C04","line":{"lines":[2734,2734],"byte_range":[297422,299954],"five":[2532,1,0,0,"cffbeee5d275"]},"payload":{"lines":[2734,2734],"byte_range":[297435,299952],"five":[2517,0,0,0,"9ac1c67d456f"]},"decoded_short12":"e2bef2ffda03"},"definition":{"key":"edge[E10].definition","line":{"lines":[2730,2730],"byte_range":[288857,289826],"five":[969,1,0,0,"2222dade139b"]},"payload":{"lines":[2730,2730],"byte_range":[288906,289824],"five":[918,0,0,0,"3c8f9f455a4d"]},"decoded_short12":"e665058ae4f6"},"input":{"key":"graph.input_C04.selected","line":{"lines":[2544,2544],"byte_range":[43848,44205],"five":[357,1,0,0,"25e1d477e6b0"]},"payload":{"lines":[2544,2544],"byte_range":[43867,44202],"five":[335,0,0,0,"0a5caee55dba"]},"decoded_short12":"0230b8421c12"},"fields":{"output":null,"type":["int","bool","bool","bool","bool"],"unit":["frequency_code","64_bit_flag","133_flag","266_flag","533_flag"],"view":"V0","cause":{"kind":"NOT_APPLICABLE","edge":"E10","operand":"layout","layout":"EP","allowed":["BR"],"path":["edge[E02].case_C04"]},"order":[[1,"E02","GOT","edge[E02].case_C04","EP"],[2,"E03","UNVISITED","edge[E03].case_C04",null],[3,"frequency","UNVISITED","edge[E10].definition#frequency",null],[4,"bit64","UNVISITED","edge[E10].definition#bit64",null],[5,"flag133","UNVISITED","edge[E10].definition#flag133",null],[6,"flag266","UNVISITED","edge[E10].definition#flag266",null],[7,"flag533","UNVISITED","edge[E10].definition#flag533",null]],"events":[]}}
  "A.C04.E11": {"origin":{"key":"/cells/C04/E11","line":{"lines":[2620,2620],"byte_range":[104570,105628],"five":[1058,1,0,0,"e74deedda3a5"]},"payload":{"lines":[2620,2620],"byte_range":[104579,105627],"five":[1048,0,0,0,"3d9b87719c9e"]},"decoded_short12":"504b2616e015"},"definition":{"key":"/edges/E11","line":{"lines":[2548,2548],"byte_range":[41163,41812],"five":[649,1,0,0,"c92eceebb41d"]},"payload":{"lines":[2548,2548],"byte_range":[41172,41811],"five":[639,0,0,0,"d8afb016938b"]},"decoded_short12":"a0375020275d"},"input":{"key":"/inputs/C04/selected","line":{"lines":[2554,2554],"byte_range":[43317,43612],"five":[295,1,0,0,"5329adeca6bc"]},"payload":{"lines":[2554,2554],"byte_range":[43326,43611],"five":[285,0,0,0,"2e0d93296d5d"]},"decoded_short12":"0230b8421c12"},"fields":{"output":"UNSPECIFIED","type":"size_state","unit":"capability_size_unspecified","view":"V0","cause":null,"order":[[1,"E02","GOT","/cells/C04/E02","EP"],[2,"E04","GOT","/cells/C04/E04",3],[3,"size","GOT","/edges/E11#size","UNSPECIFIED"]],"events":[{"event":"RESULT","tail":"version","head":"cap_bytes","value":"UNSPECIFIED","type":"size_state","unit":"capability_size_unspecified"}]}}
  "B.C04.E11": {"origin":{"key":"edge[E11].case_C04","line":{"lines":[2753,2753],"byte_range":[340095,341388],"five":[1293,1,0,0,"6d3174081185"]},"payload":{"lines":[2753,2753],"byte_range":[340108,341386],"five":[1278,0,0,0,"41a31447a20b"]},"decoded_short12":"451f742d585f"},"definition":{"key":"edge[E11].definition","line":{"lines":[2749,2749],"byte_range":[335677,336469],"five":[792,1,0,0,"0e850318b169"]},"payload":{"lines":[2749,2749],"byte_range":[335722,336467],"five":[745,0,0,0,"8085bd85c79e"]},"decoded_short12":"641aa077d42f"},"input":{"key":"graph.input_C04.selected","line":{"lines":[2544,2544],"byte_range":[43848,44205],"five":[357,1,0,0,"25e1d477e6b0"]},"payload":{"lines":[2544,2544],"byte_range":[43867,44202],"five":[335,0,0,0,"0a5caee55dba"]},"decoded_short12":"0230b8421c12"},"fields":{"output":"UNSPECIFIED","type":"size_state","unit":"capability_size_unspecified","view":"V0","cause":null,"order":[[1,"E02","GOT","edge[E02].case_C04","EP"],[2,"E04","GOT","edge[E04].case_C04",3],[3,"size","GOT","edge[E11].definition#size","UNSPECIFIED"]],"events":[{"event":"RESULT","tail":"version","head":"cap_bytes","value":"UNSPECIFIED","type":"size_state","unit":"capability_size_unspecified"}]}}
  "A.C04.E12": {"origin":{"key":"/cells/C04/E12","line":{"lines":[2621,2621],"byte_range":[105628,106934],"five":[1306,1,0,0,"505de8272a6e"]},"payload":{"lines":[2621,2621],"byte_range":[105637,106933],"five":[1296,0,0,0,"ed0d391d1cd5"]},"decoded_short12":"87f766b9a6a3"},"definition":{"key":"/edges/E12","line":{"lines":[2549,2549],"byte_range":[41812,42474],"five":[662,1,0,0,"e8eeff493c23"]},"payload":{"lines":[2549,2549],"byte_range":[41821,42473],"five":[652,0,0,0,"421304bb917d"]},"decoded_short12":"90b1b937cd97"},"input":{"key":"/inputs/C04/selected","line":{"lines":[2554,2554],"byte_range":[43317,43612],"five":[295,1,0,0,"5329adeca6bc"]},"payload":{"lines":[2554,2554],"byte_range":[43326,43611],"five":[285,0,0,0,"2e0d93296d5d"]},"decoded_short12":"0230b8421c12"},"fields":{"output":256,"type":"int","unit":"configuration_bytes","view":"V0","cause":null,"order":[[1,"reached_call","GOT","/inputs/C04/reached_call",true],[2,"call","GOT","/edges/E12#call","pci_cfg_space_size(dev)"],[3,"return","GOT","/edges/E12#return",256],[4,"store","GOT","/edges/E12#store",256]],"events":[{"event":"RESULT","tail":"reached_call","head":"cfg_size","value":256,"type":"int","unit":"configuration_bytes"}]}}
  "B.C04.E12": {"origin":{"key":"edge[E12].case_C04","line":{"lines":[2772,2772],"byte_range":[364397,365991],"five":[1594,1,0,0,"336956b84081"]},"payload":{"lines":[2772,2772],"byte_range":[364410,365989],"five":[1579,0,0,0,"d7b85ffb5118"]},"decoded_short12":"43c9889e0752"},"definition":{"key":"edge[E12].definition","line":{"lines":[2768,2768],"byte_range":[358818,359615],"five":[797,1,0,0,"959c6cbb20fe"]},"payload":{"lines":[2768,2768],"byte_range":[358867,359613],"five":[746,0,0,0,"3deb5aae11af"]},"decoded_short12":"723a979165c8"},"input":{"key":"graph.input_C04.selected","line":{"lines":[2544,2544],"byte_range":[43848,44205],"five":[357,1,0,0,"25e1d477e6b0"]},"payload":{"lines":[2544,2544],"byte_range":[43867,44202],"five":[335,0,0,0,"0a5caee55dba"]},"decoded_short12":"0230b8421c12"},"fields":{"output":256,"type":"int","unit":"configuration_bytes","view":"V0","cause":null,"order":[[1,"reached_call","GOT","graph.input_C04.reached_call",true],[2,"call","GOT","edge[E12].definition#call","pci_cfg_space_size(dev)"],[3,"return","GOT","edge[E12].definition#return",256],[4,"store","GOT","edge[E12].definition#store",256]],"events":[{"event":"RESULT","tail":"reached_call","head":"cfg_size","value":256,"type":"int","unit":"configuration_bytes"}]}}
  "A.C10.E01": {"origin":{"key":"/cells/C10/E01","line":{"lines":[2688,2688],"byte_range":[181371,181895],"five":[524,1,0,0,"a2b2d99b8122"]},"payload":{"lines":[2688,2688],"byte_range":[181380,181894],"five":[514,0,0,0,"69710a9dcc74"]},"decoded_short12":"544553c3cb80"},"definition":{"key":"/edges/E01","line":{"lines":[2538,2538],"byte_range":[34584,35044],"five":[460,1,0,0,"d8bc70aed264"]},"payload":{"lines":[2538,2538],"byte_range":[34593,35043],"five":[450,0,0,0,"78e7eb807fd3"]},"decoded_short12":"d8bbcc0fe90f"},"input":{"key":"/inputs/C10/selected","line":{"lines":[2560,2560],"byte_range":[45016,45300],"five":[284,1,0,0,"2d48fadd4a87"]},"payload":{"lines":[2560,2560],"byte_range":[45025,45299],"five":[274,0,0,0,"413971ef49fa"]},"decoded_short12":"169e96dff51b"},"fields":{"output":"V1","type":"view_id","unit":"identity","view":"V1","cause":null,"order":[[1,"selected","GOT","/inputs/C10/selected","V1"]],"events":[{"event":"RESULT","tail":"case","head":"view","value":"V1","type":"view_id","unit":"identity"}]}}
  "B.C10.E01": {"origin":{"key":"edge[E01].case_C10","line":{"lines":[2569,2569],"byte_range":[55524,56187],"five":[663,1,0,0,"cb0d1cec6245"]},"payload":{"lines":[2569,2569],"byte_range":[55537,56185],"five":[648,0,0,0,"a5c13684fcd5"]},"decoded_short12":"9b556942ac45"},"definition":{"key":"edge[E01].definition","line":{"lines":[2559,2559],"byte_range":[48988,49557],"five":[569,1,0,0,"21b41593abf6"]},"payload":{"lines":[2559,2559],"byte_range":[49025,49555],"five":[530,0,0,0,"240e3645aceb"]},"decoded_short12":"51bbc6668c35"},"input":{"key":"graph.input_C10.selected","line":{"lines":[2550,2550],"byte_range":[45919,46265],"five":[346,1,0,0,"6bd9b61136f3"]},"payload":{"lines":[2550,2550],"byte_range":[45938,46262],"five":[324,0,0,0,"3761f2d721a7"]},"decoded_short12":"169e96dff51b"},"fields":{"output":"V1","type":"view_id","unit":"identity","view":"V1","cause":null,"order":[[1,"selected","GOT","graph.input_C10.selected","V1"]],"events":[{"event":"RESULT","tail":"case","head":"view","value":"V1","type":"view_id","unit":"identity"}]}}
  "A.C10.E02": {"origin":{"key":"/cells/C10/E02","line":{"lines":[2689,2689],"byte_range":[181895,183543],"five":[1648,1,0,0,"e979427f5e53"]},"payload":{"lines":[2689,2689],"byte_range":[181904,183542],"five":[1638,0,0,0,"6d2e574395ea"]},"decoded_short12":"3436ffa688d8"},"definition":{"key":"/edges/E02","line":{"lines":[2539,2539],"byte_range":[35044,35806],"five":[762,1,0,0,"c6e50a68fa2e"]},"payload":{"lines":[2539,2539],"byte_range":[35053,35805],"five":[752,0,0,0,"e6b259150baf"]},"decoded_short12":"c993da00395a"},"input":{"key":"/inputs/C10/selected","line":{"lines":[2560,2560],"byte_range":[45016,45300],"five":[284,1,0,0,"2d48fadd4a87"]},"payload":{"lines":[2560,2560],"byte_range":[45025,45299],"five":[274,0,0,0,"413971ef49fa"]},"decoded_short12":"169e96dff51b"},"fields":{"output":"BR","type":"layout_tag","unit":"category","view":"V1","cause":null,"order":[[1,"E01","GOT","/cells/C10/E01","V1"],[2,"I","GOT","/inputs/C10/views/V1/I",7],[3,"is_pcix","GOT","/edges/E02#is_pcix",true],[4,"H","GOT","/inputs/C10/views/V1/H",129],[5,"header_code","GOT","/edges/E02#header_code",1],[6,"header_layout","GOT","/edges/E02#header_layout","BR"]],"events":[{"event":"RESULT","tail":"view","head":"layout","value":"BR","type":"layout_tag","unit":"category"}]}}
  "B.C10.E02": {"origin":{"key":"edge[E02].case_C10","line":{"lines":[2588,2588],"byte_range":[80508,82525],"five":[2017,1,0,0,"fc4de70829e8"]},"payload":{"lines":[2588,2588],"byte_range":[80521,82523],"five":[2002,0,0,0,"8db28627ccec"]},"decoded_short12":"672df66202cd"},"definition":{"key":"edge[E02].definition","line":{"lines":[2578,2578],"byte_range":[61492,62431],"five":[939,1,0,0,"5cbe2f2e6f4e"]},"payload":{"lines":[2578,2578],"byte_range":[61531,62429],"five":[898,0,0,0,"58a371e31315"]},"decoded_short12":"7a050f80f605"},"input":{"key":"graph.input_C10.selected","line":{"lines":[2550,2550],"byte_range":[45919,46265],"five":[346,1,0,0,"6bd9b61136f3"]},"payload":{"lines":[2550,2550],"byte_range":[45938,46262],"five":[324,0,0,0,"3761f2d721a7"]},"decoded_short12":"169e96dff51b"},"fields":{"output":"BR","type":"layout_tag","unit":"category","view":"V1","cause":null,"order":[[1,"E01","GOT","edge[E01].case_C10","V1"],[2,"I","GOT","graph.input_C10.views.V1.I",7],[3,"is_pcix","GOT","edge[E02].definition#is_pcix",true],[4,"H","GOT","graph.input_C10.views.V1.H",129],[5,"header_code","GOT","edge[E02].definition#header_code",1],[6,"header_layout","GOT","edge[E02].definition#header_layout","BR"]],"events":[{"event":"RESULT","tail":"view","head":"layout","value":"BR","type":"layout_tag","unit":"category"}]}}
  "A.C10.E03": {"origin":{"key":"/cells/C10/E03","line":{"lines":[2690,2690],"byte_range":[183543,184258],"five":[715,1,0,0,"54abc803bd5e"]},"payload":{"lines":[2690,2690],"byte_range":[183552,184257],"five":[705,0,0,0,"d43366ae2e65"]},"decoded_short12":"fc38f4dbdd0d"},"definition":{"key":"/edges/E03","line":{"lines":[2540,2540],"byte_range":[35806,36378],"five":[572,1,0,0,"3bfc38e266bb"]},"payload":{"lines":[2540,2540],"byte_range":[35815,36377],"five":[562,0,0,0,"db031d655a8a"]},"decoded_short12":"9f3047c3fb70"},"input":{"key":"/inputs/C10/selected","line":{"lines":[2560,2560],"byte_range":[45016,45300],"five":[284,1,0,0,"2d48fadd4a87"]},"payload":{"lines":[2560,2560],"byte_range":[45025,45299],"five":[274,0,0,0,"413971ef49fa"]},"decoded_short12":"169e96dff51b"},"fields":{"output":58307,"type":"u16","unit":"configuration_word","view":"V1","cause":null,"order":[[1,"E02","GOT","/cells/C10/E02","BR"],[2,"W","GOT","/inputs/C10/views/V1/W",58307]],"events":[{"event":"RESULT","tail":"layout","head":"word","value":58307,"type":"u16","unit":"configuration_word"}]}}
  "B.C10.E03": {"origin":{"key":"edge[E03].case_C10","line":{"lines":[2607,2607],"byte_range":[107421,108315],"five":[894,1,0,0,"f29376dc1785"]},"payload":{"lines":[2607,2607],"byte_range":[107434,108313],"five":[879,0,0,0,"31355539515e"]},"decoded_short12":"9b9572eed6a1"},"definition":{"key":"edge[E03].definition","line":{"lines":[2597,2597],"byte_range":[98709,99420],"five":[711,1,0,0,"8a2a20854763"]},"payload":{"lines":[2597,2597],"byte_range":[98748,99418],"five":[670,0,0,0,"93c258f50540"]},"decoded_short12":"8464ffcd3b26"},"input":{"key":"graph.input_C10.selected","line":{"lines":[2550,2550],"byte_range":[45919,46265],"five":[346,1,0,0,"6bd9b61136f3"]},"payload":{"lines":[2550,2550],"byte_range":[45938,46262],"five":[324,0,0,0,"3761f2d721a7"]},"decoded_short12":"169e96dff51b"},"fields":{"output":58307,"type":"u16","unit":"configuration_word","view":"V1","cause":null,"order":[[1,"E02","GOT","edge[E02].case_C10","BR"],[2,"W","GOT","graph.input_C10.views.V1.W",58307]],"events":[{"event":"RESULT","tail":"layout","head":"word","value":58307,"type":"u16","unit":"configuration_word"}]}}
  "A.C10.E04": {"origin":{"key":"/cells/C10/E04","line":{"lines":[2691,2691],"byte_range":[184258,185206],"five":[948,1,0,0,"e6691df5d51a"]},"payload":{"lines":[2691,2691],"byte_range":[184267,185205],"five":[938,0,0,0,"c919551f5a6d"]},"decoded_short12":"5580ce7e9c55"},"definition":{"key":"/edges/E04","line":{"lines":[2541,2541],"byte_range":[36378,36952],"five":[574,1,0,0,"945d198935dc"]},"payload":{"lines":[2541,2541],"byte_range":[36387,36951],"five":[564,0,0,0,"8e6bcf6c1d80"]},"decoded_short12":"6c79002a0e69"},"input":{"key":"/inputs/C10/selected","line":{"lines":[2560,2560],"byte_range":[45016,45300],"five":[284,1,0,0,"2d48fadd4a87"]},"payload":{"lines":[2560,2560],"byte_range":[45025,45299],"five":[274,0,0,0,"413971ef49fa"]},"decoded_short12":"169e96dff51b"},"fields":{"output":2,"type":"int","unit":"version_code","view":"V1","cause":null,"order":[[1,"E02","GOT","/cells/C10/E02","BR"],[2,"E03","GOT","/cells/C10/E03",58307],[3,"version","GOT","/edges/E04#version",2]],"events":[{"event":"RESULT","tail":"word","head":"version","value":2,"type":"int","unit":"version_code"}]}}
  "B.C10.E04": {"origin":{"key":"edge[E04].case_C10","line":{"lines":[2626,2626],"byte_range":[126776,127947],"five":[1171,1,0,0,"105750929355"]},"payload":{"lines":[2626,2626],"byte_range":[126789,127945],"five":[1156,0,0,0,"57698293bddc"]},"decoded_short12":"6f78138918dc"},"definition":{"key":"edge[E04].definition","line":{"lines":[2616,2616],"byte_range":[115542,116252],"five":[710,1,0,0,"b99e159682e3"]},"payload":{"lines":[2616,2616],"byte_range":[115582,116250],"five":[668,0,0,0,"d85c4a666d1e"]},"decoded_short12":"866b30986a7c"},"input":{"key":"graph.input_C10.selected","line":{"lines":[2550,2550],"byte_range":[45919,46265],"five":[346,1,0,0,"6bd9b61136f3"]},"payload":{"lines":[2550,2550],"byte_range":[45938,46262],"five":[324,0,0,0,"3761f2d721a7"]},"decoded_short12":"169e96dff51b"},"fields":{"output":2,"type":"int","unit":"version_code","view":"V1","cause":null,"order":[[1,"E02","GOT","edge[E02].case_C10","BR"],[2,"E03","GOT","edge[E03].case_C10",58307],[3,"version","GOT","edge[E04].definition#version",2]],"events":[{"event":"RESULT","tail":"word","head":"version","value":2,"type":"int","unit":"version_code"}]}}
  "A.C10.E05": {"origin":{"key":"/cells/C10/E05","line":{"lines":[2692,2692],"byte_range":[185206,186500],"five":[1294,1,0,0,"916f605146d2"]},"payload":{"lines":[2692,2692],"byte_range":[185215,186499],"five":[1284,0,0,0,"5c53d612d651"]},"decoded_short12":"2fdac0d9d8c6"},"definition":{"key":"/edges/E05","line":{"lines":[2542,2542],"byte_range":[36952,37560],"five":[608,1,0,0,"a4254534a160"]},"payload":{"lines":[2542,2542],"byte_range":[36961,37559],"five":[598,0,0,0,"9d200fcd9f46"]},"decoded_short12":"30fc548d0e1b"},"input":{"key":"/inputs/C10/selected","line":{"lines":[2560,2560],"byte_range":[45016,45300],"five":[284,1,0,0,"2d48fadd4a87"]},"payload":{"lines":[2560,2560],"byte_range":[45025,45299],"five":[274,0,0,0,"413971ef49fa"]},"decoded_short12":"169e96dff51b"},"fields":{"output":null,"type":["int","int"],"unit":["read_code","bytes"],"view":"V1","cause":{"kind":"NOT_APPLICABLE","edge":"E05","operand":"layout","layout":"BR","allowed":["EP"],"path":["/cells/C10/E02"]},"order":[[1,"E02","GOT","/cells/C10/E02","BR"],[2,"E03","UNVISITED","/cells/C10/E03",null],[3,"selection_code","UNVISITED","/edges/E05#selection_code",null],[4,"quantity","UNVISITED","/edges/E05#quantity",null]],"events":[]}}
  "B.C10.E05": {"origin":{"key":"edge[E05].case_C10","line":{"lines":[2645,2645],"byte_range":[152214,153788],"five":[1574,1,0,0,"f3a02c441cba"]},"payload":{"lines":[2645,2645],"byte_range":[152227,153786],"five":[1559,0,0,0,"0d94799f50b4"]},"decoded_short12":"f80c75141a5e"},"definition":{"key":"edge[E05].definition","line":{"lines":[2635,2635],"byte_range":[137572,138329],"five":[757,1,0,0,"a2beb854a7f9"]},"payload":{"lines":[2635,2635],"byte_range":[137615,138327],"five":[712,0,0,0,"1c854f65e456"]},"decoded_short12":"248d6cb6bb29"},"input":{"key":"graph.input_C10.selected","line":{"lines":[2550,2550],"byte_range":[45919,46265],"five":[346,1,0,0,"6bd9b61136f3"]},"payload":{"lines":[2550,2550],"byte_range":[45938,46262],"five":[324,0,0,0,"3761f2d721a7"]},"decoded_short12":"169e96dff51b"},"fields":{"output":null,"type":["int","int"],"unit":["read_code","bytes"],"view":"V1","cause":{"kind":"NOT_APPLICABLE","edge":"E05","operand":"layout","layout":"BR","allowed":["EP"],"path":["edge[E02].case_C10"]},"order":[[1,"E02","GOT","edge[E02].case_C10","BR"],[2,"E03","UNVISITED","edge[E03].case_C10",null],[3,"selection_code","UNVISITED","edge[E05].definition#selection_code",null],[4,"quantity","UNVISITED","edge[E05].definition#quantity",null]],"events":[]}}
  "A.C10.E06": {"origin":{"key":"/cells/C10/E06","line":{"lines":[2693,2693],"byte_range":[186500,187840],"five":[1340,1,0,0,"17c4bef906be"]},"payload":{"lines":[2693,2693],"byte_range":[186509,187839],"five":[1330,0,0,0,"c40e79db1023"]},"decoded_short12":"ad12ca97b0d1"},"definition":{"key":"/edges/E06","line":{"lines":[2543,2543],"byte_range":[37560,38221],"five":[661,1,0,0,"15afa0c564fd"]},"payload":{"lines":[2543,2543],"byte_range":[37569,38220],"five":[651,0,0,0,"45f36f6da13e"]},"decoded_short12":"350d280bfef9"},"input":{"key":"/inputs/C10/selected","line":{"lines":[2560,2560],"byte_range":[45016,45300],"five":[284,1,0,0,"2d48fadd4a87"]},"payload":{"lines":[2560,2560],"byte_range":[45025,45299],"five":[274,0,0,0,"413971ef49fa"]},"decoded_short12":"169e96dff51b"},"fields":{"output":null,"type":["int","int"],"unit":["split_code","transactions"],"view":"V1","cause":{"kind":"NOT_APPLICABLE","edge":"E06","operand":"layout","layout":"BR","allowed":["EP"],"path":["/cells/C10/E02"]},"order":[[1,"E02","GOT","/cells/C10/E02","BR"],[2,"E03","UNVISITED","/cells/C10/E03",null],[3,"selection_code","UNVISITED","/edges/E06#selection_code",null],[4,"quantity","UNVISITED","/edges/E06#quantity",null]],"events":[]}}
  "B.C10.E06": {"origin":{"key":"edge[E06].case_C10","line":{"lines":[2664,2664],"byte_range":[181290,182918],"five":[1628,1,0,0,"cfa6fa436cb1"]},"payload":{"lines":[2664,2664],"byte_range":[181303,182916],"five":[1613,0,0,0,"48eb6b689446"]},"decoded_short12":"eeaeed2c18f1"},"definition":{"key":"edge[E06].definition","line":{"lines":[2654,2654],"byte_range":[166341,167160],"five":[819,1,0,0,"fe888d80a671"]},"payload":{"lines":[2654,2654],"byte_range":[166385,167158],"five":[773,0,0,0,"a42185ef341d"]},"decoded_short12":"b668fbb06567"},"input":{"key":"graph.input_C10.selected","line":{"lines":[2550,2550],"byte_range":[45919,46265],"five":[346,1,0,0,"6bd9b61136f3"]},"payload":{"lines":[2550,2550],"byte_range":[45938,46262],"five":[324,0,0,0,"3761f2d721a7"]},"decoded_short12":"169e96dff51b"},"fields":{"output":null,"type":["int","int"],"unit":["split_code","transactions"],"view":"V1","cause":{"kind":"NOT_APPLICABLE","edge":"E06","operand":"layout","layout":"BR","allowed":["EP"],"path":["edge[E02].case_C10"]},"order":[[1,"E02","GOT","edge[E02].case_C10","BR"],[2,"E03","UNVISITED","edge[E03].case_C10",null],[3,"selection_code","UNVISITED","edge[E06].definition#selection_code",null],[4,"quantity","UNVISITED","edge[E06].definition#quantity",null]],"events":[]}}
  "A.C10.E07": {"origin":{"key":"/cells/C10/E07","line":{"lines":[2694,2694],"byte_range":[187840,188580],"five":[740,1,0,0,"a5f3d679877a"]},"payload":{"lines":[2694,2694],"byte_range":[187849,188579],"five":[730,0,0,0,"ec8b726781e1"]},"decoded_short12":"ce58488e16c9"},"definition":{"key":"/edges/E07","line":{"lines":[2544,2544],"byte_range":[38221,38812],"five":[591,1,0,0,"fd1b8bd7bfbf"]},"payload":{"lines":[2544,2544],"byte_range":[38230,38811],"five":[581,0,0,0,"5c16864d81b7"]},"decoded_short12":"a16933520a7b"},"input":{"key":"/inputs/C10/selected","line":{"lines":[2560,2560],"byte_range":[45016,45300],"five":[284,1,0,0,"2d48fadd4a87"]},"payload":{"lines":[2560,2560],"byte_range":[45025,45299],"five":[274,0,0,0,"413971ef49fa"]},"decoded_short12":"169e96dff51b"},"fields":{"output":4294967295,"type":"u32","unit":"configuration_dword","view":"V1","cause":null,"order":[[1,"E02","GOT","/cells/C10/E02","BR"],[2,"S","GOT","/inputs/C10/views/V1/S",4294967295]],"events":[{"event":"RESULT","tail":"layout","head":"status","value":4294967295,"type":"u32","unit":"configuration_dword"}]}}
  "B.C10.E07": {"origin":{"key":"edge[E07].case_C10","line":{"lines":[2683,2683],"byte_range":[204808,205727],"five":[919,1,0,0,"66d8e62f41fc"]},"payload":{"lines":[2683,2683],"byte_range":[204821,205725],"five":[904,0,0,0,"e11ecb050abc"]},"decoded_short12":"813311696ec6"},"definition":{"key":"edge[E07].definition","line":{"lines":[2673,2673],"byte_range":[195871,196603],"five":[732,1,0,0,"a7c95de83ae0"]},"payload":{"lines":[2673,2673],"byte_range":[195912,196601],"five":[689,0,0,0,"654bc9fa1da4"]},"decoded_short12":"340eee4c815b"},"input":{"key":"graph.input_C10.selected","line":{"lines":[2550,2550],"byte_range":[45919,46265],"five":[346,1,0,0,"6bd9b61136f3"]},"payload":{"lines":[2550,2550],"byte_range":[45938,46262],"five":[324,0,0,0,"3761f2d721a7"]},"decoded_short12":"169e96dff51b"},"fields":{"output":4294967295,"type":"u32","unit":"configuration_dword","view":"V1","cause":null,"order":[[1,"E02","GOT","edge[E02].case_C10","BR"],[2,"S","GOT","graph.input_C10.views.V1.S",4294967295]],"events":[{"event":"RESULT","tail":"layout","head":"status","value":4294967295,"type":"u32","unit":"configuration_dword"}]}}
  "A.C10.E08": {"origin":{"key":"/cells/C10/E08","line":{"lines":[2695,2695],"byte_range":[188580,190161],"five":[1581,1,0,0,"1da94f838247"]},"payload":{"lines":[2695,2695],"byte_range":[188589,190160],"five":[1571,0,0,0,"af3f47a030ac"]},"decoded_short12":"cc3cb1caf5f1"},"definition":{"key":"/edges/E08","line":{"lines":[2545,2545],"byte_range":[38812,39543],"five":[731,1,0,0,"ce9c12217fbb"]},"payload":{"lines":[2545,2545],"byte_range":[38821,39542],"five":[721,0,0,0,"d9a0862ef64a"]},"decoded_short12":"6d560709cb27"},"input":{"key":"/inputs/C10/selected","line":{"lines":[2560,2560],"byte_range":[45016,45300],"five":[284,1,0,0,"2d48fadd4a87"]},"payload":{"lines":[2560,2560],"byte_range":[45025,45299],"five":[274,0,0,0,"413971ef49fa"]},"decoded_short12":"169e96dff51b"},"fields":{"output":null,"type":["u32","u32","u32"],"unit":["designed_read_code","designed_split_code","cumulative_read_code"],"view":"V1","cause":{"kind":"NOT_APPLICABLE","edge":"E08","operand":"layout","layout":"BR","allowed":["EP"],"path":["/cells/C10/E02"]},"order":[[1,"E02","GOT","/cells/C10/E02","BR"],[2,"E07","UNVISITED","/cells/C10/E07",null],[3,"designed_read","UNVISITED","/edges/E08#designed_read",null],[4,"designed_split","UNVISITED","/edges/E08#designed_split",null],[5,"cumulative_read","UNVISITED","/edges/E08#cumulative_read",null]],"events":[]}}
  "B.C10.E08": {"origin":{"key":"edge[E08].case_C10","line":{"lines":[2702,2702],"byte_range":[231689,233632],"five":[1943,1,0,0,"ebe2b5b8d887"]},"payload":{"lines":[2702,2702],"byte_range":[231702,233630],"five":[1928,0,0,0,"b913a9cdc53d"]},"decoded_short12":"fb1940ad99f8"},"definition":{"key":"edge[E08].definition","line":{"lines":[2692,2692],"byte_range":[213031,213911],"five":[880,1,0,0,"8569cd864446"]},"payload":{"lines":[2692,2692],"byte_range":[213074,213909],"five":[835,0,0,0,"cc687f1dc3ff"]},"decoded_short12":"086450e6c119"},"input":{"key":"graph.input_C10.selected","line":{"lines":[2550,2550],"byte_range":[45919,46265],"five":[346,1,0,0,"6bd9b61136f3"]},"payload":{"lines":[2550,2550],"byte_range":[45938,46262],"five":[324,0,0,0,"3761f2d721a7"]},"decoded_short12":"169e96dff51b"},"fields":{"output":null,"type":["u32","u32","u32"],"unit":["designed_read_code","designed_split_code","cumulative_read_code"],"view":"V1","cause":{"kind":"NOT_APPLICABLE","edge":"E08","operand":"layout","layout":"BR","allowed":["EP"],"path":["edge[E02].case_C10"]},"order":[[1,"E02","GOT","edge[E02].case_C10","BR"],[2,"E07","UNVISITED","edge[E07].case_C10",null],[3,"designed_read","UNVISITED","edge[E08].definition#designed_read",null],[4,"designed_split","UNVISITED","edge[E08].definition#designed_split",null],[5,"cumulative_read","UNVISITED","edge[E08].definition#cumulative_read",null]],"events":[]}}
  "A.C10.E09": {"origin":{"key":"/cells/C10/E09","line":{"lines":[2696,2696],"byte_range":[190161,191950],"five":[1789,1,0,0,"4f1089cd846f"]},"payload":{"lines":[2696,2696],"byte_range":[190170,191949],"five":[1779,0,0,0,"9a518baed83a"]},"decoded_short12":"a1f5e900b800"},"definition":{"key":"/edges/E09","line":{"lines":[2546,2546],"byte_range":[39543,40363],"five":[820,1,0,0,"397fce921f12"]},"payload":{"lines":[2546,2546],"byte_range":[39552,40362],"five":[810,0,0,0,"9bd8153234c7"]},"decoded_short12":"0a251e96ad5c"},"input":{"key":"/inputs/C10/selected","line":{"lines":[2560,2560],"byte_range":[45016,45300],"five":[284,1,0,0,"2d48fadd4a87"]},"payload":{"lines":[2560,2560],"byte_range":[45025,45299],"five":[274,0,0,0,"413971ef49fa"]},"decoded_short12":"169e96dff51b"},"fields":{"output":null,"type":"bool","unit":"fits_codes","view":"V1","cause":{"kind":"NOT_APPLICABLE","edge":"E09","operand":"layout","layout":"BR","allowed":["EP"],"path":["/cells/C10/E02"]},"order":[[1,"E02","GOT","/cells/C10/E02","BR"],[2,"E05","UNVISITED","/cells/C10/E05",null],[3,"E08","UNVISITED","/cells/C10/E08",null],[4,"read_exceeds","UNVISITED","/edges/E09#read_exceeds",null],[5,"E06","UNVISITED","/cells/C10/E06",null],[6,"split_fits","UNVISITED","/edges/E09#split_fits",null]],"events":[]}}
  "B.C10.E09": {"origin":{"key":"edge[E09].case_C10","line":{"lines":[2721,2721],"byte_range":[269403,271562],"five":[2159,1,0,0,"256f0c558a8c"]},"payload":{"lines":[2721,2721],"byte_range":[269416,271560],"five":[2144,0,0,0,"5c8cee31a246"]},"decoded_short12":"a01755f7eb33"},"definition":{"key":"edge[E09].definition","line":{"lines":[2711,2711],"byte_range":[249208,250209],"five":[1001,1,0,0,"244388c94c86"]},"payload":{"lines":[2711,2711],"byte_range":[249257,250207],"five":[950,0,0,0,"9794f4cbb867"]},"decoded_short12":"52d5405d1536"},"input":{"key":"graph.input_C10.selected","line":{"lines":[2550,2550],"byte_range":[45919,46265],"five":[346,1,0,0,"6bd9b61136f3"]},"payload":{"lines":[2550,2550],"byte_range":[45938,46262],"five":[324,0,0,0,"3761f2d721a7"]},"decoded_short12":"169e96dff51b"},"fields":{"output":null,"type":"bool","unit":"fits_codes","view":"V1","cause":{"kind":"NOT_APPLICABLE","edge":"E09","operand":"layout","layout":"BR","allowed":["EP"],"path":["edge[E02].case_C10"]},"order":[[1,"E02","GOT","edge[E02].case_C10","BR"],[2,"E05","UNVISITED","edge[E05].case_C10",null],[3,"E08","UNVISITED","edge[E08].case_C10",null],[4,"read_exceeds","UNVISITED","edge[E09].definition#read_exceeds",null],[5,"E06","UNVISITED","edge[E06].case_C10",null],[6,"split_fits","UNVISITED","edge[E09].definition#split_fits",null]],"events":[]}}
  "A.C10.E10": {"origin":{"key":"/cells/C10/E10","line":{"lines":[2697,2697],"byte_range":[191950,194083],"five":[2133,1,0,0,"5ad883abe0c3"]},"payload":{"lines":[2697,2697],"byte_range":[191959,194082],"five":[2123,0,0,0,"89b94206a33c"]},"decoded_short12":"bdcbc9250f66"},"definition":{"key":"/edges/E10","line":{"lines":[2547,2547],"byte_range":[40363,41163],"five":[800,1,0,0,"4bbc6bccfd04"]},"payload":{"lines":[2547,2547],"byte_range":[40372,41162],"five":[790,0,0,0,"4b0544338f81"]},"decoded_short12":"780553ab01e8"},"input":{"key":"/inputs/C10/selected","line":{"lines":[2560,2560],"byte_range":[45016,45300],"five":[284,1,0,0,"2d48fadd4a87"]},"payload":{"lines":[2560,2560],"byte_range":[45025,45299],"five":[274,0,0,0,"413971ef49fa"]},"decoded_short12":"169e96dff51b"},"fields":{"output":[15,true,true,true,true],"type":["int","bool","bool","bool","bool"],"unit":["frequency_code","64_bit_flag","133_flag","266_flag","533_flag"],"view":"V1","cause":null,"order":[[1,"E02","GOT","/cells/C10/E02","BR"],[2,"E03","GOT","/cells/C10/E03",58307],[3,"frequency","GOT","/edges/E10#frequency",15],[4,"bit64","GOT","/edges/E10#bit64",true],[5,"flag133","GOT","/edges/E10#flag133",true],[6,"flag266","GOT","/edges/E10#flag266",true],[7,"flag533","GOT","/edges/E10#flag533",true]],"events":[{"event":"RESULT","tail":"word","head":"bridge_secondary","value":[15,true,true,true,true],"type":["int","bool","bool","bool","bool"],"unit":["frequency_code","64_bit_flag","133_flag","266_flag","533_flag"]}]}}
  "B.C10.E10": {"origin":{"key":"edge[E10].case_C10","line":{"lines":[2740,2740],"byte_range":[312709,315331],"five":[2622,1,0,0,"05223a8beaa4"]},"payload":{"lines":[2740,2740],"byte_range":[312722,315329],"five":[2607,0,0,0,"5305b9fb7bd1"]},"decoded_short12":"d022994fdf05"},"definition":{"key":"edge[E10].definition","line":{"lines":[2730,2730],"byte_range":[288857,289826],"five":[969,1,0,0,"2222dade139b"]},"payload":{"lines":[2730,2730],"byte_range":[288906,289824],"five":[918,0,0,0,"3c8f9f455a4d"]},"decoded_short12":"e665058ae4f6"},"input":{"key":"graph.input_C10.selected","line":{"lines":[2550,2550],"byte_range":[45919,46265],"five":[346,1,0,0,"6bd9b61136f3"]},"payload":{"lines":[2550,2550],"byte_range":[45938,46262],"five":[324,0,0,0,"3761f2d721a7"]},"decoded_short12":"169e96dff51b"},"fields":{"output":[15,true,true,true,true],"type":["int","bool","bool","bool","bool"],"unit":["frequency_code","64_bit_flag","133_flag","266_flag","533_flag"],"view":"V1","cause":null,"order":[[1,"E02","GOT","edge[E02].case_C10","BR"],[2,"E03","GOT","edge[E03].case_C10",58307],[3,"frequency","GOT","edge[E10].definition#frequency",15],[4,"bit64","GOT","edge[E10].definition#bit64",true],[5,"flag133","GOT","edge[E10].definition#flag133",true],[6,"flag266","GOT","edge[E10].definition#flag266",true],[7,"flag533","GOT","edge[E10].definition#flag533",true]],"events":[{"event":"RESULT","tail":"word","head":"bridge_secondary","value":[15,true,true,true,true],"type":["int","bool","bool","bool","bool"],"unit":["frequency_code","64_bit_flag","133_flag","266_flag","533_flag"]}]}}
  "A.C10.E11": {"origin":{"key":"/cells/C10/E11","line":{"lines":[2698,2698],"byte_range":[194083,195096],"five":[1013,1,0,0,"0e0951a17a80"]},"payload":{"lines":[2698,2698],"byte_range":[194092,195095],"five":[1003,0,0,0,"dcaef559a48b"]},"decoded_short12":"2ddb2bc2108c"},"definition":{"key":"/edges/E11","line":{"lines":[2548,2548],"byte_range":[41163,41812],"five":[649,1,0,0,"c92eceebb41d"]},"payload":{"lines":[2548,2548],"byte_range":[41172,41811],"five":[639,0,0,0,"d8afb016938b"]},"decoded_short12":"a0375020275d"},"input":{"key":"/inputs/C10/selected","line":{"lines":[2560,2560],"byte_range":[45016,45300],"five":[284,1,0,0,"2d48fadd4a87"]},"payload":{"lines":[2560,2560],"byte_range":[45025,45299],"five":[274,0,0,0,"413971ef49fa"]},"decoded_short12":"169e96dff51b"},"fields":{"output":null,"type":"int","unit":"capability_bytes","view":"V1","cause":{"kind":"NOT_APPLICABLE","edge":"E11","operand":"layout","layout":"BR","allowed":["EP"],"path":["/cells/C10/E02"]},"order":[[1,"E02","GOT","/cells/C10/E02","BR"],[2,"E04","UNVISITED","/cells/C10/E04",null],[3,"size","UNVISITED","/edges/E11#size",null]],"events":[]}}
  "B.C10.E11": {"origin":{"key":"edge[E11].case_C10","line":{"lines":[2759,2759],"byte_range":[347561,348815],"five":[1254,1,0,0,"40bbeae37b51"]},"payload":{"lines":[2759,2759],"byte_range":[347574,348813],"five":[1239,0,0,0,"f15df9c7c045"]},"decoded_short12":"b8e4b7823ff2"},"definition":{"key":"edge[E11].definition","line":{"lines":[2749,2749],"byte_range":[335677,336469],"five":[792,1,0,0,"0e850318b169"]},"payload":{"lines":[2749,2749],"byte_range":[335722,336467],"five":[745,0,0,0,"8085bd85c79e"]},"decoded_short12":"641aa077d42f"},"input":{"key":"graph.input_C10.selected","line":{"lines":[2550,2550],"byte_range":[45919,46265],"five":[346,1,0,0,"6bd9b61136f3"]},"payload":{"lines":[2550,2550],"byte_range":[45938,46262],"five":[324,0,0,0,"3761f2d721a7"]},"decoded_short12":"169e96dff51b"},"fields":{"output":null,"type":"int","unit":"capability_bytes","view":"V1","cause":{"kind":"NOT_APPLICABLE","edge":"E11","operand":"layout","layout":"BR","allowed":["EP"],"path":["edge[E02].case_C10"]},"order":[[1,"E02","GOT","edge[E02].case_C10","BR"],[2,"E04","UNVISITED","edge[E04].case_C10",null],[3,"size","UNVISITED","edge[E11].definition#size",null]],"events":[]}}
  "A.C10.E12": {"origin":{"key":"/cells/C10/E12","line":{"lines":[2699,2699],"byte_range":[195096,196402],"five":[1306,1,0,0,"4a5c88180e9f"]},"payload":{"lines":[2699,2699],"byte_range":[195105,196401],"five":[1296,0,0,0,"bc5eefb0a5a5"]},"decoded_short12":"28c76d5ff7b0"},"definition":{"key":"/edges/E12","line":{"lines":[2549,2549],"byte_range":[41812,42474],"five":[662,1,0,0,"e8eeff493c23"]},"payload":{"lines":[2549,2549],"byte_range":[41821,42473],"five":[652,0,0,0,"421304bb917d"]},"decoded_short12":"90b1b937cd97"},"input":{"key":"/inputs/C10/selected","line":{"lines":[2560,2560],"byte_range":[45016,45300],"five":[284,1,0,0,"2d48fadd4a87"]},"payload":{"lines":[2560,2560],"byte_range":[45025,45299],"five":[274,0,0,0,"413971ef49fa"]},"decoded_short12":"169e96dff51b"},"fields":{"output":256,"type":"int","unit":"configuration_bytes","view":"V1","cause":null,"order":[[1,"reached_call","GOT","/inputs/C10/reached_call",true],[2,"call","GOT","/edges/E12#call","pci_cfg_space_size(dev)"],[3,"return","GOT","/edges/E12#return",256],[4,"store","GOT","/edges/E12#store",256]],"events":[{"event":"RESULT","tail":"reached_call","head":"cfg_size","value":256,"type":"int","unit":"configuration_bytes"}]}}
  "B.C10.E12": {"origin":{"key":"edge[E12].case_C10","line":{"lines":[2778,2778],"byte_range":[373961,375555],"five":[1594,1,0,0,"17246015cfb5"]},"payload":{"lines":[2778,2778],"byte_range":[373974,375553],"five":[1579,0,0,0,"1629d79a8ecc"]},"decoded_short12":"590f44dcbc5d"},"definition":{"key":"edge[E12].definition","line":{"lines":[2768,2768],"byte_range":[358818,359615],"five":[797,1,0,0,"959c6cbb20fe"]},"payload":{"lines":[2768,2768],"byte_range":[358867,359613],"five":[746,0,0,0,"3deb5aae11af"]},"decoded_short12":"723a979165c8"},"input":{"key":"graph.input_C10.selected","line":{"lines":[2550,2550],"byte_range":[45919,46265],"five":[346,1,0,0,"6bd9b61136f3"]},"payload":{"lines":[2550,2550],"byte_range":[45938,46262],"five":[324,0,0,0,"3761f2d721a7"]},"decoded_short12":"169e96dff51b"},"fields":{"output":256,"type":"int","unit":"configuration_bytes","view":"V1","cause":null,"order":[[1,"reached_call","GOT","graph.input_C10.reached_call",true],[2,"call","GOT","edge[E12].definition#call","pci_cfg_space_size(dev)"],[3,"return","GOT","edge[E12].definition#return",256],[4,"store","GOT","edge[E12].definition#store",256]],"events":[{"event":"RESULT","tail":"reached_call","head":"cfg_size","value":256,"type":"int","unit":"configuration_bytes"}]}}
  "A.C13.E01": {"origin":{"key":"/cells/C13/E01","line":{"lines":[2727,2727],"byte_range":[226837,227361],"five":[524,1,0,0,"31a85b639048"]},"payload":{"lines":[2727,2727],"byte_range":[226846,227360],"five":[514,0,0,0,"afae1c75b8df"]},"decoded_short12":"95dd167bd338"},"definition":{"key":"/edges/E01","line":{"lines":[2538,2538],"byte_range":[34584,35044],"five":[460,1,0,0,"d8bc70aed264"]},"payload":{"lines":[2538,2538],"byte_range":[34593,35043],"five":[450,0,0,0,"78e7eb807fd3"]},"decoded_short12":"d8bbcc0fe90f"},"input":{"key":"/inputs/C13/selected","line":{"lines":[2563,2563],"byte_range":[45874,46148],"five":[274,1,0,0,"092f1e7f6d83"]},"payload":{"lines":[2563,2563],"byte_range":[45883,46147],"five":[264,0,0,0,"793ef30be54a"]},"decoded_short12":"d6d0e9e9fc23"},"fields":{"output":"V1","type":"view_id","unit":"identity","view":"V1","cause":null,"order":[[1,"selected","GOT","/inputs/C13/selected","V1"]],"events":[{"event":"RESULT","tail":"case","head":"view","value":"V1","type":"view_id","unit":"identity"}]}}
  "B.C13.E01": {"origin":{"key":"edge[E01].case_C13","line":{"lines":[2572,2572],"byte_range":[57513,58176],"five":[663,1,0,0,"08cc58724956"]},"payload":{"lines":[2572,2572],"byte_range":[57526,58174],"five":[648,0,0,0,"541f6caf192f"]},"decoded_short12":"3ce9b1e553e6"},"definition":{"key":"edge[E01].definition","line":{"lines":[2559,2559],"byte_range":[48988,49557],"five":[569,1,0,0,"21b41593abf6"]},"payload":{"lines":[2559,2559],"byte_range":[49025,49555],"five":[530,0,0,0,"240e3645aceb"]},"decoded_short12":"51bbc6668c35"},"input":{"key":"graph.input_C13.selected","line":{"lines":[2553,2553],"byte_range":[46963,47299],"five":[336,1,0,0,"fbf754a516b4"]},"payload":{"lines":[2553,2553],"byte_range":[46982,47296],"five":[314,0,0,0,"ecb9404371f7"]},"decoded_short12":"d6d0e9e9fc23"},"fields":{"output":"V1","type":"view_id","unit":"identity","view":"V1","cause":null,"order":[[1,"selected","GOT","graph.input_C13.selected","V1"]],"events":[{"event":"RESULT","tail":"case","head":"view","value":"V1","type":"view_id","unit":"identity"}]}}
  "A.C13.E02": {"origin":{"key":"/cells/C13/E02","line":{"lines":[2728,2728],"byte_range":[227361,229026],"five":[1665,1,0,0,"3ca0b5f6e4bb"]},"payload":{"lines":[2728,2728],"byte_range":[227370,229025],"five":[1655,0,0,0,"f09e88dbd67b"]},"decoded_short12":"59d55653015c"},"definition":{"key":"/edges/E02","line":{"lines":[2539,2539],"byte_range":[35044,35806],"five":[762,1,0,0,"c6e50a68fa2e"]},"payload":{"lines":[2539,2539],"byte_range":[35053,35805],"five":[752,0,0,0,"e6b259150baf"]},"decoded_short12":"c993da00395a"},"input":{"key":"/inputs/C13/selected","line":{"lines":[2563,2563],"byte_range":[45874,46148],"five":[274,1,0,0,"092f1e7f6d83"]},"payload":{"lines":[2563,2563],"byte_range":[45883,46147],"five":[264,0,0,0,"793ef30be54a"]},"decoded_short12":"d6d0e9e9fc23"},"fields":{"output":null,"type":"layout_tag","unit":"category","view":"V1","cause":{"kind":"MISSING","edge":"E02","operand":"I","path":["/inputs/C13/views/V1/I"]},"order":[[1,"E01","GOT","/cells/C13/E01","V1"],[2,"I","VISITED_EMPTY","/inputs/C13/views/V1/I",null],[3,"is_pcix","UNVISITED","/edges/E02#is_pcix",null],[4,"H","UNVISITED","/inputs/C13/views/V1/H",null],[5,"header_code","UNVISITED","/edges/E02#header_code",null],[6,"header_layout","UNVISITED","/edges/E02#header_layout",null]],"events":[]}}
  "B.C13.E02": {"origin":{"key":"edge[E02].case_C13","line":{"lines":[2591,2591],"byte_range":[86623,88649],"five":[2026,1,0,0,"3681aa653aaf"]},"payload":{"lines":[2591,2591],"byte_range":[86636,88647],"five":[2011,0,0,0,"fb49abe80fe9"]},"decoded_short12":"47a153fe05ef"},"definition":{"key":"edge[E02].definition","line":{"lines":[2578,2578],"byte_range":[61492,62431],"five":[939,1,0,0,"5cbe2f2e6f4e"]},"payload":{"lines":[2578,2578],"byte_range":[61531,62429],"five":[898,0,0,0,"58a371e31315"]},"decoded_short12":"7a050f80f605"},"input":{"key":"graph.input_C13.selected","line":{"lines":[2553,2553],"byte_range":[46963,47299],"five":[336,1,0,0,"fbf754a516b4"]},"payload":{"lines":[2553,2553],"byte_range":[46982,47296],"five":[314,0,0,0,"ecb9404371f7"]},"decoded_short12":"d6d0e9e9fc23"},"fields":{"output":null,"type":"layout_tag","unit":"category","view":"V1","cause":{"kind":"MISSING","edge":"E02","operand":"I","path":["graph.input_C13.views.V1.I"]},"order":[[1,"E01","GOT","edge[E01].case_C13","V1"],[2,"I","VISITED_EMPTY","graph.input_C13.views.V1.I",null],[3,"is_pcix","UNVISITED","edge[E02].definition#is_pcix",null],[4,"H","UNVISITED","graph.input_C13.views.V1.H",null],[5,"header_code","UNVISITED","edge[E02].definition#header_code",null],[6,"header_layout","UNVISITED","edge[E02].definition#header_layout",null]],"events":[]}}
  "A.C13.E03": {"origin":{"key":"/cells/C13/E03","line":{"lines":[2729,2729],"byte_range":[229026,229750],"five":[724,1,0,0,"5e9a449b0da7"]},"payload":{"lines":[2729,2729],"byte_range":[229035,229749],"five":[714,0,0,0,"2587075a3ede"]},"decoded_short12":"6d08a8859ff9"},"definition":{"key":"/edges/E03","line":{"lines":[2540,2540],"byte_range":[35806,36378],"five":[572,1,0,0,"3bfc38e266bb"]},"payload":{"lines":[2540,2540],"byte_range":[35815,36377],"five":[562,0,0,0,"db031d655a8a"]},"decoded_short12":"9f3047c3fb70"},"input":{"key":"/inputs/C13/selected","line":{"lines":[2563,2563],"byte_range":[45874,46148],"five":[274,1,0,0,"092f1e7f6d83"]},"payload":{"lines":[2563,2563],"byte_range":[45883,46147],"five":[264,0,0,0,"793ef30be54a"]},"decoded_short12":"d6d0e9e9fc23"},"fields":{"output":null,"type":"u16","unit":"configuration_word","view":"V1","cause":{"kind":"MISSING","edge":"E02","operand":"I","path":["/cells/C13/E02","/inputs/C13/views/V1/I"]},"order":[[1,"E02","VISITED_EMPTY","/cells/C13/E02",null],[2,"W","UNVISITED","/inputs/C13/views/V1/W",null]],"events":[]}}
  "B.C13.E03": {"origin":{"key":"edge[E03].case_C13","line":{"lines":[2610,2610],"byte_range":[110201,111108],"five":[907,1,0,0,"80dc23d3e514"]},"payload":{"lines":[2610,2610],"byte_range":[110214,111106],"five":[892,0,0,0,"de37b41a5732"]},"decoded_short12":"cef3a27fd2fb"},"definition":{"key":"edge[E03].definition","line":{"lines":[2597,2597],"byte_range":[98709,99420],"five":[711,1,0,0,"8a2a20854763"]},"payload":{"lines":[2597,2597],"byte_range":[98748,99418],"five":[670,0,0,0,"93c258f50540"]},"decoded_short12":"8464ffcd3b26"},"input":{"key":"graph.input_C13.selected","line":{"lines":[2553,2553],"byte_range":[46963,47299],"five":[336,1,0,0,"fbf754a516b4"]},"payload":{"lines":[2553,2553],"byte_range":[46982,47296],"five":[314,0,0,0,"ecb9404371f7"]},"decoded_short12":"d6d0e9e9fc23"},"fields":{"output":null,"type":"u16","unit":"configuration_word","view":"V1","cause":{"kind":"MISSING","edge":"E02","operand":"I","path":["edge[E02].case_C13","graph.input_C13.views.V1.I"]},"order":[[1,"E02","VISITED_EMPTY","edge[E02].case_C13",null],[2,"W","UNVISITED","graph.input_C13.views.V1.W",null]],"events":[]}}
  "A.C13.E04": {"origin":{"key":"/cells/C13/E04","line":{"lines":[2730,2730],"byte_range":[229750,230729],"five":[979,1,0,0,"1d9cefd9dc02"]},"payload":{"lines":[2730,2730],"byte_range":[229759,230728],"five":[969,0,0,0,"35a0dbe22f1b"]},"decoded_short12":"8c9bc9ac614a"},"definition":{"key":"/edges/E04","line":{"lines":[2541,2541],"byte_range":[36378,36952],"five":[574,1,0,0,"945d198935dc"]},"payload":{"lines":[2541,2541],"byte_range":[36387,36951],"five":[564,0,0,0,"8e6bcf6c1d80"]},"decoded_short12":"6c79002a0e69"},"input":{"key":"/inputs/C13/selected","line":{"lines":[2563,2563],"byte_range":[45874,46148],"five":[274,1,0,0,"092f1e7f6d83"]},"payload":{"lines":[2563,2563],"byte_range":[45883,46147],"five":[264,0,0,0,"793ef30be54a"]},"decoded_short12":"d6d0e9e9fc23"},"fields":{"output":null,"type":"int","unit":"version_code","view":"V1","cause":{"kind":"MISSING","edge":"E02","operand":"I","path":["/cells/C13/E02","/inputs/C13/views/V1/I"]},"order":[[1,"E02","VISITED_EMPTY","/cells/C13/E02",null],[2,"E03","UNVISITED","/cells/C13/E03",null],[3,"version","UNVISITED","/edges/E04#version",null]],"events":[]}}
  "B.C13.E04": {"origin":{"key":"edge[E04].case_C13","line":{"lines":[2629,2629],"byte_range":[130431,131637],"five":[1206,1,0,0,"37ebab36e5d0"]},"payload":{"lines":[2629,2629],"byte_range":[130444,131635],"five":[1191,0,0,0,"78ef0ec411d7"]},"decoded_short12":"1368e5298e72"},"definition":{"key":"edge[E04].definition","line":{"lines":[2616,2616],"byte_range":[115542,116252],"five":[710,1,0,0,"b99e159682e3"]},"payload":{"lines":[2616,2616],"byte_range":[115582,116250],"five":[668,0,0,0,"d85c4a666d1e"]},"decoded_short12":"866b30986a7c"},"input":{"key":"graph.input_C13.selected","line":{"lines":[2553,2553],"byte_range":[46963,47299],"five":[336,1,0,0,"fbf754a516b4"]},"payload":{"lines":[2553,2553],"byte_range":[46982,47296],"five":[314,0,0,0,"ecb9404371f7"]},"decoded_short12":"d6d0e9e9fc23"},"fields":{"output":null,"type":"int","unit":"version_code","view":"V1","cause":{"kind":"MISSING","edge":"E02","operand":"I","path":["edge[E02].case_C13","graph.input_C13.views.V1.I"]},"order":[[1,"E02","VISITED_EMPTY","edge[E02].case_C13",null],[2,"E03","UNVISITED","edge[E03].case_C13",null],[3,"version","UNVISITED","edge[E04].definition#version",null]],"events":[]}}
  "A.C13.E05": {"origin":{"key":"/cells/C13/E05","line":{"lines":[2731,2731],"byte_range":[230729,232015],"five":[1286,1,0,0,"df3a3d6e0f13"]},"payload":{"lines":[2731,2731],"byte_range":[230738,232014],"five":[1276,0,0,0,"84910008168c"]},"decoded_short12":"08eb195ce18c"},"definition":{"key":"/edges/E05","line":{"lines":[2542,2542],"byte_range":[36952,37560],"five":[608,1,0,0,"a4254534a160"]},"payload":{"lines":[2542,2542],"byte_range":[36961,37559],"five":[598,0,0,0,"9d200fcd9f46"]},"decoded_short12":"30fc548d0e1b"},"input":{"key":"/inputs/C13/selected","line":{"lines":[2563,2563],"byte_range":[45874,46148],"five":[274,1,0,0,"092f1e7f6d83"]},"payload":{"lines":[2563,2563],"byte_range":[45883,46147],"five":[264,0,0,0,"793ef30be54a"]},"decoded_short12":"d6d0e9e9fc23"},"fields":{"output":null,"type":["int","int"],"unit":["read_code","bytes"],"view":"V1","cause":{"kind":"MISSING","edge":"E02","operand":"I","path":["/cells/C13/E02","/inputs/C13/views/V1/I"]},"order":[[1,"E02","VISITED_EMPTY","/cells/C13/E02",null],[2,"E03","UNVISITED","/cells/C13/E03",null],[3,"selection_code","UNVISITED","/edges/E05#selection_code",null],[4,"quantity","UNVISITED","/edges/E05#quantity",null]],"events":[]}}
  "B.C13.E05": {"origin":{"key":"edge[E05].case_C13","line":{"lines":[2648,2648],"byte_range":[156970,158532],"five":[1562,1,0,0,"22e89ff33616"]},"payload":{"lines":[2648,2648],"byte_range":[156983,158530],"five":[1547,0,0,0,"f5aaf9948ab1"]},"decoded_short12":"a11e1f1582a5"},"definition":{"key":"edge[E05].definition","line":{"lines":[2635,2635],"byte_range":[137572,138329],"five":[757,1,0,0,"a2beb854a7f9"]},"payload":{"lines":[2635,2635],"byte_range":[137615,138327],"five":[712,0,0,0,"1c854f65e456"]},"decoded_short12":"248d6cb6bb29"},"input":{"key":"graph.input_C13.selected","line":{"lines":[2553,2553],"byte_range":[46963,47299],"five":[336,1,0,0,"fbf754a516b4"]},"payload":{"lines":[2553,2553],"byte_range":[46982,47296],"five":[314,0,0,0,"ecb9404371f7"]},"decoded_short12":"d6d0e9e9fc23"},"fields":{"output":null,"type":["int","int"],"unit":["read_code","bytes"],"view":"V1","cause":{"kind":"MISSING","edge":"E02","operand":"I","path":["edge[E02].case_C13","graph.input_C13.views.V1.I"]},"order":[[1,"E02","VISITED_EMPTY","edge[E02].case_C13",null],[2,"E03","UNVISITED","edge[E03].case_C13",null],[3,"selection_code","UNVISITED","edge[E05].definition#selection_code",null],[4,"quantity","UNVISITED","edge[E05].definition#quantity",null]],"events":[]}}
  "A.C13.E06": {"origin":{"key":"/cells/C13/E06","line":{"lines":[2732,2732],"byte_range":[232015,233347],"five":[1332,1,0,0,"d2cd6f3a68be"]},"payload":{"lines":[2732,2732],"byte_range":[232024,233346],"five":[1322,0,0,0,"60488e0f9055"]},"decoded_short12":"4d932613994a"},"definition":{"key":"/edges/E06","line":{"lines":[2543,2543],"byte_range":[37560,38221],"five":[661,1,0,0,"15afa0c564fd"]},"payload":{"lines":[2543,2543],"byte_range":[37569,38220],"five":[651,0,0,0,"45f36f6da13e"]},"decoded_short12":"350d280bfef9"},"input":{"key":"/inputs/C13/selected","line":{"lines":[2563,2563],"byte_range":[45874,46148],"five":[274,1,0,0,"092f1e7f6d83"]},"payload":{"lines":[2563,2563],"byte_range":[45883,46147],"five":[264,0,0,0,"793ef30be54a"]},"decoded_short12":"d6d0e9e9fc23"},"fields":{"output":null,"type":["int","int"],"unit":["split_code","transactions"],"view":"V1","cause":{"kind":"MISSING","edge":"E02","operand":"I","path":["/cells/C13/E02","/inputs/C13/views/V1/I"]},"order":[[1,"E02","VISITED_EMPTY","/cells/C13/E02",null],[2,"E03","UNVISITED","/cells/C13/E03",null],[3,"selection_code","UNVISITED","/edges/E06#selection_code",null],[4,"quantity","UNVISITED","/edges/E06#quantity",null]],"events":[]}}
  "B.C13.E06": {"origin":{"key":"edge[E06].case_C13","line":{"lines":[2667,2667],"byte_range":[186208,187824],"five":[1616,1,0,0,"c1aae827665b"]},"payload":{"lines":[2667,2667],"byte_range":[186221,187822],"five":[1601,0,0,0,"a9c7e842970c"]},"decoded_short12":"f4161a5d7594"},"definition":{"key":"edge[E06].definition","line":{"lines":[2654,2654],"byte_range":[166341,167160],"five":[819,1,0,0,"fe888d80a671"]},"payload":{"lines":[2654,2654],"byte_range":[166385,167158],"five":[773,0,0,0,"a42185ef341d"]},"decoded_short12":"b668fbb06567"},"input":{"key":"graph.input_C13.selected","line":{"lines":[2553,2553],"byte_range":[46963,47299],"five":[336,1,0,0,"fbf754a516b4"]},"payload":{"lines":[2553,2553],"byte_range":[46982,47296],"five":[314,0,0,0,"ecb9404371f7"]},"decoded_short12":"d6d0e9e9fc23"},"fields":{"output":null,"type":["int","int"],"unit":["split_code","transactions"],"view":"V1","cause":{"kind":"MISSING","edge":"E02","operand":"I","path":["edge[E02].case_C13","graph.input_C13.views.V1.I"]},"order":[[1,"E02","VISITED_EMPTY","edge[E02].case_C13",null],[2,"E03","UNVISITED","edge[E03].case_C13",null],[3,"selection_code","UNVISITED","edge[E06].definition#selection_code",null],[4,"quantity","UNVISITED","edge[E06].definition#quantity",null]],"events":[]}}
  "A.C13.E07": {"origin":{"key":"/cells/C13/E07","line":{"lines":[2733,2733],"byte_range":[233347,234078],"five":[731,1,0,0,"c03621c4977d"]},"payload":{"lines":[2733,2733],"byte_range":[233356,234077],"five":[721,0,0,0,"519b950f4af2"]},"decoded_short12":"7f8491188893"},"definition":{"key":"/edges/E07","line":{"lines":[2544,2544],"byte_range":[38221,38812],"five":[591,1,0,0,"fd1b8bd7bfbf"]},"payload":{"lines":[2544,2544],"byte_range":[38230,38811],"five":[581,0,0,0,"5c16864d81b7"]},"decoded_short12":"a16933520a7b"},"input":{"key":"/inputs/C13/selected","line":{"lines":[2563,2563],"byte_range":[45874,46148],"five":[274,1,0,0,"092f1e7f6d83"]},"payload":{"lines":[2563,2563],"byte_range":[45883,46147],"five":[264,0,0,0,"793ef30be54a"]},"decoded_short12":"d6d0e9e9fc23"},"fields":{"output":null,"type":"u32","unit":"configuration_dword","view":"V1","cause":{"kind":"MISSING","edge":"E02","operand":"I","path":["/cells/C13/E02","/inputs/C13/views/V1/I"]},"order":[[1,"E02","VISITED_EMPTY","/cells/C13/E02",null],[2,"S","UNVISITED","/inputs/C13/views/V1/S",null]],"events":[]}}
  "B.C13.E07": {"origin":{"key":"edge[E07].case_C13","line":{"lines":[2686,2686],"byte_range":[207627,208541],"five":[914,1,0,0,"eda7c0eec982"]},"payload":{"lines":[2686,2686],"byte_range":[207640,208539],"five":[899,0,0,0,"2d3424b505a7"]},"decoded_short12":"f63b4271ce78"},"definition":{"key":"edge[E07].definition","line":{"lines":[2673,2673],"byte_range":[195871,196603],"five":[732,1,0,0,"a7c95de83ae0"]},"payload":{"lines":[2673,2673],"byte_range":[195912,196601],"five":[689,0,0,0,"654bc9fa1da4"]},"decoded_short12":"340eee4c815b"},"input":{"key":"graph.input_C13.selected","line":{"lines":[2553,2553],"byte_range":[46963,47299],"five":[336,1,0,0,"fbf754a516b4"]},"payload":{"lines":[2553,2553],"byte_range":[46982,47296],"five":[314,0,0,0,"ecb9404371f7"]},"decoded_short12":"d6d0e9e9fc23"},"fields":{"output":null,"type":"u32","unit":"configuration_dword","view":"V1","cause":{"kind":"MISSING","edge":"E02","operand":"I","path":["edge[E02].case_C13","graph.input_C13.views.V1.I"]},"order":[[1,"E02","VISITED_EMPTY","edge[E02].case_C13",null],[2,"S","UNVISITED","graph.input_C13.views.V1.S",null]],"events":[]}}
  "A.C13.E08": {"origin":{"key":"/cells/C13/E08","line":{"lines":[2734,2734],"byte_range":[234078,235651],"five":[1573,1,0,0,"bc565080d7f6"]},"payload":{"lines":[2734,2734],"byte_range":[234087,235650],"five":[1563,0,0,0,"465c5c42f55e"]},"decoded_short12":"16cb8caa133a"},"definition":{"key":"/edges/E08","line":{"lines":[2545,2545],"byte_range":[38812,39543],"five":[731,1,0,0,"ce9c12217fbb"]},"payload":{"lines":[2545,2545],"byte_range":[38821,39542],"five":[721,0,0,0,"d9a0862ef64a"]},"decoded_short12":"6d560709cb27"},"input":{"key":"/inputs/C13/selected","line":{"lines":[2563,2563],"byte_range":[45874,46148],"five":[274,1,0,0,"092f1e7f6d83"]},"payload":{"lines":[2563,2563],"byte_range":[45883,46147],"five":[264,0,0,0,"793ef30be54a"]},"decoded_short12":"d6d0e9e9fc23"},"fields":{"output":null,"type":["u32","u32","u32"],"unit":["designed_read_code","designed_split_code","cumulative_read_code"],"view":"V1","cause":{"kind":"MISSING","edge":"E02","operand":"I","path":["/cells/C13/E02","/inputs/C13/views/V1/I"]},"order":[[1,"E02","VISITED_EMPTY","/cells/C13/E02",null],[2,"E07","UNVISITED","/cells/C13/E07",null],[3,"designed_read","UNVISITED","/edges/E08#designed_read",null],[4,"designed_split","UNVISITED","/edges/E08#designed_split",null],[5,"cumulative_read","UNVISITED","/edges/E08#cumulative_read",null]],"events":[]}}
  "B.C13.E08": {"origin":{"key":"edge[E08].case_C13","line":{"lines":[2705,2705],"byte_range":[237552,239483],"five":[1931,1,0,0,"c6a1a104fbab"]},"payload":{"lines":[2705,2705],"byte_range":[237565,239481],"five":[1916,0,0,0,"58555ceb0331"]},"decoded_short12":"6a57eb79bc73"},"definition":{"key":"edge[E08].definition","line":{"lines":[2692,2692],"byte_range":[213031,213911],"five":[880,1,0,0,"8569cd864446"]},"payload":{"lines":[2692,2692],"byte_range":[213074,213909],"five":[835,0,0,0,"cc687f1dc3ff"]},"decoded_short12":"086450e6c119"},"input":{"key":"graph.input_C13.selected","line":{"lines":[2553,2553],"byte_range":[46963,47299],"five":[336,1,0,0,"fbf754a516b4"]},"payload":{"lines":[2553,2553],"byte_range":[46982,47296],"five":[314,0,0,0,"ecb9404371f7"]},"decoded_short12":"d6d0e9e9fc23"},"fields":{"output":null,"type":["u32","u32","u32"],"unit":["designed_read_code","designed_split_code","cumulative_read_code"],"view":"V1","cause":{"kind":"MISSING","edge":"E02","operand":"I","path":["edge[E02].case_C13","graph.input_C13.views.V1.I"]},"order":[[1,"E02","VISITED_EMPTY","edge[E02].case_C13",null],[2,"E07","UNVISITED","edge[E07].case_C13",null],[3,"designed_read","UNVISITED","edge[E08].definition#designed_read",null],[4,"designed_split","UNVISITED","edge[E08].definition#designed_split",null],[5,"cumulative_read","UNVISITED","edge[E08].definition#cumulative_read",null]],"events":[]}}
  "A.C13.E09": {"origin":{"key":"/cells/C13/E09","line":{"lines":[2735,2735],"byte_range":[235651,237432],"five":[1781,1,0,0,"3d13a92b2cf2"]},"payload":{"lines":[2735,2735],"byte_range":[235660,237431],"five":[1771,0,0,0,"49cb8e9e2fb9"]},"decoded_short12":"7b3444ac0106"},"definition":{"key":"/edges/E09","line":{"lines":[2546,2546],"byte_range":[39543,40363],"five":[820,1,0,0,"397fce921f12"]},"payload":{"lines":[2546,2546],"byte_range":[39552,40362],"five":[810,0,0,0,"9bd8153234c7"]},"decoded_short12":"0a251e96ad5c"},"input":{"key":"/inputs/C13/selected","line":{"lines":[2563,2563],"byte_range":[45874,46148],"five":[274,1,0,0,"092f1e7f6d83"]},"payload":{"lines":[2563,2563],"byte_range":[45883,46147],"five":[264,0,0,0,"793ef30be54a"]},"decoded_short12":"d6d0e9e9fc23"},"fields":{"output":null,"type":"bool","unit":"fits_codes","view":"V1","cause":{"kind":"MISSING","edge":"E02","operand":"I","path":["/cells/C13/E02","/inputs/C13/views/V1/I"]},"order":[[1,"E02","VISITED_EMPTY","/cells/C13/E02",null],[2,"E05","UNVISITED","/cells/C13/E05",null],[3,"E08","UNVISITED","/cells/C13/E08",null],[4,"read_exceeds","UNVISITED","/edges/E09#read_exceeds",null],[5,"E06","UNVISITED","/cells/C13/E06",null],[6,"split_fits","UNVISITED","/edges/E09#split_fits",null]],"events":[]}}
  "B.C13.E09": {"origin":{"key":"edge[E09].case_C13","line":{"lines":[2724,2724],"byte_range":[275914,278061],"five":[2147,1,0,0,"eb6f353df2fc"]},"payload":{"lines":[2724,2724],"byte_range":[275927,278059],"five":[2132,0,0,0,"35e1cc04e3a4"]},"decoded_short12":"6429b1523589"},"definition":{"key":"edge[E09].definition","line":{"lines":[2711,2711],"byte_range":[249208,250209],"five":[1001,1,0,0,"244388c94c86"]},"payload":{"lines":[2711,2711],"byte_range":[249257,250207],"five":[950,0,0,0,"9794f4cbb867"]},"decoded_short12":"52d5405d1536"},"input":{"key":"graph.input_C13.selected","line":{"lines":[2553,2553],"byte_range":[46963,47299],"five":[336,1,0,0,"fbf754a516b4"]},"payload":{"lines":[2553,2553],"byte_range":[46982,47296],"five":[314,0,0,0,"ecb9404371f7"]},"decoded_short12":"d6d0e9e9fc23"},"fields":{"output":null,"type":"bool","unit":"fits_codes","view":"V1","cause":{"kind":"MISSING","edge":"E02","operand":"I","path":["edge[E02].case_C13","graph.input_C13.views.V1.I"]},"order":[[1,"E02","VISITED_EMPTY","edge[E02].case_C13",null],[2,"E05","UNVISITED","edge[E05].case_C13",null],[3,"E08","UNVISITED","edge[E08].case_C13",null],[4,"read_exceeds","UNVISITED","edge[E09].definition#read_exceeds",null],[5,"E06","UNVISITED","edge[E06].case_C13",null],[6,"split_fits","UNVISITED","edge[E09].definition#split_fits",null]],"events":[]}}
  "A.C13.E10": {"origin":{"key":"/cells/C13/E10","line":{"lines":[2736,2736],"byte_range":[237432,239477],"five":[2045,1,0,0,"f776bcf026eb"]},"payload":{"lines":[2736,2736],"byte_range":[237441,239476],"five":[2035,0,0,0,"5d5757074a44"]},"decoded_short12":"c020f94ce84c"},"definition":{"key":"/edges/E10","line":{"lines":[2547,2547],"byte_range":[40363,41163],"five":[800,1,0,0,"4bbc6bccfd04"]},"payload":{"lines":[2547,2547],"byte_range":[40372,41162],"five":[790,0,0,0,"4b0544338f81"]},"decoded_short12":"780553ab01e8"},"input":{"key":"/inputs/C13/selected","line":{"lines":[2563,2563],"byte_range":[45874,46148],"five":[274,1,0,0,"092f1e7f6d83"]},"payload":{"lines":[2563,2563],"byte_range":[45883,46147],"five":[264,0,0,0,"793ef30be54a"]},"decoded_short12":"d6d0e9e9fc23"},"fields":{"output":null,"type":["int","bool","bool","bool","bool"],"unit":["frequency_code","64_bit_flag","133_flag","266_flag","533_flag"],"view":"V1","cause":{"kind":"MISSING","edge":"E02","operand":"I","path":["/cells/C13/E02","/inputs/C13/views/V1/I"]},"order":[[1,"E02","VISITED_EMPTY","/cells/C13/E02",null],[2,"E03","UNVISITED","/cells/C13/E03",null],[3,"frequency","UNVISITED","/edges/E10#frequency",null],[4,"bit64","UNVISITED","/edges/E10#bit64",null],[5,"flag133","UNVISITED","/edges/E10#flag133",null],[6,"flag266","UNVISITED","/edges/E10#flag266",null],[7,"flag533","UNVISITED","/edges/E10#flag533",null]],"events":[]}}
  "B.C13.E10": {"origin":{"key":"edge[E10].case_C13","line":{"lines":[2743,2743],"byte_range":[320429,322949],"five":[2520,1,0,0,"3a33fecad463"]},"payload":{"lines":[2743,2743],"byte_range":[320442,322947],"five":[2505,0,0,0,"d5313cff4cd0"]},"decoded_short12":"e51166c6b1a1"},"definition":{"key":"edge[E10].definition","line":{"lines":[2730,2730],"byte_range":[288857,289826],"five":[969,1,0,0,"2222dade139b"]},"payload":{"lines":[2730,2730],"byte_range":[288906,289824],"five":[918,0,0,0,"3c8f9f455a4d"]},"decoded_short12":"e665058ae4f6"},"input":{"key":"graph.input_C13.selected","line":{"lines":[2553,2553],"byte_range":[46963,47299],"five":[336,1,0,0,"fbf754a516b4"]},"payload":{"lines":[2553,2553],"byte_range":[46982,47296],"five":[314,0,0,0,"ecb9404371f7"]},"decoded_short12":"d6d0e9e9fc23"},"fields":{"output":null,"type":["int","bool","bool","bool","bool"],"unit":["frequency_code","64_bit_flag","133_flag","266_flag","533_flag"],"view":"V1","cause":{"kind":"MISSING","edge":"E02","operand":"I","path":["edge[E02].case_C13","graph.input_C13.views.V1.I"]},"order":[[1,"E02","VISITED_EMPTY","edge[E02].case_C13",null],[2,"E03","UNVISITED","edge[E03].case_C13",null],[3,"frequency","UNVISITED","edge[E10].definition#frequency",null],[4,"bit64","UNVISITED","edge[E10].definition#bit64",null],[5,"flag133","UNVISITED","edge[E10].definition#flag133",null],[6,"flag266","UNVISITED","edge[E10].definition#flag266",null],[7,"flag533","UNVISITED","edge[E10].definition#flag533",null]],"events":[]}}
  "A.C13.E11": {"origin":{"key":"/cells/C13/E11","line":{"lines":[2737,2737],"byte_range":[239477,240482],"five":[1005,1,0,0,"1907ff9e6ed8"]},"payload":{"lines":[2737,2737],"byte_range":[239486,240481],"five":[995,0,0,0,"199909036a41"]},"decoded_short12":"31202d0b0e94"},"definition":{"key":"/edges/E11","line":{"lines":[2548,2548],"byte_range":[41163,41812],"five":[649,1,0,0,"c92eceebb41d"]},"payload":{"lines":[2548,2548],"byte_range":[41172,41811],"five":[639,0,0,0,"d8afb016938b"]},"decoded_short12":"a0375020275d"},"input":{"key":"/inputs/C13/selected","line":{"lines":[2563,2563],"byte_range":[45874,46148],"five":[274,1,0,0,"092f1e7f6d83"]},"payload":{"lines":[2563,2563],"byte_range":[45883,46147],"five":[264,0,0,0,"793ef30be54a"]},"decoded_short12":"d6d0e9e9fc23"},"fields":{"output":null,"type":"int","unit":"capability_bytes","view":"V1","cause":{"kind":"MISSING","edge":"E02","operand":"I","path":["/cells/C13/E02","/inputs/C13/views/V1/I"]},"order":[[1,"E02","VISITED_EMPTY","/cells/C13/E02",null],[2,"E04","UNVISITED","/cells/C13/E04",null],[3,"size","UNVISITED","/edges/E11#size",null]],"events":[]}}
  "B.C13.E11": {"origin":{"key":"edge[E11].case_C13","line":{"lines":[2762,2762],"byte_range":[351357,352599],"five":[1242,1,0,0,"3af8d2d401f1"]},"payload":{"lines":[2762,2762],"byte_range":[351370,352597],"five":[1227,0,0,0,"c0a75bd753f0"]},"decoded_short12":"1b04e60cf10a"},"definition":{"key":"edge[E11].definition","line":{"lines":[2749,2749],"byte_range":[335677,336469],"five":[792,1,0,0,"0e850318b169"]},"payload":{"lines":[2749,2749],"byte_range":[335722,336467],"five":[745,0,0,0,"8085bd85c79e"]},"decoded_short12":"641aa077d42f"},"input":{"key":"graph.input_C13.selected","line":{"lines":[2553,2553],"byte_range":[46963,47299],"five":[336,1,0,0,"fbf754a516b4"]},"payload":{"lines":[2553,2553],"byte_range":[46982,47296],"five":[314,0,0,0,"ecb9404371f7"]},"decoded_short12":"d6d0e9e9fc23"},"fields":{"output":null,"type":"int","unit":"capability_bytes","view":"V1","cause":{"kind":"MISSING","edge":"E02","operand":"I","path":["edge[E02].case_C13","graph.input_C13.views.V1.I"]},"order":[[1,"E02","VISITED_EMPTY","edge[E02].case_C13",null],[2,"E04","UNVISITED","edge[E04].case_C13",null],[3,"size","UNVISITED","edge[E11].definition#size",null]],"events":[]}}
  "A.C13.E12": {"origin":{"key":"/cells/C13/E12","line":{"lines":[2738,2738],"byte_range":[240482,241788],"five":[1306,1,0,0,"7cbcfdf7b7d0"]},"payload":{"lines":[2738,2738],"byte_range":[240491,241787],"five":[1296,0,0,0,"79920432b888"]},"decoded_short12":"4ca4f5981e6f"},"definition":{"key":"/edges/E12","line":{"lines":[2549,2549],"byte_range":[41812,42474],"five":[662,1,0,0,"e8eeff493c23"]},"payload":{"lines":[2549,2549],"byte_range":[41821,42473],"five":[652,0,0,0,"421304bb917d"]},"decoded_short12":"90b1b937cd97"},"input":{"key":"/inputs/C13/selected","line":{"lines":[2563,2563],"byte_range":[45874,46148],"five":[274,1,0,0,"092f1e7f6d83"]},"payload":{"lines":[2563,2563],"byte_range":[45883,46147],"five":[264,0,0,0,"793ef30be54a"]},"decoded_short12":"d6d0e9e9fc23"},"fields":{"output":256,"type":"int","unit":"configuration_bytes","view":"V1","cause":null,"order":[[1,"reached_call","GOT","/inputs/C13/reached_call",true],[2,"call","GOT","/edges/E12#call","pci_cfg_space_size(dev)"],[3,"return","GOT","/edges/E12#return",256],[4,"store","GOT","/edges/E12#store",256]],"events":[{"event":"RESULT","tail":"reached_call","head":"cfg_size","value":256,"type":"int","unit":"configuration_bytes"}]}}
  "B.C13.E12": {"origin":{"key":"edge[E12].case_C13","line":{"lines":[2781,2781],"byte_range":[378743,380337],"five":[1594,1,0,0,"91772e63e320"]},"payload":{"lines":[2781,2781],"byte_range":[378756,380335],"five":[1579,0,0,0,"0e2af32e2a17"]},"decoded_short12":"16ff3f44dc25"},"definition":{"key":"edge[E12].definition","line":{"lines":[2768,2768],"byte_range":[358818,359615],"five":[797,1,0,0,"959c6cbb20fe"]},"payload":{"lines":[2768,2768],"byte_range":[358867,359613],"five":[746,0,0,0,"3deb5aae11af"]},"decoded_short12":"723a979165c8"},"input":{"key":"graph.input_C13.selected","line":{"lines":[2553,2553],"byte_range":[46963,47299],"five":[336,1,0,0,"fbf754a516b4"]},"payload":{"lines":[2553,2553],"byte_range":[46982,47296],"five":[314,0,0,0,"ecb9404371f7"]},"decoded_short12":"d6d0e9e9fc23"},"fields":{"output":256,"type":"int","unit":"configuration_bytes","view":"V1","cause":null,"order":[[1,"reached_call","GOT","graph.input_C13.reached_call",true],[2,"call","GOT","edge[E12].definition#call","pci_cfg_space_size(dev)"],[3,"return","GOT","edge[E12].definition#return",256],[4,"store","GOT","edge[E12].definition#store",256]],"events":[{"event":"RESULT","tail":"reached_call","head":"cfg_size","value":256,"type":"int","unit":"configuration_bytes"}]}}
  "A.C15.E01": {"origin":{"key":"/cells/C15/E01","line":{"lines":[2753,2753],"byte_range":[256738,257262],"five":[524,1,0,0,"fbfaa0df4564"]},"payload":{"lines":[2753,2753],"byte_range":[256747,257261],"five":[514,0,0,0,"75e394a1cf95"]},"decoded_short12":"08b67ca2c5e3"},"definition":{"key":"/edges/E01","line":{"lines":[2538,2538],"byte_range":[34584,35044],"five":[460,1,0,0,"d8bc70aed264"]},"payload":{"lines":[2538,2538],"byte_range":[34593,35043],"five":[450,0,0,0,"78e7eb807fd3"]},"decoded_short12":"d8bbcc0fe90f"},"input":{"key":"/inputs/C15/selected","line":{"lines":[2565,2565],"byte_range":[46419,46699],"five":[280,1,0,0,"460ad4f42e4e"]},"payload":{"lines":[2565,2565],"byte_range":[46428,46698],"five":[270,0,0,0,"aa474a57100f"]},"decoded_short12":"b1434ee32899"},"fields":{"output":"V0","type":"view_id","unit":"identity","view":"V0","cause":null,"order":[[1,"selected","GOT","/inputs/C15/selected","V0"]],"events":[{"event":"RESULT","tail":"case","head":"view","value":"V0","type":"view_id","unit":"identity"}]}}
  "B.C15.E01": {"origin":{"key":"edge[E01].case_C15","line":{"lines":[2574,2574],"byte_range":[58839,59502],"five":[663,1,0,0,"95b6639fe950"]},"payload":{"lines":[2574,2574],"byte_range":[58852,59500],"five":[648,0,0,0,"d82034199a47"]},"decoded_short12":"6eeb37616176"},"definition":{"key":"edge[E01].definition","line":{"lines":[2559,2559],"byte_range":[48988,49557],"five":[569,1,0,0,"21b41593abf6"]},"payload":{"lines":[2559,2559],"byte_range":[49025,49555],"five":[530,0,0,0,"240e3645aceb"]},"decoded_short12":"51bbc6668c35"},"input":{"key":"graph.input_C15.selected","line":{"lines":[2555,2555],"byte_range":[47632,47974],"five":[342,1,0,0,"4feb821f2f25"]},"payload":{"lines":[2555,2555],"byte_range":[47651,47971],"five":[320,0,0,0,"264185281c6e"]},"decoded_short12":"b1434ee32899"},"fields":{"output":"V0","type":"view_id","unit":"identity","view":"V0","cause":null,"order":[[1,"selected","GOT","graph.input_C15.selected","V0"]],"events":[{"event":"RESULT","tail":"case","head":"view","value":"V0","type":"view_id","unit":"identity"}]}}
  "A.C15.E02": {"origin":{"key":"/cells/C15/E02","line":{"lines":[2754,2754],"byte_range":[257262,258902],"five":[1640,1,0,0,"7c8b620cd3d6"]},"payload":{"lines":[2754,2754],"byte_range":[257271,258901],"five":[1630,0,0,0,"b99b2905359a"]},"decoded_short12":"c4777420d590"},"definition":{"key":"/edges/E02","line":{"lines":[2539,2539],"byte_range":[35044,35806],"five":[762,1,0,0,"c6e50a68fa2e"]},"payload":{"lines":[2539,2539],"byte_range":[35053,35805],"five":[752,0,0,0,"e6b259150baf"]},"decoded_short12":"c993da00395a"},"input":{"key":"/inputs/C15/selected","line":{"lines":[2565,2565],"byte_range":[46419,46699],"five":[280,1,0,0,"460ad4f42e4e"]},"payload":{"lines":[2565,2565],"byte_range":[46428,46698],"five":[270,0,0,0,"aa474a57100f"]},"decoded_short12":"b1434ee32899"},"fields":{"output":"EP","type":"layout_tag","unit":"category","view":"V0","cause":null,"order":[[1,"E01","GOT","/cells/C15/E01","V0"],[2,"I","GOT","/inputs/C15/views/V0/I",7],[3,"is_pcix","GOT","/edges/E02#is_pcix",true],[4,"H","GOT","/inputs/C15/views/V0/H",0],[5,"header_code","GOT","/edges/E02#header_code",0],[6,"header_layout","GOT","/edges/E02#header_layout","EP"]],"events":[{"event":"RESULT","tail":"view","head":"layout","value":"EP","type":"layout_tag","unit":"category"}]}}
  "B.C15.E02": {"origin":{"key":"edge[E02].case_C15","line":{"lines":[2593,2593],"byte_range":[90660,92667],"five":[2007,1,0,0,"23f62e4a6b21"]},"payload":{"lines":[2593,2593],"byte_range":[90673,92665],"five":[1992,0,0,0,"cab851bddcbd"]},"decoded_short12":"f319ad3e9ada"},"definition":{"key":"edge[E02].definition","line":{"lines":[2578,2578],"byte_range":[61492,62431],"five":[939,1,0,0,"5cbe2f2e6f4e"]},"payload":{"lines":[2578,2578],"byte_range":[61531,62429],"five":[898,0,0,0,"58a371e31315"]},"decoded_short12":"7a050f80f605"},"input":{"key":"graph.input_C15.selected","line":{"lines":[2555,2555],"byte_range":[47632,47974],"five":[342,1,0,0,"4feb821f2f25"]},"payload":{"lines":[2555,2555],"byte_range":[47651,47971],"five":[320,0,0,0,"264185281c6e"]},"decoded_short12":"b1434ee32899"},"fields":{"output":"EP","type":"layout_tag","unit":"category","view":"V0","cause":null,"order":[[1,"E01","GOT","edge[E01].case_C15","V0"],[2,"I","GOT","graph.input_C15.views.V0.I",7],[3,"is_pcix","GOT","edge[E02].definition#is_pcix",true],[4,"H","GOT","graph.input_C15.views.V0.H",0],[5,"header_code","GOT","edge[E02].definition#header_code",0],[6,"header_layout","GOT","edge[E02].definition#header_layout","EP"]],"events":[{"event":"RESULT","tail":"view","head":"layout","value":"EP","type":"layout_tag","unit":"category"}]}}
  "A.C15.E03": {"origin":{"key":"/cells/C15/E03","line":{"lines":[2755,2755],"byte_range":[258902,259597],"five":[695,1,0,0,"0bc682c70cb8"]},"payload":{"lines":[2755,2755],"byte_range":[258911,259596],"five":[685,0,0,0,"d03ce740c6d5"]},"decoded_short12":"4b9401c2fba9"},"definition":{"key":"/edges/E03","line":{"lines":[2540,2540],"byte_range":[35806,36378],"five":[572,1,0,0,"3bfc38e266bb"]},"payload":{"lines":[2540,2540],"byte_range":[35815,36377],"five":[562,0,0,0,"db031d655a8a"]},"decoded_short12":"9f3047c3fb70"},"input":{"key":"/inputs/C15/selected","line":{"lines":[2565,2565],"byte_range":[46419,46699],"five":[280,1,0,0,"460ad4f42e4e"]},"payload":{"lines":[2565,2565],"byte_range":[46428,46698],"five":[270,0,0,0,"aa474a57100f"]},"decoded_short12":"b1434ee32899"},"fields":{"output":null,"type":"u16","unit":"configuration_word","view":"V0","cause":{"kind":"MISSING","edge":"E03","operand":"W","path":["/inputs/C15/views/V0/W"]},"order":[[1,"E02","GOT","/cells/C15/E02","EP"],[2,"W","VISITED_EMPTY","/inputs/C15/views/V0/W",null]],"events":[]}}
  "B.C15.E03": {"origin":{"key":"edge[E03].case_C15","line":{"lines":[2612,2612],"byte_range":[112015,112887],"five":[872,1,0,0,"9ced3a2f4295"]},"payload":{"lines":[2612,2612],"byte_range":[112028,112885],"five":[857,0,0,0,"280fa8ecbf3a"]},"decoded_short12":"a681b235dce2"},"definition":{"key":"edge[E03].definition","line":{"lines":[2597,2597],"byte_range":[98709,99420],"five":[711,1,0,0,"8a2a20854763"]},"payload":{"lines":[2597,2597],"byte_range":[98748,99418],"five":[670,0,0,0,"93c258f50540"]},"decoded_short12":"8464ffcd3b26"},"input":{"key":"graph.input_C15.selected","line":{"lines":[2555,2555],"byte_range":[47632,47974],"five":[342,1,0,0,"4feb821f2f25"]},"payload":{"lines":[2555,2555],"byte_range":[47651,47971],"five":[320,0,0,0,"264185281c6e"]},"decoded_short12":"b1434ee32899"},"fields":{"output":null,"type":"u16","unit":"configuration_word","view":"V0","cause":{"kind":"MISSING","edge":"E03","operand":"W","path":["graph.input_C15.views.V0.W"]},"order":[[1,"E02","GOT","edge[E02].case_C15","EP"],[2,"W","VISITED_EMPTY","graph.input_C15.views.V0.W",null]],"events":[]}}
  "A.C15.E04": {"origin":{"key":"/cells/C15/E04","line":{"lines":[2756,2756],"byte_range":[259597,260559],"five":[962,1,0,0,"89f800ae6adf"]},"payload":{"lines":[2756,2756],"byte_range":[259606,260558],"five":[952,0,0,0,"129f5bbd21f2"]},"decoded_short12":"e906b0645eb2"},"definition":{"key":"/edges/E04","line":{"lines":[2541,2541],"byte_range":[36378,36952],"five":[574,1,0,0,"945d198935dc"]},"payload":{"lines":[2541,2541],"byte_range":[36387,36951],"five":[564,0,0,0,"8e6bcf6c1d80"]},"decoded_short12":"6c79002a0e69"},"input":{"key":"/inputs/C15/selected","line":{"lines":[2565,2565],"byte_range":[46419,46699],"five":[280,1,0,0,"460ad4f42e4e"]},"payload":{"lines":[2565,2565],"byte_range":[46428,46698],"five":[270,0,0,0,"aa474a57100f"]},"decoded_short12":"b1434ee32899"},"fields":{"output":null,"type":"int","unit":"version_code","view":"V0","cause":{"kind":"MISSING","edge":"E03","operand":"W","path":["/cells/C15/E03","/inputs/C15/views/V0/W"]},"order":[[1,"E02","GOT","/cells/C15/E02","EP"],[2,"E03","VISITED_EMPTY","/cells/C15/E03",null],[3,"version","UNVISITED","/edges/E04#version",null]],"events":[]}}
  "B.C15.E04": {"origin":{"key":"edge[E04].case_C15","line":{"lines":[2631,2631],"byte_range":[132843,134037],"five":[1194,1,0,0,"3caa591d4a26"]},"payload":{"lines":[2631,2631],"byte_range":[132856,134035],"five":[1179,0,0,0,"ce99b348c67a"]},"decoded_short12":"b2641fb6d9c3"},"definition":{"key":"edge[E04].definition","line":{"lines":[2616,2616],"byte_range":[115542,116252],"five":[710,1,0,0,"b99e159682e3"]},"payload":{"lines":[2616,2616],"byte_range":[115582,116250],"five":[668,0,0,0,"d85c4a666d1e"]},"decoded_short12":"866b30986a7c"},"input":{"key":"graph.input_C15.selected","line":{"lines":[2555,2555],"byte_range":[47632,47974],"five":[342,1,0,0,"4feb821f2f25"]},"payload":{"lines":[2555,2555],"byte_range":[47651,47971],"five":[320,0,0,0,"264185281c6e"]},"decoded_short12":"b1434ee32899"},"fields":{"output":null,"type":"int","unit":"version_code","view":"V0","cause":{"kind":"MISSING","edge":"E03","operand":"W","path":["edge[E03].case_C15","graph.input_C15.views.V0.W"]},"order":[[1,"E02","GOT","edge[E02].case_C15","EP"],[2,"E03","VISITED_EMPTY","edge[E03].case_C15",null],[3,"version","UNVISITED","edge[E04].definition#version",null]],"events":[]}}
  "A.C15.E05": {"origin":{"key":"/cells/C15/E05","line":{"lines":[2757,2757],"byte_range":[260559,261839],"five":[1280,1,0,0,"3da8b08dffd4"]},"payload":{"lines":[2757,2757],"byte_range":[260568,261838],"five":[1270,0,0,0,"fff8f004fd31"]},"decoded_short12":"398de9c078a4"},"definition":{"key":"/edges/E05","line":{"lines":[2542,2542],"byte_range":[36952,37560],"five":[608,1,0,0,"a4254534a160"]},"payload":{"lines":[2542,2542],"byte_range":[36961,37559],"five":[598,0,0,0,"9d200fcd9f46"]},"decoded_short12":"30fc548d0e1b"},"input":{"key":"/inputs/C15/selected","line":{"lines":[2565,2565],"byte_range":[46419,46699],"five":[280,1,0,0,"460ad4f42e4e"]},"payload":{"lines":[2565,2565],"byte_range":[46428,46698],"five":[270,0,0,0,"aa474a57100f"]},"decoded_short12":"b1434ee32899"},"fields":{"output":null,"type":["int","int"],"unit":["read_code","bytes"],"view":"V0","cause":{"kind":"MISSING","edge":"E03","operand":"W","path":["/cells/C15/E03","/inputs/C15/views/V0/W"]},"order":[[1,"E02","GOT","/cells/C15/E02","EP"],[2,"E03","VISITED_EMPTY","/cells/C15/E03",null],[3,"selection_code","UNVISITED","/edges/E05#selection_code",null],[4,"quantity","UNVISITED","/edges/E05#quantity",null]],"events":[]}}
  "B.C15.E05": {"origin":{"key":"edge[E05].case_C15","line":{"lines":[2650,2650],"byte_range":[160094,161652],"five":[1558,1,0,0,"49077c6d3272"]},"payload":{"lines":[2650,2650],"byte_range":[160107,161650],"five":[1543,0,0,0,"a9a4516cf963"]},"decoded_short12":"baa1f861e609"},"definition":{"key":"edge[E05].definition","line":{"lines":[2635,2635],"byte_range":[137572,138329],"five":[757,1,0,0,"a2beb854a7f9"]},"payload":{"lines":[2635,2635],"byte_range":[137615,138327],"five":[712,0,0,0,"1c854f65e456"]},"decoded_short12":"248d6cb6bb29"},"input":{"key":"graph.input_C15.selected","line":{"lines":[2555,2555],"byte_range":[47632,47974],"five":[342,1,0,0,"4feb821f2f25"]},"payload":{"lines":[2555,2555],"byte_range":[47651,47971],"five":[320,0,0,0,"264185281c6e"]},"decoded_short12":"b1434ee32899"},"fields":{"output":null,"type":["int","int"],"unit":["read_code","bytes"],"view":"V0","cause":{"kind":"MISSING","edge":"E03","operand":"W","path":["edge[E03].case_C15","graph.input_C15.views.V0.W"]},"order":[[1,"E02","GOT","edge[E02].case_C15","EP"],[2,"E03","VISITED_EMPTY","edge[E03].case_C15",null],[3,"selection_code","UNVISITED","edge[E05].definition#selection_code",null],[4,"quantity","UNVISITED","edge[E05].definition#quantity",null]],"events":[]}}
  "A.C15.E06": {"origin":{"key":"/cells/C15/E06","line":{"lines":[2758,2758],"byte_range":[261839,263165],"five":[1326,1,0,0,"1c5c2b4524d2"]},"payload":{"lines":[2758,2758],"byte_range":[261848,263164],"five":[1316,0,0,0,"1320375a9089"]},"decoded_short12":"d0f3b8331f9e"},"definition":{"key":"/edges/E06","line":{"lines":[2543,2543],"byte_range":[37560,38221],"five":[661,1,0,0,"15afa0c564fd"]},"payload":{"lines":[2543,2543],"byte_range":[37569,38220],"five":[651,0,0,0,"45f36f6da13e"]},"decoded_short12":"350d280bfef9"},"input":{"key":"/inputs/C15/selected","line":{"lines":[2565,2565],"byte_range":[46419,46699],"five":[280,1,0,0,"460ad4f42e4e"]},"payload":{"lines":[2565,2565],"byte_range":[46428,46698],"five":[270,0,0,0,"aa474a57100f"]},"decoded_short12":"b1434ee32899"},"fields":{"output":null,"type":["int","int"],"unit":["split_code","transactions"],"view":"V0","cause":{"kind":"MISSING","edge":"E03","operand":"W","path":["/cells/C15/E03","/inputs/C15/views/V0/W"]},"order":[[1,"E02","GOT","/cells/C15/E02","EP"],[2,"E03","VISITED_EMPTY","/cells/C15/E03",null],[3,"selection_code","UNVISITED","/edges/E06#selection_code",null],[4,"quantity","UNVISITED","/edges/E06#quantity",null]],"events":[]}}
  "B.C15.E06": {"origin":{"key":"edge[E06].case_C15","line":{"lines":[2669,2669],"byte_range":[189440,191052],"five":[1612,1,0,0,"3fdb8dd80ef5"]},"payload":{"lines":[2669,2669],"byte_range":[189453,191050],"five":[1597,0,0,0,"95b340e33a14"]},"decoded_short12":"c2e6f494a661"},"definition":{"key":"edge[E06].definition","line":{"lines":[2654,2654],"byte_range":[166341,167160],"five":[819,1,0,0,"fe888d80a671"]},"payload":{"lines":[2654,2654],"byte_range":[166385,167158],"five":[773,0,0,0,"a42185ef341d"]},"decoded_short12":"b668fbb06567"},"input":{"key":"graph.input_C15.selected","line":{"lines":[2555,2555],"byte_range":[47632,47974],"five":[342,1,0,0,"4feb821f2f25"]},"payload":{"lines":[2555,2555],"byte_range":[47651,47971],"five":[320,0,0,0,"264185281c6e"]},"decoded_short12":"b1434ee32899"},"fields":{"output":null,"type":["int","int"],"unit":["split_code","transactions"],"view":"V0","cause":{"kind":"MISSING","edge":"E03","operand":"W","path":["edge[E03].case_C15","graph.input_C15.views.V0.W"]},"order":[[1,"E02","GOT","edge[E02].case_C15","EP"],[2,"E03","VISITED_EMPTY","edge[E03].case_C15",null],[3,"selection_code","UNVISITED","edge[E06].definition#selection_code",null],[4,"quantity","UNVISITED","edge[E06].definition#quantity",null]],"events":[]}}
  "A.C15.E07": {"origin":{"key":"/cells/C15/E07","line":{"lines":[2759,2759],"byte_range":[263165,263902],"five":[737,1,0,0,"7ba8e69336d3"]},"payload":{"lines":[2759,2759],"byte_range":[263174,263901],"five":[727,0,0,0,"1699042671eb"]},"decoded_short12":"875b7b3f711c"},"definition":{"key":"/edges/E07","line":{"lines":[2544,2544],"byte_range":[38221,38812],"five":[591,1,0,0,"fd1b8bd7bfbf"]},"payload":{"lines":[2544,2544],"byte_range":[38230,38811],"five":[581,0,0,0,"5c16864d81b7"]},"decoded_short12":"a16933520a7b"},"input":{"key":"/inputs/C15/selected","line":{"lines":[2565,2565],"byte_range":[46419,46699],"five":[280,1,0,0,"460ad4f42e4e"]},"payload":{"lines":[2565,2565],"byte_range":[46428,46698],"five":[270,0,0,0,"aa474a57100f"]},"decoded_short12":"b1434ee32899"},"fields":{"output":534773760,"type":"u32","unit":"configuration_dword","view":"V0","cause":null,"order":[[1,"E02","GOT","/cells/C15/E02","EP"],[2,"S","GOT","/inputs/C15/views/V0/S",534773760]],"events":[{"event":"RESULT","tail":"layout","head":"status","value":534773760,"type":"u32","unit":"configuration_dword"}]}}
  "B.C15.E07": {"origin":{"key":"edge[E07].case_C15","line":{"lines":[2688,2688],"byte_range":[209455,210371],"five":[916,1,0,0,"c0edcf7e9187"]},"payload":{"lines":[2688,2688],"byte_range":[209468,210369],"five":[901,0,0,0,"ab8f4481e3d8"]},"decoded_short12":"19bd8c9f78f0"},"definition":{"key":"edge[E07].definition","line":{"lines":[2673,2673],"byte_range":[195871,196603],"five":[732,1,0,0,"a7c95de83ae0"]},"payload":{"lines":[2673,2673],"byte_range":[195912,196601],"five":[689,0,0,0,"654bc9fa1da4"]},"decoded_short12":"340eee4c815b"},"input":{"key":"graph.input_C15.selected","line":{"lines":[2555,2555],"byte_range":[47632,47974],"five":[342,1,0,0,"4feb821f2f25"]},"payload":{"lines":[2555,2555],"byte_range":[47651,47971],"five":[320,0,0,0,"264185281c6e"]},"decoded_short12":"b1434ee32899"},"fields":{"output":534773760,"type":"u32","unit":"configuration_dword","view":"V0","cause":null,"order":[[1,"E02","GOT","edge[E02].case_C15","EP"],[2,"S","GOT","graph.input_C15.views.V0.S",534773760]],"events":[{"event":"RESULT","tail":"layout","head":"status","value":534773760,"type":"u32","unit":"configuration_dword"}]}}
  "A.C15.E08": {"origin":{"key":"/cells/C15/E08","line":{"lines":[2760,2760],"byte_range":[263902,265518],"five":[1616,1,0,0,"ac02728df010"]},"payload":{"lines":[2760,2760],"byte_range":[263911,265517],"five":[1606,0,0,0,"c680aba75b77"]},"decoded_short12":"8604757b47ff"},"definition":{"key":"/edges/E08","line":{"lines":[2545,2545],"byte_range":[38812,39543],"five":[731,1,0,0,"ce9c12217fbb"]},"payload":{"lines":[2545,2545],"byte_range":[38821,39542],"five":[721,0,0,0,"d9a0862ef64a"]},"decoded_short12":"6d560709cb27"},"input":{"key":"/inputs/C15/selected","line":{"lines":[2565,2565],"byte_range":[46419,46699],"five":[280,1,0,0,"460ad4f42e4e"]},"payload":{"lines":[2565,2565],"byte_range":[46428,46698],"five":[270,0,0,0,"aa474a57100f"]},"decoded_short12":"b1434ee32899"},"fields":{"output":[3,7,7],"type":["u32","u32","u32"],"unit":["designed_read_code","designed_split_code","cumulative_read_code"],"view":"V0","cause":null,"order":[[1,"E02","GOT","/cells/C15/E02","EP"],[2,"E07","GOT","/cells/C15/E07",534773760],[3,"designed_read","GOT","/edges/E08#designed_read",3],[4,"designed_split","GOT","/edges/E08#designed_split",7],[5,"cumulative_read","GOT","/edges/E08#cumulative_read",7]],"events":[{"event":"RESULT","tail":"status","head":"designed","value":[3,7,7],"type":["u32","u32","u32"],"unit":["designed_read_code","designed_split_code","cumulative_read_code"]}]}}
  "B.C15.E08": {"origin":{"key":"edge[E08].case_C15","line":{"lines":[2707,2707],"byte_range":[241414,243394],"five":[1980,1,0,0,"86aebe477241"]},"payload":{"lines":[2707,2707],"byte_range":[241427,243392],"five":[1965,0,0,0,"e00fa154a3ed"]},"decoded_short12":"08ff765f68d6"},"definition":{"key":"edge[E08].definition","line":{"lines":[2692,2692],"byte_range":[213031,213911],"five":[880,1,0,0,"8569cd864446"]},"payload":{"lines":[2692,2692],"byte_range":[213074,213909],"five":[835,0,0,0,"cc687f1dc3ff"]},"decoded_short12":"086450e6c119"},"input":{"key":"graph.input_C15.selected","line":{"lines":[2555,2555],"byte_range":[47632,47974],"five":[342,1,0,0,"4feb821f2f25"]},"payload":{"lines":[2555,2555],"byte_range":[47651,47971],"five":[320,0,0,0,"264185281c6e"]},"decoded_short12":"b1434ee32899"},"fields":{"output":[3,7,7],"type":["u32","u32","u32"],"unit":["designed_read_code","designed_split_code","cumulative_read_code"],"view":"V0","cause":null,"order":[[1,"E02","GOT","edge[E02].case_C15","EP"],[2,"E07","GOT","edge[E07].case_C15",534773760],[3,"designed_read","GOT","edge[E08].definition#designed_read",3],[4,"designed_split","GOT","edge[E08].definition#designed_split",7],[5,"cumulative_read","GOT","edge[E08].definition#cumulative_read",7]],"events":[{"event":"RESULT","tail":"status","head":"designed","value":[3,7,7],"type":["u32","u32","u32"],"unit":["designed_read_code","designed_split_code","cumulative_read_code"]}]}}
  "A.C15.E09": {"origin":{"key":"/cells/C15/E09","line":{"lines":[2761,2761],"byte_range":[265518,267310],"five":[1792,1,0,0,"cd5b0f62e6c5"]},"payload":{"lines":[2761,2761],"byte_range":[265527,267309],"five":[1782,0,0,0,"cbdf1b74e4da"]},"decoded_short12":"086f469caa4f"},"definition":{"key":"/edges/E09","line":{"lines":[2546,2546],"byte_range":[39543,40363],"five":[820,1,0,0,"397fce921f12"]},"payload":{"lines":[2546,2546],"byte_range":[39552,40362],"five":[810,0,0,0,"9bd8153234c7"]},"decoded_short12":"0a251e96ad5c"},"input":{"key":"/inputs/C15/selected","line":{"lines":[2565,2565],"byte_range":[46419,46699],"five":[280,1,0,0,"460ad4f42e4e"]},"payload":{"lines":[2565,2565],"byte_range":[46428,46698],"five":[270,0,0,0,"aa474a57100f"]},"decoded_short12":"b1434ee32899"},"fields":{"output":null,"type":"bool","unit":"fits_codes","view":"V0","cause":{"kind":"MISSING","edge":"E03","operand":"W","path":["/cells/C15/E05","/cells/C15/E03","/inputs/C15/views/V0/W"]},"order":[[1,"E02","GOT","/cells/C15/E02","EP"],[2,"E05","VISITED_EMPTY","/cells/C15/E05",null],[3,"E08","UNVISITED","/cells/C15/E08",null],[4,"read_exceeds","UNVISITED","/edges/E09#read_exceeds",null],[5,"E06","UNVISITED","/cells/C15/E06",null],[6,"split_fits","UNVISITED","/edges/E09#split_fits",null]],"events":[]}}
  "B.C15.E09": {"origin":{"key":"edge[E09].case_C15","line":{"lines":[2726,2726],"byte_range":[280208,282374],"five":[2166,1,0,0,"a37750bb2fb4"]},"payload":{"lines":[2726,2726],"byte_range":[280221,282372],"five":[2151,0,0,0,"252487121c5a"]},"decoded_short12":"836540c6ab94"},"definition":{"key":"edge[E09].definition","line":{"lines":[2711,2711],"byte_range":[249208,250209],"five":[1001,1,0,0,"244388c94c86"]},"payload":{"lines":[2711,2711],"byte_range":[249257,250207],"five":[950,0,0,0,"9794f4cbb867"]},"decoded_short12":"52d5405d1536"},"input":{"key":"graph.input_C15.selected","line":{"lines":[2555,2555],"byte_range":[47632,47974],"five":[342,1,0,0,"4feb821f2f25"]},"payload":{"lines":[2555,2555],"byte_range":[47651,47971],"five":[320,0,0,0,"264185281c6e"]},"decoded_short12":"b1434ee32899"},"fields":{"output":null,"type":"bool","unit":"fits_codes","view":"V0","cause":{"kind":"MISSING","edge":"E03","operand":"W","path":["edge[E05].case_C15","edge[E03].case_C15","graph.input_C15.views.V0.W"]},"order":[[1,"E02","GOT","edge[E02].case_C15","EP"],[2,"E05","VISITED_EMPTY","edge[E05].case_C15",null],[3,"E08","UNVISITED","edge[E08].case_C15",null],[4,"read_exceeds","UNVISITED","edge[E09].definition#read_exceeds",null],[5,"E06","UNVISITED","edge[E06].case_C15",null],[6,"split_fits","UNVISITED","edge[E09].definition#split_fits",null]],"events":[]}}
  "A.C15.E10": {"origin":{"key":"/cells/C15/E10","line":{"lines":[2762,2762],"byte_range":[267310,269363],"five":[2053,1,0,0,"20e4d094bfb7"]},"payload":{"lines":[2762,2762],"byte_range":[267319,269362],"five":[2043,0,0,0,"61c9dd8b6fc9"]},"decoded_short12":"cc846458bf58"},"definition":{"key":"/edges/E10","line":{"lines":[2547,2547],"byte_range":[40363,41163],"five":[800,1,0,0,"4bbc6bccfd04"]},"payload":{"lines":[2547,2547],"byte_range":[40372,41162],"five":[790,0,0,0,"4b0544338f81"]},"decoded_short12":"780553ab01e8"},"input":{"key":"/inputs/C15/selected","line":{"lines":[2565,2565],"byte_range":[46419,46699],"five":[280,1,0,0,"460ad4f42e4e"]},"payload":{"lines":[2565,2565],"byte_range":[46428,46698],"five":[270,0,0,0,"aa474a57100f"]},"decoded_short12":"b1434ee32899"},"fields":{"output":null,"type":["int","bool","bool","bool","bool"],"unit":["frequency_code","64_bit_flag","133_flag","266_flag","533_flag"],"view":"V0","cause":{"kind":"NOT_APPLICABLE","edge":"E10","operand":"layout","layout":"EP","allowed":["BR"],"path":["/cells/C15/E02"]},"order":[[1,"E02","GOT","/cells/C15/E02","EP"],[2,"E03","UNVISITED","/cells/C15/E03",null],[3,"frequency","UNVISITED","/edges/E10#frequency",null],[4,"bit64","UNVISITED","/edges/E10#bit64",null],[5,"flag133","UNVISITED","/edges/E10#flag133",null],[6,"flag266","UNVISITED","/edges/E10#flag266",null],[7,"flag533","UNVISITED","/edges/E10#flag533",null]],"events":[]}}
  "B.C15.E10": {"origin":{"key":"edge[E10].case_C15","line":{"lines":[2745,2745],"byte_range":[325469,328001],"five":[2532,1,0,0,"0b4b9d00ea58"]},"payload":{"lines":[2745,2745],"byte_range":[325482,327999],"five":[2517,0,0,0,"93667077f3e7"]},"decoded_short12":"71fb54b23102"},"definition":{"key":"edge[E10].definition","line":{"lines":[2730,2730],"byte_range":[288857,289826],"five":[969,1,0,0,"2222dade139b"]},"payload":{"lines":[2730,2730],"byte_range":[288906,289824],"five":[918,0,0,0,"3c8f9f455a4d"]},"decoded_short12":"e665058ae4f6"},"input":{"key":"graph.input_C15.selected","line":{"lines":[2555,2555],"byte_range":[47632,47974],"five":[342,1,0,0,"4feb821f2f25"]},"payload":{"lines":[2555,2555],"byte_range":[47651,47971],"five":[320,0,0,0,"264185281c6e"]},"decoded_short12":"b1434ee32899"},"fields":{"output":null,"type":["int","bool","bool","bool","bool"],"unit":["frequency_code","64_bit_flag","133_flag","266_flag","533_flag"],"view":"V0","cause":{"kind":"NOT_APPLICABLE","edge":"E10","operand":"layout","layout":"EP","allowed":["BR"],"path":["edge[E02].case_C15"]},"order":[[1,"E02","GOT","edge[E02].case_C15","EP"],[2,"E03","UNVISITED","edge[E03].case_C15",null],[3,"frequency","UNVISITED","edge[E10].definition#frequency",null],[4,"bit64","UNVISITED","edge[E10].definition#bit64",null],[5,"flag133","UNVISITED","edge[E10].definition#flag133",null],[6,"flag266","UNVISITED","edge[E10].definition#flag266",null],[7,"flag533","UNVISITED","edge[E10].definition#flag533",null]],"events":[]}}
  "A.C15.E11": {"origin":{"key":"/cells/C15/E11","line":{"lines":[2763,2763],"byte_range":[269363,270379],"five":[1016,1,0,0,"433af4c5de62"]},"payload":{"lines":[2763,2763],"byte_range":[269372,270378],"five":[1006,0,0,0,"8567c0481872"]},"decoded_short12":"a73e55ac9f1a"},"definition":{"key":"/edges/E11","line":{"lines":[2548,2548],"byte_range":[41163,41812],"five":[649,1,0,0,"c92eceebb41d"]},"payload":{"lines":[2548,2548],"byte_range":[41172,41811],"five":[639,0,0,0,"d8afb016938b"]},"decoded_short12":"a0375020275d"},"input":{"key":"/inputs/C15/selected","line":{"lines":[2565,2565],"byte_range":[46419,46699],"five":[280,1,0,0,"460ad4f42e4e"]},"payload":{"lines":[2565,2565],"byte_range":[46428,46698],"five":[270,0,0,0,"aa474a57100f"]},"decoded_short12":"b1434ee32899"},"fields":{"output":null,"type":"int","unit":"capability_bytes","view":"V0","cause":{"kind":"MISSING","edge":"E03","operand":"W","path":["/cells/C15/E04","/cells/C15/E03","/inputs/C15/views/V0/W"]},"order":[[1,"E02","GOT","/cells/C15/E02","EP"],[2,"E04","VISITED_EMPTY","/cells/C15/E04",null],[3,"size","UNVISITED","/edges/E11#size",null]],"events":[]}}
  "B.C15.E11": {"origin":{"key":"edge[E11].case_C15","line":{"lines":[2764,2764],"byte_range":[353841,355102],"five":[1261,1,0,0,"e7d08fd1ad43"]},"payload":{"lines":[2764,2764],"byte_range":[353854,355100],"five":[1246,0,0,0,"499f3989868e"]},"decoded_short12":"3e94d9ffaa2e"},"definition":{"key":"edge[E11].definition","line":{"lines":[2749,2749],"byte_range":[335677,336469],"five":[792,1,0,0,"0e850318b169"]},"payload":{"lines":[2749,2749],"byte_range":[335722,336467],"five":[745,0,0,0,"8085bd85c79e"]},"decoded_short12":"641aa077d42f"},"input":{"key":"graph.input_C15.selected","line":{"lines":[2555,2555],"byte_range":[47632,47974],"five":[342,1,0,0,"4feb821f2f25"]},"payload":{"lines":[2555,2555],"byte_range":[47651,47971],"five":[320,0,0,0,"264185281c6e"]},"decoded_short12":"b1434ee32899"},"fields":{"output":null,"type":"int","unit":"capability_bytes","view":"V0","cause":{"kind":"MISSING","edge":"E03","operand":"W","path":["edge[E04].case_C15","edge[E03].case_C15","graph.input_C15.views.V0.W"]},"order":[[1,"E02","GOT","edge[E02].case_C15","EP"],[2,"E04","VISITED_EMPTY","edge[E04].case_C15",null],[3,"size","UNVISITED","edge[E11].definition#size",null]],"events":[]}}
  "A.C15.E12": {"origin":{"key":"/cells/C15/E12","line":{"lines":[2764,2764],"byte_range":[270379,271685],"five":[1306,1,0,0,"5d0efe7e4e98"]},"payload":{"lines":[2764,2764],"byte_range":[270388,271684],"five":[1296,0,0,0,"925b66433de7"]},"decoded_short12":"35fb5f8f0bab"},"definition":{"key":"/edges/E12","line":{"lines":[2549,2549],"byte_range":[41812,42474],"five":[662,1,0,0,"e8eeff493c23"]},"payload":{"lines":[2549,2549],"byte_range":[41821,42473],"five":[652,0,0,0,"421304bb917d"]},"decoded_short12":"90b1b937cd97"},"input":{"key":"/inputs/C15/selected","line":{"lines":[2565,2565],"byte_range":[46419,46699],"five":[280,1,0,0,"460ad4f42e4e"]},"payload":{"lines":[2565,2565],"byte_range":[46428,46698],"five":[270,0,0,0,"aa474a57100f"]},"decoded_short12":"b1434ee32899"},"fields":{"output":256,"type":"int","unit":"configuration_bytes","view":"V0","cause":null,"order":[[1,"reached_call","GOT","/inputs/C15/reached_call",true],[2,"call","GOT","/edges/E12#call","pci_cfg_space_size(dev)"],[3,"return","GOT","/edges/E12#return",256],[4,"store","GOT","/edges/E12#store",256]],"events":[{"event":"RESULT","tail":"reached_call","head":"cfg_size","value":256,"type":"int","unit":"configuration_bytes"}]}}
  "B.C15.E12": {"origin":{"key":"edge[E12].case_C15","line":{"lines":[2783,2783],"byte_range":[381931,383525],"five":[1594,1,0,0,"62225e6c75ba"]},"payload":{"lines":[2783,2783],"byte_range":[381944,383523],"five":[1579,0,0,0,"791ca632ff96"]},"decoded_short12":"ca4c65cdc839"},"definition":{"key":"edge[E12].definition","line":{"lines":[2768,2768],"byte_range":[358818,359615],"five":[797,1,0,0,"959c6cbb20fe"]},"payload":{"lines":[2768,2768],"byte_range":[358867,359613],"five":[746,0,0,0,"3deb5aae11af"]},"decoded_short12":"723a979165c8"},"input":{"key":"graph.input_C15.selected","line":{"lines":[2555,2555],"byte_range":[47632,47974],"five":[342,1,0,0,"4feb821f2f25"]},"payload":{"lines":[2555,2555],"byte_range":[47651,47971],"five":[320,0,0,0,"264185281c6e"]},"decoded_short12":"b1434ee32899"},"fields":{"output":256,"type":"int","unit":"configuration_bytes","view":"V0","cause":null,"order":[[1,"reached_call","GOT","graph.input_C15.reached_call",true],[2,"call","GOT","edge[E12].definition#call","pci_cfg_space_size(dev)"],[3,"return","GOT","edge[E12].definition#return",256],[4,"store","GOT","edge[E12].definition#store",256]],"events":[{"event":"RESULT","tail":"reached_call","head":"cfg_size","value":256,"type":"int","unit":"configuration_bytes"}]}}
~~~

上海 2026-12-29T12:14:08.735915+08:00，MYOS2-LEAD-002-CODEX-EXEC-114。
