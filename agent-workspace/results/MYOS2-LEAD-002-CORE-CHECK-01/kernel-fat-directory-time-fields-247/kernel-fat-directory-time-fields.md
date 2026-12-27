---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-FAT-DIRECTORY-TIME-FIELDS-247
batch: 247
record_type: fat_directory_time_fields_analysis
produced_by: gpt-6.2-sol
model_per_owner: gpt-6.2-sol / max
evidence_class: 固定源码、普通值和具名原件
date: '2026-12-27'
date_timezone: Asia/Shanghai
base_snapshot: time @ a039d9803ade（短12）
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/317-kernel-fat-directory-time-fields-contract.md
- facts-and-boundaries.yaml
- kernel-fat-directory-time-fields-paths.dot
- deferred-findings.yaml
- mykernel/include/uapi/linux/msdos_fs.h
- mykernel/include/linux/fs/fat32.h
- mykernel/fs/fat/myos_fat32_namei.c
- mykernel/fs/fat/namei_vfat.c
- mykernel/fs/fat/myos_fat32.c
- mykernel/fs/fat/inode.c
- mykernel/include/uapi/linux/types.h
- mykernel/include/uapi/asm-generic/int-ll64.h
- mykernel/include/linux/kernel/asm-generic/int-ll64.h
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DEVICE-NUMBER-FIELDS-181-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-COUNT-PAGE-ORDERS-201-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-POWER-BUDGET-RECORDS-241-review.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-power-fields-245/MANIFEST.md
status: final
open_questions:
- R245-01、R245-03、R246-01 及两个历史 D00 待具名独审。
- 真实输入与父目录对象关系、缓冲区采用和盘面持久性待另行授权取原证。
phase: 2
signed_by: MYOS2-LEAD-002-CODEX-EXEC-107
author_task_id: 01a2b7af-860a-73c1-9329-14e0f02293ca
turn_id: 01a2b7af-959c-7213-9462-6988be66937b
client_model: gpt-6.2-sol
client_reasoning_effort: max
backend_attestation: UNATTESTED
subscription: existing_only
signed_at: '2026-12-27T21:56:10.067891+08:00'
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
P13:
  native: &id001
    ordinal: 628
    physical: 629
    utc: '2026-12-27T13:56:08.385Z'
    sha256_short12: 5792e95a3a0d
  last:
  - 430156
  - 426994
  - 0
  - 102
  - 0
  - 430258
  total:
  - 26190477
  - 25758861
  - 0
  - 69008
  - 7911
  - 26259485
  order:
  - input_tokens
  - cached_input_tokens
  - cache_write_input_tokens
  - output_tokens
  - reasoning_output_tokens
  - total_tokens
  context_window: 475000
  peak_input: 430156
  peak_native: *id001
  earliest_observed:
    ordinal: 23
    physical: 24
    utc: '2026-12-27T13:27:53.771Z'
    sha256_short12: 2a82cd753ba8
read_channel: mixed
per_source_actual_use:
  OR181:
    repository_path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DEVICE-NUMBER-FIELDS-181-review.md
    version: 09e2f34ac907
    five:
    - 27830
    - 295
    - 0
    - 0
    - f552f1cd32bc
    blob: 35ba6a779da5
    line_count: 295
    first_line:
    - 1
    - 1
    - f52d711103d5
    last_line:
    - 295
    - 295
    - 31331478f485
    windows:
    - - 192
      - 192
      - 2644d8b50cdb
  OR195:
    repository_path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195-review.md
    version: caebeb9420c1
    five:
    - 38115
    - 310
    - 0
    - 0
    - 589288f04086
    blob: 38d8dbf8de5a
    line_count: 310
    first_line:
    - 1
    - 1
    - f52d711103d5
    last_line:
    - 310
    - 310
    - 656c67717d43
    windows:
    - - 183
      - 183
      - 971a9920fc0a
    - - 294
      - 294
      - c619a0a8b31a
  OR201:
    repository_path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-COUNT-PAGE-ORDERS-201-review.md
    version: 17cb6029fc54
    five:
    - 36767
    - 257
    - 0
    - 0
    - dfb6d3732ffb
    blob: 6be8f1f700b3
    line_count: 257
    first_line:
    - 1
    - 1
    - f52d711103d5
    last_line:
    - 257
    - 257
    - cfc2c26da74e
    windows:
    - - 162
      - 162
      - 3a52510fce96
    - - 231
      - 231
      - 57aae903829b
  OR241:
    repository_path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-POWER-BUDGET-RECORDS-241-review.md
    version: 552830d984fc
    five:
    - 95197
    - 912
    - 0
    - 0
    - 2d8be96b1aea
    blob: ab2c0aa2b58f
    line_count: 912
    first_line:
    - 1
    - 1
    - f52d711103d5
    last_line:
    - 912
    - 912
    - 25544a03d0f5
    windows:
    - - 184
      - 184
      - a527c6dad99b
  M245:
    repository_path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-power-fields-245/MANIFEST.md
    version: 65de55f7a5ef
    five:
    - 65491
    - 73
    - 0
    - 0
    - 0ebcc3ce5b63
    blob: 41c6b2cb81ed
    line_count: 73
    first_line:
    - 1
    - 1
    - f52d711103d5
    last_line:
    - 73
    - 73
    - 66736d828e75
    windows:
    - - 28
      - 28
      - e072a1bd6d9e
    - - 42
      - 42
      - ebbc422e9e32
    - - 73
      - 73
      - 66736d828e75
  U:
    path: mykernel/include/uapi/linux/msdos_fs.h
    pin: a039d9803ade
    blob: bab4f2fcbc97
    five:
    - 7817
    - 215
    - 0
    - 949
    - fb6501783613
    ranges:
    - window:
      - 29
      - 29
      - 8abcfeabea94
      five:
      - 72
      - 1
      - 0
      - 6
      - 8abcfeabea94
    - window:
      - 55
      - 56
      - bf474ddc7a12
      five:
      - 129
      - 2
      - 0
      - 16
      - bf474ddc7a12
    - window:
      - 171
      - 194
      - 0ed85007d176
      five:
      - 855
      - 24
      - 0
      - 184
      - 0ed85007d176
    - window:
      - 197
      - 214
      - efc8a7619807
      five:
      - 659
      - 18
      - 0
      - 130
      - efc8a7619807
  F:
    path: mykernel/include/linux/fs/fat32.h
    pin: a039d9803ade
    blob: f03f3c0c1ec7
    five:
    - 4376
    - 180
    - 180
    - 315
    - 663bc705798b
    ranges:
    - window:
      - 106
      - 124
      - 2ff32eca3690
      five:
      - 478
      - 19
      - 19
      - 43
      - 2ff32eca3690
  L:
    path: mykernel/fs/fat/myos_fat32_namei.c
    pin: a039d9803ade
    blob: 9b834043d7c7
    five:
    - 5258
    - 208
    - 0
    - 210
    - 0101e46d0637
    ranges:
    - window:
      - 14
      - 33
      - a3e59465c980
      five:
      - 712
      - 20
      - 0
      - 18
      - a3e59465c980
    - window:
      - 42
      - 68
      - 94695e971966
      five:
      - 603
      - 27
      - 0
      - 48
      - 94695e971966
    - window:
      - 69
      - 95
      - cec9787c1372
      five:
      - 869
      - 27
      - 0
      - 42
      - cec9787c1372
    - window:
      - 98
      - 111
      - 479be588ffb3
      five:
      - 325
      - 14
      - 0
      - 11
      - 479be588ffb3
    - window:
      - 113
      - 125
      - d0bcc9b6f257
      five:
      - 289
      - 13
      - 0
      - 11
      - d0bcc9b6f257
    - window:
      - 199
      - 203
      - 635a3c265207
      five:
      - 116
      - 5
      - 0
      - 3
      - 635a3c265207
  V:
    path: mykernel/fs/fat/namei_vfat.c
    pin: a039d9803ade
    blob: ab8f748f3b82
    five:
    - 7966
    - 322
    - 0
    - 298
    - 6542e80090fd
    ranges:
    - window:
      - 47
      - 54
      - e4d90e19b36a
      five:
      - 185
      - 8
      - 0
      - 6
      - e4d90e19b36a
    - window:
      - 93
      - 125
      - 44ba665f66e7
      five:
      - 745
      - 33
      - 0
      - 38
      - 44ba665f66e7
    - window:
      - 136
      - 147
      - 13b7eca0d0fe
      five:
      - 356
      - 12
      - 0
      - 10
      - 13b7eca0d0fe
    - window:
      - 149
      - 155
      - b1f6f3603a55
      five:
      - 172
      - 7
      - 0
      - 11
      - b1f6f3603a55
    - window:
      - 158
      - 180
      - b8bcf7b75831
      five:
      - 650
      - 23
      - 0
      - 29
      - b8bcf7b75831
    - window:
      - 181
      - 193
      - 9791e95b5323
      five:
      - 394
      - 13
      - 0
      - 27
      - 9791e95b5323
    - window:
      - 199
      - 222
      - 19dd57e2484a
      five:
      - 551
      - 24
      - 0
      - 20
      - 19dd57e2484a
  S:
    path: mykernel/fs/fat/myos_fat32.c
    pin: a039d9803ade
    blob: 447307aaa4b1
    five:
    - 13764
    - 509
    - 509
    - 626
    - 04503a4f9a52
    ranges:
    - window:
      - 421
      - 427
      - 18ba3714d706
      five:
      - 200
      - 7
      - 7
      - 4
      - 18ba3714d706
    - window:
      - 473
      - 477
      - b29b116f1ff1
      five:
      - 198
      - 5
      - 5
      - 4
      - b29b116f1ff1
    - window:
      - 485
      - 494
      - 64362cc86970
      five:
      - 400
      - 10
      - 10
      - 10
      - 64362cc86970
  I:
    path: mykernel/fs/fat/inode.c
    pin: a039d9803ade
    blob: bd107a4e31a2
    five:
    - 16649
    - 630
    - 0
    - 716
    - df61f4e8397e
    ranges:
    - window:
      - 139
      - 145
      - 920dbf69c568
      five:
      - 168
      - 7
      - 0
      - 4
      - 920dbf69c568
    - window:
      - 151
      - 179
      - 4a3ef67604c7
      five:
      - 1099
      - 29
      - 0
      - 67
      - 4a3ef67604c7
    - window:
      - 192
      - 199
      - d4d4b2835228
      five:
      - 388
      - 8
      - 0
      - 14
      - d4d4b2835228
    - window:
      - 204
      - 219
      - 60d0fc57fa2f
      five:
      - 334
      - 16
      - 0
      - 20
      - 60d0fc57fa2f
  Y:
    path: mykernel/include/uapi/linux/types.h
    pin: a039d9803ade
    blob: a4b78ee2a072
    five:
    - 1984
    - 66
    - 0
    - 105
    - c5be57340275
    ranges:
    - window:
      - 25
      - 32
      - ceb836482b15
      five:
      - 176
      - 8
      - 0
      - 17
      - ceb836482b15
  Z:
    path: mykernel/include/uapi/asm-generic/int-ll64.h
    pin: a039d9803ade
    blob: 14802a5ae5f4
    five:
    - 874
    - 38
    - 0
    - 53
    - 99eec9bd74a3
    ranges:
    - window:
      - 20
      - 24
      - 65023a8692ae
      five:
      - 122
      - 5
      - 0
      - 13
      - 65023a8692ae
  K:
    path: mykernel/include/linux/kernel/asm-generic/int-ll64.h
    pin: a039d9803ade
    blob: 101d49bbd30f
    five:
    - 906
    - 41
    - 0
    - 79
    - e169e4f1c4f8
    ranges:
    - window:
      - 13
      - 17
      - 1db578c441d2
      five:
      - 102
      - 5
      - 0
      - 13
      - 1db578c441d2
author_delivery_status: CANDIDATE_FROZEN
mainline_acceptance: PENDING
actual_G04: PENDING_POST_PUBLICATION
graph_sources:
  A:
    name: facts-and-boundaries.yaml
    five:
    - 213990
    - 700
    - 0
    - 0
    - 9386eff90ef4
    blob: 72e26f6e2368
    last_line:
    - 700
    - 700
    - '515369635065'
    signed_at: '2026-12-27T21:36:08.193421+08:00'
    definitions:
      E01:
      - 444
      - 444
      - b67f5183dcd9
      E02:
      - 445
      - 445
      - f60a644ba902
      E03:
      - 446
      - 446
      - 8c56e43a56df
      E04:
      - 447
      - 447
      - d5fbead196d3
      E05:
      - 448
      - 448
      - c8893328c448
      E06:
      - 449
      - 449
      - 7c1966f1bdcb
      E07:
      - 450
      - 450
      - c8592b9051a8
      E08:
      - 451
      - 451
      - 46d5f847ccb5
      E09:
      - 452
      - 452
      - 70857abe2bd9
      E10:
      - 453
      - 453
      - 0bb73a82ccc1
      E11:
      - 454
      - 454
      - 2e702a68f9f4
      E12:
      - 455
      - 455
      - 100a5a237e0d
      E13:
      - 456
      - 456
      - e47357058e37
      E14:
      - 457
      - 457
      - b62c8da001a7
    totals:
      all:
      - 224
      - 130
      - 94
      - 130
      by_case:
        C01:
        - 14
        - 14
        - 0
        - 14
        C02:
        - 14
        - 7
        - 7
        - 7
        C03:
        - 14
        - 14
        - 0
        - 14
        C04:
        - 14
        - 11
        - 3
        - 11
        C05:
        - 14
        - 7
        - 7
        - 7
        C06:
        - 14
        - 1
        - 13
        - 1
        C07:
        - 14
        - 0
        - 14
        - 0
        C08:
        - 14
        - 0
        - 14
        - 0
        C09:
        - 14
        - 12
        - 2
        - 12
        C10:
        - 14
        - 8
        - 6
        - 8
        C11:
        - 14
        - 14
        - 0
        - 14
        C12:
        - 14
        - 14
        - 0
        - 14
        C13:
        - 14
        - 1
        - 13
        - 1
        C14:
        - 14
        - 7
        - 7
        - 7
        C15:
        - 14
        - 12
        - 2
        - 12
        C16:
        - 14
        - 8
        - 6
        - 8
      by_edge:
        E01:
        - 16
        - 11
        - 5
        - 11
        E02:
        - 16
        - 10
        - 6
        - 10
        E03:
        - 16
        - 11
        - 5
        - 11
        E04:
        - 16
        - 10
        - 6
        - 10
        E05:
        - 16
        - 11
        - 5
        - 11
        E06:
        - 16
        - 10
        - 6
        - 10
        E07:
        - 16
        - 11
        - 5
        - 11
        E08:
        - 16
        - 12
        - 4
        - 12
        E09:
        - 16
        - 6
        - 10
        - 6
        E10:
        - 16
        - 8
        - 8
        - 8
        E11:
        - 16
        - 8
        - 8
        - 8
        E12:
        - 16
        - 8
        - 8
        - 8
        E13:
        - 16
        - 8
        - 8
        - 8
        E14:
        - 16
        - 6
        - 10
        - 6
      sample:
      - 56
      - 35
      - 21
      - 35
  B:
    name: kernel-fat-directory-time-fields-paths.dot
    five:
    - 247767
    - 686
    - 0
    - 0
    - 2631bc06eb6c
    blob: 4dedc68a6a44
    last_line:
    - 686
    - 686
    - 87c7791f1a4f
    signed_at: '2026-12-27T21:36:08.207209+08:00'
    definitions:
      E01:
      - 446
      - 446
      - 62a07e6345f7
      E02:
      - 463
      - 463
      - e41831e720d4
      E03:
      - 480
      - 480
      - b806670b1a5e
      E04:
      - 497
      - 497
      - 935db1c01bab
      E05:
      - 514
      - 514
      - 7b5ef163627f
      E06:
      - 531
      - 531
      - 8fc7b21cbe8e
      E07:
      - 548
      - 548
      - 39f1321f096f
      E08:
      - 565
      - 565
      - b51dda08bcf3
      E09:
      - 582
      - 582
      - 9d2565f66d44
      E10:
      - 599
      - 599
      - 394b956cf022
      E11:
      - 616
      - 616
      - 9f58b7783b70
      E12:
      - 633
      - 633
      - 2520cd73c136
      E13:
      - 650
      - 650
      - 88d7d813c948
      E14:
      - 667
      - 667
      - 3717d9030a7c
    totals:
      all:
      - 224
      - 130
      - 94
      - 130
      by_case:
        C01:
        - 14
        - 14
        - 0
        - 14
        C02:
        - 14
        - 7
        - 7
        - 7
        C03:
        - 14
        - 14
        - 0
        - 14
        C04:
        - 14
        - 11
        - 3
        - 11
        C05:
        - 14
        - 7
        - 7
        - 7
        C06:
        - 14
        - 1
        - 13
        - 1
        C07:
        - 14
        - 0
        - 14
        - 0
        C08:
        - 14
        - 0
        - 14
        - 0
        C09:
        - 14
        - 12
        - 2
        - 12
        C10:
        - 14
        - 8
        - 6
        - 8
        C11:
        - 14
        - 14
        - 0
        - 14
        C12:
        - 14
        - 14
        - 0
        - 14
        C13:
        - 14
        - 1
        - 13
        - 1
        C14:
        - 14
        - 7
        - 7
        - 7
        C15:
        - 14
        - 12
        - 2
        - 12
        C16:
        - 14
        - 8
        - 6
        - 8
      by_edge:
        E01:
        - 16
        - 11
        - 5
        - 11
        E02:
        - 16
        - 10
        - 6
        - 10
        E03:
        - 16
        - 11
        - 5
        - 11
        E04:
        - 16
        - 10
        - 6
        - 10
        E05:
        - 16
        - 11
        - 5
        - 11
        E06:
        - 16
        - 10
        - 6
        - 10
        E07:
        - 16
        - 11
        - 5
        - 11
        E08:
        - 16
        - 12
        - 4
        - 12
        E09:
        - 16
        - 6
        - 10
        - 6
        E10:
        - 16
        - 8
        - 8
        - 8
        E11:
        - 16
        - 8
        - 8
        - 8
        E12:
        - 16
        - 8
        - 8
        - 8
        E13:
        - 16
        - 8
        - 8
        - 8
        E14:
        - 16
        - 6
        - 10
        - 6
      sample:
      - 56
      - 35
      - 21
      - 35
signed_graph_readback:
  ordinal: 623
  physical: 624
  utc: '2026-12-27T13:56:01.603Z'
  sha256_short12: fe9a28e00d29
baseline_docs: 139
open_docs: 3
technical_pending: 97
---

# FAT 短目录项的六个时间字段

查找把短项六个字段写入查得 inode 的私有对象。构造新项时，右值从传入的父目录私有对象取。只有调用者额外给出两次对象同一且六字段未变，才能把两路串起来。该前提下，创建时间和创建日期的原字交换字段，修改时间和修改日期也交换。百分秒和访问日期走同名链。

## 两次入口与对象归属

查找的上游名称匹配在 L14–57，题给从已命名的短项开始。E01 先看 tmpde 的错误守卫，再看 fat_build_inode 返回的 p。p 成功且私有对象可用时，L78–83 写入六个字段。L90 把 p 赋给 dest_dentry 的 d_inode。

目录操作表绑定查找、创建和创建目录。L105 的 create 传 false 与簇 0，L118–123 的 mkdir 先得到非负 cluster，再传 true 和该值。两者把 dir 和名称交给 vfat_add_entry。V206–214 剪尾点、判空名、分配并调用构造。V141 在构造体内先绑定 dir 的私有对象，V184–189 按源码次序填短项，V218 才交后续 fat_add_entries。图的 E08 在输出边之前表达模型依赖。

E08 使用题给可用缓冲。len<=8 的 ret_val=1 是注释，活代码返回 int 0。负返回与等于 1 的分支保留为文本边界，普通案例走长槽构造。名称剪尾后长 n，A 用 (n+12)/13 取整。B 按字符切成不超过 13 的非空段，沿 32 字节槽推进。短项索引 k 从零计，总槽 k+1，各新字段的缓冲位置为 32×k 加槽内偏移。

S 是额外给定的同一父目录。G 和 H 读取另一个父目录。根用局部四零，百分秒与访问日期缺本块原值。∅ 是缺见证，0 计入有值。某个字段缺见证不抹掉后续独立字段，缺席不表示实际 C 跳过赋值。

I192–199 的 Unix 时间换算是注释。私有成员按名字定位。实际目标 ABI、真实时钟与时区、盘面持久性和后续采用各待另授原证。

## 字段、宽度及短项坐标

| 查找原字段 | 查找写入私有字段 | 构造从该字段写往 | 存储声明宽 | 新短项槽内偏移 |
| --- | --- | --- | --- | ---: |
| ctime_cs | create_time_cs | ctime_cs | __u8 → u8 | 13 |
| ctime | create_date | cdate | __le16 → u16 | 16 |
| cdate | create_time | ctime | __le16 → u16 | 14 |
| time | write_date | date | __le16 → u16 | 24 |
| date | write_time | time | __le16 → u16 | 22 |
| adate | access_date | adate | __le16 → u16 | 18 |

构造写入顺序为 ctime_cs、time、date、ctime、cdate、adate。短项从 11 字节名字起，attr、lcase 和 starthi 影响偏移。末尾 size 收束 32 字节。长槽的三段字符字节按 packed 规则也构成 32 字节步距。

## 十六个普通值例

| 案／合同物理行 | 查得对象 | E02–E07 私有输出 | E08 短索引／总槽 | 父来源 | E09–E14 新短项输出 | 有值／缺席 |
| --- | --- | --- | --- | --- | --- | --- |
| C01／128 | LOOKED_INODE | 0x0007 / 0x1122 / 0x3344 / 0x5566 / 0x7788 / 0x99aa | 1 / 2 | S，LOOKED_INODE.private_idx_info | 0x0007 / 0x7788 / 0x5566 / 0x3344 / 0x1122 / 0x99aa | 14/0 |
| C02／129 | LOOKED_INODE | 0x00c7 / 0xffff / 0x0001 / 0x4000 / 0x8000 / 0xff01 | ∅ | S，LOOKED_INODE.private_idx_info | ∅ / ∅ / ∅ / ∅ / ∅ / ∅ | 7/7 |
| C03／130 | LOOKED_INODE | 0x0007 / 0x1122 / 0x3344 / 0x5566 / 0x7788 / 0x99aa | 1 / 2 | G，OTHER_G.private_idx_info | 0x0058 / 0x4044 / 0x3033 / 0x2022 / 0x1011 / 0x5055 | 14/0 |
| C04／131 | LOOKED_INODE | 0x00c7 / 0xffff / 0x0001 / 0x4000 / 0x8000 / 0xff01 | 2 / 3 | H，OTHER_H.private_idx_info | 0 / 0 / ∅ / 0 / ∅ / ∅ | 11/3 |
| C05／132 | ∅ | ∅ / ∅ / ∅ / ∅ / ∅ / ∅ | 1 / 2 | G，OTHER_G.private_idx_info | 0x0058 / 0x4044 / 0x3033 / 0x2022 / 0x1011 / 0x5055 | 7/7 |
| C06／133 | ∅ | ∅ / ∅ / ∅ / ∅ / ∅ / ∅ | 1 / 2 | S，∅ | ∅ / ∅ / ∅ / ∅ / ∅ / ∅ | 1/13 |
| C07／134 | ∅ | ∅ / ∅ / ∅ / ∅ / ∅ / ∅ | ∅ | ∅，∅ | ∅ / ∅ / ∅ / ∅ / ∅ / ∅ | 0/14 |
| C08／135 | ∅ | ∅ / ∅ / ∅ / ∅ / ∅ / ∅ | ∅ | G，OTHER_G.private_idx_info | ∅ / ∅ / ∅ / ∅ / ∅ / ∅ | 0/14 |
| C09／136 | LOOKED_INODE | 0x0007 / 0x1122 / 0x3344 / 0x5566 / 0x7788 / 0x99aa | 1 / 2 | R，ROOT_D_INODE.private_idx_info | ∅ / 0 / 0 / 0 / 0 / ∅ | 12/2 |
| C10／137 | LOOKED_INODE | ∅ / 0 / ∅ / 0x0100 / ∅ / 0 | 1 / 2 | S，LOOKED_INODE.private_idx_info | ∅ / ∅ / 0x0100 / ∅ / 0 / 0 | 8/6 |
| C11／138 | LOOKED_INODE | 0x0001 / 0xaaaa / 0xaaaa / 0x5555 / 0x5555 / 0x1212 | 1 / 2 | S，LOOKED_INODE.private_idx_info | 0x0001 / 0x5555 / 0x5555 / 0xaaaa / 0xaaaa / 0x1212 | 14/0 |
| C12／139 | LOOKED_INODE | 0 / 0 / 0 / 0 / 0 / 0 | 1 / 2 | S，LOOKED_INODE.private_idx_info | 0 / 0 / 0 / 0 / 0 / 0 | 14/0 |
| C13／140 | ∅ | ∅ / ∅ / ∅ / ∅ / ∅ / ∅ | 1 / 2 | S，∅ | ∅ / ∅ / ∅ / ∅ / ∅ / ∅ | 1/13 |
| C14／141 | LOOKED_INODE | 0x0007 / 0x1122 / 0x3344 / 0x5566 / 0x7788 / 0x99aa | ∅ | H，OTHER_H.private_idx_info | ∅ / ∅ / ∅ / ∅ / ∅ / ∅ | 7/7 |
| C15／142 | LOOKED_INODE | 0x00c7 / 0xffff / 0x0001 / 0x4000 / 0x8000 / 0xff01 | 2 / 3 | R，ROOT_D_INODE.private_idx_info | ∅ / 0 / 0 / 0 / 0 / ∅ | 12/2 |
| C16／143 | LOOKED_INODE | 0x00c7 / 0xffff / 0x0001 / 0x4000 / 0x8000 / 0xff01 | 1 / 2 | ∅，∅ | ∅ / ∅ / ∅ / ∅ / ∅ / ∅ | 8/6 |

C01 显示两对字段交换。C02 尾点全剪，查找仍有七项。C03 查得对象与真正供值的 G 分开。C06 短槽已定位，S 指定的对象无可用查找值。C09 根输出四个零。C10 的 0 与 ∅ 分别记，0x0100 从 write_date 写往新 date。C11 的相等原字仍来自不同字段。C12 六个零都有事件。C15 名长 26，短项索引 2，总数 3。C16 槽可定位，父来源未知。

每图 224/130/94/130，四案每图 56/35/21/35，双图全量 448/260/188/260。四数依次是格数、有值格、缺席格和事件。

## 固定引文的实际使用

| 槽 | 主件有型用途 | 本件消费的固定行窗 | 两图边或边界 |
| --- | --- | --- | --- |
| Q01 | ctime_cs 声明为 __u8，注释是 0–199，槽内 +13。普通例比较原值。 | U.L178–179/3bbdfc0958a1 | E02, E09 |
| Q02 | ctime 和 cdate 均为 __le16，槽内分别 +14 与 +16。具体去向看赋值。 | U.L180–183/04ff63afade3 | E03, E04, E12, E13 |
| Q03 | adate 为 __le16，槽内 +18。访问日期在两路按同名传递。 | U.L184–185/42d72355e561 | E07, E14 |
| Q04 | time、date、start 的同一声明和跨行注释均保留。前二者 __le16，槽内 +22 与 +24。 | U.L188–191/fa6d10f0976f | E05, E06, E10, E11 |
| Q05 | 私有 create_time_cs:u8、create_date:u16、create_time:u16 按字段名定位。 | F.L116–118/e2e3f2a3c935 | E02, E03, E04, E09, E12, E13 |
| Q06 | 私有 write_date、write_time 和 access_date 均为 u16。 | F.L120–123/8ec921ad2aab | E05, E06, E07, E10, E11, E14 |
| Q07 | IS_ERR(tmpde) 时置 dest_dentry 为空并转 ent_not_found。 | L.L58–61/acb4a1dc6cd8 | E01 |
| Q08 | 调用 fat_build_inode 后才判 IS_ERR(p)。失败置空并转 build_inode_fail。 | L.L63–67/d46adc4972b5 | E01 |
| Q09 | p 的 private_idx_info 由 kzalloc 取得，再绑定给 finode。成功案假定对象可用。 | L.L71–72/7a6ccb202c6e | E01 |
| Q10 | L78–80 三次写入依次为 ctime_cs 到百分秒、ctime 到 create_date、cdate 到 create_time。 | L.L78–80/d4628c2aa429 | E02, E03, E04 |
| Q11 | L81–83 三次写入依次为 time 到 write_date、date 到 write_time、adate 到 access_date。 | L.L81–83/2e51b798c529 | E05, E06, E07 |
| Q12 | finode 取自传入 dir。源码先在 V141 绑定，图序表示数据依赖。 | V.L141–141/86c0a085d9ac | E09, E10, E11, E12, E13, E14 |
| Q13 | 先取无符号长度，再判零长并返 -ENOENT。此时未取 slots 分配。 | V.L206–208/d3e927e2da06 | E08 |
| Q14 | 以 MSDOS_SLOTS 个短项大小分配槽。空时 -ENOMEM，成功才调构造。 | V.L210–214/a4691e7cb239 | E08 |
| Q15 | 辅助函数 ret_val 的初值为 int 0。 | V.L95–95/f54f21b42178 | E08 |
| Q16 | 短名 len<=8 仍可复制字符，ret_val=1 是注释。题给普通例使用实际 0。 | V.L109–113/a2d7f7cab826 | E08 |
| Q17 | 返回原 int ret_val。E08 独立使用这个结果。 | V.L124–124/4ea9c726edac | E08 |
| Q18 | 负返回转出，等于 1 时转短项基址。两守卫留在证据，当前例未取。 | V.L149–153/f49c20a59eda | E08 |
| Q19 | 成功视图的长槽计数是 (len+12)/13，ps 每长槽前进一步。 | V.L161–164/cb6803a39d77 | E08 |
| Q20 | 长槽结束后把 ps 转短项指针，计数加一。输出是零基索引及总槽。 | V.L176–180/69e3a4ac796a | E08 |
| Q21 | 新项先写 ctime_cs、time、date，右值依次是父 create_time_cs、write_time、write_date。 | V.L184–186/91039a17e99f | E09, E10, E11 |
| Q22 | 其后写 ctime、cdate、adate，右值依次是父 create_time、create_date、access_date。 | V.L187–189/a440bca8f1a4 | E12, E13, E14 |
| Q23 | 根这段给 create_date、create_time、write_date、write_time 四个 u16 零。另两个无局部值。 | S.L491–494/bc08f4ddcc7b | E09, E10, E11, E12, E13, E14 |
| Q24 | Unix inode 换时行全是注释。I192–199 界定未导出活动换时结果。 | I.L192–196/2b021b8bb5a0 | 本件边界 |
| Q25 | 从 qname->len 开始逐个剪尾点，内部点保留。题给是 ASCII。 | V.L49–53/f1e788f07620 | E08 |
| Q26 | size 的 __le32 成员及 packed 收束给出 32 字节，size 无本期模型事件。 | U.L192–194/5f23dec0f944 | E08 |
| Q27 | 目录操作表初始化同时绑定 create、lookup、mkdir，保留三入口身份。 | L.L199–203/635a3c265207 | 本件边界 |
| Q28 | 根项 private_idx_info 用 kmalloc，finode 指向根 inode 的该私有对象。 | S.L485–487/6802d6de241b | E09, E10, E11, E12, E13, E14 |
| Q29 | 构造成功后把 dir、slots、nr_slots 交 fat_add_entries，界定缓冲区交接。 | V.L214–218/54b23c8bcbe0 | E08 |

## 旧文档证据和本批待证

R245-01 的 771 在自报签时前已可得，775 晚 258820 微秒。783 是实际写件调用，785 是完整返回上界。旧精确落签时点缺独立观测。D 和 E 各自回原生七行。

R245-03 分别取 95 笔／37 份和 43 笔／26 份。R181-01 中 16 是数学余量，数量为零时实际检查未求该值。R195-01 的 L183 是目录，实质字号来源在 L294。R201-01 的合列在 L162，实质诊断在 L231。跨年代另核 R241-02。

R246-01 的 25 项以批号、具名原件、键和短签回查，附跨角色样本。另核 R198-03 一处和 M245 规约读账十二项，其中三项原写法可直接取得。保留 R245-02 原单签。两个历史 D00 当前分别待独审。

四数从 139/3/96/238 到 139/3/97/239。仅新增 U247-01，针对真实输入短项、查得 inode、下一次 dir、六字段与采用的关联。

```json
{"diagnostics":{"R181-01":{"id":"CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-01","primary":["OR181",192,192,"2644d8b50cdb"],"navigation":["OR181",192,192,"2644d8b50cdb"],"actual_d_consumer":["D247",6611,6611,"016ed50186bf"],"value":"**R181-01　C04 的独立区间量，OPEN。** 固定首号 1048560 距独占上界 1048576 确有 16 个号位。合同要求第二路先判非零，再取有效量检验区间。初数为 0，两路都在数量检查停止。事实件 L962 单列了题给字段的数学和，L963–967 却在 `arithmetic_independent.remaining_capacity` 输出 16，同组的有效量与余量比较均标“不求值”。证据件 L456 给同一例填“余量 未到达”，主件 L329、332 也给出先拒绝的次序。请在后续补正中统一这一列。若保留数值 16，把它单列为“从题给首号静态可算”，两份成品对未进入的余量检验采用同一标记。判闭依据是能从补正记录分别读出题给数学量、两路早返及求值范围。L86 的返回值、未赋号和未调用的结论成立。[事实件](https://github.com/08822407d/MyOS2/blob/f604678d9ef1/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-device-number-fields-181/facts-and-boundaries.yaml#L957) · [证据表 C04 行](https://github.com/08822407d/MyOS2/blob/f604678d9ef1/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-device-number-fields-181/evidence.md#L456) · [合同的求值顺序](https://github.com/08822407d/MyOS2/blob/19b18b7871fe/agent-workspace/lead/MYOS2-LEAD-002/251-kernel-device-number-fields-contract.md#L285)","old_state":"维持已闭","origin_file":{"repository_path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DEVICE-NUMBER-FIELDS-181-review.md","version":"09e2f34ac907","five":[27830,295,0,0,"f552f1cd32bc"],"blob":"35ba6a779da5","line_count":295,"first_line":[1,1,"f52d711103d5"],"last_line":[295,295,"31331478f485"]}},"R195-01":{"id":"CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-01","primary":["OR195",294,294,"c619a0a8b31a"],"navigation":["OR195",183,183,"971a9920fc0a"],"actual_d_consumer":["D247",6633,6633,"cae16b263cfd"],"value":"**CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-01 OPEN。** 五件内共有 14 处活动来源登记把具体字号归给只含符号的函数行段。`OR` 的六处登记均声明 W119、W120，自己的链接止于 `ata.h` L749–751，可读到 `ATA_ID_COMMAND_SET_3`、`ATA_ID_COMMAND_SET_4`、掩码、次序与命中返回。其余八处为四个文件各自的 `supported_definition`、`enabled_definition`，两类分别承诺 W119、W120，链接到 L756–760、L762–766。这些函数行段直接给出具名索引和第 6 位表达式。字号 119、120 的直接赋值在 L86、87。这 14 处登记各给一个函数行段，对应枚举在同件其他键中另列。两图边上按合同组合的有序键和其他位置已有的枚举登记可分别核回。[按条登记与重复用途要求](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1252-L1254) · [图键各自能取的数据](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1226) · [字号直接赋值](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L86-L87) · [原 OR 窗](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L749-L751) · [原支持与启用定义](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L756-L766)","old_state":"维持已闭","origin_file":{"repository_path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195-review.md","version":"caebeb9420c1","five":[38115,310,0,0,"589288f04086"],"blob":"38d8dbf8de5a","line_count":310,"first_line":[1,1,"f52d711103d5"],"last_line":[310,310,"656c67717d43"]}},"R201-01":{"id":"CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-01","primary":["OR201",231,231,"57aae903829b"],"navigation":["OR201",162,162,"3a52510fce96"],"actual_d_consumer":["D247",6656,6656,"d697e71f22d3"],"value":"1. **CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-01　OPEN。** 事实 L29 以“域外各字段为空”说明两路窄入口，L32 泛述每入口的推导。实物 C11 两个窄入口在 A 行保留域与原因，源形参、操作和结果为空。B 行保留 `source_domain_max=4294967295` 和原因，`result=null`，该行没有 `source_input` 或 `mathematical_derivation` 键。C11–C14 的八个域外入口格均如此。修订须分列 A、B 的实际键，区分空值、未设键、保留的数域上界和顶层原输入，再逐格回查。[字段说明](https://github.com/08822407d/MyOS2/blob/98129d5da5ed/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-count-page-orders-201/facts-and-boundaries.yaml#L29-L32) [C11 的 A 原行](https://github.com/08822407d/MyOS2/blob/98129d5da5ed/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-count-page-orders-201/facts-and-boundaries.yaml#L189) [C11 的 B 原行](https://github.com/08822407d/MyOS2/blob/98129d5da5ed/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-count-page-orders-201/facts-and-boundaries.yaml#L204) [逐路字段要求](https://github.com/08822407d/MyOS2/blob/d2e3f4811b40/agent-workspace/lead/MYOS2-LEAD-002/271-kernel-count-page-orders-contract.md#L398-L401)","old_state":"维持已闭","origin_file":{"repository_path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-COUNT-PAGE-ORDERS-201-review.md","version":"17cb6029fc54","five":[36767,257,0,0,"dfb6d3732ffb"],"blob":"6be8f1f700b3","line_count":257,"first_line":[1,1,"f52d711103d5"],"last_line":[257,257,"cfc2c26da74e"]}},"R241-02":{"id":"CORE-KERNEL-PCIE-POWER-BUDGET-RECORDS-241::R241-02","primary":["OR241",184,184,"a527c6dad99b"],"navigation":["OR241",184,184,"a527c6dad99b"],"actual_d_consumer":["D247",6737,6737,"57308edd2cba"],"value":"**R241-02 签 OPEN。** 上海 2026-12-27T13:47:22.852370+08:00，首退原件短 SHA aabd5f005ee0。C311.L447 要求把旧门的对象、授权、待补证据、阻断和重开条件与本门直接对照，给逐项理由。D241 的 78 条 DISTINCT 均保存了原比较值。其 overlap 全同，difference 去掉原文件名后也全同。对同一旧批里的不同技术门，连文件名都相同。签词只说旧门约束它自己的对象和重开规则，然后重述新门的通用条件。","old_state":"维持已闭","origin_file":{"repository_path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-POWER-BUDGET-RECORDS-241-review.md","version":"552830d984fc","five":[95197,912,0,0,"2d8be96b1aea"],"blob":"ab2c0aa2b58f","line_count":912,"first_line":[1,1,"f52d711103d5"],"last_line":[912,912,"25544a03d0f5"]}}},"scope":{"R246_01_samples":{"FIRST236":{"batch":236,"named_artifact":"作者首笔证据","original_key":{"origin":["D246",12,12,"5ba38ef7250b"],"key":"/source_versions/FIRST236/snapshot","type":"str","value_short12":"3b1745a7b347"},"source_field":["D246",12,12,"5ba38ef7250b"],"signature_or_origin":{"qualified_id":"MyOS2:236:U236-01","status":"DEFERRED_TECHNICAL","first_recorded_by":"MYOS2-LEAD-002-CODEX-EXEC-96","first_recorded_task_id":"01a2b1e9-05f3-7bf2-a8ed-0aac9b4e4b00","client_model":"gpt-6.2-sol","backend_attestation":"UNATTESTED","first_recorded_at":"2026-12-26T18:45:51.761595+08:00"},"short_name":"FIRST236","safe_locator":"236 作者首笔证据 FIRST236 原键 snapshot 29d5bcfe6825","private_raw_preserved":true,"metadata":{"named_artifact":"FIRST236 具名留存原件","version":"29d5bcfe6825","public_location_kind":"named_private_original","five":[321452,11744,0,0,"29d5bcfe6825"],"blob":"5b91821db318","line_count":11744,"first_line":[1,1,"a6fb08fda1ac"],"last_line":[11744,11744,"412ca345ccf7"]},"original_key_uses":{"qualified_id":{"origin":["FIRST236",2,2,"ebce322950eb"],"key":"/qualified_id","type":"str","value_short12":"7a2b70133f3a"},"status":{"origin":["FIRST236",4,4,"fc689ecd74c0"],"key":"/status","type":"str","value_short12":"6f73d6d0d3a9"},"first_recorded_by":{"origin":["FIRST236",5,5,"456df2096f11"],"key":"/first_recorded_by","type":"str","value_short12":"fe026a89f5b5"},"first_recorded_task_id":{"origin":["FIRST236",6,6,"3b31b0050010"],"key":"/first_recorded_task_id","type":"str","value_short12":"c2e85a5a9aec"},"client_model":{"origin":["FIRST236",7,7,"eb23ea54ea8c"],"key":"/client_model","type":"str","value_short12":"b6e3e7135ae9"},"backend_attestation":{"origin":["FIRST236",9,9,"8ce44c13b7a4"],"key":"/backend_attestation","type":"str","value_short12":"b34aae2a3a1a"},"first_recorded_at":{"origin":["FIRST236",10,10,"df1ca182a941"],"key":"/first_recorded_at","type":"str","value_short12":"282225f89334"},"scope":{"origin":["FIRST236",12,12,"a77107324168"],"key":"/scope","type":"str","value_short12":"079ef68c538a"},"signature":{"origin":["FIRST236",11734,11743,"9161eff944cd"],"key":"/signature","type":"dict","value_short12":"ed8286024d84"}},"predecessor_actual_use":["D246",13,13,"0ee51607d991"],"git_tree_entries":{"exec":false,"lead":false}},"DS244":{"batch":244,"named_artifact":"作者取数、交回或独立回读原件","original_key":{"origin":["D246",12,12,"5ba38ef7250b"],"key":"/source_versions/DS244/snapshot","type":"str","value_short12":"11139e385932"},"source_field":["D246",12,12,"5ba38ef7250b"],"signature_or_origin":{},"short_name":"DS244","safe_locator":"244 作者取数、交回或独立回读原件 DS244 原键 snapshot a1d186aefbcb","private_raw_preserved":true,"metadata":{"named_artifact":"DS244 具名留存原件","version":"a1d186aefbcb","public_location_kind":"named_private_original","five":[126382,7296,0,0,"a1d186aefbcb"],"blob":"04edef38cdbb","line_count":7296,"first_line":[1,1,"a6fb08fda1ac"],"last_line":[7296,7296,"412ca345ccf7"]},"original_key_uses":{"A":{"origin":["DS244",3,3648,"a41ef654dbf1"],"key":"/A","type":"dict","value_short12":"4ff786aa5b1d"},"B":{"origin":["DS244",3649,7294,"b7efba9bddee"],"key":"/B","type":"dict","value_short12":"4cc1eb4c457c"}},"predecessor_actual_use":["D246",13,13,"0ee51607d991"],"git_tree_entries":{"exec":false,"lead":false}},"R1":{"batch":237,"named_artifact":"具名独审原件","original_key":{"origin":["D246",12,12,"5ba38ef7250b"],"key":"/source_versions/R1/snapshot","type":"str","value_short12":"cf29b31ff683"},"source_field":["D246",12,12,"5ba38ef7250b"],"signature_or_origin":{"qualified_id":"CORE-KERNEL-PCI-BRIDGE-ADDRESS-WINDOWS-237::R237-01","id":"R237-01","status":"RETURN_DOCUMENTATION","reviewed_by":"MYOS2-LEAD-002-CODEX-REVIEW-237","reviewer_task_id":"01a2b23d-9e86-71f3-b040-87aeb5fbc3d0","client_model":"gpt-6.2-astra","backend_attestation":"UNATTESTED","signed_at":"2026-12-26T20:16:59.027+08:00"},"short_name":"R1","safe_locator":"237 具名独审原件 R1 原键 snapshot 12b1d6bc11d9","private_raw_preserved":true,"metadata":{"named_artifact":"R1 具名留存原件","version":"12b1d6bc11d9","public_location_kind":"named_private_original","five":[23872,837,0,0,"12b1d6bc11d9"],"blob":"d705a5ae3c42","line_count":837,"first_line":[1,1,"a6fb08fda1ac"],"last_line":[837,837,"412ca345ccf7"]},"original_key_uses":{"qualified_id":{"origin":["R1",2,2,"46e9907010fd"],"key":"/qualified_id","type":"str","value_short12":"372e8b87d222"},"id":{"origin":["R1",3,3,"0f651140e58a"],"key":"/id","type":"str","value_short12":"9f7ef24eb240"},"status":{"origin":["R1",5,5,"4585ae798273"],"key":"/status","type":"str","value_short12":"1bcbb8fad0fd"},"reviewed_by":{"origin":["R1",6,6,"d67511e08559"],"key":"/reviewed_by","type":"str","value_short12":"a72cd2bab942"},"reviewer_task_id":{"origin":["R1",7,7,"f74a013624a5"],"key":"/reviewer_task_id","type":"str","value_short12":"2e42c0855205"},"client_model":{"origin":["R1",8,8,"c682c60474ee"],"key":"/client_model","type":"str","value_short12":"226ea3c8be70"},"backend_attestation":{"origin":["R1",10,10,"8ce44c13b7a4"],"key":"/backend_attestation","type":"str","value_short12":"b34aae2a3a1a"},"signed_at":{"origin":["R1",17,17,"3ea59b2f194e"],"key":"/signed_at","type":"str","value_short12":"91a6b75ba053"}},"predecessor_actual_use":["D246",13,13,"0ee51607d991"],"git_tree_entries":{"exec":false,"lead":false}},"RET241_1":{"batch":241,"named_artifact":"具名独审原件","original_key":{"origin":["D246",12,12,"5ba38ef7250b"],"key":"/source_versions/RET241_1/snapshot","type":"str","value_short12":"d936ca107b80"},"source_field":["D246",12,12,"5ba38ef7250b"],"signature_or_origin":{"qualified_id":"CORE-KERNEL-PCIE-POWER-BUDGET-RECORDS-241::R241-01","decision":"RETURN_DOCUMENTATION","status":"OPEN","reviewed_by":"MYOS2-LEAD-002-CODEX-REVIEW-241","reviewer_task_id":"01a2b5fa-316f-70d1-8cc0-061cea8dc10a","client_model":"gpt-6.2-astra","backend_attestation":"UNATTESTED","signed_at":"2026-12-27T13:37:52.853344+08:00"},"short_name":"RET241_1","safe_locator":"241 具名独审原件 RET241_1 原键 snapshot 25526c1f7cda","private_raw_preserved":true,"metadata":{"named_artifact":"RET241_1 具名留存原件","version":"25526c1f7cda","public_location_kind":"named_private_original","five":[2119,65,0,0,"25526c1f7cda"],"blob":"db84cd1af773","line_count":65,"first_line":[1,1,"a6fb08fda1ac"],"last_line":[65,65,"412ca345ccf7"]},"original_key_uses":{"qualified_id":{"origin":["RET241_1",2,2,"e4f7ec09f848"],"key":"/qualified_id","type":"str","value_short12":"694f3fdb2245"},"decision":{"origin":["RET241_1",4,4,"19b284713318"],"key":"/decision","type":"str","value_short12":"1bcbb8fad0fd"},"status":{"origin":["RET241_1",5,5,"0217f8e0eb9f"],"key":"/status","type":"str","value_short12":"be0a10fd9736"},"reviewed_by":{"origin":["RET241_1",6,6,"703ca99d90b9"],"key":"/reviewed_by","type":"str","value_short12":"b11c48b51cf9"},"reviewer_task_id":{"origin":["RET241_1",7,7,"8270944c4400"],"key":"/reviewer_task_id","type":"str","value_short12":"8c2140c57df5"},"client_model":{"origin":["RET241_1",8,8,"c682c60474ee"],"key":"/client_model","type":"str","value_short12":"226ea3c8be70"},"backend_attestation":{"origin":["RET241_1",10,10,"8ce44c13b7a4"],"key":"/backend_attestation","type":"str","value_short12":"b34aae2a3a1a"},"signed_at":{"origin":["RET241_1",11,11,"8a722fdb4cda"],"key":"/signed_at","type":"str","value_short12":"463ee2d37e5a"}},"predecessor_actual_use":["D246",13,13,"0ee51607d991"],"git_tree_entries":{"exec":false,"lead":false}},"ASC242":{"batch":242,"named_artifact":"作者取数、交回或独立回读原件","original_key":{"origin":["D246",12,12,"5ba38ef7250b"],"key":"/source_versions/ASC242/snapshot","type":"str","value_short12":"96551d457b9d"},"source_field":["D246",12,12,"5ba38ef7250b"],"signature_or_origin":{"task_id":"01a2b626-4a23-7f73-85c6-e1a08bb4b93e","canonical":"MYOS2-LEAD-002-CODEX-EXEC-102","authored_by":"MYOS2-LEAD-002-CODEX-EXEC-102","author_task_id":"01a2b626-4a23-7f73-85c6-e1a08bb4b93e","client_model":"gpt-6.2-sol","backend_attestation":"UNATTESTED"},"short_name":"ASC242","safe_locator":"242 作者取数、交回或独立回读原件 ASC242 原键 snapshot 2bb934a5aafa","private_raw_preserved":true,"metadata":{"named_artifact":"ASC242 具名留存原件","version":"2bb934a5aafa","public_location_kind":"named_private_original","five":[20430,1117,0,0,"2bb934a5aafa"],"blob":"2ebe6174750d","line_count":1117,"first_line":[1,1,"a6fb08fda1ac"],"last_line":[1117,1117,"412ca345ccf7"]},"original_key_uses":{"task_id":{"origin":["ASC242",3,3,"facb496fb2a5"],"key":"/task_id","type":"str","value_short12":"d2076a642b02"},"canonical":{"origin":["ASC242",4,4,"40079c490e86"],"key":"/canonical","type":"str","value_short12":"569363226b73"},"authored_by":{"origin":["ASC242",6,6,"f69acc8c7c71"],"key":"/authored_by","type":"str","value_short12":"569363226b73"},"author_task_id":{"origin":["ASC242",7,7,"2b65f247a257"],"key":"/author_task_id","type":"str","value_short12":"d2076a642b02"},"client_model":{"origin":["ASC242",8,8,"eb23ea54ea8c"],"key":"/client_model","type":"str","value_short12":"b6e3e7135ae9"},"backend_attestation":{"origin":["ASC242",10,10,"8ce44c13b7a4"],"key":"/backend_attestation","type":"str","value_short12":"b34aae2a3a1a"}},"predecessor_actual_use":["D246",13,13,"0ee51607d991"],"git_tree_entries":{"exec":false,"lead":false}},"READBACK242":{"batch":242,"named_artifact":"主线采纳或回读原件","original_key":{"origin":["D246",12,12,"5ba38ef7250b"],"key":"/source_versions/READBACK242/snapshot","type":"str","value_short12":"53f0dbf0490d"},"source_field":["D246",12,12,"5ba38ef7250b"],"signature_or_origin":{"at":"2026-12-27T15:45:44+08:00"},"short_name":"READBACK242","safe_locator":"242 主线采纳或回读原件 READBACK242 原键 snapshot 55aa7327b7cf","private_raw_preserved":true,"metadata":{"named_artifact":"READBACK242 具名留存原件","version":"55aa7327b7cf","public_location_kind":"named_private_original","five":[5584,312,0,0,"55aa7327b7cf"],"blob":"a73ff29739bc","line_count":312,"first_line":[1,1,"a6fb08fda1ac"],"last_line":[312,312,"412ca345ccf7"]},"original_key_uses":{"at":{"origin":["READBACK242",2,2,"c7992b8a086c"],"key":"/at","type":"str","value_short12":"405f8312c035"},"refs":{"origin":["READBACK242",4,9,"5dfb28f3f0ec"],"key":"/refs","type":"dict","value_short12":"fe9e679eb5b1"}},"predecessor_actual_use":["D246",13,13,"0ee51607d991"],"git_tree_entries":{"exec":false,"lead":false}}},"further_boundary_198":{"primary":["OR198",270,270,"962c9803f48a"],"inner_line":179,"diagnostic_key":{"origin":["D246",498,498,"eb5e1a3112ea"],"key":"/document_first_diagnostics/CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-03/diagnostic/original_diagnosis","type":"str","value_short12":"7bbfc0807bd5"},"safe_meaning":"审查原件用短相对写法指出本地证据素材的来源。247 只保留原键、初发表件、实质窗和短签。","result":"同类公开边界核对。历史判闭维持，独审另判本批补证。"},"further_boundary_M245":[{"original_index":17,"original_key":{"origin":["M245",40,40,"d0392d405513"],"key":"/read_ledger/rule_ranges/16","type":"dict","value_short12":"cb73f997d65e"},"version":"MA 1.1-r10.359","confirmed_source_name":"49-common-guidance-1.1-r10.359-release.md","source_sha256_short12":"747381e11a89","source_five":[3703,17,0,0,"747381e11a89"],"physical_window":[1,17,"747381e11a89"],"window_five":[3703,17,0,0,"747381e11a89"],"available_by_literal":false,"private_raw_preserved":true,"safe_locator":"M245 规约索引第 17 项 49-common-guidance-1.1-r10.359-release.md 747381e11a89 固定窗 1–17"},{"original_index":24,"original_key":{"origin":["M245",40,40,"d0392d405513"],"key":"/read_ledger/rule_ranges/23","type":"dict","value_short12":"ae7c5fd4d6a7"},"version":"Mne task-local","confirmed_source_name":"human-approved-spec.md","source_sha256_short12":"6565dda20b88","source_five":[26857,272,0,0,"6565dda20b88"],"physical_window":[186,205,"2bdde7d5727a"],"window_five":[3366,20,0,0,"2bdde7d5727a"],"available_by_literal":false,"private_raw_preserved":true,"safe_locator":"M245 规约索引第 24 项 human-approved-spec.md 6565dda20b88 固定窗 186–205"},{"original_index":25,"original_key":{"origin":["M245",40,40,"d0392d405513"],"key":"/read_ledger/rule_ranges/24","type":"dict","value_short12":"1a3ce6667973"},"version":"Mne task-local","confirmed_source_name":"project-research-display-name-registry-v0.1.md","source_sha256_short12":"44623fc0b5cd","source_five":[58846,595,0,0,"44623fc0b5cd"],"physical_window":[445,595,"cac638b16b60"],"window_five":[14228,151,0,0,"cac638b16b60"],"available_by_literal":false,"private_raw_preserved":true,"safe_locator":"M245 规约索引第 25 项 project-research-display-name-registry-v0.1.md 44623fc0b5cd 固定窗 445–595"},{"original_index":26,"original_key":{"origin":["M245",40,40,"d0392d405513"],"key":"/read_ledger/rule_ranges/25","type":"dict","value_short12":"d9ab8033cc05"},"version":"MA 1.1-r10.359","confirmed_source_name":"README.md","source_sha256_short12":"2022395d8ee4","source_five":[2607,19,0,0,"2022395d8ee4"],"physical_window":[1,19,"2022395d8ee4"],"window_five":[2607,19,0,0,"2022395d8ee4"],"available_by_literal":true,"private_raw_preserved":true,"safe_locator":"M245 规约索引第 26 项 README.md 2022395d8ee4 固定窗 1–19"},{"original_index":28,"original_key":{"origin":["M245",40,40,"d0392d405513"],"key":"/read_ledger/rule_ranges/27","type":"dict","value_short12":"cf768b03ff7c"},"version":"MA 1.1-r10.359","confirmed_source_name":"FULL-RULES.md","source_sha256_short12":"c875594cc212","source_five":[103946,572,0,0,"c875594cc212"],"physical_window":[1,572,"c875594cc212"],"window_five":[103946,572,0,0,"c875594cc212"],"available_by_literal":true,"private_raw_preserved":true,"safe_locator":"M245 规约索引第 28 项 FULL-RULES.md c875594cc212 固定窗 1–572"}],"D247_state":"原本的 D00-245 与 D00-246 分列，前者 false/true/false，后者 false。","prior_771_775":{"771":{"native":{"ordinal":771,"physical":772,"utc":"2026-12-27T11:03:17.911Z","sha256_short12":"3694f32237d5"},"utc":"2026-12-27T11:03:17.911Z","shanghai":"2026-12-27T19:03:17.911000+08:00","type":"token_count","role":"声明前原计量","original_bytes_sha256_short12":"3694f32237d5","state_key":"EXEC-105:native:771","last":[403251,402723,0,125,33,403376],"total":[32781278,32375763,0,62759,11417,32844037],"window":475000,"use":"771 到达时计量实际可得"},"775":{"native":{"ordinal":775,"physical":776,"utc":"2026-12-27T11:03:23.406Z","sha256_short12":"2f2d8d2f2a86"},"utc":"2026-12-27T11:03:23.406Z","shanghai":"2026-12-27T19:03:23.406000+08:00","type":"token_count","role":"M 所引计量","original_bytes_sha256_short12":"2f2d8d2f2a86","state_key":"EXEC-105:native:775","last":[409292,403218,0,85,0,409377],"total":[33190570,32778981,0,62844,11417,33253414],"window":475000,"use":"775 到达时计量实际可得"}},"old_M_direct_signature":{"origin":["M245",28,28,"e072a1bd6d9e"],"key":"/signed_at","type":"str","value_short12":"8946fa4a56d3","value":"2026-12-27T19:03:23.147180+08:00"},"old_M_direct_counter":{"origin":["M245",42,42,"ebbc422e9e32"],"key":"/P13","type":"dict","value_short12":"3be8122c366a","for_use":"比较 775 计量值与实际在场时刻"}}}
```

## 本件两图独立取数

各自从两图实读 C03、C06、C09、C10。每格保留消费键、实值、停点、事件及含尾原窗。

```json
{"native_full_return":{"ordinal":623,"physical":624,"utc":"2026-12-27T13:56:01.603Z","sha256_short12":"fe9a28e00d29"},"own_sample_short12":"39dd5b7ec439","started":"2026-12-27T21:56:01.506248+08:00","completed":"2026-12-27T21:56:01.545675+08:00","selected_cases":["C03","C06","C09","C10"],"count":112,"graph_files":{"A":{"name":"facts-and-boundaries.yaml","five":[213990,700,0,0,"9386eff90ef4"],"blob":"72e26f6e2368","last_line":[700,700,"515369635065"],"signed_at":"2026-12-27T21:36:08.193421+08:00","definitions":{"E01":[444,444,"b67f5183dcd9"],"E02":[445,445,"f60a644ba902"],"E03":[446,446,"8c56e43a56df"],"E04":[447,447,"d5fbead196d3"],"E05":[448,448,"c8893328c448"],"E06":[449,449,"7c1966f1bdcb"],"E07":[450,450,"c8592b9051a8"],"E08":[451,451,"46d5f847ccb5"],"E09":[452,452,"70857abe2bd9"],"E10":[453,453,"0bb73a82ccc1"],"E11":[454,454,"2e702a68f9f4"],"E12":[455,455,"100a5a237e0d"],"E13":[456,456,"e47357058e37"],"E14":[457,457,"b62c8da001a7"]},"totals":{"all":[224,130,94,130],"by_case":{"C01":[14,14,0,14],"C02":[14,7,7,7],"C03":[14,14,0,14],"C04":[14,11,3,11],"C05":[14,7,7,7],"C06":[14,1,13,1],"C07":[14,0,14,0],"C08":[14,0,14,0],"C09":[14,12,2,12],"C10":[14,8,6,8],"C11":[14,14,0,14],"C12":[14,14,0,14],"C13":[14,1,13,1],"C14":[14,7,7,7],"C15":[14,12,2,12],"C16":[14,8,6,8]},"by_edge":{"E01":[16,11,5,11],"E02":[16,10,6,10],"E03":[16,11,5,11],"E04":[16,10,6,10],"E05":[16,11,5,11],"E06":[16,10,6,10],"E07":[16,11,5,11],"E08":[16,12,4,12],"E09":[16,6,10,6],"E10":[16,8,8,8],"E11":[16,8,8,8],"E12":[16,8,8,8],"E13":[16,8,8,8],"E14":[16,6,10,6]},"sample":[56,35,21,35]}},"B":{"name":"kernel-fat-directory-time-fields-paths.dot","five":[247767,686,0,0,"2631bc06eb6c"],"blob":"4dedc68a6a44","last_line":[686,686,"87c7791f1a4f"],"signed_at":"2026-12-27T21:36:08.207209+08:00","definitions":{"E01":[446,446,"62a07e6345f7"],"E02":[463,463,"e41831e720d4"],"E03":[480,480,"b806670b1a5e"],"E04":[497,497,"935db1c01bab"],"E05":[514,514,"7b5ef163627f"],"E06":[531,531,"8fc7b21cbe8e"],"E07":[548,548,"39f1321f096f"],"E08":[565,565,"b51dda08bcf3"],"E09":[582,582,"9d2565f66d44"],"E10":[599,599,"394b956cf022"],"E11":[616,616,"9f58b7783b70"],"E12":[633,633,"2520cd73c136"],"E13":[650,650,"88d7d813c948"],"E14":[667,667,"3717d9030a7c"]},"totals":{"all":[224,130,94,130],"by_case":{"C01":[14,14,0,14],"C02":[14,7,7,7],"C03":[14,14,0,14],"C04":[14,11,3,11],"C05":[14,7,7,7],"C06":[14,1,13,1],"C07":[14,0,14,0],"C08":[14,0,14,0],"C09":[14,12,2,12],"C10":[14,8,6,8],"C11":[14,14,0,14],"C12":[14,14,0,14],"C13":[14,1,13,1],"C14":[14,7,7,7],"C15":[14,12,2,12],"C16":[14,8,6,8]},"by_edge":{"E01":[16,11,5,11],"E02":[16,10,6,10],"E03":[16,11,5,11],"E04":[16,10,6,10],"E05":[16,11,5,11],"E06":[16,10,6,10],"E07":[16,11,5,11],"E08":[16,12,4,12],"E09":[16,6,10,6],"E10":[16,8,8,8],"E11":[16,8,8,8],"E12":[16,8,8,8],"E13":[16,8,8,8],"E14":[16,6,10,6]},"sample":[56,35,21,35]}}},"drawn":[{"side":"A","key":"/cells/C03/E01","source_cell":[490,490,"81b2edb88924"],"edge_definition":[444,444,"b67f5183dcd9"],"direction":["lookup_attempt","looked_inode"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[58,72,"66c5ab93a813"],"window_five":[394,15,0,19,"66c5ab93a813"]}],"case":"C03","edge":"E01","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"entry guard","slot_relative":null,"byte_width":null},"destination":{"object":"FAT32_lookup","field":"p and p->private_idx_info","slot_relative":null,"byte_width":null},"ordered":["entry","inode"],"visited":[{"key":"entry","value":"Y"},{"key":"inode","value":"Y"}],"consumed_actual":[{"key":"entry","value":"Y"},{"key":"inode","value":"Y"}],"unvisited":[],"selected_rhs_origin":null,"first_stop":null,"byte_position":null,"little_endian_bytes":null,"output":"LOOKED_INODE","events":[{"kind":"MODEL_RESULT","coordinate":"C03/E01/looked_inode","value":"LOOKED_INODE","type":"identity"}],"type":"identity","downstream":["C03/E02","C03/E03","C03/E04","C03/E05","C03/E06","C03/E07"]},"payload_sha256_short12":"7273e3834704","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C03/E02","source_cell":[491,491,"e4ee88aa7b9f"],"edge_definition":[445,445,"f60a644ba902"],"direction":["tmpde_ctime_cs","looked_private_create_time_cs"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[78,78,"86c6ce22007a"],"window_five":[43,1,0,2,"86c6ce22007a"]}],"case":"C03","edge":"E02","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"ctime_cs","slot_relative":13,"byte_width":1},"destination":{"object":"LOOKED_INODE.private_idx_info","field":"create_time_cs","slot_relative":null,"byte_width":1},"ordered":["E01","ctime_cs"],"visited":[{"key":"E01","value":"LOOKED_INODE"},{"key":"ctime_cs","value":7}],"consumed_actual":[{"key":"E01","value":"LOOKED_INODE"},{"key":"ctime_cs","value":7}],"unvisited":[],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::ctime_cs","first_stop":null,"byte_position":13,"little_endian_bytes":[7],"output":7,"events":[{"kind":"MODEL_RESULT","coordinate":"C03/E02/looked_private_create_time_cs","value":7,"type":"u8"}],"type":"u8","downstream":["C03/E09"]},"payload_sha256_short12":"30a6e6eb2416","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C03/E03","source_cell":[492,492,"7d336c1e3c88"],"edge_definition":[446,446,"8c56e43a56df"],"direction":["tmpde_ctime","looked_private_create_date"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[79,79,"0762bda4209b"],"window_five":[38,1,0,3,"0762bda4209b"]}],"case":"C03","edge":"E03","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"ctime","slot_relative":14,"byte_width":2},"destination":{"object":"LOOKED_INODE.private_idx_info","field":"create_date","slot_relative":null,"byte_width":2},"ordered":["E01","ctime"],"visited":[{"key":"E01","value":"LOOKED_INODE"},{"key":"ctime","value":4386}],"consumed_actual":[{"key":"E01","value":"LOOKED_INODE"},{"key":"ctime","value":4386}],"unvisited":[],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::ctime","first_stop":null,"byte_position":14,"little_endian_bytes":[34,17],"output":4386,"events":[{"kind":"MODEL_RESULT","coordinate":"C03/E03/looked_private_create_date","value":4386,"type":"u16"}],"type":"u16","downstream":["C03/E13"]},"payload_sha256_short12":"41e8436c96e8","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C03/E04","source_cell":[493,493,"0911d9da031a"],"edge_definition":[447,447,"d5fbead196d3"],"direction":["tmpde_cdate","looked_private_create_time"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[80,80,"6846c3532f58"],"window_five":[38,1,0,3,"6846c3532f58"]}],"case":"C03","edge":"E04","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"cdate","slot_relative":16,"byte_width":2},"destination":{"object":"LOOKED_INODE.private_idx_info","field":"create_time","slot_relative":null,"byte_width":2},"ordered":["E01","cdate"],"visited":[{"key":"E01","value":"LOOKED_INODE"},{"key":"cdate","value":13124}],"consumed_actual":[{"key":"E01","value":"LOOKED_INODE"},{"key":"cdate","value":13124}],"unvisited":[],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::cdate","first_stop":null,"byte_position":16,"little_endian_bytes":[68,51],"output":13124,"events":[{"kind":"MODEL_RESULT","coordinate":"C03/E04/looked_private_create_time","value":13124,"type":"u16"}],"type":"u16","downstream":["C03/E12"]},"payload_sha256_short12":"f720fb02b101","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C03/E05","source_cell":[494,494,"8c4f21f90f38"],"edge_definition":[448,448,"c8893328c448"],"direction":["tmpde_time","looked_private_write_date"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[81,81,"c64ac6823af3"],"window_five":[36,1,0,3,"c64ac6823af3"]}],"case":"C03","edge":"E05","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"time","slot_relative":22,"byte_width":2},"destination":{"object":"LOOKED_INODE.private_idx_info","field":"write_date","slot_relative":null,"byte_width":2},"ordered":["E01","time"],"visited":[{"key":"E01","value":"LOOKED_INODE"},{"key":"time","value":21862}],"consumed_actual":[{"key":"E01","value":"LOOKED_INODE"},{"key":"time","value":21862}],"unvisited":[],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::time","first_stop":null,"byte_position":22,"little_endian_bytes":[102,85],"output":21862,"events":[{"kind":"MODEL_RESULT","coordinate":"C03/E05/looked_private_write_date","value":21862,"type":"u16"}],"type":"u16","downstream":["C03/E11"]},"payload_sha256_short12":"f99a117140ee","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C03/E06","source_cell":[495,495,"f375b19c8205"],"edge_definition":[449,449,"7c1966f1bdcb"],"direction":["tmpde_date","looked_private_write_time"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[82,82,"664c73eae8fe"],"window_five":[36,1,0,3,"664c73eae8fe"]}],"case":"C03","edge":"E06","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"date","slot_relative":24,"byte_width":2},"destination":{"object":"LOOKED_INODE.private_idx_info","field":"write_time","slot_relative":null,"byte_width":2},"ordered":["E01","date"],"visited":[{"key":"E01","value":"LOOKED_INODE"},{"key":"date","value":30600}],"consumed_actual":[{"key":"E01","value":"LOOKED_INODE"},{"key":"date","value":30600}],"unvisited":[],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::date","first_stop":null,"byte_position":24,"little_endian_bytes":[136,119],"output":30600,"events":[{"kind":"MODEL_RESULT","coordinate":"C03/E06/looked_private_write_time","value":30600,"type":"u16"}],"type":"u16","downstream":["C03/E10"]},"payload_sha256_short12":"069ca0e3aac0","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C03/E07","source_cell":[496,496,"51992a1bb9ad"],"edge_definition":[450,450,"c8592b9051a8"],"direction":["tmpde_adate","looked_private_access_date"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[83,83,"fa26d1eb8c4d"],"window_five":[38,1,0,3,"fa26d1eb8c4d"]}],"case":"C03","edge":"E07","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"adate","slot_relative":18,"byte_width":2},"destination":{"object":"LOOKED_INODE.private_idx_info","field":"access_date","slot_relative":null,"byte_width":2},"ordered":["E01","adate"],"visited":[{"key":"E01","value":"LOOKED_INODE"},{"key":"adate","value":39338}],"consumed_actual":[{"key":"E01","value":"LOOKED_INODE"},{"key":"adate","value":39338}],"unvisited":[],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::adate","first_stop":null,"byte_position":18,"little_endian_bytes":[170,153],"output":39338,"events":[{"kind":"MODEL_RESULT","coordinate":"C03/E07/looked_private_access_date","value":39338,"type":"u16"}],"type":"u16","downstream":["C03/E14"]},"payload_sha256_short12":"291321bd0d6c","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C03/E08","source_cell":[497,497,"d6d7ee612beb"],"edge_definition":[451,451,"46d5f847ccb5"],"direction":["trimmed_name_and_allocation","short_slot"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[49,53,"f1e788f07620"],"window_five":[127,5,0,6,"f1e788f07620"]},{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[149,180,"f68f61b44c4a"],"window_five":[826,32,0,41,"f68f61b44c4a"]},{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[206,214,"2cfc17d393a0"],"window_five":[268,9,0,9,"2cfc17d393a0"]}],"case":"C03","edge":"E08","typed_payload":{"source":{"object":"VFat input name","field":"qname and slots allocation","slot_relative":null,"byte_width":null},"destination":{"object":"SLOT_BUFFER","field":"short slot index, total slots","slot_relative":null,"byte_width":null},"ordered":["name_and_trim_length","allocation","shortname_and_walk"],"visited":[{"key":"name_and_trim_length","value":{"ascii_name":"ABCDEFGHIJKLM.","trimmed_length":13}},{"key":"allocation","value":"Y"},{"key":"shortname_and_walk","value":{"shortname_ret":0,"long_slots":1,"advances":1}}],"consumed_actual":[{"key":"name_and_trim_length","value":{"ascii_name":"ABCDEFGHIJKLM.","trimmed_length":13}},{"key":"allocation","value":"Y"},{"key":"shortname_and_walk","value":{"shortname_ret":0,"long_slots":1,"advances":1}}],"unvisited":[],"selected_rhs_origin":null,"first_stop":null,"byte_position":null,"little_endian_bytes":null,"output":[1,2],"events":[{"kind":"MODEL_RESULT","coordinate":"C03/E08/short_slot","value":[1,2],"type":"tuple<int,int>"}],"type":"tuple<int,int>","downstream":["C03/E09","C03/E10","C03/E11","C03/E12","C03/E13","C03/E14"]},"payload_sha256_short12":"71331f6ff6f7","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C03/E09","source_cell":[498,498,"274543734a78"],"edge_definition":[452,452,"70857abe2bd9"],"direction":["parent_private_create_time_cs","new_short_ctime_cs"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[184,184,"5b52cf80bddc"],"window_five":[40,1,0,2,"5b52cf80bddc"]}],"case":"C03","edge":"E09","typed_payload":{"source":{"object":"OTHER_G.private_idx_info","field":"create_time_cs","slot_relative":null,"byte_width":1},"destination":{"object":"SLOT_BUFFER","field":"ctime_cs","slot_relative":13,"byte_width":1},"ordered":["E08","parent_source","create_time_cs"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"G"},{"key":"create_time_cs","value":88}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"G"},{"key":"create_time_cs","value":88}],"unvisited":[],"selected_rhs_origin":"G::create_time_cs","first_stop":null,"byte_position":45,"little_endian_bytes":[88],"output":88,"events":[{"kind":"MODEL_RESULT","coordinate":"C03/E09/new_short_ctime_cs","value":88,"type":"u8"}],"type":"u8","downstream":[]},"payload_sha256_short12":"f9c6efe7e4bb","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C03/E10","source_cell":[499,499,"a6b51374b770"],"edge_definition":[453,453,"0bb73a82ccc1"],"direction":["parent_private_write_time","new_short_time"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[185,185,"061e9498367d"],"window_five":[33,1,0,3,"061e9498367d"]}],"case":"C03","edge":"E10","typed_payload":{"source":{"object":"OTHER_G.private_idx_info","field":"write_time","slot_relative":null,"byte_width":2},"destination":{"object":"SLOT_BUFFER","field":"time","slot_relative":22,"byte_width":2},"ordered":["E08","parent_source","write_time"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"G"},{"key":"write_time","value":16452}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"G"},{"key":"write_time","value":16452}],"unvisited":[],"selected_rhs_origin":"G::write_time","first_stop":null,"byte_position":54,"little_endian_bytes":[68,64],"output":16452,"events":[{"kind":"MODEL_RESULT","coordinate":"C03/E10/new_short_time","value":16452,"type":"u16"}],"type":"u16","downstream":[]},"payload_sha256_short12":"df3e97745fda","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C03/E11","source_cell":[500,500,"cf1dd689d61f"],"edge_definition":[454,454,"2e702a68f9f4"],"direction":["parent_private_write_date","new_short_date"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[186,186,"e0ba1deded74"],"window_five":[33,1,0,3,"e0ba1deded74"]}],"case":"C03","edge":"E11","typed_payload":{"source":{"object":"OTHER_G.private_idx_info","field":"write_date","slot_relative":null,"byte_width":2},"destination":{"object":"SLOT_BUFFER","field":"date","slot_relative":24,"byte_width":2},"ordered":["E08","parent_source","write_date"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"G"},{"key":"write_date","value":12339}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"G"},{"key":"write_date","value":12339}],"unvisited":[],"selected_rhs_origin":"G::write_date","first_stop":null,"byte_position":56,"little_endian_bytes":[51,48],"output":12339,"events":[{"kind":"MODEL_RESULT","coordinate":"C03/E11/new_short_date","value":12339,"type":"u16"}],"type":"u16","downstream":[]},"payload_sha256_short12":"21bc83ea34c6","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C03/E12","source_cell":[501,501,"90ea927c6696"],"edge_definition":[455,455,"100a5a237e0d"],"direction":["parent_private_create_time","new_short_ctime"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[187,187,"8338e294aac6"],"window_five":[35,1,0,3,"8338e294aac6"]}],"case":"C03","edge":"E12","typed_payload":{"source":{"object":"OTHER_G.private_idx_info","field":"create_time","slot_relative":null,"byte_width":2},"destination":{"object":"SLOT_BUFFER","field":"ctime","slot_relative":14,"byte_width":2},"ordered":["E08","parent_source","create_time"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"G"},{"key":"create_time","value":8226}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"G"},{"key":"create_time","value":8226}],"unvisited":[],"selected_rhs_origin":"G::create_time","first_stop":null,"byte_position":46,"little_endian_bytes":[34,32],"output":8226,"events":[{"kind":"MODEL_RESULT","coordinate":"C03/E12/new_short_ctime","value":8226,"type":"u16"}],"type":"u16","downstream":[]},"payload_sha256_short12":"18af9b90965c","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C03/E13","source_cell":[502,502,"e805ea462ff9"],"edge_definition":[456,456,"e47357058e37"],"direction":["parent_private_create_date","new_short_cdate"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[188,188,"21d82491e8f4"],"window_five":[35,1,0,3,"21d82491e8f4"]}],"case":"C03","edge":"E13","typed_payload":{"source":{"object":"OTHER_G.private_idx_info","field":"create_date","slot_relative":null,"byte_width":2},"destination":{"object":"SLOT_BUFFER","field":"cdate","slot_relative":16,"byte_width":2},"ordered":["E08","parent_source","create_date"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"G"},{"key":"create_date","value":4113}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"G"},{"key":"create_date","value":4113}],"unvisited":[],"selected_rhs_origin":"G::create_date","first_stop":null,"byte_position":48,"little_endian_bytes":[17,16],"output":4113,"events":[{"kind":"MODEL_RESULT","coordinate":"C03/E13/new_short_cdate","value":4113,"type":"u16"}],"type":"u16","downstream":[]},"payload_sha256_short12":"e4cce187d1ab","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C03/E14","source_cell":[503,503,"faca68f94d7b"],"edge_definition":[457,457,"b62c8da001a7"],"direction":["parent_private_access_date","new_short_adate"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[189,189,"b9e4c060a3d2"],"window_five":[35,1,0,3,"b9e4c060a3d2"]}],"case":"C03","edge":"E14","typed_payload":{"source":{"object":"OTHER_G.private_idx_info","field":"access_date","slot_relative":null,"byte_width":2},"destination":{"object":"SLOT_BUFFER","field":"adate","slot_relative":18,"byte_width":2},"ordered":["E08","parent_source","access_date"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"G"},{"key":"access_date","value":20565}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"G"},{"key":"access_date","value":20565}],"unvisited":[],"selected_rhs_origin":"G::access_date","first_stop":null,"byte_position":50,"little_endian_bytes":[85,80],"output":20565,"events":[{"kind":"MODEL_RESULT","coordinate":"C03/E14/new_short_adate","value":20565,"type":"u16"}],"type":"u16","downstream":[]},"payload_sha256_short12":"88fe6aa2d8a9","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C06/E01","source_cell":[535,535,"55e54f0eccb6"],"edge_definition":[444,444,"b67f5183dcd9"],"direction":["lookup_attempt","looked_inode"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[58,72,"66c5ab93a813"],"window_five":[394,15,0,19,"66c5ab93a813"]}],"case":"C06","edge":"E01","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"entry guard","slot_relative":null,"byte_width":null},"destination":{"object":"FAT32_lookup","field":"p and p->private_idx_info","slot_relative":null,"byte_width":null},"ordered":["entry","inode"],"visited":[{"key":"entry","value":"Y"},{"key":"inode","value":"E"}],"consumed_actual":[{"key":"entry","value":"Y"},{"key":"inode","value":"E"}],"unvisited":[],"selected_rhs_origin":null,"first_stop":{"at":"inode","cause":"BUILD_INODE_ERROR"},"byte_position":null,"little_endian_bytes":null,"output":null,"events":[],"type":"identity","downstream":["C06/E02","C06/E03","C06/E04","C06/E05","C06/E06","C06/E07"]},"payload_sha256_short12":"64c6837d25aa","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C06/E02","source_cell":[536,536,"758fd9de1244"],"edge_definition":[445,445,"f60a644ba902"],"direction":["tmpde_ctime_cs","looked_private_create_time_cs"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[78,78,"86c6ce22007a"],"window_five":[43,1,0,2,"86c6ce22007a"]}],"case":"C06","edge":"E02","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"ctime_cs","slot_relative":13,"byte_width":1},"destination":{"object":null,"field":"create_time_cs","slot_relative":null,"byte_width":1},"ordered":["E01","ctime_cs"],"visited":[{"key":"E01","value":null}],"consumed_actual":[],"unvisited":["ctime_cs"],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::ctime_cs","first_stop":{"at":"E01","cause":"BUILD_INODE_ERROR"},"byte_position":13,"little_endian_bytes":null,"output":null,"events":[],"type":"u8","downstream":["C06/E09"]},"payload_sha256_short12":"f16e473bce43","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C06/E03","source_cell":[537,537,"6ceecdbe1b19"],"edge_definition":[446,446,"8c56e43a56df"],"direction":["tmpde_ctime","looked_private_create_date"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[79,79,"0762bda4209b"],"window_five":[38,1,0,3,"0762bda4209b"]}],"case":"C06","edge":"E03","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"ctime","slot_relative":14,"byte_width":2},"destination":{"object":null,"field":"create_date","slot_relative":null,"byte_width":2},"ordered":["E01","ctime"],"visited":[{"key":"E01","value":null}],"consumed_actual":[],"unvisited":["ctime"],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::ctime","first_stop":{"at":"E01","cause":"BUILD_INODE_ERROR"},"byte_position":14,"little_endian_bytes":null,"output":null,"events":[],"type":"u16","downstream":["C06/E13"]},"payload_sha256_short12":"af9dc41225cf","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C06/E04","source_cell":[538,538,"9079e9b3a4ac"],"edge_definition":[447,447,"d5fbead196d3"],"direction":["tmpde_cdate","looked_private_create_time"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[80,80,"6846c3532f58"],"window_five":[38,1,0,3,"6846c3532f58"]}],"case":"C06","edge":"E04","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"cdate","slot_relative":16,"byte_width":2},"destination":{"object":null,"field":"create_time","slot_relative":null,"byte_width":2},"ordered":["E01","cdate"],"visited":[{"key":"E01","value":null}],"consumed_actual":[],"unvisited":["cdate"],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::cdate","first_stop":{"at":"E01","cause":"BUILD_INODE_ERROR"},"byte_position":16,"little_endian_bytes":null,"output":null,"events":[],"type":"u16","downstream":["C06/E12"]},"payload_sha256_short12":"afcf64cfbb11","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C06/E05","source_cell":[539,539,"837ee935f646"],"edge_definition":[448,448,"c8893328c448"],"direction":["tmpde_time","looked_private_write_date"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[81,81,"c64ac6823af3"],"window_five":[36,1,0,3,"c64ac6823af3"]}],"case":"C06","edge":"E05","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"time","slot_relative":22,"byte_width":2},"destination":{"object":null,"field":"write_date","slot_relative":null,"byte_width":2},"ordered":["E01","time"],"visited":[{"key":"E01","value":null}],"consumed_actual":[],"unvisited":["time"],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::time","first_stop":{"at":"E01","cause":"BUILD_INODE_ERROR"},"byte_position":22,"little_endian_bytes":null,"output":null,"events":[],"type":"u16","downstream":["C06/E11"]},"payload_sha256_short12":"abd364e365fd","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C06/E06","source_cell":[540,540,"1a77ad985814"],"edge_definition":[449,449,"7c1966f1bdcb"],"direction":["tmpde_date","looked_private_write_time"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[82,82,"664c73eae8fe"],"window_five":[36,1,0,3,"664c73eae8fe"]}],"case":"C06","edge":"E06","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"date","slot_relative":24,"byte_width":2},"destination":{"object":null,"field":"write_time","slot_relative":null,"byte_width":2},"ordered":["E01","date"],"visited":[{"key":"E01","value":null}],"consumed_actual":[],"unvisited":["date"],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::date","first_stop":{"at":"E01","cause":"BUILD_INODE_ERROR"},"byte_position":24,"little_endian_bytes":null,"output":null,"events":[],"type":"u16","downstream":["C06/E10"]},"payload_sha256_short12":"32eb6cb2f4bf","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C06/E07","source_cell":[541,541,"4a1a0f3ac3f8"],"edge_definition":[450,450,"c8592b9051a8"],"direction":["tmpde_adate","looked_private_access_date"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[83,83,"fa26d1eb8c4d"],"window_five":[38,1,0,3,"fa26d1eb8c4d"]}],"case":"C06","edge":"E07","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"adate","slot_relative":18,"byte_width":2},"destination":{"object":null,"field":"access_date","slot_relative":null,"byte_width":2},"ordered":["E01","adate"],"visited":[{"key":"E01","value":null}],"consumed_actual":[],"unvisited":["adate"],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::adate","first_stop":{"at":"E01","cause":"BUILD_INODE_ERROR"},"byte_position":18,"little_endian_bytes":null,"output":null,"events":[],"type":"u16","downstream":["C06/E14"]},"payload_sha256_short12":"8ea60086fbd8","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C06/E08","source_cell":[542,542,"c61de5edda7c"],"edge_definition":[451,451,"46d5f847ccb5"],"direction":["trimmed_name_and_allocation","short_slot"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[49,53,"f1e788f07620"],"window_five":[127,5,0,6,"f1e788f07620"]},{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[149,180,"f68f61b44c4a"],"window_five":[826,32,0,41,"f68f61b44c4a"]},{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[206,214,"2cfc17d393a0"],"window_five":[268,9,0,9,"2cfc17d393a0"]}],"case":"C06","edge":"E08","typed_payload":{"source":{"object":"VFat input name","field":"qname and slots allocation","slot_relative":null,"byte_width":null},"destination":{"object":"SLOT_BUFFER","field":"short slot index, total slots","slot_relative":null,"byte_width":null},"ordered":["name_and_trim_length","allocation","shortname_and_walk"],"visited":[{"key":"name_and_trim_length","value":{"ascii_name":"file","trimmed_length":4}},{"key":"allocation","value":"Y"},{"key":"shortname_and_walk","value":{"shortname_ret":0,"long_slots":1,"advances":1}}],"consumed_actual":[{"key":"name_and_trim_length","value":{"ascii_name":"file","trimmed_length":4}},{"key":"allocation","value":"Y"},{"key":"shortname_and_walk","value":{"shortname_ret":0,"long_slots":1,"advances":1}}],"unvisited":[],"selected_rhs_origin":null,"first_stop":null,"byte_position":null,"little_endian_bytes":null,"output":[1,2],"events":[{"kind":"MODEL_RESULT","coordinate":"C06/E08/short_slot","value":[1,2],"type":"tuple<int,int>"}],"type":"tuple<int,int>","downstream":["C06/E09","C06/E10","C06/E11","C06/E12","C06/E13","C06/E14"]},"payload_sha256_short12":"16cfe8c66493","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C06/E09","source_cell":[543,543,"3ac70d5eb5e8"],"edge_definition":[452,452,"70857abe2bd9"],"direction":["parent_private_create_time_cs","new_short_ctime_cs"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[184,184,"5b52cf80bddc"],"window_five":[40,1,0,2,"5b52cf80bddc"]}],"case":"C06","edge":"E09","typed_payload":{"source":{"object":null,"field":"create_time_cs","slot_relative":null,"byte_width":1},"destination":{"object":"SLOT_BUFFER","field":"ctime_cs","slot_relative":13,"byte_width":1},"ordered":["E08","parent_source","create_time_cs"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"},{"key":"create_time_cs","value":null}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"}],"unvisited":[],"selected_rhs_origin":"E02","first_stop":{"at":"create_time_cs","cause":"BUILD_INODE_ERROR"},"byte_position":45,"little_endian_bytes":null,"output":null,"events":[],"type":"u8","downstream":[]},"payload_sha256_short12":"1e6029070abc","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C06/E10","source_cell":[544,544,"df85a243f644"],"edge_definition":[453,453,"0bb73a82ccc1"],"direction":["parent_private_write_time","new_short_time"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[185,185,"061e9498367d"],"window_five":[33,1,0,3,"061e9498367d"]}],"case":"C06","edge":"E10","typed_payload":{"source":{"object":null,"field":"write_time","slot_relative":null,"byte_width":2},"destination":{"object":"SLOT_BUFFER","field":"time","slot_relative":22,"byte_width":2},"ordered":["E08","parent_source","write_time"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"},{"key":"write_time","value":null}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"}],"unvisited":[],"selected_rhs_origin":"E06","first_stop":{"at":"write_time","cause":"BUILD_INODE_ERROR"},"byte_position":54,"little_endian_bytes":null,"output":null,"events":[],"type":"u16","downstream":[]},"payload_sha256_short12":"818e20465981","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C06/E11","source_cell":[545,545,"486c65f14dfa"],"edge_definition":[454,454,"2e702a68f9f4"],"direction":["parent_private_write_date","new_short_date"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[186,186,"e0ba1deded74"],"window_five":[33,1,0,3,"e0ba1deded74"]}],"case":"C06","edge":"E11","typed_payload":{"source":{"object":null,"field":"write_date","slot_relative":null,"byte_width":2},"destination":{"object":"SLOT_BUFFER","field":"date","slot_relative":24,"byte_width":2},"ordered":["E08","parent_source","write_date"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"},{"key":"write_date","value":null}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"}],"unvisited":[],"selected_rhs_origin":"E05","first_stop":{"at":"write_date","cause":"BUILD_INODE_ERROR"},"byte_position":56,"little_endian_bytes":null,"output":null,"events":[],"type":"u16","downstream":[]},"payload_sha256_short12":"a52d8a109326","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C06/E12","source_cell":[546,546,"68c19090de56"],"edge_definition":[455,455,"100a5a237e0d"],"direction":["parent_private_create_time","new_short_ctime"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[187,187,"8338e294aac6"],"window_five":[35,1,0,3,"8338e294aac6"]}],"case":"C06","edge":"E12","typed_payload":{"source":{"object":null,"field":"create_time","slot_relative":null,"byte_width":2},"destination":{"object":"SLOT_BUFFER","field":"ctime","slot_relative":14,"byte_width":2},"ordered":["E08","parent_source","create_time"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"},{"key":"create_time","value":null}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"}],"unvisited":[],"selected_rhs_origin":"E04","first_stop":{"at":"create_time","cause":"BUILD_INODE_ERROR"},"byte_position":46,"little_endian_bytes":null,"output":null,"events":[],"type":"u16","downstream":[]},"payload_sha256_short12":"1db7c65923aa","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C06/E13","source_cell":[547,547,"ae034e7ae800"],"edge_definition":[456,456,"e47357058e37"],"direction":["parent_private_create_date","new_short_cdate"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[188,188,"21d82491e8f4"],"window_five":[35,1,0,3,"21d82491e8f4"]}],"case":"C06","edge":"E13","typed_payload":{"source":{"object":null,"field":"create_date","slot_relative":null,"byte_width":2},"destination":{"object":"SLOT_BUFFER","field":"cdate","slot_relative":16,"byte_width":2},"ordered":["E08","parent_source","create_date"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"},{"key":"create_date","value":null}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"}],"unvisited":[],"selected_rhs_origin":"E03","first_stop":{"at":"create_date","cause":"BUILD_INODE_ERROR"},"byte_position":48,"little_endian_bytes":null,"output":null,"events":[],"type":"u16","downstream":[]},"payload_sha256_short12":"dad73554d6c7","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C06/E14","source_cell":[548,548,"808f967e1673"],"edge_definition":[457,457,"b62c8da001a7"],"direction":["parent_private_access_date","new_short_adate"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[189,189,"b9e4c060a3d2"],"window_five":[35,1,0,3,"b9e4c060a3d2"]}],"case":"C06","edge":"E14","typed_payload":{"source":{"object":null,"field":"access_date","slot_relative":null,"byte_width":2},"destination":{"object":"SLOT_BUFFER","field":"adate","slot_relative":18,"byte_width":2},"ordered":["E08","parent_source","access_date"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"},{"key":"access_date","value":null}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"}],"unvisited":[],"selected_rhs_origin":"E07","first_stop":{"at":"access_date","cause":"BUILD_INODE_ERROR"},"byte_position":50,"little_endian_bytes":null,"output":null,"events":[],"type":"u16","downstream":[]},"payload_sha256_short12":"d264a37e0c65","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C09/E01","source_cell":[580,580,"58e3a464c5ec"],"edge_definition":[444,444,"b67f5183dcd9"],"direction":["lookup_attempt","looked_inode"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[58,72,"66c5ab93a813"],"window_five":[394,15,0,19,"66c5ab93a813"]}],"case":"C09","edge":"E01","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"entry guard","slot_relative":null,"byte_width":null},"destination":{"object":"FAT32_lookup","field":"p and p->private_idx_info","slot_relative":null,"byte_width":null},"ordered":["entry","inode"],"visited":[{"key":"entry","value":"Y"},{"key":"inode","value":"Y"}],"consumed_actual":[{"key":"entry","value":"Y"},{"key":"inode","value":"Y"}],"unvisited":[],"selected_rhs_origin":null,"first_stop":null,"byte_position":null,"little_endian_bytes":null,"output":"LOOKED_INODE","events":[{"kind":"MODEL_RESULT","coordinate":"C09/E01/looked_inode","value":"LOOKED_INODE","type":"identity"}],"type":"identity","downstream":["C09/E02","C09/E03","C09/E04","C09/E05","C09/E06","C09/E07"]},"payload_sha256_short12":"55e3820ed7a4","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C09/E02","source_cell":[581,581,"18e7566a5283"],"edge_definition":[445,445,"f60a644ba902"],"direction":["tmpde_ctime_cs","looked_private_create_time_cs"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[78,78,"86c6ce22007a"],"window_five":[43,1,0,2,"86c6ce22007a"]}],"case":"C09","edge":"E02","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"ctime_cs","slot_relative":13,"byte_width":1},"destination":{"object":"LOOKED_INODE.private_idx_info","field":"create_time_cs","slot_relative":null,"byte_width":1},"ordered":["E01","ctime_cs"],"visited":[{"key":"E01","value":"LOOKED_INODE"},{"key":"ctime_cs","value":7}],"consumed_actual":[{"key":"E01","value":"LOOKED_INODE"},{"key":"ctime_cs","value":7}],"unvisited":[],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::ctime_cs","first_stop":null,"byte_position":13,"little_endian_bytes":[7],"output":7,"events":[{"kind":"MODEL_RESULT","coordinate":"C09/E02/looked_private_create_time_cs","value":7,"type":"u8"}],"type":"u8","downstream":["C09/E09"]},"payload_sha256_short12":"685e4c612e2f","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C09/E03","source_cell":[582,582,"ce4159af311e"],"edge_definition":[446,446,"8c56e43a56df"],"direction":["tmpde_ctime","looked_private_create_date"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[79,79,"0762bda4209b"],"window_five":[38,1,0,3,"0762bda4209b"]}],"case":"C09","edge":"E03","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"ctime","slot_relative":14,"byte_width":2},"destination":{"object":"LOOKED_INODE.private_idx_info","field":"create_date","slot_relative":null,"byte_width":2},"ordered":["E01","ctime"],"visited":[{"key":"E01","value":"LOOKED_INODE"},{"key":"ctime","value":4386}],"consumed_actual":[{"key":"E01","value":"LOOKED_INODE"},{"key":"ctime","value":4386}],"unvisited":[],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::ctime","first_stop":null,"byte_position":14,"little_endian_bytes":[34,17],"output":4386,"events":[{"kind":"MODEL_RESULT","coordinate":"C09/E03/looked_private_create_date","value":4386,"type":"u16"}],"type":"u16","downstream":["C09/E13"]},"payload_sha256_short12":"2f8382caac53","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C09/E04","source_cell":[583,583,"385b4f51e797"],"edge_definition":[447,447,"d5fbead196d3"],"direction":["tmpde_cdate","looked_private_create_time"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[80,80,"6846c3532f58"],"window_five":[38,1,0,3,"6846c3532f58"]}],"case":"C09","edge":"E04","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"cdate","slot_relative":16,"byte_width":2},"destination":{"object":"LOOKED_INODE.private_idx_info","field":"create_time","slot_relative":null,"byte_width":2},"ordered":["E01","cdate"],"visited":[{"key":"E01","value":"LOOKED_INODE"},{"key":"cdate","value":13124}],"consumed_actual":[{"key":"E01","value":"LOOKED_INODE"},{"key":"cdate","value":13124}],"unvisited":[],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::cdate","first_stop":null,"byte_position":16,"little_endian_bytes":[68,51],"output":13124,"events":[{"kind":"MODEL_RESULT","coordinate":"C09/E04/looked_private_create_time","value":13124,"type":"u16"}],"type":"u16","downstream":["C09/E12"]},"payload_sha256_short12":"d29dcde36413","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C09/E05","source_cell":[584,584,"130c6e9e4be3"],"edge_definition":[448,448,"c8893328c448"],"direction":["tmpde_time","looked_private_write_date"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[81,81,"c64ac6823af3"],"window_five":[36,1,0,3,"c64ac6823af3"]}],"case":"C09","edge":"E05","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"time","slot_relative":22,"byte_width":2},"destination":{"object":"LOOKED_INODE.private_idx_info","field":"write_date","slot_relative":null,"byte_width":2},"ordered":["E01","time"],"visited":[{"key":"E01","value":"LOOKED_INODE"},{"key":"time","value":21862}],"consumed_actual":[{"key":"E01","value":"LOOKED_INODE"},{"key":"time","value":21862}],"unvisited":[],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::time","first_stop":null,"byte_position":22,"little_endian_bytes":[102,85],"output":21862,"events":[{"kind":"MODEL_RESULT","coordinate":"C09/E05/looked_private_write_date","value":21862,"type":"u16"}],"type":"u16","downstream":["C09/E11"]},"payload_sha256_short12":"188946a2d0c1","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C09/E06","source_cell":[585,585,"aea4d242786b"],"edge_definition":[449,449,"7c1966f1bdcb"],"direction":["tmpde_date","looked_private_write_time"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[82,82,"664c73eae8fe"],"window_five":[36,1,0,3,"664c73eae8fe"]}],"case":"C09","edge":"E06","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"date","slot_relative":24,"byte_width":2},"destination":{"object":"LOOKED_INODE.private_idx_info","field":"write_time","slot_relative":null,"byte_width":2},"ordered":["E01","date"],"visited":[{"key":"E01","value":"LOOKED_INODE"},{"key":"date","value":30600}],"consumed_actual":[{"key":"E01","value":"LOOKED_INODE"},{"key":"date","value":30600}],"unvisited":[],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::date","first_stop":null,"byte_position":24,"little_endian_bytes":[136,119],"output":30600,"events":[{"kind":"MODEL_RESULT","coordinate":"C09/E06/looked_private_write_time","value":30600,"type":"u16"}],"type":"u16","downstream":["C09/E10"]},"payload_sha256_short12":"8773661bef86","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C09/E07","source_cell":[586,586,"94114327a078"],"edge_definition":[450,450,"c8592b9051a8"],"direction":["tmpde_adate","looked_private_access_date"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[83,83,"fa26d1eb8c4d"],"window_five":[38,1,0,3,"fa26d1eb8c4d"]}],"case":"C09","edge":"E07","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"adate","slot_relative":18,"byte_width":2},"destination":{"object":"LOOKED_INODE.private_idx_info","field":"access_date","slot_relative":null,"byte_width":2},"ordered":["E01","adate"],"visited":[{"key":"E01","value":"LOOKED_INODE"},{"key":"adate","value":39338}],"consumed_actual":[{"key":"E01","value":"LOOKED_INODE"},{"key":"adate","value":39338}],"unvisited":[],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::adate","first_stop":null,"byte_position":18,"little_endian_bytes":[170,153],"output":39338,"events":[{"kind":"MODEL_RESULT","coordinate":"C09/E07/looked_private_access_date","value":39338,"type":"u16"}],"type":"u16","downstream":["C09/E14"]},"payload_sha256_short12":"ec26e2fa3618","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C09/E08","source_cell":[587,587,"b10e6d5b7cc4"],"edge_definition":[451,451,"46d5f847ccb5"],"direction":["trimmed_name_and_allocation","short_slot"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[49,53,"f1e788f07620"],"window_five":[127,5,0,6,"f1e788f07620"]},{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[149,180,"f68f61b44c4a"],"window_five":[826,32,0,41,"f68f61b44c4a"]},{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[206,214,"2cfc17d393a0"],"window_five":[268,9,0,9,"2cfc17d393a0"]}],"case":"C09","edge":"E08","typed_payload":{"source":{"object":"VFat input name","field":"qname and slots allocation","slot_relative":null,"byte_width":null},"destination":{"object":"SLOT_BUFFER","field":"short slot index, total slots","slot_relative":null,"byte_width":null},"ordered":["name_and_trim_length","allocation","shortname_and_walk"],"visited":[{"key":"name_and_trim_length","value":{"ascii_name":"ROOT.","trimmed_length":4}},{"key":"allocation","value":"Y"},{"key":"shortname_and_walk","value":{"shortname_ret":0,"long_slots":1,"advances":1}}],"consumed_actual":[{"key":"name_and_trim_length","value":{"ascii_name":"ROOT.","trimmed_length":4}},{"key":"allocation","value":"Y"},{"key":"shortname_and_walk","value":{"shortname_ret":0,"long_slots":1,"advances":1}}],"unvisited":[],"selected_rhs_origin":null,"first_stop":null,"byte_position":null,"little_endian_bytes":null,"output":[1,2],"events":[{"kind":"MODEL_RESULT","coordinate":"C09/E08/short_slot","value":[1,2],"type":"tuple<int,int>"}],"type":"tuple<int,int>","downstream":["C09/E09","C09/E10","C09/E11","C09/E12","C09/E13","C09/E14"]},"payload_sha256_short12":"850aae2a7464","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C09/E09","source_cell":[588,588,"34db6d3a91c5"],"edge_definition":[452,452,"70857abe2bd9"],"direction":["parent_private_create_time_cs","new_short_ctime_cs"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[184,184,"5b52cf80bddc"],"window_five":[40,1,0,2,"5b52cf80bddc"]}],"case":"C09","edge":"E09","typed_payload":{"source":{"object":"ROOT_D_INODE.private_idx_info","field":"create_time_cs","slot_relative":null,"byte_width":1},"destination":{"object":"SLOT_BUFFER","field":"ctime_cs","slot_relative":13,"byte_width":1},"ordered":["E08","parent_source","create_time_cs"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"R"},{"key":"create_time_cs","value":null}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"R"}],"unvisited":[],"selected_rhs_origin":"R::create_time_cs","first_stop":{"at":"create_time_cs","cause":"ROOT_LOCAL_ASSIGNMENT_NOT_IN_VIEW"},"byte_position":45,"little_endian_bytes":null,"output":null,"events":[],"type":"u8","downstream":[]},"payload_sha256_short12":"33acbd92ca56","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C09/E10","source_cell":[589,589,"637296604821"],"edge_definition":[453,453,"0bb73a82ccc1"],"direction":["parent_private_write_time","new_short_time"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[185,185,"061e9498367d"],"window_five":[33,1,0,3,"061e9498367d"]}],"case":"C09","edge":"E10","typed_payload":{"source":{"object":"ROOT_D_INODE.private_idx_info","field":"write_time","slot_relative":null,"byte_width":2},"destination":{"object":"SLOT_BUFFER","field":"time","slot_relative":22,"byte_width":2},"ordered":["E08","parent_source","write_time"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"R"},{"key":"write_time","value":0}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"R"},{"key":"write_time","value":0}],"unvisited":[],"selected_rhs_origin":"R::write_time","first_stop":null,"byte_position":54,"little_endian_bytes":[0,0],"output":0,"events":[{"kind":"MODEL_RESULT","coordinate":"C09/E10/new_short_time","value":0,"type":"u16"}],"type":"u16","downstream":[]},"payload_sha256_short12":"7df3964b0eed","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C09/E11","source_cell":[590,590,"8155304bbe22"],"edge_definition":[454,454,"2e702a68f9f4"],"direction":["parent_private_write_date","new_short_date"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[186,186,"e0ba1deded74"],"window_five":[33,1,0,3,"e0ba1deded74"]}],"case":"C09","edge":"E11","typed_payload":{"source":{"object":"ROOT_D_INODE.private_idx_info","field":"write_date","slot_relative":null,"byte_width":2},"destination":{"object":"SLOT_BUFFER","field":"date","slot_relative":24,"byte_width":2},"ordered":["E08","parent_source","write_date"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"R"},{"key":"write_date","value":0}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"R"},{"key":"write_date","value":0}],"unvisited":[],"selected_rhs_origin":"R::write_date","first_stop":null,"byte_position":56,"little_endian_bytes":[0,0],"output":0,"events":[{"kind":"MODEL_RESULT","coordinate":"C09/E11/new_short_date","value":0,"type":"u16"}],"type":"u16","downstream":[]},"payload_sha256_short12":"2bb0d9f7caeb","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C09/E12","source_cell":[591,591,"9d8f29fe423e"],"edge_definition":[455,455,"100a5a237e0d"],"direction":["parent_private_create_time","new_short_ctime"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[187,187,"8338e294aac6"],"window_five":[35,1,0,3,"8338e294aac6"]}],"case":"C09","edge":"E12","typed_payload":{"source":{"object":"ROOT_D_INODE.private_idx_info","field":"create_time","slot_relative":null,"byte_width":2},"destination":{"object":"SLOT_BUFFER","field":"ctime","slot_relative":14,"byte_width":2},"ordered":["E08","parent_source","create_time"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"R"},{"key":"create_time","value":0}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"R"},{"key":"create_time","value":0}],"unvisited":[],"selected_rhs_origin":"R::create_time","first_stop":null,"byte_position":46,"little_endian_bytes":[0,0],"output":0,"events":[{"kind":"MODEL_RESULT","coordinate":"C09/E12/new_short_ctime","value":0,"type":"u16"}],"type":"u16","downstream":[]},"payload_sha256_short12":"351d04b6ac5f","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C09/E13","source_cell":[592,592,"bbd4cd61c2c2"],"edge_definition":[456,456,"e47357058e37"],"direction":["parent_private_create_date","new_short_cdate"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[188,188,"21d82491e8f4"],"window_five":[35,1,0,3,"21d82491e8f4"]}],"case":"C09","edge":"E13","typed_payload":{"source":{"object":"ROOT_D_INODE.private_idx_info","field":"create_date","slot_relative":null,"byte_width":2},"destination":{"object":"SLOT_BUFFER","field":"cdate","slot_relative":16,"byte_width":2},"ordered":["E08","parent_source","create_date"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"R"},{"key":"create_date","value":0}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"R"},{"key":"create_date","value":0}],"unvisited":[],"selected_rhs_origin":"R::create_date","first_stop":null,"byte_position":48,"little_endian_bytes":[0,0],"output":0,"events":[{"kind":"MODEL_RESULT","coordinate":"C09/E13/new_short_cdate","value":0,"type":"u16"}],"type":"u16","downstream":[]},"payload_sha256_short12":"c0d591e45ebc","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C09/E14","source_cell":[593,593,"7d75624aaa33"],"edge_definition":[457,457,"b62c8da001a7"],"direction":["parent_private_access_date","new_short_adate"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[189,189,"b9e4c060a3d2"],"window_five":[35,1,0,3,"b9e4c060a3d2"]}],"case":"C09","edge":"E14","typed_payload":{"source":{"object":"ROOT_D_INODE.private_idx_info","field":"access_date","slot_relative":null,"byte_width":2},"destination":{"object":"SLOT_BUFFER","field":"adate","slot_relative":18,"byte_width":2},"ordered":["E08","parent_source","access_date"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"R"},{"key":"access_date","value":null}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"R"}],"unvisited":[],"selected_rhs_origin":"R::access_date","first_stop":{"at":"access_date","cause":"ROOT_LOCAL_ASSIGNMENT_NOT_IN_VIEW"},"byte_position":50,"little_endian_bytes":null,"output":null,"events":[],"type":"u16","downstream":[]},"payload_sha256_short12":"e58918f31bbc","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C10/E01","source_cell":[595,595,"b4de1d23050f"],"edge_definition":[444,444,"b67f5183dcd9"],"direction":["lookup_attempt","looked_inode"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[58,72,"66c5ab93a813"],"window_five":[394,15,0,19,"66c5ab93a813"]}],"case":"C10","edge":"E01","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"entry guard","slot_relative":null,"byte_width":null},"destination":{"object":"FAT32_lookup","field":"p and p->private_idx_info","slot_relative":null,"byte_width":null},"ordered":["entry","inode"],"visited":[{"key":"entry","value":"Y"},{"key":"inode","value":"Y"}],"consumed_actual":[{"key":"entry","value":"Y"},{"key":"inode","value":"Y"}],"unvisited":[],"selected_rhs_origin":null,"first_stop":null,"byte_position":null,"little_endian_bytes":null,"output":"LOOKED_INODE","events":[{"kind":"MODEL_RESULT","coordinate":"C10/E01/looked_inode","value":"LOOKED_INODE","type":"identity"}],"type":"identity","downstream":["C10/E02","C10/E03","C10/E04","C10/E05","C10/E06","C10/E07"]},"payload_sha256_short12":"9d297308f721","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C10/E02","source_cell":[596,596,"73e639e15207"],"edge_definition":[445,445,"f60a644ba902"],"direction":["tmpde_ctime_cs","looked_private_create_time_cs"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[78,78,"86c6ce22007a"],"window_five":[43,1,0,2,"86c6ce22007a"]}],"case":"C10","edge":"E02","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"ctime_cs","slot_relative":13,"byte_width":1},"destination":{"object":"LOOKED_INODE.private_idx_info","field":"create_time_cs","slot_relative":null,"byte_width":1},"ordered":["E01","ctime_cs"],"visited":[{"key":"E01","value":"LOOKED_INODE"},{"key":"ctime_cs","value":null}],"consumed_actual":[{"key":"E01","value":"LOOKED_INODE"}],"unvisited":[],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::ctime_cs","first_stop":{"at":"ctime_cs","cause":"RAW_FIELD_WITNESS_MISSING"},"byte_position":13,"little_endian_bytes":null,"output":null,"events":[],"type":"u8","downstream":["C10/E09"]},"payload_sha256_short12":"56f111065581","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C10/E03","source_cell":[597,597,"0da71babfa78"],"edge_definition":[446,446,"8c56e43a56df"],"direction":["tmpde_ctime","looked_private_create_date"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[79,79,"0762bda4209b"],"window_five":[38,1,0,3,"0762bda4209b"]}],"case":"C10","edge":"E03","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"ctime","slot_relative":14,"byte_width":2},"destination":{"object":"LOOKED_INODE.private_idx_info","field":"create_date","slot_relative":null,"byte_width":2},"ordered":["E01","ctime"],"visited":[{"key":"E01","value":"LOOKED_INODE"},{"key":"ctime","value":0}],"consumed_actual":[{"key":"E01","value":"LOOKED_INODE"},{"key":"ctime","value":0}],"unvisited":[],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::ctime","first_stop":null,"byte_position":14,"little_endian_bytes":[0,0],"output":0,"events":[{"kind":"MODEL_RESULT","coordinate":"C10/E03/looked_private_create_date","value":0,"type":"u16"}],"type":"u16","downstream":["C10/E13"]},"payload_sha256_short12":"e86dd6975c32","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C10/E04","source_cell":[598,598,"790b2bb14500"],"edge_definition":[447,447,"d5fbead196d3"],"direction":["tmpde_cdate","looked_private_create_time"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[80,80,"6846c3532f58"],"window_five":[38,1,0,3,"6846c3532f58"]}],"case":"C10","edge":"E04","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"cdate","slot_relative":16,"byte_width":2},"destination":{"object":"LOOKED_INODE.private_idx_info","field":"create_time","slot_relative":null,"byte_width":2},"ordered":["E01","cdate"],"visited":[{"key":"E01","value":"LOOKED_INODE"},{"key":"cdate","value":null}],"consumed_actual":[{"key":"E01","value":"LOOKED_INODE"}],"unvisited":[],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::cdate","first_stop":{"at":"cdate","cause":"RAW_FIELD_WITNESS_MISSING"},"byte_position":16,"little_endian_bytes":null,"output":null,"events":[],"type":"u16","downstream":["C10/E12"]},"payload_sha256_short12":"168eac2cd573","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C10/E05","source_cell":[599,599,"dc379c216d18"],"edge_definition":[448,448,"c8893328c448"],"direction":["tmpde_time","looked_private_write_date"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[81,81,"c64ac6823af3"],"window_five":[36,1,0,3,"c64ac6823af3"]}],"case":"C10","edge":"E05","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"time","slot_relative":22,"byte_width":2},"destination":{"object":"LOOKED_INODE.private_idx_info","field":"write_date","slot_relative":null,"byte_width":2},"ordered":["E01","time"],"visited":[{"key":"E01","value":"LOOKED_INODE"},{"key":"time","value":256}],"consumed_actual":[{"key":"E01","value":"LOOKED_INODE"},{"key":"time","value":256}],"unvisited":[],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::time","first_stop":null,"byte_position":22,"little_endian_bytes":[0,1],"output":256,"events":[{"kind":"MODEL_RESULT","coordinate":"C10/E05/looked_private_write_date","value":256,"type":"u16"}],"type":"u16","downstream":["C10/E11"]},"payload_sha256_short12":"733bc3c5aefb","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C10/E06","source_cell":[600,600,"3c634981dc42"],"edge_definition":[449,449,"7c1966f1bdcb"],"direction":["tmpde_date","looked_private_write_time"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[82,82,"664c73eae8fe"],"window_five":[36,1,0,3,"664c73eae8fe"]}],"case":"C10","edge":"E06","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"date","slot_relative":24,"byte_width":2},"destination":{"object":"LOOKED_INODE.private_idx_info","field":"write_time","slot_relative":null,"byte_width":2},"ordered":["E01","date"],"visited":[{"key":"E01","value":"LOOKED_INODE"},{"key":"date","value":null}],"consumed_actual":[{"key":"E01","value":"LOOKED_INODE"}],"unvisited":[],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::date","first_stop":{"at":"date","cause":"RAW_FIELD_WITNESS_MISSING"},"byte_position":24,"little_endian_bytes":null,"output":null,"events":[],"type":"u16","downstream":["C10/E10"]},"payload_sha256_short12":"6a13552e2291","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C10/E07","source_cell":[601,601,"ef4634b67955"],"edge_definition":[450,450,"c8592b9051a8"],"direction":["tmpde_adate","looked_private_access_date"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[83,83,"fa26d1eb8c4d"],"window_five":[38,1,0,3,"fa26d1eb8c4d"]}],"case":"C10","edge":"E07","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"adate","slot_relative":18,"byte_width":2},"destination":{"object":"LOOKED_INODE.private_idx_info","field":"access_date","slot_relative":null,"byte_width":2},"ordered":["E01","adate"],"visited":[{"key":"E01","value":"LOOKED_INODE"},{"key":"adate","value":0}],"consumed_actual":[{"key":"E01","value":"LOOKED_INODE"},{"key":"adate","value":0}],"unvisited":[],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::adate","first_stop":null,"byte_position":18,"little_endian_bytes":[0,0],"output":0,"events":[{"kind":"MODEL_RESULT","coordinate":"C10/E07/looked_private_access_date","value":0,"type":"u16"}],"type":"u16","downstream":["C10/E14"]},"payload_sha256_short12":"756b9b2c17c5","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C10/E08","source_cell":[602,602,"b0d416a680cd"],"edge_definition":[451,451,"46d5f847ccb5"],"direction":["trimmed_name_and_allocation","short_slot"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[49,53,"f1e788f07620"],"window_five":[127,5,0,6,"f1e788f07620"]},{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[149,180,"f68f61b44c4a"],"window_five":[826,32,0,41,"f68f61b44c4a"]},{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[206,214,"2cfc17d393a0"],"window_five":[268,9,0,9,"2cfc17d393a0"]}],"case":"C10","edge":"E08","typed_payload":{"source":{"object":"VFat input name","field":"qname and slots allocation","slot_relative":null,"byte_width":null},"destination":{"object":"SLOT_BUFFER","field":"short slot index, total slots","slot_relative":null,"byte_width":null},"ordered":["name_and_trim_length","allocation","shortname_and_walk"],"visited":[{"key":"name_and_trim_length","value":{"ascii_name":"m.","trimmed_length":1}},{"key":"allocation","value":"Y"},{"key":"shortname_and_walk","value":{"shortname_ret":0,"long_slots":1,"advances":1}}],"consumed_actual":[{"key":"name_and_trim_length","value":{"ascii_name":"m.","trimmed_length":1}},{"key":"allocation","value":"Y"},{"key":"shortname_and_walk","value":{"shortname_ret":0,"long_slots":1,"advances":1}}],"unvisited":[],"selected_rhs_origin":null,"first_stop":null,"byte_position":null,"little_endian_bytes":null,"output":[1,2],"events":[{"kind":"MODEL_RESULT","coordinate":"C10/E08/short_slot","value":[1,2],"type":"tuple<int,int>"}],"type":"tuple<int,int>","downstream":["C10/E09","C10/E10","C10/E11","C10/E12","C10/E13","C10/E14"]},"payload_sha256_short12":"aa510196649f","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C10/E09","source_cell":[603,603,"7efc7cf147f1"],"edge_definition":[452,452,"70857abe2bd9"],"direction":["parent_private_create_time_cs","new_short_ctime_cs"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[184,184,"5b52cf80bddc"],"window_five":[40,1,0,2,"5b52cf80bddc"]}],"case":"C10","edge":"E09","typed_payload":{"source":{"object":"LOOKED_INODE.private_idx_info","field":"create_time_cs","slot_relative":null,"byte_width":1},"destination":{"object":"SLOT_BUFFER","field":"ctime_cs","slot_relative":13,"byte_width":1},"ordered":["E08","parent_source","create_time_cs"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"},{"key":"create_time_cs","value":null}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"}],"unvisited":[],"selected_rhs_origin":"E02","first_stop":{"at":"create_time_cs","cause":"RAW_FIELD_WITNESS_MISSING"},"byte_position":45,"little_endian_bytes":null,"output":null,"events":[],"type":"u8","downstream":[]},"payload_sha256_short12":"36107f9029fa","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C10/E10","source_cell":[604,604,"ce8c614b5dee"],"edge_definition":[453,453,"0bb73a82ccc1"],"direction":["parent_private_write_time","new_short_time"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[185,185,"061e9498367d"],"window_five":[33,1,0,3,"061e9498367d"]}],"case":"C10","edge":"E10","typed_payload":{"source":{"object":"LOOKED_INODE.private_idx_info","field":"write_time","slot_relative":null,"byte_width":2},"destination":{"object":"SLOT_BUFFER","field":"time","slot_relative":22,"byte_width":2},"ordered":["E08","parent_source","write_time"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"},{"key":"write_time","value":null}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"}],"unvisited":[],"selected_rhs_origin":"E06","first_stop":{"at":"write_time","cause":"RAW_FIELD_WITNESS_MISSING"},"byte_position":54,"little_endian_bytes":null,"output":null,"events":[],"type":"u16","downstream":[]},"payload_sha256_short12":"b8a857116b9c","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C10/E11","source_cell":[605,605,"959531911798"],"edge_definition":[454,454,"2e702a68f9f4"],"direction":["parent_private_write_date","new_short_date"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[186,186,"e0ba1deded74"],"window_five":[33,1,0,3,"e0ba1deded74"]}],"case":"C10","edge":"E11","typed_payload":{"source":{"object":"LOOKED_INODE.private_idx_info","field":"write_date","slot_relative":null,"byte_width":2},"destination":{"object":"SLOT_BUFFER","field":"date","slot_relative":24,"byte_width":2},"ordered":["E08","parent_source","write_date"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"},{"key":"write_date","value":256}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"},{"key":"write_date","value":256}],"unvisited":[],"selected_rhs_origin":"E05","first_stop":null,"byte_position":56,"little_endian_bytes":[0,1],"output":256,"events":[{"kind":"MODEL_RESULT","coordinate":"C10/E11/new_short_date","value":256,"type":"u16"}],"type":"u16","downstream":[]},"payload_sha256_short12":"32d7483e0332","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C10/E12","source_cell":[606,606,"9b50ed1e2bdf"],"edge_definition":[455,455,"100a5a237e0d"],"direction":["parent_private_create_time","new_short_ctime"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[187,187,"8338e294aac6"],"window_five":[35,1,0,3,"8338e294aac6"]}],"case":"C10","edge":"E12","typed_payload":{"source":{"object":"LOOKED_INODE.private_idx_info","field":"create_time","slot_relative":null,"byte_width":2},"destination":{"object":"SLOT_BUFFER","field":"ctime","slot_relative":14,"byte_width":2},"ordered":["E08","parent_source","create_time"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"},{"key":"create_time","value":null}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"}],"unvisited":[],"selected_rhs_origin":"E04","first_stop":{"at":"create_time","cause":"RAW_FIELD_WITNESS_MISSING"},"byte_position":46,"little_endian_bytes":null,"output":null,"events":[],"type":"u16","downstream":[]},"payload_sha256_short12":"fc944c156f8e","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C10/E13","source_cell":[607,607,"7ded99a86dd8"],"edge_definition":[456,456,"e47357058e37"],"direction":["parent_private_create_date","new_short_cdate"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[188,188,"21d82491e8f4"],"window_five":[35,1,0,3,"21d82491e8f4"]}],"case":"C10","edge":"E13","typed_payload":{"source":{"object":"LOOKED_INODE.private_idx_info","field":"create_date","slot_relative":null,"byte_width":2},"destination":{"object":"SLOT_BUFFER","field":"cdate","slot_relative":16,"byte_width":2},"ordered":["E08","parent_source","create_date"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"},{"key":"create_date","value":0}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"},{"key":"create_date","value":0}],"unvisited":[],"selected_rhs_origin":"E03","first_stop":null,"byte_position":48,"little_endian_bytes":[0,0],"output":0,"events":[{"kind":"MODEL_RESULT","coordinate":"C10/E13/new_short_cdate","value":0,"type":"u16"}],"type":"u16","downstream":[]},"payload_sha256_short12":"67d36fc9cb07","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C10/E14","source_cell":[608,608,"571e3e0b3cce"],"edge_definition":[457,457,"b62c8da001a7"],"direction":["parent_private_access_date","new_short_adate"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[189,189,"b9e4c060a3d2"],"window_five":[35,1,0,3,"b9e4c060a3d2"]}],"case":"C10","edge":"E14","typed_payload":{"source":{"object":"LOOKED_INODE.private_idx_info","field":"access_date","slot_relative":null,"byte_width":2},"destination":{"object":"SLOT_BUFFER","field":"adate","slot_relative":18,"byte_width":2},"ordered":["E08","parent_source","access_date"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"},{"key":"access_date","value":0}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"},{"key":"access_date","value":0}],"unvisited":[],"selected_rhs_origin":"E07","first_stop":null,"byte_position":50,"little_endian_bytes":[0,0],"output":0,"events":[{"kind":"MODEL_RESULT","coordinate":"C10/E14/new_short_adate","value":0,"type":"u16"}],"type":"u16","downstream":[]},"payload_sha256_short12":"5b95fe445f51","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E01 case_C03","source_cell":[449,449,"2881a3b3bfe6"],"edge_definition":[446,446,"62a07e6345f7"],"direction":["lookup_attempt","looked_inode"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[58,72,"66c5ab93a813"],"window_five":[394,15,0,19,"66c5ab93a813"]}],"case":"C03","edge":"E01","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"entry guard","slot_relative":null,"byte_width":null},"destination":{"object":"FAT32_lookup","field":"p and p->private_idx_info","slot_relative":null,"byte_width":null},"ordered":["entry","inode"],"visited":[{"key":"entry","value":"Y"},{"key":"inode","value":"Y"}],"consumed_actual":[{"key":"entry","value":"Y"},{"key":"inode","value":"Y"}],"unvisited":[],"selected_rhs_origin":null,"first_stop":null,"byte_position":null,"little_endian_bytes":null,"output":"LOOKED_INODE","events":[{"kind":"MODEL_RESULT","coordinate":"C03/E01/looked_inode","value":"LOOKED_INODE","type":"identity"}],"type":"identity","downstream":["C03/E02","C03/E03","C03/E04","C03/E05","C03/E06","C03/E07"]},"payload_sha256_short12":"7273e3834704","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E02 case_C03","source_cell":[466,466,"b4dfeab2c8c3"],"edge_definition":[463,463,"e41831e720d4"],"direction":["tmpde_ctime_cs","looked_private_create_time_cs"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[78,78,"86c6ce22007a"],"window_five":[43,1,0,2,"86c6ce22007a"]}],"case":"C03","edge":"E02","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"ctime_cs","slot_relative":13,"byte_width":1},"destination":{"object":"LOOKED_INODE.private_idx_info","field":"create_time_cs","slot_relative":null,"byte_width":1},"ordered":["E01","ctime_cs"],"visited":[{"key":"E01","value":"LOOKED_INODE"},{"key":"ctime_cs","value":7}],"consumed_actual":[{"key":"E01","value":"LOOKED_INODE"},{"key":"ctime_cs","value":7}],"unvisited":[],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::ctime_cs","first_stop":null,"byte_position":13,"little_endian_bytes":[7],"output":7,"events":[{"kind":"MODEL_RESULT","coordinate":"C03/E02/looked_private_create_time_cs","value":7,"type":"u8"}],"type":"u8","downstream":["C03/E09"]},"payload_sha256_short12":"30a6e6eb2416","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E03 case_C03","source_cell":[483,483,"aa458ad9f849"],"edge_definition":[480,480,"b806670b1a5e"],"direction":["tmpde_ctime","looked_private_create_date"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[79,79,"0762bda4209b"],"window_five":[38,1,0,3,"0762bda4209b"]}],"case":"C03","edge":"E03","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"ctime","slot_relative":14,"byte_width":2},"destination":{"object":"LOOKED_INODE.private_idx_info","field":"create_date","slot_relative":null,"byte_width":2},"ordered":["E01","ctime"],"visited":[{"key":"E01","value":"LOOKED_INODE"},{"key":"ctime","value":4386}],"consumed_actual":[{"key":"E01","value":"LOOKED_INODE"},{"key":"ctime","value":4386}],"unvisited":[],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::ctime","first_stop":null,"byte_position":14,"little_endian_bytes":[34,17],"output":4386,"events":[{"kind":"MODEL_RESULT","coordinate":"C03/E03/looked_private_create_date","value":4386,"type":"u16"}],"type":"u16","downstream":["C03/E13"]},"payload_sha256_short12":"41e8436c96e8","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E04 case_C03","source_cell":[500,500,"d803fc84ced5"],"edge_definition":[497,497,"935db1c01bab"],"direction":["tmpde_cdate","looked_private_create_time"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[80,80,"6846c3532f58"],"window_five":[38,1,0,3,"6846c3532f58"]}],"case":"C03","edge":"E04","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"cdate","slot_relative":16,"byte_width":2},"destination":{"object":"LOOKED_INODE.private_idx_info","field":"create_time","slot_relative":null,"byte_width":2},"ordered":["E01","cdate"],"visited":[{"key":"E01","value":"LOOKED_INODE"},{"key":"cdate","value":13124}],"consumed_actual":[{"key":"E01","value":"LOOKED_INODE"},{"key":"cdate","value":13124}],"unvisited":[],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::cdate","first_stop":null,"byte_position":16,"little_endian_bytes":[68,51],"output":13124,"events":[{"kind":"MODEL_RESULT","coordinate":"C03/E04/looked_private_create_time","value":13124,"type":"u16"}],"type":"u16","downstream":["C03/E12"]},"payload_sha256_short12":"f720fb02b101","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E05 case_C03","source_cell":[517,517,"49a366f92e51"],"edge_definition":[514,514,"7b5ef163627f"],"direction":["tmpde_time","looked_private_write_date"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[81,81,"c64ac6823af3"],"window_five":[36,1,0,3,"c64ac6823af3"]}],"case":"C03","edge":"E05","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"time","slot_relative":22,"byte_width":2},"destination":{"object":"LOOKED_INODE.private_idx_info","field":"write_date","slot_relative":null,"byte_width":2},"ordered":["E01","time"],"visited":[{"key":"E01","value":"LOOKED_INODE"},{"key":"time","value":21862}],"consumed_actual":[{"key":"E01","value":"LOOKED_INODE"},{"key":"time","value":21862}],"unvisited":[],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::time","first_stop":null,"byte_position":22,"little_endian_bytes":[102,85],"output":21862,"events":[{"kind":"MODEL_RESULT","coordinate":"C03/E05/looked_private_write_date","value":21862,"type":"u16"}],"type":"u16","downstream":["C03/E11"]},"payload_sha256_short12":"f99a117140ee","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E06 case_C03","source_cell":[534,534,"33302e8796eb"],"edge_definition":[531,531,"8fc7b21cbe8e"],"direction":["tmpde_date","looked_private_write_time"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[82,82,"664c73eae8fe"],"window_five":[36,1,0,3,"664c73eae8fe"]}],"case":"C03","edge":"E06","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"date","slot_relative":24,"byte_width":2},"destination":{"object":"LOOKED_INODE.private_idx_info","field":"write_time","slot_relative":null,"byte_width":2},"ordered":["E01","date"],"visited":[{"key":"E01","value":"LOOKED_INODE"},{"key":"date","value":30600}],"consumed_actual":[{"key":"E01","value":"LOOKED_INODE"},{"key":"date","value":30600}],"unvisited":[],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::date","first_stop":null,"byte_position":24,"little_endian_bytes":[136,119],"output":30600,"events":[{"kind":"MODEL_RESULT","coordinate":"C03/E06/looked_private_write_time","value":30600,"type":"u16"}],"type":"u16","downstream":["C03/E10"]},"payload_sha256_short12":"069ca0e3aac0","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E07 case_C03","source_cell":[551,551,"8b0f98bf2209"],"edge_definition":[548,548,"39f1321f096f"],"direction":["tmpde_adate","looked_private_access_date"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[83,83,"fa26d1eb8c4d"],"window_five":[38,1,0,3,"fa26d1eb8c4d"]}],"case":"C03","edge":"E07","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"adate","slot_relative":18,"byte_width":2},"destination":{"object":"LOOKED_INODE.private_idx_info","field":"access_date","slot_relative":null,"byte_width":2},"ordered":["E01","adate"],"visited":[{"key":"E01","value":"LOOKED_INODE"},{"key":"adate","value":39338}],"consumed_actual":[{"key":"E01","value":"LOOKED_INODE"},{"key":"adate","value":39338}],"unvisited":[],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::adate","first_stop":null,"byte_position":18,"little_endian_bytes":[170,153],"output":39338,"events":[{"kind":"MODEL_RESULT","coordinate":"C03/E07/looked_private_access_date","value":39338,"type":"u16"}],"type":"u16","downstream":["C03/E14"]},"payload_sha256_short12":"291321bd0d6c","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E08 case_C03","source_cell":[568,568,"ec774e67c128"],"edge_definition":[565,565,"b51dda08bcf3"],"direction":["trimmed_name_and_allocation","short_slot"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[49,53,"f1e788f07620"],"window_five":[127,5,0,6,"f1e788f07620"]},{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[149,180,"f68f61b44c4a"],"window_five":[826,32,0,41,"f68f61b44c4a"]},{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[206,214,"2cfc17d393a0"],"window_five":[268,9,0,9,"2cfc17d393a0"]}],"case":"C03","edge":"E08","typed_payload":{"source":{"object":"VFat input name","field":"qname and slots allocation","slot_relative":null,"byte_width":null},"destination":{"object":"SLOT_BUFFER","field":"short slot index, total slots","slot_relative":null,"byte_width":null},"ordered":["name_and_trim_length","allocation","shortname_and_walk"],"visited":[{"key":"name_and_trim_length","value":{"ascii_name":"ABCDEFGHIJKLM.","trimmed_length":13}},{"key":"allocation","value":"Y"},{"key":"shortname_and_walk","value":{"shortname_ret":0,"long_slots":1,"advances":1}}],"consumed_actual":[{"key":"name_and_trim_length","value":{"ascii_name":"ABCDEFGHIJKLM.","trimmed_length":13}},{"key":"allocation","value":"Y"},{"key":"shortname_and_walk","value":{"shortname_ret":0,"long_slots":1,"advances":1}}],"unvisited":[],"selected_rhs_origin":null,"first_stop":null,"byte_position":null,"little_endian_bytes":null,"output":[1,2],"events":[{"kind":"MODEL_RESULT","coordinate":"C03/E08/short_slot","value":[1,2],"type":"tuple<int,int>"}],"type":"tuple<int,int>","downstream":["C03/E09","C03/E10","C03/E11","C03/E12","C03/E13","C03/E14"]},"payload_sha256_short12":"71331f6ff6f7","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E09 case_C03","source_cell":[585,585,"4ebd035c13fe"],"edge_definition":[582,582,"9d2565f66d44"],"direction":["parent_private_create_time_cs","new_short_ctime_cs"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[184,184,"5b52cf80bddc"],"window_five":[40,1,0,2,"5b52cf80bddc"]}],"case":"C03","edge":"E09","typed_payload":{"source":{"object":"OTHER_G.private_idx_info","field":"create_time_cs","slot_relative":null,"byte_width":1},"destination":{"object":"SLOT_BUFFER","field":"ctime_cs","slot_relative":13,"byte_width":1},"ordered":["E08","parent_source","create_time_cs"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"G"},{"key":"create_time_cs","value":88}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"G"},{"key":"create_time_cs","value":88}],"unvisited":[],"selected_rhs_origin":"G::create_time_cs","first_stop":null,"byte_position":45,"little_endian_bytes":[88],"output":88,"events":[{"kind":"MODEL_RESULT","coordinate":"C03/E09/new_short_ctime_cs","value":88,"type":"u8"}],"type":"u8","downstream":[]},"payload_sha256_short12":"f9c6efe7e4bb","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E10 case_C03","source_cell":[602,602,"64603805ca4c"],"edge_definition":[599,599,"394b956cf022"],"direction":["parent_private_write_time","new_short_time"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[185,185,"061e9498367d"],"window_five":[33,1,0,3,"061e9498367d"]}],"case":"C03","edge":"E10","typed_payload":{"source":{"object":"OTHER_G.private_idx_info","field":"write_time","slot_relative":null,"byte_width":2},"destination":{"object":"SLOT_BUFFER","field":"time","slot_relative":22,"byte_width":2},"ordered":["E08","parent_source","write_time"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"G"},{"key":"write_time","value":16452}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"G"},{"key":"write_time","value":16452}],"unvisited":[],"selected_rhs_origin":"G::write_time","first_stop":null,"byte_position":54,"little_endian_bytes":[68,64],"output":16452,"events":[{"kind":"MODEL_RESULT","coordinate":"C03/E10/new_short_time","value":16452,"type":"u16"}],"type":"u16","downstream":[]},"payload_sha256_short12":"df3e97745fda","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E11 case_C03","source_cell":[619,619,"448b57d07f5e"],"edge_definition":[616,616,"9f58b7783b70"],"direction":["parent_private_write_date","new_short_date"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[186,186,"e0ba1deded74"],"window_five":[33,1,0,3,"e0ba1deded74"]}],"case":"C03","edge":"E11","typed_payload":{"source":{"object":"OTHER_G.private_idx_info","field":"write_date","slot_relative":null,"byte_width":2},"destination":{"object":"SLOT_BUFFER","field":"date","slot_relative":24,"byte_width":2},"ordered":["E08","parent_source","write_date"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"G"},{"key":"write_date","value":12339}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"G"},{"key":"write_date","value":12339}],"unvisited":[],"selected_rhs_origin":"G::write_date","first_stop":null,"byte_position":56,"little_endian_bytes":[51,48],"output":12339,"events":[{"kind":"MODEL_RESULT","coordinate":"C03/E11/new_short_date","value":12339,"type":"u16"}],"type":"u16","downstream":[]},"payload_sha256_short12":"21bc83ea34c6","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E12 case_C03","source_cell":[636,636,"889ed3520b9a"],"edge_definition":[633,633,"2520cd73c136"],"direction":["parent_private_create_time","new_short_ctime"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[187,187,"8338e294aac6"],"window_five":[35,1,0,3,"8338e294aac6"]}],"case":"C03","edge":"E12","typed_payload":{"source":{"object":"OTHER_G.private_idx_info","field":"create_time","slot_relative":null,"byte_width":2},"destination":{"object":"SLOT_BUFFER","field":"ctime","slot_relative":14,"byte_width":2},"ordered":["E08","parent_source","create_time"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"G"},{"key":"create_time","value":8226}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"G"},{"key":"create_time","value":8226}],"unvisited":[],"selected_rhs_origin":"G::create_time","first_stop":null,"byte_position":46,"little_endian_bytes":[34,32],"output":8226,"events":[{"kind":"MODEL_RESULT","coordinate":"C03/E12/new_short_ctime","value":8226,"type":"u16"}],"type":"u16","downstream":[]},"payload_sha256_short12":"18af9b90965c","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E13 case_C03","source_cell":[653,653,"158b1e1a29da"],"edge_definition":[650,650,"88d7d813c948"],"direction":["parent_private_create_date","new_short_cdate"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[188,188,"21d82491e8f4"],"window_five":[35,1,0,3,"21d82491e8f4"]}],"case":"C03","edge":"E13","typed_payload":{"source":{"object":"OTHER_G.private_idx_info","field":"create_date","slot_relative":null,"byte_width":2},"destination":{"object":"SLOT_BUFFER","field":"cdate","slot_relative":16,"byte_width":2},"ordered":["E08","parent_source","create_date"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"G"},{"key":"create_date","value":4113}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"G"},{"key":"create_date","value":4113}],"unvisited":[],"selected_rhs_origin":"G::create_date","first_stop":null,"byte_position":48,"little_endian_bytes":[17,16],"output":4113,"events":[{"kind":"MODEL_RESULT","coordinate":"C03/E13/new_short_cdate","value":4113,"type":"u16"}],"type":"u16","downstream":[]},"payload_sha256_short12":"e4cce187d1ab","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E14 case_C03","source_cell":[670,670,"8b0414408c26"],"edge_definition":[667,667,"3717d9030a7c"],"direction":["parent_private_access_date","new_short_adate"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[189,189,"b9e4c060a3d2"],"window_five":[35,1,0,3,"b9e4c060a3d2"]}],"case":"C03","edge":"E14","typed_payload":{"source":{"object":"OTHER_G.private_idx_info","field":"access_date","slot_relative":null,"byte_width":2},"destination":{"object":"SLOT_BUFFER","field":"adate","slot_relative":18,"byte_width":2},"ordered":["E08","parent_source","access_date"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"G"},{"key":"access_date","value":20565}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"G"},{"key":"access_date","value":20565}],"unvisited":[],"selected_rhs_origin":"G::access_date","first_stop":null,"byte_position":50,"little_endian_bytes":[85,80],"output":20565,"events":[{"kind":"MODEL_RESULT","coordinate":"C03/E14/new_short_adate","value":20565,"type":"u16"}],"type":"u16","downstream":[]},"payload_sha256_short12":"88fe6aa2d8a9","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E01 case_C06","source_cell":[452,452,"580f035cf5ba"],"edge_definition":[446,446,"62a07e6345f7"],"direction":["lookup_attempt","looked_inode"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[58,72,"66c5ab93a813"],"window_five":[394,15,0,19,"66c5ab93a813"]}],"case":"C06","edge":"E01","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"entry guard","slot_relative":null,"byte_width":null},"destination":{"object":"FAT32_lookup","field":"p and p->private_idx_info","slot_relative":null,"byte_width":null},"ordered":["entry","inode"],"visited":[{"key":"entry","value":"Y"},{"key":"inode","value":"E"}],"consumed_actual":[{"key":"entry","value":"Y"},{"key":"inode","value":"E"}],"unvisited":[],"selected_rhs_origin":null,"first_stop":{"at":"inode","cause":"BUILD_INODE_ERROR"},"byte_position":null,"little_endian_bytes":null,"output":null,"events":[],"type":"identity","downstream":["C06/E02","C06/E03","C06/E04","C06/E05","C06/E06","C06/E07"]},"payload_sha256_short12":"64c6837d25aa","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E02 case_C06","source_cell":[469,469,"05851e6df137"],"edge_definition":[463,463,"e41831e720d4"],"direction":["tmpde_ctime_cs","looked_private_create_time_cs"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[78,78,"86c6ce22007a"],"window_five":[43,1,0,2,"86c6ce22007a"]}],"case":"C06","edge":"E02","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"ctime_cs","slot_relative":13,"byte_width":1},"destination":{"object":null,"field":"create_time_cs","slot_relative":null,"byte_width":1},"ordered":["E01","ctime_cs"],"visited":[{"key":"E01","value":null}],"consumed_actual":[],"unvisited":["ctime_cs"],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::ctime_cs","first_stop":{"at":"E01","cause":"BUILD_INODE_ERROR"},"byte_position":13,"little_endian_bytes":null,"output":null,"events":[],"type":"u8","downstream":["C06/E09"]},"payload_sha256_short12":"f16e473bce43","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E03 case_C06","source_cell":[486,486,"886014cbf1a3"],"edge_definition":[480,480,"b806670b1a5e"],"direction":["tmpde_ctime","looked_private_create_date"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[79,79,"0762bda4209b"],"window_five":[38,1,0,3,"0762bda4209b"]}],"case":"C06","edge":"E03","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"ctime","slot_relative":14,"byte_width":2},"destination":{"object":null,"field":"create_date","slot_relative":null,"byte_width":2},"ordered":["E01","ctime"],"visited":[{"key":"E01","value":null}],"consumed_actual":[],"unvisited":["ctime"],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::ctime","first_stop":{"at":"E01","cause":"BUILD_INODE_ERROR"},"byte_position":14,"little_endian_bytes":null,"output":null,"events":[],"type":"u16","downstream":["C06/E13"]},"payload_sha256_short12":"af9dc41225cf","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E04 case_C06","source_cell":[503,503,"92c99b5175c1"],"edge_definition":[497,497,"935db1c01bab"],"direction":["tmpde_cdate","looked_private_create_time"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[80,80,"6846c3532f58"],"window_five":[38,1,0,3,"6846c3532f58"]}],"case":"C06","edge":"E04","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"cdate","slot_relative":16,"byte_width":2},"destination":{"object":null,"field":"create_time","slot_relative":null,"byte_width":2},"ordered":["E01","cdate"],"visited":[{"key":"E01","value":null}],"consumed_actual":[],"unvisited":["cdate"],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::cdate","first_stop":{"at":"E01","cause":"BUILD_INODE_ERROR"},"byte_position":16,"little_endian_bytes":null,"output":null,"events":[],"type":"u16","downstream":["C06/E12"]},"payload_sha256_short12":"afcf64cfbb11","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E05 case_C06","source_cell":[520,520,"245307c9d6d1"],"edge_definition":[514,514,"7b5ef163627f"],"direction":["tmpde_time","looked_private_write_date"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[81,81,"c64ac6823af3"],"window_five":[36,1,0,3,"c64ac6823af3"]}],"case":"C06","edge":"E05","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"time","slot_relative":22,"byte_width":2},"destination":{"object":null,"field":"write_date","slot_relative":null,"byte_width":2},"ordered":["E01","time"],"visited":[{"key":"E01","value":null}],"consumed_actual":[],"unvisited":["time"],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::time","first_stop":{"at":"E01","cause":"BUILD_INODE_ERROR"},"byte_position":22,"little_endian_bytes":null,"output":null,"events":[],"type":"u16","downstream":["C06/E11"]},"payload_sha256_short12":"abd364e365fd","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E06 case_C06","source_cell":[537,537,"727a5113aa0e"],"edge_definition":[531,531,"8fc7b21cbe8e"],"direction":["tmpde_date","looked_private_write_time"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[82,82,"664c73eae8fe"],"window_five":[36,1,0,3,"664c73eae8fe"]}],"case":"C06","edge":"E06","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"date","slot_relative":24,"byte_width":2},"destination":{"object":null,"field":"write_time","slot_relative":null,"byte_width":2},"ordered":["E01","date"],"visited":[{"key":"E01","value":null}],"consumed_actual":[],"unvisited":["date"],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::date","first_stop":{"at":"E01","cause":"BUILD_INODE_ERROR"},"byte_position":24,"little_endian_bytes":null,"output":null,"events":[],"type":"u16","downstream":["C06/E10"]},"payload_sha256_short12":"32eb6cb2f4bf","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E07 case_C06","source_cell":[554,554,"9c64bb23f2a5"],"edge_definition":[548,548,"39f1321f096f"],"direction":["tmpde_adate","looked_private_access_date"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[83,83,"fa26d1eb8c4d"],"window_five":[38,1,0,3,"fa26d1eb8c4d"]}],"case":"C06","edge":"E07","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"adate","slot_relative":18,"byte_width":2},"destination":{"object":null,"field":"access_date","slot_relative":null,"byte_width":2},"ordered":["E01","adate"],"visited":[{"key":"E01","value":null}],"consumed_actual":[],"unvisited":["adate"],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::adate","first_stop":{"at":"E01","cause":"BUILD_INODE_ERROR"},"byte_position":18,"little_endian_bytes":null,"output":null,"events":[],"type":"u16","downstream":["C06/E14"]},"payload_sha256_short12":"8ea60086fbd8","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E08 case_C06","source_cell":[571,571,"5644e8147037"],"edge_definition":[565,565,"b51dda08bcf3"],"direction":["trimmed_name_and_allocation","short_slot"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[49,53,"f1e788f07620"],"window_five":[127,5,0,6,"f1e788f07620"]},{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[149,180,"f68f61b44c4a"],"window_five":[826,32,0,41,"f68f61b44c4a"]},{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[206,214,"2cfc17d393a0"],"window_five":[268,9,0,9,"2cfc17d393a0"]}],"case":"C06","edge":"E08","typed_payload":{"source":{"object":"VFat input name","field":"qname and slots allocation","slot_relative":null,"byte_width":null},"destination":{"object":"SLOT_BUFFER","field":"short slot index, total slots","slot_relative":null,"byte_width":null},"ordered":["name_and_trim_length","allocation","shortname_and_walk"],"visited":[{"key":"name_and_trim_length","value":{"ascii_name":"file","trimmed_length":4}},{"key":"allocation","value":"Y"},{"key":"shortname_and_walk","value":{"shortname_ret":0,"long_slots":1,"advances":1}}],"consumed_actual":[{"key":"name_and_trim_length","value":{"ascii_name":"file","trimmed_length":4}},{"key":"allocation","value":"Y"},{"key":"shortname_and_walk","value":{"shortname_ret":0,"long_slots":1,"advances":1}}],"unvisited":[],"selected_rhs_origin":null,"first_stop":null,"byte_position":null,"little_endian_bytes":null,"output":[1,2],"events":[{"kind":"MODEL_RESULT","coordinate":"C06/E08/short_slot","value":[1,2],"type":"tuple<int,int>"}],"type":"tuple<int,int>","downstream":["C06/E09","C06/E10","C06/E11","C06/E12","C06/E13","C06/E14"]},"payload_sha256_short12":"16cfe8c66493","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E09 case_C06","source_cell":[588,588,"1b4a07e88fb4"],"edge_definition":[582,582,"9d2565f66d44"],"direction":["parent_private_create_time_cs","new_short_ctime_cs"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[184,184,"5b52cf80bddc"],"window_five":[40,1,0,2,"5b52cf80bddc"]}],"case":"C06","edge":"E09","typed_payload":{"source":{"object":null,"field":"create_time_cs","slot_relative":null,"byte_width":1},"destination":{"object":"SLOT_BUFFER","field":"ctime_cs","slot_relative":13,"byte_width":1},"ordered":["E08","parent_source","create_time_cs"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"},{"key":"create_time_cs","value":null}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"}],"unvisited":[],"selected_rhs_origin":"E02","first_stop":{"at":"create_time_cs","cause":"BUILD_INODE_ERROR"},"byte_position":45,"little_endian_bytes":null,"output":null,"events":[],"type":"u8","downstream":[]},"payload_sha256_short12":"1e6029070abc","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E10 case_C06","source_cell":[605,605,"2098a85966fd"],"edge_definition":[599,599,"394b956cf022"],"direction":["parent_private_write_time","new_short_time"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[185,185,"061e9498367d"],"window_five":[33,1,0,3,"061e9498367d"]}],"case":"C06","edge":"E10","typed_payload":{"source":{"object":null,"field":"write_time","slot_relative":null,"byte_width":2},"destination":{"object":"SLOT_BUFFER","field":"time","slot_relative":22,"byte_width":2},"ordered":["E08","parent_source","write_time"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"},{"key":"write_time","value":null}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"}],"unvisited":[],"selected_rhs_origin":"E06","first_stop":{"at":"write_time","cause":"BUILD_INODE_ERROR"},"byte_position":54,"little_endian_bytes":null,"output":null,"events":[],"type":"u16","downstream":[]},"payload_sha256_short12":"818e20465981","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E11 case_C06","source_cell":[622,622,"bcf1193a3c0a"],"edge_definition":[616,616,"9f58b7783b70"],"direction":["parent_private_write_date","new_short_date"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[186,186,"e0ba1deded74"],"window_five":[33,1,0,3,"e0ba1deded74"]}],"case":"C06","edge":"E11","typed_payload":{"source":{"object":null,"field":"write_date","slot_relative":null,"byte_width":2},"destination":{"object":"SLOT_BUFFER","field":"date","slot_relative":24,"byte_width":2},"ordered":["E08","parent_source","write_date"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"},{"key":"write_date","value":null}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"}],"unvisited":[],"selected_rhs_origin":"E05","first_stop":{"at":"write_date","cause":"BUILD_INODE_ERROR"},"byte_position":56,"little_endian_bytes":null,"output":null,"events":[],"type":"u16","downstream":[]},"payload_sha256_short12":"a52d8a109326","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E12 case_C06","source_cell":[639,639,"30bd0fdc5ba2"],"edge_definition":[633,633,"2520cd73c136"],"direction":["parent_private_create_time","new_short_ctime"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[187,187,"8338e294aac6"],"window_five":[35,1,0,3,"8338e294aac6"]}],"case":"C06","edge":"E12","typed_payload":{"source":{"object":null,"field":"create_time","slot_relative":null,"byte_width":2},"destination":{"object":"SLOT_BUFFER","field":"ctime","slot_relative":14,"byte_width":2},"ordered":["E08","parent_source","create_time"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"},{"key":"create_time","value":null}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"}],"unvisited":[],"selected_rhs_origin":"E04","first_stop":{"at":"create_time","cause":"BUILD_INODE_ERROR"},"byte_position":46,"little_endian_bytes":null,"output":null,"events":[],"type":"u16","downstream":[]},"payload_sha256_short12":"1db7c65923aa","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E13 case_C06","source_cell":[656,656,"40c073d0c628"],"edge_definition":[650,650,"88d7d813c948"],"direction":["parent_private_create_date","new_short_cdate"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[188,188,"21d82491e8f4"],"window_five":[35,1,0,3,"21d82491e8f4"]}],"case":"C06","edge":"E13","typed_payload":{"source":{"object":null,"field":"create_date","slot_relative":null,"byte_width":2},"destination":{"object":"SLOT_BUFFER","field":"cdate","slot_relative":16,"byte_width":2},"ordered":["E08","parent_source","create_date"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"},{"key":"create_date","value":null}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"}],"unvisited":[],"selected_rhs_origin":"E03","first_stop":{"at":"create_date","cause":"BUILD_INODE_ERROR"},"byte_position":48,"little_endian_bytes":null,"output":null,"events":[],"type":"u16","downstream":[]},"payload_sha256_short12":"dad73554d6c7","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E14 case_C06","source_cell":[673,673,"4b2d972e7923"],"edge_definition":[667,667,"3717d9030a7c"],"direction":["parent_private_access_date","new_short_adate"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[189,189,"b9e4c060a3d2"],"window_five":[35,1,0,3,"b9e4c060a3d2"]}],"case":"C06","edge":"E14","typed_payload":{"source":{"object":null,"field":"access_date","slot_relative":null,"byte_width":2},"destination":{"object":"SLOT_BUFFER","field":"adate","slot_relative":18,"byte_width":2},"ordered":["E08","parent_source","access_date"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"},{"key":"access_date","value":null}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"}],"unvisited":[],"selected_rhs_origin":"E07","first_stop":{"at":"access_date","cause":"BUILD_INODE_ERROR"},"byte_position":50,"little_endian_bytes":null,"output":null,"events":[],"type":"u16","downstream":[]},"payload_sha256_short12":"d264a37e0c65","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E01 case_C09","source_cell":[455,455,"5aec9d155ef2"],"edge_definition":[446,446,"62a07e6345f7"],"direction":["lookup_attempt","looked_inode"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[58,72,"66c5ab93a813"],"window_five":[394,15,0,19,"66c5ab93a813"]}],"case":"C09","edge":"E01","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"entry guard","slot_relative":null,"byte_width":null},"destination":{"object":"FAT32_lookup","field":"p and p->private_idx_info","slot_relative":null,"byte_width":null},"ordered":["entry","inode"],"visited":[{"key":"entry","value":"Y"},{"key":"inode","value":"Y"}],"consumed_actual":[{"key":"entry","value":"Y"},{"key":"inode","value":"Y"}],"unvisited":[],"selected_rhs_origin":null,"first_stop":null,"byte_position":null,"little_endian_bytes":null,"output":"LOOKED_INODE","events":[{"kind":"MODEL_RESULT","coordinate":"C09/E01/looked_inode","value":"LOOKED_INODE","type":"identity"}],"type":"identity","downstream":["C09/E02","C09/E03","C09/E04","C09/E05","C09/E06","C09/E07"]},"payload_sha256_short12":"55e3820ed7a4","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E02 case_C09","source_cell":[472,472,"1a6b14cc8bf8"],"edge_definition":[463,463,"e41831e720d4"],"direction":["tmpde_ctime_cs","looked_private_create_time_cs"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[78,78,"86c6ce22007a"],"window_five":[43,1,0,2,"86c6ce22007a"]}],"case":"C09","edge":"E02","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"ctime_cs","slot_relative":13,"byte_width":1},"destination":{"object":"LOOKED_INODE.private_idx_info","field":"create_time_cs","slot_relative":null,"byte_width":1},"ordered":["E01","ctime_cs"],"visited":[{"key":"E01","value":"LOOKED_INODE"},{"key":"ctime_cs","value":7}],"consumed_actual":[{"key":"E01","value":"LOOKED_INODE"},{"key":"ctime_cs","value":7}],"unvisited":[],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::ctime_cs","first_stop":null,"byte_position":13,"little_endian_bytes":[7],"output":7,"events":[{"kind":"MODEL_RESULT","coordinate":"C09/E02/looked_private_create_time_cs","value":7,"type":"u8"}],"type":"u8","downstream":["C09/E09"]},"payload_sha256_short12":"685e4c612e2f","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E03 case_C09","source_cell":[489,489,"46f072dea4f5"],"edge_definition":[480,480,"b806670b1a5e"],"direction":["tmpde_ctime","looked_private_create_date"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[79,79,"0762bda4209b"],"window_five":[38,1,0,3,"0762bda4209b"]}],"case":"C09","edge":"E03","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"ctime","slot_relative":14,"byte_width":2},"destination":{"object":"LOOKED_INODE.private_idx_info","field":"create_date","slot_relative":null,"byte_width":2},"ordered":["E01","ctime"],"visited":[{"key":"E01","value":"LOOKED_INODE"},{"key":"ctime","value":4386}],"consumed_actual":[{"key":"E01","value":"LOOKED_INODE"},{"key":"ctime","value":4386}],"unvisited":[],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::ctime","first_stop":null,"byte_position":14,"little_endian_bytes":[34,17],"output":4386,"events":[{"kind":"MODEL_RESULT","coordinate":"C09/E03/looked_private_create_date","value":4386,"type":"u16"}],"type":"u16","downstream":["C09/E13"]},"payload_sha256_short12":"2f8382caac53","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E04 case_C09","source_cell":[506,506,"8807132f2cd9"],"edge_definition":[497,497,"935db1c01bab"],"direction":["tmpde_cdate","looked_private_create_time"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[80,80,"6846c3532f58"],"window_five":[38,1,0,3,"6846c3532f58"]}],"case":"C09","edge":"E04","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"cdate","slot_relative":16,"byte_width":2},"destination":{"object":"LOOKED_INODE.private_idx_info","field":"create_time","slot_relative":null,"byte_width":2},"ordered":["E01","cdate"],"visited":[{"key":"E01","value":"LOOKED_INODE"},{"key":"cdate","value":13124}],"consumed_actual":[{"key":"E01","value":"LOOKED_INODE"},{"key":"cdate","value":13124}],"unvisited":[],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::cdate","first_stop":null,"byte_position":16,"little_endian_bytes":[68,51],"output":13124,"events":[{"kind":"MODEL_RESULT","coordinate":"C09/E04/looked_private_create_time","value":13124,"type":"u16"}],"type":"u16","downstream":["C09/E12"]},"payload_sha256_short12":"d29dcde36413","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E05 case_C09","source_cell":[523,523,"6f1fdf03cf0b"],"edge_definition":[514,514,"7b5ef163627f"],"direction":["tmpde_time","looked_private_write_date"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[81,81,"c64ac6823af3"],"window_five":[36,1,0,3,"c64ac6823af3"]}],"case":"C09","edge":"E05","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"time","slot_relative":22,"byte_width":2},"destination":{"object":"LOOKED_INODE.private_idx_info","field":"write_date","slot_relative":null,"byte_width":2},"ordered":["E01","time"],"visited":[{"key":"E01","value":"LOOKED_INODE"},{"key":"time","value":21862}],"consumed_actual":[{"key":"E01","value":"LOOKED_INODE"},{"key":"time","value":21862}],"unvisited":[],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::time","first_stop":null,"byte_position":22,"little_endian_bytes":[102,85],"output":21862,"events":[{"kind":"MODEL_RESULT","coordinate":"C09/E05/looked_private_write_date","value":21862,"type":"u16"}],"type":"u16","downstream":["C09/E11"]},"payload_sha256_short12":"188946a2d0c1","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E06 case_C09","source_cell":[540,540,"06b6ebff8cef"],"edge_definition":[531,531,"8fc7b21cbe8e"],"direction":["tmpde_date","looked_private_write_time"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[82,82,"664c73eae8fe"],"window_five":[36,1,0,3,"664c73eae8fe"]}],"case":"C09","edge":"E06","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"date","slot_relative":24,"byte_width":2},"destination":{"object":"LOOKED_INODE.private_idx_info","field":"write_time","slot_relative":null,"byte_width":2},"ordered":["E01","date"],"visited":[{"key":"E01","value":"LOOKED_INODE"},{"key":"date","value":30600}],"consumed_actual":[{"key":"E01","value":"LOOKED_INODE"},{"key":"date","value":30600}],"unvisited":[],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::date","first_stop":null,"byte_position":24,"little_endian_bytes":[136,119],"output":30600,"events":[{"kind":"MODEL_RESULT","coordinate":"C09/E06/looked_private_write_time","value":30600,"type":"u16"}],"type":"u16","downstream":["C09/E10"]},"payload_sha256_short12":"8773661bef86","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E07 case_C09","source_cell":[557,557,"616702675c29"],"edge_definition":[548,548,"39f1321f096f"],"direction":["tmpde_adate","looked_private_access_date"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[83,83,"fa26d1eb8c4d"],"window_five":[38,1,0,3,"fa26d1eb8c4d"]}],"case":"C09","edge":"E07","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"adate","slot_relative":18,"byte_width":2},"destination":{"object":"LOOKED_INODE.private_idx_info","field":"access_date","slot_relative":null,"byte_width":2},"ordered":["E01","adate"],"visited":[{"key":"E01","value":"LOOKED_INODE"},{"key":"adate","value":39338}],"consumed_actual":[{"key":"E01","value":"LOOKED_INODE"},{"key":"adate","value":39338}],"unvisited":[],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::adate","first_stop":null,"byte_position":18,"little_endian_bytes":[170,153],"output":39338,"events":[{"kind":"MODEL_RESULT","coordinate":"C09/E07/looked_private_access_date","value":39338,"type":"u16"}],"type":"u16","downstream":["C09/E14"]},"payload_sha256_short12":"ec26e2fa3618","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E08 case_C09","source_cell":[574,574,"7e49a70f6f25"],"edge_definition":[565,565,"b51dda08bcf3"],"direction":["trimmed_name_and_allocation","short_slot"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[49,53,"f1e788f07620"],"window_five":[127,5,0,6,"f1e788f07620"]},{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[149,180,"f68f61b44c4a"],"window_five":[826,32,0,41,"f68f61b44c4a"]},{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[206,214,"2cfc17d393a0"],"window_five":[268,9,0,9,"2cfc17d393a0"]}],"case":"C09","edge":"E08","typed_payload":{"source":{"object":"VFat input name","field":"qname and slots allocation","slot_relative":null,"byte_width":null},"destination":{"object":"SLOT_BUFFER","field":"short slot index, total slots","slot_relative":null,"byte_width":null},"ordered":["name_and_trim_length","allocation","shortname_and_walk"],"visited":[{"key":"name_and_trim_length","value":{"ascii_name":"ROOT.","trimmed_length":4}},{"key":"allocation","value":"Y"},{"key":"shortname_and_walk","value":{"shortname_ret":0,"long_slots":1,"advances":1}}],"consumed_actual":[{"key":"name_and_trim_length","value":{"ascii_name":"ROOT.","trimmed_length":4}},{"key":"allocation","value":"Y"},{"key":"shortname_and_walk","value":{"shortname_ret":0,"long_slots":1,"advances":1}}],"unvisited":[],"selected_rhs_origin":null,"first_stop":null,"byte_position":null,"little_endian_bytes":null,"output":[1,2],"events":[{"kind":"MODEL_RESULT","coordinate":"C09/E08/short_slot","value":[1,2],"type":"tuple<int,int>"}],"type":"tuple<int,int>","downstream":["C09/E09","C09/E10","C09/E11","C09/E12","C09/E13","C09/E14"]},"payload_sha256_short12":"850aae2a7464","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E09 case_C09","source_cell":[591,591,"e6f9de262208"],"edge_definition":[582,582,"9d2565f66d44"],"direction":["parent_private_create_time_cs","new_short_ctime_cs"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[184,184,"5b52cf80bddc"],"window_five":[40,1,0,2,"5b52cf80bddc"]}],"case":"C09","edge":"E09","typed_payload":{"source":{"object":"ROOT_D_INODE.private_idx_info","field":"create_time_cs","slot_relative":null,"byte_width":1},"destination":{"object":"SLOT_BUFFER","field":"ctime_cs","slot_relative":13,"byte_width":1},"ordered":["E08","parent_source","create_time_cs"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"R"},{"key":"create_time_cs","value":null}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"R"}],"unvisited":[],"selected_rhs_origin":"R::create_time_cs","first_stop":{"at":"create_time_cs","cause":"ROOT_LOCAL_ASSIGNMENT_NOT_IN_VIEW"},"byte_position":45,"little_endian_bytes":null,"output":null,"events":[],"type":"u8","downstream":[]},"payload_sha256_short12":"33acbd92ca56","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E10 case_C09","source_cell":[608,608,"8b4abdc10082"],"edge_definition":[599,599,"394b956cf022"],"direction":["parent_private_write_time","new_short_time"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[185,185,"061e9498367d"],"window_five":[33,1,0,3,"061e9498367d"]}],"case":"C09","edge":"E10","typed_payload":{"source":{"object":"ROOT_D_INODE.private_idx_info","field":"write_time","slot_relative":null,"byte_width":2},"destination":{"object":"SLOT_BUFFER","field":"time","slot_relative":22,"byte_width":2},"ordered":["E08","parent_source","write_time"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"R"},{"key":"write_time","value":0}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"R"},{"key":"write_time","value":0}],"unvisited":[],"selected_rhs_origin":"R::write_time","first_stop":null,"byte_position":54,"little_endian_bytes":[0,0],"output":0,"events":[{"kind":"MODEL_RESULT","coordinate":"C09/E10/new_short_time","value":0,"type":"u16"}],"type":"u16","downstream":[]},"payload_sha256_short12":"7df3964b0eed","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E11 case_C09","source_cell":[625,625,"999853bb1d79"],"edge_definition":[616,616,"9f58b7783b70"],"direction":["parent_private_write_date","new_short_date"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[186,186,"e0ba1deded74"],"window_five":[33,1,0,3,"e0ba1deded74"]}],"case":"C09","edge":"E11","typed_payload":{"source":{"object":"ROOT_D_INODE.private_idx_info","field":"write_date","slot_relative":null,"byte_width":2},"destination":{"object":"SLOT_BUFFER","field":"date","slot_relative":24,"byte_width":2},"ordered":["E08","parent_source","write_date"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"R"},{"key":"write_date","value":0}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"R"},{"key":"write_date","value":0}],"unvisited":[],"selected_rhs_origin":"R::write_date","first_stop":null,"byte_position":56,"little_endian_bytes":[0,0],"output":0,"events":[{"kind":"MODEL_RESULT","coordinate":"C09/E11/new_short_date","value":0,"type":"u16"}],"type":"u16","downstream":[]},"payload_sha256_short12":"2bb0d9f7caeb","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E12 case_C09","source_cell":[642,642,"a806866535f7"],"edge_definition":[633,633,"2520cd73c136"],"direction":["parent_private_create_time","new_short_ctime"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[187,187,"8338e294aac6"],"window_five":[35,1,0,3,"8338e294aac6"]}],"case":"C09","edge":"E12","typed_payload":{"source":{"object":"ROOT_D_INODE.private_idx_info","field":"create_time","slot_relative":null,"byte_width":2},"destination":{"object":"SLOT_BUFFER","field":"ctime","slot_relative":14,"byte_width":2},"ordered":["E08","parent_source","create_time"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"R"},{"key":"create_time","value":0}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"R"},{"key":"create_time","value":0}],"unvisited":[],"selected_rhs_origin":"R::create_time","first_stop":null,"byte_position":46,"little_endian_bytes":[0,0],"output":0,"events":[{"kind":"MODEL_RESULT","coordinate":"C09/E12/new_short_ctime","value":0,"type":"u16"}],"type":"u16","downstream":[]},"payload_sha256_short12":"351d04b6ac5f","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E13 case_C09","source_cell":[659,659,"ddfc20f262a1"],"edge_definition":[650,650,"88d7d813c948"],"direction":["parent_private_create_date","new_short_cdate"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[188,188,"21d82491e8f4"],"window_five":[35,1,0,3,"21d82491e8f4"]}],"case":"C09","edge":"E13","typed_payload":{"source":{"object":"ROOT_D_INODE.private_idx_info","field":"create_date","slot_relative":null,"byte_width":2},"destination":{"object":"SLOT_BUFFER","field":"cdate","slot_relative":16,"byte_width":2},"ordered":["E08","parent_source","create_date"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"R"},{"key":"create_date","value":0}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"R"},{"key":"create_date","value":0}],"unvisited":[],"selected_rhs_origin":"R::create_date","first_stop":null,"byte_position":48,"little_endian_bytes":[0,0],"output":0,"events":[{"kind":"MODEL_RESULT","coordinate":"C09/E13/new_short_cdate","value":0,"type":"u16"}],"type":"u16","downstream":[]},"payload_sha256_short12":"c0d591e45ebc","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E14 case_C09","source_cell":[676,676,"69b1337317d7"],"edge_definition":[667,667,"3717d9030a7c"],"direction":["parent_private_access_date","new_short_adate"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[189,189,"b9e4c060a3d2"],"window_five":[35,1,0,3,"b9e4c060a3d2"]}],"case":"C09","edge":"E14","typed_payload":{"source":{"object":"ROOT_D_INODE.private_idx_info","field":"access_date","slot_relative":null,"byte_width":2},"destination":{"object":"SLOT_BUFFER","field":"adate","slot_relative":18,"byte_width":2},"ordered":["E08","parent_source","access_date"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"R"},{"key":"access_date","value":null}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"R"}],"unvisited":[],"selected_rhs_origin":"R::access_date","first_stop":{"at":"access_date","cause":"ROOT_LOCAL_ASSIGNMENT_NOT_IN_VIEW"},"byte_position":50,"little_endian_bytes":null,"output":null,"events":[],"type":"u16","downstream":[]},"payload_sha256_short12":"e58918f31bbc","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E01 case_C10","source_cell":[456,456,"6c81e337adb2"],"edge_definition":[446,446,"62a07e6345f7"],"direction":["lookup_attempt","looked_inode"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[58,72,"66c5ab93a813"],"window_five":[394,15,0,19,"66c5ab93a813"]}],"case":"C10","edge":"E01","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"entry guard","slot_relative":null,"byte_width":null},"destination":{"object":"FAT32_lookup","field":"p and p->private_idx_info","slot_relative":null,"byte_width":null},"ordered":["entry","inode"],"visited":[{"key":"entry","value":"Y"},{"key":"inode","value":"Y"}],"consumed_actual":[{"key":"entry","value":"Y"},{"key":"inode","value":"Y"}],"unvisited":[],"selected_rhs_origin":null,"first_stop":null,"byte_position":null,"little_endian_bytes":null,"output":"LOOKED_INODE","events":[{"kind":"MODEL_RESULT","coordinate":"C10/E01/looked_inode","value":"LOOKED_INODE","type":"identity"}],"type":"identity","downstream":["C10/E02","C10/E03","C10/E04","C10/E05","C10/E06","C10/E07"]},"payload_sha256_short12":"9d297308f721","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E02 case_C10","source_cell":[473,473,"6d311d36d4af"],"edge_definition":[463,463,"e41831e720d4"],"direction":["tmpde_ctime_cs","looked_private_create_time_cs"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[78,78,"86c6ce22007a"],"window_five":[43,1,0,2,"86c6ce22007a"]}],"case":"C10","edge":"E02","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"ctime_cs","slot_relative":13,"byte_width":1},"destination":{"object":"LOOKED_INODE.private_idx_info","field":"create_time_cs","slot_relative":null,"byte_width":1},"ordered":["E01","ctime_cs"],"visited":[{"key":"E01","value":"LOOKED_INODE"},{"key":"ctime_cs","value":null}],"consumed_actual":[{"key":"E01","value":"LOOKED_INODE"}],"unvisited":[],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::ctime_cs","first_stop":{"at":"ctime_cs","cause":"RAW_FIELD_WITNESS_MISSING"},"byte_position":13,"little_endian_bytes":null,"output":null,"events":[],"type":"u8","downstream":["C10/E09"]},"payload_sha256_short12":"56f111065581","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E03 case_C10","source_cell":[490,490,"f3a10f0eff78"],"edge_definition":[480,480,"b806670b1a5e"],"direction":["tmpde_ctime","looked_private_create_date"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[79,79,"0762bda4209b"],"window_five":[38,1,0,3,"0762bda4209b"]}],"case":"C10","edge":"E03","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"ctime","slot_relative":14,"byte_width":2},"destination":{"object":"LOOKED_INODE.private_idx_info","field":"create_date","slot_relative":null,"byte_width":2},"ordered":["E01","ctime"],"visited":[{"key":"E01","value":"LOOKED_INODE"},{"key":"ctime","value":0}],"consumed_actual":[{"key":"E01","value":"LOOKED_INODE"},{"key":"ctime","value":0}],"unvisited":[],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::ctime","first_stop":null,"byte_position":14,"little_endian_bytes":[0,0],"output":0,"events":[{"kind":"MODEL_RESULT","coordinate":"C10/E03/looked_private_create_date","value":0,"type":"u16"}],"type":"u16","downstream":["C10/E13"]},"payload_sha256_short12":"e86dd6975c32","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E04 case_C10","source_cell":[507,507,"f75cdab9bf3e"],"edge_definition":[497,497,"935db1c01bab"],"direction":["tmpde_cdate","looked_private_create_time"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[80,80,"6846c3532f58"],"window_five":[38,1,0,3,"6846c3532f58"]}],"case":"C10","edge":"E04","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"cdate","slot_relative":16,"byte_width":2},"destination":{"object":"LOOKED_INODE.private_idx_info","field":"create_time","slot_relative":null,"byte_width":2},"ordered":["E01","cdate"],"visited":[{"key":"E01","value":"LOOKED_INODE"},{"key":"cdate","value":null}],"consumed_actual":[{"key":"E01","value":"LOOKED_INODE"}],"unvisited":[],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::cdate","first_stop":{"at":"cdate","cause":"RAW_FIELD_WITNESS_MISSING"},"byte_position":16,"little_endian_bytes":null,"output":null,"events":[],"type":"u16","downstream":["C10/E12"]},"payload_sha256_short12":"168eac2cd573","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E05 case_C10","source_cell":[524,524,"ca98526c65e5"],"edge_definition":[514,514,"7b5ef163627f"],"direction":["tmpde_time","looked_private_write_date"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[81,81,"c64ac6823af3"],"window_five":[36,1,0,3,"c64ac6823af3"]}],"case":"C10","edge":"E05","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"time","slot_relative":22,"byte_width":2},"destination":{"object":"LOOKED_INODE.private_idx_info","field":"write_date","slot_relative":null,"byte_width":2},"ordered":["E01","time"],"visited":[{"key":"E01","value":"LOOKED_INODE"},{"key":"time","value":256}],"consumed_actual":[{"key":"E01","value":"LOOKED_INODE"},{"key":"time","value":256}],"unvisited":[],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::time","first_stop":null,"byte_position":22,"little_endian_bytes":[0,1],"output":256,"events":[{"kind":"MODEL_RESULT","coordinate":"C10/E05/looked_private_write_date","value":256,"type":"u16"}],"type":"u16","downstream":["C10/E11"]},"payload_sha256_short12":"733bc3c5aefb","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E06 case_C10","source_cell":[541,541,"8de1707802d5"],"edge_definition":[531,531,"8fc7b21cbe8e"],"direction":["tmpde_date","looked_private_write_time"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[82,82,"664c73eae8fe"],"window_five":[36,1,0,3,"664c73eae8fe"]}],"case":"C10","edge":"E06","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"date","slot_relative":24,"byte_width":2},"destination":{"object":"LOOKED_INODE.private_idx_info","field":"write_time","slot_relative":null,"byte_width":2},"ordered":["E01","date"],"visited":[{"key":"E01","value":"LOOKED_INODE"},{"key":"date","value":null}],"consumed_actual":[{"key":"E01","value":"LOOKED_INODE"}],"unvisited":[],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::date","first_stop":{"at":"date","cause":"RAW_FIELD_WITNESS_MISSING"},"byte_position":24,"little_endian_bytes":null,"output":null,"events":[],"type":"u16","downstream":["C10/E10"]},"payload_sha256_short12":"6a13552e2291","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E07 case_C10","source_cell":[558,558,"a3b5a3f089c0"],"edge_definition":[548,548,"39f1321f096f"],"direction":["tmpde_adate","looked_private_access_date"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[83,83,"fa26d1eb8c4d"],"window_five":[38,1,0,3,"fa26d1eb8c4d"]}],"case":"C10","edge":"E07","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"adate","slot_relative":18,"byte_width":2},"destination":{"object":"LOOKED_INODE.private_idx_info","field":"access_date","slot_relative":null,"byte_width":2},"ordered":["E01","adate"],"visited":[{"key":"E01","value":"LOOKED_INODE"},{"key":"adate","value":0}],"consumed_actual":[{"key":"E01","value":"LOOKED_INODE"},{"key":"adate","value":0}],"unvisited":[],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::adate","first_stop":null,"byte_position":18,"little_endian_bytes":[0,0],"output":0,"events":[{"kind":"MODEL_RESULT","coordinate":"C10/E07/looked_private_access_date","value":0,"type":"u16"}],"type":"u16","downstream":["C10/E14"]},"payload_sha256_short12":"756b9b2c17c5","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E08 case_C10","source_cell":[575,575,"3078f926e3b4"],"edge_definition":[565,565,"b51dda08bcf3"],"direction":["trimmed_name_and_allocation","short_slot"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[49,53,"f1e788f07620"],"window_five":[127,5,0,6,"f1e788f07620"]},{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[149,180,"f68f61b44c4a"],"window_five":[826,32,0,41,"f68f61b44c4a"]},{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[206,214,"2cfc17d393a0"],"window_five":[268,9,0,9,"2cfc17d393a0"]}],"case":"C10","edge":"E08","typed_payload":{"source":{"object":"VFat input name","field":"qname and slots allocation","slot_relative":null,"byte_width":null},"destination":{"object":"SLOT_BUFFER","field":"short slot index, total slots","slot_relative":null,"byte_width":null},"ordered":["name_and_trim_length","allocation","shortname_and_walk"],"visited":[{"key":"name_and_trim_length","value":{"ascii_name":"m.","trimmed_length":1}},{"key":"allocation","value":"Y"},{"key":"shortname_and_walk","value":{"shortname_ret":0,"long_slots":1,"advances":1}}],"consumed_actual":[{"key":"name_and_trim_length","value":{"ascii_name":"m.","trimmed_length":1}},{"key":"allocation","value":"Y"},{"key":"shortname_and_walk","value":{"shortname_ret":0,"long_slots":1,"advances":1}}],"unvisited":[],"selected_rhs_origin":null,"first_stop":null,"byte_position":null,"little_endian_bytes":null,"output":[1,2],"events":[{"kind":"MODEL_RESULT","coordinate":"C10/E08/short_slot","value":[1,2],"type":"tuple<int,int>"}],"type":"tuple<int,int>","downstream":["C10/E09","C10/E10","C10/E11","C10/E12","C10/E13","C10/E14"]},"payload_sha256_short12":"aa510196649f","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E09 case_C10","source_cell":[592,592,"62e2dfd6eb30"],"edge_definition":[582,582,"9d2565f66d44"],"direction":["parent_private_create_time_cs","new_short_ctime_cs"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[184,184,"5b52cf80bddc"],"window_five":[40,1,0,2,"5b52cf80bddc"]}],"case":"C10","edge":"E09","typed_payload":{"source":{"object":"LOOKED_INODE.private_idx_info","field":"create_time_cs","slot_relative":null,"byte_width":1},"destination":{"object":"SLOT_BUFFER","field":"ctime_cs","slot_relative":13,"byte_width":1},"ordered":["E08","parent_source","create_time_cs"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"},{"key":"create_time_cs","value":null}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"}],"unvisited":[],"selected_rhs_origin":"E02","first_stop":{"at":"create_time_cs","cause":"RAW_FIELD_WITNESS_MISSING"},"byte_position":45,"little_endian_bytes":null,"output":null,"events":[],"type":"u8","downstream":[]},"payload_sha256_short12":"36107f9029fa","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E10 case_C10","source_cell":[609,609,"b7bf843baa2f"],"edge_definition":[599,599,"394b956cf022"],"direction":["parent_private_write_time","new_short_time"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[185,185,"061e9498367d"],"window_five":[33,1,0,3,"061e9498367d"]}],"case":"C10","edge":"E10","typed_payload":{"source":{"object":"LOOKED_INODE.private_idx_info","field":"write_time","slot_relative":null,"byte_width":2},"destination":{"object":"SLOT_BUFFER","field":"time","slot_relative":22,"byte_width":2},"ordered":["E08","parent_source","write_time"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"},{"key":"write_time","value":null}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"}],"unvisited":[],"selected_rhs_origin":"E06","first_stop":{"at":"write_time","cause":"RAW_FIELD_WITNESS_MISSING"},"byte_position":54,"little_endian_bytes":null,"output":null,"events":[],"type":"u16","downstream":[]},"payload_sha256_short12":"b8a857116b9c","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E11 case_C10","source_cell":[626,626,"3b6f19aadff1"],"edge_definition":[616,616,"9f58b7783b70"],"direction":["parent_private_write_date","new_short_date"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[186,186,"e0ba1deded74"],"window_five":[33,1,0,3,"e0ba1deded74"]}],"case":"C10","edge":"E11","typed_payload":{"source":{"object":"LOOKED_INODE.private_idx_info","field":"write_date","slot_relative":null,"byte_width":2},"destination":{"object":"SLOT_BUFFER","field":"date","slot_relative":24,"byte_width":2},"ordered":["E08","parent_source","write_date"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"},{"key":"write_date","value":256}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"},{"key":"write_date","value":256}],"unvisited":[],"selected_rhs_origin":"E05","first_stop":null,"byte_position":56,"little_endian_bytes":[0,1],"output":256,"events":[{"kind":"MODEL_RESULT","coordinate":"C10/E11/new_short_date","value":256,"type":"u16"}],"type":"u16","downstream":[]},"payload_sha256_short12":"32d7483e0332","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E12 case_C10","source_cell":[643,643,"9fc62d2ad0f9"],"edge_definition":[633,633,"2520cd73c136"],"direction":["parent_private_create_time","new_short_ctime"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[187,187,"8338e294aac6"],"window_five":[35,1,0,3,"8338e294aac6"]}],"case":"C10","edge":"E12","typed_payload":{"source":{"object":"LOOKED_INODE.private_idx_info","field":"create_time","slot_relative":null,"byte_width":2},"destination":{"object":"SLOT_BUFFER","field":"ctime","slot_relative":14,"byte_width":2},"ordered":["E08","parent_source","create_time"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"},{"key":"create_time","value":null}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"}],"unvisited":[],"selected_rhs_origin":"E04","first_stop":{"at":"create_time","cause":"RAW_FIELD_WITNESS_MISSING"},"byte_position":46,"little_endian_bytes":null,"output":null,"events":[],"type":"u16","downstream":[]},"payload_sha256_short12":"fc944c156f8e","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E13 case_C10","source_cell":[660,660,"0707866bcaed"],"edge_definition":[650,650,"88d7d813c948"],"direction":["parent_private_create_date","new_short_cdate"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[188,188,"21d82491e8f4"],"window_five":[35,1,0,3,"21d82491e8f4"]}],"case":"C10","edge":"E13","typed_payload":{"source":{"object":"LOOKED_INODE.private_idx_info","field":"create_date","slot_relative":null,"byte_width":2},"destination":{"object":"SLOT_BUFFER","field":"cdate","slot_relative":16,"byte_width":2},"ordered":["E08","parent_source","create_date"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"},{"key":"create_date","value":0}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"},{"key":"create_date","value":0}],"unvisited":[],"selected_rhs_origin":"E03","first_stop":null,"byte_position":48,"little_endian_bytes":[0,0],"output":0,"events":[{"kind":"MODEL_RESULT","coordinate":"C10/E13/new_short_cdate","value":0,"type":"u16"}],"type":"u16","downstream":[]},"payload_sha256_short12":"67d36fc9cb07","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E14 case_C10","source_cell":[677,677,"1e2445e11feb"],"edge_definition":[667,667,"3717d9030a7c"],"direction":["parent_private_access_date","new_short_adate"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[189,189,"b9e4c060a3d2"],"window_five":[35,1,0,3,"b9e4c060a3d2"]}],"case":"C10","edge":"E14","typed_payload":{"source":{"object":"LOOKED_INODE.private_idx_info","field":"access_date","slot_relative":null,"byte_width":2},"destination":{"object":"SLOT_BUFFER","field":"adate","slot_relative":18,"byte_width":2},"ordered":["E08","parent_source","access_date"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"},{"key":"access_date","value":0}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"},{"key":"access_date","value":0}],"unvisited":[],"selected_rhs_origin":"E07","first_stop":null,"byte_position":50,"little_endian_bytes":[0,0],"output":0,"events":[{"kind":"MODEL_RESULT","coordinate":"C10/E14/new_short_adate","value":0,"type":"u16"}],"type":"u16","downstream":[]},"payload_sha256_short12":"5b95fe445f51","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]}]}
```

具名作者 MYOS2-LEAD-002-CODEX-EXEC-107　01a2b7af-860a-73c1-9329-14e0f02293ca　01a2b7af-959c-7213-9462-6988be66937b　gpt-6.2-sol / max　UNATTESTED　2026-12-27T21:56:10.067891+08:00。
