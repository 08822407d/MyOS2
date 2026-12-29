---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-PNP-RESOURCE-FLAGS-255
batch: 255
phase: 2
record_type: pnp_flag_evidence
evidence_class: 固定原字节与普通给值静态推导
produced_by: gpt-6.2-sol
model_per_owner: gpt-6.2-sol / max
date: '2026-12-29'
date_timezone: Asia/Shanghai
base_snapshot: time @ a039d9803ade（短12）
status: final
inputs_read:
- path: agent-workspace/lead/MYOS2-LEAD-002/325-kernel-pnp-resource-flags-contract.md
  ref: refs/heads/agent/MYOS2-LEAD-002
  version_short12: 3fbb4955681e
  blob: d9f0f3c469e2
  key: 325号合同
  used_at: 53槽与普通定位、各件实际用处和原格字段
  lines:
  - 181
  - 256
  byte_range:
  - 17189
  - 24700
  five:
  - 7511
  - 76
  - 0
  - 0
  - 14f07174dea7
- path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pnp-resource-flags-255/facts-and-boundaries.yaml
  version: 作者冻结字节
  blob: 2d9171234347
  sha256_short12: 3edb5abb7209
  key: 实格载荷
  used_at: E冻结实物全文逐格复核
  lines:
  - 2288
  - 2520
  byte_range:
  - 39546
  - 293963
  five:
  - 254417
  - 233
  - 0
  - 0
  - 194e0b3ead78
  actual_selected_cases:
  - C01
  - C02
  - C03
  - C04
  - C05
  - C06
  - C07
  - C08
  - C09
  - C10
  - C11
  - C12
  - C13
  - C14
  - C15
  - C16
  - C17
  - C18
- path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pnp-resource-flags-255/kernel-pnp-resource-flags-paths.dot
  version: 作者冻结字节
  blob: 707b33e73e38
  sha256_short12: 0536b2fe7f71
  key: 实格载荷
  used_at: E冻结实物全文逐格复核
  lines:
  - 2278
  - 2526
  byte_range:
  - 37763
  - 340250
  five:
  - 302487
  - 249
  - 0
  - 0
  - 9777dd4d1beb
  actual_selected_cases:
  - C01
  - C02
  - C03
  - C04
  - C05
  - C06
  - C07
  - C08
  - C09
  - C10
  - C11
  - C12
  - C13
  - C14
  - C15
  - C16
  - C17
  - C18
- path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pnp-resource-flags-255/facts-and-boundaries.yaml
  version: 作者冻结字节
  blob: 2d9171234347
  sha256_short12: 3edb5abb7209
  key: 实格载荷
  used_at: E签前四案独立重开
  lines:
  - 2353
  - 2507
  byte_range:
  - 110537
  - 279716
  five:
  - 169179
  - 155
  - 0
  - 0
  - ab7b0ea3a5da
  actual_selected_cases:
  - C06
  - C08
  - C12
  - C17
- path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pnp-resource-flags-255/kernel-pnp-resource-flags-paths.dot
  version: 作者冻结字节
  blob: 707b33e73e38
  sha256_short12: 0536b2fe7f71
  key: 实格载荷
  used_at: E签前四案独立重开
  lines:
  - 2283
  - 2525
  byte_range:
  - 41503
  - 338006
  five:
  - 296503
  - 243
  - 0
  - 0
  - 283f50614934
  actual_selected_cases:
  - C06
  - C08
  - C12
  - C17
- path: mykernel/include/linux/kernel/ioport.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 4a2ac2f58b56
  key: resource.flags
  used_at: Q01
  lines:
  - 27
  - 27
  byte_range:
  - 613
  - 637
  five:
  - 24
  - 1
  - 0
  - 4
  - b345ace5280b
  contract_line: 185
  version_class: P2
  definition:
    lines:
    - 23
    - 30
    byte_range:
    - 513
    - 718
    five:
    - 205
    - 8
    - 0
    - 30
    - 94b65c2772f1
  anchor: resource
  type: unsigned long
  model_bits: 64
- path: mykernel/include/linux/kernel/ioport.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 4a2ac2f58b56
  key: IORESOURCE_BITS
  used_at: Q02
  lines:
  - 38
  - 38
  byte_range:
  - 877
  - 942
  five:
  - 65
  - 1
  - 0
  - 8
  - 4046ea2852e7
  contract_line: 186
  version_class: P2
  anchor: IORESOURCE_BITS
  expression: '0x000000ff'
  value: 255
  type: int
  definition:
    lines:
    - 38
    - 38
    byte_range:
    - 877
    - 942
    five:
    - 65
    - 1
    - 0
    - 8
    - 4046ea2852e7
- path: mykernel/include/linux/kernel/ioport.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 4a2ac2f58b56
  key: IORESOURCE_TYPE_BITS
  used_at: Q03
  lines:
  - 40
  - 40
  byte_range:
  - 943
  - 1007
  five:
  - 64
  - 1
  - 0
  - 6
  - ce35fc361827
  contract_line: 187
  version_class: P2
  anchor: IORESOURCE_TYPE_BITS
  expression: '0x00001f00'
  value: 7936
  type: int
  definition:
    lines:
    - 40
    - 40
    byte_range:
    - 943
    - 1007
    five:
    - 64
    - 1
    - 0
    - 6
    - ce35fc361827
- path: mykernel/include/linux/kernel/ioport.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 4a2ac2f58b56
  key: IORESOURCE_IO
  used_at: Q04
  lines:
  - 41
  - 41
  byte_range:
  - 1007
  - 1070
  five:
  - 63
  - 1
  - 0
  - 8
  - e0ac6250c9d0
  contract_line: 188
  version_class: P2
  anchor: IORESOURCE_IO
  expression: '0x00000100'
  value: 256
  type: int
  definition:
    lines:
    - 41
    - 41
    byte_range:
    - 1007
    - 1070
    five:
    - 63
    - 1
    - 0
    - 8
    - e0ac6250c9d0
- path: mykernel/include/linux/kernel/ioport.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 4a2ac2f58b56
  key: IORESOURCE_MEM
  used_at: Q05
  lines:
  - 42
  - 42
  byte_range:
  - 1070
  - 1110
  five:
  - 40
  - 1
  - 0
  - 7
  - 9a8d964546f3
  contract_line: 189
  version_class: P2
  anchor: IORESOURCE_MEM
  expression: '0x00000200'
  value: 512
  type: int
  definition:
    lines:
    - 42
    - 42
    byte_range:
    - 1070
    - 1110
    five:
    - 40
    - 1
    - 0
    - 7
    - 9a8d964546f3
- path: mykernel/include/linux/kernel/ioport.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 4a2ac2f58b56
  key: IORESOURCE_REG
  used_at: Q06
  lines:
  - 43
  - 43
  byte_range:
  - 1110
  - 1173
  five:
  - 63
  - 1
  - 0
  - 8
  - 3a09b3665954
  contract_line: 190
  version_class: P2
  anchor: IORESOURCE_REG
  expression: '0x00000300'
  value: 768
  type: int
  definition:
    lines:
    - 43
    - 43
    byte_range:
    - 1110
    - 1173
    five:
    - 63
    - 1
    - 0
    - 8
    - 3a09b3665954
- path: mykernel/include/linux/kernel/ioport.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 4a2ac2f58b56
  key: IORESOURCE_IRQ
  used_at: Q07
  lines:
  - 44
  - 44
  byte_range:
  - 1173
  - 1213
  five:
  - 40
  - 1
  - 0
  - 7
  - 7581fd36522c
  contract_line: 191
  version_class: P2
  anchor: IORESOURCE_IRQ
  expression: '0x00000400'
  value: 1024
  type: int
  definition:
    lines:
    - 44
    - 44
    byte_range:
    - 1173
    - 1213
    five:
    - 40
    - 1
    - 0
    - 7
    - 7581fd36522c
- path: mykernel/include/linux/kernel/ioport.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 4a2ac2f58b56
  key: IORESOURCE_DMA
  used_at: Q08
  lines:
  - 45
  - 45
  byte_range:
  - 1213
  - 1253
  five:
  - 40
  - 1
  - 0
  - 7
  - 29f8ca13ca70
  contract_line: 192
  version_class: P2
  anchor: IORESOURCE_DMA
  expression: '0x00000800'
  value: 2048
  type: int
  definition:
    lines:
    - 45
    - 45
    byte_range:
    - 1213
    - 1253
    five:
    - 40
    - 1
    - 0
    - 7
    - 29f8ca13ca70
- path: mykernel/include/linux/kernel/ioport.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 4a2ac2f58b56
  key: IORESOURCE_BUS
  used_at: Q09
  lines:
  - 46
  - 46
  byte_range:
  - 1253
  - 1293
  five:
  - 40
  - 1
  - 0
  - 7
  - aa0f21868f92
  contract_line: 193
  version_class: P2
  anchor: IORESOURCE_BUS
  expression: '0x00001000'
  value: 4096
  type: int
  definition:
    lines:
    - 46
    - 46
    byte_range:
    - 1253
    - 1293
    five:
    - 40
    - 1
    - 0
    - 7
    - aa0f21868f92
- path: mykernel/include/linux/kernel/ioport.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 4a2ac2f58b56
  key: IORESOURCE_PREFETCH
  used_at: Q10
  lines:
  - 48
  - 48
  byte_range:
  - 1294
  - 1360
  five:
  - 66
  - 1
  - 0
  - 7
  - fc7b12c3a353
  contract_line: 194
  version_class: P2
  anchor: IORESOURCE_PREFETCH
  expression: '0x00002000'
  value: 8192
  type: int
  definition:
    lines:
    - 48
    - 48
    byte_range:
    - 1294
    - 1360
    five:
    - 66
    - 1
    - 0
    - 7
    - fc7b12c3a353
- path: mykernel/include/linux/kernel/ioport.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 4a2ac2f58b56
  key: IORESOURCE_READONLY
  used_at: Q11
  lines:
  - 49
  - 49
  byte_range:
  - 1360
  - 1404
  five:
  - 44
  - 1
  - 0
  - 6
  - 021b0a092745
  contract_line: 195
  version_class: P2
  anchor: IORESOURCE_READONLY
  expression: '0x00004000'
  value: 16384
  type: int
  definition:
    lines:
    - 49
    - 49
    byte_range:
    - 1360
    - 1404
    five:
    - 44
    - 1
    - 0
    - 6
    - 021b0a092745
- path: mykernel/include/linux/kernel/ioport.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 4a2ac2f58b56
  key: IORESOURCE_CACHEABLE
  used_at: Q12
  lines:
  - 50
  - 50
  byte_range:
  - 1404
  - 1448
  five:
  - 44
  - 1
  - 0
  - 5
  - 0e295d82f1a3
  contract_line: 196
  version_class: P2
  anchor: IORESOURCE_CACHEABLE
  expression: '0x00008000'
  value: 32768
  type: int
  definition:
    lines:
    - 50
    - 50
    byte_range:
    - 1404
    - 1448
    five:
    - 44
    - 1
    - 0
    - 5
    - 0e295d82f1a3
- path: mykernel/include/linux/kernel/ioport.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 4a2ac2f58b56
  key: IORESOURCE_EXT_TYPE_BITS
  used_at: Q13
  lines:
  - 61
  - 61
  byte_range:
  - 1877
  - 1954
  five:
  - 77
  - 1
  - 0
  - 5
  - 399c588853cf
  contract_line: 197
  version_class: P2
  anchor: IORESOURCE_EXT_TYPE_BITS
  expression: '0x01000000'
  value: 16777216
  type: int
  definition:
    lines:
    - 61
    - 61
    byte_range:
    - 1877
    - 1954
    five:
    - 77
    - 1
    - 0
    - 5
    - 399c588853cf
- path: mykernel/include/linux/kernel/ioport.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 4a2ac2f58b56
  key: IORESOURCE_SYSRAM
  used_at: Q14
  lines:
  - 62
  - 62
  byte_range:
  - 1954
  - 2024
  five:
  - 70
  - 1
  - 0
  - 7
  - 3c35669ff4f8
  contract_line: 198
  version_class: P2
  anchor: IORESOURCE_SYSRAM
  expression: '0x01000000'
  value: 16777216
  type: int
  definition:
    lines:
    - 62
    - 62
    byte_range:
    - 1954
    - 2024
    five:
    - 70
    - 1
    - 0
    - 7
    - 3c35669ff4f8
- path: mykernel/include/linux/kernel/ioport.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 4a2ac2f58b56
  key: IORESOURCE_SYSRAM_DRIVER_MANAGED
  used_at: Q15
  lines:
  - 65
  - 65
  byte_range:
  - 2065
  - 2154
  five:
  - 89
  - 1
  - 0
  - 3
  - 8fec59ef81c6
  contract_line: 199
  version_class: P2
  anchor: IORESOURCE_SYSRAM_DRIVER_MANAGED
  expression: '0x02000000'
  value: 33554432
  type: int
  definition:
    lines:
    - 65
    - 65
    byte_range:
    - 2065
    - 2154
    five:
    - 89
    - 1
    - 0
    - 3
    - 8fec59ef81c6
- path: mykernel/include/linux/kernel/ioport.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 4a2ac2f58b56
  key: IORESOURCE_SYSRAM_MERGEABLE
  used_at: Q16
  lines:
  - 66
  - 66
  byte_range:
  - 2154
  - 2234
  five:
  - 80
  - 1
  - 0
  - 5
  - d9d9f1b7f1aa
  contract_line: 200
  version_class: P2
  anchor: IORESOURCE_SYSRAM_MERGEABLE
  expression: '0x04000000'
  value: 67108864
  type: int
  definition:
    lines:
    - 66
    - 66
    byte_range:
    - 2154
    - 2234
    five:
    - 80
    - 1
    - 0
    - 5
    - d9d9f1b7f1aa
- path: mykernel/include/linux/kernel/ioport.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 4a2ac2f58b56
  key: IORESOURCE_DISABLED
  used_at: Q17
  lines:
  - 70
  - 70
  byte_range:
  - 2321
  - 2365
  five:
  - 44
  - 1
  - 0
  - 6
  - 3a8bf3b049c2
  contract_line: 201
  version_class: P2
  anchor: IORESOURCE_DISABLED
  expression: '0x10000000'
  value: 268435456
  type: int
  definition:
    lines:
    - 70
    - 70
    byte_range:
    - 2321
    - 2365
    five:
    - 44
    - 1
    - 0
    - 6
    - 3a8bf3b049c2
- path: mykernel/include/linux/kernel/ioport.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 4a2ac2f58b56
  key: IORESOURCE_UNSET
  used_at: Q18
  lines:
  - 71
  - 71
  byte_range:
  - 2365
  - 2436
  five:
  - 71
  - 1
  - 0
  - 7
  - 3b767d8b1ad0
  contract_line: 202
  version_class: P2
  anchor: IORESOURCE_UNSET
  expression: '0x20000000'
  value: 536870912
  type: int
  definition:
    lines:
    - 71
    - 71
    byte_range:
    - 2365
    - 2436
    five:
    - 71
    - 1
    - 0
    - 7
    - 3b767d8b1ad0
- path: mykernel/include/linux/kernel/ioport.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 4a2ac2f58b56
  key: IORESOURCE_BUSY
  used_at: Q19
  lines:
  - 73
  - 73
  byte_range:
  - 2477
  - 2561
  five:
  - 84
  - 1
  - 0
  - 8
  - ff39be9fc9ae
  contract_line: 203
  version_class: P2
  anchor: IORESOURCE_BUSY
  expression: '0x80000000'
  value: 2147483648
  type: unsigned int
  definition:
    lines:
    - 73
    - 73
    byte_range:
    - 2477
    - 2561
    five:
    - 84
    - 1
    - 0
    - 8
    - ff39be9fc9ae
- path: mykernel/include/linux/kernel/ioport.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 4a2ac2f58b56
  key: IORESOURCE_SYSTEM_RAM
  used_at: Q20
  lines:
  - 76
  - 76
  byte_range:
  - 2597
  - 2664
  five:
  - 67
  - 1
  - 0
  - 3
  - 8c17c4f9ff22
  contract_line: 204
  version_class: P2
  anchor: IORESOURCE_SYSTEM_RAM
  expression: (IORESOURCE_MEM|IORESOURCE_SYSRAM)
  value: 16777728
  type: int
  definition:
    lines:
    - 76
    - 76
    byte_range:
    - 2597
    - 2664
    five:
    - 67
    - 1
    - 0
    - 3
    - 8c17c4f9ff22
- path: mykernel/include/linux/kernel/ioport.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 4a2ac2f58b56
  key: IORESOURCE_IRQ_HIGHEDGE
  used_at: Q21
  lines:
  - 79
  - 79
  byte_range:
  - 2712
  - 2753
  five:
  - 41
  - 1
  - 0
  - 3
  - 651f784c701c
  contract_line: 205
  version_class: P2
  anchor: IORESOURCE_IRQ_HIGHEDGE
  expression: (1<<0)
  value: 1
  type: int
  definition:
    lines:
    - 79
    - 79
    byte_range:
    - 2712
    - 2753
    five:
    - 41
    - 1
    - 0
    - 3
    - 651f784c701c
- path: mykernel/include/linux/kernel/ioport.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 4a2ac2f58b56
  key: IORESOURCE_IRQ_LOWEDGE
  used_at: Q22
  lines:
  - 80
  - 80
  byte_range:
  - 2753
  - 2793
  five:
  - 40
  - 1
  - 0
  - 3
  - 58501eb7322c
  contract_line: 206
  version_class: P2
  anchor: IORESOURCE_IRQ_LOWEDGE
  expression: (1<<1)
  value: 2
  type: int
  definition:
    lines:
    - 80
    - 80
    byte_range:
    - 2753
    - 2793
    five:
    - 40
    - 1
    - 0
    - 3
    - 58501eb7322c
- path: mykernel/include/linux/kernel/ioport.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 4a2ac2f58b56
  key: IORESOURCE_IRQ_HIGHLEVEL
  used_at: Q23
  lines:
  - 81
  - 81
  byte_range:
  - 2793
  - 2834
  five:
  - 41
  - 1
  - 0
  - 2
  - da7d7e5a42a2
  contract_line: 207
  version_class: P2
  anchor: IORESOURCE_IRQ_HIGHLEVEL
  expression: (1<<2)
  value: 4
  type: int
  definition:
    lines:
    - 81
    - 81
    byte_range:
    - 2793
    - 2834
    five:
    - 41
    - 1
    - 0
    - 2
    - da7d7e5a42a2
- path: mykernel/include/linux/kernel/ioport.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 4a2ac2f58b56
  key: IORESOURCE_IRQ_LOWLEVEL
  used_at: Q24
  lines:
  - 82
  - 82
  byte_range:
  - 2834
  - 2875
  five:
  - 41
  - 1
  - 0
  - 3
  - 7895260d0f35
  contract_line: 208
  version_class: P2
  anchor: IORESOURCE_IRQ_LOWLEVEL
  expression: (1<<3)
  value: 8
  type: int
  definition:
    lines:
    - 82
    - 82
    byte_range:
    - 2834
    - 2875
    five:
    - 41
    - 1
    - 0
    - 3
    - 7895260d0f35
- path: mykernel/include/linux/kernel/ioport.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 4a2ac2f58b56
  key: IORESOURCE_IRQ_SHAREABLE
  used_at: Q25
  lines:
  - 83
  - 83
  byte_range:
  - 2875
  - 2916
  five:
  - 41
  - 1
  - 0
  - 2
  - 570cc362b6c2
  contract_line: 209
  version_class: P2
  anchor: IORESOURCE_IRQ_SHAREABLE
  expression: (1<<4)
  value: 16
  type: int
  definition:
    lines:
    - 83
    - 83
    byte_range:
    - 2875
    - 2916
    five:
    - 41
    - 1
    - 0
    - 2
    - 570cc362b6c2
- path: mykernel/include/linux/kernel/ioport.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 4a2ac2f58b56
  key: IORESOURCE_IRQ_OPTIONAL
  used_at: Q26
  lines:
  - 84
  - 84
  byte_range:
  - 2916
  - 2957
  five:
  - 41
  - 1
  - 0
  - 3
  - 6c010ddd7f2a
  contract_line: 210
  version_class: P2
  anchor: IORESOURCE_IRQ_OPTIONAL
  expression: (1<<5)
  value: 32
  type: int
  definition:
    lines:
    - 84
    - 84
    byte_range:
    - 2916
    - 2957
    five:
    - 41
    - 1
    - 0
    - 3
    - 6c010ddd7f2a
- path: mykernel/include/linux/kernel/ioport.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 4a2ac2f58b56
  key: IORESOURCE_IRQ_WAKECAPABLE
  used_at: Q27
  lines:
  - 85
  - 85
  byte_range:
  - 2957
  - 3000
  five:
  - 43
  - 1
  - 0
  - 2
  - 3bb401cb6154
  contract_line: 211
  version_class: P2
  anchor: IORESOURCE_IRQ_WAKECAPABLE
  expression: (1<<6)
  value: 64
  type: int
  definition:
    lines:
    - 85
    - 85
    byte_range:
    - 2957
    - 3000
    five:
    - 43
    - 1
    - 0
    - 2
    - 3bb401cb6154
- path: mykernel/include/linux/kernel/ioport.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 4a2ac2f58b56
  key: IORESOURCE_DMA_TYPE_MASK
  used_at: Q28
  lines:
  - 88
  - 88
  byte_range:
  - 3048
  - 3089
  five:
  - 41
  - 1
  - 0
  - 2
  - 0d870a1e5cf6
  contract_line: 212
  version_class: P2
  anchor: IORESOURCE_DMA_TYPE_MASK
  expression: (3<<0)
  value: 3
  type: int
  definition:
    lines:
    - 88
    - 88
    byte_range:
    - 3048
    - 3089
    five:
    - 41
    - 1
    - 0
    - 2
    - 0d870a1e5cf6
- path: mykernel/include/linux/kernel/ioport.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 4a2ac2f58b56
  key: IORESOURCE_DMA_8BIT
  used_at: Q29
  lines:
  - 89
  - 89
  byte_range:
  - 3089
  - 3127
  five:
  - 38
  - 1
  - 0
  - 4
  - 563c8ef3d8fe
  contract_line: 213
  version_class: P2
  anchor: IORESOURCE_DMA_8BIT
  expression: (0<<0)
  value: 0
  type: int
  definition:
    lines:
    - 89
    - 89
    byte_range:
    - 3089
    - 3127
    five:
    - 38
    - 1
    - 0
    - 4
    - 563c8ef3d8fe
- path: mykernel/include/linux/kernel/ioport.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 4a2ac2f58b56
  key: IORESOURCE_DMA_8AND16BIT
  used_at: Q30
  lines:
  - 90
  - 90
  byte_range:
  - 3127
  - 3168
  five:
  - 41
  - 1
  - 0
  - 2
  - 7bee85f21e4c
  contract_line: 214
  version_class: P2
  anchor: IORESOURCE_DMA_8AND16BIT
  expression: (1<<0)
  value: 1
  type: int
  definition:
    lines:
    - 90
    - 90
    byte_range:
    - 3127
    - 3168
    five:
    - 41
    - 1
    - 0
    - 2
    - 7bee85f21e4c
- path: mykernel/include/linux/kernel/ioport.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 4a2ac2f58b56
  key: IORESOURCE_DMA_16BIT
  used_at: Q31
  lines:
  - 91
  - 91
  byte_range:
  - 3168
  - 3206
  five:
  - 38
  - 1
  - 0
  - 3
  - 34ea3c6e04d2
  contract_line: 215
  version_class: P2
  anchor: IORESOURCE_DMA_16BIT
  expression: (2<<0)
  value: 2
  type: int
  definition:
    lines:
    - 91
    - 91
    byte_range:
    - 3168
    - 3206
    five:
    - 38
    - 1
    - 0
    - 3
    - 34ea3c6e04d2
- path: mykernel/include/linux/kernel/ioport.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 4a2ac2f58b56
  key: IORESOURCE_DMA_MASTER
  used_at: Q32
  lines:
  - 93
  - 93
  byte_range:
  - 3207
  - 3246
  five:
  - 39
  - 1
  - 0
  - 3
  - 41e0ef560a11
  contract_line: 216
  version_class: P2
  anchor: IORESOURCE_DMA_MASTER
  expression: (1<<2)
  value: 4
  type: int
  definition:
    lines:
    - 93
    - 93
    byte_range:
    - 3207
    - 3246
    five:
    - 39
    - 1
    - 0
    - 3
    - 41e0ef560a11
- path: mykernel/include/linux/kernel/ioport.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 4a2ac2f58b56
  key: IORESOURCE_DMA_BYTE
  used_at: Q33
  lines:
  - 94
  - 94
  byte_range:
  - 3246
  - 3284
  five:
  - 38
  - 1
  - 0
  - 4
  - 9d25089093d3
  contract_line: 217
  version_class: P2
  anchor: IORESOURCE_DMA_BYTE
  expression: (1<<3)
  value: 8
  type: int
  definition:
    lines:
    - 94
    - 94
    byte_range:
    - 3246
    - 3284
    five:
    - 38
    - 1
    - 0
    - 4
    - 9d25089093d3
- path: mykernel/include/linux/kernel/ioport.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 4a2ac2f58b56
  key: IORESOURCE_DMA_WORD
  used_at: Q34
  lines:
  - 95
  - 95
  byte_range:
  - 3284
  - 3322
  five:
  - 38
  - 1
  - 0
  - 4
  - a87f9338f1db
  contract_line: 218
  version_class: P2
  anchor: IORESOURCE_DMA_WORD
  expression: (1<<4)
  value: 16
  type: int
  definition:
    lines:
    - 95
    - 95
    byte_range:
    - 3284
    - 3322
    five:
    - 38
    - 1
    - 0
    - 4
    - a87f9338f1db
- path: mykernel/include/linux/kernel/ioport.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 4a2ac2f58b56
  key: IORESOURCE_DMA_SPEED_MASK
  used_at: Q35
  lines:
  - 97
  - 97
  byte_range:
  - 3323
  - 3365
  five:
  - 42
  - 1
  - 0
  - 2
  - 97eb5fd9d76a
  contract_line: 219
  version_class: P2
  anchor: IORESOURCE_DMA_SPEED_MASK
  expression: (3<<6)
  value: 192
  type: int
  definition:
    lines:
    - 97
    - 97
    byte_range:
    - 3323
    - 3365
    five:
    - 42
    - 1
    - 0
    - 2
    - 97eb5fd9d76a
- path: mykernel/include/linux/kernel/ioport.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 4a2ac2f58b56
  key: IORESOURCE_DMA_COMPATIBLE
  used_at: Q36
  lines:
  - 98
  - 98
  byte_range:
  - 3365
  - 3407
  five:
  - 42
  - 1
  - 0
  - 2
  - 7ef37126d9cf
  contract_line: 220
  version_class: P2
  anchor: IORESOURCE_DMA_COMPATIBLE
  expression: (0<<6)
  value: 0
  type: int
  definition:
    lines:
    - 98
    - 98
    byte_range:
    - 3365
    - 3407
    five:
    - 42
    - 1
    - 0
    - 2
    - 7ef37126d9cf
- path: mykernel/include/linux/kernel/ioport.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 4a2ac2f58b56
  key: IORESOURCE_DMA_TYPEA
  used_at: Q37
  lines:
  - 99
  - 99
  byte_range:
  - 3407
  - 3445
  five:
  - 38
  - 1
  - 0
  - 3
  - 70f8d197c2e5
  contract_line: 221
  version_class: P2
  anchor: IORESOURCE_DMA_TYPEA
  expression: (1<<6)
  value: 64
  type: int
  definition:
    lines:
    - 99
    - 99
    byte_range:
    - 3407
    - 3445
    five:
    - 38
    - 1
    - 0
    - 3
    - 70f8d197c2e5
- path: mykernel/include/linux/kernel/ioport.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 4a2ac2f58b56
  key: IORESOURCE_DMA_TYPEB
  used_at: Q38
  lines:
  - 100
  - 100
  byte_range:
  - 3445
  - 3483
  five:
  - 38
  - 1
  - 0
  - 3
  - e4f756e3ec75
  contract_line: 222
  version_class: P2
  anchor: IORESOURCE_DMA_TYPEB
  expression: (2<<6)
  value: 128
  type: int
  definition:
    lines:
    - 100
    - 100
    byte_range:
    - 3445
    - 3483
    five:
    - 38
    - 1
    - 0
    - 3
    - e4f756e3ec75
- path: mykernel/include/linux/kernel/ioport.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 4a2ac2f58b56
  key: IORESOURCE_DMA_TYPEF
  used_at: Q39
  lines:
  - 101
  - 101
  byte_range:
  - 3483
  - 3521
  five:
  - 38
  - 1
  - 0
  - 3
  - 26cfecc1dedd
  contract_line: 223
  version_class: P2
  anchor: IORESOURCE_DMA_TYPEF
  expression: (3<<6)
  value: 192
  type: int
  definition:
    lines:
    - 101
    - 101
    byte_range:
    - 3483
    - 3521
    five:
    - 38
    - 1
    - 0
    - 3
    - 26cfecc1dedd
- path: mykernel/include/linux/kernel/ioport.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 4a2ac2f58b56
  key: IORESOURCE_MEM_WRITEABLE
  used_at: Q40
  lines:
  - 104
  - 104
  byte_range:
  - 3576
  - 3648
  five:
  - 72
  - 1
  - 0
  - 3
  - 7de38f2b2e9f
  contract_line: 224
  version_class: P2
  anchor: IORESOURCE_MEM_WRITEABLE
  expression: (1<<0)
  value: 1
  type: int
  definition:
    lines:
    - 104
    - 104
    byte_range:
    - 3576
    - 3648
    five:
    - 72
    - 1
    - 0
    - 3
    - 7de38f2b2e9f
- path: mykernel/include/linux/kernel/ioport.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 4a2ac2f58b56
  key: IORESOURCE_MEM_CACHEABLE
  used_at: Q41
  lines:
  - 105
  - 105
  byte_range:
  - 3648
  - 3721
  five:
  - 73
  - 1
  - 0
  - 3
  - 828925aff989
  contract_line: 225
  version_class: P2
  anchor: IORESOURCE_MEM_CACHEABLE
  expression: (1<<1)
  value: 2
  type: int
  definition:
    lines:
    - 105
    - 105
    byte_range:
    - 3648
    - 3721
    five:
    - 73
    - 1
    - 0
    - 3
    - 828925aff989
- path: mykernel/include/linux/kernel/ioport.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 4a2ac2f58b56
  key: IORESOURCE_MEM_RANGELENGTH
  used_at: Q42
  lines:
  - 106
  - 106
  byte_range:
  - 3721
  - 3798
  five:
  - 77
  - 1
  - 0
  - 3
  - 96826e7f284b
  contract_line: 226
  version_class: P2
  anchor: IORESOURCE_MEM_RANGELENGTH
  expression: (1<<2)
  value: 4
  type: int
  definition:
    lines:
    - 106
    - 106
    byte_range:
    - 3721
    - 3798
    five:
    - 77
    - 1
    - 0
    - 3
    - 96826e7f284b
- path: mykernel/include/linux/kernel/ioport.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 4a2ac2f58b56
  key: IORESOURCE_MEM_TYPE_MASK
  used_at: Q43
  lines:
  - 107
  - 107
  byte_range:
  - 3798
  - 3839
  five:
  - 41
  - 1
  - 0
  - 2
  - b608b019eb03
  contract_line: 227
  version_class: P2
  anchor: IORESOURCE_MEM_TYPE_MASK
  expression: (3<<3)
  value: 24
  type: int
  definition:
    lines:
    - 107
    - 107
    byte_range:
    - 3798
    - 3839
    five:
    - 41
    - 1
    - 0
    - 2
    - b608b019eb03
- path: mykernel/include/linux/kernel/ioport.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 4a2ac2f58b56
  key: IORESOURCE_MEM_8BIT
  used_at: Q44
  lines:
  - 108
  - 108
  byte_range:
  - 3839
  - 3877
  five:
  - 38
  - 1
  - 0
  - 4
  - eb7aebdc28b6
  contract_line: 228
  version_class: P2
  anchor: IORESOURCE_MEM_8BIT
  expression: (0<<3)
  value: 0
  type: int
  definition:
    lines:
    - 108
    - 108
    byte_range:
    - 3839
    - 3877
    five:
    - 38
    - 1
    - 0
    - 4
    - eb7aebdc28b6
- path: mykernel/include/linux/kernel/ioport.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 4a2ac2f58b56
  key: IORESOURCE_MEM_16BIT
  used_at: Q45
  lines:
  - 109
  - 109
  byte_range:
  - 3877
  - 3915
  five:
  - 38
  - 1
  - 0
  - 3
  - 0bb1119201fe
  contract_line: 229
  version_class: P2
  anchor: IORESOURCE_MEM_16BIT
  expression: (1<<3)
  value: 8
  type: int
  definition:
    lines:
    - 109
    - 109
    byte_range:
    - 3877
    - 3915
    five:
    - 38
    - 1
    - 0
    - 3
    - 0bb1119201fe
- path: mykernel/include/linux/kernel/ioport.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 4a2ac2f58b56
  key: IORESOURCE_MEM_8AND16BIT
  used_at: Q46
  lines:
  - 110
  - 110
  byte_range:
  - 3915
  - 3956
  five:
  - 41
  - 1
  - 0
  - 2
  - 00fc971adf6b
  contract_line: 230
  version_class: P2
  anchor: IORESOURCE_MEM_8AND16BIT
  expression: (2<<3)
  value: 16
  type: int
  definition:
    lines:
    - 110
    - 110
    byte_range:
    - 3915
    - 3956
    five:
    - 41
    - 1
    - 0
    - 2
    - 00fc971adf6b
- path: mykernel/include/linux/kernel/ioport.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 4a2ac2f58b56
  key: IORESOURCE_MEM_32BIT
  used_at: Q47
  lines:
  - 111
  - 111
  byte_range:
  - 3956
  - 3994
  five:
  - 38
  - 1
  - 0
  - 3
  - f9c294ee80e8
  contract_line: 231
  version_class: P2
  anchor: IORESOURCE_MEM_32BIT
  expression: (3<<3)
  value: 24
  type: int
  definition:
    lines:
    - 111
    - 111
    byte_range:
    - 3956
    - 3994
    five:
    - 38
    - 1
    - 0
    - 3
    - f9c294ee80e8
- path: mykernel/include/linux/kernel/ioport.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 4a2ac2f58b56
  key: IORESOURCE_MEM_SHADOWABLE
  used_at: Q48
  lines:
  - 112
  - 112
  byte_range:
  - 3994
  - 4069
  five:
  - 75
  - 1
  - 0
  - 3
  - 53ee1720506a
  contract_line: 232
  version_class: P2
  anchor: IORESOURCE_MEM_SHADOWABLE
  expression: (1<<5)
  value: 32
  type: int
  definition:
    lines:
    - 112
    - 112
    byte_range:
    - 3994
    - 4069
    five:
    - 75
    - 1
    - 0
    - 3
    - 53ee1720506a
- path: mykernel/include/linux/kernel/ioport.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 4a2ac2f58b56
  key: IORESOURCE_MEM_EXPANSIONROM
  used_at: Q49
  lines:
  - 113
  - 113
  byte_range:
  - 4069
  - 4113
  five:
  - 44
  - 1
  - 0
  - 2
  - 3caa7824f7fa
  contract_line: 233
  version_class: P2
  anchor: IORESOURCE_MEM_EXPANSIONROM
  expression: (1<<6)
  value: 64
  type: int
  definition:
    lines:
    - 113
    - 113
    byte_range:
    - 4069
    - 4113
    five:
    - 44
    - 1
    - 0
    - 2
    - 3caa7824f7fa
- path: mykernel/include/linux/kernel/ioport.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 4a2ac2f58b56
  key: IORESOURCE_MEM_NONPOSTED
  used_at: Q50
  lines:
  - 114
  - 114
  byte_range:
  - 4113
  - 4154
  five:
  - 41
  - 1
  - 0
  - 2
  - 75cf079b2eb4
  contract_line: 234
  version_class: P2
  anchor: IORESOURCE_MEM_NONPOSTED
  expression: (1<<7)
  value: 128
  type: int
  definition:
    lines:
    - 114
    - 114
    byte_range:
    - 4113
    - 4154
    five:
    - 41
    - 1
    - 0
    - 2
    - 75cf079b2eb4
- path: mykernel/include/linux/kernel/ioport.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 4a2ac2f58b56
  key: IORESOURCE_IO_16BIT_ADDR
  used_at: Q51
  lines:
  - 117
  - 117
  byte_range:
  - 4202
  - 4243
  five:
  - 41
  - 1
  - 0
  - 2
  - 9bc0a77e662f
  contract_line: 235
  version_class: P2
  anchor: IORESOURCE_IO_16BIT_ADDR
  expression: (1<<0)
  value: 1
  type: int
  definition:
    lines:
    - 117
    - 117
    byte_range:
    - 4202
    - 4243
    five:
    - 41
    - 1
    - 0
    - 2
    - 9bc0a77e662f
- path: mykernel/include/linux/kernel/ioport.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 4a2ac2f58b56
  key: IORESOURCE_IO_FIXED
  used_at: Q52
  lines:
  - 118
  - 118
  byte_range:
  - 4243
  - 4281
  five:
  - 38
  - 1
  - 0
  - 4
  - 1e67bfce8247
  contract_line: 236
  version_class: P2
  anchor: IORESOURCE_IO_FIXED
  expression: (1<<1)
  value: 2
  type: int
  definition:
    lines:
    - 118
    - 118
    byte_range:
    - 4243
    - 4281
    five:
    - 38
    - 1
    - 0
    - 4
    - 1e67bfce8247
- path: mykernel/include/linux/kernel/ioport.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 4a2ac2f58b56
  key: IORESOURCE_IO_SPARSE
  used_at: Q53
  lines:
  - 119
  - 119
  byte_range:
  - 4281
  - 4319
  five:
  - 38
  - 1
  - 0
  - 3
  - a37691187e43
  contract_line: 237
  version_class: P2
  anchor: IORESOURCE_IO_SPARSE
  expression: (1<<2)
  value: 4
  type: int
  definition:
    lines:
    - 119
    - 119
    byte_range:
    - 4281
    - 4319
    five:
    - 38
    - 1
    - 0
    - 3
    - a37691187e43
- path: mykernel/include/linux/kernel/ioport.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 4a2ac2f58b56
  key: 非汇编条件与声明
  used_at: O01
  lines:
  - 12
  - 18
  byte_range:
  - 224
  - 444
  five:
  - 220
  - 7
  - 0
  - 13
  - 1ba3f77b7b95
  contract_line: 238
  version_class: ORDINARY
- path: mykernel/include/linux/kernel/ioport.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 4a2ac2f58b56
  key: 作者对标志和展示的注释
  used_at: O02
  lines:
  - 32
  - 37
  byte_range:
  - 719
  - 877
  five:
  - 158
  - 6
  - 0
  - 6
  - 0a476154ce45
  contract_line: 239
  version_class: ORDINARY
- path: mykernel/include/linux/kernel/ioport.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 4a2ac2f58b56
  key: PnP IRQ 标题
  used_at: O03
  lines:
  - 78
  - 78
  byte_range:
  - 2665
  - 2712
  five:
  - 47
  - 1
  - 0
  - 1
  - 8385598b9ce3
  contract_line: 240
  version_class: ORDINARY
- path: mykernel/include/linux/kernel/ioport.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 4a2ac2f58b56
  key: PnP DMA 标题
  used_at: O04
  lines:
  - 87
  - 87
  byte_range:
  - 3001
  - 3048
  five:
  - 47
  - 1
  - 0
  - 1
  - b94a58df6efc
  contract_line: 241
  version_class: ORDINARY
- path: mykernel/include/linux/kernel/ioport.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 4a2ac2f58b56
  key: PnP 内存标题
  used_at: O05
  lines:
  - 103
  - 103
  byte_range:
  - 3522
  - 3576
  five:
  - 54
  - 1
  - 0
  - 1
  - 665e61720e21
  contract_line: 242
  version_class: ORDINARY
- path: mykernel/include/linux/kernel/ioport.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 4a2ac2f58b56
  key: PnP I/O 标题
  used_at: O06
  lines:
  - 116
  - 116
  byte_range:
  - 4155
  - 4202
  five:
  - 47
  - 1
  - 0
  - 1
  - 4a319c9554eb
  contract_line: 243
  version_class: ORDINARY
- path: mykernel/include/linux/kernel/ioport.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 4a2ac2f58b56
  key: PCI ROM/普通 PCI 使用例
  used_at: O07
  lines:
  - 121
  - 127
  byte_range:
  - 4320
  - 4736
  five:
  - 416
  - 7
  - 0
  - 18
  - 6a2fbf9399d1
  contract_line: 244
  version_class: ORDINARY
- path: mykernel/include/linux/kernel/ioport.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 4a2ac2f58b56
  key: 注释中的类型帮助函数
  used_at: O08
  lines:
  - 225
  - 232
  byte_range:
  - 8606
  - 8880
  five:
  - 274
  - 8
  - 0
  - 10
  - 1e7d1ea06ff2
  contract_line: 245
  version_class: ORDINARY
- path: mykernel/lib/printf/vsprintf.c
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 7a3786ed49c0
  key: 注释中的资源显示分支
  used_at: O09
  lines:
  - 1020
  - 1039
  byte_range:
  - 26638
  - 27367
  five:
  - 729
  - 20
  - 0
  - 33
  - f815ad1b859e
  contract_line: 246
  version_class: ORDINARY
- path: mykernel/lib/printf/vsprintf.c
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 7a3786ed49c0
  key: 注释中的 R/r 格式入口
  used_at: O10
  lines:
  - 2315
  - 2317
  byte_range:
  - 61909
  - 61992
  five:
  - 83
  - 3
  - 0
  - 4
  - e2976bfbcec9
  contract_line: 247
  version_class: ORDINARY
- path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pnp-resource-flags-255/kernel-pnp-resource-flags.md
  version: 作者冻结字节
  blob: c6abba34ae83
  sha256_short12: 33f58cd94a57
  key: 十八案取数
  used_at: E实复开T的作者定稿原行
  lines:
  - 3469
  - 3486
  byte_range:
  - 58050
  - 61760
  five:
  - 3710
  - 18
  - 0
  - 0
  - 97229b15083f
- path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pnp-resource-flags-255/deferred-findings.yaml
  version: 作者冻结字节
  blob: 218fecdbb8f0
  sha256_short12: 4003c5ec14f2
  uses:
  - key: /repairs/R253-01
    used_at: E独立回取并复算三项
    lines:
    - 26578
    - 26578
    byte_range:
    - 463448
    - 469803
    five:
    - 6355
    - 1
    - 0
    - 0
    - ae36687aae88
  - key: /repairs/R254-01
    used_at: E独立回取并复算三项
    lines:
    - 26579
    - 26579
    byte_range:
    - 469803
    - 470895
    five:
    - 1092
    - 1
    - 0
    - 0
    - 8af85caa63cb
  - key: /repairs/R254-02
    used_at: E独立回取并复算三项
    lines:
    - 26580
    - 26580
    byte_range:
    - 470895
    - 474137
    five:
    - 3242
    - 1
    - 0
    - 0
    - 3ec08916644c
- path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-BRIDGE-BUS-NUMBERS-253-review.md
  version_short12: e0837647b02d
  blob: ba8eed7dcf0a
  ref: refs/heads/agent/MYOS2-LEAD-002
  uses:
  - key: I253.D00-253 原序
    used_at: D补证输入与消费指向同一实句
    lines:
    - 247
    - 247
    byte_range:
    - 23236
    - 23620
    five:
    - 384
    - 1
    - 0
    - 0
    - 241186430c62
- path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcix-read-split-limits-254/deferred-findings.yaml
  version_short12: bb1d67b47a45
  blob: 04b3cd391ee6
  ref: refs/heads/claude/dazzling-cori-q0dnyt
  uses:
  - key: /documentation_history
    used_at: 151条旧首诊原字段逐笔纠正
    lines:
    - 27889
    - 28039
    byte_range:
    - 1886382
    - 2270458
    five:
    - 384076
    - 151
    - 0
    - 0
    - 2a72b4257440
- path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-virtual-channel-resources-248/facts-and-boundaries.yaml
  version_short12: 773ea4f31cef
  blob: a9a9365af4a4
  ref: refs/heads/claude/dazzling-cori-q0dnyt
  uses:
  - key: A第248批实格及必要结构
    used_at: R254-02 历史图独立重计
    lines:
    - 416
    - 700
    byte_range:
    - 6872
    - 476225
    five:
    - 469353
    - 285
    - 0
    - 0
    - 8df72abbb9c1
  - key: E14
    used_at: 独立末格及输入窗
    lines:
    - 700
    - 700
    byte_range:
    - 474389
    - 476225
    five:
    - 1836
    - 1
    - 0
    - 0
    - be8c756c819d
- path: mykernel/include/linux/kernel/ioport.h
  version_short12: a039d9803ade
  blob: 4a2ac2f58b56
  ref: refs/remotes/origin/time
  uses:
  - file_five:
    - 13936
    - 353
    - 0
    - 839
    - 846d1a050313
- path: mykernel/lib/printf/vsprintf.c
  version_short12: a039d9803ade
  blob: 7a3786ed49c0
  ref: refs/remotes/origin/time
  uses:
  - file_five:
    - 92585
    - 3612
    - 0
    - 4950
    - 606edffe22ef
- path: mykernel/scripts/options_flags.cmake
  version_short12: a039d9803ade
  blob: 6019436417ad
  ref: refs/remotes/origin/time
  uses:
  - key: 选项探针
    used_at: P3/P4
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
- path: mykernel/debug/panic.c
  version_short12: a039d9803ade
  blob: 2e9d5b195559
  ref: refs/remotes/origin/time
  uses:
  - key: panic 内探针
    used_at: P3/P4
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
- path: mykernel/include/linux/kernel/ioport.h
  version_short12: 265f8a5a04cd
  blob: 4a2ac2f58b56
  ref: refs/remotes/origin/master
  uses:
  - file_five:
    - 13936
    - 353
    - 0
    - 839
    - 846d1a050313
- path: mykernel/lib/printf/vsprintf.c
  version_short12: 265f8a5a04cd
  blob: 7a3786ed49c0
  ref: refs/remotes/origin/master
  uses:
  - file_five:
    - 92585
    - 3612
    - 0
    - 4950
    - 606edffe22ef
- path: mykernel/scripts/options_flags.cmake
  version_short12: 265f8a5a04cd
  blob: 6019436417ad
  ref: refs/remotes/origin/master
  uses:
  - key: 选项探针
    used_at: P3/P4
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
- path: mykernel/debug/panic.c
  version_short12: 265f8a5a04cd
  blob: 2e9d5b195559
  ref: refs/remotes/origin/master
  uses:
  - key: panic 内探针
    used_at: P3/P4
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
- path: mykernel/include/linux/kernel/ioport.h
  version_short12: e8e60cd19540
  blob: 4a2ac2f58b56
  ref: refs/heads/master
  uses:
  - file_five:
    - 13936
    - 353
    - 0
    - 839
    - 846d1a050313
- path: mykernel/lib/printf/vsprintf.c
  version_short12: e8e60cd19540
  blob: 7a3786ed49c0
  ref: refs/heads/master
  uses:
  - file_five:
    - 92585
    - 3612
    - 0
    - 4950
    - 606edffe22ef
- path: mykernel/scripts/options_flags.cmake
  version_short12: e8e60cd19540
  blob: 69f129d529fe
  ref: refs/heads/master
  uses:
  - key: 选项探针
    used_at: P3/P4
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
- path: mykernel/debug/panic.c
  version_short12: e8e60cd19540
  blob: a66882bf491d
  ref: refs/heads/master
  uses:
  - key: panic 内探针
    used_at: P3/P4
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
open_questions:
- 三项文档补证及两组集合待具名独审。
- 真实 PnP 描述符来源、同次 flags 和消费者的实际采用待证。
signed_by: MYOS2-LEAD-002-CODEX-EXEC-115
author_task_id: 01a2c02b-8c29-7b80-a5d7-970ebf83a075
turn_id: 01a2c02b-993c-7da3-a230-50408d044df1
signed_at: '2026-12-29T13:17:57.942756+08:00'
client_model: gpt-6.2-sol
client_reasoning_effort: max
subscription: existing_only
backend_attestation: UNATTESTED
P13:
  native: &id001
    ordinal: 464
    physical: 465
    utc: '2026-12-29T05:17:53.757Z'
    sha256_short12: 152c200fd353
  order:
  - input_tokens
  - cached_input_tokens
  - cache_write_input_tokens
  - output_tokens
  - reasoning_output_tokens
  - total_tokens
  last:
  - 368473
  - 367762
  - 0
  - 2700
  - 464
  - 371173
  total:
  - 16846279
  - 16476982
  - 0
  - 62014
  - 13867
  - 16908293
  peak_native: *id001
  peak_last:
  - 368473
  - 367762
  - 0
  - 2700
  - 464
  - 371173
  peak_total:
  - 16846279
  - 16476982
  - 0
  - 62014
  - 13867
  - 16908293
  context_window: 475000
stage: E
read_return:
  ordinal: 454
  physical: 455
  utc: '2026-12-29T05:17:13.473Z'
  sha256_short12: 2b9e7de1fc18
read_record_sha256_short12: 6956ecab6bca
selected_cases:
- C06
- C08
- C12
- C17
totals:
- 96
- 52
- 44
- 52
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
frozen_inputs:
  A:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pnp-resource-flags-255/facts-and-boundaries.yaml
    version: 作者冻结字节
    blob: 2d9171234347
    sha256_short12: 3edb5abb7209
    five:
    - 293963
    - 2520
    - 0
    - 0
    - 3edb5abb7209
    line_count: 2520
    actual_artifact_role: 位掩码图实物
    signature_at: '2026-12-29T13:06:28.944797+08:00'
    inputs_declared: 61
    P2_tags: 0
    physical_input_binder:
      path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pnp-resource-flags-255/facts-and-boundaries.yaml
      version: 作者冻结字节
      blob: 2d9171234347
      sha256_short12: 3edb5abb7209
      key: 身份与文件头
      used_at: 位掩码图实物
      lines:
      - 1
      - 18
      byte_range:
      - 0
      - 562
      five:
      - 562
      - 18
      - 0
      - 0
      - c9e016f42b05
  B:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pnp-resource-flags-255/kernel-pnp-resource-flags-paths.dot
    version: 作者冻结字节
    blob: 707b33e73e38
    sha256_short12: 0536b2fe7f71
    five:
    - 340257
    - 2528
    - 0
    - 0
    - 0536b2fe7f71
    line_count: 2528
    actual_artifact_role: 商余图实物
    signature_at: '2026-12-29T13:06:33.419862+08:00'
    inputs_declared: 61
    P2_tags: 0
    physical_input_binder:
      path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pnp-resource-flags-255/kernel-pnp-resource-flags-paths.dot
      version: 作者冻结字节
      blob: 707b33e73e38
      sha256_short12: 0536b2fe7f71
      key: 身份与文件头
      used_at: 商余图实物
      lines:
      - 1
      - 18
      byte_range:
      - 0
      - 533
      five:
      - 533
      - 18
      - 0
      - 0
      - c2958b0bf454
  D:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pnp-resource-flags-255/deferred-findings.yaml
    version: 作者冻结字节
    blob: 218fecdbb8f0
    sha256_short12: 4003c5ec14f2
    five:
    - 3103112
    - 29132
    - 0
    - 0
    - 4003c5ec14f2
    line_count: 29132
    actual_artifact_role: 三项补证与原账
    signature_at: '2026-12-29T13:16:06.480533+08:00'
    inputs_declared: 265
    P2_tags: 0
    physical_input_binder:
      path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pnp-resource-flags-255/deferred-findings.yaml
      version: 作者冻结字节
      blob: 218fecdbb8f0
      sha256_short12: 4003c5ec14f2
      key: 身份与文件头
      used_at: 三项补证与原账
      lines:
      - 1
      - 18
      byte_range:
      - 0
      - 572
      five:
      - 572
      - 18
      - 0
      - 0
      - 0cf2d7d18633
  T:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pnp-resource-flags-255/kernel-pnp-resource-flags.md
    version: 作者冻结字节
    blob: c6abba34ae83
    sha256_short12: 33f58cd94a57
    five:
    - 62242
    - 3491
    - 0
    - 0
    - 33f58cd94a57
    line_count: 3491
    actual_artifact_role: 18案最终原表
    signature_at: '2026-12-29T13:17:13.076489+08:00'
    inputs_declared: 71
    P2_tags: 0
    physical_input_binder:
      path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pnp-resource-flags-255/kernel-pnp-resource-flags.md
      version: 作者冻结字节
      blob: c6abba34ae83
      sha256_short12: 33f58cd94a57
      key: 身份与文件头
      used_at: 18案最终原表
      lines:
      - 1
      - 18
      byte_range:
      - 0
      - 563
      five:
      - 563
      - 18
      - 0
      - 0
      - fb65fe6c7975
graph_actual_objects:
  A:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pnp-resource-flags-255/facts-and-boundaries.yaml
    blob: 2d9171234347
    five:
    - 293963
    - 2520
    - 0
    - 0
    - 3edb5abb7209
    definitions:
      E01:
        line:
          lines:
          - 2255
          - 2255
          byte_range:
          - 34307
          - 34463
          five:
          - 156
          - 1
          - 0
          - 0
          - d028d53cc416
        payload:
          lines:
          - 2255
          - 2255
          byte_range:
          - 34316
          - 34462
          five:
          - 146
          - 0
          - 0
          - 0
          - 4f7269e15a54
        key: A.defs.E01
        value_sha256_short12: e8adbfb803fb
      E02:
        line:
          lines:
          - 2256
          - 2256
          byte_range:
          - 34463
          - 34657
          five:
          - 194
          - 1
          - 0
          - 0
          - 62d726439eb0
        payload:
          lines:
          - 2256
          - 2256
          byte_range:
          - 34472
          - 34656
          five:
          - 184
          - 0
          - 0
          - 0
          - b7b591a02f2e
        key: A.defs.E02
        value_sha256_short12: 54c95faee335
      E03:
        line:
          lines:
          - 2257
          - 2257
          byte_range:
          - 34657
          - 34862
          five:
          - 205
          - 1
          - 0
          - 0
          - 3a6d2aab1d4a
        payload:
          lines:
          - 2257
          - 2257
          byte_range:
          - 34666
          - 34861
          five:
          - 195
          - 0
          - 0
          - 0
          - a9640320b945
        key: A.defs.E03
        value_sha256_short12: 9677d14b0ace
      E04:
        line:
          lines:
          - 2258
          - 2258
          byte_range:
          - 34862
          - 35059
          five:
          - 197
          - 1
          - 0
          - 0
          - f2fe920340ba
        payload:
          lines:
          - 2258
          - 2258
          byte_range:
          - 34871
          - 35058
          five:
          - 187
          - 0
          - 0
          - 0
          - 21a86ba7a1b3
        key: A.defs.E04
        value_sha256_short12: 0ea9182e4805
      E05:
        line:
          lines:
          - 2259
          - 2259
          byte_range:
          - 35059
          - 35251
          five:
          - 192
          - 1
          - 0
          - 0
          - 6f652d2a684b
        payload:
          lines:
          - 2259
          - 2259
          byte_range:
          - 35068
          - 35250
          five:
          - 182
          - 0
          - 0
          - 0
          - 7a9e4d66c1e1
        key: A.defs.E05
        value_sha256_short12: 28742a9e3a9f
      E06:
        line:
          lines:
          - 2260
          - 2260
          byte_range:
          - 35251
          - 35528
          five:
          - 277
          - 1
          - 0
          - 0
          - 8659dd2a1ac9
        payload:
          lines:
          - 2260
          - 2260
          byte_range:
          - 35260
          - 35527
          five:
          - 267
          - 0
          - 0
          - 0
          - d893f6626dd0
        key: A.defs.E06
        value_sha256_short12: d89fcf0335c4
      E07:
        line:
          lines:
          - 2261
          - 2261
          byte_range:
          - 35528
          - 35841
          five:
          - 313
          - 1
          - 0
          - 0
          - 6a316d9d90fe
        payload:
          lines:
          - 2261
          - 2261
          byte_range:
          - 35537
          - 35840
          five:
          - 303
          - 0
          - 0
          - 0
          - 2e709b26477b
        key: A.defs.E07
        value_sha256_short12: 0e0bd7c84f58
      E08:
        line:
          lines:
          - 2262
          - 2262
          byte_range:
          - 35841
          - 36163
          five:
          - 322
          - 1
          - 0
          - 0
          - a4ddfeab1310
        payload:
          lines:
          - 2262
          - 2262
          byte_range:
          - 35850
          - 36162
          five:
          - 312
          - 0
          - 0
          - 0
          - 5b421466c89a
        key: A.defs.E08
        value_sha256_short12: 0972e1fe5923
      E09:
        line:
          lines:
          - 2263
          - 2263
          byte_range:
          - 36163
          - 36384
          five:
          - 221
          - 1
          - 0
          - 0
          - 31cd85324c85
        payload:
          lines:
          - 2263
          - 2263
          byte_range:
          - 36172
          - 36383
          five:
          - 211
          - 0
          - 0
          - 0
          - f322d029ec7a
        key: A.defs.E09
        value_sha256_short12: cf7af3adf016
      E10:
        line:
          lines:
          - 2264
          - 2264
          byte_range:
          - 36384
          - 36590
          five:
          - 206
          - 1
          - 0
          - 0
          - e69f31dd9a36
        payload:
          lines:
          - 2264
          - 2264
          byte_range:
          - 36393
          - 36589
          five:
          - 196
          - 0
          - 0
          - 0
          - 700a6c90e9c0
        key: A.defs.E10
        value_sha256_short12: 453ba539481c
      E11:
        line:
          lines:
          - 2265
          - 2265
          byte_range:
          - 36590
          - 36831
          five:
          - 241
          - 1
          - 0
          - 0
          - 064d44ade809
        payload:
          lines:
          - 2265
          - 2265
          byte_range:
          - 36599
          - 36830
          five:
          - 231
          - 0
          - 0
          - 0
          - ba3fbb250fd7
        key: A.defs.E11
        value_sha256_short12: 43d535bac586
      E12:
        line:
          lines:
          - 2266
          - 2266
          byte_range:
          - 36831
          - 37057
          five:
          - 226
          - 1
          - 0
          - 0
          - ef722d244b67
        payload:
          lines:
          - 2266
          - 2266
          byte_range:
          - 36840
          - 37056
          five:
          - 216
          - 0
          - 0
          - 0
          - 0d028c4e643f
        key: A.defs.E12
        value_sha256_short12: 05f0241c70ea
    inputs:
      C01:
        line:
          lines:
          - 2268
          - 2268
          byte_range:
          - 37065
          - 37201
          five:
          - 136
          - 1
          - 0
          - 0
          - b61527c59fdf
        payload:
          lines:
          - 2268
          - 2268
          byte_range:
          - 37074
          - 37200
          five:
          - 126
          - 0
          - 0
          - 0
          - 2f42e1374e43
        key: A.inputs.C01
        value_sha256_short12: 0fd9fa85aec0
      C02:
        line:
          lines:
          - 2269
          - 2269
          byte_range:
          - 37201
          - 37343
          five:
          - 142
          - 1
          - 0
          - 0
          - b65cb8f4ded8
        payload:
          lines:
          - 2269
          - 2269
          byte_range:
          - 37210
          - 37342
          five:
          - 132
          - 0
          - 0
          - 0
          - 0a22af045827
        key: A.inputs.C02
        value_sha256_short12: 82cf1ad16a78
      C03:
        line:
          lines:
          - 2270
          - 2270
          byte_range:
          - 37343
          - 37479
          five:
          - 136
          - 1
          - 0
          - 0
          - ad9824135f2a
        payload:
          lines:
          - 2270
          - 2270
          byte_range:
          - 37352
          - 37478
          five:
          - 126
          - 0
          - 0
          - 0
          - be350309adab
        key: A.inputs.C03
        value_sha256_short12: 349262f089d7
      C04:
        line:
          lines:
          - 2271
          - 2271
          byte_range:
          - 37479
          - 37620
          five:
          - 141
          - 1
          - 0
          - 0
          - 81dc30d1c834
        payload:
          lines:
          - 2271
          - 2271
          byte_range:
          - 37488
          - 37619
          five:
          - 131
          - 0
          - 0
          - 0
          - ac43d9767bb7
        key: A.inputs.C04
        value_sha256_short12: b608ca23ef46
      C05:
        line:
          lines:
          - 2272
          - 2272
          byte_range:
          - 37620
          - 37756
          five:
          - 136
          - 1
          - 0
          - 0
          - 7862d0d8c5ef
        payload:
          lines:
          - 2272
          - 2272
          byte_range:
          - 37629
          - 37755
          five:
          - 126
          - 0
          - 0
          - 0
          - f3748cd7b116
        key: A.inputs.C05
        value_sha256_short12: 15b8583aacb2
      C06:
        line:
          lines:
          - 2273
          - 2273
          byte_range:
          - 37756
          - 37897
          five:
          - 141
          - 1
          - 0
          - 0
          - 5131b6bf603d
        payload:
          lines:
          - 2273
          - 2273
          byte_range:
          - 37765
          - 37896
          five:
          - 131
          - 0
          - 0
          - 0
          - ddbf183cdb8b
        key: A.inputs.C06
        value_sha256_short12: 6ef76d18298e
      C07:
        line:
          lines:
          - 2274
          - 2274
          byte_range:
          - 37897
          - 38037
          five:
          - 140
          - 1
          - 0
          - 0
          - 0be33b901060
        payload:
          lines:
          - 2274
          - 2274
          byte_range:
          - 37906
          - 38036
          five:
          - 130
          - 0
          - 0
          - 0
          - 6e0790211a6c
        key: A.inputs.C07
        value_sha256_short12: dc3454c9adb1
      C08:
        line:
          lines:
          - 2275
          - 2275
          byte_range:
          - 38037
          - 38179
          five:
          - 142
          - 1
          - 0
          - 0
          - 08fa921914d3
        payload:
          lines:
          - 2275
          - 2275
          byte_range:
          - 38046
          - 38178
          five:
          - 132
          - 0
          - 0
          - 0
          - 61c564466b0c
        key: A.inputs.C08
        value_sha256_short12: 0df96689d3a7
      C09:
        line:
          lines:
          - 2276
          - 2276
          byte_range:
          - 38179
          - 38315
          five:
          - 136
          - 1
          - 0
          - 0
          - ac1ed7d5efb8
        payload:
          lines:
          - 2276
          - 2276
          byte_range:
          - 38188
          - 38314
          five:
          - 126
          - 0
          - 0
          - 0
          - af6bad8efe82
        key: A.inputs.C09
        value_sha256_short12: 3817758ceeff
      C10:
        line:
          lines:
          - 2277
          - 2277
          byte_range:
          - 38315
          - 38450
          five:
          - 135
          - 1
          - 0
          - 0
          - 4e12b7df13ae
        payload:
          lines:
          - 2277
          - 2277
          byte_range:
          - 38324
          - 38449
          five:
          - 125
          - 0
          - 0
          - 0
          - 4cae657b5e92
        key: A.inputs.C10
        value_sha256_short12: f3d8785421e6
      C11:
        line:
          lines:
          - 2278
          - 2278
          byte_range:
          - 38450
          - 38585
          five:
          - 135
          - 1
          - 0
          - 0
          - 0324764cb792
        payload:
          lines:
          - 2278
          - 2278
          byte_range:
          - 38459
          - 38584
          five:
          - 125
          - 0
          - 0
          - 0
          - 7221fd2dd56e
        key: A.inputs.C11
        value_sha256_short12: 0c898dc6c75a
      C12:
        line:
          lines:
          - 2279
          - 2279
          byte_range:
          - 38585
          - 38719
          five:
          - 134
          - 1
          - 0
          - 0
          - 1799155578ea
        payload:
          lines:
          - 2279
          - 2279
          byte_range:
          - 38594
          - 38718
          five:
          - 124
          - 0
          - 0
          - 0
          - 42dd57c4122d
        key: A.inputs.C12
        value_sha256_short12: 60cb11714bf3
      C13:
        line:
          lines:
          - 2280
          - 2280
          byte_range:
          - 38719
          - 38854
          five:
          - 135
          - 1
          - 0
          - 0
          - 1381069cf6a0
        payload:
          lines:
          - 2280
          - 2280
          byte_range:
          - 38728
          - 38853
          five:
          - 125
          - 0
          - 0
          - 0
          - 5cb4cb358044
        key: A.inputs.C13
        value_sha256_short12: 4a08d073a003
      C14:
        line:
          lines:
          - 2281
          - 2281
          byte_range:
          - 38854
          - 38990
          five:
          - 136
          - 1
          - 0
          - 0
          - 6f6140e78f15
        payload:
          lines:
          - 2281
          - 2281
          byte_range:
          - 38863
          - 38989
          five:
          - 126
          - 0
          - 0
          - 0
          - 66b251a49329
        key: A.inputs.C14
        value_sha256_short12: 41b11971e1fb
      C15:
        line:
          lines:
          - 2282
          - 2282
          byte_range:
          - 38990
          - 39125
          five:
          - 135
          - 1
          - 0
          - 0
          - 21e013fdad3a
        payload:
          lines:
          - 2282
          - 2282
          byte_range:
          - 38999
          - 39124
          five:
          - 125
          - 0
          - 0
          - 0
          - 12a64737d500
        key: A.inputs.C15
        value_sha256_short12: 08b8d13990b0
      C16:
        line:
          lines:
          - 2283
          - 2283
          byte_range:
          - 39125
          - 39260
          five:
          - 135
          - 1
          - 0
          - 0
          - 0461cdb7d8b5
        payload:
          lines:
          - 2283
          - 2283
          byte_range:
          - 39134
          - 39259
          five:
          - 125
          - 0
          - 0
          - 0
          - 9ad7cffdd225
        key: A.inputs.C16
        value_sha256_short12: cd79765351c1
      C17:
        line:
          lines:
          - 2284
          - 2284
          byte_range:
          - 39260
          - 39396
          five:
          - 136
          - 1
          - 0
          - 0
          - 6f12e264df76
        payload:
          lines:
          - 2284
          - 2284
          byte_range:
          - 39269
          - 39395
          five:
          - 126
          - 0
          - 0
          - 0
          - 5c583cc6079b
        key: A.inputs.C17
        value_sha256_short12: 111d9d37eb6f
      C18:
        line:
          lines:
          - 2285
          - 2285
          byte_range:
          - 39396
          - 39532
          five:
          - 136
          - 1
          - 0
          - 0
          - 8299d76bd492
        payload:
          lines:
          - 2285
          - 2285
          byte_range:
          - 39405
          - 39531
          five:
          - 126
          - 0
          - 0
          - 0
          - 2e807c0e09e4
        key: A.inputs.C18
        value_sha256_short12: c2071082392f
    consumed_cell_line_range:
    - 2288
    - 2520
  B:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pnp-resource-flags-255/kernel-pnp-resource-flags-paths.dot
    blob: 707b33e73e38
    five:
    - 340257
    - 2528
    - 0
    - 0
    - 0536b2fe7f71
    definitions:
      E01:
        line:
          lines:
          - 2277
          - 2277
          byte_range:
          - 37567
          - 37763
          five:
          - 196
          - 1
          - 0
          - 0
          - 0aa1c347c4eb
        payload:
          lines:
          - 2277
          - 2277
          byte_range:
          - 37585
          - 37761
          five:
          - 176
          - 0
          - 0
          - 0
          - 8aa5e292851a
        key: B.defs.E01
        value_sha256_short12: 5ad54f1f1b36
        arrow:
          lines:
          - 2276
          - 2276
          byte_range:
          - 37550
          - 37567
          five:
          - 17
          - 1
          - 0
          - 0
          - ab40fdefa5d1
      E02:
        line:
          lines:
          - 2298
          - 2298
          byte_range:
          - 51249
          - 51485
          five:
          - 236
          - 1
          - 0
          - 0
          - df8607485979
        payload:
          lines:
          - 2298
          - 2298
          byte_range:
          - 51267
          - 51483
          five:
          - 216
          - 0
          - 0
          - 0
          - ec2b7d609111
        key: B.defs.E02
        value_sha256_short12: 96b5c0556418
        arrow:
          lines:
          - 2297
          - 2297
          byte_range:
          - 51232
          - 51249
          five:
          - 17
          - 1
          - 0
          - 0
          - 6bf75d845bb7
      E03:
        line:
          lines:
          - 2319
          - 2319
          byte_range:
          - 71476
          - 71723
          five:
          - 247
          - 1
          - 0
          - 0
          - 8ab9bcbfdd3c
        payload:
          lines:
          - 2319
          - 2319
          byte_range:
          - 71494
          - 71721
          five:
          - 227
          - 0
          - 0
          - 0
          - 52c1ad15742f
        key: B.defs.E03
        value_sha256_short12: 1e56e60bf14e
        arrow:
          lines:
          - 2318
          - 2318
          byte_range:
          - 71459
          - 71476
          five:
          - 17
          - 1
          - 0
          - 0
          - c26d15499ec5
      E04:
        line:
          lines:
          - 2340
          - 2340
          byte_range:
          - 90114
          - 90353
          five:
          - 239
          - 1
          - 0
          - 0
          - '817312102439'
        payload:
          lines:
          - 2340
          - 2340
          byte_range:
          - 90132
          - 90351
          five:
          - 219
          - 0
          - 0
          - 0
          - e736fbe2053d
        key: B.defs.E04
        value_sha256_short12: f0961d7d87e5
        arrow:
          lines:
          - 2339
          - 2339
          byte_range:
          - 90096
          - 90114
          five:
          - 18
          - 1
          - 0
          - 0
          - 61a3d67e40d1
      E05:
        line:
          lines:
          - 2361
          - 2361
          byte_range:
          - 105476
          - 105710
          five:
          - 234
          - 1
          - 0
          - 0
          - 046b81b920f6
        payload:
          lines:
          - 2361
          - 2361
          byte_range:
          - 105494
          - 105708
          five:
          - 214
          - 0
          - 0
          - 0
          - 71331fd136e3
        key: B.defs.E05
        value_sha256_short12: e77c569f4992
        arrow:
          lines:
          - 2360
          - 2360
          byte_range:
          - 105457
          - 105476
          five:
          - 19
          - 1
          - 0
          - 0
          - 5aa110061a37
      E06:
        line:
          lines:
          - 2382
          - 2382
          byte_range:
          - 134139
          - 134474
          five:
          - 335
          - 1
          - 0
          - 0
          - 76c0a6bffb24
        payload:
          lines:
          - 2382
          - 2382
          byte_range:
          - 134157
          - 134472
          five:
          - 315
          - 0
          - 0
          - 0
          - 87b374696059
        key: B.defs.E06
        value_sha256_short12: 81a47512b218
        arrow:
          lines:
          - 2381
          - 2381
          byte_range:
          - 134121
          - 134139
          five:
          - 18
          - 1
          - 0
          - 0
          - f7ac0c01da36
      E07:
        line:
          lines:
          - 2403
          - 2403
          byte_range:
          - 160013
          - 160384
          five:
          - 371
          - 1
          - 0
          - 0
          - 75770cc0a52e
        payload:
          lines:
          - 2403
          - 2403
          byte_range:
          - 160031
          - 160382
          five:
          - 351
          - 0
          - 0
          - 0
          - 5451164be950
        key: B.defs.E07
        value_sha256_short12: 9953b1e66ea6
        arrow:
          lines:
          - 2402
          - 2402
          byte_range:
          - 159995
          - 160013
          five:
          - 18
          - 1
          - 0
          - 0
          - ce2295b4610e
      E08:
        line:
          lines:
          - 2424
          - 2424
          byte_range:
          - 189365
          - 189747
          five:
          - 382
          - 1
          - 0
          - 0
          - 8146601abc8b
        payload:
          lines:
          - 2424
          - 2424
          byte_range:
          - 189383
          - 189745
          five:
          - 362
          - 0
          - 0
          - 0
          - ae503676ae08
        key: B.defs.E08
        value_sha256_short12: 96e5674af587
        arrow:
          lines:
          - 2423
          - 2423
          byte_range:
          - 189344
          - 189365
          five:
          - 21
          - 1
          - 0
          - 0
          - 64c0a01c2f30
      E09:
        line:
          lines:
          - 2445
          - 2445
          byte_range:
          - 217780
          - 218051
          five:
          - 271
          - 1
          - 0
          - 0
          - 120ed5d4aca2
        payload:
          lines:
          - 2445
          - 2445
          byte_range:
          - 217798
          - 218049
          five:
          - 251
          - 0
          - 0
          - 0
          - b731ec9a223b
        key: B.defs.E09
        value_sha256_short12: b2bb3932f8a5
        arrow:
          lines:
          - 2444
          - 2444
          byte_range:
          - 217763
          - 217780
          five:
          - 17
          - 1
          - 0
          - 0
          - 4f8e71ba3a4f
      E10:
        line:
          lines:
          - 2466
          - 2466
          byte_range:
          - 241714
          - 241964
          five:
          - 250
          - 1
          - 0
          - 0
          - 824e717c623a
        payload:
          lines:
          - 2466
          - 2466
          byte_range:
          - 241732
          - 241962
          five:
          - 230
          - 0
          - 0
          - 0
          - 4f701aa5fd87
        key: B.defs.E10
        value_sha256_short12: a4fee2364df1
        arrow:
          lines:
          - 2465
          - 2465
          byte_range:
          - 241691
          - 241714
          five:
          - 23
          - 1
          - 0
          - 0
          - 9ed7a03ea952
      E11:
        line:
          lines:
          - 2487
          - 2487
          byte_range:
          - 281386
          - 281681
          five:
          - 295
          - 1
          - 0
          - 0
          - ab6e1f7e2144
        payload:
          lines:
          - 2487
          - 2487
          byte_range:
          - 281404
          - 281679
          five:
          - 275
          - 0
          - 0
          - 0
          - 9fc9b96e6f47
        key: B.defs.E11
        value_sha256_short12: 0d64ffcdbee2
        arrow:
          lines:
          - 2486
          - 2486
          byte_range:
          - 281366
          - 281386
          five:
          - 20
          - 1
          - 0
          - 0
          - 017ba5603e0c
      E12:
        line:
          lines:
          - 2508
          - 2508
          byte_range:
          - 299796
          - 300066
          five:
          - 270
          - 1
          - 0
          - 0
          - 42cb5092e8ab
        payload:
          lines:
          - 2508
          - 2508
          byte_range:
          - 299814
          - 300064
          five:
          - 250
          - 0
          - 0
          - 0
          - e1b20ca776e1
        key: B.defs.E12
        value_sha256_short12: 491f4544e391
        arrow:
          lines:
          - 2507
          - 2507
          byte_range:
          - 299780
          - 299796
          five:
          - 16
          - 1
          - 0
          - 0
          - 1e3628e7b7eb
    inputs:
      C01:
        line:
          lines:
          - 2258
          - 2258
          byte_range:
          - 34333
          - 34511
          five:
          - 178
          - 1
          - 0
          - 0
          - becfe3136d92
        payload:
          lines:
          - 2258
          - 2258
          byte_range:
          - 34352
          - 34508
          five:
          - 156
          - 0
          - 0
          - 0
          - e121636b7308
        key: B.inputs.C01
        value_sha256_short12: d6ff8c7a4f07
      C02:
        line:
          lines:
          - 2259
          - 2259
          byte_range:
          - 34511
          - 34695
          five:
          - 184
          - 1
          - 0
          - 0
          - e6476efd63db
        payload:
          lines:
          - 2259
          - 2259
          byte_range:
          - 34530
          - 34692
          five:
          - 162
          - 0
          - 0
          - 0
          - b3f2d3ef8d6b
        key: B.inputs.C02
        value_sha256_short12: 35d57329c1c4
      C03:
        line:
          lines:
          - 2260
          - 2260
          byte_range:
          - 34695
          - 34873
          five:
          - 178
          - 1
          - 0
          - 0
          - b07347fd4887
        payload:
          lines:
          - 2260
          - 2260
          byte_range:
          - 34714
          - 34870
          five:
          - 156
          - 0
          - 0
          - 0
          - e078b88adbbd
        key: B.inputs.C03
        value_sha256_short12: 878e41a9925f
      C04:
        line:
          lines:
          - 2261
          - 2261
          byte_range:
          - 34873
          - 35056
          five:
          - 183
          - 1
          - 0
          - 0
          - c75368a4831f
        payload:
          lines:
          - 2261
          - 2261
          byte_range:
          - 34892
          - 35053
          five:
          - 161
          - 0
          - 0
          - 0
          - d63e342482fc
        key: B.inputs.C04
        value_sha256_short12: 80cd926903f4
      C05:
        line:
          lines:
          - 2262
          - 2262
          byte_range:
          - 35056
          - 35234
          five:
          - 178
          - 1
          - 0
          - 0
          - 4cd965e3209b
        payload:
          lines:
          - 2262
          - 2262
          byte_range:
          - 35075
          - 35231
          five:
          - 156
          - 0
          - 0
          - 0
          - b74f406eee01
        key: B.inputs.C05
        value_sha256_short12: 7d00e1e152f8
      C06:
        line:
          lines:
          - 2263
          - 2263
          byte_range:
          - 35234
          - 35417
          five:
          - 183
          - 1
          - 0
          - 0
          - 934b30a7bfe0
        payload:
          lines:
          - 2263
          - 2263
          byte_range:
          - 35253
          - 35414
          five:
          - 161
          - 0
          - 0
          - 0
          - 09d637de3fa0
        key: B.inputs.C06
        value_sha256_short12: 484f4d276134
      C07:
        line:
          lines:
          - 2264
          - 2264
          byte_range:
          - 35417
          - 35599
          five:
          - 182
          - 1
          - 0
          - 0
          - cb262137a6a9
        payload:
          lines:
          - 2264
          - 2264
          byte_range:
          - 35436
          - 35596
          five:
          - 160
          - 0
          - 0
          - 0
          - 6e1c63c655e0
        key: B.inputs.C07
        value_sha256_short12: a67d2c7bd7db
      C08:
        line:
          lines:
          - 2265
          - 2265
          byte_range:
          - 35599
          - 35783
          five:
          - 184
          - 1
          - 0
          - 0
          - 9a45ad4185c4
        payload:
          lines:
          - 2265
          - 2265
          byte_range:
          - 35618
          - 35780
          five:
          - 162
          - 0
          - 0
          - 0
          - d51fefd4fe6c
        key: B.inputs.C08
        value_sha256_short12: 8ccc4bdc9ef0
      C09:
        line:
          lines:
          - 2266
          - 2266
          byte_range:
          - 35783
          - 35961
          five:
          - 178
          - 1
          - 0
          - 0
          - 0681a7b5cf82
        payload:
          lines:
          - 2266
          - 2266
          byte_range:
          - 35802
          - 35958
          five:
          - 156
          - 0
          - 0
          - 0
          - 02628e25d986
        key: B.inputs.C09
        value_sha256_short12: f776413a5240
      C10:
        line:
          lines:
          - 2267
          - 2267
          byte_range:
          - 35961
          - 36138
          five:
          - 177
          - 1
          - 0
          - 0
          - 155d045c83d8
        payload:
          lines:
          - 2267
          - 2267
          byte_range:
          - 35980
          - 36135
          five:
          - 155
          - 0
          - 0
          - 0
          - 87ffdfdf27b6
        key: B.inputs.C10
        value_sha256_short12: 341edbfc10bc
      C11:
        line:
          lines:
          - 2268
          - 2268
          byte_range:
          - 36138
          - 36315
          five:
          - 177
          - 1
          - 0
          - 0
          - bb0f8fda70e5
        payload:
          lines:
          - 2268
          - 2268
          byte_range:
          - 36157
          - 36312
          five:
          - 155
          - 0
          - 0
          - 0
          - 07c3f80b89a2
        key: B.inputs.C11
        value_sha256_short12: 405c2e3f7905
      C12:
        line:
          lines:
          - 2269
          - 2269
          byte_range:
          - 36315
          - 36489
          five:
          - 174
          - 1
          - 0
          - 0
          - 6324d08c7026
        payload:
          lines:
          - 2269
          - 2269
          byte_range:
          - 36334
          - 36486
          five:
          - 152
          - 0
          - 0
          - 0
          - b1290741c42d
        key: B.inputs.C12
        value_sha256_short12: 45dc030532de
      C13:
        line:
          lines:
          - 2270
          - 2270
          byte_range:
          - 36489
          - 36664
          five:
          - 175
          - 1
          - 0
          - 0
          - 8daa764ca85f
        payload:
          lines:
          - 2270
          - 2270
          byte_range:
          - 36508
          - 36661
          five:
          - 153
          - 0
          - 0
          - 0
          - a6a6fe69d7a8
        key: B.inputs.C13
        value_sha256_short12: e80e7d7d7482
      C14:
        line:
          lines:
          - 2271
          - 2271
          byte_range:
          - 36664
          - 36842
          five:
          - 178
          - 1
          - 0
          - 0
          - 3fd3c2955f86
        payload:
          lines:
          - 2271
          - 2271
          byte_range:
          - 36683
          - 36839
          five:
          - 156
          - 0
          - 0
          - 0
          - 9cd47fbd4619
        key: B.inputs.C14
        value_sha256_short12: 0e543cb3a10d
      C15:
        line:
          lines:
          - 2272
          - 2272
          byte_range:
          - 36842
          - 37019
          five:
          - 177
          - 1
          - 0
          - 0
          - 9175a7d1dd2e
        payload:
          lines:
          - 2272
          - 2272
          byte_range:
          - 36861
          - 37016
          five:
          - 155
          - 0
          - 0
          - 0
          - 35d7974f54d3
        key: B.inputs.C15
        value_sha256_short12: dfb17823f84a
      C16:
        line:
          lines:
          - 2273
          - 2273
          byte_range:
          - 37019
          - 37194
          five:
          - 175
          - 1
          - 0
          - 0
          - e9b75ade3d74
        payload:
          lines:
          - 2273
          - 2273
          byte_range:
          - 37038
          - 37191
          five:
          - 153
          - 0
          - 0
          - 0
          - fa42263ac637
        key: B.inputs.C16
        value_sha256_short12: 56f9fd02ddb5
      C17:
        line:
          lines:
          - 2274
          - 2274
          byte_range:
          - 37194
          - 37372
          five:
          - 178
          - 1
          - 0
          - 0
          - a6c4f58bbcc4
        payload:
          lines:
          - 2274
          - 2274
          byte_range:
          - 37213
          - 37369
          five:
          - 156
          - 0
          - 0
          - 0
          - fd9eb3ec470b
        key: B.inputs.C17
        value_sha256_short12: dc85f6012ec5
      C18:
        line:
          lines:
          - 2275
          - 2275
          byte_range:
          - 37372
          - 37550
          five:
          - 178
          - 1
          - 0
          - 0
          - 8ee91849e348
        payload:
          lines:
          - 2275
          - 2275
          byte_range:
          - 37391
          - 37547
          five:
          - 156
          - 0
          - 0
          - 0
          - ebb7d6ef69b4
        key: B.inputs.C18
        value_sha256_short12: 527a52269e60
    consumed_cell_line_range:
    - 2278
    - 2526
comparison_totals:
- 432
- 286
- 146
- 286
self_check:
  verified_claims: 53
  quotes_reconfirmed: 53
  downgraded_to_inferred: 0
ordinary_locations: 10
exact_slot_usage_counts:
  A:
    static_type: 90
    ordinary_type_context: 18
    ordinary_comment_context: 18
    applied_mask: 302
    alternate_label: 222
    selected_label: 29
    type_dependency: 34
    selected_type_dependency: 21
    ordinary_selected_layout: 12
    ordinary_other_layout: 60
    not_reached: 758
    alternate_layout: 275
    static_combination: 18
    static_enum_under_field_mask: 51
    ordinary_origin_comparison: 1
  B:
    static_type: 90
    ordinary_type_context: 18
    ordinary_comment_context: 18
    applied_mask: 302
    alternate_label: 222
    selected_label: 29
    type_dependency: 34
    selected_type_dependency: 21
    ordinary_selected_layout: 12
    ordinary_other_layout: 60
    not_reached: 758
    alternate_layout: 275
    static_combination: 18
    static_enum_under_field_mask: 51
    ordinary_origin_comparison: 1
---

# 引文、逐格复算与文档补证

逐字窗都取得所列快照的原行。前 53 窗供正式定义体引用。10 个普通窗口供分别核对声明语境、四种布局和注释。每个比较以两份实际冻结物的方向、有序依赖、受访类型与单位、首因、输出与结果事件为准。A 是 YAML 的原字节载荷。B 从 DOT 箭头的 JSON 外层字符串还原属性对象。半开范围的短摘要对起止字节直接计算，原行的五数含行尾。

### Q01 resource.flags

struct resource 的 flags 字段采用 unsigned long。

mykernel/include/linux/kernel/ioport.h L27–27 · a039d9803ade · 半开 [613, 637] · 含尾 24/1/0/4/b345ace5280b

[VERIFIED mykernel/include/linux/kernel/ioport.h::resource]
~~~c
			unsigned long	flags;
~~~

### Q02 IORESOURCE_BITS

固定表达式 0x000000ff 在给定整数类型中取 int 0xff。

mykernel/include/linux/kernel/ioport.h L38–38 · a039d9803ade · 半开 [877, 942] · 含尾 65/1/0/8/4046ea2852e7

[VERIFIED mykernel/include/linux/kernel/ioport.h::IORESOURCE_BITS]
~~~c
	#define IORESOURCE_BITS						0x000000ff	/* Bus-specific bits */
~~~

### Q03 IORESOURCE_TYPE_BITS

固定表达式 0x00001f00 在给定整数类型中取 int 0x1f00。

mykernel/include/linux/kernel/ioport.h L40–40 · a039d9803ade · 半开 [943, 1007] · 含尾 64/1/0/6/ce35fc361827

[VERIFIED mykernel/include/linux/kernel/ioport.h::IORESOURCE_TYPE_BITS]
~~~c
	#define IORESOURCE_TYPE_BITS				0x00001f00	/* Resource type */
~~~

### Q04 IORESOURCE_IO

固定表达式 0x00000100 在给定整数类型中取 int 0x100。

mykernel/include/linux/kernel/ioport.h L41–41 · a039d9803ade · 半开 [1007, 1070] · 含尾 63/1/0/8/e0ac6250c9d0

[VERIFIED mykernel/include/linux/kernel/ioport.h::IORESOURCE_IO]
~~~c
	#define IORESOURCE_IO						0x00000100	/* PCI/ISA I/O ports */
~~~

### Q05 IORESOURCE_MEM

固定表达式 0x00000200 在给定整数类型中取 int 0x200。

mykernel/include/linux/kernel/ioport.h L42–42 · a039d9803ade · 半开 [1070, 1110] · 含尾 40/1/0/7/9a8d964546f3

[VERIFIED mykernel/include/linux/kernel/ioport.h::IORESOURCE_MEM]
~~~c
	#define IORESOURCE_MEM						0x00000200
~~~

### Q06 IORESOURCE_REG

固定表达式 0x00000300 在给定整数类型中取 int 0x300。

mykernel/include/linux/kernel/ioport.h L43–43 · a039d9803ade · 半开 [1110, 1173] · 含尾 63/1/0/8/3a09b3665954

[VERIFIED mykernel/include/linux/kernel/ioport.h::IORESOURCE_REG]
~~~c
	#define IORESOURCE_REG						0x00000300	/* Register offsets */
~~~

### Q07 IORESOURCE_IRQ

固定表达式 0x00000400 在给定整数类型中取 int 0x400。

mykernel/include/linux/kernel/ioport.h L44–44 · a039d9803ade · 半开 [1173, 1213] · 含尾 40/1/0/7/7581fd36522c

[VERIFIED mykernel/include/linux/kernel/ioport.h::IORESOURCE_IRQ]
~~~c
	#define IORESOURCE_IRQ						0x00000400
~~~

### Q08 IORESOURCE_DMA

固定表达式 0x00000800 在给定整数类型中取 int 0x800。

mykernel/include/linux/kernel/ioport.h L45–45 · a039d9803ade · 半开 [1213, 1253] · 含尾 40/1/0/7/29f8ca13ca70

[VERIFIED mykernel/include/linux/kernel/ioport.h::IORESOURCE_DMA]
~~~c
	#define IORESOURCE_DMA						0x00000800
~~~

### Q09 IORESOURCE_BUS

固定表达式 0x00001000 在给定整数类型中取 int 0x1000。

mykernel/include/linux/kernel/ioport.h L46–46 · a039d9803ade · 半开 [1253, 1293] · 含尾 40/1/0/7/aa0f21868f92

[VERIFIED mykernel/include/linux/kernel/ioport.h::IORESOURCE_BUS]
~~~c
	#define IORESOURCE_BUS						0x00001000
~~~

### Q10 IORESOURCE_PREFETCH

固定表达式 0x00002000 在给定整数类型中取 int 0x2000。

mykernel/include/linux/kernel/ioport.h L48–48 · a039d9803ade · 半开 [1294, 1360] · 含尾 66/1/0/7/fc7b12c3a353

[VERIFIED mykernel/include/linux/kernel/ioport.h::IORESOURCE_PREFETCH]
~~~c
	#define IORESOURCE_PREFETCH					0x00002000	/* No side effects */
~~~

### Q11 IORESOURCE_READONLY

固定表达式 0x00004000 在给定整数类型中取 int 0x4000。

mykernel/include/linux/kernel/ioport.h L49–49 · a039d9803ade · 半开 [1360, 1404] · 含尾 44/1/0/6/021b0a092745

[VERIFIED mykernel/include/linux/kernel/ioport.h::IORESOURCE_READONLY]
~~~c
	#define IORESOURCE_READONLY					0x00004000
~~~

### Q12 IORESOURCE_CACHEABLE

固定表达式 0x00008000 在给定整数类型中取 int 0x8000。

mykernel/include/linux/kernel/ioport.h L50–50 · a039d9803ade · 半开 [1404, 1448] · 含尾 44/1/0/5/0e295d82f1a3

[VERIFIED mykernel/include/linux/kernel/ioport.h::IORESOURCE_CACHEABLE]
~~~c
	#define IORESOURCE_CACHEABLE				0x00008000
~~~

### Q13 IORESOURCE_EXT_TYPE_BITS

固定表达式 0x01000000 在给定整数类型中取 int 0x1000000。

mykernel/include/linux/kernel/ioport.h L61–61 · a039d9803ade · 半开 [1877, 1954] · 含尾 77/1/0/5/399c588853cf

[VERIFIED mykernel/include/linux/kernel/ioport.h::IORESOURCE_EXT_TYPE_BITS]
~~~c
	#define IORESOURCE_EXT_TYPE_BITS			0x01000000	/* Resource extended types */
~~~

### Q14 IORESOURCE_SYSRAM

固定表达式 0x01000000 在给定整数类型中取 int 0x1000000。

mykernel/include/linux/kernel/ioport.h L62–62 · a039d9803ade · 半开 [1954, 2024] · 含尾 70/1/0/7/3c35669ff4f8

[VERIFIED mykernel/include/linux/kernel/ioport.h::IORESOURCE_SYSRAM]
~~~c
	#define IORESOURCE_SYSRAM					0x01000000	/* System RAM (modifier) */
~~~

### Q15 IORESOURCE_SYSRAM_DRIVER_MANAGED

固定表达式 0x02000000 在给定整数类型中取 int 0x2000000。

mykernel/include/linux/kernel/ioport.h L65–65 · a039d9803ade · 半开 [2065, 2154] · 含尾 89/1/0/3/8fec59ef81c6

[VERIFIED mykernel/include/linux/kernel/ioport.h::IORESOURCE_SYSRAM_DRIVER_MANAGED]
~~~c
	#define IORESOURCE_SYSRAM_DRIVER_MANAGED	0x02000000	/* Always detected via a driver. */
~~~

### Q16 IORESOURCE_SYSRAM_MERGEABLE

固定表达式 0x04000000 在给定整数类型中取 int 0x4000000。

mykernel/include/linux/kernel/ioport.h L66–66 · a039d9803ade · 半开 [2154, 2234] · 含尾 80/1/0/5/d9d9f1b7f1aa

[VERIFIED mykernel/include/linux/kernel/ioport.h::IORESOURCE_SYSRAM_MERGEABLE]
~~~c
	#define IORESOURCE_SYSRAM_MERGEABLE			0x04000000	/* Resource can be merged. */
~~~

### Q17 IORESOURCE_DISABLED

固定表达式 0x10000000 在给定整数类型中取 int 0x10000000。

mykernel/include/linux/kernel/ioport.h L70–70 · a039d9803ade · 半开 [2321, 2365] · 含尾 44/1/0/6/3a8bf3b049c2

[VERIFIED mykernel/include/linux/kernel/ioport.h::IORESOURCE_DISABLED]
~~~c
	#define IORESOURCE_DISABLED					0x10000000
~~~

### Q18 IORESOURCE_UNSET

固定表达式 0x20000000 在给定整数类型中取 int 0x20000000。

mykernel/include/linux/kernel/ioport.h L71–71 · a039d9803ade · 半开 [2365, 2436] · 含尾 71/1/0/7/3b767d8b1ad0

[VERIFIED mykernel/include/linux/kernel/ioport.h::IORESOURCE_UNSET]
~~~c
	#define IORESOURCE_UNSET					0x20000000	/* No address assigned yet */
~~~

### Q19 IORESOURCE_BUSY

固定表达式 0x80000000 在给定整数类型中取 unsigned int 0x80000000。

mykernel/include/linux/kernel/ioport.h L73–73 · a039d9803ade · 半开 [2477, 2561] · 含尾 84/1/0/8/ff39be9fc9ae

[VERIFIED mykernel/include/linux/kernel/ioport.h::IORESOURCE_BUSY]
~~~c
	#define IORESOURCE_BUSY						0x80000000	/* Driver has marked this resource busy */
~~~

### Q20 IORESOURCE_SYSTEM_RAM

组合定义取 MEM 和 SYSRAM 位；给定类型的值为 0x01000200。

mykernel/include/linux/kernel/ioport.h L76–76 · a039d9803ade · 半开 [2597, 2664] · 含尾 67/1/0/3/8c17c4f9ff22

[VERIFIED mykernel/include/linux/kernel/ioport.h::IORESOURCE_SYSTEM_RAM]
~~~c
	#define IORESOURCE_SYSTEM_RAM		(IORESOURCE_MEM|IORESOURCE_SYSRAM)
~~~

### Q21 IORESOURCE_IRQ_HIGHEDGE

固定表达式 (1<<0) 在给定整数类型中取 int 0x1。

mykernel/include/linux/kernel/ioport.h L79–79 · a039d9803ade · 半开 [2712, 2753] · 含尾 41/1/0/3/651f784c701c

[VERIFIED mykernel/include/linux/kernel/ioport.h::IORESOURCE_IRQ_HIGHEDGE]
~~~c
	#define IORESOURCE_IRQ_HIGHEDGE		(1<<0)
~~~

### Q22 IORESOURCE_IRQ_LOWEDGE

固定表达式 (1<<1) 在给定整数类型中取 int 0x2。

mykernel/include/linux/kernel/ioport.h L80–80 · a039d9803ade · 半开 [2753, 2793] · 含尾 40/1/0/3/58501eb7322c

[VERIFIED mykernel/include/linux/kernel/ioport.h::IORESOURCE_IRQ_LOWEDGE]
~~~c
	#define IORESOURCE_IRQ_LOWEDGE		(1<<1)
~~~

### Q23 IORESOURCE_IRQ_HIGHLEVEL

固定表达式 (1<<2) 在给定整数类型中取 int 0x4。

mykernel/include/linux/kernel/ioport.h L81–81 · a039d9803ade · 半开 [2793, 2834] · 含尾 41/1/0/2/da7d7e5a42a2

[VERIFIED mykernel/include/linux/kernel/ioport.h::IORESOURCE_IRQ_HIGHLEVEL]
~~~c
	#define IORESOURCE_IRQ_HIGHLEVEL	(1<<2)
~~~

### Q24 IORESOURCE_IRQ_LOWLEVEL

固定表达式 (1<<3) 在给定整数类型中取 int 0x8。

mykernel/include/linux/kernel/ioport.h L82–82 · a039d9803ade · 半开 [2834, 2875] · 含尾 41/1/0/3/7895260d0f35

[VERIFIED mykernel/include/linux/kernel/ioport.h::IORESOURCE_IRQ_LOWLEVEL]
~~~c
	#define IORESOURCE_IRQ_LOWLEVEL		(1<<3)
~~~

### Q25 IORESOURCE_IRQ_SHAREABLE

固定表达式 (1<<4) 在给定整数类型中取 int 0x10。

mykernel/include/linux/kernel/ioport.h L83–83 · a039d9803ade · 半开 [2875, 2916] · 含尾 41/1/0/2/570cc362b6c2

[VERIFIED mykernel/include/linux/kernel/ioport.h::IORESOURCE_IRQ_SHAREABLE]
~~~c
	#define IORESOURCE_IRQ_SHAREABLE	(1<<4)
~~~

### Q26 IORESOURCE_IRQ_OPTIONAL

固定表达式 (1<<5) 在给定整数类型中取 int 0x20。

mykernel/include/linux/kernel/ioport.h L84–84 · a039d9803ade · 半开 [2916, 2957] · 含尾 41/1/0/3/6c010ddd7f2a

[VERIFIED mykernel/include/linux/kernel/ioport.h::IORESOURCE_IRQ_OPTIONAL]
~~~c
	#define IORESOURCE_IRQ_OPTIONAL		(1<<5)
~~~

### Q27 IORESOURCE_IRQ_WAKECAPABLE

固定表达式 (1<<6) 在给定整数类型中取 int 0x40。

mykernel/include/linux/kernel/ioport.h L85–85 · a039d9803ade · 半开 [2957, 3000] · 含尾 43/1/0/2/3bb401cb6154

[VERIFIED mykernel/include/linux/kernel/ioport.h::IORESOURCE_IRQ_WAKECAPABLE]
~~~c
	#define IORESOURCE_IRQ_WAKECAPABLE	(1<<6)
~~~

### Q28 IORESOURCE_DMA_TYPE_MASK

固定表达式 (3<<0) 在给定整数类型中取 int 0x3。

mykernel/include/linux/kernel/ioport.h L88–88 · a039d9803ade · 半开 [3048, 3089] · 含尾 41/1/0/2/0d870a1e5cf6

[VERIFIED mykernel/include/linux/kernel/ioport.h::IORESOURCE_DMA_TYPE_MASK]
~~~c
	#define IORESOURCE_DMA_TYPE_MASK	(3<<0)
~~~

### Q29 IORESOURCE_DMA_8BIT

固定表达式 (0<<0) 在给定整数类型中取 int 0x0。

mykernel/include/linux/kernel/ioport.h L89–89 · a039d9803ade · 半开 [3089, 3127] · 含尾 38/1/0/4/563c8ef3d8fe

[VERIFIED mykernel/include/linux/kernel/ioport.h::IORESOURCE_DMA_8BIT]
~~~c
	#define IORESOURCE_DMA_8BIT			(0<<0)
~~~

### Q30 IORESOURCE_DMA_8AND16BIT

固定表达式 (1<<0) 在给定整数类型中取 int 0x1。

mykernel/include/linux/kernel/ioport.h L90–90 · a039d9803ade · 半开 [3127, 3168] · 含尾 41/1/0/2/7bee85f21e4c

[VERIFIED mykernel/include/linux/kernel/ioport.h::IORESOURCE_DMA_8AND16BIT]
~~~c
	#define IORESOURCE_DMA_8AND16BIT	(1<<0)
~~~

### Q31 IORESOURCE_DMA_16BIT

固定表达式 (2<<0) 在给定整数类型中取 int 0x2。

mykernel/include/linux/kernel/ioport.h L91–91 · a039d9803ade · 半开 [3168, 3206] · 含尾 38/1/0/3/34ea3c6e04d2

[VERIFIED mykernel/include/linux/kernel/ioport.h::IORESOURCE_DMA_16BIT]
~~~c
	#define IORESOURCE_DMA_16BIT		(2<<0)
~~~

### Q32 IORESOURCE_DMA_MASTER

固定表达式 (1<<2) 在给定整数类型中取 int 0x4。

mykernel/include/linux/kernel/ioport.h L93–93 · a039d9803ade · 半开 [3207, 3246] · 含尾 39/1/0/3/41e0ef560a11

[VERIFIED mykernel/include/linux/kernel/ioport.h::IORESOURCE_DMA_MASTER]
~~~c
	#define IORESOURCE_DMA_MASTER		(1<<2)
~~~

### Q33 IORESOURCE_DMA_BYTE

固定表达式 (1<<3) 在给定整数类型中取 int 0x8。

mykernel/include/linux/kernel/ioport.h L94–94 · a039d9803ade · 半开 [3246, 3284] · 含尾 38/1/0/4/9d25089093d3

[VERIFIED mykernel/include/linux/kernel/ioport.h::IORESOURCE_DMA_BYTE]
~~~c
	#define IORESOURCE_DMA_BYTE			(1<<3)
~~~

### Q34 IORESOURCE_DMA_WORD

固定表达式 (1<<4) 在给定整数类型中取 int 0x10。

mykernel/include/linux/kernel/ioport.h L95–95 · a039d9803ade · 半开 [3284, 3322] · 含尾 38/1/0/4/a87f9338f1db

[VERIFIED mykernel/include/linux/kernel/ioport.h::IORESOURCE_DMA_WORD]
~~~c
	#define IORESOURCE_DMA_WORD			(1<<4)
~~~

### Q35 IORESOURCE_DMA_SPEED_MASK

固定表达式 (3<<6) 在给定整数类型中取 int 0xc0。

mykernel/include/linux/kernel/ioport.h L97–97 · a039d9803ade · 半开 [3323, 3365] · 含尾 42/1/0/2/97eb5fd9d76a

[VERIFIED mykernel/include/linux/kernel/ioport.h::IORESOURCE_DMA_SPEED_MASK]
~~~c
	#define IORESOURCE_DMA_SPEED_MASK	(3<<6)
~~~

### Q36 IORESOURCE_DMA_COMPATIBLE

固定表达式 (0<<6) 在给定整数类型中取 int 0x0。

mykernel/include/linux/kernel/ioport.h L98–98 · a039d9803ade · 半开 [3365, 3407] · 含尾 42/1/0/2/7ef37126d9cf

[VERIFIED mykernel/include/linux/kernel/ioport.h::IORESOURCE_DMA_COMPATIBLE]
~~~c
	#define IORESOURCE_DMA_COMPATIBLE	(0<<6)
~~~

### Q37 IORESOURCE_DMA_TYPEA

固定表达式 (1<<6) 在给定整数类型中取 int 0x40。

mykernel/include/linux/kernel/ioport.h L99–99 · a039d9803ade · 半开 [3407, 3445] · 含尾 38/1/0/3/70f8d197c2e5

[VERIFIED mykernel/include/linux/kernel/ioport.h::IORESOURCE_DMA_TYPEA]
~~~c
	#define IORESOURCE_DMA_TYPEA		(1<<6)
~~~

### Q38 IORESOURCE_DMA_TYPEB

固定表达式 (2<<6) 在给定整数类型中取 int 0x80。

mykernel/include/linux/kernel/ioport.h L100–100 · a039d9803ade · 半开 [3445, 3483] · 含尾 38/1/0/3/e4f756e3ec75

[VERIFIED mykernel/include/linux/kernel/ioport.h::IORESOURCE_DMA_TYPEB]
~~~c
	#define IORESOURCE_DMA_TYPEB		(2<<6)
~~~

### Q39 IORESOURCE_DMA_TYPEF

固定表达式 (3<<6) 在给定整数类型中取 int 0xc0。

mykernel/include/linux/kernel/ioport.h L101–101 · a039d9803ade · 半开 [3483, 3521] · 含尾 38/1/0/3/26cfecc1dedd

[VERIFIED mykernel/include/linux/kernel/ioport.h::IORESOURCE_DMA_TYPEF]
~~~c
	#define IORESOURCE_DMA_TYPEF		(3<<6)
~~~

### Q40 IORESOURCE_MEM_WRITEABLE

固定表达式 (1<<0) 在给定整数类型中取 int 0x1。

mykernel/include/linux/kernel/ioport.h L104–104 · a039d9803ade · 半开 [3576, 3648] · 含尾 72/1/0/3/7de38f2b2e9f

[VERIFIED mykernel/include/linux/kernel/ioport.h::IORESOURCE_MEM_WRITEABLE]
~~~c
	#define IORESOURCE_MEM_WRITEABLE	(1<<0)	/* dup: IORESOURCE_READONLY */
~~~

### Q41 IORESOURCE_MEM_CACHEABLE

固定表达式 (1<<1) 在给定整数类型中取 int 0x2。

mykernel/include/linux/kernel/ioport.h L105–105 · a039d9803ade · 半开 [3648, 3721] · 含尾 73/1/0/3/828925aff989

[VERIFIED mykernel/include/linux/kernel/ioport.h::IORESOURCE_MEM_CACHEABLE]
~~~c
	#define IORESOURCE_MEM_CACHEABLE	(1<<1)	/* dup: IORESOURCE_CACHEABLE */
~~~

### Q42 IORESOURCE_MEM_RANGELENGTH

固定表达式 (1<<2) 在给定整数类型中取 int 0x4。

mykernel/include/linux/kernel/ioport.h L106–106 · a039d9803ade · 半开 [3721, 3798] · 含尾 77/1/0/3/96826e7f284b

[VERIFIED mykernel/include/linux/kernel/ioport.h::IORESOURCE_MEM_RANGELENGTH]
~~~c
	#define IORESOURCE_MEM_RANGELENGTH	(1<<2)	/* dup: IORESOURCE_RANGELENGTH */
~~~

### Q43 IORESOURCE_MEM_TYPE_MASK

固定表达式 (3<<3) 在给定整数类型中取 int 0x18。

mykernel/include/linux/kernel/ioport.h L107–107 · a039d9803ade · 半开 [3798, 3839] · 含尾 41/1/0/2/b608b019eb03

[VERIFIED mykernel/include/linux/kernel/ioport.h::IORESOURCE_MEM_TYPE_MASK]
~~~c
	#define IORESOURCE_MEM_TYPE_MASK	(3<<3)
~~~

### Q44 IORESOURCE_MEM_8BIT

固定表达式 (0<<3) 在给定整数类型中取 int 0x0。

mykernel/include/linux/kernel/ioport.h L108–108 · a039d9803ade · 半开 [3839, 3877] · 含尾 38/1/0/4/eb7aebdc28b6

[VERIFIED mykernel/include/linux/kernel/ioport.h::IORESOURCE_MEM_8BIT]
~~~c
	#define IORESOURCE_MEM_8BIT			(0<<3)
~~~

### Q45 IORESOURCE_MEM_16BIT

固定表达式 (1<<3) 在给定整数类型中取 int 0x8。

mykernel/include/linux/kernel/ioport.h L109–109 · a039d9803ade · 半开 [3877, 3915] · 含尾 38/1/0/3/0bb1119201fe

[VERIFIED mykernel/include/linux/kernel/ioport.h::IORESOURCE_MEM_16BIT]
~~~c
	#define IORESOURCE_MEM_16BIT		(1<<3)
~~~

### Q46 IORESOURCE_MEM_8AND16BIT

固定表达式 (2<<3) 在给定整数类型中取 int 0x10。

mykernel/include/linux/kernel/ioport.h L110–110 · a039d9803ade · 半开 [3915, 3956] · 含尾 41/1/0/2/00fc971adf6b

[VERIFIED mykernel/include/linux/kernel/ioport.h::IORESOURCE_MEM_8AND16BIT]
~~~c
	#define IORESOURCE_MEM_8AND16BIT	(2<<3)
~~~

### Q47 IORESOURCE_MEM_32BIT

固定表达式 (3<<3) 在给定整数类型中取 int 0x18。

mykernel/include/linux/kernel/ioport.h L111–111 · a039d9803ade · 半开 [3956, 3994] · 含尾 38/1/0/3/f9c294ee80e8

[VERIFIED mykernel/include/linux/kernel/ioport.h::IORESOURCE_MEM_32BIT]
~~~c
	#define IORESOURCE_MEM_32BIT		(3<<3)
~~~

### Q48 IORESOURCE_MEM_SHADOWABLE

固定表达式 (1<<5) 在给定整数类型中取 int 0x20。

mykernel/include/linux/kernel/ioport.h L112–112 · a039d9803ade · 半开 [3994, 4069] · 含尾 75/1/0/3/53ee1720506a

[VERIFIED mykernel/include/linux/kernel/ioport.h::IORESOURCE_MEM_SHADOWABLE]
~~~c
	#define IORESOURCE_MEM_SHADOWABLE	(1<<5)	/* dup: IORESOURCE_SHADOWABLE */
~~~

### Q49 IORESOURCE_MEM_EXPANSIONROM

固定表达式 (1<<6) 在给定整数类型中取 int 0x40。

mykernel/include/linux/kernel/ioport.h L113–113 · a039d9803ade · 半开 [4069, 4113] · 含尾 44/1/0/2/3caa7824f7fa

[VERIFIED mykernel/include/linux/kernel/ioport.h::IORESOURCE_MEM_EXPANSIONROM]
~~~c
	#define IORESOURCE_MEM_EXPANSIONROM	(1<<6)
~~~

### Q50 IORESOURCE_MEM_NONPOSTED

固定表达式 (1<<7) 在给定整数类型中取 int 0x80。

mykernel/include/linux/kernel/ioport.h L114–114 · a039d9803ade · 半开 [4113, 4154] · 含尾 41/1/0/2/75cf079b2eb4

[VERIFIED mykernel/include/linux/kernel/ioport.h::IORESOURCE_MEM_NONPOSTED]
~~~c
	#define IORESOURCE_MEM_NONPOSTED	(1<<7)
~~~

### Q51 IORESOURCE_IO_16BIT_ADDR

固定表达式 (1<<0) 在给定整数类型中取 int 0x1。

mykernel/include/linux/kernel/ioport.h L117–117 · a039d9803ade · 半开 [4202, 4243] · 含尾 41/1/0/2/9bc0a77e662f

[VERIFIED mykernel/include/linux/kernel/ioport.h::IORESOURCE_IO_16BIT_ADDR]
~~~c
	#define IORESOURCE_IO_16BIT_ADDR	(1<<0)
~~~

### Q52 IORESOURCE_IO_FIXED

固定表达式 (1<<1) 在给定整数类型中取 int 0x2。

mykernel/include/linux/kernel/ioport.h L118–118 · a039d9803ade · 半开 [4243, 4281] · 含尾 38/1/0/4/1e67bfce8247

[VERIFIED mykernel/include/linux/kernel/ioport.h::IORESOURCE_IO_FIXED]
~~~c
	#define IORESOURCE_IO_FIXED			(1<<1)
~~~

### Q53 IORESOURCE_IO_SPARSE

固定表达式 (1<<2) 在给定整数类型中取 int 0x4。

mykernel/include/linux/kernel/ioport.h L119–119 · a039d9803ade · 半开 [4281, 4319] · 含尾 38/1/0/3/a37691187e43

[VERIFIED mykernel/include/linux/kernel/ioport.h::IORESOURCE_IO_SPARSE]
~~~c
	#define IORESOURCE_IO_SPARSE		(1<<2)
~~~

### O01 非汇编条件与声明

非汇编条件与结构声明语境。

mykernel/include/linux/kernel/ioport.h L12–18 · a039d9803ade · 半开 [224, 444] · 含尾 220/7/0/13/1ba3f77b7b95

普通定位
~~~c
	#ifndef __ASSEMBLY__
	#	include <linux/kernel/bits.h>
	#	include <linux/compiler/compiler.h>
	#	include <linux/kernel/minmax.h>
	#	include <linux/kernel/types.h>
		struct resource;
		typedef struct resource resource_s;
~~~

### O02 作者对标志和展示的注释

展示约定文字。

mykernel/include/linux/kernel/ioport.h L32–37 · a039d9803ade · 半开 [719, 877] · 含尾 158/6/0/6/0a476154ce45

普通定位
~~~c
	/*
	 * IO resources have these defined flags.
	 *
	 * PCI devices expose these flags to userspace in the "resource" sysfs file,
	 * so don't move them.
	 */
~~~

### O03 PnP IRQ 标题

IRQ 布局标题。

mykernel/include/linux/kernel/ioport.h L78–78 · a039d9803ade · 半开 [2665, 2712] · 含尾 47/1/0/1/8385598b9ce3

普通定位
~~~c
	/* PnP IRQ specific bits (IORESOURCE_BITS) */
~~~

### O04 PnP DMA 标题

DMA 布局标题。

mykernel/include/linux/kernel/ioport.h L87–87 · a039d9803ade · 半开 [3001, 3048] · 含尾 47/1/0/1/b94a58df6efc

普通定位
~~~c
	/* PnP DMA specific bits (IORESOURCE_BITS) */
~~~

### O05 PnP 内存标题

MEM 布局标题。

mykernel/include/linux/kernel/ioport.h L103–103 · a039d9803ade · 半开 [3522, 3576] · 含尾 54/1/0/1/665e61720e21

普通定位
~~~c
	/* PnP memory I/O specific bits (IORESOURCE_BITS) */
~~~

### O06 PnP I/O 标题

I/O 布局标题。

mykernel/include/linux/kernel/ioport.h L116–116 · a039d9803ade · 半开 [4155, 4202] · 含尾 47/1/0/1/4a319c9554eb

普通定位
~~~c
	/* PnP I/O specific bits (IORESOURCE_BITS) */
~~~

### O07 PCI ROM/普通 PCI 使用例

PCI 与 ROM 注释反照。

mykernel/include/linux/kernel/ioport.h L121–127 · a039d9803ade · 半开 [4320, 4736] · 含尾 416/7/0/18/6a2fbf9399d1

普通定位
~~~c
	/* PCI ROM control bits (IORESOURCE_BITS) */
	#define IORESOURCE_ROM_ENABLE		(1<<0)	/* ROM is enabled, same as PCI_ROM_ADDRESS_ENABLE */
	#define IORESOURCE_ROM_SHADOW		(1<<1)	/* Use RAM image, not ROM BAR */

	/* PCI control bits.  Shares IORESOURCE_BITS with above PCI ROM.  */
	#define IORESOURCE_PCI_FIXED		(1<<4)	/* Do not move resource */
	#define IORESOURCE_PCI_EA_BEI		(1<<5)	/* BAR Equivalent Indicator */
~~~

### O08 注释中的类型帮助函数

注释内的类型帮助函数。

mykernel/include/linux/kernel/ioport.h L225–232 · a039d9803ade · 半开 [8606, 8880] · 含尾 274/8/0/10/1e7d1ea06ff2

普通定位
~~~c
	// static inline unsigned long resource_type(const struct resource *res)
	// {
	// 	return res->flags & IORESOURCE_TYPE_BITS;
	// }
	// static inline unsigned long resource_ext_type(const struct resource *res)
	// {
	// 	return res->flags & IORESOURCE_EXT_TYPE_BITS;
	// }
~~~

### O09 注释中的资源显示分支

注释内的资源显示分支。

mykernel/lib/printf/vsprintf.c L1020–1039 · a039d9803ade · 半开 [26638, 27367] · 含尾 729/20/0/33/f815ad1b859e

普通定位
~~~c
// 	if (res->flags & IORESOURCE_IO) {
// 		p = string_nocheck(p, pend, "io  ", str_spec);
// 		specp = &io_spec;
// 	} else if (res->flags & IORESOURCE_MEM) {
// 		p = string_nocheck(p, pend, "mem ", str_spec);
// 		specp = &mem_spec;
// 	} else if (res->flags & IORESOURCE_IRQ) {
// 		p = string_nocheck(p, pend, "irq ", str_spec);
// 		specp = &default_dec_spec;
// 	} else if (res->flags & IORESOURCE_DMA) {
// 		p = string_nocheck(p, pend, "dma ", str_spec);
// 		specp = &default_dec_spec;
// 	} else if (res->flags & IORESOURCE_BUS) {
// 		p = string_nocheck(p, pend, "bus ", str_spec);
// 		specp = &bus_spec;
// 	} else {
// 		p = string_nocheck(p, pend, "??? ", str_spec);
// 		specp = &mem_spec;
// 		decode = 0;
// 	}
~~~

### O10 注释中的 R/r 格式入口

注释内 R/r 入口。

mykernel/lib/printf/vsprintf.c L2315–2317 · a039d9803ade · 半开 [61909, 61992] · 含尾 83/3/0/4/e2976bfbcec9

普通定位
~~~c
// 	case 'R':
// 	case 'r':
// 		return resource_string(buf, end, ptr, spec, fmt);
~~~

## 实际来源消费与跨件核回

源槽的字面常量、选定枚举、备用枚举、静态类型背景和给值访问在格内有不同用途键。下表用格名反查两图原实体。O08 至 O10 只在主件与本证据件作为注释语境读取。

~~~yaml
slot_consumption:
  "Q01": {"A":{"static_type":["C01.E02","C01.E03","C01.E04","C01.E11","C01.E12","C02.E02","C02.E03","C02.E04","C02.E11","C02.E12","C03.E02","C03.E03","C03.E04","C03.E11","C03.E12","C04.E02","C04.E03","C04.E04","C04.E11","C04.E12","C05.E02","C05.E03","C05.E04","C05.E11","C05.E12","C06.E02","C06.E03","C06.E04","C06.E11","C06.E12","C07.E02","C07.E03","C07.E04","C07.E11","C07.E12","C08.E02","C08.E03","C08.E04","C08.E11","C08.E12","C09.E02","C09.E03","C09.E04","C09.E11","C09.E12","C10.E02","C10.E03","C10.E04","C10.E11","C10.E12","C11.E02","C11.E03","C11.E04","C11.E11","C11.E12","C12.E02","C12.E03","C12.E04","C12.E11","C12.E12","C13.E02","C13.E03","C13.E04","C13.E11","C13.E12","C14.E02","C14.E03","C14.E04","C14.E11","C14.E12","C15.E02","C15.E03","C15.E04","C15.E11","C15.E12","C16.E02","C16.E03","C16.E04","C16.E11","C16.E12","C17.E02","C17.E03","C17.E04","C17.E11","C17.E12","C18.E02","C18.E03","C18.E04","C18.E11","C18.E12"]},"B":{"static_type":["C01.E02","C01.E03","C01.E04","C01.E11","C01.E12","C02.E02","C02.E03","C02.E04","C02.E11","C02.E12","C03.E02","C03.E03","C03.E04","C03.E11","C03.E12","C04.E02","C04.E03","C04.E04","C04.E11","C04.E12","C05.E02","C05.E03","C05.E04","C05.E11","C05.E12","C06.E02","C06.E03","C06.E04","C06.E11","C06.E12","C07.E02","C07.E03","C07.E04","C07.E11","C07.E12","C08.E02","C08.E03","C08.E04","C08.E11","C08.E12","C09.E02","C09.E03","C09.E04","C09.E11","C09.E12","C10.E02","C10.E03","C10.E04","C10.E11","C10.E12","C11.E02","C11.E03","C11.E04","C11.E11","C11.E12","C12.E02","C12.E03","C12.E04","C12.E11","C12.E12","C13.E02","C13.E03","C13.E04","C13.E11","C13.E12","C14.E02","C14.E03","C14.E04","C14.E11","C14.E12","C15.E02","C15.E03","C15.E04","C15.E11","C15.E12","C16.E02","C16.E03","C16.E04","C16.E11","C16.E12","C17.E02","C17.E03","C17.E04","C17.E11","C17.E12","C18.E02","C18.E03","C18.E04","C18.E11","C18.E12"]}}
  "Q02": {"A":{"applied_mask":["C01.E04","C01.E10","C02.E04","C02.E10","C03.E04","C03.E10","C04.E04","C04.E10","C05.E04","C05.E10","C06.E04","C06.E10","C07.E04","C07.E10","C08.E04","C08.E10","C09.E04","C09.E10","C10.E04","C10.E10","C11.E04","C11.E10","C12.E04","C13.E04","C14.E04","C15.E04","C16.E04","C18.E04","C18.E10"],"not_reached":["C12.E10","C13.E10","C14.E10","C15.E10","C16.E10","C17.E04","C17.E10"]},"B":{"applied_mask":["C01.E04","C01.E10","C02.E04","C02.E10","C03.E04","C03.E10","C04.E04","C04.E10","C05.E04","C05.E10","C06.E04","C06.E10","C07.E04","C07.E10","C08.E04","C08.E10","C09.E04","C09.E10","C10.E04","C10.E10","C11.E04","C11.E10","C12.E04","C13.E04","C14.E04","C15.E04","C16.E04","C18.E04","C18.E10"],"not_reached":["C12.E10","C13.E10","C14.E10","C15.E10","C16.E10","C17.E04","C17.E10"]}}
  "Q03": {"A":{"applied_mask":["C01.E03","C02.E03","C03.E03","C04.E03","C05.E03","C06.E03","C07.E03","C08.E03","C09.E03","C10.E03","C11.E03","C12.E03","C13.E03","C14.E03","C15.E03","C16.E03","C18.E03"],"type_dependency":["C01.E05","C01.E12","C02.E05","C02.E12","C03.E05","C03.E12","C04.E05","C04.E12","C05.E05","C05.E12","C06.E05","C06.E12","C07.E05","C07.E12","C08.E05","C08.E12","C09.E05","C09.E12","C10.E05","C10.E12","C11.E05","C11.E12","C12.E05","C12.E12","C13.E05","C13.E12","C14.E05","C14.E12","C15.E05","C15.E12","C16.E05","C16.E12","C18.E05","C18.E12"],"not_reached":["C17.E03","C17.E05","C17.E12"]},"B":{"applied_mask":["C01.E03","C02.E03","C03.E03","C04.E03","C05.E03","C06.E03","C07.E03","C08.E03","C09.E03","C10.E03","C11.E03","C12.E03","C13.E03","C14.E03","C15.E03","C16.E03","C18.E03"],"type_dependency":["C01.E05","C01.E12","C02.E05","C02.E12","C03.E05","C03.E12","C04.E05","C04.E12","C05.E05","C05.E12","C06.E05","C06.E12","C07.E05","C07.E12","C08.E05","C08.E12","C09.E05","C09.E12","C10.E05","C10.E12","C11.E05","C11.E12","C12.E05","C12.E12","C13.E05","C13.E12","C14.E05","C14.E12","C15.E05","C15.E12","C16.E05","C16.E12","C18.E05","C18.E12"],"not_reached":["C17.E03","C17.E05","C17.E12"]}}
  "Q04": {"A":{"alternate_label":["C01.E03","C01.E05","C02.E03","C02.E05","C03.E03","C03.E05","C04.E03","C04.E05","C05.E03","C05.E05","C06.E03","C06.E05","C07.E03","C07.E05","C08.E03","C08.E05","C09.E03","C09.E05","C10.E03","C10.E05","C12.E03","C12.E05","C13.E03","C13.E05","C14.E03","C14.E05","C15.E03","C15.E05","C16.E03","C16.E05","C18.E03","C18.E05"],"selected_label":["C11.E03"],"selected_type_dependency":["C11.E05"],"not_reached":["C17.E03","C17.E05"]},"B":{"alternate_label":["C01.E03","C01.E05","C02.E03","C02.E05","C03.E03","C03.E05","C04.E03","C04.E05","C05.E03","C05.E05","C06.E03","C06.E05","C07.E03","C07.E05","C08.E03","C08.E05","C09.E03","C09.E05","C10.E03","C10.E05","C12.E03","C12.E05","C13.E03","C13.E05","C14.E03","C14.E05","C15.E03","C15.E05","C16.E03","C16.E05","C18.E03","C18.E05"],"selected_label":["C11.E03"],"selected_type_dependency":["C11.E05"],"not_reached":["C17.E03","C17.E05"]}}
  "Q05": {"A":{"alternate_label":["C01.E03","C01.E05","C01.E12","C02.E03","C02.E05","C02.E12","C03.E03","C03.E05","C03.E12","C04.E03","C04.E05","C04.E12","C05.E03","C05.E05","C05.E12","C06.E03","C06.E05","C06.E12","C11.E03","C11.E05","C11.E12","C12.E03","C12.E05","C12.E12","C13.E03","C13.E05","C13.E12","C14.E03","C14.E05","C14.E12","C16.E03","C16.E05","C16.E12","C18.E03","C18.E05","C18.E12"],"selected_label":["C07.E03","C08.E03","C09.E03","C10.E03","C15.E03"],"selected_type_dependency":["C07.E05","C07.E12","C08.E05","C08.E12","C09.E05","C09.E12","C10.E05","C10.E12","C15.E05","C15.E12"],"not_reached":["C17.E03","C17.E05","C17.E12"]},"B":{"alternate_label":["C01.E03","C01.E05","C01.E12","C02.E03","C02.E05","C02.E12","C03.E03","C03.E05","C03.E12","C04.E03","C04.E05","C04.E12","C05.E03","C05.E05","C05.E12","C06.E03","C06.E05","C06.E12","C11.E03","C11.E05","C11.E12","C12.E03","C12.E05","C12.E12","C13.E03","C13.E05","C13.E12","C14.E03","C14.E05","C14.E12","C16.E03","C16.E05","C16.E12","C18.E03","C18.E05","C18.E12"],"selected_label":["C07.E03","C08.E03","C09.E03","C10.E03","C15.E03"],"selected_type_dependency":["C07.E05","C07.E12","C08.E05","C08.E12","C09.E05","C09.E12","C10.E05","C10.E12","C15.E05","C15.E12"],"not_reached":["C17.E03","C17.E05","C17.E12"]}}
  "Q06": {"A":{"alternate_label":["C01.E03","C01.E05","C02.E03","C02.E05","C03.E03","C03.E05","C04.E03","C04.E05","C05.E03","C05.E05","C06.E03","C06.E05","C07.E03","C07.E05","C08.E03","C08.E05","C09.E03","C09.E05","C10.E03","C10.E05","C11.E03","C11.E05","C13.E03","C13.E05","C14.E03","C14.E05","C15.E03","C15.E05","C16.E03","C16.E05","C18.E03","C18.E05"],"selected_label":["C12.E03"],"selected_type_dependency":["C12.E05"],"not_reached":["C17.E03","C17.E05"]},"B":{"alternate_label":["C01.E03","C01.E05","C02.E03","C02.E05","C03.E03","C03.E05","C04.E03","C04.E05","C05.E03","C05.E05","C06.E03","C06.E05","C07.E03","C07.E05","C08.E03","C08.E05","C09.E03","C09.E05","C10.E03","C10.E05","C11.E03","C11.E05","C13.E03","C13.E05","C14.E03","C14.E05","C15.E03","C15.E05","C16.E03","C16.E05","C18.E03","C18.E05"],"selected_label":["C12.E03"],"selected_type_dependency":["C12.E05"],"not_reached":["C17.E03","C17.E05"]}}
  "Q07": {"A":{"selected_label":["C01.E03","C02.E03","C16.E03"],"selected_type_dependency":["C01.E05","C02.E05","C16.E05"],"alternate_label":["C03.E03","C03.E05","C04.E03","C04.E05","C05.E03","C05.E05","C06.E03","C06.E05","C07.E03","C07.E05","C08.E03","C08.E05","C09.E03","C09.E05","C10.E03","C10.E05","C11.E03","C11.E05","C12.E03","C12.E05","C13.E03","C13.E05","C14.E03","C14.E05","C15.E03","C15.E05","C18.E03","C18.E05"],"not_reached":["C17.E03","C17.E05"]},"B":{"selected_label":["C01.E03","C02.E03","C16.E03"],"selected_type_dependency":["C01.E05","C02.E05","C16.E05"],"alternate_label":["C03.E03","C03.E05","C04.E03","C04.E05","C05.E03","C05.E05","C06.E03","C06.E05","C07.E03","C07.E05","C08.E03","C08.E05","C09.E03","C09.E05","C10.E03","C10.E05","C11.E03","C11.E05","C12.E03","C12.E05","C13.E03","C13.E05","C14.E03","C14.E05","C15.E03","C15.E05","C18.E03","C18.E05"],"not_reached":["C17.E03","C17.E05"]}}
  "Q08": {"A":{"alternate_label":["C01.E03","C01.E05","C02.E03","C02.E05","C07.E03","C07.E05","C08.E03","C08.E05","C09.E03","C09.E05","C10.E03","C10.E05","C11.E03","C11.E05","C12.E03","C12.E05","C13.E03","C13.E05","C14.E03","C14.E05","C15.E03","C15.E05","C16.E03","C16.E05"],"selected_label":["C03.E03","C04.E03","C05.E03","C06.E03","C18.E03"],"selected_type_dependency":["C03.E05","C04.E05","C05.E05","C06.E05","C18.E05"],"not_reached":["C17.E03","C17.E05"]},"B":{"alternate_label":["C01.E03","C01.E05","C02.E03","C02.E05","C07.E03","C07.E05","C08.E03","C08.E05","C09.E03","C09.E05","C10.E03","C10.E05","C11.E03","C11.E05","C12.E03","C12.E05","C13.E03","C13.E05","C14.E03","C14.E05","C15.E03","C15.E05","C16.E03","C16.E05"],"selected_label":["C03.E03","C04.E03","C05.E03","C06.E03","C18.E03"],"selected_type_dependency":["C03.E05","C04.E05","C05.E05","C06.E05","C18.E05"],"not_reached":["C17.E03","C17.E05"]}}
  "Q09": {"A":{"alternate_label":["C01.E03","C01.E05","C02.E03","C02.E05","C03.E03","C03.E05","C04.E03","C04.E05","C05.E03","C05.E05","C06.E03","C06.E05","C07.E03","C07.E05","C08.E03","C08.E05","C09.E03","C09.E05","C10.E03","C10.E05","C11.E03","C11.E05","C12.E03","C12.E05","C14.E03","C14.E05","C15.E03","C15.E05","C16.E03","C16.E05","C18.E03","C18.E05"],"selected_label":["C13.E03"],"selected_type_dependency":["C13.E05"],"not_reached":["C17.E03","C17.E05"]},"B":{"alternate_label":["C01.E03","C01.E05","C02.E03","C02.E05","C03.E03","C03.E05","C04.E03","C04.E05","C05.E03","C05.E05","C06.E03","C06.E05","C07.E03","C07.E05","C08.E03","C08.E05","C09.E03","C09.E05","C10.E03","C10.E05","C11.E03","C11.E05","C12.E03","C12.E05","C14.E03","C14.E05","C15.E03","C15.E05","C16.E03","C16.E05","C18.E03","C18.E05"],"selected_label":["C13.E03"],"selected_type_dependency":["C13.E05"],"not_reached":["C17.E03","C17.E05"]}}
  "Q10": {"A":{"applied_mask":["C01.E11","C02.E11","C03.E11","C04.E11","C05.E11","C06.E11","C07.E11","C08.E11","C09.E11","C10.E11","C11.E11","C12.E11","C13.E11","C14.E11","C15.E11","C16.E11","C18.E11"],"not_reached":["C17.E11"]},"B":{"applied_mask":["C01.E11","C02.E11","C03.E11","C04.E11","C05.E11","C06.E11","C07.E11","C08.E11","C09.E11","C10.E11","C11.E11","C12.E11","C13.E11","C14.E11","C15.E11","C16.E11","C18.E11"],"not_reached":["C17.E11"]}}
  "Q11": {"A":{"applied_mask":["C01.E11","C02.E11","C03.E11","C04.E11","C05.E11","C06.E11","C07.E11","C08.E11","C09.E11","C10.E11","C11.E11","C12.E11","C13.E11","C14.E11","C15.E11","C16.E11","C18.E11"],"not_reached":["C17.E11"]},"B":{"applied_mask":["C01.E11","C02.E11","C03.E11","C04.E11","C05.E11","C06.E11","C07.E11","C08.E11","C09.E11","C10.E11","C11.E11","C12.E11","C13.E11","C14.E11","C15.E11","C16.E11","C18.E11"],"not_reached":["C17.E11"]}}
  "Q12": {"A":{"applied_mask":["C01.E11","C02.E11","C03.E11","C04.E11","C05.E11","C06.E11","C07.E11","C08.E11","C09.E11","C10.E11","C11.E11","C12.E11","C13.E11","C14.E11","C15.E11","C16.E11","C18.E11"],"not_reached":["C17.E11"]},"B":{"applied_mask":["C01.E11","C02.E11","C03.E11","C04.E11","C05.E11","C06.E11","C07.E11","C08.E11","C09.E11","C10.E11","C11.E11","C12.E11","C13.E11","C14.E11","C15.E11","C16.E11","C18.E11"],"not_reached":["C17.E11"]}}
  "Q13": {"A":{"not_reached":["C01.E12","C02.E12","C03.E12","C04.E12","C05.E12","C06.E12","C11.E12","C12.E12","C13.E12","C14.E12","C16.E12","C17.E12","C18.E12"],"applied_mask":["C07.E12","C08.E12","C09.E12","C10.E12","C15.E12"]},"B":{"not_reached":["C01.E12","C02.E12","C03.E12","C04.E12","C05.E12","C06.E12","C11.E12","C12.E12","C13.E12","C14.E12","C16.E12","C17.E12","C18.E12"],"applied_mask":["C07.E12","C08.E12","C09.E12","C10.E12","C15.E12"]}}
  "Q14": {"A":{"not_reached":["C01.E12","C02.E12","C03.E12","C04.E12","C05.E12","C06.E12","C11.E12","C12.E12","C13.E12","C14.E12","C16.E12","C17.E12","C18.E12"],"applied_mask":["C07.E12","C08.E12","C09.E12","C10.E12","C15.E12"]},"B":{"not_reached":["C01.E12","C02.E12","C03.E12","C04.E12","C05.E12","C06.E12","C11.E12","C12.E12","C13.E12","C14.E12","C16.E12","C17.E12","C18.E12"],"applied_mask":["C07.E12","C08.E12","C09.E12","C10.E12","C15.E12"]}}
  "Q15": {"A":{"not_reached":["C01.E12","C02.E12","C03.E12","C04.E12","C05.E12","C06.E12","C09.E12","C10.E12","C11.E12","C12.E12","C13.E12","C14.E12","C15.E12","C16.E12","C17.E12","C18.E12"],"applied_mask":["C07.E12","C08.E12"]},"B":{"not_reached":["C01.E12","C02.E12","C03.E12","C04.E12","C05.E12","C06.E12","C09.E12","C10.E12","C11.E12","C12.E12","C13.E12","C14.E12","C15.E12","C16.E12","C17.E12","C18.E12"],"applied_mask":["C07.E12","C08.E12"]}}
  "Q16": {"A":{"not_reached":["C01.E12","C02.E12","C03.E12","C04.E12","C05.E12","C06.E12","C09.E12","C10.E12","C11.E12","C12.E12","C13.E12","C14.E12","C15.E12","C16.E12","C17.E12","C18.E12"],"applied_mask":["C07.E12","C08.E12"]},"B":{"not_reached":["C01.E12","C02.E12","C03.E12","C04.E12","C05.E12","C06.E12","C09.E12","C10.E12","C11.E12","C12.E12","C13.E12","C14.E12","C15.E12","C16.E12","C17.E12","C18.E12"],"applied_mask":["C07.E12","C08.E12"]}}
  "Q17": {"A":{"applied_mask":["C01.E11","C02.E11","C03.E11","C04.E11","C05.E11","C06.E11","C07.E11","C08.E11","C09.E11","C10.E11","C11.E11","C12.E11","C13.E11","C14.E11","C15.E11","C16.E11","C18.E11"],"not_reached":["C17.E11"]},"B":{"applied_mask":["C01.E11","C02.E11","C03.E11","C04.E11","C05.E11","C06.E11","C07.E11","C08.E11","C09.E11","C10.E11","C11.E11","C12.E11","C13.E11","C14.E11","C15.E11","C16.E11","C18.E11"],"not_reached":["C17.E11"]}}
  "Q18": {"A":{"applied_mask":["C01.E11","C02.E11","C03.E11","C04.E11","C05.E11","C06.E11","C07.E11","C08.E11","C09.E11","C10.E11","C11.E11","C12.E11","C13.E11","C14.E11","C15.E11","C16.E11","C18.E11"],"not_reached":["C17.E11"]},"B":{"applied_mask":["C01.E11","C02.E11","C03.E11","C04.E11","C05.E11","C06.E11","C07.E11","C08.E11","C09.E11","C10.E11","C11.E11","C12.E11","C13.E11","C14.E11","C15.E11","C16.E11","C18.E11"],"not_reached":["C17.E11"]}}
  "Q19": {"A":{"applied_mask":["C01.E11","C02.E11","C03.E11","C04.E11","C05.E11","C06.E11","C07.E11","C08.E11","C09.E11","C10.E11","C11.E11","C12.E11","C13.E11","C14.E11","C15.E11","C16.E11","C18.E11"],"not_reached":["C17.E11"]},"B":{"applied_mask":["C01.E11","C02.E11","C03.E11","C04.E11","C05.E11","C06.E11","C07.E11","C08.E11","C09.E11","C10.E11","C11.E11","C12.E11","C13.E11","C14.E11","C15.E11","C16.E11","C18.E11"],"not_reached":["C17.E11"]}}
  "Q20": {"A":{"static_combination":["C01.E12","C02.E12","C03.E12","C04.E12","C05.E12","C06.E12","C07.E12","C08.E12","C09.E12","C10.E12","C11.E12","C12.E12","C13.E12","C14.E12","C15.E12","C16.E12","C17.E12","C18.E12"]},"B":{"static_combination":["C01.E12","C02.E12","C03.E12","C04.E12","C05.E12","C06.E12","C07.E12","C08.E12","C09.E12","C10.E12","C11.E12","C12.E12","C13.E12","C14.E12","C15.E12","C16.E12","C17.E12","C18.E12"]}}
  "Q21": {"A":{"applied_mask":["C01.E06","C01.E10","C02.E06","C02.E10"],"not_reached":["C03.E06","C04.E06","C05.E06","C06.E06","C07.E06","C08.E06","C09.E06","C10.E06","C11.E06","C12.E06","C12.E10","C13.E06","C13.E10","C14.E06","C14.E10","C15.E06","C15.E10","C16.E06","C16.E10","C17.E06","C17.E10","C18.E06"],"alternate_layout":["C03.E10","C04.E10","C05.E10","C06.E10","C07.E10","C08.E10","C09.E10","C10.E10","C11.E10","C18.E10"]},"B":{"applied_mask":["C01.E06","C01.E10","C02.E06","C02.E10"],"not_reached":["C03.E06","C04.E06","C05.E06","C06.E06","C07.E06","C08.E06","C09.E06","C10.E06","C11.E06","C12.E06","C12.E10","C13.E06","C13.E10","C14.E06","C14.E10","C15.E06","C15.E10","C16.E06","C16.E10","C17.E06","C17.E10","C18.E06"],"alternate_layout":["C03.E10","C04.E10","C05.E10","C06.E10","C07.E10","C08.E10","C09.E10","C10.E10","C11.E10","C18.E10"]}}
  "Q22": {"A":{"applied_mask":["C01.E06","C01.E10","C02.E06","C02.E10"],"not_reached":["C03.E06","C04.E06","C05.E06","C06.E06","C07.E06","C08.E06","C09.E06","C10.E06","C11.E06","C12.E06","C12.E10","C13.E06","C13.E10","C14.E06","C14.E10","C15.E06","C15.E10","C16.E06","C16.E10","C17.E06","C17.E10","C18.E06"],"alternate_layout":["C03.E10","C04.E10","C05.E10","C06.E10","C07.E10","C08.E10","C09.E10","C10.E10","C11.E10","C18.E10"]},"B":{"applied_mask":["C01.E06","C01.E10","C02.E06","C02.E10"],"not_reached":["C03.E06","C04.E06","C05.E06","C06.E06","C07.E06","C08.E06","C09.E06","C10.E06","C11.E06","C12.E06","C12.E10","C13.E06","C13.E10","C14.E06","C14.E10","C15.E06","C15.E10","C16.E06","C16.E10","C17.E06","C17.E10","C18.E06"],"alternate_layout":["C03.E10","C04.E10","C05.E10","C06.E10","C07.E10","C08.E10","C09.E10","C10.E10","C11.E10","C18.E10"]}}
  "Q23": {"A":{"applied_mask":["C01.E06","C01.E10","C02.E06","C02.E10"],"not_reached":["C03.E06","C04.E06","C05.E06","C06.E06","C07.E06","C08.E06","C09.E06","C10.E06","C11.E06","C12.E06","C12.E10","C13.E06","C13.E10","C14.E06","C14.E10","C15.E06","C15.E10","C16.E06","C16.E10","C17.E06","C17.E10","C18.E06"],"alternate_layout":["C03.E10","C04.E10","C05.E10","C06.E10","C07.E10","C08.E10","C09.E10","C10.E10","C11.E10","C18.E10"]},"B":{"applied_mask":["C01.E06","C01.E10","C02.E06","C02.E10"],"not_reached":["C03.E06","C04.E06","C05.E06","C06.E06","C07.E06","C08.E06","C09.E06","C10.E06","C11.E06","C12.E06","C12.E10","C13.E06","C13.E10","C14.E06","C14.E10","C15.E06","C15.E10","C16.E06","C16.E10","C17.E06","C17.E10","C18.E06"],"alternate_layout":["C03.E10","C04.E10","C05.E10","C06.E10","C07.E10","C08.E10","C09.E10","C10.E10","C11.E10","C18.E10"]}}
  "Q24": {"A":{"applied_mask":["C01.E06","C01.E10","C02.E06","C02.E10"],"not_reached":["C03.E06","C04.E06","C05.E06","C06.E06","C07.E06","C08.E06","C09.E06","C10.E06","C11.E06","C12.E06","C12.E10","C13.E06","C13.E10","C14.E06","C14.E10","C15.E06","C15.E10","C16.E06","C16.E10","C17.E06","C17.E10","C18.E06"],"alternate_layout":["C03.E10","C04.E10","C05.E10","C06.E10","C07.E10","C08.E10","C09.E10","C10.E10","C11.E10","C18.E10"]},"B":{"applied_mask":["C01.E06","C01.E10","C02.E06","C02.E10"],"not_reached":["C03.E06","C04.E06","C05.E06","C06.E06","C07.E06","C08.E06","C09.E06","C10.E06","C11.E06","C12.E06","C12.E10","C13.E06","C13.E10","C14.E06","C14.E10","C15.E06","C15.E10","C16.E06","C16.E10","C17.E06","C17.E10","C18.E06"],"alternate_layout":["C03.E10","C04.E10","C05.E10","C06.E10","C07.E10","C08.E10","C09.E10","C10.E10","C11.E10","C18.E10"]}}
  "Q25": {"A":{"applied_mask":["C01.E06","C01.E10","C02.E06","C02.E10"],"not_reached":["C03.E06","C04.E06","C05.E06","C06.E06","C07.E06","C08.E06","C09.E06","C10.E06","C11.E06","C12.E06","C12.E10","C13.E06","C13.E10","C14.E06","C14.E10","C15.E06","C15.E10","C16.E06","C16.E10","C17.E06","C17.E10","C18.E06"],"alternate_layout":["C03.E10","C04.E10","C05.E10","C06.E10","C07.E10","C08.E10","C09.E10","C10.E10","C11.E10","C18.E10"]},"B":{"applied_mask":["C01.E06","C01.E10","C02.E06","C02.E10"],"not_reached":["C03.E06","C04.E06","C05.E06","C06.E06","C07.E06","C08.E06","C09.E06","C10.E06","C11.E06","C12.E06","C12.E10","C13.E06","C13.E10","C14.E06","C14.E10","C15.E06","C15.E10","C16.E06","C16.E10","C17.E06","C17.E10","C18.E06"],"alternate_layout":["C03.E10","C04.E10","C05.E10","C06.E10","C07.E10","C08.E10","C09.E10","C10.E10","C11.E10","C18.E10"]}}
  "Q26": {"A":{"applied_mask":["C01.E06","C01.E10","C02.E06","C02.E10"],"not_reached":["C03.E06","C04.E06","C05.E06","C06.E06","C07.E06","C08.E06","C09.E06","C10.E06","C11.E06","C12.E06","C12.E10","C13.E06","C13.E10","C14.E06","C14.E10","C15.E06","C15.E10","C16.E06","C16.E10","C17.E06","C17.E10","C18.E06"],"alternate_layout":["C03.E10","C04.E10","C05.E10","C06.E10","C07.E10","C08.E10","C09.E10","C10.E10","C11.E10","C18.E10"]},"B":{"applied_mask":["C01.E06","C01.E10","C02.E06","C02.E10"],"not_reached":["C03.E06","C04.E06","C05.E06","C06.E06","C07.E06","C08.E06","C09.E06","C10.E06","C11.E06","C12.E06","C12.E10","C13.E06","C13.E10","C14.E06","C14.E10","C15.E06","C15.E10","C16.E06","C16.E10","C17.E06","C17.E10","C18.E06"],"alternate_layout":["C03.E10","C04.E10","C05.E10","C06.E10","C07.E10","C08.E10","C09.E10","C10.E10","C11.E10","C18.E10"]}}
  "Q27": {"A":{"applied_mask":["C01.E06","C01.E10","C02.E06","C02.E10"],"not_reached":["C03.E06","C04.E06","C05.E06","C06.E06","C07.E06","C08.E06","C09.E06","C10.E06","C11.E06","C12.E06","C12.E10","C13.E06","C13.E10","C14.E06","C14.E10","C15.E06","C15.E10","C16.E06","C16.E10","C17.E06","C17.E10","C18.E06"],"alternate_layout":["C03.E10","C04.E10","C05.E10","C06.E10","C07.E10","C08.E10","C09.E10","C10.E10","C11.E10","C18.E10"]},"B":{"applied_mask":["C01.E06","C01.E10","C02.E06","C02.E10"],"not_reached":["C03.E06","C04.E06","C05.E06","C06.E06","C07.E06","C08.E06","C09.E06","C10.E06","C11.E06","C12.E06","C12.E10","C13.E06","C13.E10","C14.E06","C14.E10","C15.E06","C15.E10","C16.E06","C16.E10","C17.E06","C17.E10","C18.E06"],"alternate_layout":["C03.E10","C04.E10","C05.E10","C06.E10","C07.E10","C08.E10","C09.E10","C10.E10","C11.E10","C18.E10"]}}
  "Q28": {"A":{"not_reached":["C01.E07","C02.E07","C07.E07","C08.E07","C09.E07","C10.E07","C11.E07","C12.E07","C12.E10","C13.E07","C13.E10","C14.E07","C14.E10","C15.E07","C15.E10","C16.E07","C16.E10","C17.E07","C17.E10"],"alternate_layout":["C01.E10","C02.E10","C07.E10","C08.E10","C09.E10","C10.E10","C11.E10"],"applied_mask":["C03.E07","C03.E10","C04.E07","C04.E10","C05.E07","C05.E10","C06.E07","C06.E10","C18.E07","C18.E10"]},"B":{"not_reached":["C01.E07","C02.E07","C07.E07","C08.E07","C09.E07","C10.E07","C11.E07","C12.E07","C12.E10","C13.E07","C13.E10","C14.E07","C14.E10","C15.E07","C15.E10","C16.E07","C16.E10","C17.E07","C17.E10"],"alternate_layout":["C01.E10","C02.E10","C07.E10","C08.E10","C09.E10","C10.E10","C11.E10"],"applied_mask":["C03.E07","C03.E10","C04.E07","C04.E10","C05.E07","C05.E10","C06.E07","C06.E10","C18.E07","C18.E10"]}}
  "Q29": {"A":{"not_reached":["C01.E07","C02.E07","C07.E07","C08.E07","C09.E07","C10.E07","C11.E07","C12.E07","C12.E10","C13.E07","C13.E10","C14.E07","C14.E10","C15.E07","C15.E10","C16.E07","C16.E10","C17.E07","C17.E10"],"alternate_layout":["C01.E10","C02.E10","C07.E10","C08.E10","C09.E10","C10.E10","C11.E10"],"selected_label":["C03.E07"],"static_enum_under_field_mask":["C03.E10","C04.E10","C05.E10","C06.E10","C18.E10"],"alternate_label":["C04.E07","C05.E07","C06.E07","C18.E07"]},"B":{"not_reached":["C01.E07","C02.E07","C07.E07","C08.E07","C09.E07","C10.E07","C11.E07","C12.E07","C12.E10","C13.E07","C13.E10","C14.E07","C14.E10","C15.E07","C15.E10","C16.E07","C16.E10","C17.E07","C17.E10"],"alternate_layout":["C01.E10","C02.E10","C07.E10","C08.E10","C09.E10","C10.E10","C11.E10"],"selected_label":["C03.E07"],"static_enum_under_field_mask":["C03.E10","C04.E10","C05.E10","C06.E10","C18.E10"],"alternate_label":["C04.E07","C05.E07","C06.E07","C18.E07"]}}
  "Q30": {"A":{"not_reached":["C01.E07","C02.E07","C07.E07","C08.E07","C09.E07","C10.E07","C11.E07","C12.E07","C12.E10","C13.E07","C13.E10","C14.E07","C14.E10","C15.E07","C15.E10","C16.E07","C16.E10","C17.E07","C17.E10"],"alternate_layout":["C01.E10","C02.E10","C07.E10","C08.E10","C09.E10","C10.E10","C11.E10"],"alternate_label":["C03.E07","C05.E07","C06.E07"],"static_enum_under_field_mask":["C03.E10","C04.E10","C05.E10","C06.E10","C18.E10"],"selected_label":["C04.E07","C18.E07"]},"B":{"not_reached":["C01.E07","C02.E07","C07.E07","C08.E07","C09.E07","C10.E07","C11.E07","C12.E07","C12.E10","C13.E07","C13.E10","C14.E07","C14.E10","C15.E07","C15.E10","C16.E07","C16.E10","C17.E07","C17.E10"],"alternate_layout":["C01.E10","C02.E10","C07.E10","C08.E10","C09.E10","C10.E10","C11.E10"],"alternate_label":["C03.E07","C05.E07","C06.E07"],"static_enum_under_field_mask":["C03.E10","C04.E10","C05.E10","C06.E10","C18.E10"],"selected_label":["C04.E07","C18.E07"]}}
  "Q31": {"A":{"not_reached":["C01.E07","C02.E07","C07.E07","C08.E07","C09.E07","C10.E07","C11.E07","C12.E07","C12.E10","C13.E07","C13.E10","C14.E07","C14.E10","C15.E07","C15.E10","C16.E07","C16.E10","C17.E07","C17.E10"],"alternate_layout":["C01.E10","C02.E10","C07.E10","C08.E10","C09.E10","C10.E10","C11.E10"],"alternate_label":["C03.E07","C04.E07","C06.E07","C18.E07"],"static_enum_under_field_mask":["C03.E10","C04.E10","C05.E10","C06.E10","C18.E10"],"selected_label":["C05.E07"]},"B":{"not_reached":["C01.E07","C02.E07","C07.E07","C08.E07","C09.E07","C10.E07","C11.E07","C12.E07","C12.E10","C13.E07","C13.E10","C14.E07","C14.E10","C15.E07","C15.E10","C16.E07","C16.E10","C17.E07","C17.E10"],"alternate_layout":["C01.E10","C02.E10","C07.E10","C08.E10","C09.E10","C10.E10","C11.E10"],"alternate_label":["C03.E07","C04.E07","C06.E07","C18.E07"],"static_enum_under_field_mask":["C03.E10","C04.E10","C05.E10","C06.E10","C18.E10"],"selected_label":["C05.E07"]}}
  "Q32": {"A":{"not_reached":["C01.E07","C02.E07","C07.E07","C08.E07","C09.E07","C10.E07","C11.E07","C12.E07","C12.E10","C13.E07","C13.E10","C14.E07","C14.E10","C15.E07","C15.E10","C16.E07","C16.E10","C17.E07","C17.E10"],"alternate_layout":["C01.E10","C02.E10","C07.E10","C08.E10","C09.E10","C10.E10","C11.E10"],"applied_mask":["C03.E07","C03.E10","C04.E07","C04.E10","C05.E07","C05.E10","C06.E07","C06.E10","C18.E07","C18.E10"]},"B":{"not_reached":["C01.E07","C02.E07","C07.E07","C08.E07","C09.E07","C10.E07","C11.E07","C12.E07","C12.E10","C13.E07","C13.E10","C14.E07","C14.E10","C15.E07","C15.E10","C16.E07","C16.E10","C17.E07","C17.E10"],"alternate_layout":["C01.E10","C02.E10","C07.E10","C08.E10","C09.E10","C10.E10","C11.E10"],"applied_mask":["C03.E07","C03.E10","C04.E07","C04.E10","C05.E07","C05.E10","C06.E07","C06.E10","C18.E07","C18.E10"]}}
  "Q33": {"A":{"not_reached":["C01.E07","C02.E07","C07.E07","C08.E07","C09.E07","C10.E07","C11.E07","C12.E07","C12.E10","C13.E07","C13.E10","C14.E07","C14.E10","C15.E07","C15.E10","C16.E07","C16.E10","C17.E07","C17.E10"],"alternate_layout":["C01.E10","C02.E10","C07.E10","C08.E10","C09.E10","C10.E10","C11.E10"],"applied_mask":["C03.E07","C03.E10","C04.E07","C04.E10","C05.E07","C05.E10","C06.E07","C06.E10","C18.E07","C18.E10"]},"B":{"not_reached":["C01.E07","C02.E07","C07.E07","C08.E07","C09.E07","C10.E07","C11.E07","C12.E07","C12.E10","C13.E07","C13.E10","C14.E07","C14.E10","C15.E07","C15.E10","C16.E07","C16.E10","C17.E07","C17.E10"],"alternate_layout":["C01.E10","C02.E10","C07.E10","C08.E10","C09.E10","C10.E10","C11.E10"],"applied_mask":["C03.E07","C03.E10","C04.E07","C04.E10","C05.E07","C05.E10","C06.E07","C06.E10","C18.E07","C18.E10"]}}
  "Q34": {"A":{"not_reached":["C01.E07","C02.E07","C07.E07","C08.E07","C09.E07","C10.E07","C11.E07","C12.E07","C12.E10","C13.E07","C13.E10","C14.E07","C14.E10","C15.E07","C15.E10","C16.E07","C16.E10","C17.E07","C17.E10"],"alternate_layout":["C01.E10","C02.E10","C07.E10","C08.E10","C09.E10","C10.E10","C11.E10"],"applied_mask":["C03.E07","C03.E10","C04.E07","C04.E10","C05.E07","C05.E10","C06.E07","C06.E10","C18.E07","C18.E10"]},"B":{"not_reached":["C01.E07","C02.E07","C07.E07","C08.E07","C09.E07","C10.E07","C11.E07","C12.E07","C12.E10","C13.E07","C13.E10","C14.E07","C14.E10","C15.E07","C15.E10","C16.E07","C16.E10","C17.E07","C17.E10"],"alternate_layout":["C01.E10","C02.E10","C07.E10","C08.E10","C09.E10","C10.E10","C11.E10"],"applied_mask":["C03.E07","C03.E10","C04.E07","C04.E10","C05.E07","C05.E10","C06.E07","C06.E10","C18.E07","C18.E10"]}}
  "Q35": {"A":{"not_reached":["C01.E07","C02.E07","C07.E07","C08.E07","C09.E07","C10.E07","C11.E07","C12.E07","C12.E10","C13.E07","C13.E10","C14.E07","C14.E10","C15.E07","C15.E10","C16.E07","C16.E10","C17.E07","C17.E10"],"alternate_layout":["C01.E10","C02.E10","C07.E10","C08.E10","C09.E10","C10.E10","C11.E10"],"applied_mask":["C03.E07","C03.E10","C04.E07","C04.E10","C05.E07","C05.E10","C06.E07","C06.E10","C18.E07","C18.E10"]},"B":{"not_reached":["C01.E07","C02.E07","C07.E07","C08.E07","C09.E07","C10.E07","C11.E07","C12.E07","C12.E10","C13.E07","C13.E10","C14.E07","C14.E10","C15.E07","C15.E10","C16.E07","C16.E10","C17.E07","C17.E10"],"alternate_layout":["C01.E10","C02.E10","C07.E10","C08.E10","C09.E10","C10.E10","C11.E10"],"applied_mask":["C03.E07","C03.E10","C04.E07","C04.E10","C05.E07","C05.E10","C06.E07","C06.E10","C18.E07","C18.E10"]}}
  "Q36": {"A":{"not_reached":["C01.E07","C02.E07","C07.E07","C08.E07","C09.E07","C10.E07","C11.E07","C12.E07","C12.E10","C13.E07","C13.E10","C14.E07","C14.E10","C15.E07","C15.E10","C16.E07","C16.E10","C17.E07","C17.E10"],"alternate_layout":["C01.E10","C02.E10","C07.E10","C08.E10","C09.E10","C10.E10","C11.E10"],"selected_label":["C03.E07"],"static_enum_under_field_mask":["C03.E10","C04.E10","C05.E10","C06.E10","C18.E10"],"alternate_label":["C04.E07","C05.E07","C06.E07","C18.E07"]},"B":{"not_reached":["C01.E07","C02.E07","C07.E07","C08.E07","C09.E07","C10.E07","C11.E07","C12.E07","C12.E10","C13.E07","C13.E10","C14.E07","C14.E10","C15.E07","C15.E10","C16.E07","C16.E10","C17.E07","C17.E10"],"alternate_layout":["C01.E10","C02.E10","C07.E10","C08.E10","C09.E10","C10.E10","C11.E10"],"selected_label":["C03.E07"],"static_enum_under_field_mask":["C03.E10","C04.E10","C05.E10","C06.E10","C18.E10"],"alternate_label":["C04.E07","C05.E07","C06.E07","C18.E07"]}}
  "Q37": {"A":{"not_reached":["C01.E07","C02.E07","C07.E07","C08.E07","C09.E07","C10.E07","C11.E07","C12.E07","C12.E10","C13.E07","C13.E10","C14.E07","C14.E10","C15.E07","C15.E10","C16.E07","C16.E10","C17.E07","C17.E10"],"alternate_layout":["C01.E10","C02.E10","C07.E10","C08.E10","C09.E10","C10.E10","C11.E10"],"alternate_label":["C03.E07","C04.E07","C05.E07","C18.E07"],"static_enum_under_field_mask":["C03.E10","C04.E10","C05.E10","C06.E10","C18.E10"],"selected_label":["C06.E07"]},"B":{"not_reached":["C01.E07","C02.E07","C07.E07","C08.E07","C09.E07","C10.E07","C11.E07","C12.E07","C12.E10","C13.E07","C13.E10","C14.E07","C14.E10","C15.E07","C15.E10","C16.E07","C16.E10","C17.E07","C17.E10"],"alternate_layout":["C01.E10","C02.E10","C07.E10","C08.E10","C09.E10","C10.E10","C11.E10"],"alternate_label":["C03.E07","C04.E07","C05.E07","C18.E07"],"static_enum_under_field_mask":["C03.E10","C04.E10","C05.E10","C06.E10","C18.E10"],"selected_label":["C06.E07"]}}
  "Q38": {"A":{"not_reached":["C01.E07","C02.E07","C07.E07","C08.E07","C09.E07","C10.E07","C11.E07","C12.E07","C12.E10","C13.E07","C13.E10","C14.E07","C14.E10","C15.E07","C15.E10","C16.E07","C16.E10","C17.E07","C17.E10"],"alternate_layout":["C01.E10","C02.E10","C07.E10","C08.E10","C09.E10","C10.E10","C11.E10"],"alternate_label":["C03.E07","C04.E07","C06.E07"],"static_enum_under_field_mask":["C03.E10","C04.E10","C05.E10","C06.E10","C18.E10"],"selected_label":["C05.E07","C18.E07"]},"B":{"not_reached":["C01.E07","C02.E07","C07.E07","C08.E07","C09.E07","C10.E07","C11.E07","C12.E07","C12.E10","C13.E07","C13.E10","C14.E07","C14.E10","C15.E07","C15.E10","C16.E07","C16.E10","C17.E07","C17.E10"],"alternate_layout":["C01.E10","C02.E10","C07.E10","C08.E10","C09.E10","C10.E10","C11.E10"],"alternate_label":["C03.E07","C04.E07","C06.E07"],"static_enum_under_field_mask":["C03.E10","C04.E10","C05.E10","C06.E10","C18.E10"],"selected_label":["C05.E07","C18.E07"]}}
  "Q39": {"A":{"not_reached":["C01.E07","C02.E07","C07.E07","C08.E07","C09.E07","C10.E07","C11.E07","C12.E07","C12.E10","C13.E07","C13.E10","C14.E07","C14.E10","C15.E07","C15.E10","C16.E07","C16.E10","C17.E07","C17.E10"],"alternate_layout":["C01.E10","C02.E10","C07.E10","C08.E10","C09.E10","C10.E10","C11.E10"],"alternate_label":["C03.E07","C05.E07","C06.E07","C18.E07"],"static_enum_under_field_mask":["C03.E10","C04.E10","C05.E10","C06.E10","C18.E10"],"selected_label":["C04.E07"]},"B":{"not_reached":["C01.E07","C02.E07","C07.E07","C08.E07","C09.E07","C10.E07","C11.E07","C12.E07","C12.E10","C13.E07","C13.E10","C14.E07","C14.E10","C15.E07","C15.E10","C16.E07","C16.E10","C17.E07","C17.E10"],"alternate_layout":["C01.E10","C02.E10","C07.E10","C08.E10","C09.E10","C10.E10","C11.E10"],"alternate_label":["C03.E07","C05.E07","C06.E07","C18.E07"],"static_enum_under_field_mask":["C03.E10","C04.E10","C05.E10","C06.E10","C18.E10"],"selected_label":["C04.E07"]}}
  "Q40": {"A":{"not_reached":["C01.E08","C02.E08","C03.E08","C04.E08","C05.E08","C06.E08","C11.E08","C12.E08","C12.E10","C13.E08","C13.E10","C14.E08","C14.E10","C15.E08","C15.E10","C16.E08","C16.E10","C17.E08","C17.E10","C18.E08"],"alternate_layout":["C01.E10","C02.E10","C03.E10","C04.E10","C05.E10","C06.E10","C11.E10","C18.E10"],"applied_mask":["C07.E08","C07.E10","C08.E08","C08.E10","C09.E08","C09.E10","C10.E08","C10.E10"]},"B":{"not_reached":["C01.E08","C02.E08","C03.E08","C04.E08","C05.E08","C06.E08","C11.E08","C12.E08","C12.E10","C13.E08","C13.E10","C14.E08","C14.E10","C15.E08","C15.E10","C16.E08","C16.E10","C17.E08","C17.E10","C18.E08"],"alternate_layout":["C01.E10","C02.E10","C03.E10","C04.E10","C05.E10","C06.E10","C11.E10","C18.E10"],"applied_mask":["C07.E08","C07.E10","C08.E08","C08.E10","C09.E08","C09.E10","C10.E08","C10.E10"]}}
  "Q41": {"A":{"not_reached":["C01.E08","C02.E08","C03.E08","C04.E08","C05.E08","C06.E08","C11.E08","C12.E08","C12.E10","C13.E08","C13.E10","C14.E08","C14.E10","C15.E08","C15.E10","C16.E08","C16.E10","C17.E08","C17.E10","C18.E08"],"alternate_layout":["C01.E10","C02.E10","C03.E10","C04.E10","C05.E10","C06.E10","C11.E10","C18.E10"],"applied_mask":["C07.E08","C07.E10","C08.E08","C08.E10","C09.E08","C09.E10","C10.E08","C10.E10"]},"B":{"not_reached":["C01.E08","C02.E08","C03.E08","C04.E08","C05.E08","C06.E08","C11.E08","C12.E08","C12.E10","C13.E08","C13.E10","C14.E08","C14.E10","C15.E08","C15.E10","C16.E08","C16.E10","C17.E08","C17.E10","C18.E08"],"alternate_layout":["C01.E10","C02.E10","C03.E10","C04.E10","C05.E10","C06.E10","C11.E10","C18.E10"],"applied_mask":["C07.E08","C07.E10","C08.E08","C08.E10","C09.E08","C09.E10","C10.E08","C10.E10"]}}
  "Q42": {"A":{"not_reached":["C01.E08","C02.E08","C03.E08","C04.E08","C05.E08","C06.E08","C11.E08","C12.E08","C12.E10","C13.E08","C13.E10","C14.E08","C14.E10","C15.E08","C15.E10","C16.E08","C16.E10","C17.E08","C17.E10","C18.E08"],"alternate_layout":["C01.E10","C02.E10","C03.E10","C04.E10","C05.E10","C06.E10","C11.E10","C18.E10"],"applied_mask":["C07.E08","C07.E10","C08.E08","C08.E10","C09.E08","C09.E10","C10.E08","C10.E10"]},"B":{"not_reached":["C01.E08","C02.E08","C03.E08","C04.E08","C05.E08","C06.E08","C11.E08","C12.E08","C12.E10","C13.E08","C13.E10","C14.E08","C14.E10","C15.E08","C15.E10","C16.E08","C16.E10","C17.E08","C17.E10","C18.E08"],"alternate_layout":["C01.E10","C02.E10","C03.E10","C04.E10","C05.E10","C06.E10","C11.E10","C18.E10"],"applied_mask":["C07.E08","C07.E10","C08.E08","C08.E10","C09.E08","C09.E10","C10.E08","C10.E10"]}}
  "Q43": {"A":{"not_reached":["C01.E08","C02.E08","C03.E08","C04.E08","C05.E08","C06.E08","C11.E08","C12.E08","C12.E10","C13.E08","C13.E10","C14.E08","C14.E10","C15.E08","C15.E10","C16.E08","C16.E10","C17.E08","C17.E10","C18.E08"],"alternate_layout":["C01.E10","C02.E10","C03.E10","C04.E10","C05.E10","C06.E10","C11.E10","C18.E10"],"applied_mask":["C07.E08","C07.E10","C08.E08","C08.E10","C09.E08","C09.E10","C10.E08","C10.E10"]},"B":{"not_reached":["C01.E08","C02.E08","C03.E08","C04.E08","C05.E08","C06.E08","C11.E08","C12.E08","C12.E10","C13.E08","C13.E10","C14.E08","C14.E10","C15.E08","C15.E10","C16.E08","C16.E10","C17.E08","C17.E10","C18.E08"],"alternate_layout":["C01.E10","C02.E10","C03.E10","C04.E10","C05.E10","C06.E10","C11.E10","C18.E10"],"applied_mask":["C07.E08","C07.E10","C08.E08","C08.E10","C09.E08","C09.E10","C10.E08","C10.E10"]}}
  "Q44": {"A":{"not_reached":["C01.E08","C02.E08","C03.E08","C04.E08","C05.E08","C06.E08","C11.E08","C12.E08","C12.E10","C13.E08","C13.E10","C14.E08","C14.E10","C15.E08","C15.E10","C16.E08","C16.E10","C17.E08","C17.E10","C18.E08"],"alternate_layout":["C01.E10","C02.E10","C03.E10","C04.E10","C05.E10","C06.E10","C11.E10","C18.E10"],"selected_label":["C07.E08"],"static_enum_under_field_mask":["C07.E10","C08.E10","C09.E10","C10.E10"],"alternate_label":["C08.E08","C09.E08","C10.E08"]},"B":{"not_reached":["C01.E08","C02.E08","C03.E08","C04.E08","C05.E08","C06.E08","C11.E08","C12.E08","C12.E10","C13.E08","C13.E10","C14.E08","C14.E10","C15.E08","C15.E10","C16.E08","C16.E10","C17.E08","C17.E10","C18.E08"],"alternate_layout":["C01.E10","C02.E10","C03.E10","C04.E10","C05.E10","C06.E10","C11.E10","C18.E10"],"selected_label":["C07.E08"],"static_enum_under_field_mask":["C07.E10","C08.E10","C09.E10","C10.E10"],"alternate_label":["C08.E08","C09.E08","C10.E08"]}}
  "Q45": {"A":{"not_reached":["C01.E08","C02.E08","C03.E08","C04.E08","C05.E08","C06.E08","C11.E08","C12.E08","C12.E10","C13.E08","C13.E10","C14.E08","C14.E10","C15.E08","C15.E10","C16.E08","C16.E10","C17.E08","C17.E10","C18.E08"],"alternate_layout":["C01.E10","C02.E10","C03.E10","C04.E10","C05.E10","C06.E10","C11.E10","C18.E10"],"alternate_label":["C07.E08","C08.E08","C09.E08"],"static_enum_under_field_mask":["C07.E10","C08.E10","C09.E10","C10.E10"],"selected_label":["C10.E08"]},"B":{"not_reached":["C01.E08","C02.E08","C03.E08","C04.E08","C05.E08","C06.E08","C11.E08","C12.E08","C12.E10","C13.E08","C13.E10","C14.E08","C14.E10","C15.E08","C15.E10","C16.E08","C16.E10","C17.E08","C17.E10","C18.E08"],"alternate_layout":["C01.E10","C02.E10","C03.E10","C04.E10","C05.E10","C06.E10","C11.E10","C18.E10"],"alternate_label":["C07.E08","C08.E08","C09.E08"],"static_enum_under_field_mask":["C07.E10","C08.E10","C09.E10","C10.E10"],"selected_label":["C10.E08"]}}
  "Q46": {"A":{"not_reached":["C01.E08","C02.E08","C03.E08","C04.E08","C05.E08","C06.E08","C11.E08","C12.E08","C12.E10","C13.E08","C13.E10","C14.E08","C14.E10","C15.E08","C15.E10","C16.E08","C16.E10","C17.E08","C17.E10","C18.E08"],"alternate_layout":["C01.E10","C02.E10","C03.E10","C04.E10","C05.E10","C06.E10","C11.E10","C18.E10"],"alternate_label":["C07.E08","C08.E08","C10.E08"],"static_enum_under_field_mask":["C07.E10","C08.E10","C09.E10","C10.E10"],"selected_label":["C09.E08"]},"B":{"not_reached":["C01.E08","C02.E08","C03.E08","C04.E08","C05.E08","C06.E08","C11.E08","C12.E08","C12.E10","C13.E08","C13.E10","C14.E08","C14.E10","C15.E08","C15.E10","C16.E08","C16.E10","C17.E08","C17.E10","C18.E08"],"alternate_layout":["C01.E10","C02.E10","C03.E10","C04.E10","C05.E10","C06.E10","C11.E10","C18.E10"],"alternate_label":["C07.E08","C08.E08","C10.E08"],"static_enum_under_field_mask":["C07.E10","C08.E10","C09.E10","C10.E10"],"selected_label":["C09.E08"]}}
  "Q47": {"A":{"not_reached":["C01.E08","C02.E08","C03.E08","C04.E08","C05.E08","C06.E08","C11.E08","C12.E08","C12.E10","C13.E08","C13.E10","C14.E08","C14.E10","C15.E08","C15.E10","C16.E08","C16.E10","C17.E08","C17.E10","C18.E08"],"alternate_layout":["C01.E10","C02.E10","C03.E10","C04.E10","C05.E10","C06.E10","C11.E10","C18.E10"],"alternate_label":["C07.E08","C09.E08","C10.E08"],"static_enum_under_field_mask":["C07.E10","C08.E10","C09.E10","C10.E10"],"selected_label":["C08.E08"]},"B":{"not_reached":["C01.E08","C02.E08","C03.E08","C04.E08","C05.E08","C06.E08","C11.E08","C12.E08","C12.E10","C13.E08","C13.E10","C14.E08","C14.E10","C15.E08","C15.E10","C16.E08","C16.E10","C17.E08","C17.E10","C18.E08"],"alternate_layout":["C01.E10","C02.E10","C03.E10","C04.E10","C05.E10","C06.E10","C11.E10","C18.E10"],"alternate_label":["C07.E08","C09.E08","C10.E08"],"static_enum_under_field_mask":["C07.E10","C08.E10","C09.E10","C10.E10"],"selected_label":["C08.E08"]}}
  "Q48": {"A":{"not_reached":["C01.E08","C02.E08","C03.E08","C04.E08","C05.E08","C06.E08","C11.E08","C12.E08","C12.E10","C13.E08","C13.E10","C14.E08","C14.E10","C15.E08","C15.E10","C16.E08","C16.E10","C17.E08","C17.E10","C18.E08"],"alternate_layout":["C01.E10","C02.E10","C03.E10","C04.E10","C05.E10","C06.E10","C11.E10","C18.E10"],"applied_mask":["C07.E08","C07.E10","C08.E08","C08.E10","C09.E08","C09.E10","C10.E08","C10.E10"]},"B":{"not_reached":["C01.E08","C02.E08","C03.E08","C04.E08","C05.E08","C06.E08","C11.E08","C12.E08","C12.E10","C13.E08","C13.E10","C14.E08","C14.E10","C15.E08","C15.E10","C16.E08","C16.E10","C17.E08","C17.E10","C18.E08"],"alternate_layout":["C01.E10","C02.E10","C03.E10","C04.E10","C05.E10","C06.E10","C11.E10","C18.E10"],"applied_mask":["C07.E08","C07.E10","C08.E08","C08.E10","C09.E08","C09.E10","C10.E08","C10.E10"]}}
  "Q49": {"A":{"not_reached":["C01.E08","C02.E08","C03.E08","C04.E08","C05.E08","C06.E08","C11.E08","C12.E08","C12.E10","C13.E08","C13.E10","C14.E08","C14.E10","C15.E08","C15.E10","C16.E08","C16.E10","C17.E08","C17.E10","C18.E08"],"alternate_layout":["C01.E10","C02.E10","C03.E10","C04.E10","C05.E10","C06.E10","C11.E10","C18.E10"],"applied_mask":["C07.E08","C07.E10","C08.E08","C08.E10","C09.E08","C09.E10","C10.E08","C10.E10"]},"B":{"not_reached":["C01.E08","C02.E08","C03.E08","C04.E08","C05.E08","C06.E08","C11.E08","C12.E08","C12.E10","C13.E08","C13.E10","C14.E08","C14.E10","C15.E08","C15.E10","C16.E08","C16.E10","C17.E08","C17.E10","C18.E08"],"alternate_layout":["C01.E10","C02.E10","C03.E10","C04.E10","C05.E10","C06.E10","C11.E10","C18.E10"],"applied_mask":["C07.E08","C07.E10","C08.E08","C08.E10","C09.E08","C09.E10","C10.E08","C10.E10"]}}
  "Q50": {"A":{"not_reached":["C01.E08","C02.E08","C03.E08","C04.E08","C05.E08","C06.E08","C11.E08","C12.E08","C12.E10","C13.E08","C13.E10","C14.E08","C14.E10","C15.E08","C15.E10","C16.E08","C16.E10","C17.E08","C17.E10","C18.E08"],"alternate_layout":["C01.E10","C02.E10","C03.E10","C04.E10","C05.E10","C06.E10","C11.E10","C18.E10"],"applied_mask":["C07.E08","C07.E10","C08.E08","C08.E10","C09.E08","C09.E10","C10.E08","C10.E10"]},"B":{"not_reached":["C01.E08","C02.E08","C03.E08","C04.E08","C05.E08","C06.E08","C11.E08","C12.E08","C12.E10","C13.E08","C13.E10","C14.E08","C14.E10","C15.E08","C15.E10","C16.E08","C16.E10","C17.E08","C17.E10","C18.E08"],"alternate_layout":["C01.E10","C02.E10","C03.E10","C04.E10","C05.E10","C06.E10","C11.E10","C18.E10"],"applied_mask":["C07.E08","C07.E10","C08.E08","C08.E10","C09.E08","C09.E10","C10.E08","C10.E10"]}}
  "Q51": {"A":{"not_reached":["C01.E09","C02.E09","C03.E09","C04.E09","C05.E09","C06.E09","C07.E09","C08.E09","C09.E09","C10.E09","C12.E09","C12.E10","C13.E09","C13.E10","C14.E09","C14.E10","C15.E09","C15.E10","C16.E09","C16.E10","C17.E09","C17.E10","C18.E09"],"alternate_layout":["C01.E10","C02.E10","C03.E10","C04.E10","C05.E10","C06.E10","C07.E10","C08.E10","C09.E10","C10.E10","C18.E10"],"applied_mask":["C11.E09","C11.E10"]},"B":{"not_reached":["C01.E09","C02.E09","C03.E09","C04.E09","C05.E09","C06.E09","C07.E09","C08.E09","C09.E09","C10.E09","C12.E09","C12.E10","C13.E09","C13.E10","C14.E09","C14.E10","C15.E09","C15.E10","C16.E09","C16.E10","C17.E09","C17.E10","C18.E09"],"alternate_layout":["C01.E10","C02.E10","C03.E10","C04.E10","C05.E10","C06.E10","C07.E10","C08.E10","C09.E10","C10.E10","C18.E10"],"applied_mask":["C11.E09","C11.E10"]}}
  "Q52": {"A":{"not_reached":["C01.E09","C02.E09","C03.E09","C04.E09","C05.E09","C06.E09","C07.E09","C08.E09","C09.E09","C10.E09","C12.E09","C12.E10","C13.E09","C13.E10","C14.E09","C14.E10","C15.E09","C15.E10","C16.E09","C16.E10","C17.E09","C17.E10","C18.E09"],"alternate_layout":["C01.E10","C02.E10","C03.E10","C04.E10","C05.E10","C06.E10","C07.E10","C08.E10","C09.E10","C10.E10","C18.E10"],"applied_mask":["C11.E09","C11.E10"]},"B":{"not_reached":["C01.E09","C02.E09","C03.E09","C04.E09","C05.E09","C06.E09","C07.E09","C08.E09","C09.E09","C10.E09","C12.E09","C12.E10","C13.E09","C13.E10","C14.E09","C14.E10","C15.E09","C15.E10","C16.E09","C16.E10","C17.E09","C17.E10","C18.E09"],"alternate_layout":["C01.E10","C02.E10","C03.E10","C04.E10","C05.E10","C06.E10","C07.E10","C08.E10","C09.E10","C10.E10","C18.E10"],"applied_mask":["C11.E09","C11.E10"]}}
  "Q53": {"A":{"not_reached":["C01.E09","C02.E09","C03.E09","C04.E09","C05.E09","C06.E09","C07.E09","C08.E09","C09.E09","C10.E09","C12.E09","C12.E10","C13.E09","C13.E10","C14.E09","C14.E10","C15.E09","C15.E10","C16.E09","C16.E10","C17.E09","C17.E10","C18.E09"],"alternate_layout":["C01.E10","C02.E10","C03.E10","C04.E10","C05.E10","C06.E10","C07.E10","C08.E10","C09.E10","C10.E10","C18.E10"],"applied_mask":["C11.E09","C11.E10"]},"B":{"not_reached":["C01.E09","C02.E09","C03.E09","C04.E09","C05.E09","C06.E09","C07.E09","C08.E09","C09.E09","C10.E09","C12.E09","C12.E10","C13.E09","C13.E10","C14.E09","C14.E10","C15.E09","C15.E10","C16.E09","C16.E10","C17.E09","C17.E10","C18.E09"],"alternate_layout":["C01.E10","C02.E10","C03.E10","C04.E10","C05.E10","C06.E10","C07.E10","C08.E10","C09.E10","C10.E10","C18.E10"],"applied_mask":["C11.E09","C11.E10"]}}
  "O01": {"A":{"ordinary_type_context":["C01.E02","C02.E02","C03.E02","C04.E02","C05.E02","C06.E02","C07.E02","C08.E02","C09.E02","C10.E02","C11.E02","C12.E02","C13.E02","C14.E02","C15.E02","C16.E02","C17.E02","C18.E02"]},"B":{"ordinary_type_context":["C01.E02","C02.E02","C03.E02","C04.E02","C05.E02","C06.E02","C07.E02","C08.E02","C09.E02","C10.E02","C11.E02","C12.E02","C13.E02","C14.E02","C15.E02","C16.E02","C17.E02","C18.E02"]}}
  "O02": {"A":{"ordinary_comment_context":["C01.E02","C02.E02","C03.E02","C04.E02","C05.E02","C06.E02","C07.E02","C08.E02","C09.E02","C10.E02","C11.E02","C12.E02","C13.E02","C14.E02","C15.E02","C16.E02","C17.E02","C18.E02"]},"B":{"ordinary_comment_context":["C01.E02","C02.E02","C03.E02","C04.E02","C05.E02","C06.E02","C07.E02","C08.E02","C09.E02","C10.E02","C11.E02","C12.E02","C13.E02","C14.E02","C15.E02","C16.E02","C17.E02","C18.E02"]}}
  "O03": {"A":{"ordinary_selected_layout":["C01.E05","C02.E05"],"ordinary_other_layout":["C03.E05","C04.E05","C05.E05","C06.E05","C07.E05","C08.E05","C09.E05","C10.E05","C11.E05","C12.E05","C13.E05","C14.E05","C15.E05","C16.E05","C17.E05","C18.E05"]},"B":{"ordinary_selected_layout":["C01.E05","C02.E05"],"ordinary_other_layout":["C03.E05","C04.E05","C05.E05","C06.E05","C07.E05","C08.E05","C09.E05","C10.E05","C11.E05","C12.E05","C13.E05","C14.E05","C15.E05","C16.E05","C17.E05","C18.E05"]}}
  "O04": {"A":{"ordinary_other_layout":["C01.E05","C02.E05","C07.E05","C08.E05","C09.E05","C10.E05","C11.E05","C12.E05","C13.E05","C14.E05","C15.E05","C16.E05","C17.E05"],"ordinary_selected_layout":["C03.E05","C04.E05","C05.E05","C06.E05","C18.E05"]},"B":{"ordinary_other_layout":["C01.E05","C02.E05","C07.E05","C08.E05","C09.E05","C10.E05","C11.E05","C12.E05","C13.E05","C14.E05","C15.E05","C16.E05","C17.E05"],"ordinary_selected_layout":["C03.E05","C04.E05","C05.E05","C06.E05","C18.E05"]}}
  "O05": {"A":{"ordinary_other_layout":["C01.E05","C02.E05","C03.E05","C04.E05","C05.E05","C06.E05","C11.E05","C12.E05","C13.E05","C14.E05","C15.E05","C16.E05","C17.E05","C18.E05"],"ordinary_selected_layout":["C07.E05","C08.E05","C09.E05","C10.E05"]},"B":{"ordinary_other_layout":["C01.E05","C02.E05","C03.E05","C04.E05","C05.E05","C06.E05","C11.E05","C12.E05","C13.E05","C14.E05","C15.E05","C16.E05","C17.E05","C18.E05"],"ordinary_selected_layout":["C07.E05","C08.E05","C09.E05","C10.E05"]}}
  "O06": {"A":{"ordinary_other_layout":["C01.E05","C02.E05","C03.E05","C04.E05","C05.E05","C06.E05","C07.E05","C08.E05","C09.E05","C10.E05","C12.E05","C13.E05","C14.E05","C15.E05","C16.E05","C17.E05","C18.E05"],"ordinary_selected_layout":["C11.E05"]},"B":{"ordinary_other_layout":["C01.E05","C02.E05","C03.E05","C04.E05","C05.E05","C06.E05","C07.E05","C08.E05","C09.E05","C10.E05","C12.E05","C13.E05","C14.E05","C15.E05","C16.E05","C17.E05","C18.E05"],"ordinary_selected_layout":["C11.E05"]}}
  "O07": {"A":{"ordinary_origin_comparison":["C15.E05"]},"B":{"ordinary_origin_comparison":["C15.E05"]}}
  "O08": {"A":{},"B":{}}
  "O09": {"A":{},"B":{}}
  "O10": {"A":{},"B":{}}
~~~

## 432 格的原位比较

~~~yaml
paired_cells:
  "C01.E01": {"coord":{"A":{"line":{"lines":[2288,2288],"byte_range":[39546,40171],"five":[625,1,0,0,"8f37f507b51a"]},"payload":{"lines":[2288,2288],"byte_range":[39555,40170],"five":[615,0,0,0,"f8c1019bc5b3"]},"key":"A.cells.C01.E01","value_sha256_short12":"729f76a4bd45"},"B":{"line":{"lines":[2278,2278],"byte_range":[37763,38511],"five":[748,1,0,0,"6dba0d49d4d2"]},"payload":{"lines":[2278,2278],"byte_range":[37776,38509],"five":[733,0,0,0,"ed9b12d1ae08"]},"key":"B.cells.C01.E01","value_sha256_short12":"a1fbfef583dd"}},"value":"V0","output_type":"enum","from_node":"case","to_node":"view","source_access":["obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C01.E02": {"coord":{"A":{"line":{"lines":[2289,2289],"byte_range":[40171,41115],"five":[944,1,0,0,"b69ae5320661"]},"payload":{"lines":[2289,2289],"byte_range":[40180,41114],"five":[934,0,0,0,"96bb8eb0fa31"]},"key":"A.cells.C01.E02","value_sha256_short12":"61fccf49d2e2"},"B":{"line":{"lines":[2299,2299],"byte_range":[51485,52594],"five":[1109,1,0,0,"f87a67577a2c"]},"payload":{"lines":[2299,2299],"byte_range":[51498,52592],"five":[1094,0,0,0,"135b729c4131"]},"key":"B.cells.C01.E02","value_sha256_short12":"6788756fd633"}},"value":1024,"output_type":"unsigned long","from_node":"view","to_node":"word","source_access":["obtained","obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C01.E03": {"coord":{"A":{"line":{"lines":[2290,2290],"byte_range":[41115,41986],"five":[871,1,0,0,"f3202334c520"]},"payload":{"lines":[2290,2290],"byte_range":[41124,41985],"five":[861,0,0,0,"a55a726b04bd"]},"key":"A.cells.C01.E03","value_sha256_short12":"40b0c886472b"},"B":{"line":{"lines":[2320,2320],"byte_range":[71723,72747],"five":[1024,1,0,0,"d501712d9fff"]},"payload":{"lines":[2320,2320],"byte_range":[71736,72745],"five":[1009,0,0,0,"946ab69cb576"]},"key":"B.cells.C01.E03","value_sha256_short12":"61bb1c102581"}},"value":[1024,"IRQ"],"output_type":"tuple","from_node":"word","to_node":"type","source_access":["obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C01.E04": {"coord":{"A":{"line":{"lines":[2291,2291],"byte_range":[41986,42698],"five":[712,1,0,0,"82d59835dcc8"]},"payload":{"lines":[2291,2291],"byte_range":[41995,42697],"five":[702,0,0,0,"300e29bcd389"]},"key":"A.cells.C01.E04","value_sha256_short12":"834d8a9b8b9c"},"B":{"line":{"lines":[2341,2341],"byte_range":[90353,91190],"five":[837,1,0,0,"792bb25975ff"]},"payload":{"lines":[2341,2341],"byte_range":[90366,91188],"five":[822,0,0,0,"336aff42f7d7"]},"key":"B.cells.C01.E04","value_sha256_short12":"3692aa181fed"}},"value":0,"output_type":"unsigned long","from_node":"word","to_node":"octet","source_access":["obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C01.E05": {"coord":{"A":{"line":{"lines":[2292,2292],"byte_range":[42698,44030],"five":[1332,1,0,0,"91b4e385661b"]},"payload":{"lines":[2292,2292],"byte_range":[42707,44029],"five":[1322,0,0,0,"497bfbf9d2de"]},"key":"A.cells.C01.E05","value_sha256_short12":"bdc876b00f74"},"B":{"line":{"lines":[2362,2362],"byte_range":[105710,107279],"five":[1569,1,0,0,"6eb31803b044"]},"payload":{"lines":[2362,2362],"byte_range":[105723,107277],"five":[1554,0,0,0,"6adb29b2060d"]},"key":"B.cells.C01.E05","value_sha256_short12":"af88211a6f74"}},"value":"IRQ","output_type":"enum","from_node":"type","to_node":"layout","source_access":["obtained","obtained","obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C01.E06": {"coord":{"A":{"line":{"lines":[2293,2293],"byte_range":[44030,45272],"five":[1242,1,0,0,"f713b5cf2137"]},"payload":{"lines":[2293,2293],"byte_range":[44039,45271],"five":[1232,0,0,0,"dcfed7dd79b4"]},"key":"A.cells.C01.E06","value_sha256_short12":"3c88617f84ff"},"B":{"line":{"lines":[2383,2383],"byte_range":[134474,135931],"five":[1457,1,0,0,"14ac6932b65a"]},"payload":{"lines":[2383,2383],"byte_range":[134487,135929],"five":[1442,0,0,0,"74a2e97a8f07"]},"key":"B.cells.C01.E06","value_sha256_short12":"cd7c47485a4a"}},"value":[false,false,false,false,false,false,false],"output_type":"tuple","from_node":"layout","to_node":"irq","source_access":["obtained","obtained","obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C01.E07": {"coord":{"A":{"line":{"lines":[2294,2294],"byte_range":[45272,46605],"five":[1333,1,0,0,"aab5d9e171b1"]},"payload":{"lines":[2294,2294],"byte_range":[45281,46604],"five":[1323,0,0,0,"fb175b7fcc31"]},"key":"A.cells.C01.E07","value_sha256_short12":"533c8e76227a"},"B":{"line":{"lines":[2404,2404],"byte_range":[160384,161954],"five":[1570,1,0,0,"f49f7ddbb5bb"]},"payload":{"lines":[2404,2404],"byte_range":[160397,161952],"five":[1555,0,0,0,"2bb5c60fac66"]},"key":"B.cells.C01.E07","value_sha256_short12":"39d090ecdac3"}},"value":null,"output_type":"null","from_node":"layout","to_node":"dma","source_access":["obtained","guard_failed","unvisited"],"first_cause":{"kind":"guard_mismatch","root":"A.cells.C01.E07.layout_matches","via":[],"actual":"IRQ","allowed":["DMA"]},"count":0,"payload_match":true}
  "C01.E08": {"coord":{"A":{"line":{"lines":[2295,2295],"byte_range":[46605,47900],"five":[1295,1,0,0,"7bf72ed9e9c4"]},"payload":{"lines":[2295,2295],"byte_range":[46614,47899],"five":[1285,0,0,0,"3ee974da6968"]},"key":"A.cells.C01.E08","value_sha256_short12":"90d5b5c9f016"},"B":{"line":{"lines":[2425,2425],"byte_range":[189747,191275],"five":[1528,1,0,0,"86f43fc08832"]},"payload":{"lines":[2425,2425],"byte_range":[189760,191273],"five":[1513,0,0,0,"3f1ad8c0e1e3"]},"key":"B.cells.C01.E08","value_sha256_short12":"4292b35fb309"}},"value":null,"output_type":"null","from_node":"layout","to_node":"memory","source_access":["obtained","guard_failed","unvisited"],"first_cause":{"kind":"guard_mismatch","root":"A.cells.C01.E08.layout_matches","via":[],"actual":"IRQ","allowed":["MEM"]},"count":0,"payload_match":true}
  "C01.E09": {"coord":{"A":{"line":{"lines":[2296,2296],"byte_range":[47900,49005],"five":[1105,1,0,0,"bd17db0c00e6"]},"payload":{"lines":[2296,2296],"byte_range":[47909,49004],"five":[1095,0,0,0,"5550fd52e670"]},"key":"A.cells.C01.E09","value_sha256_short12":"db12875fa32e"},"B":{"line":{"lines":[2446,2446],"byte_range":[218051,219357],"five":[1306,1,0,0,"f1e234fa2d73"]},"payload":{"lines":[2446,2446],"byte_range":[218064,219355],"five":[1291,0,0,0,"20a03ac7cb63"]},"key":"B.cells.C01.E09","value_sha256_short12":"dbc1fba6728d"}},"value":null,"output_type":"null","from_node":"layout","to_node":"io","source_access":["obtained","guard_failed","unvisited"],"first_cause":{"kind":"guard_mismatch","root":"A.cells.C01.E09.layout_matches","via":[],"actual":"IRQ","allowed":["IO"]},"count":0,"payload_match":true}
  "C01.E10": {"coord":{"A":{"line":{"lines":[2297,2297],"byte_range":[49005,50859],"five":[1854,1,0,0,"99c40a6b054c"]},"payload":{"lines":[2297,2297],"byte_range":[49014,50858],"five":[1844,0,0,0,"7d18467c81cc"]},"key":"A.cells.C01.E10","value_sha256_short12":"5f7da337f4e9"},"B":{"line":{"lines":[2467,2467],"byte_range":[241964,244141],"five":[2177,1,0,0,"9d59aa4771ce"]},"payload":{"lines":[2467,2467],"byte_range":[241977,244139],"five":[2162,0,0,0,"c107d4e1b393"]},"key":"B.cells.C01.E10","value_sha256_short12":"ee0785dd57ef"}},"value":0,"output_type":"unsigned long","from_node":"layout","to_node":"residual","source_access":["obtained","obtained","obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C01.E11": {"coord":{"A":{"line":{"lines":[2298,2298],"byte_range":[50859,51724],"five":[865,1,0,0,"dd9a0c03e726"]},"payload":{"lines":[2298,2298],"byte_range":[50868,51723],"five":[855,0,0,0,"5768c7583e2b"]},"key":"A.cells.C01.E11","value_sha256_short12":"4853f5a3fe27"},"B":{"line":{"lines":[2488,2488],"byte_range":[281681,282691],"five":[1010,1,0,0,"a66f0d94743f"]},"payload":{"lines":[2488,2488],"byte_range":[281694,282689],"five":[995,0,0,0,"56e72b1295e1"]},"key":"B.cells.C01.E11","value_sha256_short12":"5f12c45f3918"}},"value":[false,false,false,false,false,false],"output_type":"tuple","from_node":"word","to_node":"generic","source_access":["obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C01.E12": {"coord":{"A":{"line":{"lines":[2299,2299],"byte_range":[51724,53635],"five":[1911,1,0,0,"6a769d3acd1c"]},"payload":{"lines":[2299,2299],"byte_range":[51733,53634],"five":[1901,0,0,0,"a1b479dd3f8a"]},"key":"A.cells.C01.E12","value_sha256_short12":"e90ddc874e54"},"B":{"line":{"lines":[2509,2509],"byte_range":[300066,302310],"five":[2244,1,0,0,"fa3f25e0670c"]},"payload":{"lines":[2509,2509],"byte_range":[300079,302308],"five":[2229,0,0,0,"661a9e02f289"]},"key":"B.cells.C01.E12","value_sha256_short12":"2f45a15e1e67"}},"value":"NOT_MEM","output_type":"enum","from_node":"type","to_node":"ram","source_access":["obtained","guard_failed","unvisited","unvisited","unvisited","unvisited"],"first_cause":null,"count":1,"payload_match":true}
  "C02.E01": {"coord":{"A":{"line":{"lines":[2301,2301],"byte_range":[53642,54267],"five":[625,1,0,0,"9d5e64b85780"]},"payload":{"lines":[2301,2301],"byte_range":[53651,54266],"five":[615,0,0,0,"bb4cc911a1f7"]},"key":"A.cells.C02.E01","value_sha256_short12":"0fc902f9176b"},"B":{"line":{"lines":[2279,2279],"byte_range":[38511,39259],"five":[748,1,0,0,"b5fe09c94461"]},"payload":{"lines":[2279,2279],"byte_range":[38524,39257],"five":[733,0,0,0,"e1c62e2a134b"]},"key":"B.cells.C02.E01","value_sha256_short12":"3261c4bc88c3"}},"value":"V1","output_type":"enum","from_node":"case","to_node":"view","source_access":["obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C02.E02": {"coord":{"A":{"line":{"lines":[2302,2302],"byte_range":[54267,55229],"five":[962,1,0,0,"0b50e44aa919"]},"payload":{"lines":[2302,2302],"byte_range":[54276,55228],"five":[952,0,0,0,"12dd93290ec5"]},"key":"A.cells.C02.E02","value_sha256_short12":"daea0ae1ab21"},"B":{"line":{"lines":[2300,2300],"byte_range":[52594,53721],"five":[1127,1,0,0,"9832e05873f2"]},"payload":{"lines":[2300,2300],"byte_range":[52607,53719],"five":[1112,0,0,0,"3fe8d35aae65"]},"key":"B.cells.C02.E02","value_sha256_short12":"d8063ea7efd0"}},"value":2147484837,"output_type":"unsigned long","from_node":"view","to_node":"word","source_access":["obtained","obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C02.E03": {"coord":{"A":{"line":{"lines":[2303,2303],"byte_range":[55229,56106],"five":[877,1,0,0,"6ee03562c9ba"]},"payload":{"lines":[2303,2303],"byte_range":[55238,56105],"five":[867,0,0,0,"47f7dfdbd0e9"]},"key":"A.cells.C02.E03","value_sha256_short12":"d54912207da8"},"B":{"line":{"lines":[2321,2321],"byte_range":[72747,73777],"five":[1030,1,0,0,"1c8adbcae96b"]},"payload":{"lines":[2321,2321],"byte_range":[72760,73775],"five":[1015,0,0,0,"028576a88709"]},"key":"B.cells.C02.E03","value_sha256_short12":"a75c8cde7978"}},"value":[1024,"IRQ"],"output_type":"tuple","from_node":"word","to_node":"type","source_access":["obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C02.E04": {"coord":{"A":{"line":{"lines":[2304,2304],"byte_range":[56106,56828],"five":[722,1,0,0,"b472316f98cb"]},"payload":{"lines":[2304,2304],"byte_range":[56115,56827],"five":[712,0,0,0,"3db0c59a2bd5"]},"key":"A.cells.C02.E04","value_sha256_short12":"c3dac2ba736a"},"B":{"line":{"lines":[2342,2342],"byte_range":[91190,92037],"five":[847,1,0,0,"38704aee53f6"]},"payload":{"lines":[2342,2342],"byte_range":[91203,92035],"five":[832,0,0,0,"4e703bbb606d"]},"key":"B.cells.C02.E04","value_sha256_short12":"215042f20abb"}},"value":165,"output_type":"unsigned long","from_node":"word","to_node":"octet","source_access":["obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C02.E05": {"coord":{"A":{"line":{"lines":[2305,2305],"byte_range":[56828,58160],"five":[1332,1,0,0,"280f17132084"]},"payload":{"lines":[2305,2305],"byte_range":[56837,58159],"five":[1322,0,0,0,"8e20b0a1a34c"]},"key":"A.cells.C02.E05","value_sha256_short12":"816cf4ed59e2"},"B":{"line":{"lines":[2363,2363],"byte_range":[107279,108848],"five":[1569,1,0,0,"456091eec7dd"]},"payload":{"lines":[2363,2363],"byte_range":[107292,108846],"five":[1554,0,0,0,"51618ffe4535"]},"key":"B.cells.C02.E05","value_sha256_short12":"18bb2d0ed814"}},"value":"IRQ","output_type":"enum","from_node":"type","to_node":"layout","source_access":["obtained","obtained","obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C02.E06": {"coord":{"A":{"line":{"lines":[2306,2306],"byte_range":[58160,59398],"five":[1238,1,0,0,"228852fdfc31"]},"payload":{"lines":[2306,2306],"byte_range":[58169,59397],"five":[1228,0,0,0,"0cc31b19808f"]},"key":"A.cells.C02.E06","value_sha256_short12":"29398fd97970"},"B":{"line":{"lines":[2384,2384],"byte_range":[135931,137384],"five":[1453,1,0,0,"b0ff71ab73ac"]},"payload":{"lines":[2384,2384],"byte_range":[135944,137382],"five":[1438,0,0,0,"c876978a8783"]},"key":"B.cells.C02.E06","value_sha256_short12":"464bbf84a32d"}},"value":[true,false,true,false,false,true,false],"output_type":"tuple","from_node":"layout","to_node":"irq","source_access":["obtained","obtained","obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C02.E07": {"coord":{"A":{"line":{"lines":[2307,2307],"byte_range":[59398,60731],"five":[1333,1,0,0,"676e77924cdd"]},"payload":{"lines":[2307,2307],"byte_range":[59407,60730],"five":[1323,0,0,0,"1e2891087416"]},"key":"A.cells.C02.E07","value_sha256_short12":"dd020416fa56"},"B":{"line":{"lines":[2405,2405],"byte_range":[161954,163524],"five":[1570,1,0,0,"b8c88bea6469"]},"payload":{"lines":[2405,2405],"byte_range":[161967,163522],"five":[1555,0,0,0,"c50d4305be40"]},"key":"B.cells.C02.E07","value_sha256_short12":"2d0fd2f6e4c5"}},"value":null,"output_type":"null","from_node":"layout","to_node":"dma","source_access":["obtained","guard_failed","unvisited"],"first_cause":{"kind":"guard_mismatch","root":"A.cells.C02.E07.layout_matches","via":[],"actual":"IRQ","allowed":["DMA"]},"count":0,"payload_match":true}
  "C02.E08": {"coord":{"A":{"line":{"lines":[2308,2308],"byte_range":[60731,62026],"five":[1295,1,0,0,"bdd98eaadbc6"]},"payload":{"lines":[2308,2308],"byte_range":[60740,62025],"five":[1285,0,0,0,"3c83cedcb3f9"]},"key":"A.cells.C02.E08","value_sha256_short12":"24c7ff6fcaf0"},"B":{"line":{"lines":[2426,2426],"byte_range":[191275,192803],"five":[1528,1,0,0,"0b7901614591"]},"payload":{"lines":[2426,2426],"byte_range":[191288,192801],"five":[1513,0,0,0,"d731975a42b9"]},"key":"B.cells.C02.E08","value_sha256_short12":"40b46ccd6b65"}},"value":null,"output_type":"null","from_node":"layout","to_node":"memory","source_access":["obtained","guard_failed","unvisited"],"first_cause":{"kind":"guard_mismatch","root":"A.cells.C02.E08.layout_matches","via":[],"actual":"IRQ","allowed":["MEM"]},"count":0,"payload_match":true}
  "C02.E09": {"coord":{"A":{"line":{"lines":[2309,2309],"byte_range":[62026,63131],"five":[1105,1,0,0,"02042bf4b62e"]},"payload":{"lines":[2309,2309],"byte_range":[62035,63130],"five":[1095,0,0,0,"06ba79908352"]},"key":"A.cells.C02.E09","value_sha256_short12":"1f19871525b0"},"B":{"line":{"lines":[2447,2447],"byte_range":[219357,220663],"five":[1306,1,0,0,"7395075e91d1"]},"payload":{"lines":[2447,2447],"byte_range":[219370,220661],"five":[1291,0,0,0,"69def64ccd20"]},"key":"B.cells.C02.E09","value_sha256_short12":"0d526944c18c"}},"value":null,"output_type":"null","from_node":"layout","to_node":"io","source_access":["obtained","guard_failed","unvisited"],"first_cause":{"kind":"guard_mismatch","root":"A.cells.C02.E09.layout_matches","via":[],"actual":"IRQ","allowed":["IO"]},"count":0,"payload_match":true}
  "C02.E10": {"coord":{"A":{"line":{"lines":[2310,2310],"byte_range":[63131,64991],"five":[1860,1,0,0,"0eb3dbd7041a"]},"payload":{"lines":[2310,2310],"byte_range":[63140,64990],"five":[1850,0,0,0,"d5de730d20f3"]},"key":"A.cells.C02.E10","value_sha256_short12":"db3de8af80d0"},"B":{"line":{"lines":[2468,2468],"byte_range":[244141,246324],"five":[2183,1,0,0,"ce302eadbe3f"]},"payload":{"lines":[2468,2468],"byte_range":[244154,246322],"five":[2168,0,0,0,"89261b913aee"]},"key":"B.cells.C02.E10","value_sha256_short12":"b090b0921cc2"}},"value":128,"output_type":"unsigned long","from_node":"layout","to_node":"residual","source_access":["obtained","obtained","obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C02.E11": {"coord":{"A":{"line":{"lines":[2311,2311],"byte_range":[64991,65860],"five":[869,1,0,0,"cc8cb38c357f"]},"payload":{"lines":[2311,2311],"byte_range":[65000,65859],"five":[859,0,0,0,"9bf9d35f476c"]},"key":"A.cells.C02.E11","value_sha256_short12":"d1b3990d7acc"},"B":{"line":{"lines":[2489,2489],"byte_range":[282691,283705],"five":[1014,1,0,0,"18dea6a68991"]},"payload":{"lines":[2489,2489],"byte_range":[282704,283703],"five":[999,0,0,0,"982610045339"]},"key":"B.cells.C02.E11","value_sha256_short12":"b7764d31f3b2"}},"value":[false,false,false,false,false,true],"output_type":"tuple","from_node":"word","to_node":"generic","source_access":["obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C02.E12": {"coord":{"A":{"line":{"lines":[2312,2312],"byte_range":[65860,67771],"five":[1911,1,0,0,"df85226ef963"]},"payload":{"lines":[2312,2312],"byte_range":[65869,67770],"five":[1901,0,0,0,"1591409b0f58"]},"key":"A.cells.C02.E12","value_sha256_short12":"cd5235f292b6"},"B":{"line":{"lines":[2510,2510],"byte_range":[302310,304554],"five":[2244,1,0,0,"0f80f113f74d"]},"payload":{"lines":[2510,2510],"byte_range":[302323,304552],"five":[2229,0,0,0,"a7a9f0e5defd"]},"key":"B.cells.C02.E12","value_sha256_short12":"2fe07d55f9c0"}},"value":"NOT_MEM","output_type":"enum","from_node":"type","to_node":"ram","source_access":["obtained","guard_failed","unvisited","unvisited","unvisited","unvisited"],"first_cause":null,"count":1,"payload_match":true}
  "C03.E01": {"coord":{"A":{"line":{"lines":[2314,2314],"byte_range":[67778,68403],"five":[625,1,0,0,"d9d4f5a6453f"]},"payload":{"lines":[2314,2314],"byte_range":[67787,68402],"five":[615,0,0,0,"5d8037571f09"]},"key":"A.cells.C03.E01","value_sha256_short12":"d30313224ed1"},"B":{"line":{"lines":[2280,2280],"byte_range":[39259,40007],"five":[748,1,0,0,"3ecb8ad31eaf"]},"payload":{"lines":[2280,2280],"byte_range":[39272,40005],"five":[733,0,0,0,"f1e30b8bfea6"]},"key":"B.cells.C03.E01","value_sha256_short12":"559fb334e7a5"}},"value":"V0","output_type":"enum","from_node":"case","to_node":"view","source_access":["obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C03.E02": {"coord":{"A":{"line":{"lines":[2315,2315],"byte_range":[68403,69347],"five":[944,1,0,0,"ac94185f3d25"]},"payload":{"lines":[2315,2315],"byte_range":[68412,69346],"five":[934,0,0,0,"3fc67e5b3be0"]},"key":"A.cells.C03.E02","value_sha256_short12":"80f1bce89ea8"},"B":{"line":{"lines":[2301,2301],"byte_range":[53721,54830],"five":[1109,1,0,0,"41d5a23a38e5"]},"payload":{"lines":[2301,2301],"byte_range":[53734,54828],"five":[1094,0,0,0,"56eb3d436b82"]},"key":"B.cells.C03.E02","value_sha256_short12":"a2aa9fe56e6a"}},"value":2048,"output_type":"unsigned long","from_node":"view","to_node":"word","source_access":["obtained","obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C03.E03": {"coord":{"A":{"line":{"lines":[2316,2316],"byte_range":[69347,70218],"five":[871,1,0,0,"60aed72186df"]},"payload":{"lines":[2316,2316],"byte_range":[69356,70217],"five":[861,0,0,0,"1a4657a7cca7"]},"key":"A.cells.C03.E03","value_sha256_short12":"5e81043ffe69"},"B":{"line":{"lines":[2322,2322],"byte_range":[73777,74801],"five":[1024,1,0,0,"ea470ac7656f"]},"payload":{"lines":[2322,2322],"byte_range":[73790,74799],"five":[1009,0,0,0,"15271c33f9a7"]},"key":"B.cells.C03.E03","value_sha256_short12":"5baaf38fcd63"}},"value":[2048,"DMA"],"output_type":"tuple","from_node":"word","to_node":"type","source_access":["obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C03.E04": {"coord":{"A":{"line":{"lines":[2317,2317],"byte_range":[70218,70930],"five":[712,1,0,0,"e43440a58dfc"]},"payload":{"lines":[2317,2317],"byte_range":[70227,70929],"five":[702,0,0,0,"f5e62cc75662"]},"key":"A.cells.C03.E04","value_sha256_short12":"f3f34686374b"},"B":{"line":{"lines":[2343,2343],"byte_range":[92037,92874],"five":[837,1,0,0,"2a4a4d92e06c"]},"payload":{"lines":[2343,2343],"byte_range":[92050,92872],"five":[822,0,0,0,"54a0d7ed0d41"]},"key":"B.cells.C03.E04","value_sha256_short12":"52a856aa7af6"}},"value":0,"output_type":"unsigned long","from_node":"word","to_node":"octet","source_access":["obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C03.E05": {"coord":{"A":{"line":{"lines":[2318,2318],"byte_range":[70930,72262],"five":[1332,1,0,0,"0da3e999abcc"]},"payload":{"lines":[2318,2318],"byte_range":[70939,72261],"five":[1322,0,0,0,"44f94ff779c8"]},"key":"A.cells.C03.E05","value_sha256_short12":"2f1d60f0cba0"},"B":{"line":{"lines":[2364,2364],"byte_range":[108848,110417],"five":[1569,1,0,0,"91dea26c2cf3"]},"payload":{"lines":[2364,2364],"byte_range":[108861,110415],"five":[1554,0,0,0,"87b346975f65"]},"key":"B.cells.C03.E05","value_sha256_short12":"94bba806e003"}},"value":"DMA","output_type":"enum","from_node":"type","to_node":"layout","source_access":["obtained","obtained","obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C03.E06": {"coord":{"A":{"line":{"lines":[2319,2319],"byte_range":[72262,73450],"five":[1188,1,0,0,"e85c0ec4956f"]},"payload":{"lines":[2319,2319],"byte_range":[72271,73449],"five":[1178,0,0,0,"9132240ab04b"]},"key":"A.cells.C03.E06","value_sha256_short12":"26224fca81ae"},"B":{"line":{"lines":[2385,2385],"byte_range":[137384,138789],"five":[1405,1,0,0,"1bd91af857c2"]},"payload":{"lines":[2385,2385],"byte_range":[137397,138787],"five":[1390,0,0,0,"202fa97e9d0b"]},"key":"B.cells.C03.E06","value_sha256_short12":"58d6df6a5ff0"}},"value":null,"output_type":"null","from_node":"layout","to_node":"irq","source_access":["obtained","guard_failed","unvisited"],"first_cause":{"kind":"guard_mismatch","root":"A.cells.C03.E06.layout_matches","via":[],"actual":"DMA","allowed":["IRQ"]},"count":0,"payload_match":true}
  "C03.E07": {"coord":{"A":{"line":{"lines":[2320,2320],"byte_range":[73450,74900],"five":[1450,1,0,0,"f1ede5d4b88b"]},"payload":{"lines":[2320,2320],"byte_range":[73459,74899],"five":[1440,0,0,0,"a20d81d6e7e7"]},"key":"A.cells.C03.E07","value_sha256_short12":"dac0a2ba5b4a"},"B":{"line":{"lines":[2406,2406],"byte_range":[163524,165217],"five":[1693,1,0,0,"6a6c7bcc97a3"]},"payload":{"lines":[2406,2406],"byte_range":[163537,165215],"five":[1678,0,0,0,"bf8b66ba9076"]},"key":"B.cells.C03.E07","value_sha256_short12":"c100f1e43e83"}},"value":[0,"8",0,"COMPATIBLE",false,false,false],"output_type":"tuple","from_node":"layout","to_node":"dma","source_access":["obtained","obtained","obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C03.E08": {"coord":{"A":{"line":{"lines":[2321,2321],"byte_range":[74900,76195],"five":[1295,1,0,0,"cff102a8d163"]},"payload":{"lines":[2321,2321],"byte_range":[74909,76194],"five":[1285,0,0,0,"ceb76bb2a200"]},"key":"A.cells.C03.E08","value_sha256_short12":"043420f953ea"},"B":{"line":{"lines":[2427,2427],"byte_range":[192803,194331],"five":[1528,1,0,0,"9cef514f8445"]},"payload":{"lines":[2427,2427],"byte_range":[192816,194329],"five":[1513,0,0,0,"a05926e1ef08"]},"key":"B.cells.C03.E08","value_sha256_short12":"a3b330c38980"}},"value":null,"output_type":"null","from_node":"layout","to_node":"memory","source_access":["obtained","guard_failed","unvisited"],"first_cause":{"kind":"guard_mismatch","root":"A.cells.C03.E08.layout_matches","via":[],"actual":"DMA","allowed":["MEM"]},"count":0,"payload_match":true}
  "C03.E09": {"coord":{"A":{"line":{"lines":[2322,2322],"byte_range":[76195,77300],"five":[1105,1,0,0,"fa32d26e72bd"]},"payload":{"lines":[2322,2322],"byte_range":[76204,77299],"five":[1095,0,0,0,"4b6ab7a42e7e"]},"key":"A.cells.C03.E09","value_sha256_short12":"957c165a9d57"},"B":{"line":{"lines":[2448,2448],"byte_range":[220663,221969],"five":[1306,1,0,0,"0275d0786109"]},"payload":{"lines":[2448,2448],"byte_range":[220676,221967],"five":[1291,0,0,0,"be49271d65f8"]},"key":"B.cells.C03.E09","value_sha256_short12":"2681d97135f2"}},"value":null,"output_type":"null","from_node":"layout","to_node":"io","source_access":["obtained","guard_failed","unvisited"],"first_cause":{"kind":"guard_mismatch","root":"A.cells.C03.E09.layout_matches","via":[],"actual":"DMA","allowed":["IO"]},"count":0,"payload_match":true}
  "C03.E10": {"coord":{"A":{"line":{"lines":[2323,2323],"byte_range":[77300,79246],"five":[1946,1,0,0,"0e0c22e41b91"]},"payload":{"lines":[2323,2323],"byte_range":[77309,79245],"five":[1936,0,0,0,"57999349bed3"]},"key":"A.cells.C03.E10","value_sha256_short12":"4b803b417541"},"B":{"line":{"lines":[2469,2469],"byte_range":[246324,248593],"five":[2269,1,0,0,"fb018e241a80"]},"payload":{"lines":[2469,2469],"byte_range":[246337,248591],"five":[2254,0,0,0,"ccfaec368d8d"]},"key":"B.cells.C03.E10","value_sha256_short12":"b1f3313b46e4"}},"value":0,"output_type":"unsigned long","from_node":"layout","to_node":"residual","source_access":["obtained","obtained","obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C03.E11": {"coord":{"A":{"line":{"lines":[2324,2324],"byte_range":[79246,80111],"five":[865,1,0,0,"00b6d10db125"]},"payload":{"lines":[2324,2324],"byte_range":[79255,80110],"five":[855,0,0,0,"434c84a09c21"]},"key":"A.cells.C03.E11","value_sha256_short12":"ff096a9c1994"},"B":{"line":{"lines":[2490,2490],"byte_range":[283705,284715],"five":[1010,1,0,0,"c02a62d6b80a"]},"payload":{"lines":[2490,2490],"byte_range":[283718,284713],"five":[995,0,0,0,"971ed5b9a2b7"]},"key":"B.cells.C03.E11","value_sha256_short12":"6c7fd529be6d"}},"value":[false,false,false,false,false,false],"output_type":"tuple","from_node":"word","to_node":"generic","source_access":["obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C03.E12": {"coord":{"A":{"line":{"lines":[2325,2325],"byte_range":[80111,82022],"five":[1911,1,0,0,"6e14943dccee"]},"payload":{"lines":[2325,2325],"byte_range":[80120,82021],"five":[1901,0,0,0,"f2278b8751b2"]},"key":"A.cells.C03.E12","value_sha256_short12":"a69122569c1f"},"B":{"line":{"lines":[2511,2511],"byte_range":[304554,306798],"five":[2244,1,0,0,"b615965356fc"]},"payload":{"lines":[2511,2511],"byte_range":[304567,306796],"five":[2229,0,0,0,"29cda295d9b5"]},"key":"B.cells.C03.E12","value_sha256_short12":"c4fb36acb084"}},"value":"NOT_MEM","output_type":"enum","from_node":"type","to_node":"ram","source_access":["obtained","guard_failed","unvisited","unvisited","unvisited","unvisited"],"first_cause":null,"count":1,"payload_match":true}
  "C04.E01": {"coord":{"A":{"line":{"lines":[2327,2327],"byte_range":[82029,82654],"five":[625,1,0,0,"b2a918a2ef1e"]},"payload":{"lines":[2327,2327],"byte_range":[82038,82653],"five":[615,0,0,0,"bfa5dacdb842"]},"key":"A.cells.C04.E01","value_sha256_short12":"00476de3f7a1"},"B":{"line":{"lines":[2281,2281],"byte_range":[40007,40755],"five":[748,1,0,0,"526c069779c6"]},"payload":{"lines":[2281,2281],"byte_range":[40020,40753],"five":[733,0,0,0,"5f9cf93c9345"]},"key":"B.cells.C04.E01","value_sha256_short12":"ab790be1efb3"}},"value":"V1","output_type":"enum","from_node":"case","to_node":"view","source_access":["obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C04.E02": {"coord":{"A":{"line":{"lines":[2328,2328],"byte_range":[82654,83613],"five":[959,1,0,0,"908a93913acc"]},"payload":{"lines":[2328,2328],"byte_range":[82663,83612],"five":[949,0,0,0,"d35fdefc01f8"]},"key":"A.cells.C04.E02","value_sha256_short12":"dc3e143103a8"},"B":{"line":{"lines":[2302,2302],"byte_range":[54830,55954],"five":[1124,1,0,0,"a6762eec0ab3"]},"payload":{"lines":[2302,2302],"byte_range":[54843,55952],"five":[1109,0,0,0,"36e562efedf1"]},"key":"B.cells.C04.E02","value_sha256_short12":"de1898b13bc6"}},"value":268437709,"output_type":"unsigned long","from_node":"view","to_node":"word","source_access":["obtained","obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C04.E03": {"coord":{"A":{"line":{"lines":[2329,2329],"byte_range":[83613,84489],"five":[876,1,0,0,"a44c99988767"]},"payload":{"lines":[2329,2329],"byte_range":[83622,84488],"five":[866,0,0,0,"08798f726988"]},"key":"A.cells.C04.E03","value_sha256_short12":"ef90f7215036"},"B":{"line":{"lines":[2323,2323],"byte_range":[74801,75830],"five":[1029,1,0,0,"5dcc6f520c89"]},"payload":{"lines":[2323,2323],"byte_range":[74814,75828],"five":[1014,0,0,0,"13820ce6316c"]},"key":"B.cells.C04.E03","value_sha256_short12":"c465be1c3a5f"}},"value":[2048,"DMA"],"output_type":"tuple","from_node":"word","to_node":"type","source_access":["obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C04.E04": {"coord":{"A":{"line":{"lines":[2330,2330],"byte_range":[84489,85210],"five":[721,1,0,0,"859d70e84579"]},"payload":{"lines":[2330,2330],"byte_range":[84498,85209],"five":[711,0,0,0,"2d72ad50e945"]},"key":"A.cells.C04.E04","value_sha256_short12":"e76bc3c7f31a"},"B":{"line":{"lines":[2344,2344],"byte_range":[92874,93720],"five":[846,1,0,0,"6a00226c693a"]},"payload":{"lines":[2344,2344],"byte_range":[92887,93718],"five":[831,0,0,0,"4da75ae8f78d"]},"key":"B.cells.C04.E04","value_sha256_short12":"e9907d9bc6f7"}},"value":205,"output_type":"unsigned long","from_node":"word","to_node":"octet","source_access":["obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C04.E05": {"coord":{"A":{"line":{"lines":[2331,2331],"byte_range":[85210,86542],"five":[1332,1,0,0,"70dd38e6bb3e"]},"payload":{"lines":[2331,2331],"byte_range":[85219,86541],"five":[1322,0,0,0,"210a7fdee993"]},"key":"A.cells.C04.E05","value_sha256_short12":"3a30ccb71afd"},"B":{"line":{"lines":[2365,2365],"byte_range":[110417,111986],"five":[1569,1,0,0,"aeb4f74a2be3"]},"payload":{"lines":[2365,2365],"byte_range":[110430,111984],"five":[1554,0,0,0,"a11b4f4c2183"]},"key":"B.cells.C04.E05","value_sha256_short12":"cd07ab677e60"}},"value":"DMA","output_type":"enum","from_node":"type","to_node":"layout","source_access":["obtained","obtained","obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C04.E06": {"coord":{"A":{"line":{"lines":[2332,2332],"byte_range":[86542,87730],"five":[1188,1,0,0,"8c40ec648073"]},"payload":{"lines":[2332,2332],"byte_range":[86551,87729],"five":[1178,0,0,0,"9625462aea82"]},"key":"A.cells.C04.E06","value_sha256_short12":"3a2f4ac146fa"},"B":{"line":{"lines":[2386,2386],"byte_range":[138789,140194],"five":[1405,1,0,0,"dff7296b4e38"]},"payload":{"lines":[2386,2386],"byte_range":[138802,140192],"five":[1390,0,0,0,"23dfb4c2c62e"]},"key":"B.cells.C04.E06","value_sha256_short12":"82ca7cb2f085"}},"value":null,"output_type":"null","from_node":"layout","to_node":"irq","source_access":["obtained","guard_failed","unvisited"],"first_cause":{"kind":"guard_mismatch","root":"A.cells.C04.E06.layout_matches","via":[],"actual":"DMA","allowed":["IRQ"]},"count":0,"payload_match":true}
  "C04.E07": {"coord":{"A":{"line":{"lines":[2333,2333],"byte_range":[87730,89166],"five":[1436,1,0,0,"0a378967a851"]},"payload":{"lines":[2333,2333],"byte_range":[87739,89165],"five":[1426,0,0,0,"f0257ff11698"]},"key":"A.cells.C04.E07","value_sha256_short12":"45707f86e70f"},"B":{"line":{"lines":[2407,2407],"byte_range":[165217,166896],"five":[1679,1,0,0,"802f73cd7911"]},"payload":{"lines":[2407,2407],"byte_range":[165230,166894],"five":[1664,0,0,0,"968236bdbf0a"]},"key":"B.cells.C04.E07","value_sha256_short12":"f33bb138845d"}},"value":[1,"8+16",3,"F",true,true,false],"output_type":"tuple","from_node":"layout","to_node":"dma","source_access":["obtained","obtained","obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C04.E08": {"coord":{"A":{"line":{"lines":[2334,2334],"byte_range":[89166,90461],"five":[1295,1,0,0,"97e939290d0f"]},"payload":{"lines":[2334,2334],"byte_range":[89175,90460],"five":[1285,0,0,0,"221be4b915b8"]},"key":"A.cells.C04.E08","value_sha256_short12":"92689b03e985"},"B":{"line":{"lines":[2428,2428],"byte_range":[194331,195859],"five":[1528,1,0,0,"671d58d57b2b"]},"payload":{"lines":[2428,2428],"byte_range":[194344,195857],"five":[1513,0,0,0,"715bb13f1f1f"]},"key":"B.cells.C04.E08","value_sha256_short12":"423282ece86f"}},"value":null,"output_type":"null","from_node":"layout","to_node":"memory","source_access":["obtained","guard_failed","unvisited"],"first_cause":{"kind":"guard_mismatch","root":"A.cells.C04.E08.layout_matches","via":[],"actual":"DMA","allowed":["MEM"]},"count":0,"payload_match":true}
  "C04.E09": {"coord":{"A":{"line":{"lines":[2335,2335],"byte_range":[90461,91566],"five":[1105,1,0,0,"4b19a7c757fd"]},"payload":{"lines":[2335,2335],"byte_range":[90470,91565],"five":[1095,0,0,0,"64b730fdd404"]},"key":"A.cells.C04.E09","value_sha256_short12":"5cad4bc0ad56"},"B":{"line":{"lines":[2449,2449],"byte_range":[221969,223275],"five":[1306,1,0,0,"4c9f6dbb4f9e"]},"payload":{"lines":[2449,2449],"byte_range":[221982,223273],"five":[1291,0,0,0,"f5c08e8425cc"]},"key":"B.cells.C04.E09","value_sha256_short12":"f8b972aeeaac"}},"value":null,"output_type":"null","from_node":"layout","to_node":"io","source_access":["obtained","guard_failed","unvisited"],"first_cause":{"kind":"guard_mismatch","root":"A.cells.C04.E09.layout_matches","via":[],"actual":"DMA","allowed":["IO"]},"count":0,"payload_match":true}
  "C04.E10": {"coord":{"A":{"line":{"lines":[2336,2336],"byte_range":[91566,93514],"five":[1948,1,0,0,"c06d950c2d28"]},"payload":{"lines":[2336,2336],"byte_range":[91575,93513],"five":[1938,0,0,0,"57c244967581"]},"key":"A.cells.C04.E10","value_sha256_short12":"5dfe9ea6cb2d"},"B":{"line":{"lines":[2470,2470],"byte_range":[248593,250864],"five":[2271,1,0,0,"a1b845f9f694"]},"payload":{"lines":[2470,2470],"byte_range":[248606,250862],"five":[2256,0,0,0,"e51940ba147c"]},"key":"B.cells.C04.E10","value_sha256_short12":"d849ea600ac4"}},"value":0,"output_type":"unsigned long","from_node":"layout","to_node":"residual","source_access":["obtained","obtained","obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C04.E11": {"coord":{"A":{"line":{"lines":[2337,2337],"byte_range":[93514,94382],"five":[868,1,0,0,"a171161b3b8b"]},"payload":{"lines":[2337,2337],"byte_range":[93523,94381],"five":[858,0,0,0,"a59bb2ff2571"]},"key":"A.cells.C04.E11","value_sha256_short12":"066e1e4da6e9"},"B":{"line":{"lines":[2491,2491],"byte_range":[284715,285728],"five":[1013,1,0,0,"51290d1e3cdb"]},"payload":{"lines":[2491,2491],"byte_range":[284728,285726],"five":[998,0,0,0,"3838f8bdaf23"]},"key":"B.cells.C04.E11","value_sha256_short12":"333bb06b729b"}},"value":[false,false,false,true,false,false],"output_type":"tuple","from_node":"word","to_node":"generic","source_access":["obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C04.E12": {"coord":{"A":{"line":{"lines":[2338,2338],"byte_range":[94382,96293],"five":[1911,1,0,0,"16f52251fb0b"]},"payload":{"lines":[2338,2338],"byte_range":[94391,96292],"five":[1901,0,0,0,"6d6180cfae3a"]},"key":"A.cells.C04.E12","value_sha256_short12":"29054fee4ab9"},"B":{"line":{"lines":[2512,2512],"byte_range":[306798,309042],"five":[2244,1,0,0,"54bc4fd864a5"]},"payload":{"lines":[2512,2512],"byte_range":[306811,309040],"five":[2229,0,0,0,"848cfc2fb726"]},"key":"B.cells.C04.E12","value_sha256_short12":"14d4aee90e21"}},"value":"NOT_MEM","output_type":"enum","from_node":"type","to_node":"ram","source_access":["obtained","guard_failed","unvisited","unvisited","unvisited","unvisited"],"first_cause":null,"count":1,"payload_match":true}
  "C05.E01": {"coord":{"A":{"line":{"lines":[2340,2340],"byte_range":[96300,96925],"five":[625,1,0,0,"2279586cf82a"]},"payload":{"lines":[2340,2340],"byte_range":[96309,96924],"five":[615,0,0,0,"c357a0597c24"]},"key":"A.cells.C05.E01","value_sha256_short12":"78a25122fc21"},"B":{"line":{"lines":[2282,2282],"byte_range":[40755,41503],"five":[748,1,0,0,"76c905f4d781"]},"payload":{"lines":[2282,2282],"byte_range":[40768,41501],"five":[733,0,0,0,"9ff190b2c034"]},"key":"B.cells.C05.E01","value_sha256_short12":"f5aaf7e739a5"}},"value":"V0","output_type":"enum","from_node":"case","to_node":"view","source_access":["obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C05.E02": {"coord":{"A":{"line":{"lines":[2341,2341],"byte_range":[96925,97869],"five":[944,1,0,0,"f9a3e472d320"]},"payload":{"lines":[2341,2341],"byte_range":[96934,97868],"five":[934,0,0,0,"93086acbf91d"]},"key":"A.cells.C05.E02","value_sha256_short12":"d796841f0daf"},"B":{"line":{"lines":[2303,2303],"byte_range":[55954,57063],"five":[1109,1,0,0,"6bab69bad3f7"]},"payload":{"lines":[2303,2303],"byte_range":[55967,57061],"five":[1094,0,0,0,"e07d7c5ba3a5"]},"key":"B.cells.C05.E02","value_sha256_short12":"d68f607a7e39"}},"value":2206,"output_type":"unsigned long","from_node":"view","to_node":"word","source_access":["obtained","obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C05.E03": {"coord":{"A":{"line":{"lines":[2342,2342],"byte_range":[97869,98740],"five":[871,1,0,0,"c33fc43e9b97"]},"payload":{"lines":[2342,2342],"byte_range":[97878,98739],"five":[861,0,0,0,"332106b7a738"]},"key":"A.cells.C05.E03","value_sha256_short12":"76a390b5bb81"},"B":{"line":{"lines":[2324,2324],"byte_range":[75830,76854],"five":[1024,1,0,0,"bc106e7870ba"]},"payload":{"lines":[2324,2324],"byte_range":[75843,76852],"five":[1009,0,0,0,"14ce740418eb"]},"key":"B.cells.C05.E03","value_sha256_short12":"254976bdafa8"}},"value":[2048,"DMA"],"output_type":"tuple","from_node":"word","to_node":"type","source_access":["obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C05.E04": {"coord":{"A":{"line":{"lines":[2343,2343],"byte_range":[98740,99456],"five":[716,1,0,0,"8f362313e5d5"]},"payload":{"lines":[2343,2343],"byte_range":[98749,99455],"five":[706,0,0,0,"b73bb40c5c5b"]},"key":"A.cells.C05.E04","value_sha256_short12":"0dd569985c3c"},"B":{"line":{"lines":[2345,2345],"byte_range":[93720,94561],"five":[841,1,0,0,"37d25bad6889"]},"payload":{"lines":[2345,2345],"byte_range":[93733,94559],"five":[826,0,0,0,"1a1bf91a5c41"]},"key":"B.cells.C05.E04","value_sha256_short12":"76d2339aaa17"}},"value":158,"output_type":"unsigned long","from_node":"word","to_node":"octet","source_access":["obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C05.E05": {"coord":{"A":{"line":{"lines":[2344,2344],"byte_range":[99456,100788],"five":[1332,1,0,0,"a0ed6fa1c414"]},"payload":{"lines":[2344,2344],"byte_range":[99465,100787],"five":[1322,0,0,0,"531e1faa7435"]},"key":"A.cells.C05.E05","value_sha256_short12":"6b6c4fd601a2"},"B":{"line":{"lines":[2366,2366],"byte_range":[111986,113555],"five":[1569,1,0,0,"2ad56b8620a7"]},"payload":{"lines":[2366,2366],"byte_range":[111999,113553],"five":[1554,0,0,0,"5c8dc1925e34"]},"key":"B.cells.C05.E05","value_sha256_short12":"d7d4f8f1173d"}},"value":"DMA","output_type":"enum","from_node":"type","to_node":"layout","source_access":["obtained","obtained","obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C05.E06": {"coord":{"A":{"line":{"lines":[2345,2345],"byte_range":[100788,101976],"five":[1188,1,0,0,"aad47b101066"]},"payload":{"lines":[2345,2345],"byte_range":[100797,101975],"five":[1178,0,0,0,"4270e6863894"]},"key":"A.cells.C05.E06","value_sha256_short12":"e38c2edb0a18"},"B":{"line":{"lines":[2387,2387],"byte_range":[140194,141599],"five":[1405,1,0,0,"4af075e91f51"]},"payload":{"lines":[2387,2387],"byte_range":[140207,141597],"five":[1390,0,0,0,"6f6262ddb783"]},"key":"B.cells.C05.E06","value_sha256_short12":"465e0f73bef1"}},"value":null,"output_type":"null","from_node":"layout","to_node":"irq","source_access":["obtained","guard_failed","unvisited"],"first_cause":{"kind":"guard_mismatch","root":"A.cells.C05.E06.layout_matches","via":[],"actual":"DMA","allowed":["IRQ"]},"count":0,"payload_match":true}
  "C05.E07": {"coord":{"A":{"line":{"lines":[2346,2346],"byte_range":[101976,103406],"five":[1430,1,0,0,"15ddc108d2e0"]},"payload":{"lines":[2346,2346],"byte_range":[101985,103405],"five":[1420,0,0,0,"875191efe0ab"]},"key":"A.cells.C05.E07","value_sha256_short12":"47a9f6119efb"},"B":{"line":{"lines":[2408,2408],"byte_range":[166896,168569],"five":[1673,1,0,0,"0062cd6a7c08"]},"payload":{"lines":[2408,2408],"byte_range":[166909,168567],"five":[1658,0,0,0,"4affc2990720"]},"key":"B.cells.C05.E07","value_sha256_short12":"20096f6c314c"}},"value":[2,"16",2,"B",true,true,true],"output_type":"tuple","from_node":"layout","to_node":"dma","source_access":["obtained","obtained","obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C05.E08": {"coord":{"A":{"line":{"lines":[2347,2347],"byte_range":[103406,104701],"five":[1295,1,0,0,"8f2382f44a30"]},"payload":{"lines":[2347,2347],"byte_range":[103415,104700],"five":[1285,0,0,0,"77eb204f1c44"]},"key":"A.cells.C05.E08","value_sha256_short12":"7ce10758ff28"},"B":{"line":{"lines":[2429,2429],"byte_range":[195859,197387],"five":[1528,1,0,0,"d793d34b93cd"]},"payload":{"lines":[2429,2429],"byte_range":[195872,197385],"five":[1513,0,0,0,"c156d9d30ed9"]},"key":"B.cells.C05.E08","value_sha256_short12":"ef07148ee7cf"}},"value":null,"output_type":"null","from_node":"layout","to_node":"memory","source_access":["obtained","guard_failed","unvisited"],"first_cause":{"kind":"guard_mismatch","root":"A.cells.C05.E08.layout_matches","via":[],"actual":"DMA","allowed":["MEM"]},"count":0,"payload_match":true}
  "C05.E09": {"coord":{"A":{"line":{"lines":[2348,2348],"byte_range":[104701,105806],"five":[1105,1,0,0,"aa2ce562c232"]},"payload":{"lines":[2348,2348],"byte_range":[104710,105805],"five":[1095,0,0,0,"89e30a4f6c3c"]},"key":"A.cells.C05.E09","value_sha256_short12":"27ddd217bff5"},"B":{"line":{"lines":[2450,2450],"byte_range":[223275,224581],"five":[1306,1,0,0,"5405ea2abdfd"]},"payload":{"lines":[2450,2450],"byte_range":[223288,224579],"five":[1291,0,0,0,"df76c6c18695"]},"key":"B.cells.C05.E09","value_sha256_short12":"85f9228978c7"}},"value":null,"output_type":"null","from_node":"layout","to_node":"io","source_access":["obtained","guard_failed","unvisited"],"first_cause":{"kind":"guard_mismatch","root":"A.cells.C05.E09.layout_matches","via":[],"actual":"DMA","allowed":["IO"]},"count":0,"payload_match":true}
  "C05.E10": {"coord":{"A":{"line":{"lines":[2349,2349],"byte_range":[105806,107754],"five":[1948,1,0,0,"4a3632026188"]},"payload":{"lines":[2349,2349],"byte_range":[105815,107753],"five":[1938,0,0,0,"d1b58720ec1f"]},"key":"A.cells.C05.E10","value_sha256_short12":"b7e8f0a73043"},"B":{"line":{"lines":[2471,2471],"byte_range":[250864,253135],"five":[2271,1,0,0,"34e0cde541ff"]},"payload":{"lines":[2471,2471],"byte_range":[250877,253133],"five":[2256,0,0,0,"8d8e2173dd3a"]},"key":"B.cells.C05.E10","value_sha256_short12":"c1ac520d76ff"}},"value":0,"output_type":"unsigned long","from_node":"layout","to_node":"residual","source_access":["obtained","obtained","obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C05.E11": {"coord":{"A":{"line":{"lines":[2350,2350],"byte_range":[107754,108619],"five":[865,1,0,0,"65616b3a5fb3"]},"payload":{"lines":[2350,2350],"byte_range":[107763,108618],"five":[855,0,0,0,"1603cbdb98e7"]},"key":"A.cells.C05.E11","value_sha256_short12":"8516c0783df0"},"B":{"line":{"lines":[2492,2492],"byte_range":[285728,286738],"five":[1010,1,0,0,"d8101fee2049"]},"payload":{"lines":[2492,2492],"byte_range":[285741,286736],"five":[995,0,0,0,"beda032b3e6c"]},"key":"B.cells.C05.E11","value_sha256_short12":"920640ece96b"}},"value":[false,false,false,false,false,false],"output_type":"tuple","from_node":"word","to_node":"generic","source_access":["obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C05.E12": {"coord":{"A":{"line":{"lines":[2351,2351],"byte_range":[108619,110530],"five":[1911,1,0,0,"8d8315067dea"]},"payload":{"lines":[2351,2351],"byte_range":[108628,110529],"five":[1901,0,0,0,"d6fcb512fa7a"]},"key":"A.cells.C05.E12","value_sha256_short12":"98a2d3af01be"},"B":{"line":{"lines":[2513,2513],"byte_range":[309042,311286],"five":[2244,1,0,0,"d357a26ac562"]},"payload":{"lines":[2513,2513],"byte_range":[309055,311284],"five":[2229,0,0,0,"95019add666e"]},"key":"B.cells.C05.E12","value_sha256_short12":"e89b8f205a1a"}},"value":"NOT_MEM","output_type":"enum","from_node":"type","to_node":"ram","source_access":["obtained","guard_failed","unvisited","unvisited","unvisited","unvisited"],"first_cause":null,"count":1,"payload_match":true}
  "C06.E01": {"coord":{"A":{"line":{"lines":[2353,2353],"byte_range":[110537,111162],"five":[625,1,0,0,"a8c99eabb09b"]},"payload":{"lines":[2353,2353],"byte_range":[110546,111161],"five":[615,0,0,0,"1381122204fd"]},"key":"A.cells.C06.E01","value_sha256_short12":"2dd2e2c12014"},"B":{"line":{"lines":[2283,2283],"byte_range":[41503,42251],"five":[748,1,0,0,"b1d2b436be25"]},"payload":{"lines":[2283,2283],"byte_range":[41516,42249],"five":[733,0,0,0,"ccc2318a7482"]},"key":"B.cells.C06.E01","value_sha256_short12":"06d10e997ea9"}},"value":"V1","output_type":"enum","from_node":"case","to_node":"view","source_access":["obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C06.E02": {"coord":{"A":{"line":{"lines":[2354,2354],"byte_range":[111162,112121],"five":[959,1,0,0,"67faddfb4a0e"]},"payload":{"lines":[2354,2354],"byte_range":[111171,112120],"five":[949,0,0,0,"421cd07e15f9"]},"key":"A.cells.C06.E02","value_sha256_short12":"f05ecc0bdf8b"},"B":{"line":{"lines":[2304,2304],"byte_range":[57063,58187],"five":[1124,1,0,0,"80a2ffd14a3c"]},"payload":{"lines":[2304,2304],"byte_range":[57076,58185],"five":[1109,0,0,0,"fc52a5af3f34"]},"key":"B.cells.C06.E02","value_sha256_short12":"b4188567d5de"}},"value":536873059,"output_type":"unsigned long","from_node":"view","to_node":"word","source_access":["obtained","obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C06.E03": {"coord":{"A":{"line":{"lines":[2355,2355],"byte_range":[112121,112997],"five":[876,1,0,0,"65d483a2b687"]},"payload":{"lines":[2355,2355],"byte_range":[112130,112996],"five":[866,0,0,0,"bd0fe9e3a035"]},"key":"A.cells.C06.E03","value_sha256_short12":"b2b78f3ea4ba"},"B":{"line":{"lines":[2325,2325],"byte_range":[76854,77883],"five":[1029,1,0,0,"7f2f7995e0db"]},"payload":{"lines":[2325,2325],"byte_range":[76867,77881],"five":[1014,0,0,0,"087b13a1d573"]},"key":"B.cells.C06.E03","value_sha256_short12":"505209170562"}},"value":[2048,"DMA"],"output_type":"tuple","from_node":"word","to_node":"type","source_access":["obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C06.E04": {"coord":{"A":{"line":{"lines":[2356,2356],"byte_range":[112997,113716],"five":[719,1,0,0,"53ddc35db47b"]},"payload":{"lines":[2356,2356],"byte_range":[113006,113715],"five":[709,0,0,0,"62bd3507d6d1"]},"key":"A.cells.C06.E04","value_sha256_short12":"7d341a01e881"},"B":{"line":{"lines":[2346,2346],"byte_range":[94561,95405],"five":[844,1,0,0,"1d14b372a538"]},"payload":{"lines":[2346,2346],"byte_range":[94574,95403],"five":[829,0,0,0,"17a850413e52"]},"key":"B.cells.C06.E04","value_sha256_short12":"0c52341ed7fa"}},"value":99,"output_type":"unsigned long","from_node":"word","to_node":"octet","source_access":["obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C06.E05": {"coord":{"A":{"line":{"lines":[2357,2357],"byte_range":[113716,115048],"five":[1332,1,0,0,"47611991c35d"]},"payload":{"lines":[2357,2357],"byte_range":[113725,115047],"five":[1322,0,0,0,"995e5a231b8a"]},"key":"A.cells.C06.E05","value_sha256_short12":"c051d42e30cf"},"B":{"line":{"lines":[2367,2367],"byte_range":[113555,115124],"five":[1569,1,0,0,"79602a4eeb56"]},"payload":{"lines":[2367,2367],"byte_range":[113568,115122],"five":[1554,0,0,0,"e71c0235abf4"]},"key":"B.cells.C06.E05","value_sha256_short12":"b60ae45653a1"}},"value":"DMA","output_type":"enum","from_node":"type","to_node":"layout","source_access":["obtained","obtained","obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C06.E06": {"coord":{"A":{"line":{"lines":[2358,2358],"byte_range":[115048,116236],"five":[1188,1,0,0,"3dc4ed1256a4"]},"payload":{"lines":[2358,2358],"byte_range":[115057,116235],"five":[1178,0,0,0,"10af1cd10bd1"]},"key":"A.cells.C06.E06","value_sha256_short12":"b84e884c7709"},"B":{"line":{"lines":[2388,2388],"byte_range":[141599,143004],"five":[1405,1,0,0,"ef70f6a23ade"]},"payload":{"lines":[2388,2388],"byte_range":[141612,143002],"five":[1390,0,0,0,"22348e34d5da"]},"key":"B.cells.C06.E06","value_sha256_short12":"d94dd13eb280"}},"value":null,"output_type":"null","from_node":"layout","to_node":"irq","source_access":["obtained","guard_failed","unvisited"],"first_cause":{"kind":"guard_mismatch","root":"A.cells.C06.E06.layout_matches","via":[],"actual":"DMA","allowed":["IRQ"]},"count":0,"payload_match":true}
  "C06.E07": {"coord":{"A":{"line":{"lines":[2359,2359],"byte_range":[116236,117686],"five":[1450,1,0,0,"67dfd6a79d10"]},"payload":{"lines":[2359,2359],"byte_range":[116245,117685],"five":[1440,0,0,0,"0888f283aefb"]},"key":"A.cells.C06.E07","value_sha256_short12":"78052f801c55"},"B":{"line":{"lines":[2409,2409],"byte_range":[168569,170262],"five":[1693,1,0,0,"ad29956d2cf1"]},"payload":{"lines":[2409,2409],"byte_range":[168582,170260],"five":[1678,0,0,0,"3cde1d9fd229"]},"key":"B.cells.C06.E07","value_sha256_short12":"c98df85a4590"}},"value":[3,"UNNAMED_3",1,"A",false,false,false],"output_type":"tuple","from_node":"layout","to_node":"dma","source_access":["obtained","obtained","obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C06.E08": {"coord":{"A":{"line":{"lines":[2360,2360],"byte_range":[117686,118981],"five":[1295,1,0,0,"4f7ad8e70b6c"]},"payload":{"lines":[2360,2360],"byte_range":[117695,118980],"five":[1285,0,0,0,"5dd571c1cb73"]},"key":"A.cells.C06.E08","value_sha256_short12":"3e8e1d28f3f9"},"B":{"line":{"lines":[2430,2430],"byte_range":[197387,198915],"five":[1528,1,0,0,"dad37436d61d"]},"payload":{"lines":[2430,2430],"byte_range":[197400,198913],"five":[1513,0,0,0,"738993dc315b"]},"key":"B.cells.C06.E08","value_sha256_short12":"b1c746aa5dfa"}},"value":null,"output_type":"null","from_node":"layout","to_node":"memory","source_access":["obtained","guard_failed","unvisited"],"first_cause":{"kind":"guard_mismatch","root":"A.cells.C06.E08.layout_matches","via":[],"actual":"DMA","allowed":["MEM"]},"count":0,"payload_match":true}
  "C06.E09": {"coord":{"A":{"line":{"lines":[2361,2361],"byte_range":[118981,120086],"five":[1105,1,0,0,"c83f3acc339b"]},"payload":{"lines":[2361,2361],"byte_range":[118990,120085],"five":[1095,0,0,0,"08a608b3df7c"]},"key":"A.cells.C06.E09","value_sha256_short12":"10abde1b910b"},"B":{"line":{"lines":[2451,2451],"byte_range":[224581,225887],"five":[1306,1,0,0,"a195eedc95c4"]},"payload":{"lines":[2451,2451],"byte_range":[224594,225885],"five":[1291,0,0,0,"8d2dcc477747"]},"key":"B.cells.C06.E09","value_sha256_short12":"19cf5d94f112"}},"value":null,"output_type":"null","from_node":"layout","to_node":"io","source_access":["obtained","guard_failed","unvisited"],"first_cause":{"kind":"guard_mismatch","root":"A.cells.C06.E09.layout_matches","via":[],"actual":"DMA","allowed":["IO"]},"count":0,"payload_match":true}
  "C06.E10": {"coord":{"A":{"line":{"lines":[2362,2362],"byte_range":[120086,122035],"five":[1949,1,0,0,"63a099c36138"]},"payload":{"lines":[2362,2362],"byte_range":[120095,122034],"five":[1939,0,0,0,"56d1b1adb9e9"]},"key":"A.cells.C06.E10","value_sha256_short12":"d48360c5ad2a"},"B":{"line":{"lines":[2472,2472],"byte_range":[253135,255407],"five":[2272,1,0,0,"31b10a72d4de"]},"payload":{"lines":[2472,2472],"byte_range":[253148,255405],"five":[2257,0,0,0,"86d0ce1a243a"]},"key":"B.cells.C06.E10","value_sha256_short12":"9ef3e2590cd7"}},"value":32,"output_type":"unsigned long","from_node":"layout","to_node":"residual","source_access":["obtained","obtained","obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C06.E11": {"coord":{"A":{"line":{"lines":[2363,2363],"byte_range":[122035,122903],"five":[868,1,0,0,"7d53fb0ba973"]},"payload":{"lines":[2363,2363],"byte_range":[122044,122902],"five":[858,0,0,0,"0ef10461b68c"]},"key":"A.cells.C06.E11","value_sha256_short12":"3b4036d3f82f"},"B":{"line":{"lines":[2493,2493],"byte_range":[286738,287751],"five":[1013,1,0,0,"529c1f9a1a67"]},"payload":{"lines":[2493,2493],"byte_range":[286751,287749],"five":[998,0,0,0,"6c4906cf03ee"]},"key":"B.cells.C06.E11","value_sha256_short12":"742eaec82a58"}},"value":[false,false,false,false,true,false],"output_type":"tuple","from_node":"word","to_node":"generic","source_access":["obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C06.E12": {"coord":{"A":{"line":{"lines":[2364,2364],"byte_range":[122903,124814],"five":[1911,1,0,0,"b9014a4c0134"]},"payload":{"lines":[2364,2364],"byte_range":[122912,124813],"five":[1901,0,0,0,"5ca88c05dd1e"]},"key":"A.cells.C06.E12","value_sha256_short12":"031395631002"},"B":{"line":{"lines":[2514,2514],"byte_range":[311286,313530],"five":[2244,1,0,0,"e2388b1b629d"]},"payload":{"lines":[2514,2514],"byte_range":[311299,313528],"five":[2229,0,0,0,"174435850417"]},"key":"B.cells.C06.E12","value_sha256_short12":"ccb0f922548b"}},"value":"NOT_MEM","output_type":"enum","from_node":"type","to_node":"ram","source_access":["obtained","guard_failed","unvisited","unvisited","unvisited","unvisited"],"first_cause":null,"count":1,"payload_match":true}
  "C07.E01": {"coord":{"A":{"line":{"lines":[2366,2366],"byte_range":[124821,125446],"five":[625,1,0,0,"86028c54f484"]},"payload":{"lines":[2366,2366],"byte_range":[124830,125445],"five":[615,0,0,0,"1707e6336210"]},"key":"A.cells.C07.E01","value_sha256_short12":"0ba36d8002e7"},"B":{"line":{"lines":[2284,2284],"byte_range":[42251,42999],"five":[748,1,0,0,"b6ff8460c6b1"]},"payload":{"lines":[2284,2284],"byte_range":[42264,42997],"five":[733,0,0,0,"777f67aaf39b"]},"key":"B.cells.C07.E01","value_sha256_short12":"1a74da3b37f3"}},"value":"V0","output_type":"enum","from_node":"case","to_node":"view","source_access":["obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C07.E02": {"coord":{"A":{"line":{"lines":[2367,2367],"byte_range":[125446,126402],"five":[956,1,0,0,"58856a3af6e2"]},"payload":{"lines":[2367,2367],"byte_range":[125455,126401],"five":[946,0,0,0,"42ad6047ad57"]},"key":"A.cells.C07.E02","value_sha256_short12":"cf746f507143"},"B":{"line":{"lines":[2305,2305],"byte_range":[58187,59308],"five":[1121,1,0,0,"b7226379cdae"]},"payload":{"lines":[2305,2305],"byte_range":[58200,59306],"five":[1106,0,0,0,"4700d8f2da9b"]},"key":"B.cells.C07.E02","value_sha256_short12":"367a22f9ab13"}},"value":16777728,"output_type":"unsigned long","from_node":"view","to_node":"word","source_access":["obtained","obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C07.E03": {"coord":{"A":{"line":{"lines":[2368,2368],"byte_range":[126402,127275],"five":[873,1,0,0,"8dccb38b3621"]},"payload":{"lines":[2368,2368],"byte_range":[126411,127274],"five":[863,0,0,0,"8115b6efeec6"]},"key":"A.cells.C07.E03","value_sha256_short12":"755b7404fc85"},"B":{"line":{"lines":[2326,2326],"byte_range":[77883,78909],"five":[1026,1,0,0,"9273bc0faed2"]},"payload":{"lines":[2326,2326],"byte_range":[77896,78907],"five":[1011,0,0,0,"c5c60dc3fb8f"]},"key":"B.cells.C07.E03","value_sha256_short12":"e87537614697"}},"value":[512,"MEM"],"output_type":"tuple","from_node":"word","to_node":"type","source_access":["obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C07.E04": {"coord":{"A":{"line":{"lines":[2369,2369],"byte_range":[127275,127991],"five":[716,1,0,0,"94c2c00ff83b"]},"payload":{"lines":[2369,2369],"byte_range":[127284,127990],"five":[706,0,0,0,"11504645c8a3"]},"key":"A.cells.C07.E04","value_sha256_short12":"68d6ff7bc12c"},"B":{"line":{"lines":[2347,2347],"byte_range":[95405,96246],"five":[841,1,0,0,"d52f79e2ae1a"]},"payload":{"lines":[2347,2347],"byte_range":[95418,96244],"five":[826,0,0,0,"47cb0c9d33de"]},"key":"B.cells.C07.E04","value_sha256_short12":"1a191e1a66c7"}},"value":0,"output_type":"unsigned long","from_node":"word","to_node":"octet","source_access":["obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C07.E05": {"coord":{"A":{"line":{"lines":[2370,2370],"byte_range":[127991,129322],"five":[1331,1,0,0,"2e2bd867656c"]},"payload":{"lines":[2370,2370],"byte_range":[128000,129321],"five":[1321,0,0,0,"c5338339f979"]},"key":"A.cells.C07.E05","value_sha256_short12":"2ce3cd92c152"},"B":{"line":{"lines":[2368,2368],"byte_range":[115124,116692],"five":[1568,1,0,0,"7129e2c12d75"]},"payload":{"lines":[2368,2368],"byte_range":[115137,116690],"five":[1553,0,0,0,"b9b236f223f1"]},"key":"B.cells.C07.E05","value_sha256_short12":"7419f0bfa89a"}},"value":"MEM","output_type":"enum","from_node":"type","to_node":"layout","source_access":["obtained","obtained","obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C07.E06": {"coord":{"A":{"line":{"lines":[2371,2371],"byte_range":[129322,130510],"five":[1188,1,0,0,"5a259bae7865"]},"payload":{"lines":[2371,2371],"byte_range":[129331,130509],"five":[1178,0,0,0,"96383657c880"]},"key":"A.cells.C07.E06","value_sha256_short12":"2da7d194be09"},"B":{"line":{"lines":[2389,2389],"byte_range":[143004,144409],"five":[1405,1,0,0,"6bb2e8e87b0b"]},"payload":{"lines":[2389,2389],"byte_range":[143017,144407],"five":[1390,0,0,0,"21c0da912982"]},"key":"B.cells.C07.E06","value_sha256_short12":"873ebba68815"}},"value":null,"output_type":"null","from_node":"layout","to_node":"irq","source_access":["obtained","guard_failed","unvisited"],"first_cause":{"kind":"guard_mismatch","root":"A.cells.C07.E06.layout_matches","via":[],"actual":"MEM","allowed":["IRQ"]},"count":0,"payload_match":true}
  "C07.E07": {"coord":{"A":{"line":{"lines":[2372,2372],"byte_range":[130510,131843],"five":[1333,1,0,0,"ae924c4b7005"]},"payload":{"lines":[2372,2372],"byte_range":[130519,131842],"five":[1323,0,0,0,"0ccc2bcf02f3"]},"key":"A.cells.C07.E07","value_sha256_short12":"a58679598d34"},"B":{"line":{"lines":[2410,2410],"byte_range":[170262,171832],"five":[1570,1,0,0,"b12a32dcc57f"]},"payload":{"lines":[2410,2410],"byte_range":[170275,171830],"five":[1555,0,0,0,"eea68f1fb39a"]},"key":"B.cells.C07.E07","value_sha256_short12":"ee38e4449f08"}},"value":null,"output_type":"null","from_node":"layout","to_node":"dma","source_access":["obtained","guard_failed","unvisited"],"first_cause":{"kind":"guard_mismatch","root":"A.cells.C07.E07.layout_matches","via":[],"actual":"MEM","allowed":["DMA"]},"count":0,"payload_match":true}
  "C07.E08": {"coord":{"A":{"line":{"lines":[2373,2373],"byte_range":[131843,133231],"five":[1388,1,0,0,"b1f86ddcdec7"]},"payload":{"lines":[2373,2373],"byte_range":[131852,133230],"five":[1378,0,0,0,"3d9ce3a4dd14"]},"key":"A.cells.C07.E08","value_sha256_short12":"998ff68c3398"},"B":{"line":{"lines":[2431,2431],"byte_range":[198915,200538],"five":[1623,1,0,0,"9e9c8e65292d"]},"payload":{"lines":[2431,2431],"byte_range":[198928,200536],"five":[1608,0,0,0,"23640f5f37b6"]},"key":"B.cells.C07.E08","value_sha256_short12":"ef0d8f349f72"}},"value":[0,"8",false,false,false,false,false,false],"output_type":"tuple","from_node":"layout","to_node":"memory","source_access":["obtained","obtained","obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C07.E09": {"coord":{"A":{"line":{"lines":[2374,2374],"byte_range":[133231,134336],"five":[1105,1,0,0,"decf84977cd6"]},"payload":{"lines":[2374,2374],"byte_range":[133240,134335],"five":[1095,0,0,0,"c2448ac41c82"]},"key":"A.cells.C07.E09","value_sha256_short12":"5a313e1f1f71"},"B":{"line":{"lines":[2452,2452],"byte_range":[225887,227193],"five":[1306,1,0,0,"225c9fd34d78"]},"payload":{"lines":[2452,2452],"byte_range":[225900,227191],"five":[1291,0,0,0,"c4c2595ff7f1"]},"key":"B.cells.C07.E09","value_sha256_short12":"5b3722a298fc"}},"value":null,"output_type":"null","from_node":"layout","to_node":"io","source_access":["obtained","guard_failed","unvisited"],"first_cause":{"kind":"guard_mismatch","root":"A.cells.C07.E09.layout_matches","via":[],"actual":"MEM","allowed":["IO"]},"count":0,"payload_match":true}
  "C07.E10": {"coord":{"A":{"line":{"lines":[2375,2375],"byte_range":[134336,136238],"five":[1902,1,0,0,"6562a017aec8"]},"payload":{"lines":[2375,2375],"byte_range":[134345,136237],"five":[1892,0,0,0,"39a3ba82b217"]},"key":"A.cells.C07.E10","value_sha256_short12":"39b37fb00357"},"B":{"line":{"lines":[2473,2473],"byte_range":[255407,257632],"five":[2225,1,0,0,"738d9f4086f7"]},"payload":{"lines":[2473,2473],"byte_range":[255420,257630],"five":[2210,0,0,0,"c13aa879db63"]},"key":"B.cells.C07.E10","value_sha256_short12":"ba3a3899e7f5"}},"value":0,"output_type":"unsigned long","from_node":"layout","to_node":"residual","source_access":["obtained","obtained","obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C07.E11": {"coord":{"A":{"line":{"lines":[2376,2376],"byte_range":[136238,137107],"five":[869,1,0,0,"b11e06dd0695"]},"payload":{"lines":[2376,2376],"byte_range":[136247,137106],"five":[859,0,0,0,"671f77c9a307"]},"key":"A.cells.C07.E11","value_sha256_short12":"88aa7eecaeb0"},"B":{"line":{"lines":[2494,2494],"byte_range":[287751,288765],"five":[1014,1,0,0,"22b1527e2347"]},"payload":{"lines":[2494,2494],"byte_range":[287764,288763],"five":[999,0,0,0,"999db9867b59"]},"key":"B.cells.C07.E11","value_sha256_short12":"369ec4d20b87"}},"value":[false,false,false,false,false,false],"output_type":"tuple","from_node":"word","to_node":"generic","source_access":["obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C07.E12": {"coord":{"A":{"line":{"lines":[2377,2377],"byte_range":[137107,138965],"five":[1858,1,0,0,"72f3a5f831f9"]},"payload":{"lines":[2377,2377],"byte_range":[137116,138964],"five":[1848,0,0,0,"0eb1344d80f0"]},"key":"A.cells.C07.E12","value_sha256_short12":"3dbde5e88265"},"B":{"line":{"lines":[2515,2515],"byte_range":[313530,315713],"five":[2183,1,0,0,"7877c4e76367"]},"payload":{"lines":[2515,2515],"byte_range":[313543,315711],"five":[2168,0,0,0,"f11fbd22542d"]},"key":"B.cells.C07.E12","value_sha256_short12":"538212c83abf"}},"value":["SYSTEM_RAM",false,false],"output_type":"tuple","from_node":"type","to_node":"ram","source_access":["obtained","obtained","obtained","obtained","obtained","obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C08.E01": {"coord":{"A":{"line":{"lines":[2379,2379],"byte_range":[138972,139597],"five":[625,1,0,0,"8e5fcce36c6f"]},"payload":{"lines":[2379,2379],"byte_range":[138981,139596],"five":[615,0,0,0,"e14d49d12e26"]},"key":"A.cells.C08.E01","value_sha256_short12":"f64da0b79f60"},"B":{"line":{"lines":[2285,2285],"byte_range":[42999,43747],"five":[748,1,0,0,"90c7d7f887e7"]},"payload":{"lines":[2285,2285],"byte_range":[43012,43745],"five":[733,0,0,0,"c9f9ccab3e60"]},"key":"B.cells.C08.E01","value_sha256_short12":"e23bb3a26ab5"}},"value":"V1","output_type":"enum","from_node":"case","to_node":"view","source_access":["obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C08.E02": {"coord":{"A":{"line":{"lines":[2380,2380],"byte_range":[139597,140559],"five":[962,1,0,0,"51df138dbb8c"]},"payload":{"lines":[2380,2380],"byte_range":[139606,140558],"five":[952,0,0,0,"0f26d6debf53"]},"key":"A.cells.C08.E02","value_sha256_short12":"f0430f8d31f7"},"B":{"line":{"lines":[2306,2306],"byte_range":[59308,60435],"five":[1127,1,0,0,"42f6c046ebe6"]},"payload":{"lines":[2306,2306],"byte_range":[59321,60433],"five":[1112,0,0,0,"6e6dd9e1b50a"]},"key":"B.cells.C08.E02","value_sha256_short12":"dbdc1c12cfc5"}},"value":2264974079,"output_type":"unsigned long","from_node":"view","to_node":"word","source_access":["obtained","obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C08.E03": {"coord":{"A":{"line":{"lines":[2381,2381],"byte_range":[140559,141434],"five":[875,1,0,0,"bcca7b953363"]},"payload":{"lines":[2381,2381],"byte_range":[140568,141433],"five":[865,0,0,0,"15af19d007f5"]},"key":"A.cells.C08.E03","value_sha256_short12":"ade60ff225f5"},"B":{"line":{"lines":[2327,2327],"byte_range":[78909,79937],"five":[1028,1,0,0,"f7fe928da24b"]},"payload":{"lines":[2327,2327],"byte_range":[78922,79935],"five":[1013,0,0,0,"56f0544807ee"]},"key":"B.cells.C08.E03","value_sha256_short12":"4ab0f1ded586"}},"value":[512,"MEM"],"output_type":"tuple","from_node":"word","to_node":"type","source_access":["obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C08.E04": {"coord":{"A":{"line":{"lines":[2382,2382],"byte_range":[141434,142156],"five":[722,1,0,0,"a791cba6dfe8"]},"payload":{"lines":[2382,2382],"byte_range":[141443,142155],"five":[712,0,0,0,"f1c1364ed0bd"]},"key":"A.cells.C08.E04","value_sha256_short12":"fad781577898"},"B":{"line":{"lines":[2348,2348],"byte_range":[96246,97093],"five":[847,1,0,0,"88c139b395a7"]},"payload":{"lines":[2348,2348],"byte_range":[96259,97091],"five":[832,0,0,0,"38c250d6d053"]},"key":"B.cells.C08.E04","value_sha256_short12":"37f87b046ec6"}},"value":255,"output_type":"unsigned long","from_node":"word","to_node":"octet","source_access":["obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C08.E05": {"coord":{"A":{"line":{"lines":[2383,2383],"byte_range":[142156,143487],"five":[1331,1,0,0,"7fc7150ea710"]},"payload":{"lines":[2383,2383],"byte_range":[142165,143486],"five":[1321,0,0,0,"2b4b012780b4"]},"key":"A.cells.C08.E05","value_sha256_short12":"060b4d899816"},"B":{"line":{"lines":[2369,2369],"byte_range":[116692,118260],"five":[1568,1,0,0,"442a90749ebc"]},"payload":{"lines":[2369,2369],"byte_range":[116705,118258],"five":[1553,0,0,0,"6cc7f677d138"]},"key":"B.cells.C08.E05","value_sha256_short12":"785cbeed7703"}},"value":"MEM","output_type":"enum","from_node":"type","to_node":"layout","source_access":["obtained","obtained","obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C08.E06": {"coord":{"A":{"line":{"lines":[2384,2384],"byte_range":[143487,144675],"five":[1188,1,0,0,"ce3fa02eec0e"]},"payload":{"lines":[2384,2384],"byte_range":[143496,144674],"five":[1178,0,0,0,"80da3ae19c5d"]},"key":"A.cells.C08.E06","value_sha256_short12":"9205634d9987"},"B":{"line":{"lines":[2390,2390],"byte_range":[144409,145814],"five":[1405,1,0,0,"ab2c2e175eb0"]},"payload":{"lines":[2390,2390],"byte_range":[144422,145812],"five":[1390,0,0,0,"c855f9c3a678"]},"key":"B.cells.C08.E06","value_sha256_short12":"9ab0164a7c7f"}},"value":null,"output_type":"null","from_node":"layout","to_node":"irq","source_access":["obtained","guard_failed","unvisited"],"first_cause":{"kind":"guard_mismatch","root":"A.cells.C08.E06.layout_matches","via":[],"actual":"MEM","allowed":["IRQ"]},"count":0,"payload_match":true}
  "C08.E07": {"coord":{"A":{"line":{"lines":[2385,2385],"byte_range":[144675,146008],"five":[1333,1,0,0,"8c861d8612fc"]},"payload":{"lines":[2385,2385],"byte_range":[144684,146007],"five":[1323,0,0,0,"943debb7d00f"]},"key":"A.cells.C08.E07","value_sha256_short12":"56ea75d71e6a"},"B":{"line":{"lines":[2411,2411],"byte_range":[171832,173402],"five":[1570,1,0,0,"311b48e704d8"]},"payload":{"lines":[2411,2411],"byte_range":[171845,173400],"five":[1555,0,0,0,"8aa1a41eaf11"]},"key":"B.cells.C08.E07","value_sha256_short12":"2e41159ca10a"}},"value":null,"output_type":"null","from_node":"layout","to_node":"dma","source_access":["obtained","guard_failed","unvisited"],"first_cause":{"kind":"guard_mismatch","root":"A.cells.C08.E07.layout_matches","via":[],"actual":"MEM","allowed":["DMA"]},"count":0,"payload_match":true}
  "C08.E08": {"coord":{"A":{"line":{"lines":[2386,2386],"byte_range":[146008,147388],"five":[1380,1,0,0,"dae1a1263045"]},"payload":{"lines":[2386,2386],"byte_range":[146017,147387],"five":[1370,0,0,0,"6a7a2bc58801"]},"key":"A.cells.C08.E08","value_sha256_short12":"c92478449127"},"B":{"line":{"lines":[2432,2432],"byte_range":[200538,202153],"five":[1615,1,0,0,"2c15a35c0dc7"]},"payload":{"lines":[2432,2432],"byte_range":[200551,202151],"five":[1600,0,0,0,"90a0f3a3ad7d"]},"key":"B.cells.C08.E08","value_sha256_short12":"5f66075020b8"}},"value":[3,"32",true,true,true,true,true,true],"output_type":"tuple","from_node":"layout","to_node":"memory","source_access":["obtained","obtained","obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C08.E09": {"coord":{"A":{"line":{"lines":[2387,2387],"byte_range":[147388,148493],"five":[1105,1,0,0,"358a9fefa8a0"]},"payload":{"lines":[2387,2387],"byte_range":[147397,148492],"five":[1095,0,0,0,"14611130406e"]},"key":"A.cells.C08.E09","value_sha256_short12":"b47ee2eb2c33"},"B":{"line":{"lines":[2453,2453],"byte_range":[227193,228499],"five":[1306,1,0,0,"2b2077143922"]},"payload":{"lines":[2453,2453],"byte_range":[227206,228497],"five":[1291,0,0,0,"4731990ebd32"]},"key":"B.cells.C08.E09","value_sha256_short12":"9c122dcd7403"}},"value":null,"output_type":"null","from_node":"layout","to_node":"io","source_access":["obtained","guard_failed","unvisited"],"first_cause":{"kind":"guard_mismatch","root":"A.cells.C08.E09.layout_matches","via":[],"actual":"MEM","allowed":["IO"]},"count":0,"payload_match":true}
  "C08.E10": {"coord":{"A":{"line":{"lines":[2388,2388],"byte_range":[148493,150397],"five":[1904,1,0,0,"87a552fc8183"]},"payload":{"lines":[2388,2388],"byte_range":[148502,150396],"five":[1894,0,0,0,"f696b3ec3bcf"]},"key":"A.cells.C08.E10","value_sha256_short12":"25d84214d4ad"},"B":{"line":{"lines":[2474,2474],"byte_range":[257632,259859],"five":[2227,1,0,0,"2135aba4eb9a"]},"payload":{"lines":[2474,2474],"byte_range":[257645,259857],"five":[2212,0,0,0,"025061805c50"]},"key":"B.cells.C08.E10","value_sha256_short12":"24fc30145608"}},"value":0,"output_type":"unsigned long","from_node":"layout","to_node":"residual","source_access":["obtained","obtained","obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C08.E11": {"coord":{"A":{"line":{"lines":[2389,2389],"byte_range":[150397,151262],"five":[865,1,0,0,"f397aef42f7a"]},"payload":{"lines":[2389,2389],"byte_range":[150406,151261],"five":[855,0,0,0,"c6db267eafbf"]},"key":"A.cells.C08.E11","value_sha256_short12":"b7e4177290ce"},"B":{"line":{"lines":[2495,2495],"byte_range":[288765,289775],"five":[1010,1,0,0,"0d0ca3c66a89"]},"payload":{"lines":[2495,2495],"byte_range":[288778,289773],"five":[995,0,0,0,"c2b4976675a4"]},"key":"B.cells.C08.E11","value_sha256_short12":"cd7bc7e9fbe0"}},"value":[false,true,true,false,false,true],"output_type":"tuple","from_node":"word","to_node":"generic","source_access":["obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C08.E12": {"coord":{"A":{"line":{"lines":[2390,2390],"byte_range":[151262,153116],"five":[1854,1,0,0,"8ae4bac61e34"]},"payload":{"lines":[2390,2390],"byte_range":[151271,153115],"five":[1844,0,0,0,"5942d0ad7cab"]},"key":"A.cells.C08.E12","value_sha256_short12":"a54d0b67dc12"},"B":{"line":{"lines":[2516,2516],"byte_range":[315713,317892],"five":[2179,1,0,0,"2860231c1bd9"]},"payload":{"lines":[2516,2516],"byte_range":[315726,317890],"five":[2164,0,0,0,"ec949a533546"]},"key":"B.cells.C08.E12","value_sha256_short12":"b85e34fbe009"}},"value":["SYSTEM_RAM",true,true],"output_type":"tuple","from_node":"type","to_node":"ram","source_access":["obtained","obtained","obtained","obtained","obtained","obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C09.E01": {"coord":{"A":{"line":{"lines":[2392,2392],"byte_range":[153123,153748],"five":[625,1,0,0,"5b782e931066"]},"payload":{"lines":[2392,2392],"byte_range":[153132,153747],"five":[615,0,0,0,"aa3900d13ec7"]},"key":"A.cells.C09.E01","value_sha256_short12":"afbc3623e295"},"B":{"line":{"lines":[2286,2286],"byte_range":[43747,44495],"five":[748,1,0,0,"4cb72fae7590"]},"payload":{"lines":[2286,2286],"byte_range":[43760,44493],"five":[733,0,0,0,"4fc1fe1f1b5f"]},"key":"B.cells.C09.E01","value_sha256_short12":"76cc38ca97b9"}},"value":"V0","output_type":"enum","from_node":"case","to_node":"view","source_access":["obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C09.E02": {"coord":{"A":{"line":{"lines":[2393,2393],"byte_range":[153748,154692],"five":[944,1,0,0,"6af3622057b6"]},"payload":{"lines":[2393,2393],"byte_range":[153757,154691],"five":[934,0,0,0,"6489b769ad12"]},"key":"A.cells.C09.E02","value_sha256_short12":"6ed921933811"},"B":{"line":{"lines":[2307,2307],"byte_range":[60435,61544],"five":[1109,1,0,0,"8f29789fcafc"]},"payload":{"lines":[2307,2307],"byte_range":[60448,61542],"five":[1094,0,0,0,"4eee2b5bfe61"]},"key":"B.cells.C09.E02","value_sha256_short12":"5e011a2486f1"}},"value":8720,"output_type":"unsigned long","from_node":"view","to_node":"word","source_access":["obtained","obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C09.E03": {"coord":{"A":{"line":{"lines":[2394,2394],"byte_range":[154692,155561],"five":[869,1,0,0,"c795997c2856"]},"payload":{"lines":[2394,2394],"byte_range":[154701,155560],"five":[859,0,0,0,"e010d708f38a"]},"key":"A.cells.C09.E03","value_sha256_short12":"eeda840854db"},"B":{"line":{"lines":[2328,2328],"byte_range":[79937,80959],"five":[1022,1,0,0,"d684bdcce834"]},"payload":{"lines":[2328,2328],"byte_range":[79950,80957],"five":[1007,0,0,0,"7071f8cd12e7"]},"key":"B.cells.C09.E03","value_sha256_short12":"4fd5086dc657"}},"value":[512,"MEM"],"output_type":"tuple","from_node":"word","to_node":"type","source_access":["obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C09.E04": {"coord":{"A":{"line":{"lines":[2395,2395],"byte_range":[155561,156275],"five":[714,1,0,0,"fb7e5537d61f"]},"payload":{"lines":[2395,2395],"byte_range":[155570,156274],"five":[704,0,0,0,"c1e74459888e"]},"key":"A.cells.C09.E04","value_sha256_short12":"a49c2ae1a174"},"B":{"line":{"lines":[2349,2349],"byte_range":[97093,97932],"five":[839,1,0,0,"14a3987ec6eb"]},"payload":{"lines":[2349,2349],"byte_range":[97106,97930],"five":[824,0,0,0,"0dc2ebec28f3"]},"key":"B.cells.C09.E04","value_sha256_short12":"cdf203a475cc"}},"value":16,"output_type":"unsigned long","from_node":"word","to_node":"octet","source_access":["obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C09.E05": {"coord":{"A":{"line":{"lines":[2396,2396],"byte_range":[156275,157606],"five":[1331,1,0,0,"38406f3c35ae"]},"payload":{"lines":[2396,2396],"byte_range":[156284,157605],"five":[1321,0,0,0,"c8cba9523c23"]},"key":"A.cells.C09.E05","value_sha256_short12":"1057cb5e2652"},"B":{"line":{"lines":[2370,2370],"byte_range":[118260,119828],"five":[1568,1,0,0,"c3d162664c99"]},"payload":{"lines":[2370,2370],"byte_range":[118273,119826],"five":[1553,0,0,0,"ee8a5a35d454"]},"key":"B.cells.C09.E05","value_sha256_short12":"4a038b30afd2"}},"value":"MEM","output_type":"enum","from_node":"type","to_node":"layout","source_access":["obtained","obtained","obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C09.E06": {"coord":{"A":{"line":{"lines":[2397,2397],"byte_range":[157606,158794],"five":[1188,1,0,0,"09e30a36503d"]},"payload":{"lines":[2397,2397],"byte_range":[157615,158793],"five":[1178,0,0,0,"549a8fcea046"]},"key":"A.cells.C09.E06","value_sha256_short12":"f7f89b068e5a"},"B":{"line":{"lines":[2391,2391],"byte_range":[145814,147219],"five":[1405,1,0,0,"f1a362d04766"]},"payload":{"lines":[2391,2391],"byte_range":[145827,147217],"five":[1390,0,0,0,"44357d69b392"]},"key":"B.cells.C09.E06","value_sha256_short12":"f5387d5e8c05"}},"value":null,"output_type":"null","from_node":"layout","to_node":"irq","source_access":["obtained","guard_failed","unvisited"],"first_cause":{"kind":"guard_mismatch","root":"A.cells.C09.E06.layout_matches","via":[],"actual":"MEM","allowed":["IRQ"]},"count":0,"payload_match":true}
  "C09.E07": {"coord":{"A":{"line":{"lines":[2398,2398],"byte_range":[158794,160127],"five":[1333,1,0,0,"54d88ce0f634"]},"payload":{"lines":[2398,2398],"byte_range":[158803,160126],"five":[1323,0,0,0,"7e3e2d7146d9"]},"key":"A.cells.C09.E07","value_sha256_short12":"40b68b2d008f"},"B":{"line":{"lines":[2412,2412],"byte_range":[173402,174972],"five":[1570,1,0,0,"a004586dbf95"]},"payload":{"lines":[2412,2412],"byte_range":[173415,174970],"five":[1555,0,0,0,"2287f95f97b3"]},"key":"B.cells.C09.E07","value_sha256_short12":"053ffa8c6228"}},"value":null,"output_type":"null","from_node":"layout","to_node":"dma","source_access":["obtained","guard_failed","unvisited"],"first_cause":{"kind":"guard_mismatch","root":"A.cells.C09.E07.layout_matches","via":[],"actual":"MEM","allowed":["DMA"]},"count":0,"payload_match":true}
  "C09.E08": {"coord":{"A":{"line":{"lines":[2399,2399],"byte_range":[160127,161522],"five":[1395,1,0,0,"f65189afdc0c"]},"payload":{"lines":[2399,2399],"byte_range":[160136,161521],"five":[1385,0,0,0,"c23fac3c3bd0"]},"key":"A.cells.C09.E08","value_sha256_short12":"6eeebf87839e"},"B":{"line":{"lines":[2433,2433],"byte_range":[202153,203783],"five":[1630,1,0,0,"90b4e63007a4"]},"payload":{"lines":[2433,2433],"byte_range":[202166,203781],"five":[1615,0,0,0,"8a6482bb88ca"]},"key":"B.cells.C09.E08","value_sha256_short12":"de8385df74a0"}},"value":[2,"8+16",false,false,false,false,false,false],"output_type":"tuple","from_node":"layout","to_node":"memory","source_access":["obtained","obtained","obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C09.E09": {"coord":{"A":{"line":{"lines":[2400,2400],"byte_range":[161522,162627],"five":[1105,1,0,0,"753f38178c77"]},"payload":{"lines":[2400,2400],"byte_range":[161531,162626],"five":[1095,0,0,0,"1f9fe646b879"]},"key":"A.cells.C09.E09","value_sha256_short12":"fbdea8e9a02d"},"B":{"line":{"lines":[2454,2454],"byte_range":[228499,229805],"five":[1306,1,0,0,"483befba2fdf"]},"payload":{"lines":[2454,2454],"byte_range":[228512,229803],"five":[1291,0,0,0,"aa1b8683de13"]},"key":"B.cells.C09.E09","value_sha256_short12":"ebbfd27ff4fb"}},"value":null,"output_type":"null","from_node":"layout","to_node":"io","source_access":["obtained","guard_failed","unvisited"],"first_cause":{"kind":"guard_mismatch","root":"A.cells.C09.E09.layout_matches","via":[],"actual":"MEM","allowed":["IO"]},"count":0,"payload_match":true}
  "C09.E10": {"coord":{"A":{"line":{"lines":[2401,2401],"byte_range":[162627,164530],"five":[1903,1,0,0,"009c0763349a"]},"payload":{"lines":[2401,2401],"byte_range":[162636,164529],"five":[1893,0,0,0,"305b76ee9da1"]},"key":"A.cells.C09.E10","value_sha256_short12":"589348783866"},"B":{"line":{"lines":[2475,2475],"byte_range":[259859,262085],"five":[2226,1,0,0,"879d72addd86"]},"payload":{"lines":[2475,2475],"byte_range":[259872,262083],"five":[2211,0,0,0,"e81db65bc01d"]},"key":"B.cells.C09.E10","value_sha256_short12":"40d7684476de"}},"value":0,"output_type":"unsigned long","from_node":"layout","to_node":"residual","source_access":["obtained","obtained","obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C09.E11": {"coord":{"A":{"line":{"lines":[2402,2402],"byte_range":[164530,165393],"five":[863,1,0,0,"e677857a76a9"]},"payload":{"lines":[2402,2402],"byte_range":[164539,165392],"five":[853,0,0,0,"27ea24db131f"]},"key":"A.cells.C09.E11","value_sha256_short12":"99d7a46b75d1"},"B":{"line":{"lines":[2496,2496],"byte_range":[289775,290783],"five":[1008,1,0,0,"80e020617b8c"]},"payload":{"lines":[2496,2496],"byte_range":[289788,290781],"five":[993,0,0,0,"5cf19265afa2"]},"key":"B.cells.C09.E11","value_sha256_short12":"1579e4976351"}},"value":[true,false,false,false,false,false],"output_type":"tuple","from_node":"word","to_node":"generic","source_access":["obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C09.E12": {"coord":{"A":{"line":{"lines":[2403,2403],"byte_range":[165393,167286],"five":[1893,1,0,0,"f6b6f3743a44"]},"payload":{"lines":[2403,2403],"byte_range":[165402,167285],"five":[1883,0,0,0,"fd861638ff42"]},"key":"A.cells.C09.E12","value_sha256_short12":"51a8ca5be108"},"B":{"line":{"lines":[2517,2517],"byte_range":[317892,320114],"five":[2222,1,0,0,"000ae1ed75ad"]},"payload":{"lines":[2517,2517],"byte_range":[317905,320112],"five":[2207,0,0,0,"8c0d35850fc0"]},"key":"B.cells.C09.E12","value_sha256_short12":"737b54c3325d"}},"value":"MEM_NO_SYSRAM","output_type":"enum","from_node":"type","to_node":"ram","source_access":["obtained","obtained","obtained","guard_failed","unvisited","unvisited"],"first_cause":null,"count":1,"payload_match":true}
  "C10.E01": {"coord":{"A":{"line":{"lines":[2405,2405],"byte_range":[167293,167918],"five":[625,1,0,0,"529fe16a1837"]},"payload":{"lines":[2405,2405],"byte_range":[167302,167917],"five":[615,0,0,0,"24c5cc116124"]},"key":"A.cells.C10.E01","value_sha256_short12":"9947e3757543"},"B":{"line":{"lines":[2287,2287],"byte_range":[44495,45243],"five":[748,1,0,0,"9f6bb5d4407c"]},"payload":{"lines":[2287,2287],"byte_range":[44508,45241],"five":[733,0,0,0,"621dab2d7b49"]},"key":"B.cells.C10.E01","value_sha256_short12":"877336b22cbc"}},"value":"V1","output_type":"enum","from_node":"case","to_node":"view","source_access":["obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C10.E02": {"coord":{"A":{"line":{"lines":[2406,2406],"byte_range":[167918,168859],"five":[941,1,0,0,"4130c0af30ee"]},"payload":{"lines":[2406,2406],"byte_range":[167927,168858],"five":[931,0,0,0,"4f98283e3ce5"]},"key":"A.cells.C10.E02","value_sha256_short12":"37790c8482f2"},"B":{"line":{"lines":[2308,2308],"byte_range":[61544,62650],"five":[1106,1,0,0,"374312e3d5e8"]},"payload":{"lines":[2308,2308],"byte_range":[61557,62648],"five":[1091,0,0,0,"8557cbe22501"]},"key":"B.cells.C10.E02","value_sha256_short12":"1de3aed487d0"}},"value":520,"output_type":"unsigned long","from_node":"view","to_node":"word","source_access":["obtained","obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C10.E03": {"coord":{"A":{"line":{"lines":[2407,2407],"byte_range":[168859,169727],"five":[868,1,0,0,"36547e8e159f"]},"payload":{"lines":[2407,2407],"byte_range":[168868,169726],"five":[858,0,0,0,"7f7bf0d40949"]},"key":"A.cells.C10.E03","value_sha256_short12":"e9ebe936a63b"},"B":{"line":{"lines":[2329,2329],"byte_range":[80959,81980],"five":[1021,1,0,0,"9cd2b18f12bb"]},"payload":{"lines":[2329,2329],"byte_range":[80972,81978],"five":[1006,0,0,0,"4f843416fe7f"]},"key":"B.cells.C10.E03","value_sha256_short12":"88e8c9685e11"}},"value":[512,"MEM"],"output_type":"tuple","from_node":"word","to_node":"type","source_access":["obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C10.E04": {"coord":{"A":{"line":{"lines":[2408,2408],"byte_range":[169727,170438],"five":[711,1,0,0,"2ff655794db4"]},"payload":{"lines":[2408,2408],"byte_range":[169736,170437],"five":[701,0,0,0,"9442c13f8b05"]},"key":"A.cells.C10.E04","value_sha256_short12":"397d2ba0d678"},"B":{"line":{"lines":[2350,2350],"byte_range":[97932,98768],"five":[836,1,0,0,"afb69b21667a"]},"payload":{"lines":[2350,2350],"byte_range":[97945,98766],"five":[821,0,0,0,"94e8747a825c"]},"key":"B.cells.C10.E04","value_sha256_short12":"b4235a5adbc2"}},"value":8,"output_type":"unsigned long","from_node":"word","to_node":"octet","source_access":["obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C10.E05": {"coord":{"A":{"line":{"lines":[2409,2409],"byte_range":[170438,171769],"five":[1331,1,0,0,"0d09c91d37d7"]},"payload":{"lines":[2409,2409],"byte_range":[170447,171768],"five":[1321,0,0,0,"cbbc8bef6b31"]},"key":"A.cells.C10.E05","value_sha256_short12":"fd4982d1f5f5"},"B":{"line":{"lines":[2371,2371],"byte_range":[119828,121396],"five":[1568,1,0,0,"8d50eceb9096"]},"payload":{"lines":[2371,2371],"byte_range":[119841,121394],"five":[1553,0,0,0,"962310a68528"]},"key":"B.cells.C10.E05","value_sha256_short12":"23e49819c090"}},"value":"MEM","output_type":"enum","from_node":"type","to_node":"layout","source_access":["obtained","obtained","obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C10.E06": {"coord":{"A":{"line":{"lines":[2410,2410],"byte_range":[171769,172957],"five":[1188,1,0,0,"4008f76d2b17"]},"payload":{"lines":[2410,2410],"byte_range":[171778,172956],"five":[1178,0,0,0,"5d3afe68c0e3"]},"key":"A.cells.C10.E06","value_sha256_short12":"f32b5285d939"},"B":{"line":{"lines":[2392,2392],"byte_range":[147219,148624],"five":[1405,1,0,0,"bbed38becfe2"]},"payload":{"lines":[2392,2392],"byte_range":[147232,148622],"five":[1390,0,0,0,"7dc2feafb84b"]},"key":"B.cells.C10.E06","value_sha256_short12":"fcf8c3b7a7c0"}},"value":null,"output_type":"null","from_node":"layout","to_node":"irq","source_access":["obtained","guard_failed","unvisited"],"first_cause":{"kind":"guard_mismatch","root":"A.cells.C10.E06.layout_matches","via":[],"actual":"MEM","allowed":["IRQ"]},"count":0,"payload_match":true}
  "C10.E07": {"coord":{"A":{"line":{"lines":[2411,2411],"byte_range":[172957,174290],"five":[1333,1,0,0,"affb378cfdc0"]},"payload":{"lines":[2411,2411],"byte_range":[172966,174289],"five":[1323,0,0,0,"bb67ed865fe9"]},"key":"A.cells.C10.E07","value_sha256_short12":"459b92a5733b"},"B":{"line":{"lines":[2413,2413],"byte_range":[174972,176542],"five":[1570,1,0,0,"faee2979b0d4"]},"payload":{"lines":[2413,2413],"byte_range":[174985,176540],"five":[1555,0,0,0,"750446884b1f"]},"key":"B.cells.C10.E07","value_sha256_short12":"e93ccbd83e31"}},"value":null,"output_type":"null","from_node":"layout","to_node":"dma","source_access":["obtained","guard_failed","unvisited"],"first_cause":{"kind":"guard_mismatch","root":"A.cells.C10.E07.layout_matches","via":[],"actual":"MEM","allowed":["DMA"]},"count":0,"payload_match":true}
  "C10.E08": {"coord":{"A":{"line":{"lines":[2412,2412],"byte_range":[174290,175680],"five":[1390,1,0,0,"d0d0d167bd68"]},"payload":{"lines":[2412,2412],"byte_range":[174299,175679],"five":[1380,0,0,0,"cd0ee5045d7e"]},"key":"A.cells.C10.E08","value_sha256_short12":"19e8207b53b6"},"B":{"line":{"lines":[2434,2434],"byte_range":[203783,205408],"five":[1625,1,0,0,"870026dda6db"]},"payload":{"lines":[2434,2434],"byte_range":[203796,205406],"five":[1610,0,0,0,"6d2ce26a5fa9"]},"key":"B.cells.C10.E08","value_sha256_short12":"ccd05fd6ede7"}},"value":[1,"16",false,false,false,false,false,false],"output_type":"tuple","from_node":"layout","to_node":"memory","source_access":["obtained","obtained","obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C10.E09": {"coord":{"A":{"line":{"lines":[2413,2413],"byte_range":[175680,176785],"five":[1105,1,0,0,"8e6e0801c07f"]},"payload":{"lines":[2413,2413],"byte_range":[175689,176784],"five":[1095,0,0,0,"b34d18782d76"]},"key":"A.cells.C10.E09","value_sha256_short12":"14225ab3180f"},"B":{"line":{"lines":[2455,2455],"byte_range":[229805,231111],"five":[1306,1,0,0,"988a8c54d75a"]},"payload":{"lines":[2455,2455],"byte_range":[229818,231109],"five":[1291,0,0,0,"258958f2b300"]},"key":"B.cells.C10.E09","value_sha256_short12":"a0a1a984a76b"}},"value":null,"output_type":"null","from_node":"layout","to_node":"io","source_access":["obtained","guard_failed","unvisited"],"first_cause":{"kind":"guard_mismatch","root":"A.cells.C10.E09.layout_matches","via":[],"actual":"MEM","allowed":["IO"]},"count":0,"payload_match":true}
  "C10.E10": {"coord":{"A":{"line":{"lines":[2414,2414],"byte_range":[176785,178687],"five":[1902,1,0,0,"4b76f121f8ea"]},"payload":{"lines":[2414,2414],"byte_range":[176794,178686],"five":[1892,0,0,0,"e0e9ca77e31b"]},"key":"A.cells.C10.E10","value_sha256_short12":"babd94e6bdce"},"B":{"line":{"lines":[2476,2476],"byte_range":[262085,264310],"five":[2225,1,0,0,"906ea4e36772"]},"payload":{"lines":[2476,2476],"byte_range":[262098,264308],"five":[2210,0,0,0,"c9ca6c6de44f"]},"key":"B.cells.C10.E10","value_sha256_short12":"4e5a594ef955"}},"value":0,"output_type":"unsigned long","from_node":"layout","to_node":"residual","source_access":["obtained","obtained","obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C10.E11": {"coord":{"A":{"line":{"lines":[2415,2415],"byte_range":[178687,179551],"five":[864,1,0,0,"50d6d53138d2"]},"payload":{"lines":[2415,2415],"byte_range":[178696,179550],"five":[854,0,0,0,"0d6b561e7d22"]},"key":"A.cells.C10.E11","value_sha256_short12":"8622ce0e90c6"},"B":{"line":{"lines":[2497,2497],"byte_range":[290783,291792],"five":[1009,1,0,0,"e4ebdf21b471"]},"payload":{"lines":[2497,2497],"byte_range":[290796,291790],"five":[994,0,0,0,"80a6e4ba33d3"]},"key":"B.cells.C10.E11","value_sha256_short12":"d6d559e2a2ef"}},"value":[false,false,false,false,false,false],"output_type":"tuple","from_node":"word","to_node":"generic","source_access":["obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C10.E12": {"coord":{"A":{"line":{"lines":[2416,2416],"byte_range":[179551,181443],"five":[1892,1,0,0,"2032c24b888d"]},"payload":{"lines":[2416,2416],"byte_range":[179560,181442],"five":[1882,0,0,0,"ecf7ed377c69"]},"key":"A.cells.C10.E12","value_sha256_short12":"2ca30ceabc5e"},"B":{"line":{"lines":[2518,2518],"byte_range":[320114,322335],"five":[2221,1,0,0,"e4795a3af22c"]},"payload":{"lines":[2518,2518],"byte_range":[320127,322333],"five":[2206,0,0,0,"4b0aad48045d"]},"key":"B.cells.C10.E12","value_sha256_short12":"c5f12d2e1f1d"}},"value":"MEM_NO_SYSRAM","output_type":"enum","from_node":"type","to_node":"ram","source_access":["obtained","obtained","obtained","guard_failed","unvisited","unvisited"],"first_cause":null,"count":1,"payload_match":true}
  "C11.E01": {"coord":{"A":{"line":{"lines":[2418,2418],"byte_range":[181450,182075],"five":[625,1,0,0,"587e33e20cff"]},"payload":{"lines":[2418,2418],"byte_range":[181459,182074],"five":[615,0,0,0,"df95685d7bf4"]},"key":"A.cells.C11.E01","value_sha256_short12":"e326eee1f490"},"B":{"line":{"lines":[2288,2288],"byte_range":[45243,45991],"five":[748,1,0,0,"becc203368a7"]},"payload":{"lines":[2288,2288],"byte_range":[45256,45989],"five":[733,0,0,0,"1ce33e4e4aea"]},"key":"B.cells.C11.E01","value_sha256_short12":"da3f9677b37d"}},"value":"V0","output_type":"enum","from_node":"case","to_node":"view","source_access":["obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C11.E02": {"coord":{"A":{"line":{"lines":[2419,2419],"byte_range":[182075,183016],"five":[941,1,0,0,"c01c52adfeb5"]},"payload":{"lines":[2419,2419],"byte_range":[182084,183015],"five":[931,0,0,0,"a8f98e227619"]},"key":"A.cells.C11.E02","value_sha256_short12":"f7216944c3f2"},"B":{"line":{"lines":[2309,2309],"byte_range":[62650,63756],"five":[1106,1,0,0,"b04c00e97b09"]},"payload":{"lines":[2309,2309],"byte_range":[62663,63754],"five":[1091,0,0,0,"c13cb5d5d1ec"]},"key":"B.cells.C11.E02","value_sha256_short12":"3b85c2056d59"}},"value":421,"output_type":"unsigned long","from_node":"view","to_node":"word","source_access":["obtained","obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C11.E03": {"coord":{"A":{"line":{"lines":[2420,2420],"byte_range":[183016,183882],"five":[866,1,0,0,"4eaf77ff2fc3"]},"payload":{"lines":[2420,2420],"byte_range":[183025,183881],"five":[856,0,0,0,"1fb23b5be0f2"]},"key":"A.cells.C11.E03","value_sha256_short12":"36b740fcb408"},"B":{"line":{"lines":[2330,2330],"byte_range":[81980,82999],"five":[1019,1,0,0,"656010f0f2e0"]},"payload":{"lines":[2330,2330],"byte_range":[81993,82997],"five":[1004,0,0,0,"e5f6d0a780de"]},"key":"B.cells.C11.E03","value_sha256_short12":"97088afb2094"}},"value":[256,"IO"],"output_type":"tuple","from_node":"word","to_node":"type","source_access":["obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C11.E04": {"coord":{"A":{"line":{"lines":[2421,2421],"byte_range":[183882,184597],"five":[715,1,0,0,"03fa8a735ba4"]},"payload":{"lines":[2421,2421],"byte_range":[183891,184596],"five":[705,0,0,0,"eaafb5847fa3"]},"key":"A.cells.C11.E04","value_sha256_short12":"adbc4a3a2337"},"B":{"line":{"lines":[2351,2351],"byte_range":[98768,99608],"five":[840,1,0,0,"e335d5250943"]},"payload":{"lines":[2351,2351],"byte_range":[98781,99606],"five":[825,0,0,0,"fc9cdb3e4429"]},"key":"B.cells.C11.E04","value_sha256_short12":"cf9c19f6cf4b"}},"value":165,"output_type":"unsigned long","from_node":"word","to_node":"octet","source_access":["obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C11.E05": {"coord":{"A":{"line":{"lines":[2422,2422],"byte_range":[184597,185925],"five":[1328,1,0,0,"1d88fb447a36"]},"payload":{"lines":[2422,2422],"byte_range":[184606,185924],"five":[1318,0,0,0,"9f8be83a499d"]},"key":"A.cells.C11.E05","value_sha256_short12":"afdf6097dde2"},"B":{"line":{"lines":[2372,2372],"byte_range":[121396,122961],"five":[1565,1,0,0,"f240fae0c70c"]},"payload":{"lines":[2372,2372],"byte_range":[121409,122959],"five":[1550,0,0,0,"2be7cdccc88b"]},"key":"B.cells.C11.E05","value_sha256_short12":"6ac4719626d6"}},"value":"IO","output_type":"enum","from_node":"type","to_node":"layout","source_access":["obtained","obtained","obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C11.E06": {"coord":{"A":{"line":{"lines":[2423,2423],"byte_range":[185925,187111],"five":[1186,1,0,0,"d68247ad8dd6"]},"payload":{"lines":[2423,2423],"byte_range":[185934,187110],"five":[1176,0,0,0,"62854e92a934"]},"key":"A.cells.C11.E06","value_sha256_short12":"2d6286a2e5fb"},"B":{"line":{"lines":[2393,2393],"byte_range":[148624,150027],"five":[1403,1,0,0,"321f87d39891"]},"payload":{"lines":[2393,2393],"byte_range":[148637,150025],"five":[1388,0,0,0,"decd818a3b05"]},"key":"B.cells.C11.E06","value_sha256_short12":"93bd1a2b9ff5"}},"value":null,"output_type":"null","from_node":"layout","to_node":"irq","source_access":["obtained","guard_failed","unvisited"],"first_cause":{"kind":"guard_mismatch","root":"A.cells.C11.E06.layout_matches","via":[],"actual":"IO","allowed":["IRQ"]},"count":0,"payload_match":true}
  "C11.E07": {"coord":{"A":{"line":{"lines":[2424,2424],"byte_range":[187111,188442],"five":[1331,1,0,0,"ee6e6e0bef02"]},"payload":{"lines":[2424,2424],"byte_range":[187120,188441],"five":[1321,0,0,0,"f1fdc4d02e49"]},"key":"A.cells.C11.E07","value_sha256_short12":"f09a6a66803a"},"B":{"line":{"lines":[2414,2414],"byte_range":[176542,178110],"five":[1568,1,0,0,"723a636eee7f"]},"payload":{"lines":[2414,2414],"byte_range":[176555,178108],"five":[1553,0,0,0,"38f94d71ea29"]},"key":"B.cells.C11.E07","value_sha256_short12":"0e23869c2b7e"}},"value":null,"output_type":"null","from_node":"layout","to_node":"dma","source_access":["obtained","guard_failed","unvisited"],"first_cause":{"kind":"guard_mismatch","root":"A.cells.C11.E07.layout_matches","via":[],"actual":"IO","allowed":["DMA"]},"count":0,"payload_match":true}
  "C11.E08": {"coord":{"A":{"line":{"lines":[2425,2425],"byte_range":[188442,189735],"five":[1293,1,0,0,"15a868bcde49"]},"payload":{"lines":[2425,2425],"byte_range":[188451,189734],"five":[1283,0,0,0,"c12d6c2c254f"]},"key":"A.cells.C11.E08","value_sha256_short12":"c0cd1c2a76ef"},"B":{"line":{"lines":[2435,2435],"byte_range":[205408,206934],"five":[1526,1,0,0,"c29a6c09ec61"]},"payload":{"lines":[2435,2435],"byte_range":[205421,206932],"five":[1511,0,0,0,"0564324a6c96"]},"key":"B.cells.C11.E08","value_sha256_short12":"537ebc0e02db"}},"value":null,"output_type":"null","from_node":"layout","to_node":"memory","source_access":["obtained","guard_failed","unvisited"],"first_cause":{"kind":"guard_mismatch","root":"A.cells.C11.E08.layout_matches","via":[],"actual":"IO","allowed":["MEM"]},"count":0,"payload_match":true}
  "C11.E09": {"coord":{"A":{"line":{"lines":[2426,2426],"byte_range":[189735,190839],"five":[1104,1,0,0,"80ace256e2ad"]},"payload":{"lines":[2426,2426],"byte_range":[189744,190838],"five":[1094,0,0,0,"55afa8b37a98"]},"key":"A.cells.C11.E09","value_sha256_short12":"e34cce8c848b"},"B":{"line":{"lines":[2456,2456],"byte_range":[231111,232414],"five":[1303,1,0,0,"6e56775bb4fb"]},"payload":{"lines":[2456,2456],"byte_range":[231124,232412],"five":[1288,0,0,0,"bc8dff7f19f5"]},"key":"B.cells.C11.E09","value_sha256_short12":"46b28e533762"}},"value":[true,false,true],"output_type":"tuple","from_node":"layout","to_node":"io","source_access":["obtained","obtained","obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C11.E10": {"coord":{"A":{"line":{"lines":[2427,2427],"byte_range":[190839,192714],"five":[1875,1,0,0,"13bd1cdca54e"]},"payload":{"lines":[2427,2427],"byte_range":[190848,192713],"five":[1865,0,0,0,"568d0a372400"]},"key":"A.cells.C11.E10","value_sha256_short12":"69cd544c6ede"},"B":{"line":{"lines":[2477,2477],"byte_range":[264310,266508],"five":[2198,1,0,0,"cfa5074a541a"]},"payload":{"lines":[2477,2477],"byte_range":[264323,266506],"five":[2183,0,0,0,"4d6c3070bc04"]},"key":"B.cells.C11.E10","value_sha256_short12":"68d39111d8c1"}},"value":160,"output_type":"unsigned long","from_node":"layout","to_node":"residual","source_access":["obtained","obtained","obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C11.E11": {"coord":{"A":{"line":{"lines":[2428,2428],"byte_range":[192714,193578],"five":[864,1,0,0,"8c8c8b520d6f"]},"payload":{"lines":[2428,2428],"byte_range":[192723,193577],"five":[854,0,0,0,"f74de514a293"]},"key":"A.cells.C11.E11","value_sha256_short12":"4cf93fb7362b"},"B":{"line":{"lines":[2498,2498],"byte_range":[291792,292801],"five":[1009,1,0,0,"e2ee0228ad7a"]},"payload":{"lines":[2498,2498],"byte_range":[291805,292799],"five":[994,0,0,0,"b698a0e1311a"]},"key":"B.cells.C11.E11","value_sha256_short12":"9e0b1a1b3204"}},"value":[false,false,false,false,false,false],"output_type":"tuple","from_node":"word","to_node":"generic","source_access":["obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C11.E12": {"coord":{"A":{"line":{"lines":[2429,2429],"byte_range":[193578,195487],"five":[1909,1,0,0,"0a782a9cc19a"]},"payload":{"lines":[2429,2429],"byte_range":[193587,195486],"five":[1899,0,0,0,"2d4bf8397968"]},"key":"A.cells.C11.E12","value_sha256_short12":"441709b864e1"},"B":{"line":{"lines":[2519,2519],"byte_range":[322335,324577],"five":[2242,1,0,0,"2d45b0119c5d"]},"payload":{"lines":[2519,2519],"byte_range":[322348,324575],"five":[2227,0,0,0,"59b0f0c7a45c"]},"key":"B.cells.C11.E12","value_sha256_short12":"ace2ae8f4cdc"}},"value":"NOT_MEM","output_type":"enum","from_node":"type","to_node":"ram","source_access":["obtained","guard_failed","unvisited","unvisited","unvisited","unvisited"],"first_cause":null,"count":1,"payload_match":true}
  "C12.E01": {"coord":{"A":{"line":{"lines":[2431,2431],"byte_range":[195494,196119],"five":[625,1,0,0,"cf79c098db4f"]},"payload":{"lines":[2431,2431],"byte_range":[195503,196118],"five":[615,0,0,0,"37c99c0197cb"]},"key":"A.cells.C12.E01","value_sha256_short12":"c56b5a62673c"},"B":{"line":{"lines":[2289,2289],"byte_range":[45991,46739],"five":[748,1,0,0,"67e10835b1e4"]},"payload":{"lines":[2289,2289],"byte_range":[46004,46737],"five":[733,0,0,0,"117d98c7e474"]},"key":"B.cells.C12.E01","value_sha256_short12":"3b8c7179853c"}},"value":"V1","output_type":"enum","from_node":"case","to_node":"view","source_access":["obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C12.E02": {"coord":{"A":{"line":{"lines":[2432,2432],"byte_range":[196119,197060],"five":[941,1,0,0,"a9a24fd3670e"]},"payload":{"lines":[2432,2432],"byte_range":[196128,197059],"five":[931,0,0,0,"b0c8c825292d"]},"key":"A.cells.C12.E02","value_sha256_short12":"e77ad034842d"},"B":{"line":{"lines":[2310,2310],"byte_range":[63756,64862],"five":[1106,1,0,0,"30e47e592132"]},"payload":{"lines":[2310,2310],"byte_range":[63769,64860],"five":[1091,0,0,0,"1d590eb95c5b"]},"key":"B.cells.C12.E02","value_sha256_short12":"24837f4fb087"}},"value":933,"output_type":"unsigned long","from_node":"view","to_node":"word","source_access":["obtained","obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C12.E03": {"coord":{"A":{"line":{"lines":[2433,2433],"byte_range":[197060,197928],"five":[868,1,0,0,"ccd9893c91aa"]},"payload":{"lines":[2433,2433],"byte_range":[197069,197927],"five":[858,0,0,0,"01a1bdaaaa88"]},"key":"A.cells.C12.E03","value_sha256_short12":"86fedde4392f"},"B":{"line":{"lines":[2331,2331],"byte_range":[82999,84020],"five":[1021,1,0,0,"f6d49c153c8d"]},"payload":{"lines":[2331,2331],"byte_range":[83012,84018],"five":[1006,0,0,0,"1775273c7aab"]},"key":"B.cells.C12.E03","value_sha256_short12":"7c7b91186c56"}},"value":[768,"REG"],"output_type":"tuple","from_node":"word","to_node":"type","source_access":["obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C12.E04": {"coord":{"A":{"line":{"lines":[2434,2434],"byte_range":[197928,198643],"five":[715,1,0,0,"3dd49bcaa3c5"]},"payload":{"lines":[2434,2434],"byte_range":[197937,198642],"five":[705,0,0,0,"922c5e8aa3a3"]},"key":"A.cells.C12.E04","value_sha256_short12":"9766fbcf9a71"},"B":{"line":{"lines":[2352,2352],"byte_range":[99608,100448],"five":[840,1,0,0,"7a495bd443dc"]},"payload":{"lines":[2352,2352],"byte_range":[99621,100446],"five":[825,0,0,0,"f7b726348964"]},"key":"B.cells.C12.E04","value_sha256_short12":"38afb1462520"}},"value":165,"output_type":"unsigned long","from_node":"word","to_node":"octet","source_access":["obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C12.E05": {"coord":{"A":{"line":{"lines":[2435,2435],"byte_range":[198643,200021],"five":[1378,1,0,0,"8797675cf3db"]},"payload":{"lines":[2435,2435],"byte_range":[198652,200020],"five":[1368,0,0,0,"cedb2801f638"]},"key":"A.cells.C12.E05","value_sha256_short12":"66d82d9bb592"},"B":{"line":{"lines":[2373,2373],"byte_range":[122961,124576],"five":[1615,1,0,0,"7975d48c8ce6"]},"payload":{"lines":[2373,2373],"byte_range":[122974,124574],"five":[1600,0,0,0,"dc4d2e10deac"]},"key":"B.cells.C12.E05","value_sha256_short12":"b568ea434a75"}},"value":"NO_PNP_LAYOUT","output_type":"enum","from_node":"type","to_node":"layout","source_access":["obtained","guard_failed","unvisited"],"first_cause":null,"count":1,"payload_match":true}
  "C12.E06": {"coord":{"A":{"line":{"lines":[2436,2436],"byte_range":[200021,201229],"five":[1208,1,0,0,"9d546908bffa"]},"payload":{"lines":[2436,2436],"byte_range":[200030,201228],"five":[1198,0,0,0,"e73f79d5a510"]},"key":"A.cells.C12.E06","value_sha256_short12":"0e6732813da2"},"B":{"line":{"lines":[2394,2394],"byte_range":[150027,151452],"five":[1425,1,0,0,"080592f008d0"]},"payload":{"lines":[2394,2394],"byte_range":[150040,151450],"five":[1410,0,0,0,"aa42f14f9153"]},"key":"B.cells.C12.E06","value_sha256_short12":"b56d9701b16e"}},"value":null,"output_type":"null","from_node":"layout","to_node":"irq","source_access":["obtained","guard_failed","unvisited"],"first_cause":{"kind":"guard_mismatch","root":"A.cells.C12.E06.layout_matches","via":[],"actual":"NO_PNP_LAYOUT","allowed":["IRQ"]},"count":0,"payload_match":true}
  "C12.E07": {"coord":{"A":{"line":{"lines":[2437,2437],"byte_range":[201229,202582],"five":[1353,1,0,0,"8baaaf2da56c"]},"payload":{"lines":[2437,2437],"byte_range":[201238,202581],"five":[1343,0,0,0,"78ed7303544f"]},"key":"A.cells.C12.E07","value_sha256_short12":"d6340526d904"},"B":{"line":{"lines":[2415,2415],"byte_range":[178110,179700],"five":[1590,1,0,0,"0fdc71f48567"]},"payload":{"lines":[2415,2415],"byte_range":[178123,179698],"five":[1575,0,0,0,"a4ba52547b4b"]},"key":"B.cells.C12.E07","value_sha256_short12":"eb4df8ee3dc9"}},"value":null,"output_type":"null","from_node":"layout","to_node":"dma","source_access":["obtained","guard_failed","unvisited"],"first_cause":{"kind":"guard_mismatch","root":"A.cells.C12.E07.layout_matches","via":[],"actual":"NO_PNP_LAYOUT","allowed":["DMA"]},"count":0,"payload_match":true}
  "C12.E08": {"coord":{"A":{"line":{"lines":[2438,2438],"byte_range":[202582,203897],"five":[1315,1,0,0,"4001e9aebb97"]},"payload":{"lines":[2438,2438],"byte_range":[202591,203896],"five":[1305,0,0,0,"9f717992e9c1"]},"key":"A.cells.C12.E08","value_sha256_short12":"2d0305a8793c"},"B":{"line":{"lines":[2436,2436],"byte_range":[206934,208482],"five":[1548,1,0,0,"2ce8fae086c4"]},"payload":{"lines":[2436,2436],"byte_range":[206947,208480],"five":[1533,0,0,0,"319761090f47"]},"key":"B.cells.C12.E08","value_sha256_short12":"e01f862b4799"}},"value":null,"output_type":"null","from_node":"layout","to_node":"memory","source_access":["obtained","guard_failed","unvisited"],"first_cause":{"kind":"guard_mismatch","root":"A.cells.C12.E08.layout_matches","via":[],"actual":"NO_PNP_LAYOUT","allowed":["MEM"]},"count":0,"payload_match":true}
  "C12.E09": {"coord":{"A":{"line":{"lines":[2439,2439],"byte_range":[203897,205022],"five":[1125,1,0,0,"a044fc123948"]},"payload":{"lines":[2439,2439],"byte_range":[203906,205021],"five":[1115,0,0,0,"6a1c803a37f2"]},"key":"A.cells.C12.E09","value_sha256_short12":"3cb6afd17cdb"},"B":{"line":{"lines":[2457,2457],"byte_range":[232414,233740],"five":[1326,1,0,0,"c221f13695cb"]},"payload":{"lines":[2457,2457],"byte_range":[232427,233738],"five":[1311,0,0,0,"a2454163f129"]},"key":"B.cells.C12.E09","value_sha256_short12":"784c4f1748a2"}},"value":null,"output_type":"null","from_node":"layout","to_node":"io","source_access":["obtained","guard_failed","unvisited"],"first_cause":{"kind":"guard_mismatch","root":"A.cells.C12.E09.layout_matches","via":[],"actual":"NO_PNP_LAYOUT","allowed":["IO"]},"count":0,"payload_match":true}
  "C12.E10": {"coord":{"A":{"line":{"lines":[2440,2440],"byte_range":[205022,206794],"five":[1772,1,0,0,"653192a3dd6d"]},"payload":{"lines":[2440,2440],"byte_range":[205031,206793],"five":[1762,0,0,0,"f6a68e95fd02"]},"key":"A.cells.C12.E10","value_sha256_short12":"6ea56fffd6b1"},"B":{"line":{"lines":[2478,2478],"byte_range":[266508,268611],"five":[2103,1,0,0,"0edbee963a5a"]},"payload":{"lines":[2478,2478],"byte_range":[266521,268609],"five":[2088,0,0,0,"e339b4f0d279"]},"key":"B.cells.C12.E10","value_sha256_short12":"f9227187f114"}},"value":null,"output_type":"null","from_node":"layout","to_node":"residual","source_access":["obtained","guard_failed","unvisited"],"first_cause":{"kind":"guard_mismatch","root":"A.cells.C12.E10.layout_matches","via":[],"actual":"NO_PNP_LAYOUT","allowed":["IRQ","DMA","MEM","IO"]},"count":0,"payload_match":true}
  "C12.E11": {"coord":{"A":{"line":{"lines":[2441,2441],"byte_range":[206794,207658],"five":[864,1,0,0,"9050b3b28797"]},"payload":{"lines":[2441,2441],"byte_range":[206803,207657],"five":[854,0,0,0,"0e62ae1bd967"]},"key":"A.cells.C12.E11","value_sha256_short12":"5c2f76023faa"},"B":{"line":{"lines":[2499,2499],"byte_range":[292801,293810],"five":[1009,1,0,0,"8327571117b7"]},"payload":{"lines":[2499,2499],"byte_range":[292814,293808],"five":[994,0,0,0,"4558d23f0d7e"]},"key":"B.cells.C12.E11","value_sha256_short12":"d0f64a56f463"}},"value":[false,false,false,false,false,false],"output_type":"tuple","from_node":"word","to_node":"generic","source_access":["obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C12.E12": {"coord":{"A":{"line":{"lines":[2442,2442],"byte_range":[207658,209568],"five":[1910,1,0,0,"679058a95f43"]},"payload":{"lines":[2442,2442],"byte_range":[207667,209567],"five":[1900,0,0,0,"cd525977cc41"]},"key":"A.cells.C12.E12","value_sha256_short12":"47a4120ee757"},"B":{"line":{"lines":[2520,2520],"byte_range":[324577,326820],"five":[2243,1,0,0,"2d4d8e69f071"]},"payload":{"lines":[2520,2520],"byte_range":[324590,326818],"five":[2228,0,0,0,"ec2067de86e6"]},"key":"B.cells.C12.E12","value_sha256_short12":"07e8057a7815"}},"value":"NOT_MEM","output_type":"enum","from_node":"type","to_node":"ram","source_access":["obtained","guard_failed","unvisited","unvisited","unvisited","unvisited"],"first_cause":null,"count":1,"payload_match":true}
  "C13.E01": {"coord":{"A":{"line":{"lines":[2444,2444],"byte_range":[209575,210200],"five":[625,1,0,0,"2d4b638a949c"]},"payload":{"lines":[2444,2444],"byte_range":[209584,210199],"five":[615,0,0,0,"1e5efea31d83"]},"key":"A.cells.C13.E01","value_sha256_short12":"afd20d393d31"},"B":{"line":{"lines":[2290,2290],"byte_range":[46739,47487],"five":[748,1,0,0,"053388590562"]},"payload":{"lines":[2290,2290],"byte_range":[46752,47485],"five":[733,0,0,0,"70a85a4c58f5"]},"key":"B.cells.C13.E01","value_sha256_short12":"98cc9a581d35"}},"value":"V0","output_type":"enum","from_node":"case","to_node":"view","source_access":["obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C13.E02": {"coord":{"A":{"line":{"lines":[2445,2445],"byte_range":[210200,211144],"five":[944,1,0,0,"47cdd43afd12"]},"payload":{"lines":[2445,2445],"byte_range":[210209,211143],"five":[934,0,0,0,"5f2d0f8e16df"]},"key":"A.cells.C13.E02","value_sha256_short12":"62a82c5a44d9"},"B":{"line":{"lines":[2311,2311],"byte_range":[64862,65971],"five":[1109,1,0,0,"269553b2defa"]},"payload":{"lines":[2311,2311],"byte_range":[64875,65969],"five":[1094,0,0,0,"f3a87fbc7895"]},"key":"B.cells.C13.E02","value_sha256_short12":"e1b324a03b3e"}},"value":4261,"output_type":"unsigned long","from_node":"view","to_node":"word","source_access":["obtained","obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C13.E03": {"coord":{"A":{"line":{"lines":[2446,2446],"byte_range":[211144,212015],"five":[871,1,0,0,"a3e8f5a9d659"]},"payload":{"lines":[2446,2446],"byte_range":[211153,212014],"five":[861,0,0,0,"c04372982d09"]},"key":"A.cells.C13.E03","value_sha256_short12":"abcabe0c8c52"},"B":{"line":{"lines":[2332,2332],"byte_range":[84020,85044],"five":[1024,1,0,0,"9deb2a6bcf47"]},"payload":{"lines":[2332,2332],"byte_range":[84033,85042],"five":[1009,0,0,0,"e8ebc5654fee"]},"key":"B.cells.C13.E03","value_sha256_short12":"37a740f6b18a"}},"value":[4096,"BUS"],"output_type":"tuple","from_node":"word","to_node":"type","source_access":["obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C13.E04": {"coord":{"A":{"line":{"lines":[2447,2447],"byte_range":[212015,212731],"five":[716,1,0,0,"47bab223c88d"]},"payload":{"lines":[2447,2447],"byte_range":[212024,212730],"five":[706,0,0,0,"ce47c7370190"]},"key":"A.cells.C13.E04","value_sha256_short12":"c39219999254"},"B":{"line":{"lines":[2353,2353],"byte_range":[100448,101289],"five":[841,1,0,0,"35eb1039a980"]},"payload":{"lines":[2353,2353],"byte_range":[100461,101287],"five":[826,0,0,0,"f3eb77fb3d86"]},"key":"B.cells.C13.E04","value_sha256_short12":"9328846130b5"}},"value":165,"output_type":"unsigned long","from_node":"word","to_node":"octet","source_access":["obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C13.E05": {"coord":{"A":{"line":{"lines":[2448,2448],"byte_range":[212731,214110],"five":[1379,1,0,0,"0270011cfd40"]},"payload":{"lines":[2448,2448],"byte_range":[212740,214109],"five":[1369,0,0,0,"246fd0258b50"]},"key":"A.cells.C13.E05","value_sha256_short12":"26ec3f633202"},"B":{"line":{"lines":[2374,2374],"byte_range":[124576,126192],"five":[1616,1,0,0,"7b572cd07e0e"]},"payload":{"lines":[2374,2374],"byte_range":[124589,126190],"five":[1601,0,0,0,"6e38b36ba6aa"]},"key":"B.cells.C13.E05","value_sha256_short12":"d2a4a991f0c6"}},"value":"NO_PNP_LAYOUT","output_type":"enum","from_node":"type","to_node":"layout","source_access":["obtained","guard_failed","unvisited"],"first_cause":null,"count":1,"payload_match":true}
  "C13.E06": {"coord":{"A":{"line":{"lines":[2449,2449],"byte_range":[214110,215318],"five":[1208,1,0,0,"7f4568649072"]},"payload":{"lines":[2449,2449],"byte_range":[214119,215317],"five":[1198,0,0,0,"0f6c3710bb33"]},"key":"A.cells.C13.E06","value_sha256_short12":"0c4addf93df7"},"B":{"line":{"lines":[2395,2395],"byte_range":[151452,152877],"five":[1425,1,0,0,"e1c126aab2ed"]},"payload":{"lines":[2395,2395],"byte_range":[151465,152875],"five":[1410,0,0,0,"2bd874302b3a"]},"key":"B.cells.C13.E06","value_sha256_short12":"3f9366a7af13"}},"value":null,"output_type":"null","from_node":"layout","to_node":"irq","source_access":["obtained","guard_failed","unvisited"],"first_cause":{"kind":"guard_mismatch","root":"A.cells.C13.E06.layout_matches","via":[],"actual":"NO_PNP_LAYOUT","allowed":["IRQ"]},"count":0,"payload_match":true}
  "C13.E07": {"coord":{"A":{"line":{"lines":[2450,2450],"byte_range":[215318,216671],"five":[1353,1,0,0,"a76d1b4590f4"]},"payload":{"lines":[2450,2450],"byte_range":[215327,216670],"five":[1343,0,0,0,"7b5ebd0abeff"]},"key":"A.cells.C13.E07","value_sha256_short12":"d76def8a8c96"},"B":{"line":{"lines":[2416,2416],"byte_range":[179700,181290],"five":[1590,1,0,0,"c758c644c76c"]},"payload":{"lines":[2416,2416],"byte_range":[179713,181288],"five":[1575,0,0,0,"23e3f9906172"]},"key":"B.cells.C13.E07","value_sha256_short12":"6eeecb72f329"}},"value":null,"output_type":"null","from_node":"layout","to_node":"dma","source_access":["obtained","guard_failed","unvisited"],"first_cause":{"kind":"guard_mismatch","root":"A.cells.C13.E07.layout_matches","via":[],"actual":"NO_PNP_LAYOUT","allowed":["DMA"]},"count":0,"payload_match":true}
  "C13.E08": {"coord":{"A":{"line":{"lines":[2451,2451],"byte_range":[216671,217986],"five":[1315,1,0,0,"096859cc665d"]},"payload":{"lines":[2451,2451],"byte_range":[216680,217985],"five":[1305,0,0,0,"545535598fa7"]},"key":"A.cells.C13.E08","value_sha256_short12":"d566dfa3fe6a"},"B":{"line":{"lines":[2437,2437],"byte_range":[208482,210030],"five":[1548,1,0,0,"60a0aaf8e196"]},"payload":{"lines":[2437,2437],"byte_range":[208495,210028],"five":[1533,0,0,0,"2236f735038e"]},"key":"B.cells.C13.E08","value_sha256_short12":"3e87c3a04051"}},"value":null,"output_type":"null","from_node":"layout","to_node":"memory","source_access":["obtained","guard_failed","unvisited"],"first_cause":{"kind":"guard_mismatch","root":"A.cells.C13.E08.layout_matches","via":[],"actual":"NO_PNP_LAYOUT","allowed":["MEM"]},"count":0,"payload_match":true}
  "C13.E09": {"coord":{"A":{"line":{"lines":[2452,2452],"byte_range":[217986,219111],"five":[1125,1,0,0,"a72563533d0b"]},"payload":{"lines":[2452,2452],"byte_range":[217995,219110],"five":[1115,0,0,0,"3b98fd5093e5"]},"key":"A.cells.C13.E09","value_sha256_short12":"b56e988611c4"},"B":{"line":{"lines":[2458,2458],"byte_range":[233740,235066],"five":[1326,1,0,0,"a1ec1bfdd83a"]},"payload":{"lines":[2458,2458],"byte_range":[233753,235064],"five":[1311,0,0,0,"682f417fc382"]},"key":"B.cells.C13.E09","value_sha256_short12":"58cdef65694e"}},"value":null,"output_type":"null","from_node":"layout","to_node":"io","source_access":["obtained","guard_failed","unvisited"],"first_cause":{"kind":"guard_mismatch","root":"A.cells.C13.E09.layout_matches","via":[],"actual":"NO_PNP_LAYOUT","allowed":["IO"]},"count":0,"payload_match":true}
  "C13.E10": {"coord":{"A":{"line":{"lines":[2453,2453],"byte_range":[219111,220883],"five":[1772,1,0,0,"151ed81caab0"]},"payload":{"lines":[2453,2453],"byte_range":[219120,220882],"five":[1762,0,0,0,"be28c717cc3b"]},"key":"A.cells.C13.E10","value_sha256_short12":"6f23e50715b9"},"B":{"line":{"lines":[2479,2479],"byte_range":[268611,270714],"five":[2103,1,0,0,"17a1338b6fa3"]},"payload":{"lines":[2479,2479],"byte_range":[268624,270712],"five":[2088,0,0,0,"0ab7c1265b45"]},"key":"B.cells.C13.E10","value_sha256_short12":"cb0a61b8f74c"}},"value":null,"output_type":"null","from_node":"layout","to_node":"residual","source_access":["obtained","guard_failed","unvisited"],"first_cause":{"kind":"guard_mismatch","root":"A.cells.C13.E10.layout_matches","via":[],"actual":"NO_PNP_LAYOUT","allowed":["IRQ","DMA","MEM","IO"]},"count":0,"payload_match":true}
  "C13.E11": {"coord":{"A":{"line":{"lines":[2454,2454],"byte_range":[220883,221748],"five":[865,1,0,0,"d3bc49b3fd28"]},"payload":{"lines":[2454,2454],"byte_range":[220892,221747],"five":[855,0,0,0,"25167cf94f28"]},"key":"A.cells.C13.E11","value_sha256_short12":"45a65880296c"},"B":{"line":{"lines":[2500,2500],"byte_range":[293810,294820],"five":[1010,1,0,0,"afd011685446"]},"payload":{"lines":[2500,2500],"byte_range":[293823,294818],"five":[995,0,0,0,"02737099f1ea"]},"key":"B.cells.C13.E11","value_sha256_short12":"20a53ec86c7a"}},"value":[false,false,false,false,false,false],"output_type":"tuple","from_node":"word","to_node":"generic","source_access":["obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C13.E12": {"coord":{"A":{"line":{"lines":[2455,2455],"byte_range":[221748,223659],"five":[1911,1,0,0,"589e8f11062b"]},"payload":{"lines":[2455,2455],"byte_range":[221757,223658],"five":[1901,0,0,0,"763c25140654"]},"key":"A.cells.C13.E12","value_sha256_short12":"88294c09b3ad"},"B":{"line":{"lines":[2521,2521],"byte_range":[326820,329064],"five":[2244,1,0,0,"458ed731c9dc"]},"payload":{"lines":[2521,2521],"byte_range":[326833,329062],"five":[2229,0,0,0,"64c5c156a209"]},"key":"B.cells.C13.E12","value_sha256_short12":"cf1514637195"}},"value":"NOT_MEM","output_type":"enum","from_node":"type","to_node":"ram","source_access":["obtained","guard_failed","unvisited","unvisited","unvisited","unvisited"],"first_cause":null,"count":1,"payload_match":true}
  "C14.E01": {"coord":{"A":{"line":{"lines":[2457,2457],"byte_range":[223666,224291],"five":[625,1,0,0,"b7f41c464664"]},"payload":{"lines":[2457,2457],"byte_range":[223675,224290],"five":[615,0,0,0,"c4c8bae899ab"]},"key":"A.cells.C14.E01","value_sha256_short12":"aadd6647e8cb"},"B":{"line":{"lines":[2291,2291],"byte_range":[47487,48235],"five":[748,1,0,0,"4b116d8a466f"]},"payload":{"lines":[2291,2291],"byte_range":[47500,48233],"five":[733,0,0,0,"e1b893b85897"]},"key":"B.cells.C14.E01","value_sha256_short12":"e2ed8e0e92aa"}},"value":"V1","output_type":"enum","from_node":"case","to_node":"view","source_access":["obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C14.E02": {"coord":{"A":{"line":{"lines":[2458,2458],"byte_range":[224291,225235],"five":[944,1,0,0,"15457ddffe04"]},"payload":{"lines":[2458,2458],"byte_range":[224300,225234],"five":[934,0,0,0,"3b027c0f0f6d"]},"key":"A.cells.C14.E02","value_sha256_short12":"f4459f63ae9e"},"B":{"line":{"lines":[2312,2312],"byte_range":[65971,67080],"five":[1109,1,0,0,"72e4f1fdf43f"]},"payload":{"lines":[2312,2312],"byte_range":[65984,67078],"five":[1094,0,0,0,"917580d71bef"]},"key":"B.cells.C14.E02","value_sha256_short12":"4921a399efcb"}},"value":1445,"output_type":"unsigned long","from_node":"view","to_node":"word","source_access":["obtained","obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C14.E03": {"coord":{"A":{"line":{"lines":[2459,2459],"byte_range":[225235,226111],"five":[876,1,0,0,"8a22cab8c24f"]},"payload":{"lines":[2459,2459],"byte_range":[225244,226110],"five":[866,0,0,0,"fe899c5551f2"]},"key":"A.cells.C14.E03","value_sha256_short12":"422a6c69dae6"},"B":{"line":{"lines":[2333,2333],"byte_range":[85044,86073],"five":[1029,1,0,0,"aedcdf55dc0c"]},"payload":{"lines":[2333,2333],"byte_range":[85057,86071],"five":[1014,0,0,0,"2bc21fb34fcd"]},"key":"B.cells.C14.E03","value_sha256_short12":"1210fee3c262"}},"value":[1280,"OTHER"],"output_type":"tuple","from_node":"word","to_node":"type","source_access":["obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C14.E04": {"coord":{"A":{"line":{"lines":[2460,2460],"byte_range":[226111,226827],"five":[716,1,0,0,"4904c8ac4b89"]},"payload":{"lines":[2460,2460],"byte_range":[226120,226826],"five":[706,0,0,0,"57c10a4f0870"]},"key":"A.cells.C14.E04","value_sha256_short12":"5c3f0e37fdf4"},"B":{"line":{"lines":[2354,2354],"byte_range":[101289,102130],"five":[841,1,0,0,"f4f7ac197989"]},"payload":{"lines":[2354,2354],"byte_range":[101302,102128],"five":[826,0,0,0,"40d7bf8929c1"]},"key":"B.cells.C14.E04","value_sha256_short12":"1b2aac174b6e"}},"value":165,"output_type":"unsigned long","from_node":"word","to_node":"octet","source_access":["obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C14.E05": {"coord":{"A":{"line":{"lines":[2461,2461],"byte_range":[226827,228199],"five":[1372,1,0,0,"86cf5b0a48e1"]},"payload":{"lines":[2461,2461],"byte_range":[226836,228198],"five":[1362,0,0,0,"546fcfec205e"]},"key":"A.cells.C14.E05","value_sha256_short12":"83788db6a173"},"B":{"line":{"lines":[2375,2375],"byte_range":[126192,127801],"five":[1609,1,0,0,"a045b407c576"]},"payload":{"lines":[2375,2375],"byte_range":[126205,127799],"five":[1594,0,0,0,"fe5e9160cca1"]},"key":"B.cells.C14.E05","value_sha256_short12":"5dfe7fce1644"}},"value":"NO_PNP_LAYOUT","output_type":"enum","from_node":"type","to_node":"layout","source_access":["obtained","guard_failed","unvisited"],"first_cause":null,"count":1,"payload_match":true}
  "C14.E06": {"coord":{"A":{"line":{"lines":[2462,2462],"byte_range":[228199,229407],"five":[1208,1,0,0,"d8b2df3fb99a"]},"payload":{"lines":[2462,2462],"byte_range":[228208,229406],"five":[1198,0,0,0,"1734f3488f87"]},"key":"A.cells.C14.E06","value_sha256_short12":"f7ea67661834"},"B":{"line":{"lines":[2396,2396],"byte_range":[152877,154302],"five":[1425,1,0,0,"aeaa6a38589a"]},"payload":{"lines":[2396,2396],"byte_range":[152890,154300],"five":[1410,0,0,0,"af67ad338cfc"]},"key":"B.cells.C14.E06","value_sha256_short12":"180a31091d56"}},"value":null,"output_type":"null","from_node":"layout","to_node":"irq","source_access":["obtained","guard_failed","unvisited"],"first_cause":{"kind":"guard_mismatch","root":"A.cells.C14.E06.layout_matches","via":[],"actual":"NO_PNP_LAYOUT","allowed":["IRQ"]},"count":0,"payload_match":true}
  "C14.E07": {"coord":{"A":{"line":{"lines":[2463,2463],"byte_range":[229407,230760],"five":[1353,1,0,0,"0d79644607c5"]},"payload":{"lines":[2463,2463],"byte_range":[229416,230759],"five":[1343,0,0,0,"5473f3c85150"]},"key":"A.cells.C14.E07","value_sha256_short12":"716abdb072eb"},"B":{"line":{"lines":[2417,2417],"byte_range":[181290,182880],"five":[1590,1,0,0,"22657a7e6c99"]},"payload":{"lines":[2417,2417],"byte_range":[181303,182878],"five":[1575,0,0,0,"9e766be8ed2f"]},"key":"B.cells.C14.E07","value_sha256_short12":"fc01b1911718"}},"value":null,"output_type":"null","from_node":"layout","to_node":"dma","source_access":["obtained","guard_failed","unvisited"],"first_cause":{"kind":"guard_mismatch","root":"A.cells.C14.E07.layout_matches","via":[],"actual":"NO_PNP_LAYOUT","allowed":["DMA"]},"count":0,"payload_match":true}
  "C14.E08": {"coord":{"A":{"line":{"lines":[2464,2464],"byte_range":[230760,232075],"five":[1315,1,0,0,"f0201007c9e4"]},"payload":{"lines":[2464,2464],"byte_range":[230769,232074],"five":[1305,0,0,0,"76c03e93155c"]},"key":"A.cells.C14.E08","value_sha256_short12":"6b186269ae52"},"B":{"line":{"lines":[2438,2438],"byte_range":[210030,211578],"five":[1548,1,0,0,"9ea9a89e2498"]},"payload":{"lines":[2438,2438],"byte_range":[210043,211576],"five":[1533,0,0,0,"f438fda0d6ed"]},"key":"B.cells.C14.E08","value_sha256_short12":"1e7b54034df7"}},"value":null,"output_type":"null","from_node":"layout","to_node":"memory","source_access":["obtained","guard_failed","unvisited"],"first_cause":{"kind":"guard_mismatch","root":"A.cells.C14.E08.layout_matches","via":[],"actual":"NO_PNP_LAYOUT","allowed":["MEM"]},"count":0,"payload_match":true}
  "C14.E09": {"coord":{"A":{"line":{"lines":[2465,2465],"byte_range":[232075,233200],"five":[1125,1,0,0,"80fb9516d024"]},"payload":{"lines":[2465,2465],"byte_range":[232084,233199],"five":[1115,0,0,0,"3fdc43751ae1"]},"key":"A.cells.C14.E09","value_sha256_short12":"5b2b75687f0e"},"B":{"line":{"lines":[2459,2459],"byte_range":[235066,236392],"five":[1326,1,0,0,"365805884aaf"]},"payload":{"lines":[2459,2459],"byte_range":[235079,236390],"five":[1311,0,0,0,"45242c42afe6"]},"key":"B.cells.C14.E09","value_sha256_short12":"50348066284a"}},"value":null,"output_type":"null","from_node":"layout","to_node":"io","source_access":["obtained","guard_failed","unvisited"],"first_cause":{"kind":"guard_mismatch","root":"A.cells.C14.E09.layout_matches","via":[],"actual":"NO_PNP_LAYOUT","allowed":["IO"]},"count":0,"payload_match":true}
  "C14.E10": {"coord":{"A":{"line":{"lines":[2466,2466],"byte_range":[233200,234972],"five":[1772,1,0,0,"1c1a4c1cdf45"]},"payload":{"lines":[2466,2466],"byte_range":[233209,234971],"five":[1762,0,0,0,"d7c13dc5ee2e"]},"key":"A.cells.C14.E10","value_sha256_short12":"eaee4c5e5412"},"B":{"line":{"lines":[2480,2480],"byte_range":[270714,272817],"five":[2103,1,0,0,"ce39ec61b908"]},"payload":{"lines":[2480,2480],"byte_range":[270727,272815],"five":[2088,0,0,0,"6d96c03ebfee"]},"key":"B.cells.C14.E10","value_sha256_short12":"924e4dbbff4e"}},"value":null,"output_type":"null","from_node":"layout","to_node":"residual","source_access":["obtained","guard_failed","unvisited"],"first_cause":{"kind":"guard_mismatch","root":"A.cells.C14.E10.layout_matches","via":[],"actual":"NO_PNP_LAYOUT","allowed":["IRQ","DMA","MEM","IO"]},"count":0,"payload_match":true}
  "C14.E11": {"coord":{"A":{"line":{"lines":[2467,2467],"byte_range":[234972,235837],"five":[865,1,0,0,"dded37ca42a0"]},"payload":{"lines":[2467,2467],"byte_range":[234981,235836],"five":[855,0,0,0,"95f29c903043"]},"key":"A.cells.C14.E11","value_sha256_short12":"aae4c87c7f6b"},"B":{"line":{"lines":[2501,2501],"byte_range":[294820,295830],"five":[1010,1,0,0,"1f8bdc673075"]},"payload":{"lines":[2501,2501],"byte_range":[294833,295828],"five":[995,0,0,0,"b138cbb1db90"]},"key":"B.cells.C14.E11","value_sha256_short12":"8dd87ba1e2f5"}},"value":[false,false,false,false,false,false],"output_type":"tuple","from_node":"word","to_node":"generic","source_access":["obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C14.E12": {"coord":{"A":{"line":{"lines":[2468,2468],"byte_range":[235837,237750],"five":[1913,1,0,0,"48cf2a0691f9"]},"payload":{"lines":[2468,2468],"byte_range":[235846,237749],"five":[1903,0,0,0,"2bcfee9413cb"]},"key":"A.cells.C14.E12","value_sha256_short12":"bcf2ff8d5ce4"},"B":{"line":{"lines":[2522,2522],"byte_range":[329064,331310],"five":[2246,1,0,0,"31ca3e53be93"]},"payload":{"lines":[2522,2522],"byte_range":[329077,331308],"five":[2231,0,0,0,"25670492f9a8"]},"key":"B.cells.C14.E12","value_sha256_short12":"4fb71975be72"}},"value":"NOT_MEM","output_type":"enum","from_node":"type","to_node":"ram","source_access":["obtained","guard_failed","unvisited","unvisited","unvisited","unvisited"],"first_cause":null,"count":1,"payload_match":true}
  "C15.E01": {"coord":{"A":{"line":{"lines":[2470,2470],"byte_range":[237757,238382],"five":[625,1,0,0,"4c256bfe523c"]},"payload":{"lines":[2470,2470],"byte_range":[237766,238381],"five":[615,0,0,0,"37764e20364d"]},"key":"A.cells.C15.E01","value_sha256_short12":"561d6d6b51a0"},"B":{"line":{"lines":[2292,2292],"byte_range":[48235,48983],"five":[748,1,0,0,"5d057838ea7f"]},"payload":{"lines":[2292,2292],"byte_range":[48248,48981],"five":[733,0,0,0,"23af0a683d43"]},"key":"B.cells.C15.E01","value_sha256_short12":"efaeb28fe769"}},"value":"V0","output_type":"enum","from_node":"case","to_node":"view","source_access":["obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C15.E02": {"coord":{"A":{"line":{"lines":[2471,2471],"byte_range":[238382,239323],"five":[941,1,0,0,"a4af070e5021"]},"payload":{"lines":[2471,2471],"byte_range":[238391,239322],"five":[931,0,0,0,"05d804dd9c06"]},"key":"A.cells.C15.E02","value_sha256_short12":"fb4f80e5b38e"},"B":{"line":{"lines":[2313,2313],"byte_range":[67080,68186],"five":[1106,1,0,0,"8b2bdfafe919"]},"payload":{"lines":[2313,2313],"byte_range":[67093,68184],"five":[1091,0,0,0,"fde5773671df"]},"key":"B.cells.C15.E02","value_sha256_short12":"e246c9194d7a"}},"value":677,"output_type":"unsigned long","from_node":"view","to_node":"word","source_access":["obtained","obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C15.E03": {"coord":{"A":{"line":{"lines":[2472,2472],"byte_range":[239323,240191],"five":[868,1,0,0,"7e0387955278"]},"payload":{"lines":[2472,2472],"byte_range":[239332,240190],"five":[858,0,0,0,"d169b289cd8c"]},"key":"A.cells.C15.E03","value_sha256_short12":"c44a8556449c"},"B":{"line":{"lines":[2334,2334],"byte_range":[86073,87094],"five":[1021,1,0,0,"611122eb3a55"]},"payload":{"lines":[2334,2334],"byte_range":[86086,87092],"five":[1006,0,0,0,"8c5120cd1321"]},"key":"B.cells.C15.E03","value_sha256_short12":"94f85a0a5f7c"}},"value":[512,"MEM"],"output_type":"tuple","from_node":"word","to_node":"type","source_access":["obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C15.E04": {"coord":{"A":{"line":{"lines":[2473,2473],"byte_range":[240191,240906],"five":[715,1,0,0,"2f1e0c30f25a"]},"payload":{"lines":[2473,2473],"byte_range":[240200,240905],"five":[705,0,0,0,"8fa0cc84fbd2"]},"key":"A.cells.C15.E04","value_sha256_short12":"a5bb99a18b19"},"B":{"line":{"lines":[2355,2355],"byte_range":[102130,102970],"five":[840,1,0,0,"1ee11b2dab59"]},"payload":{"lines":[2355,2355],"byte_range":[102143,102968],"five":[825,0,0,0,"ea0d4ba7a58b"]},"key":"B.cells.C15.E04","value_sha256_short12":"ca948d1b46dc"}},"value":165,"output_type":"unsigned long","from_node":"word","to_node":"octet","source_access":["obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C15.E05": {"coord":{"A":{"line":{"lines":[2474,2474],"byte_range":[240906,242287],"five":[1381,1,0,0,"d5b3493db3d6"]},"payload":{"lines":[2474,2474],"byte_range":[240915,242286],"five":[1371,0,0,0,"213f4d018d38"]},"key":"A.cells.C15.E05","value_sha256_short12":"cc081372c9cf"},"B":{"line":{"lines":[2376,2376],"byte_range":[127801,129423],"five":[1622,1,0,0,"8bb0ff6b7c6d"]},"payload":{"lines":[2376,2376],"byte_range":[127814,129421],"five":[1607,0,0,0,"826257e01800"]},"key":"B.cells.C15.E05","value_sha256_short12":"65fa92220d43"}},"value":"OTHER_ORIGIN","output_type":"enum","from_node":"type","to_node":"layout","source_access":["obtained","obtained","obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C15.E06": {"coord":{"A":{"line":{"lines":[2475,2475],"byte_range":[242287,243493],"five":[1206,1,0,0,"83c4d6882a3d"]},"payload":{"lines":[2475,2475],"byte_range":[242296,243492],"five":[1196,0,0,0,"53f8be389f6e"]},"key":"A.cells.C15.E06","value_sha256_short12":"f6295d099461"},"B":{"line":{"lines":[2397,2397],"byte_range":[154302,155725],"five":[1423,1,0,0,"4658d72f7028"]},"payload":{"lines":[2397,2397],"byte_range":[154315,155723],"five":[1408,0,0,0,"fc6aaf9cd7b7"]},"key":"B.cells.C15.E06","value_sha256_short12":"35ffd611c33a"}},"value":null,"output_type":"null","from_node":"layout","to_node":"irq","source_access":["obtained","guard_failed","unvisited"],"first_cause":{"kind":"guard_mismatch","root":"A.cells.C15.E06.layout_matches","via":[],"actual":"OTHER_ORIGIN","allowed":["IRQ"]},"count":0,"payload_match":true}
  "C15.E07": {"coord":{"A":{"line":{"lines":[2476,2476],"byte_range":[243493,244844],"five":[1351,1,0,0,"8dc932b01c81"]},"payload":{"lines":[2476,2476],"byte_range":[243502,244843],"five":[1341,0,0,0,"1487177024bc"]},"key":"A.cells.C15.E07","value_sha256_short12":"a6331442cac4"},"B":{"line":{"lines":[2418,2418],"byte_range":[182880,184468],"five":[1588,1,0,0,"48130c90525a"]},"payload":{"lines":[2418,2418],"byte_range":[182893,184466],"five":[1573,0,0,0,"6f85127af2f5"]},"key":"B.cells.C15.E07","value_sha256_short12":"71434f842707"}},"value":null,"output_type":"null","from_node":"layout","to_node":"dma","source_access":["obtained","guard_failed","unvisited"],"first_cause":{"kind":"guard_mismatch","root":"A.cells.C15.E07.layout_matches","via":[],"actual":"OTHER_ORIGIN","allowed":["DMA"]},"count":0,"payload_match":true}
  "C15.E08": {"coord":{"A":{"line":{"lines":[2477,2477],"byte_range":[244844,246157],"five":[1313,1,0,0,"470116149824"]},"payload":{"lines":[2477,2477],"byte_range":[244853,246156],"five":[1303,0,0,0,"5b7bfdc4bacc"]},"key":"A.cells.C15.E08","value_sha256_short12":"416c8120a77d"},"B":{"line":{"lines":[2439,2439],"byte_range":[211578,213124],"five":[1546,1,0,0,"009b6ac2d2e1"]},"payload":{"lines":[2439,2439],"byte_range":[211591,213122],"five":[1531,0,0,0,"092f7c4d85d6"]},"key":"B.cells.C15.E08","value_sha256_short12":"c8006e7b4a12"}},"value":null,"output_type":"null","from_node":"layout","to_node":"memory","source_access":["obtained","guard_failed","unvisited"],"first_cause":{"kind":"guard_mismatch","root":"A.cells.C15.E08.layout_matches","via":[],"actual":"OTHER_ORIGIN","allowed":["MEM"]},"count":0,"payload_match":true}
  "C15.E09": {"coord":{"A":{"line":{"lines":[2478,2478],"byte_range":[246157,247280],"five":[1123,1,0,0,"8afa587cf39d"]},"payload":{"lines":[2478,2478],"byte_range":[246166,247279],"five":[1113,0,0,0,"7a3a4487a80c"]},"key":"A.cells.C15.E09","value_sha256_short12":"bd943355e7f4"},"B":{"line":{"lines":[2460,2460],"byte_range":[236392,237716],"five":[1324,1,0,0,"1bd9d55dd83c"]},"payload":{"lines":[2460,2460],"byte_range":[236405,237714],"five":[1309,0,0,0,"a6d59f79e028"]},"key":"B.cells.C15.E09","value_sha256_short12":"5f444d1d69f2"}},"value":null,"output_type":"null","from_node":"layout","to_node":"io","source_access":["obtained","guard_failed","unvisited"],"first_cause":{"kind":"guard_mismatch","root":"A.cells.C15.E09.layout_matches","via":[],"actual":"OTHER_ORIGIN","allowed":["IO"]},"count":0,"payload_match":true}
  "C15.E10": {"coord":{"A":{"line":{"lines":[2479,2479],"byte_range":[247280,249050],"five":[1770,1,0,0,"498478c328b3"]},"payload":{"lines":[2479,2479],"byte_range":[247289,249049],"five":[1760,0,0,0,"3d31a96f21c1"]},"key":"A.cells.C15.E10","value_sha256_short12":"059daa94cabf"},"B":{"line":{"lines":[2481,2481],"byte_range":[272817,274918],"five":[2101,1,0,0,"386e7dfeb5e8"]},"payload":{"lines":[2481,2481],"byte_range":[272830,274916],"five":[2086,0,0,0,"dcf0bf30ce68"]},"key":"B.cells.C15.E10","value_sha256_short12":"ca1ae0b24884"}},"value":null,"output_type":"null","from_node":"layout","to_node":"residual","source_access":["obtained","guard_failed","unvisited"],"first_cause":{"kind":"guard_mismatch","root":"A.cells.C15.E10.layout_matches","via":[],"actual":"OTHER_ORIGIN","allowed":["IRQ","DMA","MEM","IO"]},"count":0,"payload_match":true}
  "C15.E11": {"coord":{"A":{"line":{"lines":[2480,2480],"byte_range":[249050,249914],"five":[864,1,0,0,"d4bb174722ea"]},"payload":{"lines":[2480,2480],"byte_range":[249059,249913],"five":[854,0,0,0,"6f89a929f54c"]},"key":"A.cells.C15.E11","value_sha256_short12":"e4db08d15925"},"B":{"line":{"lines":[2502,2502],"byte_range":[295830,296839],"five":[1009,1,0,0,"c139aec9ff24"]},"payload":{"lines":[2502,2502],"byte_range":[295843,296837],"five":[994,0,0,0,"37083019517f"]},"key":"B.cells.C15.E11","value_sha256_short12":"bf89fb91dfae"}},"value":[false,false,false,false,false,false],"output_type":"tuple","from_node":"word","to_node":"generic","source_access":["obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C15.E12": {"coord":{"A":{"line":{"lines":[2481,2481],"byte_range":[249914,251806],"five":[1892,1,0,0,"e6bbb516337f"]},"payload":{"lines":[2481,2481],"byte_range":[249923,251805],"five":[1882,0,0,0,"f1e742af3b18"]},"key":"A.cells.C15.E12","value_sha256_short12":"17c0f8130893"},"B":{"line":{"lines":[2523,2523],"byte_range":[331310,333531],"five":[2221,1,0,0,"44ad69cd5408"]},"payload":{"lines":[2523,2523],"byte_range":[331323,333529],"five":[2206,0,0,0,"43cf789aa0ed"]},"key":"B.cells.C15.E12","value_sha256_short12":"46650f47c4cd"}},"value":"MEM_NO_SYSRAM","output_type":"enum","from_node":"type","to_node":"ram","source_access":["obtained","obtained","obtained","guard_failed","unvisited","unvisited"],"first_cause":null,"count":1,"payload_match":true}
  "C16.E01": {"coord":{"A":{"line":{"lines":[2483,2483],"byte_range":[251813,252438],"five":[625,1,0,0,"1fc22c6857d8"]},"payload":{"lines":[2483,2483],"byte_range":[251822,252437],"five":[615,0,0,0,"8a55549e9982"]},"key":"A.cells.C16.E01","value_sha256_short12":"9f98e50828b5"},"B":{"line":{"lines":[2293,2293],"byte_range":[48983,49731],"five":[748,1,0,0,"8828c7d5f034"]},"payload":{"lines":[2293,2293],"byte_range":[48996,49729],"five":[733,0,0,0,"173cdbafb6d9"]},"key":"B.cells.C16.E01","value_sha256_short12":"fe5e57fc87a2"}},"value":"V1","output_type":"enum","from_node":"case","to_node":"view","source_access":["obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C16.E02": {"coord":{"A":{"line":{"lines":[2484,2484],"byte_range":[252438,253382],"five":[944,1,0,0,"fe0773cf73f3"]},"payload":{"lines":[2484,2484],"byte_range":[252447,253381],"five":[934,0,0,0,"887ecc5f4916"]},"key":"A.cells.C16.E02","value_sha256_short12":"e2c397e69424"},"B":{"line":{"lines":[2314,2314],"byte_range":[68186,69295],"five":[1109,1,0,0,"59f5cb83bbff"]},"payload":{"lines":[2314,2314],"byte_range":[68199,69293],"five":[1094,0,0,0,"7297cef612af"]},"key":"B.cells.C16.E02","value_sha256_short12":"dedb0baf43b2"}},"value":1189,"output_type":"unsigned long","from_node":"view","to_node":"word","source_access":["obtained","obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C16.E03": {"coord":{"A":{"line":{"lines":[2485,2485],"byte_range":[253382,254253],"five":[871,1,0,0,"de5c86303987"]},"payload":{"lines":[2485,2485],"byte_range":[253391,254252],"five":[861,0,0,0,"372a9d36adf0"]},"key":"A.cells.C16.E03","value_sha256_short12":"0a000ed550d6"},"B":{"line":{"lines":[2335,2335],"byte_range":[87094,88118],"five":[1024,1,0,0,"2501f643e708"]},"payload":{"lines":[2335,2335],"byte_range":[87107,88116],"five":[1009,0,0,0,"e9295dc63942"]},"key":"B.cells.C16.E03","value_sha256_short12":"391061f2a252"}},"value":[1024,"IRQ"],"output_type":"tuple","from_node":"word","to_node":"type","source_access":["obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C16.E04": {"coord":{"A":{"line":{"lines":[2486,2486],"byte_range":[254253,254969],"five":[716,1,0,0,"a1570a24b14c"]},"payload":{"lines":[2486,2486],"byte_range":[254262,254968],"five":[706,0,0,0,"b3eb134e299c"]},"key":"A.cells.C16.E04","value_sha256_short12":"bb5b6cee4587"},"B":{"line":{"lines":[2356,2356],"byte_range":[102970,103811],"five":[841,1,0,0,"3f8c2cb067cf"]},"payload":{"lines":[2356,2356],"byte_range":[102983,103809],"five":[826,0,0,0,"11b7dd16f03a"]},"key":"B.cells.C16.E04","value_sha256_short12":"6723c897970e"}},"value":165,"output_type":"unsigned long","from_node":"word","to_node":"octet","source_access":["obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C16.E05": {"coord":{"A":{"line":{"lines":[2487,2487],"byte_range":[254969,256280],"five":[1311,1,0,0,"f2c06ec73c81"]},"payload":{"lines":[2487,2487],"byte_range":[254978,256279],"five":[1301,0,0,0,"6952711767f8"]},"key":"A.cells.C16.E05","value_sha256_short12":"3a0a2f79abd8"},"B":{"line":{"lines":[2377,2377],"byte_range":[129423,130957],"five":[1534,1,0,0,"8c98096f4a33"]},"payload":{"lines":[2377,2377],"byte_range":[129436,130955],"five":[1519,0,0,0,"5396f94697c0"]},"key":"B.cells.C16.E05","value_sha256_short12":"e0928dbfaf93"}},"value":null,"output_type":"null","from_node":"type","to_node":"layout","source_access":["obtained","obtained","visited_missing"],"first_cause":{"kind":"missing_input","root":"A.inputs.C16.views.V1.P","via":[]},"count":0,"payload_match":true}
  "C16.E06": {"coord":{"A":{"line":{"lines":[2488,2488],"byte_range":[256280,257479],"five":[1199,1,0,0,"30269a08b0cb"]},"payload":{"lines":[2488,2488],"byte_range":[256289,257478],"five":[1189,0,0,0,"7cb6f5c218b5"]},"key":"A.cells.C16.E06","value_sha256_short12":"93852d88fe05"},"B":{"line":{"lines":[2398,2398],"byte_range":[155725,157135],"five":[1410,1,0,0,"749fdc39200d"]},"payload":{"lines":[2398,2398],"byte_range":[155738,157133],"five":[1395,0,0,0,"6f304286ecbd"]},"key":"B.cells.C16.E06","value_sha256_short12":"78c5299bb261"}},"value":null,"output_type":"null","from_node":"layout","to_node":"irq","source_access":["visited_missing","unvisited","unvisited"],"first_cause":{"kind":"missing_input","root":"A.inputs.C16.views.V1.P","via":["A.cells.C16.E05"]},"count":0,"payload_match":true}
  "C16.E07": {"coord":{"A":{"line":{"lines":[2489,2489],"byte_range":[257479,258823],"five":[1344,1,0,0,"6d9235aa5a73"]},"payload":{"lines":[2489,2489],"byte_range":[257488,258822],"five":[1334,0,0,0,"47521daaef05"]},"key":"A.cells.C16.E07","value_sha256_short12":"54c6f43097dc"},"B":{"line":{"lines":[2419,2419],"byte_range":[184468,186043],"five":[1575,1,0,0,"2180f0e5f042"]},"payload":{"lines":[2419,2419],"byte_range":[184481,186041],"five":[1560,0,0,0,"1079da58143b"]},"key":"B.cells.C16.E07","value_sha256_short12":"78d8d6a031db"}},"value":null,"output_type":"null","from_node":"layout","to_node":"dma","source_access":["visited_missing","unvisited","unvisited"],"first_cause":{"kind":"missing_input","root":"A.inputs.C16.views.V1.P","via":["A.cells.C16.E05"]},"count":0,"payload_match":true}
  "C16.E08": {"coord":{"A":{"line":{"lines":[2490,2490],"byte_range":[258823,260129],"five":[1306,1,0,0,"50aca615963a"]},"payload":{"lines":[2490,2490],"byte_range":[258832,260128],"five":[1296,0,0,0,"ea29a72b1a6e"]},"key":"A.cells.C16.E08","value_sha256_short12":"df33079e2a36"},"B":{"line":{"lines":[2440,2440],"byte_range":[213124,214657],"five":[1533,1,0,0,"c379366494ea"]},"payload":{"lines":[2440,2440],"byte_range":[213137,214655],"five":[1518,0,0,0,"d7d27b36f58f"]},"key":"B.cells.C16.E08","value_sha256_short12":"c0d1fedaeb1f"}},"value":null,"output_type":"null","from_node":"layout","to_node":"memory","source_access":["visited_missing","unvisited","unvisited"],"first_cause":{"kind":"missing_input","root":"A.inputs.C16.views.V1.P","via":["A.cells.C16.E05"]},"count":0,"payload_match":true}
  "C16.E09": {"coord":{"A":{"line":{"lines":[2491,2491],"byte_range":[260129,261246],"five":[1117,1,0,0,"3243ef19bb6d"]},"payload":{"lines":[2491,2491],"byte_range":[260138,261245],"five":[1107,0,0,0,"85aa6819eca8"]},"key":"A.cells.C16.E09","value_sha256_short12":"07d25347d164"},"B":{"line":{"lines":[2461,2461],"byte_range":[237716,239028],"five":[1312,1,0,0,"9db359942633"]},"payload":{"lines":[2461,2461],"byte_range":[237729,239026],"five":[1297,0,0,0,"4695747cc707"]},"key":"B.cells.C16.E09","value_sha256_short12":"be801922330d"}},"value":null,"output_type":"null","from_node":"layout","to_node":"io","source_access":["visited_missing","unvisited","unvisited"],"first_cause":{"kind":"missing_input","root":"A.inputs.C16.views.V1.P","via":["A.cells.C16.E05"]},"count":0,"payload_match":true}
  "C16.E10": {"coord":{"A":{"line":{"lines":[2492,2492],"byte_range":[261246,262992],"five":[1746,1,0,0,"fbe6392559e0"]},"payload":{"lines":[2492,2492],"byte_range":[261255,262991],"five":[1736,0,0,0,"a92b7a407f69"]},"key":"A.cells.C16.E10","value_sha256_short12":"f8d23d4af429"},"B":{"line":{"lines":[2482,2482],"byte_range":[274918,276983],"five":[2065,1,0,0,"8a98bc2e3095"]},"payload":{"lines":[2482,2482],"byte_range":[274931,276981],"five":[2050,0,0,0,"92b3eec92331"]},"key":"B.cells.C16.E10","value_sha256_short12":"ebff42b99812"}},"value":null,"output_type":"null","from_node":"layout","to_node":"residual","source_access":["visited_missing","unvisited","unvisited"],"first_cause":{"kind":"missing_input","root":"A.inputs.C16.views.V1.P","via":["A.cells.C16.E05"]},"count":0,"payload_match":true}
  "C16.E11": {"coord":{"A":{"line":{"lines":[2493,2493],"byte_range":[262992,263857],"five":[865,1,0,0,"018a41d97fbb"]},"payload":{"lines":[2493,2493],"byte_range":[263001,263856],"five":[855,0,0,0,"bbce47618ea3"]},"key":"A.cells.C16.E11","value_sha256_short12":"5e28cab8c6c6"},"B":{"line":{"lines":[2503,2503],"byte_range":[296839,297849],"five":[1010,1,0,0,"16519a23dbf4"]},"payload":{"lines":[2503,2503],"byte_range":[296852,297847],"five":[995,0,0,0,"a52d99b3dcd1"]},"key":"B.cells.C16.E11","value_sha256_short12":"3c305d9dcf86"}},"value":[false,false,false,false,false,false],"output_type":"tuple","from_node":"word","to_node":"generic","source_access":["obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C16.E12": {"coord":{"A":{"line":{"lines":[2494,2494],"byte_range":[263857,265768],"five":[1911,1,0,0,"273c0d2e7053"]},"payload":{"lines":[2494,2494],"byte_range":[263866,265767],"five":[1901,0,0,0,"9e88c57ca6a3"]},"key":"A.cells.C16.E12","value_sha256_short12":"bcf5c17571a6"},"B":{"line":{"lines":[2524,2524],"byte_range":[333531,335775],"five":[2244,1,0,0,"dc0a6fd58750"]},"payload":{"lines":[2524,2524],"byte_range":[333544,335773],"five":[2229,0,0,0,"8479a0db957a"]},"key":"B.cells.C16.E12","value_sha256_short12":"fe2fb075544b"}},"value":"NOT_MEM","output_type":"enum","from_node":"type","to_node":"ram","source_access":["obtained","guard_failed","unvisited","unvisited","unvisited","unvisited"],"first_cause":null,"count":1,"payload_match":true}
  "C17.E01": {"coord":{"A":{"line":{"lines":[2496,2496],"byte_range":[265775,266400],"five":[625,1,0,0,"abd42131671f"]},"payload":{"lines":[2496,2496],"byte_range":[265784,266399],"five":[615,0,0,0,"dbb05de71380"]},"key":"A.cells.C17.E01","value_sha256_short12":"7b2ec2caefc6"},"B":{"line":{"lines":[2294,2294],"byte_range":[49731,50479],"five":[748,1,0,0,"eec415157c9a"]},"payload":{"lines":[2294,2294],"byte_range":[49744,50477],"five":[733,0,0,0,"47b9b6b2e865"]},"key":"B.cells.C17.E01","value_sha256_short12":"645b69a775a7"}},"value":"V0","output_type":"enum","from_node":"case","to_node":"view","source_access":["obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C17.E02": {"coord":{"A":{"line":{"lines":[2497,2497],"byte_range":[266400,267293],"five":[893,1,0,0,"3353e6b84770"]},"payload":{"lines":[2497,2497],"byte_range":[266409,267292],"five":[883,0,0,0,"8b15f51e58c6"]},"key":"A.cells.C17.E02","value_sha256_short12":"d335af072031"},"B":{"line":{"lines":[2315,2315],"byte_range":[69295,70345],"five":[1050,1,0,0,"63633ca82c6a"]},"payload":{"lines":[2315,2315],"byte_range":[69308,70343],"five":[1035,0,0,0,"7329043b0df1"]},"key":"B.cells.C17.E02","value_sha256_short12":"a60bae676b98"}},"value":null,"output_type":"null","from_node":"view","to_node":"word","source_access":["obtained","visited_missing"],"first_cause":{"kind":"missing_input","root":"A.inputs.C17.views.V0.F","via":[]},"count":0,"payload_match":true}
  "C17.E03": {"coord":{"A":{"line":{"lines":[2498,2498],"byte_range":[267293,268099],"five":[806,1,0,0,"b3f00f68247a"]},"payload":{"lines":[2498,2498],"byte_range":[267302,268098],"five":[796,0,0,0,"afe99c8b515f"]},"key":"A.cells.C17.E03","value_sha256_short12":"79b41ee321d8"},"B":{"line":{"lines":[2336,2336],"byte_range":[88118,89067],"five":[949,1,0,0,"7b5c09ef0c77"]},"payload":{"lines":[2336,2336],"byte_range":[88131,89065],"five":[934,0,0,0,"489b4e32ecf8"]},"key":"B.cells.C17.E03","value_sha256_short12":"6a91242b4351"}},"value":null,"output_type":"null","from_node":"word","to_node":"type","source_access":["visited_missing"],"first_cause":{"kind":"missing_input","root":"A.inputs.C17.views.V0.F","via":["A.cells.C17.E02"]},"count":0,"payload_match":true}
  "C17.E04": {"coord":{"A":{"line":{"lines":[2499,2499],"byte_range":[268099,268780],"five":[681,1,0,0,"362c25a7d1d7"]},"payload":{"lines":[2499,2499],"byte_range":[268108,268779],"five":[671,0,0,0,"c978f68396dd"]},"key":"A.cells.C17.E04","value_sha256_short12":"198e33df51a8"},"B":{"line":{"lines":[2357,2357],"byte_range":[103811,104611],"five":[800,1,0,0,"190348fefb2b"]},"payload":{"lines":[2357,2357],"byte_range":[103824,104609],"five":[785,0,0,0,"e41fd0b03667"]},"key":"B.cells.C17.E04","value_sha256_short12":"2728d3595d26"}},"value":null,"output_type":"null","from_node":"word","to_node":"octet","source_access":["visited_missing"],"first_cause":{"kind":"missing_input","root":"A.inputs.C17.views.V0.F","via":["A.cells.C17.E02"]},"count":0,"payload_match":true}
  "C17.E05": {"coord":{"A":{"line":{"lines":[2500,2500],"byte_range":[268780,270141],"five":[1361,1,0,0,"88bb9a969068"]},"payload":{"lines":[2500,2500],"byte_range":[268789,270140],"five":[1351,0,0,0,"dcf804d61507"]},"key":"A.cells.C17.E05","value_sha256_short12":"c452f330851b"},"B":{"line":{"lines":[2378,2378],"byte_range":[130957,132547],"five":[1590,1,0,0,"ef89b4caabc2"]},"payload":{"lines":[2378,2378],"byte_range":[130970,132545],"five":[1575,0,0,0,"9dc859dcbca3"]},"key":"B.cells.C17.E05","value_sha256_short12":"e2193b2d9f0a"}},"value":null,"output_type":"null","from_node":"type","to_node":"layout","source_access":["visited_missing","unvisited","unvisited"],"first_cause":{"kind":"missing_input","root":"A.inputs.C17.views.V0.F","via":["A.cells.C17.E03","A.cells.C17.E02"]},"count":0,"payload_match":true}
  "C17.E06": {"coord":{"A":{"line":{"lines":[2501,2501],"byte_range":[270141,271376],"five":[1235,1,0,0,"b5c9a09e8884"]},"payload":{"lines":[2501,2501],"byte_range":[270150,271375],"five":[1225,0,0,0,"5f1ef37a45ae"]},"key":"A.cells.C17.E06","value_sha256_short12":"86b3e9959faa"},"B":{"line":{"lines":[2399,2399],"byte_range":[157135,158585],"five":[1450,1,0,0,"29bbd2779758"]},"payload":{"lines":[2399,2399],"byte_range":[157148,158583],"five":[1435,0,0,0,"403ede61be23"]},"key":"B.cells.C17.E06","value_sha256_short12":"27119753486a"}},"value":null,"output_type":"null","from_node":"layout","to_node":"irq","source_access":["visited_missing","unvisited","unvisited"],"first_cause":{"kind":"missing_input","root":"A.inputs.C17.views.V0.F","via":["A.cells.C17.E05","A.cells.C17.E03","A.cells.C17.E02"]},"count":0,"payload_match":true}
  "C17.E07": {"coord":{"A":{"line":{"lines":[2502,2502],"byte_range":[271376,272756],"five":[1380,1,0,0,"dbd7407a9f4e"]},"payload":{"lines":[2502,2502],"byte_range":[271385,272755],"five":[1370,0,0,0,"7ab336c9faa9"]},"key":"A.cells.C17.E07","value_sha256_short12":"c3af06c1a589"},"B":{"line":{"lines":[2420,2420],"byte_range":[186043,187658],"five":[1615,1,0,0,"02be9a369bc0"]},"payload":{"lines":[2420,2420],"byte_range":[186056,187656],"five":[1600,0,0,0,"72bcc0021486"]},"key":"B.cells.C17.E07","value_sha256_short12":"2682b53748c5"}},"value":null,"output_type":"null","from_node":"layout","to_node":"dma","source_access":["visited_missing","unvisited","unvisited"],"first_cause":{"kind":"missing_input","root":"A.inputs.C17.views.V0.F","via":["A.cells.C17.E05","A.cells.C17.E03","A.cells.C17.E02"]},"count":0,"payload_match":true}
  "C17.E08": {"coord":{"A":{"line":{"lines":[2503,2503],"byte_range":[272756,274098],"five":[1342,1,0,0,"8fd5bb968183"]},"payload":{"lines":[2503,2503],"byte_range":[272765,274097],"five":[1332,0,0,0,"106c0eefdb14"]},"key":"A.cells.C17.E08","value_sha256_short12":"fe68a8d16bbe"},"B":{"line":{"lines":[2441,2441],"byte_range":[214657,216230],"five":[1573,1,0,0,"4cb31f752eaa"]},"payload":{"lines":[2441,2441],"byte_range":[214670,216228],"five":[1558,0,0,0,"021dead0733b"]},"key":"B.cells.C17.E08","value_sha256_short12":"89289d9257cb"}},"value":null,"output_type":"null","from_node":"layout","to_node":"memory","source_access":["visited_missing","unvisited","unvisited"],"first_cause":{"kind":"missing_input","root":"A.inputs.C17.views.V0.F","via":["A.cells.C17.E05","A.cells.C17.E03","A.cells.C17.E02"]},"count":0,"payload_match":true}
  "C17.E09": {"coord":{"A":{"line":{"lines":[2504,2504],"byte_range":[274098,275251],"five":[1153,1,0,0,"fdbb165dc568"]},"payload":{"lines":[2504,2504],"byte_range":[274107,275250],"five":[1143,0,0,0,"beee2e168238"]},"key":"A.cells.C17.E09","value_sha256_short12":"9f036b8add70"},"B":{"line":{"lines":[2462,2462],"byte_range":[239028,240380],"five":[1352,1,0,0,"ee47e26e002c"]},"payload":{"lines":[2462,2462],"byte_range":[239041,240378],"five":[1337,0,0,0,"325e1f54695d"]},"key":"B.cells.C17.E09","value_sha256_short12":"60b4b5289b80"}},"value":null,"output_type":"null","from_node":"layout","to_node":"io","source_access":["visited_missing","unvisited","unvisited"],"first_cause":{"kind":"missing_input","root":"A.inputs.C17.views.V0.F","via":["A.cells.C17.E05","A.cells.C17.E03","A.cells.C17.E02"]},"count":0,"payload_match":true}
  "C17.E10": {"coord":{"A":{"line":{"lines":[2505,2505],"byte_range":[275251,277033],"five":[1782,1,0,0,"d1ea101036a5"]},"payload":{"lines":[2505,2505],"byte_range":[275260,277032],"five":[1772,0,0,0,"734b4b9d679d"]},"key":"A.cells.C17.E10","value_sha256_short12":"a0f68c222638"},"B":{"line":{"lines":[2483,2483],"byte_range":[276983,279088],"five":[2105,1,0,0,"6c8ae9e0b975"]},"payload":{"lines":[2483,2483],"byte_range":[276996,279086],"five":[2090,0,0,0,"0de9229ddefd"]},"key":"B.cells.C17.E10","value_sha256_short12":"b0ec9bc3a9a8"}},"value":null,"output_type":"null","from_node":"layout","to_node":"residual","source_access":["visited_missing","unvisited","unvisited"],"first_cause":{"kind":"missing_input","root":"A.inputs.C17.views.V0.F","via":["A.cells.C17.E05","A.cells.C17.E03","A.cells.C17.E02"]},"count":0,"payload_match":true}
  "C17.E11": {"coord":{"A":{"line":{"lines":[2506,2506],"byte_range":[277033,277810],"five":[777,1,0,0,"665fbd2e9b31"]},"payload":{"lines":[2506,2506],"byte_range":[277042,277809],"five":[767,0,0,0,"34845f9f4729"]},"key":"A.cells.C17.E11","value_sha256_short12":"0a151ce7bd41"},"B":{"line":{"lines":[2504,2504],"byte_range":[297849,298765],"five":[916,1,0,0,"91cf0311bcb8"]},"payload":{"lines":[2504,2504],"byte_range":[297862,298763],"five":[901,0,0,0,"15522b01f97e"]},"key":"B.cells.C17.E11","value_sha256_short12":"7efc88d9d5bf"}},"value":null,"output_type":"null","from_node":"word","to_node":"generic","source_access":["visited_missing"],"first_cause":{"kind":"missing_input","root":"A.inputs.C17.views.V0.F","via":["A.cells.C17.E02"]},"count":0,"payload_match":true}
  "C17.E12": {"coord":{"A":{"line":{"lines":[2507,2507],"byte_range":[277810,279716],"five":[1906,1,0,0,"d5ded2e1b833"]},"payload":{"lines":[2507,2507],"byte_range":[277819,279715],"five":[1896,0,0,0,"c77d8df7aee5"]},"key":"A.cells.C17.E12","value_sha256_short12":"f36b4b6656ed"},"B":{"line":{"lines":[2525,2525],"byte_range":[335775,338006],"five":[2231,1,0,0,"2ad731ed2bbc"]},"payload":{"lines":[2525,2525],"byte_range":[335788,338004],"five":[2216,0,0,0,"03da63b5990f"]},"key":"B.cells.C17.E12","value_sha256_short12":"5135ac6e0f95"}},"value":null,"output_type":"null","from_node":"type","to_node":"ram","source_access":["visited_missing","unvisited","unvisited","unvisited","unvisited","unvisited"],"first_cause":{"kind":"missing_input","root":"A.inputs.C17.views.V0.F","via":["A.cells.C17.E03","A.cells.C17.E02"]},"count":0,"payload_match":true}
  "C18.E01": {"coord":{"A":{"line":{"lines":[2509,2509],"byte_range":[279723,280348],"five":[625,1,0,0,"b6bbac00586b"]},"payload":{"lines":[2509,2509],"byte_range":[279732,280347],"five":[615,0,0,0,"a67627574049"]},"key":"A.cells.C18.E01","value_sha256_short12":"77a0aaa881cd"},"B":{"line":{"lines":[2295,2295],"byte_range":[50479,51227],"five":[748,1,0,0,"3a4333438ae7"]},"payload":{"lines":[2295,2295],"byte_range":[50492,51225],"five":[733,0,0,0,"3f2ed0071e6b"]},"key":"B.cells.C18.E01","value_sha256_short12":"d164f6e806d7"}},"value":"V1","output_type":"enum","from_node":"case","to_node":"view","source_access":["obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C18.E02": {"coord":{"A":{"line":{"lines":[2510,2510],"byte_range":[280348,281292],"five":[944,1,0,0,"45d19daf933b"]},"payload":{"lines":[2510,2510],"byte_range":[280357,281291],"five":[934,0,0,0,"5f514f269c49"]},"key":"A.cells.C18.E02","value_sha256_short12":"17c521298b0c"},"B":{"line":{"lines":[2316,2316],"byte_range":[70345,71454],"five":[1109,1,0,0,"e92c91c02c2d"]},"payload":{"lines":[2316,2316],"byte_range":[70358,71452],"five":[1094,0,0,0,"8003f8ef216f"]},"key":"B.cells.C18.E02","value_sha256_short12":"4a43d401b529"}},"value":2213,"output_type":"unsigned long","from_node":"view","to_node":"word","source_access":["obtained","obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C18.E03": {"coord":{"A":{"line":{"lines":[2511,2511],"byte_range":[281292,282163],"five":[871,1,0,0,"bedd7958a9ce"]},"payload":{"lines":[2511,2511],"byte_range":[281301,282162],"five":[861,0,0,0,"bbacc87bdd3a"]},"key":"A.cells.C18.E03","value_sha256_short12":"b9f020feee9b"},"B":{"line":{"lines":[2337,2337],"byte_range":[89067,90091],"five":[1024,1,0,0,"de54688e844e"]},"payload":{"lines":[2337,2337],"byte_range":[89080,90089],"five":[1009,0,0,0,"b7c6dc594cd4"]},"key":"B.cells.C18.E03","value_sha256_short12":"a7fb8195bcb0"}},"value":[2048,"DMA"],"output_type":"tuple","from_node":"word","to_node":"type","source_access":["obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C18.E04": {"coord":{"A":{"line":{"lines":[2512,2512],"byte_range":[282163,282879],"five":[716,1,0,0,"b2210ee61400"]},"payload":{"lines":[2512,2512],"byte_range":[282172,282878],"five":[706,0,0,0,"95e80a502da5"]},"key":"A.cells.C18.E04","value_sha256_short12":"71d782abb822"},"B":{"line":{"lines":[2358,2358],"byte_range":[104611,105452],"five":[841,1,0,0,"ad8a71fa4c55"]},"payload":{"lines":[2358,2358],"byte_range":[104624,105450],"five":[826,0,0,0,"0afb8d495d00"]},"key":"B.cells.C18.E04","value_sha256_short12":"977dba1bb427"}},"value":165,"output_type":"unsigned long","from_node":"word","to_node":"octet","source_access":["obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C18.E05": {"coord":{"A":{"line":{"lines":[2513,2513],"byte_range":[282879,284211],"five":[1332,1,0,0,"f486896f2744"]},"payload":{"lines":[2513,2513],"byte_range":[282888,284210],"five":[1322,0,0,0,"6e1d9712a7a9"]},"key":"A.cells.C18.E05","value_sha256_short12":"6c3368a4b591"},"B":{"line":{"lines":[2379,2379],"byte_range":[132547,134116],"five":[1569,1,0,0,"375d65e3014e"]},"payload":{"lines":[2379,2379],"byte_range":[132560,134114],"five":[1554,0,0,0,"3893d896d041"]},"key":"B.cells.C18.E05","value_sha256_short12":"6d98498c2799"}},"value":"DMA","output_type":"enum","from_node":"type","to_node":"layout","source_access":["obtained","obtained","obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C18.E06": {"coord":{"A":{"line":{"lines":[2514,2514],"byte_range":[284211,285399],"five":[1188,1,0,0,"536a5f81da9c"]},"payload":{"lines":[2514,2514],"byte_range":[284220,285398],"five":[1178,0,0,0,"a44103a0cfea"]},"key":"A.cells.C18.E06","value_sha256_short12":"9d3000a34396"},"B":{"line":{"lines":[2400,2400],"byte_range":[158585,159990],"five":[1405,1,0,0,"270c7ebd75a7"]},"payload":{"lines":[2400,2400],"byte_range":[158598,159988],"five":[1390,0,0,0,"c32f52b95a65"]},"key":"B.cells.C18.E06","value_sha256_short12":"b1b251052418"}},"value":null,"output_type":"null","from_node":"layout","to_node":"irq","source_access":["obtained","guard_failed","unvisited"],"first_cause":{"kind":"guard_mismatch","root":"A.cells.C18.E06.layout_matches","via":[],"actual":"DMA","allowed":["IRQ"]},"count":0,"payload_match":true}
  "C18.E07": {"coord":{"A":{"line":{"lines":[2515,2515],"byte_range":[285399,286837],"five":[1438,1,0,0,"f6164c4a6195"]},"payload":{"lines":[2515,2515],"byte_range":[285408,286836],"five":[1428,0,0,0,"44262ff8ed39"]},"key":"A.cells.C18.E07","value_sha256_short12":"46fdf12e4d53"},"B":{"line":{"lines":[2421,2421],"byte_range":[187658,189339],"five":[1681,1,0,0,"5947f3876597"]},"payload":{"lines":[2421,2421],"byte_range":[187671,189337],"five":[1666,0,0,0,"906eff29c2e8"]},"key":"B.cells.C18.E07","value_sha256_short12":"804c2a9a843c"}},"value":[1,"8+16",2,"B",true,false,false],"output_type":"tuple","from_node":"layout","to_node":"dma","source_access":["obtained","obtained","obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C18.E08": {"coord":{"A":{"line":{"lines":[2516,2516],"byte_range":[286837,288132],"five":[1295,1,0,0,"e3868cdc39c0"]},"payload":{"lines":[2516,2516],"byte_range":[286846,288131],"five":[1285,0,0,0,"fbda86054b19"]},"key":"A.cells.C18.E08","value_sha256_short12":"371c4dd3cd94"},"B":{"line":{"lines":[2442,2442],"byte_range":[216230,217758],"five":[1528,1,0,0,"b5bc4df621f9"]},"payload":{"lines":[2442,2442],"byte_range":[216243,217756],"five":[1513,0,0,0,"5c1d2ea91f1c"]},"key":"B.cells.C18.E08","value_sha256_short12":"aabb68106859"}},"value":null,"output_type":"null","from_node":"layout","to_node":"memory","source_access":["obtained","guard_failed","unvisited"],"first_cause":{"kind":"guard_mismatch","root":"A.cells.C18.E08.layout_matches","via":[],"actual":"DMA","allowed":["MEM"]},"count":0,"payload_match":true}
  "C18.E09": {"coord":{"A":{"line":{"lines":[2517,2517],"byte_range":[288132,289237],"five":[1105,1,0,0,"d5197dccd273"]},"payload":{"lines":[2517,2517],"byte_range":[288141,289236],"five":[1095,0,0,0,"c6df30ac58bb"]},"key":"A.cells.C18.E09","value_sha256_short12":"23e755492b96"},"B":{"line":{"lines":[2463,2463],"byte_range":[240380,241686],"five":[1306,1,0,0,"958ec7b38434"]},"payload":{"lines":[2463,2463],"byte_range":[240393,241684],"five":[1291,0,0,0,"6183af215a69"]},"key":"B.cells.C18.E09","value_sha256_short12":"66e3491d7e20"}},"value":null,"output_type":"null","from_node":"layout","to_node":"io","source_access":["obtained","guard_failed","unvisited"],"first_cause":{"kind":"guard_mismatch","root":"A.cells.C18.E09.layout_matches","via":[],"actual":"DMA","allowed":["IO"]},"count":0,"payload_match":true}
  "C18.E10": {"coord":{"A":{"line":{"lines":[2518,2518],"byte_range":[289237,291187],"five":[1950,1,0,0,"e7283eefee88"]},"payload":{"lines":[2518,2518],"byte_range":[289246,291186],"five":[1940,0,0,0,"3abd5f662982"]},"key":"A.cells.C18.E10","value_sha256_short12":"25e187134343"},"B":{"line":{"lines":[2484,2484],"byte_range":[279088,281361],"five":[2273,1,0,0,"38a9e1916db1"]},"payload":{"lines":[2484,2484],"byte_range":[279101,281359],"five":[2258,0,0,0,"68b1a9ea81cf"]},"key":"B.cells.C18.E10","value_sha256_short12":"f5cf6370b747"}},"value":32,"output_type":"unsigned long","from_node":"layout","to_node":"residual","source_access":["obtained","obtained","obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C18.E11": {"coord":{"A":{"line":{"lines":[2519,2519],"byte_range":[291187,292052],"five":[865,1,0,0,"a0821d812652"]},"payload":{"lines":[2519,2519],"byte_range":[291196,292051],"five":[855,0,0,0,"7cf5c5d1aa57"]},"key":"A.cells.C18.E11","value_sha256_short12":"8ada37f86936"},"B":{"line":{"lines":[2505,2505],"byte_range":[298765,299775],"five":[1010,1,0,0,"828e3df51283"]},"payload":{"lines":[2505,2505],"byte_range":[298778,299773],"five":[995,0,0,0,"24500e0a4b1e"]},"key":"B.cells.C18.E11","value_sha256_short12":"1afe70c0afc1"}},"value":[false,false,false,false,false,false],"output_type":"tuple","from_node":"word","to_node":"generic","source_access":["obtained"],"first_cause":null,"count":1,"payload_match":true}
  "C18.E12": {"coord":{"A":{"line":{"lines":[2520,2520],"byte_range":[292052,293963],"five":[1911,1,0,0,"bfd67801b4a3"]},"payload":{"lines":[2520,2520],"byte_range":[292061,293962],"five":[1901,0,0,0,"626e739025d4"]},"key":"A.cells.C18.E12","value_sha256_short12":"0169ab2138c0"},"B":{"line":{"lines":[2526,2526],"byte_range":[338006,340250],"five":[2244,1,0,0,"584448cfac63"]},"payload":{"lines":[2526,2526],"byte_range":[338019,340248],"five":[2229,0,0,0,"b11b11941da1"]},"key":"B.cells.C18.E12","value_sha256_short12":"c766f8b0a52a"}},"value":"NOT_MEM","output_type":"enum","from_node":"type","to_node":"ram","source_access":["obtained","guard_failed","unvisited","unvisited","unvisited","unvisited"],"first_cause":null,"count":1,"payload_match":true}
~~~

## 三处补证的成品回开

~~~yaml
documentary_evidence:
  "R253-01": {"source":{"path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-BRIDGE-BUS-NUMBERS-253-review.md","ref":"refs/heads/agent/MYOS2-LEAD-002","version_short12":"e0837647b02d","blob":"ba8eed7dcf0a","key":"I253.D00-253 原序","used_at":"D补证输入与消费指向同一实句","lines":[247,247],"byte_range":[23236,23620],"five":[384,1,0,0,"241186430c62"]},"inner":{"lines":[160,160],"byte_range":[18699,19083],"five":[384,1,0,0,"241186430c62"]},"old_empty":{"lines":[248,248],"byte_range":[23620,23621],"five":[1,1,0,0,"01ba4719c80b"]},"uses":260,"use_ranges_sha256_short12":"812f2572a9f3","explicit_repair_reopened":{"lines":[247,247],"byte_range":[23236,23620],"five":[384,1,0,0,"241186430c62"]},"D_current_key":"/repairs/R253-01","D_current_source":{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pnp-resource-flags-255/deferred-findings.yaml","version":"作者冻结字节","blob":"218fecdbb8f0","sha256_short12":"4003c5ec14f2","key":"/repairs/R253-01","used_at":"E独立回取并复算三项","lines":[26578,26578],"byte_range":[463448,469803],"five":[6355,1,0,0,"ae36687aae88"]}}
  "R254-01": {"originals":153,"old_items":151,"new_items":2,"actual_recent_decisions":{"CLOSED":150,"OPEN":3},"original_form_counts":{"逐项明文":105,"逐项文字诊断":46,"实际独立成员签":2},"checked_originals_sha256_short12":"378532dd65fb","proof_source":{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcix-read-split-limits-254/deferred-findings.yaml","ref":"refs/heads/claude/dazzling-cori-q0dnyt","version_short12":"bb1d67b47a45","blob":"04b3cd391ee6","key":"/documentation_history","used_at":"151条旧首诊原字段逐笔纠正","lines":[27889,28039],"byte_range":[1886382,2270458],"five":[384076,151,0,0,"2a72b4257440"]},"D_current_key":"/repairs/R254-01","D_current_source":{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pnp-resource-flags-255/deferred-findings.yaml","version":"作者冻结字节","blob":"218fecdbb8f0","sha256_short12":"4003c5ec14f2","key":"/repairs/R254-01","used_at":"E独立回取并复算三项","lines":[26579,26579],"byte_range":[469803,470895],"five":[1092,1,0,0,"8af85caa63cb"]}}
  "R254-02": {"graph_groups":66,"sum_full":[10662,6636,4026,6780],"sum_sample":[2718,1788,930,1864],"source_and_data":{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-virtual-channel-resources-248/facts-and-boundaries.yaml","ref":"refs/heads/claude/dazzling-cori-q0dnyt","version_short12":"773ea4f31cef","blob":"a9a9365af4a4","key":"A第248批实格及必要结构","used_at":"R254-02 历史图独立重计","lines":[416,700],"byte_range":[6872,476225],"five":[469353,285,0,0,"8df72abbb9c1"]},"last_cell":{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-virtual-channel-resources-248/facts-and-boundaries.yaml","ref":"refs/heads/claude/dazzling-cori-q0dnyt","version_short12":"773ea4f31cef","blob":"a9a9365af4a4","key":"E14","used_at":"独立末格及输入窗","lines":[700,700],"byte_range":[474389,476225],"five":[1836,1,0,0,"be8c756c819d"]},"first_cause":{"cause":"DEPENDENCY_ABSENT","check":"E05","root":{"cause":"SCALAR_WITNESS_ABSENT","check":"PC","target":{"slot":"PC","function":"F0","relative":[12,14],"absolute":[396,398],"width":2,"witness_window":[384,436],"visible_prefix_bytes":2,"visible_prefix_window":[396,398]}}},"histories_full_sha256_short12":"aaa036890cfb","histories_sample_sha256_short12":"03dcd8e97ded","D_current_key":"/repairs/R254-02","D_current_source":{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pnp-resource-flags-255/deferred-findings.yaml","version":"作者冻结字节","blob":"218fecdbb8f0","sha256_short12":"4003c5ec14f2","key":"/repairs/R254-02","used_at":"E独立回取并复算三项","lines":[26580,26580],"byte_range":[470895,474137],"five":[3242,1,0,0,"3ec08916644c"]}}
~~~

## 本次已取的各签前样

~~~yaml
recorded_stage_samples:
  "FIRST": {"stage":"FIRST","raw_capture_short12":"a471f14dd62f","totals":[96,52,44,52],"case_order":["C06","C08","C12","C17"],"coordinate_columns":["原行","载荷半开段","载荷含尾短12","结构化值短12"],"graph_pairs":{"A":{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pnp-resource-flags-255/facts-and-boundaries.yaml","blob":"2d9171234347","five":[293963,2520,0,0,"3edb5abb7209"],"consumed_cell_line_range":[2353,2507]},"B":{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pnp-resource-flags-255/kernel-pnp-resource-flags-paths.dot","blob":"707b33e73e38","five":[340257,2528,0,0,"0536b2fe7f71"],"consumed_cell_line_range":[2283,2525]}},"cells":{"C06.E01":{"A":[2353,[110546,111161],"1381122204fd","2dd2e2c12014"],"B":[2283,[41516,42249],"ccc2318a7482","06d10e997ea9"],"given_result":"V1","first_cause":null,"event_count":1},"C06.E02":{"A":[2354,[111171,112120],"421cd07e15f9","f05ecc0bdf8b"],"B":[2304,[57076,58185],"fc52a5af3f34","b4188567d5de"],"given_result":536873059,"first_cause":null,"event_count":1},"C06.E03":{"A":[2355,[112130,112996],"bd0fe9e3a035","b2b78f3ea4ba"],"B":[2325,[76867,77881],"087b13a1d573","505209170562"],"given_result":[2048,"DMA"],"first_cause":null,"event_count":1},"C06.E04":{"A":[2356,[113006,113715],"62bd3507d6d1","7d341a01e881"],"B":[2346,[94574,95403],"17a850413e52","0c52341ed7fa"],"given_result":99,"first_cause":null,"event_count":1},"C06.E05":{"A":[2357,[113725,115047],"995e5a231b8a","c051d42e30cf"],"B":[2367,[113568,115122],"e71c0235abf4","b60ae45653a1"],"given_result":"DMA","first_cause":null,"event_count":1},"C06.E06":{"A":[2358,[115057,116235],"10af1cd10bd1","b84e884c7709"],"B":[2388,[141612,143002],"22348e34d5da","d94dd13eb280"],"given_result":null,"first_cause":{"kind":"guard_mismatch","root":"A.cells.C06.E06.layout_matches","via":[],"actual":"DMA","allowed":["IRQ"]},"event_count":0},"C06.E07":{"A":[2359,[116245,117685],"0888f283aefb","78052f801c55"],"B":[2409,[168582,170260],"3cde1d9fd229","c98df85a4590"],"given_result":[3,"UNNAMED_3",1,"A",false,false,false],"first_cause":null,"event_count":1},"C06.E08":{"A":[2360,[117695,118980],"5dd571c1cb73","3e8e1d28f3f9"],"B":[2430,[197400,198913],"738993dc315b","b1c746aa5dfa"],"given_result":null,"first_cause":{"kind":"guard_mismatch","root":"A.cells.C06.E08.layout_matches","via":[],"actual":"DMA","allowed":["MEM"]},"event_count":0},"C06.E09":{"A":[2361,[118990,120085],"08a608b3df7c","10abde1b910b"],"B":[2451,[224594,225885],"8d2dcc477747","19cf5d94f112"],"given_result":null,"first_cause":{"kind":"guard_mismatch","root":"A.cells.C06.E09.layout_matches","via":[],"actual":"DMA","allowed":["IO"]},"event_count":0},"C06.E10":{"A":[2362,[120095,122034],"56d1b1adb9e9","d48360c5ad2a"],"B":[2472,[253148,255405],"86d0ce1a243a","9ef3e2590cd7"],"given_result":32,"first_cause":null,"event_count":1},"C06.E11":{"A":[2363,[122044,122902],"0ef10461b68c","3b4036d3f82f"],"B":[2493,[286751,287749],"6c4906cf03ee","742eaec82a58"],"given_result":[false,false,false,false,true,false],"first_cause":null,"event_count":1},"C06.E12":{"A":[2364,[122912,124813],"5ca88c05dd1e","031395631002"],"B":[2514,[311299,313528],"174435850417","ccb0f922548b"],"given_result":"NOT_MEM","first_cause":null,"event_count":1},"C08.E01":{"A":[2379,[138981,139596],"e14d49d12e26","f64da0b79f60"],"B":[2285,[43012,43745],"c9f9ccab3e60","e23bb3a26ab5"],"given_result":"V1","first_cause":null,"event_count":1},"C08.E02":{"A":[2380,[139606,140558],"0f26d6debf53","f0430f8d31f7"],"B":[2306,[59321,60433],"6e6dd9e1b50a","dbdc1c12cfc5"],"given_result":2264974079,"first_cause":null,"event_count":1},"C08.E03":{"A":[2381,[140568,141433],"15af19d007f5","ade60ff225f5"],"B":[2327,[78922,79935],"56f0544807ee","4ab0f1ded586"],"given_result":[512,"MEM"],"first_cause":null,"event_count":1},"C08.E04":{"A":[2382,[141443,142155],"f1c1364ed0bd","fad781577898"],"B":[2348,[96259,97091],"38c250d6d053","37f87b046ec6"],"given_result":255,"first_cause":null,"event_count":1},"C08.E05":{"A":[2383,[142165,143486],"2b4b012780b4","060b4d899816"],"B":[2369,[116705,118258],"6cc7f677d138","785cbeed7703"],"given_result":"MEM","first_cause":null,"event_count":1},"C08.E06":{"A":[2384,[143496,144674],"80da3ae19c5d","9205634d9987"],"B":[2390,[144422,145812],"c855f9c3a678","9ab0164a7c7f"],"given_result":null,"first_cause":{"kind":"guard_mismatch","root":"A.cells.C08.E06.layout_matches","via":[],"actual":"MEM","allowed":["IRQ"]},"event_count":0},"C08.E07":{"A":[2385,[144684,146007],"943debb7d00f","56ea75d71e6a"],"B":[2411,[171845,173400],"8aa1a41eaf11","2e41159ca10a"],"given_result":null,"first_cause":{"kind":"guard_mismatch","root":"A.cells.C08.E07.layout_matches","via":[],"actual":"MEM","allowed":["DMA"]},"event_count":0},"C08.E08":{"A":[2386,[146017,147387],"6a7a2bc58801","c92478449127"],"B":[2432,[200551,202151],"90a0f3a3ad7d","5f66075020b8"],"given_result":[3,"32",true,true,true,true,true,true],"first_cause":null,"event_count":1},"C08.E09":{"A":[2387,[147397,148492],"14611130406e","b47ee2eb2c33"],"B":[2453,[227206,228497],"4731990ebd32","9c122dcd7403"],"given_result":null,"first_cause":{"kind":"guard_mismatch","root":"A.cells.C08.E09.layout_matches","via":[],"actual":"MEM","allowed":["IO"]},"event_count":0},"C08.E10":{"A":[2388,[148502,150396],"f696b3ec3bcf","25d84214d4ad"],"B":[2474,[257645,259857],"025061805c50","24fc30145608"],"given_result":0,"first_cause":null,"event_count":1},"C08.E11":{"A":[2389,[150406,151261],"c6db267eafbf","b7e4177290ce"],"B":[2495,[288778,289773],"c2b4976675a4","cd7bc7e9fbe0"],"given_result":[false,true,true,false,false,true],"first_cause":null,"event_count":1},"C08.E12":{"A":[2390,[151271,153115],"5942d0ad7cab","a54d0b67dc12"],"B":[2516,[315726,317890],"ec949a533546","b85e34fbe009"],"given_result":["SYSTEM_RAM",true,true],"first_cause":null,"event_count":1},"C12.E01":{"A":[2431,[195503,196118],"37c99c0197cb","c56b5a62673c"],"B":[2289,[46004,46737],"117d98c7e474","3b8c7179853c"],"given_result":"V1","first_cause":null,"event_count":1},"C12.E02":{"A":[2432,[196128,197059],"b0c8c825292d","e77ad034842d"],"B":[2310,[63769,64860],"1d590eb95c5b","24837f4fb087"],"given_result":933,"first_cause":null,"event_count":1},"C12.E03":{"A":[2433,[197069,197927],"01a1bdaaaa88","86fedde4392f"],"B":[2331,[83012,84018],"1775273c7aab","7c7b91186c56"],"given_result":[768,"REG"],"first_cause":null,"event_count":1},"C12.E04":{"A":[2434,[197937,198642],"922c5e8aa3a3","9766fbcf9a71"],"B":[2352,[99621,100446],"f7b726348964","38afb1462520"],"given_result":165,"first_cause":null,"event_count":1},"C12.E05":{"A":[2435,[198652,200020],"cedb2801f638","66d82d9bb592"],"B":[2373,[122974,124574],"dc4d2e10deac","b568ea434a75"],"given_result":"NO_PNP_LAYOUT","first_cause":null,"event_count":1},"C12.E06":{"A":[2436,[200030,201228],"e73f79d5a510","0e6732813da2"],"B":[2394,[150040,151450],"aa42f14f9153","b56d9701b16e"],"given_result":null,"first_cause":{"kind":"guard_mismatch","root":"A.cells.C12.E06.layout_matches","via":[],"actual":"NO_PNP_LAYOUT","allowed":["IRQ"]},"event_count":0},"C12.E07":{"A":[2437,[201238,202581],"78ed7303544f","d6340526d904"],"B":[2415,[178123,179698],"a4ba52547b4b","eb4df8ee3dc9"],"given_result":null,"first_cause":{"kind":"guard_mismatch","root":"A.cells.C12.E07.layout_matches","via":[],"actual":"NO_PNP_LAYOUT","allowed":["DMA"]},"event_count":0},"C12.E08":{"A":[2438,[202591,203896],"9f717992e9c1","2d0305a8793c"],"B":[2436,[206947,208480],"319761090f47","e01f862b4799"],"given_result":null,"first_cause":{"kind":"guard_mismatch","root":"A.cells.C12.E08.layout_matches","via":[],"actual":"NO_PNP_LAYOUT","allowed":["MEM"]},"event_count":0},"C12.E09":{"A":[2439,[203906,205021],"6a1c803a37f2","3cb6afd17cdb"],"B":[2457,[232427,233738],"a2454163f129","784c4f1748a2"],"given_result":null,"first_cause":{"kind":"guard_mismatch","root":"A.cells.C12.E09.layout_matches","via":[],"actual":"NO_PNP_LAYOUT","allowed":["IO"]},"event_count":0},"C12.E10":{"A":[2440,[205031,206793],"f6a68e95fd02","6ea56fffd6b1"],"B":[2478,[266521,268609],"e339b4f0d279","f9227187f114"],"given_result":null,"first_cause":{"kind":"guard_mismatch","root":"A.cells.C12.E10.layout_matches","via":[],"actual":"NO_PNP_LAYOUT","allowed":["IRQ","DMA","MEM","IO"]},"event_count":0},"C12.E11":{"A":[2441,[206803,207657],"0e62ae1bd967","5c2f76023faa"],"B":[2499,[292814,293808],"4558d23f0d7e","d0f64a56f463"],"given_result":[false,false,false,false,false,false],"first_cause":null,"event_count":1},"C12.E12":{"A":[2442,[207667,209567],"cd525977cc41","47a4120ee757"],"B":[2520,[324590,326818],"ec2067de86e6","07e8057a7815"],"given_result":"NOT_MEM","first_cause":null,"event_count":1},"C17.E01":{"A":[2496,[265784,266399],"dbb05de71380","7b2ec2caefc6"],"B":[2294,[49744,50477],"47b9b6b2e865","645b69a775a7"],"given_result":"V0","first_cause":null,"event_count":1},"C17.E02":{"A":[2497,[266409,267292],"8b15f51e58c6","d335af072031"],"B":[2315,[69308,70343],"7329043b0df1","a60bae676b98"],"given_result":null,"first_cause":{"kind":"missing_input","root":"A.inputs.C17.views.V0.F","via":[]},"event_count":0},"C17.E03":{"A":[2498,[267302,268098],"afe99c8b515f","79b41ee321d8"],"B":[2336,[88131,89065],"489b4e32ecf8","6a91242b4351"],"given_result":null,"first_cause":{"kind":"missing_input","root":"A.inputs.C17.views.V0.F","via":["A.cells.C17.E02"]},"event_count":0},"C17.E04":{"A":[2499,[268108,268779],"c978f68396dd","198e33df51a8"],"B":[2357,[103824,104609],"e41fd0b03667","2728d3595d26"],"given_result":null,"first_cause":{"kind":"missing_input","root":"A.inputs.C17.views.V0.F","via":["A.cells.C17.E02"]},"event_count":0},"C17.E05":{"A":[2500,[268789,270140],"dcf804d61507","c452f330851b"],"B":[2378,[130970,132545],"9dc859dcbca3","e2193b2d9f0a"],"given_result":null,"first_cause":{"kind":"missing_input","root":"A.inputs.C17.views.V0.F","via":["A.cells.C17.E03","A.cells.C17.E02"]},"event_count":0},"C17.E06":{"A":[2501,[270150,271375],"5f1ef37a45ae","86b3e9959faa"],"B":[2399,[157148,158583],"403ede61be23","27119753486a"],"given_result":null,"first_cause":{"kind":"missing_input","root":"A.inputs.C17.views.V0.F","via":["A.cells.C17.E05","A.cells.C17.E03","A.cells.C17.E02"]},"event_count":0},"C17.E07":{"A":[2502,[271385,272755],"7ab336c9faa9","c3af06c1a589"],"B":[2420,[186056,187656],"72bcc0021486","2682b53748c5"],"given_result":null,"first_cause":{"kind":"missing_input","root":"A.inputs.C17.views.V0.F","via":["A.cells.C17.E05","A.cells.C17.E03","A.cells.C17.E02"]},"event_count":0},"C17.E08":{"A":[2503,[272765,274097],"106c0eefdb14","fe68a8d16bbe"],"B":[2441,[214670,216228],"021dead0733b","89289d9257cb"],"given_result":null,"first_cause":{"kind":"missing_input","root":"A.inputs.C17.views.V0.F","via":["A.cells.C17.E05","A.cells.C17.E03","A.cells.C17.E02"]},"event_count":0},"C17.E09":{"A":[2504,[274107,275250],"beee2e168238","9f036b8add70"],"B":[2462,[239041,240378],"325e1f54695d","60b4b5289b80"],"given_result":null,"first_cause":{"kind":"missing_input","root":"A.inputs.C17.views.V0.F","via":["A.cells.C17.E05","A.cells.C17.E03","A.cells.C17.E02"]},"event_count":0},"C17.E10":{"A":[2505,[275260,277032],"734b4b9d679d","a0f68c222638"],"B":[2483,[276996,279086],"0de9229ddefd","b0ec9bc3a9a8"],"given_result":null,"first_cause":{"kind":"missing_input","root":"A.inputs.C17.views.V0.F","via":["A.cells.C17.E05","A.cells.C17.E03","A.cells.C17.E02"]},"event_count":0},"C17.E11":{"A":[2506,[277042,277809],"34845f9f4729","0a151ce7bd41"],"B":[2504,[297862,298763],"15522b01f97e","7efc88d9d5bf"],"given_result":null,"first_cause":{"kind":"missing_input","root":"A.inputs.C17.views.V0.F","via":["A.cells.C17.E02"]},"event_count":0},"C17.E12":{"A":[2507,[277819,279715],"c77d8df7aee5","f36b4b6656ed"],"B":[2525,[335788,338004],"03da63b5990f","5135ac6e0f95"],"given_result":null,"first_cause":{"kind":"missing_input","root":"A.inputs.C17.views.V0.F","via":["A.cells.C17.E03","A.cells.C17.E02"]},"event_count":0}}}
  "D": {"stage":"D","raw_capture_short12":"b7c5a8060514","totals":[96,52,44,52],"case_order":["C06","C08","C12","C17"],"coordinate_columns":["原行","载荷半开段","载荷含尾短12","结构化值短12"],"graph_pairs":{"A":{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pnp-resource-flags-255/facts-and-boundaries.yaml","blob":"2d9171234347","five":[293963,2520,0,0,"3edb5abb7209"],"consumed_cell_line_range":[2353,2507]},"B":{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pnp-resource-flags-255/kernel-pnp-resource-flags-paths.dot","blob":"707b33e73e38","five":[340257,2528,0,0,"0536b2fe7f71"],"consumed_cell_line_range":[2283,2525]}},"cells":{"C06.E01":{"A":[2353,[110546,111161],"1381122204fd","2dd2e2c12014"],"B":[2283,[41516,42249],"ccc2318a7482","06d10e997ea9"],"given_result":"V1","first_cause":null,"event_count":1},"C06.E02":{"A":[2354,[111171,112120],"421cd07e15f9","f05ecc0bdf8b"],"B":[2304,[57076,58185],"fc52a5af3f34","b4188567d5de"],"given_result":536873059,"first_cause":null,"event_count":1},"C06.E03":{"A":[2355,[112130,112996],"bd0fe9e3a035","b2b78f3ea4ba"],"B":[2325,[76867,77881],"087b13a1d573","505209170562"],"given_result":[2048,"DMA"],"first_cause":null,"event_count":1},"C06.E04":{"A":[2356,[113006,113715],"62bd3507d6d1","7d341a01e881"],"B":[2346,[94574,95403],"17a850413e52","0c52341ed7fa"],"given_result":99,"first_cause":null,"event_count":1},"C06.E05":{"A":[2357,[113725,115047],"995e5a231b8a","c051d42e30cf"],"B":[2367,[113568,115122],"e71c0235abf4","b60ae45653a1"],"given_result":"DMA","first_cause":null,"event_count":1},"C06.E06":{"A":[2358,[115057,116235],"10af1cd10bd1","b84e884c7709"],"B":[2388,[141612,143002],"22348e34d5da","d94dd13eb280"],"given_result":null,"first_cause":{"kind":"guard_mismatch","root":"A.cells.C06.E06.layout_matches","via":[],"actual":"DMA","allowed":["IRQ"]},"event_count":0},"C06.E07":{"A":[2359,[116245,117685],"0888f283aefb","78052f801c55"],"B":[2409,[168582,170260],"3cde1d9fd229","c98df85a4590"],"given_result":[3,"UNNAMED_3",1,"A",false,false,false],"first_cause":null,"event_count":1},"C06.E08":{"A":[2360,[117695,118980],"5dd571c1cb73","3e8e1d28f3f9"],"B":[2430,[197400,198913],"738993dc315b","b1c746aa5dfa"],"given_result":null,"first_cause":{"kind":"guard_mismatch","root":"A.cells.C06.E08.layout_matches","via":[],"actual":"DMA","allowed":["MEM"]},"event_count":0},"C06.E09":{"A":[2361,[118990,120085],"08a608b3df7c","10abde1b910b"],"B":[2451,[224594,225885],"8d2dcc477747","19cf5d94f112"],"given_result":null,"first_cause":{"kind":"guard_mismatch","root":"A.cells.C06.E09.layout_matches","via":[],"actual":"DMA","allowed":["IO"]},"event_count":0},"C06.E10":{"A":[2362,[120095,122034],"56d1b1adb9e9","d48360c5ad2a"],"B":[2472,[253148,255405],"86d0ce1a243a","9ef3e2590cd7"],"given_result":32,"first_cause":null,"event_count":1},"C06.E11":{"A":[2363,[122044,122902],"0ef10461b68c","3b4036d3f82f"],"B":[2493,[286751,287749],"6c4906cf03ee","742eaec82a58"],"given_result":[false,false,false,false,true,false],"first_cause":null,"event_count":1},"C06.E12":{"A":[2364,[122912,124813],"5ca88c05dd1e","031395631002"],"B":[2514,[311299,313528],"174435850417","ccb0f922548b"],"given_result":"NOT_MEM","first_cause":null,"event_count":1},"C08.E01":{"A":[2379,[138981,139596],"e14d49d12e26","f64da0b79f60"],"B":[2285,[43012,43745],"c9f9ccab3e60","e23bb3a26ab5"],"given_result":"V1","first_cause":null,"event_count":1},"C08.E02":{"A":[2380,[139606,140558],"0f26d6debf53","f0430f8d31f7"],"B":[2306,[59321,60433],"6e6dd9e1b50a","dbdc1c12cfc5"],"given_result":2264974079,"first_cause":null,"event_count":1},"C08.E03":{"A":[2381,[140568,141433],"15af19d007f5","ade60ff225f5"],"B":[2327,[78922,79935],"56f0544807ee","4ab0f1ded586"],"given_result":[512,"MEM"],"first_cause":null,"event_count":1},"C08.E04":{"A":[2382,[141443,142155],"f1c1364ed0bd","fad781577898"],"B":[2348,[96259,97091],"38c250d6d053","37f87b046ec6"],"given_result":255,"first_cause":null,"event_count":1},"C08.E05":{"A":[2383,[142165,143486],"2b4b012780b4","060b4d899816"],"B":[2369,[116705,118258],"6cc7f677d138","785cbeed7703"],"given_result":"MEM","first_cause":null,"event_count":1},"C08.E06":{"A":[2384,[143496,144674],"80da3ae19c5d","9205634d9987"],"B":[2390,[144422,145812],"c855f9c3a678","9ab0164a7c7f"],"given_result":null,"first_cause":{"kind":"guard_mismatch","root":"A.cells.C08.E06.layout_matches","via":[],"actual":"MEM","allowed":["IRQ"]},"event_count":0},"C08.E07":{"A":[2385,[144684,146007],"943debb7d00f","56ea75d71e6a"],"B":[2411,[171845,173400],"8aa1a41eaf11","2e41159ca10a"],"given_result":null,"first_cause":{"kind":"guard_mismatch","root":"A.cells.C08.E07.layout_matches","via":[],"actual":"MEM","allowed":["DMA"]},"event_count":0},"C08.E08":{"A":[2386,[146017,147387],"6a7a2bc58801","c92478449127"],"B":[2432,[200551,202151],"90a0f3a3ad7d","5f66075020b8"],"given_result":[3,"32",true,true,true,true,true,true],"first_cause":null,"event_count":1},"C08.E09":{"A":[2387,[147397,148492],"14611130406e","b47ee2eb2c33"],"B":[2453,[227206,228497],"4731990ebd32","9c122dcd7403"],"given_result":null,"first_cause":{"kind":"guard_mismatch","root":"A.cells.C08.E09.layout_matches","via":[],"actual":"MEM","allowed":["IO"]},"event_count":0},"C08.E10":{"A":[2388,[148502,150396],"f696b3ec3bcf","25d84214d4ad"],"B":[2474,[257645,259857],"025061805c50","24fc30145608"],"given_result":0,"first_cause":null,"event_count":1},"C08.E11":{"A":[2389,[150406,151261],"c6db267eafbf","b7e4177290ce"],"B":[2495,[288778,289773],"c2b4976675a4","cd7bc7e9fbe0"],"given_result":[false,true,true,false,false,true],"first_cause":null,"event_count":1},"C08.E12":{"A":[2390,[151271,153115],"5942d0ad7cab","a54d0b67dc12"],"B":[2516,[315726,317890],"ec949a533546","b85e34fbe009"],"given_result":["SYSTEM_RAM",true,true],"first_cause":null,"event_count":1},"C12.E01":{"A":[2431,[195503,196118],"37c99c0197cb","c56b5a62673c"],"B":[2289,[46004,46737],"117d98c7e474","3b8c7179853c"],"given_result":"V1","first_cause":null,"event_count":1},"C12.E02":{"A":[2432,[196128,197059],"b0c8c825292d","e77ad034842d"],"B":[2310,[63769,64860],"1d590eb95c5b","24837f4fb087"],"given_result":933,"first_cause":null,"event_count":1},"C12.E03":{"A":[2433,[197069,197927],"01a1bdaaaa88","86fedde4392f"],"B":[2331,[83012,84018],"1775273c7aab","7c7b91186c56"],"given_result":[768,"REG"],"first_cause":null,"event_count":1},"C12.E04":{"A":[2434,[197937,198642],"922c5e8aa3a3","9766fbcf9a71"],"B":[2352,[99621,100446],"f7b726348964","38afb1462520"],"given_result":165,"first_cause":null,"event_count":1},"C12.E05":{"A":[2435,[198652,200020],"cedb2801f638","66d82d9bb592"],"B":[2373,[122974,124574],"dc4d2e10deac","b568ea434a75"],"given_result":"NO_PNP_LAYOUT","first_cause":null,"event_count":1},"C12.E06":{"A":[2436,[200030,201228],"e73f79d5a510","0e6732813da2"],"B":[2394,[150040,151450],"aa42f14f9153","b56d9701b16e"],"given_result":null,"first_cause":{"kind":"guard_mismatch","root":"A.cells.C12.E06.layout_matches","via":[],"actual":"NO_PNP_LAYOUT","allowed":["IRQ"]},"event_count":0},"C12.E07":{"A":[2437,[201238,202581],"78ed7303544f","d6340526d904"],"B":[2415,[178123,179698],"a4ba52547b4b","eb4df8ee3dc9"],"given_result":null,"first_cause":{"kind":"guard_mismatch","root":"A.cells.C12.E07.layout_matches","via":[],"actual":"NO_PNP_LAYOUT","allowed":["DMA"]},"event_count":0},"C12.E08":{"A":[2438,[202591,203896],"9f717992e9c1","2d0305a8793c"],"B":[2436,[206947,208480],"319761090f47","e01f862b4799"],"given_result":null,"first_cause":{"kind":"guard_mismatch","root":"A.cells.C12.E08.layout_matches","via":[],"actual":"NO_PNP_LAYOUT","allowed":["MEM"]},"event_count":0},"C12.E09":{"A":[2439,[203906,205021],"6a1c803a37f2","3cb6afd17cdb"],"B":[2457,[232427,233738],"a2454163f129","784c4f1748a2"],"given_result":null,"first_cause":{"kind":"guard_mismatch","root":"A.cells.C12.E09.layout_matches","via":[],"actual":"NO_PNP_LAYOUT","allowed":["IO"]},"event_count":0},"C12.E10":{"A":[2440,[205031,206793],"f6a68e95fd02","6ea56fffd6b1"],"B":[2478,[266521,268609],"e339b4f0d279","f9227187f114"],"given_result":null,"first_cause":{"kind":"guard_mismatch","root":"A.cells.C12.E10.layout_matches","via":[],"actual":"NO_PNP_LAYOUT","allowed":["IRQ","DMA","MEM","IO"]},"event_count":0},"C12.E11":{"A":[2441,[206803,207657],"0e62ae1bd967","5c2f76023faa"],"B":[2499,[292814,293808],"4558d23f0d7e","d0f64a56f463"],"given_result":[false,false,false,false,false,false],"first_cause":null,"event_count":1},"C12.E12":{"A":[2442,[207667,209567],"cd525977cc41","47a4120ee757"],"B":[2520,[324590,326818],"ec2067de86e6","07e8057a7815"],"given_result":"NOT_MEM","first_cause":null,"event_count":1},"C17.E01":{"A":[2496,[265784,266399],"dbb05de71380","7b2ec2caefc6"],"B":[2294,[49744,50477],"47b9b6b2e865","645b69a775a7"],"given_result":"V0","first_cause":null,"event_count":1},"C17.E02":{"A":[2497,[266409,267292],"8b15f51e58c6","d335af072031"],"B":[2315,[69308,70343],"7329043b0df1","a60bae676b98"],"given_result":null,"first_cause":{"kind":"missing_input","root":"A.inputs.C17.views.V0.F","via":[]},"event_count":0},"C17.E03":{"A":[2498,[267302,268098],"afe99c8b515f","79b41ee321d8"],"B":[2336,[88131,89065],"489b4e32ecf8","6a91242b4351"],"given_result":null,"first_cause":{"kind":"missing_input","root":"A.inputs.C17.views.V0.F","via":["A.cells.C17.E02"]},"event_count":0},"C17.E04":{"A":[2499,[268108,268779],"c978f68396dd","198e33df51a8"],"B":[2357,[103824,104609],"e41fd0b03667","2728d3595d26"],"given_result":null,"first_cause":{"kind":"missing_input","root":"A.inputs.C17.views.V0.F","via":["A.cells.C17.E02"]},"event_count":0},"C17.E05":{"A":[2500,[268789,270140],"dcf804d61507","c452f330851b"],"B":[2378,[130970,132545],"9dc859dcbca3","e2193b2d9f0a"],"given_result":null,"first_cause":{"kind":"missing_input","root":"A.inputs.C17.views.V0.F","via":["A.cells.C17.E03","A.cells.C17.E02"]},"event_count":0},"C17.E06":{"A":[2501,[270150,271375],"5f1ef37a45ae","86b3e9959faa"],"B":[2399,[157148,158583],"403ede61be23","27119753486a"],"given_result":null,"first_cause":{"kind":"missing_input","root":"A.inputs.C17.views.V0.F","via":["A.cells.C17.E05","A.cells.C17.E03","A.cells.C17.E02"]},"event_count":0},"C17.E07":{"A":[2502,[271385,272755],"7ab336c9faa9","c3af06c1a589"],"B":[2420,[186056,187656],"72bcc0021486","2682b53748c5"],"given_result":null,"first_cause":{"kind":"missing_input","root":"A.inputs.C17.views.V0.F","via":["A.cells.C17.E05","A.cells.C17.E03","A.cells.C17.E02"]},"event_count":0},"C17.E08":{"A":[2503,[272765,274097],"106c0eefdb14","fe68a8d16bbe"],"B":[2441,[214670,216228],"021dead0733b","89289d9257cb"],"given_result":null,"first_cause":{"kind":"missing_input","root":"A.inputs.C17.views.V0.F","via":["A.cells.C17.E05","A.cells.C17.E03","A.cells.C17.E02"]},"event_count":0},"C17.E09":{"A":[2504,[274107,275250],"beee2e168238","9f036b8add70"],"B":[2462,[239041,240378],"325e1f54695d","60b4b5289b80"],"given_result":null,"first_cause":{"kind":"missing_input","root":"A.inputs.C17.views.V0.F","via":["A.cells.C17.E05","A.cells.C17.E03","A.cells.C17.E02"]},"event_count":0},"C17.E10":{"A":[2505,[275260,277032],"734b4b9d679d","a0f68c222638"],"B":[2483,[276996,279086],"0de9229ddefd","b0ec9bc3a9a8"],"given_result":null,"first_cause":{"kind":"missing_input","root":"A.inputs.C17.views.V0.F","via":["A.cells.C17.E05","A.cells.C17.E03","A.cells.C17.E02"]},"event_count":0},"C17.E11":{"A":[2506,[277042,277809],"34845f9f4729","0a151ce7bd41"],"B":[2504,[297862,298763],"15522b01f97e","7efc88d9d5bf"],"given_result":null,"first_cause":{"kind":"missing_input","root":"A.inputs.C17.views.V0.F","via":["A.cells.C17.E02"]},"event_count":0},"C17.E12":{"A":[2507,[277819,279715],"c77d8df7aee5","f36b4b6656ed"],"B":[2525,[335788,338004],"03da63b5990f","5135ac6e0f95"],"given_result":null,"first_cause":{"kind":"missing_input","root":"A.inputs.C17.views.V0.F","via":["A.cells.C17.E03","A.cells.C17.E02"]},"event_count":0}}}
  "T": {"stage":"T","raw_capture_short12":"740622eb9ec5","totals":[96,52,44,52],"case_order":["C06","C08","C12","C17"],"coordinate_columns":["原行","载荷半开段","载荷含尾短12","结构化值短12"],"graph_pairs":{"A":{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pnp-resource-flags-255/facts-and-boundaries.yaml","blob":"2d9171234347","five":[293963,2520,0,0,"3edb5abb7209"],"consumed_cell_line_range":[2353,2507]},"B":{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pnp-resource-flags-255/kernel-pnp-resource-flags-paths.dot","blob":"707b33e73e38","five":[340257,2528,0,0,"0536b2fe7f71"],"consumed_cell_line_range":[2283,2525]}},"cells":{"C06.E01":{"A":[2353,[110546,111161],"1381122204fd","2dd2e2c12014"],"B":[2283,[41516,42249],"ccc2318a7482","06d10e997ea9"],"given_result":"V1","first_cause":null,"event_count":1},"C06.E02":{"A":[2354,[111171,112120],"421cd07e15f9","f05ecc0bdf8b"],"B":[2304,[57076,58185],"fc52a5af3f34","b4188567d5de"],"given_result":536873059,"first_cause":null,"event_count":1},"C06.E03":{"A":[2355,[112130,112996],"bd0fe9e3a035","b2b78f3ea4ba"],"B":[2325,[76867,77881],"087b13a1d573","505209170562"],"given_result":[2048,"DMA"],"first_cause":null,"event_count":1},"C06.E04":{"A":[2356,[113006,113715],"62bd3507d6d1","7d341a01e881"],"B":[2346,[94574,95403],"17a850413e52","0c52341ed7fa"],"given_result":99,"first_cause":null,"event_count":1},"C06.E05":{"A":[2357,[113725,115047],"995e5a231b8a","c051d42e30cf"],"B":[2367,[113568,115122],"e71c0235abf4","b60ae45653a1"],"given_result":"DMA","first_cause":null,"event_count":1},"C06.E06":{"A":[2358,[115057,116235],"10af1cd10bd1","b84e884c7709"],"B":[2388,[141612,143002],"22348e34d5da","d94dd13eb280"],"given_result":null,"first_cause":{"kind":"guard_mismatch","root":"A.cells.C06.E06.layout_matches","via":[],"actual":"DMA","allowed":["IRQ"]},"event_count":0},"C06.E07":{"A":[2359,[116245,117685],"0888f283aefb","78052f801c55"],"B":[2409,[168582,170260],"3cde1d9fd229","c98df85a4590"],"given_result":[3,"UNNAMED_3",1,"A",false,false,false],"first_cause":null,"event_count":1},"C06.E08":{"A":[2360,[117695,118980],"5dd571c1cb73","3e8e1d28f3f9"],"B":[2430,[197400,198913],"738993dc315b","b1c746aa5dfa"],"given_result":null,"first_cause":{"kind":"guard_mismatch","root":"A.cells.C06.E08.layout_matches","via":[],"actual":"DMA","allowed":["MEM"]},"event_count":0},"C06.E09":{"A":[2361,[118990,120085],"08a608b3df7c","10abde1b910b"],"B":[2451,[224594,225885],"8d2dcc477747","19cf5d94f112"],"given_result":null,"first_cause":{"kind":"guard_mismatch","root":"A.cells.C06.E09.layout_matches","via":[],"actual":"DMA","allowed":["IO"]},"event_count":0},"C06.E10":{"A":[2362,[120095,122034],"56d1b1adb9e9","d48360c5ad2a"],"B":[2472,[253148,255405],"86d0ce1a243a","9ef3e2590cd7"],"given_result":32,"first_cause":null,"event_count":1},"C06.E11":{"A":[2363,[122044,122902],"0ef10461b68c","3b4036d3f82f"],"B":[2493,[286751,287749],"6c4906cf03ee","742eaec82a58"],"given_result":[false,false,false,false,true,false],"first_cause":null,"event_count":1},"C06.E12":{"A":[2364,[122912,124813],"5ca88c05dd1e","031395631002"],"B":[2514,[311299,313528],"174435850417","ccb0f922548b"],"given_result":"NOT_MEM","first_cause":null,"event_count":1},"C08.E01":{"A":[2379,[138981,139596],"e14d49d12e26","f64da0b79f60"],"B":[2285,[43012,43745],"c9f9ccab3e60","e23bb3a26ab5"],"given_result":"V1","first_cause":null,"event_count":1},"C08.E02":{"A":[2380,[139606,140558],"0f26d6debf53","f0430f8d31f7"],"B":[2306,[59321,60433],"6e6dd9e1b50a","dbdc1c12cfc5"],"given_result":2264974079,"first_cause":null,"event_count":1},"C08.E03":{"A":[2381,[140568,141433],"15af19d007f5","ade60ff225f5"],"B":[2327,[78922,79935],"56f0544807ee","4ab0f1ded586"],"given_result":[512,"MEM"],"first_cause":null,"event_count":1},"C08.E04":{"A":[2382,[141443,142155],"f1c1364ed0bd","fad781577898"],"B":[2348,[96259,97091],"38c250d6d053","37f87b046ec6"],"given_result":255,"first_cause":null,"event_count":1},"C08.E05":{"A":[2383,[142165,143486],"2b4b012780b4","060b4d899816"],"B":[2369,[116705,118258],"6cc7f677d138","785cbeed7703"],"given_result":"MEM","first_cause":null,"event_count":1},"C08.E06":{"A":[2384,[143496,144674],"80da3ae19c5d","9205634d9987"],"B":[2390,[144422,145812],"c855f9c3a678","9ab0164a7c7f"],"given_result":null,"first_cause":{"kind":"guard_mismatch","root":"A.cells.C08.E06.layout_matches","via":[],"actual":"MEM","allowed":["IRQ"]},"event_count":0},"C08.E07":{"A":[2385,[144684,146007],"943debb7d00f","56ea75d71e6a"],"B":[2411,[171845,173400],"8aa1a41eaf11","2e41159ca10a"],"given_result":null,"first_cause":{"kind":"guard_mismatch","root":"A.cells.C08.E07.layout_matches","via":[],"actual":"MEM","allowed":["DMA"]},"event_count":0},"C08.E08":{"A":[2386,[146017,147387],"6a7a2bc58801","c92478449127"],"B":[2432,[200551,202151],"90a0f3a3ad7d","5f66075020b8"],"given_result":[3,"32",true,true,true,true,true,true],"first_cause":null,"event_count":1},"C08.E09":{"A":[2387,[147397,148492],"14611130406e","b47ee2eb2c33"],"B":[2453,[227206,228497],"4731990ebd32","9c122dcd7403"],"given_result":null,"first_cause":{"kind":"guard_mismatch","root":"A.cells.C08.E09.layout_matches","via":[],"actual":"MEM","allowed":["IO"]},"event_count":0},"C08.E10":{"A":[2388,[148502,150396],"f696b3ec3bcf","25d84214d4ad"],"B":[2474,[257645,259857],"025061805c50","24fc30145608"],"given_result":0,"first_cause":null,"event_count":1},"C08.E11":{"A":[2389,[150406,151261],"c6db267eafbf","b7e4177290ce"],"B":[2495,[288778,289773],"c2b4976675a4","cd7bc7e9fbe0"],"given_result":[false,true,true,false,false,true],"first_cause":null,"event_count":1},"C08.E12":{"A":[2390,[151271,153115],"5942d0ad7cab","a54d0b67dc12"],"B":[2516,[315726,317890],"ec949a533546","b85e34fbe009"],"given_result":["SYSTEM_RAM",true,true],"first_cause":null,"event_count":1},"C12.E01":{"A":[2431,[195503,196118],"37c99c0197cb","c56b5a62673c"],"B":[2289,[46004,46737],"117d98c7e474","3b8c7179853c"],"given_result":"V1","first_cause":null,"event_count":1},"C12.E02":{"A":[2432,[196128,197059],"b0c8c825292d","e77ad034842d"],"B":[2310,[63769,64860],"1d590eb95c5b","24837f4fb087"],"given_result":933,"first_cause":null,"event_count":1},"C12.E03":{"A":[2433,[197069,197927],"01a1bdaaaa88","86fedde4392f"],"B":[2331,[83012,84018],"1775273c7aab","7c7b91186c56"],"given_result":[768,"REG"],"first_cause":null,"event_count":1},"C12.E04":{"A":[2434,[197937,198642],"922c5e8aa3a3","9766fbcf9a71"],"B":[2352,[99621,100446],"f7b726348964","38afb1462520"],"given_result":165,"first_cause":null,"event_count":1},"C12.E05":{"A":[2435,[198652,200020],"cedb2801f638","66d82d9bb592"],"B":[2373,[122974,124574],"dc4d2e10deac","b568ea434a75"],"given_result":"NO_PNP_LAYOUT","first_cause":null,"event_count":1},"C12.E06":{"A":[2436,[200030,201228],"e73f79d5a510","0e6732813da2"],"B":[2394,[150040,151450],"aa42f14f9153","b56d9701b16e"],"given_result":null,"first_cause":{"kind":"guard_mismatch","root":"A.cells.C12.E06.layout_matches","via":[],"actual":"NO_PNP_LAYOUT","allowed":["IRQ"]},"event_count":0},"C12.E07":{"A":[2437,[201238,202581],"78ed7303544f","d6340526d904"],"B":[2415,[178123,179698],"a4ba52547b4b","eb4df8ee3dc9"],"given_result":null,"first_cause":{"kind":"guard_mismatch","root":"A.cells.C12.E07.layout_matches","via":[],"actual":"NO_PNP_LAYOUT","allowed":["DMA"]},"event_count":0},"C12.E08":{"A":[2438,[202591,203896],"9f717992e9c1","2d0305a8793c"],"B":[2436,[206947,208480],"319761090f47","e01f862b4799"],"given_result":null,"first_cause":{"kind":"guard_mismatch","root":"A.cells.C12.E08.layout_matches","via":[],"actual":"NO_PNP_LAYOUT","allowed":["MEM"]},"event_count":0},"C12.E09":{"A":[2439,[203906,205021],"6a1c803a37f2","3cb6afd17cdb"],"B":[2457,[232427,233738],"a2454163f129","784c4f1748a2"],"given_result":null,"first_cause":{"kind":"guard_mismatch","root":"A.cells.C12.E09.layout_matches","via":[],"actual":"NO_PNP_LAYOUT","allowed":["IO"]},"event_count":0},"C12.E10":{"A":[2440,[205031,206793],"f6a68e95fd02","6ea56fffd6b1"],"B":[2478,[266521,268609],"e339b4f0d279","f9227187f114"],"given_result":null,"first_cause":{"kind":"guard_mismatch","root":"A.cells.C12.E10.layout_matches","via":[],"actual":"NO_PNP_LAYOUT","allowed":["IRQ","DMA","MEM","IO"]},"event_count":0},"C12.E11":{"A":[2441,[206803,207657],"0e62ae1bd967","5c2f76023faa"],"B":[2499,[292814,293808],"4558d23f0d7e","d0f64a56f463"],"given_result":[false,false,false,false,false,false],"first_cause":null,"event_count":1},"C12.E12":{"A":[2442,[207667,209567],"cd525977cc41","47a4120ee757"],"B":[2520,[324590,326818],"ec2067de86e6","07e8057a7815"],"given_result":"NOT_MEM","first_cause":null,"event_count":1},"C17.E01":{"A":[2496,[265784,266399],"dbb05de71380","7b2ec2caefc6"],"B":[2294,[49744,50477],"47b9b6b2e865","645b69a775a7"],"given_result":"V0","first_cause":null,"event_count":1},"C17.E02":{"A":[2497,[266409,267292],"8b15f51e58c6","d335af072031"],"B":[2315,[69308,70343],"7329043b0df1","a60bae676b98"],"given_result":null,"first_cause":{"kind":"missing_input","root":"A.inputs.C17.views.V0.F","via":[]},"event_count":0},"C17.E03":{"A":[2498,[267302,268098],"afe99c8b515f","79b41ee321d8"],"B":[2336,[88131,89065],"489b4e32ecf8","6a91242b4351"],"given_result":null,"first_cause":{"kind":"missing_input","root":"A.inputs.C17.views.V0.F","via":["A.cells.C17.E02"]},"event_count":0},"C17.E04":{"A":[2499,[268108,268779],"c978f68396dd","198e33df51a8"],"B":[2357,[103824,104609],"e41fd0b03667","2728d3595d26"],"given_result":null,"first_cause":{"kind":"missing_input","root":"A.inputs.C17.views.V0.F","via":["A.cells.C17.E02"]},"event_count":0},"C17.E05":{"A":[2500,[268789,270140],"dcf804d61507","c452f330851b"],"B":[2378,[130970,132545],"9dc859dcbca3","e2193b2d9f0a"],"given_result":null,"first_cause":{"kind":"missing_input","root":"A.inputs.C17.views.V0.F","via":["A.cells.C17.E03","A.cells.C17.E02"]},"event_count":0},"C17.E06":{"A":[2501,[270150,271375],"5f1ef37a45ae","86b3e9959faa"],"B":[2399,[157148,158583],"403ede61be23","27119753486a"],"given_result":null,"first_cause":{"kind":"missing_input","root":"A.inputs.C17.views.V0.F","via":["A.cells.C17.E05","A.cells.C17.E03","A.cells.C17.E02"]},"event_count":0},"C17.E07":{"A":[2502,[271385,272755],"7ab336c9faa9","c3af06c1a589"],"B":[2420,[186056,187656],"72bcc0021486","2682b53748c5"],"given_result":null,"first_cause":{"kind":"missing_input","root":"A.inputs.C17.views.V0.F","via":["A.cells.C17.E05","A.cells.C17.E03","A.cells.C17.E02"]},"event_count":0},"C17.E08":{"A":[2503,[272765,274097],"106c0eefdb14","fe68a8d16bbe"],"B":[2441,[214670,216228],"021dead0733b","89289d9257cb"],"given_result":null,"first_cause":{"kind":"missing_input","root":"A.inputs.C17.views.V0.F","via":["A.cells.C17.E05","A.cells.C17.E03","A.cells.C17.E02"]},"event_count":0},"C17.E09":{"A":[2504,[274107,275250],"beee2e168238","9f036b8add70"],"B":[2462,[239041,240378],"325e1f54695d","60b4b5289b80"],"given_result":null,"first_cause":{"kind":"missing_input","root":"A.inputs.C17.views.V0.F","via":["A.cells.C17.E05","A.cells.C17.E03","A.cells.C17.E02"]},"event_count":0},"C17.E10":{"A":[2505,[275260,277032],"734b4b9d679d","a0f68c222638"],"B":[2483,[276996,279086],"0de9229ddefd","b0ec9bc3a9a8"],"given_result":null,"first_cause":{"kind":"missing_input","root":"A.inputs.C17.views.V0.F","via":["A.cells.C17.E05","A.cells.C17.E03","A.cells.C17.E02"]},"event_count":0},"C17.E11":{"A":[2506,[277042,277809],"34845f9f4729","0a151ce7bd41"],"B":[2504,[297862,298763],"15522b01f97e","7efc88d9d5bf"],"given_result":null,"first_cause":{"kind":"missing_input","root":"A.inputs.C17.views.V0.F","via":["A.cells.C17.E02"]},"event_count":0},"C17.E12":{"A":[2507,[277819,279715],"c77d8df7aee5","f36b4b6656ed"],"B":[2525,[335788,338004],"03da63b5990f","5135ac6e0f95"],"given_result":null,"first_cause":{"kind":"missing_input","root":"A.inputs.C17.views.V0.F","via":["A.cells.C17.E03","A.cells.C17.E02"]},"event_count":0}}}
  "E": {"stage":"E","raw_capture_short12":"6956ecab6bca","totals":[96,52,44,52],"case_order":["C06","C08","C12","C17"],"coordinate_columns":["原行","载荷半开段","载荷含尾短12","结构化值短12"],"graph_pairs":{"A":{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pnp-resource-flags-255/facts-and-boundaries.yaml","blob":"2d9171234347","five":[293963,2520,0,0,"3edb5abb7209"],"consumed_cell_line_range":[2353,2507]},"B":{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pnp-resource-flags-255/kernel-pnp-resource-flags-paths.dot","blob":"707b33e73e38","five":[340257,2528,0,0,"0536b2fe7f71"],"consumed_cell_line_range":[2283,2525]}},"cells":{"C06.E01":{"A":[2353,[110546,111161],"1381122204fd","2dd2e2c12014"],"B":[2283,[41516,42249],"ccc2318a7482","06d10e997ea9"],"given_result":"V1","first_cause":null,"event_count":1},"C06.E02":{"A":[2354,[111171,112120],"421cd07e15f9","f05ecc0bdf8b"],"B":[2304,[57076,58185],"fc52a5af3f34","b4188567d5de"],"given_result":536873059,"first_cause":null,"event_count":1},"C06.E03":{"A":[2355,[112130,112996],"bd0fe9e3a035","b2b78f3ea4ba"],"B":[2325,[76867,77881],"087b13a1d573","505209170562"],"given_result":[2048,"DMA"],"first_cause":null,"event_count":1},"C06.E04":{"A":[2356,[113006,113715],"62bd3507d6d1","7d341a01e881"],"B":[2346,[94574,95403],"17a850413e52","0c52341ed7fa"],"given_result":99,"first_cause":null,"event_count":1},"C06.E05":{"A":[2357,[113725,115047],"995e5a231b8a","c051d42e30cf"],"B":[2367,[113568,115122],"e71c0235abf4","b60ae45653a1"],"given_result":"DMA","first_cause":null,"event_count":1},"C06.E06":{"A":[2358,[115057,116235],"10af1cd10bd1","b84e884c7709"],"B":[2388,[141612,143002],"22348e34d5da","d94dd13eb280"],"given_result":null,"first_cause":{"kind":"guard_mismatch","root":"A.cells.C06.E06.layout_matches","via":[],"actual":"DMA","allowed":["IRQ"]},"event_count":0},"C06.E07":{"A":[2359,[116245,117685],"0888f283aefb","78052f801c55"],"B":[2409,[168582,170260],"3cde1d9fd229","c98df85a4590"],"given_result":[3,"UNNAMED_3",1,"A",false,false,false],"first_cause":null,"event_count":1},"C06.E08":{"A":[2360,[117695,118980],"5dd571c1cb73","3e8e1d28f3f9"],"B":[2430,[197400,198913],"738993dc315b","b1c746aa5dfa"],"given_result":null,"first_cause":{"kind":"guard_mismatch","root":"A.cells.C06.E08.layout_matches","via":[],"actual":"DMA","allowed":["MEM"]},"event_count":0},"C06.E09":{"A":[2361,[118990,120085],"08a608b3df7c","10abde1b910b"],"B":[2451,[224594,225885],"8d2dcc477747","19cf5d94f112"],"given_result":null,"first_cause":{"kind":"guard_mismatch","root":"A.cells.C06.E09.layout_matches","via":[],"actual":"DMA","allowed":["IO"]},"event_count":0},"C06.E10":{"A":[2362,[120095,122034],"56d1b1adb9e9","d48360c5ad2a"],"B":[2472,[253148,255405],"86d0ce1a243a","9ef3e2590cd7"],"given_result":32,"first_cause":null,"event_count":1},"C06.E11":{"A":[2363,[122044,122902],"0ef10461b68c","3b4036d3f82f"],"B":[2493,[286751,287749],"6c4906cf03ee","742eaec82a58"],"given_result":[false,false,false,false,true,false],"first_cause":null,"event_count":1},"C06.E12":{"A":[2364,[122912,124813],"5ca88c05dd1e","031395631002"],"B":[2514,[311299,313528],"174435850417","ccb0f922548b"],"given_result":"NOT_MEM","first_cause":null,"event_count":1},"C08.E01":{"A":[2379,[138981,139596],"e14d49d12e26","f64da0b79f60"],"B":[2285,[43012,43745],"c9f9ccab3e60","e23bb3a26ab5"],"given_result":"V1","first_cause":null,"event_count":1},"C08.E02":{"A":[2380,[139606,140558],"0f26d6debf53","f0430f8d31f7"],"B":[2306,[59321,60433],"6e6dd9e1b50a","dbdc1c12cfc5"],"given_result":2264974079,"first_cause":null,"event_count":1},"C08.E03":{"A":[2381,[140568,141433],"15af19d007f5","ade60ff225f5"],"B":[2327,[78922,79935],"56f0544807ee","4ab0f1ded586"],"given_result":[512,"MEM"],"first_cause":null,"event_count":1},"C08.E04":{"A":[2382,[141443,142155],"f1c1364ed0bd","fad781577898"],"B":[2348,[96259,97091],"38c250d6d053","37f87b046ec6"],"given_result":255,"first_cause":null,"event_count":1},"C08.E05":{"A":[2383,[142165,143486],"2b4b012780b4","060b4d899816"],"B":[2369,[116705,118258],"6cc7f677d138","785cbeed7703"],"given_result":"MEM","first_cause":null,"event_count":1},"C08.E06":{"A":[2384,[143496,144674],"80da3ae19c5d","9205634d9987"],"B":[2390,[144422,145812],"c855f9c3a678","9ab0164a7c7f"],"given_result":null,"first_cause":{"kind":"guard_mismatch","root":"A.cells.C08.E06.layout_matches","via":[],"actual":"MEM","allowed":["IRQ"]},"event_count":0},"C08.E07":{"A":[2385,[144684,146007],"943debb7d00f","56ea75d71e6a"],"B":[2411,[171845,173400],"8aa1a41eaf11","2e41159ca10a"],"given_result":null,"first_cause":{"kind":"guard_mismatch","root":"A.cells.C08.E07.layout_matches","via":[],"actual":"MEM","allowed":["DMA"]},"event_count":0},"C08.E08":{"A":[2386,[146017,147387],"6a7a2bc58801","c92478449127"],"B":[2432,[200551,202151],"90a0f3a3ad7d","5f66075020b8"],"given_result":[3,"32",true,true,true,true,true,true],"first_cause":null,"event_count":1},"C08.E09":{"A":[2387,[147397,148492],"14611130406e","b47ee2eb2c33"],"B":[2453,[227206,228497],"4731990ebd32","9c122dcd7403"],"given_result":null,"first_cause":{"kind":"guard_mismatch","root":"A.cells.C08.E09.layout_matches","via":[],"actual":"MEM","allowed":["IO"]},"event_count":0},"C08.E10":{"A":[2388,[148502,150396],"f696b3ec3bcf","25d84214d4ad"],"B":[2474,[257645,259857],"025061805c50","24fc30145608"],"given_result":0,"first_cause":null,"event_count":1},"C08.E11":{"A":[2389,[150406,151261],"c6db267eafbf","b7e4177290ce"],"B":[2495,[288778,289773],"c2b4976675a4","cd7bc7e9fbe0"],"given_result":[false,true,true,false,false,true],"first_cause":null,"event_count":1},"C08.E12":{"A":[2390,[151271,153115],"5942d0ad7cab","a54d0b67dc12"],"B":[2516,[315726,317890],"ec949a533546","b85e34fbe009"],"given_result":["SYSTEM_RAM",true,true],"first_cause":null,"event_count":1},"C12.E01":{"A":[2431,[195503,196118],"37c99c0197cb","c56b5a62673c"],"B":[2289,[46004,46737],"117d98c7e474","3b8c7179853c"],"given_result":"V1","first_cause":null,"event_count":1},"C12.E02":{"A":[2432,[196128,197059],"b0c8c825292d","e77ad034842d"],"B":[2310,[63769,64860],"1d590eb95c5b","24837f4fb087"],"given_result":933,"first_cause":null,"event_count":1},"C12.E03":{"A":[2433,[197069,197927],"01a1bdaaaa88","86fedde4392f"],"B":[2331,[83012,84018],"1775273c7aab","7c7b91186c56"],"given_result":[768,"REG"],"first_cause":null,"event_count":1},"C12.E04":{"A":[2434,[197937,198642],"922c5e8aa3a3","9766fbcf9a71"],"B":[2352,[99621,100446],"f7b726348964","38afb1462520"],"given_result":165,"first_cause":null,"event_count":1},"C12.E05":{"A":[2435,[198652,200020],"cedb2801f638","66d82d9bb592"],"B":[2373,[122974,124574],"dc4d2e10deac","b568ea434a75"],"given_result":"NO_PNP_LAYOUT","first_cause":null,"event_count":1},"C12.E06":{"A":[2436,[200030,201228],"e73f79d5a510","0e6732813da2"],"B":[2394,[150040,151450],"aa42f14f9153","b56d9701b16e"],"given_result":null,"first_cause":{"kind":"guard_mismatch","root":"A.cells.C12.E06.layout_matches","via":[],"actual":"NO_PNP_LAYOUT","allowed":["IRQ"]},"event_count":0},"C12.E07":{"A":[2437,[201238,202581],"78ed7303544f","d6340526d904"],"B":[2415,[178123,179698],"a4ba52547b4b","eb4df8ee3dc9"],"given_result":null,"first_cause":{"kind":"guard_mismatch","root":"A.cells.C12.E07.layout_matches","via":[],"actual":"NO_PNP_LAYOUT","allowed":["DMA"]},"event_count":0},"C12.E08":{"A":[2438,[202591,203896],"9f717992e9c1","2d0305a8793c"],"B":[2436,[206947,208480],"319761090f47","e01f862b4799"],"given_result":null,"first_cause":{"kind":"guard_mismatch","root":"A.cells.C12.E08.layout_matches","via":[],"actual":"NO_PNP_LAYOUT","allowed":["MEM"]},"event_count":0},"C12.E09":{"A":[2439,[203906,205021],"6a1c803a37f2","3cb6afd17cdb"],"B":[2457,[232427,233738],"a2454163f129","784c4f1748a2"],"given_result":null,"first_cause":{"kind":"guard_mismatch","root":"A.cells.C12.E09.layout_matches","via":[],"actual":"NO_PNP_LAYOUT","allowed":["IO"]},"event_count":0},"C12.E10":{"A":[2440,[205031,206793],"f6a68e95fd02","6ea56fffd6b1"],"B":[2478,[266521,268609],"e339b4f0d279","f9227187f114"],"given_result":null,"first_cause":{"kind":"guard_mismatch","root":"A.cells.C12.E10.layout_matches","via":[],"actual":"NO_PNP_LAYOUT","allowed":["IRQ","DMA","MEM","IO"]},"event_count":0},"C12.E11":{"A":[2441,[206803,207657],"0e62ae1bd967","5c2f76023faa"],"B":[2499,[292814,293808],"4558d23f0d7e","d0f64a56f463"],"given_result":[false,false,false,false,false,false],"first_cause":null,"event_count":1},"C12.E12":{"A":[2442,[207667,209567],"cd525977cc41","47a4120ee757"],"B":[2520,[324590,326818],"ec2067de86e6","07e8057a7815"],"given_result":"NOT_MEM","first_cause":null,"event_count":1},"C17.E01":{"A":[2496,[265784,266399],"dbb05de71380","7b2ec2caefc6"],"B":[2294,[49744,50477],"47b9b6b2e865","645b69a775a7"],"given_result":"V0","first_cause":null,"event_count":1},"C17.E02":{"A":[2497,[266409,267292],"8b15f51e58c6","d335af072031"],"B":[2315,[69308,70343],"7329043b0df1","a60bae676b98"],"given_result":null,"first_cause":{"kind":"missing_input","root":"A.inputs.C17.views.V0.F","via":[]},"event_count":0},"C17.E03":{"A":[2498,[267302,268098],"afe99c8b515f","79b41ee321d8"],"B":[2336,[88131,89065],"489b4e32ecf8","6a91242b4351"],"given_result":null,"first_cause":{"kind":"missing_input","root":"A.inputs.C17.views.V0.F","via":["A.cells.C17.E02"]},"event_count":0},"C17.E04":{"A":[2499,[268108,268779],"c978f68396dd","198e33df51a8"],"B":[2357,[103824,104609],"e41fd0b03667","2728d3595d26"],"given_result":null,"first_cause":{"kind":"missing_input","root":"A.inputs.C17.views.V0.F","via":["A.cells.C17.E02"]},"event_count":0},"C17.E05":{"A":[2500,[268789,270140],"dcf804d61507","c452f330851b"],"B":[2378,[130970,132545],"9dc859dcbca3","e2193b2d9f0a"],"given_result":null,"first_cause":{"kind":"missing_input","root":"A.inputs.C17.views.V0.F","via":["A.cells.C17.E03","A.cells.C17.E02"]},"event_count":0},"C17.E06":{"A":[2501,[270150,271375],"5f1ef37a45ae","86b3e9959faa"],"B":[2399,[157148,158583],"403ede61be23","27119753486a"],"given_result":null,"first_cause":{"kind":"missing_input","root":"A.inputs.C17.views.V0.F","via":["A.cells.C17.E05","A.cells.C17.E03","A.cells.C17.E02"]},"event_count":0},"C17.E07":{"A":[2502,[271385,272755],"7ab336c9faa9","c3af06c1a589"],"B":[2420,[186056,187656],"72bcc0021486","2682b53748c5"],"given_result":null,"first_cause":{"kind":"missing_input","root":"A.inputs.C17.views.V0.F","via":["A.cells.C17.E05","A.cells.C17.E03","A.cells.C17.E02"]},"event_count":0},"C17.E08":{"A":[2503,[272765,274097],"106c0eefdb14","fe68a8d16bbe"],"B":[2441,[214670,216228],"021dead0733b","89289d9257cb"],"given_result":null,"first_cause":{"kind":"missing_input","root":"A.inputs.C17.views.V0.F","via":["A.cells.C17.E05","A.cells.C17.E03","A.cells.C17.E02"]},"event_count":0},"C17.E09":{"A":[2504,[274107,275250],"beee2e168238","9f036b8add70"],"B":[2462,[239041,240378],"325e1f54695d","60b4b5289b80"],"given_result":null,"first_cause":{"kind":"missing_input","root":"A.inputs.C17.views.V0.F","via":["A.cells.C17.E05","A.cells.C17.E03","A.cells.C17.E02"]},"event_count":0},"C17.E10":{"A":[2505,[275260,277032],"734b4b9d679d","a0f68c222638"],"B":[2483,[276996,279086],"0de9229ddefd","b0ec9bc3a9a8"],"given_result":null,"first_cause":{"kind":"missing_input","root":"A.inputs.C17.views.V0.F","via":["A.cells.C17.E05","A.cells.C17.E03","A.cells.C17.E02"]},"event_count":0},"C17.E11":{"A":[2506,[277042,277809],"34845f9f4729","0a151ce7bd41"],"B":[2504,[297862,298763],"15522b01f97e","7efc88d9d5bf"],"given_result":null,"first_cause":{"kind":"missing_input","root":"A.inputs.C17.views.V0.F","via":["A.cells.C17.E02"]},"event_count":0},"C17.E12":{"A":[2507,[277819,279715],"c77d8df7aee5","f36b4b6656ed"],"B":[2525,[335788,338004],"03da63b5990f","5135ac6e0f95"],"given_result":null,"first_cause":{"kind":"missing_input","root":"A.inputs.C17.views.V0.F","via":["A.cells.C17.E03","A.cells.C17.E02"]},"event_count":0}}}
~~~
