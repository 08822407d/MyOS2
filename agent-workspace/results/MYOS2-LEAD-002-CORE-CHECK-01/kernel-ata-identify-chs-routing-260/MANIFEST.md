---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-ATA-IDENTIFY-CHS-ROUTING-260
batch: 260
phase: 2
record_type: author_manifest
evidence_class: 固定原文与普通识别字静态分析
produced_by: gpt-6.2-sol
model_per_owner: gpt-6.2-sol / max
date: '2026-12-29'
date_timezone: Asia/Shanghai
base_snapshot: time @ a039d9803ade（短12）
inputs_read:
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-chs-routing-260/kernel-ata-identify-chs-routing.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-chs-routing-260/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-chs-routing-260/kernel-ata-identify-chs-routing-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-chs-routing-260/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-chs-routing-260/evidence.md
- agent-workspace/conventions.md
- agent-workspace/tasks/00-gpt-task-protocol-v2.md
- agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md
- agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
- agent-workspace/README.md
- agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md
- agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md
- agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md
- agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md
- agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md
- agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md
- agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md
- agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md
- agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md
- agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md
- agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md
- agent-workspace/lead/MYOS2-LEAD-002/330-kernel-ata-identify-chs-routing-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-DPA-TPH-FIELDS-259-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-29-pcie-dpa-tph-fields259-reviewed-ata-identify-chs-routing260.md
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
- Meta-Agent:reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/06-independent-design/49-common-guidance-1.1-r10.359-release.md
- Meta-Agent:reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/04-pack.md
- Meta-Agent:reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/05-distribution.md
- Meta-Agent:current/behavior-guidance-entry.md
- Meta-Agent:agent-guidance/model-registry.md
- Mnemosyne:README.md
- Mnemosyne:commands/receive-mnemosyne-handoff.md
- Mnemosyne:current/human-approved-spec.md
- Mnemosyne:notes/registries/project-research-display-name-registry-v0.1.md
- Meta-Agent:07-review-kit.tar.gz!README.md
- Meta-Agent:07-review-kit.tar.gz!archive/agent-guidance/norm-candidates/README.md
- Meta-Agent:07-review-kit.tar.gz!FULL-RULES.md
status: final
open_questions:
- 四项文档补证及有关集合待具名独审。
- MyOS2:260:U260-01 待指定构建、同次 ATA 识别与分路采用的直接原证。
signed_by: MYOS2-LEAD-002-CODEX-EXEC-120
author_task_id: 01a2c193-814f-7230-b2e6-89ef20924a65
turn_id: 01a2c193-91a2-7c82-8883-2a62f8296cd9
client_model: gpt-6.2-sol
client_reasoning_effort: max
backend_attestation: UNATTESTED
subscription: existing_only
signed_at: '2026-12-29T20:10:39.637871+08:00'
sample_return:
  ordinal: 894
  physical: 895
  utc: '2026-12-29T12:10:25.369Z'
  sha256_short12: 9a0f5250e4f6
sample_sha256_short12: b7402bffce6b
P13:
  native:
    ordinal: 895
    physical: 896
    utc: '2026-12-29T12:10:25.369Z'
    sha256_short12: 245bd74eeaf1
  order:
  - input_tokens
  - cached_input_tokens
  - cache_write_input_tokens
  - output_tokens
  - reasoning_output_tokens
  - total_tokens
  last:
  - 127538
  - 127347
  - 0
  - 106
  - 0
  - 127644
  total:
  - 34555322
  - 33995133
  - 0
  - 86109
  - 15260
  - 34641431
  peak_native:
    ordinal: 634
    physical: 635
    utc: '2026-12-29T11:55:21.450Z'
    sha256_short12: c1dd85ee2f7e
  peak_last:
  - 449400
  - 448533
  - 0
  - 579
  - 101
  - 449979
  peak_total:
  - 31181692
  - 30743565
  - 0
  - 51161
  - 9272
  - 31232853
  context_window: 475000
normalized_signature_short12: cea02b8d54b4
signature_file_short12: a678f24e0ca3
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
project_scripts: NOT_RUN
compilation: NOT_RUN
preprocessing: NOT_RUN
linking: NOT_RUN
bytecode_inspection: NOT_RUN
graphviz: NOT_RUN
simulation: NOT_RUN
hardware: NOT_RUN
physical_io: NOT_RUN
security_testing: NOT_RUN
cryptanalysis: NOT_RUN
graph_counts:
- 560
- 404
- 156
- 456
sample_counts:
- 112
- 68
- 44
- 76
P6: &id001
  verified_claims: 14
  quotes_reconfirmed: 14
  downgraded_to_inferred: 0
ordinary_windows: 27
current_state:
- 157
- 4
- 110
- 271
source_publication_refs:
  lead: f908be6058f9
  execution_start: d868bdc308dc
  time: a039d9803ade
  direct_master: 265f8a5a04cd
  historical_master: e8e60cd19540
G00: PASS
G04: PENDING_POST_PUBLICATION
formal_acceptance: PENDING
startup_selfcheck_quote: 2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。
read_channel: local fixed Git objects and G00 GitHub readback
branch_canary_quotes:
  CF.time: "\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\"
  PN.time: "\tthis_cpu = smp_processor_id();"
self_check: *id001
symbols_referenced:
- ata_id_is_ata
- ata_id_removable
- ata_id_cdb_intr
- ata_id_has_dma
- ata_id_has_lba
- ata_id_iordy_disable
- ata_id_has_iordy
- ata_dev_config_chs
- ata_id_current_chs_valid
- ata_dev_config_lba
- ata_dev_configure
- mykernel/include/linux/drivers/ata.h
- mykernel/drivers/ata/libata-core.c
- mykernel/include/linux/drivers/libata.h
- mykernel/include/linux/kernel/asm-generic/int-ll64.h
- mykernel/include/uapi/asm-generic/int-ll64.h
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
- mykernel/drivers/ata/libata.h
- mykernel/drivers/ata/myos_libata.c
- ata_dev_s.id
- ata_dev_s.cylinders
- ata_dev_s.heads
- ata_dev_s.sectors
previous_manifest:
  freeze:
    name: MANIFEST.md
    blob: 411dee4d9f67
    five:
    - 90617
    - 383
    - 0
    - 0
    - 8e8360444de5
  signature:
    signed_by: MYOS2-LEAD-002-CODEX-EXEC-120
    author_task_id: 01a2c193-814f-7230-b2e6-89ef20924a65
    turn_id: 01a2c193-91a2-7c82-8883-2a62f8296cd9
    client_model: gpt-6.2-sol
    client_reasoning_effort: max
    backend_attestation: UNATTESTED
    subscription: existing_only
    signed_at: '2026-12-29T20:05:19.651261+08:00'
    sample_return:
      ordinal: 776
      physical: 777
      utc: '2026-12-29T12:05:08.456Z'
      sha256_short12: 8e8b79dfe3a2
    sample_sha256_short12: 668f9a16b332
    P13:
      native:
        ordinal: 777
        physical: 778
        utc: '2026-12-29T12:05:08.456Z'
        sha256_short12: c4ff6b5cc22f
      order:
      - input_tokens
      - cached_input_tokens
      - cache_write_input_tokens
      - output_tokens
      - reasoning_output_tokens
      - total_tokens
      last:
      - 106025
      - 102009
      - 0
      - 334
      - 84
      - 106359
      total:
      - 32645812
      - 32107184
      - 0
      - 71805
      - 10798
      - 32717617
      peak_native:
        ordinal: 634
        physical: 635
        utc: '2026-12-29T11:55:21.450Z'
        sha256_short12: c1dd85ee2f7e
      peak_last:
      - 449400
      - 448533
      - 0
      - 579
      - 101
      - 449979
      peak_total:
      - 31181692
      - 30743565
      - 0
      - 51161
      - 9272
      - 31232853
      context_window: 475000
    normalized_signature_short12: 727999c0bcb9
    signature_file_short12: 9e619d99b319
  reason: 本席成品复核补齐 P3/P6 固定字段，订正 P9 项号。
graph_revision:
  sequence: 双字节图的外层注释和受其字节范围约束的六件引用复取。
  first_gap_original:
    signed_by: MYOS2-LEAD-002-CODEX-EXEC-120
    author_task_id: 01a2c193-814f-7230-b2e6-89ef20924a65
    turn_id: 01a2c193-91a2-7c82-8883-2a62f8296cd9
    client_model: gpt-6.2-sol
    client_reasoning_effort: max
    backend_attestation: UNATTESTED
    subscription: existing_only
    signed_at: '2026-12-29T20:00:41.020751+08:00'
    sample_return:
      ordinal: 633
      physical: 634
      utc: '2026-12-29T11:55:21.450Z'
      sha256_short12: a0a502fcbbb8
    sample_sha256_short12: '159072002171'
    P13:
      native:
        ordinal: 695
        physical: 696
        utc: '2026-12-29T11:59:07.689Z'
        sha256_short12: b6b09ebd6ac5
      order:
      - input_tokens
      - cached_input_tokens
      - cache_write_input_tokens
      - output_tokens
      - reasoning_output_tokens
      - total_tokens
      last:
      - 77521
      - 74722
      - 0
      - 296
      - 49
      - 77817
      total:
      - 31613174
      - 31103083
      - 0
      - 54843
      - 9614
      - 31668017
      peak_native:
        ordinal: 634
        physical: 635
        utc: '2026-12-29T11:55:21.450Z'
        sha256_short12: c1dd85ee2f7e
      peak_last:
      - 449400
      - 448533
      - 0
      - 579
      - 101
      - 449979
      peak_total:
      - 31181692
      - 30743565
      - 0
      - 51161
      - 9272
      - 31232853
      context_window: 475000
    normalized_signature_short12: e733edb440b2
    signature_file_short12: 3aebffe03167
  first_gap_unchanged: 3395de5ea931
  superseded:
    B:
      freeze:
        name: kernel-ata-identify-chs-routing-paths.dot
        blob: 1ba6a21aa6d2
        five:
        - 328130
        - 1593
        - 0
        - 0
        - 3a93088dce53
      signature:
        signed_by: MYOS2-LEAD-002-CODEX-EXEC-120
        author_task_id: 01a2c193-814f-7230-b2e6-89ef20924a65
        turn_id: 01a2c193-91a2-7c82-8883-2a62f8296cd9
        client_model: gpt-6.2-sol
        client_reasoning_effort: max
        backend_attestation: UNATTESTED
        subscription: existing_only
        signed_at: '2026-12-29T19:44:36.173217+08:00'
        sample_return:
          ordinal: 376
          physical: 377
          utc: '2026-12-29T11:44:31.362Z'
          sha256_short12: d48a592896d9
        sample_sha256_short12: c11bab00bc3f
        P13:
          native:
            ordinal: 377
            physical: 378
            utc: '2026-12-29T11:44:31.362Z'
            sha256_short12: c4b9a8cf539d
          order:
          - input_tokens
          - cached_input_tokens
          - cache_write_input_tokens
          - output_tokens
          - reasoning_output_tokens
          - total_tokens
          last:
          - 386897
          - 386628
          - 0
          - 77
          - 0
          - 386974
          total:
          - 15452210
          - 15070359
          - 0
          - 23707
          - 4380
          - 15475917
          peak_native:
            ordinal: 377
            physical: 378
            utc: '2026-12-29T11:44:31.362Z'
            sha256_short12: c4b9a8cf539d
          peak_last:
          - 386897
          - 386628
          - 0
          - 77
          - 0
          - 386974
          peak_total:
          - 15452210
          - 15070359
          - 0
          - 23707
          - 4380
          - 15475917
          context_window: 475000
        normalized_signature_short12: 59a7af990f64
        signature_file_short12: f09bb5b455cd
    D:
      freeze:
        name: deferred-findings.yaml
        blob: 5b1e16b7c000
        five:
        - 4877472
        - 1225
        - 0
        - 0
        - f688feff2a27
      signature:
        signed_by: MYOS2-LEAD-002-CODEX-EXEC-120
        author_task_id: 01a2c193-814f-7230-b2e6-89ef20924a65
        turn_id: 01a2c193-91a2-7c82-8883-2a62f8296cd9
        client_model: gpt-6.2-sol
        client_reasoning_effort: max
        backend_attestation: UNATTESTED
        subscription: existing_only
        signed_at: '2026-12-29T20:00:55.042841+08:00'
        sample_return:
          ordinal: 708
          physical: 709
          utc: '2026-12-29T12:00:46.564Z'
          sha256_short12: 3fa1a588014e
        sample_sha256_short12: 1fadd2dd711a
        P13:
          native:
            ordinal: 709
            physical: 710
            utc: '2026-12-29T12:00:46.565Z'
            sha256_short12: ff3bbbbfe388
          order:
          - input_tokens
          - cached_input_tokens
          - cache_write_input_tokens
          - output_tokens
          - reasoning_output_tokens
          - total_tokens
          last:
          - 85342
          - 80738
          - 0
          - 186
          - 86
          - 85528
          total:
          - 31779257
          - 31261339
          - 0
          - 59562
          - 9746
          - 31838819
          peak_native:
            ordinal: 634
            physical: 635
            utc: '2026-12-29T11:55:21.450Z'
            sha256_short12: c1dd85ee2f7e
          peak_last:
          - 449400
          - 448533
          - 0
          - 579
          - 101
          - 449979
          peak_total:
          - 31181692
          - 30743565
          - 0
          - 51161
          - 9272
          - 31232853
          context_window: 475000
        normalized_signature_short12: 460383e688f5
        signature_file_short12: 0140d5305406
    T:
      freeze:
        name: kernel-ata-identify-chs-routing.md
        blob: 7868723622aa
        five:
        - 189520
        - 1394
        - 0
        - 0
        - af0ffc0b1091
      signature:
        signed_by: MYOS2-LEAD-002-CODEX-EXEC-120
        author_task_id: 01a2c193-814f-7230-b2e6-89ef20924a65
        turn_id: 01a2c193-91a2-7c82-8883-2a62f8296cd9
        client_model: gpt-6.2-sol
        client_reasoning_effort: max
        backend_attestation: UNATTESTED
        subscription: existing_only
        signed_at: '2026-12-29T20:02:25.328318+08:00'
        sample_return:
          ordinal: 725
          physical: 726
          utc: '2026-12-29T12:02:16.322Z'
          sha256_short12: 0b9d6266c14a
        sample_sha256_short12: 0695ecc771de
        P13:
          native:
            ordinal: 726
            physical: 727
            utc: '2026-12-29T12:02:16.322Z'
            sha256_short12: e7f8b52c5149
          order:
          - input_tokens
          - cached_input_tokens
          - cache_write_input_tokens
          - output_tokens
          - reasoning_output_tokens
          - total_tokens
          last:
          - 87923
          - 85573
          - 0
          - 3956
          - 322
          - 91879
          total:
          - 31952756
          - 31432251
          - 0
          - 63862
          - 10126
          - 32016618
          peak_native:
            ordinal: 634
            physical: 635
            utc: '2026-12-29T11:55:21.450Z'
            sha256_short12: c1dd85ee2f7e
          peak_last:
          - 449400
          - 448533
          - 0
          - 579
          - 101
          - 449979
          peak_total:
          - 31181692
          - 30743565
          - 0
          - 51161
          - 9272
          - 31232853
          context_window: 475000
        normalized_signature_short12: f20b7550eac3
        signature_file_short12: d5bd7661479d
    E:
      freeze:
        name: evidence.md
        blob: 8c5999523692
        five:
        - 706993
        - 1216
        - 0
        - 316
        - 0a3229cee171
      signature:
        signed_by: MYOS2-LEAD-002-CODEX-EXEC-120
        author_task_id: 01a2c193-814f-7230-b2e6-89ef20924a65
        turn_id: 01a2c193-91a2-7c82-8883-2a62f8296cd9
        client_model: gpt-6.2-sol
        client_reasoning_effort: max
        backend_attestation: UNATTESTED
        subscription: existing_only
        signed_at: '2026-12-29T20:03:23.777382+08:00'
        sample_return:
          ordinal: 740
          physical: 741
          utc: '2026-12-29T12:03:11.130Z'
          sha256_short12: 11ed2a2a33ed
        sample_sha256_short12: 3bdcdfeff90a
        P13:
          native:
            ordinal: 741
            physical: 742
            utc: '2026-12-29T12:03:11.131Z'
            sha256_short12: a52c5a79fa2a
          order:
          - input_tokens
          - cached_input_tokens
          - cache_write_input_tokens
          - output_tokens
          - reasoning_output_tokens
          - total_tokens
          last:
          - 94520
          - 91922
          - 0
          - 2204
          - 78
          - 96724
          total:
          - 32139201
          - 31612093
          - 0
          - 66419
          - 10294
          - 32205620
          peak_native:
            ordinal: 634
            physical: 635
            utc: '2026-12-29T11:55:21.450Z'
            sha256_short12: c1dd85ee2f7e
          peak_last:
          - 449400
          - 448533
          - 0
          - 579
          - 101
          - 449979
          peak_total:
          - 31181692
          - 30743565
          - 0
          - 51161
          - 9272
          - 31232853
          context_window: 475000
        normalized_signature_short12: 7335f4c7c50b
        signature_file_short12: 63f240553eb0
    COMPARE:
      signed_by: MYOS2-LEAD-002-CODEX-EXEC-120
      author_task_id: 01a2c193-814f-7230-b2e6-89ef20924a65
      turn_id: 01a2c193-91a2-7c82-8883-2a62f8296cd9
      client_model: gpt-6.2-sol
      client_reasoning_effort: max
      backend_attestation: UNATTESTED
      subscription: existing_only
      signed_at: '2026-12-29T19:44:43.386115+08:00'
      sample_return:
        ordinal: 386
        physical: 387
        utc: '2026-12-29T11:44:40.091Z'
        sha256_short12: 6202dc80bd11
      sample_sha256_short12: 56a5ed967010
      P13:
        native:
          ordinal: 387
          physical: 388
          utc: '2026-12-29T11:44:40.092Z'
          sha256_short12: 89d4193f3d51
        order:
        - input_tokens
        - cached_input_tokens
        - cache_write_input_tokens
        - output_tokens
        - reasoning_output_tokens
        - total_tokens
        last:
        - 387254
        - 387018
        - 0
        - 78
        - 0
        - 387332
        total:
        - 16226485
        - 15844271
        - 0
        - 23883
        - 4380
        - 16250368
        peak_native:
          ordinal: 387
          physical: 388
          utc: '2026-12-29T11:44:40.092Z'
          sha256_short12: 89d4193f3d51
        peak_last:
        - 387254
        - 387018
        - 0
        - 78
        - 0
        - 387332
        peak_total:
        - 16226485
        - 15844271
        - 0
        - 23883
        - 4380
        - 16250368
        context_window: 475000
      normalized_signature_short12: f2c10c10edfe
      signature_file_short12: c241169db72f
    M:
      freeze:
        name: MANIFEST.md
        blob: ff5d2236deb4
        five:
        - 93299
        - 491
        - 0
        - 0
        - 593b49a492fe
      signature:
        signed_by: MYOS2-LEAD-002-CODEX-EXEC-120
        author_task_id: 01a2c193-814f-7230-b2e6-89ef20924a65
        turn_id: 01a2c193-91a2-7c82-8883-2a62f8296cd9
        client_model: gpt-6.2-sol
        client_reasoning_effort: max
        backend_attestation: UNATTESTED
        subscription: existing_only
        signed_at: '2026-12-29T20:06:52.889591+08:00'
        sample_return:
          ordinal: 817
          physical: 818
          utc: '2026-12-29T12:06:42.796Z'
          sha256_short12: e09f216a45c9
        sample_sha256_short12: 3469cb2538cb
        P13:
          native:
            ordinal: 818
            physical: 819
            utc: '2026-12-29T12:06:42.797Z'
            sha256_short12: 2662c0b1922c
          order:
          - input_tokens
          - cached_input_tokens
          - cache_write_input_tokens
          - output_tokens
          - reasoning_output_tokens
          - total_tokens
          last:
          - 114294
          - 111948
          - 0
          - 2324
          - 633
          - 116618
          total:
          - 33195596
          - 32648684
          - 0
          - 76046
          - 12478
          - 33271642
          peak_native:
            ordinal: 634
            physical: 635
            utc: '2026-12-29T11:55:21.450Z'
            sha256_short12: c1dd85ee2f7e
          peak_last:
          - 449400
          - 448533
          - 0
          - 579
          - 101
          - 449979
          peak_total:
          - 31181692
          - 30743565
          - 0
          - 51161
          - 9272
          - 31232853
          context_window: 475000
        normalized_signature_short12: 241d10808346
        signature_file_short12: 65f6617f5bfb
---

# 第 260 批 ATA 静态分析交付清单

工作范围是 ATA 识别字 W0/W49 的七种有型结果、配置调用分路、CHS 短路及几何回填。阶段 2 的 20 个普通值算例，两图共 560/404/156/456，每项依次为格／有值／空／事件。指定四案双侧 112/68/44/76。此前 157 项关闭、4 项文档开放和 109 个旧技术门均保留。本席另登记一个真实设备证据缺口，总账 157/4/110/271，作者 D00-260 原冻为空，待独审和主线裁定。

## 六件及各件来源

本清单 MANIFEST.md 署时基于后列五件最终冻结原字节。按正文、两图、未结和证据分别列实际用处及每件 Blob 和五数。

| 文件 | 实际用处 | Git Blob 短12 | 五数 |
| --- | --- | --- | --- |
| kernel-ata-identify-chs-routing.md | 20 案和 280 格第三种复算 | ee1d12abf5ad | 189522/1394/0/0/a8f6bbfd8611 |
| facts-and-boundaries.yaml | 主机序 u16 图，280 格 | 995ee062c076 | 273746/1603/0/0/e66af1c03901 |
| kernel-ata-identify-chs-routing-paths.dot | 双字节 DOT 图，280 格 | 7769a681899e | 332280/1599/0/0/15a5290bb422 |
| deferred-findings.yaml | 历史文档、技术门和阶段逐项实证 | d5ac81cbec04 | 4918530/1226/0/0/71708c4882f6 |
| evidence.md | 两图原物逐格与 Q/O 精确源文 | f9a9934a962f | 707010/1216/0/316/7644b24697ce |

<!-- M.files -->
```jsonl
{"side":"T","artifact":{"name":"kernel-ata-identify-chs-routing.md","blob":"ee1d12abf5ad","five":[189522,1394,0,0,"a8f6bbfd8611"]},"uses":[{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-chs-routing-260/kernel-ata-identify-chs-routing.md","version":"EXEC-120 作者冻结","blob":"ee1d12abf5ad","file_five":[189522,1394,0,0,"a8f6bbfd8611"],"key":"T.cases","used_at":"主文 20 案复算","lines":[1025,1044],"byte_range":[22242,47853],"five":[25611,20,0,0,"b682ff837449"]},{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-chs-routing-260/kernel-ata-identify-chs-routing.md","version":"EXEC-120 作者冻结","blob":"ee1d12abf5ad","file_five":[189522,1394,0,0,"a8f6bbfd8611"],"key":"T.slots","used_at":"实际 280 条第三算法","lines":[1049,1328],"byte_range":[47884,152356],"five":[104472,280,0,0,"c9b1694fc23d"]},{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-chs-routing-260/kernel-ata-identify-chs-routing.md","version":"EXEC-120 作者冻结","blob":"ee1d12abf5ad","file_five":[189522,1394,0,0,"a8f6bbfd8611"],"key":"T.totals","used_at":"主文实取总账","lines":[1393,1393],"byte_range":[189332,189518],"five":[186,1,0,0,"696c2e8c738b"]}],"actual_signature":{"signed_by":"MYOS2-LEAD-002-CODEX-EXEC-120","author_task_id":"01a2c193-814f-7230-b2e6-89ef20924a65","turn_id":"01a2c193-91a2-7c82-8883-2a62f8296cd9","client_model":"gpt-6.2-sol","client_reasoning_effort":"max","backend_attestation":"UNATTESTED","subscription":"existing_only","signed_at":"2026-12-29T20:10:21.010121+08:00","sample_return":{"ordinal":884,"physical":885,"utc":"2026-12-29T12:10:17.567Z","sha256_short12":"b36bfee82d9c"},"sample_sha256_short12":"0a94bd3067d6","P13":{"native":{"ordinal":885,"physical":886,"utc":"2026-12-29T12:10:17.567Z","sha256_short12":"b9013c6ad48a"},"order":["input_tokens","cached_input_tokens","cache_write_input_tokens","output_tokens","reasoning_output_tokens","total_tokens"],"last":[126961,125493,0,304,196,127265],"total":[34300434,33740828,0,85897,15260,34386331],"peak_native":{"ordinal":634,"physical":635,"utc":"2026-12-29T11:55:21.450Z","sha256_short12":"c1dd85ee2f7e"},"peak_last":[449400,448533,0,579,101,449979],"peak_total":[31181692,30743565,0,51161,9272,31232853],"context_window":475000},"normalized_signature_short12":"6b598335e780","signature_file_short12":"0486f4040dab"}}
{"side":"A","artifact":{"name":"facts-and-boundaries.yaml","blob":"995ee062c076","five":[273746,1603,0,0,"e66af1c03901"]},"uses":[{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-chs-routing-260/facts-and-boundaries.yaml","version":"EXEC-120 作者冻结","blob":"995ee062c076","file_five":[273746,1603,0,0,"e66af1c03901"],"key":"C01.E01..C20.E14","used_at":"按本图实际格字节反查，B 另核箭头","lines":[1324,1603],"byte_range":[35027,273746],"five":[238719,280,0,0,"b87064a683db"],"first":{"lines":[1324,1324],"byte_range":[35040,35516],"five":[476,0,0,0,"1436401afa36"]},"last":{"lines":[1603,1603],"byte_range":[272930,273745],"five":[815,0,0,0,"5424f3b1f3d5"]},"signed_by":"MYOS2-LEAD-002-CODEX-EXEC-120","signed_at":"2026-12-29T19:44:36.079711+08:00","signatures":{"sample_sha256_short12":"4925cbabd428","normalized_signature_short12":"53b9b30b0f09","signature_file_short12":"b92bd5d472d3"}}],"actual_signature":{"signed_by":"MYOS2-LEAD-002-CODEX-EXEC-120","author_task_id":"01a2c193-814f-7230-b2e6-89ef20924a65","turn_id":"01a2c193-91a2-7c82-8883-2a62f8296cd9","client_model":"gpt-6.2-sol","client_reasoning_effort":"max","backend_attestation":"UNATTESTED","subscription":"existing_only","signed_at":"2026-12-29T19:44:36.079711+08:00","sample_return":{"ordinal":371,"physical":372,"utc":"2026-12-29T11:44:27.992Z","sha256_short12":"fd7fd6cfd30d"},"sample_sha256_short12":"4925cbabd428","P13":{"native":{"ordinal":377,"physical":378,"utc":"2026-12-29T11:44:31.362Z","sha256_short12":"c4b9a8cf539d"},"order":["input_tokens","cached_input_tokens","cache_write_input_tokens","output_tokens","reasoning_output_tokens","total_tokens"],"last":[386897,386628,0,77,0,386974],"total":[15452210,15070359,0,23707,4380,15475917],"peak_native":{"ordinal":377,"physical":378,"utc":"2026-12-29T11:44:31.362Z","sha256_short12":"c4b9a8cf539d"},"peak_last":[386897,386628,0,77,0,386974],"peak_total":[15452210,15070359,0,23707,4380,15475917],"context_window":475000},"normalized_signature_short12":"53b9b30b0f09","signature_file_short12":"b92bd5d472d3"}}
{"side":"B","artifact":{"name":"kernel-ata-identify-chs-routing-paths.dot","blob":"7769a681899e","five":[332280,1599,0,0,"15a5290bb422"]},"uses":[{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-chs-routing-260/kernel-ata-identify-chs-routing-paths.dot","version":"EXEC-120 作者冻结","blob":"7769a681899e","file_five":[332280,1599,0,0,"15a5290bb422"],"key":"C01.E01..C20.E14","used_at":"按本图实际格字节反查，B 另核箭头","lines":[1319,1598],"byte_range":[39401,332278],"five":[292877,280,0,0,"ee3d287638c4"],"first":{"lines":[1319,1319],"byte_range":[39463,40013],"five":[550,0,0,0,"306bbcc593fd"]},"last":{"lines":[1598,1598],"byte_range":[331334,332275],"five":[941,0,0,0,"d2c8aa68242a"]},"signed_by":"MYOS2-LEAD-002-CODEX-EXEC-120","signed_at":"2026-12-29T20:09:31.464610+08:00","signatures":{"sample_sha256_short12":"8ed87dbb2f1e","normalized_signature_short12":"88b5f8e3f6a9","signature_file_short12":"ccceae226574"}}],"actual_signature":{"signed_by":"MYOS2-LEAD-002-CODEX-EXEC-120","author_task_id":"01a2c193-814f-7230-b2e6-89ef20924a65","turn_id":"01a2c193-91a2-7c82-8883-2a62f8296cd9","client_model":"gpt-6.2-sol","client_reasoning_effort":"max","backend_attestation":"UNATTESTED","subscription":"existing_only","signed_at":"2026-12-29T20:09:31.464610+08:00","sample_return":{"ordinal":853,"physical":854,"utc":"2026-12-29T12:09:25.858Z","sha256_short12":"6659dcd161d5"},"sample_sha256_short12":"8ed87dbb2f1e","P13":{"native":{"ordinal":854,"physical":855,"utc":"2026-12-29T12:09:25.859Z","sha256_short12":"c4d591883f25"},"order":["input_tokens","cached_input_tokens","cache_write_input_tokens","output_tokens","reasoning_output_tokens","total_tokens"],"last":[121887,121367,0,2964,1648,124851],"total":[33672646,33118129,0,83763,14914,33756409],"peak_native":{"ordinal":634,"physical":635,"utc":"2026-12-29T11:55:21.450Z","sha256_short12":"c1dd85ee2f7e"},"peak_last":[449400,448533,0,579,101,449979],"peak_total":[31181692,30743565,0,51161,9272,31232853],"context_window":475000},"normalized_signature_short12":"88b5f8e3f6a9","signature_file_short12":"ccceae226574"}}
{"side":"D","artifact":{"name":"deferred-findings.yaml","blob":"d5ac81cbec04","five":[4918530,1226,0,0,"71708c4882f6"]},"uses":[{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-chs-routing-260/deferred-findings.yaml","version":"EXEC-120 作者冻结","blob":"d5ac81cbec04","file_five":[4918530,1226,0,0,"71708c4882f6"],"key":"current_first_technical_gate:","used_at":"真实新门首登及自身四案原返","lines":[593,593],"byte_range":[41039,89441],"five":[48402,1,0,0,"f9fc683a86ab"]},{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-chs-routing-260/deferred-findings.yaml","version":"EXEC-120 作者冻结","blob":"d5ac81cbec04","file_five":[4918530,1226,0,0,"71708c4882f6"],"key":"document_members:","used_at":"161 个文档成员和 109 旧门的首版实证","lines":[652,815],"byte_range":[167646,711128],"five":[543482,164,0,0,"60a6ffa2ca3a"]},{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-chs-routing-260/deferred-findings.yaml","version":"EXEC-120 作者冻结","blob":"d5ac81cbec04","file_five":[4918530,1226,0,0,"71708c4882f6"],"key":"direct_repairs:","used_at":"四退项、既有闭项与本期 D00","lines":[926,932],"byte_range":[2087318,2215777],"five":[128459,7,0,0,"c6de34e65c33"]},{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-chs-routing-260/deferred-findings.yaml","version":"EXEC-120 作者冻结","blob":"d5ac81cbec04","file_five":[4918530,1226,0,0,"71708c4882f6"],"key":"historical_author_and_review_totals:","used_at":"44 期各自冻结／独审原值","lines":[941,941],"byte_range":[2254842,2254879],"five":[37,1,0,0,"0d57889de3f6"]},{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-chs-routing-260/deferred-findings.yaml","version":"EXEC-120 作者冻结","blob":"d5ac81cbec04","file_five":[4918530,1226,0,0,"71708c4882f6"],"key":"historical_stage_reads:","used_at":"120 历史阶段原返分计","lines":[1091,1091],"byte_range":[4309465,4309489],"five":[24,1,0,0,"67c07951cde0"]}],"actual_signature":{"signed_by":"MYOS2-LEAD-002-CODEX-EXEC-120","author_task_id":"01a2c193-814f-7230-b2e6-89ef20924a65","turn_id":"01a2c193-91a2-7c82-8883-2a62f8296cd9","client_model":"gpt-6.2-sol","client_reasoning_effort":"max","backend_attestation":"UNATTESTED","subscription":"existing_only","signed_at":"2026-12-29T20:10:16.808682+08:00","sample_return":{"ordinal":877,"physical":878,"utc":"2026-12-29T12:10:09.116Z","sha256_short12":"0e34dba660c5"},"sample_sha256_short12":"64aa6b3884e0","P13":{"native":{"ordinal":878,"physical":879,"utc":"2026-12-29T12:10:09.117Z","sha256_short12":"90d6caaf6479"},"order":["input_tokens","cached_input_tokens","cache_write_input_tokens","output_tokens","reasoning_output_tokens","total_tokens"],"last":[125496,125286,0,1415,70,126911],"total":[34173473,33615335,0,85593,15064,34259066],"peak_native":{"ordinal":634,"physical":635,"utc":"2026-12-29T11:55:21.450Z","sha256_short12":"c1dd85ee2f7e"},"peak_last":[449400,448533,0,579,101,449979],"peak_total":[31181692,30743565,0,51161,9272,31232853],"context_window":475000},"normalized_signature_short12":"22e01866bb28","signature_file_short12":"6c1822359fb2"}}
{"side":"E","artifact":{"name":"evidence.md","blob":"f9a9934a962f","five":[707010,1216,0,316,"7644b24697ce"]},"uses":[{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-chs-routing-260/evidence.md","version":"EXEC-120 作者冻结","blob":"f9a9934a962f","file_five":[707010,1216,0,316,"7644b24697ce"],"key":"E.pairs","used_at":"280 对两侧实际载荷","lines":[286,565],"byte_range":[7488,616285],"five":[608797,280,0,0,"f2722108d468"]},{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-chs-routing-260/evidence.md","version":"EXEC-120 作者冻结","blob":"f9a9934a962f","file_five":[707010,1216,0,316,"7644b24697ce"],"key":"### Q01 ","used_at":"正式 14 槽逐字重取","lines":[632,771],"byte_range":[653378,659796],"five":[6418,140,0,77,"2731e7dc8d27"]},{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-chs-routing-260/evidence.md","version":"EXEC-120 作者冻结","blob":"f9a9934a962f","file_five":[707010,1216,0,316,"7644b24697ce"],"key":"### O01 ","used_at":"普通 27 窗重取","lines":[775,1089],"byte_range":[659845,671232],"five":[11387,315,0,233,"a50e28b5e71e"]},{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-chs-routing-260/evidence.md","version":"EXEC-120 作者冻结","blob":"f9a9934a962f","file_five":[707010,1216,0,316,"7644b24697ce"],"key":"E.volumes","used_at":"E 从实际两图独立计数","lines":[1215,1215],"byte_range":[706815,707006],"five":[191,1,0,0,"af8f8e0900be"]}],"actual_signature":{"signed_by":"MYOS2-LEAD-002-CODEX-EXEC-120","author_task_id":"01a2c193-814f-7230-b2e6-89ef20924a65","turn_id":"01a2c193-91a2-7c82-8883-2a62f8296cd9","client_model":"gpt-6.2-sol","client_reasoning_effort":"max","backend_attestation":"UNATTESTED","subscription":"existing_only","signed_at":"2026-12-29T20:10:24.932703+08:00","sample_return":{"ordinal":889,"physical":890,"utc":"2026-12-29T12:10:21.191Z","sha256_short12":"272dcb0f9ae7"},"sample_sha256_short12":"f89487373608","P13":{"native":{"ordinal":890,"physical":891,"utc":"2026-12-29T12:10:21.191Z","sha256_short12":"cf7210de98e0"},"order":["input_tokens","cached_input_tokens","cache_write_input_tokens","output_tokens","reasoning_output_tokens","total_tokens"],"last":[127350,126958,0,106,0,127456],"total":[34427784,33867786,0,86003,15260,34513787],"peak_native":{"ordinal":634,"physical":635,"utc":"2026-12-29T11:55:21.450Z","sha256_short12":"c1dd85ee2f7e"},"peak_last":[449400,448533,0,579,101,449979],"peak_total":[31181692,30743565,0,51161,9272,31232853],"context_window":475000},"normalized_signature_short12":"ab4473e88d6e","signature_file_short12":"46c03d7ec2de"}}
```

## 开工三条原句及预检

本人先读 28 项规范、确认末段，随后逐段读同轮发布的 330 合同、259 裁定及其独审原稿、259 检查点。以下三句来自该固定发布提交。首次 G00 在实读之后完成。

### 唯一可写区

agent-workspace/conventions.md @ f908be6058f9 L6–6 [264,460) · 196/1/0/0/35a326e1d050。 [固定规范](https://github.com/08822407d/MyOS2/blob/f908be6058f9/agent-workspace/conventions.md#L6)

~~~text
2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。
~~~

### P2 标题

agent-workspace/tasks/00-gpt-task-protocol-v2.md @ f908be6058f9 L22–22 [1763,1824) · 61/1/0/0/face5cd8d85d。 [固定规范](https://github.com/08822407d/MyOS2/blob/f908be6058f9/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L22)

~~~text
## P2 · 引文锚定（每条 [VERIFIED] 的最低要求）
~~~

### 暂态读回重试原句

agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md @ f908be6058f9 L74–74 [5487,5776) · 289/1/0/0/5b7332ae86e9。 [固定规范](https://github.com/08822407d/MyOS2/blob/f908be6058f9/agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md#L74)

~~~text
“GitHub暂态异常不因一次失败直接停工；先核远端是否已写成，再按63号间隔重试，通常首次加三次。保持expected-head/force=false；未知并行写入不覆盖。记录实际重试和回读结果，不能把工具缺失推断成没有仓库权限。”
~~~


<!-- M.startup -->
```jsonl
{"name":"conventions","source":{"path":"agent-workspace/conventions.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"ca21465d1319","key":"conventions","used_at":"唯一可写区","lines":[6,6],"byte_range":[264,460],"five":[196,1,0,0,"35a326e1d050"]}}
{"name":"protocol","source":{"path":"agent-workspace/tasks/00-gpt-task-protocol-v2.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"ebb0e304cf48","key":"protocol","used_at":"P2 标题","lines":[22,22],"byte_range":[1763,1824],"five":[61,1,0,0,"face5cd8d85d"]}}
{"name":"retry","source":{"path":"agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"2dd70d822b3b","key":"retry","used_at":"暂态读回重试原句","lines":[74,74],"byte_range":[5487,5776],"five":[289,1,0,0,"5b7332ae86e9"]}}
```

<!-- M.G00 -->
```jsonl
{"initial_return":{"ordinal":317,"physical":318,"utc":"2026-12-29T11:39:22.091Z","sha256_short12":"93525faea193"},"at":"2026-12-29T19:39:16+08:00","private_record_short12":"d56e3b48500c","refs_short12":{"lead":"f908be6058f9","exec":"d868bdc308dc","time":"a039d9803ade","master":"265f8a5a04cd"},"historical_master_ref":"refs/heads/master","historical_master_short12":"e8e60cd19540","contract_blob":"36acc6ff2e99","old_discussion_equal":true,"discussion_counts":{"16":{"issue-comments":97,"inline-comments":0,"reviews":1},"17":{"issue-comments":521,"inline-comments":0,"reviews":30}},"pagination_counts":{"16":{"issue-comments":[97,0],"inline-comments":[0],"reviews":[1,0]},"17":{"issue-comments":[100,100,100,100,100,21,0],"inline-comments":[0],"reviews":[30,0]}},"markers_present_absent":[985,4144],"new_result_empty_at_capture":true,"publisher_lock_free":true}
```

<!-- M.read_rules -->
```jsonl
{"path":"agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"ddc6117ded77","key":"P11-01","used_at":"本人逐段实读待执行规范","lines":[1,610],"byte_range":[0,90690],"five":[90690,610,0,0,"199d80aca4e3"],"entry":0}
{"path":"agent-workspace/README.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"1deef3891013","key":"P11-02","used_at":"本人逐段实读待执行规范","lines":[1,52],"byte_range":[0,4893],"five":[4893,52,0,0,"3eacc59b473a"],"entry":1}
{"path":"agent-workspace/conventions.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"ca21465d1319","key":"P11-03","used_at":"本人逐段实读待执行规范","lines":[1,63],"byte_range":[0,6041],"five":[6041,63,0,0,"78cf52c177ed"],"entry":2}
{"path":"agent-workspace/tasks/00-gpt-task-protocol-v2.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"ebb0e304cf48","key":"P11-04","used_at":"本人逐段实读待执行规范","lines":[1,117],"byte_range":[0,10239],"five":[10239,117,0,0,"3a38f239f4a8"],"entry":3}
{"path":"agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"4d22d565ab9e","key":"P11-05","used_at":"本人逐段实读待执行规范","lines":[1,108],"byte_range":[0,9294],"five":[9294,108,0,0,"87611ad53e68"],"entry":4}
{"path":"agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"a0156f00594d","key":"P11-06","used_at":"本人逐段实读待执行规范","lines":[1,41],"byte_range":[0,3542],"five":[3542,41,0,0,"9fbdaf9a174b"],"entry":5}
{"path":"agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"9a8b0d039cef","key":"P11-07","used_at":"本人逐段实读待执行规范","lines":[1,45],"byte_range":[0,3392],"five":[3392,45,0,0,"3c4665950f27"],"entry":6}
{"path":"agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"2dd70d822b3b","key":"P11-08","used_at":"本人逐段实读待执行规范","lines":[1,79],"byte_range":[0,6281],"five":[6281,79,0,0,"a60f26834a71"],"entry":7}
{"path":"agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"3b92828411e5","key":"P11-09","used_at":"本人逐段实读待执行规范","lines":[1,68],"byte_range":[0,6476],"five":[6476,68,0,0,"4170527390d2"],"entry":8}
{"path":"agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"ae8f04daa248","key":"P11-10","used_at":"本人逐段实读待执行规范","lines":[1,58],"byte_range":[0,4821],"five":[4821,58,0,0,"e2f8e1ad062d"],"entry":9}
{"path":"agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"c84b0e04c524","key":"P11-11","used_at":"本人逐段实读待执行规范","lines":[1,65],"byte_range":[0,5479],"five":[5479,65,0,0,"256e51a561a5"],"entry":10}
{"path":"agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"a66d24912f6f","key":"P11-12","used_at":"本人逐段实读待执行规范","lines":[1,68],"byte_range":[0,7060],"five":[7060,68,0,0,"94610f2cbccc"],"entry":11}
{"path":"agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"9ad1f8667620","key":"P11-13","used_at":"本人逐段实读待执行规范","lines":[1,140],"byte_range":[0,15159],"five":[15159,140,0,0,"b48ecd092860"],"entry":12}
{"path":"agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"5f2b12f75534","key":"P11-14","used_at":"本人逐段实读待执行规范","lines":[1,59],"byte_range":[0,4714],"five":[4714,59,0,0,"078c013e797e"],"entry":13}
{"path":"agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"56dddd4d796d","key":"P11-15","used_at":"本人逐段实读待执行规范","lines":[1,67],"byte_range":[0,10466],"five":[10466,67,0,0,"15df133f06ce"],"entry":14}
{"path":"agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"968a986742bb","key":"P11-16","used_at":"本人逐段实读待执行规范","lines":[1,122],"byte_range":[0,14981],"five":[14981,122,0,0,"5663f6a293fe"],"entry":15}
{"path":"Meta-Agent:reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/06-independent-design/49-common-guidance-1.1-r10.359-release.md","version_short12":"016ab9422da4","lines":[1,17],"source_slice_sha256_short12":"747381e11a89","key":"P11-17","used_at":"本人逐段实读固定分发原件","entry":16}
{"path":"Meta-Agent:reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/04-pack.md","version_short12":"590e4eb16508","lines":[1,35],"source_slice_sha256_short12":"d93ef66c34dc","key":"P11-18","used_at":"本人逐段实读固定分发原件","entry":17}
{"path":"Meta-Agent:reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/05-distribution.md","version_short12":"590e4eb16508","lines":[1,33],"source_slice_sha256_short12":"2895ff5b585b","key":"P11-19","used_at":"本人逐段实读固定分发原件","entry":18}
{"path":"Meta-Agent:current/behavior-guidance-entry.md","version_short12":"b234c6c91a2e","lines":[1,49],"source_slice_sha256_short12":"b6f90a7ded46","key":"P11-20","used_at":"本人逐段实读固定分发原件","entry":19}
{"path":"Meta-Agent:agent-guidance/model-registry.md","version_short12":"b234c6c91a2e","lines":[1,94],"source_slice_sha256_short12":"d028276fd654","key":"P11-21","used_at":"本人逐段实读固定分发原件","entry":20}
{"path":"Mnemosyne:README.md","version_short12":"273f02080353","lines":[1,44],"source_slice_sha256_short12":"6470d9888f7e","key":"P11-22","used_at":"本人逐段实读固定分发原件","entry":21}
{"path":"Mnemosyne:commands/receive-mnemosyne-handoff.md","version_short12":"273f02080353","lines":[1,86],"source_slice_sha256_short12":"27c9c8ae49f3","key":"P11-23","used_at":"本人逐段实读固定分发原件","entry":22}
{"path":"Mnemosyne:current/human-approved-spec.md","version_short12":"273f02080353","lines":[186,205],"source_slice_sha256_short12":"6565dda20b88","key":"P11-24","used_at":"本人逐段实读固定分发原件","entry":23}
{"path":"Mnemosyne:notes/registries/project-research-display-name-registry-v0.1.md","version_short12":"273f02080353","lines":[445,595],"source_slice_sha256_short12":"44623fc0b5cd","key":"P11-25","used_at":"本人逐段实读固定分发原件","entry":24}
{"path":"Meta-Agent:07-review-kit.tar.gz!README.md","version_short12":"590e4eb16508","lines":[1,19],"source_slice_sha256_short12":"2022395d8ee4","key":"P11-26","used_at":"本人逐段实读固定分发原件","entry":25}
{"path":"Meta-Agent:07-review-kit.tar.gz!archive/agent-guidance/norm-candidates/README.md","version_short12":"590e4eb16508","lines":[1,94],"source_slice_sha256_short12":"8a04c2610fe0","key":"P11-27","used_at":"本人逐段实读固定分发原件","entry":26}
{"path":"Meta-Agent:07-review-kit.tar.gz!FULL-RULES.md","version_short12":"590e4eb16508","lines":[1,572],"source_slice_sha256_short12":"c875594cc212","key":"P11-28","used_at":"本人逐段实读固定分发原件","entry":27}
```

<!-- M.read_rule_returns -->
```jsonl
{"k":1,"pieces":[[0,1,294]],"ordinal":29,"returned_at":"2026-12-29T11:33:37.200Z","call_id":"call_25c9d7a3a52a49e6b9e53714c7b875e7","confirmed_at":"2026-12-29T19:33:40+08:00","last_line":{"entry":0,"line":294,"tail":""},"text_sha256_short12":"d275fbb20688"}
{"k":2,"pieces":[[0,295,466]],"ordinal":34,"returned_at":"2026-12-29T11:33:40.774Z","call_id":"call_f7fada1351464b0f8be85d628f75e216","confirmed_at":"2026-12-29T19:33:44+08:00","last_line":{"entry":0,"line":466,"tail":""},"text_sha256_short12":"905c74371905"}
{"k":3,"pieces":[[0,467,610],[1,1,7]],"ordinal":39,"returned_at":"2026-12-29T11:33:44.821Z","call_id":"call_f404d2ac0fbc4a858121f7d9f25287f5","confirmed_at":"2026-12-29T19:33:48+08:00","last_line":{"entry":1,"line":7,"tail":"created_by: claude-fable-5（Mnemosyne 主导会话，代 Owner 搭建）"},"text_sha256_short12":"225ec0da7eba"}
{"k":4,"pieces":[[1,8,52],[2,1,63],[3,1,117],[4,1,108],[5,1,5]],"ordinal":44,"returned_at":"2026-12-29T11:33:48.699Z","call_id":"call_93a9966c6a8040f68b37b6330bd80240","confirmed_at":"2026-12-29T19:33:52+08:00","last_line":{"entry":5,"line":5,"tail":"conversation_display_name: \"MYOS2-A-C03 内核分析主线续建\""},"text_sha256_short12":"1defb49e4f39"}
{"k":5,"pieces":[[5,6,41],[6,1,45],[7,1,79],[8,1,68],[9,1,58],[10,1,65],[11,1,14]],"ordinal":49,"returned_at":"2026-12-29T11:33:52.601Z","call_id":"call_e9cabb5b73dc4382b3539f0672d57c18","confirmed_at":"2026-12-29T19:33:56+08:00","last_line":{"entry":11,"line":14,"tail":"scope: MYOS2-LEAD-002当前及后继主线验收与设计对话；模型分工适用于本轨道后续执行发令"},"text_sha256_short12":"8fdd3ce28f0b"}
{"k":6,"pieces":[[11,15,68],[12,1,140],[13,1,59],[14,1,43]],"ordinal":54,"returned_at":"2026-12-29T11:33:56.462Z","call_id":"call_039d1add7d794ffea5be593c5681e474","confirmed_at":"2026-12-29T19:33:59+08:00","last_line":{"entry":14,"line":43,"tail":"behind0、三新增：独审、209合同、检查点，592新增行、零删除。PR16/17顶部导航确已指向该回执。"},"text_sha256_short12":"f0c11d69b535"}
{"k":7,"pieces":[[14,44,67],[15,1,122],[16,1,17],[17,1,26]],"ordinal":59,"returned_at":"2026-12-29T11:33:59.996Z","call_id":"call_7455017adc3547a1ba53bccb9246c35c","confirmed_at":"2026-12-29T19:34:04+08:00","last_line":{"entry":17,"line":26,"tail":""},"text_sha256_short12":"45b848a0d6e1"}
{"k":8,"pieces":[[17,27,35],[18,1,33],[19,1,49],[20,1,86]],"ordinal":64,"returned_at":"2026-12-29T11:34:04.514Z","call_id":"call_ca9a54e89fbf41a6866d5dfd4ee0c047","confirmed_at":"2026-12-29T19:34:09+08:00","last_line":{"entry":20,"line":86,"tail":"- 产品事实带核实日期；登记里没有的事实，引用时带日期和出处，拿不准标\"可能过时\"（规范包第 11 条）。"},"text_sha256_short12":"c5c5df53003d"}
{"k":9,"pieces":[[20,87,94],[21,1,44],[22,1,86],[23,186,205],[24,445,586]],"ordinal":69,"returned_at":"2026-12-29T11:34:09.380Z","call_id":"call_9cb2ee1f062d4048b9fbf0c5d5b07312","confirmed_at":"2026-12-29T19:34:13+08:00","last_line":{"entry":24,"line":586,"tail":"dex、Claude Code 会话一律），默认按 §7.1 命名；不再区分“研究运行”与“普通对话/会话”。"},"text_sha256_short12":"974868e19983"}
{"k":10,"pieces":[[24,587,595],[25,1,19],[26,1,94],[27,1,140]],"ordinal":74,"returned_at":"2026-12-29T11:34:13.066Z","call_id":"call_8065bdd58d134588890fd1edd40846f2","confirmed_at":"2026-12-29T19:34:16+08:00","last_line":{"entry":27,"line":140,"tail":""},"text_sha256_short12":"8f1f02ece8b5"}
{"k":11,"pieces":[[27,141,289]],"ordinal":79,"returned_at":"2026-12-29T11:34:16.767Z","call_id":"call_6f14247df7de45fcb39676f96dfc934b","confirmed_at":"2026-12-29T19:34:20+08:00","last_line":{"entry":27,"line":289,"tail":""},"text_sha256_short12":"48745e93d450"}
{"k":12,"pieces":[[27,290,438]],"ordinal":84,"returned_at":"2026-12-29T11:34:20.416Z","call_id":"call_e3ef5fb836a9480c8aab7403ca2b86f3","confirmed_at":"2026-12-29T19:34:24+08:00","last_line":{"entry":27,"line":438,"tail":"的⑥允许在回复中要描述这些时括号中说明模型版本，但这个具体的版本只是说明用，不能作为模型版本强制性检查用；\"。"},"text_sha256_short12":"2dcb8446bd00"}
{"k":13,"pieces":[[27,439,572]],"ordinal":89,"returned_at":"2026-12-29T11:34:24.309Z","call_id":"call_9df74ddbdc00425fab0f15cea217f997","confirmed_at":"2026-12-29T19:34:28+08:00","last_line":{"entry":27,"line":572,"tail":"---"},"text_sha256_short12":"8f3b6d15b469"}
```

<!-- M.read_release -->
```jsonl
{"source":{"path":"agent-workspace/lead/MYOS2-LEAD-002/330-kernel-ata-identify-chs-routing-contract.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"36acc6ff2e99","key":"330-kernel-ata-identify-chs-routing-contract.md","used_at":"当期固定发布原件本人实读","lines":[1,511],"byte_range":[0,91941],"five":[91941,511,0,0,"aab333898ff1"]},"native_returns":[{"physical":[1,317],"byte_span":[0,33385],"five":[33385,317,0,0,"124912224461"],"ordinal":126,"rollout_line":127,"utc":"2026-12-29T11:35:16.573Z","native_row_short12":"855b39101068","call_id":"call_3877a21f29eb4deb8ee1a602e06a7ed3"},{"physical":[318,429],"byte_span":[33385,66623],"five":[33238,112,0,0,"f67e8240a9cf"],"ordinal":131,"rollout_line":132,"utc":"2026-12-29T11:35:19.685Z","native_row_short12":"0d0ba09129fc","call_id":"call_fac2cd68200b478cbe92e6e459ddb520"},{"physical":[430,511],"byte_span":[66623,91941],"five":[25318,82,0,0,"f6c9e5d67ec3"],"ordinal":136,"rollout_line":137,"utc":"2026-12-29T11:35:23.860Z","native_row_short12":"e7cb9e4699ae","call_id":"call_36c85a0a23e74ba6a8e46f3ee58cadd0"}]}
{"source":{"path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-DPA-TPH-FIELDS-259-review.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"931b6dca7f92","key":"CORE-KERNEL-PCIE-DPA-TPH-FIELDS-259-review.md","used_at":"当期固定发布原件本人实读","lines":[1,885],"byte_range":[0,326002],"five":[326002,885,0,0,"a77c07e672b9"]},"native_returns":[{"physical":[1,367],"byte_span":[0,33413],"five":[33413,367,0,0,"8feac81f4b14"],"ordinal":143,"rollout_line":144,"utc":"2026-12-29T11:35:28.733Z","native_row_short12":"c17c562e3586","call_id":"call_f3a8a12898df4e0387f5dd47551e22df"},{"physical":[368,586],"byte_span":[33413,66397],"five":[32984,219,0,0,"4f4ac905d477"],"ordinal":148,"rollout_line":149,"utc":"2026-12-29T11:35:31.722Z","native_row_short12":"f2b9902501f9","call_id":"call_2d980d5fa8cc42ee9ef73644d8616d0e"},{"physical":[587,631],"byte_span":[66397,99424],"five":[33027,45,0,0,"c1863bd42911"],"ordinal":153,"rollout_line":154,"utc":"2026-12-29T11:35:35.534Z","native_row_short12":"6d65237baab3","call_id":"call_44d0b8b578e14adfb82637712edaf7b8"},{"physical":[632,678],"byte_span":[99424,132721],"five":[33297,47,0,0,"8d3ef9062540"],"ordinal":158,"rollout_line":159,"utc":"2026-12-29T11:35:38.364Z","native_row_short12":"b86f0cfdb147","call_id":"call_63cbc55f26ab4d5991a4085ccf88698f"},{"physical":[679,722],"byte_span":[132721,165964],"five":[33243,44,0,0,"6d7890b2b4cb"],"ordinal":163,"rollout_line":164,"utc":"2026-12-29T11:35:41.572Z","native_row_short12":"cf7c926322e1","call_id":"call_4aa71f43374943618285067244fa3423"},{"physical":[723,757],"byte_span":[165964,198836],"five":[32872,35,0,0,"2ab78d453b62"],"ordinal":168,"rollout_line":169,"utc":"2026-12-29T11:35:45.237Z","native_row_short12":"eb17ff8478a1","call_id":"call_a64311e2b3d24b639f788324613a125d"},{"physical":[758,789],"byte_span":[198836,232325],"five":[33489,32,0,0,"e5a462f51d1d"],"ordinal":173,"rollout_line":174,"utc":"2026-12-29T11:35:49.570Z","native_row_short12":"9c206d575f39","call_id":"call_6d5c4f1c6c974192bfdeaabb1f12a274"},{"physical":[790,815],"byte_span":[232325,265667],"five":[33342,26,0,0,"e17e42ddd47e"],"ordinal":178,"rollout_line":179,"utc":"2026-12-29T11:35:54.401Z","native_row_short12":"b7e0c09817d2","call_id":"call_d0b63e0c9c64409bb268efcbbf863636"},{"physical":[816,836],"byte_span":[265667,298059],"five":[32392,21,0,0,"00891d6c5509"],"ordinal":183,"rollout_line":184,"utc":"2026-12-29T11:35:57.758Z","native_row_short12":"50eb20f948a3","call_id":"call_1b4458ee9c834f98ad699d6360e5e9f1"},{"physical":[837,885],"byte_span":[298059,326002],"five":[27943,49,0,0,"5675dc9cfa29"],"ordinal":188,"rollout_line":189,"utc":"2026-12-29T11:36:00.942Z","native_row_short12":"0e5830d69629","call_id":"call_424b9f6e9afb4a3baadc577edc25fd27"}]}
{"source":{"path":"agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-29-pcie-dpa-tph-fields259-reviewed-ata-identify-chs-routing260.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"240c7d2c4a64","key":"2026-12-29-pcie-dpa-tph-fields259-reviewed-ata-identify-chs-routing260.md","used_at":"当期固定发布原件本人实读","lines":[1,223],"byte_range":[0,15983],"five":[15983,223,0,0,"e75edf7374fd"]},"native_returns":[{"physical":[1,223],"byte_span":[0,15983],"five":[15983,223,0,0,"e75edf7374fd"],"ordinal":193,"rollout_line":194,"utc":"2026-12-29T11:36:04.779Z","native_row_short12":"7483da42252e","call_id":"call_0fed9b9438a54d49921c39aa38fc6a89"}]}
{"source":{"path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-DPA-TPH-FIELDS-259-review.md","ref":"refs/remotes/origin/agent/MYOS2-LEAD-002","version_short12":"f908be6058f9","blob":"931b6dca7f92","key":"I259 exact embedded","used_at":"同轮发布独审原稿内容，单独计其内根","lines":[91,885],"byte_range":[4524,326002],"five":[321478,795,0,0,"d07fba5c1857"]},"physical":[91,885],"outer_byte_start":4524,"line_delta":90,"five":[321478,795,0,0,"d07fba5c1857"],"blob_short12":"5aab46978298","member":"MYOS2-LEAD-002-CODEX-REVIEW-259","member_instance":"01a2c15e-c565-7bb3-bea3-8a4847487686","member_turn":"01a2c15e-d50c-7ca3-91a5-fb9da9154652","member_signed_at":"2026-12-29T18:59:59.308238+08:00"}
```

## 各规程消费点与边界

| 规程 | 本件实际核对 |
| --- | --- |
| P1 | 逐件核公共文字、文件名、摘要和可发表字段。 |
| P2 | E 的 Q01–Q14 各紧接定义内原围栏，并保留行号、定义范围、版本和字节。O01–O27 另列普通定位。 |
| P3 | 三树直接以全 ref 解析到提交，分别记录 time、直接 master 和历史 master。 |
| P4 | CF 与 PN 三版共六个原窗，各留半开字节和五数。time 与直接 master 分别比物理字节。 |
| P5 | D 每笔旧证按首发、同期冻结、独审与补证出处留版次。 |
| P6 | 14 个正式引文、14 次逐字重配、0 个降级。 |
| P7 | 所给 W0/W49 缺失保留，输出、类型、路径和写入限定于题给输入及固定定义。 |
| P8 | 四个文档退项、三组后决和 110 技术门分计，保留重开条件。 |
| P9 | 1 全文短签边界。2 定义内逐字引文。3 引用和各件输入。4 物理行及限界。5 正式槽计数。6 外部引证或交回摘要含可定位依据。7 三版本逐字探针。8 开工原句和读取通道。9 头文件、符号和成员。10 旧树和六件候选净增。11 文书不作运行或编译通过主张。12 成品为阶段 2 文书及静态图。13 合同强制槽全数重开。完整本机 P9 为 NOT_RUN。 |
| P10 | A/B 各自按方向、两端、输入键、实读、未访、类型、单位、输出／空因和事件重开。 |
| P11 | 28 项实读、13 次确认与固定发布的 14 个实际原文返回见上。另分记独审原文嵌入偏差。 |
| P12 | 阶段 2 依据固定原文、原始字节和所给普通值。项目运行与脚本、编译、预处理、链接、字节码检查、Graphviz、VM、实机、真实 I/O、安全测试和密码分析均为 NOT_RUN。 |
| P13 | 分开每次签前原返、样签、计量行和签署时刻。最近、累计和当笔峰值均由该席当时事件独立取得。 |

A、B 各先从本侧草图重取 280 格，再各自具名冻结。COMPARE 在两份实际冻结原物上逐格重开。FIRST 在旧门比较完成后另取指定四案，随后 D、T、E、M 各取自己的原返和 P13。M 经本席最后复核补齐固定字段，原 M 实签保留。B 的许可原文标记使首版外层注释提前结束，定稿采用各行 DOT 注释。两图载荷与同一批格计算维持一致。A 留原始定稿。定稿 B 重新核完 560 格，原发现者用本批指定四案另次复核该门，阶段 D、T、E、M 分别再取证实签。提交版 M 在同时重开五件和四指定案后具名。取样重复格数、同一期去重数和全量格数独立记。本体签与后续独立交回签分立。规程 P2 标题原句中的占位字样记在开工记录，正式引文按带仓库路径和符号的标签计数。

X18 是唯一发表人。发表后作者另轮从固定实际提交、活动和固定 Contents、API Blob、旧树、PR 16/17 原讨论至空页、旧评论及本批唯一回执亲核 G04。主线等待作者停笔后安排独审。第 261 批继续依 Owner 后续授权门办理。


<!-- M.stages -->
```jsonl
{"stage":"A","counts":[280,202,78,228],"signed_by":"MYOS2-LEAD-002-CODEX-EXEC-120","author_task_id":"01a2c193-814f-7230-b2e6-89ef20924a65","turn_id":"01a2c193-91a2-7c82-8883-2a62f8296cd9","client_model":"gpt-6.2-sol","client_reasoning_effort":"max","backend_attestation":"UNATTESTED","subscription":"existing_only","signed_at":"2026-12-29T19:44:36.079711+08:00","sample_return":{"ordinal":371,"physical":372,"utc":"2026-12-29T11:44:27.992Z","sha256_short12":"fd7fd6cfd30d"},"sample_sha256_short12":"4925cbabd428","P13":{"native":{"ordinal":377,"physical":378,"utc":"2026-12-29T11:44:31.362Z","sha256_short12":"c4b9a8cf539d"},"order":["input_tokens","cached_input_tokens","cache_write_input_tokens","output_tokens","reasoning_output_tokens","total_tokens"],"last":[386897,386628,0,77,0,386974],"total":[15452210,15070359,0,23707,4380,15475917],"peak_native":{"ordinal":377,"physical":378,"utc":"2026-12-29T11:44:31.362Z","sha256_short12":"c4b9a8cf539d"},"peak_last":[386897,386628,0,77,0,386974],"peak_total":[15452210,15070359,0,23707,4380,15475917],"context_window":475000},"normalized_signature_short12":"53b9b30b0f09","signature_file_short12":"b92bd5d472d3"}
{"stage":"B","counts":[280,202,78,228],"signed_by":"MYOS2-LEAD-002-CODEX-EXEC-120","author_task_id":"01a2c193-814f-7230-b2e6-89ef20924a65","turn_id":"01a2c193-91a2-7c82-8883-2a62f8296cd9","client_model":"gpt-6.2-sol","client_reasoning_effort":"max","backend_attestation":"UNATTESTED","subscription":"existing_only","signed_at":"2026-12-29T20:09:31.464610+08:00","sample_return":{"ordinal":853,"physical":854,"utc":"2026-12-29T12:09:25.858Z","sha256_short12":"6659dcd161d5"},"sample_sha256_short12":"8ed87dbb2f1e","P13":{"native":{"ordinal":854,"physical":855,"utc":"2026-12-29T12:09:25.859Z","sha256_short12":"c4d591883f25"},"order":["input_tokens","cached_input_tokens","cache_write_input_tokens","output_tokens","reasoning_output_tokens","total_tokens"],"last":[121887,121367,0,2964,1648,124851],"total":[33672646,33118129,0,83763,14914,33756409],"peak_native":{"ordinal":634,"physical":635,"utc":"2026-12-29T11:55:21.450Z","sha256_short12":"c1dd85ee2f7e"},"peak_last":[449400,448533,0,579,101,449979],"peak_total":[31181692,30743565,0,51161,9272,31232853],"context_window":475000},"normalized_signature_short12":"88b5f8e3f6a9","signature_file_short12":"ccceae226574"}
{"stage":"COMPARE","counts":[560,404,156,456],"signed_by":"MYOS2-LEAD-002-CODEX-EXEC-120","author_task_id":"01a2c193-814f-7230-b2e6-89ef20924a65","turn_id":"01a2c193-91a2-7c82-8883-2a62f8296cd9","client_model":"gpt-6.2-sol","client_reasoning_effort":"max","backend_attestation":"UNATTESTED","subscription":"existing_only","signed_at":"2026-12-29T20:09:39.217626+08:00","sample_return":{"ordinal":865,"physical":866,"utc":"2026-12-29T12:09:35.087Z","sha256_short12":"9f66ba922eb9"},"sample_sha256_short12":"b92035f36147","P13":{"native":{"ordinal":866,"physical":867,"utc":"2026-12-29T12:09:35.088Z","sha256_short12":"0a641b0d0d7e"},"order":["input_tokens","cached_input_tokens","cache_write_input_tokens","output_tokens","reasoning_output_tokens","total_tokens"],"last":[125140,124899,0,101,0,125241],"total":[33922688,33364912,0,84046,14994,34006734],"peak_native":{"ordinal":634,"physical":635,"utc":"2026-12-29T11:55:21.450Z","sha256_short12":"c1dd85ee2f7e"},"peak_last":[449400,448533,0,579,101,449979],"peak_total":[31181692,30743565,0,51161,9272,31232853],"context_window":475000},"normalized_signature_short12":"d779ce50d294","signature_file_short12":"3c8dc8415d5d"}
{"stage":"FIRST","counts":[112,68,44,76],"signed_by":"MYOS2-LEAD-002-CODEX-EXEC-120","author_task_id":"01a2c193-814f-7230-b2e6-89ef20924a65","turn_id":"01a2c193-91a2-7c82-8883-2a62f8296cd9","client_model":"gpt-6.2-sol","client_reasoning_effort":"max","backend_attestation":"UNATTESTED","subscription":"existing_only","signed_at":"2026-12-29T20:10:09.029406+08:00","sample_return":{"ordinal":870,"physical":871,"utc":"2026-12-29T12:09:39.246Z","sha256_short12":"7a8e3a0525c4"},"sample_sha256_short12":"f5402c567baf","P13":{"native":{"ordinal":871,"physical":872,"utc":"2026-12-29T12:09:39.247Z","sha256_short12":"c0a8b2b8550a"},"order":["input_tokens","cached_input_tokens","cache_write_input_tokens","output_tokens","reasoning_output_tokens","total_tokens"],"last":[125289,125137,0,132,0,125421],"total":[34047977,33490049,0,84178,14994,34132155],"peak_native":{"ordinal":634,"physical":635,"utc":"2026-12-29T11:55:21.450Z","sha256_short12":"c1dd85ee2f7e"},"peak_last":[449400,448533,0,579,101,449979],"peak_total":[31181692,30743565,0,51161,9272,31232853],"context_window":475000},"normalized_signature_short12":"bc6a8665fdc3","signature_file_short12":"f9ca2ca4e3ae"}
{"stage":"D","counts":[112,68,44,76],"signed_by":"MYOS2-LEAD-002-CODEX-EXEC-120","author_task_id":"01a2c193-814f-7230-b2e6-89ef20924a65","turn_id":"01a2c193-91a2-7c82-8883-2a62f8296cd9","client_model":"gpt-6.2-sol","client_reasoning_effort":"max","backend_attestation":"UNATTESTED","subscription":"existing_only","signed_at":"2026-12-29T20:10:16.808682+08:00","sample_return":{"ordinal":877,"physical":878,"utc":"2026-12-29T12:10:09.116Z","sha256_short12":"0e34dba660c5"},"sample_sha256_short12":"64aa6b3884e0","P13":{"native":{"ordinal":878,"physical":879,"utc":"2026-12-29T12:10:09.117Z","sha256_short12":"90d6caaf6479"},"order":["input_tokens","cached_input_tokens","cache_write_input_tokens","output_tokens","reasoning_output_tokens","total_tokens"],"last":[125496,125286,0,1415,70,126911],"total":[34173473,33615335,0,85593,15064,34259066],"peak_native":{"ordinal":634,"physical":635,"utc":"2026-12-29T11:55:21.450Z","sha256_short12":"c1dd85ee2f7e"},"peak_last":[449400,448533,0,579,101,449979],"peak_total":[31181692,30743565,0,51161,9272,31232853],"context_window":475000},"normalized_signature_short12":"22e01866bb28","signature_file_short12":"6c1822359fb2"}
{"stage":"T","counts":[112,68,44,76],"signed_by":"MYOS2-LEAD-002-CODEX-EXEC-120","author_task_id":"01a2c193-814f-7230-b2e6-89ef20924a65","turn_id":"01a2c193-91a2-7c82-8883-2a62f8296cd9","client_model":"gpt-6.2-sol","client_reasoning_effort":"max","backend_attestation":"UNATTESTED","subscription":"existing_only","signed_at":"2026-12-29T20:10:21.010121+08:00","sample_return":{"ordinal":884,"physical":885,"utc":"2026-12-29T12:10:17.567Z","sha256_short12":"b36bfee82d9c"},"sample_sha256_short12":"0a94bd3067d6","P13":{"native":{"ordinal":885,"physical":886,"utc":"2026-12-29T12:10:17.567Z","sha256_short12":"b9013c6ad48a"},"order":["input_tokens","cached_input_tokens","cache_write_input_tokens","output_tokens","reasoning_output_tokens","total_tokens"],"last":[126961,125493,0,304,196,127265],"total":[34300434,33740828,0,85897,15260,34386331],"peak_native":{"ordinal":634,"physical":635,"utc":"2026-12-29T11:55:21.450Z","sha256_short12":"c1dd85ee2f7e"},"peak_last":[449400,448533,0,579,101,449979],"peak_total":[31181692,30743565,0,51161,9272,31232853],"context_window":475000},"normalized_signature_short12":"6b598335e780","signature_file_short12":"0486f4040dab"}
{"stage":"E","counts":[112,68,44,76],"signed_by":"MYOS2-LEAD-002-CODEX-EXEC-120","author_task_id":"01a2c193-814f-7230-b2e6-89ef20924a65","turn_id":"01a2c193-91a2-7c82-8883-2a62f8296cd9","client_model":"gpt-6.2-sol","client_reasoning_effort":"max","backend_attestation":"UNATTESTED","subscription":"existing_only","signed_at":"2026-12-29T20:10:24.932703+08:00","sample_return":{"ordinal":889,"physical":890,"utc":"2026-12-29T12:10:21.191Z","sha256_short12":"272dcb0f9ae7"},"sample_sha256_short12":"f89487373608","P13":{"native":{"ordinal":890,"physical":891,"utc":"2026-12-29T12:10:21.191Z","sha256_short12":"cf7210de98e0"},"order":["input_tokens","cached_input_tokens","cache_write_input_tokens","output_tokens","reasoning_output_tokens","total_tokens"],"last":[127350,126958,0,106,0,127456],"total":[34427784,33867786,0,86003,15260,34513787],"peak_native":{"ordinal":634,"physical":635,"utc":"2026-12-29T11:55:21.450Z","sha256_short12":"c1dd85ee2f7e"},"peak_last":[449400,448533,0,579,101,449979],"peak_total":[31181692,30743565,0,51161,9272,31232853],"context_window":475000},"normalized_signature_short12":"ab4473e88d6e","signature_file_short12":"46c03d7ec2de"}
{"stage":"M","counts":[112,68,44,76],"signed_by":"MYOS2-LEAD-002-CODEX-EXEC-120","author_task_id":"01a2c193-814f-7230-b2e6-89ef20924a65","turn_id":"01a2c193-91a2-7c82-8883-2a62f8296cd9","client_model":"gpt-6.2-sol","client_reasoning_effort":"max","backend_attestation":"UNATTESTED","subscription":"existing_only","signed_at":"2026-12-29T20:10:39.637871+08:00","sample_return":{"ordinal":894,"physical":895,"utc":"2026-12-29T12:10:25.369Z","sha256_short12":"9a0f5250e4f6"},"sample_sha256_short12":"b7402bffce6b","P13":{"native":{"ordinal":895,"physical":896,"utc":"2026-12-29T12:10:25.369Z","sha256_short12":"245bd74eeaf1"},"order":["input_tokens","cached_input_tokens","cache_write_input_tokens","output_tokens","reasoning_output_tokens","total_tokens"],"last":[127538,127347,0,106,0,127644],"total":[34555322,33995133,0,86109,15260,34641431],"peak_native":{"ordinal":634,"physical":635,"utc":"2026-12-29T11:55:21.450Z","sha256_short12":"c1dd85ee2f7e"},"peak_last":[449400,448533,0,579,101,449979],"peak_total":[31181692,30743565,0,51161,9272,31232853],"context_window":475000},"normalized_signature_short12":"cea02b8d54b4","signature_file_short12":"a678f24e0ca3"}
```

<!-- M.sample -->
```jsonl
{"coord":"C02.E01","A":{"physical":{"lines":[1338,1338],"byte_range":[43895,44465],"five":[570,1,0,0,"4db04e14c03c"]},"payload":{"lines":[1338,1338],"byte_range":[43908,44464],"five":[556,0,0,0,"a7fdd1c39fd1"]},"key":"C02.E01","value":{"type":"u16","value":0,"unit":"IDENTIFY_word"},"cause":null,"events":1},"B":{"physical":{"lines":[1333,1333],"byte_range":[50433,51148],"five":[715,1,0,0,"586b7d8c1aa9"]},"payload":{"lines":[1333,1333],"byte_range":[50495,51145],"five":[650,0,0,0,"75c3625c2ae3"]},"key":"C02.E01","value":{"type":"u16","value":0,"unit":"IDENTIFY_word"},"cause":null,"events":1}}
{"coord":"C02.E05","A":{"physical":{"lines":[1339,1339],"byte_range":[44465,44961],"five":[496,1,0,0,"bae641144169"]},"payload":{"lines":[1339,1339],"byte_range":[44478,44960],"five":[482,0,0,0,"9e45273e01a0"]},"key":"C02.E05","value":null,"cause":{"kind":"VALUE_ABSENT","origin":"C02.E05","propagation":[]},"events":0},"B":{"physical":{"lines":[1334,1334],"byte_range":[51148,51770],"five":[622,1,0,0,"1937d81106d2"]},"payload":{"lines":[1334,1334],"byte_range":[51211,51767],"five":[556,0,0,0,"9fb772733e5c"]},"key":"C02.E05","value":null,"cause":{"kind":"VALUE_ABSENT","origin":"C02.E05","propagation":[]},"events":0}}
{"coord":"C02.E02","A":{"physical":{"lines":[1340,1340],"byte_range":[44961,45731],"five":[770,1,0,0,"25ebbe3faeb5"]},"payload":{"lines":[1340,1340],"byte_range":[44974,45730],"five":[756,0,0,0,"eb94983e7730"]},"key":"C02.E02","value":{"type":"int","value":1,"unit":null},"cause":null,"events":1},"B":{"physical":{"lines":[1335,1335],"byte_range":[51770,52722],"five":[952,1,0,0,"f4c719c517d7"]},"payload":{"lines":[1335,1335],"byte_range":[51833,52719],"five":[886,0,0,0,"823a737064a9"]},"key":"C02.E02","value":{"type":"int","value":1,"unit":null},"cause":null,"events":1}}
{"coord":"C02.E03","A":{"physical":{"lines":[1341,1341],"byte_range":[45731,46507],"five":[776,1,0,0,"64f9a6725ba0"]},"payload":{"lines":[1341,1341],"byte_range":[45744,46506],"five":[762,0,0,0,"777046decd6c"]},"key":"C02.E03","value":{"type":"int","value":0,"unit":null},"cause":null,"events":1},"B":{"physical":{"lines":[1336,1336],"byte_range":[52722,53683],"five":[961,1,0,0,"25d84a5d8d8a"]},"payload":{"lines":[1336,1336],"byte_range":[52788,53680],"five":[892,0,0,0,"0d096b5bf735"]},"key":"C02.E03","value":{"type":"int","value":0,"unit":null},"cause":null,"events":1}}
{"coord":"C02.E04","A":{"physical":{"lines":[1342,1342],"byte_range":[46507,47281],"five":[774,1,0,0,"d3381897e402"]},"payload":{"lines":[1342,1342],"byte_range":[46520,47280],"five":[760,0,0,0,"8264ee08e18e"]},"key":"C02.E04","value":{"type":"int","value":0,"unit":null},"cause":null,"events":1},"B":{"physical":{"lines":[1337,1337],"byte_range":[53683,54641],"five":[958,1,0,0,"2b01cfa12df8"]},"payload":{"lines":[1337,1337],"byte_range":[53748,54638],"five":[890,0,0,0,"4d61600db0f8"]},"key":"C02.E04","value":{"type":"int","value":0,"unit":null},"cause":null,"events":1}}
{"coord":"C02.E06","A":{"physical":{"lines":[1343,1343],"byte_range":[47281,47859],"five":[578,1,0,0,"fa53f0e13d94"]},"payload":{"lines":[1343,1343],"byte_range":[47294,47858],"five":[564,0,0,0,"a72f07727fac"]},"key":"C02.E06","value":null,"cause":{"kind":"VALUE_ABSENT","origin":"C02.E05","propagation":["E06"]},"events":0},"B":{"physical":{"lines":[1338,1338],"byte_range":[54641,55361],"five":[720,1,0,0,"b69f78d7e2c4"]},"payload":{"lines":[1338,1338],"byte_range":[54702,55358],"five":[656,0,0,0,"4ef9bae45ac1"]},"key":"C02.E06","value":null,"cause":{"kind":"VALUE_ABSENT","origin":"C02.E05","propagation":["E06"]},"events":0}}
{"coord":"C02.E07","A":{"physical":{"lines":[1344,1344],"byte_range":[47859,48437],"five":[578,1,0,0,"cb582e3e9a78"]},"payload":{"lines":[1344,1344],"byte_range":[47872,48436],"five":[564,0,0,0,"dad8ef4025fa"]},"key":"C02.E07","value":null,"cause":{"kind":"VALUE_ABSENT","origin":"C02.E05","propagation":["E07"]},"events":0},"B":{"physical":{"lines":[1339,1339],"byte_range":[55361,56081],"five":[720,1,0,0,"142da83e6f83"]},"payload":{"lines":[1339,1339],"byte_range":[55422,56078],"five":[656,0,0,0,"34449bda5f70"]},"key":"C02.E07","value":null,"cause":{"kind":"VALUE_ABSENT","origin":"C02.E05","propagation":["E07"]},"events":0}}
{"coord":"C02.E08","A":{"physical":{"lines":[1345,1345],"byte_range":[48437,49025],"five":[588,1,0,0,"f9c5b0d61705"]},"payload":{"lines":[1345,1345],"byte_range":[48450,49024],"five":[574,0,0,0,"b67cbc3a990f"]},"key":"C02.E08","value":null,"cause":{"kind":"VALUE_ABSENT","origin":"C02.E05","propagation":["E08"]},"events":0},"B":{"physical":{"lines":[1340,1340],"byte_range":[56081,56821],"five":[740,1,0,0,"9181beb1f578"]},"payload":{"lines":[1340,1340],"byte_range":[56152,56818],"five":[666,0,0,0,"564abd9a8610"]},"key":"C02.E08","value":null,"cause":{"kind":"VALUE_ABSENT","origin":"C02.E05","propagation":["E08"]},"events":0}}
{"coord":"C02.E09","A":{"physical":{"lines":[1346,1346],"byte_range":[49025,49605],"five":[580,1,0,0,"f09f57794fbb"]},"payload":{"lines":[1346,1346],"byte_range":[49038,49604],"five":[566,0,0,0,"32bd241185d2"]},"key":"C02.E09","value":null,"cause":{"kind":"VALUE_ABSENT","origin":"C02.E05","propagation":["E09"]},"events":0},"B":{"physical":{"lines":[1341,1341],"byte_range":[56821,57545],"five":[724,1,0,0,"38d157383a99"]},"payload":{"lines":[1341,1341],"byte_range":[56884,57542],"five":[658,0,0,0,"56448bb7ab96"]},"key":"C02.E09","value":null,"cause":{"kind":"VALUE_ABSENT","origin":"C02.E05","propagation":["E09"]},"events":0}}
{"coord":"C02.E10","A":{"physical":{"lines":[1347,1347],"byte_range":[49605,50191],"five":[586,1,0,0,"90a367206783"]},"payload":{"lines":[1347,1347],"byte_range":[49618,50190],"five":[572,0,0,0,"75ca9d5e6925"]},"key":"C02.E10","value":null,"cause":{"kind":"VALUE_ABSENT","origin":"C02.E05","propagation":["E07","E10"]},"events":0},"B":{"physical":{"lines":[1342,1342],"byte_range":[57545,58279],"five":[734,1,0,0,"187803a59dbe"]},"payload":{"lines":[1342,1342],"byte_range":[57608,58276],"five":[668,0,0,0,"41fbd77edb95"]},"key":"C02.E10","value":null,"cause":{"kind":"VALUE_ABSENT","origin":"C02.E05","propagation":["E07","E10"]},"events":0}}
{"coord":"C02.E11","A":{"physical":{"lines":[1348,1348],"byte_range":[50191,50785],"five":[594,1,0,0,"3eaab42f1b3c"]},"payload":{"lines":[1348,1348],"byte_range":[50204,50784],"five":[580,0,0,0,"5fd1445f28be"]},"key":"C02.E11","value":null,"cause":{"kind":"VALUE_ABSENT","origin":"C02.E05","propagation":["E07","E11"]},"events":0},"B":{"physical":{"lines":[1343,1343],"byte_range":[58279,59023],"five":[744,1,0,0,"618ef5fb3e53"]},"payload":{"lines":[1343,1343],"byte_range":[58342,59020],"five":[678,0,0,0,"f0b67214aa22"]},"key":"C02.E11","value":null,"cause":{"kind":"VALUE_ABSENT","origin":"C02.E05","propagation":["E07","E11"]},"events":0}}
{"coord":"C02.E12","A":{"physical":{"lines":[1349,1349],"byte_range":[50785,51801],"five":[1016,1,0,0,"713913683118"]},"payload":{"lines":[1349,1349],"byte_range":[50798,51800],"five":[1002,0,0,0,"0d73e7e5c46f"]},"key":"C02.E12","value":null,"cause":{"kind":"VALUE_ABSENT","origin":"C02.E05","propagation":["E07","E11","E12"]},"events":0},"B":{"physical":{"lines":[1344,1344],"byte_range":[59023,60249],"five":[1226,1,0,0,"80156a83021d"]},"payload":{"lines":[1344,1344],"byte_range":[59096,60246],"five":[1150,0,0,0,"29feaa731292"]},"key":"C02.E12","value":null,"cause":{"kind":"VALUE_ABSENT","origin":"C02.E05","propagation":["E07","E11","E12"]},"events":0}}
{"coord":"C02.E13","A":{"physical":{"lines":[1350,1350],"byte_range":[51801,52621],"five":[820,1,0,0,"fba4281f715e"]},"payload":{"lines":[1350,1350],"byte_range":[51814,52620],"five":[806,0,0,0,"1c7ab7815cde"]},"key":"C02.E13","value":null,"cause":{"kind":"VALUE_ABSENT","origin":"C02.E05","propagation":["E07","E11","E12","E13"]},"events":0},"B":{"physical":{"lines":[1345,1345],"byte_range":[60249,61263],"five":[1014,1,0,0,"215ec8ec62ae"]},"payload":{"lines":[1345,1345],"byte_range":[60328,61260],"five":[932,0,0,0,"5e64bf9d302d"]},"key":"C02.E13","value":null,"cause":{"kind":"VALUE_ABSENT","origin":"C02.E05","propagation":["E07","E11","E12","E13"]},"events":0}}
{"coord":"C02.E14","A":{"physical":{"lines":[1351,1351],"byte_range":[52621,53430],"five":[809,1,0,0,"5217d7cde2b6"]},"payload":{"lines":[1351,1351],"byte_range":[52634,53429],"five":[795,0,0,0,"a9905f577fcf"]},"key":"C02.E14","value":null,"cause":{"kind":"VALUE_ABSENT","origin":"C02.E05","propagation":["E07","E11","E12","E14"]},"events":0},"B":{"physical":{"lines":[1346,1346],"byte_range":[61263,62266],"five":[1003,1,0,0,"4d9265e4b6e2"]},"payload":{"lines":[1346,1346],"byte_range":[61342,62263],"five":[921,0,0,0,"b3c8d2cad67a"]},"key":"C02.E14","value":null,"cause":{"kind":"VALUE_ABSENT","origin":"C02.E05","propagation":["E07","E11","E12","E14"]},"events":0}}
{"coord":"C03.E01","A":{"physical":{"lines":[1352,1352],"byte_range":[53430,54012],"five":[582,1,0,0,"99cb5634bd7c"]},"payload":{"lines":[1352,1352],"byte_range":[53443,54011],"five":[568,0,0,0,"d56db1a56dae"]},"key":"C03.E01","value":{"type":"u16","value":32928,"unit":"IDENTIFY_word"},"cause":null,"events":1},"B":{"physical":{"lines":[1347,1347],"byte_range":[62266,62993],"five":[727,1,0,0,"f816ffe2c9b2"]},"payload":{"lines":[1347,1347],"byte_range":[62328,62990],"five":[662,0,0,0,"069fd1af7d82"]},"key":"C03.E01","value":{"type":"u16","value":32928,"unit":"IDENTIFY_word"},"cause":null,"events":1}}
{"coord":"C03.E05","A":{"physical":{"lines":[1353,1353],"byte_range":[54012,54598],"five":[586,1,0,0,"058f5326a624"]},"payload":{"lines":[1353,1353],"byte_range":[54025,54597],"five":[572,0,0,0,"e70a8c604ab9"]},"key":"C03.E05","value":{"type":"u16","value":3840,"unit":"IDENTIFY_word"},"cause":null,"events":1},"B":{"physical":{"lines":[1348,1348],"byte_range":[62993,63725],"five":[732,1,0,0,"3a606e2b1552"]},"payload":{"lines":[1348,1348],"byte_range":[63056,63722],"five":[666,0,0,0,"f6865bba2422"]},"key":"C03.E05","value":{"type":"u16","value":3840,"unit":"IDENTIFY_word"},"cause":null,"events":1}}
{"coord":"C03.E02","A":{"physical":{"lines":[1354,1354],"byte_range":[54598,55376],"five":[778,1,0,0,"1bedb4d0146d"]},"payload":{"lines":[1354,1354],"byte_range":[54611,55375],"five":[764,0,0,0,"66c6914c9d8d"]},"key":"C03.E02","value":{"type":"int","value":0,"unit":null},"cause":null,"events":1},"B":{"physical":{"lines":[1349,1349],"byte_range":[63725,64685],"five":[960,1,0,0,"94da442ca511"]},"payload":{"lines":[1349,1349],"byte_range":[63788,64682],"five":[894,0,0,0,"56649b30b096"]},"key":"C03.E02","value":{"type":"int","value":0,"unit":null},"cause":null,"events":1}}
{"coord":"C03.E03","A":{"physical":{"lines":[1355,1355],"byte_range":[55376,56164],"five":[788,1,0,0,"a94e3008795c"]},"payload":{"lines":[1355,1355],"byte_range":[55389,56163],"five":[774,0,0,0,"1198d0ce846c"]},"key":"C03.E03","value":{"type":"int","value":128,"unit":null},"cause":null,"events":1},"B":{"physical":{"lines":[1350,1350],"byte_range":[64685,65658],"five":[973,1,0,0,"2a366084099a"]},"payload":{"lines":[1350,1350],"byte_range":[64751,65655],"five":[904,0,0,0,"fd619274bda6"]},"key":"C03.E03","value":{"type":"int","value":128,"unit":null},"cause":null,"events":1}}
{"coord":"C03.E04","A":{"physical":{"lines":[1356,1356],"byte_range":[56164,56946],"five":[782,1,0,0,"8f44bccb01fa"]},"payload":{"lines":[1356,1356],"byte_range":[56177,56945],"five":[768,0,0,0,"3580acf50d4e"]},"key":"C03.E04","value":{"type":"int","value":1,"unit":null},"cause":null,"events":1},"B":{"physical":{"lines":[1351,1351],"byte_range":[65658,66624],"five":[966,1,0,0,"6ea84582274b"]},"payload":{"lines":[1351,1351],"byte_range":[65723,66621],"five":[898,0,0,0,"4d77d346a0fc"]},"key":"C03.E04","value":{"type":"int","value":1,"unit":null},"cause":null,"events":1}}
{"coord":"C03.E06","A":{"physical":{"lines":[1357,1357],"byte_range":[56946,57727],"five":[781,1,0,0,"dad0f9bb3355"]},"payload":{"lines":[1357,1357],"byte_range":[56959,57726],"five":[767,0,0,0,"9a383d33e6a0"]},"key":"C03.E06","value":{"type":"int","value":256,"unit":null},"cause":null,"events":1},"B":{"physical":{"lines":[1352,1352],"byte_range":[66624,67585],"five":[961,1,0,0,"68ac3b582727"]},"payload":{"lines":[1352,1352],"byte_range":[66685,67582],"five":[897,0,0,0,"c3cc92e6622c"]},"key":"C03.E06","value":{"type":"int","value":256,"unit":null},"cause":null,"events":1}}
{"coord":"C03.E07","A":{"physical":{"lines":[1358,1358],"byte_range":[57727,58508],"five":[781,1,0,0,"0a09f7cc021e"]},"payload":{"lines":[1358,1358],"byte_range":[57740,58507],"five":[767,0,0,0,"a3f9d3e0a64e"]},"key":"C03.E07","value":{"type":"int","value":512,"unit":null},"cause":null,"events":1},"B":{"physical":{"lines":[1353,1353],"byte_range":[67585,68546],"five":[961,1,0,0,"7e235e0ef850"]},"payload":{"lines":[1353,1353],"byte_range":[67646,68543],"five":[897,0,0,0,"0bf7be23adfe"]},"key":"C03.E07","value":{"type":"int","value":512,"unit":null},"cause":null,"events":1}}
{"coord":"C03.E08","A":{"physical":{"lines":[1359,1359],"byte_range":[58508,59311],"five":[803,1,0,0,"f3c19e7c421e"]},"payload":{"lines":[1359,1359],"byte_range":[58521,59310],"five":[789,0,0,0,"f5d1108adaa3"]},"key":"C03.E08","value":{"type":"int","value":1024,"unit":null},"cause":null,"events":1},"B":{"physical":{"lines":[1354,1354],"byte_range":[68546,69539],"five":[993,1,0,0,"b9681b66bc47"]},"payload":{"lines":[1354,1354],"byte_range":[68617,69536],"five":[919,0,0,0,"7bec6c8ad208"]},"key":"C03.E08","value":{"type":"int","value":1024,"unit":null},"cause":null,"events":1}}
{"coord":"C03.E09","A":{"physical":{"lines":[1360,1360],"byte_range":[59311,60098],"five":[787,1,0,0,"3e36cf67abba"]},"payload":{"lines":[1360,1360],"byte_range":[59324,60097],"five":[773,0,0,0,"ce4bea7fffc6"]},"key":"C03.E09","value":{"type":"int","value":2048,"unit":null},"cause":null,"events":1},"B":{"physical":{"lines":[1355,1355],"byte_range":[69539,70508],"five":[969,1,0,0,"a293ccb81a58"]},"payload":{"lines":[1355,1355],"byte_range":[69602,70505],"five":[903,0,0,0,"9c822bc1b82d"]},"key":"C03.E09","value":{"type":"int","value":2048,"unit":null},"cause":null,"events":1}}
{"coord":"C03.E10","A":{"physical":{"lines":[1361,1361],"byte_range":[60098,61079],"five":[981,1,0,0,"940db0947d9b"]},"payload":{"lines":[1361,1361],"byte_range":[60111,61078],"five":[967,0,0,0,"98d4d92a7427"]},"key":"C03.E10","value":{"type":"model_call","value":{"target":"ata_dev_config_lba","args":[{"type":"ata_dev_s *","object":"dev"}],"declared_return":"int","source_line":352},"unit":null},"cause":null,"events":1},"B":{"physical":{"lines":[1356,1356],"byte_range":[70508,71707],"five":[1199,1,0,0,"c3aef999327f"]},"payload":{"lines":[1356,1356],"byte_range":[70571,71704],"five":[1133,0,0,0,"1b3356fc5de3"]},"key":"C03.E10","value":{"type":"model_call","value":{"target":"ata_dev_config_lba","args":[{"type":"ata_dev_s *","object":"dev"}],"declared_return":"int","source_line":352},"unit":null},"cause":null,"events":1}}
{"coord":"C03.E11","A":{"physical":{"lines":[1362,1362],"byte_range":[61079,61703],"five":[624,1,0,0,"e0e7e3bd6ee0"]},"payload":{"lines":[1362,1362],"byte_range":[61092,61702],"five":[610,0,0,0,"f8a748ea3ea2"]},"key":"C03.E11","value":null,"cause":{"kind":"BRANCH_NOT_SELECTED","origin":"C03.E11","propagation":[]},"events":0},"B":{"physical":{"lines":[1357,1357],"byte_range":[71707,72485],"five":[778,1,0,0,"13f7a4ac506e"]},"payload":{"lines":[1357,1357],"byte_range":[71770,72482],"five":[712,0,0,0,"81451eb7fcc1"]},"key":"C03.E11","value":null,"cause":{"kind":"BRANCH_NOT_SELECTED","origin":"C03.E11","propagation":[]},"events":0}}
{"coord":"C03.E12","A":{"physical":{"lines":[1363,1363],"byte_range":[61703,62714],"five":[1011,1,0,0,"795b200dec86"]},"payload":{"lines":[1363,1363],"byte_range":[61716,62713],"five":[997,0,0,0,"dba70764dba6"]},"key":"C03.E12","value":null,"cause":{"kind":"BRANCH_NOT_SELECTED","origin":"C03.E11","propagation":["E12"]},"events":0},"B":{"physical":{"lines":[1358,1358],"byte_range":[72485,73702],"five":[1217,1,0,0,"6a5ca32a7254"]},"payload":{"lines":[1358,1358],"byte_range":[72558,73699],"five":[1141,0,0,0,"8178e8fd1b02"]},"key":"C03.E12","value":null,"cause":{"kind":"BRANCH_NOT_SELECTED","origin":"C03.E11","propagation":["E12"]},"events":0}}
{"coord":"C03.E13","A":{"physical":{"lines":[1364,1364],"byte_range":[62714,63529],"five":[815,1,0,0,"bf13a5cf814c"]},"payload":{"lines":[1364,1364],"byte_range":[62727,63528],"five":[801,0,0,0,"209fe8063af2"]},"key":"C03.E13","value":null,"cause":{"kind":"BRANCH_NOT_SELECTED","origin":"C03.E11","propagation":["E12","E13"]},"events":0},"B":{"physical":{"lines":[1359,1359],"byte_range":[73702,74707],"five":[1005,1,0,0,"56258d8c52d5"]},"payload":{"lines":[1359,1359],"byte_range":[73781,74704],"five":[923,0,0,0,"25bd0b773499"]},"key":"C03.E13","value":null,"cause":{"kind":"BRANCH_NOT_SELECTED","origin":"C03.E11","propagation":["E12","E13"]},"events":0}}
{"coord":"C03.E14","A":{"physical":{"lines":[1365,1365],"byte_range":[63529,64333],"five":[804,1,0,0,"d00d306aa0e1"]},"payload":{"lines":[1365,1365],"byte_range":[63542,64332],"five":[790,0,0,0,"f4bcc965f574"]},"key":"C03.E14","value":null,"cause":{"kind":"BRANCH_NOT_SELECTED","origin":"C03.E11","propagation":["E12","E14"]},"events":0},"B":{"physical":{"lines":[1360,1360],"byte_range":[74707,75701],"five":[994,1,0,0,"7f7a4bfeabd4"]},"payload":{"lines":[1360,1360],"byte_range":[74786,75698],"five":[912,0,0,0,"e7afe64d8733"]},"key":"C03.E14","value":null,"cause":{"kind":"BRANCH_NOT_SELECTED","origin":"C03.E11","propagation":["E12","E14"]},"events":0}}
{"coord":"C07.E01","A":{"physical":{"lines":[1408,1408],"byte_range":[102287,102860],"five":[573,1,0,0,"15ef7a5ee6f7"]},"payload":{"lines":[1408,1408],"byte_range":[102300,102859],"five":[559,0,0,0,"90fbcc6a1836"]},"key":"C07.E01","value":{"type":"u16","value":32,"unit":"IDENTIFY_word"},"cause":null,"events":1},"B":{"physical":{"lines":[1403,1403],"byte_range":[122175,122893],"five":[718,1,0,0,"831fead7b1c1"]},"payload":{"lines":[1403,1403],"byte_range":[122237,122890],"five":[653,0,0,0,"2d13a72eb62c"]},"key":"C07.E01","value":{"type":"u16","value":32,"unit":"IDENTIFY_word"},"cause":null,"events":1}}
{"coord":"C07.E05","A":{"physical":{"lines":[1409,1409],"byte_range":[102860,103446],"five":[586,1,0,0,"adf78a1c47eb"]},"payload":{"lines":[1409,1409],"byte_range":[102873,103445],"five":[572,0,0,0,"0bf80c3f7efa"]},"key":"C07.E05","value":{"type":"u16","value":2048,"unit":"IDENTIFY_word"},"cause":null,"events":1},"B":{"physical":{"lines":[1404,1404],"byte_range":[122893,123625],"five":[732,1,0,0,"a90bf4600899"]},"payload":{"lines":[1404,1404],"byte_range":[122956,123622],"five":[666,0,0,0,"f7545af28d2c"]},"key":"C07.E05","value":{"type":"u16","value":2048,"unit":"IDENTIFY_word"},"cause":null,"events":1}}
{"coord":"C07.E02","A":{"physical":{"lines":[1410,1410],"byte_range":[103446,104218],"five":[772,1,0,0,"bd681be24717"]},"payload":{"lines":[1410,1410],"byte_range":[103459,104217],"five":[758,0,0,0,"0840510c958d"]},"key":"C07.E02","value":{"type":"int","value":1,"unit":null},"cause":null,"events":1},"B":{"physical":{"lines":[1405,1405],"byte_range":[123625,124579],"five":[954,1,0,0,"77811679a541"]},"payload":{"lines":[1405,1405],"byte_range":[123688,124576],"five":[888,0,0,0,"237f9a1562ff"]},"key":"C07.E02","value":{"type":"int","value":1,"unit":null},"cause":null,"events":1}}
{"coord":"C07.E03","A":{"physical":{"lines":[1411,1411],"byte_range":[104218,104996],"five":[778,1,0,0,"e3c78ccd2e21"]},"payload":{"lines":[1411,1411],"byte_range":[104231,104995],"five":[764,0,0,0,"2d893e021b4c"]},"key":"C07.E03","value":{"type":"int","value":0,"unit":null},"cause":null,"events":1},"B":{"physical":{"lines":[1406,1406],"byte_range":[124579,125542],"five":[963,1,0,0,"a7ddb8937e22"]},"payload":{"lines":[1406,1406],"byte_range":[124645,125539],"five":[894,0,0,0,"f968f3ea704d"]},"key":"C07.E03","value":{"type":"int","value":0,"unit":null},"cause":null,"events":1}}
{"coord":"C07.E04","A":{"physical":{"lines":[1412,1412],"byte_range":[104996,105772],"five":[776,1,0,0,"3ab86dbebd9d"]},"payload":{"lines":[1412,1412],"byte_range":[105009,105771],"five":[762,0,0,0,"1a1f7a234a7b"]},"key":"C07.E04","value":{"type":"int","value":1,"unit":null},"cause":null,"events":1},"B":{"physical":{"lines":[1407,1407],"byte_range":[125542,126502],"five":[960,1,0,0,"88d0873cfa5a"]},"payload":{"lines":[1407,1407],"byte_range":[125607,126499],"five":[892,0,0,0,"42ac0a2f7fec"]},"key":"C07.E04","value":{"type":"int","value":1,"unit":null},"cause":null,"events":1}}
{"coord":"C07.E06","A":{"physical":{"lines":[1413,1413],"byte_range":[105772,106549],"five":[777,1,0,0,"bfadb4f99c3e"]},"payload":{"lines":[1413,1413],"byte_range":[105785,106548],"five":[763,0,0,0,"522f21b169d2"]},"key":"C07.E06","value":{"type":"int","value":0,"unit":null},"cause":null,"events":1},"B":{"physical":{"lines":[1408,1408],"byte_range":[126502,127459],"five":[957,1,0,0,"48c23c2102e1"]},"payload":{"lines":[1408,1408],"byte_range":[126563,127456],"five":[893,0,0,0,"728e4f72425b"]},"key":"C07.E06","value":{"type":"int","value":0,"unit":null},"cause":null,"events":1}}
{"coord":"C07.E07","A":{"physical":{"lines":[1414,1414],"byte_range":[106549,107326],"five":[777,1,0,0,"a5c3eda3c03b"]},"payload":{"lines":[1414,1414],"byte_range":[106562,107325],"five":[763,0,0,0,"090520688459"]},"key":"C07.E07","value":{"type":"int","value":0,"unit":null},"cause":null,"events":1},"B":{"physical":{"lines":[1409,1409],"byte_range":[127459,128416],"five":[957,1,0,0,"a21b44d209e6"]},"payload":{"lines":[1409,1409],"byte_range":[127520,128413],"five":[893,0,0,0,"d8baa88a4ea9"]},"key":"C07.E07","value":{"type":"int","value":0,"unit":null},"cause":null,"events":1}}
{"coord":"C07.E08","A":{"physical":{"lines":[1415,1415],"byte_range":[107326,108123],"five":[797,1,0,0,"b9910ed8eb1c"]},"payload":{"lines":[1415,1415],"byte_range":[107339,108122],"five":[783,0,0,0,"f12f1175951e"]},"key":"C07.E08","value":{"type":"int","value":0,"unit":null},"cause":null,"events":1},"B":{"physical":{"lines":[1410,1410],"byte_range":[128416,129403],"five":[987,1,0,0,"ff118763bfba"]},"payload":{"lines":[1410,1410],"byte_range":[128487,129400],"five":[913,0,0,0,"eb979570892a"]},"key":"C07.E08","value":{"type":"int","value":0,"unit":null},"cause":null,"events":1}}
{"coord":"C07.E09","A":{"physical":{"lines":[1416,1416],"byte_range":[108123,108910],"five":[787,1,0,0,"c4e845fad413"]},"payload":{"lines":[1416,1416],"byte_range":[108136,108909],"five":[773,0,0,0,"01d2eea11a20"]},"key":"C07.E09","value":{"type":"int","value":2048,"unit":null},"cause":null,"events":1},"B":{"physical":{"lines":[1411,1411],"byte_range":[129403,130372],"five":[969,1,0,0,"021e28c85e1b"]},"payload":{"lines":[1411,1411],"byte_range":[129466,130369],"five":[903,0,0,0,"378c6d3d0721"]},"key":"C07.E09","value":{"type":"int","value":2048,"unit":null},"cause":null,"events":1}}
{"coord":"C07.E10","A":{"physical":{"lines":[1417,1417],"byte_range":[108910,109524],"five":[614,1,0,0,"5196c9980bb3"]},"payload":{"lines":[1417,1417],"byte_range":[108923,109523],"five":[600,0,0,0,"75a343bf9e46"]},"key":"C07.E10","value":null,"cause":{"kind":"BRANCH_NOT_SELECTED","origin":"C07.E10","propagation":[]},"events":0},"B":{"physical":{"lines":[1412,1412],"byte_range":[130372,131138],"five":[766,1,0,0,"05fefbc2f7ab"]},"payload":{"lines":[1412,1412],"byte_range":[130435,131135],"five":[700,0,0,0,"5179f41dfe85"]},"key":"C07.E10","value":null,"cause":{"kind":"BRANCH_NOT_SELECTED","origin":"C07.E10","propagation":[]},"events":0}}
{"coord":"C07.E11","A":{"physical":{"lines":[1418,1418],"byte_range":[109524,110513],"five":[989,1,0,0,"cb1119656cd3"]},"payload":{"lines":[1418,1418],"byte_range":[109537,110512],"five":[975,0,0,0,"03cc207c7485"]},"key":"C07.E11","value":{"type":"model_call","value":{"target":"ata_dev_config_chs","args":[{"type":"ata_dev_s *","object":"dev"}],"declared_return":"void","source_line":356},"unit":null},"cause":null,"events":1},"B":{"physical":{"lines":[1413,1413],"byte_range":[131138,132347],"five":[1209,1,0,0,"b1b0c3a9f934"]},"payload":{"lines":[1413,1413],"byte_range":[131201,132344],"five":[1143,0,0,0,"491a7a67a907"]},"key":"C07.E11","value":{"type":"model_call","value":{"target":"ata_dev_config_chs","args":[{"type":"ata_dev_s *","object":"dev"}],"declared_return":"void","source_line":356},"unit":null},"cause":null,"events":1}}
{"coord":"C07.E12","A":{"physical":{"lines":[1419,1419],"byte_range":[110513,112221],"five":[1708,1,0,0,"b4e01ea689e1"]},"payload":{"lines":[1419,1419],"byte_range":[110526,112220],"five":[1694,0,0,0,"a9df0a3d4eb7"]},"key":"C07.E12","value":{"type":"bool","value":false,"unit":null},"cause":null,"events":1},"B":{"physical":{"lines":[1414,1414],"byte_range":[132347,134369],"five":[2022,1,0,0,"826a43760212"]},"payload":{"lines":[1414,1414],"byte_range":[132420,134366],"five":[1946,0,0,0,"e5c1ca1ae800"]},"key":"C07.E12","value":{"type":"bool","value":false,"unit":null},"cause":null,"events":1}}
{"coord":"C07.E13","A":{"physical":{"lines":[1420,1420],"byte_range":[112221,113062],"five":[841,1,0,0,"66e0a2896fdc"]},"payload":{"lines":[1420,1420],"byte_range":[112234,113061],"five":[827,0,0,0,"16ed9e0f7cc6"]},"key":"C07.E13","value":null,"cause":{"kind":"BRANCH_NOT_SELECTED","origin":"C07.E13","propagation":[]},"events":0},"B":{"physical":{"lines":[1415,1415],"byte_range":[134369,135404],"five":[1035,1,0,0,"15d9800a2231"]},"payload":{"lines":[1415,1415],"byte_range":[134448,135401],"five":[953,0,0,0,"8d5903c0ee3c"]},"key":"C07.E13","value":null,"cause":{"kind":"BRANCH_NOT_SELECTED","origin":"C07.E13","propagation":[]},"events":0}}
{"coord":"C07.E14","A":{"physical":{"lines":[1421,1421],"byte_range":[113062,115165],"five":[2103,1,0,0,"e0dfdf5631ab"]},"payload":{"lines":[1421,1421],"byte_range":[113075,115164],"five":[2089,0,0,0,"dd119f17bf8c"]},"key":"C07.E14","value":{"type":"write_sequence","value":[{"kind":"WRITE","type":"u16","unit":"cylinders","source":"W1","destination":"dev.cylinders","before":0,"after":1024,"same_value":false,"sequence":1,"source_line":192},{"kind":"WRITE","type":"u16","unit":"heads","source":"W3","destination":"dev.heads","before":0,"after":8,"same_value":false,"sequence":2,"source_line":193},{"kind":"WRITE","type":"u16","unit":"sectors_per_track","source":"W6","destination":"dev.sectors","before":0,"after":32,"same_value":false,"sequence":3,"source_line":194}],"unit":null},"cause":null,"events":3},"B":{"physical":{"lines":[1416,1416],"byte_range":[135404,137925],"five":[2521,1,0,0,"fc5759629e63"]},"payload":{"lines":[1416,1416],"byte_range":[135483,137922],"five":[2439,0,0,0,"53dc25a2e24a"]},"key":"C07.E14","value":{"type":"write_sequence","value":[{"kind":"WRITE","type":"u16","unit":"cylinders","source":"W1","destination":"dev.cylinders","before":0,"after":1024,"same_value":false,"sequence":1,"source_line":192},{"kind":"WRITE","type":"u16","unit":"heads","source":"W3","destination":"dev.heads","before":0,"after":8,"same_value":false,"sequence":2,"source_line":193},{"kind":"WRITE","type":"u16","unit":"sectors_per_track","source":"W6","destination":"dev.sectors","before":0,"after":32,"same_value":false,"sequence":3,"source_line":194}],"unit":null},"cause":null,"events":3}}
{"coord":"C12.E01","A":{"physical":{"lines":[1478,1478],"byte_range":[162990,163480],"five":[490,1,0,0,"27743fddcca3"]},"payload":{"lines":[1478,1478],"byte_range":[163003,163479],"five":[476,0,0,0,"61b2f68401c9"]},"key":"C12.E01","value":null,"cause":{"kind":"VALUE_ABSENT","origin":"C12.E01","propagation":[]},"events":0},"B":{"physical":{"lines":[1473,1473],"byte_range":[196590,197205],"five":[615,1,0,0,"0fead5eecfb9"]},"payload":{"lines":[1473,1473],"byte_range":[196652,197202],"five":[550,0,0,0,"9f2da074be07"]},"key":"C12.E01","value":null,"cause":{"kind":"VALUE_ABSENT","origin":"C12.E01","propagation":[]},"events":0}}
{"coord":"C12.E05","A":{"physical":{"lines":[1479,1479],"byte_range":[163480,164057],"five":[577,1,0,0,"c63e1a7f95fa"]},"payload":{"lines":[1479,1479],"byte_range":[163493,164056],"five":[563,0,0,0,"fe6b06a6e3e1"]},"key":"C12.E05","value":{"type":"u16","value":0,"unit":"IDENTIFY_word"},"cause":null,"events":1},"B":{"physical":{"lines":[1474,1474],"byte_range":[197205,197928],"five":[723,1,0,0,"866e4a2aae20"]},"payload":{"lines":[1474,1474],"byte_range":[197268,197925],"five":[657,0,0,0,"0a270fd3f776"]},"key":"C12.E05","value":{"type":"u16","value":0,"unit":"IDENTIFY_word"},"cause":null,"events":1}}
{"coord":"C12.E02","A":{"physical":{"lines":[1480,1480],"byte_range":[164057,164633],"five":[576,1,0,0,"6727a3ee6655"]},"payload":{"lines":[1480,1480],"byte_range":[164070,164632],"five":[562,0,0,0,"dc6cc0aa670a"]},"key":"C12.E02","value":null,"cause":{"kind":"VALUE_ABSENT","origin":"C12.E01","propagation":["E02"]},"events":0},"B":{"physical":{"lines":[1475,1475],"byte_range":[197928,198648],"five":[720,1,0,0,"83375b307699"]},"payload":{"lines":[1475,1475],"byte_range":[197991,198645],"five":[654,0,0,0,"77470703ed6b"]},"key":"C12.E02","value":null,"cause":{"kind":"VALUE_ABSENT","origin":"C12.E01","propagation":["E02"]},"events":0}}
{"coord":"C12.E03","A":{"physical":{"lines":[1481,1481],"byte_range":[164633,165212],"five":[579,1,0,0,"a0539328240c"]},"payload":{"lines":[1481,1481],"byte_range":[164646,165211],"five":[565,0,0,0,"2c4d0938aa09"]},"key":"C12.E03","value":null,"cause":{"kind":"VALUE_ABSENT","origin":"C12.E01","propagation":["E03"]},"events":0},"B":{"physical":{"lines":[1476,1476],"byte_range":[198648,199374],"five":[726,1,0,0,"3335c47acbd7"]},"payload":{"lines":[1476,1476],"byte_range":[198714,199371],"five":[657,0,0,0,"9a5fff080cda"]},"key":"C12.E03","value":null,"cause":{"kind":"VALUE_ABSENT","origin":"C12.E01","propagation":["E03"]},"events":0}}
{"coord":"C12.E04","A":{"physical":{"lines":[1482,1482],"byte_range":[165212,165790],"five":[578,1,0,0,"76596168d9b6"]},"payload":{"lines":[1482,1482],"byte_range":[165225,165789],"five":[564,0,0,0,"61c6c155ff22"]},"key":"C12.E04","value":null,"cause":{"kind":"VALUE_ABSENT","origin":"C12.E01","propagation":["E04"]},"events":0},"B":{"physical":{"lines":[1477,1477],"byte_range":[199374,200098],"five":[724,1,0,0,"a77277547acd"]},"payload":{"lines":[1477,1477],"byte_range":[199439,200095],"five":[656,0,0,0,"6a195fe27daf"]},"key":"C12.E04","value":null,"cause":{"kind":"VALUE_ABSENT","origin":"C12.E01","propagation":["E04"]},"events":0}}
{"coord":"C12.E06","A":{"physical":{"lines":[1483,1483],"byte_range":[165790,166561],"five":[771,1,0,0,"86866d2c7b20"]},"payload":{"lines":[1483,1483],"byte_range":[165803,166560],"five":[757,0,0,0,"27c0a4aa558b"]},"key":"C12.E06","value":{"type":"int","value":0,"unit":null},"cause":null,"events":1},"B":{"physical":{"lines":[1478,1478],"byte_range":[200098,201049],"five":[951,1,0,0,"f64777d7fb72"]},"payload":{"lines":[1478,1478],"byte_range":[200159,201046],"five":[887,0,0,0,"9a8b8381ea6a"]},"key":"C12.E06","value":{"type":"int","value":0,"unit":null},"cause":null,"events":1}}
{"coord":"C12.E07","A":{"physical":{"lines":[1484,1484],"byte_range":[166561,167332],"five":[771,1,0,0,"6690ceec345a"]},"payload":{"lines":[1484,1484],"byte_range":[166574,167331],"five":[757,0,0,0,"1abe8645940c"]},"key":"C12.E07","value":{"type":"int","value":0,"unit":null},"cause":null,"events":1},"B":{"physical":{"lines":[1479,1479],"byte_range":[201049,202000],"five":[951,1,0,0,"f09bfea00ae6"]},"payload":{"lines":[1479,1479],"byte_range":[201110,201997],"five":[887,0,0,0,"37304c65cd3e"]},"key":"C12.E07","value":{"type":"int","value":0,"unit":null},"cause":null,"events":1}}
{"coord":"C12.E08","A":{"physical":{"lines":[1485,1485],"byte_range":[167332,168123],"five":[791,1,0,0,"ea644fd58d58"]},"payload":{"lines":[1485,1485],"byte_range":[167345,168122],"five":[777,0,0,0,"8c65055327d3"]},"key":"C12.E08","value":{"type":"int","value":0,"unit":null},"cause":null,"events":1},"B":{"physical":{"lines":[1480,1480],"byte_range":[202000,202981],"five":[981,1,0,0,"d7860f54badb"]},"payload":{"lines":[1480,1480],"byte_range":[202071,202978],"five":[907,0,0,0,"b244bf68ac91"]},"key":"C12.E08","value":{"type":"int","value":0,"unit":null},"cause":null,"events":1}}
{"coord":"C12.E09","A":{"physical":{"lines":[1486,1486],"byte_range":[168123,168898],"five":[775,1,0,0,"be9bf3defcda"]},"payload":{"lines":[1486,1486],"byte_range":[168136,168897],"five":[761,0,0,0,"d97d17286883"]},"key":"C12.E09","value":{"type":"int","value":0,"unit":null},"cause":null,"events":1},"B":{"physical":{"lines":[1481,1481],"byte_range":[202981,203938],"five":[957,1,0,0,"7fdba48b8fc6"]},"payload":{"lines":[1481,1481],"byte_range":[203044,203935],"five":[891,0,0,0,"12d99d434af6"]},"key":"C12.E09","value":{"type":"int","value":0,"unit":null},"cause":null,"events":1}}
{"coord":"C12.E10","A":{"physical":{"lines":[1487,1487],"byte_range":[168898,169512],"five":[614,1,0,0,"5ac4feffc788"]},"payload":{"lines":[1487,1487],"byte_range":[168911,169511],"five":[600,0,0,0,"a0a06384f342"]},"key":"C12.E10","value":null,"cause":{"kind":"BRANCH_NOT_SELECTED","origin":"C12.E10","propagation":[]},"events":0},"B":{"physical":{"lines":[1482,1482],"byte_range":[203938,204704],"five":[766,1,0,0,"d81ddf7506f1"]},"payload":{"lines":[1482,1482],"byte_range":[204001,204701],"five":[700,0,0,0,"587e9ed31b27"]},"key":"C12.E10","value":null,"cause":{"kind":"BRANCH_NOT_SELECTED","origin":"C12.E10","propagation":[]},"events":0}}
{"coord":"C12.E11","A":{"physical":{"lines":[1488,1488],"byte_range":[169512,170501],"five":[989,1,0,0,"66a2b3d8815c"]},"payload":{"lines":[1488,1488],"byte_range":[169525,170500],"five":[975,0,0,0,"9632e3580545"]},"key":"C12.E11","value":{"type":"model_call","value":{"target":"ata_dev_config_chs","args":[{"type":"ata_dev_s *","object":"dev"}],"declared_return":"void","source_line":356},"unit":null},"cause":null,"events":1},"B":{"physical":{"lines":[1483,1483],"byte_range":[204704,205913],"five":[1209,1,0,0,"0235ba368d93"]},"payload":{"lines":[1483,1483],"byte_range":[204767,205910],"five":[1143,0,0,0,"0a2c00658e28"]},"key":"C12.E11","value":{"type":"model_call","value":{"target":"ata_dev_config_chs","args":[{"type":"ata_dev_s *","object":"dev"}],"declared_return":"void","source_line":356},"unit":null},"cause":null,"events":1}}
{"coord":"C12.E12","A":{"physical":{"lines":[1489,1489],"byte_range":[170501,172317],"five":[1816,1,0,0,"94d1d7eac7c1"]},"payload":{"lines":[1489,1489],"byte_range":[170514,172316],"five":[1802,0,0,0,"78d3e078b971"]},"key":"C12.E12","value":{"type":"bool","value":true,"unit":null},"cause":null,"events":1},"B":{"physical":{"lines":[1484,1484],"byte_range":[205913,208059],"five":[2146,1,0,0,"4832af9ac424"]},"payload":{"lines":[1484,1484],"byte_range":[205986,208056],"five":[2070,0,0,0,"9c99c61123b9"]},"key":"C12.E12","value":{"type":"bool","value":true,"unit":null},"cause":null,"events":1}}
{"coord":"C12.E13","A":{"physical":{"lines":[1490,1490],"byte_range":[172317,174427],"five":[2110,1,0,0,"100e681784dd"]},"payload":{"lines":[1490,1490],"byte_range":[172330,174426],"five":[2096,0,0,0,"c64aafdef76c"]},"key":"C12.E13","value":{"type":"write_sequence","value":[{"kind":"WRITE","type":"u16","unit":"cylinders","source":"W54","destination":"dev.cylinders","before":0,"after":1,"same_value":false,"sequence":1,"source_line":187},{"kind":"WRITE","type":"u16","unit":"heads","source":"W55","destination":"dev.heads","before":0,"after":1,"same_value":false,"sequence":2,"source_line":188},{"kind":"WRITE","type":"u16","unit":"sectors_per_track","source":"W56","destination":"dev.sectors","before":0,"after":1,"same_value":false,"sequence":3,"source_line":189}],"unit":null},"cause":null,"events":3},"B":{"physical":{"lines":[1485,1485],"byte_range":[208059,210587],"five":[2528,1,0,0,"ada8ff9f1067"]},"payload":{"lines":[1485,1485],"byte_range":[208138,210584],"five":[2446,0,0,0,"34dcc9512d1e"]},"key":"C12.E13","value":{"type":"write_sequence","value":[{"kind":"WRITE","type":"u16","unit":"cylinders","source":"W54","destination":"dev.cylinders","before":0,"after":1,"same_value":false,"sequence":1,"source_line":187},{"kind":"WRITE","type":"u16","unit":"heads","source":"W55","destination":"dev.heads","before":0,"after":1,"same_value":false,"sequence":2,"source_line":188},{"kind":"WRITE","type":"u16","unit":"sectors_per_track","source":"W56","destination":"dev.sectors","before":0,"after":1,"same_value":false,"sequence":3,"source_line":189}],"unit":null},"cause":null,"events":3}}
{"coord":"C12.E14","A":{"physical":{"lines":[1491,1491],"byte_range":[174427,175256],"five":[829,1,0,0,"346b59d2159f"]},"payload":{"lines":[1491,1491],"byte_range":[174440,175255],"five":[815,0,0,0,"4c23df045020"]},"key":"C12.E14","value":null,"cause":{"kind":"BRANCH_NOT_SELECTED","origin":"C12.E14","propagation":[]},"events":0},"B":{"physical":{"lines":[1486,1486],"byte_range":[210587,211610],"five":[1023,1,0,0,"f9d2a1e96782"]},"payload":{"lines":[1486,1486],"byte_range":[210666,211607],"five":[941,0,0,0,"a39b3aa42d86"]},"key":"C12.E14","value":null,"cause":{"kind":"BRANCH_NOT_SELECTED","origin":"C12.E14","propagation":[]},"events":0}}
```

<!-- M.totals -->
```jsonl
{"counts":[560,404,156,456],"sample_counts":[112,68,44,76],"P6":{"verified_claims":14,"quotes_reconfirmed":14,"downgraded_to_inferred":0},"ordinary":27,"old_new_state":[[157,4,109,270],[157,4,110,271]],"pending_historical_sample_returns":40,"A_and_B_pairs":280}
```
