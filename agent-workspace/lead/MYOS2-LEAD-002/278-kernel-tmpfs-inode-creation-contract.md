---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-TMPFS-INODE-CREATION-208
batch: 208
record_type: 后继任务合同
evidence_class: 固定原件、阶段 2 具名原审与正式采纳
produced_by: gpt-6.2-astra
authored_by: MYOS2-LEAD-002-CODEX-DESIGN-208
design_task_id: 01a28ce1-f7b7-7010-bc1c-9f334a0cf41b
client_model: gpt-6.2-astra
client_effort: max
model_per_owner: gpt-6.2-astra / max
backend_attestation: UNATTESTED
publication_assignment: MYOS2-A-X16
coordinator_task_id: 01a2774a-a608-7312-9911-47c115a34886
coordinator_model_per_owner: gpt-6.3-astra / ultra
date: '2026-12-19'
date_timezone: Asia/Shanghai
status: final
execution_status: AWAITING_PUBLICATION_READBACK_AND_DISPATCH
first_G00: NOT_TAKEN
author_assignment: UNASSIGNED
independent_review_assignment: UNASSIGNED
result_directory_state: NOT_CREATED
exec_parent_short12: b95a7b943914
source_pin_short12: a039d9803ade
base_snapshot: time @ a039d9803ade
phase: 2
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
design_new_topic_execution: NOT_STARTED
design_P6: 0/0/0
owner_turn: 01a28c78-1aae-7d20-a741-3d4dbc5552d9
prior_cadence_turn: 01a277b3-3e3d-7212-8fe0-8889d75dea13
original_207_review_sha256_short12: 643094b06afe
window_accounting:
  window_before: 1/5
  X16_before: 6
  cycle_before: 6/20
  after_actual_207_and_278_G04: 2/5
  X16_after_actual_G04: 7
  cycle_after_actual_G04: 7/20
  C12_history: 9
  C13_history: 1
  X14_history: 22
  X15_history: 10
  208_hold: false
  stop_before_author: 211
  full_local_P9: NOT_RUN
  project_runtime: NOT_RUN
read_channel: mixed
inputs_read:
- mykernel/fs/vfs/shmem.c
- mykernel/fs/vfs/inode.c
- mykernel/include/linux/fs/shmem_fs.h
- mykernel/include/linux/fs/fs.h
- mykernel/include/uapi/linux/stat.h
- mykernel/include/linux/kernel/types.h
- mykernel/mm/vm_map/vm_map_const.h
- mykernel/include/uapi/linux/fcntl.h
- mykernel/include/uapi/asm-generic/errno-base.h
- mykernel/include/uapi/linux/stddef.h
- mykernel/fs/vfs/dcache.c
- mykernel/include/linux/fs/dcache.h
- mykernel/fs/vfs/libfs.c
- mykernel/block/bdev.c
- mykernel/lib/list/double_list_types.h
- mykernel/lib/list/double_list_macro.h
- mykernel/drivers/char/char_dev.c
- mykernel/block/fops.c
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
- agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
- agent-workspace/conventions.md
- agent-workspace/tasks/00-gpt-task-protocol-v2.md
- agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md
- agent-workspace/lead/MYOS2-LEAD-002/277-kernel-superblock-statfs-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FS-TYPE-REGISTRY-206-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-19-fs-type-registry206-reviewed-superblock-statfs207.md
- agent-workspace/lead/MYOS2-LEAD-002/275-kernel-dentry-type-state-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-boundaries-07/user-entry-console.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-inode-init-37/inode-init.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-vfs-mutation-gates-58/vfs-mutation-gates.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/kernel-dentry-type-state.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/kernel-superblock-statfs.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/kernel-superblock-statfs-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/evidence.md
next_release_inputs:
  review: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-SUPERBLOCK-STATFS-207-review.md
  checkpoint: agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-19-superblock-statfs207-reviewed-tmpfs-inode-creation208.md
  contract: agent-workspace/lead/MYOS2-LEAD-002/278-kernel-tmpfs-inode-creation-contract.md
  version: 208 执行前以 X16 实际发表并回读的同一 lead 提交为准
open_questions:
- R207-01、R207-02、R207-03 各待后继具名独审逐项判闭。
- 保留 57 项技术待证的逐项授权与证据门，拟增 MyOS2:208:U208-01。
- 完整本地 P9、实际运行、实际构建对象与 ABI 待相应权限和证据。
source_version_format: 提交短12 | Git Blob 短12 | SHA-256 短12 | 字节/LF | 相对路径 | 用处
source_versions:
  SH: a039d9803ade | 20c907c2f8d7 | 3836854e7cc3 | 12127/478 | mykernel/fs/vfs/shmem.c | tmpfs 构造、目录方法与旧表
  IN: a039d9803ade | a8dd59c50412 | 02595a62dbee | 9874/394 | mykernel/fs/vfs/inode.c | 特殊 inode 模式和设备赋值
  INFO: a039d9803ade | 30a863142572 | e36cba13c91c | 6045/157 | mykernel/include/linux/fs/shmem_fs.h | 私有前缀和配额的类型
  FS: a039d9803ade | fe527991618b | a05313d1cfc5 | 121597/3508 | mykernel/include/linux/fs/fs.h | inode 与超级块声明、旧 file_system_type
  MODE: a039d9803ade | b5e64e382942 | 87110b99a8a1 | 7595/188 | mykernel/include/uapi/linux/stat.h | 普通模式类与权限位
  TYP: a039d9803ade | ef531baa8317 | 455ddf978d1c | 6524/240 | mykernel/include/linux/kernel/types.h | 值类型
  VM: a039d9803ade | f4034dc3eeef | 257ce00e289c | 12346/273 | mykernel/mm/vm_map/vm_map_const.h | 标志操作数
  FCTL: a039d9803ade | edc30400f649 | 60083ea0d967 | 4258/113 | mykernel/include/uapi/linux/fcntl.h | 私有初值操作数
  ERR: a039d9803ade | 8705e60aee51 | 14ba3fde1b5a | 1665/42 | mykernel/include/uapi/asm-generic/errno-base.h | 普通失败常量
  'OFF': a039d9803ade | c183d8b445e6 | b8e9b13ee928 | 2064/59 | mykernel/include/uapi/linux/stddef.h | 容器关系
  DC: a039d9803ade | eca8e13627fa | c6d0e71c1642 | 10660/424 | mykernel/fs/vfs/dcache.c | 发布指针与投影边界
  DCH: a039d9803ade | 72fdb5b01968 | 9c0b60332c9b | 13463/415 | mykernel/include/linux/fs/dcache.h | 目录项关联与原样返回
  LIB: a039d9803ade | 42abf318e5f1 | e3f01f1e2668 | 6781/276 | mykernel/fs/vfs/libfs.c | 旧根模式与目录文件表
  BD: a039d9803ade | 8f675b9d5573 | 3f5fe8bc1c48 | 9504/383 | mykernel/block/bdev.c | R207-01 旧 bdev 的两类表
  LH: a039d9803ade | 2ef93df3fe63 | d457017a2713 | 309/17 | mykernel/lib/list/double_list_types.h | 旧表聚合的两层类型
  LM: a039d9803ade | 985a8262e578 | 388692fb26f5 | 13145/352 | mykernel/lib/list/double_list_macro.h | 旧表显式聚合
  CHR: a039d9803ade | 3458d28ee4ec | bbe1c9a44034 | 4124/188 | mykernel/drivers/char/char_dev.c | 设备文件表实体
  BLK: a039d9803ade | 12baf0c076d6 | 0c656ac75422 | 7748/283 | mykernel/block/fops.c | 设备文件表实体
  TC1: a039d9803ade | 6019436417ad | 67d64e8ae02f | 2658/84 | mykernel/scripts/options_flags.cmake | time 选项
  TC2: a039d9803ade | 2e9d5b195559 | 08104a5fa836 | 6472/213 | mykernel/debug/panic.c | time CPU ID
  MC1: 265f8a5a04cd | 6019436417ad | 67d64e8ae02f | 2658/84 | mykernel/scripts/options_flags.cmake | 实时 direct 选项
  MC2: 265f8a5a04cd | 2e9d5b195559 | 08104a5fa836 | 6472/213 | mykernel/debug/panic.c | 实时 direct CPU ID
  HC1: e8e60cd19540 | 69f129d529fe | fb42dce04a4a | 2546/78 | mykernel/scripts/options_flags.cmake | 历史 master 选项
  HC2: e8e60cd19540 | a66882bf491d | 45f2862ffa29 | 6476/213 | mykernel/debug/panic.c | 历史 master CPU ID
  WO: 70b7e93051d2 | ddc6117ded77 | 199d80aca4e3 | 90690/610 | agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md | 正式执行源
  CV: 70b7e93051d2 | ca21465d1319 | 78cf52c177ed | 6041/63 | agent-workspace/conventions.md | 启动原句
  PRO: 70b7e93051d2 | ebb0e304cf48 | 3a38f239f4a8 | 10239/117 | agent-workspace/tasks/00-gpt-task-protocol-v2.md | P1–P13 及 P9 子项
  RETRY: 70b7e93051d2 | 2dd70d822b3b | a60f26834a71 | 6281/79 | agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md | 发表原令
  C277: 70b7e93051d2 | b83b372700b6 | 01d073fd97c1 | 44688/514 | agent-workspace/lead/MYOS2-LEAD-002/277-kernel-superblock-statfs-contract.md | 207 正式合同
  AD206: 70b7e93051d2 | ae0f02fc76c5 | 5e1498cbae0d | 43306/468 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FS-TYPE-REGISTRY-206-review.md | 206 同轮采纳与签闭
  K206: 70b7e93051d2 | ddea29f27f3f | cbceca193066 | 9181/154 | agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-19-fs-type-registry206-reviewed-superblock-statfs207.md | 同轮发表的检查点
  C275: 70b7e93051d2 | 7dd1722e9a0c | 92554b1c1a81 | 73236/393 | agent-workspace/lead/MYOS2-LEAD-002/275-kernel-dentry-type-state-contract.md | 205 合同的调用边
  OLD07: b95a7b943914 | a208e4ed3c0c | fa1fe54983e4 | 35046/429 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-boundaries-07/user-entry-console.md | 早期 console 字符设备例
  OLD37: b95a7b943914 | 4cc57ac8cb17 | 45178360f477 | 26148/298 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-inode-init-37/inode-init.md | FAT 的分配边界
  OLD58: b95a7b943914 | c2b1c472569e | b85bbd969d77 | 17480/149 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-vfs-mutation-gates-58/vfs-mutation-gates.md | 上游目录回调准入
  OLD205: b95a7b943914 | 897f1fe3a313 | 580f6af1e807 | 66892/103 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/kernel-dentry-type-state.md | 205 实际结果
  M207: b95a7b943914 | 50728ad49669 | c92b0385e43d | 27281/1046 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/MANIFEST.md | 207 作者原主清单
  T207: b95a7b943914 | 2ce5090fcf1f | 64758fe8a4bd | 50359/2080 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/kernel-superblock-statfs.md | 207 作者正文
  A207: b95a7b943914 | f06b2acff7a7 | 2ab537cf8d17 | 227081/2452 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/facts-and-boundaries.yaml | 207 作者 A
  B207: b95a7b943914 | 6cfcfdb6a9ce | bdfa5e6214b2 | 236315/2435 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/kernel-superblock-statfs-paths.dot | 207 作者 B
  D207: b95a7b943914 | 52d13a9cc2a1 | 1e38ed4e0226 | 588021/1328 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/deferred-findings.yaml | 207 作者历史原账与新技术门
  E207: b95a7b943914 | 1aecb722bba6 | 1095eef85560 | 44013/1478 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/evidence.md | 207 原窗、原图与原分母
source_range_format: 起止物理行 | 含原行尾 SHA-256 短12 | 字节/LF | 具体消费或导航
source_ranges:
  SH:
  - 66-67 | 3826e9289426 | 96/2 | 目录模拟大小
  - 101-104 | f9f15c71abd5 | 86/4 | 超级块私有对象定位
  - 106-111 | 3b7cde9573bd | 277/6 | 具名静态表声明
  - 114-120 | e9e869fe6fa2 | 148/7 | 释放计数助手定义
  - 116-119 | 7e82b340d681 | 96/4 | 配额指针、门及递增
  - 122-157 | fd15643f34ce | 950/36 | 构造定义导航
  - 122-130 | 73962366b0ab | 245/9 | 入口类型、实际委托与返回门
  - 129-136 | a8b8e8e164a9 | 226/8 | 构造器接口、前缀两次覆盖
  - 133-136 | 1073a225024e | 141/4 | 取私有容器与三个有序写事件
  - 138-146 | c35bc184e132 | 249/9 | 普通与特殊选择
  - 147-156 | 58e7d7718bdb | 265/10 | 目录子大小和失败返回
  - 181-199 | 5e1720da1986 | 455/19 | 目录回调定义和标签可达性
  - 185-195 | d63f9a092993 | 315/11 | 初始错误、委托、父大小、目录发布与返回
  - 189-193 | 71fea1995a1d | 193/5 | 成功端调用顺序
  - 201-206 | ed1d2654bfc8 | 154/6 | mkdir 定义
  - 203-205 | 019c45097be1 | 81/3 | mkdir 包装和返回
  - 208-211 | f2535f6c21a1 | 127/4 | create 定义
  - 210-210 | cfb9269a4f71 | 53/1 | create 直接包装
  - 369-379 | 3c622a7752af | 407/11 | 普通文件表地址来源
  - 381-384 | 05c5d9a17725 | 115/4 | 普通 inode 表
  - 386-394 | c6589cb6d97a | 241/9 | 目录 inode 表成员与绑定
  - 396-404 | 10547a74f911 | 240/9 | 特殊 inode 表
  - 431-437 | bc4aa11ad691 | 188/7 | R207-01 旧 tmpfs 类型表
  IN:
  - 378-395 | 3dba71ca3ccf | 484/17 | 定义含 socket 空语句与未到支路
  - 380-391 | 8e7584f8ad1a | 314/12 | 模式再写、两种设备与 socket
  - 380-383 | dd32c0b3f0f3 | 101/4 | 设备字符分支的真实写
  INFO:
  - 18-31 | 2f1bdafc81ee | 641/14 | 五个标量与嵌入成员边界
  - 33-39 | 29414f4608a4 | 425/7 | 配额及 private 类型
  - 52-55 | 9285ebbac70b | 127/4 | 从 vfs_inode 回到容器
  FS:
  - 549-553 | 38f488c7eddc | 101/5 | 模式与辅助字段
  - 560-562 | 79df3e82c6e8 | 78/3 | 方法表与 sb
  - 581-590 | 86f51b3f4865 | 267/10 | rdev、size、blocks
  - 629-632 | bb50ca5c7635 | 118/4 | 文件表指针联合
  - 1383-1383 | 7d17dcdb8033 | 51/1 | s_fs_info
  - 1918-1924 | 16a2d7284347 | 362/7 | 三种回调签名
  - 2312-2342 | fac4f9dac56b | 1145/31 | R207-01 类型定义全域
  - 2313-2313 | cbe156cd21f3 | 61/1 | read_super 实际签名
  - 2316-2331 | 844250294d48 | 715/16 | 旧清单片段及其缺口
  - 2600-2601 | 514e515fb1b2 | 78/2 | 两个外部文件表声明
  MODE:
  - 7-26 | 211fe3c0d2f6 | 997/20 | 掩码、类型字面值、谓词与条件
  - 13-13 | f99302178a8d | 53/1 | R207-02 根目录类型
  - 29-30 | f1907cee8214 | 102/2 | R207-02 读写位
  TYP:
  - 29-35 | a69864ac5187 | 201/7 | dev_t、umode_t 的类型
  - 35-35 | 1a5635b751cd | 33/1 | R207-02 正确模式类型
  - 62-62 | 90aad84e656f | 36/1 | loff_t 来源
  - 103-105 | 6feb14cf9eda | 96/3 | 辅助 unsigned 类型
  - 144-149 | 513a9c6ab24c | 112/6 | 块数和页索引类型
  VM:
  - 105-105 | 123c0f0c4720 | 76/1 | VM_NORESERVE
  FCTL:
  - 41-41 | 85d050aad46a | 73/1 | F_SEAL_SEAL
  ERR:
  - 34-34 | b1edc8d5a8a2 | 50/1 | ENOSPC
  'OFF':
  - 9-13 | f4b64cd6dc11 | 264/5 | container_of 活动宏
  DC:
  - 287-297 | 4feb80300d14 | 271/11 | d_inode 与投影外的 d_flags
  - 292-292 | 2adda6e0c8d9 | 26/1 | d_inode 写点
  - 299-328 | 1d6f75167b4e | 654/30 | 分类助手正常条件与投影边界
  - 330-334 | 5ca2e1b32192 | 165/5 | 两助手顺序
  - 351-360 | 6a318fbab26d | 266/10 | 公开实例化守卫和调用
  DCH:
  - 69-81 | 3ec795072c63 | 581/13 | d_flags、父、d_inode 与 d_sb
  - 281-286 | be0d20f1859f | 128/6 | dget 活动返回及注释
  LIB:
  - 50-62 | 8411b4601d46 | 404/13 | 207 模式写及上游边界
  - 60-60 | 93966f6ecd8d | 45/1 | 未知前值模式直接写
  - 266-273 | 7df062f4326f | 226/8 | simple_dir_operations 实体
  BD:
  - 76-82 | d7d3483f1f57 | 218/7 | bdev_sops 与注释 statfs
  - 99-104 | e9e3a55f2f84 | 176/6 | bd_type 四项显式初始化
  LH:
  - 8-16 | b2fbe231f21b | 116/9 | 指针、anchor 和 count
  LM:
  - 5-12 | 52965108e9cf | 173/8 | LIST_INIT 及 LIST_HEADER_INIT
  CHR:
  - 95-98 | 88b03562a996 | 83/4 | def_chr_fops 初始化器
  BLK:
  - 268-271 | cf429a84f005 | 113/4 | def_blk_fops 定义和开头几个成员
  TC1:
  - 41-41 | cbbe2a0a6613 | 42/1 | time 金丝雀
  TC2:
  - 79-79 | fbc05cdd7f27 | 32/1 | time 金丝雀
  MC1:
  - 41-41 | cbbe2a0a6613 | 42/1 | 实时 direct 金丝雀
  MC2:
  - 79-79 | fbc05cdd7f27 | 32/1 | 实时 direct 金丝雀
  HC1:
  - 40-40 | c507a180ec1d | 29/1 | 历史金丝雀
  HC2:
  - 79-79 | 274d8814828a | 36/1 | 历史金丝雀
  WO:
  - 541-549 | b009a87ca8d5 | 1308/9 | 第 28 条和 CMake 定位
  - 577-598 | 76aeb344e675 | 2874/22 | 第 30 条职责与节奏
  - 600-610 | 409b893b1bac | 3684/11 | 第 31 条与阶段
  CV:
  - 6-6 | 35a326e1d050 | 196/1 | 第一节第二条
  PRO:
  - 14-32 | 1e67c0aa6291 | 1566/19 | 短摘要与引文规则导航
  - 22-32 | 9b2b2a2f6711 | 890/11 | 定义内原窗
  - 34-42 | 164ddb535bd5 | 1133/9 | P3
  - 44-46 | 8f6bf8791383 | 323/3 | P4
  - 48-53 | 6226f621f045 | 592/6 | P5
  - 55-64 | 5dc82666c4dc | 603/10 | P6 字段
  - 66-75 | abb532159673 | 677/10 | P7、P8
  - 77-91 | 5c5b12d7ca83 | 1561/15 | P9 各检验
  - 82-82 | 8d2ba85609cd | 57/1 | P9 第 4 项
  - 93-113 | b394e3a8f787 | 2280/21 | P10 至 P13
  RETRY:
  - 73-74 | 13818ae056b4 | 409/2 | 合同必载的原句
  C277:
  - 410-424 | 2cec32f7b3a2 | 2598/15 | 分工与五批节奏
  - 434-434 | aa0d2d19d2e9 | 632/1 | R207-01 完整表
  - 434-448 | c2350d3c896f | 4427/15 | R207-02 模式前置与来源
  - 448-448 | ace7957c9353 | 1612/1 | 委托边界
  - 483-483 | cb9336dd68f6 | 1180/1 | R207-03 条款
  - 485-489 | 9a464bc8f545 | 2571/5 | 历史字段与 U207 门
  AD206:
  - 85-90 | 36ece9964cb8 | 156/6 | 原笔嵌入开头
  - 313-328 | ff1b8fe822f2 | 3358/16 | 八条纠正的独立签闭
  - 332-332 | 43335b188f71 | 629/1 | 204–206 历史数量
  - 403-404 | 6b6f5ae54faf | 172/2 | R205 两项签闭
  - 460-462 | dac6ad2307ff | 600/3 | U206 七见证和重开门
  K206:
  - 67-79 | 5efc6b4c4548 | 818/13 | D00 及 206 计数
  - 79-79 | 9ff6f6984962 | 617/1 | 206 判词与 277 责任
  C275:
  - 233-239 | b52acfbb67af | 7929/7 | 已覆盖 dentry 界面
  OLD07:
  - 257-266 | d2faa6c704bb | 637/10 | 真实调用及单字符分支
  OLD37:
  - 260-262 | f77f048034a6 | 574/3 | new_inode 与 FAT 入口
  OLD58:
  - 111-111 | 141c8ece65ef | 663/1 | create 和 mkdir 的上游界面
  OLD205:
  - 67-67 | 333e8d70c5d7 | 1201/1 | 本题的连接边
  M207:
  - 340-366 | ec067d304c66 | 397/27 | R207-03 旧协议出处
  - 846-851 | fee84efeb630 | 576/6 | 错写的 P4 和相邻项
  - 849-849 | 68da69690415 | 88/1 | 原 P4 实写 P9 第四项
  T207:
  - 695-703 | f537d70e06ac | 166/9 | R207-01 旧清单的源界
  - 1994-2007 | 59b2281dfcb6 | 2613/14 | 旧表和旧根模式
  - 2071-2078 | f33f8a1204c7 | 470/8 | C/P 原分母及图原总数
  A207:
  - 2164-2184 | ce26f13ec306 | 400/21 | bd_type 漏项
  - 2185-2208 | 3cd573ab58d8 | 438/24 | shmem_fs_type 漏项
  - 2377-2379 | 4ff2973a2c6f | 43161/3 | 三案 A 的实值和旧 changed
  B207:
  - 2167-2187 | 18d3feb13fcf | 463/21 | bd_type 漏项
  - 2188-2211 | 56b0aa30a1fe | 510/24 | shmem_fs_type 漏项
  - 2344-2346 | 1ff93f42edb8 | 43170/3 | 三案 B 的实值和旧 changed
  D207:
  - 754-822 | 173ada7b460e | 279098/69 | 六十九项已闭历史
  - 823-878 | 1915e15862aa | 254365/56 | 五十六项旧技术
  - 880-887 | ce5ac60572fb | 23357/8 | 八组逐字段历史纠正
  - 1209-1328 | 8ed20b9ab9c6 | 3923/120 | U207 原字段、四见证、授权和证据
  E207:
  - 1284-1360 | 837a388b5d52 | 2587/77 | 207 原六窗
  - 1362-1400 | 01a1ed2be616 | 1385/39 | 原三分支金丝雀
  - 1402-1421 | 1f23c2f253e4 | 3403/20 | 原两图样本
  - 1423-1478 | 4b1154d0d40e | 6906/56 | 成品回查、原分母和具名作者
quote_window_format: 源及符号 | 定义物理行 | 窗物理行 | 原字节 SHA-256 短12 | 字节/LF/TAB | 断言
quote_windows:
  V1: SH::shmem_get_inode | 122-157 | 133-136 | 1073a225024e | 141/4/8 | 从容器首址清前缀，再写 seals 和掩码 flags
  V2: IN::init_special_inode | 378-395 | 380-383 | dd32c0b3f0f3 | 101/4/6 | 特殊 inode 的模式再写和字符设备表、rdev
  V3: SH::shmem_free_inode | 114-120 | 116-119 | 7e82b340d681 | 96/4/5 | 仅在 max_inodes 非零时递增 free_inodes
  V4: SH::shmem_mknod | 181-199 | 189-193 | 71fea1995a1d | 193/5/10 | 成功分支的 error、父大小、实例化和 dget 顺序
  V5: SH::shmem_mkdir | 201-206 | 203-205 | 019c45097be1 | 81/3/3 | 目录包装的 OR、设备号和返回
  V6: SH::shmem_create | 208-211 | 210-210 | cfb9269a4f71 | 53/1/1 | 普通文件包装的 OR、设备号和直接返回
received_original_version_format: SHA-256 短12 | 字节/LF | 设计时实收来源
received_original_versions:
  I207: 643094b06afe | 33564/322 | 207 具名审查原笔
  ADOPT207: 477494dafb96 | 15504/325 | X16 采纳与现场状态
  REVIEW207: e8677498a6a4 | 2306/25 | 独审签署交回
  G04_207: e689a853a6f7 | 3871/205 | 207 执行发表后四 ref 与两 PR
  OBJECT207: f43d8ecfdc97 | 1823/54 | 207 实际提交全部六件
  STOP207: e403ca71fab2 | 3599/139 | 同一作者停笔
  OWNER: fac445574896 | 1722/42 | 窗内直接授权与节奏原轮
  RESUME: 68e09b988e66 | 3284/73 | 窗口恢复与正式权限
  DISPATCH: 312e41e51aed | 548/16 | 本设计真实绑定
  PACKAGE: cba8a008b331 | 461/14 | 207 正式输入和六件名
  READING: 727d642c28e4 | 19455/699 | 本设计本人原生读账
received_original_ranges:
  I207:
  - 8-17 | cee3d2102e09 | 342/10 | 审查身份
  - 35-52 | 4b614aeea8a3 | 384/18 | 正式裁定、冻结与后决
  - 71-71 | 1ccf240302ef | 536/1 | 通过范围
  - 75-75 | 3bfd5f5acb41 | 1455/1 | R207-01 原判
  - 77-77 | 54a0ad652df2 | 438/1 | R207-01 独立门
  - 79-79 | 01ddc03e3429 | 1278/1 | R207-02 原判
  - 81-81 | a3c3f776914d | 390/1 | R207-02 独立门
  - 83-83 | d92700f9962d | 1311/1 | R207-03 原判
  - 85-85 | 9b234129508c | 507/1 | R207-03 独立门
  - 91-99 | 938e2794a357 | 1595/9 | 同轮三件与停笔
  - 101-110 | 769ae583f3c8 | 1045/10 | 原六件与分页
  - 114-116 | 7974804d945b | 1701/3 | 分支身份与表清单
  - 118-130 | 21fb2e6e7794 | 1953/13 | F 分母和旧题边界
  - 136-165 | 272ce06b8d5b | 2886/30 | 报告与原图分母
  - 169-178 | aff488dd6fba | 981/10 | 旧六个 P2 窗
  - 188-256 | 4ac51f7c3610 | 6107/69 | 69 项已闭原签
  - 257-312 | 37e01664e056 | 3946/56 | 56 项继承技术原签
  - 313-313 | 6237f27f27a6 | 62/1 | 新增技术原签
  - 314-314 | 95a4623c4316 | 95/1 | R207-01 具名开放
  - 315-315 | d58d7ec4c9a1 | 95/1 | R207-02 具名开放
  - 316-316 | e4ecd556a6aa | 95/1 | R207-03 具名开放
  - 318-322 | e7f5ff738f2f | 886/5 | 技术重开门与落款
  ADOPT207:
  - 303-323 | c2036962c7f4 | 2119/21 | X16 采纳的完整字段与 I207 摘要，重开时按 mainline_verdict 定位
read_channel_detail: 固定 Git 对象、保存的回读原件及本人原生读账
---

# 第 208 批　tmpfs 创建子节点时怎样设置 inode、发布目录项和记账

维护者面对普通文件、目录和设备节点三种创建请求，需要知道返回时子 inode 持有哪些表和设备号、父目录大小如何变动、失败的目录项是否仍为空，以及哪一个超级块的可用 inode 数发生了变化。本合同把这些问题放在同一组具名对象上。所有解答由正式派发后的作者按固定 C 源码推导，独审从头重算。

## 接续与计数

Owner 于 2026-12-19 在 MYOS2-A-X16 用户轮 01a28c78-1aae-7d20-a741-3d4dbc5552d9 下令“现在恢复内核分析主线，继续推进第206到210批次工作。”节奏原轮 01a277b3-3e3d-7212-8fe0-8889d75dea13。执行源为 MyOS2 工作令第 30、31 条及 Owner 现行决定。设计者本人在 13 次原生返回中实读 28 项、2976 行，末段已确认，读账短 12 为 727d642c28e4。采用项目现行 16 项规范、MA 1.1-r10.359 正式共用全文及接收配套，Mne 按已采纳的命名与接收局部使用。每席按自身原件和可见用量记录。仅使用现有订阅。 [WO L577–598](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L577-L598) [WO L600–610](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L600-L610)

207 的 277 号合同由 DESIGN-207（01a28ca5-8194-7e50-b2fe-e7b4732d93ce）设计。作者 EXEC-67（01a28cb6-a8a5-79d3-895b-1aea941b8084，gpt-6.2-sol / max）六件实际提交 b95a7b943914，唯一父 f0a53e9be8cc，共 1173070 字节。实际 G04 为上海 13:40:16，13:40:59 签停。REVIEW-207（01a28cd1-dd99-7df1-92c3-947883907685，gpt-6.2-astra / max）13:56:56 签署原稿 I207，共 322 行，SHA-256 短 12 为 643094b06afe。X16 已具名采纳。固定源下获 PASS_BOUNDED_SOURCE_MODEL，限于有依据的写入与返回，并明列 F01–F03 无条件值变在通过范围之外。正式为 RETURN_DOCUMENTATION，R207-01、R207-02、R207-03 分别开放。 [207 作者原 PR17 回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7861717491)

207 的 F 组 81 笔直接赋值，另有 F02 两笔夹具写。C、P01、P02 各自写入/值变/等值写/保留为 27/24/3/69、17/10/7/47、22/13/9/58，15 次报告对目标的 240 个标量位置合计 66/47/19/174。连续案同时观察的另一缓冲共 144 个保留位置另计。两图各 28 格、16 正、12 零、16 次穿越，两案各图抽样 14/8/6/8。作者与独审 P6 各为 6/6/0。作者冻结 69/0/57，审后 69/3/57。各个量的原分母与原判词随三项补正沿用。 [T207 L2071–2078](https://github.com/08822407d/MyOS2/blob/b95a7b943914/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/kernel-superblock-statfs.md#L2071-L2078) [E207 L1423–1478](https://github.com/08822407d/MyOS2/blob/b95a7b943914/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/evidence.md#L1423-L1478)

| 真实事件 | 206–210 窗 | X16 累计 | 自 200 起换代进度 |
|---|---|---|---|
| 207 审查已采纳，278 设计交回 | 1/5 | 6 | 6/20 |
| 207 裁定、检查点、278 同次实际发表并成功回读后 | 2/5 | 7 | 7/20 |
| 210 裁定与 211 合同实际发表并回读后 | 5/5 | 10 | 10/20 |

保留 C12=9、C13=1、X14=22、X15=10，以及 206 既有 TASK_RELEASE 和 FIVE_BATCH_HOLD 原回执。208 没有五批暂停。208 作者及独审均待派，结果目录未建，首次 G00 未取。X16 在本次实际发表回读完成后才独立办理真实派单。之后作者 gpt-6.2-sol / max，另席独审 gpt-6.2-astra / max，209 合同再交独立 gpt-6.2-astra / max 设计者。210 收尾停在 211 作者派发前。若仍有工作，第 220、240、260、280 批收尾发表回读后办理新老交接，每五批停点继续适用，到 300 或提前完成全部分析即停。

## 与已做工作的界面

07 追过 console 字符节点的设备入口，37 追 new_inode 与 FAT 嵌入对象，58 处理上层方法准入，205 在 tmpfs 的非空返回后取 d_instantiate 调用边，207 只供应根 inode 或 NULL。在 lead@70b7e93051d2 对主线目录直接子级 213 份数字开头的 -contract.md 固定原文检索，shmem_get_inode、shmem_free_inode、shmem_dir_inode_operations 各零命中，shmem_mknod 仅见 275。另核了上述相邻实际成果。本批从 shmem_dir_inode_operations 的三个成员或直接构造入口开始，沿同一次调用把私有前缀、子 inode 类型表、父目录、dentry、配额及返回连起来。沿用 205 已核的发布链，只投影 d_inode。I207 L128、130 与 C277 L448 划定旧题的构造边界。 [OLD07 L257–266](https://github.com/08822407d/MyOS2/blob/b95a7b943914/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-boundaries-07/user-entry-console.md#L257-L266) [OLD37 L260–262](https://github.com/08822407d/MyOS2/blob/b95a7b943914/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-inode-init-37/inode-init.md#L260-L262) [OLD58 L111–111](https://github.com/08822407d/MyOS2/blob/b95a7b943914/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-vfs-mutation-gates-58/vfs-mutation-gates.md#L111-L111) [C275 L233–239](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/lead/MYOS2-LEAD-002/275-kernel-dentry-type-state-contract.md#L233-L239) [OLD205 L67–67](https://github.com/08822407d/MyOS2/blob/b95a7b943914/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/kernel-dentry-type-state.md#L67-L67) [C277 L448–448](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/lead/MYOS2-LEAD-002/277-kernel-superblock-statfs-contract.md#L448-L448)

### 对象、边界与记数

以 time 的普通 x86-64 LP64 可表示值建模，模式栏为八进制，设备号为单一 dev_t 值。取 KIND = mode & S_IFMT，V = VM_NORESERVE。列出模式、位掩码、ENOSPC、BOGO_DIRENT_SIZE、F_SEAL_SEAL 的源符号、值和守卫。seals 在此只作为 unsigned int 字段常量赋值。列出 type 声明、操作表成员、活动初始化器和用处各自的准确位置。区分 inode_ops_s、file_ops_s、目录方法返回 int、构造器 inode_s *、普通 void 调用和 dget 的 dentry_s *。为各个 tmpfs 操作表、simple_dir_operations、两设备表各给实际身份。仅观察表地址和本合同调用的成员。 [SH L386–394](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/shmem.c#L386-L394) [FS L1918–1924](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L1918-L1924) [MODE L7–26](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/linux/stat.h#L7-L26) [VM L105–105](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/mm/vm_map/vm_map_const.h#L105-L105) [FCTL L41–41](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/linux/fcntl.h#L41-L41) [ERR L34–34](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/errno-base.h#L34-L34) [SH L66–67](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/shmem.c#L66-L67)

夹具为 new_inode 的两种合法接口结果。非空时供应一个活的 shmem_inode_info_s，返回其中 vfs_inode 的地址，其 i_sb 已指本次 sb。每个新对象在此边界的初值统一如下。i_mode=0100640、i_blocks=9、i_size=321、i_op=O0、i_fop=F0、i_rdev=0x55。O0、F0 是有效、类型匹配且不同于本题目标表的具名地址。私有前缀 seals=7、flags=0x40、alloced=3、swapped=4、fallocend=5。i_opflags=0、i_flags=0，dentry.d_flags=0、d_inode=NULL，父子和目录项按本案的 sb 关联，其他受读字段有效。失败时只有 NULL，无新子对象可取。allocator 内部不进入计算，种子只在入口供应一次。这是明确设置初值的独立值模型，不能把它代回 207 F 组。 [INFO L18–31](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/shmem_fs.h#L18-L31) [INFO L33–39](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/shmem_fs.h#L33-L39) [INFO L52–55](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/shmem_fs.h#L52-L55) [OFF L9–13](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/linux/stddef.h#L9-L13) [FS L549–553](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L549-L553) [FS L560–562](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L560-L562) [FS L581–590](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L581-L590) [FS L629–632](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L629-L632) [DCH L69–81](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/dcache.h#L69-L81)

每个非空子对象按声明记录六个 inode 字段、五个私有标量及只作身份核验的 i_sb。每个 wrapper 案另取父 i_size，超级块私有 max_inodes/free_inodes 及目标 dentry.d_inode。记录源对象、表达式、实际目标、类型、前值、后值与条件。对同一位置再次赋值按当时的前值判断，等值写仍有一次写。一次 memset 记一次范围写，界为从 info 首址到嵌入 vfs_inode 首址的半开区间，符号长度取源指针差。另列该一次对五个具名标量的投影，在后续 seals、flags 的显式覆盖前给中间值。算标量显式赋值（含 ++、+=、d_inode 更新）、范围调用数、五个具名效果数，分别给值变/等值。原生字节数、填充和 ABI 不从题设推定。记录每个终态槽有无被写、最后写者与从种子保留的值，无子对象的格填不适用。即时事件和终态差异分别计。局部 error/指针、调用次数、外供初值、投影外的 d_flags、i_opflags 不混入对象写分母。每张总表都注明对象集合和分母。 [SH L129–136](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/shmem.c#L129-L136) [IN L378–395](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/inode.c#L378-L395) [DC L287–297](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c#L287-L297)

### N 组　直接取得 inode

N01–N07 独立从新夹具调用 shmem_get_inode(sb,dir,mode,dev,flags)。dir 为该 sb 的有效父，i_size=60。所有成功案 max_inodes/free_inodes=16/5。每例分别给出构造器边界的输入、非空或 NULL、内部调用条件、返回身份、私有前缀各阶段、六个 inode 字段及父和配额。成功路径中给各类型的 i_op/i_fop/rdev、目录子大小的源表达式和特殊类型的第二次模式赋值。套接字使用空语句的实际语义及给定 F0。失败时沿该 sb 的 s_fs_info 取实际条件、计数和返回。成功与失败均从函数体找此投影的实际写者。 [SH L114–120](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/shmem.c#L114-L120) [SH L122–157](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/shmem.c#L122-L157) [IN L380–391](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/inode.c#L380-L391)

| 案 | mode | dev | flags | new_inode 给定结果 | 配额 max/free |
|---|---|---|---|---|---|
| N01 | 0100640 | 0x31 | V 与 0x20 按位或 | 子 N1 | 16/5 |
| N02 | 0040750 | 0x32 | 0x20 | 子 N2 | 16/5 |
| N03 | 0020600 | 0x0511 | 0 | 子 N3 | 16/5 |
| N04 | 0060640 | 0x0822 | V | 子 N4 | 16/5 |
| N05 | 0140770 | 0x34 | V 与 0x40 按位或 | 子 N5 | 16/5 |
| N06 | 0100640 | 0 | V | NULL | 16/5 |
| N07 | 0100640 | 0 | V | NULL | 0/7 |

### W 组　通过目录表发布一个子节点

每例另起根 P，P.i_sb 及其 s_fs_info 均有效，P.i_op 指向 shmem_dir_inode_operations，P.i_size=60。新 dentry 具名 W01.d 至 W06.d。依表真实绑定追 create/mkdir 对 mode 的按位或及 dev=0、mknod 的 mode/dev 直传、shmem_mknod 给构造器的 flags。列实参和每层返回。成功时沿源码区分 error 更新、父大小写、d_instantiate 内的 d_inode 实写、dget 返回身份及回调返回。失败时取 error 的初值来源和未抵达的发布步骤。分辨 out_iput 标签前无条件返回、注释中的时间戳/计数行为和本路径能观察的行为。用 d_instantiate 内部 d_flags_for_inode 的正常终止作为边界，给有效实参与原用处，不重算 205 的类型位矩阵。 [SH L181–199](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/shmem.c#L181-L199) [SH L201–206](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/shmem.c#L201-L206) [SH L208–211](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/shmem.c#L208-L211) [DC L330–334](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c#L330-L334) [DC L351–360](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c#L351-L360) [DCH L281–286](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/dcache.h#L281-L286)

| 案 | 目录回调 | 输入 mode | 输入 dev | 供应的结果 | max/free |
|---|---|---|---|---|---|
| W01 | create | 0640 | 回调无此形参 | 子 C1 | 16/5 |
| W02 | mkdir | 0750 | 回调无此形参 | 子 C2 | 16/5 |
| W03 | mknod | 0020600 | 0x0511 | 子 C3 | 16/5 |
| W04 | mknod | 0060640 | 0x0822 | 子 C4 | 16/5 |
| W05 | create | 0640 | 回调无此形参 | NULL | 16/5 |
| W06 | mkdir | 0750 | 回调无此形参 | NULL | 0/7 |

### S 组　父子目录与两个超级块的六步连续操作

S 起点仅一次设置 P.i_size=60、P.i_sb=A，Q.i_size=80、Q.i_sb=B。A、B 各自的私有 max/free 为 16/5、0/7。P、Q 均持真正的 tmpfs 目录表。六个有效且互异的 dentry 记为 d1 至 d6，各自 d_inode 初值为 NULL，d_sb 预先与本步将用的 A 或 B 相同。名字仅作标识，只在该步父目录已存在后才传入回调。S1 创建出的 H 保有 A，S2 与 S4 将同一个 H 用作父。其余非空结果逐次取新的、互异的嵌入对象。S1 前 H 不存在，S2 前从 S1 读回其实际大小、类型与表。每步复用上一时刻状态，任何存活对象都不重置。

| 步 | 真实入口和父 | 子名 / 输入模式 / 设备号 | 供应结果 |
|---|---|---|---|
| S1 | mkdir(P) | sub / 0750 | H |
| S2 | create(H) | data / 0640 | J |
| S3 | mknod(P) | disk / 0060640 / 0x0822 | K |
| S4 | mknod(H) | tty1 / 0020600 / 0x0511 | NULL |
| S5 | mkdir(Q) | spare / 0750 | NULL |
| S6 | mknod(Q) | tty2 / 0020600 / 0x0512 | L |

每步列该次子对象、六个 d_inode、所有仍有效的 P/H/Q 大小、A/B 的 max/free、该次返回，明确其他 dentry 保留情况。后续将 H 作父时，终态重取 H.i_size。给每个父按成功发布数的前后差、每个 sb 按命中失败计数门的前后差，反推总表。这两组差值供独审按步骤复核。不得从创建成功推算固定源本路径未写的配额扣减，也不得把这里的反事实 NULL 当成真实机器分配失败记录。

A 路按活动源码逐条走，从入口初值形成对象状态和事件流。B 路从同一原始输入和源码独立构造按类型选表、目录和设备字段覆盖、前缀覆盖、配额条件与发布转移规则，再由各对象初态和到达节点恢复前后值、写数与调用顺序。B 不读 A 的中间值。两路逐级比模式、表地址、设备号、指针身份、子/父大小、返回值及每笔变/等值，分别汇总 N 七例、W 六例、S 六步。汇总另区分同一 child.i_mode 的再写与两个不同 inode 的 i_size。持有前置值、执行过的直接写、最后净变和未执行的分支必须可由成品逐案重建。

### 两张图的可核字段

A 放 facts-and-boundaries.yaml，B 放 kernel-tmpfs-inode-creation-paths.dot。两图都针对 W01–W06，每图有八节点。N 观测 new_inode 给定结果，I 为构造器完成的非空对象返回，QG 为 NULL 路径按当前超级块取 max_inodes，U 为该配额增记，S 为 success 的局部赋值及父大小写，B 为 d_instantiate、dget 的有序调用与 d_inode 投影，OK 和 ERR 为目录回调的两个 int 返回终点。QG→ERR 或 U→ERR 记录构造器先返回 NULL，再由 wrapper 传出错误。分别记入口、到达节点和返回动作，位置各计一次。

两图有同一组八条具名定向边，顺序 E1 N→I、E2 N→QG、E3 I→S、E4 S→B、E5 B→OK、E6 QG→U、E7 QG→ERR、E8 U→ERR。每图 6×8=48 坐标显式逐格保存。最少字段为案、边号、源端/目标端、源节点是否已访、条件原值或未求值、穿越数、零格成因、动作/对象及其实际源位置、终点或未到。入边关联目标动作，N 入口单列。分清源未达与源已达但另一出口被选。每图给逐案路径、零/正格、总穿越及实到终点，汇总时从原格重算，亦从节点序列独立核。DOT 必有本体节点和实际有向边与属性。文本解析足够，无需运行 Graphviz。

独立交叉样本为 W02、W05、W06，包含成功、有配额失败、零配额失败。每图 3×8=24 个样本坐标，分别存取两图的真实物理位置、值与总数。两图冻结后在 evidence.md 头部登记各自的 Git Blob 短 12 与 SHA-256 短 12、字节、LF 及节点、边、坐标、样本、逐案终点与汇总的精确物理行段。核各端点、方向、属性、路径与实际 typed return。设计阶段只给格数和验算口径。

## 本轮必须补正的三份 207 原笔

每一项均绑定 I207 原行、同轮实发裁定内的实际外层行、X16 采纳、277 原约定、207 原六件和 time 固定源码。取得 208 G00 后在实际发表提交逐字提取 I207，核摘要和唯一嵌入，实测外层偏移。新件逐项列出旧陈述、影响范围、改正陈述、两路证据和未来独审判闭条件。记录历史时原样保留旧值。208 作者只能提交补正及其证据，签闭须后继本人独审逐项裁定。

**CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-01　补全两张 file_system_type 表。** 原笔 I207 L75、77、314，277 L434，A207 L2164–2184、2185–2208，B207 L2167–2187、2188–2211。两张表在 A/B 和正文原取源均漏掉头部活动槽 read_super。核 FS L2312–2342 的类型并单列 L2313，BD L99–104、SH L431–437 的显式初始化器。给 bd_type、shmem_fs_type 各八个活动成员 read_super、name、fs_flags、init_fs_context、mount、kill_sb、next、fs_supers 的类型、原值来源、显式/缺省、条件值及源行。注释成员另记。bd_type 显式 name、init_fs_context、kill_sb、fs_supers，缺省 read_super、fs_flags、mount、next。tmpfs 显式 name、init_fs_context、kill_sb、fs_flags，缺省 read_super、mount、next、fs_supers。对函数指针和对象指针给相应空指针，对 fs_flags 给 int 0。两种链表头分别展开 anchor.next/prev 和 count，bd_type 显式 LIST_HEADER_INIT 令两指针指向自身 anchor，tmpfs 缺省聚合令两指针为空、count 为 0。不要把另一张 bdev_sops 的注释 statfs 与 read_super 混用，F03 的 NO_CALLBACK 仍停在其原表资格。逐文件回指正文、A、B 和证据的实际原行、固定版本、局部摘要。独审从类型和两初始化器各独立列全八行，逐格核两个新清单、两图取源及主件说明，两个 4+4 合计和保留结论均相符才判该项。 [C277 L434–434](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/lead/MYOS2-LEAD-002/277-kernel-superblock-statfs-contract.md#L434-L434) [FS L2312–2342](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L2312-L2342) [FS L2313–2313](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L2313-L2313) [BD L99–104](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/bdev.c#L99-L104) [SH L431–437](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/shmem.c#L431-L437) [LH L8–16](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list_types.h#L8-L16) [LM L5–12](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list_macro.h#L5-L12) [BD L76–82](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/bdev.c#L76-L82) [T207 L695–703](https://github.com/08822407d/MyOS2/blob/b95a7b943914/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/kernel-superblock-statfs.md#L695-L703) [T207 L1994–2007](https://github.com/08822407d/MyOS2/blob/b95a7b943914/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/kernel-superblock-statfs.md#L1994-L2007) [A207 L2164–2184](https://github.com/08822407d/MyOS2/blob/b95a7b943914/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/facts-and-boundaries.yaml#L2164-L2184) [A207 L2185–2208](https://github.com/08822407d/MyOS2/blob/b95a7b943914/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/facts-and-boundaries.yaml#L2185-L2208) [B207 L2167–2187](https://github.com/08822407d/MyOS2/blob/b95a7b943914/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/kernel-superblock-statfs-paths.dot#L2167-L2187) [B207 L2188–2211](https://github.com/08822407d/MyOS2/blob/b95a7b943914/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/kernel-superblock-statfs-paths.dot#L2188-L2211)

**CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-02　修正未知原 mode 的值变。** 原笔 I207 L79、81、315，277 L434–448，A207 L2377–2379、B207 L2344–2346。按 F01、F02、F03 在两路内分别登记六处。每处保留原 before“题设有效 inode 的原 mode”、after=16768、changed=true 以及原目标/语句。LIB L60 对该案 root->i_mode 始终直接写一次，类型 umode_t，表达式 S_IFDIR | S_IRUSR | S_IWUSR 得 040600。值改变当且仅当旧 mode 与它不等。用符合 277 题设的旧 040600 和旧 0 各自独立复算一次，区分等值写、值变和未给的现场前值。逐件查六个 207 原件的传播，给每个使用点或实际检索范围及核查结果，核主文、A/B、汇总和证据的旧消费。独审分别核六处、两个普通值见证及传播结果，再独立核 F 81 次、F02 夹具 2 次、15 次报告 66/47/19/174 的不同分母与技术通过边界。逐项相等才签该项。 [C277 L434–448](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/lead/MYOS2-LEAD-002/277-kernel-superblock-statfs-contract.md#L434-L448) [LIB L50–62](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/libfs.c#L50-L62) [LIB L60–60](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/libfs.c#L60-L60) [MODE L13–13](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/linux/stat.h#L13-L13) [MODE L29–30](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/linux/stat.h#L29-L30) [TYP L35–35](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/types.h#L35-L35) [A207 L2377–2379](https://github.com/08822407d/MyOS2/blob/b95a7b943914/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/facts-and-boundaries.yaml#L2377-L2379) [B207 L2344–2346](https://github.com/08822407d/MyOS2/blob/b95a7b943914/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/kernel-superblock-statfs-paths.dot#L2344-L2346)

**CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-03　恢复协议 P3、P4、P5 及其原文来源。** 原笔 I207 L83、85、316，277 L483，M207 L340–366、846–851。逐项给原条款、207 当时实际取数、用处、不适用边界与来源窄行摘要。P3 核连接器、raw 回退、目录浏览、实际 read_channel 和三组分支原行。P4 核否定断言前先读 options_flags.cmake、按协议所要求的原文证据和“所读快照中未见”的限定。分开静态聚合的条件性空指针、题设路径未达和对活动构建的全局否定。本题只在前两类作常规值结论，逐检 207 原文并具名给出适用性。若遇依赖配置的否定说明，按原规约补齐相应证据或缩回固定模型的可证范围。工作令第 28 条将 CMake 配置片段归普通定位引用，保留 207 六个 P2 原窗原字节和原计数。P5 核外源 URL/DOI 等适用条件、是否使用外部结论及限制。原 M207 L849 的行端点/摘要是 P9 第 4 项，独立保留。独审核 PRO L34–42、44–46、48–53、82，三项对应、旧漏取段、选项及样本边界各有实际可复开证据，复切 E207 L1284–1360 六窗并确认未增删，才可裁定该项。 [C277 L483–483](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/lead/MYOS2-LEAD-002/277-kernel-superblock-statfs-contract.md#L483-L483) [M207 L340–366](https://github.com/08822407d/MyOS2/blob/b95a7b943914/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/MANIFEST.md#L340-L366) [M207 L846–851](https://github.com/08822407d/MyOS2/blob/b95a7b943914/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/MANIFEST.md#L846-L851) [PRO L34–42](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L34-L42) [PRO L44–46](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L44-L46) [PRO L48–53](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L48-L53) [PRO L82–82](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L82-L82) [WO L541–549](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L541-L549) [E207 L1284–1360](https://github.com/08822407d/MyOS2/blob/b95a7b943914/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/evidence.md#L1284-L1360)

## 原冻结、后决及未来验证

每个限定 ID 各有一行可逆出处。D207 L754–822 为 69 条当时已闭文档，L823–878 为 56 条继承技术待证，L1209–1328 是作者新增 MyOS2:207:U207-01 的完整成员与见证，共 126 个作者 ID。I207 L188–256 各签维持 69 条，L257–312 签维持 56 条，L313 记 U207-01，L314–316 各新开一项 R207，共 129 个审后 ID。对每个 ID 保留原类键、真实字段路径和逐值（含空与缺键、值的字面类型）、当时作者/签署、证据与 Owner 授权门、各历史时点的状态和逐项重开条件。长值可以原文件固定行及字段路径完整指回，需核原始字节、给含行尾摘要并保证能还原具体值。先把同一 ID 的真实后决与原冻结按两套来源关联，再单算本次作者状态。D207 L880–887 的八条历史纠正分别沿 D206、D205、D204 及原具名签署重新打开，不给缺键填造字面值。原来 R205 两笔在 D206 为 OPEN，在 I206 L318–319 与发布外层 L403–404 由 REVIEW-206 签闭。保留 D204 作者 61/5/54、审后 66/1/54，D205 作者 66/1/55、审后 67/2/55，D206 作者 67/2/56、审后 69/0/56，D207 作者 69/0/57、审后 69/3/57。 [D207 L754–822](https://github.com/08822407d/MyOS2/blob/b95a7b943914/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/deferred-findings.yaml#L754-L822) [D207 L823–878](https://github.com/08822407d/MyOS2/blob/b95a7b943914/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/deferred-findings.yaml#L823-L878) [D207 L880–887](https://github.com/08822407d/MyOS2/blob/b95a7b943914/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/deferred-findings.yaml#L880-L887) [D207 L1209–1328](https://github.com/08822407d/MyOS2/blob/b95a7b943914/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/deferred-findings.yaml#L1209-L1328) [AD206 L403–404](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FS-TYPE-REGISTRY-206-review.md#L403-L404) [K206 L79–79](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-19-fs-type-registry206-reviewed-superblock-statfs207.md#L79-L79)

U207-01 保留 F03、C03、C06、P01.2 四个原见证。原门要求 Owner 单独授权、同一构建及实际装入、同一 dentry/sb/s_op/回调身份、shmem 的 s_fs_info 与三项配额、同一目标地址的初始化和调用前后有效字段及返回顺序，字节级 ABI 另需布局、宽度、填充和传输证据。U206-01 保留 P02.2/.5/.6/.8/.9、C02、C03 七个见证及同构建同注册表证据门。U205-01 和其余 54 项分别沿原行。原技术待证总计 57，不以本轮的静态写入推导判闭。

新题另立 MyOS2:208:U208-01。就实际机器上的 tmpfs 创建与配额，只有 Owner 单独授权且能提供同一构建、实际装入对象与对应源码、同一父 inode / sb / s_fs_info / 子嵌入对象 / dentry、所用 create、mkdir、mknod 及实际返回、new_inode 实际分支、调用前后同一对象的可解释字段和时间顺序，才按证据范围重开。若要比较真实内存字节或 padding，加同构建布局、宽度和有效生命周期证据。各路至少绑定 N05（空语句的既有 F0）、W02（父与子目录大小）、S4 和 S5（两种配额条件的失败）的实际双路见证与物理位置。静态样例与真实资料分别记录。208 作者提交三项补正并保留其开放，增一技术项后作者冻结应为 69/3/58，共 130 个唯一 ID。独审以当时真实签名和独立证据逐项给后决及后审数量。

## 证据格式、固定版本与交付

阶段 2 使用固定文本、原始字节和普通值。正式的 208 首次 G00 后，以实际发生的同一 lead 提交重取 278、207 具名裁定和检查点。逐件记活动/固定原件和 API Blob 的真实身份、字节与局部行段，在裁定外层内定位 322 行 I207 原笔，核 643094b06afe、唯一出现和逐行偏移。附录的 207 原笔是设计时实收的独立来源。207 作者六件、277/206 同轮三件及 time 各按其已有固定提交重取。ADOPT207 的整件版本取设计交回前的实际状态，后续按其 mainline_verdict 字段原段复核采纳。每个产物只在自己的 source_versions/source_ranges 登记本件实际用到的对象与具体范围，分别给相对路径、短提交、Blob 与 SHA-256 短 12、字节、LF、消费用处、物理闭区间与含原行尾的局部短摘要。核定义体、语句、条件、类型、常量及链接端点与实际消费内容一致。标出导航范围。物理行数包括末尾无 LF 的一行，例如 IN 有 395 个物理行、394 个 LF，其第 395 行仍是定义尾。逐条用回取原文核定使用点。

取完整 refs/remotes/origin/time 在 a039d9803ade / 树 fa8d26ffa2cf，实时 refs/remotes/origin/master 在 265f8a5a04cd / 树 6573fbc8756d，历史 source-master 的 refs/heads/master 在 e8e60cd19540 / 树 80e16693f6cf。三组从原对象各提 options_flags 与 panic 的原行、Blob 和命中/不命中，历史为 L40 large/fPIE、L79 raw_smp_processor_id()，time 与 direct 为 L41 kernel/fno-pie/fno-pic、L79 smp_processor_id()。time 与 direct 两处均同 Blob，必须按完整 ref 和提交/树辨认身份。P9 第 7 项分列历史配对及当前 direct 实际结果。 [TC1 L41–41](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L41-L41) [TC2 L79–79](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/debug/panic.c#L79-L79) [MC1 L41–41](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/scripts/options_flags.cmake#L41-L41) [MC2 L79–79](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/debug/panic.c#L79-L79) [HC1 L40–40](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/scripts/options_flags.cmake#L40-L40) [HC2 L79–79](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/debug/panic.c#L79-L79)

六个新 P2 窗只在 208 evidence.md 各出现一次。按协议用方括号 VERIFIED、相对路径及 ::symbol，紧随代码块内 1–5 条含原 LF、TAB、空格的完整定义体内原行。逐窗登记定义与语句作用，逐字回取冻结源，核文件及窗口摘要、长度、物理上下界、字节/LF/TAB。本合同 frontmatter 的 quote_windows 给实际获得的基准。其余五件引用证据真实位置。各件原标签计数依交付次序为 0/0/0/0/0/6，作者与独审分别据实报 P6 的 verified_claims、quotes_reconfirmed、downgraded_to_inferred。新窗的目标为 6/6/0。设计本件是合同，设计 P6 为 0/0/0。 [PRO L22–32](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L22-L32) [PRO L55–64](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L55-L64)

本任务适用 agent-workspace/tasks/00-gpt-task-protocol-v2.md 全部十三条。MANIFEST 按协议 P1–P13 逐条给适用性、消费原文、证据或限制。startup_selfcheck_quote 逐字复制 conventions §1 第 2 条完整原句。read_channel 实填本人亲自使用的读取途径，区分已保存 API 原件、固定 Git 及正式协议的通道取值与限制。各件 produced_by 用界面可见模型，authored_by 与后台 UUID 单列，model_per_owner 单列。P9 下的 13 条机械对应另列。第 1 项扫 P1 零命中，2/5/13 查六窗原定义和计数，3/4 查各路径真实存在与物理行界，6 查外引和内部检索句柄，7/8 查三分支、原句和通道，9 核任务用到的有效符号和字段，10 和 12 在无代码修改且六件正常交付时写不适用，11 核阶段用语。各案静态通过范围与完整本地 P9 分列。六件均不得含私人绝对路径、认证材料或连续 40 位十六进制。 [PRO L77–91](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L77-L91) [CV L6–6](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/conventions.md#L6-L6)

结果目录为 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/ 。仅交以下六件。

| 文件 | 解答和复核入口 |
|---|---|
| MANIFEST.md | 六件位置、实际分工和 G00、各件来源和 P1–P13、P9 对应、P6 总数、三项退回的索引、分组汇总和独审前冻结账。 |
| kernel-tmpfs-inode-creation.md | 说明何时能看到新子节点、谁写父与子大小、哪些普通值透过特殊类型保存、何时变更哪份配额。分列 N/W/S 问题、逐步实值、旧题补正和边界。 |
| facts-and-boundaries.yaml | A 路的 typed 输入、含中间态的对象事件、逐步返回、分母、实际来源与 A 图全 48 格。保留三处旧模式和两份旧表的补正。 |
| kernel-tmpfs-inode-creation-paths.dot | B 路独立规则和输入、N/W/S 结果、48 格及图本体节点/边和端点、两份旧表和三处旧模式的独立结果。元数据置于头注释。 |
| deferred-findings.yaml | 129 个 207 审后原 ID 和此次新增 U 的分类、逐项原字段/时点/签署、八条历史纠正、三项开放补正的原笔及各自独审门、U 的权限和证据门。 |
| evidence.md | 六个新 P2 窗、旧六窗核对、三组双金丝雀、两图冻结元数据和样本各 24 格、逐组双算及各 R 的实证和引用反查。 |

各件独立写 task_id、track_id、record_type、evidence_class、produced_by、model_per_owner、真实后台 UUID/档位、日期时区、base_snapshot、inputs_read、status、open_questions。Markdown 用 YAML 前置区、YAML 顶层元数据、DOT 用可独立解析的头注释。依据 G01–G03 从冻结成品再算全部总数、状态和字段来源，核成品间的指向，避免自引用摘要循环。独审重开六件、固定源和实际发表的三件，用自设解析复算，不用作者自检代替自己的签名。

208 作者待实际派单后本人首取 G00，核四个完整 ref、两 PR 原正文/head/base/打开状态、issue/review/inline 分页直到空页、既有正标记与负探针、单写锁、旧树、空目标六路径与真实执行父。207 执行 G04 基线 PR16 issue 44/0、review 1/0、inline 0，PR17 issue 100/100/100/100/16/0、review 30/0、inline 0，481 正、757 负，exec 非树项由 2566 增至 2572。208 另取 207 裁定和 278 发表回读后的当时基线。若时间已变须按原件重核。

仅 X16 协调和发表，核 expected-head、force=false 及原 PR17 具名唯一回执，原 PR16 导航与实际位置对上。作者先交私有冻结六件，再由本人另轮核正式 G04，包括候选、实际提交、活动与固定 Contents、API Blob，旧树逐项、两 PR 所有讨论与原回执。G04 通过才由本人停写，独审真实裁定前不宣称主线验收。每席按实际重试、等待、用量及可见额度登记，不可得写不可得。X16 在 208 作者停笔后才另席独审和设计下一份合同。完整本地 P9 和项目运行均为 NOT_RUN，阶段 2 不运行项目程序/脚本、预处理编译链接、Graphviz、QEMU、实机、真实 I/O 或安全测试。普通值模型的技术与正式裁定由独审据证签署，完整本地核验未做时正式上限 PASS_PENDING_LOCAL，材料缺口可退 RETURN_DOCUMENTATION。

完整读取 63 号，实际发布遵循其原句。“GitHub暂态异常不因一次失败直接停工；先核远端是否已写成，再按63号间隔重试，通常首次加三次。保持expected-head/force=false；未知并行写入不覆盖。记录实际重试和回读结果，不能把工具缺失推断成没有仓库权限。” [RETRY L73–74](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md#L73-L74)

设计签署　MYOS2-LEAD-002-CODEX-DESIGN-208，01a28ce1-f7b7-7010-bc1c-9f334a0cf41b，gpt-6.2-astra / max，UNATTESTED。MYOS2-A-X16（gpt-6.3-astra / ultra）唯一协调和发表。
