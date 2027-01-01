---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-ATA-DISK-NAMING-189
record_type: ata_disk_name_manifest
evidence_class: 作者正式候选索引、固定读账、双图和文档补正入口
produced_by: gpt-6.2-sol
model_per_owner: gpt-6.2-sol / max
authored_by: MYOS2-LEAD-002-CODEX-EXEC-49
author_task_id: 01a26a28-8e2e-7493-beb3-447286623c4c
client_model: gpt-6.2-sol
client_reasoning_effort: max
backend_attestation: UNATTESTED
publication_assignment: MYOS2-A-X14
date: '2026-12-12'
date_timezone: Asia/Shanghai
phase: 2
base_snapshot: time（分支名）
source_pin_short12: a039d9803ade
release_lead_short12: 476080339aea
exec_parent_short12: 40460128d004
status: final
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/259-kernel-ata-disk-naming-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-12-ata-capacity188-reviewed-ata-disk-naming189.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/deferred-findings.yaml
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BITMAP-COMPLEMENT-186-review.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/deferred-findings.yaml
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/kernel-ata-disk-naming-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/kernel-ata-disk-naming.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/deferred-findings.yaml
open_questions:
- 三项 OPEN，独立判闭待审。
- 17 条历史签闭、34 条继承技术待证及本批新增两条技术待证见 DF。
input_identities:
  I259:
    path: agent-workspace/lead/MYOS2-LEAD-002/259-kernel-ata-disk-naming-contract.md
    commit_short12: 476080339aea
    blob_short12: 692433f67674
    sha256_short12: 7e9898755257
    bytes: 38779
    identity:
    - line: 4
      text: 'followup_id: CORE-KERNEL-ATA-DISK-NAMING-189'
    - line: 8
      text: 'designer_task_id: 01a26a1a-e65a-74a2-be4a-25ca39588b55'
    uses:
      corrections:
      - 169
      - 192
      inputs:
      - 194
      - 228
      six_requirements:
      - 230
      - 258
  R188:
    path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188-review.md
    commit_short12: 476080339aea
    blob_short12: a3f3d9e92faf
    sha256_short12: 3aaa10cfa317
    bytes: 29181
    identity:
    - line: 31
      text: 'followup_id: CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188'
    - line: 94
      text: 'followup_id: CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188'
    - line: 97
      text: 'authored_by: MYOS2-LEAD-002-CODEX-REVIEW-188'
    - line: 98
      text: 'reviewer_task_id: 01a26a0e-6e34-7b51-a745-1ab2ffef9412'
    uses:
      actual_review_status:
      - 61
      - 73
      signed:
      - 229
      - 229
      correction_criteria:
      - 249
      - 261
  C189:
    path: agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-12-ata-capacity188-reviewed-ata-disk-naming189.md
    commit_short12: 476080339aea
    blob_short12: 3e5e0f22971a
    sha256_short12: b0c33defa95a
    bytes: 7954
    identity:
    - line: 33
      text: 'followup_id: CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188'
    - line: 79
      text: 'next_batch: 189'
    uses:
      results:
      - 63
      - 79
      navigation_and_counts:
      - 76
      - 115
  F188:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/facts-and-boundaries.yaml
    commit_short12: 40460128d004
    blob_short12: 371fd1e7ff5f
    sha256_short12: 1a6b548308fe
    bytes: 28395
    identity:
    - line: 3
      text: 'followup_id: CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188'
    - line: 8
      text: 'authored_by: MYOS2-LEAD-002-CODEX-EXEC-48'
    uses:
      evidence_index:
      - 193
      - 241
      edges:
      - 838
      - 1037
  E188:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/evidence.md
    commit_short12: 40460128d004
    blob_short12: d767e5babd00
    sha256_short12: a1c16d68b840
    bytes: 10772
    identity:
    - line: 4
      text: 'followup_id: CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188'
    - line: 9
      text: 'authored_by: MYOS2-LEAD-002-CODEX-EXEC-48'
    uses:
      previous_registration:
      - 108
      - 120
      previous_graph_summary:
      - 273
      - 278
  M188:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/MANIFEST.md
    commit_short12: 40460128d004
    blob_short12: 174737907ef3
    sha256_short12: f24d4a26e632
    bytes: 22816
    identity:
    - line: 4
      text: 'followup_id: CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188'
    - line: 9
      text: 'authored_by: MYOS2-LEAD-002-CODEX-EXEC-48'
    uses:
      previous_registration:
      - 437
      - 451
      previous_graph_summary:
      - 598
      - 602
  D187:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/deferred-findings.yaml
    commit_short12: c7ec472fb901
    blob_short12: 9e1ff679245e
    sha256_short12: ccc0bdf06a36
    bytes: 43125
    identity:
    - line: 3
      text: 'followup_id: CORE-KERNEL-FAT-ALIAS-CHECKSUM-187'
    - line: 8
      text: 'authored_by: MYOS2-LEAD-002-CODEX-EXEC-47'
    uses:
      version_rows:
        A186:
        - 137
        - 149
        Deferred186:
        - 158
        - 166
  D188:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/deferred-findings.yaml
    commit_short12: 40460128d004
    blob_short12: a7234c53395b
    sha256_short12: 40c213b784e2
    bytes: 45338
    identity:
    - line: 3
      text: 'followup_id: CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188'
    - line: 8
      text: 'authored_by: MYOS2-LEAD-002-CODEX-EXEC-48'
    uses:
      reused_version_rows:
        A186:
        - 406
        - 418
        Deferred186:
        - 397
        - 405
      prior_source_keys:
        historical_closures:
        - 239
        - 375
        inherited_technical:
        - 433
        - 899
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
    uses:
      version_identity:
      - - 29
        - 29
      - - 91
        - 91
      - - 101
        - 101
  Deferred186:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/deferred-findings.yaml
    commit_short12: a920ec4d1014
    blob_short12: 56094b21993c
    sha256_short12: f10fc78cfaee
    bytes: 113657
    identity:
    - line: 3
      text: 'followup_id: CORE-KERNEL-BITMAP-COMPLEMENT-186'
    uses:
      version_identity:
      - 3
      - 3
  F:
    path: mykernel/scripts/options_flags.cmake
    commit_short12: a039d9803ade
    blob_short12: 6019436417ad
    sha256_short12: 67d64e8ae02f
    bytes: 2658
    identity:
    - line: 39
      text: set(CMAKE_C_FLAGS
    uses:
      flags:
      - 39
      - 42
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
      panic:
      - 79
      - 79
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
      flags:
      - 40
      - 40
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
      panic:
      - 79
      - 79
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
      flags:
      - 41
      - 41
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
      panic:
      - 79
      - 79
  FY:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/facts-and-boundaries.yaml
    version: 189 冻结原稿（发表提交由作者回执绑定）
    blob_short12: a5232bb9b3a9
    sha256_short12: f7890cc008a0
    bytes: 27700
    identity:
    - line: 3
      text: 'followup_id: CORE-KERNEL-ATA-DISK-NAMING-189'
    - line: 8
      text: 'authored_by: MYOS2-LEAD-002-CODEX-EXEC-49'
    uses:
      cases:
        N01:
        - 129
        - 229
        N02:
        - 230
        - 322
        N03:
        - 323
        - 426
        N04:
        - 427
        - 534
        N05:
        - 535
        - 649
        N06:
        - 650
        - 738
      totals:
      - 739
      - 747
      totals_by_walk:
      - 748
      - 766
      probe_rows:
      - 767
      - 855
      evidence_index:
      - 113
      - 127
      nodes:
      - 857
      - 914
      edges:
      - 915
      - 1178
  DT:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/kernel-ata-disk-naming-paths.dot
    version: 189 冻结原稿（发表提交由作者回执绑定）
    blob_short12: 1e7f5dd2c5eb
    sha256_short12: 4ed20d339e54
    bytes: 8770
    identity:
    - line: 4
      text: 'followup_id: CORE-KERNEL-ATA-DISK-NAMING-189'
    - line: 9
      text: 'authored_by: MYOS2-LEAD-002-CODEX-EXEC-49'
    uses:
      nodes:
      - 50
      - 68
      edges:
      - 70
      - 91
  MD:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/kernel-ata-disk-naming.md
    version: 189 冻结原稿（发表提交由作者回执绑定）
    blob_short12: 1f69ab6e1258
    sha256_short12: c0c8e1132bd3
    bytes: 11353
    identity:
    - line: 4
      text: 'followup_id: CORE-KERNEL-ATA-DISK-NAMING-189'
    - line: 9
      text: 'authored_by: MYOS2-LEAD-002-CODEX-EXEC-49'
    uses:
      cases:
        N01:
        - 198
        - 198
        N02:
        - 199
        - 199
        N03:
        - 200
        - 200
        N04:
        - 201
        - 201
        N05:
        - 202
        - 202
        N06:
        - 203
        - 203
      totals:
      - 211
      - 211
      probe_rows:
        P00:
        - 219
        - 219
        P01:
        - 220
        - 220
        P10:
        - 221
        - 221
        P11:
        - 222
        - 222
  EV:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/evidence.md
    version: 189 冻结原稿（发表提交由作者回执绑定）
    blob_short12: f3c388a9df8e
    sha256_short12: 5cf2ec538f90
    bytes: 12937
    identity:
    - line: 4
      text: 'followup_id: CORE-KERNEL-ATA-DISK-NAMING-189'
    - line: 9
      text: 'authored_by: MYOS2-LEAD-002-CODEX-EXEC-49'
    uses:
      r188_01:
      - 348
      - 348
      windows:
        E01:
        - 237
        - 246
        E02:
        - 248
        - 257
        E03:
        - 259
        - 268
        E04:
        - 270
        - 279
        E05:
        - 281
        - 291
        E06:
        - 293
        - 303
        E07:
        - 305
        - 315
        E08:
        - 317
        - 324
      formal_window_table:
      - 237
      - 324
      graph:
      - 326
      - 340
  DF:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/deferred-findings.yaml
    version: 189 冻结原稿（发表提交由作者回执绑定）
    blob_short12: cbf9e9cb4833
    sha256_short12: 9a332a0f31e3
    bytes: 81932
    identity:
    - line: 3
      text: 'followup_id: CORE-KERNEL-ATA-DISK-NAMING-189'
    - line: 8
      text: 'authored_by: MYOS2-LEAD-002-CODEX-EXEC-49'
    uses:
      version_rows:
        A186:
        - 721
        - 721
        Deferred186:
        - 722
        - 722
      reuse_counts:
      - 723
      - 751
      historical_reopen_rows:
        CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183::R183-01:
        - 985
        - 1067
        CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-01:
        - 1068
        - 1142
        CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-02:
        - 1143
        - 1217
      d00:
      - 662
      - 665
      document_corrections:
      - 666
      - 719
      inherited_document_count:
      - 1306
      - 1306
      inherited_technical_count:
      - 2124
      - 2124
      new_technical_gaps:
      - 2125
      - 2189
      current_technical_count:
      - 2190
      - 2190
receive_state: TASK_RECEIVED
guidance_refresh_state: COMPLETED_IN_SCOPE
guidance:
  project_documents: 16
  work_order_through: 610
  MA_common: 1.1-r10.359（01–14、16 全文 L1–572、发布、分发、模型登记及接收配套）
  Mnemosyne: 任务局部接收及命名，README、接收说明、批准规范 L186–205、登记 L445–595
  ledger_rows: 28
project_guidance_read:
- {path: agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md, commit_short12: 476080339aea, lines: [1, 610], blob_short12: ddc6117ded77, sha256_short12: 199d80aca4e3, bytes: 90690}
- {path: agent-workspace/README.md, commit_short12: 476080339aea, lines: [1, 52], blob_short12: 1deef3891013, sha256_short12: 3eacc59b473a, bytes: 4893}
- {path: agent-workspace/conventions.md, commit_short12: 476080339aea, lines: [1, 63], blob_short12: ca21465d1319, sha256_short12: 78cf52c177ed, bytes: 6041}
- {path: agent-workspace/tasks/00-gpt-task-protocol-v2.md, commit_short12: 476080339aea, lines: [1, 117], blob_short12: ebb0e304cf48, sha256_short12: 3a38f239f4a8, bytes: 10239}
- {path: agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md, commit_short12: 476080339aea, lines: [1, 108], blob_short12: 4d22d565ab9e, sha256_short12: 87611ad53e68, bytes: 9294}
- {path: agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md, commit_short12: 476080339aea, lines: [1, 41], blob_short12: a0156f00594d, sha256_short12: 9fbdaf9a174b, bytes: 3542}
- {path: agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md, commit_short12: 476080339aea, lines: [1, 45], blob_short12: 9a8b0d039cef, sha256_short12: 3c4665950f27, bytes: 3392}
- {path: agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md, commit_short12: 476080339aea, lines: [1, 79], blob_short12: 2dd70d822b3b, sha256_short12: a60f26834a71, bytes: 6281}
- {path: agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md, commit_short12: 476080339aea, lines: [1, 68], blob_short12: 3b92828411e5, sha256_short12: 4170527390d2, bytes: 6476}
- {path: agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md, commit_short12: 476080339aea, lines: [1, 58], blob_short12: ae8f04daa248, sha256_short12: e2f8e1ad062d, bytes: 4821}
- {path: agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md, commit_short12: 476080339aea, lines: [1, 65], blob_short12: c84b0e04c524, sha256_short12: 256e51a561a5, bytes: 5479}
- {path: agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md, commit_short12: 476080339aea, lines: [1, 68], blob_short12: a66d24912f6f, sha256_short12: 94610f2cbccc, bytes: 7060}
- {path: agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md, commit_short12: 476080339aea, lines: [1, 140], blob_short12: 9ad1f8667620, sha256_short12: b48ecd092860, bytes: 15159}
- {path: agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md, commit_short12: 476080339aea, lines: [1, 59], blob_short12: 5f2b12f75534, sha256_short12: 078c013e797e, bytes: 4714}
- {path: agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md, commit_short12: 476080339aea, lines: [1, 67], blob_short12: 56dddd4d796d, sha256_short12: 15df133f06ce, bytes: 10466}
- {path: agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md, commit_short12: 476080339aea, lines: [1, 122], blob_short12: 968a986742bb, sha256_short12: 5663f6a293fe, bytes: 14981}
read_channel: mixed
read_channel_detail: 初始 G00 使用 GitHub 完整引用和讨论。合同、裁定及检查点按已发表提交取 Git 字节，与固定 Contents 对照。源码及历史记录从固定 Git 对象逐段读取。
startup_selfcheck_quote: 2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。
branch_canary_quotes:
  time:
    flags: "\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\"
    panic: "\tthis_cpu = smp_processor_id();"
  historical_master:
    flags: "\t-m64 -mcmodel=large -fPIE \\"
    panic: "\tthis_cpu = raw_smp_processor_id();"
  direct_master:
    flags: "\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\"
    panic: "\tthis_cpu = smp_processor_id();"
P9_7: 两处历史金丝雀各自本侧 1、对侧 0。实时 direct master 两处与 time 同 Blob，以完整 refs 和提交对象确认实时身份。
G00_initial:
  status: PASS
  at: '2026-12-12T20:10:02+08:00'
  refs_short12:
    lead: 476080339aea
    exec: 40460128d004
    time: a039d9803ade
    master: 265f8a5a04cd
  confirmed_release_comment: https://github.com/08822407d/MyOS2/pull/17#issuecomment-7651306171
  initial_result_directory: EMPTY
  publisher_lock_free: true
  own_delivery_marker_hits: 0
  exact_positive_markers: 268
  exact_absent_markers: 203
  PRs:
    '16':
      pages:
        issue-comments:
        - 26
        - 0
        inline-comments:
        - 0
        reviews:
        - 1
        - 0
      body_utf16_length: 65532
      body_fingerprint: 3c8e3dd980873053
      discussion_fingerprint: a285c8019b410114
    '17':
      pages:
        issue-comments:
        - 100
        - 100
        - 100
        - 79
        - 0
        inline-comments:
        - 0
        reviews:
        - 30
        - 0
      body_utf16_length: 65507
      body_fingerprint: e242a2cbaab799f2
      discussion_fingerprint: 1e3b9f3c5c2a4d86
author_G04: PENDING_POST_PUBLICATION
mainline_acceptance: PENDING
write_retry_log: not_needed（作者冻结，无本席远端写入）
self_check:
  verified_claims: 8
  quotes_reconfirmed: 8
  downgraded_to_inferred: 0
D00:
- R188-01
- R188-02
- R188-03
stage2:
  full_local_P9: NOT_RUN
  preprocessor: NOT_RUN
  compile_and_link: NOT_RUN
  project_programs_and_scripts: NOT_RUN
  graphviz: NOT_RUN
  VM: NOT_RUN
  physical_system: NOT_RUN
  real_IO: NOT_RUN
  security_tests: NOT_RUN
  project_runtime: NOT_RUN
---

# 第 189 批 · ATA 磁盘命名

六组普通字节计算逐案一致。五组成功，一组在写过尾部字母后返回 −22。固定探测路径按四个初始化表项取名，每个源名的复制长度为三个字节。

| 文件 | 覆盖与消费入口 |
| --- | --- |
| MANIFEST.md | 本索引、初始门、六件定位、证据计数及三项补正入口 |
| kernel-ata-disk-naming.md | 六案主表、八项合计及四个静态表项。[MD 主表首案 L198](kernel-ata-disk-naming.md#L198) · [MD 合计 L211](kernel-ata-disk-naming.md#L211) · [MD 源名表首项 L219](kernel-ata-disk-naming.md#L219) |
| facts-and-boundaries.yaml | 两路逐轮演算、原始合计、四个初始化项、图节点、边和证据键表。[FY 首案 L129–229](facts-and-boundaries.yaml#L129-L229) · [FY totals L739–747](facts-and-boundaries.yaml#L739-L747) · [FY probe_rows L767–855](facts-and-boundaries.yaml#L767-L855) · [FY evidence_index L113–127](facts-and-boundaries.yaml#L113-L127) · [FY 节点 L857–914](facts-and-boundaries.yaml#L857-L914) · [FY 边 L915–1178](facts-and-boundaries.yaml#L915-L1178) |
| kernel-ata-disk-naming-paths.dot | 事实图的同序文本表达。[DT 节点 L50–68](kernel-ata-disk-naming-paths.dot#L50-L68) · [DT 边 L70–91](kernel-ata-disk-naming-paths.dot#L70-L91) |
| deferred-findings.yaml | 三项现有补正、历史签闭、继承待证及两项新增待证。[DF D00 记录 L666–719](deferred-findings.yaml#L666-L719) · [DF U189 L2125–2189](deferred-findings.yaml#L2125-L2189) |
| evidence.md | 八窗原字节、两图摘要、两条分支及旧键表。[EV 八窗 L237–324](evidence.md#L237-L324) · [EV R188-01 L348](evidence.md#L348) |

总计按 cases、success、einval、guard_checks、letter_writes、terminator_stores、move_bytes、prefix_bytes 排列为 `6/5/1/11/10/6/14/10`。[MD 合计 L211](kernel-ata-disk-naming.md#L211) · [FY 合计 L739–747](facts-and-boundaries.yaml#L739-L747) · [FY 两路合计 L748–766](facts-and-boundaries.yaml#L748-L766)

## R188-01 图边的证据键

按本件这一行的两个入口分别取旧事实件的键定义和边列表。删键对照只在内存改变定义副本。

| 补正 | 原键表 | 原边表 | 定义／有序引用次数／边数／未解键 | 删除单键后的读数 | 受影响的原边 ID（原序） |
| --- | --- | --- | --- | --- | --- |
| R188-01 | [F188 evidence_index L193–241](https://github.com/08822407d/MyOS2/blob/40460128d004/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/facts-and-boundaries.yaml#L193-L241) | [F188 edges L838–1037](https://github.com/08822407d/MyOS2/blob/40460128d004/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/facts-and-boundaries.yaml#L838-L1037) | 13/76/25/0 | `E09` ／ 25 条边 ／ 缺 1 键 ／ 影响 6 边 | `field.clear_select`、`return.lba4`、`return.lba2`、`return.current_chs`、`return.default_chs`、`field.write_done` |

原统计与登记见 [E188 登记](https://github.com/08822407d/MyOS2/blob/40460128d004/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/evidence.md#L108-L120)、[E188 统计](https://github.com/08822407d/MyOS2/blob/40460128d004/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/evidence.md#L273-L278)、[M188 登记](https://github.com/08822407d/MyOS2/blob/40460128d004/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/MANIFEST.md#L437-L451)、[M188 统计](https://github.com/08822407d/MyOS2/blob/40460128d004/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/MANIFEST.md#L598-L602)。本件为 索引 的单独入口，R188-01 为 OPEN，已补正，待独审。

## R188-02 两笔版本记录

每行给原对象的路径、提交、Git Blob、SHA-256、字节数及有序身份数组。原记录和复用记录的来源各自固定。

| 版本键 | 原对象路径 | 提交短12 | Blob 短12 | SHA-256 短12 | 字节 | 原身份物理行（依序） | 188 复用数 | 187 原记录 | 188 复用记录 | 本批延期件行 |
| --- | --- | --- | --- | --- | ---: | --- | ---: | --- | --- | --- |
| `A186` | `agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BITMAP-COMPLEMENT-186-review.md` | `0887d2907f15` | `2da8cfcd5815` | `5d121d16803e` | 36684 | [L29 followup_id: CORE-KERNEL-BITMAP-COMPLEMENT-186](https://github.com/08822407d/MyOS2/blob/0887d2907f15/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BITMAP-COMPLEMENT-186-review.md#L29) · [L91 followup_id: CORE-KERNEL-BITMAP-COMPLEMENT-186](https://github.com/08822407d/MyOS2/blob/0887d2907f15/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BITMAP-COMPLEMENT-186-review.md#L91) · [L101 authored_by: MYOS2-LEAD-002-CODEX-REVIEW-186](https://github.com/08822407d/MyOS2/blob/0887d2907f15/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BITMAP-COMPLEMENT-186-review.md#L101) | 1 | [D187 L137–149](https://github.com/08822407d/MyOS2/blob/c7ec472fb901/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/deferred-findings.yaml#L137-L149) | [D188 L406–418](https://github.com/08822407d/MyOS2/blob/40460128d004/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/deferred-findings.yaml#L406-L418) | [DF A186 L721](deferred-findings.yaml#L721) |
| `Deferred186` | `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/deferred-findings.yaml` | `a920ec4d1014` | `56094b21993c` | `f10fc78cfaee` | 113657 | [L3 followup_id: CORE-KERNEL-BITMAP-COMPLEMENT-186](https://github.com/08822407d/MyOS2/blob/a920ec4d1014/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/deferred-findings.yaml#L3) | 43 | [D187 L158–166](https://github.com/08822407d/MyOS2/blob/c7ec472fb901/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/deferred-findings.yaml#L158-L166) | [D188 L397–405](https://github.com/08822407d/MyOS2/blob/40460128d004/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/deferred-findings.yaml#L397-L405) | [DF Deferred186 L722](deferred-findings.yaml#L722) |

两笔的六类字段各自等同，版本 2/2。历史签闭记录中有 14 笔 prior_source.key，继承技术记录中有 30 笔。只删 A186 身份数组末项后，唯一缺项是 L101 `authored_by: MYOS2-LEAD-002-CODEX-REVIEW-186`。L29、L91 仍可定位。[D188 L239–375](https://github.com/08822407d/MyOS2/blob/40460128d004/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/deferred-findings.yaml#L239-L375) · [D188 L433–899](https://github.com/08822407d/MyOS2/blob/40460128d004/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/deferred-findings.yaml#L433-L899) · [DF 复用数及内存对照 L723–751](deferred-findings.yaml#L723-L751)

## R188-03 旧检查、原签署和本批重开依据

| 历史条目 | 历史状态 | 189 完整记录 |
| --- | --- | --- |
| `CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183::R183-01` | CLOSED | [DF 旧检查、签署、重开 L985–1067](deferred-findings.yaml#L985-L1067) |
| `CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-01` | CLOSED | [DF 旧检查、签署、重开 L1068–1142](deferred-findings.yaml#L1068-L1142) |
| `CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-02` | CLOSED | [DF 旧检查、签署、重开 L1143–1217](deferred-findings.yaml#L1143-L1217) |

R188 三项均为 OPEN，已补正，待独审。历史签闭共 17 条，含 188 独审签闭的 R187-01。技术待证有 34 条继承及 2 条新增，共 36 条。[R188 签闭原行](https://github.com/08822407d/MyOS2/blob/476080339aea/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188-review.md#L229) · [DF 历史签闭计数 L1306](deferred-findings.yaml#L1306) · [DF 技术继承计数 L2124](deferred-findings.yaml#L2124) · [DF 新增技术待证 L2125–2189](deferred-findings.yaml#L2125-L2189) · [DF 技术待证总数 L2190](deferred-findings.yaml#L2190)

## 当前边界

正式引文仅在证据件，P6 为 8/8/0。两处历史分支金丝雀在各自一侧逐字命中，实时 direct master 与固定 time 在两处同 Blob。实时身份按完整引用和提交对象核验。完整本地 P9 和项目运行均为 NOT_RUN。[F L41](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L41) · [P L79](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/debug/panic.c#L79) · [FH L40](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/scripts/options_flags.cmake#L40) · [PH L79](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/debug/panic.c#L79) · [FD L41](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/scripts/options_flags.cmake#L41) · [PD L79](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/debug/panic.c#L79)

当前为本人冻结候选。X14 负责正式发表，本人随后完成 G04，主线独立验收为 PENDING。[第 188 批发布检查点](https://github.com/08822407d/MyOS2/blob/476080339aea/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-12-ata-capacity188-reviewed-ata-disk-naming189.md#L76-L103) · [发表及回读顺序](https://github.com/08822407d/MyOS2/blob/476080339aea/agent-workspace/lead/MYOS2-LEAD-002/259-kernel-ata-disk-naming-contract.md#L249-L256)
