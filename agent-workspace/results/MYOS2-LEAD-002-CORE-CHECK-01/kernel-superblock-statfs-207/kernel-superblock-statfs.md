---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-SUPERBLOCK-STATFS-207
batch: 207
record_type: 静态分析正文
evidence_class: 固定 Git 对象、授权快照及题设静态普通值
produced_by: gpt-6.2-sol
authored_by: MYOS2-LEAD-002-CODEX-EXEC-67
author_task_id: 01a28cb6-a8a5-79d3-895b-1aea941b8084
model_per_owner: gpt-6.2-sol / max
client_model: gpt-6.2-sol
client_reasoning_effort: max
backend_attestation: UNATTESTED
publication_assignment: MYOS2-A-X16
date: '2026-12-19'
date_timezone: Asia/Shanghai
phase: 2
base_snapshot: time @ a039d9803ade（短12）
source_pin_short12: a039d9803ade
release_short12: 70b7e93051d2
exec_parent_short12: f0a53e9be8cc
read_channel: mixed
read_channel_detail: 固定 Git 对象、本人首次 G00 与同轮保存的 API 回读、本席分段原文
status: final
publication_state: LOCAL_CANDIDATE_PENDING_PUBLICATION_AND_AUTHOR_G04
actual_G04: PENDING_POST_PUBLICATION
mainline_acceptance: PENDING_INDEPENDENT_REVIEW
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
inputs_read:
- mykernel/fs/vfs/libfs.c
- mykernel/block/bdev.c
- mykernel/fs/vfs/shmem.c
- mykernel/fs/vfs/super.c
- mykernel/include/linux/fs/fs.h
- mykernel/include/linux/fs/fs_context.h
- mykernel/include/linux/fs/pseudo_fs.h
- mykernel/include/linux/fs/shmem_fs.h
- mykernel/include/linux/fs/dcache.h
- mykernel/include/linux/fs/vfs_s_defs.h
- mykernel/include/linux/kernel/statfs.h
- mykernel/include/uapi/asm-generic/posix_types.h
- mykernel/include/linux/kernel/types.h
- mykernel/include/linux/kernel/asm-generic/int-ll64.h
- mykernel/include/uapi/asm-generic/int-ll64.h
- mykernel/arch/x86_64/mm/page/page_const_arch.h
- mykernel/include/uapi/linux/const.h
- mykernel/include/uapi/linux/limits.h
- mykernel/include/uapi/linux/magic.h
- mykernel/include/linux/kernel/limits.h
- mykernel/include/uapi/linux/stat.h
- mykernel/mm/vm_map/vm_map_const.h
- mykernel/include/uapi/asm-generic/errno-base.h
- mykernel/mm/kmalloc/slub.h
- agent-workspace/lead/MYOS2-LEAD-002/277-kernel-superblock-statfs-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fs-type-registry-206/kernel-fs-type-registry.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-fat-superblock-binding-38/fat-superblock-binding.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-devtmpfs-setup-48/devtmpfs-setup.md
open_questions:
- MyOS2:207:U207-01 的活动构建、表资格、同实例返回、输出以及字节级 ABI 证据。
- 现行阶段为 2，完整本地 P9 与项目运行均为 NOT_RUN。
- 207 的实际发表、作者 G04 及独立裁定等待各自发生。
source_versions:
  LIB:
    path: mykernel/fs/vfs/libfs.c
    commit_short12: a039d9803ade
    blob_short12: 42abf318e5f1
    sha256_short12: e3f01f1e2668
    bytes: 6781
    LF: 276
    channel: 固定 Git 对象
  BD:
    path: mykernel/block/bdev.c
    commit_short12: a039d9803ade
    blob_short12: 8f675b9d5573
    sha256_short12: 3f5fe8bc1c48
    bytes: 9504
    LF: 383
    channel: 固定 Git 对象
  SH:
    path: mykernel/fs/vfs/shmem.c
    commit_short12: a039d9803ade
    blob_short12: 20c907c2f8d7
    sha256_short12: 3836854e7cc3
    bytes: 12127
    LF: 478
    channel: 固定 Git 对象
  SUP:
    path: mykernel/fs/vfs/super.c
    commit_short12: a039d9803ade
    blob_short12: d8d765e21488
    sha256_short12: 68baa3133745
    bytes: 13312
    LF: 474
    channel: 固定 Git 对象
  FS:
    path: mykernel/include/linux/fs/fs.h
    commit_short12: a039d9803ade
    blob_short12: fe527991618b
    sha256_short12: a05313d1cfc5
    bytes: 121597
    LF: 3508
    channel: 固定 Git 对象
  FC:
    path: mykernel/include/linux/fs/fs_context.h
    commit_short12: a039d9803ade
    blob_short12: d589139ec377
    sha256_short12: e500da697354
    bytes: 9061
    LF: 242
    channel: 固定 Git 对象
  PSE:
    path: mykernel/include/linux/fs/pseudo_fs.h
    commit_short12: a039d9803ade
    blob_short12: 8cb0e40fa1fe
    sha256_short12: 009cbc2597c8
    bytes: 345
    LF: 15
    channel: 固定 Git 对象
  SBI:
    path: mykernel/include/linux/fs/shmem_fs.h
    commit_short12: a039d9803ade
    blob_short12: 30a863142572
    sha256_short12: e36cba13c91c
    bytes: 6045
    LF: 157
    channel: 固定 Git 对象
  DC:
    path: mykernel/include/linux/fs/dcache.h
    commit_short12: a039d9803ade
    blob_short12: 72fdb5b01968
    sha256_short12: 9c0b60332c9b
    bytes: 13463
    LF: 415
    channel: 固定 Git 对象
  TYPE:
    path: mykernel/include/linux/fs/vfs_s_defs.h
    commit_short12: a039d9803ade
    blob_short12: 6d97b78b923b
    sha256_short12: 8705b046f1d9
    bytes: 1114
    LF: 51
    channel: 固定 Git 对象
  STAT:
    path: mykernel/include/linux/kernel/statfs.h
    commit_short12: a039d9803ade
    blob_short12: 70094ef66099
    sha256_short12: abb1e08b35be
    bytes: 1912
    LF: 59
    channel: 固定 Git 对象
  FSID:
    path: mykernel/include/uapi/asm-generic/posix_types.h
    commit_short12: a039d9803ade
    blob_short12: 0246766d9a75
    sha256_short12: 7777dfce7eee
    bytes: 2559
    LF: 101
    channel: 固定 Git 对象
  KTYPES:
    path: mykernel/include/linux/kernel/types.h
    commit_short12: a039d9803ade
    blob_short12: ef531baa8317
    sha256_short12: 455ddf978d1c
    bytes: 6524
    LF: 240
    channel: 固定 Git 对象
  K64:
    path: mykernel/include/linux/kernel/asm-generic/int-ll64.h
    commit_short12: a039d9803ade
    blob_short12: 101d49bbd30f
    sha256_short12: e169e4f1c4f8
    bytes: 906
    LF: 41
    channel: 固定 Git 对象
  U64:
    path: mykernel/include/uapi/asm-generic/int-ll64.h
    commit_short12: a039d9803ade
    blob_short12: 14802a5ae5f4
    sha256_short12: 99eec9bd74a3
    bytes: 874
    LF: 38
    channel: 固定 Git 对象
  PAGE:
    path: mykernel/arch/x86_64/mm/page/page_const_arch.h
    commit_short12: a039d9803ade
    blob_short12: b10e280f26f0
    sha256_short12: e49343eb658e
    bytes: 3704
    LF: 104
    channel: 固定 Git 对象
  AC:
    path: mykernel/include/uapi/linux/const.h
    commit_short12: a039d9803ade
    blob_short12: d8bcaf7e3151
    sha256_short12: 1865860ade90
    bytes: 1091
    LF: 38
    channel: 固定 Git 对象
  NAME:
    path: mykernel/include/uapi/linux/limits.h
    commit_short12: a039d9803ade
    blob_short12: bddfd09e4be2
    sha256_short12: e4b82d7e8a48
    bytes: 911
    LF: 20
    channel: 固定 Git 对象
  MAG:
    path: mykernel/include/uapi/linux/magic.h
    commit_short12: a039d9803ade
    blob_short12: a7f2686aaee6
    sha256_short12: ce078c0c99d4
    bytes: 3842
    LF: 101
    channel: 固定 Git 对象
  LIMIT:
    path: mykernel/include/linux/kernel/limits.h
    commit_short12: a039d9803ade
    blob_short12: 6cf9b01e4068
    sha256_short12: b668ea716ab9
    bytes: 1237
    LF: 40
    channel: 固定 Git 对象
  MODE:
    path: mykernel/include/uapi/linux/stat.h
    commit_short12: a039d9803ade
    blob_short12: b5e64e382942
    sha256_short12: 87110b99a8a1
    bytes: 7595
    LF: 188
    channel: 固定 Git 对象
  VM:
    path: mykernel/mm/vm_map/vm_map_const.h
    commit_short12: a039d9803ade
    blob_short12: f4034dc3eeef
    sha256_short12: 257ce00e289c
    bytes: 12346
    LF: 273
    channel: 固定 Git 对象
  ERR:
    path: mykernel/include/uapi/asm-generic/errno-base.h
    commit_short12: a039d9803ade
    blob_short12: 8705e60aee51
    sha256_short12: 14ba3fde1b5a
    bytes: 1665
    LF: 42
    channel: 固定 Git 对象
  ZERO:
    path: mykernel/mm/kmalloc/slub.h
    commit_short12: a039d9803ade
    blob_short12: b07c81bfc978
    sha256_short12: 2ba997e03863
    bytes: 7179
    LF: 253
    channel: 固定 Git 对象
  C277:
    path: agent-workspace/lead/MYOS2-LEAD-002/277-kernel-superblock-statfs-contract.md
    commit_short12: 70b7e93051d2
    blob_short12: b83b372700b6
    sha256_short12: 01d073fd97c1
    bytes: 44688
    LF: 514
    channel: 固定 Git 对象
  T206:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fs-type-registry-206/kernel-fs-type-registry.md
    commit_short12: f0a53e9be8cc
    blob_short12: e970cc397961
    sha256_short12: 2389880ef843
    bytes: 61297
    LF: 1955
    channel: 固定 Git 对象
  OLD38:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-fat-superblock-binding-38/fat-superblock-binding.md
    commit_short12: f0a53e9be8cc
    blob_short12: 1776683c110b
    sha256_short12: ad27b1dc6e50
    bytes: 12808
    LF: 81
    channel: 固定 Git 对象
  OLD48:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-devtmpfs-setup-48/devtmpfs-setup.md
    commit_short12: f0a53e9be8cc
    blob_short12: 973e2404c3bd
    sha256_short12: 9f096d343bb3
    bytes: 13141
    LF: 87
    channel: 固定 Git 对象
source_uses:
- source: LIB
  lines:
  - 28
  - 34
  sha256_short12: f3fabd9edd2d
  bytes: 160
  LF: 7
  kind: 使用点
  used_for: simple 源字、实际写点及返回
- source: LIB
  lines:
  - 36
  - 38
  sha256_short12: 0d3b29f4f1c8
  bytes: 83
  LF: 3
  kind: 使用点
  used_for: 默认表完整初始化器
- source: LIB
  lines:
  - 40
  - 67
  sha256_short12: b97845c26137
  bytes: 778
  LF: 28
  kind: 导航
  used_for: pseudo fill 定义导航
- source: LIB
  lines:
  - 42
  - 43
  sha256_short12: a0ab44956b44
  bytes: 57
  LF: 2
  kind: 使用点
  used_for: 读取上下文私有对象及根局部
- source: LIB
  lines:
  - 45
  - 52
  sha256_short12: 991f8ac8f524
  bytes: 229
  LF: 8
  kind: 使用点
  used_for: 大小、魔数、选表、inode 门
- source: LIB
  lines:
  - 60
  - 66
  sha256_short12: 1d9f0821ae22
  bytes: 219
  LF: 7
  kind: 使用点
  used_for: 根模式、根、dops 与返回
- source: LIB
  lines:
  - 69
  - 72
  sha256_short12: 3047488e89d3
  bytes: 99
  LF: 4
  kind: 使用点
  used_for: pseudo get_tree 包装
- source: LIB
  lines:
  - 74
  - 82
  sha256_short12: e2f5688ec85b
  bytes: 186
  LF: 9
  kind: 使用点
  used_for: free 及 get_tree 表成员
- source: LIB
  lines:
  - 88
  - 101
  sha256_short12: 3bd5fb07516d
  bytes: 325
  LF: 14
  kind: 使用点
  used_for: 初始化定义及五处写点
- source: BD
  lines:
  - 76
  - 82
  sha256_short12: d7d3483f1f57
  bytes: 218
  LF: 7
  kind: 使用点
  used_for: bdev 表全体，L77/80/81 为注释
- source: BD
  lines:
  - 84
  - 91
  sha256_short12: 29d6cff5a452
  bytes: 201
  LF: 8
  kind: 使用点
  used_for: bdev 初始化及返回
- source: BD
  lines:
  - 99
  - 104
  sha256_short12: e9e3a55f2f84
  bytes: 176
  LF: 6
  kind: 使用点
  used_for: bdev 文件系统类型
- source: SH
  lines:
  - 84
  - 97
  sha256_short12: 11392754f6db
  bytes: 295
  LF: 14
  kind: 使用点
  used_for: 挂载选项类型
- source: SH
  lines:
  - 101
  - 104
  sha256_short12: f9f15c71abd5
  bytes: 86
  LF: 4
  kind: 使用点
  used_for: 私有超级块取数
- source: SH
  lines:
  - 122
  - 123
  sha256_short12: f9b33367d5d1
  bytes: 119
  LF: 2
  kind: 使用点
  used_for: 根 inode 助手入口形参
- source: SH
  lines:
  - 159
  - 176
  sha256_short12: 9cd4e88fedcb
  bytes: 434
  LF: 18
  kind: 导航
  used_for: statfs 定义导航
- source: SH
  lines:
  - 161
  - 165
  sha256_short12: 597b4458421a
  bytes: 135
  LF: 5
  kind: 使用点
  used_for: 私有对象与三处无条件赋值
- source: SH
  lines:
  - 166
  - 168
  sha256_short12: 1c853f115174
  bytes: 68
  LF: 3
  kind: 使用点
  used_for: 块门、写点与块/类型来源
- source: SH
  lines:
  - 169
  - 172
  sha256_short12: 14b7ceb6f1b4
  bytes: 105
  LF: 4
  kind: 使用点
  used_for: inode 门与两处赋值
- source: SH
  lines:
  - 173
  - 175
  sha256_short12: d81a25df109a
  bytes: 64
  LF: 3
  kind: 使用点
  used_for: 零值注释、实际结束返回
- source: SH
  lines:
  - 271
  - 276
  sha256_short12: 03beb92d3574
  bytes: 131
  LF: 6
  kind: 使用点
  used_for: 释放私有对象与清空指针
- source: SH
  lines:
  - 278
  - 307
  sha256_short12: 2889746eb880
  bytes: 706
  LF: 30
  kind: 导航
  used_for: fill 定义导航
- source: SH
  lines:
  - 284
  - 294
  sha256_short12: 21cb97a0072c
  bytes: 292
  LF: 11
  kind: 使用点
  used_for: 私有分配门与七处状态写
- source: SH
  lines:
  - 296
  - 306
  sha256_short12: 8a837de665fc
  bytes: 245
  LF: 11
  kind: 使用点
  used_for: 根 mode 实参、根返回与清理错误
- source: SH
  lines:
  - 309
  - 312
  sha256_short12: 62a3afeb649c
  bytes: 91
  LF: 4
  kind: 使用点
  used_for: tmpfs get_tree 包装
- source: SH
  lines:
  - 314
  - 330
  sha256_short12: bcc90cb31c2d
  bytes: 393
  LF: 17
  kind: 使用点
  used_for: free 及 get_tree 表成员
- source: SH
  lines:
  - 406
  - 415
  sha256_short12: f67cf3a04a5b
  bytes: 339
  LF: 10
  kind: 使用点
  used_for: shmem_ops 完整初始化
- source: SH
  lines:
  - 417
  - 429
  sha256_short12: ee3f75eb0591
  bytes: 250
  LF: 13
  kind: 使用点
  used_for: 上下文初始化定义
- source: SH
  lines:
  - 421
  - 428
  sha256_short12: 58431f99cbc1
  bytes: 184
  LF: 8
  kind: 使用点
  used_for: 模式、私有指针和上下文表
- source: SH
  lines:
  - 431
  - 437
  sha256_short12: bc4aa11ad691
  bytes: 188
  LF: 7
  kind: 使用点
  used_for: tmpfs 文件系统类型
- source: SUP
  lines:
  - 291
  - 321
  sha256_short12: 5fa3e3e2438b
  bytes: 586
  LF: 31
  kind: 导航
  used_for: 上层调用及 get_tree_nodev 链导航
- source: SUP
  lines:
  - 291
  - 315
  sha256_short12: f4429750ec7f
  bytes: 426
  LF: 25
  kind: 导航
  used_for: vfs_get_super 定义导航
- source: SUP
  lines:
  - 297
  - 304
  sha256_short12: 11f408998450
  bytes: 140
  LF: 8
  kind: 使用点
  used_for: 给定 sb、已有根门和 fill 的错误界面
- source: SUP
  lines:
  - 306
  - 310
  sha256_short12: 3b832946c3a6
  bytes: 73
  LF: 5
  kind: 使用点
  used_for: 活动标志与根写入
- source: SUP
  lines:
  - 312
  - 314
  sha256_short12: 21d25d2ca194
  bytes: 53
  LF: 3
  kind: 使用点
  used_for: 保留 fill 错误
- source: SUP
  lines:
  - 317
  - 321
  sha256_short12: 2f668b30aecc
  bytes: 159
  LF: 5
  kind: 使用点
  used_for: nodev 调用与 keying 实参
- source: FS
  lines:
  - 918
  - 918
  sha256_short12: acee0af54ec1
  bytes: 47
  LF: 1
  kind: 使用点
  used_for: MAX_LFS_FILESIZE 宏
- source: FS
  lines:
  - 1279
  - 1282
  sha256_short12: a00788c88e34
  bytes: 110
  LF: 4
  kind: 使用点
  used_for: 可见超级块标志定义
- source: FS
  lines:
  - 1300
  - 1300
  sha256_short12: b6dd7d2e442c
  bytes: 72
  LF: 1
  kind: 使用点
  used_for: 内部标志
- source: FS
  lines:
  - 1338
  - 1348
  sha256_short12: a8c6418d2bfa
  bytes: 372
  LF: 11
  kind: 使用点
  used_for: 超级块字段声明
- source: FS
  lines:
  - 1383
  - 1383
  sha256_short12: 7d17dcdb8033
  bytes: 51
  LF: 1
  kind: 使用点
  used_for: 超级块私有指针
- source: FS
  lines:
  - 1413
  - 1413
  sha256_short12: b0fa0f69a089
  bytes: 62
  LF: 1
  kind: 使用点
  used_for: 目录项操作指针
- source: FS
  lines:
  - 549
  - 549
  sha256_short12: 3d76c861ebf5
  bytes: 21
  LF: 1
  kind: 使用点
  used_for: 根 inode 的 i_mode
- source: FS
  lines:
  - 1982
  - 2017
  sha256_short12: c83d11d99ea4
  bytes: 1354
  LF: 36
  kind: 使用点
  used_for: 所有活动超级块操作槽及被注释声明
- source: FS
  lines:
  - 2000
  - 2000
  sha256_short12: 340a94508c88
  bytes: 44
  LF: 1
  kind: 使用点
  used_for: statfs 指针签名
- source: FS
  lines:
  - 2316
  - 2331
  sha256_short12: 844250294d48
  bytes: 715
  LF: 16
  kind: 使用点
  used_for: fs_type 的活动成员与 FS_USERNS_MOUNT
- source: FC
  lines:
  - 81
  - 87
  sha256_short12: fcb3cb77edd1
  bytes: 264
  LF: 7
  kind: 使用点
  used_for: 上下文操作、私有区和根声明
- source: FC
  lines:
  - 94
  - 104
  sha256_short12: 1b5ae9e64758
  bytes: 580
  LF: 11
  kind: 使用点
  used_for: 标志和 global 字段
- source: FC
  lines:
  - 106
  - 113
  sha256_short12: 4fdc0ab8206f
  bytes: 323
  LF: 8
  kind: 使用点
  used_for: 上下文操作完整声明
- source: FC
  lines:
  - 146
  - 146
  sha256_short12: e43ada8fe96e
  bytes: 79
  LF: 1
  kind: 使用点
  used_for: nodev 使用的 keying 枚举
- source: PSE
  lines:
  - 6
  - 11
  sha256_short12: 6f56d20ce4e4
  bytes: 175
  LF: 6
  kind: 使用点
  used_for: pseudo 私有字段声明
- source: PSE
  lines:
  - 13
  - 14
  sha256_short12: 58b9acc23034
  bytes: 70
  LF: 2
  kind: 使用点
  used_for: init_pseudo 原型
- source: SBI
  lines:
  - 33
  - 39
  sha256_short12: 29414f4608a4
  bytes: 425
  LF: 7
  kind: 使用点
  used_for: 容量成员与根模式声明
- source: SBI
  lines:
  - 50
  - 50
  sha256_short12: 536500f32a1b
  bytes: 20
  LF: 1
  kind: 使用点
  used_for: 私有类型别名
- source: DC
  lines:
  - 80
  - 81
  sha256_short12: 49356b0d8eb5
  bytes: 88
  LF: 2
  kind: 使用点
  used_for: dentry 的类型与超级块声明
- source: DC
  lines:
  - 281
  - 286
  sha256_short12: be0d20f1859f
  bytes: 128
  LF: 6
  kind: 使用点
  used_for: dget 返回指针及注释
- source: TYPE
  lines:
  - 3
  - 11
  sha256_short12: dac10c06c731
  bytes: 261
  LF: 9
  kind: 使用点
  used_for: 目录项、超级块及操作表别名
- source: TYPE
  lines:
  - 19
  - 20
  sha256_short12: d33021a5c2bf
  bytes: 46
  LF: 2
  kind: 使用点
  used_for: inode_s 别名
- source: TYPE
  lines:
  - 24
  - 25
  sha256_short12: 8145a05567ef
  bytes: 70
  LF: 2
  kind: 使用点
  used_for: fs_type 别名
- source: TYPE
  lines:
  - 47
  - 50
  sha256_short12: 3e35eea92209
  bytes: 142
  LF: 4
  kind: 使用点
  used_for: 上下文和上下文表别名
- source: STAT
  lines:
  - 8
  - 21
  sha256_short12: c88eb5d87bf9
  bytes: 244
  LF: 14
  kind: 使用点
  used_for: 12 个命名输出字段及顺序类型
- source: FSID
  lines:
  - 79
  - 83
  sha256_short12: 53207b8bc37a
  bytes: 88
  LF: 5
  kind: 使用点
  used_for: fsid 两个 int 元素
- source: FSID
  lines:
  - 89
  - 89
  sha256_short12: 05335d4d6768
  bytes: 38
  LF: 1
  kind: 使用点
  used_for: loff_t 底层别名
- source: KTYPES
  lines:
  - 35
  - 35
  sha256_short12: 1a5635b751cd
  bytes: 33
  LF: 1
  kind: 使用点
  used_for: umode_t 的无符号声明
- source: KTYPES
  lines:
  - 46
  - 46
  sha256_short12: 476d2340cfe1
  bytes: 25
  LF: 1
  kind: 使用点
  used_for: bool 别名
- source: KTYPES
  lines:
  - 61
  - 63
  sha256_short12: 4b9988d34e3c
  bytes: 69
  LF: 3
  kind: 使用点
  used_for: GNU 条件下 loff_t 声明
- source: K64
  lines:
  - 21
  - 21
  sha256_short12: 4fe476009c20
  bytes: 21
  LF: 1
  kind: 使用点
  used_for: u64 别名
- source: U64
  lines:
  - 29
  - 35
  sha256_short12: f7cae0555698
  bytes: 179
  LF: 7
  kind: 使用点
  used_for: __u64 的 C 类型
- source: PAGE
  lines:
  - 9
  - 10
  sha256_short12: 838bcca5dd0f
  bytes: 74
  LF: 2
  kind: 使用点
  used_for: 2 的 12 次方
- source: AC
  lines:
  - 16
  - 22
  sha256_short12: f6fc54ec71d8
  bytes: 136
  LF: 7
  kind: 使用点
  used_for: C 分支的 UL 常量后缀
- source: NAME
  lines:
  - 12
  - 12
  sha256_short12: a459a042f343
  bytes: 53
  LF: 1
  kind: 使用点
  used_for: NAME_MAX 的值
- source: MAG
  lines:
  - 17
  - 17
  sha256_short12: 0451fd7546c1
  bytes: 35
  LF: 1
  kind: 使用点
  used_for: tmpfs 魔数
- source: MAG
  lines:
  - 73
  - 73
  sha256_short12: db8d2ea28a5e
  bytes: 35
  LF: 1
  kind: 使用点
  used_for: 块设备魔数
- source: LIMIT
  lines:
  - 36
  - 36
  sha256_short12: 66487827e826
  bytes: 46
  LF: 1
  kind: 使用点
  used_for: LLONG_MAX 定义
- source: MODE
  lines:
  - 13
  - 13
  sha256_short12: f99302178a8d
  bytes: 53
  LF: 1
  kind: 使用点
  used_for: 目录标志
- source: MODE
  lines:
  - 18
  - 18
  sha256_short12: ef9ca90b33e6
  bytes: 53
  LF: 1
  kind: 使用点
  used_for: sticky 标志
- source: MODE
  lines:
  - 29
  - 30
  sha256_short12: f1907cee8214
  bytes: 102
  LF: 2
  kind: 使用点
  used_for: 所有者读写标志
- source: VM
  lines:
  - 105
  - 105
  sha256_short12: 123c0f0c4720
  bytes: 76
  LF: 1
  kind: 使用点
  used_for: 根助手接收的 VM_NORESERVE 常量
- source: ERR
  lines:
  - 18
  - 18
  sha256_short12: 5ad3c59b34cb
  bytes: 40
  LF: 1
  kind: 使用点
  used_for: 提前返回的 ENOMEM 符号值
- source: ZERO
  lines:
  - 168
  - 172
  sha256_short12: c10027a1201e
  bytes: 134
  LF: 5
  kind: 使用点
  used_for: 取零分配的传参证据
- source: C277
  lines:
  - 434
  - 448
  sha256_short12: c2350d3c896f
  bytes: 4427
  LF: 15
  kind: 使用点
  used_for: F 组绑定、初值、输入与观察边界
- source: C277
  lines:
  - 452
  - 465
  sha256_short12: 7feb5f91b445
  bytes: 2722
  LF: 14
  kind: 使用点
  used_for: 输出类型、6 案初值和反事实见证
- source: C277
  lines:
  - 467
  - 469
  sha256_short12: 90dd923bbf27
  bytes: 1419
  LF: 3
  kind: 使用点
  used_for: 9 步复用输入与两路方法
- source: C277
  lines:
  - 471
  - 475
  sha256_short12: fb1867a62aa5
  bytes: 1668
  LF: 5
  kind: 使用点
  used_for: 图结构和抽样坐标
- source: STAT
  lines:
  - 9
  - 9
  sha256_short12: 21fde2a5bf74
  bytes: 15
  LF: 1
  kind: 使用点
  used_for: 输出声明
- source: STAT
  lines:
  - 10
  - 10
  sha256_short12: be904409f3d1
  bytes: 16
  LF: 1
  kind: 使用点
  used_for: 输出声明
- source: STAT
  lines:
  - 11
  - 11
  sha256_short12: ed988c0b22a0
  bytes: 16
  LF: 1
  kind: 使用点
  used_for: 输出声明
- source: STAT
  lines:
  - 12
  - 12
  sha256_short12: f0f4325e3003
  bytes: 15
  LF: 1
  kind: 使用点
  used_for: 输出声明
- source: STAT
  lines:
  - 13
  - 13
  sha256_short12: 5464822ec297
  bytes: 16
  LF: 1
  kind: 使用点
  used_for: 输出声明
- source: STAT
  lines:
  - 14
  - 14
  sha256_short12: fb40966f12d0
  bytes: 15
  LF: 1
  kind: 使用点
  used_for: 输出声明
- source: STAT
  lines:
  - 15
  - 15
  sha256_short12: 02e5f6ca11a7
  bytes: 15
  LF: 1
  kind: 使用点
  used_for: 输出声明
- source: STAT
  lines:
  - 16
  - 16
  sha256_short12: 3d78160b34f9
  bytes: 26
  LF: 1
  kind: 使用点
  used_for: 输出声明
- source: FSID
  lines:
  - 81
  - 81
  sha256_short12: 33ad37e28f0b
  bytes: 15
  LF: 1
  kind: 使用点
  used_for: 输出声明
- source: STAT
  lines:
  - 17
  - 17
  sha256_short12: 706a23258abc
  bytes: 18
  LF: 1
  kind: 使用点
  used_for: 输出声明
- source: STAT
  lines:
  - 18
  - 18
  sha256_short12: d8a666c6e60d
  bytes: 17
  LF: 1
  kind: 使用点
  used_for: 输出声明
- source: STAT
  lines:
  - 19
  - 19
  sha256_short12: eec18f669b9b
  bytes: 16
  LF: 1
  kind: 使用点
  used_for: 输出声明
- source: STAT
  lines:
  - 20
  - 20
  sha256_short12: f4372f13a460
  bytes: 19
  LF: 1
  kind: 使用点
  used_for: 输出声明
- source: LIB
  lines:
  - 94
  - 94
  sha256_short12: 35851c8eb077
  bytes: 22
  LF: 1
  kind: 使用点
  used_for: pctx.magic 赋值
- source: LIB
  lines:
  - 95
  - 95
  sha256_short12: 0e5550194742
  bytes: 24
  LF: 1
  kind: 使用点
  used_for: fc.fs_private 赋值
- source: LIB
  lines:
  - 96
  - 96
  sha256_short12: 01d93bb638e8
  bytes: 36
  LF: 1
  kind: 使用点
  used_for: fc.ops 赋值
- source: LIB
  lines:
  - 97
  - 97
  sha256_short12: 68c97f2acebe
  bytes: 29
  LF: 1
  kind: 使用点
  used_for: fc.sb_flags 赋值
- source: LIB
  lines:
  - 98
  - 98
  sha256_short12: e22c38ced102
  bytes: 21
  LF: 1
  kind: 使用点
  used_for: fc.global 赋值
- source: LIB
  lines:
  - 45
  - 45
  sha256_short12: 6f698e67cc24
  bytes: 35
  LF: 1
  kind: 使用点
  used_for: sb.s_maxbytes 赋值
- source: LIB
  lines:
  - 46
  - 46
  sha256_short12: 282cc6256237
  bytes: 29
  LF: 1
  kind: 使用点
  used_for: sb.s_blocksize 赋值
- source: LIB
  lines:
  - 48
  - 48
  sha256_short12: 99ba9479ba8f
  bytes: 26
  LF: 1
  kind: 使用点
  used_for: sb.s_magic 赋值
- source: LIB
  lines:
  - 49
  - 49
  sha256_short12: 84b7ebc9ffa4
  bytes: 49
  LF: 1
  kind: 使用点
  used_for: sb.s_op 赋值
- source: LIB
  lines:
  - 60
  - 60
  sha256_short12: 93966f6ecd8d
  bytes: 45
  LF: 1
  kind: 使用点
  used_for: inode.i_mode 赋值
- source: LIB
  lines:
  - 62
  - 62
  sha256_short12: ed646e98061e
  bytes: 32
  LF: 1
  kind: 使用点
  used_for: sb.s_root 赋值
- source: LIB
  lines:
  - 65
  - 65
  sha256_short12: 669682455eed
  bytes: 24
  LF: 1
  kind: 使用点
  used_for: sb.s_d_op 赋值
- source: SUP
  lines:
  - 306
  - 306
  sha256_short12: b6d18ab805d1
  bytes: 28
  LF: 1
  kind: 使用点
  used_for: sb.s_flags 赋值
- source: SUP
  lines:
  - 309
  - 309
  sha256_short12: 025cbb3f9621
  bytes: 30
  LF: 1
  kind: 使用点
  used_for: fc.root 赋值
- source: LIB
  lines:
  - 100
  - 100
  sha256_short12: 59b810a7f75b
  bytes: 13
  LF: 1
  kind: 使用点
  used_for: init_pseudo 返回或委托入口
- source: SUP
  lines:
  - 297
  - 297
  sha256_short12: 33ff144898ee
  bytes: 19
  LF: 1
  kind: 使用点
  used_for: sget_fc 返回或委托入口
- source: LIB
  lines:
  - 66
  - 66
  sha256_short12: cf397231e2af
  bytes: 11
  LF: 1
  kind: 使用点
  used_for: pseudo_fs_fill_super 返回或委托入口
- source: SUP
  lines:
  - 310
  - 310
  sha256_short12: cf397231e2af
  bytes: 11
  LF: 1
  kind: 使用点
  used_for: vfs_get_super 返回或委托入口
- source: SUP
  lines:
  - 320
  - 320
  sha256_short12: 62b52b17bc37
  bytes: 66
  LF: 1
  kind: 使用点
  used_for: get_tree_nodev 返回或委托入口
- source: LIB
  lines:
  - 71
  - 71
  sha256_short12: 4e5923532ef1
  bytes: 50
  LF: 1
  kind: 使用点
  used_for: pseudo_fs_get_tree 返回或委托入口
- source: LIB
  lines:
  - 50
  - 50
  sha256_short12: 174985debf82
  bytes: 22
  LF: 1
  kind: 使用点
  used_for: inode 边界参数
- source: SUP
  lines:
  - 298
  - 298
  sha256_short12: 2953c4a34aa6
  bytes: 17
  LF: 1
  kind: 使用点
  used_for: 已观察的布尔门
- source: SUP
  lines:
  - 301
  - 301
  sha256_short12: bd6d2c8bead2
  bytes: 27
  LF: 1
  kind: 使用点
  used_for: 已观察的布尔门
- source: LIB
  lines:
  - 51
  - 51
  sha256_short12: 486e3734313f
  bytes: 12
  LF: 1
  kind: 使用点
  used_for: 已观察的布尔门
- source: LIB
  lines:
  - 63
  - 63
  sha256_short12: 5bce1cb0bde4
  bytes: 17
  LF: 1
  kind: 使用点
  used_for: 已观察的布尔门
- source: SUP
  lines:
  - 303
  - 303
  sha256_short12: c0a810bf7fc8
  bytes: 11
  LF: 1
  kind: 使用点
  used_for: 已观察的布尔门
- source: LIB
  lines:
  - 92
  - 92
  sha256_short12: e517382a780e
  bytes: 54
  LF: 1
  kind: 使用点
  used_for: 夹具供应与本体清理界面
- source: C277
  lines:
  - 441
  - 441
  sha256_short12: 7ea5c8237ec0
  bytes: 206
  LF: 1
  kind: 使用点
  used_for: pctx.ops 赋值、pctx.dops 赋值
- source: BD
  lines:
  - 88
  - 88
  sha256_short12: c3b1bc72302d
  bytes: 32
  LF: 1
  kind: 使用点
  used_for: fc.s_iflags 赋值
- source: BD
  lines:
  - 89
  - 89
  sha256_short12: 1620e5d7cc50
  bytes: 24
  LF: 1
  kind: 使用点
  used_for: pctx.ops 赋值
- source: BD
  lines:
  - 90
  - 90
  sha256_short12: cf397231e2af
  bytes: 11
  LF: 1
  kind: 使用点
  used_for: bd_init_fs_context 返回或委托入口
- source: SH
  lines:
  - 425
  - 425
  sha256_short12: 0ec6fdbb6086
  bytes: 29
  LF: 1
  kind: 使用点
  used_for: opt.mode 赋值
- source: SH
  lines:
  - 426
  - 426
  sha256_short12: 3d01f01680ec
  bytes: 23
  LF: 1
  kind: 使用点
  used_for: fc.fs_private 赋值
- source: SH
  lines:
  - 427
  - 427
  sha256_short12: 5ef3bddc1f0e
  bytes: 34
  LF: 1
  kind: 使用点
  used_for: fc.ops 赋值
- source: SH
  lines:
  - 288
  - 288
  sha256_short12: 1e59f80b9f76
  bytes: 25
  LF: 1
  kind: 使用点
  used_for: sb.s_fs_info 赋值
- source: SH
  lines:
  - 289
  - 289
  sha256_short12: 453f3d04adc7
  bytes: 27
  LF: 1
  kind: 使用点
  used_for: sb.s_flags 赋值
- source: SH
  lines:
  - 290
  - 290
  sha256_short12: ad5d3bece58a
  bytes: 26
  LF: 1
  kind: 使用点
  used_for: sb.s_flags 赋值
- source: SH
  lines:
  - 291
  - 291
  sha256_short12: f60c5308df77
  bytes: 36
  LF: 1
  kind: 使用点
  used_for: sb.s_maxbytes 赋值
- source: SH
  lines:
  - 292
  - 292
  sha256_short12: b0996d5a274a
  bytes: 30
  LF: 1
  kind: 使用点
  used_for: sb.s_blocksize 赋值
- source: SH
  lines:
  - 293
  - 293
  sha256_short12: c93470ac2853
  bytes: 28
  LF: 1
  kind: 使用点
  used_for: sb.s_magic 赋值
- source: SH
  lines:
  - 294
  - 294
  sha256_short12: f25311291fa9
  bytes: 24
  LF: 1
  kind: 使用点
  used_for: sb.s_op 赋值
- source: SH
  lines:
  - 299
  - 299
  sha256_short12: 60182b160cb3
  bytes: 34
  LF: 1
  kind: 使用点
  used_for: sb.s_root 赋值
- source: SH
  lines:
  - 428
  - 428
  sha256_short12: cf397231e2af
  bytes: 11
  LF: 1
  kind: 使用点
  used_for: shmem_init_fs_context 返回或委托入口
- source: SH
  lines:
  - 302
  - 302
  sha256_short12: cf397231e2af
  bytes: 11
  LF: 1
  kind: 使用点
  used_for: shmem_fill_super 返回或委托入口
- source: SH
  lines:
  - 311
  - 311
  sha256_short12: b621feb788aa
  bytes: 46
  LF: 1
  kind: 使用点
  used_for: shmem_get_tree 返回或委托入口
- source: SH
  lines:
  - 296
  - 296
  sha256_short12: 3328a33900e2
  bytes: 77
  LF: 1
  kind: 使用点
  used_for: inode 边界参数
- source: SH
  lines:
  - 285
  - 285
  sha256_short12: 4db859498626
  bytes: 21
  LF: 1
  kind: 使用点
  used_for: 已观察的布尔门
- source: SH
  lines:
  - 297
  - 297
  sha256_short12: 2654e115f865
  bytes: 20
  LF: 1
  kind: 使用点
  used_for: 已观察的布尔门
- source: SH
  lines:
  - 300
  - 300
  sha256_short12: b76d71de7fc4
  bytes: 25
  LF: 1
  kind: 使用点
  used_for: 已观察的布尔门
- source: SH
  lines:
  - 421
  - 421
  sha256_short12: 1ef65abdda70
  bytes: 50
  LF: 1
  kind: 使用点
  used_for: 夹具供应与本体清理界面
- source: SH
  lines:
  - 284
  - 284
  sha256_short12: 8a359c5c0cf0
  bytes: 56
  LF: 1
  kind: 使用点
  used_for: 夹具供应与本体清理界面
- source: LIB
  lines:
  - 52
  - 52
  sha256_short12: 7f929858f844
  bytes: 18
  LF: 1
  kind: 使用点
  used_for: pseudo_fs_fill_super 返回或委托入口
- source: SUP
  lines:
  - 314
  - 314
  sha256_short12: 84f4b1af79e9
  bytes: 13
  LF: 1
  kind: 使用点
  used_for: vfs_get_super 返回或委托入口
- source: SH
  lines:
  - 286
  - 286
  sha256_short12: 7f929858f844
  bytes: 18
  LF: 1
  kind: 使用点
  used_for: shmem_fill_super 返回或委托入口
- source: SH
  lines:
  - 275
  - 275
  sha256_short12: e39436e76485
  bytes: 23
  LF: 1
  kind: 使用点
  used_for: sb.s_fs_info 赋值
- source: SH
  lines:
  - 306
  - 306
  sha256_short12: 759c845454ec
  bytes: 17
  LF: 1
  kind: 使用点
  used_for: shmem_fill_super 返回或委托入口
- source: SH
  lines:
  - 273
  - 275
  sha256_short12: 39a1b7bd7299
  bytes: 80
  LF: 3
  kind: 使用点
  used_for: 夹具供应与本体清理界面
- source: SH
  lines:
  - 163
  - 163
  sha256_short12: 5b2d6475ea77
  bytes: 28
  LF: 1
  kind: 使用点
  used_for: f_type 写点
- source: SH
  lines:
  - 164
  - 164
  sha256_short12: 1b16020af6d0
  bytes: 27
  LF: 1
  kind: 使用点
  used_for: f_bsize 写点
- source: SH
  lines:
  - 165
  - 165
  sha256_short12: 088691655121
  bytes: 28
  LF: 1
  kind: 使用点
  used_for: f_namelen 写点
- source: SH
  lines:
  - 175
  - 175
  sha256_short12: cf397231e2af
  bytes: 11
  LF: 1
  kind: 使用点
  used_for: 报告返回、图节点 R
- source: SH
  lines:
  - 167
  - 167
  sha256_short12: 871bc52fe48b
  bytes: 38
  LF: 1
  kind: 使用点
  used_for: f_blocks 写点、图节点 WB
- source: SH
  lines:
  - 170
  - 170
  sha256_short12: 045bf121244c
  bytes: 37
  LF: 1
  kind: 使用点
  used_for: f_files 写点
- source: SH
  lines:
  - 171
  - 171
  sha256_short12: 82a57983ebac
  bytes: 38
  LF: 1
  kind: 使用点
  used_for: f_ffree 写点
- source: LIB
  lines:
  - 30
  - 30
  sha256_short12: a69e58f98898
  bytes: 38
  LF: 1
  kind: 使用点
  used_for: f_type 写点
- source: LIB
  lines:
  - 31
  - 31
  sha256_short12: 1b16020af6d0
  bytes: 27
  LF: 1
  kind: 使用点
  used_for: f_bsize 写点
- source: LIB
  lines:
  - 32
  - 32
  sha256_short12: 088691655121
  bytes: 28
  LF: 1
  kind: 使用点
  used_for: f_namelen 写点
- source: LIB
  lines:
  - 33
  - 33
  sha256_short12: cf397231e2af
  bytes: 11
  LF: 1
  kind: 使用点
  used_for: 报告返回
- source: SH
  lines:
  - 161
  - 165
  sha256_short12: 597b4458421a
  bytes: 135
  LF: 5
  kind: 使用点
  used_for: 图节点 E
- source: SH
  lines:
  - 166
  - 166
  sha256_short12: 43f1efac0860
  bytes: 27
  LF: 1
  kind: 使用点
  used_for: 图节点 B
- source: SH
  lines:
  - 169
  - 169
  sha256_short12: 70a7dbaa16a5
  bytes: 27
  LF: 1
  kind: 使用点
  used_for: 图节点 I
- source: SH
  lines:
  - 170
  - 171
  sha256_short12: ba6fafd0ec6b
  bytes: 75
  LF: 2
  kind: 使用点
  used_for: 图节点 WI
- source: SH
  lines:
  - 163
  - 166
  sha256_short12: bdd5c3c6e8f2
  bytes: 110
  LF: 4
  kind: 使用点
  used_for: 图边 e01 E→B
- source: SH
  lines:
  - 166
  - 168
  sha256_short12: 1c853f115174
  bytes: 68
  LF: 3
  kind: 使用点
  used_for: 图边 e02 B→WB
- source: SH
  lines:
  - 166
  - 169
  sha256_short12: 815e24438533
  bytes: 95
  LF: 4
  kind: 使用点
  used_for: 图边 e03 B→I
- source: SH
  lines:
  - 167
  - 169
  sha256_short12: 9aac074af365
  bytes: 68
  LF: 3
  kind: 使用点
  used_for: 图边 e04 WB→I
- source: SH
  lines:
  - 169
  - 172
  sha256_short12: 14b7ceb6f1b4
  bytes: 105
  LF: 4
  kind: 使用点
  used_for: 图边 e05 I→WI
- source: SH
  lines:
  - 169
  - 175
  sha256_short12: 490e74a4e5b7
  bytes: 169
  LF: 7
  kind: 使用点
  used_for: 图边 e06 I→R
- source: SH
  lines:
  - 170
  - 175
  sha256_short12: 02d6e194b7c9
  bytes: 142
  LF: 6
  kind: 使用点
  used_for: 图边 e07 WI→R
- source: T206
  lines:
  - 1885
  - 1885
  sha256_short12: 9bd762421d42
  bytes: 741
  LF: 1
  kind: 使用点
  used_for: 前题技术边界
- source: OLD38
  lines:
  - 39
  - 53
  sha256_short12: 0631275e3239
  bytes: 2885
  LF: 15
  kind: 使用点
  used_for: 已辨析 FAT 的位置
- source: OLD48
  lines:
  - 22
  - 22
  sha256_short12: b0cd6c953e2d
  bytes: 602
  LF: 1
  kind: 使用点
  used_for: 已辨析 devtmpfs 的线程边界
- source: OLD48
  lines:
  - 32
  - 32
  sha256_short12: 8d2f874fa851
  bytes: 248
  LF: 1
  kind: 使用点
  used_for: 已辨析 devtmpfs 的挂载边界
history_ids:
- MyOS2:207:U207-01
source_quote_links:
  V1: evidence.md#L1292-L1296
  V2: evidence.md#L1305-L1309
  V3: evidence.md#L1318-L1322
  V4: evidence.md#L1331-L1334
  V5: evidence.md#L1343-L1346
  V6: evidence.md#L1355-L1359
F_direct_assignments: 81
report_totals:
  C:
    positions: 96
    writes: 27
    changes: 24
    equal_writes: 3
    retained: 69
  P01:
    positions: 64
    writes: 17
    changes: 10
    equal_writes: 7
    retained: 47
  P02:
    positions: 80
    writes: 22
    changes: 13
    equal_writes: 9
    retained: 58
  all:
    positions: 240
    writes: 66
    changes: 47
    equal_writes: 19
    retained: 174
graph_totals:
  all:
    cells: 28
    positive: 16
    zero: 12
    traversals: 16
  sample_C02_C03:
    cells: 14
    positive: 8
    zero: 6
    traversals: 8
  per_case:
    C01:
      cells: 7
      positive: 3
      zero: 4
      traversals: 3
    C02:
      cells: 7
      positive: 4
      zero: 3
      traversals: 4
    C03:
      cells: 7
      positive: 4
      zero: 3
      traversals: 4
    C04:
      cells: 7
      positive: 5
      zero: 2
      traversals: 5
  returns:
    C01: 0
    C02: 0
    C03: 0
    C04: 0
---

# 第 207 批超级块操作与 statfs

pseudo 根据整张操作表指针选路。零指针给默认表，非空指针给夹具 K 或块设备表。块设备表的统计成员没有活动初始化，F03 在资格检查处结束。tmpfs 把 shmem_ops 装到超级块，并通过自己的私有对象取两个容量。

报告器都写 4096 和 255。simple 从 dentry 对应超级块取 magic，shmem 使用常量 0x01021994，即使夹具 s_magic 为 0x77。shmem 的两项配额门分别控制总块数和 inode 两槽。缓冲复用时，未进入的分支保留原槽。 [simple 写点](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/libfs.c#L28-L34) · [shmem 写点](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/shmem.c#L159-L176) · [块设备全表](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/bdev.c#L76-L82)

206 追到挂载上下文入口的类型实参。38 的两套 FAT 表、48 的 devtmpfs 工作线程及挂载返回是相邻材料。本批由给定上下文或者回调参数起步，在内核输出和返回处截止。 [206 边界](https://github.com/08822407d/MyOS2/blob/f0a53e9be8cc/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fs-type-registry-206/kernel-fs-type-registry.md#L1885) · [FAT 表](https://github.com/08822407d/MyOS2/blob/f0a53e9be8cc/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-fat-superblock-binding-38/fat-superblock-binding.md#L39-L53) · [devtmpfs 工作线程](https://github.com/08822407d/MyOS2/blob/f0a53e9be8cc/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-devtmpfs-setup-48/devtmpfs-setup.md#L22) · [devtmpfs 挂载返回](https://github.com/08822407d/MyOS2/blob/f0a53e9be8cc/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-devtmpfs-setup-48/devtmpfs-setup.md#L32)

## 操作表和七个填充夹具

上层 init 绑定的是 fs_context_operations。该表的 get_tree 回调把 fill 传给 get_tree_nodev，后者用独立超级块枚举进入 vfs_get_super。给定的 sb 有根时，SB_ACTIVE 写和 fill 都随条件块略过，fc.root 仍经 dget 取得。F01 至 F07 的 sb 起初均无根。成功路径先按 fill 源句安装根，再写 SB_ACTIVE 和 fc.root。dget 的活动体返回该 dentry 指针。 [上层对象链](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/super.c#L291-L321) · [dget](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/dcache.h#L281-L286)

| 对象 | 活动初始化成员 | 原文保留的注释成员 |
|---|---|---|
| `simple_super_operations` | statfs=simple_statfs | — [原表](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/libfs.c#L36-L38) |
| `bdev_sops` | alloc_inode=bdev_alloc_inode、free_inode=bdev_free_inode | statfs、drop_inode、evict_inode [原表](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/bdev.c#L76-L82) |
| `shmem_ops` | alloc_inode=shmem_alloc_inode、destroy_inode=shmem_destroy_inode、statfs=shmem_statfs、put_super=shmem_put_super | free_inode、show_options、evict_inode、drop_inode [原表](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/shmem.c#L406-L415) |
| `pseudo_fs_context_ops` | free=pseudo_fs_free、get_tree=pseudo_fs_get_tree | — [原表](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/libfs.c#L79-L82) |
| `shmem_fs_context_ops` | free=shmem_free_fc、get_tree=shmem_get_tree | parse_monolithic、parse_param、reconfigure [原表](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/shmem.c#L324-L330) |
| `bd_type` | name="bdev"、init_fs_context=bd_init_fs_context、kill_sb=kill_anon_super、fs_supers=LIST_HEADER_INIT(bd_type.fs_supers) | — [原表](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/bdev.c#L99-L104) |
| `shmem_fs_type` | name="tmpfs"、init_fs_context=shmem_init_fs_context、kill_sb=kill_litter_super、fs_flags=FS_USERNS_MOUNT | owner [原表](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/shmem.c#L431-L437) |


聚合初始值下，未指定的函数指针为零。F02 的 K 仅由夹具供应其 statfs，Dnew 是独立的 dentry 操作表。shmem 的 fs_context 私有选项 mode 为八进制 01777，根助手实际收到的是零 sbinfo.mode 与 S_IFDIR 组合，即八进制 040000。pseudo 直接写根 inode 的 mode 为八进制 040600。两种根助手的内部效果按夹具供应。

超块的 s_maxbytes 取 9223372036854775807，按 loff_t 保存。fc.sb_flags 和 fc.s_iflags 是 unsigned int，sb.s_flags 与 sb.s_iflags 是 unsigned long，各自记录。SB_NOUSER 保留原表达式和目标类型。pseudo 将它写入 fc.sb_flags；shmem 在 fill 写 sb.s_flags 的 SB_NOUSER 和 SB_NOSEC；成功的新根路径再写 sb.s_flags 的 SB_ACTIVE。标志传递之外的分配器内部行为留在题设界面。 [shmem fill](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/shmem.c#L284-L306) · [shmem init](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/shmem.c#L421-L428) · [pseudo fill](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/libfs.c#L45-L66) · [上下文标志类型](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs_context.h#L94-L104)

| 案 | init 返回 | fill / get_tree | 检查终点 | 可观察投影 | 直接写 |
|---|---|---|---|---|---:|
| F01 | PCTX_F01 | 0 / 0 | ELIGIBLE | 0x4053，默认表且 dops 写为 NULL，根和 fc.root 指向本案同一根。 [A](facts-and-boundaries.yaml#L2377) · [B](kernel-superblock-statfs-paths.dot#L2344) | 14 |
| F02 | PCTX_F02 | 0 / 0 | ELIGIBLE | 0x4053，选夹具 K，dops 写为 Dnew，根正常发布。 [A](facts-and-boundaries.yaml#L2378) · [B](kernel-superblock-statfs-paths.dot#L2345) | 14 |
| F03 | PCTX_F03 → 0 | 0 / 0 | NO_CALLBACK | 0x62646576，fc.s_iflags 写 SB_I_CGROUPWB，ctx.ops 指向 bdev_sops，根正常发布，报告返回不适用。 [A](facts-and-boundaries.yaml#L2379) · [B](kernel-superblock-statfs-paths.dot#L2346) | 16 |
| F04 | 0 | 0 / 0 | ELIGIBLE | 0x01021994，选 shmem_ops，安装 SBI_F04，其 mode 为零，根正常发布。 [A](facts-and-boundaries.yaml#L2380) · [B](kernel-superblock-statfs-paths.dot#L2347) | 13 |
| F05 | PCTX_F05 | -12 / -12 | NOT_REACHED | inode 为空前写完 s_maxbytes、s_blocksize、s_magic 和 s_op；s_root 与 fc.root 为 NULL，s_d_op 保持 Dold。 [A](facts-and-boundaries.yaml#L2381) · [B](kernel-superblock-statfs-paths.dot#L2348) | 9 |
| F06 | 0 | -12 / -12 | NOT_REACHED | sbinfo 分配门立即返回，超块投影保留 8192、1024、0x1133、Kold、Fkeep、Dold 和两个 NULL。 [A](facts-and-boundaries.yaml#L2382) · [B](kernel-superblock-statfs-paths.dot#L2349) | 3 |
| F07 | 0 | -12 / -12 | NOT_REACHED | 将 s_root 从 NULL 明写为 NULL，shmem_put_super 释放 SBI_F07 后清空 s_fs_info。选表、魔数、大小、NOUSER/NOSEC 写已经发生。fc.root 保持 NULL。 [A](facts-and-boundaries.yaml#L2383) · [B](kernel-superblock-statfs-paths.dot#L2350) | 12 |

共 81 笔 F 组直接赋值。F02 另有两笔题设赋值，F 组与报告统计分开。所有填充层、有效观察期、赋值目标及前后值可从上表 A、B 取回。

## 输出缓冲区的 16 个槽

按 struct kstatfs 的声明顺序展开。S 为 101 到 116，Z 全零。下表的行组头给出从左到右的字段顺序。

| 元素 | 位置 | 声明类型 |
|---|---:|---|
| `f_type` | 1 | `long` |
| `f_bsize` | 2 | `long` |
| `f_blocks` | 3 | `u64` |
| `f_bfree` | 4 | `u64` |
| `f_bavail` | 5 | `u64` |
| `f_files` | 6 | `u64` |
| `f_ffree` | 7 | `u64` |
| `f_fsid.val[0]` | 8 | `int` |
| `f_fsid.val[1]` | 9 | `int` |
| `f_namelen` | 10 | `long` |
| `f_frsize` | 11 | `long` |
| `f_flags` | 12 | `long` |
| `f_spare[0]` | 13 | `long` |
| `f_spare[1]` | 14 | `long` |
| `f_spare[2]` | 15 | `long` |
| `f_spare[3]` | 16 | `long` |

[kstatfs 的 12 个成员](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/statfs.h#L8-L21) · [两个 fsid 元素](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/posix_types.h#L79-L83)

零配额在 C01 上保留 S 的值。C03 的 f_ffree 来自明写的零，空白路径上的零仍来自 Z。C06 的 f_blocks=103 和 f_files=106 发生等值写；f_ffree 由 107 改为 37。f_bfree、f_bavail、f_fsid、f_frsize、f_flags 及四个备用槽在两种报告器中均沿用输入。 [两道容量门与零值注释](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/shmem.c#L161-L175)

| 单案 | 目的槽前值 | 目的槽后值 | 写/变/等值/保留 | int 返回 | 原行 |
|---|---|---|---|---:|---|
| C01 | `[101,102,103,104,105,106,107,108,109,110,111,112,113,114,115,116]` | `[16914836,4096,103,104,105,106,107,108,109,255,111,112,113,114,115,116]` | 3/3/0/13 | 0 | [A](facts-and-boundaries.yaml#L2385) · [B](kernel-superblock-statfs-paths.dot#L2352) |
| C02 | `[101,102,103,104,105,106,107,108,109,110,111,112,113,114,115,116]` | `[16914836,4096,64,104,105,106,107,108,109,255,111,112,113,114,115,116]` | 4/4/0/12 | 0 | [A](facts-and-boundaries.yaml#L2386) · [B](kernel-superblock-statfs-paths.dot#L2353) |
| C03 | `[0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0]` | `[16914836,4096,0,0,0,17,0,0,0,255,0,0,0,0,0,0]` | 5/4/1/11 | 0 | [A](facts-and-boundaries.yaml#L2387) · [B](kernel-superblock-statfs-paths.dot#L2354) |
| C04 | `[101,102,103,104,105,106,107,108,109,110,111,112,113,114,115,116]` | `[16914836,4096,4294967301,104,105,4294967299,17,108,109,255,111,112,113,114,115,116]` | 6/6/0/10 | 0 | [A](facts-and-boundaries.yaml#L2388) · [B](kernel-superblock-statfs-paths.dot#L2355) |
| C05 | `[101,102,103,104,105,106,107,108,109,110,111,112,113,114,115,116]` | `[82,4096,103,104,105,106,107,108,109,255,111,112,113,114,115,116]` | 3/3/0/13 | 0 | [A](facts-and-boundaries.yaml#L2389) · [B](kernel-superblock-statfs-paths.dot#L2356) |
| C06 | `[101,102,103,104,105,106,107,108,109,110,111,112,113,114,115,116]` | `[16914836,4096,103,104,105,106,37,108,109,255,111,112,113,114,115,116]` | 6/4/2/10 | 0 | [A](facts-and-boundaries.yaml#L2390) · [B](kernel-superblock-statfs-paths.dot#L2357) |

| 连续步 | 输入→目标 | L 前→后 | R 前→后 | 写/变/等值/保留 | int 返回 | 原行 |
|---|---|---|---|---|---:|---|
| P01.1 | C04→L | `[101,102,103,104,105,106,107,108,109,110,111,112,113,114,115,116]` → `[16914836,4096,4294967301,104,105,4294967299,17,108,109,255,111,112,113,114,115,116]` | `[0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0]` → `[0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0]` | 6/6/0/10 | 0 | [A](facts-and-boundaries.yaml#L2391) · [B](kernel-superblock-statfs-paths.dot#L2358) |
| P01.2 | C01→L | `[16914836,4096,4294967301,104,105,4294967299,17,108,109,255,111,112,113,114,115,116]` → `[16914836,4096,4294967301,104,105,4294967299,17,108,109,255,111,112,113,114,115,116]` | `[0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0]` → `[0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0]` | 3/0/3/13 | 0 | [A](facts-and-boundaries.yaml#L2392) · [B](kernel-superblock-statfs-paths.dot#L2359) |
| P01.3 | C05→L | `[16914836,4096,4294967301,104,105,4294967299,17,108,109,255,111,112,113,114,115,116]` → `[82,4096,4294967301,104,105,4294967299,17,108,109,255,111,112,113,114,115,116]` | `[0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0]` → `[0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0]` | 3/1/2/13 | 0 | [A](facts-and-boundaries.yaml#L2393) · [B](kernel-superblock-statfs-paths.dot#L2360) |
| P01.4 | C03→L | `[82,4096,4294967301,104,105,4294967299,17,108,109,255,111,112,113,114,115,116]` → `[16914836,4096,4294967301,104,105,17,0,108,109,255,111,112,113,114,115,116]` | `[0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0]` → `[0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0]` | 5/3/2/11 | 0 | [A](facts-and-boundaries.yaml#L2394) · [B](kernel-superblock-statfs-paths.dot#L2361) |
| P02.1 | C02→L | `[101,102,103,104,105,106,107,108,109,110,111,112,113,114,115,116]` → `[16914836,4096,64,104,105,106,107,108,109,255,111,112,113,114,115,116]` | `[0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0]` → `[0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0]` | 4/4/0/12 | 0 | [A](facts-and-boundaries.yaml#L2395) · [B](kernel-superblock-statfs-paths.dot#L2362) |
| P02.2 | C04→R | `[16914836,4096,64,104,105,106,107,108,109,255,111,112,113,114,115,116]` → `[16914836,4096,64,104,105,106,107,108,109,255,111,112,113,114,115,116]` | `[0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0]` → `[16914836,4096,4294967301,0,0,4294967299,17,0,0,255,0,0,0,0,0,0]` | 6/6/0/10 | 0 | [A](facts-and-boundaries.yaml#L2396) · [B](kernel-superblock-statfs-paths.dot#L2363) |
| P02.3 | C06→L | `[16914836,4096,64,104,105,106,107,108,109,255,111,112,113,114,115,116]` → `[16914836,4096,103,104,105,106,37,108,109,255,111,112,113,114,115,116]` | `[16914836,4096,4294967301,0,0,4294967299,17,0,0,255,0,0,0,0,0,0]` → `[16914836,4096,4294967301,0,0,4294967299,17,0,0,255,0,0,0,0,0,0]` | 6/2/4/10 | 0 | [A](facts-and-boundaries.yaml#L2397) · [B](kernel-superblock-statfs-paths.dot#L2364) |
| P02.4 | C01→R | `[16914836,4096,103,104,105,106,37,108,109,255,111,112,113,114,115,116]` → `[16914836,4096,103,104,105,106,37,108,109,255,111,112,113,114,115,116]` | `[16914836,4096,4294967301,0,0,4294967299,17,0,0,255,0,0,0,0,0,0]` → `[16914836,4096,4294967301,0,0,4294967299,17,0,0,255,0,0,0,0,0,0]` | 3/0/3/13 | 0 | [A](facts-and-boundaries.yaml#L2398) · [B](kernel-superblock-statfs-paths.dot#L2365) |
| P02.5 | C05→L | `[16914836,4096,103,104,105,106,37,108,109,255,111,112,113,114,115,116]` → `[82,4096,103,104,105,106,37,108,109,255,111,112,113,114,115,116]` | `[16914836,4096,4294967301,0,0,4294967299,17,0,0,255,0,0,0,0,0,0]` → `[16914836,4096,4294967301,0,0,4294967299,17,0,0,255,0,0,0,0,0,0]` | 3/1/2/13 | 0 | [A](facts-and-boundaries.yaml#L2399) · [B](kernel-superblock-statfs-paths.dot#L2366) |

| 报告分组 | 操作数 | 目标位置分母 | 写/变/等值/保留 |
|---|---:|---:|---|
| C | 6 | 96 | 27/24/3/69 |
| P01 | 4 | 64 | 17/10/7/47 |
| P02 | 5 | 80 | 22/13/9/58 |
| all | 15 | 240 | 66/47/19/174 |

分母为每次的 16 个目标槽。连续序列的另一缓冲也按前后向量复核，P01 四步共 64 槽、P02 五步共 80 槽完整保留，分列于目标槽分母之外。 每图格/正/零/穿越为 28/16/12/16，两案抽样为 14/8/6/8。

静态普通值只支持给定实例的选择和赋值。实际构建、对象、报告与 ABI 依 U207-01 的证据门办理。完整本地 P9 和项目运行均为 NOT_RUN。
