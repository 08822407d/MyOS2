---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-HEX-GROUPED-FORMAT-169
record_type: independent_mainline_review
produced_by: MYOS2-A-X14 / gpt-6.2-astra（客户端）
model_per_owner: gpt-6.2-astra / max
independent_reviewer: MYOS2-A-X14b / MYOS2-LEAD-002-CODEX-REVIEW-169
reviewer_client: gpt-6.2-astra / max
author: MYOS2-A-X14a / MYOS2-LEAD-002-CODEX-EXEC-33
backend_attestation: UNATTESTED
date: '2026-12-01'
date_timezone: Asia/Shanghai
phase: 2
source_pin_short12: a039d9803ade
reviewed_commit_short12: aaf492aaacbd
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
R168-01: CLOSED
D00: [R169-01]
author_P6: 45/45/0
independent_recheck_P6: 45/45/0
new_review_P6: 0/0/0
actual_exec_G04: PASS
lead_writeback_at_snapshot: PENDING_POST_PUBLICATION
full_local_P9: NOT_RUN
---

# 第169批主线裁定

**主线接收十二个给定案例的输出、返回值及有界写入历史。正式六件局部退回 `R169-01`；前一批的七项引文补正全部通过，`R168-01` 结案。** 本文末尾附 X14b 实际交回的完整独审意见。其原始 UTF-8 字节的 SHA-256 短12 为 `1c8be2d1902b`。[冻结的作者六件](https://github.com/08822407d/MyOS2/tree/aaf492aaacbd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hex-grouped-format-169) · [唯一作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7303127709)

X14a 完成内容及作者自检，X14 逐字节发表。作者在发表后亲核固定 Git 和保存的 GitHub 响应并交回 `READY_FOR_MAINLINE_REVIEW / STOP_WRITING`，X14b 随后于独立上下文读源重建。X14 提取已发表的全件，另核 45 个正式窗、19 个普通定位和七项旧案补正的 Markdown／YAML／固定 Git 字节，核十二行的模型写入、最终像、23 处分组值，以及 DOT 与 facts 的 41 个节点和 69 条边。该机械相等性与 X14b 对边语义的判断分开归属。

### 旧案判闭

E014–E018 配置短片段的原文及机器 quote 均已补回。S08 的前导 TAB 和 S04 的 H294–295 两行与固定源吻合。七项 `supersedes` 指向 168 固定原件。168 当轮 `RETURN_DOCUMENTATION` 作为历史保留，退回项在本次判闭。旧 evidence 末行缺 LF 继续作为独立非阻断提示，原 P6 与作者发表记录保持原归属。

### 169 局部退回及消费边界

1. D169_02 的 helper 最后按下标 17 写 NUL，然后整数 `lx` 增至 18。这行没有格式化器的 `end`。消费正文表和 facts 时应取最大整数游标 18、最大实际形成的输出指针偏移 17、最大实际写偏移 17。返回 17，最终可见文本与给定模型相符。
2. `hex_asc_hi/lo` 提供字符值，`__ismask` 提供分类位。把这两类宏登记为 OUT 的写者会误导写点查询。应将数据／条件流接到 helper 的赋值，再从实际赋值点记 OUT 写边。逐事件的字节值与顺序仍可消费。
3. 两个无长度资格的数值格式将 `decoder_qualifier` 保存为 YAML 字符串 `'0'`。源变量初始化为数值零，`ll` 分支记为 `L`。在上述退回中一并澄清机器表示。

主线将前两项合记 `CORE-KERNEL-HEX-GROUPED-FORMAT-169::R169-01`，第三项随包澄清。该项当前 `OPEN`，限定相应指针字段和图边作为机器查询输入的使用。补正随 170 新六件交付，旧六件冻结。170 作者仅可提交补正，关闭须由后续主线在独审基础上裁定。[170 合同](../240-kernel-byteorder-24-48-contract.md)

### 发表核验

父任务在固定提交、活动 exec 和 API Blob 三路读回全部 244396 字节，一提交六新增，原 2338 个非树对象逐项保持。PR17 唯一新评论为作者回执；原两 PR 正文、历史评论四字段、reviews 和行评已核。独审核过保存的六件、树和分页原始响应。后置开放 PR 总列表在当时由父任务联网核对，独审所见的是主线结论和两个 PR 的明细。本文的主线发表 G04 在写后另行核验。[同轮检查点](../checkpoints/2026-12-01-grouphex169-reviewed-byteorder170.md)

### 独审原件

以下从原报告标题起至文件末尾为 X14b 的原文。

# MyOS2 第 169 批独立验收建议

**给 X14 主线。169 的十二行输出及返回语义建议按 `PASS_BOUNDED_SOURCE_MODEL` 消费，冻结六件的正式交付建议 `RETURN_DOCUMENTATION`，范围限于本报告第二节。168 的 `R168-01` 七段均已补齐，建议主线现在判闭。**

| 项目 | 本席意见 | 可消费范围 |
| --- | --- | --- |
| 169 三专题与十二行 | 给定条件内通过，D169_02 有一项指针字段订正 | 23 次取值、23 次格式化、396 次 OUT 写、十二个最终像及返回值 |
| 169 正式证据 | P1＝0，原交付正式窗复核 P6＝45/45/0 | 固定定义内的逐字引文，普通定位另计 |
| 169 图与结构化事实 | 41 个节点、69 条带类型边跨件相等，两条边的写入归属需订正 | 可按本报告解释消费值流和控制流，机器写点分析须排除有误两边 |
| 169 发表一致性 | `PASS`，限父任务留存的发表时点快照 | 一提交六新增、一条作者回执、所有旧非树对象和讨论四字段按下文核验 |
| 168 局部文档退回 | 七项分别满足关闭条件 | 七段均为普通引文，旧 167/168 原件、历史裁定及原 P6 各按原归属 |
| 后台与运行 | 后台型号、强度 `UNATTESTED`，完整 P9 及项目运行 `NOT_RUN` | 本人完成的是有界静态重建 |

## 一、身份、固定对象与方法

审阅者为 **MYOS2-A-X14b 独立验收**，canonical `MYOS2-LEAD-002-CODEX-REVIEW-169`，日期 2026-12-01，Asia/Shanghai。要求和本次客户端所选均为最尖端档 **gpt-6.2-astra / Max**。本席会话的本机 `turn_context` 记录 `model=gpt-6.2-astra`、`effort=max`。服务端实际执行型号与实际推理强度均 `UNATTESTED`。本席未参与 238 合同设计、作者分析或六件成稿修订，自行读源、制定核对方法并作判断。与作者同属 GPT 系列。X14a／CODEX-EXEC-33 是内容作者，其成品申报客户端 Sol／Max。X14 是唯一远端发布者和主线裁定者。

本席接收 239、收据、238 及本次专项指令。读写位置以 `/home/cheyh/projs/myos2-x14-local` 为根。下文 `K/` 展开为 `agent-workspace/lead/MYOS2-LEAD-002/`，固定在 `lead@ba933ff28b44`。`S/` 展开为 `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hex-grouped-format-169/`，固定在 `exec@aaf492aaacbd`。六件简称“正文”“事实”“图”“证据”“延期”分别指下表的主报告、facts YAML、DOT、evidence、deferred。固定源均为 `source-time@a039d9803ade`。Git 主对象库为根下 `repository`，实读并核对 `lead`、`exec`、`source-time`，直接 master 对照 `source-master@e8e60cd19540`。出发目录未作为证据基线。

| 冻结六件 | Git Blob 短12 | 字节 | LF |
| --- | --- | --- | --- |
| `MANIFEST.md` | `0d15accfa20d` | 22076 | 366 |
| `kernel-hex-grouped-format.md` | `4464711bcdd8` | 12556 | 100 |
| `facts-and-boundaries.yaml` | `667109dead37` | 148096 | 4560 |
| `kernel-hex-grouped-format-paths.dot` | `6fb38eec4c5f` | 11276 | 139 |
| `deferred-findings.yaml` | `28ae605897fb` | 9136 | 198 |
| `evidence.md` | `f72d67511ffb` | 41256 | 1014 |

六件合计 **244396 字节、6377 LF、0 CR**，每件以 LF 收尾。本席全件读取固定 Git 字节，读报告与 DOT，将完整 YAML 和 Markdown 证据分区解析到末尾。先从 238 提取各行输入的 len、rowsize、输入组宽、B 和 ASCII 开关，再按源文独算组值、字符、每次写入和出口。整数按各字节的位权求和，十六进制文本另从反序字节生成，两条结果逐组对照。再将结果与合同端点、六件成品逐项对照。发表检查独立读取父任务留存的原始响应。

## 二、需要主线处理的具体偏差

**1．D169_02 对实际形成的最大 OUT 指针多计 1，建议局部文档退回。** 238 §4 L104–106 要求区分许可长度、最终 `lx`、指针位置及真实对象。事实 L2602–2605 载明零次格式化，L2624–2639 却将 `max_out_pointer_offset_including_end` 记为 18。正文 L75、L77 定义该列，L90 相应写为 `18/18`。H L136 的 `lx` 是整数，H L192–206 的逐字节分支在 `lx=17` 时未通过尾空格门，H L225–228 以旧下标写 `OUT[17]`，再将整数增到 18。该行没有进入 V L2651–2652，因而没有形成格式化器的 `end=OUT+B`。最大整数游标为 **18**，实际形成的最大输出指针偏移为 **17**，最大物理写偏移为 **17**。该行许可边界数字仍为 18。若计算者想额外统计“数学上的许可边界”，可以得到 18，但该指标不能作为实际形成指针的证据。消费值应为 **18/17**。该订正不改变可见文本、返回 17、NUL@17、18 次写或真实对象内的判断。[169 事实字段](https://github.com/08822407d/MyOS2/blob/aaf492aaacbd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hex-grouped-format-169/facts-and-boundaries.yaml#L2624-L2639) · [固定 helper](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/hexdump.c#L192-L228)

**2．两条机器可读的 `DATA_WRITE` 边将 OUT 写入归到了宏。** 图 L40、L47 的节点是 `hex_asc_hi/lo` 与 `__ismask`，图 L118、L131 和事实 L2994–2997、L3046–3049 从这两个节点直接标出 OUT 写入。定点回源，`hex.h` L7–9 只从字符表取高、低位字符，写入点是 H L197、L200 的赋值。C L23、L30、L37 取表项并判真，写入点是 H L220 的三目表达式赋值，真时写原字节 `ch`。例如 `0x47` 的表项是 `0x01`，条件为真且实际写字节 `0x47`。图可以表示上述值或条件参与赋值。若将带类型边直接用于写点查询，会得到两个错误写者。建议将这两步的数据/条件来源和 helper 的写入点分明表示。九条 `DATA_WRITE` 中这两条需要此限定。逐事件事实表中标量高低位、ASCII 及 NUL 的具体字节序列可继续消费。[冻结图](https://github.com/08822407d/MyOS2/blob/aaf492aaacbd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hex-grouped-format-169/kernel-hex-grouped-format-paths.dot#L117-L132) · [分类宏](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/ctype.h#L23-L37)

**3．机器表里“无资格”的编码有歧义，建议随文澄清。** 事实 L167、L202 在 `decoder_qualifier` 中保存 YAML 字符串 `'0'`。V L2503–2516 初始化的是数值零，两个无资格的 `x` 都不会改写它。按字符消费时，字符串里的数码 0 是 `0x30`，源码该变量是 `0x00`。作为文字化枚举名时可理解为“无资格”，宜明确编码。作为 C 变量值时应读数值 0。相比之下 L237 对 `ll` 记为 `L` 与源文一致。两行 `source_qualifier`、UINT 分派及实际取参已经正确，本项单独不阻断技术结论。[解码源文](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L2501-L2516)

建议 X14 对 169 将前两处记为同一局部文档退回的具体范围，第三处作从属澄清。给机器消费者的指针字段和写者边在冻结成品里均可直接取到错误值，故本席未建议对六件整体直接签 `PASS_PENDING_LOCAL`。引文、数值事件、已合格项及旧案补正各自成立。正式事项编号与发表决定留给 X14。

## 三、源码模型与三个专题

| 代号 | 固定 time 路径 | Git Blob 短12 | 本席用于推导的源范围 |
| --- | --- | --- | --- |
| H | `mykernel/lib/digit/hexdump.c` | `44e5a2adf92a` | 全件 L1–295，helper 完整定义 L130–229 |
| U | `mykernel/include/linux/kernel/asm-generic/unaligned.h` | `7afeb6f4eb15` | 宏 L12–15、L22 及其上下文 |
| V | `mykernel/lib/printf/vsprintf.c` | `7a3786ed49c0` | `skip_atoi` L150–159，flags L321–327，spec L355–361，`number` L367–484，`widen_string` L526–544，`string_nocheck` L547–563，两个地址检查及 `string` L604–637，`format_decode` L2416–2592，`vsnprintf` L2640–2791，`snprintf` L2837–2847，所列函数均读完整定义 |
| L | `mykernel/include/linux/kernel/log2.h` | `2a356cdf8877` | `is_power_of_2` L38–41 |
| C | `mykernel/include/linux/kernel/ctype.h` | `52d748164a42` | L12–46、L68–70，含 `isdigit`、`_tolower` 完整定义及分类宏 |
| T | `mykernel/lib/ctype.c` | `cc61818186e2` | 解析固定 `_ctype` 数组 256 项，逐项使用 L20–24 覆盖的本批输入值 |
| F | `mykernel/scripts/options_flags.cmake` | `6019436417ad` | 全件 L1–85，源码末行无 LF |

**A．给定对象与分组取值。** 每行重新建立全 `0x7e` 的 `char OUT[131]`。可写下标为 `[0,B)`。输入为互不别名、同时存活且至少 8 字节对齐的 `IN[k]=0x41+k`，长度恰为本行 len。模型选 ASCII、小端、8 位 byte、32 位 int、64 位 long/size_t/指针，u8/u16/u32/u64 分别取 unsigned char、unsigned short、unsigned int、unsigned long long。H L140–151 先归一 rowsize、截 len，再核非零幂二且不大于 8、可整除。十二行均不需改 rowsize 或截 len，D169_02 因 `6%4` 非零回退至 1。令有效宽度 g，则组数 `len/g`，ASCII 起列 `2×rowsize+rowsize/g+1`。全部 B、len 正数。

在 H L159–191，`ptrN+j` 的字节跨度为 `[g×j,g×(j+1))`。U L12–15、22 以 `typeof(*(ptr))` 选择成员类型，读 packed 成员 `x`。条件模型中三个指针分别指向 const u16/u32/u64。没有组内换序操作，小端整数按 `Σ IN[g×j+i]×256^i` 独算。g=2 的两值 `4241,4443`，g=4 的两值 `44434241,48474645`，g=8 按输入可依次得到 `4847464544434241,504f4e4d4c4b4a49,5857565554535251,605f5e5d5c5b5a59`。B169_01 的第二个潜在组没有到达。23 次是宏求值实例，未据此认定 23 个函数调用、固定硬件载入顺序或现实非对齐能力。

**B．固定实现的文本格式与变参。**

| g | 格式 | s/数值所耗格式字节 | 宽/精度 | 提升后的数值实参 → 实际 va_arg |
| --- | --- | --- | --- | --- |
| 2 | `%s%4.4x` | 2/5 | 4/4 | unsigned short → int，取 unsigned int |
| 4 | `%s%8.8x` | 2/5 | 8/8 | unsigned int，取 unsigned int |
| 8 | `%s%16.16llx` | 2/9 | 16/16 | unsigned long long，取 long long，再赋给 unsigned long long |

V L2842–2846 设立并转交 `va_list`，清理后返回 `vsnprintf` 的结果。V L2416–2592 对两个转换分别返回已消费的格式长度，同时通过 spec 出参设置字段。第一项 `%s` 的宽和精度均为 −1，字面量 `""` 或 `" "` 从 char 数组衰变为 `char *`，按该类型读取，再传给 `const char *` 形参。给定地址非空，通过低地址和错误值筛查且可读至 NUL。`check_pointer_msg` 返回 NULL，`check_pointer` 返回整数 0，正常路径不改其 `char **` 出参。首组只读字面量 NUL，后续组读空格和 NUL。`widen_string` 在长度 0 或 1、宽 −1 时早返原游标。V L526–563、L604–637、L2709–2711。

无资格 `x` 选 UINT，`ll` 变为内部 `L`，选 LONG_LONG。g=2、8 依赖对应有符号/无符号及该值在两型均可表示，g=4 直接类型相容。组 8 的最大值 `0x605f5e5d5c5b5a59` 小于 `LLONG_MAX`。宽度和精度分别由 `skip_atoi` 求出。例如解析 16 的第二位时，先算 10，再加 ASCII 54 得 64，再减 48 得 16。小写 x 设置 `SMALL=0x20`、base 16。V L367–484 将 `hex_asc_upper[低四位] | 0x20` 依次置入 24 字节 tmp，右移四位，逆序向 OUT 送出。所给最高半字节都非零，恰有 4、8 或 16 个数字，没有写正负号、备选前缀、额外空格或精度补零。没有扩展到系统 libc 或所有 C ABI。

每次 `start=OUT+lx`、余量 `B-lx`，V L2648–2657 在本批正余量 1 至 102 时建立 `end=OUT+B`。每个字符只在游标小于 end 时落笔，游标对被抑制的字符仍推进。V L2781–2789 将终止写至 `str` 或 `end[-1]`，返回 `str-start`，不含终止符。H 的 `ret >= B-lx` 在 `lx += ret` 前检查，等号即截断，外层保持旧 lx。以 B169_02 的第二次调用为例，位置 4 的三个事件依次为第一个 formatter 的 NUL、第二个 formatter 的空格、第二个 formatter 的 NUL，四个数字写被抑制。最终可见四字节，第二次逻辑需求 5、游标抵达 9，helper 返回全行需求 9。这条真实对象模型允许该游标在许可界外仍处于 OUT 内。

**C．ASCII 与标量回退。** H L211–220 在每次补空和每次读下一个 ASCII 字节前分别检查 `B < lx+2`。分类的实际表项是 A–F 为 `0x41`，G–Z 为 `0x01`，余下 `0x5b..0x60` 为 `0x10`。63 次读均通过 `isascii`，与 isprint 掩码 `0x97` 得非零，所以输出原字节。C169_01 在首个补空门失败，C169_02 在首个 ASCII 读前失败，C169_03 在 P 前停止，C169_04 读完 P。D169_01 到反引号 `0x60`。D169_02 逐字节读六次，依次尝试十六进制高位、低位、空格三种写。第六字节的高低位写至 15、16，尾空格门需要 B≥19，实际 B=18，循环后的 `lx--` 未执行。

H L222–228 的 `nil` 写 `OUT[lx]=0` 后返原 lx。`overflow2` 写旧 lx 处 NUL 并使整数 lx 加一，随后落入 `overflow1`。后者按 `ascii_column+len` 或 `(2g+1)×ngroups−1` 返回完整需求，本身没有附加 NUL 写。分组三个截断行的 NUL 都由 formatter 留下。以上语义将源码中的写和推进拆开核对。

## 四、十二行独立结果

“最大游标”涵盖 helper 整数 lx 及 formatter 输出游标。“形成指针”仅计源表达式实际形成的 OUT 相对指针，含已调用 formatter 的 end。重写指该行先前写过的同一偏移，含同值重复写。表中 D169_02 已列本席订正值。len 和 rowsize 取自 238，长度均按字节计。

| 案例 | len/row，g 入→有效 | B，ASCII | 组数/起列 | 组调用，补空/读字节 | 出口 | 返回/NUL/最终 lx | 最大游标/形成指针 | OUT 写/重写/NUL 写 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| A169_01 | 4/16，2→2 | 10，关 | 2/41 | 2，0/0 | `nil` | 9/9/9 | 9/10 | 12/2/3 |
| A169_02 | 8/16，4→4 | 18，关 | 2/37 | 2，0/0 | `nil` | 17/17/17 | 17/18 | 20/2/3 |
| A169_03 | 16/16，8→8 | 34，关 | 2/35 | 2，0/0 | `nil` | 33/33/33 | 33/34 | 36/2/3 |
| B169_01 | 4/16，2→2 | 4，关 | 2/41 | 1，0/0 | `overflow1` | 9/3/0 | 4/4 | 5/1/1 |
| B169_02 | 4/16，2→2 | 5，关 | 2/41 | 2，0/0 | `overflow1` | 9/4/4 | 9/9 | 7/2/2 |
| B169_03 | 4/16，2→2 | 9，关 | 2/41 | 2，0/0 | `overflow1` | 9/8/4 | 9/9 | 11/2/2 |
| C169_01 | 16/16，8→8 | 34，开 | 2/35 | 2，0/0 | `overflow2` | 51/33/34 | 34/34 | 36/2/3 |
| C169_02 | 16/16，8→8 | 36，开 | 2/35 | 2，2/0 | `overflow2` | 51/35/36 | 36/36 | 38/2/3 |
| C169_03 | 16/16，8→8 | 51，开 | 2/35 | 2，2/15 | `overflow2` | 51/50/51 | 51/51 | 53/2/3 |
| C169_04 | 16/16，8→8 | 52，开 | 2/35 | 2，2/16 | `nil` | 51/51/51 | 51/52 | 54/2/3 |
| D169_01 | 32/32，8→8 | 102，开 | 4/69 | 4，2/32 | `nil` | 101/101/101 | 101/102 | 106/4/5 |
| D169_02 | 6/16，4→1 | 18，关 | 6/49 | 0，0/0 | `overflow2` | 17/17/18 | 18/17 | 18/0/1 |

每个五元组依次是 **起点/本次许可余量/formatter 返回/本次 NUL 偏移/调用门后的 helper lx**。文本按 JSON 转义，`\u0020` 为一个保留的尾空格，`\\` 为一个反斜杠，`\u0060` 为一个反引号。每行将以下字符按 ASCII 编码，随后附一个 00，其余至偏移 130 填 7e，即可唯一重建该行最终 131 字节。

| 案例 | 各调用的五个数，按真正的循环顺序 | 最终可见字符，ASCII 末端见注 |
| --- | --- | --- |
| A169_01 | `0/10/4/4/4`，`4/6/5/9/9` | `"4241 4443"` |
| A169_02 | `0/18/8/8/8`，`8/10/9/17/17` | `"44434241 48474645"` |
| A169_03 | `0/34/16/16/16`，`16/18/17/33/33` | `"4847464544434241 504f4e4d4c4b4a49"` |
| B169_01 | `0/4/4/3/0` | `"424"` |
| B169_02 | `0/5/4/4/4`，`4/1/5/4/4` | `"4241"` |
| B169_03 | `0/9/4/4/4`，`4/5/5/8/4` | `"4241 444"` |
| C169_01 | `0/34/16/16/16`，`16/18/17/33/33` | `"4847464544434241 504f4e4d4c4b4a49"` |
| C169_02 | `0/36/16/16/16`，`16/20/17/33/33` | `"4847464544434241 504f4e4d4c4b4a49\u0020\u0020"` |
| C169_03 | `0/51/16/16/16`，`16/35/17/33/33` | `"4847464544434241 504f4e4d4c4b4a49  ABCDEFGHIJKLMNO"` |
| C169_04 | `0/52/16/16/16`，`16/36/17/33/33` | `"4847464544434241 504f4e4d4c4b4a49  ABCDEFGHIJKLMNOP"` |
| D169_01 | `0/102/16/16/16`，`16/86/17/33/33`，`33/69/17/50/50`，`50/52/17/67/67` | `"4847464544434241 504f4e4d4c4b4a49 5857565554535251 605f5e5d5c5b5a59  ABCDEFGHIJKLMNOPQRSTUVWXYZ[\\]^_\u0060"` |
| D169_02 | 0 次 | `"41 42 43 44 45 46"` |

逐事件核了写入序号、目的偏移、旧值、新值、是否覆盖及来源。逐调用核了组跨度、值、实参/取参类型、局部 tmp、许可门与终止位置。按事实 L251、427、611、811、926、1101、1280、1482、1689、1927、2164、2585 的十二条记录核对。23 次分组取值和 23 次 `snprintf`，总计 **396 次 OUT 写，其中 23 次重写、32 次 NUL 写**。另有 8 次 ASCII 补空、63 次 ASCII 输入读和 63 次分类表读，以及 6 次标量输入读。按出口计 5 次 nil、3 次 overflow1、4 次 overflow2。各行 `OUT[B..130]` 及 NUL 后缀全为 7e。全组最大形成的相对指针为 102，最大实际写下标为 101，均在 131 字节对象内。

## 五、实际正式窗、普通引文、图与 P1/P6

从提交中的六个 Blob 扫原始正式标签，再将所得章节与 238 L125–172 的表相对照。每窗按真实路径和符号查完整函数/宏，核 1–5 行的实际边界、固定 Blob、Markdown 围栏原文、反序列化的 YAML quote、字节数、行首 TAB、空行、片段尾 LF 和源 EOF。45 个标签均在证据 L46–560 的正式区。事实从 L3078 起。按 H/U/V/L/C 分别 13/2/26/1/3 窗，17 个不同定义。各组实际复核如下。

| 源/符号 | 正式窗及固定源行号 |
| --- | --- |
| H `hex_dump_to_buffer` | G001 145–148，G002 150–154，G003 163–167，G004 168–169，G005 174–178，G006 179–180，G007 185–189，G008 190–191，G009 199–203，G010 211–215，G011 216–220，G012 222–226，G013 227–228 |
| U `__get_unaligned_t` | G014 12–15 |
| U `get_unaligned` | G015 22 |
| V `snprintf` | G016 2842–2846 |
| V `vsnprintf` | G017 2651–2652，G018 2709–2711，G019 2739–2741，G020 2772–2776，G021 2781–2785，G022 2788–2789 |
| V `format_decode` | G023 2475–2478，G024 2487–2491，G025 2507–2511，G026 2525–2527，G027 2542–2544，G028 2546–2548，G029 2571–2572，G030 2586–2589 |
| V `number` | G031 413–417，G032 471–475 |
| V `string` | G033 633–636 |
| V `string_nocheck` | G034 553–557，G035 558–562 |
| V `widen_string` | G036 530–531 |
| V `check_pointer` | G037 620–624，G038 626 |
| V `check_pointer_msg` | G039 606–610，G040 612 |
| V `skip_atoi` | G041 154–156 |
| L `is_power_of_2` | G042 40 |
| C `isascii` | G043 37 |
| C `isprint` | G044 30 |
| C `__ismask` | G045 23 |

原作者宣告 P1＝0、P6＝45/45/0。本席对六件全部原始字节另扫 40 位十六进制标识，**P1＝0**。唯一作者评论正文也为 0 命中。本席对 U/V 等完整定义内的 45 个正式窗另核，**P6＝45/45/0**（标签/逐字确认/降级）。本报告另扫 P1＝0，新增正式窗 **0/0/0**。19 项普通引文与七段旧案补正均未加入该计数。

| 普通项 | 固定 time 路径或代号 | Blob 短12 | 源行 | 核对内容 |
| --- | --- | --- | --- | --- |
| O01 | H | `44e5a2adf92a` | 130–132 | 活动函数签名及 linebuf 许可长度 |
| O02 | H | `44e5a2adf92a` | 1–20 | include 和十六进制字符表 |
| O03 | `mykernel/include/linux/kernel/kernel.h` | `427f61c87a95` | 210–213 | 活动 snprintf 和 vsnprintf 声明 |
| O04 | `mykernel/include/uapi/asm-generic/int-ll64.h` | `14802a5ae5f4` | 20–34 | 基础 __u* typedef 的候选背景 |
| O05 | `mykernel/include/uapi/linux/types.h` | `a4b78ee2a072` | 1–6 | UAPI types 的同名 include 文本 |
| O06 | `mykernel/include/linux/kernel/types.h` | `ef531baa8317` | 1–8 | 内核 types 到 UAPI 的头文件文本 |
| O07 | `mykernel/include/linux/kernel/types.h` | `ef531baa8317` | 69–82 | size_t 与 ptrdiff_t 在内核头中的条件 typedef |
| O08 | `mykernel/include/linux/kernel/asm-generic/int-ll64.h` | `101d49bbd30f` | 8–21 | 同名内核头到 UAPI typedef 的候选别名链 |
| O09 | T | `cc61818186e2` | 20–24 | 实际表项覆盖 0x41 至 0x60 |
| O10 | C | `52d748164a42` | 12–21 | ctype 类别位和表声明 |
| O11 | V | `7a3786ed49c0` | 321–327 | formatter 旗标数值 |
| O12 | V | `7a3786ed49c0` | 355–361 | printf_spec 规格字段 |
| O13 | `mykernel/include/linux/lib/stdarg.h` | `9a5ad455ce16` | 5–9 | 变参宏的源码候选入口 |
| O14 | `mykernel/include/linux/compiler/compiler_attributes.h` | `84864767a56a` | 285 | packed 的属性定义 |
| O15 | `mykernel/include/linux/kernel/hex.h` | `595df1c69486` | 5–9 | 有效 group=1 时所选高低半字节宏 |
| O16 | `mykernel/include/linux/kernel/kernel.h` | `427f61c87a95` | 35–38 | kernel.h 里的 hex.h include |
| O17 | `mykernel/include/linux/kernel/err.h` | `7cef4a3857f9` | 15–20 | 地址筛查所见 IS_ERR_VALUE 定义文本 |
| O18 | `mykernel/include/linux/kernel/asm-generic/bug.h` | `82c62cfc07a3` | 113 | CONFIG_BUG 条件背景下所见容量前置门宏 |
| O19 | F | `6019436417ad` | 1–85 | 固定配置文本，保留全件 EOF 状态 |

O19 的 F 末行无终止 LF，围栏闭合前的 Markdown 排版换行可由其元数据区别，YAML quote 与固定文件的 2658 字节完全一致。O03 说明所读声明文本，O04–O08 只支持所读头文件与条件类型链。O18 位于 `CONFIG_BUG` 条件文本内。这些引文不授予预处理选择或真实构建结论。

图用文本解析，不运行 Graphviz。按 `(ID,标签,节点种类)` 对 41 节点，按 `(起点,终点,标签,边类型)` 对 69 边含重数，并核所有端点存在。事实 L2675–3077 与图的集合一致。类型计数为控制 19、直接调用 14、返回数据 13、表达式数据 5、宏展开 4、条件绑定 4、数据写 9、短路控制 1。`get_unaligned` 属宏，`is_power_of_2`、`isdigit`、`_tolower` 属函数。解码返回长度和改写 spec、地址筛查返回整数和可能改写 buf 的侧路在图中可区别。图的实际写者限制见第二节。计数相等只回答了跨件一致性。

## 六、R168-01 的七项独立判定

基准 `5d08046a99f2` 下的 `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-print-hex-dump-wrapper-168/`。旧 evidence Blob `50869b4cad44`，旧 facts Blob `48ac385d8228`。回看旧证据 L178–215、L269–275、L317–328 与旧 facts 对应条目，同 237a、168 主审 L64–92、238 L41–52 对读。核了每项 `qualified_id`、旧文件、标题行、旧源范围、目标新条目和 `supersedes`。延期 L24–102 对应七条映射和作者的待主线判闭状态。

| 旧项 | 固定源物理行 | 字节/行首 TAB 数 | 旧 evidence 标题行 | 169 evidence / facts 起始行 | 建议 |
| --- | --- | --- | --- | --- | --- |
| E014 | F 39–43 | 152/4 | 178 | 923 / 4374 | 可关闭 |
| E015 | F 47–51 | 82/4 | 186 | 937 / 4400 | 可关闭 |
| E016 | F 58–62 | 172/4 | 194 | 951 / 4425 | 可关闭 |
| E017 | F 63–67 | 137/5 | 202 | 965 / 4451 | 可关闭 |
| E018 | F 68–70 | 54/2 | 210 | 979 / 4476 | 可关闭 |
| S08 | F 52 | 11/1 | 317 | 991 / 4501 | 可关闭 |
| S04 | H 294–295 | 33/0 | 269 | 1001 / 4526 | 可关闭 |

E014–E018 原围栏为字面占位，旧机器条目缺 quote，五段新的人读/机读均逐字等于 F。S08 原人读/机读丢行首 TAB，新段为 TAB 后跟 `# -Wextra` 并以 LF 收尾。S04 原 L295 单行正文已正确，旧说明所指 L294–295 只列了一行。新段补回 L294 的闭花括号，随后 L295 是函数外的导出宏调用。以上 **641 字节、26 行、20 行以 TAB 开头**，七段均以 LF 终止。六段 F 都早于源 EOF，S04 到达 H 的有 LF 的 EOF。七条修正均为同一旧事项的普通定位，建议 X14 在主线结案。作者在 169 留下 `READY_FOR_MAINLINE_REVIEW`、`mainline_close=PENDING` 符合当时职责。

**168 末尾 LF 的独立提示。** 旧 `evidence.md` 实测 9630 字节、345 个 LF、346 个物理文本行，末行没有终止 LF。该提示位于 239 收据 L87 和 169 延期 L180–187，处在上述七条及 D00 之外。旧 168 的形式裁定 `RETURN_DOCUMENTATION`、技术裁定 `PASS_BOUNDED_SOURCE_MODEL` 和原正式 P6＝12/12/0 均作为当时历史记录保留。167 原裁定 `PASS_PENDING_LOCAL / PASS_BOUNDED_SOURCE_MODEL`、P6＝46/46/0、D00 为空。本次没有重算两批的历史 P6 或案例。

历史 92 主审 `5688483f88c7` L68–104、L147–169 给出逐阶段算术、变参值域和物理覆盖的消费限制。93 主审 `631d8f126338` L98–153 区分许可 end 与实际对象、表项与类别常量、返回值与出参。167 主审 `8ddf9a20ef6c` L43–99 支持容量门和需求长度区分。168 主审 `f195ed5f45a3` L94–126 中 OFFSET 示例 `00000000/00000010/00000020` 只表示格式意图。`unsigned char[131]` 向 `char *` 固定形参传递、`%p/%.8x/%s` 的实际类型、所读空 `EXPORT_SYMBOL`、所读头中注释的两个原型仍按原候选消费。可回源 H L269、L278–295，`mykernel/include/linux/kernel/export.h` L5–8（`139abb47cb01`），`mykernel/include/linux/debug/printk.h` L109–111、L228–239（`def2a49f2b8f`）。缺实译诊断、最终符号或实际日志的分类随旧裁定保留。

## 七、作者声明与发表一致性

作者在 MANIFEST L70–109、L173–230 报本人加载和自检，并冻结发表前待核状态。唯一作者回执声明 `mainline_acceptance=PENDING`、`actual_G04=PENDING_POST_PUBLICATION`。父任务本机 `snapshots/round-169/state.json` 的 `exec_G04` 于 14:40:33 记 PASS，`author_final_readback` 于 14:43:05 记作者已回读、`READY_FOR_MAINLINE_REVIEW`、`STOP_WRITING`。这些是有归属的状态记录。本席没有旁证作者私下每一步操作或后台进程。作者选择与归属分别见成品、239 和实际唯一回执。[发表回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7303127709)

**本席独立检查了已留存响应的内容。** 逐项读取根下 `snapshots/round-169/before-exec/` 与 `after-exec/`，后者对象在 `objects/`。表中时刻均为上海时间，2026-12-01，发表前响应记录时刻 14:38:44，发表后元数据 14:40:08，对象 14:40:20。实际作者评论创建与更新均为 **14:39:44**。独审期间无远端请求，结论截止这些固定快照。

- 本机 `git rev-list`、`diff-tree` 及后置 `commit.json`、`compare.json` 确认 `aaf492aaacbd` 唯一父为 `5d08046a99f2`，ahead 1、behind 0，一提交六新增，目录和文件名与 238 完全相符。逐件比较固定 Contents、活动分支 Contents、GitHub Blob 的解码字节、本地 Git Blob 和 exec 工作树，全部相等。重新计算 Git Blob 身份与尺寸相符。
- 对五个未截断的递归树全量重建本地树。总条目/非树为旧 exec **2746/2338**、新 exec **2753/2344**、lead **2138/1896**、time **1280/1107**、direct master **1373/1171**。逐路径、mode、type、OID、size 比对，旧 exec 2338 项全部原样保留。内含 167 六件、167 接续一件、168 六件。新增的第七个树条目是承载六件的新目录。lead、time、master 前后 ref 相同。新 exec 符合唯一预期变化。
- PR16/17 均为 open、未合并，16 ready、17 draft。head 分支分别为 `agent/MYOS2-LEAD-002`、`claude/dazzling-cori-q0dnyt`，head 短12分别 `ba933ff28b44`、`aaf492aaacbd`。base 分支均为 master，缓存 base 元数据 `de3bb1df906a`，直接 master `e8e60cd19540`。逐字核标题和正文，正文 UTF-16 码元分别 65532/65507，FNV1a64 分别 `3c8e3dd980873053`/`e242a2cbaab799f2`。
- PR16 会话评论分页 6/0，PR17 从 100/100/100/39/0 到 100/100/100/40/0，当前各有 6/340 个唯一 ID。老评论的 ID、正文、创建、更新时间按页顺序逐条相等。以四字段数组紧凑 JSON、UTF-16 码元重算 FNV1a64，PR16 保持 `540c26dca20909cd`，PR17 原 339 条为 `1079818bb5e63c7a`，现 340 条为 `ed3a95c83f4fbf72`。两 PR 审查分页分别 1/0、30/0，行内评论均单空页，前后记录相等。
- 从 239 原台账及迁移增量重构当前 PR17 标记，**122 正项各仅在指定真实 ID 出现一次，65 负项零命中**。原 EXEC-32 的 169 作者标记保持零。新增 EXEC-33 标记只在 7303127709 命中。直接评论、分页末条、请求和响应正文一致。逐条直接回读与分页比对的 8 个 ID 为 7271441413、7272499843、7274909958、7277628797、7285387122、7285399157、7299401553、7303127709。当时未来的 169 主审及 D00_168_CLOSED 标记均为零。
- 发表时点已留存的对象、这两个 PR 及评论足以支持上述发表一致性。G00 的 `open-prs.json` 原始列表列 16 和 17。发表后两张 PR 明细及父任务汇总均在，`after-exec/` 未单独保存开放 PR 总列表的两页原始响应。因此“该时点全仓仅两条开放 PR”按父任务结果注明来源，本席未从后置总列表原页再证明其穷尽性。

## 八、本人加载账与未证边界

收到 239 五件、实际收据、238 合同、启动词和历史裁定后，本席按 `snapshots/guidance/reading-ranges.json` 分段读取固定正文，完成 16 份 MyOS2 项目规范及 Mne 本任务范围。共用版为 `1.1-r10.359`，合本 `snapshots/guidance/review-kit/FULL-RULES.md` L1–572 的十五份正文均已实读。项目采用来自本项目工作令。MA 的 `1.1-r10.359` 项目采用范围与其内部建设版本分列。共用条文编号为 01–14、16，本次未启用项目自选的 15。profiles 为 project required、MA required、Mne guidance no、Mne receive task_local_only、Mne naming required。后续实际收据 L84–90 的角色和模型选择覆盖旧启动材料。作者及父任务的个人已读账归其本人。

下表为本席直接读取的原文范围。K 的展开见第一节，`MA-R/` 在 MA 固定根中展开为 `reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/`。MA 与 Mne 原件的本地路径和固定外仓提交由 `snapshots/guidance/sources.json`/`reading-ranges.json` 定位。包内三件路径自 `snapshots/guidance/review-kit/` 起算。复算每一源件的整份 SHA-256、Git Blob 短码或包成员内容短码。项目工作树逐件与 `ba933ff28b44` 的 Blob 相对照。结构化清单/历史标记表采用全件解析，检查点的 113/60 项另与 239 台账逐项核对。命名段从 L445 至实际 EOF L595。

| 路径 | 提交短12 | Blob／成员内容短12 | 本人覆盖行 |
| --- | --- | --- | --- |
| `K/00-work-order.md` | `ba933ff28b44` | `e52d8b883c12` | 1–574 |
| `agent-workspace/README.md` | `ba933ff28b44` | `1deef3891013` | 1–52 |
| `agent-workspace/conventions.md` | `ba933ff28b44` | `ca21465d1319` | 1–63 |
| `agent-workspace/tasks/00-gpt-task-protocol-v2.md` | `ba933ff28b44` | `ebb0e304cf48` | 1–117 |
| `K/18-deferred-findings-and-resume.md` | `ba933ff28b44` | `4d22d565ab9e` | 1–108 |
| `K/24-chatgpt-specialist-conversation-separation.md` | `ba933ff28b44` | `a0156f00594d` | 1–41 |
| `K/28-review-and-next-batch-same-turn.md` | `ba933ff28b44` | `9a8b0d039cef` | 1–45 |
| `K/63-github-write-retry-and-readback.md` | `ba933ff28b44` | `2dd70d822b3b` | 1–79 |
| `K/79-work-package-sizing-and-pro-review.md` | `ba933ff28b44` | `3b92828411e5` | 1–68 |
| `K/110-owner-communication-and-delivery-continuity.md` | `ba933ff28b44` | `ae8f04daa248` | 1–58 |
| `K/124-model-routing-and-pro-message-budget.md` | `ba933ff28b44` | `c84b0e04c524` | 1–65 |
| `K/193-mainline-context-thresholds-and-model-availability.md` | `ba933ff28b44` | `a66d24912f6f` | 1–68 |
| `K/194-owner-continuity-and-copyable-return.md` | `ba933ff28b44` | `9ad1f8667620` | 1–140 |
| `K/198-repository-first-compact-relay.md` | `ba933ff28b44` | `5f2b12f75534` | 1–59 |
| `K/210-mainline-c11-recovery-and-context-thresholds.md` | `ba933ff28b44` | `56dddd4d796d` | 1–67 |
| `K/223-mainline-c12-recovery-and-context-thresholds.md` | `ba933ff28b44` | `968a986742bb` | 1–122 |

| 路径 | 提交短12 | Blob／成员内容短12 | 本人覆盖行 |
| --- | --- | --- | --- |
| `MA-R/06-independent-design/49-common-guidance-1.1-r10.359-release.md` | `016ab9422da4` | `5118bd5f0696` | 1–17 |
| `MA-R/05-research-questions/84-guidance-formal-review-2026-11-30/04-pack.md` | `590e4eb16508` | `adf45318ba17` | 1–35 |
| `MA-R/05-research-questions/84-guidance-formal-review-2026-11-30/05-distribution.md` | `590e4eb16508` | `a2ba14792c3d` | 1–33 |
| `current/behavior-guidance-entry.md` | `b234c6c91a2e` | `881fd8c1076e` | 1–49 |
| `agent-guidance/model-registry.md` | `b234c6c91a2e` | `0924de22a54d` | 1–94 |
| `README.md` | `273f02080353` | `03e50b9c9723` | 1–44 |
| `commands/receive-mnemosyne-handoff.md` | `273f02080353` | `4db4a5ceaaff` | 1–86 |
| `current/human-approved-spec.md` | `273f02080353` | `058bdbbe3ccb` | 1–272 |
| `notes/registries/project-research-display-name-registry-v0.1.md` | `273f02080353` | `725d789916fb` | 445–595 |
| `README.md` | `590e4eb16508` | `674f0eddb672` | 1–19 |
| `archive/agent-guidance/norm-candidates/README.md` | `590e4eb16508` | `bf1aa1bcdd26` | 1–94 |
| `FULL-RULES.md` | `590e4eb16508` | `f418cf329390` | 1–572 |

| 路径 | 提交短12 | Blob／成员内容短12 | 本人覆盖行 |
| --- | --- | --- | --- |
| `K/239-codex-local-migration/00-handoff.md` | `ba933ff28b44` | `5d11a4e98548` | 1–129 |
| `K/239-codex-local-migration/01-local-github-sync.md` | `ba933ff28b44` | `392f21130113` | 1–209 |
| `K/239-codex-local-migration/02-model-collaboration.md` | `ba933ff28b44` | `0352bdb51fce` | 1–92 |
| `K/239-codex-local-migration/03-MYOS2-A-X14-startup.md` | `ba933ff28b44` | `6995c7d15dac` | 1–113 |
| `K/239-codex-local-migration/04-state-manifest.json` | `ba933ff28b44` | `5632c8e30626` | 1–738 |
| `K/239-codex-local-migration/receipts/01-X14-reception-and-sync.md` | `ba933ff28b44` | `1aec1bdc0ce9` | 1–170 |
| `K/238-executor-startup/01-MYOS2-A-C13a-receiver-startup-prompt.md` | `ba933ff28b44` | `56feca4ea3bb` | 1–110 |
| `K/237-kernel-print-hex-dump-wrapper-contract.md` | `ba933ff28b44` | `1b59d4da853b` | 77–138 |
| `K/237a-168-evidence-window-clarification.md` | `ba933ff28b44` | `31ab2b518442` | 1–52 |
| `K/reviews/CORE-USER-PRINTF-INTEGER-FORMAT-92-review.md` | `ba933ff28b44` | `5688483f88c7` | 1–177 |
| `K/reviews/CORE-USER-PRINTF-STRING-POINTER-93-review.md` | `ba933ff28b44` | `631d8f126338` | 1–159 |
| `K/reviews/CORE-KERNEL-HEX-OUTPUT-CAPACITY-167-review.md` | `ba933ff28b44` | `8ddf9a20ef6c` | 1–129 |
| `K/238-kernel-hex-grouped-format-contract.md` | `ba933ff28b44` | `3f400f4ebdc1` | 1–218 |
| `K/reviews/CORE-KERNEL-PRINT-HEX-DUMP-WRAPPER-168-review.md` | `ba933ff28b44` | `f195ed5f45a3` | 1–152 |
| `K/checkpoints/2026-11-30-printhex168-reviewed-grouphex169.md` | `ba933ff28b44` | `307765ee84d7` | 1–351 |

从正式归档 `590e4eb16508` 的 `07-review-kit.tar.gz`（Git Blob `a61ccf8a58f4`，97418 字节）按数据枚举 24 个文件，核 MANIFEST 列出的 23 个文件的哈希、尺寸及行数，同时比对已解开的本地字节。15 个原件合计 103696 字节、554 LF，逐一等于合本的对应行。合本 103946 字节、572 LF、内容短12 `f418cf329390`。以下成员路径统一在 `archive/agent-guidance/rules/` 下。

| 同版分件 | 内容短12 | 合本行 | 字节/LF |
| --- | --- | --- | --- |
| `01.md` | `0fd89393e7b9` | 5–43 | 8473/39 |
| `02.md` | `b3597be4724d` | 45–70 | 2056/26 |
| `03.md` | `0f2ac5db285b` | 72–97 | 2637/26 |
| `04.md` | `c2fb8a578845` | 99–122 | 2218/24 |
| `05.md` | `8dbb948ced74` | 124–155 | 3539/32 |
| `06.md` | `6109977fac25` | 157–187 | 4637/31 |
| `07.md` | `31aad69c2def` | 189–265 | 18609/77 |
| `08.md` | `bf8af66f83aa` | 267–307 | 8980/41 |
| `09.md` | `896ab875e96f` | 309–343 | 5440/35 |
| `10.md` | `c320d667b68b` | 345–371 | 3695/27 |
| `11.md` | `ac902465dc8c` | 373–403 | 5152/31 |
| `12.md` | `b3a1cebd573e` | 405–454 | 15164/50 |
| `13.md` | `39c9e2cf274e` | 456–496 | 8020/41 |
| `14.md` | `804526e61d66` | 498–530 | 6877/33 |
| `16.md` | `ba90e36f787c` | 532–572 | 8199/41 |

本人还核对了实际公约 `agent-workspace/conventions.md` L6（lead 与 direct master）和作者 MANIFEST 的完整启动句。两份公约的原句如下。

> 2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。

本席本次具体写权以独审委托为准。两枚源码金丝雀连同行首 TAB 逐字核对，time 配置 F L41 为 kernel 模型、关闭 PIE/PIC，对照 direct master 同路径 L40 的 large/PIE（Blob `69f129d529fe`）。time `mykernel/debug/panic.c` L79（`2e9d5b195559`）使用 `smp_processor_id`，direct master 同路径 L79（`a66882bf491d`）使用 `raw_smp_processor_id`。

事实 L73–108、延期 L124–198 的五个未证项继续适用。U169-01 涉及 H/U 在取值前的真实组指针形成、有效类型/别名及 GNU packed 成员读取。U169-02 涉及工具链对 include、类型、属性和宏的选择。U169-03 在 V 取参处要求真实 ABI 与值域证据。U169-04 在 V L604–626 涉及字面量的真实地址和可读性。U169-05 涉及调用者的实际输出对象、许可 end、游标及执行证据。本批只给定对齐输入。完整本地 P9、项目程序或项目脚本、预处理、编译、链接、Graphviz、QEMU、实机及真实 I/O 全为 **NOT_RUN**。自写工具仅处理固定文本、Git/归档字节、JSON/YAML 和有限算术。

本席只在获准的本地临时目录保存报告和核对底稿。主克隆按 239 的 `--no-checkout` 方式用作对象库。复核末以关闭可选锁的 Git 状态查询检查 source-time、source-master、exec、lead，四个工作树均无状态条目，HEAD 分别为 `a039d9803ade`、`e8e60cd19540`、`aaf492aaacbd`、`ba933ff28b44`。本席未执行 Git 写入、远端操作、六件修订或后继设计。本文件交回 X14 收取，正式主线判定与本独审建议分别留痕。
