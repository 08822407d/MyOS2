---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-HEX-GROUPED-FORMAT-169
record_type: grouped_hex_report_169
conversation_display_name: MYOS2-A-X14a 代码分析执行
authored_by: MYOS2-LEAD-002-CODEX-EXEC-33
produced_by: Codex／gpt-6.2-sol／max（客户端派发）
model_per_owner: Sol／Max
actual_backend_model: UNATTESTED
actual_reasoning_effort: UNATTESTED
date: '2026-12-01'
date_timezone: Asia/Shanghai
phase: 2
base_snapshot: time（分支名）
source_pin_short12: a039d9803ade
status: final
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/238-kernel-hex-grouped-format-contract.md
- mykernel/lib/digit/hexdump.c
- mykernel/include/linux/kernel/asm-generic/unaligned.h
- mykernel/lib/printf/vsprintf.c
- mykernel/include/linux/kernel/ctype.h
- mykernel/lib/ctype.c
- mykernel/include/linux/kernel/log2.h
open_questions: []
---

# 169 分组十六进制输出的有界源码模型

按 238 的 12 个独立 GIVEN，得到 23 次分组取值与格式化。三条分组截断均保留原 `lx`，其中 B169_02 的第二组有同一位置先写空格、后写 NUL 的两次写入。ASCII 容量门在读下一字节前执行。D169_02 的可见像和需求长度看起来完整，实际走纸面 `overflow2`。所有结论以固定源码与合同对象前提为限。[238 固定合同](https://github.com/08822407d/MyOS2/blob/ba933ff28b44/agent-workspace/lead/MYOS2-LEAD-002/238-kernel-hex-grouped-format-contract.md)

## R168-01 七处补正

E014–E018 补齐配置片段的逐字引文与机器 quote。S08 恢复第 52 行的前导 TAB。S04 列出第 294–295 行，补上旧范围说明所指的第一行，其原第 295 行单行正文准确。七项均为普通定位，含旧段、固定源、Blob、TAB／LF／EOF 与 `supersedes`。补正材料在本组六件就绪，R168-01 判闭由主线待判。168 英文 OFFSET 格式文本只表示格式意图，其类型、格式、空导出宏和声明绑定候选继续合读原裁定。[七项补正](evidence.md#corrections_168) · [168 固定主审](https://github.com/08822407d/MyOS2/blob/ba933ff28b44/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PRINT-HEX-DUMP-WRAPPER-168-review.md)

## A · 分组跨度、类型和字节序

每行重置 `char OUT[131]` 为 `0x7e`，`B` 是该行的许可写长。输入字节为 `IN[k] = 0x41 + k`。合同给定输入基址至少 8 字节对齐，与 OUT 同时存活且互不别名。选定两个字符串字面量地址均通过数值地址筛查，并有可读的 NUL。模型使用 ASCII、小端、8 位 byte、32 位 int 及 64 位 long、size_t 和指针。

`rowsize` 与 `len` 在十二行均保持输入值。组宽先过 `is_power_of_2` 和上限，再过整除检查。D169_02 的 6 字节不能按 4 分组，因此有效组宽为 1。按有效组宽 `g` 计算 `ngroups=len/g` 和 `ascii_column=2*rowsize+rowsize/g+1`。[G001–G002、G042](evidence.md#g001--group归一)

分组体以 `const u16 *`、`const u32 *` 或 `const u64 *` 建立对应组起点，`ptrN+j` 的给定跨度为输入相对索引 `[g*j, g*(j+1))`。`get_unaligned` 宏以 `typeof(*(ptr))` 选取含 const 的成员类型，再通过 `__get_unaligned_t` 的 packed 成员取值。该宏文本按原生字节序读取，没有交换字节的步骤。本组的小端整数为 `Σ(IN[g*j+i] × 256^i)`。例如 A169_01 第二组的源字节为 `43 44`，值为 `0x4443`。23 次取值各有独立的跨度、字节、原生值和变参值记录。它们描述给定的对象区间与值，不指定硬件读取次序。[G003–G008、G014–G015](evidence.md#g014--packed原生取值)

基础 `__u*` typedef、同名内核头的候选别名文本、`__packed` 属性和活动原型在普通定位中保留。真实头文件选择、GNU 表达式和 packed 语义、有效类型与别名、实际编译器诊断和 ABI 均待单独证实。取值前要求组指针形成和成员读取成立，变参消费前要求类型／值域条件成立。任一前提缺失时，该门以后的路径保留为未证。[普通类型和配置定位](evidence.md#普通定位)

## B · 格式、取参与许可写长

| 有效组宽 | 传给所选 snprintf 的格式 | x 字段的宽度／精度 | 数值实参提升后 | vsnprintf 的实际取参 | 给定消费条件 |
|---:|---|---:|---|---|---|
| 2 | `%s%4.4x` | 4／4 | `int`，由 `unsigned short` 提升 | `unsigned int` | 对应有符号／无符号且值在双方均可表示 |
| 4 | `%s%8.8x` | 8／8 | `unsigned int` | `unsigned int` | 类型相容 |
| 8 | `%s%16.16llx` | 16／16 | `unsigned long long` | `long long` | 对应无符号／有符号且值在双方均可表示 |

`snprintf` 以 `va_start` 准备参数，将格式、当前目的点和余量传入 `vsnprintf`，执行 `va_end` 后返回其逻辑需求。`format_decode` 依次消耗 `%s` 和数值字段。`%s` 的字面量参数在 C 模型中以 `char *` 传入和取得，随后传给 `string` 的 `const char *` 形参。所选宽度与精度均为 −1。地址门正常返回 0，空字面量只读 NUL，空格字面量先读空格再读 NUL。`widen_string` 因长度已不少于 −1 原样交回游标。[G016–G018、G026、G033–G040](evidence.md#g016--包装返回)

数值字面宽度／精度通过 `isdigit` 与 `skip_atoi` 分别读取。乘 10、加 ASCII 数码字节、减 `'0'` 三步都在给定 int 范围。`_tolower` 用于识别 l，双 l 归并为 L 并选 `FORMAT_TYPE_LONG_LONG`。无资格的 x 选 `FORMAT_TYPE_UINT`。小写 x 设置 SMALL、base=16，实际取得的数值赋入 `unsigned long long num` 后送 `number`。本样本的 64 位组值均小于 `LLONG_MAX`，三行格式表的取参与值域依据分别列出。[G019–G020、G023–G030、G041](evidence.md#g019--long-long取参)

`number` 每次取低四位并右移四位，将小写数字按低位到高位放入局部字符数组，再倒序送向 OUT。每组最高输入字节的高半字节为非零，因此数字数正好等于显式宽度和精度。SIGN、SPECIAL、LEFT 与 ZEROPAD 在所选数值格式均未给出，模型中没有符号、额外前缀或补齐写。数值局部数组按所给 64 位数值类型有 24 字节，本组的数字最多占 16 字节。[G031–G032 与 printf_spec 定位](evidence.md#g031--四位取数)

每组把 `linebuf + lx` 当本次起点，初始 `end` 对应 OUT 相对位置 B。十二行的所选分组调用余量为 1 至 102，低于 `INT_MAX`。起点和许可 `end` 在同一个给定对象内，容量拒绝和 `end < buf` 后备分支均未进入。分隔符和数字仅在游标小于 `end` 时写入，逻辑游标按各输出字符继续推进。结束时 `str < end` 便在 `str` 写 NUL，否则在 `end[-1]` 写 NUL。`ret=str-buf` 不计该 NUL。外层首先比较 `ret >= B-lx`，成立时直接去 `overflow1`，随后那条 `lx += ret` 仅在未截断时执行。[G003–G008、G017、G021–G022](evidence.md#g017--逻辑边界)

- B169_01 第一次格式化从 0 开始，许可 4，需求 4。先写四个数字，再在位置 3 写 NUL，外层最终 `lx=0`，helper 返回 9。
- B169_02 第二组从 4 开始，许可 1，需求 5。位置 4 的历史依次为第一组结尾 NUL、分隔空格、第二组结尾 NUL。游标到 9，外层最终 `lx=4`，helper 返回 9。整个 131 字节对象与许可边界分列。
- B169_03 第二组始于 4，许可 5。先在位置 4–8 写入空格与四个数字，再在位置 8 写 NUL。外层最终 `lx=4`，helper 返回 9。

## C · ASCII 和逐字节路径的容量门

分组完成后的 C169_01 至 C169_04，数字最后一个位置是 32，ASCII 起列为 35。`B < lx+2` 分别检查每个补齐空格及每个 ASCII 字符。C169_01 在第一次补齐前停止。C169_02 完成两空格后，在读 A 前停止。C169_03 完成两空格及 A 至 O，在读 P 前停止。C169_04 完成 A 至 P。D169_01 的四组文本长 67，再补两空格，ASCII 起列 69，32 个字符均写出。输入字节先满足 `isascii`，再索引 `_ctype`。表中 0x41–0x46 含 `_U|_X`，0x47–0x5a 为 `_U`，0x5b–0x60 为 `_P`。三类和 `isprint` 掩码 `0x97` 相与均非零，写给定字符。[G010–G011、G043–G045 与 O09 表项](evidence.md#g010--ascii前补齐)

D169_02 的第六字节在相对位置 15、16 写完高低半字节，`lx` 到 17 后，尾空格所需容量为 19。B=18，使此门直接到 `overflow2`。循环后的 `lx--` 未达。`overflow2` 用旧 `lx` 写终止 NUL 并后增，然后落到需求长度计算。正常 `nil` 的终止写保留原 `lx`。需求长度按 ASCII 开关取 `ascii_column+len` 或 `(2*g+1)*ngroups-1`。[G009、G012–G013](evidence.md#g009--逐字节尾空格门)

## 十二行汇总

所有位置均以 OUT 起点为 0。最大游标为 helper 的 `lx` 和各 formatter 游标的最大值，最大形成位置另含 formatter 的许可 `end`。两项都在给定 131 字节对象内。每个字节写入的顺序、旧值、新值和来源在结构化事实中给出。可见文本按 JSON 字符串写法表示，`\u0020` 为一个空格，`\\` 为一个反斜杠，`\u0060` 为一个反引号。

| 案例 | len／row | 组宽输入→有效 | B | ASCII | 组数／ASCII 列 | 格式化次 | 出口 | 返回／NUL／最终 lx | 最大游标／形成位置 | 可见字符串 |
|---|---:|---|---:|---|---:|---:|---|---|---|---|
| A169_01 | 4／16 | 2→2 | 10 | 否 | 2／41 | 2 | nil | 9／9／9 | 9／10 | `"4241 4443"` |
| A169_02 | 8／16 | 4→4 | 18 | 否 | 2／37 | 2 | nil | 17／17／17 | 17／18 | `"44434241 48474645"` |
| A169_03 | 16／16 | 8→8 | 34 | 否 | 2／35 | 2 | nil | 33／33／33 | 33／34 | `"4847464544434241 504f4e4d4c4b4a49"` |
| B169_01 | 4／16 | 2→2 | 4 | 否 | 2／41 | 1 | overflow1 | 9／3／0 | 4／4 | `"424"` |
| B169_02 | 4／16 | 2→2 | 5 | 否 | 2／41 | 2 | overflow1 | 9／4／4 | 9／9 | `"4241"` |
| B169_03 | 4／16 | 2→2 | 9 | 否 | 2／41 | 2 | overflow1 | 9／8／4 | 9／9 | `"4241 444"` |
| C169_01 | 16／16 | 8→8 | 34 | 是 | 2／35 | 2 | overflow2 | 51／33／34 | 34／34 | `"4847464544434241 504f4e4d4c4b4a49"` |
| C169_02 | 16／16 | 8→8 | 36 | 是 | 2／35 | 2 | overflow2 | 51／35／36 | 36／36 | `"4847464544434241 504f4e4d4c4b4a49\u0020\u0020"` |
| C169_03 | 16／16 | 8→8 | 51 | 是 | 2／35 | 2 | overflow2 | 51／50／51 | 51／51 | `"4847464544434241 504f4e4d4c4b4a49  ABCDEFGHIJKLMNO"` |
| C169_04 | 16／16 | 8→8 | 52 | 是 | 2／35 | 2 | nil | 51／51／51 | 51／52 | `"4847464544434241 504f4e4d4c4b4a49  ABCDEFGHIJKLMNOP"` |
| D169_01 | 32／32 | 8→8 | 102 | 是 | 4／69 | 4 | nil | 101／101／101 | 101／102 | `"4847464544434241 504f4e4d4c4b4a49 5857565554535251 605f5e5d5c5b5a59  ABCDEFGHIJKLMNOPQRSTUVWXYZ[\\]^_\u0060"` |
| D169_02 | 6／16 | 4→1 | 18 | 否 | 6／49 | 0 | overflow2 | 17／17／18 | 18／18 | `"41 42 43 44 45 46"` |

十二行共有 396 次 OUT 字节写，其中 23 次写到本行先前已写过的位置。有 32 次 NUL 写、8 次 ASCII 补齐写、63 次 ASCII 输入读取和 63 次表读取。每行 NUL 之后的后缀和 OUT[B..130] 均保持 0x7e。

## 历史消费与范围

- 92 的 R92-S01 保留字面解析的真实算术阶段、变参类型和值域条件。R92-S03 保留先写字符再覆盖终止 NUL 的完整历史。
- 93 的 R93-S02 用于核字符串字段的补齐及读取边界。本组宽度为 −1，`widen_string` 早返。R93-S03 要求以实际 `_ctype` 表项支持分类，并区分地址检查的整数返回和 `char **` 出参。许可 end 与真实对象分列。
- 167 已验裁定用于消费 `lx+2` 门、实际字节像和逻辑长度分离。169 只重建合同十二行。历史 P6 另见原裁定。[92 主审](https://github.com/08822407d/MyOS2/blob/ba933ff28b44/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-USER-PRINTF-INTEGER-FORMAT-92-review.md) · [93 主审](https://github.com/08822407d/MyOS2/blob/ba933ff28b44/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-USER-PRINTF-STRING-POINTER-93-review.md) · [167 主审](https://github.com/08822407d/MyOS2/blob/ba933ff28b44/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-HEX-OUTPUT-CAPACITY-167-review.md)

语义范围止于选定的 helper、两种转换和给定的有效输入。完整本地 P9、预处理、编译、链接、仓库程序／脚本、Graphviz、QEMU、实机及真实 I/O 的状态均为 `NOT_RUN`。[结构化事实](facts-and-boundaries.yaml) · [有界路径图](kernel-hex-grouped-format-paths.dot) · [延后事项](deferred-findings.yaml)
