---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-TASK-RLIMIT-VIEWS-257
batch: 257
phase: 2
record_type: task_rlimit_views_manifest
evidence_class: 固定原字节与普通给值静态推导
produced_by: gpt-6.2-sol
model_per_owner: gpt-6.2-sol / max
date: '2026-12-29'
date_timezone: Asia/Shanghai
base_snapshot: time @ a039d9803ade（短12）
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/327-kernel-task-rlimit-views-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-PTM-CLOCK-ROLES-256-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-29-pcie-ptm-clock-roles256-reviewed-task-rlimit-views257.md
- agent-workspace/conventions.md
- agent-workspace/tasks/00-gpt-task-protocol-v2.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-task-rlimit-views-257/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-task-rlimit-views-257/kernel-task-rlimit-views.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-task-rlimit-views-257/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-task-rlimit-views-257/kernel-task-rlimit-views-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-task-rlimit-views-257/evidence.md
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
status: final
open_questions:
- R254-01、R255-02、R256-01 与三个集合待本批具名独审。
- 活动选体、同次任务和信号对象、实际单槽值及文件号上界的消费待证。
signed_by: MYOS2-LEAD-002-CODEX-EXEC-117
author_task_id: 01a2c0a8-be9e-7bc2-a8b0-bda2ce8bf82c
turn_id: 01a2c0a8-cebf-7b11-b6eb-ef61fba5d98c
signed_at: '2026-12-29T15:38:31.234508+08:00'
client_model: gpt-6.2-sol
client_reasoning_effort: max
backend_attestation: UNATTESTED
subscription: existing_only
sample_return:
  ordinal: 720
  physical: 721
  utc: '2026-12-29T07:38:27.964Z'
  sha256_short12: da379e88a406
P13:
  native: &id001
    ordinal: 721
    physical: 722
    utc: '2026-12-29T07:38:27.965Z'
    sha256_short12: b6dd9d4cf5ff
  order:
  - input_tokens
  - cached_input_tokens
  - cache_write_input_tokens
  - output_tokens
  - reasoning_output_tokens
  - total_tokens
  last:
  - 404692
  - 404124
  - 0
  - 1714
  - 108
  - 406406
  total:
  - 29790370
  - 29383328
  - 0
  - 67826
  - 10438
  - 29858196
  peak_native: *id001
  peak_last:
  - 404692
  - 404124
  - 0
  - 1714
  - 108
  - 406406
  peak_total:
  - 29790370
  - 29383328
  - 0
  - 67826
  - 10438
  - 29858196
  context_window: 475000
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
project_scripts: NOT_RUN
compilation: NOT_RUN
preprocessing: NOT_RUN
linking: NOT_RUN
graphviz: NOT_RUN
simulation: NOT_RUN
hardware: NOT_RUN
physical_io: NOT_RUN
security_testing: NOT_RUN
cryptanalysis: NOT_RUN
read_channel: mixed
read_channel_detail: 固定 Git 对象、本人首次 G00 的只读 GitHub 返回及成品原字
startup_selfcheck_quote: 2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。
self_check:
  verified_claims: 43
  quotes_reconfirmed: 43
  downgraded_to_inferred: 0
symbols_referenced:
- INIT_RLIMITS
- task_rlimit
- task_rlimit_max
- rlimit
- rlimit_max
- READ_ONCE
- __READ_ONCE
- get_current
- current
- f_dupfd
- alloc_fd
- RLIM_NLIMITS
ordinary_location_count: 19
branch_canary_quotes:
- "\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\"
- "\tthis_cpu = smp_processor_id();"
source_tree_identity:
  lead: b33d4ac74bd1
  exec: 4adde1f6674e
  time: a039d9803ade
  master: 265f8a5a04cd
actual_G00: PASS
first_G00_at: '2026-12-29T15:20:47+08:00'
first_G00_sha256_short12: 8a228dd3eeb8
actual_G04: PENDING_POST_PUBLICATION
independent_review: PENDING
mainline_acceptance: PENDING
publication_assignment: MYOS2-A-X18
author_total_compare_and_signed_sample_cells: 1056
outcome:
  graphs:
  - 576
  - 534
  - 42
  - 534
  sample:
  - 96
  - 80
  - 16
  - 80
  doc_technical_book:
  - 153
  - 3
  - 107
  - 263
  new_technical: MyOS2:257:U257-01
write_retry_log: not_applicable_author_no_remote_write
---

# 第 257 批资源限额分析交付索引

16 对初值、四个读取入口与文件号软上界的静态取证已经完成。24 案双图 576/534/42/534，规定四案 96/80/16/80，正式引文 43/43/0，另 19 个普通定位。C24 在比较中使用 ulong 4294967360，传给下一函数的 uint 上界是 64。R254-01、R255-02、R256-01 的补证及三个集合待独审。U257-01 留待指定构建、同次对象和实际消费的原始证据。

| 文件 | 作用 |
| --- | --- |
| MANIFEST.md | 交付范围、出处和实际署时 |
| kernel-task-rlimit-views.md | 16对初值与24案结果及边界 |
| facts-and-boundaries.yaml | 按具名信号与成员的事实图 |
| kernel-task-rlimit-views-paths.dot | 按序号槽列的独立有向图 |
| deferred-findings.yaml | 首诊、技术原门、补证、历史集合和当前实证门 |
| evidence.md | 双图原取数、逐段引文与普通定位 |

主表给 16 对初值和 24 案结果。A/B 文件保留两套独立输入和每格终点，证据件记录实际原字窗口。延期件保留三个补证、106 个旧技术门及本期新增边界。所列 28 项规范全部由本人分 13 段确认。从固定主线提交全文读取 327 合同、AD256 含具名 I256 与检查点。更早旧样在发表固定件中未能定位的原生返回，留在延期件按期展开。

完整本地 P9 与实际运行均为 NOT_RUN。作者实际 G04 在正式发表后单独办理。初次 D 成品的 YAML 组合出现重复锚点，已丢弃该版并单独重取 D 本轮正式样；其原 96 格和一次因该文件解析失败而未挂接的 T 预开 96 格均排除在正式 1056 格之外。

~~~yaml
actual_material:
  contract:
    path: agent-workspace/lead/MYOS2-LEAD-002/327-kernel-task-rlimit-views-contract.md
    ref: refs/heads/agent/MYOS2-LEAD-002
    version_short12: b33d4ac74bd1
    blob: 50a37d12ca4e
    five:
    - 49553
    - 420
    - 0
    - 0
    - e59f25d1798f
    readback:
    - lines:
      - 1
      - 270
      byte_range:
      - 0
      - 23197
      five:
      - 23197
      - 270
      - 0
      - 0
      - 2a910f4f26d2
      native:
        ordinal: 129
        physical: 130
        utc: '2026-12-29T07:18:22.483Z'
        sha256_short12: b136e3371159
    - lines:
      - 271
      - 348
      byte_range:
      - 23197
      - 34009
      five:
      - 10812
      - 78
      - 0
      - 0
      - 8ebddb466464
      native:
        ordinal: 129
        physical: 130
        utc: '2026-12-29T07:18:22.483Z'
        sha256_short12: b136e3371159
    - lines:
      - 348
      - 379
      byte_range:
      - 33513
      - 38872
      five:
      - 5359
      - 32
      - 0
      - 0
      - d58be8a58b7a
      native:
        ordinal: 136
        physical: 137
        utc: '2026-12-29T07:18:25.501Z'
        sha256_short12: 4ab80cde492d
    - lines:
      - 379
      - 420
      byte_range:
      - 38871
      - 49553
      five:
      - 10682
      - 42
      - 0
      - 0
      - 5c183d3e1efa
      native:
        ordinal: 129
        physical: 130
        utc: '2026-12-29T07:18:22.483Z'
        sha256_short12: b136e3371159
  review:
    path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-PTM-CLOCK-ROLES-256-review.md
    ref: refs/heads/agent/MYOS2-LEAD-002
    version_short12: b33d4ac74bd1
    blob: f3b1949a99cd
    five:
    - 164864
    - 568
    - 0
    - 0
    - 7a2693d8139d
    readback:
    - lines:
      - 1
      - 266
      byte_range:
      - 0
      - 23490
      five:
      - 23490
      - 266
      - 0
      - 0
      - 0bb8dc697081
      native:
        ordinal: 141
        physical: 142
        utc: '2026-12-29T07:18:28.353Z'
        sha256_short12: 22813ce9bb4d
    - lines:
      - 267
      - 321
      byte_range:
      - 23490
      - 46767
      five:
      - 23277
      - 55
      - 0
      - 0
      - b3c290c44928
      native:
        ordinal: 146
        physical: 147
        utc: '2026-12-29T07:18:30.644Z'
        sha256_short12: 19ef714b20de
    - lines:
      - 322
      - 371
      byte_range:
      - 46767
      - 70062
      five:
      - 23295
      - 50
      - 0
      - 0
      - 98240fea5e94
      native:
        ordinal: 151
        physical: 152
        utc: '2026-12-29T07:18:33.601Z'
        sha256_short12: 471bb613af89
    - lines:
      - 372
      - 416
      byte_range:
      - 70062
      - 92945
      five:
      - 22883
      - 45
      - 0
      - 0
      - b422a563afd8
      native:
        ordinal: 156
        physical: 157
        utc: '2026-12-29T07:18:36.031Z'
        sha256_short12: 016aa160d803
    - lines:
      - 417
      - 460
      byte_range:
      - 92945
      - 116420
      five:
      - 23475
      - 44
      - 0
      - 0
      - d404b7cb4451
      native:
        ordinal: 161
        physical: 162
        utc: '2026-12-29T07:18:38.234Z'
        sha256_short12: bcab09883878
    - lines:
      - 461
      - 501
      byte_range:
      - 116420
      - 139410
      five:
      - 22990
      - 41
      - 0
      - 0
      - 96e4b7d5d237
      native:
        ordinal: 166
        physical: 167
        utc: '2026-12-29T07:18:40.478Z'
        sha256_short12: f7067452596e
    - lines:
      - 502
      - 555
      byte_range:
      - 139410
      - 162908
      five:
      - 23498
      - 54
      - 0
      - 0
      - 87376fe03091
      native:
        ordinal: 171
        physical: 172
        utc: '2026-12-29T07:18:43.748Z'
        sha256_short12: 594eba619b4c
    - lines:
      - 556
      - 568
      byte_range:
      - 162908
      - 164864
      five:
      - 1956
      - 13
      - 0
      - 0
      - d7740c2ad7c4
      native:
        ordinal: 177
        physical: 178
        utc: '2026-12-29T07:18:47.218Z'
        sha256_short12: 6efca22a66a7
  checkpoint:
    path: agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-29-pcie-ptm-clock-roles256-reviewed-task-rlimit-views257.md
    ref: refs/heads/agent/MYOS2-LEAD-002
    version_short12: b33d4ac74bd1
    blob: afcba225d145
    five:
    - 14834
    - 219
    - 0
    - 0
    - 5f5947aa67d2
    readback:
    - lines:
      - 1
      - 219
      byte_range:
      - 0
      - 14834
      five:
      - 14834
      - 219
      - 0
      - 0
      - 5f5947aa67d2
      native:
        ordinal: 177
        physical: 178
        utc: '2026-12-29T07:18:47.218Z'
        sha256_short12: 6efca22a66a7
  adopted_original_review:
    outside:
      lines:
      - 90
      - 568
      byte_range:
      - 4320
      - 164864
      five:
      - 160544
      - 479
      - 0
      - 0
      - b1ac2d428f6d
    inside_blob: 60a3ad84b118
    five:
    - 160544
    - 479
    - 0
    - 0
    - b1ac2d428f6d
  startup_quote:
    path: agent-workspace/conventions.md
    ref: refs/heads/agent/MYOS2-LEAD-002
    version_short12: b33d4ac74bd1
    blob: ca21465d1319
    key: §1.2
    used_at: 本人的开工自检原话
    lines:
    - 6
    - 6
    byte_range:
    - 264
    - 460
    five:
    - 196
    - 1
    - 0
    - 0
    - 35a326e1d050
  project_protocol:
    path: agent-workspace/tasks/00-gpt-task-protocol-v2.md
    ref: refs/heads/agent/MYOS2-LEAD-002
    version_short12: b33d4ac74bd1
    blob: ebb0e304cf48
    key: P1/P2
    used_at: 公开限制、定义体引用及签前复读
    lines:
    - 16
    - 36
    byte_range:
    - 1161
    - 2975
    five:
    - 1814
    - 21
    - 0
    - 0
    - d3af98a07ae7
  rules_read:
    materials: 28
    segments: 13
    ledger_sha256_short12: c99ab786791f
  prior_technical_summary:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-task-rlimit-views-257/deferred-findings.yaml
    version: 作者冻结字节
    blob: e97715296c4f
    file_sha256_short12: dadc8a74e4c8
    key: frozen_257
    used_at: 公布前本期和历史冻结、旧开放项
    lines:
    - 587
    - 606
    byte_range:
    - 39557
    - 39728
    five:
    - 171
    - 20
    - 0
    - 0
    - c602bd078f40
immutable_five:
  T:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-task-rlimit-views-257/kernel-task-rlimit-views.md
    blob: 75de2242a0d4
    five:
    - 32083
    - 1382
    - 0
    - 0
    - 72d9f70c6455
    author_signed_at: '2026-12-29T15:36:45.825224+08:00'
    last_line:
      lines:
      - 1382
      - 1382
      byte_range:
      - 31821
      - 32083
      five:
      - 262
      - 1
      - 0
      - 0
      - 61ff6ae026b2
    P6_count: 0
    verified_frozen_identity:
      path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-task-rlimit-views-257/kernel-task-rlimit-views.md
      version: 作者冻结字节
      blob: 75de2242a0d4
      file_sha256_short12: 72d9f70c6455
      key: 原成品
      used_at: 核逐件版本、边界、署时与正式标签数
      lines:
      - 1
      - 1382
      byte_range:
      - 0
      - 32083
      five:
      - 32083
      - 1382
      - 0
      - 0
      - 72d9f70c6455
  A:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-task-rlimit-views-257/facts-and-boundaries.yaml
    blob: 9e7373d949a6
    five:
    - 390127
    - 1804
    - 0
    - 0
    - ddbee6a90aec
    author_signed_at: '2026-12-29T15:23:37.610126+08:00'
    last_line:
      lines:
      - 1804
      - 1804
      byte_range:
      - 388140
      - 390127
      five:
      - 1987
      - 1
      - 0
      - 0
      - 20c1f3df6774
    P6_count: 0
    verified_frozen_identity:
      path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-task-rlimit-views-257/facts-and-boundaries.yaml
      version: 作者冻结字节
      blob: 9e7373d949a6
      file_sha256_short12: ddbee6a90aec
      key: 原成品
      used_at: 核逐件版本、边界、署时与正式标签数
      lines:
      - 1
      - 1804
      byte_range:
      - 0
      - 390127
      five:
      - 390127
      - 1804
      - 0
      - 0
      - ddbee6a90aec
  B:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-task-rlimit-views-257/kernel-task-rlimit-views-paths.dot
    blob: 70e0e05dfe1b
    five:
    - 478368
    - 2093
    - 0
    - 0
    - 7bef521c321a
    author_signed_at: '2026-12-29T15:23:50.782717+08:00'
    last_line:
      lines:
      - 2093
      - 2093
      byte_range:
      - 478366
      - 478368
      five:
      - 2
      - 1
      - 0
      - 0
      - 412ca345ccf7
    P6_count: 0
    verified_frozen_identity:
      path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-task-rlimit-views-257/kernel-task-rlimit-views-paths.dot
      version: 作者冻结字节
      blob: 70e0e05dfe1b
      file_sha256_short12: 7bef521c321a
      key: 原成品
      used_at: 核逐件版本、边界、署时与正式标签数
      lines:
      - 1
      - 2093
      byte_range:
      - 0
      - 478368
      five:
      - 478368
      - 2093
      - 0
      - 0
      - 7bef521c321a
  D:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-task-rlimit-views-257/deferred-findings.yaml
    blob: e97715296c4f
    five:
    - 3080901
    - 3223
    - 0
    - 0
    - dadc8a74e4c8
    author_signed_at: '2026-12-29T15:36:33.251677+08:00'
    last_line:
      lines:
      - 3223
      - 3223
      byte_range:
      - 3080137
      - 3080901
      five:
      - 764
      - 1
      - 0
      - 0
      - a7d208bee411
    P6_count: 0
    verified_frozen_identity:
      path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-task-rlimit-views-257/deferred-findings.yaml
      version: 作者冻结字节
      blob: e97715296c4f
      file_sha256_short12: dadc8a74e4c8
      key: 原成品
      used_at: 核逐件版本、边界、署时与正式标签数
      lines:
      - 1
      - 3223
      byte_range:
      - 0
      - 3080901
      five:
      - 3080901
      - 3223
      - 0
      - 0
      - dadc8a74e4c8
  E:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-task-rlimit-views-257/evidence.md
    blob: 98dd4b45bba1
    five:
    - 663067
    - 8536
    - 0
    - 417
    - f9ded97ddd7f
    author_signed_at: '2026-12-29T15:37:59.500374+08:00'
    last_line:
      lines:
      - 8536
      - 8536
      byte_range:
      - 663066
      - 663067
      five:
      - 1
      - 1
      - 0
      - 0
      - 01ba4719c80b
    P6_count: 43
    verified_frozen_identity:
      path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-task-rlimit-views-257/evidence.md
      version: 作者冻结字节
      blob: 98dd4b45bba1
      file_sha256_short12: f9ded97ddd7f
      key: 原成品
      used_at: 核逐件版本、边界、署时与正式标签数
      lines:
      - 1
      - 8536
      byte_range:
      - 0
      - 663067
      five:
      - 663067
      - 8536
      - 0
      - 417
      - f9ded97ddd7f
actual_signing_stages:
  A:
    at: '2026-12-29T15:23:37.610126+08:00'
    actual_return:
      ordinal: 301
      physical: 302
      utc: '2026-12-29T07:23:32.049Z'
      sha256_short12: 70002f9285ea
    P13:
      native:
        ordinal: 302
        physical: 303
        utc: '2026-12-29T07:23:32.049Z'
        sha256_short12: 22363191ea5a
      order:
      - input_tokens
      - cached_input_tokens
      - cache_write_input_tokens
      - output_tokens
      - reasoning_output_tokens
      - total_tokens
      last:
      - 297604
      - 296489
      - 0
      - 390
      - 44
      - 297994
      total:
      - 9221922
      - 8923436
      - 0
      - 15672
      - 1677
      - 9237594
      peak_native:
        ordinal: 302
        physical: 303
        utc: '2026-12-29T07:23:32.049Z'
        sha256_short12: 22363191ea5a
      peak_last:
      - 297604
      - 296489
      - 0
      - 390
      - 44
      - 297994
      peak_total:
      - 9221922
      - 8923436
      - 0
      - 15672
      - 1677
      - 9237594
      context_window: 475000
    read_sha256_short12: e6a1dfd7e59f
    graph_blob: 9e7373d949a6
  B:
    at: '2026-12-29T15:23:50.782717+08:00'
    actual_return:
      ordinal: 317
      physical: 318
      utc: '2026-12-29T07:23:44.001Z'
      sha256_short12: 3fa4b87412d6
    P13:
      native:
        ordinal: 318
        physical: 319
        utc: '2026-12-29T07:23:44.002Z'
        sha256_short12: cefcf32cc781
      order:
      - input_tokens
      - cached_input_tokens
      - cache_write_input_tokens
      - output_tokens
      - reasoning_output_tokens
      - total_tokens
      last:
      - 303877
      - 298220
      - 0
      - 269
      - 0
      - 304146
      total:
      - 9824022
      - 9519257
      - 0
      - 16155
      - 1750
      - 9840177
      peak_native:
        ordinal: 318
        physical: 319
        utc: '2026-12-29T07:23:44.002Z'
        sha256_short12: cefcf32cc781
      peak_last:
      - 303877
      - 298220
      - 0
      - 269
      - 0
      - 304146
      peak_total:
      - 9824022
      - 9519257
      - 0
      - 16155
      - 1750
      - 9840177
      context_window: 475000
    read_sha256_short12: bbf48ab4db3b
    graph_blob: 70e0e05dfe1b
  COMPARE:
    at: '2026-12-29T15:25:09.487833+08:00'
    actual_return:
      ordinal: 338
      physical: 339
      utc: '2026-12-29T07:24:34.903Z'
      sha256_short12: 359dbf2ef81c
    P13:
      native:
        ordinal: 356
        physical: 357
        utc: '2026-12-29T07:25:03.241Z'
        sha256_short12: 7f9405cbab31
      order:
      - input_tokens
      - cached_input_tokens
      - cache_write_input_tokens
      - output_tokens
      - reasoning_output_tokens
      - total_tokens
      last:
      - 322834
      - 318691
      - 0
      - 1065
      - 449
      - 323899
      total:
      - 11414772
      - 11091035
      - 0
      - 20875
      - 2859
      - 11435647
      peak_native:
        ordinal: 356
        physical: 357
        utc: '2026-12-29T07:25:03.241Z'
        sha256_short12: 7f9405cbab31
      peak_last:
      - 322834
      - 318691
      - 0
      - 1065
      - 449
      - 323899
      peak_total:
      - 11414772
      - 11091035
      - 0
      - 20875
      - 2859
      - 11435647
      context_window: 475000
    counts:
    - 576
    - 534
    - 42
    - 534
  FIRST:
    at: '2026-12-29T15:31:11.005543+08:00'
    actual_return:
      ordinal: 545
      physical: 546
      utc: '2026-12-29T07:31:03.158Z'
      sha256_short12: fe2ee9c73abf
    P13:
      native:
        ordinal: 546
        physical: 547
        utc: '2026-12-29T07:31:03.159Z'
        sha256_short12: '288177186326'
      order:
      - input_tokens
      - cached_input_tokens
      - cache_write_input_tokens
      - output_tokens
      - reasoning_output_tokens
      - total_tokens
      last:
      - 373967
      - 373232
      - 0
      - 145
      - 88
      - 374112
      total:
      - 20393850
      - 20018689
      - 0
      - 41416
      - 6018
      - 20435266
      peak_native:
        ordinal: 546
        physical: 547
        utc: '2026-12-29T07:31:03.159Z'
        sha256_short12: '288177186326'
      peak_last:
      - 373967
      - 373232
      - 0
      - 145
      - 88
      - 374112
      peak_total:
      - 20393850
      - 20018689
      - 0
      - 41416
      - 6018
      - 20435266
      context_window: 475000
    count:
    - 96
    - 80
    - 16
    - 80
    value_short12: 4c188580f52d
    read_record_sha256_short12: 3d9f3e11a69e
    own_stage_receipt_short12: null
  D:
    at: '2026-12-29T15:36:33.251677+08:00'
    actual_return:
      ordinal: 655
      physical: 656
      utc: '2026-12-29T07:36:28.764Z'
      sha256_short12: a53e992fe71f
    P13:
      native:
        ordinal: 656
        physical: 657
        utc: '2026-12-29T07:36:28.765Z'
        sha256_short12: 048e04589df9
      order:
      - input_tokens
      - cached_input_tokens
      - cache_write_input_tokens
      - output_tokens
      - reasoning_output_tokens
      - total_tokens
      last:
      - 398404
      - 397776
      - 0
      - 518
      - 219
      - 398922
      total:
      - 26175693
      - 25774966
      - 0
      - 61214
      - 8953
      - 26236907
      peak_native:
        ordinal: 656
        physical: 657
        utc: '2026-12-29T07:36:28.765Z'
        sha256_short12: 048e04589df9
      peak_last:
      - 398404
      - 397776
      - 0
      - 518
      - 219
      - 398922
      peak_total:
      - 26175693
      - 25774966
      - 0
      - 61214
      - 8953
      - 26236907
      context_window: 475000
    count:
    - 96
    - 80
    - 16
    - 80
    value_short12: 4c188580f52d
    read_record_sha256_short12: 78e48b4b497d
    own_stage_receipt_short12: e7cf9deff1e4
  T:
    at: '2026-12-29T15:36:45.825224+08:00'
    actual_return:
      ordinal: 669
      physical: 670
      utc: '2026-12-29T07:36:39.661Z'
      sha256_short12: f44f6b141b30
    P13:
      native:
        ordinal: 670
        physical: 671
        utc: '2026-12-29T07:36:39.662Z'
        sha256_short12: 29574673b48d
      order:
      - input_tokens
      - cached_input_tokens
      - cache_write_input_tokens
      - output_tokens
      - reasoning_output_tokens
      - total_tokens
      last:
      - 399196
      - 398968
      - 0
      - 170
      - 53
      - 399366
      total:
      - 26973860
      - 26572335
      - 0
      - 61546
      - 9043
      - 27035406
      peak_native:
        ordinal: 670
        physical: 671
        utc: '2026-12-29T07:36:39.662Z'
        sha256_short12: 29574673b48d
      peak_last:
      - 399196
      - 398968
      - 0
      - 170
      - 53
      - 399366
      peak_total:
      - 26973860
      - 26572335
      - 0
      - 61546
      - 9043
      - 27035406
      context_window: 475000
    count:
    - 96
    - 80
    - 16
    - 80
    value_short12: 4c188580f52d
    read_record_sha256_short12: 880788b7a0cc
    own_stage_receipt_short12: 02e3c9e5e025
  E:
    at: '2026-12-29T15:37:59.500374+08:00'
    actual_return:
      ordinal: 683
      physical: 684
      utc: '2026-12-29T07:37:12.281Z'
      sha256_short12: c8ef71d15228
    P13:
      native:
        ordinal: 707
        physical: 708
        utc: '2026-12-29T07:37:50.433Z'
        sha256_short12: 8ef9d6984a22
      order:
      - input_tokens
      - cached_input_tokens
      - cache_write_input_tokens
      - output_tokens
      - reasoning_output_tokens
      - total_tokens
      last:
      - 403685
      - 403229
      - 0
      - 162
      - 13
      - 403847
      total:
      - 28981551
      - 28575522
      - 0
      - 65618
      - 10132
      - 29047169
      peak_native:
        ordinal: 707
        physical: 708
        utc: '2026-12-29T07:37:50.433Z'
        sha256_short12: 8ef9d6984a22
      peak_last:
      - 403685
      - 403229
      - 0
      - 162
      - 13
      - 403847
      peak_total:
      - 28981551
      - 28575522
      - 0
      - 65618
      - 10132
      - 29047169
      context_window: 475000
    count:
    - 96
    - 80
    - 16
    - 80
    value_short12: 4c188580f52d
    read_record_sha256_short12: c0c8b14b7a87
    own_stage_receipt_short12: fa95efedc009
  M:
    at: '2026-12-29T15:38:31.234508+08:00'
    actual_return:
      ordinal: 720
      physical: 721
      utc: '2026-12-29T07:38:27.964Z'
      sha256_short12: da379e88a406
    P13:
      native:
        ordinal: 721
        physical: 722
        utc: '2026-12-29T07:38:27.965Z'
        sha256_short12: b6dd9d4cf5ff
      order:
      - input_tokens
      - cached_input_tokens
      - cache_write_input_tokens
      - output_tokens
      - reasoning_output_tokens
      - total_tokens
      last:
      - 404692
      - 404124
      - 0
      - 1714
      - 108
      - 406406
      total:
      - 29790370
      - 29383328
      - 0
      - 67826
      - 10438
      - 29858196
      peak_native:
        ordinal: 721
        physical: 722
        utc: '2026-12-29T07:38:27.965Z'
        sha256_short12: b6dd9d4cf5ff
      peak_last:
      - 404692
      - 404124
      - 0
      - 1714
      - 108
      - 406406
      peak_total:
      - 29790370
      - 29383328
      - 0
      - 67826
      - 10438
      - 29858196
      context_window: 475000
    count:
    - 96
    - 80
    - 16
    - 80
    value_short12: 4c188580f52d
    read_record_sha256_short12: a7556d81fa06
    own_stage_receipt_short12: null
summary_from_D:
  graphs:
  - 576
  - 534
  - 42
  - 534
  required_sample:
  - 96
  - 80
  - 16
  - 80
  document:
    now:
      EXPLICIT_OPEN: 84
      DIAGNOSIS_INFERRED: 40
      DIRECT_RETURN_WORDING: 32
    through_256_as_recorded:
      明确首退措辞: 36
      文字诊断推定: 42
      显式OPEN: 77
    old_151:
      维持已闭: 145
      本期单签闭合: 3
      本期文档首退: 2
      首退 OPEN: 1
    old_153:
      逐项明文: 105
      逐项文字诊断: 46
      实际独立成员签: 2
    separately_proven_personal_signs: 17
    after_256:
      CLOSED: 153
      OPEN: 3
  technical_against_current:
    editions: 83
    roots: 106
    frozen_fields: 1546
    first_fields: 1541
    criteria: 379
    conditionally_share_identity: 79
    either_direction_sufficiency: 0
  historical_graphs:
    groups: 70
    full:
    - 11526
    - 7254
    - 4272
    - 7398
    sample:
    - 2910
    - 1912
    - 998
    - 1988
  historical_sample:
  - 105
  - 9870
  historical_native_returns_unlocated: 80
abandoned_reads:
  D_initial_sample:
    cells: 96
    status: DISCARDED_INVALID_D_YAML_DUPLICATE_ANCHOR
  T_preopen:
    cells: 96
    status: FAILED_PRIOR_D_PARSE_UNATTACHED
  retention: old signed artifact, stage input and sign kept privately for accurate chronology
own_sample_windows:
  C08.E01:
    A:
      line:
        lines:
        - 1601
        - 1601
        byte_range:
        - 143546
        - 144535
        five:
        - 989
        - 1
        - 0
        - 0
        - 67238844a838
      payload:
        lines:
        - 1601
        - 1601
        byte_range:
        - 143561
        - 144534
        five:
        - 973
        - 0
        - 0
        - 0
        - 7c51b30530d1
    B:
      line:
        lines:
        - 1889
        - 1889
        byte_range:
        - 183156
        - 184375
        five:
        - 1219
        - 1
        - 0
        - 0
        - 89683ea4eda9
      payload:
        lines:
        - 1889
        - 1889
        byte_range:
        - 183209
        - 184372
        five:
        - 1163
        - 0
        - 0
        - 0
        - 97e2d09f5ec2
  C08.E02:
    A:
      line:
        lines:
        - 1602
        - 1602
        byte_range:
        - 144535
        - 145616
        five:
        - 1081
        - 1
        - 0
        - 0
        - a935288f8d99
      payload:
        lines:
        - 1602
        - 1602
        byte_range:
        - 144550
        - 145615
        five:
        - 1065
        - 0
        - 0
        - 0
        - 76d3f63ef418
    B:
      line:
        lines:
        - 1890
        - 1890
        byte_range:
        - 184375
        - 185663
        five:
        - 1288
        - 1
        - 0
        - 0
        - e2fd9c7a2e1a
      payload:
        lines:
        - 1890
        - 1890
        byte_range:
        - 184438
        - 185660
        five:
        - 1222
        - 0
        - 0
        - 0
        - e89fa096af5d
  C08.E03:
    A:
      line:
        lines:
        - 1603
        - 1603
        byte_range:
        - 145616
        - 146697
        five:
        - 1081
        - 1
        - 0
        - 0
        - c586c059cf5b
      payload:
        lines:
        - 1603
        - 1603
        byte_range:
        - 145631
        - 146696
        five:
        - 1065
        - 0
        - 0
        - 0
        - fea3e23ffca1
    B:
      line:
        lines:
        - 1891
        - 1891
        byte_range:
        - 185663
        - 186951
        five:
        - 1288
        - 1
        - 0
        - 0
        - 6487761e9f46
      payload:
        lines:
        - 1891
        - 1891
        byte_range:
        - 185726
        - 186948
        five:
        - 1222
        - 0
        - 0
        - 0
        - 4e4b5c15efe2
  C08.E04:
    A:
      line:
        lines:
        - 1604
        - 1604
        byte_range:
        - 146697
        - 147682
        five:
        - 985
        - 1
        - 0
        - 0
        - 8052e8574f41
      payload:
        lines:
        - 1604
        - 1604
        byte_range:
        - 146712
        - 147681
        five:
        - 969
        - 0
        - 0
        - 0
        - 309ddaf3754e
    B:
      line:
        lines:
        - 1892
        - 1892
        byte_range:
        - 186951
        - 188145
        five:
        - 1194
        - 1
        - 0
        - 0
        - b563260a6268
      payload:
        lines:
        - 1892
        - 1892
        byte_range:
        - 187008
        - 188142
        five:
        - 1134
        - 0
        - 0
        - 0
        - 2f4f37242ef5
  C08.E05:
    A:
      line:
        lines:
        - 1605
        - 1605
        byte_range:
        - 147682
        - 148805
        five:
        - 1123
        - 1
        - 0
        - 0
        - 596f0ad59de9
      payload:
        lines:
        - 1605
        - 1605
        byte_range:
        - 147697
        - 148804
        five:
        - 1107
        - 0
        - 0
        - 0
        - 6b99ad8bb39e
    B:
      line:
        lines:
        - 1893
        - 1893
        byte_range:
        - 188145
        - 189499
        five:
        - 1354
        - 1
        - 0
        - 0
        - 30df40486048
      payload:
        lines:
        - 1893
        - 1893
        byte_range:
        - 188202
        - 189496
        five:
        - 1294
        - 0
        - 0
        - 0
        - 93cf9c0dae78
  C08.E06:
    A:
      line:
        lines:
        - 1606
        - 1606
        byte_range:
        - 148805
        - 150148
        five:
        - 1343
        - 1
        - 0
        - 0
        - e36a01475787
      payload:
        lines:
        - 1606
        - 1606
        byte_range:
        - 148820
        - 150147
        five:
        - 1327
        - 0
        - 0
        - 0
        - ef6eb9e1a068
    B:
      line:
        lines:
        - 1894
        - 1894
        byte_range:
        - 189499
        - 191096
        five:
        - 1597
        - 1
        - 0
        - 0
        - 293d6fd8e0c7
      payload:
        lines:
        - 1894
        - 1894
        byte_range:
        - 189560
        - 191093
        five:
        - 1533
        - 0
        - 0
        - 0
        - 15f2313651c5
  C08.E07:
    A:
      line:
        lines:
        - 1607
        - 1607
        byte_range:
        - 150148
        - 151501
        five:
        - 1353
        - 1
        - 0
        - 0
        - d47ba9d59802
      payload:
        lines:
        - 1607
        - 1607
        byte_range:
        - 150163
        - 151500
        five:
        - 1337
        - 0
        - 0
        - 0
        - 678fa50249a1
    B:
      line:
        lines:
        - 1895
        - 1895
        byte_range:
        - 191096
        - 192703
        five:
        - 1607
        - 1
        - 0
        - 0
        - d0fca14c3391
      payload:
        lines:
        - 1895
        - 1895
        byte_range:
        - 191157
        - 192700
        five:
        - 1543
        - 0
        - 0
        - 0
        - f9c01ade4f37
  C08.E08:
    A:
      line:
        lines:
        - 1608
        - 1608
        byte_range:
        - 151501
        - 152874
        five:
        - 1373
        - 1
        - 0
        - 0
        - 08e90b5697d6
      payload:
        lines:
        - 1608
        - 1608
        byte_range:
        - 151516
        - 152873
        five:
        - 1357
        - 0
        - 0
        - 0
        - ebfb7585a581
    B:
      line:
        lines:
        - 1896
        - 1896
        byte_range:
        - 192703
        - 194334
        five:
        - 1631
        - 1
        - 0
        - 0
        - 3f8d6952c424
      payload:
        lines:
        - 1896
        - 1896
        byte_range:
        - 192764
        - 194331
        five:
        - 1567
        - 0
        - 0
        - 0
        - 4134353a2202
  C08.E09:
    A:
      line:
        lines:
        - 1609
        - 1609
        byte_range:
        - 152874
        - 154265
        five:
        - 1391
        - 1
        - 0
        - 0
        - 14d57f9666be
      payload:
        lines:
        - 1609
        - 1609
        byte_range:
        - 152889
        - 154264
        five:
        - 1375
        - 0
        - 0
        - 0
        - f43d0eb6fede
    B:
      line:
        lines:
        - 1897
        - 1897
        byte_range:
        - 194334
        - 195983
        five:
        - 1649
        - 1
        - 0
        - 0
        - 3f8fb0e4c2ea
      payload:
        lines:
        - 1897
        - 1897
        byte_range:
        - 194395
        - 195980
        five:
        - 1585
        - 0
        - 0
        - 0
        - 9175e832c88a
  C08.E10:
    A:
      line:
        lines:
        - 1610
        - 1610
        byte_range:
        - 154265
        - 155297
        five:
        - 1032
        - 1
        - 0
        - 0
        - 199a1b17dbf3
      payload:
        lines:
        - 1610
        - 1610
        byte_range:
        - 154280
        - 155296
        five:
        - 1016
        - 0
        - 0
        - 0
        - 0143dc4698a5
    B:
      line:
        lines:
        - 1898
        - 1898
        byte_range:
        - 195983
        - 197243
        five:
        - 1260
        - 1
        - 0
        - 0
        - 6cb9263b51f2
      payload:
        lines:
        - 1898
        - 1898
        byte_range:
        - 196052
        - 197240
        five:
        - 1188
        - 0
        - 0
        - 0
        - f01b4de85dcb
  C08.E11:
    A:
      line:
        lines:
        - 1611
        - 1611
        byte_range:
        - 155297
        - 156642
        five:
        - 1345
        - 1
        - 0
        - 0
        - 289ecbfd77d7
      payload:
        lines:
        - 1611
        - 1611
        byte_range:
        - 155312
        - 156641
        five:
        - 1329
        - 0
        - 0
        - 0
        - 33615b6f8644
    B:
      line:
        lines:
        - 1899
        - 1899
        byte_range:
        - 197243
        - 198841
        five:
        - 1598
        - 1
        - 0
        - 0
        - 039457d056ae
      payload:
        lines:
        - 1899
        - 1899
        byte_range:
        - 197311
        - 198838
        five:
        - 1527
        - 0
        - 0
        - 0
        - 2e1605a96891
  C08.E12:
    A:
      line:
        lines:
        - 1612
        - 1612
        byte_range:
        - 156642
        - 158140
        five:
        - 1498
        - 1
        - 0
        - 0
        - 94e1dae8c88e
      payload:
        lines:
        - 1612
        - 1612
        byte_range:
        - 156657
        - 158139
        five:
        - 1482
        - 0
        - 0
        - 0
        - 4345db802969
    B:
      line:
        lines:
        - 1900
        - 1900
        byte_range:
        - 198841
        - 200623
        five:
        - 1782
        - 1
        - 0
        - 0
        - c65c51659697
      payload:
        lines:
        - 1900
        - 1900
        byte_range:
        - 198909
        - 200620
        five:
        - 1711
        - 0
        - 0
        - 0
        - 3e696aa5fd6a
  C19.E01:
    A:
      line:
        lines:
        - 1733
        - 1733
        byte_range:
        - 307413
        - 308408
        five:
        - 995
        - 1
        - 0
        - 0
        - 819461dc0b7a
      payload:
        lines:
        - 1733
        - 1733
        byte_range:
        - 307428
        - 308407
        five:
        - 979
        - 0
        - 0
        - 0
        - da87682d9339
    B:
      line:
        lines:
        - 2021
        - 2021
        byte_range:
        - 378984
        - 380209
        five:
        - 1225
        - 1
        - 0
        - 0
        - a2345e1aa7f7
      payload:
        lines:
        - 2021
        - 2021
        byte_range:
        - 379037
        - 380206
        five:
        - 1169
        - 0
        - 0
        - 0
        - ddfc27669149
  C19.E02:
    A:
      line:
        lines:
        - 1734
        - 1734
        byte_range:
        - 308408
        - 309490
        five:
        - 1082
        - 1
        - 0
        - 0
        - 63ccfce82323
      payload:
        lines:
        - 1734
        - 1734
        byte_range:
        - 308423
        - 309489
        five:
        - 1066
        - 0
        - 0
        - 0
        - ce7f949e0beb
    B:
      line:
        lines:
        - 2022
        - 2022
        byte_range:
        - 380209
        - 381495
        five:
        - 1286
        - 1
        - 0
        - 0
        - c362a4845665
      payload:
        lines:
        - 2022
        - 2022
        byte_range:
        - 380272
        - 381492
        five:
        - 1220
        - 0
        - 0
        - 0
        - 0af16ef2cf7e
  C19.E03:
    A:
      line:
        lines:
        - 1735
        - 1735
        byte_range:
        - 309490
        - 310572
        five:
        - 1082
        - 1
        - 0
        - 0
        - 4378e59ba157
      payload:
        lines:
        - 1735
        - 1735
        byte_range:
        - 309505
        - 310571
        five:
        - 1066
        - 0
        - 0
        - 0
        - dc2d10c27891
    B:
      line:
        lines:
        - 2023
        - 2023
        byte_range:
        - 381495
        - 382781
        five:
        - 1286
        - 1
        - 0
        - 0
        - cc2c5fcda9bf
      payload:
        lines:
        - 2023
        - 2023
        byte_range:
        - 381558
        - 382778
        five:
        - 1220
        - 0
        - 0
        - 0
        - 245f16105f6a
  C19.E04:
    A:
      line:
        lines:
        - 1736
        - 1736
        byte_range:
        - 310572
        - 311557
        five:
        - 985
        - 1
        - 0
        - 0
        - c4938b3d1094
      payload:
        lines:
        - 1736
        - 1736
        byte_range:
        - 310587
        - 311556
        five:
        - 969
        - 0
        - 0
        - 0
        - c30a6ba452bd
    B:
      line:
        lines:
        - 2024
        - 2024
        byte_range:
        - 382781
        - 383975
        five:
        - 1194
        - 1
        - 0
        - 0
        - a3468a012806
      payload:
        lines:
        - 2024
        - 2024
        byte_range:
        - 382838
        - 383972
        five:
        - 1134
        - 0
        - 0
        - 0
        - d3c0692342c6
  C19.E05:
    A:
      line:
        lines:
        - 1737
        - 1737
        byte_range:
        - 311557
        - 312680
        five:
        - 1123
        - 1
        - 0
        - 0
        - ab93c638478e
      payload:
        lines:
        - 1737
        - 1737
        byte_range:
        - 311572
        - 312679
        five:
        - 1107
        - 0
        - 0
        - 0
        - ed35c1689603
    B:
      line:
        lines:
        - 2025
        - 2025
        byte_range:
        - 383975
        - 385329
        five:
        - 1354
        - 1
        - 0
        - 0
        - 88a6ef5f68c8
      payload:
        lines:
        - 2025
        - 2025
        byte_range:
        - 384032
        - 385326
        five:
        - 1294
        - 0
        - 0
        - 0
        - eeada381244b
  C19.E06:
    A:
      line:
        lines:
        - 1738
        - 1738
        byte_range:
        - 312680
        - 314022
        five:
        - 1342
        - 1
        - 0
        - 0
        - 82ff076aca0c
      payload:
        lines:
        - 1738
        - 1738
        byte_range:
        - 312695
        - 314021
        five:
        - 1326
        - 0
        - 0
        - 0
        - 7fc909311914
    B:
      line:
        lines:
        - 2026
        - 2026
        byte_range:
        - 385329
        - 386921
        five:
        - 1592
        - 1
        - 0
        - 0
        - 58e3cf228757
      payload:
        lines:
        - 2026
        - 2026
        byte_range:
        - 385390
        - 386918
        five:
        - 1528
        - 0
        - 0
        - 0
        - 93c5344eef7f
  C19.E07:
    A:
      line:
        lines:
        - 1739
        - 1739
        byte_range:
        - 314022
        - 315374
        five:
        - 1352
        - 1
        - 0
        - 0
        - f3ada33b1fcc
      payload:
        lines:
        - 1739
        - 1739
        byte_range:
        - 314037
        - 315373
        five:
        - 1336
        - 0
        - 0
        - 0
        - ffe3693b992a
    B:
      line:
        lines:
        - 2027
        - 2027
        byte_range:
        - 386921
        - 388523
        five:
        - 1602
        - 1
        - 0
        - 0
        - 17df67f40f56
      payload:
        lines:
        - 2027
        - 2027
        byte_range:
        - 386982
        - 388520
        five:
        - 1538
        - 0
        - 0
        - 0
        - e6b781514f40
  C19.E08:
    A:
      line:
        lines:
        - 1740
        - 1740
        byte_range:
        - 315374
        - 316672
        five:
        - 1298
        - 1
        - 0
        - 0
        - f3a1a6c1bd00
      payload:
        lines:
        - 1740
        - 1740
        byte_range:
        - 315389
        - 316671
        five:
        - 1282
        - 0
        - 0
        - 0
        - 64ab40a12622
    B:
      line:
        lines:
        - 2028
        - 2028
        byte_range:
        - 388523
        - 390047
        five:
        - 1524
        - 1
        - 0
        - 0
        - e0cd37364ec9
      payload:
        lines:
        - 2028
        - 2028
        byte_range:
        - 388584
        - 390044
        five:
        - 1460
        - 0
        - 0
        - 0
        - 6215a0b18dd8
  C19.E09:
    A:
      line:
        lines:
        - 1741
        - 1741
        byte_range:
        - 316672
        - 318068
        five:
        - 1396
        - 1
        - 0
        - 0
        - 3450ffdae337
      payload:
        lines:
        - 1741
        - 1741
        byte_range:
        - 316687
        - 318067
        five:
        - 1380
        - 0
        - 0
        - 0
        - 7adc848c051c
    B:
      line:
        lines:
        - 2029
        - 2029
        byte_range:
        - 390047
        - 391697
        five:
        - 1650
        - 1
        - 0
        - 0
        - 445c1a115b50
      payload:
        lines:
        - 2029
        - 2029
        byte_range:
        - 390108
        - 391694
        five:
        - 1586
        - 0
        - 0
        - 0
        - 60d8fa946a41
  C19.E10:
    A:
      line:
        lines:
        - 1742
        - 1742
        byte_range:
        - 318068
        - 319102
        five:
        - 1034
        - 1
        - 0
        - 0
        - 8fbecf1a0684
      payload:
        lines:
        - 1742
        - 1742
        byte_range:
        - 318083
        - 319101
        five:
        - 1018
        - 0
        - 0
        - 0
        - 46629275fbe7
    B:
      line:
        lines:
        - 2030
        - 2030
        byte_range:
        - 391697
        - 392959
        five:
        - 1262
        - 1
        - 0
        - 0
        - c1c8d8014b00
      payload:
        lines:
        - 2030
        - 2030
        byte_range:
        - 391766
        - 392956
        five:
        - 1190
        - 0
        - 0
        - 0
        - c09e103bec63
  C19.E11:
    A:
      line:
        lines:
        - 1743
        - 1743
        byte_range:
        - 319102
        - 320447
        five:
        - 1345
        - 1
        - 0
        - 0
        - b9bb08854041
      payload:
        lines:
        - 1743
        - 1743
        byte_range:
        - 319117
        - 320446
        five:
        - 1329
        - 0
        - 0
        - 0
        - 3e2c972e23f3
    B:
      line:
        lines:
        - 2031
        - 2031
        byte_range:
        - 392959
        - 394557
        five:
        - 1598
        - 1
        - 0
        - 0
        - c13be8b2224b
      payload:
        lines:
        - 2031
        - 2031
        byte_range:
        - 393027
        - 394554
        five:
        - 1527
        - 0
        - 0
        - 0
        - f10bc8974fdd
  C19.E12:
    A:
      line:
        lines:
        - 1744
        - 1744
        byte_range:
        - 320447
        - 322418
        five:
        - 1971
        - 1
        - 0
        - 0
        - 6a996f66ff67
      payload:
        lines:
        - 1744
        - 1744
        byte_range:
        - 320462
        - 322417
        five:
        - 1955
        - 0
        - 0
        - 0
        - dfde9e0f33d4
    B:
      line:
        lines:
        - 2032
        - 2032
        byte_range:
        - 394557
        - 396884
        five:
        - 2327
        - 1
        - 0
        - 0
        - eccce062537b
      payload:
        lines:
        - 2032
        - 2032
        byte_range:
        - 394625
        - 396881
        five:
        - 2256
        - 0
        - 0
        - 0
        - 6e45db2620c8
  C22.E01:
    A:
      line:
        lines:
        - 1769
        - 1769
        byte_range:
        - 349816
        - 350610
        five:
        - 794
        - 1
        - 0
        - 0
        - ec267e268c4d
      payload:
        lines:
        - 1769
        - 1769
        byte_range:
        - 349831
        - 350609
        five:
        - 778
        - 0
        - 0
        - 0
        - 9bd3c9c265d8
    B:
      line:
        lines:
        - 2057
        - 2057
        byte_range:
        - 429745
        - 430739
        five:
        - 994
        - 1
        - 0
        - 0
        - fbe4834af2cb
      payload:
        lines:
        - 2057
        - 2057
        byte_range:
        - 429798
        - 430736
        five:
        - 938
        - 0
        - 0
        - 0
        - a23389daafe5
  C22.E02:
    A:
      line:
        lines:
        - 1770
        - 1770
        byte_range:
        - 350610
        - 351443
        five:
        - 833
        - 1
        - 0
        - 0
        - deb9903c895d
      payload:
        lines:
        - 1770
        - 1770
        byte_range:
        - 350625
        - 351442
        five:
        - 817
        - 0
        - 0
        - 0
        - d3721b7187bf
    B:
      line:
        lines:
        - 2058
        - 2058
        byte_range:
        - 430739
        - 431768
        five:
        - 1029
        - 1
        - 0
        - 0
        - 0f956bb7e81a
      payload:
        lines:
        - 2058
        - 2058
        byte_range:
        - 430802
        - 431765
        five:
        - 963
        - 0
        - 0
        - 0
        - 99e6389ffa35
  C22.E03:
    A:
      line:
        lines:
        - 1771
        - 1771
        byte_range:
        - 351443
        - 352276
        five:
        - 833
        - 1
        - 0
        - 0
        - e58ee6734007
      payload:
        lines:
        - 1771
        - 1771
        byte_range:
        - 351458
        - 352275
        five:
        - 817
        - 0
        - 0
        - 0
        - 35d55bc97784
    B:
      line:
        lines:
        - 2059
        - 2059
        byte_range:
        - 431768
        - 432797
        five:
        - 1029
        - 1
        - 0
        - 0
        - de1b313fbc50
      payload:
        lines:
        - 2059
        - 2059
        byte_range:
        - 431831
        - 432794
        five:
        - 963
        - 0
        - 0
        - 0
        - ae87411ca231
  C22.E04:
    A:
      line:
        lines:
        - 1772
        - 1772
        byte_range:
        - 352276
        - 353261
        five:
        - 985
        - 1
        - 0
        - 0
        - d8186d60fec8
      payload:
        lines:
        - 1772
        - 1772
        byte_range:
        - 352291
        - 353260
        five:
        - 969
        - 0
        - 0
        - 0
        - f73fd5a60bbb
    B:
      line:
        lines:
        - 2060
        - 2060
        byte_range:
        - 432797
        - 433991
        five:
        - 1194
        - 1
        - 0
        - 0
        - 45b65f98bddb
      payload:
        lines:
        - 2060
        - 2060
        byte_range:
        - 432854
        - 433988
        five:
        - 1134
        - 0
        - 0
        - 0
        - 7f07b0b280c9
  C22.E05:
    A:
      line:
        lines:
        - 1773
        - 1773
        byte_range:
        - 353261
        - 354384
        five:
        - 1123
        - 1
        - 0
        - 0
        - 57acb7ca6ab6
      payload:
        lines:
        - 1773
        - 1773
        byte_range:
        - 353276
        - 354383
        five:
        - 1107
        - 0
        - 0
        - 0
        - c1ca51f8aaed
    B:
      line:
        lines:
        - 2061
        - 2061
        byte_range:
        - 433991
        - 435345
        five:
        - 1354
        - 1
        - 0
        - 0
        - 8c73318ee458
      payload:
        lines:
        - 2061
        - 2061
        byte_range:
        - 434048
        - 435342
        five:
        - 1294
        - 0
        - 0
        - 0
        - 7ea0b69f8c96
  C22.E06:
    A:
      line:
        lines:
        - 1774
        - 1774
        byte_range:
        - 354384
        - 355330
        five:
        - 946
        - 1
        - 0
        - 0
        - 7f00201a2293
      payload:
        lines:
        - 1774
        - 1774
        byte_range:
        - 354399
        - 355329
        five:
        - 930
        - 0
        - 0
        - 0
        - 28e6cc1657c4
    B:
      line:
        lines:
        - 2062
        - 2062
        byte_range:
        - 435345
        - 436515
        five:
        - 1170
        - 1
        - 0
        - 0
        - 7252db6c7b15
      payload:
        lines:
        - 2062
        - 2062
        byte_range:
        - 435406
        - 436512
        five:
        - 1106
        - 0
        - 0
        - 0
        - 86ba7c1a1bb9
  C22.E07:
    A:
      line:
        lines:
        - 1775
        - 1775
        byte_range:
        - 355330
        - 356280
        five:
        - 950
        - 1
        - 0
        - 0
        - 61c5963afcf5
      payload:
        lines:
        - 1775
        - 1775
        byte_range:
        - 355345
        - 356279
        five:
        - 934
        - 0
        - 0
        - 0
        - 0574202aacc8
    B:
      line:
        lines:
        - 2063
        - 2063
        byte_range:
        - 436515
        - 437689
        five:
        - 1174
        - 1
        - 0
        - 0
        - 62985d0349c0
      payload:
        lines:
        - 2063
        - 2063
        byte_range:
        - 436576
        - 437686
        five:
        - 1110
        - 0
        - 0
        - 0
        - 95b3d2d0223d
  C22.E08:
    A:
      line:
        lines:
        - 1776
        - 1776
        byte_range:
        - 356280
        - 357243
        five:
        - 963
        - 1
        - 0
        - 0
        - a066f0c2c93d
      payload:
        lines:
        - 1776
        - 1776
        byte_range:
        - 356295
        - 357242
        five:
        - 947
        - 0
        - 0
        - 0
        - ef65d5653190
    B:
      line:
        lines:
        - 2064
        - 2064
        byte_range:
        - 437689
        - 438878
        five:
        - 1189
        - 1
        - 0
        - 0
        - ac99e5eb1363
      payload:
        lines:
        - 2064
        - 2064
        byte_range:
        - 437750
        - 438875
        five:
        - 1125
        - 0
        - 0
        - 0
        - 5eee615006e2
  C22.E09:
    A:
      line:
        lines:
        - 1777
        - 1777
        byte_range:
        - 357243
        - 358214
        five:
        - 971
        - 1
        - 0
        - 0
        - b612f6b957a4
      payload:
        lines:
        - 1777
        - 1777
        byte_range:
        - 357258
        - 358213
        five:
        - 955
        - 0
        - 0
        - 0
        - cb43fcbaad2e
    B:
      line:
        lines:
        - 2065
        - 2065
        byte_range:
        - 438878
        - 440075
        five:
        - 1197
        - 1
        - 0
        - 0
        - ba2c870c5c33
      payload:
        lines:
        - 2065
        - 2065
        byte_range:
        - 438939
        - 440072
        five:
        - 1133
        - 0
        - 0
        - 0
        - 55746053d586
  C22.E10:
    A:
      line:
        lines:
        - 1778
        - 1778
        byte_range:
        - 358214
        - 359248
        five:
        - 1034
        - 1
        - 0
        - 0
        - 8da9e4f90171
      payload:
        lines:
        - 1778
        - 1778
        byte_range:
        - 358229
        - 359247
        five:
        - 1018
        - 0
        - 0
        - 0
        - 78b490bbc7d9
    B:
      line:
        lines:
        - 2066
        - 2066
        byte_range:
        - 440075
        - 441337
        five:
        - 1262
        - 1
        - 0
        - 0
        - 9ee3da36b9bc
      payload:
        lines:
        - 2066
        - 2066
        byte_range:
        - 440144
        - 441334
        five:
        - 1190
        - 0
        - 0
        - 0
        - b9249b3f6536
  C22.E11:
    A:
      line:
        lines:
        - 1779
        - 1779
        byte_range:
        - 359248
        - 360593
        five:
        - 1345
        - 1
        - 0
        - 0
        - a7c508cc0a04
      payload:
        lines:
        - 1779
        - 1779
        byte_range:
        - 359263
        - 360592
        five:
        - 1329
        - 0
        - 0
        - 0
        - ffcc3821a8e9
    B:
      line:
        lines:
        - 2067
        - 2067
        byte_range:
        - 441337
        - 442935
        five:
        - 1598
        - 1
        - 0
        - 0
        - 9ab314c620e7
      payload:
        lines:
        - 2067
        - 2067
        byte_range:
        - 441405
        - 442932
        five:
        - 1527
        - 0
        - 0
        - 0
        - 5fe3b38e440b
  C22.E12:
    A:
      line:
        lines:
        - 1780
        - 1780
        byte_range:
        - 360593
        - 362560
        five:
        - 1967
        - 1
        - 0
        - 0
        - 7f6ce1e7e9f9
      payload:
        lines:
        - 1780
        - 1780
        byte_range:
        - 360608
        - 362559
        five:
        - 1951
        - 0
        - 0
        - 0
        - 9a6e0a4c7141
    B:
      line:
        lines:
        - 2068
        - 2068
        byte_range:
        - 442935
        - 445258
        five:
        - 2323
        - 1
        - 0
        - 0
        - 693ba55f3fbe
      payload:
        lines:
        - 2068
        - 2068
        byte_range:
        - 443003
        - 445255
        five:
        - 2252
        - 0
        - 0
        - 0
        - b143dd7074ba
  C24.E01:
    A:
      line:
        lines:
        - 1793
        - 1793
        byte_range:
        - 374954
        - 375943
        five:
        - 989
        - 1
        - 0
        - 0
        - 1b9de3b19478
      payload:
        lines:
        - 1793
        - 1793
        byte_range:
        - 374969
        - 375942
        five:
        - 973
        - 0
        - 0
        - 0
        - 75f67450c12d
    B:
      line:
        lines:
        - 2081
        - 2081
        byte_range:
        - 460236
        - 461455
        five:
        - 1219
        - 1
        - 0
        - 0
        - 973f27b34456
      payload:
        lines:
        - 2081
        - 2081
        byte_range:
        - 460289
        - 461452
        five:
        - 1163
        - 0
        - 0
        - 0
        - ca2ba0aeb884
  C24.E02:
    A:
      line:
        lines:
        - 1794
        - 1794
        byte_range:
        - 375943
        - 377024
        five:
        - 1081
        - 1
        - 0
        - 0
        - 8369ae6132b6
      payload:
        lines:
        - 1794
        - 1794
        byte_range:
        - 375958
        - 377023
        five:
        - 1065
        - 0
        - 0
        - 0
        - 1eb215a33b3e
    B:
      line:
        lines:
        - 2082
        - 2082
        byte_range:
        - 461455
        - 462743
        five:
        - 1288
        - 1
        - 0
        - 0
        - e7f60e09dc17
      payload:
        lines:
        - 2082
        - 2082
        byte_range:
        - 461518
        - 462740
        five:
        - 1222
        - 0
        - 0
        - 0
        - 8055edcdaeaa
  C24.E03:
    A:
      line:
        lines:
        - 1795
        - 1795
        byte_range:
        - 377024
        - 378105
        five:
        - 1081
        - 1
        - 0
        - 0
        - 4263899ae34f
      payload:
        lines:
        - 1795
        - 1795
        byte_range:
        - 377039
        - 378104
        five:
        - 1065
        - 0
        - 0
        - 0
        - 10fc26dc176d
    B:
      line:
        lines:
        - 2083
        - 2083
        byte_range:
        - 462743
        - 464031
        five:
        - 1288
        - 1
        - 0
        - 0
        - 0eeab06b407a
      payload:
        lines:
        - 2083
        - 2083
        byte_range:
        - 462806
        - 464028
        five:
        - 1222
        - 0
        - 0
        - 0
        - 7e01b82dc4e1
  C24.E04:
    A:
      line:
        lines:
        - 1796
        - 1796
        byte_range:
        - 378105
        - 379090
        five:
        - 985
        - 1
        - 0
        - 0
        - 0905649b0c43
      payload:
        lines:
        - 1796
        - 1796
        byte_range:
        - 378120
        - 379089
        five:
        - 969
        - 0
        - 0
        - 0
        - c2487f7ac1e6
    B:
      line:
        lines:
        - 2084
        - 2084
        byte_range:
        - 464031
        - 465225
        five:
        - 1194
        - 1
        - 0
        - 0
        - a0d31800358f
      payload:
        lines:
        - 2084
        - 2084
        byte_range:
        - 464088
        - 465222
        five:
        - 1134
        - 0
        - 0
        - 0
        - d8a310870f54
  C24.E05:
    A:
      line:
        lines:
        - 1797
        - 1797
        byte_range:
        - 379090
        - 380213
        five:
        - 1123
        - 1
        - 0
        - 0
        - a9c1a96dc7c2
      payload:
        lines:
        - 1797
        - 1797
        byte_range:
        - 379105
        - 380212
        five:
        - 1107
        - 0
        - 0
        - 0
        - c125c0076991
    B:
      line:
        lines:
        - 2085
        - 2085
        byte_range:
        - 465225
        - 466579
        five:
        - 1354
        - 1
        - 0
        - 0
        - 54500ddff3da
      payload:
        lines:
        - 2085
        - 2085
        byte_range:
        - 465282
        - 466576
        five:
        - 1294
        - 0
        - 0
        - 0
        - f0c7a3a3d2a2
  C24.E06:
    A:
      line:
        lines:
        - 1798
        - 1798
        byte_range:
        - 380213
        - 381578
        five:
        - 1365
        - 1
        - 0
        - 0
        - 8849395041ae
      payload:
        lines:
        - 1798
        - 1798
        byte_range:
        - 380228
        - 381577
        five:
        - 1349
        - 0
        - 0
        - 0
        - b3d098b9619c
    B:
      line:
        lines:
        - 2086
        - 2086
        byte_range:
        - 466579
        - 468204
        five:
        - 1625
        - 1
        - 0
        - 0
        - ba468dee7583
      payload:
        lines:
        - 2086
        - 2086
        byte_range:
        - 466640
        - 468201
        five:
        - 1561
        - 0
        - 0
        - 0
        - e0db59ba2a07
  C24.E07:
    A:
      line:
        lines:
        - 1799
        - 1799
        byte_range:
        - 381578
        - 382951
        five:
        - 1373
        - 1
        - 0
        - 0
        - c263bade9565
      payload:
        lines:
        - 1799
        - 1799
        byte_range:
        - 381593
        - 382950
        five:
        - 1357
        - 0
        - 0
        - 0
        - a0d9a2865702
    B:
      line:
        lines:
        - 2087
        - 2087
        byte_range:
        - 468204
        - 469837
        five:
        - 1633
        - 1
        - 0
        - 0
        - c5973a05f9fc
      payload:
        lines:
        - 2087
        - 2087
        byte_range:
        - 468265
        - 469834
        five:
        - 1569
        - 0
        - 0
        - 0
        - 384d114bfd8c
  C24.E08:
    A:
      line:
        lines:
        - 1800
        - 1800
        byte_range:
        - 382951
        - 384340
        five:
        - 1389
        - 1
        - 0
        - 0
        - 459de8df16b4
      payload:
        lines:
        - 1800
        - 1800
        byte_range:
        - 382966
        - 384339
        five:
        - 1373
        - 0
        - 0
        - 0
        - 1f3ebe9d0c86
    B:
      line:
        lines:
        - 2088
        - 2088
        byte_range:
        - 469837
        - 471484
        five:
        - 1647
        - 1
        - 0
        - 0
        - d56eb31e51f4
      payload:
        lines:
        - 2088
        - 2088
        byte_range:
        - 469898
        - 471481
        five:
        - 1583
        - 0
        - 0
        - 0
        - ab1384c8bd2b
  C24.E09:
    A:
      line:
        lines:
        - 1801
        - 1801
        byte_range:
        - 384340
        - 385745
        five:
        - 1405
        - 1
        - 0
        - 0
        - 862396d59ac0
      payload:
        lines:
        - 1801
        - 1801
        byte_range:
        - 384355
        - 385744
        five:
        - 1389
        - 0
        - 0
        - 0
        - f6dbee1441a1
    B:
      line:
        lines:
        - 2089
        - 2089
        byte_range:
        - 471484
        - 473147
        five:
        - 1663
        - 1
        - 0
        - 0
        - 7ac0fbd3feac
      payload:
        lines:
        - 2089
        - 2089
        byte_range:
        - 471545
        - 473144
        five:
        - 1599
        - 0
        - 0
        - 0
        - a818919e048e
  C24.E10:
    A:
      line:
        lines:
        - 1802
        - 1802
        byte_range:
        - 385745
        - 386779
        five:
        - 1034
        - 1
        - 0
        - 0
        - bac0eff24bec
      payload:
        lines:
        - 1802
        - 1802
        byte_range:
        - 385760
        - 386778
        five:
        - 1018
        - 0
        - 0
        - 0
        - e989d6489a67
    B:
      line:
        lines:
        - 2090
        - 2090
        byte_range:
        - 473147
        - 474409
        five:
        - 1262
        - 1
        - 0
        - 0
        - 598cbe95f118
      payload:
        lines:
        - 2090
        - 2090
        byte_range:
        - 473216
        - 474406
        five:
        - 1190
        - 0
        - 0
        - 0
        - a2dbed0c76dd
  C24.E11:
    A:
      line:
        lines:
        - 1803
        - 1803
        byte_range:
        - 386779
        - 388140
        five:
        - 1361
        - 1
        - 0
        - 0
        - da303441fd79
      payload:
        lines:
        - 1803
        - 1803
        byte_range:
        - 386794
        - 388139
        five:
        - 1345
        - 0
        - 0
        - 0
        - fc7b677ca838
    B:
      line:
        lines:
        - 2091
        - 2091
        byte_range:
        - 474409
        - 476023
        five:
        - 1614
        - 1
        - 0
        - 0
        - 55276f0e5e3b
      payload:
        lines:
        - 2091
        - 2091
        byte_range:
        - 474477
        - 476020
        five:
        - 1543
        - 0
        - 0
        - 0
        - fa0728ca6045
  C24.E12:
    A:
      line:
        lines:
        - 1804
        - 1804
        byte_range:
        - 388140
        - 390127
        five:
        - 1987
        - 1
        - 0
        - 0
        - 20c1f3df6774
      payload:
        lines:
        - 1804
        - 1804
        byte_range:
        - 388155
        - 390126
        five:
        - 1971
        - 0
        - 0
        - 0
        - 2d81d71bb5d8
    B:
      line:
        lines:
        - 2092
        - 2092
        byte_range:
        - 476023
        - 478366
        five:
        - 2343
        - 1
        - 0
        - 0
        - 473f769be06f
      payload:
        lines:
        - 2092
        - 2092
        byte_range:
        - 476091
        - 478363
        five:
        - 2272
        - 0
        - 0
        - 0
        - 0e3c0ffe48ed
~~~
