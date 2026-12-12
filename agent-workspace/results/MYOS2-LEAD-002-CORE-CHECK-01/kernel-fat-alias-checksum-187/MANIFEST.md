---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-FAT-ALIAS-CHECKSUM-187
record_type: frozen_author_manifest
evidence_class: 固定源码、已发表原字节、题给普通值和成品读回
produced_by: gpt-6.2-sol
model_per_owner: gpt-6.2-sol / max
authored_by: MYOS2-LEAD-002-CODEX-EXEC-47
author_task_id: 01a269ce-f2df-7c91-9468-50acad4075a6
client_model: gpt-6.2-sol
client_reasoning_effort: max
backend_attestation: UNATTESTED
publication_assignment: MYOS2-A-X14
publication_status_at_freeze: PENDING
publication_exec_commit: PENDING_AT_FREEZE
author_G04: PENDING_POST_PUBLICATION
mainline_acceptance: PENDING
date: '2026-12-12'
date_timezone: Asia/Shanghai
phase: 2
base_snapshot: time（分支名）
source_pin_short12: a039d9803ade
release_lead_short12: 0887d2907f15
exec_parent_short12: a920ec4d1014
status: final
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/256-kernel-bitmap-complement-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/kernel-bitmap-complement.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/kernel-errno-name-lookup.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/kernel-fat-alias-checksum.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/kernel-fat-alias-checksum-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/MANIFEST.md
- agent-workspace/lead/MYOS2-LEAD-002/257-kernel-fat-alias-checksum-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BITMAP-COMPLEMENT-186-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-12-bitmap186-reviewed-fat-alias187.md
- agent-workspace/lead/MYOS2-LEAD-002/86-user-fat-directory-mutation-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-fat-directory-mutation-57/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-fat-directory-mutation-57/fat-directory-mutation.md
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
- agent-workspace/conventions.md
- agent-workspace/tasks/00-gpt-task-protocol-v2.md
- agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
input_identities:
  I256:
    path: agent-workspace/lead/MYOS2-LEAD-002/256-kernel-bitmap-complement-contract.md
    commit_short12: 8a9405be31cf
    blob_short12: 790d14586500
    sha256_short12: 26d0f35d4d14
    bytes: 40909
    identity:
    - line: 4
      text: 'followup_id: CORE-KERNEL-BITMAP-COMPLEMENT-186'
    use: 三条旧导航关系的原合同
    use_lines:
    - - 261
      - 263
  Main186:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/kernel-bitmap-complement.md
    commit_short12: a920ec4d1014
    blob_short12: 1b9eac4cf2ee
    sha256_short12: be7bb96aa731
    bytes: 28356
    identity:
    - line: 4
      text: 'followup_id: CORE-KERNEL-BITMAP-COMPLEMENT-186'
    use: 核旧登记遗漏和三条原导航的实际覆盖
    use_lines:
    - - 651
      - 660
    - - 661
      - 712
  E185:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/evidence.md
    commit_short12: 3e453ef865ee
    blob_short12: c0ff9ca7c722
    sha256_short12: f7e03abc5ef4
    bytes: 34307
    identity:
    - line: 4
      text: 'followup_id: CORE-KERNEL-ERRNO-NAME-LOOKUP-185'
    use: 第一条消费端以及第三条输入端的锚点和上下文
    use_lines:
    - - 704
      - 714
    - - 718
      - 746
    - - 747
      - 756
    - - 777
      - 862
    - - 864
      - 951
  B185:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/kernel-errno-name-lookup.md
    commit_short12: 3e453ef865ee
    blob_short12: 342949f418a7
    sha256_short12: 2a922aecd6c1
    bytes: 23917
    identity:
    - line: 4
      text: 'followup_id: CORE-KERNEL-ERRNO-NAME-LOOKUP-185'
    use: 第一、二条输入端的锚点及各原取数段
    use_lines:
    - - 508
      - 514
    - - 516
      - 531
    - - 539
      - 544
    - - 550
      - 566
  D185:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/deferred-findings.yaml
    commit_short12: 3e453ef865ee
    blob_short12: b0868cf01fcd
    sha256_short12: ac18921c7d91
    bytes: 62106
    identity:
    - line: 3
      text: 'followup_id: CORE-KERNEL-ERRNO-NAME-LOOKUP-185'
    use: 第二、三条的消费端锚点及自检上下文
    use_lines:
    - - 656
      - 660
    - - 748
      - 750
  Main187:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/kernel-fat-alias-checksum.md
    version: FROZEN_AUTHOR_BYTES_BEFORE_PUBLICATION
    blob_short12: fabccb98618e
    sha256_short12: 89134dc7deba
    bytes: 17955
    identity:
    - line: 4
      text: 'followup_id: CORE-KERNEL-FAT-ALIAS-CHECKSUM-187'
    use: C01–C07；汇总；历史三条导航
    use_lines:
    - - 316
      - 322
    - - 332
      - 332
    - - 340
      - 342
    uses_by_purpose:
      C01–C07:
      - 316
      - 322
      汇总:
      - 332
      - 332
      历史三条导航:
      - 340
      - 342
    navigation_rows:
      R185-01.1: 340
      R185-01.2: 341
      R185-01.3: 342
  Facts187:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/facts-and-boundaries.yaml
    version: FROZEN_AUTHOR_BYTES_BEFORE_PUBLICATION
    blob_short12: 9b85d338e083
    sha256_short12: 0f882f9f65e0
    bytes: 36774
    identity:
    - line: 3
      text: 'followup_id: CORE-KERNEL-FAT-ALIAS-CHECKSUM-187'
    use: 七案明细、汇总、成对比较与 YAML 图
    use_lines:
    - - 195
      - 715
    - - 717
      - 728
    - - 730
      - 746
    - - 749
      - 772
    - - 774
      - 1534
  Dot187:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/kernel-fat-alias-checksum-paths.dot
    version: FROZEN_AUTHOR_BYTES_BEFORE_PUBLICATION
    blob_short12: cfd28cf2a2b0
    sha256_short12: a4f5272db77a
    bytes: 18659
    identity:
    - line: 3
      text: 'followup_id: CORE-KERNEL-FAT-ALIAS-CHECKSUM-187'
    use: DOT 节点及逐边字段
    use_lines:
    - - 177
      - 184
    - - 185
      - 209
  Evidence187:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/evidence.md
    version: FROZEN_AUTHOR_BYTES_BEFORE_PUBLICATION
    blob_short12: '556269272049'
    sha256_short12: 9761ef1c8fd2
    bytes: 21226
    identity:
    - line: 4
      text: 'followup_id: CORE-KERNEL-FAT-ALIAS-CHECKSUM-187'
    use: R186-01、187 取数入口与八个引文
    use_lines:
    - - 299
      - 330
    - - 331
      - 570
    - - 571
      - 656
  Deferred187:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/deferred-findings.yaml
    version: FROZEN_AUTHOR_BYTES_BEFORE_PUBLICATION
    blob_short12: 9e1ff679245e
    sha256_short12: ccc0bdf06a36
    bytes: 43125
    identity:
    - line: 3
      text: 'followup_id: CORE-KERNEL-FAT-ALIAS-CHECKSUM-187'
    use: 两项分别 OPEN、继承签署与技术待证
    use_lines:
    - - 280
      - 940
  Index186:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/MANIFEST.md
    commit_short12: a920ec4d1014
    blob_short12: 13be9e09474a
    sha256_short12: af5f407c480c
    bytes: 24623
    identity:
    - line: 4
      text: 'followup_id: CORE-KERNEL-BITMAP-COMPLEMENT-186'
    use: 旧索引 M186 的四段与旧用途
    use_lines:
    - - 438
      - 458
    - - 731
      - 742
  I257:
    path: agent-workspace/lead/MYOS2-LEAD-002/257-kernel-fat-alias-checksum-contract.md
    commit_short12: 0887d2907f15
    blob_short12: bac242a091f9
    sha256_short12: 9dac460c2c29
    bytes: 43920
    identity:
    - line: 4
      text: 'followup_id: CORE-KERNEL-FAT-ALIAS-CHECKSUM-187'
    use: 本批正文、历史补正、证据和冻结规则
    use_lines:
    - - 217
      - 324
  A186:
    path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BITMAP-COMPLEMENT-186-review.md
    commit_short12: 0887d2907f15
    blob_short12: 2da8cfcd5815
    sha256_short12: 5d121d16803e
    bytes: 36684
    identity:
    - line: 29
      text: 'followup_id: CORE-KERNEL-BITMAP-COMPLEMENT-186'
    - line: 91
      text: 'followup_id: CORE-KERNEL-BITMAP-COMPLEMENT-186'
    - line: 101
      text: 'authored_by: MYOS2-LEAD-002-CODEX-REVIEW-186'
    use: 旧裁定、签署和两项开放原行
    use_lines:
    - - 60
      - 91
    - - 209
      - 251
    - - 308
      - 324
  C186:
    path: agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-12-bitmap186-reviewed-fat-alias187.md
    commit_short12: 0887d2907f15
    blob_short12: f4f31381c8c5
    sha256_short12: 0bd07250b50e
    bytes: 7467
    identity:
    - line: 31
      text: 'followup_id: CORE-KERNEL-BITMAP-COMPLEMENT-186'
    - line: 76
      text: 'next_batch: 187'
    use: 固定发令与旧阶段检查点
    use_lines:
    - - 61
      - 111
  I57:
    path: agent-workspace/lead/MYOS2-LEAD-002/86-user-fat-directory-mutation-contract.md
    commit_short12: 8a9405be31cf
    blob_short12: 0908e699b1da
    sha256_short12: decc26df73ff
    bytes: 14373
    identity:
    - line: 7
      text: 'followup_id: CORE-USER-FAT-DIRECTORY-MUTATION-57'
    use: 此前工作范围
    use_lines:
    - - 45
      - 52
    - - 77
      - 84
  E57:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-fat-directory-mutation-57/evidence.md
    commit_short12: a920ec4d1014
    blob_short12: c99c08ce5a1d
    sha256_short12: 3bbd717dbef7
    bytes: 20661
    identity:
    - line: 3
      text: 'followup_id: CORE-USER-FAT-DIRECTORY-MUTATION-57'
    use: 检索命中的校验调用
    use_lines:
    - - 137
      - 146
  B57:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-fat-directory-mutation-57/fat-directory-mutation.md
    commit_short12: a920ec4d1014
    blob_short12: 7d9998ff60ca
    sha256_short12: f86aa9e841a9
    bytes: 17243
    identity:
    - line: 3
      text: 'followup_id: CORE-USER-FAT-DIRECTORY-MUTATION-57'
    use: 检索命中的维护主件行
    use_lines:
    - - 35
      - 41
  F:
    path: mykernel/scripts/options_flags.cmake
    commit_short12: a039d9803ade
    blob_short12: 6019436417ad
    sha256_short12: 67d64e8ae02f
    bytes: 2658
    identity:
    - line: 41
      text: -m64 -mcmodel=kernel -fno-pie -fno-pic \
    use: time 候选配置与历史金丝雀
    use_lines:
    - - 16
      - 42
  P:
    path: mykernel/debug/panic.c
    commit_short12: a039d9803ade
    blob_short12: 2e9d5b195559
    sha256_short12: 08104a5fa836
    bytes: 6472
    identity:
    - line: 79
      text: this_cpu = smp_processor_id();
    use: time panic 金丝雀
    use_lines:
    - - 72
      - 81
  OldF:
    path: mykernel/scripts/options_flags.cmake
    commit_short12: e8e60cd19540
    blob_short12: 69f129d529fe
    sha256_short12: fb42dce04a4a
    bytes: 2546
    identity:
    - line: 40
      text: -m64 -mcmodel=large -fPIE \
    use: 固定旧 master flags 金丝雀
    use_lines:
    - - 40
      - 40
  OldP:
    path: mykernel/debug/panic.c
    commit_short12: e8e60cd19540
    blob_short12: a66882bf491d
    sha256_short12: 45f2862ffa29
    bytes: 6476
    identity:
    - line: 79
      text: this_cpu = raw_smp_processor_id();
    use: 固定旧 master panic 金丝雀
    use_lines:
    - - 79
      - 79
  DirectF:
    path: mykernel/scripts/options_flags.cmake
    commit_short12: 265f8a5a04cd
    blob_short12: 6019436417ad
    sha256_short12: 67d64e8ae02f
    bytes: 2658
    identity:
    - line: 41
      text: -m64 -mcmodel=kernel -fno-pie -fno-pic \
    use: 实际 master flags 与 time 同字节
    use_lines:
    - - 41
      - 41
  DirectP:
    path: mykernel/debug/panic.c
    commit_short12: 265f8a5a04cd
    blob_short12: 2e9d5b195559
    sha256_short12: 08104a5fa836
    bytes: 6472
    identity:
    - line: 79
      text: this_cpu = smp_processor_id();
    use: 实际 master panic 与 time 同字节
    use_lines:
    - - 79
      - 79
  Conventions:
    path: agent-workspace/conventions.md
    commit_short12: 0887d2907f15
    blob_short12: ca21465d1319
    sha256_short12: 78cf52c177ed
    bytes: 6041
    identity:
    - line: 1
      text: '# 写入公约与共享词汇表（每个 agent 会话开工前必读，违反=产出作废）'
    use: 开工自检整句
    use_lines:
    - - 6
      - 6
  Protocol:
    path: agent-workspace/tasks/00-gpt-task-protocol-v2.md
    commit_short12: 0887d2907f15
    blob_short12: ebb0e304cf48
    sha256_short12: 3a38f239f4a8
    bytes: 10239
    identity:
    - line: 4
      text: 'record_type: gpt_task_protocol'
    use: 作者 P1–P13 应用
    use_lines:
    - - 16
      - 117
  WorkOrder:
    path: agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
    commit_short12: 0887d2907f15
    blob_short12: ddc6117ded77
    sha256_short12: 199d80aca4e3
    bytes: 90690
    identity:
    - line: 2
      text: 'task_id: MYOS2-LEAD-002'
    use: 第31条后台作者和范围
    use_lines:
    - - 598
      - 610
open_questions:
- R186-01 与 R186-02 已补入规定位置，各自 OPEN，待独立审阅判闭。
- 活动翻译、位宽和实际链接产物，以及运行别名、槽内存字节和盘面观察待证。
read_channel: mixed
read_channel_detail: 固定 Git 原物与已发表对象归档，四引用和两 PR 的首次 G00 实际回读。
personal_guidance:
  personal_inputs: 28
  project_documents: 16
  work_order_read_through: 610
  MA: 1.1-r10.359 01–14、16 全文与接收配套
  Mne: 接收、交接与命名的任务局部部分
  receipt_sha256_short12: bb5b6015e615
actual_release:
  objects:
    I257:
      blob_short12: bac242a091f9
      sha256_short12: 9dac460c2c29
      bytes: 43920
      commit_short12: 0887d2907f15
    A186:
      blob_short12: 2da8cfcd5815
      sha256_short12: 5d121d16803e
      bytes: 36684
      commit_short12: 0887d2907f15
    C186:
      blob_short12: f4f31381c8c5
      sha256_short12: 0bd07250b50e
      bytes: 7467
      commit_short12: 0887d2907f15
  review_original_lines:
  - 88
  - 326
  review_original_sha256_short12: c561cf431e62
  adoption_line: 80
branch_canary_quotes:
  time:
  - path: mykernel/scripts/options_flags.cmake
    commit_short12: a039d9803ade
    physical_line: 41
    line_bytes_sha256_short12: cbbe2a0a6613
    blob_short12: 6019436417ad
    quote: "\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\"
  - path: mykernel/debug/panic.c
    commit_short12: a039d9803ade
    physical_line: 79
    line_bytes_sha256_short12: fbc05cdd7f27
    blob_short12: 2e9d5b195559
    quote: "\tthis_cpu = smp_processor_id();"
  historical_source_master:
  - path: mykernel/scripts/options_flags.cmake
    commit_short12: e8e60cd19540
    physical_line: 40
    line_bytes_sha256_short12: c507a180ec1d
    blob_short12: 69f129d529fe
    quote: "\t-m64 -mcmodel=large -fPIE \\"
  - path: mykernel/debug/panic.c
    commit_short12: e8e60cd19540
    physical_line: 79
    line_bytes_sha256_short12: 274d8814828a
    blob_short12: a66882bf491d
    quote: "\tthis_cpu = raw_smp_processor_id();"
  direct_master:
  - path: mykernel/scripts/options_flags.cmake
    commit_short12: 265f8a5a04cd
    physical_line: 41
    line_bytes_sha256_short12: cbbe2a0a6613
    blob_short12: 6019436417ad
    quote: "\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\"
  - path: mykernel/debug/panic.c
    commit_short12: 265f8a5a04cd
    physical_line: 79
    line_bytes_sha256_short12: fbc05cdd7f27
    blob_short12: 2e9d5b195559
    quote: "\tthis_cpu = smp_processor_id();"
branch_canary_checks:
  per_file_count_order:
  - time_on_time
  - time_on_old
  - old_on_old
  - old_on_time
  - time_on_direct
  - old_on_direct
  matches:
  - - 1
    - 0
    - 1
    - 0
    - 1
    - 0
  - - 1
    - 0
    - 1
    - 0
    - 1
    - 0
  master_tree_short12: 6573fbc8756d
  parent_order:
  - e8e60cd19540
  - a039d9803ade
  old_workspace_entries: 149
  time_other_entries: 1107
  live_text_exclusivity: NOT_APPLICABLE_SAME_BLOBS
  live_identity: FULL_REF_AND_COMMIT_OBJECT
historical_master_short12: e8e60cd19540
direct_master_short12: 265f8a5a04cd
g00_at: '2026-12-12T18:32:19+08:00'
G00: PASS
refs_short12:
  lead: 0887d2907f15
  exec: a920ec4d1014
  time: a039d9803ade
  master: 265f8a5a04cd
prs:
  '16':
    body_utf16_length: 65532
    body_fingerprint: 3c8e3dd980873053
    pages:
      issue-comments:
      - 24
      - 0
      inline-comments:
      - 0
      reviews:
      - 1
      - 0
    counts:
      issue-comments: 24
      inline-comments: 0
      reviews: 1
    fourfield_fingerprint: 675f9adb5a6b49c9
  '17':
    body_utf16_length: 65507
    body_fingerprint: e242a2cbaab799f2
    pages:
      issue-comments:
      - 100
      - 100
      - 100
      - 75
      - 0
      inline-comments:
      - 0
      reviews:
      - 30
      - 0
    counts:
      issue-comments: 375
      inline-comments: 0
      reviews: 30
    fourfield_fingerprint: ab7e83df3dbfc38b
release_comment: https://github.com/08822407d/MyOS2/pull/17#issuecomment-7649979714
publisher_lock_free: true
result_directory_empty_at_G00: true
D00:
- R186-01
- R186-02
startup_selfcheck_quote: 2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。
self_check:
  verified_claims: 8
  quotes_reconfirmed: 8
  downgraded_to_inferred: 0
formal_claims_by_file:
  MANIFEST.md: 0
  kernel-fat-alias-checksum.md: 0
  facts-and-boundaries.yaml: 0
  kernel-fat-alias-checksum-paths.dot: 0
  deferred-findings.yaml: 0
  evidence.md: 8
fat_checksum_history_search:
  lead:
    commit_short12: 8a9405be31cf
    folder: agent-workspace/lead/MYOS2-LEAD-002/
    markdown_count: 794
    hits: []
  exec:
    commit_short12: a920ec4d1014
    folder: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/
    markdown_count: 572
    hits:
    - path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-fat-directory-mutation-57/evidence.md
      line: 143
      commit_short12: a920ec4d1014
    - path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-fat-directory-mutation-57/fat-directory-mutation.md
      line: 39
      commit_short12: a920ec4d1014
stage2:
  preprocessing: NOT_RUN
  project_scripts: NOT_RUN
  project_programs: NOT_RUN
  compile_link: NOT_RUN
  Graphviz: NOT_RUN
  VM: NOT_RUN
  bare_metal: NOT_RUN
  real_io: NOT_RUN
  project_runtime: NOT_RUN
  full_local_P9: NOT_RUN
write_retry_log: 无作者远端写请求，发表由 X14 经办。
---

# 187 作者冻结索引

七组短别名和五组构槽场景在两路计算中一致。R186-01 的版本补正在证据正文。R186-02 在下方逐条补上三条旧导航的覆盖。两项均为 `OPEN`，等待独立审阅。

## 六件及其直接用途

| 文件 | Git Blob 短12 | SHA-256 短12 | 字节 | 用途及实际行 |
| --- | --- | --- | --- | --- |
| `MANIFEST.md` | 外置冻结回执 | 外置冻结回执 | 外置冻结回执 | 本件列五件的真实版本、两项文档补正入口和运行边界。 |
| [kernel-fat-alias-checksum.md](kernel-fat-alias-checksum.md) | `fabccb98618e` | `89134dc7deba` | 17955 | C01–C07；汇总；历史三条导航，L316–L322, L332, L340–L342 |
| [facts-and-boundaries.yaml](facts-and-boundaries.yaml) | `9b85d338e083` | `0f882f9f65e0` | 36774 | 七案明细、汇总、成对比较与 YAML 图，L195–L715, L717–L728, L730–L746, L749–L772, L774–L1534 |
| [kernel-fat-alias-checksum-paths.dot](kernel-fat-alias-checksum-paths.dot) | `cfd28cf2a2b0` | `a4f5272db77a` | 18659 | DOT 节点及逐边字段，L177–L184, L185–L209 |
| [evidence.md](evidence.md) | `556269272049` | `9761ef1c8fd2` | 21226 | R186-01、187 取数入口与八个引文，L299–L330, L331–L570, L571–L656 |
| [deferred-findings.yaml](deferred-findings.yaml) | `9e1ff679245e` | `ccc0bdf06a36` | 43125 | 两项分别 OPEN、继承签署与技术待证，L280–L940 |

从主件维护表读结果，从事实件追 A/B 的中间状态，从 DOT 查同一语义图。证据件用独立正文段登记旧与新版本入口、物理行及八个逐字窗。延期件分别记两项开放、14 项历史签闭、30 项旧技术待证和两项新待证。

## 本批主件用途和数据行

| 来源 | 仓库相对路径 | 版本 | Git Blob 短12 | SHA-256 短12 | 字节 | 原身份／物理行 | 实际取数物理行 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Main187 | `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/kernel-fat-alias-checksum.md` | `FROZEN_AUTHOR_BYTES_BEFORE_PUBLICATION` | `fabccb98618e` | `89134dc7deba` | 17955 | followup_id=CORE-KERNEL-FAT-ALIAS-CHECKSUM-187 L4 | L316–L322, L332, L340–L342 | C01–C07；汇总；历史三条导航 |

| 主件用途 | 声明物理区间 | 具体数据行 |
| --- | --- | --- |
| C01–C07 | L316–L322 | C01=L316, C02=L317, C03=L318, C04=L319, C05=L320, C06=L321, C07=L322 |
| 汇总 | L332 | C01–C07 合计=L332 |
| 历史三条导航 | L340–L342 | R185-01.1=L340, R185-01.2=L341, R185-01.3=L342 |

## R186-02 旧索引导航

旧索引 L438–458 的 `M186` 正确绑定旧主表，L736 同样声明三处导航。四个旧区间为 L661–L677、L678–L683、L684–L702、L703–L712，三导航覆盖 0/3。该用途的补正区间为旧主表 L651–L660。原三行分别在 L655、L656、L657，覆盖 3/3。新索引补正状态为 `OPEN`，待独审按 256 查回每个旧端点。

| 来源 | 仓库相对路径 | 版本 | Git Blob 短12 | SHA-256 短12 | 字节 | 原身份／物理行 | 实际取数物理行 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Index186 | `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/MANIFEST.md` | `a920ec4d1014` | `13be9e09474a` | `af5f407c480c` | 24623 | followup_id=CORE-KERNEL-BITMAP-COMPLEMENT-186 L4 | L438–L458, L731–L742 | 旧索引 M186 的四段与旧用途 |
| Main186 | `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/kernel-bitmap-complement.md` | `a920ec4d1014` | `1b9eac4cf2ee` | `be7bb96aa731` | 28356 | followup_id=CORE-KERNEL-BITMAP-COMPLEMENT-186 L4 | L651–L660, L661–L712 | 核旧登记遗漏和三条原导航的实际覆盖 |
| I256 | `agent-workspace/lead/MYOS2-LEAD-002/256-kernel-bitmap-complement-contract.md` | `8a9405be31cf` | `790d14586500` | `26d0f35d4d14` | 40909 | followup_id=CORE-KERNEL-BITMAP-COMPLEMENT-186 L4 | L261–L263 | 三条旧导航关系的原合同 |

| 关系 ID | 纯导航补正区间 | 186 原行 | 185 消费端 | 185 被消费端 | 256 原行 | 原用途 | 旧覆盖 | 补正覆盖 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| R185-01.1 | L651–L660 | L655 | [消费原件](https://github.com/08822407d/MyOS2/blob/3e453ef865ee/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/evidence.md#L704) | [输入原件](https://github.com/08822407d/MyOS2/blob/3e453ef865ee/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/kernel-errno-name-lookup.md#L508) | L261 | 证据件取主表七案末色与累计写／去重、两张表长度、13 次查询和由查询逐行合计的类别。 | 否 | 是 |
| R185-01.2 | L651–L660 | L656 | [消费原件](https://github.com/08822407d/MyOS2/blob/3e453ef865ee/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/deferred-findings.yaml#L656) | [输入原件](https://github.com/08822407d/MyOS2/blob/3e453ef865ee/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/kernel-errno-name-lookup.md#L508) | L262 | 延期件第一次自检取七案末色，第二次取 T07 三笔、累计／去重／末写事件和两位置写入序列。 | 否 | 是 |
| R185-01.3 | L651–L660 | L657 | [消费原件](https://github.com/08822407d/MyOS2/blob/3e453ef865ee/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/deferred-findings.yaml#L659) | [输入原件](https://github.com/08822407d/MyOS2/blob/3e453ef865ee/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/evidence.md#L704) | L263 | 延期件第一次取七例复核摘录，第二次取两图的版本与各自物理行和两段边字段摘录。 | 否 | 是 |

独审从旧主表 L651–660 定位每条原行，比较实际行是否在旧区间和补正区间内，从固定 185 两端核链接、角色、原身份及用途，回对 256 L261–263。逐项记录缺项、错指、用途差异及计数，再单签 R186-02。[旧索引](https://github.com/08822407d/MyOS2/blob/a920ec4d1014/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/MANIFEST.md#L438) [旧用途](https://github.com/08822407d/MyOS2/blob/a920ec4d1014/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/MANIFEST.md#L736) [旧主表](https://github.com/08822407d/MyOS2/blob/a920ec4d1014/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/kernel-bitmap-complement.md#L651) [原关系](https://github.com/08822407d/MyOS2/blob/8a9405be31cf/agent-workspace/lead/MYOS2-LEAD-002/256-kernel-bitmap-complement-contract.md#L261)

## 取证边界

首次 G00 逐个核四个完整引用和提交。历史两条金丝雀逐字对照 `time` 与旧 `source-master` 的相对命中 1/0。实时 direct master 与 time 的两处 Blob 相同，P9 第 7 项的旧实时排他条件失效。direct master 的提交对象与两父树独立核对，其第一父工作区 149 项，其第二父其余 1107 项。

固定 `8a9405be31cf` 的 lead 主线目录检索了 794 份 Markdown，完整标识符 `fat_checksum` 命中 0。固定 `a920ec4d1014` 的同工单 exec 结果目录检索了 572 份 Markdown，实命中 57 主件 L39 和 57 证据 L143。结论限这两个提交、目录、扩展名和查询词。[57 主件](https://github.com/08822407d/MyOS2/blob/a920ec4d1014/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-fat-directory-mutation-57/fat-directory-mutation.md#L39) [57 证据](https://github.com/08822407d/MyOS2/blob/a920ec4d1014/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-fat-directory-mutation-57/evidence.md#L143)

源码窗计数依六件顺序为 0、0、0、0、0、8。作者的静态字节核对与有界普通值运算在本机完成。完整本地 P9、项目脚本和程序、预处理、编译链接、Graphviz、VM、实机、真实 I/O 与项目运行均为 `NOT_RUN`。旧六件及两项退回的历史裁定从固定对象追溯。
