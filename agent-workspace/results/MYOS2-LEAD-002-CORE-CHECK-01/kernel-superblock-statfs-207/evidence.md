---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-SUPERBLOCK-STATFS-207
batch: 207
record_type: 逐字引文与复读证据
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
- agent-workspace/lead/MYOS2-LEAD-002/277-kernel-superblock-statfs-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FS-TYPE-REGISTRY-206-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-19-fs-type-registry206-reviewed-superblock-statfs207.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fs-type-registry-206/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fs-type-registry-206/kernel-fs-type-registry.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fs-type-registry-206/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fs-type-registry-206/kernel-fs-type-registry-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fs-type-registry-206/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fs-type-registry-206/evidence.md
- agent-workspace/tasks/00-gpt-task-protocol-v2.md
- agent-workspace/conventions.md
- snapshots/window-206-210/round-206/after-lead/objects/verified.json
- snapshots/window-206-210/round-207/author-g00/verified.json
- mykernel/fs/vfs/libfs.c
- mykernel/block/bdev.c
- mykernel/fs/vfs/shmem.c
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
open_questions:
- MyOS2:207:U207-01 的活动构建、表资格、同实例返回、输出以及字节级 ABI 证据。
- 现行阶段为 2，完整本地 P9 与项目运行均为 NOT_RUN。
- 207 的实际发表、作者 G04 及独立裁定等待各自发生。
source_versions:
  C277:
    path: agent-workspace/lead/MYOS2-LEAD-002/277-kernel-superblock-statfs-contract.md
    commit_short12: 70b7e93051d2
    blob_short12: b83b372700b6
    sha256_short12: 01d073fd97c1
    bytes: 44688
    LF: 514
    channel: 固定 Git 对象
  AD206:
    path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FS-TYPE-REGISTRY-206-review.md
    commit_short12: 70b7e93051d2
    blob_short12: ae0f02fc76c5
    sha256_short12: 5e1498cbae0d
    bytes: 43306
    LF: 468
    channel: 固定 Git 对象
  I206:
    path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FS-TYPE-REGISTRY-206-review.md
    commit_short12: 70b7e93051d2
    published_blob_short12: ae0f02fc76c5
    embedded_outer_lines:
    - 86
    - 468
    sha256_short12: b44527d83335
    bytes: 38897
    LF: 383
    channel: 发布文件内逐字嵌入的原笔
  K206:
    path: agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-19-fs-type-registry206-reviewed-superblock-statfs207.md
    commit_short12: 70b7e93051d2
    blob_short12: ddea29f27f3f
    sha256_short12: cbceca193066
    bytes: 9181
    LF: 154
    channel: 固定 Git 对象
  M206:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fs-type-registry-206/MANIFEST.md
    commit_short12: f0a53e9be8cc
    blob_short12: 7f7f3643f9cb
    sha256_short12: 2388cc43a5da
    bytes: 36348
    LF: 1296
    channel: 固定 Git 对象
  T206:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fs-type-registry-206/kernel-fs-type-registry.md
    commit_short12: f0a53e9be8cc
    blob_short12: e970cc397961
    sha256_short12: 2389880ef843
    bytes: 61297
    LF: 1955
    channel: 固定 Git 对象
  F206:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fs-type-registry-206/facts-and-boundaries.yaml
    commit_short12: f0a53e9be8cc
    blob_short12: f0c49e339912
    sha256_short12: 32b3c02fe876
    bytes: 209592
    LF: 2194
    channel: 固定 Git 对象
  G206:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fs-type-registry-206/kernel-fs-type-registry-paths.dot
    commit_short12: f0a53e9be8cc
    blob_short12: 43fd631c3459
    sha256_short12: 5ba240cc1c6f
    bytes: 177083
    LF: 2001
    channel: 固定 Git 对象
  D206:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fs-type-registry-206/deferred-findings.yaml
    commit_short12: f0a53e9be8cc
    blob_short12: 82d096df3a93
    sha256_short12: 18777c307309
    bytes: 405453
    LF: 692
    channel: 固定 Git 对象
  E206:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fs-type-registry-206/evidence.md
    commit_short12: f0a53e9be8cc
    blob_short12: 91f27fdb17b8
    sha256_short12: a2c6922411c7
    bytes: 158068
    LF: 1058
    channel: 固定 Git 对象
  PRO:
    path: agent-workspace/tasks/00-gpt-task-protocol-v2.md
    commit_short12: 70b7e93051d2
    blob_short12: ebb0e304cf48
    sha256_short12: 3a38f239f4a8
    bytes: 10239
    LF: 117
    channel: 固定 Git 对象
  CV:
    path: agent-workspace/conventions.md
    commit_short12: 70b7e93051d2
    blob_short12: ca21465d1319
    sha256_short12: 78cf52c177ed
    bytes: 6041
    LF: 63
    channel: 固定 Git 对象
  GLEAD:
    path: snapshots/window-206-210/round-206/after-lead/objects/verified.json
    sha256_short12: 01fc1141362d
    bytes: 1083
    LF: 36
    channel: 本机私有原件
  G00:
    path: snapshots/window-206-210/round-207/author-g00/verified.json
    sha256_short12: 9e285ed335e5
    bytes: 4144
    LF: 210
    channel: 本机私有原件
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
  TC1:
    path: mykernel/scripts/options_flags.cmake
    commit_short12: a039d9803ade
    blob_short12: 6019436417ad
    sha256_short12: 67d64e8ae02f
    bytes: 2658
    LF: 84
    channel: 固定 Git 对象
  TC2:
    path: mykernel/debug/panic.c
    commit_short12: a039d9803ade
    blob_short12: 2e9d5b195559
    sha256_short12: 08104a5fa836
    bytes: 6472
    LF: 213
    channel: 固定 Git 对象
  MC1:
    path: mykernel/scripts/options_flags.cmake
    commit_short12: 265f8a5a04cd
    blob_short12: 6019436417ad
    sha256_short12: 67d64e8ae02f
    bytes: 2658
    LF: 84
    channel: 固定 Git 对象
  MC2:
    path: mykernel/debug/panic.c
    commit_short12: 265f8a5a04cd
    blob_short12: 2e9d5b195559
    sha256_short12: 08104a5fa836
    bytes: 6472
    LF: 213
    channel: 固定 Git 对象
  HC1:
    path: mykernel/scripts/options_flags.cmake
    commit_short12: e8e60cd19540
    blob_short12: 69f129d529fe
    sha256_short12: fb42dce04a4a
    bytes: 2546
    LF: 78
    channel: 固定 Git 对象
  HC2:
    path: mykernel/debug/panic.c
    commit_short12: e8e60cd19540
    blob_short12: a66882bf491d
    sha256_short12: 45f2862ffa29
    bytes: 6476
    LF: 213
    channel: 固定 Git 对象
source_uses:
- source: C277
  lines:
  - 267
  - 347
  sha256_short12: 1ee34981ace9
  bytes: 1231
  LF: 81
  kind: 使用点
  used_for: 六窗范围和原字节元数据
- source: C277
  lines:
  - 434
  - 489
  sha256_short12: f8bb82f9849e
  bytes: 15420
  LF: 56
  kind: 使用点
  used_for: 题内范围、三分支金丝雀、历史和两图要求
- source: C277
  lines:
  - 493
  - 514
  sha256_short12: 080727c8cd64
  bytes: 4925
  LF: 22
  kind: 使用点
  used_for: 候选范围、P9 与发表分工
- source: AD206
  lines:
  - 76
  - 86
  sha256_short12: c8cb083d0196
  bytes: 1374
  LF: 11
  kind: 使用点
  used_for: X16 采纳和 206 实发原笔入口
- source: I206
  lines:
  - 210
  - 227
  sha256_short12: 11c73a5787c1
  bytes: 3103
  LF: 18
  kind: 使用点
  used_for: 九条出处复核
- source: I206
  lines:
  - 228
  - 244
  sha256_short12: 85ed2a5f3f11
  bytes: 3359
  LF: 17
  kind: 使用点
  used_for: 八项字段复核
- source: I206
  lines:
  - 318
  - 319
  sha256_short12: 6b6f5ae54faf
  bytes: 172
  LF: 2
  kind: 使用点
  used_for: 两项独立签闭
- source: I206
  lines:
  - 374
  - 377
  sha256_short12: 0ba0233c83d1
  bytes: 667
  LF: 4
  kind: 使用点
  used_for: U205、U206 的相邻原笔
- source: I206
  lines:
  - 379
  - 383
  sha256_short12: dbf9d0737cc2
  bytes: 581
  LF: 5
  kind: 使用点
  used_for: 206 最终具名裁定
- source: K206
  lines:
  - 59
  - 78
  sha256_short12: 6e20cddd3c8b
  bytes: 491
  LF: 20
  kind: 使用点
  used_for: 原发表复核状态与后继发令
- source: K206
  lines:
  - 83
  - 97
  sha256_short12: d48c7c21f347
  bytes: 719
  LF: 15
  kind: 使用点
  used_for: 前序 G04、发布标记和起点
- source: M206
  lines:
  - 1257
  - 1265
  sha256_short12: c52e2a9877b9
  bytes: 658
  LF: 9
  kind: 使用点
  used_for: 206 六件的消费入口
- source: M206
  lines:
  - 1278
  - 1291
  sha256_short12: 122eee1bad2d
  bytes: 698
  LF: 14
  kind: 使用点
  used_for: 206 原时点统计与冻结
- source: T206
  lines:
  - 1885
  - 1885
  sha256_short12: 9bd762421d42
  bytes: 741
  LF: 1
  kind: 使用点
  used_for: 206 技术边界
- source: T206
  lines:
  - 1919
  - 1919
  sha256_short12: 6670738c33a1
  bytes: 267
  LF: 1
  kind: 使用点
  used_for: C12 最后一步正文
- source: F206
  lines:
  - 2065
  - 2065
  sha256_short12: 0e59f1261d62
  bytes: 4413
  LF: 1
  kind: 使用点
  used_for: 原 A 路 C12
- source: G206
  lines:
  - 1893
  - 1893
  sha256_short12: ffaaa9ae0245
  bytes: 4416
  LF: 1
  kind: 使用点
  used_for: 原 B 路 C12
- source: D206
  lines:
  - 485
  - 514
  sha256_short12: 2ef1009b0484
  bytes: 421
  LF: 30
  kind: 使用点
  used_for: 206 冻结、旧时点和待审原值
- source: D206
  lines:
  - 555
  - 683
  sha256_short12: ccae18557b1a
  bytes: 365284
  LF: 129
  kind: 导航
  used_for: 206 冻结三栏导航
- source: D206
  lines:
  - 624
  - 625
  sha256_short12: 0baa5eac78ba
  bytes: 4240
  LF: 2
  kind: 使用点
  used_for: 206 作者当时两项开放
- source: D206
  lines:
  - 683
  - 683
  sha256_short12: 7e915d0869d8
  bytes: 7179
  LF: 1
  kind: 使用点
  used_for: U206 原门
- source: D206
  lines:
  - 685
  - 692
  sha256_short12: cfe7983276f4
  bytes: 25453
  LF: 8
  kind: 使用点
  used_for: 八组历史字段原位
- source: E206
  lines:
  - 1030
  - 1038
  sha256_short12: 0e5c513fe94a
  bytes: 12841
  LF: 9
  kind: 使用点
  used_for: 九条已审补正
- source: E206
  lines:
  - 1047
  - 1054
  sha256_short12: c1d7b4abc426
  bytes: 25421
  LF: 8
  kind: 使用点
  used_for: 八条已审补正
- source: PRO
  lines:
  - 22
  - 32
  sha256_short12: 9b2b2a2f6711
  bytes: 890
  LF: 11
  kind: 使用点
  used_for: P2 窗规则
- source: PRO
  lines:
  - 55
  - 65
  sha256_short12: f3b00d9d6555
  bytes: 722
  LF: 11
  kind: 使用点
  used_for: P6 复读
- source: CV
  lines:
  - 6
  - 6
  sha256_short12: 35a326e1d050
  bytes: 196
  LF: 1
  kind: 使用点
  used_for: 公约原句
- source: GLEAD
  lines:
  - 2
  - 32
  sha256_short12: eef3014ce51c
  bytes: 1039
  LF: 31
  kind: 使用点
  used_for: 同轮三文件实际发表 G04 与 API 校验
- source: G00
  lines:
  - 2
  - 65
  sha256_short12: b39cffa554ff
  bytes: 1545
  LF: 64
  kind: 使用点
  used_for: 首次四分支及两 PR 分页
- source: G00
  lines:
  - 185
  - 210
  sha256_short12: 1bacfd64f80d
  bytes: 683
  LF: 26
  kind: 使用点
  used_for: 真实回执索引、锁和结果目录前置
- source: C277
  lines:
  - 1
  - 514
  sha256_short12: 01d073fd97c1
  bytes: 44688
  LF: 514
  kind: 导航
  used_for: 全原件可重开链接
- source: AD206
  lines:
  - 1
  - 468
  sha256_short12: 5e1498cbae0d
  bytes: 43306
  LF: 468
  kind: 导航
  used_for: 全原件可重开链接
- source: K206
  lines:
  - 1
  - 154
  sha256_short12: cbceca193066
  bytes: 9181
  LF: 154
  kind: 导航
  used_for: 全原件可重开链接
- &id001
  source: LIB
  lines:
  - 94
  - 98
  sha256_short12: 8a2db1613a38
  bytes: 132
  LF: 5
  kind: 使用点
  used_for: 定义体内逐字原窗
- &id002
  source: LIB
  lines:
  - 88
  - 101
  sha256_short12: 3bd5fb07516d
  bytes: 325
  LF: 14
  kind: 导航
  used_for: 完整定义及所属窗口
- &id003
  source: LIB
  lines:
  - 93
  - 93
  sha256_short12: b80e90a4af30
  bytes: 20
  LF: 1
  kind: 使用点
  used_for: 紧邻原窗前一物理行
- &id004
  source: LIB
  lines:
  - 99
  - 99
  sha256_short12: 67cda82da606
  bytes: 3
  LF: 1
  kind: 使用点
  used_for: 紧邻原窗后一物理行
- &id005
  source: BD
  lines:
  - 85
  - 89
  sha256_short12: 8dca963d34af
  bytes: 141
  LF: 5
  kind: 使用点
  used_for: 定义体内逐字原窗
- &id006
  source: BD
  lines:
  - 84
  - 91
  sha256_short12: 29d6cff5a452
  bytes: 201
  LF: 8
  kind: 导航
  used_for: 完整定义及所属窗口
- &id007
  source: BD
  lines:
  - 84
  - 84
  sha256_short12: 6b2279db673b
  bytes: 47
  LF: 1
  kind: 使用点
  used_for: 紧邻原窗前一物理行
- &id008
  source: BD
  lines:
  - 90
  - 90
  sha256_short12: cf397231e2af
  bytes: 11
  LF: 1
  kind: 使用点
  used_for: 紧邻原窗后一物理行
- &id009
  source: LIB
  lines:
  - 45
  - 49
  sha256_short12: dd14f76f78cf
  bytes: 177
  LF: 5
  kind: 使用点
  used_for: 定义体内逐字原窗
- &id010
  source: LIB
  lines:
  - 40
  - 67
  sha256_short12: b97845c26137
  bytes: 778
  LF: 28
  kind: 导航
  used_for: 完整定义及所属窗口
- &id011
  source: LIB
  lines:
  - 44
  - 44
  sha256_short12: 01ba4719c80b
  bytes: 1
  LF: 1
  kind: 使用点
  used_for: 紧邻原窗前一物理行
- &id012
  source: LIB
  lines:
  - 50
  - 50
  sha256_short12: 174985debf82
  bytes: 22
  LF: 1
  kind: 使用点
  used_for: 紧邻原窗后一物理行
- &id013
  source: SH
  lines:
  - 291
  - 294
  sha256_short12: c82d596d4cb7
  bytes: 118
  LF: 4
  kind: 使用点
  used_for: 定义体内逐字原窗
- &id014
  source: SH
  lines:
  - 278
  - 307
  sha256_short12: 2889746eb880
  bytes: 706
  LF: 30
  kind: 导航
  used_for: 完整定义及所属窗口
- &id015
  source: SH
  lines:
  - 290
  - 290
  sha256_short12: ad5d3bece58a
  bytes: 26
  LF: 1
  kind: 使用点
  used_for: 紧邻原窗前一物理行
- &id016
  source: SH
  lines:
  - 295
  - 295
  sha256_short12: 01ba4719c80b
  bytes: 1
  LF: 1
  kind: 使用点
  used_for: 紧邻原窗后一物理行
- &id017
  source: LIB
  lines:
  - 30
  - 33
  sha256_short12: 4e918b99bfd0
  bytes: 104
  LF: 4
  kind: 使用点
  used_for: 定义体内逐字原窗
- &id018
  source: LIB
  lines:
  - 28
  - 34
  sha256_short12: f3fabd9edd2d
  bytes: 160
  LF: 7
  kind: 导航
  used_for: 完整定义及所属窗口
- &id019
  source: LIB
  lines:
  - 29
  - 29
  sha256_short12: a6fb08fda1ac
  bytes: 2
  LF: 1
  kind: 使用点
  used_for: 紧邻原窗前一物理行
- &id020
  source: LIB
  lines:
  - 34
  - 34
  sha256_short12: 412ca345ccf7
  bytes: 2
  LF: 1
  kind: 使用点
  used_for: 紧邻原窗后一物理行
- &id021
  source: SH
  lines:
  - 167
  - 171
  sha256_short12: 13de5ad1c276
  bytes: 143
  LF: 5
  kind: 使用点
  used_for: 定义体内逐字原窗
- &id022
  source: SH
  lines:
  - 159
  - 176
  sha256_short12: 9cd4e88fedcb
  bytes: 434
  LF: 18
  kind: 导航
  used_for: 完整定义及所属窗口
- &id023
  source: SH
  lines:
  - 166
  - 166
  sha256_short12: 43f1efac0860
  bytes: 27
  LF: 1
  kind: 使用点
  used_for: 紧邻原窗前一物理行
- &id024
  source: SH
  lines:
  - 172
  - 172
  sha256_short12: 67cda82da606
  bytes: 3
  LF: 1
  kind: 使用点
  used_for: 紧邻原窗后一物理行
- source: TC1
  lines:
  - 41
  - 41
  sha256_short12: cbbe2a0a6613
  bytes: 42
  LF: 1
  kind: 使用点
  used_for: 分支金丝雀原字节
- source: TC2
  lines:
  - 79
  - 79
  sha256_short12: fbc05cdd7f27
  bytes: 32
  LF: 1
  kind: 使用点
  used_for: 分支金丝雀原字节
- source: MC1
  lines:
  - 41
  - 41
  sha256_short12: cbbe2a0a6613
  bytes: 42
  LF: 1
  kind: 使用点
  used_for: 分支金丝雀原字节
- source: MC2
  lines:
  - 79
  - 79
  sha256_short12: fbc05cdd7f27
  bytes: 32
  LF: 1
  kind: 使用点
  used_for: 分支金丝雀原字节
- source: HC1
  lines:
  - 40
  - 40
  sha256_short12: c507a180ec1d
  bytes: 29
  LF: 1
  kind: 使用点
  used_for: 分支金丝雀原字节
- source: HC2
  lines:
  - 79
  - 79
  sha256_short12: 274d8814828a
  bytes: 36
  LF: 1
  kind: 使用点
  used_for: 分支金丝雀原字节
history_ids:
- CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-01
- CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-02
- MyOS2:205:U205-01
- MyOS2:206:U206-01
- MyOS2:207:U207-01
frozen_graphs:
  A:
    file: facts-and-boundaries.yaml
    sha256_short12: 2ab537cf8d17
    bytes: 227081
    LF: 2452
    blob_short12: f06b2acff7a7
    reading_ranges:
      nodes:
        file: facts-and-boundaries.yaml
        lines:
        - 2401
        - 2406
        sha256_short12: dd08b9608b0a
        bytes: 1066
        LF: 6
        version_sha256_short12: 2ab537cf8d17
        used_for: 六个结构化节点
      edges:
        file: facts-and-boundaries.yaml
        lines:
        - 2408
        - 2414
        sha256_short12: c4b665fc52c8
        bytes: 1254
        LF: 7
        version_sha256_short12: 2ab537cf8d17
        used_for: 七条结构化有向边
      terminals:
        file: facts-and-boundaries.yaml
        lines:
        - 2449
        - 2452
        sha256_short12: b91cea19a49e
        bytes: 3468
        LF: 4
        version_sha256_short12: 2ab537cf8d17
        used_for: 四条有名节点序列、入口写和 R 返回
      coordinates:
        file: facts-and-boundaries.yaml
        lines:
        - 2417
        - 2447
        sha256_short12: 35dc36b6159b
        bytes: 12372
        LF: 31
        version_sha256_short12: 2ab537cf8d17
        used_for: 28 个物理格所在区间
      sample_positions:
      - file: facts-and-boundaries.yaml
        lines:
        - 2425
        - 2425
        sha256_short12: f03f53e46079
        bytes: 366
        LF: 1
        version_sha256_short12: 2ab537cf8d17
        used_for: A 实体格取数
        pointer: /coordinates/C02/e01
      - file: facts-and-boundaries.yaml
        lines:
        - 2433
        - 2433
        sha256_short12: 2b44637695d1
        bytes: 366
        LF: 1
        version_sha256_short12: 2ab537cf8d17
        used_for: A 实体格取数
        pointer: /coordinates/C03/e01
      - file: facts-and-boundaries.yaml
        lines:
        - 2426
        - 2426
        sha256_short12: 9faf2b10f1d9
        bytes: 592
        LF: 1
        version_sha256_short12: 2ab537cf8d17
        used_for: A 实体格取数
        pointer: /coordinates/C02/e02
      - file: facts-and-boundaries.yaml
        lines:
        - 2434
        - 2434
        sha256_short12: 4aff6fee5312
        bytes: 423
        LF: 1
        version_sha256_short12: 2ab537cf8d17
        used_for: A 实体格取数
        pointer: /coordinates/C03/e02
      - file: facts-and-boundaries.yaml
        lines:
        - 2427
        - 2427
        sha256_short12: 8c35a19c7a6b
        bytes: 415
        LF: 1
        version_sha256_short12: 2ab537cf8d17
        used_for: A 实体格取数
        pointer: /coordinates/C02/e03
      - file: facts-and-boundaries.yaml
        lines:
        - 2435
        - 2435
        sha256_short12: e1b8829bebe6
        bytes: 392
        LF: 1
        version_sha256_short12: 2ab537cf8d17
        used_for: A 实体格取数
        pointer: /coordinates/C03/e03
      - file: facts-and-boundaries.yaml
        lines:
        - 2428
        - 2428
        sha256_short12: f16d2c0a6860
        bytes: 393
        LF: 1
        version_sha256_short12: 2ab537cf8d17
        used_for: A 实体格取数
        pointer: /coordinates/C02/e04
      - file: facts-and-boundaries.yaml
        lines:
        - 2436
        - 2436
        sha256_short12: 51bd705f58a1
        bytes: 372
        LF: 1
        version_sha256_short12: 2ab537cf8d17
        used_for: A 实体格取数
        pointer: /coordinates/C03/e04
      - file: facts-and-boundaries.yaml
        lines:
        - 2429
        - 2429
        sha256_short12: ba31a325dec9
        bytes: 432
        LF: 1
        version_sha256_short12: 2ab537cf8d17
        used_for: A 实体格取数
        pointer: /coordinates/C02/e05
      - file: facts-and-boundaries.yaml
        lines:
        - 2437
        - 2437
        sha256_short12: be434b2da9cf
        bytes: 788
        LF: 1
        version_sha256_short12: 2ab537cf8d17
        used_for: A 实体格取数
        pointer: /coordinates/C03/e05
      - file: facts-and-boundaries.yaml
        lines:
        - 2430
        - 2430
        sha256_short12: 6704975b0c32
        bytes: 392
        LF: 1
        version_sha256_short12: 2ab537cf8d17
        used_for: A 实体格取数
        pointer: /coordinates/C02/e06
      - file: facts-and-boundaries.yaml
        lines:
        - 2438
        - 2438
        sha256_short12: 66a6b99f92df
        bytes: 415
        LF: 1
        version_sha256_short12: 2ab537cf8d17
        used_for: A 实体格取数
        pointer: /coordinates/C03/e06
      - file: facts-and-boundaries.yaml
        lines:
        - 2431
        - 2431
        sha256_short12: f513a7038e9d
        bytes: 379
        LF: 1
        version_sha256_short12: 2ab537cf8d17
        used_for: A 实体格取数
        pointer: /coordinates/C02/e07
      - file: facts-and-boundaries.yaml
        lines:
        - 2439
        - 2439
        sha256_short12: cbcce75eab5b
        bytes: 416
        LF: 1
        version_sha256_short12: 2ab537cf8d17
        used_for: A 实体格取数
        pointer: /coordinates/C03/e07
      total_map:
        file: facts-and-boundaries.yaml
        lines:
        - 2339
        - 2375
        sha256_short12: 6ffb07190861
        bytes: 533
        LF: 37
        version_sha256_short12: 2ab537cf8d17
        used_for: 图的全部、抽样、逐案与返回汇总
  B:
    file: kernel-superblock-statfs-paths.dot
    sha256_short12: bdfa5e6214b2
    bytes: 236315
    LF: 2435
    blob_short12: 6cfcfdb6a9ce
    reading_ranges:
      nodes:
        file: kernel-superblock-statfs-paths.dot
        lines:
        - 2373
        - 2378
        sha256_short12: 680d7fbb2137
        bytes: 1436
        LF: 6
        version_sha256_short12: bdfa5e6214b2
        used_for: 六个实体 DOT 节点属性
      edges:
        file: kernel-superblock-statfs-paths.dot
        lines:
        - 2379
        - 2434
        sha256_short12: 1b60a46df9b2
        bytes: 16468
        LF: 56
        version_sha256_short12: bdfa5e6214b2
        used_for: 七条实体 DOT 有向边及全属性
      terminals:
        file: kernel-superblock-statfs-paths.dot
        lines:
        - 2368
        - 2371
        sha256_short12: c39c5b583bbb
        bytes: 3480
        LF: 4
        version_sha256_short12: bdfa5e6214b2
        used_for: 四条有名节点序列、入口写和 R 返回
      coordinates:
        file: kernel-superblock-statfs-paths.dot
        lines:
        - 2381
        - 2432
        sha256_short12: 3394757d89fc
        bytes: 16153
        LF: 52
        version_sha256_short12: bdfa5e6214b2
        used_for: 28 个物理格所在区间
      sample_positions:
      - file: kernel-superblock-statfs-paths.dot
        lines:
        - 2382
        - 2382
        sha256_short12: b77874b18b99
        bytes: 424
        LF: 1
        version_sha256_short12: bdfa5e6214b2
        used_for: B 实体边内格取数
        pointer: /edges/e01/record/coordinates/C02
      - file: kernel-superblock-statfs-paths.dot
        lines:
        - 2383
        - 2383
        sha256_short12: 05d0da2b360d
        bytes: 424
        LF: 1
        version_sha256_short12: bdfa5e6214b2
        used_for: B 实体边内格取数
        pointer: /edges/e01/record/coordinates/C03
      - file: kernel-superblock-statfs-paths.dot
        lines:
        - 2390
        - 2390
        sha256_short12: 3aa627a91fd4
        bytes: 688
        LF: 1
        version_sha256_short12: bdfa5e6214b2
        used_for: B 实体边内格取数
        pointer: /edges/e02/record/coordinates/C02
      - file: kernel-superblock-statfs-paths.dot
        lines:
        - 2391
        - 2391
        sha256_short12: d28f70ed29bf
        bytes: 491
        LF: 1
        version_sha256_short12: bdfa5e6214b2
        used_for: B 实体边内格取数
        pointer: /edges/e02/record/coordinates/C03
      - file: kernel-superblock-statfs-paths.dot
        lines:
        - 2398
        - 2398
        sha256_short12: 4e95f5b2c0e3
        bytes: 481
        LF: 1
        version_sha256_short12: bdfa5e6214b2
        used_for: B 实体边内格取数
        pointer: /edges/e03/record/coordinates/C02
      - file: kernel-superblock-statfs-paths.dot
        lines:
        - 2399
        - 2399
        sha256_short12: 07fb9d335084
        bytes: 456
        LF: 1
        version_sha256_short12: bdfa5e6214b2
        used_for: B 实体边内格取数
        pointer: /edges/e03/record/coordinates/C03
      - file: kernel-superblock-statfs-paths.dot
        lines:
        - 2406
        - 2406
        sha256_short12: 6429c430b3c5
        bytes: 457
        LF: 1
        version_sha256_short12: bdfa5e6214b2
        used_for: B 实体边内格取数
        pointer: /edges/e04/record/coordinates/C02
      - file: kernel-superblock-statfs-paths.dot
        lines:
        - 2407
        - 2407
        sha256_short12: a7da09e58535
        bytes: 432
        LF: 1
        version_sha256_short12: bdfa5e6214b2
        used_for: B 实体边内格取数
        pointer: /edges/e04/record/coordinates/C03
      - file: kernel-superblock-statfs-paths.dot
        lines:
        - 2414
        - 2414
        sha256_short12: bd33d2d3abed
        bytes: 502
        LF: 1
        version_sha256_short12: bdfa5e6214b2
        used_for: B 实体边内格取数
        pointer: /edges/e05/record/coordinates/C02
      - file: kernel-superblock-statfs-paths.dot
        lines:
        - 2415
        - 2415
        sha256_short12: 973517930e0b
        bytes: 916
        LF: 1
        version_sha256_short12: bdfa5e6214b2
        used_for: B 实体边内格取数
        pointer: /edges/e05/record/coordinates/C03
      - file: kernel-superblock-statfs-paths.dot
        lines:
        - 2422
        - 2422
        sha256_short12: 57d510dd4ba5
        bytes: 456
        LF: 1
        version_sha256_short12: bdfa5e6214b2
        used_for: B 实体边内格取数
        pointer: /edges/e06/record/coordinates/C02
      - file: kernel-superblock-statfs-paths.dot
        lines:
        - 2423
        - 2423
        sha256_short12: c4658ae8c2b0
        bytes: 481
        LF: 1
        version_sha256_short12: bdfa5e6214b2
        used_for: B 实体边内格取数
        pointer: /edges/e06/record/coordinates/C03
      - file: kernel-superblock-statfs-paths.dot
        lines:
        - 2430
        - 2430
        sha256_short12: f8bed076dc7e
        bytes: 439
        LF: 1
        version_sha256_short12: bdfa5e6214b2
        used_for: B 实体边内格取数
        pointer: /edges/e07/record/coordinates/C02
      - file: kernel-superblock-statfs-paths.dot
        lines:
        - 2431
        - 2431
        sha256_short12: dacfe5023305
        bytes: 480
        LF: 1
        version_sha256_short12: bdfa5e6214b2
        used_for: B 实体边内格取数
        pointer: /edges/e07/record/coordinates/C03
      total_map:
        file: kernel-superblock-statfs-paths.dot
        lines:
        - 1859
        - 1895
        sha256_short12: cee67cd8b0fd
        bytes: 644
        LF: 37
        version_sha256_short12: bdfa5e6214b2
        used_for: 图的全部、抽样、逐案与返回汇总
raw_quote_windows:
  V1:
    window: *id001
    symbol: init_pseudo
    tabs: 10
    definition: *id002
    before: *id003
    after: *id004
  V2:
    window: *id005
    symbol: bd_init_fs_context
    tabs: 6
    definition: *id006
    before: *id007
    after: *id008
  V3:
    window: *id009
    symbol: pseudo_fs_fill_super
    tabs: 5
    definition: *id010
    before: *id011
    after: *id012
  V4:
    window: *id013
    symbol: shmem_fill_super
    tabs: 4
    definition: *id014
    before: *id015
    after: *id016
  V5:
    window: *id017
    symbol: simple_statfs
    tabs: 4
    definition: *id018
    before: *id019
    after: *id020
  V6:
    window: *id021
    symbol: shmem_statfs
    tabs: 8
    definition: *id022
    before: *id023
    after: *id024
cross_sample_cases:
- C02
- C03
source_quote_count: 6
---

# 第 207 批证据

## 六个逐字原窗

### V1 · init_pseudo

定义 L88–101，窗口 L94–98，原字节 132，LF 5，TAB 10，SHA-256 短12 `8a2db1613a38`。 [固定源行](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/libfs.c#L94-L98)

[VERIFIED mykernel/fs/vfs/libfs.c::init_pseudo]
```c
		ctx->magic = magic;
		fc->fs_private = ctx;
		fc->ops = &pseudo_fs_context_ops;
		fc->sb_flags |= SB_NOUSER;
		fc->global = true;
```

### V2 · bd_init_fs_context

定义 L84–91，窗口 L85–89，原字节 141，LF 5，TAB 6，SHA-256 短12 `8dca963d34af`。 [固定源行](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/bdev.c#L85-L89)

[VERIFIED mykernel/block/bdev.c::bd_init_fs_context]
```c
	pseudo_fs_ctxt_s *ctx = init_pseudo(fc, BDEVFS_MAGIC);
	if (!ctx)
		return -ENOMEM;
	fc->s_iflags |= SB_I_CGROUPWB;
	ctx->ops = &bdev_sops;
```

### V3 · pseudo_fs_fill_super

定义 L40–67，窗口 L45–49，原字节 177，LF 5，TAB 5，SHA-256 短12 `dd14f76f78cf`。 [固定源行](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/libfs.c#L45-L49)

[VERIFIED mykernel/fs/vfs/libfs.c::pseudo_fs_fill_super]
```c
	s->s_maxbytes = MAX_LFS_FILESIZE;
	s->s_blocksize = PAGE_SIZE;
	// s->s_blocksize_bits = PAGE_SHIFT;
	s->s_magic = ctx->magic;
	s->s_op = ctx->ops ?: &simple_super_operations;
```

### V4 · shmem_fill_super

定义 L278–307，窗口 L291–294，原字节 118，LF 4，TAB 4，SHA-256 短12 `c82d596d4cb7`。 [固定源行](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/shmem.c#L291-L294)

[VERIFIED mykernel/fs/vfs/shmem.c::shmem_fill_super]
```c
	sb->s_maxbytes = MAX_LFS_FILESIZE;
	sb->s_blocksize = PAGE_SIZE;
	sb->s_magic = TMPFS_MAGIC;
	sb->s_op = &shmem_ops;
```

### V5 · simple_statfs

定义 L28–34，窗口 L30–33，原字节 104，LF 4，TAB 4，SHA-256 短12 `4e918b99bfd0`。 [固定源行](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/libfs.c#L30-L33)

[VERIFIED mykernel/fs/vfs/libfs.c::simple_statfs]
```c
	buf->f_type = dentry->d_sb->s_magic;
	buf->f_bsize = PAGE_SIZE;
	buf->f_namelen = NAME_MAX;
	return 0;
```

### V6 · shmem_statfs

定义 L159–176，窗口 L167–171，原字节 143，LF 5，TAB 8，SHA-256 短12 `13de5ad1c276`。 [固定源行](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/shmem.c#L167-L171)

[VERIFIED mykernel/fs/vfs/shmem.c::shmem_statfs]
```c
		buf->f_blocks = sbinfo->max_blocks;
	}
	if (sbinfo->max_inodes) {
		buf->f_files = sbinfo->max_inodes;
		buf->f_ffree = sbinfo->free_inodes;
```

## 固定金丝雀

旧配对的两条 time 原行在历史 source-master 均不命中。现行 direct master 与 time 的这两处各自同 Blob。分支身份由完整 ref、提交及树核定。

**time** · `refs/remotes/origin/time` · 提交 `a039d9803ade` · 树 `fa8d26ffa2cf`

c_flags · Blob `6019436417ad` · L41 · 原行摘要 `cbbe2a0a6613` · time 原行命中 true。
```text
	-m64 -mcmodel=kernel -fno-pie -fno-pic \
```

panic_cpu_read · Blob `2e9d5b195559` · L79 · 原行摘要 `fbc05cdd7f27` · time 原行命中 true。
```text
	this_cpu = smp_processor_id();
```

**direct_master** · `refs/remotes/origin/master` · 提交 `265f8a5a04cd` · 树 `6573fbc8756d`

c_flags · Blob `6019436417ad` · L41 · 原行摘要 `cbbe2a0a6613` · time 原行命中 true。
```text
	-m64 -mcmodel=kernel -fno-pie -fno-pic \
```

panic_cpu_read · Blob `2e9d5b195559` · L79 · 原行摘要 `fbc05cdd7f27` · time 原行命中 true。
```text
	this_cpu = smp_processor_id();
```

**historical_source_master** · `refs/heads/master` · 提交 `e8e60cd19540` · 树 `80e16693f6cf`

c_flags · Blob `69f129d529fe` · L40 · 原行摘要 `c507a180ec1d` · time 原行命中 false。
```text
	-m64 -mcmodel=large -fPIE \
```

panic_cpu_read · Blob `a66882bf491d` · L79 · 原行摘要 `274d8814828a` · time 原行命中 false。
```text
	this_cpu = raw_smp_processor_id();
```

## 14 个抽样格

边记录的源节点、目标节点、判定、零值原因和写数在两图各自携带。每案 E 的三笔写在该案路径记录单列。

| 案与边 | 方向 | 实际取数和边判定 | A 原格 | B 原格 |
|---|---|---|---|---|
| C02/e01 | E→B | 未取值，边判定 不适用，越过，穿越 1，写 0 | [A L2425](facts-and-boundaries.yaml#L2425) `f03f53e46079` | [B L2382](kernel-superblock-statfs-paths.dot#L2382) `b77874b18b99` |
| C02/e02 | B→WB | SBI_C02.max_blocks=64，边判定 真，越过，穿越 1，写 1 | [A L2426](facts-and-boundaries.yaml#L2426) `9faf2b10f1d9` | [B L2390](kernel-superblock-statfs-paths.dot#L2390) `3aa627a91fd4` |
| C02/e03 | B→I | SBI_C02.max_blocks=64，边判定 假，同源另一分支成立，穿越 0，写 0 | [A L2427](facts-and-boundaries.yaml#L2427) `8c35a19c7a6b` | [B L2398](kernel-superblock-statfs-paths.dot#L2398) `4e95f5b2c0e3` |
| C02/e04 | WB→I | SBI_C02.max_blocks=64，边判定 不适用，越过，穿越 1，写 0 | [A L2428](facts-and-boundaries.yaml#L2428) `f16d2c0a6860` | [B L2406](kernel-superblock-statfs-paths.dot#L2406) `6429c430b3c5` |
| C02/e05 | I→WI | SBI_C02.max_inodes=0，边判定 假，同源另一分支成立，穿越 0，写 0 | [A L2429](facts-and-boundaries.yaml#L2429) `ba31a325dec9` | [B L2414](kernel-superblock-statfs-paths.dot#L2414) `bd33d2d3abed` |
| C02/e06 | I→R | SBI_C02.max_inodes=0，边判定 真，越过，穿越 1，写 0 | [A L2430](facts-and-boundaries.yaml#L2430) `6704975b0c32` | [B L2422](kernel-superblock-statfs-paths.dot#L2422) `57d510dd4ba5` |
| C02/e07 | WI→R | 未取值，边判定 不适用，源节点未到达，穿越 0，写 0 | [A L2431](facts-and-boundaries.yaml#L2431) `f513a7038e9d` | [B L2430](kernel-superblock-statfs-paths.dot#L2430) `f8bed076dc7e` |
| C03/e01 | E→B | 未取值，边判定 不适用，越过，穿越 1，写 0 | [A L2433](facts-and-boundaries.yaml#L2433) `2b44637695d1` | [B L2383](kernel-superblock-statfs-paths.dot#L2383) `05d0da2b360d` |
| C03/e02 | B→WB | SBI_C03.max_blocks=0，边判定 假，同源另一分支成立，穿越 0，写 0 | [A L2434](facts-and-boundaries.yaml#L2434) `4aff6fee5312` | [B L2391](kernel-superblock-statfs-paths.dot#L2391) `d28f70ed29bf` |
| C03/e03 | B→I | SBI_C03.max_blocks=0，边判定 真，越过，穿越 1，写 0 | [A L2435](facts-and-boundaries.yaml#L2435) `e1b8829bebe6` | [B L2399](kernel-superblock-statfs-paths.dot#L2399) `07fb9d335084` |
| C03/e04 | WB→I | 未取值，边判定 不适用，源节点未到达，穿越 0，写 0 | [A L2436](facts-and-boundaries.yaml#L2436) `51bd705f58a1` | [B L2407](kernel-superblock-statfs-paths.dot#L2407) `a7da09e58535` |
| C03/e05 | I→WI | SBI_C03.max_inodes=17，边判定 真，越过，穿越 1，写 2 | [A L2437](facts-and-boundaries.yaml#L2437) `be434b2da9cf` | [B L2415](kernel-superblock-statfs-paths.dot#L2415) `973517930e0b` |
| C03/e06 | I→R | SBI_C03.max_inodes=17，边判定 假，同源另一分支成立，穿越 0，写 0 | [A L2438](facts-and-boundaries.yaml#L2438) `66a6b99f92df` | [B L2423](kernel-superblock-statfs-paths.dot#L2423) `c4658ae8c2b0` |
| C03/e07 | WI→R | SBI_C03.max_inodes/free_inodes=[17, 0]，边判定 不适用，越过，穿越 1，写 0 | [A L2439](facts-and-boundaries.yaml#L2439) `cbcce75eab5b` | [B L2431](kernel-superblock-statfs-paths.dot#L2431) `dacfe5023305` |

## 成品案步和汇总

| 案步 | A 行 / 原行摘要 | B 行 / 原行摘要 | 本例取数 |
|---|---|---|---|
| F01 | [A](facts-and-boundaries.yaml#L2377) `169393290436` | [B](kernel-superblock-statfs-paths.dot#L2344) `02f7bb2e1789` | 取数资格 ELIGIBLE，get_tree 0，共 14 笔直接赋值 |
| F02 | [A](facts-and-boundaries.yaml#L2378) `693481f27ba1` | [B](kernel-superblock-statfs-paths.dot#L2345) `69a0ff74a2b2` | 取数资格 ELIGIBLE，get_tree 0，共 14 笔直接赋值 |
| F03 | [A](facts-and-boundaries.yaml#L2379) `ccf084059690` | [B](kernel-superblock-statfs-paths.dot#L2346) `58e83f913326` | 取数资格 NO_CALLBACK，get_tree 0，共 16 笔直接赋值 |
| F04 | [A](facts-and-boundaries.yaml#L2380) `840e14ad0719` | [B](kernel-superblock-statfs-paths.dot#L2347) `ac7b3b8159ff` | 取数资格 ELIGIBLE，get_tree 0，共 13 笔直接赋值 |
| F05 | [A](facts-and-boundaries.yaml#L2381) `b849ddc2cf61` | [B](kernel-superblock-statfs-paths.dot#L2348) `f4b0a75f5b6a` | 取数资格 NOT_REACHED，get_tree -12，共 9 笔直接赋值 |
| F06 | [A](facts-and-boundaries.yaml#L2382) `2bd4015069fd` | [B](kernel-superblock-statfs-paths.dot#L2349) `66f09fc57df1` | 取数资格 NOT_REACHED，get_tree -12，共 3 笔直接赋值 |
| F07 | [A](facts-and-boundaries.yaml#L2383) `60e7ec4e8cc2` | [B](kernel-superblock-statfs-paths.dot#L2350) `60d9529febea` | 取数资格 NOT_REACHED，get_tree -12，共 12 笔直接赋值 |
| C01 | [A](facts-and-boundaries.yaml#L2385) `2752025c1766` | [B](kernel-superblock-statfs-paths.dot#L2352) `216431c4479a` | 写/变/等值/保留 3/3/0/13，返回 0 |
| C02 | [A](facts-and-boundaries.yaml#L2386) `c6e78db58dc3` | [B](kernel-superblock-statfs-paths.dot#L2353) `0c76d618487d` | 写/变/等值/保留 4/4/0/12，返回 0 |
| C03 | [A](facts-and-boundaries.yaml#L2387) `61ddd1a84d3a` | [B](kernel-superblock-statfs-paths.dot#L2354) `a2c1ab7f6dcd` | 写/变/等值/保留 5/4/1/11，返回 0 |
| C04 | [A](facts-and-boundaries.yaml#L2388) `c246fec86f86` | [B](kernel-superblock-statfs-paths.dot#L2355) `48f0a97503fd` | 写/变/等值/保留 6/6/0/10，返回 0 |
| C05 | [A](facts-and-boundaries.yaml#L2389) `9d4a5f3bbae8` | [B](kernel-superblock-statfs-paths.dot#L2356) `46b4176b24bb` | 写/变/等值/保留 3/3/0/13，返回 0 |
| C06 | [A](facts-and-boundaries.yaml#L2390) `91e63cc4012a` | [B](kernel-superblock-statfs-paths.dot#L2357) `952ba02cf9e5` | 写/变/等值/保留 6/4/2/10，返回 0 |
| P01.1 | [A](facts-and-boundaries.yaml#L2391) `54d9cdc4cbc5` | [B](kernel-superblock-statfs-paths.dot#L2358) `03531d03a370` | 写/变/等值/保留 6/6/0/10，返回 0 |
| P01.2 | [A](facts-and-boundaries.yaml#L2392) `aa2864431caf` | [B](kernel-superblock-statfs-paths.dot#L2359) `6e768d7ca006` | 写/变/等值/保留 3/0/3/13，返回 0 |
| P01.3 | [A](facts-and-boundaries.yaml#L2393) `322153545530` | [B](kernel-superblock-statfs-paths.dot#L2360) `7e18d0b51712` | 写/变/等值/保留 3/1/2/13，返回 0 |
| P01.4 | [A](facts-and-boundaries.yaml#L2394) `405ff65357ae` | [B](kernel-superblock-statfs-paths.dot#L2361) `457465fa001f` | 写/变/等值/保留 5/3/2/11，返回 0 |
| P02.1 | [A](facts-and-boundaries.yaml#L2395) `d4849a66cc81` | [B](kernel-superblock-statfs-paths.dot#L2362) `9bc386e5efc6` | 写/变/等值/保留 4/4/0/12，返回 0 |
| P02.2 | [A](facts-and-boundaries.yaml#L2396) `628a13d0fd9d` | [B](kernel-superblock-statfs-paths.dot#L2363) `5d16f3733edf` | 写/变/等值/保留 6/6/0/10，返回 0 |
| P02.3 | [A](facts-and-boundaries.yaml#L2397) `e1739d771e13` | [B](kernel-superblock-statfs-paths.dot#L2364) `85518a32f623` | 写/变/等值/保留 6/2/4/10，返回 0 |
| P02.4 | [A](facts-and-boundaries.yaml#L2398) `62b719b6c157` | [B](kernel-superblock-statfs-paths.dot#L2365) `c85467c79f0d` | 写/变/等值/保留 3/0/3/13，返回 0 |
| P02.5 | [A](facts-and-boundaries.yaml#L2399) `d2d13a4e5390` | [B](kernel-superblock-statfs-paths.dot#L2366) `022c36afd837` | 写/变/等值/保留 3/1/2/13，返回 0 |

| 分母 | 单案 | P01 | P02 | 全部 |
|---|---|---|---|---|
| 两路各自对象槽 | 96 | 64 | 80 | 240 |
| 两路各自写/变/等值/保留 | 27/24/3/69 | 17/10/7/47 | 22/13/9/58 | 66/47/19/174 |

每图格/正/零/穿越为 28/16/12/16，C02 与 C03 样本为 14/8/6/8。

## 原件与逐件复读

下列三件从同一实际发表提交取回，逐件与保存的活动 Contents、固定 Contents、API Blob 解码字节一致。

- C277 · 提交 `70b7e93051d2` · Blob `b83b372700b6` · SHA-256 `01d073fd97c1` · 44688 字节/514 LF。 [固定原件](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/lead/MYOS2-LEAD-002/277-kernel-superblock-statfs-contract.md#L1-L514)
- AD206 · 提交 `70b7e93051d2` · Blob `ae0f02fc76c5` · SHA-256 `5e1498cbae0d` · 43306 字节/468 LF。 [固定原件](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FS-TYPE-REGISTRY-206-review.md#L1-L468)
- K206 · 提交 `70b7e93051d2` · Blob `ddea29f27f3f` · SHA-256 `cbceca193066` · 9181 字节/154 LF。 [固定原件](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-19-fs-type-registry206-reviewed-superblock-statfs207.md#L1-L154)

I206 原笔 383 行，SHA-256 短12 `b44527d83335`，在 AD206 外层 L86–468 唯一字节命中。 两项签闭的原笔坐标 L318–319 实际映射到外层 L403–404。 [206 两项独立签闭](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FS-TYPE-REGISTRY-206-review.md#L403-L404)

六件沿各自 YAML 元数据及逐条机读出处回查使用点。A/B 行引用由实际字节按物理 LF 切片。历史导航分列，各冻结原行、引用内的字段路径和后决原行独立验证。

- [MANIFEST.md](MANIFEST.md) · 公约、首次 G00、三种金丝雀、正式发表三原件和账本。
- [kernel-superblock-statfs.md](kernel-superblock-statfs.md) · 表选择、调用界面、类型与常量、全部 22 案步消费位置。
- [facts-and-boundaries.yaml](facts-and-boundaries.yaml) · 活动语句、目标槽、A 路图和结果汇总。
- [kernel-superblock-statfs-paths.dot](kernel-superblock-statfs-paths.dot) · 同一固定输入的独立字段掩码、实体边、动作及终点。
- [deferred-findings.yaml](deferred-findings.yaml) · 冻结三栏、嵌入后决及八项补正，U206 七见证，U207 双路见证。
- [evidence.md](evidence.md) · 六窗逐字、两图的真实坐标和两路成品回查。

历史计数依次为 206 作者冻结 67/2/56、206 独审采纳 69/0/56，207 作者冻结 69/0/57。 [历史逐项](deferred-findings.yaml#L754-L878) · [新证据与授权门](deferred-findings.yaml#L1208)

具名作者 MYOS2-LEAD-002-CODEX-EXEC-67 · 01a28cb6-a8a5-79d3-895b-1aea941b8084 · gpt-6.2-sol / max · UNATTESTED。
