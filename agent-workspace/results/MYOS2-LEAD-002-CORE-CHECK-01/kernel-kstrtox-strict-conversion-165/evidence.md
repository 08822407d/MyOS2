# 165 固定源码与D00合读证据

正式短窗取同一活动定义内连续原物理行；普通定位另账。K81、82及V3584是原164后缀表达式补正的源码依据；旧83/83/0不改。

## KT165-E001

[VERIFIED mykernel/lib/digit/kstrtox.c::_parse_integer_fixup_radix]
```c
noinline const char
*_parse_integer_fixup_radix(const char *s, unsigned int *base) {
	if (*base == 0) {
		if (s[0] == '0') {
```

mykernel/lib/digit/kstrtox.c:25-28；Blob短12 9c2dce912b90；行尾 LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/kstrtox.c#L25-L28)

## KT165-E002

[VERIFIED mykernel/lib/digit/kstrtox.c::_parse_integer_fixup_radix]
```c
			if (_tolower(s[1]) == 'x' && isxdigit(s[2]))
				*base = 16;
			else
				*base = 8;
```

mykernel/lib/digit/kstrtox.c:29-32；Blob短12 9c2dce912b90；行尾 LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/kstrtox.c#L29-L32)

## KT165-E003

[VERIFIED mykernel/lib/digit/kstrtox.c::_parse_integer_fixup_radix]
```c
		} else
			*base = 10;
	}
	if (*base == 16 && s[0] == '0' && _tolower(s[1]) == 'x')
		s += 2;
```

mykernel/lib/digit/kstrtox.c:33-37；Blob短12 9c2dce912b90；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/kstrtox.c#L33-L37)

## KT165-E004

[VERIFIED mykernel/lib/digit/kstrtox.c::_parse_integer_fixup_radix]
```c
	return s;
```

mykernel/lib/digit/kstrtox.c:38-38；Blob短12 9c2dce912b90；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/kstrtox.c#L38)

## KT165-E005

[VERIFIED mykernel/lib/digit/kstrtox.c::_parse_integer_limit]
```c
noinline unsigned int
_parse_integer_limit(const char *s, unsigned int base,
		unsigned long long *p, size_t max_chars) {
	unsigned long long res;
	unsigned int rv;
```

mykernel/lib/digit/kstrtox.c:50-54；Blob短12 9c2dce912b90；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/kstrtox.c#L50-L54)

## KT165-E006

[VERIFIED mykernel/lib/digit/kstrtox.c::_parse_integer_limit]
```c
	res = 0;
	rv = 0;
	while (max_chars--) {
		unsigned int c = *s;
		unsigned int lc = c | 0x20; /* don't tolower() this line */
```

mykernel/lib/digit/kstrtox.c:56-60；Blob短12 9c2dce912b90；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/kstrtox.c#L56-L60)

## KT165-E007

[VERIFIED mykernel/lib/digit/kstrtox.c::_parse_integer_limit]
```c
		unsigned int val;

		if ('0' <= c && c <= '9')
			val = c - '0';
		else if ('a' <= lc && lc <= 'f')
```

mykernel/lib/digit/kstrtox.c:61-65；Blob短12 9c2dce912b90；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/kstrtox.c#L61-L65)

## KT165-E008

[VERIFIED mykernel/lib/digit/kstrtox.c::_parse_integer_limit]
```c
			val = lc - 'a' + 10;
```

mykernel/lib/digit/kstrtox.c:66-66；Blob短12 9c2dce912b90；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/kstrtox.c#L66)

## KT165-E009

[VERIFIED mykernel/lib/digit/kstrtox.c::_parse_integer_limit]
```c
		else
			break;

		if (val >= base)
			break;
```

mykernel/lib/digit/kstrtox.c:67-71；Blob短12 9c2dce912b90；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/kstrtox.c#L67-L71)

## KT165-E010

[VERIFIED mykernel/lib/digit/kstrtox.c::_parse_integer_limit]
```c
		if (unlikely(res & (~0ull << 60))) {
			if (res > div_u64(ULLONG_MAX - val, base))
				rv |= KSTRTOX_OVERFLOW;
```

mykernel/lib/digit/kstrtox.c:76-78；Blob短12 9c2dce912b90；行尾 LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/kstrtox.c#L76-L78)

## KT165-E011

[VERIFIED mykernel/lib/digit/kstrtox.c::_parse_integer_limit]
```c
		res = res * base + val;
		rv++;
		s++;
```

mykernel/lib/digit/kstrtox.c:80-82；Blob短12 9c2dce912b90；行尾 LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/kstrtox.c#L80-L82)

## KT165-E012

[VERIFIED mykernel/lib/digit/kstrtox.c::_parse_integer_limit]
```c
	*p = res;
	return rv;
```

mykernel/lib/digit/kstrtox.c:84-85；Blob短12 9c2dce912b90；行尾 LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/kstrtox.c#L84-L85)

## KT165-E013

[VERIFIED mykernel/lib/digit/kstrtox.c::_parse_integer]
```c
noinline unsigned int
_parse_integer(const char *s, unsigned int base, unsigned long long *p) {
	return _parse_integer_limit(s, base, p, INT_MAX);
}
```

mykernel/lib/digit/kstrtox.c:88-91；Blob短12 9c2dce912b90；行尾 LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/kstrtox.c#L88-L91)

## KT165-E014

[VERIFIED mykernel/lib/digit/kstrtox.c::_kstrtoull]
```c
static int
_kstrtoull(const char *s, unsigned int base, unsigned long long *res) {
	unsigned long long _res;
	unsigned int rv;
```

mykernel/lib/digit/kstrtox.c:93-96；Blob短12 9c2dce912b90；行尾 LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/kstrtox.c#L93-L96)

## KT165-E015

[VERIFIED mykernel/lib/digit/kstrtox.c::_kstrtoull]
```c
	s = _parse_integer_fixup_radix(s, &base);
	rv = _parse_integer(s, base, &_res);
	if (rv & KSTRTOX_OVERFLOW)
		return -ERANGE;
	if (rv == 0)
```

mykernel/lib/digit/kstrtox.c:98-102；Blob短12 9c2dce912b90；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/kstrtox.c#L98-L102)

## KT165-E016

[VERIFIED mykernel/lib/digit/kstrtox.c::_kstrtoull]
```c
		return -EINVAL;
	s += rv;
	if (*s == '\n')
		s++;
	if (*s)
```

mykernel/lib/digit/kstrtox.c:103-107；Blob短12 9c2dce912b90；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/kstrtox.c#L103-L107)

## KT165-E017

[VERIFIED mykernel/lib/digit/kstrtox.c::_kstrtoull]
```c
		return -EINVAL;
	*res = _res;
	return 0;
```

mykernel/lib/digit/kstrtox.c:108-110；Blob短12 9c2dce912b90；行尾 LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/kstrtox.c#L108-L110)

## KT165-E018

[VERIFIED mykernel/lib/digit/kstrtox.c::kstrtoull]
```c
kstrtoull(const char *s, unsigned int base, unsigned long long *res){
	if (s[0] == '+')
		s++;
	return _kstrtoull(s, base, res);
}
```

mykernel/lib/digit/kstrtox.c:129-133；Blob短12 9c2dce912b90；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/kstrtox.c#L129-L133)

## KT165-E019

[VERIFIED mykernel/lib/digit/kstrtox.c::kstrtoll]
```c
kstrtoll(const char *s, unsigned int base, long long *res) {
	unsigned long long tmp;
	int rv;
```

mykernel/lib/digit/kstrtox.c:152-154；Blob短12 9c2dce912b90；行尾 LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/kstrtox.c#L152-L154)

## KT165-E020

[VERIFIED mykernel/lib/digit/kstrtox.c::kstrtoll]
```c
	if (s[0] == '-') {
		rv = _kstrtoull(s + 1, base, &tmp);
		if (rv < 0)
			return rv;
```

mykernel/lib/digit/kstrtox.c:156-159；Blob短12 9c2dce912b90；行尾 LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/kstrtox.c#L156-L159)

## KT165-E021

[VERIFIED mykernel/lib/digit/kstrtox.c::kstrtoll]
```c
		if ((long long)-tmp > 0)
			return -ERANGE;
		*res = -tmp;
	} else {
```

mykernel/lib/digit/kstrtox.c:160-163；Blob短12 9c2dce912b90；行尾 LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/kstrtox.c#L160-L163)

## KT165-E022

[VERIFIED mykernel/lib/digit/kstrtox.c::kstrtoll]
```c
		rv = kstrtoull(s, base, &tmp);
		if (rv < 0)
			return rv;
		if ((long long)tmp < 0)
```

mykernel/lib/digit/kstrtox.c:164-167；Blob短12 9c2dce912b90；行尾 LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/kstrtox.c#L164-L167)

## KT165-E023

[VERIFIED mykernel/lib/digit/kstrtox.c::kstrtoll]
```c
			return -ERANGE;
		*res = tmp;
	}
	return 0;
```

mykernel/lib/digit/kstrtox.c:168-171；Blob短12 9c2dce912b90；行尾 LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/kstrtox.c#L168-L171)

## KT165-E024

[VERIFIED mykernel/lib/digit/kstrtox.c::kstrtou8]
```c
int kstrtou8(const char *s, unsigned int base, u8 *res)
{
	unsigned long long tmp;
	int rv;
```

mykernel/lib/digit/kstrtox.c:300-303；Blob短12 9c2dce912b90；行尾 LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/kstrtox.c#L300-L303)

## KT165-E025

[VERIFIED mykernel/lib/digit/kstrtox.c::kstrtou8]
```c
	rv = kstrtoull(s, base, &tmp);
	if (rv < 0)
		return rv;
	if (tmp != (u8)tmp)
		return -ERANGE;
```

mykernel/lib/digit/kstrtox.c:305-309；Blob短12 9c2dce912b90；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/kstrtox.c#L305-L309)

## KT165-E026

[VERIFIED mykernel/lib/digit/kstrtox.c::kstrtou8]
```c
	*res = tmp;
	return 0;
```

mykernel/lib/digit/kstrtox.c:310-311；Blob短12 9c2dce912b90；行尾 LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/kstrtox.c#L310-L311)

## KT165-E027

[VERIFIED mykernel/lib/digit/kstrtox.c::kstrtos8]
```c
int kstrtos8(const char *s, unsigned int base, s8 *res)
{
	long long tmp;
	int rv;
```

mykernel/lib/digit/kstrtox.c:316-319；Blob短12 9c2dce912b90；行尾 LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/kstrtox.c#L316-L319)

## KT165-E028

[VERIFIED mykernel/lib/digit/kstrtox.c::kstrtos8]
```c
	rv = kstrtoll(s, base, &tmp);
	if (rv < 0)
		return rv;
	if (tmp != (s8)tmp)
		return -ERANGE;
```

mykernel/lib/digit/kstrtox.c:321-325；Blob短12 9c2dce912b90；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/kstrtox.c#L321-L325)

## KT165-E029

[VERIFIED mykernel/lib/digit/kstrtox.c::kstrtos8]
```c
	*res = tmp;
	return 0;
```

mykernel/lib/digit/kstrtox.c:326-327；Blob短12 9c2dce912b90；行尾 LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/kstrtox.c#L326-L327)

## KT165-E030

[VERIFIED mykernel/include/linux/kernel/ctype.h::_tolower]
```c
	static inline char _tolower(const char c) {
		return c | 0x20;
	}
```

mykernel/include/linux/kernel/ctype.h:68-70；Blob短12 52d748164a42；行尾 LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/ctype.h#L68-L70)

## KT165-E031

[VERIFIED mykernel/include/linux/kernel/ctype.h::__ismask]
```c
	#define __ismask(x) (_ctype[(int)(unsigned char)(x)])
```

mykernel/include/linux/kernel/ctype.h:23-23；Blob短12 52d748164a42；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/ctype.h#L23)

## KT165-E032

[VERIFIED mykernel/include/linux/kernel/ctype.h::isxdigit]
```c
	#define isxdigit(c)	((__ismask(c)&(_D|_X)) != 0)
```

mykernel/include/linux/kernel/ctype.h:35-35；Blob短12 52d748164a42；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/ctype.h#L35)

## KT165-E033

[VERIFIED mykernel/include/linux/kernel/ctype.h::_D]
```c
	#define _D	0x04	/* digit */
```

mykernel/include/linux/kernel/ctype.h:14-14；Blob短12 52d748164a42；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/ctype.h#L14)

## KT165-E034

[VERIFIED mykernel/include/linux/kernel/ctype.h::_X]
```c
	#define _X	0x40	/* hex digit */
```

mykernel/include/linux/kernel/ctype.h:18-18；Blob短12 52d748164a42；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/ctype.h#L18)

## KT165-E035

[VERIFIED mykernel/lib/kstrtox.h::KSTRTOX_OVERFLOW]
```c
	#define KSTRTOX_OVERFLOW	(1U << 31)
```

mykernel/lib/kstrtox.h:5-5；Blob短12 f8810320d4b6；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/kstrtox.h#L5)

## KT165-E036

[VERIFIED mykernel/include/linux/kernel/limits.h::INT_MAX]
```c
	#define INT_MAX			((int)(~0U >> 1))
```

mykernel/include/linux/kernel/limits.h:30-30；Blob短12 6cf9b01e4068；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/limits.h#L30)

## KT165-E037

[VERIFIED mykernel/include/uapi/asm-generic/errno-base.h::EINVAL]
```c
	#define	EINVAL		22	/* Invalid argument */
```

mykernel/include/uapi/asm-generic/errno-base.h:28-28；Blob短12 8705e60aee51；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/errno-base.h#L28)

## KT165-E038

[VERIFIED mykernel/include/uapi/asm-generic/errno-base.h::ERANGE]
```c
	#define	ERANGE		34	/* Math result not representable */
```

mykernel/include/uapi/asm-generic/errno-base.h:40-40；Blob短12 8705e60aee51；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/errno-base.h#L40)

## KT165-E039

[VERIFIED mykernel/include/linux/compiler/compiler.h::unlikely]
```c
# define unlikely(x)	__builtin_expect(!!(x), 0)
```

mykernel/include/linux/compiler/compiler.h:77-77；Blob短12 776d8cf51de2；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/compiler/compiler.h#L77)

## KT165-E040

[VERIFIED mykernel/scripts/options_flags.cmake::CMAKE_C_FLAGS]
```cmake
set(CMAKE_C_FLAGS
	"${CMAKE_C_FLAGS} ${RELEASE_FLAG} \
	-m64 -mcmodel=kernel -fno-pie -fno-pic \
	-ffreestanding -nostartfiles \
	-nostdinc -nostdlib \
```

mykernel/scripts/options_flags.cmake:39-43；Blob短12 6019436417ad；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L39-L43)

## KT165-E041

[VERIFIED mykernel/scripts/options_flags.cmake::CMAKE_C_FLAGS]
```cmake
	-fdata-sections -ffunction-sections \
	-ggdb \
	-mabi=sysv \
	-mno-red-zone \
")
```

mykernel/scripts/options_flags.cmake:47-51；Blob短12 6019436417ad；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L47-L51)

## KT165-E042

[VERIFIED mykernel/scripts/options_flags.cmake::CMAKE_C_FLAGS]
```cmake
set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} ${UNUSED_MACRO} \
	-D__KERNEL__ \
	-D__x86_64__ \
	-DCONFIG_FLATMEM -DCONFIG_NR_CPUS=256 \
	-DCONFIG_64BIT -DCONFIG_PHYS_ADDR_T_64BIT \
```

mykernel/scripts/options_flags.cmake:58-62；Blob短12 6019436417ad；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L58-L62)

## KT165-E043

[VERIFIED mykernel/scripts/options_flags.cmake::CMAKE_C_FLAGS]
```cmake
	-DCONFIG_ZONE_DMA -DCONFIG_ZONE_DMA32 \
	-DCONFIG_SLUB \
	-DCONFIG_ARCH_HAS_SYSCALL_WRAPPER \
	-DCONFIG_BUG \
	-DGRUB2_BOOTUP_SUPPORT \
```

mykernel/scripts/options_flags.cmake:63-67；Blob短12 6019436417ad；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L63-L67)

## KT165-E044

[VERIFIED mykernel/scripts/options_flags.cmake::CMAKE_C_FLAGS]
```cmake
	-DCONFIG_HYPERVISOR_GUEST \
	-DCONFIG_KVM_GUEST \
")
```

mykernel/scripts/options_flags.cmake:68-70；Blob短12 6019436417ad；行尾 LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L68-L70)

## KT165-E045

[VERIFIED mykernel/lib/printf/vsprintf.c::vsscanf]
```c
		num++;
```

mykernel/lib/printf/vsprintf.c:3584-3584；Blob短12 7a3786ed49c0；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L3584)

## 普通读取索引（不计P6）

|路径|Blob短12|字节/LF/物理行|实读范围|
|---|---|---|---|
|[mykernel/lib/digit/kstrtox.c](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/kstrtox.c)|9c2dce912b90|11275/424/424|全文，活动八定义及普通排除|
|[mykernel/lib/kstrtox.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/kstrtox.h)|f8810320d4b6|415/12/12|全文|
|[mykernel/include/linux/kernel/ctype.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/ctype.h)|52d748164a42|1990/77/77|全文|
|[mykernel/lib/ctype.c](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/ctype.c)|cc61818186e2|1392/35/35|全文；全局表普通|
|[mykernel/include/linux/kernel/limits.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/limits.h)|6cf9b01e4068|1237/40/41|全文|
|[mykernel/include/linux/compiler/compiler.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/compiler/compiler.h)|776d8cf51de2|7840/248/248|1–80|
|[mykernel/include/linux/lib/kstrtox.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/lib/kstrtox.h)|ab2e76a8f634|7252/155/155|全文|
|[mykernel/include/linux/kernel/asm-generic/int-ll64.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/int-ll64.h)|101d49bbd30f|906/41/42|全文|
|[mykernel/include/linux/kernel/types.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/types.h)|ef531baa8317|6524/240/241|全文|
|[mykernel/include/linux/lib/errno.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/lib/errno.h)|e58cab61b391|1556/35/35|全文|
|[mykernel/include/uapi/asm-generic/errno.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/errno.h)|300dd57bc24b|5944/123/123|全文|
|[mykernel/include/uapi/asm-generic/int-ll64.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/int-ll64.h)|14802a5ae5f4|874/38/39|全文|
|[mykernel/include/uapi/linux/errno.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/linux/errno.h)|73481623d27e|36/1/1|全文|
|[mykernel/include/uapi/linux/types.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/linux/types.h)|a4b78ee2a072|1984/66/67|全文|
|[mykernel/include/uapi/asm-generic/errno-base.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/errno-base.h)|8705e60aee51|1665/42/42|全文|
|[mykernel/scripts/options_flags.cmake](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake)|6019436417ad|2658/84/85|全文|
|[mykernel/debug/panic.c](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/debug/panic.c)|2e9d5b195559|6472/213/214|time金丝雀L79及所在panic定义；本人164读账、本轮重取|
|[mykernel/lib/printf/vsprintf.c](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c)|7a3786ed49c0|92585/3612/3612|D00：本人164已读完整vsscanf，本轮实际补读L3574–3592|

K15–23实际包含；errno候选链 EL5→EU1→EG5→EB28/40，类型候选 TY6→UT5→I10→UI20–21，I14–15为u8/s8别名；TY71的size_t声明，均为源位置，与GIVEN分列，非真实预处理/类型宽度/ABI证明。KI12–13为活动声明，KI96–97的窄接口声明被注释；K299–328为活动定义，EXPORT非链接证明。T11–35的256表项普通定位，实际查表索引/行见facts。CO17–80候选，L41/I42/TY241/UI39/UT67/F85/P214 EOF NONE；EB42为LF。K175–297、331–424普通排除；div_u64未到。D00 V3584/K81/82独立后缀语句，旧值丢弃，正确局部副作用保留；51稳定选择器见facts。真实预处理、编译、Graphviz、项目运行均NOT_RUN。
