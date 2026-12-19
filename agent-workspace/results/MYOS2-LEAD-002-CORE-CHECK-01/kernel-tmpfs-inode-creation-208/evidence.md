---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-TMPFS-INODE-CREATION-208
batch: 208
record_type: 原字节引文、双路冻结图及回核证据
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
- agent-workspace/lead/MYOS2-LEAD-002/278-kernel-tmpfs-inode-creation-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/277-kernel-superblock-statfs-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-SUPERBLOCK-STATFS-207-review.md
- snapshots/window-206-210/round-207/state.json
- mykernel/include/linux/fs/fs.h
- mykernel/block/bdev.c
- mykernel/fs/vfs/shmem.c
- mykernel/lib/list/double_list_types.h
- mykernel/lib/list/double_list_macro.h
- mykernel/fs/vfs/libfs.c
- mykernel/include/uapi/linux/stat.h
- mykernel/include/linux/kernel/types.h
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/kernel-superblock-statfs-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/kernel-superblock-statfs.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/evidence.md
- agent-workspace/tasks/00-gpt-task-protocol-v2.md
- agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-19-superblock-statfs207-reviewed-tmpfs-inode-creation208.md
- snapshots/window-206-210/round-207/reviewer-notes/original.md
- snapshots/window-206-210/round-207/after-lead/objects/verified.json
- snapshots/window-206-210/round-207/author-stop.json
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FS-TYPE-REGISTRY-206-review.md
- snapshots/window-206-210/round-208/author-g00/verified.json
- mykernel/fs/vfs/inode.c
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/deferred-findings.yaml
open_questions:
- R207-01、R207-02、R207-03 各交独审据原笔逐项判定。
- MyOS2:208:U208-01 的活动构建、同一对象、配额时序和可能的字节解释。
- 完整本地 P9、项目运行和活动构建对象待相应证据。
source_versions:
  C278: &id040
    path: agent-workspace/lead/MYOS2-LEAD-002/278-kernel-tmpfs-inode-creation-contract.md
    commit_short12: f29e226b2445
    blob_short12: 8d11722107db
    sha256_short12: 3713126bfad7
    bytes: 60743
    LF: 496
    physical_lines: 496
    channel: 固定 Git Blob
  C277: &id048
    path: agent-workspace/lead/MYOS2-LEAD-002/277-kernel-superblock-statfs-contract.md
    commit_short12: 70b7e93051d2
    blob_short12: b83b372700b6
    sha256_short12: 01d073fd97c1
    bytes: 44688
    LF: 514
    physical_lines: 514
    channel: 固定 Git Blob
  I207: &id052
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
  AD207: &id038
    path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-SUPERBLOCK-STATFS-207-review.md
    commit_short12: f29e226b2445
    blob_short12: 3056d3feb7d0
    sha256_short12: cee02cbdfbc7
    bytes: 38266
    LF: 408
    physical_lines: 408
    channel: 固定 Git Blob
  ADOPT207: &id049
    path: snapshots/window-206-210/round-207/state.json
    sha256_short12: 7cfc60fecd0b
    bytes: 28983
    LF: 502
    physical_lines: 502
    channel: 本机留存原件
  FS:
    path: mykernel/include/linux/fs/fs.h
    commit_short12: a039d9803ade
    blob_short12: fe527991618b
    sha256_short12: a05313d1cfc5
    bytes: 121597
    LF: 3508
    physical_lines: 3509
    channel: 固定 Git Blob
  BD:
    path: mykernel/block/bdev.c
    commit_short12: a039d9803ade
    blob_short12: 8f675b9d5573
    sha256_short12: 3f5fe8bc1c48
    bytes: 9504
    LF: 383
    physical_lines: 384
    channel: 固定 Git Blob
  SH:
    path: mykernel/fs/vfs/shmem.c
    commit_short12: a039d9803ade
    blob_short12: 20c907c2f8d7
    sha256_short12: 3836854e7cc3
    bytes: 12127
    LF: 478
    physical_lines: 479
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
  LIB:
    path: mykernel/fs/vfs/libfs.c
    commit_short12: a039d9803ade
    blob_short12: 42abf318e5f1
    sha256_short12: e3f01f1e2668
    bytes: 6781
    LF: 276
    physical_lines: 277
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
  A207: &id043
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/facts-and-boundaries.yaml
    commit_short12: b95a7b943914
    blob_short12: f06b2acff7a7
    sha256_short12: 2ab537cf8d17
    bytes: 227081
    LF: 2452
    physical_lines: 2452
    channel: 固定 Git Blob
  B207: &id044
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/kernel-superblock-statfs-paths.dot
    commit_short12: b95a7b943914
    blob_short12: 6cfcfdb6a9ce
    sha256_short12: bdfa5e6214b2
    bytes: 236315
    LF: 2435
    physical_lines: 2435
    channel: 固定 Git Blob
  T207: &id042
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/kernel-superblock-statfs.md
    commit_short12: b95a7b943914
    blob_short12: 2ce5090fcf1f
    sha256_short12: 64758fe8a4bd
    bytes: 50359
    LF: 2080
    physical_lines: 2080
    channel: 固定 Git Blob
  M207: &id041
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/MANIFEST.md
    commit_short12: b95a7b943914
    blob_short12: 50728ad49669
    sha256_short12: c92b0385e43d
    bytes: 27281
    LF: 1046
    physical_lines: 1046
    channel: 固定 Git Blob
  E207: &id046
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
  K207: &id039
    path: agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-19-superblock-statfs207-reviewed-tmpfs-inode-creation208.md
    commit_short12: f29e226b2445
    blob_short12: a3b1fa9e4e8a
    sha256_short12: f248101d1260
    bytes: 9762
    LF: 159
    physical_lines: 159
    channel: 固定 Git Blob
  I207S: &id051
    path: snapshots/window-206-210/round-207/reviewer-notes/original.md
    sha256_short12: 643094b06afe
    bytes: 33564
    LF: 322
    physical_lines: 322
    channel: 本机留存原件
  PROOF207:
    path: snapshots/window-206-210/round-207/after-lead/objects/verified.json
    sha256_short12: a6d0d7a916fe
    bytes: 1091
    LF: 36
    physical_lines: 36
    channel: 本机留存原件
  STOP207:
    path: snapshots/window-206-210/round-207/author-stop.json
    sha256_short12: e403ca71fab2
    bytes: 3599
    LF: 139
    physical_lines: 139
    channel: 本机留存原件
  AD206: &id047
    path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FS-TYPE-REGISTRY-206-review.md
    commit_short12: 70b7e93051d2
    blob_short12: ae0f02fc76c5
    sha256_short12: 5e1498cbae0d
    bytes: 43306
    LF: 468
    physical_lines: 468
    channel: 固定 Git Blob
  G00:
    path: snapshots/window-206-210/round-208/author-g00/verified.json
    sha256_short12: 094c62d40640
    bytes: 4192
    LF: 213
    physical_lines: 213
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
  D207: &id045
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/deferred-findings.yaml
    commit_short12: b95a7b943914
    blob_short12: 52d13a9cc2a1
    sha256_short12: 1e38ed4e0226
    bytes: 588021
    LF: 1328
    physical_lines: 1328
    channel: 固定 Git Blob
source_ranges:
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
- &id032
  source: TC1
  lines:
  - 41
  - 41
  sha256_short12: cbbe2a0a6613
  bytes: 42
  LF: 1
  kind: 使用点
  used_for: 完整分支引用上的金丝雀原行
- &id033
  source: TC2
  lines:
  - 79
  - 79
  sha256_short12: fbc05cdd7f27
  bytes: 32
  LF: 1
  kind: 使用点
  used_for: 完整分支引用上的金丝雀原行
- &id034
  source: MC1
  lines:
  - 41
  - 41
  sha256_short12: cbbe2a0a6613
  bytes: 42
  LF: 1
  kind: 使用点
  used_for: 完整分支引用上的金丝雀原行
- &id035
  source: MC2
  lines:
  - 79
  - 79
  sha256_short12: fbc05cdd7f27
  bytes: 32
  LF: 1
  kind: 使用点
  used_for: 完整分支引用上的金丝雀原行
- &id036
  source: HC1
  lines:
  - 40
  - 40
  sha256_short12: c507a180ec1d
  bytes: 29
  LF: 1
  kind: 使用点
  used_for: 完整分支引用上的金丝雀原行
- &id037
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
  - 441
  - 447
  sha256_short12: b0802e07c040
  bytes: 1787
  LF: 7
  kind: 使用点
  used_for: 两图冻结和样本规定
- source: C278
  lines:
  - 469
  - 475
  sha256_short12: a512c76abad3
  bytes: 4482
  LF: 7
  kind: 使用点
  used_for: 实际版本与六窗取证流程
- source: AD207
  lines:
  - 85
  - 86
  sha256_short12: 7bbba78baba0
  bytes: 61
  LF: 2
  kind: 使用点
  used_for: I207 唯一嵌入位置的标题
- source: AD207
  lines:
  - 87
  - 408
  sha256_short12: 643094b06afe
  bytes: 33564
  LF: 322
  kind: 导航
  used_for: 逐字嵌入的原笔导航
- source: K207
  lines:
  - 80
  - 98
  sha256_short12: 900359c487fc
  bytes: 1704
  LF: 19
  kind: 使用点
  used_for: 同轮回读的实际依据及旧 G04 前置基线
- source: I207S
  lines:
  - 1
  - 322
  sha256_short12: 643094b06afe
  bytes: 33564
  LF: 322
  kind: 使用点
  used_for: 设计阶段所收原稿与实发 322 行逐字重开
- source: PROOF207
  lines:
  - 2
  - 35
  sha256_short12: 8d8415dadfcc
  bytes: 1087
  LF: 34
  kind: 使用点
  used_for: 保存的 actual/fixed/API 对账与提交报告
- source: STOP207
  lines:
  - 2
  - 13
  sha256_short12: f68ca2ef8fbe
  bytes: 469
  LF: 12
  kind: 使用点
  used_for: 207 作者本人停笔时点及正式评论
- source: AD206
  lines:
  - 85
  - 86
  sha256_short12: 316deeb28892
  bytes: 5
  LF: 2
  kind: 使用点
  used_for: 上轮原笔入串入口
- source: AD206
  lines:
  - 403
  - 404
  sha256_short12: 6b6f5ae54faf
  bytes: 172
  LF: 2
  kind: 使用点
  used_for: R205 两项独立签闭
- source: G00
  lines:
  - 2
  - 95
  sha256_short12: e04f44e9b262
  bytes: 2035
  LF: 94
  kind: 导航
  used_for: 本人首次 G00 的时点/分支/两 PR 分页
- source: G00
  lines:
  - 192
  - 212
  sha256_short12: 5cac4eaca109
  bytes: 629
  LF: 21
  kind: 使用点
  used_for: 正负标记及空结果目录
- &id002
  source: SH
  lines:
  - 133
  - 136
  sha256_short12: 1073a225024e
  bytes: 141
  LF: 4
  kind: 使用点
  used_for: 从容器首址清前缀，再写 seals 和掩码 flags
- &id003
  source: SH
  lines:
  - 122
  - 157
  sha256_short12: fd15643f34ce
  bytes: 950
  LF: 36
  kind: 导航
  used_for: 定义导航
- &id004
  source: IN
  lines:
  - 380
  - 383
  sha256_short12: dd32c0b3f0f3
  bytes: 101
  LF: 4
  kind: 使用点
  used_for: 特殊 inode 的模式再写和字符设备表、rdev
- &id005
  source: IN
  lines:
  - 378
  - 395
  sha256_short12: 3dba71ca3ccf
  bytes: 484
  LF: 17
  kind: 导航
  used_for: 定义导航
- &id006
  source: SH
  lines:
  - 116
  - 119
  sha256_short12: 7e82b340d681
  bytes: 96
  LF: 4
  kind: 使用点
  used_for: 仅在 max_inodes 非零时递增 free_inodes
- &id007
  source: SH
  lines:
  - 114
  - 120
  sha256_short12: e9e869fe6fa2
  bytes: 148
  LF: 7
  kind: 导航
  used_for: 定义导航
- &id008
  source: SH
  lines:
  - 189
  - 193
  sha256_short12: 71fea1995a1d
  bytes: 193
  LF: 5
  kind: 使用点
  used_for: 成功分支的 error、父大小、实例化和 dget 顺序
- &id009
  source: SH
  lines:
  - 181
  - 199
  sha256_short12: 5e1720da1986
  bytes: 455
  LF: 19
  kind: 导航
  used_for: 定义导航
- &id010
  source: SH
  lines:
  - 203
  - 205
  sha256_short12: 019c45097be1
  bytes: 81
  LF: 3
  kind: 使用点
  used_for: 目录包装的 OR、设备号和返回
- &id011
  source: SH
  lines:
  - 201
  - 206
  sha256_short12: ed1d2654bfc8
  bytes: 154
  LF: 6
  kind: 导航
  used_for: 定义导航
- &id012
  source: SH
  lines:
  - 210
  - 210
  sha256_short12: cfb9269a4f71
  bytes: 53
  LF: 1
  kind: 使用点
  used_for: 普通文件包装的 OR、设备号和直接返回
- &id013
  source: SH
  lines:
  - 208
  - 211
  sha256_short12: f2535f6c21a1
  bytes: 127
  LF: 4
  kind: 导航
  used_for: 定义导航
- &id014
  source: LIB
  lines:
  - 94
  - 98
  sha256_short12: 8a2db1613a38
  bytes: 132
  LF: 5
  kind: 使用点
  used_for: 207 原窗口原始字节
- &id015
  source: LIB
  lines:
  - 88
  - 101
  sha256_short12: 3bd5fb07516d
  bytes: 325
  LF: 14
  kind: 导航
  used_for: 207 符号定义边界
- &id016
  source: E207
  lines:
  - 1290
  - 1297
  sha256_short12: fbfe93b7e6ce
  bytes: 189
  LF: 8
  kind: 使用点
  used_for: 207 原证据标签与码围栏
- &id017
  source: BD
  lines:
  - 85
  - 89
  sha256_short12: 8dca963d34af
  bytes: 141
  LF: 5
  kind: 使用点
  used_for: 207 原窗口原始字节
- &id018
  source: BD
  lines:
  - 84
  - 91
  sha256_short12: 29d6cff5a452
  bytes: 201
  LF: 8
  kind: 导航
  used_for: 207 符号定义边界
- &id019
  source: E207
  lines:
  - 1303
  - 1310
  sha256_short12: 4f184b43a683
  bytes: 203
  LF: 8
  kind: 使用点
  used_for: 207 原证据标签与码围栏
- &id020
  source: LIB
  lines:
  - 45
  - 49
  sha256_short12: dd14f76f78cf
  bytes: 177
  LF: 5
  kind: 使用点
  used_for: 207 原窗口原始字节
- &id021
  source: LIB
  lines:
  - 40
  - 67
  sha256_short12: b97845c26137
  bytes: 778
  LF: 28
  kind: 导航
  used_for: 207 符号定义边界
- &id022
  source: E207
  lines:
  - 1316
  - 1323
  sha256_short12: bda25e44311b
  bytes: 243
  LF: 8
  kind: 使用点
  used_for: 207 原证据标签与码围栏
- &id023
  source: SH
  lines:
  - 291
  - 294
  sha256_short12: c82d596d4cb7
  bytes: 118
  LF: 4
  kind: 使用点
  used_for: 207 原窗口原始字节
- &id024
  source: SH
  lines:
  - 278
  - 307
  sha256_short12: 2889746eb880
  bytes: 706
  LF: 30
  kind: 导航
  used_for: 207 符号定义边界
- &id025
  source: E207
  lines:
  - 1329
  - 1335
  sha256_short12: 6dcfc14e4b2b
  bytes: 180
  LF: 7
  kind: 使用点
  used_for: 207 原证据标签与码围栏
- &id026
  source: LIB
  lines:
  - 30
  - 33
  sha256_short12: 4e918b99bfd0
  bytes: 104
  LF: 4
  kind: 使用点
  used_for: 207 原窗口原始字节
- &id027
  source: LIB
  lines:
  - 28
  - 34
  sha256_short12: f3fabd9edd2d
  bytes: 160
  LF: 7
  kind: 导航
  used_for: 207 符号定义边界
- &id028
  source: E207
  lines:
  - 1341
  - 1347
  sha256_short12: 24f57498476c
  bytes: 163
  LF: 7
  kind: 使用点
  used_for: 207 原证据标签与码围栏
- &id029
  source: SH
  lines:
  - 167
  - 171
  sha256_short12: 13de5ad1c276
  bytes: 143
  LF: 5
  kind: 使用点
  used_for: 207 原窗口原始字节
- &id030
  source: SH
  lines:
  - 159
  - 176
  sha256_short12: 9cd4e88fedcb
  bytes: 434
  LF: 18
  kind: 导航
  used_for: 207 符号定义边界
- &id031
  source: E207
  lines:
  - 1353
  - 1360
  sha256_short12: 49bf51b1052a
  bytes: 201
  LF: 8
  kind: 使用点
  used_for: 207 原证据标签与码围栏
- &id050
  source: ADOPT207
  lines:
  - 303
  - 323
  sha256_short12: c2036962c7f4
  bytes: 2119
  LF: 21
  kind: 使用点
  used_for: 当前采纳字段与独审字节
- &id053
  source: I207
  lines:
  - 75
  - 75
  sha256_short12: 3bfd5f5acb41
  bytes: 1455
  LF: 1
  kind: 使用点
  used_for: 历史独审原判
- &id054
  source: AD207
  lines:
  - 161
  - 161
  sha256_short12: 3bfd5f5acb41
  bytes: 1455
  LF: 1
  kind: 使用点
  used_for: 实发独审原判
- &id055
  source: I207
  lines:
  - 77
  - 77
  sha256_short12: 54a0ad652df2
  bytes: 438
  LF: 1
  kind: 使用点
  used_for: 历史原笔独立判闭门
- &id056
  source: AD207
  lines:
  - 163
  - 163
  sha256_short12: 54a0ad652df2
  bytes: 438
  LF: 1
  kind: 使用点
  used_for: 实发独审判闭门
- &id057
  source: I207
  lines:
  - 314
  - 314
  sha256_short12: 95a4623c4316
  bytes: 95
  LF: 1
  kind: 使用点
  used_for: 逐项开放原签
- &id058
  source: AD207
  lines:
  - 400
  - 400
  sha256_short12: 95a4623c4316
  bytes: 95
  LF: 1
  kind: 使用点
  used_for: 逐项开放实发原签
- &id059
  source: I207
  lines:
  - 79
  - 79
  sha256_short12: 01ddc03e3429
  bytes: 1278
  LF: 1
  kind: 使用点
  used_for: 历史独审原判
- &id060
  source: AD207
  lines:
  - 165
  - 165
  sha256_short12: 01ddc03e3429
  bytes: 1278
  LF: 1
  kind: 使用点
  used_for: 实发独审原判
- &id061
  source: I207
  lines:
  - 81
  - 81
  sha256_short12: a3c3f776914d
  bytes: 390
  LF: 1
  kind: 使用点
  used_for: 历史原笔独立判闭门
- &id062
  source: AD207
  lines:
  - 167
  - 167
  sha256_short12: a3c3f776914d
  bytes: 390
  LF: 1
  kind: 使用点
  used_for: 实发独审判闭门
- &id063
  source: I207
  lines:
  - 315
  - 315
  sha256_short12: d58d7ec4c9a1
  bytes: 95
  LF: 1
  kind: 使用点
  used_for: 逐项开放原签
- &id064
  source: AD207
  lines:
  - 401
  - 401
  sha256_short12: d58d7ec4c9a1
  bytes: 95
  LF: 1
  kind: 使用点
  used_for: 逐项开放实发原签
- &id065
  source: I207
  lines:
  - 83
  - 83
  sha256_short12: d92700f9962d
  bytes: 1311
  LF: 1
  kind: 使用点
  used_for: 历史独审原判
- &id066
  source: AD207
  lines:
  - 169
  - 169
  sha256_short12: d92700f9962d
  bytes: 1311
  LF: 1
  kind: 使用点
  used_for: 实发独审原判
- &id067
  source: I207
  lines:
  - 85
  - 85
  sha256_short12: 9b234129508c
  bytes: 507
  LF: 1
  kind: 使用点
  used_for: 历史原笔独立判闭门
- &id068
  source: AD207
  lines:
  - 171
  - 171
  sha256_short12: 9b234129508c
  bytes: 507
  LF: 1
  kind: 使用点
  used_for: 实发独审判闭门
- &id069
  source: I207
  lines:
  - 316
  - 316
  sha256_short12: e4ecd556a6aa
  bytes: 95
  LF: 1
  kind: 使用点
  used_for: 逐项开放原签
- &id070
  source: AD207
  lines:
  - 402
  - 402
  sha256_short12: e4ecd556a6aa
  bytes: 95
  LF: 1
  kind: 使用点
  used_for: 逐项开放实发原签
- &id071
  source: M207
  lines:
  - 859
  - 882
  sha256_short12: e668277dc3da
  bytes: 370
  LF: 24
  kind: 使用点
  used_for: 原模式值、指针或分母的实际消费
- &id072
  source: T207
  lines:
  - 1994
  - 2007
  sha256_short12: 59b2281dfcb6
  bytes: 2613
  LF: 14
  kind: 使用点
  used_for: 原模式值、指针或分母的实际消费
- &id073
  source: T207
  lines:
  - 2011
  - 2016
  sha256_short12: '642964963219'
  bytes: 978
  LF: 6
  kind: 使用点
  used_for: 原模式值、指针或分母的实际消费
- &id074
  source: T207
  lines:
  - 2071
  - 2078
  sha256_short12: f33f8a1204c7
  bytes: 470
  LF: 8
  kind: 使用点
  used_for: 原模式值、指针或分母的实际消费
- &id075
  source: A207
  lines:
  - 2377
  - 2379
  sha256_short12: 4ff2973a2c6f
  bytes: 43161
  LF: 3
  kind: 使用点
  used_for: 原模式值、指针或分母的实际消费
- &id076
  source: B207
  lines:
  - 2344
  - 2346
  sha256_short12: 1ff93f42edb8
  bytes: 43170
  LF: 3
  kind: 使用点
  used_for: 原模式值、指针或分母的实际消费
- &id077
  source: D207
  lines:
  - 1209
  - 1244
  sha256_short12: 3b5ec42769e8
  bytes: 1612
  LF: 36
  kind: 使用点
  used_for: 原模式值、指针或分母的实际消费
- &id078
  source: E207
  lines:
  - 1423
  - 1429
  sha256_short12: e6aa1b9ba172
  bytes: 680
  LF: 7
  kind: 使用点
  used_for: 原模式值、指针或分母的实际消费
- &id079
  source: PRO
  lines:
  - 34
  - 42
  sha256_short12: 164ddb535bd5
  bytes: 1133
  LF: 9
  kind: 使用点
  used_for: 协议通道、目录导航、分支金丝雀
- &id080
  source: M207
  lines:
  - 23
  - 24
  sha256_short12: 753c593e4fec
  bytes: 129
  LF: 2
  kind: 使用点
  used_for: 207 实际通道
- &id081
  source: M207
  lines:
  - 340
  - 366
  sha256_short12: ec067d304c66
  bytes: 397
  LF: 27
  kind: 使用点
  used_for: 旧具名使用点避开三条规范
- &id082
  source: E207
  lines:
  - 1362
  - 1400
  sha256_short12: 01a1ed2be616
  bytes: 1385
  LF: 39
  kind: 使用点
  used_for: 207 三组金丝雀原记录
- &id083
  source: PRO
  lines:
  - 44
  - 46
  sha256_short12: 8f6bf8791383
  bytes: 323
  LF: 3
  kind: 使用点
  used_for: P4 否定断言的配置前置及原文要求
- &id084
  source: M207
  lines:
  - 849
  - 849
  sha256_short12: 68da69690415
  bytes: 88
  LF: 1
  kind: 使用点
  used_for: 错填为 P9/4 的原值
- &id085
  source: TC1
  lines:
  - 7
  - 9
  sha256_short12: 735e1d7cb0d2
  bytes: 51
  LF: 3
  kind: 使用点
  used_for: 架构默认条件
- &id086
  source: TC1
  lines:
  - 38
  - 51
  sha256_short12: eaf96b23d2b0
  bytes: 320
  LF: 14
  kind: 使用点
  used_for: C 选项金丝雀和 ABI 文本
- &id087
  source: TC1
  lines:
  - 57
  - 70
  sha256_short12: 094eff190e52
  bytes: 402
  LF: 14
  kind: 使用点
  used_for: 内核、架构与 CONFIG 配置文本
- &id088
  source: PRO
  lines:
  - 82
  - 82
  sha256_short12: 8d2ba85609cd
  bytes: 57
  LF: 1
  kind: 使用点
  used_for: 物理行界单列
- &id089
  source: PRO
  lines:
  - 48
  - 53
  sha256_short12: 6226f621f045
  bytes: 592
  LF: 6
  kind: 使用点
  used_for: P5 外源 URL/DOI 约束及落点
- &id090
  source: M207
  lines:
  - 850
  - 850
  sha256_short12: 55c531ba4bad
  bytes: 94
  LF: 1
  kind: 使用点
  used_for: 207 对适用性的原值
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
graph_sample_coordinates:
  A:
  - location:
      file: facts-and-boundaries.yaml
      lines:
      - 2533
      - 2533
      sha256_short12: 3fcdb25a5478
      bytes: 338
      LF: 1
    value:
      case: W02
      edge: E1
      from: N
      to: I
      source_visited: true
      guard: new_inode != NULL
      guard_operand: C2
      evaluated: true
      branch_value: true
      traversals: 1
      zero_reason: null
      destination_action:
      - return C2
      - inode_s *
      action_source: SH:131-153,156;IN:378-395
      edge_destination_terminal: null
      case_terminal: OK
  - location:
      file: facts-and-boundaries.yaml
      lines:
      - 2534
      - 2534
      sha256_short12: a92b26c08205
      bytes: 348
      LF: 1
    value:
      case: W02
      edge: E2
      from: N
      to: QG
      source_visited: true
      guard: new_inode != NULL
      guard_operand: C2
      evaluated: true
      branch_value: false
      traversals: 0
      zero_reason: OTHER_BRANCH
      destination_action: NOT_REACHED_VIA_EDGE
      action_source: SH:101-104,114-120,154-155
      edge_destination_terminal: null
      case_terminal: OK
  - location:
      file: facts-and-boundaries.yaml
      lines:
      - 2535
      - 2535
      sha256_short12: e608249054e5
      bytes: 332
      LF: 1
    value:
      case: W02
      edge: E3
      from: I
      to: S
      source_visited: true
      guard: unconditional
      guard_operand: null
      evaluated: true
      branch_value: true
      traversals: 1
      zero_reason: null
      destination_action:
      - local error=0
      - W02.P.i_size
      - 60
      - 80
      action_source: SH:189-190
      edge_destination_terminal: null
      case_terminal: OK
  - location:
      file: facts-and-boundaries.yaml
      lines:
      - 2536
      - 2536
      sha256_short12: 6ee71537b0b0
      bytes: 378
      LF: 1
    value:
      case: W02
      edge: E4
      from: S
      to: B
      source_visited: true
      guard: unconditional
      guard_operand: null
      evaluated: true
      branch_value: true
      traversals: 1
      zero_reason: null
      destination_action:
      - d_instantiate
      - W02.d
      - C2
      - dget
      - W02.d
      action_source: SH:192-193;DC:287-297,299-334,351-360;DCH:281-286
      edge_destination_terminal: null
      case_terminal: OK
  - location:
      file: facts-and-boundaries.yaml
      lines:
      - 2537
      - 2537
      sha256_short12: edae23cf5641
      bytes: 331
      LF: 1
    value:
      case: W02
      edge: E5
      from: B
      to: OK
      source_visited: true
      guard: unconditional
      guard_operand: null
      evaluated: true
      branch_value: true
      traversals: 1
      zero_reason: null
      destination_action:
      - directory method
      - int
      - 0
      action_source: SH:195,204-205,210
      edge_destination_terminal: OK
      case_terminal: OK
  - location:
      file: facts-and-boundaries.yaml
      lines:
      - 2538
      - 2538
      sha256_short12: d172637a5854
      bytes: 358
      LF: 1
    value:
      case: W02
      edge: E6
      from: QG
      to: U
      source_visited: false
      guard: max_inodes != 0
      guard_operand: NOT_EVALUATED
      evaluated: NOT_EVALUATED
      branch_value: true
      traversals: 0
      zero_reason: SOURCE_NOT_REACHED
      destination_action: NOT_REACHED_VIA_EDGE
      action_source: SH:116-119
      edge_destination_terminal: null
      case_terminal: OK
  - location:
      file: facts-and-boundaries.yaml
      lines:
      - 2539
      - 2539
      sha256_short12: 84af7b9707ec
      bytes: 381
      LF: 1
    value:
      case: W02
      edge: E7
      from: QG
      to: ERR
      source_visited: false
      guard: max_inodes != 0
      guard_operand: NOT_EVALUATED
      evaluated: NOT_EVALUATED
      branch_value: false
      traversals: 0
      zero_reason: SOURCE_NOT_REACHED
      destination_action: NOT_REACHED_VIA_EDGE
      action_source: SH:154-156,185,195,204-205,210
      edge_destination_terminal: null
      case_terminal: OK
  - location:
      file: facts-and-boundaries.yaml
      lines:
      - 2540
      - 2540
      sha256_short12: 48dfaddbeb2d
      bytes: 377
      LF: 1
    value:
      case: W02
      edge: E8
      from: U
      to: ERR
      source_visited: false
      guard: unconditional
      guard_operand: NOT_EVALUATED
      evaluated: NOT_EVALUATED
      branch_value: true
      traversals: 0
      zero_reason: SOURCE_NOT_REACHED
      destination_action: NOT_REACHED_VIA_EDGE
      action_source: SH:154-156,185,195,204-205,210
      edge_destination_terminal: null
      case_terminal: OK
  - location:
      file: facts-and-boundaries.yaml
      lines:
      - 2557
      - 2557
      sha256_short12: 462da91dbb37
      bytes: 347
      LF: 1
    value:
      case: W05
      edge: E1
      from: N
      to: I
      source_visited: true
      guard: new_inode != NULL
      guard_operand: null
      evaluated: false
      branch_value: true
      traversals: 0
      zero_reason: OTHER_BRANCH
      destination_action: NOT_REACHED_VIA_EDGE
      action_source: SH:131-153,156;IN:378-395
      edge_destination_terminal: null
      case_terminal: ERR
  - location:
      file: facts-and-boundaries.yaml
      lines:
      - 2558
      - 2558
      sha256_short12: 37374e5a5221
      bytes: 341
      LF: 1
    value:
      case: W05
      edge: E2
      from: N
      to: QG
      source_visited: true
      guard: new_inode != NULL
      guard_operand: null
      evaluated: false
      branch_value: false
      traversals: 1
      zero_reason: null
      destination_action:
      - W05.sb.s_fs_info
      - 16
      action_source: SH:101-104,114-120,154-155
      edge_destination_terminal: null
      case_terminal: ERR
  - location:
      file: facts-and-boundaries.yaml
      lines:
      - 2559
      - 2559
      sha256_short12: 3517ba903833
      bytes: 356
      LF: 1
    value:
      case: W05
      edge: E3
      from: I
      to: S
      source_visited: false
      guard: unconditional
      guard_operand: NOT_EVALUATED
      evaluated: NOT_EVALUATED
      branch_value: true
      traversals: 0
      zero_reason: SOURCE_NOT_REACHED
      destination_action: NOT_REACHED_VIA_EDGE
      action_source: SH:189-190
      edge_destination_terminal: null
      case_terminal: ERR
  - location:
      file: facts-and-boundaries.yaml
      lines:
      - 2560
      - 2560
      sha256_short12: f40b51fd2a1c
      bytes: 395
      LF: 1
    value:
      case: W05
      edge: E4
      from: S
      to: B
      source_visited: false
      guard: unconditional
      guard_operand: NOT_EVALUATED
      evaluated: NOT_EVALUATED
      branch_value: true
      traversals: 0
      zero_reason: SOURCE_NOT_REACHED
      destination_action: NOT_REACHED_VIA_EDGE
      action_source: SH:192-193;DC:287-297,299-334,351-360;DCH:281-286
      edge_destination_terminal: null
      case_terminal: ERR
  - location:
      file: facts-and-boundaries.yaml
      lines:
      - 2561
      - 2561
      sha256_short12: e5355cdde45f
      bytes: 365
      LF: 1
    value:
      case: W05
      edge: E5
      from: B
      to: OK
      source_visited: false
      guard: unconditional
      guard_operand: NOT_EVALUATED
      evaluated: NOT_EVALUATED
      branch_value: true
      traversals: 0
      zero_reason: SOURCE_NOT_REACHED
      destination_action: NOT_REACHED_VIA_EDGE
      action_source: SH:195,204-205,210
      edge_destination_terminal: null
      case_terminal: ERR
  - location:
      file: facts-and-boundaries.yaml
      lines:
      - 2562
      - 2562
      sha256_short12: b51f55da87b8
      bytes: 332
      LF: 1
    value:
      case: W05
      edge: E6
      from: QG
      to: U
      source_visited: true
      guard: max_inodes != 0
      guard_operand: 16
      evaluated: true
      branch_value: true
      traversals: 1
      zero_reason: null
      destination_action:
      - W05.sb.s_fs_info.free_inodes
      - 5
      - 6
      action_source: SH:116-119
      edge_destination_terminal: null
      case_terminal: ERR
  - location:
      file: facts-and-boundaries.yaml
      lines:
      - 2563
      - 2563
      sha256_short12: 1f97b7004762
      bytes: 351
      LF: 1
    value:
      case: W05
      edge: E7
      from: QG
      to: ERR
      source_visited: true
      guard: max_inodes != 0
      guard_operand: 16
      evaluated: true
      branch_value: false
      traversals: 0
      zero_reason: OTHER_BRANCH
      destination_action: NOT_REACHED_VIA_EDGE
      action_source: SH:154-156,185,195,204-205,210
      edge_destination_terminal: null
      case_terminal: ERR
  - location:
      file: facts-and-boundaries.yaml
      lines:
      - 2564
      - 2564
      sha256_short12: 8b61589b296a
      bytes: 383
      LF: 1
    value:
      case: W05
      edge: E8
      from: U
      to: ERR
      source_visited: true
      guard: unconditional
      guard_operand: null
      evaluated: true
      branch_value: true
      traversals: 1
      zero_reason: null
      destination_action:
      - shmem_get_inode
      - inode_s *
      - null
      - directory method
      - int
      - -28
      action_source: SH:154-156,185,195,204-205,210
      edge_destination_terminal: ERR
      case_terminal: ERR
  - location:
      file: facts-and-boundaries.yaml
      lines:
      - 2565
      - 2565
      sha256_short12: cf3cf90ab15b
      bytes: 347
      LF: 1
    value:
      case: W06
      edge: E1
      from: N
      to: I
      source_visited: true
      guard: new_inode != NULL
      guard_operand: null
      evaluated: false
      branch_value: true
      traversals: 0
      zero_reason: OTHER_BRANCH
      destination_action: NOT_REACHED_VIA_EDGE
      action_source: SH:131-153,156;IN:378-395
      edge_destination_terminal: null
      case_terminal: ERR
  - location:
      file: facts-and-boundaries.yaml
      lines:
      - 2566
      - 2566
      sha256_short12: 95443d2bf068
      bytes: 340
      LF: 1
    value:
      case: W06
      edge: E2
      from: N
      to: QG
      source_visited: true
      guard: new_inode != NULL
      guard_operand: null
      evaluated: false
      branch_value: false
      traversals: 1
      zero_reason: null
      destination_action:
      - W06.sb.s_fs_info
      - 0
      action_source: SH:101-104,114-120,154-155
      edge_destination_terminal: null
      case_terminal: ERR
  - location:
      file: facts-and-boundaries.yaml
      lines:
      - 2567
      - 2567
      sha256_short12: 0c7ae86e0f9a
      bytes: 356
      LF: 1
    value:
      case: W06
      edge: E3
      from: I
      to: S
      source_visited: false
      guard: unconditional
      guard_operand: NOT_EVALUATED
      evaluated: NOT_EVALUATED
      branch_value: true
      traversals: 0
      zero_reason: SOURCE_NOT_REACHED
      destination_action: NOT_REACHED_VIA_EDGE
      action_source: SH:189-190
      edge_destination_terminal: null
      case_terminal: ERR
  - location:
      file: facts-and-boundaries.yaml
      lines:
      - 2568
      - 2568
      sha256_short12: cf66e6694f7d
      bytes: 395
      LF: 1
    value:
      case: W06
      edge: E4
      from: S
      to: B
      source_visited: false
      guard: unconditional
      guard_operand: NOT_EVALUATED
      evaluated: NOT_EVALUATED
      branch_value: true
      traversals: 0
      zero_reason: SOURCE_NOT_REACHED
      destination_action: NOT_REACHED_VIA_EDGE
      action_source: SH:192-193;DC:287-297,299-334,351-360;DCH:281-286
      edge_destination_terminal: null
      case_terminal: ERR
  - location:
      file: facts-and-boundaries.yaml
      lines:
      - 2569
      - 2569
      sha256_short12: 3740acaa241e
      bytes: 365
      LF: 1
    value:
      case: W06
      edge: E5
      from: B
      to: OK
      source_visited: false
      guard: unconditional
      guard_operand: NOT_EVALUATED
      evaluated: NOT_EVALUATED
      branch_value: true
      traversals: 0
      zero_reason: SOURCE_NOT_REACHED
      destination_action: NOT_REACHED_VIA_EDGE
      action_source: SH:195,204-205,210
      edge_destination_terminal: null
      case_terminal: ERR
  - location:
      file: facts-and-boundaries.yaml
      lines:
      - 2570
      - 2570
      sha256_short12: 3bc0d69233ed
      bytes: 328
      LF: 1
    value:
      case: W06
      edge: E6
      from: QG
      to: U
      source_visited: true
      guard: max_inodes != 0
      guard_operand: 0
      evaluated: false
      branch_value: true
      traversals: 0
      zero_reason: OTHER_BRANCH
      destination_action: NOT_REACHED_VIA_EDGE
      action_source: SH:116-119
      edge_destination_terminal: null
      case_terminal: ERR
  - location:
      file: facts-and-boundaries.yaml
      lines:
      - 2571
      - 2571
      sha256_short12: b8dbc6cfb41f
      bytes: 385
      LF: 1
    value:
      case: W06
      edge: E7
      from: QG
      to: ERR
      source_visited: true
      guard: max_inodes != 0
      guard_operand: 0
      evaluated: false
      branch_value: false
      traversals: 1
      zero_reason: null
      destination_action:
      - shmem_get_inode
      - inode_s *
      - null
      - directory method
      - int
      - -28
      action_source: SH:154-156,185,195,204-205,210
      edge_destination_terminal: ERR
      case_terminal: ERR
  - location:
      file: facts-and-boundaries.yaml
      lines:
      - 2572
      - 2572
      sha256_short12: 558a1f01cdf1
      bytes: 378
      LF: 1
    value:
      case: W06
      edge: E8
      from: U
      to: ERR
      source_visited: false
      guard: unconditional
      guard_operand: NOT_EVALUATED
      evaluated: NOT_EVALUATED
      branch_value: true
      traversals: 0
      zero_reason: SOURCE_NOT_REACHED
      destination_action: NOT_REACHED_VIA_EDGE
      action_source: SH:154-156,185,195,204-205,210
      edge_destination_terminal: null
      case_terminal: ERR
  B:
  - location:
      file: kernel-tmpfs-inode-creation-paths.dot
      lines:
      - 2538
      - 2538
      sha256_short12: b4968099af2c
      bytes: 395
      LF: 1
    value:
      case: W02
      edge: E1
      from: N
      to: I
      source_visited: true
      guard: new_inode != NULL
      guard_operand: C2
      evaluated: true
      branch_value: true
      traversals: 1
      zero_reason: null
      destination_action:
      - return C2
      - inode_s *
      action_source: SH:131-153,156;IN:378-395
      edge_destination_terminal: null
      case_terminal: OK
  - location:
      file: kernel-tmpfs-inode-creation-paths.dot
      lines:
      - 2545
      - 2545
      sha256_short12: 0f10fe333020
      bytes: 405
      LF: 1
    value:
      case: W02
      edge: E2
      from: N
      to: QG
      source_visited: true
      guard: new_inode != NULL
      guard_operand: C2
      evaluated: true
      branch_value: false
      traversals: 0
      zero_reason: OTHER_BRANCH
      destination_action: NOT_REACHED_VIA_EDGE
      action_source: SH:101-104,114-120,154-155
      edge_destination_terminal: null
      case_terminal: OK
  - location:
      file: kernel-tmpfs-inode-creation-paths.dot
      lines:
      - 2552
      - 2552
      sha256_short12: 27bfb6057390
      bytes: 387
      LF: 1
    value:
      case: W02
      edge: E3
      from: I
      to: S
      source_visited: true
      guard: unconditional
      guard_operand: null
      evaluated: true
      branch_value: true
      traversals: 1
      zero_reason: null
      destination_action:
      - local error=0
      - W02.P.i_size
      - 60
      - 80
      action_source: SH:189-190
      edge_destination_terminal: null
      case_terminal: OK
  - location:
      file: kernel-tmpfs-inode-creation-paths.dot
      lines:
      - 2559
      - 2559
      sha256_short12: c382cc602486
      bytes: 439
      LF: 1
    value:
      case: W02
      edge: E4
      from: S
      to: B
      source_visited: true
      guard: unconditional
      guard_operand: null
      evaluated: true
      branch_value: true
      traversals: 1
      zero_reason: null
      destination_action:
      - d_instantiate
      - W02.d
      - C2
      - dget
      - W02.d
      action_source: SH:192-193;DC:287-297,299-334,351-360;DCH:281-286
      edge_destination_terminal: null
      case_terminal: OK
  - location:
      file: kernel-tmpfs-inode-creation-paths.dot
      lines:
      - 2566
      - 2566
      sha256_short12: a4e2a8eb458f
      bytes: 388
      LF: 1
    value:
      case: W02
      edge: E5
      from: B
      to: OK
      source_visited: true
      guard: unconditional
      guard_operand: null
      evaluated: true
      branch_value: true
      traversals: 1
      zero_reason: null
      destination_action:
      - directory method
      - int
      - 0
      action_source: SH:195,204-205,210
      edge_destination_terminal: OK
      case_terminal: OK
  - location:
      file: kernel-tmpfs-inode-creation-paths.dot
      lines:
      - 2573
      - 2573
      sha256_short12: f41989da9f24
      bytes: 417
      LF: 1
    value:
      case: W02
      edge: E6
      from: QG
      to: U
      source_visited: false
      guard: max_inodes != 0
      guard_operand: NOT_EVALUATED
      evaluated: NOT_EVALUATED
      branch_value: true
      traversals: 0
      zero_reason: SOURCE_NOT_REACHED
      destination_action: NOT_REACHED_VIA_EDGE
      action_source: SH:116-119
      edge_destination_terminal: null
      case_terminal: OK
  - location:
      file: kernel-tmpfs-inode-creation-paths.dot
      lines:
      - 2580
      - 2580
      sha256_short12: 55fe54095112
      bytes: 440
      LF: 1
    value:
      case: W02
      edge: E7
      from: QG
      to: ERR
      source_visited: false
      guard: max_inodes != 0
      guard_operand: NOT_EVALUATED
      evaluated: NOT_EVALUATED
      branch_value: false
      traversals: 0
      zero_reason: SOURCE_NOT_REACHED
      destination_action: NOT_REACHED_VIA_EDGE
      action_source: SH:154-156,185,195,204-205,210
      edge_destination_terminal: null
      case_terminal: OK
  - location:
      file: kernel-tmpfs-inode-creation-paths.dot
      lines:
      - 2587
      - 2587
      sha256_short12: 8b8eed9360f2
      bytes: 436
      LF: 1
    value:
      case: W02
      edge: E8
      from: U
      to: ERR
      source_visited: false
      guard: unconditional
      guard_operand: NOT_EVALUATED
      evaluated: NOT_EVALUATED
      branch_value: true
      traversals: 0
      zero_reason: SOURCE_NOT_REACHED
      destination_action: NOT_REACHED_VIA_EDGE
      action_source: SH:154-156,185,195,204-205,210
      edge_destination_terminal: null
      case_terminal: OK
  - location:
      file: kernel-tmpfs-inode-creation-paths.dot
      lines:
      - 2541
      - 2541
      sha256_short12: f6861e2913af
      bytes: 402
      LF: 1
    value:
      case: W05
      edge: E1
      from: N
      to: I
      source_visited: true
      guard: new_inode != NULL
      guard_operand: null
      evaluated: false
      branch_value: true
      traversals: 0
      zero_reason: OTHER_BRANCH
      destination_action: NOT_REACHED_VIA_EDGE
      action_source: SH:131-153,156;IN:378-395
      edge_destination_terminal: null
      case_terminal: ERR
  - location:
      file: kernel-tmpfs-inode-creation-paths.dot
      lines:
      - 2548
      - 2548
      sha256_short12: ee64807bf3f8
      bytes: 394
      LF: 1
    value:
      case: W05
      edge: E2
      from: N
      to: QG
      source_visited: true
      guard: new_inode != NULL
      guard_operand: null
      evaluated: false
      branch_value: false
      traversals: 1
      zero_reason: null
      destination_action:
      - W05.sb.s_fs_info
      - 16
      action_source: SH:101-104,114-120,154-155
      edge_destination_terminal: null
      case_terminal: ERR
  - location:
      file: kernel-tmpfs-inode-creation-paths.dot
      lines:
      - 2555
      - 2555
      sha256_short12: 8d2632e8fa5e
      bytes: 415
      LF: 1
    value:
      case: W05
      edge: E3
      from: I
      to: S
      source_visited: false
      guard: unconditional
      guard_operand: NOT_EVALUATED
      evaluated: NOT_EVALUATED
      branch_value: true
      traversals: 0
      zero_reason: SOURCE_NOT_REACHED
      destination_action: NOT_REACHED_VIA_EDGE
      action_source: SH:189-190
      edge_destination_terminal: null
      case_terminal: ERR
  - location:
      file: kernel-tmpfs-inode-creation-paths.dot
      lines:
      - 2562
      - 2562
      sha256_short12: e72830526aab
      bytes: 454
      LF: 1
    value:
      case: W05
      edge: E4
      from: S
      to: B
      source_visited: false
      guard: unconditional
      guard_operand: NOT_EVALUATED
      evaluated: NOT_EVALUATED
      branch_value: true
      traversals: 0
      zero_reason: SOURCE_NOT_REACHED
      destination_action: NOT_REACHED_VIA_EDGE
      action_source: SH:192-193;DC:287-297,299-334,351-360;DCH:281-286
      edge_destination_terminal: null
      case_terminal: ERR
  - location:
      file: kernel-tmpfs-inode-creation-paths.dot
      lines:
      - 2569
      - 2569
      sha256_short12: 5663dbd212e3
      bytes: 424
      LF: 1
    value:
      case: W05
      edge: E5
      from: B
      to: OK
      source_visited: false
      guard: unconditional
      guard_operand: NOT_EVALUATED
      evaluated: NOT_EVALUATED
      branch_value: true
      traversals: 0
      zero_reason: SOURCE_NOT_REACHED
      destination_action: NOT_REACHED_VIA_EDGE
      action_source: SH:195,204-205,210
      edge_destination_terminal: null
      case_terminal: ERR
  - location:
      file: kernel-tmpfs-inode-creation-paths.dot
      lines:
      - 2576
      - 2576
      sha256_short12: 482b82498a60
      bytes: 385
      LF: 1
    value:
      case: W05
      edge: E6
      from: QG
      to: U
      source_visited: true
      guard: max_inodes != 0
      guard_operand: 16
      evaluated: true
      branch_value: true
      traversals: 1
      zero_reason: null
      destination_action:
      - W05.sb.s_fs_info.free_inodes
      - 5
      - 6
      action_source: SH:116-119
      edge_destination_terminal: null
      case_terminal: ERR
  - location:
      file: kernel-tmpfs-inode-creation-paths.dot
      lines:
      - 2583
      - 2583
      sha256_short12: d5caa33f9360
      bytes: 406
      LF: 1
    value:
      case: W05
      edge: E7
      from: QG
      to: ERR
      source_visited: true
      guard: max_inodes != 0
      guard_operand: 16
      evaluated: true
      branch_value: false
      traversals: 0
      zero_reason: OTHER_BRANCH
      destination_action: NOT_REACHED_VIA_EDGE
      action_source: SH:154-156,185,195,204-205,210
      edge_destination_terminal: null
      case_terminal: ERR
  - location:
      file: kernel-tmpfs-inode-creation-paths.dot
      lines:
      - 2590
      - 2590
      sha256_short12: f5533aee3388
      bytes: 444
      LF: 1
    value:
      case: W05
      edge: E8
      from: U
      to: ERR
      source_visited: true
      guard: unconditional
      guard_operand: null
      evaluated: true
      branch_value: true
      traversals: 1
      zero_reason: null
      destination_action:
      - shmem_get_inode
      - inode_s *
      - null
      - directory method
      - int
      - -28
      action_source: SH:154-156,185,195,204-205,210
      edge_destination_terminal: ERR
      case_terminal: ERR
  - location:
      file: kernel-tmpfs-inode-creation-paths.dot
      lines:
      - 2542
      - 2542
      sha256_short12: ed8cc2071e67
      bytes: 403
      LF: 1
    value:
      case: W06
      edge: E1
      from: N
      to: I
      source_visited: true
      guard: new_inode != NULL
      guard_operand: null
      evaluated: false
      branch_value: true
      traversals: 0
      zero_reason: OTHER_BRANCH
      destination_action: NOT_REACHED_VIA_EDGE
      action_source: SH:131-153,156;IN:378-395
      edge_destination_terminal: null
      case_terminal: ERR
  - location:
      file: kernel-tmpfs-inode-creation-paths.dot
      lines:
      - 2549
      - 2549
      sha256_short12: 9d7ebe4b8280
      bytes: 394
      LF: 1
    value:
      case: W06
      edge: E2
      from: N
      to: QG
      source_visited: true
      guard: new_inode != NULL
      guard_operand: null
      evaluated: false
      branch_value: false
      traversals: 1
      zero_reason: null
      destination_action:
      - W06.sb.s_fs_info
      - 0
      action_source: SH:101-104,114-120,154-155
      edge_destination_terminal: null
      case_terminal: ERR
  - location:
      file: kernel-tmpfs-inode-creation-paths.dot
      lines:
      - 2556
      - 2556
      sha256_short12: 4d7b1a1587b4
      bytes: 416
      LF: 1
    value:
      case: W06
      edge: E3
      from: I
      to: S
      source_visited: false
      guard: unconditional
      guard_operand: NOT_EVALUATED
      evaluated: NOT_EVALUATED
      branch_value: true
      traversals: 0
      zero_reason: SOURCE_NOT_REACHED
      destination_action: NOT_REACHED_VIA_EDGE
      action_source: SH:189-190
      edge_destination_terminal: null
      case_terminal: ERR
  - location:
      file: kernel-tmpfs-inode-creation-paths.dot
      lines:
      - 2563
      - 2563
      sha256_short12: d90d9aff01df
      bytes: 455
      LF: 1
    value:
      case: W06
      edge: E4
      from: S
      to: B
      source_visited: false
      guard: unconditional
      guard_operand: NOT_EVALUATED
      evaluated: NOT_EVALUATED
      branch_value: true
      traversals: 0
      zero_reason: SOURCE_NOT_REACHED
      destination_action: NOT_REACHED_VIA_EDGE
      action_source: SH:192-193;DC:287-297,299-334,351-360;DCH:281-286
      edge_destination_terminal: null
      case_terminal: ERR
  - location:
      file: kernel-tmpfs-inode-creation-paths.dot
      lines:
      - 2570
      - 2570
      sha256_short12: 298a12dac442
      bytes: 425
      LF: 1
    value:
      case: W06
      edge: E5
      from: B
      to: OK
      source_visited: false
      guard: unconditional
      guard_operand: NOT_EVALUATED
      evaluated: NOT_EVALUATED
      branch_value: true
      traversals: 0
      zero_reason: SOURCE_NOT_REACHED
      destination_action: NOT_REACHED_VIA_EDGE
      action_source: SH:195,204-205,210
      edge_destination_terminal: null
      case_terminal: ERR
  - location:
      file: kernel-tmpfs-inode-creation-paths.dot
      lines:
      - 2577
      - 2577
      sha256_short12: 5fe00df6f64a
      bytes: 384
      LF: 1
    value:
      case: W06
      edge: E6
      from: QG
      to: U
      source_visited: true
      guard: max_inodes != 0
      guard_operand: 0
      evaluated: false
      branch_value: true
      traversals: 0
      zero_reason: OTHER_BRANCH
      destination_action: NOT_REACHED_VIA_EDGE
      action_source: SH:116-119
      edge_destination_terminal: null
      case_terminal: ERR
  - location:
      file: kernel-tmpfs-inode-creation-paths.dot
      lines:
      - 2584
      - 2584
      sha256_short12: 05ad4e2b12d3
      bytes: 447
      LF: 1
    value:
      case: W06
      edge: E7
      from: QG
      to: ERR
      source_visited: true
      guard: max_inodes != 0
      guard_operand: 0
      evaluated: false
      branch_value: false
      traversals: 1
      zero_reason: null
      destination_action:
      - shmem_get_inode
      - inode_s *
      - null
      - directory method
      - int
      - -28
      action_source: SH:154-156,185,195,204-205,210
      edge_destination_terminal: ERR
      case_terminal: ERR
  - location:
      file: kernel-tmpfs-inode-creation-paths.dot
      lines:
      - 2591
      - 2591
      sha256_short12: b329f00c9693
      bytes: 438
      LF: 1
    value:
      case: W06
      edge: E8
      from: U
      to: ERR
      source_visited: false
      guard: unconditional
      guard_operand: NOT_EVALUATED
      evaluated: NOT_EVALUATED
      branch_value: true
      traversals: 0
      zero_reason: SOURCE_NOT_REACHED
      destination_action: NOT_REACHED_VIA_EDGE
      action_source: SH:154-156,185,195,204-205,210
      edge_destination_terminal: null
      case_terminal: ERR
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
per_route_totals:
  A: &id001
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
  B: *id001
quote_windows:
  V1:
    id: V1
    symbol: shmem_get_inode
    path: mykernel/fs/vfs/shmem.c
    source_window: *id002
    definition: *id003
    TAB: 8
    source_blob_short12: 20c907c2f8d7
  V2:
    id: V2
    symbol: init_special_inode
    path: mykernel/fs/vfs/inode.c
    source_window: *id004
    definition: *id005
    TAB: 6
    source_blob_short12: a8dd59c50412
  V3:
    id: V3
    symbol: shmem_free_inode
    path: mykernel/fs/vfs/shmem.c
    source_window: *id006
    definition: *id007
    TAB: 5
    source_blob_short12: 20c907c2f8d7
  V4:
    id: V4
    symbol: shmem_mknod
    path: mykernel/fs/vfs/shmem.c
    source_window: *id008
    definition: *id009
    TAB: 10
    source_blob_short12: 20c907c2f8d7
  V5:
    id: V5
    symbol: shmem_mkdir
    path: mykernel/fs/vfs/shmem.c
    source_window: *id010
    definition: *id011
    TAB: 3
    source_blob_short12: 20c907c2f8d7
  V6:
    id: V6
    symbol: shmem_create
    path: mykernel/fs/vfs/shmem.c
    source_window: *id012
    definition: *id013
    TAB: 1
    source_blob_short12: 20c907c2f8d7
historical_quote_recheck:
- legacy_window: V1
  symbol: init_pseudo
  source_path: mykernel/fs/vfs/libfs.c
  source_window: *id014
  definition: *id015
  old_tag_and_window: *id016
  TAB: 10
  new_P6_contribution: 0
- legacy_window: V2
  symbol: bd_init_fs_context
  source_path: mykernel/block/bdev.c
  source_window: *id017
  definition: *id018
  old_tag_and_window: *id019
  TAB: 6
  new_P6_contribution: 0
- legacy_window: V3
  symbol: pseudo_fs_fill_super
  source_path: mykernel/fs/vfs/libfs.c
  source_window: *id020
  definition: *id021
  old_tag_and_window: *id022
  TAB: 5
  new_P6_contribution: 0
- legacy_window: V4
  symbol: shmem_fill_super
  source_path: mykernel/fs/vfs/shmem.c
  source_window: *id023
  definition: *id024
  old_tag_and_window: *id025
  TAB: 4
  new_P6_contribution: 0
- legacy_window: V5
  symbol: simple_statfs
  source_path: mykernel/fs/vfs/libfs.c
  source_window: *id026
  definition: *id027
  old_tag_and_window: *id028
  TAB: 4
  new_P6_contribution: 0
- legacy_window: V6
  symbol: shmem_statfs
  source_path: mykernel/fs/vfs/shmem.c
  source_window: *id029
  definition: *id030
  old_tag_and_window: *id031
  TAB: 8
  new_P6_contribution: 0
historical_P6_as_written: 6/6/0
current_P6: 6/6/0
branch_canaries:
  time:
    ref: refs/remotes/origin/time
    commit_short12: a039d9803ade
    tree_short12: fa8d26ffa2cf
    canaries:
      TC1:
        raw_line_without_final_lf: "\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\"
        source: *id032
        time_line_present: true
        same_blob_as_time: true
      TC2:
        raw_line_without_final_lf: "\tthis_cpu = smp_processor_id();"
        source: *id033
        time_line_present: true
        same_blob_as_time: true
  direct_master:
    ref: refs/remotes/origin/master
    commit_short12: 265f8a5a04cd
    tree_short12: 6573fbc8756d
    canaries:
      MC1:
        raw_line_without_final_lf: "\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\"
        source: *id034
        time_line_present: true
        same_blob_as_time: true
      MC2:
        raw_line_without_final_lf: "\tthis_cpu = smp_processor_id();"
        source: *id035
        time_line_present: true
        same_blob_as_time: true
  historical_master:
    ref: refs/heads/master
    commit_short12: e8e60cd19540
    tree_short12: 80e16693f6cf
    canaries:
      HC1:
        raw_line_without_final_lf: "\t-m64 -mcmodel=large -fPIE \\"
        source: *id036
        time_line_present: false
        same_blob_as_time: false
      HC2:
        raw_line_without_final_lf: "\tthis_cpu = raw_smp_processor_id();"
        source: *id037
        time_line_present: false
        same_blob_as_time: false
same_release_objects:
  lead_207_release:
    AD207:
      path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-SUPERBLOCK-STATFS-207-review.md
      git: *id038
      active:
        receipt: snapshots/window-206-210/round-207/after-lead/objects/active-0.json
        receipt_sha256_short12: f4be0da22f90
        receipt_bytes: 54127
        receipt_LF: 18
        decoded_blob_short12: 3056d3feb7d0
        decoded_sha256_short12: cee02cbdfbc7
        decoded_bytes: 38266
        decoded_LF: 408
      fixed:
        receipt: snapshots/window-206-210/round-207/after-lead/objects/fixed-0.json
        receipt_sha256_short12: d12517e7f075
        receipt_bytes: 54227
        receipt_LF: 18
        decoded_blob_short12: 3056d3feb7d0
        decoded_sha256_short12: cee02cbdfbc7
        decoded_bytes: 38266
        decoded_LF: 408
      blob:
        receipt: snapshots/window-206-210/round-207/after-lead/objects/blob-0.json
        receipt_sha256_short12: 8cd982e11498
        receipt_bytes: 53041
        receipt_LF: 8
        decoded_blob_short12: 3056d3feb7d0
        decoded_sha256_short12: cee02cbdfbc7
        decoded_bytes: 38266
        decoded_LF: 408
    K207:
      path: agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-19-superblock-statfs207-reviewed-tmpfs-inode-creation208.md
      git: *id039
      active:
        receipt: snapshots/window-206-210/round-207/after-lead/objects/active-1.json
        receipt_sha256_short12: a8b601ab90a3
        receipt_bytes: 15042
        receipt_LF: 18
        decoded_blob_short12: a3b1fa9e4e8a
        decoded_sha256_short12: f248101d1260
        decoded_bytes: 9762
        decoded_LF: 159
      fixed:
        receipt: snapshots/window-206-210/round-207/after-lead/objects/fixed-1.json
        receipt_sha256_short12: 4e5ecbb5c216
        receipt_bytes: 15142
        receipt_LF: 18
        decoded_blob_short12: a3b1fa9e4e8a
        decoded_sha256_short12: f248101d1260
        decoded_bytes: 9762
        decoded_LF: 159
      blob:
        receipt: snapshots/window-206-210/round-207/after-lead/objects/blob-1.json
        receipt_sha256_short12: c59233f018a1
        receipt_bytes: 13764
        receipt_LF: 8
        decoded_blob_short12: a3b1fa9e4e8a
        decoded_sha256_short12: f248101d1260
        decoded_bytes: 9762
        decoded_LF: 159
    C278:
      path: agent-workspace/lead/MYOS2-LEAD-002/278-kernel-tmpfs-inode-creation-contract.md
      git: *id040
      active:
        receipt: snapshots/window-206-210/round-207/after-lead/objects/active-2.json
        receipt_sha256_short12: f616655c8089
        receipt_bytes: 85045
        receipt_LF: 18
        decoded_blob_short12: 8d11722107db
        decoded_sha256_short12: 3713126bfad7
        decoded_bytes: 60743
        decoded_LF: 496
      fixed:
        receipt: snapshots/window-206-210/round-207/after-lead/objects/fixed-2.json
        receipt_sha256_short12: 5b6904a71861
        receipt_bytes: 85145
        receipt_LF: 18
        decoded_blob_short12: 8d11722107db
        decoded_sha256_short12: 3713126bfad7
        decoded_bytes: 60743
        decoded_LF: 496
      blob:
        receipt: snapshots/window-206-210/round-207/after-lead/objects/blob-2.json
        receipt_sha256_short12: 32a1d84aadac
        receipt_bytes: 84007
        receipt_LF: 8
        decoded_blob_short12: 8d11722107db
        decoded_sha256_short12: 3713126bfad7
        decoded_bytes: 60743
        decoded_LF: 496
  exec_207_release:
    M207:
      path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/MANIFEST.md
      git: *id041
      active:
        receipt: snapshots/window-206-210/round-207/after-exec/objects/active-0.json
        receipt_sha256_short12: 6024826a4936
        receipt_bytes: 39030
        receipt_LF: 18
        decoded_blob_short12: 50728ad49669
        decoded_sha256_short12: c92b0385e43d
        decoded_bytes: 27281
        decoded_LF: 1046
      fixed:
        receipt: snapshots/window-206-210/round-207/after-exec/objects/fixed-0.json
        receipt_sha256_short12: e3c99c4b3093
        receipt_bytes: 39095
        receipt_LF: 18
        decoded_blob_short12: 50728ad49669
        decoded_sha256_short12: c92b0385e43d
        decoded_bytes: 27281
        decoded_LF: 1046
      blob:
        receipt: snapshots/window-206-210/round-207/after-exec/objects/blob-0.json
        receipt_sha256_short12: 25a2242ea9a5
        receipt_bytes: 37905
        receipt_LF: 8
        decoded_blob_short12: 50728ad49669
        decoded_sha256_short12: c92b0385e43d
        decoded_bytes: 27281
        decoded_LF: 1046
    T207:
      path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/kernel-superblock-statfs.md
      git: *id042
      active:
        receipt: snapshots/window-206-210/round-207/after-exec/objects/active-1.json
        receipt_sha256_short12: 07bd8e01dc05
        receipt_bytes: 70940
        receipt_LF: 18
        decoded_blob_short12: 2ce5090fcf1f
        decoded_sha256_short12: 64758fe8a4bd
        decoded_bytes: 50359
        decoded_LF: 2080
      fixed:
        receipt: snapshots/window-206-210/round-207/after-exec/objects/fixed-1.json
        receipt_sha256_short12: f6325a03edf9
        receipt_bytes: 71005
        receipt_LF: 18
        decoded_blob_short12: 2ce5090fcf1f
        decoded_sha256_short12: 64758fe8a4bd
        decoded_bytes: 50359
        decoded_LF: 2080
      blob:
        receipt: snapshots/window-206-210/round-207/after-exec/objects/blob-1.json
        receipt_sha256_short12: 6c81d96efc56
        receipt_bytes: 69703
        receipt_LF: 8
        decoded_blob_short12: 2ce5090fcf1f
        decoded_sha256_short12: 64758fe8a4bd
        decoded_bytes: 50359
        decoded_LF: 2080
    A207:
      path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/facts-and-boundaries.yaml
      git: *id043
      active:
        receipt: snapshots/window-206-210/round-207/after-exec/objects/active-2.json
        receipt_sha256_short12: c9f7bdb18ea3
        receipt_bytes: 314409
        receipt_LF: 18
        decoded_blob_short12: f06b2acff7a7
        decoded_sha256_short12: 2ab537cf8d17
        decoded_bytes: 227081
        decoded_LF: 2452
      fixed:
        receipt: snapshots/window-206-210/round-207/after-exec/objects/fixed-2.json
        receipt_sha256_short12: d9950f55ce92
        receipt_bytes: 314474
        receipt_LF: 18
        decoded_blob_short12: f06b2acff7a7
        decoded_sha256_short12: 2ab537cf8d17
        decoded_bytes: 227081
        decoded_LF: 2452
      blob:
        receipt: snapshots/window-206-210/round-207/after-exec/objects/blob-2.json
        receipt_sha256_short12: df7995dc818f
        receipt_bytes: 313186
        receipt_LF: 8
        decoded_blob_short12: f06b2acff7a7
        decoded_sha256_short12: 2ab537cf8d17
        decoded_bytes: 227081
        decoded_LF: 2452
    B207:
      path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/kernel-superblock-statfs-paths.dot
      git: *id044
      active:
        receipt: snapshots/window-206-210/round-207/after-exec/objects/active-3.json
        receipt_sha256_short12: 4690a2b07eb7
        receipt_bytes: 327194
        receipt_LF: 18
        decoded_blob_short12: 6cfcfdb6a9ce
        decoded_sha256_short12: bdfa5e6214b2
        decoded_bytes: 236315
        decoded_LF: 2435
      fixed:
        receipt: snapshots/window-206-210/round-207/after-exec/objects/fixed-3.json
        receipt_sha256_short12: 23ba69abde2c
        receipt_bytes: 327259
        receipt_LF: 18
        decoded_blob_short12: 6cfcfdb6a9ce
        decoded_sha256_short12: bdfa5e6214b2
        decoded_bytes: 236315
        decoded_LF: 2435
      blob:
        receipt: snapshots/window-206-210/round-207/after-exec/objects/blob-3.json
        receipt_sha256_short12: 80a207eacc5d
        receipt_bytes: 325908
        receipt_LF: 8
        decoded_blob_short12: 6cfcfdb6a9ce
        decoded_sha256_short12: bdfa5e6214b2
        decoded_bytes: 236315
        decoded_LF: 2435
    D207:
      path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/deferred-findings.yaml
      git: *id045
      active:
        receipt: snapshots/window-206-210/round-207/after-exec/objects/active-4.json
        receipt_sha256_short12: 24bb45394e43
        receipt_bytes: 811682
        receipt_LF: 18
        decoded_blob_short12: 52d13a9cc2a1
        decoded_sha256_short12: 1e38ed4e0226
        decoded_bytes: 588021
        decoded_LF: 1328
      fixed:
        receipt: snapshots/window-206-210/round-207/after-exec/objects/fixed-4.json
        receipt_sha256_short12: dd469c7d5fe6
        receipt_bytes: 811747
        receipt_LF: 18
        decoded_blob_short12: 52d13a9cc2a1
        decoded_sha256_short12: 1e38ed4e0226
        decoded_bytes: 588021
        decoded_LF: 1328
      blob:
        receipt: snapshots/window-206-210/round-207/after-exec/objects/blob-4.json
        receipt_sha256_short12: e83ee8a9e425
        receipt_bytes: 810480
        receipt_LF: 8
        decoded_blob_short12: 52d13a9cc2a1
        decoded_sha256_short12: 1e38ed4e0226
        decoded_bytes: 588021
        decoded_LF: 1328
    E207:
      path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/evidence.md
      git: *id046
      active:
        receipt: snapshots/window-206-210/round-207/after-exec/objects/active-5.json
        receipt_sha256_short12: 9d4e106fc872
        receipt_bytes: 62082
        receipt_LF: 18
        decoded_blob_short12: 1aecb722bba6
        decoded_sha256_short12: 1095eef85560
        decoded_bytes: 44013
        decoded_LF: 1478
      fixed:
        receipt: snapshots/window-206-210/round-207/after-exec/objects/fixed-5.json
        receipt_sha256_short12: c630eeadca01
        receipt_bytes: 62147
        receipt_LF: 18
        decoded_blob_short12: 1aecb722bba6
        decoded_sha256_short12: 1095eef85560
        decoded_bytes: 44013
        decoded_LF: 1478
      blob:
        receipt: snapshots/window-206-210/round-207/after-exec/objects/blob-5.json
        receipt_sha256_short12: af266955d137
        receipt_bytes: 60957
        receipt_LF: 8
        decoded_blob_short12: 1aecb722bba6
        decoded_sha256_short12: 1095eef85560
        decoded_bytes: 44013
        decoded_LF: 1478
  lead_206_release:
    AD206:
      path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FS-TYPE-REGISTRY-206-review.md
      git: *id047
      active:
        receipt: snapshots/window-206-210/round-206/after-lead/objects/active-0.json
        receipt_sha256_short12: 81d646bc6ec3
        receipt_bytes: 61064
        receipt_LF: 18
        decoded_blob_short12: ae0f02fc76c5
        decoded_sha256_short12: 5e1498cbae0d
        decoded_bytes: 43306
        decoded_LF: 468
      fixed:
        receipt: snapshots/window-206-210/round-206/after-lead/objects/fixed-0.json
        receipt_sha256_short12: 32317c075afd
        receipt_bytes: 61164
        receipt_LF: 18
        decoded_blob_short12: ae0f02fc76c5
        decoded_sha256_short12: 5e1498cbae0d
        decoded_bytes: 43306
        decoded_LF: 468
      blob:
        receipt: snapshots/window-206-210/round-206/after-lead/objects/blob-0.json
        receipt_sha256_short12: 7ddd5ace9698
        receipt_bytes: 59985
        receipt_LF: 8
        decoded_blob_short12: ae0f02fc76c5
        decoded_sha256_short12: 5e1498cbae0d
        decoded_bytes: 43306
        decoded_LF: 468
    K206:
      path: agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-19-fs-type-registry206-reviewed-superblock-statfs207.md
      git:
        path: agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-19-fs-type-registry206-reviewed-superblock-statfs207.md
        commit_short12: 70b7e93051d2
        blob_short12: ddea29f27f3f
        sha256_short12: cbceca193066
        bytes: 9181
        LF: 154
        physical_lines: 154
        channel: 固定 Git Blob
      active:
        receipt: snapshots/window-206-210/round-206/after-lead/objects/active-1.json
        receipt_sha256_short12: ffe90ee3a4ff
        receipt_bytes: 14218
        receipt_LF: 18
        decoded_blob_short12: ddea29f27f3f
        decoded_sha256_short12: cbceca193066
        decoded_bytes: 9181
        decoded_LF: 154
      fixed:
        receipt: snapshots/window-206-210/round-206/after-lead/objects/fixed-1.json
        receipt_sha256_short12: 045b35be3b33
        receipt_bytes: 14318
        receipt_LF: 18
        decoded_blob_short12: ddea29f27f3f
        decoded_sha256_short12: cbceca193066
        decoded_bytes: 9181
        decoded_LF: 154
      blob:
        receipt: snapshots/window-206-210/round-206/after-lead/objects/blob-1.json
        receipt_sha256_short12: ad591276c910
        receipt_bytes: 12968
        receipt_LF: 8
        decoded_blob_short12: ddea29f27f3f
        decoded_sha256_short12: cbceca193066
        decoded_bytes: 9181
        decoded_LF: 154
    C277:
      path: agent-workspace/lead/MYOS2-LEAD-002/277-kernel-superblock-statfs-contract.md
      git: *id048
      active:
        receipt: snapshots/window-206-210/round-206/after-lead/objects/active-2.json
        receipt_sha256_short12: 66fb7b845255
        receipt_bytes: 62904
        receipt_LF: 18
        decoded_blob_short12: b83b372700b6
        decoded_sha256_short12: 01d073fd97c1
        decoded_bytes: 44688
        decoded_LF: 514
      fixed:
        receipt: snapshots/window-206-210/round-206/after-lead/objects/fixed-2.json
        receipt_sha256_short12: 84eca5a81749
        receipt_bytes: 63004
        receipt_LF: 18
        decoded_blob_short12: b83b372700b6
        decoded_sha256_short12: 01d073fd97c1
        decoded_bytes: 44688
        decoded_LF: 514
      blob:
        receipt: snapshots/window-206-210/round-206/after-lead/objects/blob-2.json
        receipt_sha256_short12: f77abfa7e3f1
        receipt_bytes: 61887
        receipt_LF: 8
        decoded_blob_short12: b83b372700b6
        decoded_sha256_short12: 01d073fd97c1
        decoded_bytes: 44688
        decoded_LF: 514
adoption_history:
  design_snapshot_expected_sha256_short12: 477494dafb96
  actual_whole_record: *id049
  actual_mainline_verdict: *id050
I207_embedding:
  old_original: *id051
  actual_publication: *id052
  occurrences: 1
  offset: 86
  byte_equal: true
correction_basis:
  R207-01:
    qualified_id: CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-01
    status: OPEN_AWAITING_INDEPENDENT_REVIEW
    author_closed: false
    adopted_207_by: MYOS2-A-X16
    I207_original_finding: *id053
    AD207_outer_finding: *id054
    I207_original_gate: *id055
    AD207_outer_gate: *id056
    I207_opened: *id057
    AD207_outer_opened: *id058
  R207-02:
    qualified_id: CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-02
    status: OPEN_AWAITING_INDEPENDENT_REVIEW
    author_closed: false
    adopted_207_by: MYOS2-A-X16
    I207_original_finding: *id059
    AD207_outer_finding: *id060
    I207_original_gate: *id061
    AD207_outer_gate: *id062
    I207_opened: *id063
    AD207_outer_opened: *id064
  R207-03:
    qualified_id: CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-03
    status: OPEN_AWAITING_INDEPENDENT_REVIEW
    author_closed: false
    adopted_207_by: MYOS2-A-X16
    I207_original_finding: *id065
    AD207_outer_finding: *id066
    I207_original_gate: *id067
    AD207_outer_gate: *id068
    I207_opened: *id069
    AD207_outer_opened: *id070
R207_01_actual_consumption:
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
R207_02_propagation:
  M207:
    search_range:
    - 1
    - 1046
    search_rule: 题设有效 inode 的原 mode|\b16768\b|040600|i_mode|NO_CALLBACK
    mode_or_F03_hits: []
    old_literal_before_hits: 0
    specific_use:
    - *id071
    conclusion: 汇总消费报告器的目标槽，保留原 G00/P6 和旧协议治理。未直接陈述 F01–F03 的 changed。
  T207:
    search_range:
    - 1
    - 2080
    search_rule: 题设有效 inode 的原 mode|\b16768\b|040600|i_mode|NO_CALLBACK
    mode_or_F03_hits:
    - 676
    - 1252
    - 2007
    - 2015
    old_literal_before_hits: 0
    specific_use:
    - *id072
    - *id073
    - *id074
    conclusion: 正文给根写后模式与三案直接写数。案脚链接 A/B 原记录，受影响的是链接中原模式 changed。
  A207:
    search_range:
    - 1
    - 2452
    search_rule: 题设有效 inode 的原 mode|\b16768\b|040600|i_mode|NO_CALLBACK
    mode_or_F03_hits:
    - 648
    - 1224
    - 2017
    - 2222
    - 2377
    - 2378
    - 2379
    old_literal_before_hits: 3
    specific_use:
    - *id075
    conclusion: F01–F03 各一项错误的无条件 changed。原 before/after、目标、类型和直接写维持。
  B207:
    search_range:
    - 1
    - 2435
    search_rule: 题设有效 inode 的原 mode|\b16768\b|040600|i_mode|NO_CALLBACK
    mode_or_F03_hits:
    - 648
    - 1224
    - 2020
    - 2344
    - 2345
    - 2346
    old_literal_before_hits: 3
    specific_use:
    - *id076
    conclusion: F01–F03 各一项错误的无条件 changed。原 before/after、目标、类型和直接写维持。
  D207:
    search_range:
    - 1
    - 1328
    search_rule: 题设有效 inode 的原 mode|\b16768\b|040600|i_mode|NO_CALLBACK
    mode_or_F03_hits:
    - 877
    old_literal_before_hits: 0
    specific_use:
    - *id077
    conclusion: 历史 U 项和 F03 的见证保留表资格，值域止于原待证范围。
  E207:
    search_range:
    - 1
    - 1478
    search_rule: 题设有效 inode 的原 mode|\b16768\b|040600|i_mode|NO_CALLBACK
    mode_or_F03_hits:
    - 1429
    old_literal_before_hits: 0
    specific_use:
    - *id078
    conclusion: F01–F03 取直接写数、返回和资格并引用 A/B 原行。汇总量取直接写数。
R207_02_original_denominators:
  A:
    F_direct_by_case:
      F01: 14
      F02: 14
      F03: 16
      F04: 13
      F05: 9
      F06: 3
      F07: 12
    F_direct: 81
    F02_fixture: 2
    report_steps: 15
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
    other_buffers_retained: 144
  B:
    F_direct_by_case:
      F01: 14
      F02: 14
      F03: 16
      F04: 13
      F05: 9
      F06: 3
      F07: 12
    F_direct: 81
    F02_fixture: 2
    report_steps: 15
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
    other_buffers_retained: 144
R207_03_protocol:
  P3:
    original: *id079
    meaning: 协议先连接器、后 raw URL，两个都失败才停。目录只经 tree 浏览。read_channel 必填，源码要求时记分支原句。
    207_read_channel: mixed
    207_read_channel_detail: 固定 Git 对象、本人首次 G00 与同轮保存的 API 回读、本席分段原文
    207_as_written: *id080
    207_old_index_gap: *id081
    207_canary_source: *id082
    observed_channel_scope: 207 作者申报固定 Git、首次 G00 与保存的 API，未报告实际改用 raw URL。历史 time/master 可由金丝雀区分，实时 direct 与 time 同 Blob。
  P4:
    original: *id083
    old_value: 原文件行数、物理行端点、含行尾摘要和字节长度逐条匹配。
    old_field_path: /P1_to_P13/P4
    old_source: *id084
    config_sources:
    - *id085
    - *id086
    - *id087
    policy: 对不存在、未调用、可裁剪、未启用这类断言先打开 options_flags.cmake，按 P2 引相关原行，限制在所读快照。
    applicability:
      conditional_aggregate: 静态初始化的缺省空指针及 bdev_sops.statfs 资格分别由类型、初始化器和未指定成员的规则支持。
      unreached_fixture_branch: 按 F01–F07 入参推得未达分支，限所列函数、对象及给定路径。
      global_negative: 逐件检索并审读配置、构建和负向措辞。活动构建的全局否定在 207 的直接模型主张之外。
      config_citation: 第 28 条将 CMake 选项文本列作普通定位引用。依赖配置的全局否定须补协议所需证据，证据不足则收束到固定文本可证范围。
    searches:
      M207:
        full_search_range:
        - 1
        - 1046
        query: 不存在|没有启用|未启用|未被调用|未调用|死代码|可裁剪|全局否定|实际构建|配置
        mention_line_numbers: []
      T207:
        full_search_range:
        - 1
        - 2080
        query: 不存在|没有启用|未启用|未被调用|未调用|死代码|可裁剪|全局否定|实际构建|配置
        mention_line_numbers:
        - 2080
      A207:
        full_search_range:
        - 1
        - 2452
        query: 不存在|没有启用|未启用|未被调用|未调用|死代码|可裁剪|全局否定|实际构建|配置
        mention_line_numbers:
        - 2223
      B207:
        full_search_range:
        - 1
        - 2435
        query: 不存在|没有启用|未启用|未被调用|未调用|死代码|可裁剪|全局否定|实际构建|配置
        mention_line_numbers: []
      D207:
        full_search_range:
        - 1
        - 1328
        query: 不存在|没有启用|未启用|未被调用|未调用|死代码|可裁剪|全局否定|实际构建|配置
        mention_line_numbers:
        - 827
        - 835
        - 839
        - 840
        - 842
        - 844
        - 845
        - 847
        - 848
        - 850
        - 853
        - 855
        - 857
        - 859
        - 861
        - 862
        - 863
        - 865
        - 874
      E207:
        full_search_range:
        - 1
        - 1478
        query: 不存在|没有启用|未启用|未被调用|未调用|死代码|可裁剪|全局否定|实际构建|配置
        mention_line_numbers: []
    old_P9_4_preserved: *id088
    old_P2_original_counts:
      verified_claims: 6
      quotes_reconfirmed: 6
      downgraded_to_inferred: 0
  P5:
    original: *id089
    old_source: *id090
    old_summary: 正文只消费固定仓内来源和现场业务回执，外部技术结论数为零。
    applicability: 207 技术内容取固定仓内源码及窗口记录。同仓 GitHub 取件网址属于出处导航，外部技术结论计 0。
---

# 固定取证、补正与成品回算

同批当前窗口以三个发表对象和首次 G00 为准。固定 Git 原字节与保存的活动 Contents、固定 Contents、API Blob 全部实比。I207 与留存独审原件逐字相同，外层 L87–408 唯一一次，原行加 86 得实际发表行。[C278](https://github.com/08822407d/MyOS2/blob/f29e226b2445/agent-workspace/lead/MYOS2-LEAD-002/278-kernel-tmpfs-inode-creation-contract.md#L469-L475) [AD207](https://github.com/08822407d/MyOS2/blob/f29e226b2445/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-SUPERBLOCK-STATFS-207-review.md#L85-L87) [K207](https://github.com/08822407d/MyOS2/blob/f29e226b2445/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-19-superblock-statfs207-reviewed-tmpfs-inode-creation208.md#L80-L98) [AD206](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FS-TYPE-REGISTRY-206-review.md#L403-L404)

## 208 的六个定义体短窗

<a id="v1"></a>

### V1 · shmem_get_inode

定义 L122–157，窗口 L133–136，含原行尾短摘要 `1073a225024e`。字节/LF/TAB 为 141/4/8。从容器首址清前缀，再写 seals 和掩码 flags。 [SH](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/shmem.c#L133-L136)

[VERIFIED mykernel/fs/vfs/shmem.c::shmem_get_inode]
```c
		info = SHMEM_I(inode);
		memset(info, 0, (char *)inode - (char *)info);
		info->seals = F_SEAL_SEAL;
		info->flags = flags & VM_NORESERVE;
```

<a id="v2"></a>

### V2 · init_special_inode

定义 L378–395，窗口 L380–383，含原行尾短摘要 `dd32c0b3f0f3`。字节/LF/TAB 为 101/4/6。特殊 inode 的模式再写和字符设备表、rdev。 [IN](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/inode.c#L380-L383)

[VERIFIED mykernel/fs/vfs/inode.c::init_special_inode]
```c
	inode->i_mode = mode;
	if (S_ISCHR(mode)) {
		inode->i_fop = &def_chr_fops;
		inode->i_rdev = rdev;
```

<a id="v3"></a>

### V3 · shmem_free_inode

定义 L114–120，窗口 L116–119，含原行尾短摘要 `7e82b340d681`。字节/LF/TAB 为 96/4/5。仅在 max_inodes 非零时递增 free_inodes。 [SH](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/shmem.c#L116-L119)

[VERIFIED mykernel/fs/vfs/shmem.c::shmem_free_inode]
```c
	shmem_sb_info_s *sbinfo = SHMEM_SB(sb);
	if (sbinfo->max_inodes) {
		sbinfo->free_inodes++;
	}
```

<a id="v4"></a>

### V4 · shmem_mknod

定义 L181–199，窗口 L189–193，含原行尾短摘要 `71fea1995a1d`。字节/LF/TAB 为 193/5/10。成功分支的 error、父大小、实例化和 dget 顺序。 [SH](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/shmem.c#L189-L193)

[VERIFIED mykernel/fs/vfs/shmem.c::shmem_mknod]
```c
		error = 0;
		dir->i_size += BOGO_DIRENT_SIZE;
		// dir->i_ctime = dir->i_mtime = current_time(dir);
		d_instantiate(dentry, inode);
		dget(dentry); /* Extra count - pin the dentry in core */
```

<a id="v5"></a>

### V5 · shmem_mkdir

定义 L201–206，窗口 L203–205，含原行尾短摘要 `019c45097be1`。字节/LF/TAB 为 81/3/3。目录包装的 OR、设备号和返回。 [SH](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/shmem.c#L203-L205)

[VERIFIED mykernel/fs/vfs/shmem.c::shmem_mkdir]
```c
	int error;
	error = shmem_mknod(dir, dentry, mode | S_IFDIR, 0);
	return error;
```

<a id="v6"></a>

### V6 · shmem_create

定义 L208–211，窗口 L210–210，含原行尾短摘要 `cfb9269a4f71`。字节/LF/TAB 为 53/1/1。普通文件包装的 OR、设备号和直接返回。 [SH](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/shmem.c#L210)

[VERIFIED mykernel/fs/vfs/shmem.c::shmem_create]
```c
	return shmem_mknod(dir, dentry, mode | S_IFREG, 0);
```

## 207 的六个原窗口

| 207 原窗 | 源符号 | 定义行 | 取数行 | 含行尾短摘要 | 字节 / LF / TAB |
|---|---|---|---|---|---|
| V1 | init_pseudo | 88–101 | [94–98](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/libfs.c#L94-L98) | 8a2db1613a38 | 132 / 5 / 10 |
| V2 | bd_init_fs_context | 84–91 | [85–89](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/bdev.c#L85-L89) | 8dca963d34af | 141 / 5 / 6 |
| V3 | pseudo_fs_fill_super | 40–67 | [45–49](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/libfs.c#L45-L49) | dd14f76f78cf | 177 / 5 / 5 |
| V4 | shmem_fill_super | 278–307 | [291–294](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/shmem.c#L291-L294) | c82d596d4cb7 | 118 / 4 / 4 |
| V5 | simple_statfs | 28–34 | [30–33](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/libfs.c#L30-L33) | 4e918b99bfd0 | 104 / 4 / 4 |
| V6 | shmem_statfs | 159–176 | [167–171](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/shmem.c#L167-L171) | 13de5ad1c276 | 143 / 5 / 8 |


重取 207 六个标签与围栏原字节，比对真实定义体与切片，复得旧 6/6/0。本表给原引文指针，208 的 P6 只计上节六窗。

## 三套分支金丝雀

| 分支 | 完整 ref | 提交/树 | 选项原码及 Blob | panic 原码及 Blob | time 原行命中 |
|---|---|---|---|---|---|
| time | refs/remotes/origin/time | a039d9803ade / fa8d26ffa2cf | `-m64 -mcmodel=kernel -fno-pie -fno-pic \` [6019436417ad](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L41) | `this_cpu = smp_processor_id();` [2e9d5b195559](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/debug/panic.c#L79) | 两处均是 |
| direct_master | refs/remotes/origin/master | 265f8a5a04cd / 6573fbc8756d | `-m64 -mcmodel=kernel -fno-pie -fno-pic \` [6019436417ad](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/scripts/options_flags.cmake#L41) | `this_cpu = smp_processor_id();` [2e9d5b195559](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/debug/panic.c#L79) | 两处均是 |
| historical_master | refs/heads/master | e8e60cd19540 / 80e16693f6cf | `-m64 -mcmodel=large -fPIE \` [69f129d529fe](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/scripts/options_flags.cmake#L40) | `this_cpu = raw_smp_processor_id();` [a66882bf491d](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/debug/panic.c#L79) | 两处均否 |


历史 master 两处原行与 time 相异。实时 direct master 与 time 两处同 Blob，分支身份以完整 ref、提交及树各自核对。头部保留原始 TAB 和最终 LF 摘要。

## A 图冻结及 24 个实际抽样格

179735 字节，2582 LF，Blob `0abf34b47c96`，SHA-256 短 12 `6513b98f1524`。 节点 [A](facts-and-boundaries.yaml#L2507-L2514)，逐案路径和终点 [A](facts-and-boundaries.yaml#L2575-L2580)，合计 [A](facts-and-boundaries.yaml#L2581)，样本合计 [A](facts-and-boundaries.yaml#L2582)。

| 案 | 边 | 起→止 | 源已访 | 原操作数 | 真假 | 穿越 | 零因 | 终点 | 成品原行 | 局部字节短摘要 |
|---|---|---|---|---|---|---|---|---|---|---|
| W02 | E1 | N→I | True | C2 | True | 1 | NULL | OK | [A](facts-and-boundaries.yaml#L2533) | 3fcdb25a5478 |
| W02 | E2 | N→QG | True | C2 | True | 0 | OTHER_BRANCH | OK | [A](facts-and-boundaries.yaml#L2534) | a92b26c08205 |
| W02 | E3 | I→S | True | NULL | True | 1 | NULL | OK | [A](facts-and-boundaries.yaml#L2535) | e608249054e5 |
| W02 | E4 | S→B | True | NULL | True | 1 | NULL | OK | [A](facts-and-boundaries.yaml#L2536) | 6ee71537b0b0 |
| W02 | E5 | B→OK | True | NULL | True | 1 | NULL | OK | [A](facts-and-boundaries.yaml#L2537) | edae23cf5641 |
| W02 | E6 | QG→U | False | NOT_EVALUATED | NOT_EVALUATED | 0 | SOURCE_NOT_REACHED | OK | [A](facts-and-boundaries.yaml#L2538) | d172637a5854 |
| W02 | E7 | QG→ERR | False | NOT_EVALUATED | NOT_EVALUATED | 0 | SOURCE_NOT_REACHED | OK | [A](facts-and-boundaries.yaml#L2539) | 84af7b9707ec |
| W02 | E8 | U→ERR | False | NOT_EVALUATED | NOT_EVALUATED | 0 | SOURCE_NOT_REACHED | OK | [A](facts-and-boundaries.yaml#L2540) | 48dfaddbeb2d |
| W05 | E1 | N→I | True | NULL | False | 0 | OTHER_BRANCH | ERR | [A](facts-and-boundaries.yaml#L2557) | 462da91dbb37 |
| W05 | E2 | N→QG | True | NULL | False | 1 | NULL | ERR | [A](facts-and-boundaries.yaml#L2558) | 37374e5a5221 |
| W05 | E3 | I→S | False | NOT_EVALUATED | NOT_EVALUATED | 0 | SOURCE_NOT_REACHED | ERR | [A](facts-and-boundaries.yaml#L2559) | 3517ba903833 |
| W05 | E4 | S→B | False | NOT_EVALUATED | NOT_EVALUATED | 0 | SOURCE_NOT_REACHED | ERR | [A](facts-and-boundaries.yaml#L2560) | f40b51fd2a1c |
| W05 | E5 | B→OK | False | NOT_EVALUATED | NOT_EVALUATED | 0 | SOURCE_NOT_REACHED | ERR | [A](facts-and-boundaries.yaml#L2561) | e5355cdde45f |
| W05 | E6 | QG→U | True | 16 | True | 1 | NULL | ERR | [A](facts-and-boundaries.yaml#L2562) | b51f55da87b8 |
| W05 | E7 | QG→ERR | True | 16 | True | 0 | OTHER_BRANCH | ERR | [A](facts-and-boundaries.yaml#L2563) | 1f97b7004762 |
| W05 | E8 | U→ERR | True | NULL | True | 1 | NULL | ERR | [A](facts-and-boundaries.yaml#L2564) | 8b61589b296a |
| W06 | E1 | N→I | True | NULL | False | 0 | OTHER_BRANCH | ERR | [A](facts-and-boundaries.yaml#L2565) | cf3cf90ab15b |
| W06 | E2 | N→QG | True | NULL | False | 1 | NULL | ERR | [A](facts-and-boundaries.yaml#L2566) | 95443d2bf068 |
| W06 | E3 | I→S | False | NOT_EVALUATED | NOT_EVALUATED | 0 | SOURCE_NOT_REACHED | ERR | [A](facts-and-boundaries.yaml#L2567) | 0c7ae86e0f9a |
| W06 | E4 | S→B | False | NOT_EVALUATED | NOT_EVALUATED | 0 | SOURCE_NOT_REACHED | ERR | [A](facts-and-boundaries.yaml#L2568) | cf66e6694f7d |
| W06 | E5 | B→OK | False | NOT_EVALUATED | NOT_EVALUATED | 0 | SOURCE_NOT_REACHED | ERR | [A](facts-and-boundaries.yaml#L2569) | 3740acaa241e |
| W06 | E6 | QG→U | True | 0 | False | 0 | OTHER_BRANCH | ERR | [A](facts-and-boundaries.yaml#L2570) | 3bc0d69233ed |
| W06 | E7 | QG→ERR | True | 0 | False | 1 | NULL | ERR | [A](facts-and-boundaries.yaml#L2571) | b8dbc6cfb41f |
| W06 | E8 | U→ERR | False | NOT_EVALUATED | NOT_EVALUATED | 0 | SOURCE_NOT_REACHED | ERR | [A](facts-and-boundaries.yaml#L2572) | 558a1f01cdf1 |


## B 图冻结及 24 个实际抽样格

190837 字节，2592 LF，Blob `b9d46144fda6`，SHA-256 短 12 `6faa20235813`。 节点 [B](kernel-tmpfs-inode-creation-paths.dot#L2528-L2535)，逐案路径和终点 [B](kernel-tmpfs-inode-creation-paths.dot#L2517-L2522)，合计 [B](kernel-tmpfs-inode-creation-paths.dot#L2523)，样本合计 [B](kernel-tmpfs-inode-creation-paths.dot#L2524)。

| 案 | 边 | 起→止 | 源已访 | 原操作数 | 真假 | 穿越 | 零因 | 终点 | 成品原行 | 局部字节短摘要 |
|---|---|---|---|---|---|---|---|---|---|---|
| W02 | E1 | N→I | True | C2 | True | 1 | NULL | OK | [B](kernel-tmpfs-inode-creation-paths.dot#L2538) | b4968099af2c |
| W02 | E2 | N→QG | True | C2 | True | 0 | OTHER_BRANCH | OK | [B](kernel-tmpfs-inode-creation-paths.dot#L2545) | 0f10fe333020 |
| W02 | E3 | I→S | True | NULL | True | 1 | NULL | OK | [B](kernel-tmpfs-inode-creation-paths.dot#L2552) | 27bfb6057390 |
| W02 | E4 | S→B | True | NULL | True | 1 | NULL | OK | [B](kernel-tmpfs-inode-creation-paths.dot#L2559) | c382cc602486 |
| W02 | E5 | B→OK | True | NULL | True | 1 | NULL | OK | [B](kernel-tmpfs-inode-creation-paths.dot#L2566) | a4e2a8eb458f |
| W02 | E6 | QG→U | False | NOT_EVALUATED | NOT_EVALUATED | 0 | SOURCE_NOT_REACHED | OK | [B](kernel-tmpfs-inode-creation-paths.dot#L2573) | f41989da9f24 |
| W02 | E7 | QG→ERR | False | NOT_EVALUATED | NOT_EVALUATED | 0 | SOURCE_NOT_REACHED | OK | [B](kernel-tmpfs-inode-creation-paths.dot#L2580) | 55fe54095112 |
| W02 | E8 | U→ERR | False | NOT_EVALUATED | NOT_EVALUATED | 0 | SOURCE_NOT_REACHED | OK | [B](kernel-tmpfs-inode-creation-paths.dot#L2587) | 8b8eed9360f2 |
| W05 | E1 | N→I | True | NULL | False | 0 | OTHER_BRANCH | ERR | [B](kernel-tmpfs-inode-creation-paths.dot#L2541) | f6861e2913af |
| W05 | E2 | N→QG | True | NULL | False | 1 | NULL | ERR | [B](kernel-tmpfs-inode-creation-paths.dot#L2548) | ee64807bf3f8 |
| W05 | E3 | I→S | False | NOT_EVALUATED | NOT_EVALUATED | 0 | SOURCE_NOT_REACHED | ERR | [B](kernel-tmpfs-inode-creation-paths.dot#L2555) | 8d2632e8fa5e |
| W05 | E4 | S→B | False | NOT_EVALUATED | NOT_EVALUATED | 0 | SOURCE_NOT_REACHED | ERR | [B](kernel-tmpfs-inode-creation-paths.dot#L2562) | e72830526aab |
| W05 | E5 | B→OK | False | NOT_EVALUATED | NOT_EVALUATED | 0 | SOURCE_NOT_REACHED | ERR | [B](kernel-tmpfs-inode-creation-paths.dot#L2569) | 5663dbd212e3 |
| W05 | E6 | QG→U | True | 16 | True | 1 | NULL | ERR | [B](kernel-tmpfs-inode-creation-paths.dot#L2576) | 482b82498a60 |
| W05 | E7 | QG→ERR | True | 16 | True | 0 | OTHER_BRANCH | ERR | [B](kernel-tmpfs-inode-creation-paths.dot#L2583) | d5caa33f9360 |
| W05 | E8 | U→ERR | True | NULL | True | 1 | NULL | ERR | [B](kernel-tmpfs-inode-creation-paths.dot#L2590) | f5533aee3388 |
| W06 | E1 | N→I | True | NULL | False | 0 | OTHER_BRANCH | ERR | [B](kernel-tmpfs-inode-creation-paths.dot#L2542) | ed8cc2071e67 |
| W06 | E2 | N→QG | True | NULL | False | 1 | NULL | ERR | [B](kernel-tmpfs-inode-creation-paths.dot#L2549) | 9d7ebe4b8280 |
| W06 | E3 | I→S | False | NOT_EVALUATED | NOT_EVALUATED | 0 | SOURCE_NOT_REACHED | ERR | [B](kernel-tmpfs-inode-creation-paths.dot#L2556) | 4d7b1a1587b4 |
| W06 | E4 | S→B | False | NOT_EVALUATED | NOT_EVALUATED | 0 | SOURCE_NOT_REACHED | ERR | [B](kernel-tmpfs-inode-creation-paths.dot#L2563) | d90d9aff01df |
| W06 | E5 | B→OK | False | NOT_EVALUATED | NOT_EVALUATED | 0 | SOURCE_NOT_REACHED | ERR | [B](kernel-tmpfs-inode-creation-paths.dot#L2570) | 298a12dac442 |
| W06 | E6 | QG→U | True | 0 | False | 0 | OTHER_BRANCH | ERR | [B](kernel-tmpfs-inode-creation-paths.dot#L2577) | 5fe00df6f64a |
| W06 | E7 | QG→ERR | True | 0 | False | 1 | NULL | ERR | [B](kernel-tmpfs-inode-creation-paths.dot#L2584) | 05ad4e2b12d3 |
| W06 | E8 | U→ERR | False | NOT_EVALUATED | NOT_EVALUATED | 0 | SOURCE_NOT_REACHED | ERR | [B](kernel-tmpfs-inode-creation-paths.dot#L2591) | b329f00c9693 |


## 逐组双算与方向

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


逐案核 A/B 的 typed return、各状态槽的写前写后、每次范围投影、等值写、未写和最后写者。文件另给全部 48 格，交叉样本各 24 格。E7 与 E8 仅在各自失败路径进入 ERR，先有 NULL 构造返回，再有 int -28。B 节点按 d_instantiate 后 dget 的顺序进入对应动作，写 d_inode 前，构造器已返回非空子 inode。

## R207-01

原表和原复核门均已打开。read_super 在 FS L2313 是独立活动成员。A/B 各恢复两表 4+4 项及 fs_supers 的三个实体值，并将 bdev_sops 的 statfs 注释留在原 F03 表资格。类型八行和旧表指针可沿主件表回读。[C277](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/lead/MYOS2-LEAD-002/277-kernel-superblock-statfs-contract.md#L434) [I207](https://github.com/08822407d/MyOS2/blob/f29e226b2445/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-SUPERBLOCK-STATFS-207-review.md#L161-L163) [FS](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L2313) [BD](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/bdev.c#L99-L104) [SH](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/shmem.c#L431-L437) [BD](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/bdev.c#L76-L82) [A](facts-and-boundaries.yaml#L1881-L2017) [B](kernel-tmpfs-inode-creation-paths.dot#L1881-L2017)

## R207-02

保留原组六处事件的字面值。两个合法前值给 040600→040600 与 0→040600，各一笔写。重新对两个旧路的 F 事件列表计 81 笔，F02 另外两笔夹具写。C、P01、P02 的 15 步直接从旧写入列表重新计前后值。

| 旧件 | 原范围 | 传播核对 |
|---|---|---|
| M207 | 1–1046 | 汇总消费报告器的目标槽，保留原 G00/P6 和旧协议治理。未直接陈述 F01–F03 的 changed。 |
| T207 | 1–2080 | 正文给根写后模式与三案直接写数。案脚链接 A/B 原记录，受影响的是链接中原模式 changed。 |
| A207 | 1–2452 | F01–F03 各一项错误的无条件 changed。原 before/after、目标、类型和直接写维持。 |
| B207 | 1–2435 | F01–F03 各一项错误的无条件 changed。原 before/after、目标、类型和直接写维持。 |
| D207 | 1–1328 | 历史 U 项和 F03 的见证保留表资格，值域止于原待证范围。 |
| E207 | 1–1478 | F01–F03 取直接写数、返回和资格并引用 A/B 原行。汇总量取直接写数。 |


| 两路各自旧分母 | 目标槽 | 写/变/等/保留 |
|---|---|---|
| C | 96 | 27/24/3/69 |
| P01 | 64 | 17/10/7/47 |
| P02 | 80 | 22/13/9/58 |
| all | 240 | 66/47/19/174 |


两序列的另一个目标合计原样保留 144 槽，计在 240 个当次目标槽之外。[C277](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/lead/MYOS2-LEAD-002/277-kernel-superblock-statfs-contract.md#L434-L448) [LIB](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/libfs.c#L60) [I207](https://github.com/08822407d/MyOS2/blob/f29e226b2445/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-SUPERBLOCK-STATFS-207-review.md#L165-L167) [T207](https://github.com/08822407d/MyOS2/blob/b95a7b943914/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/kernel-superblock-statfs.md#L2071-L2078)

<a id="r207-03"></a>

## R207-03

P3 恢复先连接器、后 raw 回退、tree 列目录、actual read_channel 和分支原行核定。207 旧清单实写 mixed，详列固定 Git、G00、保存的 API 与本人阅读段。[PRO](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L34-L42) [M207](https://github.com/08822407d/MyOS2/blob/b95a7b943914/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/MANIFEST.md#L23-L24) [M207](https://github.com/08822407d/MyOS2/blob/b95a7b943914/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/MANIFEST.md#L340-L366) [E207](https://github.com/08822407d/MyOS2/blob/b95a7b943914/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/evidence.md#L1362-L1400)

P4 对不存在、未调用、可裁剪与未启用要求先核配置面与相关原行。207 可消费的是普通静态聚合的缺省空指针和夹具内未达分支。其技术陈述范围止于固定普通值。options_flags.cmake 已按实际范围核过；第 28 条规定本处选项片段作普通定位。旧 M207 L849 的行号范围约束按 P9 第 4 项保留。[PRO](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L44-L46) [PRO](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L82) [M207](https://github.com/08822407d/MyOS2/blob/b95a7b943914/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/MANIFEST.md#L849) [TC1](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L57-L70) [WO](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L541-L549)

P5 对外部技术结论要可解析 URL/DOI，并对工具语义要求可定位原文。207 的外部技术结论计 0，仓内证据入口保留。[PRO](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L48-L53) [M207](https://github.com/08822407d/MyOS2/blob/b95a7b943914/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/MANIFEST.md#L850) [I207](https://github.com/08822407d/MyOS2/blob/f29e226b2445/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-SUPERBLOCK-STATFS-207-review.md#L169-L171)

三项旧原判、判闭及后决行分别存档。208 作者提交补正，独审逐项判定。 [逐 ID 账](deferred-findings.yaml)
