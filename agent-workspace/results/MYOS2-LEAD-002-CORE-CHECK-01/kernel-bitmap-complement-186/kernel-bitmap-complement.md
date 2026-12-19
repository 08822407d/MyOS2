---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-BITMAP-COMPLEMENT-186
record_type: maintainer_report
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
- agent-workspace/lead/MYOS2-LEAD-002/228-kernel-scanf-nonnumeric-conversion-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-SCANF-NONNUMERIC-CONVERSION-163-review.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-scanf-nonnumeric-conversion-163/kernel-scanf-nonnumeric-conversion.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-scanf-nonnumeric-conversion-163/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/facts-and-boundaries.yaml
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
  I163:
    path: agent-workspace/lead/MYOS2-LEAD-002/228-kernel-scanf-nonnumeric-conversion-contract.md
    commit_short12: ac29315d3aa9
    blob_short12: 6ee9d58b1407
    sha256_short12: 61078cc4486a
    bytes: 22780
    physical_lines: 182
    use_lines:
    - - 26
      - 26
    - - 68
      - 73
    - - 85
      - 89
    use: 核早先的扫描集合题范围和四个 64 位字的题给前提。
    original_identity:
      task_id:
        line: 2
        value: MYOS2-LEAD-002-CORE-CHECK-01
      track_id:
        line: 3
        value: MYOS2-LEAD-002
      record_type:
        line: 24
        value: bounded_execution_contract
      followup_id:
        line: 26
        value: CORE-KERNEL-SCANF-NONNUMERIC-CONVERSION-163
  A163:
    path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-SCANF-NONNUMERIC-CONVERSION-163-review.md
    commit_short12: ac29315d3aa9
    blob_short12: 5910bfd6a9d6
    sha256_short12: 33ef068cae7b
    bytes: 14167
    physical_lines: 116
    use_lines:
    - - 25
      - 31
    - - 65
      - 85
    - - 102
      - 102
    use: 核早先裁定的身份、证据界限和集合前提。
    original_identity:
      task_id:
        line: 2
        value: MYOS2-LEAD-002-CORE-CHECK-01
      track_id:
        line: 3
        value: MYOS2-LEAD-002
      record_type:
        line: 24
        value: independent_mainline_review
      reviewed_followup_id:
        line: 25
        value: CORE-KERNEL-SCANF-NONNUMERIC-CONVERSION-163
  B163:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-scanf-nonnumeric-conversion-163/kernel-scanf-nonnumeric-conversion.md
    commit_short12: 3e453ef865ee
    blob_short12: 633727e30181
    sha256_short12: d593b24fb7e8
    bytes: 3422
    physical_lines: 34
    use_lines:
    - - 1
      - 3
    - - 13
      - 15
    use: 按旧案题名定位范围及原先未展开的位图数学前提。
    original_identity:
      line: 1
      value: '# 163 内核vsscanf非数值转换'
  E163:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-scanf-nonnumeric-conversion-163/evidence.md
    commit_short12: 3e453ef865ee
    blob_short12: 4816a9dbcbda
    sha256_short12: 0b82e46c5a74
    bytes: 21728
    physical_lines: 581
    use_lines:
    - - 1
      - 3
    - - 312
      - 331
    - - 485
      - 511
    - - 581
      - 581
    use: 回读既有否定集合调用、声明宏和数学叶子边界。
    original_identity:
      line: 1
      value: '# 163新正式证据'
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
    consumes: 八案、旧出处、三态和汇总
    use_lines:
    - - 648
      - 673
    - - 674
      - 776
    - - 777
      - 3707
    - - 3708
      - 3718
    use: 按案例键从事实件实取表格、末字见证及 163 索引。
status: final
open_questions:
- CORE-KERNEL-ERRNO-NAME-LOOKUP-185::R185-01 已补正三处，待独立判闭。
- 真实活动翻译、常量传播、编译及链接、调用和位操作实现及运转结果待证。
- 继承的 27 项技术待证沿用历史范围与重开条件。
---

# 内核位图求补与末字余位

八案共读取并赋值 13 个 64 位字。赋值覆盖 641 个有效位以及 191 个末字余位。单字路径处理 B02、B03、B05，辅助路径处理其余五案，其中 B01 零次进入循环。已发表第 185 批的三条出处关系已补正，R185-01 待独立验收。 [256 合同](https://github.com/08822407d/MyOS2/blob/8a9405be31cf/agent-workspace/lead/MYOS2-LEAD-002/256-kernel-bitmap-complement-contract.md#L237)

## R185-01 的三处出处

| 记录 | 185 消费点 | 185 取数点 | 恢复内容 |
| --- | --- | --- | --- |
| R185-01.1 | [消费原件](https://github.com/08822407d/MyOS2/blob/3e453ef865ee/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/evidence.md#L704) | [输入原件](https://github.com/08822407d/MyOS2/blob/3e453ef865ee/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/kernel-errno-name-lookup.md#L508) | 证据件取主表七案末色与累计写／去重、两张表长度、13 次查询和由查询逐行合计的类别。 |
| R185-01.2 | [消费原件](https://github.com/08822407d/MyOS2/blob/3e453ef865ee/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/deferred-findings.yaml#L656) | [输入原件](https://github.com/08822407d/MyOS2/blob/3e453ef865ee/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/kernel-errno-name-lookup.md#L508) | 延期件第一次自检取七案末色，第二次取 T07 三笔、累计／去重／末写事件和两位置写入序列。 |
| R185-01.3 | [消费原件](https://github.com/08822407d/MyOS2/blob/3e453ef865ee/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/deferred-findings.yaml#L659) | [输入原件](https://github.com/08822407d/MyOS2/blob/3e453ef865ee/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/evidence.md#L704) | 延期件第一次取七例复核摘录，第二次取两图的版本与各自物理行和两段边字段摘录。 |

第一项的原位记录收入证据件，后两项收入延期件。旧件的独立判闭条件及第 185 批对 R184-01/02 的历史结论见采纳原件。 [证据件](evidence.md) [延期件](deferred-findings.yaml) [185 裁定与判闭条件](https://github.com/08822407d/MyOS2/blob/8a9405be31cf/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ERRNO-NAME-LOOKUP-185-review.md#L208)

## 八案的目标数组和读写

C 包装接收 unsigned int 位数。K 是合同赋给宏表达式处的常量性判断结果。K 为零时跳过两个数值比较。K 非零时先比上界，只有上界为真才比正数。单字路径读取字 0 并把 64 位求补赋给字 0。辅助路径内，sizeof(long) 为 size_t 的 8，乘每字节 8 位得 size_t 的 64。unsigned int 的 bits 转为 size_t 后加 64、减 1、整除 64，商精确收为 unsigned int 的 lim。k 从 0 递增，最后一次比较为假。在分离对象案例中源数组保持入口四值。原地案例的同一对象按下标就地更新，前一次写入的下标与后一次读取的位置不同。 [三道门](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/bitsperlong.h#L30) [字长宏](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/bitops.h#L15) [整数上取整](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/linux/const.h#L33) [辅助定义](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/bitmap.c#L83)

每案的源读及目标赋值按固定源码的整字读写记账。各对象的前后观察单元分别保持题给初值，读写次数都为 0。函数返回类型为 void，每案的可观察结果是各自数组的末态。直接路径 lim 和 k 未求值，辅助零次循环仅有 k=0 时第一次比较为假。下表的读写次序按读次数／写次数，有效位列按有效位／整字内位／余位排布。

| 案 | nbits | K | 对象 | <=64 | >0 | 路径 | lim | 读/写 | 写字下标 | 有效/整字/余位 | 目标末态字 0 至 3 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| B01 | 0 | 1 | 分离 | 真 | 假 | helper | 0 | 0/0 | 空 | 0/0/0 | `1111111111111111` `2222222222222222` `3333333333333333` `4444444444444444` |
| B02 | 1 | 1 | 分离 | 真 | 真 | direct | 未求值 | 1/1 | 0 | 1/64/63 | `7ffffffffffffffe` `2222222222222222` `3333333333333333` `4444444444444444` |
| B03 | 63 | 1 | 分离 | 真 | 真 | direct | 未求值 | 1/1 | 0 | 63/64/1 | `7ffffffffffffffe` `2222222222222222` `3333333333333333` `4444444444444444` |
| B04 | 63 | 0 | 分离 | 未求值 | 未求值 | helper | 1 | 1/1 | 0 | 63/64/1 | `7ffffffffffffffe` `2222222222222222` `3333333333333333` `4444444444444444` |
| B05 | 64 | 1 | 分离 | 真 | 真 | direct | 未求值 | 1/1 | 0 | 64/64/0 | `7ffffffffffffffe` `2222222222222222` `3333333333333333` `4444444444444444` |
| B06 | 65 | 1 | 分离 | 假 | 未求值 | helper | 2 | 2/2 | 0,1 | 65/128/63 | `7ffffffffffffffe` `fedcba9876543210` `3333333333333333` `4444444444444444` |
| B07 | 129 | 0 | 原地 | 未求值 | 未求值 | helper | 3 | 3/3 | 0,1,2 | 129/192/63 | `7ffffffffffffffe` `fedcba9876543210` `5555555555555555` `7ffffffffffffffe` |
| B08 | 256 | 1 | 原地 | 假 | 未求值 | helper | 4 | 4/4 | 0,1,2,3 | 256/256/0 | `fbffffffffffffff` `7ffffffffffffffe` `fffffffffffffffe` `7fffffffffffffff` |

## 八案汇总

| 范围 | 案例 | 直接 | 辅助 | 循环体 | 读字 | 赋值 | 有效位 | 整字内位 | 余位 | 另计清位 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| B01–B08 | 8 | 3 | 5 | 10 | 13 | 13 | 641 | 832 | 191 | 1 |

## 末字余位和原地写入

B02 只覆盖逻辑位 0，字 0 的另外 63 个位置同样取反。B03 和 B04 均读取并赋值字 0，字 0 的源最高位为 1，赋值后为 0。B03 经 K、上界、正数三门走直接路径，B04 仅求值 K 并经限长为 1 的辅助循环得到同一末态。B05 的 64 位恰满一个字，两个数值比较都为真，余位为 0。末字掩码例位于 H L237–239 的注释。两条活动源赋值 H L355–358、B L85–87 都写整字。 [掩码注释](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/lib/bitmap.h#L237) [直接赋值](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/lib/bitmap.h#L355) [辅助赋值](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/bitmap.c#L85)

B06 首个未写字为字 2，目标入口和目标末态分别为 `3333333333333333` 与 `3333333333333333`。

B07 首个未写字为字 3，目标入口和目标末态分别为 `7ffffffffffffffe` 与 `7ffffffffffffffe`。

| 案 | 位号 | 字 | 字内位 | 位置类别 | 源入口 | 目标入口 | 目标末位 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| B06 | 64 | 1 | 0 | logical | 1 | 0 | 0 |
| B06 | 65 | 1 | 1 | tail | 1 | 1 | 0 |
| B06 | 127 | 1 | 63 | tail | 0 | 0 | 1 |
| B06 | 128 | 2 | 0 | first_unwritten | 0 | 1 | 1 |
| B07 | 128 | 2 | 0 | logical | 0 | 0 | 1 |
| B07 | 129 | 2 | 1 | tail | 1 | 1 | 0 |
| B07 | 191 | 2 | 63 | tail | 1 | 1 | 0 |
| B07 | 192 | 3 | 0 | first_unwritten | 0 | 0 | 0 |

## B08 字符集合三态

给定入口的集合恰含 58、64、127、128、255。DECLARE_BITMAP 展开为 4 个 unsigned long，集合构造起点是清零数组。按题设在 C L3479–3482，256 超过 64，包装转入辅助且将四字原地求补。之后调用者另行提出一次清零号位请求。清位后普通值按题设只移除这个位。后续按字节取集合位的位置可见于 C L3485–3492。本批取值只到三个给定时点。 [数组声明](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/types.h#L26) [调用处](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L3479) [相邻取位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L3485)

| 阶段 | 集合大小 | 四字 | 0 | 57 | 58 | 64 | 127 | 128 | 129 | 254 | 255 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| entry | 5 | `0400000000000000` `8000000000000001` `0000000000000001` `8000000000000000` | 0 | 0 | 1 | 1 | 1 | 1 | 0 | 0 | 1 |
| after_complement | 251 | `fbffffffffffffff` `7ffffffffffffffe` `fffffffffffffffe` `7fffffffffffffff` | 1 | 1 | 0 | 0 | 0 | 0 | 1 | 1 | 0 |
| after_clear_zero | 250 | `fbfffffffffffffe` `7ffffffffffffffe` `fffffffffffffffe` `7fffffffffffffff` | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 1 | 0 |

## 可消费结论的范围

A 路按源码顺序逐字处理，B 路从逻辑位域产生实际涵盖的字集合，逐位决定结果。B 路对被写字用源位补值，对其余字用目标初值。事实件保存原四字、别名、每次访问、两路定量细节及观察单元。八案的整字数和余位合计只计求补。CMake 文本提供目标宏与 DEBUG/RELEASE 候选。体系结构头提供位操作映射及候选实现，取法由固定头的编译分支约束。要确认真实活性仍需活动头、工具链、链接和机器证据。 [固定配置](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L16) [候选声明](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/insns/bitops_arch.h#L63) [候选定义](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/insns/bitops_arch.h#L313)

固定 `ac29315d3aa9` 的主线 791 份 Markdown 与固定 `3e453ef865ee` 的执行工单 569 份 Markdown，以四个完整标识符检索。I163、A163、E163 命中处按原范围保留。163 对字符集合采用四个 64 位字的数学前提，本批另核整字写入、末字余位及调用边界。完整本地 P9、Graphviz 和项目运行仍为 NOT_RUN。 [163 合同](https://github.com/08822407d/MyOS2/blob/ac29315d3aa9/agent-workspace/lead/MYOS2-LEAD-002/228-kernel-scanf-nonnumeric-conversion-contract.md#L85) [163 结果](https://github.com/08822407d/MyOS2/blob/3e453ef865ee/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-scanf-nonnumeric-conversion-163/kernel-scanf-nonnumeric-conversion.md#L13) [163 证据](https://github.com/08822407d/MyOS2/blob/3e453ef865ee/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-scanf-nonnumeric-conversion-163/evidence.md#L312)
