---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-ATA-SECTOR-GEOMETRY-190
batch: 190
record_type: ata_sector_geometry_manifest
evidence_class: 固定版本及物理行索引、作者 G00、成果状态和 P6
authored_by: MYOS2-LEAD-002-CODEX-EXEC-50
author_task_id: 01a26a51-9738-7491-aa06-ec0c749115fd
produced_by: gpt-6.2-sol
model_per_owner: gpt-6.2-sol / max
client_model: gpt-6.2-sol
client_reasoning_effort: max
backend_attestation: UNATTESTED
publication_assignment: MYOS2-A-X14
date: '2026-12-12'
date_timezone: Asia/Shanghai
phase: 2
base_snapshot: time（分支名）
source_pin_short12: a039d9803ade
read_channel: mixed
status: final
actual_author_G04: PENDING_POST_PUBLICATION
mainline_acceptance: PENDING
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
preprocessing: NOT_RUN
compile_and_link: NOT_RUN
project_programs_and_scripts: NOT_RUN
graphviz: NOT_RUN
VM: NOT_RUN
real_io: NOT_RUN
safety_tests: NOT_RUN
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/260-kernel-ata-sector-geometry-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-DISK-NAMING-189-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-12-ata-disk-naming189-reviewed-ata-sector-geometry190.md
- kernel-ata-sector-geometry.md
- facts-and-boundaries.yaml
- kernel-ata-sector-geometry-paths.dot
- deferred-findings.yaml
- evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/deferred-findings.yaml
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-12-ata-capacity188-reviewed-ata-disk-naming189.md
- agent-workspace/lead/MYOS2-LEAD-002/259-kernel-ata-disk-naming-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/kernel-ata-disk-naming.md
- agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
- agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md
- agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md
- agent-workspace/tasks/00-gpt-task-protocol-v2.md
- agent-workspace/conventions.md
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
open_questions:
- MyOS2:190:U190-01 的活动配置、实际头文件、翻译和链接证据待取。
- MyOS2:190:U190-02 的实际设备标识、调用、命令字段与观测时点待取。
- 36 笔继承技术待证按原对象和重开条件接续。
input_versions:
  I260:
    path: agent-workspace/lead/MYOS2-LEAD-002/260-kernel-ata-sector-geometry-contract.md
    commit_short12: ff3b64b53be0
    blob_short12: e872bb46c59b
    sha256_short12: 5723a53b89ab
    bytes: 33869
    identity:
    - line: 4
      text: 'followup_id: CORE-KERNEL-ATA-SECTOR-GEOMETRY-190'
    - line: 7
      text: 'authored_by: MYOS2-LEAD-002-CODEX-DESIGN-190'
    uses:
    - data: 260 技术范围
      lines: [179, 216]
    - data: G01 四字
      lines: [199, 199]
    - data: G02 四字
      lines: [200, 200]
    - data: G03 四字
      lines: [201, 201]
    - data: G04 四字
      lines: [202, 202]
    - data: G05 四字
      lines: [203, 203]
    - data: G06 四字
      lines: [204, 204]
    - data: G07 四字
      lines: [205, 205]
    - data: G08 四字
      lines: [206, 206]
    - data: 六件规格、独审核法和发表回读边界
      lines: [259, 270]
  S189:
    path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-DISK-NAMING-189-review.md
    commit_short12: ff3b64b53be0
    blob_short12: 98494c6204c3
    sha256_short12: 061e5ba4f180
    bytes: 26699
    identity:
    - line: 28
      text: 'followup_id: CORE-KERNEL-ATA-DISK-NAMING-189'
    - line: 55
      text: 'independent_review_by: MYOS2-LEAD-002-CODEX-REVIEW-189'
    - line: 58
      text: 'reviewed_exec_short12: e8a607809191'
    - line: 63
      text: 'independent_report_sha256_short12: ed6f944b806e'
    - line: 90
      text: 'followup_id: CORE-KERNEL-ATA-DISK-NAMING-189'
    - line: 93
      text: 'authored_by: MYOS2-LEAD-002-CODEX-REVIEW-189'
    - line: 94
      text: 'reviewer_task_id: 01a26a3a-9ba3-7bf2-9dfc-1fab72e219ef'
    uses:
    - data: 189采纳、签闭和P6
      lines: [54, 72]
    - data: R188-01 独审发表行
      lines: [227, 227]
    - data: R188-02 独审发表行
      lines: [229, 229]
    - data: R188-03 独审发表行
      lines: [238, 238]
    - data: 189 六件字节、历史和签闭的独审记录
      lines: [246, 261]
  K190:
    path: agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-12-ata-disk-naming189-reviewed-ata-sector-geometry190.md
    commit_short12: ff3b64b53be0
    blob_short12: 44e50af3e2a5
    sha256_short12: a7c539e80a98
    bytes: 7762
    identity:
    - line: 30
      text: 'followup_id: CORE-KERNEL-ATA-DISK-NAMING-189'
    - line: 58
      text: 'successor_design_by: MYOS2-LEAD-002-CODEX-DESIGN-190'
    - line: 75
      text: 'next_batch: 190'
    uses:
    - data: 189回读和190发令
      lines: [78, 110]
  MD:
    path: kernel-ata-sector-geometry.md
    version_scope: SAME_BATCH_FROZEN_BYTES
    blob_short12: 49675a57011f
    sha256_short12: bf5352226d7f
    bytes: 21439
    identity:
    - line: 4
      text: 'followup_id: CORE-KERNEL-ATA-SECTOR-GEOMETRY-190'
    - line: 6
      text: 'record_type: ata_sector_geometry_analysis'
    - line: 8
      text: 'authored_by: MYOS2-LEAD-002-CODEX-EXEC-50'
    uses:
    - data: G03 与 G04
      lines: [273, 274]
    - data: 三个命令步骤
      lines: [299, 301]
    - data: 八案行
      lines: [271, 278]
    - data: 两路及最终合计
      lines: [284, 286]
    - data: 限定文本清点
      lines: [311, 313]
    - data: G01 主表
      lines: [271, 271]
    - data: G02 主表
      lines: [272, 272]
    - data: G03 主表
      lines: [273, 273]
    - data: G04 主表
      lines: [274, 274]
    - data: G05 主表
      lines: [275, 275]
    - data: G06 主表
      lines: [276, 276]
    - data: G07 主表
      lines: [277, 277]
    - data: G08 主表
      lines: [278, 278]
    - data: source_route 主表行
      lines: [284, 284]
    - data: format_route 主表行
      lines: [285, 285]
    - data: totals 主表行
      lines: [286, 286]
    - data: C01 主表原行
      lines: [299, 299]
    - data: C02 主表原行
      lines: [300, 300]
    - data: C03 主表原行
      lines: [301, 301]
  FY:
    path: facts-and-boundaries.yaml
    version_scope: SAME_BATCH_FROZEN_BYTES
    blob_short12: e40ee1a7e2ab
    sha256_short12: a9ff17784ffe
    bytes: 45474
    identity:
    - line: 3
      text: 'followup_id: CORE-KERNEL-ATA-SECTOR-GEOMETRY-190'
    - line: 5
      text: 'record_type: ata_sector_geometry_facts'
    - line: 7
      text: 'authored_by: MYOS2-LEAD-002-CODEX-EXEC-50'
    uses:
    - data: cases
      lines: [264, 736]
    - data: totals_by_route
      lines: [737, 739]
    - data: totals
      lines: [740, 740]
    - data: command_rows
      lines: [741, 777]
    - data: evidence_index
      lines: [245, 263]
    - data: nodes
      lines: [824, 852]
    - data: edges
      lines: [853, 887]
    - data: G01 两路明细
      lines: [265, 323]
    - data: G02 两路明细
      lines: [324, 382]
    - data: G03 两路明细
      lines: [383, 441]
    - data: G04 两路明细
      lines: [442, 500]
    - data: G05 两路明细
      lines: [501, 559]
    - data: G06 两路明细
      lines: [560, 618]
    - data: G07 两路明细
      lines: [619, 677]
    - data: G08 两路明细
      lines: [678, 736]
    - data: source_route 原计数
      lines: [738, 738]
    - data: format_route 原计数
      lines: [739, 739]
    - data: totals 原计数
      lines: [740, 740]
    - data: C01 普通定位与证据键
      lines: [742, 751]
    - data: C02 普通定位与证据键
      lines: [752, 763]
    - data: C03 普通定位与证据键
      lines: [764, 777]
  DT:
    path: kernel-ata-sector-geometry-paths.dot
    version_scope: SAME_BATCH_FROZEN_BYTES
    blob_short12: 95da0963518c
    sha256_short12: 34ff46611e1f
    bytes: 16490
    identity:
    - line: 4
      text: 'followup_id: CORE-KERNEL-ATA-SECTOR-GEOMETRY-190'
    - line: 6
      text: 'record_type: ata_sector_geometry_paths'
    - line: 8
      text: 'authored_by: MYOS2-LEAD-002-CODEX-EXEC-50'
    uses:
    - data: 图节点
      lines: [65, 92]
    - data: 图边
      lines: [93, 126]
  DF:
    path: deferred-findings.yaml
    version_scope: SAME_BATCH_FROZEN_BYTES
    blob_short12: d96df92b3c61
    sha256_short12: 4c0e6b702b99
    bytes: 82973
    identity:
    - line: 3
      text: 'followup_id: CORE-KERNEL-ATA-SECTOR-GEOMETRY-190'
    - line: 5
      text: 'record_type: ata_sector_geometry_deferred'
    - line: 7
      text: 'authored_by: MYOS2-LEAD-002-CODEX-EXEC-50'
    uses:
    - data: D00
      lines: [403, 403]
    - data: history_counts
      lines: [405, 405]
    - data: inherited_document_closures
      lines: [406, 527]
    - data: adopted_document_closures
      lines: [528, 614]
    - data: inherited_technical_items
      lines: [615, 911]
    - data: new_technical_gaps
      lines: [912, 943]
    - data: R188-01 完整承接与重开规则
      lines: [529, 557]
    - data: R188-02 完整承接与重开规则
      lines: [558, 586]
    - data: R188-03 完整承接与重开规则
      lines: [587, 614]
    - data: MyOS2:190:U190-01
      lines: [913, 928]
    - data: MyOS2:190:U190-02
      lines: [929, 943]
  EV:
    path: evidence.md
    version_scope: SAME_BATCH_FROZEN_BYTES
    blob_short12: 9acf2b0ed5a7
    sha256_short12: 6264c640fe9f
    bytes: 13761
    identity:
    - line: 4
      text: 'followup_id: CORE-KERNEL-ATA-SECTOR-GEOMETRY-190'
    - line: 6
      text: 'record_type: ata_sector_geometry_evidence'
    - line: 8
      text: 'authored_by: MYOS2-LEAD-002-CODEX-EXEC-50'
    uses:
    - data: 八个原窗
      lines: [206, 299]
    - data: 双图版本、三类区间与两条抽查边
      lines: [300, 314]
    - data: 两图字段抽查
      lines: [300, 314]
  D189:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/deferred-findings.yaml
    commit_short12: e8a607809191
    blob_short12: cbf9e9cb4833
    sha256_short12: 9a332a0f31e3
    bytes: 81932
    identity:
    - line: 3
      text: 'followup_id: CORE-KERNEL-ATA-DISK-NAMING-189'
    - line: 8
      text: 'authored_by: MYOS2-LEAD-002-CODEX-EXEC-49'
    uses:
    - data: 189 原签闭计数
      lines: [1306, 1306]
    - data: 189 的两笔新增与 36 笔总数
      lines: [2124, 2190]
    - data: R188-01 作者旧条目
      lines: [667, 688]
    - data: R188-02 作者旧条目
      lines: [689, 704]
    - data: R188-03 作者旧条目
      lines: [705, 719]
  K189:
    path: agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-12-ata-capacity188-reviewed-ata-disk-naming189.md
    commit_short12: 476080339aea
    blob_short12: 3e5e0f22971a
    sha256_short12: b0c33defa95a
    bytes: 7954
    identity:
    - line: 33
      text: 'followup_id: CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188'
    uses:
    - data: 原188退回及容量计数
      lines: [70, 84]
  I259:
    path: agent-workspace/lead/MYOS2-LEAD-002/259-kernel-ata-disk-naming-contract.md
    commit_short12: 476080339aea
    blob_short12: 692433f67674
    sha256_short12: 7e9898755257
    bytes: 38779
    identity:
    - line: 4
      text: 'followup_id: CORE-KERNEL-ATA-DISK-NAMING-189'
    - line: 7
      text: 'authored_by: MYOS2-LEAD-002-CODEX-DESIGN-189'
    uses:
    - data: 188容量与189问题边界
      lines: [163, 167]
  M189:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/MANIFEST.md
    commit_short12: e8a607809191
    blob_short12: 72accaa7a585
    sha256_short12: 57b6ff57ce38
    bytes: 29591
    identity:
    - line: 4
      text: 'followup_id: CORE-KERNEL-ATA-DISK-NAMING-189'
    - line: 9
      text: 'authored_by: MYOS2-LEAD-002-CODEX-EXEC-49'
    uses:
    - data: 189 冻结六件及旧主结果
      lines: [637, 650]
  B189:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/kernel-ata-disk-naming.md
    commit_short12: e8a607809191
    blob_short12: 1f69ab6e1258
    sha256_short12: c0c8e1132bd3
    bytes: 11353
    identity:
    - line: 4
      text: 'followup_id: CORE-KERNEL-ATA-DISK-NAMING-189'
    - line: 9
      text: 'authored_by: MYOS2-LEAD-002-CODEX-EXEC-49'
    uses:
    - data: 189 名称与探测表
      lines: [196, 222]
  G31:
    path: agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
    commit_short12: ff3b64b53be0
    blob_short12: ddc6117ded77
    sha256_short12: 199d80aca4e3
    bytes: 90690
    identity:
    - line: 2
      text: 'task_id: MYOS2-LEAD-002'
    - line: 600
      text: '### 第31条 · 2026-12-01 · 主对话协调、后台分工与旧席回收'
    uses:
    - data: 工作令第31条后台分工
      lines: [600, 610]
  G79:
    path: agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md
    commit_short12: ff3b64b53be0
    blob_short12: 3b92828411e5
    sha256_short12: 4170527390d2
    bytes: 6476
    identity:
    - line: 2
      text: 'task_id: MYOS2-LEAD-002'
    - line: 4
      text: 'record_type: workload_accounting_and_work_package_design_decision'
    uses:
    - data: 任务范围和复核
      lines: [41, 59]
  G63:
    path: agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md
    commit_short12: ff3b64b53be0
    blob_short12: 2dd70d822b3b
    sha256_short12: a60f26834a71
    bytes: 6281
    identity:
    - line: 2
      text: 'task_id: MYOS2-LEAD-002'
    - line: 4
      text: 'record_type: owner_direction_github_transient_write_retry_and_readback'
    uses:
    - data: 异常恢复与真实回读
      lines: [30, 67]
  PROTO:
    path: agent-workspace/tasks/00-gpt-task-protocol-v2.md
    commit_short12: ff3b64b53be0
    blob_short12: ebb0e304cf48
    sha256_short12: 3a38f239f4a8
    bytes: 10239
    identity:
    - line: 4
      text: 'record_type: gpt_task_protocol'
    uses:
    - data: 执行协议门
      lines: [13, 96]
  CONV:
    path: agent-workspace/conventions.md
    commit_short12: ff3b64b53be0
    blob_short12: ca21465d1319
    sha256_short12: 78cf52c177ed
    bytes: 6041
    identity:
    - line: 6
      text: 2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。
    uses:
    - data: 唯一写区原句
      lines: [6, 6]
  F:
    path: mykernel/scripts/options_flags.cmake
    commit_short12: a039d9803ade
    blob_short12: 6019436417ad
    sha256_short12: 67d64e8ae02f
    bytes: 2658
    identity:
    - line: 39
      text: set(CMAKE_C_FLAGS
    - line: 58
      text: set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} ${UNUSED_MACRO} \
    uses:
    - data: time flags
      lines: [41, 41]
  P:
    path: mykernel/debug/panic.c
    commit_short12: a039d9803ade
    blob_short12: 2e9d5b195559
    sha256_short12: 08104a5fa836
    bytes: 6472
    identity:
    - line: 79
      text: "\tthis_cpu = smp_processor_id();"
    uses:
    - data: time panic
      lines: [79, 79]
  FH:
    path: mykernel/scripts/options_flags.cmake
    commit_short12: e8e60cd19540
    blob_short12: 69f129d529fe
    sha256_short12: fb42dce04a4a
    bytes: 2546
    identity:
    - line: 38
      text: set(CMAKE_C_FLAGS
    uses:
    - data: 旧 master flags
      lines: [40, 40]
  PH:
    path: mykernel/debug/panic.c
    commit_short12: e8e60cd19540
    blob_short12: a66882bf491d
    sha256_short12: 45f2862ffa29
    bytes: 6476
    identity:
    - line: 79
      text: "\tthis_cpu = raw_smp_processor_id();"
    uses:
    - data: 旧 master panic
      lines: [79, 79]
  FD:
    path: mykernel/scripts/options_flags.cmake
    commit_short12: 265f8a5a04cd
    blob_short12: 6019436417ad
    sha256_short12: 67d64e8ae02f
    bytes: 2658
    identity:
    - line: 39
      text: set(CMAKE_C_FLAGS
    uses:
    - data: direct master flags
      lines: [41, 41]
  PD:
    path: mykernel/debug/panic.c
    commit_short12: 265f8a5a04cd
    blob_short12: 2e9d5b195559
    sha256_short12: 08104a5fa836
    bytes: 6472
    identity:
    - line: 79
      text: "\tthis_cpu = smp_processor_id();"
    uses:
    - data: direct master panic
      lines: [79, 79]
branch_canary_quotes:
  time:
    flags: "\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\"
    panic: "\tthis_cpu = smp_processor_id();"
  historical:
    flags: "\t-m64 -mcmodel=large -fPIE \\"
    panic: "\tthis_cpu = raw_smp_processor_id();"
  direct:
    flags: "\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\"
    panic: "\tthis_cpu = smp_processor_id();"
branch_canary_hits_order:
- time_exact_line
- historical_master_exact_line
branch_canary_hits:
  flags:
    time:
    - 1
    - 0
    historical:
    - 0
    - 1
    direct:
    - 1
    - 0
  panic:
    time:
    - 1
    - 0
    historical:
    - 0
    - 1
    direct:
    - 1
    - 0
current_master_matches_time_canary_blobs: true
P9_7:
  historical_quotes: MATCH
  live_source_exclusivity: NOT_APPLICABLE_SAME_BLOB
  live_identity: CHECKED_FULL_REF_AND_COMMIT
exact_refs:
  lead:
    ref: refs/heads/agent/MYOS2-LEAD-002
    commit_short12: ff3b64b53be0
    tree_short12: c6ed9d7541fb
  exec:
    ref: refs/heads/claude/dazzling-cori-q0dnyt
    commit_short12: e8a607809191
    tree_short12: 876cc468d677
  time:
    ref: refs/heads/time
    commit_short12: a039d9803ade
    tree_short12: fa8d26ffa2cf
  master:
    ref: refs/heads/master
    commit_short12: 265f8a5a04cd
    tree_short12: 6573fbc8756d
prior_historical_master_short12: e8e60cd19540
startup_selfcheck_quote: 2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。
self_check:
  verified_claims: 8
  quotes_reconfirmed: 8
  downgraded_to_inferred: 0
verified_claims_by_file:
  MANIFEST.md: 0
  kernel-ata-sector-geometry.md: 0
  facts-and-boundaries.yaml: 0
  kernel-ata-sector-geometry-paths.dot: 0
  deferred-findings.yaml: 0
  evidence.md: 8
guidance_readback:
  project_documents: 16
  work_order_last_line: 610
  common_rules: MA 1.1-r10.359，01–14、16 全文 L1–572 及接收配套
  Mnemosyne: 任务局部接收和命名
  ledger_items: 28
  ledger_sha256_short12: 69437c47885f
first_author_G00:
  status: PASS
  at: '2026-12-12T20:54:49+08:00'
  supplement_at: '2026-12-12T20:58:16+08:00'
  fixed_release_git_blob_short12: e872bb46c59b
  exec_non_tree: 2464
  result_directory_empty: true
  publisher_lock_free: true
  prs:
    '16':
      counts:
        issue-comments: 27
        inline-comments: 0
        reviews: 1
      pages:
        issue-comments:
        - 27
        - 0
        inline-comments:
        - 0
        reviews:
        - 1
        - 0
      body_utf16_length: 65532
    '17':
      counts:
        issue-comments: 381
        inline-comments: 0
        reviews: 30
      pages:
        issue-comments:
        - 100
        - 100
        - 100
        - 81
        - 0
        inline-comments:
        - 0
        reviews:
        - 30
        - 0
      body_utf16_length: 65507
  positive_markers_unique: 277
  negative_markers_absent: 223
  fixed_release: https://github.com/08822407d/MyOS2/pull/17#issuecomment-7651929372
write_retry_log: not_needed_at_local_candidate_stage
---

# 第 190 批 · ATA 扇区几何和命令初始化

八组普通标识字的两条计算路径得到相同结果。G03 为 512 B 的逻辑扇区，留 7 个逻辑扇区到边界。G04 为 4,096 B 的逻辑扇区，偏移为零。IDENTIFY 的静态调用在重置时给命令的 sect_size 写入 ATA_SECT_SIZE，在外层用 len 写入 nbytes。两条件宏都适用时，传给外层的 SECTOR_SIZE 为 512 B。 [I260 260 技术范围 L179–216](https://github.com/08822407d/MyOS2/blob/ff3b64b53be0/agent-workspace/lead/MYOS2-LEAD-002/260-kernel-ata-sector-geometry-contract.md#L179-L216) · [MD G03 与 G04 L273–274](kernel-ata-sector-geometry.md#L273-L274) · [MD 三个命令步骤 L299–301](kernel-ata-sector-geometry.md#L299-L301)

公开成果的读取顺序从主表和证据开始。机器消费可直接取事实明细、双图和延期件。

| 文件 | 消费入口 |
| --- | --- |
| MANIFEST.md | 本索引、G00、八案、统计、证据及历史入口 |
| kernel-ata-sector-geometry.md | [MD 八案行 L271–278](kernel-ata-sector-geometry.md#L271-L278) · [MD 两路及最终合计 L284–286](kernel-ata-sector-geometry.md#L284-L286) · [MD 三个命令步骤 L299–301](kernel-ata-sector-geometry.md#L299-L301) · [MD 限定文本清点 L311–313](kernel-ata-sector-geometry.md#L311-L313) |
| facts-and-boundaries.yaml | [FY cases L264–736](facts-and-boundaries.yaml#L264-L736) · [FY totals_by_route L737–739](facts-and-boundaries.yaml#L737-L739) · [FY totals L740](facts-and-boundaries.yaml#L740) · [FY command_rows L741–777](facts-and-boundaries.yaml#L741-L777) · [FY evidence_index L245–263](facts-and-boundaries.yaml#L245-L263) · [FY nodes L824–852](facts-and-boundaries.yaml#L824-L852) · [FY edges L853–887](facts-and-boundaries.yaml#L853-L887) |
| kernel-ata-sector-geometry-paths.dot | [DT 图节点 L65–92](kernel-ata-sector-geometry-paths.dot#L65-L92) · [DT 图边 L93–126](kernel-ata-sector-geometry-paths.dot#L93-L126) |
| deferred-findings.yaml | [DF D00 L403](deferred-findings.yaml#L403) · [DF history_counts L405](deferred-findings.yaml#L405) · [DF inherited_document_closures L406–527](deferred-findings.yaml#L406-L527) · [DF adopted_document_closures L528–614](deferred-findings.yaml#L528-L614) · [DF inherited_technical_items L615–911](deferred-findings.yaml#L615-L911) · [DF new_technical_gaps L912–943](deferred-findings.yaml#L912-L943) |
| evidence.md | [EV 八个原窗 L206–299](evidence.md#L206-L299) · [EV 双图版本、三类区间与两条抽查边 L300–314](evidence.md#L300-L314) |

## 八案与具名合计

| 案例 | logical_bytes | log2_per_phys | offset_logical_sectors | 主表 | 事实件 | 题设 |
| --- | --- | --- | --- | --- | --- | --- |
| G01 | 512 | 0 | 0 | [MD G01 主表 L271](kernel-ata-sector-geometry.md#L271) | [FY G01 两路明细 L265–323](facts-and-boundaries.yaml#L265-L323) | [I260 G01 四字 L199](https://github.com/08822407d/MyOS2/blob/ff3b64b53be0/agent-workspace/lead/MYOS2-LEAD-002/260-kernel-ata-sector-geometry-contract.md#L199) |
| G02 | 4096 | 0 | 0 | [MD G02 主表 L272](kernel-ata-sector-geometry.md#L272) | [FY G02 两路明细 L324–382](facts-and-boundaries.yaml#L324-L382) | [I260 G02 四字 L200](https://github.com/08822407d/MyOS2/blob/ff3b64b53be0/agent-workspace/lead/MYOS2-LEAD-002/260-kernel-ata-sector-geometry-contract.md#L200) |
| G03 | 512 | 3 | 7 | [MD G03 主表 L273](kernel-ata-sector-geometry.md#L273) | [FY G03 两路明细 L383–441](facts-and-boundaries.yaml#L383-L441) | [I260 G03 四字 L201](https://github.com/08822407d/MyOS2/blob/ff3b64b53be0/agent-workspace/lead/MYOS2-LEAD-002/260-kernel-ata-sector-geometry-contract.md#L201) |
| G04 | 4096 | 3 | 0 | [MD G04 主表 L274](kernel-ata-sector-geometry.md#L274) | [FY G04 两路明细 L442–500](facts-and-boundaries.yaml#L442-L500) | [I260 G04 四字 L202](https://github.com/08822407d/MyOS2/blob/ff3b64b53be0/agent-workspace/lead/MYOS2-LEAD-002/260-kernel-ata-sector-geometry-contract.md#L202) |
| G05 | 512 | 1 | 0 | [MD G05 主表 L275](kernel-ata-sector-geometry.md#L275) | [FY G05 两路明细 L501–559](facts-and-boundaries.yaml#L501-L559) | [I260 G05 四字 L203](https://github.com/08822407d/MyOS2/blob/ff3b64b53be0/agent-workspace/lead/MYOS2-LEAD-002/260-kernel-ata-sector-geometry-contract.md#L203) |
| G06 | 131072 | 2 | 0 | [MD G06 主表 L276](kernel-ata-sector-geometry.md#L276) | [FY G06 两路明细 L560–618](facts-and-boundaries.yaml#L560-L618) | [I260 G06 四字 L204](https://github.com/08822407d/MyOS2/blob/ff3b64b53be0/agent-workspace/lead/MYOS2-LEAD-002/260-kernel-ata-sector-geometry-contract.md#L204) |
| G07 | 1024 | 2 | 1 | [MD G07 主表 L277](kernel-ata-sector-geometry.md#L277) | [FY G07 两路明细 L619–677](facts-and-boundaries.yaml#L619-L677) | [I260 G07 四字 L205](https://github.com/08822407d/MyOS2/blob/ff3b64b53be0/agent-workspace/lead/MYOS2-LEAD-002/260-kernel-ata-sector-geometry-contract.md#L205) |
| G08 | 512 | 0 | 0 | [MD G08 主表 L278](kernel-ata-sector-geometry.md#L278) | [FY G08 两路明细 L678–736](facts-and-boundaries.yaml#L678-L736) | [I260 G08 四字 L206](https://github.com/08822407d/MyOS2/blob/ff3b64b53be0/agent-workspace/lead/MYOS2-LEAD-002/260-kernel-ata-sector-geometry-contract.md#L206) |

| 口径 | cases | size_from_words | size_default | exp_from_word | exp_default | offset_body | offset_subtractions | offset_zero_outputs | 主表行 | 事实来源 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| source_route | 8 | 4 | 4 | 5 | 3 | 3 | 2 | 6 | [MD source_route 主表行 L284](kernel-ata-sector-geometry.md#L284) | [FY source_route 原计数 L738](facts-and-boundaries.yaml#L738) |
| format_route | 8 | 4 | 4 | 5 | 3 | 3 | 2 | 6 | [MD format_route 主表行 L285](kernel-ata-sector-geometry.md#L285) | [FY format_route 原计数 L739](facts-and-boundaries.yaml#L739) |
| totals | 8 | 4 | 4 | 5 | 3 | 3 | 2 | 6 | [MD totals 主表行 L286](kernel-ata-sector-geometry.md#L286) | [FY totals 原计数 L740](facts-and-boundaries.yaml#L740) |

### 命令三行定位

| 步骤 | 阶段 | 主表 | 事实明细 |
| --- | --- | --- | --- |
| C01 | 读标识与传参 | [MD C01 主表原行 L299](kernel-ata-sector-geometry.md#L299) | [FY C01 普通定位与证据键 L742–751](facts-and-boundaries.yaml#L742-L751) |
| C02 | 选命令并重置 | [MD C02 主表原行 L300](kernel-ata-sector-geometry.md#L300) | [FY C02 普通定位与证据键 L752–763](facts-and-boundaries.yaml#L752-L763) |
| C03 | 重置返回后填长度 | [MD C03 主表原行 L301](kernel-ata-sector-geometry.md#L301) | [FY C03 普通定位与证据键 L764–777](facts-and-boundaries.yaml#L764-L777) |

### 图与原窗计数

冻结图有 28 个节点、34 条边，键表 18 个定义，边有 72 次有序引用。证据件含八个正式原窗及两条边的全字段抽查。 [FY evidence_index L245–263](facts-and-boundaries.yaml#L245-L263) · [FY nodes L824–852](facts-and-boundaries.yaml#L824-L852) · [FY edges L853–887](facts-and-boundaries.yaml#L853-L887) · [EV 两图字段抽查 L300–314](evidence.md#L300-L314)

## 历史签闭与技术待证

沿用 17 笔原文档签闭和 189 独审签闭的 3 笔，共 20 笔。当前文档补正 D00 计 0。技术待证 36 笔继承，加 2 笔新增，共 38 笔。 [DF history_counts L405](deferred-findings.yaml#L405) · [S189 189采纳、签闭和P6 L54–72](https://github.com/08822407d/MyOS2/blob/ff3b64b53be0/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-DISK-NAMING-189-review.md#L54-L72) · [D189 189 原签闭计数 L1306](https://github.com/08822407d/MyOS2/blob/e8a607809191/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/deferred-findings.yaml#L1306) · [D189 189 的两笔新增与 36 笔总数 L2124–2190](https://github.com/08822407d/MyOS2/blob/e8a607809191/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/deferred-findings.yaml#L2124-L2190)

| 补正 | 189 成稿旧态 | 进入 190 的状态 | 本批延期定位 | 原条目 | 固定签闭 |
| --- | --- | --- | --- | --- | --- |
| R188-01 | OPEN | CLOSED | [DF R188-01 完整承接与重开规则 L529–557](deferred-findings.yaml#L529-L557) | [D189 R188-01 作者旧条目 L667–688](https://github.com/08822407d/MyOS2/blob/e8a607809191/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/deferred-findings.yaml#L667-L688) | [S189 R188-01 独审发表行 L227](https://github.com/08822407d/MyOS2/blob/ff3b64b53be0/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-DISK-NAMING-189-review.md#L227) |
| R188-02 | OPEN | CLOSED | [DF R188-02 完整承接与重开规则 L558–586](deferred-findings.yaml#L558-L586) | [D189 R188-02 作者旧条目 L689–704](https://github.com/08822407d/MyOS2/blob/e8a607809191/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/deferred-findings.yaml#L689-L704) | [S189 R188-02 独审发表行 L229](https://github.com/08822407d/MyOS2/blob/ff3b64b53be0/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-DISK-NAMING-189-review.md#L229) |
| R188-03 | OPEN | CLOSED | [DF R188-03 完整承接与重开规则 L587–614](deferred-findings.yaml#L587-L614) | [D189 R188-03 作者旧条目 L705–719](https://github.com/08822407d/MyOS2/blob/e8a607809191/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/deferred-findings.yaml#L705-L719) | [S189 R188-03 独审发表行 L238](https://github.com/08822407d/MyOS2/blob/ff3b64b53be0/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-DISK-NAMING-189-review.md#L238) |

| 本批新增待证 | 所需证据 | 判定与边界 |
| --- | --- | --- |
| MyOS2:190:U190-01 | 活动配置、头文件选择、翻译和链接产物 | [DF MyOS2:190:U190-01 L913–928](deferred-findings.yaml#L913-L928) |
| MyOS2:190:U190-02 | 设备标识、活动调用、命令字段和观测时点 | [DF MyOS2:190:U190-02 L929–943](deferred-findings.yaml#L929-L943) |

## 固定输入和接收状态

188 的容量计数、189 的磁盘名和 190 的扇区几何分别对应各自的固定输入。189 的已发表六件总计 172,283 字节。三条 R188 的旧退回与 189 的签闭各保留其历史版本。 [K189 原188退回及容量计数 L70–84](https://github.com/08822407d/MyOS2/blob/476080339aea/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-12-ata-capacity188-reviewed-ata-disk-naming189.md#L70-L84) · [I259 188容量与189问题边界 L163–167](https://github.com/08822407d/MyOS2/blob/476080339aea/agent-workspace/lead/MYOS2-LEAD-002/259-kernel-ata-disk-naming-contract.md#L163-L167) · [M189 189 冻结六件及旧主结果 L637–650](https://github.com/08822407d/MyOS2/blob/e8a607809191/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/MANIFEST.md#L637-L650) · [B189 189 名称与探测表 L196–222](https://github.com/08822407d/MyOS2/blob/e8a607809191/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/kernel-ata-disk-naming.md#L196-L222) · [S189 189 六件字节、历史和签闭的独审记录 L246–261](https://github.com/08822407d/MyOS2/blob/ff3b64b53be0/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-DISK-NAMING-189-review.md#L246-L261)

现行 16 项项目规则已读取，工作令至 L610。另读 MA 1.1-r10.359 共用 01–14、16 全文和接收配套，以及 Mne 的任务局部接收和命名依据。派单身份为本批作者实例，后台认证 UNATTESTED。 [G31 工作令第31条后台分工 L600–610](https://github.com/08822407d/MyOS2/blob/ff3b64b53be0/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L600-L610) · [G79 任务范围和复核 L41–59](https://github.com/08822407d/MyOS2/blob/ff3b64b53be0/agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md#L41-L59) · [G63 异常恢复与真实回读 L30–67](https://github.com/08822407d/MyOS2/blob/ff3b64b53be0/agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md#L30-L67) · [PROTO 执行协议门 L13–96](https://github.com/08822407d/MyOS2/blob/ff3b64b53be0/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L13-L96) · [CONV 唯一写区原句 L6](https://github.com/08822407d/MyOS2/blob/ff3b64b53be0/agent-workspace/conventions.md#L6)

本人 G00 在 2026-12-12T20:54:49+08:00 留档。补取四引用对应提交对象及 260／189 采纳／检查点、189 原六件的固定 Contents，与 Git 对象原字节相合。初始执行树 2,464 个非树条目，新目录为空，发表锁空闲。PR 16 为 Open/Ready，PR 17 为 Open/Draft，初始顶评／评审／行评分别为 27／1／0 和 381／30／0。两 PR 的三类分页读至空页。合同发令标记唯一，本作者交付标记零命中。 [K190 189回读和190发令 L78–110](https://github.com/08822407d/MyOS2/blob/ff3b64b53be0/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-12-ata-disk-naming189-reviewed-ata-sector-geometry190.md#L78-L110)

历史分支原句在各自一侧命中一次，另一侧零次。现 direct master 与 time 的两文件各自同 Blob，当前分支身份以完整 ref 和提交对象确定。P9.7 的实时源码排他条件在当前分支关系下失效。 [F time flags L41](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L41) · [P time panic L79](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/debug/panic.c#L79) · [FH 旧 master flags L40](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/scripts/options_flags.cmake#L40) · [PH 旧 master panic L79](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/debug/panic.c#L79) · [FD direct master flags L41](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/scripts/options_flags.cmake#L41) · [PD direct master panic L79](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/debug/panic.c#L79)

本批使用固定文本和普通字数组，完整本地 P9、预处理、编译链接、内核源码内的程序和脚本、Graphviz、虚拟机、真实 I/O、安全测试和项目运行均为 NOT_RUN。本人 G04 待 X14 实际发表后另做。
