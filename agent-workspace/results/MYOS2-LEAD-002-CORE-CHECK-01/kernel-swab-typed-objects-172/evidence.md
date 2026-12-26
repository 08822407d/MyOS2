---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
record_type: exact_fixed_definitions_and_correction_evidence_172
evidence_class: BYTE_EXACT_SOURCE_AND_HISTORICAL_DOCUMENT_LOCATORS
produced_by: gpt-6.2-sol
model_per_owner: gpt-6.2-sol / max
date: '2026-12-01'
base_snapshot: time（分支名）
inputs_read:
- mykernel/include/uapi/linux/swab.h
- mykernel/include/linux/kernel/swab.h
- mykernel/include/linux/kernel/types.h
- mykernel/include/uapi/linux/types.h
- mykernel/include/linux/kernel/asm-generic/int-ll64.h
- mykernel/include/uapi/asm-generic/int-ll64.h
- agent-workspace/lead/MYOS2-LEAD-002/242-kernel-swab-typed-objects-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
- agent-workspace/conventions.md
- agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md
- agent-workspace/lead/MYOS2-LEAD-002/241-kernel-swab-scalar-permutations-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-SWAB-SCALAR-PERMUTATIONS-171-review.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byteorder-24-48-170/kernel-byteorder-24-48.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byteorder-24-48-170/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byteorder-24-48-170/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-swab-scalar-permutations-171/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byteorder-24-48-170/MANIFEST.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-HEX-GROUPED-FORMAT-169-review.md
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
- mykernel/include/linux/kernel/asm-generic/unaligned.h
- mykernel/lib/digit/hexdump.c
- mykernel/lib/printf/vsprintf.c
- mykernel/include/linux/kernel/hex.h
- mykernel/include/linux/kernel/ctype.h
- mykernel/lib/ctype.c
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hex-grouped-format-169/kernel-hex-grouped-format.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hex-grouped-format-169/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hex-grouped-format-169/kernel-hex-grouped-format-paths.dot
status: final
open_questions: []
followup_id: CORE-KERNEL-SWAB-TYPED-OBJECTS-172
authored_by: MYOS2-LEAD-002-CODEX-EXEC-33
published_by: MYOS2-A-X14
model_client_effort: max
actual_backend_model: UNATTESTED
actual_reasoning_effort: UNATTESTED
phase: 2
source_pin_short12: a039d9803ade
date_timezone: Asia/Shanghai
corrections_170:
  qualified_id: CORE-KERNEL-BYTEORDER-24-48-170::R170-01
  mainline_close: PENDING
  author_state: TWO_FINAL_LISTS_READY_FOR_MAINLINE_REVIEW
  machine_entry: facts-and-boundaries.yaml#/corrections_170/input_list_patches
---

# 第172批 · 固定定义与补录原文

引文以固定 Git 物理行计，机器 quote 与围栏均回读原字节。TAB、片段终末 LF、全文 EOF 和来源 Blob 各自有记录。

## 正式定义体窗口

### F01 · 类型化读取与标量值返回

`time@a039d9803ade` · `mykernel/include/uapi/linux/swab.h` · Blob `cdb1158ef2ec` · L181–L181。

23 字节，TAB 2，行首 TAB 1，LF 1。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

定义 L176–L183。

[VERIFIED mykernel/include/uapi/linux/swab.h::__swab16p]
```c
		return __swab16(*p);
```

### F02 · 类型化读取与标量值返回

`time@a039d9803ade` · `mykernel/include/uapi/linux/swab.h` · Blob `cdb1158ef2ec` · L194–L194。

23 字节，TAB 2，行首 TAB 1，LF 1。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

定义 L189–L196。

[VERIFIED mykernel/include/uapi/linux/swab.h::__swab32p]
```c
		return __swab32(*p);
```

### F03 · 类型化读取与标量值返回

`time@a039d9803ade` · `mykernel/include/uapi/linux/swab.h` · Blob `cdb1158ef2ec` · L207–L207。

23 字节，TAB 2，行首 TAB 1，LF 1。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

定义 L202–L209。

[VERIFIED mykernel/include/uapi/linux/swab.h::__swab64p]
```c
		return __swab64(*p);
```

### F04 · 类型化读取与标量值返回

`time@a039d9803ade` · `mykernel/include/uapi/linux/swab.h` · Blob `cdb1158ef2ec` · L222–L222。

24 字节，TAB 2，行首 TAB 1，LF 1。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

定义 L217–L224。

[VERIFIED mykernel/include/uapi/linux/swab.h::__swahw32p]
```c
		return __swahw32(*p);
```

### F05 · 类型化读取与标量值返回

`time@a039d9803ade` · `mykernel/include/uapi/linux/swab.h` · Blob `cdb1158ef2ec` · L237–L237。

24 字节，TAB 2，行首 TAB 1，LF 1。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

定义 L232–L239。

[VERIFIED mykernel/include/uapi/linux/swab.h::__swahb32p]
```c
		return __swahb32(*p);
```

### F06 · 取得 p 接口返回并原位赋值

`time@a039d9803ade` · `mykernel/include/uapi/linux/swab.h` · Blob `cdb1158ef2ec` · L250–L250。

21 字节，TAB 2，行首 TAB 1，LF 1。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

定义 L245–L252。

[VERIFIED mykernel/include/uapi/linux/swab.h::__swab16s]
```c
		*p = __swab16p(p);
```

### F07 · 取得 p 接口返回并原位赋值

`time@a039d9803ade` · `mykernel/include/uapi/linux/swab.h` · Blob `cdb1158ef2ec` · L262–L262。

21 字节，TAB 2，行首 TAB 1，LF 1。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

定义 L257–L264。

[VERIFIED mykernel/include/uapi/linux/swab.h::__swab32s]
```c
		*p = __swab32p(p);
```

### F08 · 取得 p 接口返回并原位赋值

`time@a039d9803ade` · `mykernel/include/uapi/linux/swab.h` · Blob `cdb1158ef2ec` · L275–L275。

21 字节，TAB 2，行首 TAB 1，LF 1。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

定义 L270–L277。

[VERIFIED mykernel/include/uapi/linux/swab.h::__swab64s]
```c
		*p = __swab64p(p);
```

### F09 · 取得 p 接口返回并原位赋值

`time@a039d9803ade` · `mykernel/include/uapi/linux/swab.h` · Blob `cdb1158ef2ec` · L290–L290。

22 字节，TAB 2，行首 TAB 1，LF 1。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

定义 L285–L292。

[VERIFIED mykernel/include/uapi/linux/swab.h::__swahw32s]
```c
		*p = __swahw32p(p);
```

### F10 · 取得 p 接口返回并原位赋值

`time@a039d9803ade` · `mykernel/include/uapi/linux/swab.h` · Blob `cdb1158ef2ec` · L305–L305。

22 字节，TAB 2，行首 TAB 1，LF 1。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

定义 L300–L307。

[VERIFIED mykernel/include/uapi/linux/swab.h::__swahb32s]
```c
		*p = __swahb32p(p);
```

### F11 · 条件、当前元素调用与局部指针递进

`time@a039d9803ade` · `mykernel/include/linux/kernel/swab.h` · Blob `68562875007f` · L26–L28。

47 字节，TAB 8，行首 TAB 3，LF 3。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

定义 L24–L30。

[VERIFIED mykernel/include/linux/kernel/swab.h::swab16_array]
```c
		while (words--) {
			swab16s(buf);
			buf++;
```

### F12 · 条件、当前元素调用与局部指针递进

`time@a039d9803ade` · `mykernel/include/linux/kernel/swab.h` · Blob `68562875007f` · L34–L36。

47 字节，TAB 8，行首 TAB 3，LF 3。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

定义 L32–L38。

[VERIFIED mykernel/include/linux/kernel/swab.h::swab32_array]
```c
		while (words--) {
			swab32s(buf);
			buf++;
```

### F13 · 条件、当前元素调用与局部指针递进

`time@a039d9803ade` · `mykernel/include/linux/kernel/swab.h` · Blob `68562875007f` · L42–L44。

47 字节，TAB 8，行首 TAB 3，LF 3。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

定义 L40–L46。

[VERIFIED mykernel/include/linux/kernel/swab.h::swab64_array]
```c
		while (words--) {
			swab64s(buf);
			buf++;
```

## 普通技术与规范定位

### O01 · 接口头 include 与标量、p、s 别名

`time@a039d9803ade` · `mykernel/include/linux/kernel/swab.h` · Blob `68562875007f` · L5–L22。

475 字节，TAB 17，行首 TAB 17，LF 18。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```c
	#include <uapi/linux/swab.h>

	# define swab16 __swab16
	# define swab32 __swab32
	# define swab64 __swab64
	# define swab __swab
	# define swahw32 __swahw32
	# define swahb32 __swahb32
	# define swab16p __swab16p
	# define swab32p __swab32p
	# define swab64p __swab64p
	# define swahw32p __swahw32p
	# define swahb32p __swahb32p
	# define swab16s __swab16s
	# define swab32s __swab32s
	# define swab64s __swab64s
	# define swahw32s __swahw32s
	# define swahb32s __swahb32s
```

### O02 · swab16p 的签名和架构条件

`time@a039d9803ade` · `mykernel/include/uapi/linux/swab.h` · Blob `cdb1158ef2ec` · L176–L180。

117 字节，TAB 6，行首 TAB 5，LF 5。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```c
	static __always_inline __u16
	__swab16p(const __u16 *p) {
	#ifdef __arch_swab16p
		return __arch_swab16p(p);
	#else
```

### O03 · swab32p 的签名和架构条件

`time@a039d9803ade` · `mykernel/include/uapi/linux/swab.h` · Blob `cdb1158ef2ec` · L189–L193。

117 字节，TAB 6，行首 TAB 5，LF 5。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```c
	static __always_inline __u32
	__swab32p(const __u32 *p) {
	#ifdef __arch_swab32p
		return __arch_swab32p(p);
	#else
```

### O04 · swab64p 的签名和架构条件

`time@a039d9803ade` · `mykernel/include/uapi/linux/swab.h` · Blob `cdb1158ef2ec` · L202–L206。

117 字节，TAB 6，行首 TAB 5，LF 5。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```c
	static __always_inline __u64
	__swab64p(const __u64 *p) {
	#ifdef __arch_swab64p
		return __arch_swab64p(p);
	#else
```

### O05 · swahw32p 的签名和架构条件

`time@a039d9803ade` · `mykernel/include/uapi/linux/swab.h` · Blob `cdb1158ef2ec` · L217–L221。

111 字节，TAB 6，行首 TAB 5，LF 5。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```c
	static inline __u32
	__swahw32p(const __u32 *p) {
	#ifdef __arch_swahw32p
		return __arch_swahw32p(p);
	#else
```

### O06 · swahb32p 的签名和架构条件

`time@a039d9803ade` · `mykernel/include/uapi/linux/swab.h` · Blob `cdb1158ef2ec` · L232–L236。

111 字节，TAB 6，行首 TAB 5，LF 5。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```c
	static inline __u32
	__swahb32p(const __u32 *p) {
	#ifdef __arch_swahb32p
		return __arch_swahb32p(p);
	#else
```

### O07 · swab16s 的签名和架构条件

`time@a039d9803ade` · `mykernel/include/uapi/linux/swab.h` · Blob `cdb1158ef2ec` · L245–L249。

94 字节，TAB 6，行首 TAB 5，LF 5。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```c
	static inline void
	__swab16s(__u16 *p) {
	#ifdef __arch_swab16s
		__arch_swab16s(p);
	#else
```

### O08 · swab32s 的签名和架构条件

`time@a039d9803ade` · `mykernel/include/uapi/linux/swab.h` · Blob `cdb1158ef2ec` · L257–L261。

103 字节，TAB 6，行首 TAB 5，LF 5。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```c
	static __always_inline void
	__swab32s(__u32 *p) {
	#ifdef __arch_swab32s
		__arch_swab32s(p);
	#else
```

### O09 · swab64s 的签名和架构条件

`time@a039d9803ade` · `mykernel/include/uapi/linux/swab.h` · Blob `cdb1158ef2ec` · L270–L274。

103 字节，TAB 6，行首 TAB 5，LF 5。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```c
	static __always_inline void
	__swab64s(__u64 *p) {
	#ifdef __arch_swab64s
		__arch_swab64s(p);
	#else
```

### O10 · swahw32s 的签名和架构条件

`time@a039d9803ade` · `mykernel/include/uapi/linux/swab.h` · Blob `cdb1158ef2ec` · L285–L289。

97 字节，TAB 6，行首 TAB 5，LF 5。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```c
	static inline void
	__swahw32s(__u32 *p) {
	#ifdef __arch_swahw32s
		__arch_swahw32s(p);
	#else
```

### O11 · swahb32s 的签名和架构条件

`time@a039d9803ade` · `mykernel/include/uapi/linux/swab.h` · Blob `cdb1158ef2ec` · L300–L304。

97 字节，TAB 6，行首 TAB 5，LF 5。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```c
	static inline void
	__swahb32s(__u32 *p) {
	#ifdef __arch_swahb32s
		__arch_swahb32s(p);
	#else
```

### O12 · 16 位数组函数的完整定义

`time@a039d9803ade` · `mykernel/include/linux/kernel/swab.h` · Blob `68562875007f` · L24–L30。

120 字节，TAB 13，行首 TAB 7，LF 7。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```c
	static inline void swab16_array(u16 *buf, unsigned int words)
	{
		while (words--) {
			swab16s(buf);
			buf++;
		}
	}
```

### O13 · 32 位数组函数的完整定义

`time@a039d9803ade` · `mykernel/include/linux/kernel/swab.h` · Blob `68562875007f` · L32–L38。

120 字节，TAB 13，行首 TAB 7，LF 7。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```c
	static inline void swab32_array(u32 *buf, unsigned int words)
	{
		while (words--) {
			swab32s(buf);
			buf++;
		}
	}
```

### O14 · 64 位数组函数的完整定义

`time@a039d9803ade` · `mykernel/include/linux/kernel/swab.h` · Blob `68562875007f` · L40–L46。

120 字节，TAB 13，行首 TAB 7，LF 7。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```c
	static inline void swab64_array(u64 *buf, unsigned int words)
	{
		while (words--) {
			swab64s(buf);
			buf++;
		}
	}
```

### O15 · swab16 外层的 builtin 或常量选择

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

### O16 · swab32 外层的 builtin 或常量选择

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

### O17 · swab64 外层的 builtin 或常量选择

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

### O18 · swahw32 外层的 builtin 或常量选择

`time@a039d9803ade` · `mykernel/include/uapi/linux/swab.h` · Blob `cdb1158ef2ec` · L156–L159。

127 字节，TAB 26，行首 TAB 4，LF 4。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```c
	#define __swahw32(x)	(__builtin_constant_p(			\
				(__u32)(x)) ?								\
					___constant_swahw32(x) : __fswahw32(x)	\
			)
```

### O19 · swahb32 外层的 builtin 或常量选择

`time@a039d9803ade` · `mykernel/include/uapi/linux/swab.h` · Blob `cdb1158ef2ec` · L167–L170。

127 字节，TAB 26，行首 TAB 4，LF 4。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```c
	#define __swahb32(x)	(__builtin_constant_p(			\
				(__u32)(x)) ?								\
					___constant_swahb32(x) : __fswahb32(x)	\
			)
```

### O20 · swab16 普通标量函数的完整定义及条件

`time@a039d9803ade` · `mykernel/include/uapi/linux/swab.h` · Blob `cdb1158ef2ec` · L53–L60。

175 字节，TAB 10，行首 TAB 8，LF 8。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```c
	static inline __attribute_const__ __u16
	__fswab16(__u16 val) {
	#if defined (__arch_swab16)
		return __arch_swab16(val);
	#else
		return ___constant_swab16(val);
	#endif
	}
```

### O21 · swab32 普通标量函数的完整定义及条件

`time@a039d9803ade` · `mykernel/include/uapi/linux/swab.h` · Blob `cdb1158ef2ec` · L62–L69。

174 字节，TAB 10，行首 TAB 8，LF 8。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```c
	static inline __attribute_const__ __u32
	__fswab32(__u32 val) {
	#if defined(__arch_swab32)
		return __arch_swab32(val);
	#else
		return ___constant_swab32(val);
	#endif
	}
```

### O22 · swab64 普通标量函数的完整定义及条件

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

### O23 · swahw32 普通标量函数的完整定义及条件

`time@a039d9803ade` · `mykernel/include/uapi/linux/swab.h` · Blob `cdb1158ef2ec` · L84–L91。

172 字节，TAB 10，行首 TAB 8，LF 8。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```c
	static inline __attribute_const__ __u32
	__fswahw32(__u32 val) {
	#ifdef __arch_swahw32
		return __arch_swahw32(val);
	#else
		return ___constant_swahw32(val);
	#endif
	}
```

### O24 · swahb32 普通标量函数的完整定义及条件

`time@a039d9803ade` · `mykernel/include/uapi/linux/swab.h` · Blob `cdb1158ef2ec` · L93–L100。

172 字节，TAB 10，行首 TAB 8，LF 8。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```c
	static inline __attribute_const__ __u32
	__fswahb32(__u32 val) {
	#ifdef __arch_swahb32
		return __arch_swahb32(val);
	#else
		return ___constant_swahb32(val);
	#endif
	}
```

### O25 · swab16 给定通用数值表达式

`time@a039d9803ade` · `mykernel/include/uapi/linux/swab.h` · Blob `cdb1158ef2ec` · L14–L17。

140 字节，TAB 18，行首 TAB 4，LF 4。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```c
	#define ___constant_swab16(x) ((__u16)(				\
				(((__u16)(x) & (__u16)0x00ffU) << 8) |	\
				(((__u16)(x) & (__u16)0xff00U) >> 8))	\
			)
```

### O26 · swab32 给定通用数值表达式

`time@a039d9803ade` · `mykernel/include/uapi/linux/swab.h` · Blob `cdb1158ef2ec` · L19–L24。

257 字节，TAB 31，行首 TAB 6，LF 6。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```c
	#define ___constant_swab32(x) ((__u32)(						\
				(((__u32)(x) & (__u32)0x000000ffUL) << 24) |	\
				(((__u32)(x) & (__u32)0x0000ff00UL) <<  8) |	\
				(((__u32)(x) & (__u32)0x00ff0000UL) >>  8) |	\
				(((__u32)(x) & (__u32)0xff000000UL) >> 24))		\
			)
```

### O27 · swab64 给定通用数值表达式

`time@a039d9803ade` · `mykernel/include/uapi/linux/swab.h` · Blob `cdb1158ef2ec` · L26–L35。

534 字节，TAB 52，行首 TAB 10，LF 10。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```c
	#define ___constant_swab64(x) ((__u64)(								\
				(((__u64)(x) & (__u64)0x00000000000000ffULL) << 56) |	\
				(((__u64)(x) & (__u64)0x000000000000ff00ULL) << 40) |	\
				(((__u64)(x) & (__u64)0x0000000000ff0000ULL) << 24) |	\
				(((__u64)(x) & (__u64)0x00000000ff000000ULL) <<  8) |	\
				(((__u64)(x) & (__u64)0x000000ff00000000ULL) >>  8) |	\
				(((__u64)(x) & (__u64)0x0000ff0000000000ULL) >> 24) |	\
				(((__u64)(x) & (__u64)0x00ff000000000000ULL) >> 40) |	\
				(((__u64)(x) & (__u64)0xff00000000000000ULL) >> 56))	\
			)
```

### O28 · swahw32 给定通用数值表达式

`time@a039d9803ade` · `mykernel/include/uapi/linux/swab.h` · Blob `cdb1158ef2ec` · L37–L40。

155 字节，TAB 20，行首 TAB 4，LF 4。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```c
	#define ___constant_swahw32(x) ((__u32)(					\
				(((__u32)(x) & (__u32)0x0000ffffUL) << 16) |	\
				(((__u32)(x) & (__u32)0xffff0000UL) >> 16))		\
			)
```

### O29 · swahb32 给定通用数值表达式

`time@a039d9803ade` · `mykernel/include/uapi/linux/swab.h` · Blob `cdb1158ef2ec` · L42–L45。

154 字节，TAB 21，行首 TAB 4，LF 4。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```c
	#define ___constant_swahb32(x) ((__u32)(					\
				(((__u32)(x) & (__u32)0x00ff00ffUL) << 8) |		\
				(((__u32)(x) & (__u32)0xff00ff00UL) >> 8))		\
			)
```

### O30 · 内核类型头及 UAPI include 文本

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

### O31 · UAPI 类型头的同名 include 文本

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

### O32 · 源中的别名及底层类型候选 include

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

### O33 · 底层无符号 16、32、64 位类型候选声明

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

### O34 · 直接 master 的启动自检句

`master@e8e60cd19540` · `agent-workspace/conventions.md` · Blob `ca21465d1319` · L6–L6。

196 字节，TAB 0，行首 TAB 0，LF 1。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```text
2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。
```

### O35 · time 配置选项金丝雀

`time@a039d9803ade` · `mykernel/scripts/options_flags.cmake` · Blob `6019436417ad` · L41–L41。

42 字节，TAB 1，行首 TAB 1，LF 1。
`quote_ends_lf=yes`，`source_eof_lf=no`，`reaches_source_eof=no`。

```text
	-m64 -mcmodel=kernel -fno-pie -fno-pic \
```

### O36 · time panic 金丝雀

`time@a039d9803ade` · `mykernel/debug/panic.c` · Blob `2e9d5b195559` · L79–L79。

32 字节，TAB 1，行首 TAB 1，LF 1。
`quote_ends_lf=yes`，`source_eof_lf=no`，`reaches_source_eof=no`。

```c
	this_cpu = smp_processor_id();
```

### O37 · 配置文本的无终末 LF 段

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

### O38 · UAPI 头 EOF 及尾部空行

`time@a039d9803ade` · `mykernel/include/uapi/linux/swab.h` · Blob `cdb1158ef2ec` · L308–L310。

34 字节，TAB 0，行首 TAB 0，LF 3。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=yes`。

```c


#endif /* _UAPI_LINUX_SWAB_H */
```

### O39 · kernel 头 EOF

`time@a039d9803ade` · `mykernel/include/linux/kernel/swab.h` · Blob `68562875007f` · L46–L48。

31 字节，TAB 1，行首 TAB 1，LF 3。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=yes`。

```c
	}

#endif /* _LINUX_SWAB_H */
```

## corrections_170

`CORE-KERNEL-BYTEORDER-24-48-170::R170-01`，`mainline_close=PENDING`。P01–P13 对应 170 两份旧件、171 原补录和固定裁定及规范。O30–O34 提供漏列来源的原文。66 个旧定位的逐项反查见 facts。

### P01 · 170 主文实际链接到 169 主审

`exec@2779a273de6a` · `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byteorder-24-48-170/kernel-byteorder-24-48.md` · Blob `1af874337ff3` · L9–L9。

503 字节，TAB 0，行首 TAB 0，LF 1。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```text
**`CORE-KERNEL-HEX-GROUPED-FORMAT-169::R169-01`**。169 主线裁定 `RETURN_DOCUMENTATION`，十二行的技术裁定为 `PASS_BOUNDED_SOURCE_MODEL`。本批提供三组订正，`mainline_close=PENDING`。旧件固定于 `exec@aaf492aaacbd`，工作落在本批的 `corrections_169` 新记录。`R168-01` 已由 169 主线结案。[169 主审及独审原文](https://github.com/08822407d/MyOS2/blob/364941dd8452/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-HEX-GROUPED-FORMAT-169-review.md)
```

### P02 · 170 主文实际引用类型链 O15–O18

`exec@2779a273de6a` · `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byteorder-24-48-170/kernel-byteorder-24-48.md` · Blob `1af874337ff3` · L65–L65。

528 字节，TAB 0，行首 TAB 0，LF 1。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```text
整数宽度按 GIVEN 取 8 位 unsigned char、32 位 int 与 u32、64 位 u64。头文件中的候选类型链由 O15–O18 定位。O01 的原生 packed 宏借成员 `x` 取得原生类型值，本批所选窄字段接口的位权由显式下标、移位和 OR 给出，所以主机字节序并非该模型的参数。所选头从第 1 行读到第 155 行，外层委托与内层表达式均在相应完整定义中检查。每个 getter 表中的项按表达式书写位置列出，`|` 的操作数取值顺序未指定。
```

### P03 · 170 证据 O19 的 direct master 引文

`exec@2779a273de6a` · `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byteorder-24-48-170/evidence.md` · Blob `50cfa2b6bf1a` · L437–L445。

480 字节，TAB 0，行首 TAB 0，LF 9。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

````text
### O19 · 启动自检的规范原句，与 lead 同字节

`master@e8e60cd19540` · `agent-workspace/conventions.md` · Blob `ca21465d1319` · L6–L6。

196 字节，TAB 0，行首 TAB 0，LF 1。`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```text
2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。
```
````

### P04 · 171 为 170 主文追加的 inputs_read 原字段

`exec@49d0d76e3c26` · `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-swab-scalar-permutations-171/facts-and-boundaries.yaml` · Blob `edb863c0902c` · L6831–L6842。

826 字节，TAB 0，行首 TAB 0，LF 12。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```text
      inputs_read:
      - agent-workspace/lead/MYOS2-LEAD-002/240-kernel-byteorder-24-48-contract.md
      - mykernel/include/linux/kernel/asm-generic/unaligned.h
      - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hex-grouped-format-169/MANIFEST.md
      - mykernel/lib/digit/hexdump.c
      - mykernel/lib/printf/vsprintf.c
      - mykernel/include/linux/kernel/hex.h
      - mykernel/include/linux/kernel/ctype.h
      - mykernel/lib/ctype.c
      - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hex-grouped-format-169/kernel-hex-grouped-format.md
      - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hex-grouped-format-169/facts-and-boundaries.yaml
      - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hex-grouped-format-169/kernel-hex-grouped-format-paths.dot
```

### P05 · 171 为 170 主文可独立提取的 inputs_read 原字段

`exec@49d0d76e3c26` · `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-swab-scalar-permutations-171/facts-and-boundaries.yaml` · Blob `edb863c0902c` · L6855–L6866。

826 字节，TAB 0，行首 TAB 0，LF 12。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```text
      inputs_read:
      - agent-workspace/lead/MYOS2-LEAD-002/240-kernel-byteorder-24-48-contract.md
      - mykernel/include/linux/kernel/asm-generic/unaligned.h
      - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hex-grouped-format-169/MANIFEST.md
      - mykernel/lib/digit/hexdump.c
      - mykernel/lib/printf/vsprintf.c
      - mykernel/include/linux/kernel/hex.h
      - mykernel/include/linux/kernel/ctype.h
      - mykernel/lib/ctype.c
      - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hex-grouped-format-169/kernel-hex-grouped-format.md
      - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hex-grouped-format-169/facts-and-boundaries.yaml
      - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hex-grouped-format-169/kernel-hex-grouped-format-paths.dot
```

### P06 · 171 为 170 证据追加的 inputs_read 原字段

`exec@49d0d76e3c26` · `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-swab-scalar-permutations-171/facts-and-boundaries.yaml` · Blob `edb863c0902c` · L7310–L7327。

1106 字节，TAB 0，行首 TAB 0，LF 18。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```text
      inputs_read:
      - agent-workspace/lead/MYOS2-LEAD-002/240-kernel-byteorder-24-48-contract.md
      - mykernel/include/linux/kernel/asm-generic/unaligned.h
      - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hex-grouped-format-169/MANIFEST.md
      - mykernel/lib/digit/hexdump.c
      - mykernel/lib/printf/vsprintf.c
      - mykernel/include/linux/kernel/hex.h
      - mykernel/include/linux/kernel/ctype.h
      - mykernel/lib/ctype.c
      - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hex-grouped-format-169/kernel-hex-grouped-format.md
      - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hex-grouped-format-169/facts-and-boundaries.yaml
      - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hex-grouped-format-169/kernel-hex-grouped-format-paths.dot
      - mykernel/include/linux/kernel/types.h
      - mykernel/include/uapi/linux/types.h
      - mykernel/include/linux/kernel/asm-generic/int-ll64.h
      - mykernel/include/uapi/asm-generic/int-ll64.h
      - mykernel/scripts/options_flags.cmake
      - mykernel/debug/panic.c
```

### P07 · 171 为 170 证据可独立提取的 inputs_read 原字段

`exec@49d0d76e3c26` · `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-swab-scalar-permutations-171/facts-and-boundaries.yaml` · Blob `edb863c0902c` · L7340–L7357。

1106 字节，TAB 0，行首 TAB 0，LF 18。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```text
      inputs_read:
      - agent-workspace/lead/MYOS2-LEAD-002/240-kernel-byteorder-24-48-contract.md
      - mykernel/include/linux/kernel/asm-generic/unaligned.h
      - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hex-grouped-format-169/MANIFEST.md
      - mykernel/lib/digit/hexdump.c
      - mykernel/lib/printf/vsprintf.c
      - mykernel/include/linux/kernel/hex.h
      - mykernel/include/linux/kernel/ctype.h
      - mykernel/lib/ctype.c
      - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hex-grouped-format-169/kernel-hex-grouped-format.md
      - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hex-grouped-format-169/facts-and-boundaries.yaml
      - agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hex-grouped-format-169/kernel-hex-grouped-format-paths.dot
      - mykernel/include/linux/kernel/types.h
      - mykernel/include/uapi/linux/types.h
      - mykernel/include/linux/kernel/asm-generic/int-ll64.h
      - mykernel/include/uapi/asm-generic/int-ll64.h
      - mykernel/scripts/options_flags.cmake
      - mykernel/debug/panic.c
```

### P08 · 171 主线实已接受项与唯一遗留范围

`lead@1c25020322d1` · `agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-SWAB-SCALAR-PERMUTATIONS-171-review.md` · Blob `5a6aca316697` · L46–L48。

812 字节，TAB 0，行首 TAB 0，LF 3。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```text
主线逐个检查了 170 的六个旧 Blob、原有必需字段、缺项、追加字段与用途。171 自身六件的归属和消费目录通过。170 的首次取证、作者取数、后续刷新均已有相应归属，首批原页当时未另存的限制已如实记载。R170-01 的这些部分接收。

R170-01 仍有两个字段需要修订。170 主文第 9 行引用 169 主审，第 65 行引用 O15–O18 的四个类型头，这五个路径在 171 为该件追加的两个输入清单中均缺。170 证据 O19 从直接 master 的公约第 6 行取原句，171 为该件补录的两个清单均缺该公约。172 须在新增件中给出可独立提取的完整清单，连同原字段、固定指纹与证据定位。已接受的 G00、170 与 171 的给定数值可继续消费。旧件冻结。
```

### P09 · 171 独审复核两份来源清单及缺项

`lead@1c25020322d1` · `agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-SWAB-SCALAR-PERMUTATIONS-171-review.md` · Blob `5a6aca316697` · L171–L185。

2250 字节，TAB 0，行首 TAB 0，LF 15。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```text
**遗留的是两份 `inputs_read` 的内容。** `agent-workspace/conventions.md` L20 把它定义为实际读过的仓库路径。241 L31 要求补录元数据可随旧件独立取用。171 主文 L66 将这组表称为可独立取出的完整元数据。本人只将旧件明确使用且已在 170 作者读账中出现的来源列为缺项。

1. **170 主文少五个路径。** 170 主文 L9 直接引用 169 主线裁定，L65 明指 O15–O18 的类型候选链。171 事实 L6831–6842 的追加清单与 L6855–6866 的可独立提取清单均只有 11 条，均漏下表五项。旧 MANIFEST L24、29–32 已记录这些输入。

   | 缺少的仓库路径 | 固定位置及内容身份 |
   | --- | --- |
   | `agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-HEX-GROUPED-FORMAT-169-review.md` | 旧主文 L9 链接指向 `lead@364941dd8452`，Blob `fbd027ce2a66`，裁定在 L29–45 |
   | `mykernel/include/linux/kernel/types.h` | `time@a039d9803ade`，L1–8，`ef531baa8317`，旧 O15 |
   | `mykernel/include/uapi/linux/types.h` | 同一 time，L1–8，`a4b78ee2a072`，旧 O16 |
   | `mykernel/include/linux/kernel/asm-generic/int-ll64.h` | 同一 time，L8–21，`101d49bbd30f`，旧 O17 |
   | `mykernel/include/uapi/asm-generic/int-ll64.h` | 同一 time，L20–35，`14802a5ae5f4`，旧 O18 |

2. **170 证据件少公约。** `S170/evidence.md` L437–445 的 O19 逐字引用 `master@e8e60cd19540:agent-workspace/conventions.md` L6，Blob `ca21465d1319`。旧 MANIFEST L33 已登记。将旧证据全部 13+53 个定位的源路径去重，与 171 事实 L7340–7357 的 17 项 `portable_metadata.inputs_read` 做集合差，唯一缺项即 `agent-workspace/conventions.md`。同一遗漏见 L7310–7327 的追加字段。

这六个路径在原包或主线材料中可以恢复。直接用上述两份补录字段建立文件级来源索引，会漏掉已知的历史裁定、候选类型源和公约。**建议 R170-01 保留这一个局部条件，待两件的追加清单与可独立提取清单均覆盖已证来源后，由主线判闭。** 此项不影响 170 的十行或 171 的九行，也不影响 171 自身事实及证据文件引用的路径完整性。没有提出新的数值模型退回项。
```

### P10 · 170 主文所引 169 裁定和消费边界

`lead@364941dd8452` · `agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-HEX-GROUPED-FORMAT-169-review.md` · Blob `fbd027ce2a66` · L29–L45。

2681 字节，TAB 0，行首 TAB 0，LF 17。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```text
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
```

### P11 · 170 原作者当时登记的已读路径

`exec@2779a273de6a` · `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byteorder-24-48-170/MANIFEST.md` · Blob `294527553511` · L21–L34。

811 字节，TAB 0，行首 TAB 0，LF 14。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```text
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
```

### P12 · 工作令逐件归属字段

`lead@1c25020322d1` · `agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md` · Blob `fa214b2e4604` · L143–L144。

270 字节，TAB 0，行首 TAB 0，LF 2。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```text
## 8. 记录纪律
- 每个文件 YAML 头：task_id / track_id / record_type / evidence_class / produced_by / model_per_owner / date / base_snapshot（写分支名；可加从连接器复制的 12 位短 SHA 并标"短 SHA"）/ inputs_read / status / open_questions。
```

### P13 · 原公约启动、逐件目录和 inputs_read 约定

`lead@1c25020322d1` · `agent-workspace/conventions.md` · Blob `ca21465d1319` · L6–L23。

1332 字节，TAB 0，行首 TAB 0，LF 18。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

````text
2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。
3. **分支与提交**：从 master 新建分支 `agent/<你的任务号>`，提交信息以 `<你的任务号>: ` 开头，完成后向 master 开 Pull Request（标题同前缀）。禁止 force-push、禁止直接推 master。
4. **降级路径**：若你无法创建分支/提交/开 PR（连接器只读等情况），则在对话中**逐文件完整输出**全部交付物，每个文件先写一行目标路径，由 Owner 手工入库。宁可降级，不可写错位置。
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
