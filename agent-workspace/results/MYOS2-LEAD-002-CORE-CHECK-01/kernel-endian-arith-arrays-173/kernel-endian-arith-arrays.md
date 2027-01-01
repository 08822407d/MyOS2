---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
record_type: bounded_endian_arith_arrays_report_173
evidence_class: CONDITIONAL_ENDIAN_NUMERIC_MODEL_AND_TYPED_TRACE
produced_by: gpt-6.2-sol
model_per_owner: gpt-6.2-sol / max
date: '2026-12-01'
base_snapshot: time（分支名）
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/243-kernel-endian-arith-arrays-contract.md
- mykernel/include/linux/kernel/byteorder/generic.h
- mykernel/arch/x86_64/include/asm/byteorder.h
- mykernel/include/linux/kernel/byteorder/little_endian.h
- mykernel/include/linux/kernel/byteorder/big_endian.h
- mykernel/include/uapi/linux/byteorder/little_endian.h
- mykernel/include/uapi/linux/byteorder/big_endian.h
- mykernel/include/uapi/linux/types.h
- mykernel/include/linux/compiler/compiler_types.h
- mykernel/include/linux/kernel/types.h
- mykernel/include/linux/kernel/asm-generic/int-ll64.h
- mykernel/include/uapi/asm-generic/int-ll64.h
- mykernel/include/linux/kernel/swab.h
- mykernel/include/uapi/linux/swab.h
status: final
open_questions: []
followup_id: CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173
authored_by: MYOS2-LEAD-002-CODEX-EXEC-33
published_by: MYOS2-A-X14
client_model_effort: max
actual_backend_model: UNATTESTED
actual_reasoning_effort: UNATTESTED
phase: 2
source_pin_short12: a039d9803ade
date_timezone: Asia/Shanghai
---

# 第173批 · 编码整数加法与数组转换

本批在 L、B 两个给定条件下各算十组输入。编码整数加法先解码，再作指定类型的加法和一次编码赋回。LE32 原位遍历显示同一全数组值可对应不同的赋值事件。BE32 分离复制对每个经过的下标都执行一次目的赋值。[243 合同](https://github.com/08822407d/MyOS2/blob/e9f9ccd7c0fe/agent-workspace/lead/MYOS2-LEAD-002/243-kernel-endian-arith-arrays-contract.md)

## 定义、类型和两种采用条件

固定 `time@a039d9803ade`。`generic.h` L5 包含 asm 入口。固定 x86_64 的 `asm/byteorder.h` L5 包含 kernel 小端 wrapper，该 wrapper L5 包含小端 UAPI，L11 包含通用头。大端 wrapper 的对应文本为条件背景。B 取大端 UAPI 的宏做另一套数值模型，实际构建选路和物理端序仍待证。两个模型各自使用分配、自然对齐、初始化且类型正确的普通对象。数值均按字宽十六进制表示。O01–O06。

`generic.h` L88–99 将公开标量名替换为下表的双下划线宏。底层 `__leN`、`__beN` 是带 `__bitwise` 标注的 `__uN` typedef。源码在 `__CHECKER__` 支路给 `__bitwise__` 和 `__force` 注解，常规分支为空。本组按合同的常规数值语义计算。`u16`、`u32`、`u64` 分别是给定 unsigned short、unsigned int、unsigned long long，int 和 unsigned int 32 位。源中的 `size_t` 为条件 typedef，采用能表示本表下标的 GIVEN。实际 include 和 typedef 不由本组认证。O13–O21。

反序方向采用 171／172 的有界通用算法。反序宏 `__swabN` 的给定普通分支调用 `__fswabN`，再通过通用掩码和移位取得值。64 位使用整字宏。按各数值字节的位置 `j` 到 `n−1−j` 独立验算。普通保持数值的宏只执行相应类型转换。O09、O10、O22–O31。

| 公开名 | 目标宏 | G 行 | L、B 的 UAPI 行 | L | B | 宏结果类型 |
| --- | --- | --- | --- | --- | --- | --- |
| `cpu_to_le64` | `__cpu_to_le64` | 88 | 32-32 | 保持数值的转换 | 整字反序 | `__le64` |
| `le64_to_cpu` | `__le64_to_cpu` | 89 | 33-33 | 保持数值的转换 | 整字反序 | `__u64` |
| `cpu_to_le32` | `__cpu_to_le32` | 90 | 34-34 | 保持数值的转换 | 整字反序 | `__le32` |
| `le32_to_cpu` | `__le32_to_cpu` | 91 | 35-35 | 保持数值的转换 | 整字反序 | `__u32` |
| `cpu_to_le16` | `__cpu_to_le16` | 92 | 36-36 | 保持数值的转换 | 整字反序 | `__le16` |
| `le16_to_cpu` | `__le16_to_cpu` | 93 | 37-37 | 保持数值的转换 | 整字反序 | `__u16` |
| `cpu_to_be64` | `__cpu_to_be64` | 94 | 38-38 | 整字反序 | 保持数值的转换 | `__be64` |
| `be64_to_cpu` | `__be64_to_cpu` | 95 | 39-39 | 整字反序 | 保持数值的转换 | `__u64` |
| `cpu_to_be32` | `__cpu_to_be32` | 96 | 40-40 | 整字反序 | 保持数值的转换 | `__be32` |
| `be32_to_cpu` | `__be32_to_cpu` | 97 | 41-41 | 整字反序 | 保持数值的转换 | `__u32` |
| `cpu_to_be16` | `__cpu_to_be16` | 98 | 42-42 | 整字反序 | 保持数值的转换 | `__be16` |
| `be16_to_cpu` | `__be16_to_cpu` | 99 | 43-43 | 整字反序 | 保持数值的转换 | `__u16` |

## 一 · 编码整数就地加法

十六进制“数学和”用任意精度，“C 加法”保留类型和该类型的全宽。“旧编码”是每个新对象的给定初始化数值。“独立解码”仅用来校核赋回编码。F01–F06 都通过 `*var` 取已编码数值，解码后与按值传入的 CPU 加数相加，返回 void 前执行一次 `*var` 赋值。

16 位的两侧均可由 int 表示，提升后以 int 加法。L16 的 C 值为 `00010001`。恒等编码的 `(__u16)` 显式转换先取低 16 位，再转换为相应编码标注。反序编码中选普通分支时，`__fswab16(__u16 val)` 的实参转换先收窄，再对已收窄值反序，外层宏最终仍为相应编码类型。32、64 位的两个操作数分别保持 unsigned int、unsigned long long，数学和超过对应位宽时在加法表达式中取模，随后重编码。恒等与反序两种解码均得到同宽无符号 CPU 值。

| 场景 | 逻辑初值与加数 | 旧编码 | 解码入加法 | 数学和 | C 加法类型和值 | 位宽归约点 | 逻辑低位 | 赋回编码 | 独立解码 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| L16.L | `fffe + 0003` | `fffe` | `fffe` | `10001` | int `00010001` | 编码宏显式转 __u16 | `0001` | `0001` | `0001` |
| L16.B | `fffe + 0003` | `feff` | `fffe` | `10001` | int `00010001` | 进入 __fswab16 时转 __u16 | `0001` | `0100` | `0001` |
| L32.L | `010203f0 + 00000023` | `010203f0` | `010203f0` | `1020413` | unsigned int `01020413` | 加法内取模 | `01020413` | `01020413` | `01020413` |
| L32.B | `010203f0 + 00000023` | `f0030201` | `010203f0` | `1020413` | unsigned int `01020413` | 加法内取模 | `01020413` | `13040201` | `01020413` |
| L64.L | `fffffffffffffffe + 0000000000000005` | `fffffffffffffffe` | `fffffffffffffffe` | `10000000000000003` | unsigned long long `0000000000000003` | 加法内取模 | `0000000000000003` | `0000000000000003` | `0000000000000003` |
| L64.B | `fffffffffffffffe + 0000000000000005` | `feffffffffffffff` | `fffffffffffffffe` | `10000000000000003` | unsigned long long `0000000000000003` | 加法内取模 | `0000000000000003` | `0300000000000000` | `0000000000000003` |
| B16.L | `00ff + 0031` | `ff00` | `00ff` | `130` | int `00000130` | 进入 __fswab16 时转 __u16 | `0130` | `3001` | `0130` |
| B16.B | `00ff + 0031` | `00ff` | `00ff` | `130` | int `00000130` | 编码宏显式转 __u16 | `0130` | `0130` | `0130` |
| B32.L | `ffffffff + 00000002` | `ffffffff` | `ffffffff` | `100000001` | unsigned int `00000001` | 加法内取模 | `00000001` | `01000000` | `00000001` |
| B32.B | `ffffffff + 00000002` | `ffffffff` | `ffffffff` | `100000001` | unsigned int `00000001` | 加法内取模 | `00000001` | `00000001` | `00000001` |
| B64.L | `0123456789abcdf0 + 0000000000000021` | `f0cdab8967452301` | `0123456789abcdf0` | `123456789abce11` | unsigned long long `0123456789abce11` | 加法内取模 | `0123456789abce11` | `11ceab8967452301` | `0123456789abce11` |
| B64.B | `0123456789abcdf0 + 0000000000000021` | `0123456789abcdf0` | `0123456789abcdf0` | `123456789abce11` | unsigned long long `0123456789abce11` | 加法内取模 | `0123456789abce11` | `0123456789abce11` | `0123456789abce11` |

## 二 · LE32 原位的两遍

每个场景从自己的 `u32[4]` 开始，两次调用各自用入口下标 1 和原 `words`。F08 先编码，F07 再解码。两个循环体直接写双下划线宏名，末假判断仍执行一次局部无符号自减，旧 0 得新 `ffffffff`。每个真条件执行宏语句后才 `buf++`。入口指针和词数均按值传递。

L 的 `__cpu_to_le32s` 与 `__le32_to_cpus` 都在 `do { (void)(buf); } while (0)` 中求指针表达式并丢弃。所指元素在该宏中无取值或写入。B 的两宏将指针值传给 `__swab32s`，其给定通用体 `*p = __swab32p(p)` 读元素后执行真实赋值。I2.B 两遍各有两次赋值，I2.L 两遍各只有两次宏指针求值。I0 两个条件下都直接走假分支。O11–O12、O32–O33。

| 场景 | 方向 | 遍历前全数组 | 初始 words | 体次数 | 指针求值 | 元素取值 | 赋值 | 局部末 buf 下标 | 局部末 words | 返回后全数组 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| I0.L | ENCODE | `11223344 01020304 80000001 aabbccdd` | 0 | 0 | 0 | 0 | 0 | 1 | `ffffffff` | `11223344 01020304 80000001 aabbccdd` |
| I0.L | DECODE | `11223344 01020304 80000001 aabbccdd` | 0 | 0 | 0 | 0 | 0 | 1 | `ffffffff` | `11223344 01020304 80000001 aabbccdd` |
| I0.B | ENCODE | `11223344 01020304 80000001 aabbccdd` | 0 | 0 | 0 | 0 | 0 | 1 | `ffffffff` | `11223344 01020304 80000001 aabbccdd` |
| I0.B | DECODE | `11223344 01020304 80000001 aabbccdd` | 0 | 0 | 0 | 0 | 0 | 1 | `ffffffff` | `11223344 01020304 80000001 aabbccdd` |
| I2.L | ENCODE | `11223344 01020304 80000001 aabbccdd` | 2 | 2 | 2 | 0 | 0 | 3 | `ffffffff` | `11223344 01020304 80000001 aabbccdd` |
| I2.L | DECODE | `11223344 01020304 80000001 aabbccdd` | 2 | 2 | 2 | 0 | 0 | 3 | `ffffffff` | `11223344 01020304 80000001 aabbccdd` |
| I2.B | ENCODE | `11223344 01020304 80000001 aabbccdd` | 2 | 2 | 2 | 2 | 2 | 3 | `ffffffff` | `11223344 04030201 01000080 aabbccdd` |
| I2.B | DECODE | `11223344 04030201 01000080 aabbccdd` | 2 | 2 | 2 | 2 | 2 | 3 | `ffffffff` | `11223344 01020304 80000001 aabbccdd` |

| 场景 | 方向 | 判断序号 | 旧 words | 新 words | 条件 | buf 前→后 | 宏指针求值 | 实际元素下标 | 实际赋值旧→新 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| I0.L | ENCODE | 1 | 0 | `ffffffff` | 假 | `1→1` | 否 | — | — |
| I0.L | DECODE | 1 | 0 | `ffffffff` | 假 | `1→1` | 否 | — | — |
| I0.B | ENCODE | 1 | 0 | `ffffffff` | 假 | `1→1` | 否 | — | — |
| I0.B | DECODE | 1 | 0 | `ffffffff` | 假 | `1→1` | 否 | — | — |
| I2.L | ENCODE | 1 | 2 | `00000001` | 真 | `1→2` | 是 | — | — |
| I2.L | ENCODE | 2 | 1 | `00000000` | 真 | `2→3` | 是 | — | — |
| I2.L | ENCODE | 3 | 0 | `ffffffff` | 假 | `3→3` | 否 | — | — |
| I2.L | DECODE | 1 | 2 | `00000001` | 真 | `1→2` | 是 | — | — |
| I2.L | DECODE | 2 | 1 | `00000000` | 真 | `2→3` | 是 | — | — |
| I2.L | DECODE | 3 | 0 | `ffffffff` | 假 | `3→3` | 否 | — | — |
| I2.B | ENCODE | 1 | 2 | `00000001` | 真 | `1→2` | 是 | 1 | `01020304→04030201` |
| I2.B | ENCODE | 2 | 1 | `00000000` | 真 | `2→3` | 是 | 2 | `80000001→01000080` |
| I2.B | ENCODE | 3 | 0 | `ffffffff` | 假 | `3→3` | 否 | — | — |
| I2.B | DECODE | 1 | 2 | `00000001` | 真 | `1→2` | 是 | 1 | `04030201→01020304` |
| I2.B | DECODE | 2 | 1 | `00000000` | 真 | `2→3` | 是 | 2 | `01000080→80000001` |
| I2.B | DECODE | 3 | 0 | `ffffffff` | 假 | `3→3` | 否 | — | — |

## 三 · BE32 分离数组的两遍

每个场景使用三个独立的四元素对象。CPU 源初态 `01234567 80000001 00ff1122 55555555`，BE 目的初态 `a5a5a5a5 a5a5a5a5 a5a5a5a5 a5a5a5a5`，回读 CPU 目的初态 `cccccccc cccccccc cccccccc cccccccc`。指针均从各对象下标 0 进入，源指针指向 const 元素，目的指针指向可写元素。

每次调用初始化局部 `size_t i=0`，以 `i<len` 作条件。第一个方向从 CPU 源取 `src[i]`，用 `cpu_to_be32` 的值赋给 BE 目的 `dst[i]`。第二个方向读取刚写过的 BE 目的，以 `be32_to_cpu` 赋给另一 CPU 目的。L 两向均反序，B 两向均保持数值，真分支均有赋值。C0 两向首次判断即假，三个数组均保留初态。C3 两向的实际写下标为 0、1、2，读写到达的最后元素下标为 2，各方向局部 i 于 3 结束。F09–F10。

| 场景 | 方向 | len | 局部末 i | 末次写下标 | CPU 源全数组 | BE 目的全数组 | CPU 回读全数组 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| C0.L | ENCODE | 0 | 0 | 空 | `01234567 80000001 00ff1122 55555555` | `a5a5a5a5 a5a5a5a5 a5a5a5a5 a5a5a5a5` | `cccccccc cccccccc cccccccc cccccccc` |
| C0.L | DECODE | 0 | 0 | 空 | `01234567 80000001 00ff1122 55555555` | `a5a5a5a5 a5a5a5a5 a5a5a5a5 a5a5a5a5` | `cccccccc cccccccc cccccccc cccccccc` |
| C0.B | ENCODE | 0 | 0 | 空 | `01234567 80000001 00ff1122 55555555` | `a5a5a5a5 a5a5a5a5 a5a5a5a5 a5a5a5a5` | `cccccccc cccccccc cccccccc cccccccc` |
| C0.B | DECODE | 0 | 0 | 空 | `01234567 80000001 00ff1122 55555555` | `a5a5a5a5 a5a5a5a5 a5a5a5a5 a5a5a5a5` | `cccccccc cccccccc cccccccc cccccccc` |
| C3.L | ENCODE | 3 | 3 | 2 | `01234567 80000001 00ff1122 55555555` | `67452301 01000080 2211ff00 a5a5a5a5` | `cccccccc cccccccc cccccccc cccccccc` |
| C3.L | DECODE | 3 | 3 | 2 | `01234567 80000001 00ff1122 55555555` | `67452301 01000080 2211ff00 a5a5a5a5` | `01234567 80000001 00ff1122 cccccccc` |
| C3.B | ENCODE | 3 | 3 | 2 | `01234567 80000001 00ff1122 55555555` | `01234567 80000001 00ff1122 a5a5a5a5` | `cccccccc cccccccc cccccccc cccccccc` |
| C3.B | DECODE | 3 | 3 | 2 | `01234567 80000001 00ff1122 55555555` | `01234567 80000001 00ff1122 a5a5a5a5` | `01234567 80000001 00ff1122 cccccccc` |

| 场景 | 方向 | i | 条件 | 源元素数值 | 转换数值 | 实际写目标 | 目的旧→新 | i++ 后值 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| C0.L | ENCODE | 0 | 假 | — | — | — | — | — |
| C0.L | DECODE | 0 | 假 | — | — | — | — | — |
| C0.B | ENCODE | 0 | 假 | — | — | — | — | — |
| C0.B | DECODE | 0 | 假 | — | — | — | — | — |
| C3.L | ENCODE | 0 | 真 | `01234567` | `67452301` | be_dst[0] | `a5a5a5a5→67452301` | 1 |
| C3.L | ENCODE | 1 | 真 | `80000001` | `01000080` | be_dst[1] | `a5a5a5a5→01000080` | 2 |
| C3.L | ENCODE | 2 | 真 | `00ff1122` | `2211ff00` | be_dst[2] | `a5a5a5a5→2211ff00` | 3 |
| C3.L | ENCODE | 3 | 假 | — | — | — | — | — |
| C3.L | DECODE | 0 | 真 | `67452301` | `01234567` | cpu_out[0] | `cccccccc→01234567` | 1 |
| C3.L | DECODE | 1 | 真 | `01000080` | `80000001` | cpu_out[1] | `cccccccc→80000001` | 2 |
| C3.L | DECODE | 2 | 真 | `2211ff00` | `00ff1122` | cpu_out[2] | `cccccccc→00ff1122` | 3 |
| C3.L | DECODE | 3 | 假 | — | — | — | — | — |
| C3.B | ENCODE | 0 | 真 | `01234567` | `01234567` | be_dst[0] | `a5a5a5a5→01234567` | 1 |
| C3.B | ENCODE | 1 | 真 | `80000001` | `80000001` | be_dst[1] | `a5a5a5a5→80000001` | 2 |
| C3.B | ENCODE | 2 | 真 | `00ff1122` | `00ff1122` | be_dst[2] | `a5a5a5a5→00ff1122` | 3 |
| C3.B | ENCODE | 3 | 假 | — | — | — | — | — |
| C3.B | DECODE | 0 | 真 | `01234567` | `01234567` | cpu_out[0] | `cccccccc→01234567` | 1 |
| C3.B | DECODE | 1 | 真 | `80000001` | `80000001` | cpu_out[1] | `cccccccc→80000001` | 2 |
| C3.B | DECODE | 2 | 真 | `00ff1122` | `00ff1122` | cpu_out[2] | `cccccccc→00ff1122` | 3 |
| C3.B | DECODE | 3 | 假 | — | — | — | — | — |

## 消费边界

LE32 使用同一数组与局部 buf 递增，两个方向都执行旧 words 测试和递减。BE32 的源与目的指针各保持入口位置，局部 i 选择独立对象的相同下标，只有实际进入体才增加 i 并赋值。二十场景记录 28 次源码模型元素取值和 28 次元素赋值。图与事实的 134 个节点及 228 条边显示调用、宏替换、条件、取值和赋值。物理访存、活动工具链、运行及完整本地 P9 保持相应待证状态。
