---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-FAT-BPB-GEOMETRY-252
batch: 252
record_type: fat_bpb_source_model
evidence_class: 固定源码、普通给值及具名原件
produced_by: gpt-6.2-sol
model_per_owner: gpt-6.2-sol / max
date: '2026-12-29'
date_timezone: Asia/Shanghai
base_snapshot: time（分支名）
source_pin_short12: a039d9803ade
release_short12: 23427e714412
exec_parent_short12: da8485a61841
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/322-kernel-fat-bpb-geometry-contract.md
- mykernel/fs/fat/inode.c
- mykernel/include/uapi/linux/msdos_fs.h
- mykernel/include/linux/fs/fat.h
- mykernel/include/linux/fs/fs.h
- mykernel/arch/x86_64/insns/bitops_arch.h
- mykernel/include/uapi/asm-generic/errno-base.h
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-bpb-geometry-252/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-bpb-geometry-252/kernel-fat-bpb-geometry-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-bpb-geometry-252/deferred-findings.yaml
status: final
phase: 2
open_questions:
- R250-01、R251-01、R251-02 及两份集合各待独立重核和判定。
- 同一活动构建中的 FAT BPB 输入、赋值、返回与后续消费仍需另授权取证。
self_check:
  verified_claims: 0
  quotes_reconfirmed: 0
  downgraded_to_inferred: 0
signed_by: MYOS2-LEAD-002-CODEX-EXEC-112
author_task_id: 01a2bf6d-2caf-76e0-b8ed-8b9642bce006
turn_id: 01a2bf6d-35b1-7ac3-9a34-37c5e7d22c53
client_model: gpt-6.2-sol
client_reasoning_effort: max
backend_attestation: UNATTESTED
subscription: existing_only
signed_at: '2026-12-29T09:47:20.601568+08:00'
P13:
  native: &id001
    ordinal: 619
    physical: 620
    utc: '2026-12-29T01:47:17.243Z'
    sha256_short12: 8aa3badcb472
  order:
  - input_tokens
  - cached_input_tokens
  - cache_write_input_tokens
  - output_tokens
  - reasoning_output_tokens
  - total_tokens
  last:
  - 395651
  - 395541
  - 0
  - 601
  - 554
  - 396252
  total:
  - 25089768
  - 24692738
  - 0
  - 52525
  - 10473
  - 25142293
  peak_input: 395651
  peak_native: *id001
  peak_last:
  - 395651
  - 395541
  - 0
  - 601
  - 554
  - 396252
  peak_total:
  - 25089768
  - 24692738
  - 0
  - 52525
  - 10473
  - 25142293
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
comparison_source:
  stage: COMPARE
  graphs:
    A:
      side: A
      path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-bpb-geometry-252/facts-and-boundaries.yaml
      blob: 7664a0795ddf
      five:
      - 288392
      - 2358
      - 0
      - 0
      - 01ca4664f0a5
      last:
        lines:
        - 2358
        - 2358
        byte_range:
        - 288249
        - 288392
        five:
        - 143
        - 1
        - 0
        - 0
        - 87094d922866
    B:
      side: B
      path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-bpb-geometry-252/kernel-fat-bpb-geometry-paths.dot
      blob: b4c75cda68c4
      five:
      - 342129
      - 2368
      - 0
      - 0
      - ce91c4d7fab5
      last:
        lines:
        - 2368
        - 2368
        byte_range:
        - 342127
        - 342129
        five:
        - 2
        - 1
        - 0
        - 0
        - 412ca345ccf7
  taken_at: '2026-12-29T09:39:33.343364+08:00'
  native:
    ordinal: 400
    physical: 401
    utc: '2026-12-29T01:39:33.430Z'
    sha256_short12: 1c02d49ca14b
  receipt_sha256_short12: b91e48f9aa63
  counts:
    A:
    - 216
    - 162
    - 54
    - 162
    B:
    - 216
    - 162
    - 54
    - 162
  case_ids:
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
current_sample:
  stage: T
  graphs:
    A:
      side: A
      path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-bpb-geometry-252/facts-and-boundaries.yaml
      blob: 7664a0795ddf
      five:
      - 288392
      - 2358
      - 0
      - 0
      - 01ca4664f0a5
      last:
        lines:
        - 2358
        - 2358
        byte_range:
        - 288249
        - 288392
        five:
        - 143
        - 1
        - 0
        - 0
        - 87094d922866
    B:
      side: B
      path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-bpb-geometry-252/kernel-fat-bpb-geometry-paths.dot
      blob: b4c75cda68c4
      five:
      - 342129
      - 2368
      - 0
      - 0
      - ce91c4d7fab5
      last:
        lines:
        - 2368
        - 2368
        byte_range:
        - 342127
        - 342129
        five:
        - 2
        - 1
        - 0
        - 0
        - 412ca345ccf7
  taken_at: '2026-12-29T09:47:06.748519+08:00'
  native:
    ordinal: 618
    physical: 619
    utc: '2026-12-29T01:47:17.242Z'
    sha256_short12: 80744e87b9dd
  receipt_sha256_short12: 1aaf879cb6dd
  counts:
    A:
    - 48
    - 30
    - 18
    - 30
    B:
    - 48
    - 30
    - 18
    - 30
  case_ids:
  - C02
  - C06
  - C11
  - C18
history_consumer:
  path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-bpb-geometry-252/deferred-findings.yaml
  blob: e1b528266625
  five:
  - 5106268
  - 10619
  - 0
  - 0
  - 77ab9b1e12d5
  last:
    lines:
    - 10619
    - 10619
    byte_range:
    - 5105019
    - 5106268
    five:
    - 1249
    - 1
    - 0
    - 0
    - a77323fe5e73
  new_gate:
    lines:
    - 420
    - 420
    byte_range:
    - 51289
    - 51311
    five:
    - 22
    - 1
    - 0
    - 0
    - 2368ad999722
source_slots:
  Q01:
    path: mykernel/include/uapi/linux/msdos_fs.h
    version: a039d9803ade
    blob: bab4f2fcbc97
    symbol: fat_boot_sector
    formal: true
    window:
      lines:
      - 111
      - 114
      byte_range:
      - 3954
      - 4127
      five:
      - 173
      - 4
      - 0
      - 19
      - 641f870813c5
    definition:
      lines:
      - 107
      - 160
      byte_range:
      - 3767
      - 5865
      five:
      - 2098
      - 54
      - 0
      - 315
      - 7e296da04f17
    use: L、S、R、F 的声明顺序
    edges:
    - E02
    contract:
      lines:
      - 121
      - 121
      byte_range:
      - 9179
      - 9281
      five:
      - 102
      - 1
      - 0
      - 0
      - 7b8adb1062ca
  Q02:
    path: mykernel/include/uapi/linux/msdos_fs.h
    version: a039d9803ade
    blob: bab4f2fcbc97
    symbol: fat_boot_sector
    formal: true
    window:
      lines:
      - 118
      - 118
      byte_range:
      - 4252
      - 4291
      five:
      - 39
      - 1
      - 0
      - 5
      - b391fe4a0164
    definition:
      lines:
      - 107
      - 160
      byte_range:
      - 3767
      - 5865
      five:
      - 2098
      - 54
      - 0
      - 315
      - 7e296da04f17
    use: X 的原字段
    edges:
    - E02
    contract:
      lines:
      - 122
      - 122
      byte_range:
      - 9281
      - 9360
      five:
      - 79
      - 1
      - 0
      - 0
      - 20a0cec151af
  Q03:
    path: mykernel/include/uapi/linux/msdos_fs.h
    version: a039d9803ade
    blob: bab4f2fcbc97
    symbol: fat_boot_sector
    formal: true
    window:
      lines:
      - 139
      - 139
      byte_range:
      - 4991
      - 5029
      five:
      - 38
      - 1
      - 0
      - 8
      - a5b9b7edcf5e
    definition:
      lines:
      - 107
      - 160
      byte_range:
      - 3767
      - 5865
      five:
      - 2098
      - 54
      - 0
      - 315
      - 7e296da04f17
    use: Y 的原字段
    edges:
    - E02
    contract:
      lines:
      - 123
      - 123
      byte_range:
      - 9360
      - 9439
      five:
      - 79
      - 1
      - 0
      - 0
      - 8714c6dbf7da
  Q04:
    path: mykernel/include/uapi/linux/msdos_fs.h
    version: a039d9803ade
    blob: bab4f2fcbc97
    symbol: fat_boot_sector
    formal: true
    window:
      lines:
      - 144
      - 145
      byte_range:
      - 5176
      - 5249
      five:
      - 73
      - 2
      - 0
      - 17
      - bb213c142992
    definition:
      lines:
      - 107
      - 160
      byte_range:
      - 3767
      - 5865
      five:
      - 2098
      - 54
      - 0
      - 315
      - 7e296da04f17
    use: Z 的原字段
    edges:
    - E02
    contract:
      lines:
      - 124
      - 124
      byte_range:
      - 9439
      - 9525
      five:
      - 86
      - 1
      - 0
      - 0
      - 67eb88245c53
  Q05:
    path: mykernel/fs/fat/inode.c
    version: a039d9803ade
    blob: bd107a4e31a2
    symbol: fat_bios_param_block
    formal: true
    window:
      lines:
      - 48
      - 51
      byte_range:
      - 1195
      - 1294
      five:
      - 99
      - 4
      - 0
      - 10
      - c554d8d7a028
    definition:
      lines:
      - 47
      - 65
      byte_range:
      - 1157
      - 1601
      five:
      - 444
      - 19
      - 0
      - 34
      - d5b6f560aea4
    use: L、S、R、F 的副本位宽
    edges:
    - E02
    contract:
      lines:
      - 125
      - 125
      byte_range:
      - 9525
      - 9629
      five:
      - 104
      - 1
      - 0
      - 0
      - e438d0cb1f0d
  Q06:
    path: mykernel/fs/fat/inode.c
    version: a039d9803ade
    blob: bd107a4e31a2
    symbol: fat_bios_param_block
    formal: true
    window:
      lines:
      - 54
      - 55
      byte_range:
      - 1344
      - 1396
      five:
      - 52
      - 2
      - 0
      - 4
      - 0ea8b4a9bc92
    definition:
      lines:
      - 47
      - 65
      byte_range:
      - 1157
      - 1601
      five:
      - 444
      - 19
      - 0
      - 34
      - d5b6f560aea4
    use: X 的副本，total_sect 为语境
    edges:
    - E02
    contract:
      lines:
      - 126
      - 126
      byte_range:
      - 9629
      - 9737
      five:
      - 108
      - 1
      - 0
      - 0
      - 5b4b9e7053d4
  Q07:
    path: mykernel/fs/fat/inode.c
    version: a039d9803ade
    blob: bd107a4e31a2
    symbol: fat_bios_param_block
    formal: true
    window:
      lines:
      - 60
      - 61
      byte_range:
      - 1445
      - 1499
      five:
      - 54
      - 2
      - 0
      - 4
      - 97bbe088f0b3
    definition:
      lines:
      - 47
      - 65
      byte_range:
      - 1157
      - 1601
      five:
      - 444
      - 19
      - 0
      - 34
      - d5b6f560aea4
    use: Y、Z 的副本
    edges:
    - E02
    contract:
      lines:
      - 127
      - 127
      byte_range:
      - 9737
      - 9826
      five:
      - 89
      - 1
      - 0
      - 0
      - 861347cca137
  Q08:
    path: mykernel/fs/fat/inode.c
    version: a039d9803ade
    blob: bd107a4e31a2
    symbol: fat_read_bpb
    formal: true
    window:
      lines:
      - 353
      - 353
      byte_range:
      - 8855
      - 8877
      five:
      - 22
      - 1
      - 0
      - 1
      - 30e9dd711593
    definition:
      lines:
      - 350
      - 404
      byte_range:
      - 8776
      - 10209
      five:
      - 1433
      - 55
      - 0
      - 73
      - 89e9c562615a
    use: helper 错误初值
    edges:
    - E06
    contract:
      lines:
      - 128
      - 128
      byte_range:
      - 9826
      - 9907
      five:
      - 81
      - 1
      - 0
      - 0
      - 0be8692879f9
  Q09:
    path: mykernel/fs/fat/inode.c
    version: a039d9803ade
    blob: bd107a4e31a2
    symbol: fat_read_bpb
    formal: true
    window:
      lines:
      - 356
      - 360
      byte_range:
      - 8901
      - 9095
      five:
      - 194
      - 5
      - 0
      - 12
      - da88e954d47b
    definition:
      lines:
      - 350
      - 404
      byte_range:
      - 8776
      - 10209
      five:
      - 1433
      - 55
      - 0
      - 73
      - 89e9c562615a
    use: 先清零、后依序复制前四项
    edges:
    - E02
    contract:
      lines:
      - 129
      - 129
      byte_range:
      - 9907
      - 10013
      five:
      - 106
      - 1
      - 0
      - 0
      - 247c1dca2a9a
  Q10:
    path: mykernel/fs/fat/inode.c
    version: a039d9803ade
    blob: bd107a4e31a2
    symbol: fat_read_bpb
    formal: true
    window:
      lines:
      - 363
      - 363
      byte_range:
      - 9168
      - 9207
      five:
      - 39
      - 1
      - 0
      - 3
      - 96c38d2d6c9f
    definition:
      lines:
      - 350
      - 404
      byte_range:
      - 8776
      - 10209
      five:
      - 1433
      - 55
      - 0
      - 73
      - 89e9c562615a
    use: 复制 X
    edges:
    - E02
    contract:
      lines:
      - 130
      - 130
      byte_range:
      - 10013
      - 10083
      five:
      - 70
      - 1
      - 0
      - 0
      - b7f90d159349
  Q11:
    path: mykernel/fs/fat/inode.c
    version: a039d9803ade
    blob: bd107a4e31a2
    symbol: fat_read_bpb
    formal: true
    window:
      lines:
      - 369
      - 370
      byte_range:
      - 9339
      - 9428
      five:
      - 89
      - 2
      - 0
      - 5
      - 03b18e2c9f6e
    definition:
      lines:
      - 350
      - 404
      byte_range:
      - 8776
      - 10209
      five:
      - 1433
      - 55
      - 0
      - 73
      - 89e9c562615a
    use: 复制 Y、Z
    edges:
    - E02
    contract:
      lines:
      - 131
      - 131
      byte_range:
      - 10083
      - 10163
      five:
      - 80
      - 1
      - 0
      - 0
      - c9b850e88f67
  Q12:
    path: mykernel/fs/fat/inode.c
    version: a039d9803ade
    blob: bd107a4e31a2
    symbol: fat_read_bpb
    formal: true
    window:
      lines:
      - 376
      - 379
      byte_range:
      - 9621
      - 9699
      five:
      - 78
      - 4
      - 0
      - 6
      - 73f11051084f
    definition:
      lines:
      - 350
      - 404
      byte_range:
      - 8776
      - 10209
      five:
      - 1433
      - 55
      - 0
      - 73
      - 89e9c562615a
    use: R 后 F 的两个早退
    edges:
    - E03
    - E04
    - E06
    contract:
      lines:
      - 132
      - 132
      byte_range:
      - 10163
      - 10260
      five:
      - 97
      - 1
      - 0
      - 0
      - 2a33e66c69f8
  Q13:
    path: mykernel/fs/fat/inode.c
    version: a039d9803ade
    blob: bd107a4e31a2
    symbol: fat_read_bpb
    formal: true
    window:
      lines:
      - 397
      - 400
      byte_range:
      - 10104
      - 10186
      five:
      - 82
      - 4
      - 0
      - 4
      - 4bbf6e48c16a
    definition:
      lines:
      - 350
      - 404
      byte_range:
      - 8776
      - 10209
      five:
      - 1433
      - 55
      - 0
      - 73
      - 89e9c562615a
    use: 长度双零与成功赋值
    edges:
    - E05
    - E06
    contract:
      lines:
      - 133
      - 133
      byte_range:
      - 10260
      - 10358
      five:
      - 98
      - 1
      - 0
      - 0
      - b0d87e5ab310
  Q14:
    path: mykernel/fs/fat/inode.c
    version: a039d9803ade
    blob: bd107a4e31a2
    symbol: fat_read_bpb
    formal: true
    window:
      lines:
      - 402
      - 403
      byte_range:
      - 10187
      - 10207
      five:
      - 20
      - 2
      - 0
      - 1
      - 43de0148e2fd
    definition:
      lines:
      - 350
      - 404
      byte_range:
      - 8776
      - 10209
      five:
      - 1433
      - 55
      - 0
      - 73
      - 89e9c562615a
    use: helper 实际返回
    edges:
    - E06
    contract:
      lines:
      - 134
      - 134
      byte_range:
      - 10358
      - 10445
      five:
      - 87
      - 1
      - 0
      - 0
      - 0968010f324a
  Q15:
    path: mykernel/fs/fat/inode.c
    version: a039d9803ade
    blob: bd107a4e31a2
    symbol: fat_fill_super
    formal: true
    window:
      lines:
      - 444
      - 445
      byte_range:
      - 11207
      - 11254
      five:
      - 47
      - 2
      - 0
      - 2
      - f8e80443991e
    definition:
      lines:
      - 409
      - 631
      byte_range:
      - 10258
      - 16649
      five:
      - 6391
      - 222
      - 0
      - 252
      - 36888271a74e
    use: s_blocksize 初赋及读块入口的符号语境
    edges:
    - E07
    - E09
    contract:
      lines:
      - 135
      - 135
      byte_range:
      - 10445
      - 10566
      five:
      - 121
      - 1
      - 0
      - 0
      - 18f3ceeaf685
  Q16:
    path: mykernel/fs/fat/inode.c
    version: a039d9803ade
    blob: bd107a4e31a2
    symbol: fat_fill_super
    formal: true
    window:
      lines:
      - 449
      - 449
      byte_range:
      - 11289
      - 11351
      five:
      - 62
      - 1
      - 0
      - 1
      - 8389820cb309
    definition:
      lines:
      - 409
      - 631
      byte_range:
      - 10258
      - 16649
      five:
      - 6391
      - 222
      - 0
      - 252
      - 36888271a74e
    use: 使用 bh 的数据与该 BPB 副本
    edges:
    - E02
    - E06
    contract:
      lines:
      - 136
      - 136
      byte_range:
      - 10566
      - 10669
      five:
      - 103
      - 1
      - 0
      - 0
      - 933d1959a6e7
  Q17:
    path: mykernel/fs/fat/inode.c
    version: a039d9803ade
    blob: bd107a4e31a2
    symbol: fat_fill_super
    formal: true
    window:
      lines:
      - 451
      - 454
      byte_range:
      - 11410
      - 11487
      five:
      - 77
      - 4
      - 0
      - 6
      - 908164219f63
    definition:
      lines:
      - 409
      - 631
      byte_range:
      - 10258
      - 16649
      five:
      - 6391
      - 222
      - 0
      - 252
      - 36888271a74e
    use: helper 两条错误转移
    edges:
    - E12
    contract:
      lines:
      - 137
      - 137
      byte_range:
      - 10669
      - 10764
      five:
      - 95
      - 1
      - 0
      - 0
      - b41e36bb14da
  Q18:
    path: mykernel/fs/fat/inode.c
    version: a039d9803ade
    blob: bd107a4e31a2
    symbol: fat_fill_super
    formal: true
    window:
      lines:
      - 456
      - 457
      byte_range:
      - 11488
      - 11575
      five:
      - 87
      - 2
      - 0
      - 2
      - 9321fd6926c7
    definition:
      lines:
      - 409
      - 631
      byte_range:
      - 10258
      - 16649
      five:
      - 6391
      - 222
      - 0
      - 252
      - 36888271a74e
    use: 同一 BPB 扇区尺寸、每簇扇区数先赋
    edges:
    - E07
    contract:
      lines:
      - 138
      - 138
      byte_range:
      - 10764
      - 10881
      five:
      - 117
      - 1
      - 0
      - 0
      - 319c64d1b2c3
  Q19:
    path: mykernel/fs/fat/inode.c
    version: a039d9803ade
    blob: bd107a4e31a2
    symbol: fat_fill_super
    formal: true
    window:
      lines:
      - 459
      - 461
      byte_range:
      - 11576
      - 11652
      five:
      - 76
      - 3
      - 0
      - 4
      - b72ccf5d3bdd
    definition:
      lines:
      - 409
      - 631
      byte_range:
      - 10258
      - 16649
      five:
      - 6391
      - 222
      - 0
      - 252
      - 36888271a74e
    use: 较小逻辑扇区转 out_fail
    edges:
    - E08
    - E12
    contract:
      lines:
      - 139
      - 139
      byte_range:
      - 10881
      - 10984
      five:
      - 103
      - 1
      - 0
      - 0
      - 77d4ad2f7a96
  Q20:
    path: mykernel/fs/fat/inode.c
    version: a039d9803ade
    blob: bd107a4e31a2
    symbol: fat_fill_super
    formal: true
    window:
      lines:
      - 476
      - 479
      byte_range:
      - 11992
      - 12168
      five:
      - 176
      - 4
      - 0
      - 6
      - a404e013955f
    definition:
      lines:
      - 409
      - 631
      byte_range:
      - 10258
      - 16649
      five:
      - 6391
      - 222
      - 0
      - 252
      - 36888271a74e
    use: 簇字节、位数与初始位宽
    edges:
    - E09
    - E10
    contract:
      lines:
      - 140
      - 140
      byte_range:
      - 10984
      - 11091
      five:
      - 107
      - 1
      - 0
      - 0
      - 2cc4cd4d58df
  Q21:
    path: mykernel/fs/fat/inode.c
    version: a039d9803ade
    blob: bd107a4e31a2
    symbol: fat_fill_super
    formal: true
    window:
      lines:
      - 480
      - 482
      byte_range:
      - 12168
      - 12267
      five:
      - 99
      - 3
      - 0
      - 3
      - 0323913f766d
    definition:
      lines:
      - 409
      - 631
      byte_range:
      - 10258
      - 16649
      five:
      - 6391
      - 222
      - 0
      - 252
      - 36888271a74e
    use: 分配表起点、长度与根簇初值
    edges:
    - E10
    contract:
      lines:
      - 141
      - 141
      byte_range:
      - 11091
      - 11200
      five:
      - 109
      - 1
      - 0
      - 0
      - 1cb4f9c2d1bb
  Q22:
    path: mykernel/fs/fat/inode.c
    version: a039d9803ade
    blob: bd107a4e31a2
    symbol: fat_fill_super
    formal: true
    window:
      lines:
      - 488
      - 488
      byte_range:
      - 12405
      - 12450
      five:
      - 45
      - 1
      - 0
      - 1
      - 03b0b4413d0b
    definition:
      lines:
      - 409
      - 631
      byte_range:
      - 10258
      - 16649
      five:
      - 6391
      - 222
      - 0
      - 252
      - 36888271a74e
    use: 长表选择条件、短路顺序
    edges:
    - E11
    contract:
      lines:
      - 142
      - 142
      byte_range:
      - 11200
      - 11297
      five:
      - 97
      - 1
      - 0
      - 0
      - 06c16402d1b7
  Q23:
    path: mykernel/fs/fat/inode.c
    version: a039d9803ade
    blob: bd107a4e31a2
    symbol: fat_fill_super
    formal: true
    window:
      lines:
      - 493
      - 495
      byte_range:
      - 12530
      - 12636
      five:
      - 106
      - 3
      - 0
      - 6
      - 9e9c13fe3b90
    definition:
      lines:
      - 409
      - 631
      byte_range:
      - 10258
      - 16649
      five:
      - 6391
      - 222
      - 0
      - 252
      - 36888271a74e
    use: FAT32 分支三个实际赋值
    edges:
    - E11
    contract:
      lines:
      - 143
      - 143
      byte_range:
      - 11297
      - 11398
      five:
      - 101
      - 1
      - 0
      - 0
      - 82d40d79403b
  Q24:
    path: mykernel/include/linux/fs/fat.h
    version: a039d9803ade
    blob: 2e27019fd65d
    symbol: msdos_sb_info
    formal: true
    window:
      lines:
      - 65
      - 68
      byte_range:
      - 2855
      - 3093
      five:
      - 238
      - 4
      - 0
      - 20
      - fbe6390fda24
    definition:
      lines:
      - 64
      - 106
      byte_range:
      - 2823
      - 4607
      five:
      - 1784
      - 43
      - 0
      - 158
      - a3030f2f31d1
    use: 簇字段及两个字节目的类型
    edges:
    - E07
    - E09
    - E10
    contract:
      lines:
      - 144
      - 144
      byte_range:
      - 11398
      - 11509
      five:
      - 111
      - 1
      - 0
      - 0
      - 132e9542d140
  Q25:
    path: mykernel/include/linux/fs/fat.h
    version: a039d9803ade
    blob: 2e27019fd65d
    symbol: msdos_sb_info
    formal: true
    window:
      lines:
      - 69
      - 70
      byte_range:
      - 3093
      - 3183
      five:
      - 90
      - 2
      - 0
      - 9
      - 101f65ccdc23
    definition:
      lines:
      - 64
      - 106
      byte_range:
      - 2823
      - 4607
      five:
      - 1784
      - 43
      - 0
      - 158
      - a3030f2f31d1
    use: 起点与长度目的类型
    edges:
    - E10
    - E11
    contract:
      lines:
      - 145
      - 145
      byte_range:
      - 11509
      - 11606
      five:
      - 97
      - 1
      - 0
      - 0
      - 90f473c42498
  Q26:
    path: mykernel/include/linux/fs/fat.h
    version: a039d9803ade
    blob: 2e27019fd65d
    symbol: msdos_sb_info
    formal: true
    window:
      lines:
      - 75
      - 75
      byte_range:
      - 3385
      - 3458
      five:
      - 73
      - 1
      - 0
      - 5
      - 3853cd333561
    definition:
      lines:
      - 64
      - 106
      byte_range:
      - 2823
      - 4607
      five:
      - 1784
      - 43
      - 0
      - 158
      - a3030f2f31d1
    use: 根簇目的类型
    edges:
    - E10
    - E11
    contract:
      lines:
      - 146
      - 146
      byte_range:
      - 11606
      - 11689
      five:
      - 83
      - 1
      - 0
      - 0
      - 43e715ed43d4
  Q27:
    path: mykernel/include/linux/fs/fs.h
    version: a039d9803ade
    blob: fe527991618b
    symbol: super_block
    formal: true
    window:
      lines:
      - 1338
      - 1338
      byte_range:
      - 42065
      - 42095
      five:
      - 30
      - 1
      - 0
      - 4
      - 56b1af650fba
    definition:
      lines:
      - 1331
      - 1467
      byte_range:
      - 41865
      - 46073
      five:
      - 4208
      - 137
      - 0
      - 381
      - ce8327683e15
    use: s_blocksize 目的类型
    edges:
    - E07
    - E09
    contract:
      lines:
      - 147
      - 147
      byte_range:
      - 11689
      - 11778
      five:
      - 89
      - 1
      - 0
      - 0
      - 3d5937404e16
  Q28:
    path: mykernel/include/uapi/asm-generic/errno-base.h
    version: a039d9803ade
    blob: 8705e60aee51
    symbol: EIO
    formal: true
    window:
      lines:
      - 11
      - 11
      byte_range:
      - 346
      - 379
      five:
      - 33
      - 1
      - 0
      - 6
      - 7d72c1caf060
    definition:
      lines:
      - 11
      - 11
      byte_range:
      - 346
      - 379
      five:
      - 33
      - 1
      - 0
      - 6
      - 7d72c1caf060
    use: 较小路径的整数
    edges:
    - E12
    contract:
      lines:
      - 148
      - 148
      byte_range:
      - 11778
      - 11851
      five:
      - 73
      - 1
      - 0
      - 0
      - 6b690331d958
  Q29:
    path: mykernel/include/uapi/asm-generic/errno-base.h
    version: a039d9803ade
    blob: 8705e60aee51
    symbol: EINVAL
    formal: true
    window:
      lines:
      - 28
      - 28
      byte_range:
      - 1067
      - 1110
      five:
      - 43
      - 1
      - 0
      - 5
      - e4a274862462
    definition:
      lines:
      - 28
      - 28
      byte_range:
      - 1067
      - 1110
      five:
      - 43
      - 1
      - 0
      - 5
      - e4a274862462
    use: helper 的整数
    edges:
    - E06
    - E12
    contract:
      lines:
      - 149
      - 149
      byte_range:
      - 11851
      - 11925
      five:
      - 74
      - 1
      - 0
      - 0
      - cf981023a684
  Q30:
    path: mykernel/fs/fat/inode.c
    version: a039d9803ade
    blob: bd107a4e31a2
    symbol: fat_fill_super
    formal: true
    window:
      lines:
      - 620
      - 623
      byte_range:
      - 16479
      - 16521
      five:
      - 42
      - 4
      - 0
      - 1
      - 5b65d874c4e0
    definition:
      lines:
      - 409
      - 631
      byte_range:
      - 10258
      - 16649
      five:
      - 6391
      - 222
      - 0
      - 252
      - 36888271a74e
    use: 错误标签及 -EINVAL 重设
    edges:
    - E12
    contract:
      lines:
      - 150
      - 150
      byte_range:
      - 11925
      - 12025
      five:
      - 100
      - 1
      - 0
      - 0
      - c330d4dfcdef
  Q31:
    path: mykernel/fs/fat/inode.c
    version: a039d9803ade
    blob: bd107a4e31a2
    symbol: fat_fill_super
    formal: true
    window:
      lines:
      - 628
      - 630
      byte_range:
      - 16597
      - 16648
      five:
      - 51
      - 3
      - 0
      - 3
      - afca1ba876b3
    definition:
      lines:
      - 409
      - 631
      byte_range:
      - 10258
      - 16649
      five:
      - 6391
      - 222
      - 0
      - 252
      - 36888271a74e
    use: 清理与返回表达式，成功路本题截在分支末
    edges:
    - E12
    contract:
      lines:
      - 151
      - 151
      byte_range:
      - 12025
      - 12152
      five:
      - 127
      - 1
      - 0
      - 0
      - e8ad8df05b65
  O01:
    path: mykernel/include/uapi/linux/msdos_fs.h
    version: a039d9803ade
    blob: bab4f2fcbc97
    symbol: fat_boot_sector_s
    formal: false
    window:
      lines:
      - 159
      - 160
      byte_range:
      - 5815
      - 5865
      five:
      - 50
      - 2
      - 0
      - 3
      - 8b2d28501064
    definition:
      lines:
      - 107
      - 160
      byte_range:
      - 3767
      - 5865
      five:
      - 2098
      - 54
      - 0
      - 315
      - 7e296da04f17
    use: 打包声明，纸面给定坐标；ABI 未取
    edges:
    - E02
    contract:
      lines:
      - 152
      - 152
      byte_range:
      - 12152
      - 12271
      five:
      - 119
      - 1
      - 0
      - 0
      - 8f360ce5bc72
  O02:
    path: mykernel/fs/fat/inode.c
    version: a039d9803ade
    blob: bd107a4e31a2
    symbol: fat_read_bpb
    formal: false
    window:
      lines:
      - 366
      - 367
      byte_range:
      - 9247
      - 9338
      five:
      - 91
      - 2
      - 0
      - 6
      - bd092929cec3
    definition:
      lines:
      - 350
      - 404
      byte_range:
      - 8776
      - 10209
      five:
      - 1433
      - 55
      - 0
      - 73
      - 89e9c562615a
    use: 源同时有 FAT16 state/卷号读取，本题不取作返回实参
    edges: []
    contract:
      lines:
      - 153
      - 153
      byte_range:
      - 12271
      - 12410
      five:
      - 139
      - 1
      - 0
      - 0
      - b644c829e229
  O03:
    path: mykernel/fs/fat/inode.c
    version: a039d9803ade
    blob: bd107a4e31a2
    symbol: fat_read_bpb
    formal: false
    window:
      lines:
      - 371
      - 373
      byte_range:
      - 9428
      - 9567
      five:
      - 139
      - 3
      - 0
      - 8
      - 9f4d181f67da
    definition:
      lines:
      - 350
      - 404
      byte_range:
      - 8776
      - 10209
      five:
      - 1433
      - 55
      - 0
      - 73
      - 89e9c562615a
    use: 余下 BPB 赋值，不作为几何输入
    edges: []
    contract:
      lines:
      - 154
      - 154
      byte_range:
      - 12410
      - 12524
      five:
      - 114
      - 1
      - 0
      - 0
      - 395a2e69007c
  O04:
    path: mykernel/fs/fat/inode.c
    version: a039d9803ade
    blob: bd107a4e31a2
    symbol: fat_read_bpb
    formal: false
    window:
      lines:
      - 386
      - 387
      byte_range:
      - 9846
      - 9897
      five:
      - 51
      - 2
      - 0
      - 3
      - cce45f477bc2
    definition:
      lines:
      - 350
      - 404
      byte_range:
      - 8776
      - 10209
      five:
      - 1433
      - 55
      - 0
      - 73
      - 89e9c562615a
    use: 介质条件是行注释
    edges: []
    contract:
      lines:
      - 155
      - 155
      byte_range:
      - 12524
      - 12620
      five:
      - 96
      - 1
      - 0
      - 0
      - 37eee8040d4e
  O05:
    path: mykernel/fs/fat/inode.c
    version: a039d9803ade
    blob: bd107a4e31a2
    symbol: fat_read_bpb
    formal: false
    window:
      lines:
      - 389
      - 392
      byte_range:
      - 9898
      - 10040
      five:
      - 142
      - 4
      - 0
      - 5
      - 504440297a9c
    definition:
      lines:
      - 350
      - 404
      byte_range:
      - 8776
      - 10209
      five:
      - 1433
      - 55
      - 0
      - 73
      - 89e9c562615a
    use: 扇区范围/幂次条件为行注释
    edges: []
    contract:
      lines:
      - 156
      - 156
      byte_range:
      - 12620
      - 12730
      five:
      - 110
      - 1
      - 0
      - 0
      - d6d6d07f42b3
  O06:
    path: mykernel/fs/fat/inode.c
    version: a039d9803ade
    blob: bd107a4e31a2
    symbol: fat_read_bpb
    formal: false
    window:
      lines:
      - 394
      - 395
      byte_range:
      - 10041
      - 10103
      five:
      - 62
      - 2
      - 0
      - 3
      - 23557ae8aea5
    definition:
      lines:
      - 350
      - 404
      byte_range:
      - 8776
      - 10209
      five:
      - 1433
      - 55
      - 0
      - 73
      - 89e9c562615a
    use: 每簇幂次检查为行注释
    edges: []
    contract:
      lines:
      - 157
      - 157
      byte_range:
      - 12730
      - 12832
      five:
      - 102
      - 1
      - 0
      - 0
      - 54233055ac0a
  O07:
    path: mykernel/fs/fat/inode.c
    version: a039d9803ade
    blob: bd107a4e31a2
    symbol: fat_fill_super
    formal: false
    window:
      lines:
      - 463
      - 467
      byte_range:
      - 11653
      - 11813
      five:
      - 160
      - 5
      - 0
      - 8
      - c4eaf47820a6
    definition:
      lines:
      - 409
      - 631
      byte_range:
      - 10258
      - 16649
      five:
      - 6391
      - 222
      - 0
      - 252
      - 36888271a74e
    use: 较大扇区的调整逻辑为注释；续至 L474
    edges:
    - E07
    - E09
    contract:
      lines:
      - 158
      - 158
      byte_range:
      - 12832
      - 12956
      five:
      - 124
      - 1
      - 0
      - 0
      - bc3cdd4eaf67
  O08:
    path: mykernel/arch/x86_64/insns/bitops_arch.h
    version: a039d9803ade
    blob: 87ae81db82d1
    symbol: ffs
    formal: false
    window:
      lines:
      - 166
      - 168
      byte_range:
      - 4426
      - 4586
      five:
      - 160
      - 3
      - 0
      - 6
      - 7b829d99881d
    definition:
      lines:
      - 170
      - 191
      byte_range:
      - 4592
      - 5136
      five:
      - 544
      - 22
      - 0
      - 69
      - bde77e6e4e21
    use: 注释对非零最低置位的一基语义
    edges:
    - E09
    contract:
      lines:
      - 159
      - 159
      byte_range:
      - 12956
      - 13058
      five:
      - 102
      - 1
      - 0
      - 0
      - 4be04d29bfd2
  O09:
    path: mykernel/arch/x86_64/insns/bitops_arch.h
    version: a039d9803ade
    blob: 87ae81db82d1
    symbol: ffs
    formal: false
    window:
      lines:
      - 170
      - 173
      byte_range:
      - 4592
      - 4654
      five:
      - 62
      - 4
      - 0
      - 9
      - 6588bce6a1ef
    definition:
      lines:
      - 170
      - 191
      byte_range:
      - 4592
      - 5136
      five:
      - 544
      - 22
      - 0
      - 69
      - bde77e6e4e21
    use: 函数形参及局部 int；所用正整数可表示
    edges:
    - E09
    contract:
      lines:
      - 160
      - 160
      byte_range:
      - 13058
      - 13169
      five:
      - 111
      - 1
      - 0
      - 0
      - b4b0fdc76b97
  O10:
    path: mykernel/arch/x86_64/insns/bitops_arch.h
    version: a039d9803ade
    blob: 87ae81db82d1
    symbol: ffs
    formal: false
    window:
      lines:
      - 184
      - 188
      byte_range:
      - 5032
      - 5114
      five:
      - 82
      - 5
      - 0
      - 28
      - c67d6b7903d3
    definition:
      lines:
      - 170
      - 191
      byte_range:
      - 4592
      - 5136
      five:
      - 544
      - 22
      - 0
      - 69
      - bde77e6e4e21
    use: 内联汇编文本；实际选体与机器结果另证
    edges:
    - E09
    contract:
      lines:
      - 161
      - 161
      byte_range:
      - 13169
      - 13283
      five:
      - 114
      - 1
      - 0
      - 0
      - 14852eb290a7
  O11:
    path: mykernel/arch/x86_64/insns/bitops_arch.h
    version: a039d9803ade
    blob: 87ae81db82d1
    symbol: ffs
    formal: false
    window:
      lines:
      - 190
      - 190
      byte_range:
      - 5115
      - 5132
      five:
      - 17
      - 1
      - 0
      - 3
      - e11a0682b521
    definition:
      lines:
      - 170
      - 191
      byte_range:
      - 4592
      - 5136
      five:
      - 544
      - 22
      - 0
      - 69
      - bde77e6e4e21
    use: 一次加一返回
    edges:
    - E09
    contract:
      lines:
      - 162
      - 162
      byte_range:
      - 13283
      - 13354
      five:
      - 71
      - 1
      - 0
      - 0
      - 42dfe1e4ec14
  O12:
    path: mykernel/fs/fat/inode.c
    version: a039d9803ade
    blob: bd107a4e31a2
    symbol: fat_fill_super
    formal: false
    window:
      lines:
      - 515
      - 515
      byte_range:
      - 13185
      - 13188
      five:
      - 3
      - 1
      - 0
      - 1
      - 67cda82da606
    definition:
      lines:
      - 409
      - 631
      byte_range:
      - 10258
      - 16649
      five:
      - 6391
      - 222
      - 0
      - 252
      - 36888271a74e
    use: FAT32 条件块的右界
    edges:
    - E11
    - E12
    contract:
      lines:
      - 163
      - 163
      byte_range:
      - 13354
      - 13444
      five:
      - 90
      - 1
      - 0
      - 0
      - 2e33606b9962
  O13:
    path: mykernel/fs/fat/inode.c
    version: a039d9803ade
    blob: bd107a4e31a2
    symbol: fat_fill_super
    formal: false
    window:
      lines:
      - 540
      - 541
      byte_range:
      - 14038
      - 14123
      five:
      - 85
      - 2
      - 0
      - 3
      - afac35d40000
    definition:
      lines:
      - 409
      - 631
      byte_range:
      - 10258
      - 16649
      five:
      - 6391
      - 222
      - 0
      - 252
      - 36888271a74e
    use: 12/16 位判定为注释
    edges:
    - E11
    contract:
      lines:
      - 164
      - 164
      byte_range:
      - 13444
      - 13538
      five:
      - 94
      - 1
      - 0
      - 0
      - 4c81618683e0
  O14:
    path: mykernel/fs/fat/inode.c
    version: a039d9803ade
    blob: bd107a4e31a2
    symbol: fat_fill_super
    formal: false
    window:
      lines:
      - 600
      - 603
      byte_range:
      - 16030
      - 16131
      five:
      - 101
      - 4
      - 0
      - 5
      - 41aeeaf467f2
    definition:
      lines:
      - 409
      - 631
      byte_range:
      - 10258
      - 16649
      five:
      - 6391
      - 222
      - 0
      - 252
      - 36888271a74e
    use: 后继 inode 入口，几何路在它之前截断
    edges:
    - E12
    contract:
      lines:
      - 165
      - 165
      byte_range:
      - 13538
      - 13658
      five:
      - 120
      - 1
      - 0
      - 0
      - c557383baf92
---
# FAT 引导参数与几何消费

保留扇区、表份数、两种表长依序决定 `fat_read_bpb`。调用者先保存 BPB 的逻辑扇区字节和簇扇区数，再以已有的 512 字节块计算簇大小。短表长非零时保留初始表长、位宽 0 和根 0。短表长为零且长表长非零时才写入 FAT32 的三个字段。

C06 的保留扇区数为 0。R 从 BPB 副本进入首守卫，F、X、Y 的复制已发生，后两个守卫停在未访。helper 以 `int` 返回 −22，调用者经 `out_invalid` 重设 `long error` 为 −22，再经 `out_fail` 返回 `int`。C09 另有 helper=0、L=256、S=8，较小逻辑扇区使调用者沿 `out_fail` 返回 −5。

C02 的 L=4096 字节，`sb->s_blocksize` 为 512 字节，S=8 扇区每簇，乘积为 4096 字节每簇。`ffs` 的纸面返回为13，保存位索引为12。长表长 1024 扇区每份、起点32扇区、根簇5、位宽32。C11 的 3072 字节等于 1024 乘3，掩码得到 1024，反复除2十次得到3，最低置位的零基序为10。

`AT_BRANCH_END` 截在 `fat_fill_super` 第515行。后续 inode、挂载、产品运行和实际 ABI 仍待证。`null` 代表停点无输出，布尔 `false` 与整数 0 均为已取得值。C14、C15、C18 的取数止于纸面首缺偏移，尚未进入 C 守卫。

| 案 | 视图 | L/S/R/F/X/Y/Z | E03/E04/E05 值 | E06 | E08 | E09 的四量 | E11 的五量 | 分类终点 | 本侧有效格 | A/B 终格 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| C01 | V0 | [512,8,32,2,0,1024,5] | [true,true,true] | 0 | true | [4096,13,12,12] | [2,32,32,1024,5] | ["AT_BRANCH_END",512,512,8,4096,12,2,32,32,1024,5] | 12 | 2136/2348 |
| C02 | V0 | [4096,8,32,2,0,1024,5] | [true,true,true] | 0 | true | [4096,13,12,12] | [2,32,32,1024,5] | ["AT_BRANCH_END",4096,512,8,4096,12,2,32,32,1024,5] | 12 | 2149/2349 |
| C03 | V0 | [1024,4,32,2,0,1024,5] | [true,true,true] | 0 | true | [2048,12,11,11] | [2,32,32,1024,5] | ["AT_BRANCH_END",1024,512,4,2048,11,2,32,32,1024,5] | 12 | 2162/2350 |
| C04 | V0 | [512,8,32,2,7,0,5] | [true,true,true] | 0 | true | [4096,13,12,12] | [2,0,32,7,0] | ["AT_BRANCH_END",512,512,8,4096,12,2,0,32,7,0] | 12 | 2175/2351 |
| C05 | V0 | [512,8,32,2,7,50,9] | [true,true,true] | 0 | true | [4096,13,12,12] | [2,0,32,7,0] | ["AT_BRANCH_END",512,512,8,4096,12,2,0,32,7,0] | 12 | 2188/2352 |
| C06 | V0 | [512,8,0,0,0,0,5] | [false,null,null] | -22 | null | null | null | ["OUT_INVALID",-22] | 5 | 2201/2353 |
| C07 | V0 | [512,8,32,0,0,0,5] | [true,false,null] | -22 | null | null | null | ["OUT_INVALID",-22] | 6 | 2214/2354 |
| C08 | V0 | [512,8,32,2,0,0,5] | [true,true,false] | -22 | null | null | null | ["OUT_INVALID",-22] | 7 | 2227/2355 |
| C09 | V0 | [256,8,32,2,0,1024,5] | [true,true,true] | 0 | false | null | null | ["OUT_FAIL",-5] | 9 | 2240/2356 |
| C10 | V0 | [512,3,32,2,0,1024,5] | [true,true,true] | 0 | true | [1536,10,9,9] | [2,32,32,1024,5] | ["AT_BRANCH_END",512,512,3,1536,9,2,32,32,1024,5] | 12 | 2253/2357 |
| C11 | V0 | [512,6,32,2,0,1024,5] | [true,true,true] | 0 | true | [3072,11,10,10] | [2,32,32,1024,5] | ["AT_BRANCH_END",512,512,6,3072,10,2,32,32,1024,5] | 12 | 2266/2358 |
| C12 | V0 | [512,128,32,2,0,1024,5] | [true,true,true] | 0 | true | [65536,17,16,16] | [2,32,32,1024,5] | ["AT_BRANCH_END",512,512,128,65536,16,2,32,32,1024,5] | 12 | 2279/2359 |
| C13 | V0 | [512,8,32,1,0,70000,65539] | [true,true,true] | 0 | true | [4096,13,12,12] | [1,32,32,70000,65539] | ["AT_BRANCH_END",512,512,8,4096,12,1,32,32,70000,65539] | 12 | 2292/2360 |
| C14 | V0 | null | [null,null,null] | null | null | null | null | ["V0","Y",39] | 1 | 2305/2361 |
| C15 | V0 | null | [null,null,null] | null | null | null | null | ["V0","R",14] | 1 | 2318/2362 |
| C16 | V0 | [768,1,32,2,17,1024,5] | [true,true,true] | 0 | true | [512,10,9,9] | [2,0,32,17,0] | ["AT_BRANCH_END",768,512,1,512,9,2,0,32,17,0] | 12 | 2331/2363 |
| C17 | V1 | [2048,2,9,1,21,1,17] | [true,true,true] | 0 | true | [1024,11,10,10] | [1,0,9,21,0] | ["AT_BRANCH_END",2048,512,2,1024,10,1,0,9,21,0] | 12 | 2344/2364 |
| C18 | V1 | null | [null,null,null] | null | null | null | null | ["V1","Z",47] | 1 | 2357/2365 |

## 类型与备读

`fat_read_bpb` 的整型比较先按 C 的整数提升。R、F、X 的零比较是 `int`。Y 的比较按 `unsigned int`。`&&` 的表达式类型为 `int`，表中的 bool 是观察结果。E07 保存的 S 扩到 `unsigned short`，比较 L 时提升到 `unsigned long`。E09 乘积以 `unsigned long` 算，写入 `unsigned int`，再在范围内转 `int` 传入 `ffs`。位次差是 `int`，保存为 `unsigned short`。

C05 的 X=7、Y=50、Z=9 均已由 E02 取得。E05 的右项和 E11 的右项均未访，短表的 7、位宽 0 与根 0 保留。C18 取所选 V1 的 Z 低三字节后停在 47。另一视图保有完整默认字段。

两图各为216/162/54/162。指定 C02、C06、C11、C18 各为48/30/18/30。次序为格数、有型结果、空格、结果事件。首次待证门及三项补正的前后状态见延期件。

~~~yaml
T_all_case_positions:
  "C01": {"meaning":"默认长表，helper=0，检查点保留 1024、根5。","counts":[12,12,0,12],"output":["V0",[512,8,32,2,0,1024,5],true,true,true,0,[512,8,512],true,[4096,13,12,12],[2,0,32,0,0],[2,32,32,1024,5],["AT_BRANCH_END",512,512,8,4096,12,2,32,32,1024,5]],"terminal_first_cause":null,"definitions":{"A":{"E01":{"lines":[2111,2111],"byte_range":[37569,37780],"five":[211,1,0,0,"1f19fb6395d6"]},"E02":{"lines":[2112,2112],"byte_range":[37780,38266],"five":[486,1,0,0,"470fd736b1f2"]},"E03":{"lines":[2113,2113],"byte_range":[38266,38497],"five":[231,1,0,0,"375fb25f6020"]},"E04":{"lines":[2114,2114],"byte_range":[38497,38756],"five":[259,1,0,0,"da1783ba427b"]},"E05":{"lines":[2115,2115],"byte_range":[38756,39021],"five":[265,1,0,0,"0e314e1fe2af"]},"E06":{"lines":[2116,2116],"byte_range":[39021,39322],"five":[301,1,0,0,"0608e171e5aa"]},"E07":{"lines":[2117,2117],"byte_range":[39322,39739],"five":[417,1,0,0,"64e119a035c4"]},"E08":{"lines":[2118,2118],"byte_range":[39739,40010],"five":[271,1,0,0,"7d774274d51b"]},"E09":{"lines":[2119,2119],"byte_range":[40010,40497],"five":[487,1,0,0,"f5fb005ade78"]},"E10":{"lines":[2120,2120],"byte_range":[40497,40966],"five":[469,1,0,0,"da9022208400"]},"E11":{"lines":[2121,2121],"byte_range":[40966,41451],"five":[485,1,0,0,"382c6da0627d"]},"E12":{"lines":[2122,2122],"byte_range":[41451,41810],"five":[359,1,0,0,"586cc5120b8e"]}},"B":{"E01":{"lines":[2116,2116],"byte_range":[37804,38063],"five":[259,1,0,0,"f758036ea976"]},"E02":{"lines":[2137,2137],"byte_range":[48303,48901],"five":[598,1,0,0,"d3d2f6ee9ce7"]},"E03":{"lines":[2158,2158],"byte_range":[105573,105856],"five":[283,1,0,0,"5234299945bf"]},"E04":{"lines":[2179,2179],"byte_range":[119888,120201],"five":[313,1,0,0,"46e850661941"]},"E05":{"lines":[2200,2200],"byte_range":[137518,137839],"five":[321,1,0,0,"1045570f0ec9"]},"E06":{"lines":[2221,2221],"byte_range":[159614,159981],"five":[367,1,0,0,"05e8bb69cef5"]},"E07":{"lines":[2242,2242],"byte_range":[180301,180798],"five":[497,1,0,0,"c5bfe868f2c1"]},"E08":{"lines":[2263,2263],"byte_range":[205868,206193],"five":[325,1,0,0,"2744019e3a38"]},"E09":{"lines":[2284,2284],"byte_range":[225126,225705],"five":[579,1,0,0,"c40dc9ebdabc"]},"E10":{"lines":[2305,2305],"byte_range":[250172,250733],"five":[561,1,0,0,"daba4a48db6b"]},"E11":{"lines":[2326,2326],"byte_range":[276932,277513],"five":[581,1,0,0,"a7ba8f14ff32"]},"E12":{"lines":[2347,2347],"byte_range":[308746,309179],"five":[433,1,0,0,"7c9f1566fdfc"]}}},"actual_uses":{"A":{"E01":{"line":2125,"byte_range":[42187,42191],"five":[4,0,0,0,"6de76db082a2"],"raw":"\"V0\"","inner":"\"V0\"","type":"str","value":"V0"},"E02":{"line":2126,"byte_range":[44613,44634],"five":[21,0,0,0,"c779fa7249a7"],"raw":"[512,8,32,2,0,1024,5]","inner":"[512,8,32,2,0,1024,5]","type":"list","value":[512,8,32,2,0,1024,5]},"E03":{"line":2127,"byte_range":[45403,45407],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E04":{"line":2128,"byte_range":[46160,46164],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E05":{"line":2129,"byte_range":[47117,47121],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E06":{"line":2130,"byte_range":[48009,48010],"five":[1,0,0,0,"5feceb66ffc8"],"raw":"0","inner":"0","type":"int","value":0},"E07":{"line":2131,"byte_range":[49041,49052],"five":[11,0,0,0,"6cb9b09541b6"],"raw":"[512,8,512]","inner":"[512,8,512]","type":"list","value":[512,8,512]},"E08":{"line":2132,"byte_range":[49964,49968],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E09":{"line":2133,"byte_range":[50992,51007],"five":[15,0,0,0,"e1782982dce8"],"raw":"[4096,13,12,12]","inner":"[4096,13,12,12]","type":"list","value":[4096,13,12,12]},"E10":{"line":2134,"byte_range":[52231,52243],"five":[12,0,0,0,"27735d854bd0"],"raw":"[2,0,32,0,0]","inner":"[2,0,32,0,0]","type":"list","value":[2,0,32,0,0]},"E11":{"line":2135,"byte_range":[53693,53709],"five":[16,0,0,0,"782a60d5b5a1"],"raw":"[2,32,32,1024,5]","inner":"[2,32,32,1024,5]","type":"list","value":[2,32,32,1024,5]},"E12":{"line":2136,"byte_range":[55068,55118],"five":[50,0,0,0,"35f392a3d46b"],"raw":"[\"AT_BRANCH_END\",512,512,8,4096,12,2,32,32,1024,5]","inner":"[\"AT_BRANCH_END\",512,512,8,4096,12,2,32,32,1024,5]","type":"list","value":["AT_BRANCH_END",512,512,8,4096,12,2,32,32,1024,5]}},"B":{"E01":{"line":2117,"byte_range":[38504,38510],"five":[6,0,0,0,"8c3b403959a3"],"raw":"\\\"V0\\\"","inner":"\"V0\"","type":"str","value":"V0"},"E02":{"line":2138,"byte_range":[51748,51769],"five":[21,0,0,0,"c779fa7249a7"],"raw":"[512,8,32,2,0,1024,5]","inner":"[512,8,32,2,0,1024,5]","type":"list","value":[512,8,32,2,0,1024,5]},"E03":{"line":2159,"byte_range":[106473,106477],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E04":{"line":2180,"byte_range":[120996,121000],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E05":{"line":2201,"byte_range":[138875,138879],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E06":{"line":2222,"byte_range":[160936,160937],"five":[1,0,0,0,"5feceb66ffc8"],"raw":"0","inner":"0","type":"int","value":0},"E07":{"line":2243,"byte_range":[181921,181932],"five":[11,0,0,0,"6cb9b09541b6"],"raw":"[512,8,512]","inner":"[512,8,512]","type":"list","value":[512,8,512]},"E08":{"line":2264,"byte_range":[207064,207068],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E09":{"line":2285,"byte_range":[226854,226869],"five":[15,0,0,0,"e1782982dce8"],"raw":"[4096,13,12,12]","inner":"[4096,13,12,12]","type":"list","value":[4096,13,12,12]},"E10":{"line":2306,"byte_range":[251953,251965],"five":[12,0,0,0,"27735d854bd0"],"raw":"[2,0,32,0,0]","inner":"[2,0,32,0,0]","type":"list","value":[2,0,32,0,0]},"E11":{"line":2327,"byte_range":[279017,279033],"five":[16,0,0,0,"782a60d5b5a1"],"raw":"[2,32,32,1024,5]","inner":"[2,32,32,1024,5]","type":"list","value":[2,32,32,1024,5]},"E12":{"line":2348,"byte_range":[310574,310626],"five":[52,0,0,0,"151695700450"],"raw":"[\\\"AT_BRANCH_END\\\",512,512,8,4096,12,2,32,32,1024,5]","inner":"[\"AT_BRANCH_END\",512,512,8,4096,12,2,32,32,1024,5]","type":"list","value":["AT_BRANCH_END",512,512,8,4096,12,2,32,32,1024,5]}}}}
  "C02": {"meaning":"L 与簇字节恰好同为4096，两者由不同量得到。","counts":[12,12,0,12],"output":["V0",[4096,8,32,2,0,1024,5],true,true,true,0,[4096,8,512],true,[4096,13,12,12],[2,0,32,0,0],[2,32,32,1024,5],["AT_BRANCH_END",4096,512,8,4096,12,2,32,32,1024,5]],"terminal_first_cause":null,"definitions":{"A":{"E01":{"lines":[2111,2111],"byte_range":[37569,37780],"five":[211,1,0,0,"1f19fb6395d6"]},"E02":{"lines":[2112,2112],"byte_range":[37780,38266],"five":[486,1,0,0,"470fd736b1f2"]},"E03":{"lines":[2113,2113],"byte_range":[38266,38497],"five":[231,1,0,0,"375fb25f6020"]},"E04":{"lines":[2114,2114],"byte_range":[38497,38756],"five":[259,1,0,0,"da1783ba427b"]},"E05":{"lines":[2115,2115],"byte_range":[38756,39021],"five":[265,1,0,0,"0e314e1fe2af"]},"E06":{"lines":[2116,2116],"byte_range":[39021,39322],"five":[301,1,0,0,"0608e171e5aa"]},"E07":{"lines":[2117,2117],"byte_range":[39322,39739],"five":[417,1,0,0,"64e119a035c4"]},"E08":{"lines":[2118,2118],"byte_range":[39739,40010],"five":[271,1,0,0,"7d774274d51b"]},"E09":{"lines":[2119,2119],"byte_range":[40010,40497],"five":[487,1,0,0,"f5fb005ade78"]},"E10":{"lines":[2120,2120],"byte_range":[40497,40966],"five":[469,1,0,0,"da9022208400"]},"E11":{"lines":[2121,2121],"byte_range":[40966,41451],"five":[485,1,0,0,"382c6da0627d"]},"E12":{"lines":[2122,2122],"byte_range":[41451,41810],"five":[359,1,0,0,"586cc5120b8e"]}},"B":{"E01":{"lines":[2116,2116],"byte_range":[37804,38063],"five":[259,1,0,0,"f758036ea976"]},"E02":{"lines":[2137,2137],"byte_range":[48303,48901],"five":[598,1,0,0,"d3d2f6ee9ce7"]},"E03":{"lines":[2158,2158],"byte_range":[105573,105856],"five":[283,1,0,0,"5234299945bf"]},"E04":{"lines":[2179,2179],"byte_range":[119888,120201],"five":[313,1,0,0,"46e850661941"]},"E05":{"lines":[2200,2200],"byte_range":[137518,137839],"five":[321,1,0,0,"1045570f0ec9"]},"E06":{"lines":[2221,2221],"byte_range":[159614,159981],"five":[367,1,0,0,"05e8bb69cef5"]},"E07":{"lines":[2242,2242],"byte_range":[180301,180798],"five":[497,1,0,0,"c5bfe868f2c1"]},"E08":{"lines":[2263,2263],"byte_range":[205868,206193],"five":[325,1,0,0,"2744019e3a38"]},"E09":{"lines":[2284,2284],"byte_range":[225126,225705],"five":[579,1,0,0,"c40dc9ebdabc"]},"E10":{"lines":[2305,2305],"byte_range":[250172,250733],"five":[561,1,0,0,"daba4a48db6b"]},"E11":{"lines":[2326,2326],"byte_range":[276932,277513],"five":[581,1,0,0,"a7ba8f14ff32"]},"E12":{"lines":[2347,2347],"byte_range":[308746,309179],"five":[433,1,0,0,"7c9f1566fdfc"]}}},"actual_uses":{"A":{"E01":{"line":2138,"byte_range":[55909,55913],"five":[4,0,0,0,"6de76db082a2"],"raw":"\"V0\"","inner":"\"V0\"","type":"str","value":"V0"},"E02":{"line":2139,"byte_range":[58339,58361],"five":[22,0,0,0,"2c0517b19414"],"raw":"[4096,8,32,2,0,1024,5]","inner":"[4096,8,32,2,0,1024,5]","type":"list","value":[4096,8,32,2,0,1024,5]},"E03":{"line":2140,"byte_range":[59131,59135],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E04":{"line":2141,"byte_range":[59888,59892],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E05":{"line":2142,"byte_range":[60845,60849],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E06":{"line":2143,"byte_range":[61737,61738],"five":[1,0,0,0,"5feceb66ffc8"],"raw":"0","inner":"0","type":"int","value":0},"E07":{"line":2144,"byte_range":[62771,62783],"five":[12,0,0,0,"fc4188fa5084"],"raw":"[4096,8,512]","inner":"[4096,8,512]","type":"list","value":[4096,8,512]},"E08":{"line":2145,"byte_range":[63697,63701],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E09":{"line":2146,"byte_range":[64725,64740],"five":[15,0,0,0,"e1782982dce8"],"raw":"[4096,13,12,12]","inner":"[4096,13,12,12]","type":"list","value":[4096,13,12,12]},"E10":{"line":2147,"byte_range":[65964,65976],"five":[12,0,0,0,"27735d854bd0"],"raw":"[2,0,32,0,0]","inner":"[2,0,32,0,0]","type":"list","value":[2,0,32,0,0]},"E11":{"line":2148,"byte_range":[67426,67442],"five":[16,0,0,0,"782a60d5b5a1"],"raw":"[2,32,32,1024,5]","inner":"[2,32,32,1024,5]","type":"list","value":[2,32,32,1024,5]},"E12":{"line":2149,"byte_range":[68802,68853],"five":[51,0,0,0,"baca2ebfc726"],"raw":"[\"AT_BRANCH_END\",4096,512,8,4096,12,2,32,32,1024,5]","inner":"[\"AT_BRANCH_END\",4096,512,8,4096,12,2,32,32,1024,5]","type":"list","value":["AT_BRANCH_END",4096,512,8,4096,12,2,32,32,1024,5]}},"B":{"E01":{"line":2118,"byte_range":[39071,39077],"five":[6,0,0,0,"8c3b403959a3"],"raw":"\\\"V0\\\"","inner":"\"V0\"","type":"str","value":"V0"},"E02":{"line":2139,"byte_range":[54932,54954],"five":[22,0,0,0,"2c0517b19414"],"raw":"[4096,8,32,2,0,1024,5]","inner":"[4096,8,32,2,0,1024,5]","type":"list","value":[4096,8,32,2,0,1024,5]},"E03":{"line":2160,"byte_range":[107220,107224],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E04":{"line":2181,"byte_range":[121921,121925],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E05":{"line":2202,"byte_range":[140041,140045],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E06":{"line":2223,"byte_range":[162015,162016],"five":[1,0,0,0,"5feceb66ffc8"],"raw":"0","inner":"0","type":"int","value":0},"E07":{"line":2244,"byte_range":[183274,183286],"five":[12,0,0,0,"fc4188fa5084"],"raw":"[4096,8,512]","inner":"[4096,8,512]","type":"list","value":[4096,8,512]},"E08":{"line":2265,"byte_range":[208066,208070],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E09":{"line":2286,"byte_range":[228272,228287],"five":[15,0,0,0,"e1782982dce8"],"raw":"[4096,13,12,12]","inner":"[4096,13,12,12]","type":"list","value":[4096,13,12,12]},"E10":{"line":2307,"byte_range":[253426,253438],"five":[12,0,0,0,"27735d854bd0"],"raw":"[2,0,32,0,0]","inner":"[2,0,32,0,0]","type":"list","value":[2,0,32,0,0]},"E11":{"line":2328,"byte_range":[280782,280798],"five":[16,0,0,0,"782a60d5b5a1"],"raw":"[2,32,32,1024,5]","inner":"[2,32,32,1024,5]","type":"list","value":[2,32,32,1024,5]},"E12":{"line":2349,"byte_range":[312507,312560],"five":[53,0,0,0,"d8464ccb0146"],"raw":"[\\\"AT_BRANCH_END\\\",4096,512,8,4096,12,2,32,32,1024,5]","inner":"[\"AT_BRANCH_END\",4096,512,8,4096,12,2,32,32,1024,5]","type":"list","value":["AT_BRANCH_END",4096,512,8,4096,12,2,32,32,1024,5]}}}}
  "C03": {"meaning":"1024 的逻辑扇区和 512 的块字节分别保存。","counts":[12,12,0,12],"output":["V0",[1024,4,32,2,0,1024,5],true,true,true,0,[1024,4,512],true,[2048,12,11,11],[2,0,32,0,0],[2,32,32,1024,5],["AT_BRANCH_END",1024,512,4,2048,11,2,32,32,1024,5]],"terminal_first_cause":null,"definitions":{"A":{"E01":{"lines":[2111,2111],"byte_range":[37569,37780],"five":[211,1,0,0,"1f19fb6395d6"]},"E02":{"lines":[2112,2112],"byte_range":[37780,38266],"five":[486,1,0,0,"470fd736b1f2"]},"E03":{"lines":[2113,2113],"byte_range":[38266,38497],"five":[231,1,0,0,"375fb25f6020"]},"E04":{"lines":[2114,2114],"byte_range":[38497,38756],"five":[259,1,0,0,"da1783ba427b"]},"E05":{"lines":[2115,2115],"byte_range":[38756,39021],"five":[265,1,0,0,"0e314e1fe2af"]},"E06":{"lines":[2116,2116],"byte_range":[39021,39322],"five":[301,1,0,0,"0608e171e5aa"]},"E07":{"lines":[2117,2117],"byte_range":[39322,39739],"five":[417,1,0,0,"64e119a035c4"]},"E08":{"lines":[2118,2118],"byte_range":[39739,40010],"five":[271,1,0,0,"7d774274d51b"]},"E09":{"lines":[2119,2119],"byte_range":[40010,40497],"five":[487,1,0,0,"f5fb005ade78"]},"E10":{"lines":[2120,2120],"byte_range":[40497,40966],"five":[469,1,0,0,"da9022208400"]},"E11":{"lines":[2121,2121],"byte_range":[40966,41451],"five":[485,1,0,0,"382c6da0627d"]},"E12":{"lines":[2122,2122],"byte_range":[41451,41810],"five":[359,1,0,0,"586cc5120b8e"]}},"B":{"E01":{"lines":[2116,2116],"byte_range":[37804,38063],"five":[259,1,0,0,"f758036ea976"]},"E02":{"lines":[2137,2137],"byte_range":[48303,48901],"five":[598,1,0,0,"d3d2f6ee9ce7"]},"E03":{"lines":[2158,2158],"byte_range":[105573,105856],"five":[283,1,0,0,"5234299945bf"]},"E04":{"lines":[2179,2179],"byte_range":[119888,120201],"five":[313,1,0,0,"46e850661941"]},"E05":{"lines":[2200,2200],"byte_range":[137518,137839],"five":[321,1,0,0,"1045570f0ec9"]},"E06":{"lines":[2221,2221],"byte_range":[159614,159981],"five":[367,1,0,0,"05e8bb69cef5"]},"E07":{"lines":[2242,2242],"byte_range":[180301,180798],"five":[497,1,0,0,"c5bfe868f2c1"]},"E08":{"lines":[2263,2263],"byte_range":[205868,206193],"five":[325,1,0,0,"2744019e3a38"]},"E09":{"lines":[2284,2284],"byte_range":[225126,225705],"five":[579,1,0,0,"c40dc9ebdabc"]},"E10":{"lines":[2305,2305],"byte_range":[250172,250733],"five":[561,1,0,0,"daba4a48db6b"]},"E11":{"lines":[2326,2326],"byte_range":[276932,277513],"five":[581,1,0,0,"a7ba8f14ff32"]},"E12":{"lines":[2347,2347],"byte_range":[308746,309179],"five":[433,1,0,0,"7c9f1566fdfc"]}}},"actual_uses":{"A":{"E01":{"line":2151,"byte_range":[69645,69649],"five":[4,0,0,0,"6de76db082a2"],"raw":"\"V0\"","inner":"\"V0\"","type":"str","value":"V0"},"E02":{"line":2152,"byte_range":[72073,72095],"five":[22,0,0,0,"396f1f0bfa9d"],"raw":"[1024,4,32,2,0,1024,5]","inner":"[1024,4,32,2,0,1024,5]","type":"list","value":[1024,4,32,2,0,1024,5]},"E03":{"line":2153,"byte_range":[72865,72869],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E04":{"line":2154,"byte_range":[73622,73626],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E05":{"line":2155,"byte_range":[74579,74583],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E06":{"line":2156,"byte_range":[75471,75472],"five":[1,0,0,0,"5feceb66ffc8"],"raw":"0","inner":"0","type":"int","value":0},"E07":{"line":2157,"byte_range":[76505,76517],"five":[12,0,0,0,"d7407d8e380b"],"raw":"[1024,4,512]","inner":"[1024,4,512]","type":"list","value":[1024,4,512]},"E08":{"line":2158,"byte_range":[77431,77435],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E09":{"line":2159,"byte_range":[78459,78474],"five":[15,0,0,0,"6e30b1b0218f"],"raw":"[2048,12,11,11]","inner":"[2048,12,11,11]","type":"list","value":[2048,12,11,11]},"E10":{"line":2160,"byte_range":[79698,79710],"five":[12,0,0,0,"27735d854bd0"],"raw":"[2,0,32,0,0]","inner":"[2,0,32,0,0]","type":"list","value":[2,0,32,0,0]},"E11":{"line":2161,"byte_range":[81160,81176],"five":[16,0,0,0,"782a60d5b5a1"],"raw":"[2,32,32,1024,5]","inner":"[2,32,32,1024,5]","type":"list","value":[2,32,32,1024,5]},"E12":{"line":2162,"byte_range":[82536,82587],"five":[51,0,0,0,"5a8e1dd514a9"],"raw":"[\"AT_BRANCH_END\",1024,512,4,2048,11,2,32,32,1024,5]","inner":"[\"AT_BRANCH_END\",1024,512,4,2048,11,2,32,32,1024,5]","type":"list","value":["AT_BRANCH_END",1024,512,4,2048,11,2,32,32,1024,5]}},"B":{"E01":{"line":2119,"byte_range":[39638,39644],"five":[6,0,0,0,"8c3b403959a3"],"raw":"\\\"V0\\\"","inner":"\"V0\"","type":"str","value":"V0"},"E02":{"line":2140,"byte_range":[58115,58137],"five":[22,0,0,0,"396f1f0bfa9d"],"raw":"[1024,4,32,2,0,1024,5]","inner":"[1024,4,32,2,0,1024,5]","type":"list","value":[1024,4,32,2,0,1024,5]},"E03":{"line":2161,"byte_range":[107967,107971],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E04":{"line":2182,"byte_range":[122846,122850],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E05":{"line":2203,"byte_range":[141207,141211],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E06":{"line":2224,"byte_range":[163094,163095],"five":[1,0,0,0,"5feceb66ffc8"],"raw":"0","inner":"0","type":"int","value":0},"E07":{"line":2245,"byte_range":[184629,184641],"five":[12,0,0,0,"d7407d8e380b"],"raw":"[1024,4,512]","inner":"[1024,4,512]","type":"list","value":[1024,4,512]},"E08":{"line":2266,"byte_range":[209068,209072],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E09":{"line":2287,"byte_range":[229685,229700],"five":[15,0,0,0,"6e30b1b0218f"],"raw":"[2048,12,11,11]","inner":"[2048,12,11,11]","type":"list","value":[2048,12,11,11]},"E10":{"line":2308,"byte_range":[254899,254911],"five":[12,0,0,0,"27735d854bd0"],"raw":"[2,0,32,0,0]","inner":"[2,0,32,0,0]","type":"list","value":[2,0,32,0,0]},"E11":{"line":2329,"byte_range":[282547,282563],"five":[16,0,0,0,"782a60d5b5a1"],"raw":"[2,32,32,1024,5]","inner":"[2,32,32,1024,5]","type":"list","value":[2,32,32,1024,5]},"E12":{"line":2350,"byte_range":[314442,314495],"five":[53,0,0,0,"12a9ee63453e"],"raw":"[\\\"AT_BRANCH_END\\\",1024,512,4,2048,11,2,32,32,1024,5]","inner":"[\"AT_BRANCH_END\",1024,512,4,2048,11,2,32,32,1024,5]","type":"list","value":["AT_BRANCH_END",1024,512,4,2048,11,2,32,32,1024,5]}}}}
  "C04": {"meaning":"Y=0 已复制，E05 和 E11 因短长非零跳过右项。","counts":[12,12,0,12],"output":["V0",[512,8,32,2,7,0,5],true,true,true,0,[512,8,512],true,[4096,13,12,12],[2,0,32,7,0],[2,0,32,7,0],["AT_BRANCH_END",512,512,8,4096,12,2,0,32,7,0]],"terminal_first_cause":null,"definitions":{"A":{"E01":{"lines":[2111,2111],"byte_range":[37569,37780],"five":[211,1,0,0,"1f19fb6395d6"]},"E02":{"lines":[2112,2112],"byte_range":[37780,38266],"five":[486,1,0,0,"470fd736b1f2"]},"E03":{"lines":[2113,2113],"byte_range":[38266,38497],"five":[231,1,0,0,"375fb25f6020"]},"E04":{"lines":[2114,2114],"byte_range":[38497,38756],"five":[259,1,0,0,"da1783ba427b"]},"E05":{"lines":[2115,2115],"byte_range":[38756,39021],"five":[265,1,0,0,"0e314e1fe2af"]},"E06":{"lines":[2116,2116],"byte_range":[39021,39322],"five":[301,1,0,0,"0608e171e5aa"]},"E07":{"lines":[2117,2117],"byte_range":[39322,39739],"five":[417,1,0,0,"64e119a035c4"]},"E08":{"lines":[2118,2118],"byte_range":[39739,40010],"five":[271,1,0,0,"7d774274d51b"]},"E09":{"lines":[2119,2119],"byte_range":[40010,40497],"five":[487,1,0,0,"f5fb005ade78"]},"E10":{"lines":[2120,2120],"byte_range":[40497,40966],"five":[469,1,0,0,"da9022208400"]},"E11":{"lines":[2121,2121],"byte_range":[40966,41451],"five":[485,1,0,0,"382c6da0627d"]},"E12":{"lines":[2122,2122],"byte_range":[41451,41810],"five":[359,1,0,0,"586cc5120b8e"]}},"B":{"E01":{"lines":[2116,2116],"byte_range":[37804,38063],"five":[259,1,0,0,"f758036ea976"]},"E02":{"lines":[2137,2137],"byte_range":[48303,48901],"five":[598,1,0,0,"d3d2f6ee9ce7"]},"E03":{"lines":[2158,2158],"byte_range":[105573,105856],"five":[283,1,0,0,"5234299945bf"]},"E04":{"lines":[2179,2179],"byte_range":[119888,120201],"five":[313,1,0,0,"46e850661941"]},"E05":{"lines":[2200,2200],"byte_range":[137518,137839],"five":[321,1,0,0,"1045570f0ec9"]},"E06":{"lines":[2221,2221],"byte_range":[159614,159981],"five":[367,1,0,0,"05e8bb69cef5"]},"E07":{"lines":[2242,2242],"byte_range":[180301,180798],"five":[497,1,0,0,"c5bfe868f2c1"]},"E08":{"lines":[2263,2263],"byte_range":[205868,206193],"five":[325,1,0,0,"2744019e3a38"]},"E09":{"lines":[2284,2284],"byte_range":[225126,225705],"five":[579,1,0,0,"c40dc9ebdabc"]},"E10":{"lines":[2305,2305],"byte_range":[250172,250733],"five":[561,1,0,0,"daba4a48db6b"]},"E11":{"lines":[2326,2326],"byte_range":[276932,277513],"five":[581,1,0,0,"a7ba8f14ff32"]},"E12":{"lines":[2347,2347],"byte_range":[308746,309179],"five":[433,1,0,0,"7c9f1566fdfc"]}}},"actual_uses":{"A":{"E01":{"line":2164,"byte_range":[83379,83383],"five":[4,0,0,0,"6de76db082a2"],"raw":"\"V0\"","inner":"\"V0\"","type":"str","value":"V0"},"E02":{"line":2165,"byte_range":[85799,85817],"five":[18,0,0,0,"4394d236f5f7"],"raw":"[512,8,32,2,7,0,5]","inner":"[512,8,32,2,7,0,5]","type":"list","value":[512,8,32,2,7,0,5]},"E03":{"line":2166,"byte_range":[86583,86587],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E04":{"line":2167,"byte_range":[87340,87344],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E05":{"line":2168,"byte_range":[88297,88301],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E06":{"line":2169,"byte_range":[89189,89190],"five":[1,0,0,0,"5feceb66ffc8"],"raw":"0","inner":"0","type":"int","value":0},"E07":{"line":2170,"byte_range":[90221,90232],"five":[11,0,0,0,"6cb9b09541b6"],"raw":"[512,8,512]","inner":"[512,8,512]","type":"list","value":[512,8,512]},"E08":{"line":2171,"byte_range":[91144,91148],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E09":{"line":2172,"byte_range":[92172,92187],"five":[15,0,0,0,"e1782982dce8"],"raw":"[4096,13,12,12]","inner":"[4096,13,12,12]","type":"list","value":[4096,13,12,12]},"E10":{"line":2173,"byte_range":[93411,93423],"five":[12,0,0,0,"cab65ddab8d3"],"raw":"[2,0,32,7,0]","inner":"[2,0,32,7,0]","type":"list","value":[2,0,32,7,0]},"E11":{"line":2174,"byte_range":[94766,94778],"five":[12,0,0,0,"cab65ddab8d3"],"raw":"[2,0,32,7,0]","inner":"[2,0,32,7,0]","type":"list","value":[2,0,32,7,0]},"E12":{"line":2175,"byte_range":[96129,96175],"five":[46,0,0,0,"39edd5e70a16"],"raw":"[\"AT_BRANCH_END\",512,512,8,4096,12,2,0,32,7,0]","inner":"[\"AT_BRANCH_END\",512,512,8,4096,12,2,0,32,7,0]","type":"list","value":["AT_BRANCH_END",512,512,8,4096,12,2,0,32,7,0]}},"B":{"E01":{"line":2120,"byte_range":[40205,40211],"five":[6,0,0,0,"8c3b403959a3"],"raw":"\\\"V0\\\"","inner":"\"V0\"","type":"str","value":"V0"},"E02":{"line":2141,"byte_range":[61290,61308],"five":[18,0,0,0,"4394d236f5f7"],"raw":"[512,8,32,2,7,0,5]","inner":"[512,8,32,2,7,0,5]","type":"list","value":[512,8,32,2,7,0,5]},"E03":{"line":2162,"byte_range":[108714,108718],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E04":{"line":2183,"byte_range":[123771,123775],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E05":{"line":2204,"byte_range":[142373,142377],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E06":{"line":2225,"byte_range":[164173,164174],"five":[1,0,0,0,"5feceb66ffc8"],"raw":"0","inner":"0","type":"int","value":0},"E07":{"line":2246,"byte_range":[185982,185993],"five":[11,0,0,0,"6cb9b09541b6"],"raw":"[512,8,512]","inner":"[512,8,512]","type":"list","value":[512,8,512]},"E08":{"line":2267,"byte_range":[210069,210073],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E09":{"line":2288,"byte_range":[231103,231118],"five":[15,0,0,0,"e1782982dce8"],"raw":"[4096,13,12,12]","inner":"[4096,13,12,12]","type":"list","value":[4096,13,12,12]},"E10":{"line":2309,"byte_range":[256372,256384],"five":[12,0,0,0,"cab65ddab8d3"],"raw":"[2,0,32,7,0]","inner":"[2,0,32,7,0]","type":"list","value":[2,0,32,7,0]},"E11":{"line":2330,"byte_range":[284193,284205],"five":[12,0,0,0,"cab65ddab8d3"],"raw":"[2,0,32,7,0]","inner":"[2,0,32,7,0]","type":"list","value":[2,0,32,7,0]},"E12":{"line":2351,"byte_range":[316372,316420],"five":[48,0,0,0,"223c8563aee6"],"raw":"[\\\"AT_BRANCH_END\\\",512,512,8,4096,12,2,0,32,7,0]","inner":"[\"AT_BRANCH_END\",512,512,8,4096,12,2,0,32,7,0]","type":"list","value":["AT_BRANCH_END",512,512,8,4096,12,2,0,32,7,0]}}}}
  "C05": {"meaning":"Y=50、Z=9 已复制，两个长度分支未重读 Y，亦未把 Z 写入根。","counts":[12,12,0,12],"output":["V0",[512,8,32,2,7,50,9],true,true,true,0,[512,8,512],true,[4096,13,12,12],[2,0,32,7,0],[2,0,32,7,0],["AT_BRANCH_END",512,512,8,4096,12,2,0,32,7,0]],"terminal_first_cause":null,"definitions":{"A":{"E01":{"lines":[2111,2111],"byte_range":[37569,37780],"five":[211,1,0,0,"1f19fb6395d6"]},"E02":{"lines":[2112,2112],"byte_range":[37780,38266],"five":[486,1,0,0,"470fd736b1f2"]},"E03":{"lines":[2113,2113],"byte_range":[38266,38497],"five":[231,1,0,0,"375fb25f6020"]},"E04":{"lines":[2114,2114],"byte_range":[38497,38756],"five":[259,1,0,0,"da1783ba427b"]},"E05":{"lines":[2115,2115],"byte_range":[38756,39021],"five":[265,1,0,0,"0e314e1fe2af"]},"E06":{"lines":[2116,2116],"byte_range":[39021,39322],"five":[301,1,0,0,"0608e171e5aa"]},"E07":{"lines":[2117,2117],"byte_range":[39322,39739],"five":[417,1,0,0,"64e119a035c4"]},"E08":{"lines":[2118,2118],"byte_range":[39739,40010],"five":[271,1,0,0,"7d774274d51b"]},"E09":{"lines":[2119,2119],"byte_range":[40010,40497],"five":[487,1,0,0,"f5fb005ade78"]},"E10":{"lines":[2120,2120],"byte_range":[40497,40966],"five":[469,1,0,0,"da9022208400"]},"E11":{"lines":[2121,2121],"byte_range":[40966,41451],"five":[485,1,0,0,"382c6da0627d"]},"E12":{"lines":[2122,2122],"byte_range":[41451,41810],"five":[359,1,0,0,"586cc5120b8e"]}},"B":{"E01":{"lines":[2116,2116],"byte_range":[37804,38063],"five":[259,1,0,0,"f758036ea976"]},"E02":{"lines":[2137,2137],"byte_range":[48303,48901],"five":[598,1,0,0,"d3d2f6ee9ce7"]},"E03":{"lines":[2158,2158],"byte_range":[105573,105856],"five":[283,1,0,0,"5234299945bf"]},"E04":{"lines":[2179,2179],"byte_range":[119888,120201],"five":[313,1,0,0,"46e850661941"]},"E05":{"lines":[2200,2200],"byte_range":[137518,137839],"five":[321,1,0,0,"1045570f0ec9"]},"E06":{"lines":[2221,2221],"byte_range":[159614,159981],"five":[367,1,0,0,"05e8bb69cef5"]},"E07":{"lines":[2242,2242],"byte_range":[180301,180798],"five":[497,1,0,0,"c5bfe868f2c1"]},"E08":{"lines":[2263,2263],"byte_range":[205868,206193],"five":[325,1,0,0,"2744019e3a38"]},"E09":{"lines":[2284,2284],"byte_range":[225126,225705],"five":[579,1,0,0,"c40dc9ebdabc"]},"E10":{"lines":[2305,2305],"byte_range":[250172,250733],"five":[561,1,0,0,"daba4a48db6b"]},"E11":{"lines":[2326,2326],"byte_range":[276932,277513],"five":[581,1,0,0,"a7ba8f14ff32"]},"E12":{"lines":[2347,2347],"byte_range":[308746,309179],"five":[433,1,0,0,"7c9f1566fdfc"]}}},"actual_uses":{"A":{"E01":{"line":2177,"byte_range":[96962,96966],"five":[4,0,0,0,"6de76db082a2"],"raw":"\"V0\"","inner":"\"V0\"","type":"str","value":"V0"},"E02":{"line":2178,"byte_range":[99386,99405],"five":[19,0,0,0,"cca53682ea37"],"raw":"[512,8,32,2,7,50,9]","inner":"[512,8,32,2,7,50,9]","type":"list","value":[512,8,32,2,7,50,9]},"E03":{"line":2179,"byte_range":[100172,100176],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E04":{"line":2180,"byte_range":[100929,100933],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E05":{"line":2181,"byte_range":[101886,101890],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E06":{"line":2182,"byte_range":[102778,102779],"five":[1,0,0,0,"5feceb66ffc8"],"raw":"0","inner":"0","type":"int","value":0},"E07":{"line":2183,"byte_range":[103810,103821],"five":[11,0,0,0,"6cb9b09541b6"],"raw":"[512,8,512]","inner":"[512,8,512]","type":"list","value":[512,8,512]},"E08":{"line":2184,"byte_range":[104733,104737],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E09":{"line":2185,"byte_range":[105761,105776],"five":[15,0,0,0,"e1782982dce8"],"raw":"[4096,13,12,12]","inner":"[4096,13,12,12]","type":"list","value":[4096,13,12,12]},"E10":{"line":2186,"byte_range":[107000,107012],"five":[12,0,0,0,"cab65ddab8d3"],"raw":"[2,0,32,7,0]","inner":"[2,0,32,7,0]","type":"list","value":[2,0,32,7,0]},"E11":{"line":2187,"byte_range":[108355,108367],"five":[12,0,0,0,"cab65ddab8d3"],"raw":"[2,0,32,7,0]","inner":"[2,0,32,7,0]","type":"list","value":[2,0,32,7,0]},"E12":{"line":2188,"byte_range":[109718,109764],"five":[46,0,0,0,"39edd5e70a16"],"raw":"[\"AT_BRANCH_END\",512,512,8,4096,12,2,0,32,7,0]","inner":"[\"AT_BRANCH_END\",512,512,8,4096,12,2,0,32,7,0]","type":"list","value":["AT_BRANCH_END",512,512,8,4096,12,2,0,32,7,0]}},"B":{"E01":{"line":2121,"byte_range":[40772,40778],"five":[6,0,0,0,"8c3b403959a3"],"raw":"\\\"V0\\\"","inner":"\"V0\"","type":"str","value":"V0"},"E02":{"line":2142,"byte_range":[64461,64480],"five":[19,0,0,0,"cca53682ea37"],"raw":"[512,8,32,2,7,50,9]","inner":"[512,8,32,2,7,50,9]","type":"list","value":[512,8,32,2,7,50,9]},"E03":{"line":2163,"byte_range":[109461,109465],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E04":{"line":2184,"byte_range":[124696,124700],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E05":{"line":2205,"byte_range":[143539,143543],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E06":{"line":2226,"byte_range":[165252,165253],"five":[1,0,0,0,"5feceb66ffc8"],"raw":"0","inner":"0","type":"int","value":0},"E07":{"line":2247,"byte_range":[187333,187344],"five":[11,0,0,0,"6cb9b09541b6"],"raw":"[512,8,512]","inner":"[512,8,512]","type":"list","value":[512,8,512]},"E08":{"line":2268,"byte_range":[211070,211074],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E09":{"line":2289,"byte_range":[232521,232536],"five":[15,0,0,0,"e1782982dce8"],"raw":"[4096,13,12,12]","inner":"[4096,13,12,12]","type":"list","value":[4096,13,12,12]},"E10":{"line":2310,"byte_range":[257845,257857],"five":[12,0,0,0,"cab65ddab8d3"],"raw":"[2,0,32,7,0]","inner":"[2,0,32,7,0]","type":"list","value":[2,0,32,7,0]},"E11":{"line":2331,"byte_range":[285831,285843],"five":[12,0,0,0,"cab65ddab8d3"],"raw":"[2,0,32,7,0]","inner":"[2,0,32,7,0]","type":"list","value":[2,0,32,7,0]},"E12":{"line":2352,"byte_range":[318292,318340],"five":[48,0,0,0,"223c8563aee6"],"raw":"[\\\"AT_BRANCH_END\\\",512,512,8,4096,12,2,0,32,7,0]","inner":"[\"AT_BRANCH_END\",512,512,8,4096,12,2,0,32,7,0]","type":"list","value":["AT_BRANCH_END",512,512,8,4096,12,2,0,32,7,0]}}}}
  "C06": {"meaning":"R=0 首退，F、X、Y 已复制，随后守卫未读。","counts":[12,5,7,5],"output":["V0",[512,8,0,0,0,0,5],false,null,null,-22,null,null,null,null,null,["OUT_INVALID",-22]],"terminal_first_cause":{"edge":"E03","key":"E02.R","step":1,"reason":"R == 0"},"definitions":{"A":{"E01":{"lines":[2111,2111],"byte_range":[37569,37780],"five":[211,1,0,0,"1f19fb6395d6"]},"E02":{"lines":[2112,2112],"byte_range":[37780,38266],"five":[486,1,0,0,"470fd736b1f2"]},"E03":{"lines":[2113,2113],"byte_range":[38266,38497],"five":[231,1,0,0,"375fb25f6020"]},"E04":{"lines":[2114,2114],"byte_range":[38497,38756],"five":[259,1,0,0,"da1783ba427b"]},"E05":{"lines":[2115,2115],"byte_range":[38756,39021],"five":[265,1,0,0,"0e314e1fe2af"]},"E06":{"lines":[2116,2116],"byte_range":[39021,39322],"five":[301,1,0,0,"0608e171e5aa"]},"E07":{"lines":[2117,2117],"byte_range":[39322,39739],"five":[417,1,0,0,"64e119a035c4"]},"E08":{"lines":[2118,2118],"byte_range":[39739,40010],"five":[271,1,0,0,"7d774274d51b"]},"E09":{"lines":[2119,2119],"byte_range":[40010,40497],"five":[487,1,0,0,"f5fb005ade78"]},"E10":{"lines":[2120,2120],"byte_range":[40497,40966],"five":[469,1,0,0,"da9022208400"]},"E11":{"lines":[2121,2121],"byte_range":[40966,41451],"five":[485,1,0,0,"382c6da0627d"]},"E12":{"lines":[2122,2122],"byte_range":[41451,41810],"five":[359,1,0,0,"586cc5120b8e"]}},"B":{"E01":{"lines":[2116,2116],"byte_range":[37804,38063],"five":[259,1,0,0,"f758036ea976"]},"E02":{"lines":[2137,2137],"byte_range":[48303,48901],"five":[598,1,0,0,"d3d2f6ee9ce7"]},"E03":{"lines":[2158,2158],"byte_range":[105573,105856],"five":[283,1,0,0,"5234299945bf"]},"E04":{"lines":[2179,2179],"byte_range":[119888,120201],"five":[313,1,0,0,"46e850661941"]},"E05":{"lines":[2200,2200],"byte_range":[137518,137839],"five":[321,1,0,0,"1045570f0ec9"]},"E06":{"lines":[2221,2221],"byte_range":[159614,159981],"five":[367,1,0,0,"05e8bb69cef5"]},"E07":{"lines":[2242,2242],"byte_range":[180301,180798],"five":[497,1,0,0,"c5bfe868f2c1"]},"E08":{"lines":[2263,2263],"byte_range":[205868,206193],"five":[325,1,0,0,"2744019e3a38"]},"E09":{"lines":[2284,2284],"byte_range":[225126,225705],"five":[579,1,0,0,"c40dc9ebdabc"]},"E10":{"lines":[2305,2305],"byte_range":[250172,250733],"five":[561,1,0,0,"daba4a48db6b"]},"E11":{"lines":[2326,2326],"byte_range":[276932,277513],"five":[581,1,0,0,"a7ba8f14ff32"]},"E12":{"lines":[2347,2347],"byte_range":[308746,309179],"five":[433,1,0,0,"7c9f1566fdfc"]}}},"actual_uses":{"A":{"E01":{"line":2190,"byte_range":[110551,110555],"five":[4,0,0,0,"6de76db082a2"],"raw":"\"V0\"","inner":"\"V0\"","type":"str","value":"V0"},"E02":{"line":2191,"byte_range":[112967,112984],"five":[17,0,0,0,"e7a8d730fafa"],"raw":"[512,8,0,0,0,0,5]","inner":"[512,8,0,0,0,0,5]","type":"list","value":[512,8,0,0,0,0,5]},"E03":{"line":2192,"byte_range":[113803,113808],"five":[5,0,0,0,"fcbcf165908d"],"raw":"false","inner":"false","type":"bool","value":false},"E04":{"line":2193,"byte_range":[114676,114680],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E05":{"line":2194,"byte_range":[115709,115713],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E06":{"line":2195,"byte_range":[116656,116659],"five":[3,0,0,0,"33f88a451fd4"],"raw":"-22","inner":"-22","type":"int","value":-22},"E07":{"line":2196,"byte_range":[117808,117812],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E08":{"line":2197,"byte_range":[118789,118793],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E09":{"line":2198,"byte_range":[119695,119699],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E10":{"line":2199,"byte_range":[120836,120840],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E11":{"line":2200,"byte_range":[122243,122247],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E12":{"line":2201,"byte_range":[123645,123664],"five":[19,0,0,0,"36cb5b80af60"],"raw":"[\"OUT_INVALID\",-22]","inner":"[\"OUT_INVALID\",-22]","type":"list","value":["OUT_INVALID",-22]}},"B":{"E01":{"line":2122,"byte_range":[41339,41345],"five":[6,0,0,0,"8c3b403959a3"],"raw":"\\\"V0\\\"","inner":"\"V0\"","type":"str","value":"V0"},"E02":{"line":2143,"byte_range":[67626,67643],"five":[17,0,0,0,"e7a8d730fafa"],"raw":"[512,8,0,0,0,0,5]","inner":"[512,8,0,0,0,0,5]","type":"list","value":[512,8,0,0,0,0,5]},"E03":{"line":2164,"byte_range":[110278,110283],"five":[5,0,0,0,"fcbcf165908d"],"raw":"false","inner":"false","type":"bool","value":false},"E04":{"line":2185,"byte_range":[125765,125769],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E05":{"line":2206,"byte_range":[144855,144859],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E06":{"line":2227,"byte_range":[166458,166461],"five":[3,0,0,0,"33f88a451fd4"],"raw":"-22","inner":"-22","type":"int","value":-22},"E07":{"line":2248,"byte_range":[188830,188834],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E08":{"line":2269,"byte_range":[212217,212221],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E09":{"line":2290,"byte_range":[233823,233827],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E10":{"line":2311,"byte_range":[259296,259300],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E11":{"line":2332,"byte_range":[287611,287615],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E12":{"line":2353,"byte_range":[320343,320364],"five":[21,0,0,0,"4189311562ba"],"raw":"[\\\"OUT_INVALID\\\",-22]","inner":"[\"OUT_INVALID\",-22]","type":"list","value":["OUT_INVALID",-22]}}}}
  "C07": {"meaning":"R 非零，F=0 首退，长度守卫未到。","counts":[12,6,6,6],"output":["V0",[512,8,32,0,0,0,5],true,false,null,-22,null,null,null,null,null,["OUT_INVALID",-22]],"terminal_first_cause":{"edge":"E04","key":"E02.F","step":2,"reason":"F == 0"},"definitions":{"A":{"E01":{"lines":[2111,2111],"byte_range":[37569,37780],"five":[211,1,0,0,"1f19fb6395d6"]},"E02":{"lines":[2112,2112],"byte_range":[37780,38266],"five":[486,1,0,0,"470fd736b1f2"]},"E03":{"lines":[2113,2113],"byte_range":[38266,38497],"five":[231,1,0,0,"375fb25f6020"]},"E04":{"lines":[2114,2114],"byte_range":[38497,38756],"five":[259,1,0,0,"da1783ba427b"]},"E05":{"lines":[2115,2115],"byte_range":[38756,39021],"five":[265,1,0,0,"0e314e1fe2af"]},"E06":{"lines":[2116,2116],"byte_range":[39021,39322],"five":[301,1,0,0,"0608e171e5aa"]},"E07":{"lines":[2117,2117],"byte_range":[39322,39739],"five":[417,1,0,0,"64e119a035c4"]},"E08":{"lines":[2118,2118],"byte_range":[39739,40010],"five":[271,1,0,0,"7d774274d51b"]},"E09":{"lines":[2119,2119],"byte_range":[40010,40497],"five":[487,1,0,0,"f5fb005ade78"]},"E10":{"lines":[2120,2120],"byte_range":[40497,40966],"five":[469,1,0,0,"da9022208400"]},"E11":{"lines":[2121,2121],"byte_range":[40966,41451],"five":[485,1,0,0,"382c6da0627d"]},"E12":{"lines":[2122,2122],"byte_range":[41451,41810],"five":[359,1,0,0,"586cc5120b8e"]}},"B":{"E01":{"lines":[2116,2116],"byte_range":[37804,38063],"five":[259,1,0,0,"f758036ea976"]},"E02":{"lines":[2137,2137],"byte_range":[48303,48901],"five":[598,1,0,0,"d3d2f6ee9ce7"]},"E03":{"lines":[2158,2158],"byte_range":[105573,105856],"five":[283,1,0,0,"5234299945bf"]},"E04":{"lines":[2179,2179],"byte_range":[119888,120201],"five":[313,1,0,0,"46e850661941"]},"E05":{"lines":[2200,2200],"byte_range":[137518,137839],"five":[321,1,0,0,"1045570f0ec9"]},"E06":{"lines":[2221,2221],"byte_range":[159614,159981],"five":[367,1,0,0,"05e8bb69cef5"]},"E07":{"lines":[2242,2242],"byte_range":[180301,180798],"five":[497,1,0,0,"c5bfe868f2c1"]},"E08":{"lines":[2263,2263],"byte_range":[205868,206193],"five":[325,1,0,0,"2744019e3a38"]},"E09":{"lines":[2284,2284],"byte_range":[225126,225705],"five":[579,1,0,0,"c40dc9ebdabc"]},"E10":{"lines":[2305,2305],"byte_range":[250172,250733],"five":[561,1,0,0,"daba4a48db6b"]},"E11":{"lines":[2326,2326],"byte_range":[276932,277513],"five":[581,1,0,0,"a7ba8f14ff32"]},"E12":{"lines":[2347,2347],"byte_range":[308746,309179],"five":[433,1,0,0,"7c9f1566fdfc"]}}},"actual_uses":{"A":{"E01":{"line":2203,"byte_range":[124200,124204],"five":[4,0,0,0,"6de76db082a2"],"raw":"\"V0\"","inner":"\"V0\"","type":"str","value":"V0"},"E02":{"line":2204,"byte_range":[126620,126638],"five":[18,0,0,0,"2dc3cc2706e3"],"raw":"[512,8,32,0,0,0,5]","inner":"[512,8,32,0,0,0,5]","type":"list","value":[512,8,32,0,0,0,5]},"E03":{"line":2205,"byte_range":[127404,127408],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E04":{"line":2206,"byte_range":[128216,128221],"five":[5,0,0,0,"fcbcf165908d"],"raw":"false","inner":"false","type":"bool","value":false},"E05":{"line":2207,"byte_range":[129293,129297],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E06":{"line":2208,"byte_range":[130243,130246],"five":[3,0,0,0,"33f88a451fd4"],"raw":"-22","inner":"-22","type":"int","value":-22},"E07":{"line":2209,"byte_range":[131395,131399],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E08":{"line":2210,"byte_range":[132376,132380],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E09":{"line":2211,"byte_range":[133282,133286],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E10":{"line":2212,"byte_range":[134423,134427],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E11":{"line":2213,"byte_range":[135830,135834],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E12":{"line":2214,"byte_range":[137232,137251],"five":[19,0,0,0,"36cb5b80af60"],"raw":"[\"OUT_INVALID\",-22]","inner":"[\"OUT_INVALID\",-22]","type":"list","value":["OUT_INVALID",-22]}},"B":{"E01":{"line":2123,"byte_range":[41906,41912],"five":[6,0,0,0,"8c3b403959a3"],"raw":"\\\"V0\\\"","inner":"\"V0\"","type":"str","value":"V0"},"E02":{"line":2144,"byte_range":[70791,70809],"five":[18,0,0,0,"2dc3cc2706e3"],"raw":"[512,8,32,0,0,0,5]","inner":"[512,8,32,0,0,0,5]","type":"list","value":[512,8,32,0,0,0,5]},"E03":{"line":2165,"byte_range":[111027,111031],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E04":{"line":2186,"byte_range":[126707,126712],"five":[5,0,0,0,"fcbcf165908d"],"raw":"false","inner":"false","type":"bool","value":false},"E05":{"line":2207,"byte_range":[146115,146119],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E06":{"line":2228,"byte_range":[167671,167674],"five":[3,0,0,0,"33f88a451fd4"],"raw":"-22","inner":"-22","type":"int","value":-22},"E07":{"line":2249,"byte_range":[190259,190263],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E08":{"line":2270,"byte_range":[213310,213314],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E09":{"line":2291,"byte_range":[235049,235053],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E10":{"line":2312,"byte_range":[260677,260681],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E11":{"line":2333,"byte_range":[289321,289325],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E12":{"line":2354,"byte_range":[322080,322101],"five":[21,0,0,0,"4189311562ba"],"raw":"[\\\"OUT_INVALID\\\",-22]","inner":"[\"OUT_INVALID\",-22]","type":"list","value":["OUT_INVALID",-22]}}}}
  "C08": {"meaning":"X=0 后取得 Y=0，第三守卫首退。","counts":[12,7,5,7],"output":["V0",[512,8,32,2,0,0,5],true,true,false,-22,null,null,null,null,null,["OUT_INVALID",-22]],"terminal_first_cause":{"edge":"E05","key":"E02.Y","step":3,"reason":"X and Y are zero"},"definitions":{"A":{"E01":{"lines":[2111,2111],"byte_range":[37569,37780],"five":[211,1,0,0,"1f19fb6395d6"]},"E02":{"lines":[2112,2112],"byte_range":[37780,38266],"five":[486,1,0,0,"470fd736b1f2"]},"E03":{"lines":[2113,2113],"byte_range":[38266,38497],"five":[231,1,0,0,"375fb25f6020"]},"E04":{"lines":[2114,2114],"byte_range":[38497,38756],"five":[259,1,0,0,"da1783ba427b"]},"E05":{"lines":[2115,2115],"byte_range":[38756,39021],"five":[265,1,0,0,"0e314e1fe2af"]},"E06":{"lines":[2116,2116],"byte_range":[39021,39322],"five":[301,1,0,0,"0608e171e5aa"]},"E07":{"lines":[2117,2117],"byte_range":[39322,39739],"five":[417,1,0,0,"64e119a035c4"]},"E08":{"lines":[2118,2118],"byte_range":[39739,40010],"five":[271,1,0,0,"7d774274d51b"]},"E09":{"lines":[2119,2119],"byte_range":[40010,40497],"five":[487,1,0,0,"f5fb005ade78"]},"E10":{"lines":[2120,2120],"byte_range":[40497,40966],"five":[469,1,0,0,"da9022208400"]},"E11":{"lines":[2121,2121],"byte_range":[40966,41451],"five":[485,1,0,0,"382c6da0627d"]},"E12":{"lines":[2122,2122],"byte_range":[41451,41810],"five":[359,1,0,0,"586cc5120b8e"]}},"B":{"E01":{"lines":[2116,2116],"byte_range":[37804,38063],"five":[259,1,0,0,"f758036ea976"]},"E02":{"lines":[2137,2137],"byte_range":[48303,48901],"five":[598,1,0,0,"d3d2f6ee9ce7"]},"E03":{"lines":[2158,2158],"byte_range":[105573,105856],"five":[283,1,0,0,"5234299945bf"]},"E04":{"lines":[2179,2179],"byte_range":[119888,120201],"five":[313,1,0,0,"46e850661941"]},"E05":{"lines":[2200,2200],"byte_range":[137518,137839],"five":[321,1,0,0,"1045570f0ec9"]},"E06":{"lines":[2221,2221],"byte_range":[159614,159981],"five":[367,1,0,0,"05e8bb69cef5"]},"E07":{"lines":[2242,2242],"byte_range":[180301,180798],"five":[497,1,0,0,"c5bfe868f2c1"]},"E08":{"lines":[2263,2263],"byte_range":[205868,206193],"five":[325,1,0,0,"2744019e3a38"]},"E09":{"lines":[2284,2284],"byte_range":[225126,225705],"five":[579,1,0,0,"c40dc9ebdabc"]},"E10":{"lines":[2305,2305],"byte_range":[250172,250733],"five":[561,1,0,0,"daba4a48db6b"]},"E11":{"lines":[2326,2326],"byte_range":[276932,277513],"five":[581,1,0,0,"a7ba8f14ff32"]},"E12":{"lines":[2347,2347],"byte_range":[308746,309179],"five":[433,1,0,0,"7c9f1566fdfc"]}}},"actual_uses":{"A":{"E01":{"line":2216,"byte_range":[137787,137791],"five":[4,0,0,0,"6de76db082a2"],"raw":"\"V0\"","inner":"\"V0\"","type":"str","value":"V0"},"E02":{"line":2217,"byte_range":[140207,140225],"five":[18,0,0,0,"dacd43474dcf"],"raw":"[512,8,32,2,0,0,5]","inner":"[512,8,32,2,0,0,5]","type":"list","value":[512,8,32,2,0,0,5]},"E03":{"line":2218,"byte_range":[140991,140995],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E04":{"line":2219,"byte_range":[141748,141752],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E05":{"line":2220,"byte_range":[142767,142772],"five":[5,0,0,0,"fcbcf165908d"],"raw":"false","inner":"false","type":"bool","value":false},"E06":{"line":2221,"byte_range":[143787,143790],"five":[3,0,0,0,"33f88a451fd4"],"raw":"-22","inner":"-22","type":"int","value":-22},"E07":{"line":2222,"byte_range":[144959,144963],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E08":{"line":2223,"byte_range":[145960,145964],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E09":{"line":2224,"byte_range":[146886,146890],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E10":{"line":2225,"byte_range":[148047,148051],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E11":{"line":2226,"byte_range":[149474,149478],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E12":{"line":2227,"byte_range":[150896,150915],"five":[19,0,0,0,"36cb5b80af60"],"raw":"[\"OUT_INVALID\",-22]","inner":"[\"OUT_INVALID\",-22]","type":"list","value":["OUT_INVALID",-22]}},"B":{"E01":{"line":2124,"byte_range":[42473,42479],"five":[6,0,0,0,"8c3b403959a3"],"raw":"\\\"V0\\\"","inner":"\"V0\"","type":"str","value":"V0"},"E02":{"line":2145,"byte_range":[73958,73976],"five":[18,0,0,0,"dacd43474dcf"],"raw":"[512,8,32,2,0,0,5]","inner":"[512,8,32,2,0,0,5]","type":"list","value":[512,8,32,2,0,0,5]},"E03":{"line":2166,"byte_range":[111774,111778],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E04":{"line":2187,"byte_range":[127634,127638],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E05":{"line":2208,"byte_range":[147305,147310],"five":[5,0,0,0,"fcbcf165908d"],"raw":"false","inner":"false","type":"bool","value":false},"E06":{"line":2229,"byte_range":[168908,168911],"five":[3,0,0,0,"33f88a451fd4"],"raw":"-22","inner":"-22","type":"int","value":-22},"E07":{"line":2250,"byte_range":[191708,191712],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E08":{"line":2271,"byte_range":[214423,214427],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E09":{"line":2292,"byte_range":[236295,236299],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E10":{"line":2313,"byte_range":[262078,262082],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E11":{"line":2334,"byte_range":[291051,291055],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E12":{"line":2355,"byte_range":[323837,323858],"five":[21,0,0,0,"4189311562ba"],"raw":"[\\\"OUT_INVALID\\\",-22]","inner":"[\"OUT_INVALID\",-22]","type":"list","value":["OUT_INVALID",-22]}}}}
  "C09": {"meaning":"helper=0，S 已赋，L=256 的比较失败后返回 -5。","counts":[12,9,3,9],"output":["V0",[256,8,32,2,0,1024,5],true,true,true,0,[256,8,512],false,null,null,null,["OUT_FAIL",-5]],"terminal_first_cause":{"edge":"E08","key":"E07.L","step":2,"reason":"logical sector bytes smaller than block bytes"},"definitions":{"A":{"E01":{"lines":[2111,2111],"byte_range":[37569,37780],"five":[211,1,0,0,"1f19fb6395d6"]},"E02":{"lines":[2112,2112],"byte_range":[37780,38266],"five":[486,1,0,0,"470fd736b1f2"]},"E03":{"lines":[2113,2113],"byte_range":[38266,38497],"five":[231,1,0,0,"375fb25f6020"]},"E04":{"lines":[2114,2114],"byte_range":[38497,38756],"five":[259,1,0,0,"da1783ba427b"]},"E05":{"lines":[2115,2115],"byte_range":[38756,39021],"five":[265,1,0,0,"0e314e1fe2af"]},"E06":{"lines":[2116,2116],"byte_range":[39021,39322],"five":[301,1,0,0,"0608e171e5aa"]},"E07":{"lines":[2117,2117],"byte_range":[39322,39739],"five":[417,1,0,0,"64e119a035c4"]},"E08":{"lines":[2118,2118],"byte_range":[39739,40010],"five":[271,1,0,0,"7d774274d51b"]},"E09":{"lines":[2119,2119],"byte_range":[40010,40497],"five":[487,1,0,0,"f5fb005ade78"]},"E10":{"lines":[2120,2120],"byte_range":[40497,40966],"five":[469,1,0,0,"da9022208400"]},"E11":{"lines":[2121,2121],"byte_range":[40966,41451],"five":[485,1,0,0,"382c6da0627d"]},"E12":{"lines":[2122,2122],"byte_range":[41451,41810],"five":[359,1,0,0,"586cc5120b8e"]}},"B":{"E01":{"lines":[2116,2116],"byte_range":[37804,38063],"five":[259,1,0,0,"f758036ea976"]},"E02":{"lines":[2137,2137],"byte_range":[48303,48901],"five":[598,1,0,0,"d3d2f6ee9ce7"]},"E03":{"lines":[2158,2158],"byte_range":[105573,105856],"five":[283,1,0,0,"5234299945bf"]},"E04":{"lines":[2179,2179],"byte_range":[119888,120201],"five":[313,1,0,0,"46e850661941"]},"E05":{"lines":[2200,2200],"byte_range":[137518,137839],"five":[321,1,0,0,"1045570f0ec9"]},"E06":{"lines":[2221,2221],"byte_range":[159614,159981],"five":[367,1,0,0,"05e8bb69cef5"]},"E07":{"lines":[2242,2242],"byte_range":[180301,180798],"five":[497,1,0,0,"c5bfe868f2c1"]},"E08":{"lines":[2263,2263],"byte_range":[205868,206193],"five":[325,1,0,0,"2744019e3a38"]},"E09":{"lines":[2284,2284],"byte_range":[225126,225705],"five":[579,1,0,0,"c40dc9ebdabc"]},"E10":{"lines":[2305,2305],"byte_range":[250172,250733],"five":[561,1,0,0,"daba4a48db6b"]},"E11":{"lines":[2326,2326],"byte_range":[276932,277513],"five":[581,1,0,0,"a7ba8f14ff32"]},"E12":{"lines":[2347,2347],"byte_range":[308746,309179],"five":[433,1,0,0,"7c9f1566fdfc"]}}},"actual_uses":{"A":{"E01":{"line":2229,"byte_range":[151451,151455],"five":[4,0,0,0,"6de76db082a2"],"raw":"\"V0\"","inner":"\"V0\"","type":"str","value":"V0"},"E02":{"line":2230,"byte_range":[153877,153898],"five":[21,0,0,0,"35fb95042bb6"],"raw":"[256,8,32,2,0,1024,5]","inner":"[256,8,32,2,0,1024,5]","type":"list","value":[256,8,32,2,0,1024,5]},"E03":{"line":2231,"byte_range":[154667,154671],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E04":{"line":2232,"byte_range":[155424,155428],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E05":{"line":2233,"byte_range":[156381,156385],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E06":{"line":2234,"byte_range":[157273,157274],"five":[1,0,0,0,"5feceb66ffc8"],"raw":"0","inner":"0","type":"int","value":0},"E07":{"line":2235,"byte_range":[158305,158316],"five":[11,0,0,0,"5204300ffb0b"],"raw":"[256,8,512]","inner":"[256,8,512]","type":"list","value":[256,8,512]},"E08":{"line":2236,"byte_range":[159322,159327],"five":[5,0,0,0,"fcbcf165908d"],"raw":"false","inner":"false","type":"bool","value":false},"E09":{"line":2237,"byte_range":[160350,160354],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E10":{"line":2238,"byte_range":[161567,161571],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E11":{"line":2239,"byte_range":[163052,163056],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E12":{"line":2240,"byte_range":[164535,164550],"five":[15,0,0,0,"576817907075"],"raw":"[\"OUT_FAIL\",-5]","inner":"[\"OUT_FAIL\",-5]","type":"list","value":["OUT_FAIL",-5]}},"B":{"E01":{"line":2125,"byte_range":[43040,43046],"five":[6,0,0,0,"8c3b403959a3"],"raw":"\\\"V0\\\"","inner":"\"V0\"","type":"str","value":"V0"},"E02":{"line":2146,"byte_range":[77131,77152],"five":[21,0,0,0,"35fb95042bb6"],"raw":"[256,8,32,2,0,1024,5]","inner":"[256,8,32,2,0,1024,5]","type":"list","value":[256,8,32,2,0,1024,5]},"E03":{"line":2167,"byte_range":[112521,112525],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E04":{"line":2188,"byte_range":[128559,128563],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E05":{"line":2209,"byte_range":[148473,148477],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E06":{"line":2230,"byte_range":[169991,169992],"five":[1,0,0,0,"5feceb66ffc8"],"raw":"0","inner":"0","type":"int","value":0},"E07":{"line":2251,"byte_range":[192991,193002],"five":[11,0,0,0,"5204300ffb0b"],"raw":"[256,8,512]","inner":"[256,8,512]","type":"list","value":[256,8,512]},"E08":{"line":2272,"byte_range":[215480,215485],"five":[5,0,0,0,"fcbcf165908d"],"raw":"false","inner":"false","type":"bool","value":false},"E09":{"line":2293,"byte_range":[237597,237601],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E10":{"line":2314,"byte_range":[263535,263539],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E11":{"line":2335,"byte_range":[292839,292843],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E12":{"line":2356,"byte_range":[325657,325674],"five":[17,0,0,0,"b5f44bf5d4ac"],"raw":"[\\\"OUT_FAIL\\\",-5]","inner":"[\"OUT_FAIL\",-5]","type":"list","value":["OUT_FAIL",-5]}}}}
  "C10": {"meaning":"1536 的最低置位零基序为9。","counts":[12,12,0,12],"output":["V0",[512,3,32,2,0,1024,5],true,true,true,0,[512,3,512],true,[1536,10,9,9],[2,0,32,0,0],[2,32,32,1024,5],["AT_BRANCH_END",512,512,3,1536,9,2,32,32,1024,5]],"terminal_first_cause":null,"definitions":{"A":{"E01":{"lines":[2111,2111],"byte_range":[37569,37780],"five":[211,1,0,0,"1f19fb6395d6"]},"E02":{"lines":[2112,2112],"byte_range":[37780,38266],"five":[486,1,0,0,"470fd736b1f2"]},"E03":{"lines":[2113,2113],"byte_range":[38266,38497],"five":[231,1,0,0,"375fb25f6020"]},"E04":{"lines":[2114,2114],"byte_range":[38497,38756],"five":[259,1,0,0,"da1783ba427b"]},"E05":{"lines":[2115,2115],"byte_range":[38756,39021],"five":[265,1,0,0,"0e314e1fe2af"]},"E06":{"lines":[2116,2116],"byte_range":[39021,39322],"five":[301,1,0,0,"0608e171e5aa"]},"E07":{"lines":[2117,2117],"byte_range":[39322,39739],"five":[417,1,0,0,"64e119a035c4"]},"E08":{"lines":[2118,2118],"byte_range":[39739,40010],"five":[271,1,0,0,"7d774274d51b"]},"E09":{"lines":[2119,2119],"byte_range":[40010,40497],"five":[487,1,0,0,"f5fb005ade78"]},"E10":{"lines":[2120,2120],"byte_range":[40497,40966],"five":[469,1,0,0,"da9022208400"]},"E11":{"lines":[2121,2121],"byte_range":[40966,41451],"five":[485,1,0,0,"382c6da0627d"]},"E12":{"lines":[2122,2122],"byte_range":[41451,41810],"five":[359,1,0,0,"586cc5120b8e"]}},"B":{"E01":{"lines":[2116,2116],"byte_range":[37804,38063],"five":[259,1,0,0,"f758036ea976"]},"E02":{"lines":[2137,2137],"byte_range":[48303,48901],"five":[598,1,0,0,"d3d2f6ee9ce7"]},"E03":{"lines":[2158,2158],"byte_range":[105573,105856],"five":[283,1,0,0,"5234299945bf"]},"E04":{"lines":[2179,2179],"byte_range":[119888,120201],"five":[313,1,0,0,"46e850661941"]},"E05":{"lines":[2200,2200],"byte_range":[137518,137839],"five":[321,1,0,0,"1045570f0ec9"]},"E06":{"lines":[2221,2221],"byte_range":[159614,159981],"five":[367,1,0,0,"05e8bb69cef5"]},"E07":{"lines":[2242,2242],"byte_range":[180301,180798],"five":[497,1,0,0,"c5bfe868f2c1"]},"E08":{"lines":[2263,2263],"byte_range":[205868,206193],"five":[325,1,0,0,"2744019e3a38"]},"E09":{"lines":[2284,2284],"byte_range":[225126,225705],"five":[579,1,0,0,"c40dc9ebdabc"]},"E10":{"lines":[2305,2305],"byte_range":[250172,250733],"five":[561,1,0,0,"daba4a48db6b"]},"E11":{"lines":[2326,2326],"byte_range":[276932,277513],"five":[581,1,0,0,"a7ba8f14ff32"]},"E12":{"lines":[2347,2347],"byte_range":[308746,309179],"five":[433,1,0,0,"7c9f1566fdfc"]}}},"actual_uses":{"A":{"E01":{"line":2242,"byte_range":[165082,165086],"five":[4,0,0,0,"6de76db082a2"],"raw":"\"V0\"","inner":"\"V0\"","type":"str","value":"V0"},"E02":{"line":2243,"byte_range":[167508,167529],"five":[21,0,0,0,"ba91387b23f4"],"raw":"[512,3,32,2,0,1024,5]","inner":"[512,3,32,2,0,1024,5]","type":"list","value":[512,3,32,2,0,1024,5]},"E03":{"line":2244,"byte_range":[168298,168302],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E04":{"line":2245,"byte_range":[169055,169059],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E05":{"line":2246,"byte_range":[170012,170016],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E06":{"line":2247,"byte_range":[170904,170905],"five":[1,0,0,0,"5feceb66ffc8"],"raw":"0","inner":"0","type":"int","value":0},"E07":{"line":2248,"byte_range":[171936,171947],"five":[11,0,0,0,"8af62aa3bc78"],"raw":"[512,3,512]","inner":"[512,3,512]","type":"list","value":[512,3,512]},"E08":{"line":2249,"byte_range":[172859,172863],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E09":{"line":2250,"byte_range":[173884,173897],"five":[13,0,0,0,"743e30c215a4"],"raw":"[1536,10,9,9]","inner":"[1536,10,9,9]","type":"list","value":[1536,10,9,9]},"E10":{"line":2251,"byte_range":[175119,175131],"five":[12,0,0,0,"27735d854bd0"],"raw":"[2,0,32,0,0]","inner":"[2,0,32,0,0]","type":"list","value":[2,0,32,0,0]},"E11":{"line":2252,"byte_range":[176581,176597],"five":[16,0,0,0,"782a60d5b5a1"],"raw":"[2,32,32,1024,5]","inner":"[2,32,32,1024,5]","type":"list","value":[2,32,32,1024,5]},"E12":{"line":2253,"byte_range":[177954,178003],"five":[49,0,0,0,"5d3b37f7accd"],"raw":"[\"AT_BRANCH_END\",512,512,3,1536,9,2,32,32,1024,5]","inner":"[\"AT_BRANCH_END\",512,512,3,1536,9,2,32,32,1024,5]","type":"list","value":["AT_BRANCH_END",512,512,3,1536,9,2,32,32,1024,5]}},"B":{"E01":{"line":2126,"byte_range":[43607,43613],"five":[6,0,0,0,"8c3b403959a3"],"raw":"\\\"V0\\\"","inner":"\"V0\"","type":"str","value":"V0"},"E02":{"line":2147,"byte_range":[80310,80331],"five":[21,0,0,0,"ba91387b23f4"],"raw":"[512,3,32,2,0,1024,5]","inner":"[512,3,32,2,0,1024,5]","type":"list","value":[512,3,32,2,0,1024,5]},"E03":{"line":2168,"byte_range":[113268,113272],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E04":{"line":2189,"byte_range":[129484,129488],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E05":{"line":2210,"byte_range":[149639,149643],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E06":{"line":2231,"byte_range":[171070,171071],"five":[1,0,0,0,"5feceb66ffc8"],"raw":"0","inner":"0","type":"int","value":0},"E07":{"line":2252,"byte_range":[194342,194353],"five":[11,0,0,0,"8af62aa3bc78"],"raw":"[512,3,512]","inner":"[512,3,512]","type":"list","value":[512,3,512]},"E08":{"line":2273,"byte_range":[216483,216487],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E09":{"line":2294,"byte_range":[238926,238939],"five":[13,0,0,0,"743e30c215a4"],"raw":"[1536,10,9,9]","inner":"[1536,10,9,9]","type":"list","value":[1536,10,9,9]},"E10":{"line":2315,"byte_range":[264938,264950],"five":[12,0,0,0,"27735d854bd0"],"raw":"[2,0,32,0,0]","inner":"[2,0,32,0,0]","type":"list","value":[2,0,32,0,0]},"E11":{"line":2336,"byte_range":[294526,294542],"five":[16,0,0,0,"782a60d5b5a1"],"raw":"[2,32,32,1024,5]","inner":"[2,32,32,1024,5]","type":"list","value":[2,32,32,1024,5]},"E12":{"line":2357,"byte_range":[327257,327308],"five":[51,0,0,0,"1e007adddf0f"],"raw":"[\\\"AT_BRANCH_END\\\",512,512,3,1536,9,2,32,32,1024,5]","inner":"[\"AT_BRANCH_END\",512,512,3,1536,9,2,32,32,1024,5]","type":"list","value":["AT_BRANCH_END",512,512,3,1536,9,2,32,32,1024,5]}}}}
  "C11": {"meaning":"3072 的最低置位零基序为10。","counts":[12,12,0,12],"output":["V0",[512,6,32,2,0,1024,5],true,true,true,0,[512,6,512],true,[3072,11,10,10],[2,0,32,0,0],[2,32,32,1024,5],["AT_BRANCH_END",512,512,6,3072,10,2,32,32,1024,5]],"terminal_first_cause":null,"definitions":{"A":{"E01":{"lines":[2111,2111],"byte_range":[37569,37780],"five":[211,1,0,0,"1f19fb6395d6"]},"E02":{"lines":[2112,2112],"byte_range":[37780,38266],"five":[486,1,0,0,"470fd736b1f2"]},"E03":{"lines":[2113,2113],"byte_range":[38266,38497],"five":[231,1,0,0,"375fb25f6020"]},"E04":{"lines":[2114,2114],"byte_range":[38497,38756],"five":[259,1,0,0,"da1783ba427b"]},"E05":{"lines":[2115,2115],"byte_range":[38756,39021],"five":[265,1,0,0,"0e314e1fe2af"]},"E06":{"lines":[2116,2116],"byte_range":[39021,39322],"five":[301,1,0,0,"0608e171e5aa"]},"E07":{"lines":[2117,2117],"byte_range":[39322,39739],"five":[417,1,0,0,"64e119a035c4"]},"E08":{"lines":[2118,2118],"byte_range":[39739,40010],"five":[271,1,0,0,"7d774274d51b"]},"E09":{"lines":[2119,2119],"byte_range":[40010,40497],"five":[487,1,0,0,"f5fb005ade78"]},"E10":{"lines":[2120,2120],"byte_range":[40497,40966],"five":[469,1,0,0,"da9022208400"]},"E11":{"lines":[2121,2121],"byte_range":[40966,41451],"five":[485,1,0,0,"382c6da0627d"]},"E12":{"lines":[2122,2122],"byte_range":[41451,41810],"five":[359,1,0,0,"586cc5120b8e"]}},"B":{"E01":{"lines":[2116,2116],"byte_range":[37804,38063],"five":[259,1,0,0,"f758036ea976"]},"E02":{"lines":[2137,2137],"byte_range":[48303,48901],"five":[598,1,0,0,"d3d2f6ee9ce7"]},"E03":{"lines":[2158,2158],"byte_range":[105573,105856],"five":[283,1,0,0,"5234299945bf"]},"E04":{"lines":[2179,2179],"byte_range":[119888,120201],"five":[313,1,0,0,"46e850661941"]},"E05":{"lines":[2200,2200],"byte_range":[137518,137839],"five":[321,1,0,0,"1045570f0ec9"]},"E06":{"lines":[2221,2221],"byte_range":[159614,159981],"five":[367,1,0,0,"05e8bb69cef5"]},"E07":{"lines":[2242,2242],"byte_range":[180301,180798],"five":[497,1,0,0,"c5bfe868f2c1"]},"E08":{"lines":[2263,2263],"byte_range":[205868,206193],"five":[325,1,0,0,"2744019e3a38"]},"E09":{"lines":[2284,2284],"byte_range":[225126,225705],"five":[579,1,0,0,"c40dc9ebdabc"]},"E10":{"lines":[2305,2305],"byte_range":[250172,250733],"five":[561,1,0,0,"daba4a48db6b"]},"E11":{"lines":[2326,2326],"byte_range":[276932,277513],"five":[581,1,0,0,"a7ba8f14ff32"]},"E12":{"lines":[2347,2347],"byte_range":[308746,309179],"five":[433,1,0,0,"7c9f1566fdfc"]}}},"actual_uses":{"A":{"E01":{"line":2255,"byte_range":[178793,178797],"five":[4,0,0,0,"6de76db082a2"],"raw":"\"V0\"","inner":"\"V0\"","type":"str","value":"V0"},"E02":{"line":2256,"byte_range":[181219,181240],"five":[21,0,0,0,"3c14709c4a1d"],"raw":"[512,6,32,2,0,1024,5]","inner":"[512,6,32,2,0,1024,5]","type":"list","value":[512,6,32,2,0,1024,5]},"E03":{"line":2257,"byte_range":[182009,182013],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E04":{"line":2258,"byte_range":[182766,182770],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E05":{"line":2259,"byte_range":[183723,183727],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E06":{"line":2260,"byte_range":[184615,184616],"five":[1,0,0,0,"5feceb66ffc8"],"raw":"0","inner":"0","type":"int","value":0},"E07":{"line":2261,"byte_range":[185647,185658],"five":[11,0,0,0,"ee3e23c34bbf"],"raw":"[512,6,512]","inner":"[512,6,512]","type":"list","value":[512,6,512]},"E08":{"line":2262,"byte_range":[186570,186574],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E09":{"line":2263,"byte_range":[187598,187613],"five":[15,0,0,0,"c9253d98f479"],"raw":"[3072,11,10,10]","inner":"[3072,11,10,10]","type":"list","value":[3072,11,10,10]},"E10":{"line":2264,"byte_range":[188837,188849],"five":[12,0,0,0,"27735d854bd0"],"raw":"[2,0,32,0,0]","inner":"[2,0,32,0,0]","type":"list","value":[2,0,32,0,0]},"E11":{"line":2265,"byte_range":[190299,190315],"five":[16,0,0,0,"782a60d5b5a1"],"raw":"[2,32,32,1024,5]","inner":"[2,32,32,1024,5]","type":"list","value":[2,32,32,1024,5]},"E12":{"line":2266,"byte_range":[191674,191724],"five":[50,0,0,0,"16af6ef43dfe"],"raw":"[\"AT_BRANCH_END\",512,512,6,3072,10,2,32,32,1024,5]","inner":"[\"AT_BRANCH_END\",512,512,6,3072,10,2,32,32,1024,5]","type":"list","value":["AT_BRANCH_END",512,512,6,3072,10,2,32,32,1024,5]}},"B":{"E01":{"line":2127,"byte_range":[44174,44180],"five":[6,0,0,0,"8c3b403959a3"],"raw":"\\\"V0\\\"","inner":"\"V0\"","type":"str","value":"V0"},"E02":{"line":2148,"byte_range":[83489,83510],"five":[21,0,0,0,"3c14709c4a1d"],"raw":"[512,6,32,2,0,1024,5]","inner":"[512,6,32,2,0,1024,5]","type":"list","value":[512,6,32,2,0,1024,5]},"E03":{"line":2169,"byte_range":[114015,114019],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E04":{"line":2190,"byte_range":[130409,130413],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E05":{"line":2211,"byte_range":[150805,150809],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E06":{"line":2232,"byte_range":[172149,172150],"five":[1,0,0,0,"5feceb66ffc8"],"raw":"0","inner":"0","type":"int","value":0},"E07":{"line":2253,"byte_range":[195693,195704],"five":[11,0,0,0,"ee3e23c34bbf"],"raw":"[512,6,512]","inner":"[512,6,512]","type":"list","value":[512,6,512]},"E08":{"line":2274,"byte_range":[217484,217488],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E09":{"line":2295,"byte_range":[240334,240349],"five":[15,0,0,0,"c9253d98f479"],"raw":"[3072,11,10,10]","inner":"[3072,11,10,10]","type":"list","value":[3072,11,10,10]},"E10":{"line":2316,"byte_range":[266411,266423],"five":[12,0,0,0,"27735d854bd0"],"raw":"[2,0,32,0,0]","inner":"[2,0,32,0,0]","type":"list","value":[2,0,32,0,0]},"E11":{"line":2337,"byte_range":[296291,296307],"five":[16,0,0,0,"782a60d5b5a1"],"raw":"[2,32,32,1024,5]","inner":"[2,32,32,1024,5]","type":"list","value":[2,32,32,1024,5]},"E12":{"line":2358,"byte_range":[329187,329239],"five":[52,0,0,0,"8fc11a8158ff"],"raw":"[\\\"AT_BRANCH_END\\\",512,512,6,3072,10,2,32,32,1024,5]","inner":"[\"AT_BRANCH_END\",512,512,6,3072,10,2,32,32,1024,5]","type":"list","value":["AT_BRANCH_END",512,512,6,3072,10,2,32,32,1024,5]}}}}
  "C12": {"meaning":"65536 落入 unsigned int，位索引为16。","counts":[12,12,0,12],"output":["V0",[512,128,32,2,0,1024,5],true,true,true,0,[512,128,512],true,[65536,17,16,16],[2,0,32,0,0],[2,32,32,1024,5],["AT_BRANCH_END",512,512,128,65536,16,2,32,32,1024,5]],"terminal_first_cause":null,"definitions":{"A":{"E01":{"lines":[2111,2111],"byte_range":[37569,37780],"five":[211,1,0,0,"1f19fb6395d6"]},"E02":{"lines":[2112,2112],"byte_range":[37780,38266],"five":[486,1,0,0,"470fd736b1f2"]},"E03":{"lines":[2113,2113],"byte_range":[38266,38497],"five":[231,1,0,0,"375fb25f6020"]},"E04":{"lines":[2114,2114],"byte_range":[38497,38756],"five":[259,1,0,0,"da1783ba427b"]},"E05":{"lines":[2115,2115],"byte_range":[38756,39021],"five":[265,1,0,0,"0e314e1fe2af"]},"E06":{"lines":[2116,2116],"byte_range":[39021,39322],"five":[301,1,0,0,"0608e171e5aa"]},"E07":{"lines":[2117,2117],"byte_range":[39322,39739],"five":[417,1,0,0,"64e119a035c4"]},"E08":{"lines":[2118,2118],"byte_range":[39739,40010],"five":[271,1,0,0,"7d774274d51b"]},"E09":{"lines":[2119,2119],"byte_range":[40010,40497],"five":[487,1,0,0,"f5fb005ade78"]},"E10":{"lines":[2120,2120],"byte_range":[40497,40966],"five":[469,1,0,0,"da9022208400"]},"E11":{"lines":[2121,2121],"byte_range":[40966,41451],"five":[485,1,0,0,"382c6da0627d"]},"E12":{"lines":[2122,2122],"byte_range":[41451,41810],"five":[359,1,0,0,"586cc5120b8e"]}},"B":{"E01":{"lines":[2116,2116],"byte_range":[37804,38063],"five":[259,1,0,0,"f758036ea976"]},"E02":{"lines":[2137,2137],"byte_range":[48303,48901],"five":[598,1,0,0,"d3d2f6ee9ce7"]},"E03":{"lines":[2158,2158],"byte_range":[105573,105856],"five":[283,1,0,0,"5234299945bf"]},"E04":{"lines":[2179,2179],"byte_range":[119888,120201],"five":[313,1,0,0,"46e850661941"]},"E05":{"lines":[2200,2200],"byte_range":[137518,137839],"five":[321,1,0,0,"1045570f0ec9"]},"E06":{"lines":[2221,2221],"byte_range":[159614,159981],"five":[367,1,0,0,"05e8bb69cef5"]},"E07":{"lines":[2242,2242],"byte_range":[180301,180798],"five":[497,1,0,0,"c5bfe868f2c1"]},"E08":{"lines":[2263,2263],"byte_range":[205868,206193],"five":[325,1,0,0,"2744019e3a38"]},"E09":{"lines":[2284,2284],"byte_range":[225126,225705],"five":[579,1,0,0,"c40dc9ebdabc"]},"E10":{"lines":[2305,2305],"byte_range":[250172,250733],"five":[561,1,0,0,"daba4a48db6b"]},"E11":{"lines":[2326,2326],"byte_range":[276932,277513],"five":[581,1,0,0,"a7ba8f14ff32"]},"E12":{"lines":[2347,2347],"byte_range":[308746,309179],"five":[433,1,0,0,"7c9f1566fdfc"]}}},"actual_uses":{"A":{"E01":{"line":2268,"byte_range":[192515,192519],"five":[4,0,0,0,"6de76db082a2"],"raw":"\"V0\"","inner":"\"V0\"","type":"str","value":"V0"},"E02":{"line":2269,"byte_range":[194949,194972],"five":[23,0,0,0,"9edba5becb34"],"raw":"[512,128,32,2,0,1024,5]","inner":"[512,128,32,2,0,1024,5]","type":"list","value":[512,128,32,2,0,1024,5]},"E03":{"line":2270,"byte_range":[195743,195747],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E04":{"line":2271,"byte_range":[196500,196504],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E05":{"line":2272,"byte_range":[197457,197461],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E06":{"line":2273,"byte_range":[198349,198350],"five":[1,0,0,0,"5feceb66ffc8"],"raw":"0","inner":"0","type":"int","value":0},"E07":{"line":2274,"byte_range":[199387,199400],"five":[13,0,0,0,"3a3b7603f43a"],"raw":"[512,128,512]","inner":"[512,128,512]","type":"list","value":[512,128,512]},"E08":{"line":2275,"byte_range":[200314,200318],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E09":{"line":2276,"byte_range":[201348,201364],"five":[16,0,0,0,"298c9804e889"],"raw":"[65536,17,16,16]","inner":"[65536,17,16,16]","type":"list","value":[65536,17,16,16]},"E10":{"line":2277,"byte_range":[202589,202601],"five":[12,0,0,0,"27735d854bd0"],"raw":"[2,0,32,0,0]","inner":"[2,0,32,0,0]","type":"list","value":[2,0,32,0,0]},"E11":{"line":2278,"byte_range":[204051,204067],"five":[16,0,0,0,"782a60d5b5a1"],"raw":"[2,32,32,1024,5]","inner":"[2,32,32,1024,5]","type":"list","value":[2,32,32,1024,5]},"E12":{"line":2279,"byte_range":[205429,205482],"five":[53,0,0,0,"4cbee2dedbff"],"raw":"[\"AT_BRANCH_END\",512,512,128,65536,16,2,32,32,1024,5]","inner":"[\"AT_BRANCH_END\",512,512,128,65536,16,2,32,32,1024,5]","type":"list","value":["AT_BRANCH_END",512,512,128,65536,16,2,32,32,1024,5]}},"B":{"E01":{"line":2128,"byte_range":[44741,44747],"five":[6,0,0,0,"8c3b403959a3"],"raw":"\\\"V0\\\"","inner":"\"V0\"","type":"str","value":"V0"},"E02":{"line":2149,"byte_range":[86676,86699],"five":[23,0,0,0,"9edba5becb34"],"raw":"[512,128,32,2,0,1024,5]","inner":"[512,128,32,2,0,1024,5]","type":"list","value":[512,128,32,2,0,1024,5]},"E03":{"line":2170,"byte_range":[114762,114766],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E04":{"line":2191,"byte_range":[131334,131338],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E05":{"line":2212,"byte_range":[151971,151975],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E06":{"line":2233,"byte_range":[173228,173229],"five":[1,0,0,0,"5feceb66ffc8"],"raw":"0","inner":"0","type":"int","value":0},"E07":{"line":2254,"byte_range":[197050,197063],"five":[13,0,0,0,"3a3b7603f43a"],"raw":"[512,128,512]","inner":"[512,128,512]","type":"list","value":[512,128,512]},"E08":{"line":2275,"byte_range":[218485,218489],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E09":{"line":2296,"byte_range":[241780,241796],"five":[16,0,0,0,"298c9804e889"],"raw":"[65536,17,16,16]","inner":"[65536,17,16,16]","type":"list","value":[65536,17,16,16]},"E10":{"line":2317,"byte_range":[267884,267896],"five":[12,0,0,0,"27735d854bd0"],"raw":"[2,0,32,0,0]","inner":"[2,0,32,0,0]","type":"list","value":[2,0,32,0,0]},"E11":{"line":2338,"byte_range":[298056,298072],"five":[16,0,0,0,"782a60d5b5a1"],"raw":"[2,32,32,1024,5]","inner":"[2,32,32,1024,5]","type":"list","value":[2,32,32,1024,5]},"E12":{"line":2359,"byte_range":[331122,331177],"five":[55,0,0,0,"32c0c0f6ed9c"],"raw":"[\\\"AT_BRANCH_END\\\",512,512,128,65536,16,2,32,32,1024,5]","inner":"[\"AT_BRANCH_END\",512,512,128,65536,16,2,32,32,1024,5]","type":"list","value":["AT_BRANCH_END",512,512,128,65536,16,2,32,32,1024,5]}}}}
  "C13": {"meaning":"Y=70000 与 Z=65539 由 u32 保存到 unsigned long。","counts":[12,12,0,12],"output":["V0",[512,8,32,1,0,70000,65539],true,true,true,0,[512,8,512],true,[4096,13,12,12],[1,0,32,0,0],[1,32,32,70000,65539],["AT_BRANCH_END",512,512,8,4096,12,1,32,32,70000,65539]],"terminal_first_cause":null,"definitions":{"A":{"E01":{"lines":[2111,2111],"byte_range":[37569,37780],"five":[211,1,0,0,"1f19fb6395d6"]},"E02":{"lines":[2112,2112],"byte_range":[37780,38266],"five":[486,1,0,0,"470fd736b1f2"]},"E03":{"lines":[2113,2113],"byte_range":[38266,38497],"five":[231,1,0,0,"375fb25f6020"]},"E04":{"lines":[2114,2114],"byte_range":[38497,38756],"five":[259,1,0,0,"da1783ba427b"]},"E05":{"lines":[2115,2115],"byte_range":[38756,39021],"five":[265,1,0,0,"0e314e1fe2af"]},"E06":{"lines":[2116,2116],"byte_range":[39021,39322],"five":[301,1,0,0,"0608e171e5aa"]},"E07":{"lines":[2117,2117],"byte_range":[39322,39739],"five":[417,1,0,0,"64e119a035c4"]},"E08":{"lines":[2118,2118],"byte_range":[39739,40010],"five":[271,1,0,0,"7d774274d51b"]},"E09":{"lines":[2119,2119],"byte_range":[40010,40497],"five":[487,1,0,0,"f5fb005ade78"]},"E10":{"lines":[2120,2120],"byte_range":[40497,40966],"five":[469,1,0,0,"da9022208400"]},"E11":{"lines":[2121,2121],"byte_range":[40966,41451],"five":[485,1,0,0,"382c6da0627d"]},"E12":{"lines":[2122,2122],"byte_range":[41451,41810],"five":[359,1,0,0,"586cc5120b8e"]}},"B":{"E01":{"lines":[2116,2116],"byte_range":[37804,38063],"five":[259,1,0,0,"f758036ea976"]},"E02":{"lines":[2137,2137],"byte_range":[48303,48901],"five":[598,1,0,0,"d3d2f6ee9ce7"]},"E03":{"lines":[2158,2158],"byte_range":[105573,105856],"five":[283,1,0,0,"5234299945bf"]},"E04":{"lines":[2179,2179],"byte_range":[119888,120201],"five":[313,1,0,0,"46e850661941"]},"E05":{"lines":[2200,2200],"byte_range":[137518,137839],"five":[321,1,0,0,"1045570f0ec9"]},"E06":{"lines":[2221,2221],"byte_range":[159614,159981],"five":[367,1,0,0,"05e8bb69cef5"]},"E07":{"lines":[2242,2242],"byte_range":[180301,180798],"five":[497,1,0,0,"c5bfe868f2c1"]},"E08":{"lines":[2263,2263],"byte_range":[205868,206193],"five":[325,1,0,0,"2744019e3a38"]},"E09":{"lines":[2284,2284],"byte_range":[225126,225705],"five":[579,1,0,0,"c40dc9ebdabc"]},"E10":{"lines":[2305,2305],"byte_range":[250172,250733],"five":[561,1,0,0,"daba4a48db6b"]},"E11":{"lines":[2326,2326],"byte_range":[276932,277513],"five":[581,1,0,0,"a7ba8f14ff32"]},"E12":{"lines":[2347,2347],"byte_range":[308746,309179],"five":[433,1,0,0,"7c9f1566fdfc"]}}},"actual_uses":{"A":{"E01":{"line":2281,"byte_range":[206276,206280],"five":[4,0,0,0,"6de76db082a2"],"raw":"\"V0\"","inner":"\"V0\"","type":"str","value":"V0"},"E02":{"line":2282,"byte_range":[208723,208749],"five":[26,0,0,0,"c73a808de1e4"],"raw":"[512,8,32,1,0,70000,65539]","inner":"[512,8,32,1,0,70000,65539]","type":"list","value":[512,8,32,1,0,70000,65539]},"E03":{"line":2283,"byte_range":[209523,209527],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E04":{"line":2284,"byte_range":[210280,210284],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E05":{"line":2285,"byte_range":[211238,211242],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E06":{"line":2286,"byte_range":[212130,212131],"five":[1,0,0,0,"5feceb66ffc8"],"raw":"0","inner":"0","type":"int","value":0},"E07":{"line":2287,"byte_range":[213162,213173],"five":[11,0,0,0,"6cb9b09541b6"],"raw":"[512,8,512]","inner":"[512,8,512]","type":"list","value":[512,8,512]},"E08":{"line":2288,"byte_range":[214085,214089],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E09":{"line":2289,"byte_range":[215113,215128],"five":[15,0,0,0,"e1782982dce8"],"raw":"[4096,13,12,12]","inner":"[4096,13,12,12]","type":"list","value":[4096,13,12,12]},"E10":{"line":2290,"byte_range":[216352,216364],"five":[12,0,0,0,"43adf710df82"],"raw":"[1,0,32,0,0]","inner":"[1,0,32,0,0]","type":"list","value":[1,0,32,0,0]},"E11":{"line":2291,"byte_range":[217826,217847],"five":[21,0,0,0,"19d9f2c707c9"],"raw":"[1,32,32,70000,65539]","inner":"[1,32,32,70000,65539]","type":"list","value":[1,32,32,70000,65539]},"E12":{"line":2292,"byte_range":[219216,219271],"five":[55,0,0,0,"5ca923bdf962"],"raw":"[\"AT_BRANCH_END\",512,512,8,4096,12,1,32,32,70000,65539]","inner":"[\"AT_BRANCH_END\",512,512,8,4096,12,1,32,32,70000,65539]","type":"list","value":["AT_BRANCH_END",512,512,8,4096,12,1,32,32,70000,65539]}},"B":{"E01":{"line":2129,"byte_range":[45308,45314],"five":[6,0,0,0,"8c3b403959a3"],"raw":"\\\"V0\\\"","inner":"\"V0\"","type":"str","value":"V0"},"E02":{"line":2150,"byte_range":[89879,89905],"five":[26,0,0,0,"c73a808de1e4"],"raw":"[512,8,32,1,0,70000,65539]","inner":"[512,8,32,1,0,70000,65539]","type":"list","value":[512,8,32,1,0,70000,65539]},"E03":{"line":2171,"byte_range":[115509,115513],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E04":{"line":2192,"byte_range":[132259,132263],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E05":{"line":2213,"byte_range":[153138,153142],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E06":{"line":2234,"byte_range":[174307,174308],"five":[1,0,0,0,"5feceb66ffc8"],"raw":"0","inner":"0","type":"int","value":0},"E07":{"line":2255,"byte_range":[198405,198416],"five":[11,0,0,0,"6cb9b09541b6"],"raw":"[512,8,512]","inner":"[512,8,512]","type":"list","value":[512,8,512]},"E08":{"line":2276,"byte_range":[219486,219490],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E09":{"line":2297,"byte_range":[243200,243215],"five":[15,0,0,0,"e1782982dce8"],"raw":"[4096,13,12,12]","inner":"[4096,13,12,12]","type":"list","value":[4096,13,12,12]},"E10":{"line":2318,"byte_range":[269357,269369],"five":[12,0,0,0,"43adf710df82"],"raw":"[1,0,32,0,0]","inner":"[1,0,32,0,0]","type":"list","value":[1,0,32,0,0]},"E11":{"line":2339,"byte_range":[299833,299854],"five":[21,0,0,0,"19d9f2c707c9"],"raw":"[1,32,32,70000,65539]","inner":"[1,32,32,70000,65539]","type":"list","value":[1,32,32,70000,65539]},"E12":{"line":2360,"byte_range":[333065,333122],"five":[57,0,0,0,"59f4b48448fa"],"raw":"[\\\"AT_BRANCH_END\\\",512,512,8,4096,12,1,32,32,70000,65539]","inner":"[\"AT_BRANCH_END\",512,512,8,4096,12,1,32,32,70000,65539]","type":"list","value":["AT_BRANCH_END",512,512,8,4096,12,1,32,32,70000,65539]}}}}
  "C14": {"meaning":"只取到 Y 的前三字节，V0@39 首缺。","counts":[12,1,11,1],"output":["V0",null,null,null,null,null,null,null,null,null,null,null],"terminal_first_cause":{"edge":"E02","key":["V0","Y",39],"reason":"missing byte","step":13,"byte_step":12},"definitions":{"A":{"E01":{"lines":[2111,2111],"byte_range":[37569,37780],"five":[211,1,0,0,"1f19fb6395d6"]},"E02":{"lines":[2112,2112],"byte_range":[37780,38266],"five":[486,1,0,0,"470fd736b1f2"]},"E03":{"lines":[2113,2113],"byte_range":[38266,38497],"five":[231,1,0,0,"375fb25f6020"]},"E04":{"lines":[2114,2114],"byte_range":[38497,38756],"five":[259,1,0,0,"da1783ba427b"]},"E05":{"lines":[2115,2115],"byte_range":[38756,39021],"five":[265,1,0,0,"0e314e1fe2af"]},"E06":{"lines":[2116,2116],"byte_range":[39021,39322],"five":[301,1,0,0,"0608e171e5aa"]},"E07":{"lines":[2117,2117],"byte_range":[39322,39739],"five":[417,1,0,0,"64e119a035c4"]},"E08":{"lines":[2118,2118],"byte_range":[39739,40010],"five":[271,1,0,0,"7d774274d51b"]},"E09":{"lines":[2119,2119],"byte_range":[40010,40497],"five":[487,1,0,0,"f5fb005ade78"]},"E10":{"lines":[2120,2120],"byte_range":[40497,40966],"five":[469,1,0,0,"da9022208400"]},"E11":{"lines":[2121,2121],"byte_range":[40966,41451],"five":[485,1,0,0,"382c6da0627d"]},"E12":{"lines":[2122,2122],"byte_range":[41451,41810],"five":[359,1,0,0,"586cc5120b8e"]}},"B":{"E01":{"lines":[2116,2116],"byte_range":[37804,38063],"five":[259,1,0,0,"f758036ea976"]},"E02":{"lines":[2137,2137],"byte_range":[48303,48901],"five":[598,1,0,0,"d3d2f6ee9ce7"]},"E03":{"lines":[2158,2158],"byte_range":[105573,105856],"five":[283,1,0,0,"5234299945bf"]},"E04":{"lines":[2179,2179],"byte_range":[119888,120201],"five":[313,1,0,0,"46e850661941"]},"E05":{"lines":[2200,2200],"byte_range":[137518,137839],"five":[321,1,0,0,"1045570f0ec9"]},"E06":{"lines":[2221,2221],"byte_range":[159614,159981],"five":[367,1,0,0,"05e8bb69cef5"]},"E07":{"lines":[2242,2242],"byte_range":[180301,180798],"five":[497,1,0,0,"c5bfe868f2c1"]},"E08":{"lines":[2263,2263],"byte_range":[205868,206193],"five":[325,1,0,0,"2744019e3a38"]},"E09":{"lines":[2284,2284],"byte_range":[225126,225705],"five":[579,1,0,0,"c40dc9ebdabc"]},"E10":{"lines":[2305,2305],"byte_range":[250172,250733],"five":[561,1,0,0,"daba4a48db6b"]},"E11":{"lines":[2326,2326],"byte_range":[276932,277513],"five":[581,1,0,0,"a7ba8f14ff32"]},"E12":{"lines":[2347,2347],"byte_range":[308746,309179],"five":[433,1,0,0,"7c9f1566fdfc"]}}},"actual_uses":{"A":{"E01":{"line":2294,"byte_range":[220067,220071],"five":[4,0,0,0,"6de76db082a2"],"raw":"\"V0\"","inner":"\"V0\"","type":"str","value":"V0"},"E02":{"line":2295,"byte_range":[222447,222451],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E03":{"line":2296,"byte_range":[223334,223338],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E04":{"line":2297,"byte_range":[224219,224223],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E05":{"line":2298,"byte_range":[225308,225312],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E06":{"line":2299,"byte_range":[226313,226317],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E07":{"line":2300,"byte_range":[227485,227489],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E08":{"line":2301,"byte_range":[228522,228526],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E09":{"line":2302,"byte_range":[229484,229488],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E10":{"line":2303,"byte_range":[230681,230685],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E11":{"line":2304,"byte_range":[232144,232148],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E12":{"line":2305,"byte_range":[233440,233444],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null}},"B":{"E01":{"line":2130,"byte_range":[45875,45881],"five":[6,0,0,0,"8c3b403959a3"],"raw":"\\\"V0\\\"","inner":"\"V0\"","type":"str","value":"V0"},"E02":{"line":2151,"byte_range":[93010,93014],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E03":{"line":2172,"byte_range":[116469,116473],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E04":{"line":2193,"byte_range":[133394,133398],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E05":{"line":2214,"byte_range":[154518,154522],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E06":{"line":2235,"byte_range":[175579,175583],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E07":{"line":2256,"byte_range":[199971,199975],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E08":{"line":2277,"byte_range":[220697,220701],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E09":{"line":2298,"byte_range":[244566,244570],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E10":{"line":2319,"byte_range":[270872,270876],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E11":{"line":2340,"byte_range":[301695,301699],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E12":{"line":2361,"byte_range":[335018,335022],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null}}}}
  "C15": {"meaning":"V0@14 首缺，未访问 15 与 22。","counts":[12,1,11,1],"output":["V0",null,null,null,null,null,null,null,null,null,null,null],"terminal_first_cause":{"edge":"E02","key":["V0","R",14],"reason":"missing byte","step":5,"byte_step":4},"definitions":{"A":{"E01":{"lines":[2111,2111],"byte_range":[37569,37780],"five":[211,1,0,0,"1f19fb6395d6"]},"E02":{"lines":[2112,2112],"byte_range":[37780,38266],"five":[486,1,0,0,"470fd736b1f2"]},"E03":{"lines":[2113,2113],"byte_range":[38266,38497],"five":[231,1,0,0,"375fb25f6020"]},"E04":{"lines":[2114,2114],"byte_range":[38497,38756],"five":[259,1,0,0,"da1783ba427b"]},"E05":{"lines":[2115,2115],"byte_range":[38756,39021],"five":[265,1,0,0,"0e314e1fe2af"]},"E06":{"lines":[2116,2116],"byte_range":[39021,39322],"five":[301,1,0,0,"0608e171e5aa"]},"E07":{"lines":[2117,2117],"byte_range":[39322,39739],"five":[417,1,0,0,"64e119a035c4"]},"E08":{"lines":[2118,2118],"byte_range":[39739,40010],"five":[271,1,0,0,"7d774274d51b"]},"E09":{"lines":[2119,2119],"byte_range":[40010,40497],"five":[487,1,0,0,"f5fb005ade78"]},"E10":{"lines":[2120,2120],"byte_range":[40497,40966],"five":[469,1,0,0,"da9022208400"]},"E11":{"lines":[2121,2121],"byte_range":[40966,41451],"five":[485,1,0,0,"382c6da0627d"]},"E12":{"lines":[2122,2122],"byte_range":[41451,41810],"five":[359,1,0,0,"586cc5120b8e"]}},"B":{"E01":{"lines":[2116,2116],"byte_range":[37804,38063],"five":[259,1,0,0,"f758036ea976"]},"E02":{"lines":[2137,2137],"byte_range":[48303,48901],"five":[598,1,0,0,"d3d2f6ee9ce7"]},"E03":{"lines":[2158,2158],"byte_range":[105573,105856],"five":[283,1,0,0,"5234299945bf"]},"E04":{"lines":[2179,2179],"byte_range":[119888,120201],"five":[313,1,0,0,"46e850661941"]},"E05":{"lines":[2200,2200],"byte_range":[137518,137839],"five":[321,1,0,0,"1045570f0ec9"]},"E06":{"lines":[2221,2221],"byte_range":[159614,159981],"five":[367,1,0,0,"05e8bb69cef5"]},"E07":{"lines":[2242,2242],"byte_range":[180301,180798],"five":[497,1,0,0,"c5bfe868f2c1"]},"E08":{"lines":[2263,2263],"byte_range":[205868,206193],"five":[325,1,0,0,"2744019e3a38"]},"E09":{"lines":[2284,2284],"byte_range":[225126,225705],"five":[579,1,0,0,"c40dc9ebdabc"]},"E10":{"lines":[2305,2305],"byte_range":[250172,250733],"five":[561,1,0,0,"daba4a48db6b"]},"E11":{"lines":[2326,2326],"byte_range":[276932,277513],"five":[581,1,0,0,"a7ba8f14ff32"]},"E12":{"lines":[2347,2347],"byte_range":[308746,309179],"five":[433,1,0,0,"7c9f1566fdfc"]}}},"actual_uses":{"A":{"E01":{"line":2307,"byte_range":[233903,233907],"five":[4,0,0,0,"6de76db082a2"],"raw":"\"V0\"","inner":"\"V0\"","type":"str","value":"V0"},"E02":{"line":2308,"byte_range":[236086,236090],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E03":{"line":2309,"byte_range":[236969,236973],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E04":{"line":2310,"byte_range":[237850,237854],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E05":{"line":2311,"byte_range":[238935,238939],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E06":{"line":2312,"byte_range":[239936,239940],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E07":{"line":2313,"byte_range":[241104,241108],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E08":{"line":2314,"byte_range":[242137,242141],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E09":{"line":2315,"byte_range":[243095,243099],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E10":{"line":2316,"byte_range":[244288,244292],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E11":{"line":2317,"byte_range":[245747,245751],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E12":{"line":2318,"byte_range":[247039,247043],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null}},"B":{"E01":{"line":2131,"byte_range":[46442,46448],"five":[6,0,0,0,"8c3b403959a3"],"raw":"\\\"V0\\\"","inner":"\"V0\"","type":"str","value":"V0"},"E02":{"line":2152,"byte_range":[95798,95802],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E03":{"line":2173,"byte_range":[117371,117375],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E04":{"line":2194,"byte_range":[134471,134475],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E05":{"line":2215,"byte_range":[155840,155844],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E06":{"line":2236,"byte_range":[176800,176804],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E07":{"line":2257,"byte_range":[201465,201469],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E08":{"line":2278,"byte_range":[221850,221854],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E09":{"line":2299,"byte_range":[245852,245856],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E10":{"line":2320,"byte_range":[272313,272317],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E11":{"line":2341,"byte_range":[303465,303469],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E12":{"line":2362,"byte_range":[336525,336529],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null}}}}
  "C16": {"meaning":"768 使较小判断为假，实际按512块和 S=1 算簇。","counts":[12,12,0,12],"output":["V0",[768,1,32,2,17,1024,5],true,true,true,0,[768,1,512],true,[512,10,9,9],[2,0,32,17,0],[2,0,32,17,0],["AT_BRANCH_END",768,512,1,512,9,2,0,32,17,0]],"terminal_first_cause":null,"definitions":{"A":{"E01":{"lines":[2111,2111],"byte_range":[37569,37780],"five":[211,1,0,0,"1f19fb6395d6"]},"E02":{"lines":[2112,2112],"byte_range":[37780,38266],"five":[486,1,0,0,"470fd736b1f2"]},"E03":{"lines":[2113,2113],"byte_range":[38266,38497],"five":[231,1,0,0,"375fb25f6020"]},"E04":{"lines":[2114,2114],"byte_range":[38497,38756],"five":[259,1,0,0,"da1783ba427b"]},"E05":{"lines":[2115,2115],"byte_range":[38756,39021],"five":[265,1,0,0,"0e314e1fe2af"]},"E06":{"lines":[2116,2116],"byte_range":[39021,39322],"five":[301,1,0,0,"0608e171e5aa"]},"E07":{"lines":[2117,2117],"byte_range":[39322,39739],"five":[417,1,0,0,"64e119a035c4"]},"E08":{"lines":[2118,2118],"byte_range":[39739,40010],"five":[271,1,0,0,"7d774274d51b"]},"E09":{"lines":[2119,2119],"byte_range":[40010,40497],"five":[487,1,0,0,"f5fb005ade78"]},"E10":{"lines":[2120,2120],"byte_range":[40497,40966],"five":[469,1,0,0,"da9022208400"]},"E11":{"lines":[2121,2121],"byte_range":[40966,41451],"five":[485,1,0,0,"382c6da0627d"]},"E12":{"lines":[2122,2122],"byte_range":[41451,41810],"five":[359,1,0,0,"586cc5120b8e"]}},"B":{"E01":{"lines":[2116,2116],"byte_range":[37804,38063],"five":[259,1,0,0,"f758036ea976"]},"E02":{"lines":[2137,2137],"byte_range":[48303,48901],"five":[598,1,0,0,"d3d2f6ee9ce7"]},"E03":{"lines":[2158,2158],"byte_range":[105573,105856],"five":[283,1,0,0,"5234299945bf"]},"E04":{"lines":[2179,2179],"byte_range":[119888,120201],"five":[313,1,0,0,"46e850661941"]},"E05":{"lines":[2200,2200],"byte_range":[137518,137839],"five":[321,1,0,0,"1045570f0ec9"]},"E06":{"lines":[2221,2221],"byte_range":[159614,159981],"five":[367,1,0,0,"05e8bb69cef5"]},"E07":{"lines":[2242,2242],"byte_range":[180301,180798],"five":[497,1,0,0,"c5bfe868f2c1"]},"E08":{"lines":[2263,2263],"byte_range":[205868,206193],"five":[325,1,0,0,"2744019e3a38"]},"E09":{"lines":[2284,2284],"byte_range":[225126,225705],"five":[579,1,0,0,"c40dc9ebdabc"]},"E10":{"lines":[2305,2305],"byte_range":[250172,250733],"five":[561,1,0,0,"daba4a48db6b"]},"E11":{"lines":[2326,2326],"byte_range":[276932,277513],"five":[581,1,0,0,"a7ba8f14ff32"]},"E12":{"lines":[2347,2347],"byte_range":[308746,309179],"five":[433,1,0,0,"7c9f1566fdfc"]}}},"actual_uses":{"A":{"E01":{"line":2320,"byte_range":[247502,247506],"five":[4,0,0,0,"6de76db082a2"],"raw":"\"V0\"","inner":"\"V0\"","type":"str","value":"V0"},"E02":{"line":2321,"byte_range":[249932,249954],"five":[22,0,0,0,"8b9d8ee74bf1"],"raw":"[768,1,32,2,17,1024,5]","inner":"[768,1,32,2,17,1024,5]","type":"list","value":[768,1,32,2,17,1024,5]},"E03":{"line":2322,"byte_range":[250724,250728],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E04":{"line":2323,"byte_range":[251481,251485],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E05":{"line":2324,"byte_range":[252439,252443],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E06":{"line":2325,"byte_range":[253331,253332],"five":[1,0,0,0,"5feceb66ffc8"],"raw":"0","inner":"0","type":"int","value":0},"E07":{"line":2326,"byte_range":[254363,254374],"five":[11,0,0,0,"61a2b3d3ef6e"],"raw":"[768,1,512]","inner":"[768,1,512]","type":"list","value":[768,1,512]},"E08":{"line":2327,"byte_range":[255286,255290],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E09":{"line":2328,"byte_range":[256308,256320],"five":[12,0,0,0,"d6d8bccd3cef"],"raw":"[512,10,9,9]","inner":"[512,10,9,9]","type":"list","value":[512,10,9,9]},"E10":{"line":2329,"byte_range":[257543,257556],"five":[13,0,0,0,"253f87eba553"],"raw":"[2,0,32,17,0]","inner":"[2,0,32,17,0]","type":"list","value":[2,0,32,17,0]},"E11":{"line":2330,"byte_range":[258902,258915],"five":[13,0,0,0,"253f87eba553"],"raw":"[2,0,32,17,0]","inner":"[2,0,32,17,0]","type":"list","value":[2,0,32,17,0]},"E12":{"line":2331,"byte_range":[260265,260310],"five":[45,0,0,0,"491a67575f3e"],"raw":"[\"AT_BRANCH_END\",768,512,1,512,9,2,0,32,17,0]","inner":"[\"AT_BRANCH_END\",768,512,1,512,9,2,0,32,17,0]","type":"list","value":["AT_BRANCH_END",768,512,1,512,9,2,0,32,17,0]}},"B":{"E01":{"line":2132,"byte_range":[47009,47015],"five":[6,0,0,0,"8c3b403959a3"],"raw":"\\\"V0\\\"","inner":"\"V0\"","type":"str","value":"V0"},"E02":{"line":2153,"byte_range":[98893,98915],"five":[22,0,0,0,"8b9d8ee74bf1"],"raw":"[768,1,32,2,17,1024,5]","inner":"[768,1,32,2,17,1024,5]","type":"list","value":[768,1,32,2,17,1024,5]},"E03":{"line":2174,"byte_range":[118064,118068],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E04":{"line":2195,"byte_range":[135342,135346],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E05":{"line":2216,"byte_range":[156953,156957],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E06":{"line":2237,"byte_range":[177832,177833],"five":[1,0,0,0,"5feceb66ffc8"],"raw":"0","inner":"0","type":"int","value":0},"E07":{"line":2258,"byte_range":[202748,202759],"five":[11,0,0,0,"61a2b3d3ef6e"],"raw":"[768,1,512]","inner":"[768,1,512]","type":"list","value":[768,1,512]},"E08":{"line":2279,"byte_range":[222797,222801],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E09":{"line":2300,"byte_range":[247174,247186],"five":[12,0,0,0,"d6d8bccd3cef"],"raw":"[512,10,9,9]","inner":"[512,10,9,9]","type":"list","value":[512,10,9,9]},"E10":{"line":2321,"byte_range":[273718,273731],"five":[13,0,0,0,"253f87eba553"],"raw":"[2,0,32,17,0]","inner":"[2,0,32,17,0]","type":"list","value":[2,0,32,17,0]},"E11":{"line":2342,"byte_range":[305035,305048],"five":[13,0,0,0,"253f87eba553"],"raw":"[2,0,32,17,0]","inner":"[2,0,32,17,0]","type":"list","value":[2,0,32,17,0]},"E12":{"line":2363,"byte_range":[338019,338066],"five":[47,0,0,0,"13d45b22fe8a"],"raw":"[\\\"AT_BRANCH_END\\\",768,512,1,512,9,2,0,32,17,0]","inner":"[\"AT_BRANCH_END\",768,512,1,512,9,2,0,32,17,0]","type":"list","value":["AT_BRANCH_END",768,512,1,512,9,2,0,32,17,0]}}}}
  "C17": {"meaning":"所选 V1 独立供给各输入，X=21 因而保留初始位宽及根。","counts":[12,12,0,12],"output":["V1",[2048,2,9,1,21,1,17],true,true,true,0,[2048,2,512],true,[1024,11,10,10],[1,0,9,21,0],[1,0,9,21,0],["AT_BRANCH_END",2048,512,2,1024,10,1,0,9,21,0]],"terminal_first_cause":null,"definitions":{"A":{"E01":{"lines":[2111,2111],"byte_range":[37569,37780],"five":[211,1,0,0,"1f19fb6395d6"]},"E02":{"lines":[2112,2112],"byte_range":[37780,38266],"five":[486,1,0,0,"470fd736b1f2"]},"E03":{"lines":[2113,2113],"byte_range":[38266,38497],"five":[231,1,0,0,"375fb25f6020"]},"E04":{"lines":[2114,2114],"byte_range":[38497,38756],"five":[259,1,0,0,"da1783ba427b"]},"E05":{"lines":[2115,2115],"byte_range":[38756,39021],"five":[265,1,0,0,"0e314e1fe2af"]},"E06":{"lines":[2116,2116],"byte_range":[39021,39322],"five":[301,1,0,0,"0608e171e5aa"]},"E07":{"lines":[2117,2117],"byte_range":[39322,39739],"five":[417,1,0,0,"64e119a035c4"]},"E08":{"lines":[2118,2118],"byte_range":[39739,40010],"five":[271,1,0,0,"7d774274d51b"]},"E09":{"lines":[2119,2119],"byte_range":[40010,40497],"five":[487,1,0,0,"f5fb005ade78"]},"E10":{"lines":[2120,2120],"byte_range":[40497,40966],"five":[469,1,0,0,"da9022208400"]},"E11":{"lines":[2121,2121],"byte_range":[40966,41451],"five":[485,1,0,0,"382c6da0627d"]},"E12":{"lines":[2122,2122],"byte_range":[41451,41810],"five":[359,1,0,0,"586cc5120b8e"]}},"B":{"E01":{"lines":[2116,2116],"byte_range":[37804,38063],"five":[259,1,0,0,"f758036ea976"]},"E02":{"lines":[2137,2137],"byte_range":[48303,48901],"five":[598,1,0,0,"d3d2f6ee9ce7"]},"E03":{"lines":[2158,2158],"byte_range":[105573,105856],"five":[283,1,0,0,"5234299945bf"]},"E04":{"lines":[2179,2179],"byte_range":[119888,120201],"five":[313,1,0,0,"46e850661941"]},"E05":{"lines":[2200,2200],"byte_range":[137518,137839],"five":[321,1,0,0,"1045570f0ec9"]},"E06":{"lines":[2221,2221],"byte_range":[159614,159981],"five":[367,1,0,0,"05e8bb69cef5"]},"E07":{"lines":[2242,2242],"byte_range":[180301,180798],"five":[497,1,0,0,"c5bfe868f2c1"]},"E08":{"lines":[2263,2263],"byte_range":[205868,206193],"five":[325,1,0,0,"2744019e3a38"]},"E09":{"lines":[2284,2284],"byte_range":[225126,225705],"five":[579,1,0,0,"c40dc9ebdabc"]},"E10":{"lines":[2305,2305],"byte_range":[250172,250733],"five":[561,1,0,0,"daba4a48db6b"]},"E11":{"lines":[2326,2326],"byte_range":[276932,277513],"five":[581,1,0,0,"a7ba8f14ff32"]},"E12":{"lines":[2347,2347],"byte_range":[308746,309179],"five":[433,1,0,0,"7c9f1566fdfc"]}}},"actual_uses":{"A":{"E01":{"line":2333,"byte_range":[261096,261100],"five":[4,0,0,0,"096337596d2a"],"raw":"\"V1\"","inner":"\"V1\"","type":"str","value":"V1"},"E02":{"line":2334,"byte_range":[263522,263542],"five":[20,0,0,0,"d1a29952da36"],"raw":"[2048,2,9,1,21,1,17]","inner":"[2048,2,9,1,21,1,17]","type":"list","value":[2048,2,9,1,21,1,17]},"E03":{"line":2335,"byte_range":[264309,264313],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E04":{"line":2336,"byte_range":[265066,265070],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E05":{"line":2337,"byte_range":[266024,266028],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E06":{"line":2338,"byte_range":[266916,266917],"five":[1,0,0,0,"5feceb66ffc8"],"raw":"0","inner":"0","type":"int","value":0},"E07":{"line":2339,"byte_range":[267950,267962],"five":[12,0,0,0,"39ab93811c50"],"raw":"[2048,2,512]","inner":"[2048,2,512]","type":"list","value":[2048,2,512]},"E08":{"line":2340,"byte_range":[268876,268880],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E09":{"line":2341,"byte_range":[269904,269919],"five":[15,0,0,0,"1f3696286966"],"raw":"[1024,11,10,10]","inner":"[1024,11,10,10]","type":"list","value":[1024,11,10,10]},"E10":{"line":2342,"byte_range":[271143,271155],"five":[12,0,0,0,"293ae7fb2a62"],"raw":"[1,0,9,21,0]","inner":"[1,0,9,21,0]","type":"list","value":[1,0,9,21,0]},"E11":{"line":2343,"byte_range":[272499,272511],"five":[12,0,0,0,"293ae7fb2a62"],"raw":"[1,0,9,21,0]","inner":"[1,0,9,21,0]","type":"list","value":[1,0,9,21,0]},"E12":{"line":2344,"byte_range":[273863,273910],"five":[47,0,0,0,"baa1516066ed"],"raw":"[\"AT_BRANCH_END\",2048,512,2,1024,10,1,0,9,21,0]","inner":"[\"AT_BRANCH_END\",2048,512,2,1024,10,1,0,9,21,0]","type":"list","value":["AT_BRANCH_END",2048,512,2,1024,10,1,0,9,21,0]}},"B":{"E01":{"line":2133,"byte_range":[47576,47582],"five":[6,0,0,0,"df55839965bd"],"raw":"\\\"V1\\\"","inner":"\"V1\"","type":"str","value":"V1"},"E02":{"line":2154,"byte_range":[102074,102094],"five":[20,0,0,0,"d1a29952da36"],"raw":"[2048,2,9,1,21,1,17]","inner":"[2048,2,9,1,21,1,17]","type":"list","value":[2048,2,9,1,21,1,17]},"E03":{"line":2175,"byte_range":[118810,118814],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E04":{"line":2196,"byte_range":[136267,136271],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E05":{"line":2217,"byte_range":[158120,158124],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E06":{"line":2238,"byte_range":[178911,178912],"five":[1,0,0,0,"5feceb66ffc8"],"raw":"0","inner":"0","type":"int","value":0},"E07":{"line":2259,"byte_range":[204101,204113],"five":[12,0,0,0,"39ab93811c50"],"raw":"[2048,2,512]","inner":"[2048,2,512]","type":"list","value":[2048,2,512]},"E08":{"line":2280,"byte_range":[223799,223803],"five":[4,0,0,0,"b5bea41b6c62"],"raw":"true","inner":"true","type":"bool","value":true},"E09":{"line":2301,"byte_range":[248576,248591],"five":[15,0,0,0,"1f3696286966"],"raw":"[1024,11,10,10]","inner":"[1024,11,10,10]","type":"list","value":[1024,11,10,10]},"E10":{"line":2322,"byte_range":[275193,275205],"five":[12,0,0,0,"293ae7fb2a62"],"raw":"[1,0,9,21,0]","inner":"[1,0,9,21,0]","type":"list","value":[1,0,9,21,0]},"E11":{"line":2343,"byte_range":[306676,306688],"five":[12,0,0,0,"293ae7fb2a62"],"raw":"[1,0,9,21,0]","inner":"[1,0,9,21,0]","type":"list","value":[1,0,9,21,0]},"E12":{"line":2364,"byte_range":[339938,339987],"five":[49,0,0,0,"8f452ee369e7"],"raw":"[\\\"AT_BRANCH_END\\\",2048,512,2,1024,10,1,0,9,21,0]","inner":"[\"AT_BRANCH_END\",2048,512,2,1024,10,1,0,9,21,0]","type":"list","value":["AT_BRANCH_END",2048,512,2,1024,10,1,0,9,21,0]}}}}
  "C18": {"meaning":"V1 的 Z 最后一字节缺失，同址 V0 另有数据。","counts":[12,1,11,1],"output":["V1",null,null,null,null,null,null,null,null,null,null,null],"terminal_first_cause":{"edge":"E02","key":["V1","Z",47],"reason":"missing byte","step":17,"byte_step":16},"definitions":{"A":{"E01":{"lines":[2111,2111],"byte_range":[37569,37780],"five":[211,1,0,0,"1f19fb6395d6"]},"E02":{"lines":[2112,2112],"byte_range":[37780,38266],"five":[486,1,0,0,"470fd736b1f2"]},"E03":{"lines":[2113,2113],"byte_range":[38266,38497],"five":[231,1,0,0,"375fb25f6020"]},"E04":{"lines":[2114,2114],"byte_range":[38497,38756],"five":[259,1,0,0,"da1783ba427b"]},"E05":{"lines":[2115,2115],"byte_range":[38756,39021],"five":[265,1,0,0,"0e314e1fe2af"]},"E06":{"lines":[2116,2116],"byte_range":[39021,39322],"five":[301,1,0,0,"0608e171e5aa"]},"E07":{"lines":[2117,2117],"byte_range":[39322,39739],"five":[417,1,0,0,"64e119a035c4"]},"E08":{"lines":[2118,2118],"byte_range":[39739,40010],"five":[271,1,0,0,"7d774274d51b"]},"E09":{"lines":[2119,2119],"byte_range":[40010,40497],"five":[487,1,0,0,"f5fb005ade78"]},"E10":{"lines":[2120,2120],"byte_range":[40497,40966],"five":[469,1,0,0,"da9022208400"]},"E11":{"lines":[2121,2121],"byte_range":[40966,41451],"five":[485,1,0,0,"382c6da0627d"]},"E12":{"lines":[2122,2122],"byte_range":[41451,41810],"five":[359,1,0,0,"586cc5120b8e"]}},"B":{"E01":{"lines":[2116,2116],"byte_range":[37804,38063],"five":[259,1,0,0,"f758036ea976"]},"E02":{"lines":[2137,2137],"byte_range":[48303,48901],"five":[598,1,0,0,"d3d2f6ee9ce7"]},"E03":{"lines":[2158,2158],"byte_range":[105573,105856],"five":[283,1,0,0,"5234299945bf"]},"E04":{"lines":[2179,2179],"byte_range":[119888,120201],"five":[313,1,0,0,"46e850661941"]},"E05":{"lines":[2200,2200],"byte_range":[137518,137839],"five":[321,1,0,0,"1045570f0ec9"]},"E06":{"lines":[2221,2221],"byte_range":[159614,159981],"five":[367,1,0,0,"05e8bb69cef5"]},"E07":{"lines":[2242,2242],"byte_range":[180301,180798],"five":[497,1,0,0,"c5bfe868f2c1"]},"E08":{"lines":[2263,2263],"byte_range":[205868,206193],"five":[325,1,0,0,"2744019e3a38"]},"E09":{"lines":[2284,2284],"byte_range":[225126,225705],"five":[579,1,0,0,"c40dc9ebdabc"]},"E10":{"lines":[2305,2305],"byte_range":[250172,250733],"five":[561,1,0,0,"daba4a48db6b"]},"E11":{"lines":[2326,2326],"byte_range":[276932,277513],"five":[581,1,0,0,"a7ba8f14ff32"]},"E12":{"lines":[2347,2347],"byte_range":[308746,309179],"five":[433,1,0,0,"7c9f1566fdfc"]}}},"actual_uses":{"A":{"E01":{"line":2346,"byte_range":[274698,274702],"five":[4,0,0,0,"096337596d2a"],"raw":"\"V1\"","inner":"\"V1\"","type":"str","value":"V1"},"E02":{"line":2347,"byte_range":[277163,277167],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E03":{"line":2348,"byte_range":[278050,278054],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E04":{"line":2349,"byte_range":[278935,278939],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E05":{"line":2350,"byte_range":[280024,280028],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E06":{"line":2351,"byte_range":[281029,281033],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E07":{"line":2352,"byte_range":[282201,282205],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E08":{"line":2353,"byte_range":[283238,283242],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E09":{"line":2354,"byte_range":[284200,284204],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E10":{"line":2355,"byte_range":[285397,285401],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E11":{"line":2356,"byte_range":[286860,286864],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E12":{"line":2357,"byte_range":[288156,288160],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null}},"B":{"E01":{"line":2134,"byte_range":[48143,48149],"five":[6,0,0,0,"df55839965bd"],"raw":"\\\"V1\\\"","inner":"\"V1\"","type":"str","value":"V1"},"E02":{"line":2155,"byte_range":[105294,105298],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E03":{"line":2176,"byte_range":[119770,119774],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E04":{"line":2197,"byte_range":[137402,137406],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E05":{"line":2218,"byte_range":[159500,159504],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E06":{"line":2239,"byte_range":[180183,180187],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E07":{"line":2260,"byte_range":[205669,205673],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E08":{"line":2281,"byte_range":[225010,225014],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E09":{"line":2302,"byte_range":[249942,249946],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E10":{"line":2323,"byte_range":[276708,276712],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E11":{"line":2344,"byte_range":[308520,308524],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null},"E12":{"line":2365,"byte_range":[341875,341879],"five":[4,0,0,0,"74234e98afe7"],"raw":"null","inner":"null","type":"null","value":null}}}}
~~~

~~~yaml
T_own_96_cells:
  "A.C02.E01": {"key":["cells","C02","E01","output"],"line":{"lines":[2138,2138],"byte_range":[55546,56009],"five":[463,1,0,0,"fbbe44c9bc6f"]},"definition":{"lines":[2111,2111],"byte_range":[37569,37780],"five":[211,1,0,0,"1f19fb6395d6"]},"arrow":{"lines":[2111,2111],"byte_range":[37569,37780],"five":[211,1,0,0,"1f19fb6395d6"]},"payload":{"line":2138,"byte_range":[55555,56008],"five":[453,0,0,0,"7197614c9ab6"]},"payload_sha":"7197614c9ab6","output":{"line":2138,"byte_range":[55909,55913],"five":[4,0,0,0,"6de76db082a2"],"type":"str","value":"V0"},"type":["view"],"units":["id"],"events":[{"kind":"RESULT","value":"V0","type":"str"}],"cause":null,"view":"V0","access":[{"step":1,"key":"scenario.selected","state":"OBTAINED","value":"V0"}]}
  "B.C02.E01": {"key":["arrow","E01","case_C02","output"],"line":{"lines":[2118,2118],"byte_range":[38630,39197],"five":[567,1,0,0,"e95363908afc"]},"definition":{"lines":[2116,2116],"byte_range":[37804,38063],"five":[259,1,0,0,"f758036ea976"]},"arrow":{"lines":[2115,2116],"byte_range":[37774,38063],"five":[289,2,0,0,"b80a39e3fec8"]},"payload":{"line":2118,"byte_range":[38643,39195],"five":[552,0,0,0,"f77ff70e7aac"]},"payload_sha":"572b055cb665","output":{"line":2118,"byte_range":[39071,39077],"five":[6,0,0,0,"8c3b403959a3"],"type":"str","value":"V0"},"type":["view"],"units":["id"],"events":[{"kind":"RESULT","value":"V0","type":"str"}],"cause":null,"view":"V0","access":[{"step":1,"key":"scenario.selected","state":"OBTAINED","value":"V0"}]}
  "A.C02.E02": {"key":["cells","C02","E02","output"],"line":{"lines":[2139,2139],"byte_range":[56009,58627],"five":[2618,1,0,0,"939871efec64"]},"definition":{"lines":[2112,2112],"byte_range":[37780,38266],"five":[486,1,0,0,"470fd736b1f2"]},"arrow":{"lines":[2112,2112],"byte_range":[37780,38266],"five":[486,1,0,0,"470fd736b1f2"]},"payload":{"line":2139,"byte_range":[56018,58626],"five":[2608,0,0,0,"66c6f38945f4"]},"payload_sha":"66c6f38945f4","output":{"line":2139,"byte_range":[58339,58361],"five":[22,0,0,0,"2c0517b19414"],"type":"list","value":[4096,8,32,2,0,1024,5]},"type":["u16","u8","u16","u8","u16","u32","u32"],"units":["bytes per logical sector","sectors per cluster","sectors","copies","sectors per copy","sectors per copy","cluster number"],"events":[{"kind":"RESULT","value":[4096,8,32,2,0,1024,5],"type":"list"}],"cause":null,"view":"V0","access":[{"step":1,"key":"E01","state":"OBTAINED","value":"V0","source":{"line":2138,"byte_range":[55909,55913],"five":[4,0,0,0,"6de76db082a2"],"type":"str","value":"V0","key":["cells","C02","E01","output"]}},{"step":2,"key":["V0","L",11],"state":"OBTAINED","value":0,"input_key":["scenario_inputs","C02","physical_bytes","V0",0,1],"byte_offset":11,"input_span":{"line":2093,"byte_range":[32222,32223],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}},{"step":3,"key":["V0","L",12],"state":"OBTAINED","value":16,"input_key":["scenario_inputs","C02","physical_bytes","V0",1,1],"byte_offset":12,"input_span":{"line":2093,"byte_range":[32229,32231],"five":[2,0,0,0,"b17ef6d19c7a"],"type":"int","value":16}},{"step":4,"key":["V0","S",13],"state":"OBTAINED","value":8,"input_key":["scenario_inputs","C02","physical_bytes","V0",2,1],"byte_offset":13,"input_span":{"line":2093,"byte_range":[32237,32238],"five":[1,0,0,0,"2c624232cdd2"],"type":"int","value":8}},{"step":5,"key":["V0","R",14],"state":"OBTAINED","value":32,"input_key":["scenario_inputs","C02","physical_bytes","V0",3,1],"byte_offset":14,"input_span":{"line":2093,"byte_range":[32244,32246],"five":[2,0,0,0,"e29c9c180c62"],"type":"int","value":32}},{"step":6,"key":["V0","R",15],"state":"OBTAINED","value":0,"input_key":["scenario_inputs","C02","physical_bytes","V0",4,1],"byte_offset":15,"input_span":{"line":2093,"byte_range":[32252,32253],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}},{"step":7,"key":["V0","F",16],"state":"OBTAINED","value":2,"input_key":["scenario_inputs","C02","physical_bytes","V0",5,1],"byte_offset":16,"input_span":{"line":2093,"byte_range":[32259,32260],"five":[1,0,0,0,"d4735e3a265e"],"type":"int","value":2}},{"step":8,"key":["V0","X",22],"state":"OBTAINED","value":0,"input_key":["scenario_inputs","C02","physical_bytes","V0",6,1],"byte_offset":22,"input_span":{"line":2093,"byte_range":[32266,32267],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}},{"step":9,"key":["V0","X",23],"state":"OBTAINED","value":0,"input_key":["scenario_inputs","C02","physical_bytes","V0",7,1],"byte_offset":23,"input_span":{"line":2093,"byte_range":[32273,32274],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}},{"step":10,"key":["V0","Y",36],"state":"OBTAINED","value":0,"input_key":["scenario_inputs","C02","physical_bytes","V0",8,1],"byte_offset":36,"input_span":{"line":2093,"byte_range":[32280,32281],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}},{"step":11,"key":["V0","Y",37],"state":"OBTAINED","value":4,"input_key":["scenario_inputs","C02","physical_bytes","V0",9,1],"byte_offset":37,"input_span":{"line":2093,"byte_range":[32287,32288],"five":[1,0,0,0,"4b227777d4dd"],"type":"int","value":4}},{"step":12,"key":["V0","Y",38],"state":"OBTAINED","value":0,"input_key":["scenario_inputs","C02","physical_bytes","V0",10,1],"byte_offset":38,"input_span":{"line":2093,"byte_range":[32294,32295],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}},{"step":13,"key":["V0","Y",39],"state":"OBTAINED","value":0,"input_key":["scenario_inputs","C02","physical_bytes","V0",11,1],"byte_offset":39,"input_span":{"line":2093,"byte_range":[32301,32302],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}},{"step":14,"key":["V0","Z",44],"state":"OBTAINED","value":5,"input_key":["scenario_inputs","C02","physical_bytes","V0",12,1],"byte_offset":44,"input_span":{"line":2093,"byte_range":[32308,32309],"five":[1,0,0,0,"ef2d127de37b"],"type":"int","value":5}},{"step":15,"key":["V0","Z",45],"state":"OBTAINED","value":0,"input_key":["scenario_inputs","C02","physical_bytes","V0",13,1],"byte_offset":45,"input_span":{"line":2093,"byte_range":[32315,32316],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}},{"step":16,"key":["V0","Z",46],"state":"OBTAINED","value":0,"input_key":["scenario_inputs","C02","physical_bytes","V0",14,1],"byte_offset":46,"input_span":{"line":2093,"byte_range":[32322,32323],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}},{"step":17,"key":["V0","Z",47],"state":"OBTAINED","value":0,"input_key":["scenario_inputs","C02","physical_bytes","V0",15,1],"byte_offset":47,"input_span":{"line":2093,"byte_range":[32329,32330],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}}]}
  "B.C02.E02": {"key":["arrow","E02","case_C02","output"],"line":{"lines":[2139,2139],"byte_range":[52080,55266],"five":[3186,1,0,0,"69caab8b37b3"]},"definition":{"lines":[2137,2137],"byte_range":[48303,48901],"five":[598,1,0,0,"d3d2f6ee9ce7"]},"arrow":{"lines":[2136,2137],"byte_range":[48273,48901],"five":[628,2,0,0,"d20b72410c68"]},"payload":{"line":2139,"byte_range":[52093,55264],"five":[3171,0,0,0,"4f60c39d63fe"]},"payload_sha":"6f5c4e6f1e17","output":{"line":2139,"byte_range":[54932,54954],"five":[22,0,0,0,"2c0517b19414"],"type":"list","value":[4096,8,32,2,0,1024,5]},"type":["u16","u8","u16","u8","u16","u32","u32"],"units":["bytes per logical sector","sectors per cluster","sectors","copies","sectors per copy","sectors per copy","cluster number"],"events":[{"kind":"RESULT","value":[4096,8,32,2,0,1024,5],"type":"list"}],"cause":null,"view":"V0","access":[{"step":1,"key":"E01","state":"OBTAINED","value":"V0","source":{"line":2118,"byte_range":[39071,39077],"five":[6,0,0,0,"8c3b403959a3"],"type":"str","value":"V0","key":["arrow","E01","case_C02","output"]}},{"step":2,"key":["V0","L",11],"state":"OBTAINED","value":0,"input_key":["input_comment","C02","physical_bytes","V0",0,1],"byte_offset":11,"input_span":{"line":2098,"byte_range":[32312,32313],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}},{"step":3,"key":["V0","L",12],"state":"OBTAINED","value":16,"input_key":["input_comment","C02","physical_bytes","V0",1,1],"byte_offset":12,"input_span":{"line":2098,"byte_range":[32319,32321],"five":[2,0,0,0,"b17ef6d19c7a"],"type":"int","value":16}},{"step":4,"key":["V0","S",13],"state":"OBTAINED","value":8,"input_key":["input_comment","C02","physical_bytes","V0",2,1],"byte_offset":13,"input_span":{"line":2098,"byte_range":[32327,32328],"five":[1,0,0,0,"2c624232cdd2"],"type":"int","value":8}},{"step":5,"key":["V0","R",14],"state":"OBTAINED","value":32,"input_key":["input_comment","C02","physical_bytes","V0",3,1],"byte_offset":14,"input_span":{"line":2098,"byte_range":[32334,32336],"five":[2,0,0,0,"e29c9c180c62"],"type":"int","value":32}},{"step":6,"key":["V0","R",15],"state":"OBTAINED","value":0,"input_key":["input_comment","C02","physical_bytes","V0",4,1],"byte_offset":15,"input_span":{"line":2098,"byte_range":[32342,32343],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}},{"step":7,"key":["V0","F",16],"state":"OBTAINED","value":2,"input_key":["input_comment","C02","physical_bytes","V0",5,1],"byte_offset":16,"input_span":{"line":2098,"byte_range":[32349,32350],"five":[1,0,0,0,"d4735e3a265e"],"type":"int","value":2}},{"step":8,"key":["V0","X",22],"state":"OBTAINED","value":0,"input_key":["input_comment","C02","physical_bytes","V0",6,1],"byte_offset":22,"input_span":{"line":2098,"byte_range":[32356,32357],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}},{"step":9,"key":["V0","X",23],"state":"OBTAINED","value":0,"input_key":["input_comment","C02","physical_bytes","V0",7,1],"byte_offset":23,"input_span":{"line":2098,"byte_range":[32363,32364],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}},{"step":10,"key":["V0","Y",36],"state":"OBTAINED","value":0,"input_key":["input_comment","C02","physical_bytes","V0",8,1],"byte_offset":36,"input_span":{"line":2098,"byte_range":[32370,32371],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}},{"step":11,"key":["V0","Y",37],"state":"OBTAINED","value":4,"input_key":["input_comment","C02","physical_bytes","V0",9,1],"byte_offset":37,"input_span":{"line":2098,"byte_range":[32377,32378],"five":[1,0,0,0,"4b227777d4dd"],"type":"int","value":4}},{"step":12,"key":["V0","Y",38],"state":"OBTAINED","value":0,"input_key":["input_comment","C02","physical_bytes","V0",10,1],"byte_offset":38,"input_span":{"line":2098,"byte_range":[32384,32385],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}},{"step":13,"key":["V0","Y",39],"state":"OBTAINED","value":0,"input_key":["input_comment","C02","physical_bytes","V0",11,1],"byte_offset":39,"input_span":{"line":2098,"byte_range":[32391,32392],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}},{"step":14,"key":["V0","Z",44],"state":"OBTAINED","value":5,"input_key":["input_comment","C02","physical_bytes","V0",12,1],"byte_offset":44,"input_span":{"line":2098,"byte_range":[32398,32399],"five":[1,0,0,0,"ef2d127de37b"],"type":"int","value":5}},{"step":15,"key":["V0","Z",45],"state":"OBTAINED","value":0,"input_key":["input_comment","C02","physical_bytes","V0",13,1],"byte_offset":45,"input_span":{"line":2098,"byte_range":[32405,32406],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}},{"step":16,"key":["V0","Z",46],"state":"OBTAINED","value":0,"input_key":["input_comment","C02","physical_bytes","V0",14,1],"byte_offset":46,"input_span":{"line":2098,"byte_range":[32412,32413],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}},{"step":17,"key":["V0","Z",47],"state":"OBTAINED","value":0,"input_key":["input_comment","C02","physical_bytes","V0",15,1],"byte_offset":47,"input_span":{"line":2098,"byte_range":[32419,32420],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}}]}
  "A.C02.E03": {"key":["cells","C02","E03","output"],"line":{"lines":[2140,2140],"byte_range":[58627,59239],"five":[612,1,0,0,"6a2b8a2469fd"]},"definition":{"lines":[2113,2113],"byte_range":[38266,38497],"five":[231,1,0,0,"375fb25f6020"]},"arrow":{"lines":[2113,2113],"byte_range":[38266,38497],"five":[231,1,0,0,"375fb25f6020"]},"payload":{"line":2140,"byte_range":[58636,59238],"five":[602,0,0,0,"d1a4c9223428"]},"payload_sha":"d1a4c9223428","output":{"line":2140,"byte_range":[59131,59135],"five":[4,0,0,0,"b5bea41b6c62"],"type":"bool","value":true},"type":["bool"],"units":["predicate"],"events":[{"kind":"RESULT","value":true,"type":"bool"}],"cause":null,"view":"V0","access":[{"step":1,"key":"E02.R","state":"OBTAINED","value":32,"source":{"line":2139,"byte_range":[58347,58349],"five":[2,0,0,0,"e29c9c180c62"],"type":"int","value":32,"key":["cells","C02","E02","output",2]}}]}
  "B.C02.E03": {"key":["arrow","E03","case_C02","output"],"line":{"lines":[2160,2160],"byte_range":[106603,107350],"five":[747,1,0,0,"2135279b963b"]},"definition":{"lines":[2158,2158],"byte_range":[105573,105856],"five":[283,1,0,0,"5234299945bf"]},"arrow":{"lines":[2157,2158],"byte_range":[105542,105856],"five":[314,2,0,0,"8c2d1a4afb97"]},"payload":{"line":2160,"byte_range":[106616,107348],"five":[732,0,0,0,"7f5e9fce311f"]},"payload_sha":"a6c76bf391ec","output":{"line":2160,"byte_range":[107220,107224],"five":[4,0,0,0,"b5bea41b6c62"],"type":"bool","value":true},"type":["bool"],"units":["predicate"],"events":[{"kind":"RESULT","value":true,"type":"bool"}],"cause":null,"view":"V0","access":[{"step":1,"key":"E02.R","state":"OBTAINED","value":32,"source":{"line":2139,"byte_range":[54940,54942],"five":[2,0,0,0,"e29c9c180c62"],"type":"int","value":32,"key":["arrow","E02","case_C02","output",2]}}]}
  "A.C02.E04": {"key":["cells","C02","E04","output"],"line":{"lines":[2141,2141],"byte_range":[59239,59996],"five":[757,1,0,0,"9653b42725eb"]},"definition":{"lines":[2114,2114],"byte_range":[38497,38756],"five":[259,1,0,0,"da1783ba427b"]},"arrow":{"lines":[2114,2114],"byte_range":[38497,38756],"five":[259,1,0,0,"da1783ba427b"]},"payload":{"line":2141,"byte_range":[59248,59995],"five":[747,0,0,0,"7d67e46b1997"]},"payload_sha":"7d67e46b1997","output":{"line":2141,"byte_range":[59888,59892],"five":[4,0,0,0,"b5bea41b6c62"],"type":"bool","value":true},"type":["bool"],"units":["predicate"],"events":[{"kind":"RESULT","value":true,"type":"bool"}],"cause":null,"view":"V0","access":[{"step":1,"key":"E03","state":"OBTAINED","value":true,"source":{"line":2140,"byte_range":[59131,59135],"five":[4,0,0,0,"b5bea41b6c62"],"type":"bool","value":true,"key":["cells","C02","E03","output"]}},{"step":2,"key":"E02.F","state":"OBTAINED","value":2,"source":{"line":2139,"byte_range":[58350,58351],"five":[1,0,0,0,"d4735e3a265e"],"type":"int","value":2,"key":["cells","C02","E02","output",3]}}]}
  "B.C02.E04": {"key":["arrow","E04","case_C02","output"],"line":{"lines":[2181,2181],"byte_range":[121126,122051],"five":[925,1,0,0,"1f9db75cfede"]},"definition":{"lines":[2179,2179],"byte_range":[119888,120201],"five":[313,1,0,0,"46e850661941"]},"arrow":{"lines":[2178,2179],"byte_range":[119850,120201],"five":[351,2,0,0,"f17d40e6613b"]},"payload":{"line":2181,"byte_range":[121139,122049],"five":[910,0,0,0,"e5f0e2b476f6"]},"payload_sha":"e809db94c44c","output":{"line":2181,"byte_range":[121921,121925],"five":[4,0,0,0,"b5bea41b6c62"],"type":"bool","value":true},"type":["bool"],"units":["predicate"],"events":[{"kind":"RESULT","value":true,"type":"bool"}],"cause":null,"view":"V0","access":[{"step":1,"key":"E03","state":"OBTAINED","value":true,"source":{"line":2160,"byte_range":[107220,107224],"five":[4,0,0,0,"b5bea41b6c62"],"type":"bool","value":true,"key":["arrow","E03","case_C02","output"]}},{"step":2,"key":"E02.F","state":"OBTAINED","value":2,"source":{"line":2139,"byte_range":[54943,54944],"five":[1,0,0,0,"d4735e3a265e"],"type":"int","value":2,"key":["arrow","E02","case_C02","output",3]}}]}
  "A.C02.E05": {"key":["cells","C02","E05","output"],"line":{"lines":[2142,2142],"byte_range":[59996,60953],"five":[957,1,0,0,"120ad69caf2c"]},"definition":{"lines":[2115,2115],"byte_range":[38756,39021],"five":[265,1,0,0,"0e314e1fe2af"]},"arrow":{"lines":[2115,2115],"byte_range":[38756,39021],"five":[265,1,0,0,"0e314e1fe2af"]},"payload":{"line":2142,"byte_range":[60005,60952],"five":[947,0,0,0,"d5d378d57b11"]},"payload_sha":"d5d378d57b11","output":{"line":2142,"byte_range":[60845,60849],"five":[4,0,0,0,"b5bea41b6c62"],"type":"bool","value":true},"type":["bool"],"units":["predicate"],"events":[{"kind":"RESULT","value":true,"type":"bool"}],"cause":null,"view":"V0","access":[{"step":1,"key":"E04","state":"OBTAINED","value":true,"source":{"line":2141,"byte_range":[59888,59892],"five":[4,0,0,0,"b5bea41b6c62"],"type":"bool","value":true,"key":["cells","C02","E04","output"]}},{"step":2,"key":"E02.X","state":"OBTAINED","value":0,"source":{"line":2139,"byte_range":[58352,58353],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0,"key":["cells","C02","E02","output",4]}},{"step":3,"key":"E02.Y","state":"OBTAINED","value":1024,"source":{"line":2139,"byte_range":[58354,58358],"five":[4,0,0,0,"e39eef82f61b"],"type":"int","value":1024,"key":["cells","C02","E02","output",5]}}]}
  "B.C02.E05": {"key":["arrow","E05","case_C02","output"],"line":{"lines":[2202,2202],"byte_range":[139005,140171],"five":[1166,1,0,0,"1d98388d1f36"]},"definition":{"lines":[2200,2200],"byte_range":[137518,137839],"five":[321,1,0,0,"1045570f0ec9"]},"arrow":{"lines":[2199,2200],"byte_range":[137482,137839],"five":[357,2,0,0,"5c65eab6a9c6"]},"payload":{"line":2202,"byte_range":[139018,140169],"five":[1151,0,0,0,"4464918564e9"]},"payload_sha":"ca2da7e787ef","output":{"line":2202,"byte_range":[140041,140045],"five":[4,0,0,0,"b5bea41b6c62"],"type":"bool","value":true},"type":["bool"],"units":["predicate"],"events":[{"kind":"RESULT","value":true,"type":"bool"}],"cause":null,"view":"V0","access":[{"step":1,"key":"E04","state":"OBTAINED","value":true,"source":{"line":2181,"byte_range":[121921,121925],"five":[4,0,0,0,"b5bea41b6c62"],"type":"bool","value":true,"key":["arrow","E04","case_C02","output"]}},{"step":2,"key":"E02.X","state":"OBTAINED","value":0,"source":{"line":2139,"byte_range":[54945,54946],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0,"key":["arrow","E02","case_C02","output",4]}},{"step":3,"key":"E02.Y","state":"OBTAINED","value":1024,"source":{"line":2139,"byte_range":[54947,54951],"five":[4,0,0,0,"e39eef82f61b"],"type":"int","value":1024,"key":["arrow","E02","case_C02","output",5]}}]}
  "A.C02.E06": {"key":["cells","C02","E06","output"],"line":{"lines":[2143,2143],"byte_range":[60953,61839],"five":[886,1,0,0,"0227192aca6e"]},"definition":{"lines":[2116,2116],"byte_range":[39021,39322],"five":[301,1,0,0,"0608e171e5aa"]},"arrow":{"lines":[2116,2116],"byte_range":[39021,39322],"five":[301,1,0,0,"0608e171e5aa"]},"payload":{"line":2143,"byte_range":[60962,61838],"five":[876,0,0,0,"9f926e5aa2ea"]},"payload_sha":"9f926e5aa2ea","output":{"line":2143,"byte_range":[61737,61738],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0},"type":["int"],"units":["return code"],"events":[{"kind":"RESULT","value":0,"type":"int"}],"cause":null,"view":"V0","access":[{"step":1,"key":"E03","state":"OBTAINED","value":true,"source":{"line":2140,"byte_range":[59131,59135],"five":[4,0,0,0,"b5bea41b6c62"],"type":"bool","value":true,"key":["cells","C02","E03","output"]}},{"step":2,"key":"E04","state":"OBTAINED","value":true,"source":{"line":2141,"byte_range":[59888,59892],"five":[4,0,0,0,"b5bea41b6c62"],"type":"bool","value":true,"key":["cells","C02","E04","output"]}},{"step":3,"key":"E05","state":"OBTAINED","value":true,"source":{"line":2142,"byte_range":[60845,60849],"five":[4,0,0,0,"b5bea41b6c62"],"type":"bool","value":true,"key":["cells","C02","E05","output"]}}]}
  "B.C02.E06": {"key":["arrow","E06","case_C02","output"],"line":{"lines":[2223,2223],"byte_range":[161060,162139],"five":[1079,1,0,0,"819445e84a19"]},"definition":{"lines":[2221,2221],"byte_range":[159614,159981],"five":[367,1,0,0,"05e8bb69cef5"]},"arrow":{"lines":[2220,2221],"byte_range":[159580,159981],"five":[401,2,0,0,"b3033c32a0c6"]},"payload":{"line":2223,"byte_range":[161073,162137],"five":[1064,0,0,0,"10376c6a3269"]},"payload_sha":"5350c4bd2c44","output":{"line":2223,"byte_range":[162015,162016],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0},"type":["int"],"units":["return code"],"events":[{"kind":"RESULT","value":0,"type":"int"}],"cause":null,"view":"V0","access":[{"step":1,"key":"E03","state":"OBTAINED","value":true,"source":{"line":2160,"byte_range":[107220,107224],"five":[4,0,0,0,"b5bea41b6c62"],"type":"bool","value":true,"key":["arrow","E03","case_C02","output"]}},{"step":2,"key":"E04","state":"OBTAINED","value":true,"source":{"line":2181,"byte_range":[121921,121925],"five":[4,0,0,0,"b5bea41b6c62"],"type":"bool","value":true,"key":["arrow","E04","case_C02","output"]}},{"step":3,"key":"E05","state":"OBTAINED","value":true,"source":{"line":2202,"byte_range":[140041,140045],"five":[4,0,0,0,"b5bea41b6c62"],"type":"bool","value":true,"key":["arrow","E05","case_C02","output"]}}]}
  "A.C02.E07": {"key":["cells","C02","E07","output"],"line":{"lines":[2144,2144],"byte_range":[61839,62971],"five":[1132,1,0,0,"20ae46af7995"]},"definition":{"lines":[2117,2117],"byte_range":[39322,39739],"five":[417,1,0,0,"64e119a035c4"]},"arrow":{"lines":[2117,2117],"byte_range":[39322,39739],"five":[417,1,0,0,"64e119a035c4"]},"payload":{"line":2144,"byte_range":[61848,62970],"five":[1122,0,0,0,"81c8d5a2639a"]},"payload_sha":"81c8d5a2639a","output":{"line":2144,"byte_range":[62771,62783],"five":[12,0,0,0,"fc4188fa5084"],"type":"list","value":[4096,8,512]},"type":["u16","u16","unsigned long"],"units":["bytes per logical sector","sectors per cluster","bytes per block"],"events":[{"kind":"RESULT","value":[4096,8,512],"type":"list"}],"cause":null,"view":"V0","access":[{"step":1,"key":"E06","state":"OBTAINED","value":0,"source":{"line":2143,"byte_range":[61737,61738],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0,"key":["cells","C02","E06","output"]}},{"step":2,"key":"E02.L","state":"OBTAINED","value":4096,"source":{"line":2139,"byte_range":[58340,58344],"five":[4,0,0,0,"8b926d75599a"],"type":"int","value":4096,"key":["cells","C02","E02","output",0]}},{"step":3,"key":"E02.S","state":"OBTAINED","value":8,"source":{"line":2139,"byte_range":[58345,58346],"five":[1,0,0,0,"2c624232cdd2"],"type":"int","value":8,"key":["cells","C02","E02","output",1]}},{"step":4,"key":"sb.s_blocksize","state":"OBTAINED","value":512}]}
  "B.C02.E07": {"key":["arrow","E07","case_C02","output"],"line":{"lines":[2244,2244],"byte_range":[182149,183504],"five":[1355,1,0,0,"b78cf2240bf3"]},"definition":{"lines":[2242,2242],"byte_range":[180301,180798],"five":[497,1,0,0,"c5bfe868f2c1"]},"arrow":{"lines":[2241,2242],"byte_range":[180264,180798],"five":[534,2,0,0,"3bec17399865"]},"payload":{"line":2244,"byte_range":[182162,183502],"five":[1340,0,0,0,"15629d9a3e89"]},"payload_sha":"11682b7f849a","output":{"line":2244,"byte_range":[183274,183286],"five":[12,0,0,0,"fc4188fa5084"],"type":"list","value":[4096,8,512]},"type":["u16","u16","unsigned long"],"units":["bytes per logical sector","sectors per cluster","bytes per block"],"events":[{"kind":"RESULT","value":[4096,8,512],"type":"list"}],"cause":null,"view":"V0","access":[{"step":1,"key":"E06","state":"OBTAINED","value":0,"source":{"line":2223,"byte_range":[162015,162016],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0,"key":["arrow","E06","case_C02","output"]}},{"step":2,"key":"E02.L","state":"OBTAINED","value":4096,"source":{"line":2139,"byte_range":[54933,54937],"five":[4,0,0,0,"8b926d75599a"],"type":"int","value":4096,"key":["arrow","E02","case_C02","output",0]}},{"step":3,"key":"E02.S","state":"OBTAINED","value":8,"source":{"line":2139,"byte_range":[54938,54939],"five":[1,0,0,0,"2c624232cdd2"],"type":"int","value":8,"key":["arrow","E02","case_C02","output",1]}},{"step":4,"key":"sb.s_blocksize","state":"OBTAINED","value":512}]}
  "A.C02.E08": {"key":["cells","C02","E08","output"],"line":{"lines":[2145,2145],"byte_range":[62971,63805],"five":[834,1,0,0,"2012251ca52b"]},"definition":{"lines":[2118,2118],"byte_range":[39739,40010],"five":[271,1,0,0,"7d774274d51b"]},"arrow":{"lines":[2118,2118],"byte_range":[39739,40010],"five":[271,1,0,0,"7d774274d51b"]},"payload":{"line":2145,"byte_range":[62980,63804],"five":[824,0,0,0,"ec3d74d8bb65"]},"payload_sha":"ec3d74d8bb65","output":{"line":2145,"byte_range":[63697,63701],"five":[4,0,0,0,"b5bea41b6c62"],"type":"bool","value":true},"type":["bool"],"units":["predicate"],"events":[{"kind":"RESULT","value":true,"type":"bool"}],"cause":null,"view":"V0","access":[{"step":1,"key":"E07.L","state":"OBTAINED","value":4096,"source":{"line":2144,"byte_range":[62772,62776],"five":[4,0,0,0,"8b926d75599a"],"type":"int","value":4096,"key":["cells","C02","E07","output",0]}},{"step":2,"key":"E07.s_blocksize","state":"OBTAINED","value":512,"source":{"line":2144,"byte_range":[62779,62782],"five":[3,0,0,0,"94f8607915df"],"type":"int","value":512,"key":["cells","C02","E07","output",2]}}]}
  "B.C02.E08": {"key":["arrow","E08","case_C02","output"],"line":{"lines":[2265,2265],"byte_range":[207194,208196],"five":[1002,1,0,0,"4329e295586d"]},"definition":{"lines":[2263,2263],"byte_range":[205868,206193],"five":[325,1,0,0,"2744019e3a38"]},"arrow":{"lines":[2262,2263],"byte_range":[205833,206193],"five":[360,2,0,0,"78b040a61e6d"]},"payload":{"line":2265,"byte_range":[207207,208194],"five":[987,0,0,0,"2fb7b543f651"]},"payload_sha":"5cf80f60fa55","output":{"line":2265,"byte_range":[208066,208070],"five":[4,0,0,0,"b5bea41b6c62"],"type":"bool","value":true},"type":["bool"],"units":["predicate"],"events":[{"kind":"RESULT","value":true,"type":"bool"}],"cause":null,"view":"V0","access":[{"step":1,"key":"E07.L","state":"OBTAINED","value":4096,"source":{"line":2244,"byte_range":[183275,183279],"five":[4,0,0,0,"8b926d75599a"],"type":"int","value":4096,"key":["arrow","E07","case_C02","output",0]}},{"step":2,"key":"E07.s_blocksize","state":"OBTAINED","value":512,"source":{"line":2244,"byte_range":[183282,183285],"five":[3,0,0,0,"94f8607915df"],"type":"int","value":512,"key":["arrow","E07","case_C02","output",2]}}]}
  "A.C02.E09": {"key":["cells","C02","E09","output"],"line":{"lines":[2146,2146],"byte_range":[63805,64960],"five":[1155,1,0,0,"3efef4af6df9"]},"definition":{"lines":[2119,2119],"byte_range":[40010,40497],"five":[487,1,0,0,"f5fb005ade78"]},"arrow":{"lines":[2119,2119],"byte_range":[40010,40497],"five":[487,1,0,0,"f5fb005ade78"]},"payload":{"line":2146,"byte_range":[63814,64959],"five":[1145,0,0,0,"0271ddbe39b8"]},"payload_sha":"0271ddbe39b8","output":{"line":2146,"byte_range":[64725,64740],"five":[15,0,0,0,"e1782982dce8"],"type":"list","value":[4096,13,12,12]},"type":["unsigned int","int","int","u16"],"units":["bytes per cluster","one-based bit position","zero-based bit index","zero-based bit index"],"events":[{"kind":"RESULT","value":[4096,13,12,12],"type":"list"}],"cause":null,"view":"V0","access":[{"step":1,"key":"E08","state":"OBTAINED","value":true,"source":{"line":2145,"byte_range":[63697,63701],"five":[4,0,0,0,"b5bea41b6c62"],"type":"bool","value":true,"key":["cells","C02","E08","output"]}},{"step":2,"key":"E07.s_blocksize","state":"OBTAINED","value":512,"source":{"line":2144,"byte_range":[62779,62782],"five":[3,0,0,0,"94f8607915df"],"type":"int","value":512,"key":["cells","C02","E07","output",2]}},{"step":3,"key":"E07.S","state":"OBTAINED","value":8,"source":{"line":2144,"byte_range":[62777,62778],"five":[1,0,0,0,"2c624232cdd2"],"type":"int","value":8,"key":["cells","C02","E07","output",1]}}]}
  "B.C02.E09": {"key":["arrow","E09","case_C02","output"],"line":{"lines":[2286,2286],"byte_range":[227123,228541],"five":[1418,1,0,0,"079b68eec0d8"]},"definition":{"lines":[2284,2284],"byte_range":[225126,225705],"five":[579,1,0,0,"c40dc9ebdabc"]},"arrow":{"lines":[2283,2284],"byte_range":[225090,225705],"five":[615,2,0,0,"e0133dfece16"]},"payload":{"line":2286,"byte_range":[227136,228539],"five":[1403,0,0,0,"3fb9534a1d17"]},"payload_sha":"24181978b899","output":{"line":2286,"byte_range":[228272,228287],"five":[15,0,0,0,"e1782982dce8"],"type":"list","value":[4096,13,12,12]},"type":["unsigned int","int","int","u16"],"units":["bytes per cluster","one-based bit position","zero-based bit index","zero-based bit index"],"events":[{"kind":"RESULT","value":[4096,13,12,12],"type":"list"}],"cause":null,"view":"V0","access":[{"step":1,"key":"E08","state":"OBTAINED","value":true,"source":{"line":2265,"byte_range":[208066,208070],"five":[4,0,0,0,"b5bea41b6c62"],"type":"bool","value":true,"key":["arrow","E08","case_C02","output"]}},{"step":2,"key":"E07.s_blocksize","state":"OBTAINED","value":512,"source":{"line":2244,"byte_range":[183282,183285],"five":[3,0,0,0,"94f8607915df"],"type":"int","value":512,"key":["arrow","E07","case_C02","output",2]}},{"step":3,"key":"E07.S","state":"OBTAINED","value":8,"source":{"line":2244,"byte_range":[183280,183281],"five":[1,0,0,0,"2c624232cdd2"],"type":"int","value":8,"key":["arrow","E07","case_C02","output",1]}}]}
  "A.C02.E10": {"key":["cells","C02","E10","output"],"line":{"lines":[2147,2147],"byte_range":[64960,66179],"five":[1219,1,0,0,"a70902ae625b"]},"definition":{"lines":[2120,2120],"byte_range":[40497,40966],"five":[469,1,0,0,"da9022208400"]},"arrow":{"lines":[2120,2120],"byte_range":[40497,40966],"five":[469,1,0,0,"da9022208400"]},"payload":{"line":2147,"byte_range":[64969,66178],"five":[1209,0,0,0,"c95f7c40fdf3"]},"payload_sha":"c95f7c40fdf3","output":{"line":2147,"byte_range":[65964,65976],"five":[12,0,0,0,"27735d854bd0"],"type":"list","value":[2,0,32,0,0]},"type":["u8","u8","u16","unsigned long","unsigned long"],"units":["copies","bits","sectors","sectors per copy","cluster number"],"events":[{"kind":"RESULT","value":[2,0,32,0,0],"type":"list"}],"cause":null,"view":"V0","access":[{"step":1,"key":"E08","state":"OBTAINED","value":true,"source":{"line":2145,"byte_range":[63697,63701],"five":[4,0,0,0,"b5bea41b6c62"],"type":"bool","value":true,"key":["cells","C02","E08","output"]}},{"step":2,"key":"E02.F","state":"OBTAINED","value":2,"source":{"line":2139,"byte_range":[58350,58351],"five":[1,0,0,0,"d4735e3a265e"],"type":"int","value":2,"key":["cells","C02","E02","output",3]}},{"step":3,"key":"E02.R","state":"OBTAINED","value":32,"source":{"line":2139,"byte_range":[58347,58349],"five":[2,0,0,0,"e29c9c180c62"],"type":"int","value":32,"key":["cells","C02","E02","output",2]}},{"step":4,"key":"E02.X","state":"OBTAINED","value":0,"source":{"line":2139,"byte_range":[58352,58353],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0,"key":["cells","C02","E02","output",4]}}]}
  "B.C02.E10": {"key":["arrow","E10","case_C02","output"],"line":{"lines":[2307,2307],"byte_range":[252206,253679],"five":[1473,1,0,0,"0c88c1b66fa9"]},"definition":{"lines":[2305,2305],"byte_range":[250172,250733],"five":[561,1,0,0,"daba4a48db6b"]},"arrow":{"lines":[2304,2305],"byte_range":[250139,250733],"five":[594,2,0,0,"43f2fc071fe5"]},"payload":{"line":2307,"byte_range":[252219,253677],"five":[1458,0,0,0,"388f77557a46"]},"payload_sha":"e37eb17b4696","output":{"line":2307,"byte_range":[253426,253438],"five":[12,0,0,0,"27735d854bd0"],"type":"list","value":[2,0,32,0,0]},"type":["u8","u8","u16","unsigned long","unsigned long"],"units":["copies","bits","sectors","sectors per copy","cluster number"],"events":[{"kind":"RESULT","value":[2,0,32,0,0],"type":"list"}],"cause":null,"view":"V0","access":[{"step":1,"key":"E08","state":"OBTAINED","value":true,"source":{"line":2265,"byte_range":[208066,208070],"five":[4,0,0,0,"b5bea41b6c62"],"type":"bool","value":true,"key":["arrow","E08","case_C02","output"]}},{"step":2,"key":"E02.F","state":"OBTAINED","value":2,"source":{"line":2139,"byte_range":[54943,54944],"five":[1,0,0,0,"d4735e3a265e"],"type":"int","value":2,"key":["arrow","E02","case_C02","output",3]}},{"step":3,"key":"E02.R","state":"OBTAINED","value":32,"source":{"line":2139,"byte_range":[54940,54942],"five":[2,0,0,0,"e29c9c180c62"],"type":"int","value":32,"key":["arrow","E02","case_C02","output",2]}},{"step":4,"key":"E02.X","state":"OBTAINED","value":0,"source":{"line":2139,"byte_range":[54945,54946],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0,"key":["arrow","E02","case_C02","output",4]}}]}
  "A.C02.E11": {"key":["cells","C02","E11","output"],"line":{"lines":[2148,2148],"byte_range":[66179,67649],"five":[1470,1,0,0,"19174488079f"]},"definition":{"lines":[2121,2121],"byte_range":[40966,41451],"five":[485,1,0,0,"382c6da0627d"]},"arrow":{"lines":[2121,2121],"byte_range":[40966,41451],"five":[485,1,0,0,"382c6da0627d"]},"payload":{"line":2148,"byte_range":[66188,67648],"five":[1460,0,0,0,"a3016e2ae0ec"]},"payload_sha":"a3016e2ae0ec","output":{"line":2148,"byte_range":[67426,67442],"five":[16,0,0,0,"782a60d5b5a1"],"type":"list","value":[2,32,32,1024,5]},"type":["u8","u8","u16","unsigned long","unsigned long"],"units":["copies","bits","sectors","sectors per copy","cluster number"],"events":[{"kind":"RESULT","value":[2,32,32,1024,5],"type":"list"}],"cause":null,"view":"V0","access":[{"step":1,"key":"E10","state":"OBTAINED","value":[2,0,32,0,0],"source":{"line":2147,"byte_range":[65964,65976],"five":[12,0,0,0,"27735d854bd0"],"type":"list","value":[2,0,32,0,0],"key":["cells","C02","E10","output"]}},{"step":2,"key":"E10.fat_length","state":"OBTAINED","value":0,"source":{"line":2147,"byte_range":[65972,65973],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0,"key":["cells","C02","E10","output",3]}},{"step":3,"key":"E02.Y","state":"OBTAINED","value":1024,"source":{"line":2139,"byte_range":[58354,58358],"five":[4,0,0,0,"e39eef82f61b"],"type":"int","value":1024,"key":["cells","C02","E02","output",5]}},{"step":4,"key":"E02.Y","state":"OBTAINED","value":1024,"source":{"line":2139,"byte_range":[58354,58358],"five":[4,0,0,0,"e39eef82f61b"],"type":"int","value":1024,"key":["cells","C02","E02","output",5]}},{"step":5,"key":"E02.Z","state":"OBTAINED","value":5,"source":{"line":2139,"byte_range":[58359,58360],"five":[1,0,0,0,"ef2d127de37b"],"type":"int","value":5,"key":["cells","C02","E02","output",6]}}]}
  "B.C02.E11": {"key":["arrow","E11","case_C02","output"],"line":{"lines":[2328,2328],"byte_range":[279278,281043],"five":[1765,1,0,0,"92cb871bae2d"]},"definition":{"lines":[2326,2326],"byte_range":[276932,277513],"five":[581,1,0,0,"a7ba8f14ff32"]},"arrow":{"lines":[2325,2326],"byte_range":[276895,277513],"five":[618,2,0,0,"d248ac23f0aa"]},"payload":{"line":2328,"byte_range":[279291,281041],"five":[1750,0,0,0,"e55f0ba2a65b"]},"payload_sha":"04e29b26f33d","output":{"line":2328,"byte_range":[280782,280798],"five":[16,0,0,0,"782a60d5b5a1"],"type":"list","value":[2,32,32,1024,5]},"type":["u8","u8","u16","unsigned long","unsigned long"],"units":["copies","bits","sectors","sectors per copy","cluster number"],"events":[{"kind":"RESULT","value":[2,32,32,1024,5],"type":"list"}],"cause":null,"view":"V0","access":[{"step":1,"key":"E10","state":"OBTAINED","value":[2,0,32,0,0],"source":{"line":2307,"byte_range":[253426,253438],"five":[12,0,0,0,"27735d854bd0"],"type":"list","value":[2,0,32,0,0],"key":["arrow","E10","case_C02","output"]}},{"step":2,"key":"E10.fat_length","state":"OBTAINED","value":0,"source":{"line":2307,"byte_range":[253434,253435],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0,"key":["arrow","E10","case_C02","output",3]}},{"step":3,"key":"E02.Y","state":"OBTAINED","value":1024,"source":{"line":2139,"byte_range":[54947,54951],"five":[4,0,0,0,"e39eef82f61b"],"type":"int","value":1024,"key":["arrow","E02","case_C02","output",5]}},{"step":4,"key":"E02.Y","state":"OBTAINED","value":1024,"source":{"line":2139,"byte_range":[54947,54951],"five":[4,0,0,0,"e39eef82f61b"],"type":"int","value":1024,"key":["arrow","E02","case_C02","output",5]}},{"step":5,"key":"E02.Z","state":"OBTAINED","value":5,"source":{"line":2139,"byte_range":[54952,54953],"five":[1,0,0,0,"ef2d127de37b"],"type":"int","value":5,"key":["arrow","E02","case_C02","output",6]}}]}
  "A.C02.E12": {"key":["cells","C02","E12","output"],"line":{"lines":[2149,2149],"byte_range":[67649,69275],"five":[1626,1,0,0,"81c1a146084f"]},"definition":{"lines":[2122,2122],"byte_range":[41451,41810],"five":[359,1,0,0,"586cc5120b8e"]},"arrow":{"lines":[2122,2122],"byte_range":[41451,41810],"five":[359,1,0,0,"586cc5120b8e"]},"payload":{"line":2149,"byte_range":[67658,69274],"five":[1616,0,0,0,"01a173197832"]},"payload_sha":"01a173197832","output":{"line":2149,"byte_range":[68802,68853],"five":[51,0,0,0,"baca2ebfc726"],"type":"list","value":["AT_BRANCH_END",4096,512,8,4096,12,2,32,32,1024,5]},"type":["label","u16","unsigned long","u16","unsigned int","u16","u8","u8","u16","unsigned long","unsigned long"],"units":["checkpoint","bytes per logical sector","bytes per block","sectors per cluster","bytes per cluster","zero-based bit index","copies","bits","sectors","sectors per copy","cluster number"],"events":[{"kind":"RESULT","value":["AT_BRANCH_END",4096,512,8,4096,12,2,32,32,1024,5],"type":"list"}],"cause":null,"view":"V0","access":[{"step":1,"key":"E06","state":"OBTAINED","value":0,"source":{"line":2143,"byte_range":[61737,61738],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0,"key":["cells","C02","E06","output"]}},{"step":2,"key":"E08","state":"OBTAINED","value":true,"source":{"line":2145,"byte_range":[63697,63701],"five":[4,0,0,0,"b5bea41b6c62"],"type":"bool","value":true,"key":["cells","C02","E08","output"]}},{"step":3,"key":"E07","state":"OBTAINED","value":[4096,8,512],"source":{"line":2144,"byte_range":[62771,62783],"five":[12,0,0,0,"fc4188fa5084"],"type":"list","value":[4096,8,512],"key":["cells","C02","E07","output"]}},{"step":4,"key":"E09","state":"OBTAINED","value":[4096,13,12,12],"source":{"line":2146,"byte_range":[64725,64740],"five":[15,0,0,0,"e1782982dce8"],"type":"list","value":[4096,13,12,12],"key":["cells","C02","E09","output"]}},{"step":5,"key":"E11","state":"OBTAINED","value":[2,32,32,1024,5],"source":{"line":2148,"byte_range":[67426,67442],"five":[16,0,0,0,"782a60d5b5a1"],"type":"list","value":[2,32,32,1024,5],"key":["cells","C02","E11","output"]}}]}
  "B.C02.E12": {"key":["arrow","E12","case_C02","output"],"line":{"lines":[2349,2349],"byte_range":[311111,313046],"five":[1935,1,0,0,"ec9c658fd690"]},"definition":{"lines":[2347,2347],"byte_range":[308746,309179],"five":[433,1,0,0,"7c9f1566fdfc"]},"arrow":{"lines":[2346,2347],"byte_range":[308707,309179],"five":[472,2,0,0,"83f0f8a527af"]},"payload":{"line":2349,"byte_range":[311124,313044],"five":[1920,0,0,0,"78adc4e7381f"]},"payload_sha":"9433d04fbc9d","output":{"line":2349,"byte_range":[312507,312560],"five":[53,0,0,0,"d8464ccb0146"],"type":"list","value":["AT_BRANCH_END",4096,512,8,4096,12,2,32,32,1024,5]},"type":["label","u16","unsigned long","u16","unsigned int","u16","u8","u8","u16","unsigned long","unsigned long"],"units":["checkpoint","bytes per logical sector","bytes per block","sectors per cluster","bytes per cluster","zero-based bit index","copies","bits","sectors","sectors per copy","cluster number"],"events":[{"kind":"RESULT","value":["AT_BRANCH_END",4096,512,8,4096,12,2,32,32,1024,5],"type":"list"}],"cause":null,"view":"V0","access":[{"step":1,"key":"E06","state":"OBTAINED","value":0,"source":{"line":2223,"byte_range":[162015,162016],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0,"key":["arrow","E06","case_C02","output"]}},{"step":2,"key":"E08","state":"OBTAINED","value":true,"source":{"line":2265,"byte_range":[208066,208070],"five":[4,0,0,0,"b5bea41b6c62"],"type":"bool","value":true,"key":["arrow","E08","case_C02","output"]}},{"step":3,"key":"E07","state":"OBTAINED","value":[4096,8,512],"source":{"line":2244,"byte_range":[183274,183286],"five":[12,0,0,0,"fc4188fa5084"],"type":"list","value":[4096,8,512],"key":["arrow","E07","case_C02","output"]}},{"step":4,"key":"E09","state":"OBTAINED","value":[4096,13,12,12],"source":{"line":2286,"byte_range":[228272,228287],"five":[15,0,0,0,"e1782982dce8"],"type":"list","value":[4096,13,12,12],"key":["arrow","E09","case_C02","output"]}},{"step":5,"key":"E11","state":"OBTAINED","value":[2,32,32,1024,5],"source":{"line":2328,"byte_range":[280782,280798],"five":[16,0,0,0,"782a60d5b5a1"],"type":"list","value":[2,32,32,1024,5],"key":["arrow","E11","case_C02","output"]}}]}
  "A.C06.E01": {"key":["cells","C06","E01","output"],"line":{"lines":[2190,2190],"byte_range":[110188,110651],"five":[463,1,0,0,"4a695cb7ad70"]},"definition":{"lines":[2111,2111],"byte_range":[37569,37780],"five":[211,1,0,0,"1f19fb6395d6"]},"arrow":{"lines":[2111,2111],"byte_range":[37569,37780],"five":[211,1,0,0,"1f19fb6395d6"]},"payload":{"line":2190,"byte_range":[110197,110650],"five":[453,0,0,0,"5e92548f76bf"]},"payload_sha":"5e92548f76bf","output":{"line":2190,"byte_range":[110551,110555],"five":[4,0,0,0,"6de76db082a2"],"type":"str","value":"V0"},"type":["view"],"units":["id"],"events":[{"kind":"RESULT","value":"V0","type":"str"}],"cause":null,"view":"V0","access":[{"step":1,"key":"scenario.selected","state":"OBTAINED","value":"V0"}]}
  "B.C06.E01": {"key":["arrow","E01","case_C06","output"],"line":{"lines":[2122,2122],"byte_range":[40898,41465],"five":[567,1,0,0,"c84444e44f37"]},"definition":{"lines":[2116,2116],"byte_range":[37804,38063],"five":[259,1,0,0,"f758036ea976"]},"arrow":{"lines":[2115,2116],"byte_range":[37774,38063],"five":[289,2,0,0,"b80a39e3fec8"]},"payload":{"line":2122,"byte_range":[40911,41463],"five":[552,0,0,0,"a10f876da0f3"]},"payload_sha":"68ac55cf6718","output":{"line":2122,"byte_range":[41339,41345],"five":[6,0,0,0,"8c3b403959a3"],"type":"str","value":"V0"},"type":["view"],"units":["id"],"events":[{"kind":"RESULT","value":"V0","type":"str"}],"cause":null,"view":"V0","access":[{"step":1,"key":"scenario.selected","state":"OBTAINED","value":"V0"}]}
  "A.C06.E02": {"key":["cells","C06","E02","output"],"line":{"lines":[2191,2191],"byte_range":[110651,113245],"five":[2594,1,0,0,"46231385bdb2"]},"definition":{"lines":[2112,2112],"byte_range":[37780,38266],"five":[486,1,0,0,"470fd736b1f2"]},"arrow":{"lines":[2112,2112],"byte_range":[37780,38266],"five":[486,1,0,0,"470fd736b1f2"]},"payload":{"line":2191,"byte_range":[110660,113244],"five":[2584,0,0,0,"2cdc1d733aaa"]},"payload_sha":"2cdc1d733aaa","output":{"line":2191,"byte_range":[112967,112984],"five":[17,0,0,0,"e7a8d730fafa"],"type":"list","value":[512,8,0,0,0,0,5]},"type":["u16","u8","u16","u8","u16","u32","u32"],"units":["bytes per logical sector","sectors per cluster","sectors","copies","sectors per copy","sectors per copy","cluster number"],"events":[{"kind":"RESULT","value":[512,8,0,0,0,0,5],"type":"list"}],"cause":null,"view":"V0","access":[{"step":1,"key":"E01","state":"OBTAINED","value":"V0","source":{"line":2190,"byte_range":[110551,110555],"five":[4,0,0,0,"6de76db082a2"],"type":"str","value":"V0","key":["cells","C06","E01","output"]}},{"step":2,"key":["V0","L",11],"state":"OBTAINED","value":0,"input_key":["scenario_inputs","C06","physical_bytes","V0",0,1],"byte_offset":11,"input_span":{"line":2097,"byte_range":[33514,33515],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}},{"step":3,"key":["V0","L",12],"state":"OBTAINED","value":2,"input_key":["scenario_inputs","C06","physical_bytes","V0",1,1],"byte_offset":12,"input_span":{"line":2097,"byte_range":[33521,33522],"five":[1,0,0,0,"d4735e3a265e"],"type":"int","value":2}},{"step":4,"key":["V0","S",13],"state":"OBTAINED","value":8,"input_key":["scenario_inputs","C06","physical_bytes","V0",2,1],"byte_offset":13,"input_span":{"line":2097,"byte_range":[33528,33529],"five":[1,0,0,0,"2c624232cdd2"],"type":"int","value":8}},{"step":5,"key":["V0","R",14],"state":"OBTAINED","value":0,"input_key":["scenario_inputs","C06","physical_bytes","V0",3,1],"byte_offset":14,"input_span":{"line":2097,"byte_range":[33535,33536],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}},{"step":6,"key":["V0","R",15],"state":"OBTAINED","value":0,"input_key":["scenario_inputs","C06","physical_bytes","V0",4,1],"byte_offset":15,"input_span":{"line":2097,"byte_range":[33542,33543],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}},{"step":7,"key":["V0","F",16],"state":"OBTAINED","value":0,"input_key":["scenario_inputs","C06","physical_bytes","V0",5,1],"byte_offset":16,"input_span":{"line":2097,"byte_range":[33549,33550],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}},{"step":8,"key":["V0","X",22],"state":"OBTAINED","value":0,"input_key":["scenario_inputs","C06","physical_bytes","V0",6,1],"byte_offset":22,"input_span":{"line":2097,"byte_range":[33556,33557],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}},{"step":9,"key":["V0","X",23],"state":"OBTAINED","value":0,"input_key":["scenario_inputs","C06","physical_bytes","V0",7,1],"byte_offset":23,"input_span":{"line":2097,"byte_range":[33563,33564],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}},{"step":10,"key":["V0","Y",36],"state":"OBTAINED","value":0,"input_key":["scenario_inputs","C06","physical_bytes","V0",8,1],"byte_offset":36,"input_span":{"line":2097,"byte_range":[33570,33571],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}},{"step":11,"key":["V0","Y",37],"state":"OBTAINED","value":0,"input_key":["scenario_inputs","C06","physical_bytes","V0",9,1],"byte_offset":37,"input_span":{"line":2097,"byte_range":[33577,33578],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}},{"step":12,"key":["V0","Y",38],"state":"OBTAINED","value":0,"input_key":["scenario_inputs","C06","physical_bytes","V0",10,1],"byte_offset":38,"input_span":{"line":2097,"byte_range":[33584,33585],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}},{"step":13,"key":["V0","Y",39],"state":"OBTAINED","value":0,"input_key":["scenario_inputs","C06","physical_bytes","V0",11,1],"byte_offset":39,"input_span":{"line":2097,"byte_range":[33591,33592],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}},{"step":14,"key":["V0","Z",44],"state":"OBTAINED","value":5,"input_key":["scenario_inputs","C06","physical_bytes","V0",12,1],"byte_offset":44,"input_span":{"line":2097,"byte_range":[33598,33599],"five":[1,0,0,0,"ef2d127de37b"],"type":"int","value":5}},{"step":15,"key":["V0","Z",45],"state":"OBTAINED","value":0,"input_key":["scenario_inputs","C06","physical_bytes","V0",13,1],"byte_offset":45,"input_span":{"line":2097,"byte_range":[33605,33606],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}},{"step":16,"key":["V0","Z",46],"state":"OBTAINED","value":0,"input_key":["scenario_inputs","C06","physical_bytes","V0",14,1],"byte_offset":46,"input_span":{"line":2097,"byte_range":[33612,33613],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}},{"step":17,"key":["V0","Z",47],"state":"OBTAINED","value":0,"input_key":["scenario_inputs","C06","physical_bytes","V0",15,1],"byte_offset":47,"input_span":{"line":2097,"byte_range":[33619,33620],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}}]}
  "B.C06.E02": {"key":["arrow","E02","case_C06","output"],"line":{"lines":[2143,2143],"byte_range":[64789,67950],"five":[3161,1,0,0,"a626e10a1cea"]},"definition":{"lines":[2137,2137],"byte_range":[48303,48901],"five":[598,1,0,0,"d3d2f6ee9ce7"]},"arrow":{"lines":[2136,2137],"byte_range":[48273,48901],"five":[628,2,0,0,"d20b72410c68"]},"payload":{"line":2143,"byte_range":[64802,67948],"five":[3146,0,0,0,"10c4ee7903a6"]},"payload_sha":"1b1ec02e71f5","output":{"line":2143,"byte_range":[67626,67643],"five":[17,0,0,0,"e7a8d730fafa"],"type":"list","value":[512,8,0,0,0,0,5]},"type":["u16","u8","u16","u8","u16","u32","u32"],"units":["bytes per logical sector","sectors per cluster","sectors","copies","sectors per copy","sectors per copy","cluster number"],"events":[{"kind":"RESULT","value":[512,8,0,0,0,0,5],"type":"list"}],"cause":null,"view":"V0","access":[{"step":1,"key":"E01","state":"OBTAINED","value":"V0","source":{"line":2122,"byte_range":[41339,41345],"five":[6,0,0,0,"8c3b403959a3"],"type":"str","value":"V0","key":["arrow","E01","case_C06","output"]}},{"step":2,"key":["V0","L",11],"state":"OBTAINED","value":0,"input_key":["input_comment","C06","physical_bytes","V0",0,1],"byte_offset":11,"input_span":{"line":2102,"byte_range":[33636,33637],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}},{"step":3,"key":["V0","L",12],"state":"OBTAINED","value":2,"input_key":["input_comment","C06","physical_bytes","V0",1,1],"byte_offset":12,"input_span":{"line":2102,"byte_range":[33643,33644],"five":[1,0,0,0,"d4735e3a265e"],"type":"int","value":2}},{"step":4,"key":["V0","S",13],"state":"OBTAINED","value":8,"input_key":["input_comment","C06","physical_bytes","V0",2,1],"byte_offset":13,"input_span":{"line":2102,"byte_range":[33650,33651],"five":[1,0,0,0,"2c624232cdd2"],"type":"int","value":8}},{"step":5,"key":["V0","R",14],"state":"OBTAINED","value":0,"input_key":["input_comment","C06","physical_bytes","V0",3,1],"byte_offset":14,"input_span":{"line":2102,"byte_range":[33657,33658],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}},{"step":6,"key":["V0","R",15],"state":"OBTAINED","value":0,"input_key":["input_comment","C06","physical_bytes","V0",4,1],"byte_offset":15,"input_span":{"line":2102,"byte_range":[33664,33665],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}},{"step":7,"key":["V0","F",16],"state":"OBTAINED","value":0,"input_key":["input_comment","C06","physical_bytes","V0",5,1],"byte_offset":16,"input_span":{"line":2102,"byte_range":[33671,33672],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}},{"step":8,"key":["V0","X",22],"state":"OBTAINED","value":0,"input_key":["input_comment","C06","physical_bytes","V0",6,1],"byte_offset":22,"input_span":{"line":2102,"byte_range":[33678,33679],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}},{"step":9,"key":["V0","X",23],"state":"OBTAINED","value":0,"input_key":["input_comment","C06","physical_bytes","V0",7,1],"byte_offset":23,"input_span":{"line":2102,"byte_range":[33685,33686],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}},{"step":10,"key":["V0","Y",36],"state":"OBTAINED","value":0,"input_key":["input_comment","C06","physical_bytes","V0",8,1],"byte_offset":36,"input_span":{"line":2102,"byte_range":[33692,33693],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}},{"step":11,"key":["V0","Y",37],"state":"OBTAINED","value":0,"input_key":["input_comment","C06","physical_bytes","V0",9,1],"byte_offset":37,"input_span":{"line":2102,"byte_range":[33699,33700],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}},{"step":12,"key":["V0","Y",38],"state":"OBTAINED","value":0,"input_key":["input_comment","C06","physical_bytes","V0",10,1],"byte_offset":38,"input_span":{"line":2102,"byte_range":[33706,33707],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}},{"step":13,"key":["V0","Y",39],"state":"OBTAINED","value":0,"input_key":["input_comment","C06","physical_bytes","V0",11,1],"byte_offset":39,"input_span":{"line":2102,"byte_range":[33713,33714],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}},{"step":14,"key":["V0","Z",44],"state":"OBTAINED","value":5,"input_key":["input_comment","C06","physical_bytes","V0",12,1],"byte_offset":44,"input_span":{"line":2102,"byte_range":[33720,33721],"five":[1,0,0,0,"ef2d127de37b"],"type":"int","value":5}},{"step":15,"key":["V0","Z",45],"state":"OBTAINED","value":0,"input_key":["input_comment","C06","physical_bytes","V0",13,1],"byte_offset":45,"input_span":{"line":2102,"byte_range":[33727,33728],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}},{"step":16,"key":["V0","Z",46],"state":"OBTAINED","value":0,"input_key":["input_comment","C06","physical_bytes","V0",14,1],"byte_offset":46,"input_span":{"line":2102,"byte_range":[33734,33735],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}},{"step":17,"key":["V0","Z",47],"state":"OBTAINED","value":0,"input_key":["input_comment","C06","physical_bytes","V0",15,1],"byte_offset":47,"input_span":{"line":2102,"byte_range":[33741,33742],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}}]}
  "A.C06.E03": {"key":["cells","C06","E03","output"],"line":{"lines":[2192,2192],"byte_range":[113245,113913],"five":[668,1,0,0,"1e175ec63e08"]},"definition":{"lines":[2113,2113],"byte_range":[38266,38497],"five":[231,1,0,0,"375fb25f6020"]},"arrow":{"lines":[2113,2113],"byte_range":[38266,38497],"five":[231,1,0,0,"375fb25f6020"]},"payload":{"line":2192,"byte_range":[113254,113912],"five":[658,0,0,0,"959da11c8d98"]},"payload_sha":"959da11c8d98","output":{"line":2192,"byte_range":[113803,113808],"five":[5,0,0,0,"fcbcf165908d"],"type":"bool","value":false},"type":["bool"],"units":["predicate"],"events":[{"kind":"RESULT","value":false,"type":"bool"}],"cause":{"edge":"E03","key":"E02.R","step":1,"reason":"R == 0"},"view":"V0","access":[{"step":1,"key":"E02.R","state":"OBTAINED","value":0,"source":{"line":2191,"byte_range":[112974,112975],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0,"key":["cells","C06","E02","output",2]}}]}
  "B.C06.E03": {"key":["arrow","E03","case_C06","output"],"line":{"lines":[2164,2164],"byte_range":[109591,110410],"five":[819,1,0,0,"0e32ccc091c7"]},"definition":{"lines":[2158,2158],"byte_range":[105573,105856],"five":[283,1,0,0,"5234299945bf"]},"arrow":{"lines":[2157,2158],"byte_range":[105542,105856],"five":[314,2,0,0,"8c2d1a4afb97"]},"payload":{"line":2164,"byte_range":[109604,110408],"five":[804,0,0,0,"9ec00ee7942e"]},"payload_sha":"1a189ea8374d","output":{"line":2164,"byte_range":[110278,110283],"five":[5,0,0,0,"fcbcf165908d"],"type":"bool","value":false},"type":["bool"],"units":["predicate"],"events":[{"kind":"RESULT","value":false,"type":"bool"}],"cause":{"edge":"E03","key":"E02.R","step":1,"reason":"R == 0"},"view":"V0","access":[{"step":1,"key":"E02.R","state":"OBTAINED","value":0,"source":{"line":2143,"byte_range":[67633,67634],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0,"key":["arrow","E02","case_C06","output",2]}}]}
  "A.C06.E04": {"key":["cells","C06","E04","output"],"line":{"lines":[2193,2193],"byte_range":[113913,114740],"five":[827,1,0,0,"1bd5bf730811"]},"definition":{"lines":[2114,2114],"byte_range":[38497,38756],"five":[259,1,0,0,"da1783ba427b"]},"arrow":{"lines":[2114,2114],"byte_range":[38497,38756],"five":[259,1,0,0,"da1783ba427b"]},"payload":{"line":2193,"byte_range":[113922,114739],"five":[817,0,0,0,"5ca6761af576"]},"payload_sha":"5ca6761af576","output":{"line":2193,"byte_range":[114676,114680],"five":[4,0,0,0,"74234e98afe7"],"type":"null","value":null},"type":["bool"],"units":["predicate"],"events":[],"cause":{"edge":"E03","key":"E02.R","step":1,"reason":"R == 0"},"view":"V0","access":[{"step":1,"key":"E03","state":"OBTAINED","value":false,"source":{"line":2192,"byte_range":[113803,113808],"five":[5,0,0,0,"fcbcf165908d"],"type":"bool","value":false,"key":["cells","C06","E03","output"]}},{"step":2,"key":"E02.F","state":"SKIPPED","value":null,"source":null}]}
  "B.C06.E04": {"key":["arrow","E04","case_C06","output"],"line":{"lines":[2185,2185],"byte_range":[124826,125841],"five":[1015,1,0,0,"f962166194da"]},"definition":{"lines":[2179,2179],"byte_range":[119888,120201],"five":[313,1,0,0,"46e850661941"]},"arrow":{"lines":[2178,2179],"byte_range":[119850,120201],"five":[351,2,0,0,"f17d40e6613b"]},"payload":{"line":2185,"byte_range":[124839,125839],"five":[1000,0,0,0,"857741a06976"]},"payload_sha":"d2ea69810e9d","output":{"line":2185,"byte_range":[125765,125769],"five":[4,0,0,0,"74234e98afe7"],"type":"null","value":null},"type":["bool"],"units":["predicate"],"events":[],"cause":{"edge":"E03","key":"E02.R","step":1,"reason":"R == 0"},"view":"V0","access":[{"step":1,"key":"E03","state":"OBTAINED","value":false,"source":{"line":2164,"byte_range":[110278,110283],"five":[5,0,0,0,"fcbcf165908d"],"type":"bool","value":false,"key":["arrow","E03","case_C06","output"]}},{"step":2,"key":"E02.F","state":"SKIPPED","value":null,"source":null}]}
  "A.C06.E05": {"key":["cells","C06","E05","output"],"line":{"lines":[2194,2194],"byte_range":[114740,115773],"five":[1033,1,0,0,"2f9817a350c7"]},"definition":{"lines":[2115,2115],"byte_range":[38756,39021],"five":[265,1,0,0,"0e314e1fe2af"]},"arrow":{"lines":[2115,2115],"byte_range":[38756,39021],"five":[265,1,0,0,"0e314e1fe2af"]},"payload":{"line":2194,"byte_range":[114749,115772],"five":[1023,0,0,0,"2d82d29fc355"]},"payload_sha":"2d82d29fc355","output":{"line":2194,"byte_range":[115709,115713],"five":[4,0,0,0,"74234e98afe7"],"type":"null","value":null},"type":["bool"],"units":["predicate"],"events":[],"cause":{"edge":"E03","key":"E02.R","step":1,"reason":"R == 0"},"view":"V0","access":[{"step":1,"key":"E04","state":"VISITED_NULL","value":null,"source":{"line":2193,"byte_range":[114676,114680],"five":[4,0,0,0,"74234e98afe7"],"type":"null","value":null,"key":["cells","C06","E04","output"]}},{"step":2,"key":"E02.X","state":"SKIPPED","value":null,"source":null},{"step":3,"key":"E02.Y","state":"SKIPPED","value":null,"source":null}]}
  "B.C06.E05": {"key":["arrow","E05","case_C06","output"],"line":{"lines":[2206,2206],"byte_range":[143669,144931],"five":[1262,1,0,0,"196ba0d7bc95"]},"definition":{"lines":[2200,2200],"byte_range":[137518,137839],"five":[321,1,0,0,"1045570f0ec9"]},"arrow":{"lines":[2199,2200],"byte_range":[137482,137839],"five":[357,2,0,0,"5c65eab6a9c6"]},"payload":{"line":2206,"byte_range":[143682,144929],"five":[1247,0,0,0,"e9e59a9f8578"]},"payload_sha":"1b11f9355bab","output":{"line":2206,"byte_range":[144855,144859],"five":[4,0,0,0,"74234e98afe7"],"type":"null","value":null},"type":["bool"],"units":["predicate"],"events":[],"cause":{"edge":"E03","key":"E02.R","step":1,"reason":"R == 0"},"view":"V0","access":[{"step":1,"key":"E04","state":"VISITED_NULL","value":null,"source":{"line":2185,"byte_range":[125765,125769],"five":[4,0,0,0,"74234e98afe7"],"type":"null","value":null,"key":["arrow","E04","case_C06","output"]}},{"step":2,"key":"E02.X","state":"SKIPPED","value":null,"source":null},{"step":3,"key":"E02.Y","state":"SKIPPED","value":null,"source":null}]}
  "A.C06.E06": {"key":["cells","C06","E06","output"],"line":{"lines":[2195,2195],"byte_range":[115773,116762],"five":[989,1,0,0,"4864270bf931"]},"definition":{"lines":[2116,2116],"byte_range":[39021,39322],"five":[301,1,0,0,"0608e171e5aa"]},"arrow":{"lines":[2116,2116],"byte_range":[39021,39322],"five":[301,1,0,0,"0608e171e5aa"]},"payload":{"line":2195,"byte_range":[115782,116761],"five":[979,0,0,0,"220e4d60bacd"]},"payload_sha":"220e4d60bacd","output":{"line":2195,"byte_range":[116656,116659],"five":[3,0,0,0,"33f88a451fd4"],"type":"int","value":-22},"type":["int"],"units":["return code"],"events":[{"kind":"RESULT","value":-22,"type":"int"}],"cause":{"edge":"E03","key":"E02.R","step":1,"reason":"R == 0"},"view":"V0","access":[{"step":1,"key":"E03","state":"OBTAINED","value":false,"source":{"line":2192,"byte_range":[113803,113808],"five":[5,0,0,0,"fcbcf165908d"],"type":"bool","value":false,"key":["cells","C06","E03","output"]}},{"step":2,"key":"E04","state":"SKIPPED","value":null,"source":null},{"step":3,"key":"E05","state":"SKIPPED","value":null,"source":null}]}
  "B.C06.E06": {"key":["arrow","E06","case_C06","output"],"line":{"lines":[2227,2227],"byte_range":[165376,166586],"five":[1210,1,0,0,"3004528b7f20"]},"definition":{"lines":[2221,2221],"byte_range":[159614,159981],"five":[367,1,0,0,"05e8bb69cef5"]},"arrow":{"lines":[2220,2221],"byte_range":[159580,159981],"five":[401,2,0,0,"b3033c32a0c6"]},"payload":{"line":2227,"byte_range":[165389,166584],"five":[1195,0,0,0,"023ee95f4564"]},"payload_sha":"2216ba06fef7","output":{"line":2227,"byte_range":[166458,166461],"five":[3,0,0,0,"33f88a451fd4"],"type":"int","value":-22},"type":["int"],"units":["return code"],"events":[{"kind":"RESULT","value":-22,"type":"int"}],"cause":{"edge":"E03","key":"E02.R","step":1,"reason":"R == 0"},"view":"V0","access":[{"step":1,"key":"E03","state":"OBTAINED","value":false,"source":{"line":2164,"byte_range":[110278,110283],"five":[5,0,0,0,"fcbcf165908d"],"type":"bool","value":false,"key":["arrow","E03","case_C06","output"]}},{"step":2,"key":"E04","state":"SKIPPED","value":null,"source":null},{"step":3,"key":"E05","state":"SKIPPED","value":null,"source":null}]}
  "A.C06.E07": {"key":["cells","C06","E07","output"],"line":{"lines":[2196,2196],"byte_range":[116762,117948],"five":[1186,1,0,0,"c5f95e46f99a"]},"definition":{"lines":[2117,2117],"byte_range":[39322,39739],"five":[417,1,0,0,"64e119a035c4"]},"arrow":{"lines":[2117,2117],"byte_range":[39322,39739],"five":[417,1,0,0,"64e119a035c4"]},"payload":{"line":2196,"byte_range":[116771,117947],"five":[1176,0,0,0,"5b9d838a88db"]},"payload_sha":"5b9d838a88db","output":{"line":2196,"byte_range":[117808,117812],"five":[4,0,0,0,"74234e98afe7"],"type":"null","value":null},"type":["u16","u16","unsigned long"],"units":["bytes per logical sector","sectors per cluster","bytes per block"],"events":[],"cause":{"edge":"E03","key":"E02.R","step":1,"reason":"R == 0"},"view":"V0","access":[{"step":1,"key":"E06","state":"OBTAINED","value":-22,"source":{"line":2195,"byte_range":[116656,116659],"five":[3,0,0,0,"33f88a451fd4"],"type":"int","value":-22,"key":["cells","C06","E06","output"]}},{"step":2,"key":"E02.L","state":"SKIPPED","value":null,"source":null},{"step":3,"key":"E02.S","state":"SKIPPED","value":null,"source":null},{"step":4,"key":"sb.s_blocksize","state":"SKIPPED","value":null}]}
  "B.C06.E07": {"key":["arrow","E07","case_C06","output"],"line":{"lines":[2248,2248],"byte_range":[187561,188990],"five":[1429,1,0,0,"25587c2884d6"]},"definition":{"lines":[2242,2242],"byte_range":[180301,180798],"five":[497,1,0,0,"c5bfe868f2c1"]},"arrow":{"lines":[2241,2242],"byte_range":[180264,180798],"five":[534,2,0,0,"3bec17399865"]},"payload":{"line":2248,"byte_range":[187574,188988],"five":[1414,0,0,0,"f67dfde4b351"]},"payload_sha":"1558ce606acc","output":{"line":2248,"byte_range":[188830,188834],"five":[4,0,0,0,"74234e98afe7"],"type":"null","value":null},"type":["u16","u16","unsigned long"],"units":["bytes per logical sector","sectors per cluster","bytes per block"],"events":[],"cause":{"edge":"E03","key":"E02.R","step":1,"reason":"R == 0"},"view":"V0","access":[{"step":1,"key":"E06","state":"OBTAINED","value":-22,"source":{"line":2227,"byte_range":[166458,166461],"five":[3,0,0,0,"33f88a451fd4"],"type":"int","value":-22,"key":["arrow","E06","case_C06","output"]}},{"step":2,"key":"E02.L","state":"SKIPPED","value":null,"source":null},{"step":3,"key":"E02.S","state":"SKIPPED","value":null,"source":null},{"step":4,"key":"sb.s_blocksize","state":"SKIPPED","value":null}]}
  "A.C06.E08": {"key":["cells","C06","E08","output"],"line":{"lines":[2197,2197],"byte_range":[117948,118853],"five":[905,1,0,0,"22bba14817e6"]},"definition":{"lines":[2118,2118],"byte_range":[39739,40010],"five":[271,1,0,0,"7d774274d51b"]},"arrow":{"lines":[2118,2118],"byte_range":[39739,40010],"five":[271,1,0,0,"7d774274d51b"]},"payload":{"line":2197,"byte_range":[117957,118852],"five":[895,0,0,0,"d3aee9612c2b"]},"payload_sha":"d3aee9612c2b","output":{"line":2197,"byte_range":[118789,118793],"five":[4,0,0,0,"74234e98afe7"],"type":"null","value":null},"type":["bool"],"units":["predicate"],"events":[],"cause":{"edge":"E03","key":"E02.R","step":1,"reason":"R == 0"},"view":"V0","access":[{"step":1,"key":"E07.L","state":"VISITED_NULL","value":null,"source":{"line":2196,"byte_range":[117808,117812],"five":[4,0,0,0,"74234e98afe7"],"type":"null","value":null,"key":["cells","C06","E07","output"]}},{"step":2,"key":"E07.s_blocksize","state":"SKIPPED","value":null,"source":null}]}
  "B.C06.E08": {"key":["arrow","E08","case_C06","output"],"line":{"lines":[2269,2269],"byte_range":[211200,212293],"five":[1093,1,0,0,"2c8916975dd8"]},"definition":{"lines":[2263,2263],"byte_range":[205868,206193],"five":[325,1,0,0,"2744019e3a38"]},"arrow":{"lines":[2262,2263],"byte_range":[205833,206193],"five":[360,2,0,0,"78b040a61e6d"]},"payload":{"line":2269,"byte_range":[211213,212291],"five":[1078,0,0,0,"57d56f391fa4"]},"payload_sha":"965d452d17d4","output":{"line":2269,"byte_range":[212217,212221],"five":[4,0,0,0,"74234e98afe7"],"type":"null","value":null},"type":["bool"],"units":["predicate"],"events":[],"cause":{"edge":"E03","key":"E02.R","step":1,"reason":"R == 0"},"view":"V0","access":[{"step":1,"key":"E07.L","state":"VISITED_NULL","value":null,"source":{"line":2248,"byte_range":[188830,188834],"five":[4,0,0,0,"74234e98afe7"],"type":"null","value":null,"key":["arrow","E07","case_C06","output"]}},{"step":2,"key":"E07.s_blocksize","state":"SKIPPED","value":null,"source":null}]}
  "A.C06.E09": {"key":["cells","C06","E09","output"],"line":{"lines":[2198,2198],"byte_range":[118853,119864],"five":[1011,1,0,0,"2d0a6e233e1b"]},"definition":{"lines":[2119,2119],"byte_range":[40010,40497],"five":[487,1,0,0,"f5fb005ade78"]},"arrow":{"lines":[2119,2119],"byte_range":[40010,40497],"five":[487,1,0,0,"f5fb005ade78"]},"payload":{"line":2198,"byte_range":[118862,119863],"five":[1001,0,0,0,"129d69254415"]},"payload_sha":"129d69254415","output":{"line":2198,"byte_range":[119695,119699],"five":[4,0,0,0,"74234e98afe7"],"type":"null","value":null},"type":["unsigned int","int","int","u16"],"units":["bytes per cluster","one-based bit position","zero-based bit index","zero-based bit index"],"events":[],"cause":{"edge":"E03","key":"E02.R","step":1,"reason":"R == 0"},"view":"V0","access":[{"step":1,"key":"E08","state":"VISITED_NULL","value":null,"source":{"line":2197,"byte_range":[118789,118793],"five":[4,0,0,0,"74234e98afe7"],"type":"null","value":null,"key":["cells","C06","E08","output"]}},{"step":2,"key":"E07.s_blocksize","state":"SKIPPED","value":null,"source":null},{"step":3,"key":"E07.S","state":"SKIPPED","value":null,"source":null}]}
  "B.C06.E09": {"key":["arrow","E09","case_C06","output"],"line":{"lines":[2290,2290],"byte_range":[232790,234016],"five":[1226,1,0,0,"8af258a3d81b"]},"definition":{"lines":[2284,2284],"byte_range":[225126,225705],"five":[579,1,0,0,"c40dc9ebdabc"]},"arrow":{"lines":[2283,2284],"byte_range":[225090,225705],"five":[615,2,0,0,"e0133dfece16"]},"payload":{"line":2290,"byte_range":[232803,234014],"five":[1211,0,0,0,"6576701b3283"]},"payload_sha":"a3f8cc2569ce","output":{"line":2290,"byte_range":[233823,233827],"five":[4,0,0,0,"74234e98afe7"],"type":"null","value":null},"type":["unsigned int","int","int","u16"],"units":["bytes per cluster","one-based bit position","zero-based bit index","zero-based bit index"],"events":[],"cause":{"edge":"E03","key":"E02.R","step":1,"reason":"R == 0"},"view":"V0","access":[{"step":1,"key":"E08","state":"VISITED_NULL","value":null,"source":{"line":2269,"byte_range":[212217,212221],"five":[4,0,0,0,"74234e98afe7"],"type":"null","value":null,"key":["arrow","E08","case_C06","output"]}},{"step":2,"key":"E07.s_blocksize","state":"SKIPPED","value":null,"source":null},{"step":3,"key":"E07.S","state":"SKIPPED","value":null,"source":null}]}
  "A.C06.E10": {"key":["cells","C06","E10","output"],"line":{"lines":[2199,2199],"byte_range":[119864,120991],"five":[1127,1,0,0,"052c987386bb"]},"definition":{"lines":[2120,2120],"byte_range":[40497,40966],"five":[469,1,0,0,"da9022208400"]},"arrow":{"lines":[2120,2120],"byte_range":[40497,40966],"five":[469,1,0,0,"da9022208400"]},"payload":{"line":2199,"byte_range":[119873,120990],"five":[1117,0,0,0,"f1e39f3375c7"]},"payload_sha":"f1e39f3375c7","output":{"line":2199,"byte_range":[120836,120840],"five":[4,0,0,0,"74234e98afe7"],"type":"null","value":null},"type":["u8","u8","u16","unsigned long","unsigned long"],"units":["copies","bits","sectors","sectors per copy","cluster number"],"events":[],"cause":{"edge":"E03","key":"E02.R","step":1,"reason":"R == 0"},"view":"V0","access":[{"step":1,"key":"E08","state":"VISITED_NULL","value":null,"source":{"line":2197,"byte_range":[118789,118793],"five":[4,0,0,0,"74234e98afe7"],"type":"null","value":null,"key":["cells","C06","E08","output"]}},{"step":2,"key":"E02.F","state":"SKIPPED","value":null,"source":null},{"step":3,"key":"E02.R","state":"SKIPPED","value":null,"source":null},{"step":4,"key":"E02.X","state":"SKIPPED","value":null,"source":null}]}
  "B.C06.E10": {"key":["arrow","E10","case_C06","output"],"line":{"lines":[2311,2311],"byte_range":[258098,259479],"five":[1381,1,0,0,"760953793992"]},"definition":{"lines":[2305,2305],"byte_range":[250172,250733],"five":[561,1,0,0,"daba4a48db6b"]},"arrow":{"lines":[2304,2305],"byte_range":[250139,250733],"five":[594,2,0,0,"43f2fc071fe5"]},"payload":{"line":2311,"byte_range":[258111,259477],"five":[1366,0,0,0,"80ebfc4549ab"]},"payload_sha":"3b0cfcaf9bc4","output":{"line":2311,"byte_range":[259296,259300],"five":[4,0,0,0,"74234e98afe7"],"type":"null","value":null},"type":["u8","u8","u16","unsigned long","unsigned long"],"units":["copies","bits","sectors","sectors per copy","cluster number"],"events":[],"cause":{"edge":"E03","key":"E02.R","step":1,"reason":"R == 0"},"view":"V0","access":[{"step":1,"key":"E08","state":"VISITED_NULL","value":null,"source":{"line":2269,"byte_range":[212217,212221],"five":[4,0,0,0,"74234e98afe7"],"type":"null","value":null,"key":["arrow","E08","case_C06","output"]}},{"step":2,"key":"E02.F","state":"SKIPPED","value":null,"source":null},{"step":3,"key":"E02.R","state":"SKIPPED","value":null,"source":null},{"step":4,"key":"E02.X","state":"SKIPPED","value":null,"source":null}]}
  "A.C06.E11": {"key":["cells","C06","E11","output"],"line":{"lines":[2200,2200],"byte_range":[120991,122398],"five":[1407,1,0,0,"fe3e493e68dd"]},"definition":{"lines":[2121,2121],"byte_range":[40966,41451],"five":[485,1,0,0,"382c6da0627d"]},"arrow":{"lines":[2121,2121],"byte_range":[40966,41451],"five":[485,1,0,0,"382c6da0627d"]},"payload":{"line":2200,"byte_range":[121000,122397],"five":[1397,0,0,0,"edf005cb3b6f"]},"payload_sha":"edf005cb3b6f","output":{"line":2200,"byte_range":[122243,122247],"five":[4,0,0,0,"74234e98afe7"],"type":"null","value":null},"type":["u8","u8","u16","unsigned long","unsigned long"],"units":["copies","bits","sectors","sectors per copy","cluster number"],"events":[],"cause":{"edge":"E03","key":"E02.R","step":1,"reason":"R == 0"},"view":"V0","access":[{"step":1,"key":"E10","state":"VISITED_NULL","value":null,"source":{"line":2199,"byte_range":[120836,120840],"five":[4,0,0,0,"74234e98afe7"],"type":"null","value":null,"key":["cells","C06","E10","output"]}},{"step":2,"key":"E10.fat_length","state":"SKIPPED","value":null,"source":null},{"step":3,"key":"E02.Y","state":"SKIPPED","value":null,"source":null},{"step":4,"key":"E02.Y","state":"SKIPPED","value":null,"source":null},{"step":5,"key":"E02.Z","state":"SKIPPED","value":null,"source":null}]}
  "B.C06.E11": {"key":["arrow","E11","case_C06","output"],"line":{"lines":[2332,2332],"byte_range":[286084,287794],"five":[1710,1,0,0,"18a8ad362009"]},"definition":{"lines":[2326,2326],"byte_range":[276932,277513],"five":[581,1,0,0,"a7ba8f14ff32"]},"arrow":{"lines":[2325,2326],"byte_range":[276895,277513],"five":[618,2,0,0,"d248ac23f0aa"]},"payload":{"line":2332,"byte_range":[286097,287792],"five":[1695,0,0,0,"253fa117b1ad"]},"payload_sha":"246a1deb33ba","output":{"line":2332,"byte_range":[287611,287615],"five":[4,0,0,0,"74234e98afe7"],"type":"null","value":null},"type":["u8","u8","u16","unsigned long","unsigned long"],"units":["copies","bits","sectors","sectors per copy","cluster number"],"events":[],"cause":{"edge":"E03","key":"E02.R","step":1,"reason":"R == 0"},"view":"V0","access":[{"step":1,"key":"E10","state":"VISITED_NULL","value":null,"source":{"line":2311,"byte_range":[259296,259300],"five":[4,0,0,0,"74234e98afe7"],"type":"null","value":null,"key":["arrow","E10","case_C06","output"]}},{"step":2,"key":"E10.fat_length","state":"SKIPPED","value":null,"source":null},{"step":3,"key":"E02.Y","state":"SKIPPED","value":null,"source":null},{"step":4,"key":"E02.Y","state":"SKIPPED","value":null,"source":null},{"step":5,"key":"E02.Z","state":"SKIPPED","value":null,"source":null}]}
  "A.C06.E12": {"key":["cells","C06","E12","output"],"line":{"lines":[2201,2201],"byte_range":[122398,123830],"five":[1432,1,0,0,"323d8827ac4e"]},"definition":{"lines":[2122,2122],"byte_range":[41451,41810],"five":[359,1,0,0,"586cc5120b8e"]},"arrow":{"lines":[2122,2122],"byte_range":[41451,41810],"five":[359,1,0,0,"586cc5120b8e"]},"payload":{"line":2201,"byte_range":[122407,123829],"five":[1422,0,0,0,"96e0969c058c"]},"payload_sha":"96e0969c058c","output":{"line":2201,"byte_range":[123645,123664],"five":[19,0,0,0,"36cb5b80af60"],"type":"list","value":["OUT_INVALID",-22]},"type":["label","int"],"units":["out_invalid / out_fail / branch end","return code"],"events":[{"kind":"RESULT","value":["OUT_INVALID",-22],"type":"list"}],"cause":{"edge":"E03","key":"E02.R","step":1,"reason":"R == 0"},"view":"V0","access":[{"step":1,"key":"E06","state":"OBTAINED","value":-22,"source":{"line":2195,"byte_range":[116656,116659],"five":[3,0,0,0,"33f88a451fd4"],"type":"int","value":-22,"key":["cells","C06","E06","output"]}},{"step":2,"key":"E08","state":"SKIPPED","value":null,"source":null},{"step":3,"key":"E07","state":"SKIPPED","value":null,"source":null},{"step":4,"key":"E09","state":"SKIPPED","value":null,"source":null},{"step":5,"key":"E11","state":"SKIPPED","value":null,"source":null}]}
  "B.C06.E12": {"key":["arrow","E12","case_C06","output"],"line":{"lines":[2353,2353],"byte_range":[318821,320558],"five":[1737,1,0,0,"992234c5a22b"]},"definition":{"lines":[2347,2347],"byte_range":[308746,309179],"five":[433,1,0,0,"7c9f1566fdfc"]},"arrow":{"lines":[2346,2347],"byte_range":[308707,309179],"five":[472,2,0,0,"83f0f8a527af"]},"payload":{"line":2353,"byte_range":[318834,320556],"five":[1722,0,0,0,"a8631e6fa6be"]},"payload_sha":"588845e37080","output":{"line":2353,"byte_range":[320343,320364],"five":[21,0,0,0,"4189311562ba"],"type":"list","value":["OUT_INVALID",-22]},"type":["label","int"],"units":["out_invalid / out_fail / branch end","return code"],"events":[{"kind":"RESULT","value":["OUT_INVALID",-22],"type":"list"}],"cause":{"edge":"E03","key":"E02.R","step":1,"reason":"R == 0"},"view":"V0","access":[{"step":1,"key":"E06","state":"OBTAINED","value":-22,"source":{"line":2227,"byte_range":[166458,166461],"five":[3,0,0,0,"33f88a451fd4"],"type":"int","value":-22,"key":["arrow","E06","case_C06","output"]}},{"step":2,"key":"E08","state":"SKIPPED","value":null,"source":null},{"step":3,"key":"E07","state":"SKIPPED","value":null,"source":null},{"step":4,"key":"E09","state":"SKIPPED","value":null,"source":null},{"step":5,"key":"E11","state":"SKIPPED","value":null,"source":null}]}
  "A.C11.E01": {"key":["cells","C11","E01","output"],"line":{"lines":[2255,2255],"byte_range":[178430,178893],"five":[463,1,0,0,"c5504e0e5d1b"]},"definition":{"lines":[2111,2111],"byte_range":[37569,37780],"five":[211,1,0,0,"1f19fb6395d6"]},"arrow":{"lines":[2111,2111],"byte_range":[37569,37780],"five":[211,1,0,0,"1f19fb6395d6"]},"payload":{"line":2255,"byte_range":[178439,178892],"five":[453,0,0,0,"6feae358858f"]},"payload_sha":"6feae358858f","output":{"line":2255,"byte_range":[178793,178797],"five":[4,0,0,0,"6de76db082a2"],"type":"str","value":"V0"},"type":["view"],"units":["id"],"events":[{"kind":"RESULT","value":"V0","type":"str"}],"cause":null,"view":"V0","access":[{"step":1,"key":"scenario.selected","state":"OBTAINED","value":"V0"}]}
  "B.C11.E01": {"key":["arrow","E01","case_C11","output"],"line":{"lines":[2127,2127],"byte_range":[43733,44300],"five":[567,1,0,0,"c71322a7f99d"]},"definition":{"lines":[2116,2116],"byte_range":[37804,38063],"five":[259,1,0,0,"f758036ea976"]},"arrow":{"lines":[2115,2116],"byte_range":[37774,38063],"five":[289,2,0,0,"b80a39e3fec8"]},"payload":{"line":2127,"byte_range":[43746,44298],"five":[552,0,0,0,"88be87796ba1"]},"payload_sha":"6a6feb09f019","output":{"line":2127,"byte_range":[44174,44180],"five":[6,0,0,0,"8c3b403959a3"],"type":"str","value":"V0"},"type":["view"],"units":["id"],"events":[{"kind":"RESULT","value":"V0","type":"str"}],"cause":null,"view":"V0","access":[{"step":1,"key":"scenario.selected","state":"OBTAINED","value":"V0"}]}
  "A.C11.E02": {"key":["cells","C11","E02","output"],"line":{"lines":[2256,2256],"byte_range":[178893,181505],"five":[2612,1,0,0,"09e7c9fe1d5f"]},"definition":{"lines":[2112,2112],"byte_range":[37780,38266],"five":[486,1,0,0,"470fd736b1f2"]},"arrow":{"lines":[2112,2112],"byte_range":[37780,38266],"five":[486,1,0,0,"470fd736b1f2"]},"payload":{"line":2256,"byte_range":[178902,181504],"five":[2602,0,0,0,"bbb69333311d"]},"payload_sha":"bbb69333311d","output":{"line":2256,"byte_range":[181219,181240],"five":[21,0,0,0,"3c14709c4a1d"],"type":"list","value":[512,6,32,2,0,1024,5]},"type":["u16","u8","u16","u8","u16","u32","u32"],"units":["bytes per logical sector","sectors per cluster","sectors","copies","sectors per copy","sectors per copy","cluster number"],"events":[{"kind":"RESULT","value":[512,6,32,2,0,1024,5],"type":"list"}],"cause":null,"view":"V0","access":[{"step":1,"key":"E01","state":"OBTAINED","value":"V0","source":{"line":2255,"byte_range":[178793,178797],"five":[4,0,0,0,"6de76db082a2"],"type":"str","value":"V0","key":["cells","C11","E01","output"]}},{"step":2,"key":["V0","L",11],"state":"OBTAINED","value":0,"input_key":["scenario_inputs","C11","physical_bytes","V0",0,1],"byte_offset":11,"input_span":{"line":2102,"byte_range":[35088,35089],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}},{"step":3,"key":["V0","L",12],"state":"OBTAINED","value":2,"input_key":["scenario_inputs","C11","physical_bytes","V0",1,1],"byte_offset":12,"input_span":{"line":2102,"byte_range":[35095,35096],"five":[1,0,0,0,"d4735e3a265e"],"type":"int","value":2}},{"step":4,"key":["V0","S",13],"state":"OBTAINED","value":6,"input_key":["scenario_inputs","C11","physical_bytes","V0",2,1],"byte_offset":13,"input_span":{"line":2102,"byte_range":[35102,35103],"five":[1,0,0,0,"e7f6c011776e"],"type":"int","value":6}},{"step":5,"key":["V0","R",14],"state":"OBTAINED","value":32,"input_key":["scenario_inputs","C11","physical_bytes","V0",3,1],"byte_offset":14,"input_span":{"line":2102,"byte_range":[35109,35111],"five":[2,0,0,0,"e29c9c180c62"],"type":"int","value":32}},{"step":6,"key":["V0","R",15],"state":"OBTAINED","value":0,"input_key":["scenario_inputs","C11","physical_bytes","V0",4,1],"byte_offset":15,"input_span":{"line":2102,"byte_range":[35117,35118],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}},{"step":7,"key":["V0","F",16],"state":"OBTAINED","value":2,"input_key":["scenario_inputs","C11","physical_bytes","V0",5,1],"byte_offset":16,"input_span":{"line":2102,"byte_range":[35124,35125],"five":[1,0,0,0,"d4735e3a265e"],"type":"int","value":2}},{"step":8,"key":["V0","X",22],"state":"OBTAINED","value":0,"input_key":["scenario_inputs","C11","physical_bytes","V0",6,1],"byte_offset":22,"input_span":{"line":2102,"byte_range":[35131,35132],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}},{"step":9,"key":["V0","X",23],"state":"OBTAINED","value":0,"input_key":["scenario_inputs","C11","physical_bytes","V0",7,1],"byte_offset":23,"input_span":{"line":2102,"byte_range":[35138,35139],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}},{"step":10,"key":["V0","Y",36],"state":"OBTAINED","value":0,"input_key":["scenario_inputs","C11","physical_bytes","V0",8,1],"byte_offset":36,"input_span":{"line":2102,"byte_range":[35145,35146],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}},{"step":11,"key":["V0","Y",37],"state":"OBTAINED","value":4,"input_key":["scenario_inputs","C11","physical_bytes","V0",9,1],"byte_offset":37,"input_span":{"line":2102,"byte_range":[35152,35153],"five":[1,0,0,0,"4b227777d4dd"],"type":"int","value":4}},{"step":12,"key":["V0","Y",38],"state":"OBTAINED","value":0,"input_key":["scenario_inputs","C11","physical_bytes","V0",10,1],"byte_offset":38,"input_span":{"line":2102,"byte_range":[35159,35160],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}},{"step":13,"key":["V0","Y",39],"state":"OBTAINED","value":0,"input_key":["scenario_inputs","C11","physical_bytes","V0",11,1],"byte_offset":39,"input_span":{"line":2102,"byte_range":[35166,35167],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}},{"step":14,"key":["V0","Z",44],"state":"OBTAINED","value":5,"input_key":["scenario_inputs","C11","physical_bytes","V0",12,1],"byte_offset":44,"input_span":{"line":2102,"byte_range":[35173,35174],"five":[1,0,0,0,"ef2d127de37b"],"type":"int","value":5}},{"step":15,"key":["V0","Z",45],"state":"OBTAINED","value":0,"input_key":["scenario_inputs","C11","physical_bytes","V0",13,1],"byte_offset":45,"input_span":{"line":2102,"byte_range":[35180,35181],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}},{"step":16,"key":["V0","Z",46],"state":"OBTAINED","value":0,"input_key":["scenario_inputs","C11","physical_bytes","V0",14,1],"byte_offset":46,"input_span":{"line":2102,"byte_range":[35187,35188],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}},{"step":17,"key":["V0","Z",47],"state":"OBTAINED","value":0,"input_key":["scenario_inputs","C11","physical_bytes","V0",15,1],"byte_offset":47,"input_span":{"line":2102,"byte_range":[35194,35195],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}}]}
  "B.C11.E02": {"key":["arrow","E02","case_C11","output"],"line":{"lines":[2148,2148],"byte_range":[80642,83821],"five":[3179,1,0,0,"b27b065f156e"]},"definition":{"lines":[2137,2137],"byte_range":[48303,48901],"five":[598,1,0,0,"d3d2f6ee9ce7"]},"arrow":{"lines":[2136,2137],"byte_range":[48273,48901],"five":[628,2,0,0,"d20b72410c68"]},"payload":{"line":2148,"byte_range":[80655,83819],"five":[3164,0,0,0,"e4b767252cc5"]},"payload_sha":"27f931128f53","output":{"line":2148,"byte_range":[83489,83510],"five":[21,0,0,0,"3c14709c4a1d"],"type":"list","value":[512,6,32,2,0,1024,5]},"type":["u16","u8","u16","u8","u16","u32","u32"],"units":["bytes per logical sector","sectors per cluster","sectors","copies","sectors per copy","sectors per copy","cluster number"],"events":[{"kind":"RESULT","value":[512,6,32,2,0,1024,5],"type":"list"}],"cause":null,"view":"V0","access":[{"step":1,"key":"E01","state":"OBTAINED","value":"V0","source":{"line":2127,"byte_range":[44174,44180],"five":[6,0,0,0,"8c3b403959a3"],"type":"str","value":"V0","key":["arrow","E01","case_C11","output"]}},{"step":2,"key":["V0","L",11],"state":"OBTAINED","value":0,"input_key":["input_comment","C11","physical_bytes","V0",0,1],"byte_offset":11,"input_span":{"line":2107,"byte_range":[35250,35251],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}},{"step":3,"key":["V0","L",12],"state":"OBTAINED","value":2,"input_key":["input_comment","C11","physical_bytes","V0",1,1],"byte_offset":12,"input_span":{"line":2107,"byte_range":[35257,35258],"five":[1,0,0,0,"d4735e3a265e"],"type":"int","value":2}},{"step":4,"key":["V0","S",13],"state":"OBTAINED","value":6,"input_key":["input_comment","C11","physical_bytes","V0",2,1],"byte_offset":13,"input_span":{"line":2107,"byte_range":[35264,35265],"five":[1,0,0,0,"e7f6c011776e"],"type":"int","value":6}},{"step":5,"key":["V0","R",14],"state":"OBTAINED","value":32,"input_key":["input_comment","C11","physical_bytes","V0",3,1],"byte_offset":14,"input_span":{"line":2107,"byte_range":[35271,35273],"five":[2,0,0,0,"e29c9c180c62"],"type":"int","value":32}},{"step":6,"key":["V0","R",15],"state":"OBTAINED","value":0,"input_key":["input_comment","C11","physical_bytes","V0",4,1],"byte_offset":15,"input_span":{"line":2107,"byte_range":[35279,35280],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}},{"step":7,"key":["V0","F",16],"state":"OBTAINED","value":2,"input_key":["input_comment","C11","physical_bytes","V0",5,1],"byte_offset":16,"input_span":{"line":2107,"byte_range":[35286,35287],"five":[1,0,0,0,"d4735e3a265e"],"type":"int","value":2}},{"step":8,"key":["V0","X",22],"state":"OBTAINED","value":0,"input_key":["input_comment","C11","physical_bytes","V0",6,1],"byte_offset":22,"input_span":{"line":2107,"byte_range":[35293,35294],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}},{"step":9,"key":["V0","X",23],"state":"OBTAINED","value":0,"input_key":["input_comment","C11","physical_bytes","V0",7,1],"byte_offset":23,"input_span":{"line":2107,"byte_range":[35300,35301],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}},{"step":10,"key":["V0","Y",36],"state":"OBTAINED","value":0,"input_key":["input_comment","C11","physical_bytes","V0",8,1],"byte_offset":36,"input_span":{"line":2107,"byte_range":[35307,35308],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}},{"step":11,"key":["V0","Y",37],"state":"OBTAINED","value":4,"input_key":["input_comment","C11","physical_bytes","V0",9,1],"byte_offset":37,"input_span":{"line":2107,"byte_range":[35314,35315],"five":[1,0,0,0,"4b227777d4dd"],"type":"int","value":4}},{"step":12,"key":["V0","Y",38],"state":"OBTAINED","value":0,"input_key":["input_comment","C11","physical_bytes","V0",10,1],"byte_offset":38,"input_span":{"line":2107,"byte_range":[35321,35322],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}},{"step":13,"key":["V0","Y",39],"state":"OBTAINED","value":0,"input_key":["input_comment","C11","physical_bytes","V0",11,1],"byte_offset":39,"input_span":{"line":2107,"byte_range":[35328,35329],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}},{"step":14,"key":["V0","Z",44],"state":"OBTAINED","value":5,"input_key":["input_comment","C11","physical_bytes","V0",12,1],"byte_offset":44,"input_span":{"line":2107,"byte_range":[35335,35336],"five":[1,0,0,0,"ef2d127de37b"],"type":"int","value":5}},{"step":15,"key":["V0","Z",45],"state":"OBTAINED","value":0,"input_key":["input_comment","C11","physical_bytes","V0",13,1],"byte_offset":45,"input_span":{"line":2107,"byte_range":[35342,35343],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}},{"step":16,"key":["V0","Z",46],"state":"OBTAINED","value":0,"input_key":["input_comment","C11","physical_bytes","V0",14,1],"byte_offset":46,"input_span":{"line":2107,"byte_range":[35349,35350],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}},{"step":17,"key":["V0","Z",47],"state":"OBTAINED","value":0,"input_key":["input_comment","C11","physical_bytes","V0",15,1],"byte_offset":47,"input_span":{"line":2107,"byte_range":[35356,35357],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}}]}
  "A.C11.E03": {"key":["cells","C11","E03","output"],"line":{"lines":[2257,2257],"byte_range":[181505,182117],"five":[612,1,0,0,"bbf67d13fecd"]},"definition":{"lines":[2113,2113],"byte_range":[38266,38497],"five":[231,1,0,0,"375fb25f6020"]},"arrow":{"lines":[2113,2113],"byte_range":[38266,38497],"five":[231,1,0,0,"375fb25f6020"]},"payload":{"line":2257,"byte_range":[181514,182116],"five":[602,0,0,0,"7f7d46b4d498"]},"payload_sha":"7f7d46b4d498","output":{"line":2257,"byte_range":[182009,182013],"five":[4,0,0,0,"b5bea41b6c62"],"type":"bool","value":true},"type":["bool"],"units":["predicate"],"events":[{"kind":"RESULT","value":true,"type":"bool"}],"cause":null,"view":"V0","access":[{"step":1,"key":"E02.R","state":"OBTAINED","value":32,"source":{"line":2256,"byte_range":[181226,181228],"five":[2,0,0,0,"e29c9c180c62"],"type":"int","value":32,"key":["cells","C11","E02","output",2]}}]}
  "B.C11.E03": {"key":["arrow","E03","case_C11","output"],"line":{"lines":[2169,2169],"byte_range":[113398,114145],"five":[747,1,0,0,"55b2ae2ba743"]},"definition":{"lines":[2158,2158],"byte_range":[105573,105856],"five":[283,1,0,0,"5234299945bf"]},"arrow":{"lines":[2157,2158],"byte_range":[105542,105856],"five":[314,2,0,0,"8c2d1a4afb97"]},"payload":{"line":2169,"byte_range":[113411,114143],"five":[732,0,0,0,"968da94b7bb9"]},"payload_sha":"74d37f559f9f","output":{"line":2169,"byte_range":[114015,114019],"five":[4,0,0,0,"b5bea41b6c62"],"type":"bool","value":true},"type":["bool"],"units":["predicate"],"events":[{"kind":"RESULT","value":true,"type":"bool"}],"cause":null,"view":"V0","access":[{"step":1,"key":"E02.R","state":"OBTAINED","value":32,"source":{"line":2148,"byte_range":[83496,83498],"five":[2,0,0,0,"e29c9c180c62"],"type":"int","value":32,"key":["arrow","E02","case_C11","output",2]}}]}
  "A.C11.E04": {"key":["cells","C11","E04","output"],"line":{"lines":[2258,2258],"byte_range":[182117,182874],"five":[757,1,0,0,"4ebe05b2c26b"]},"definition":{"lines":[2114,2114],"byte_range":[38497,38756],"five":[259,1,0,0,"da1783ba427b"]},"arrow":{"lines":[2114,2114],"byte_range":[38497,38756],"five":[259,1,0,0,"da1783ba427b"]},"payload":{"line":2258,"byte_range":[182126,182873],"five":[747,0,0,0,"16e2f4850728"]},"payload_sha":"16e2f4850728","output":{"line":2258,"byte_range":[182766,182770],"five":[4,0,0,0,"b5bea41b6c62"],"type":"bool","value":true},"type":["bool"],"units":["predicate"],"events":[{"kind":"RESULT","value":true,"type":"bool"}],"cause":null,"view":"V0","access":[{"step":1,"key":"E03","state":"OBTAINED","value":true,"source":{"line":2257,"byte_range":[182009,182013],"five":[4,0,0,0,"b5bea41b6c62"],"type":"bool","value":true,"key":["cells","C11","E03","output"]}},{"step":2,"key":"E02.F","state":"OBTAINED","value":2,"source":{"line":2256,"byte_range":[181229,181230],"five":[1,0,0,0,"d4735e3a265e"],"type":"int","value":2,"key":["cells","C11","E02","output",3]}}]}
  "B.C11.E04": {"key":["arrow","E04","case_C11","output"],"line":{"lines":[2190,2190],"byte_range":[129614,130539],"five":[925,1,0,0,"a80dbce6a7ff"]},"definition":{"lines":[2179,2179],"byte_range":[119888,120201],"five":[313,1,0,0,"46e850661941"]},"arrow":{"lines":[2178,2179],"byte_range":[119850,120201],"five":[351,2,0,0,"f17d40e6613b"]},"payload":{"line":2190,"byte_range":[129627,130537],"five":[910,0,0,0,"3eee7a3a48e0"]},"payload_sha":"c2f90c6c68d9","output":{"line":2190,"byte_range":[130409,130413],"five":[4,0,0,0,"b5bea41b6c62"],"type":"bool","value":true},"type":["bool"],"units":["predicate"],"events":[{"kind":"RESULT","value":true,"type":"bool"}],"cause":null,"view":"V0","access":[{"step":1,"key":"E03","state":"OBTAINED","value":true,"source":{"line":2169,"byte_range":[114015,114019],"five":[4,0,0,0,"b5bea41b6c62"],"type":"bool","value":true,"key":["arrow","E03","case_C11","output"]}},{"step":2,"key":"E02.F","state":"OBTAINED","value":2,"source":{"line":2148,"byte_range":[83499,83500],"five":[1,0,0,0,"d4735e3a265e"],"type":"int","value":2,"key":["arrow","E02","case_C11","output",3]}}]}
  "A.C11.E05": {"key":["cells","C11","E05","output"],"line":{"lines":[2259,2259],"byte_range":[182874,183831],"five":[957,1,0,0,"ce6fbae80232"]},"definition":{"lines":[2115,2115],"byte_range":[38756,39021],"five":[265,1,0,0,"0e314e1fe2af"]},"arrow":{"lines":[2115,2115],"byte_range":[38756,39021],"five":[265,1,0,0,"0e314e1fe2af"]},"payload":{"line":2259,"byte_range":[182883,183830],"five":[947,0,0,0,"b5b815d8147c"]},"payload_sha":"b5b815d8147c","output":{"line":2259,"byte_range":[183723,183727],"five":[4,0,0,0,"b5bea41b6c62"],"type":"bool","value":true},"type":["bool"],"units":["predicate"],"events":[{"kind":"RESULT","value":true,"type":"bool"}],"cause":null,"view":"V0","access":[{"step":1,"key":"E04","state":"OBTAINED","value":true,"source":{"line":2258,"byte_range":[182766,182770],"five":[4,0,0,0,"b5bea41b6c62"],"type":"bool","value":true,"key":["cells","C11","E04","output"]}},{"step":2,"key":"E02.X","state":"OBTAINED","value":0,"source":{"line":2256,"byte_range":[181231,181232],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0,"key":["cells","C11","E02","output",4]}},{"step":3,"key":"E02.Y","state":"OBTAINED","value":1024,"source":{"line":2256,"byte_range":[181233,181237],"five":[4,0,0,0,"e39eef82f61b"],"type":"int","value":1024,"key":["cells","C11","E02","output",5]}}]}
  "B.C11.E05": {"key":["arrow","E05","case_C11","output"],"line":{"lines":[2211,2211],"byte_range":[149769,150935],"five":[1166,1,0,0,"9f4e7955aeba"]},"definition":{"lines":[2200,2200],"byte_range":[137518,137839],"five":[321,1,0,0,"1045570f0ec9"]},"arrow":{"lines":[2199,2200],"byte_range":[137482,137839],"five":[357,2,0,0,"5c65eab6a9c6"]},"payload":{"line":2211,"byte_range":[149782,150933],"five":[1151,0,0,0,"ab82eead8179"]},"payload_sha":"0d9065bd736e","output":{"line":2211,"byte_range":[150805,150809],"five":[4,0,0,0,"b5bea41b6c62"],"type":"bool","value":true},"type":["bool"],"units":["predicate"],"events":[{"kind":"RESULT","value":true,"type":"bool"}],"cause":null,"view":"V0","access":[{"step":1,"key":"E04","state":"OBTAINED","value":true,"source":{"line":2190,"byte_range":[130409,130413],"five":[4,0,0,0,"b5bea41b6c62"],"type":"bool","value":true,"key":["arrow","E04","case_C11","output"]}},{"step":2,"key":"E02.X","state":"OBTAINED","value":0,"source":{"line":2148,"byte_range":[83501,83502],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0,"key":["arrow","E02","case_C11","output",4]}},{"step":3,"key":"E02.Y","state":"OBTAINED","value":1024,"source":{"line":2148,"byte_range":[83503,83507],"five":[4,0,0,0,"e39eef82f61b"],"type":"int","value":1024,"key":["arrow","E02","case_C11","output",5]}}]}
  "A.C11.E06": {"key":["cells","C11","E06","output"],"line":{"lines":[2260,2260],"byte_range":[183831,184717],"five":[886,1,0,0,"49d6e2ce7550"]},"definition":{"lines":[2116,2116],"byte_range":[39021,39322],"five":[301,1,0,0,"0608e171e5aa"]},"arrow":{"lines":[2116,2116],"byte_range":[39021,39322],"five":[301,1,0,0,"0608e171e5aa"]},"payload":{"line":2260,"byte_range":[183840,184716],"five":[876,0,0,0,"8ee92668c749"]},"payload_sha":"8ee92668c749","output":{"line":2260,"byte_range":[184615,184616],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0},"type":["int"],"units":["return code"],"events":[{"kind":"RESULT","value":0,"type":"int"}],"cause":null,"view":"V0","access":[{"step":1,"key":"E03","state":"OBTAINED","value":true,"source":{"line":2257,"byte_range":[182009,182013],"five":[4,0,0,0,"b5bea41b6c62"],"type":"bool","value":true,"key":["cells","C11","E03","output"]}},{"step":2,"key":"E04","state":"OBTAINED","value":true,"source":{"line":2258,"byte_range":[182766,182770],"five":[4,0,0,0,"b5bea41b6c62"],"type":"bool","value":true,"key":["cells","C11","E04","output"]}},{"step":3,"key":"E05","state":"OBTAINED","value":true,"source":{"line":2259,"byte_range":[183723,183727],"five":[4,0,0,0,"b5bea41b6c62"],"type":"bool","value":true,"key":["cells","C11","E05","output"]}}]}
  "B.C11.E06": {"key":["arrow","E06","case_C11","output"],"line":{"lines":[2232,2232],"byte_range":[171194,172273],"five":[1079,1,0,0,"e4b5c86f54f8"]},"definition":{"lines":[2221,2221],"byte_range":[159614,159981],"five":[367,1,0,0,"05e8bb69cef5"]},"arrow":{"lines":[2220,2221],"byte_range":[159580,159981],"five":[401,2,0,0,"b3033c32a0c6"]},"payload":{"line":2232,"byte_range":[171207,172271],"five":[1064,0,0,0,"23019727ec55"]},"payload_sha":"325e093f9207","output":{"line":2232,"byte_range":[172149,172150],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0},"type":["int"],"units":["return code"],"events":[{"kind":"RESULT","value":0,"type":"int"}],"cause":null,"view":"V0","access":[{"step":1,"key":"E03","state":"OBTAINED","value":true,"source":{"line":2169,"byte_range":[114015,114019],"five":[4,0,0,0,"b5bea41b6c62"],"type":"bool","value":true,"key":["arrow","E03","case_C11","output"]}},{"step":2,"key":"E04","state":"OBTAINED","value":true,"source":{"line":2190,"byte_range":[130409,130413],"five":[4,0,0,0,"b5bea41b6c62"],"type":"bool","value":true,"key":["arrow","E04","case_C11","output"]}},{"step":3,"key":"E05","state":"OBTAINED","value":true,"source":{"line":2211,"byte_range":[150805,150809],"five":[4,0,0,0,"b5bea41b6c62"],"type":"bool","value":true,"key":["arrow","E05","case_C11","output"]}}]}
  "A.C11.E07": {"key":["cells","C11","E07","output"],"line":{"lines":[2261,2261],"byte_range":[184717,185845],"five":[1128,1,0,0,"6986f043d28f"]},"definition":{"lines":[2117,2117],"byte_range":[39322,39739],"five":[417,1,0,0,"64e119a035c4"]},"arrow":{"lines":[2117,2117],"byte_range":[39322,39739],"five":[417,1,0,0,"64e119a035c4"]},"payload":{"line":2261,"byte_range":[184726,185844],"five":[1118,0,0,0,"54012999b566"]},"payload_sha":"54012999b566","output":{"line":2261,"byte_range":[185647,185658],"five":[11,0,0,0,"ee3e23c34bbf"],"type":"list","value":[512,6,512]},"type":["u16","u16","unsigned long"],"units":["bytes per logical sector","sectors per cluster","bytes per block"],"events":[{"kind":"RESULT","value":[512,6,512],"type":"list"}],"cause":null,"view":"V0","access":[{"step":1,"key":"E06","state":"OBTAINED","value":0,"source":{"line":2260,"byte_range":[184615,184616],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0,"key":["cells","C11","E06","output"]}},{"step":2,"key":"E02.L","state":"OBTAINED","value":512,"source":{"line":2256,"byte_range":[181220,181223],"five":[3,0,0,0,"94f8607915df"],"type":"int","value":512,"key":["cells","C11","E02","output",0]}},{"step":3,"key":"E02.S","state":"OBTAINED","value":6,"source":{"line":2256,"byte_range":[181224,181225],"five":[1,0,0,0,"e7f6c011776e"],"type":"int","value":6,"key":["cells","C11","E02","output",1]}},{"step":4,"key":"sb.s_blocksize","state":"OBTAINED","value":512}]}
  "B.C11.E07": {"key":["arrow","E07","case_C11","output"],"line":{"lines":[2253,2253],"byte_range":[194570,195921],"five":[1351,1,0,0,"a629012ed419"]},"definition":{"lines":[2242,2242],"byte_range":[180301,180798],"five":[497,1,0,0,"c5bfe868f2c1"]},"arrow":{"lines":[2241,2242],"byte_range":[180264,180798],"five":[534,2,0,0,"3bec17399865"]},"payload":{"line":2253,"byte_range":[194583,195919],"five":[1336,0,0,0,"1650e9d8ac79"]},"payload_sha":"8919543d95cd","output":{"line":2253,"byte_range":[195693,195704],"five":[11,0,0,0,"ee3e23c34bbf"],"type":"list","value":[512,6,512]},"type":["u16","u16","unsigned long"],"units":["bytes per logical sector","sectors per cluster","bytes per block"],"events":[{"kind":"RESULT","value":[512,6,512],"type":"list"}],"cause":null,"view":"V0","access":[{"step":1,"key":"E06","state":"OBTAINED","value":0,"source":{"line":2232,"byte_range":[172149,172150],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0,"key":["arrow","E06","case_C11","output"]}},{"step":2,"key":"E02.L","state":"OBTAINED","value":512,"source":{"line":2148,"byte_range":[83490,83493],"five":[3,0,0,0,"94f8607915df"],"type":"int","value":512,"key":["arrow","E02","case_C11","output",0]}},{"step":3,"key":"E02.S","state":"OBTAINED","value":6,"source":{"line":2148,"byte_range":[83494,83495],"five":[1,0,0,0,"e7f6c011776e"],"type":"int","value":6,"key":["arrow","E02","case_C11","output",1]}},{"step":4,"key":"sb.s_blocksize","state":"OBTAINED","value":512}]}
  "A.C11.E08": {"key":["cells","C11","E08","output"],"line":{"lines":[2262,2262],"byte_range":[185845,186678],"five":[833,1,0,0,"648670e2a345"]},"definition":{"lines":[2118,2118],"byte_range":[39739,40010],"five":[271,1,0,0,"7d774274d51b"]},"arrow":{"lines":[2118,2118],"byte_range":[39739,40010],"five":[271,1,0,0,"7d774274d51b"]},"payload":{"line":2262,"byte_range":[185854,186677],"five":[823,0,0,0,"cf9cfcc3befa"]},"payload_sha":"cf9cfcc3befa","output":{"line":2262,"byte_range":[186570,186574],"five":[4,0,0,0,"b5bea41b6c62"],"type":"bool","value":true},"type":["bool"],"units":["predicate"],"events":[{"kind":"RESULT","value":true,"type":"bool"}],"cause":null,"view":"V0","access":[{"step":1,"key":"E07.L","state":"OBTAINED","value":512,"source":{"line":2261,"byte_range":[185648,185651],"five":[3,0,0,0,"94f8607915df"],"type":"int","value":512,"key":["cells","C11","E07","output",0]}},{"step":2,"key":"E07.s_blocksize","state":"OBTAINED","value":512,"source":{"line":2261,"byte_range":[185654,185657],"five":[3,0,0,0,"94f8607915df"],"type":"int","value":512,"key":["cells","C11","E07","output",2]}}]}
  "B.C11.E08": {"key":["arrow","E08","case_C11","output"],"line":{"lines":[2274,2274],"byte_range":[216613,217614],"five":[1001,1,0,0,"7b091437cc7f"]},"definition":{"lines":[2263,2263],"byte_range":[205868,206193],"five":[325,1,0,0,"2744019e3a38"]},"arrow":{"lines":[2262,2263],"byte_range":[205833,206193],"five":[360,2,0,0,"78b040a61e6d"]},"payload":{"line":2274,"byte_range":[216626,217612],"five":[986,0,0,0,"4923cc8e423e"]},"payload_sha":"d629cc8277c4","output":{"line":2274,"byte_range":[217484,217488],"five":[4,0,0,0,"b5bea41b6c62"],"type":"bool","value":true},"type":["bool"],"units":["predicate"],"events":[{"kind":"RESULT","value":true,"type":"bool"}],"cause":null,"view":"V0","access":[{"step":1,"key":"E07.L","state":"OBTAINED","value":512,"source":{"line":2253,"byte_range":[195694,195697],"five":[3,0,0,0,"94f8607915df"],"type":"int","value":512,"key":["arrow","E07","case_C11","output",0]}},{"step":2,"key":"E07.s_blocksize","state":"OBTAINED","value":512,"source":{"line":2253,"byte_range":[195700,195703],"five":[3,0,0,0,"94f8607915df"],"type":"int","value":512,"key":["arrow","E07","case_C11","output",2]}}]}
  "A.C11.E09": {"key":["cells","C11","E09","output"],"line":{"lines":[2263,2263],"byte_range":[186678,187833],"five":[1155,1,0,0,"01913252644b"]},"definition":{"lines":[2119,2119],"byte_range":[40010,40497],"five":[487,1,0,0,"f5fb005ade78"]},"arrow":{"lines":[2119,2119],"byte_range":[40010,40497],"five":[487,1,0,0,"f5fb005ade78"]},"payload":{"line":2263,"byte_range":[186687,187832],"five":[1145,0,0,0,"96114116180d"]},"payload_sha":"96114116180d","output":{"line":2263,"byte_range":[187598,187613],"five":[15,0,0,0,"c9253d98f479"],"type":"list","value":[3072,11,10,10]},"type":["unsigned int","int","int","u16"],"units":["bytes per cluster","one-based bit position","zero-based bit index","zero-based bit index"],"events":[{"kind":"RESULT","value":[3072,11,10,10],"type":"list"}],"cause":null,"view":"V0","access":[{"step":1,"key":"E08","state":"OBTAINED","value":true,"source":{"line":2262,"byte_range":[186570,186574],"five":[4,0,0,0,"b5bea41b6c62"],"type":"bool","value":true,"key":["cells","C11","E08","output"]}},{"step":2,"key":"E07.s_blocksize","state":"OBTAINED","value":512,"source":{"line":2261,"byte_range":[185654,185657],"five":[3,0,0,0,"94f8607915df"],"type":"int","value":512,"key":["cells","C11","E07","output",2]}},{"step":3,"key":"E07.S","state":"OBTAINED","value":6,"source":{"line":2261,"byte_range":[185652,185653],"five":[1,0,0,0,"e7f6c011776e"],"type":"int","value":6,"key":["cells","C11","E07","output",1]}}]}
  "B.C11.E09": {"key":["arrow","E09","case_C11","output"],"line":{"lines":[2295,2295],"byte_range":[239191,240603],"five":[1412,1,0,0,"ebafefe30af1"]},"definition":{"lines":[2284,2284],"byte_range":[225126,225705],"five":[579,1,0,0,"c40dc9ebdabc"]},"arrow":{"lines":[2283,2284],"byte_range":[225090,225705],"five":[615,2,0,0,"e0133dfece16"]},"payload":{"line":2295,"byte_range":[239204,240601],"five":[1397,0,0,0,"d7a427caa494"]},"payload_sha":"1efdc39c1044","output":{"line":2295,"byte_range":[240334,240349],"five":[15,0,0,0,"c9253d98f479"],"type":"list","value":[3072,11,10,10]},"type":["unsigned int","int","int","u16"],"units":["bytes per cluster","one-based bit position","zero-based bit index","zero-based bit index"],"events":[{"kind":"RESULT","value":[3072,11,10,10],"type":"list"}],"cause":null,"view":"V0","access":[{"step":1,"key":"E08","state":"OBTAINED","value":true,"source":{"line":2274,"byte_range":[217484,217488],"five":[4,0,0,0,"b5bea41b6c62"],"type":"bool","value":true,"key":["arrow","E08","case_C11","output"]}},{"step":2,"key":"E07.s_blocksize","state":"OBTAINED","value":512,"source":{"line":2253,"byte_range":[195700,195703],"five":[3,0,0,0,"94f8607915df"],"type":"int","value":512,"key":["arrow","E07","case_C11","output",2]}},{"step":3,"key":"E07.S","state":"OBTAINED","value":6,"source":{"line":2253,"byte_range":[195698,195699],"five":[1,0,0,0,"e7f6c011776e"],"type":"int","value":6,"key":["arrow","E07","case_C11","output",1]}}]}
  "A.C11.E10": {"key":["cells","C11","E10","output"],"line":{"lines":[2264,2264],"byte_range":[187833,189052],"five":[1219,1,0,0,"2e1c09b5d8fa"]},"definition":{"lines":[2120,2120],"byte_range":[40497,40966],"five":[469,1,0,0,"da9022208400"]},"arrow":{"lines":[2120,2120],"byte_range":[40497,40966],"five":[469,1,0,0,"da9022208400"]},"payload":{"line":2264,"byte_range":[187842,189051],"five":[1209,0,0,0,"3436d9b91eb2"]},"payload_sha":"3436d9b91eb2","output":{"line":2264,"byte_range":[188837,188849],"five":[12,0,0,0,"27735d854bd0"],"type":"list","value":[2,0,32,0,0]},"type":["u8","u8","u16","unsigned long","unsigned long"],"units":["copies","bits","sectors","sectors per copy","cluster number"],"events":[{"kind":"RESULT","value":[2,0,32,0,0],"type":"list"}],"cause":null,"view":"V0","access":[{"step":1,"key":"E08","state":"OBTAINED","value":true,"source":{"line":2262,"byte_range":[186570,186574],"five":[4,0,0,0,"b5bea41b6c62"],"type":"bool","value":true,"key":["cells","C11","E08","output"]}},{"step":2,"key":"E02.F","state":"OBTAINED","value":2,"source":{"line":2256,"byte_range":[181229,181230],"five":[1,0,0,0,"d4735e3a265e"],"type":"int","value":2,"key":["cells","C11","E02","output",3]}},{"step":3,"key":"E02.R","state":"OBTAINED","value":32,"source":{"line":2256,"byte_range":[181226,181228],"five":[2,0,0,0,"e29c9c180c62"],"type":"int","value":32,"key":["cells","C11","E02","output",2]}},{"step":4,"key":"E02.X","state":"OBTAINED","value":0,"source":{"line":2256,"byte_range":[181231,181232],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0,"key":["cells","C11","E02","output",4]}}]}
  "B.C11.E10": {"key":["arrow","E10","case_C11","output"],"line":{"lines":[2316,2316],"byte_range":[265191,266664],"five":[1473,1,0,0,"d3b50df8cc82"]},"definition":{"lines":[2305,2305],"byte_range":[250172,250733],"five":[561,1,0,0,"daba4a48db6b"]},"arrow":{"lines":[2304,2305],"byte_range":[250139,250733],"five":[594,2,0,0,"43f2fc071fe5"]},"payload":{"line":2316,"byte_range":[265204,266662],"five":[1458,0,0,0,"c38c1e1a538b"]},"payload_sha":"df2a5be8b097","output":{"line":2316,"byte_range":[266411,266423],"five":[12,0,0,0,"27735d854bd0"],"type":"list","value":[2,0,32,0,0]},"type":["u8","u8","u16","unsigned long","unsigned long"],"units":["copies","bits","sectors","sectors per copy","cluster number"],"events":[{"kind":"RESULT","value":[2,0,32,0,0],"type":"list"}],"cause":null,"view":"V0","access":[{"step":1,"key":"E08","state":"OBTAINED","value":true,"source":{"line":2274,"byte_range":[217484,217488],"five":[4,0,0,0,"b5bea41b6c62"],"type":"bool","value":true,"key":["arrow","E08","case_C11","output"]}},{"step":2,"key":"E02.F","state":"OBTAINED","value":2,"source":{"line":2148,"byte_range":[83499,83500],"five":[1,0,0,0,"d4735e3a265e"],"type":"int","value":2,"key":["arrow","E02","case_C11","output",3]}},{"step":3,"key":"E02.R","state":"OBTAINED","value":32,"source":{"line":2148,"byte_range":[83496,83498],"five":[2,0,0,0,"e29c9c180c62"],"type":"int","value":32,"key":["arrow","E02","case_C11","output",2]}},{"step":4,"key":"E02.X","state":"OBTAINED","value":0,"source":{"line":2148,"byte_range":[83501,83502],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0,"key":["arrow","E02","case_C11","output",4]}}]}
  "A.C11.E11": {"key":["cells","C11","E11","output"],"line":{"lines":[2265,2265],"byte_range":[189052,190522],"five":[1470,1,0,0,"e3556706b62c"]},"definition":{"lines":[2121,2121],"byte_range":[40966,41451],"five":[485,1,0,0,"382c6da0627d"]},"arrow":{"lines":[2121,2121],"byte_range":[40966,41451],"five":[485,1,0,0,"382c6da0627d"]},"payload":{"line":2265,"byte_range":[189061,190521],"five":[1460,0,0,0,"253ea17b11aa"]},"payload_sha":"253ea17b11aa","output":{"line":2265,"byte_range":[190299,190315],"five":[16,0,0,0,"782a60d5b5a1"],"type":"list","value":[2,32,32,1024,5]},"type":["u8","u8","u16","unsigned long","unsigned long"],"units":["copies","bits","sectors","sectors per copy","cluster number"],"events":[{"kind":"RESULT","value":[2,32,32,1024,5],"type":"list"}],"cause":null,"view":"V0","access":[{"step":1,"key":"E10","state":"OBTAINED","value":[2,0,32,0,0],"source":{"line":2264,"byte_range":[188837,188849],"five":[12,0,0,0,"27735d854bd0"],"type":"list","value":[2,0,32,0,0],"key":["cells","C11","E10","output"]}},{"step":2,"key":"E10.fat_length","state":"OBTAINED","value":0,"source":{"line":2264,"byte_range":[188845,188846],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0,"key":["cells","C11","E10","output",3]}},{"step":3,"key":"E02.Y","state":"OBTAINED","value":1024,"source":{"line":2256,"byte_range":[181233,181237],"five":[4,0,0,0,"e39eef82f61b"],"type":"int","value":1024,"key":["cells","C11","E02","output",5]}},{"step":4,"key":"E02.Y","state":"OBTAINED","value":1024,"source":{"line":2256,"byte_range":[181233,181237],"five":[4,0,0,0,"e39eef82f61b"],"type":"int","value":1024,"key":["cells","C11","E02","output",5]}},{"step":5,"key":"E02.Z","state":"OBTAINED","value":5,"source":{"line":2256,"byte_range":[181238,181239],"five":[1,0,0,0,"ef2d127de37b"],"type":"int","value":5,"key":["cells","C11","E02","output",6]}}]}
  "B.C11.E11": {"key":["arrow","E11","case_C11","output"],"line":{"lines":[2337,2337],"byte_range":[294787,296552],"five":[1765,1,0,0,"9abf5fbf9033"]},"definition":{"lines":[2326,2326],"byte_range":[276932,277513],"five":[581,1,0,0,"a7ba8f14ff32"]},"arrow":{"lines":[2325,2326],"byte_range":[276895,277513],"five":[618,2,0,0,"d248ac23f0aa"]},"payload":{"line":2337,"byte_range":[294800,296550],"five":[1750,0,0,0,"6364824fb200"]},"payload_sha":"b16350f9669c","output":{"line":2337,"byte_range":[296291,296307],"five":[16,0,0,0,"782a60d5b5a1"],"type":"list","value":[2,32,32,1024,5]},"type":["u8","u8","u16","unsigned long","unsigned long"],"units":["copies","bits","sectors","sectors per copy","cluster number"],"events":[{"kind":"RESULT","value":[2,32,32,1024,5],"type":"list"}],"cause":null,"view":"V0","access":[{"step":1,"key":"E10","state":"OBTAINED","value":[2,0,32,0,0],"source":{"line":2316,"byte_range":[266411,266423],"five":[12,0,0,0,"27735d854bd0"],"type":"list","value":[2,0,32,0,0],"key":["arrow","E10","case_C11","output"]}},{"step":2,"key":"E10.fat_length","state":"OBTAINED","value":0,"source":{"line":2316,"byte_range":[266419,266420],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0,"key":["arrow","E10","case_C11","output",3]}},{"step":3,"key":"E02.Y","state":"OBTAINED","value":1024,"source":{"line":2148,"byte_range":[83503,83507],"five":[4,0,0,0,"e39eef82f61b"],"type":"int","value":1024,"key":["arrow","E02","case_C11","output",5]}},{"step":4,"key":"E02.Y","state":"OBTAINED","value":1024,"source":{"line":2148,"byte_range":[83503,83507],"five":[4,0,0,0,"e39eef82f61b"],"type":"int","value":1024,"key":["arrow","E02","case_C11","output",5]}},{"step":5,"key":"E02.Z","state":"OBTAINED","value":5,"source":{"line":2148,"byte_range":[83508,83509],"five":[1,0,0,0,"ef2d127de37b"],"type":"int","value":5,"key":["arrow","E02","case_C11","output",6]}}]}
  "A.C11.E12": {"key":["cells","C11","E12","output"],"line":{"lines":[2266,2266],"byte_range":[190522,192145],"five":[1623,1,0,0,"1f2a0a54d642"]},"definition":{"lines":[2122,2122],"byte_range":[41451,41810],"five":[359,1,0,0,"586cc5120b8e"]},"arrow":{"lines":[2122,2122],"byte_range":[41451,41810],"five":[359,1,0,0,"586cc5120b8e"]},"payload":{"line":2266,"byte_range":[190531,192144],"five":[1613,0,0,0,"5b6bd5291977"]},"payload_sha":"5b6bd5291977","output":{"line":2266,"byte_range":[191674,191724],"five":[50,0,0,0,"16af6ef43dfe"],"type":"list","value":["AT_BRANCH_END",512,512,6,3072,10,2,32,32,1024,5]},"type":["label","u16","unsigned long","u16","unsigned int","u16","u8","u8","u16","unsigned long","unsigned long"],"units":["checkpoint","bytes per logical sector","bytes per block","sectors per cluster","bytes per cluster","zero-based bit index","copies","bits","sectors","sectors per copy","cluster number"],"events":[{"kind":"RESULT","value":["AT_BRANCH_END",512,512,6,3072,10,2,32,32,1024,5],"type":"list"}],"cause":null,"view":"V0","access":[{"step":1,"key":"E06","state":"OBTAINED","value":0,"source":{"line":2260,"byte_range":[184615,184616],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0,"key":["cells","C11","E06","output"]}},{"step":2,"key":"E08","state":"OBTAINED","value":true,"source":{"line":2262,"byte_range":[186570,186574],"five":[4,0,0,0,"b5bea41b6c62"],"type":"bool","value":true,"key":["cells","C11","E08","output"]}},{"step":3,"key":"E07","state":"OBTAINED","value":[512,6,512],"source":{"line":2261,"byte_range":[185647,185658],"five":[11,0,0,0,"ee3e23c34bbf"],"type":"list","value":[512,6,512],"key":["cells","C11","E07","output"]}},{"step":4,"key":"E09","state":"OBTAINED","value":[3072,11,10,10],"source":{"line":2263,"byte_range":[187598,187613],"five":[15,0,0,0,"c9253d98f479"],"type":"list","value":[3072,11,10,10],"key":["cells","C11","E09","output"]}},{"step":5,"key":"E11","state":"OBTAINED","value":[2,32,32,1024,5],"source":{"line":2265,"byte_range":[190299,190315],"five":[16,0,0,0,"782a60d5b5a1"],"type":"list","value":[2,32,32,1024,5],"key":["cells","C11","E11","output"]}}]}
  "B.C11.E12": {"key":["arrow","E12","case_C11","output"],"line":{"lines":[2358,2358],"byte_range":[327792,329724],"five":[1932,1,0,0,"cdb9d40dda4d"]},"definition":{"lines":[2347,2347],"byte_range":[308746,309179],"five":[433,1,0,0,"7c9f1566fdfc"]},"arrow":{"lines":[2346,2347],"byte_range":[308707,309179],"five":[472,2,0,0,"83f0f8a527af"]},"payload":{"line":2358,"byte_range":[327805,329722],"five":[1917,0,0,0,"1092b02bef44"]},"payload_sha":"18b601756295","output":{"line":2358,"byte_range":[329187,329239],"five":[52,0,0,0,"8fc11a8158ff"],"type":"list","value":["AT_BRANCH_END",512,512,6,3072,10,2,32,32,1024,5]},"type":["label","u16","unsigned long","u16","unsigned int","u16","u8","u8","u16","unsigned long","unsigned long"],"units":["checkpoint","bytes per logical sector","bytes per block","sectors per cluster","bytes per cluster","zero-based bit index","copies","bits","sectors","sectors per copy","cluster number"],"events":[{"kind":"RESULT","value":["AT_BRANCH_END",512,512,6,3072,10,2,32,32,1024,5],"type":"list"}],"cause":null,"view":"V0","access":[{"step":1,"key":"E06","state":"OBTAINED","value":0,"source":{"line":2232,"byte_range":[172149,172150],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0,"key":["arrow","E06","case_C11","output"]}},{"step":2,"key":"E08","state":"OBTAINED","value":true,"source":{"line":2274,"byte_range":[217484,217488],"five":[4,0,0,0,"b5bea41b6c62"],"type":"bool","value":true,"key":["arrow","E08","case_C11","output"]}},{"step":3,"key":"E07","state":"OBTAINED","value":[512,6,512],"source":{"line":2253,"byte_range":[195693,195704],"five":[11,0,0,0,"ee3e23c34bbf"],"type":"list","value":[512,6,512],"key":["arrow","E07","case_C11","output"]}},{"step":4,"key":"E09","state":"OBTAINED","value":[3072,11,10,10],"source":{"line":2295,"byte_range":[240334,240349],"five":[15,0,0,0,"c9253d98f479"],"type":"list","value":[3072,11,10,10],"key":["arrow","E09","case_C11","output"]}},{"step":5,"key":"E11","state":"OBTAINED","value":[2,32,32,1024,5],"source":{"line":2337,"byte_range":[296291,296307],"five":[16,0,0,0,"782a60d5b5a1"],"type":"list","value":[2,32,32,1024,5],"key":["arrow","E11","case_C11","output"]}}]}
  "A.C18.E01": {"key":["cells","C18","E01","output"],"line":{"lines":[2346,2346],"byte_range":[274335,274798],"five":[463,1,0,0,"eca316c03500"]},"definition":{"lines":[2111,2111],"byte_range":[37569,37780],"five":[211,1,0,0,"1f19fb6395d6"]},"arrow":{"lines":[2111,2111],"byte_range":[37569,37780],"five":[211,1,0,0,"1f19fb6395d6"]},"payload":{"line":2346,"byte_range":[274344,274797],"five":[453,0,0,0,"0fe8e057580a"]},"payload_sha":"0fe8e057580a","output":{"line":2346,"byte_range":[274698,274702],"five":[4,0,0,0,"096337596d2a"],"type":"str","value":"V1"},"type":["view"],"units":["id"],"events":[{"kind":"RESULT","value":"V1","type":"str"}],"cause":null,"view":"V1","access":[{"step":1,"key":"scenario.selected","state":"OBTAINED","value":"V1"}]}
  "B.C18.E01": {"key":["arrow","E01","case_C18","output"],"line":{"lines":[2134,2134],"byte_range":[47702,48268],"five":[566,1,0,0,"17c40a5abacc"]},"definition":{"lines":[2116,2116],"byte_range":[37804,38063],"five":[259,1,0,0,"f758036ea976"]},"arrow":{"lines":[2115,2116],"byte_range":[37774,38063],"five":[289,2,0,0,"b80a39e3fec8"]},"payload":{"line":2134,"byte_range":[47715,48267],"five":[552,0,0,0,"ddbb87410728"]},"payload_sha":"191cd1ca0d27","output":{"line":2134,"byte_range":[48143,48149],"five":[6,0,0,0,"df55839965bd"],"type":"str","value":"V1"},"type":["view"],"units":["id"],"events":[{"kind":"RESULT","value":"V1","type":"str"}],"cause":null,"view":"V1","access":[{"step":1,"key":"scenario.selected","state":"OBTAINED","value":"V1"}]}
  "A.C18.E02": {"key":["cells","C18","E02","output"],"line":{"lines":[2347,2347],"byte_range":[274798,277371],"five":[2573,1,0,0,"3dc0f552a07b"]},"definition":{"lines":[2112,2112],"byte_range":[37780,38266],"five":[486,1,0,0,"470fd736b1f2"]},"arrow":{"lines":[2112,2112],"byte_range":[37780,38266],"five":[486,1,0,0,"470fd736b1f2"]},"payload":{"line":2347,"byte_range":[274807,277370],"five":[2563,0,0,0,"5a83adbcd74c"]},"payload_sha":"5a83adbcd74c","output":{"line":2347,"byte_range":[277163,277167],"five":[4,0,0,0,"74234e98afe7"],"type":"null","value":null},"type":["u16","u8","u16","u8","u16","u32","u32"],"units":["bytes per logical sector","sectors per cluster","sectors","copies","sectors per copy","sectors per copy","cluster number"],"events":[],"cause":{"edge":"E02","key":["V1","Z",47],"reason":"missing byte","step":17,"byte_step":16},"view":"V1","access":[{"step":1,"key":"E01","state":"OBTAINED","value":"V1","source":{"line":2346,"byte_range":[274698,274702],"five":[4,0,0,0,"096337596d2a"],"type":"str","value":"V1","key":["cells","C18","E01","output"]}},{"step":2,"key":["V1","L",11],"state":"OBTAINED","value":0,"input_key":["scenario_inputs","C18","physical_bytes","V1",0,1],"byte_offset":11,"input_span":{"line":2109,"byte_range":[37450,37451],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}},{"step":3,"key":["V1","L",12],"state":"OBTAINED","value":2,"input_key":["scenario_inputs","C18","physical_bytes","V1",1,1],"byte_offset":12,"input_span":{"line":2109,"byte_range":[37457,37458],"five":[1,0,0,0,"d4735e3a265e"],"type":"int","value":2}},{"step":4,"key":["V1","S",13],"state":"OBTAINED","value":4,"input_key":["scenario_inputs","C18","physical_bytes","V1",2,1],"byte_offset":13,"input_span":{"line":2109,"byte_range":[37464,37465],"five":[1,0,0,0,"4b227777d4dd"],"type":"int","value":4}},{"step":5,"key":["V1","R",14],"state":"OBTAINED","value":32,"input_key":["scenario_inputs","C18","physical_bytes","V1",3,1],"byte_offset":14,"input_span":{"line":2109,"byte_range":[37471,37473],"five":[2,0,0,0,"e29c9c180c62"],"type":"int","value":32}},{"step":6,"key":["V1","R",15],"state":"OBTAINED","value":0,"input_key":["scenario_inputs","C18","physical_bytes","V1",4,1],"byte_offset":15,"input_span":{"line":2109,"byte_range":[37479,37480],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}},{"step":7,"key":["V1","F",16],"state":"OBTAINED","value":2,"input_key":["scenario_inputs","C18","physical_bytes","V1",5,1],"byte_offset":16,"input_span":{"line":2109,"byte_range":[37486,37487],"five":[1,0,0,0,"d4735e3a265e"],"type":"int","value":2}},{"step":8,"key":["V1","X",22],"state":"OBTAINED","value":0,"input_key":["scenario_inputs","C18","physical_bytes","V1",6,1],"byte_offset":22,"input_span":{"line":2109,"byte_range":[37493,37494],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}},{"step":9,"key":["V1","X",23],"state":"OBTAINED","value":0,"input_key":["scenario_inputs","C18","physical_bytes","V1",7,1],"byte_offset":23,"input_span":{"line":2109,"byte_range":[37500,37501],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}},{"step":10,"key":["V1","Y",36],"state":"OBTAINED","value":0,"input_key":["scenario_inputs","C18","physical_bytes","V1",8,1],"byte_offset":36,"input_span":{"line":2109,"byte_range":[37507,37508],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}},{"step":11,"key":["V1","Y",37],"state":"OBTAINED","value":4,"input_key":["scenario_inputs","C18","physical_bytes","V1",9,1],"byte_offset":37,"input_span":{"line":2109,"byte_range":[37514,37515],"five":[1,0,0,0,"4b227777d4dd"],"type":"int","value":4}},{"step":12,"key":["V1","Y",38],"state":"OBTAINED","value":0,"input_key":["scenario_inputs","C18","physical_bytes","V1",10,1],"byte_offset":38,"input_span":{"line":2109,"byte_range":[37521,37522],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}},{"step":13,"key":["V1","Y",39],"state":"OBTAINED","value":0,"input_key":["scenario_inputs","C18","physical_bytes","V1",11,1],"byte_offset":39,"input_span":{"line":2109,"byte_range":[37528,37529],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}},{"step":14,"key":["V1","Z",44],"state":"OBTAINED","value":17,"input_key":["scenario_inputs","C18","physical_bytes","V1",12,1],"byte_offset":44,"input_span":{"line":2109,"byte_range":[37535,37537],"five":[2,0,0,0,"4523540f1504"],"type":"int","value":17}},{"step":15,"key":["V1","Z",45],"state":"OBTAINED","value":0,"input_key":["scenario_inputs","C18","physical_bytes","V1",13,1],"byte_offset":45,"input_span":{"line":2109,"byte_range":[37543,37544],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}},{"step":16,"key":["V1","Z",46],"state":"OBTAINED","value":0,"input_key":["scenario_inputs","C18","physical_bytes","V1",14,1],"byte_offset":46,"input_span":{"line":2109,"byte_range":[37550,37551],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}},{"step":17,"key":["V1","Z",47],"state":"VISITED_NULL","value":null,"input_key":["scenario_inputs","C18","physical_bytes","V1"],"byte_offset":47,"input_span":{"line":2109,"byte_range":[37445,37553],"five":[108,0,0,0,"96a18a79dff3"],"type":"list","value":[[11,0],[12,2],[13,4],[14,32],[15,0],[16,2],[22,0],[23,0],[36,0],[37,4],[38,0],[39,0],[44,17],[45,0],[46,0]]}}]}
  "B.C18.E02": {"key":["arrow","E02","case_C18","output"],"line":{"lines":[2155,2155],"byte_range":[102404,105537],"five":[3133,1,0,0,"2b5a3c37e08b"]},"definition":{"lines":[2137,2137],"byte_range":[48303,48901],"five":[598,1,0,0,"d3d2f6ee9ce7"]},"arrow":{"lines":[2136,2137],"byte_range":[48273,48901],"five":[628,2,0,0,"d20b72410c68"]},"payload":{"line":2155,"byte_range":[102417,105536],"five":[3119,0,0,0,"777439b61bc8"]},"payload_sha":"fbd436708e43","output":{"line":2155,"byte_range":[105294,105298],"five":[4,0,0,0,"74234e98afe7"],"type":"null","value":null},"type":["u16","u8","u16","u8","u16","u32","u32"],"units":["bytes per logical sector","sectors per cluster","sectors","copies","sectors per copy","sectors per copy","cluster number"],"events":[],"cause":{"edge":"E02","key":["V1","Z",47],"reason":"missing byte","step":17,"byte_step":16},"view":"V1","access":[{"step":1,"key":"E01","state":"OBTAINED","value":"V1","source":{"line":2134,"byte_range":[48143,48149],"five":[6,0,0,0,"df55839965bd"],"type":"str","value":"V1","key":["arrow","E01","case_C18","output"]}},{"step":2,"key":["V1","L",11],"state":"OBTAINED","value":0,"input_key":["input_comment","C18","physical_bytes","V1",0,1],"byte_offset":11,"input_span":{"line":2114,"byte_range":[37668,37669],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}},{"step":3,"key":["V1","L",12],"state":"OBTAINED","value":2,"input_key":["input_comment","C18","physical_bytes","V1",1,1],"byte_offset":12,"input_span":{"line":2114,"byte_range":[37675,37676],"five":[1,0,0,0,"d4735e3a265e"],"type":"int","value":2}},{"step":4,"key":["V1","S",13],"state":"OBTAINED","value":4,"input_key":["input_comment","C18","physical_bytes","V1",2,1],"byte_offset":13,"input_span":{"line":2114,"byte_range":[37682,37683],"five":[1,0,0,0,"4b227777d4dd"],"type":"int","value":4}},{"step":5,"key":["V1","R",14],"state":"OBTAINED","value":32,"input_key":["input_comment","C18","physical_bytes","V1",3,1],"byte_offset":14,"input_span":{"line":2114,"byte_range":[37689,37691],"five":[2,0,0,0,"e29c9c180c62"],"type":"int","value":32}},{"step":6,"key":["V1","R",15],"state":"OBTAINED","value":0,"input_key":["input_comment","C18","physical_bytes","V1",4,1],"byte_offset":15,"input_span":{"line":2114,"byte_range":[37697,37698],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}},{"step":7,"key":["V1","F",16],"state":"OBTAINED","value":2,"input_key":["input_comment","C18","physical_bytes","V1",5,1],"byte_offset":16,"input_span":{"line":2114,"byte_range":[37704,37705],"five":[1,0,0,0,"d4735e3a265e"],"type":"int","value":2}},{"step":8,"key":["V1","X",22],"state":"OBTAINED","value":0,"input_key":["input_comment","C18","physical_bytes","V1",6,1],"byte_offset":22,"input_span":{"line":2114,"byte_range":[37711,37712],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}},{"step":9,"key":["V1","X",23],"state":"OBTAINED","value":0,"input_key":["input_comment","C18","physical_bytes","V1",7,1],"byte_offset":23,"input_span":{"line":2114,"byte_range":[37718,37719],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}},{"step":10,"key":["V1","Y",36],"state":"OBTAINED","value":0,"input_key":["input_comment","C18","physical_bytes","V1",8,1],"byte_offset":36,"input_span":{"line":2114,"byte_range":[37725,37726],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}},{"step":11,"key":["V1","Y",37],"state":"OBTAINED","value":4,"input_key":["input_comment","C18","physical_bytes","V1",9,1],"byte_offset":37,"input_span":{"line":2114,"byte_range":[37732,37733],"five":[1,0,0,0,"4b227777d4dd"],"type":"int","value":4}},{"step":12,"key":["V1","Y",38],"state":"OBTAINED","value":0,"input_key":["input_comment","C18","physical_bytes","V1",10,1],"byte_offset":38,"input_span":{"line":2114,"byte_range":[37739,37740],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}},{"step":13,"key":["V1","Y",39],"state":"OBTAINED","value":0,"input_key":["input_comment","C18","physical_bytes","V1",11,1],"byte_offset":39,"input_span":{"line":2114,"byte_range":[37746,37747],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}},{"step":14,"key":["V1","Z",44],"state":"OBTAINED","value":17,"input_key":["input_comment","C18","physical_bytes","V1",12,1],"byte_offset":44,"input_span":{"line":2114,"byte_range":[37753,37755],"five":[2,0,0,0,"4523540f1504"],"type":"int","value":17}},{"step":15,"key":["V1","Z",45],"state":"OBTAINED","value":0,"input_key":["input_comment","C18","physical_bytes","V1",13,1],"byte_offset":45,"input_span":{"line":2114,"byte_range":[37761,37762],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}},{"step":16,"key":["V1","Z",46],"state":"OBTAINED","value":0,"input_key":["input_comment","C18","physical_bytes","V1",14,1],"byte_offset":46,"input_span":{"line":2114,"byte_range":[37768,37769],"five":[1,0,0,0,"5feceb66ffc8"],"type":"int","value":0}},{"step":17,"key":["V1","Z",47],"state":"VISITED_NULL","value":null,"input_key":["input_comment","C18","physical_bytes","V1"],"byte_offset":47,"input_span":{"line":2114,"byte_range":[37663,37771],"five":[108,0,0,0,"96a18a79dff3"],"type":"list","value":[[11,0],[12,2],[13,4],[14,32],[15,0],[16,2],[22,0],[23,0],[36,0],[37,4],[38,0],[39,0],[44,17],[45,0],[46,0]]}}]}
  "A.C18.E03": {"key":["cells","C18","E03","output"],"line":{"lines":[2348,2348],"byte_range":[277371,278114],"five":[743,1,0,0,"2812123a9a82"]},"definition":{"lines":[2113,2113],"byte_range":[38266,38497],"five":[231,1,0,0,"375fb25f6020"]},"arrow":{"lines":[2113,2113],"byte_range":[38266,38497],"five":[231,1,0,0,"375fb25f6020"]},"payload":{"line":2348,"byte_range":[277380,278113],"five":[733,0,0,0,"f08d2ae7bd9c"]},"payload_sha":"f08d2ae7bd9c","output":{"line":2348,"byte_range":[278050,278054],"five":[4,0,0,0,"74234e98afe7"],"type":"null","value":null},"type":["bool"],"units":["predicate"],"events":[],"cause":{"edge":"E02","key":["V1","Z",47],"reason":"missing byte","step":17,"byte_step":16},"view":"V1","access":[{"step":1,"key":"E02.R","state":"VISITED_NULL","value":null,"source":{"line":2347,"byte_range":[277163,277167],"five":[4,0,0,0,"74234e98afe7"],"type":"null","value":null,"key":["cells","C18","E02","output"]}}]}
  "B.C18.E03": {"key":["arrow","E03","case_C18","output"],"line":{"lines":[2176,2176],"byte_range":[118940,119845],"five":[905,1,0,0,"8cdaf3155433"]},"definition":{"lines":[2158,2158],"byte_range":[105573,105856],"five":[283,1,0,0,"5234299945bf"]},"arrow":{"lines":[2157,2158],"byte_range":[105542,105856],"five":[314,2,0,0,"8c2d1a4afb97"]},"payload":{"line":2176,"byte_range":[118953,119844],"five":[891,0,0,0,"73104352e7f4"]},"payload_sha":"c4337a436aa0","output":{"line":2176,"byte_range":[119770,119774],"five":[4,0,0,0,"74234e98afe7"],"type":"null","value":null},"type":["bool"],"units":["predicate"],"events":[],"cause":{"edge":"E02","key":["V1","Z",47],"reason":"missing byte","step":17,"byte_step":16},"view":"V1","access":[{"step":1,"key":"E02.R","state":"VISITED_NULL","value":null,"source":{"line":2155,"byte_range":[105294,105298],"five":[4,0,0,0,"74234e98afe7"],"type":"null","value":null,"key":["arrow","E02","case_C18","output"]}}]}
  "A.C18.E04": {"key":["cells","C18","E04","output"],"line":{"lines":[2349,2349],"byte_range":[278114,278999],"five":[885,1,0,0,"fd982a07bb65"]},"definition":{"lines":[2114,2114],"byte_range":[38497,38756],"five":[259,1,0,0,"da1783ba427b"]},"arrow":{"lines":[2114,2114],"byte_range":[38497,38756],"five":[259,1,0,0,"da1783ba427b"]},"payload":{"line":2349,"byte_range":[278123,278998],"five":[875,0,0,0,"ec8dd31da81b"]},"payload_sha":"ec8dd31da81b","output":{"line":2349,"byte_range":[278935,278939],"five":[4,0,0,0,"74234e98afe7"],"type":"null","value":null},"type":["bool"],"units":["predicate"],"events":[],"cause":{"edge":"E02","key":["V1","Z",47],"reason":"missing byte","step":17,"byte_step":16},"view":"V1","access":[{"step":1,"key":"E03","state":"VISITED_NULL","value":null,"source":{"line":2348,"byte_range":[278050,278054],"five":[4,0,0,0,"74234e98afe7"],"type":"null","value":null,"key":["cells","C18","E03","output"]}},{"step":2,"key":"E02.F","state":"SKIPPED","value":null,"source":null}]}
  "B.C18.E04": {"key":["arrow","E04","case_C18","output"],"line":{"lines":[2197,2197],"byte_range":[136397,137477],"five":[1080,1,0,0,"338c5ea1208a"]},"definition":{"lines":[2179,2179],"byte_range":[119888,120201],"five":[313,1,0,0,"46e850661941"]},"arrow":{"lines":[2178,2179],"byte_range":[119850,120201],"five":[351,2,0,0,"f17d40e6613b"]},"payload":{"line":2197,"byte_range":[136410,137476],"five":[1066,0,0,0,"b4419dbed6e6"]},"payload_sha":"05484b18b032","output":{"line":2197,"byte_range":[137402,137406],"five":[4,0,0,0,"74234e98afe7"],"type":"null","value":null},"type":["bool"],"units":["predicate"],"events":[],"cause":{"edge":"E02","key":["V1","Z",47],"reason":"missing byte","step":17,"byte_step":16},"view":"V1","access":[{"step":1,"key":"E03","state":"VISITED_NULL","value":null,"source":{"line":2176,"byte_range":[119770,119774],"five":[4,0,0,0,"74234e98afe7"],"type":"null","value":null,"key":["arrow","E03","case_C18","output"]}},{"step":2,"key":"E02.F","state":"SKIPPED","value":null,"source":null}]}
  "A.C18.E05": {"key":["cells","C18","E05","output"],"line":{"lines":[2350,2350],"byte_range":[278999,280088],"five":[1089,1,0,0,"345596124936"]},"definition":{"lines":[2115,2115],"byte_range":[38756,39021],"five":[265,1,0,0,"0e314e1fe2af"]},"arrow":{"lines":[2115,2115],"byte_range":[38756,39021],"five":[265,1,0,0,"0e314e1fe2af"]},"payload":{"line":2350,"byte_range":[279008,280087],"five":[1079,0,0,0,"d7860795af60"]},"payload_sha":"d7860795af60","output":{"line":2350,"byte_range":[280024,280028],"five":[4,0,0,0,"74234e98afe7"],"type":"null","value":null},"type":["bool"],"units":["predicate"],"events":[],"cause":{"edge":"E02","key":["V1","Z",47],"reason":"missing byte","step":17,"byte_step":16},"view":"V1","access":[{"step":1,"key":"E04","state":"VISITED_NULL","value":null,"source":{"line":2349,"byte_range":[278935,278939],"five":[4,0,0,0,"74234e98afe7"],"type":"null","value":null,"key":["cells","C18","E04","output"]}},{"step":2,"key":"E02.X","state":"SKIPPED","value":null,"source":null},{"step":3,"key":"E02.Y","state":"SKIPPED","value":null,"source":null}]}
  "B.C18.E05": {"key":["arrow","E05","case_C18","output"],"line":{"lines":[2218,2218],"byte_range":[158250,159575],"five":[1325,1,0,0,"2089c60ea937"]},"definition":{"lines":[2200,2200],"byte_range":[137518,137839],"five":[321,1,0,0,"1045570f0ec9"]},"arrow":{"lines":[2199,2200],"byte_range":[137482,137839],"five":[357,2,0,0,"5c65eab6a9c6"]},"payload":{"line":2218,"byte_range":[158263,159574],"five":[1311,0,0,0,"4372ba7f26d3"]},"payload_sha":"d4dff09b3c0b","output":{"line":2218,"byte_range":[159500,159504],"five":[4,0,0,0,"74234e98afe7"],"type":"null","value":null},"type":["bool"],"units":["predicate"],"events":[],"cause":{"edge":"E02","key":["V1","Z",47],"reason":"missing byte","step":17,"byte_step":16},"view":"V1","access":[{"step":1,"key":"E04","state":"VISITED_NULL","value":null,"source":{"line":2197,"byte_range":[137402,137406],"five":[4,0,0,0,"74234e98afe7"],"type":"null","value":null,"key":["arrow","E04","case_C18","output"]}},{"step":2,"key":"E02.X","state":"SKIPPED","value":null,"source":null},{"step":3,"key":"E02.Y","state":"SKIPPED","value":null,"source":null}]}
  "A.C18.E06": {"key":["cells","C18","E06","output"],"line":{"lines":[2351,2351],"byte_range":[280088,281094],"five":[1006,1,0,0,"756823b5ba68"]},"definition":{"lines":[2116,2116],"byte_range":[39021,39322],"five":[301,1,0,0,"0608e171e5aa"]},"arrow":{"lines":[2116,2116],"byte_range":[39021,39322],"five":[301,1,0,0,"0608e171e5aa"]},"payload":{"line":2351,"byte_range":[280097,281093],"five":[996,0,0,0,"cb3a77133661"]},"payload_sha":"cb3a77133661","output":{"line":2351,"byte_range":[281029,281033],"five":[4,0,0,0,"74234e98afe7"],"type":"null","value":null},"type":["int"],"units":["return code"],"events":[],"cause":{"edge":"E02","key":["V1","Z",47],"reason":"missing byte","step":17,"byte_step":16},"view":"V1","access":[{"step":1,"key":"E03","state":"VISITED_NULL","value":null,"source":{"line":2348,"byte_range":[278050,278054],"five":[4,0,0,0,"74234e98afe7"],"type":"null","value":null,"key":["cells","C18","E03","output"]}},{"step":2,"key":"E04","state":"SKIPPED","value":null,"source":null},{"step":3,"key":"E05","state":"SKIPPED","value":null,"source":null}]}
  "B.C18.E06": {"key":["arrow","E06","case_C18","output"],"line":{"lines":[2239,2239],"byte_range":[179035,180259],"five":[1224,1,0,0,"c53c91365177"]},"definition":{"lines":[2221,2221],"byte_range":[159614,159981],"five":[367,1,0,0,"05e8bb69cef5"]},"arrow":{"lines":[2220,2221],"byte_range":[159580,159981],"five":[401,2,0,0,"b3033c32a0c6"]},"payload":{"line":2239,"byte_range":[179048,180258],"five":[1210,0,0,0,"5e3cabbb4b86"]},"payload_sha":"76583197203a","output":{"line":2239,"byte_range":[180183,180187],"five":[4,0,0,0,"74234e98afe7"],"type":"null","value":null},"type":["int"],"units":["return code"],"events":[],"cause":{"edge":"E02","key":["V1","Z",47],"reason":"missing byte","step":17,"byte_step":16},"view":"V1","access":[{"step":1,"key":"E03","state":"VISITED_NULL","value":null,"source":{"line":2176,"byte_range":[119770,119774],"five":[4,0,0,0,"74234e98afe7"],"type":"null","value":null,"key":["arrow","E03","case_C18","output"]}},{"step":2,"key":"E04","state":"SKIPPED","value":null,"source":null},{"step":3,"key":"E05","state":"SKIPPED","value":null,"source":null}]}
  "A.C18.E07": {"key":["cells","C18","E07","output"],"line":{"lines":[2352,2352],"byte_range":[281094,282341],"five":[1247,1,0,0,"fbf3568d4429"]},"definition":{"lines":[2117,2117],"byte_range":[39322,39739],"five":[417,1,0,0,"64e119a035c4"]},"arrow":{"lines":[2117,2117],"byte_range":[39322,39739],"five":[417,1,0,0,"64e119a035c4"]},"payload":{"line":2352,"byte_range":[281103,282340],"five":[1237,0,0,0,"be9012148e80"]},"payload_sha":"be9012148e80","output":{"line":2352,"byte_range":[282201,282205],"five":[4,0,0,0,"74234e98afe7"],"type":"null","value":null},"type":["u16","u16","unsigned long"],"units":["bytes per logical sector","sectors per cluster","bytes per block"],"events":[],"cause":{"edge":"E02","key":["V1","Z",47],"reason":"missing byte","step":17,"byte_step":16},"view":"V1","access":[{"step":1,"key":"E06","state":"VISITED_NULL","value":null,"source":{"line":2351,"byte_range":[281029,281033],"five":[4,0,0,0,"74234e98afe7"],"type":"null","value":null,"key":["cells","C18","E06","output"]}},{"step":2,"key":"E02.L","state":"SKIPPED","value":null,"source":null},{"step":3,"key":"E02.S","state":"SKIPPED","value":null,"source":null},{"step":4,"key":"sb.s_blocksize","state":"SKIPPED","value":null}]}
  "B.C18.E07": {"key":["arrow","E07","case_C18","output"],"line":{"lines":[2260,2260],"byte_range":[204331,205828],"five":[1497,1,0,0,"550154454ad7"]},"definition":{"lines":[2242,2242],"byte_range":[180301,180798],"five":[497,1,0,0,"c5bfe868f2c1"]},"arrow":{"lines":[2241,2242],"byte_range":[180264,180798],"five":[534,2,0,0,"3bec17399865"]},"payload":{"line":2260,"byte_range":[204344,205827],"five":[1483,0,0,0,"6314e4ad4641"]},"payload_sha":"5c4205b1f105","output":{"line":2260,"byte_range":[205669,205673],"five":[4,0,0,0,"74234e98afe7"],"type":"null","value":null},"type":["u16","u16","unsigned long"],"units":["bytes per logical sector","sectors per cluster","bytes per block"],"events":[],"cause":{"edge":"E02","key":["V1","Z",47],"reason":"missing byte","step":17,"byte_step":16},"view":"V1","access":[{"step":1,"key":"E06","state":"VISITED_NULL","value":null,"source":{"line":2239,"byte_range":[180183,180187],"five":[4,0,0,0,"74234e98afe7"],"type":"null","value":null,"key":["arrow","E06","case_C18","output"]}},{"step":2,"key":"E02.L","state":"SKIPPED","value":null,"source":null},{"step":3,"key":"E02.S","state":"SKIPPED","value":null,"source":null},{"step":4,"key":"sb.s_blocksize","state":"SKIPPED","value":null}]}
  "A.C18.E08": {"key":["cells","C18","E08","output"],"line":{"lines":[2353,2353],"byte_range":[282341,283302],"five":[961,1,0,0,"205a26bf5a08"]},"definition":{"lines":[2118,2118],"byte_range":[39739,40010],"five":[271,1,0,0,"7d774274d51b"]},"arrow":{"lines":[2118,2118],"byte_range":[39739,40010],"five":[271,1,0,0,"7d774274d51b"]},"payload":{"line":2353,"byte_range":[282350,283301],"five":[951,0,0,0,"4cfd2008d8a2"]},"payload_sha":"4cfd2008d8a2","output":{"line":2353,"byte_range":[283238,283242],"five":[4,0,0,0,"74234e98afe7"],"type":"null","value":null},"type":["bool"],"units":["predicate"],"events":[],"cause":{"edge":"E02","key":["V1","Z",47],"reason":"missing byte","step":17,"byte_step":16},"view":"V1","access":[{"step":1,"key":"E07.L","state":"VISITED_NULL","value":null,"source":{"line":2352,"byte_range":[282201,282205],"five":[4,0,0,0,"74234e98afe7"],"type":"null","value":null,"key":["cells","C18","E07","output"]}},{"step":2,"key":"E07.s_blocksize","state":"SKIPPED","value":null,"source":null}]}
  "B.C18.E08": {"key":["arrow","E08","case_C18","output"],"line":{"lines":[2281,2281],"byte_range":[223929,225085],"five":[1156,1,0,0,"0a90f129ecb6"]},"definition":{"lines":[2263,2263],"byte_range":[205868,206193],"five":[325,1,0,0,"2744019e3a38"]},"arrow":{"lines":[2262,2263],"byte_range":[205833,206193],"five":[360,2,0,0,"78b040a61e6d"]},"payload":{"line":2281,"byte_range":[223942,225084],"five":[1142,0,0,0,"68e9b452d572"]},"payload_sha":"076d3f57ef56","output":{"line":2281,"byte_range":[225010,225014],"five":[4,0,0,0,"74234e98afe7"],"type":"null","value":null},"type":["bool"],"units":["predicate"],"events":[],"cause":{"edge":"E02","key":["V1","Z",47],"reason":"missing byte","step":17,"byte_step":16},"view":"V1","access":[{"step":1,"key":"E07.L","state":"VISITED_NULL","value":null,"source":{"line":2260,"byte_range":[205669,205673],"five":[4,0,0,0,"74234e98afe7"],"type":"null","value":null,"key":["arrow","E07","case_C18","output"]}},{"step":2,"key":"E07.s_blocksize","state":"SKIPPED","value":null,"source":null}]}
  "A.C18.E09": {"key":["cells","C18","E09","output"],"line":{"lines":[2354,2354],"byte_range":[283302,284369],"five":[1067,1,0,0,"881c4556c56a"]},"definition":{"lines":[2119,2119],"byte_range":[40010,40497],"five":[487,1,0,0,"f5fb005ade78"]},"arrow":{"lines":[2119,2119],"byte_range":[40010,40497],"five":[487,1,0,0,"f5fb005ade78"]},"payload":{"line":2354,"byte_range":[283311,284368],"five":[1057,0,0,0,"e0a27014b661"]},"payload_sha":"e0a27014b661","output":{"line":2354,"byte_range":[284200,284204],"five":[4,0,0,0,"74234e98afe7"],"type":"null","value":null},"type":["unsigned int","int","int","u16"],"units":["bytes per cluster","one-based bit position","zero-based bit index","zero-based bit index"],"events":[],"cause":{"edge":"E02","key":["V1","Z",47],"reason":"missing byte","step":17,"byte_step":16},"view":"V1","access":[{"step":1,"key":"E08","state":"VISITED_NULL","value":null,"source":{"line":2353,"byte_range":[283238,283242],"five":[4,0,0,0,"74234e98afe7"],"type":"null","value":null,"key":["cells","C18","E08","output"]}},{"step":2,"key":"E07.s_blocksize","state":"SKIPPED","value":null,"source":null},{"step":3,"key":"E07.S","state":"SKIPPED","value":null,"source":null}]}
  "B.C18.E09": {"key":["arrow","E09","case_C18","output"],"line":{"lines":[2302,2302],"byte_range":[248845,250134],"five":[1289,1,0,0,"a5ab591be603"]},"definition":{"lines":[2284,2284],"byte_range":[225126,225705],"five":[579,1,0,0,"c40dc9ebdabc"]},"arrow":{"lines":[2283,2284],"byte_range":[225090,225705],"five":[615,2,0,0,"e0133dfece16"]},"payload":{"line":2302,"byte_range":[248858,250133],"five":[1275,0,0,0,"31ef002fc1d2"]},"payload_sha":"2fe5fece7280","output":{"line":2302,"byte_range":[249942,249946],"five":[4,0,0,0,"74234e98afe7"],"type":"null","value":null},"type":["unsigned int","int","int","u16"],"units":["bytes per cluster","one-based bit position","zero-based bit index","zero-based bit index"],"events":[],"cause":{"edge":"E02","key":["V1","Z",47],"reason":"missing byte","step":17,"byte_step":16},"view":"V1","access":[{"step":1,"key":"E08","state":"VISITED_NULL","value":null,"source":{"line":2281,"byte_range":[225010,225014],"five":[4,0,0,0,"74234e98afe7"],"type":"null","value":null,"key":["arrow","E08","case_C18","output"]}},{"step":2,"key":"E07.s_blocksize","state":"SKIPPED","value":null,"source":null},{"step":3,"key":"E07.S","state":"SKIPPED","value":null,"source":null}]}
  "A.C18.E10": {"key":["cells","C18","E10","output"],"line":{"lines":[2355,2355],"byte_range":[284369,285552],"five":[1183,1,0,0,"5dcb5b0c4d65"]},"definition":{"lines":[2120,2120],"byte_range":[40497,40966],"five":[469,1,0,0,"da9022208400"]},"arrow":{"lines":[2120,2120],"byte_range":[40497,40966],"five":[469,1,0,0,"da9022208400"]},"payload":{"line":2355,"byte_range":[284378,285551],"five":[1173,0,0,0,"fd8341a72b8d"]},"payload_sha":"fd8341a72b8d","output":{"line":2355,"byte_range":[285397,285401],"five":[4,0,0,0,"74234e98afe7"],"type":"null","value":null},"type":["u8","u8","u16","unsigned long","unsigned long"],"units":["copies","bits","sectors","sectors per copy","cluster number"],"events":[],"cause":{"edge":"E02","key":["V1","Z",47],"reason":"missing byte","step":17,"byte_step":16},"view":"V1","access":[{"step":1,"key":"E08","state":"VISITED_NULL","value":null,"source":{"line":2353,"byte_range":[283238,283242],"five":[4,0,0,0,"74234e98afe7"],"type":"null","value":null,"key":["cells","C18","E08","output"]}},{"step":2,"key":"E02.F","state":"SKIPPED","value":null,"source":null},{"step":3,"key":"E02.R","state":"SKIPPED","value":null,"source":null},{"step":4,"key":"E02.X","state":"SKIPPED","value":null,"source":null}]}
  "B.C18.E10": {"key":["arrow","E10","case_C18","output"],"line":{"lines":[2323,2323],"byte_range":[275446,276890],"five":[1444,1,0,0,"95b96ec94294"]},"definition":{"lines":[2305,2305],"byte_range":[250172,250733],"five":[561,1,0,0,"daba4a48db6b"]},"arrow":{"lines":[2304,2305],"byte_range":[250139,250733],"five":[594,2,0,0,"43f2fc071fe5"]},"payload":{"line":2323,"byte_range":[275459,276889],"five":[1430,0,0,0,"a6ba78ec6aa8"]},"payload_sha":"3008083045b8","output":{"line":2323,"byte_range":[276708,276712],"five":[4,0,0,0,"74234e98afe7"],"type":"null","value":null},"type":["u8","u8","u16","unsigned long","unsigned long"],"units":["copies","bits","sectors","sectors per copy","cluster number"],"events":[],"cause":{"edge":"E02","key":["V1","Z",47],"reason":"missing byte","step":17,"byte_step":16},"view":"V1","access":[{"step":1,"key":"E08","state":"VISITED_NULL","value":null,"source":{"line":2281,"byte_range":[225010,225014],"five":[4,0,0,0,"74234e98afe7"],"type":"null","value":null,"key":["arrow","E08","case_C18","output"]}},{"step":2,"key":"E02.F","state":"SKIPPED","value":null,"source":null},{"step":3,"key":"E02.R","state":"SKIPPED","value":null,"source":null},{"step":4,"key":"E02.X","state":"SKIPPED","value":null,"source":null}]}
  "A.C18.E11": {"key":["cells","C18","E11","output"],"line":{"lines":[2356,2356],"byte_range":[285552,287015],"five":[1463,1,0,0,"69f624bd619a"]},"definition":{"lines":[2121,2121],"byte_range":[40966,41451],"five":[485,1,0,0,"382c6da0627d"]},"arrow":{"lines":[2121,2121],"byte_range":[40966,41451],"five":[485,1,0,0,"382c6da0627d"]},"payload":{"line":2356,"byte_range":[285561,287014],"five":[1453,0,0,0,"256d048817f2"]},"payload_sha":"256d048817f2","output":{"line":2356,"byte_range":[286860,286864],"five":[4,0,0,0,"74234e98afe7"],"type":"null","value":null},"type":["u8","u8","u16","unsigned long","unsigned long"],"units":["copies","bits","sectors","sectors per copy","cluster number"],"events":[],"cause":{"edge":"E02","key":["V1","Z",47],"reason":"missing byte","step":17,"byte_step":16},"view":"V1","access":[{"step":1,"key":"E10","state":"VISITED_NULL","value":null,"source":{"line":2355,"byte_range":[285397,285401],"five":[4,0,0,0,"74234e98afe7"],"type":"null","value":null,"key":["cells","C18","E10","output"]}},{"step":2,"key":"E10.fat_length","state":"SKIPPED","value":null,"source":null},{"step":3,"key":"E02.Y","state":"SKIPPED","value":null,"source":null},{"step":4,"key":"E02.Y","state":"SKIPPED","value":null,"source":null},{"step":5,"key":"E02.Z","state":"SKIPPED","value":null,"source":null}]}
  "B.C18.E11": {"key":["arrow","E11","case_C18","output"],"line":{"lines":[2344,2344],"byte_range":[306929,308702],"five":[1773,1,0,0,"07014fab247f"]},"definition":{"lines":[2326,2326],"byte_range":[276932,277513],"five":[581,1,0,0,"a7ba8f14ff32"]},"arrow":{"lines":[2325,2326],"byte_range":[276895,277513],"five":[618,2,0,0,"d248ac23f0aa"]},"payload":{"line":2344,"byte_range":[306942,308701],"five":[1759,0,0,0,"84934580bb95"]},"payload_sha":"5c1f1b9c8fdc","output":{"line":2344,"byte_range":[308520,308524],"five":[4,0,0,0,"74234e98afe7"],"type":"null","value":null},"type":["u8","u8","u16","unsigned long","unsigned long"],"units":["copies","bits","sectors","sectors per copy","cluster number"],"events":[],"cause":{"edge":"E02","key":["V1","Z",47],"reason":"missing byte","step":17,"byte_step":16},"view":"V1","access":[{"step":1,"key":"E10","state":"VISITED_NULL","value":null,"source":{"line":2323,"byte_range":[276708,276712],"five":[4,0,0,0,"74234e98afe7"],"type":"null","value":null,"key":["arrow","E10","case_C18","output"]}},{"step":2,"key":"E10.fat_length","state":"SKIPPED","value":null,"source":null},{"step":3,"key":"E02.Y","state":"SKIPPED","value":null,"source":null},{"step":4,"key":"E02.Y","state":"SKIPPED","value":null,"source":null},{"step":5,"key":"E02.Z","state":"SKIPPED","value":null,"source":null}]}
  "A.C18.E12": {"key":["cells","C18","E12","output"],"line":{"lines":[2357,2357],"byte_range":[287015,288249],"five":[1234,1,0,0,"31535171d1d7"]},"definition":{"lines":[2122,2122],"byte_range":[41451,41810],"five":[359,1,0,0,"586cc5120b8e"]},"arrow":{"lines":[2122,2122],"byte_range":[41451,41810],"five":[359,1,0,0,"586cc5120b8e"]},"payload":{"line":2357,"byte_range":[287024,288248],"five":[1224,0,0,0,"26960adbe289"]},"payload_sha":"26960adbe289","output":{"line":2357,"byte_range":[288156,288160],"five":[4,0,0,0,"74234e98afe7"],"type":"null","value":null},"type":["variant"],"units":["out_invalid / out_fail / branch end"],"events":[],"cause":{"edge":"E02","key":["V1","Z",47],"reason":"missing byte","step":17,"byte_step":16},"view":"V1","access":[{"step":1,"key":"E06","state":"VISITED_NULL","value":null,"source":{"line":2351,"byte_range":[281029,281033],"five":[4,0,0,0,"74234e98afe7"],"type":"null","value":null,"key":["cells","C18","E06","output"]}},{"step":2,"key":"E08","state":"SKIPPED","value":null,"source":null},{"step":3,"key":"E07","state":"SKIPPED","value":null,"source":null},{"step":4,"key":"E09","state":"SKIPPED","value":null,"source":null},{"step":5,"key":"E11","state":"SKIPPED","value":null,"source":null}]}
  "B.C18.E12": {"key":["arrow","E12","case_C18","output"],"line":{"lines":[2365,2365],"byte_range":[340469,341979],"five":[1510,1,0,0,"ef8d8a19f150"]},"definition":{"lines":[2347,2347],"byte_range":[308746,309179],"five":[433,1,0,0,"7c9f1566fdfc"]},"arrow":{"lines":[2346,2347],"byte_range":[308707,309179],"five":[472,2,0,0,"83f0f8a527af"]},"payload":{"line":2365,"byte_range":[340482,341978],"five":[1496,0,0,0,"89b8ffd7f097"]},"payload_sha":"0328491ddcb8","output":{"line":2365,"byte_range":[341875,341879],"five":[4,0,0,0,"74234e98afe7"],"type":"null","value":null},"type":["variant"],"units":["out_invalid / out_fail / branch end"],"events":[],"cause":{"edge":"E02","key":["V1","Z",47],"reason":"missing byte","step":17,"byte_step":16},"view":"V1","access":[{"step":1,"key":"E06","state":"VISITED_NULL","value":null,"source":{"line":2239,"byte_range":[180183,180187],"five":[4,0,0,0,"74234e98afe7"],"type":"null","value":null,"key":["arrow","E06","case_C18","output"]}},{"step":2,"key":"E08","state":"SKIPPED","value":null,"source":null},{"step":3,"key":"E07","state":"SKIPPED","value":null,"source":null},{"step":4,"key":"E09","state":"SKIPPED","value":null,"source":null},{"step":5,"key":"E11","state":"SKIPPED","value":null,"source":null}]}
~~~

具名作者 MYOS2-LEAD-002-CODEX-EXEC-112 01a2bf6d-2caf-76e0-b8ed-8b9642bce006 2026-12-29T09:47:20.601568+08:00。
