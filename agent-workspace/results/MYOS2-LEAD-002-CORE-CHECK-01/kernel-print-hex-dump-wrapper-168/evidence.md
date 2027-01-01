# 168 固定源码正式证据与普通定位

固定time快照 `a039d9803ade`。237a将19处固定材料分为12个P2/P6正式窗口与7个普通定位引用；普通定位仍逐字读取，但不使用正式验证标签、不计P6。原合同行范围完整保留为contract_range，下列P2引文范围仅在必要时缩窄/重锚到实际定义体内部。

## 1. 十二个P2/P6正式窗口


### E001

[VERIFIED mykernel/lib/digit/hexdump.c::print_hex_dump]

```c
	const u8 *ptr = buf;
```

原237范围：263–267；P2实际引用范围：267–267；Blob短12：44e5a2adf92a；物理行：1；行尾：LF。

### E002

[VERIFIED mykernel/lib/digit/hexdump.c::print_hex_dump]

```c
	int i, linelen, remaining = len;
	unsigned char linebuf[32 * 3 + 2 + 32 + 1];

	if (rowsize != 16 && rowsize != 32)
		rowsize = 16;
```

原237范围：268–272；P2实际引用范围：268–272；Blob短12：44e5a2adf92a；物理行：5；行尾：LF,LF,LF,LF,LF。

### E003

[VERIFIED mykernel/lib/digit/hexdump.c::print_hex_dump]

```c
	for (i = 0; i < len; i += rowsize) {
		linelen = min(remaining, rowsize);
		remaining -= rowsize;

		hex_dump_to_buffer(ptr + i, linelen, rowsize, groupsize,
```

原237范围：274–278；P2实际引用范围：274–278；Blob短12：44e5a2adf92a；物理行：5；行尾：LF,LF,LF,LF,LF。

### E004

[VERIFIED mykernel/lib/digit/hexdump.c::print_hex_dump]

```c
				   linebuf, sizeof(linebuf), ascii);

		switch (prefix_type) {
		case DUMP_PREFIX_ADDRESS:
			printk("%s%s%p: %s\n",
```

原237范围：279–283；P2实际引用范围：279–283；Blob短12：44e5a2adf92a；物理行：5；行尾：LF,LF,LF,LF,LF。

### E005

[VERIFIED mykernel/lib/digit/hexdump.c::print_hex_dump]

```c
				   level, prefix_str, ptr + i, linebuf);
			break;
		case DUMP_PREFIX_OFFSET:
			printk("%s%s%.8x: %s\n", level, prefix_str, i, linebuf);
			break;
```

原237范围：284–288；P2实际引用范围：284–288；Blob短12：44e5a2adf92a；物理行：5；行尾：LF,LF,LF,LF,LF。

### E006

[VERIFIED mykernel/lib/digit/hexdump.c::print_hex_dump]

```c
		default:
			printk("%s%s%s\n", level, prefix_str, linebuf);
			break;
		}
	}
```

原237范围：289–293；P2实际引用范围：289–293；Blob短12：44e5a2adf92a；物理行：5；行尾：LF,LF,LF,LF,LF。

### E007

[VERIFIED mykernel/lib/digit/hexdump.c::print_hex_dump]

```c
			break;
		}
	}
```

原237范围：294–295；P2实际引用范围：291–293；Blob短12：44e5a2adf92a；物理行：3；行尾：LF,LF,LF。

### E010

[VERIFIED mykernel/include/linux/kernel/minmax.h::__cmp]

```c
	#define __cmp(x, y, op)	((x) op (y) ? (x) : (y))
```

原237范围：29–33；P2实际引用范围：28–28；Blob短12：d22095ba1acc；物理行：1；行尾：LF。

### E011

[VERIFIED mykernel/include/linux/kernel/minmax.h::__cmp_once]

```c
	#define __cmp_once(x, y, unique_x, unique_y, op) ({	\
				typeof(x) unique_x = (x);				\
				typeof(y) unique_y = (y);				\
				__cmp(unique_x, unique_y, op);			\
			})
```

原237范围：34–35；P2实际引用范围：30–34；Blob短12：d22095ba1acc；物理行：5；行尾：LF,LF,LF,LF,LF。

### E012

[VERIFIED mykernel/include/linux/kernel/minmax.h::min]

```c
	#define min(x, y)	__cmp(x, y, <)
```

原237范围：51–52；P2实际引用范围：51–51；Blob短12：d22095ba1acc；物理行：1；行尾：LF。

### E013

[VERIFIED mykernel/include/linux/kernel/export.h::EXPORT_SYMBOL]

```c
	#define EXPORT_SYMBOL(sym)
```

原237范围：5–8；P2实际引用范围：5–5；Blob短12：139abb47cb01；物理行：1；行尾：LF。

### E019

[VERIFIED mykernel/lib/digit/hexdump.c::hex_dump_to_buffer]

```c
	const u8 *ptr = buf;
	int ngroups;
```

原237范围：130–134；P2实际引用范围：133–134；Blob短12：44e5a2adf92a；物理行：2；行尾：LF,LF。

## 2. 七个普通定位引用（不计P6）


### E008 · mykernel/include/linux/debug/printk.h:228–230 · DUMP_PREFIX_NONE

用途：活动DUMP_PREFIX枚举声明；非定义体，不计P6

```c
		DUMP_PREFIX_NONE,
		DUMP_PREFIX_ADDRESS,
		DUMP_PREFIX_OFFSET
```

### E009 · mykernel/include/linux/debug/printk.h:109–111 · printk

用途：活动printk函数原型；非函数定义体，不计P6

```c
	int vprintk(const char *fmt, va_list args);
	asmlinkage __printf(1, 2) __cold
	int printk(const char *fmt, ...);
```

### E014 · mykernel/scripts/options_flags.cmake:39–43 · CMAKE_C_FLAGS

用途：CMake赋值/编译配置定位；非函数/宏定义体，不计P6

```cmake
undefined
```

### E015 · mykernel/scripts/options_flags.cmake:47–51 · CMAKE_C_FLAGS

用途：CMake赋值/编译配置定位；非函数/宏定义体，不计P6

```cmake
undefined
```

### E016 · mykernel/scripts/options_flags.cmake:58–62 · CMAKE_C_FLAGS

用途：CMake赋值/编译配置定位；非函数/宏定义体，不计P6

```cmake
undefined
```

### E017 · mykernel/scripts/options_flags.cmake:63–67 · CMAKE_C_FLAGS

用途：CMake赋值/编译配置定位；非函数/宏定义体，不计P6

```cmake
undefined
```

### E018 · mykernel/scripts/options_flags.cmake:68–70 · CMAKE_C_FLAGS

用途：CMake赋值/编译配置定位；非函数/宏定义体，不计P6

```cmake
undefined
```

## 3. 补充普通定位（不计19处固定窗口、不计P6）


### S01 · mykernel/lib/digit/hexdump.c:1–20

确认hexdump.c包含minmax.h与export.h；不计P6

```c
// SPDX-License-Identifier: GPL-2.0-only
/*
 * lib/hexdump.c
 */

#include <linux/kernel/types.h>
#include <linux/kernel/ctype.h>
#include <linux/lib/errno.h>
#include <linux/kernel/kernel.h>
#include <linux/kernel/minmax.h>
#include <linux/kernel/export.h>
#include <asm-generic/unaligned.h>


#include <linux/kernel/log2.h>

const char hex_asc[] = "0123456789abcdef";
EXPORT_SYMBOL(hex_asc);
const char hex_asc_upper[] = "0123456789ABCDEF";
EXPORT_SYMBOL(hex_asc_upper);
```

### S02 · mykernel/lib/digit/hexdump.c:130–132

hex_dump_to_buffer函数签名与char *linebuf形参；类型对照，不计P6

```c
int
hex_dump_to_buffer(const void *buf, size_t len, int rowsize,
		int groupsize, char *linebuf, size_t linebuflen, bool ascii) {
```

### S03 · mykernel/lib/digit/hexdump.c:263–266

print_hex_dump函数签名；确认rowsize/len等形参，不计P6

```c
void
print_hex_dump(const char *level, const char *prefix_str,
		int prefix_type, int rowsize, int groupsize,
		const void *buf, size_t len, bool ascii) {
```

### S04 · mykernel/lib/digit/hexdump.c:295

EXPORT_SYMBOL(print_hex_dump)调用位于函数定义体外；不计P6

```c
EXPORT_SYMBOL(print_hex_dump);
```

### S05 · mykernel/include/linux/debug/printk.h:232–239

被注释的helper/print_hex_dump/print_hex_dump_bytes原型；不计P6

```c
	// extern void hex_dump_to_buffer(const void *buf, size_t len,
	// 			       int rowsize, int groupsize,
	// 			       char *linebuf, size_t linebuflen, bool ascii);
	// extern void print_hex_dump(const char *level, const char *prefix_str,
	// 			   int prefix_type, int rowsize, int groupsize,
	// 			   const void *buf, size_t len, bool ascii);
	// extern void print_hex_dump_bytes(const char *prefix_str, int prefix_type,
	// 				 const void *buf, size_t len);
```

### S06 · mykernel/include/linux/kernel/minmax.h:29–35

保留237原E010/E011定位范围，说明其与实际__cmp/__cmp_once定义边界不符；不计P6

```c

	#define __cmp_once(x, y, unique_x, unique_y, op) ({	\
				typeof(x) unique_x = (x);				\
				typeof(y) unique_y = (y);				\
				__cmp(unique_x, unique_y, op);			\
			})

```

### S07 · mykernel/include/linux/kernel/export.h:5–8

保留237原E013范围；仅第5行定义EXPORT_SYMBOL，其余为相邻兄弟宏；不计P6

```c
	#define EXPORT_SYMBOL(sym)
	#define EXPORT_SYMBOL_GPL(sym)
	#define EXPORT_SYMBOL_NS(sym, ns)
	#define EXPORT_SYMBOL_NS_GPL(sym, ns)
```

### S08 · mykernel/scripts/options_flags.cmake:52

-Wextra在此文件中为注释，不推断最终全局警告配置；不计P6

```c
# -Wextra
```

## 4. P2边界说明

- E001原范围263–267含函数声明行263–266；正式引文缩至函数体内第267行。
- E007原范围294–295包含函数结束括号与函数体外EXPORT_SYMBOL调用；正式引文改用函数体内291–293行，原294–295仍在S04普通定位保留。
- E010原范围29–33实际不含__cmp定义；其定义在第28行。E011原范围34–35只含__cmp_once宏末端；实际宏定义为30–34行。正式窗口据符号真实定义重锚。
- E012缩至min宏定义第51行；E013缩至EXPORT_SYMBOL宏定义第5行（6–8为相邻兄弟宏）；E019缩至helper函数体133–134行（130–132为函数声明）。
- 所有原19处材料均已读取并在facts中保留原合同范围；上述调整只保证每个P2引文确实位于对应函数体/宏定义体内，不修改237/237a或源码。


## 5. 源文件身份与读取账

|Key|Path|Blob短12|UTF-8 B|LF|物理行|EOF|CRLF|独算Git Blob SHA-1|
|---|---|---|---:|---:|---:|---|---:|---|
|H|mykernel/lib/digit/hexdump.c|44e5a2adf92a|8661|295|295|LF|0|MATCH|
|K|mykernel/include/linux/debug/printk.h|def2a49f2b8f|8011|240|241|NONE|0|MATCH|
|M|mykernel/include/linux/kernel/minmax.h|d22095ba1acc|4681|162|162|LF|0|MATCH|
|X|mykernel/include/linux/kernel/export.h|139abb47cb01|5548|162|162|LF|0|MATCH|
|C|mykernel/scripts/options_flags.cmake|6019436417ad|2658|84|85|NONE|0|MATCH|

## 6. P6分账

正式窗口12；self_check.verified_claims=12；quotes_reconfirmed=12；downgraded_to_inferred=0。七个普通定位引用及补充定位均不计P6。167 helper原有验收/引文不重复计入168。