---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
record_type: exact_fixed_source_and_history_evidence_171
evidence_class: BYTE_EXACT_FIXED_SOURCE_AND_CORRECTION_LOCATORS
produced_by: gpt-6.2-sol
model_per_owner: gpt-6.2-sol / max
date: '2026-12-01'
base_snapshot: time（分支名）
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/241-kernel-swab-scalar-permutations-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BYTEORDER-24-48-170-review.md
- agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
- agent-workspace/conventions.md
- agent-workspace/lead/MYOS2-LEAD-002/240-kernel-byteorder-24-48-contract.md
- mykernel/include/uapi/linux/swab.h
- mykernel/include/linux/kernel/swab.h
- mykernel/include/linux/kernel/types.h
- mykernel/include/uapi/linux/types.h
- mykernel/include/linux/kernel/asm-generic/int-ll64.h
- mykernel/include/uapi/asm-generic/int-ll64.h
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byteorder-24-48-170/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byteorder-24-48-170/kernel-byteorder-24-48.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byteorder-24-48-170/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byteorder-24-48-170/kernel-byteorder-24-48-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byteorder-24-48-170/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byteorder-24-48-170/evidence.md
- snapshots/round-170/mainline-notes/G00-provenance.json
- snapshots/round-170/author-notes/G00-input-reader.py
- snapshots/round-170/author-notes/X14a-g00.json
- snapshots/round-169/after-lead/objects/verified.json
- snapshots/round-169/after-lead/verified.json
- snapshots/round-170/before-exec/verified.json
status: final
open_questions: []
followup_id: CORE-KERNEL-SWAB-SCALAR-PERMUTATIONS-171
source_pin_short12: a039d9803ade
model_client_effort: max
actual_backend_model: UNATTESTED
actual_reasoning_effort: UNATTESTED
authored_by: MYOS2-LEAD-002-CODEX-EXEC-33
author_display_name: MYOS2-A-X14a 代码分析执行
published_by: MYOS2-A-X14
date_timezone: Asia/Shanghai
phase: 2
corrections_170:
  qualified_id: CORE-KERNEL-BYTEORDER-24-48-170::R170-01
  old_commit_short12: 2779a273de6a
  mainline_close: PENDING
  primary_appendix: facts-and-boundaries.yaml#/corrections_170
  author_status: APPENDIX_READY_FOR_INDEPENDENT_REVIEW
---

# 第171批 · 固定源码与补正证据

输入按固定 Git 物理行记录，局部留存记录以 SHA-256 短12 标识。正式窗与普通定位分别记账。事实表、围栏和文件 EOF 的 TAB/LF 可按各段回读。

## 正式定义体窗口

### F01 · 16 位整字反序的两项

`time@a039d9803ade` · `mykernel/include/uapi/linux/swab.h` · Blob `cdb1158ef2ec` · L15–L16。

89 字节，TAB 10，行首 TAB 2，LF 2。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

定义 L14–L17。

[VERIFIED mykernel/include/uapi/linux/swab.h::___constant_swab16]
```c
				(((__u16)(x) & (__u16)0x00ffU) << 8) |	\
				(((__u16)(x) & (__u16)0xff00U) >> 8))	\
```

### F02 · 32 位整字反序的四项

`time@a039d9803ade` · `mykernel/include/uapi/linux/swab.h` · Blob `cdb1158ef2ec` · L20–L23。

204 字节，TAB 21，行首 TAB 4，LF 4。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

定义 L19–L24。

[VERIFIED mykernel/include/uapi/linux/swab.h::___constant_swab32]
```c
				(((__u32)(x) & (__u32)0x000000ffUL) << 24) |	\
				(((__u32)(x) & (__u32)0x0000ff00UL) <<  8) |	\
				(((__u32)(x) & (__u32)0x00ff0000UL) >>  8) |	\
				(((__u32)(x) & (__u32)0xff000000UL) >> 24))		\
```

### F03 · 64 位整字反序的四个左移项

`time@a039d9803ade` · `mykernel/include/uapi/linux/swab.h` · Blob `cdb1158ef2ec` · L27–L30。

240 字节，TAB 20，行首 TAB 4，LF 4。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

定义 L26–L35。

[VERIFIED mykernel/include/uapi/linux/swab.h::___constant_swab64]
```c
				(((__u64)(x) & (__u64)0x00000000000000ffULL) << 56) |	\
				(((__u64)(x) & (__u64)0x000000000000ff00ULL) << 40) |	\
				(((__u64)(x) & (__u64)0x0000000000ff0000ULL) << 24) |	\
				(((__u64)(x) & (__u64)0x00000000ff000000ULL) <<  8) |	\
```

### F04 · 64 位整字反序的四个右移项

`time@a039d9803ade` · `mykernel/include/uapi/linux/swab.h` · Blob `cdb1158ef2ec` · L31–L34。

239 字节，TAB 20，行首 TAB 4，LF 4。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

定义 L26–L35。

[VERIFIED mykernel/include/uapi/linux/swab.h::___constant_swab64]
```c
				(((__u64)(x) & (__u64)0x000000ff00000000ULL) >>  8) |	\
				(((__u64)(x) & (__u64)0x0000ff0000000000ULL) >> 24) |	\
				(((__u64)(x) & (__u64)0x00ff000000000000ULL) >> 40) |	\
				(((__u64)(x) & (__u64)0xff00000000000000ULL) >> 56))	\
```

### F05 · 交换两个 16 位半字的两项

`time@a039d9803ade` · `mykernel/include/uapi/linux/swab.h` · Blob `cdb1158ef2ec` · L38–L39。

102 字节，TAB 11，行首 TAB 2，LF 2。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

定义 L37–L40。

[VERIFIED mykernel/include/uapi/linux/swab.h::___constant_swahw32]
```c
				(((__u32)(x) & (__u32)0x0000ffffUL) << 16) |	\
				(((__u32)(x) & (__u32)0xffff0000UL) >> 16))		\
```

### F06 · 每个半字内交换字节的两项

`time@a039d9803ade` · `mykernel/include/uapi/linux/swab.h` · Blob `cdb1158ef2ec` · L43–L44。

101 字节，TAB 12，行首 TAB 2，LF 2。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

定义 L42–L45。

[VERIFIED mykernel/include/uapi/linux/swab.h::___constant_swahb32]
```c
				(((__u32)(x) & (__u32)0x00ff00ffUL) << 8) |		\
				(((__u32)(x) & (__u32)0xff00ff00UL) >> 8))		\
```

### F07 · 16 位函数的通用返回

`time@a039d9803ade` · `mykernel/include/uapi/linux/swab.h` · Blob `cdb1158ef2ec` · L58–L58。

34 字节，TAB 2，行首 TAB 1，LF 1。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

定义 L53–L60。

[VERIFIED mykernel/include/uapi/linux/swab.h::__fswab16]
```c
		return ___constant_swab16(val);
```

### F08 · 32 位函数的通用返回

`time@a039d9803ade` · `mykernel/include/uapi/linux/swab.h` · Blob `cdb1158ef2ec` · L67–L67。

34 字节，TAB 2，行首 TAB 1，LF 1。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

定义 L62–L69。

[VERIFIED mykernel/include/uapi/linux/swab.h::__fswab32]
```c
		return ___constant_swab32(val);
```

### F09 · 64 位架构分支先行，随后判半字路径

`time@a039d9803ade` · `mykernel/include/uapi/linux/swab.h` · Blob `cdb1158ef2ec` · L73–L75。

94 字节，TAB 4，行首 TAB 3，LF 3。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

定义 L71–L82。

[VERIFIED mykernel/include/uapi/linux/swab.h::__fswab64]
```c
	#if defined (__arch_swab64)
		return __arch_swab64(val);
	#elif defined(__SWAB_64_THRU_32__)
```

### F10 · 拆两半、各自反序、宽化后组合

`time@a039d9803ade` · `mykernel/include/uapi/linux/swab.h` · Blob `cdb1158ef2ec` · L76–L78。

127 字节，TAB 6，行首 TAB 3，LF 3。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

定义 L71–L82。

[VERIFIED mykernel/include/uapi/linux/swab.h::__fswab64]
```c
		__u32 h = val >> 32;
		__u32 l = val & ((1ULL << 32) - 1);
		return (((__u64)__fswab32(l)) << 32) | ((__u64)(__fswab32(h)));
```

### F11 · 64 位函数的通用整字返回

`time@a039d9803ade` · `mykernel/include/uapi/linux/swab.h` · Blob `cdb1158ef2ec` · L80–L80。

34 字节，TAB 2，行首 TAB 1，LF 1。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

定义 L71–L82。

[VERIFIED mykernel/include/uapi/linux/swab.h::__fswab64]
```c
		return ___constant_swab64(val);
```

### F12 · 换半字函数的通用返回

`time@a039d9803ade` · `mykernel/include/uapi/linux/swab.h` · Blob `cdb1158ef2ec` · L89–L89。

35 字节，TAB 2，行首 TAB 1，LF 1。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

定义 L84–L91。

[VERIFIED mykernel/include/uapi/linux/swab.h::__fswahw32]
```c
		return ___constant_swahw32(val);
```

### F13 · 半字内换字节函数的通用返回

`time@a039d9803ade` · `mykernel/include/uapi/linux/swab.h` · Blob `cdb1158ef2ec` · L98–L98。

35 字节，TAB 2，行首 TAB 1，LF 1。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

定义 L93–L100。

[VERIFIED mykernel/include/uapi/linux/swab.h::__fswahb32]
```c
		return ___constant_swahb32(val);
```

## 普通技术定位

别名、选择、候选类型、源码 EOF 及启动自检。

### O01 · 公开标量名称、别名和 include

`time@a039d9803ade` · `mykernel/include/linux/kernel/swab.h` · Blob `68562875007f` · L5–L12。

187 字节，TAB 7，行首 TAB 7，LF 8。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```c
	#include <uapi/linux/swab.h>

	# define swab16 __swab16
	# define swab32 __swab32
	# define swab64 __swab64
	# define swab __swab
	# define swahw32 __swahw32
	# define swahb32 __swahb32
```

### O02 · 主头文件 include 文本与显式转换说明

`time@a039d9803ade` · `mykernel/include/uapi/linux/swab.h` · Blob `cdb1158ef2ec` · L5–L12。

287 字节，TAB 7，行首 TAB 7，LF 8。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```c
	#include <linux/kernel/types.h>
	#include <linux/kernel/stddef.h>
	#include <asm-generic/bitsperlong.h>
	// #include <asm/swab.h>

	/*
	 * casts are necessary for constants, because we never know how for sure
	 * how U/UL/ULL map to __u16, __u32, __u64. At least not in a portable way.
```

### O03 · __swab16 的 builtin 与常量选择

`time@a039d9803ade` · `mykernel/include/uapi/linux/swab.h` · Blob `cdb1158ef2ec` · L106–L113。

234 字节，TAB 37，行首 TAB 8，LF 8。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```c
	#ifdef __HAVE_BUILTIN_BSWAP16__
	#	define __swab16(x)	(__u16)__builtin_bswap16((__u16)(x))
	#else
	#	define __swab16(x)	(__u16)(							\
					__builtin_constant_p(x) ?					\
						___constant_swab16(x) : __fswab16(x)	\
				)
	#endif
```

### O04 · __swab32 的 builtin 与常量选择

`time@a039d9803ade` · `mykernel/include/uapi/linux/swab.h` · Blob `cdb1158ef2ec` · L119–L126。

234 字节，TAB 37，行首 TAB 8，LF 8。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```c
	#ifdef __HAVE_BUILTIN_BSWAP32__
	#	define __swab32(x)	(__u32)__builtin_bswap32((__u32)(x))
	#else
	#	define __swab32(x)	(__u32)(							\
					__builtin_constant_p(x) ?					\
						___constant_swab32(x) : __fswab32(x)	\
				)
	#endif
```

### O05 · __swab64 的 builtin、常量和 __fswab64

`time@a039d9803ade` · `mykernel/include/uapi/linux/swab.h` · Blob `cdb1158ef2ec` · L132–L139。

234 字节，TAB 36，行首 TAB 8，LF 8。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```c
	#ifdef __HAVE_BUILTIN_BSWAP64__
	#	define __swab64(x) (__u64)__builtin_bswap64((__u64)(x))
	#else
	#	define __swab64(x)	(__u64)(							\
					__builtin_constant_p(x) ?					\
						___constant_swab64(x) : __fswab64(x)	\
				)
	#endif
```

### O06 · unsigned long 接口按 __BITS_PER_LONG 分流的背景

`time@a039d9803ade` · `mykernel/include/uapi/linux/swab.h` · Blob `cdb1158ef2ec` · L141–L148。

188 字节，TAB 10，行首 TAB 8，LF 8。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```c
	static __always_inline unsigned long
	__swab(const unsigned long y) {
	#if __BITS_PER_LONG == 64
		return __swab64(y);
	#else /* __BITS_PER_LONG == 32 */
		return __swab32(y);
	#endif
	}
```

### O07 · __swahw32 的常量与普通函数路线

`time@a039d9803ade` · `mykernel/include/uapi/linux/swab.h` · Blob `cdb1158ef2ec` · L156–L159。

127 字节，TAB 26，行首 TAB 4，LF 4。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```c
	#define __swahw32(x)	(__builtin_constant_p(			\
				(__u32)(x)) ?								\
					___constant_swahw32(x) : __fswahw32(x)	\
			)
```

### O08 · __swahb32 的常量与普通函数路线

`time@a039d9803ade` · `mykernel/include/uapi/linux/swab.h` · Blob `cdb1158ef2ec` · L167–L170。

127 字节，TAB 26，行首 TAB 4，LF 4。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```c
	#define __swahb32(x)	(__builtin_constant_p(			\
				(__u32)(x)) ?								\
					___constant_swahb32(x) : __fswahb32(x)	\
			)
```

### O09 · __fswab16 签名和架构分支

`time@a039d9803ade` · `mykernel/include/uapi/linux/swab.h` · Blob `cdb1158ef2ec` · L53–L57。

130 字节，TAB 6，行首 TAB 5，LF 5。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```c
	static inline __attribute_const__ __u16
	__fswab16(__u16 val) {
	#if defined (__arch_swab16)
		return __arch_swab16(val);
	#else
```

### O10 · __fswab32 签名和架构分支

`time@a039d9803ade` · `mykernel/include/uapi/linux/swab.h` · Blob `cdb1158ef2ec` · L62–L66。

129 字节，TAB 6，行首 TAB 5，LF 5。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```c
	static inline __attribute_const__ __u32
	__fswab32(__u32 val) {
	#if defined(__arch_swab32)
		return __arch_swab32(val);
	#else
```

### O11 · __fswab64 全定义与三条条件路线

`time@a039d9803ade` · `mykernel/include/uapi/linux/swab.h` · Blob `cdb1158ef2ec` · L71–L82。

338 字节，TAB 17，行首 TAB 12，LF 12。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```c
	static inline __attribute_const__ __u64
	__fswab64(__u64 val) {
	#if defined (__arch_swab64)
		return __arch_swab64(val);
	#elif defined(__SWAB_64_THRU_32__)
		__u32 h = val >> 32;
		__u32 l = val & ((1ULL << 32) - 1);
		return (((__u64)__fswab32(l)) << 32) | ((__u64)(__fswab32(h)));
	#else
		return ___constant_swab64(val);
	#endif
	}
```

### O12 · __fswahw32 签名和架构分支

`time@a039d9803ade` · `mykernel/include/uapi/linux/swab.h` · Blob `cdb1158ef2ec` · L84–L88。

126 字节，TAB 6，行首 TAB 5，LF 5。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```c
	static inline __attribute_const__ __u32
	__fswahw32(__u32 val) {
	#ifdef __arch_swahw32
		return __arch_swahw32(val);
	#else
```

### O13 · __fswahb32 签名和架构分支

`time@a039d9803ade` · `mykernel/include/uapi/linux/swab.h` · Blob `cdb1158ef2ec` · L93–L97。

126 字节，TAB 6，行首 TAB 5，LF 5。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```c
	static inline __attribute_const__ __u32
	__fswahb32(__u32 val) {
	#ifdef __arch_swahb32
		return __arch_swahb32(val);
	#else
```

### O14 · 内核类型头至 UAPI 的候选 include

`time@a039d9803ade` · `mykernel/include/linux/kernel/types.h` · Blob `ef531baa8317` · L1–L8。

170 字节，TAB 3，行首 TAB 3，LF 8。
`quote_ends_lf=yes`，`source_eof_lf=no`，`reaches_source_eof=no`。

```c
/* SPDX-License-Identifier: GPL-2.0 */
#ifndef _LINUX_TYPES_H
#define _LINUX_TYPES_H

	#define __EXPORTED_HEADERS__
	#include <uapi/linux/types.h>

	#ifndef __ASSEMBLY__
```

### O15 · UAPI 类型头到同名 int-ll64 的 include

`time@a039d9803ade` · `mykernel/include/uapi/linux/types.h` · Blob `a4b78ee2a072` · L1–L8。

199 字节，TAB 5，行首 TAB 3，LF 8。
`quote_ends_lf=yes`，`source_eof_lf=no`，`reaches_source_eof=no`。

```c
/* SPDX-License-Identifier: GPL-2.0 WITH Linux-syscall-note */
#ifndef _UAPI_LINUX_TYPES_H
#define _UAPI_LINUX_TYPES_H

	#include <asm-generic/int-ll64.h>

	#ifndef __ASSEMBLY__
	#	ifndef	__KERNEL__
```

### O16 · 内核同名候选头的底层类型 include

`time@a039d9803ade` · `mykernel/include/linux/kernel/asm-generic/int-ll64.h` · Blob `101d49bbd30f` · L8–L21。

291 字节，TAB 25，行首 TAB 9，LF 14。
`quote_ends_lf=yes`，`source_eof_lf=no`，`reaches_source_eof=no`。

```c
#ifndef _ASM_GENERIC_INT_LL64_H
#define _ASM_GENERIC_INT_LL64_H

#include <uapi/asm-generic/int-ll64.h>

	#ifndef __ASSEMBLY__
		typedef __s8	s8;
		typedef __u8	u8;
		typedef __s16	s16;
		typedef __u16	u16;
		typedef __s32	s32;
		typedef __u32	u32;
		typedef __s64	s64;
		typedef __u64	u64;
```

### O17 · __u16、__u32、__u64 的基础类型候选文本

`time@a039d9803ade` · `mykernel/include/uapi/asm-generic/int-ll64.h` · Blob `14802a5ae5f4` · L20–L35。

362 字节，TAB 42，行首 TAB 13，LF 16。
`quote_ends_lf=yes`，`source_eof_lf=no`，`reaches_source_eof=no`。

```c
		typedef signed char		__s8;
		typedef unsigned char	__u8;

		typedef signed short	__s16;
		typedef unsigned short	__u16;

		typedef signed int		__s32;
		typedef unsigned int	__u32;

		#ifdef __GNUC__
			typedef signed long long	__s64;
			typedef unsigned long long	__u64;
		#else
			typedef signed long long	__s64;
			typedef unsigned long long	__u64;
		#endif
```

### O18 · 主头文件末行和真实终末 LF

`time@a039d9803ade` · `mykernel/include/uapi/linux/swab.h` · Blob `cdb1158ef2ec` · L309–L310。

33 字节，TAB 0，行首 TAB 0，LF 2。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=yes`。

```c

#endif /* _UAPI_LINUX_SWAB_H */
```

### O19 · 启动自检公约，与固定 lead 字节相同

`master@e8e60cd19540` · `agent-workspace/conventions.md` · Blob `ca21465d1319` · L6–L6。

196 字节，TAB 0，行首 TAB 0，LF 1。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```text
2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。
```

### O20 · time 的编译选项金丝雀原句

`time@a039d9803ade` · `mykernel/scripts/options_flags.cmake` · Blob `6019436417ad` · L41–L41。

42 字节，TAB 1，行首 TAB 1，LF 1。
`quote_ends_lf=yes`，`source_eof_lf=no`，`reaches_source_eof=no`。

```text
	-m64 -mcmodel=kernel -fno-pie -fno-pic \
```

### O21 · time 的 panic 金丝雀原句

`time@a039d9803ade` · `mykernel/debug/panic.c` · Blob `2e9d5b195559` · L79–L79。

32 字节，TAB 1，行首 TAB 1，LF 1。
`quote_ends_lf=yes`，`source_eof_lf=no`，`reaches_source_eof=no`。

```c
	this_cpu = smp_processor_id();
```

### O22 · 固定配置文本的无终末 LF 段

`time@a039d9803ade` · `mykernel/scripts/options_flags.cmake` · Blob `6019436417ad` · L81–L85。

174 字节，TAB 4，行首 TAB 4，LF 4。
`quote_ends_lf=no`，`source_eof_lf=no`，`reaches_source_eof=yes`。

闭合围栏前添加一处排版 LF，YAML quote 保存实际字节。

```text
	${PROJECT_SOURCE_DIR}/include/linux/kernel
	${PROJECT_SOURCE_DIR}/arch/${ARCH}
	${PROJECT_SOURCE_DIR}/arch/${ARCH}/include
	${PROJECT_SOURCE_DIR}/arch/${ARCH}/include/uapi
)
```

## corrections_170

`CORE-KERNEL-BYTEORDER-24-48-170::R170-01`，`mainline_close=PENDING`。P01–P06 核旧六件原头及实际缺项。P07–P12 核原 G00 叙述、审阅裁定及公约。L01–L09 核各时点和读取路径。六个旧 Blob 的追加字段和 `supersedes` 见主文与 facts。

## 补正的固定 Git 片段

### P01 · 旧 MANIFEST 头和原必需字段

`exec@2779a273de6a` · `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byteorder-24-48-170/MANIFEST.md` · Blob `294527553511` · L1–L44。

1989 字节，TAB 0，行首 TAB 0，LF 44。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```text
---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-BYTEORDER-24-48-170
conversation_display_name: MYOS2-A-X14a 代码分析执行
authored_by: MYOS2-LEAD-002-CODEX-EXEC-33
published_by: MYOS2-A-X14
produced_by: gpt-6.2-sol
model_per_owner: gpt-6.2-sol / max
client_selected_model: gpt-6.2-sol
client_selected_reasoning_effort: max
actual_backend_model: UNATTESTED
actual_reasoning_effort: UNATTESTED
date: '2026-12-01'
date_timezone: Asia/Shanghai
phase: 2
base_snapshot: time（分支名）
source_pin_short12: a039d9803ade
status: final
record_type: author_candidate_manifest_170
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
- agent-workspace/lead/MYOS2-LEAD-002/240-kernel-byteorder-24-48-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-HEX-GROUPED-FORMAT-169-review.md
- agent-workspace/lead/MYOS2-LEAD-002/237a-168-evidence-window-clarification.md
- agent-workspace/lead/MYOS2-LEAD-002/239-codex-local-migration/02-model-collaboration.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hex-grouped-format-169/MANIFEST.md
- mykernel/include/linux/kernel/asm-generic/unaligned.h
- mykernel/include/linux/kernel/types.h
- mykernel/include/uapi/linux/types.h
- mykernel/include/linux/kernel/asm-generic/int-ll64.h
- mykernel/include/uapi/asm-generic/int-ll64.h
- agent-workspace/conventions.md
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
- mykernel/lib/digit/hexdump.c
- mykernel/lib/printf/vsprintf.c
- mykernel/include/linux/kernel/hex.h
- mykernel/include/linux/kernel/ctype.h
- mykernel/lib/ctype.c
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hex-grouped-format-169/kernel-hex-grouped-format.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hex-grouped-format-169/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hex-grouped-format-169/kernel-hex-grouped-format-paths.dot
open_questions: []
```

### P02 · 旧主文从标题和正文开始

`exec@2779a273de6a` · `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byteorder-24-48-170/kernel-byteorder-24-48.md` · Blob `1af874337ff3` · L1–L5。

685 字节，TAB 0，行首 TAB 0，LF 5。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```text
# 第170批 · 24位与48位字段的读写和字节序

这组给定对象上的同序写读恢复 24 或 48 个低位。24 位异序读回把三个字段字节逆序。BE48 读把高三项先转成 `u64`，写的六次赋值分别取右移结果的低八位。下述十行在每行重置的有效 `u8[12]` 对象内推导。

[240 合同](https://github.com/08822407d/MyOS2/blob/364941dd8452/agent-workspace/lead/MYOS2-LEAD-002/240-kernel-byteorder-24-48-contract.md) · [唯一发令](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7303893598) · [固定头文件](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/unaligned.h)
```

### P03 · 旧 facts 原头及 evidence_class

`exec@2779a273de6a` · `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byteorder-24-48-170/facts-and-boundaries.yaml` · Blob `00c6b9d720ff` · L1–L44。

2048 字节，TAB 0，行首 TAB 0，LF 44。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```text
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-BYTEORDER-24-48-170
conversation_display_name: MYOS2-A-X14a 代码分析执行
authored_by: MYOS2-LEAD-002-CODEX-EXEC-33
published_by: MYOS2-A-X14
produced_by: gpt-6.2-sol
model_per_owner: gpt-6.2-sol / max
client_selected_model: gpt-6.2-sol
client_selected_reasoning_effort: max
actual_backend_model: UNATTESTED
actual_reasoning_effort: UNATTESTED
date: '2026-12-01'
date_timezone: Asia/Shanghai
phase: 2
base_snapshot: time（分支名）
source_pin_short12: a039d9803ade
status: final
record_type: bounded_facts_and_boundaries_170
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
- agent-workspace/lead/MYOS2-LEAD-002/240-kernel-byteorder-24-48-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-HEX-GROUPED-FORMAT-169-review.md
- agent-workspace/lead/MYOS2-LEAD-002/237a-168-evidence-window-clarification.md
- agent-workspace/lead/MYOS2-LEAD-002/239-codex-local-migration/02-model-collaboration.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hex-grouped-format-169/MANIFEST.md
- mykernel/include/linux/kernel/asm-generic/unaligned.h
- mykernel/include/linux/kernel/types.h
- mykernel/include/uapi/linux/types.h
- mykernel/include/linux/kernel/asm-generic/int-ll64.h
- mykernel/include/uapi/asm-generic/int-ll64.h
- agent-workspace/conventions.md
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
- mykernel/lib/digit/hexdump.c
- mykernel/lib/printf/vsprintf.c
- mykernel/include/linux/kernel/hex.h
- mykernel/include/linux/kernel/ctype.h
- mykernel/lib/ctype.c
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hex-grouped-format-169/kernel-hex-grouped-format.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hex-grouped-format-169/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hex-grouped-format-169/kernel-hex-grouped-format-paths.dot
open_questions: []
evidence_class: SOURCE_WINDOWS_AND_CONDITIONAL_STATIC_MODEL
```

### P04 · 旧 DOT 标题、原注释及 digraph 起首

`exec@2779a273de6a` · `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byteorder-24-48-170/kernel-byteorder-24-48-paths.dot` · Blob `b94b3920651e` · L1–L4。

198 字节，TAB 0，行首 TAB 0，LF 4。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```text
// CORE-KERNEL-BYTEORDER-24-48-170
// authored_by MYOS2-LEAD-002-CODEX-EXEC-33
// source time@a039d9803ade; R169-01 supersedes old exec@aaf492aaacbd edges via facts
digraph kernel_byteorder_24_48 {
```

### P05 · 旧延期头和原必需字段

`exec@2779a273de6a` · `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byteorder-24-48-170/deferred-findings.yaml` · Blob `ae4a58dfd511` · L1–L44。

1982 字节，TAB 0，行首 TAB 0，LF 44。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```text
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-BYTEORDER-24-48-170
conversation_display_name: MYOS2-A-X14a 代码分析执行
authored_by: MYOS2-LEAD-002-CODEX-EXEC-33
published_by: MYOS2-A-X14
produced_by: gpt-6.2-sol
model_per_owner: gpt-6.2-sol / max
client_selected_model: gpt-6.2-sol
client_selected_reasoning_effort: max
actual_backend_model: UNATTESTED
actual_reasoning_effort: UNATTESTED
date: '2026-12-01'
date_timezone: Asia/Shanghai
phase: 2
base_snapshot: time（分支名）
source_pin_short12: a039d9803ade
status: final
record_type: deferred_findings_170
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
- agent-workspace/lead/MYOS2-LEAD-002/240-kernel-byteorder-24-48-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-HEX-GROUPED-FORMAT-169-review.md
- agent-workspace/lead/MYOS2-LEAD-002/237a-168-evidence-window-clarification.md
- agent-workspace/lead/MYOS2-LEAD-002/239-codex-local-migration/02-model-collaboration.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hex-grouped-format-169/MANIFEST.md
- mykernel/include/linux/kernel/asm-generic/unaligned.h
- mykernel/include/linux/kernel/types.h
- mykernel/include/uapi/linux/types.h
- mykernel/include/linux/kernel/asm-generic/int-ll64.h
- mykernel/include/uapi/asm-generic/int-ll64.h
- agent-workspace/conventions.md
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
- mykernel/lib/digit/hexdump.c
- mykernel/lib/printf/vsprintf.c
- mykernel/include/linux/kernel/hex.h
- mykernel/include/linux/kernel/ctype.h
- mykernel/lib/ctype.c
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hex-grouped-format-169/kernel-hex-grouped-format.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hex-grouped-format-169/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hex-grouped-format-169/kernel-hex-grouped-format-paths.dot
open_questions: []
D00:
```

### P06 · 旧 evidence 原先的题头与散文归属

`exec@2779a273de6a` · `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byteorder-24-48-170/evidence.md` · Blob `50cfa2b6bf1a` · L1–L7。

464 字节，TAB 0，行首 TAB 0，LF 7。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```text
# 170 源码与旧物证据

X14a 作者 `MYOS2-LEAD-002-CODEX-EXEC-33`。固定源码 `time@a039d9803ade`，旧成品 `exec@aaf492aaacbd`。行号按固定 Git 对象的物理行，Blob 短12 取实际对象身份。围栏和 facts 的 quote 使用同一固定文本。TAB、空行、片段终末 LF 与源 EOF 都按原字节记载。

## 正式定义体窗口

据 240 列 13 个正式窗，每窗在所列函数体内。F09 和 F10 属同一 BE48 写定义。
```

### P07 · 旧 MANIFEST 原 G00 字段

`exec@2779a273de6a` · `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byteorder-24-48-170/MANIFEST.md` · Blob `294527553511` · L65–L72。

311 字节，TAB 0，行首 TAB 0，LF 8。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```text
REPO_REFS_SYNCED: PASS
DISCUSSION_SYNCED: PASS
G00: PASS
g00:
  started: '2026-12-01T15:28:00+08:00'
  finished: '2026-12-01T15:28:01+08:00'
  fresh_parent_snapshot_time: '2026-12-01T15:22:21+08:00'
  fresh_parent_scope: 父任务联网取得原始四 ref、PR 与评论；本席回读原始响应及固定 Git
```

### P08 · 旧 MANIFEST 当时的 G00 叙述

`exec@2779a273de6a` · `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byteorder-24-48-170/MANIFEST.md` · Blob `294527553511` · L624–L628。

1126 字节，TAB 0，行首 TAB 0，LF 5。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```text
## 作者 G00

本人核对父任务 15:22:21（上海时间）留下的四个 ref、两条 PR 的元数据和逐页响应，直至空页，另核直接评论、标记账和本机四工作区。原始响应是父任务联网取得。作者回读的范围和实际时刻见 `g00`。四棵固定原树的根、各路径、模式、类型、对象 ID 和长度一致；lead 本轮已有三个新增和工作令追加，原 exec 的 2344 个非树对象仍在基线，169 六 Blob 已重新读取。两条 PR 的 base 元数据短12 是 `de3bb1df906a`，直接 master 是 `e8e60cd19540`。

两条 PR 原讨论四字段、reviews 和行评核对一致，各自比 169 作者发表后新增一条已知主线评论。127 个正标记唯一，66 个负标记未占用，170 作者、独审和判闭的三个标记在负标记中。约定新目录在固定树没有相应项，父任务的共享候选区为空。本次使用作者专属临时目录。 [169 与 170 主线回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7303893598) · [PR16 导航](https://github.com/08822407d/MyOS2/pull/16#issuecomment-7303901951)
```

### P09 · 170 主线裁定原文与追加时点核证

`lead@1f5946b93eb1` · `agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BYTEORDER-24-48-170-review.md` · Blob `191499683657` · L47–L49。

1155 字节，TAB 0，行首 TAB 0，LF 3。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```text
`CORE-KERNEL-BYTEORDER-24-48-170::R170-01` 为局部文档退回。主文、证据和 DOT 缺逐件 YAML 头，MANIFEST 与延期记录缺工作令规定的 `evidence_class`，MANIFEST 缺少本组六件各自的消费说明。归属可以由固定提交、作者回执和现存表头查得。171 须在新增材料里给出按六个旧 Blob 定位的补充元数据及使用说明。旧文件字节和技术裁定均保留。

**主线追加核实了 G00 的输入路径。** 本机作者原核对脚本第11、79、257行分别读取 `round-170/before-exec`、其 `verified.json` 及该对象的 `at`。父任务当时的终端成功返回首次全分页取证时间 15:22:21（上海）；15:28 的作者结果保存了同一时间。`g00` 指向的是上一轮的基线，元数据时间 15:19:18，原对象回读时间 15:19:11。本轮写前再查的 15:41:04 刷新了 `before-exec`。首次的分页原件未单独封存。故可证 15:22:21 的核查确有其事，现存原页不能重新证明该时点的每个字节。后续补正并列这四个来源与时刻。独审原文保留其交回时掌握的证据，追加核证由 X14 负责。
```

### P10 · X14b 在当时独审范围内提出的文档缺项

`lead@1f5946b93eb1` · `agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BYTEORDER-24-48-170-review.md` · Blob `191499683657` · L132–L144。

3195 字节，TAB 0，行首 TAB 0，LF 13。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```text
## 二、170 的两项局部文档退回

**1. G00 的原始采集时点和所列时点需要分列。** `S/MANIFEST.md` L68–72 把 `fresh_parent_snapshot_time` 记为上海时间 15:22:21，L626 又将四 ref、PR 元数据和分页归于父任务在该时点留下的材料。作者随附的 G00 账沿用此数。实际的 `snapshots/round-170/g00` 是指向 `../round-169/after-lead` 的符号链接。目标 `objects/verified.json` 记 15:19:11，目标 `verified.json` 记 15:19:18，两者的阶段均为 `after-lead`。本席读到同一组原始树、四 ref、两条 PR、分页和标记。链接本机创建记录落在 15:22，链接时间不能给目标响应重新定时。

本席又将这套 G00 与 `round-170/before-exec` 15:41:04 的四 ref、原讨论四字段、reviews、行评及标记对照，内容一致。作者的 15:28:00–15:28:01 是其所记本地回读起止。给消费者的准确口径是“采用 15:19 已留存的网络响应，后续参考／复核时间另列”。现有指定 G00 路径不足以证明 15:22:21 又采了一套四 ref 和全分页原始响应。若该时刻另有独立采集，应使其原始响应和归属可定位。此项影响前置证据的新鲜度陈述，后置发表 G04 有自己完整的 15:41 原始链。

**2. 独立文件的 YAML 归属与 MANIFEST 的逐件目录不完整。** 固定 `agent-workspace/conventions.md` L9 要求 MANIFEST 给每个文件一行说明，并说明覆盖及后续消费。L13–22 要求每个产出文件以 YAML 元数据开始。`agent-workspace/README.md` L39–41（Blob `1deef3891013`）与 `K/00-work-order.md` L143–145 的记录纪律可交叉定位。240 L52 指定六个文件并要求记录作者及发布者，239 更新了本轮身份和模型值。

- 主文 L1–5 从标题和正文开始。证据 L1–5 有作者和两个固定提交的散文说明。图 L1–4 只有主题、作者、源码／旧物的三行注释。这三件缺逐件 YAML 头，独立提取时不能从本件头部取得模型、日期、输入、状态等公约字段。169 固定件的 DOT 还可查到注释内的 YAML 头写法。
- MANIFEST、事实、延期三件有主要字段及双归属。若按工作令 L144 的扩展字段核对，事实 L44 有 `evidence_class`，MANIFEST 和延期的顶层记录缺此键。三件中已存在的作者和发布者归属正确。
- MANIFEST L528–617 载明条件、计数、待验和六新增预期，L620–638 说明接收及整体覆盖。全件没有 170 六文件逐件说明和逐件消费入口。其 `inputs_read`、`reading_ledger` 中出现的 169 文件是历史输入。本表可用于据实定位 170 包，作者外部冻结清单也保留了六件 EOF。外部清单不能给已分离的三件补上自身元数据。

建议主线把实证的时点、三件头部缺项、另两处扩展键以及六件消费目录列入局部追加记录。当前内容作者可由 MANIFEST、发表回执与 Blob 联合恢复。建议保留每个旧 Blob 的实际状况，后续补正与原件逐项关联。作者的 `new_D00: []` 和 `mainline_close=PENDING` 是冻结前的作者状态。本席提交建议，正式取号和判闭归 X14。
```

### P11 · 逐件 YAML 完整字段要求

`lead@1f5946b93eb1` · `agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md` · Blob `fa214b2e4604` · L143–L144。

270 字节，TAB 0，行首 TAB 0，LF 2。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```text
## 8. 记录纪律
- 每个文件 YAML 头：task_id / track_id / record_type / evidence_class / produced_by / model_per_owner / date / base_snapshot（写分支名；可加从连接器复制的 12 位短 SHA 并标"短 SHA"）/ inputs_read / status / open_questions。
```

### P12 · 公约的逐件说明、覆盖和 YAML 头

`lead@1f5946b93eb1` · `agent-workspace/conventions.md` · Blob `ca21465d1319` · L9–L23。

654 字节，TAB 0，行首 TAB 0，LF 15。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

````text
5. **必交 MANIFEST**：你的 results 目录里必须有 `MANIFEST.md`：逐文件一行说明＋覆盖状态（做完了什么、明确没做什么）＋后续 agent 该怎么消费。没做完不丢分，没写清楚才丢分。

## §2 产出格式

每个产出文件以 YAML 头开始：

```yaml
task_id: MYOS2-DR-0NN
produced_by: <模型/产品名>（如 ChatGPT Pro / GPT-5.x）
date: 2026-09-0X
base_snapshot: 实际所读分支 @ commit（期望 time @ a039d980；降级读了 master 就如实写 master @ 63f0785c）
inputs_read: [实际读过的仓库路径列表]
status: draft | final
open_questions: [未解决的问题，可为空]
```
````

## 补正的本机留存片段

### L01 · 主线记录的基线时间、首次命令及作者输入

`local_snapshot` · `snapshots/round-170/mainline-notes/G00-provenance.json` · SHA-256 短12 `b0a44074ab32` · L3–L6。

277 字节，TAB 0，行首 TAB 0，LF 4。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```text
  "previous_published_at": "2026-12-01T15:19:18+08:00",
  "first_parent_preflight_time_seen_in_command_result_and_author_summary": "2026-12-01T15:22:21+08:00",
  "actual_author_input_subdir": "round-170/before-exec",
  "author_reader_file": "author-notes/G00-input-reader.py",
```

### L02 · 作者留痕、写前复查与初次页未另存

`local_snapshot` · `snapshots/round-170/mainline-notes/G00-provenance.json` · SHA-256 短12 `b0a44074ab32` · L8–L10。

278 字节，TAB 0，行首 TAB 0，LF 3。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```text
  "author_stored_result": "author-notes/X14a-g00.json",
  "subsequent_parent_prepublication_time": "2026-12-01T15:41:04+08:00",
  "limitation": "首次 before-exec 整页快照在发表前刷新，首次完整原页未作为独立副本保存。g00 是上轮发表后基线。"
```

### L03 · 旧自写读取器的实际输入目录来源

`local_snapshot` · `snapshots/round-170/author-notes/G00-input-reader.py` · SHA-256 短12 `7677e236b429` · L9–L14。

262 字节，TAB 0，行首 TAB 0，LF 6。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```text
root = Path('/home/cheyh/projs/myos2-x14-local')
snapshots = root / 'snapshots'
current = snapshots / 'round-170/before-exec'
prior = snapshots / 'round-169/after-exec'
lead_publication = snapshots / 'round-169/after-lead'
objects = lead_publication / 'objects'
```

### L04 · 旧读取器取得 verified 对象

`local_snapshot` · `snapshots/round-170/author-notes/G00-input-reader.py` · SHA-256 短12 `7677e236b429` · L77–L81。

252 字节，TAB 0，行首 TAB 0，LF 5。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```text
def run():
    started = datetime.now().astimezone().isoformat(timespec='seconds')
    expected = read_json(current/'verified.json')
    prior_verified = read_json(prior/'verified.json')
    parent_objects_verified = read_json(objects/'verified.json')
```

### L05 · 旧读取器把该对象 at 保存到作者结果

`local_snapshot` · `snapshots/round-170/author-notes/G00-input-reader.py` · SHA-256 短12 `7677e236b429` · L257–L259。

299 字节，TAB 0，行首 TAB 0，LF 3。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```text
    return {'started':started,'finished':finished,'fresh_parent_snapshot_time':expected['at'],
            'fresh_parent_scope':'父任务联网取得原始四 ref、PR 与评论；本席回读原始响应及固定 Git',
            'refs':refs,'trees':tree_log,'old_lead_non_tree':len(old_leaves),
```

### L06 · 作者输出的起止、父快照时间和归属

`local_snapshot` · `snapshots/round-170/author-notes/X14a-g00.json` · SHA-256 短12 `639321248a76` · L2–L5。

263 字节，TAB 0，行首 TAB 0，LF 4。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```text
  "started": "2026-12-01T15:28:00+08:00",
  "finished": "2026-12-01T15:28:01+08:00",
  "fresh_parent_snapshot_time": "2026-12-01T15:22:21+08:00",
  "fresh_parent_scope": "父任务联网取得原始四 ref、PR 与评论；本席回读原始响应及固定 Git",
```

### L07 · 上轮对象响应 15:19:11

`local_snapshot` · `snapshots/round-169/after-lead/objects/verified.json` · SHA-256 短12 `56062457988c` · L2–L3。

62 字节，TAB 0，行首 TAB 0，LF 2。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```text
  "at": "2026-12-01T15:19:11+08:00",
  "stage": "after-lead",
```

### L08 · 上轮元数据响应 15:19:18

`local_snapshot` · `snapshots/round-169/after-lead/verified.json` · SHA-256 短12 `9aac6591f79b` · L2–L3。

62 字节，TAB 0，行首 TAB 0，LF 2。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```text
  "at": "2026-12-01T15:19:18+08:00",
  "stage": "after-lead",
```

### L09 · 现存写前复查响应 15:41:04

`local_snapshot` · `snapshots/round-170/before-exec/verified.json` · SHA-256 短12 `dc2b62f4c173` · L2–L3。

63 字节，TAB 0，行首 TAB 0，LF 2。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```text
  "at": "2026-12-01T15:41:04+08:00",
  "stage": "before-exec",
```
