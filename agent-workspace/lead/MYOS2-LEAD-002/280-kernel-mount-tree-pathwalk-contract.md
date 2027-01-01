---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-MOUNT-TREE-PATHWALK-210
batch: 210
record_type: 后继任务合同
evidence_class: 固定原件、阶段 2 独立裁定和已采纳后决
produced_by: gpt-6.2-astra
authored_by: MYOS2-LEAD-002-CODEX-DESIGN-210
design_task_id: 01a28d67-4c5f-72a1-902a-cde644683bb1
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
exec_parent_short12: c1aa06f3db5c
source_pin_short12: a039d9803ade
base_snapshot: time
phase: 2
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
design_new_topic_execution: NOT_STARTED
design_P6: 0/0/0
owner_turn: 01a28c78-1aae-7d20-a741-3d4dbc5552d9
prior_cadence_turn: 01a277b3-3e3d-7212-8fe0-8889d75dea13
original_209_review_sha256_short12: 1821dd9c383f
window_accounting:
  before_209_publication_readback:
    five_batch: 3/5
    X16: 8
    handover: 8/20
  after_209_and_280_readback:
    five_batch: 4/5
    X16: 9
    handover: 9/20
  after_210_and_211_readback:
    five_batch: 5/5
    X16: 10
    handover: 10/20
inputs_read:
- mykernel/fs/vfs/namespace.c
- mykernel/fs/vfs/namei.c
- mykernel/include/linux/fs/mount.h
- mykernel/include/linux/kernel/mount.h
- mykernel/include/linux/fs/path.h
- mykernel/include/linux/fs/dcache.h
- mykernel/include/linux/fs/namei.h
- mykernel/lib/list/double_list.h
- mykernel/lib/list/double_list_types.h
- mykernel/lib/list/double_list.c
- mykernel/include/linux/compiler/myos_debug_option.h
- mykernel/include/uapi/linux/stddef.h
- mykernel/include/linux/kernel/asm-generic/rwonce.h
- mykernel/include/linux/kernel/err.h
- mykernel/include/uapi/asm-generic/errno-base.h
- mykernel/include/linux/fs/fs.h
- mykernel/fs/vfs/readdir.c
- mykernel/fs/vfs/libfs.c
- mykernel/fs/vfs/dcache.c
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
- agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
- agent-workspace/tasks/00-gpt-task-protocol-v2.md
- agent-workspace/conventions.md
- agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md
- agent-workspace/lead/MYOS2-LEAD-002/54-user-path-init-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/55-user-last-component-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/90-user-fs-context-cwd-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/279-kernel-dcache-directory-cursor-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-TMPFS-INODE-CREATION-208-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-19-tmpfs-inode-creation208-reviewed-dcache-directory-cursor209.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-last-component-32/last-component.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-fs-context-cwd-60/fs-context-cwd.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/kernel-dcache-directory-cursor.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/kernel-dcache-directory-cursor-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/deferred-findings.yaml
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-SUPERBLOCK-STATFS-207-review.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fs-type-registry-206/deferred-findings.yaml
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-CPU-CAPABILITY-WORDS-204-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DENTRY-TYPE-STATE-205-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FS-TYPE-REGISTRY-206-review.md
received_originals:
- snapshots/window-206-210/round-209/reviewer-notes/original.md
- snapshots/window-206-210/round-208/reviewer-notes/original.md
- snapshots/window-206-210/owner-resume.bound.json
- snapshots/window-206-210/resume-check.json
- snapshots/window-206-210/roles.md
- snapshots/window-206-210/round-209/dispatches/design.json
- snapshots/window-206-210/round-209/package.json
- snapshots/window-206-210/round-209/state.json
- snapshots/window-206-210/round-209/review-handback.json
- snapshots/window-206-210/round-209/author-g00/verified.json
- snapshots/window-206-210/round-209/after-exec/verified.json
- snapshots/window-206-210/round-209/after-exec/objects/verified.json
- snapshots/window-206-210/round-208/after-lead/objects/verified.json
- snapshots/window-206-210/work-209/author/author-g04.json
- snapshots/window-206-210/round-209/author-stop.json
- snapshots/window-206-210/round-207/reviewer-notes/original.md
- snapshots/window-201-205/round-204/reviewer-notes/original.md
- snapshots/window-201-205/round-205/reviewer-notes/original.md
- snapshots/window-206-210/round-206/reviewer-notes/original.md
next_release_inputs:
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-19-dcache-directory-cursor209-reviewed-mount-tree-pathwalk210.md
- agent-workspace/lead/MYOS2-LEAD-002/280-kernel-mount-tree-pathwalk-contract.md
open_questions:
- R209-01 的两路 W01 时间线交证后由独审分别回开，按原判闭门签署。
- R209-02 的 15 案逐案实到性、W07/E6 两个图坐标和 E 的两组样本由独审原证核回。
- 59 项技术待证按各自原签条件保留，本题另记 U210-01 的实际对象与有序观测门。
source_index_format: source_versions 依次为固定提交/实收、Git Blob/本机原件、SHA-256 短 12、字节/LF、相对路径、用途。source_ranges 是设计者重取的物理闭区间与含行尾 SHA-256 短 12、字节/LF；正文标明它们作为规则、旧据、导航或指定窗口的具体用途。这些设计取数窗不宣称整段在某个模拟案执行。
source_versions:
  NS: a039d9803ade | a4b265167e99 | 61a03064d70e | 18554/689 | mykernel/fs/vfs/namespace.c | 挂接、按父挂载与挂载点查直接子项
  NI: a039d9803ade | 99eb1fabe735 | 20483f2d6fc2 | 30155/1200 | mykernel/fs/vfs/namei.c | 每次路径输入、向下、向上重入
  MNT: a039d9803ade | 3a512620b5e6 | 96a6a329429c | 4164/148 | mykernel/include/linux/fs/mount.h | mountpoint、挂载树字段与父关系
  VF: a039d9803ade | 4d4e1f3c79f6 | b0b9faeda9c0 | 3751/112 | mykernel/include/linux/kernel/mount.h | 每挂载根、超级块和 flags
  PATH: a039d9803ade | 41adf0cc84bb | e5def209dc91 | 544/25 | mykernel/include/linux/fs/path.h | 路径由 vfsmount 与 dentry 组成
  DEN: a039d9803ade | 72fdb5b01968 | 9c0b60332c9b | 13463/415 | mykernel/include/linux/fs/dcache.h | 目录项的父字段
  NIH: a039d9803ade | 42d98f742755 | 15dd1ec5a0ae | 4175/122 | mykernel/include/linux/fs/namei.h | LAST_DOTDOT 枚举
  LIST: a039d9803ade | 6e3e1aa8e724 | b6922e81da76 | 19400/694 | mykernel/lib/list/double_list.h | 登记顺序、尾插、正常链条件；旧游标域
  LT: a039d9803ade | 2ef93df3fe63 | d457017a2713 | 309/17 | mykernel/lib/list/double_list_types.h | 链、锚和 count 类型
  LC: a039d9803ade | 3b9ab682a5e3 | 555e8cba7a55 | 48/1 | mykernel/lib/list/double_list.c | 独立列表翻译单元条件
  DBG: a039d9803ade | bae21b81b371 | e2ec4a998830 | 359/18 | mykernel/include/linux/compiler/myos_debug_option.h | 内联前缀两种写法
  CONT: a039d9803ade | c183d8b445e6 | b8e9b13ee928 | 2064/59 | mykernel/include/uapi/linux/stddef.h | 偏移公式与两个不同内嵌成员
  ONCE: a039d9803ade | 43007188d892 | 91796959785e | 3099/91 | mykernel/include/linux/kernel/asm-generic/rwonce.h | 尾插最终写点的宏正文
  ERR: a039d9803ade | 7cef4a3857f9 | 857d62af480e | 1620/71 | mykernel/include/linux/kernel/err.h | 指针返回与判断类型
  ERRNO: a039d9803ade | 8705e60aee51 | 14ba3fde1b5a | 1665/42 | mykernel/include/uapi/asm-generic/errno-base.h | 普通返回的常量
  FS: a039d9803ade | fe527991618b | a05313d1cfc5 | 121597/3508 | mykernel/include/linux/fs/fs.h | 旧点项判断和返回
  RE: a039d9803ade | 89c17eb48a64 | 72ea581b5d26 | 4436/168 | mykernel/fs/vfs/readdir.c | 旧种入、回写、两层返回
  LIB: a039d9803ade | 42abf318e5f1 | e3f01f1e2668 | 6781/276 | mykernel/fs/vfs/libfs.c | 旧游标、扫描、位置与释放
  DC: a039d9803ade | eca8e13627fa | c6d0e71c1642 | 10660/424 | mykernel/fs/vfs/dcache.c | 旧游标构造
  TIME_OPT: a039d9803ade | 6019436417ad | 67d64e8ae02f | 2658/84 | mykernel/scripts/options_flags.cmake | 分支金丝雀
  TIME_PAN: a039d9803ade | 2e9d5b195559 | 08104a5fa836 | 6472/213 | mykernel/debug/panic.c | 分支金丝雀
  DIRECT_OPT: 265f8a5a04cd | 6019436417ad | 67d64e8ae02f | 2658/84 | mykernel/scripts/options_flags.cmake | 分支金丝雀
  DIRECT_PAN: 265f8a5a04cd | 2e9d5b195559 | 08104a5fa836 | 6472/213 | mykernel/debug/panic.c | 分支金丝雀
  HIST_OPT: e8e60cd19540 | 69f129d529fe | fb42dce04a4a | 2546/78 | mykernel/scripts/options_flags.cmake | 分支金丝雀
  HIST_PAN: e8e60cd19540 | a66882bf491d | 45f2862ffa29 | 6476/213 | mykernel/debug/panic.c | 分支金丝雀
  WO: e3dbed8061ab | ddc6117ded77 | 199d80aca4e3 | 90690/610 | agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md | 正式工作令
  PRO: e3dbed8061ab | ebb0e304cf48 | 3a38f239f4a8 | 10239/117 | agent-workspace/tasks/00-gpt-task-protocol-v2.md | 协议十三条与 P7 原门
  CONV: e3dbed8061ab | ca21465d1319 | 78cf52c177ed | 6041/63 | agent-workspace/conventions.md | 启动原句与写区
  RETRY: e3dbed8061ab | 2dd70d822b3b | a60f26834a71 | 6281/79 | agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md | 发表与重试
  C54: e3dbed8061ab | 591deacd9381 | 166be7b88182 | 12133/116 | agent-workspace/lead/MYOS2-LEAD-002/54-user-path-init-contract.md | 旧入口边界
  C55: e3dbed8061ab | a168df56ae83 | 05afe19488ef | 12027/121 | agent-workspace/lead/MYOS2-LEAD-002/55-user-last-component-contract.md | 旧末分量边界
  C90: e3dbed8061ab | a3596f834763 | 3c11bc234bc3 | 11421/91 | agent-workspace/lead/MYOS2-LEAD-002/90-user-fs-context-cwd-contract.md | getcwd 旧边界
  C279: e3dbed8061ab | 287cb6d09dd9 | 1e7fba543abe | 71199/614 | agent-workspace/lead/MYOS2-LEAD-002/279-kernel-dcache-directory-cursor-contract.md | 209 正式合同与原先退回项
  AD208: e3dbed8061ab | dea239f9cca0 | a23cde6b624c | 54606/484 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-TMPFS-INODE-CREATION-208-review.md | 208 审原文与签名外层
  K208: e3dbed8061ab | a583d27cd593 | 58f5b29ecdd4 | 10303/167 | agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-19-tmpfs-inode-creation208-reviewed-dcache-directory-cursor209.md | 此前同轮检查点与启动入口
  T32: c1aa06f3db5c | 52ac9e09fbac | 3394a604cd14 | 15719/103 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-last-component-32/last-component.md | 末分量可见接口
  T60: c1aa06f3db5c | aac796727c00 | e4cbd9dd0e4c | 16195/96 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-fs-context-cwd-60/fs-context-cwd.md | 逆拼接口
  M209: c1aa06f3db5c | f4c7bdd699b5 | 5875255cd84b | 42941/228 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/MANIFEST.md | 209 已发表原件
  T209: c1aa06f3db5c | 00786400e0e5 | efc25d153171 | 60085/333 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/kernel-dcache-directory-cursor.md | 209 已发表原件
  A209: c1aa06f3db5c | 6d485acc62f4 | 61504d7b21bb | 244908/1065 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/facts-and-boundaries.yaml | 209 已发表原件
  B209: c1aa06f3db5c | 831f98f05dc0 | 48b75b980ce8 | 255569/1066 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/kernel-dcache-directory-cursor-paths.dot | 209
    已发表原件
  D209: c1aa06f3db5c | 688599f4a9fc | 8272de7c57d6 | 519924/1210 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/deferred-findings.yaml | 209 已发表原件
  E209: c1aa06f3db5c | cc13b5f465dc | 8e0074a07d18 | 298193/860 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/evidence.md | 209 已发表原件
  I209: 实收 | 本机原件 | 1821dd9c383f | 45322/410 | snapshots/window-206-210/round-209/reviewer-notes/original.md | 209 署名审查内层
  I208: 实收 | 本机原件 | 25fe0e8a833b | 49965/395 | snapshots/window-206-210/round-208/reviewer-notes/original.md | 208 原笔内层
  OWN: 实收 | 本机原件 | fac445574896 | 1722/42 | snapshots/window-206-210/owner-resume.bound.json | 恢复原轮及节律
  RES: 实收 | 本机原件 | 68e09b988e66 | 3284/73 | snapshots/window-206-210/resume-check.json | 开窗核回
  ROLE: 实收 | 本机原件 | 9ffbe1201e68 | 6449/20 | snapshots/window-206-210/roles.md | 后台分工
  DSP: 实收 | 本机原件 | 00daa780cfc0 | 554/16 | snapshots/window-206-210/round-209/dispatches/design.json | 设计者原生绑定
  PKG: 实收 | 本机原件 | a1608a4716d4 | 491/14 | snapshots/window-206-210/round-209/package.json | 209 发令与六路径
  STATE: 实收 | 本机原件 | 5ae89a023e01 | 16966/350 | snapshots/window-206-210/round-209/state.json | 设计时已采纳后决；后续仅复开相同裁定字段
  RH: 实收 | 本机原件 | 06e1186832c5 | 2330/28 | snapshots/window-206-210/round-209/review-handback.json | 209 独审回单与采纳字段
  G00: 实收 | 本机原件 | 6ac793237a27 | 4240/216 | snapshots/window-206-210/round-209/author-g00/verified.json | 209 作者首查
  XG04: 实收 | 本机原件 | 72a9a549dabe | 3967/211 | snapshots/window-206-210/round-209/after-exec/verified.json | 209 主线 G04
  API209: 实收 | 本机原件 | 4ea29ca3b249 | 1869/54 | snapshots/window-206-210/round-209/after-exec/objects/verified.json | 209 六件固定对象
  API208: 实收 | 本机原件 | e70852df7538 | 1104/36 | snapshots/window-206-210/round-208/after-lead/objects/verified.json | 279 与 AD208/K208 同批对象
  AGS: 实收 | 本机原件 | 9dab73cc8da6 | 3884/124 | snapshots/window-206-210/work-209/author/author-g04.json | 作者本人 G04
  STOP: 实收 | 本机原件 | 576749994a51 | 3800/148 | snapshots/window-206-210/round-209/author-stop.json | 作者停写
  D208: 00c3e397cfe8 | b57b7087955b | dda1739f0f24 | 364172/5850 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/deferred-findings.yaml | 可逆旧字段与发表方签名
  D207: b95a7b943914 | 52d13a9cc2a1 | 1e38ed4e0226 | 588021/1328 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/deferred-findings.yaml | 可逆旧字段与发表方签名
  AD207: f29e226b2445 | 3056d3feb7d0 | cee02cbdfbc7 | 38266/408 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-SUPERBLOCK-STATFS-207-review.md | 可逆旧字段与发表方签名
  I207: 实收 | 本机原件 | 643094b06afe | 33564/322 | snapshots/window-206-210/round-207/reviewer-notes/original.md | 旧原签与内外层
  D204: 37f4f7283f87 | 0c80e8b70623 | 0ac02c128bf1 | 121409/159 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/deferred-findings.yaml | 历史冻结字段与后决的实际发表层
  D205: 8a36a195b4bd | 5c86e7df9055 | 617f39ab4f3c | 198741/167 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/deferred-findings.yaml | 历史冻结字段与后决的实际发表层
  D206: f0a53e9be8cc | 82d096df3a93 | 18777c307309 | 405453/692 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fs-type-registry-206/deferred-findings.yaml | 历史冻结字段与后决的实际发表层
  AD204: 53e9f690119e | c3b0f8cdbf09 | e4804767d7a2 | 44838/395 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-CPU-CAPABILITY-WORDS-204-review.md | 历史冻结字段与后决的实际发表层
  AD205: ab7c231e3cc5 | 3c65bd5eecca | 8a90d44d82a4 | 49339/494 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DENTRY-TYPE-STATE-205-review.md | 历史冻结字段与后决的实际发表层
  AD206: 70b7e93051d2 | ae0f02fc76c5 | 5e1498cbae0d | 43306/468 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FS-TYPE-REGISTRY-206-review.md | 历史冻结字段与后决的实际发表层
  I204: 实收 | 本机原件 | f998758c71dc | 40402/307 | snapshots/window-201-205/round-204/reviewer-notes/original.md | 具名历史后决原笔
  I205: 实收 | 本机原件 | 3536dbbc42e1 | 44777/408 | snapshots/window-201-205/round-205/reviewer-notes/original.md | 具名历史后决原笔
  I206: 实收 | 本机原件 | b44527d83335 | 38897/383 | snapshots/window-206-210/round-206/reviewer-notes/original.md | 具名历史后决原笔
source_ranges:
  NS:
  - 60-73 | af29c5363eab | 414/14
  - 62-64 | 58472f992f8f | 90/3
  - 66-70 | d687e171c0ae | 223/5
  - 69 | 58de349dbe9f | 65/1
  - 72 | 15f3cb589ffc | 14/1
  - 75-100 | fd48b5f994ed | 681/26
  - 91-100 | c603a522df20 | 206/10
  - 95-99 | 5949e943d141 | 111/5
  - 148-155 | 08eea05a4483 | 268/8
  - 151-154 | fd7e93b16908 | 179/4
  - 322-327 | 881c0d51a961 | 153/6
  - 345 | c4852867088b | 53/1
  - 349 | 43662557f846 | 17/1
  - 367-375 | 99983106553e | 219/9
  - 374 | d1e55745002c | 42/1
  - 322-349 | 36faf1306255 | 762/28
  - 66-72 | e9a4840ab2e0 | 240/7
  NI:
  - 36-53 | 77a2aaca0f04 | 314/18
  - 199-218 | 2c1023032ed9 | 392/20
  - 202-204 | 24abb7ed1978 | 74/3
  - 206-209 | 9342f9abb98f | 92/4
  - 210-214 | 675c1eaf25b2 | 111/5
  - 217 | c5d4e8b5d15a | 15/1
  - 223-242 | 85a92ed1238d | 413/20
  - 225 | 339b44c3711c | 24/1
  - 229-239 | 20aa83fb5bf7 | 227/11
  - 231-232 | e78193372c04 | 81/2
  - 234-237 | 5d96940e3225 | 107/4
  - 239 | d6e752eb8440 | 18/1
  - 248-255 | e8d29bc88d6f | 180/8
  - 251-254 | 95e26c3320e7 | 83/4
  - 293-303 | 91ef45a6e26e | 220/11
  - 296-300 | 67d5cfc1d3b6 | 101/5
  - 302 | 2148ad30b44b | 26/1
  - 383-403 | 95e22494ffea | 454/21
  - 387-394 | 486cf380036f | 234/8
  - 397-400 | 030bb9b448be | 66/4
  - 402 | 15f3cb589ffc | 14/1
  - 407-425 | 2e8a65b7214b | 375/19
  - 409 | a4123b0f6ffe | 35/1
  - 414-422 | 67b70565adcc | 216/9
  - 424 | 15f3cb589ffc | 14/1
  - 429-442 | 545e850e1e45 | 345/14
  - 296-302 | fce30be69a7a | 128/7
  MNT:
  - 34-39 | 18cc258803eb | 129/6
  - 41-45 | 5794ae059438 | 117/5
  - 53-54 | 95fb1d26427b | 124/2
  - 64 | 892f477dde43 | 49/1
  - 83-91 | 81fe9829e0d7 | 186/9
  - 34-45 | 744c732d420f | 247/12
  VF:
  - 69-74 | 1d4abb90f2f1 | 204/6
  PATH:
  - 7-10 | 0a3b76ea3e54 | 73/4
  DEN:
  - 69-73 | 18a47847f874 | 233/5
  NIH:
  - 31-36 | 090be54a5ff0 | 64/6
  LIST:
  - 22-39 | a82b355f803f | 443/18
  - 116 | 133a6d7e4f0a | 60/1
  - 138 | f4188c94f278 | 42/1
  - 149-158 | 6f9575ee4ed5 | 237/10
  - 160-168 | 7762ec0b4339 | 248/9
  - 189-197 | 05c66633dd4d | 219/9
  - 193-196 | 32207ca82e6d | 95/4
  - 221-223 | 21b824ebc559 | 98/3
  - 366-371 | e2fddf3e8620 | 141/6
  - 369-370 | 2e61f59c38f4 | 60/2
  - 430-432 | 2d141d3ff9a6 | 89/3
  - 664-667 | 8e6dcc0eb904 | 128/4
  LT:
  - 8-16 | b2fbe231f21b | 116/9
  LC:
  - 1-2 | 555e8cba7a55 | 48/1
  DBG:
  - 6-16 | 517fd4c67f91 | 235/11
  CONT:
  - 7-14 | afc3a5cde7d1 | 338/8
  - 9-13 | f4b64cd6dc11 | 264/5
  ONCE:
  - 54-63 | ecef50d6a358 | 265/10
  ERR:
  - 18-20 | ca7c2d0feeff | 92/3
  - 26-29 | cd5ac27293a0 | 77/4
  - 36-39 | fefdb1eea752 | 90/4
  ERRNO:
  - 5 | c853aa63e40d | 26/1
  FS:
  - 3455-3468 | 28aa7c7bad8b | 317/14
  - 3457-3459 | 84d58f2f9af5 | 94/3
  - 3460 | d1d89003b78c | 17/1
  - 3462-3465 | 124e2f642593 | 112/4
  - 3457-3467 | eb431cdd4b32 | 246/11
  RE:
  - 45-51 | abd9cdcdc1d9 | 129/7
  LIB:
  - 130-135 | e90cf4348e25 | 156/6
  - 132-134 | 723d1515cd96 | 102/3
  - 152-179 | 777466363f62 | 699/28
  - 159-163 | befe2ec71edd | 220/5
  - 178 | 1b33cddd1e09 | 15/1
  - 229-259 | 28ee823b9a83 | 653/31
  - 235-243 | 84512a8f6bc6 | 203/9
  - 245-249 | 506e9446c6ba | 164/5
  - 253-255 | 248e83a119d4 | 93/3
  - 235-236 | 26d468ccb105 | 44/2
  - 235-255 | cfb235128e55 | 497/21
  DC:
  - 224-232 | 9a2fec5d8f5e | 208/9
  - 226-229 | f2bad67f5d17 | 141/4
  TIME_OPT:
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
  WO:
  - 1-33 | ca0dcf1d6a7e | 1909/33
  - 541-610 | 6e77db2e5ccc | 14140/70
  - 577-599 | bb6ecfc14b1e | 2875/23
  - 600-610 | 409b893b1bac | 3684/11
  - 577-610 | c6043d57407f | 6559/34
  PRO:
  - 15-46 | dd146b054621 | 3023/32
  - 55-75 | f8fc9934cf22 | 1399/21
  - 77-117 | 7a8b6a30de71 | 4134/41
  - 67-69 | 8bb8b1d7e473 | 179/3
  - 69 | c7c06dcaf4b5 | 144/1
  - 15-32 | 320c776031ba | 1565/18
  - 111-117 | 1408760fbb63 | 500/7
  - 34-53 | 4bd9afd39d46 | 2050/20
  - 55-65 | f3b00d9d6555 | 722/11
  - 71-75 | 7b8fbb56cb03 | 496/5
  - 77-91 | 5c5b12d7ca83 | 1561/15
  CONV:
  - 1-30 | a2a75ee3f3d0 | 2174/30
  - 6 | 35a326e1d050 | 196/1
  RETRY:
  - 40-56 | 3658429a82fb | 1605/17
  - 73-74 | 13818ae056b4 | 409/2
  - 76-77 | 5cfb22af8479 | 340/2
  C54:
  - 90 | d2e4ca10b4d1 | 320/1
  C55:
  - 63 | f679ed4feaeb | 344/1
  - 71 | 33f7e9868be2 | 410/1
  C90:
  - 45 | 89dec1c5343a | 366/1
  - 62-68 | 68d538886c09 | 1599/7
  C279:
  - 1-47 | b2ca561965c4 | 1483/47
  - 544-552 | 91e22cdb1e30 | 4736/9
  - 554-562 | ceb4e8ff1324 | 1811/9
  - 574-582 | d8d3730df339 | 3952/9
  - 594-614 | e7aca76af5f1 | 9054/21
  - 466-468 | e6b4ad710a78 | 494/3
  AD208:
  - 75-89 | 2d50d764cc3b | 1701/15
  - 90-484 | 25fe0e8a833b | 49965/395
  - 279-296 | 74518daeadee | 3703/18
  - 462-464 | c4d8c2368c53 | 204/3
  K208:
  - 1-36 | b5d4f620e768 | 1901/36
  T32:
  - 61 | 7fc7c54646a9 | 468/1
  - 77 | 76089f8ee2fd | 786/1
  - 95 | f92d72b29c00 | 447/1
  T60:
  - 54-58 | 05b342f21a5b | 2471/5
  M209:
  - 1-33 | 6ac203c8b6e9 | 7546/33
  - 200-228 | f2baba1478fe | 2514/29
  T209:
  - 277-306 | 2651c0c88030 | 5253/30
  - 291 | 569b6b5a8285 | 969/1
  A209:
  - 114-115 | 0a3be5f5ee3e | 330/2
  - 398 | 0390cbf12de3 | 165/1
  - 538-552 | d1a914ecf42b | 2468/15
  - 617 | 83276fe9e650 | 4354/1
  - 634-637 | d01ed4448ad1 | 769/4
  - 645 | 54697e4e7a1d | 261/1
  - 665 | 2aafa02a4b0f | 314/1
  - 666-685 | 2c24d4c70728 | 4052/20
  - 726-745 | 2f18d1fd6ead | 4011/20
  - 846-865 | 920da2824307 | 5630/20
  - 866-885 | 9dc42cb7f4fc | 4403/20
  - 948-957 | f04ba04664ec | 5987/10
  - 1013 | a125ac18b077 | 760/1
  - 1028-1065 | d83afee61058 | 3598/38
  - 634-645 | 6cc71a6868ac | 1965/12
  - 637 | 77248e5564dd | 207/1
  B209:
  - 114-115 | 78ef7023a19d | 336/2
  - 398 | b8c4fdf8bd5d | 168/1
  - 538-552 | f9b1b0cd8dc2 | 2513/15
  - 617 | 74898627bfa1 | 4357/1
  - 634-637 | 90b20ebc793f | 781/4
  - 645 | 07a34f0c6e29 | 264/1
  - 665 | b89f54977980 | 317/1
  - 666-685 | 58d2ed2d07b0 | 4112/20
  - 726-745 | 0d04663241cc | 4071/20
  - 846-865 | 2d9b795c466f | 5690/20
  - 866-885 | f0f82fdde59c | 4463/20
  - 976-1066 | 21cc59bafe97 | 59646/91
  - 977 | a8aeb7f9f9cf | 953/1
  - 986 | 7fb0286c2d49 | 703/1
  - 995 | 5b02311eca36 | 638/1
  - 1004 | 3c15fa3ab924 | 644/1
  - 1013 | a690ac89444a | 652/1
  - 1022 | bbd4efa35c20 | 653/1
  - 1031 | 1b62f1b0c36f | 658/1
  - 1040 | 016c0aa9e241 | 661/1
  - 1049 | 365514537dcd | 654/1
  - 1058 | d06ab0883dc7 | 657/1
  - 1028 | 8b30c17544fe | 877/1
  - 634-645 | a222c43cf91c | 2001/12
  - 976-986 | 7052ec0baedd | 7247/11
  - 1057-1059 | 55a451bd1c4a | 1396/3
  - 637 | b25289adbe6e | 210/1
  D209:
  - 1066-1195 | f41f8c6b09b2 | 259259/130
  - 1197-1204 | c86b636fc9ae | 34513/8
  - 1206-1208 | aa73f78e23f3 | 6349/3
  - 1210 | 3e8e152ad43e | 4649/1
  E209:
  - 645-646 | 121881121b3d | 67392/2
  - 645 | f3a262368543 | 33686/1
  - 646 | d523ed22c0b0 | 33706/1
  - 659-731 | a2c759187d72 | 3479/73
  - 784 | 82e44626a2a0 | 167/1
  - 831 | 01d2fee4afd8 | 182/1
  - 659-724 | 1e804dba3b25 | 2670/66
  I209:
  - 190-207 | b2e7b4b57f39 | 4440/18
  - 211 | 92561c08ad87 | 1404/1
  - 213 | 05bd903c103f | 516/1
  - 215 | 76154929a59a | 1584/1
  - 217 | 05d97bacce04 | 1221/1
  - 219 | bfb83861a1dd | 604/1
  - 224-231 | 6daf9facb61e | 277/8
  - 233-237 | 9ed5c31395de | 2436/5
  - 239-378 | dc00ba660543 | 9743/140
  - 373-378 | 1d85d556c6b0 | 480/6
  - 386-391 | 145a10d67073 | 459/6
  I208:
  - 190-207 | 74518daeadee | 3703/18
  - 259-391 | d836af7e5e8e | 10864/133
  D208:
  - 5712-5841 | 855656bdbada | 230171/130
  - 5843-5850 | 3e033ed3cf86 | 25141/8
  - 5843 | 62140ab32c74 | 3109/1
  - 5844 | 65f6a19cdb47 | 3124/1
  - 5845 | 921bf7a3b7b4 | 3135/1
  - 5846 | 983797218126 | 3135/1
  - 5847 | 95a0bcf851a0 | 3136/1
  - 5848 | 61449def0a7d | 3136/1
  - 5849 | c0e993aa209c | 3183/1
  - 5850 | d093328de31f | 3183/1
  D207:
  - 880-887 | ce5ac60572fb | 23357/8
  - 880 | 50948b37dbb1 | 2886/1
  - 881 | a38ccc9cd64d | 2901/1
  - 882 | 01cf0dee8883 | 2912/1
  - 883 | 569f7d311792 | 2912/1
  - 884 | f04abdd31fec | 2913/1
  - 885 | d122f3abf4dc | 2913/1
  - 886 | 33635801daab | 2960/1
  - 887 | 17f14dfcba1a | 2960/1
  AD207:
  - 87-408 | 643094b06afe | 33564/322
  - 214 | fdf1529a3983 | 1011/1
  I207:
  - 128 | fdf1529a3983 | 1011/1
  D206:
  - 624-625 | 0baa5eac78ba | 4240/2
  - 685-692 | cfe7983276f4 | 25453/8
  - 685 | b60ad27abb3e | 3148/1
  - 686 | 76f740c278e9 | 3163/1
  - 687 | 8468c77e67b2 | 3174/1
  - 688 | a1147f5cfe50 | 3174/1
  - 689 | a3ee80f65f86 | 3175/1
  - 690 | f622b47d3618 | 3175/1
  - 691 | 04d0e9eea82d | 3222/1
  - 692 | 78b5670dc162 | 3222/1
  I206:
  - 318-319 | 6b6f5ae54faf | 172/2
  - 234 | 0f1e7942ce0e | 144/1
  - 235 | 2754691a510b | 147/1
  - 236 | 0a8a9d023790 | 156/1
  - 237 | 809d0f4208f0 | 156/1
  - 238 | ae90a9082e35 | 157/1
  - 239 | 78673618897b | 157/1
  - 240 | 8d22c735c57b | 159/1
  - 241 | 5bbebd3a8978 | 159/1
  AD206:
  - 403-404 | 6b6f5ae54faf | 172/2
  - 319 | 0f1e7942ce0e | 144/1
  - 320 | 2754691a510b | 147/1
  - 321 | 0a8a9d023790 | 156/1
  - 322 | 809d0f4208f0 | 156/1
  - 323 | ae90a9082e35 | 157/1
  - 324 | 78673618897b | 157/1
  - 325 | 8d22c735c57b | 159/1
  - 326 | 5bbebd3a8978 | 159/1
  D204:
  - 38 | 567c3dc8b9df | 463/1
  - 39 | 9f1f0b282616 | 466/1
  - 40 | 6f13b563aa40 | 475/1
  - 41 | 746c7858f6eb | 475/1
  - 42 | 58230851bd47 | 476/1
  - 43 | 9e692c4365d3 | 476/1
  - 44 | 0193de39c3e6 | 523/1
  - 45 | 28a43f166a5a | 523/1
  D205:
  - 45 | 60b93ff53a08 | 1305/1
  - 46 | 1bdd8860ff75 | 1320/1
  - 47 | 6f7bcaaf5df6 | 1329/1
  - 48 | 5329ae174b23 | 1329/1
  - 49 | 1cedc3f4cdbf | 1330/1
  - 50 | aed37949f1af | 1330/1
  - 51 | 6ccd7dafadb6 | 1377/1
  - 52 | 3e161f20858b | 1377/1
  I204:
  - 188 | afc9aea6247a | 72/1
  - 189 | eada61e55d1d | 63/1
  - 190 | 5618caf2faa5 | 72/1
  - 191 | 99cc31198a3d | 72/1
  - 192 | 62cd2cef0ea7 | 73/1
  - 193 | 06663a5268e4 | 73/1
  - 194 | 7ab8a13c03e3 | 75/1
  - 195 | fee2899bbc30 | 75/1
  AD204:
  - 276 | afc9aea6247a | 72/1
  - 277 | eada61e55d1d | 63/1
  - 278 | 5618caf2faa5 | 72/1
  - 279 | 99cc31198a3d | 72/1
  - 280 | 62cd2cef0ea7 | 73/1
  - 281 | 06663a5268e4 | 73/1
  - 282 | 7ab8a13c03e3 | 75/1
  - 283 | fee2899bbc30 | 75/1
  I205:
  - 221 | b98c65324451 | 90/1
  - 281 | 068b9bc31073 | 86/1
  - 222 | a1b086467c98 | 93/1
  - 282 | 9081fea3dbd8 | 77/1
  - 223 | 68004fb1c621 | 102/1
  - 283 | 8a5d6ff84479 | 86/1
  - 224 | fa8ea92e9c6f | 102/1
  - 284 | 60ecd61517d0 | 86/1
  - 225 | 9ac71638fe69 | 103/1
  - 285 | b3bd2bb3b2ee | 87/1
  - 226 | 8b82e228eeee | 103/1
  - 286 | d0c4cab976ff | 87/1
  - 227 | e9cafde03ef5 | 105/1
  - 287 | 2bd2e70308dd | 89/1
  - 228 | fd56420f8ad5 | 105/1
  - 288 | 1f4a284fbef4 | 89/1
  AD205:
  - 307 | b98c65324451 | 90/1
  - 367 | 068b9bc31073 | 86/1
  - 308 | a1b086467c98 | 93/1
  - 368 | 9081fea3dbd8 | 77/1
  - 309 | 68004fb1c621 | 102/1
  - 369 | 8a5d6ff84479 | 86/1
  - 310 | fa8ea92e9c6f | 102/1
  - 370 | 60ecd61517d0 | 86/1
  - 311 | 9ac71638fe69 | 103/1
  - 371 | b3bd2bb3b2ee | 87/1
  - 312 | 8b82e228eeee | 103/1
  - 372 | d0c4cab976ff | 87/1
  - 313 | e9cafde03ef5 | 105/1
  - 373 | 2bd2e70308dd | 89/1
  - 314 | fd56420f8ad5 | 105/1
  - 374 | 1f4a284fbef4 | 89/1
mandatory_quote_windows:
  V1:
    source: NS
    symbol: mnt_set_mountpoint
    definition:
    - 148
    - 155
    window:
    - 151
    - 154
    sha256_short12: fd7e93b16908
    bytes: 179
    LF: 4
    TAB: 4
  V2:
    source: LIST
    symbol: __list_add_between
    definition:
    - 189
    - 197
    window:
    - 193
    - 196
    sha256_short12: 32207ca82e6d
    bytes: 95
    LF: 4
    TAB: 12
  V3:
    source: NS
    symbol: __lookup_mnt
    definition:
    - 60
    - 73
    window:
    - 66
    - 70
    sha256_short12: d687e171c0ae
    bytes: 223
    LF: 5
    TAB: 9
  V4:
    source: NI
    symbol: traverse_mounts
    definition:
    - 223
    - 242
    window:
    - 234
    - 237
    sha256_short12: 5d96940e3225
    bytes: 107
    LF: 4
    TAB: 12
  V5:
    source: NI
    symbol: choose_mountpoint
    definition:
    - 199
    - 218
    window:
    - 210
    - 214
    sha256_short12: 675c1eaf25b2
    bytes: 111
    LF: 5
    TAB: 13
  V6:
    source: NI
    symbol: follow_dotdot
    definition:
    - 383
    - 403
    window:
    - 397
    - 400
    sha256_short12: 030bb9b448be
    bytes: 66
    LF: 4
    TAB: 3
---

# 第 210 批　挂载点如何接入树，路径在树上怎样下行与返回

一个文件系统的同一根目录项可以属于两个不同的挂载实例。给两个实例的同名目录，再只在其中一个下面接挂一棵子树，路径解析会选中哪棵树？本批从实际维护父子关系的写点出发，核清一次普通分量穿越时使用的对象、连续命中时的新起点，以及读到 .. 后重新进入向下查找的过程。一次合包交付挂接、下行和向上返回三部分，共用一棵有确定顺序的树、两条独立推演路线和一次审查。

## 授权、原件与发令位置

正式执行源为 MyOS2 工作令与 Owner 现行决定。Owner 在 X16 原生轮 01a28c78-1aae-7d20-a741-3d4dbc5552d9 要求“现在恢复内核分析主线，继续推进第206到210批次工作。”节律原轮为 01a277b3-3e3d-7212-8fe0-8889d75dea13。MyOS2 采用 MA 1.1-r10.359，Mne 取本项目接收段。设计者按序实读 28 项、13 段共 2976 行，末项至 L572，含第 30、31 条与后继角色要求。新作者、独审和下一位设计者各须按自己当时的原生返回和读账实读。仅现有订阅。 [WO L577–610](https://github.com/08822407d/MyOS2/blob/e3dbed8061ab/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L577-L610)

279 号设计者为 MYOS2-LEAD-002-CODEX-DESIGN-209（01a28d25-b1e7-7711-a6cd-bf2a3e1a717f）。209 作者 EXEC-69（01a28d37-e778-7fe1-a35d-e9b3a0a833b5，gpt-6.2-sol / max）上海 15:33:49 首取 G00。其六件以 c1aa06f3db5c 发表，唯一父 00c3e397cfe8，合 1421620 字节。X16 于 16:00:43 回读，原作者于 16:01:34 独立 G04，16:02:08 停写。本人复开六件固定 Git、候选和保存的活动 Contents、固定 Contents、API Blob；279、AD208、K208 的三件固定来源同为 lead@e3dbed8061ab，并对各自保存的三类 API 原字节。209 唯一作者回执见原 PR17。[原作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7863522997)

REVIEW-209（01a28d53-1a81-7ec0-bedc-baffdc73a40f，gpt-6.2-astra / max）具名原件 I209 为 45322 字节、410 行，SHA-256 短 12 为 1821dd9c383f。其独立裁定与 X16 已采纳字段逐项核同。技术 PASS_BOUNDED_SOURCE_MODEL，正式 RETURN_DOCUMENTATION。R208-01、R208-02、R208-03 已分别签闭，新增两项开放文档 R209-01、R209-02，技术待证 59。209 作者、独审对原六窗分别为 6/6/0。O 有两开两关，W、S 的投递/接收/拒收为 10/5/5 和 14/10/4。扫描 20 次包含 16 个候选返回、4 次 NULL，遇游标跳过 4 次。7 次 park、4 次 detach，两类早返各 2 次。该历史基线与后续技术题分开核算。

| 条件 | 五批 | X16 累计 | 本代周期 | 接续 |
|---|---:|---:|---:|---|
| 设计当时，209 裁定和 280 尚待发表回读 | 3/5 | 8 | 8/20 | 210 作者、独审未派，G00 未取，六件目录未建 |
| 209 裁定、检查点、280 同次真实发表并通过回读 | 4/5 | 9 | 9/20 | 210 可由 X16 另行实派，本批无五批暂停 |
| 210 裁定、检查点、211 合同同次真实发表并通过回读 | 5/5 | 10 | 10/20 | 在派发 211 作者前暂停，等 Owner 原处恢复 |

保留 C12=9、C13=1、X14=22、X15=10。206 既有 TASK_RELEASE 与 FIVE_BATCH_HOLD 各留原笔。若分析未结束，220、240、260、280 批各自在角色收尾和发表回读后正式交接。交接不解除五批暂停，个人权限须另认。300 批或提前完成全部分析时停。X16（MYOS2-A-X16，01a2774a-a608-7312-9911-47c115a34886，gpt-6.3-astra / ultra）为唯一协调发表人；作者、独审与后继设计依第 31 条由不同真实席各自签署。可见型号和档位按原生绑定，后台认证 UNATTESTED。

## 旧边界与本题输入

对 e3dbed8061ab 主线目录直接子级的 215 件数字开头并以 -contract.md 结尾的原合同，以九个完整符号 graft_tree、attach_recursive_mnt、mnt_set_mountpoint、__lookup_mnt、lookup_mnt、choose_mountpoint、traverse_mounts、step_into、follow_dotdot 查正文。实际命中 54 号 L90 及 55 号 L63、71。54 号明留 step_into 等后续接口，55 号停在最后分量/返回接口。32 批成果保留 handle_dots 条件和 step_into 返回生产者。60 批的 __prepend_path 在 getcwd 中向上拼字符串，其 90 号合同和成品已核。209 批遍历一个目录内部的子项与每次打开的游标。本批从挂载对象的子链写入到路径下行及向上后的再次下行，仅用已经给定的有效对象。 [C54 L90](https://github.com/08822407d/MyOS2/blob/e3dbed8061ab/agent-workspace/lead/MYOS2-LEAD-002/54-user-path-init-contract.md#L90) [C55 L63](https://github.com/08822407d/MyOS2/blob/e3dbed8061ab/agent-workspace/lead/MYOS2-LEAD-002/55-user-last-component-contract.md#L63) [C55 L71](https://github.com/08822407d/MyOS2/blob/e3dbed8061ab/agent-workspace/lead/MYOS2-LEAD-002/55-user-last-component-contract.md#L71) [T32 L61](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-last-component-32/last-component.md#L61) [T32 L77](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-last-component-32/last-component.md#L77) [T32 L95](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-last-component-32/last-component.md#L95) [C90 L45](https://github.com/08822407d/MyOS2/blob/e3dbed8061ab/agent-workspace/lead/MYOS2-LEAD-002/90-user-fs-context-cwd-contract.md#L45) [C90 L62–68](https://github.com/08822407d/MyOS2/blob/e3dbed8061ab/agent-workspace/lead/MYOS2-LEAD-002/90-user-fs-context-cwd-contract.md#L62-L68) [T60 L54–58](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-fs-context-cwd-60/fs-context-cwd.md#L54-L58) [C279 L466–468](https://github.com/08822407d/MyOS2/blob/e3dbed8061ab/agent-workspace/lead/MYOS2-LEAD-002/279-kernel-dcache-directory-cursor-contract.md#L466-L468)

从 time@a039d9803ade 打开 namespace.c、namei.c 的下列实际定义，连同引用的字段、宏及活动调用点。对象沿路径表示 vfsmount_s * 和 dentry_s * 两个成员。以 &A.mnt 等表示嵌入成员的地址，用 A 等表示 mount_s *；挂载点对象和它所指的目录项另列。读出哪个函数从哪个成员取 container_of，分别对内嵌 mnt、mnt_child 两种实参。类型证据限声明和字段源，不做结构尺寸或偏移字节推测。 [PATH L7–10](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/path.h#L7-L10) [MNT L34–45](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/mount.h#L34-L45) [MNT L53–54](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/mount.h#L53-L54) [MNT L64](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/mount.h#L64) [MNT L83–91](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/mount.h#L83-L91) [VF L69–74](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/mount.h#L69-L74) [DEN L69–73](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/dcache.h#L69-L73) [NI L36–53](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namei.c#L36-L53) [NIH L31–36](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/namei.h#L31-L36) [LT L8–16](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list_types.h#L8-L16) [CONT L9–13](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/linux/stddef.h#L9-L13)

**普通夹具 P0。** 五个有效 mount_s 对象 R、A、B、C、D，各有独立 vfsmount 成员、mnt_child 和 mnt_mounts。R 使用 SB_R、根目录项 r；A 和 B 确切共享 SB_S 与根目录项 s；C 使用 SB_C、根 c；D 使用 SB_D、根 d。四个超级块互异。目录项 r、s、c、d 各自 d_parent 指向自己；x、y、z 的 d_parent 均为 r，u 的 d_parent 为 s，h 的 d_parent 为 d。以上目录项均为有效普通目录，在标明的文件系统中，全程身份不变。枚举位置的 (A,s) 统一表示 (&A.mnt,s)。

采用普通可表示的 LP64 值。P0 下各 mount 的 mnt_parent 指向自身，mnt_mountpoint 是对应的根，mnt_mp 为 NULL，mnt_flags 为 0；自身 mnt_child 的两向均指向自身，各 mnt_mounts.anchor 双向自指，count=0。四个独立 mountpoint_s MPx、MPy、MPu、MPc 的 m_dentry 分别为 x、y、u、c，m_count 均为 1。夹具供应这些已有普通对象与身份，跳过分配、系统调用、dentry 名字查找、挂载点取得和权限处理。各步串行，只跟踪给定函数实际读写，不赋予注释中的传播、锁或引用增减行为。通路是阶段 2 固定源码和值推演。 [NS L75–100](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namespace.c#L75-L100) [NS L322–349](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namespace.c#L322-L349) [NS L367–375](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namespace.c#L367-L375)

### P1 至 P4，按序接挂四次

| 步 | 入口 graft_tree(mnt, p, mp) | 对照要求 |
|---|---|---|
| P1 | A, R, MPx | 从空的 R 子链追到实际尾插参数与计数 |
| P2 | B, R, MPy | 与 P1 连续，说明已在链内的兄弟及首尾变化 |
| P3 | C, A, MPu | 对照 A 与 B 的共享根，辨认实际被更新的挂载实例 |
| P4 | D, C, MPc | 挂接位置等于目的挂载的根；为后续两次连续命中与上行提供输入 |

对四次分别写清 graft_tree 到 attach_recursive_mnt 到 mnt_set_mountpoint 的实参顺序，三个子对象字段的旧值、新值及真实语句；尾插时 lhdr、new、prev、next、anchor 逐一有名有类型，列条件读取、四个邻接写点及其先后和 count++ 的旧新值。空环中 next 与 prev 可指同一锚，按成员分列。每步从上一终态起立表，含五个 mount 的 mnt_parent、mnt_mountpoint、mnt_mp、child.next/prev、每个父锚的 next/prev、两向完整环顺序和 count；另列四个 mp.m_count、各 mnt_root/mnt_sb 的写入次数与终值。导出按父插入次序及其逆序，与从锚的正反向实走所得各对一次。逐个标明 void 帮手的正常返回边界和外侧两个 int 返回生产者，遇等值写照实入账。P0 的夹具供值不增加源码写次数。 [NS L148–155](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namespace.c#L148-L155) [NS L345](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namespace.c#L345) [NS L349](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namespace.c#L349) [NS L374](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namespace.c#L374) [LIST L160–168](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L160-L168) [LIST L189–197](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L189-L197) [LIST L221–223](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L221-L223) [LIST L664–667](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L664-L667) [ERRNO L5](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/errno-base.h#L5)

列出 LIST_DEFINATION、DEBUG、PREFIX_STATIC_INLINE、定义单元及 WRITE_ONCE 的原式和适用条件。在给定有效普通链上按源码顺序求字段前后值。命中一个声明或宏体不能确定实际二进制使用哪个翻译单元。只分析有效环和普通对象。 [LIST L22–39](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L22-L39) [LIST L116](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L116) [LIST L138](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L138) [LC L1–2](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.c#L1-L2) [DBG L6–16](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/compiler/myos_debug_option.h#L6-L16) [ONCE L54–63](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/rwonce.h#L54-L63)

### W，八个独立的向下调用

每行单独取得指定 P 快照，nd.root=(R,r)。给定 nd.path 入值，再以 *已查得的目录项* 作为 step_into(nd,dentry) 的第二实参。不得把原 nd.path.dentry 当作第二实参。每行从表中快照独立起算。

| 案 | 冻结的树 | nd.path 入值 | dentry 实参 |
|---|---|---|---|
| W01 | P0 | (R,r) | x |
| W02 | P1 | (R,r) | x |
| W03 | P2 | (R,r) | y |
| W04 | P4 | (R,r) | z |
| W05 | P3 | (A,s) | u |
| W06 | P4 | (A,s) | u |
| W07 | P4 | (B,s) | u |
| W08 | P4 | (C,c) | c |

给每个 case 分配本次 nd 与本次局部 path 身份；先记 handle_mounts 的两次种入。对每一轮 traverse_mounts 列 probe 的 path 两成员、所属 parent、其子链锚、当前 mnt_lp、顺序访问的 child、下一个结点或锚、两个等式各自左右操作数和是否真的求值。第一次匹配后立即 return，后续候选不列作访问。写全 __lookup_mnt 的 mount_s * 返回源、lookup_mnt 的 vfsmount_s * 或 NULL 返回源、取子挂载根和换入路径的顺序；最后一次空返回进入 int 的哪一层、何处复制 nd.path 以及 step_into 的 const char * 返回。记下所有循环回边，终局不覆盖中间路径对。W03/W04 对见兄弟的顺序、W05/W06 对见 P4 新增根上接挂的效果，W06/W07 用同一 SB 与相同 dentry 区分挂载身份，W08 核根 dentry 也是有效实参。 [NS L60–73](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namespace.c#L60-L73) [NS L91–100](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namespace.c#L91-L100) [NI L223–242](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namei.c#L223-L242) [NI L248–255](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namei.c#L248-L255) [NI L293–303](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namei.c#L293-L303) [ERR L26–29](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/err.h#L26-L29) [ERRNO L5](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/errno-base.h#L5)

### L 与 Y，两个连续的普通分量序列

两条序列都使用一次建成的 P4，分别从独立的 nd.path=(R,r)、nd.root=(R,r) 起步。序列内 nd.path 在相邻步骤间真实传递；nd.last_type 在 .. 步给定为 LAST_DOTDOT。普通步直接给 step_into 第二实参。L1 step_into(x)，L2 step_into(u)，L3 step_into(h)，L4 handle_dots(..)，L5 handle_dots(..)，L6 handle_dots(..)，L7 handle_dots(..)。另一组 Y1 step_into(y)，Y2 step_into(u)，Y3 handle_dots(..)，Y4 handle_dots(..)。人工给的状态和执行写逐栏标记。不得把 Y1 接到 L7，或每个 .. 都重置树上的 nd.path。

每个 .. 步先核是否位于本挂载根、real_mount 的内嵌成员、mnt_has_parent 的两个操作数。choose_mountpoint 每轮按序给原 m、mountpoint、读取的新 m、root.dentry 比较及条件求值的 root.mnt 比较、mountpoint 与新 m.mnt_root 比较、选到的两成员/继续跨过根/返回假。若该函数未调用，两成员留“未调用”；未写的临时 path 无可用值。follow_dotdot 在选到挂载点时对 nd.path 的第一次替换、随后 old->d_parent 的读取，与父返回 NULL 路上的 goto 分别核。handle_dots 据 IS_ERR 与 parent==NULL 的实际判断选择 step_into 的第二实参；内层仍须按普通向下规则完成，区分 chosen mountpoint、覆写到 nd.path 的中间 pair 和最终 pair。解释 L4/L5/L6/L7 与 Y3/Y4 的具体差别。注明本夹具哪些正常条件分支未覆盖，未覆盖处保持导航。 [NI L199–218](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namei.c#L199-L218) [NI L383–403](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namei.c#L383-L403) [NI L407–425](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namei.c#L407-L425) [MNT L83–91](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/mount.h#L83-L91) [DEN L69–73](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/dcache.h#L69-L73) [ERR L18–20](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/err.h#L18-L20) [ERR L36–39](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/err.h#L36-L39)

P、W、L、Y 各按调用点、按案、按组累计，并从明细重算。挂接次数、邻接写次数、count 写次数分开；lookup 轮数、到达的候选数、两个比较各自求值/真/假数、命中、落到锚、换根、最终整对复制分开；上行的根检测、父循环、跳过的根挂点、选成/选空、d_parent 读取、两种 step_into 入参、嵌套向下轮次分开。明确分母，嵌套调用只在指定层计一次。区分 int、bool、mount_s *、vfsmount_s *、dentry_s *、const char * 和 NULL/零的来源，不以单一 SUCCESS 代替。

## 两路推演和图的验收

A 由源码实际写点顺推，保存 P0–P4 的挂载与链字段、四次挂接写顺序、W 全案及 L/Y 连续状态。B 独立从四次挂接的 (parent,child,mp) 登记、源中尾插和字段赋值建立父映射与逐父插入序列，用序列重建完整双向链；由当前挂载、该序列和查询目录项独立枚举候选，按父映射与 mountpoint 独立倒查 ..。B 亦交 P/W/L/Y 明细、typed 返回和各组统计，在其自己的真实实现点及本件字段来源上立证。两路可以共用夹具和固定源，B 不读入 A 的格值或总数。两路完成后逐步对事件、是否求值、所有对象身份、前后值和次序；出现差异应定位到原点，不能通过从 A 覆写 B 平账。

图只表达 W 的一次 step_into 及其内部多轮 probe。P、L/Y 的明细仍在两路内核验，不扩充图的 8 案母数。七个节点 ENTRY、PROBE、NEXT、CMP、HIT、MISS、DONE，以下八条有向边为唯一结构。

| 边 | 方向 | 事件及其范围 |
|---|---|---|
| E1 | ENTRY → PROBE | handle_mounts 从 nd 和实参种入局部 pair |
| E2 | PROBE → NEXT | 发起一次 lookup，定位当前父的子链，取首结点 |
| E3 | NEXT → CMP | for 条件命中非锚，取 mnt_child 所属 mount |
| E4 | NEXT → MISS | 首次或步进后已到锚，__lookup_mnt 返回 NULL |
| E5 | CMP → HIT | 对应复合条件为真，立即返回此次 mount，外层取得 vfsmount |
| E6 | CMP → NEXT | 复合条件为假，for 的步进修改候选指针 |
| E7 | HIT → PROBE | 本轮 mounted 为真，顺序换入挂载与新根并继续 |
| E8 | MISS → DONE | 本轮 lookup 返空，traverse/handle 返回 int；step_into 判断、覆写和指针返回 |

A 以 YAML 标明各边端点，八案 × 八边给出 64 个唯一坐标。B 在 DOT **图本体**列同名有向边，边属性可从文本无损还原每个案的单元；头部可另收独立 B 的明细。每格至少能得到 case、edge、from、to、source_reached、访问序号、各次候选/路径对/guard 与左右值、该次 required_truth、实际真值、动作与源码、穿越次数、未走原因、edge_destination_terminal、case_terminal。无条件边与未到源点分开；每次条件在哪一行评估、动作在哪一行发生分别记录。重复探测中同一条件可先假后真，必须保留每次访问及未选另一侧的记录；某格累计非零不能掩掉同一案中其他轮的假判断。不得为零次穿越的格填入已执行动作。共同导航允许引用整段，实际条件和写点须收当案、当轮真正求值的子行；挂载身份和根身份各有独立字段。只在目的节点 DONE 时记终点动作，把“本格目的终点”和“本案最终终点”区分。 [NS L66–72](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namespace.c#L66-L72) [NI L229–239](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namei.c#L229-L239) [NI L296–302](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namei.c#L296-L302)

分别从最终 A 坐标、最终 DOT 边属性重取节点数/边数/方向，多次访问保持顺序；逐案将非零格展开成有序边序列，核 ENTRY 至 DONE、各节点进出计数、复返 PROBE 的次数、每个 CASE 的唯一 DONE。逐案、逐边、全图给出 cells、positive、zero、traversals，校 positive+zero=cells 和 traversals=逐次实际走边数，报告 repeated visits 与 distinct coordinates。当正格穿越大于一次时照实计数。冻结两图后，E 头列各自字节数、LF、Git Blob 与 SHA-256 短 12、可复开的取数物理行。E 分别从 A 与 B 本体抽 W03、W06、W07 每案八格，各 24 格及其组总数，给出实际行/含行尾摘要、端点、每次条件或未达/无条件、动作、终点和有序穿越；可用逐格可解码紧凑表，不以 A 的行号替 B。E 头部和正文中凡声明同一组，都须从成品再解析一次，与相应图本体的值和顺序对齐。独审另行解析两个本体重走并复算所有 64 格和 24 格样本，不只核头汇总。

## D00 · 第 209 批的两项未闭原件

210 实际发令后，作者、独审分别按实际 lead 发表提交重新取得本合同、AD209 裁定、K209 检查点。记录实际 commit、父、树、三件各自路径、Blob、SHA-256 短 12、字节/LF 及活动/固定 Contents、API Blob 对应。I209 的原卷从 reviewer-notes/original.md 重读，再在 AD209 查该原卷的唯一完整逐字嵌入。内层 I209 和外层 AD209 分别保留版本与各发现、判闭、签署、引用的真实物理行与含行尾摘要，按发表实物实测偏移，不借用 AD208 的 +89 或预签下一批提交。在每件主动消费的位置实施，旧冻结原件保留原值。209 的每个阶段单列，210 作者新交证据保持 OPEN/PENDING_INDEPENDENT_REVIEW；两项各由 210 独审作真实签名后决，分别可签闭或继续开。

### R209-01　W01 拒收第一个点项后的事件顺序

原件标识 CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-01，I209 L211 发现、L213 判闭、L377 新增开放。旧 A209、B209 两路 W01.timeline 均在 L645，原行分别为 54697e4e7a1d 与 07a34f0c6e29。原先两路都在第一次回调后添入 FS L3462 的 dot test 1，然后才列 FS L3459 的 false。两路各自的 L634、635、636、637 与 T209 L291 和 E1 已留下原来不同的实际字段。保留完整旧顺序、两个事件的真假和各自原件定位，用新的更正列给出源/顺序。 [A209 L634–645](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/facts-and-boundaries.yaml#L634-L645) [B209 L634–645](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/kernel-dcache-directory-cursor-paths.dot#L634-L645) [T209 L291](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/kernel-dcache-directory-cursor.md#L291) [FS L3455–3468](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L3455-L3468) [LIB L235–236](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/libfs.c#L235-L236) [RE L45–51](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/readdir.c#L45-L51)

补正要求。按旧 A、旧 B 分别从 W01 入口 pos=0、K=0 重建。RE L45 种入，FS L3457 判定，L3458 的 actor 第一次投递“.”并返回 int 7，L3459 返回 bool false，第二条件 L3462 未求值；LIB L235 判断、236 返回 int 0，RE L48 作 file.f_pos 等值 0→0 回写，L51 返回 int 0。保持嵌套的外层条件求值完成与内层回调早返顺序；旧 return_order 中的写次数 1 是事件数，另列被写的值。核 W01 的 ctx、name/bytes、namelen、offset、ino、d_type 六实参。用 W02 的真实首个 actor 接收、FS L3460 置 pos=1、L3462 第二判断、L3463 投递“..”被拒、L3464 false 作相邻对照。W01/E1 的旧 A L948 与旧 B 本体 L977 独立定位，每图 W01 的十格皆复核；A 连续 L948–957，B 第一坐标 L977，此后每隔 9 行一格直至 L1058，各自取字节。 [A209 L948–957](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/facts-and-boundaries.yaml#L948-L957) [B209 L976–986](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/kernel-dcache-directory-cursor-paths.dot#L976-L986) [B209 L1057–1059](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/kernel-dcache-directory-cursor-paths.dot#L1057-L1059) [A209 L665](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/facts-and-boundaries.yaml#L665) [B209 L665](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/kernel-dcache-directory-cursor-paths.dot#L665) [FS L3457–3467](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L3457-L3467)

独审判闭。由固定 FS/LIB/RE 先独立做 W01、W02，再把 W01–W08 与 S1–S7 两次点判是否执行的有序时间线逐一对回两路，注明第一条件未进体时为什么还会进入下一条件求值、在哪些调用中确实提前返回。以同案 actor、dots bool、selection 到达状态、两层 int 返回、回写值、终点、原十格与回调/总数共同验收。可在后继新 A、B 各收一套原行对照与更正，E 比两套，D 立本项状态。获得两路独立复切的实证后，独审仅对此 ID 单独签署；不凭 R209-02、单段叙述或总数相等签闭。

### R209-02　各次选择实到来源与 W07/E6 的终点动作

原件标识 CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-02，I209 L215、217 为发现，L219 为判闭，L378 新增开放。旧 A209、B209 的 source_by_case 均在 L617，原行分别为 83276fe9e650、74898627bfa1；source_ranges L114–115 错把共享 LIB L238–243 当作 W01/W02 实到，L398 另把 FS L3462 算入 W01，L538–552 逐案刊 LIST L430–432。原 selection.source 还存共用范围。记录路径、原值、导航用途、真实到达与纠正。 [A209 L114–115](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/facts-and-boundaries.yaml#L114-L115) [B209 L114–115](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/kernel-dcache-directory-cursor-paths.dot#L114-L115) [A209 L398](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/facts-and-boundaries.yaml#L398) [B209 L398](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/kernel-dcache-directory-cursor-paths.dot#L398) [A209 L538–552](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/facts-and-boundaries.yaml#L538-L552) [B209 L538–552](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/kernel-dcache-directory-cursor-paths.dot#L538-L552) [A209 L617](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/facts-and-boundaries.yaml#L617) [B209 L617](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/kernel-dcache-directory-cursor-paths.dot#L617)

| 两条旧路各自的判定 | 确切身份 | 真实取值点 |
|---|---|---|
| 点项早返 | W01、W02 | LIB L236 返回，未到选择器 |
| dots 通过且 pos=2 | W03、W04、W08、S1、S2、S4 | LIB L238、239 直接取 H，无 LIST 空检 |
| 执行游标空检且为空 | W07、S7 | LIST L431 为真，LIB L240 的 !empty 为假，L243 返回 |
| 执行游标空检且非空 | W05、W06、S3、S5、S6 | LIST L431 为假，LIB L240 的 !empty 为真，L241 选 cursor |

对两路 15 案逐一检查每个 selection、scan、source_by_case、source_ranges 与 case 内各动作。将源码导航、调用条件求值和真实执行行分栏。每一次 scan_positives 另列是根本未调用、循环条件即到锚、遇游标跳过、还是确有候选和返回，逐次列对象、guard 与实际行；不能把整段循环写成每案实到。用 W05 的真实 L241 和后续 park，对比 W08 从空环开始扫描、循环体未进、返回 NULL、实到 L255 的 detach。八案未检 LIST、七案实检，实检中真 2 假 5。 [LIB L152–179](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/libfs.c#L152-L179) [LIB L235–255](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/libfs.c#L235-L255) [LIST L430–432](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L430-L432) [A209 L637](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/facts-and-boundaries.yaml#L637) [B209 L637](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/kernel-dcache-directory-cursor-paths.dot#L637)

W07/E6 单格必取旧 A 本体 L1013（a125ac18b077）和 DOT 本体 L1028（8b30c17544fe）；E209 的头部 sample_rows_A L645 和 sample_rows_B L646 各取 W07/E6，并分别回开正文 L784、831。旧六处保留旧 action_source，标出误含 LIB L241 的共享导航。逐路列实到 LIST L431 即 C.next==C、LIB L240 与 243、RE L48 与 51，含 self_empty=true、!empty=false、NO_CURSOR、返回顺序、回写前后、本案 E2/E4/E6、scan 与 dput 是否发生。与 W05、W08 的真实动作作对照。边目的终点和本案终点分列。两张旧图各自取全量 80/27/53/27，原 W02/W05/W08 样本 30/10/20/10，另核 W07 为 10/3/7/3，顺序是 cells/positive/zero/traversals。不得用新题 64 格替旧 80 格。 [A209 L1013](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/facts-and-boundaries.yaml#L1013) [B209 L1028](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/kernel-dcache-directory-cursor-paths.dot#L1028) [E209 L645](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/evidence.md#L645) [E209 L646](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/evidence.md#L646) [E209 L784](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/evidence.md#L784) [E209 L831](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/evidence.md#L831)

独审判闭。逐路从旧 A、旧 B 的物理坐标和旧 E 两组头/正文样本返回，重算 15 案全部实到性、2/6/7 与 2/5、W07/E6 次序及全部、原样本和增核组。从新件主动使用的字段返回其本件实际版本/局部行证，核原值、纠正值、实际动作和导航的区分；核原记录与本次新件的按案统计、按边统计、图终点、真实 guard 值及顺序，齐全才另签此 ID。两项原发现和两项原判闭均须另有发表后的 AD209 对应实测行。

## 保留历史台账及技术边界

| 批 | 作者冻结（已闭/开放文档/技术待证） | 当次独审后 |
|---|---|---|
| 204 | 61/5/54 | 66/1/54 |
| 205 | 66/1/55 | 67/2/55 |
| 206 | 67/2/56 | 69/0/56 |
| 207 | 69/0/57 | 69/3/57 |
| 208 | 69/3/58 | 72/3/58 |
| 209 | 72/3/59（134 个限定 ID） | 75/2/59（136 个限定 ID） |

以 D209 的 130 个沿用作者行 L1066–1195、八条字段订正 L1197–1204、R208 三个作者待审行 L1206–1208、新 U209 L1210 及 I209 L243–378 的 136 行为入口，按全限定 ID 去重。I209 的 72 条维持已闭、58 条维持待证、3 条本席签闭、1 条新增技术待证、2 条新增开放各单计。R208-01/02/03 对应 I209 L190–207、L373–375，分别是按 P7 三处原文、F03 的两图内外层原行、旧图各六终点实到路径签闭。原作者时点与签闭时点分别记。I208 原卷唯一嵌入 AD208 L90–484（+89），I207 唯一嵌入 AD207 L87–408（+86）；历史层用原发布物实际偏移，当前层另算。 [D209 L1066–1195](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/deferred-findings.yaml#L1066-L1195) [D209 L1197–1204](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/deferred-findings.yaml#L1197-L1204) [D209 L1206–1208](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/deferred-findings.yaml#L1206-L1208) [D209 L1210](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/deferred-findings.yaml#L1210) [AD208 L90–484](https://github.com/08822407d/MyOS2/blob/e3dbed8061ab/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-TMPFS-INODE-CREATION-208-review.md#L90-L484) [AD207 L87–408](https://github.com/08822407d/MyOS2/blob/f29e226b2445/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-SUPERBLOCK-STATFS-207-review.md#L87-L408)

D210 每个 ID 须能回到当时作者的原字段路径、原值、类别、签名和开放证据门、当时独审签后行及外层发表的对应行，再到现态的证据与权限。按原签保留字段存在、显式 null、缺键、计数类别与文本状态。允许用不重复的原件字典加逐 ID 的 (文件、固定提交或原笔、字段路径、物理行、含行尾摘要、计数/用途) 索引，遇需还原的原值同时保留值或无损指针；逐项独立从指向的原件复开验证。完整复制同一历史大表到多件会增加复核成本。不要以统一标签或“继承”替换逐项证据，也不要把字段订正按独立 ID 重算。 [D208 L5712–5841](https://github.com/08822407d/MyOS2/blob/00c3e397cfe8/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/deferred-findings.yaml#L5712-L5841) [D208 L5843–5850](https://github.com/08822407d/MyOS2/blob/00c3e397cfe8/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/deferred-findings.yaml#L5843-L5850) [D207 L880–887](https://github.com/08822407d/MyOS2/blob/b95a7b943914/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/deferred-findings.yaml#L880-L887)

八个旧字段纠正分别为 R173-01、R174-01、R175-01/02、R176-01/02、R179-01/02。按 D209 的逐字段路径重取 D208、D207、D206、D204/D205 的实际字段值、在场/缺键、原签和每层内外行。R205-01/02 的 D206 L624/625 是作者时点 OPEN，后经 I206 L318/319、AD206 L403/404 签闭。[D206 L624–625](https://github.com/08822407d/MyOS2/blob/f0a53e9be8cc/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fs-type-registry-206/deferred-findings.yaml#L624-L625) I206 L318–319 [AD206 L403–404](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FS-TYPE-REGISTRY-206-review.md#L403-L404)

U206 的 P02.2/.5/.6/.8/.9、C02、C03，U207 的 F03、C03、C06、P01.2，U208 的 N05、W02、S4、S5 均保原件中相应见证和权限。U209-01 的 W03、W06、S4、S5 在旧 A、B 各自 L666–685、726–745、846–865、866–885；分别保留具名局部摘要与 P/SB/H、file/cursor/ctx 身份、两次关闭、顺序回调、位置和双向邻接的旧观测门。59 个技术项按本项授权和本项证据重开，不能以本次挂载树的普通值更新旧实机结论。 [A209 L666–685](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/facts-and-boundaries.yaml#L666-L685) [A209 L726–745](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/facts-and-boundaries.yaml#L726-L745) [A209 L846–865](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/facts-and-boundaries.yaml#L846-L865) [A209 L866–885](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/facts-and-boundaries.yaml#L866-L885) [B209 L666–685](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/kernel-dcache-directory-cursor-paths.dot#L666-L685) [B209 L726–745](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/kernel-dcache-directory-cursor-paths.dot#L726-L745) [B209 L846–865](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/kernel-dcache-directory-cursor-paths.dot#L846-L865) [B209 L866–885](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/kernel-dcache-directory-cursor-paths.dot#L866-L885)

本题单增 MyOS2:210:U210-01，作为真实挂载实例及有序路径观测的技术待证。P2 的兄弟接入、W06/W07 共享 dentry 的两路、L5 的向上跨根和再入下行，各自在新 A/B 成品取精确物理行、成员、普通值和摘要。作者冻账预期 75/2/60，共 137 个限定 ID；作者自行关闭数为零。将来须由 Owner 另授真实运行及对象观察权，以同构建及其配置、翻译单元、实际装入实现接回固定源码；绑定同一实例的挂载树、各嵌入 vfsmount、mountpoint 与目录项、SB、锚与节点、nd/root/path 的身份和有效生命周期；取得同次接挂的调用顺序、指针和 count 前后值，继而取得同一路径向下/向上的实际探测、返回、二成员写入与选择顺序，逐见证与对应成员匹配。布局或内存字节主张另需同构建类型和可归属字节。暂仅在已获授权且具证的字段层重开。

## 六件、引文和发表回读

210 正式实派后，目标目录为 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/，上限及正常交付均为下列六件。此次设计在私有目录完成。

| 文件 | 必须从本件取回 |
|---|---|
| MANIFEST.md | 六路径、具名与职责、首查和所据实际三件、每件限界、P1–P13 与 P9 分项、P6、P/W/L/Y 各组数量和返回、两项补正、作者冻结历史口径。 |
| kernel-mount-tree-pathwalk.md | 从挂接写点到两个共享根实例得到不同查询结果的解释；两条 .. 链的中间 pair 与内层下行、类型、源行，W/P/L/Y 可复走的实例和 R209 两项原因、纠正。 |
| facts-and-boundaries.yaml | A 顺序方法的输入、全部步骤与统计，64 格、路径与对应当轮源码，旧 A 的 R209-01/02 原件/独立完整补正。 |
| kernel-mount-tree-pathwalk-paths.dot | B 自己的建树、下行、上行方法与完整值，图本体 7 节点、8 边、64 格；旧 B 头与本体的两个实到性补正及原笔。 |
| deferred-findings.yaml | 可逆的 136 个旧 ID 和 1 个新增技术待证，三时点、各签名和原门、两项原退回待独审、八条字段订正，U210 的分案实证、边界和重开条件。 |
| evidence.md | 下列 6 个新窗与 209 旧窗，固定版本、三组金丝雀、图冻结字节与两份各 24 格抽样；两项旧勘误的直接 A/B 坐标与 E 样本、原全图、三案样本和增核 W07 样本各自的分母，以及逐项重算。 |

本任务适用 agent-workspace/tasks/00-gpt-task-protocol-v2.md 全部十三条。六件各自列 task_id、track_id、followup_id、record_type、produced_by、authored_by、author_task_id、model_per_owner、client_model/effort、backend_attestation、date/timezone、evidence_class、base_snapshot、source_pin、status、inputs_read、open_questions 和发表角色。MD 用可解析 YAML 头，YAML 用顶层字段，DOT 用可剥离的连续头注释。各件按实际消费给版本、相对来源和具体行/字段清单，局部含原行尾短摘要、字节数/LF、用途与消费定位。列定义体、用到的真实分支和只供导航的范围；图本体、头部、正文分别算消费点。即使 A、B 使用同一源行，两件都须能单独回开。引用原审的内层与发表层各自定位。仅有整件摘要或笼统的“见另件”不可替代局部原证。公开文稿使用短 12、相对路径与可回开的固定链接。 [CONV L1–30](https://github.com/08822407d/MyOS2/blob/e3dbed8061ab/agent-workspace/conventions.md#L1-L30) [PRO L15–32](https://github.com/08822407d/MyOS2/blob/e3dbed8061ab/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L15-L32) [PRO L111–117](https://github.com/08822407d/MyOS2/blob/e3dbed8061ab/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L111-L117)

**新 P2 强制六窗。** 仅由 210 作者在 E 形成六个带路径与符号的正式标签，每窗 1–5 行，在定义体中逐字复制含实际缩进、空行、TAB、原行尾。下表由设计者从固定 Git 原始字节切取，是发令窗口，不是 210 作业结果。独审复开定义体并核窗口内能支持的断言，控制流的其余部分按窄行源补证。强制窗不得降级。

| 窗 | 固定 path::symbol | 定义行 | 窗行及链接 | 字节/LF/TAB | SHA-256 短 12 |
|---|---|---|---|---:|---|
| V1 | mykernel/fs/vfs/namespace.c::mnt_set_mountpoint | 148–155 | [NS L151–154](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namespace.c#L151-L154) | 179/4/4 | fd7e93b16908 |
| V2 | mykernel/lib/list/double_list.h::__list_add_between | 189–197 | [LIST L193–196](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L193-L196) | 95/4/12 | 32207ca82e6d |
| V3 | mykernel/fs/vfs/namespace.c::__lookup_mnt | 60–73 | [NS L66–70](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namespace.c#L66-L70) | 223/5/9 | d687e171c0ae |
| V4 | mykernel/fs/vfs/namei.c::traverse_mounts | 223–242 | [NI L234–237](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namei.c#L234-L237) | 107/4/12 | 5d96940e3225 |
| V5 | mykernel/fs/vfs/namei.c::choose_mountpoint | 199–218 | [NI L210–214](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namei.c#L210-L214) | 111/5/13 | 675c1eaf25b2 |
| V6 | mykernel/fs/vfs/namei.c::follow_dotdot | 383–403 | [NI L397–400](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namei.c#L397-L400) | 66/4/3 | 030bb9b448be |

作者从六件最终字节分别数正式标签，按 M/T/A/B/D/E 应为 0/0/0/0/0/6。MANIFEST 填 self_check.verified_claims、quotes_reconfirmed、downgraded_to_inferred，以实际重取的 6/6/0 为正常要求。独审重数并逐窗比原字节。原 E209 的六窗在标签行 659、670、682、694、707、720，其 dcache_dir_open、d_alloc_cursor、dir_emit_dots、scan_positives、dcache_readdir、list_move_tail 分别来自 LIB 132–134、DC 226–229、FS 3462–3465、LIB 159–163、LIB 245–249、LIST 369–370。由 E209 原标签原围栏重取，与固定源对原字节及旧表的短摘要，保留作者和独审各 6/6/0 的分母。新 E 回顾旧窗需另列原版本/行和摘要，不重印旧标签。 [E209 L659–724](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/evidence.md#L659-L724) [LIB L132–134](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/libfs.c#L132-L134) [DC L226–229](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c#L226-L229) [FS L3462–3465](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L3462-L3465) [LIB L159–163](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/libfs.c#L159-L163) [LIB L245–249](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/libfs.c#L245-L249) [LIST L369–370](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L369-L370)

MANIFEST 按协议列 read_channel 与 read_channel_detail，逐项说清原生读书、固定 Git、本人 G00 和实际 API 通道。按 conventions §1 第 2 条保留启动原句，逐字重取。P1 扫连续 40 位十六进制与私有目录；P2 逐窗；P3 原优先序、tree/固定版本、两处物理金丝雀及 ref 身份；P4 按原限定语和前置原件使用否定断言；P5 外部结论有可解析出处；P6 原三数；P7 在 M 的规则矩阵、局部来源清单和正文跳转三处各自含 PRO L69，输入、证据或出处不可得时按原文列 open_questions 或停止报告；P8 新件纪律；P9 十三项分列；P10 代码/脚本条件按任务类型；P11 第一波证据的使用界限；P12 规模与降级手续；P13 真名、实际可见模型档位，无法见后端认证时照实记。 [PRO L34–53](https://github.com/08822407d/MyOS2/blob/e3dbed8061ab/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L34-L53) [PRO L55–65](https://github.com/08822407d/MyOS2/blob/e3dbed8061ab/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L55-L65) [PRO L67–69](https://github.com/08822407d/MyOS2/blob/e3dbed8061ab/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L67-L69) [PRO L71–75](https://github.com/08822407d/MyOS2/blob/e3dbed8061ab/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L71-L75) [PRO L77–117](https://github.com/08822407d/MyOS2/blob/e3dbed8061ab/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L77-L117) [CONV L6](https://github.com/08822407d/MyOS2/blob/e3dbed8061ab/agent-workspace/conventions.md#L6)

启动原句须从 CONV L6 原样取得。

2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。

P9/1–13 分项填本次所见。1 连续十六进制扫描；2 定义/标签/原引；3 固定路径；4 物理端点；5 跨件计数；6 外部出处；7 金丝雀；8 启动原句/通道；9 活动符号与代码件条件；10 补丁检查按本题无代码时写适用性；11 阶段边界；12 当前正常六件下的降级围栏适用性；13 强制锚点齐全。完整本地 P9、项目运行均为 NOT_RUN。新题不运行项目程序或脚本、编译、预处理、链接、Graphviz、QEMU、实机、真实 I/O、安全测试。阶段 2 只用固定源码与普通值；项目运行、运行时引用生命周期、实际并发及布局字节均在证据边界外。 [PRO L77–91](https://github.com/08822407d/MyOS2/blob/e3dbed8061ab/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L77-L91)

双金丝雀从每个固定分支分别重取原行。refs/remotes/origin/time@a039d9803ade 树 fa8d26ffa2cf 的 options_flags L41 与 panic L79 为原对。实际 direct refs/remotes/origin/master@265f8a5a04cd 树 6573fbc8756d 同两处同 Blob，2/2；历史 source-master 的 refs/heads/master@e8e60cd19540 树 80e16693f6cf，options_flags L40 与 panic L79 的历史对照为 0/2。三条 ref、提交对象和树分别认定，同 Blob 不等于同一分支。另按本批实际发令重读 lead/exec 的真实头。 [TIME_OPT L41](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L41) [TIME_PAN L79](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/debug/panic.c#L79) [DIRECT_OPT L41](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/scripts/options_flags.cmake#L41) [DIRECT_PAN L79](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/debug/panic.c#L79) [HIST_OPT L40](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/scripts/options_flags.cmake#L40) [HIST_PAN L79](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/debug/panic.c#L79)

210 作者实派后才由本人首次 G00，核 Owner 当前决定、派单原生关系、四个现行远端 ref、实际 lead/exec 父树和结果目录状态、单写锁、PR16/17 原帖及 head/base/open、全部 issue/review/inline 分页至空页、既有标记。209 执行 G04 的已存基线为 exec 非树 2578→2584，PR16 issue 46/0、review 1/0、inline 0，PR17 issue 100/100/100/100/20/0、review 30/0、inline 0；501 个正项各一、834 个负项各零。这是 209 执行节点的口径。210 G00 须用 209 裁定与 280 系列三件实际发表回读后的基线和当前原 PR，再重核 exec 的预期父 c1aa06f3db5c 与旧树原字节。不得提前代取 G00 或猜新的 lead 对象、计数、回执。

作者收到真实派单后依 G01–G03 做六件，在限定私有区冻结并交回。由 X16 唯一发表，核 expected-head、force=false、旧树、新增精确六路径、两个原 PR 与唯一回执。作者再以同一身份本人 G04，逐件对候选、实发 commit 与父、活动和固定 Contents、API Blob；全翻两个原 PR 的各讨论类型到空页，核唯一回执并记录真实时间后停写。下一独审先核停写，另行独立复算两图、两项 D00、历史和六窗。实做阶段 2 的技术上限为 PASS_BOUNDED_SOURCE_MODEL；完整本地 P9 或运行未做时，正式通过上限为 PASS_PENDING_LOCAL，若仍有文档缺口可 RETURN_DOCUMENTATION。X16 采纳实际裁定后，由另一个后继设计席在 210 实际结果上形成 211 合同，真实发表回读后停在派发 211 作者前。实际用量、重试及读回按各席的可见证据记录。

完整读取 63 号。就同一笔已授权发表按原文核查、重试并回读。“GitHub暂态异常不因一次失败直接停工；先核远端是否已写成，再按63号间隔重试，通常首次加三次。保持expected-head/force=false；未知并行写入不覆盖。记录实际重试和回读结果，不能把工具缺失推断成没有仓库权限。” [RETRY L40–56](https://github.com/08822407d/MyOS2/blob/e3dbed8061ab/agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md#L40-L56) [RETRY L73–74](https://github.com/08822407d/MyOS2/blob/e3dbed8061ab/agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md#L73-L74) [RETRY L76–77](https://github.com/08822407d/MyOS2/blob/e3dbed8061ab/agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md#L76-L77)

设计签署　MYOS2-LEAD-002-CODEX-DESIGN-210，01a28d67-4c5f-72a1-902a-cde644683bb1，gpt-6.2-astra / max，后台认证 UNATTESTED。发表席为 MYOS2-A-X16，gpt-6.3-astra / ultra。
