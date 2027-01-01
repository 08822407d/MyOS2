---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-PCIE-DPA-TPH-FIELDS-259
batch: 259
phase: 2
record_type: pcie_dpa_tph_fields_manifest
evidence_class: 固定原字节与普通给值静态推导
produced_by: gpt-6.2-sol
model_per_owner: gpt-6.2-sol / max
date: '2026-12-29'
date_timezone: Asia/Shanghai
base_snapshot: time @ a039d9803ade（短12）
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/329-kernel-pcie-dpa-tph-fields-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-LINK-TARGET-SPEED-258-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-29-pcie-link-target-speed258-reviewed-pcie-dpa-tph-fields259.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-dpa-tph-fields-259/kernel-pcie-dpa-tph-fields.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-dpa-tph-fields-259/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-dpa-tph-fields-259/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-dpa-tph-fields-259/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-dpa-tph-fields-259/kernel-pcie-dpa-tph-fields-paths.dot
- agent-workspace/conventions.md
- agent-workspace/tasks/00-gpt-task-protocol-v2.md
- agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
status: final
open_questions:
- R254-01、R255-02、R258-01、R258-02、R258-03 与三个原 D00 待独审复判。
- 活动构建、同一端口的配置实读及采用须另有原证。
signed_by: MYOS2-LEAD-002-CODEX-EXEC-119
author_task_id: 01a2c140-2ed1-7902-8939-e7c8c74ffecf
turn_id: 01a2c140-3a7d-7c51-820d-6ca12463aa4a
signed_at: '2026-12-29T18:27:06.629489+08:00'
client_model: gpt-6.2-sol
client_reasoning_effort: max
backend_attestation: UNATTESTED
subscription: existing_only
sample_return:
  ordinal: 589
  physical: 590
  utc: '2026-12-29T10:26:45.772Z'
  sha256_short12: e3dcf6a85a4d
P13:
  native: &id001
    ordinal: 599
    physical: 600
    utc: '2026-12-29T10:26:57.217Z'
    sha256_short12: d02a7e7a6fdd
  order:
  - input_tokens
  - cached_input_tokens
  - cache_write_input_tokens
  - output_tokens
  - reasoning_output_tokens
  - total_tokens
  last:
  - 445838
  - 440558
  - 0
  - 480
  - 214
  - 446318
  total:
  - 27516399
  - 27074567
  - 0
  - 61005
  - 9910
  - 27577404
  peak_native: *id001
  peak_last:
  - 445838
  - 440558
  - 0
  - 480
  - 214
  - 446318
  peak_total:
  - 27516399
  - 27074567
  - 0
  - 61005
  - 9910
  - 27577404
  context_window: 475000
sample_sha256_short12: a6e5e9f7e3c0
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
per_file_uses:
  release:
    contract:
      path: agent-workspace/lead/MYOS2-LEAD-002/329-kernel-pcie-dpa-tph-fields-contract.md
      ref: refs/heads/agent/MYOS2-LEAD-002
      version_short12: 245bc71e301a
      blob: 84c7e249d9db
      five:
      - 67376
      - 552
      - 0
      - 0
      - 5d65a10daab1
      parts:
      - lines:
        - 1
        - 458
        source_span:
          lines:
          - 1
          - 458
          byte_range:
          - 0
          - 47971
          five:
          - 47971
          - 458
          - 0
          - 0
          - e8e249170766
        return_ordinal: 128
        native_physical: 129
        utc: '2026-12-29T10:04:20.329Z'
        native_sha256_short12: dec563a68754
      - lines:
        - 459
        - 552
        source_span:
          lines:
          - 459
          - 552
          byte_range:
          - 47971
          - 67376
          five:
          - 19405
          - 94
          - 0
          - 0
          - 24afec3edabd
        return_ordinal: 135
        native_physical: 136
        utc: '2026-12-29T10:04:26.765Z'
        native_sha256_short12: 383a38e54e9f
      used_at: 执行前独立实读第329号合同
    review:
      path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-LINK-TARGET-SPEED-258-review.md
      ref: refs/heads/agent/MYOS2-LEAD-002
      version_short12: 245bc71e301a
      blob: c8d1915acd3d
      five:
      - 299826
      - 864
      - 0
      - 0
      - 1243bdaad29d
      parts:
      - lines:
        - 1
        - 320
        source_span:
          lines:
          - 1
          - 320
          byte_range:
          - 0
          - 31893
          five:
          - 31893
          - 320
          - 0
          - 0
          - b9bd8bde404c
        return_ordinal: 157
        native_physical: 158
        utc: '2026-12-29T10:04:44.966Z'
        native_sha256_short12: 86331c1b1d43
      - lines:
        - 321
        - 537
        source_span:
          lines:
          - 321
          - 537
          byte_range:
          - 31893
          - 63884
          five:
          - 31991
          - 217
          - 0
          - 0
          - 84e8a4e223ac
        return_ordinal: 162
        native_physical: 163
        utc: '2026-12-29T10:04:47.946Z'
        native_sha256_short12: 4ddc9a18ccb0
      - lines:
        - 538
        - 597
        source_span:
          lines:
          - 538
          - 597
          byte_range:
          - 63884
          - 95598
          five:
          - 31714
          - 60
          - 0
          - 0
          - d05d3fd5926b
        return_ordinal: 167
        native_physical: 168
        utc: '2026-12-29T10:04:51.348Z'
        native_sha256_short12: 761227bdf1f7
      - lines:
        - 598
        - 646
        source_span:
          lines:
          - 598
          - 646
          byte_range:
          - 95598
          - 127499
          five:
          - 31901
          - 49
          - 0
          - 0
          - 3ac181269816
        return_ordinal: 172
        native_physical: 173
        utc: '2026-12-29T10:04:54.795Z'
        native_sha256_short12: 8204a2db7746
      - lines:
        - 647
        - 694
        source_span:
          lines:
          - 647
          - 694
          byte_range:
          - 127499
          - 158925
          five:
          - 31426
          - 48
          - 0
          - 0
          - 79422079f23f
        return_ordinal: 177
        native_physical: 178
        utc: '2026-12-29T10:04:57.675Z'
        native_sha256_short12: c99ca1c71edb
      - lines:
        - 695
        - 731
        source_span:
          lines:
          - 695
          - 731
          byte_range:
          - 158925
          - 190309
          five:
          - 31384
          - 37
          - 0
          - 0
          - 210b632fb839
        return_ordinal: 182
        native_physical: 183
        utc: '2026-12-29T10:05:00.693Z'
        native_sha256_short12: 109f60727faf
      - lines:
        - 732
        - 767
        source_span:
          lines:
          - 732
          - 767
          byte_range:
          - 190309
          - 222242
          five:
          - 31933
          - 36
          - 0
          - 0
          - f36163f5f59f
        return_ordinal: 187
        native_physical: 188
        utc: '2026-12-29T10:05:03.626Z'
        native_sha256_short12: 8df31e5cee36
      - lines:
        - 768
        - 795
        source_span:
          lines:
          - 768
          - 795
          byte_range:
          - 222242
          - 253098
          five:
          - 30856
          - 28
          - 0
          - 0
          - 5512f53cd32f
        return_ordinal: 192
        native_physical: 193
        utc: '2026-12-29T10:05:06.678Z'
        native_sha256_short12: 8b9245334a7f
      - lines:
        - 796
        - 819
        source_span:
          lines:
          - 796
          - 819
          byte_range:
          - 253098
          - 285087
          five:
          - 31989
          - 24
          - 0
          - 0
          - a7391450dcb1
        return_ordinal: 197
        native_physical: 198
        utc: '2026-12-29T10:05:10.565Z'
        native_sha256_short12: eb840372c275
      - lines:
        - 820
        - 864
        source_span:
          lines:
          - 820
          - 864
          byte_range:
          - 285087
          - 299826
          five:
          - 14739
          - 45
          - 0
          - 0
          - 4c53ae74e65b
        return_ordinal: 202
        native_physical: 203
        utc: '2026-12-29T10:05:13.694Z'
        native_sha256_short12: 47fe540f884b
      used_at: 独审全文和主线采纳
    independent_report:
      path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-LINK-TARGET-SPEED-258-review.md
      version_short12: 245bc71e301a
      outer_blob: c8d1915acd3d
      inner_blob: b185d8151e59
      inner_scope_physical_lines:
      - 95
      - 864
      inner_range:
      - 4643
      - 299826
      inner_bytes: 295183
      inner_sha256_short12: 590ff8b3ff9e
      outer_occurrences: 1
      used_at: 具名独审内原件全文
    checkpoint:
      path: agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-29-pcie-link-target-speed258-reviewed-pcie-dpa-tph-fields259.md
      ref: refs/heads/agent/MYOS2-LEAD-002
      version_short12: 245bc71e301a
      blob: 67cd6f5d6e9d
      five:
      - 16135
      - 235
      - 0
      - 0
      - e8d5b5771b73
      parts:
      - lines:
        - 1
        - 235
        source_span:
          lines:
          - 1
          - 235
          byte_range:
          - 0
          - 16135
          five:
          - 16135
          - 235
          - 0
          - 0
          - e8d5b5771b73
        return_ordinal: 140
        native_physical: 141
        utc: '2026-12-29T10:04:30.221Z'
        native_sha256_short12: 0fc753346ca2
      used_at: 258 后置状态及259任务门
  interlocking_actual_outputs:
    T.case_results:
      path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-dpa-tph-fields-259/kernel-pcie-dpa-tph-fields.md
      version: EXEC-119 作者冻结
      blob: 447d06091540
      sha256_short12: cd029bcf3455
      key: 逐案表
      used_at: 真实回读二十案的给值、类型、根因与汇总
      lines:
      - 1331
      - 1352
      byte_range:
      - 29556
      - 31904
      five:
      - 2348
      - 22
      - 0
      - 0
      - 8259f287aeb8
    T.all_cells:
      path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-dpa-tph-fields-259/kernel-pcie-dpa-tph-fields.md
      version: EXEC-119 作者冻结
      blob: 447d06091540
      sha256_short12: cd029bcf3455
      key: 240 格独算
      used_at: 末清单逐格对照两图
      lines:
      - 1359
      - 1599
      byte_range:
      - 32079
      - 91276
      five:
      - 59197
      - 241
      - 0
      - 0
      - b73ae012ef82
    D.summary:
      path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-dpa-tph-fields-259/deferred-findings.yaml
      version: EXEC-119 作者冻结
      blob: 7f3d2d1d8780
      sha256_short12: 074320b57f6c
      key: 历史四数
      used_at: 冻结 156/5/109/270，旧账与历史门别记
      lines:
      - 424
      - 432
      byte_range:
      - 37459
      - 37816
      five:
      - 357
      - 9
      - 0
      - 0
      - 7c35e9651305
    D.gate:
      path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-dpa-tph-fields-259/deferred-findings.yaml
      version: EXEC-119 作者冻结
      blob: 7f3d2d1d8780
      sha256_short12: 074320b57f6c
      key: 本次 U259-01
      used_at: 按直接键检查已有首登证据
      lines:
      - 891
      - 891
      byte_range:
      - 1593105
      - 1593135
      five:
      - 30
      - 1
      - 0
      - 0
      - beb8a3ee8972
    E.all_cells:
      path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-dpa-tph-fields-259/evidence.md
      version: EXEC-119 作者冻结
      blob: 066d2b8ec11d
      sha256_short12: ac09b81a1baa
      key: 双侧 240 对
      used_at: 独立复读逐格出处、键、方向、类型和事件
      lines:
      - 2144
      - 2384
      byte_range:
      - 48551
      - 465611
      five:
      - 417060
      - 241
      - 0
      - 0
      - 7e6a56f3d3c2
    A.all_cells:
      path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-dpa-tph-fields-259/facts-and-boundaries.yaml
      version: EXEC-119 作者冻结
      blob: 0c48fcf23ad7
      sha256_short12: 41ec36f6959d
      key: 事实图当前取数
      used_at: 核全格、四案、首因与值
      lines:
      - 1
      - 1443
      byte_range:
      - 0
      - 199484
      five:
      - 199484
      - 1443
      - 0
      - 0
      - 41ec36f6959d
    B.all_cells:
      path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-dpa-tph-fields-259/kernel-pcie-dpa-tph-fields-paths.dot
      version: EXEC-119 作者冻结
      blob: 800be8cddfab
      sha256_short12: 0ca4668c7a43
      key: DOT 当前取数
      used_at: 核真箭头、两次解码、全格与四案
      lines:
      - 1
      - 1427
      byte_range:
      - 0
      - 246839
      five:
      - 246839
      - 1427
      - 0
      - 0
      - 0ca4668c7a43
    E.P6:
      path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-dpa-tph-fields-259/evidence.md
      version: EXEC-119 作者冻结
      blob: 066d2b8ec11d
      sha256_short12: ac09b81a1baa
      key: 正式与普通位置
      used_at: 按定稿重新打开源文本逐字核对
      lines:
      - 2400
      - 2673
      byte_range:
      - 513127
      - 523586
      five:
      - 10459
      - 274
      - 0
      - 126
      - f22a1f5dcc39
  startup:
    conventions:
      path: agent-workspace/conventions.md
      ref: refs/heads/agent/MYOS2-LEAD-002
      version_short12: 245bc71e301a
      blob: ca21465d1319
      key: conventions
      used_at: 唯一可写区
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
    protocol:
      path: agent-workspace/tasks/00-gpt-task-protocol-v2.md
      ref: refs/heads/agent/MYOS2-LEAD-002
      version_short12: 245bc71e301a
      blob: ebb0e304cf48
      key: protocol
      used_at: P2 引文标题
      lines:
      - 22
      - 22
      byte_range:
      - 1763
      - 1824
      five:
      - 61
      - 1
      - 0
      - 0
      - face5cd8d85d
    retry:
      path: agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md
      ref: refs/heads/agent/MYOS2-LEAD-002
      version_short12: 245bc71e301a
      blob: 2dd70d822b3b
      key: retry
      used_at: 暂态写入核回规则
      lines:
      - 74
      - 74
      byte_range:
      - 5487
      - 5776
      five:
      - 289
      - 1
      - 0
      - 0
      - 5b7332ae86e9
  canaries:
    CF.time:
      path: mykernel/scripts/options_flags.cmake
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 6019436417ad
      key: CF
      used_at: 按固定 ref 核版本
      lines:
      - 41
      - 41
      byte_range:
      - 1339
      - 1381
      five:
      - 42
      - 1
      - 0
      - 1
      - cbbe2a0a6613
    PN.time:
      path: mykernel/debug/panic.c
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 2e9d5b195559
      key: PN
      used_at: 按固定 ref 核版本
      lines:
      - 79
      - 79
      byte_range:
      - 2285
      - 2317
      five:
      - 32
      - 1
      - 0
      - 1
      - fbc05cdd7f27
  G00_receipt:
    at: '2026-12-29T18:07:05+08:00'
    status: PASS
    author_task_id: 01a2c140-2ed1-7902-8939-e7c8c74ffecf
    checked_refs:
      lead:
        full_ref: refs/heads/agent/MYOS2-LEAD-002
        short12: 245bc71e301a
        non_tree_count: 2166
      exec:
        full_ref: refs/heads/claude/dazzling-cori-q0dnyt
        short12: 27a59c9b4da0
        non_tree_count: 2878
      time:
        full_ref: refs/remotes/origin/time
        short12: a039d9803ade
        non_tree_count: 1107
      master:
        full_ref: refs/remotes/origin/master
        short12: 265f8a5a04cd
        non_tree_count: 1256
    historical_master:
      full_ref: refs/heads/master
      short12: e8e60cd19540
    opened_prs:
    - 16
    - 17
    discussion_counts:
      '16':
        issue-comments: 96
        inline-comments: 0
        reviews: 1
      '17':
        issue-comments: 519
        inline-comments: 0
        reviews: 30
    full_pagination:
      '16':
        issue-comments:
        - 96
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
        - 100
        - 100
        - 19
        - 0
        inline-comments:
        - 0
        reviews:
        - 30
        - 0
    result_absence: true
    writer_guard_free: true
    present_markers: 979
    absent_markers: 4052
    native:
      ordinal: 255
      physical: 256
      utc: '2026-12-29T10:07:05.731Z'
      sha256_short12: 3d19b93b4c11
    receipt_sha256_short12: f6a3e450db1b
read_channel: local fixed Git objects and G00 GitHub readback
rule_reading:
  entries: 28
  ruleset: MyOS2 现行 16 项、MA 1.1-r10.359 共用全文与配套、Mne 局部
  complete_segments:
  - number: 1
    ordinal: 29
    utc: '2026-12-29T10:02:33.339Z'
    short12: 5285a18548dc
    confirmed_at: '2026-12-29T18:02:37+08:00'
  - number: 2
    ordinal: 34
    utc: '2026-12-29T10:02:37.209Z'
    short12: de395433d0de
    confirmed_at: '2026-12-29T18:02:40+08:00'
  - number: 3
    ordinal: 39
    utc: '2026-12-29T10:02:40.598Z'
    short12: 41616dfff22b
    confirmed_at: '2026-12-29T18:02:44+08:00'
  - number: 4
    ordinal: 44
    utc: '2026-12-29T10:02:44.335Z'
    short12: e2c0c96f559d
    confirmed_at: '2026-12-29T18:02:48+08:00'
  - number: 5
    ordinal: 49
    utc: '2026-12-29T10:02:48.603Z'
    short12: 3edaade094d0
    confirmed_at: '2026-12-29T18:02:52+08:00'
  - number: 6
    ordinal: 54
    utc: '2026-12-29T10:02:52.020Z'
    short12: 4b7f487cfb93
    confirmed_at: '2026-12-29T18:02:55+08:00'
  - number: 7
    ordinal: 59
    utc: '2026-12-29T10:02:55.949Z'
    short12: f8b88ce42056
    confirmed_at: '2026-12-29T18:03:00+08:00'
  - number: 8
    ordinal: 64
    utc: '2026-12-29T10:03:00.614Z'
    short12: 4c1936fabc59
    confirmed_at: '2026-12-29T18:03:04+08:00'
  - number: 9
    ordinal: 69
    utc: '2026-12-29T10:03:04.033Z'
    short12: da9379efb8b6
    confirmed_at: '2026-12-29T18:03:08+08:00'
  - number: 10
    ordinal: 74
    utc: '2026-12-29T10:03:08.343Z'
    short12: 58144c0bc075
    confirmed_at: '2026-12-29T18:03:21+08:00'
  - number: 11
    ordinal: 79
    utc: '2026-12-29T10:03:21.575Z'
    short12: 9db72695465c
    confirmed_at: '2026-12-29T18:03:25+08:00'
  - number: 12
    ordinal: 84
    utc: '2026-12-29T10:03:25.144Z'
    short12: 2fad63fd5cf5
    confirmed_at: '2026-12-29T18:03:29+08:00'
  - number: 13
    ordinal: 89
    utc: '2026-12-29T10:03:29.558Z'
    short12: 00555e620968
    confirmed_at: '2026-12-29T18:03:33+08:00'
  ledger_short12: 57b542dd1117
branch_canary_quotes:
  CF.time: "\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\"
  PN.time: "\tthis_cpu = smp_processor_id();"
startup_selfcheck_quote: 2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。
retry_readback_quote: “GitHub暂态异常不因一次失败直接停工；先核远端是否已写成，再按63号间隔重试，通常首次加三次。保持expected-head/force=false；未知并行写入不覆盖。记录实际重试和回读结果，不能把工具缺失推断成没有仓库权限。”
self_check:
  verified_claims: 16
  quotes_reconfirmed: 16
  downgraded_to_inferred: 0
ordinary_source_locations: 15
current_graph_counts:
- 480
- 236
- 244
- 236
specified_sample_counts:
- 96
- 50
- 46
- 50
author_history_counts:
- 156
- 5
- 109
- 270
verification: PENDING_POST_PUBLICATION
mainline_acceptance: PENDING
write_retry_log: NOT_NEEDED_AUTHOR_LOCAL
source_limit: 阶段 2 固定源码、原字节及合同普通值。
P2_title_quote: "## P2 · 引文锚定（每条 \u005bVERIFIED] 的最低要求）"
---

# 第 259 批交付清单

20 案比较 DPA 子状态数与 TPH 表位置、原始 ST。每侧 240/118/122/118，双侧 480/236/244/236。指定四案为 C03、C09、C16、C20，双侧 96/50/46/50。正式引文 16/16/0，普通定位 15 个。

DPA 案 C19 与 TPH 案 C20 同给 0xf7ff021f。C19 得 32 个子状态，k=31 有效。C20 得 CAP 位置与 ST 原字段 2047。两类的真实取数和采用待 U259-01。第 259 批作者文档集合为空。旧五项补证交独立席，R255-02 的 40 笔独立签前公开原返仍未定位。旧账 156/5/108/269，新增 U259-01 后为 156/5/109/270。

| 成品 | 用途 |
| --- | --- |
| MANIFEST.md | 进入六件、实际作者首 G00、签前样、各件回读 |
| kernel-pcie-dpa-tph-fields.md | 20 案表、240 格第三路复算和字段解释 |
| facts-and-boundaries.yaml | A 的 240 个普通给值图格、实际顺序、首因与事件 |
| kernel-pcie-dpa-tph-fields-paths.dot | B 的分拆模型与 240 条原箭头 |
| deferred-findings.yaml | 五项补证、三组待复判、历史逐项原证、新技术门 |
| evidence.md | 两定稿图的实际 240 对、P2 槽、普通短窗与三版原证 |

作者阶段签前取样从本人当前原生返回与计量登记。A 初算 240，B 初算 240。定稿后 COMPARE 480、FIRST 96、D/T/E/M 各独立 96，冻后合计 960。B 首次独读在 C08 的 CAP 窗记录漏列 B 的取用，私有阶段据实保全；补取与签署后的当前 B 才供跨件消费。重复各样相同数值属于两张固定图的同四案读取，各实际原生时序仍单列。

## 已冻成品回读与阶段时序

~~~yaml
finished:
  "T": {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-dpa-tph-fields-259/kernel-pcie-dpa-tph-fields.md","name":"kernel-pcie-dpa-tph-fields.md","version":"259 本作者冻结","blob":"447d06091540","five":[138658,1609,0,0,"cd029bcf3455"],"whole":{"lines":[1,1609],"byte_range":[0,138658],"five":[138658,1609,0,0,"cd029bcf3455"]},"last_physical_line":{"lines":[1609,1609],"byte_range":[138654,138658],"five":[4,1,0,0,"73168a66b6a2"]}}
  "A": {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-dpa-tph-fields-259/facts-and-boundaries.yaml","name":"facts-and-boundaries.yaml","version":"259 本作者冻结","blob":"0c48fcf23ad7","five":[199484,1443,0,0,"41ec36f6959d"],"whole":{"lines":[1,1443],"byte_range":[0,199484],"five":[199484,1443,0,0,"41ec36f6959d"]},"last_physical_line":{"lines":[1443,1443],"byte_range":[198278,199484],"five":[1206,1,0,0,"2c85171706b5"]}}
  "B": {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-dpa-tph-fields-259/kernel-pcie-dpa-tph-fields-paths.dot","name":"kernel-pcie-dpa-tph-fields-paths.dot","version":"259 本作者冻结","blob":"800be8cddfab","five":[246839,1427,0,0,"0ca4668c7a43"],"whole":{"lines":[1,1427],"byte_range":[0,246839],"five":[246839,1427,0,0,"0ca4668c7a43"]},"last_physical_line":{"lines":[1427,1427],"byte_range":[246837,246839],"five":[2,1,0,0,"412ca345ccf7"]}}
  "D": {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-dpa-tph-fields-259/deferred-findings.yaml","name":"deferred-findings.yaml","version":"259 本作者冻结","blob":"7f3d2d1d8780","five":[4441416,1515,0,0,"074320b57f6c"],"whole":{"lines":[1,1515],"byte_range":[0,4441416],"five":[4441416,1515,0,0,"074320b57f6c"]},"last_physical_line":{"lines":[1515,1515],"byte_range":[4394649,4441416],"five":[46767,1,0,0,"f12b75a1a1a9"]}}
  "E": {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-dpa-tph-fields-259/evidence.md","name":"evidence.md","version":"259 本作者冻结","blob":"066d2b8ec11d","five":[550777,3900,0,126,"ac09b81a1baa"],"whole":{"lines":[1,3900],"byte_range":[0,550777],"five":[550777,3900,0,126,"ac09b81a1baa"]},"last_physical_line":{"lines":[3900,3900],"byte_range":[550773,550777],"five":[4,1,0,0,"73168a66b6a2"]}}
stages:
  "A": {"signed_at":"2026-12-29T18:11:38.342194+08:00","sample_return":{"ordinal":320,"physical":321,"utc":"2026-12-29T10:11:34.555Z","sha256_short12":"c8dcdcddb021"},"actual_samples":240,"sample_sha256_short12":"53d266a96c37","P13":{"native":{"ordinal":321,"physical":322,"utc":"2026-12-29T10:11:34.555Z","sha256_short12":"13b932a845ca"},"order":["input_tokens","cached_input_tokens","cache_write_input_tokens","output_tokens","reasoning_output_tokens","total_tokens"],"last":[385683,385574,0,44,0,385727],"total":[11952031,11565627,0,20373,3530,11972404],"peak_native":{"ordinal":321,"physical":322,"utc":"2026-12-29T10:11:34.555Z","sha256_short12":"13b932a845ca"},"peak_last":[385683,385574,0,44,0,385727],"peak_total":[11952031,11565627,0,20373,3530,11972404],"context_window":475000}}
  "B": {"signed_at":"2026-12-29T18:11:58.949926+08:00","sample_return":{"ordinal":339,"physical":340,"utc":"2026-12-29T10:11:55.116Z","sha256_short12":"73c8ce9b92c3"},"actual_samples":240,"sample_sha256_short12":"00edee7e4fbc","P13":{"native":{"ordinal":340,"physical":341,"utc":"2026-12-29T10:11:55.116Z","sha256_short12":"832ea00d11cc"},"order":["input_tokens","cached_input_tokens","cache_write_input_tokens","output_tokens","reasoning_output_tokens","total_tokens"],"last":[387068,386037,0,529,238,387597],"total":[13111021,12723189,0,21092,3768,13132113],"peak_native":{"ordinal":340,"physical":341,"utc":"2026-12-29T10:11:55.116Z","sha256_short12":"832ea00d11cc"},"peak_last":[387068,386037,0,529,238,387597],"peak_total":[13111021,12723189,0,21092,3768,13132113],"context_window":475000}}
  "COMPARE": {"signed_at":"2026-12-29T18:12:25.080413+08:00","sample_return":{"ordinal":344,"physical":345,"utc":"2026-12-29T10:11:59.154Z","sha256_short12":"bb0fbe5f7ac5"},"actual_samples":480,"sample_sha256_short12":"4b9fdf78d2c6","P13":{"native":{"ordinal":345,"physical":346,"utc":"2026-12-29T10:11:59.154Z","sha256_short12":"61f34c0979f1"},"order":["input_tokens","cached_input_tokens","cache_write_input_tokens","output_tokens","reasoning_output_tokens","total_tokens"],"last":[387855,387065,0,104,0,387959],"total":[13498876,13110254,0,21196,3768,13520072],"peak_native":{"ordinal":345,"physical":346,"utc":"2026-12-29T10:11:59.154Z","sha256_short12":"61f34c0979f1"},"peak_last":[387855,387065,0,104,0,387959],"peak_total":[13498876,13110254,0,21196,3768,13520072],"context_window":475000}}
  "FIRST": {"signed_at":"2026-12-29T18:24:04.127905+08:00","sample_return":{"ordinal":464,"physical":465,"utc":"2026-12-29T10:20:46.632Z","sha256_short12":"cd8500524159"},"actual_samples":96,"sample_sha256_short12":"9bcaae8f6776","P13":{"native":{"ordinal":535,"physical":536,"utc":"2026-12-29T10:23:53.339Z","sha256_short12":"21f09061e7d3"},"order":["input_tokens","cached_input_tokens","cache_write_input_tokens","output_tokens","reasoning_output_tokens","total_tokens"],"last":[435697,435250,0,312,53,436009],"total":[23559330,23127700,0,52865,8228,23612195],"peak_native":{"ordinal":535,"physical":536,"utc":"2026-12-29T10:23:53.339Z","sha256_short12":"21f09061e7d3"},"peak_last":[435697,435250,0,312,53,436009],"peak_total":[23559330,23127700,0,52865,8228,23612195],"context_window":475000}}
  "D": {"signed_at":"2026-12-29T18:24:14.764555+08:00","sample_return":{"ordinal":541,"physical":542,"utc":"2026-12-29T10:24:04.201Z","sha256_short12":"0d5dbbe81ee0"},"actual_samples":96,"sample_sha256_short12":"9bcaae8f6776","P13":{"native":{"ordinal":542,"physical":543,"utc":"2026-12-29T10:24:04.201Z","sha256_short12":"0156d3c13723"},"order":["input_tokens","cached_input_tokens","cache_write_input_tokens","output_tokens","reasoning_output_tokens","total_tokens"],"last":[437507,435694,0,412,65,437919],"total":[23996837,23563394,0,53277,8293,24050114],"peak_native":{"ordinal":542,"physical":543,"utc":"2026-12-29T10:24:04.201Z","sha256_short12":"0156d3c13723"},"peak_last":[437507,435694,0,412,65,437919],"peak_total":[23996837,23563394,0,53277,8293,24050114],"context_window":475000}}
  "T": {"signed_at":"2026-12-29T18:24:34.508260+08:00","sample_return":{"ordinal":558,"physical":559,"utc":"2026-12-29T10:24:21.580Z","sha256_short12":"b7ad0dc099a1"},"actual_samples":96,"sample_sha256_short12":"9bcaae8f6776","P13":{"native":{"ordinal":559,"physical":560,"utc":"2026-12-29T10:24:21.580Z","sha256_short12":"c31954fda25b"},"order":["input_tokens","cached_input_tokens","cache_write_input_tokens","output_tokens","reasoning_output_tokens","total_tokens"],"last":[438569,438460,0,45,0,438614],"total":[25311916,24877402,0,53736,8541,25365652],"peak_native":{"ordinal":559,"physical":560,"utc":"2026-12-29T10:24:21.580Z","sha256_short12":"c31954fda25b"},"peak_last":[438569,438460,0,45,0,438614],"peak_total":[25311916,24877402,0,53736,8541,25365652],"context_window":475000}}
  "E": {"signed_at":"2026-12-29T18:26:45.431229+08:00","sample_return":{"ordinal":575,"physical":576,"utc":"2026-12-29T10:24:48.075Z","sha256_short12":"f1a685f698d9"},"actual_samples":96,"sample_sha256_short12":"ce71662b8014","P13":{"native":{"ordinal":583,"physical":584,"utc":"2026-12-29T10:25:00.194Z","sha256_short12":"572f28e7c625"},"order":["input_tokens","cached_input_tokens","cache_write_input_tokens","output_tokens","reasoning_output_tokens","total_tokens"],"last":[439998,439381,0,502,339,440500],"total":[26630000,26194014,0,55357,9465,26685357],"peak_native":{"ordinal":583,"physical":584,"utc":"2026-12-29T10:25:00.194Z","sha256_short12":"572f28e7c625"},"peak_last":[439998,439381,0,502,339,440500],"peak_total":[26630000,26194014,0,55357,9465,26685357],"context_window":475000}}
  "M": {"signed_at":"2026-12-29T18:27:06.629489+08:00","sample_return":{"ordinal":589,"physical":590,"utc":"2026-12-29T10:26:45.772Z","sha256_short12":"e3dcf6a85a4d"},"actual_samples":96,"sample_sha256_short12":"a6e5e9f7e3c0","P13":{"native":{"ordinal":599,"physical":600,"utc":"2026-12-29T10:26:57.217Z","sha256_short12":"d02a7e7a6fdd"},"order":["input_tokens","cached_input_tokens","cache_write_input_tokens","output_tokens","reasoning_output_tokens","total_tokens"],"last":[445838,440558,0,480,214,446318],"total":[27516399,27074567,0,61005,9910,27577404],"peak_native":{"ordinal":599,"physical":600,"utc":"2026-12-29T10:26:57.217Z","sha256_short12":"d02a7e7a6fdd"},"peak_last":[445838,440558,0,480,214,446318],"peak_total":[27516399,27074567,0,61005,9910,27577404],"context_window":475000}}
~~~

完整本地 P9、内核运行、编译、预处理、链接、Graphviz、模拟、实机、真实 I/O、安全测试均为 NOT_RUN。实际 G04 待本成果发表后的同作者另轮回读。
