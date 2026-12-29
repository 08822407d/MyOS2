---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-PNP-RESOURCE-FLAGS-255
batch: 255
phase: 2
record_type: pnp_flag_analysis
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
  used_at: 本文案表与端点算法
  lines:
  - 131
  - 179
  byte_range:
  - 10638
  - 17188
  five:
  - 6550
  - 49
  - 0
  - 0
  - aef565ac501b
- path: agent-workspace/lead/MYOS2-LEAD-002/325-kernel-pnp-resource-flags-contract.md
  ref: refs/heads/agent/MYOS2-LEAD-002
  version_short12: 3fbb4955681e
  blob: d9f0f3c469e2
  key: 325号合同
  used_at: 补证及真实采用范围
  lines:
  - 257
  - 278
  byte_range:
  - 24700
  - 30270
  five:
  - 5570
  - 22
  - 0
  - 0
  - c6699505ff59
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
- path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pnp-resource-flags-255/facts-and-boundaries.yaml
  version: 作者冻结字节
  blob: 2d9171234347
  sha256_short12: 3edb5abb7209
  key: 实格载荷
  used_at: 本文18案逐格坐标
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
  used_at: 本文18案逐格坐标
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
  used_at: T签前四案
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
  used_at: T签前四案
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
- path: mykernel/scripts/options_flags.cmake
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 6019436417ad
  key: 选项探针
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
  line_utf8: "\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\\n"
- path: mykernel/debug/panic.c
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 2e9d5b195559
  key: panic 内探针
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
  line_utf8: "\tthis_cpu = smp_processor_id();\n"
open_questions:
- 三项文档补证及两组集合待具名独审。
- 真实 PnP 描述符来源、同次 flags 和消费者的实际采用待证。
signed_by: MYOS2-LEAD-002-CODEX-EXEC-115
author_task_id: 01a2c02b-8c29-7b80-a5d7-970ebf83a075
turn_id: 01a2c02b-993c-7da3-a230-50408d044df1
signed_at: '2026-12-29T13:17:13.076489+08:00'
client_model: gpt-6.2-sol
client_reasoning_effort: max
subscription: existing_only
backend_attestation: UNATTESTED
P13:
  native: &id001
    ordinal: 448
    physical: 449
    utc: '2026-12-29T05:17:03.363Z'
    sha256_short12: 1c7e3e0b69e9
  order:
  - input_tokens
  - cached_input_tokens
  - cache_write_input_tokens
  - output_tokens
  - reasoning_output_tokens
  - total_tokens
  last:
  - 363571
  - 363275
  - 0
  - 3721
  - 449
  - 367292
  total:
  - 16110041
  - 15745652
  - 0
  - 58738
  - 13108
  - 16168779
  peak_native: *id001
  peak_last:
  - 363571
  - 363275
  - 0
  - 3721
  - 449
  - 367292
  peak_total:
  - 16110041
  - 15745652
  - 0
  - 58738
  - 13108
  - 16168779
  context_window: 475000
stage: T
read_return:
  ordinal: 440
  physical: 441
  utc: '2026-12-29T05:16:07.158Z'
  sha256_short12: 10a4a1acb7e6
read_record_sha256_short12: 740622eb9ec5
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
carrier_path:
  A: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pnp-resource-flags-255/facts-and-boundaries.yaml
  B: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pnp-resource-flags-255/kernel-pnp-resource-flags-paths.dot
graph_totals:
- 432
- 286
- 146
- 286
current_pre_sign_sample:
  stage: T
  raw_capture_short12: 740622eb9ec5
  totals:
  - 96
  - 52
  - 44
  - 52
  case_order:
  - C06
  - C08
  - C12
  - C17
  coordinate_columns:
  - 原行
  - 载荷半开段
  - 载荷含尾短12
  - 结构化值短12
  graph_pairs:
    A:
      path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pnp-resource-flags-255/facts-and-boundaries.yaml
      blob: 2d9171234347
      five:
      - 293963
      - 2520
      - 0
      - 0
      - 3edb5abb7209
      consumed_cell_line_range:
      - 2353
      - 2507
    B:
      path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pnp-resource-flags-255/kernel-pnp-resource-flags-paths.dot
      blob: 707b33e73e38
      five:
      - 340257
      - 2528
      - 0
      - 0
      - 0536b2fe7f71
      consumed_cell_line_range:
      - 2283
      - 2525
  cells:
    C06.E01:
      A:
      - 2353
      - - 110546
        - 111161
      - 1381122204fd
      - 2dd2e2c12014
      B:
      - 2283
      - - 41516
        - 42249
      - ccc2318a7482
      - 06d10e997ea9
      given_result: V1
      first_cause: null
      event_count: 1
    C06.E02:
      A:
      - 2354
      - - 111171
        - 112120
      - 421cd07e15f9
      - f05ecc0bdf8b
      B:
      - 2304
      - - 57076
        - 58185
      - fc52a5af3f34
      - b4188567d5de
      given_result: 536873059
      first_cause: null
      event_count: 1
    C06.E03:
      A:
      - 2355
      - - 112130
        - 112996
      - bd0fe9e3a035
      - b2b78f3ea4ba
      B:
      - 2325
      - - 76867
        - 77881
      - 087b13a1d573
      - '505209170562'
      given_result:
      - 2048
      - DMA
      first_cause: null
      event_count: 1
    C06.E04:
      A:
      - 2356
      - - 113006
        - 113715
      - 62bd3507d6d1
      - 7d341a01e881
      B:
      - 2346
      - - 94574
        - 95403
      - 17a850413e52
      - 0c52341ed7fa
      given_result: 99
      first_cause: null
      event_count: 1
    C06.E05:
      A:
      - 2357
      - - 113725
        - 115047
      - 995e5a231b8a
      - c051d42e30cf
      B:
      - 2367
      - - 113568
        - 115122
      - e71c0235abf4
      - b60ae45653a1
      given_result: DMA
      first_cause: null
      event_count: 1
    C06.E06:
      A:
      - 2358
      - - 115057
        - 116235
      - 10af1cd10bd1
      - b84e884c7709
      B:
      - 2388
      - - 141612
        - 143002
      - 22348e34d5da
      - d94dd13eb280
      given_result: null
      first_cause:
        kind: guard_mismatch
        root: A.cells.C06.E06.layout_matches
        via: []
        actual: DMA
        allowed:
        - IRQ
      event_count: 0
    C06.E07:
      A:
      - 2359
      - - 116245
        - 117685
      - 0888f283aefb
      - 78052f801c55
      B:
      - 2409
      - - 168582
        - 170260
      - 3cde1d9fd229
      - c98df85a4590
      given_result:
      - 3
      - UNNAMED_3
      - 1
      - A
      - false
      - false
      - false
      first_cause: null
      event_count: 1
    C06.E08:
      A:
      - 2360
      - - 117695
        - 118980
      - 5dd571c1cb73
      - 3e8e1d28f3f9
      B:
      - 2430
      - - 197400
        - 198913
      - 738993dc315b
      - b1c746aa5dfa
      given_result: null
      first_cause:
        kind: guard_mismatch
        root: A.cells.C06.E08.layout_matches
        via: []
        actual: DMA
        allowed:
        - MEM
      event_count: 0
    C06.E09:
      A:
      - 2361
      - - 118990
        - 120085
      - 08a608b3df7c
      - 10abde1b910b
      B:
      - 2451
      - - 224594
        - 225885
      - 8d2dcc477747
      - 19cf5d94f112
      given_result: null
      first_cause:
        kind: guard_mismatch
        root: A.cells.C06.E09.layout_matches
        via: []
        actual: DMA
        allowed:
        - IO
      event_count: 0
    C06.E10:
      A:
      - 2362
      - - 120095
        - 122034
      - 56d1b1adb9e9
      - d48360c5ad2a
      B:
      - 2472
      - - 253148
        - 255405
      - 86d0ce1a243a
      - 9ef3e2590cd7
      given_result: 32
      first_cause: null
      event_count: 1
    C06.E11:
      A:
      - 2363
      - - 122044
        - 122902
      - 0ef10461b68c
      - 3b4036d3f82f
      B:
      - 2493
      - - 286751
        - 287749
      - 6c4906cf03ee
      - 742eaec82a58
      given_result:
      - false
      - false
      - false
      - false
      - true
      - false
      first_cause: null
      event_count: 1
    C06.E12:
      A:
      - 2364
      - - 122912
        - 124813
      - 5ca88c05dd1e
      - 031395631002
      B:
      - 2514
      - - 311299
        - 313528
      - '174435850417'
      - ccb0f922548b
      given_result: NOT_MEM
      first_cause: null
      event_count: 1
    C08.E01:
      A:
      - 2379
      - - 138981
        - 139596
      - e14d49d12e26
      - f64da0b79f60
      B:
      - 2285
      - - 43012
        - 43745
      - c9f9ccab3e60
      - e23bb3a26ab5
      given_result: V1
      first_cause: null
      event_count: 1
    C08.E02:
      A:
      - 2380
      - - 139606
        - 140558
      - 0f26d6debf53
      - f0430f8d31f7
      B:
      - 2306
      - - 59321
        - 60433
      - 6e6dd9e1b50a
      - dbdc1c12cfc5
      given_result: 2264974079
      first_cause: null
      event_count: 1
    C08.E03:
      A:
      - 2381
      - - 140568
        - 141433
      - 15af19d007f5
      - ade60ff225f5
      B:
      - 2327
      - - 78922
        - 79935
      - 56f0544807ee
      - 4ab0f1ded586
      given_result:
      - 512
      - MEM
      first_cause: null
      event_count: 1
    C08.E04:
      A:
      - 2382
      - - 141443
        - 142155
      - f1c1364ed0bd
      - fad781577898
      B:
      - 2348
      - - 96259
        - 97091
      - 38c250d6d053
      - 37f87b046ec6
      given_result: 255
      first_cause: null
      event_count: 1
    C08.E05:
      A:
      - 2383
      - - 142165
        - 143486
      - 2b4b012780b4
      - 060b4d899816
      B:
      - 2369
      - - 116705
        - 118258
      - 6cc7f677d138
      - 785cbeed7703
      given_result: MEM
      first_cause: null
      event_count: 1
    C08.E06:
      A:
      - 2384
      - - 143496
        - 144674
      - 80da3ae19c5d
      - 9205634d9987
      B:
      - 2390
      - - 144422
        - 145812
      - c855f9c3a678
      - 9ab0164a7c7f
      given_result: null
      first_cause:
        kind: guard_mismatch
        root: A.cells.C08.E06.layout_matches
        via: []
        actual: MEM
        allowed:
        - IRQ
      event_count: 0
    C08.E07:
      A:
      - 2385
      - - 144684
        - 146007
      - 943debb7d00f
      - 56ea75d71e6a
      B:
      - 2411
      - - 171845
        - 173400
      - 8aa1a41eaf11
      - 2e41159ca10a
      given_result: null
      first_cause:
        kind: guard_mismatch
        root: A.cells.C08.E07.layout_matches
        via: []
        actual: MEM
        allowed:
        - DMA
      event_count: 0
    C08.E08:
      A:
      - 2386
      - - 146017
        - 147387
      - 6a7a2bc58801
      - c92478449127
      B:
      - 2432
      - - 200551
        - 202151
      - 90a0f3a3ad7d
      - 5f66075020b8
      given_result:
      - 3
      - '32'
      - true
      - true
      - true
      - true
      - true
      - true
      first_cause: null
      event_count: 1
    C08.E09:
      A:
      - 2387
      - - 147397
        - 148492
      - 14611130406e
      - b47ee2eb2c33
      B:
      - 2453
      - - 227206
        - 228497
      - 4731990ebd32
      - 9c122dcd7403
      given_result: null
      first_cause:
        kind: guard_mismatch
        root: A.cells.C08.E09.layout_matches
        via: []
        actual: MEM
        allowed:
        - IO
      event_count: 0
    C08.E10:
      A:
      - 2388
      - - 148502
        - 150396
      - f696b3ec3bcf
      - 25d84214d4ad
      B:
      - 2474
      - - 257645
        - 259857
      - 025061805c50
      - 24fc30145608
      given_result: 0
      first_cause: null
      event_count: 1
    C08.E11:
      A:
      - 2389
      - - 150406
        - 151261
      - c6db267eafbf
      - b7e4177290ce
      B:
      - 2495
      - - 288778
        - 289773
      - c2b4976675a4
      - cd7bc7e9fbe0
      given_result:
      - false
      - true
      - true
      - false
      - false
      - true
      first_cause: null
      event_count: 1
    C08.E12:
      A:
      - 2390
      - - 151271
        - 153115
      - 5942d0ad7cab
      - a54d0b67dc12
      B:
      - 2516
      - - 315726
        - 317890
      - ec949a533546
      - b85e34fbe009
      given_result:
      - SYSTEM_RAM
      - true
      - true
      first_cause: null
      event_count: 1
    C12.E01:
      A:
      - 2431
      - - 195503
        - 196118
      - 37c99c0197cb
      - c56b5a62673c
      B:
      - 2289
      - - 46004
        - 46737
      - 117d98c7e474
      - 3b8c7179853c
      given_result: V1
      first_cause: null
      event_count: 1
    C12.E02:
      A:
      - 2432
      - - 196128
        - 197059
      - b0c8c825292d
      - e77ad034842d
      B:
      - 2310
      - - 63769
        - 64860
      - 1d590eb95c5b
      - 24837f4fb087
      given_result: 933
      first_cause: null
      event_count: 1
    C12.E03:
      A:
      - 2433
      - - 197069
        - 197927
      - 01a1bdaaaa88
      - 86fedde4392f
      B:
      - 2331
      - - 83012
        - 84018
      - 1775273c7aab
      - 7c7b91186c56
      given_result:
      - 768
      - REG
      first_cause: null
      event_count: 1
    C12.E04:
      A:
      - 2434
      - - 197937
        - 198642
      - 922c5e8aa3a3
      - 9766fbcf9a71
      B:
      - 2352
      - - 99621
        - 100446
      - f7b726348964
      - 38afb1462520
      given_result: 165
      first_cause: null
      event_count: 1
    C12.E05:
      A:
      - 2435
      - - 198652
        - 200020
      - cedb2801f638
      - 66d82d9bb592
      B:
      - 2373
      - - 122974
        - 124574
      - dc4d2e10deac
      - b568ea434a75
      given_result: NO_PNP_LAYOUT
      first_cause: null
      event_count: 1
    C12.E06:
      A:
      - 2436
      - - 200030
        - 201228
      - e73f79d5a510
      - 0e6732813da2
      B:
      - 2394
      - - 150040
        - 151450
      - aa42f14f9153
      - b56d9701b16e
      given_result: null
      first_cause:
        kind: guard_mismatch
        root: A.cells.C12.E06.layout_matches
        via: []
        actual: NO_PNP_LAYOUT
        allowed:
        - IRQ
      event_count: 0
    C12.E07:
      A:
      - 2437
      - - 201238
        - 202581
      - 78ed7303544f
      - d6340526d904
      B:
      - 2415
      - - 178123
        - 179698
      - a4ba52547b4b
      - eb4df8ee3dc9
      given_result: null
      first_cause:
        kind: guard_mismatch
        root: A.cells.C12.E07.layout_matches
        via: []
        actual: NO_PNP_LAYOUT
        allowed:
        - DMA
      event_count: 0
    C12.E08:
      A:
      - 2438
      - - 202591
        - 203896
      - 9f717992e9c1
      - 2d0305a8793c
      B:
      - 2436
      - - 206947
        - 208480
      - 319761090f47
      - e01f862b4799
      given_result: null
      first_cause:
        kind: guard_mismatch
        root: A.cells.C12.E08.layout_matches
        via: []
        actual: NO_PNP_LAYOUT
        allowed:
        - MEM
      event_count: 0
    C12.E09:
      A:
      - 2439
      - - 203906
        - 205021
      - 6a1c803a37f2
      - 3cb6afd17cdb
      B:
      - 2457
      - - 232427
        - 233738
      - a2454163f129
      - 784c4f1748a2
      given_result: null
      first_cause:
        kind: guard_mismatch
        root: A.cells.C12.E09.layout_matches
        via: []
        actual: NO_PNP_LAYOUT
        allowed:
        - IO
      event_count: 0
    C12.E10:
      A:
      - 2440
      - - 205031
        - 206793
      - f6a68e95fd02
      - 6ea56fffd6b1
      B:
      - 2478
      - - 266521
        - 268609
      - e339b4f0d279
      - f9227187f114
      given_result: null
      first_cause:
        kind: guard_mismatch
        root: A.cells.C12.E10.layout_matches
        via: []
        actual: NO_PNP_LAYOUT
        allowed:
        - IRQ
        - DMA
        - MEM
        - IO
      event_count: 0
    C12.E11:
      A:
      - 2441
      - - 206803
        - 207657
      - 0e62ae1bd967
      - 5c2f76023faa
      B:
      - 2499
      - - 292814
        - 293808
      - 4558d23f0d7e
      - d0f64a56f463
      given_result:
      - false
      - false
      - false
      - false
      - false
      - false
      first_cause: null
      event_count: 1
    C12.E12:
      A:
      - 2442
      - - 207667
        - 209567
      - cd525977cc41
      - 47a4120ee757
      B:
      - 2520
      - - 324590
        - 326818
      - ec2067de86e6
      - 07e8057a7815
      given_result: NOT_MEM
      first_cause: null
      event_count: 1
    C17.E01:
      A:
      - 2496
      - - 265784
        - 266399
      - dbb05de71380
      - 7b2ec2caefc6
      B:
      - 2294
      - - 49744
        - 50477
      - 47b9b6b2e865
      - 645b69a775a7
      given_result: V0
      first_cause: null
      event_count: 1
    C17.E02:
      A:
      - 2497
      - - 266409
        - 267292
      - 8b15f51e58c6
      - d335af072031
      B:
      - 2315
      - - 69308
        - 70343
      - 7329043b0df1
      - a60bae676b98
      given_result: null
      first_cause:
        kind: missing_input
        root: A.inputs.C17.views.V0.F
        via: []
      event_count: 0
    C17.E03:
      A:
      - 2498
      - - 267302
        - 268098
      - afe99c8b515f
      - 79b41ee321d8
      B:
      - 2336
      - - 88131
        - 89065
      - 489b4e32ecf8
      - 6a91242b4351
      given_result: null
      first_cause:
        kind: missing_input
        root: A.inputs.C17.views.V0.F
        via:
        - A.cells.C17.E02
      event_count: 0
    C17.E04:
      A:
      - 2499
      - - 268108
        - 268779
      - c978f68396dd
      - 198e33df51a8
      B:
      - 2357
      - - 103824
        - 104609
      - e41fd0b03667
      - 2728d3595d26
      given_result: null
      first_cause:
        kind: missing_input
        root: A.inputs.C17.views.V0.F
        via:
        - A.cells.C17.E02
      event_count: 0
    C17.E05:
      A:
      - 2500
      - - 268789
        - 270140
      - dcf804d61507
      - c452f330851b
      B:
      - 2378
      - - 130970
        - 132545
      - 9dc859dcbca3
      - e2193b2d9f0a
      given_result: null
      first_cause:
        kind: missing_input
        root: A.inputs.C17.views.V0.F
        via:
        - A.cells.C17.E03
        - A.cells.C17.E02
      event_count: 0
    C17.E06:
      A:
      - 2501
      - - 270150
        - 271375
      - 5f1ef37a45ae
      - 86b3e9959faa
      B:
      - 2399
      - - 157148
        - 158583
      - 403ede61be23
      - 27119753486a
      given_result: null
      first_cause:
        kind: missing_input
        root: A.inputs.C17.views.V0.F
        via:
        - A.cells.C17.E05
        - A.cells.C17.E03
        - A.cells.C17.E02
      event_count: 0
    C17.E07:
      A:
      - 2502
      - - 271385
        - 272755
      - 7ab336c9faa9
      - c3af06c1a589
      B:
      - 2420
      - - 186056
        - 187656
      - 72bcc0021486
      - 2682b53748c5
      given_result: null
      first_cause:
        kind: missing_input
        root: A.inputs.C17.views.V0.F
        via:
        - A.cells.C17.E05
        - A.cells.C17.E03
        - A.cells.C17.E02
      event_count: 0
    C17.E08:
      A:
      - 2503
      - - 272765
        - 274097
      - 106c0eefdb14
      - fe68a8d16bbe
      B:
      - 2441
      - - 214670
        - 216228
      - 021dead0733b
      - 89289d9257cb
      given_result: null
      first_cause:
        kind: missing_input
        root: A.inputs.C17.views.V0.F
        via:
        - A.cells.C17.E05
        - A.cells.C17.E03
        - A.cells.C17.E02
      event_count: 0
    C17.E09:
      A:
      - 2504
      - - 274107
        - 275250
      - beee2e168238
      - 9f036b8add70
      B:
      - 2462
      - - 239041
        - 240378
      - 325e1f54695d
      - 60b4b5289b80
      given_result: null
      first_cause:
        kind: missing_input
        root: A.inputs.C17.views.V0.F
        via:
        - A.cells.C17.E05
        - A.cells.C17.E03
        - A.cells.C17.E02
      event_count: 0
    C17.E10:
      A:
      - 2505
      - - 275260
        - 277032
      - 734b4b9d679d
      - a0f68c222638
      B:
      - 2483
      - - 276996
        - 279086
      - 0de9229ddefd
      - b0ec9bc3a9a8
      given_result: null
      first_cause:
        kind: missing_input
        root: A.inputs.C17.views.V0.F
        via:
        - A.cells.C17.E05
        - A.cells.C17.E03
        - A.cells.C17.E02
      event_count: 0
    C17.E11:
      A:
      - 2506
      - - 277042
        - 277809
      - 34845f9f4729
      - 0a151ce7bd41
      B:
      - 2504
      - - 297862
        - 298763
      - 15522b01f97e
      - 7efc88d9d5bf
      given_result: null
      first_cause:
        kind: missing_input
        root: A.inputs.C17.views.V0.F
        via:
        - A.cells.C17.E02
      event_count: 0
    C17.E12:
      A:
      - 2507
      - - 277819
        - 279715
      - c77d8df7aee5
      - f36b4b6656ed
      B:
      - 2525
      - - 335788
        - 338004
      - 03da63b5990f
      - 5135ac6e0f95
      given_result: null
      first_cause:
        kind: missing_input
        root: A.inputs.C17.views.V0.F
        via:
        - A.cells.C17.E03
        - A.cells.C17.E02
      event_count: 0
source_novelty:
  version_short12: e0837647b02d
  repo_directory: agent-workspace/lead/MYOS2-LEAD-002/
  full_word_hits: []
  contract_files: 260
---

# PnP 资源标志的四种低字节解释

先用完整的类型字段选资源种类，再读所选描述符的来源。F & 0x1f00 得到 0x0300 时是 REG。符合条件的 PnP 描述符才用低八位解释 IRQ、DMA、内存或 I/O。用同一个 0xa5 输入时，C02 取 IRQ 标志、C11 取 I/O 标志、C18 取 DMA 宽度和速率。A、B 对 18 案逐格复算得到 432 格，其中 286 有值，146 空，结果事件 286 次。

分析采用 8 位字节、32 位 int 与 unsigned int、64 位 unsigned long。整字掩码依通常算术转换后以 unsigned long 求值。0x80000000 在给定模型先为 unsigned int，转换保留第 31 位。低位宏的常量左移在所给 int 位宽内，宽码和速率码为无符号码。8+16 是宽度能力的离散标签。两张图分别记录数学式、受访项、守卫、首空、未访和静态类型背景。

| 类别 | 低位解释 | 已解释低位掩码 |
| --- | --- | --- |
| IRQ | b0 至 b6 依次为高边沿、低边沿、高电平、低电平、可共享、可选、可唤醒 | 0x7f |
| DMA | b1:0 为宽码，b7:6 为速码，b2 为主控，b3 为字节传输，b4 为字传输。编码 3 的宽度保留原码和缺名标签 | 0xdf |
| 内存 | b4:3 为宽码。b0 可写、b1 可缓存、b2 范围长度、b5 可映射副本、b6 扩展 ROM、b7 nonposted | 0xff |
| I/O | b0 16 位地址，b1 固定，b2 稀疏 | 0x07 |

通用字段从整个 F 取 b13、b14、b15、b28、b29、b31。C08 同时给出低位可写、低位可缓存、整字 READONLY、整字 CACHEABLE。它们对应各自的原位。SYSRAM 修饰从 MEM 的 b24 起判。只有 b24 置位后才取 b25 和 b26。E12 保留 Q20 的组合表达式以及 E03 的精确类型判定。C06 保留 DMA 宽码 3 和残位 0x20。

C12 取 REG、C13 取 BUS、C14 取 OTHER，E05 跳过 P。C15 有 MEM 类型但来源 PCI，保留通用位并取得 MEM_NO_SYSRAM。C16 读取 P 得空，C17 首个空项在其所选 V0 的 F。每案另一视图的 F/P 随本图入口保存，供核对选择。

## 十八案取数

1/0 表示布尔，∅ 表示空。分组结果的位序按边 E06 至 E09 的定义。每行最后一列给出 E01 至 E12 对应的 A 行/B 行。

| 案与选择 | P/F（十六进制） | 布局 | 分组取值 | 残位 | 通用六位 | RAM | 每侧有值 | 双图原行 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| C01/V0 | PNP / 00000400 | IRQ | 0/0/0/0/0/0/0 | 00 | 0/0/0/0/0/0 | NOT_MEM | 9 | 2288/2278 2289/2299 2290/2320 2291/2341 2292/2362 2293/2383 2294/2404 2295/2425 2296/2446 2297/2467 2298/2488 2299/2509 |
| C02/V1 | PNP / 800004a5 | IRQ | 1/0/1/0/0/1/0 | 80 | 0/0/0/0/0/1 | NOT_MEM | 9 | 2301/2279 2302/2300 2303/2321 2304/2342 2305/2363 2306/2384 2307/2405 2308/2426 2309/2447 2310/2468 2311/2489 2312/2510 |
| C03/V0 | PNP / 00000800 | DMA | 0/8/0/COMPATIBLE/0/0/0 | 00 | 0/0/0/0/0/0 | NOT_MEM | 9 | 2314/2280 2315/2301 2316/2322 2317/2343 2318/2364 2319/2385 2320/2406 2321/2427 2322/2448 2323/2469 2324/2490 2325/2511 |
| C04/V1 | PNP / 100008cd | DMA | 1/8+16/3/F/1/1/0 | 00 | 0/0/0/1/0/0 | NOT_MEM | 9 | 2327/2281 2328/2302 2329/2323 2330/2344 2331/2365 2332/2386 2333/2407 2334/2428 2335/2449 2336/2470 2337/2491 2338/2512 |
| C05/V0 | PNP / 0000089e | DMA | 2/16/2/B/1/1/1 | 00 | 0/0/0/0/0/0 | NOT_MEM | 9 | 2340/2282 2341/2303 2342/2324 2343/2345 2344/2366 2345/2387 2346/2408 2347/2429 2348/2450 2349/2471 2350/2492 2351/2513 |
| C06/V1 | PNP / 20000863 | DMA | 3/UNNAMED_3/1/A/0/0/0 | 20 | 0/0/0/0/1/0 | NOT_MEM | 9 | 2353/2283 2354/2304 2355/2325 2356/2346 2357/2367 2358/2388 2359/2409 2360/2430 2361/2451 2362/2472 2363/2493 2364/2514 |
| C07/V0 | PNP / 01000200 | MEM | 0/8/0/0/0/0/0/0 | 00 | 0/0/0/0/0/0 | SYSTEM_RAM/0/0 | 9 | 2366/2284 2367/2305 2368/2326 2369/2347 2370/2368 2371/2389 2372/2410 2373/2431 2374/2452 2375/2473 2376/2494 2377/2515 |
| C08/V1 | PNP / 8700c2ff | MEM | 3/32/1/1/1/1/1/1 | 00 | 0/1/1/0/0/1 | SYSTEM_RAM/1/1 | 9 | 2379/2285 2380/2306 2381/2327 2382/2348 2383/2369 2384/2390 2385/2411 2386/2432 2387/2453 2388/2474 2389/2495 2390/2516 |
| C09/V0 | PNP / 00002210 | MEM | 2/8+16/0/0/0/0/0/0 | 00 | 1/0/0/0/0/0 | MEM_NO_SYSRAM | 9 | 2392/2286 2393/2307 2394/2328 2395/2349 2396/2370 2397/2391 2398/2412 2399/2433 2400/2454 2401/2475 2402/2496 2403/2517 |
| C10/V1 | PNP / 00000208 | MEM | 1/16/0/0/0/0/0/0 | 00 | 0/0/0/0/0/0 | MEM_NO_SYSRAM | 9 | 2405/2287 2406/2308 2407/2329 2408/2350 2409/2371 2410/2392 2411/2413 2412/2434 2413/2455 2414/2476 2415/2497 2416/2518 |
| C11/V0 | PNP / 000001a5 | IO | 1/0/1 | a0 | 0/0/0/0/0/0 | NOT_MEM | 9 | 2418/2288 2419/2309 2420/2330 2421/2351 2422/2372 2423/2393 2424/2414 2425/2435 2426/2456 2427/2477 2428/2498 2429/2519 |
| C12/V1 | ? / 000003a5 | NO_PNP_LAYOUT | ∅ | ∅ | 0/0/0/0/0/0 | NOT_MEM | 7 | 2431/2289 2432/2310 2433/2331 2434/2352 2435/2373 2436/2394 2437/2415 2438/2436 2439/2457 2440/2478 2441/2499 2442/2520 |
| C13/V0 | ? / 000010a5 | NO_PNP_LAYOUT | ∅ | ∅ | 0/0/0/0/0/0 | NOT_MEM | 7 | 2444/2290 2445/2311 2446/2332 2447/2353 2448/2374 2449/2395 2450/2416 2451/2437 2452/2458 2453/2479 2454/2500 2455/2521 |
| C14/V1 | PNP / 000005a5 | NO_PNP_LAYOUT | ∅ | ∅ | 0/0/0/0/0/0 | NOT_MEM | 7 | 2457/2291 2458/2312 2459/2333 2460/2354 2461/2375 2462/2396 2463/2417 2464/2438 2465/2459 2466/2480 2467/2501 2468/2522 |
| C15/V0 | PCI / 000002a5 | OTHER_ORIGIN | ∅ | ∅ | 0/0/0/0/0/0 | MEM_NO_SYSRAM | 7 | 2470/2292 2471/2313 2472/2334 2473/2355 2474/2376 2475/2397 2476/2418 2477/2439 2478/2460 2479/2481 2480/2502 2481/2523 |
| C16/V1 | ? / 000004a5 | ∅ | ∅ | ∅ | 0/0/0/0/0/0 | NOT_MEM | 6 | 2483/2293 2484/2314 2485/2335 2486/2356 2487/2377 2488/2398 2489/2419 2490/2440 2491/2461 2492/2482 2493/2503 2494/2524 |
| C17/V0 | PNP / ? | ∅ | ∅ | ∅ | ∅ | ∅ | 1 | 2496/2294 2497/2315 2498/2336 2499/2357 2500/2378 2501/2399 2502/2420 2503/2441 2504/2462 2505/2483 2506/2504 2507/2525 |
| C18/V1 | PNP / 000008a5 | DMA | 1/8+16/2/B/1/0/0 | 20 | 0/0/0/0/0/0 | NOT_MEM | 9 | 2509/2295 2510/2316 2511/2337 2512/2358 2513/2379 2514/2400 2515/2421 2516/2442 2517/2463 2518/2484 2519/2505 2520/2526 |


## 实际采用

固定快照的 ioport.h 结构和宏支持上述给值模型。四套 PnP 宏的 33 个完整名在列明的三棵内核树各得 33 处，均在该头文件。在先行发表的 260 份编号合同内复搜，整词零命中。H 中的两个类型辅助函数和 V 中的资源显示路径是注释语境。三项文档补证详见待证件，具名独审状态为待验。真实 PnP 描述符来源、同次 flags 与使用者保存在 U255-01 的判据中。
