---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
record_type: exact_fixed_source_evidence_173
evidence_class: BYTE_EXACT_FIXED_DEFINITIONS_AND_SOURCE_LOCATIONS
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
- agent-workspace/conventions.md
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
- agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-SWAB-TYPED-OBJECTS-172-review.md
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

# 第173批 · 固定源文件引文

各段以固定 Git 内容和物理行定位。正式窗在各自定义体内，普通定位覆盖头入口、类型注解、转换选路、通用交换及归属。完整的 TAB、LF 与 EOF 信息随机器 quote 与可读围栏保存。

## 正式定义体窗口

### F01 · 一次解码、加法、重编码并赋回

`time@a039d9803ade` · `mykernel/include/linux/kernel/byteorder/generic.h` · Blob `1053028a0d63` · L148–L148。

47 字节，TAB 2，行首 TAB 1，LF 1。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

定义 L146–L149。

[VERIFIED mykernel/include/linux/kernel/byteorder/generic.h::le16_add_cpu]
```c
		*var = cpu_to_le16(le16_to_cpu(*var) + val);
```

### F02 · 一次解码、加法、重编码并赋回

`time@a039d9803ade` · `mykernel/include/linux/kernel/byteorder/generic.h` · Blob `1053028a0d63` · L153–L153。

47 字节，TAB 2，行首 TAB 1，LF 1。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

定义 L151–L154。

[VERIFIED mykernel/include/linux/kernel/byteorder/generic.h::le32_add_cpu]
```c
		*var = cpu_to_le32(le32_to_cpu(*var) + val);
```

### F03 · 一次解码、加法、重编码并赋回

`time@a039d9803ade` · `mykernel/include/linux/kernel/byteorder/generic.h` · Blob `1053028a0d63` · L158–L158。

47 字节，TAB 2，行首 TAB 1，LF 1。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

定义 L156–L159。

[VERIFIED mykernel/include/linux/kernel/byteorder/generic.h::le64_add_cpu]
```c
		*var = cpu_to_le64(le64_to_cpu(*var) + val);
```

### F04 · 一次解码、加法、重编码并赋回

`time@a039d9803ade` · `mykernel/include/linux/kernel/byteorder/generic.h` · Blob `1053028a0d63` · L180–L180。

47 字节，TAB 2，行首 TAB 1，LF 1。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

定义 L178–L181。

[VERIFIED mykernel/include/linux/kernel/byteorder/generic.h::be16_add_cpu]
```c
		*var = cpu_to_be16(be16_to_cpu(*var) + val);
```

### F05 · 一次解码、加法、重编码并赋回

`time@a039d9803ade` · `mykernel/include/linux/kernel/byteorder/generic.h` · Blob `1053028a0d63` · L185–L185。

47 字节，TAB 2，行首 TAB 1，LF 1。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

定义 L183–L186。

[VERIFIED mykernel/include/linux/kernel/byteorder/generic.h::be32_add_cpu]
```c
		*var = cpu_to_be32(be32_to_cpu(*var) + val);
```

### F06 · 一次解码、加法、重编码并赋回

`time@a039d9803ade` · `mykernel/include/linux/kernel/byteorder/generic.h` · Blob `1053028a0d63` · L190–L190。

47 字节，TAB 2，行首 TAB 1，LF 1。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

定义 L188–L191。

[VERIFIED mykernel/include/linux/kernel/byteorder/generic.h::be64_add_cpu]
```c
		*var = cpu_to_be64(be64_to_cpu(*var) + val);
```

### F07 · LE32 条件、自减、宏语句、局部指针递进

`time@a039d9803ade` · `mykernel/include/linux/kernel/byteorder/generic.h` · Blob `1053028a0d63` · L164–L166。

54 字节，TAB 8，行首 TAB 3，LF 3。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

定义 L162–L168。

[VERIFIED mykernel/include/linux/kernel/byteorder/generic.h::le32_to_cpu_array]
```c
		while (words--) {
			__le32_to_cpus(buf);
			buf++;
```

### F08 · LE32 条件、自减、宏语句、局部指针递进

`time@a039d9803ade` · `mykernel/include/linux/kernel/byteorder/generic.h` · Blob `1053028a0d63` · L172–L174。

54 字节，TAB 8，行首 TAB 3，LF 3。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

定义 L170–L176。

[VERIFIED mykernel/include/linux/kernel/byteorder/generic.h::cpu_to_le32_array]
```c
		while (words--) {
			__cpu_to_le32s(buf);
			buf++;
```

### F09 · BE32 遍历条件和指定元素转换赋值

`time@a039d9803ade` · `mykernel/include/linux/kernel/byteorder/generic.h` · Blob `1053028a0d63` · L197–L198。

61 字节，TAB 5，行首 TAB 2，LF 2。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

定义 L193–L199。

[VERIFIED mykernel/include/linux/kernel/byteorder/generic.h::cpu_to_be32_array]
```c
		for (i = 0; i < len; i++)
			dst[i] = cpu_to_be32(src[i]);
```

### F10 · BE32 遍历条件和指定元素转换赋值

`time@a039d9803ade` · `mykernel/include/linux/kernel/byteorder/generic.h` · Blob `1053028a0d63` · L205–L206。

61 字节，TAB 5，行首 TAB 2，LF 2。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

定义 L201–L207。

[VERIFIED mykernel/include/linux/kernel/byteorder/generic.h::be32_to_cpu_array]
```c
		for (i = 0; i < len; i++)
			dst[i] = be32_to_cpu(src[i]);
```

## 普通技术与规范定位

### O01 · 通用头的保护条件和 asm include

`time@a039d9803ade` · `mykernel/include/linux/kernel/byteorder/generic.h` · Blob `1053028a0d63` · L1–L5。

138 字节，TAB 1，行首 TAB 1，LF 5。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```c
/* SPDX-License-Identifier: GPL-2.0 */
#ifndef _LINUX_BYTEORDER_GENERIC_H
#define _LINUX_BYTEORDER_GENERIC_H

	#include <asm/byteorder.h>
```

### O02 · 固定 x86_64 入口选择 little_endian wrapper

`time@a039d9803ade` · `mykernel/arch/x86_64/include/asm/byteorder.h` · Blob `5b4b28d5abc9` · L1–L7。

207 字节，TAB 0，行首 TAB 0，LF 7。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=yes`。

```c
/* SPDX-License-Identifier: GPL-2.0 WITH Linux-syscall-note */
#ifndef _ASM_X86_BYTEORDER_H
#define _ASM_X86_BYTEORDER_H

#include <linux/kernel/byteorder/little_endian.h>

#endif /* _ASM_X86_BYTEORDER_H */
```

### O03 · 小端 wrapper 的 UAPI、配置警告及通用头

`time@a039d9803ade` · `mykernel/include/linux/kernel/byteorder/little_endian.h` · Blob `9e39612cf7b7` · L1–L12。

370 字节，TAB 6，行首 TAB 5，LF 12。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=yes`。

```c
/* SPDX-License-Identifier: GPL-2.0 */
#ifndef _LINUX_BYTEORDER_LITTLE_ENDIAN_H
#define _LINUX_BYTEORDER_LITTLE_ENDIAN_H

	#include <uapi/linux/byteorder/little_endian.h>

	#ifdef CONFIG_CPU_BIG_ENDIAN
	#	warning inconsistent configuration, CONFIG_CPU_BIG_ENDIAN is set
	#endif

	#include <linux/kernel/byteorder/generic.h>
#endif /* _LINUX_BYTEORDER_LITTLE_ENDIAN_H */
```

### O04 · 大端 wrapper 的条件对应文本

`time@a039d9803ade` · `mykernel/include/linux/kernel/byteorder/big_endian.h` · Blob `409bc5c1c3ac` · L1–L12。

358 字节，TAB 6，行首 TAB 5，LF 12。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=yes`。

```c
/* SPDX-License-Identifier: GPL-2.0 */
#ifndef _LINUX_BYTEORDER_BIG_ENDIAN_H
#define _LINUX_BYTEORDER_BIG_ENDIAN_H

	#include <uapi/linux/byteorder/big_endian.h>

	#ifndef CONFIG_CPU_BIG_ENDIAN
	#	warning inconsistent configuration, needs CONFIG_CPU_BIG_ENDIAN
	#endif

	#include <linux/kernel/byteorder/generic.h>
#endif /* _LINUX_BYTEORDER_BIG_ENDIAN_H */
```

### O05 · 小端 UAPI 的宏文本与类型及 swab include

`time@a039d9803ade` · `mykernel/include/uapi/linux/byteorder/little_endian.h` · Blob `22ef935d42e7` · L5–L14。

241 字节，TAB 12，行首 TAB 9，LF 10。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```c
	#ifndef __LITTLE_ENDIAN
	#	define __LITTLE_ENDIAN	1234
	#endif
	#ifndef __LITTLE_ENDIAN_BITFIELD
	#	define __LITTLE_ENDIAN_BITFIELD
	#endif

	#include <linux/kernel/stddef.h>
	#include <linux/kernel/types.h>
	#include <linux/kernel/swab.h>
```

### O06 · 大端 UAPI 的宏文本与类型及 swab include

`time@a039d9803ade` · `mykernel/include/uapi/linux/byteorder/big_endian.h` · Blob `c575127647d1` · L5–L14。

229 字节，TAB 11，行首 TAB 9，LF 10。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```c
	#ifndef __BIG_ENDIAN
	#	define __BIG_ENDIAN 4321
	#endif
	#ifndef __BIG_ENDIAN_BITFIELD
	#	define __BIG_ENDIAN_BITFIELD
	#endif

	#include <linux/kernel/stddef.h>
	#include <linux/kernel/types.h>
	#include <linux/kernel/swab.h>
```

### O07 · 通用标量公开名字到双下划线宏

`time@a039d9803ade` · `mykernel/include/linux/kernel/byteorder/generic.h` · Blob `1053028a0d63` · L88–L99。

420 字节，TAB 12，行首 TAB 12，LF 12。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```c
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

### O08 · 公开 LE 原位转换别名；数组定义直接用双下划线名

`time@a039d9803ade` · `mykernel/include/linux/kernel/byteorder/generic.h` · Blob `1053028a0d63` · L112–L117。

222 字节，TAB 6，行首 TAB 6，LF 6。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```c
	#define cpu_to_le64s __cpu_to_le64s
	#define le64_to_cpus __le64_to_cpus
	#define cpu_to_le32s __cpu_to_le32s
	#define le32_to_cpus __le32_to_cpus
	#define cpu_to_le16s __cpu_to_le16s
	#define le16_to_cpus __le16_to_cpus
```

### O09 · L 所用的 LE 恒等与 BE 反序转换宏

`time@a039d9803ade` · `mykernel/include/uapi/linux/byteorder/little_endian.h` · Blob `22ef935d42e7` · L32–L43。

717 字节，TAB 48，行首 TAB 12，LF 12。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```c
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

### O10 · B 所用的 LE 反序与 BE 恒等转换宏

`time@a039d9803ade` · `mykernel/include/uapi/linux/byteorder/big_endian.h` · Blob `c575127647d1` · L32–L43。

717 字节，TAB 48，行首 TAB 12，LF 12。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```c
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

### O11 · L 的 LE32 原位两个宏求值并丢弃指针

`time@a039d9803ade` · `mykernel/include/uapi/linux/byteorder/little_endian.h` · Blob `22ef935d42e7` · L93–L98。

330 字节，TAB 12，行首 TAB 6，LF 6。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```c
	#define __cpu_to_le64s(x)	do { (void)(x); } while (0)
	#define __le64_to_cpus(x)	do { (void)(x); } while (0)
	#define __cpu_to_le32s(x)	do { (void)(x); } while (0)
	#define __le32_to_cpus(x)	do { (void)(x); } while (0)
	#define __cpu_to_le16s(x)	do { (void)(x); } while (0)
	#define __le16_to_cpus(x)	do { (void)(x); } while (0)
```

### O12 · B 的 LE32 原位两个宏选择交换函数

`time@a039d9803ade` · `mykernel/include/uapi/linux/byteorder/big_endian.h` · Blob `c575127647d1` · L93–L98。

252 字节，TAB 12，行首 TAB 6，LF 6。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```c
	#define __cpu_to_le64s(x)	__swab64s((x))
	#define __le64_to_cpus(x)	__swab64s((x))
	#define __cpu_to_le32s(x)	__swab32s((x))
	#define __le32_to_cpus(x)	__swab32s((x))
	#define __cpu_to_le16s(x)	__swab16s((x))
	#define __le16_to_cpus(x)	__swab16s((x))
```

### O13 · UAPI 类型候选 include

`time@a039d9803ade` · `mykernel/include/uapi/linux/types.h` · Blob `a4b78ee2a072` · L1–L7。

178 字节，TAB 2，行首 TAB 2，LF 7。
`quote_ends_lf=yes`，`source_eof_lf=no`，`reaches_source_eof=no`。

```c
/* SPDX-License-Identifier: GPL-2.0 WITH Linux-syscall-note */
#ifndef _UAPI_LINUX_TYPES_H
#define _UAPI_LINUX_TYPES_H

	#include <asm-generic/int-ll64.h>

	#ifndef __ASSEMBLY__
```

### O14 · __bitwise 条件和六个编码整数的底层类型

`time@a039d9803ade` · `mykernel/include/uapi/linux/types.h` · Blob `a4b78ee2a072` · L25–L37。

346 字节，TAB 32，行首 TAB 12，LF 13。
`quote_ends_lf=yes`，`source_eof_lf=no`，`reaches_source_eof=no`。

```c
	#	ifdef __CHECKER__
	#		define __bitwise__ __attribute__((bitwise))
	#	else
	#		define __bitwise__
	#	endif
	#	define __bitwise __bitwise__

		typedef __u16	__bitwise __le16;
		typedef __u16	__bitwise __be16;
		typedef __u32	__bitwise __le32;
		typedef __u32	__bitwise __be32;
		typedef __u64	__bitwise __le64;
		typedef __u64	__bitwise __be64;
```

### O15 · __CHECKER__ 注解条件入口

`time@a039d9803ade` · `mykernel/include/linux/compiler/compiler_types.h` · Blob `77c23bdeda76` · L18–L19。

92 字节，TAB 0，行首 TAB 0，LF 2。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```c
/* sparse defines __CHECKER__; see Documentation/dev-tools/sparse.rst */
#ifdef __CHECKER__
```

### O16 · 检查器分支的 __force 定义及 else 界

`time@a039d9803ade` · `mykernel/include/linux/compiler/compiler_types.h` · Blob `77c23bdeda76` · L35–L42。

347 字节，TAB 6，行首 TAB 0，LF 8。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```c
# define __cond_lock(x,c)	((c) ? ({ __acquire(x); 1; }) : 0)
/* other */
# define __force	__attribute__((force))
# define __nocast	__attribute__((nocast))
# define __safe		__attribute__((safe))
# define __private	__attribute__((noderef))
# define ACCESS_PRIVATE(p, member) (*((typeof((p)->member) __force *) &(p)->member))
#else /* __CHECKER__ */
```

### O17 · 常规分支的空 __force

`time@a039d9803ade` · `mykernel/include/linux/compiler/compiler_types.h` · Blob `77c23bdeda76` · L63–L71。

226 字节，TAB 0，行首 TAB 0，LF 9。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```c
# define __cond_lock(x,c) (c)
/* other */
# define __force
# define __nocast
# define __safe
# define __private
# define ACCESS_PRIVATE(p, member) ((p)->member)
# define __builtin_warning(x, y...) (1)
#endif /* __CHECKER__ */
```

### O18 · 内核类型到 UAPI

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

### O19 · size_t 条件 typedef

`time@a039d9803ade` · `mykernel/include/linux/kernel/types.h` · Blob `ef531baa8317` · L69–L72。

82 字节，TAB 12，行首 TAB 4，LF 4。
`quote_ends_lf=yes`，`source_eof_lf=no`，`reaches_source_eof=no`。

```c
	#	ifndef _SIZE_T
	#		define _SIZE_T
			typedef __kernel_size_t		size_t;
	#	endif
```

### O20 · u16 u32 u64 别名候选及底层 include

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

### O21 · unsigned short、unsigned int、unsigned long long 候选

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

### O22 · UAPI swab include 和公开别名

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

### O23 · 通用反序的 16 位值表达式

`time@a039d9803ade` · `mykernel/include/uapi/linux/swab.h` · Blob `cdb1158ef2ec` · L14–L17。

140 字节，TAB 18，行首 TAB 4，LF 4。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```c
	#define ___constant_swab16(x) ((__u16)(				\
				(((__u16)(x) & (__u16)0x00ffU) << 8) |	\
				(((__u16)(x) & (__u16)0xff00U) >> 8))	\
			)
```

### O24 · 通用反序的 32 位值表达式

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

### O25 · 通用反序的 64 位值表达式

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

### O26 · 16 位值函数的参数类型和通用分支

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

### O27 · 32 位值函数的通用分支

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

### O28 · 64 位值函数的通用整字和条件替代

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

### O29 · __swab16 的选路和外层转换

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

### O30 · __swab32 的选路和外层转换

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

### O31 · __swab64 的选路和外层转换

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

### O32 · __swab32p 的通用元素取值

`time@a039d9803ade` · `mykernel/include/uapi/linux/swab.h` · Blob `cdb1158ef2ec` · L189–L196。

151 字节，TAB 10，行首 TAB 8，LF 8。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```c
	static __always_inline __u32
	__swab32p(const __u32 *p) {
	#ifdef __arch_swab32p
		return __arch_swab32p(p);
	#else
		return __swab32(*p);
	#endif
	}
```

### O33 · __swab32s 的通用实际赋值

`time@a039d9803ade` · `mykernel/include/uapi/linux/swab.h` · Blob `cdb1158ef2ec` · L257–L264。

135 字节，TAB 10，行首 TAB 8，LF 8。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```c
	static __always_inline void
	__swab32s(__u32 *p) {
	#ifdef __arch_swab32s
		__arch_swab32s(p);
	#else
		*p = __swab32p(p);
	#endif
	}
```

### O34 · 直接 master 的启动自检句

`master@e8e60cd19540` · `agent-workspace/conventions.md` · Blob `ca21465d1319` · L6–L6。

196 字节，TAB 0，行首 TAB 0，LF 1。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```text
2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。
```

### O35 · time 固定配置金丝雀

`time@a039d9803ade` · `mykernel/scripts/options_flags.cmake` · Blob `6019436417ad` · L41–L41。

42 字节，TAB 1，行首 TAB 1，LF 1。
`quote_ends_lf=yes`，`source_eof_lf=no`，`reaches_source_eof=no`。

```text
	-m64 -mcmodel=kernel -fno-pie -fno-pic \
```

### O36 · time 固定 panic 金丝雀

`time@a039d9803ade` · `mykernel/debug/panic.c` · Blob `2e9d5b195559` · L79–L79。

32 字节，TAB 1，行首 TAB 1，LF 1。
`quote_ends_lf=yes`，`source_eof_lf=no`，`reaches_source_eof=no`。

```c
	this_cpu = smp_processor_id();
```

### O37 · 配置文本的真实无终末 LF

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

### O38 · 通用头结尾、空行和真实 EOF

`time@a039d9803ade` · `mykernel/include/linux/kernel/byteorder/generic.h` · Blob `1053028a0d63` · L207–L209。

44 字节，TAB 1，行首 TAB 1，LF 3。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=yes`。

```c
	}

#endif /* _LINUX_BYTEORDER_GENERIC_H */
```

### O39 · 逐件 YAML 元数据约定

`lead@e9f9ccd7c0fe` · `agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md` · Blob `fa214b2e4604` · L143–L144。

270 字节，TAB 0，行首 TAB 0，LF 2。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```text
## 8. 记录纪律
- 每个文件 YAML 头：task_id / track_id / record_type / evidence_class / produced_by / model_per_owner / date / base_snapshot（写分支名；可加从连接器复制的 12 位短 SHA 并标"短 SHA"）/ inputs_read / status / open_questions。
```

### O40 · 172 裁定和 R170-01 判闭范围

`lead@e9f9ccd7c0fe` · `agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-SWAB-TYPED-OBJECTS-172-review.md` · Blob `0690c4204a10` · L42–L48。

1722 字节，TAB 0，行首 TAB 0，LF 7。
`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```text
**172 正式裁定 PASS_PENDING_LOCAL，九行给定对象通过有界验收。R170-01 已判闭，本轮 D00 为空。** [冻结六件](https://github.com/08822407d/MyOS2/tree/d4a41069d1f8/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-swab-typed-objects-172) · [唯一作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7306634999)

在五行单对象模型和四行数组模型中，独审从固定源码重建了 21 次元素取值、16 次赋值、10 次数组条件判断和 6 次局部指针递增。主线另按字节位置计算九行的全数组，逐判断核对计数、元素下标和有效赋值，并与冻结 facts 逐项比较。十三个正式窗及五十二个普通定位已逐字对照固定 Git。图的 92 个节点、133 条边及六件归属通过独审，实际目标的类型选择、访存和运行仍待相应阶段。

170 主文的两个来源字段从 11 项补齐到 16 项，证据件的两个字段从 17 项补齐到 18 项。主线另从 171 的旧数组求集合差，得到原主审和四个类型头、原公约，结果与独审相同。170 证据的全部 66 个定位所涉 16 个直接来源均在修订清单内。至此，170 逐件元数据、消费目录与首次取证来源三部分全部可交接，正式关闭 CORE-KERNEL-BYTEORDER-24-48-170::R170-01。旧件保持原字节。

172 初次本机包清单按上一批号推算了 171 闭案后缀；正式发令及检查账承接的是 R170-01。两个后缀在本轮作者回执及更早的 PR17 历史中均为零。此次公开裁定采用正式发令指向的 D00_170_CLOSED。初始包保留原样；后继本机包从已发表的负标记取值，D00 为空时省去待判闭项。
```
