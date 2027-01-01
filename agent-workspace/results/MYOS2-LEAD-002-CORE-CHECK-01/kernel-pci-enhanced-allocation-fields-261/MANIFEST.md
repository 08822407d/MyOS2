---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-PCI-ENHANCED-ALLOCATION-FIELDS-261
batch: 261
phase: 2
produced_by: gpt-6.2-sol
model_per_owner: gpt-6.2-sol / max
date: '2027-01-01'
date_timezone: Asia/Shanghai
base_snapshot: time @ a039d9803ade（短12）
status: final
evidence_class: 固定源码及发布原字节、给定普通值与据此求得的独立计算
open_questions:
- 活动构建、同一功能的 EA 实读与实际资源采用待证。
authored_by: MYOS2-LEAD-002-CODEX-EXEC-121
author_task_id: 01a2cd23-34fa-7e90-925b-b3d4a0b65d70
client_reasoning_effort: max
backend_attestation: UNATTESTED
author_subscription: existing_only
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
record_type: ea_261_author_manifest
inputs_read:
- agent-workspace/conventions.md
- agent-workspace/tasks/00-gpt-task-protocol-v2.md
- agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md
- agent-workspace/lead/MYOS2-LEAD-002/331-kernel-pci-enhanced-allocation-fields-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-IDENTIFY-CHS-ROUTING-260-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-29-ata-identify-chs-routing260-reviewed-pci-enhanced-allocation-fields261.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-enhanced-allocation-fields-261/kernel-pci-enhanced-allocation-fields.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-enhanced-allocation-fields-261/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-enhanced-allocation-fields-261/kernel-pci-enhanced-allocation-fields-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-enhanced-allocation-fields-261/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-enhanced-allocation-fields-261/evidence.md
author_model:
  client: gpt-6.2-sol / max
  backend: UNATTESTED
  subscription: EXISTING_ONLY
  mainline_visible_at_dispatch: gpt-6.3-astra / max
  mainline_binding: X19
G00:
  capture: '2027-01-01T01:29:11+08:00'
  proof_sha256_short12: 54525cb5a1c4
  refs_short12:
    lead: 1847ed96246d
    exec: addbf1b71ada
    time: a039d9803ade
    master: 265f8a5a04cd
    historical_master: e8e60cd19540
  PR_16:
    counts:
      issue-comments: 98
      inline-comments: 0
      reviews: 1
    pages:
      issue-comments:
      - 98
      - 0
      inline-comments:
      - 0
      reviews:
      - 1
      - 0
  PR_17:
    counts:
      issue-comments: 523
      inline-comments: 0
      reviews: 30
    pages:
      issue-comments:
      - 100
      - 100
      - 100
      - 100
      - 100
      - 23
      - 0
      inline-comments:
      - 0
      reviews:
      - 30
      - 0
  matching_positive: 991
  confirmed_absent: 4245
  prior_discussion_unchanged: true
  target_empty: true
  publisher_lock_free: true
  source_trees_clean:
  - lead
  - exec
  - time
  - master
author_actual_reading:
  rules_count: 28
  rules_returns: 13
  fixed_release_returns: 14
  ledgers_sha256_short12:
    rules: 38a26bfe91db
    published: 82b2905948d0
  rules_ranges:
  - k: 1
    ordinal: 40
    returned_at: '2026-12-31T17:26:21.796Z'
    confirmed_at: '2027-01-01T01:26:24+08:00'
    part_sha256_short12: 57de062abb8a
  - k: 2
    ordinal: 45
    returned_at: '2026-12-31T17:26:24.092Z'
    confirmed_at: '2027-01-01T01:26:26+08:00'
    part_sha256_short12: 113817779d4a
  - k: 3
    ordinal: 50
    returned_at: '2026-12-31T17:26:26.201Z'
    confirmed_at: '2027-01-01T01:26:28+08:00'
    part_sha256_short12: a65bca4ea620
  - k: 4
    ordinal: 55
    returned_at: '2026-12-31T17:26:28.547Z'
    confirmed_at: '2027-01-01T01:26:30+08:00'
    part_sha256_short12: d3dd24c5cfc8
  - k: 5
    ordinal: 60
    returned_at: '2026-12-31T17:26:30.653Z'
    confirmed_at: '2027-01-01T01:26:34+08:00'
    part_sha256_short12: 93ca118e8bfa
  - k: 6
    ordinal: 65
    returned_at: '2026-12-31T17:26:34.221Z'
    confirmed_at: '2027-01-01T01:26:36+08:00'
    part_sha256_short12: df8ceece301a
  - k: 7
    ordinal: 70
    returned_at: '2026-12-31T17:26:36.707Z'
    confirmed_at: '2027-01-01T01:26:39+08:00'
    part_sha256_short12: 3f7345edbfef
  - k: 8
    ordinal: 75
    returned_at: '2026-12-31T17:26:39.066Z'
    confirmed_at: '2027-01-01T01:26:41+08:00'
    part_sha256_short12: 22c1c32b7fc4
  - k: 9
    ordinal: 80
    returned_at: '2026-12-31T17:26:41.612Z'
    confirmed_at: '2027-01-01T01:26:44+08:00'
    part_sha256_short12: d12b5d391ec1
  - k: 10
    ordinal: 85
    returned_at: '2026-12-31T17:26:44.055Z'
    confirmed_at: '2027-01-01T01:26:46+08:00'
    part_sha256_short12: 5c35e1bdd752
  - k: 11
    ordinal: 90
    returned_at: '2026-12-31T17:26:46.422Z'
    confirmed_at: '2027-01-01T01:26:48+08:00'
    part_sha256_short12: 8c97fc9a2c51
  - k: 12
    ordinal: 95
    returned_at: '2026-12-31T17:26:48.913Z'
    confirmed_at: '2027-01-01T01:26:51+08:00'
    part_sha256_short12: 3527453bb60d
  - k: 13
    ordinal: 100
    returned_at: '2026-12-31T17:26:51.294Z'
    confirmed_at: '2027-01-01T01:26:53+08:00'
    part_sha256_short12: 256d3a1678d6
  release_ranges:
  - segment: 1
    source: contract
    line_range:
    - 1
    - 312
    ordinal: 135
    returned_at: '2026-12-31T17:27:32.254Z'
    bytes: 38926
    confirmed_at: '2027-01-01T01:27:34+08:00'
    part_sha256_short12: 6264f89beef4
  - segment: 2
    source: contract
    line_range:
    - 313
    - 404
    ordinal: 140
    returned_at: '2026-12-31T17:27:34.649Z'
    bytes: 38564
    confirmed_at: '2027-01-01T01:27:37+08:00'
    part_sha256_short12: 56b88c00790f
  - segment: 3
    source: contract
    line_range:
    - 405
    - 474
    ordinal: 145
    returned_at: '2026-12-31T17:27:37.228Z'
    bytes: 27769
    confirmed_at: '2027-01-01T01:27:41+08:00'
    part_sha256_short12: c16016dd3a62
  - segment: 4
    source: review
    line_range:
    - 1
    - 373
    ordinal: 152
    returned_at: '2026-12-31T17:27:41.820Z'
    bytes: 38938
    confirmed_at: '2027-01-01T01:27:44+08:00'
    part_sha256_short12: 45175465cba9
  - segment: 5
    source: review
    line_range:
    - 374
    - 621
    ordinal: 157
    returned_at: '2026-12-31T17:27:44.324Z'
    bytes: 38771
    confirmed_at: '2027-01-01T01:27:47+08:00'
    part_sha256_short12: 263eb12f7d2e
  - segment: 6
    source: review
    line_range:
    - 622
    - 782
    ordinal: 162
    returned_at: '2026-12-31T17:27:47.990Z'
    bytes: 38999
    confirmed_at: '2027-01-01T01:27:50+08:00'
    part_sha256_short12: 416e71ea3035
  - segment: 7
    source: review
    line_range:
    - 783
    - 839
    ordinal: 167
    returned_at: '2026-12-31T17:27:50.703Z'
    bytes: 38928
    confirmed_at: '2027-01-01T01:27:53+08:00'
    part_sha256_short12: 270521cc062d
  - segment: 8
    source: review
    line_range:
    - 840
    - 895
    ordinal: 172
    returned_at: '2026-12-31T17:27:53.143Z'
    bytes: 38710
    confirmed_at: '2027-01-01T01:27:55+08:00'
    part_sha256_short12: d259c27354bd
  - segment: 9
    source: review
    line_range:
    - 896
    - 943
    ordinal: 177
    returned_at: '2026-12-31T17:27:55.978Z'
    bytes: 38654
    confirmed_at: '2027-01-01T01:27:58+08:00'
    part_sha256_short12: c190cc898695
  - segment: 10
    source: review
    line_range:
    - 944
    - 986
    ordinal: 182
    returned_at: '2026-12-31T17:27:58.431Z'
    bytes: 38231
    confirmed_at: '2027-01-01T01:28:02+08:00'
    part_sha256_short12: bc5bf6144ee9
  - segment: 11
    source: review
    line_range:
    - 987
    - 1024
    ordinal: 187
    returned_at: '2026-12-31T17:28:02.300Z'
    bytes: 38752
    confirmed_at: '2027-01-01T01:28:05+08:00'
    part_sha256_short12: c337813b5fec
  - segment: 12
    source: review
    line_range:
    - 1025
    - 1050
    ordinal: 192
    returned_at: '2026-12-31T17:28:05.308Z'
    bytes: 37737
    confirmed_at: '2027-01-01T01:28:07+08:00'
    part_sha256_short12: 4ef39f236782
  - segment: 13
    source: review
    line_range:
    - 1051
    - 1100
    ordinal: 197
    returned_at: '2026-12-31T17:28:07.849Z'
    bytes: 21203
    confirmed_at: '2027-01-01T01:28:11+08:00'
    part_sha256_short12: 65a8604c4b24
  - segment: 14
    source: checkpoint
    line_range:
    - 1
    - 236
    ordinal: 202
    returned_at: '2026-12-31T17:28:11.052Z'
    bytes: 17631
    confirmed_at: '2027-01-01T01:28:13+08:00'
    part_sha256_short12: 263aa19771e7
  published:
    contract:
      path: agent-workspace/lead/MYOS2-LEAD-002/331-kernel-pci-enhanced-allocation-fields-contract.md
      ref: refs/heads/agent/MYOS2-LEAD-002
      commit: 1847ed96246d
      blob: 0e7aedd3c43f
      range:
        source: 1847ed96246d:0e7aedd3c43f
        lines:
        - 1
        - 474
        bytes:
        - 0
        - 105259
        five:
        - 105259
        - 474
        - 0
        - 0
        - 7bfb966113aa
      read_segments:
      - 1
      - 2
      - 3
    review:
      path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-IDENTIFY-CHS-ROUTING-260-review.md
      ref: refs/heads/agent/MYOS2-LEAD-002
      commit: 1847ed96246d
      blob: 71cd82e50906
      range:
        source: 1847ed96246d:71cd82e50906
        lines:
        - 1
        - 1100
        bytes:
        - 0
        - 368923
        five:
        - 368923
        - 1100
        - 0
        - 0
        - 13a54f20645f
      read_segments:
      - 4
      - 5
      - 6
      - 7
      - 8
      - 9
      - 10
      - 11
      - 12
      - 13
    checkpoint:
      path: agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-29-ata-identify-chs-routing260-reviewed-pci-enhanced-allocation-fields261.md
      ref: refs/heads/agent/MYOS2-LEAD-002
      commit: 1847ed96246d
      blob: b27de936fa95
      range:
        source: 1847ed96246d:b27de936fa95
        lines:
        - 1
        - 236
        bytes:
        - 0
        - 17631
        five:
        - 17631
        - 236
        - 0
        - 0
        - 263aa19771e7
      read_segments:
      - 14
  embedded_260_signed_review:
    line_delta: 95
    begin_byte: 4796
    blob: 00e234d71bd9
    five:
    - 364127
    - 1005
    - 0
    - 0
    - 54f6ac215763
    physical:
      source: 1847ed96246d:71cd82e50906
      lines:
      - 96
      - 1100
      bytes:
      - 4796
      - 368923
      five:
      - 364127
      - 1005
      - 0
      - 0
      - 54f6ac215763
    signed_by: MYOS2-LEAD-002-CODEX-REVIEW-260
    identity: 01a2c1bb-6ec1-75c1-8c57-453ecac208ab
    turn: 01a2c1bb-78f3-7343-a0b1-b586f614c132
three_original_start_rules:
  conventions:
    path: agent-workspace/conventions.md
    ref: refs/heads/agent/MYOS2-LEAD-002
    commit: 1847ed96246d
    blob: ca21465d1319
    range:
      lines:
      - 6
      - 6
      bytes:
      - 264
      - 460
      five:
      - 196
      - 1
      - 0
      - 0
      - 35a326e1d050
    use: 唯一可写区和开工自检
  protocol:
    path: agent-workspace/tasks/00-gpt-task-protocol-v2.md
    ref: refs/heads/agent/MYOS2-LEAD-002
    commit: 1847ed96246d
    blob: ebb0e304cf48
    range:
      lines:
      - 22
      - 22
      bytes:
      - 1763
      - 1824
      five:
      - 61
      - 1
      - 0
      - 0
      - face5cd8d85d
    use: P2 正式标题
  retry:
    path: agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md
    ref: refs/heads/agent/MYOS2-LEAD-002
    commit: 1847ed96246d
    blob: 2dd70d822b3b
    range:
      lines:
      - 74
      - 74
      bytes:
      - 5487
      - 5776
      five:
      - 289
      - 1
      - 0
      - 0
      - 5b7332ae86e9
    use: 暂态重试与原地回读
final_five:
  T:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-enhanced-allocation-fields-261/kernel-pci-enhanced-allocation-fields.md
    publication: 作者冻结原字，发表版本待主线 G04
    blob: 0bd41485159d
    whole_five:
    - 31823
    - 896
    - 0
    - 0
    - 1a3fabce9027
    line_count: 896
    consumed_rows:
      cases:
        lines:
        - 803
        - 803
        bytes:
        - 20936
        - 20958
        five:
        - 22
        - 1
        - 0
        - 0
        - 42fd81a387d7
      edges:
        lines:
        - 857
        - 857
        bytes:
        - 26203
        - 26246
        five:
        - 43
        - 1
        - 0
        - 0
        - 6db650357966
      limits:
        lines:
        - 892
        - 892
        bytes:
        - 30820
        - 30851
        five:
        - 31
        - 1
        - 0
        - 0
        - 7744ec448be8
  A:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-enhanced-allocation-fields-261/facts-and-boundaries.yaml
    publication: 作者冻结原字，发表版本待主线 G04
    blob: 9f061edb1190
    whole_five:
    - 423014
    - 822
    - 0
    - 0
    - c147fe7c966f
    line_count: 822
    consumed_rows:
      cells:
        lines:
        - 552
        - 815
        bytes:
        - 41282
        - 421943
        five:
        - 380661
        - 264
        - 0
        - 0
        - 58efecd47ef5
      inputs:
        lines:
        - 529
        - 550
        bytes:
        - 11495
        - 41275
        five:
        - 29780
        - 22
        - 0
        - 0
        - c513c2c78c66
      totals:
        heading:
          line: 816
          bytes:
          - 421943
          - 421957
          five:
          - 14
          - 1
          - 0
          - 0
          - aa74647cd72f
          payload_bytes:
          - 421943
          - 421956
          payload_five:
          - 13
          - 0
          - 0
          - 0
          - a02a89c71786
        all:
          line: 817
          bytes:
          - 421957
          - 421983
          five:
          - 26
          - 1
          - 0
          - 0
          - 74ab50c9b82e
          payload_bytes:
          - 421966
          - 421982
          payload_five:
          - 16
          - 0
          - 0
          - 0
          - 5d811ac23e83
        selected:
          line: 818
          bytes:
          - 421983
          - 422011
          five:
          - 28
          - 1
          - 0
          - 0
          - 223b806ef2a3
          payload_bytes:
          - 421997
          - 422010
          payload_five:
          - 13
          - 0
          - 0
          - 0
          - 4a3123fcd450
        cases:
          line: 819
          bytes:
          - 422011
          - 422429
          five:
          - 418
          - 1
          - 0
          - 0
          - 0a8898bf1097
          payload_bytes:
          - 422022
          - 422428
          payload_five:
          - 406
          - 0
          - 0
          - 0
          - f181062f137b
        edges:
          line: 820
          bytes:
          - 422429
          - 422671
          five:
          - 242
          - 1
          - 0
          - 0
          - 3d3a77020caf
          payload_bytes:
          - 422440
          - 422670
          payload_five:
          - 230
          - 0
          - 0
          - 0
          - d3b9f6578538
        absence_roots:
          line: 821
          bytes:
          - 422671
          - 422941
          five:
          - 270
          - 1
          - 0
          - 0
          - c19454fc9a1f
          payload_bytes:
          - 422690
          - 422940
          payload_five:
          - 250
          - 0
          - 0
          - 0
          - 203587eaff4c
        attempted_reads:
          line: 822
          bytes:
          - 422941
          - 423014
          five:
          - 73
          - 1
          - 0
          - 0
          - 9c9e6a0516e4
          payload_bytes:
          - 422962
          - 423013
          payload_five:
          - 51
          - 0
          - 0
          - 0
          - 5850cee03c5b
  B:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-enhanced-allocation-fields-261/kernel-pci-enhanced-allocation-fields-paths.dot
    publication: 作者冻结原字，发表版本待主线 G04
    blob: 47709ba5c8e0
    whole_five:
    - 597212
    - 971
    - 0
    - 0
    - 4055e2856394
    line_count: 971
    consumed_rows:
      cells:
        lines:
        - 706
        - 969
        bytes:
        - 54161
        - 596033
        five:
        - 541872
        - 264
        - 0
        - 0
        - 8a6630150434
      inputs:
        lines:
        - 530
        - 705
        bytes:
        - 13222
        - 54161
        five:
        - 40939
        - 176
        - 0
        - 0
        - 60375e29acb8
      totals:
        final_counts:
          line: 970
          bytes:
          - 596033
          - 597210
          five:
          - 1177
          - 1
          - 0
          - 0
          - 0327fe4d487a
          payload_bytes:
          - 596055
          - 597207
          payload_five:
          - 1152
          - 0
          - 0
          - 0
          - d9d389459011
  D:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-enhanced-allocation-fields-261/deferred-findings.yaml
    publication: 作者冻结原字，发表版本待主线 G04
    blob: 6cf9cb1fdc73
    whole_five:
    - 4335644
    - 1301
    - 0
    - 0
    - 53221b5be0cb
    line_count: 1301
    consumed_rows:
      author_total:
        lines:
        - 362
        - 362
        bytes:
        - 36138
        - 36174
        five:
        - 36
        - 1
        - 0
        - 0
        - a6c6c49a459a
      first_gate:
        lines:
        - 1093
        - 1093
        bytes:
        - 1521042
        - 1521072
        five:
        - 30
        - 1
        - 0
        - 0
        - beb8a3ee8972
      members:
        lines:
        - 817
        - 817
        bytes:
        - 128835
        - 128853
        five:
        - 18
        - 1
        - 0
        - 0
        - 7c1a5a383b00
      old_technical:
        lines:
        - 982
        - 982
        bytes:
        - 563086
        - 563107
        five:
        - 21
        - 1
        - 0
        - 0
        - f5446eb29065
      periods:
        lines:
        - 1283
        - 1283
        bytes:
        - 3849098
        - 3849122
        five:
        - 24
        - 1
        - 0
        - 0
        - 67c07951cde0
      graphs:
        lines:
        - 1204
        - 1204
        bytes:
        - 2669985
        - 2670006
        five:
        - 21
        - 1
        - 0
        - 0
        - 308926a8749b
      D00:
        lines:
        - 1149
        - 1149
        bytes:
        - 2592497
        - 2592509
        five:
        - 12
        - 1
        - 0
        - 0
        - 523a4e2143c5
  E:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-enhanced-allocation-fields-261/evidence.md
    publication: 作者冻结原字，发表版本待主线 G04
    blob: a8b32ff16571
    whole_five:
    - 522789
    - 2918
    - 0
    - 309
    - 95280b71ab66
    line_count: 2918
    consumed_rows:
      quotes:
        lines:
        - 2045
        - 2045
        bytes:
        - 44614
        - 44645
        five:
        - 31
        - 1
        - 0
        - 0
        - 0dc235e95ad8
      ordinary:
        lines:
        - 2180
        - 2180
        bytes:
        - 48638
        - 48666
        five:
        - 28
        - 1
        - 0
        - 0
        - df3541c28885
      all:
        lines:
        - 2511
        - 2511
        bytes:
        - 70895
        - 70935
        five:
        - 40
        - 1
        - 0
        - 0
        - bf442931dcc2
      repairs:
        lines:
        - 2916
        - 2916
        bytes:
        - 521942
        - 521973
        five:
        - 31
        - 1
        - 0
        - 0
        - 1bf2365da341
actual_stage_signatures_before_M:
  A:
    stage: A
    signed_by: MYOS2-LEAD-002-CODEX-EXEC-121
    author_task_id: 01a2cd23-34fa-7e90-925b-b3d4a0b65d70
    turn_id: 01a2cd23-3d8c-75d0-acc8-38529ac7e307
    client_model: gpt-6.2-sol
    client_reasoning_effort: max
    backend_attestation: UNATTESTED
    signed_at: '2027-01-01T01:34:07.899939+08:00'
    sample_return:
      ordinal: 375
      physical: 376
      utc: '2026-12-31T17:33:59.876Z'
      sha256_short12: 7900711c713a
    sample_sha256_short12: 593d0e53f381
    totals:
      A:
      - 264
      - 188
      - 76
      - 188
    used:
      A:
        path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-enhanced-allocation-fields-261/facts-and-boundaries.yaml
        blob: 9f061edb1190
        five:
        - 423014
        - 822
        - 0
        - 0
        - c147fe7c966f
    P13:
      native:
        ordinal: 381
        physical: 382
        utc: '2026-12-31T17:34:02.319Z'
        sha256_short12: 543d2b423fc0
      order:
      - input_tokens
      - cached_input_tokens
      - cache_write_input_tokens
      - output_tokens
      - reasoning_output_tokens
      - total_tokens
      last:
      - 414020
      - 408921
      - 0
      - 76
      - 0
      - 414096
      total:
      - 15079900
      - 14664323
      - 0
      - 26306
      - 3700
      - 15106206
      peak_native:
        ordinal: 381
        physical: 382
        utc: '2026-12-31T17:34:02.319Z'
        sha256_short12: 543d2b423fc0
      peak_last:
      - 414020
      - 408921
      - 0
      - 76
      - 0
      - 414096
      peak_total:
      - 15079900
      - 14664323
      - 0
      - 26306
      - 3700
      - 15106206
      context_window: 475000
    normalized_signature_short12: f0b52f09440d
    signature_file_short12: 6a9b74ac0619
  B:
    stage: B
    signed_by: MYOS2-LEAD-002-CODEX-EXEC-121
    author_task_id: 01a2cd23-34fa-7e90-925b-b3d4a0b65d70
    turn_id: 01a2cd23-3d8c-75d0-acc8-38529ac7e307
    client_model: gpt-6.2-sol
    client_reasoning_effort: max
    backend_attestation: UNATTESTED
    signed_at: '2027-01-01T01:34:15.013717+08:00'
    sample_return:
      ordinal: 394
      physical: 395
      utc: '2026-12-31T17:34:12.685Z'
      sha256_short12: d752e6a4f8ed
    sample_sha256_short12: 5c3b95516752
    totals:
      B:
      - 264
      - 188
      - 76
      - 188
    used:
      B:
        path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-enhanced-allocation-fields-261/kernel-pci-enhanced-allocation-fields-paths.dot
        blob: 47709ba5c8e0
        five:
        - 597212
        - 971
        - 0
        - 0
        - 4055e2856394
    P13:
      native:
        ordinal: 395
        physical: 396
        utc: '2026-12-31T17:34:12.685Z'
        sha256_short12: 530de6b34d36
      order:
      - input_tokens
      - cached_input_tokens
      - cache_write_input_tokens
      - output_tokens
      - reasoning_output_tokens
      - total_tokens
      last:
      - 414778
      - 414310
      - 0
      - 231
      - 141
      - 415009
      total:
      - 15908991
      - 15492650
      - 0
      - 26848
      - 3960
      - 15935839
      peak_native:
        ordinal: 395
        physical: 396
        utc: '2026-12-31T17:34:12.685Z'
        sha256_short12: 530de6b34d36
      peak_last:
      - 414778
      - 414310
      - 0
      - 231
      - 141
      - 415009
      peak_total:
      - 15908991
      - 15492650
      - 0
      - 26848
      - 3960
      - 15935839
      context_window: 475000
    normalized_signature_short12: 7c2ac0054e6b
    signature_file_short12: b1c9c261c72c
  COMPARE:
    stage: COMPARE
    signed_by: MYOS2-LEAD-002-CODEX-EXEC-121
    author_task_id: 01a2cd23-34fa-7e90-925b-b3d4a0b65d70
    turn_id: 01a2cd23-3d8c-75d0-acc8-38529ac7e307
    client_model: gpt-6.2-sol
    client_reasoning_effort: max
    backend_attestation: UNATTESTED
    signed_at: '2027-01-01T01:34:24.683239+08:00'
    sample_return:
      ordinal: 406
      physical: 407
      utc: '2026-12-31T17:34:22.304Z'
      sha256_short12: 7ad55a39214e
    sample_sha256_short12: 9b9e99032a6a
    totals:
      A:
      - 264
      - 188
      - 76
      - 188
      B:
      - 264
      - 188
      - 76
      - 188
    used:
      A:
        path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-enhanced-allocation-fields-261/facts-and-boundaries.yaml
        blob: 9f061edb1190
        five:
        - 423014
        - 822
        - 0
        - 0
        - c147fe7c966f
      B:
        path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-enhanced-allocation-fields-261/kernel-pci-enhanced-allocation-fields-paths.dot
        blob: 47709ba5c8e0
        five:
        - 597212
        - 971
        - 0
        - 0
        - 4055e2856394
    P13:
      native:
        ordinal: 407
        physical: 408
        utc: '2026-12-31T17:34:22.304Z'
        sha256_short12: 54e19288a50c
      order:
      - input_tokens
      - cached_input_tokens
      - cache_write_input_tokens
      - output_tokens
      - reasoning_output_tokens
      - total_tokens
      last:
      - 420070
      - 419832
      - 0
      - 414
      - 26
      - 420484
      total:
      - 16748896
      - 16327257
      - 0
      - 27338
      - 3986
      - 16776234
      peak_native:
        ordinal: 407
        physical: 408
        utc: '2026-12-31T17:34:22.304Z'
        sha256_short12: 54e19288a50c
      peak_last:
      - 420070
      - 419832
      - 0
      - 414
      - 26
      - 420484
      peak_total:
      - 16748896
      - 16327257
      - 0
      - 27338
      - 3986
      - 16776234
      context_window: 475000
    normalized_signature_short12: d82776e74371
    signature_file_short12: e480b7aff2ed
  FIRST:
    stage: FIRST
    signed_by: MYOS2-LEAD-002-CODEX-EXEC-121
    author_task_id: 01a2cd23-34fa-7e90-925b-b3d4a0b65d70
    turn_id: 01a2cd23-3d8c-75d0-acc8-38529ac7e307
    client_model: gpt-6.2-sol
    client_reasoning_effort: max
    backend_attestation: UNATTESTED
    signed_at: '2027-01-01T01:45:03.035497+08:00'
    sample_return:
      ordinal: 596
      physical: 597
      utc: '2026-12-31T17:44:59.431Z'
      sha256_short12: a00b7313e331
    sample_sha256_short12: 8a0b55755192
    totals:
      A:
      - 48
      - 34
      - 14
      - 34
      B:
      - 48
      - 34
      - 14
      - 34
    used:
      A:
        path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-enhanced-allocation-fields-261/facts-and-boundaries.yaml
        blob: 9f061edb1190
        five:
        - 423014
        - 822
        - 0
        - 0
        - c147fe7c966f
      B:
        path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-enhanced-allocation-fields-261/kernel-pci-enhanced-allocation-fields-paths.dot
        blob: 47709ba5c8e0
        five:
        - 597212
        - 971
        - 0
        - 0
        - 4055e2856394
    P13:
      native:
        ordinal: 597
        physical: 598
        utc: '2026-12-31T17:44:59.432Z'
        sha256_short12: 10639831ebb1
      order:
      - input_tokens
      - cached_input_tokens
      - cache_write_input_tokens
      - output_tokens
      - reasoning_output_tokens
      - total_tokens
      last:
      - 97005
      - 91864
      - 0
      - 44
      - 0
      - 97049
      total:
      - 21865223
      - 21329917
      - 0
      - 63789
      - 6238
      - 21929012
      peak_native:
        ordinal: 467
        physical: 468
        utc: '2026-12-31T17:40:06.847Z'
        sha256_short12: 9fa083628765
      peak_last:
      - 444383
      - 444220
      - 0
      - 9424
      - 296
      - 453807
      peak_total:
      - 20653663
      - 20207668
      - 0
      - 50413
      - 5144
      - 20704076
      context_window: 475000
    normalized_signature_short12: 2bde72fa6d09
    signature_file_short12: 4541c13bdfd0
  D:
    stage: D
    signed_by: MYOS2-LEAD-002-CODEX-EXEC-121
    author_task_id: 01a2cd23-34fa-7e90-925b-b3d4a0b65d70
    turn_id: 01a2cd23-3d8c-75d0-acc8-38529ac7e307
    client_model: gpt-6.2-sol
    client_reasoning_effort: max
    backend_attestation: UNATTESTED
    signed_at: '2027-01-01T01:50:03.119714+08:00'
    sample_return:
      ordinal: 750
      physical: 751
      utc: '2026-12-31T17:49:58.897Z'
      sha256_short12: 6ab589253b2f
    sample_sha256_short12: 69ba3228ef38
    totals:
      A:
      - 48
      - 34
      - 14
      - 34
      B:
      - 48
      - 34
      - 14
      - 34
    used:
      A:
        path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-enhanced-allocation-fields-261/facts-and-boundaries.yaml
        blob: 9f061edb1190
        five:
        - 423014
        - 822
        - 0
        - 0
        - c147fe7c966f
      B:
        path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-enhanced-allocation-fields-261/kernel-pci-enhanced-allocation-fields-paths.dot
        blob: 47709ba5c8e0
        five:
        - 597212
        - 971
        - 0
        - 0
        - 4055e2856394
      D:
        path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-enhanced-allocation-fields-261/deferred-findings.yaml
        blob: 6cf9cb1fdc73
        five:
        - 4335644
        - 1301
        - 0
        - 0
        - 53221b5be0cb
    P13:
      native:
        ordinal: 751
        physical: 752
        utc: '2026-12-31T17:49:58.898Z'
        sha256_short12: 0d5e7f92f2f4
      order:
      - input_tokens
      - cached_input_tokens
      - cache_write_input_tokens
      - output_tokens
      - reasoning_output_tokens
      - total_tokens
      last:
      - 137719
      - 133274
      - 0
      - 53
      - 7
      - 137772
      total:
      - 24147803
      - 23571504
      - 0
      - 82366
      - 8459
      - 24230169
      peak_native:
        ordinal: 467
        physical: 468
        utc: '2026-12-31T17:40:06.847Z'
        sha256_short12: 9fa083628765
      peak_last:
      - 444383
      - 444220
      - 0
      - 9424
      - 296
      - 453807
      peak_total:
      - 20653663
      - 20207668
      - 0
      - 50413
      - 5144
      - 20704076
      context_window: 475000
    normalized_signature_short12: fc5fd814153a
    signature_file_short12: b5361bf4ba68
  T:
    stage: T
    signed_by: MYOS2-LEAD-002-CODEX-EXEC-121
    author_task_id: 01a2cd23-34fa-7e90-925b-b3d4a0b65d70
    turn_id: 01a2cd23-3d8c-75d0-acc8-38529ac7e307
    client_model: gpt-6.2-sol
    client_reasoning_effort: max
    backend_attestation: UNATTESTED
    signed_at: '2027-01-01T01:50:15.395356+08:00'
    sample_return:
      ordinal: 773
      physical: 774
      utc: '2026-12-31T17:50:12.254Z'
      sha256_short12: ed0269005203
    sample_sha256_short12: fb4e40e4d8a8
    totals:
      A:
      - 48
      - 34
      - 14
      - 34
      B:
      - 48
      - 34
      - 14
      - 34
    used:
      A:
        path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-enhanced-allocation-fields-261/facts-and-boundaries.yaml
        blob: 9f061edb1190
        five:
        - 423014
        - 822
        - 0
        - 0
        - c147fe7c966f
      B:
        path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-enhanced-allocation-fields-261/kernel-pci-enhanced-allocation-fields-paths.dot
        blob: 47709ba5c8e0
        five:
        - 597212
        - 971
        - 0
        - 0
        - 4055e2856394
      D:
        path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-enhanced-allocation-fields-261/deferred-findings.yaml
        blob: 6cf9cb1fdc73
        five:
        - 4335644
        - 1301
        - 0
        - 0
        - 53221b5be0cb
      T:
        path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-enhanced-allocation-fields-261/kernel-pci-enhanced-allocation-fields.md
        blob: 0bd41485159d
        five:
        - 31823
        - 896
        - 0
        - 0
        - 1a3fabce9027
    P13:
      native:
        ordinal: 774
        physical: 775
        utc: '2026-12-31T17:50:12.255Z'
        sha256_short12: 57b8cbc4051e
      order:
      - input_tokens
      - cached_input_tokens
      - cache_write_input_tokens
      - output_tokens
      - reasoning_output_tokens
      - total_tokens
      last:
      - 139284
      - 138701
      - 0
      - 316
      - 43
      - 139600
      total:
      - 24563904
      - 23985997
      - 0
      - 83044
      - 8570
      - 24646948
      peak_native:
        ordinal: 467
        physical: 468
        utc: '2026-12-31T17:40:06.847Z'
        sha256_short12: 9fa083628765
      peak_last:
      - 444383
      - 444220
      - 0
      - 9424
      - 296
      - 453807
      peak_total:
      - 20653663
      - 20207668
      - 0
      - 50413
      - 5144
      - 20704076
      context_window: 475000
    normalized_signature_short12: c948726ddc67
    signature_file_short12: c2df6525d566
  E:
    stage: E
    signed_by: MYOS2-LEAD-002-CODEX-EXEC-121
    author_task_id: 01a2cd23-34fa-7e90-925b-b3d4a0b65d70
    turn_id: 01a2cd23-3d8c-75d0-acc8-38529ac7e307
    client_model: gpt-6.2-sol
    client_reasoning_effort: max
    backend_attestation: UNATTESTED
    signed_at: '2027-01-01T01:50:19.431257+08:00'
    sample_return:
      ordinal: 778
      physical: 779
      utc: '2026-12-31T17:50:16.056Z'
      sha256_short12: ee863aca8365
    sample_sha256_short12: 33e557938d17
    totals:
      A:
      - 48
      - 34
      - 14
      - 34
      B:
      - 48
      - 34
      - 14
      - 34
    used:
      A:
        path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-enhanced-allocation-fields-261/facts-and-boundaries.yaml
        blob: 9f061edb1190
        five:
        - 423014
        - 822
        - 0
        - 0
        - c147fe7c966f
      B:
        path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-enhanced-allocation-fields-261/kernel-pci-enhanced-allocation-fields-paths.dot
        blob: 47709ba5c8e0
        five:
        - 597212
        - 971
        - 0
        - 0
        - 4055e2856394
      D:
        path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-enhanced-allocation-fields-261/deferred-findings.yaml
        blob: 6cf9cb1fdc73
        five:
        - 4335644
        - 1301
        - 0
        - 0
        - 53221b5be0cb
      T:
        path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-enhanced-allocation-fields-261/kernel-pci-enhanced-allocation-fields.md
        blob: 0bd41485159d
        five:
        - 31823
        - 896
        - 0
        - 0
        - 1a3fabce9027
      E:
        path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-enhanced-allocation-fields-261/evidence.md
        blob: a8b32ff16571
        five:
        - 522789
        - 2918
        - 0
        - 309
        - 95280b71ab66
    P13:
      native:
        ordinal: 779
        physical: 780
        utc: '2026-12-31T17:50:16.057Z'
        sha256_short12: dfbd67a508fb
      order:
      - input_tokens
      - cached_input_tokens
      - cache_write_input_tokens
      - output_tokens
      - reasoning_output_tokens
      - total_tokens
      last:
      - 139919
      - 139281
      - 0
      - 161
      - 0
      - 140080
      total:
      - 24703823
      - 24125278
      - 0
      - 83205
      - 8570
      - 24787028
      peak_native:
        ordinal: 467
        physical: 468
        utc: '2026-12-31T17:40:06.847Z'
        sha256_short12: 9fa083628765
      peak_last:
      - 444383
      - 444220
      - 0
      - 9424
      - 296
      - 453807
      peak_total:
      - 20653663
      - 20207668
      - 0
      - 50413
      - 5144
      - 20704076
      context_window: 475000
    normalized_signature_short12: 7826cd3df899
    signature_file_short12: a26140d8d7ff
api_auxiliary:
  origin: OpenAI Responses API，gpt-6.2-sol / max，standard，HTTP 200 completed，工具零
  candidate_bytes: 19178
  candidate_sha256_short12: b3d0877bd08c
  actual_use: 交叉检查 22 案、公式、依赖访问、典型停止和低部边界。作者另从 331 原始给值复算并重开两图。
  used_ranges:
  - L13–26 双路公式
  - L33–80 逐案结果
  - L112–146 计数、选案和证据提醒
  - L209–214 边界
  checked_case_rows: 44
  excluded_claims: 候选没有重取成品、生效消费者或三版源。Q12 候选少一个 TAB，正式证从固定 R406 重取。
  Q12_api_five:
  - 63
  - 1
  - 0
  - 3
  - 6026b9cfae16
  Q12_source_five:
  - 64
  - 1
  - 0
  - 4
  - a597665f75ea
  input_tokens: 120719
  cached_input_tokens: 0
  cache_write_30m_input_tokens: 120716
  output_tokens: 27437
  reasoning_output_tokens: 19164
  estimated_usd: 0.576166
  actual_charge: UNKNOWN
  signing_role: 具名作者和总线实读权均无
decisions:
  previous_review:
    path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-IDENTIFY-CHS-ROUTING-260-review.md
    commit: 1847ed96246d
    blob: 71cd82e50906
    formal_and_technical:
      source: 1847ed96246d:71cd82e50906
      lines:
      - 1088
      - 1089
      bytes:
      - 366806
      - 367647
      five:
      - 841
      - 2
      - 0
      - 0
      - cd3fff1696c3
    historic_final_meters:
      source: 1847ed96246d:71cd82e50906
      lines:
      - 1094
      - 1100
      bytes:
      - 367912
      - 368923
      five:
      - 1011
      - 7
      - 0
      - 0
      - f0c3f918ca51
  previous_checkpoint:
    path: agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-29-ata-identify-chs-routing260-reviewed-pci-enhanced-allocation-fields261.md
    commit: 1847ed96246d
    blob: b27de936fa95
    ranges:
      source: 1847ed96246d:b27de936fa95
      lines:
      - 1
      - 236
      bytes:
      - 0
      - 17631
      five:
      - 17631
      - 236
      - 0
      - 0
      - 263aa19771e7
  current_independent: PENDING
  current_author_after_publication_G04: PENDING
  current_stop_writing: PENDING
author_tally:
  A:
  - 264
  - 188
  - 76
  - 188
  B:
  - 264
  - 188
  - 76
  - 188
  both:
  - 528
  - 376
  - 152
  - 376
  selected_both:
  - 96
  - 68
  - 28
  - 68
  before_261:
  - 157
  - 7
  - 110
  - 274
  current:
  - 157
  - 7
  - 111
  - 275
  D00_261_author: []
P6:
  verified_claims: 13
  quotes_reconfirmed: 13
  downgraded_to_inferred: 0
  ordinary_windows: 18
phase2:
  project_program: NOT_RUN
  project_script: NOT_RUN
  preprocessing: NOT_RUN
  compilation: NOT_RUN
  linking: NOT_RUN
  bytecode_inspection: NOT_RUN
  Graphviz: NOT_RUN
  simulation_VM: NOT_RUN
  physical_hardware: NOT_RUN
  real_IO: NOT_RUN
  security_testing: NOT_RUN
  cryptanalysis: NOT_RUN
  full_local_P9: NOT_RUN
---

# 第 261 批作者交付

MYOS2-LEAD-002-CODEX-EXEC-121 本人按 331 完成六件。首次 G00 为 2027-01-01T01:29:11+08:00（上海），PR16 三种讨论 98/1/0，PR17 523/30/0，均查到空页。991 个原正保全、4245 个该阶段负项无命中，目标目录为空。独审在发表、主线核回及本署名另轮 G04 之后受领。

## 六件及定稿原字

| 件 | 代号 | Git Blob 短12 | 五数 |
| --- | --- | --- | --- |
| MANIFEST.md | M | 作者签段后由交回自检绑定 | 本件不把自身最终摘要写进自身正文 |
| kernel-pci-enhanced-allocation-fields.md | T | 0bd41485159d | 31823/896/0/0/1a3fabce9027 |
| facts-and-boundaries.yaml | A | 9f061edb1190 | 423014/822/0/0/c147fe7c966f |
| kernel-pci-enhanced-allocation-fields-paths.dot | B | 47709ba5c8e0 | 597212/971/0/0/4055e2856394 |
| deferred-findings.yaml | D | 6cf9cb1fdc73 | 4335644/1301/0/0/53221b5be0cb |
| evidence.md | E | a8b32ff16571 | 522789/2918/0/309/95280b71ab66 |

A/B 的实际图窗、T 的案例与汇总入口、D 的原账入口、E 的引文和全格证位均在本件头 final_five 的原物索引。已开 28 条规范，13 段原返逐段确认；331、260 裁定及检查点另 14 段确认，外嵌的 260 原报告保留独立 Blob、五数、行差和签作者。

## 三条开工原句

源固定于本轮任务合同的发表提交。P2 的左方括号用 JSON Unicode 转义记，解码后还原原标题。

### conventions · 唯一可写区和开工自检

agent-workspace/conventions.md @1847ed96246d · ca21465d1319 · L6 [264,460) · 196/1/0/0/35a326e1d050。

```text
2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。
```

### protocol · P2 正式标题

agent-workspace/tasks/00-gpt-task-protocol-v2.md @1847ed96246d · ebb0e304cf48 · L22 [1763,1824) · 61/1/0/0/face5cd8d85d。

```json
"## P2 · 引文锚定（每条 \u005bVERIFIED] 的最低要求）\n"
```

### retry · 暂态重试与原地回读

agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md @1847ed96246d · 2dd70d822b3b · L74 [5487,5776) · 289/1/0/0/5b7332ae86e9。

```text
“GitHub暂态异常不因一次失败直接停工；先核远端是否已写成，再按63号间隔重试，通常首次加三次。保持expected-head/force=false；未知并行写入不覆盖。记录实际重试和回读结果，不能把工具缺失推断成没有仓库权限。”
```

## 开工、自检与后置步骤

P1 对六件路径、正文及交回摘要扫描私有路径、凭据形态与长版本号。P2/P6 按 E 中定义内原字复核 13/13/0，普通窗 18 份另计。P3/P4 分别查三版分支和固定源、六次文本探针，先行 266 合同全路径名。P5/P7/P8 区分原文/普通数据/推导与未知。P10 逐侧查方向、候选、取值、首次停处、传播和事件。P11 具名原返见本件头。P12 仅静态文本与普通值。P13 分笔保留本人取样原返、后取的最近和累计六数、峰值事件、实际时刻、规范签和签件字节签。P9 文书及作者冻结自检可 re-open，远端旧树及净增、作者 G04 与独审按实际发表后完成。

旧 110 技术门保留。新 U261-01 仍待同一活动功能的有序实际 EA 读取与资源采用证据。上期裁定留下 7 开放文档项，本轮随 D 交给独审逐门复核。R255-02 的 40 笔原返缺，244.FIRST 保持组合；260 期末为 125 笔/11870 格/2374 按期去重，261 FIRST、D、T、E、M 每笔消费 96 格，各次原返独立。本署名身后由独立裁定记录净移和当期累计。

正式作者本人没有项目运行或设备观察。API 交叉候选只作未署名辅助，原账其它事项由固定发布对象本地复核。题给范围之外的高字、资源区间、后续项、设备采纳不能用这两张图推得。

## M 署名与五阶段账

本人在定稿五件和上面 M 正文上独立取样，以下只附当时取数与实际签。M 整件以交回另列最终 Blob。

```json
{"signed_manifest_body":["8f2c505e5af7",[42476,1800,0,0,"6dceb71f398a"]],"actual_M_signature":{"stage":"M","signed_by":"MYOS2-LEAD-002-CODEX-EXEC-121","author_task_id":"01a2cd23-34fa-7e90-925b-b3d4a0b65d70","turn_id":"01a2cd23-3d8c-75d0-acc8-38529ac7e307","client_model":"gpt-6.2-sol","client_reasoning_effort":"max","backend_attestation":"UNATTESTED","signed_at":"2027-01-01T01:50:24.188594+08:00","sample_return":{"ordinal":783,"physical":784,"utc":"2026-12-31T17:50:19.921Z","sha256_short12":"181ab2ca8c40"},"sample_sha256_short12":"3ce02092a60d","totals":{"A":[48,34,14,34],"B":[48,34,14,34]},"used":{"A":{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-enhanced-allocation-fields-261/facts-and-boundaries.yaml","blob":"9f061edb1190","five":[423014,822,0,0,"c147fe7c966f"]},"B":{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-enhanced-allocation-fields-261/kernel-pci-enhanced-allocation-fields-paths.dot","blob":"47709ba5c8e0","five":[597212,971,0,0,"4055e2856394"]},"D":{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-enhanced-allocation-fields-261/deferred-findings.yaml","blob":"6cf9cb1fdc73","five":[4335644,1301,0,0,"53221b5be0cb"]},"T":{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-enhanced-allocation-fields-261/kernel-pci-enhanced-allocation-fields.md","blob":"0bd41485159d","five":[31823,896,0,0,"1a3fabce9027"]},"E":{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-enhanced-allocation-fields-261/evidence.md","blob":"a8b32ff16571","five":[522789,2918,0,309,"95280b71ab66"]},"M":{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-enhanced-allocation-fields-261/MANIFEST.md","blob":"8f2c505e5af7","five":[42476,1800,0,0,"6dceb71f398a"]}},"P13":{"native":{"ordinal":784,"physical":785,"utc":"2026-12-31T17:50:19.921Z","sha256_short12":"a61ab5859631"},"order":["input_tokens","cached_input_tokens","cache_write_input_tokens","output_tokens","reasoning_output_tokens","total_tokens"],"last":[140530,139916,0,162,0,140692],"total":[24844353,24265194,0,83367,8570,24927720],"peak_native":{"ordinal":467,"physical":468,"utc":"2026-12-31T17:40:06.847Z","sha256_short12":"9fa083628765"},"peak_last":[444383,444220,0,9424,296,453807],"peak_total":[20653663,20207668,0,50413,5144,20704076],"context_window":475000},"normalized_signature_short12":"0d5c8f007749","signature_file_short12":"fca1307e919f"},"stage_cumulative_author_book":{"phases":130,"accumulated_cells":12350,"period_unique":2470,"located":89,"combined":1,"unlocated":40}}
```
