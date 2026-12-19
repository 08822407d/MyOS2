---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-TMPFS-INODE-CREATION-208
batch: 208
record_type: 固定源码与普通值模型正文
evidence_class: 阶段 2 固定源普通值、原字节、真实发表回读与历史具名证据
produced_by: gpt-6.2-sol
authored_by: MYOS2-LEAD-002-CODEX-EXEC-68
author_task_id: 01a28cf3-e7d7-7a93-a9b3-5de613fba468
model_per_owner: gpt-6.2-sol / max
client_model: gpt-6.2-sol
client_reasoning_effort: max
backend_attestation: UNATTESTED
publication_assignment: MYOS2-A-X16
date: '2026-12-19'
date_timezone: Asia/Shanghai
phase: 2
base_snapshot: time @ a039d9803ade（短12，固定源码）
release_short12: f29e226b2445
exec_parent_short12: b95a7b943914
read_channel: mixed
read_channel_detail: 本人原生实读和首次 G00，固定 Git 对象与保存的实际 Contents / API Blob。协议旧枚举用 mixed 登记。
status: final
publication_state: LOCAL_CANDIDATE_PENDING_PUBLICATION_AND_AUTHOR_G04
actual_G04: PENDING_POST_PUBLICATION
mainline_acceptance: PENDING_INDEPENDENT_REVIEW
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
inputs_read:
- mykernel/fs/vfs/shmem.c
- mykernel/fs/vfs/inode.c
- mykernel/include/linux/fs/shmem_fs.h
- mykernel/include/uapi/linux/stddef.h
- mykernel/include/linux/fs/fs.h
- mykernel/include/linux/fs/vfs_s_defs.h
- mykernel/include/uapi/linux/stat.h
- mykernel/include/linux/kernel/types.h
- mykernel/include/uapi/asm-generic/posix_types.h
- mykernel/include/linux/kernel/asm-generic/int-ll64.h
- mykernel/mm/vm_map/vm_map_const.h
- mykernel/include/uapi/linux/fcntl.h
- mykernel/include/uapi/asm-generic/errno-base.h
- mykernel/fs/vfs/dcache.c
- mykernel/include/linux/fs/dcache.h
- mykernel/fs/vfs/libfs.c
- mykernel/drivers/char/char_dev.c
- mykernel/block/fops.c
- agent-workspace/lead/MYOS2-LEAD-002/278-kernel-tmpfs-inode-creation-contract.md
- mykernel/scripts/options_flags.cmake
- agent-workspace/lead/MYOS2-LEAD-002/277-kernel-superblock-statfs-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-SUPERBLOCK-STATFS-207-review.md
- snapshots/window-206-210/round-207/state.json
- mykernel/block/bdev.c
- mykernel/lib/list/double_list_types.h
- mykernel/lib/list/double_list_macro.h
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/kernel-superblock-statfs-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/kernel-superblock-statfs.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/evidence.md
- agent-workspace/tasks/00-gpt-task-protocol-v2.md
- agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
- agent-workspace/lead/MYOS2-LEAD-002/275-kernel-dentry-type-state-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-boundaries-07/user-entry-console.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-inode-init-37/inode-init.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-vfs-mutation-gates-58/vfs-mutation-gates.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/kernel-dentry-type-state.md
open_questions:
- R207-01、R207-02、R207-03 各交独审据原笔逐项判定。
- MyOS2:208:U208-01 的活动构建、同一对象、配额时序和可能的字节解释。
- 完整本地 P9、项目运行和活动构建对象待相应证据。
source_versions:
  SH:
    path: mykernel/fs/vfs/shmem.c
    commit_short12: a039d9803ade
    blob_short12: 20c907c2f8d7
    sha256_short12: 3836854e7cc3
    bytes: 12127
    LF: 478
    physical_lines: 479
    channel: 固定 Git Blob
  IN:
    path: mykernel/fs/vfs/inode.c
    commit_short12: a039d9803ade
    blob_short12: a8dd59c50412
    sha256_short12: 02595a62dbee
    bytes: 9874
    LF: 394
    physical_lines: 395
    channel: 固定 Git Blob
  INFO:
    path: mykernel/include/linux/fs/shmem_fs.h
    commit_short12: a039d9803ade
    blob_short12: 30a863142572
    sha256_short12: e36cba13c91c
    bytes: 6045
    LF: 157
    physical_lines: 158
    channel: 固定 Git Blob
  'OFF':
    path: mykernel/include/uapi/linux/stddef.h
    commit_short12: a039d9803ade
    blob_short12: c183d8b445e6
    sha256_short12: b8e9b13ee928
    bytes: 2064
    LF: 59
    physical_lines: 59
    channel: 固定 Git Blob
  FS:
    path: mykernel/include/linux/fs/fs.h
    commit_short12: a039d9803ade
    blob_short12: fe527991618b
    sha256_short12: a05313d1cfc5
    bytes: 121597
    LF: 3508
    physical_lines: 3509
    channel: 固定 Git Blob
  DEF:
    path: mykernel/include/linux/fs/vfs_s_defs.h
    commit_short12: a039d9803ade
    blob_short12: 6d97b78b923b
    sha256_short12: 8705b046f1d9
    bytes: 1114
    LF: 51
    physical_lines: 52
    channel: 固定 Git Blob
  MODE:
    path: mykernel/include/uapi/linux/stat.h
    commit_short12: a039d9803ade
    blob_short12: b5e64e382942
    sha256_short12: 87110b99a8a1
    bytes: 7595
    LF: 188
    physical_lines: 189
    channel: 固定 Git Blob
  TYP:
    path: mykernel/include/linux/kernel/types.h
    commit_short12: a039d9803ade
    blob_short12: ef531baa8317
    sha256_short12: 455ddf978d1c
    bytes: 6524
    LF: 240
    physical_lines: 241
    channel: 固定 Git Blob
  POS:
    path: mykernel/include/uapi/asm-generic/posix_types.h
    commit_short12: a039d9803ade
    blob_short12: 0246766d9a75
    sha256_short12: 7777dfce7eee
    bytes: 2559
    LF: 101
    physical_lines: 102
    channel: 固定 Git Blob
  LL:
    path: mykernel/include/linux/kernel/asm-generic/int-ll64.h
    commit_short12: a039d9803ade
    blob_short12: 101d49bbd30f
    sha256_short12: e169e4f1c4f8
    bytes: 906
    LF: 41
    physical_lines: 42
    channel: 固定 Git Blob
  VM:
    path: mykernel/mm/vm_map/vm_map_const.h
    commit_short12: a039d9803ade
    blob_short12: f4034dc3eeef
    sha256_short12: 257ce00e289c
    bytes: 12346
    LF: 273
    physical_lines: 274
    channel: 固定 Git Blob
  FCTL:
    path: mykernel/include/uapi/linux/fcntl.h
    commit_short12: a039d9803ade
    blob_short12: edc30400f649
    sha256_short12: 60083ea0d967
    bytes: 4258
    LF: 113
    physical_lines: 114
    channel: 固定 Git Blob
  ERR:
    path: mykernel/include/uapi/asm-generic/errno-base.h
    commit_short12: a039d9803ade
    blob_short12: 8705e60aee51
    sha256_short12: 14ba3fde1b5a
    bytes: 1665
    LF: 42
    physical_lines: 42
    channel: 固定 Git Blob
  DC:
    path: mykernel/fs/vfs/dcache.c
    commit_short12: a039d9803ade
    blob_short12: eca8e13627fa
    sha256_short12: c6d0e71c1642
    bytes: 10660
    LF: 424
    physical_lines: 424
    channel: 固定 Git Blob
  DCH:
    path: mykernel/include/linux/fs/dcache.h
    commit_short12: a039d9803ade
    blob_short12: 72fdb5b01968
    sha256_short12: 9c0b60332c9b
    bytes: 13463
    LF: 415
    physical_lines: 416
    channel: 固定 Git Blob
  LIB:
    path: mykernel/fs/vfs/libfs.c
    commit_short12: a039d9803ade
    blob_short12: 42abf318e5f1
    sha256_short12: e3f01f1e2668
    bytes: 6781
    LF: 276
    physical_lines: 277
    channel: 固定 Git Blob
  CHR:
    path: mykernel/drivers/char/char_dev.c
    commit_short12: a039d9803ade
    blob_short12: 3458d28ee4ec
    sha256_short12: bbe1c9a44034
    bytes: 4124
    LF: 188
    physical_lines: 189
    channel: 固定 Git Blob
  BLK:
    path: mykernel/block/fops.c
    commit_short12: a039d9803ade
    blob_short12: 12baf0c076d6
    sha256_short12: 0c656ac75422
    bytes: 7748
    LF: 283
    physical_lines: 284
    channel: 固定 Git Blob
  C278:
    path: agent-workspace/lead/MYOS2-LEAD-002/278-kernel-tmpfs-inode-creation-contract.md
    commit_short12: f29e226b2445
    blob_short12: 8d11722107db
    sha256_short12: 3713126bfad7
    bytes: 60743
    LF: 496
    physical_lines: 496
    channel: 固定 Git Blob
  TC1:
    path: mykernel/scripts/options_flags.cmake
    commit_short12: a039d9803ade
    blob_short12: 6019436417ad
    sha256_short12: 67d64e8ae02f
    bytes: 2658
    LF: 84
    physical_lines: 85
    channel: 固定 Git Blob
  C277:
    path: agent-workspace/lead/MYOS2-LEAD-002/277-kernel-superblock-statfs-contract.md
    commit_short12: 70b7e93051d2
    blob_short12: b83b372700b6
    sha256_short12: 01d073fd97c1
    bytes: 44688
    LF: 514
    physical_lines: 514
    channel: 固定 Git Blob
  I207:
    path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-SUPERBLOCK-STATFS-207-review.md
    commit_short12: f29e226b2445
    published_blob_short12: 3056d3feb7d0
    embedded_outer_lines:
    - 87
    - 408
    sha256_short12: 643094b06afe
    bytes: 33564
    LF: 322
    physical_lines: 322
    channel: 发表原件内逐字嵌入
  AD207:
    path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-SUPERBLOCK-STATFS-207-review.md
    commit_short12: f29e226b2445
    blob_short12: 3056d3feb7d0
    sha256_short12: cee02cbdfbc7
    bytes: 38266
    LF: 408
    physical_lines: 408
    channel: 固定 Git Blob
  ADOPT207:
    path: snapshots/window-206-210/round-207/state.json
    sha256_short12: 7cfc60fecd0b
    bytes: 28983
    LF: 502
    physical_lines: 502
    channel: 本机留存原件
  BD:
    path: mykernel/block/bdev.c
    commit_short12: a039d9803ade
    blob_short12: 8f675b9d5573
    sha256_short12: 3f5fe8bc1c48
    bytes: 9504
    LF: 383
    physical_lines: 384
    channel: 固定 Git Blob
  LH:
    path: mykernel/lib/list/double_list_types.h
    commit_short12: a039d9803ade
    blob_short12: 2ef93df3fe63
    sha256_short12: d457017a2713
    bytes: 309
    LF: 17
    physical_lines: 18
    channel: 固定 Git Blob
  LM:
    path: mykernel/lib/list/double_list_macro.h
    commit_short12: a039d9803ade
    blob_short12: 985a8262e578
    sha256_short12: 388692fb26f5
    bytes: 13145
    LF: 352
    physical_lines: 353
    channel: 固定 Git Blob
  A207:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/facts-and-boundaries.yaml
    commit_short12: b95a7b943914
    blob_short12: f06b2acff7a7
    sha256_short12: 2ab537cf8d17
    bytes: 227081
    LF: 2452
    physical_lines: 2452
    channel: 固定 Git Blob
  B207:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/kernel-superblock-statfs-paths.dot
    commit_short12: b95a7b943914
    blob_short12: 6cfcfdb6a9ce
    sha256_short12: bdfa5e6214b2
    bytes: 236315
    LF: 2435
    physical_lines: 2435
    channel: 固定 Git Blob
  T207:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/kernel-superblock-statfs.md
    commit_short12: b95a7b943914
    blob_short12: 2ce5090fcf1f
    sha256_short12: 64758fe8a4bd
    bytes: 50359
    LF: 2080
    physical_lines: 2080
    channel: 固定 Git Blob
  M207:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/MANIFEST.md
    commit_short12: b95a7b943914
    blob_short12: 50728ad49669
    sha256_short12: c92b0385e43d
    bytes: 27281
    LF: 1046
    physical_lines: 1046
    channel: 固定 Git Blob
  E207:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/evidence.md
    commit_short12: b95a7b943914
    blob_short12: 1aecb722bba6
    sha256_short12: 1095eef85560
    bytes: 44013
    LF: 1478
    physical_lines: 1478
    channel: 固定 Git Blob
  PRO:
    path: agent-workspace/tasks/00-gpt-task-protocol-v2.md
    commit_short12: 70b7e93051d2
    blob_short12: ebb0e304cf48
    sha256_short12: 3a38f239f4a8
    bytes: 10239
    LF: 117
    physical_lines: 117
    channel: 固定 Git Blob
  WO:
    path: agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
    commit_short12: 70b7e93051d2
    blob_short12: ddc6117ded77
    sha256_short12: 199d80aca4e3
    bytes: 90690
    LF: 610
    physical_lines: 610
    channel: 固定 Git Blob
  C275:
    path: agent-workspace/lead/MYOS2-LEAD-002/275-kernel-dentry-type-state-contract.md
    commit_short12: 70b7e93051d2
    blob_short12: 7dd1722e9a0c
    sha256_short12: 92554b1c1a81
    bytes: 73236
    LF: 393
    physical_lines: 393
    channel: 固定 Git Blob
  OLD07:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-boundaries-07/user-entry-console.md
    commit_short12: b95a7b943914
    blob_short12: a208e4ed3c0c
    sha256_short12: fa1fe54983e4
    bytes: 35046
    LF: 429
    physical_lines: 429
    channel: 固定 Git Blob
  OLD37:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-inode-init-37/inode-init.md
    commit_short12: b95a7b943914
    blob_short12: 4cc57ac8cb17
    sha256_short12: 45178360f477
    bytes: 26148
    LF: 298
    physical_lines: 298
    channel: 固定 Git Blob
  OLD58:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-vfs-mutation-gates-58/vfs-mutation-gates.md
    commit_short12: b95a7b943914
    blob_short12: c2b1c472569e
    sha256_short12: b85bbd969d77
    bytes: 17480
    LF: 149
    physical_lines: 149
    channel: 固定 Git Blob
  OLD205:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/kernel-dentry-type-state.md
    commit_short12: b95a7b943914
    blob_short12: 897f1fe3a313
    sha256_short12: 580f6af1e807
    bytes: 66892
    LF: 103
    physical_lines: 103
    channel: 固定 Git Blob
source_ranges:
- source: SH
  lines:
  - 66
  - 67
  sha256_short12: 3826e9289426
  bytes: 96
  LF: 2
  kind: 使用点
  used_for: 目录模拟大小
- source: SH
  lines:
  - 101
  - 104
  sha256_short12: f9f15c71abd5
  bytes: 86
  LF: 4
  kind: 使用点
  used_for: 超级块私有对象转换
- source: SH
  lines:
  - 107
  - 111
  sha256_short12: 5eef513146fb
  bytes: 241
  LF: 5
  kind: 使用点
  used_for: 选用表和类型表的实体声明
- source: SH
  lines:
  - 114
  - 120
  sha256_short12: e9e869fe6fa2
  bytes: 148
  LF: 7
  kind: 导航
  used_for: 失败配额函数定义
- source: SH
  lines:
  - 116
  - 119
  sha256_short12: 7e82b340d681
  bytes: 96
  LF: 4
  kind: 使用点
  used_for: 读取 max_inodes 和唯一配额 ++
- source: SH
  lines:
  - 122
  - 157
  sha256_short12: fd15643f34ce
  bytes: 950
  LF: 36
  kind: 导航
  used_for: 构造器完整定义
- source: SH
  lines:
  - 122
  - 130
  sha256_short12: 73962366b0ab
  bytes: 245
  LF: 9
  kind: 使用点
  used_for: 构造器类型、私有指针、夹具调用和返回守卫
- source: SH
  lines:
  - 131
  - 136
  sha256_short12: a2e2543e9d26
  bytes: 188
  LF: 6
  kind: 使用点
  used_for: 子模式与块数、私有前缀的三笔行为
- source: SH
  lines:
  - 138
  - 146
  sha256_short12: c35bc184e132
  bytes: 249
  LF: 9
  kind: 使用点
  used_for: 模式分类、特殊委托与普通表
- source: SH
  lines:
  - 147
  - 156
  sha256_short12: 58e7d7718bdb
  bytes: 265
  LF: 10
  kind: 使用点
  used_for: 目录子大小与方法表、失败和返回
- source: SH
  lines:
  - 181
  - 199
  sha256_short12: 5e1720da1986
  bytes: 455
  LF: 19
  kind: 导航
  used_for: 目录 mknod 的完整定义与标签
- source: SH
  lines:
  - 185
  - 188
  sha256_short12: 393a06f14757
  bytes: 104
  LF: 4
  kind: 使用点
  used_for: -ENOSPC 初始化、父的 sb 与构造实参
- source: SH
  lines:
  - 189
  - 195
  sha256_short12: 5d4d033a9661
  bytes: 211
  LF: 7
  kind: 使用点
  used_for: 成功后的 error、父对象、发布、dget、回返
- source: SH
  lines:
  - 196
  - 199
  sha256_short12: a474887f1f71
  bytes: 41
  LF: 4
  kind: 使用点
  used_for: return 后的 out_iput 及本控制流边界
- source: SH
  lines:
  - 201
  - 206
  sha256_short12: ed1d2654bfc8
  bytes: 154
  LF: 6
  kind: 使用点
  used_for: mkdir 定义及内部包装
- source: SH
  lines:
  - 208
  - 211
  sha256_short12: f2535f6c21a1
  bytes: 127
  LF: 4
  kind: 使用点
  used_for: create 定义及直接返回
- source: SH
  lines:
  - 369
  - 379
  sha256_short12: 3c622a7752af
  bytes: 407
  LF: 11
  kind: 使用点
  used_for: shmem_file_operations 实体及注释成员
- source: SH
  lines:
  - 381
  - 384
  sha256_short12: 05c5d9a17725
  bytes: 115
  LF: 4
  kind: 使用点
  used_for: shmem_inode_operations 实体及注释成员
- source: SH
  lines:
  - 386
  - 394
  sha256_short12: c6589cb6d97a
  bytes: 241
  LF: 9
  kind: 使用点
  used_for: 目录表三方法与分类所用 lookup
- source: SH
  lines:
  - 396
  - 404
  sha256_short12: 10547a74f911
  bytes: 240
  LF: 9
  kind: 使用点
  used_for: 特殊 inode 表实体及注释成员
- source: IN
  lines:
  - 378
  - 395
  sha256_short12: 3dba71ca3ccf
  bytes: 484
  LF: 17
  kind: 导航
  used_for: 特殊 inode 函数完整定义及尾行
- source: IN
  lines:
  - 380
  - 386
  sha256_short12: 662bba908da2
  bytes: 186
  LF: 7
  kind: 使用点
  used_for: 模式再写、字符和块设备表、dev 透传
- source: IN
  lines:
  - 388
  - 394
  sha256_short12: 7b5dca9b3bd0
  bytes: 226
  LF: 7
  kind: 使用点
  used_for: FIFO 注释、套接字空语句与另一分支
- source: INFO
  lines:
  - 18
  - 31
  sha256_short12: 2f1bdafc81ee
  bytes: 641
  LF: 14
  kind: 使用点
  used_for: 活的五个前缀字段及嵌入成员
- source: INFO
  lines:
  - 33
  - 39
  sha256_short12: 29414f4608a4
  bytes: 425
  LF: 7
  kind: 使用点
  used_for: 超级块私有区两项 inode 配额
- source: INFO
  lines:
  - 52
  - 55
  sha256_short12: 9285ebbac70b
  bytes: 127
  LF: 4
  kind: 使用点
  used_for: 容器转换定义与返回
- source: 'OFF'
  lines:
  - 9
  - 13
  sha256_short12: f4b64cd6dc11
  bytes: 264
  LF: 5
  kind: 使用点
  used_for: container_of 的指针换算关系
- source: FS
  lines:
  - 549
  - 553
  sha256_short12: 38f488c7eddc
  bytes: 101
  LF: 5
  kind: 使用点
  used_for: mode 与两项投影以外的辅助标志类型
- source: FS
  lines:
  - 560
  - 562
  sha256_short12: 79df3e82c6e8
  bytes: 78
  LF: 3
  kind: 使用点
  used_for: inode 表与所在超级块
- source: FS
  lines:
  - 581
  - 590
  sha256_short12: 86f51b3f4865
  bytes: 267
  LF: 10
  kind: 使用点
  used_for: rdev、size、blocks 的声明
- source: FS
  lines:
  - 629
  - 632
  sha256_short12: bb50ca5c7635
  bytes: 118
  LF: 4
  kind: 使用点
  used_for: 文件方法表指针所在联合
- source: FS
  lines:
  - 1383
  - 1383
  sha256_short12: 7d17dcdb8033
  bytes: 51
  LF: 1
  kind: 使用点
  used_for: s_fs_info 的声明
- source: FS
  lines:
  - 1910
  - 1911
  sha256_short12: a185258b522a
  bytes: 96
  LF: 2
  kind: 使用点
  used_for: 目录分类所用 lookup
- source: FS
  lines:
  - 1918
  - 1924
  sha256_short12: 16a2d7284347
  bytes: 362
  LF: 7
  kind: 使用点
  used_for: 三项回调类型和形参
- source: FS
  lines:
  - 2600
  - 2601
  sha256_short12: 514e515fb1b2
  bytes: 78
  LF: 2
  kind: 使用点
  used_for: 字符及块设备表外部类型
- source: FS
  lines:
  - 2632
  - 2632
  sha256_short12: c438ef2e06da
  bytes: 60
  LF: 1
  kind: 使用点
  used_for: 特殊 inode 委托接口
- source: FS
  lines:
  - 3235
  - 3235
  sha256_short12: d13a6f3d09e4
  bytes: 48
  LF: 1
  kind: 使用点
  used_for: 目录文件表的公开声明
- source: DEF
  lines:
  - 19
  - 30
  sha256_short12: 30afa041e414
  bytes: 302
  LF: 12
  kind: 使用点
  used_for: inode_s、inode_ops_s、file_ops_s 及 fs_type_s 的类型名
- source: MODE
  lines:
  - 7
  - 26
  sha256_short12: 211fe3c0d2f6
  bytes: 997
  LF: 20
  kind: 使用点
  used_for: 有条件的模式常量、掩码及类型谓词
- source: TYP
  lines:
  - 29
  - 35
  sha256_short12: a69864ac5187
  bytes: 201
  LF: 7
  kind: 使用点
  used_for: dev_t 与 umode_t
- source: TYP
  lines:
  - 62
  - 62
  sha256_short12: 90aad84e656f
  bytes: 36
  LF: 1
  kind: 使用点
  used_for: loff_t 别名
- source: TYP
  lines:
  - 103
  - 105
  sha256_short12: 6feb14cf9eda
  bytes: 96
  LF: 3
  kind: 使用点
  used_for: 辅助无符号值类型
- source: TYP
  lines:
  - 144
  - 149
  sha256_short12: 513a9c6ab24c
  bytes: 112
  LF: 6
  kind: 使用点
  used_for: blkcnt_t 及 pgoff_t
- source: POS
  lines:
  - 89
  - 89
  sha256_short12: 05335d4d6768
  bytes: 38
  LF: 1
  kind: 使用点
  used_for: __kernel_loff_t 类型
- source: LL
  lines:
  - 19
  - 19
  sha256_short12: 6a95b7c2b4c7
  bytes: 21
  LF: 1
  kind: 使用点
  used_for: u32 类型中间名
- source: VM
  lines:
  - 105
  - 105
  sha256_short12: 123c0f0c4720
  bytes: 76
  LF: 1
  kind: 使用点
  used_for: VM_NORESERVE 操作数
- source: FCTL
  lines:
  - 41
  - 41
  sha256_short12: 85d050aad46a
  bytes: 73
  LF: 1
  kind: 使用点
  used_for: F_SEAL_SEAL 普通常量
- source: ERR
  lines:
  - 34
  - 34
  sha256_short12: b1edc8d5a8a2
  bytes: 50
  LF: 1
  kind: 使用点
  used_for: 整数 ENOSPC
- source: DC
  lines:
  - 287
  - 297
  sha256_short12: 4feb80300d14
  bytes: 271
  LF: 11
  kind: 使用点
  used_for: d_inode 和投影外 d_flags 的赋值顺序
- source: DC
  lines:
  - 292
  - 292
  sha256_short12: 2adda6e0c8d9
  bytes: 26
  LF: 1
  kind: 使用点
  used_for: d_inode 精确写点
- source: DC
  lines:
  - 299
  - 328
  sha256_short12: 1d6f75167b4e
  bytes: 654
  LF: 30
  kind: 使用点
  used_for: 分类助手正常边界
- source: DC
  lines:
  - 330
  - 334
  sha256_short12: 5ca2e1b32192
  bytes: 165
  LF: 5
  kind: 使用点
  used_for: 两助手次序
- source: DC
  lines:
  - 351
  - 360
  sha256_short12: 6a318fbab26d
  bytes: 266
  LF: 10
  kind: 使用点
  used_for: void 接口与非空守卫
- source: DCH
  lines:
  - 69
  - 81
  sha256_short12: 3ec795072c63
  bytes: 581
  LF: 13
  kind: 使用点
  used_for: d_flags、父、d_inode 与 d_sb 的类型
- source: DCH
  lines:
  - 281
  - 286
  sha256_short12: be0d20f1859f
  bytes: 128
  LF: 6
  kind: 使用点
  used_for: 返回具名 dentry 与注释中的计数
- source: LIB
  lines:
  - 266
  - 273
  sha256_short12: 7df062f4326f
  bytes: 226
  LF: 8
  kind: 使用点
  used_for: simple_dir_operations 实体
- source: CHR
  lines:
  - 95
  - 98
  sha256_short12: 88b03562a996
  bytes: 83
  LF: 4
  kind: 使用点
  used_for: def_chr_fops 实体
- source: BLK
  lines:
  - 268
  - 271
  sha256_short12: cf429a84f005
  bytes: 113
  LF: 4
  kind: 使用点
  used_for: def_blk_fops 实体与观察到的起始成员
- source: C278
  lines:
  - 389
  - 395
  sha256_short12: 41c20bc412b8
  bytes: 4648
  LF: 7
  kind: 使用点
  used_for: 模型、夹具和记数约定
- source: C278
  lines:
  - 397
  - 409
  sha256_short12: 4e72461aa93b
  bytes: 1419
  LF: 13
  kind: 使用点
  used_for: N 七案的实际输入
- source: C278
  lines:
  - 411
  - 422
  sha256_short12: 0c023a2ba2b0
  bytes: 1882
  LF: 12
  kind: 使用点
  used_for: W 六案与发布边界
- source: C278
  lines:
  - 424
  - 439
  sha256_short12: f97847cafe32
  bytes: 2220
  LF: 16
  kind: 使用点
  used_for: S 时序及两路独立约定
- source: C278
  lines:
  - 441
  - 447
  sha256_short12: b0802e07c040
  bytes: 1787
  LF: 7
  kind: 使用点
  used_for: 拓扑、记录与抽样
- source: TC1
  lines:
  - 57
  - 70
  sha256_short12: 094eff190e52
  bytes: 402
  LF: 14
  kind: 使用点
  used_for: 声明宏的配置文本依据
- source: FS
  lines:
  - 2997
  - 2997
  sha256_short12: 0a640267fae8
  bytes: 47
  LF: 1
  kind: 使用点
  used_for: new_inode 的外部返回类型
- source: C278
  lines:
  - 449
  - 457
  sha256_short12: 231f6f9e456d
  bytes: 8661
  LF: 9
  kind: 使用点
  used_for: R207 三项独立补正及复核条件
- source: C277
  lines:
  - 434
  - 448
  sha256_short12: c2350d3c896f
  bytes: 4427
  LF: 15
  kind: 使用点
  used_for: 两类旧表与 F01–F03 供应条件
- source: C277
  lines:
  - 483
  - 483
  sha256_short12: cb9336dd68f6
  bytes: 1180
  LF: 1
  kind: 使用点
  used_for: 旧清单协议要求
- source: I207
  lines:
  - 71
  - 85
  sha256_short12: 67284b7beba1
  bytes: 5945
  LF: 15
  kind: 使用点
  used_for: 旧技术通过范围及三项原判、判闭条件
- source: I207
  lines:
  - 314
  - 316
  sha256_short12: 51388e1ca6f2
  bytes: 285
  LF: 3
  kind: 使用点
  used_for: 三项具名开放
- source: AD207
  lines:
  - 77
  - 83
  sha256_short12: 52062bd85b9a
  bytes: 1613
  LF: 7
  kind: 使用点
  used_for: X16 采纳及原作者停笔
- source: AD207
  lines:
  - 161
  - 171
  sha256_short12: 6517fa3e5343
  bytes: 5384
  LF: 11
  kind: 使用点
  used_for: 三项原判与判闭条件的实发外层
- source: AD207
  lines:
  - 400
  - 402
  sha256_short12: 51388e1ca6f2
  bytes: 285
  LF: 3
  kind: 使用点
  used_for: 三项开放实发签署
- source: ADOPT207
  lines:
  - 303
  - 323
  sha256_short12: c2036962c7f4
  bytes: 2119
  LF: 21
  kind: 使用点
  used_for: 本机 mainline_verdict 与 I207 对齐
- source: FS
  lines:
  - 2312
  - 2342
  sha256_short12: fac4f9dac56b
  bytes: 1145
  LF: 31
  kind: 导航
  used_for: 两个类型表共用的完整类型声明
- source: FS
  lines:
  - 2313
  - 2313
  sha256_short12: cbe156cd21f3
  bytes: 61
  LF: 1
  kind: 使用点
  used_for: 原遗漏的 read_super 成员类型
- source: FS
  lines:
  - 2316
  - 2331
  sha256_short12: 844250294d48
  bytes: 715
  LF: 16
  kind: 使用点
  used_for: 其余七项活动成员与 FS_USERNS_MOUNT 取值
- source: BD
  lines:
  - 76
  - 82
  sha256_short12: d7d3483f1f57
  bytes: 218
  LF: 7
  kind: 使用点
  used_for: bdev_sops statfs 注释与活动成员
- source: BD
  lines:
  - 99
  - 104
  sha256_short12: e9e3a55f2f84
  bytes: 176
  LF: 6
  kind: 使用点
  used_for: bd_type 的四项显式初始化
- source: SH
  lines:
  - 431
  - 437
  sha256_short12: bc4aa11ad691
  bytes: 188
  LF: 7
  kind: 使用点
  used_for: shmem_fs_type 的四项显式初始化及 owner 注释
- source: LH
  lines:
  - 8
  - 16
  sha256_short12: b2fbe231f21b
  bytes: 116
  LF: 9
  kind: 使用点
  used_for: 两层链表头活字段
- source: LM
  lines:
  - 5
  - 12
  sha256_short12: 52965108e9cf
  bytes: 173
  LF: 8
  kind: 使用点
  used_for: LIST_HEADER_INIT 和 LIST_INIT 的展开
- source: LIB
  lines:
  - 50
  - 62
  sha256_short12: 8411b4601d46
  bytes: 404
  LF: 13
  kind: 使用点
  used_for: 有效根与委托边界上下文
- source: LIB
  lines:
  - 60
  - 60
  sha256_short12: 93966f6ecd8d
  bytes: 45
  LF: 1
  kind: 使用点
  used_for: 未知原模式的实际赋值
- source: MODE
  lines:
  - 13
  - 13
  sha256_short12: f99302178a8d
  bytes: 53
  LF: 1
  kind: 使用点
  used_for: S_IFDIR
- source: MODE
  lines:
  - 29
  - 30
  sha256_short12: f1907cee8214
  bytes: 102
  LF: 2
  kind: 使用点
  used_for: 读写权限位
- source: TYP
  lines:
  - 35
  - 35
  sha256_short12: 1a5635b751cd
  bytes: 33
  LF: 1
  kind: 使用点
  used_for: umode_t
- source: TYP
  lines:
  - 105
  - 105
  sha256_short12: b5c8f805b86d
  bytes: 32
  LF: 1
  kind: 使用点
  used_for: 聚合头 count 的 ulong
- source: A207
  lines:
  - 2164
  - 2184
  sha256_short12: ce26f13ec306
  bytes: 400
  LF: 21
  kind: 使用点
  used_for: A 旧 bd_type 清单
- source: A207
  lines:
  - 2185
  - 2208
  sha256_short12: 3cd573ab58d8
  bytes: 438
  LF: 24
  kind: 使用点
  used_for: A 旧 shmem_fs_type 清单
- source: B207
  lines:
  - 2167
  - 2187
  sha256_short12: 18d3feb13fcf
  bytes: 463
  LF: 21
  kind: 使用点
  used_for: B 旧 bd_type 清单
- source: B207
  lines:
  - 2188
  - 2211
  sha256_short12: 56b0aa30a1fe
  bytes: 510
  LF: 24
  kind: 使用点
  used_for: B 旧 shmem_fs_type 清单
- source: T207
  lines:
  - 695
  - 703
  sha256_short12: f537d70e06ac
  bytes: 166
  LF: 9
  kind: 使用点
  used_for: 旧正文对类型成员的用处和漏位
- source: T207
  lines:
  - 1994
  - 2007
  sha256_short12: 59b2281dfcb6
  bytes: 2613
  LF: 14
  kind: 使用点
  used_for: 旧两表叙述、根模式用词
- source: T207
  lines:
  - 2071
  - 2078
  sha256_short12: f33f8a1204c7
  bytes: 470
  LF: 8
  kind: 使用点
  used_for: 旧报告分母及图汇总
- source: M207
  lines:
  - 23
  - 24
  sha256_short12: 753c593e4fec
  bytes: 129
  LF: 2
  kind: 使用点
  used_for: 作者实际读取通道
- source: M207
  lines:
  - 340
  - 366
  sha256_short12: ec067d304c66
  bytes: 397
  LF: 27
  kind: 使用点
  used_for: 旧协议用处绕过 P3/P4/P5
- source: M207
  lines:
  - 846
  - 851
  sha256_short12: fee84efeb630
  bytes: 576
  LF: 6
  kind: 使用点
  used_for: 旧 P1–P6 的实值及 P4 错写
- source: E207
  lines:
  - 1284
  - 1360
  sha256_short12: 837a388b5d52
  bytes: 2587
  LF: 77
  kind: 使用点
  used_for: 六个旧 P2 引文原字节，有别于新窗
- source: E207
  lines:
  - 1362
  - 1400
  sha256_short12: 01a1ed2be616
  bytes: 1385
  LF: 39
  kind: 使用点
  used_for: 三组原金丝雀
- source: E207
  lines:
  - 1427
  - 1429
  sha256_short12: 7eaabfe8a372
  bytes: 564
  LF: 3
  kind: 使用点
  used_for: 旧证据 F01–03 指针和各案直接数
- source: PRO
  lines:
  - 34
  - 42
  sha256_short12: 164ddb535bd5
  bytes: 1133
  LF: 9
  kind: 使用点
  used_for: P3 通道、回退、目录和历史分支条件
- source: PRO
  lines:
  - 44
  - 46
  sha256_short12: 8f6bf8791383
  bytes: 323
  LF: 3
  kind: 使用点
  used_for: P4 全局负向表述及配置前置
- source: PRO
  lines:
  - 48
  - 53
  sha256_short12: 6226f621f045
  bytes: 592
  LF: 6
  kind: 使用点
  used_for: P5 外部出处条件
- source: PRO
  lines:
  - 82
  - 82
  sha256_short12: 8d2ba85609cd
  bytes: 57
  LF: 1
  kind: 使用点
  used_for: P9 第 4 项为物理行端点
- source: WO
  lines:
  - 541
  - 549
  sha256_short12: b009a87ca8d5
  bytes: 1308
  LF: 9
  kind: 使用点
  used_for: 第 28 条声明与配置定位的计数分类
- source: TC1
  lines:
  - 7
  - 9
  sha256_short12: 735e1d7cb0d2
  bytes: 51
  LF: 3
  kind: 使用点
  used_for: ARCH 的默认设定位于条件内
- source: TC1
  lines:
  - 38
  - 51
  sha256_short12: eaf96b23d2b0
  bytes: 320
  LF: 14
  kind: 使用点
  used_for: C 编译设置所在文本条件及 LP64 假定依据
- source: TC1
  lines:
  - 57
  - 70
  sha256_short12: 094eff190e52
  bytes: 402
  LF: 14
  kind: 使用点
  used_for: x86-64 和 __KERNEL__ 的选项来源
- source: C275
  lines:
  - 237
  - 239
  sha256_short12: 7ba741255f03
  bytes: 4157
  LF: 3
  kind: 使用点
  used_for: 205 的正常发布链边界
- source: OLD07
  lines:
  - 257
  - 266
  sha256_short12: d2faa6c704bb
  bytes: 637
  LF: 10
  kind: 使用点
  used_for: 07 的字符设备调用端边界
- source: OLD37
  lines:
  - 260
  - 262
  sha256_short12: f77f048034a6
  bytes: 574
  LF: 3
  kind: 使用点
  used_for: 37 的 new_inode 与 FAT 题界
- source: OLD58
  lines:
  - 111
  - 111
  sha256_short12: 141c8ece65ef
  bytes: 663
  LF: 1
  kind: 使用点
  used_for: 58 的上游目录准入
- source: OLD205
  lines:
  - 67
  - 67
  sha256_short12: 333e8d70c5d7
  bytes: 1201
  LF: 1
  kind: 使用点
  used_for: 205 的 tmpfs 调用边
- source: I207
  lines:
  - 128
  - 130
  sha256_short12: e48e6be97683
  bytes: 1452
  LF: 3
  kind: 使用点
  used_for: 207 的表和根范围
- source: PRO
  lines:
  - 22
  - 32
  sha256_short12: 9b2b2a2f6711
  bytes: 890
  LF: 11
  kind: 使用点
  used_for: 六窗原字节格式
- source: PRO
  lines:
  - 55
  - 64
  sha256_short12: 5dc82666c4dc
  bytes: 603
  LF: 10
  kind: 使用点
  used_for: P6 三项及正文计数
- source: C278
  lines:
  - 315
  - 322
  sha256_short12: 70d5adb38f88
  bytes: 871
  LF: 8
  kind: 使用点
  used_for: 六个窗口原设计锚及短摘要
- source: C278
  lines:
  - 473
  - 473
  sha256_short12: 84435ea918ab
  bytes: 917
  LF: 1
  kind: 使用点
  used_for: 六窗位置与分类
source_quote_links:
  V1: evidence.md#v1
  V2: evidence.md#v2
  V3: evidence.md#v3
  V4: evidence.md#v4
  V5: evidence.md#v5
  V6: evidence.md#v6
totals:
  N:
    operations: 7
    explicit_writes: 36
    explicit_changes: 30
    explicit_equal: 6
    range_calls: 5
    range_calls_with_named_change: 5
    range_calls_without_named_change: 0
    range_effects: 25
    range_effect_changes: 25
    range_effect_equal: 0
    terminal_slots: 76
    terminal_written: 48
    terminal_net_changes: 47
    terminal_never_written: 28
    terminal_written_equal: 1
    mode_rewrites: 3
    child_size_writes: 1
    parent_size_writes: 0
    d_inode_writes: 0
    free_inodes_writes: 1
  W:
    operations: 6
    explicit_writes: 38
    explicit_changes: 35
    explicit_equal: 3
    range_calls: 4
    range_calls_with_named_change: 4
    range_calls_without_named_change: 0
    range_effects: 20
    range_effect_changes: 20
    range_effect_equal: 0
    terminal_slots: 68
    terminal_written: 48
    terminal_net_changes: 47
    terminal_never_written: 20
    terminal_written_equal: 1
    mode_rewrites: 2
    child_size_writes: 1
    parent_size_writes: 4
    d_inode_writes: 4
    free_inodes_writes: 1
  S:
    operations: 6
    explicit_writes: 38
    explicit_changes: 35
    explicit_equal: 3
    range_calls: 4
    range_calls_with_named_change: 4
    range_calls_without_named_change: 0
    range_effects: 20
    range_effect_changes: 20
    range_effect_equal: 0
    terminal_slots: 56
    terminal_written: 46
    terminal_net_changes: 45
    terminal_never_written: 10
    terminal_written_equal: 1
    mode_rewrites: 2
    child_size_writes: 1
    parent_size_writes: 4
    d_inode_writes: 4
    free_inodes_writes: 1
  all:
    operations: 19
    explicit_writes: 112
    explicit_changes: 100
    explicit_equal: 12
    range_calls: 13
    range_calls_with_named_change: 13
    range_calls_without_named_change: 0
    range_effects: 65
    range_effect_changes: 65
    range_effect_equal: 0
    terminal_slots: 200
    terminal_written: 142
    terminal_net_changes: 139
    terminal_never_written: 58
    terminal_written_equal: 3
    mode_rewrites: 7
    child_size_writes: 3
    parent_size_writes: 8
    d_inode_writes: 8
    free_inodes_writes: 3
graph_totals:
  cells: 48
  positive: 21
  zero: 27
  traversals: 21
graph_sample_totals:
  cells: 24
  positive: 9
  zero: 15
  traversals: 9
parent_size_deltas:
  P:
    at_parent_role_start: 60
    final: 100
    success_publications: 2
    difference: 40
    unit: 20
  H:
    at_parent_role_start: 40
    final: 60
    success_publications: 1
    difference: 20
    unit: 20
  Q:
    at_parent_role_start: 80
    final: 100
    success_publications: 1
    difference: 20
    unit: 20
quota_deltas:
  A:
    initial: 5
    final: 6
    qualified_failure_count: 1
    difference: 1
  B:
    initial: 7
    final: 7
    qualified_failure_count: 0
    difference: 0
D00_208:
- R207-01
- R207-02
- R207-03
D208_author_freeze:
- 69
- 3
- 58
correction_locations:
  A:
    R207_01:
      file: facts-and-boundaries.yaml
      lines:
      - 1881
      - 2017
      sha256_short12: b9f916f3c346
      bytes: 3561
      LF: 137
    R207_02:
      file: facts-and-boundaries.yaml
      lines:
      - 2018
      - 2114
      sha256_short12: 4952f9d40e84
      bytes: 2485
      LF: 97
  B:
    R207_01:
      file: kernel-tmpfs-inode-creation-paths.dot
      lines:
      - 1881
      - 2017
      sha256_short12: 22215feb2da2
      bytes: 3972
      LF: 137
    R207_02:
      file: kernel-tmpfs-inode-creation-paths.dot
      lines:
      - 2018
      - 2114
      sha256_short12: a6dbb3ea19c7
      bytes: 2776
      LF: 97
---

# tmpfs 创建子 inode、发布目录项和记录配额

固定源码中，构造器先完成子 inode 的字段和方法表设置。目录方法取到非空返回后，先把父目录的模拟大小加 20，再写目录项的子指针。取到空指针时，目录方法返回 -28。构造器在失败分支读取所传超级块的配额，`max_inodes` 非零时让同一对象的 `free_inodes` 加 1。S4 的 A 从 5 到 6，S5 的 B 保留 7。[SH](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/shmem.c#L114-L120) [SH](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/shmem.c#L185-L195) [DC](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c#L292)

N 组调用构造器本身，W 组各从新夹具调用目录方法，S 组六步共享两份已有配额和父目录。207 的伪文件系统根模式继续用其自身夹具的未知前值。07 审过字符设备用例，37 处理 FAT 分配，58 追上游准入，205 已查正常目录项发布链，本批从 tmpfs 目录表或构造入口开始。[OLD07](https://github.com/08822407d/MyOS2/blob/b95a7b943914/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-boundaries-07/user-entry-console.md#L257-L266) [OLD37](https://github.com/08822407d/MyOS2/blob/b95a7b943914/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-inode-init-37/inode-init.md#L260-L262) [OLD58](https://github.com/08822407d/MyOS2/blob/b95a7b943914/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-vfs-mutation-gates-58/vfs-mutation-gates.md#L111) [C275](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/lead/MYOS2-LEAD-002/275-kernel-dentry-type-state-contract.md#L237-L239) [OLD205](https://github.com/08822407d/MyOS2/blob/b95a7b943914/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/kernel-dentry-type-state.md#L67) [I207](https://github.com/08822407d/MyOS2/blob/f29e226b2445/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-SUPERBLOCK-STATFS-207-review.md#L214-L216)

## 子对象的字段和顺序

入口 `shmem_get_inode(sb, dir, mode, dev, flags)` 取 `s_fs_info`，委托 `new_inode(sb)`。非空时先写 `i_mode`、清 `i_blocks`，然后用嵌入成员取回私有容器。清零范围是从容器首址到内嵌 `vfs_inode` 首址的半开区间，源长度为两地址的 `char *` 差。具名五槽按 seals、flags、alloced、swapped、fallocend 排列，初值 7/0x40/3/4/5，范围写后 0/0/0/0/0，随后显式写 seals=1、flags=输入与 0x00200000 的交集。该次范围写与五个具名效果分别登记。[SH](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/shmem.c#L122-L157) [INFO](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/shmem_fs.h#L18-L31) [INFO](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/shmem_fs.h#L52-L55) [OFF](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/linux/stddef.h#L9-L13) [FCTL](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/linux/fcntl.h#L41) [VM](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/mm/vm_map/vm_map_const.h#L105)

`mode & S_IFMT` 选择 inode 表和文件表。普通文件取 shmem_inode_operations 与 shmem_file_operations，目录取 shmem_dir_inode_operations 与 simple_dir_operations，子目录初建时 `i_size=2*20=40`。字符和块设备先取 shmem_special_inode_operations，再在特殊助手中重写相同 mode、选各自的设备文件表并保存单个 dev_t 参数。套接字命中空语句，保留 F0、0x55 和大小 321，模式仍有第二次等值写。MODE L7 有宏守卫，CMake 源有 __KERNEL__ 的普通文本选项。类型、成员签名、实体初始化器和地址使用点见 A/B 的 source_ranges 和 operation_tables。[SH](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/shmem.c#L138-L156) [IN](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/inode.c#L378-L395) [MODE](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/linux/stat.h#L7-L26) [TC1](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L57-L70) [SH](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/shmem.c#L386-L394) [LIB](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/libfs.c#L266-L273) [FS](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L1918-L1924) [CHR](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/char/char_dev.c#L95-L98) [BLK](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/fops.c#L268-L271)

## 目录回调的直接效果

create 和 mkdir 分别按位并入 S_IFREG 与 S_IFDIR，设备参数取 0。mknod 按实参透传 mode 和 dev，三路均由 shmem_mknod 给构造器 VM_NORESERVE。非空构造结果触发局部 error=0，随后父 i_size 增量和 d_instantiate。后者为 void，正常分类结束后写 d_inode，之后才有 dget。选定本体的 dget 原样返回同一目录项指针，源码把内部引用增加留为注释，调用者丢弃返回值。失败沿初始化时的 -ENOSPC 返回。SH L195先返回，L196 的 out_iput 在这份直接流程之后，时间戳赋值也在注释内。[SH](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/shmem.c#L181-L199) [SH](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/shmem.c#L201-L206) [SH](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/shmem.c#L208-L211) [DC](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c#L330-L334) [DC](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c#L351-L360) [DC](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c#L287-L297) [DCH](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/dcache.h#L281-L286) [ERR](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/errno-base.h#L34)

## 19 案的实参、字段与返回

mode 为八进制，dev、flags 与 rdev 用十六进制。私有五槽栏按前述顺序，A/B 各案同时登记中间清零状态、每笔写前后、实际符号类型与终态最后写者。空构造结果没有子对象。N 组的目录项栏不适用，W/S 的失败目录项读回 NULL。

| 案 | 入口 | 输入 mode | 构造 mode | 构造 dev | 构造 flags | 新子 | 子 mode | blocks | 子 size | 子 i_op | 子 i_fop | 子 rdev | 私有五槽写后 | 父 size | max/free | 目标 d_inode | 最终返回 | 显写/变/等/范围/效/变/等 | 逐案原行 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| N01 | direct | 0100640 | 0100640 | 0x31 | 0x200020 | N1 | 0100640 | 0 | 321 | `&shmem_inode_operations` | `&shmem_file_operations` | 0x55 | 1/0x200000/0/0/0 | 60→60 | 16/5→5 | — | inode_s * N1 | 6/5/1/1/5/5/0 | [A](facts-and-boundaries.yaml#L2116-L2135) [B](kernel-tmpfs-inode-creation-paths.dot#L2116-L2135) |
| N02 | direct | 0040750 | 0040750 | 0x32 | 0x20 | N2 | 0040750 | 0 | 40 | `&shmem_dir_inode_operations` | `&simple_dir_operations` | 0x55 | 1/0x0/0/0/0 | 60→60 | 16/5→5 | — | inode_s * N2 | 7/6/1/1/5/5/0 | [A](facts-and-boundaries.yaml#L2136-L2156) [B](kernel-tmpfs-inode-creation-paths.dot#L2136-L2156) |
| N03 | direct | 0020600 | 0020600 | 0x511 | 0x0 | N3 | 0020600 | 0 | 321 | `&shmem_special_inode_operations` | `&def_chr_fops` | 0x511 | 1/0x0/0/0/0 | 60→60 | 16/5→5 | — | inode_s * N3 | 8/6/2/1/5/5/0 | [A](facts-and-boundaries.yaml#L2157-L2178) [B](kernel-tmpfs-inode-creation-paths.dot#L2157-L2178) |
| N04 | direct | 0060640 | 0060640 | 0x822 | 0x200000 | N4 | 0060640 | 0 | 321 | `&shmem_special_inode_operations` | `&def_blk_fops` | 0x822 | 1/0x200000/0/0/0 | 60→60 | 16/5→5 | — | inode_s * N4 | 8/7/1/1/5/5/0 | [A](facts-and-boundaries.yaml#L2179-L2200) [B](kernel-tmpfs-inode-creation-paths.dot#L2179-L2200) |
| N05 | direct | 0140770 | 0140770 | 0x34 | 0x200040 | N5 | 0140770 | 0 | 321 | `&shmem_special_inode_operations` | `F0` | 0x55 | 1/0x200000/0/0/0 | 60→60 | 16/5→5 | — | inode_s * N5 | 6/5/1/1/5/5/0 | [A](facts-and-boundaries.yaml#L2201-L2220) [B](kernel-tmpfs-inode-creation-paths.dot#L2201-L2220) |
| N06 | direct | 0100640 | 0100640 | 0x0 | 0x200000 | NULL | — | — | — | — | — | — | — | 60→60 | 16/5→6 | — | inode_s * NULL | 1/1/0/0/0/0/0 | [A](facts-and-boundaries.yaml#L2221-L2234) [B](kernel-tmpfs-inode-creation-paths.dot#L2221-L2234) |
| N07 | direct | 0100640 | 0100640 | 0x0 | 0x200000 | NULL | — | — | — | — | — | — | — | 60→60 | 0/7→7 | — | inode_s * NULL | 0/0/0/0/0/0/0 | [A](facts-and-boundaries.yaml#L2235-L2247) [B](kernel-tmpfs-inode-creation-paths.dot#L2235-L2247) |
| W01 | create | 0000640 | 0100640 | 0x0 | 0x200000 | C1 | 0100640 | 0 | 321 | `&shmem_inode_operations` | `&shmem_file_operations` | 0x55 | 1/0x200000/0/0/0 | 60→80 | 16/5→5 | C1 | int 0 | 8/7/1/1/5/5/0 | [A](facts-and-boundaries.yaml#L2248-L2269) [B](kernel-tmpfs-inode-creation-paths.dot#L2248-L2269) |
| W02 | mkdir | 0000750 | 0040750 | 0x0 | 0x200000 | C2 | 0040750 | 0 | 40 | `&shmem_dir_inode_operations` | `&simple_dir_operations` | 0x55 | 1/0x200000/0/0/0 | 60→80 | 16/5→5 | C2 | int 0 | 9/9/0/1/5/5/0 | [A](facts-and-boundaries.yaml#L2270-L2292) [B](kernel-tmpfs-inode-creation-paths.dot#L2270-L2292) |
| W03 | mknod | 0020600 | 0020600 | 0x511 | 0x200000 | C3 | 0020600 | 0 | 321 | `&shmem_special_inode_operations` | `&def_chr_fops` | 0x511 | 1/0x200000/0/0/0 | 60→80 | 16/5→5 | C3 | int 0 | 10/9/1/1/5/5/0 | [A](facts-and-boundaries.yaml#L2293-L2316) [B](kernel-tmpfs-inode-creation-paths.dot#L2293-L2316) |
| W04 | mknod | 0060640 | 0060640 | 0x822 | 0x200000 | C4 | 0060640 | 0 | 321 | `&shmem_special_inode_operations` | `&def_blk_fops` | 0x822 | 1/0x200000/0/0/0 | 60→80 | 16/5→5 | C4 | int 0 | 10/9/1/1/5/5/0 | [A](facts-and-boundaries.yaml#L2317-L2340) [B](kernel-tmpfs-inode-creation-paths.dot#L2317-L2340) |
| W05 | create | 0000640 | 0100640 | 0x0 | 0x200000 | NULL | — | — | — | — | — | — | — | 60→60 | 16/5→6 | NULL | int -28 | 1/1/0/0/0/0/0 | [A](facts-and-boundaries.yaml#L2341-L2354) [B](kernel-tmpfs-inode-creation-paths.dot#L2341-L2354) |
| W06 | mkdir | 0000750 | 0040750 | 0x0 | 0x200000 | NULL | — | — | — | — | — | — | — | 60→60 | 0/7→7 | NULL | int -28 | 0/0/0/0/0/0/0 | [A](facts-and-boundaries.yaml#L2355-L2367) [B](kernel-tmpfs-inode-creation-paths.dot#L2355-L2367) |
| S1 | mkdir | 0000750 | 0040750 | 0x0 | 0x200000 | H | 0040750 | 0 | 40 | `&shmem_dir_inode_operations` | `&simple_dir_operations` | 0x55 | 1/0x200000/0/0/0 | 60→80 | 16/5→5 | H | int 0 | 9/9/0/1/5/5/0 | [A](facts-and-boundaries.yaml#L2368-L2393) [B](kernel-tmpfs-inode-creation-paths.dot#L2368-L2393) |
| S2 | create | 0000640 | 0100640 | 0x0 | 0x200000 | J | 0100640 | 0 | 321 | `&shmem_inode_operations` | `&shmem_file_operations` | 0x55 | 1/0x200000/0/0/0 | 40→60 | 16/5→5 | J | int 0 | 8/7/1/1/5/5/0 | [A](facts-and-boundaries.yaml#L2394-L2418) [B](kernel-tmpfs-inode-creation-paths.dot#L2394-L2418) |
| S3 | mknod | 0060640 | 0060640 | 0x822 | 0x200000 | K | 0060640 | 0 | 321 | `&shmem_special_inode_operations` | `&def_blk_fops` | 0x822 | 1/0x200000/0/0/0 | 80→100 | 16/5→5 | K | int 0 | 10/9/1/1/5/5/0 | [A](facts-and-boundaries.yaml#L2419-L2445) [B](kernel-tmpfs-inode-creation-paths.dot#L2419-L2445) |
| S4 | mknod | 0020600 | 0020600 | 0x511 | 0x200000 | NULL | — | — | — | — | — | — | — | 60→60 | 16/5→6 | NULL | int -28 | 1/1/0/0/0/0/0 | [A](facts-and-boundaries.yaml#L2446-L2462) [B](kernel-tmpfs-inode-creation-paths.dot#L2446-L2462) |
| S5 | mkdir | 0000750 | 0040750 | 0x0 | 0x200000 | NULL | — | — | — | — | — | — | — | 80→80 | 0/7→7 | NULL | int -28 | 0/0/0/0/0/0/0 | [A](facts-and-boundaries.yaml#L2463-L2478) [B](kernel-tmpfs-inode-creation-paths.dot#L2463-L2478) |
| S6 | mknod | 0020600 | 0020600 | 0x512 | 0x200000 | L | 0020600 | 0 | 321 | `&shmem_special_inode_operations` | `&def_chr_fops` | 0x512 | 1/0x200000/0/0/0 | 80→100 | 0/7→7 | L | int 0 | 10/9/1/1/5/5/0 | [A](facts-and-boundaries.yaml#L2479-L2505) [B](kernel-tmpfs-inode-creation-paths.dot#L2479-L2505) |

## 连续六步的共享状态

H 在 S1 以子目录身份持有 A 和 shmem_dir_inode_operations，子大小初建为 40。S2 从这个既有值开始增加 20。S4 仍使用该 H 和 A。三个父位置终态分别为 P=100、H=60、Q=100，当作父时的大小增量分别为 40、20、20。归因到成功发布数为 2、1、1。配额门只有 S4 命中，A/B 的 net free 增量为 1/0。六个目录项按下表逐步保留。[C278](https://github.com/08822407d/MyOS2/blob/f29e226b2445/agent-workspace/lead/MYOS2-LEAD-002/278-kernel-tmpfs-inode-creation-contract.md#L426-L437)

| 步 | 实参父 | 当次 sb | 该次子 | P/H/Q size 前→后 | d1…d6 写后 | A max/free 前→后 | B max/free 前→后 | int 返回 |
|---|---|---|---|---|---|---|---|---|
| S1 | P | A | H | 60→80 / —→40 / 80→80 | H / NULL / NULL / NULL / NULL / NULL | 16/5→5 | 0/7→7 | 0 |
| S2 | H | A | J | 80→80 / 40→60 / 80→80 | H / J / NULL / NULL / NULL / NULL | 16/5→5 | 0/7→7 | 0 |
| S3 | P | A | K | 80→100 / 60→60 / 80→80 | H / J / K / NULL / NULL / NULL | 16/5→5 | 0/7→7 | 0 |
| S4 | H | A | NULL | 100→100 / 60→60 / 80→80 | H / J / K / NULL / NULL / NULL | 16/5→6 | 0/7→7 | -28 |
| S5 | Q | B | NULL | 100→100 / 60→60 / 80→80 | H / J / K / NULL / NULL / NULL | 16/6→6 | 0/7→7 | -28 |
| S6 | Q | B | L | 100→100 / 60→60 / 80→100 | H / J / K / NULL / NULL / L | 16/6→6 | 0/7→7 | 0 |

## 记数与两张图

下面的显式写包含直接赋值、父 +=、配额 ++ 和 d_inode 赋值。范围调用及其具名效果另列。i_sb 与 d_sb 只核对象身份，局部 error、指针、调用、夹具输入及投影外的类型位都不占终态分母。S 的 56 个终槽在六步最终状态按唯一对象计，H 的子和父 i_size 归同一槽。每个案步另有当次投影和前后态。两个图使用同一节点语义，起点 N 各计一次，E1–E8 的坐标逐格保存。

| 组 | 案步 | 显式写/变/等值 | 范围调用 | 五槽效果/变/等值 | 终槽/写过/净变/写等/保留 | 再写 mode/子目录 size/父 size/d_inode/free |
|---|---|---|---|---|---|---|
| N | 7 | 36/30/6 | 5 | 25/25/0 | 76/48/47/1/28 | 3/1/0/0/1 |
| W | 6 | 38/35/3 | 4 | 20/20/0 | 68/48/47/1/20 | 2/1/4/4/1 |
| S | 6 | 38/35/3 | 4 | 20/20/0 | 56/46/45/1/10 | 2/1/4/4/1 |
| all | 19 | 112/100/12 | 13 | 65/65/0 | 200/142/139/3/58 | 7/3/8/8/3 |

| 案 | 节点顺序 | 实到终点返回 | 格/正/零/穿越 |
|---|---|---|---|
| W01 | N → I → S → B → OK | int 0 | 8/4/4/4 |
| W02 | N → I → S → B → OK | int 0 | 8/4/4/4 |
| W03 | N → I → S → B → OK | int 0 | 8/4/4/4 |
| W04 | N → I → S → B → OK | int 0 | 8/4/4/4 |
| W05 | N → QG → U → ERR | int -28 | 8/3/5/3 |
| W06 | N → QG → ERR | int -28 | 8/2/6/2 |
| 各图总计 | — | — | 48/21/27/21 |
| 各图抽样 W02/W05/W06 | — | — | 24/9/15/9 |

## 第 207 批补正

### R207-01 两张旧类型表

在旧两表完整的八个成员里，原清单遗漏 read_super。两表分别四项显式、四项缺省。聚合内的指针空值是按类型的空指针，空链表头和零值链表聚合分别展开。bd_type 的 anchor 两指针指它自身，shmem_fs_type 缺省的两个指针为空。各自 count 均为 0。对象定义中 parameters、owner 及锁相关行属于注释，shmem_fs_type 的 owner 初始化行也属于注释。F03 仍在 bdev_sops 的 statfs 资格处以 NO_CALLBACK 为终点。[FS](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L2312-L2342) [BD](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/bdev.c#L99-L104) [SH](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/shmem.c#L431-L437) [LH](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list_types.h#L8-L16) [LM](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list_macro.h#L5-L12) [BD](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/bdev.c#L76-L82) [I207](https://github.com/08822407d/MyOS2/blob/f29e226b2445/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-SUPERBLOCK-STATFS-207-review.md#L161-L163) [A](facts-and-boundaries.yaml#L1881-L2017) [B](kernel-tmpfs-inode-creation-paths.dot#L1881-L2017)

| 成员 | 类型 | bd_type | shmem_fs_type | 类型原行 |
|---|---|---|---|---|
| read_super | `super_block_s *(*)(GPT_PE_s *, void *)` | `null` · 缺省 | `null` · 缺省 | [FS:2313](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L2313) |
| name | `const char *` | `"bdev"` · 显式 BD:100 | `"tmpfs"` · 显式 SH:433 | [FS:2316](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L2316) |
| fs_flags | `int` | `0` · 缺省 | `8` · 显式 SH:436 | [FS:2317](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L2317) |
| init_fs_context | `int (*)(fs_ctxt_s *)` | `"&bd_init_fs_context"` · 显式 BD:101 | `"&shmem_init_fs_context"` · 显式 SH:434 | [FS:2325](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L2325) |
| mount | `dentry_s *(*)(fs_type_s *, int, const char *, void *)` | `null` · 缺省 | `null` · 缺省 | [FS:2326](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L2326) |
| kill_sb | `void (*)(super_block_s *)` | `"&kill_anon_super"` · 显式 BD:102 | `"&kill_litter_super"` · 显式 SH:435 | [FS:2327](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L2327) |
| next | `fs_type_s *` | `null` · 缺省 | `null` · 缺省 | [FS:2328](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L2328) |
| fs_supers | `List_hdr_s` | `{"anchor.next":"&bd_type.fs_supers.anchor","anchor.prev":"&bd_type.fs_supers.anchor","count":0}` · 显式 BD:103 | `{"anchor.next":null,"anchor.prev":null,"count":0}` · 缺省 | [FS:2331](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L2331) |

### R207-02 三案根模式

F01、F02、F03 的两路各保留原 before「题设有效 inode 的原 mode」、after=16768 和 changed=true。LIB L60 始终有一次 umode_t 写，按位或 S_IFDIR 与读写位得到八进制 040600。原 mode 与 040600 不等时才发生值变。把原 mode 分别设成同型 040600 和 0 时，得到等值写与值变各一例，两种输入均满足 277。F 组的 81 笔直接赋值、F02 的 2 笔夹具写和 15 次报告 66/47/19/174 分列。[C277](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/lead/MYOS2-LEAD-002/277-kernel-superblock-statfs-contract.md#L434-L448) [LIB](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/libfs.c#L60) [MODE](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/linux/stat.h#L13) [MODE](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/linux/stat.h#L29-L30) [TYP](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/types.h#L35) [I207](https://github.com/08822407d/MyOS2/blob/f29e226b2445/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-SUPERBLOCK-STATFS-207-review.md#L165-L167) [T207](https://github.com/08822407d/MyOS2/blob/b95a7b943914/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/kernel-superblock-statfs.md#L2071-L2078) [A](facts-and-boundaries.yaml#L2018-L2114) [B](kernel-tmpfs-inode-creation-paths.dot#L2018-L2114)

### R207-03 协议 P3 至 P5

旧 P4 字段实际指向 P9 第 4 项的行界核对。补正恢复 P3 的读取通道、目录导航和分支核验，P4 的配置证据及否定表述界面，P5 的外部出处条件。静态聚合缺省空值和夹具未达分支各用自己的证据；涉及活动构建的全局否定时须查配置并限定快照。CMake 定位属普通引用，保留 207 的六个 P2 原窗。[M207](https://github.com/08822407d/MyOS2/blob/b95a7b943914/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/MANIFEST.md#L846-L851) [PRO](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L34-L42) [PRO](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L44-L46) [PRO](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L48-L53) [PRO](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L82) [WO](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L541-L549) [I207](https://github.com/08822407d/MyOS2/blob/f29e226b2445/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-SUPERBLOCK-STATFS-207-review.md#L169-L171) [证据中的协议适用性与归源](evidence.md#r207-03)

当前作者冻结为 69 项已闭文档、3 项开放文档和 58 项技术待证。独审据原笔逐项判定三项补正。活动构建、同一实例的运行证据与可能涉及的布局由 MyOS2:208:U208-01 管理。完整本地 P9 与项目运行均为 NOT_RUN。 [历史及待证](deferred-findings.yaml)
