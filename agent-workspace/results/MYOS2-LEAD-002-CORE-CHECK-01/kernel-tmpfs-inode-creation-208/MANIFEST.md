---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-TMPFS-INODE-CREATION-208
batch: 208
record_type: 作者冻结清单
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
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
- agent-workspace/lead/MYOS2-LEAD-002/278-kernel-tmpfs-inode-creation-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-19-superblock-statfs207-reviewed-tmpfs-inode-creation208.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-SUPERBLOCK-STATFS-207-review.md
- snapshots/window-206-210/owner-resume.bound.json
- snapshots/window-206-210/owner-resume.json
- snapshots/window-206-210/resume-check.json
- agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
- agent-workspace/conventions.md
- agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md
- snapshots/window-206-210/round-208/package.json
- snapshots/window-206-210/round-208/dispatches/author.json
- snapshots/window-206-210/work-208/author/read-ledger.json
- snapshots/window-206-210/round-208/author-g00/verified.json
- snapshots/window-206-210/round-207/after-lead/objects/verified.json
- mykernel/fs/vfs/inode.c
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/MANIFEST.md
- agent-workspace/tasks/00-gpt-task-protocol-v2.md
open_questions:
- R207-01、R207-02、R207-03 各交独审据原笔逐项判定。
- MyOS2:208:U208-01 的活动构建、同一对象、配额时序和可能的字节解释。
- 完整本地 P9、项目运行和活动构建对象待相应证据。
source_versions:
  TC1:
    path: mykernel/scripts/options_flags.cmake
    commit_short12: a039d9803ade
    blob_short12: 6019436417ad
    sha256_short12: 67d64e8ae02f
    bytes: 2658
    LF: 84
    physical_lines: 85
    channel: 固定 Git Blob
  TC2:
    path: mykernel/debug/panic.c
    commit_short12: a039d9803ade
    blob_short12: 2e9d5b195559
    sha256_short12: 08104a5fa836
    bytes: 6472
    LF: 213
    physical_lines: 214
    channel: 固定 Git Blob
  MC1:
    path: mykernel/scripts/options_flags.cmake
    commit_short12: 265f8a5a04cd
    blob_short12: 6019436417ad
    sha256_short12: 67d64e8ae02f
    bytes: 2658
    LF: 84
    physical_lines: 85
    channel: 固定 Git Blob
  MC2:
    path: mykernel/debug/panic.c
    commit_short12: 265f8a5a04cd
    blob_short12: 2e9d5b195559
    sha256_short12: 08104a5fa836
    bytes: 6472
    LF: 213
    physical_lines: 214
    channel: 固定 Git Blob
  HC1:
    path: mykernel/scripts/options_flags.cmake
    commit_short12: e8e60cd19540
    blob_short12: 69f129d529fe
    sha256_short12: fb42dce04a4a
    bytes: 2546
    LF: 78
    physical_lines: 79
    channel: 固定 Git Blob
  HC2:
    path: mykernel/debug/panic.c
    commit_short12: e8e60cd19540
    blob_short12: a66882bf491d
    sha256_short12: 45f2862ffa29
    bytes: 6476
    LF: 213
    physical_lines: 214
    channel: 固定 Git Blob
  C278: &id057
    path: agent-workspace/lead/MYOS2-LEAD-002/278-kernel-tmpfs-inode-creation-contract.md
    commit_short12: f29e226b2445
    blob_short12: 8d11722107db
    sha256_short12: 3713126bfad7
    bytes: 60743
    LF: 496
    physical_lines: 496
    channel: 固定 Git Blob
  K207: &id056
    path: agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-19-superblock-statfs207-reviewed-tmpfs-inode-creation208.md
    commit_short12: f29e226b2445
    blob_short12: a3b1fa9e4e8a
    sha256_short12: f248101d1260
    bytes: 9762
    LF: 159
    physical_lines: 159
    channel: 固定 Git Blob
  AD207: &id055
    path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-SUPERBLOCK-STATFS-207-review.md
    commit_short12: f29e226b2445
    blob_short12: 3056d3feb7d0
    sha256_short12: cee02cbdfbc7
    bytes: 38266
    LF: 408
    physical_lines: 408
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
  OWNER:
    path: snapshots/window-206-210/owner-resume.bound.json
    sha256_short12: fac445574896
    bytes: 1722
    LF: 42
    physical_lines: 42
    channel: 本机留存原件
  OWNER_NATIVE:
    path: snapshots/window-206-210/owner-resume.json
    sha256_short12: fac445574896
    bytes: 1722
    LF: 42
    physical_lines: 42
    channel: 本机留存原件
  RESUME:
    path: snapshots/window-206-210/resume-check.json
    sha256_short12: 68e09b988e66
    bytes: 3284
    LF: 73
    physical_lines: 73
    channel: 本机留存原件
  WO:
    path: agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
    commit_short12: 70b7e93051d2
    blob_short12: ddc6117ded77
    sha256_short12: 199d80aca4e3
    bytes: 90690
    LF: 610
    physical_lines: 610
    channel: 固定 Git Blob
  CV:
    path: agent-workspace/conventions.md
    commit_short12: 70b7e93051d2
    blob_short12: ca21465d1319
    sha256_short12: 78cf52c177ed
    bytes: 6041
    LF: 63
    physical_lines: 63
    channel: 固定 Git Blob
  RETRY:
    path: agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md
    commit_short12: 70b7e93051d2
    blob_short12: 2dd70d822b3b
    sha256_short12: a60f26834a71
    bytes: 6281
    LF: 79
    physical_lines: 79
    channel: 固定 Git Blob
  PKG:
    path: snapshots/window-206-210/round-208/package.json
    sha256_short12: 362a64627e87
    bytes: 476
    LF: 14
    physical_lines: 14
    channel: 本机留存原件
  DISPATCH:
    path: snapshots/window-206-210/round-208/dispatches/author.json
    sha256_short12: 342ff18bf094
    bytes: 647
    LF: 17
    physical_lines: 17
    channel: 本机留存原件
  READ:
    path: snapshots/window-206-210/work-208/author/read-ledger.json
    sha256_short12: fb9be7367098
    bytes: 19453
    LF: 699
    physical_lines: 699
    channel: 本机留存原件
  G00:
    path: snapshots/window-206-210/round-208/author-g00/verified.json
    sha256_short12: 094c62d40640
    bytes: 4192
    LF: 213
    physical_lines: 213
    channel: 本机留存原件
  PROOF207:
    path: snapshots/window-206-210/round-207/after-lead/objects/verified.json
    sha256_short12: a6d0d7a916fe
    bytes: 1091
    LF: 36
    physical_lines: 36
    channel: 本机留存原件
  IN:
    path: mykernel/fs/vfs/inode.c
    commit_short12: a039d9803ade
    blob_short12: a8dd59c50412
    sha256_short12: 02595a62dbee
    bytes: 9874
    LF: 394
    physical_lines: 395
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
  PRO:
    path: agent-workspace/tasks/00-gpt-task-protocol-v2.md
    commit_short12: 70b7e93051d2
    blob_short12: ebb0e304cf48
    sha256_short12: 3a38f239f4a8
    bytes: 10239
    LF: 117
    physical_lines: 117
    channel: 固定 Git Blob
source_ranges:
- &id001
  source: TC1
  lines:
  - 41
  - 41
  sha256_short12: cbbe2a0a6613
  bytes: 42
  LF: 1
  kind: 使用点
  used_for: 完整分支引用上的金丝雀原行
- &id002
  source: TC2
  lines:
  - 79
  - 79
  sha256_short12: fbc05cdd7f27
  bytes: 32
  LF: 1
  kind: 使用点
  used_for: 完整分支引用上的金丝雀原行
- &id003
  source: MC1
  lines:
  - 41
  - 41
  sha256_short12: cbbe2a0a6613
  bytes: 42
  LF: 1
  kind: 使用点
  used_for: 完整分支引用上的金丝雀原行
- &id004
  source: MC2
  lines:
  - 79
  - 79
  sha256_short12: fbc05cdd7f27
  bytes: 32
  LF: 1
  kind: 使用点
  used_for: 完整分支引用上的金丝雀原行
- &id005
  source: HC1
  lines:
  - 40
  - 40
  sha256_short12: c507a180ec1d
  bytes: 29
  LF: 1
  kind: 使用点
  used_for: 完整分支引用上的金丝雀原行
- &id006
  source: HC2
  lines:
  - 79
  - 79
  sha256_short12: 274d8814828a
  bytes: 36
  LF: 1
  kind: 使用点
  used_for: 完整分支引用上的金丝雀原行
- source: C278
  lines:
  - 365
  - 383
  sha256_short12: 6d1d55bc3753
  bytes: 3956
  LF: 19
  kind: 使用点
  used_for: 本批任务、正式发布节奏和身份边界
- source: C278
  lines:
  - 441
  - 447
  sha256_short12: b0802e07c040
  bytes: 1787
  LF: 7
  kind: 使用点
  used_for: 图格与样本说明
- source: C278
  lines:
  - 449
  - 465
  sha256_short12: 1c0bc368ecfb
  bytes: 12447
  LF: 17
  kind: 使用点
  used_for: R207 待审和新 U 的限制
- source: C278
  lines:
  - 469
  - 475
  sha256_short12: a512c76abad3
  bytes: 4482
  LF: 7
  kind: 使用点
  used_for: 固定来源和协议门
- source: C278
  lines:
  - 477
  - 488
  sha256_short12: 496fff4c0210
  bytes: 1889
  LF: 12
  kind: 使用点
  used_for: 六件及各件元数据口径
- source: C278
  lines:
  - 490
  - 494
  sha256_short12: e3eddd5bdc7a
  bytes: 1898
  LF: 5
  kind: 使用点
  used_for: 作者初次 G00、待作 G04、阶段边界与 63
- source: K207
  lines:
  - 80
  - 101
  sha256_short12: 1c20b015b73e
  bytes: 2090
  LF: 22
  kind: 使用点
  used_for: 发令快照和窗计数
- source: AD207
  lines:
  - 77
  - 83
  sha256_short12: 52062bd85b9a
  bytes: 1613
  LF: 7
  kind: 使用点
  used_for: 已生效的 207 原裁定及本批入口
- source: I207
  lines:
  - 35
  - 52
  sha256_short12: 4b614aeea8a3
  bytes: 384
  LF: 18
  kind: 使用点
  used_for: 旧独审原裁定与作者冻结量
- source: I207
  lines:
  - 314
  - 316
  sha256_short12: 51388e1ca6f2
  bytes: 285
  LF: 3
  kind: 使用点
  used_for: 三个开放项原行
- source: OWNER
  lines:
  - 2
  - 20
  sha256_short12: ad334c995269
  bytes: 594
  LF: 19
  kind: 使用点
  used_for: Owner 本轮窗口、原生轮及主对话可见设置
- source: OWNER
  lines:
  - 25
  - 41
  sha256_short12: 3a56cadcd2f0
  bytes: 885
  LF: 17
  kind: 使用点
  used_for: 每五批与交接节奏
- source: OWNER_NATIVE
  lines:
  - 2
  - 20
  sha256_short12: ad334c995269
  bytes: 594
  LF: 19
  kind: 使用点
  used_for: 已和绑定版逐字节校对的 Owner 原轮定义与窗口
- source: RESUME
  lines:
  - 2
  - 6
  sha256_short12: c48d7eea707a
  bytes: 323
  LF: 5
  kind: 使用点
  used_for: 本窗实际接续与权限
- source: WO
  lines:
  - 541
  - 549
  sha256_short12: b009a87ca8d5
  bytes: 1308
  LF: 9
  kind: 使用点
  used_for: 普通 CMake 定位与证据窗计数
- source: WO
  lines:
  - 577
  - 598
  sha256_short12: 76aeb344e675
  bytes: 2874
  LF: 22
  kind: 使用点
  used_for: 第 30 条节奏
- source: WO
  lines:
  - 600
  - 610
  sha256_short12: 409b893b1bac
  bytes: 3684
  LF: 11
  kind: 使用点
  used_for: 第 31 条本机分工
- source: CV
  lines:
  - 6
  - 6
  sha256_short12: 35a326e1d050
  bytes: 196
  LF: 1
  kind: 使用点
  used_for: 逐字启动自检
- source: RETRY
  lines:
  - 73
  - 74
  sha256_short12: 13818ae056b4
  bytes: 409
  LF: 2
  kind: 使用点
  used_for: 暂态写入与回读条款
- source: PKG
  lines:
  - 2
  - 13
  sha256_short12: 7d30c2ee75d1
  bytes: 472
  LF: 12
  kind: 使用点
  used_for: 六件发布范围及执行任务号
- source: DISPATCH
  lines:
  - 2
  - 17
  sha256_short12: da75c0015b4c
  bytes: 645
  LF: 16
  kind: 使用点
  used_for: 实际作者任务注册与可见模型
- source: READ
  lines:
  - 1
  - 8
  sha256_short12: a4dad6cea763
  bytes: 230
  LF: 8
  kind: 使用点
  used_for: 本人段落阅读的登记主体和件数
- source: READ
  lines:
  - 674
  - 699
  sha256_short12: 684bc7cc709c
  bytes: 816
  LF: 26
  kind: 使用点
  used_for: 最终亲读段与确认
- source: G00
  lines:
  - 2
  - 95
  sha256_short12: e04f44e9b262
  bytes: 2035
  LF: 94
  kind: 导航
  used_for: 本人 G00 四个头和两 PR 分页
- source: G00
  lines:
  - 192
  - 212
  sha256_short12: 5cac4eaca109
  bytes: 629
  LF: 21
  kind: 使用点
  used_for: 正负标记、锁与空目录
- source: PROOF207
  lines:
  - 2
  - 35
  sha256_short12: 8d8415dadfcc
  bytes: 1087
  LF: 34
  kind: 使用点
  used_for: 已发表三件的保存回读
- source: IN
  lines:
  - 378
  - 395
  sha256_short12: 3dba71ca3ccf
  bytes: 484
  LF: 17
  kind: 导航
  used_for: 物理行不等于 LF 计数的定义例
- source: M207
  lines:
  - 849
  - 849
  sha256_short12: 68da69690415
  bytes: 88
  LF: 1
  kind: 使用点
  used_for: 旧 P4 误填字段
- source: TC1
  lines:
  - 57
  - 70
  sha256_short12: 094eff190e52
  bytes: 402
  LF: 14
  kind: 使用点
  used_for: P4 配置文本与普通定位
- &id007
  source: PRO
  lines:
  - 14
  - 20
  sha256_short12: f484395fda87
  bytes: 675
  LF: 7
  kind: 使用点
  used_for: P1 的原依据
- &id008
  source: PRO
  lines:
  - 22
  - 32
  sha256_short12: 9b2b2a2f6711
  bytes: 890
  LF: 11
  kind: 使用点
  used_for: P2 的原依据
- &id009
  source: PRO
  lines:
  - 34
  - 42
  sha256_short12: 164ddb535bd5
  bytes: 1133
  LF: 9
  kind: 使用点
  used_for: P3 的原依据
- &id010
  source: PRO
  lines:
  - 44
  - 46
  sha256_short12: 8f6bf8791383
  bytes: 323
  LF: 3
  kind: 使用点
  used_for: P4 的原依据
- &id011
  source: PRO
  lines:
  - 48
  - 53
  sha256_short12: 6226f621f045
  bytes: 592
  LF: 6
  kind: 使用点
  used_for: P5 的原依据
- &id012
  source: PRO
  lines:
  - 55
  - 64
  sha256_short12: 5dc82666c4dc
  bytes: 603
  LF: 10
  kind: 使用点
  used_for: P6 的原依据
- &id013
  source: PRO
  lines:
  - 66
  - 68
  sha256_short12: 4afb877c4b54
  bytes: 36
  LF: 3
  kind: 使用点
  used_for: P7 的原依据
- &id014
  source: PRO
  lines:
  - 70
  - 75
  sha256_short12: d8068ab97821
  bytes: 497
  LF: 6
  kind: 使用点
  used_for: P8 的原依据
- &id015
  source: PRO
  lines:
  - 77
  - 91
  sha256_short12: 5c5b12d7ca83
  bytes: 1561
  LF: 15
  kind: 使用点
  used_for: P9 的原依据
- &id016
  source: PRO
  lines:
  - 93
  - 99
  sha256_short12: bb1fb04e03c8
  bytes: 900
  LF: 7
  kind: 使用点
  used_for: P10 的原依据
- &id017
  source: PRO
  lines:
  - 101
  - 105
  sha256_short12: 18a506666b44
  bytes: 605
  LF: 5
  kind: 使用点
  used_for: P11 的原依据
- &id018
  source: PRO
  lines:
  - 107
  - 111
  sha256_short12: ff88b21c3502
  bytes: 484
  LF: 5
  kind: 使用点
  used_for: P12 的原依据
- &id019
  source: PRO
  lines:
  - 113
  - 115
  sha256_short12: d187cd218495
  bytes: 195
  LF: 3
  kind: 使用点
  used_for: P13 的原依据
- &id020
  source: PRO
  lines:
  - 79
  - 79
  sha256_short12: 6edf62e31e2f
  bytes: 53
  LF: 1
  kind: 使用点
  used_for: P9 子项
- &id021
  source: PRO
  lines:
  - 80
  - 80
  sha256_short12: 8504f3fa4229
  bytes: 231
  LF: 1
  kind: 使用点
  used_for: P9 子项
- &id022
  source: PRO
  lines:
  - 81
  - 81
  sha256_short12: d4cbe649db06
  bytes: 106
  LF: 1
  kind: 使用点
  used_for: P9 子项
- &id023
  source: PRO
  lines:
  - 82
  - 82
  sha256_short12: 8d2ba85609cd
  bytes: 57
  LF: 1
  kind: 使用点
  used_for: P9 子项
- &id024
  source: PRO
  lines:
  - 83
  - 83
  sha256_short12: 3b11a9c0b56d
  bytes: 139
  LF: 1
  kind: 使用点
  used_for: P9 子项
- &id025
  source: PRO
  lines:
  - 84
  - 84
  sha256_short12: caa6ddaa5733
  bytes: 94
  LF: 1
  kind: 使用点
  used_for: P9 子项
- &id026
  source: PRO
  lines:
  - 85
  - 85
  sha256_short12: 196cdcee912d
  bytes: 104
  LF: 1
  kind: 使用点
  used_for: P9 子项
- &id027
  source: PRO
  lines:
  - 86
  - 86
  sha256_short12: 7e4a1b2ec773
  bytes: 96
  LF: 1
  kind: 使用点
  used_for: P9 子项
- &id028
  source: PRO
  lines:
  - 87
  - 87
  sha256_short12: bd8574a96e44
  bytes: 161
  LF: 1
  kind: 使用点
  used_for: P9 子项
- &id029
  source: PRO
  lines:
  - 88
  - 88
  sha256_short12: 63ea91098d31
  bytes: 119
  LF: 1
  kind: 使用点
  used_for: P9 子项
- &id030
  source: PRO
  lines:
  - 89
  - 89
  sha256_short12: f664bff52075
  bytes: 118
  LF: 1
  kind: 使用点
  used_for: P9 子项
- &id031
  source: PRO
  lines:
  - 90
  - 90
  sha256_short12: 33cec306685b
  bytes: 116
  LF: 1
  kind: 使用点
  used_for: P9 子项
- &id032
  source: PRO
  lines:
  - 91
  - 91
  sha256_short12: dadeaa58c509
  bytes: 50
  LF: 1
  kind: 使用点
  used_for: P9 子项
- &id034
  source: I207
  lines:
  - 75
  - 75
  sha256_short12: 3bfd5f5acb41
  bytes: 1455
  LF: 1
  kind: 使用点
  used_for: 历史独审原判
- &id035
  source: AD207
  lines:
  - 161
  - 161
  sha256_short12: 3bfd5f5acb41
  bytes: 1455
  LF: 1
  kind: 使用点
  used_for: 实发独审原判
- &id036
  source: I207
  lines:
  - 77
  - 77
  sha256_short12: 54a0ad652df2
  bytes: 438
  LF: 1
  kind: 使用点
  used_for: 历史原笔独立判闭门
- &id037
  source: AD207
  lines:
  - 163
  - 163
  sha256_short12: 54a0ad652df2
  bytes: 438
  LF: 1
  kind: 使用点
  used_for: 实发独审判闭门
- &id038
  source: I207
  lines:
  - 314
  - 314
  sha256_short12: 95a4623c4316
  bytes: 95
  LF: 1
  kind: 使用点
  used_for: 逐项开放原签
- &id039
  source: AD207
  lines:
  - 400
  - 400
  sha256_short12: 95a4623c4316
  bytes: 95
  LF: 1
  kind: 使用点
  used_for: 逐项开放实发原签
- &id040
  source: I207
  lines:
  - 79
  - 79
  sha256_short12: 01ddc03e3429
  bytes: 1278
  LF: 1
  kind: 使用点
  used_for: 历史独审原判
- &id041
  source: AD207
  lines:
  - 165
  - 165
  sha256_short12: 01ddc03e3429
  bytes: 1278
  LF: 1
  kind: 使用点
  used_for: 实发独审原判
- &id042
  source: I207
  lines:
  - 81
  - 81
  sha256_short12: a3c3f776914d
  bytes: 390
  LF: 1
  kind: 使用点
  used_for: 历史原笔独立判闭门
- &id043
  source: AD207
  lines:
  - 167
  - 167
  sha256_short12: a3c3f776914d
  bytes: 390
  LF: 1
  kind: 使用点
  used_for: 实发独审判闭门
- &id044
  source: I207
  lines:
  - 315
  - 315
  sha256_short12: d58d7ec4c9a1
  bytes: 95
  LF: 1
  kind: 使用点
  used_for: 逐项开放原签
- &id045
  source: AD207
  lines:
  - 401
  - 401
  sha256_short12: d58d7ec4c9a1
  bytes: 95
  LF: 1
  kind: 使用点
  used_for: 逐项开放实发原签
- &id046
  source: I207
  lines:
  - 83
  - 83
  sha256_short12: d92700f9962d
  bytes: 1311
  LF: 1
  kind: 使用点
  used_for: 历史独审原判
- &id047
  source: AD207
  lines:
  - 169
  - 169
  sha256_short12: d92700f9962d
  bytes: 1311
  LF: 1
  kind: 使用点
  used_for: 实发独审原判
- &id048
  source: I207
  lines:
  - 85
  - 85
  sha256_short12: 9b234129508c
  bytes: 507
  LF: 1
  kind: 使用点
  used_for: 历史原笔独立判闭门
- &id049
  source: AD207
  lines:
  - 171
  - 171
  sha256_short12: 9b234129508c
  bytes: 507
  LF: 1
  kind: 使用点
  used_for: 实发独审判闭门
- &id050
  source: I207
  lines:
  - 316
  - 316
  sha256_short12: e4ecd556a6aa
  bytes: 95
  LF: 1
  kind: 使用点
  used_for: 逐项开放原签
- &id051
  source: AD207
  lines:
  - 402
  - 402
  sha256_short12: e4ecd556a6aa
  bytes: 95
  LF: 1
  kind: 使用点
  used_for: 逐项开放实发原签
- &id052
  source: PRO
  lines:
  - 34
  - 42
  sha256_short12: 164ddb535bd5
  bytes: 1133
  LF: 9
  kind: 使用点
  used_for: 协议通道、目录导航、分支金丝雀
- &id053
  source: PRO
  lines:
  - 44
  - 46
  sha256_short12: 8f6bf8791383
  bytes: 323
  LF: 3
  kind: 使用点
  used_for: P4 否定断言的配置前置及原文要求
- &id054
  source: PRO
  lines:
  - 48
  - 53
  sha256_short12: 6226f621f045
  bytes: 592
  LF: 6
  kind: 使用点
  used_for: P5 外源 URL/DOI 约束及落点
source_quote_links:
  V1: evidence.md#v1
  V2: evidence.md#v2
  V3: evidence.md#v3
  V4: evidence.md#v4
  V5: evidence.md#v5
  V6: evidence.md#v6
guide_receipt:
  entries: 28
  real_return_segments: 13
  physical_lines: 2976
  project_rules: 16
  ma_common_version: 1.1-r10.359
  Mne_task_local: true
  last_entry: 27
  last_line: 572
  final_confirmation: CONFIRMED_NATIVE_RETURN
  receipt_sha256_short12: fb9be7367098
current_owner_scope:
  owner_turn: 01a28c78-1aae-7d20-a741-3d4dbc5552d9
  owner_order: 现在恢复内核分析主线，继续推进第206到210批次工作。
  cadence_turn: 01a277b3-3e3d-7212-8fe0-8889d75dea13
  execution_sources: MyOS2 工作令第 30、31 条与 Owner 当前直接决定
  publisher: 01a2774a-a608-7312-9911-47c115a34886
  batch_window:
  - 206
  - 207
  - 208
  - 209
  - 210
  window_before_author: 2/5
  X16_design_count: 7
  cycle_before_author: 7/20
  stop_before_author: 211
actual_first_G00:
  at: '2026-12-19T14:19:38+08:00'
  refs_short12:
    lead: f29e226b2445
    exec: b95a7b943914
    time: a039d9803ade
    master: 265f8a5a04cd
  publisher_lock_free: true
  result_directory_empty: true
  exact_positive: 488
  absent_probes: 796
  open_prs:
  - 16
  - 17
  prs:
    '16':
      head_short12: f29e226b2445
      base_metadata_short12: de3bb1df906a
      pages:
        issue-comments:
        - 45
        - 0
        inline-comments:
        - 0
        reviews:
        - 1
        - 0
      body_utf16_length: 65532
      body_fingerprint: 3c8e3dd980873053
      fourfield_fingerprint: 03a866994a43b797
    '17':
      head_short12: b95a7b943914
      base_metadata_short12: de3bb1df906a
      pages:
        issue-comments:
        - 100
        - 100
        - 100
        - 100
        - 17
        - 0
        inline-comments:
        - 0
        reviews:
        - 30
        - 0
      body_utf16_length: 65507
      body_fingerprint: e242a2cbaab799f2
      fourfield_fingerprint: 935309986a3e4f1d
  old_discussion_equal: true
startup_selfcheck_quote: 2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。
branch_canary_quotes:
  time:
    ref: refs/remotes/origin/time
    commit_short12: a039d9803ade
    tree_short12: fa8d26ffa2cf
    canaries:
      TC1:
        raw_line_without_final_lf: "\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\"
        source: *id001
        time_line_present: true
        same_blob_as_time: true
      TC2:
        raw_line_without_final_lf: "\tthis_cpu = smp_processor_id();"
        source: *id002
        time_line_present: true
        same_blob_as_time: true
  direct_master:
    ref: refs/remotes/origin/master
    commit_short12: 265f8a5a04cd
    tree_short12: 6573fbc8756d
    canaries:
      MC1:
        raw_line_without_final_lf: "\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\"
        source: *id003
        time_line_present: true
        same_blob_as_time: true
      MC2:
        raw_line_without_final_lf: "\tthis_cpu = smp_processor_id();"
        source: *id004
        time_line_present: true
        same_blob_as_time: true
  historical_master:
    ref: refs/heads/master
    commit_short12: e8e60cd19540
    tree_short12: 80e16693f6cf
    canaries:
      HC1:
        raw_line_without_final_lf: "\t-m64 -mcmodel=large -fPIE \\"
        source: *id005
        time_line_present: false
        same_blob_as_time: false
      HC2:
        raw_line_without_final_lf: "\tthis_cpu = raw_smp_processor_id();"
        source: *id006
        time_line_present: false
        same_blob_as_time: false
self_check:
  verified_claims: 6
  quotes_reconfirmed: 6
  downgraded_to_inferred: 0
P6_tags_by_file:
  MANIFEST.md: 0
  kernel-tmpfs-inode-creation.md: 0
  facts-and-boundaries.yaml: 0
  kernel-tmpfs-inode-creation-paths.dot: 0
  deferred-findings.yaml: 0
  evidence.md: 6
P1_count_by_file:
  MANIFEST.md: 0
  kernel-tmpfs-inode-creation.md: 0
  facts-and-boundaries.yaml: 0
  kernel-tmpfs-inode-creation-paths.dot: 0
  deferred-findings.yaml: 0
  evidence.md: 0
P1_to_P13:
  P1:
    original: *id007
    applicability: 公开六件只使用分支、短版本，连续四十位十六进制与私人绝对路径分别机械扫描。
  P2:
    original: *id008
    applicability: 六个函数体原窗只出现在 evidence.md，逐窗定位符号定义、语义及原字节。
  P3:
    original: *id009
    applicability: 协议的连接器、raw 回退和 tree 导航已实读。本席 mixed 通过固定 Git、本人 G00 和已保存 API 字节。三分支原行分列。
  P4:
    original: *id010
    applicability: 先读配置面再谈全局否定，固定快照限定。本文仅使用静态缺省空值和限定路径可达性，选项文本按第 28 条作定位。
  P5:
    original: *id011
    applicability: 外部技术结论计零，外部 URL/DOI 门在消费外源时适用。仓内链接仅定位已读取材料。
  P6:
    original: *id012
    applicability: 六件逐字按标签扫描，六窗再次从固定定义体反查，规格次序见 self_check。
  P7:
    original: *id013
    applicability: 以实际取证为准，真实构建和同实例缺口进待证。
  P8:
    original: *id014
    applicability: 三项旧补正新件追加，保留旧冻结、独审原笔和历史分类。
  P9:
    original: *id015
    applicability: 十三项静态对应见表，完整本地 P9 为 NOT_RUN。
  P10:
    original: *id016
    applicability: 六件为文档、YAML 和 DOT。代码件、补丁、改动块及脚本执行门不适用。
  P11:
    original: *id017
    applicability: 第一波产出不作为本次技术证据来源。相邻批次只消费已核的界面和历史原值。
  P12:
    original: *id018
    applicability: 正常六件交回。对话逐件降级的拆分要求不适用。
  P13:
    original: *id019
    applicability: 本人真实绑定、客户端可见型号和推理档各自给出，实际后台认证为 UNATTESTED。
P9_static_correspondence:
  1:
    original: *id020
    static_correspondence: 公开六件的 P1 正则零命中。
  2:
    original: *id021
    static_correspondence: 六窗逐一命中固定符号定义，原字节、LF 和 TAB 分开核。
  3:
    original: *id022
    static_correspondence: 逐文件取可复开的固定路径、发布对象与具名私有来源，新增目录由首次 G00 核为空。
  4:
    original: *id023
    static_correspondence: 按物理行而非 LF 数作端点边界。IN 的 395 为无末尾 LF 的有效定义行。
  5:
    original: *id024
    static_correspondence: 六件实际标签顺序 0/0/0/0/0/6，P6 为 6/6/0。
  6:
    original: *id025
    static_correspondence: 外部技术结论与内部检索句柄计零。
  7:
    original: *id026
    static_correspondence: 历史配对两处相异。现时 direct master 与 time 的两个 Blob 相同，以完整 ref、提交与树确认。
  8:
    original: *id027
    static_correspondence: 实读公约 §1 第 2 条逐字给出，实际混合读取通道具名。
  9:
    original: *id028
    static_correspondence: 相关类型、宏、方法表、接口和具体字段按固定源码位置核对。代码件专用门不适用。
  10:
    original: *id029
    static_correspondence: 无改动块或补丁，本项不适用。
  11:
    original: *id030
    static_correspondence: 完整本地 P9、项目运行及实测阶段均记 NOT_RUN。
  12:
    original: *id031
    static_correspondence: 实际使用六件交回，本项的降级围栏不适用。
  13:
    original: *id032
    static_correspondence: 278 要求的六个定义体窗口各一次。
totals_by_route:
  A: &id033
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
  B: *id033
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
graph_freeze:
  A:
    file: facts-and-boundaries.yaml
    blob_short12: 0abf34b47c96
    sha256_short12: 6513b98f1524
    bytes: 179735
    LF: 2582
    nodes:
      file: facts-and-boundaries.yaml
      lines:
      - 2507
      - 2514
      sha256_short12: c4b4edfee866
      bytes: 931
      LF: 8
    edges:
    - file: facts-and-boundaries.yaml
      lines:
      - 2516
      - 2516
      sha256_short12: 7f52f9aa467b
      bytes: 76
      LF: 1
    - file: facts-and-boundaries.yaml
      lines:
      - 2517
      - 2517
      sha256_short12: 9972ff5d3756
      bytes: 78
      LF: 1
    - file: facts-and-boundaries.yaml
      lines:
      - 2518
      - 2518
      sha256_short12: 0751e8598c0d
      bytes: 72
      LF: 1
    - file: facts-and-boundaries.yaml
      lines:
      - 2519
      - 2519
      sha256_short12: 671e73fd1e7f
      bytes: 72
      LF: 1
    - file: facts-and-boundaries.yaml
      lines:
      - 2520
      - 2520
      sha256_short12: 34633005ef0d
      bytes: 73
      LF: 1
    - file: facts-and-boundaries.yaml
      lines:
      - 2521
      - 2521
      sha256_short12: 722ecae51664
      bytes: 75
      LF: 1
    - file: facts-and-boundaries.yaml
      lines:
      - 2522
      - 2522
      sha256_short12: f5c78892ec60
      bytes: 78
      LF: 1
    - file: facts-and-boundaries.yaml
      lines:
      - 2523
      - 2523
      sha256_short12: 22eff1476632
      bytes: 74
      LF: 1
    coordinate_rows:
    - file: facts-and-boundaries.yaml
      lines:
      - 2525
      - 2572
      sha256_short12: 51540393b3e0
      bytes: 17136
      LF: 48
    paths_and_terminals:
      file: facts-and-boundaries.yaml
      lines:
      - 2575
      - 2580
      sha256_short12: c6bd7e8d2f36
      bytes: 1204
      LF: 6
    sample_selector:
      file: facts-and-boundaries.yaml
      lines:
      - 2573
      - 2573
      sha256_short12: 5d71af8cbd76
      bytes: 40
      LF: 1
    sample_totals:
      file: facts-and-boundaries.yaml
      lines:
      - 2582
      - 2582
      sha256_short12: 0c8eeee17645
      bytes: 72
      LF: 1
    totals:
      file: facts-and-boundaries.yaml
      lines:
      - 2581
      - 2581
      sha256_short12: c5eafa54c042
      bytes: 67
      LF: 1
  B:
    file: kernel-tmpfs-inode-creation-paths.dot
    blob_short12: b9d46144fda6
    sha256_short12: 6faa20235813
    bytes: 190837
    LF: 2592
    nodes:
      file: kernel-tmpfs-inode-creation-paths.dot
      lines:
      - 2528
      - 2535
      sha256_short12: c35a7fe5d90a
      bytes: 773
      LF: 8
    edges:
    - file: kernel-tmpfs-inode-creation-paths.dot
      lines:
      - 2536
      - 2542
      sha256_short12: cd4e0d41f29b
      bytes: 2451
      LF: 7
    - file: kernel-tmpfs-inode-creation-paths.dot
      lines:
      - 2543
      - 2549
      sha256_short12: 94978fa1cc72
      bytes: 2476
      LF: 7
    - file: kernel-tmpfs-inode-creation-paths.dot
      lines:
      - 2550
      - 2556
      sha256_short12: 2676a04ee1e0
      bytes: 2441
      LF: 7
    - file: kernel-tmpfs-inode-creation-paths.dot
      lines:
      - 2557
      - 2563
      sha256_short12: 3410629979de
      bytes: 2727
      LF: 7
    - file: kernel-tmpfs-inode-creation-paths.dot
      lines:
      - 2564
      - 2570
      sha256_short12: 2a2a6587fd96
      bytes: 2464
      LF: 7
    - file: kernel-tmpfs-inode-creation-paths.dot
      lines:
      - 2571
      - 2577
      sha256_short12: dc3e65e840b4
      bytes: 2502
      LF: 7
    - file: kernel-tmpfs-inode-creation-paths.dot
      lines:
      - 2578
      - 2584
      sha256_short12: 78225606d202
      bytes: 2681
      LF: 7
    - file: kernel-tmpfs-inode-creation-paths.dot
      lines:
      - 2585
      - 2591
      sha256_short12: c6ec5393797a
      bytes: 2690
      LF: 7
    coordinate_rows:
    - file: kernel-tmpfs-inode-creation-paths.dot
      lines:
      - 2537
      - 2542
      sha256_short12: dba1cdd15f59
      bytes: 2385
      LF: 6
    - file: kernel-tmpfs-inode-creation-paths.dot
      lines:
      - 2544
      - 2549
      sha256_short12: 2c7efd1b44b7
      bytes: 2408
      LF: 6
    - file: kernel-tmpfs-inode-creation-paths.dot
      lines:
      - 2551
      - 2556
      sha256_short12: cf32e4dca5bf
      bytes: 2379
      LF: 6
    - file: kernel-tmpfs-inode-creation-paths.dot
      lines:
      - 2558
      - 2563
      sha256_short12: 1bd42d23e8d2
      bytes: 2665
      LF: 6
    - file: kernel-tmpfs-inode-creation-paths.dot
      lines:
      - 2565
      - 2570
      sha256_short12: 5ce908144dba
      bytes: 2401
      LF: 6
    - file: kernel-tmpfs-inode-creation-paths.dot
      lines:
      - 2572
      - 2577
      sha256_short12: dffb9d07e511
      bytes: 2437
      LF: 6
    - file: kernel-tmpfs-inode-creation-paths.dot
      lines:
      - 2579
      - 2584
      sha256_short12: 331622002de1
      bytes: 2613
      LF: 6
    - file: kernel-tmpfs-inode-creation-paths.dot
      lines:
      - 2586
      - 2591
      sha256_short12: ad1180b3e0b8
      bytes: 2626
      LF: 6
    paths_and_terminals:
      file: kernel-tmpfs-inode-creation-paths.dot
      lines:
      - 2517
      - 2522
      sha256_short12: 66c8e747841e
      bytes: 1222
      LF: 6
    sample_selector:
      file: kernel-tmpfs-inode-creation-paths.dot
      lines:
      - 2515
      - 2515
      sha256_short12: 24680fe8f852
      bytes: 43
      LF: 1
    sample_totals:
      file: kernel-tmpfs-inode-creation-paths.dot
      lines:
      - 2524
      - 2524
      sha256_short12: cbfd958ac35b
      bytes: 75
      LF: 1
    totals:
      file: kernel-tmpfs-inode-creation-paths.dot
      lines:
      - 2523
      - 2523
      sha256_short12: ca5063e72a10
      bytes: 70
      LF: 1
disposition_counts:
  columns:
  - closed_document
  - open_document
  - technical_deferred
  D204_author_freeze:
  - 61
  - 5
  - 54
  I204_adopted:
  - 66
  - 1
  - 54
  D205_author_freeze:
  - 66
  - 1
  - 55
  I205_adopted:
  - 67
  - 2
  - 55
  D206_author_freeze:
  - 67
  - 2
  - 56
  I206_adopted:
  - 69
  - 0
  - 56
  D207_author_freeze:
  - 69
  - 0
  - 57
  I207_adopted:
  - 69
  - 3
  - 57
  D208_author_freeze:
  - 69
  - 3
  - 58
  D208_author_closed: []
  D208_unique_ids: 130
  I208_adopted: PENDING_INDEPENDENT_REVIEW
D00_208:
- R207-01
- R207-02
- R207-03
prior_R207:
  R207-01:
    qualified_id: CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-01
    status: OPEN_AWAITING_INDEPENDENT_REVIEW
    author_closed: false
    adopted_207_by: MYOS2-A-X16
    I207_original_finding: *id034
    AD207_outer_finding: *id035
    I207_original_gate: *id036
    AD207_outer_gate: *id037
    I207_opened: *id038
    AD207_outer_opened: *id039
  R207-02:
    qualified_id: CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-02
    status: OPEN_AWAITING_INDEPENDENT_REVIEW
    author_closed: false
    adopted_207_by: MYOS2-A-X16
    I207_original_finding: *id040
    AD207_outer_finding: *id041
    I207_original_gate: *id042
    AD207_outer_gate: *id043
    I207_opened: *id044
    AD207_outer_opened: *id045
  R207-03:
    qualified_id: CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-03
    status: OPEN_AWAITING_INDEPENDENT_REVIEW
    author_closed: false
    adopted_207_by: MYOS2-A-X16
    I207_original_finding: *id046
    AD207_outer_finding: *id047
    I207_original_gate: *id048
    AD207_outer_gate: *id049
    I207_opened: *id050
    AD207_outer_opened: *id051
R207_03:
  P3: *id052
  P4: *id053
  P5: *id054
file_versions_except_manifest:
  kernel-tmpfs-inode-creation.md:
    file: kernel-tmpfs-inode-creation.md
    blob_short12: 59772867f4a9
    sha256_short12: 120760ae40b6
    bytes: 57200
    LF: 1777
  facts-and-boundaries.yaml:
    file: facts-and-boundaries.yaml
    blob_short12: 0abf34b47c96
    sha256_short12: 6513b98f1524
    bytes: 179735
    LF: 2582
  kernel-tmpfs-inode-creation-paths.dot:
    file: kernel-tmpfs-inode-creation-paths.dot
    blob_short12: b9d46144fda6
    sha256_short12: 6faa20235813
    bytes: 190837
    LF: 2592
  deferred-findings.yaml:
    file: deferred-findings.yaml
    blob_short12: b57b7087955b
    sha256_short12: dda1739f0f24
    bytes: 364172
    LF: 5850
  evidence.md:
    file: evidence.md
    blob_short12: 6eb6fa34c5a4
    sha256_short12: 9f46ec65d048
    bytes: 118006
    LF: 4334
fixed_release_versions:
  AD207: *id055
  K207: *id056
  C278: *id057
owner_decisions_requested_now: []
write_retry_log:
  author_remote_actions: NOT_RUN
  author_local_write_retry: not_needed
usage:
  subscription: 仅现有订阅
  worker_token_totals: UNAVAILABLE_TO_AUTHOR_AT_FREEZE
  shared_account_quota: UNAVAILABLE_TO_AUTHOR_AT_FREEZE
  scope: 独立后台可见值由协调席按实际记账
---

# 第 208 批作者清单

固定 time 源和给定夹具下，独立两路完成 N 七例、W 六例、S 六步。每路 112 笔显式写，100 笔值变、12 笔等值写。13 次范围操作投影到 65 个具名标量。两个图各有 48 格，取样各 24 格。三个 R207 各有可独立复核的补正。

| 文件 | 内容 |
|---|---|
| [MANIFEST.md](MANIFEST.md) | 范围、真实 G00、阶段状态和消费入口 |
| [kernel-tmpfs-inode-creation.md](kernel-tmpfs-inode-creation.md) | 源语义、逐案实值、连续六步、补正正文 |
| [facts-and-boundaries.yaml](facts-and-boundaries.yaml) | 顺序更新、每笔写及 YAML 图坐标 |
| [kernel-tmpfs-inode-creation-paths.dot](kernel-tmpfs-inode-creation-paths.dot) | 独立字段规则、逐步状态和实体 DOT 图 |
| [deferred-findings.yaml](deferred-findings.yaml) | 历史原冻结、后决、独审门及技术待证 |
| [evidence.md](evidence.md) | 定义内原文、固定字节、两图与补正归源 |


## 冻结汇总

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


两图节点各为 8 个，E1–E8 各为 8 条有向边。两图的 W02、W05、W06 分别核成功、带配额失败、零配额失败。图冻结摘要和精确行位于 evidence.md。

作者冻结 69/3/58，共 130 个唯一 ID。R207-01、R207-02、R207-03 由独审按原件逐项裁定。完整本地 P9 和项目运行均为 NOT_RUN。此清单冻结时作者 G04 等实际发表。

## 项目协议与阶段内核查

| P 条款 | 对应情况 | 原条款 |
|---|---|---|
| P1 | 公开六件只使用分支、短版本，连续四十位十六进制与私人绝对路径分别机械扫描。 | [PRO](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L14-L20) |
| P2 | 六个函数体原窗只出现在 evidence.md，逐窗定位符号定义、语义及原字节。 | [PRO](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L22-L32) |
| P3 | 协议的连接器、raw 回退和 tree 导航已实读。本席 mixed 通过固定 Git、本人 G00 和已保存 API 字节。三分支原行分列。 | [PRO](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L34-L42) |
| P4 | 先读配置面再谈全局否定，固定快照限定。本文仅使用静态缺省空值和限定路径可达性，选项文本按第 28 条作定位。 | [PRO](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L44-L46) |
| P5 | 外部技术结论计零，外部 URL/DOI 门在消费外源时适用。仓内链接仅定位已读取材料。 | [PRO](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L48-L53) |
| P6 | 六件逐字按标签扫描，六窗再次从固定定义体反查，规格次序见 self_check。 | [PRO](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L55-L64) |
| P7 | 以实际取证为准，真实构建和同实例缺口进待证。 | [PRO](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L66-L68) |
| P8 | 三项旧补正新件追加，保留旧冻结、独审原笔和历史分类。 | [PRO](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L70-L75) |
| P9 | 十三项静态对应见表，完整本地 P9 为 NOT_RUN。 | [PRO](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L77-L91) |
| P10 | 六件为文档、YAML 和 DOT。代码件、补丁、改动块及脚本执行门不适用。 | [PRO](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L93-L99) |
| P11 | 第一波产出不作为本次技术证据来源。相邻批次只消费已核的界面和历史原值。 | [PRO](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L101-L105) |
| P12 | 正常六件交回。对话逐件降级的拆分要求不适用。 | [PRO](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L107-L111) |
| P13 | 本人真实绑定、客户端可见型号和推理档各自给出，实际后台认证为 UNATTESTED。 | [PRO](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L113-L115) |


| P9 对应 | 处理 |
|---|---|
| 1 | 公开六件的 P1 正则零命中。 |
| 2 | 六窗逐一命中固定符号定义，原字节、LF 和 TAB 分开核。 |
| 3 | 逐文件取可复开的固定路径、发布对象与具名私有来源，新增目录由首次 G00 核为空。 |
| 4 | 按物理行而非 LF 数作端点边界。IN 的 395 为无末尾 LF 的有效定义行。 |
| 5 | 六件实际标签顺序 0/0/0/0/0/6，P6 为 6/6/0。 |
| 6 | 外部技术结论与内部检索句柄计零。 |
| 7 | 历史配对两处相异。现时 direct master 与 time 的两个 Blob 相同，以完整 ref、提交与树确认。 |
| 8 | 实读公约 §1 第 2 条逐字给出，实际混合读取通道具名。 |
| 9 | 相关类型、宏、方法表、接口和具体字段按固定源码位置核对。代码件专用门不适用。 |
| 10 | 无改动块或补丁，本项不适用。 |
| 11 | 完整本地 P9、项目运行及实测阶段均记 NOT_RUN。 |
| 12 | 实际使用六件交回，本项的降级围栏不适用。 |
| 13 | 278 要求的六个定义体窗口各一次。 |


P3 至 P5 的旧原值与适用性、CMake 条件及 P9 第 4 项独立入口见证据。全文取用 MA 1.1-r10.359 同版共用条文，Mne 局部用于接收和身份；本人回执保留 13 段确认。

[三项 R207 的原笔与具名开放](deferred-findings.yaml) [协议补正](evidence.md#r207-03)