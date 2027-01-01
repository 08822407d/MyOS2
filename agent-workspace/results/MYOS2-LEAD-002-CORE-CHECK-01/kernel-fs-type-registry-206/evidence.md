---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-FS-TYPE-REGISTRY-206
batch: 206
record_type: 定义体五窗、图的实际取数及勘误证据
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
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-CPU-CAPABILITY-WORDS-204-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DENTRY-TYPE-STATE-205-review.md
- snapshots/window-206-210/round-206/dispatches/author.json
- agent-workspace/lead/MYOS2-LEAD-002/275-kernel-dentry-type-state-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/276-kernel-fs-type-registry-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-15-dentry-type-state205-reviewed-fs-type-registry206.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/deferred-findings.yaml
- mykernel/fs/vfs/dcache.c
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/evidence.md
- mykernel/include/linux/fs/fs.h
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/kernel-dentry-type-state.md
- snapshots/window-201-205/round-204/reviewer-notes/original.md
- snapshots/window-201-205/round-205/reviewer-notes/original.md
- mykernel/lib/list/double_list.h
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/MANIFEST.md
- mykernel/scripts/options_flags.cmake
- mykernel/scripts/options_flags.cmake
- snapshots/window-206-210/owner-resume.bound.json
- agent-workspace/tasks/00-gpt-task-protocol-v2.md
- mykernel/fs/vfs/filesystems.c
- mykernel/include/uapi/linux/stat.h
- mykernel/lib/string/string.c
- agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
source_versions:
  AD204:
    path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-CPU-CAPABILITY-WORDS-204-review.md
    commit_short12: 53e9f690119e
    blob_short12: c3b0f8cdbf09
    sha256_short12: e4804767d7a2
    bytes: 44838
    LF: 395
    physical_lines: 395
    channel: Git 固定对象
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
  C275:
    path: agent-workspace/lead/MYOS2-LEAD-002/275-kernel-dentry-type-state-contract.md
    commit_short12: 53e9f690119e
    blob_short12: 7dd1722e9a0c
    sha256_short12: 92554b1c1a81
    bytes: 73236
    LF: 393
    physical_lines: 393
    channel: Git 固定对象
  C276:
    path: agent-workspace/lead/MYOS2-LEAD-002/276-kernel-fs-type-registry-contract.md
    commit_short12: ab7c231e3cc5
    blob_short12: cd72fcbdaccf
    sha256_short12: b23369e45de0
    bytes: 73896
    LF: 557
    physical_lines: 557
    channel: Git 固定对象
  CP205:
    path: agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-15-dentry-type-state205-reviewed-fs-type-registry206.md
    commit_short12: ab7c231e3cc5
    blob_short12: 31c3a20e44ca
    sha256_short12: 593429d44a17
    bytes: 9604
    LF: 161
    physical_lines: 161
    channel: Git 固定对象
  D204:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/deferred-findings.yaml
    commit_short12: 37f4f7283f87
    blob_short12: 0c80e8b70623
    sha256_short12: 0ac02c128bf1
    bytes: 121409
    LF: 159
    physical_lines: 159
    channel: Git 固定对象
  D205:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/deferred-findings.yaml
    commit_short12: 8a36a195b4bd
    blob_short12: 5c86e7df9055
    sha256_short12: 617f39ab4f3c
    bytes: 198741
    LF: 167
    physical_lines: 167
    channel: Git 固定对象
  DC:
    path: mykernel/fs/vfs/dcache.c
    commit_short12: a039d9803ade
    blob_short12: eca8e13627fa
    sha256_short12: c6d0e71c1642
    bytes: 10660
    LF: 424
    physical_lines: 424
    channel: Git 固定对象
  E205:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/evidence.md
    commit_short12: 8a36a195b4bd
    blob_short12: bc5d7b16263d
    sha256_short12: d50c51b07e9a
    bytes: 359608
    LF: 299
    physical_lines: 299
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
  I204:
    path: snapshots/window-201-205/round-204/reviewer-notes/original.md
    commit_short12: null
    blob_short12: null
    sha256_short12: f998758c71dc
    bytes: 40402
    LF: 307
    physical_lines: 307
    channel: 本机保存原件
  I205:
    path: snapshots/window-201-205/round-205/reviewer-notes/original.md
    commit_short12: null
    blob_short12: null
    sha256_short12: 3536dbbc42e1
    bytes: 44777
    LF: 408
    physical_lines: 408
    channel: 本机保存原件
  LIST:
    path: mykernel/lib/list/double_list.h
    commit_short12: a039d9803ade
    blob_short12: 6e3e1aa8e724
    sha256_short12: b6922e81da76
    bytes: 19400
    LF: 694
    physical_lines: 695
    channel: Git 固定对象
  M205:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/MANIFEST.md
    commit_short12: 8a36a195b4bd
    blob_short12: f507e83def3f
    sha256_short12: dec40fb8fa06
    bytes: 58342
    LF: 122
    physical_lines: 122
    channel: Git 固定对象
  OPTM:
    path: mykernel/scripts/options_flags.cmake
    commit_short12: 265f8a5a04cd
    blob_short12: 6019436417ad
    sha256_short12: 67d64e8ae02f
    bytes: 2658
    LF: 84
    physical_lines: 85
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
  PRO:
    path: agent-workspace/tasks/00-gpt-task-protocol-v2.md
    commit_short12: 53e9f690119e
    blob_short12: ebb0e304cf48
    sha256_short12: 3a38f239f4a8
    bytes: 10239
    LF: 117
    physical_lines: 117
    channel: Git 固定对象
  REG:
    path: mykernel/fs/vfs/filesystems.c
    commit_short12: a039d9803ade
    blob_short12: 274becc81cbb
    sha256_short12: d2f6eb8f4b0c
    bytes: 3827
    LF: 152
    physical_lines: 153
    channel: Git 固定对象
  STAT:
    path: mykernel/include/uapi/linux/stat.h
    commit_short12: a039d9803ade
    blob_short12: b5e64e382942
    sha256_short12: 87110b99a8a1
    bytes: 7595
    LF: 188
    physical_lines: 189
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
  205_original_mapping:
    offset: 86
    original_physical_lines:
    - 1
    - 408
    outer_physical_lines:
    - 87
    - 494
    unique_byte_matches: 1
    original:
      path: snapshots/window-201-205/round-205/reviewer-notes/original.md
      commit_short12: null
      blob_short12: null
      sha256_short12: 3536dbbc42e1
      bytes: 44777
      LF: 408
      physical_lines: 408
      channel: 本机保存原件
    outer:
      path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DENTRY-TYPE-STATE-205-review.md
      commit_short12: ab7c231e3cc5
      blob_short12: 3c65bd5eecca
      sha256_short12: 8a90d44d82a4
      bytes: 49339
      LF: 494
      physical_lines: 494
      channel: Git 固定对象
    signed_by: MYOS2-LEAD-002-CODEX-REVIEW-205
    reviewer_task_id: 01a278cd-8f9a-7543-be37-4a50658e4211
    adopted_by: MYOS2-A-X16
    reviewer_signature:
      source: I205
      lines:
      - 408
      - 408
      sha256_short12: 8d666c000e53
      bytes: 156
      LF: 1
      used_for: 原笔末署
    published_signature:
      source: AD205
      lines:
      - 494
      - 494
      sha256_short12: 8d666c000e53
      bytes: 156
      LF: 1
      used_for: 发表外层末署
  204_original_mapping:
    offset: 88
    original_physical_lines:
    - 1
    - 307
    outer_physical_lines:
    - 89
    - 395
    unique_byte_matches: 1
    original:
      path: snapshots/window-201-205/round-204/reviewer-notes/original.md
      commit_short12: null
      blob_short12: null
      sha256_short12: f998758c71dc
      bytes: 40402
      LF: 307
      physical_lines: 307
      channel: 本机保存原件
    outer:
      path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-CPU-CAPABILITY-WORDS-204-review.md
      commit_short12: 53e9f690119e
      blob_short12: c3b0f8cdbf09
      sha256_short12: e4804767d7a2
      bytes: 44838
      LF: 395
      physical_lines: 395
      channel: Git 固定对象
    signed_by: MYOS2-LEAD-002-CODEX-REVIEW-204
    reviewer_task_id: 01a2788d-d435-7351-be26-848a5491338e
    adopted_by: MYOS2-A-X16
    reviewer_signature:
      source: I204
      lines:
      - 307
      - 307
      sha256_short12: 1e00c1cbc889
      bytes: 180
      LF: 1
      used_for: 原笔末署
    published_signature:
      source: AD204
      lines:
      - 395
      - 395
      sha256_short12: 1e00c1cbc889
      bytes: 180
      LF: 1
      used_for: 发表外层末署
  adopted_205_basis:
    source: AD205
    lines:
    - 75
    - 87
    sha256_short12: 03ed89b0f244
    bytes: 1575
    LF: 13
    used_for: 205 主线采纳、文档退回和署名
  prior_checkpoint:
    source: CP205
    lines:
    - 78
    - 101
    sha256_short12: d021755464b1
    bytes: 2012
    LF: 24
    used_for: 205 已完成、206 在原发令点 HOLD、本窗恢复前的时点
  r1_definition:
    source: C275
    lines:
    - 362
    - 362
    sha256_short12: 38aedd83bea0
    bytes: 617
    LF: 1
    used_for: 被退回的逐件直接来源要求
  r1_review_criteria:
    source: I205
    lines:
    - 197
    - 215
    sha256_short12: 038f87543f3d
    bytes: 4997
    LF: 19
    used_for: 205 独审九笔与判闭条件
  r2_review_criteria:
    source: I205
    lines:
    - 217
    - 230
    sha256_short12: ec19452122d6
    bytes: 2055
    LF: 14
    used_for: 205 独审 R205-02 原状态和判闭条件
  r1_current_contract:
    source: C276
    lines:
    - 475
    - 493
    sha256_short12: f31de63ea65c
    bytes: 9531
    LF: 19
    used_for: 本次范围及定点补正判闭
  r2_current_contract:
    source: C276
    lines:
    - 495
    - 510
    sha256_short12: 964b52aaee6b
    bytes: 9289
    LF: 16
    used_for: 当前历史八项字段、角色与判闭条件
  formal_anchor_scope:
  - source: PRO
    lines:
    - 22
    - 32
    sha256_short12: 9b2b2a2f6711
    bytes: 890
    LF: 11
    used_for: 五个强制窗按定义体逐字计量
  - source: C276
    lines:
    - 531
    - 539
    sha256_short12: 68f0fe02a3ee
    bytes: 2627
    LF: 9
    used_for: 五窗的用途、定义与逐字行
  window_definition_and_use:
    Q1:
      symbol: find_filesystem
      definition:
        source: REG
        lines:
        - 48
        - 56
        sha256_short12: 79e351dd08dc
        bytes: 223
        LF: 9
        used_for: 符号实际定义区间
      window:
        source: REG
        lines:
        - 51
        - 55
        sha256_short12: 5a4951f59e58
        bytes: 136
        LF: 5
        used_for: 逐字体内短窗
      tabs: 9
      support: 短路比较候选前 len 字节，比较相等时才读候选偏移 len 的字节。命中或耗尽均给槽地址。
    Q2:
      symbol: register_filesystem
      definition:
        source: REG
        lines:
        - 71
        - 90
        sha256_short12: 2db65065d0f4
        bytes: 380
        LF: 20
        used_for: 符号实际定义区间
      window:
        source: REG
        lines:
        - 76
        - 80
        sha256_short12: b3a87b5513f8
        bytes: 168
        LF: 5
        used_for: 逐字体内短窗
      tabs: 8
      support: 先读 count。为零再比较 anchor.next，只有它等于自锚点才比较 anchor.prev。守卫成立才调用表头初始化。
    Q3:
      symbol: INIT_LIST_HEADER_S
      definition:
        source: LIST
        lines:
        - 153
        - 158
        sha256_short12: 8e2389671bdf
        bytes: 137
        LF: 6
        used_for: 符号实际定义区间
      window:
        source: LIST
        lines:
        - 156
        - 157
        sha256_short12: c7bdea107641
        bytes: 62
        LF: 2
        used_for: 逐字体内短窗
      tabs: 6
      support: 先写表头 count，再以嵌入 anchor 调用双链初始化。
    Q4:
      symbol: unregister_filesystem
      definition:
        source: REG
        lines:
        - 104
        - 119
        sha256_short12: 6429d7dcd8e3
        bytes: 223
        LF: 16
        used_for: 符号实际定义区间
      window:
        source: REG
        lines:
        - 109
        - 113
        sha256_short12: 49348484bc65
        bytes: 89
        LF: 5
        used_for: 逐字体内短窗
      tabs: 12
      support: 比较类型对象身份。命中时先将入槽改为后继，再清被移除对象的 next，返回 0。
    Q5:
      symbol: get_fs_type
      definition:
        source: REG
        lines:
        - 133
        - 153
        sha256_short12: e5b77ad6e1c4
        bytes: 554
        LF: 20
        used_for: 符号实际定义区间
      window:
        source: REG
        lines:
        - 138
        - 140
        sha256_short12: bc4d37d6f4b6
        bytes: 58
        LF: 3
        used_for: 逐字体内短窗
      tabs: 2
      support: 用完整名字的长度调用 __get_fs_type。
  graph_evidence_basis:
    E:
    - source: REG
      lines:
      - 50
      - 51
      sha256_short12: dacadde58fdc
      bytes: 62
      LF: 2
      used_for: p 声明及首槽赋值，槽内容为旁列入值
    L:
    - source: REG
      lines:
      - 51
      - 51
      sha256_short12: 515c49c4ff27
      bytes: 46
      LF: 1
      used_for: 读取槽内容决定进 C 或耗尽
    C:
    - source: REG
      lines:
      - 52
      - 52
      sha256_short12: dc74119d10bf
      bytes: 45
      LF: 1
      used_for: 左短路条件，比较参数和结果
    - source: STR
      lines:
      - 361
      - 374
      sha256_short12: 2d1b8e4a2abb
      bytes: 234
      LF: 14
      used_for: 比较循环和差异
    Z:
    - source: REG
      lines:
      - 52
      - 54
      sha256_short12: 1d9f2c026c75
      bytes: 79
      LF: 3
      used_for: 仅左边结果为零时读候选 name[len] 并可能 break
    N:
    - source: REG
      lines:
      - 51
      - 51
      sha256_short12: 515c49c4ff27
      bytes: 46
      LF: 1
      used_for: 取当前对象 next 字段地址赋 p，回到循环条件
    H:
    - source: REG
      lines:
      - 52
      - 55
      sha256_short12: 44d454fd9f2a
      bytes: 90
      LF: 4
      used_for: 双条件命中后 break，并返回该非空槽地址
    T:
    - source: REG
      lines:
      - 51
      - 51
      sha256_short12: 515c49c4ff27
      bytes: 46
      LF: 1
      used_for: 空槽使循环条件为假
    - source: REG
      lines:
      - 55
      - 55
      sha256_short12: bdf080c423ea
      bytes: 11
      LF: 1
      used_for: 返回该空槽地址
    query_length:
    - source: C276
      lines:
      - 458
      - 458
      sha256_short12: 656e87656711
      bytes: 1197
      LF: 1
      used_for: 七组输入和取整名长度的规定
    - source: STR
      lines:
      - 478
      - 484
      sha256_short12: b5b4751aadd6
      bytes: 123
      LF: 7
      used_for: 长度读到终止字节
    - source: REG
      lines:
      - 138
      - 140
      sha256_short12: bc4d37d6f4b6
      bytes: 58
      LF: 3
      used_for: 公开查询使用整名长
    incidence:
    - source: C276
      lines:
      - 460
      - 473
      sha256_short12: ef7273cf0652
      bytes: 1710
      LF: 14
      used_for: 两图的实体方向、格、流量和取样约定
  counting_model:
    source: C276
    lines:
    - 433
    - 454
    sha256_short12: 022edcf29f1d
    bytes: 4713
    LF: 22
    used_for: 从成品按案组重取写入、变化与等值写
frozen_graph_versions:
  A:
    file: facts-and-boundaries.yaml
    sha256_short12: 32b3c02fe876
    blob_short12: f0c49e339912
    bytes: 209592
    LF: 2194
  B:
    file: kernel-fs-type-registry-paths.dot
    sha256_short12: 5ba240cc1c6f
    blob_short12: 43fd631c3459
    bytes: 177083
    LF: 2001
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
history_correction_fact_records:
  CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-01:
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
  CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-02:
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
---

# VFS 类型注册表证据

五处定义体短窗逐字保留原字节。两图先冻结，再直接从 YAML 与 DOT 实体重取 56 格各自的总量和规定样本。205 的文档补正来自当时实际消费件及原独审行。

### Q1 · find_filesystem

短路比较候选前 len 字节，比较相等时才读候选偏移 len 的字节。命中或耗尽均给槽地址。
原定义 L48–56，引文 L51–55，原字节/LF/TAB 136/5/9，SHA-256 短12 `5a4951f59e58`。
[VERIFIED mykernel/fs/vfs/filesystems.c::find_filesystem]
```c
	for (p = &file_systems; *p; p = &(*p)->next)
		if (strncmp((*p)->name, name, len) == 0 &&
		    !(*p)->name[len])
			break;
	return p;
```

### Q2 · register_filesystem

先读 count。为零再比较 anchor.next，只有它等于自锚点才比较 anchor.prev。守卫成立才调用表头初始化。
原定义 L71–90，引文 L76–80，原字节/LF/TAB 168/5/8，SHA-256 短12 `b3a87b5513f8`。
[VERIFIED mykernel/fs/vfs/filesystems.c::register_filesystem]
```c
	List_s *si_hdr = &fs->fs_supers.anchor;
	if (fs->fs_supers.count == 0 &&
		(si_hdr->next != si_hdr ||
		si_hdr->prev != si_hdr))
		INIT_LIST_HEADER_S(&fs->fs_supers);
```

### Q3 · INIT_LIST_HEADER_S

先写表头 count，再以嵌入 anchor 调用双链初始化。
原定义 L153–158，引文 L156–157，原字节/LF/TAB 62/2/6，SHA-256 短12 `c7bdea107641`。
[VERIFIED mykernel/lib/list/double_list.h::INIT_LIST_HEADER_S]
```c
			WRITE_ONCE(lhdr->count, 0);
			INIT_LIST_S(&lhdr->anchor);
```

### Q4 · unregister_filesystem

比较类型对象身份。命中时先将入槽改为后继，再清被移除对象的 next，返回 0。
原定义 L104–119，引文 L109–113，原字节/LF/TAB 89/5/12，SHA-256 短12 `49348484bc65`。
[VERIFIED mykernel/fs/vfs/filesystems.c::unregister_filesystem]
```c
	while (*tmp) {
		if (fs == *tmp) {
			*tmp = fs->next;
			fs->next = NULL;
			return 0;
```

### Q5 · get_fs_type

用完整名字的长度调用 __get_fs_type。
原定义 L133–153，引文 L138–140，原字节/LF/TAB 58/3/2，SHA-256 短12 `bc4d37d6f4b6`。
[VERIFIED mykernel/fs/vfs/filesystems.c::get_fs_type]
```c
	int len = strlen(name);

	fs = __get_fs_type(name, len);
```

## 两图原件及节点、终点

计数次序为格、正格、零格、穿越。表列对应的两个成品根。两张图逐格核了边方向、条件、操作数以及未达和未选各自的原因。

### A 路

`facts-and-boundaries.yaml`，SHA-256 短12 `32b3c02fe876`，Git Blob 短12 `f0c49e339912`，209592 字节、2194 LF。[取数区](facts-and-boundaries.yaml#L2108-L2171)。
满集 56/36/20/66，抽样 24/19/5/36。满集 [首格](facts-and-boundaries.yaml#L2110)、[末格](facts-and-boundaries.yaml#L2171)。样本 [首格](facts-and-boundaries.yaml#L2128)、[末格](facts-and-boundaries.yaml#L2171)。

### B 路

`kernel-fs-type-registry-paths.dot`，SHA-256 短12 `5ba240cc1c6f`，Git Blob 短12 `43fd631c3459`，177083 字节、2001 LF。[取数区](kernel-fs-type-registry-paths.dot#L1929-L2000)。
满集 56/36/20/66，抽样 24/19/5/36。满集 [首格](kernel-fs-type-registry-paths.dot#L1930)、[末格](kernel-fs-type-registry-paths.dot#L1999)。样本 [首格](kernel-fs-type-registry-paths.dot#L1932)、[末格](kernel-fs-type-registry-paths.dot#L1999)。

## 冻结图取数头

```jsonl
{"route":"A","version":{"file":"facts-and-boundaries.yaml","sha256_short12":"32b3c02fe876","blob_short12":"f0c49e339912","bytes":209592,"LF":2194},"reading_ranges":{"all_coordinate_lines":{"file":"facts-and-boundaries.yaml","lines":[2108,2171],"sha256_short12":"6c9bb9ff1f88","bytes":27378,"LF":64,"version_sha256_short12":"32b3c02fe876","used_for":"A 整个实体坐标区"}},"sample_ranges_by_edge":{"e01":{"file":"facts-and-boundaries.yaml","lines":[2128,2164],"sha256_short12":"11c15eb9cd5d","bytes":18218,"LF":37,"version_sha256_short12":"32b3c02fe876","used_for":"该边三个抽样格覆盖的首末物理行"},"e02":{"file":"facts-and-boundaries.yaml","lines":[2129,2165],"sha256_short12":"2a9da8c46e48","bytes":18571,"LF":37,"version_sha256_short12":"32b3c02fe876","used_for":"该边三个抽样格覆盖的首末物理行"},"e03":{"file":"facts-and-boundaries.yaml","lines":[2130,2166],"sha256_short12":"3c283f638a0c","bytes":18619,"LF":37,"version_sha256_short12":"32b3c02fe876","used_for":"该边三个抽样格覆盖的首末物理行"},"e04":{"file":"facts-and-boundaries.yaml","lines":[2131,2167],"sha256_short12":"9064f2e24db8","bytes":18672,"LF":37,"version_sha256_short12":"32b3c02fe876","used_for":"该边三个抽样格覆盖的首末物理行"},"e05":{"file":"facts-and-boundaries.yaml","lines":[2132,2168],"sha256_short12":"421f000c8dbc","bytes":18666,"LF":37,"version_sha256_short12":"32b3c02fe876","used_for":"该边三个抽样格覆盖的首末物理行"},"e06":{"file":"facts-and-boundaries.yaml","lines":[2133,2169],"sha256_short12":"e8e74339b745","bytes":18546,"LF":37,"version_sha256_short12":"32b3c02fe876","used_for":"该边三个抽样格覆盖的首末物理行"},"e07":{"file":"facts-and-boundaries.yaml","lines":[2134,2170],"sha256_short12":"96c4013b7474","bytes":18787,"LF":37,"version_sha256_short12":"32b3c02fe876","used_for":"该边三个抽样格覆盖的首末物理行"},"e08":{"file":"facts-and-boundaries.yaml","lines":[2135,2171],"sha256_short12":"b5077978f0b3","bytes":18989,"LF":37,"version_sha256_short12":"32b3c02fe876","used_for":"该边三个抽样格覆盖的首末物理行"}},"first_full":{"file":"facts-and-boundaries.yaml","lines":[2110,2110],"sha256_short12":"708522065b13","bytes":278,"LF":1,"version_sha256_short12":"32b3c02fe876","used_for":"命名格的行与各次操作数","root":"YAML document","pointer":"/coordinates/Q01/e01"},"last_full":{"file":"facts-and-boundaries.yaml","lines":[2171,2171],"sha256_short12":"c2a4124e6cde","bytes":493,"LF":1,"version_sha256_short12":"32b3c02fe876","used_for":"命名格的行与各次操作数","root":"YAML document","pointer":"/coordinates/Q07/e08"},"first_sample":{"file":"facts-and-boundaries.yaml","lines":[2128,2128],"sha256_short12":"c8879cc62de1","bytes":277,"LF":1,"version_sha256_short12":"32b3c02fe876","used_for":"命名格的行与各次操作数","root":"YAML document","pointer":"/coordinates/Q03/e01"},"last_sample":{"file":"facts-and-boundaries.yaml","lines":[2171,2171],"sha256_short12":"c2a4124e6cde","bytes":493,"LF":1,"version_sha256_short12":"32b3c02fe876","used_for":"命名格的行与各次操作数","root":"YAML document","pointer":"/coordinates/Q07/e08"}}
{"route":"B","version":{"file":"kernel-fs-type-registry-paths.dot","sha256_short12":"5ba240cc1c6f","blob_short12":"43fd631c3459","bytes":177083,"LF":2001},"reading_ranges":{"all_edge_entity_lines":{"file":"kernel-fs-type-registry-paths.dot","lines":[1929,2000],"sha256_short12":"24abc47e65e9","bytes":33336,"LF":72,"version_sha256_short12":"5ba240cc1c6f","used_for":"B 八个实体边及各坐标分段"}},"sample_ranges_by_edge":{"e01":{"file":"kernel-fs-type-registry-paths.dot","lines":[1932,1936],"sha256_short12":"5d9980c932be","bytes":1654,"LF":5,"version_sha256_short12":"5ba240cc1c6f","used_for":"该边三个抽样格覆盖的首末物理行"},"e02":{"file":"kernel-fs-type-registry-paths.dot","lines":[1941,1945],"sha256_short12":"404dec7ee6a4","bytes":3507,"LF":5,"version_sha256_short12":"5ba240cc1c6f","used_for":"该边三个抽样格覆盖的首末物理行"},"e03":{"file":"kernel-fs-type-registry-paths.dot","lines":[1950,1954],"sha256_short12":"729369ac1326","bytes":3923,"LF":5,"version_sha256_short12":"5ba240cc1c6f","used_for":"该边三个抽样格覆盖的首末物理行"},"e04":{"file":"kernel-fs-type-registry-paths.dot","lines":[1959,1963],"sha256_short12":"798ae55c2820","bytes":5392,"LF":5,"version_sha256_short12":"5ba240cc1c6f","used_for":"该边三个抽样格覆盖的首末物理行"},"e05":{"file":"kernel-fs-type-registry-paths.dot","lines":[1968,1972],"sha256_short12":"2aff2ad4deab","bytes":5288,"LF":5,"version_sha256_short12":"5ba240cc1c6f","used_for":"该边三个抽样格覆盖的首末物理行"},"e06":{"file":"kernel-fs-type-registry-paths.dot","lines":[1977,1981],"sha256_short12":"061ad232b8db","bytes":2140,"LF":5,"version_sha256_short12":"5ba240cc1c6f","used_for":"该边三个抽样格覆盖的首末物理行"},"e07":{"file":"kernel-fs-type-registry-paths.dot","lines":[1986,1990],"sha256_short12":"117b98b682db","bytes":2088,"LF":5,"version_sha256_short12":"5ba240cc1c6f","used_for":"该边三个抽样格覆盖的首末物理行"},"e08":{"file":"kernel-fs-type-registry-paths.dot","lines":[1995,1999],"sha256_short12":"d10f9042fadb","bytes":2799,"LF":5,"version_sha256_short12":"5ba240cc1c6f","used_for":"该边三个抽样格覆盖的首末物理行"}},"first_full":{"file":"kernel-fs-type-registry-paths.dot","lines":[1930,1930],"sha256_short12":"005f97edf9f1","bytes":330,"LF":1,"version_sha256_short12":"5ba240cc1c6f","used_for":"实体 record 内当前坐标的字符串分段","root":"DOT record 解码后的 JSON 根","pointer":"/coordinates/Q01"},"last_full":{"file":"kernel-fs-type-registry-paths.dot","lines":[1999,1999],"sha256_short12":"315e0e088f57","bytes":588,"LF":1,"version_sha256_short12":"5ba240cc1c6f","used_for":"实体 record 内当前坐标的字符串分段","root":"DOT record 解码后的 JSON 根","pointer":"/coordinates/Q07"},"first_sample":{"file":"kernel-fs-type-registry-paths.dot","lines":[1932,1932],"sha256_short12":"87b9fb566c37","bytes":331,"LF":1,"version_sha256_short12":"5ba240cc1c6f","used_for":"实体 record 内当前坐标的字符串分段","root":"DOT record 解码后的 JSON 根","pointer":"/coordinates/Q03"},"last_sample":{"file":"kernel-fs-type-registry-paths.dot","lines":[1999,1999],"sha256_short12":"315e0e088f57","bytes":588,"LF":1,"version_sha256_short12":"5ba240cc1c6f","used_for":"实体 record 内当前坐标的字符串分段","root":"DOT record 解码后的 JSON 根","pointer":"/coordinates/Q07"}}
```


## 节点与终点回读

```jsonl
{"route":"A","nodes":[{"id":"E","meaning":"入口，给 p 首槽地址","coordinate":{"file":"facts-and-boundaries.yaml","lines":[2092,2092],"sha256_short12":"5c455669c5e0","bytes":47,"LF":1,"version_sha256_short12":"32b3c02fe876","used_for":"节点实体"},"root":"YAML document","pointer":"/graph_nodes/E"},{"id":"L","meaning":"检查当前槽的内容 *p","coordinate":{"file":"facts-and-boundaries.yaml","lines":[2093,2093],"sha256_short12":"180788c60df5","bytes":47,"LF":1,"version_sha256_short12":"32b3c02fe876","used_for":"节点实体"},"root":"YAML document","pointer":"/graph_nodes/L"},{"id":"C","meaning":"strncmp(候选名, 请求名, len)","coordinate":{"file":"facts-and-boundaries.yaml","lines":[2094,2094],"sha256_short12":"550d3c44b0e2","bytes":54,"LF":1,"version_sha256_short12":"32b3c02fe876","used_for":"节点实体"},"root":"YAML document","pointer":"/graph_nodes/C"},{"id":"Z","meaning":"读取候选 name[len]","coordinate":{"file":"facts-and-boundaries.yaml","lines":[2095,2095],"sha256_short12":"7e66d0d6a0bc","bytes":42,"LF":1,"version_sha256_short12":"32b3c02fe876","used_for":"节点实体"},"root":"YAML document","pointer":"/graph_nodes/Z"},{"id":"N","meaning":"取当前对象 next 字段地址","coordinate":{"file":"facts-and-boundaries.yaml","lines":[2096,2096],"sha256_short12":"df055f0e15b5","bytes":53,"LF":1,"version_sha256_short12":"32b3c02fe876","used_for":"节点实体"},"root":"YAML document","pointer":"/graph_nodes/N"},{"id":"H","meaning":"命中，返回含对象的槽地址","coordinate":{"file":"facts-and-boundaries.yaml","lines":[2097,2097],"sha256_short12":"80df113dd9e8","bytes":56,"LF":1,"version_sha256_short12":"32b3c02fe876","used_for":"节点实体"},"root":"YAML document","pointer":"/graph_nodes/H"},{"id":"T","meaning":"耗尽，返回当前空槽地址","coordinate":{"file":"facts-and-boundaries.yaml","lines":[2098,2098],"sha256_short12":"88e8042e9cc0","bytes":53,"LF":1,"version_sha256_short12":"32b3c02fe876","used_for":"节点实体"},"root":"YAML document","pointer":"/graph_nodes/T"}],"terminals":[{"case":"Q01","state":{"node":"T","slot":"HEAD","dereferenced":null},"flow":{"L":[1,1],"C":[0,0],"Z":[0,0],"N":[0,0]},"totals":[8,2,6,2],"origin":{"file":"facts-and-boundaries.yaml","lines":[2084,2084],"sha256_short12":"12f178e25d66","bytes":566,"LF":1,"version_sha256_short12":"32b3c02fe876","used_for":"输入、终点、返回槽与解引用值，含四结点流量","root":"YAML document","pointer":"/graph_cases/Q01/terminal"}},{"case":"Q02","state":{"node":"H","slot":"HEAD","dereferenced":"S"},"flow":{"L":[1,1],"C":[1,1],"Z":[1,1],"N":[0,0]},"totals":[8,4,4,4],"origin":{"file":"facts-and-boundaries.yaml","lines":[2085,2085],"sha256_short12":"f0dc544cd792","bytes":1163,"LF":1,"version_sha256_short12":"32b3c02fe876","used_for":"输入、终点、返回槽与解引用值，含四结点流量","root":"YAML document","pointer":"/graph_cases/Q02/terminal"}},{"case":"Q03","state":{"node":"T","slot":"A.next","dereferenced":null},"flow":{"L":[4,4],"C":[3,3],"Z":[1,1],"N":[3,3]},"totals":[8,7,1,12],"origin":{"file":"facts-and-boundaries.yaml","lines":[2086,2086],"sha256_short12":"6097d103c9d5","bytes":1789,"LF":1,"version_sha256_short12":"32b3c02fe876","used_for":"输入、终点、返回槽与解引用值，含四结点流量","root":"YAML document","pointer":"/graph_cases/Q03/terminal"}},{"case":"Q04","state":{"node":"T","slot":"A.next","dereferenced":null},"flow":{"L":[4,4],"C":[3,3],"Z":[0,0],"N":[3,3]},"totals":[8,5,3,11],"origin":{"file":"facts-and-boundaries.yaml","lines":[2087,2087],"sha256_short12":"55de2b31b757","bytes":1839,"LF":1,"version_sha256_short12":"32b3c02fe876","used_for":"输入、终点、返回槽与解引用值，含四结点流量","root":"YAML document","pointer":"/graph_cases/Q04/terminal"}},{"case":"Q05","state":{"node":"H","slot":"D.next","dereferenced":"A"},"flow":{"L":[3,3],"C":[3,3],"Z":[1,1],"N":[2,2]},"totals":[8,6,2,10],"origin":{"file":"facts-and-boundaries.yaml","lines":[2088,2088],"sha256_short12":"42cdf30a629a","bytes":1649,"LF":1,"version_sha256_short12":"32b3c02fe876","used_for":"输入、终点、返回槽与解引用值，含四结点流量","root":"YAML document","pointer":"/graph_cases/Q05/terminal"}},{"case":"Q06","state":{"node":"H","slot":"A.next","dereferenced":"T"},"flow":{"L":[4,4],"C":[4,4],"Z":[1,1],"N":[3,3]},"totals":[8,6,2,13],"origin":{"file":"facts-and-boundaries.yaml","lines":[2089,2089],"sha256_short12":"87f12f2f739d","bytes":2157,"LF":1,"version_sha256_short12":"32b3c02fe876","used_for":"输入、终点、返回槽与解引用值，含四结点流量","root":"YAML document","pointer":"/graph_cases/Q06/terminal"}},{"case":"Q07","state":{"node":"T","slot":"A.next","dereferenced":null},"flow":{"L":[4,4],"C":[3,3],"Z":[3,3],"N":[3,3]},"totals":[8,6,2,14],"origin":{"file":"facts-and-boundaries.yaml","lines":[2090,2090],"sha256_short12":"741c66efbd83","bytes":1909,"LF":1,"version_sha256_short12":"32b3c02fe876","used_for":"输入、终点、返回槽与解引用值，含四结点流量","root":"YAML document","pointer":"/graph_cases/Q07/terminal"}}]}
{"route":"B","nodes":[{"id":"E","meaning":"入口，给 p 首槽地址","coordinate":{"file":"kernel-fs-type-registry-paths.dot","lines":[1922,1922],"sha256_short12":"850758fe6043","bytes":43,"LF":1,"version_sha256_short12":"5ba240cc1c6f","used_for":"节点实体"},"root":"DOT entity","pointer":"E"},{"id":"L","meaning":"检查当前槽的内容 *p","coordinate":{"file":"kernel-fs-type-registry-paths.dot","lines":[1923,1923],"sha256_short12":"24639f8bec85","bytes":43,"LF":1,"version_sha256_short12":"5ba240cc1c6f","used_for":"节点实体"},"root":"DOT entity","pointer":"L"},{"id":"C","meaning":"strncmp(候选名, 请求名, len)","coordinate":{"file":"kernel-fs-type-registry-paths.dot","lines":[1924,1924],"sha256_short12":"db2197422e07","bytes":50,"LF":1,"version_sha256_short12":"5ba240cc1c6f","used_for":"节点实体"},"root":"DOT entity","pointer":"C"},{"id":"Z","meaning":"读取候选 name[len]","coordinate":{"file":"kernel-fs-type-registry-paths.dot","lines":[1925,1925],"sha256_short12":"228f174b6825","bytes":38,"LF":1,"version_sha256_short12":"5ba240cc1c6f","used_for":"节点实体"},"root":"DOT entity","pointer":"Z"},{"id":"N","meaning":"取当前对象 next 字段地址","coordinate":{"file":"kernel-fs-type-registry-paths.dot","lines":[1926,1926],"sha256_short12":"b32bad3120d5","bytes":49,"LF":1,"version_sha256_short12":"5ba240cc1c6f","used_for":"节点实体"},"root":"DOT entity","pointer":"N"},{"id":"H","meaning":"命中，返回含对象的槽地址","coordinate":{"file":"kernel-fs-type-registry-paths.dot","lines":[1927,1927],"sha256_short12":"7c627d9afc33","bytes":52,"LF":1,"version_sha256_short12":"5ba240cc1c6f","used_for":"节点实体"},"root":"DOT entity","pointer":"H"},{"id":"T","meaning":"耗尽，返回当前空槽地址","coordinate":{"file":"kernel-fs-type-registry-paths.dot","lines":[1928,1928],"sha256_short12":"0b57c5f4ade8","bytes":49,"LF":1,"version_sha256_short12":"5ba240cc1c6f","used_for":"节点实体"},"root":"DOT entity","pointer":"T"}],"terminals":[{"case":"Q01","state":{"node":"T","slot":"HEAD","dereferenced":null},"flow":{"L":[1,1],"C":[0,0],"Z":[0,0],"N":[0,0]},"totals":[8,2,6,2],"origin":{"file":"kernel-fs-type-registry-paths.dot","lines":[1912,1912],"sha256_short12":"00eef3d492b3","bytes":569,"LF":1,"version_sha256_short12":"5ba240cc1c6f","used_for":"输入、终点、返回槽与解引用值，含四结点流量","root":"DOT 前导 // YAML 文档根","pointer":"/graph_cases/Q01/terminal"}},{"case":"Q02","state":{"node":"H","slot":"HEAD","dereferenced":"S"},"flow":{"L":[1,1],"C":[1,1],"Z":[1,1],"N":[0,0]},"totals":[8,4,4,4],"origin":{"file":"kernel-fs-type-registry-paths.dot","lines":[1913,1913],"sha256_short12":"04bde20a7ef9","bytes":1166,"LF":1,"version_sha256_short12":"5ba240cc1c6f","used_for":"输入、终点、返回槽与解引用值，含四结点流量","root":"DOT 前导 // YAML 文档根","pointer":"/graph_cases/Q02/terminal"}},{"case":"Q03","state":{"node":"T","slot":"A.next","dereferenced":null},"flow":{"L":[4,4],"C":[3,3],"Z":[1,1],"N":[3,3]},"totals":[8,7,1,12],"origin":{"file":"kernel-fs-type-registry-paths.dot","lines":[1914,1914],"sha256_short12":"2f1d7fd82bf2","bytes":1792,"LF":1,"version_sha256_short12":"5ba240cc1c6f","used_for":"输入、终点、返回槽与解引用值，含四结点流量","root":"DOT 前导 // YAML 文档根","pointer":"/graph_cases/Q03/terminal"}},{"case":"Q04","state":{"node":"T","slot":"A.next","dereferenced":null},"flow":{"L":[4,4],"C":[3,3],"Z":[0,0],"N":[3,3]},"totals":[8,5,3,11],"origin":{"file":"kernel-fs-type-registry-paths.dot","lines":[1915,1915],"sha256_short12":"542d6de9560c","bytes":1842,"LF":1,"version_sha256_short12":"5ba240cc1c6f","used_for":"输入、终点、返回槽与解引用值，含四结点流量","root":"DOT 前导 // YAML 文档根","pointer":"/graph_cases/Q04/terminal"}},{"case":"Q05","state":{"node":"H","slot":"D.next","dereferenced":"A"},"flow":{"L":[3,3],"C":[3,3],"Z":[1,1],"N":[2,2]},"totals":[8,6,2,10],"origin":{"file":"kernel-fs-type-registry-paths.dot","lines":[1916,1916],"sha256_short12":"a80ff59dec84","bytes":1652,"LF":1,"version_sha256_short12":"5ba240cc1c6f","used_for":"输入、终点、返回槽与解引用值，含四结点流量","root":"DOT 前导 // YAML 文档根","pointer":"/graph_cases/Q05/terminal"}},{"case":"Q06","state":{"node":"H","slot":"A.next","dereferenced":"T"},"flow":{"L":[4,4],"C":[4,4],"Z":[1,1],"N":[3,3]},"totals":[8,6,2,13],"origin":{"file":"kernel-fs-type-registry-paths.dot","lines":[1917,1917],"sha256_short12":"62360a920a3f","bytes":2160,"LF":1,"version_sha256_short12":"5ba240cc1c6f","used_for":"输入、终点、返回槽与解引用值，含四结点流量","root":"DOT 前导 // YAML 文档根","pointer":"/graph_cases/Q06/terminal"}},{"case":"Q07","state":{"node":"T","slot":"A.next","dereferenced":null},"flow":{"L":[4,4],"C":[3,3],"Z":[3,3],"N":[3,3]},"totals":[8,6,2,14],"origin":{"file":"kernel-fs-type-registry-paths.dot","lines":[1918,1918],"sha256_short12":"421504eb36d1","bytes":1912,"LF":1,"version_sha256_short12":"5ba240cc1c6f","used_for":"输入、终点、返回槽与解引用值，含四结点流量","root":"DOT 前导 // YAML 文档根","pointer":"/graph_cases/Q07/terminal"}}]}
```


## A 路 24 格样本

```jsonl
{"case":"Q03","edge":"e01","source_node":"E","target_node":"L","condition":"p = &file_systems","value":{"from":"E","to":"L","condition":"p = &file_systems","reached":true,"reaches":1,"count":1,"zero_reason":null,"observations":[{"visit":0,"selected":true,"actual_edge":"e01","direct_reason":null,"slot":"HEAD","object":"S","p_assigned":"HEAD","slot_context_only":true}]},"origin":{"file":"facts-and-boundaries.yaml","lines":[2128,2128],"sha256_short12":"c8879cc62de1","bytes":277,"LF":1,"version_sha256_short12":"32b3c02fe876","used_for":"命名格的行与各次操作数","root":"YAML document","pointer":"/coordinates/Q03/e01"},"edge_definition":{"file":"facts-and-boundaries.yaml","lines":[2100,2100],"sha256_short12":"7a4c25645467","bytes":61,"LF":1,"version_sha256_short12":"32b3c02fe876","used_for":"YAML 边定义","root":"YAML document","pointer":"/graph_edges/e01"},"operand_locations":[{"pointer":"/coordinates/Q03/e01/observations/0","line":2128,"sha256_short12":"c8879cc62de1","visit":0}]}
{"case":"Q03","edge":"e02","source_node":"L","target_node":"C","condition":"*p != NULL","value":{"from":"L","to":"C","condition":"*p != NULL","reached":true,"reaches":4,"count":3,"zero_reason":null,"observations":[{"visit":1,"selected":true,"actual_edge":"e02","direct_reason":null,"slot":"HEAD","object":"S","slot_nonempty":true},{"visit":4,"selected":true,"actual_edge":"e02","direct_reason":null,"slot":"S.next","object":"D","slot_nonempty":true},{"visit":8,"selected":true,"actual_edge":"e02","direct_reason":null,"slot":"D.next","object":"A","slot_nonempty":true},{"visit":11,"selected":false,"actual_edge":"e03","direct_reason":"本次操作数选择 e03","slot":"A.next","object":null,"slot_nonempty":false}]},"origin":{"file":"facts-and-boundaries.yaml","lines":[2129,2129],"sha256_short12":"859167495413","bytes":630,"LF":1,"version_sha256_short12":"32b3c02fe876","used_for":"命名格的行与各次操作数","root":"YAML document","pointer":"/coordinates/Q03/e02"},"edge_definition":{"file":"facts-and-boundaries.yaml","lines":[2101,2101],"sha256_short12":"023aed9d420f","bytes":54,"LF":1,"version_sha256_short12":"32b3c02fe876","used_for":"YAML 边定义","root":"YAML document","pointer":"/graph_edges/e02"},"operand_locations":[{"pointer":"/coordinates/Q03/e02/observations/0","line":2129,"sha256_short12":"859167495413","visit":1},{"pointer":"/coordinates/Q03/e02/observations/1","line":2129,"sha256_short12":"859167495413","visit":4},{"pointer":"/coordinates/Q03/e02/observations/2","line":2129,"sha256_short12":"859167495413","visit":8},{"pointer":"/coordinates/Q03/e02/observations/3","line":2129,"sha256_short12":"859167495413","visit":11}]}
{"case":"Q03","edge":"e03","source_node":"L","target_node":"T","condition":"*p == NULL","value":{"from":"L","to":"T","condition":"*p == NULL","reached":true,"reaches":4,"count":1,"zero_reason":null,"observations":[{"visit":1,"selected":false,"actual_edge":"e02","direct_reason":"本次操作数选择 e02","slot":"HEAD","object":"S","slot_nonempty":true},{"visit":4,"selected":false,"actual_edge":"e02","direct_reason":"本次操作数选择 e02","slot":"S.next","object":"D","slot_nonempty":true},{"visit":8,"selected":false,"actual_edge":"e02","direct_reason":"本次操作数选择 e02","slot":"D.next","object":"A","slot_nonempty":true},{"visit":11,"selected":true,"actual_edge":"e03","direct_reason":null,"slot":"A.next","object":null,"slot_nonempty":false}]},"origin":{"file":"facts-and-boundaries.yaml","lines":[2130,2130],"sha256_short12":"03e280a68fb0","bytes":678,"LF":1,"version_sha256_short12":"32b3c02fe876","used_for":"命名格的行与各次操作数","root":"YAML document","pointer":"/coordinates/Q03/e03"},"edge_definition":{"file":"facts-and-boundaries.yaml","lines":[2102,2102],"sha256_short12":"c19a5f8f5f2f","bytes":54,"LF":1,"version_sha256_short12":"32b3c02fe876","used_for":"YAML 边定义","root":"YAML document","pointer":"/graph_edges/e03"},"operand_locations":[{"pointer":"/coordinates/Q03/e03/observations/0","line":2130,"sha256_short12":"03e280a68fb0","visit":1},{"pointer":"/coordinates/Q03/e03/observations/1","line":2130,"sha256_short12":"03e280a68fb0","visit":4},{"pointer":"/coordinates/Q03/e03/observations/2","line":2130,"sha256_short12":"03e280a68fb0","visit":8},{"pointer":"/coordinates/Q03/e03/observations/3","line":2130,"sha256_short12":"03e280a68fb0","visit":11}]}
{"case":"Q03","edge":"e04","source_node":"C","target_node":"Z","condition":"strncmp(...) == 0","value":{"from":"C","to":"Z","condition":"strncmp(...) == 0","reached":true,"reaches":3,"count":1,"zero_reason":null,"observations":[{"visit":2,"selected":false,"actual_edge":"e05","direct_reason":"本次操作数选择 e05","slot":"HEAD","object":"S","candidate":"filesystems","query":"dev","len":3,"compared":[[0,102,100]],"strncmp":1,"compare_stop":"first_difference"},{"visit":5,"selected":true,"actual_edge":"e04","direct_reason":null,"slot":"S.next","object":"D","candidate":"devtmpfs","query":"dev","len":3,"compared":[[0,100,100],[1,101,101],[2,118,118]],"strncmp":0,"compare_stop":"count_exhausted"},{"visit":9,"selected":false,"actual_edge":"e05","direct_reason":"本次操作数选择 e05","slot":"D.next","object":"A","candidate":"vfat","query":"dev","len":3,"compared":[[0,118,100]],"strncmp":1,"compare_stop":"first_difference"}]},"origin":{"file":"facts-and-boundaries.yaml","lines":[2131,2131],"sha256_short12":"9f55f6154dd9","bytes":846,"LF":1,"version_sha256_short12":"32b3c02fe876","used_for":"命名格的行与各次操作数","root":"YAML document","pointer":"/coordinates/Q03/e04"},"edge_definition":{"file":"facts-and-boundaries.yaml","lines":[2103,2103],"sha256_short12":"b13dd91c052a","bytes":61,"LF":1,"version_sha256_short12":"32b3c02fe876","used_for":"YAML 边定义","root":"YAML document","pointer":"/graph_edges/e04"},"operand_locations":[{"pointer":"/coordinates/Q03/e04/observations/0","line":2131,"sha256_short12":"9f55f6154dd9","visit":2},{"pointer":"/coordinates/Q03/e04/observations/1","line":2131,"sha256_short12":"9f55f6154dd9","visit":5},{"pointer":"/coordinates/Q03/e04/observations/2","line":2131,"sha256_short12":"9f55f6154dd9","visit":9}]}
{"case":"Q03","edge":"e05","source_node":"C","target_node":"N","condition":"strncmp(...) != 0","value":{"from":"C","to":"N","condition":"strncmp(...) != 0","reached":true,"reaches":3,"count":2,"zero_reason":null,"observations":[{"visit":2,"selected":true,"actual_edge":"e05","direct_reason":null,"slot":"HEAD","object":"S","candidate":"filesystems","query":"dev","len":3,"compared":[[0,102,100]],"strncmp":1,"compare_stop":"first_difference"},{"visit":5,"selected":false,"actual_edge":"e04","direct_reason":"本次操作数选择 e04","slot":"S.next","object":"D","candidate":"devtmpfs","query":"dev","len":3,"compared":[[0,100,100],[1,101,101],[2,118,118]],"strncmp":0,"compare_stop":"count_exhausted"},{"visit":9,"selected":true,"actual_edge":"e05","direct_reason":null,"slot":"D.next","object":"A","candidate":"vfat","query":"dev","len":3,"compared":[[0,118,100]],"strncmp":1,"compare_stop":"first_difference"}]},"origin":{"file":"facts-and-boundaries.yaml","lines":[2132,2132],"sha256_short12":"e7a8402f6327","bytes":822,"LF":1,"version_sha256_short12":"32b3c02fe876","used_for":"命名格的行与各次操作数","root":"YAML document","pointer":"/coordinates/Q03/e05"},"edge_definition":{"file":"facts-and-boundaries.yaml","lines":[2104,2104],"sha256_short12":"323c869979ae","bytes":61,"LF":1,"version_sha256_short12":"32b3c02fe876","used_for":"YAML 边定义","root":"YAML document","pointer":"/graph_edges/e05"},"operand_locations":[{"pointer":"/coordinates/Q03/e05/observations/0","line":2132,"sha256_short12":"e7a8402f6327","visit":2},{"pointer":"/coordinates/Q03/e05/observations/1","line":2132,"sha256_short12":"e7a8402f6327","visit":5},{"pointer":"/coordinates/Q03/e05/observations/2","line":2132,"sha256_short12":"e7a8402f6327","visit":9}]}
{"case":"Q03","edge":"e06","source_node":"Z","target_node":"H","condition":"(*p)->name[len] == 0","value":{"from":"Z","to":"H","condition":"(*p)->name[len] == 0","reached":true,"reaches":1,"count":0,"zero_reason":"源已到达，各次选另一有向边","observations":[{"visit":6,"selected":false,"actual_edge":"e07","direct_reason":"本次操作数选择 e07","slot":"S.next","object":"D","candidate":"devtmpfs","index":3,"candidate_byte":116}]},"origin":{"file":"facts-and-boundaries.yaml","lines":[2133,2133],"sha256_short12":"195c14742344","bytes":352,"LF":1,"version_sha256_short12":"32b3c02fe876","used_for":"命名格的行与各次操作数","root":"YAML document","pointer":"/coordinates/Q03/e06"},"edge_definition":{"file":"facts-and-boundaries.yaml","lines":[2105,2105],"sha256_short12":"42aba6be387b","bytes":64,"LF":1,"version_sha256_short12":"32b3c02fe876","used_for":"YAML 边定义","root":"YAML document","pointer":"/graph_edges/e06"},"operand_locations":[{"pointer":"/coordinates/Q03/e06/observations/0","line":2133,"sha256_short12":"195c14742344","visit":6}]}
{"case":"Q03","edge":"e07","source_node":"Z","target_node":"N","condition":"(*p)->name[len] != 0","value":{"from":"Z","to":"N","condition":"(*p)->name[len] != 0","reached":true,"reaches":1,"count":1,"zero_reason":null,"observations":[{"visit":6,"selected":true,"actual_edge":"e07","direct_reason":null,"slot":"S.next","object":"D","candidate":"devtmpfs","index":3,"candidate_byte":116}]},"origin":{"file":"facts-and-boundaries.yaml","lines":[2134,2134],"sha256_short12":"5dd48294f186","bytes":291,"LF":1,"version_sha256_short12":"32b3c02fe876","used_for":"命名格的行与各次操作数","root":"YAML document","pointer":"/coordinates/Q03/e07"},"edge_definition":{"file":"facts-and-boundaries.yaml","lines":[2106,2106],"sha256_short12":"c54f6b780454","bytes":64,"LF":1,"version_sha256_short12":"32b3c02fe876","used_for":"YAML 边定义","root":"YAML document","pointer":"/graph_edges/e07"},"operand_locations":[{"pointer":"/coordinates/Q03/e07/observations/0","line":2134,"sha256_short12":"5dd48294f186","visit":6}]}
{"case":"Q03","edge":"e08","source_node":"N","target_node":"L","condition":"p = &(*p)->next","value":{"from":"N","to":"L","condition":"p = &(*p)->next","reached":true,"reaches":3,"count":3,"zero_reason":null,"observations":[{"visit":3,"selected":true,"actual_edge":"e08","direct_reason":null,"slot":"HEAD","object":"S","p_assigned":"S.next"},{"visit":7,"selected":true,"actual_edge":"e08","direct_reason":null,"slot":"S.next","object":"D","p_assigned":"D.next"},{"visit":10,"selected":true,"actual_edge":"e08","direct_reason":null,"slot":"D.next","object":"A","p_assigned":"A.next"}]},"origin":{"file":"facts-and-boundaries.yaml","lines":[2135,2135],"sha256_short12":"8e0f75fba017","bytes":493,"LF":1,"version_sha256_short12":"32b3c02fe876","used_for":"命名格的行与各次操作数","root":"YAML document","pointer":"/coordinates/Q03/e08"},"edge_definition":{"file":"facts-and-boundaries.yaml","lines":[2107,2107],"sha256_short12":"e6ef9b62b28e","bytes":59,"LF":1,"version_sha256_short12":"32b3c02fe876","used_for":"YAML 边定义","root":"YAML document","pointer":"/graph_edges/e08"},"operand_locations":[{"pointer":"/coordinates/Q03/e08/observations/0","line":2135,"sha256_short12":"8e0f75fba017","visit":3},{"pointer":"/coordinates/Q03/e08/observations/1","line":2135,"sha256_short12":"8e0f75fba017","visit":7},{"pointer":"/coordinates/Q03/e08/observations/2","line":2135,"sha256_short12":"8e0f75fba017","visit":10}]}
{"case":"Q05","edge":"e01","source_node":"E","target_node":"L","condition":"p = &file_systems","value":{"from":"E","to":"L","condition":"p = &file_systems","reached":true,"reaches":1,"count":1,"zero_reason":null,"observations":[{"visit":0,"selected":true,"actual_edge":"e01","direct_reason":null,"slot":"HEAD","object":"S","p_assigned":"HEAD","slot_context_only":true}]},"origin":{"file":"facts-and-boundaries.yaml","lines":[2146,2146],"sha256_short12":"c8879cc62de1","bytes":277,"LF":1,"version_sha256_short12":"32b3c02fe876","used_for":"命名格的行与各次操作数","root":"YAML document","pointer":"/coordinates/Q05/e01"},"edge_definition":{"file":"facts-and-boundaries.yaml","lines":[2100,2100],"sha256_short12":"7a4c25645467","bytes":61,"LF":1,"version_sha256_short12":"32b3c02fe876","used_for":"YAML 边定义","root":"YAML document","pointer":"/graph_edges/e01"},"operand_locations":[{"pointer":"/coordinates/Q05/e01/observations/0","line":2146,"sha256_short12":"c8879cc62de1","visit":0}]}
{"case":"Q05","edge":"e02","source_node":"L","target_node":"C","condition":"*p != NULL","value":{"from":"L","to":"C","condition":"*p != NULL","reached":true,"reaches":3,"count":3,"zero_reason":null,"observations":[{"visit":1,"selected":true,"actual_edge":"e02","direct_reason":null,"slot":"HEAD","object":"S","slot_nonempty":true},{"visit":4,"selected":true,"actual_edge":"e02","direct_reason":null,"slot":"S.next","object":"D","slot_nonempty":true},{"visit":7,"selected":true,"actual_edge":"e02","direct_reason":null,"slot":"D.next","object":"A","slot_nonempty":true}]},"origin":{"file":"facts-and-boundaries.yaml","lines":[2147,2147],"sha256_short12":"e3c76c5b7918","bytes":484,"LF":1,"version_sha256_short12":"32b3c02fe876","used_for":"命名格的行与各次操作数","root":"YAML document","pointer":"/coordinates/Q05/e02"},"edge_definition":{"file":"facts-and-boundaries.yaml","lines":[2101,2101],"sha256_short12":"023aed9d420f","bytes":54,"LF":1,"version_sha256_short12":"32b3c02fe876","used_for":"YAML 边定义","root":"YAML document","pointer":"/graph_edges/e02"},"operand_locations":[{"pointer":"/coordinates/Q05/e02/observations/0","line":2147,"sha256_short12":"e3c76c5b7918","visit":1},{"pointer":"/coordinates/Q05/e02/observations/1","line":2147,"sha256_short12":"e3c76c5b7918","visit":4},{"pointer":"/coordinates/Q05/e02/observations/2","line":2147,"sha256_short12":"e3c76c5b7918","visit":7}]}
{"case":"Q05","edge":"e03","source_node":"L","target_node":"T","condition":"*p == NULL","value":{"from":"L","to":"T","condition":"*p == NULL","reached":true,"reaches":3,"count":0,"zero_reason":"源已到达，各次选另一有向边","observations":[{"visit":1,"selected":false,"actual_edge":"e02","direct_reason":"本次操作数选择 e02","slot":"HEAD","object":"S","slot_nonempty":true},{"visit":4,"selected":false,"actual_edge":"e02","direct_reason":"本次操作数选择 e02","slot":"S.next","object":"D","slot_nonempty":true},{"visit":7,"selected":false,"actual_edge":"e02","direct_reason":"本次操作数选择 e02","slot":"D.next","object":"A","slot_nonempty":true}]},"origin":{"file":"facts-and-boundaries.yaml","lines":[2148,2148],"sha256_short12":"b9d538ebb0f1","bytes":593,"LF":1,"version_sha256_short12":"32b3c02fe876","used_for":"命名格的行与各次操作数","root":"YAML document","pointer":"/coordinates/Q05/e03"},"edge_definition":{"file":"facts-and-boundaries.yaml","lines":[2102,2102],"sha256_short12":"c19a5f8f5f2f","bytes":54,"LF":1,"version_sha256_short12":"32b3c02fe876","used_for":"YAML 边定义","root":"YAML document","pointer":"/graph_edges/e03"},"operand_locations":[{"pointer":"/coordinates/Q05/e03/observations/0","line":2148,"sha256_short12":"b9d538ebb0f1","visit":1},{"pointer":"/coordinates/Q05/e03/observations/1","line":2148,"sha256_short12":"b9d538ebb0f1","visit":4},{"pointer":"/coordinates/Q05/e03/observations/2","line":2148,"sha256_short12":"b9d538ebb0f1","visit":7}]}
{"case":"Q05","edge":"e04","source_node":"C","target_node":"Z","condition":"strncmp(...) == 0","value":{"from":"C","to":"Z","condition":"strncmp(...) == 0","reached":true,"reaches":3,"count":1,"zero_reason":null,"observations":[{"visit":2,"selected":false,"actual_edge":"e05","direct_reason":"本次操作数选择 e05","slot":"HEAD","object":"S","candidate":"filesystems","query":"vfat","len":4,"compared":[[0,102,118]],"strncmp":-1,"compare_stop":"first_difference"},{"visit":5,"selected":false,"actual_edge":"e05","direct_reason":"本次操作数选择 e05","slot":"S.next","object":"D","candidate":"devtmpfs","query":"vfat","len":4,"compared":[[0,100,118]],"strncmp":-1,"compare_stop":"first_difference"},{"visit":8,"selected":true,"actual_edge":"e04","direct_reason":null,"slot":"D.next","object":"A","candidate":"vfat","query":"vfat","len":4,"compared":[[0,118,118],[1,102,102],[2,97,97],[3,116,116]],"strncmp":0,"compare_stop":"count_exhausted"}]},"origin":{"file":"facts-and-boundaries.yaml","lines":[2149,2149],"sha256_short12":"df9877bf4962","bytes":861,"LF":1,"version_sha256_short12":"32b3c02fe876","used_for":"命名格的行与各次操作数","root":"YAML document","pointer":"/coordinates/Q05/e04"},"edge_definition":{"file":"facts-and-boundaries.yaml","lines":[2103,2103],"sha256_short12":"b13dd91c052a","bytes":61,"LF":1,"version_sha256_short12":"32b3c02fe876","used_for":"YAML 边定义","root":"YAML document","pointer":"/graph_edges/e04"},"operand_locations":[{"pointer":"/coordinates/Q05/e04/observations/0","line":2149,"sha256_short12":"df9877bf4962","visit":2},{"pointer":"/coordinates/Q05/e04/observations/1","line":2149,"sha256_short12":"df9877bf4962","visit":5},{"pointer":"/coordinates/Q05/e04/observations/2","line":2149,"sha256_short12":"df9877bf4962","visit":8}]}
{"case":"Q05","edge":"e05","source_node":"C","target_node":"N","condition":"strncmp(...) != 0","value":{"from":"C","to":"N","condition":"strncmp(...) != 0","reached":true,"reaches":3,"count":2,"zero_reason":null,"observations":[{"visit":2,"selected":true,"actual_edge":"e05","direct_reason":null,"slot":"HEAD","object":"S","candidate":"filesystems","query":"vfat","len":4,"compared":[[0,102,118]],"strncmp":-1,"compare_stop":"first_difference"},{"visit":5,"selected":true,"actual_edge":"e05","direct_reason":null,"slot":"S.next","object":"D","candidate":"devtmpfs","query":"vfat","len":4,"compared":[[0,100,118]],"strncmp":-1,"compare_stop":"first_difference"},{"visit":8,"selected":false,"actual_edge":"e04","direct_reason":"本次操作数选择 e04","slot":"D.next","object":"A","candidate":"vfat","query":"vfat","len":4,"compared":[[0,118,118],[1,102,102],[2,97,97],[3,116,116]],"strncmp":0,"compare_stop":"count_exhausted"}]},"origin":{"file":"facts-and-boundaries.yaml","lines":[2150,2150],"sha256_short12":"223814cf334c","bytes":837,"LF":1,"version_sha256_short12":"32b3c02fe876","used_for":"命名格的行与各次操作数","root":"YAML document","pointer":"/coordinates/Q05/e05"},"edge_definition":{"file":"facts-and-boundaries.yaml","lines":[2104,2104],"sha256_short12":"323c869979ae","bytes":61,"LF":1,"version_sha256_short12":"32b3c02fe876","used_for":"YAML 边定义","root":"YAML document","pointer":"/graph_edges/e05"},"operand_locations":[{"pointer":"/coordinates/Q05/e05/observations/0","line":2150,"sha256_short12":"223814cf334c","visit":2},{"pointer":"/coordinates/Q05/e05/observations/1","line":2150,"sha256_short12":"223814cf334c","visit":5},{"pointer":"/coordinates/Q05/e05/observations/2","line":2150,"sha256_short12":"223814cf334c","visit":8}]}
{"case":"Q05","edge":"e06","source_node":"Z","target_node":"H","condition":"(*p)->name[len] == 0","value":{"from":"Z","to":"H","condition":"(*p)->name[len] == 0","reached":true,"reaches":1,"count":1,"zero_reason":null,"observations":[{"visit":9,"selected":true,"actual_edge":"e06","direct_reason":null,"slot":"D.next","object":"A","candidate":"vfat","index":4,"candidate_byte":0}]},"origin":{"file":"facts-and-boundaries.yaml","lines":[2151,2151],"sha256_short12":"00a2a14f0b28","bytes":285,"LF":1,"version_sha256_short12":"32b3c02fe876","used_for":"命名格的行与各次操作数","root":"YAML document","pointer":"/coordinates/Q05/e06"},"edge_definition":{"file":"facts-and-boundaries.yaml","lines":[2105,2105],"sha256_short12":"42aba6be387b","bytes":64,"LF":1,"version_sha256_short12":"32b3c02fe876","used_for":"YAML 边定义","root":"YAML document","pointer":"/graph_edges/e06"},"operand_locations":[{"pointer":"/coordinates/Q05/e06/observations/0","line":2151,"sha256_short12":"00a2a14f0b28","visit":9}]}
{"case":"Q05","edge":"e07","source_node":"Z","target_node":"N","condition":"(*p)->name[len] != 0","value":{"from":"Z","to":"N","condition":"(*p)->name[len] != 0","reached":true,"reaches":1,"count":0,"zero_reason":"源已到达，各次选另一有向边","observations":[{"visit":9,"selected":false,"actual_edge":"e06","direct_reason":"本次操作数选择 e06","slot":"D.next","object":"A","candidate":"vfat","index":4,"candidate_byte":0}]},"origin":{"file":"facts-and-boundaries.yaml","lines":[2152,2152],"sha256_short12":"b210df2bed69","bytes":346,"LF":1,"version_sha256_short12":"32b3c02fe876","used_for":"命名格的行与各次操作数","root":"YAML document","pointer":"/coordinates/Q05/e07"},"edge_definition":{"file":"facts-and-boundaries.yaml","lines":[2106,2106],"sha256_short12":"c54f6b780454","bytes":64,"LF":1,"version_sha256_short12":"32b3c02fe876","used_for":"YAML 边定义","root":"YAML document","pointer":"/graph_edges/e07"},"operand_locations":[{"pointer":"/coordinates/Q05/e07/observations/0","line":2152,"sha256_short12":"b210df2bed69","visit":9}]}
{"case":"Q05","edge":"e08","source_node":"N","target_node":"L","condition":"p = &(*p)->next","value":{"from":"N","to":"L","condition":"p = &(*p)->next","reached":true,"reaches":2,"count":2,"zero_reason":null,"observations":[{"visit":3,"selected":true,"actual_edge":"e08","direct_reason":null,"slot":"HEAD","object":"S","p_assigned":"S.next"},{"visit":6,"selected":true,"actual_edge":"e08","direct_reason":null,"slot":"S.next","object":"D","p_assigned":"D.next"}]},"origin":{"file":"facts-and-boundaries.yaml","lines":[2153,2153],"sha256_short12":"09c2ac9b9c55","bytes":372,"LF":1,"version_sha256_short12":"32b3c02fe876","used_for":"命名格的行与各次操作数","root":"YAML document","pointer":"/coordinates/Q05/e08"},"edge_definition":{"file":"facts-and-boundaries.yaml","lines":[2107,2107],"sha256_short12":"e6ef9b62b28e","bytes":59,"LF":1,"version_sha256_short12":"32b3c02fe876","used_for":"YAML 边定义","root":"YAML document","pointer":"/graph_edges/e08"},"operand_locations":[{"pointer":"/coordinates/Q05/e08/observations/0","line":2153,"sha256_short12":"09c2ac9b9c55","visit":3},{"pointer":"/coordinates/Q05/e08/observations/1","line":2153,"sha256_short12":"09c2ac9b9c55","visit":6}]}
{"case":"Q07","edge":"e01","source_node":"E","target_node":"L","condition":"p = &file_systems","value":{"from":"E","to":"L","condition":"p = &file_systems","reached":true,"reaches":1,"count":1,"zero_reason":null,"observations":[{"visit":0,"selected":true,"actual_edge":"e01","direct_reason":null,"slot":"HEAD","object":"S","p_assigned":"HEAD","slot_context_only":true}]},"origin":{"file":"facts-and-boundaries.yaml","lines":[2164,2164],"sha256_short12":"c8879cc62de1","bytes":277,"LF":1,"version_sha256_short12":"32b3c02fe876","used_for":"命名格的行与各次操作数","root":"YAML document","pointer":"/coordinates/Q07/e01"},"edge_definition":{"file":"facts-and-boundaries.yaml","lines":[2100,2100],"sha256_short12":"7a4c25645467","bytes":61,"LF":1,"version_sha256_short12":"32b3c02fe876","used_for":"YAML 边定义","root":"YAML document","pointer":"/graph_edges/e01"},"operand_locations":[{"pointer":"/coordinates/Q07/e01/observations/0","line":2164,"sha256_short12":"c8879cc62de1","visit":0}]}
{"case":"Q07","edge":"e02","source_node":"L","target_node":"C","condition":"*p != NULL","value":{"from":"L","to":"C","condition":"*p != NULL","reached":true,"reaches":4,"count":3,"zero_reason":null,"observations":[{"visit":1,"selected":true,"actual_edge":"e02","direct_reason":null,"slot":"HEAD","object":"S","slot_nonempty":true},{"visit":5,"selected":true,"actual_edge":"e02","direct_reason":null,"slot":"S.next","object":"D","slot_nonempty":true},{"visit":9,"selected":true,"actual_edge":"e02","direct_reason":null,"slot":"D.next","object":"A","slot_nonempty":true},{"visit":13,"selected":false,"actual_edge":"e03","direct_reason":"本次操作数选择 e03","slot":"A.next","object":null,"slot_nonempty":false}]},"origin":{"file":"facts-and-boundaries.yaml","lines":[2165,2165],"sha256_short12":"c36f30d01ac3","bytes":630,"LF":1,"version_sha256_short12":"32b3c02fe876","used_for":"命名格的行与各次操作数","root":"YAML document","pointer":"/coordinates/Q07/e02"},"edge_definition":{"file":"facts-and-boundaries.yaml","lines":[2101,2101],"sha256_short12":"023aed9d420f","bytes":54,"LF":1,"version_sha256_short12":"32b3c02fe876","used_for":"YAML 边定义","root":"YAML document","pointer":"/graph_edges/e02"},"operand_locations":[{"pointer":"/coordinates/Q07/e02/observations/0","line":2165,"sha256_short12":"c36f30d01ac3","visit":1},{"pointer":"/coordinates/Q07/e02/observations/1","line":2165,"sha256_short12":"c36f30d01ac3","visit":5},{"pointer":"/coordinates/Q07/e02/observations/2","line":2165,"sha256_short12":"c36f30d01ac3","visit":9},{"pointer":"/coordinates/Q07/e02/observations/3","line":2165,"sha256_short12":"c36f30d01ac3","visit":13}]}
{"case":"Q07","edge":"e03","source_node":"L","target_node":"T","condition":"*p == NULL","value":{"from":"L","to":"T","condition":"*p == NULL","reached":true,"reaches":4,"count":1,"zero_reason":null,"observations":[{"visit":1,"selected":false,"actual_edge":"e02","direct_reason":"本次操作数选择 e02","slot":"HEAD","object":"S","slot_nonempty":true},{"visit":5,"selected":false,"actual_edge":"e02","direct_reason":"本次操作数选择 e02","slot":"S.next","object":"D","slot_nonempty":true},{"visit":9,"selected":false,"actual_edge":"e02","direct_reason":"本次操作数选择 e02","slot":"D.next","object":"A","slot_nonempty":true},{"visit":13,"selected":true,"actual_edge":"e03","direct_reason":null,"slot":"A.next","object":null,"slot_nonempty":false}]},"origin":{"file":"facts-and-boundaries.yaml","lines":[2166,2166],"sha256_short12":"df2f7785864e","bytes":678,"LF":1,"version_sha256_short12":"32b3c02fe876","used_for":"命名格的行与各次操作数","root":"YAML document","pointer":"/coordinates/Q07/e03"},"edge_definition":{"file":"facts-and-boundaries.yaml","lines":[2102,2102],"sha256_short12":"c19a5f8f5f2f","bytes":54,"LF":1,"version_sha256_short12":"32b3c02fe876","used_for":"YAML 边定义","root":"YAML document","pointer":"/graph_edges/e03"},"operand_locations":[{"pointer":"/coordinates/Q07/e03/observations/0","line":2166,"sha256_short12":"df2f7785864e","visit":1},{"pointer":"/coordinates/Q07/e03/observations/1","line":2166,"sha256_short12":"df2f7785864e","visit":5},{"pointer":"/coordinates/Q07/e03/observations/2","line":2166,"sha256_short12":"df2f7785864e","visit":9},{"pointer":"/coordinates/Q07/e03/observations/3","line":2166,"sha256_short12":"df2f7785864e","visit":13}]}
{"case":"Q07","edge":"e04","source_node":"C","target_node":"Z","condition":"strncmp(...) == 0","value":{"from":"C","to":"Z","condition":"strncmp(...) == 0","reached":true,"reaches":3,"count":3,"zero_reason":null,"observations":[{"visit":2,"selected":true,"actual_edge":"e04","direct_reason":null,"slot":"HEAD","object":"S","candidate":"filesystems","query":"","len":0,"compared":[],"strncmp":0,"compare_stop":"count_exhausted"},{"visit":6,"selected":true,"actual_edge":"e04","direct_reason":null,"slot":"S.next","object":"D","candidate":"devtmpfs","query":"","len":0,"compared":[],"strncmp":0,"compare_stop":"count_exhausted"},{"visit":10,"selected":true,"actual_edge":"e04","direct_reason":null,"slot":"D.next","object":"A","candidate":"vfat","query":"","len":0,"compared":[],"strncmp":0,"compare_stop":"count_exhausted"}]},"origin":{"file":"facts-and-boundaries.yaml","lines":[2167,2167],"sha256_short12":"fa5f9828a00f","bytes":731,"LF":1,"version_sha256_short12":"32b3c02fe876","used_for":"命名格的行与各次操作数","root":"YAML document","pointer":"/coordinates/Q07/e04"},"edge_definition":{"file":"facts-and-boundaries.yaml","lines":[2103,2103],"sha256_short12":"b13dd91c052a","bytes":61,"LF":1,"version_sha256_short12":"32b3c02fe876","used_for":"YAML 边定义","root":"YAML document","pointer":"/graph_edges/e04"},"operand_locations":[{"pointer":"/coordinates/Q07/e04/observations/0","line":2167,"sha256_short12":"fa5f9828a00f","visit":2},{"pointer":"/coordinates/Q07/e04/observations/1","line":2167,"sha256_short12":"fa5f9828a00f","visit":6},{"pointer":"/coordinates/Q07/e04/observations/2","line":2167,"sha256_short12":"fa5f9828a00f","visit":10}]}
{"case":"Q07","edge":"e05","source_node":"C","target_node":"N","condition":"strncmp(...) != 0","value":{"from":"C","to":"N","condition":"strncmp(...) != 0","reached":true,"reaches":3,"count":0,"zero_reason":"源已到达，各次选另一有向边","observations":[{"visit":2,"selected":false,"actual_edge":"e04","direct_reason":"本次操作数选择 e04","slot":"HEAD","object":"S","candidate":"filesystems","query":"","len":0,"compared":[],"strncmp":0,"compare_stop":"count_exhausted"},{"visit":6,"selected":false,"actual_edge":"e04","direct_reason":"本次操作数选择 e04","slot":"S.next","object":"D","candidate":"devtmpfs","query":"","len":0,"compared":[],"strncmp":0,"compare_stop":"count_exhausted"},{"visit":10,"selected":false,"actual_edge":"e04","direct_reason":"本次操作数选择 e04","slot":"D.next","object":"A","candidate":"vfat","query":"","len":0,"compared":[],"strncmp":0,"compare_stop":"count_exhausted"}]},"origin":{"file":"facts-and-boundaries.yaml","lines":[2168,2168],"sha256_short12":"8745cf496a49","bytes":840,"LF":1,"version_sha256_short12":"32b3c02fe876","used_for":"命名格的行与各次操作数","root":"YAML document","pointer":"/coordinates/Q07/e05"},"edge_definition":{"file":"facts-and-boundaries.yaml","lines":[2104,2104],"sha256_short12":"323c869979ae","bytes":61,"LF":1,"version_sha256_short12":"32b3c02fe876","used_for":"YAML 边定义","root":"YAML document","pointer":"/graph_edges/e05"},"operand_locations":[{"pointer":"/coordinates/Q07/e05/observations/0","line":2168,"sha256_short12":"8745cf496a49","visit":2},{"pointer":"/coordinates/Q07/e05/observations/1","line":2168,"sha256_short12":"8745cf496a49","visit":6},{"pointer":"/coordinates/Q07/e05/observations/2","line":2168,"sha256_short12":"8745cf496a49","visit":10}]}
{"case":"Q07","edge":"e06","source_node":"Z","target_node":"H","condition":"(*p)->name[len] == 0","value":{"from":"Z","to":"H","condition":"(*p)->name[len] == 0","reached":true,"reaches":3,"count":0,"zero_reason":"源已到达，各次选另一有向边","observations":[{"visit":3,"selected":false,"actual_edge":"e07","direct_reason":"本次操作数选择 e07","slot":"HEAD","object":"S","candidate":"filesystems","index":0,"candidate_byte":102},{"visit":7,"selected":false,"actual_edge":"e07","direct_reason":"本次操作数选择 e07","slot":"S.next","object":"D","candidate":"devtmpfs","index":0,"candidate_byte":100},{"visit":11,"selected":false,"actual_edge":"e07","direct_reason":"本次操作数选择 e07","slot":"D.next","object":"A","candidate":"vfat","index":0,"candidate_byte":118}]},"origin":{"file":"facts-and-boundaries.yaml","lines":[2169,2169],"sha256_short12":"15229b6980f9","bytes":702,"LF":1,"version_sha256_short12":"32b3c02fe876","used_for":"命名格的行与各次操作数","root":"YAML document","pointer":"/coordinates/Q07/e06"},"edge_definition":{"file":"facts-and-boundaries.yaml","lines":[2105,2105],"sha256_short12":"42aba6be387b","bytes":64,"LF":1,"version_sha256_short12":"32b3c02fe876","used_for":"YAML 边定义","root":"YAML document","pointer":"/graph_edges/e06"},"operand_locations":[{"pointer":"/coordinates/Q07/e06/observations/0","line":2169,"sha256_short12":"15229b6980f9","visit":3},{"pointer":"/coordinates/Q07/e06/observations/1","line":2169,"sha256_short12":"15229b6980f9","visit":7},{"pointer":"/coordinates/Q07/e06/observations/2","line":2169,"sha256_short12":"15229b6980f9","visit":11}]}
{"case":"Q07","edge":"e07","source_node":"Z","target_node":"N","condition":"(*p)->name[len] != 0","value":{"from":"Z","to":"N","condition":"(*p)->name[len] != 0","reached":true,"reaches":3,"count":3,"zero_reason":null,"observations":[{"visit":3,"selected":true,"actual_edge":"e07","direct_reason":null,"slot":"HEAD","object":"S","candidate":"filesystems","index":0,"candidate_byte":102},{"visit":7,"selected":true,"actual_edge":"e07","direct_reason":null,"slot":"S.next","object":"D","candidate":"devtmpfs","index":0,"candidate_byte":100},{"visit":11,"selected":true,"actual_edge":"e07","direct_reason":null,"slot":"D.next","object":"A","candidate":"vfat","index":0,"candidate_byte":118}]},"origin":{"file":"facts-and-boundaries.yaml","lines":[2170,2170],"sha256_short12":"f18ba14c5afa","bytes":593,"LF":1,"version_sha256_short12":"32b3c02fe876","used_for":"命名格的行与各次操作数","root":"YAML document","pointer":"/coordinates/Q07/e07"},"edge_definition":{"file":"facts-and-boundaries.yaml","lines":[2106,2106],"sha256_short12":"c54f6b780454","bytes":64,"LF":1,"version_sha256_short12":"32b3c02fe876","used_for":"YAML 边定义","root":"YAML document","pointer":"/graph_edges/e07"},"operand_locations":[{"pointer":"/coordinates/Q07/e07/observations/0","line":2170,"sha256_short12":"f18ba14c5afa","visit":3},{"pointer":"/coordinates/Q07/e07/observations/1","line":2170,"sha256_short12":"f18ba14c5afa","visit":7},{"pointer":"/coordinates/Q07/e07/observations/2","line":2170,"sha256_short12":"f18ba14c5afa","visit":11}]}
{"case":"Q07","edge":"e08","source_node":"N","target_node":"L","condition":"p = &(*p)->next","value":{"from":"N","to":"L","condition":"p = &(*p)->next","reached":true,"reaches":3,"count":3,"zero_reason":null,"observations":[{"visit":4,"selected":true,"actual_edge":"e08","direct_reason":null,"slot":"HEAD","object":"S","p_assigned":"S.next"},{"visit":8,"selected":true,"actual_edge":"e08","direct_reason":null,"slot":"S.next","object":"D","p_assigned":"D.next"},{"visit":12,"selected":true,"actual_edge":"e08","direct_reason":null,"slot":"D.next","object":"A","p_assigned":"A.next"}]},"origin":{"file":"facts-and-boundaries.yaml","lines":[2171,2171],"sha256_short12":"c2a4124e6cde","bytes":493,"LF":1,"version_sha256_short12":"32b3c02fe876","used_for":"命名格的行与各次操作数","root":"YAML document","pointer":"/coordinates/Q07/e08"},"edge_definition":{"file":"facts-and-boundaries.yaml","lines":[2107,2107],"sha256_short12":"e6ef9b62b28e","bytes":59,"LF":1,"version_sha256_short12":"32b3c02fe876","used_for":"YAML 边定义","root":"YAML document","pointer":"/graph_edges/e08"},"operand_locations":[{"pointer":"/coordinates/Q07/e08/observations/0","line":2171,"sha256_short12":"c2a4124e6cde","visit":4},{"pointer":"/coordinates/Q07/e08/observations/1","line":2171,"sha256_short12":"c2a4124e6cde","visit":8},{"pointer":"/coordinates/Q07/e08/observations/2","line":2171,"sha256_short12":"c2a4124e6cde","visit":12}]}
```

## B 路 24 格样本

```jsonl
{"case":"Q03","edge":"e01","source_node":"E","target_node":"L","condition":"p = &file_systems","value":{"from":"E","to":"L","condition":"p = &file_systems","reached":true,"reaches":1,"count":1,"zero_reason":null,"observations":[{"visit":0,"selected":true,"actual_edge":"e01","direct_reason":null,"slot":"HEAD","object":"S","p_assigned":"HEAD","slot_context_only":true}]},"origin":{"file":"kernel-fs-type-registry-paths.dot","lines":[1932,1932],"sha256_short12":"87b9fb566c37","bytes":331,"LF":1,"version_sha256_short12":"5ba240cc1c6f","used_for":"实体 record 内当前坐标的字符串分段","root":"DOT record 解码后的 JSON 根","pointer":"/coordinates/Q03"},"edge_definition":{"file":"kernel-fs-type-registry-paths.dot","lines":[1929,1937],"sha256_short12":"84407b15d714","bytes":2484,"LF":9,"version_sha256_short12":"5ba240cc1c6f","used_for":"实体边、id、两端、label 和完整 record","edge_id":"e01","direction":"E->L","attribute":"record","parser":"DOT 双引号串经 + 拼接，解码字符串为 JSON；以边 id 及端点选择实体"},"operand_locations":[{"pointer":"/coordinates/Q03/observations/0","line":1932,"sha256_short12":"87b9fb566c37","visit":0}]}
{"case":"Q03","edge":"e02","source_node":"L","target_node":"C","condition":"*p != NULL","value":{"from":"L","to":"C","condition":"*p != NULL","reached":true,"reaches":4,"count":3,"zero_reason":null,"observations":[{"visit":1,"selected":true,"actual_edge":"e02","direct_reason":null,"slot":"HEAD","object":"S","slot_nonempty":true},{"visit":4,"selected":true,"actual_edge":"e02","direct_reason":null,"slot":"S.next","object":"D","slot_nonempty":true},{"visit":8,"selected":true,"actual_edge":"e02","direct_reason":null,"slot":"D.next","object":"A","slot_nonempty":true},{"visit":11,"selected":false,"actual_edge":"e03","direct_reason":"本次操作数选择 e03","slot":"A.next","object":null,"slot_nonempty":false}]},"origin":{"file":"kernel-fs-type-registry-paths.dot","lines":[1941,1941],"sha256_short12":"35b3093e3678","bytes":740,"LF":1,"version_sha256_short12":"5ba240cc1c6f","used_for":"实体 record 内当前坐标的字符串分段","root":"DOT record 解码后的 JSON 根","pointer":"/coordinates/Q03"},"edge_definition":{"file":"kernel-fs-type-registry-paths.dot","lines":[1938,1946],"sha256_short12":"6f10b0e6efd5","bytes":4319,"LF":9,"version_sha256_short12":"5ba240cc1c6f","used_for":"实体边、id、两端、label 和完整 record","edge_id":"e02","direction":"L->C","attribute":"record","parser":"DOT 双引号串经 + 拼接，解码字符串为 JSON；以边 id 及端点选择实体"},"operand_locations":[{"pointer":"/coordinates/Q03/observations/0","line":1941,"sha256_short12":"35b3093e3678","visit":1},{"pointer":"/coordinates/Q03/observations/1","line":1941,"sha256_short12":"35b3093e3678","visit":4},{"pointer":"/coordinates/Q03/observations/2","line":1941,"sha256_short12":"35b3093e3678","visit":8},{"pointer":"/coordinates/Q03/observations/3","line":1941,"sha256_short12":"35b3093e3678","visit":11}]}
{"case":"Q03","edge":"e03","source_node":"L","target_node":"T","condition":"*p == NULL","value":{"from":"L","to":"T","condition":"*p == NULL","reached":true,"reaches":4,"count":1,"zero_reason":null,"observations":[{"visit":1,"selected":false,"actual_edge":"e02","direct_reason":"本次操作数选择 e02","slot":"HEAD","object":"S","slot_nonempty":true},{"visit":4,"selected":false,"actual_edge":"e02","direct_reason":"本次操作数选择 e02","slot":"S.next","object":"D","slot_nonempty":true},{"visit":8,"selected":false,"actual_edge":"e02","direct_reason":"本次操作数选择 e02","slot":"D.next","object":"A","slot_nonempty":true},{"visit":11,"selected":true,"actual_edge":"e03","direct_reason":null,"slot":"A.next","object":null,"slot_nonempty":false}]},"origin":{"file":"kernel-fs-type-registry-paths.dot","lines":[1950,1950],"sha256_short12":"a7fee46f3990","bytes":792,"LF":1,"version_sha256_short12":"5ba240cc1c6f","used_for":"实体 record 内当前坐标的字符串分段","root":"DOT record 解码后的 JSON 根","pointer":"/coordinates/Q03"},"edge_definition":{"file":"kernel-fs-type-registry-paths.dot","lines":[1947,1955],"sha256_short12":"fe66d05c1b1e","bytes":4735,"LF":9,"version_sha256_short12":"5ba240cc1c6f","used_for":"实体边、id、两端、label 和完整 record","edge_id":"e03","direction":"L->T","attribute":"record","parser":"DOT 双引号串经 + 拼接，解码字符串为 JSON；以边 id 及端点选择实体"},"operand_locations":[{"pointer":"/coordinates/Q03/observations/0","line":1950,"sha256_short12":"a7fee46f3990","visit":1},{"pointer":"/coordinates/Q03/observations/1","line":1950,"sha256_short12":"a7fee46f3990","visit":4},{"pointer":"/coordinates/Q03/observations/2","line":1950,"sha256_short12":"a7fee46f3990","visit":8},{"pointer":"/coordinates/Q03/observations/3","line":1950,"sha256_short12":"a7fee46f3990","visit":11}]}
{"case":"Q03","edge":"e04","source_node":"C","target_node":"Z","condition":"strncmp(...) == 0","value":{"from":"C","to":"Z","condition":"strncmp(...) == 0","reached":true,"reaches":3,"count":1,"zero_reason":null,"observations":[{"visit":2,"selected":false,"actual_edge":"e05","direct_reason":"本次操作数选择 e05","slot":"HEAD","object":"S","candidate":"filesystems","query":"dev","len":3,"compared":[[0,102,100]],"strncmp":1,"compare_stop":"first_difference"},{"visit":5,"selected":true,"actual_edge":"e04","direct_reason":null,"slot":"S.next","object":"D","candidate":"devtmpfs","query":"dev","len":3,"compared":[[0,100,100],[1,101,101],[2,118,118]],"strncmp":0,"compare_stop":"count_exhausted"},{"visit":9,"selected":false,"actual_edge":"e05","direct_reason":"本次操作数选择 e05","slot":"D.next","object":"A","candidate":"vfat","query":"dev","len":3,"compared":[[0,118,100]],"strncmp":1,"compare_stop":"first_difference"}]},"origin":{"file":"kernel-fs-type-registry-paths.dot","lines":[1959,1959],"sha256_short12":"a3fb5c3c2bb3","bytes":988,"LF":1,"version_sha256_short12":"5ba240cc1c6f","used_for":"实体 record 内当前坐标的字符串分段","root":"DOT record 解码后的 JSON 根","pointer":"/coordinates/Q03"},"edge_definition":{"file":"kernel-fs-type-registry-paths.dot","lines":[1956,1964],"sha256_short12":"4c3f5450a733","bytes":6320,"LF":9,"version_sha256_short12":"5ba240cc1c6f","used_for":"实体边、id、两端、label 和完整 record","edge_id":"e04","direction":"C->Z","attribute":"record","parser":"DOT 双引号串经 + 拼接，解码字符串为 JSON；以边 id 及端点选择实体"},"operand_locations":[{"pointer":"/coordinates/Q03/observations/0","line":1959,"sha256_short12":"a3fb5c3c2bb3","visit":2},{"pointer":"/coordinates/Q03/observations/1","line":1959,"sha256_short12":"a3fb5c3c2bb3","visit":5},{"pointer":"/coordinates/Q03/observations/2","line":1959,"sha256_short12":"a3fb5c3c2bb3","visit":9}]}
{"case":"Q03","edge":"e05","source_node":"C","target_node":"N","condition":"strncmp(...) != 0","value":{"from":"C","to":"N","condition":"strncmp(...) != 0","reached":true,"reaches":3,"count":2,"zero_reason":null,"observations":[{"visit":2,"selected":true,"actual_edge":"e05","direct_reason":null,"slot":"HEAD","object":"S","candidate":"filesystems","query":"dev","len":3,"compared":[[0,102,100]],"strncmp":1,"compare_stop":"first_difference"},{"visit":5,"selected":false,"actual_edge":"e04","direct_reason":"本次操作数选择 e04","slot":"S.next","object":"D","candidate":"devtmpfs","query":"dev","len":3,"compared":[[0,100,100],[1,101,101],[2,118,118]],"strncmp":0,"compare_stop":"count_exhausted"},{"visit":9,"selected":true,"actual_edge":"e05","direct_reason":null,"slot":"D.next","object":"A","candidate":"vfat","query":"dev","len":3,"compared":[[0,118,100]],"strncmp":1,"compare_stop":"first_difference"}]},"origin":{"file":"kernel-fs-type-registry-paths.dot","lines":[1968,1968],"sha256_short12":"0897279be748","bytes":962,"LF":1,"version_sha256_short12":"5ba240cc1c6f","used_for":"实体 record 内当前坐标的字符串分段","root":"DOT record 解码后的 JSON 根","pointer":"/coordinates/Q03"},"edge_definition":{"file":"kernel-fs-type-registry-paths.dot","lines":[1965,1973],"sha256_short12":"6b56dfac683c","bytes":6281,"LF":9,"version_sha256_short12":"5ba240cc1c6f","used_for":"实体边、id、两端、label 和完整 record","edge_id":"e05","direction":"C->N","attribute":"record","parser":"DOT 双引号串经 + 拼接，解码字符串为 JSON；以边 id 及端点选择实体"},"operand_locations":[{"pointer":"/coordinates/Q03/observations/0","line":1968,"sha256_short12":"0897279be748","visit":2},{"pointer":"/coordinates/Q03/observations/1","line":1968,"sha256_short12":"0897279be748","visit":5},{"pointer":"/coordinates/Q03/observations/2","line":1968,"sha256_short12":"0897279be748","visit":9}]}
{"case":"Q03","edge":"e06","source_node":"Z","target_node":"H","condition":"(*p)->name[len] == 0","value":{"from":"Z","to":"H","condition":"(*p)->name[len] == 0","reached":true,"reaches":1,"count":0,"zero_reason":"源已到达，各次选另一有向边","observations":[{"visit":6,"selected":false,"actual_edge":"e07","direct_reason":"本次操作数选择 e07","slot":"S.next","object":"D","candidate":"devtmpfs","index":3,"candidate_byte":116}]},"origin":{"file":"kernel-fs-type-registry-paths.dot","lines":[1977,1977],"sha256_short12":"fd44b66cd51f","bytes":412,"LF":1,"version_sha256_short12":"5ba240cc1c6f","used_for":"实体 record 内当前坐标的字符串分段","root":"DOT record 解码后的 JSON 根","pointer":"/coordinates/Q03"},"edge_definition":{"file":"kernel-fs-type-registry-paths.dot","lines":[1974,1982],"sha256_short12":"09f0ca2552a0","bytes":2886,"LF":9,"version_sha256_short12":"5ba240cc1c6f","used_for":"实体边、id、两端、label 和完整 record","edge_id":"e06","direction":"Z->H","attribute":"record","parser":"DOT 双引号串经 + 拼接，解码字符串为 JSON；以边 id 及端点选择实体"},"operand_locations":[{"pointer":"/coordinates/Q03/observations/0","line":1977,"sha256_short12":"fd44b66cd51f","visit":6}]}
{"case":"Q03","edge":"e07","source_node":"Z","target_node":"N","condition":"(*p)->name[len] != 0","value":{"from":"Z","to":"N","condition":"(*p)->name[len] != 0","reached":true,"reaches":1,"count":1,"zero_reason":null,"observations":[{"visit":6,"selected":true,"actual_edge":"e07","direct_reason":null,"slot":"S.next","object":"D","candidate":"devtmpfs","index":3,"candidate_byte":116}]},"origin":{"file":"kernel-fs-type-registry-paths.dot","lines":[1986,1986],"sha256_short12":"bc6975e27b34","bytes":347,"LF":1,"version_sha256_short12":"5ba240cc1c6f","used_for":"实体 record 内当前坐标的字符串分段","root":"DOT record 解码后的 JSON 根","pointer":"/coordinates/Q03"},"edge_definition":{"file":"kernel-fs-type-registry-paths.dot","lines":[1983,1991],"sha256_short12":"2af0ffdb9215","bytes":2899,"LF":9,"version_sha256_short12":"5ba240cc1c6f","used_for":"实体边、id、两端、label 和完整 record","edge_id":"e07","direction":"Z->N","attribute":"record","parser":"DOT 双引号串经 + 拼接，解码字符串为 JSON；以边 id 及端点选择实体"},"operand_locations":[{"pointer":"/coordinates/Q03/observations/0","line":1986,"sha256_short12":"bc6975e27b34","visit":6}]}
{"case":"Q03","edge":"e08","source_node":"N","target_node":"L","condition":"p = &(*p)->next","value":{"from":"N","to":"L","condition":"p = &(*p)->next","reached":true,"reaches":3,"count":3,"zero_reason":null,"observations":[{"visit":3,"selected":true,"actual_edge":"e08","direct_reason":null,"slot":"HEAD","object":"S","p_assigned":"S.next"},{"visit":7,"selected":true,"actual_edge":"e08","direct_reason":null,"slot":"S.next","object":"D","p_assigned":"D.next"},{"visit":10,"selected":true,"actual_edge":"e08","direct_reason":null,"slot":"D.next","object":"A","p_assigned":"A.next"}]},"origin":{"file":"kernel-fs-type-registry-paths.dot","lines":[1995,1995],"sha256_short12":"abfcee382adc","bytes":589,"LF":1,"version_sha256_short12":"5ba240cc1c6f","used_for":"实体 record 内当前坐标的字符串分段","root":"DOT record 解码后的 JSON 根","pointer":"/coordinates/Q03"},"edge_definition":{"file":"kernel-fs-type-registry-paths.dot","lines":[1992,2000],"sha256_short12":"88fb447c696b","bytes":3412,"LF":9,"version_sha256_short12":"5ba240cc1c6f","used_for":"实体边、id、两端、label 和完整 record","edge_id":"e08","direction":"N->L","attribute":"record","parser":"DOT 双引号串经 + 拼接，解码字符串为 JSON；以边 id 及端点选择实体"},"operand_locations":[{"pointer":"/coordinates/Q03/observations/0","line":1995,"sha256_short12":"abfcee382adc","visit":3},{"pointer":"/coordinates/Q03/observations/1","line":1995,"sha256_short12":"abfcee382adc","visit":7},{"pointer":"/coordinates/Q03/observations/2","line":1995,"sha256_short12":"abfcee382adc","visit":10}]}
{"case":"Q05","edge":"e01","source_node":"E","target_node":"L","condition":"p = &file_systems","value":{"from":"E","to":"L","condition":"p = &file_systems","reached":true,"reaches":1,"count":1,"zero_reason":null,"observations":[{"visit":0,"selected":true,"actual_edge":"e01","direct_reason":null,"slot":"HEAD","object":"S","p_assigned":"HEAD","slot_context_only":true}]},"origin":{"file":"kernel-fs-type-registry-paths.dot","lines":[1934,1934],"sha256_short12":"a31745176feb","bytes":331,"LF":1,"version_sha256_short12":"5ba240cc1c6f","used_for":"实体 record 内当前坐标的字符串分段","root":"DOT record 解码后的 JSON 根","pointer":"/coordinates/Q05"},"edge_definition":{"file":"kernel-fs-type-registry-paths.dot","lines":[1929,1937],"sha256_short12":"84407b15d714","bytes":2484,"LF":9,"version_sha256_short12":"5ba240cc1c6f","used_for":"实体边、id、两端、label 和完整 record","edge_id":"e01","direction":"E->L","attribute":"record","parser":"DOT 双引号串经 + 拼接，解码字符串为 JSON；以边 id 及端点选择实体"},"operand_locations":[{"pointer":"/coordinates/Q05/observations/0","line":1934,"sha256_short12":"a31745176feb","visit":0}]}
{"case":"Q05","edge":"e02","source_node":"L","target_node":"C","condition":"*p != NULL","value":{"from":"L","to":"C","condition":"*p != NULL","reached":true,"reaches":3,"count":3,"zero_reason":null,"observations":[{"visit":1,"selected":true,"actual_edge":"e02","direct_reason":null,"slot":"HEAD","object":"S","slot_nonempty":true},{"visit":4,"selected":true,"actual_edge":"e02","direct_reason":null,"slot":"S.next","object":"D","slot_nonempty":true},{"visit":7,"selected":true,"actual_edge":"e02","direct_reason":null,"slot":"D.next","object":"A","slot_nonempty":true}]},"origin":{"file":"kernel-fs-type-registry-paths.dot","lines":[1943,1943],"sha256_short12":"84150c5f8064","bytes":574,"LF":1,"version_sha256_short12":"5ba240cc1c6f","used_for":"实体 record 内当前坐标的字符串分段","root":"DOT record 解码后的 JSON 根","pointer":"/coordinates/Q05"},"edge_definition":{"file":"kernel-fs-type-registry-paths.dot","lines":[1938,1946],"sha256_short12":"6f10b0e6efd5","bytes":4319,"LF":9,"version_sha256_short12":"5ba240cc1c6f","used_for":"实体边、id、两端、label 和完整 record","edge_id":"e02","direction":"L->C","attribute":"record","parser":"DOT 双引号串经 + 拼接，解码字符串为 JSON；以边 id 及端点选择实体"},"operand_locations":[{"pointer":"/coordinates/Q05/observations/0","line":1943,"sha256_short12":"84150c5f8064","visit":1},{"pointer":"/coordinates/Q05/observations/1","line":1943,"sha256_short12":"84150c5f8064","visit":4},{"pointer":"/coordinates/Q05/observations/2","line":1943,"sha256_short12":"84150c5f8064","visit":7}]}
{"case":"Q05","edge":"e03","source_node":"L","target_node":"T","condition":"*p == NULL","value":{"from":"L","to":"T","condition":"*p == NULL","reached":true,"reaches":3,"count":0,"zero_reason":"源已到达，各次选另一有向边","observations":[{"visit":1,"selected":false,"actual_edge":"e02","direct_reason":"本次操作数选择 e02","slot":"HEAD","object":"S","slot_nonempty":true},{"visit":4,"selected":false,"actual_edge":"e02","direct_reason":"本次操作数选择 e02","slot":"S.next","object":"D","slot_nonempty":true},{"visit":7,"selected":false,"actual_edge":"e02","direct_reason":"本次操作数选择 e02","slot":"D.next","object":"A","slot_nonempty":true}]},"origin":{"file":"kernel-fs-type-registry-paths.dot","lines":[1952,1952],"sha256_short12":"1a96558e5b48","bytes":691,"LF":1,"version_sha256_short12":"5ba240cc1c6f","used_for":"实体 record 内当前坐标的字符串分段","root":"DOT record 解码后的 JSON 根","pointer":"/coordinates/Q05"},"edge_definition":{"file":"kernel-fs-type-registry-paths.dot","lines":[1947,1955],"sha256_short12":"fe66d05c1b1e","bytes":4735,"LF":9,"version_sha256_short12":"5ba240cc1c6f","used_for":"实体边、id、两端、label 和完整 record","edge_id":"e03","direction":"L->T","attribute":"record","parser":"DOT 双引号串经 + 拼接，解码字符串为 JSON；以边 id 及端点选择实体"},"operand_locations":[{"pointer":"/coordinates/Q05/observations/0","line":1952,"sha256_short12":"1a96558e5b48","visit":1},{"pointer":"/coordinates/Q05/observations/1","line":1952,"sha256_short12":"1a96558e5b48","visit":4},{"pointer":"/coordinates/Q05/observations/2","line":1952,"sha256_short12":"1a96558e5b48","visit":7}]}
{"case":"Q05","edge":"e04","source_node":"C","target_node":"Z","condition":"strncmp(...) == 0","value":{"from":"C","to":"Z","condition":"strncmp(...) == 0","reached":true,"reaches":3,"count":1,"zero_reason":null,"observations":[{"visit":2,"selected":false,"actual_edge":"e05","direct_reason":"本次操作数选择 e05","slot":"HEAD","object":"S","candidate":"filesystems","query":"vfat","len":4,"compared":[[0,102,118]],"strncmp":-1,"compare_stop":"first_difference"},{"visit":5,"selected":false,"actual_edge":"e05","direct_reason":"本次操作数选择 e05","slot":"S.next","object":"D","candidate":"devtmpfs","query":"vfat","len":4,"compared":[[0,100,118]],"strncmp":-1,"compare_stop":"first_difference"},{"visit":8,"selected":true,"actual_edge":"e04","direct_reason":null,"slot":"D.next","object":"A","candidate":"vfat","query":"vfat","len":4,"compared":[[0,118,118],[1,102,102],[2,97,97],[3,116,116]],"strncmp":0,"compare_stop":"count_exhausted"}]},"origin":{"file":"kernel-fs-type-registry-paths.dot","lines":[1961,1961],"sha256_short12":"57d8a999a5f9","bytes":1003,"LF":1,"version_sha256_short12":"5ba240cc1c6f","used_for":"实体 record 内当前坐标的字符串分段","root":"DOT record 解码后的 JSON 根","pointer":"/coordinates/Q05"},"edge_definition":{"file":"kernel-fs-type-registry-paths.dot","lines":[1956,1964],"sha256_short12":"4c3f5450a733","bytes":6320,"LF":9,"version_sha256_short12":"5ba240cc1c6f","used_for":"实体边、id、两端、label 和完整 record","edge_id":"e04","direction":"C->Z","attribute":"record","parser":"DOT 双引号串经 + 拼接，解码字符串为 JSON；以边 id 及端点选择实体"},"operand_locations":[{"pointer":"/coordinates/Q05/observations/0","line":1961,"sha256_short12":"57d8a999a5f9","visit":2},{"pointer":"/coordinates/Q05/observations/1","line":1961,"sha256_short12":"57d8a999a5f9","visit":5},{"pointer":"/coordinates/Q05/observations/2","line":1961,"sha256_short12":"57d8a999a5f9","visit":8}]}
{"case":"Q05","edge":"e05","source_node":"C","target_node":"N","condition":"strncmp(...) != 0","value":{"from":"C","to":"N","condition":"strncmp(...) != 0","reached":true,"reaches":3,"count":2,"zero_reason":null,"observations":[{"visit":2,"selected":true,"actual_edge":"e05","direct_reason":null,"slot":"HEAD","object":"S","candidate":"filesystems","query":"vfat","len":4,"compared":[[0,102,118]],"strncmp":-1,"compare_stop":"first_difference"},{"visit":5,"selected":true,"actual_edge":"e05","direct_reason":null,"slot":"S.next","object":"D","candidate":"devtmpfs","query":"vfat","len":4,"compared":[[0,100,118]],"strncmp":-1,"compare_stop":"first_difference"},{"visit":8,"selected":false,"actual_edge":"e04","direct_reason":"本次操作数选择 e04","slot":"D.next","object":"A","candidate":"vfat","query":"vfat","len":4,"compared":[[0,118,118],[1,102,102],[2,97,97],[3,116,116]],"strncmp":0,"compare_stop":"count_exhausted"}]},"origin":{"file":"kernel-fs-type-registry-paths.dot","lines":[1970,1970],"sha256_short12":"ca1464cc18c0","bytes":977,"LF":1,"version_sha256_short12":"5ba240cc1c6f","used_for":"实体 record 内当前坐标的字符串分段","root":"DOT record 解码后的 JSON 根","pointer":"/coordinates/Q05"},"edge_definition":{"file":"kernel-fs-type-registry-paths.dot","lines":[1965,1973],"sha256_short12":"6b56dfac683c","bytes":6281,"LF":9,"version_sha256_short12":"5ba240cc1c6f","used_for":"实体边、id、两端、label 和完整 record","edge_id":"e05","direction":"C->N","attribute":"record","parser":"DOT 双引号串经 + 拼接，解码字符串为 JSON；以边 id 及端点选择实体"},"operand_locations":[{"pointer":"/coordinates/Q05/observations/0","line":1970,"sha256_short12":"ca1464cc18c0","visit":2},{"pointer":"/coordinates/Q05/observations/1","line":1970,"sha256_short12":"ca1464cc18c0","visit":5},{"pointer":"/coordinates/Q05/observations/2","line":1970,"sha256_short12":"ca1464cc18c0","visit":8}]}
{"case":"Q05","edge":"e06","source_node":"Z","target_node":"H","condition":"(*p)->name[len] == 0","value":{"from":"Z","to":"H","condition":"(*p)->name[len] == 0","reached":true,"reaches":1,"count":1,"zero_reason":null,"observations":[{"visit":9,"selected":true,"actual_edge":"e06","direct_reason":null,"slot":"D.next","object":"A","candidate":"vfat","index":4,"candidate_byte":0}]},"origin":{"file":"kernel-fs-type-registry-paths.dot","lines":[1979,1979],"sha256_short12":"d5bfe9a3f401","bytes":341,"LF":1,"version_sha256_short12":"5ba240cc1c6f","used_for":"实体 record 内当前坐标的字符串分段","root":"DOT record 解码后的 JSON 根","pointer":"/coordinates/Q05"},"edge_definition":{"file":"kernel-fs-type-registry-paths.dot","lines":[1974,1982],"sha256_short12":"09f0ca2552a0","bytes":2886,"LF":9,"version_sha256_short12":"5ba240cc1c6f","used_for":"实体边、id、两端、label 和完整 record","edge_id":"e06","direction":"Z->H","attribute":"record","parser":"DOT 双引号串经 + 拼接，解码字符串为 JSON；以边 id 及端点选择实体"},"operand_locations":[{"pointer":"/coordinates/Q05/observations/0","line":1979,"sha256_short12":"d5bfe9a3f401","visit":9}]}
{"case":"Q05","edge":"e07","source_node":"Z","target_node":"N","condition":"(*p)->name[len] != 0","value":{"from":"Z","to":"N","condition":"(*p)->name[len] != 0","reached":true,"reaches":1,"count":0,"zero_reason":"源已到达，各次选另一有向边","observations":[{"visit":9,"selected":false,"actual_edge":"e06","direct_reason":"本次操作数选择 e06","slot":"D.next","object":"A","candidate":"vfat","index":4,"candidate_byte":0}]},"origin":{"file":"kernel-fs-type-registry-paths.dot","lines":[1988,1988],"sha256_short12":"efa40ec8f8c8","bytes":406,"LF":1,"version_sha256_short12":"5ba240cc1c6f","used_for":"实体 record 内当前坐标的字符串分段","root":"DOT record 解码后的 JSON 根","pointer":"/coordinates/Q05"},"edge_definition":{"file":"kernel-fs-type-registry-paths.dot","lines":[1983,1991],"sha256_short12":"2af0ffdb9215","bytes":2899,"LF":9,"version_sha256_short12":"5ba240cc1c6f","used_for":"实体边、id、两端、label 和完整 record","edge_id":"e07","direction":"Z->N","attribute":"record","parser":"DOT 双引号串经 + 拼接，解码字符串为 JSON；以边 id 及端点选择实体"},"operand_locations":[{"pointer":"/coordinates/Q05/observations/0","line":1988,"sha256_short12":"efa40ec8f8c8","visit":9}]}
{"case":"Q05","edge":"e08","source_node":"N","target_node":"L","condition":"p = &(*p)->next","value":{"from":"N","to":"L","condition":"p = &(*p)->next","reached":true,"reaches":2,"count":2,"zero_reason":null,"observations":[{"visit":3,"selected":true,"actual_edge":"e08","direct_reason":null,"slot":"HEAD","object":"S","p_assigned":"S.next"},{"visit":6,"selected":true,"actual_edge":"e08","direct_reason":null,"slot":"S.next","object":"D","p_assigned":"D.next"}]},"origin":{"file":"kernel-fs-type-registry-paths.dot","lines":[1997,1997],"sha256_short12":"80b2059c1446","bytes":446,"LF":1,"version_sha256_short12":"5ba240cc1c6f","used_for":"实体 record 内当前坐标的字符串分段","root":"DOT record 解码后的 JSON 根","pointer":"/coordinates/Q05"},"edge_definition":{"file":"kernel-fs-type-registry-paths.dot","lines":[1992,2000],"sha256_short12":"88fb447c696b","bytes":3412,"LF":9,"version_sha256_short12":"5ba240cc1c6f","used_for":"实体边、id、两端、label 和完整 record","edge_id":"e08","direction":"N->L","attribute":"record","parser":"DOT 双引号串经 + 拼接，解码字符串为 JSON；以边 id 及端点选择实体"},"operand_locations":[{"pointer":"/coordinates/Q05/observations/0","line":1997,"sha256_short12":"80b2059c1446","visit":3},{"pointer":"/coordinates/Q05/observations/1","line":1997,"sha256_short12":"80b2059c1446","visit":6}]}
{"case":"Q07","edge":"e01","source_node":"E","target_node":"L","condition":"p = &file_systems","value":{"from":"E","to":"L","condition":"p = &file_systems","reached":true,"reaches":1,"count":1,"zero_reason":null,"observations":[{"visit":0,"selected":true,"actual_edge":"e01","direct_reason":null,"slot":"HEAD","object":"S","p_assigned":"HEAD","slot_context_only":true}]},"origin":{"file":"kernel-fs-type-registry-paths.dot","lines":[1936,1936],"sha256_short12":"3e2e8ffe77a4","bytes":330,"LF":1,"version_sha256_short12":"5ba240cc1c6f","used_for":"实体 record 内当前坐标的字符串分段","root":"DOT record 解码后的 JSON 根","pointer":"/coordinates/Q07"},"edge_definition":{"file":"kernel-fs-type-registry-paths.dot","lines":[1929,1937],"sha256_short12":"84407b15d714","bytes":2484,"LF":9,"version_sha256_short12":"5ba240cc1c6f","used_for":"实体边、id、两端、label 和完整 record","edge_id":"e01","direction":"E->L","attribute":"record","parser":"DOT 双引号串经 + 拼接，解码字符串为 JSON；以边 id 及端点选择实体"},"operand_locations":[{"pointer":"/coordinates/Q07/observations/0","line":1936,"sha256_short12":"3e2e8ffe77a4","visit":0}]}
{"case":"Q07","edge":"e02","source_node":"L","target_node":"C","condition":"*p != NULL","value":{"from":"L","to":"C","condition":"*p != NULL","reached":true,"reaches":4,"count":3,"zero_reason":null,"observations":[{"visit":1,"selected":true,"actual_edge":"e02","direct_reason":null,"slot":"HEAD","object":"S","slot_nonempty":true},{"visit":5,"selected":true,"actual_edge":"e02","direct_reason":null,"slot":"S.next","object":"D","slot_nonempty":true},{"visit":9,"selected":true,"actual_edge":"e02","direct_reason":null,"slot":"D.next","object":"A","slot_nonempty":true},{"visit":13,"selected":false,"actual_edge":"e03","direct_reason":"本次操作数选择 e03","slot":"A.next","object":null,"slot_nonempty":false}]},"origin":{"file":"kernel-fs-type-registry-paths.dot","lines":[1945,1945],"sha256_short12":"f4adf2837df0","bytes":739,"LF":1,"version_sha256_short12":"5ba240cc1c6f","used_for":"实体 record 内当前坐标的字符串分段","root":"DOT record 解码后的 JSON 根","pointer":"/coordinates/Q07"},"edge_definition":{"file":"kernel-fs-type-registry-paths.dot","lines":[1938,1946],"sha256_short12":"6f10b0e6efd5","bytes":4319,"LF":9,"version_sha256_short12":"5ba240cc1c6f","used_for":"实体边、id、两端、label 和完整 record","edge_id":"e02","direction":"L->C","attribute":"record","parser":"DOT 双引号串经 + 拼接，解码字符串为 JSON；以边 id 及端点选择实体"},"operand_locations":[{"pointer":"/coordinates/Q07/observations/0","line":1945,"sha256_short12":"f4adf2837df0","visit":1},{"pointer":"/coordinates/Q07/observations/1","line":1945,"sha256_short12":"f4adf2837df0","visit":5},{"pointer":"/coordinates/Q07/observations/2","line":1945,"sha256_short12":"f4adf2837df0","visit":9},{"pointer":"/coordinates/Q07/observations/3","line":1945,"sha256_short12":"f4adf2837df0","visit":13}]}
{"case":"Q07","edge":"e03","source_node":"L","target_node":"T","condition":"*p == NULL","value":{"from":"L","to":"T","condition":"*p == NULL","reached":true,"reaches":4,"count":1,"zero_reason":null,"observations":[{"visit":1,"selected":false,"actual_edge":"e02","direct_reason":"本次操作数选择 e02","slot":"HEAD","object":"S","slot_nonempty":true},{"visit":5,"selected":false,"actual_edge":"e02","direct_reason":"本次操作数选择 e02","slot":"S.next","object":"D","slot_nonempty":true},{"visit":9,"selected":false,"actual_edge":"e02","direct_reason":"本次操作数选择 e02","slot":"D.next","object":"A","slot_nonempty":true},{"visit":13,"selected":true,"actual_edge":"e03","direct_reason":null,"slot":"A.next","object":null,"slot_nonempty":false}]},"origin":{"file":"kernel-fs-type-registry-paths.dot","lines":[1954,1954],"sha256_short12":"e81c8a051089","bytes":791,"LF":1,"version_sha256_short12":"5ba240cc1c6f","used_for":"实体 record 内当前坐标的字符串分段","root":"DOT record 解码后的 JSON 根","pointer":"/coordinates/Q07"},"edge_definition":{"file":"kernel-fs-type-registry-paths.dot","lines":[1947,1955],"sha256_short12":"fe66d05c1b1e","bytes":4735,"LF":9,"version_sha256_short12":"5ba240cc1c6f","used_for":"实体边、id、两端、label 和完整 record","edge_id":"e03","direction":"L->T","attribute":"record","parser":"DOT 双引号串经 + 拼接，解码字符串为 JSON；以边 id 及端点选择实体"},"operand_locations":[{"pointer":"/coordinates/Q07/observations/0","line":1954,"sha256_short12":"e81c8a051089","visit":1},{"pointer":"/coordinates/Q07/observations/1","line":1954,"sha256_short12":"e81c8a051089","visit":5},{"pointer":"/coordinates/Q07/observations/2","line":1954,"sha256_short12":"e81c8a051089","visit":9},{"pointer":"/coordinates/Q07/observations/3","line":1954,"sha256_short12":"e81c8a051089","visit":13}]}
{"case":"Q07","edge":"e04","source_node":"C","target_node":"Z","condition":"strncmp(...) == 0","value":{"from":"C","to":"Z","condition":"strncmp(...) == 0","reached":true,"reaches":3,"count":3,"zero_reason":null,"observations":[{"visit":2,"selected":true,"actual_edge":"e04","direct_reason":null,"slot":"HEAD","object":"S","candidate":"filesystems","query":"","len":0,"compared":[],"strncmp":0,"compare_stop":"count_exhausted"},{"visit":6,"selected":true,"actual_edge":"e04","direct_reason":null,"slot":"S.next","object":"D","candidate":"devtmpfs","query":"","len":0,"compared":[],"strncmp":0,"compare_stop":"count_exhausted"},{"visit":10,"selected":true,"actual_edge":"e04","direct_reason":null,"slot":"D.next","object":"A","candidate":"vfat","query":"","len":0,"compared":[],"strncmp":0,"compare_stop":"count_exhausted"}]},"origin":{"file":"kernel-fs-type-registry-paths.dot","lines":[1963,1963],"sha256_short12":"723f5db34da5","bytes":868,"LF":1,"version_sha256_short12":"5ba240cc1c6f","used_for":"实体 record 内当前坐标的字符串分段","root":"DOT record 解码后的 JSON 根","pointer":"/coordinates/Q07"},"edge_definition":{"file":"kernel-fs-type-registry-paths.dot","lines":[1956,1964],"sha256_short12":"4c3f5450a733","bytes":6320,"LF":9,"version_sha256_short12":"5ba240cc1c6f","used_for":"实体边、id、两端、label 和完整 record","edge_id":"e04","direction":"C->Z","attribute":"record","parser":"DOT 双引号串经 + 拼接，解码字符串为 JSON；以边 id 及端点选择实体"},"operand_locations":[{"pointer":"/coordinates/Q07/observations/0","line":1963,"sha256_short12":"723f5db34da5","visit":2},{"pointer":"/coordinates/Q07/observations/1","line":1963,"sha256_short12":"723f5db34da5","visit":6},{"pointer":"/coordinates/Q07/observations/2","line":1963,"sha256_short12":"723f5db34da5","visit":10}]}
{"case":"Q07","edge":"e05","source_node":"C","target_node":"N","condition":"strncmp(...) != 0","value":{"from":"C","to":"N","condition":"strncmp(...) != 0","reached":true,"reaches":3,"count":0,"zero_reason":"源已到达，各次选另一有向边","observations":[{"visit":2,"selected":false,"actual_edge":"e04","direct_reason":"本次操作数选择 e04","slot":"HEAD","object":"S","candidate":"filesystems","query":"","len":0,"compared":[],"strncmp":0,"compare_stop":"count_exhausted"},{"visit":6,"selected":false,"actual_edge":"e04","direct_reason":"本次操作数选择 e04","slot":"S.next","object":"D","candidate":"devtmpfs","query":"","len":0,"compared":[],"strncmp":0,"compare_stop":"count_exhausted"},{"visit":10,"selected":false,"actual_edge":"e04","direct_reason":"本次操作数选择 e04","slot":"D.next","object":"A","candidate":"vfat","query":"","len":0,"compared":[],"strncmp":0,"compare_stop":"count_exhausted"}]},"origin":{"file":"kernel-fs-type-registry-paths.dot","lines":[1972,1972],"sha256_short12":"cb5c8a6633c7","bytes":985,"LF":1,"version_sha256_short12":"5ba240cc1c6f","used_for":"实体 record 内当前坐标的字符串分段","root":"DOT record 解码后的 JSON 根","pointer":"/coordinates/Q07"},"edge_definition":{"file":"kernel-fs-type-registry-paths.dot","lines":[1965,1973],"sha256_short12":"6b56dfac683c","bytes":6281,"LF":9,"version_sha256_short12":"5ba240cc1c6f","used_for":"实体边、id、两端、label 和完整 record","edge_id":"e05","direction":"C->N","attribute":"record","parser":"DOT 双引号串经 + 拼接，解码字符串为 JSON；以边 id 及端点选择实体"},"operand_locations":[{"pointer":"/coordinates/Q07/observations/0","line":1972,"sha256_short12":"cb5c8a6633c7","visit":2},{"pointer":"/coordinates/Q07/observations/1","line":1972,"sha256_short12":"cb5c8a6633c7","visit":6},{"pointer":"/coordinates/Q07/observations/2","line":1972,"sha256_short12":"cb5c8a6633c7","visit":10}]}
{"case":"Q07","edge":"e06","source_node":"Z","target_node":"H","condition":"(*p)->name[len] == 0","value":{"from":"Z","to":"H","condition":"(*p)->name[len] == 0","reached":true,"reaches":3,"count":0,"zero_reason":"源已到达，各次选另一有向边","observations":[{"visit":3,"selected":false,"actual_edge":"e07","direct_reason":"本次操作数选择 e07","slot":"HEAD","object":"S","candidate":"filesystems","index":0,"candidate_byte":102},{"visit":7,"selected":false,"actual_edge":"e07","direct_reason":"本次操作数选择 e07","slot":"S.next","object":"D","candidate":"devtmpfs","index":0,"candidate_byte":100},{"visit":11,"selected":false,"actual_edge":"e07","direct_reason":"本次操作数选择 e07","slot":"D.next","object":"A","candidate":"vfat","index":0,"candidate_byte":118}]},"origin":{"file":"kernel-fs-type-registry-paths.dot","lines":[1981,1981],"sha256_short12":"f2accccdf376","bytes":817,"LF":1,"version_sha256_short12":"5ba240cc1c6f","used_for":"实体 record 内当前坐标的字符串分段","root":"DOT record 解码后的 JSON 根","pointer":"/coordinates/Q07"},"edge_definition":{"file":"kernel-fs-type-registry-paths.dot","lines":[1974,1982],"sha256_short12":"09f0ca2552a0","bytes":2886,"LF":9,"version_sha256_short12":"5ba240cc1c6f","used_for":"实体边、id、两端、label 和完整 record","edge_id":"e06","direction":"Z->H","attribute":"record","parser":"DOT 双引号串经 + 拼接，解码字符串为 JSON；以边 id 及端点选择实体"},"operand_locations":[{"pointer":"/coordinates/Q07/observations/0","line":1981,"sha256_short12":"f2accccdf376","visit":3},{"pointer":"/coordinates/Q07/observations/1","line":1981,"sha256_short12":"f2accccdf376","visit":7},{"pointer":"/coordinates/Q07/observations/2","line":1981,"sha256_short12":"f2accccdf376","visit":11}]}
{"case":"Q07","edge":"e07","source_node":"Z","target_node":"N","condition":"(*p)->name[len] != 0","value":{"from":"Z","to":"N","condition":"(*p)->name[len] != 0","reached":true,"reaches":3,"count":3,"zero_reason":null,"observations":[{"visit":3,"selected":true,"actual_edge":"e07","direct_reason":null,"slot":"HEAD","object":"S","candidate":"filesystems","index":0,"candidate_byte":102},{"visit":7,"selected":true,"actual_edge":"e07","direct_reason":null,"slot":"S.next","object":"D","candidate":"devtmpfs","index":0,"candidate_byte":100},{"visit":11,"selected":true,"actual_edge":"e07","direct_reason":null,"slot":"D.next","object":"A","candidate":"vfat","index":0,"candidate_byte":118}]},"origin":{"file":"kernel-fs-type-registry-paths.dot","lines":[1990,1990],"sha256_short12":"4da515647273","bytes":700,"LF":1,"version_sha256_short12":"5ba240cc1c6f","used_for":"实体 record 内当前坐标的字符串分段","root":"DOT record 解码后的 JSON 根","pointer":"/coordinates/Q07"},"edge_definition":{"file":"kernel-fs-type-registry-paths.dot","lines":[1983,1991],"sha256_short12":"2af0ffdb9215","bytes":2899,"LF":9,"version_sha256_short12":"5ba240cc1c6f","used_for":"实体边、id、两端、label 和完整 record","edge_id":"e07","direction":"Z->N","attribute":"record","parser":"DOT 双引号串经 + 拼接，解码字符串为 JSON；以边 id 及端点选择实体"},"operand_locations":[{"pointer":"/coordinates/Q07/observations/0","line":1990,"sha256_short12":"4da515647273","visit":3},{"pointer":"/coordinates/Q07/observations/1","line":1990,"sha256_short12":"4da515647273","visit":7},{"pointer":"/coordinates/Q07/observations/2","line":1990,"sha256_short12":"4da515647273","visit":11}]}
{"case":"Q07","edge":"e08","source_node":"N","target_node":"L","condition":"p = &(*p)->next","value":{"from":"N","to":"L","condition":"p = &(*p)->next","reached":true,"reaches":3,"count":3,"zero_reason":null,"observations":[{"visit":4,"selected":true,"actual_edge":"e08","direct_reason":null,"slot":"HEAD","object":"S","p_assigned":"S.next"},{"visit":8,"selected":true,"actual_edge":"e08","direct_reason":null,"slot":"S.next","object":"D","p_assigned":"D.next"},{"visit":12,"selected":true,"actual_edge":"e08","direct_reason":null,"slot":"D.next","object":"A","p_assigned":"A.next"}]},"origin":{"file":"kernel-fs-type-registry-paths.dot","lines":[1999,1999],"sha256_short12":"315e0e088f57","bytes":588,"LF":1,"version_sha256_short12":"5ba240cc1c6f","used_for":"实体 record 内当前坐标的字符串分段","root":"DOT record 解码后的 JSON 根","pointer":"/coordinates/Q07"},"edge_definition":{"file":"kernel-fs-type-registry-paths.dot","lines":[1992,2000],"sha256_short12":"88fb447c696b","bytes":3412,"LF":9,"version_sha256_short12":"5ba240cc1c6f","used_for":"实体边、id、两端、label 和完整 record","edge_id":"e08","direction":"N->L","attribute":"record","parser":"DOT 双引号串经 + 拼接，解码字符串为 JSON；以边 id 及端点选择实体"},"operand_locations":[{"pointer":"/coordinates/Q07/observations/0","line":1999,"sha256_short12":"315e0e088f57","visit":4},{"pointer":"/coordinates/Q07/observations/1","line":1999,"sha256_short12":"315e0e088f57","visit":8},{"pointer":"/coordinates/Q07/observations/2","line":1999,"sha256_short12":"315e0e088f57","visit":12}]}
```


## 27 案步复读

每案或每步分别从已冻结 A/B 的真实根取回。写量按写、变、等值写排列。

| 案步 | A | B | 入链 → 出链 | 返回或接口边界 | 写/变/等值写 |
|---|---|---|---|---|---|
| C01 | [A](facts-and-boundaries.yaml#L2043) | [B](kernel-fs-type-registry-paths.dot#L1871) | [S] → [S, A] | 0 | 4/3/1 |
| C02 | [A](facts-and-boundaries.yaml#L2045) | [B](kernel-fs-type-registry-paths.dot#L1873) | [S, D] → [S, D] | -16 | 3/1/2 |
| C03 | [A](facts-and-boundaries.yaml#L2047) | [B](kernel-fs-type-registry-paths.dot#L1875) | [S, D, A] → [S, D, A] | -16 | 3/2/1 |
| C04 | [A](facts-and-boundaries.yaml#L2049) | [B](kernel-fs-type-registry-paths.dot#L1877) | [S, D, A] → [S, D, A] | -22 | 0/0/0 |
| C05 | [A](facts-and-boundaries.yaml#L2051) | [B](kernel-fs-type-registry-paths.dot#L1879) | [S, D, A] → [D, A] | 0 | 2/2/0 |
| C06 | [A](facts-and-boundaries.yaml#L2053) | [B](kernel-fs-type-registry-paths.dot#L1881) | [S, D, A] → [S, A] | 0 | 2/2/0 |
| C07 | [A](facts-and-boundaries.yaml#L2055) | [B](kernel-fs-type-registry-paths.dot#L1883) | [S, D, A] → [S, D] | 0 | 2/1/1 |
| C08 | [A](facts-and-boundaries.yaml#L2057) | [B](kernel-fs-type-registry-paths.dot#L1885) | [S] → [S, D] | 0 | 1/1/0 |
| C09 | [A](facts-and-boundaries.yaml#L2059) | [B](kernel-fs-type-registry-paths.dot#L1887) | [S, D, A] → [S, D, A, P] | 0 | 1/1/0 |
| C10 | [A](facts-and-boundaries.yaml#L2061) | [B](kernel-fs-type-registry-paths.dot#L1889) | [S, D, A] → [S, D, A] | -22 | 0/0/0 |
| C11 | [A](facts-and-boundaries.yaml#L2063) | [B](kernel-fs-type-registry-paths.dot#L1891) | [S, D, A] → [S, D, A] | -19 | 0/0/0 |
| C12 | [A](facts-and-boundaries.yaml#L2065) | [B](kernel-fs-type-registry-paths.dot#L1893) | [S, D, A, T] → [S, D, A, T] | `fs_context_for_mount(T, sb_flags)` 实参边界 | 0/0/0 |
| P01.1 | [A](facts-and-boundaries.yaml#L2067) | [B](kernel-fs-type-registry-paths.dot#L1895) | [S] → [S, A] | 0（从内层透传） | 4/3/1 |
| P01.2 | [A](facts-and-boundaries.yaml#L2068) | [B](kernel-fs-type-registry-paths.dot#L1896) | [S, A] → [S, A] | -16 | 0/0/0 |
| P01.3 | [A](facts-and-boundaries.yaml#L2069) | [B](kernel-fs-type-registry-paths.dot#L1897) | [S, A] → [S, A] | -16 | 3/1/2 |
| P01.4 | [A](facts-and-boundaries.yaml#L2070) | [B](kernel-fs-type-registry-paths.dot#L1898) | [S, A] → [S, A] | -22 | 0/0/0 |
| P01.5 | [A](facts-and-boundaries.yaml#L2071) | [B](kernel-fs-type-registry-paths.dot#L1899) | [S, A] → [S] | void，内层 0 | 2/1/1 |
| P01.6 | [A](facts-and-boundaries.yaml#L2072) | [B](kernel-fs-type-registry-paths.dot#L1900) | [S] → [S, A] | 0（从内层透传） | 1/1/0 |
| P02.1 | [A](facts-and-boundaries.yaml#L2074) | [B](kernel-fs-type-registry-paths.dot#L1902) | [S, D, A] → [D, A] | 0 | 2/2/0 |
| P02.2 | [A](facts-and-boundaries.yaml#L2075) | [B](kernel-fs-type-registry-paths.dot#L1903) | [D, A] → [D, A] | D | 0/0/0 |
| P02.3 | [A](facts-and-boundaries.yaml#L2076) | [B](kernel-fs-type-registry-paths.dot#L1904) | [D, A] → [D] | 0 | 2/1/1 |
| P02.4 | [A](facts-and-boundaries.yaml#L2077) | [B](kernel-fs-type-registry-paths.dot#L1905) | [D] → [D] | -22 | 0/0/0 |
| P02.5 | [A](facts-and-boundaries.yaml#L2078) | [B](kernel-fs-type-registry-paths.dot#L1906) | [D] → [D] | -16 | 0/0/0 |
| P02.6 | [A](facts-and-boundaries.yaml#L2079) | [B](kernel-fs-type-registry-paths.dot#L1907) | [D] → [] | 0 | 2/1/1 |
| P02.7 | [A](facts-and-boundaries.yaml#L2080) | [B](kernel-fs-type-registry-paths.dot#L1908) | [] → [] | -22 | 0/0/0 |
| P02.8 | [A](facts-and-boundaries.yaml#L2081) | [B](kernel-fs-type-registry-paths.dot#L1909) | [] → [Du] | 0 | 1/1/0 |
| P02.9 | [A](facts-and-boundaries.yaml#L2082) | [B](kernel-fs-type-registry-paths.dot#L1910) | [Du] → [Du] | Du | 0/0/0 |

## 写量分组复查

```jsonl
{"route":"A","C":[18,13,5],"P01":[10,6,4],"P02":[7,5,2],"all":[35,24,11]}
{"route":"B","C":[18,13,5],"P01":[10,6,4],"P02":[7,5,2],"all":[35,24,11]}
```


## 第 205 批文档补正

原 78 个链接来自三份 Markdown 各自的本件登记，复得相同 36、包含 33、部分 6、未覆盖 3。 本次将宽段标作导航，将实用语句的窄段和其原字节摘要各自登记。 [事实件九笔](facts-and-boundaries.yaml#L2176-L2184)。

## R205-01 九处原件与新登记

```jsonl
{"qualified_id":"CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-01","entry":1,"review_original":{"source":"I205","lines":[205,205],"sha256_short12":"f8bbad342d6a","bytes":311,"LF":1,"used_for":"205 独审开项的该行"},"review_published":{"source":"AD205","lines":[291,291],"sha256_short12":"f8bbad342d6a","bytes":311,"LF":1,"used_for":"205 采纳内原行"},"consumer":{"source":"M205","lines":[93,93],"sha256_short12":"fdf0eb02cd70","bytes":886,"LF":1,"used_for":"保留原消费行"},"original_link":"https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/scripts/options_flags.cmake#L29-L42","original_source_span":{"source":"OPTM","lines":[29,42],"sha256_short12":"5c8b32c3ad1d","bytes":372,"LF":14,"used_for":"旧消费件原链接整段，用于导航和旧覆盖比较"},"old_consumer_aliases":["OPTM"],"old_coverage":"partial","old_coverage_intersection":[[30,42]],"new_role_of_wide_span":"NAVIGATION","direct_attribution_added":false,"precise_uses":[{"scope":"旧链接内","range":{"source":"OPTM","lines":[30,36],"sha256_short12":"5cc108b17eb9","bytes":182,"LF":7,"used_for":"ASM 组的构建档展开、kernel 与禁 PIE/PIC，特有汇编宏"}},{"scope":"旧链接内","range":{"source":"OPTM","lines":[38,42],"sha256_short12":"17eb725ebd7f","bytes":158,"LF":5,"used_for":"C 单独选项及金丝雀 L41"}},{"scope":"旧链接内","range":{"source":"OPTM","lines":[41,41],"sha256_short12":"cbbe2a0a6613","bytes":42,"LF":1,"used_for":"与 time 逐字对照的 C 金丝雀"}}]}
{"qualified_id":"CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-01","entry":2,"review_original":{"source":"I205","lines":[206,206],"sha256_short12":"93592a07f639","bytes":317,"LF":1,"used_for":"205 独审开项的该行"},"review_published":{"source":"AD205","lines":[292,292],"sha256_short12":"93592a07f639","bytes":317,"LF":1,"used_for":"205 采纳内原行"},"consumer":{"source":"H205","lines":[51,51],"sha256_short12":"62474a98c59c","bytes":525,"LF":1,"used_for":"保留原消费行"},"original_link":"https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c#L330-L360","original_source_span":{"source":"DC","lines":[330,360],"sha256_short12":"3a9b82c740ba","bytes":852,"LF":31,"used_for":"旧消费件原链接整段，用于导航和旧覆盖比较"},"old_consumer_aliases":["DC"],"old_coverage":"partial","old_coverage_intersection":[[330,334],[351,360]],"new_role_of_wide_span":"NAVIGATION","direct_attribution_added":false,"precise_uses":[{"scope":"旧链接内","range":{"source":"DC","lines":[330,334],"sha256_short12":"5ca2e1b32192","bytes":165,"LF":5,"used_for":"内部入口先从 inode 分类，再把结果传给存储助手"}},{"scope":"旧链接内","range":{"source":"DC","lines":[351,360],"sha256_short12":"6a318fbab26d","bytes":266,"LF":10,"used_for":"公开入口只在 inode 非空分支调用内部入口"}}]}
{"qualified_id":"CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-01","entry":3,"review_original":{"source":"I205","lines":[207,207],"sha256_short12":"ac4ef7a97845","bytes":326,"LF":1,"used_for":"205 独审开项的该行"},"review_published":{"source":"AD205","lines":[293,293],"sha256_short12":"ac4ef7a97845","bytes":326,"LF":1,"used_for":"205 采纳内原行"},"consumer":{"source":"H205","lines":[69,69],"sha256_short12":"62da3d991424","bytes":1453,"LF":1,"used_for":"保留原消费行"},"original_link":"https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L545-L561","original_source_span":{"source":"FS","lines":[545,561],"sha256_short12":"ffe294576f75","bytes":319,"LF":17,"used_for":"旧消费件原链接整段，用于导航和旧覆盖比较"},"old_consumer_aliases":["FS"],"old_coverage":"missing","old_coverage_intersection":[],"new_role_of_wide_span":"NAVIGATION","direct_attribution_added":true,"precise_uses":[{"scope":"旧链接内","range":{"source":"FS","lines":[549,550],"sha256_short12":"1a4a9499f590","bytes":44,"LF":2,"used_for":"i_mode 的 umode_t 与 i_opflags 的 ushort 声明"}},{"scope":"旧链接内","range":{"source":"FS","lines":[553,553],"sha256_short12":"9634310bf970","bytes":19,"LF":1,"used_for":"i_flags 的 uint 声明，位宽另外受旧题设约束"}}]}
{"qualified_id":"CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-01","entry":4,"review_original":{"source":"I205","lines":[208,208],"sha256_short12":"e51b2c67e2bc","bytes":321,"LF":1,"used_for":"205 独审开项的该行"},"review_published":{"source":"AD205","lines":[294,294],"sha256_short12":"e51b2c67e2bc","bytes":321,"LF":1,"used_for":"205 采纳内原行"},"consumer":{"source":"H205","lines":[69,69],"sha256_short12":"62da3d991424","bytes":1453,"LF":1,"used_for":"保留原消费行"},"original_link":"https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/linux/stat.h#L7-L42","original_source_span":{"source":"STAT","lines":[7,42],"sha256_short12":"cb27199608df","bytes":1620,"LF":36,"used_for":"旧消费件原链接整段，用于导航和旧覆盖比较"},"old_consumer_aliases":["ST"],"old_coverage":"partial","old_coverage_intersection":[[7,26],[42,42]],"new_role_of_wide_span":"NAVIGATION","direct_attribution_added":false,"precise_uses":[{"scope":"旧链接内","range":{"source":"STAT","lines":[7,15],"sha256_short12":"b1595811c1b5","bytes":491,"LF":9,"used_for":"取 __KERNEL__/__GLIBC__ 守卫与 S_IFMT、模式类别"}},{"scope":"旧链接内","range":{"source":"STAT","lines":[20,26],"sha256_short12":"ff673371551f","bytes":346,"LF":7,"used_for":"S_IS* 谓词使用相应掩码"}},{"scope":"旧链接内","range":{"source":"STAT","lines":[42,42],"sha256_short12":"0ccad5aa2044","bytes":8,"LF":1,"used_for":"守卫闭合"}}]}
{"qualified_id":"CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-01","entry":5,"review_original":{"source":"I205","lines":[209,209],"sha256_short12":"f2eb8de9cf16","bytes":327,"LF":1,"used_for":"205 独审开项的该行"},"review_published":{"source":"AD205","lines":[295,295],"sha256_short12":"f2eb8de9cf16","bytes":327,"LF":1,"used_for":"205 采纳内原行"},"consumer":{"source":"H205","lines":[69,69],"sha256_short12":"62da3d991424","bytes":1453,"LF":1,"used_for":"保留原消费行"},"original_link":"https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L16-L49","original_source_span":{"source":"OPTT","lines":[16,49],"sha256_short12":"6578d348588a","bytes":871,"LF":34,"used_for":"旧消费件原链接整段，用于导航和旧覆盖比较"},"old_consumer_aliases":["OPTT"],"old_coverage":"partial","old_coverage_intersection":[[16,23],[29,49]],"new_role_of_wide_span":"NAVIGATION","direct_attribution_added":false,"precise_uses":[{"scope":"旧链接内","range":{"source":"OPTT","lines":[16,23],"sha256_short12":"04510170d75f","bytes":242,"LF":8,"used_for":"Debug 的 DEBUG 与另一臂的 RELEASE，后者单设 unused-macro"}},{"scope":"旧链接内","range":{"source":"OPTT","lines":[29,36],"sha256_short12":"e5740aaf10c4","bytes":213,"LF":8,"used_for":"ASM 组与 __KERNEL__/__ASSEMBLY__/ASM_FILE"}},{"scope":"旧链接内","range":{"source":"OPTT","lines":[38,49],"sha256_short12":"4a407cb793ab","bytes":300,"LF":12,"used_for":"C 首组选项独立于 ASM"}},{"scope":"同消费行另一固定链接","range":{"source":"OPTT","lines":[57,70],"sha256_short12":"094eff190e52","bytes":402,"LF":14,"used_for":"同一消费行另一个完整链接，C 后置 __KERNEL__/__x86_64__"}}]}
{"qualified_id":"CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-01","entry":6,"review_original":{"source":"I205","lines":[210,210],"sha256_short12":"1e6e5ae8d5fd","bytes":330,"LF":1,"used_for":"205 独审开项的该行"},"review_published":{"source":"AD205","lines":[296,296],"sha256_short12":"1e6e5ae8d5fd","bytes":330,"LF":1,"used_for":"205 采纳内原行"},"consumer":{"source":"H205","lines":[71,71],"sha256_short12":"632d30396011","bytes":1258,"LF":1,"used_for":"保留原消费行"},"original_link":"https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L1910-L1912","original_source_span":{"source":"FS","lines":[1910,1912],"sha256_short12":"94624601c282","bytes":173,"LF":3,"used_for":"旧消费件原链接整段，用于导航和旧覆盖比较"},"old_consumer_aliases":["FS"],"old_coverage":"missing","old_coverage_intersection":[],"new_role_of_wide_span":"NAVIGATION","direct_attribution_added":true,"precise_uses":[{"scope":"旧链接内","range":{"source":"FS","lines":[1910,1911],"sha256_short12":"a185258b522a","bytes":96,"LF":2,"used_for":"inode_operations 的 lookup 函数指针及形参/返回声明"}}]}
{"qualified_id":"CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-01","entry":7,"review_original":{"source":"I205","lines":[211,211],"sha256_short12":"aa06683d91cf","bytes":317,"LF":1,"used_for":"205 独审开项的该行"},"review_published":{"source":"AD205","lines":[297,297],"sha256_short12":"aa06683d91cf","bytes":317,"LF":1,"used_for":"205 采纳内原行"},"consumer":{"source":"H205","lines":[73,73],"sha256_short12":"733f218c44ba","bytes":822,"LF":1,"used_for":"保留原消费行"},"original_link":"https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/dcache.c#L287-L334","original_source_span":{"source":"DC","lines":[287,334],"sha256_short12":"198b9bbc4a19","bytes":1092,"LF":48,"used_for":"旧消费件原链接整段，用于导航和旧覆盖比较"},"old_consumer_aliases":["DC"],"old_coverage":"partial","old_coverage_intersection":[[287,328],[330,334]],"new_role_of_wide_span":"NAVIGATION","direct_attribution_added":false,"precise_uses":[{"scope":"旧链接内","range":{"source":"DC","lines":[287,297],"sha256_short12":"4feb80300d14","bytes":271,"LF":11,"used_for":"写助手先写 d_inode，再清合类型和写 d_flags"}},{"scope":"旧链接内","range":{"source":"DC","lines":[299,328],"sha256_short12":"1d6f75167b4e","bytes":654,"LF":30,"used_for":"静态分类的空值门、目录/普通分支和返回"}},{"scope":"旧链接内","range":{"source":"DC","lines":[330,334],"sha256_short12":"5ca2e1b32192","bytes":165,"LF":5,"used_for":"内部调用者把分类结果交给写助手"}}]}
{"qualified_id":"CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-01","entry":8,"review_original":{"source":"I205","lines":[212,212],"sha256_short12":"556e79c75f8c","bytes":384,"LF":1,"used_for":"205 独审开项的该行"},"review_published":{"source":"AD205","lines":[298,298],"sha256_short12":"556e79c75f8c","bytes":384,"LF":1,"used_for":"205 采纳内原行"},"consumer":{"source":"H205","lines":[103,103],"sha256_short12":"508dc78b994c","bytes":824,"LF":1,"used_for":"保留原消费行"},"original_link":"https://github.com/08822407d/MyOS2/blob/53e9f690119e/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-CPU-CAPABILITY-WORDS-204-review.md#L77-L87","original_source_span":{"source":"AD204","lines":[77,87],"sha256_short12":"1cea9bb9962d","bytes":1524,"LF":11,"used_for":"旧消费件原链接整段，用于导航和旧覆盖比较"},"old_consumer_aliases":["AD204"],"old_coverage":"partial","old_coverage_intersection":[[81,87]],"new_role_of_wide_span":"NAVIGATION","direct_attribution_added":false,"precise_uses":[{"scope":"旧链接内","range":{"source":"AD204","lines":[79,81],"sha256_short12":"d2b8ef92f50a","bytes":1040,"LF":3,"used_for":"原技术限定通过、正式退回，旧 B 取数根问题的采纳"}},{"scope":"旧链接内","range":{"source":"AD204","lines":[85,87],"sha256_short12":"cc73423cdddb","bytes":279,"LF":3,"used_for":"采纳人、原审人和原笔短摘要"}}]}
{"qualified_id":"CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-01","entry":9,"review_original":{"source":"I205","lines":[213,213],"sha256_short12":"b0e29887225e","bytes":375,"LF":1,"used_for":"205 独审开项的该行"},"review_published":{"source":"AD205","lines":[299,299],"sha256_short12":"b0e29887225e","bytes":375,"LF":1,"used_for":"205 采纳内原行"},"consumer":{"source":"E205","lines":[242,242],"sha256_short12":"1fb07aea734c","bytes":1331,"LF":1,"used_for":"保留原消费行"},"original_link":"https://github.com/08822407d/MyOS2/blob/53e9f690119e/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-CPU-CAPABILITY-WORDS-204-review.md#L207-L209","original_source_span":{"source":"AD204","lines":[207,209],"sha256_short12":"e60f1ce7d3e9","bytes":2359,"LF":3,"used_for":"旧消费件原链接整段，用于导航和旧覆盖比较"},"old_consumer_aliases":["AD204"],"old_coverage":"missing","old_coverage_intersection":[],"new_role_of_wide_span":"NAVIGATION","direct_attribution_added":true,"precise_uses":[{"scope":"旧链接内","range":{"source":"AD204","lines":[207,207],"sha256_short12":"c90f6cc0bd63","bytes":1338,"LF":1,"used_for":"独审具名开放 R204-01，说明两种错根和正确实体"}},{"scope":"旧链接内","range":{"source":"AD204","lines":[209,209],"sha256_short12":"753b0f87ff17","bytes":1020,"LF":1,"used_for":"三个按边回取例，及两首末格加 45 样本的原签闭条件"}}]}
```


八条记录逐项保留 D204.status、D204.original_state、D204.original_signer，以及 D205 的同列原值。计数类别均为 CLOSED。 [事实件八笔](facts-and-boundaries.yaml#L2187-L2194)。

## R205-02 八个原值及后决

```jsonl
{"qualified_id":"CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173::R173-01","correction_id":"CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-02","classification":"CLOSED","D204":{"source_line":{"source":"D204","lines":[38,38],"sha256_short12":"567c3dc8b9df","bytes":463,"LF":1,"used_for":"204 真正冻结原行和原先署名","pointer":"/closed_document_records/2"},"root":"YAML document","pointer":"/closed_document_records/2","status":"INHERITED_CLOSED","original_state":"CLOSED_RETAINED","original_signer":null,"frozen_author":{"fields":{"authored_by":"MYOS2-LEAD-002-CODEX-EXEC-64","author_task_id":"01a27870-0ac7-79a3-8794-b1e008e5ce21","produced_by":"gpt-6.2-sol","client_model":"gpt-6.2-sol","client_reasoning_effort":"max","model_per_owner":"gpt-6.2-sol / max","backend_attestation":"UNATTESTED","publication_assignment":"MYOS2-A-X16"},"source_line":{"source":"D204","lines":[7,16],"sha256_short12":"29ce16528732","bytes":426,"LF":10,"used_for":"204 冻结载体作者与发表人"}}},"D205":{"source_line":{"source":"D205","lines":[45,45],"sha256_short12":"60b93ff53a08","bytes":1305,"LF":1,"used_for":"205 作者冻结原字段和条件","pointer":"/closed_document_records/2"},"root":"YAML document","pointer":"/closed_document_records/2","status":"INHERITED_CLOSED","state_at_204_freeze":"CLOSED","earlier_recorded_state":"CLOSED_RETAINED","earlier_signer":null,"frozen_author":{"fields":{"authored_by":"MYOS2-LEAD-002-CODEX-EXEC-65","author_task_id":"01a278b6-dda2-71e3-8d50-73e80e06f6b5","produced_by":"gpt-6.2-sol","client_model":"gpt-6.2-sol","client_reasoning_effort":"max","model_per_owner":"gpt-6.2-sol / max","backend_attestation":"UNATTESTED","publication_assignment":"MYOS2-A-X16"},"source_line":{"source":"D205","lines":[7,16],"sha256_short12":"c867cd1f78c9","bytes":407,"LF":10,"used_for":"205 冻结载体作者与发表人"}}},"review_205_return_original":{"source":"I205","lines":[221,221],"sha256_short12":"b98c65324451","bytes":90,"LF":1,"used_for":"205 退回逐项原行"},"review_205_return_publication":{"source":"AD205","lines":[307,307],"sha256_short12":"b98c65324451","bytes":90,"LF":1,"used_for":"205 退回实发外层原行"},"adopted_204":{"signed_by":"MYOS2-LEAD-002-CODEX-REVIEW-204","reviewer_task_id":"01a2788d-d435-7351-be26-848a5491338e","adopted_by":"MYOS2-A-X16","original_line":{"source":"I204","lines":[188,188],"sha256_short12":"afc9aea6247a","bytes":72,"LF":1,"used_for":"204 原笔后决/具名开项"},"outer_line":{"source":"AD204","lines":[276,276],"sha256_short12":"afc9aea6247a","bytes":72,"LF":1,"used_for":"204 外层中的对应签署行"}},"adopted_205":{"recorded_disposition":"维持已闭","signed_by":"MYOS2-LEAD-002-CODEX-REVIEW-205","reviewer_task_id":"01a278cd-8f9a-7543-be37-4a50658e4211","adopted_by":"MYOS2-A-X16","original_line":{"source":"I205","lines":[281,281],"sha256_short12":"068b9bc31073","bytes":86,"LF":1,"used_for":"205 独审后决行"},"outer_line":{"source":"AD205","lines":[367,367],"sha256_short12":"068b9bc31073","bytes":86,"LF":1,"used_for":"205 后决的实发外层行"}},"reopen_when":"有改变原适用范围或裁定的新证据时按项目延期约定另登记。"}
{"qualified_id":"CORE-KERNEL-PACKED-BCD-174::R174-01","correction_id":"CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-02","classification":"CLOSED","D204":{"source_line":{"source":"D204","lines":[39,39],"sha256_short12":"9f1f0b282616","bytes":466,"LF":1,"used_for":"204 真正冻结原行和原先署名","pointer":"/closed_document_records/3"},"root":"YAML document","pointer":"/closed_document_records/3","status":"CLOSED_BY_ADOPTED_175_REVIEW","original_state":"CLOSED_RETAINED","original_signer":null,"frozen_author":{"fields":{"authored_by":"MYOS2-LEAD-002-CODEX-EXEC-64","author_task_id":"01a27870-0ac7-79a3-8794-b1e008e5ce21","produced_by":"gpt-6.2-sol","client_model":"gpt-6.2-sol","client_reasoning_effort":"max","model_per_owner":"gpt-6.2-sol / max","backend_attestation":"UNATTESTED","publication_assignment":"MYOS2-A-X16"},"source_line":{"source":"D204","lines":[7,16],"sha256_short12":"29ce16528732","bytes":426,"LF":10,"used_for":"204 冻结载体作者与发表人"}}},"D205":{"source_line":{"source":"D205","lines":[46,46],"sha256_short12":"1bdd8860ff75","bytes":1320,"LF":1,"used_for":"205 作者冻结原字段和条件","pointer":"/closed_document_records/3"},"root":"YAML document","pointer":"/closed_document_records/3","status":"CLOSED_BY_ADOPTED_175_REVIEW","state_at_204_freeze":"CLOSED","earlier_recorded_state":"CLOSED_RETAINED","earlier_signer":null,"frozen_author":{"fields":{"authored_by":"MYOS2-LEAD-002-CODEX-EXEC-65","author_task_id":"01a278b6-dda2-71e3-8d50-73e80e06f6b5","produced_by":"gpt-6.2-sol","client_model":"gpt-6.2-sol","client_reasoning_effort":"max","model_per_owner":"gpt-6.2-sol / max","backend_attestation":"UNATTESTED","publication_assignment":"MYOS2-A-X16"},"source_line":{"source":"D205","lines":[7,16],"sha256_short12":"c867cd1f78c9","bytes":407,"LF":10,"used_for":"205 冻结载体作者与发表人"}}},"review_205_return_original":{"source":"I205","lines":[222,222],"sha256_short12":"a1b086467c98","bytes":93,"LF":1,"used_for":"205 退回逐项原行"},"review_205_return_publication":{"source":"AD205","lines":[308,308],"sha256_short12":"a1b086467c98","bytes":93,"LF":1,"used_for":"205 退回实发外层原行"},"adopted_204":{"signed_by":"MYOS2-LEAD-002-CODEX-REVIEW-204","reviewer_task_id":"01a2788d-d435-7351-be26-848a5491338e","adopted_by":"MYOS2-A-X16","original_line":{"source":"I204","lines":[189,189],"sha256_short12":"eada61e55d1d","bytes":63,"LF":1,"used_for":"204 原笔后决/具名开项"},"outer_line":{"source":"AD204","lines":[277,277],"sha256_short12":"eada61e55d1d","bytes":63,"LF":1,"used_for":"204 外层中的对应签署行"}},"adopted_205":{"recorded_disposition":"维持已闭","signed_by":"MYOS2-LEAD-002-CODEX-REVIEW-205","reviewer_task_id":"01a278cd-8f9a-7543-be37-4a50658e4211","adopted_by":"MYOS2-A-X16","original_line":{"source":"I205","lines":[282,282],"sha256_short12":"9081fea3dbd8","bytes":77,"LF":1,"used_for":"205 独审后决行"},"outer_line":{"source":"AD205","lines":[368,368],"sha256_short12":"9081fea3dbd8","bytes":77,"LF":1,"used_for":"205 后决的实发外层行"}},"reopen_when":"有改变原适用范围或裁定的新证据时按项目延期约定另登记。"}
{"qualified_id":"CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-01","correction_id":"CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-02","classification":"CLOSED","D204":{"source_line":{"source":"D204","lines":[40,40],"sha256_short12":"6f13b563aa40","bytes":475,"LF":1,"used_for":"204 真正冻结原行和原先署名","pointer":"/closed_document_records/4"},"root":"YAML document","pointer":"/closed_document_records/4","status":"CLOSED_BY_ADOPTED_176_REVIEW","original_state":"CLOSED_RETAINED","original_signer":null,"frozen_author":{"fields":{"authored_by":"MYOS2-LEAD-002-CODEX-EXEC-64","author_task_id":"01a27870-0ac7-79a3-8794-b1e008e5ce21","produced_by":"gpt-6.2-sol","client_model":"gpt-6.2-sol","client_reasoning_effort":"max","model_per_owner":"gpt-6.2-sol / max","backend_attestation":"UNATTESTED","publication_assignment":"MYOS2-A-X16"},"source_line":{"source":"D204","lines":[7,16],"sha256_short12":"29ce16528732","bytes":426,"LF":10,"used_for":"204 冻结载体作者与发表人"}}},"D205":{"source_line":{"source":"D205","lines":[47,47],"sha256_short12":"6f7bcaaf5df6","bytes":1329,"LF":1,"used_for":"205 作者冻结原字段和条件","pointer":"/closed_document_records/4"},"root":"YAML document","pointer":"/closed_document_records/4","status":"CLOSED_BY_ADOPTED_176_REVIEW","state_at_204_freeze":"CLOSED","earlier_recorded_state":"CLOSED_RETAINED","earlier_signer":null,"frozen_author":{"fields":{"authored_by":"MYOS2-LEAD-002-CODEX-EXEC-65","author_task_id":"01a278b6-dda2-71e3-8d50-73e80e06f6b5","produced_by":"gpt-6.2-sol","client_model":"gpt-6.2-sol","client_reasoning_effort":"max","model_per_owner":"gpt-6.2-sol / max","backend_attestation":"UNATTESTED","publication_assignment":"MYOS2-A-X16"},"source_line":{"source":"D205","lines":[7,16],"sha256_short12":"c867cd1f78c9","bytes":407,"LF":10,"used_for":"205 冻结载体作者与发表人"}}},"review_205_return_original":{"source":"I205","lines":[223,223],"sha256_short12":"68004fb1c621","bytes":102,"LF":1,"used_for":"205 退回逐项原行"},"review_205_return_publication":{"source":"AD205","lines":[309,309],"sha256_short12":"68004fb1c621","bytes":102,"LF":1,"used_for":"205 退回实发外层原行"},"adopted_204":{"signed_by":"MYOS2-LEAD-002-CODEX-REVIEW-204","reviewer_task_id":"01a2788d-d435-7351-be26-848a5491338e","adopted_by":"MYOS2-A-X16","original_line":{"source":"I204","lines":[190,190],"sha256_short12":"5618caf2faa5","bytes":72,"LF":1,"used_for":"204 原笔后决/具名开项"},"outer_line":{"source":"AD204","lines":[278,278],"sha256_short12":"5618caf2faa5","bytes":72,"LF":1,"used_for":"204 外层中的对应签署行"}},"adopted_205":{"recorded_disposition":"维持已闭","signed_by":"MYOS2-LEAD-002-CODEX-REVIEW-205","reviewer_task_id":"01a278cd-8f9a-7543-be37-4a50658e4211","adopted_by":"MYOS2-A-X16","original_line":{"source":"I205","lines":[283,283],"sha256_short12":"8a5d6ff84479","bytes":86,"LF":1,"used_for":"205 独审后决行"},"outer_line":{"source":"AD205","lines":[369,369],"sha256_short12":"8a5d6ff84479","bytes":86,"LF":1,"used_for":"205 后决的实发外层行"}},"reopen_when":"有改变原适用范围或裁定的新证据时按项目延期约定另登记。"}
{"qualified_id":"CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-02","correction_id":"CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-02","classification":"CLOSED","D204":{"source_line":{"source":"D204","lines":[41,41],"sha256_short12":"746c7858f6eb","bytes":475,"LF":1,"used_for":"204 真正冻结原行和原先署名","pointer":"/closed_document_records/5"},"root":"YAML document","pointer":"/closed_document_records/5","status":"CLOSED_BY_ADOPTED_176_REVIEW","original_state":"CLOSED_RETAINED","original_signer":null,"frozen_author":{"fields":{"authored_by":"MYOS2-LEAD-002-CODEX-EXEC-64","author_task_id":"01a27870-0ac7-79a3-8794-b1e008e5ce21","produced_by":"gpt-6.2-sol","client_model":"gpt-6.2-sol","client_reasoning_effort":"max","model_per_owner":"gpt-6.2-sol / max","backend_attestation":"UNATTESTED","publication_assignment":"MYOS2-A-X16"},"source_line":{"source":"D204","lines":[7,16],"sha256_short12":"29ce16528732","bytes":426,"LF":10,"used_for":"204 冻结载体作者与发表人"}}},"D205":{"source_line":{"source":"D205","lines":[48,48],"sha256_short12":"5329ae174b23","bytes":1329,"LF":1,"used_for":"205 作者冻结原字段和条件","pointer":"/closed_document_records/5"},"root":"YAML document","pointer":"/closed_document_records/5","status":"CLOSED_BY_ADOPTED_176_REVIEW","state_at_204_freeze":"CLOSED","earlier_recorded_state":"CLOSED_RETAINED","earlier_signer":null,"frozen_author":{"fields":{"authored_by":"MYOS2-LEAD-002-CODEX-EXEC-65","author_task_id":"01a278b6-dda2-71e3-8d50-73e80e06f6b5","produced_by":"gpt-6.2-sol","client_model":"gpt-6.2-sol","client_reasoning_effort":"max","model_per_owner":"gpt-6.2-sol / max","backend_attestation":"UNATTESTED","publication_assignment":"MYOS2-A-X16"},"source_line":{"source":"D205","lines":[7,16],"sha256_short12":"c867cd1f78c9","bytes":407,"LF":10,"used_for":"205 冻结载体作者与发表人"}}},"review_205_return_original":{"source":"I205","lines":[224,224],"sha256_short12":"fa8ea92e9c6f","bytes":102,"LF":1,"used_for":"205 退回逐项原行"},"review_205_return_publication":{"source":"AD205","lines":[310,310],"sha256_short12":"fa8ea92e9c6f","bytes":102,"LF":1,"used_for":"205 退回实发外层原行"},"adopted_204":{"signed_by":"MYOS2-LEAD-002-CODEX-REVIEW-204","reviewer_task_id":"01a2788d-d435-7351-be26-848a5491338e","adopted_by":"MYOS2-A-X16","original_line":{"source":"I204","lines":[191,191],"sha256_short12":"99cc31198a3d","bytes":72,"LF":1,"used_for":"204 原笔后决/具名开项"},"outer_line":{"source":"AD204","lines":[279,279],"sha256_short12":"99cc31198a3d","bytes":72,"LF":1,"used_for":"204 外层中的对应签署行"}},"adopted_205":{"recorded_disposition":"维持已闭","signed_by":"MYOS2-LEAD-002-CODEX-REVIEW-205","reviewer_task_id":"01a278cd-8f9a-7543-be37-4a50658e4211","adopted_by":"MYOS2-A-X16","original_line":{"source":"I205","lines":[284,284],"sha256_short12":"60ecd61517d0","bytes":86,"LF":1,"used_for":"205 独审后决行"},"outer_line":{"source":"AD205","lines":[370,370],"sha256_short12":"60ecd61517d0","bytes":86,"LF":1,"used_for":"205 后决的实发外层行"}},"reopen_when":"有改变原适用范围或裁定的新证据时按项目延期约定另登记。"}
{"qualified_id":"CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-01","correction_id":"CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-02","classification":"CLOSED","D204":{"source_line":{"source":"D204","lines":[42,42],"sha256_short12":"58230851bd47","bytes":476,"LF":1,"used_for":"204 真正冻结原行和原先署名","pointer":"/closed_document_records/6"},"root":"YAML document","pointer":"/closed_document_records/6","status":"CLOSED_BY_ADOPTED_177_REVIEW","original_state":"CLOSED_RETAINED","original_signer":null,"frozen_author":{"fields":{"authored_by":"MYOS2-LEAD-002-CODEX-EXEC-64","author_task_id":"01a27870-0ac7-79a3-8794-b1e008e5ce21","produced_by":"gpt-6.2-sol","client_model":"gpt-6.2-sol","client_reasoning_effort":"max","model_per_owner":"gpt-6.2-sol / max","backend_attestation":"UNATTESTED","publication_assignment":"MYOS2-A-X16"},"source_line":{"source":"D204","lines":[7,16],"sha256_short12":"29ce16528732","bytes":426,"LF":10,"used_for":"204 冻结载体作者与发表人"}}},"D205":{"source_line":{"source":"D205","lines":[49,49],"sha256_short12":"1cedc3f4cdbf","bytes":1330,"LF":1,"used_for":"205 作者冻结原字段和条件","pointer":"/closed_document_records/6"},"root":"YAML document","pointer":"/closed_document_records/6","status":"CLOSED_BY_ADOPTED_177_REVIEW","state_at_204_freeze":"CLOSED","earlier_recorded_state":"CLOSED_RETAINED","earlier_signer":null,"frozen_author":{"fields":{"authored_by":"MYOS2-LEAD-002-CODEX-EXEC-65","author_task_id":"01a278b6-dda2-71e3-8d50-73e80e06f6b5","produced_by":"gpt-6.2-sol","client_model":"gpt-6.2-sol","client_reasoning_effort":"max","model_per_owner":"gpt-6.2-sol / max","backend_attestation":"UNATTESTED","publication_assignment":"MYOS2-A-X16"},"source_line":{"source":"D205","lines":[7,16],"sha256_short12":"c867cd1f78c9","bytes":407,"LF":10,"used_for":"205 冻结载体作者与发表人"}}},"review_205_return_original":{"source":"I205","lines":[225,225],"sha256_short12":"9ac71638fe69","bytes":103,"LF":1,"used_for":"205 退回逐项原行"},"review_205_return_publication":{"source":"AD205","lines":[311,311],"sha256_short12":"9ac71638fe69","bytes":103,"LF":1,"used_for":"205 退回实发外层原行"},"adopted_204":{"signed_by":"MYOS2-LEAD-002-CODEX-REVIEW-204","reviewer_task_id":"01a2788d-d435-7351-be26-848a5491338e","adopted_by":"MYOS2-A-X16","original_line":{"source":"I204","lines":[192,192],"sha256_short12":"62cd2cef0ea7","bytes":73,"LF":1,"used_for":"204 原笔后决/具名开项"},"outer_line":{"source":"AD204","lines":[280,280],"sha256_short12":"62cd2cef0ea7","bytes":73,"LF":1,"used_for":"204 外层中的对应签署行"}},"adopted_205":{"recorded_disposition":"维持已闭","signed_by":"MYOS2-LEAD-002-CODEX-REVIEW-205","reviewer_task_id":"01a278cd-8f9a-7543-be37-4a50658e4211","adopted_by":"MYOS2-A-X16","original_line":{"source":"I205","lines":[285,285],"sha256_short12":"b3bd2bb3b2ee","bytes":87,"LF":1,"used_for":"205 独审后决行"},"outer_line":{"source":"AD205","lines":[371,371],"sha256_short12":"b3bd2bb3b2ee","bytes":87,"LF":1,"used_for":"205 后决的实发外层行"}},"reopen_when":"有改变原适用范围或裁定的新证据时按项目延期约定另登记。"}
{"qualified_id":"CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-02","correction_id":"CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-02","classification":"CLOSED","D204":{"source_line":{"source":"D204","lines":[43,43],"sha256_short12":"9e692c4365d3","bytes":476,"LF":1,"used_for":"204 真正冻结原行和原先署名","pointer":"/closed_document_records/7"},"root":"YAML document","pointer":"/closed_document_records/7","status":"CLOSED_BY_ADOPTED_177_REVIEW","original_state":"CLOSED_RETAINED","original_signer":null,"frozen_author":{"fields":{"authored_by":"MYOS2-LEAD-002-CODEX-EXEC-64","author_task_id":"01a27870-0ac7-79a3-8794-b1e008e5ce21","produced_by":"gpt-6.2-sol","client_model":"gpt-6.2-sol","client_reasoning_effort":"max","model_per_owner":"gpt-6.2-sol / max","backend_attestation":"UNATTESTED","publication_assignment":"MYOS2-A-X16"},"source_line":{"source":"D204","lines":[7,16],"sha256_short12":"29ce16528732","bytes":426,"LF":10,"used_for":"204 冻结载体作者与发表人"}}},"D205":{"source_line":{"source":"D205","lines":[50,50],"sha256_short12":"aed37949f1af","bytes":1330,"LF":1,"used_for":"205 作者冻结原字段和条件","pointer":"/closed_document_records/7"},"root":"YAML document","pointer":"/closed_document_records/7","status":"CLOSED_BY_ADOPTED_177_REVIEW","state_at_204_freeze":"CLOSED","earlier_recorded_state":"CLOSED_RETAINED","earlier_signer":null,"frozen_author":{"fields":{"authored_by":"MYOS2-LEAD-002-CODEX-EXEC-65","author_task_id":"01a278b6-dda2-71e3-8d50-73e80e06f6b5","produced_by":"gpt-6.2-sol","client_model":"gpt-6.2-sol","client_reasoning_effort":"max","model_per_owner":"gpt-6.2-sol / max","backend_attestation":"UNATTESTED","publication_assignment":"MYOS2-A-X16"},"source_line":{"source":"D205","lines":[7,16],"sha256_short12":"c867cd1f78c9","bytes":407,"LF":10,"used_for":"205 冻结载体作者与发表人"}}},"review_205_return_original":{"source":"I205","lines":[226,226],"sha256_short12":"8b82e228eeee","bytes":103,"LF":1,"used_for":"205 退回逐项原行"},"review_205_return_publication":{"source":"AD205","lines":[312,312],"sha256_short12":"8b82e228eeee","bytes":103,"LF":1,"used_for":"205 退回实发外层原行"},"adopted_204":{"signed_by":"MYOS2-LEAD-002-CODEX-REVIEW-204","reviewer_task_id":"01a2788d-d435-7351-be26-848a5491338e","adopted_by":"MYOS2-A-X16","original_line":{"source":"I204","lines":[193,193],"sha256_short12":"06663a5268e4","bytes":73,"LF":1,"used_for":"204 原笔后决/具名开项"},"outer_line":{"source":"AD204","lines":[281,281],"sha256_short12":"06663a5268e4","bytes":73,"LF":1,"used_for":"204 外层中的对应签署行"}},"adopted_205":{"recorded_disposition":"维持已闭","signed_by":"MYOS2-LEAD-002-CODEX-REVIEW-205","reviewer_task_id":"01a278cd-8f9a-7543-be37-4a50658e4211","adopted_by":"MYOS2-A-X16","original_line":{"source":"I205","lines":[286,286],"sha256_short12":"d0c4cab976ff","bytes":87,"LF":1,"used_for":"205 独审后决行"},"outer_line":{"source":"AD205","lines":[372,372],"sha256_short12":"d0c4cab976ff","bytes":87,"LF":1,"used_for":"205 后决的实发外层行"}},"reopen_when":"有改变原适用范围或裁定的新证据时按项目延期约定另登记。"}
{"qualified_id":"CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-01","correction_id":"CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-02","classification":"CLOSED","D204":{"source_line":{"source":"D204","lines":[44,44],"sha256_short12":"0193de39c3e6","bytes":523,"LF":1,"used_for":"204 真正冻结原行和原先署名","pointer":"/closed_document_records/8"},"root":"YAML document","pointer":"/closed_document_records/8","status":"CLOSED_BY_ADOPTED_180_REVIEW","original_state":"CLOSED_RETAINED","original_signer":null,"frozen_author":{"fields":{"authored_by":"MYOS2-LEAD-002-CODEX-EXEC-64","author_task_id":"01a27870-0ac7-79a3-8794-b1e008e5ce21","produced_by":"gpt-6.2-sol","client_model":"gpt-6.2-sol","client_reasoning_effort":"max","model_per_owner":"gpt-6.2-sol / max","backend_attestation":"UNATTESTED","publication_assignment":"MYOS2-A-X16"},"source_line":{"source":"D204","lines":[7,16],"sha256_short12":"29ce16528732","bytes":426,"LF":10,"used_for":"204 冻结载体作者与发表人"}}},"D205":{"source_line":{"source":"D205","lines":[51,51],"sha256_short12":"6ccd7dafadb6","bytes":1377,"LF":1,"used_for":"205 作者冻结原字段和条件","pointer":"/closed_document_records/8"},"root":"YAML document","pointer":"/closed_document_records/8","status":"CLOSED_BY_ADOPTED_180_REVIEW","state_at_204_freeze":"CLOSED","earlier_recorded_state":"CLOSED_RETAINED","earlier_signer":null,"frozen_author":{"fields":{"authored_by":"MYOS2-LEAD-002-CODEX-EXEC-65","author_task_id":"01a278b6-dda2-71e3-8d50-73e80e06f6b5","produced_by":"gpt-6.2-sol","client_model":"gpt-6.2-sol","client_reasoning_effort":"max","model_per_owner":"gpt-6.2-sol / max","backend_attestation":"UNATTESTED","publication_assignment":"MYOS2-A-X16"},"source_line":{"source":"D205","lines":[7,16],"sha256_short12":"c867cd1f78c9","bytes":407,"LF":10,"used_for":"205 冻结载体作者与发表人"}}},"review_205_return_original":{"source":"I205","lines":[227,227],"sha256_short12":"e9cafde03ef5","bytes":105,"LF":1,"used_for":"205 退回逐项原行"},"review_205_return_publication":{"source":"AD205","lines":[313,313],"sha256_short12":"e9cafde03ef5","bytes":105,"LF":1,"used_for":"205 退回实发外层原行"},"adopted_204":{"signed_by":"MYOS2-LEAD-002-CODEX-REVIEW-204","reviewer_task_id":"01a2788d-d435-7351-be26-848a5491338e","adopted_by":"MYOS2-A-X16","original_line":{"source":"I204","lines":[194,194],"sha256_short12":"7ab8a13c03e3","bytes":75,"LF":1,"used_for":"204 原笔后决/具名开项"},"outer_line":{"source":"AD204","lines":[282,282],"sha256_short12":"7ab8a13c03e3","bytes":75,"LF":1,"used_for":"204 外层中的对应签署行"}},"adopted_205":{"recorded_disposition":"维持已闭","signed_by":"MYOS2-LEAD-002-CODEX-REVIEW-205","reviewer_task_id":"01a278cd-8f9a-7543-be37-4a50658e4211","adopted_by":"MYOS2-A-X16","original_line":{"source":"I205","lines":[287,287],"sha256_short12":"2bd2e70308dd","bytes":89,"LF":1,"used_for":"205 独审后决行"},"outer_line":{"source":"AD205","lines":[373,373],"sha256_short12":"2bd2e70308dd","bytes":89,"LF":1,"used_for":"205 后决的实发外层行"}},"reopen_when":"有与对应文档补正的来源或范围冲突的可信新证据时重新登记。历史技术待证继续沿各自记录。"}
{"qualified_id":"CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-02","correction_id":"CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-02","classification":"CLOSED","D204":{"source_line":{"source":"D204","lines":[45,45],"sha256_short12":"28a43f166a5a","bytes":523,"LF":1,"used_for":"204 真正冻结原行和原先署名","pointer":"/closed_document_records/9"},"root":"YAML document","pointer":"/closed_document_records/9","status":"CLOSED_BY_ADOPTED_180_REVIEW","original_state":"CLOSED_RETAINED","original_signer":null,"frozen_author":{"fields":{"authored_by":"MYOS2-LEAD-002-CODEX-EXEC-64","author_task_id":"01a27870-0ac7-79a3-8794-b1e008e5ce21","produced_by":"gpt-6.2-sol","client_model":"gpt-6.2-sol","client_reasoning_effort":"max","model_per_owner":"gpt-6.2-sol / max","backend_attestation":"UNATTESTED","publication_assignment":"MYOS2-A-X16"},"source_line":{"source":"D204","lines":[7,16],"sha256_short12":"29ce16528732","bytes":426,"LF":10,"used_for":"204 冻结载体作者与发表人"}}},"D205":{"source_line":{"source":"D205","lines":[52,52],"sha256_short12":"3e161f20858b","bytes":1377,"LF":1,"used_for":"205 作者冻结原字段和条件","pointer":"/closed_document_records/9"},"root":"YAML document","pointer":"/closed_document_records/9","status":"CLOSED_BY_ADOPTED_180_REVIEW","state_at_204_freeze":"CLOSED","earlier_recorded_state":"CLOSED_RETAINED","earlier_signer":null,"frozen_author":{"fields":{"authored_by":"MYOS2-LEAD-002-CODEX-EXEC-65","author_task_id":"01a278b6-dda2-71e3-8d50-73e80e06f6b5","produced_by":"gpt-6.2-sol","client_model":"gpt-6.2-sol","client_reasoning_effort":"max","model_per_owner":"gpt-6.2-sol / max","backend_attestation":"UNATTESTED","publication_assignment":"MYOS2-A-X16"},"source_line":{"source":"D205","lines":[7,16],"sha256_short12":"c867cd1f78c9","bytes":407,"LF":10,"used_for":"205 冻结载体作者与发表人"}}},"review_205_return_original":{"source":"I205","lines":[228,228],"sha256_short12":"fd56420f8ad5","bytes":105,"LF":1,"used_for":"205 退回逐项原行"},"review_205_return_publication":{"source":"AD205","lines":[314,314],"sha256_short12":"fd56420f8ad5","bytes":105,"LF":1,"used_for":"205 退回实发外层原行"},"adopted_204":{"signed_by":"MYOS2-LEAD-002-CODEX-REVIEW-204","reviewer_task_id":"01a2788d-d435-7351-be26-848a5491338e","adopted_by":"MYOS2-A-X16","original_line":{"source":"I204","lines":[195,195],"sha256_short12":"fee2899bbc30","bytes":75,"LF":1,"used_for":"204 原笔后决/具名开项"},"outer_line":{"source":"AD204","lines":[283,283],"sha256_short12":"fee2899bbc30","bytes":75,"LF":1,"used_for":"204 外层中的对应签署行"}},"adopted_205":{"recorded_disposition":"维持已闭","signed_by":"MYOS2-LEAD-002-CODEX-REVIEW-205","reviewer_task_id":"01a278cd-8f9a-7543-be37-4a50658e4211","adopted_by":"MYOS2-A-X16","original_line":{"source":"I205","lines":[288,288],"sha256_short12":"1f4a284fbef4","bytes":89,"LF":1,"used_for":"205 独审后决行"},"outer_line":{"source":"AD205","lines":[374,374],"sha256_short12":"1f4a284fbef4","bytes":89,"LF":1,"used_for":"205 后决的实发外层行"}},"reopen_when":"有与对应文档补正的来源或范围冲突的可信新证据时重新登记。历史技术待证继续沿各自记录。"}
```


两项补正保留待独审。具名作者 MYOS2-LEAD-002-CODEX-EXEC-66 · 01a28c7b-1db8-7093-8c63-00b029d6a914 · gpt-6.2-sol / max · UNATTESTED。
