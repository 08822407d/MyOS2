---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212
batch: 212
record_type: successor_contract
evidence_class: 固定源码、原始回读、采纳的独审原笔和有界设计输入
produced_by: MYOS2-LEAD-002-CODEX-DESIGN-212
authored_by: MYOS2-LEAD-002-CODEX-DESIGN-212
design_task_id: 01a28ddc-94df-7b40-8325-921c06b98a60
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
author_assignment: UNASSIGNED
independent_review_assignment: UNASSIGNED
first_G00: NOT_TAKEN
result_directory_state: NOT_CREATED
exec_parent_short12: 65bdd0f9361d
source_pin_short12: a039d9803ade
base_snapshot: time @ a039d9803ade
phase: 2
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
design_P6: 0/0/0
design_new_topic_execution: NOT_STARTED
owner_turn: 01a28dbb-f36d-7af1-837b-1b74b87df415
prior_cadence_turn: 01a277b3-3e3d-7212-8fe0-8889d75dea13
adopted_211_sha256_short12: 71fd23fdcca5
window_accounting:
  before_211_publication_readback:
    five_batch: 0/5
    X16: 10
    handover: 10/20
  after_211_and_282_readback:
    five_batch: 1/5
    X16: 11
    handover: 11/20
  after_215_and_216_readback:
    five_batch: 5/5
    X16: 15
    handover: 15/20
    stop_before_author: 216
inputs_read:
- mykernel/block/bdev.c
- mykernel/fs/vfs/inode.c
- mykernel/fs/vfs/libfs.c
- mykernel/block/genhd.c
- mykernel/include/linux/block/blk_types.h
- mykernel/include/linux/block/genhd.h
- mykernel/include/linux/block/blkdev.h
- mykernel/include/linux/fs/fs.h
- mykernel/include/linux/kernel/types.h
- mykernel/include/linux/kernel/asm-generic/int-ll64.h
- mykernel/include/uapi/asm-generic/int-ll64.h
- mykernel/include/linux/kernel/kdev_t.h
- mykernel/include/uapi/linux/stat.h
- mykernel/lib/list/double_list.h
- mykernel/lib/list/double_list_macro.h
- mykernel/lib/list/double_list_types.h
- mykernel/include/uapi/linux/stddef.h
- mykernel/include/linux/kernel/asm-generic/rwonce.h
- mykernel/include/linux/compiler/myos_debug_option.h
- mykernel/lib/list/double_list.c
- mykernel/fs/vfs/super.c
- mykernel/fs/vfs/fs_context.c
- mykernel/drivers/base/devtmpfs.c
- mykernel/fs/vfs/namespace.c
- mykernel/include/uapi/asm-generic/errno-base.h
- mykernel/include/linux/kernel/err.h
- mykernel/fs/vfs/dcache.c
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
- agent-workspace/lead/MYOS2-LEAD-002/281-kernel-devtmpfs-mount-context-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-MOUNT-TREE-PATHWALK-210-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-19-mount-tree-pathwalk210-reviewed-devtmpfs-mount-context211.md
- agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
- agent-workspace/tasks/00-gpt-task-protocol-v2.md
- agent-workspace/conventions.md
- agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md
- agent-workspace/lead/MYOS2-LEAD-002/61-user-inode-init-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/62-user-fat-superblock-binding-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/83-user-block-io-consumption-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/251-kernel-device-number-fields-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/277-kernel-superblock-statfs-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/278-kernel-tmpfs-inode-creation-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/kernel-devtmpfs-mount-context.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/kernel-devtmpfs-mount-context-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/kernel-mount-tree-pathwalk.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/kernel-mount-tree-pathwalk-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fs-type-registry-206/deferred-findings.yaml
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FS-TYPE-REGISTRY-206-review.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/deferred-findings.yaml
- snapshots/window-206-210/round-206/reviewer-notes/original.md
- snapshots/window-206-210/round-210/reviewer-notes/original.md
- snapshots/window-211-215/round-211/reviewer-notes/original.md
- snapshots/window-211-215/owner-resume.bound.json
- snapshots/window-211-215/owner-resume.json
- snapshots/window-211-215/resume-check.json
- snapshots/window-211-215/roles.md
- snapshots/window-211-215/round-211/state.json
- snapshots/window-211-215/round-211/package.json
- snapshots/window-211-215/round-211/dispatches/design.json
- snapshots/window-211-215/round-211/review-handback.json
- snapshots/window-211-215/round-211/after-exec/verified.json
- snapshots/window-211-215/round-211/after-exec/objects/verified.json
- snapshots/window-211-215/work-211/author/author-g04.json
- snapshots/window-211-215/round-211/author-stop.json
personal_guidance_ranges:
- 1. lead/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md L1–610 SHA-256 199d80aca4e3
- 2. lead/agent-workspace/README.md L1–52 SHA-256 3eacc59b473a
- 3. lead/agent-workspace/conventions.md L1–63 SHA-256 78cf52c177ed
- 4. lead/agent-workspace/tasks/00-gpt-task-protocol-v2.md L1–117 SHA-256 3a38f239f4a8
- 5. lead/agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md L1–108 SHA-256 87611ad53e68
- 6. lead/agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md L1–41 SHA-256 9fbdaf9a174b
- 7. lead/agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md L1–45 SHA-256 3c4665950f27
- 8. lead/agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md L1–79 SHA-256 a60f26834a71
- 9. lead/agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md L1–68 SHA-256 4170527390d2
- 10. lead/agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md L1–58 SHA-256 e2f8e1ad062d
- 11. lead/agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md L1–65 SHA-256 256e51a561a5
- 12. lead/agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md L1–68 SHA-256 94610f2cbccc
- 13. lead/agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md L1–140 SHA-256 b48ecd092860
- 14. lead/agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md L1–59 SHA-256 078c013e797e
- 15. lead/agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md L1–67 SHA-256 15df133f06ce
- 16. lead/agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md L1–122 SHA-256 5663f6a293fe
- 17. snapshots/guidance/Meta-Agent/016ab9422da4/reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/06-independent-design/49-common-guidance-1.1-r10.359-release.md
  L1–17 SHA-256 747381e11a89
- 18. snapshots/guidance/Meta-Agent/590e4eb16508/reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/04-pack.md
  L1–35 SHA-256 d93ef66c34dc
- 19. snapshots/guidance/Meta-Agent/590e4eb16508/reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/05-distribution.md
  L1–33 SHA-256 2895ff5b585b
- 20. snapshots/guidance/Meta-Agent/b234c6c91a2e/current/behavior-guidance-entry.md L1–49 SHA-256 b6f90a7ded46
- 21. snapshots/guidance/Meta-Agent/b234c6c91a2e/agent-guidance/model-registry.md L1–94 SHA-256 d028276fd654
- 22. snapshots/guidance/Mnemosyne/273f02080353/README.md L1–44 SHA-256 6470d9888f7e
- 23. snapshots/guidance/Mnemosyne/273f02080353/commands/receive-mnemosyne-handoff.md L1–86 SHA-256 27c9c8ae49f3
- 24. snapshots/guidance/Mnemosyne/273f02080353/current/human-approved-spec.md L186–205 SHA-256 6565dda20b88
- 25. snapshots/guidance/Mnemosyne/273f02080353/notes/registries/project-research-display-name-registry-v0.1.md L445–595 SHA-256 44623fc0b5cd
- 26. snapshots/guidance/review-kit/README.md L1–19 SHA-256 2022395d8ee4
- 27. snapshots/guidance/review-kit/archive/agent-guidance/norm-candidates/README.md L1–94 SHA-256 8a04c2610fe0
- 28. snapshots/guidance/review-kit/FULL-RULES.md L1–572 SHA-256 c875594cc212
frozen_inputs:
  211_exec: 65bdd0f9361d
  211_parent: 70ec23a6e021
  211_author_P6: 6/6/0
  211_review_P6: 6/6/0
  211_frozen_bytes: 2466080
  211_original_review: 71fd23fdcca5
  211_author_stop: '2026-12-19T18:18:23.024096+08:00'
  210_published_with_281: 5e5f8bf45a27
next_release_inputs:
  AD211: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211-review.md
  K211: agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-19-devtmpfs-mount-context211-reviewed-block-device-inode-lookup212.md
  C282: agent-workspace/lead/MYOS2-LEAD-002/282-kernel-block-device-inode-lookup-contract.md
  version: 须以 X16 的实际发表及回读补定；本合同生成时尚无发表提交。
open_questions:
- R210-03 的 T/E 两套漏窗和旧 M 全部物理消费点。
- R211-01 的自动变量赋值、类型和受影响的两份逐案/图统计。
- R211-02 的直接常量、五处源角色、两套可逆取样与 W03 的实际失败条件。
- R211-03 的历史决策原词、原键、原签与发表层。
- 61 项历史技术待证和唯一新增 U212-01 均按各自授权与运行证据门。
source_index_format: 每行依次为 commit（或私有原笔）、Git Blob 短12、原始 SHA-256 短12、字节/LF、真实路径、用途。物理窗逐项列 起止行:字节/LF:含行尾 SHA-256 短12。私有治理原笔按全件指纹，公开复开独审用同版采纳件的精确嵌入。
source_versions:
  BD: a039d9803ade | 8f675b9d5573 | 3f5fe8bc1c48 | 9504/383 | mykernel/block/bdev.c | 块设备容器、回调表、全局、对象构造、挂号、不打开查找
  IN: a039d9803ade | a8dd59c50412 | 02595a62dbee | 9874/394 | mykernel/fs/vfs/inode.c | 初始化、分配、尾插、条件顺序、ilookup、iput
  LIB: a039d9803ade | 42abf318e5f1 | e3f01f1e2668 | 6781/276 | mykernel/fs/vfs/libfs.c | 伪文件系统选择操作表、根 inode 的实际初值与注释
  GH: a039d9803ade | 605a982b099a | 4ef990e4073b | 4742/203 | mykernel/block/genhd.c | 给定设备号的正常调用点、queue 与 part0 先后
  BT: a039d9803ade | a376f0aed591 | 7b9303e8ab77 | 17648/543 | mykernel/include/linux/block/blk_types.h | 块设备的字段类型及其归属
  GHDR: a039d9803ade | 6d9b3ba5295b | 4e3a69a47149 | 8712/291 | mykernel/include/linux/block/genhd.h | gendisk 的编号、part0 与队列
  BH: a039d9803ade | 2bf5d205c993 | 91f5d842c6f9 | 42329/1314 | mykernel/include/linux/block/blkdev.h | 三个接口的函数声明
  FS: a039d9803ade | fe527991618b | a05313d1cfc5 | 121597/3508 | mykernel/include/linux/fs/fs.h | inode、superblock、回调槽的实际字段类型
  KT: a039d9803ade | ef531baa8317 | 455ddf978d1c | 6524/240 | mykernel/include/linux/kernel/types.h | dev_t、ulong 和 uint8_t
  KI: a039d9803ade | 101d49bbd30f | e169e4f1c4f8 | 906/41 | mykernel/include/linux/kernel/asm-generic/int-ll64.h | u8、u32 底层别名
  UI: a039d9803ade | 14802a5ae5f4 | 99eec9bd74a3 | 874/38 | mykernel/include/uapi/asm-generic/int-ll64.h | 无符号字符、无符号整数声明
  KD: a039d9803ade | bf05dd06471e | 36d955513261 | 2075/82 | mykernel/include/linux/kernel/kdev_t.h | 内核设备号的宏与位宽参数
  STAT: a039d9803ade | b5e64e382942 | 87110b99a8a1 | 7595/188 | mykernel/include/uapi/linux/stat.h | S_IFBLK 直接常量
  LIST: a039d9803ade | 6e3e1aa8e724 | b6922e81da76 | 19400/694 | mykernel/lib/list/double_list.h | 初始化、有效环的尾插、计数字段
  LM: a039d9803ade | 985a8262e578 | 388692fb26f5 | 13145/352 | mykernel/lib/list/double_list_macro.h | 容器遍历、锚比较、更新顺序
  LT: a039d9803ade | 2ef93df3fe63 | d457017a2713 | 309/17 | mykernel/lib/list/double_list_types.h | 链结、头、嵌入锚和 count 的型别
  CONT: a039d9803ade | c183d8b445e6 | b8e9b13ee928 | 2064/59 | mykernel/include/uapi/linux/stddef.h | 按声明成员恢复不同的包含对象
  ONCE: a039d9803ade | 43007188d892 | 91796959785e | 3099/91 | mykernel/include/linux/kernel/asm-generic/rwonce.h | 正常文字路径上的 WRITE_ONCE 写
  DBG: a039d9803ade | bae21b81b371 | e2ec4a998830 | 359/18 | mykernel/include/linux/compiler/myos_debug_option.h | 有无定义 DEBUG 与前缀
  LC: a039d9803ade | 3b9ab682a5e3 | 555e8cba7a55 | 48/1 | mykernel/lib/list/double_list.c | 定义翻译单元的两条物理行，第二行无 LF
  SU: a039d9803ade | d8d765e21488 | 68baa3133745 | 13312/474 | mykernel/fs/vfs/super.c | 新题的链头初始化和旧题的局部赋值
  FC: a039d9803ade | 8fdecb94947a | f34e8fee24b9 | 4794/180 | mykernel/fs/vfs/fs_context.c | 旧题栈帧、初次赋值、私有分配和错误返回
  DEV: a039d9803ade | 633678e473c0 | 56803d8e838f | 9781/445 | mykernel/drivers/base/devtmpfs.c | 旧题读取全局挂载的超级块并写局部变量
  NS: a039d9803ade | a4b265167e99 | 61a03064d70e | 18554/689 | mykernel/fs/vfs/namespace.c | 旧题引文、包装调用与返回
  ENO: a039d9803ade | 8705e60aee51 | 14ba3fde1b5a | 1665/42 | mykernel/include/uapi/asm-generic/errno-base.h | 旧题数值常量直接定义
  ERR: a039d9803ade | 7cef4a3857f9 | 857d62af480e | 1620/71 | mykernel/include/linux/kernel/err.h | 旧题数字到错误指针、判断和强制转换
  DC: a039d9803ade | eca8e13627fa | c6d0e71c1642 | 10660/424 | mykernel/fs/vfs/dcache.c | 旧 211 五处角色冲突所引原函数体
  OPT: a039d9803ade | 6019436417ad | 67d64e8ae02f | 2658/84 | mykernel/scripts/options_flags.cmake | time 条件、配置与金丝雀
  PAN: a039d9803ade | 2e9d5b195559 | 08104a5fa836 | 6472/213 | mykernel/debug/panic.c | time 金丝雀
  DOPT: 265f8a5a04cd | 6019436417ad | 67d64e8ae02f | 2658/84 | mykernel/scripts/options_flags.cmake | 直接或历史 master 的金丝雀
  DPAN: 265f8a5a04cd | 2e9d5b195559 | 08104a5fa836 | 6472/213 | mykernel/debug/panic.c | 直接或历史 master 的金丝雀
  HOPT: e8e60cd19540 | 69f129d529fe | fb42dce04a4a | 2546/78 | mykernel/scripts/options_flags.cmake | 直接或历史 master 的金丝雀
  HPAN: e8e60cd19540 | a66882bf491d | 45f2862ffa29 | 6476/213 | mykernel/debug/panic.c | 直接或历史 master 的金丝雀
  C281: 5e5f8bf45a27 | 1d692a452496 | dc5544fabf08 | 101783/1034 | agent-workspace/lead/MYOS2-LEAD-002/281-kernel-devtmpfs-mount-context-contract.md
    | 上一轮真实发表的合同、主审或检查点
  AD210: 5e5f8bf45a27 | ebb1b27b39db | cc288591642e | 58267/498 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-MOUNT-TREE-PATHWALK-210-review.md
    | 上一轮真实发表的合同、主审或检查点
  K210: 5e5f8bf45a27 | d800d453a732 | 2e4a0b359df8 | 10855/172 | agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-19-mount-tree-pathwalk210-reviewed-devtmpfs-mount-context211.md
    | 上一轮真实发表的合同、主审或检查点
  WO: 5e5f8bf45a27 | ddc6117ded77 | 199d80aca4e3 | 90690/610 | agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md | 本次生效规约
  PRO: 5e5f8bf45a27 | ebb0e304cf48 | 3a38f239f4a8 | 10239/117 | agent-workspace/tasks/00-gpt-task-protocol-v2.md | 本次生效规约
  CONV: 5e5f8bf45a27 | ca21465d1319 | 78cf52c177ed | 6041/63 | agent-workspace/conventions.md | 本次生效规约
  RETRY: 5e5f8bf45a27 | 2dd70d822b3b | a60f26834a71 | 6281/79 | agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md | 本次生效规约
  C61: 5e5f8bf45a27 | 000305730909 | 9768fd753666 | 12207/119 | agent-workspace/lead/MYOS2-LEAD-002/61-user-inode-init-contract.md | 已有调查范围，用于去重
  C62: 5e5f8bf45a27 | b88c1bc519fe | 1792812f16f2 | 10496/173 | agent-workspace/lead/MYOS2-LEAD-002/62-user-fat-superblock-binding-contract.md
    | 已有调查范围，用于去重
  C83: 5e5f8bf45a27 | 268de75f8285 | a166d227db86 | 11503/105 | agent-workspace/lead/MYOS2-LEAD-002/83-user-block-io-consumption-contract.md |
    已有调查范围，用于去重
  C251: 5e5f8bf45a27 | 09d94413b4d8 | 1af29e9f1ae5 | 40217/396 | agent-workspace/lead/MYOS2-LEAD-002/251-kernel-device-number-fields-contract.md
    | 已有调查范围，用于去重
  C277: 5e5f8bf45a27 | b83b372700b6 | 01d073fd97c1 | 44688/514 | agent-workspace/lead/MYOS2-LEAD-002/277-kernel-superblock-statfs-contract.md
    | 已有调查范围，用于去重
  C278: 5e5f8bf45a27 | 8d11722107db | 3713126bfad7 | 60743/496 | agent-workspace/lead/MYOS2-LEAD-002/278-kernel-tmpfs-inode-creation-contract.md
    | 已有调查范围，用于去重
  M211: 65bdd0f9361d | 1a592853bca7 | a42eadf6e0c5 | 47183/94 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/MANIFEST.md
    | 本人用于追溯的既有冻结件
  T211: 65bdd0f9361d | a2d750fa3fcf | 4a4dadf7ee4a | 70296/115 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/kernel-devtmpfs-mount-context.md
    | 本人用于追溯的既有冻结件
  A211: 65bdd0f9361d | a1ecb03dc01a | eb4fa3201939 | 501130/226 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/facts-and-boundaries.yaml
    | 本人用于追溯的既有冻结件
  B211: 65bdd0f9361d | d2f10770a688 | 33eaec89777a | 522786/230 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/kernel-devtmpfs-mount-context-paths.dot
    | 本人用于追溯的既有冻结件
  D211: 65bdd0f9361d | d9c39d4bd39f | 7614e8786fd1 | 919946/201 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/deferred-findings.yaml
    | 本人用于追溯的既有冻结件
  E211: 65bdd0f9361d | 0963d801fa76 | f97421678849 | 404739/270 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/evidence.md
    | 本人用于追溯的既有冻结件
  M210: 70ec23a6e021 | aedb46fa71ef | 0324c3503e58 | 56765/127 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/MANIFEST.md
    | 本人用于追溯的既有冻结件
  T210: 70ec23a6e021 | ab4a38756d11 | 5bc46dcfb5ae | 55509/124 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/kernel-mount-tree-pathwalk.md
    | 本人用于追溯的既有冻结件
  A210: 70ec23a6e021 | 0f972fef7d0a | bfc5ae2d7877 | 567277/188 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/facts-and-boundaries.yaml
    | 本人用于追溯的既有冻结件
  B210: 70ec23a6e021 | 580b4ee51675 | a53b14814ceb | 581246/184 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/kernel-mount-tree-pathwalk-paths.dot
    | 本人用于追溯的既有冻结件
  D210: 70ec23a6e021 | e92eca9bbbae | 88d0507a6ab3 | 834185/187 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/deferred-findings.yaml
    | 本人用于追溯的既有冻结件
  E210: 70ec23a6e021 | b72b6d861a77 | e8b1d9b41d60 | 351899/270 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/evidence.md
    | 本人用于追溯的既有冻结件
  D206: f0a53e9be8cc | 82d096df3a93 | 18777c307309 | 405453/692 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fs-type-registry-206/deferred-findings.yaml
    | 旧作者格或后决、嵌入署名
  AD206: 70b7e93051d2 | ae0f02fc76c5 | 5e1498cbae0d | 43306/468 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FS-TYPE-REGISTRY-206-review.md
    | 旧作者格或后决、嵌入署名
  D209: c1aa06f3db5c | 688599f4a9fc | 8272de7c57d6 | 519924/1210 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/deferred-findings.yaml
    | 旧作者格或后决、嵌入署名
  I206: 冻结私有原笔 | 私有 | b44527d83335 | 38897/383 | snapshots/window-206-210/round-206/reviewer-notes/original.md | 独审本人冻结原笔，公开复开以同字节嵌入的该批采纳件定位
  I210: 冻结私有原笔 | 私有 | 9e7c827d35ab | 53305/409 | snapshots/window-206-210/round-210/reviewer-notes/original.md | 独审本人冻结原笔，公开复开以同字节嵌入的该批采纳件定位
  I211: 冻结私有原笔 | 私有 | 71fd23fdcca5 | 57983/356 | snapshots/window-211-215/round-211/reviewer-notes/original.md | 独审本人冻结原笔，公开复开以同字节嵌入的该批采纳件定位
  OWNER: 冻结私有原笔 | 私有 | 7395856a83dd | 1723/42 | snapshots/window-211-215/owner-resume.bound.json | 原生本轮及节奏决定
  OBASE: 冻结私有原笔 | 私有 | 7395856a83dd | 1723/42 | snapshots/window-211-215/owner-resume.json | 原处恢复
  RCHK: 冻结私有原笔 | 私有 | 1899c8516232 | 3301/74 | snapshots/window-211-215/resume-check.json | 前任交回及恢复查
  ROLES: 冻结私有原笔 | 私有 | c2bd56d3e9fc | 6452/20 | snapshots/window-211-215/roles.md | 工作范围
  STATE: 冻结私有原笔 | 私有 | d0e8ad1929f2 | 16991/359 | snapshots/window-211-215/round-211/state.json | 采纳、绑定及执行回读
  PKG: 冻结私有原笔 | 私有 | de4bd9f88796 | 486/14 | snapshots/window-211-215/round-211/package.json | 六件及当批任务
  DISP: 冻结私有原笔 | 私有 | cdc11029dc2f | 553/16 | snapshots/window-211-215/round-211/dispatches/design.json | 本人绑定
  RHB: 冻结私有原笔 | 私有 | 63e95b6ab839 | 1960/31 | snapshots/window-211-215/round-211/review-handback.json | 本人独审回单
  G04: 冻结私有原笔 | 私有 | c8ccf6e73b83 | 4063/217 | snapshots/window-211-215/round-211/after-exec/verified.json | 主线发表执行回读
  OBJS: 冻结私有原笔 | 私有 | 6545e50c42a5 | 1857/54 | snapshots/window-211-215/round-211/after-exec/objects/verified.json | 原始 Contents 与 Blob 取回登记
  A04: 冻结私有原笔 | 私有 | 8a3c41dbc7ab | 3871/124 | snapshots/window-211-215/work-211/author/author-g04.json | 同一作者独立回读
  STOP: 冻结私有原笔 | 私有 | 24550a0e9045 | 3816/148 | snapshots/window-211-215/round-211/author-stop.json | 作者停笔
source_ranges:
  BD: 35-38:81/4:cd713a45abfd, 35-59:520/25:965df8e0f173, 42-45:109/4:b4361d81c7e9, 42-50:178/9:c73066ceaae8, 47-50:68/4:f4345cfcfe78, 52-59:210/8:ea1c10d409bd,
    55-58:90/4:e5bf23594499, 76-82:218/7:d7d3483f1f57, 76-91:420/16:ce57e31f9757, 84-91:201/8:29d6cff5a452, 93-97:109/5:f5705b15ae0d, 99-106:213/8:1e52e789052b,
    108-124:539/17:2199502f0c46, 126-149:525/24:541859b8122c, 126-157:693/32:b5eed14c55a0, 138-141:106/4:084f90945e28, 151-157:167/7:bcf6d0cdab82,
    153-155:82/3:5671196eb9e7, 231-250:452/20:796f700f791e, 248-249:28/2:51df7e294e47, 292:33/1:96ac23c7f957
  IN: 85-91:221/7:98794d09e470, 85-113:833/29:08b6d535b7a1, 85-141:1593/57:ea6a01d469cc, 93-104:334/12:06eefc3d715f, 98:19/1:f6f21366d6d4, 106-113:187/8:298de92624c8,
    125-141:487/17:0a031b2f86eb, 143-170:548/28:a829297dbe7d, 212-218:275/7:8a309d9ead87, 234-260:682/27:9c7802c62ead, 240-244:145/5:abd754d84cbc,
    274-290:283/17:ee4e09e5f3a0, 279-282:77/4:a8a12374dd53, 301-320:440/20:21a4c0379690, 332-349:440/18:bb47c35f2de2
  LIB: 40-52:354/13:bd4ab751addb, 40-66:776/27:618a0bd8fd01, 54-66:421/13:d10c7a6af2e7, 69-72:99/4:3047488e89d3
  GH: 106-114:262/9:02207e4df1de, 136-140:103/5:9759c7790fdb, 147-158:308/12:27c60e25ca7e
  BT: 43-52:308/10:76544eb29974, 49-52:107/4:6142546c1693, 62-65:135/4:cd42c20b18b2
  GHDR: 86-96:261/11:c1ae43cf03ca, 103-109:148/7:e3433e8728b0
  BH: 1272-1276:183/5:63b90651a2b0
  FS: 549:21/1:3d76c861ebf5, 561:24/1:8e29a6b20c06, 569:18/1:a79b1bd53699, 581:19/1:e8b91c512118, 615:23/1:cff8e901256c, 1341:27/1:4c733887b2e8,
    1463:42/1:a6133a46f48c, 1986:46/1:f2cf3b90898d
  KT: 29:30/1:a32c679d5e9d, 29-32:99/4:eec5fdd82dc3, 32:33/1:a2c6828d84a9, 105:32/1:b5c8f805b86d, 120:24/1:4d6b0262385c
  KI: 11-19:184/9:b8667f06f3bf, 13-19:144/7:32898b06262b
  UI: 20-21:59/2:fe9f89030706, 20-27:182/8:54017a85a9cc, 26-27:59/2:c6d2ebfc9541
  KD: 7-12:236/6:0e990b9732c0
  STAT: 12:53/1:ea11fa9a222c
  LIST: 138:42/1:f4188c94f278, 147-158:267/12:b6a30c39dbee, 160-168:248/9:7762ec0b4339, 187-197:249/11:ea62bcc46092, 219-223:128/5:675207dbdc2d,
    662-667:158/6:1efbeb0487b6
  LM: 25-27:116/3:e7aac45e9725, 37-38:89/2:764b85bda19e, 70-72:152/3:ef398eb7cbdc, 164-165:81/2:282bb6ffc5d3, 164-176:500/13:7e46bdea3761, 173-176:211/4:958e3b47c6b3,
    346-347:121/2:11f7b518a5bb
  LT: 8-16:116/9:b2fbe231f21b, 14:18/1:b40cc1c285d0
  CONT: 7-13:310/7:48ff776d9088
  ONCE: 54-63:265/10:ecef50d6a358
  DBG: 6-16:235/11:517fd4c67f91
  LC: 1-2:48/1:555e8cba7a55
  SU: 157:35/1:cd971c50115f, 423-429:99/7:469c44cd96ca, 434-436:64/3:530cb38da1d0, 434-452:539/19:80771dc51521, 446:22/1:c7fa0d9cc208
  FC: 57-67:316/11:00ad04746638, 61-67:165/7:d1328f3cb2b1, 65-67:90/3:595791c093c7, 92-105:270/14:40f9b4bb569d, 111-118:135/8:609e3fce674f, 111-123:235/13:082941ca3d64,
    139-150:279/12:e518e6a22b64, 139-154:323/16:89a09140b633, 170-173:162/4:9e162add6d9f, 170-176:210/7:9d3a72f5a1a7, 178-181:150/3:406afd1bd3e5
  DEV: 61-69:173/9:696cb2fd9b4e
  NS: 39-40:89/2:085007f1a844, 166-171:112/6:f3c5bcebcab2, 166-187:500/22:03a86dfac226, 201-210:177/10:b936f405be1b, 205-206:46/2:cae991a46e7d,
    205-210:128/6:2a3d186feb82, 217-223:100/7:42cdb2095641
  ENO: 18:40/1:5ad3c59b34cb, 22:49/1:9f55e9d072e9, 28:43/1:e4a274862462
  ERR: 15:24/1:f8151a101a23, 18-20:92/3:ca7c2d0feeff, 26-39:245/14:ff408ff114c8, 59-63:110/5:c732c89740f1
  DC: 108-129:399/22:de833f38c210
  OPT: 16-23:242/8:04510170d75f, 39-41:97/3:ea09c8ebb59e, 41:42/1:cbbe2a0a6613
  PAN: 79:32/1:fbc05cdd7f27
  DOPT: 41:42/1:cbbe2a0a6613
  DPAN: 79:32/1:fbc05cdd7f27
  HOPT: 40:29/1:c507a180ec1d
  HPAN: 79:36/1:274d8814828a
  C281: 897-915:7218/19:d9b0455909d9, 917-955:15506/39:f73e0a27e470, 926-935:1237/10:c569eb8d9584, 961-984:18539/24:8e4b93051f69, 988-994:5806/7:f52f21f30773,
    988-1009:8580/22:128df1eba066, 1020-1030:6633/11:8a125fc461c8
  AD210: 297-307:8411/11:ecbeccc1519e, 305-307:2904/3:4452945ab26e
  K210: 1-30:1924/30:e5b79df31893
  WO: 1-6:200/6:93c37fc61706, 515-610:17970/96:86d337d07935
  PRO: 34-53:2050/20:4bd9afd39d46, 34-65:2773/32:7d1dc67d8e7a, 55-65:722/11:f3b00d9d6555, 67-69:179/3:8bb8b1d7e473, 67-91:2238/25:a7df40e0c329,
    71-91:2058/21:2b8413e1e6c0, 92-117:2573/26:243faf4d3be1
  CONV: 5-9:1031/5:42e426bb6bf2, 6:196/1:35a326e1d050, 13-24:400/12:408bf5d708ad
  RETRY: 1-79:6281/79:a60f26834a71, 40-56:1605/17:3658429a82fb, 73-77:750/5:4b20a3a04946
  C61: 85-107:3291/23:f74f44540fcc
  C62: 110-141:2259/32:36bd0d24f2e2, 124-141:1296/18:fece5c9ee7a6
  C83: 64-88:4146/25:aff8e6c878b5
  C251: 260-269:1083/10:c221f18e4ab7, 285-287:1414/3:b008a9c7c238, 309:116/1:15906ccaa05d, 318:272/1:854bc1a86ac1
  C277: 426-444:4471/19:684d7d34853a
  C278: 385-400:7452/16:3eb357a46fd1
  M211: 33-44:7061/12:e8315a1dd19b, 51-60:36092/10:aa01c9e352dd, 69-81:850/13:24528cfe4223, 69-94:1672/26:a8c4f8e23541
  T211: 34-36:36173/3:9973b9be353b, 69-91:6146/23:40e271a2e42f, 105-113:12858/9:9a1bc814768c, 110-113:5235/4:4fc92dd265f0
  A211: 32-49:85867/18:7a70d6a4db77, 48:90/1:3a316bc703c1, 52-71:177288/20:693c8e673e65, 53-71:177281/19:58f8a3eee2a8, 54-55:11591/2:aa04393ef876,
    58:19516/1:8db961d64f70, 123:1102/1:3e9d0046ed33, 154-155:1385/2:cbfe999a0e68, 154-226:121209/73:77514a246eac, 173:573/1:71686a7c53f7, 205:4518/1:8927eb90437d,
    208:2718/1:1157f84b08c4
  B211: 33-53:86033/21:bb8a776dd8ce, 52:93/1:76790e7ab854, 56-75:177348/20:d9e97b15865d, 57-75:177338/19:509003463184, 58-59:11597/2:f84e16f63b6c,
    62:19519/1:e45c44152b3f, 127:1101/1:bb9f695a01e1, 149-153:3674/5:6ac518132033, 149-230:143351/82:98211e40372b, 200:5375/1:7d101b7e4bca, 227:3217/1:1de01ec7a6a2
  D211: 39-178:504947/140:69efd5204506, 176-182:4740/7:5d4e10de4d32, 179-201:107111/23:f88629023587, 184-201:105273/18:824dd07269fb, 193-194:3922/2:ed80e1a0e997,
    193-201:57148/9:e76fe7e176c9, 201:27090/1:21e8c5561356
  E211: 34-47:229129/14:93f68b4f937d, 39:11192/1:9179f47e6703, 46-47:104290/2:4aa4dafac051, 53-125:1803/73:903af897d5c3, 140-151:540/12:7538154fe867,
    157-183:48008/27:88562d7558ae, 189-215:48008/27:018782566149, 219:394/1:f68444415db6, 245-255:17516/11:d3b9ef7026c5, 247-255:17374/9:72e6d43aa5f3,
    252-255:5527/4:8e1e50c227a6, 257-270:11082/14:0862f173c473
  M210: 32-35:17773/4:7fea70fb343a, 46-48:19706/3:27a95f86cfcf, 73-93:952/21:f1fa84ec2127
  T210: 32-34:25905/3:2cf0abfb77d3, 34:16168/1:8c25d4f9c37e, 53:691/1:b8bc96d372a9, 62:1241/1:e0f57ba43b93, 64:967/1:169cad34033c, 85:1422/1:15dee3313e8e,
    122:1844/1:52345f400e04
  A210: 42-77:142930/36:d0180993dc26, 43-46:18040/4:94b91b9aa529, 57-76:108777/20:0b6fd63acb2b, 98-104:263/7:99901d1e413a, 115-178:91064/64:c18da7cb9e10,
    183:258/1:e5b82cacec22, 188:3375/1:79013eed5eb3
  B210: 42-77:143038/36:846ef2b1909e, 43-46:18052/4:bb04466afc30, 57-76:108837/20:dee33b205dca, 97:261/1:f5d87aaa5915, 102-184:109641/83:bdfe44fafc32
  D210: 39-174:737893/136:5a743753d889, 175-187:68953/13:3dc52850cd5a, 184:2321/1:1d326ad1633d
  E210: 32-34:79046/3:f1976d769900, 34:70625/1:4946da4e6ce3, 47-48:81742/2:a696bc652ab3, 66-134:2220/69:baf35e35af57, 200-223:39515/24:e225b448440b
  D206: 624-625:4240/2:0baa5eac78ba
  AD206: 403-404:172/2:6b6f5ae54faf, 468:138/1:cdce4f46a580
  D209: 1197-1204:34513/8:c86b636fc9ae
  I206: 318-319:172/2:6b6f5ae54faf
  I210: 220-241:4375/22:5fb9de03e610, 242-381:9598/140:8976ac2b1870
  I211: 74-92:4150/19:dab82e90ef51, 93-123:9783/31:59f0d386d485, 124-152:3607/29:c6364c3c1b21, 153-175:19700/23:b4d72ea905fe, 159-163:4369/5:c42f03e5a3ce,
    161:1329/1:0356794d3ac8, 163:1704/1:9d8ed6e1cfba, 167:2884/1:a94f7b55a98a, 167-169:3292/3:7dd7b0caec70, 169:407/1:c0c734d9cc1e, 171:2848/1:1c7c6fb34f9a,
    171-173:4470/3:4592dad11149, 175:1955/1:e889ad3f8d62, 177-195:4626/19:7d9e438f60d2, 196-339:9920/144:ffde241da537, 332-339:650/8:4c247cdfb92d,
    335:82/1:9b169019b8c7, 337:100/1:66dba1f708b1, 338:100/1:4d97df5b2025, 339:100/1:3689f70c600f, 341-356:2705/16:da670acdc3a7
---

# 第 212 批　块设备 inode 的创建、设备号登记与查找

块设备的 inode 何时进入超级块链表？从哪个时点起，调用方能以设备号找回同一个块设备？两项都以固定的 MyOS2 源码作答。交付须从一次正常分配沿代码跟到不打开设备的返回，另给分配失败和正常查无此号的对照。对象的创建、入链、登记号码和查找均在同一包验收。第 211 批四项文档补正在本包内逐项独审。[BD L126–149](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/bdev.c#L126-L149) [BD L151–157](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/bdev.c#L151-L157) [BD L231–250](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/bdev.c#L231-L250) [IN L234–260](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/inode.c#L234-L260)

## 依据、交付边界与发表时点

工作令第 30、31 条、Owner 在 X16 原处的恢复令和五批节奏决定是执行源。本轮窗口为 211–215。主线为 MYOS2-A-X16，原生对话 01a2774a-a608-7312-9911-47c115a34886，可见 gpt-6.3-astra / ultra，唯一协调及发表。作者可见 gpt-6.2-sol / max，独审与下一合同设计可见 gpt-6.2-astra / max，各项后台认证 UNATTESTED，仅现有订阅。本文由 MYOS2-LEAD-002-CODEX-DESIGN-212（01a28ddc-94df-7b40-8325-921c06b98a60，gpt-6.2-astra / max）设计签署。工作令 L1–610、16 项项目规范、正式 MA 1.1-r10.359 共用全文和配套、Mne 局部合计 28 项按本人原生 13 段确认，逐项范围见元数据。[WO L515–610](https://github.com/08822407d/MyOS2/blob/5e5f8bf45a27/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L515-L610)

211 合同 C281、主审 AD210、检查点 K210 三件同在 lead@5e5f8bf45a27。211 作者 MYOS2-LEAD-002-CODEX-EXEC-71，原生 01a28dbd-86f2-7950-9888-5d223099585b。执行发表 exec@65bdd0f9361d，实际父 70ec23a6e021。六件共 2466080 字节、旧树之外新增六个非树对象，旧 2590 个保留，共 2596 个。已对这六件的候选、固定提交、既存活动/固定 Contents 和 API Blob 原字节相互核回。主线执行 G04 为上海 18:17:22，作者本人 G04 为 18:18:03，18:18:23 停笔。PR16/17 旧 issue 评论 48/424，reviews 1/30，行评均 0，issue 分页分别为 48/0 与 100/100/100/100/24/0。执行回读时真实唯一正项 524、零命中负项 917，均是 211 本时点基线。[实际作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7865252496) [C281 L897–915](https://github.com/08822407d/MyOS2/blob/5e5f8bf45a27/agent-workspace/lead/MYOS2-LEAD-002/281-kernel-devtmpfs-mount-context-contract.md#L897-L915) [M211 L69–81](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/MANIFEST.md#L69-L81)

211 独审 MYOS2-LEAD-002-CODEX-REVIEW-211，原生 01a28dcf-94d1-7d00-987b-78285a7fb6d7，冻结原笔 SHA-256 短 12 为 71fd23fdcca5，X16 已采纳。技术 PASS_BOUNDED_SOURCE_MODEL，正式 RETURN_DOCUMENTATION。作者和独审 P6 各 6/6/0。W 两图各 72 坐标、29 正、43 零、29 次遍历，W03/W04/W06 各图抽样 27/11/16/11。R210-01 与 R210-02 分别签闭，R210-03 保持开放。R211-01、R211-02、R211-03 新开。后继四项补正均留待本包实际独审逐项裁定。〔I211 L153–175，b4d72ea905fe〕 〔I211 L332–339，4c247cdfb92d〕 〔I211 L341–356，da670acdc3a7〕

| 时点 | 本窗 | X16 累计 | 换代周期 |
|---|---:|---:|---:|
| 211 裁定、检查点和 282 合同尚待 X16 发表回读 | 0/5 | 10 | 10/20 |
| 上述三件同一实际提交和发令均完成回读 | 1/5 | 11 | 11/20 |
| 215 裁定、检查点与 216 合同都已发表回读时 | 5/5 | 15 | 15/20 |

历代 C12=9、C13=1、X14=22、X15=10。215 结束停在派 216 作者前。继续分析时，在 220、240、260、280 各席收尾、发表及回读后交接，第 300 批或提前全部完成即止。211 已有 TASK_RELEASE 与 FIVE_BATCH_HOLD 两项正记录，本轮新增表与零命中表均须避开这两笔。212 的合同发表标记为 TASK_RELEASE，212 无五批暂停。设计时 212 作者与独审均 UNASSIGNED，首次 G00=NOT_TAKEN、结果目录 NOT_CREATED、业务写者 0。X16 实际回读同批三件后依现行授权另行实派作者。211/212 的作者、独审及首次 G00 分属各自真实时点。

未来接单人从 X16 实际发表的 AD211、K211 和本合同重新取数，登记各自真实 commit、路径、Blob、字节/行、含行尾摘要和消费原行。AD211 的末段须唯一包含 I211 的全部原始字节，注明嵌入首行、原审与外层两次署名。原公开路径由同轮交接单绑定，提交号只在实际发表回读后填入。I210 在 AD210 中偏移 89 行，I206 在 AD206 中偏移 85 行，均按各自原笔全字节独立比得。

## 固定源码与已有包的接点

lead@5e5f8bf45a27 中 217 份既有合同按目录及正文查核。bdev_alloc、bdev_add、blkdev_get_no_open、find_inode_fast、inode_sb_list_add、bd_partno、blockdev_superblock 的整词未命中。C61/C62 涉及 FAT 分配、通用 inode 初始化与 FAT 的包含对象，C83 的内容为 FAT 实际消费者，C251 已做设备号字段与盘号算术，C277 涉及 pseudo superblock 和操作表，C278 涉及 tmpfs inode。继承共同定义，只在这里检验 block_device 与 vfs_inode 同一包含体、入链时刻、三字段登记以及不打开设备时的查找与返回。[C61 L85–107](https://github.com/08822407d/MyOS2/blob/5e5f8bf45a27/agent-workspace/lead/MYOS2-LEAD-002/61-user-inode-init-contract.md#L85-L107) [C62 L124–141](https://github.com/08822407d/MyOS2/blob/5e5f8bf45a27/agent-workspace/lead/MYOS2-LEAD-002/62-user-fat-superblock-binding-contract.md#L124-L141) [C83 L64–88](https://github.com/08822407d/MyOS2/blob/5e5f8bf45a27/agent-workspace/lead/MYOS2-LEAD-002/83-user-block-io-consumption-contract.md#L64-L88) [C251 L285–287](https://github.com/08822407d/MyOS2/blob/5e5f8bf45a27/agent-workspace/lead/MYOS2-LEAD-002/251-kernel-device-number-fields-contract.md#L285-L287) [C277 L426–444](https://github.com/08822407d/MyOS2/blob/5e5f8bf45a27/agent-workspace/lead/MYOS2-LEAD-002/277-kernel-superblock-statfs-contract.md#L426-L444) [C278 L385–400](https://github.com/08822407d/MyOS2/blob/5e5f8bf45a27/agent-workspace/lead/MYOS2-LEAD-002/278-kernel-tmpfs-inode-creation-contract.md#L385-L400)

所有新题操作以 time@a039d9803ade 的常规有效对象为界。把符号对象身份作为值，不赋实机地址。固定编译器选项及两种 list 宏声明须区分物理正文、条件、实际翻译单元和未经观察的绑定。LC 第二行无尾 LF，不能补齐再算。保留 file SHA、Blob、物理行、bytes/LF，P2 另列 TAB。list 的有效相邻结点是夹具前提，LIST L163–167 的测试在这些夹具的正常路径上返回 true。预处理、编译、设备打开、探测、分区扫描、块请求、真实 I/O、并发/引用寿命实证均不执行。[LIST L138](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L138) [LIST L160–168](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L160-L168) [DBG L6–16](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/compiler/myos_debug_option.h#L6-L16) [LC L1–2](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.c#L1-L2) [OPT L16–23](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L16-L23) [BD L231–250](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/bdev.c#L231-L250) [GH L106–114](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/genhd.c#L106-L114)

## 共享对象与观察字段

1. S 为已成功挂接的 bdev 伪文件系统超级块，blockdev_superblock=S。bd_type.init_fs_context → bd_init_fs_context → ctx.ops=&bdev_sops → pseudo_fs_fill_super 选表 → S.s_op.alloc_inode=bdev_alloc_inode。把这条来源与夹具设定、成员取值和间接调用分开。源中设置 S.s_inodes 的头，成功建根 R 也调用 new_inode。LIB L59 给根号 1 的是注释，固定正文 IN L98 初始化为 0。本组 R.i_ino=0，R.i_sb=S，R 在这条正常环中。所有包装器探针都用非零设备号。[BD L76–91](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/bdev.c#L76-L91) [BD L99–106](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/bdev.c#L99-L106) [BD L108–124](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/bdev.c#L108-L124) [LIB L40–66](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/libfs.c#L40-L66) [SU L157](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/super.c#L157) [IN L98](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/inode.c#L98)
2. D0、D1 为两个不同的 gendisk，分别含独立队列 Q0、Q1。K0=MKDEV(8,0)，K1=MKDEV(8,1)，K2=MKDEV(8,16)，K7=MKDEV(8,7)。从内核 KD、KT/KI/UI 重算每个值，给十六进制/十进制、dev_t 和传到 ilookup 后的 unsigned long。按真实型别列 partno（uint8_t 与 u8 的来源）、i_mode、i_rdev、i_ino、bd_dev、bd_partno、bd_inode、bd_disk、bd_queue。S_IFBLK 从 STAT L12 的八进制常量直接取。GH L154/156 及 L108/112 是真实调用上下文。本题给定非零分区号的直接 helper 调用，独立标作输入，不能写成该处实有调用。[KD L7–12](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/kdev_t.h#L7-L12) [KT L29–32](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/types.h#L29-L32) [KT L105](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/types.h#L105) [KT L120](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/types.h#L120) [KI L13–19](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/int-ll64.h#L13-L19) [UI L20–27](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/int-ll64.h#L20-L27) [FS L549](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L549) [FS L569](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L569) [FS L581](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L581) [STAT L12](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/linux/stat.h#L12) [BT L49–52](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/block/blk_types.h#L49-L52) [BT L62–65](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/block/blk_types.h#L62-L65) [GHDR L103–109](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/block/genhd.h#L103-L109) [GH L147–158](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/genhd.c#L147-L158) [GH L106–114](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/genhd.c#L106-L114)
3. 每个成功的新物件以独立 bdev_inode_s 容器 Eᵢ 表示，Iᵢ=&Eᵢ.vfs_inode、Aᵢ=&Eᵢ.bdev、Nᵢ=&Iᵢ.i_sb_list。区分容器、成员、指向成员的指针、超级块的 List_hdr_s、嵌入的 anchor 与真实结点。正向取成员、以 vfs_inode 恢复 E、以 i_sb_list 恢复 I 是三项不同操作。回调在 BD L57 仅清 bdev 成员区的字节，此处普通值模型按本项目目标对所列整数/指针给出零值投影并注明假设。inode 的其余旧存储未指定，自动局部尚未赋值是另一种类型化状态。new_inode 后 i_sb 与 i_rdev 的等值重复写仍逐次计。bdev_add 的三次写按原顺序列原值、新值、对象和类型。[BD L35–59](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/bdev.c#L35-L59) [CONT L7–13](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/linux/stddef.h#L7-L13) [FS L561](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L561) [FS L615](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L615) [FS L1341](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L1341) [FS L1463](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L1463) [FS L1986](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L1986) [IN L85–113](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/inode.c#L85-L113) [IN L274–290](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/inode.c#L274-L290) [BD L126–157](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/bdev.c#L126-L157)
4. 两路都记录实际到达的要求内投影。动作分类为实参取值、局部赋值、成员读、成员写、条件（含短路和源未达）、调用、分层返回。每个动作带对象/栈帧、原位置、类型与值。右值的成员读与其写入局部是不同动作。列明本题投影字段外的 inode_init_always 写点范围，保持各组共用的统计口径。实际执行文本与注释、位于条件之外的声明、未到达动作分栏。以格式区分未赋值、未指定原存储、NULL、数值 0 和具体对象，不从首次赋值之前取假值。[IN L85–141](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/inode.c#L85-L141) [IN L143–170](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/inode.c#L143-L170) [BD L93–97](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/bdev.c#L93-L97)

### S　顺序构造，使用上一步的真实输出

S0 从 S 的完整正常双向环 [R] 开始，头锚的两个方向、R 链及 count=1 已给定。每步分别保留指针同一性、所列 inode/bdev/gendisk 字段和链头状态的前后影。写出给定、原始成员实读、此次动作、等值写与未触及字段。成功分配均给互异且对齐的匹配容器。唯一失败是规定的一次正常分配返回 NULL。每步原型及正确的内外层返回类型须可复开。[BD L52–59](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/bdev.c#L52-L59) [IN L143–170](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/inode.c#L143-L170) [IN L274–290](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/inode.c#L274-L290) [BH L1272–1276](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/block/blkdev.h#L1272-L1276)

| 步 | 调用与给定输入 | 必须在本步区分的事实 |
|---|---|---|
| S1 | bdev_alloc(D0,0)，回调的缓存分配返回 NULL | 从回调经 alloc_inode、new_inode、bdev_alloc 逐层返回。分别记录两个非空条件、未调用的初始化、尾插、设备字段写。保留 S0。 |
| S2 | bdev_alloc(D0,0) 成功得到 A0 | 回调清零的范围、inode_init_always 指定字段、i_sb 的两次写、结点初始化、尾插、count、S_IFBLK、i_rdev 再写和成员互认。 |
| S3 | bdev_add(A0,K0) | 逐行登记 bd_dev、I0.i_rdev、I0.i_ino，末行为 void。按实际字段及类型计，环成员和 count 从 S2 逐项核对。 |
| S4 | bdev_alloc(D0,1) 成功得到 A1 | 与 A0 用同一盘、同一队列，容器、inode、结点和 partno 各按实值区分。保留 A0 已发布的号。 |
| S5 | bdev_add(A1,K1) | 列三次真实写及环。分别按对象比较 S3 与 S5 的 A0/A1。 |
| S6 | bdev_alloc(D1,0) 成功得到 A2 | 第二个盘与队列，partno 同 A0，独立的不带号结点已加入尾部。 |
| S7 | bdev_add(A2,K2) | 对照 S6，保存同一 A2/I2 及头锚、全部邻接和 count，取三字段绑定后的值。 |

每次成功尾插按实物重演。初始化结点自身两个方向、取 S.s_inodes 的头和嵌入锚、读旧尾、验证正常相邻、写 next.prev / new.next / new.prev / prev.next 四个定向槽、count++，以物理顺序和对象字段表示，列出同值写和旧头尾。为每一步列向前、向后读出的成员次序、count、anchor 与成员的双向关系。释放对象、真实哈希插入和实际设备注册归属不得从注释补入。[IN L212–218](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/inode.c#L212-L218) [IN L274–290](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/inode.c#L274-L290) [LIST L147–158](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L147-L158) [LIST L160–168](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L160-L168) [LIST L187–197](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L187-L197) [LIST L219–223](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L219-L223) [LIST L662–667](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L662-L667) [LT L8–16](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list_types.h#L8-L16) [ONCE L54–63](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/rwonce.h#L54-L63) [BD L151–157](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/bdev.c#L151-L157)

### W　不打开设备的八次独立查找

每案调用 blkdev_get_no_open(dev)，从表列不可变快照开始，并与结束时字段逐项对照。W 的快照本身来自 S 组结果，八案之间不传递查找过程的自动变量。W06 采用已完成 S7 的状态，用于检查先中目标时的后继。W07/W08 是同一结点登记前后的配对。

| 案 | 使用 S 状态 | 输入号 | 观察点 |
|---|---|---|---|
| W01 | S0，仅 R | K0 | 初次真实候选失配，锚终止。 |
| W02 | S3 | K0 | 首个已编号设备。分别经过根与设备两个实体。 |
| W03 | S5 | K0 | 查到较早登记者时辨认后继是否读取。 |
| W04 | S5 | K1 | 尾部的另一个同盘对象和实际返回成员。 |
| W05 | S5 | K7 | 多元素、号从未登记、环尾转回锚。 |
| W06 | S7 | K1 | 两盘状态中找到中间设备，核实际盘、队列和未读的更后者。 |
| W07 | S6 | K2 | 已入链未登记的 I2，与起始根分别辨认，即使 i_ino 此时同值。 |
| W08 | S7 | K2 | 同一容器登记后三字段实值、查到的 I2 与 A2 及返回顺序。 |

把包装器的实参 S 与 dev、ilookup 的局部 inode、find_inode_fast 的 cursor、i_ino 值和 i_sb 值、每次 continue 触发的迭代器更新、命中层层返回或锚终止的 NULL 全部写出。LM 的 first_entry 经 anchor.next、实际结点恢复 inode。终止比较用成员地址等于 anchor，锚处不得读取 i_ino/i_sb。i_ino 失配立即 continue，在该轮记录 i_sb 未求值。只有号相等才比较 i_sb。在同属 S 的合法对象中，号相同但 sb 不同的结构边可被评估但从未取到，按访问序列逐格验证。命中才在 BD L245 从返回 inode 恢复容器并写 bdev 局部，L248 对同一 inode 调 iput，L249 返回成员指针。在此版本 iput 的非空活跃路径到函数末，注释里的引用计数与等待不计。查无此号从 L241 返回 blk_dev_s * NULL。[BD L231–250](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/bdev.c#L231-L250) [IN L234–260](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/inode.c#L234-L260) [IN L301–320](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/inode.c#L301-L320) [IN L332–349](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/inode.c#L332-L349) [LM L25–27](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list_macro.h#L25-L27) [LM L37–38](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list_macro.h#L37-L38) [LM L70–72](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list_macro.h#L70-L72) [LM L164–176](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list_macro.h#L164-L176) [LM L346–347](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list_macro.h#L346-L347)

C01 直接 ilookup(Sempty,K0)，Sempty 合法空头，count=0，anchor 自指，独立于已挂接的全局 S。列首次测试、零个实体字段读取及类型化返回。C02 直接 ilookup(Sother,K0)，Sother 的独立合法环仅有 Ix，其 i_sb=Sother、i_ino=K0，与 I0 不是同一对象。分别核该返回与固定全局的 W02，检验参数绑定对遍历对象的影响。C03 对 S4 的 I1 直接取 I_BDEV 并对照 S4 原返回 A1，列两次成员变换的实参、容器、成员和值，且该时点尚未 bdev_add(A1,K1)。三案作为边界对照独立计，不并入 W 图。[IN L234–260](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/inode.c#L234-L260) [IN L301–320](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/inode.c#L301-L320) [BD L42–50](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/bdev.c#L42-L50)

## 两路推演、边格和取样

A 以有序对象和字段事件推演 S/W/C，保存具名完整快照、双向环、每轮游标与返回。B 从各自输入、源码及宏的实参/出口推导，用链结、锚、成员对照和回调表独立恢复对象、再核两组赋值，不从 A 复制明细或汇总。二者各自含 S1–S7、W01–W08、C01–C03 的逐案结果、数据结构有别的可逆取数位置。成品须能按物理行以普通文本重算。独审核查 S 的内外调用数、成员写/局部写/重复写、环关系、W 的实体数/锚测试实次数/号码比较/超级块比较/两返回端次数、C 的独立分母。逐一回查 M、T、A、B、D、E 中每处实际引用了这些统计的字段和正文陈述。不得预填未做的运行结果。[BD L126–157](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/bdev.c#L126-L157) [IN L234–260](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/inode.c#L234-L260) [LM L173–176](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list_macro.h#L173-L176)

W 条件图为 9 个节点 START、ANCHOR、NUMBER、SUPER、ADVANCE、HIT、MISS、RETURN_BDEV、RETURN_NULL。后两者为终点。A 声明有向邻接及坐标数组，B 用同义的 10 条真实 DOT 有向边、端点及逐案属性。物理边与两侧的状态或动作对应如下。边源的每次到达都要登记该次实际候选/锚、已求值谓词、true/false/未求值、所取方向、更新前后以及此轮相关调用和分层返回。无到达、到达未取、同边多次遍历是不同状态。

| 边 | 起点 → 终点 | 条件或动作 |
|---|---|---|
| E1 | START → ANCHOR | 从本案 S 的头取得 anchor.next 并初始化迭代器。 |
| E2 | ANCHOR → MISS | 当前链成员地址为锚，循环终止，find_inode_fast 返回 NULL。 |
| E3 | ANCHOR → NUMBER | 成员地址非锚，实体才进入函数正文。 |
| E4 | NUMBER → ADVANCE | i_ino != ino，第一处 continue。 |
| E5 | NUMBER → SUPER | i_ino == ino，第二个条件可求值。 |
| E6 | SUPER → ADVANCE | i_sb != sb，第二处 continue，条件及零次取边保留。 |
| E7 | SUPER → HIT | i_sb == sb，find_inode_fast 返回当前 inode。 |
| E8 | ADVANCE → ANCHOR | LM 更新取 member.next，驱动下一次锚比较。 |
| E9 | HIT → RETURN_BDEV | ilookup 返原 inode，包装器核非空、恢复 bdev、iput 并返回。 |
| E10 | MISS → RETURN_NULL | ilookup 返 NULL，包装器空分支返回。 |

每份图 8×10=80 个具名坐标。按物理边逐案验端点、实边与唯一 edge_id、零/正、遍历实次、重复访问、来源未达、已达未取、终点次数、有向连通与孤点。所有节点有用途。A 与 B 分别从各自成品解析出全图、每案、每边分母与两端结果，再交叉核等。E 在冻结两图后，各自独立抽 W01/W04/W07 的全部 10 条边，各 30 格，逐格记录真实原行、该行的含行尾摘要、唯一可解析位置、原始值与经解码的值。另对 W08 与 W07 取连续比较、条件、返回及前后绑定对象以供 U212。本批作者自行复算正、零、遍历等实数。设计不代算。当 A 的坐标为数组时用真实数值索引并断言案/边相符，B 用实际 DOT 源、目的、edge_id、case 属性和语法解码，只有跳转行或推定 JSON 路径不足以复开。两组样本头可引用同一份本路抽样正文的键。分别复核头、正文、各自冻结图，不重复复制全图。

## 四项原笔和独立判闭门

以下补正给旧冻稿建立带时间的更正投影，记录旧文原值、来源角色、212 作者新增实读、作者拟正和另席裁定。原始件保留原字节。相同来源的同一物理窗口在一个消费件内存一次，保留一对多的用途。不同消费件、不同图、不同字段或不同判决层都保留自己的关联。可用固定原件加本件的窄行/字段引用避免重抄多兆旧数据。历史窗口的复查与 212 新题的两路核算分账。

### R210-03　恢复 T/E 登记的成图窗口和 M 的六处正文

1. 对照 AD210、I211 L159/161/163、D211 对应原格、E211 L39 的 source_catalogue、declared_line_catalogue、exact_windows_reopened、reference_versions_missing。T210、E210 两件本身 L33 各列同批候选的实际 Blob、SHA-256、字节/LF，commit_short12 原字段为 null。L34 各列有序原登记，不可把候选元数据当作版本缺失。A210 的 Blob/SHA 短 12 为 0f972fef7d0a / bfc5ae2d7877，567277 字节、188 LF。B210 为 580b4ee51675 / a53b14814ceb，581246 字节、184 LF。两件已在 exec@70ec23a6e021 找到字节完全相同的发表件和旧候选。两种来源应各记自己的身份。[T210 L32–34](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/kernel-mount-tree-pathwalk.md#L32-L34) [E210 L32–34](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/evidence.md#L32-L34) [E211 L39](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/evidence.md#L39) 〔I211 L159–163，c42f03e5a3ce〕 [AD210 L305–307](https://github.com/08822407d/MyOS2/blob/5e5f8bf45a27/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-MOUNT-TREE-PATHWALK-210-review.md#L305-L307)
2. 旧 T 清单 98，211 作者登记已回切 80，T 的 A 漏 5、B 漏 13。旧 E 清单 434，已登记 368，E 的 A 漏 29、B 漏 37。18 与 66 是各自登记条目数，重叠/包含的物理窗各保留该消费件的原键、序号、范围、大小、带行尾摘要及用途。本合同附的原范围直接从 T/E 自己的登记回切并与 A/B 冻结字节比对。212 作者仍须亲自从同一版本逐条回切旧 98、434 项，列已获 80/368 与新增 18/66 的差集、总集合及原字段相等性。A 或 B 每一重叠窗只按原条目计，不能按覆盖行数合并。其余 M/A/B/D 四件既有 61/574/574/12 的原登记范围，从 211 实读证据逐件核明此时点。本批有实读的条目写成本次实读，用旧裁定者标原审时点。[E211 L39](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/evidence.md#L39) [T211 L105–113](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/kernel-devtmpfs-mount-context.md#L105-L113) [E211 L247–255](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/evidence.md#L247-L255) 〔I211 L161–161，0356794d3ac8〕
3. M210 前次补过的 L46/47/48/92/93 与新补的 L77、81、82、83、87、88 各自绑定。L77 按 P1–P4 分别重开 A、B 各 L43–46，逐案三挂载字段、四邻接、一次 count 写，还须核本行 void 和 int 返回分母。L81 的 W01–W08 用各图 L57–64，L82 的 L1–L7 用 L66–72，L83 的 Y1–Y4 用 L73–76，分别从实际字段重建步数、探测、候选、命中、锚终止、整对复制及顶层返回。L87、88 各用两图自身 L66–72、73–76，逐案提取上行的点点步、在根、choose 调用、父循环、跳过、成/空、父项读取、当前项实参、嵌套探测。保留列名和有序值，每一统计量能回到各案确实计入的字段及原行。用原窄行另证汇总、头部和对应正文章，不把连续 L42–76 导航当各行消费。两路旧图各 64/50/14/62，旧样本各 24/19/5/26，分别对回 M210 L92/93。R210-01、02、R209-01、02 已有独立签闭。[M210 L73–93](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/MANIFEST.md#L73-L93) [A210 L43–46](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/facts-and-boundaries.yaml#L43-L46) [B210 L43–46](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/kernel-mount-tree-pathwalk-paths.dot#L43-L46) [A210 L57–76](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/facts-and-boundaries.yaml#L57-L76) [B210 L57–76](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/kernel-mount-tree-pathwalk-paths.dot#L57-L76) [T211 L110–113](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/kernel-devtmpfs-mount-context.md#L110-L113) [E211 L252–255](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/evidence.md#L252-L255)
4. 独审从 T、E 原登记和同版图分别重切，逐项核原范围/字节/LF/摘要/用途并作有序等值或带重数的相等检查，从 A/B 各自身的案与字段复算 M 十一处实际消费，重点逐行核新补六处。只有上述两类缺口都消失才可签闭本 ID。先前已闭项目和同属源件的技术待证不参与本次闭项计数。〔I211 L163–163，9d8ed6e1cfba〕 〔I211 L335–335，9b169019b8c7〕

### R211-01　右值读取、局部赋值和初次赋值前状态

1. 分别从 A211 L53–66、B211 L57–70 的 W 八案、S 三步、C 三案（C01 有两个直接返回）重开原事件。旧两路的 W/S/C 合计在 A211 L69–71、B211 L73–75，M/T/E 各按自己的消费行核。原件五个位置只归 read。FC L141 从 fc->fs_private 初始化 legacy_get_tree 的局部 ctx。DEV L65 读全局挂载的 mnt_sb 初始化 public_dev_mount 的局部 s。FC L150 读 root->d_sb 写 legacy_get_tree 的 sb。每路在 W06/W08/S2/S3 各三处。SU L446 与 FC L116 分属 vfs_get_tree、put_fs_context 两个栈帧，各把 fc->root->d_sb 指给各自的 sb，在 W05–W08/S1–S3 各有两处。务必复开五个物理行、函数声明、变量和真实赋值，保留旧 source read 的存在及其 receiver/field。[FC L139–150](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/fs_context.c#L139-L150) [DEV L61–69](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/base/devtmpfs.c#L61-L69) [SU L434–452](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/super.c#L434-L452) [FC L111–118](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/fs_context.c#L111-L118) [A211 L53–71](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/facts-and-boundaries.yaml#L53-L71) [B211 L57–75](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/kernel-devtmpfs-mount-context-paths.dot#L57-L75) 〔I211 L167–169，7dd7b0caec70〕
2. 每路上述局部写共 4+4+4+7+7=26 个，W 中 14、S 中 12、C 中上述位点 0。以 W06 的 FC L116 为例，旧 A211 L58、B211 L62 的 kind=read、receiver=r、field=d_sb 以及相应原值逐字段保留，更正另列左值、函数栈帧、类型、前/后值及相对调用顺序。FC L62 声明 fc 未初始化、L65 首赋，旧记录 before:null 以及零分配的指针成员须分别对回源码。逐案检查其他同类初次赋值，分出未赋值、明确 NULL、整数零、已知原值。不能机械给每行加一或拿相同名称折叠栈帧。[FC L61–67](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/fs_context.c#L61-L67) [A211 L58](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/facts-and-boundaries.yaml#L58) [B211 L62](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/kernel-devtmpfs-mount-context-paths.dot#L62) 〔I211 L167–167，a94f7b55a98a〕
3. 更正后从 A、B 各自十四案分别重算读/写/测试/调用/返回等动作，保持可追溯的旧类别、计数、改值及原因。各自独立重建 W 的 72 个案×边格并核实际遍历，再复开 W03/W04/W06 的两路 27 格、头与正文。W06 的 A/E6、E9 在 L205/208，B 的相应格在 L200/227。复核更正动作在实到边内的原序、是否影响该边谓词与取边次数。分别回核 M211 L51–52、78–81、T211 L76–89 的分组与正文、E211 L44/46/47、140–151 和两张逐格表。原图遍历与事件数各有分母，新增的局部赋值不自动成为新遍历。[A211 L205](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/facts-and-boundaries.yaml#L205) [A211 L208](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/facts-and-boundaries.yaml#L208) [B211 L200](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/kernel-devtmpfs-mount-context-paths.dot#L200) [B211 L227](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/kernel-devtmpfs-mount-context-paths.dot#L227) [E211 L46–47](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/evidence.md#L46-L47) [E211 L157–183](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/evidence.md#L157-L183) [E211 L189–215](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/evidence.md#L189-L215)
4. 独审从每一冻结图自己的记录、五处定义与首次声明/赋值重建集，核各案的全部目标写、初值类型、原窄行和每一处受影响的汇总/抽样/正文，独立核两路终点及旧新分母，满足后只签 R211-01。〔I211 L169–169，c0c734d9cc1e〕 〔I211 L337–337，66dba1f708b1〕

### R211-02　原消费出处、两类图的取数路径和 W03 失败见证

1. 旧 A、B 的 24 个版本均缺 ENO。W01/02/03/04、C01/C03 实格中的 EINVAL=22、ENOMEM=12、EBUSY=16，要逐案逐消费件接回 ENO L28、18、22。另列各案真正的求值点与返回类型。W01 对 NS L205–206，W02 对 FC L65–67，W03 对 FC L170–173，W04 对合同给定的取根负值及 SU L434–436 的透传，C01 对 SU L423–429，C03 对 NS L166–171。区分给定的回调结果、定义数字的常量、int 负值、传参的 long 及错误指针的判断/转换。[NS L205–206](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namespace.c#L205-L206) [FC L65–67](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/fs_context.c#L65-L67) [FC L170–173](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/fs_context.c#L170-L173) [C281 L926–935](https://github.com/08822407d/MyOS2/blob/5e5f8bf45a27/agent-workspace/lead/MYOS2-LEAD-002/281-kernel-devtmpfs-mount-context-contract.md#L926-L935) [SU L434–436](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/super.c#L434-L436) [SU L423–429](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/super.c#L423-L429) [NS L166–171](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namespace.c#L166-L171)ENO 三行按 L18、22、28 的字节/LF/短 SHA 分别为 40/1/5ad3c59b34cb、49/1/9f55e9d072e9、43/1/e4a274862462。ERR 文件提供编码/解码路径，T211 L34–36 已有直接常量登记，不能代理另两件。旧独审核回的 3408 个当批声明窗保留原时点。[ENO L18](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/errno-base.h#L18) [ENO L22](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/errno-base.h#L22) [ENO L28](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/errno-base.h#L28) [ERR L26–39](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/err.h#L26-L39) [ERR L59–63](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/err.h#L59-L63) [T211 L34–36](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/kernel-devtmpfs-mount-context.md#L34-L36) 〔I211 L171–171，1c7c6fb34f9a〕
2. 逐一核五处旧索引的 actual_input 与源窗 navigation 冲突。A211 L48、B211 L52 各指 DC L108–129。A211 L123、B211 L127、E211 L219 各指 LT L14。每笔从原消费句读究竟取哪个字段/事实，写明原两处角色、判定、所需最小直接行和仅导航的范围。索引、窗口、最终正文三向一致。若确有不同用途分别记录。[A211 L48](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/facts-and-boundaries.yaml#L48) [B211 L52](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/kernel-devtmpfs-mount-context-paths.dot#L52) [DC L108–129](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c#L108-L129) [A211 L123](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/facts-and-boundaries.yaml#L123) [B211 L127](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/kernel-devtmpfs-mount-context-paths.dot#L127) [E211 L219](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/evidence.md#L219) [LT L14](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list_types.h#L14)
3. 旧 E211 L46/47 的 54 个 origin.pointer 均写 /coordinates/W案/E边。保留原串和原行指纹，为每一路 27 个格分别给能执行的取数规则。A 取 YAML 实际数组下标，并断言 case、edge、from、to。例如 W03/E1 为 /coordinates/18、A211 L173。B 解析真实有向 DOT 边及其 W 属性，例如 TYPE → BAD_TYPE、edge_id=E1，W03 值位于 B211 L152，解引号后再解内部对象并验四键。每格须唯一，对回物理行/带 LF SHA、原始字段和值、E 的原样本头和各自正文，连同未达/已达未取/遍历状态。两路共 54 次实取。从错误的旧字符串推得的预期值并非实取。[A211 L154–155](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/facts-and-boundaries.yaml#L154-L155) [A211 L173](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/facts-and-boundaries.yaml#L173) [B211 L149–153](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/kernel-devtmpfs-mount-context-paths.dot#L149-L153) [E211 L46–47](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/evidence.md#L46-L47) [E211 L157–183](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/evidence.md#L157-L183) [E211 L189–215](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/evidence.md#L189-L215)
4. D211 L201 的 U211-01 旧见证每路七案。W03 的 selected_actions 仅 FC L96、L103、NS L210，快照空 fs_private 不足以证明失败分支。两路 W03 各从 A211 L55、B211 L59 对回 FC 分配成功及局部身份 → FC L171 向 fs_private 写 NULL → L172 真 → L173 返 int −ENOMEM → 外层 alloc_fs_context 接回 int、内 put、ERR_PTR(ret) → 包装器 IS_ERR、ERR_CAST，指明哪些清理位置未达。对照 W02（A211 L54、B211 L58）：FC L65–67 分配便失败，未调私有初始化、无这次内 put。分别给出该案的编码返回和包装器行为。两案均记录原实值、对象、物理行、两级类型、原事件序次与负责函数，不把比较状态换成推测。余下六个见证按自己的旧格留可逆指针。[D211 L201](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/deferred-findings.yaml#L201) [A211 L54–55](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/facts-and-boundaries.yaml#L54-L55) [B211 L58–59](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/kernel-devtmpfs-mount-context-paths.dot#L58-L59) [FC L61–67](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/fs_context.c#L61-L67) [FC L92–105](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/fs_context.c#L92-L105) [FC L170–176](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/fs_context.c#L170-L176) [NS L205–210](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namespace.c#L205-L210)
5. 独审分别从实际消费件取常量和五处旧角色、按两种数据类型重开全部 54 格且核旧头/正文、再从两份案原格复核私有分配失败和 FC 分配早退的对照。直接常量、窗口角色、格定位及 D 的失败见证均达标才可签闭 R211-02。MyOS2:211:U211-01 仍按原运行证据门保留。〔I211 L171–173，4592dad11149〕 〔I211 L338–338，4d97df5b2025〕

### R211-03　逐字保全 R205 两笔历史裁定

1. R205-01、R205-02 的 D206 作者冻结格分别在 L624/625，保持原有 qualified_id、OPEN、OPEN_AWAITING_INDEPENDENT_REVIEW、实际键与 present/absent、签署及当时条件。I206 L318/319 决定列原字均为“本次签闭”，两行各 86 字节/1 LF、短 SHA 分别 8aa5b77c299b、5e783c903696。签署为 MYOS2-LEAD-002-CODEX-REVIEW-206（01a28c94-b819-7bc0-8a53-d0896face415），AD206 L403/404 为同笔原行的逐字公开嵌入，核外层 X16 发表和内层原署名。D211 L193/194 的 decision 逐字为“本席签闭”，两行短 SHA fc1013f7ed12/c2cff3ad8f51。分别列原错误显示和新增更正。[D206 L624–625](https://github.com/08822407d/MyOS2/blob/f0a53e9be8cc/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fs-type-registry-206/deferred-findings.yaml#L624-L625) 〔I206 L318–319，6b6f5ae54faf〕 [AD206 L403–404](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FS-TYPE-REGISTRY-206-review.md#L403-L404) [AD206 L468](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FS-TYPE-REGISTRY-206-review.md#L468) [D211 L193–194](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/deferred-findings.yaml#L193-L194)
2. D210 L184 的中间转述每笔分别以 D206_open、I206_closed 等自身实有的嵌套键和原值定位，保留未设 decision 的事实。不把 I206 的列名补造为中间原字段。I210 L242–381 已核的 140 条字面，I211 L196–339 本次的 144 条，及 D211 冻结时的状态三层逐项区分。递归回查实际用于证明历史裁定的签署层，缺键、显式 null、空串、false、数值零、原词或译述分别存，字段类型和时间点可逆。[D210 L184](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/deferred-findings.yaml#L184) 〔I210 L242–381，8976ac2b1870〕 〔I211 L196–339，ffde241da537〕 〔I211 L175–175，e889ad3f8d62〕
3. 独审逐字节比两项冻结格、后决原文、嵌入与中间原件，分别核签名、时点、源键和字段值。对其余携带的历史裁决逐 ID 核字面与签署。只在上述两笔和同类核对均通过时签闭 R211-03，原 R205 两笔仍各计历史已闭一次。〔I211 L175–175，e889ad3f8d62〕 〔I211 L339–339，3689f70c600f〕

## 历史台账与唯一新增技术待证

闭项 / 开放文档 / 技术待证依时点计。204 为 61/5/54 → 66/1/54，205 为 66/1/55 → 67/2/55，206 为 67/2/56 → 69/0/56，207 为 69/0/57 → 69/3/57，208 为 69/3/58 → 72/3/58，209 为 72/3/59 → 75/2/59，210 为 75/2/60 → 77/3/60，211 作者冻结为 77/3/61（141 个），独审后 79/4/61（144 个）。I211 L196–339 的 144 行分别为 77 维持已闭、60 维持技术待证、2 本席签闭、1 继续开放文档、1 本批新增技术待证、3 本批新增开放文档。原签词逐条保存。D211 的历史 L39–178、四项相关格 L176–182 和两个 R205 格另有各自时间意义。末 L201 是技术原格。每个 ID 单计一次、分离作者冻结、后审和本次待审。旧 R209 与 R210 的已签闭层不可由 212 再签一次。〔I211 L177–195，7d9e438f60d2〕 〔I211 L196–339，ffde241da537〕 [D211 L176–182](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/deferred-findings.yaml#L176-L182) [D211 L193–201](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/deferred-findings.yaml#L193-L201)

212 作者冻结预期 79/4/62（共 145），作者本次签闭 0。独审时各自真实裁定后再计。台账以 qualified_id、原类别、源行/键路径、原签署、旧作者状态、旧后决、本次材料、本项独立判闭/复开条件组织，正文只列差异与实际证据入口。历史八笔 R173-01、R174-01、R175-01/02、R176-01/02、R179-01/02 的原键从 D211 L184–191、D210 L175–183、D209 L1197–1204 及各自原列逐层取。61 项旧技术待证保留各自真实授权/构建和证据门，U206 至 U210 的窄见证在 D211 L196–200 与各自固定原图，U211 的独立门及七案每图按 D211 L201、C281 L994 与 R211-02 的 W03 补证核对。仅以本件实际消费项关联原来源，不把 144 个历史项的整份旧记录复制到其余五件。[D211 L184–201](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/deferred-findings.yaml#L184-L201) [D210 L175–187](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/deferred-findings.yaml#L175-L187) [D209 L1197–1204](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/deferred-findings.yaml#L1197-L1204) [C281 L988–994](https://github.com/08822407d/MyOS2/blob/5e5f8bf45a27/agent-workspace/lead/MYOS2-LEAD-002/281-kernel-devtmpfs-mount-context-contract.md#L988-L994)

本题只新增 MyOS2:212:U212-01，内容为同一构建中真实 bdev 操作表绑定、对象身份、登记次序与不打开设备查找的观察。D 分别从本批两份实际冻图取 S1 的正常失败层与无尾插、S2/S3 清零/入链/三字段发布、S6/S7 及 W07/W08 的同号发布前后实格、W04 同盘异号和 C02 的另一超级块输入，留实际源行、可复开字段、对象/值与含行尾摘要。以后须另获 Owner 对同一构建及允许的对象观察授权，核源码/配置/翻译单元/装入实现、超级块与 alloc_inode 回调身份、成功/失败实际返回、容器/嵌入 inode/结点/环和 三个设备号字段的有序观察、同一 dev_t 登记前后查找的对象和各层返回，按本项独立门比较。阶段 2 仅静态有界证据，旧技术项、运行权限与本项均不借用。

## 六件成品及逐件来源

结果目录为 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/。冻结的 A、B 可独立成文，不相互引用其成品摘要。E、D、T 实际消费哪一份就登记哪一份，M 最后按真实成品字节核汇总，避免循环摘要及自指。每件自带可独立解析的元数据、实际 fixed commit 或同批冻结身份、路径、Blob 与内容摘要短 12、物理行和含行尾尺寸/摘要。实际消费索引从正文、表格、图字段回到最窄定义/使用行，分别标直接证据、导航、旧省缺和新补读。公开冻结的同批件先用准确 blob/SHA/byte/LF，待发表在真实回读中补实际 commit，原稿不倒填。引用缺项走协议 P7。[CONV L5–9](https://github.com/08822407d/MyOS2/blob/5e5f8bf45a27/agent-workspace/conventions.md#L5-L9) [CONV L13–24](https://github.com/08822407d/MyOS2/blob/5e5f8bf45a27/agent-workspace/conventions.md#L13-L24) [PRO L67–69](https://github.com/08822407d/MyOS2/blob/5e5f8bf45a27/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L67-L69)

| 成品 | 应由本件独立提供的证据 |
|---|---|
| MANIFEST.md | 六件名、各件交付口径/实际字节、启动原句、读通道和规则矩阵。从本件用过的 S/W/C、两图及历史裁定复算每处统计，源表与使用行含协议 L69。 |
| kernel-block-device-inode-lookup.md | 正常调用及失败/无号的可复开叙述，三个步骤之间的时间差、类型和返回。四项文档补正逐项记录本件消费的原件与裁定，链接能直达。 |
| facts-and-boundaries.yaml | A 的具名对象、快照、动作、各组分母、独立 80 格和来源，实际使用的常量、宏和旧 A 实格能逆查，索引可直接在冻结 YAML 取回。 |
| kernel-block-device-inode-lookup-paths.dot | B 按成员关系独立推演，真实节点和 E1–E10 边属性、80 个来源状态、各案多次访问与分母。可从冻结 DOT 文本解析，避免以注释中的另一份表冒充实边。 |
| deferred-findings.yaml | 144 个已采纳限定 ID、四项独立待审门、61 个旧技术项逐项权限/证据、唯一 U212 与自己真实双图窄见证。保留原键和签名层，不抄完整动作日志。 |
| evidence.md | 新旧两批各六个原窗、两路真实冻结物和取数方法。本题两组 30 格样本，旧 211 两组 27 格与 W03 控制条件。R210 的 T/E 原登记差集、M 输入映射和四门实际补证。用带位置的窄值和计数，保留原文在原笔。 |

每一件独列 task_id、track_id、followup_id、record_type、evidence_class、produced_by、authored_by、原生 UUID、可见 model_per_owner、backend_attestation、日期时区、base_snapshot、inputs_read、status、open_questions。按实际原件生成源清单，归属到该件自己，不能让 E 或 M 的共有清单代证。多个字段如共享同一组来源，用本件内的可逆源 ID 加窄行/键索引。两份历史图的独立实读来源要能分别解析，避免把成品摘要或一个整段链接当技术断言。

### 引文、分支与核稿

新 P2 六窗只放在未来 E 的正式标签后，围栏中逐字保留固定定义的 TAB、空行和末 LF。各窗取定义正文连续 2–5 行并与实际字节比较。M/T/A/B/D/E 预期标签分布 0/0/0/0/0/6，未来作者与独审分别重算实际 P6（正式断言、原引重核、降为推定三数和理由），本设计 P6 为 0/0/0。下表的 SHA-256 均循原始字节短 12。

| 窗 | 定义与完整范围 | 实引物理窗 | 字节/LF/TAB | SHA-256 短 12 |
|---|---|---|---:|---|
| Q1 | bdev_alloc_inode [BD L52–59](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/bdev.c#L52-L59) | [BD L55–58](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/bdev.c#L55-L58) | 90/4/5 | e5bf23594499 |
| Q2 | new_inode [IN L274–290](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/inode.c#L274-L290) | [IN L279–282](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/inode.c#L279-L282) | 77/4/6 | a8a12374dd53 |
| Q3 | bdev_alloc [BD L126–149](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/bdev.c#L126-L149) | [BD L138–141](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/bdev.c#L138-L141) | 106/4/4 | 084f90945e28 |
| Q4 | bdev_add [BD L151–157](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/bdev.c#L151-L157) | [BD L153–155](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/bdev.c#L153-L155) | 82/3/3 | 5671196eb9e7 |
| Q5 | find_inode_fast [IN L234–260](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/inode.c#L234-L260) | [IN L240–244](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/inode.c#L240-L244) | 145/5/11 | abd754d84cbc |
| Q6 | blkdev_get_no_open [BD L231–250](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/bdev.c#L231-L250) | [BD L248–249](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/bdev.c#L248-L249) | 28/2/2 | 51df7e294e47 |

旧 E211 Q1–Q6 在 L59/72/84/96/106/118 各自的正式标签，原定义体依次为 FC L92–96、FC L145–148、DEV L65–68、NS L39–40、NS L180–183、FC L122–123。历史作者和独审六窗匹配。本次设计已从六个实际围栏同固定字节逐窗比较，未来作者须重新核各自旧围栏、TAB/LF 和端点，引用历史结果不在新件重发旧标签。[E211 L53–125](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/evidence.md#L53-L125) 〔I211 L341–356，da670acdc3a7〕

P3 分支按完整 ref 与实际 commit 验证。refs/remotes/origin/time@a039d9803ade 的 OPT L41、PAN L79 与 refs/remotes/origin/master@265f8a5a04cd 两个 Blob 完全相同。历史 refs/heads/master@e8e60cd19540 对照 HOPT L40、HPAN L79 的两个 Blob 均不同。前者为 kernel/fno-pie/fno-pic 对历史 large/fPIE，后者为 smp_processor_id 对 raw_smp_processor_id。每组包括实际完整文件身份、精确行窗、带行尾摘要。相同两行不能代替分支身份。[OPT L41](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L41) [DOPT L41](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/scripts/options_flags.cmake#L41) [HOPT L40](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/scripts/options_flags.cmake#L40) [PAN L79](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/debug/panic.c#L79) [DPAN L79](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/debug/panic.c#L79) [HPAN L79](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/debug/panic.c#L79)

M 的 P1–P13 逐项列适用性、实际证据和缺口。P1 逐件扫私有路径、40 位连续十六进制、密钥样式。P2 从定义与标签逐字验原引。P3 核分支/提交/金丝雀。P4 限定输入和能成立的否定。P5 将所有外部事实接到可复开原件。P6 各席独立三数。P7 在规则矩阵、源清单和本件正文消费处均保留协议 L69。P8 本轮仅增六个结果件。P9 将连续串、定义与标签、路径、物理端点、跨件分母、外部来源、金丝雀、启动与读通道、活跃符号与代码件适用性、补丁适用性、阶段边界、降级围栏适用性、强制锚点这 13 项分别作文本自检。P10 据本批件种说明代码/补丁条款。P11 第一波限原范围。P12 按实际规模与普通六件交付。P13 署名、原生绑定、可见型号/档位及用量按实际证据。完整本地 P9=NOT_RUN，项目程序/脚本、编译链接、预处理、Graphviz、QEMU、实机、真实 I/O 及安全测试均 NOT_RUN。[PRO L34–65](https://github.com/08822407d/MyOS2/blob/5e5f8bf45a27/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L34-L65) [PRO L67–91](https://github.com/08822407d/MyOS2/blob/5e5f8bf45a27/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L67-L91) [PRO L92–117](https://github.com/08822407d/MyOS2/blob/5e5f8bf45a27/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L92-L117) [CONV L5–9](https://github.com/08822407d/MyOS2/blob/5e5f8bf45a27/agent-workspace/conventions.md#L5-L9)

M 的 read_channel 与 read_channel_detail 分别写本人原生阅读、固定 Git 对象/既存回执和真正 G00/G04 的 API 通道及时间。逐字复开 CONV L6 的启动原句。[CONV L6](https://github.com/08822407d/MyOS2/blob/5e5f8bf45a27/agent-workspace/conventions.md#L6)

2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。

### 发表与停止

X16 核 211 独审、设计原件，按 expected head 发表 AD211、K211、C282 并 G04。后继作者由 X16 实际派单后本人作首个 G00，取四直接 ref、lead/exec 父和树、两原 PR base/head/open 与正文及评论/reviews/inline 全部分页到空页、实正项一次/实负项零次、发布锁及新目录不存在。把此次结果与旧 524/917 仪表的不同时间点分开。G01–G03 作者冻结六件交回、X16 唯一发表，同一作者 G04 以实际提交与父、活动/固定 Contents 及 API Blob 逐件比冻结候选，核原非树逐项保留、新增恰六、两原 PR 和唯一正式回执后 STOP_WRITING。另派独审对两路实格、引文、独立可逆来源、历史四门逐项签出。X16 再核源采纳。阶段 2 技术结论上限 PASS_BOUNDED_SOURCE_MODEL。正式证据有缺口时 RETURN_DOCUMENTATION，完整本地 P9 未做时正式通过上限 PASS_PENDING_LOCAL。不得据本设计建立业务写者或启动 212。[RETRY L1–79](https://github.com/08822407d/MyOS2/blob/5e5f8bf45a27/agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md#L1-L79) [WO L515–610](https://github.com/08822407d/MyOS2/blob/5e5f8bf45a27/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L515-L610)

作者、独审和发表人各自完整读取 63 号，按原笔办理同一操作的失败恢复。[RETRY L73–77](https://github.com/08822407d/MyOS2/blob/5e5f8bf45a27/agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md#L73-L77)

“GitHub暂态异常不因一次失败直接停工；先核远端是否已写成，再按63号间隔重试，通常首次加三次。保持expected-head/force=false；未知并行写入不覆盖。记录实际重试和回读结果，不能把工具缺失推断成没有仓库权限。”

MANIFEST 或本人正式回执填写 write_retry_log 的 logical_operation、attempt、error_kind、remote_head_before_retry、remote_effect_observed、delay_or_intervening_work、retry_action、final_readback。无故障记 not_needed，分别记录工具重发现与真实写请求。遇未知并行写入时核原提交。[RETRY L40–56](https://github.com/08822407d/MyOS2/blob/5e5f8bf45a27/agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md#L40-L56) [RETRY L73–77](https://github.com/08822407d/MyOS2/blob/5e5f8bf45a27/agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md#L73-L77)

## 原登记缺段对照

下表按 T210、E210 各自 L34 中的图源排序，一段为一个原条目。每个逗号分隔的是一个物理窗，即使其行位被更大窗口覆盖也分别存在。版本、尺寸、含行尾摘要和原用途仍以该件 L33–34 与实际图字节共同重开，本合同只列源键和行位以避免再抄原条目全文。

| 原登记件 | 原图 | 条目 | 原物理行（逐窗） |
|---|---|---:|---|
| [T210 L34](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/kernel-mount-tree-pathwalk.md#L34) | A210 | 5 | 98–104, 106–113, 115–178, 183, 188 |
| [T210 L34](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/kernel-mount-tree-pathwalk.md#L34) | B210 | 13 | 97, 102, 103–184, 105–111, 112, 113–183, 121, 130, 139, 148, 157, 166, 175 |
| [E210 L34](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/evidence.md#L34) | A210 | 29 | 98–104, 106–113, 115–178, 131, 132, 133, 134, 135, 136, 137, 138, 155, 156, 157, 158, 159, 160, 161, 162, 163, 164, 165, 166, 167, 168, 169, 170, 183, 188 |
| [E210 L34](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/evidence.md#L34) | B210 | 37 | 97, 102, 103–184, 105–111, 112, 113–183, 115, 118, 119, 121, 124, 127, 128, 130, 133, 136, 137, 139, 142, 145, 146, 148, 151, 154, 155, 157, 160, 163, 164, 166, 169, 172, 173, 175, 178, 181, 182 |

设计签署　MYOS2-LEAD-002-CODEX-DESIGN-212　01a28ddc-94df-7b40-8325-921c06b98a60　gpt-6.2-astra / max　UNATTESTED。发表人 MYOS2-A-X16。
