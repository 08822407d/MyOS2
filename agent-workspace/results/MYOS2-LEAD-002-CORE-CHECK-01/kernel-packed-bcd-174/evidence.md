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
record_type: kernel_packed_bcd_exact_evidence
evidence_class: 固定 Git 逐字源码与普通定位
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
- agent-workspace/conventions.md
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
---

# 固定源码证据

七个正式窗和普通定位按用途登记。正式窗的行号为辅助，标记中的定义身份及相邻连续引文为正式依据。

## 正式窗（P2 / P6）

### E01 · 常量探针及两个候选解码表达式

物理行 L8–9，固定提交 `a039d9803ade`，Git Blob 短12 `bd6628b4b74c`，77 B，2 LF，11 TAB，2 个行首 TAB 行。

完整定义 L7–10。

[VERIFIED mykernel/include/linux/kernel/bcd.h::bcd2bin]
```c
				__builtin_constant_p((u8 )(x)) ?	\
				const_bcd2bin(x) : _bcd2bin(x)		\
```

### E02 · 常量探针及两个候选编码表达式

物理行 L13–14，固定提交 `a039d9803ade`，Git Blob 短12 `bd6628b4b74c`，77 B，2 LF，11 TAB，2 个行首 TAB 行。

完整定义 L12–15。

[VERIFIED mykernel/include/linux/kernel/bcd.h::bin2bcd]
```c
				__builtin_constant_p((u8 )(x)) ?	\
				const_bin2bcd(x) : _bin2bcd(x)		\
```

### E03 · 低位掩码和高位乘十

物理行 L19，固定提交 `a039d9803ade`，Git Blob 短12 `bd6628b4b74c`，60 B，1 LF，3 TAB，1 个行首 TAB 行。

完整定义 L19–19。

[VERIFIED mykernel/include/linux/kernel/bcd.h::const_bcd2bin]
```c
	#define const_bcd2bin(x)		(((x) & 0x0f) + ((x) >> 4) * 10)
```

### E04 · 除十、取余和左移四位

物理行 L20，固定提交 `a039d9803ade`，Git Blob 短12 `bd6628b4b74c`，58 B，1 LF，3 TAB，1 个行首 TAB 行。

完整定义 L20–20。

[VERIFIED mykernel/include/linux/kernel/bcd.h::const_bin2bcd]
```c
	#define const_bin2bcd(x)		((((x) / 10) << 4) + (x) % 10)
```

### E05 · 低位在左，&& 连接高位条件

物理行 L21，固定提交 `a039d9803ade`，Git Blob 短12 `bd6628b4b74c`，70 B，1 LF，2 TAB，1 个行首 TAB 行。

完整定义 L21–21。

[VERIFIED mykernel/include/linux/kernel/bcd.h::const_bcd_is_valid]
```c
	#define const_bcd_is_valid(x)	(((x) & 0x0f) < 10 && ((x) >> 4) < 10)
```

### E06 · 函数体的掩码、右移、乘十和加法

物理行 L6，固定提交 `a039d9803ade`，Git Blob 短12 `34d7c90a9361`，40 B，1 LF，1 TAB，1 个行首 TAB 行。

完整定义 L5–7。

[VERIFIED mykernel/lib/bcd.c::_bcd2bin]
```c
	return (val & 0x0f) + (val >> 4) * 10;
```

### E07 · 函数体的商、余和合成表达式

物理行 L10，固定提交 `a039d9803ade`，Git Blob 短12 `34d7c90a9361`，38 B，1 LF，1 TAB，1 个行首 TAB 行。

完整定义 L9–11。

[VERIFIED mykernel/lib/bcd.c::_bin2bcd]
```c
	return ((val / 10) << 4) + val % 10;
```

## 普通定位

类型声明、分支金丝雀、旧边源码及附加定义位置。

### O01 · 谓词别名完整定义

物理行 L17，固定提交 `a039d9803ade`，Git Blob 短12 `bd6628b4b74c`，47 B，1 LF，2 TAB，1 个行首 TAB 行。

`mykernel/include/linux/kernel/bcd.h::bcd_is_valid`

```text
	#define bcd_is_valid(x)	const_bcd_is_valid(x)
```

### O02 · 声明与参数/返回类型，属性保留原文

物理行 L23–24，固定提交 `a039d9803ade`，Git Blob 短12 `bd6628b4b74c`，118 B，2 LF，2 TAB，2 个行首 TAB 行。

`mykernel/include/linux/kernel/bcd.h::_bcd2bin / _bin2bcd`

```text
	unsigned _bcd2bin(unsigned char val) __attribute_const__;
	unsigned char _bin2bcd(unsigned val) __attribute_const__;
```

### O03 · 定义签名，函数的 unsigned char 入参与 unsigned 返回

物理行 L5，固定提交 `a039d9803ade`，Git Blob 短12 `34d7c90a9361`，39 B，1 LF，0 TAB，0 个行首 TAB 行。

`mykernel/lib/bcd.c::_bcd2bin`

```text
unsigned _bcd2bin(unsigned char val) {
```

### O04 · 定义签名，函数的 unsigned 入参与 unsigned char 返回

物理行 L9，固定提交 `a039d9803ade`，Git Blob 短12 `34d7c90a9361`，39 B，1 LF，0 TAB，0 个行首 TAB 行。

`mykernel/lib/bcd.c::_bin2bcd`

```text
unsigned char _bin2bcd(unsigned val) {
```

### O05 · 内核 __u8 到 u8 的别名

物理行 L11–15，固定提交 `a039d9803ade`，Git Blob 短12 `101d49bbd30f`，100 B，5 LF，7 TAB，3 个行首 TAB 行。

`mykernel/include/linux/kernel/asm-generic/int-ll64.h::u8`

```text
#include <uapi/asm-generic/int-ll64.h>

	#ifndef __ASSEMBLY__
		typedef __s8	s8;
		typedef __u8	u8;
```

### O06 · UAPI unsigned char 到 __u8 的别名

物理行 L19–21，固定提交 `a039d9803ade`，Git Blob 短12 `14802a5ae5f4`，60 B，3 LF，7 TAB，2 个行首 TAB 行。

`mykernel/include/uapi/asm-generic/int-ll64.h::__u8`

```text

		typedef signed char		__s8;
		typedef unsigned char	__u8;
```

### O07 · 公开对象式宏替换为双下划线名称

物理行 L88–99，固定提交 `a039d9803ade`，Git Blob 短12 `1053028a0d63`，420 B，12 LF，12 TAB，12 个行首 TAB 行。

`mykernel/include/linux/kernel/byteorder/generic.h::公开标量宏名`

```text
	#define cpu_to_le64 __cpu_to_le64
	#define le64_to_cpu __le64_to_cpu
	#define cpu_to_le32 __cpu_to_le32
	#define le32_to_cpu __le32_to_cpu
	#define cpu_to_le16 __cpu_to_le16
	#define le16_to_cpu __le16_to_cpu
	#define cpu_to_be64 __cpu_to_be64
	#define be64_to_cpu __be64_to_cpu
	#define cpu_to_be32 __cpu_to_be32
	#define be32_to_cpu __be32_to_cpu
	#define cpu_to_be16 __cpu_to_be16
	#define be16_to_cpu __be16_to_cpu
```

### O08 · 两处名称和具体实参位置

物理行 L148，固定提交 `a039d9803ade`，Git Blob 短12 `1053028a0d63`，47 B，1 LF，2 TAB，1 个行首 TAB 行。

`mykernel/include/linux/kernel/byteorder/generic.h::le16_add_cpu`

```text
		*var = cpu_to_le16(le16_to_cpu(*var) + val);
```

### O09 · 两处名称和具体实参位置

物理行 L153，固定提交 `a039d9803ade`，Git Blob 短12 `1053028a0d63`，47 B，1 LF，2 TAB，1 个行首 TAB 行。

`mykernel/include/linux/kernel/byteorder/generic.h::le32_add_cpu`

```text
		*var = cpu_to_le32(le32_to_cpu(*var) + val);
```

### O10 · 两处名称和具体实参位置

物理行 L158，固定提交 `a039d9803ade`，Git Blob 短12 `1053028a0d63`，47 B，1 LF，2 TAB，1 个行首 TAB 行。

`mykernel/include/linux/kernel/byteorder/generic.h::le64_add_cpu`

```text
		*var = cpu_to_le64(le64_to_cpu(*var) + val);
```

### O11 · 两处名称和具体实参位置

物理行 L180，固定提交 `a039d9803ade`，Git Blob 短12 `1053028a0d63`，47 B，1 LF，2 TAB，1 个行首 TAB 行。

`mykernel/include/linux/kernel/byteorder/generic.h::be16_add_cpu`

```text
		*var = cpu_to_be16(be16_to_cpu(*var) + val);
```

### O12 · 两处名称和具体实参位置

物理行 L185，固定提交 `a039d9803ade`，Git Blob 短12 `1053028a0d63`，47 B，1 LF，2 TAB，1 个行首 TAB 行。

`mykernel/include/linux/kernel/byteorder/generic.h::be32_add_cpu`

```text
		*var = cpu_to_be32(be32_to_cpu(*var) + val);
```

### O13 · 两处名称和具体实参位置

物理行 L190，固定提交 `a039d9803ade`，Git Blob 短12 `1053028a0d63`，47 B，1 LF，2 TAB，1 个行首 TAB 行。

`mykernel/include/linux/kernel/byteorder/generic.h::be64_add_cpu`

```text
		*var = cpu_to_be64(be64_to_cpu(*var) + val);
```

### O14 · 循环上界和编码的源元素实参

物理行 L197–198，固定提交 `a039d9803ade`，Git Blob 短12 `1053028a0d63`，61 B，2 LF，5 TAB，2 个行首 TAB 行。

`mykernel/include/linux/kernel/byteorder/generic.h::cpu_to_be32_array`

```text
		for (i = 0; i < len; i++)
			dst[i] = cpu_to_be32(src[i]);
```

### O15 · 循环上界和解码的源元素实参

物理行 L205–206，固定提交 `a039d9803ade`，Git Blob 短12 `1053028a0d63`，61 B，2 LF，5 TAB，2 个行首 TAB 行。

`mykernel/include/linux/kernel/byteorder/generic.h::be32_to_cpu_array`

```text
		for (i = 0; i < len; i++)
			dst[i] = be32_to_cpu(src[i]);
```

### O16 · 指针函数的两个局部备选

物理行 L190–196，固定提交 `a039d9803ade`，Git Blob 短12 `cdb1158ef2ec`，121 B，7 LF，9 TAB，7 个行首 TAB 行。

`mykernel/include/uapi/linux/swab.h::__swab32p`

```text
	__swab32p(const __u32 *p) {
	#ifdef __arch_swab32p
		return __arch_swab32p(p);
	#else
		return __swab32(*p);
	#endif
	}
```

### O17 · 原位函数的两个局部备选

物理行 L258–264，固定提交 `a039d9803ade`，Git Blob 短12 `cdb1158ef2ec`，106 B，7 LF，9 TAB，7 个行首 TAB 行。

`mykernel/include/uapi/linux/swab.h::__swab32s`

```text
	__swab32s(__u32 *p) {
	#ifdef __arch_swab32s
		__arch_swab32s(p);
	#else
		*p = __swab32p(p);
	#endif
	}
```

### O18 · 值宏的两个词法替换表

物理行 L119–126，固定提交 `a039d9803ade`，Git Blob 短12 `cdb1158ef2ec`，234 B，8 LF，37 TAB，8 个行首 TAB 行。

`mykernel/include/uapi/linux/swab.h::__swab32`

```text
	#ifdef __HAVE_BUILTIN_BSWAP32__
	#	define __swab32(x)	(__u32)__builtin_bswap32((__u32)(x))
	#else
	#	define __swab32(x)	(__u32)(							\
					__builtin_constant_p(x) ?					\
						___constant_swab32(x) : __fswab32(x)	\
				)
	#endif
```

### O19 · 173 给定 L 模型的后续定义绑定

物理行 L32–43，固定提交 `a039d9803ade`，Git Blob 短12 `22ef935d42e7`，717 B，12 LF，48 TAB，12 个行首 TAB 行。

`mykernel/include/uapi/linux/byteorder/little_endian.h::L 的 UAPI 标量宏`

```text
	#define __cpu_to_le64(x)			((__force __le64)(__u64)(x))
	#define __le64_to_cpu(x)			((__force __u64)(__le64)(x))
	#define __cpu_to_le32(x)			((__force __le32)(__u32)(x))
	#define __le32_to_cpu(x)			((__force __u32)(__le32)(x))
	#define __cpu_to_le16(x)			((__force __le16)(__u16)(x))
	#define __le16_to_cpu(x)			((__force __u16)(__le16)(x))
	#define __cpu_to_be64(x)			((__force __be64)__swab64((x)))
	#define __be64_to_cpu(x)			__swab64((__force __u64)(__be64)(x))
	#define __cpu_to_be32(x)			((__force __be32)__swab32((x)))
	#define __be32_to_cpu(x)			__swab32((__force __u32)(__be32)(x))
	#define __cpu_to_be16(x)			((__force __be16)__swab16((x)))
	#define __be16_to_cpu(x)			__swab16((__force __u16)(__be16)(x))
```

### O20 · 173 给定 B 模型的后续定义绑定

物理行 L32–43，固定提交 `a039d9803ade`，Git Blob 短12 `c575127647d1`，717 B，12 LF，48 TAB，12 个行首 TAB 行。

`mykernel/include/uapi/linux/byteorder/big_endian.h::B 的 UAPI 标量宏`

```text
	#define __cpu_to_le64(x)			((__force __le64)__swab64((x)))
	#define __le64_to_cpu(x)			__swab64((__force __u64)(__le64)(x))
	#define __cpu_to_le32(x)			((__force __le32)__swab32((x)))
	#define __le32_to_cpu(x)			__swab32((__force __u32)(__le32)(x))
	#define __cpu_to_le16(x)			((__force __le16)__swab16((x)))
	#define __le16_to_cpu(x)			__swab16((__force __u16)(__le16)(x))
	#define __cpu_to_be64(x)			((__force __be64)(__u64)(x))
	#define __be64_to_cpu(x)			((__force __u64)(__be64)(x))
	#define __cpu_to_be32(x)			((__force __be32)(__u32)(x))
	#define __be32_to_cpu(x)			((__force __u32)(__be32)(x))
	#define __cpu_to_be16(x)			((__force __be16)(__u16)(x))
	#define __be16_to_cpu(x)			((__force __u16)(__be16)(x))
```

### O21 · 173 给定 B 模型进入通用原位函数的宏

物理行 L95–96，固定提交 `a039d9803ade`，Git Blob 短12 `c575127647d1`，84 B，2 LF，4 TAB，2 个行首 TAB 行。

`mykernel/include/uapi/linux/byteorder/big_endian.h::__cpu_to_le32s / __le32_to_cpus`

```text
	#define __cpu_to_le32s(x)	__swab32s((x))
	#define __le32_to_cpus(x)	__swab32s((x))
```

### O22 · 解码时从上层进入原位函数的循环路径

物理行 L164–166，固定提交 `a039d9803ade`，Git Blob 短12 `1053028a0d63`，54 B，3 LF，8 TAB，3 个行首 TAB 行。

`mykernel/include/linux/kernel/byteorder/generic.h::le32_to_cpu_array`

```text
		while (words--) {
			__le32_to_cpus(buf);
			buf++;
```

### O23 · 编码时从上层进入原位函数的循环路径

物理行 L172–174，固定提交 `a039d9803ade`，Git Blob 短12 `1053028a0d63`，54 B，3 LF，8 TAB，3 个行首 TAB 行。

`mykernel/include/linux/kernel/byteorder/generic.h::cpu_to_le32_array`

```text
		while (words--) {
			__cpu_to_le32s(buf);
			buf++;
```

### O24 · 启动原句

物理行 L6，固定提交 `e8e60cd19540`，Git Blob 短12 `ca21465d1319`，196 B，1 LF，0 TAB，0 个行首 TAB 行。

`agent-workspace/conventions.md::公约 §1 第2条`

```text
2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。
```

### O25 · time 配置金丝雀

物理行 L41，固定提交 `a039d9803ade`，Git Blob 短12 `6019436417ad`，42 B，1 LF，1 TAB，1 个行首 TAB 行。

`mykernel/scripts/options_flags.cmake::CMAKE_C_FLAGS`

```text
	-m64 -mcmodel=kernel -fno-pie -fno-pic \
```

### O26 · time 函数金丝雀

物理行 L79，固定提交 `a039d9803ade`，Git Blob 短12 `2e9d5b195559`，32 B，1 LF，1 TAB，1 个行首 TAB 行。

`mykernel/debug/panic.c::panic`

```text
	this_cpu = smp_processor_id();
```

### O27 · 直接 master 配置对照

物理行 L40，固定提交 `e8e60cd19540`，Git Blob 短12 `69f129d529fe`，29 B，1 LF，1 TAB，1 个行首 TAB 行。

`mykernel/scripts/options_flags.cmake::CMAKE_C_FLAGS`

```text
	-m64 -mcmodel=large -fPIE \
```

### O28 · 直接 master 函数对照

物理行 L79，固定提交 `e8e60cd19540`，Git Blob 短12 `a66882bf491d`，36 B，1 LF，1 TAB，1 个行首 TAB 行。

`mykernel/debug/panic.c::panic`

```text
	this_cpu = raw_smp_processor_id();
```

## 历史消费入口

本批按 173 主审 L244–269 的旧记录逐项回查固定 facts 与 DOT，通过 L43–49 的有界裁定消费旧数值。RTC 边界来自历史 148 合同 L103–112 以及 104 主审 L55–61。两批既有记录分别是图补正和历史消费的定位，当前 P2 计数来自上列七个定义。[173 主审](https://github.com/08822407d/MyOS2/blob/9f88faad1f52/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173-review.md#L244-L269) · [148 合同](https://github.com/08822407d/MyOS2/blob/cdd563294349/agent-workspace/lead/MYOS2-LEAD-002/148-user-rtc-wall-clock-contract.md#L103-L112) · [104 主审](https://github.com/08822407d/MyOS2/blob/cdd563294349/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-USER-RTC-WALL-CLOCK-104-review.md#L55-L61)
