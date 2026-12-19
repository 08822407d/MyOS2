---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-ERRNO-NAME-LOOKUP-185
record_type: fixed_windows_and_final_artifact_readback
evidence_class: 正式发表的固定文本、题给普通值、作者独立复算及实际成品复读
produced_by: gpt-6.2-sol
model_per_owner: gpt-6.2-sol / max
authored_by: MYOS2-LEAD-002-CODEX-EXEC-45
author_task_id: 01a26972-8eed-7430-8f08-1902a363ba85
client_model: gpt-6.2-sol
client_reasoning_effort: max
backend_attestation: UNATTESTED
publication_assignment: MYOS2-A-X14
publication_status_at_freeze: PENDING
mainline_acceptance: PENDING
date: '2026-12-12'
date_timezone: Asia/Shanghai
base_snapshot: time（分支名）
source_pin_short12: a039d9803ade
phase: 2
status: final
open_questions:
- R184-01、R184-02 已作作者候选补正，分别待独审。
- 活动翻译单元、实际配置、工具链和 ABI 待证。
- 实际进入格式化消费点的条件、错误码来源及真实输出待证。
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/255-kernel-errno-name-lookup-contract.md
- mykernel/lib/errname.c
- mykernel/include/linux/lib/errno.h
- mykernel/include/linux/lib/errname.h
- mykernel/include/uapi/linux/errno.h
- mykernel/include/uapi/asm-generic/errno.h
- mykernel/include/uapi/asm-generic/errno-base.h
- mykernel/include/linux/kernel/math.h
- mykernel/include/linux/kernel/kernel.h
- mykernel/include/linux/compiler/compiler.h
- mykernel/include/linux/compiler/compiler_types.h
- mykernel/include/linux/debug/build_bug.h
- mykernel/include/linux/kernel/stddef.h
- mykernel/lib/printf/vsprintf.c
- mykernel/scripts/options_flags.cmake
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-return-signal-09/stdio-08-disposition.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-return-signal-09/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-printf-string-pointer-93/printf-string-pointer.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-11-16-string93-reviewed-printk94-ready.md
- agent-workspace/lead/MYOS2-LEAD-002/254-kernel-tty-positioned-output-contract.md
- mykernel/drivers/char/myos_tty.c
- mykernel/klib/font.c
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/kernel-tty-positioned-output.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/kernel-tty-positioned-output-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/evidence.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-TTY-POSITIONED-OUTPUT-184-review.md
input_identities:
  I185:
    path: agent-workspace/lead/MYOS2-LEAD-002/255-kernel-errno-name-lookup-contract.md
    commit_short12: ac29315d3aa9
    blob_short12: a41aa07ad79f
    physical_lines:
    - - 4
      - 4
    - - 239
      - 342
    use: 实际发令后重取原题、八窗、补正与验收条件
    original_identity:
      task_id:
        physical_line: 2
        value: MYOS2-LEAD-002-CORE-CHECK-01
      track_id:
        physical_line: 3
        value: MYOS2-LEAD-002
      followup_id:
        physical_line: 4
        value: CORE-KERNEL-ERRNO-NAME-LOOKUP-185
      record_type:
        physical_line: 5
        value: bounded_source_model_successor_contract
      authored_by:
        physical_line: 8
        value: MYOS2-LEAD-002-CODEX-DESIGN-185
  N:
    path: mykernel/lib/errname.c
    commit_short12: a039d9803ade
    blob_short12: 8734a99a6dfa
    physical_lines:
    - - 1
      - 227
    use: 两处 E 宏、指定初始化、查表、空槽与符号视图。
  I:
    path: mykernel/include/linux/lib/errno.h
    commit_short12: a039d9803ade
    blob_short12: e58cab61b391
    physical_lines:
    - - 1
      - 35
    use: 头链、高表数字、531 定义。
  H:
    path: mykernel/include/linux/lib/errname.h
    commit_short12: a039d9803ade
    blob_short12: 559b4590d950
    physical_lines:
    - - 1
      - 9
    use: 公共函数类型。
  U:
    path: mykernel/include/uapi/linux/errno.h
    commit_short12: a039d9803ade
    blob_short12: 73481623d27e
    physical_lines:
    - - 1
      - 1
    use: 通用编号头的实际转接。
  G:
    path: mykernel/include/uapi/asm-generic/errno.h
    commit_short12: a039d9803ade
    blob_short12: 300dd57bc24b
    physical_lines:
    - - 1
      - 123
    use: 普通编号、同值别名、低表最大候选。
  B:
    path: mykernel/include/uapi/asm-generic/errno-base.h
    commit_short12: a039d9803ade
    blob_short12: 8705e60aee51
    physical_lines:
    - - 1
      - 42
    use: 零和基础 errno 定义。
  AM:
    path: mykernel/include/linux/kernel/math.h
    commit_short12: a039d9803ade
    blob_short12: a83a89133d87
    physical_lines:
    - - 119
      - 140
    use: int 有限输入的 abs 选择及求值。
  SZ:
    path: mykernel/include/linux/kernel/kernel.h
    commit_short12: a039d9803ade
    blob_short12: 427f61c87a95
    physical_lines:
    - - 54
      - 58
    use: 数组元素数。
  CC:
    path: mykernel/include/linux/compiler/compiler.h
    commit_short12: a039d9803ade
    blob_short12: 776d8cf51de2
    physical_lines:
    - - 231
      - 231
    use: 数组类型约束。
  CT:
    path: mykernel/include/linux/compiler/compiler_types.h
    commit_short12: a039d9803ade
    blob_short12: 77c23bdeda76
    physical_lines:
    - - 338
      - 338
    use: 固定类型比较候选。
  BB:
    path: mykernel/include/linux/debug/build_bug.h
    commit_short12: a039d9803ade
    blob_short12: 869abe227472
    physical_lines:
    - - 5
      - 18
    use: 编译期常量式候选及题设约束。
  Z:
    path: mykernel/include/linux/kernel/stddef.h
    commit_short12: a039d9803ade
    blob_short12: 73e39f650fb0
    physical_lines:
    - - 5
      - 9
    use: 空指针宏的固定定义。
  FMT:
    path: mykernel/lib/printf/vsprintf.c
    commit_short12: a039d9803ade
    blob_short12: 7a3786ed49c0
    physical_lines:
    - - 565
      - 582
    - - 2305
      - 2309
    - - 2377
      - 2382
    - - 2390
      - 2393
    use: 唯一邻接消费体和带行注释的调用点。
  FLAGS:
    path: mykernel/scripts/options_flags.cmake
    commit_short12: a039d9803ade
    blob_short12: 6019436417ad
    physical_lines:
    - - 1
      - 51
    - - 57
      - 75
    use: 固定选项候选与历史时间分支金丝雀。
  H09:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-return-signal-09/stdio-08-disposition.md
    commit_short12: 2c5f2b3a0c4c
    blob_short12: cdad1c19535b
    physical_lines:
    - - 4
      - 4
    - - 396
      - 402
    use: 09 的重启码名字行，仅取历史范围。
    original_identity:
      task_id:
        physical_line: 2
        value: MYOS2-LEAD-002-CORE-CHECK-01
      followup_id:
        physical_line: 4
        value: CORE-USER-RETURN-SIGNAL-09
      record_type:
        physical_line: 5
        value: stdio08_disposition
  E09hist:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-return-signal-09/evidence.md
    commit_short12: 2c5f2b3a0c4c
    blob_short12: aa50171e6ceb
    physical_lines:
    - - 4
      - 4
    - - 85
      - 88
    use: 09 的文件定位。
    original_identity:
      task_id:
        physical_line: 2
        value: MYOS2-LEAD-002-CORE-CHECK-01
      followup_id:
        physical_line: 4
        value: CORE-USER-RETURN-SIGNAL-09
      record_type:
        physical_line: 5
        value: user_return_signal_evidence
  H93:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-printf-string-pointer-93/printf-string-pointer.md
    commit_short12: 2c5f2b3a0c4c
    blob_short12: 05f97a55a0c0
    physical_lines:
    - - 4
      - 4
    - - 90
      - 96
    use: 93 的格式分派注释边界。
    original_identity:
      task_id:
        physical_line: 2
        value: MYOS2-LEAD-002-CORE-CHECK-01
      track_id:
        physical_line: 3
        value: MYOS2-LEAD-002
      followup_id:
        physical_line: 4
        value: CORE-USER-PRINTF-STRING-POINTER-93
      record_type:
        physical_line: 5
        value: bounded_printf_string_padding_character_pointer_static_report
  C93:
    path: agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-11-16-string93-reviewed-printk94-ready.md
    commit_short12: bb6bf400ba90
    blob_short12: f8c5457244f4
    physical_lines:
    - - 2
      - 4
    - - 62
      - 67
    use: 93 周边阅读范围，按其实际 record_type 识别。
    original_identity:
      task_id:
        physical_line: 2
        value: MYOS2-LEAD-002
      track_id:
        physical_line: 3
        value: MYOS2-LEAD-002
      record_type:
        physical_line: 4
        value: review93_and_printk94_publication_checkpoint
  I184:
    path: agent-workspace/lead/MYOS2-LEAD-002/254-kernel-tty-positioned-output-contract.md
    commit_short12: bb6bf400ba90
    blob_short12: aa836c756007
    physical_lines:
    - - 4
      - 4
    - - 204
      - 214
    - - 232
      - 250
    - - 252
      - 273
    - - 292
      - 319
    use: 原发任务、T01–T07 题给值、模型及当轮旧暂停。
    original_identity:
      task_id:
        physical_line: 2
        value: MYOS2-LEAD-002-CORE-CHECK-01
      track_id:
        physical_line: 3
        value: MYOS2-LEAD-002
      followup_id:
        physical_line: 4
        value: CORE-KERNEL-TTY-POSITIONED-OUTPUT-184
      record_type:
        physical_line: 5
        value: bounded_source_model_successor_contract
      authored_by:
        physical_line: 8
        value: MYOS2-LEAD-002-CODEX-DESIGN-184
  T:
    path: mykernel/drivers/char/myos_tty.c
    commit_short12: a039d9803ade
    blob_short12: 439f0c43b10f
    physical_lines:
    - - 86
      - 110
    - - 174
      - 234
    use: 输入消费、坐标和逐元素单色写。
  F:
    path: mykernel/klib/font.c
    commit_short12: a039d9803ade
    blob_short12: e3953c261e16
    physical_lines:
    - - 3
      - 6
    - - 44
      - 45
    - - 63
      - 63
    - - 83
      - 84
    use: 00、20、21、31、41、42 的 16 行字形。
  B184:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/kernel-tty-positioned-output.md
    commit_short12: 2c5f2b3a0c4c
    blob_short12: 0e5d397e4ccf
    physical_lines:
    - - 4
      - 4
    - - 292
      - 311
    - - 313
      - 326
    use: 七项冻结主表和 T07 说明。
    original_identity:
      task_id:
        physical_line: 2
        value: MYOS2-LEAD-002-CORE-CHECK-01
      track_id:
        physical_line: 3
        value: MYOS2-LEAD-002
      followup_id:
        physical_line: 4
        value: CORE-KERNEL-TTY-POSITIONED-OUTPUT-184
      record_type:
        physical_line: 5
        value: positioned_tty_source_report
      authored_by:
        physical_line: 9
        value: MYOS2-LEAD-002-CODEX-EXEC-44
  Y184:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/facts-and-boundaries.yaml
    commit_short12: 2c5f2b3a0c4c
    blob_short12: 443fe51e9c98
    physical_lines:
    - - 3
      - 3
    - - 530
      - 581
    - - 602
      - 603
    - - 1359
      - 1850
    - - 1851
      - 1971
    - - 2187
      - 2192
    - - 2553
      - 2566
    use: 两路明细的入口、七案汇总、末写者和原边。
    original_identity:
      task_id:
        physical_line: 1
        value: MYOS2-LEAD-002-CORE-CHECK-01
      track_id:
        physical_line: 2
        value: MYOS2-LEAD-002
      followup_id:
        physical_line: 3
        value: CORE-KERNEL-TTY-POSITIONED-OUTPUT-184
      record_type:
        physical_line: 4
        value: bounded_positioned_tty_facts_and_graph
      authored_by:
        physical_line: 8
        value: MYOS2-LEAD-002-CODEX-EXEC-44
  G184:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/kernel-tty-positioned-output-paths.dot
    commit_short12: 2c5f2b3a0c4c
    blob_short12: 5f316ede911c
    physical_lines:
    - - 4
      - 4
    - - 558
      - 559
    - - 595
      - 596
    use: 原两端节点与 t07.last_owner。
    original_identity:
      task_id:
        physical_line: 2
        value: MYOS2-LEAD-002-CORE-CHECK-01
      track_id:
        physical_line: 3
        value: MYOS2-LEAD-002
      followup_id:
        physical_line: 4
        value: CORE-KERNEL-TTY-POSITIONED-OUTPUT-184
      record_type:
        physical_line: 5
        value: bounded_positioned_tty_graph
      authored_by:
        physical_line: 9
        value: MYOS2-LEAD-002-CODEX-EXEC-44
  E184:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/evidence.md
    commit_short12: 2c5f2b3a0c4c
    blob_short12: 58825efd32d4
    physical_lines:
    - - 4
      - 4
    - - 744
      - 764
    - - 816
      - 824
    - - 1098
      - 1113
    use: 旧证据件所摘两图原文及定位。
    original_identity:
      task_id:
        physical_line: 2
        value: MYOS2-LEAD-002-CORE-CHECK-01
      track_id:
        physical_line: 3
        value: MYOS2-LEAD-002
      followup_id:
        physical_line: 4
        value: CORE-KERNEL-TTY-POSITIONED-OUTPUT-184
      record_type:
        physical_line: 5
        value: fixed_windows_and_frozen_graph_roundtrip
      authored_by:
        physical_line: 9
        value: MYOS2-LEAD-002-CODEX-EXEC-44
  A184:
    path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-TTY-POSITIONED-OUTPUT-184-review.md
    commit_short12: ac29315d3aa9
    blob_short12: 241be1c4ed04
    physical_lines:
    - - 29
      - 29
    - - 76
      - 88
    - - 91
      - 105
    - - 189
      - 194
    - - 206
      - 244
    - - 301
      - 311
    use: 主线采纳与嵌入具名原件，分别核两项退回与 R183-01 已判闭
    original_identity:
      task_id:
        physical_line: 2
        value: MYOS2-LEAD-002-CORE-CHECK-01
      track_id:
        physical_line: 3
        value: MYOS2-LEAD-002
      record_type:
        physical_line: 4
        value: adopted_independent_review
      followup_id:
        physical_line: 29
        value: CORE-KERNEL-TTY-POSITIONED-OUTPUT-184
  184.I184:
    path: agent-workspace/lead/MYOS2-LEAD-002/254-kernel-tty-positioned-output-contract.md
    commit_short12: bb6bf400ba90
    blob_short12: aa836c756007
    physical_lines:
    - - 4
      - 4
    - - 232
      - 250
    use: 原边证据键首项，T01–T07 题给
    original_identity:
      task_id:
        physical_line: 2
        value: MYOS2-LEAD-002-CORE-CHECK-01
      track_id:
        physical_line: 3
        value: MYOS2-LEAD-002
      followup_id:
        physical_line: 4
        value: CORE-KERNEL-TTY-POSITIONED-OUTPUT-184
      record_type:
        physical_line: 5
        value: bounded_source_model_successor_contract
      authored_by:
        physical_line: 8
        value: MYOS2-LEAD-002-CODEX-DESIGN-184
  184.E11:
    path: mykernel/drivers/char/myos_tty.c
    commit_short12: a039d9803ade
    blob_short12: 439f0c43b10f
    physical_lines:
    - - 95
      - 99
    use: 原边证据键，逐行行起与位掩码初值
  184.E12:
    path: mykernel/drivers/char/myos_tty.c
    commit_short12: a039d9803ade
    blob_short12: 439f0c43b10f
    physical_lines:
    - - 101
      - 105
    use: 原边证据键，按位二选一赋值
  184.F:
    path: mykernel/klib/font.c
    commit_short12: a039d9803ade
    blob_short12: e3953c261e16
    physical_lines:
    - - 44
      - 44
    - - 63
      - 63
    - - 83
      - 83
    use: 原边证据键，空格、1、A 字形
  185.E01:
    path: mykernel/lib/errname.c
    commit_short12: a039d9803ade
    blob_short12: 8734a99a6dfa
    physical_lines:
    - - 209
      - 210
    use: 低表守卫成立时，返回 names_0[err] 的槽值，即使该槽为空。
  185.E02:
    path: mykernel/lib/errname.c
    commit_short12: a039d9803ade
    blob_short12: 8734a99a6dfa
    physical_lines:
    - - 211
      - 213
    use: 低表路径未返回时，先比较 512，才可能求无符号差和高表长度门。两门未命中时返回空指针。
  185.E03:
    path: mykernel/lib/errname.c
    commit_short12: a039d9803ade
    blob_short12: 8734a99a6dfa
    physical_lines:
    - - 222
      - 224
    use: 给定绝对值可表示为 int 时，查询使用其非负幅值。查表返回空指针时立即收尾。
  185.E04:
    path: mykernel/lib/errname.c
    commit_short12: a039d9803ade
    blob_short12: 8734a99a6dfa
    physical_lines:
    - - 226
      - 226
    use: 有名时以原输入的正负选字面起点。原输入正时跳过一个字符。
  185.E05:
    path: mykernel/include/linux/kernel/math.h
    commit_short12: a039d9803ade
    blob_short12: a83a89133d87
    physical_lines:
    - - 136
      - 140
    use: 类型匹配后先以对应有符号局部变量接收输入，只在其为负时取反。本题选 int 且幅值可表示。
  185.E06:
    path: mykernel/include/linux/kernel/kernel.h
    commit_short12: a039d9803ade
    blob_short12: 427f61c87a95
    physical_lines:
    - - 58
      - 58
    use: 固定数组的元素数由两项 sizeof 的比值加上类型约束项得出，合法数组约束项按题设为零。
  185.E07:
    path: mykernel/lib/printf/vsprintf.c
    commit_short12: a039d9803ade
    blob_short12: 7a3786ed49c0
    physical_lines:
    - - 568
      - 572
    use: 在 err_ptr 已到达且已有 int err 时，非空名称交 string_nocheck。
  185.E08:
    path: mykernel/lib/printf/vsprintf.c
    commit_short12: a039d9803ade
    blob_short12: 7a3786ed49c0
    physical_lines:
    - - 579
      - 581
    use: 在 err_ptr 已到达且查名返回空时，设置 SIGN、十进制，再传原 err 到 number。
frozen_graph_files:
  facts-and-boundaries.yaml:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/facts-and-boundaries.yaml
    blob_short12: f2acca16726a
    sha256_short12: b20148754341
    physical_lines:
      r184_02:
        nodes:
        - 3804
        - 3809
        edges:
        - 3880
        - 3940
      errno_185:
        nodes:
        - 3810
        - 3878
        edges:
        - 3941
        - 4345
    nodes: 25
    edges: 25
    repeat_ids: 0
    dangling_endpoints: 0
    unresolved_evidence_keys: 0
    repeated_evidence_keys_within_edge: 0
  kernel-errno-name-lookup-paths.dot:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/kernel-errno-name-lookup-paths.dot
    blob_short12: '934038238562'
    sha256_short12: c1cc61b7d54a
    physical_lines:
      r184_02:
        nodes:
        - 475
        - 476
        edges:
        - 477
        - 477
        digraph_lines:
        - 474
        - 478
      errno_185:
        nodes:
        - 481
        - 503
        edges:
        - 504
        - 527
        digraph_lines:
        - 480
        - 528
    nodes: 25
    edges: 25
    repeat_ids: 0
    dangling_endpoints: 0
    unresolved_evidence_keys: 0
    repeated_evidence_keys_within_edge: 0
graph_comparison:
  node_fields: 75
  edge_top_level_fields: 184
  nested_lists_and_mappings_compared: true
  missing_ids: 0
  unexpected_ids: 0
  field_differences: 0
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
self_check:
  verified_claims: 8
  quotes_reconfirmed: 8
  downgraded_to_inferred: 0
---

# 来源、逐窗引文与成品复验

正式窗口 8/8/0，定义体、字节、TAB 和尾 LF 均按本次发令实际固定版重取。下列历史资料、配置、宏表初值与图字段走普通定位。审查人可从每件的来源账回到同一固定字节。

## 从实际成品回读

### R184-01 七案

旧 Y184 的 `last_counts` 从 YAML 取整数键 2245734、12290116、66051（前景、背景、初值）。每例先核只含题定颜色且所存合计 6,144，再以零补未存色键。用原题和字模重建每个最终位置的末写者与色值。按零基下标顺序，每个最终位置用无符号小端 32 位的末写者号与颜色，共八字节，核短 SHA-256。顺序写流按同样格式编码事件号、下标、色值，每次十二字节。末写者号 0 表示初态。七案累计 2,176 次赋值，核 43,008 个最终位置的七个摘要，均与旧事实件相合。[旧明细](https://github.com/08822407d/MyOS2/blob/2c5f2b3a0c4c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/facts-and-boundaries.yaml#L1851)

| 案 | 185 主件行 | 185 事实段 | Y184 整数键末色 | 实取主表末色 | 实取事实末色 | 独立重建末色 | 写/去重 | 末态摘要 | 差异 |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | --- | ---: |
| T01 | L508 | L655–697 | 0/0/6144 | 0/0/6144 | 0/0/6144 | 0/0/6144 | 0/0 | `4fbdf64b5f4f` | 0 |
| T02 | L509 | L698–831 | 30/354/5760 | 30/354/5760 | 30/354/5760 | 30/354/5760 | 384/384 | `9b26d62c67b9` | 0 |
| T03 | L510 | L832–935 | 34/222/5888 | 34/222/5888 | 34/222/5888 | 34/222/5888 | 256/256 | `ec33123d1237` | 0 |
| T04 | L511 | L936–1039 | 67/189/5888 | 67/189/5888 | 67/189/5888 | 67/189/5888 | 256/256 | `b28c38fba169` | 0 |
| T05 | L512 | L1040–1257 | 0/768/5376 | 0/768/5376 | 0/768/5376 | 0/768/5376 | 768/768 | `7d6360e95741` | 0 |
| T06 | L513 | L1258–1332 | 34/94/6016 | 34/94/6016 | 34/94/6016 | 34/94/6016 | 128/128 | `9893b5e05e51` | 0 |
| T07 | L514 | L1333–1466 | 19/109/6016 | 19/109/6016 | 19/109/6016 | 19/109/6016 | 384/128 | `3b929ea64e44` | 0 |

七案 7/7。T01 为 0/0 次写入／不同位置并保留 6144 个初值。T07 的 384 次赋值覆盖 128 处，末色 19/109/6016。前景加背景等于不同位置，初值数为其余位置，七例均守恒。

### 十三次查名及有界消费

证据表的主件列与事实件数字从实际字节逐案读出。A 路直接按定义顺序，B 路独立按数值区间和键集合。对共同字段逐项核对。B 路不承担 A 路的短路顺序，该部分另回 N L209–226。

| 案 | 主件行 | 事实段 | 实际槽 | 局部空结果来源 | A 所见 | B 所见 | 共同字段数 | 差异 |
| --- | --- | --- | --- | --- | --- | --- | ---: | ---: |
| N01 | L552 | L3115–3167 | `names_0[11]` | 有名 | `EAGAIN` | `EAGAIN` | 11 | 0 |
| N02 | L553 | L3168–3220 | `names_0[11]` | 有名 | `-EAGAIN` | `-EAGAIN` | 11 | 0 |
| N03 | L554 | L3221–3269 | `names_0[0]` | 表内空槽 | 空指针 | 空指针 | 11 | 0 |
| N04 | L555 | L3270–3313 | `names_0[41]` | 表内空槽 | 空指针 | 空指针 | 11 | 0 |
| N05 | L556 | L3314–3361 | `names_0[133]` | 有名 | `EHWPOISON` | `EHWPOISON` | 11 | 0 |
| N06 | L557 | L3362–3405 | 未读槽 | 表外 | 空指针 | 空指针 | 11 | 0 |
| N07 | L558 | L3406–3449 | 未读槽 | 表外 | 空指针 | 空指针 | 11 | 0 |
| N08 | L559 | L3450–3497 | `names_512[0]` | 有名 | `-ERESTARTSYS` | `-ERESTARTSYS` | 11 | 0 |
| N09 | L560 | L3498–3545 | `names_512[7]` | 有名 | `ENOPARAM` | `ENOPARAM` | 11 | 0 |
| N10 | L561 | L3546–3589 | `names_512[8]` | 表内空槽 | 空指针 | 空指针 | 11 | 0 |
| N11 | L562 | L3590–3637 | `names_512[9]` | 有名 | `EBADHANDLE` | `EBADHANDLE` | 11 | 0 |
| N12 | L563 | L3638–3685 | `names_512[18]` | 有名 | `-ERECALLCONFLICT` | `-ERECALLCONFLICT` | 11 | 0 |
| N13 | L564 | L3686–3734 | 未读槽 | 表外 | 空指针 | 空指针 | 11 | 0 |

最终分组汇总 **6 组 / 13 次 / 7 有名 / 6 空指针 / 5 低表读 / 5 高表读 / 3 未取槽**。空返回含 3 个表内空槽和 3 个表外请求。

| 实际件 | 两表长度 | 最高指定下标 | 缺项 |
| --- | ---: | ---: | ---: |
| 主件 L541–542 | 134/19 | 133/18 | 0 |
| 事实件 errno_lookup.tables | 134/19 | 133/18 | 0 |
| YAML 与 DOT 的 errno.make_low / errno.make_high | 134/19 | 133/18 | 0 |
| 固定初始化列表独立读得 | 134/19 | 133/18 | 0 |

高左门未求值 5 次，高右门未求值 7 次，其中 5 次因低表已返回、2 次因低表未命中且左门为假。表名、槽号与槽值每项未求值 3 次。符号条件、字符偏移每项未求值 6 次。表外与空槽的判空路径都在外层入口重新求值，空指针没有可见文字。图也保留 N01/N02、N06/N07、N10/N13 六个见证。

## 两份冻结图

| 载体 | 双图合计节点/边 | 补正节点与边 | 查名节点与边 | Blob／SHA-256 短12 |
| --- | ---: | --- | --- | --- |
| [facts-and-boundaries.yaml](facts-and-boundaries.yaml) | 25/25 | L3804–3809 / L3880–3940 | L3810–3878 / L3941–4345 | `f2acca16726a` / `b20148754341` |
| [kernel-errno-name-lookup-paths.dot](kernel-errno-name-lookup-paths.dot) | 25/25 | L475–476 / L477 | L481–503 / L504–527 | `934038238562` / `c1cc61b7d54a` |

按 ID 比较全部 75 个节点字段及 184 个边顶层字段，附加字段含嵌套值和证据键顺序。两侧重复、缺项、多项、悬空端点、重复证据键和未解键各为零，字段差异为零。Graphviz 状态为 NOT_RUN。

旧事实件 Y184 L2560–2566 与旧 DOT G184 L596 分别重取，两边的原字段相同。E184 L751、759、1112 可复核其旧条件。旧端点、类别和证据键为下列原字段。两段新证据分别从两份实际图字节读取，字段的顺序比较以列表中的有序证据键为准。

### 184 原边字段

```json
{
  "id": "t07.last_owner",
  "source": "case.t07.same_cell",
  "target": "case.t07.last",
  "kind": "model",
  "condition": "T07 three sequential calls write both colors",
  "value_expr": "384 assignments, 128 different indices, last owner event 3; 19 FG and 109 BG there",
  "evidence_keys": [
    "184.I184",
    "184.E11",
    "184.E12",
    "184.F"
  ]
}
```

### 185 YAML 原字段

```json
{
  "id": "t07.last_owner",
  "source": "case.t07.same_cell",
  "target": "case.t07.last",
  "kind": "model",
  "condition": "T07: A, space, then 1 write the same 128 elements; each glyph bit selects exactly one color",
  "value_expr": "384 assignments, 128 different indices, last owner event 3; 19 FG and 109 BG there",
  "evidence_keys": [
    "184.I184",
    "184.E11",
    "184.E12",
    "184.F",
    "I185",
    "T",
    "F"
  ],
  "correction": {
    "case_id": "T07",
    "cell": [
      6,
      2
    ],
    "pixel_origin": [
      48,
      32
    ],
    "per_element_rule": "each glyph bit selects exactly one of foreground and background",
    "events": [
      {
        "event": 1,
        "byte_hex": "41",
        "font_physical_line": 83,
        "fg_bg_assignments": [
          34,
          94
        ]
      },
      {
        "event": 2,
        "byte_hex": "20",
        "font_physical_line": 44,
        "fg_bg_assignments": [
          0,
          128
        ]
      },
      {
        "event": 3,
        "byte_hex": "31",
        "font_physical_line": 63,
        "fg_bg_assignments": [
          19,
          109
        ]
      }
    ],
    "cumulative_fg_bg_assignments": [
      53,
      331
    ],
    "total_writes": 384,
    "distinct_written_elements": 128,
    "final_owner_event": 3,
    "terminal_FG_BG_initial": [
      19,
      109,
      6016
    ],
    "witness_by_zero_based_index": {
      "3219": [
        "FG",
        "BG",
        "BG"
      ],
      "3220": [
        "FG",
        "BG",
        "FG"
      ]
    }
  }
}
```

### 185 DOT 原字段

```json
{
  "id": "t07.last_owner",
  "kind": "model",
  "condition": "T07: A, space, then 1 write the same 128 elements; each glyph bit selects exactly one color",
  "value_expr": "384 assignments, 128 different indices, last owner event 3; 19 FG and 109 BG there",
  "evidence_keys": [
    "184.I184",
    "184.E11",
    "184.E12",
    "184.F",
    "I185",
    "T",
    "F"
  ],
  "correction": {
    "case_id": "T07",
    "cell": [
      6,
      2
    ],
    "pixel_origin": [
      48,
      32
    ],
    "per_element_rule": "each glyph bit selects exactly one of foreground and background",
    "events": [
      {
        "event": 1,
        "byte_hex": "41",
        "font_physical_line": 83,
        "fg_bg_assignments": [
          34,
          94
        ]
      },
      {
        "event": 2,
        "byte_hex": "20",
        "font_physical_line": 44,
        "fg_bg_assignments": [
          0,
          128
        ]
      },
      {
        "event": 3,
        "byte_hex": "31",
        "font_physical_line": 63,
        "fg_bg_assignments": [
          19,
          109
        ]
      }
    ],
    "cumulative_fg_bg_assignments": [
      53,
      331
    ],
    "total_writes": 384,
    "distinct_written_elements": 128,
    "final_owner_event": 3,
    "terminal_FG_BG_initial": [
      19,
      109,
      6016
    ],
    "witness_by_zero_based_index": {
      "3219": [
        "FG",
        "BG",
        "BG"
      ],
      "3220": [
        "FG",
        "BG",
        "FG"
      ]
    }
  },
  "source": "case.t07.same_cell",
  "target": "case.t07.last"
}
```

185 实取边位置为 YAML L3880–3940，DOT L477。三笔的前景/背景为 34/94, 0/128, 19/109，同格覆盖。3219 为 FG→BG→BG，3220 为 FG→BG→FG。两份图和主件都保留空格只写背景这一结果。

| 查名见证边 | YAML 原行 | DOT 原行 | 共同语义 |
| --- | --- | --- | --- |
| errno.witness_n01 | L4133–4168 | L522 | named_literal_view，EAGAIN |
| errno.witness_n02 | L4169–4204 | L523 | named_literal_view，-EAGAIN |
| errno.witness_n06 | L4205–4239 | L524 | null_pointer，out_of_range |
| errno.witness_n07 | L4240–4274 | L525 | null_pointer，out_of_range |
| errno.witness_n10 | L4275–4309 | L526 | null_pointer，zero_initialized_slot |
| errno.witness_n13 | L4310–4345 | L527 | null_pointer，out_of_range |

## 八个固定窗口

### 185.E01

[VERIFIED mykernel/lib/errname.c::__errname]
```c
	if (err < ARRAY_SIZE(names_0))
		return names_0[err];
```

低表守卫成立时，返回 names_0[err] 的槽值，即使该槽为空。 定义范围 L207–214，引文 L209–210，字节/TAB/LF 为 55/3/2，窗口 SHA-256 短12 `b356cf097905`，源 Blob 短12 `8734a99a6dfa`。[固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/errname.c#L209)

### 185.E02

[VERIFIED mykernel/lib/errname.c::__errname]
```c
	if (err >= 512 && err - 512 < ARRAY_SIZE(names_512))
		return names_512[err - 512];
	return NULL;
```

低表路径未返回时，先比较 512，才可能求无符号差和高表长度门。两门未命中时返回空指针。 定义范围 L207–214，引文 L211–213，字节/TAB/LF 为 99/4/3，窗口 SHA-256 短12 `d27dd2230fa5`，源 Blob 短12 `8734a99a6dfa`。[固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/errname.c#L211)

### 185.E03

[VERIFIED mykernel/lib/errname.c::errname]
```c
	const char *name = __errname(abs(err));
	if (!name)
		return NULL;
```

给定绝对值可表示为 int 时，查询使用其非负幅值。查表返回空指针时立即收尾。 定义范围 L220–227，引文 L222–224，字节/TAB/LF 为 68/4/3，窗口 SHA-256 短12 `034ee7f9ef53`，源 Blob 短12 `8734a99a6dfa`。[固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/errname.c#L222)

### 185.E04

[VERIFIED mykernel/lib/errname.c::errname]
```c
	return err > 0 ? name + 1 : name;
```

有名时以原输入的正负选字面起点。原输入正时跳过一个字符。 定义范围 L220–227，引文 L226，字节/TAB/LF 为 35/1/1，窗口 SHA-256 短12 `adb185299b87`，源 Blob 短12 `8734a99a6dfa`。[固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/errname.c#L226)

### 185.E05

[VERIFIED mykernel/include/linux/kernel/math.h::__abs_choose_expr]
```c
	#define __abs_choose_expr(x, type, other) __builtin_choose_expr(		\
				__builtin_types_compatible_p(typeof(x),   signed type) ||	\
				__builtin_types_compatible_p(typeof(x), unsigned type),		\
				({ signed type __x = (x); __x < 0 ? -__x : __x; }), other	\
			)
```

类型匹配后先以对应有符号局部变量接收输入，只在其为负时取反。本题选 int 且幅值可表示。 定义范围 L136–140，引文 L136–140，字节/TAB/LF 为 265/22/5，窗口 SHA-256 短12 `7ac8c5be670a`，源 Blob 短12 `a83a89133d87`。[固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/math.h#L136)

### 185.E06

[VERIFIED mykernel/include/linux/kernel/kernel.h::ARRAY_SIZE]
```c
	#define ARRAY_SIZE(arr) (sizeof(arr) / sizeof((arr)[0]) + __must_be_array(arr))
```

固定数组的元素数由两项 sizeof 的比值加上类型约束项得出，合法数组约束项按题设为零。 定义范围 L58，引文 L58，字节/TAB/LF 为 81/1/1，窗口 SHA-256 短12 `70262abf67c8`，源 Blob 短12 `427f61c87a95`。[固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/kernel.h#L58)

### 185.E07

[VERIFIED mykernel/lib/printf/vsprintf.c::err_ptr]
```c
	int err = PTR_ERR(ptr);
	const char *sym = errname(err);

	if (sym)
		return string_nocheck(buf, end, sym, spec);
```

在 err_ptr 已到达且已有 int err 时，非空名称交 string_nocheck。 定义范围 L565–582，引文 L568–572，字节/TAB/LF 为 115/5/5，窗口 SHA-256 短12 `e2fc782e9e8f`，源 Blob 短12 `7a3786ed49c0`。[固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L568)

### 185.E08

[VERIFIED mykernel/lib/printf/vsprintf.c::err_ptr]
```c
	spec.flags |= SIGN;
	spec.base = 10;
	return number(buf, end, err, spec);
```

在 err_ptr 已到达且查名返回空时，设置 SIGN、十进制，再传原 err 到 number。 定义范围 L565–582，引文 L579–581，字节/TAB/LF 为 75/3/3，窗口 SHA-256 短12 `ab4aa566762a`，源 Blob 短12 `7a3786ed49c0`。[固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L579)

完整本地 P9、预处理、项目程序与脚本、编译链接、Graphviz、设备 I/O、VM、实机及项目运行均为 NOT_RUN。
