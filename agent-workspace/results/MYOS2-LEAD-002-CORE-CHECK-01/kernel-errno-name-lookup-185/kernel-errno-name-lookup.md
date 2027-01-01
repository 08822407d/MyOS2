---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-ERRNO-NAME-LOOKUP-185
record_type: maintainer_source_report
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
---

# 内核错误码名称查询

两个名称表在本题分别有 134 和 19 个元素。十三次查询中七次返回名称、六次返回空指针。低表读取五次、高表读取五次，三次直接越界返回。正数的字符串视图从名称首字母开始，负数从前缀连字符开始。别名能改变调用处的拼写，显示沿用表项初始化时的拼写。[固定查找定义](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/errname.c#L207)

## 184 的两项文档补正

采纳件 A184 的独审原件从发表版 L88 起，短摘要 `b85b924093c5`。采纳段 L76–86 与签名原件的两项退回相应。R184-01 和 R184-02 都是 OPEN，已补正，待独审。下表的末色替换旧主件 B184 和旧事实件 Y184 的七处 `0/0/0`。[184 正式裁定](https://github.com/08822407d/MyOS2/blob/ac29315d3aa9/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-TTY-POSITIONED-OUTPUT-184-review.md#L206)

B184 `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/kernel-tty-positioned-output.md`，Blob `0e5d397e4ccf`。Y184 `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/facts-and-boundaries.yaml`，Blob `443fe51e9c98`。从 254 L234、238–244 取每案入口，按 T L174–234 重演事件。用 F 的 16 行掩码逐位重写 96×64 数组，再按 Y184 整数颜色键另取旧明细。每案前景与背景合计为去重写数，三色合计为 6,144。[原题](https://github.com/08822407d/MyOS2/blob/bb6bf400ba90/agent-workspace/lead/MYOS2-LEAD-002/254-kernel-tty-positioned-output-contract.md#L232)

| 原例 | B184 行 | Y184 旧汇总行 | Y184 整数键明细行 | 累计写/不同元素 | 前景/背景/初值 |
| --- | ---: | ---: | --- | ---: | ---: |
| T01 | 298 | 1864 | 1859–1860 | 0/0 | 0/0/6144 |
| T02 | 299 | 1882 | 1873–1876 | 384/384 | 30/354/5760 |
| T03 | 300 | 1900 | 1891–1894 | 256/256 | 34/222/5888 |
| T04 | 301 | 1918 | 1909–1912 | 256/256 | 67/189/5888 |
| T05 | 302 | 1934 | 1927–1929 | 768/768 | 0/768/5376 |
| T06 | 303 | 1952 | 1943–1946 | 128/128 | 34/94/6016 |
| T07 | 304 | 1970 | 1961–1964 | 384/128 | 19/109/6016 |

T01 的长度为零，6,144 个元素都保留初色。T07 的三笔都写满同一字符格 (6,2)，像素原点 (48,32)。退格擦除取共享列 6 与局部行 2，递减后的局部列 6 供第三笔使用。每个字形位只选择一种颜色。空格的 128 次赋值全部为背景。旧主件 B184 L311 与旧边及其摘录把三笔覆盖误写成每笔都出现两种颜色。[旧图条件](https://github.com/08822407d/MyOS2/blob/2c5f2b3a0c4c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/kernel-tty-positioned-output-paths.dot#L596)

| T07 次序 | 字节 | F 字形行 | 前景/背景赋值 |
| ---: | --- | ---: | ---: |
| 1 | 41 | 83 | 34/94 |
| 2 | 20 | 44 | 0/128 |
| 3 | 31 | 63 | 19/109 |

T07 累计前景/背景为 **53/331**，总赋值/去重/末写事件为 **384/128/3**。该格末态为前景 19、背景 109，格外 6,016 个元素保留初色。

| T07 零基元素下标 | 第 1 笔 | 第 2 笔 | 第 3 笔 |
| ---: | --- | --- | --- |
| 3219 | FG | BG | BG |
| 3220 | FG | BG | FG |

元素 3219 和 3220 是字形行 1 内的零基列 3、4，所查位掩码分别是 0x10、0x08。A 此行置两位，空格均清，1 置第二位。两份补正图保留 `t07.last_owner` 的旧端点、类别和证据键顺序。补正图的机器可读字段和原定位见[证据件](evidence.md)。

## 两张表怎样形成

接口 H L5–7 给出 `const char *errname(int err)`。N L16–173 的 `E(err)` 用数值作普通表下标，L183–205 重定义为数值减 512；各自在表后取消宏。指定下标中的宏实参按整数定义展开，`#err` 取这次初始化写下的标识符拼写，再与 `"-"` 拼成字面。N L24 把 EAGAIN 放到槽 11，G L22/B L17 把 EWOULDBLOCK 解到同值。N L181 的静态断言对应这个等值。G L7、40 的 EDEADLK/EDEADLOCK 同为 35，N L42–45 只有 EDEADLK 入表。

本题固定 x86_64、8 位字节、32 位 int，输入绝对值均可表示，size_t 足以表示对象大小。头链 I L5 → U L1 → G L5 → B 引入本题整数。CONFIG_MIPS 和附加平台名按题设未定义，N L49–51 保留 EDQUOT。六个附加名称分支及 EREFUSED、ECANCELLED 的平台断言依题设跳过。固定 CMake FLAGS L7–10、16–23、38–51、57–75 提供 x86_64、C 标志和已写的宏候选，用于限定配置阅读。

| 表 | 宏允许的错误码 | 最高指定下标（名称，原行） | 对象长度 | 查找允许编号 | 头定义最大号 | 表内未指定下标 |
| --- | --- | --- | ---: | --- | ---: | --- |
| names_0 | 1/300 | 133 (EHWPOISON，N L57) | 134 | 0/133 | 133 | 0, 41, 58 |
| names_512 | 512/550 | 18 (ERECALLCONFLICT，N L203) | 19 | 512/530 | 531 | 8 |

合法指定项的 `BUILD_BUG_ON_ZERO` 取零是模型前提。BB L7–18 的普通分支用常量条件构造无名位域，`__CHECKER__` 分支直接给零。SZ L58 的两个 sizeof 求元素数，CC L231 经 CT L338 比较数组与元素地址类型，数组的约束项按题设取零。对象由最高指定下标定长，区间仍包含未指定元素。ENOERR 在 B L5 明写为 0，普通表槽 0 读得空。G L21–23、38–42 可核普通表 41、58 的断口。I L32–33 给出 530/531，N L203 最后初始化 530，故高表把 531 挡在读槽之前。

## 十三次独立查询

A 路先按 AM L119–140 的 int 选择计算绝对值，再转换到 N L207 的 unsigned 参数。下表的高段右门只有高段左门为真才求值。低表已接管的行完全跳过高段检查。数学差写作 |输入|−512，只作解释。外层 N L223 的判空每次都发生，空指针提前返回，符号列和偏移列随之未求值。Z L7–8 定位空指针宏，机器件用 null_pointer、YAML null 和 NOT_EVALUATED 分别表示返回分类、空值和未求值状态。

| 案 | 组 | 表达式 | int | abs | 低门 | 高左门 | 高右门 | 数学差 | 实际取槽 | 槽值 | 分类 | 原值>0 | 字面字符偏移 | 返回所见 | 取槽次数 | 题源 |
| --- | --- | --- | ---: | ---: | --- | --- | --- | ---: | --- | --- | --- | --- | ---: | --- | ---: | --- |
| N01 | Q01 | `+EWOULDBLOCK` | 11 | 11 | 真 | 未求值 | 未求值 | -501 | `names_0[11]` | `-EAGAIN` | 有名 | 真 | 1 | `EAGAIN` | 1 | I185 L289 |
| N02 | Q01 | `-EWOULDBLOCK` | -11 | 11 | 真 | 未求值 | 未求值 | -501 | `names_0[11]` | `-EAGAIN` | 有名 | 假 | 0 | `-EAGAIN` | 1 | I185 L289 |
| N03 | Q02 | `ENOERR` | 0 | 0 | 真 | 未求值 | 未求值 | -512 | `names_0[0]` | 空指针 | 表内空槽 | 未求值 | 未求值 | 空指针 | 1 | I185 L290 |
| N04 | Q02 | `+41` | 41 | 41 | 真 | 未求值 | 未求值 | -471 | `names_0[41]` | 空指针 | 表内空槽 | 未求值 | 未求值 | 空指针 | 1 | I185 L290 |
| N05 | Q03 | `+EHWPOISON` | 133 | 133 | 真 | 未求值 | 未求值 | -379 | `names_0[133]` | `-EHWPOISON` | 有名 | 真 | 1 | `EHWPOISON` | 1 | I185 L291 |
| N06 | Q03 | `+134` | 134 | 134 | 假 | 假 | 未求值 | -378 | 未读槽 | 未读槽 | 表外 | 未求值 | 未求值 | 空指针 | 0 | I185 L291 |
| N07 | Q04 | `-511` | -511 | 511 | 假 | 假 | 未求值 | -1 | 未读槽 | 未读槽 | 表外 | 未求值 | 未求值 | 空指针 | 0 | I185 L292 |
| N08 | Q04 | `-ERESTARTSYS` | -512 | 512 | 假 | 真 | 真 | 0 | `names_512[0]` | `-ERESTARTSYS` | 有名 | 假 | 0 | `-ERESTARTSYS` | 1 | I185 L292 |
| N09 | Q05 | `+ENOPARAM` | 519 | 519 | 假 | 真 | 真 | 7 | `names_512[7]` | `-ENOPARAM` | 有名 | 真 | 1 | `ENOPARAM` | 1 | I185 L293 |
| N10 | Q05 | `-520` | -520 | 520 | 假 | 真 | 真 | 8 | `names_512[8]` | 空指针 | 表内空槽 | 未求值 | 未求值 | 空指针 | 1 | I185 L293 |
| N11 | Q05 | `+EBADHANDLE` | 521 | 521 | 假 | 真 | 真 | 9 | `names_512[9]` | `-EBADHANDLE` | 有名 | 真 | 1 | `EBADHANDLE` | 1 | I185 L293 |
| N12 | Q06 | `-ERECALLCONFLICT` | -530 | 530 | 假 | 真 | 真 | 18 | `names_512[18]` | `-ERECALLCONFLICT` | 有名 | 假 | 0 | `-ERECALLCONFLICT` | 1 | I185 L294 |
| N13 | Q06 | `+ENOGRACE` | 531 | 531 | 假 | 真 | 假 | 19 | 未读槽 | 未读槽 | 表外 | 未求值 | 未求值 | 空指针 | 0 | I185 L294 |

B 路按两个初始化列表重新提取整数与原拼写的集合。先用最大键确定区间，再查键有无，独立确定读表、下标、指针类型和按符号可见的字符。十三案的共同字段相差零。A 路守卫和未求值字段在事实件保留，逐案对照见[证据件](evidence.md)。

## 邻接格式化与已发表范围

给定已在 `err_ptr` 内并已产生 int err 的入口条件，N01/N02 的两个符号视图交给 `string_nocheck`，N10/N13 的两类空结果都走 `SIGN`、`base=10` 与 `number`，传递原 err。其余各案遵循同一选择。FMT L2377–2381 的 %pe 分派在行注释里。实际到达、ptr 转换取得的整数、格式宽度及屏幕输出继续待证。 [邻接定义](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L565)

在固定 lead 主线的 788 个 Markdown 文件和固定 exec 本工单的 566 个 Markdown 文件中，按词边界查询 errname、__errname、names_0、names_512、err_ptr。已发表的 09 仅定位四个重启名字（H09 L398–400、E09hist L85–88），93 定位了注释分派与邻接函数范围（H93 L90–96、C93 L62–67）。范围内的命中与两表本批分析的区别见事实件。实际项目运行和完整本地 P9 均为 `NOT_RUN`。
