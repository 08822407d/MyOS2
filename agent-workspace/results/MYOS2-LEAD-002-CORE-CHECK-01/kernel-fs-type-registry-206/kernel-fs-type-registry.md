---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-FS-TYPE-REGISTRY-206
batch: 206
record_type: 源码关系与普通值轨迹
evidence_class: 固定文本、原始字节与指定普通值的静态证据
authored_by: MYOS2-LEAD-002-CODEX-EXEC-66
author_task_id: 01a28c7b-1db8-7093-8c63-00b029d6a914
produced_by: gpt-6.2-sol
client_model: gpt-6.2-sol
client_reasoning_effort: max
model_per_owner: gpt-6.2-sol / max
backend_attestation: UNATTESTED
contract_designed_by: MYOS2-LEAD-002-CODEX-DESIGN-206
designer_task_id: 01a278e3-85db-7282-b9af-22158b83b94d
publication_assignment: MYOS2-A-X16
coordinator_task_id: 01a2774a-a608-7312-9911-47c115a34886
coordinator_client: gpt-6.3-astra / ultra
subscription: OWNER_EXISTING_SUBSCRIPTION
independent_review: PENDING
mainline_acceptance: PENDING
publication_state: LOCAL_CANDIDATE_PENDING_PUBLICATION_AND_AUTHOR_G04
actual_G04: PENDING_POST_PUBLICATION
date: '2026-12-19'
date_timezone: Asia/Shanghai
phase: 2
base_snapshot: time @ a039d9803ade（短12）
source_pin_short12: a039d9803ade
read_channel: mixed
read_channel_detail: Git 固定对象及实际保存的 API 原件、本机原读账
status: author_frozen_candidate
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
open_questions:
- CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-01 待独审
- CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-02 待独审
- MyOS2:206:U206-01 待实际同实例证据
execution_source: MyOS2 工作令第 31 条、Owner 在 MYOS2-A-X16 原生轮恢复、正式 276 号合同
source_range_digest_method: 物理行闭区间。SHA-256 短12 以原始字节计算，有 LF 就保留，原末行无 LF 照实
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DENTRY-TYPE-STATE-205-review.md
- snapshots/window-206-210/round-206/dispatches/author.json
- agent-workspace/lead/MYOS2-LEAD-002/276-kernel-fs-type-registry-contract.md
- mykernel/include/linux/compiler/compiler.h
- mykernel/include/linux/fs/fs_context.h
- mykernel/include/linux/compiler/compiler_types.h
- mykernel/include/linux/fs/dcache.h
- mykernel/include/linux/compiler/myos_debug_option.h
- mykernel/drivers/base/devtmpfs.c
- mykernel/include/uapi/asm-generic/errno-base.h
- mykernel/fs/fat/namei_vfat.c
- mykernel/include/linux/fs/fs.h
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/kernel-dentry-type-state.md
- mykernel/lib/lib_type_declaration.h
- mykernel/lib/list/double_list.c
- mykernel/lib/list/double_list.h
- mykernel/lib/lib_types.h
- mykernel/lib/list/double_list_types.h
- mykernel/fs/vfs/namespace.c
- mykernel/scripts/options_flags.cmake
- snapshots/window-206-210/owner-resume.bound.json
- mykernel/fs/vfs/filesystems.c
- mykernel/include/linux/kernel/asm-generic/rwonce.h
- mykernel/include/linux/kernel/stddef.h
- mykernel/lib/string/string.c
- mykernel/include/linux/lib/string.h
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-boundaries-07/user-entry-console.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-fat-superblock-binding-38/fat-superblock-binding.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-devtmpfs-setup-48/devtmpfs-setup.md
- mykernel/include/linux/fs/vfs_s_defs.h
- mykernel/include/linux/kernel/types.h
- agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
source_versions:
  AD205:
    path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DENTRY-TYPE-STATE-205-review.md
    commit_short12: ab7c231e3cc5
    blob_short12: 3c65bd5eecca
    sha256_short12: 8a90d44d82a4
    bytes: 49339
    LF: 494
    physical_lines: 494
    channel: Git 固定对象
  BIND:
    path: snapshots/window-206-210/round-206/dispatches/author.json
    commit_short12: null
    blob_short12: null
    sha256_short12: ac9f5f2cb450
    bytes: 639
    LF: 17
    physical_lines: 17
    channel: 本机保存原件
  C276:
    path: agent-workspace/lead/MYOS2-LEAD-002/276-kernel-fs-type-registry-contract.md
    commit_short12: ab7c231e3cc5
    blob_short12: cd72fcbdaccf
    sha256_short12: b23369e45de0
    bytes: 73896
    LF: 557
    physical_lines: 557
    channel: Git 固定对象
  COMP:
    path: mykernel/include/linux/compiler/compiler.h
    commit_short12: a039d9803ade
    blob_short12: 776d8cf51de2
    sha256_short12: 57b5a2318dcb
    bytes: 7840
    LF: 248
    physical_lines: 248
    channel: Git 固定对象
  CTX:
    path: mykernel/include/linux/fs/fs_context.h
    commit_short12: a039d9803ade
    blob_short12: d589139ec377
    sha256_short12: e500da697354
    bytes: 9061
    LF: 242
    physical_lines: 243
    channel: Git 固定对象
  CTYPES:
    path: mykernel/include/linux/compiler/compiler_types.h
    commit_short12: a039d9803ade
    blob_short12: 77c23bdeda76
    sha256_short12: 23be454660b2
    bytes: 14108
    LF: 427
    physical_lines: 427
    channel: Git 固定对象
  DCH:
    path: mykernel/include/linux/fs/dcache.h
    commit_short12: a039d9803ade
    blob_short12: 72fdb5b01968
    sha256_short12: 9c0b60332c9b
    bytes: 13463
    LF: 415
    physical_lines: 416
    channel: Git 固定对象
  DEBUG:
    path: mykernel/include/linux/compiler/myos_debug_option.h
    commit_short12: a039d9803ade
    blob_short12: bae21b81b371
    sha256_short12: e2ec4a998830
    bytes: 359
    LF: 18
    physical_lines: 19
    channel: Git 固定对象
  DEV:
    path: mykernel/drivers/base/devtmpfs.c
    commit_short12: a039d9803ade
    blob_short12: 633678e473c0
    sha256_short12: 56803d8e838f
    bytes: 9781
    LF: 445
    physical_lines: 445
    channel: Git 固定对象
  ERR:
    path: mykernel/include/uapi/asm-generic/errno-base.h
    commit_short12: a039d9803ade
    blob_short12: 8705e60aee51
    sha256_short12: 14ba3fde1b5a
    bytes: 1665
    LF: 42
    physical_lines: 42
    channel: Git 固定对象
  FAT:
    path: mykernel/fs/fat/namei_vfat.c
    commit_short12: a039d9803ade
    blob_short12: ab8f748f3b82
    sha256_short12: 6542e80090fd
    bytes: 7966
    LF: 322
    physical_lines: 323
    channel: Git 固定对象
  FS:
    path: mykernel/include/linux/fs/fs.h
    commit_short12: a039d9803ade
    blob_short12: fe527991618b
    sha256_short12: a05313d1cfc5
    bytes: 121597
    LF: 3508
    physical_lines: 3509
    channel: Git 固定对象
  H205:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/kernel-dentry-type-state.md
    commit_short12: 8a36a195b4bd
    blob_short12: 897f1fe3a313
    sha256_short12: 580f6af1e807
    bytes: 66892
    LF: 103
    physical_lines: 103
    channel: Git 固定对象
  LALIAS:
    path: mykernel/lib/lib_type_declaration.h
    commit_short12: a039d9803ade
    blob_short12: 6b606cc3a7d2
    sha256_short12: 16e6f0a09860
    bytes: 532
    LF: 24
    physical_lines: 25
    channel: Git 固定对象
  LDEF:
    path: mykernel/lib/list/double_list.c
    commit_short12: a039d9803ade
    blob_short12: 3b9ab682a5e3
    sha256_short12: 555e8cba7a55
    bytes: 48
    LF: 1
    physical_lines: 2
    channel: Git 固定对象
  LIST:
    path: mykernel/lib/list/double_list.h
    commit_short12: a039d9803ade
    blob_short12: 6e3e1aa8e724
    sha256_short12: b6922e81da76
    bytes: 19400
    LF: 694
    physical_lines: 695
    channel: Git 固定对象
  LTINC:
    path: mykernel/lib/lib_types.h
    commit_short12: a039d9803ade
    blob_short12: a88b161d4d0e
    sha256_short12: 62ff5f38af44
    bytes: 242
    LF: 10
    physical_lines: 11
    channel: Git 固定对象
  LTYPE:
    path: mykernel/lib/list/double_list_types.h
    commit_short12: a039d9803ade
    blob_short12: 2ef93df3fe63
    sha256_short12: d457017a2713
    bytes: 309
    LF: 17
    physical_lines: 18
    channel: Git 固定对象
  NS:
    path: mykernel/fs/vfs/namespace.c
    commit_short12: a039d9803ade
    blob_short12: a4b265167e99
    sha256_short12: 61a03064d70e
    bytes: 18554
    LF: 689
    physical_lines: 689
    channel: Git 固定对象
  OPTT:
    path: mykernel/scripts/options_flags.cmake
    commit_short12: a039d9803ade
    blob_short12: 6019436417ad
    sha256_short12: 67d64e8ae02f
    bytes: 2658
    LF: 84
    physical_lines: 85
    channel: Git 固定对象
  OWNER:
    path: snapshots/window-206-210/owner-resume.bound.json
    commit_short12: null
    blob_short12: null
    sha256_short12: fac445574896
    bytes: 1722
    LF: 42
    physical_lines: 42
    channel: 本机保存原件
  REG:
    path: mykernel/fs/vfs/filesystems.c
    commit_short12: a039d9803ade
    blob_short12: 274becc81cbb
    sha256_short12: d2f6eb8f4b0c
    bytes: 3827
    LF: 152
    physical_lines: 153
    channel: Git 固定对象
  RW:
    path: mykernel/include/linux/kernel/asm-generic/rwonce.h
    commit_short12: a039d9803ade
    blob_short12: 43007188d892
    sha256_short12: 91796959785e
    bytes: 3099
    LF: 91
    physical_lines: 91
    channel: Git 固定对象
  STDDEF:
    path: mykernel/include/linux/kernel/stddef.h
    commit_short12: a039d9803ade
    blob_short12: 73e39f650fb0
    sha256_short12: 9095ea85270e
    bytes: 3449
    LF: 99
    physical_lines: 100
    channel: Git 固定对象
  STR:
    path: mykernel/lib/string/string.c
    commit_short12: a039d9803ade
    blob_short12: cbb2752bc8b2
    sha256_short12: c62df8ee2e51
    bytes: 23528
    LF: 958
    physical_lines: 958
    channel: Git 固定对象
  STRH:
    path: mykernel/include/linux/lib/string.h
    commit_short12: a039d9803ade
    blob_short12: b99203323327
    sha256_short12: cf1b5462b4bc
    bytes: 10180
    LF: 308
    physical_lines: 308
    channel: Git 固定对象
  T07:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-boundaries-07/user-entry-console.md
    commit_short12: ab3b4b86662c
    blob_short12: a208e4ed3c0c
    sha256_short12: fa1fe54983e4
    bytes: 35046
    LF: 429
    physical_lines: 429
    channel: Git 固定对象
  T38:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-fat-superblock-binding-38/fat-superblock-binding.md
    commit_short12: 61a95d13dcb6
    blob_short12: 1776683c110b
    sha256_short12: ad27b1dc6e50
    bytes: 12808
    LF: 81
    physical_lines: 81
    channel: Git 固定对象
  T48:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-devtmpfs-setup-48/devtmpfs-setup.md
    commit_short12: d23aa99d2c3a
    blob_short12: 973e2404c3bd
    sha256_short12: 9f096d343bb3
    bytes: 13141
    LF: 87
    physical_lines: 87
    channel: Git 固定对象
  TYPE:
    path: mykernel/include/linux/fs/vfs_s_defs.h
    commit_short12: a039d9803ade
    blob_short12: 6d97b78b923b
    sha256_short12: 8705b046f1d9
    bytes: 1114
    LF: 51
    physical_lines: 52
    channel: Git 固定对象
  TYPES:
    path: mykernel/include/linux/kernel/types.h
    commit_short12: a039d9803ade
    blob_short12: ef531baa8317
    sha256_short12: 455ddf978d1c
    bytes: 6524
    LF: 240
    physical_lines: 241
    channel: Git 固定对象
  WO:
    path: agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
    commit_short12: 53e9f690119e
    blob_short12: ddc6117ded77
    sha256_short12: 199d80aca4e3
    bytes: 90690
    LF: 610
    physical_lines: 610
    channel: Git 固定对象
source_uses:
  authority_use:
    work_order:
      source: WO
      lines:
      - 603
      - 610
      sha256_short12: c96a36548cfc
      bytes: 2985
      LF: 8
      used_for: 阶段 2、本人实读、作者、协调发表者、另席独审和 G04
    owner_resume:
      source: OWNER
      lines:
      - 2
      - 24
      sha256_short12: 2b8ccbc154fd
      bytes: 833
      LF: 23
      used_for: Owner 在主线原生轮恢复 206–210，阶段和四分支基点
    author_binding:
      source: BIND
      lines:
      - 2
      - 16
      sha256_short12: 2b92e427a3c8
      bytes: 635
      LF: 15
      used_for: 本人角色、模型档位、任务 UUID 与唯一未来作者标记
    contract_delivery:
      source: C276
      lines:
      - 518
      - 531
      sha256_short12: e38130ce7684
      bytes: 3323
      LF: 14
      used_for: 六件范围、元数据、证据与待独审边界
  technical_source_uses:
    type_definition_and_includes:
    - source: REG
      lines:
      - 11
      - 11
      sha256_short12: 86926d343796
      bytes: 25
      LF: 1
      used_for: filesystems.c 引入 fs.h
    - source: FS
      lines:
      - 8
      - 8
      sha256_short12: 7f5aabc9dda3
      bytes: 30
      LF: 1
      used_for: fs.h 引入 dcache.h
    - source: DCH
      lines:
      - 18
      - 18
      sha256_short12: f93ce28dfb72
      bytes: 34
      LF: 1
      used_for: dcache.h 引入 VFS 前置类型
    - source: TYPE
      lines:
      - 24
      - 25
      sha256_short12: 8145a05567ef
      bytes: 70
      LF: 2
      used_for: struct file_system_type 声明和 fs_type_s 别名
    - source: FS
      lines:
      - 2312
      - 2313
      sha256_short12: d26c64c1a509
      bytes: 96
      LF: 2
      used_for: 类型定义起点及 read_super 对比入口
    - source: FS
      lines:
      - 2316
      - 2326
      sha256_short12: ccfbee6e998d
      bytes: 563
      LF: 11
      used_for: name、flags、FS_HAS_SUBTYPE=4、FS_REQUIRES_DEV=1、FS_ALLOW_IDMAP=32、接口声明
    - source: FS
      lines:
      - 2327
      - 2331
      sha256_short12: a3b0ca7a7226
      bytes: 152
      LF: 5
      used_for: kill_sb、链字段 next、表头 fs_supers；owner 声明为注释
    - source: FS
      lines:
      - 2342
      - 2342
      sha256_short12: c31fed893c19
      bytes: 14
      LF: 1
      used_for: 定义收口为 fs_type_s
    - source: FS
      lines:
      - 2392
      - 2393
      sha256_short12: 43948fe50730
      bytes: 94
      LF: 2
      used_for: 登记与注销的 int 接口原型
    - source: FS
      lines:
      - 3187
      - 3189
      sha256_short12: 0053ad2e3ddf
      bytes: 144
      LF: 3
      used_for: 查询及引用接口原型和返回类型
    - source: STDDEF
      lines:
      - 5
      - 8
      sha256_short12: 1f176f6c945d
      bytes: 72
      LF: 4
      used_for: 空指针宏原定义
    - source: REG
      lines:
      - 35
      - 36
      sha256_short12: adc25ae49115
      bytes: 109
      LF: 2
      used_for: 静态 tmp、名称、next、flags、首槽初值
    register:
    - source: REG
      lines:
      - 71
      - 80
      sha256_short12: c1820d4b2d07
      bytes: 240
      LF: 10
      used_for: 登记函数体起点、res、p、si_hdr、count 门、两个锚点比较及调用初始化
    - source: REG
      lines:
      - 82
      - 89
      sha256_short12: e71631778cd7
      bytes: 137
      LF: 8
      used_for: 类型 next 早退、strlen/find、p 解引用、-EBUSY 或写入槽、返回 res
    - source: ERR
      lines:
      - 22
      - 22
      sha256_short12: 9f55e9d072e9
      bytes: 49
      LF: 1
      used_for: EBUSY 原值宏，两个使用处带负号
    find_and_public_lookup:
    - source: REG
      lines:
      - 48
      - 56
      sha256_short12: 79e351dd08dc
      bytes: 223
      LF: 9
      used_for: 私有函数签名、p 初始化、逐槽比较、前移及返回槽地址
    - source: REG
      lines:
      - 121
      - 130
      sha256_short12: d53919edd1a8
      bytes: 271
      LF: 10
      used_for: 内部函数 int len、查找槽解引用、锁与引用注释及返回
    - source: REG
      lines:
      - 133
      - 153
      sha256_short12: e5b77ad6e1c4
      bytes: 554
      LF: 20
      used_for: 完整长度参与实际调用、返回、点号/标志/模块分支为注释
    - source: STR
      lines:
      - 17
      - 20
      sha256_short12: 40de349753f4
      bytes: 115
      LF: 4
      used_for: 通用实现文件引入类型和字符串声明
    - source: STR
      lines:
      - 354
      - 361
      sha256_short12: 42cb962c4222
      bytes: 241
      LF: 8
      used_for: strncmp 独立架构宏守卫和 size_t 签名
    - source: STR
      lines:
      - 362
      - 374
      sha256_short12: 4da9fa5c390c
      bytes: 175
      LF: 13
      used_for: unsigned char、逐字节、-1/+1、NUL-break、count 和 0 返回
    - source: STR
      lines:
      - 375
      - 376
      sha256_short12: 1a7021684478
      bytes: 34
      LF: 2
      used_for: strncmp 守卫闭合
    - source: STR
      lines:
      - 473
      - 478
      sha256_short12: b879e063de58
      bytes: 139
      LF: 6
      used_for: strlen 独立守卫和 size_t 返回签名
    - source: STR
      lines:
      - 479
      - 486
      sha256_short12: da78ebfb63d5
      bytes: 126
      LF: 8
      used_for: strlen 从起点到 NUL、指针差、守卫闭合
    - source: STRH
      lines:
      - 49
      - 51
      sha256_short12: 72f21bbed8e3
      bytes: 102
      LF: 3
      used_for: strncmp 守卫下原型 __kernel_size_t
    - source: STRH
      lines:
      - 86
      - 88
      sha256_short12: aaa172e87a1c
      bytes: 83
      LF: 3
      used_for: strlen 守卫下原型 __kernel_size_t
    unregister:
    - source: REG
      lines:
      - 104
      - 119
      sha256_short12: 6429d7dcd8e3
      bytes: 223
      LF: 16
      used_for: 注销签名、tmp 首槽、逐槽身份、两个左值存储的顺序、失败终点 -EINVAL
    - source: ERR
      lines:
      - 28
      - 28
      sha256_short12: e4a274862462
      bytes: 43
      LF: 1
      used_for: EINVAL=22 定义，注销及挂载早退使用负号
    header_init_configuration:
    - source: LALIAS
      lines:
      - 4
      - 11
      sha256_short12: 739f1d6404a4
      bytes: 173
      LF: 8
      used_for: 声明 List_s 和 List_hdr_s
    - source: LTINC
      lines:
      - 4
      - 6
      sha256_short12: f886b5a81065
      bytes: 73
      LF: 3
      used_for: 列表声明、定义头的共同包含
    - source: LTYPE
      lines:
      - 5
      - 16
      sha256_short12: 26e557be136b
      bytes: 156
      LF: 12
      used_for: 引入别名，定义 List_s 指针 next/prev、List_hdr_s 的 anchor 和 ulong count
    - source: TYPES
      lines:
      - 105
      - 105
      sha256_short12: b5c8f805b86d
      bytes: 32
      LF: 1
      used_for: ulong 为 unsigned long
    - source: LIST
      lines:
      - 5
      - 9
      sha256_short12: d50dac3d0737
      bytes: 127
      LF: 5
      used_for: 列表头引入 DEBUG 选项和列表类型
    - source: LIST
      lines:
      - 22
      - 27
      sha256_short12: c2fc625b0486
      bytes: 112
      LF: 6
      used_for: '#ifdef DEBUG 下的两个外部声明'
    - source: LIST
      lines:
      - 123
      - 123
      sha256_short12: 0ccad5aa2044
      bytes: 8
      LF: 1
      used_for: 声明分支闭合
    - source: LIST
      lines:
      - 138
      - 138
      sha256_short12: f4188c94f278
      bytes: 42
      LF: 1
      used_for: 定义守卫 defined(LIST_DEFINATION) || !(DEBUG)
    - source: LIST
      lines:
      - 147
      - 158
      sha256_short12: b6a30c39dbee
      bytes: 267
      LF: 12
      used_for: INIT_LIST_S 与 INIT_LIST_HEADER_S 的函数定义、count→next→prev 的调用顺序
    - source: LIST
      lines:
      - 693
      - 695
      sha256_short12: b939feead115
      bytes: 43
      LF: 2
      used_for: 两个头守卫闭合
    - source: LDEF
      lines:
      - 1
      - 2
      sha256_short12: 555e8cba7a55
      bytes: 48
      LF: 1
      used_for: 独立翻译单元先定义 LIST_DEFINATION，拼写照原文，再引头
    - source: DEBUG
      lines:
      - 4
      - 16
      sha256_short12: 38afef4508cc
      bytes: 259
      LF: 13
      used_for: 引 compiler.h，按 DEBUG 是否定义展开 PREFIX_STATIC_INLINE
    - source: COMP
      lines:
      - 246
      - 246
      sha256_short12: e65428b6b033
      bytes: 32
      LF: 1
      used_for: compiler.h 引 rwonce.h
    - source: CTYPES
      lines:
      - 363
      - 366
      sha256_short12: 6f269a0bdfd9
      bytes: 217
      LF: 4
      used_for: __native_word 比较 char/short/int/long 的 sizeof
    - source: RW
      lines:
      - 20
      - 25
      sha256_short12: ba3b93dc5bd3
      bytes: 131
      LF: 6
      used_for: rwonce 宏在非汇编守卫内并引入类型宏
    - source: RW
      lines:
      - 35
      - 38
      sha256_short12: ba595cc96335
      bytes: 193
      LF: 4
      used_for: WRITE_ONCE 类型要求为 native word 大小或 sizeof(long long)
    - source: RW
      lines:
      - 54
      - 63
      sha256_short12: ecef50d6a358
      bytes: 265
      LF: 10
      used_for: WRITE_ONCE 先类型要求、再经 volatile typeof(x) 左值赋值
    - source: OPTT
      lines:
      - 16
      - 23
      sha256_short12: 04510170d75f
      bytes: 242
      LF: 8
      used_for: 给定 Debug/Release 两个选项分支
    - source: OPTT
      lines:
      - 29
      - 36
      sha256_short12: e5740aaf10c4
      bytes: 213
      LF: 8
      used_for: 汇编选项接入构建档和 ASM 特有宏
    - source: OPTT
      lines:
      - 38
      - 51
      sha256_short12: eaf96b23d2b0
      bytes: 320
      LF: 14
      used_for: C 独立选项及相应 kernel/fno-pie/fno-pic
    - source: OPTT
      lines:
      - 57
      - 70
      sha256_short12: 094eff190e52
      bytes: 402
      LF: 14
      used_for: C 后置宏与 UNUSED_MACRO 参数
    - source: OPTT
      lines:
      - 78
      - 84
      sha256_short12: 5b913e5dd03b
      bytes: 244
      LF: 7
      used_for: 文本中的候选包含目录
    caller_boundaries:
    - source: REG
      lines:
      - 22
      - 33
      sha256_short12: 033f24c7946f
      bytes: 512
      LF: 12
      used_for: 锁和模块引用规则的说明注释
    - source: REG
      lines:
      - 37
      - 46
      sha256_short12: 007c5ce93b6a
      bytes: 266
      LF: 10
      used_for: 锁声明和模块引用是注释，get_filesystem 返回同指针，put_filesystem 现行空体
    - source: FAT
      lines:
      - 309
      - 323
      sha256_short12: 98e635b74615
      bytes: 257
      LF: 14
      used_for: vfat 对象、名字/flags、init 透传、exit 为 void
    - source: DEV
      lines:
      - 71
      - 86
      sha256_short12: a38b6b579a85
      bytes: 400
      LF: 16
      used_for: 同名的内部与对外类型是两个定义
    - source: DEV
      lines:
      - 409
      - 425
      sha256_short12: 6a14918e3412
      bytes: 432
      LF: 17
      used_for: 仅跟到表头初始化、内部挂载调用和对外登记及错误返回
    - source: NS
      lines:
      - 19
      - 19
      sha256_short12: 8cae200ba381
      bytes: 33
      LF: 1
      used_for: 引入 fs_context.h
    - source: CTX
      lines:
      - 118
      - 119
      sha256_short12: 5ea502d433f1
      bytes: 86
      LF: 2
      used_for: 挂载上下文接口声明
    - source: NS
      lines:
      - 545
      - 558
      sha256_short12: 22f542e2ecbe
      bytes: 282
      LF: 14
      used_for: 挂载局部量和两个早退、get_fs_type 调用
    - source: NS
      lines:
      - 560
      - 571
      sha256_short12: 7309d44fb4e4
      bytes: 257
      LF: 12
      used_for: 点号和子类型门位于注释，观察边界为 fs_context_for_mount 实参
    - source: NS
      lines:
      - 572
      - 574
      sha256_short12: 0c90d999afcd
      bytes: 62
      LF: 3
      used_for: 后续 put 和上下文错误分支定位，题设不越过该边界求值
    - source: ERR
      lines:
      - 25
      - 25
      sha256_short12: 53f9be7dcfe5
      bytes: 41
      LF: 1
      used_for: ENODEV=19 定义，查无类型时原句带负号
    - source: ERR
      lines:
      - 28
      - 28
      sha256_short12: e4a274862462
      bytes: 43
      LF: 1
      used_for: EINVAL=22 定义，空 fstype 时使用负号
  model_input_uses:
    C01:
      source: C276
      lines:
      - 439
      - 439
      sha256_short12: fbddffe76b42
      bytes: 96
      LF: 1
      used_for: 单案初态、调用和范围
    C02:
      source: C276
      lines:
      - 440
      - 440
      sha256_short12: 0d12af979b25
      bytes: 118
      LF: 1
      used_for: 单案初态、调用和范围
    C03:
      source: C276
      lines:
      - 441
      - 441
      sha256_short12: ed681a351539
      bytes: 120
      LF: 1
      used_for: 单案初态、调用和范围
    C04:
      source: C276
      lines:
      - 442
      - 442
      sha256_short12: 822e49cb10d2
      bytes: 89
      LF: 1
      used_for: 单案初态、调用和范围
    C05:
      source: C276
      lines:
      - 443
      - 443
      sha256_short12: bc2463e7b7cd
      bytes: 87
      LF: 1
      used_for: 单案初态、调用和范围
    C06:
      source: C276
      lines:
      - 444
      - 444
      sha256_short12: 681348566e6a
      bytes: 79
      LF: 1
      used_for: 单案初态、调用和范围
    C07:
      source: C276
      lines:
      - 445
      - 445
      sha256_short12: 7e328b2243b2
      bytes: 99
      LF: 1
      used_for: 单案初态、调用和范围
    C08:
      source: C276
      lines:
      - 446
      - 446
      sha256_short12: 2824579668f9
      bytes: 114
      LF: 1
      used_for: 单案初态、调用和范围
    C09:
      source: C276
      lines:
      - 447
      - 447
      sha256_short12: d56d6a7e0efe
      bytes: 124
      LF: 1
      used_for: 单案初态、调用和范围
    C10:
      source: C276
      lines:
      - 448
      - 448
      sha256_short12: 90e8f09eecd9
      bytes: 94
      LF: 1
      used_for: 单案初态、调用和范围
    C11:
      source: C276
      lines:
      - 449
      - 449
      sha256_short12: 972353bec12a
      bytes: 100
      LF: 1
      used_for: 单案初态、调用和范围
    C12:
      source: C276
      lines:
      - 450
      - 450
      sha256_short12: 9fb218889f85
      bytes: 115
      LF: 1
      used_for: 单案初态、调用和范围
    P01:
      source: C276
      lines:
      - 452
      - 452
      sha256_short12: b36c9674eb53
      bytes: 791
      LF: 1
      used_for: 连续组原始调用顺序与状态承接
    P02:
      source: C276
      lines:
      - 452
      - 452
      sha256_short12: b36c9674eb53
      bytes: 791
      LF: 1
      used_for: 连续组原始调用顺序与状态承接
  old_context:
  - source: T38
    lines:
    - 27
    - 37
    sha256_short12: 8d97775cb436
    bytes: 2618
    LF: 11
    used_for: FAT 两接口、注册及名字匹配的旧覆盖
  - source: T48
    lines:
    - 31
    - 40
    sha256_short12: 4f011226e62a
    bytes: 2503
    LF: 10
    used_for: devtmpfs 初始化登记和线程边界的旧覆盖
  - source: T07
    lines:
    - 168
    - 168
    sha256_short12: 421f2afc6533
    bytes: 150
    LF: 1
    used_for: 对外 devtmpfs 类型的旧路径
  - source: H205
    lines:
    - 51
    - 51
    sha256_short12: 62474a98c59c
    bytes: 525
    LF: 1
    used_for: 205 的目录项/inode 边界
  - source: AD205
    lines:
    - 75
    - 87
    sha256_short12: 03ed89b0f244
    bytes: 1575
    LF: 13
    used_for: 205 正式退回两项及 R204 已闭
  graph_and_accounting:
  - source: C276
    lines:
    - 433
    - 454
    sha256_short12: 022edcf29f1d
    bytes: 4713
    LF: 22
    used_for: 规定 12 单案、15 连续步，共享写入及完整承接
  - source: C276
    lines:
    - 458
    - 473
    sha256_short12: a6766c4fdaa6
    bytes: 2908
    LF: 16
    used_for: 七输入，图取数域与两个终点
  - source: C276
    lines:
    - 491
    - 493
    sha256_short12: b3beb1a3e803
    bytes: 1702
    LF: 3
    used_for: R205-01 本件与事实证据的可复开条件
  - source: C276
    lines:
    - 508
    - 514
    sha256_short12: acfa3aaa0833
    bytes: 3620
    LF: 7
    used_for: R205-02 和三栏
case_address_index:
  facts-and-boundaries.yaml:
    C01:
      file: facts-and-boundaries.yaml
      lines:
      - 2043
      - 2043
      sha256_short12: 81177b80c69f
      bytes: 3642
      LF: 1
      version_sha256_short12: 32b3c02fe876
      used_for: 案步的实际输入、完整前后态、迹线、写入及返回
      root: YAML document
      pointer: /case_runs/C01/0
    C02:
      file: facts-and-boundaries.yaml
      lines:
      - 2045
      - 2045
      sha256_short12: 38adb73fa803
      bytes: 3999
      LF: 1
      version_sha256_short12: 32b3c02fe876
      used_for: 案步的实际输入、完整前后态、迹线、写入及返回
      root: YAML document
      pointer: /case_runs/C02/0
    C03:
      file: facts-and-boundaries.yaml
      lines:
      - 2047
      - 2047
      sha256_short12: c29b8bff51f0
      bytes: 2834
      LF: 1
      version_sha256_short12: 32b3c02fe876
      used_for: 案步的实际输入、完整前后态、迹线、写入及返回
      root: YAML document
      pointer: /case_runs/C03/0
    C04:
      file: facts-and-boundaries.yaml
      lines:
      - 2049
      - 2049
      sha256_short12: 4224c490b9c8
      bytes: 2604
      LF: 1
      version_sha256_short12: 32b3c02fe876
      used_for: 案步的实际输入、完整前后态、迹线、写入及返回
      root: YAML document
      pointer: /case_runs/C04/0
    C05:
      file: facts-and-boundaries.yaml
      lines:
      - 2051
      - 2051
      sha256_short12: 8b89670a43c9
      bytes: 2565
      LF: 1
      version_sha256_short12: 32b3c02fe876
      used_for: 案步的实际输入、完整前后态、迹线、写入及返回
      root: YAML document
      pointer: /case_runs/C05/0
    C06:
      file: facts-and-boundaries.yaml
      lines:
      - 2053
      - 2053
      sha256_short12: 82743f3b26b0
      bytes: 2675
      LF: 1
      version_sha256_short12: 32b3c02fe876
      used_for: 案步的实际输入、完整前后态、迹线、写入及返回
      root: YAML document
      pointer: /case_runs/C06/0
    C07:
      file: facts-and-boundaries.yaml
      lines:
      - 2055
      - 2055
      sha256_short12: c673b9ec728e
      bytes: 2785
      LF: 1
      version_sha256_short12: 32b3c02fe876
      used_for: 案步的实际输入、完整前后态、迹线、写入及返回
      root: YAML document
      pointer: /case_runs/C07/0
    C08:
      file: facts-and-boundaries.yaml
      lines:
      - 2057
      - 2057
      sha256_short12: 970bd7e26fc5
      bytes: 3350
      LF: 1
      version_sha256_short12: 32b3c02fe876
      used_for: 案步的实际输入、完整前后态、迹线、写入及返回
      root: YAML document
      pointer: /case_runs/C08/0
    C09:
      file: facts-and-boundaries.yaml
      lines:
      - 2059
      - 2059
      sha256_short12: 690a1131da9d
      bytes: 4081
      LF: 1
      version_sha256_short12: 32b3c02fe876
      used_for: 案步的实际输入、完整前后态、迹线、写入及返回
      root: YAML document
      pointer: /case_runs/C09/0
    C10:
      file: facts-and-boundaries.yaml
      lines:
      - 2061
      - 2061
      sha256_short12: bfffdb6bae1d
      bytes: 2286
      LF: 1
      version_sha256_short12: 32b3c02fe876
      used_for: 案步的实际输入、完整前后态、迹线、写入及返回
      root: YAML document
      pointer: /case_runs/C10/0
    C11:
      file: facts-and-boundaries.yaml
      lines:
      - 2063
      - 2063
      sha256_short12: 0db6992d01ab
      bytes: 3897
      LF: 1
      version_sha256_short12: 32b3c02fe876
      used_for: 案步的实际输入、完整前后态、迹线、写入及返回
      root: YAML document
      pointer: /case_runs/C11/0
    C12:
      file: facts-and-boundaries.yaml
      lines:
      - 2065
      - 2065
      sha256_short12: 0e59f1261d62
      bytes: 4413
      LF: 1
      version_sha256_short12: 32b3c02fe876
      used_for: 案步的实际输入、完整前后态、迹线、写入及返回
      root: YAML document
      pointer: /case_runs/C12/0
    P01.1:
      file: facts-and-boundaries.yaml
      lines:
      - 2067
      - 2067
      sha256_short12: 9ff4747de2bd
      bytes: 3697
      LF: 1
      version_sha256_short12: 32b3c02fe876
      used_for: 案步的实际输入、完整前后态、迹线、写入及返回
      root: YAML document
      pointer: /case_runs/P01/0
    P01.2:
      file: facts-and-boundaries.yaml
      lines:
      - 2068
      - 2068
      sha256_short12: 3a334ba391f8
      bytes: 3526
      LF: 1
      version_sha256_short12: 32b3c02fe876
      used_for: 案步的实际输入、完整前后态、迹线、写入及返回
      root: YAML document
      pointer: /case_runs/P01/1
    P01.3:
      file: facts-and-boundaries.yaml
      lines:
      - 2069
      - 2069
      sha256_short12: 07644df8067d
      bytes: 3899
      LF: 1
      version_sha256_short12: 32b3c02fe876
      used_for: 案步的实际输入、完整前后态、迹线、写入及返回
      root: YAML document
      pointer: /case_runs/P01/2
    P01.4:
      file: facts-and-boundaries.yaml
      lines:
      - 2070
      - 2070
      sha256_short12: ce7e90ddbfc8
      bytes: 2493
      LF: 1
      version_sha256_short12: 32b3c02fe876
      used_for: 案步的实际输入、完整前后态、迹线、写入及返回
      root: YAML document
      pointer: /case_runs/P01/3
    P01.5:
      file: facts-and-boundaries.yaml
      lines:
      - 2071
      - 2071
      sha256_short12: 0557460c429f
      bytes: 2750
      LF: 1
      version_sha256_short12: 32b3c02fe876
      used_for: 案步的实际输入、完整前后态、迹线、写入及返回
      root: YAML document
      pointer: /case_runs/P01/4
    P01.6:
      file: facts-and-boundaries.yaml
      lines:
      - 2072
      - 2072
      sha256_short12: 167c16cf952a
      bytes: 3372
      LF: 1
      version_sha256_short12: 32b3c02fe876
      used_for: 案步的实际输入、完整前后态、迹线、写入及返回
      root: YAML document
      pointer: /case_runs/P01/5
    P02.1:
      file: facts-and-boundaries.yaml
      lines:
      - 2074
      - 2074
      sha256_short12: e27df6c30049
      bytes: 2567
      LF: 1
      version_sha256_short12: 32b3c02fe876
      used_for: 案步的实际输入、完整前后态、迹线、写入及返回
      root: YAML document
      pointer: /case_runs/P02/0
    P02.2:
      file: facts-and-boundaries.yaml
      lines:
      - 2075
      - 2075
      sha256_short12: 6bf944b514a5
      bytes: 3030
      LF: 1
      version_sha256_short12: 32b3c02fe876
      used_for: 案步的实际输入、完整前后态、迹线、写入及返回
      root: YAML document
      pointer: /case_runs/P02/1
    P02.3:
      file: facts-and-boundaries.yaml
      lines:
      - 2076
      - 2076
      sha256_short12: 4075b265353e
      bytes: 2675
      LF: 1
      version_sha256_short12: 32b3c02fe876
      used_for: 案步的实际输入、完整前后态、迹线、写入及返回
      root: YAML document
      pointer: /case_runs/P02/2
    P02.4:
      file: facts-and-boundaries.yaml
      lines:
      - 2077
      - 2077
      sha256_short12: 402ac257ee1d
      bytes: 2378
      LF: 1
      version_sha256_short12: 32b3c02fe876
      used_for: 案步的实际输入、完整前后态、迹线、写入及返回
      root: YAML document
      pointer: /case_runs/P02/3
    P02.5:
      file: facts-and-boundaries.yaml
      lines:
      - 2078
      - 2078
      sha256_short12: b642fbca7dd9
      bytes: 3297
      LF: 1
      version_sha256_short12: 32b3c02fe876
      used_for: 案步的实际输入、完整前后态、迹线、写入及返回
      root: YAML document
      pointer: /case_runs/P02/4
    P02.6:
      file: facts-and-boundaries.yaml
      lines:
      - 2079
      - 2079
      sha256_short12: eef2a4841587
      bytes: 2560
      LF: 1
      version_sha256_short12: 32b3c02fe876
      used_for: 案步的实际输入、完整前后态、迹线、写入及返回
      root: YAML document
      pointer: /case_runs/P02/5
    P02.7:
      file: facts-and-boundaries.yaml
      lines:
      - 2080
      - 2080
      sha256_short12: cb0c3704bc40
      bytes: 2250
      LF: 1
      version_sha256_short12: 32b3c02fe876
      used_for: 案步的实际输入、完整前后态、迹线、写入及返回
      root: YAML document
      pointer: /case_runs/P02/6
    P02.8:
      file: facts-and-boundaries.yaml
      lines:
      - 2081
      - 2081
      sha256_short12: 3bbb9e996458
      bytes: 3010
      LF: 1
      version_sha256_short12: 32b3c02fe876
      used_for: 案步的实际输入、完整前后态、迹线、写入及返回
      root: YAML document
      pointer: /case_runs/P02/7
    P02.9:
      file: facts-and-boundaries.yaml
      lines:
      - 2082
      - 2082
      sha256_short12: 6bc8193be383
      bytes: 3039
      LF: 1
      version_sha256_short12: 32b3c02fe876
      used_for: 案步的实际输入、完整前后态、迹线、写入及返回
      root: YAML document
      pointer: /case_runs/P02/8
  kernel-fs-type-registry-paths.dot:
    C01:
      file: kernel-fs-type-registry-paths.dot
      lines:
      - 1871
      - 1871
      sha256_short12: 6d0d65b35755
      bytes: 3645
      LF: 1
      version_sha256_short12: 5ba240cc1c6f
      used_for: 案步的实际输入、完整前后态、迹线、写入及返回
      root: DOT 前导 // YAML 文档根
      pointer: /case_runs/C01/0
    C02:
      file: kernel-fs-type-registry-paths.dot
      lines:
      - 1873
      - 1873
      sha256_short12: e9942c67bee1
      bytes: 4002
      LF: 1
      version_sha256_short12: 5ba240cc1c6f
      used_for: 案步的实际输入、完整前后态、迹线、写入及返回
      root: DOT 前导 // YAML 文档根
      pointer: /case_runs/C02/0
    C03:
      file: kernel-fs-type-registry-paths.dot
      lines:
      - 1875
      - 1875
      sha256_short12: 4d09c09ec0d3
      bytes: 2837
      LF: 1
      version_sha256_short12: 5ba240cc1c6f
      used_for: 案步的实际输入、完整前后态、迹线、写入及返回
      root: DOT 前导 // YAML 文档根
      pointer: /case_runs/C03/0
    C04:
      file: kernel-fs-type-registry-paths.dot
      lines:
      - 1877
      - 1877
      sha256_short12: 716e0f9155e3
      bytes: 2607
      LF: 1
      version_sha256_short12: 5ba240cc1c6f
      used_for: 案步的实际输入、完整前后态、迹线、写入及返回
      root: DOT 前导 // YAML 文档根
      pointer: /case_runs/C04/0
    C05:
      file: kernel-fs-type-registry-paths.dot
      lines:
      - 1879
      - 1879
      sha256_short12: 4341b45916fb
      bytes: 2568
      LF: 1
      version_sha256_short12: 5ba240cc1c6f
      used_for: 案步的实际输入、完整前后态、迹线、写入及返回
      root: DOT 前导 // YAML 文档根
      pointer: /case_runs/C05/0
    C06:
      file: kernel-fs-type-registry-paths.dot
      lines:
      - 1881
      - 1881
      sha256_short12: ee52d2cede54
      bytes: 2678
      LF: 1
      version_sha256_short12: 5ba240cc1c6f
      used_for: 案步的实际输入、完整前后态、迹线、写入及返回
      root: DOT 前导 // YAML 文档根
      pointer: /case_runs/C06/0
    C07:
      file: kernel-fs-type-registry-paths.dot
      lines:
      - 1883
      - 1883
      sha256_short12: 7688327169fb
      bytes: 2788
      LF: 1
      version_sha256_short12: 5ba240cc1c6f
      used_for: 案步的实际输入、完整前后态、迹线、写入及返回
      root: DOT 前导 // YAML 文档根
      pointer: /case_runs/C07/0
    C08:
      file: kernel-fs-type-registry-paths.dot
      lines:
      - 1885
      - 1885
      sha256_short12: 22adab62d033
      bytes: 3353
      LF: 1
      version_sha256_short12: 5ba240cc1c6f
      used_for: 案步的实际输入、完整前后态、迹线、写入及返回
      root: DOT 前导 // YAML 文档根
      pointer: /case_runs/C08/0
    C09:
      file: kernel-fs-type-registry-paths.dot
      lines:
      - 1887
      - 1887
      sha256_short12: 8494e2012b35
      bytes: 4084
      LF: 1
      version_sha256_short12: 5ba240cc1c6f
      used_for: 案步的实际输入、完整前后态、迹线、写入及返回
      root: DOT 前导 // YAML 文档根
      pointer: /case_runs/C09/0
    C10:
      file: kernel-fs-type-registry-paths.dot
      lines:
      - 1889
      - 1889
      sha256_short12: aaf9f0e7933a
      bytes: 2289
      LF: 1
      version_sha256_short12: 5ba240cc1c6f
      used_for: 案步的实际输入、完整前后态、迹线、写入及返回
      root: DOT 前导 // YAML 文档根
      pointer: /case_runs/C10/0
    C11:
      file: kernel-fs-type-registry-paths.dot
      lines:
      - 1891
      - 1891
      sha256_short12: cba075aab28f
      bytes: 3900
      LF: 1
      version_sha256_short12: 5ba240cc1c6f
      used_for: 案步的实际输入、完整前后态、迹线、写入及返回
      root: DOT 前导 // YAML 文档根
      pointer: /case_runs/C11/0
    C12:
      file: kernel-fs-type-registry-paths.dot
      lines:
      - 1893
      - 1893
      sha256_short12: ffaaa9ae0245
      bytes: 4416
      LF: 1
      version_sha256_short12: 5ba240cc1c6f
      used_for: 案步的实际输入、完整前后态、迹线、写入及返回
      root: DOT 前导 // YAML 文档根
      pointer: /case_runs/C12/0
    P01.1:
      file: kernel-fs-type-registry-paths.dot
      lines:
      - 1895
      - 1895
      sha256_short12: 8df3a1739f16
      bytes: 3700
      LF: 1
      version_sha256_short12: 5ba240cc1c6f
      used_for: 案步的实际输入、完整前后态、迹线、写入及返回
      root: DOT 前导 // YAML 文档根
      pointer: /case_runs/P01/0
    P01.2:
      file: kernel-fs-type-registry-paths.dot
      lines:
      - 1896
      - 1896
      sha256_short12: f8de649ca6ee
      bytes: 3529
      LF: 1
      version_sha256_short12: 5ba240cc1c6f
      used_for: 案步的实际输入、完整前后态、迹线、写入及返回
      root: DOT 前导 // YAML 文档根
      pointer: /case_runs/P01/1
    P01.3:
      file: kernel-fs-type-registry-paths.dot
      lines:
      - 1897
      - 1897
      sha256_short12: 00449c37c81d
      bytes: 3902
      LF: 1
      version_sha256_short12: 5ba240cc1c6f
      used_for: 案步的实际输入、完整前后态、迹线、写入及返回
      root: DOT 前导 // YAML 文档根
      pointer: /case_runs/P01/2
    P01.4:
      file: kernel-fs-type-registry-paths.dot
      lines:
      - 1898
      - 1898
      sha256_short12: e16f8b69f9bf
      bytes: 2496
      LF: 1
      version_sha256_short12: 5ba240cc1c6f
      used_for: 案步的实际输入、完整前后态、迹线、写入及返回
      root: DOT 前导 // YAML 文档根
      pointer: /case_runs/P01/3
    P01.5:
      file: kernel-fs-type-registry-paths.dot
      lines:
      - 1899
      - 1899
      sha256_short12: 8fc76cdc9a27
      bytes: 2753
      LF: 1
      version_sha256_short12: 5ba240cc1c6f
      used_for: 案步的实际输入、完整前后态、迹线、写入及返回
      root: DOT 前导 // YAML 文档根
      pointer: /case_runs/P01/4
    P01.6:
      file: kernel-fs-type-registry-paths.dot
      lines:
      - 1900
      - 1900
      sha256_short12: 8d243691f485
      bytes: 3375
      LF: 1
      version_sha256_short12: 5ba240cc1c6f
      used_for: 案步的实际输入、完整前后态、迹线、写入及返回
      root: DOT 前导 // YAML 文档根
      pointer: /case_runs/P01/5
    P02.1:
      file: kernel-fs-type-registry-paths.dot
      lines:
      - 1902
      - 1902
      sha256_short12: dae770cd5cc5
      bytes: 2570
      LF: 1
      version_sha256_short12: 5ba240cc1c6f
      used_for: 案步的实际输入、完整前后态、迹线、写入及返回
      root: DOT 前导 // YAML 文档根
      pointer: /case_runs/P02/0
    P02.2:
      file: kernel-fs-type-registry-paths.dot
      lines:
      - 1903
      - 1903
      sha256_short12: 401f06bd4bd9
      bytes: 3033
      LF: 1
      version_sha256_short12: 5ba240cc1c6f
      used_for: 案步的实际输入、完整前后态、迹线、写入及返回
      root: DOT 前导 // YAML 文档根
      pointer: /case_runs/P02/1
    P02.3:
      file: kernel-fs-type-registry-paths.dot
      lines:
      - 1904
      - 1904
      sha256_short12: aeb1c0db97e4
      bytes: 2678
      LF: 1
      version_sha256_short12: 5ba240cc1c6f
      used_for: 案步的实际输入、完整前后态、迹线、写入及返回
      root: DOT 前导 // YAML 文档根
      pointer: /case_runs/P02/2
    P02.4:
      file: kernel-fs-type-registry-paths.dot
      lines:
      - 1905
      - 1905
      sha256_short12: d0c24a68c242
      bytes: 2381
      LF: 1
      version_sha256_short12: 5ba240cc1c6f
      used_for: 案步的实际输入、完整前后态、迹线、写入及返回
      root: DOT 前导 // YAML 文档根
      pointer: /case_runs/P02/3
    P02.5:
      file: kernel-fs-type-registry-paths.dot
      lines:
      - 1906
      - 1906
      sha256_short12: 08268fe59de4
      bytes: 3300
      LF: 1
      version_sha256_short12: 5ba240cc1c6f
      used_for: 案步的实际输入、完整前后态、迹线、写入及返回
      root: DOT 前导 // YAML 文档根
      pointer: /case_runs/P02/4
    P02.6:
      file: kernel-fs-type-registry-paths.dot
      lines:
      - 1907
      - 1907
      sha256_short12: 998dcd7caaf2
      bytes: 2563
      LF: 1
      version_sha256_short12: 5ba240cc1c6f
      used_for: 案步的实际输入、完整前后态、迹线、写入及返回
      root: DOT 前导 // YAML 文档根
      pointer: /case_runs/P02/5
    P02.7:
      file: kernel-fs-type-registry-paths.dot
      lines:
      - 1908
      - 1908
      sha256_short12: 3a0bbcd22460
      bytes: 2253
      LF: 1
      version_sha256_short12: 5ba240cc1c6f
      used_for: 案步的实际输入、完整前后态、迹线、写入及返回
      root: DOT 前导 // YAML 文档根
      pointer: /case_runs/P02/6
    P02.8:
      file: kernel-fs-type-registry-paths.dot
      lines:
      - 1909
      - 1909
      sha256_short12: 3072e3a50e47
      bytes: 3013
      LF: 1
      version_sha256_short12: 5ba240cc1c6f
      used_for: 案步的实际输入、完整前后态、迹线、写入及返回
      root: DOT 前导 // YAML 文档根
      pointer: /case_runs/P02/7
    P02.9:
      file: kernel-fs-type-registry-paths.dot
      lines:
      - 1910
      - 1910
      sha256_short12: 084eb918a94e
      bytes: 3042
      LF: 1
      version_sha256_short12: 5ba240cc1c6f
      used_for: 案步的实际输入、完整前后态、迹线、写入及返回
      root: DOT 前导 // YAML 文档根
      pointer: /case_runs/P02/8
write_totals:
  A:
    C:
    - 18
    - 13
    - 5
    P01:
    - 10
    - 6
    - 4
    P02:
    - 7
    - 5
    - 2
    all:
    - 35
    - 24
    - 11
  B:
    C:
    - 18
    - 13
    - 5
    P01:
    - 10
    - 6
    - 4
    P02:
    - 7
    - 5
    - 2
    all:
    - 35
    - 24
    - 11
graph_totals:
  A:
    full:
    - 56
    - 36
    - 20
    - 66
    sample:
    - 24
    - 19
    - 5
    - 36
  B:
    full:
    - 56
    - 36
    - 20
    - 66
    sample:
    - 24
    - 19
    - 5
    - 36
correction_locations:
  CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-01:
    facts:
      file: facts-and-boundaries.yaml
      lines:
      - 2176
      - 2184
      sha256_short12: f5fff7cda78c
      bytes: 12895
      LF: 9
      version_sha256_short12: 32b3c02fe876
      used_for: 九条勘误机器记录
      root: YAML document
      pointer: /R205_01/records
    evidence:
      file: evidence.md
      lines:
      - 1030
      - 1038
      sha256_short12: 0e5c513fe94a
      bytes: 12841
      LF: 9
      version_sha256_short12: a2c6922411c7
      used_for: 九条证据 JSONL
      root: 物理行 JSONL
      pointer: R205-01 九处原件与新登记
  CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-02:
    facts:
      file: facts-and-boundaries.yaml
      lines:
      - 2187
      - 2194
      sha256_short12: 556bafa3ede8
      bytes: 25469
      LF: 8
      version_sha256_short12: 32b3c02fe876
      used_for: 八条原值机器记录
      root: YAML document
      pointer: /R205_02/records
    evidence:
      file: evidence.md
      lines:
      - 1047
      - 1054
      sha256_short12: c1d7b4abc426
      bytes: 25421
      LF: 8
      version_sha256_short12: a2c6922411c7
      used_for: 八条证据 JSONL
      root: 物理行 JSONL
      pointer: R205-02 八个原值及后决
ledger_at_freeze:
- 67
- 2
- 56
---

# VFS 文件系统类型登记、按名查找和按对象注销

固定源码中的登记和查询共享一个返回地址槽的查找函数。登记入口先检查并按需初始化传入对象的超级块表头，再检查类型链和占名。注销按类型对象身份移除并清该对象自己的 next。在本批普通值范围，两路各得 35 次写，24 次值变化，11 次等值写。

## 槽、名字与调用边界

静态首槽是全局 `file_systems`，初值为 `&tmp`。tmp 是名为 filesystems 的普通静态节点，类型链 next 为空、flags=0，未列成员按静态聚合初始化取零。`fs_type_s` 是 `struct file_system_type` 的别名。name 为 const char 指针、fs_flags 为 int、next 为类型指针，fs_supers 内嵌 List_hdr_s。HEAD 与前驱对象 next 都能容纳一个类型指针。p 是二级指针，保存槽地址。*p 才是该槽的对象或 NULL。登记、注销为 int，公开按名查找返回 fs_type_s 指针。子系统定位 `fs.vfs`。

登记先写局部 res=0，取 si_hdr 指向本对象的 anchor。仅 count 等于零才比较 anchor.next。next 已不自指时短路 prev 的守卫读取，初始化仍会写 prev。若 next 自指才判断 prev。H0 产生 3 写/2 变，H2 产生 3 写/1 变。随后类型链 fs->next 已占用即返回 -EBUSY；否则查整名。若槽内已有对象，res 设为 -EBUSY；否则写入空槽。EBUSY、ENODEV、EINVAL 的原宏依次为 16、19、22，相关使用处带负号。

查找从 HEAD 的地址起步。只在当前槽非空时调用 strncmp，其操作数顺序为候选、查询、len。通用实现按无符号字节依次读取，首次差异给 -1 或 +1，同值零字节亦可结束，限长耗尽给 0。只有比较返回 0 才读取候选 name[len]，该字节为 NUL 时命中。循环终点返回真实空槽地址。通用 strlen 读含 NUL 的序列，返回指针差。公开 get_fs_type 以完整长度通过 int len、unsigned len 进入同一个查找，随后由 __get_fs_type 解引用返回槽；本题的长度在各类型中均可表示。点号截断、模块请求与引用、FS_HAS_SUBTYPE 处理在这些查找体中位于注释。C09 的 dev 看到 devtmpfs 前缀相同后读索引 3 为 116，继续前移。C11 的 vfat 候选在索引 4 是 NUL，查询同位是点号 46，比较先失败，终止字节独立判断不求值。

注销在 while 内检查输入对象与 *tmp 的身份。命中按顺序把实际入槽改为对象后继，再将该对象 next 清空。头节点入槽为 HEAD，中间和尾节点入槽为前驱 next。尾节点也执行第二笔写，其中旧值与新值同为空。未找到输入对象则从当时空槽返回 -EINVAL，比较过程不按名字。C05、C06、C07 分别覆盖头、中、尾节点命中。当前 get_filesystem 返回同指针，put_filesystem 函数体只见模块引用注释。注册表头部的锁规则为说明注释，锁变量声明及查询处锁代码也保留为注释。

vfat 的 A 映射到 vfat_fs_type，flags 来自 1|32，init_vfat_fs 透传登记结果，exit_vfat_fs 是 void 并执行注销。devtmpfs 同时定义 internal_fs_type 和 dev_fs_type，名字相同而对象不同。固定 devtmpfs_init 先初始化内部类型表头，再以该内部对象为 vfs_kern_mount 的实参。到 L421 才尝试登记对外 dev_fs_type，且早先 IS_ERR(mnt) 分支可在此前返回。模型 D 与 Du 是两种题设身份。挂载入口在空 fstype 返回 -EINVAL，查无对象返回 -ENODEV，查得 T 时观察到 `fs_context_for_mount(T, sb_flags)` 的实参。从这里起上下文返回和后续 put 属于范围之外。T.flags=4 作为输入保留在各态，子类型谓词在该处仅有注释。

既有 FAT 两套接口与报名、devtmpfs 初始化及其对外类型、205 目录项与 inode 绑定提供各自入口。本批沿原调用定位继续到类型链和边界。 [38](https://github.com/08822407d/MyOS2/blob/61a95d13dcb6/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-fat-superblock-binding-38/fat-superblock-binding.md#L27-L37) [48](https://github.com/08822407d/MyOS2/blob/d23aa99d2c3a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-devtmpfs-setup-48/devtmpfs-setup.md#L31-L40) [07](https://github.com/08822407d/MyOS2/blob/ab3b4b86662c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-boundaries-07/user-entry-console.md#L168) [205](https://github.com/08822407d/MyOS2/blob/8a36a195b4bd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/kernel-dentry-type-state.md#L51)

## 表头写点与编译选项的文本条件

List_s 为 list_head，next 和 prev 均为 List_s 指针。List_hdr_s 的 anchor 是 List_s 本体，count 为 ulong。输入 H3 只求值 count=1，两个锚点比较均跳过，成员双向链接保留。INIT_LIST_HEADER_S 在 L156 写 count，再把内嵌 anchor 交 INIT_LIST_S；后者在 L150、151 依次写自指 next 和 prev。`WRITE_ONCE` 宏先走类型条件，再经 volatile typeof(x) 左值赋值。类型表达式接受 char/short/int/long 对应大小或 long long 大小。这些是源码写事件及普通值的顺序记录，真实编译行为与并发可见性待实际证据。

| 给定情形 | `#ifdef DEBUG` 外部声明 | `defined(LIST_DEFINATION) || !(DEBUG)` 定义 | `PREFIX_STATIC_INLINE` |
|---|---|---|---|
| Debug，普通包含者 | 取声明 | DEBUG 取 1 时不进入定义 | 展开为空 |
| Debug，double_list.c | 取声明 | 由 LIST_DEFINATION 进入定义 | 展开为空 |
| Release，普通包含者 | 跳过声明 | DEBUG 未定义，条件计算取 0，进入定义 | static inline |
| Release，double_list.c | 跳过声明 | 由 LIST_DEFINATION 进入定义 | static inline |

文件中定义宏拼作 LIST_DEFINATION。选项文件在 Debug 分支给 -DDEBUG，另一臂给 -DRELEASE 与 -Wunused-macros。ASM 和 C 两组独立接入构建档。ASM 组含 -D__KERNEL__、-D__ASSEMBLY__、-DASM_FILE。C 后组给 -D__KERNEL__、-D__x86_64__ 并接入 UNUSED_MACRO。字符串实现与声明各受 `__HAVE_ARCH_STRNCMP`、`__HAVE_ARCH_STRLEN` 的独立守卫。此处用题设普通宏值及固定文本推导，完整本地 P9、翻译单元生成、项目运行均为 NOT_RUN。

## 12 个单案与 15 个连续步

括号内为真实槽地址，槽内对象及逐次 guard/字节求值见每步 A/B 原行。输入链含完整符号身份，前后态保留本步未入链对象字段。

| 案步 | 调用 | 入链 → 出链 | 槽与返回 | 直接边界 | 写/变/等值写 | 两路原行 |
|---|---|---|---|---|---|---|
| C01 | `register_filesystem(A)` | [S] → [S, A] | (S.next) 0 | 写入空槽 | 4/3/1 | [A](facts-and-boundaries.yaml#L2043) [B](kernel-fs-type-registry-paths.dot#L1871) |
| C02 | `register_filesystem(Du)` | [S, D] → [S, D] | (S.next) -16 | 异对象已占同名槽 | 3/1/2 | [A](facts-and-boundaries.yaml#L2045) [B](kernel-fs-type-registry-paths.dot#L1873) |
| C03 | `register_filesystem(D)` | [S, D, A] → [S, D, A] | -16 | fs->next 非空 | 3/2/1 | [A](facts-and-boundaries.yaml#L2047) [B](kernel-fs-type-registry-paths.dot#L1875) |
| C04 | `unregister_filesystem(Du)` | [S, D, A] → [S, D, A] | (A.next) -22 | 对象未命中，链尾为空 | 0/0/0 | [A](facts-and-boundaries.yaml#L2049) [B](kernel-fs-type-registry-paths.dot#L1877) |
| C05 | `unregister_filesystem(S)` | [S, D, A] → [D, A] | (HEAD) 0 | 对象身份相同 | 2/2/0 | [A](facts-and-boundaries.yaml#L2051) [B](kernel-fs-type-registry-paths.dot#L1879) |
| C06 | `unregister_filesystem(D)` | [S, D, A] → [S, A] | (S.next) 0 | 对象身份相同 | 2/2/0 | [A](facts-and-boundaries.yaml#L2053) [B](kernel-fs-type-registry-paths.dot#L1881) |
| C07 | `unregister_filesystem(A)` | [S, D, A] → [S, D] | (D.next) 0 | 对象身份相同 | 2/1/1 | [A](facts-and-boundaries.yaml#L2055) [B](kernel-fs-type-registry-paths.dot#L1883) |
| C08 | `register_filesystem(D)` | [S] → [S, D] | (S.next) 0 | 写入空槽 | 1/1/0 | [A](facts-and-boundaries.yaml#L2057) [B](kernel-fs-type-registry-paths.dot#L1885) |
| C09 | `register_filesystem(P)` | [S, D, A] → [S, D, A, P] | (A.next) 0 | 写入空槽 | 1/1/0 | [A](facts-and-boundaries.yaml#L2059) [B](kernel-fs-type-registry-paths.dot#L1887) |
| C10 | `do_new_mount(NULL)` | [S, D, A] → [S, D, A] | -22 | 挂载入口 fstype 为空 | 0/0/0 | [A](facts-and-boundaries.yaml#L2061) [B](kernel-fs-type-registry-paths.dot#L1889) |
| C11 | `do_new_mount("vfat.alt")` | [S, D, A] → [S, D, A] | (A.next) -19 | 名字查找耗尽 | 0/0/0 | [A](facts-and-boundaries.yaml#L2063) [B](kernel-fs-type-registry-paths.dot#L1891) |
| C12 | `do_new_mount("vfat.alt")` | [S, D, A, T] → [S, D, A, T] | (A.next) `fs_context_for_mount(T, sb_flags)` 实参边界 | 交给 fs_context_for_mount 的 type 实参 | 0/0/0 | [A](facts-and-boundaries.yaml#L2065) [B](kernel-fs-type-registry-paths.dot#L1893) |
| P01.1 | `init_vfat_fs()` | [S] → [S, A] | (S.next) 0（从内层透传） | 写入空槽 | 4/3/1 | [A](facts-and-boundaries.yaml#L2067) [B](kernel-fs-type-registry-paths.dot#L1895) |
| P01.2 | `register_filesystem(A)` | [S, A] → [S, A] | (S.next) -16 | 同一对象已占名字槽 | 0/0/0 | [A](facts-and-boundaries.yaml#L2068) [B](kernel-fs-type-registry-paths.dot#L1896) |
| P01.3 | `register_filesystem(Au)` | [S, A] → [S, A] | (S.next) -16 | 异对象已占同名槽 | 3/1/2 | [A](facts-and-boundaries.yaml#L2069) [B](kernel-fs-type-registry-paths.dot#L1897) |
| P01.4 | `unregister_filesystem(Au)` | [S, A] → [S, A] | (A.next) -22 | 对象未命中，链尾为空 | 0/0/0 | [A](facts-and-boundaries.yaml#L2070) [B](kernel-fs-type-registry-paths.dot#L1898) |
| P01.5 | `exit_vfat_fs()` | [S, A] → [S] | (S.next) void，内层 0 | 对象身份相同 | 2/1/1 | [A](facts-and-boundaries.yaml#L2071) [B](kernel-fs-type-registry-paths.dot#L1899) |
| P01.6 | `init_vfat_fs()` | [S] → [S, A] | (S.next) 0（从内层透传） | 写入空槽 | 1/1/0 | [A](facts-and-boundaries.yaml#L2072) [B](kernel-fs-type-registry-paths.dot#L1900) |
| P02.1 | `unregister_filesystem(S)` | [S, D, A] → [D, A] | (HEAD) 0 | 对象身份相同 | 2/2/0 | [A](facts-and-boundaries.yaml#L2074) [B](kernel-fs-type-registry-paths.dot#L1902) |
| P02.2 | `get_fs_type("devtmpfs")` | [D, A] → [D, A] | (HEAD) D | 名字完全命中 | 0/0/0 | [A](facts-and-boundaries.yaml#L2075) [B](kernel-fs-type-registry-paths.dot#L1903) |
| P02.3 | `unregister_filesystem(A)` | [D, A] → [D] | (D.next) 0 | 对象身份相同 | 2/1/1 | [A](facts-and-boundaries.yaml#L2076) [B](kernel-fs-type-registry-paths.dot#L1904) |
| P02.4 | `unregister_filesystem(A)` | [D] → [D] | (D.next) -22 | 对象未命中，链尾为空 | 0/0/0 | [A](facts-and-boundaries.yaml#L2077) [B](kernel-fs-type-registry-paths.dot#L1905) |
| P02.5 | `register_filesystem(Du)` | [D] → [D] | (HEAD) -16 | 异对象已占同名槽 | 0/0/0 | [A](facts-and-boundaries.yaml#L2078) [B](kernel-fs-type-registry-paths.dot#L1906) |
| P02.6 | `unregister_filesystem(D)` | [D] → [] | (HEAD) 0 | 对象身份相同 | 2/1/1 | [A](facts-and-boundaries.yaml#L2079) [B](kernel-fs-type-registry-paths.dot#L1907) |
| P02.7 | `unregister_filesystem(D)` | [] → [] | (HEAD) -22 | 首槽为空 | 0/0/0 | [A](facts-and-boundaries.yaml#L2080) [B](kernel-fs-type-registry-paths.dot#L1908) |
| P02.8 | `register_filesystem(Du)` | [] → [Du] | (HEAD) 0 | 写入空槽 | 1/1/0 | [A](facts-and-boundaries.yaml#L2081) [B](kernel-fs-type-registry-paths.dot#L1909) |
| P02.9 | `get_fs_type("devtmpfs")` | [Du] → [Du] | (HEAD) Du | 名字完全命中 | 0/0/0 | [A](facts-and-boundaries.yaml#L2082) [B](kernel-fs-type-registry-paths.dot#L1910) |

| 分组 | 写/变/等值写（每路） |
|---|---|
| C | 18/13/5 |
| P01 | 10/6/4 |
| P02 | 7/5/2 |
| all | 35/24/11 |

P01 的最后一步沿用 A 已修好的表头并从 S.next 尾插。P02 先经 HEAD 读到 D，一次注销排空 HEAD 后，第二次注册 Du 在 HEAD 插入。相同字符串由下一次 HEAD 读取指向 Du。前后两次身份来自同一串普通值记录。

## 两图与两项文档补正

两图各 7 节点、8 边、56 格。每图 36 个正格、20 个零格、66 次穿越；Q03、Q05、Q07 取样各图 24/19/5/36。可按 A 的 YAML 根或 B 实体边上的 record 逐格回取。

R205-01 九处旧链接已逐项建立直接来源。[事实件九笔](facts-and-boundaries.yaml#L2176-L2184) · [证据件九笔](evidence.md#L1030-L1038)。

R205-02 八条原值、署名与计数类别可独立回取。[事实件八笔](facts-and-boundaries.yaml#L2187-L2194) · [证据件八笔](evidence.md#L1047-L1054)。

两项由另席独审裁定。文档三栏在本次冻结为 67/2/56，技术待证按各自的同实例与授权条件开启。

具名作者 MYOS2-LEAD-002-CODEX-EXEC-66 · 01a28c7b-1db8-7093-8c63-00b029d6a914 · gpt-6.2-sol / max · UNATTESTED。
