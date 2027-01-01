---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211
batch: 211
record_type: followup_contract
evidence_class: 阶段 2 固定源码、210 发表原件、独立裁定及 Owner 现行决定
produced_by: gpt-6.2-astra
authored_by: MYOS2-LEAD-002-CODEX-DESIGN-211
design_task_id: 01a28daa-d089-7ff3-979e-e73b2f9e76d4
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
stop_marker: FIVE_BATCH_HOLD
execution_status: HOLD_UNTIL_OWNER_RESUMES
author_assignment: UNASSIGNED
independent_review_assignment: UNASSIGNED
first_G00: NOT_TAKEN
result_directory_state: NOT_CREATED
exec_parent_short12: 70ec23a6e021
source_pin_short12: a039d9803ade
base_snapshot: time @ a039d9803ade（短12）
phase: 2
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
design_new_topic_execution: NOT_STARTED
design_P6: 0/0/0
owner_turn: 01a28c78-1aae-7d20-a741-3d4dbc5552d9
prior_cadence_turn: 01a277b3-3e3d-7212-8fe0-8889d75dea13
original_210_review_sha256_short12: 9e7c827d35ab
window_accounting:
  before_210_publication_readback:
    five_batch: 4/5
    X16: 9
    handover: 9/20
  after_210_and_281_readback:
    five_batch: 5/5
    X16: 10
    handover: 10/20
  historical:
    C12: 9
    C13: 1
    X14: 22
    X15: 10
  continued_handover_batches:
  - 220
  - 240
  - 260
  - 280
  end: 300_OR_COMPLETION
inputs_read:
- mykernel/fs/vfs/namespace.c
- mykernel/fs/vfs/namei.c
- mykernel/include/linux/fs/fs.h
- mykernel/lib/list/double_list.h
- mykernel/lib/list/double_list_types.h
- mykernel/lib/list/double_list.c
- mykernel/include/linux/compiler/myos_debug_option.h
- mykernel/include/linux/kernel/asm-generic/rwonce.h
- mykernel/include/linux/kernel/err.h
- mykernel/fs/vfs/dcache.c
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/kernel-dcache-directory-cursor-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fs-type-registry-206/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/deferred-findings.yaml
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-CPU-CAPABILITY-WORDS-204-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DENTRY-TYPE-STATE-205-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FS-TYPE-REGISTRY-206-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-SUPERBLOCK-STATFS-207-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-TMPFS-INODE-CREATION-208-review.md
- agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
- agent-workspace/tasks/00-gpt-task-protocol-v2.md
- agent-workspace/conventions.md
- agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md
- mykernel/drivers/base/devtmpfs.c
- mykernel/fs/vfs/fs_context.c
- mykernel/fs/vfs/super.c
- mykernel/fs/vfs/shmem.c
- mykernel/fs/vfs/filesystems.c
- mykernel/include/linux/fs/fs_context.h
- mykernel/include/uapi/linux/stat.h
- mykernel/include/linux/kernel/mount.h
- mykernel/include/linux/fs/mount.h
- mykernel/include/linux/fs/dcache.h
- mykernel/include/uapi/asm-generic/errno-base.h
- agent-workspace/lead/MYOS2-LEAD-002/74-user-devtmpfs-setup-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/276-kernel-fs-type-registry-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/277-kernel-superblock-statfs-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/280-kernel-mount-tree-pathwalk-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-19-dcache-directory-cursor209-reviewed-mount-tree-pathwalk210.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/kernel-mount-tree-pathwalk.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/kernel-mount-tree-pathwalk-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/evidence.md
- snapshots/window-206-210/round-210/reviewer-notes/original.md
- snapshots/window-206-210/owner-resume.bound.json
- snapshots/window-206-210/resume-check.json
- snapshots/window-206-210/roles.md
- snapshots/window-206-210/round-210/dispatches/design.json
- snapshots/window-206-210/round-210/package.json
- snapshots/window-206-210/round-210/state.json
- snapshots/window-206-210/round-210/review-handback.json
- snapshots/window-206-210/round-210/after-exec/verified.json
- snapshots/window-206-210/round-210/after-exec/objects/verified.json
- snapshots/window-206-210/round-210/author-g00/verified.json
- snapshots/window-206-210/work-210/author/author-stop.json
personal_guidance_ranges:
- lead/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md | 1-610 | 199d80aca4e3
- lead/agent-workspace/README.md | 1-52 | 3eacc59b473a
- lead/agent-workspace/conventions.md | 1-63 | 78cf52c177ed
- lead/agent-workspace/tasks/00-gpt-task-protocol-v2.md | 1-117 | 3a38f239f4a8
- lead/agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md | 1-108 | 87611ad53e68
- lead/agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md | 1-41 | 9fbdaf9a174b
- lead/agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md | 1-45 | 3c4665950f27
- lead/agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md | 1-79 | a60f26834a71
- lead/agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md | 1-68 | 4170527390d2
- lead/agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md | 1-58 | e2f8e1ad062d
- lead/agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md | 1-65 | 256e51a561a5
- lead/agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md | 1-68 | 94610f2cbccc
- lead/agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md | 1-140 | b48ecd092860
- lead/agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md | 1-59 | 078c013e797e
- lead/agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md | 1-67 | 15df133f06ce
- lead/agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md | 1-122 | 5663f6a293fe
- snapshots/guidance/Meta-Agent/016ab9422da4/reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/06-independent-design/49-common-guidance-1.1-r10.359-release.md | 1-17 | 747381e11a89
- snapshots/guidance/Meta-Agent/590e4eb16508/reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/04-pack.md | 1-35 | d93ef66c34dc
- snapshots/guidance/Meta-Agent/590e4eb16508/reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/05-distribution.md | 1-33 | 2895ff5b585b
- snapshots/guidance/Meta-Agent/b234c6c91a2e/current/behavior-guidance-entry.md | 1-49 | b6f90a7ded46
- snapshots/guidance/Meta-Agent/b234c6c91a2e/agent-guidance/model-registry.md | 1-94 | d028276fd654
- snapshots/guidance/Mnemosyne/273f02080353/README.md | 1-44 | 6470d9888f7e
- snapshots/guidance/Mnemosyne/273f02080353/commands/receive-mnemosyne-handoff.md | 1-86 | 27c9c8ae49f3
- snapshots/guidance/Mnemosyne/273f02080353/current/human-approved-spec.md | 186-205 | 6565dda20b88
- snapshots/guidance/Mnemosyne/273f02080353/notes/registries/project-research-display-name-registry-v0.1.md | 445-595 | 44623fc0b5cd
- snapshots/guidance/review-kit/README.md | 1-19 | 2022395d8ee4
- snapshots/guidance/review-kit/archive/agent-guidance/norm-candidates/README.md | 1-94 | 8a04c2610fe0
- snapshots/guidance/review-kit/FULL-RULES.md | 1-572 | c875594cc212
new_topic_overlap_check:
  fixed_lead: c851c1021562
  prior_contract_count: 216
  primary_boundaries:
  - C74
  - C276
  - C277
  - C280
  query: public_dev_mount / legacy_get_tree / vfs_create_mount；结合全体合同题名与相邻合同正文
received_originals:
  reviewer: MYOS2-LEAD-002-CODEX-REVIEW-210
  author: MYOS2-LEAD-002-CODEX-EXEC-70
  adopted_technical: PASS_BOUNDED_SOURCE_MODEL
  adopted_formal: RETURN_DOCUMENTATION
  closed:
  - R209-01
  - R209-02
  open:
  - R210-01
  - R210-02
  - R210-03
  author_frozen:
  - 75
  - 2
  - 60
  independent_adopted:
  - 77
  - 3
  - 60
next_release_inputs:
  review: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-MOUNT-TREE-PATHWALK-210-review.md
  checkpoint: agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-19-mount-tree-pathwalk210-reviewed-devtmpfs-mount-context211.md
  contract: agent-workspace/lead/MYOS2-LEAD-002/281-kernel-devtmpfs-mount-context-contract.md
future_G00: Owner 新令后由实际作者独立取得本组三件的同次提交、树、原审唯一嵌入及所有回读依据。
open_questions:
- R210-01 双路各 29 轮中分列 NS L62、63、66 的父、链头、首结点和锚比较，回核两图全部 E2 和两路 E 样本。
- R210-02 两图各六次命中区分 NS L70 和 L99 两个函数返回、L96 检查与 L97 局部赋值，逐份复核 E5 和 E 的两路样本。
- R210-03 按 M/T 的头部与正文逐个消费点补本件源版本、用途和带行尾摘要的窄窗，复查六件同类引用。
- MyOS2:210:U210-01 与其余 59 项技术待证按各自原门办理。
- 第211批待 Owner 恢复；MyOS2:211:U211-01 依同构建、同实例、独立授权与真实观察门。
source_index_format: 版本行分别为 commit | Git Blob短12或私有 | SHA-256短12 | 原始bytes/LF | 原路径 | 用处；范围行依次为物理首末行 | 含原行尾SHA-256短12 | bytes/LF。I210行号属于原件，外层发表位置待真实回读。
source_versions:
  NS: a039d9803ade | a4b265167e99 | 61a03064d70e | 18554/689 | mykernel/fs/vfs/namespace.c | 挂接、按父挂载与挂载点查直接子项
  NI: a039d9803ade | 99eb1fabe735 | 20483f2d6fc2 | 30155/1200 | mykernel/fs/vfs/namei.c | 每次路径输入、向下、向上重入
  FS: a039d9803ade | fe527991618b | a05313d1cfc5 | 121597/3508 | mykernel/include/linux/fs/fs.h | 旧点项判断和返回
  LIST: a039d9803ade | 6e3e1aa8e724 | b6922e81da76 | 19400/694 | mykernel/lib/list/double_list.h | 登记顺序、尾插、正常链条件；旧游标域
  LT: a039d9803ade | 2ef93df3fe63 | d457017a2713 | 309/17 | mykernel/lib/list/double_list_types.h | 链、锚和 count 类型
  LC: a039d9803ade | 3b9ab682a5e3 | 555e8cba7a55 | 48/1 | mykernel/lib/list/double_list.c | 独立列表翻译单元条件
  DBG: a039d9803ade | bae21b81b371 | e2ec4a998830 | 359/18 | mykernel/include/linux/compiler/myos_debug_option.h | 内联前缀两种写法
  ONCE: a039d9803ade | 43007188d892 | 91796959785e | 3099/91 | mykernel/include/linux/kernel/asm-generic/rwonce.h | 尾插最终写点的宏正文
  ERR: a039d9803ade | 7cef4a3857f9 | 857d62af480e | 1620/71 | mykernel/include/linux/kernel/err.h | 指针返回与判断类型
  DC: a039d9803ade | eca8e13627fa | c6d0e71c1642 | 10660/424 | mykernel/fs/vfs/dcache.c | 旧游标构造
  TIME_OPT: a039d9803ade | 6019436417ad | 67d64e8ae02f | 2658/84 | mykernel/scripts/options_flags.cmake | 分支金丝雀
  TIME_PAN: a039d9803ade | 2e9d5b195559 | 08104a5fa836 | 6472/213 | mykernel/debug/panic.c | 分支金丝雀
  DIRECT_OPT: 265f8a5a04cd | 6019436417ad | 67d64e8ae02f | 2658/84 | mykernel/scripts/options_flags.cmake | 分支金丝雀
  DIRECT_PAN: 265f8a5a04cd | 2e9d5b195559 | 08104a5fa836 | 6472/213 | mykernel/debug/panic.c | 分支金丝雀
  HIST_OPT: e8e60cd19540 | 69f129d529fe | fb42dce04a4a | 2546/78 | mykernel/scripts/options_flags.cmake | 分支金丝雀
  HIST_PAN: e8e60cd19540 | a66882bf491d | 45f2862ffa29 | 6476/213 | mykernel/debug/panic.c | 分支金丝雀
  A209: c1aa06f3db5c | 6d485acc62f4 | 61504d7b21bb | 244908/1065 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/facts-and-boundaries.yaml | 209 已发表原件
  B209: c1aa06f3db5c | 831f98f05dc0 | 48b75b980ce8 | 255569/1066 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/kernel-dcache-directory-cursor-paths.dot | 209 已发表原件
  D209: c1aa06f3db5c | 688599f4a9fc | 8272de7c57d6 | 519924/1210 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/deferred-findings.yaml | 209 已发表原件
  E209: c1aa06f3db5c | cc13b5f465dc | 8e0074a07d18 | 298193/860 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/evidence.md | 209 已发表原件
  D208: 00c3e397cfe8 | b57b7087955b | dda1739f0f24 | 364172/5850 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/deferred-findings.yaml | 可逆旧字段与发表方签名
  D207: b95a7b943914 | 52d13a9cc2a1 | 1e38ed4e0226 | 588021/1328 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/deferred-findings.yaml | 可逆旧字段与发表方签名
  D206: f0a53e9be8cc | 82d096df3a93 | 18777c307309 | 405453/692 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fs-type-registry-206/deferred-findings.yaml | 历史冻结字段与后决的实际发表层
  D205: 8a36a195b4bd | 5c86e7df9055 | 617f39ab4f3c | 198741/167 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/deferred-findings.yaml | 历史冻结字段与后决的实际发表层
  D204: 37f4f7283f87 | 0c80e8b70623 | 0ac02c128bf1 | 121409/159 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/deferred-findings.yaml | 历史冻结字段与后决的实际发表层
  AD204: 53e9f690119e | c3b0f8cdbf09 | e4804767d7a2 | 44838/395 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-CPU-CAPABILITY-WORDS-204-review.md | 历史冻结字段与后决的实际发表层
  AD205: ab7c231e3cc5 | 3c65bd5eecca | 8a90d44d82a4 | 49339/494 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DENTRY-TYPE-STATE-205-review.md | 历史冻结字段与后决的实际发表层
  AD206: 70b7e93051d2 | ae0f02fc76c5 | 5e1498cbae0d | 43306/468 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FS-TYPE-REGISTRY-206-review.md | 历史冻结字段与后决的实际发表层
  AD207: f29e226b2445 | 3056d3feb7d0 | cee02cbdfbc7 | 38266/408 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-SUPERBLOCK-STATFS-207-review.md | 可逆旧字段与发表方签名
  AD208: e3dbed8061ab | dea239f9cca0 | a23cde6b624c | 54606/484 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-TMPFS-INODE-CREATION-208-review.md | 208 审原文与签名外层
  WO: c851c1021562 | ddc6117ded77 | 199d80aca4e3 | 90690/610 | agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md | 正式工作令
  PRO: c851c1021562 | ebb0e304cf48 | 3a38f239f4a8 | 10239/117 | agent-workspace/tasks/00-gpt-task-protocol-v2.md | 协议十三条与 P7 原门
  CONV: c851c1021562 | ca21465d1319 | 78cf52c177ed | 6041/63 | agent-workspace/conventions.md | 启动原句与写区
  RETRY: c851c1021562 | 2dd70d822b3b | a60f26834a71 | 6281/79 | agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md | 发表与重试
  DEV: a039d9803ade | 633678e473c0 | 56803d8e838f | 9781/445 | mykernel/drivers/base/devtmpfs.c | 两份类型对象、公开根回调和实际内部调用
  FC: a039d9803ade | 8fdecb94947a | f34e8fee24b9 | 4794/180 | mykernel/fs/vfs/fs_context.c | 上下文分派、legacy 取根及有序清理
  SU: a039d9803ade | d8d765e21488 | 68baa3133745 | 13312/474 | mykernel/fs/vfs/super.c | 取根入口及其有类型的返回
  SH: a039d9803ade | 20c907c2f8d7 | 3836854e7cc3 | 12127/478 | mykernel/fs/vfs/shmem.c | 内部上下文、操作表、固定取根边界
  REG: a039d9803ade | 274becc81cbb | d2f6eb8f4b0c | 3827/152 | mykernel/fs/vfs/filesystems.c | 类型指针取还边界
  CT: a039d9803ade | d589139ec377 | e500da697354 | 9061/242 | mykernel/include/linux/fs/fs_context.h | purpose、上下文及回调声明
  STAT: a039d9803ade | b5e64e382942 | 87110b99a8a1 | 7595/188 | mykernel/include/uapi/linux/stat.h | 内部上下文模式粘滞位
  VH: a039d9803ade | 4d4e1f3c79f6 | b0b9faeda9c0 | 3751/112 | mykernel/include/linux/kernel/mount.h | 嵌入的 vfsmount 与挂载标志
  MH: a039d9803ade | 3a512620b5e6 | 96a6a329429c | 4164/148 | mykernel/include/linux/fs/mount.h | 外层 mount、父、容器和名单
  DH: a039d9803ade | 72fdb5b01968 | 9c0b60332c9b | 13463/415 | mykernel/include/linux/fs/dcache.h | 目录项超级块与 dget 返回
  ENO: a039d9803ade | 8705e60aee51 | 14ba3fde1b5a | 1665/42 | mykernel/include/uapi/asm-generic/errno-base.h | ENOMEM、EBUSY、EINVAL 原数值
  C74: c851c1021562 | 72d749db35a3 | 23c7273bc085 | 10975/122 | agent-workspace/lead/MYOS2-LEAD-002/74-user-devtmpfs-setup-contract.md | 相邻合同的实际交付边界
  C276: c851c1021562 | cd72fcbdaccf | b23369e45de0 | 73896/557 | agent-workspace/lead/MYOS2-LEAD-002/276-kernel-fs-type-registry-contract.md | 相邻合同的实际交付边界
  C277: c851c1021562 | b83b372700b6 | 01d073fd97c1 | 44688/514 | agent-workspace/lead/MYOS2-LEAD-002/277-kernel-superblock-statfs-contract.md | 相邻合同的实际交付边界
  C280: c851c1021562 | 06783b2c2ace | 870758e95b9b | 82961/851 | agent-workspace/lead/MYOS2-LEAD-002/280-kernel-mount-tree-pathwalk-contract.md | 上一合同与给定 P0
  AD209: c851c1021562 | 79ffcaaee10b | 2110fc9c618d | 50092/498 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209-review.md | 上一采纳原件及原审嵌入
  K209: c851c1021562 | e5581a4fc268 | 5f8a59a47b7b | 10166/165 | agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-19-dcache-directory-cursor209-reviewed-mount-tree-pathwalk210.md | 上一独立回读
  M210: 70ec23a6e021 | aedb46fa71ef | 0324c3503e58 | 56765/127 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/MANIFEST.md | 210 执行提交的单件冻结原件
  T210: 70ec23a6e021 | ab4a38756d11 | 5bc46dcfb5ae | 55509/124 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/kernel-mount-tree-pathwalk.md | 210 执行提交的单件冻结原件
  A210: 70ec23a6e021 | 0f972fef7d0a | bfc5ae2d7877 | 567277/188 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/facts-and-boundaries.yaml | 210 执行提交的单件冻结原件
  B210: 70ec23a6e021 | 580b4ee51675 | a53b14814ceb | 581246/184 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/kernel-mount-tree-pathwalk-paths.dot | 210 执行提交的单件冻结原件
  D210: 70ec23a6e021 | e92eca9bbbae | 88d0507a6ab3 | 834185/187 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/deferred-findings.yaml | 210 执行提交的单件冻结原件
  E210: 70ec23a6e021 | b72b6d861a77 | e8b1d9b41d60 | 351899/270 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/evidence.md | 210 执行提交的单件冻结原件
  I210: 私有冻结原件 | 私有 | 9e7c827d35ab | 53305/409 | snapshots/window-206-210/round-210/reviewer-notes/original.md | REVIEW-210 原审，今后由实际采纳件唯一嵌入定位
  OWNER: 私有冻结原件 | 私有 | fac445574896 | 1722/42 | snapshots/window-206-210/owner-resume.bound.json | 本窗 Owner 原轮
  CHECK: 私有冻结原件 | 私有 | 68e09b988e66 | 3284/73 | snapshots/window-206-210/resume-check.json | X16 恢复和权限核对
  ROLE: 私有冻结原件 | 私有 | 9ffbe1201e68 | 6449/20 | snapshots/window-206-210/roles.md | 本轮职责与暂停
  DISP: 私有冻结原件 | 私有 | e44a1b09f43c | 550/16 | snapshots/window-206-210/round-210/dispatches/design.json | 本席原生派工
  PKG: 私有冻结原件 | 私有 | e9781859904f | 471/14 | snapshots/window-206-210/round-210/package.json | 210 执行包
  STATE: 私有冻结原件 | 私有 | ca1d9434f03f | 17023/352 | snapshots/window-206-210/round-210/state.json | 已采纳裁定的设计时状态
  RH: 私有冻结原件 | 私有 | a788d096004e | 2564/29 | snapshots/window-206-210/round-210/review-handback.json | 独审交回
  XG04: 私有冻结原件 | 私有 | 8f99fc0f6863 | 4015/214 | snapshots/window-206-210/round-210/after-exec/verified.json | X16 执行 G04 的当时四 ref 及 PR
  API: 私有冻结原件 | 私有 | 443a99b1fe4b | 1834/54 | snapshots/window-206-210/round-210/after-exec/objects/verified.json | 固定及活动 Contents、API Blob 和旧树
  AGS: 私有冻结原件 | 私有 | 413a9256c55b | 4288/219 | snapshots/window-206-210/round-210/author-g00/verified.json | 210 作者首查
  STOP: 私有冻结原件 | 私有 | 00f7f5cc88e3 | 3917/151 | snapshots/window-206-210/work-210/author/author-stop.json | 同一作者 G04 与停笔
source_ranges:
  NS:
  - 27-46 | a6770d351156 | 461/20
  - 27-54 | a75fb2b0d787 | 573/28
  - 29-46 | 1560d8809275 | 412/18
  - 33-40 | 14f825ffaa72 | 239/8
  - 39-40 | 085007f1a844 | 89/2
  - 62 | 49e1e691c491 | 47/1
  - 63 | b22d29a53133 | 42/1
  - 66 | 6475b7b535b3 | 94/1
  - 66-70 | d687e171c0ae | 223/5
  - 68 | daaeb44b6322 | 48/1
  - 70 | 5ba22890f390 | 13/1
  - 72 | 15f3cb589ffc | 14/1
  - 94 | 60fe5e3d992c | 24/1
  - 96 | e1f1ef14f256 | 24/1
  - 97 | 4c8f0620a391 | 23/1
  - 99 | e936510a825d | 11/1
  - 151-154 | fd7e93b16908 | 179/4
  - 166-187 | 03a86dfac226 | 500/22
  - 170-175 | 831d93c0f13f | 139/6
  - 170-178 | 7d19ac57f5ae | 211/9
  - 173-186 | a1bf2185006f | 385/14
  - 177-186 | c5acd84e07de | 296/10
  - 180-183 | e0d77851e93e | 134/4
  - 180-186 | 2c1de13fd7ae | 224/7
  - 189-196 | 7e11fb6f06cb | 142/8
  - 191-195 | 1b630c23b369 | 102/5
  - 198-210 | 5b52da3d433a | 268/13
  - 203-210 | 9e7acb6facb3 | 143/8
  - 203-223 | a10d311eb7cc | 389/21
  - 212-223 | ef48e805557e | 245/12
  - 217-223 | 42cdb2095641 | 100/7
  - 345 | c4852867088b | 53/1
  - 349 | 43662557f846 | 17/1
  - 374 | d1e55745002c | 42/1
  - 676-681 | 7802ede2e383 | 136/6
  - 677-680 | dd580eb264bb | 94/4
  NI:
  - 210-214 | 675c1eaf25b2 | 111/5
  - 234-237 | 5d96940e3225 | 107/4
  - 397-400 | 030bb9b448be | 66/4
  - 415 | a6d796d99b6f | 22/1
  FS:
  - 1269 | b1f9ffe387bd | 26/1
  - 1272 | 6e513a49c83c | 62/1
  - 1348 | b75e9297df72 | 22/1
  - 2325-2326 | 99bd0d291062 | 106/2
  LIST:
  - 138 | f4188c94f278 | 42/1
  - 149-152 | d5e4c950806c | 100/4
  - 155-158 | c59cc61897b3 | 107/4
  - 193-196 | 32207ca82e6d | 95/4
  - 222 | 3c61aadba0a7 | 46/1
  LT:
  - 8-16 | b2fbe231f21b | 116/9
  - 13-16 | 983043009a04 | 57/4
  LC:
  - 1-2 | 555e8cba7a55 | 48/1
  DBG:
  - 6-16 | 517fd4c67f91 | 235/11
  ONCE:
  - 54-63 | ecef50d6a358 | 265/10
  ERR:
  - 15 | f8151a101a23 | 24/1
  - 18-20 | ca7c2d0feeff | 92/3
  - 26-29 | cd5ac27293a0 | 77/4
  - 26-38 | 937b024ff271 | 241/13
  - 36-39 | fefdb1eea752 | 90/4
  - 59-63 | c732c89740f1 | 110/5
  DC:
  - 108-129 | de833f38c210 | 399/22
  TIME_OPT:
  - 16 | d2c9ccf7b1c1 | 42/1
  - 16-23 | 04510170d75f | 242/8
  - 17 | a9e43b31ee18 | 29/1
  - 39-40 | 9d5c53c71845 | 55/2
  - 41 | cbbe2a0a6613 | 42/1
  TIME_PAN:
  - 79 | fbc05cdd7f27 | 32/1
  DIRECT_OPT:
  - 41 | cbbe2a0a6613 | 42/1
  DIRECT_PAN:
  - 79 | fbc05cdd7f27 | 32/1
  HIST_OPT:
  - 40 | c507a180ec1d | 29/1
  HIST_PAN:
  - 79 | 274d8814828a | 36/1
  A209:
  - 1013 | a125ac18b077 | 760/1
  B209:
  - 1028 | 8b30c17544fe | 877/1
  D209:
  - 1197 | f69e789cac78 | 4260/1
  - 1197-1204 | c86b636fc9ae | 34513/8
  - 1198 | 8203e3515792 | 4263/1
  - 1199 | f7e39503b312 | 4310/1
  - 1200 | c3a19c5d2a33 | 4310/1
  - 1201 | ee8f3c441e67 | 4315/1
  - 1202 | d7361d704930 | 4315/1
  - 1203 | 7161260c1a99 | 4370/1
  - 1204 | cab97606ce76 | 4370/1
  E209:
  - 645-646 | 121881121b3d | 67392/2
  - 784 | 82e44626a2a0 | 167/1
  - 831 | 01d2fee4afd8 | 182/1
  D208:
  - 5843 | 62140ab32c74 | 3109/1
  - 5844 | 65f6a19cdb47 | 3124/1
  - 5845 | 921bf7a3b7b4 | 3135/1
  - 5846 | 983797218126 | 3135/1
  - 5847 | 95a0bcf851a0 | 3136/1
  - 5848 | 61449def0a7d | 3136/1
  - 5849 | c0e993aa209c | 3183/1
  - 5850 | d093328de31f | 3183/1
  D207:
  - 880 | 50948b37dbb1 | 2886/1
  - 881 | a38ccc9cd64d | 2901/1
  - 882 | 01cf0dee8883 | 2912/1
  - 883 | 569f7d311792 | 2912/1
  - 884 | f04abdd31fec | 2913/1
  - 885 | d122f3abf4dc | 2913/1
  - 886 | 33635801daab | 2960/1
  - 887 | 17f14dfcba1a | 2960/1
  D206:
  - 624-625 | 0baa5eac78ba | 4240/2
  - 685 | b60ad27abb3e | 3148/1
  - 686 | 76f740c278e9 | 3163/1
  - 687 | 8468c77e67b2 | 3174/1
  - 688 | a1147f5cfe50 | 3174/1
  - 689 | a3ee80f65f86 | 3175/1
  - 690 | f622b47d3618 | 3175/1
  - 691 | 04d0e9eea82d | 3222/1
  - 692 | 78b5670dc162 | 3222/1
  D205:
  - 45 | 60b93ff53a08 | 1305/1
  - 46 | 1bdd8860ff75 | 1320/1
  - 47 | 6f7bcaaf5df6 | 1329/1
  - 48 | 5329ae174b23 | 1329/1
  - 49 | 1cedc3f4cdbf | 1330/1
  - 50 | aed37949f1af | 1330/1
  - 51 | 6ccd7dafadb6 | 1377/1
  - 52 | 3e161f20858b | 1377/1
  D204:
  - 38 | 567c3dc8b9df | 463/1
  - 39 | 9f1f0b282616 | 466/1
  - 40 | 6f13b563aa40 | 475/1
  - 41 | 746c7858f6eb | 475/1
  - 42 | 58230851bd47 | 476/1
  - 43 | 9e692c4365d3 | 476/1
  - 44 | 0193de39c3e6 | 523/1
  - 45 | 28a43f166a5a | 523/1
  AD204:
  - 276 | afc9aea6247a | 72/1
  - 277 | eada61e55d1d | 63/1
  - 278 | 5618caf2faa5 | 72/1
  - 279 | 99cc31198a3d | 72/1
  - 280 | 62cd2cef0ea7 | 73/1
  - 281 | 06663a5268e4 | 73/1
  - 282 | 7ab8a13c03e3 | 75/1
  - 283 | fee2899bbc30 | 75/1
  AD205:
  - 307 | b98c65324451 | 90/1
  - 308 | a1b086467c98 | 93/1
  - 309 | 68004fb1c621 | 102/1
  - 310 | fa8ea92e9c6f | 102/1
  - 311 | 9ac71638fe69 | 103/1
  - 312 | 8b82e228eeee | 103/1
  - 313 | e9cafde03ef5 | 105/1
  - 314 | fd56420f8ad5 | 105/1
  - 367 | 068b9bc31073 | 86/1
  - 368 | 9081fea3dbd8 | 77/1
  - 369 | 8a5d6ff84479 | 86/1
  - 370 | 60ecd61517d0 | 86/1
  - 371 | b3bd2bb3b2ee | 87/1
  - 372 | d0c4cab976ff | 87/1
  - 373 | 2bd2e70308dd | 89/1
  - 374 | 1f4a284fbef4 | 89/1
  AD206:
  - 319 | 0f1e7942ce0e | 144/1
  - 320 | 2754691a510b | 147/1
  - 321 | 0a8a9d023790 | 156/1
  - 322 | 809d0f4208f0 | 156/1
  - 323 | ae90a9082e35 | 157/1
  - 324 | 78673618897b | 157/1
  - 325 | 8d22c735c57b | 159/1
  - 326 | 5bbebd3a8978 | 159/1
  - 403-404 | 6b6f5ae54faf | 172/2
  AD207:
  - 268 | 17a336f125c3 | 647/1
  AD208:
  - 337 | 5081146cb4d5 | 28/1
  WO:
  - 577-599 | bb6ecfc14b1e | 2875/23
  - 600-610 | 409b893b1bac | 3684/11
  PRO:
  - 34-53 | 4bd9afd39d46 | 2050/20
  - 55-65 | f3b00d9d6555 | 722/11
  - 67-69 | 8bb8b1d7e473 | 179/3
  - 71-75 | 7b8fbb56cb03 | 496/5
  - 77-91 | 5c5b12d7ca83 | 1561/15
  - 92-117 | 243faf4d3be1 | 2573/26
  CONV:
  - 5-9 | 42e426bb6bf2 | 1031/5
  - 6 | 35a326e1d050 | 196/1
  - 13-24 | 408bf5d708ad | 400/12
  RETRY:
  - 40-56 | 3658429a82fb | 1605/17
  - 73-77 | 4b20a3a04946 | 750/5
  DEV:
  - 59-69 | 5dfa3c6011d0 | 203/11
  - 61-69 | 696cb2fd9b4e | 173/9
  - 62-68 | 8b3ebe9a1591 | 155/7
  - 65-68 | ac9b85e13c48 | 69/4
  - 71-81 | 5535ca77efe9 | 314/11
  - 71-86 | a38b6b579a85 | 400/16
  - 83-86 | 0cea390498cd | 85/4
  - 409-421 | 368e7e877743 | 337/13
  - 411-415 | 73308d932114 | 152/5
  - 415-421 | f70a092719e1 | 222/7
  FC:
  - 35-39 | bbd37ae85542 | 170/5
  - 57-72 | 43c3b4751073 | 448/16
  - 57-105 | cb8f5560ec95 | 1300/49
  - 69-72 | bfebe28f3d03 | 131/4
  - 77-88 | 315d9e9c49c4 | 386/12
  - 92-96 | 8d52faf90b61 | 152/5
  - 92-104 | da87c1aeb211 | 268/13
  - 96-104 | 287cd2d41c0e | 144/9
  - 97-104 | 43345707dc89 | 116/8
  - 111-133 | 015681869a00 | 456/23
  - 115-118 | 4e5aae623009 | 77/4
  - 122-123 | 3311a6dc23ea | 69/2
  - 130-133 | 8c482c3a9f59 | 78/4
  - 139-155 | 5a6489dddbf1 | 325/17
  - 145-148 | 0a723de89a74 | 138/4
  - 145-154 | 84b272e41dd5 | 201/10
  - 157-164 | d72e5a04b1b9 | 286/8
  - 170-176 | 9d3a72f5a1a7 | 210/7
  - 178-181 | 406afd1bd3e5 | 150/3
  SU:
  - 428-429 | f18b6ba7cfc4 | 32/2
  - 434-438 | 5ce7cb956431 | 90/5
  - 446 | c7fa0d9cc208 | 22/1
  - 473 | cf397231e2af | 11/1
  SH:
  - 309-312 | 62a3afeb649c | 91/4
  - 314-330 | bcc90cb31c2d | 393/17
  - 421-428 | 58431f99cbc1 | 184/8
  REG:
  - 40-46 | dd3041649be2 | 152/7
  - 44-46 | 5d578b8295c0 | 66/3
  CT:
  - 20-24 | a2d9a36123d7 | 240/5
  - 81-104 | b9d8d5e8f5e6 | 1201/24
  - 106-113 | 4fdc0ab8206f | 323/8
  STAT:
  - 18 | ef9ca90b33e6 | 53/1
  VH:
  - 55 | e7ee556022aa | 30/1
  - 69-74 | 1d4abb90f2f1 | 204/6
  MH:
  - 41-56 | dfeff76d414f | 497/16
  - 83-86 | 3677d05a6b50 | 102/4
  DH:
  - 81 | ed43a22c50cd | 60/1
  - 281-286 | be0d20f1859f | 128/6
  ENO:
  - 18 | 5ad3c59b34cb | 40/1
  - 22 | 9f55e9d072e9 | 49/1
  - 28 | e4a274862462 | 43/1
  C74:
  - 52-53 | f3e878122157 | 390/2
  - 68-70 | afe4d81201b0 | 331/3
  C276:
  - 429 | a42374f54a63 | 1691/1
  C277:
  - 428 | b0d4461b1697 | 642/1
  C280:
  - 670-696 | 10561b70a531 | 9188/27
  - 688-696 | 1c3adb9efb9c | 5522/9
  AD209:
  - 89-91 | 5e5169417e8e | 67/3
  - 303-307 | 10dc67c9431c | 3411/5
  - 496-498 | 98a5147da6ea | 595/3
  K209:
  - 158-165 | 58624b850486 | 712/8
  M210:
  - 32-34 | 7567534c5822 | 15812/3
  - 46-48 | 27a95f86cfcf | 19706/3
  - 73-95 | a76587697cd0 | 1743/23
  - 92-93 | 2f87ff202b3f | 82/2
  T210:
  - 32-34 | 2cf0abfb77d3 | 25905/3
  - 53 | b8bc96d372a9 | 691/1
  - 62 | e0f57ba43b93 | 1241/1
  - 64 | 169cad34033c | 967/1
  - 85 | 15dee3313e8e | 1422/1
  - 122 | 52345f400e04 | 1844/1
  A210:
  - 42-76 | 8aecda3ffcb7 | 139522/35
  - 44 | f6b2af8451f3 | 4450/1
  - 50 | 312f626da51d | 2090/1
  - 57 | 06220883b615 | 3112/1
  - 57-76 | 0b6fd63acb2b | 108777/20
  - 58 | f80bddf98840 | 5257/1
  - 59 | 4a084777ac1d | 6043/1
  - 60 | 39cc58bbffae | 4683/1
  - 61 | 9896be581f9b | 5257/1
  - 62 | 7e049894945d | 7402/1
  - 62-63 | 58642b76599a | 10514/2
  - 63 | 944bcdcb23db | 3112/1
  - 64 | 97ecae5ca9f5 | 5257/1
  - 66 | 15ce2527c650 | 6158/1
  - 67 | f9cec2417e01 | 7518/1
  - 68 | ee7fd9a317d2 | 3228/1
  - 69 | b8c05be0f10e | 5264/1
  - 70 | 123a573e3f6d | 8184/1
  - 71 | 31a723bc50e1 | 8207/1
  - 72 | 4108e73b03f1 | 7227/1
  - 73 | 2c968221e49d | 6159/1
  - 74 | 6278d0b473ba | 3228/1
  - 75 | c94fa33909f5 | 5264/1
  - 76 | d586ae186066 | 8207/1
  - 97-114 | 6a3fb400eb98 | 752/18
  - 115-178 | c18da7cb9e10 | 91064/64
  - 116 | 09eda38d4225 | 1169/1
  - 118 | a596b582d13c | 1181/1
  - 119 | 930c93b383df | 374/1
  - 124 | 0eb889824a72 | 1912/1
  - 126 | 1a48ee0d2de1 | 1741/1
  - 127 | 5260ad34cea8 | 1450/1
  - 131 | 76028c9ccde6 | 964/1
  - 132 | 91ae7af3b4bb | 1912/1
  - 133 | 90b2a659c816 | 2167/1
  - 134 | 939f605033bb | 2301/1
  - 135 | 9c2d75f210f3 | 2228/1
  - 136 | e6c2f9217a8c | 1918/1
  - 137 | b8be47dd099c | 1116/1
  - 138 | 212476747ec9 | 1618/1
  - 140 | 8bc13b99e60c | 1153/1
  - 142 | 2d35d276d2a4 | 2301/1
  - 143 | 58f61affabe5 | 1927/1
  - 148 | 4b62c94b7336 | 1912/1
  - 150 | 48b3ed60894a | 1741/1
  - 151 | ffa0cf8b2bd2 | 1450/1
  - 155 | 97ee7612abfe | 964/1
  - 156 | 45255fd3c28f | 2657/1
  - 157 | c39af6950bb3 | 2168/1
  - 158 | fc577163eedd | 2303/1
  - 159 | 91b65dbf3903 | 2544/1
  - 160 | 8e33df713808 | 1911/1
  - 161 | 423e3edb4dc7 | 1884/1
  - 162 | 50166b3ccb10 | 1618/1
  - 163 | d73b822eb0b0 | 964/1
  - 164 | b6057d0fefea | 1169/1
  - 165 | 35d6ab513bcc | 928/1
  - 166 | 06c0a1dea6e3 | 1181/1
  - 167 | 5ae7834baaf1 | 374/1
  - 168 | 6ab460ad0b16 | 364/1
  - 169 | 6022b4a921f8 | 366/1
  - 170 | 43d0ff26d5e8 | 1616/1
  - 172 | 8f8778d3c31f | 1912/1
  - 174 | 4c1baf52aafb | 1741/1
  - 175 | 80cd4c5b3405 | 1450/1
  - 179-188 | 8c7905e63a56 | 7875/10
  B210:
  - 42-76 | 36e958ff937a | 139627/35
  - 44 | b423e5cd31af | 4453/1
  - 50 | 3c9d794771f7 | 2093/1
  - 57 | d33d52de8b02 | 3115/1
  - 57-76 | dee33b205dca | 108837/20
  - 58 | 0051fccfd189 | 5260/1
  - 59 | b15d142fd657 | 6046/1
  - 60 | 0ee8acf32f24 | 4686/1
  - 61 | 3dc27cac1031 | 5260/1
  - 62 | 9626923b27a6 | 7405/1
  - 62-63 | 5f8b04171c36 | 10520/2
  - 63 | 9f761b46089c | 3115/1
  - 64 | 4ef6fac70d8d | 5260/1
  - 66 | cd2945b268ef | 6161/1
  - 67 | 59512c0ccda5 | 7521/1
  - 68 | f9f31280f9ed | 3231/1
  - 69 | 7195d468eef7 | 5267/1
  - 70 | 4d35473e327b | 8187/1
  - 71 | 09db1aaee02a | 8210/1
  - 72 | 3a7004aaeef5 | 7230/1
  - 73 | 938c0bc0708e | 6162/1
  - 74 | a7faaaad9f86 | 3231/1
  - 75 | 6b9e1ffaad27 | 5267/1
  - 76 | 3e816c3607f0 | 8210/1
  - 97-102 | ca1202b562ca | 7834/6
  - 103-184 | fd7e18f337c8 | 106263/82
  - 115 | 6812f00f9572 | 1119/1
  - 118 | 5f6f02a00f2d | 1119/1
  - 119 | f04a6d2ba3cb | 1119/1
  - 122 | 2ee389e9d180 | 1354/1
  - 123 | 48f719f9258f | 2201/1
  - 124 | 672990b62ea4 | 2201/1
  - 125 | 9bae57e0dc41 | 1338/1
  - 126 | 341b54d21faa | 2201/1
  - 127 | e722d2447fdd | 3050/1
  - 128 | a21b0c6525cb | 1354/1
  - 129 | 25287eb9f74a | 2202/1
  - 133 | 0dd6eba6a71a | 2484/1
  - 136 | a198f66785db | 2485/1
  - 137 | 23b41d71d37c | 1067/1
  - 140 | e016f0f0bd65 | 1366/1
  - 141 | f313704dfc3d | 2000/1
  - 142 | ce2d83b479f1 | 2634/1
  - 143 | 8d820964e00b | 2634/1
  - 144 | 83440150e5ff | 2000/1
  - 145 | 9426e73414b6 | 2636/1
  - 146 | 2198292913d8 | 1366/1
  - 147 | beb1f65b19f6 | 2001/1
  - 149 | 451cc9e899df | 445/1
  - 150 | d457987f428e | 1695/1
  - 151 | c086dfe5fb50 | 2583/1
  - 152 | 29470891ae9a | 2218/1
  - 153 | 07b4322c1a45 | 1695/1
  - 154 | a70089d6ba0e | 2965/1
  - 155 | fe38ff5c8f3e | 445/1
  - 156 | 8393208f49ce | 1696/1
  - 160 | 9999a581587c | 2211/1
  - 163 | 5acfe84263a9 | 2200/1
  - 164 | fa54de87ddc9 | 433/1
  - 169 | 97708ab1bffa | 1311/1
  - 172 | 97539f64fcef | 2207/1
  - 173 | dc799f24ab48 | 435/1
  - 178 | ad1e8d5c336a | 1897/1
  - 181 | 20735db18275 | 1897/1
  - 182 | a034d7e9439b | 1895/1
  D210:
  - 39-174 | 5a743753d889 | 737893/136
  - 173-186 | 1ff1c39f9e67 | 63137/14
  - 184-187 | 8682e389c5aa | 31867/4
  - 185-187 | dac071d272b2 | 29546/3
  E210:
  - 39 | a3025f4c7642 | 18204/1
  - 47 | 0bca319f61b1 | 40869/1
  - 47-48 | a696bc652ab3 | 81742/2
  - 48 | 27fcab520519 | 40873/1
  - 66-73 | 7dc4e9faf4b1 | 248/8
  - 78-85 | 97e1ca2de731 | 168/8
  - 90-98 | adde6b6d5ce4 | 286/9
  - 103-110 | 4b846c506ed8 | 169/8
  - 115-122 | a6cad673e1bf | 174/8
  - 128-134 | cd044dcaa45e | 125/7
  - 200-223 | e225b448440b | 39515/24
  - 201 | ae26b2cacd9e | 2008/1
  - 203 | 3775e553fafa | 2396/1
  - 203-204 | 0d2ee9887212 | 4717/2
  - 204 | a4cf68b6fd7f | 2321/1
  - 209 | 0c1e0de74af8 | 2753/1
  - 211 | e4083ceab1f5 | 2398/1
  - 211-212 | 8a1536222307 | 5035/2
  - 212 | adc10da9b901 | 2637/1
  - 217 | 38dc5a410aa5 | 1265/1
  - 219 | 41428e0d2b5b | 1276/1
  - 219-220 | b4a405957eda | 1744/2
  - 220 | 830ec4a4e04a | 468/1
  - 229-252 | d1c8507b5547 | 39779/24
  - 230 | 2ca8b9f63c68 | 2019/1
  - 232 | 41ef421af533 | 2407/1
  - 232-233 | c8c4a6bcbae4 | 4739/2
  - 233 | 75d055aa7c7d | 2332/1
  - 238 | dbd95288d17e | 2764/1
  - 240 | 3366781371b5 | 2409/1
  - 240-241 | 11851c5af43e | 5057/2
  - 241 | cdc366ee7eed | 2648/1
  - 246 | 39bf41ce4388 | 1276/1
  - 248 | e5f336848efc | 1287/1
  - 248-249 | adc213a673ab | 1766/2
  - 249 | 9eb01629a60a | 479/1
  I210:
  - 93-108 | ace6b21cb0de | 2214/16
  - 102 | e5f4e2c05482 | 711/1
  - 117-131 | fe0b1d54b0dd | 3504/15
  - 132-163 | 5ba5bb3df3c1 | 5857/32
  - 164-188 | f0407aedcb77 | 2704/25
  - 189-205 | 662594b85d33 | 6573/17
  - 206-218 | 14b05528ea35 | 8455/13
  - 208 | 62100499cb14 | 2392/1
  - 210 | 19066db19e7c | 575/1
  - 212 | bc979a4145b3 | 2063/1
  - 214 | 492b4f374e4a | 473/1
  - 216 | 82257232c17f | 2264/1
  - 218 | 7cb94ea2b546 | 639/1
  - 220-241 | 5fb9de03e610 | 4375/22
  - 242-381 | 8976ac2b1870 | 9598/140
  - 375-381 | ca4c50d7f8a7 | 543/7
  - 376-377 | 76ef1f2c50b1 | 160/2
  - 378 | b45f0034c99b | 55/1
  - 379 | 46f9c69f6f55 | 91/1
  - 380 | 5e2e3a84d8e6 | 91/1
  - 381 | e555c93b0ef5 | 91/1
  - 383-395 | b20494ab693c | 1394/13
  OWNER:
  - 1-12 | 0e3c5ff70812 | 460/12
  - 3 | d8d8eb9c5d2b | 101/1
  CHECK:
  - 1-12 | 414abf73893c | 808/12
  ROLE:
  - 8-20 | bc93ba82a49b | 4238/13
  DISP:
  - 1-13 | ed07e141df54 | 454/13
  - 2 | 827b4d207154 | 53/1
  - 4 | 9b08176b83bf | 28/1
  - 5 | 6ce858ee5f54 | 19/1
  - 12 | 680c9c3d8a7b | 50/1
  PKG:
  - 1-12 | e291f585008e | 374/12
  STATE:
  - 2 | 64b6fa9b0b2b | 29/1
  - 135 | f217fb08b75f | 16/1
  - 167 | 43cbac6ec9a8 | 16/1
  - 326 | 62ae9a32786e | 24/1
  - 330 | d581fc1bb033 | 20/1
  RH:
  - 1-15 | bf33eaebbe0c | 326/15
  - 4 | 19b284713318 | 38/1
  - 6 | b4c80ac3ddeb | 18/1
  - 25 | 68307e236b26 | 112/1
  - 26 | bd584a949d10 | 80/1
  XG04:
  - 1-9 | e2a35c9127df | 306/9
  - 4 | d66d514556e1 | 12/1
  - 10 | 0000aab9cf58 | 11/1
  - 14-28 | 846d6290deee | 279/15
  - 39-57 | 9ca92882f4d0 | 340/19
  - 199-200 | 8d9a879f23c6 | 58/2
  API:
  - 1-16 | 4253eee17249 | 401/16
  - 6-12 | 23ff5ebd776a | 123/7
  - 11 | a7e059249aed | 23/1
  - 13 | 67ca696dd3f9 | 34/1
  - 15 | 0646c0bf0395 | 13/1
  AGS:
  - 1-8 | 90cc0e57dc45 | 302/8
  - 2 | ab1bb35a1c02 | 37/1
  - 4 | d66d514556e1 | 12/1
  - 215 | 7ca2c7f4d26a | 60/1
  STOP:
  - 1-13 | dfcfea6e51a8 | 481/13
  - 7 | ffc59b990499 | 24/1
  - 8 | 9443b0b792a5 | 41/1
  - 13 | cc4dcd0ae9f6 | 24/1
  - 127 | 290ba6b3e6e7 | 51/1
mandatory_quote_windows:
  Q1:
    source: FC
    symbol: alloc_fs_context
    definition:
    - 57
    - 105
    window:
    - 92
    - 96
    bytes: 152
    LF: 5
    TAB: 5
    sha256_short12: 8d52faf90b61
  Q2:
    source: FC
    symbol: legacy_get_tree
    definition:
    - 139
    - 155
    window:
    - 145
    - 148
    bytes: 138
    LF: 4
    TAB: 8
    sha256_short12: 0a723de89a74
  Q3:
    source: DEV
    symbol: public_dev_mount
    definition:
    - 61
    - 69
    window:
    - 65
    - 68
    bytes: 69
    LF: 4
    TAB: 3
    sha256_short12: ac9b85e13c48
  Q4:
    source: NS
    symbol: alloc_vfsmnt
    definition:
    - 27
    - 54
    window:
    - 39
    - 40
    bytes: 89
    LF: 2
    TAB: 4
    sha256_short12: 085007f1a844
  Q5:
    source: NS
    symbol: vfs_create_mount
    definition:
    - 166
    - 187
    window:
    - 180
    - 183
    bytes: 134
    LF: 4
    TAB: 10
    sha256_short12: e0d77851e93e
  Q6:
    source: FC
    symbol: put_fs_context
    definition:
    - 111
    - 133
    window:
    - 122
    - 123
    bytes: 69
    LF: 2
    TAB: 3
    sha256_short12: 3311a6dc23ea
---

# 第 211 批　同名 devtmpfs 的上下文、共享根和独立挂载实例

两份名为 devtmpfs 的文件系统类型如何产生各自的挂载实例？通过内部类型创建首个实例后，再通过公开类型挂载时，究竟从哪个对象取得根，哪些字段和链头属于新挂载？第 211 批将初始化回调、取根、构造 mount 和释放临时上下文放在同一条可复算的调用链上。交付对象是固定源码上的普通功能模型。第 210 批裁定、检查点与本合同由 X16 同轮发表、独立回读后，流程停在新作者派发前。

## 授权、冻结原件与基线

正式执行源为 MyOS2 工作令第 30、31 条及 Owner 在 X16 原处的现行决定。Owner 的 12 月 19 日原轮 01a28c78-1aae-7d20-a741-3d4dbc5552d9 仅恢复 206 至 210。12 月 15 日节拍原轮 01a277b3-3e3d-7212-8fe0-8889d75dea13 仍适用。MA 1.1-r10.359 已按工作令采用，候选、旧端交接或其他项目的角色说明均不自行授予 211 工作权。本席按本轮原生派工完成 28 项原文的 13 段个人阅读，13 段均有返回及随后独立确认，末行为 FULL-RULES.md L572。本席只设计本合同。[WO L577–599](https://github.com/08822407d/MyOS2/blob/c851c1021562/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L577-L599) [WO L600–610](https://github.com/08822407d/MyOS2/blob/c851c1021562/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L600-L610) 〔OWNER L1–12，0e3c5ff70812〕 〔CHECK L1–12，414abf73893c〕 〔ROLE L8–20，bc93ba82a49b〕 〔DISP L1–13，ed07e141df54〕

冻结口径分三次登记。原 280 合同设计者为 DESIGN-210（01a28d67-4c5f-72a1-902a-cde644683bb1）。EXEC-70（01a28d7b-3a98-7651-b460-9144f1e87139，gpt-6.2-sol / max）本人首次 G00 于上海 16:47:22，六件发表在执行提交 70ec23a6e021，唯一父 c1aa06f3db5c。X16 于 17:16:36 核执行 G04，作者另取原件于 17:17:27 通过并于 17:18:18 停笔。执行非树对象 2584→2590，旧树保留，六件合计 2446881 字节。作者停笔账为 75 已闭、2 开放文档、60 技术待证，共 137。原 PR 的唯一作者回执可按原单定位。[210 作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7864481969) 〔AGS L1–8，90cc0e57dc45〕 〔XG04 L1–9，e2a35c9127df〕 〔API L1–16，4253eee17249〕 〔STOP L1–13，dfcfea6e51a8〕 〔I210 L93–108，ace6b21cb0de〕 〔I210 L220–241，5fb9de03e610〕

REVIEW-210（01a28d98-b018-7c02-ab4e-7d11f628096f，gpt-6.2-astra / max）具名原审 I210 共 409 物理行，原字节 SHA-256 短 12 为 9e7c827d35ab。X16 采纳 PASS_BOUNDED_SOURCE_MODEL 与 RETURN_DOCUMENTATION。四次接挂有 12 次挂载字段写、16 次邻接写、4 次 count 写。W/L/Y 探测各 14/10/5，命中各 6/3/1，W 到达候选 9 次。旧两图各为 64 坐标、50 正格、14 零格、62 次过边。W03/W06/W07 样本各 24/19/5/26。R209-01、R209-02 分开签闭。新开 R210-01、R210-02、R210-03。审后为 77 已闭、3 开放文档、60 技术待证，共 140。双方 P6 均 6/6/0。〔I210 L117–131，fe0b1d54b0dd〕 〔I210 L132–163，5ba5bb3df3c1〕 〔I210 L164–188，f0407aedcb77〕 〔I210 L189–205，662594b85d33〕 〔I210 L206–218，14b05528ea35〕 〔I210 L375–381，ca4c50d7f8a7〕 〔PKG L1–12，e291f585008e〕 〔RH L1–15，bf33eaebbe0c〕 〔I210 L383–395，b20494ab693c〕

固定三件的前一组来自 lead@c851c1021562，即 280 号合同、209 采纳 AD209 与检查点 K209。AD209 L89–498 为 I209 唯一原文，原行加 88。206–209 更早的嵌入和签名按各实际版本重取。210 的新采纳、检查点及 281 合同的目标路径见元数据 next_release_inputs，发表前尚无该次提交。将来的 G00 从三件同批实际发表的 commit、parent、tree、活动及固定 Contents 和 API Blob，找出 I210 整份原字节的唯一嵌入，记录外层起行、逐项偏移与新旧署名。此时不预填这些对象和页数。[AD209 L89–91](https://github.com/08822407d/MyOS2/blob/c851c1021562/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209-review.md#L89-L91) [AD209 L496–498](https://github.com/08822407d/MyOS2/blob/c851c1021562/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209-review.md#L496-L498) [K209 L158–165](https://github.com/08822407d/MyOS2/blob/c851c1021562/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-19-dcache-directory-cursor209-reviewed-mount-tree-pathwalk210.md#L158-L165) [C280 L670–696](https://github.com/08822407d/MyOS2/blob/c851c1021562/agent-workspace/lead/MYOS2-LEAD-002/280-kernel-mount-tree-pathwalk-contract.md#L670-L696)

210 执行 G04 时的四支非树对象数为 lead 2019、exec 2590、time 1107、master 1256。PR16 issue 47/0、inline 0、reviews 1/0，PR17 issue 100/100/100/100/22/0、inline 0、reviews 30/0。两原帖正文分别为 65532、65507 个 UTF-16 单元。512 个既有正标记各一、873 个负标记各零。此组为 210 执行节点的历史基线。新三件发出后另核 lead 节点；以后若获授权，211 作者还须本人核取当时基线。〔I210 L102，e5f4e2c05482〕 〔XG04 L14–28，846d6290deee〕 〔XG04 L39–57，9ca92882f4d0〕 〔XG04 L199–200，8d9a879f23c6〕 〔API L6–12，23ff5ebd776a〕

截至本合同交稿为五批 4/5、X16 累计 9、交接周期 9/20。仅在 X16 对 210 裁定、检查点和本合同实际发表并成功回读后计 5/5、X16=10、10/20。旧累计 C12=9、C13=1、X14=22、X15=10。回读后停在派发 211 作者之前，FIVE_BATCH_HOLD，execution_status 为 HOLD_UNTIL_OWNER_RESUMES。作者和独审均未派，211 首次 G00 未取，211 结果目录未建。下一个动作须 Owner 在 X16 本人原处另行恢复并规定范围。若继续分析，首次到 220 批角色收尾及发表回读后换代，后为 240、260、280，各五批的暂停照办。到 300 或提前完成全部分析即停。本批工作交付、代际交接与个人命名权各循其原授权。

## 旧题与新题的接点

74 合同检查 devtmpfs_init 的线程创建和完成通知，把 vfs_kern_mount 当作调用点。276/206 合同在登记表中辨认两个同名类型，查找只到给 fs_context_for_mount 传入类型。277/207 从已有上下文或回调输入开始，求各容量字段。280/210 从 P0 给定根、挂载实例及空链开始，继续挂接和行走。211 向前接 210 的 P0，将一次真实内部调用设为起点，把两个同名类型指针分流、公开挂载怎样再取得超级块的根、新旧实例在字段及身份上的关系验证到外层返回和上下文收尾。去重按 210 发布前固定 lead 的历次合同复核，表述限于所读合同的交付范围。[C74 L52–53](https://github.com/08822407d/MyOS2/blob/c851c1021562/agent-workspace/lead/MYOS2-LEAD-002/74-user-devtmpfs-setup-contract.md#L52-L53) [C74 L68–70](https://github.com/08822407d/MyOS2/blob/c851c1021562/agent-workspace/lead/MYOS2-LEAD-002/74-user-devtmpfs-setup-contract.md#L68-L70) [C276 L429](https://github.com/08822407d/MyOS2/blob/c851c1021562/agent-workspace/lead/MYOS2-LEAD-002/276-kernel-fs-type-registry-contract.md#L429) [C277 L428](https://github.com/08822407d/MyOS2/blob/c851c1021562/agent-workspace/lead/MYOS2-LEAD-002/277-kernel-superblock-statfs-contract.md#L428) [C280 L688–696](https://github.com/08822407d/MyOS2/blob/c851c1021562/agent-workspace/lead/MYOS2-LEAD-002/280-kernel-mount-tree-pathwalk-contract.md#L688-L696) [DEV L71–86](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/base/devtmpfs.c#L71-L86) [DEV L409–421](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/base/devtmpfs.c#L409-L421)

## 静态输入与共同观察点

基线为 refs/remotes/origin/time@a039d9803ade。I 表示 DEV 的 internal_fs_type，P 表示 dev_fs_type。二者各自的 name 字符串内容为 devtmpfs，只按其输入类型对象绑定的函数槽选择回调。给定所有符号对象均有效，零分配成功时各对象以全零字段起始、新分配对象彼此不同。分配器内部、布局地址、竞态与并发不进入本题。规定的正常错误返回只作为固定接口的抽象输入。仅考察上下文分配或给定取根回调的指定成功/失败分支，进入挂载构造后 mount_s 与名字缓冲区的分配均成功。函数式输入、符号相等关系、C 自动变量和结构成员须分别记名。[DEV L59–69](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/base/devtmpfs.c#L59-L69) [DEV L71–81](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/base/devtmpfs.c#L71-L81) [DEV L83–86](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/base/devtmpfs.c#L83-L86) [FS L2325–2326](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L2325-L2326) [FC L57–72](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/fs_context.c#L57-L72) [NS L27–46](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namespace.c#L27-L46)

1. 从 vfs_kern_mount 或另给的 kern_mount 调用逐栈列 type、flags、name、data。分列 fs_context_for_mount 的 reference=NULL、mask=0、purpose=FS_CONTEXT_FOR_MOUNT，alloc_fs_context 的实写，get_filesystem 的直接返回。给出原回调槽值、L93 的真假、L94 的备选绑定、实际 init 调用、私有对象和 ops 表、need_free 设置及其时机。I 的 ctx.mode 基于 SH 的赋值和 S_ISVTX 原宏，分别处理源码注释、实际执行及初值。P 的 zeroed legacy_data 与 fs_private 指针分列。[NS L198–210](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namespace.c#L198-L210) [NS L212–223](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namespace.c#L212-L223) [NS L676–681](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namespace.c#L676-L681) [FC L178–181](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/fs_context.c#L178-L181) [FC L69–72](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/fs_context.c#L69-L72) [FC L77–88](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/fs_context.c#L77-L88) [FC L92–104](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/fs_context.c#L92-L104) [REG L40–46](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/filesystems.c#L40-L46) [CT L20–24](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs_context.h#L20-L24) [CT L81–104](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs_context.h#L81-L104) [FC L35–39](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/fs_context.c#L35-L39) [SH L421–428](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/shmem.c#L421-L428) [STAT L18](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/linux/stat.h#L18) [FC L170–176](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/fs_context.c#L170-L176)
2. 逐层列 fs_context_operations 的 get_tree 与 free 声明、两次候选分派、真实 get_tree 接收的 fc、int 返回和回传条件。I 的 shmem_get_tree 以 get_tree_nodev(fc,shmem_fill_super) 为固定接口边界，返回值和成功时 root 由题设供给。P 的 legacy_get_tree 以原四参调用 P.mount，另记 public_dev_mount 从全局 mnt 取 sb、从 sb 取 s_root 并传 dget。dget 的直接返回和 dput 的已读作用各有原行。旧 mnt->mnt_root 与 sb->s_root 由夹具明确给出。区分根写入、从 dentry 取 d_sb、函数返回与下一层读取。[CT L106–113](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs_context.h#L106-L113) [SH L309–312](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/shmem.c#L309-L312) [SH L314–330](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/shmem.c#L314-L330) [FC L139–155](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/fs_context.c#L139-L155) [FC L157–164](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/fs_context.c#L157-L164) [DEV L65–68](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/base/devtmpfs.c#L65-L68) [FS L1348](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L1348) [DH L81](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/dcache.h#L81) [DH L281–286](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/dcache.h#L281-L286) [DC L108–129](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c#L108-L129) [SU L428–429](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/super.c#L428-L429) [SU L434–438](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/super.c#L434-L438) [SU L446](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/super.c#L446) [SU L473](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/super.c#L473)
3. 对成功实例给出 vfsmount_s 内嵌对象与外层 mount_s 的身份、mnt_sb、mnt_root、mnt_mountpoint、mnt_parent、mnt_flags、mnt_devname 的输入指针、拷贝目标及值、mnt_mounts 的 count/anchor.next/anchor.prev、mnt_child.next/prev。记录原顺序与每个指针目标。由名称选择、len、分配长、终止字符先写的下标与 memcpy 的精确字节数推导名称。单独核 SB_KERNMOUNT、SB_SILENT 与 MNT_INTERNAL 三个宏所在命名空间、位及直接写入，列出真正读取的标志和保留零值。链头初始化从 NS 两行进入 LIST 各函数，给 WRITE_ONCE 本体、定义条件和适用范围。[NS L170–178](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namespace.c#L170-L178) [NS L180–186](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namespace.c#L180-L186) [NS L29–46](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namespace.c#L29-L46) [FS L1269](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L1269) [FS L1272](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L1272) [VH L55](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/mount.h#L55) [VH L69–74](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/mount.h#L69-L74) [MH L41–56](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/mount.h#L41-L56) [MH L83–86](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/mount.h#L83-L86) [LT L8–16](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list_types.h#L8-L16) [LIST L138](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L138) [LIST L149–152](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L149-L152) [LIST L155–158](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L155-L158) [LC L1–2](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.c#L1-L2) [DBG L6–16](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/compiler/myos_debug_option.h#L6-L16) [ONCE L54–63](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/rwonce.h#L54-L63)
4. 从进入 put_fs_context 的实际调用栈核根存在与否、dput 参数、fc.root 清空、need_free && ops && ops->free 的按序短路及所调用 free 的原体、put_filesystem、kfree((const void *)fc->source) 与最终 kfree(fc)。即使实参为 NULL，已达的函数调用仍登记。每次顺序区分读、测试、赋值、调用和返回，标明类型、对象、局部值及本行窄窗。观测点为释放前及外层返回的挂载，不读取已释放上下文。真实引用计数、内存分配/释放效果和挂载存续均由各自待证门处理。[FC L97–104](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/fs_context.c#L97-L104) [FC L115–118](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/fs_context.c#L115-L118) [FC L122–123](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/fs_context.c#L122-L123) [FC L130–133](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/fs_context.c#L130-L133) [REG L44–46](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/filesystems.c#L44-L46) [NS L191–195](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namespace.c#L191-L195) [NS L217–223](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namespace.c#L217-L223)

### W　八个彼此独立的包装调用

下表是在纸面固定的输入。除明定失败外，初始化所需分配均成功；旧全局只在 P 成功回调中读取。I 的成功边界提供唯一新根 rI 及超级块 sI，rI.d_sb=sI，sI.s_root=rI。P 的已给定全局嵌入 vfsmount G 位于既有 mount MG，G.mnt_sb=S，S.s_root=r，r.d_sb=S。各 W 重新取各自的旧对象。源码入参 name 与 fc.source 各列，不从相同字符串推断相同对象。W 不给驱动全局 mnt 赋值，真实全局赋值仅在下节 S1 给定。

| 案 | 调用及分支条件 |
|---|---|
| W01 | vfs_kern_mount(NULL, 0, NULL, NULL)。从 type 首门至返回。 |
| W02 | vfs_kern_mount(I, 0, "inner", NULL)。唯一失败为 FC L65 上下文分配返回 NULL。 |
| W03 | vfs_kern_mount(P, 0, "old", NULL)。FC L65 成功，FC L171 的 legacy 私有分配返回 NULL。 |
| W04 | vfs_kern_mount(I, 0, "inner", NULL)。初始化成功，SH L311 边界返回 -ENOMEM，fc.root 保持 NULL。 |
| W05 | vfs_kern_mount(I, 0, "devtmpfs", opts)，opts 是有效的 "mode=0755" 数组。内部取根成功。 |
| W06 | vfs_kern_mount(P, SB_KERNMOUNT 加 SB_SILENT 的按位或, "outer", opts)。全局 G.mnt_root=q，q 与 r 为两个不同的有效目录项，q.d_sb=S。 |
| W07 | kern_mount(I)。按真实包装函数传参，内部取根成功。 |
| W08 | vfs_kern_mount(P, 0, NULL, NULL)。全局 G.mnt_root=r，给出同根与相同挂载对象两种等式各自的判断。 |

每案两路分别给外层返回类型、普通指针/编码错误、数值或符号身份、调用次数、是否发生内部与外部 put、类型回调的实参和动作、最终新对象及可观察输入。W02 与 W03 均在外层检查同一错误门，内部已成功建立的上下文和清理动作不同。W04 的 int 错误穿过 vfs_get_tree 后由 fc_mount 编码，再经外层 put 返回。W05/W06 的有效名字和数据须与 NS L212–215 的注释及源码中实际传到 callback 的字段区分。W06 单独列 G.mnt_root、G.mnt_sb、G.mnt_sb->s_root、新 mnt.mnt_root。根复用不能当作复用旧挂载。核 ERR_PTR、PTR_ERR、IS_ERR、ERR_CAST 的输入输出类型及符号值，无须假定机器地址。[ERR L15](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/err.h#L15) [ERR L18–20](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/err.h#L18-L20) [ERR L26–38](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/err.h#L26-L38) [ERR L59–63](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/err.h#L59-L63) [ENO L18](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/errno-base.h#L18) [ENO L22](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/errno-base.h#L22) [ENO L28](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/errno-base.h#L28) [DEV L62–68](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/base/devtmpfs.c#L62-L68) [NS L203–210](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namespace.c#L203-L210) [NS L212–223](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namespace.c#L212-L223)

### S　从真实赋值接起的三个连续调用

S1 从 DEV L411、413、415 进入，用 W05 的成功条件单独求一次，将返回的嵌入 vfsmount 写入驱动全局 mnt，保留该 mount M1、它的 sI 与 rI。S2 给定调用 vfs_kern_mount(P,0,"alias",NULL)。S3 接着调用 kern_mount(P)。S2、S3 各分配新的有效上下文和新的 mount，分别记作 M2、M3。纸面分别列每步前后驱动全局所指及局部 mnt、回调接收的四个实参、新实例自身的锚和双向自链、在 M1/M2/M3 上逐对比较的 root、sb、父对象、挂载对象、mnt_flags 与 devname 字符串/缓冲区身份。FC 的生命周期和三个持久的符号挂载分开。S1 后 DEV L421 的公开类型登记是源码导航；S2/S3 调用由合同给定，不把它们写成 init 函数的后续原语句。[DEV L411–415](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/base/devtmpfs.c#L411-L415) [DEV L415–421](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/base/devtmpfs.c#L415-L421) [NS L677–680](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namespace.c#L677-L680) [FC L145–154](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/fs_context.c#L145-L154) [NS L173–186](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namespace.c#L173-L186)

### C　直接调用三个有效上下文

| 案 | 固定输入和观察 |
|---|---|
| C01 | 已给 fc.root=r、r.d_sb=S，fc.source 指向有效空 C 字符串，sb_flags=SB_SILENT。先 fc_mount，再对同一原上下文直接 vfs_create_mount。分别记两个返回、get_tree 是否进入回调、空串与 NULL 的名字选择、目标分配及 memcpy 长度。 |
| C02 | 已给 fc.root=r、r.d_sb=S，fc.source="vol-A"，sb_flags 为 SB_KERNMOUNT 与 SB_SILENT 按位或。直接 vfs_create_mount，核源字节、目标字节/终止位、挂载 flag 和结构返回。 |
| C03 | 有效 fc、fc.root=NULL、source="unused"、sb_flags=0。直接 vfs_create_mount 至原早返，不借用 fc_mount 边界。 |

C 的直接 API 不自动触发 NS L222 的外层 put。C01 两次调用之间无额外动作。按函数层级区分 -EBUSY、-EINVAL、-ENOMEM 在产生处的 int/long 与编码返回的指针，以及 C01 两次调用对同一输入的不同结果。[SU L428–429](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/super.c#L428-L429) [NS L170–175](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namespace.c#L170-L175) [NS L189–196](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namespace.c#L189-L196) [NS L33–40](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namespace.c#L33-L40) [NS L177–186](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namespace.c#L177-L186)

## 两路推演、实边和抽样

A 由程序语句顺序，从输入正向记录每次调用与对象状态。B 由类型对象→init→ops→get_tree/free 分派表和 mount/context 生命周期另起，从每个固定输入计算另一份完整记录。两路各自完成全部 W、S、C、各阶段写入/短路和退回项复算，不能从另一件汇总复制结果。A 在 facts-and-boundaries.yaml 给明确有向边、坐标与实到路径。B 在 kernel-devtmpfs-mount-context-paths.dot 的有向边属性内保存每案可独立解码的 JSON，并从真实 src -> dst 和实际属性重算。每案内的动作与返回按其真实函数顺序记录。S 与 C 各自另有状态、端点及回读，不并入 W 图的分母。

两图均以包装函数出现的分支运行为边界，十个节点 TYPE、BAD_TYPE、INIT、BAD_FC、GET、PUT_ERR、MAKE、PUT_OK、DONE_ERR、DONE_OK。BAD_TYPE、BAD_FC、DONE_ERR、DONE_OK 为终点，入边包含各自返回；原栈内统一收尾按实际路径分开建模。E1 TYPE→BAD_TYPE（NS L205 真，L206 编码）。E2 TYPE→INIT（L205 假，L208 建上下文，进入 INIT 后观察返回）。E3 INIT→BAD_FC（L209 真，L210 转换后返回）。E4 INIT→GET（L209 假，L217 真，L218 进入 fc_mount）。E5 GET→PUT_ERR（NS L192 假，L195 返回编码，回到 L218，进入外层 put 前）。E6 GET→MAKE（NS L192 真，L193 入 vfs_create_mount）。E7 MAKE→PUT_OK（成功构造，L186 返回，L193 返给 L218）。E8 PUT_ERR→DONE_ERR 与 E9 PUT_OK→DONE_OK 各自完成 NS L222 的实际 cleanup 并到 L223 的外层返回。W03 的初始化失败处理属于 E2 的调用内，保留 FC L103 的内部 put，勿移作 E8 的外部 put。每条边列条件源与访问顺序，并给局部变量何时赋值、callees 的实际返回与该边目的节点状态。[NS L189–196](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namespace.c#L189-L196) [NS L203–223](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namespace.c#L203-L223) [FC L96–104](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/fs_context.c#L96-L104) [SU L434–438](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/super.c#L434-L438) [NS L180–186](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namespace.c#L180-L186)

两图分别重数 10 节点、9 条有向边、0 孤点及所有端点。8 案 × 9 边＝72 格。每格留 case、edge、from/to、source_reached、predicate（含无谓词）、所需方向、实际 visits、值与类型、逐动作的来源窄行、taken_count、zero_reason、edge_destination_terminal 和 case_terminal。源未达与到达后走另一边分列；条件未求值时不用 false 代替；零格没有虚构动作。另从实到边重建每案顺序、逐边过数和终点。逐案、逐边及全图总数分别列坐标、非零格、零格、遍历，以及四个终点的实际入数。分别从 A 原格和 B 的实边属性重取 W03/W04/W06 全部 27 格，重算每案和合计。在 E 的两个头部与两个正文抽样区，逐格各写真实来源件、冻结版本、物理行、含行尾的字节数和短摘要、解码字段与用途。M/T 只引用自身确实登记且可逆的成品原行，成图先于 E 的取数。冻结后逐件从最终字节对覆盖范围和分母再验一次。

## 第 210 批三项独立文档补正

本节三个入口分别是 I210 的原发现、判闭门和新增开放签名。211 作者在新六件建立独立补正区，保留旧 M/T/A/B/D/E 原字节及原标注，列原值、确切来源、修正值、作用层与结论。旧图的有界技术结果保留。每项只能由将来的独审按本项原门具名判闭，未全部满足的那一项继续开放。作者完成补正时字段写 PENDING_INDEPENDENT_REVIEW，作者签闭数为零。

### R210-01　父挂载、链头、锚与首结点

原件为 I210 L208、210、379。A210 与 B210 的 W01–08、L1–7、Y1–4 各从本件记录取得 probes[].casts.anchor 的旧值和路径，分列六步。NS L62 由传入 vfsmount 的嵌入 mnt 恢复父 mount；L63 的 child_lhdr 是 List_hdr_s *，取 &p->mnt_mounts；LT L14 的 anchor 是内嵌 List_s；L66 读取 child_lhdr->anchor.next 的首 List_s * 并在每个循环条件与 &child_lhdr->anchor 比较；非锚时才在 L68 以 mnt_child 恢复所属 mount。分开写锚对象、锚地址与首节点实际取值，逐轮列真假、已求值的候选及原出处。分别保存 probes 中原 probe_cursor_or_anchor、first_candidate_or_anchor 和 E2 的 action.parent_cast.anchor、candidate_node/mount。七次非锚 W/E2 的后两栏在旧 E2 仍是 null；在真实恢复点另列对象。〔I210 L208，62100499cb14〕 〔I210 L210，19066db19e7c〕 〔I210 L379，46f9c69f6f55〕 [NS L62](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namespace.c#L62) [NS L63](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namespace.c#L63) [NS L66](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namespace.c#L66) [NS L68](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namespace.c#L68) [LT L13–16](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list_types.h#L13-L16) [A210 L57–76](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/facts-and-boundaries.yaml#L57-L76) [B210 L57–76](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/kernel-mount-tree-pathwalk-paths.dot#L57-L76)

逐路实算 W/L/Y 探测 14/10/5，首节点非锚各 7/7/2。由两幅图本体分别重开八个 W/E2，A 为 L116+8k（k=0..7），B 为 L122–129，各 14 次实际访问。单列 W03 两次、W06 三次、W07 一次，分别记空链、非空首结点及换根后再探，从 E L47/L48 两个头和各自正文回查六次实际访问。用物理行和成员唯一定位每条旧值、正确作用、原行摘要；W03/A L132、B L124，W06/A L156、B L127 为抽查入口。独审须分别复算两份详细轮次、两图全 E2 和 E 各六次，另核上面四个 NS 单行及 LT 定义的原字节。任一栏混同则本项继续开放。[A210 L132](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/facts-and-boundaries.yaml#L132) [B210 L124](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/kernel-mount-tree-pathwalk-paths.dot#L124) [A210 L156](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/facts-and-boundaries.yaml#L156) [B210 L127](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/kernel-mount-tree-pathwalk-paths.dot#L127) [E210 L47–48](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/evidence.md#L47-L48) [E210 L201](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/evidence.md#L201) [E210 L209](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/evidence.md#L209) [E210 L217](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/evidence.md#L217) [E210 L230](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/evidence.md#L230) [E210 L238](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/evidence.md#L238) [E210 L246](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/evidence.md#L246)

### R210-02　命中局部赋值和内外两次返回

原件为 I210 L212、214、380。旧 action.returns 记录的三项保留。把 NS L70 的 mount_s * 函数返回、L96 的真假、L97 的 m = &child_mnt->mnt（vfsmount_s * 局部赋值，23 bytes/1 LF，4c8f0620a391）与 L99 的 return m（vfsmount_s * 外函数返回，11 bytes/1 LF，e936510a825d）逐项分出角色、值、顺序和所属函数。比较 E4 的 L72 内层 NULL、L94 初始化 m、L96 假、L97 未执行、L99 外层返回 NULL。对每条访问区分候选比较已经发生但没命中、源节点未达、E2 已取首节点、E5 真动作；逐项核旧 probes 中 lookup_mnt_set、lookup_mnt。〔I210 L212，bc979a4145b3〕 〔I210 L214，492b4f374e4a〕 〔I210 L380，5e2e3a84d8e6〕 [NS L66–70](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namespace.c#L66-L70) [NS L70](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namespace.c#L70) [NS L72](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namespace.c#L72) [NS L94](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namespace.c#L94) [NS L96](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namespace.c#L96) [NS L97](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namespace.c#L97) [NS L99](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namespace.c#L99)

分别从 A 八格 E5（L119+8k）与 B 八格 E5（L149–156）展开，W02/03/05/06/08 依次 1/1/1/2/1 命中，共六次。W04 的 CMP 已达未走 E5，W07 的 CMP 未达。W03 同次调用可先遇不匹配的候选再中下一项，按原 visits 的顺序对各个真假。E2、E4、E5 和命中后换根属于不同边，边的终点和整案终点各记录。E210 双头 L47/48、E5 两份正文 W03/W06/W07 为 A L204/212/220、B L233/241/249，每路三次实际命中，并保留未走条件或不可达；E4 对照 A L203/211/219、B L232/240/248。独审须从 A 和 DOT 实边分别解码全八格与各六次，从两套 E 头和正文分别验各三次真动作及零格，并独立复切两个源码单行。这一项的签名不与 R210-01 合并。[A210 L135](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/facts-and-boundaries.yaml#L135) [A210 L159](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/facts-and-boundaries.yaml#L159) [B210 L151](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/kernel-mount-tree-pathwalk-paths.dot#L151) [B210 L154](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/kernel-mount-tree-pathwalk-paths.dot#L154) [E210 L47–48](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/evidence.md#L47-L48) [E210 L203–204](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/evidence.md#L203-L204) [E210 L211–212](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/evidence.md#L211-L212) [E210 L219–220](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/evidence.md#L219-L220) [E210 L232–233](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/evidence.md#L232-L233) [E210 L240–241](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/evidence.md#L240-L241) [E210 L248–249](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/evidence.md#L248-L249)

### R210-03　各件实际消费的出处

原件为 I210 L216、218、381。从每件最终字节的头、正文、图字段与回顾表逐条倒查。每个记录含消费件固定版本和物理行、字段路径及原主张、所需输入的路径和固定版、定义导航、确切宣告/取值/写入/返回/统计的窄行、原行含 LF 的 SHA-256 短 12、bytes/LF 与本件用途。先由 M/T 成品举证，再按同法从 A/B/D/E 各自成品检查其全部直接消费；无同类缺口也给出检查入口和证据。〔I210 L216，82257232c17f〕 〔I210 L218，7cb94ea2b546〕 〔I210 L381，e555c93b0ef5〕 [T210 L32–34](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/kernel-mount-tree-pathwalk.md#L32-L34) [M210 L32–34](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/MANIFEST.md#L32-L34)
 
* T L53 的调用与实参次序复开 NS L374 及 L345；T L62 的调用返回和尾插参数复开 NS L349、LIST L222，再核 LIST 的实际四写与原尾所在的 head->prev 读取。T L64 原行 169cad34033c，对照 TIME_OPT L16–23 原窗（242/8，04510170d75f），窄指 L16 条件、L17 的 RELEASE_FLAG 定义，若消费 C flags 则记 L39–40。结合 LIST L138、LC L1–2、DBG L6–16 和 ONCE L54–63 给所用构型及动作。T L85 的指针判断回到 NI L415 及 ERR L15、18–20、36–39，分别给 IS_ERR 与 ERR_PTR L26–29 的作用。T L122 引 E209 L645–646 两份头，原来只列 L784、831 两处正文；四处各列图/格/字段和版本，重新打开 A209 L1013、B209 L1028 和 AD209 的真实签收处。[T210 L53](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/kernel-mount-tree-pathwalk.md#L53) [T210 L62](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/kernel-mount-tree-pathwalk.md#L62) [T210 L64](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/kernel-mount-tree-pathwalk.md#L64) [T210 L85](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/kernel-mount-tree-pathwalk.md#L85) [T210 L122](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/kernel-mount-tree-pathwalk.md#L122) [NS L345](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namespace.c#L345) [NS L349](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namespace.c#L349) [NS L374](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namespace.c#L374) [LIST L222](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L222) [LIST L193–196](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L193-L196) [TIME_OPT L16–23](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L16-L23) [TIME_OPT L16](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L16) [TIME_OPT L17](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L17) [TIME_OPT L39–40](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L39-L40) [NI L415](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namei.c#L415) [ERR L36–39](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/err.h#L36-L39) [ERR L26–29](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/err.h#L26-L29) [E209 L645–646](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/evidence.md#L645-L646) [E209 L784](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/evidence.md#L784) [E209 L831](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/evidence.md#L831) [A209 L1013](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/facts-and-boundaries.yaml#L1013) [B209 L1028](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/kernel-dcache-directory-cursor-paths.dot#L1028) [AD209 L303–307](https://github.com/08822407d/MyOS2/blob/c851c1021562/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209-review.md#L303-L307)
* M L46 的两个文件名用于导航。M L47–48 与 L92–93 及正文逐段以实际冻结 A 和 B 的原件分别取组计数、逐案/逐边、抽样、路径。A210 的组 L42–76、图定义 L97–114、坐标 L115–178、结构/四数/逐案/逐边/路径 L179–188；B210 同组 L42–76、汇总/抽样/逐案/逐边/路径 L97–102、实边本体 L103–184；E210 的成图版本 L39、两套头 L47/48、两处正文各 24 格。大段只作导航，实际使用到的组、单格、字段和端点须再细切到来源原行。M/T 及其他件各有自己的证据清单。独审由各消费点反走到确切来源，重算旧数值及逐件覆盖，单独签闭。210 的三项均不改写已由 I210 逐项签收的 209 补正和旧发表稿。[M210 L46–48](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/MANIFEST.md#L46-L48) [M210 L73–95](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/MANIFEST.md#L73-L95) [M210 L92–93](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/MANIFEST.md#L92-L93) [A210 L42–76](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/facts-and-boundaries.yaml#L42-L76) [A210 L97–114](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/facts-and-boundaries.yaml#L97-L114) [A210 L115–178](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/facts-and-boundaries.yaml#L115-L178) [A210 L179–188](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/facts-and-boundaries.yaml#L179-L188) [B210 L42–76](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/kernel-mount-tree-pathwalk-paths.dot#L42-L76) [B210 L97–102](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/kernel-mount-tree-pathwalk-paths.dot#L97-L102) [B210 L103–184](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/kernel-mount-tree-pathwalk-paths.dot#L103-L184) [E210 L39](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/evidence.md#L39) [E210 L47–48](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/evidence.md#L47-L48) [E210 L200–223](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/evidence.md#L200-L223) [E210 L229–252](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/evidence.md#L229-L252)

## 可逆台账与技术待证

D210 L39–174 保留 136 个原有限定 ID，L187 新增 MyOS2:210:U210-01。I210 L242–381 每行一个审后 ID，原签名按其真实角色。211 的 D 从原文件逐行重组、去重，140 个逐项匹配身份和时点。每个 ID 留 qualified_id、历史来源及原线号/字段嵌套路径、含行尾原字节摘要、当时署名与结论字面、作者冻结时状态、后裁定、当前处置及复开/判闭证据门。缺键、显式 null、false、数字零、空串各保留原类型和值。不把既往“原作者开放、后由独审核关”折叠成新作者自关。新件仅提取本项所需事实和可逆定位，不整段转抄原账。独审以 I210 140 行逐 ID 对照 D210 及其内层祖先，按闭/开放文档/技术待证三类各数一次。[D210 L39–174](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/deferred-findings.yaml#L39-L174) [D210 L184–187](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/deferred-findings.yaml#L184-L187) 〔I210 L242–381，8976ac2b1870〕

保留历次作者冻结→其独审的三个分母。204 为 61/5/54→66/1/54，205 为 66/1/55→67/2/55，206 为 67/2/56→69/0/56，207 为 69/0/57→69/3/57，208 为 69/3/58→72/3/58，209 为 72/3/59→75/2/59，210 为 75/2/60→77/3/60。205 的 R205-01、02 在 D206 的作者格 L624/625 仍待审，I206 L318/319 后逐项签闭，AD206 L403/404 是外层签名。R173-01、R174-01、R175-01/02、R176-01/02、R179-01/02 的八个原冻结字段，按 D210 L175–183 对回 D209 L1197–1204 以及 D208、207、206、205、204 逐笔的实际来源键与原值。R209-01、02 的 D210 原冻结 L173/174、L186 与 I210 L376/377 决定分列。[D210 L173–186](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/deferred-findings.yaml#L173-L186) [D209 L1197–1204](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/deferred-findings.yaml#L1197-L1204) [D206 L624–625](https://github.com/08822407d/MyOS2/blob/f0a53e9be8cc/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fs-type-registry-206/deferred-findings.yaml#L624-L625) [AD206 L403–404](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FS-TYPE-REGISTRY-206-review.md#L403-L404) 〔I210 L220–241，5fb9de03e610〕 〔I210 L376–377，76ef1f2c50b1〕

60 项技术待证逐项保留各自实际授权、同构建配置和运行证据门。D210 L185–187 的独立见证含 U206 的 P02.2/.5/.6/.8/.9、C02、C03；U207 的 F03、C03、C06、P01.2；U208 的 N05、W02、S4、S5；U209 的两路 W03、W06、S4、S5；U210 的两路 P2 写/状态、W06、W07、L5。U210 独立开到 A/B L44、50、62、63、70，各自读原对象、状态或访问含 LF 的摘要。每个旧技术项须尊重各自原签名与窄门，历史编译、发布或另一件的观察不作当项真运行。[D210 L185–187](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/deferred-findings.yaml#L185-L187) 〔I210 L378，b45f0034c99b〕 [A210 L44](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/facts-and-boundaries.yaml#L44) [A210 L50](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/facts-and-boundaries.yaml#L50) [A210 L62–63](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/facts-and-boundaries.yaml#L62-L63) [A210 L70](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/facts-and-boundaries.yaml#L70) [B210 L44](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/kernel-mount-tree-pathwalk-paths.dot#L44) [B210 L50](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/kernel-mount-tree-pathwalk-paths.dot#L50) [B210 L62–63](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/kernel-mount-tree-pathwalk-paths.dot#L62-L63) [B210 L70](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/kernel-mount-tree-pathwalk-paths.dot#L70)

本题只增 MyOS2:211:U211-01（两个类型的实际回调绑定、上下文和挂载对象身份及生命周期）。将来的作者提交时单列两路 W03 私有分配失败时的实际条件、W05/W06 的 init/get_tree/free、S1–S3 的驱动全局/新旧 mount、sb/root 关系、C01 的两个直接入口，各取本次 A 与 B 的实际物理行、字段和值及含行尾摘要。本项的未来证据门要求 Owner 另授同构建对象观察权，按源码/配置/翻译单元与实际装入实现建立联系，取得同一组调用的类型和 ops 身份、有序上下文/回调/根和挂载对象、各层实参及返回和 cleanup 观察，分别验证共享根与独立 mount。另授权未到时仅记录静态界限。作者冻结预期 77/3/61，共 141 个限定 ID，作者判闭零。独审按真实结果更新，设计不预填判闭或运行。

## 六件、原引与验证

未来唯一结果目录为 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/。六件以本人真实来源的 YAML 元数据开头，DOT 使用协议可解析的头。逐件列 task_id、track_id、followup_id、record_type、evidence_class、produced_by、authored_by、可见 model_per_owner、认证状态、日期时区、base_snapshot、inputs_read、status、open_questions。每件只列实际消费，注明源 commit/Blob/原始 SHA 短 12、原路径、物理行及字节/LF、窄范围和字段用途；引用已生成同批冻结件时先有最终原件后登记指纹，避免自引或依赖环。公开件、回执和摘要遵守 P1。资料超出证据范围时依 P7 原文写 open_questions 或停报。[CONV L5–9](https://github.com/08822407d/MyOS2/blob/c851c1021562/agent-workspace/conventions.md#L5-L9) [CONV L13–24](https://github.com/08822407d/MyOS2/blob/c851c1021562/agent-workspace/conventions.md#L13-L24) [PRO L67–69](https://github.com/08822407d/MyOS2/blob/c851c1021562/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L67-L69)

| 文件 | 成品内独立验收 |
|---|---|
| MANIFEST.md | 六件列表、覆盖及消费入口、读通道、P1–P13 与启动原句、六件实数、双路来源、历史及授权停点；逐项对照源表、正文和已冻图。 |
| kernel-devtmpfs-mount-context.md | 两个同名类型的指针路线、类型与顺序、W/S/C 及执行界限。给从根复用到独立 mount 的可逆解释，R210 三项分节、本件实际用处独立登记。 |
| facts-and-boundaries.yaml | A 的输入、原子动作、完整分派、状态、返回、生命周期、W/S/C 和图的 72 格、各层实数；旧 210 各回补的原坐标和窄证。 |
| kernel-devtmpfs-mount-context-paths.dot | B 的独立上下文/对象推演、W/S/C 和真实有向边及边属性，本件各自来源与汇总。独审按原 DOT 文本解析，不画图。 |
| deferred-findings.yaml | 140 个 I210 原判后的逐项映射、三项补正待审、60 技术待证与本题唯一新项、作者零签闭及分期分母。 |
| evidence.md | 六个新定义体原窗、旧六窗回核、P6、两路 W 样本的头与正文、S/C 和 R210 三门的旧值/新值及精确出处，成品末次回读。 |

六个新的 P2 引文仅许未来作者实际核原字节后在 E 使用正式标签，每窗复制指定定义体中连续 2–5 物理行，保留 TAB、空行与末尾 LF。定义范围、原窗及真实短摘要见下表。先从固定文件读定义体并以同一文件复核窗位，逐窗比所有字节。6 件正式标签分布预期 M/T/A/B/D/E 为 0/0/0/0/0/6，作者、独审分别填 P6 三数及降级原因；本合同设计 P6 为 0/0/0。

| 窗 | 定义 | 定义范围 | 指定原窗 | bytes/LF/TAB | SHA-256 短 12 |
|---|---|---|---|---:|---|
| Q1 | alloc_fs_context | [FC L57–105](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/fs_context.c#L57-L105) | [FC L92–96](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/fs_context.c#L92-L96) | 152/5/5 | 8d52faf90b61 |
| Q2 | legacy_get_tree | [FC L139–155](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/fs_context.c#L139-L155) | [FC L145–148](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/fs_context.c#L145-L148) | 138/4/8 | 0a723de89a74 |
| Q3 | public_dev_mount | [DEV L61–69](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/base/devtmpfs.c#L61-L69) | [DEV L65–68](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/base/devtmpfs.c#L65-L68) | 69/4/3 | ac9b85e13c48 |
| Q4 | alloc_vfsmnt | [NS L27–54](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namespace.c#L27-L54) | [NS L39–40](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namespace.c#L39-L40) | 89/2/4 | 085007f1a844 |
| Q5 | vfs_create_mount | [NS L166–187](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namespace.c#L166-L187) | [NS L180–183](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namespace.c#L180-L183) | 134/4/10 | e0d77851e93e |
| Q6 | put_fs_context | [FC L111–133](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/fs_context.c#L111-L133) | [FC L122–123](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/fs_context.c#L122-L123) | 69/2/3 | 3311a6dc23ea |

210 E 的历史六窗要从旧标签、实际围栏与固定定义字节重新抽取。原标签物理行 66/78/90/103/115/128；顺序为 mnt_set_mountpoint（NS L151–154）、__list_add_between（LIST L193–196）、__lookup_mnt（NS L66–70）、traverse_mounts（NI L234–237）、choose_mountpoint（NI L210–214）、follow_dotdot（NI L397–400）。分别核 I210 的 bytes/LF/TAB 与短摘要，不重印旧正式标签。[E210 L66–73](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/evidence.md#L66-L73) [E210 L78–85](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/evidence.md#L78-L85) [E210 L90–98](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/evidence.md#L90-L98) [E210 L103–110](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/evidence.md#L103-L110) [E210 L115–122](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/evidence.md#L115-L122) [E210 L128–134](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/evidence.md#L128-L134) [NS L151–154](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namespace.c#L151-L154) [LIST L193–196](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L193-L196) [NS L66–70](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namespace.c#L66-L70) [NI L234–237](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namei.c#L234-L237) [NI L210–214](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namei.c#L210-L214) [NI L397–400](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namei.c#L397-L400) 〔I210 L383–395，b20494ab693c〕

MANIFEST 的 read_channel 和 read_channel_detail 如实登记个人原生阅读、固定 Git/已存原件、实际 G00/G04 的 API 通道和时间。启动原句从 CONV L6 逐字复开。[CONV L6](https://github.com/08822407d/MyOS2/blob/c851c1021562/agent-workspace/conventions.md#L6)

2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。

P1 禁私有路径、连续 40 位十六进制，先扫各独立成品；P2 以定义体的逐字引文为正式标签条件；P3 按基线优先序、ref、树及两金丝雀核实；P4 按规定前置原件与限定语陈述否定；P5 外部结论给可解析出处；P6 三数独立重算；P7 在 M 的规则矩阵、该件源清单、正文跳转三处都包含协议 L69；P8 仅新件；P9 分 13 项；P10 代码件/脚本条件按实际任务类型；P11 第一波证据限其原范围；P12 六件规模与正常或降级交付法；P13 真名、真实可见型号与用量，后端无认证则如实记。P9/1–13 逐项列连续串、定义与标签、路径、物理端点、跨件分母、外部来源、金丝雀、启动与读通道、活动符号与代码件适用性、补丁适用性、阶段边界、降级围栏适用性、强制锚点。完整本地 P9 和项目运行均 NOT_RUN。阶段 2 不运行项目程序或脚本、编译、预处理、链接、Graphviz、QEMU、实机、真实 I/O 或安全测试。[PRO L34–53](https://github.com/08822407d/MyOS2/blob/c851c1021562/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L34-L53) [PRO L55–65](https://github.com/08822407d/MyOS2/blob/c851c1021562/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L55-L65) [PRO L67–69](https://github.com/08822407d/MyOS2/blob/c851c1021562/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L67-L69) [PRO L71–75](https://github.com/08822407d/MyOS2/blob/c851c1021562/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L71-L75) [PRO L77–91](https://github.com/08822407d/MyOS2/blob/c851c1021562/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L77-L91) [PRO L92–117](https://github.com/08822407d/MyOS2/blob/c851c1021562/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L92-L117)

两金丝雀按实际 ref 身份独立取回。time@a039d9803ade tree fa8d26ffa2cf 和直接远端跟踪 master@265f8a5a04cd tree 6573fbc8756d 在 options_flags.cmake L41、panic.c L79 各得两处同文，即 kernel 模型、fno-pie/fno-pic 与 smp_processor_id。历史本地 refs/heads/master@e8e60cd19540 tree 80e16693f6cf 的 L40/L79 为 large/fPIE 与 raw_smp_processor_id。三份提交身份、树、两份文件的 Blob 及窄行分别登记，当前 master 对 time 2/2，历史对 0/2。[TIME_OPT L41](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L41) [TIME_PAN L79](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/debug/panic.c#L79) [DIRECT_OPT L41](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/scripts/options_flags.cmake#L41) [DIRECT_PAN L79](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/debug/panic.c#L79) [HIST_OPT L40](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/scripts/options_flags.cmake#L40) [HIST_PAN L79](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/debug/panic.c#L79)

若 Owner 新令恢复并实派 211，先重新读 Owner 原处后决、已发表裁定和本合同。实际作者专席本人完成首个 G00，核四直接远端 ref、实际 lead/exec 父树、两个原 PR 的 base/head/open 及原帖、所有评论/review/inline 分页直至空页、既有 marker 精确一次/零次、单写锁、新结果目录及发表 expected-head，当时证据与历史分列。次序为真实授权与派单→作者 G00→G01–G03 成品冻结及本人交回→X16 单独发表→同一作者独立 G04 比对候选、实际提交/父、活动与固定 Contents、API Blob、保留旧树、新增恰六、唯一回执和足页计数→作者 STOP_WRITING→另派独审复算。X16 独立核源、采纳、发表及回读；技术、正式结论和三个 R210 各按实际独审出具。阶段 2 技术上限 PASS_BOUNDED_SOURCE_MODEL，完备性如有缺口可 RETURN_DOCUMENTATION，完整本地 P9 未做时正式通过上限 PASS_PENDING_LOCAL。212 合同只在 211 实际结果、后继独立设计及现行授权下办理。

工作令与 63 号限定同笔发表，遇暂态先查原处是否已写成，保留 expected-head、force=false、逐次间隔与回读记录。遇未知并行变更，停下该笔写入。按 63 号原启动语，完整读取 63 号。GitHub暂态异常不因一次失败直接停工；先核远端是否已写成，再按63号间隔重试，通常首次加三次。保持expected-head/force=false；未知并行写入不覆盖。记录实际重试和回读结果，不能把工具缺失推断成没有仓库权限。MANIFEST 或本人交付回执写明 write_retry_log 的 logical_operation、attempt、error_kind、remote_head_before_retry、remote_effect_observed、delay_or_intervening_work、retry_action、final_readback。无故障写 not_needed。工具重新发现和实际写请求分别计数。各席据实登记可见用量。当前停点为 210 的设计交回，211 未启动。[RETRY L40–56](https://github.com/08822407d/MyOS2/blob/c851c1021562/agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md#L40-L56) [RETRY L73–77](https://github.com/08822407d/MyOS2/blob/c851c1021562/agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md#L73-L77)

设计签署　MYOS2-LEAD-002-CODEX-DESIGN-211，01a28daa-d089-7ff3-979e-e73b2f9e76d4，gpt-6.2-astra / max，后端认证 UNATTESTED。唯一协调和发表席 MYOS2-A-X16。
