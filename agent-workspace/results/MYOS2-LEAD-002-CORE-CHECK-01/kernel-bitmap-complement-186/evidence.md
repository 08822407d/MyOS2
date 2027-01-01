---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-BITMAP-COMPLEMENT-186
record_type: fixed_quotes_and_frozen_readback
evidence_class: 固定源码、已发表原件、题给普通值的双路演算及冻结成品复读
produced_by: gpt-6.2-sol
model_per_owner: gpt-6.2-sol / max
authored_by: MYOS2-LEAD-002-CODEX-EXEC-46
author_task_id: 01a2699f-4b9a-7160-97bd-4e844db6f53a
client_model: gpt-6.2-sol
client_reasoning_effort: max
backend_attestation: UNATTESTED
publication_assignment: 01a22f30-ddbe-7641-aeca-413102bb53f7
publication_status_at_freeze: PENDING
actual_G04: PENDING_POST_PUBLICATION
mainline_acceptance: PENDING
date: '2026-12-12'
date_timezone: Asia/Shanghai
phase: 2
base_snapshot: time（分支名）
source_pin_short12: a039d9803ade
exec_parent_short12: 3e453ef865ee
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/256-kernel-bitmap-complement-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ERRNO-NAME-LOOKUP-185-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-12-errno185-reviewed-bitmap186.md
- mykernel/include/linux/lib/bitmap.h
- mykernel/lib/bitmap.c
- mykernel/include/linux/kernel/asm-generic/bitsperlong.h
- mykernel/include/linux/kernel/bitops.h
- mykernel/include/uapi/linux/const.h
- mykernel/include/linux/kernel/bits.h
- mykernel/include/linux/kernel/types.h
- mykernel/lib/printf/vsprintf.c
- mykernel/arch/x86_64/insns/bitops_arch.h
- mykernel/include/linux/kernel/const.h
- mykernel/include/uapi/linux/kernel.h
- mykernel/scripts/options_flags.cmake
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/kernel-errno-name-lookup.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/kernel-errno-name-lookup-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/kernel-bitmap-complement.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/kernel-bitmap-complement-paths.dot
input_identities:
  I186:
    path: agent-workspace/lead/MYOS2-LEAD-002/256-kernel-bitmap-complement-contract.md
    commit_short12: 8a9405be31cf
    blob_short12: 790d14586500
    sha256_short12: 26d0f35d4d14
    bytes: 40909
    physical_lines: 349
    use_lines:
    - - 4
      - 4
    - - 237
      - 349
    use: 实际发布合同的题给输入、原窗口和验收条款。
    original_identity:
      task_id:
        line: 2
        value: MYOS2-LEAD-002-CORE-CHECK-01
      track_id:
        line: 3
        value: MYOS2-LEAD-002
      followup_id:
        line: 4
        value: CORE-KERNEL-BITMAP-COMPLEMENT-186
      record_type:
        line: 5
        value: bounded_source_model_successor_contract
      authored_by:
        line: 8
        value: MYOS2-LEAD-002-CODEX-DESIGN-186
  A185:
    path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ERRNO-NAME-LOOKUP-185-review.md
    commit_short12: 8a9405be31cf
    blob_short12: acac50c0ae36
    sha256_short12: d9548bce1d82
    bytes: 26236
    physical_lines: 278
    use_lines:
    - - 28
      - 28
    - - 42
      - 47
    - - 58
      - 69
    - - 75
      - 102
    - - 204
      - 238
    - - 258
      - 278
    use: 核本轮实际发表的采纳、原件入口、两项旧判闭和 R185-01 开放。
    original_identity:
      task_id:
        line: 2
        value: MYOS2-LEAD-002-CORE-CHECK-01
      track_id:
        line: 3
        value: MYOS2-LEAD-002
      record_type:
        line: 4
        value: adopted_independent_review
      followup_id:
        line: 28
        value: CORE-KERNEL-ERRNO-NAME-LOOKUP-185
      independent_review_by:
        line: 55
        value: MYOS2-LEAD-002-CODEX-REVIEW-185
  C185:
    path: agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-12-errno185-reviewed-bitmap186.md
    commit_short12: 8a9405be31cf
    blob_short12: 75e72cb0c14c
    sha256_short12: 83dbfc427f05
    bytes: 7100
    physical_lines: 133
    use_lines:
    - - 28
      - 28
    - - 59
      - 80
    - - 84
      - 133
    use: 核同轮检查点所载作者回读、发令与当时的讨论边界。
    original_identity:
      task_id:
        line: 2
        value: MYOS2-LEAD-002-CORE-CHECK-01
      track_id:
        line: 3
        value: MYOS2-LEAD-002
      record_type:
        line: 4
        value: publication_checkpoint
      followup_id:
        line: 30
        value: CORE-KERNEL-ERRNO-NAME-LOOKUP-185
      independent_review_by:
        line: 57
        value: MYOS2-LEAD-002-CODEX-REVIEW-185
  H:
    path: mykernel/include/linux/lib/bitmap.h
    commit_short12: a039d9803ade
    blob_short12: 1a6df8f6c9e4
    sha256_short12: d4436783adab
    bytes: 24516
    physical_lines: 604
    use_lines:
    - - 5
      - 12
    - - 144
      - 145
    - - 237
      - 239
    - - 352
      - 359
    use: 核包装定义、两种整字赋值路径、注释中的末字掩码和声明。
  B:
    path: mykernel/lib/bitmap.c
    commit_short12: a039d9803ade
    blob_short12: c702f5858fa5
    sha256_short12: f840a412b885
    bytes: 51447
    physical_lines: 1550
    use_lines:
    - - 7
      - 22
    - - 24
      - 39
    - - 83
      - 89
    use: 核辅助定义、升序读取与整字赋值、导出及注释范围。
  K:
    path: mykernel/include/linux/kernel/asm-generic/bitsperlong.h
    commit_short12: a039d9803ade
    blob_short12: 56f71a53ad49
    sha256_short12: f52d1af17721
    bytes: 1172
    physical_lines: 33
    use_lines:
    - - 5
      - 7
    - - 21
      - 31
    - - 30
      - 31
    use: 核 64 位边界和常量性、上界、正数的短路。
  O:
    path: mykernel/include/linux/kernel/bitops.h
    commit_short12: a039d9803ade
    blob_short12: 4b867c99cee0
    sha256_short12: 32c38d217ce8
    bytes: 8259
    physical_lines: 314
    use_lines:
    - - 5
      - 6
    - - 15
      - 16
    - - 21
      - 21
    use: 核 sizeof 乘积、按字上取整和 include 路径。
  U:
    path: mykernel/include/uapi/linux/const.h
    commit_short12: a039d9803ade
    blob_short12: d8bcaf7e3151
    sha256_short12: 1865860ade90
    bytes: 1091
    physical_lines: 39
    use_lines:
    - - 30
      - 33
    use: 核向上取整展开中的加、减、除。
  P:
    path: mykernel/include/linux/kernel/bits.h
    commit_short12: a039d9803ade
    blob_short12: cd48aca4a178
    sha256_short12: 789a0156b9f9
    bytes: 1706
    physical_lines: 53
    use_lines:
    - - 5
      - 13
    use: 核 8 位字节和位号所在字。
  T:
    path: mykernel/include/linux/kernel/types.h
    commit_short12: a039d9803ade
    blob_short12: ef531baa8317
    sha256_short12: 455ddf978d1c
    bytes: 6524
    physical_lines: 241
    use_lines:
    - - 12
      - 19
    - - 26
      - 27
    use: 核声明宏使用 unsigned long 数组与长度。
  C:
    path: mykernel/lib/printf/vsprintf.c
    commit_short12: a039d9803ade
    blob_short12: 7a3786ed49c0
    sha256_short12: 606edffe22ef
    bytes: 92585
    physical_lines: 3612
    use_lines:
    - - 3322
      - 3327
    - - 3457
      - 3469
    - - 3471
      - 3492
    use: 核 vsscanf 集合准备、负集合支路与后续调用边界。
  A:
    path: mykernel/arch/x86_64/insns/bitops_arch.h
    commit_short12: a039d9803ade
    blob_short12: 87ae81db82d1
    sha256_short12: 40b7d0f4a43e
    bytes: 12416
    physical_lines: 492
    use_lines:
    - - 14
      - 26
    - - 35
      - 35
    - - 53
      - 65
    - - 108
      - 108
    - - 110
      - 110
    - - 313
      - 322
    use: 核 DEBUG 分支、位操作别名、候选定义及机器层待证。
  CH:
    path: mykernel/include/linux/kernel/const.h
    commit_short12: a039d9803ade
    blob_short12: 814d13b85528
    sha256_short12: 0c0dc303a105
    bytes: 469
    physical_lines: 17
    use_lines:
    - - 1
      - 5
    use: 核 linux/kernel/const.h 到 UAPI const.h 的路径。
  UH:
    path: mykernel/include/uapi/linux/kernel.h
    commit_short12: a039d9803ade
    blob_short12: 7f15a2e29baf
    sha256_short12: 15c46b081067
    bytes: 227
    physical_lines: 8
    use_lines:
    - - 3
      - 8
    use: 核 uapi/linux/kernel.h 中通往 const.h 的 include。
  F:
    path: mykernel/scripts/options_flags.cmake
    commit_short12: a039d9803ade
    blob_short12: 6019436417ad
    sha256_short12: 67d64e8ae02f
    bytes: 2658
    physical_lines: 85
    use_lines:
    - - 7
      - 10
    - - 16
      - 23
    - - 38
      - 51
    - - 57
      - 75
    use: 核固定配置文字与 time flags 金丝雀。
  M185:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/MANIFEST.md
    commit_short12: 3e453ef865ee
    blob_short12: 2cff7ad450b3
    sha256_short12: 94128674cc5c
    bytes: 36734
    physical_lines: 1211
    use_lines:
    - - 4
      - 4
    - - 1200
      - 1211
    use: 核发表六件的路径、Blob、字节和原工单身份。
    original_identity:
      task_id:
        line: 2
        value: MYOS2-LEAD-002-CORE-CHECK-01
      track_id:
        line: 3
        value: MYOS2-LEAD-002
      followup_id:
        line: 4
        value: CORE-KERNEL-ERRNO-NAME-LOOKUP-185
      record_type:
        line: 5
        value: errno_name_lookup_author_manifest
      authored_by:
        line: 9
        value: MYOS2-LEAD-002-CODEX-EXEC-45
  B185:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/kernel-errno-name-lookup.md
    commit_short12: 3e453ef865ee
    blob_short12: 342949f418a7
    sha256_short12: 2a922aecd6c1
    bytes: 23917
    physical_lines: 572
    use_lines:
    - - 4
      - 4
    - - 506
      - 514
    - - 516
      - 531
    - - 539
      - 544
    - - 550
      - 566
    use: 回读七案、三笔、两表及十三项，并恢复实际消费端点。
    original_identity:
      task_id:
        line: 2
        value: MYOS2-LEAD-002-CORE-CHECK-01
      track_id:
        line: 3
        value: MYOS2-LEAD-002
      followup_id:
        line: 4
        value: CORE-KERNEL-ERRNO-NAME-LOOKUP-185
      record_type:
        line: 5
        value: maintainer_source_report
      authored_by:
        line: 9
        value: MYOS2-LEAD-002-CODEX-EXEC-45
  Y185:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/facts-and-boundaries.yaml
    commit_short12: 3e453ef865ee
    blob_short12: f2acca16726a
    sha256_short12: b20148754341
    bytes: 110185
    physical_lines: 4414
    use_lines:
    - - 3
      - 3
    - - 640
      - 654
    - - 655
      - 697
    - - 1333
      - 1466
    - - 3115
      - 3734
    - - 3880
      - 3940
    use: 回读七案事实数据、错误码表以及 t07.last_owner 事实边。
    original_identity:
      task_id:
        line: 1
        value: MYOS2-LEAD-002-CORE-CHECK-01
      track_id:
        line: 2
        value: MYOS2-LEAD-002
      followup_id:
        line: 3
        value: CORE-KERNEL-ERRNO-NAME-LOOKUP-185
      record_type:
        line: 4
        value: source_model_facts_and_graph
      authored_by:
        line: 8
        value: MYOS2-LEAD-002-CODEX-EXEC-45
  G185:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/kernel-errno-name-lookup-paths.dot
    commit_short12: 3e453ef865ee
    blob_short12: '934038238562'
    sha256_short12: c1cc61b7d54a
    bytes: 25597
    physical_lines: 528
    use_lines:
    - - 5
      - 5
    - - 473
      - 477
    use: 回读 t07.last_owner 的独立 DOT 边。
    original_identity:
      task_id:
        line: 3
        value: MYOS2-LEAD-002-CORE-CHECK-01
      track_id:
        line: 4
        value: MYOS2-LEAD-002
      followup_id:
        line: 5
        value: CORE-KERNEL-ERRNO-NAME-LOOKUP-185
      record_type:
        line: 6
        value: two_independent_dot_graph_sections
      authored_by:
        line: 10
        value: MYOS2-LEAD-002-CODEX-EXEC-45
  D185:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/deferred-findings.yaml
    commit_short12: 3e453ef865ee
    blob_short12: b0868cf01fcd
    sha256_short12: ac18921c7d91
    bytes: 62106
    physical_lines: 1921
    use_lines:
    - - 3
      - 3
    - - 637
      - 663
    - - 737
      - 751
    - - 752
      - 1235
    - - 1236
      - 1865
    - - 1866
      - 1921
    use: 回读两个旧自检消费位置及历史判闭、27 项待证原记录。
    original_identity:
      task_id:
        line: 1
        value: MYOS2-LEAD-002-CORE-CHECK-01
      track_id:
        line: 2
        value: MYOS2-LEAD-002
      followup_id:
        line: 3
        value: CORE-KERNEL-ERRNO-NAME-LOOKUP-185
      record_type:
        line: 4
        value: deferred_findings_and_independent_closure_conditions
      authored_by:
        line: 8
        value: MYOS2-LEAD-002-CODEX-EXEC-45
  E185:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/evidence.md
    commit_short12: 3e453ef865ee
    blob_short12: c0ff9ca7c722
    sha256_short12: f7e03abc5ef4
    bytes: 34307
    physical_lines: 1051
    use_lines:
    - - 4
      - 4
    - - 612
      - 667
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
    use: 回读证据的真实消费位置、逐项读数及冻结图摘录。
    original_identity:
      task_id:
        line: 2
        value: MYOS2-LEAD-002-CORE-CHECK-01
      track_id:
        line: 3
        value: MYOS2-LEAD-002
      followup_id:
        line: 4
        value: CORE-KERNEL-ERRNO-NAME-LOOKUP-185
      record_type:
        line: 5
        value: fixed_windows_and_final_artifact_readback
      authored_by:
        line: 9
        value: MYOS2-LEAD-002-CODEX-EXEC-45
  B186:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/kernel-bitmap-complement.md
    version: FROZEN_AUTHOR_BYTES_BEFORE_PUBLICATION
    blob_short12: 1b9eac4cf2ee
    sha256_short12: be7bb96aa731
    bytes: 28356
    physical_lines: 717
    original_identity:
      followup_id: CORE-KERNEL-BITMAP-COMPLEMENT-186
      physical_line: 4
    consumes: 维护表与三态
    use_lines:
    - - 661
      - 677
    - - 678
      - 683
    - - 684
      - 702
    - - 703
      - 712
    use: 从最终主表按案复读整字、余位、汇总及 B08 三态。
    case_lines:
    - 669
    - 676
    total_line: 682
    B08_state_lines:
    - 709
    - 710
    - 711
  Y186:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/facts-and-boundaries.yaml
    version: FROZEN_AUTHOR_BYTES_BEFORE_PUBLICATION
    blob_short12: 95bca40476ce
    sha256_short12: 40a24d91e108
    bytes: 90639
    physical_lines: 4279
    original_identity:
      followup_id: CORE-KERNEL-BITMAP-COMPLEMENT-186
      physical_line: 3
    consumes: 已冻结图与数据
    use_lines:
    - - 3819
      - 3863
    - - 3865
      - 4267
    - - 4047
      - 4095
    - - 4192
      - 4224
    - - 4225
      - 4259
    - - 777
      - 3707
    - - 3708
      - 3718
    - - 3719
      - 3815
    use: 从成品解析节点和边、证据键及相应 B06 和 B08 原字段。
  G186:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/kernel-bitmap-complement-paths.dot
    version: FROZEN_AUTHOR_BYTES_BEFORE_PUBLICATION
    blob_short12: 5f213f138ff8
    sha256_short12: 9b5ad1578eea
    bytes: 18180
    physical_lines: 385
    original_identity:
      followup_id: CORE-KERNEL-BITMAP-COMPLEMENT-186
      physical_line: 5
    consumes: 已冻结图与数据
    use_lines:
    - - 348
      - 362
    - - 363
      - 384
    - - 378
      - 378
    - - 382
      - 382
    - - 383
      - 383
    use: 从成品解析节点和边、证据键及相应 B06 和 B08 原字段。
status: final
open_questions:
- CORE-KERNEL-ERRNO-NAME-LOOKUP-185::R185-01 已补正三处，待独立判闭。
- 真实活动翻译、常量传播、编译及链接、调用和位操作实现及运转结果待证。
- 继承的 27 项技术待证沿用历史范围与重开条件。
frozen_main_table:
  path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/kernel-bitmap-complement.md
  version: FROZEN_AUTHOR_BYTES_BEFORE_PUBLICATION
  blob_short12: 1b9eac4cf2ee
  sha256_short12: be7bb96aa731
  bytes: 28356
  physical_lines: 717
  original_identity:
    followup_id: CORE-KERNEL-BITMAP-COMPLEMENT-186
    physical_line: 4
  consumes: 维护表与三态
  use_lines:
  - - 661
    - 677
  - - 678
    - 683
  - - 684
    - 702
  - - 703
    - 712
  use: 从最终主表按案复读整字、余位、汇总及 B08 三态。
  case_lines:
  - 669
  - 676
  total_line: 682
  B08_state_lines:
  - 709
  - 710
  - 711
frozen_graph_files:
  facts-and-boundaries.yaml:
    blob_short12: 95bca40476ce
    sha256_short12: 40a24d91e108
    bytes: 90639
    physical_lines: 4279
    nodes: 15
    edges: 22
    node_fields: 45
    edge_top_level_fields: 178
    duplicate_ids: 0
    dangling_endpoints: 0
    unresolved_evidence_keys: 0
    duplicate_evidence_keys: 0
    use_lines:
      nodes:
      - 3819
      - 3863
      edges:
      - 3865
      - 4267
    excerpt_lines:
      b06.tail:
      - 4047
      - 4095
      b08.complement:
      - 4192
      - 4224
      b08.clear:
      - 4225
      - 4259
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/facts-and-boundaries.yaml
  kernel-bitmap-complement-paths.dot:
    blob_short12: 5f213f138ff8
    sha256_short12: 9b5ad1578eea
    bytes: 18180
    physical_lines: 385
    nodes: 15
    edges: 22
    node_fields: 45
    edge_top_level_fields: 178
    duplicate_ids: 0
    dangling_endpoints: 0
    unresolved_evidence_keys: 0
    duplicate_evidence_keys: 0
    use_lines:
      nodes:
      - 348
      - 362
      edges:
      - 363
      - 384
    excerpt_lines:
      b06.tail:
      - 378
      - 378
      b08.complement:
      - 382
      - 382
      b08.clear:
      - 383
      - 383
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/kernel-bitmap-complement-paths.dot
R185_01_relation_1:
  consumer:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/evidence.md
    commit_short12: 3e453ef865ee
    blob_short12: c0ff9ca7c722
    sha256_short12: f7e03abc5ef4
    bytes: 34307
    followup_id: CORE-KERNEL-ERRNO-NAME-LOOKUP-185
    identity_line: 4
    physical_lines:
    - - 704
      - 714
    - - 718
      - 746
  input:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/kernel-errno-name-lookup.md
    commit_short12: 3e453ef865ee
    blob_short12: 342949f418a7
    sha256_short12: 2a922aecd6c1
    bytes: 23917
    followup_id: CORE-KERNEL-ERRNO-NAME-LOOKUP-185
    identity_line: 4
    physical_lines:
    - - 508
      - 514
    - - 539
      - 544
    - - 550
      - 566
  actual_use: 证据件取主表七案末色与累计写／去重、两张表长度、13 次查询和由查询逐行合计的类别。
  status: OPEN / 已补正，待独审
  required_location: evidence.md
graph_comparison:
  node_fields: 45
  edge_fields: 178
  nested_and_ordered_keys_compared: true
  differences: 0
  missing_ids: 0
  extra_ids: 0
  duplicate_ids: 0
  dangling_endpoints: 0
  unresolvable_keys: 0
self_check:
  verified_claims: 8
  quotes_reconfirmed: 8
  downgraded_to_inferred: 0
stage_stop:
  preprocessing: NOT_RUN
  project_programs: NOT_RUN
  project_scripts: NOT_RUN
  compilation: NOT_RUN
  link: NOT_RUN
  Graphviz: NOT_RUN
  device_io: NOT_RUN
  vm: NOT_RUN
  bare_metal: NOT_RUN
  project_runtime: NOT_RUN
  full_local_P9: NOT_RUN
---

# 原字节、出处补正与冻结成果复算

## R185-01 第一项　185 证据件读取主件

头部的补正记录给出消费件、输入件的完整仓库路径、同次发表提交、短 Blob、SHA-256 短 12、物理行与用途。下列七行核了主表与证据件中实际摘取的三色、写入和去重数据。旧事实件的整数色键摘要亦从当前消费的 185 原件中定位。 [主件末色](https://github.com/08822407d/MyOS2/blob/3e453ef865ee/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/kernel-errno-name-lookup.md#L506) [旧证据摘录](https://github.com/08822407d/MyOS2/blob/3e453ef865ee/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/evidence.md#L704) [旧事实明细](https://github.com/08822407d/MyOS2/blob/3e453ef865ee/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/facts-and-boundaries.yaml#L655)

| 原例 | 主件行 | 证据件行 | 累计写/去重 | 前景/背景/初值 | 差异 |
| --- | --- | --- | --- | --- | --- |
| T01 | 508 | 706 | 0/0 | 0/0/6144 | 0 |
| T02 | 509 | 707 | 384/384 | 30/354/5760 | 0 |
| T03 | 510 | 708 | 256/256 | 34/222/5888 | 0 |
| T04 | 511 | 709 | 256/256 | 67/189/5888 | 0 |
| T05 | 512 | 710 | 768/768 | 0/768/5376 | 0 |
| T06 | 513 | 711 | 128/128 | 34/94/6016 | 0 |
| T07 | 514 | 712 | 384/128 | 19/109/6016 | 0 |

| 原例 | 主件行 | 证据件行 | 槽 | 返回 | 分类 | 取槽次数 | 差异 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| N01 | 552 | 722 | names_0[11] | EAGAIN | 有名 | 1 | 0 |
| N02 | 553 | 723 | names_0[11] | -EAGAIN | 有名 | 1 | 0 |
| N03 | 554 | 724 | names_0[0] | 空指针 | 表内空槽 | 1 | 0 |
| N04 | 555 | 725 | names_0[41] | 空指针 | 表内空槽 | 1 | 0 |
| N05 | 556 | 726 | names_0[133] | EHWPOISON | 有名 | 1 | 0 |
| N06 | 557 | 727 | 未读槽 | 空指针 | 表外 | 0 | 0 |
| N07 | 558 | 728 | 未读槽 | 空指针 | 表外 | 0 | 0 |
| N08 | 559 | 729 | names_512[0] | -ERESTARTSYS | 有名 | 1 | 0 |
| N09 | 560 | 730 | names_512[7] | ENOPARAM | 有名 | 1 | 0 |
| N10 | 561 | 731 | names_512[8] | 空指针 | 表内空槽 | 1 | 0 |
| N11 | 562 | 732 | names_512[9] | EBADHANDLE | 有名 | 1 | 0 |
| N12 | 563 | 733 | names_512[18] | -ERECALLCONFLICT | 有名 | 1 | 0 |
| N13 | 564 | 734 | 未读槽 | 空指针 | 表外 | 0 | 0 |

| 表 | 主件实长 | 证据摘录行 |
| --- | --- | --- |
| names_0 | 134 | 740 |
| names_512 | 19 | 740 |

| 组 | 查询 | 有名 | 空 | 读低表 | 读高表 | 未读槽 | 表内空 | 表外空 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 6 | 13 | 7 | 6 | 5 | 5 | 3 | 3 | 3 |

七例、十三次及两表长度差异均为 0。第 185 批两份图的原字段取数和延期件其余两项出处补正见[延期件](deferred-findings.yaml)。

## 从冻结主件和两图回读

| 文件 | Blob | SHA-256 短12 | 节点段 | 边段 | 节点 | 边 |
| --- | --- | --- | --- | --- | --- | --- |
| [facts-and-boundaries.yaml](facts-and-boundaries.yaml) | `95bca40476ce` | `40a24d91e108` | L3819–3863 | L3865–4267 | 15 | 22 |
| [kernel-bitmap-complement-paths.dot](kernel-bitmap-complement-paths.dot) | `5f213f138ff8` | `9b5ad1578eea` | L348–362 | L363–384 | 15 | 22 |

两边逐 ID 复读 45 个节点顶层字段和 178 个边顶层字段。扩展字段递归比较，证据键按列表顺序核对。缺少、多出、重复、悬空、证据键未解回和字段差异均为 0。Graphviz 为 NOT_RUN。

| 案 | 主件行 | 事实件行 | 读/写 | 有效/整字/余位 | 目标末态字 0 至 3 | A/B 差异 |
| --- | --- | --- | --- | --- | --- | --- |
| B01 | 669 | L778–1010 | 0/0 | 0/0/0 | `1111111111111111` `2222222222222222` `3333333333333333` `4444444444444444` | 0 |
| B02 | 670 | L1011–1377 | 1/1 | 1/64/63 | `7ffffffffffffffe` `2222222222222222` `3333333333333333` `4444444444444444` | 0 |
| B03 | 671 | L1378–1675 | 1/1 | 63/64/1 | `7ffffffffffffffe` `2222222222222222` `3333333333333333` `4444444444444444` | 0 |
| B04 | 672 | L1676–1988 | 1/1 | 63/64/1 | `7ffffffffffffffe` `2222222222222222` `3333333333333333` `4444444444444444` | 0 |
| B05 | 673 | L1989–2264 | 1/1 | 64/64/0 | `7ffffffffffffffe` `2222222222222222` `3333333333333333` `4444444444444444` | 0 |
| B06 | 674 | L2265–2674 | 2/2 | 65/128/63 | `7ffffffffffffffe` `fedcba9876543210` `3333333333333333` `4444444444444444` | 0 |
| B07 | 675 | L2675–3119 | 3/3 | 129/192/63 | `7ffffffffffffffe` `fedcba9876543210` `5555555555555555` `7ffffffffffffffe` | 0 |
| B08 | 676 | L3120–3707 | 4/4 | 256/256/0 | `fbffffffffffffff` `7ffffffffffffffe` `fffffffffffffffe` `7fffffffffffffff` | 0 |

| 案例 | 直接 | 辅助 | 循环 | 读 | 写 | 有效 | 整字 | 余位 | 另计清位 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 8 | 3 | 5 | 10 | 13 | 13 | 641 | 832 | 191 | 1 |

| B08 状态 | 主件行 | 集合大小 | 字 0 至 3 | 0 | 57 | 58 | 64 | 127 | 128 | 129 | 254 | 255 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| entry | 709 | 5 | `0400000000000000` `8000000000000001` `0000000000000001` `8000000000000000` | 0 | 0 | 1 | 1 | 1 | 1 | 0 | 0 | 1 |
| after_complement | 710 | 251 | `fbffffffffffffff` `7ffffffffffffffe` `fffffffffffffffe` `7fffffffffffffff` | 1 | 1 | 0 | 0 | 0 | 0 | 1 | 1 | 0 |
| after_clear_zero | 711 | 250 | `fbfffffffffffffe` `7ffffffffffffffe` `fffffffffffffffe` `7fffffffffffffff` | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 1 | 0 |

## 双图原字段摘录

### facts-and-boundaries.yaml

- `b06.tail`，L4047–4095

```json
{
  "id": "b06.tail",
  "source": "helper.assign",
  "target": "bitmap.tail",
  "kind": "model",
  "condition": "B06 的第 1 字被整字赋值",
  "value_expr": "有效位 64，紧邻余位 65，余位至 127，字 2 首个未写",
  "evidence_keys": [
    "E06",
    "I186.cases"
  ],
  "witnesses": {
    "64": {
      "word": 1,
      "bit_in_word": 0,
      "role": "logical",
      "source_at_entry": 1,
      "destination_at_entry": 0,
      "destination_after": 0
    },
    "65": {
      "word": 1,
      "bit_in_word": 1,
      "role": "tail",
      "source_at_entry": 1,
      "destination_at_entry": 1,
      "destination_after": 0
    },
    "127": {
      "word": 1,
      "bit_in_word": 63,
      "role": "tail",
      "source_at_entry": 0,
      "destination_at_entry": 0,
      "destination_after": 1
    },
    "128": {
      "word": 2,
      "bit_in_word": 0,
      "role": "first_unwritten",
      "source_at_entry": 0,
      "destination_at_entry": 1,
      "destination_after": 1
    }
  },
  "destination_after": [
    "7ffffffffffffffe",
    "fedcba9876543210",
    "3333333333333333",
    "4444444444444444"
  ],
  "assignment": {
    "k": 1,
    "source_index": 1,
    "source_old": "0123456789abcdef",
    "complement": "fedcba9876543210",
    "destination_index": 1
  }
}
```

- `b08.complement`，L4192–4224

```json
{
  "id": "b08.complement",
  "source": "bitmap.exit",
  "target": "charset.complement",
  "kind": "model",
  "condition": "B08 先完成整字求补",
  "value_expr": "4 个字原地读取和赋值，位 0 此时为 1",
  "evidence_keys": [
    "E06",
    "E08",
    "I186.B08"
  ],
  "counters": {
    "source_word_reads": 4,
    "destination_word_assignments": 4,
    "logical_bits": 256,
    "written_word_bits": 256,
    "written_tail_bits": 0
  },
  "state": {
    "words": [
      "fbffffffffffffff",
      "7ffffffffffffffe",
      "fffffffffffffffe",
      "7fffffffffffffff"
    ],
    "cardinality": 251,
    "membership": {
      "0": true,
      "57": true,
      "58": false,
      "64": false,
      "127": false,
      "128": false,
      "129": true,
      "254": true,
      "255": false
    }
  }
}
```

- `b08.clear`，L4225–4259

```json
{
  "id": "b08.clear",
  "source": "charset.complement",
  "target": "charset.clear",
  "kind": "model",
  "condition": "B08 发出清零号位请求",
  "value_expr": "普通值按题设只清位 0，请求次数 1",
  "evidence_keys": [
    "E08",
    "I186.B08"
  ],
  "clear": {
    "line": 3482,
    "request_count": 1,
    "modeled_bit": 0,
    "modeled_effect": "只清集合位 0",
    "bit_before": 1,
    "bit_after": 0,
    "counted_in_complement_aggregate": false,
    "machine_state": "NOT_RUN"
  },
  "state": {
    "words": [
      "fbfffffffffffffe",
      "7ffffffffffffffe",
      "fffffffffffffffe",
      "7fffffffffffffff"
    ],
    "cardinality": 250,
    "membership": {
      "0": false,
      "57": true,
      "58": false,
      "64": false,
      "127": false,
      "128": false,
      "129": true,
      "254": true,
      "255": false
    }
  }
}
```

### kernel-bitmap-complement-paths.dot

- `b06.tail`，L378

```json
{
  "id": "b06.tail",
  "source": "helper.assign",
  "target": "bitmap.tail",
  "kind": "model",
  "condition": "B06 的第 1 字被整字赋值",
  "value_expr": "有效位 64，紧邻余位 65，余位至 127，字 2 首个未写",
  "evidence_keys": [
    "E06",
    "I186.cases"
  ],
  "witnesses": {
    "64": {
      "word": 1,
      "bit_in_word": 0,
      "role": "logical",
      "source_at_entry": 1,
      "destination_at_entry": 0,
      "destination_after": 0
    },
    "65": {
      "word": 1,
      "bit_in_word": 1,
      "role": "tail",
      "source_at_entry": 1,
      "destination_at_entry": 1,
      "destination_after": 0
    },
    "127": {
      "word": 1,
      "bit_in_word": 63,
      "role": "tail",
      "source_at_entry": 0,
      "destination_at_entry": 0,
      "destination_after": 1
    },
    "128": {
      "word": 2,
      "bit_in_word": 0,
      "role": "first_unwritten",
      "source_at_entry": 0,
      "destination_at_entry": 1,
      "destination_after": 1
    }
  },
  "destination_after": [
    "7ffffffffffffffe",
    "fedcba9876543210",
    "3333333333333333",
    "4444444444444444"
  ],
  "assignment": {
    "k": 1,
    "source_index": 1,
    "source_old": "0123456789abcdef",
    "complement": "fedcba9876543210",
    "destination_index": 1
  }
}
```

- `b08.complement`，L382

```json
{
  "id": "b08.complement",
  "source": "bitmap.exit",
  "target": "charset.complement",
  "kind": "model",
  "condition": "B08 先完成整字求补",
  "value_expr": "4 个字原地读取和赋值，位 0 此时为 1",
  "evidence_keys": [
    "E06",
    "E08",
    "I186.B08"
  ],
  "counters": {
    "source_word_reads": 4,
    "destination_word_assignments": 4,
    "logical_bits": 256,
    "written_word_bits": 256,
    "written_tail_bits": 0
  },
  "state": {
    "words": [
      "fbffffffffffffff",
      "7ffffffffffffffe",
      "fffffffffffffffe",
      "7fffffffffffffff"
    ],
    "cardinality": 251,
    "membership": {
      "0": true,
      "57": true,
      "58": false,
      "64": false,
      "127": false,
      "128": false,
      "129": true,
      "254": true,
      "255": false
    }
  }
}
```

- `b08.clear`，L383

```json
{
  "id": "b08.clear",
  "source": "charset.complement",
  "target": "charset.clear",
  "kind": "model",
  "condition": "B08 发出清零号位请求",
  "value_expr": "普通值按题设只清位 0，请求次数 1",
  "evidence_keys": [
    "E08",
    "I186.B08"
  ],
  "clear": {
    "line": 3482,
    "request_count": 1,
    "modeled_bit": 0,
    "modeled_effect": "只清集合位 0",
    "bit_before": 1,
    "bit_after": 0,
    "counted_in_complement_aggregate": false,
    "machine_state": "NOT_RUN"
  },
  "state": {
    "words": [
      "fbfffffffffffffe",
      "7ffffffffffffffe",
      "fffffffffffffffe",
      "7fffffffffffffff"
    ],
    "cardinality": 250,
    "membership": {
      "0": false,
      "57": true,
      "58": false,
      "64": false,
      "127": false,
      "128": false,
      "129": true,
      "254": true,
      "255": false
    }
  }
}
```

## 八个正式源码窗口

引文按 time 固定提交读取。源码句支持局部条件和赋值。题给对象、位宽及清位效果的普通值演算见前段。定义范围、位置、原始字节及原行尾随窗列明。配置、历史文件、包装声明、导出行和注释另作普通定位。

### E01　编译器已知性与两个数值门的短路

[VERIFIED mykernel/include/linux/kernel/asm-generic/bitsperlong.h::small_const_nbits]

```c
	#define small_const_nbits(nbits) \
		(__builtin_constant_p(nbits) && (nbits) <= BITS_PER_LONG && (nbits) > 0)
```

固定 Blob `56f71a53ad49`，定义 L30–31，引文 L30–31，字节/TAB/LF 111/3/2，SHA-256 短12 `d77ad174e5d4`。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/bitsperlong.h#L30)

### E02　单字求补或转交辅助函数

[VERIFIED mykernel/include/linux/lib/bitmap.h::bitmap_complement]

```c
		if (small_const_nbits(nbits))
			*dst = ~(*src);
		else
			__bitmap_complement(dst, src, nbits);
```

固定 Blob `1a6df8f6c9e4`，定义 L352–359，引文 L355–358，字节/TAB/LF 99/10/4，SHA-256 短12 `38bf18e0f94d`。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/lib/bitmap.h#L355)

### E03　sizeof 与每字节位数相乘

[VERIFIED mykernel/include/linux/kernel/bitops.h::BITS_PER_TYPE]

```c
	#define BITS_PER_TYPE(type)	(sizeof(type) * BITS_PER_BYTE)
```

固定 Blob `4b867c99cee0`，定义 L15，引文 L15，字节/TAB/LF 60/2/1，SHA-256 短12 `2c55df368090`。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/bitops.h#L15)

### E04　以 long 的位宽向上取整

[VERIFIED mykernel/include/linux/kernel/bitops.h::BITS_TO_LONGS]

```c
	#define BITS_TO_LONGS(nr)	__KERNEL_DIV_ROUND_UP(nr, BITS_PER_TYPE(long))
```

固定 Blob `4b867c99cee0`，定义 L16，引文 L16，字节/TAB/LF 74/2/1，SHA-256 短12 `a4afd05ab5f7`。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/bitops.h#L16)

### E05　先加分母减一、再整除

[VERIFIED mykernel/include/uapi/linux/const.h::__KERNEL_DIV_ROUND_UP]

```c
	#define __KERNEL_DIV_ROUND_UP(n, d)		(((n) + (d) - 1) / (d))
```

固定 Blob `d8bcaf7e3151`，定义 L33，引文 L33，字节/TAB/LF 62/3/1，SHA-256 短12 `de58e4de98ce`。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/linux/const.h#L33)

### E06　求字数、按升序逐字读源和赋值

[VERIFIED mykernel/lib/bitmap.c::__bitmap_complement]

```c
	unsigned int k, lim = BITS_TO_LONGS(bits);
	for (k = 0; k < lim; ++k)
		dst[k] = ~src[k];
```

固定 Blob `c702f5858fa5`，定义 L83–88，引文 L85–87，字节/TAB/LF 91/4/3，SHA-256 短12 `d4d16edfb53c`。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/bitmap.c#L85)

### E07　按位数向上取整建立 unsigned long 数组

[VERIFIED mykernel/include/linux/kernel/types.h::DECLARE_BITMAP]

```c
	#	define DECLARE_BITMAP(name,bits) \
					unsigned long name[BITS_TO_LONGS(bits)]
```

固定 Blob `ef531baa8317`，定义 L26–27，引文 L26–27，字节/TAB/LF 83/7/2，SHA-256 短12 `8c692fe9a887`。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/types.h#L26)

### E08　否定集合先求补再发出清零号位请求

[VERIFIED mykernel/lib/printf/vsprintf.c::vsscanf]

```c
			if (negate) {
				bitmap_complement(set, set, 256);
				/* exclude null '\0' byte */
				__clear_bit(0, set);
```

固定 Blob `7a3786ed49c0`，定义 L3322–3592，引文 L3479–3482，字节/TAB/LF 113/15/4，SHA-256 短12 `58ed6e661476`。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L3479)

## 证据边界

E01 的常量性由题给，E03–E07 的整数宽度和进位计算受题设约束，E08 正式窗限定实际源码写出的调用次序。普通配置线索由 F、A 给出。实测活动宏、翻译、编译器、真实位操作和项目结果均记作 NOT_RUN。
