---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-PACKED-BCD-174
produced_by: gpt-6.2-sol
model_per_owner: gpt-6.2-sol / max
date: '2026-12-02'
date_timezone: Asia/Shanghai
base_snapshot: time（分支名）
source_pin_short12: a039d9803ade
status: final
open_questions: []
phase: 2
authored_by: MYOS2-LEAD-002-CODEX-EXEC-34
author_instance_id: 01a23590-9951-73b0-94e8-20bd5c556891
author_role: 第174批后台作者
publisher_designated: MYOS2-A-X14
client_selected_effort: max
actual_backend_model: UNATTESTED
actual_reasoning_effort: UNATTESTED
record_type: kernel_packed_bcd_analysis
evidence_class: 固定源码及普通整数推导
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/244-kernel-packed-bcd-contract.md
- mykernel/include/linux/kernel/bcd.h
- mykernel/lib/bcd.c
- mykernel/include/linux/kernel/asm-generic/int-ll64.h
- mykernel/include/uapi/asm-generic/int-ll64.h
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173-review.md
- agent-workspace/lead/MYOS2-LEAD-002/243-kernel-endian-arith-arrays-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-endian-arith-arrays-173/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-endian-arith-arrays-173/kernel-endian-arith-arrays-paths.dot
- mykernel/include/linux/kernel/byteorder/generic.h
- mykernel/include/uapi/linux/swab.h
- mykernel/include/uapi/linux/byteorder/little_endian.h
- mykernel/include/uapi/linux/byteorder/big_endian.h
- agent-workspace/lead/MYOS2-LEAD-002/148-user-rtc-wall-clock-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-USER-RTC-WALL-CLOCK-104-review.md
supersedes:
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-endian-arith-arrays-173/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-endian-arith-arrays-173/kernel-endian-arith-arrays-paths.dot
---

# 两位压缩十进制编码与 R173-01 图补正

十进制 0–99 可一一映射到 100 个合法的 BCD 字节。整个字节域的其余 156 个值分成低位短路拒绝 96 个和求高位后拒绝 60 个。合法字节与十进制值双向往返，编码数值严格保序。以下结论采用 244 的普通整数模型和固定 BCD 库定义，实际编译分支待证。

## R173-01

173 主审将文档退回限于两个图件的十五条实参关系和两条守卫。以下逐项叠加到冻结版本。十七个旧 ID 的两个端点、原标签、原定位和未列入变更的字段都沿用。`supersedes` 列分别给出两个原件的物理行。`facts-and-boundaries.yaml` 的 `corrections_173.revisions` 携带两份完整旧记录、更新后记录和固定源码位置。DOT 的同 ID 边附两份 `supersedes`、旧类型和旧守卫。[173 固定六件](https://github.com/08822407d/MyOS2/tree/1cd9d0d67812/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-endian-arith-arrays-173) · [173 主审](https://github.com/08822407d/MyOS2/blob/9f88faad1f52/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173-review.md)

| 旧 ID | 两端 | 原类型 → 替代类型 | 原守卫 → 替代守卫 | supersedes | 固定源码 | 词法边 |
| --- | --- | --- | --- | --- | --- | --- |
| `le16_add_cpu.decode` | `le16_add_cpu.read` → `le16_to_cpu` | `MACRO_EXPANSION` → `ARGUMENT_VALUE_FLOW` | `""` → `""` | facts L4696／DOT L308 | O08 L148 | `r173.lex.le16_add_cpu.decode.replace` |
| `le16_add_cpu.encode` | `le16_add_cpu.sum` → `cpu_to_le16` | `MACRO_EXPANSION` → `ARGUMENT_VALUE_FLOW` | `""` → `""` | facts L4713／DOT L310 | O08 L148 | `r173.lex.le16_add_cpu.encode.replace` |
| `le32_add_cpu.decode` | `le32_add_cpu.read` → `le32_to_cpu` | `MACRO_EXPANSION` → `ARGUMENT_VALUE_FLOW` | `""` → `""` | facts L4754／DOT L315 | O09 L153 | `r173.lex.le32_add_cpu.decode.replace` |
| `le32_add_cpu.encode` | `le32_add_cpu.sum` → `cpu_to_le32` | `MACRO_EXPANSION` → `ARGUMENT_VALUE_FLOW` | `""` → `""` | facts L4771／DOT L317 | O09 L153 | `r173.lex.le32_add_cpu.encode.replace` |
| `le64_add_cpu.decode` | `le64_add_cpu.read` → `le64_to_cpu` | `MACRO_EXPANSION` → `ARGUMENT_VALUE_FLOW` | `""` → `""` | facts L4812／DOT L322 | O10 L158 | `r173.lex.le64_add_cpu.decode.replace` |
| `le64_add_cpu.encode` | `le64_add_cpu.sum` → `cpu_to_le64` | `MACRO_EXPANSION` → `ARGUMENT_VALUE_FLOW` | `""` → `""` | facts L4829／DOT L324 | O10 L158 | `r173.lex.le64_add_cpu.encode.replace` |
| `be16_add_cpu.decode` | `be16_add_cpu.read` → `be16_to_cpu` | `MACRO_EXPANSION` → `ARGUMENT_VALUE_FLOW` | `""` → `""` | facts L4870／DOT L329 | O11 L180 | `r173.lex.be16_add_cpu.decode.replace` |
| `be16_add_cpu.encode` | `be16_add_cpu.sum` → `cpu_to_be16` | `MACRO_EXPANSION` → `ARGUMENT_VALUE_FLOW` | `""` → `""` | facts L4887／DOT L331 | O11 L180 | `r173.lex.be16_add_cpu.encode.replace` |
| `be32_add_cpu.decode` | `be32_add_cpu.read` → `be32_to_cpu` | `MACRO_EXPANSION` → `ARGUMENT_VALUE_FLOW` | `""` → `""` | facts L4928／DOT L336 | O12 L185 | `r173.lex.be32_add_cpu.decode.replace` |
| `be32_add_cpu.encode` | `be32_add_cpu.sum` → `cpu_to_be32` | `MACRO_EXPANSION` → `ARGUMENT_VALUE_FLOW` | `""` → `""` | facts L4945／DOT L338 | O12 L185 | `r173.lex.be32_add_cpu.encode.replace` |
| `be64_add_cpu.decode` | `be64_add_cpu.read` → `be64_to_cpu` | `MACRO_EXPANSION` → `ARGUMENT_VALUE_FLOW` | `""` → `""` | facts L4986／DOT L343 | O13 L190 | `r173.lex.be64_add_cpu.decode.replace` |
| `be64_add_cpu.encode` | `be64_add_cpu.sum` → `cpu_to_be64` | `MACRO_EXPANSION` → `ARGUMENT_VALUE_FLOW` | `""` → `""` | facts L5003／DOT L345 | O13 L190 | `r173.lex.be64_add_cpu.encode.replace` |
| `s3` | `inplace.read` → `__swab32` | `MACRO_EXPANSION` → `ARGUMENT_VALUE_FLOW` | `!defined(__arch_swab32p)` → `!defined(__arch_swab32p)` | facts L5044／DOT L350 | O16 L194 | `r173.lex.s3.replace` |
| `s4` | `__swab32` → `__swab32p` | `MACRO_RESULT` → `MACRO_RESULT` | `""` → `!defined(__arch_swab32p)` | facts L5053／DOT L351 | O16 L194 | 沿原结果边 |
| `s5` | `__swab32p` → `inplace.s_assignment` | `RETURN_DATA` → `RETURN_DATA` | `""` → `!defined(__arch_swab32s)` | facts L5061／DOT L352 | O17 L262 | 沿原结果边 |
| `cpu_to_be32_array.macro` | `cpu_to_be32_array.src_i` → `cpu_to_be32` | `MACRO_EXPANSION` → `ARGUMENT_VALUE_FLOW` | `i < len` → `i < len` | facts L5331／DOT L385 | O14 L198 | `r173.lex.cpu_to_be32_array.macro.replace` |
| `be32_to_cpu_array.macro` | `be32_to_cpu_array.src_i` → `be32_to_cpu` | `MACRO_EXPANSION` → `ARGUMENT_VALUE_FLOW` | `i < len` → `i < len` | facts L5396／DOT L393 | O15 L206 | `r173.lex.be32_to_cpu_array.macro.replace` |

十五条 `ARGUMENT_VALUE_FLOW` 的源是 `*var` 读值、加法结果、`*p` 读值或 `src[i]` 读值。每处另加一个真实宏名称出现点和一条词法边。别名的替换记号由通用头 L88–99 提供，后续根据原图的 `MACRO_ALIAS` 和 `CONDITIONAL_BINDING` 继续。`__swab32` 的名字出现在 `__swab32p` 通用体，词法替换表有内建和非内建两套，由 UAPI L119–126 的预处理条件分开。数组的 `i < len` 控制实参求值与赋值，名称替换记录的 `evaluation_path_guard` 另存该求值条件。候选只记录固定源码中可见的替换关系，实际预处理结果待证。

下表按指定旧 ID 及对应的词法边（`reconciles`）取范围，分别筛 `kind`。旧 `MACRO_EXPANSION` 所得是原实参 ID。叠加后，实参筛选仍取这些 ID，词法筛选独立取自宏名出现点。以 `le16_add_cpu` 为例，固定 L148 的 `*var` 供 `le16_to_cpu` 消费，解码值与 `val` 的和供 `cpu_to_le16` 消费，对应的名称替换为 `__le16_to_cpu`、`__cpu_to_le16`。数组例的 L198 使用 `cpu_to_be32(src[i])`，取值筛返回源元素，词法筛返回公开名字及 `__cpu_to_be32`，其 L 定义使用 `__swab32`，B 定义进行类型转换。

| 筛选范围 | 旧图 MACRO_EXPANSION | 修订后 ARGUMENT_VALUE_FLOW | 修订后 MACRO_EXPANSION | 接续的旧 MACRO_ALIAS |
| --- | --- | --- | --- | --- |
| `le16_add_cpu` | `le16_add_cpu.decode`, `le16_add_cpu.encode` | `le16_add_cpu.decode`, `le16_add_cpu.encode` | `r173.lex.le16_add_cpu.decode.replace`, `r173.lex.le16_add_cpu.encode.replace` | `le16_to_cpu.alias`, `cpu_to_le16.alias` |
| `cpu_to_be32_array` | `cpu_to_be32_array.macro` | `cpu_to_be32_array.macro` | `r173.lex.cpu_to_be32_array.macro.replace` | `cpu_to_be32.alias` |

`s4` 发生在指针函数 `__swab32p` 内。L191 选择架构覆盖时，L192 的返回来自 `__arch_swab32p(p)`。通用块 L194 的 `__swab32(*p)` 只在 `!defined(__arch_swab32p)` 下供 p 返回。`s5` 发生在外层原位函数 `__swab32s` 内。L259 选择架构覆盖时，L260 使用 `__arch_swab32s(p)`。通用块 L262 才有 `*p = __swab32p(p)`，赋值右侧是 p 的返回值，故其守卫仅为 `!defined(__arch_swab32s)`。若 p 采用架构覆盖，通用 s 仍可消费 p 的返回。表内的“局部”按各定义内的条件求值，最后一列以已抵达通用 s 路线为语境。173 的数组上层还需给定 B 与旧 `words != 0`，该路径的合取条件见结构化记录。

| p 的架构名已定义 | s 的架构名已定义 | s4 局部通用宏结果 | s5 局部返回赋回 | 通用 s 路径串联 s4 → s5 |
| --- | --- | --- | --- | --- |
| 否 | 否 | 是 | 是 | 是 |
| 否 | 是 | 是 | 否 | 否 |
| 是 | 否 | 否 | 是 | 否 |
| 是 | 是 | 否 | 否 | 否 |

重建时用冻结 facts 或 DOT 的原 ID 索引，先逐一核对旧记录，再按同 ID 替换。随后接入十五个新词法节点和十五条边，省去 DOT 中标为 `base_173_reference` 的旧节点镜像。两份旧图均有 134 节点、228 边。原节点和其余 211 边完整保留，叠加得到 149 节点、243 边（本批 BCD 子图另计）。作者核对了双文件全量节点和边的 ID、端点、类型、标签、守卫与定位，按有效图再抽取上述两例。173 原裁定所覆盖的 20 个数值场景、28 次元素取值及 28 次赋值按原有界结果消费。R173-01 的正式判闭留待独审和主线裁定。

## 1. 编码的商、余和类型

以下采用 244 给定的 8 位 `u8`／`unsigned char`、32 位 `int`／`unsigned int` 和稳定无副作用的普通值。`10`、`4` 是 `int` 字面量。对十进制 `n` 写 `q = n / 10`、`r = n % 10`，所以 `q,r∈[0,9]`。左移四位的值为 `16q`（0 至 144），合成 `16q+r`（最小 0，最大 153）在 `unsigned char` 取值范围内。源码定位为 E02、E04、E07、O02、O04–O06。

| 入口实参 n | 常量式中的商、余、左移、合成及候选类型 | 函数候选的形参与体内 | 函数 return | 外层条件表达式 |
| --- | --- | --- | --- | --- |
| `int` | 均为 `int` | 形参为 `unsigned int`，入参原值保持。四个中间值均为 `unsigned int` | 将合成值转为 `unsigned char`，各给定值可表示 | `unsigned char` 提升为 `int`，两侧公共类型为 `int` |
| `unsigned int` | 均为 `unsigned int` | 形参及四个中间值均为 `unsigned int` | 将合成值转为 `unsigned char`，各给定值可表示 | `unsigned char` 先提升为 `int`，再与 `unsigned int` 取公共类型 `unsigned int` |

`/`、`%` 以及合成的 `+` 适用通常算术转换。`<<` 的两侧各做整数提升，结果取提升后的左侧类型，移位计数保持 `int`。在非负且范围内的输入上，类型变化保持数值。`bin2bcd` 的 `__builtin_constant_p((u8 )(x))` 将探针参数写成 `u8` 转换。后续两个候选均写原 `x`，分别作为常量算式的替入和函数实参，只有后者依形参转 `unsigned int`。条件只消费所选值，外层表达式的公共类型仍由两个候选的类型共同确定。两种语言级候选在本模型中给同值，具体工具链会选择哪一支仍为待证。

下表的商、余、左移、合成数值在两个等值入口类型和各自两个候选中一致。每列的类型沿用上表。函数窄化后的列按两个入口分别推得同值。解码列按下一节的合法 `unsigned char` 视图。所有十六进制数显式带前缀。

| 行 | 十进制输入 | 商 | 余 | 左移项（十／十六） | 合成（十／十六） | 函数窄化后 | 宏最终类型（int 输入／unsigned 输入） | 解码高／低／高×10 | 往返十进制／BCD |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `A01` | 0 | 0 | 0 | 0 / 0x00 | 0 / 0x00 | 0x00 unsigned char | int / unsigned int | 0 / 0 / 0 | 0 / 0x00 |
| `A02` | 1 | 0 | 1 | 0 / 0x00 | 1 / 0x01 | 0x01 unsigned char | int / unsigned int | 0 / 1 / 0 | 1 / 0x01 |
| `A03` | 9 | 0 | 9 | 0 / 0x00 | 9 / 0x09 | 0x09 unsigned char | int / unsigned int | 0 / 9 / 0 | 9 / 0x09 |
| `A04` | 10 | 1 | 0 | 16 / 0x10 | 16 / 0x10 | 0x10 unsigned char | int / unsigned int | 1 / 0 / 10 | 10 / 0x10 |
| `A05` | 19 | 1 | 9 | 16 / 0x10 | 25 / 0x19 | 0x19 unsigned char | int / unsigned int | 1 / 9 / 10 | 19 / 0x19 |
| `A06` | 20 | 2 | 0 | 32 / 0x20 | 32 / 0x20 | 0x20 unsigned char | int / unsigned int | 2 / 0 / 20 | 20 / 0x20 |
| `A07` | 42 | 4 | 2 | 64 / 0x40 | 66 / 0x42 | 0x42 unsigned char | int / unsigned int | 4 / 2 / 40 | 42 / 0x42 |
| `A08` | 90 | 9 | 0 | 144 / 0x90 | 144 / 0x90 | 0x90 unsigned char | int / unsigned int | 9 / 0 / 90 | 90 / 0x90 |
| `A09` | 99 | 9 | 9 | 144 / 0x90 | 153 / 0x99 | 0x99 unsigned char | int / unsigned int | 9 / 9 / 90 | 99 / 0x99 |

## 2. 初筛合法性和短路

`bcd_is_valid(x)` 的替换是 `const_bcd_is_valid(x)`（O01）。对于 `unsigned char` 字节，提升后的 `int` 先求 `((x) & 0x0f) < 10`，为真才求 `((x) >> 4) < 10`（E05）。`&&` 给 `int` 值 0 或 1。高低半字节各有 0–15 共十六种可能，其中 0–9 为十种十进制数字，10–15 为六种。

| 情形 | 组合数 | 结果 |
| --- | --- | --- |
| 低位合法且高位合法 | 10 × 10 = 100 | 1 |
| 低位非法，高位任意 | 6 × 16 = 96 | 0，跳过右式 |
| 低位合法后判出高位非法 | 10 × 6 = 60 | 0 |

这三组按低位的两种条件、低位合法时的高位再分组，互斥地覆盖 256 字节。表中单列的高位只是静态拆位结果。六个原始字节均只取谓词结果，包含的三个非法样例在此终止。

| 行 | 字节 | 低位 | 高位（静态拆位） | 左式 | 右式 | 返回 int |
| --- | --- | --- | --- | --- | --- | --- |
| `V01` | `0x00` | 0 | 0 | 真 | 真 | 1 |
| `V02` | `0x59` | 9 | 5 | 真 | 真 | 1 |
| `V03` | `0x99` | 9 | 9 | 真 | 真 | 1 |
| `V04` | `0x0a` | 10 | 0 | 假 | 短路 | 0 |
| `V05` | `0xa0` | 0 | 10 | 真 | 假 | 0 |
| `V06` | `0xfa` | 10 | 15 | 假 | 短路 | 0 |

合法性条件仅覆盖两个十进制数位。RTC 字段采样、设备模式、日历范围和独立日历校验器的消费边界沿用 104 的既有范围。[104 主审](https://github.com/08822407d/MyOS2/blob/cdd563294349/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-USER-RTC-WALL-CLOCK-104-review.md#L55-L61)

## 3. 解码、两个方向的往返与保序

将合法字节写为 `b=16h+l`，其中 `h,l∈[0,9]`。在 `unsigned char` 视图下，`x & 0x0f` 给 `l`，`x >> 4` 给 `h`。E01、E03、E06 和 O02–O03 分别定位探针与候选、同一解码式在宏和函数体的写法以及签名。数位项经提升在 `int` 域求 `l+10h`，范围为 0–99。`const_bcd2bin` 的结果是 `int`。`_bcd2bin(unsigned char)` 在函数体求得这个 `int` 后按签名返回 `unsigned int`，值保持。`bcd2bin` 的两个候选分别为 `int`、`unsigned int`，所以外层条件表达式是 `unsigned int`，合法输入下为 0–99。探针的显式 `u8` 转换位置与编码一样。

- 先编码后解码。`n=10q+r`，`E(n)=16q+r`。因 `0≤r≤9<16`，掩码抽出 `r`、右移抽出 `q`，所以 `D(E(n))=10q+r=n`。
- 先解码后编码。`b=16h+l` 通过谓词后，两位均在 0–9。`D(b)=10h+l` 除以十的商为 `h`、余为 `l`，故 `E(D(b))=16h+l=b`。当把解码结果作为有界 `int` 或 `unsigned int` 再编码，两个入口类型都保持这个结论。

同一十位组内，个位加一令 `16q+r` 的数值加一。个位由 9 进到下一组的 0 时差 `16(q+1)-(16q+9)=7`。90 个组内相邻差和 9 个跨组相邻差全为正，因此全部合法编码按数值排序与十进制顺序一致。合法字节在 `0x00` 到 `0x99` 内分布，每两个组之间跳过六个低位非法值。

| 十进制进位 | 十六进制编码 | 编码数值差（十进制） |
| --- | --- | --- |
| 9 → 10 | 0x09 → 0x10 | 7 |
| 19 → 20 | 0x19 → 0x20 | 7 |
| 29 → 30 | 0x29 → 0x30 | 7 |
| 39 → 40 | 0x39 → 0x40 | 7 |
| 49 → 50 | 0x49 → 0x50 | 7 |
| 59 → 60 | 0x59 → 0x60 | 7 |
| 69 → 70 | 0x69 → 0x70 | 7 |
| 79 → 80 | 0x79 → 0x80 | 7 |
| 89 → 90 | 0x89 → 0x90 | 7 |

本批裁定所需输入为固定定义、原始图件、给定值域及源码条件。候选包括纯文本和普通整数核查。项目程序与脚本、预处理、编译链接、Graphviz、QEMU、实机、硬件 I/O 及完整本地 P9 的状态均为 `NOT_RUN`。
