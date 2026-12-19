---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-SUPERBLOCK-STATFS-207
batch: 207
record_type: 后继任务合同
evidence_class: 固定源、既有回读与具名独立裁定
produced_by: MYOS2-LEAD-002-CODEX-DESIGN-207
authored_by: MYOS2-LEAD-002-CODEX-DESIGN-207
design_task_id: 01a28ca5-8194-7e50-b2fe-e7b4732d93ce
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
exec_parent_short12: f0a53e9be8cc
source_pin_short12: a039d9803ade
base_snapshot: time @ a039d9803ade
phase: 2
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
design_new_topic_execution: NOT_STARTED
design_P6: 0/0/0
owner_turn: 01a28c78-1aae-7d20-a741-3d4dbc5552d9
prior_cadence_turn: 01a277b3-3e3d-7212-8fe0-8889d75dea13
original_206_review_sha256_short12: b44527d83335
window_accounting:
  window_before: 0/5
  X16_before: 5
  cycle_before: 5/20
  after_actual_206_and_277_G04: 1/5
  X16_after_actual_G04: 6
  cycle_after_actual_G04: 6/20
  C12_history: 9
  C13_history: 1
  X14_history: 22
  X15_history: 10
  207_hold: false
  stop_before_author: 211
  project_runtime: NOT_RUN
  full_local_P9: NOT_RUN
read_channel: 固定 Git 对象、回读保存件、本人原生分段读账
inputs_read:
- MyOS2 现行 16 项、MA 1.1-r10.359 及配套、Mne 局部，28 项实读 2976 行。
- Owner 原决定、206 本人绑定及工作范围、实际执行 G04 与作者停笔、206 独立原笔和 X16 采纳。
- 276 及其同次 205 裁定、检查点，206 固定六件的本件消费行、历史主题和 time 固定源码。
next_release_inputs:
  review: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FS-TYPE-REGISTRY-206-review.md
  checkpoint: agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-19-fs-type-registry206-reviewed-superblock-statfs207.md
  contract: agent-workspace/lead/MYOS2-LEAD-002/277-kernel-superblock-statfs-contract.md
  version: 从实际发表的同一 lead 提交重开，设计时待发表
open_questions:
- 保留具名后决的 56 项技术待证和各自重开条件。
- 207 的真实构建、回调资格、活动对象与报告状态待独立资料和权限，拟另立 U207-01。
- 本地 P9 及运行未进行。
source_version_format: 提交短12 | Git Blob 短12 | SHA-256 短12 | 字节/LF | 相对路径 | 用途
source_versions:
  LIB: a039d9803ade | 42abf318e5f1 | e3f01f1e2668 | 6781/276 | mykernel/fs/vfs/libfs.c | pseudo 选择与 simple 报告
  BD: a039d9803ade | 8f675b9d5573 | 3f5fe8bc1c48 | 9504/383 | mykernel/block/bdev.c | bdev 的两层绑定
  SH: a039d9803ade | 20c907c2f8d7 | 3836854e7cc3 | 12127/478 | mykernel/fs/vfs/shmem.c | tmpfs 私有对象及容量报告
  SUP: a039d9803ade | d8d765e21488 | 68baa3133745 | 13312/474 | mykernel/fs/vfs/super.c | 上层成功和错误边界
  FS: a039d9803ade | fe527991618b | a05313d1cfc5 | 121597/3508 | mykernel/include/linux/fs/fs.h | 超级块字段和操作声明
  FC: a039d9803ade | d589139ec377 | e500da697354 | 9061/242 | mykernel/include/linux/fs/fs_context.h | 上下文类型和标志
  PSE: a039d9803ade | 8cb0e40fa1fe | 009cbc2597c8 | 345/15 | mykernel/include/linux/fs/pseudo_fs.h | pseudo 私有字段
  SBI: a039d9803ade | 30a863142572 | e36cba13c91c | 6045/157 | mykernel/include/linux/fs/shmem_fs.h | tmpfs 超级块私有量
  DC: a039d9803ade | 72fdb5b01968 | 9c0b60332c9b | 13463/415 | mykernel/include/linux/fs/dcache.h | 报告入参与根身份
  TYPE: a039d9803ade | 6d97b78b923b | 8705b046f1d9 | 1114/51 | mykernel/include/linux/fs/vfs_s_defs.h | 相关结构别名
  STAT: a039d9803ade | 70094ef66099 | abb1e08b35be | 1912/59 | mykernel/include/linux/kernel/statfs.h | 完整输出类型
  FSID: a039d9803ade | 0246766d9a75 | 7777dfce7eee | 2559/101 | mykernel/include/uapi/asm-generic/posix_types.h | 文件系统 ID 的展开
  PAGE: a039d9803ade | b10e280f26f0 | e49343eb658e | 3704/104 | mykernel/arch/x86_64/mm/page/page_const_arch.h | 块大小的来源
  AC: a039d9803ade | d8bcaf7e3151 | 1865860ade90 | 1091/38 | mykernel/include/uapi/linux/const.h | 普通 C 常量后缀
  NAME: a039d9803ade | bddfd09e4be2 | e4b82d7e8a48 | 911/20 | mykernel/include/uapi/linux/limits.h | 名字长度
  MAG: a039d9803ade | a7f2686aaee6 | ce078c0c99d4 | 3842/101 | mykernel/include/uapi/linux/magic.h | 操作数常量
  LIMIT: a039d9803ade | 6cf9b01e4068 | b668ea716ab9 | 1237/40 | mykernel/include/linux/kernel/limits.h | 大文件上界
  MODE: a039d9803ade | b5e64e382942 | 87110b99a8a1 | 7595/188 | mykernel/include/uapi/linux/stat.h | 根模式与选项
  ERR: a039d9803ade | 8705e60aee51 | 14ba3fde1b5a | 1665/42 | mykernel/include/uapi/asm-generic/errno-base.h | 普通失败返回
  ZERO: a039d9803ade | b07c81bfc978 | 2ba997e03863 | 7179/253 | mykernel/mm/kmalloc/slub.h | 零分配请求的文字边界
  TC1: a039d9803ade | 6019436417ad | 67d64e8ae02f | 2658/84 | mykernel/scripts/options_flags.cmake | 分支识别第一点
  TC2: a039d9803ade | 2e9d5b195559 | 08104a5fa836 | 6472/213 | mykernel/debug/panic.c | 分支识别第二点
  MC1: 265f8a5a04cd | 6019436417ad | 67d64e8ae02f | 2658/84 | mykernel/scripts/options_flags.cmake | 分支识别第一点
  MC2: 265f8a5a04cd | 2e9d5b195559 | 08104a5fa836 | 6472/213 | mykernel/debug/panic.c | 分支识别第二点
  HC1: e8e60cd19540 | 69f129d529fe | fb42dce04a4a | 2546/78 | mykernel/scripts/options_flags.cmake | 分支识别第一点
  HC2: e8e60cd19540 | a66882bf491d | 45f2862ffa29 | 6476/213 | mykernel/debug/panic.c | 分支识别第二点
  WO: ab7c231e3cc5 | ddc6117ded77 | 199d80aca4e3 | 90690/610 | agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md | 现行项目规约或 206 初始正式依据
  CV: ab7c231e3cc5 | ca21465d1319 | 78cf52c177ed | 6041/63 | agent-workspace/conventions.md | 现行项目规约或 206 初始正式依据
  PRO: ab7c231e3cc5 | ebb0e304cf48 | 3a38f239f4a8 | 10239/117 | agent-workspace/tasks/00-gpt-task-protocol-v2.md | 现行项目规约或 206 初始正式依据
  RETRY: ab7c231e3cc5 | 2dd70d822b3b | a60f26834a71 | 6281/79 | agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md | 现行项目规约或 206 初始正式依据
  C276: ab7c231e3cc5 | cd72fcbdaccf | b23369e45de0 | 73896/557 | agent-workspace/lead/MYOS2-LEAD-002/276-kernel-fs-type-registry-contract.md | 现行项目规约或 206 初始正式依据
  R205: ab7c231e3cc5 | 3c65bd5eecca | 8a90d44d82a4 | 49339/494 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DENTRY-TYPE-STATE-205-review.md | 现行项目规约或 206 初始正式依据
  K205: ab7c231e3cc5 | 31c3a20e44ca | 593429d44a17 | 9604/161 | agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-15-dentry-type-state205-reviewed-fs-type-registry206.md | 现行项目规约或 206 初始正式依据
  M206: f0a53e9be8cc | 7f7f3643f9cb | 2388cc43a5da | 36348/1296 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fs-type-registry-206/MANIFEST.md | 206 固定作者成品
  T206: f0a53e9be8cc | e970cc397961 | 2389880ef843 | 61297/1955 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fs-type-registry-206/kernel-fs-type-registry.md | 206 固定作者成品
  F206: f0a53e9be8cc | f0c49e339912 | 32b3c02fe876 | 209592/2194 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fs-type-registry-206/facts-and-boundaries.yaml | 206 固定作者成品
  G206: f0a53e9be8cc | 43fd631c3459 | 5ba240cc1c6f | 177083/2001 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fs-type-registry-206/kernel-fs-type-registry-paths.dot | 206 固定作者成品
  D206: f0a53e9be8cc | 82d096df3a93 | 18777c307309 | 405453/692 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fs-type-registry-206/deferred-findings.yaml | 206 固定作者成品
  E206: f0a53e9be8cc | 91f27fdb17b8 | a2c6922411c7 | 158068/1058 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fs-type-registry-206/evidence.md | 206 固定作者成品
  OLD38: f0a53e9be8cc | 1776683c110b | ad27b1dc6e50 | 12808/81 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-fat-superblock-binding-38/fat-superblock-binding.md | 既有 FAT 主题
  OLD48: f0a53e9be8cc | 973e2404c3bd | 9f096d343bb3 | 13141/87 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-devtmpfs-setup-48/devtmpfs-setup.md | 既有 devtmpfs 主题
source_range_format: 物理行（首末均含） | 含 LF 的 SHA-256 短12 | 字节/LF | 实际用途或导航
source_ranges:
  LIB:
  - 28-34 | f3fabd9edd2d | 160/7 | simple_statfs 定义
  - 30-33 | 4e918b99bfd0 | 104/4 | V5 三个写点和返回
  - 36-38 | 0d3b29f4f1c8 | 83/3 | 默认 sops 的完整初始化
  - 40-67 | b97845c26137 | 778/28 | pseudo fill 定义
  - 40-43 | 53ebbc30c1bc | 124/4 | 取 fc 私有区与局部类型
  - 45-49 | dd14f76f78cf | 177/5 | V3 大小、magic 和整表选择
  - 50-52 | c1bf16cc792f | 52/3 | inode 提前返回
  - 60-66 | 1d9f0821ae22 | 219/7 | 根模式、根写、dops 与返回
  - 69-72 | 3047488e89d3 | 99/4 | get_tree 传 fill
  - 79-82 | 37b817aa72e9 | 115/4 | 上下文表
  - 88-101 | 3bd5fb07516d | 325/14 | init_pseudo 定义
  - 92-93 | bfc3cd99f185 | 74/2 | 分配与条件
  - 94-98 | 8a2db1613a38 | 132/5 | V1 成功时的五处字段
  - 100-101 | 00160ef63999 | 15/2 | 返回私有指针
  BD:
  - 76-82 | d7d3483f1f57 | 218/7 | bdev_sops 完整初始化，L77 是注释
  - 84-91 | 29d6cff5a452 | 201/8 | bd_init_fs_context 定义
  - 85-89 | 8dca963d34af | 141/5 | V2 初始化、门、标志和 ctx.ops
  - 99-104 | e9e3a55f2f84 | 176/6 | bd_type 完整初始化
  SH:
  - 84-97 | 11392754f6db | 295/14 | 上下文选项有自己的 mode
  - 101-104 | f9f15c71abd5 | 86/4 | SHMEM_SB 取 s_fs_info
  - 159-176 | 9cd4e88fedcb | 434/18 | shmem_statfs 定义
  - 161-166 | 6632ff9b969f | 162/6 | 私有信息、三写和第一门
  - 166-168 | 1c853f115174 | 68/3 | 块计数门的完整体
  - 167-171 | 13de5ad1c276 | 143/5 | V6 块数写与 inode 门内两写
  - 169-175 | 490e74a4e5b7 | 169/7 | inode 门、注释与返回
  - 271-276 | 03beb92d3574 | 131/6 | put_super 清理
  - 278-307 | 2889746eb880 | 706/30 | shmem_fill_super 定义
  - 284-290 | dd5da6e95422 | 174/7 | 分配失败、安装和标志
  - 291-294 | c82d596d4cb7 | 118/4 | V4 四个超级块字段
  - 296-306 | 8a837de665fc | 245/11 | 模式实际操作数、根与清理分支
  - 309-312 | 62a3afeb649c | 91/4 | get_tree 传 fill
  - 324-330 | ee00e574de81 | 234/7 | 上下文表
  - 406-415 | f67cf3a04a5b | 339/10 | shmem_ops 全表
  - 417-429 | ee3f75eb0591 | 250/13 | shmem_init_fs_context 定义
  - 421-428 | 58431f99cbc1 | 184/8 | 挂载选项初始化与发布
  - 431-437 | bc4aa11ad691 | 188/7 | shmem_fs_type 完整绑定
  SUP:
  - 291-315 | f4429750ec7f | 426/25 | vfs_get_super 定义
  - 297-304 | 11f408998450 | 140/8 | 取得给定超级块与 fill 门
  - 306-310 | 3b832946c3a6 | 73/5 | ACTIVE 与 fc.root 写入
  - 312-314 | 21d25d2ca194 | 53/3 | fill 错误传回
  - 317-322 | 7f9a9ba4a093 | 190/6 | get_tree_nodev 传函数指针和枚举
  FS:
  - 916-918 | a57854c42fa2 | 179/3 | MAX_LFS_FILESIZE
  - 1279-1282 | a00788c88e34 | 110/4 | 三枚超级块标志
  - 1300-1300 | b6dd7d2e442c | 72/1 | SB_I_CGROUPWB
  - 1338-1348 | a8c6418d2bfa | 372/11 | s_blocksize、s_maxbytes、s_op、s_flags、s_magic、s_root
  - 1383-1383 | 7d17dcdb8033 | 51/1 | s_fs_info
  - 1413-1413 | b0fa0f69a089 | 62/1 | s_d_op
  - 1982-2001 | 05a123510a11 | 694/20 | super_operations 与 statfs 签名
  - 2000-2000 | 340a94508c88 | 44/1 | 统计回调字段
  - 2325-2325 | dca5d4ca4692 | 42/1 | 类型的上下文初始化成员
  FC:
  - 81-87 | fcb3cb77edd1 | 264/7 | 上下文 ops、fs_private、root
  - 94-97 | 19533378b650 | 238/4 | 上下文提议值与内部标志
  - 101-104 | f4da730d7a90 | 164/4 | global
  - 106-113 | 4fdc0ab8206f | 323/8 | fs_context_operations 与 get_tree
  - 146-146 | e43ada8fe96e | 79/1 | 独立超级块枚举
  PSE:
  - 6-11 | 6f56d20ce4e4 | 175/6 | ops、dops、magic 与类型
  - 13-14 | 58b9acc23034 | 70/2 | init_pseudo 声明
  SBI:
  - 33-39 | 29414f4608a4 | 425/7 | 配额与 mode 各自类型
  - 50-50 | 536500f32a1b | 20/1 | 类型名
  DC:
  - 81-81 | ed43a22c50cd | 60/1 | dentry.d_sb
  - 281-286 | be0d20f1859f | 128/6 | dget 返回原 dentry
  TYPE:
  - 3-11 | dac10c06c731 | 261/9 | dentry、dentry_ops、super_block、super_ops
  - 24-25 | 8145a05567ef | 70/2 | fs_type
  - 47-50 | 3e35eea92209 | 142/4 | fs_context、fs_context_operations
  STAT:
  - 8-21 | c88eb5d87bf9 | 244/14 | 12 个成员、顺序、类型与 spare 数组
  FSID:
  - 79-83 | 53207b8bc37a | 88/5 | __kernel_fsid_t.val[2]
  PAGE:
  - 9-10 | 838bcca5dd0f | 74/2 | PAGE_SHIFT、PAGE_SIZE
  AC:
  - 16-22 | f6fc54ec71d8 | 136/7 | _AC 的汇编与 C 分支
  NAME:
  - 12-12 | a459a042f343 | 53/1 | NAME_MAX
  MAG:
  - 17-17 | 0451fd7546c1 | 35/1 | TMPFS_MAGIC
  - 73-73 | db8d2ea28a5e | 35/1 | BDEVFS_MAGIC
  LIMIT:
  - 36-36 | 66487827e826 | 46/1 | LLONG_MAX
  MODE:
  - 13-13 | f99302178a8d | 53/1 | S_IFDIR
  - 18-18 | ef9ca90b33e6 | 53/1 | S_ISVTX
  - 29-30 | f1907cee8214 | 102/2 | S_IRUSR、S_IWUSR
  ERR:
  - 18-18 | 5ad3c59b34cb | 40/1 | ENOMEM 值
  ZERO:
  - 168-172 | c10027a1201e | 134/5 | kzalloc 传 __GFP_ZERO，供应的零对象为题设
  TC1:
  - 41-41 | cbbe2a0a6613 | 42/1 | 实际代码模型/PIE 选项
  TC2:
  - 79-79 | fbc05cdd7f27 | 32/1 | 实际选用的 CPU ID 函数
  MC1:
  - 41-41 | cbbe2a0a6613 | 42/1 | 实际代码模型/PIE 选项
  MC2:
  - 79-79 | fbc05cdd7f27 | 32/1 | 实际选用的 CPU ID 函数
  HC1:
  - 40-40 | c507a180ec1d | 29/1 | 实际代码模型/PIE 选项
  HC2:
  - 79-79 | 274d8814828a | 36/1 | 实际选用的 CPU ID 函数
  WO:
  - 574-574 | c21fbfce9a6a | 523/1 | 阶段 2 的固定技术边界
  - 595-596 | 6ab046c3bf48 | 529/2 | 五批计数与用量
  - 603-610 | c96a36548cfc | 2985/8 | 30/31 条与当前分工
  CV:
  - 6-6 | 35a326e1d050 | 196/1 | MANIFEST 逐字规范
  PRO:
  - 22-32 | 9b2b2a2f6711 | 890/11 | P2 原文窗
  - 55-65 | f3b00d9d6555 | 722/11 | P6 自检字段
  - 67-95 | 95188f258743 | 2682/29 | P7–P11
  - 100-117 | b192a50b93e4 | 1672/18 | 后续交付适用规则
  RETRY:
  - 40-59 | eb3063c97a79 | 1871/20 | 先回读、保父和重试
  - 74-74 | 5b7332ae86e9 | 289/1 | 原句
  C276:
  - 393-395 | ce3d42a811c5 | 1315/3 | 205 回读和 206 原暂停
  - 512-516 | db6f7770f036 | 2787/5 | 继承结构
  - 543-555 | 4300ca98a983 | 5178/13 | 原次流程
  R205:
  - 283-288 | 910562198d8a | 1637/6 | 205 提出文档补正
  - 487-488 | e188936c398c | 190/2 | 当时两条开放签字
  K205:
  - 78-87 | a95d94072a52 | 1064/10 | 205/276 原启停位置
  M206:
  - 1257-1265 | c52e2a9877b9 | 658/9 | 作者交付与范围
  - 1278-1291 | 122eee1bad2d | 698/14 | 作者冻结计数
  T206:
  - 1885-1885 | 9bd762421d42 | 741/1 | 前题停在类型实参
  - 1919-1919 | 6670738c33a1 | 267/1 | C12 终点的两图坐标
  F206:
  - 2065-2065 | 0e59f1261d62 | 4413/1 | A 路 C12 实值
  G206:
  - 1893-1893 | ffaaa9ae0245 | 4416/1 | B 路 C12 实值
  D206:
  - 555-683 | ccae18557b1a | 365284/129 | 三栏导航
  - 556-622 | 61cb1ff556a5 | 190116/67 | 67 项原已闭
  - 624-625 | 0baa5eac78ba | 4240/2 | 两项原开放
  - 627-681 | 00cab502e238 | 163650/55 | 55 项继承技术待证
  - 683-683 | 7e915d0869d8 | 7179/1 | U206-01 原门与见证
  - 685-692 | cfe7983276f4 | 25453/8 | 八项状态补正原行
  E206:
  - 906-912 | 616635267c01 | 6642/7 | 206 两张冻结图的取数头
  - 1027-1043 | e51e67b6e8d8 | 13097/17 | 九处补正实际来源
  - 1044-1058 | 86ae3f3864e2 | 25620/15 | 八项原字段补正
  OLD38:
  - 39-53 | 0631275e3239 | 2885/15 | 两套 FAT 操作表和私有对象
  OLD48:
  - 22-22 | b0cd6c953e2d | 602/1 | 工作线程与完成状态
  - 32-32 | 8d2f874fa851 | 248/1 | 挂载返回界面
quote_windows:
  V1:
    source: LIB
    symbol: init_pseudo
    definition:
    - 88
    - 101
    lines:
    - 94
    - 98
    sha256_short12: 8a2db1613a38
    bytes: 132
    LF: 5
    TAB: 10
  V2:
    source: BD
    symbol: bd_init_fs_context
    definition:
    - 84
    - 91
    lines:
    - 85
    - 89
    sha256_short12: 8dca963d34af
    bytes: 141
    LF: 5
    TAB: 6
  V3:
    source: LIB
    symbol: pseudo_fs_fill_super
    definition:
    - 40
    - 67
    lines:
    - 45
    - 49
    sha256_short12: dd14f76f78cf
    bytes: 177
    LF: 5
    TAB: 5
  V4:
    source: SH
    symbol: shmem_fill_super
    definition:
    - 278
    - 307
    lines:
    - 291
    - 294
    sha256_short12: c82d596d4cb7
    bytes: 118
    LF: 4
    TAB: 4
  V5:
    source: LIB
    symbol: simple_statfs
    definition:
    - 28
    - 34
    lines:
    - 30
    - 33
    sha256_short12: 4e918b99bfd0
    bytes: 104
    LF: 4
    TAB: 4
  V6:
    source: SH
    symbol: shmem_statfs
    definition:
    - 159
    - 176
    lines:
    - 167
    - 171
    sha256_short12: 13de5ad1c276
    bytes: 143
    LF: 5
    TAB: 8
received_original_format: 原件名 | 原始 SHA-256 短12 | 字节/LF；行范围 | 含 LF 摘要短12 | 字节/LF。状态按本席接收时的原件。
received_original_versions:
  OWNER: owner-resume.bound.json | fac445574896 | 1722/42
  RESUME: resume-check.json | 68e09b988e66 | 3284/73
  DISPATCH: design.json | 4cdacd5edb83 | 547/16
  PKG: package.json | f8a26056d4b8 | 456/14
  ADOPT: state.json | 65c77ec6c705 | 15742/338
  I206: original.md | b44527d83335 | 38897/383
  RETURN: review-handback.json | 0386435f1f6f | 2021/24
  STOP: author-stop.json | afdbcfd60f64 | 3676/144
  READ: read-ledger.json | 9e6ad3b01c29 | 19454/699
  G04: verified.json | b939c3c82983 | 3823/202
  OBJECTS: verified.json | b3ec59e05201 | 1815/54
  MARKERS: marker-ledger.json | 53ed6bd56dc6 | 108726/1204
received_original_ranges:
  OWNER:
  - 2-42 | 7341e93e27b0 | 1720/41
  RESUME:
  - 1-73 | 68e09b988e66 | 3284/73
  DISPATCH:
  - 2-16 | fc27f5144e18 | 545/15
  PKG:
  - 1-14 | f8a26056d4b8 | 456/14
  ADOPT:
  - 317-338 | c11eddcd773d | 1837/22
  I206:
  - 251-375 | c2a1850fcccd | 9990/125
  - 109-138 | 01027219e13a | 6051/30
  - 138-179 | aff9ab8aa38e | 6195/42
  - 180-197 | 9ffc518f680a | 2264/18
  - 198-209 | 27e366011558 | 858/12
  - 210-227 | 11c73a5787c1 | 3103/18
  - 228-244 | 85ed2a5f3f11 | 3359/17
  - 245-250 | 50de6715a34a | 767/6
  - 251-317 | 89d779812a5b | 5878/67
  - 318-319 | 6b6f5ae54faf | 172/2
  - 320-374 | e7dde71bb016 | 3879/55
  - 375-375 | 8b5de9dc4ee0 | 61/1
  - 377-377 | 279eec212d0d | 538/1
  - 379-383 | dbf9d0737cc2 | 581/5
  RETURN:
  - 2-24 | ef2a1f787b96 | 2019/23
  STOP:
  - 2-16 | ffda85000f2a | 652/15
  READ:
  - 1-699 | 9e6ad3b01c29 | 19454/699
  G04:
  - 3-10 | 4226c19b3b50 | 278/8
  - 11-65 | ba715253458f | 1229/55
  - 185-202 | 9a6e4d6e9b12 | 363/18
  OBJECTS:
  - 3-14 | 79439a9dae6e | 343/12
  - 15-53 | 2afc809a0eb8 | 1431/39
  MARKERS:
  - 2-476 | ae4d2ea40c70 | 44769/475
  - 477-1203 | 48c0e6811433 | 63953/727
---

# 第 207 批　从超级块操作表到文件系统容量报告

在给定的一组超级块、dentry、挂载上下文与输出缓冲区上，回答两个可复核的问题。谁选定统计回调？读者看到的每个容量值由哪条语句写入，哪些值来自调用前的缓冲区？交付物应能让另一人只凭固定源码、明确初值和原字节重建答案。

## 接续依据与阶段

Owner 于上海日期 2026-12-19 在 X16 原生用户轮 01a28c78-1aae-7d20-a741-3d4dbc5552d9 下令“现在恢复内核分析主线，继续推进第206到210批次工作。”执行源为 MyOS2 工作令、Owner 现行决定及其所采纳的规约。设计席本人已在 13 段原生返回中读完 28 项规定原文，读账短 12 为 9e6ad3b01c29。采用 MA 1.1-r10.359，共用规约和 Mne 接收材料限于本项目已采纳的范围。

第 206 批作者 EXEC-66（01a28c7b-1db8-7093-8c63-00b029d6a914，gpt-6.2-sol / max）六件写入 f0a53e9be8cc，父为 8a36a195b4bd。作者于 12:33:12 回读，通过后停写。独审 REVIEW-206（01a28c94-b819-7bc0-8a53-d0896face415，gpt-6.2-astra / max）的原笔共 383 行，SHA-256 短 12 为 b44527d83335。X16 采纳技术 PASS_BOUNDED_SOURCE_MODEL、正式 PASS_PENDING_LOCAL。注册表的 12 个单案与 15 个连续步合计 35 次源写、24 次值变、11 次等值写。两图各 56 格、36 正、20 零、66 次穿越，三案抽样各 24/19/5/36。作者与独审 P6 各为 5/5/0。[作者的原 PR17 回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7860874614)

206 作者冻结 67 项已闭文档、2 项开放文档、56 项技术待证。独审在原笔 L210–227 和 L228–244 分别核清九处来源与八项历史状态，L318–319 签闭 CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-01 和 CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-02，L379–383 签署终判。审后 69/0/56，D00 为空。保留 204 作者 61/5/54、审后 66/1/54，205 作者 66/1/55、审后 67/2/55，分别登记冻结与后决。

| 事件 | 窗内 | X16 累计 | 自 200 起交接周期 |
|---|---|---|---|
| 206 审查采纳，277 设计交回 | 0/5 | 5 | 5/20 |
| 206 裁定、检查点与本合同同次实际发表并完成 G04 | 1/5 | 6 | 6/20 |
| 210 裁定、211 合同实际发表回读 | 5/5 | 10 | 10/20 |

206 原 TASK_RELEASE 与 FIVE_BATCH_HOLD 都有既存正回执。本次新增标记只描述 206 本次裁定和 207 合同。207 无五批暂停，后继作者在 206 与 277 回读成功后由 X16 另行真实绑定。当前作者、独审均待派。207 作者采用 gpt-6.2-sol / max，独审采用 gpt-6.2-astra / max，208 合同另由真实 gpt-6.2-astra / max 设计席拟订。首次 G00 未取，结果目录未建。历史 C12=9、C13=1、X14=22、X15=10。210 收尾停在派 211 作者前。若仍有工作，第 220、240、260、280 批收尾、发表和回读后交接。每五批停点与交接分别按原令办理，第 300 批或完成全部分析时收尾。

## 选题与交付范围

206 追到已查得的 fs_type 及 fs_context_for_mount 的 type 实参。38 处理两套 FAT 操作表的 inode 分配绑定与私有块，48 处理 devtmpfs 工作线程与挂载完成。已核历史合同题名和这些相邻正文，未见把 pseudo 与 tmpfs 的回调选择、两维配额报量和复用输出串成一次检验的合同。这里从已给定的有效上下文或回调入参开始，到内核 kstatfs_s 的字段与函数返回结束。注册链、设备读写、目录项构造内部及用户态 ABI 不在求值路径。源码目录、字段和常量的具体原行列在本合同 source_versions 与 source_ranges。

把三段因果关系合在六件内。第一段从上下文进入超级块，识别操作表、回调、根和私有对象的身份。第二段从 dentry 的超级块追到报告的每一个字段。第三段在同一输出对象上先后调用不同报告器，核对未写字段怎样保留上一步的值。三段共用一份类型与初值说明，一个审查者可以沿同一对象链重算。 [T206 L1885–1885](https://github.com/08822407d/MyOS2/blob/f0a53e9be8cc/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fs-type-registry-206/kernel-fs-type-registry.md#L1885-L1885) [T206 L1919–1919](https://github.com/08822407d/MyOS2/blob/f0a53e9be8cc/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fs-type-registry-206/kernel-fs-type-registry.md#L1919-L1919) [OLD38 L39–53](https://github.com/08822407d/MyOS2/blob/f0a53e9be8cc/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-fat-superblock-binding-38/fat-superblock-binding.md#L39-L53) [OLD48 L22–22](https://github.com/08822407d/MyOS2/blob/f0a53e9be8cc/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-devtmpfs-setup-48/devtmpfs-setup.md#L22-L22) [OLD48 L32–32](https://github.com/08822407d/MyOS2/blob/f0a53e9be8cc/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-devtmpfs-setup-48/devtmpfs-setup.md#L32-L32)

### 一、谁提供统计回调

给实际代码的对象分别编号。fc->ops 属于 fs_context_operations，pseudo_ctx->ops 属于 super_operations，sb->s_op 是被选定的超级操作表，sb->s_d_op 是另一种指针。shmem 的挂载选项、超级块私有信息和报告缓冲区也各有身份。列出每个入口的静态类型、完整初始化表的活动成员、被注释行和未指定成员。给出 init、get_tree、fill、检查回调资格及有定义调用的分界。init_pseudo 返回指针，bd_init_fs_context 和 shmem_init_fs_context 返回整数。仅以条件成立的普通 C 聚合初始化规则取未指定函数指针零值。

下表 F01–F07 各自从新夹具开始。每例初始 fc 零值，私有区分配成功时供应各自新零对象。传入 fill 的 sb 为独立题设，s_flags 初值符号 Fkeep、s_root 与 s_fs_info 初值 NULL、s_d_op 为 Dold，s_blocksize=8192、s_maxbytes=1024、s_magic=0x1133、s_op=Kold，Fkeep 与涉及的新标志不重叠，未触及的普通字段带可辨初值。新根与超级块的关联是输入前提。在树入口调用中把 sget_fc 的明确返回作为边界，不推导分配器或上游标志传递。除表内给定的分支外，供应有效 inode 与 d_make_root 的有效非空结果。返回失败的夹具止于相应函数接口，不取失效对象、不调用报告器。

| 案 | 入口与输入 | 作者须记录的分界 |
|---|---|---|
| F01 | init_pseudo(fc,0x4053)，保留零 ctx.ops、零 ctx.dops，继续 pseudo get_tree | 从入参到超级块的魔数来源、默认整表、根安装与外层 SB_ACTIVE、fc.root |
| F02 | 同 F01，init 后仅把 ctx.ops 设为显式供应的 K，K.statfs 指向 simple_statfs，把 ctx.dops 设为 Dnew | K、Dnew 与默认表身份分开，K 由夹具提供。取实际选中成员 |
| F03 | bd_type 的实际初始化器及 pseudo get_tree，新 ctx 来自 init_pseudo | BDEVFS_MAGIC、fc.s_iflags、ctx.ops 与 bdev_sops 全表。若缺活动统计成员，在表检查处终止并记 NO_CALLBACK，返回栏记不适用 |
| F04 | shmem_fs_type 的上下文初始化、shmem get_tree，提供零 sbinfo 和非空根 | 点明 ctx->mode 的写者、根 inode 模式操作数的真正对象、私有指针、shmem_ops 成员与两层返回 |
| F05 | F01 的新根路径，new_inode 返回 NULL | 记录失败前已经赋值的超级块字段、未抵达的写和错误如何传回，区分 fill 与 get_tree 状态 |
| F06 | F04 的新根路径，上下文有效，shmem_fill_super 内的 sbinfo 分配返回 NULL | 标明首个提前返回与哪些字段仍保留初值 |
| F07 | F04 的新根路径，sbinfo、inode 均成功，d_make_root 返回 NULL | 在对 sb 的有效观察期分开记录 root 赋值、清理和 s_fs_info 的最终可见值，以及未发生的外层成功写 |

逐例列原操作数、具体目标对象、所选表与成员、每层返回类型及值、最后合法观察点、未执行分支和上下文/超级块的写前写后。记录 ctx 初始化与 fill 中发生的写，s_iflags、sb_flags、s_flags 分列，符号按各自类型保留。F03 的表检查不产生合成的系统调用返回码。建议在表旁说明 vfs_get_super 遇已有根时省略 fill 的源条件。本组 F 例均供应新根路径。根引用和分配器只作明定的边界。被委托的 inode、分配和 d_make_root 内部副作用均为未建模，夹具只供应本表列出的结果。“保持”须限定在受观察函数体直接写入的投影内。 [LIB L88–101](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/libfs.c#L88-L101) [LIB L45–49](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/libfs.c#L45-L49) [BD L76–82](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/bdev.c#L76-L82) [BD L85–89](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/bdev.c#L85-L89) [SH L291–294](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/shmem.c#L291-L294) [SH L296–306](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/shmem.c#L296-L306) [SH L421–428](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/shmem.c#L421-L428) [SUP L297–304](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/super.c#L297-L304) [SUP L306–310](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/super.c#L306-L310)

### 二、哪些字段得到新值

值模型取 x86-64 普通 LP64 值、64 位 u64 和可表示的有效输入。由原定义求 PAGE_SIZE、NAME_MAX、两个 magic 的值。保留 MAX_LFS_FILESIZE 与标志的对应类型及适用前提。按 struct kstatfs 的声明顺序报 12 个命名成员，数组铺开为 16 个标量位置，含 f_fsid.val[0..1]、f_spare[0..3]。按声明类型记录，不用结构体填充或主机内存布局推断源写。每个位置都须有来源、是否写入、写前、写后、值有无变化。对复写同值与完全没写分别计数。

初值 S 按上述声明顺序将 16 个标量依次设为 101 到 116，Z 将 16 个标量均设为 0。每个单案的输出另起一个 S 或 Z，超级块、dentry、shmem_sb_info 及输出都是题设给定的有效独立对象。C01–C04 均通过指向 shmem_ops 的超级块，dentry->d_sb 与 s_fs_info 指向该案命名对象，s_magic=TMPFS_MAGIC，s_blocksize=PAGE_SIZE。C05、C06 单独直接调用给定回调以分辨操作数，不推断真实挂载状态。C05 的 s_op 取 simple_super_operations，C06 的 s_op 取 shmem_ops。

| 案 | 回调 | max_blocks / max_inodes / free_inodes | 其他输入 | 缓冲 |
|---|---|---|---|---|
| C01 | shmem_statfs | 0 / 0 / 0 | 两门均零 | S |
| C02 | shmem_statfs | 64 / 0 / 0 | 仅块计数非零 | S |
| C03 | shmem_statfs | 0 / 17 / 0 | inode 门内明写零值 | Z |
| C04 | shmem_statfs | 4294967301 / 4294967299 / 17 | 两个容量超过 32 位 | S |
| C05 | simple_statfs | 无私有取数 | s_magic=0x52，s_blocksize=8192 | S |
| C06 | shmem_statfs | 103 / 106 / 37 | s_magic=0x77，s_blocksize=8192，块数及 inode 总数与 S 的对应初值相同 | S |

对 C06 的三项配额分别核输入、写前和写后值，给出哪些语句产生等值写。报告实现中注释对零的描述须与输入缓冲实际初值对照。逐案回答 f_type 的来源、块大小的来源、计数参与条件、各容量和备用字段是否保留，以及实际的函数返回。不得从 f_blocks 推算未写的 f_bfree 或 f_bavail。 [LIB L28–34](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/libfs.c#L28-L34) [SH L159–176](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/shmem.c#L159-L176) [SH L101–104](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/shmem.c#L101-L104) [SBI L33–39](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/shmem_fs.h#L33-L39) [STAT L8–21](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/statfs.h#L8-L21) [FSID L79–83](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/posix_types.h#L79-L83)

连续序列使用具名输出 L、R 与独立 dentry 对象，每步沿用上一步实际结果。只在序列开头把 L 初始化为 S、R 初始化为 Z，后续不重置。输入名指上表同一 reporter 和配额，忽略单案的缓冲初值栏。P01 按 C04(L)、C01(L)、C05(L)、C03(L) 的次序调用。P02 另起 L、R，依次 C02(L)、C04(R)、C06(L)、C01(R)、C05(L)。每步同时给 L 和 R 前后向量、写点与返回，核互不相干的另一缓冲。给单案、每条序列和六个单案加九步的总计，注明分母。F 组初始化赋值另表，不并入报告函数写量。

A 路按活动源语句顺序沿具体对象读写，保留原句位置、目标字段、来源、前值、后值和是否等值。B 路从同一份初值和源码独立建立两种报告器的逐字段所有者、开关和保留规则，以覆盖掩码构建整份输出，再从独立开关及语句定位推回赋值次数、访问次序与等值数。对 F 组，B 从完整类型表、显式初始化和成功/提前返回前缀独立建立绑定及字段所有者，再对照 A 的调用顺序。B 单独解析其输入和原始源码，不读取 A 的中间表或以 A 的输出初始化。比较 F 各层身份/返回、C 与 P 各步的 16 槽向量、逐语句写、值变、等值写、保留槽和终点。两法不一致时先查固定原句与输入。所有数解均由未来作者产生。

### 三、两张可独立读回的图

分别在 facts-and-boundaries.yaml 放结构化 A 图，在 kernel-superblock-statfs-paths.dot 放 B 路真实有向边。只画 shmem_statfs 的四组合 C01–C04。六个节点为 E（三个无条件写）、B（测 max_blocks）、WB（写 f_blocks）、I（测 max_inodes）、WI（按序写 f_files 和 f_ffree）、R（return 0）。七条定向边按 E→B、B→WB、B→I、WB→I、I→WI、I→R、WI→R 排序。每个图都携带独立的六节点定义、七边端点、条件、取数位置、源对象、边关联动作和返回终点。DOT 须有物理语法节点与边，正文表或注释不能代替有向边属性。

每图四案乘七边共 28 个显式坐标，以 case、edge、src、dst 为键。给实测操作数、前驱是否抵达、判定真假或不适用、穿越次数、若为零的原因、动作实际写数及目标身份。一个节点的动作在首次进入时计一次，E 的三写记为入口动作。用节点序列和边次数分别核算，避免共用前缀双计。保留零格，区分源节点未访与已访但另一分支成立。图内独立列出每案路径及返回点，并给各自的 28 格总数、正格、零格、总穿越数与样本同口径数。选 C02、C03 的 14 格为交叉样本，逐格在证据中给两图各自物理坐标行、摘要与复算。两图都冻结后，evidence.md 头部登记两件实际 Git Blob 与 SHA-256 短 12、字节、LF、节点/边/坐标/样本/终点的精确行段。用文本解析逐边核方向与属性，无需渲染。独审从两份原图分别重建全部 28 格、两案样本、各终点与逐案汇总。

## 固定分支和金丝雀

技术源码取完整 refs/remotes/origin/time 的提交 a039d9803ade。refs/remotes/origin/master 当前为 265f8a5a04cd，与 time 在两处同 Blob。历史 source-master 的 refs/heads/master 为 e8e60cd19540。选项行前两者为 -m64 -mcmodel=kernel -fno-pie -fno-pic，历史为 -m64 -mcmodel=large -fPIE。panic 的 CPU ID 行前两者调用 smp_processor_id()，历史调用 raw_smp_processor_id()。MANIFEST 从三个提交各提原行、原 Blob 与两点命中/不命中，列清历史配对和当前 direct 的实际结果。P9 第七条在当前 direct 的两处同 Blob，不能凭这两行辨认 direct 与 time。真实分支身份按完整 ref、提交与树核定。 [TC1 L41–41](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L41-L41) [MC1 L41–41](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/scripts/options_flags.cmake#L41-L41) [HC1 L40–40](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/scripts/options_flags.cmake#L40-L40) [TC2 L79–79](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/debug/panic.c#L79-L79) [MC2 L79–79](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/debug/panic.c#L79-L79) [HC2 L79–79](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/debug/panic.c#L79-L79)

## 出典、字节与历史账

本任务适用 agent-workspace/tasks/00-gpt-task-protocol-v2.md 全部十三条。六个 P2 原文窗只能在 evidence.md 各出现一次。指定的六个函数、精确行段和设计时复核的原字节数据见 quote_windows。每个引文标签写 VERIFIED 加路径和函数名，遵守协议规定的方括号格式。原始行按完整 LF、TAB、空格逐字复制。在每个标签后紧跟代码块，块内为该定义体内 1–5 行原文。MANIFEST 逐字引用实际 conventions 第 1 节第 2 条，填写 P1–P13 的适用性、证据与限制，P6 填 verified_claims、quotes_reconfirmed、downgraded_to_inferred。逐窗从实际文件 Blob 按边界重新切片，核前后行、原文件的 Git Blob 与 SHA-256 短 12，以及窗口含完整行尾的 SHA-256 短 12、字节、LF、TAB。其余五件用相对路径指向证据中的实际行。分别统计六件中的标签数、回源相等数、失败数，作者目标 6/6/0，独审只能按亲自复核值填写。函数定义、有效写、注释、类型声明、数值提供者与导航范围需各有正好覆盖使用点的源行，每件的元数据只列本件实际消费的原字节。

206 六件按固定执行提交重开。记录已读用途，尤其从 D206 原物理行和 I206 具名原笔分别读冻结与后决。I206 是 206 裁定外层逐字嵌入的独立原稿。正式 207 作者从 G00 时的实际发布提交取 277、本次裁定外层和检查点，验证嵌入原笔与短摘要，再由真实字节寻找外层行号，逐行登记 I206 与外层两种定位。设计时私有原笔位置不能充作已发表链接。同一 release 中的三个文件均按实际提交、Blob、原行及范围摘要登记。每个公开固定源码链接指向可重开的短提交。每件反查每个行锚与本件的来源范围。源行需含 LF 的摘要、字节、LF 与窄用途，宽导航和使用点分别登记。部分重叠或文件名相同不能通过。对照真实源码条件保留注释与活动语句的区别。

D206 L556–622 的 67 项当时已闭，L624–625 的两项当时开放，L627–681 的 55 项继承技术待证，L683 是 U206-01。I206 L251–375 有 125 个独立全 ID 后决，与 D206 逐项一一对齐，对 L318–319 的两项另加签闭时点。每项保留原全 ID、当时分类、原状态键名和逐值（含空值、原字面类型）、原作者/签署人、来源的实际物理行和含 LF 摘要、证据、授权及逐项重开条件。可按固定原件窄行逐项引用已有长证据，与当前分类和后决分别存放。当前表示不得把历史状态覆盖为统一的 CLOSED 或 UNRESOLVED。D206 L685–692 八组纠正、各历史 frozen_author 和各次具名裁定须可沿具名原件中的实际字段路径重开。U206-01 七个见证、同一构建/装入对象/注册表和身份顺序证据与 Owner 另授的重开门独立沿用。U205-01 和其余 54 项各按原门保留。

207 另立 MyOS2:207:U207-01，待证同一构建与活动对象上的实际报告。逐项登记证据门和授权门，包括实际使用的构建与装入对象、同一 dentry、超级块及 s_op 成员、shmem 时 s_fs_info 与配额全值、调用先后、同一输出地址与此前初始化、调用前后完整可解释的有效字段及返回。运行与字节级 ABI 主张另需可解释布局及关联证据。附至少三个指向两路实际结果的普通值见证，含 F03 的表资格终点、C03 或 C06 的等值写及 P01 的复用步骤。仅 Owner 独立授权取得相应资料后按证据范围重开。承接 69/0/56、增加这一项时作者冻结为 69/0/57，共 126 个唯一 ID。作者不签闭待证，不预写 207 独审结论或其后决数。

## 六件与验收

在 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/ 仅交以下六件。每件均有协议元数据、作者真实身份/档位、日期时区、固定提交、实际输入和原行定位、状态、限制及本件未结。Markdown 用 YAML 前置区，YAML 直接含元数据，DOT 文件头注释可独立解析。表格、证据与账本相互指向冻结后的真实行号，避免复制不会自动校对的总数。

| 文件 | 必须可复开的内容 |
|---|---|
| MANIFEST.md | 六件职责、对象版本与局部用处，实际 G00、负责人及阶段、P1/P6、两路重算总数、冻结账和后续验证门。避免自引用文件摘要循环。 |
| kernel-superblock-statfs.md | 给维护者的读法，说明调用资格、谁提供 magic/块大小、容量门与保留语义，F01–F07、C01–C06、P01/P02 的独立实值和边界。 |
| facts-and-boundaries.yaml | A 的类型与字段来源表、全案和连续状态、写事件、结论边界和可解析的 A 图。 |
| kernel-superblock-statfs-paths.dot | 可独立取数的 B 路初值、字段掩码、各案及步骤记录、图节点、有向边原属性与每案包括零值的坐标。 |
| deferred-findings.yaml | 125 条原冻结与原审绑定的全 ID、八条字段补正关联、本次新增待证的证据与权限门，分别统计 206 作者冻结、206 具名审后和 207 作者冻结。 |
| evidence.md | 六个原文窗、双金丝雀、两图冻结取数头、交叉抽样、双路逐案复读、来源逐件反向校验、原历史与新证据的定位。 |

作者先凭原生派单亲取首次 G00。对 207 实时查询四个完整 ref（lead、exec、time、direct master）、原 PR16 与 PR17 的 head/base/开放状态及讨论至空页，查发表锁、已存原回执、旧树与六个路径空前置。记录每类分页含空页、每个现有标记和不存在项的证据。206 作者发表后原证据有 473 个正标记、725 个负探针，PR16 issue 43/0，reviews 1/0，PR17 issue 100/100/100/100/14/0，reviews 30/0，两个 inline 均止于空页。exec 旧非树对象从 2560 到 2566。此处只作追溯。207 使用 206 裁定及 277 发表后的实际基线和当时全量分页。

执行时静态核 G01–G03，逐件用冻结成品复读每个数字与引用。新作者仅向 X16 交本人私有六件和签署自检。在 G01–G03 自检中记录所用的分支和出处、两路实算及成品回读，闸门以现行工作令和正式发令为准。令牌、账户额度、重置窗口与重试仅按各席真实可见数据记账，不可见处分列为不可得。X16 独占协调及远端发布，以已核的 expected-head、force=false、唯一原 PR17 具名回执办理。裁定与下次合同时在原 PR16 留导航并核原 PR17 发布记录。检查候选层、实际执行提交、活动与固定 Contents、Git Blob 和原 API 字节，逐旧路径核非树对象集与不变字节，两个 PR 讨论分页读至空页并定位唯一预期回执。作者从本人原处另轮亲取实际 G04 后 STOP_WRITING，主线验收待独审。随后由另一个真实 gpt-6.2-astra / max 专席独立重开原件复算、签署独立技术和正式裁定以及 D00。X16 按实际裁定接续 208 设计并同轮发表、回读。人员绑定、获取 G00、候选冻结、远端提交和 G04 各用自己的实际记录。

按 P9 编号逐条写明可做的静态对应检查。1 核 P1 零命中。2、5、13 核定义内引文、实际数和六个强制窗。3、4、9 核来源和符号存在、行数及消费位置。6 核外引与检索句柄。7、8 核三种分支观测以及 conventions 原句和 read_channel。10 在无代码改动时标明不适用。12 在采用正常六件交付时标明不适用。11 核交付用语与阶段一致。13 项整体状态须据实。输出上限为本合同列定的六件，无额外代码。

阶段 2 仅固定文本、原字节和普通值。完整本地 P9 与项目运行均为 NOT_RUN。只在现有订阅内工作。项目程序、项目脚本、预处理、编译链接、Graphviz、QEMU、实机、真实 I/O 和安全测试均在本批范围外。完整本地验证未做时，独审可给有界静态结论，正式上限 PASS_PENDING_LOCAL。材料缺口依实际可退 RETURN_DOCUMENTATION。本合同列出的数解任务属于未来作者和独审。

63 号原令要求每次操作均留实际重试、等待与回读记录。“GitHub暂态异常不因一次失败直接停工；先核远端是否已写成，再按63号间隔重试，通常首次加三次。保持expected-head/force=false；未知并行写入不覆盖。记录实际重试和回读结果，不能把工具缺失推断成没有仓库权限。”

设计签署　MYOS2-LEAD-002-CODEX-DESIGN-207，01a28ca5-8194-7e50-b2fe-e7b4732d93ce，gpt-6.2-astra / max，UNATTESTED。MYOS2-A-X16 为唯一协调与发表人。
