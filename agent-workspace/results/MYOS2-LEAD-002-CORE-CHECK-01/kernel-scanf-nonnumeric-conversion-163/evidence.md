# 163新正式证据

固定time@a039d9803ade，51新正式窗；每窗1–5物理行，真实函数体或单一宏定义/P4特例；全局_ctype表、条件编译、声明及EXPORT为普通定位。所有正式源重复读取、独算Blob、字节/行界/归属核合；不把旧P6计入本批。

## SN163-E001

[VERIFIED mykernel/lib/printf/vsprintf.c::vsscanf]
```c
	const char *str = buf;
	char *next;
	char digit;
	int num = 0;
	u8 qualifier;
```

mykernel/lib/printf/vsprintf.c:3324-3328；Blob短12 7a3786ed49c0；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L3324-L3328)

## SN163-E002

[VERIFIED mykernel/lib/printf/vsprintf.c::vsscanf]
```c
	unsigned int base;
	union {
		long long s;
		unsigned long long u;
	} val;
```

mykernel/lib/printf/vsprintf.c:3329-3333；Blob短12 7a3786ed49c0；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L3329-L3333)

## SN163-E003

[VERIFIED mykernel/lib/printf/vsprintf.c::vsscanf]
```c
	s16 field_width;
	bool is_sign;
```

mykernel/lib/printf/vsprintf.c:3334-3335；Blob短12 7a3786ed49c0；行尾 LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L3334-L3335)

## SN163-E004

[VERIFIED mykernel/lib/printf/vsprintf.c::vsscanf]
```c
	while (*fmt) {
```

mykernel/lib/printf/vsprintf.c:3337-3337；Blob短12 7a3786ed49c0；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L3337)

## SN163-E005

[VERIFIED mykernel/lib/printf/vsprintf.c::vsscanf]
```c
		if (isspace(*fmt)) {
			fmt = skip_spaces(++fmt);
			str = skip_spaces(str);
		}
```

mykernel/lib/printf/vsprintf.c:3342-3345；Blob短12 7a3786ed49c0；行尾 LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L3342-L3345)

## SN163-E006

[VERIFIED mykernel/lib/printf/vsprintf.c::vsscanf]
```c
		if (*fmt != '%' && *fmt) {
			if (*fmt++ != *str++)
				break;
			continue;
		}
```

mykernel/lib/printf/vsprintf.c:3348-3352；Blob短12 7a3786ed49c0；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L3348-L3352)

## SN163-E007

[VERIFIED mykernel/lib/printf/vsprintf.c::vsscanf]
```c
		if (!*fmt)
			break;
		++fmt;
```

mykernel/lib/printf/vsprintf.c:3354-3356；Blob短12 7a3786ed49c0；行尾 LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L3354-L3356)

## SN163-E008

[VERIFIED mykernel/lib/printf/vsprintf.c::vsscanf]
```c
		if (*fmt == '*') {
			if (!*str)
				break;
			while (!isspace(*fmt) && *fmt != '%' && *fmt) {
```

mykernel/lib/printf/vsprintf.c:3361-3364；Blob短12 7a3786ed49c0；行尾 LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L3361-L3364)

## SN163-E009

[VERIFIED mykernel/lib/printf/vsprintf.c::vsscanf]
```c
				if (*fmt == '[')
					return num;
				fmt++;
			}
```

mykernel/lib/printf/vsprintf.c:3366-3369；Blob短12 7a3786ed49c0；行尾 LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L3366-L3369)

## SN163-E010

[VERIFIED mykernel/lib/printf/vsprintf.c::vsscanf]
```c
			while (!isspace(*str) && *str)
				str++;
			continue;
		}
```

mykernel/lib/printf/vsprintf.c:3370-3373；Blob短12 7a3786ed49c0；行尾 LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L3370-L3373)

## SN163-E011

[VERIFIED mykernel/lib/printf/vsprintf.c::vsscanf]
```c
		field_width = -1;
		if (isdigit(*fmt)) {
			field_width = skip_atoi(&fmt);
			if (field_width <= 0)
				break;
```

mykernel/lib/printf/vsprintf.c:3376-3380；Blob短12 7a3786ed49c0；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L3376-L3380)

## SN163-E012

[VERIFIED mykernel/lib/printf/vsprintf.c::vsscanf]
```c
		qualifier = -1;
		if (*fmt == 'h' || _tolower(*fmt) == 'l' ||
		    *fmt == 'z') {
```

mykernel/lib/printf/vsprintf.c:3384-3386；Blob短12 7a3786ed49c0；行尾 LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L3384-L3386)

## SN163-E013

[VERIFIED mykernel/lib/printf/vsprintf.c::vsscanf]
```c
		if (!*fmt)
			break;

		if (*fmt == 'n') {
```

mykernel/lib/printf/vsprintf.c:3399-3402；Blob短12 7a3786ed49c0；行尾 LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L3399-L3402)

## SN163-E014

[VERIFIED mykernel/lib/printf/vsprintf.c::vsscanf]
```c
			*va_arg(args, int *) = str - buf;
			++fmt;
			continue;
		}
```

mykernel/lib/printf/vsprintf.c:3404-3407；Blob短12 7a3786ed49c0；行尾 LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L3404-L3407)

## SN163-E015

[VERIFIED mykernel/lib/printf/vsprintf.c::vsscanf]
```c
		if (!*str)
			break;

		base = 10;
		is_sign = false;
```

mykernel/lib/printf/vsprintf.c:3409-3413；Blob短12 7a3786ed49c0；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L3409-L3413)

## SN163-E016

[VERIFIED mykernel/lib/printf/vsprintf.c::vsscanf]
```c
		switch (*fmt++) {
```

mykernel/lib/printf/vsprintf.c:3415-3415；Blob短12 7a3786ed49c0；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L3415)

## SN163-E017

[VERIFIED mykernel/lib/printf/vsprintf.c::vsscanf]
```c
			char *s = (char *)va_arg(args, char*);
			if (field_width == -1)
				field_width = 1;
			do {
				*s++ = *str++;
```

mykernel/lib/printf/vsprintf.c:3418-3422；Blob短12 7a3786ed49c0；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L3418-L3422)

## SN163-E018

[VERIFIED mykernel/lib/printf/vsprintf.c::vsscanf]
```c
			} while (--field_width > 0 && *str);
			num++;
		}
		continue;
```

mykernel/lib/printf/vsprintf.c:3423-3426；Blob短12 7a3786ed49c0；行尾 LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L3423-L3426)

## SN163-E019

[VERIFIED mykernel/lib/printf/vsprintf.c::vsscanf]
```c
			char *s = (char *)va_arg(args, char *);
			if (field_width == -1)
				field_width = SHRT_MAX;
```

mykernel/lib/printf/vsprintf.c:3429-3431；Blob短12 7a3786ed49c0；行尾 LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L3429-L3431)

## SN163-E020

[VERIFIED mykernel/lib/printf/vsprintf.c::vsscanf]
```c
			str = skip_spaces(str);
```

mykernel/lib/printf/vsprintf.c:3433-3433；Blob短12 7a3786ed49c0；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L3433)

## SN163-E021

[VERIFIED mykernel/lib/printf/vsprintf.c::vsscanf]
```c
			while (*str && !isspace(*str) && field_width--)
				*s++ = *str++;
			*s = '\0';
			num++;
		}
```

mykernel/lib/printf/vsprintf.c:3436-3440；Blob短12 7a3786ed49c0；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L3436-L3440)

## SN163-E022

[VERIFIED mykernel/lib/printf/vsprintf.c::vsscanf]
```c
		continue;
```

mykernel/lib/printf/vsprintf.c:3441-3441；Blob短12 7a3786ed49c0；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L3441)

## SN163-E023

[VERIFIED mykernel/lib/printf/vsprintf.c::vsscanf]
```c
			char *s = (char *)va_arg(args, char *);
			DECLARE_BITMAP(set, 256) = {0};
			unsigned int len = 0;
			bool negate = (*fmt == '^');
```

mykernel/lib/printf/vsprintf.c:3459-3462；Blob短12 7a3786ed49c0；行尾 LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L3459-L3462)

## SN163-E024

[VERIFIED mykernel/lib/printf/vsprintf.c::vsscanf]
```c
			if (field_width == -1)
				return num;
```

mykernel/lib/printf/vsprintf.c:3465-3466；Blob短12 7a3786ed49c0；行尾 LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L3465-L3466)

## SN163-E025

[VERIFIED mykernel/lib/printf/vsprintf.c::vsscanf]
```c
			if (negate)
				++fmt;
```

mykernel/lib/printf/vsprintf.c:3468-3469；Blob短12 7a3786ed49c0；行尾 LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L3468-L3469)

## SN163-E026

[VERIFIED mykernel/lib/printf/vsprintf.c::vsscanf]
```c
			for ( ; *fmt && *fmt != ']'; ++fmt, ++len)
				__set_bit((u8)*fmt, set);
```

mykernel/lib/printf/vsprintf.c:3471-3472；Blob短12 7a3786ed49c0；行尾 LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L3471-L3472)

## SN163-E027

[VERIFIED mykernel/lib/printf/vsprintf.c::vsscanf]
```c
			if (!*fmt || !len)
				return num;
			++fmt;
```

mykernel/lib/printf/vsprintf.c:3475-3477；Blob短12 7a3786ed49c0；行尾 LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L3475-L3477)

## SN163-E028

[VERIFIED mykernel/lib/printf/vsprintf.c::vsscanf]
```c
			if (negate) {
				bitmap_complement(set, set, 256);
```

mykernel/lib/printf/vsprintf.c:3479-3480；Blob短12 7a3786ed49c0；行尾 LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L3479-L3480)

## SN163-E029

[VERIFIED mykernel/lib/printf/vsprintf.c::vsscanf]
```c
				__clear_bit(0, set);
			}
```

mykernel/lib/printf/vsprintf.c:3482-3483；Blob短12 7a3786ed49c0；行尾 LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L3482-L3483)

## SN163-E030

[VERIFIED mykernel/lib/printf/vsprintf.c::vsscanf]
```c
			if (!test_bit((u8)*str, set))
				return num;

			while (test_bit((u8)*str, set) && field_width--)
```

mykernel/lib/printf/vsprintf.c:3486-3489；Blob短12 7a3786ed49c0；行尾 LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L3486-L3489)

## SN163-E031

[VERIFIED mykernel/lib/printf/vsprintf.c::vsscanf]
```c
				*s++ = *str++;
			*s = '\0';
			++num;
		}
		continue;
```

mykernel/lib/printf/vsprintf.c:3490-3494；Blob短12 7a3786ed49c0；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L3490-L3494)

## SN163-E032

[VERIFIED mykernel/lib/printf/vsprintf.c::vsscanf]
```c
	return num;
```

mykernel/lib/printf/vsprintf.c:3591-3591；Blob短12 7a3786ed49c0；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L3591)

## SN163-E033

[VERIFIED mykernel/lib/printf/vsprintf.c::skip_atoi]
```c
	int i = 0;

	do {
		i = i*10 + *((*s)++) - '0';
	} while (isdigit(**s));
```

mykernel/lib/printf/vsprintf.c:152-156；Blob短12 7a3786ed49c0；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L152-L156)

## SN163-E034

[VERIFIED mykernel/lib/printf/vsprintf.c::skip_atoi]
```c
	return i;
```

mykernel/lib/printf/vsprintf.c:158-158；Blob短12 7a3786ed49c0；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L158)

## SN163-E035

[VERIFIED mykernel/lib/printf/vsprintf.c::sscanf]
```c
	va_start(args, fmt);
	i = vsscanf(buf, fmt, args);
	va_end(args);

	return i;
```

mykernel/lib/printf/vsprintf.c:3606-3610；Blob短12 7a3786ed49c0；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L3606-L3610)

## SN163-E036

[VERIFIED mykernel/lib/string/string_helpers.c::skip_spaces]
```c
	while (isspace(*str))
		++str;
	return (char *)str;
```

mykernel/lib/string/string_helpers.c:853-855；Blob短12 413b94ed6939；行尾 LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/string/string_helpers.c#L853-L855)

## SN163-E037

[VERIFIED mykernel/include/linux/kernel/ctype.h::_S]
```c
	#define _S	0x20	/* white space (space/lf/tab) */
```

mykernel/include/linux/kernel/ctype.h:17-17；Blob短12 52d748164a42；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/ctype.h#L17)

## SN163-E038

[VERIFIED mykernel/include/linux/kernel/ctype.h::__ismask]
```c
	#define __ismask(x) (_ctype[(int)(unsigned char)(x)])
```

mykernel/include/linux/kernel/ctype.h:23-23；Blob短12 52d748164a42；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/ctype.h#L23)

## SN163-E039

[VERIFIED mykernel/include/linux/kernel/ctype.h::isspace]
```c
	#define isspace(c)	((__ismask(c)&(_S)) != 0)
```

mykernel/include/linux/kernel/ctype.h:33-33；Blob短12 52d748164a42；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/ctype.h#L33)

## SN163-E040

[VERIFIED mykernel/include/linux/kernel/ctype.h::isdigit]
```c
			return '0' <= c && c <= '9';
```

mykernel/include/linux/kernel/ctype.h:45-45；Blob短12 52d748164a42；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/ctype.h#L45)

## SN163-E041

[VERIFIED mykernel/include/linux/kernel/ctype.h::_tolower]
```c
		return c | 0x20;
```

mykernel/include/linux/kernel/ctype.h:69-69；Blob短12 52d748164a42；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/ctype.h#L69)

## SN163-E042

[VERIFIED mykernel/include/linux/kernel/limits.h::USHRT_MAX]
```c
	#define USHRT_MAX		((unsigned short)~0U)
```

mykernel/include/linux/kernel/limits.h:27-27；Blob短12 6cf9b01e4068；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/limits.h#L27)

## SN163-E043

[VERIFIED mykernel/include/linux/kernel/limits.h::SHRT_MAX]
```c
	#define SHRT_MAX		((short)(USHRT_MAX >> 1))
```

mykernel/include/linux/kernel/limits.h:28-28；Blob短12 6cf9b01e4068；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/limits.h#L28)

## SN163-E044

[VERIFIED mykernel/include/linux/lib/stdarg.h::va_arg]
```c
	#define va_arg(v, T)	__builtin_va_arg(v, T)
```

mykernel/include/linux/lib/stdarg.h:8-8；Blob短12 9a5ad455ce16；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/lib/stdarg.h#L8)

## SN163-E045

[VERIFIED mykernel/include/linux/kernel/types.h::DECLARE_BITMAP]
```c
	#	define DECLARE_BITMAP(name,bits) \
					unsigned long name[BITS_TO_LONGS(bits)]
```

mykernel/include/linux/kernel/types.h:26-27；Blob短12 ef531baa8317；行尾 LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/types.h#L26-L27)

## SN163-E046

[VERIFIED mykernel/include/linux/kernel/bitops.h::BITS_PER_TYPE]
```c
	#define BITS_PER_TYPE(type)	(sizeof(type) * BITS_PER_BYTE)
```

mykernel/include/linux/kernel/bitops.h:15-15；Blob短12 4b867c99cee0；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/bitops.h#L15)

## SN163-E047

[VERIFIED mykernel/include/linux/kernel/bitops.h::BITS_TO_LONGS]
```c
	#define BITS_TO_LONGS(nr)	__KERNEL_DIV_ROUND_UP(nr, BITS_PER_TYPE(long))
```

mykernel/include/linux/kernel/bitops.h:16-16；Blob短12 4b867c99cee0；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/bitops.h#L16)

## SN163-E048

[VERIFIED mykernel/scripts/options_flags.cmake::CMAKE_C_FLAGS]
```cmake
set(CMAKE_C_FLAGS
	"${CMAKE_C_FLAGS} ${RELEASE_FLAG} \
	-m64 -mcmodel=kernel -fno-pie -fno-pic \
	-ffreestanding -nostartfiles \
	-nostdinc -nostdlib \
```

mykernel/scripts/options_flags.cmake:39-43；Blob短12 6019436417ad；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L39-L43)

## SN163-E049

[VERIFIED mykernel/scripts/options_flags.cmake::CMAKE_C_FLAGS]
```cmake
set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} ${UNUSED_MACRO} \
	-D__KERNEL__ \
	-D__x86_64__ \
	-DCONFIG_FLATMEM -DCONFIG_NR_CPUS=256 \
	-DCONFIG_64BIT -DCONFIG_PHYS_ADDR_T_64BIT \
```

mykernel/scripts/options_flags.cmake:58-62；Blob短12 6019436417ad；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L58-L62)

## SN163-E050

[VERIFIED mykernel/scripts/options_flags.cmake::CMAKE_C_FLAGS]
```cmake
	-DCONFIG_ZONE_DMA -DCONFIG_ZONE_DMA32 \
	-DCONFIG_SLUB \
	-DCONFIG_ARCH_HAS_SYSCALL_WRAPPER \
	-DCONFIG_BUG \
	-DGRUB2_BOOTUP_SUPPORT \
```

mykernel/scripts/options_flags.cmake:63-67；Blob短12 6019436417ad；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L63-L67)

## SN163-E051

[VERIFIED mykernel/scripts/options_flags.cmake::CMAKE_C_FLAGS]
```cmake
	-DCONFIG_HYPERVISOR_GUEST \
	-DCONFIG_KVM_GUEST \
")
```

mykernel/scripts/options_flags.cmake:68-70；Blob短12 6019436417ad；行尾 LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L68-L70)

## 普通读取索引

| 路径 | Blob短12 | 字节/LF/物理行 | 实读范围 |
|---|---|---:|---|
| [mykernel/lib/printf/vsprintf.c](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c) | 7a3786ed49c0 | 92585/3612/3612 | 1–47,150–159,3322–3592,3601–3611 |
| [mykernel/lib/string/string_helpers.c](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/string/string_helpers.c) | 413b94ed6939 | 27216/1030/1030 | 1–20,851–857 |
| [mykernel/include/linux/kernel/ctype.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/ctype.h) | 52d748164a42 | 1990/77/77 | 全文 |
| [mykernel/lib/ctype.c](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/ctype.c) | cc61818186e2 | 1392/35/35 | 全文；全局表普通 |
| [mykernel/include/linux/kernel/limits.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/limits.h) | 6cf9b01e4068 | 1237/40/41 | 全文 |
| [mykernel/include/linux/lib/stdarg.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/lib/stdarg.h) | 9a5ad455ce16 | 319/11/11 | 全文 |
| [mykernel/include/linux/kernel/types.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/types.h) | ef531baa8317 | 6524/240/241 | 1–32,71,76,111,114,120 |
| [mykernel/include/linux/kernel/bitops.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/bitops.h) | 4b867c99cee0 | 8259/314/314 | 1–23 |
| [mykernel/include/linux/lib/bitmap.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/lib/bitmap.h) | 1a6df8f6c9e4 | 24516/604/604 | 1–35,144–145,352–359 |
| [mykernel/lib/bitmap.c](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/bitmap.c) | c702f5858fa5 | 51447/1550/1550 | 1–22,83–89 |
| [mykernel/arch/x86_64/insns/bitops_arch.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/insns/bitops_arch.h) | 87ae81db82d1 | 12416/492/492 | 1–36,50–65,104–112,277–286,313–322,468–489 |
| [mykernel/arch/x86_64/insns/bitops_arch.c](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/insns/bitops_arch.c) | 612d721977ef | 59/1/2 | 全文 |
| [mykernel/scripts/options_flags.cmake](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake) | 6019436417ad | 2658/84/85 | 全文 |
| [mykernel/debug/panic.c](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/debug/panic.c) | 2e9d5b195559 | 6472/213/214 | 全文 |

[_ctype表L11–35](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/ctype.c#L11-L35)仅普通定位；根据原表解析全部256项，独立记每次查表index/value/mask/实际表行。bitmap.h L352–359和bitmap.c L83–88为依赖定位，EXPORT L89不属函数；位图结果按数学GIVEN。补充依赖：[bitsperlong.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/bitsperlong.h) 56f71a53ad49含BITS_PER_LONG=64及small_const_nbits（256>64条件不满足）；[bits.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/bits.h) cd48aca4a178 L13；[uapi const.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/linux/const.h#L33) d8bcaf7e3151；[bitops_const_arch.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/insns/bitops_const_arch.h) 0d23d307ee35；uapi/linux/kernel.h 7f15a2e29baf、kernel/const.h 814d13b85528、kernel/kernel.h 427f61c87a95、align.h ddd63ec4b93f、lib/string.h b99203323327、compiler.h 776d8cf51de2、compiler_types.h 77c23bdeda76均只读定位。真实DEBUG/编译器/链接/ASM未证。limits L41、types L241、bitops_arch.c L2 EOF NONE为普通定位。双time金丝雀options L41/panic L79命中，直接master e8e60cd19540不命中；公约原句实核。
