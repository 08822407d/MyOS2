---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-ATA-FLUSH-CAPABILITY-193
role: author
product: MANIFEST.md
record_type: author_delivery_manifest
evidence_class: 正式合同与回读、六件实测清单、来源登记和两个补正入口
authored_by: MYOS2-LEAD-002-CODEX-EXEC-53
author_task_id: 01a26f88-aeea-7cc2-85c2-c59ab2e87268
produced_by: gpt-6.2-sol
client_model: gpt-6.2-sol
client_reasoning_effort: max
model_per_owner: gpt-6.2-sol / max
backend_attestation: UNATTESTED
publication_assignment: MYOS2-A-X15
coordinator_task_id: 01a26a95-55c4-74d2-9dcc-b5e70c61629d
date: '2026-12-13'
date_timezone: Asia/Shanghai
phase: 2
base_snapshot: time（分支名）
source_pin_short12: a039d9803ade
status: final
open_questions:
- R192-01 与 R192-02 均已补正，交回时保持 OPEN，等待具名独审。
- MyOS2:193:U193-01 仍需与固定源对应的装入对象及同一设备的配置原字和标志证据。
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-13-ata-taskfile-address192-reviewed-ata-flush-capability193.md
- kernel-ata-flush-capability.md
- facts-and-boundaries.yaml
- kernel-ata-flush-capability-paths.dot
- deferred-findings.yaml
- evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/kernel-ata-taskfile-address.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/kernel-ata-taskfile-address-paths.dot
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-TASKFILE-ADDRESS-192-review.md
- agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-MULTIPLE-COUNT-191-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-13-ata-multiple-count191-reviewed-ata-taskfile-address192.md
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
- agent-workspace/tasks/00-gpt-task-protocol-v2.md
- agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
- agent-workspace/conventions.md
- agent-workspace/README.md
- agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md
- agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md
- agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md
- agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md
- agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md
- agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md
- agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md
- agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md
- agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md
- agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md
- agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md
- agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
project_programs_and_scripts: NOT_RUN
preprocess: NOT_RUN
build: NOT_RUN
link: NOT_RUN
graphviz: NOT_RUN
vm: NOT_RUN
real_io: NOT_RUN
security_tests: NOT_RUN
read_channel: mixed
read_channel_detail: 本人读取固定 Git 原字节、私有治理与原独审。GitHub GET 核四 ref、提交对象、固定 Contents、两 PR 正文及三类讨论至空页。
startup_selfcheck_quote: 2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。
self_check:
  verified_claims: 8
  quotes_reconfirmed: 8
  downgraded_to_inferred: 0
formal_window_distribution:
  MANIFEST.md: 0
  kernel-ata-flush-capability.md: 0
  facts-and-boundaries.yaml: 0
  kernel-ata-flush-capability-paths.dot: 0
  deferred-findings.yaml: 0
  evidence.md: 8
branch_canary_quotes:
  time:
    flags: "\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\"
    panic: "\tthis_cpu = smp_processor_id();"
  historical_source_master:
    flags: "\t-m64 -mcmodel=large -fPIE \\"
    panic: "\tthis_cpu = raw_smp_processor_id();"
  direct_master:
    flags: "\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\"
    panic: "\tthis_cpu = smp_processor_id();"
branch_canary_exact_line_counts:
  time:
    time:
    - 1
    - 1
    historical_source_master:
    - 0
    - 0
    direct_master:
    - 1
    - 1
  historical_source_master:
    time:
    - 0
    - 0
    historical_source_master:
    - 1
    - 1
    direct_master:
    - 0
    - 0
  direct_master:
    time:
    - 1
    - 1
    historical_source_master:
    - 0
    - 0
    direct_master:
    - 1
    - 1
branch_canary_count_pair_order:
- flags
- panic
live_P9_7_exclusive: false
G00:
  initial_capture: '2026-12-13T21:13:31+08:00'
  refs_short12:
    lead: 6187c9b07a86
    exec: 5d728b2a17cd
    time: a039d9803ade
    master: 265f8a5a04cd
  exec_parent_non_tree: 2482
  result_directory_empty: true
  publisher_lock_free: true
  unique_release_markers_for_batch: 1
  bound_author_marker_hits: 0
  discussion_pages:
    '16':
      issue-comments:
      - 30
      - 0
      inline-comments:
      - 0
      reviews:
      - 1
      - 0
    '17':
      issue-comments:
      - 100
      - 100
      - 100
      - 87
      - 0
      inline-comments:
      - 0
      reviews:
      - 30
      - 0
guidance_scope:
  project_documents: 16
  work_order_last_line: 610
  personal_rule_entries: 28
  MA_release_short12: 016ab9422da4
  MA_common_archive_short12: 590e4eb16508
  MA_MyOS2_adopted: 1.1-r10.359 01–14、16 及接收配套
  Mne_reference_short12: 273f02080353
  Mne_reference_scope: README、接收命令、批准规格 L186–205、命名登记 L445–595
prior_review_original:
  bytes: 29942
  sha256_short12: 4c038717dc43
  embedded_start_line: 88
  published_adoption_lines:
  - 78
  - 86
  published_checkpoint_lines:
  - 79
  - 100
  ranges:
    identity:
      original_lines:
      - 7
      - 14
      published_lines:
      - 94
      - 101
      range_sha256_short12: 901d69c124a0
    decision:
      original_lines:
      - 87
      - 99
      published_lines:
      - 174
      - 186
      range_sha256_short12: ad662b815188
    signed_prior_closures:
      original_lines:
      - 153
      - 169
      published_lines:
      - 240
      - 256
      range_sha256_short12: 5986629c24ca
    R192-01:
      original_lines:
      - 179
      - 190
      published_lines:
      - 266
      - 277
      range_sha256_short12: ecccce5c95b0
    R192-02:
      original_lines:
      - 192
      - 194
      published_lines:
      - 279
      - 281
      range_sha256_short12: 3a4fa02dcf83
    R191-01:
      original_lines:
      - 153
      - 155
      published_lines:
      - 240
      - 242
      range_sha256_short12: 1a7c3eff07dd
    R191-02:
      original_lines:
      - 157
      - 169
      published_lines:
      - 244
      - 256
      range_sha256_short12: 2b26c3bb59b5
  signed_by: MYOS2-LEAD-002-CODEX-REVIEW-192
  reviewer_task_id: 01a26f69-5f9c-7860-a97c-b8207344094a
R192_01:
  status: OPEN
  disposition: CORRECTED_AWAITING_INDEPENDENT_REVIEW
  groups:
  - old_entry: 主表
    old_index_registration:
      source: M
      lines:
      - 766
      - 771
      data: 192 索引的主表来源登记原行
      url: https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/MANIFEST.md#L766-L771
    old_index_body:
      source: M
      lines:
      - 1419
      - 1419
      data: 192 索引的主表正文原行
      url: https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/MANIFEST.md#L1419
    original_single_line:
      source: T
      lines:
      - 617
      - 617
      data: 旧主表单行实得为标题，八案地址 0/8
      url: https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/kernel-ata-taskfile-address.md#L617
    old_label_registration_line: 770
    corrected_fixed_uses:
    - source: T
      lines:
      - 633
      - 642
      data: 旧主表八案两种地址、十进制和相等状态
      url: https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/kernel-ata-taskfile-address.md#L633-L642
  - old_entry: 事实
    old_index_registration:
      source: M
      lines:
      - 252
      - 257
      data: 192 索引的事实来源登记原行
      url: https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/MANIFEST.md#L252-L257
    old_index_body:
      source: M
      lines:
      - 1420
      - 1420
      data: 192 索引的事实正文原行
      url: https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/MANIFEST.md#L1420
    original_single_line:
      source: Y
      lines:
      - 992
      - 992
      data: 旧事实单行实得为仅 A01 原输入
      url: https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/facts-and-boundaries.yaml#L992
    old_label_registration_line: 256
    corrected_fixed_uses:
    - source: Y
      lines:
      - 938
      - 944
      data: 旧事实七项用途补正
      url: https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/facts-and-boundaries.yaml#L938-L944
    - source: Y
      lines:
      - 1000
      - 1008
      data: 旧事实八案源码路明细
      url: https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/facts-and-boundaries.yaml#L1000-L1008
    - source: Y
      lines:
      - 1009
      - 1017
      data: 旧事实八案格式路明细
      url: https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/facts-and-boundaries.yaml#L1009-L1017
    - source: Y
      lines:
      - 1033
      - 1034
      data: 旧事实两个对照
      url: https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/facts-and-boundaries.yaml#L1033-L1034
    - source: Y
      lines:
      - 1028
      - 1030
      data: 旧事实源码路、格式路和最终的七项合计
      url: https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/facts-and-boundaries.yaml#L1028-L1030
    - source: Y
      lines:
      - 1107
      - 1143
      data: 旧事实 YAML 图字段、节点和边
      url: https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/facts-and-boundaries.yaml#L1107-L1143
  - old_entry: 延期
    old_index_registration:
      source: M
      lines:
      - 793
      - 798
      data: 192 索引的延期来源登记原行
      url: https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/MANIFEST.md#L793-L798
    old_index_body:
      source: M
      lines:
      - 1422
      - 1422
      data: 192 索引的延期正文原行
      url: https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/MANIFEST.md#L1422
    original_single_line:
      source: D
      lines:
      - 717
      - 717
      data: 旧延期单行实得为只给当时继承签闭 20
      url: https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/deferred-findings.yaml#L717
    old_label_registration_line: 797
    corrected_fixed_uses:
    - source: D
      lines:
      - 719
      - 720
      data: 旧延期总签闭 23 和待独审 2
      url: https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/deferred-findings.yaml#L719-L720
    - source: D
      lines:
      - 723
      - 723
      data: 旧延期总技术待证 42
      url: https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/deferred-findings.yaml#L723
  - old_entry: 证据
    old_index_registration:
      source: M
      lines:
      - 420
      - 425
      data: 192 索引的证据来源登记原行
      url: https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/MANIFEST.md#L420-L425
    old_index_body:
      source: M
      lines:
      - 1423
      - 1423
      data: 192 索引的证据正文原行
      url: https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/MANIFEST.md#L1423
    original_single_line:
      source: E
      lines:
      - 1356
      - 1356
      data: 旧证据单行实得为标题，正式短窗 0/8、图度量 0/6
      url: https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/evidence.md#L1356
    old_label_registration_line: 424
    corrected_fixed_uses:
    - source: E
      lines:
      - 1360
      - 1465
      data: 旧证据八窗、原引文及断言
      url: https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/evidence.md#L1360-L1465
    - source: E
      lines:
      - 1471
      - 1524
      data: 旧证据的两项 191 补正
      url: https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/evidence.md#L1471-L1524
    - source: E
      lines:
      - 1247
      - 1262
      data: 旧证据的事实图版本、大小与取数范围
      url: https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/evidence.md#L1247-L1262
    - source: E
      lines:
      - 1284
      - 1299
      data: 旧证据的 DOT 版本、大小与取数范围
      url: https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/evidence.md#L1284-L1299
  closure_condition: 具名独审须分别从新索引来源登记和正文逐走四组，只取各实际区间复得八案地址、七项补正、两路和两个对照、三组汇总、YAML 图、23/2/42、八窗、旧补正证据及两图版本和字节数；以两图原字节各复算 Git Blob、SHA-256 短 12、字节数。任一入口或分项不足时保持 OPEN。
R192_02:
  status: OPEN
  disposition: CORRECTED_AWAITING_INDEPENDENT_REVIEW
  closure_condition: 具名独审须从固定三件原字节及闭合分隔标记后至末行，以普通链接出现次数复得 83/67/160；保留旧报 83/67/159。按序复得 L1498 三个链接及中间 core L110–117 原字节，并对旧证据 L558–563 的来源键、区间、用途及 URL。任一计数或证据链不一致时保持 OPEN。
comment_sources:
  RELEASE:
    id: 7672895335
    url: https://github.com/08822407d/MyOS2/pull/17#issuecomment-7672895335
    created_at: '2026-12-13T13:11:51Z'
    updated_at: '2026-12-13T13:11:51Z'
    body_sha256_short12: fbfa9feb64e7
    body_bytes: 2257
    data: 192 采纳与 193 唯一发令
  NAV:
    id: 7672897656
    url: https://github.com/08822407d/MyOS2/pull/16#issuecomment-7672897656
    created_at: '2026-12-13T13:11:59Z'
    updated_at: '2026-12-13T13:11:59Z'
    body_sha256_short12: ad16dc5054ce
    body_bytes: 335
    data: 同轮主线导航
  OLD_AUTHOR:
    id: 7672302047
    url: https://github.com/08822407d/MyOS2/pull/17#issuecomment-7672302047
    created_at: '2026-12-13T12:36:25Z'
    updated_at: '2026-12-13T12:36:25Z'
    body_sha256_short12: a884efddb606
    body_bytes: 890
    data: 192 作者唯一交付回执
input_versions:
  I:
    path: "agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md"
    commit_short12: "6187c9b07a86"
    git_blob_short12: "3f9a4b965f09"
    sha256_short12: "225b855c0fbb"
    bytes: 57863
    source_identity_lines: [2, 4, 7, 8, 12, 13, 14]
    uses:
    - {"source": "I", "lines": [619, 634], "data": "263 六件与历史接续要求", "url": "https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md#L619-L634"}
    - {"source": "I", "lines": [561, 561], "data": "两处各走四组的正式判闭条件", "url": "https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md#L561"}
    - {"source": "I", "lines": [1, 70], "data": "263 署名、阶段、既有裁定与两项退回", "url": "https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md#L1-L70"}
    - {"source": "I", "lines": [638, 644], "data": "窗口停点、发表职责和阶段 2 约束", "url": "https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md#L638-L644"}
  K:
    path: "agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-13-ata-taskfile-address192-reviewed-ata-flush-capability193.md"
    commit_short12: "6187c9b07a86"
    git_blob_short12: "7e3707ad3b57"
    sha256_short12: "210a5f0eb6a1"
    bytes: 8424
    source_identity_lines: [2, 5, 8, 56, 57, 58, 59]
    uses:
    - {"source": "K", "lines": [79, 85], "data": "第 192 批裁定与第 193 批的检查点", "url": "https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-13-ata-taskfile-address192-reviewed-ata-flush-capability193.md#L79-L85"}
    - {"source": "K", "lines": [85, 100], "data": "上批真实回读和 2/5 停点", "url": "https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-13-ata-taskfile-address192-reviewed-ata-flush-capability193.md#L85-L100"}
  MD:
    path: "kernel-ata-flush-capability.md"
    version_scope: "SAME_BATCH_FROZEN_BYTES"
    git_blob_short12: "a50561fda741"
    sha256_short12: "66253acf8b05"
    bytes: 34137
    source_identity_lines: [2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17]
    uses:
    - {"source": "MD", "lines": [195, 206], "data": "十案配置与 helper 最终结果表", "url": "kernel-ata-flush-capability.md#L195-L206"}
    - {"source": "MD", "lines": [210, 214], "data": "三行八项合计", "url": "kernel-ata-flush-capability.md#L210-L214"}
  FY:
    path: "facts-and-boundaries.yaml"
    version_scope: "SAME_BATCH_FROZEN_BYTES"
    git_blob_short12: "435bfd9e7c58"
    sha256_short12: "9d5997176a29"
    bytes: 43818
    source_identity_lines: [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16]
    uses:
    - {"source": "FY", "lines": [300, 333], "data": "两路和最终明细入口", "url": "facts-and-boundaries.yaml#L300-L333"}
    - {"source": "FY", "lines": [360, 362], "data": "事实的三份八项合计", "url": "facts-and-boundaries.yaml#L360-L362"}
    - {"source": "FY", "lines": [467, 474], "data": "YAML 证据键", "url": "facts-and-boundaries.yaml#L467-L474"}
    - {"source": "FY", "lines": [481, 488], "data": "YAML 八节点", "url": "facts-and-boundaries.yaml#L481-L488"}
    - {"source": "FY", "lines": [490, 496], "data": "YAML 七条边", "url": "facts-and-boundaries.yaml#L490-L496"}
  DOT:
    path: "kernel-ata-flush-capability-paths.dot"
    version_scope: "SAME_BATCH_FROZEN_BYTES"
    git_blob_short12: "f9958b8068c4"
    sha256_short12: "081def53daa8"
    bytes: 10808
    source_identity_lines: [3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18]
    uses:
    - {"source": "DOT", "lines": [114, 120], "data": "配置图七条有向边", "url": "kernel-ata-flush-capability-paths.dot#L114-L120"}
    - {"source": "DOT", "lines": [94, 101], "data": "DOT 证据键", "url": "kernel-ata-flush-capability-paths.dot#L94-L101"}
    - {"source": "DOT", "lines": [104, 111], "data": "DOT 八节点", "url": "kernel-ata-flush-capability-paths.dot#L104-L111"}
    - {"source": "DOT", "lines": [114, 120], "data": "DOT 七条边", "url": "kernel-ata-flush-capability-paths.dot#L114-L120"}
  DF:
    path: "deferred-findings.yaml"
    version_scope: "SAME_BATCH_FROZEN_BYTES"
    git_blob_short12: "f88a0a4333ba"
    sha256_short12: "63c4238d7a8d"
    bytes: 82024
    source_identity_lines: [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16]
    uses:
    - {"source": "DF", "lines": [181, 188], "data": "延期件当前计数和分类入口", "url": "deferred-findings.yaml#L181-L188"}
    - {"source": "DF", "lines": [181, 188], "data": "本批冻结的历史计数", "url": "deferred-findings.yaml#L181-L188"}
  EV:
    path: "evidence.md"
    version_scope: "SAME_BATCH_FROZEN_BYTES"
    git_blob_short12: "11d6d23508ff"
    sha256_short12: "0d52cc4f12b6"
    bytes: 29230
    source_identity_lines: [2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17]
    uses:
    - {"source": "EV", "lines": [335, 426], "data": "八个定义体短窗与断言", "url": "evidence.md#L335-L426"}
    - {"source": "EV", "lines": [442, 473], "data": "重数记录、三目标、漏项取回及源码窗", "url": "evidence.md#L442-L473"}
    - {"source": "EV", "lines": [50, 122], "data": "证据头两图度量与取数范围", "url": "evidence.md#L50-L122"}
    - {"source": "EV", "lines": [435, 440], "data": "两图样例边全字段与有序证据键", "url": "evidence.md#L435-L440"}
  M:
    path: "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/MANIFEST.md"
    commit_short12: "5d728b2a17cd"
    git_blob_short12: "5df7b98e8c1b"
    sha256_short12: "7e82662d73d7"
    bytes: 59579
    source_identity_lines: [2, 4, 7, 8, 9, 12, 16]
    uses:
    - {"source": "M", "lines": [766, 771], "data": "192 索引的主表来源登记原行", "url": "https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/MANIFEST.md#L766-L771"}
    - {"source": "M", "lines": [1419, 1419], "data": "192 索引的主表正文原行", "url": "https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/MANIFEST.md#L1419"}
    - {"source": "M", "lines": [252, 257], "data": "192 索引的事实来源登记原行", "url": "https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/MANIFEST.md#L252-L257"}
    - {"source": "M", "lines": [1420, 1420], "data": "192 索引的事实正文原行", "url": "https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/MANIFEST.md#L1420"}
    - {"source": "M", "lines": [793, 798], "data": "192 索引的延期来源登记原行", "url": "https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/MANIFEST.md#L793-L798"}
    - {"source": "M", "lines": [1422, 1422], "data": "192 索引的延期正文原行", "url": "https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/MANIFEST.md#L1422"}
    - {"source": "M", "lines": [420, 425], "data": "192 索引的证据来源登记原行", "url": "https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/MANIFEST.md#L420-L425"}
    - {"source": "M", "lines": [1423, 1423], "data": "192 索引的证据正文原行", "url": "https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/MANIFEST.md#L1423"}
  T:
    path: "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/kernel-ata-taskfile-address.md"
    commit_short12: "5d728b2a17cd"
    git_blob_short12: "a55c1942af6d"
    sha256_short12: "992a0aa670fa"
    bytes: 32369
    source_identity_lines: [2, 4, 7, 8, 9, 12, 16]
    uses:
    - {"source": "T", "lines": [617, 617], "data": "旧主表单行实得为标题，八案地址 0/8", "url": "https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/kernel-ata-taskfile-address.md#L617"}
    - {"source": "T", "lines": [633, 642], "data": "旧主表八案两种地址、十进制和相等状态", "url": "https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/kernel-ata-taskfile-address.md#L633-L642"}
  Y:
    path: "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/facts-and-boundaries.yaml"
    commit_short12: "5d728b2a17cd"
    git_blob_short12: "80fd805da469"
    sha256_short12: "51c0c356e0ed"
    bytes: 87001
    source_identity_lines: [1, 3, 6, 7, 8, 11, 15]
    uses:
    - {"source": "Y", "lines": [992, 992], "data": "旧事实单行实得为仅 A01 原输入", "url": "https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/facts-and-boundaries.yaml#L992"}
    - {"source": "Y", "lines": [938, 944], "data": "旧事实七项用途补正", "url": "https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/facts-and-boundaries.yaml#L938-L944"}
    - {"source": "Y", "lines": [1000, 1008], "data": "旧事实八案源码路明细", "url": "https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/facts-and-boundaries.yaml#L1000-L1008"}
    - {"source": "Y", "lines": [1009, 1017], "data": "旧事实八案格式路明细", "url": "https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/facts-and-boundaries.yaml#L1009-L1017"}
    - {"source": "Y", "lines": [1033, 1034], "data": "旧事实两个对照", "url": "https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/facts-and-boundaries.yaml#L1033-L1034"}
    - {"source": "Y", "lines": [1028, 1030], "data": "旧事实源码路、格式路和最终的七项合计", "url": "https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/facts-and-boundaries.yaml#L1028-L1030"}
    - {"source": "Y", "lines": [1107, 1143], "data": "旧事实 YAML 图字段、节点和边", "url": "https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/facts-and-boundaries.yaml#L1107-L1143"}
    - {"source": "Y", "lines": [1107, 1143], "data": "旧 YAML 图节点、边和字段", "url": "https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/facts-and-boundaries.yaml#L1107-L1143"}
  D:
    path: "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/deferred-findings.yaml"
    commit_short12: "5d728b2a17cd"
    git_blob_short12: "58841c9fb573"
    sha256_short12: "b01ced01cebc"
    bytes: 156313
    source_identity_lines: [1, 3, 6, 7, 8, 11, 15]
    uses:
    - {"source": "D", "lines": [717, 717], "data": "旧延期单行实得为只给当时继承签闭 20", "url": "https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/deferred-findings.yaml#L717"}
    - {"source": "D", "lines": [719, 720], "data": "旧延期总签闭 23 和待独审 2", "url": "https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/deferred-findings.yaml#L719-L720"}
    - {"source": "D", "lines": [723, 723], "data": "旧延期总技术待证 42", "url": "https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/deferred-findings.yaml#L723"}
  E:
    path: "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/evidence.md"
    commit_short12: "5d728b2a17cd"
    git_blob_short12: "7c2c7fc9216d"
    sha256_short12: "f5d1535990e5"
    bytes: 80650
    source_identity_lines: [2, 4, 7, 8, 9, 12, 16]
    uses:
    - {"source": "E", "lines": [1356, 1356], "data": "旧证据单行实得为标题，正式短窗 0/8、图度量 0/6", "url": "https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/evidence.md#L1356"}
    - {"source": "E", "lines": [1360, 1465], "data": "旧证据八窗、原引文及断言", "url": "https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/evidence.md#L1360-L1465"}
    - {"source": "E", "lines": [1471, 1524], "data": "旧证据的两项 191 补正", "url": "https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/evidence.md#L1471-L1524"}
    - {"source": "E", "lines": [1247, 1262], "data": "旧证据的事实图版本、大小与取数范围", "url": "https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/evidence.md#L1247-L1262"}
    - {"source": "E", "lines": [1284, 1299], "data": "旧证据的 DOT 版本、大小与取数范围", "url": "https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/evidence.md#L1284-L1299"}
  G:
    path: "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/kernel-ata-taskfile-address-paths.dot"
    commit_short12: "5d728b2a17cd"
    git_blob_short12: "3276b5282aed"
    sha256_short12: "a96da15ae75c"
    bytes: 14168
    source_identity_lines: [3, 5, 8, 9, 10, 13, 17]
    uses:
    - {"source": "G", "lines": [203, 231], "data": "旧 DOT 节点和边原字节", "url": "https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/kernel-ata-taskfile-address-paths.dot#L203-L231"}
  R:
    path: "agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-TASKFILE-ADDRESS-192-review.md"
    commit_short12: "6187c9b07a86"
    git_blob_short12: "a2be7b9cf7eb"
    sha256_short12: "a64aa6298d20"
    bytes: 34246
    source_identity_lines: [2, 5, 54, 55, 57, 94, 95, 96, 99, 100]
    uses:
    - {"source": "R", "lines": [279, 281], "data": "原独审退回和判闭条件", "url": "https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-TASKFILE-ADDRESS-192-review.md#L279-L281"}
    - {"source": "R", "lines": [78, 86], "data": "X15 采纳段及独审原件摘要", "url": "https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-TASKFILE-ADDRESS-192-review.md#L78-L86"}
    - {"source": "R", "lines": [94, 101], "data": "署名", "url": "https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-TASKFILE-ADDRESS-192-review.md#L94-L101"}
    - {"source": "R", "lines": [174, 186], "data": "裁定", "url": "https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-TASKFILE-ADDRESS-192-review.md#L174-L186"}
    - {"source": "R", "lines": [240, 256], "data": "已签闭两项", "url": "https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-TASKFILE-ADDRESS-192-review.md#L240-L256"}
    - {"source": "R", "lines": [266, 277], "data": "R192-01 原退回", "url": "https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-TASKFILE-ADDRESS-192-review.md#L266-L277"}
    - {"source": "R", "lines": [279, 281], "data": "R192-02 原退回", "url": "https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-TASKFILE-ADDRESS-192-review.md#L279-L281"}
  I262:
    path: "agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md"
    commit_short12: "5390b44ae1b7"
    git_blob_short12: "c828c727f65f"
    sha256_short12: "0f6a45a30f5c"
    bytes: 50677
    source_identity_lines: [2, 4, 7, 8, 14]
    uses:
    - {"source": "I262", "lines": [261, 272], "data": "旧合同逐件来源、图和成品复核要求", "url": "https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L261-L272"}
  R191:
    path: "agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-MULTIPLE-COUNT-191-review.md"
    commit_short12: "5390b44ae1b7"
    git_blob_short12: "293a5dd82c8a"
    sha256_short12: "8dcfdb09a4ed"
    bytes: 34989
    source_identity_lines: [2, 5, 95, 96]
    uses:
    - {"source": "R191", "lines": [77, 89], "data": "191 原裁定与嵌入起点", "url": "https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-MULTIPLE-COUNT-191-review.md#L77-L89"}
  K191:
    path: "agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-13-ata-multiple-count191-reviewed-ata-taskfile-address192.md"
    commit_short12: "5390b44ae1b7"
    git_blob_short12: "4bc83b58b4be"
    sha256_short12: "7dd1510ca142"
    bytes: 8420
    source_identity_lines: [2, 5, 56, 59]
    uses:
    - {"source": "K191", "lines": [99, 101], "data": "上一轮五批第一个计数点", "url": "https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-13-ata-multiple-count191-reviewed-ata-taskfile-address192.md#L99-L101"}
  Ft:
    path: "mykernel/scripts/options_flags.cmake"
    commit_short12: "a039d9803ade"
    git_blob_short12: "6019436417ad"
    sha256_short12: "67d64e8ae02f"
    bytes: 2658
    source_identity_lines: [1, 2, 3]
    symbol: "CMAKE_C_FLAGS 配置位置"
    uses:
    - {"source": "Ft", "lines": [41, 41], "data": "time flags 原句", "url": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L41"}
  Pt:
    path: "mykernel/debug/panic.c"
    commit_short12: "a039d9803ade"
    git_blob_short12: "2e9d5b195559"
    sha256_short12: "08104a5fa836"
    bytes: 6472
    source_identity_lines: [1, 2, 3, 4, 5]
    symbol: "panic"
    uses:
    - {"source": "Pt", "lines": [79, 79], "data": "time panic 原句", "url": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/debug/panic.c#L79"}
  Fh:
    path: "mykernel/scripts/options_flags.cmake"
    commit_short12: "e8e60cd19540"
    git_blob_short12: "69f129d529fe"
    sha256_short12: "fb42dce04a4a"
    bytes: 2546
    source_identity_lines: [1, 2, 3]
    symbol: "CMAKE_C_FLAGS 配置位置"
    uses:
    - {"source": "Fh", "lines": [40, 40], "data": "历史 master flags 原句", "url": "https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/scripts/options_flags.cmake#L40"}
  Ph:
    path: "mykernel/debug/panic.c"
    commit_short12: "e8e60cd19540"
    git_blob_short12: "a66882bf491d"
    sha256_short12: "45f2862ffa29"
    bytes: 6476
    source_identity_lines: [1, 2, 3, 4, 5]
    symbol: "panic"
    uses:
    - {"source": "Ph", "lines": [79, 79], "data": "历史 master panic 原句", "url": "https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/debug/panic.c#L79"}
  Fd:
    path: "mykernel/scripts/options_flags.cmake"
    commit_short12: "265f8a5a04cd"
    git_blob_short12: "6019436417ad"
    sha256_short12: "67d64e8ae02f"
    bytes: 2658
    source_identity_lines: [1, 2, 3]
    symbol: "CMAKE_C_FLAGS 配置位置"
    uses:
    - {"source": "Fd", "lines": [41, 41], "data": "direct master flags 原句", "url": "https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/scripts/options_flags.cmake#L41"}
  Pd:
    path: "mykernel/debug/panic.c"
    commit_short12: "265f8a5a04cd"
    git_blob_short12: "2e9d5b195559"
    sha256_short12: "08104a5fa836"
    bytes: 6472
    source_identity_lines: [1, 2, 3, 4, 5]
    symbol: "panic"
    uses:
    - {"source": "Pd", "lines": [79, 79], "data": "direct master panic 原句", "url": "https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/debug/panic.c#L79"}
  Q3:
    path: "agent-workspace/tasks/00-gpt-task-protocol-v2.md"
    commit_short12: "5390b44ae1b7"
    git_blob_short12: "ebb0e304cf48"
    sha256_short12: "3a38f239f4a8"
    bytes: 10239
    source_identity_lines: [1, 5, 7]
    uses:
    - {"source": "Q3", "lines": [77, 89], "data": "协议本地 P9 门项", "url": "https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L77-L89"}
    - {"source": "Q3", "lines": [22, 32], "data": "正式定义体短窗规则", "url": "https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L22-L32"}
    - {"source": "Q3", "lines": [55, 65], "data": "P6 三项计数规则", "url": "https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L55-L65"}
    - {"source": "Q3", "lines": [1, 117], "data": "MyOS2 第 4 项规范的规定接收范围", "url": "https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L1-L117"}
  Q0:
    path: "agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md"
    commit_short12: "5390b44ae1b7"
    git_blob_short12: "ddc6117ded77"
    sha256_short12: "199d80aca4e3"
    bytes: 90690
    source_identity_lines: [2, 6, 7]
    uses:
    - {"source": "Q0", "lines": [600, 610], "data": "工作令第 31 条", "url": "https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L600-L610"}
    - {"source": "Q0", "lines": [1, 610], "data": "MyOS2 第 1 项规范的规定接收范围", "url": "https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L1-L610"}
  Q2:
    path: "agent-workspace/conventions.md"
    commit_short12: "5390b44ae1b7"
    git_blob_short12: "ca21465d1319"
    sha256_short12: "78cf52c177ed"
    bytes: 6041
    source_identity_lines: [1, 16, 17]
    uses:
    - {"source": "Q2", "lines": [6, 6], "data": "公约启动原句", "url": "https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/conventions.md#L6"}
    - {"source": "Q2", "lines": [1, 63], "data": "MyOS2 第 3 项规范的规定接收范围", "url": "https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/conventions.md#L1-L63"}
  Q1:
    path: "agent-workspace/README.md"
    commit_short12: "5390b44ae1b7"
    git_blob_short12: "1deef3891013"
    sha256_short12: "3eacc59b473a"
    bytes: 4893
    source_identity_lines: [1]
    uses:
    - {"source": "Q1", "lines": [1, 52], "data": "MyOS2 第 2 项规范的规定接收范围", "url": "https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/README.md#L1-L52"}
  Q4:
    path: "agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md"
    commit_short12: "5390b44ae1b7"
    git_blob_short12: "4d22d565ab9e"
    sha256_short12: "87611ad53e68"
    bytes: 9294
    source_identity_lines: [2, 6, 7]
    uses:
    - {"source": "Q4", "lines": [1, 108], "data": "MyOS2 第 5 项规范的规定接收范围", "url": "https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md#L1-L108"}
  Q5:
    path: "agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md"
    commit_short12: "5390b44ae1b7"
    git_blob_short12: "a0156f00594d"
    sha256_short12: "9fbdaf9a174b"
    bytes: 3542
    source_identity_lines: [2, 6, 7]
    uses:
    - {"source": "Q5", "lines": [1, 41], "data": "MyOS2 第 6 项规范的规定接收范围", "url": "https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md#L1-L41"}
  Q6:
    path: "agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md"
    commit_short12: "5390b44ae1b7"
    git_blob_short12: "9a8b0d039cef"
    sha256_short12: "3c4665950f27"
    bytes: 3392
    source_identity_lines: [2, 6, 7]
    uses:
    - {"source": "Q6", "lines": [1, 45], "data": "MyOS2 第 7 项规范的规定接收范围", "url": "https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md#L1-L45"}
  Q7:
    path: "agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md"
    commit_short12: "5390b44ae1b7"
    git_blob_short12: "2dd70d822b3b"
    sha256_short12: "a60f26834a71"
    bytes: 6281
    source_identity_lines: [2, 8, 10]
    uses:
    - {"source": "Q7", "lines": [1, 79], "data": "MyOS2 第 8 项规范的规定接收范围", "url": "https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md#L1-L79"}
  Q8:
    path: "agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md"
    commit_short12: "5390b44ae1b7"
    git_blob_short12: "3b92828411e5"
    sha256_short12: "4170527390d2"
    bytes: 6476
    source_identity_lines: [2, 6, 7]
    uses:
    - {"source": "Q8", "lines": [1, 68], "data": "MyOS2 第 9 项规范的规定接收范围", "url": "https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md#L1-L68"}
  Q9:
    path: "agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md"
    commit_short12: "5390b44ae1b7"
    git_blob_short12: "ae8f04daa248"
    sha256_short12: "e2f8e1ad062d"
    bytes: 4821
    source_identity_lines: [2, 6, 7]
    uses:
    - {"source": "Q9", "lines": [1, 58], "data": "MyOS2 第 10 项规范的规定接收范围", "url": "https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md#L1-L58"}
  Q10:
    path: "agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md"
    commit_short12: "5390b44ae1b7"
    git_blob_short12: "c84b0e04c524"
    sha256_short12: "256e51a561a5"
    bytes: 5479
    source_identity_lines: [2, 6, 7]
    uses:
    - {"source": "Q10", "lines": [1, 65], "data": "MyOS2 第 11 项规范的规定接收范围", "url": "https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md#L1-L65"}
  Q11:
    path: "agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md"
    commit_short12: "5390b44ae1b7"
    git_blob_short12: "a66d24912f6f"
    sha256_short12: "94610f2cbccc"
    bytes: 7060
    source_identity_lines: [2, 6, 7]
    uses:
    - {"source": "Q11", "lines": [1, 68], "data": "MyOS2 第 12 项规范的规定接收范围", "url": "https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md#L1-L68"}
  Q12:
    path: "agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md"
    commit_short12: "5390b44ae1b7"
    git_blob_short12: "9ad1f8667620"
    sha256_short12: "b48ecd092860"
    bytes: 15159
    source_identity_lines: [2, 7, 8]
    uses:
    - {"source": "Q12", "lines": [1, 140], "data": "MyOS2 第 13 项规范的规定接收范围", "url": "https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md#L1-L140"}
  Q13:
    path: "agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md"
    commit_short12: "5390b44ae1b7"
    git_blob_short12: "5f2b12f75534"
    sha256_short12: "078c013e797e"
    bytes: 4714
    source_identity_lines: [2, 6, 7]
    uses:
    - {"source": "Q13", "lines": [1, 59], "data": "MyOS2 第 14 项规范的规定接收范围", "url": "https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md#L1-L59"}
  Q14:
    path: "agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md"
    commit_short12: "5390b44ae1b7"
    git_blob_short12: "56dddd4d796d"
    sha256_short12: "15df133f06ce"
    bytes: 10466
    source_identity_lines: [2, 8, 9]
    uses:
    - {"source": "Q14", "lines": [1, 67], "data": "MyOS2 第 15 项规范的规定接收范围", "url": "https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md#L1-L67"}
  Q15:
    path: "agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md"
    commit_short12: "5390b44ae1b7"
    git_blob_short12: "968a986742bb"
    sha256_short12: "5663f6a293fe"
    bytes: 14981
    source_identity_lines: [2, 8, 9]
    uses:
    - {"source": "Q15", "lines": [1, 122], "data": "MyOS2 第 16 项规范的规定接收范围", "url": "https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md#L1-L122"}
---

# 第 193 批交付索引

ATA 刷新能力六件已冻结。十组题给值的两路明细与合计相合，五组在驱动配置返回处置扩展刷新位。R192-01 与 R192-02 均已补，状态为 `OPEN`，等待具名独审。完整本地 P9 与项目运行记为 `NOT_RUN`。[263 六件与历史接续要求](https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md#L619-L634) · [第 192 批裁定与第 193 批的检查点](https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-13-ata-taskfile-address192-reviewed-ata-flush-capability193.md#L79-L85)

## 成品与消费入口

| 成品 | 消费入口 | 字节 | Git Blob 短 12 | SHA-256 短 12 |
| --- | --- | ---: | --- | --- |
| `MANIFEST.md` | 本页 | 本件 | 本件 | 本件 |
| `kernel-ata-flush-capability.md` | [十案配置与 helper 最终结果表](kernel-ata-flush-capability.md#L195-L206) | 34137 | `a50561fda741` | `66253acf8b05` |
| `facts-and-boundaries.yaml` | [两路和最终明细入口](facts-and-boundaries.yaml#L300-L333) | 43818 | `435bfd9e7c58` | `9d5997176a29` |
| `kernel-ata-flush-capability-paths.dot` | [配置图七条有向边](kernel-ata-flush-capability-paths.dot#L114-L120) | 10808 | `f9958b8068c4` | `081def53daa8` |
| `deferred-findings.yaml` | [延期件当前计数和分类入口](deferred-findings.yaml#L181-L188) | 82024 | `f88a0a4333ba` | `63c4238d7a8d` |
| `evidence.md` | [八个定义体短窗与断言](evidence.md#L335-L426) | 29230 | `11d6d23508ff` | `0d52cc4f12b6` |

两路合计和最终重数 [三行八项合计](kernel-ata-flush-capability.md#L210-L214) · [事实的三份八项合计](facts-and-boundaries.yaml#L360-L362)

## R192-01　四组取数补正

| 旧索引项 | 两个原入口及单行实得 | 从新索引直接取数 |
| --- | --- | --- |
| 主表 | [192 索引的主表来源登记原行](https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/MANIFEST.md#L766-L771) · [192 索引的主表正文原行](https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/MANIFEST.md#L1419) · [旧主表单行实得为标题，八案地址 0/8](https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/kernel-ata-taskfile-address.md#L617) | [旧主表八案两种地址、十进制和相等状态](https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/kernel-ata-taskfile-address.md#L633-L642) |
| 事实 | [192 索引的事实来源登记原行](https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/MANIFEST.md#L252-L257) · [192 索引的事实正文原行](https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/MANIFEST.md#L1420) · [旧事实单行实得为仅 A01 原输入](https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/facts-and-boundaries.yaml#L992) | [旧事实七项用途补正](https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/facts-and-boundaries.yaml#L938-L944) · [旧事实八案源码路明细](https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/facts-and-boundaries.yaml#L1000-L1008) · [旧事实八案格式路明细](https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/facts-and-boundaries.yaml#L1009-L1017) · [旧事实两个对照](https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/facts-and-boundaries.yaml#L1033-L1034) · [旧事实源码路、格式路和最终的七项合计](https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/facts-and-boundaries.yaml#L1028-L1030) · [旧事实 YAML 图字段、节点和边](https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/facts-and-boundaries.yaml#L1107-L1143) |
| 延期 | [192 索引的延期来源登记原行](https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/MANIFEST.md#L793-L798) · [192 索引的延期正文原行](https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/MANIFEST.md#L1422) · [旧延期单行实得为只给当时继承签闭 20](https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/deferred-findings.yaml#L717) | [旧延期总签闭 23 和待独审 2](https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/deferred-findings.yaml#L719-L720) · [旧延期总技术待证 42](https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/deferred-findings.yaml#L723) |
| 证据 | [192 索引的证据来源登记原行](https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/MANIFEST.md#L420-L425) · [192 索引的证据正文原行](https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/MANIFEST.md#L1423) · [旧证据单行实得为标题，正式短窗 0/8、图度量 0/6](https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/evidence.md#L1356) | [旧证据八窗、原引文及断言](https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/evidence.md#L1360-L1465) · [旧证据的两项 191 补正](https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/evidence.md#L1471-L1524) · [旧证据的事实图版本、大小与取数范围](https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/evidence.md#L1247-L1262) · [旧证据的 DOT 版本、大小与取数范围](https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/evidence.md#L1284-L1299) |

两个入口依所列固定范围均可复得八案、七项、两路及对照、三份汇总、YAML 图、旧账 23/2/42、正式窗八条以及两项旧补正。图的 Git Blob／SHA-256 短 12／字节数由成品原字节复算，192 事实图 `80fd805da469 / 51c0c356e0ed / 87001`，DOT `3276b5282aed / a96da15ae75c / 14168`。[旧 YAML 图节点、边和字段](https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/facts-and-boundaries.yaml#L1107-L1143) · [旧 DOT 节点和边原字节](https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/kernel-ata-taskfile-address-paths.dot#L203-L231) · [两处各走四组的正式判闭条件](https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md#L561)

## R192-02　正文重数与三目标

固定三件的正文复得 83、67、160，原自检保留 83、67、159。旧证据 L1498 同行三个链接，中间一个指向固定 core L110–117。[重数记录、三目标、漏项取回及源码窗](evidence.md#L442-L473) · [原独审退回和判闭条件](https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-TASKFILE-ADDRESS-192-review.md#L279-L281)

## 本批两图的版本、字段和样例

[证据头两图度量与取数范围](evidence.md#L50-L122) · [两图样例边全字段与有序证据键](evidence.md#L435-L440)

- YAML　[YAML 证据键](facts-and-boundaries.yaml#L467-L474) · [YAML 八节点](facts-and-boundaries.yaml#L481-L488) · [YAML 七条边](facts-and-boundaries.yaml#L490-L496)

- DOT　[DOT 证据键](kernel-ata-flush-capability-paths.dot#L94-L101) · [DOT 八节点](kernel-ata-flush-capability-paths.dot#L104-L111) · [DOT 七条边](kernel-ata-flush-capability-paths.dot#L114-L120)

## 正式输入及首次 G00

首次 G00 为 2026-12-13T21:13:31+08:00。四条完整 ref 与对应提交对象逐一相合，公开短 12 为 lead `6187c9b07a86`、exec `5d728b2a17cd`、time `a039d9803ade`、direct master `265f8a5a04cd`。执行父有 2,482 个非树条目，目标目录为空，X15 的发布锁空闲。PR16 Open/Ready，PR17 Open/Draft，顶评／评审／行评分别为 30/1/0 与 387/30/0，三种讨论各取至空页。193 发令唯一，本文作者交付标记在 G00 为零。[192 采纳与 193 唯一发令](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7672895335) · [同轮主线导航](https://github.com/08822407d/MyOS2/pull/16#issuecomment-7672897656) · [192 作者唯一交付回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7672302047)

实际同提交的三件和固定 192 六件均与 GitHub 固定 Contents 原字节一致。192 独审原件 29942 字节，SHA-256 短 12 `4c038717dc43`，从发表件物理 L88 起逐字嵌入。原行与发表行的转换为加 87。[263 署名、阶段、既有裁定与两项退回](https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md#L1-L70) · [X15 采纳段及独审原件摘要](https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-TASKFILE-ADDRESS-192-review.md#L78-L86) · [上批真实回读和 2/5 停点](https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-13-ata-taskfile-address192-reviewed-ata-flush-capability193.md#L85-L100)

- 原件 L7–14 对应发表 L94–101，段落 SHA-256 短 12 `901d69c124a0`。[署名](https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-TASKFILE-ADDRESS-192-review.md#L94-L101)

- 原件 L87–99 对应发表 L174–186，段落 SHA-256 短 12 `ad662b815188`。[裁定](https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-TASKFILE-ADDRESS-192-review.md#L174-L186)

- 原件 L153–169 对应发表 L240–256，段落 SHA-256 短 12 `5986629c24ca`。[已签闭两项](https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-TASKFILE-ADDRESS-192-review.md#L240-L256)

- 原件 L179–190 对应发表 L266–277，段落 SHA-256 短 12 `ecccce5c95b0`。[R192-01 原退回](https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-TASKFILE-ADDRESS-192-review.md#L266-L277)

- 原件 L192–194 对应发表 L279–281，段落 SHA-256 短 12 `3a4fa02dcf83`。[R192-02 原退回](https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-TASKFILE-ADDRESS-192-review.md#L279-L281)

历史承接可从 262、191 裁定和该轮检查点回到原身份与原进度。192 作者冻结时的 R191 两项经独审签闭后计入本批 25 笔历史文档签闭。两个新补正各自待具名独审。技术待证 42 笔原 ID 加 U193-01 共 43 笔。[旧合同逐件来源、图和成品复核要求](https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L261-L272) · [191 原裁定与嵌入起点](https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-MULTIPLE-COUNT-191-review.md#L77-L89) · [上一轮五批第一个计数点](https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-13-ata-multiple-count191-reviewed-ata-taskfile-address192.md#L99-L101) · [本批冻结的历史计数](deferred-findings.yaml#L181-L188)

## 分支金丝雀与工作令

时间分支与历史 source-master 两个原句在各自分支各命中一次，在配对侧均零次。direct master 的两份 Blob 与 time 逐字节相同，实时 P9.7 排他条件未成立。四个分支的身份来自完整 ref 和相应提交对象。[time flags 原句](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L41) · [time panic 原句](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/debug/panic.c#L79) · [历史 master flags 原句](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/scripts/options_flags.cmake#L40) · [历史 master panic 原句](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/debug/panic.c#L79) · [direct master flags 原句](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/scripts/options_flags.cmake#L41) · [direct master panic 原句](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/debug/panic.c#L79) · [协议本地 P9 门项](https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L77-L89)

本人按工作令第 31 条读取现行 16 项 MyOS2 规范、MyOS2 采用的 MA 共用 1.1-r10.359 的 15 条全文及接收配套，另读 Mnemosyne 指定的接收、交接及命名范围。八个正式短窗在证据件，作者计数为 8/8/0。[工作令第 31 条](https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L600-L610) · [公约启动原句](https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/conventions.md#L6) · [正式定义体短窗规则](https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L22-L32) · [P6 三项计数规则](https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L55-L65) · [窗口停点、发表职责和阶段 2 约束](https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md#L638-L644)
