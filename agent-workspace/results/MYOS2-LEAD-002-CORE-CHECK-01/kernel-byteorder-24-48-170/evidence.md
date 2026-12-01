# 170 源码与旧物证据

X14a 作者 `MYOS2-LEAD-002-CODEX-EXEC-33`。固定源码 `time@a039d9803ade`，旧成品 `exec@aaf492aaacbd`。行号按固定 Git 对象的物理行，Blob 短12 取实际对象身份。围栏和 facts 的 quote 使用同一固定文本。TAB、空行、片段终末 LF 与源 EOF 都按原字节记载。

## 正式定义体窗口

据 240 列 13 个正式窗，每窗在所列函数体内。F09 和 F10 属同一 BE48 写定义。

### F01 · 三个 BE24 位权与按位组合

`time@a039d9803ade` · `mykernel/include/linux/kernel/asm-generic/unaligned.h` · Blob `7afeb6f4eb15` · L87–L87。

40 字节，TAB 2，行首 TAB 1，LF 1。`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

定义 L85–L88，窗位于定义体内。

[VERIFIED mykernel/include/linux/kernel/asm-generic/unaligned.h::__get_unaligned_be24]
```c
		return p[0] << 16 | p[1] << 8 | p[2];
```

### F02 · BE24 外层直接委托及返回

`time@a039d9803ade` · `mykernel/include/linux/kernel/asm-generic/unaligned.h` · Blob `7afeb6f4eb15` · L92–L92。

34 字节，TAB 2，行首 TAB 1，LF 1。`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

定义 L90–L93，窗位于定义体内。

[VERIFIED mykernel/include/linux/kernel/asm-generic/unaligned.h::get_unaligned_be24]
```c
		return __get_unaligned_be24(p);
```

### F03 · 三个 LE24 位权与按位组合

`time@a039d9803ade` · `mykernel/include/linux/kernel/asm-generic/unaligned.h` · Blob `7afeb6f4eb15` · L97–L97。

40 字节，TAB 2，行首 TAB 1，LF 1。`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

定义 L95–L98，窗位于定义体内。

[VERIFIED mykernel/include/linux/kernel/asm-generic/unaligned.h::__get_unaligned_le24]
```c
		return p[0] | p[1] << 8 | p[2] << 16;
```

### F04 · LE24 外层直接委托及返回

`time@a039d9803ade` · `mykernel/include/linux/kernel/asm-generic/unaligned.h` · Blob `7afeb6f4eb15` · L102–L102。

34 字节，TAB 2，行首 TAB 1，LF 1。`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

定义 L100–L103，窗位于定义体内。

[VERIFIED mykernel/include/linux/kernel/asm-generic/unaligned.h::get_unaligned_le24]
```c
		return __get_unaligned_le24(p);
```

### F05 · BE24 的三条赋值和各自后增

`time@a039d9803ade` · `mykernel/include/linux/kernel/asm-generic/unaligned.h` · Blob `7afeb6f4eb15` · L107–L109。

53 字节，TAB 6，行首 TAB 3，LF 3。`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

定义 L105–L110，窗位于定义体内。

[VERIFIED mykernel/include/linux/kernel/asm-generic/unaligned.h::__put_unaligned_be24]
```c
		*p++ = val >> 16;
		*p++ = val >> 8;
		*p++ = val;
```

### F06 · BE24 写外层委托

`time@a039d9803ade` · `mykernel/include/linux/kernel/asm-generic/unaligned.h` · Blob `7afeb6f4eb15` · L114–L114。

32 字节，TAB 2，行首 TAB 1，LF 1。`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

定义 L112–L115，窗位于定义体内。

[VERIFIED mykernel/include/linux/kernel/asm-generic/unaligned.h::put_unaligned_be24]
```c
		__put_unaligned_be24(val, p);
```

### F07 · LE24 的三条赋值和各自后增

`time@a039d9803ade` · `mykernel/include/linux/kernel/asm-generic/unaligned.h` · Blob `7afeb6f4eb15` · L119–L121。

53 字节，TAB 6，行首 TAB 3，LF 3。`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

定义 L117–L122，窗位于定义体内。

[VERIFIED mykernel/include/linux/kernel/asm-generic/unaligned.h::__put_unaligned_le24]
```c
		*p++ = val;
		*p++ = val >> 8;
		*p++ = val >> 16;
```

### F08 · LE24 写外层委托

`time@a039d9803ade` · `mykernel/include/linux/kernel/asm-generic/unaligned.h` · Blob `7afeb6f4eb15` · L126–L126。

32 字节，TAB 2，行首 TAB 1，LF 1。`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

定义 L124–L127，窗位于定义体内。

[VERIFIED mykernel/include/linux/kernel/asm-generic/unaligned.h::put_unaligned_le24]
```c
		__put_unaligned_le24(val, p);
```

### F09 · BE48 写的高三字节

`time@a039d9803ade` · `mykernel/include/linux/kernel/asm-generic/unaligned.h` · Blob `7afeb6f4eb15` · L131–L133。

60 字节，TAB 6，行首 TAB 3，LF 3。`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

定义 L129–L137，窗位于定义体内。

[VERIFIED mykernel/include/linux/kernel/asm-generic/unaligned.h::__put_unaligned_be48]
```c
		*p++ = val >> 40;
		*p++ = val >> 32;
		*p++ = val >> 24;
```

### F10 · BE48 写的低三字节

`time@a039d9803ade` · `mykernel/include/linux/kernel/asm-generic/unaligned.h` · Blob `7afeb6f4eb15` · L134–L136。

53 字节，TAB 6，行首 TAB 3，LF 3。`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

定义 L129–L137，窗位于定义体内。

[VERIFIED mykernel/include/linux/kernel/asm-generic/unaligned.h::__put_unaligned_be48]
```c
		*p++ = val >> 16;
		*p++ = val >> 8;
		*p++ = val;
```

### F11 · BE48 写外层委托

`time@a039d9803ade` · `mykernel/include/linux/kernel/asm-generic/unaligned.h` · Blob `7afeb6f4eb15` · L141–L141。

32 字节，TAB 2，行首 TAB 1，LF 1。`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

定义 L139–L142，窗位于定义体内。

[VERIFIED mykernel/include/linux/kernel/asm-generic/unaligned.h::put_unaligned_be48]
```c
		__put_unaligned_be48(val, p);
```

### F12 · BE48 的显式 u64 转换、位权与 OR

`time@a039d9803ade` · `mykernel/include/linux/kernel/asm-generic/unaligned.h` · Blob `7afeb6f4eb15` · L146–L147。

97 字节，TAB 5，行首 TAB 2，LF 2。`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

定义 L144–L148，窗位于定义体内。

[VERIFIED mykernel/include/linux/kernel/asm-generic/unaligned.h::__get_unaligned_be48]
```c
		return (u64)p[0] << 40 | (u64)p[1] << 32 | (u64)p[2] << 24 |
			p[3] << 16 | p[4] << 8 | p[5];
```

### F13 · BE48 外层直接委托及返回

`time@a039d9803ade` · `mykernel/include/linux/kernel/asm-generic/unaligned.h` · Blob `7afeb6f4eb15` · L152–L152。

34 字节，TAB 2，行首 TAB 1，LF 1。`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

定义 L150–L153，窗位于定义体内。

[VERIFIED mykernel/include/linux/kernel/asm-generic/unaligned.h::get_unaligned_be48]
```c
		return __get_unaligned_be48(p);
```

## 普通定位

O 项包含类型、函数签名、原生宏背景、头末尾和启动自检原句，计入普通定位。

### O01 · 原生 packed 读取与写宏背景

`time@a039d9803ade` · `mykernel/include/linux/kernel/asm-generic/unaligned.h` · Blob `7afeb6f4eb15` · L12–L23。

459 字节，TAB 44，行首 TAB 10，LF 12。`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```c
	#define __get_unaligned_t(type, ptr) ({						\
		const struct { type x; } __packed *__pptr = (typeof(__pptr))(ptr);	\
		__pptr->x;								\
	})

	#define __put_unaligned_t(type, val, ptr) do {					\
		struct { type x; } __packed *__pptr = (typeof(__pptr))(ptr);		\
		__pptr->x = (val);							\
	} while (0)

	#define get_unaligned(ptr)	__get_unaligned_t(typeof(*(ptr)), (ptr))
	#define put_unaligned(val, ptr) __put_unaligned_t(typeof(*(ptr)), (val), (ptr))
```

### O02 · BE24 内层读签名与开括号

`time@a039d9803ade` · `mykernel/include/linux/kernel/asm-generic/unaligned.h` · Blob `7afeb6f4eb15` · L85–L86。

56 字节，TAB 2，行首 TAB 2，LF 2。`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```c
	static inline u32 __get_unaligned_be24(const u8 *p)
	{
```

### O03 · BE24 外层读签名与开括号

`time@a039d9803ade` · `mykernel/include/linux/kernel/asm-generic/unaligned.h` · Blob `7afeb6f4eb15` · L90–L91。

56 字节，TAB 2，行首 TAB 2，LF 2。`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```c
	static inline u32 get_unaligned_be24(const void *p)
	{
```

### O04 · LE24 内层读签名与开括号

`time@a039d9803ade` · `mykernel/include/linux/kernel/asm-generic/unaligned.h` · Blob `7afeb6f4eb15` · L95–L96。

56 字节，TAB 2，行首 TAB 2，LF 2。`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```c
	static inline u32 __get_unaligned_le24(const u8 *p)
	{
```

### O05 · LE24 外层读签名与开括号

`time@a039d9803ade` · `mykernel/include/linux/kernel/asm-generic/unaligned.h` · Blob `7afeb6f4eb15` · L100–L101。

56 字节，TAB 2，行首 TAB 2，LF 2。`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```c
	static inline u32 get_unaligned_le24(const void *p)
	{
```

### O06 · BE24 内层写签名与开括号

`time@a039d9803ade` · `mykernel/include/linux/kernel/asm-generic/unaligned.h` · Blob `7afeb6f4eb15` · L105–L106。

66 字节，TAB 2，行首 TAB 2，LF 2。`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```c
	static inline void __put_unaligned_be24(const u32 val, u8 *p)
	{
```

### O07 · BE24 外层写签名与开括号

`time@a039d9803ade` · `mykernel/include/linux/kernel/asm-generic/unaligned.h` · Blob `7afeb6f4eb15` · L112–L113。

66 字节，TAB 2，行首 TAB 2，LF 2。`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```c
	static inline void put_unaligned_be24(const u32 val, void *p)
	{
```

### O08 · LE24 内层写签名与开括号

`time@a039d9803ade` · `mykernel/include/linux/kernel/asm-generic/unaligned.h` · Blob `7afeb6f4eb15` · L117–L118。

66 字节，TAB 2，行首 TAB 2，LF 2。`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```c
	static inline void __put_unaligned_le24(const u32 val, u8 *p)
	{
```

### O09 · LE24 外层写签名与开括号

`time@a039d9803ade` · `mykernel/include/linux/kernel/asm-generic/unaligned.h` · Blob `7afeb6f4eb15` · L124–L125。

66 字节，TAB 2，行首 TAB 2，LF 2。`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```c
	static inline void put_unaligned_le24(const u32 val, void *p)
	{
```

### O10 · BE48 内层写签名与开括号

`time@a039d9803ade` · `mykernel/include/linux/kernel/asm-generic/unaligned.h` · Blob `7afeb6f4eb15` · L129–L130。

66 字节，TAB 2，行首 TAB 2，LF 2。`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```c
	static inline void __put_unaligned_be48(const u64 val, u8 *p)
	{
```

### O11 · BE48 外层写签名与开括号

`time@a039d9803ade` · `mykernel/include/linux/kernel/asm-generic/unaligned.h` · Blob `7afeb6f4eb15` · L139–L140。

66 字节，TAB 2，行首 TAB 2，LF 2。`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```c
	static inline void put_unaligned_be48(const u64 val, void *p)
	{
```

### O12 · BE48 内层读签名与开括号

`time@a039d9803ade` · `mykernel/include/linux/kernel/asm-generic/unaligned.h` · Blob `7afeb6f4eb15` · L144–L145。

56 字节，TAB 2，行首 TAB 2，LF 2。`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```c
	static inline u64 __get_unaligned_be48(const u8 *p)
	{
```

### O13 · BE48 外层读签名与开括号

`time@a039d9803ade` · `mykernel/include/linux/kernel/asm-generic/unaligned.h` · Blob `7afeb6f4eb15` · L150–L151。

56 字节，TAB 2，行首 TAB 2，LF 2。`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```c
	static inline u64 get_unaligned_be48(const void *p)
	{
```

### O14 · 固定头文件尾部空行、endif 和 EOF

`time@a039d9803ade` · `mykernel/include/linux/kernel/asm-generic/unaligned.h` · Blob `7afeb6f4eb15` · L154–L155。

40 字节，TAB 0，行首 TAB 0，LF 2。`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=yes`。

```c

#endif /* __ASM_GENERIC_UNALIGNED_H */
```

### O15 · 内核 types 的 UAPI include 文本

`time@a039d9803ade` · `mykernel/include/linux/kernel/types.h` · Blob `ef531baa8317` · L1–L8。

170 字节，TAB 3，行首 TAB 3，LF 8。`quote_ends_lf=yes`，`source_eof_lf=no`，`reaches_source_eof=no`。

```c
/* SPDX-License-Identifier: GPL-2.0 */
#ifndef _LINUX_TYPES_H
#define _LINUX_TYPES_H

	#define __EXPORTED_HEADERS__
	#include <uapi/linux/types.h>

	#ifndef __ASSEMBLY__
```

### O16 · UAPI types 的同名 int-ll64 include

`time@a039d9803ade` · `mykernel/include/uapi/linux/types.h` · Blob `a4b78ee2a072` · L1–L8。

199 字节，TAB 5，行首 TAB 3，LF 8。`quote_ends_lf=yes`，`source_eof_lf=no`，`reaches_source_eof=no`。

```c
/* SPDX-License-Identifier: GPL-2.0 WITH Linux-syscall-note */
#ifndef _UAPI_LINUX_TYPES_H
#define _UAPI_LINUX_TYPES_H

	#include <asm-generic/int-ll64.h>

	#ifndef __ASSEMBLY__
	#	ifndef	__KERNEL__
```

### O17 · u8 / u32 / u64 别名候选链

`time@a039d9803ade` · `mykernel/include/linux/kernel/asm-generic/int-ll64.h` · Blob `101d49bbd30f` · L8–L21。

291 字节，TAB 25，行首 TAB 9，LF 14。`quote_ends_lf=yes`，`source_eof_lf=no`，`reaches_source_eof=no`。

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

### O18 · 无符号基础类型 typedef 与条件文本

`time@a039d9803ade` · `mykernel/include/uapi/asm-generic/int-ll64.h` · Blob `14802a5ae5f4` · L20–L35。

362 字节，TAB 42，行首 TAB 13，LF 16。`quote_ends_lf=yes`，`source_eof_lf=no`，`reaches_source_eof=no`。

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

### O19 · 启动自检的规范原句，与 lead 同字节

`master@e8e60cd19540` · `agent-workspace/conventions.md` · Blob `ca21465d1319` · L6–L6。

196 字节，TAB 0，行首 TAB 0，LF 1。`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```text
2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。
```

### O20 · time 构建文本自检的首个金丝雀

`time@a039d9803ade` · `mykernel/scripts/options_flags.cmake` · Blob `6019436417ad` · L41–L41。

42 字节，TAB 1，行首 TAB 1，LF 1。`quote_ends_lf=yes`，`source_eof_lf=no`，`reaches_source_eof=no`。

```text
	-m64 -mcmodel=kernel -fno-pie -fno-pic \
```

### O21 · time 源码自检的第二个金丝雀

`time@a039d9803ade` · `mykernel/debug/panic.c` · Blob `2e9d5b195559` · L79–L79。

32 字节，TAB 1，行首 TAB 1，LF 1。`quote_ends_lf=yes`，`source_eof_lf=no`，`reaches_source_eof=no`。

```c
	this_cpu = smp_processor_id();
```

### O22 · 固定配置文本末端及无终末 LF 的原样记录

`time@a039d9803ade` · `mykernel/scripts/options_flags.cmake` · Blob `6019436417ad` · L81–L85。

174 字节，TAB 4，行首 TAB 4，LF 4。`quote_ends_lf=no`，`source_eof_lf=no`，`reaches_source_eof=yes`。

围栏闭合前的换行只供排版。facts 中的 quote 保存该段的实际末字节。

```text
	${PROJECT_SOURCE_DIR}/include/linux/kernel
	${PROJECT_SOURCE_DIR}/arch/${ARCH}
	${PROJECT_SOURCE_DIR}/arch/${ARCH}/include
	${PROJECT_SOURCE_DIR}/arch/${ARCH}/include/uapi
)
```

## corrections_169

`CORE-KERNEL-HEX-GROUPED-FORMAT-169::R169-01` 随 240 追加，`mainline_close=PENDING`。本节分列固定源码 R 项和旧成品 P 项，均按普通定位记账。新旧位置的 `supersedes` 路径、字段、节点和边 ID 见下表及 facts。

| 补正 | 旧成品定位 | 固定源码定位 | 消费值或目标 |
| --- | --- | --- | --- |
| D169_02 | P01–P04 | R01–R06 | 整数游标 18，最大已形成 OUT 指针 17，最大写 17，许可 18，格式化器 0 |
| high and low digits | P05、P06、P07、P09、P10、P11 | R04、R07、R08 | R-G01–R-G04，写者为 H197/H200 赋值 |
| given character printable by table/mask | P06、P08、P10、P12 | R09–R12 | R-G05–R-G14，写者为 H220 赋值 |
| g2、g4 / g8 | P13–P15 | R13–R16 | 两个旧字符串 '0' 订为数值 0，ll 单列 L |

### 固定源码 R 项

### R01 · helper 签名、许可长度和整数 lx

`time@a039d9803ade` · `mykernel/lib/digit/hexdump.c` · Blob `44e5a2adf92a` · L130–L138。

219 字节，TAB 8，行首 TAB 7，LF 9。`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```c
int
hex_dump_to_buffer(const void *buf, size_t len, int rowsize,
		int groupsize, char *linebuf, size_t linebuflen, bool ascii) {
	const u8 *ptr = buf;
	int ngroups;
	u8 ch;
	int j, lx = 0;
	int ascii_column;
	int ret;
```

### R02 · 分组归一、给定输入的标量分流和首个已跳过的分组条件

`time@a039d9803ade` · `mykernel/lib/digit/hexdump.c` · Blob `44e5a2adf92a` · L140–L160。

459 字节，TAB 26，行首 TAB 16，LF 21。`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```c
	if (rowsize != 16 && rowsize != 32)
		rowsize = 16;

	if (len > rowsize)		/* limit to one line at a time */
		len = rowsize;
	if (!is_power_of_2(groupsize) || groupsize > 8)
		groupsize = 1;
	if ((len % groupsize) != 0)	/* no mixed size output */
		groupsize = 1;

	ngroups = len / groupsize;
	ascii_column = rowsize * 2 + rowsize / groupsize + 1;

	if (!linebuflen)
		goto overflow1;

	if (!len)
		goto nil;

	if (groupsize == 8) {
		const u64 *ptr8 = buf;
```

### R03 · 其余两条分组分支及各自 formatter 调用位置

`time@a039d9803ade` · `mykernel/lib/digit/hexdump.c` · Blob `44e5a2adf92a` · L170–L186。

447 字节，TAB 43，行首 TAB 15，LF 17。`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```c
	} else if (groupsize == 4) {
		const u32 *ptr4 = buf;

		for (j = 0; j < ngroups; j++) {
			ret = snprintf(linebuf + lx, linebuflen - lx,
					   "%s%8.8x", j ? " " : "",
					   get_unaligned(ptr4 + j));
			if (ret >= linebuflen - lx)
				goto overflow1;
			lx += ret;
		}
	} else if (groupsize == 2) {
		const u16 *ptr2 = buf;

		for (j = 0; j < ngroups; j++) {
			ret = snprintf(linebuf + lx, linebuflen - lx,
					   "%s%4.4x", j ? " " : "",
```

### R04 · 标量门限、高低字符赋值、尾空格与循环后减量

`time@a039d9803ade` · `mykernel/lib/digit/hexdump.c` · Blob `44e5a2adf92a` · L192–L207。

319 字节，TAB 44，行首 TAB 16，LF 16。`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```c
	} else {
		for (j = 0; j < len; j++) {
			if (linebuflen < lx + 2)
				goto overflow2;
			ch = ptr[j];
			linebuf[lx++] = hex_asc_hi(ch);
			if (linebuflen < lx + 2)
				goto overflow2;
			linebuf[lx++] = hex_asc_lo(ch);
			if (linebuflen < lx + 2)
				goto overflow2;
			linebuf[lx++] = ' ';
		}
		if (j)
			lx--;
	}
```

### R05 · overflow2 的 NUL 赋值、整数后增和 overflow1 的返回

`time@a039d9803ade` · `mykernel/lib/digit/hexdump.c` · Blob `44e5a2adf92a` · L225–L228。

117 字节，TAB 2，行首 TAB 2，LF 4。`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```c
overflow2:
	linebuf[lx++] = '\0';
overflow1:
	return ascii ? ascii_column + len : (groupsize * 2 + 1) * ngroups - 1;
```

### R06 · vsnprintf 内部才建立输出许可 end

`time@a039d9803ade` · `mykernel/lib/printf/vsprintf.c` · Blob `7a3786ed49c0` · L2651–L2652。

31 字节，TAB 2，行首 TAB 2，LF 2。`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```c
	str = buf;
	end = buf + size;
```

### R07 · 高低半字节宏通过表给出字符值

`time@a039d9803ade` · `mykernel/include/linux/kernel/hex.h` · Blob `595df1c69486` · L7–L9。

122 字节，TAB 2，行首 TAB 0，LF 3。`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```c
extern const char hex_asc[];
#define hex_asc_lo(x)	hex_asc[((x) & 0x0f)]
#define hex_asc_hi(x)	hex_asc[((x) & 0xf0) >> 4]
```

### R08 · 标量路径使用的小写字符表定义

`time@a039d9803ade` · `mykernel/lib/digit/hexdump.c` · Blob `44e5a2adf92a` · L17–L18。

67 字节，TAB 0，行首 TAB 0，LF 2。`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```c
const char hex_asc[] = "0123456789abcdef";
EXPORT_SYMBOL(hex_asc);
```

### R09 · 读 ch、条件选择及 ASCII helper 赋值

`time@a039d9803ade` · `mykernel/lib/digit/hexdump.c` · Blob `44e5a2adf92a` · L216–L224。

190 字节，TAB 13，行首 TAB 8，LF 9。`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```c
	for (j = 0; j < len; j++) {
		if (linebuflen < lx + 2)
			goto overflow2;
		ch = ptr[j];
		linebuf[lx++] = (isascii(ch) && isprint(ch)) ? ch : '.';
	}
nil:
	linebuf[lx] = '\0';
	return lx;
```

### R10 · 表、类别位与分类值取法

`time@a039d9803ade` · `mykernel/include/linux/kernel/ctype.h` · Blob `52d748164a42` · L12–L23。

365 字节，TAB 26，行首 TAB 10，LF 12。`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```c
	#define _U	0x01	/* upper */
	#define _L	0x02	/* lower */
	#define _D	0x04	/* digit */
	#define _C	0x08	/* cntrl */
	#define _P	0x10	/* punct */
	#define _S	0x20	/* white space (space/lf/tab) */
	#define _X	0x40	/* hex digit */
	#define _SP	0x80	/* hard space (0x20) */

	extern const unsigned char _ctype[];

	#define __ismask(x) (_ctype[(int)(unsigned char)(x)])
```

### R11 · isprint 和 isascii 的宏定义文本

`time@a039d9803ade` · `mykernel/include/linux/kernel/ctype.h` · Blob `52d748164a42` · L29–L37。

404 字节，TAB 14，行首 TAB 8，LF 9。`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```c
	#define islower(c)	((__ismask(c)&(_L)) != 0)
	#define isprint(c)	((__ismask(c)&(_P|_U|_L|_D|_SP)) != 0)
	#define ispunct(c)	((__ismask(c)&(_P)) != 0)
	/* Note: isspace() must return false for %NUL-terminator */
	#define isspace(c)	((__ismask(c)&(_S)) != 0)
	#define isupper(c)	((__ismask(c)&(_U)) != 0)
	#define isxdigit(c)	((__ismask(c)&(_D|_X)) != 0)

	#define isascii(c) (((unsigned char)(c))<=0x7f)
```

### R12 · 类别表在 0x47 处的实际值

`time@a039d9803ade` · `mykernel/lib/ctype.c` · Blob `cc61818186e2` · L20–L20。

56 字节，TAB 2，行首 TAB 0，LF 1。`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```c
_P,_U|_X,_U|_X,_U|_X,_U|_X,_U|_X,_U|_X,_U,		/* 64-71 */
```

### R13 · 解码函数中的 char qualifier

`time@a039d9803ade` · `mykernel/lib/printf/vsprintf.c` · Blob `7a3786ed49c0` · L2416–L2421。

133 字节，TAB 2，行首 TAB 2，LF 6。`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```c
static noinline_for_stack
int format_decode(const char *fmt, struct printf_spec *spec)
{
	const char *start = fmt;
	char qualifier;

```

### R14 · 含首行空行的数值零初始化与双 l 处理

`time@a039d9803ade` · `mykernel/lib/printf/vsprintf.c` · Blob `7a3786ed49c0` · L2500–L2516。

340 字节，TAB 36，行首 TAB 15，LF 17。`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```c

qualifier:
	/* get the conversion qualifier */
	qualifier = 0;
	if (*fmt == 'h' || _tolower(*fmt) == 'l' ||
	    *fmt == 'z' || *fmt == 't') {
		qualifier = *fmt++;
		if (unlikely(qualifier == *fmt)) {
			if (qualifier == 'l') {
				qualifier = 'L';
				++fmt;
			} else if (qualifier == 'h') {
				qualifier = 'H';
				++fmt;
			}
		}
	}
```

### R15 · 内部 L 的 LONG_LONG 分支

`time@a039d9803ade` · `mykernel/lib/printf/vsprintf.c` · Blob `7a3786ed49c0` · L2571–L2572。

61 字节，TAB 3，行首 TAB 2，LF 2。`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```c
	if (qualifier == 'L')
		spec->type = FORMAT_TYPE_LONG_LONG;
```

### R16 · 默认整数分支对 SIGN 的使用

`time@a039d9803ade` · `mykernel/lib/printf/vsprintf.c` · Blob `7a3786ed49c0` · L2586–L2589。

129 字节，TAB 6，行首 TAB 4，LF 4。`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```c
	} else {
		BUILD_BUG_ON(FORMAT_TYPE_UINT + SIGN != FORMAT_TYPE_INT);
		spec->type = FORMAT_TYPE_UINT + (spec->flags & SIGN);
	}
```

### 169 旧成品 P 项

### P01 · 169 正文的游标／形成指针列定义

`exec@aaf492aaacbd` · `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hex-grouped-format-169/kernel-hex-grouped-format.md` · Blob `4464711bcdd8` · L75–L77。

594 字节，TAB 0，行首 TAB 0，LF 3。`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```text
所有位置均以 OUT 起点为 0。最大游标为 helper 的 `lx` 和各 formatter 游标的最大值，最大形成位置另含 formatter 的许可 `end`。两项都在给定 131 字节对象内。每个字节写入的顺序、旧值、新值和来源在结构化事实中给出。可见文本按 JSON 字符串写法表示，`\u0020` 为一个空格，`\\` 为一个反斜杠，`\u0060` 为一个反引号。

| 案例 | len／row | 组宽输入→有效 | B | ASCII | 组数／ASCII 列 | 格式化次 | 出口 | 返回／NUL／最终 lx | 最大游标／形成位置 | 可见字符串 |
```

### P02 · 169 正文 D169_02 原 18／18 行

`exec@aaf492aaacbd` · `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hex-grouped-format-169/kernel-hex-grouped-format.md` · Blob `4464711bcdd8` · L90–L90。

114 字节，TAB 0，行首 TAB 0，LF 1。`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```text
| D169_02 | 6／16 | 4→1 | 18 | 否 | 6／49 | 0 | overflow2 | 17／17／18 | 18／18 | `"41 42 43 44 45 46"` |
```

### P03 · 169 D169_02 旧给定与 formatter 空数组

`exec@aaf492aaacbd` · `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hex-grouped-format-169/facts-and-boundaries.yaml` · Blob `667109dead37` · L2585–L2604。

439 字节，TAB 0，行首 TAB 0，LF 20。`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```text
- id: D169_02
  len_input: 6
  len_effective: 6
  rowsize_input: 16
  rowsize_effective: 16
  group_input: 4
  group_initial_selection_valid: true
  group_divides_len: false
  group_effective: 1
  ngroups: 6
  ascii: false
  ascii_column: 49
  B: 18
  real_out_capacity: 131
  input_size: 6
  input_hex: 41 42 43 44 45 46
  GIVEN_min_input_base_alignment_bytes: 8
  grouped_call_count: 0
  grouped_calls: []
  fallback_input_read_count: 6
```

### P04 · 169 D169_02 旧出口、最终像和游标字段

`exec@aaf492aaacbd` · `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hex-grouped-format-169/facts-and-boundaries.yaml` · Blob `667109dead37` · L2611–L2639。

786 字节，TAB 0，行首 TAB 0，LF 29。`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```text
  - [5, '46', 4, 6, 16, 17]
  fallback_lx_decrement_executed: false
  ascii_padding_count: 0
  ascii_padding_steps: []
  ascii_read_count: 0
  ctype_read_count: 0
  ascii_steps: []
  exit: overflow2
  first_failed_gate:
    kind: scalar_space_gate
    j: 5
    lx: 17
    minimum_capacity: 19
  final_lx: 18
  helper_return: 17
  helper_length_demand: 17
  nul_index: 17
  visible_string: 41 42 43 44 45 46
  out_prefix_through_nul_hex: 34 31 20 34 32 20 34 33 20 34 34 20 34 35 20 34 36 00
  out_untouched_suffix:
    start: 18
    exclusive_end: 131
    byte_hex: 7e
  out_untouched_at_or_above_B: true
  max_out_logical_cursor_offset: 18
  max_out_pointer_offset_including_end: 18
  highest_out_physical_store_offset: 17
  out_offsets_in_live_object: true
  physical_write_count: 18
```

### P05 · 169 原 scalar_digits 节点

`exec@aaf492aaacbd` · `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hex-grouped-format-169/kernel-hex-grouped-format-paths.dot` · Blob `6fb38eec4c5f` · L40–L40。

77 字节，TAB 0，行首 TAB 0，LF 1。`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```text
  "lib.digit.scalar_digits" [label="hex_asc_hi / hex_asc_lo", kind="macro"];
```

### P06 · 169 原 ASCII 实参、分类和 OUT 节点

`exec@aaf492aaacbd` · `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hex-grouped-format-169/kernel-hex-grouped-format-paths.dot` · Blob `6fb38eec4c5f` · L44–L48。

347 字节，TAB 0，行首 TAB 0，LF 5。`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```text
  "lib.digit.ascii_value" [label="Given input character", kind="data"];
  "lib.digit.isascii" [label="isascii", kind="macro"];
  "lib.digit.isprint" [label="isprint", kind="macro"];
  "lib.digit.ismask" [label="__ismask and _ctype class lookup", kind="macro"];
  "lib.digit.out" [label="OUT[131] initial 7e and ordered byte events", kind="data"];
```

### P07 · 169 原高低位写边

`exec@aaf492aaacbd` · `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hex-grouped-format-169/kernel-hex-grouped-format-paths.dot` · Blob `6fb38eec4c5f` · L118–L118。

97 字节，TAB 0，行首 TAB 0，LF 1。`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```text
  "lib.digit.scalar_digits" -> "lib.digit.out" [label="high and low digits", kind="DATA_WRITE"];
```

### P08 · 169 原 ASCII 计算和写边

`exec@aaf492aaacbd` · `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hex-grouped-format-169/kernel-hex-grouped-format-paths.dot` · Blob `6fb38eec4c5f` · L128–L131。

450 字节，TAB 0，行首 TAB 0，LF 4。`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```text
  "lib.digit.ascii_value" -> "lib.digit.isascii" [label="byte consumed by ASCII test", kind="EXPRESSION_DATA"];
  "lib.digit.isascii" -> "lib.digit.isprint" [label="in range in all modeled ASCII reads", kind="SHORT_CIRCUIT_CONTROL"];
  "lib.digit.isprint" -> "lib.digit.ismask" [label="ctype mask and table index", kind="MACRO_EXPANSION"];
  "lib.digit.ismask" -> "lib.digit.out" [label="given character printable by table/mask", kind="DATA_WRITE"];
```

### P09 · 169 原 scalar_digits 事实节点

`exec@aaf492aaacbd` · `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hex-grouped-format-169/facts-and-boundaries.yaml` · Blob `667109dead37` · L2711–L2713。

83 字节，TAB 0，行首 TAB 0，LF 3。`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```text
  - id: lib.digit.scalar_digits
    label: hex_asc_hi / hex_asc_lo
    kind: macro
```

### P10 · 169 原 ASCII 分类和 OUT 事实节点

`exec@aaf492aaacbd` · `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hex-grouped-format-169/facts-and-boundaries.yaml` · Blob `667109dead37` · L2723–L2737。

377 字节，TAB 0，行首 TAB 0，LF 15。`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```text
  - id: lib.digit.ascii_value
    label: Given input character
    kind: data
  - id: lib.digit.isascii
    label: isascii
    kind: macro
  - id: lib.digit.isprint
    label: isprint
    kind: macro
  - id: lib.digit.ismask
    label: __ismask and _ctype class lookup
    kind: macro
  - id: lib.digit.out
    label: OUT[131] initial 7e and ordered byte events
    kind: data
```

### P11 · 169 原高低位事实写边

`exec@aaf492aaacbd` · `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hex-grouped-format-169/facts-and-boundaries.yaml` · Blob `667109dead37` · L2994–L2997。

108 字节，TAB 0，行首 TAB 0，LF 4。`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```text
  - from: lib.digit.scalar_digits
    to: lib.digit.out
    kind: DATA_WRITE
    label: high and low digits
```

### P12 · 169 原 ASCII 计算和事实写边

`exec@aaf492aaacbd` · `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hex-grouped-format-169/facts-and-boundaries.yaml` · Blob `667109dead37` · L3038–L3049。

371 字节，TAB 0，行首 TAB 0，LF 12。`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```text
  - from: lib.digit.isascii
    to: lib.digit.isprint
    kind: SHORT_CIRCUIT_CONTROL
    label: in range in all modeled ASCII reads
  - from: lib.digit.isprint
    to: lib.digit.ismask
    kind: MACRO_EXPANSION
    label: ctype mask and table index
  - from: lib.digit.ismask
    to: lib.digit.out
    kind: DATA_WRITE
    label: given character printable by table/mask
```

### P13 · 169 旧 g2 限定符与 UINT 类型

`exec@aaf492aaacbd` · `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hex-grouped-format-169/facts-and-boundaries.yaml` · Blob `667109dead37` · L165–L170。

165 字节，TAB 0，行首 TAB 0，LF 6。`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```text
      base: 16
      source_qualifier: 无
      decoder_qualifier: '0'
      type: FORMAT_TYPE_UINT
      source_base_type: unsigned short
      variadic_type: int
```

### P14 · 169 旧 g4 限定符与 UINT 类型

`exec@aaf492aaacbd` · `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hex-grouped-format-169/facts-and-boundaries.yaml` · Blob `667109dead37` · L200–L205。

172 字节，TAB 0，行首 TAB 0，LF 6。`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```text
      base: 16
      source_qualifier: 无
      decoder_qualifier: '0'
      type: FORMAT_TYPE_UINT
      source_base_type: unsigned int
      variadic_type: unsigned int
```

### P15 · 169 旧 g8 限定符与 LONG_LONG 类型

`exec@aaf492aaacbd` · `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hex-grouped-format-169/facts-and-boundaries.yaml` · Blob `667109dead37` · L235–L240。

186 字节，TAB 0，行首 TAB 0，LF 6。`quote_ends_lf=yes`，`source_eof_lf=yes`，`reaches_source_eof=no`。

```text
      base: 16
      source_qualifier: ll
      decoder_qualifier: L
      type: FORMAT_TYPE_LONG_LONG
      source_base_type: unsigned long long
      variadic_type: unsigned long long
```
