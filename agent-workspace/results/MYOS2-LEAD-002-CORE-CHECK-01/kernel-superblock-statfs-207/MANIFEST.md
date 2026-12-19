---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-SUPERBLOCK-STATFS-207
batch: 207
record_type: 成果清单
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
- agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
- agent-workspace/conventions.md
- agent-workspace/tasks/00-gpt-task-protocol-v2.md
- agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md
- agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md
- snapshots/window-206-210/owner-resume.bound.json
- snapshots/window-206-210/resume-check.json
- snapshots/window-206-210/round-207/dispatches/author.json
- snapshots/window-206-210/round-207/package.json
- snapshots/window-206-210/work-207/author/read-ledger.json
- snapshots/window-206-210/round-207/author-g00/verified.json
- snapshots/window-206-210/round-206/after-lead/objects/verified.json
- snapshots/window-206-210/round-207/author-g00/marker-ledger.json
- snapshots/window-206-210/round-207/author-g00/pr-16/pull.json
- snapshots/window-206-210/round-207/author-g00/pr-17/pull.json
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
  WO:
    path: agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
    commit_short12: 70b7e93051d2
    blob_short12: ddc6117ded77
    sha256_short12: 199d80aca4e3
    bytes: 90690
    LF: 610
    channel: 固定 Git 对象
  CV:
    path: agent-workspace/conventions.md
    commit_short12: 70b7e93051d2
    blob_short12: ca21465d1319
    sha256_short12: 78cf52c177ed
    bytes: 6041
    LF: 63
    channel: 固定 Git 对象
  PRO:
    path: agent-workspace/tasks/00-gpt-task-protocol-v2.md
    commit_short12: 70b7e93051d2
    blob_short12: ebb0e304cf48
    sha256_short12: 3a38f239f4a8
    bytes: 10239
    LF: 117
    channel: 固定 Git 对象
  RETRY:
    path: agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md
    commit_short12: 70b7e93051d2
    blob_short12: 2dd70d822b3b
    sha256_short12: a60f26834a71
    bytes: 6281
    LF: 79
    channel: 固定 Git 对象
  RELAY:
    path: agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md
    commit_short12: 70b7e93051d2
    blob_short12: 5f2b12f75534
    sha256_short12: 078c013e797e
    bytes: 4714
    LF: 59
    channel: 固定 Git 对象
  OWNER:
    path: snapshots/window-206-210/owner-resume.bound.json
    sha256_short12: fac445574896
    bytes: 1722
    LF: 42
    channel: 本机私有原件
  RESUME:
    path: snapshots/window-206-210/resume-check.json
    sha256_short12: 68e09b988e66
    bytes: 3284
    LF: 73
    channel: 本机私有原件
  DISPATCH:
    path: snapshots/window-206-210/round-207/dispatches/author.json
    sha256_short12: 7ec003c224e3
    bytes: 641
    LF: 17
    channel: 本机私有原件
  PACKAGE:
    path: snapshots/window-206-210/round-207/package.json
    sha256_short12: cba8a008b331
    bytes: 461
    LF: 14
    channel: 本机私有原件
  READ:
    path: snapshots/window-206-210/work-207/author/read-ledger.json
    sha256_short12: 005786fbf173
    bytes: 19453
    LF: 699
    channel: 本机私有原件
  G00:
    path: snapshots/window-206-210/round-207/author-g00/verified.json
    sha256_short12: 9e285ed335e5
    bytes: 4144
    LF: 210
    channel: 本机私有原件
  GLEAD:
    path: snapshots/window-206-210/round-206/after-lead/objects/verified.json
    sha256_short12: 01fc1141362d
    bytes: 1083
    LF: 36
    channel: 本机私有原件
  MARKERS:
    path: snapshots/window-206-210/round-207/author-g00/marker-ledger.json
    sha256_short12: 0c07e4c4d1b9
    bytes: 112301
    LF: 1244
    channel: 本机私有原件
  RAW16:
    path: snapshots/window-206-210/round-207/author-g00/pr-16/pull.json
    sha256_short12: 569cbffd7655
    bytes: 104265
    LF: 363
    channel: 本机私有原件
  RAW17:
    path: snapshots/window-206-210/round-207/author-g00/pr-17/pull.json
    sha256_short12: 527ffdb6275d
    bytes: 104316
    LF: 363
    channel: 本机私有原件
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
  - 406
  - 428
  sha256_short12: 96db3ad9f869
  bytes: 3650
  LF: 23
  kind: 使用点
  used_for: 发令、范围与历史边界
- source: C277
  lines:
  - 452
  - 475
  sha256_short12: cb96391bea26
  bytes: 5811
  LF: 24
  kind: 使用点
  used_for: 技术范围及分母
- source: C277
  lines:
  - 478
  - 514
  sha256_short12: 098bf4db5f95
  bytes: 10062
  LF: 37
  kind: 使用点
  used_for: 金丝雀、P6、六件及闸门
- source: AD206
  lines:
  - 59
  - 86
  sha256_short12: 8a3759c05888
  bytes: 1790
  LF: 28
  kind: 使用点
  used_for: 具名裁定、已闭两条、实际回读与嵌入原笔
- source: I206
  lines:
  - 318
  - 319
  sha256_short12: 6b6f5ae54faf
  bytes: 172
  LF: 2
  kind: 使用点
  used_for: 独审原笔两条关闭
- source: I206
  lines:
  - 375
  - 383
  sha256_short12: 3827393a5e8b
  bytes: 1182
  LF: 9
  kind: 使用点
  used_for: U206、最终裁定和签署
- source: K206
  lines:
  - 59
  - 77
  sha256_short12: 7f42522f8157
  bytes: 490
  LF: 19
  kind: 使用点
  used_for: 发布采纳、实际后继与窗口
- source: K206
  lines:
  - 81
  - 105
  sha256_short12: 02846719aed9
  bytes: 1511
  LF: 25
  kind: 使用点
  used_for: 首次发令、前序讨论与窗口
- source: WO
  lines:
  - 603
  - 610
  sha256_short12: c96a36548cfc
  bytes: 2985
  LF: 8
  kind: 使用点
  used_for: Owner 原第31条与分工
- source: WO
  lines:
  - 595
  - 596
  sha256_short12: 6ab046c3bf48
  bytes: 529
  LF: 2
  kind: 使用点
  used_for: 五批暂停条件与记录
- source: CV
  lines:
  - 6
  - 6
  sha256_short12: 35a326e1d050
  bytes: 196
  LF: 1
  kind: 使用点
  used_for: 公约开工原句
- source: PRO
  lines:
  - 14
  - 32
  sha256_short12: 1e67c0aa6291
  bytes: 1566
  LF: 19
  kind: 使用点
  used_for: P1 和 P2
- source: PRO
  lines:
  - 55
  - 95
  sha256_short12: d45e1b21cefa
  bytes: 3405
  LF: 41
  kind: 使用点
  used_for: P6 至 P10
- source: PRO
  lines:
  - 97
  - 113
  sha256_short12: cc7535095466
  bytes: 1674
  LF: 17
  kind: 使用点
  used_for: P11 至 P13
- source: RETRY
  lines:
  - 40
  - 59
  sha256_short12: eb3063c97a79
  bytes: 1871
  LF: 20
  kind: 使用点
  used_for: 安全重试、回读与旧树保护
- source: RETRY
  lines:
  - 74
  - 74
  sha256_short12: 5b7332ae86e9
  bytes: 289
  LF: 1
  kind: 使用点
  used_for: 重试原句
- source: RELAY
  lines:
  - 26
  - 41
  sha256_short12: 5f98ed581015
  bytes: 1760
  LF: 16
  kind: 使用点
  used_for: 仓库正文和双向短入口
- source: OWNER
  lines:
  - 2
  - 17
  sha256_short12: f602e3db846b
  bytes: 518
  LF: 16
  kind: 使用点
  used_for: 恢复动议、原生源轮和 211 停点
- source: RESUME
  lines:
  - 2
  - 9
  sha256_short12: e770568b3ae5
  bytes: 522
  LF: 8
  kind: 使用点
  used_for: 交接生效和恢复依据
- source: DISPATCH
  lines:
  - 2
  - 16
  sha256_short12: acdc7a91783c
  bytes: 637
  LF: 15
  kind: 使用点
  used_for: 本人原生作者绑定
- source: PACKAGE
  lines:
  - 1
  - 14
  sha256_short12: cba8a008b331
  bytes: 461
  LF: 14
  kind: 使用点
  used_for: 实际六件及批号
- source: READ
  lines:
  - 1
  - 8
  sha256_short12: 5f9ca60dc119
  bytes: 230
  LF: 8
  kind: 使用点
  used_for: 本人 28 项读账身份
- source: G00
  lines:
  - 2
  - 65
  sha256_short12: b39cffa554ff
  bytes: 1545
  LF: 64
  kind: 使用点
  used_for: 本人首次真实四 ref、两 PR、全部分页至空
- source: G00
  lines:
  - 185
  - 210
  sha256_short12: 1bacfd64f80d
  bytes: 683
  LF: 26
  kind: 使用点
  used_for: 真实回执索引、锁和结果目录前置
- source: GLEAD
  lines:
  - 2
  - 32
  sha256_short12: eef3014ce51c
  bytes: 1039
  LF: 31
  kind: 使用点
  used_for: 前轮实际发表回读对象
- source: MARKERS
  lines:
  - 2
  - 1243
  sha256_short12: 7e2bdc763e4c
  bytes: 112297
  LF: 1242
  kind: 导航
  used_for: 首次 G00 的 positive 完整标记组
- source: MARKERS
  lines:
  - 484
  - 1243
  sha256_short12: 8008880549d6
  bytes: 66908
  LF: 760
  kind: 导航
  used_for: 首次 G00 的 negative 完整标记组
- source: RAW16
  lines:
  - 15
  - 15
  sha256_short12: 75ddeb2e919d
  bytes: 19
  LF: 1
  kind: 使用点
  used_for: 首次 G00 原 PR state
- source: RAW16
  lines:
  - 350
  - 350
  sha256_short12: 8719f19c227b
  bytes: 18
  LF: 1
  kind: 使用点
  used_for: 首次 G00 原 PR draft
- source: RAW17
  lines:
  - 15
  - 15
  sha256_short12: 75ddeb2e919d
  bytes: 19
  LF: 1
  kind: 使用点
  used_for: 首次 G00 原 PR state
- source: RAW17
  lines:
  - 350
  - 350
  sha256_short12: c203173c360c
  bytes: 17
  LF: 1
  kind: 使用点
  used_for: 首次 G00 原 PR draft
- source: TC1
  lines:
  - 41
  - 41
  sha256_short12: cbbe2a0a6613
  bytes: 42
  LF: 1
  kind: 使用点
  used_for: 分支金丝雀原行
- source: TC2
  lines:
  - 79
  - 79
  sha256_short12: fbc05cdd7f27
  bytes: 32
  LF: 1
  kind: 使用点
  used_for: 分支金丝雀原行
- source: MC1
  lines:
  - 41
  - 41
  sha256_short12: cbbe2a0a6613
  bytes: 42
  LF: 1
  kind: 使用点
  used_for: 分支金丝雀原行
- source: MC2
  lines:
  - 79
  - 79
  sha256_short12: fbc05cdd7f27
  bytes: 32
  LF: 1
  kind: 使用点
  used_for: 分支金丝雀原行
- source: HC1
  lines:
  - 40
  - 40
  sha256_short12: c507a180ec1d
  bytes: 29
  LF: 1
  kind: 使用点
  used_for: 分支金丝雀原行
- source: HC2
  lines:
  - 79
  - 79
  sha256_short12: 274d8814828a
  bytes: 36
  LF: 1
  kind: 使用点
  used_for: 分支金丝雀原行
history_ids:
- CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-01
- CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-02
- MyOS2:205:U205-01
- MyOS2:206:U206-01
- MyOS2:207:U207-01
source_quote_links:
  V1: evidence.md#L1292-L1296
  V2: evidence.md#L1305-L1309
  V3: evidence.md#L1318-L1322
  V4: evidence.md#L1331-L1334
  V5: evidence.md#L1343-L1346
  V6: evidence.md#L1355-L1359
startup_selfcheck_quote: 2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。
branch_canary_quotes:
  time:
    ref: refs/remotes/origin/time
    commit_short12: a039d9803ade
    tree_short12: fa8d26ffa2cf
    c_flags:
      file:
        path: mykernel/scripts/options_flags.cmake
        commit_short12: a039d9803ade
        blob_short12: 6019436417ad
        sha256_short12: 67d64e8ae02f
        bytes: 2658
        LF: 84
        channel: 固定 Git 对象
      line:
        source: TC1
        lines:
        - 41
        - 41
        sha256_short12: cbbe2a0a6613
        bytes: 42
        LF: 1
        kind: 使用点
        used_for: 分支金丝雀原字节
      quoted_line: "\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\"
      time_line_match: true
      same_blob_as_time: true
    panic_cpu_read:
      file:
        path: mykernel/debug/panic.c
        commit_short12: a039d9803ade
        blob_short12: 2e9d5b195559
        sha256_short12: 08104a5fa836
        bytes: 6472
        LF: 213
        channel: 固定 Git 对象
      line:
        source: TC2
        lines:
        - 79
        - 79
        sha256_short12: fbc05cdd7f27
        bytes: 32
        LF: 1
        kind: 使用点
        used_for: 分支金丝雀原字节
      quoted_line: "\tthis_cpu = smp_processor_id();"
      time_line_match: true
      same_blob_as_time: true
  direct_master:
    ref: refs/remotes/origin/master
    commit_short12: 265f8a5a04cd
    tree_short12: 6573fbc8756d
    c_flags:
      file:
        path: mykernel/scripts/options_flags.cmake
        commit_short12: 265f8a5a04cd
        blob_short12: 6019436417ad
        sha256_short12: 67d64e8ae02f
        bytes: 2658
        LF: 84
        channel: 固定 Git 对象
      line:
        source: MC1
        lines:
        - 41
        - 41
        sha256_short12: cbbe2a0a6613
        bytes: 42
        LF: 1
        kind: 使用点
        used_for: 分支金丝雀原字节
      quoted_line: "\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\"
      time_line_match: true
      same_blob_as_time: true
    panic_cpu_read:
      file:
        path: mykernel/debug/panic.c
        commit_short12: 265f8a5a04cd
        blob_short12: 2e9d5b195559
        sha256_short12: 08104a5fa836
        bytes: 6472
        LF: 213
        channel: 固定 Git 对象
      line:
        source: MC2
        lines:
        - 79
        - 79
        sha256_short12: fbc05cdd7f27
        bytes: 32
        LF: 1
        kind: 使用点
        used_for: 分支金丝雀原字节
      quoted_line: "\tthis_cpu = smp_processor_id();"
      time_line_match: true
      same_blob_as_time: true
  historical_source_master:
    ref: refs/heads/master
    commit_short12: e8e60cd19540
    tree_short12: 80e16693f6cf
    c_flags:
      file:
        path: mykernel/scripts/options_flags.cmake
        commit_short12: e8e60cd19540
        blob_short12: 69f129d529fe
        sha256_short12: fb42dce04a4a
        bytes: 2546
        LF: 78
        channel: 固定 Git 对象
      line:
        source: HC1
        lines:
        - 40
        - 40
        sha256_short12: c507a180ec1d
        bytes: 29
        LF: 1
        kind: 使用点
        used_for: 分支金丝雀原字节
      quoted_line: "\t-m64 -mcmodel=large -fPIE \\"
      time_line_match: false
      same_blob_as_time: false
    panic_cpu_read:
      file:
        path: mykernel/debug/panic.c
        commit_short12: e8e60cd19540
        blob_short12: a66882bf491d
        sha256_short12: 45f2862ffa29
        bytes: 6476
        LF: 213
        channel: 固定 Git 对象
      line:
        source: HC2
        lines:
        - 79
        - 79
        sha256_short12: 274d8814828a
        bytes: 36
        LF: 1
        kind: 使用点
        used_for: 分支金丝雀原字节
      quoted_line: "\tthis_cpu = raw_smp_processor_id();"
      time_line_match: false
      same_blob_as_time: false
actual_first_G00:
  at: '2026-12-19T13:12:35+08:00'
  result: PASS
  author_task_id: 01a28cb6-a8a5-79d3-895b-1aea941b8084
  owner_authorization_turn: 01a28c78-1aae-7d20-a741-3d4dbc5552d9
  refs:
    lead: 70b7e93051d2
    exec: f0a53e9be8cc
    time: a039d9803ade
    master: 265f8a5a04cd
  prs:
    '16':
      body_utf16_length: 65532
      body_fingerprint: 3c8e3dd980873053
      pages:
        issue-comments:
        - 44
        - 0
        inline-comments:
        - 0
        reviews:
        - 1
        - 0
      counts:
        issue-comments: 44
        inline-comments: 0
        reviews: 1
      fourfield_fingerprint: 4749e79485686552
      head_short12: 70b7e93051d2
      base_branch: master
      base_metadata_short12: de3bb1df906a
      actual_direct_master_short12: 265f8a5a04cd
      state: OPEN_READY
    '17':
      body_utf16_length: 65507
      body_fingerprint: e242a2cbaab799f2
      pages:
        issue-comments:
        - 100
        - 100
        - 100
        - 100
        - 15
        - 0
        inline-comments:
        - 0
        reviews:
        - 30
        - 0
      counts:
        issue-comments: 415
        inline-comments: 0
        reviews: 30
      fourfield_fingerprint: 492690f9d033fc8d
      head_short12: f0a53e9be8cc
      base_branch: master
      base_metadata_short12: de3bb1df906a
      actual_direct_master_short12: 265f8a5a04cd
      state: OPEN_DRAFT
  non_tree_entries:
    lead: 2010
    exec: 2566
    time: 1107
    master: 1256
  release_comment: https://github.com/08822407d/MyOS2/pull/17#issuecomment-7861361951
  lead_navigation: https://github.com/08822407d/MyOS2/pull/16#issuecomment-7861363664
  positive_exactly_one: 480
  negative_zero_hits: 758
  author_delivery_marker_hits: 0
  publisher_lock_free: true
  six_result_paths_absent_then: true
  prior_discussion_equal: true
  contract_blob_short12: b83b372700b6
G01_G03: STATIC_SELF_CHECK_PASS
guidance_read:
  project_entries: 16
  total_entries: 28
  segments_confirmed: 13
  final_original_line: 572
  MA: 1.1-r10.359
  mnemosyne_scope: 局部接收与命名
  receipt:
    path: snapshots/window-206-210/work-207/author/read-ledger.json
    sha256_short12: 005786fbf173
    bytes: 19453
    LF: 699
    channel: 本机私有原件
self_check:
  verified_claims: 6
  quotes_reconfirmed: 6
  downgraded_to_inferred: 0
P1_count_by_file:
  MANIFEST.md: 0
  kernel-superblock-statfs.md: 0
  facts-and-boundaries.yaml: 0
  kernel-superblock-statfs-paths.dot: 0
  deferred-findings.yaml: 0
  evidence.md: 0
P9_static_correspondence:
  1: PASS · 逐件 P1 扫描
  2: PASS · 定义内逐字六窗
  3: PASS · 顶层与逐条来源、同批文件和嵌入原件
  4: PASS · 实际行数与原字节行段
  5: PASS · 6/6/0
  6: PASS · 外部技术主张 0，内部检索句柄 0
  7: 静态已核 · 历史分支两点可区分。现行 direct 两点与 time 同 Blob，由实际 ref、提交及树区分
  8: PASS · 公约原句和本人混合读通道
  9: PASS（本批固定符号定位） · 类型/表/函数/宏已复开
  10: NOT_APPLICABLE · 无改动块或补丁
  11: PASS · 运行状态及阶段限词
  12: NOT_APPLICABLE · 正常六件
  13: PASS · 六个约定窗口齐全
P1_to_P13:
  P1: 短12 定位。静态扫描六件中连续 40 位十六进制、私有绝对路径和敏感字样为零。
  P2: 六个定义内短窗在证据件各出现一次。每段含原 LF、TAB 与空格。
  P3: 分别重取本件固定 Git 对象、嵌入原笔及授权本地原件，核来源路径和同批链接。
  P4: 原文件行数、物理行端点、含行尾摘要和字节长度逐条匹配。
  P5: 正文只消费固定仓内来源和现场业务回执，外部技术结论数为零。
  P6: 按成品计六个标签，并逐一重开原 Blob，复核 6/6/0。
  P7: 每个值限定于固定源码和具名夹具。活动对象、运行和 ABI 证据入待证项。
  P8: 新六件使用 207 唯一目录。前题裁定与冻结行保留，历史补正按原件索引。
  P9: 静态对应检查见下表。完整本地 P9 为 NOT_RUN。
  P10: 交付为文档、YAML 和 DOT，代码件、改动块及补丁检查不适用。
  P11: 历史结果仅用于边界、冻结状态、原笔和旧见证的引用。
  P12: 正常六件交回，降级聊天围栏不适用。
  P13: 署名来自本人原生绑定，客户端档位 gpt-6.2-sol / max，后台 UNATTESTED。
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
disposition_counts:
  columns:
  - 已闭文档
  - 开放文档
  - 技术待证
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
  D207_author_closed: []
  D00_206: []
  D00_207: PENDING_INDEPENDENT_REVIEW
  D207_unique_ids: 126
  carry_forward_total: 125
F_initialization_direct_writes:
  F01: 14
  F02: 14
  F03: 16
  F04: 13
  F05: 9
  F06: 3
  F07: 12
F_direct_assignment_total: 81
file_versions_except_manifest:
  facts-and-boundaries.yaml:
    sha256_short12: 2ab537cf8d17
    bytes: 227081
    LF: 2452
    blob_short12: f06b2acff7a7
  kernel-superblock-statfs-paths.dot:
    sha256_short12: bdfa5e6214b2
    bytes: 236315
    LF: 2435
    blob_short12: 6cfcfdb6a9ce
  deferred-findings.yaml:
    sha256_short12: 1e38ed4e0226
    bytes: 588021
    LF: 1328
    blob_short12: 52d13a9cc2a1
  evidence.md:
    sha256_short12: 1095eef85560
    bytes: 44013
    LF: 1478
    blob_short12: 1aecb722bba6
  kernel-superblock-statfs.md:
    sha256_short12: 64758fe8a4bd
    bytes: 50359
    LF: 2080
    blob_short12: 2ce5090fcf1f
owner_decisions_requested_now: []
write_retry_log:
  author_remote_write_requests: 0
  write_retries: 0
  git_writes: 0
  note: 首次 G00 的远端读由授权原工具完成，唯一发表人保留发表与后置核验账
usage:
  tokens_at_freeze: UNAVAILABLE_IN_AUTHOR_FIXED_INPUTS
  shared_allowance_and_reset: UNAVAILABLE_IN_AUTHOR_FIXED_INPUTS
  billing: 现有订阅
---

# 第 207 批成果清单

按 277 号合同完成 7 组绑定夹具、6 个报告单案及 9 个缓冲复用步。块设备表的统计槽为零；两种报告器都写 4096 和 255，magic 和容量由各自固定源写点决定。报告组两路各得 66 写、47 变、19 等值写、174 保留槽。

- [MANIFEST.md](MANIFEST.md) · 作者、首次 G00、文件版本、P1/P6 与阶段边界
- [kernel-superblock-statfs.md](kernel-superblock-statfs.md) · 给维护者的说明、全部 F、C、P 案的结果和向量
- [facts-and-boundaries.yaml](facts-and-boundaries.yaml) · 语句顺序的赋值轨迹、类型、全槽与结构化 A 图
- [kernel-superblock-statfs-paths.dot](kernel-superblock-statfs-paths.dot) · 字段覆盖独算、全槽结果及实体有向 B 图
- [deferred-findings.yaml](deferred-findings.yaml) · 125 条冻结与具名后决、8 条旧字段补正、新待证
- [evidence.md](evidence.md) · 六个逐字窗、固定来源、两图取数与交叉抽样

首次 G00 于上海时间 2026-12-19T13:12:35+08:00 通过。发布基点 `70b7e93051d2`，执行父 `f0a53e9be8cc`，两 PR 的讨论分页均到空页。实际发表和本人 G04 待办，独立裁定 PENDING_INDEPENDENT_REVIEW。

| 分组 | 目标槽 | 每路写/变/等值/保留 |
|---|---:|---|
| C | 96 | 27/24/3/69 |
| P01 | 64 | 17/10/7/47 |
| P02 | 80 | 22/13/9/58 |
| all | 240 | 66/47/19/174 |

F 组为 81 笔直接赋值，另记两笔夹具写。 每图为 28/16/12/16 格/正/零/穿越，抽样各为 14/8/6/8。

206 作者冻结 67/2/56，206 具名独审闭合两项后为 69/0/56。207 新登记 U207-01 后作者冻结 69/0/57，合计 126 个唯一 ID。完整本地 P9 和项目运行均为 NOT_RUN。

| P9 条次 | 静态对应检查 |
|---:|---|
| 1 | PASS · 逐件 P1 扫描 |
| 2 | PASS · 定义内逐字六窗 |
| 3 | PASS · 顶层与逐条来源、同批文件和嵌入原件 |
| 4 | PASS · 实际行数与原字节行段 |
| 5 | PASS · 6/6/0 |
| 6 | PASS · 外部技术主张 0，内部检索句柄 0 |
| 7 | 静态已核 · 历史分支两点可区分。现行 direct 两点与 time 同 Blob，由实际 ref、提交及树区分 |
| 8 | PASS · 公约原句和本人混合读通道 |
| 9 | PASS（本批固定符号定位） · 类型/表/函数/宏已复开 |
| 10 | NOT_APPLICABLE · 无改动块或补丁 |
| 11 | PASS · 运行状态及阶段限词 |
| 12 | NOT_APPLICABLE · 正常六件 |
| 13 | PASS · 六个约定窗口齐全 |

投入为现有订阅。作者本轮可访问的固定证据未提供令牌分项及共享额度重置点。
