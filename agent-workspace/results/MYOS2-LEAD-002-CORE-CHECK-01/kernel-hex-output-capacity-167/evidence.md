# 167 固定源码正式证据

逐个短窗为同一定义内1–5原物理行；全局表、typedef和普通定位另账。末行无LF标NONE。

## HO167-E001

[VERIFIED mykernel/include/linux/kernel/hex.h::hex_byte_pack]
```c
*hex_byte_pack(char *buf, u8 byte) {
	*buf++ = hex_asc_hi(byte);
	*buf++ = hex_asc_lo(byte);
	return buf;
}
```

mykernel/include/linux/kernel/hex.h:12-16；Blob短12 595df1c69486；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/hex.h#L12-L16)

## HO167-E002

[VERIFIED mykernel/include/linux/kernel/hex.h::hex_byte_pack_upper]
```c
*hex_byte_pack_upper(char *buf, u8 byte) {
	*buf++ = hex_asc_upper_hi(byte);
	*buf++ = hex_asc_upper_lo(byte);
	return buf;
}
```

mykernel/include/linux/kernel/hex.h:23-27；Blob短12 595df1c69486；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/hex.h#L23-L27)

## HO167-E003

[VERIFIED mykernel/include/linux/kernel/hex.h::hex_asc_lo]
```c
#define hex_asc_lo(x)	hex_asc[((x) & 0x0f)]
```

mykernel/include/linux/kernel/hex.h:8-8；Blob短12 595df1c69486；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/hex.h#L8)

## HO167-E004

[VERIFIED mykernel/include/linux/kernel/hex.h::hex_asc_hi]
```c
#define hex_asc_hi(x)	hex_asc[((x) & 0xf0) >> 4]
```

mykernel/include/linux/kernel/hex.h:9-9；Blob短12 595df1c69486；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/hex.h#L9)

## HO167-E005

[VERIFIED mykernel/include/linux/kernel/hex.h::hex_asc_upper_lo]
```c
#define hex_asc_upper_lo(x)	hex_asc_upper[((x) & 0x0f)]
```

mykernel/include/linux/kernel/hex.h:19-19；Blob短12 595df1c69486；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/hex.h#L19)

## HO167-E006

[VERIFIED mykernel/include/linux/kernel/hex.h::hex_asc_upper_hi]
```c
#define hex_asc_upper_hi(x)	hex_asc_upper[((x) & 0xf0) >> 4]
```

mykernel/include/linux/kernel/hex.h:20-20；Blob短12 595df1c69486；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/hex.h#L20)

## HO167-E007

[VERIFIED mykernel/lib/digit/hexdump.c::bin2hex]
```c
char
*bin2hex(char *dst, const void *src, size_t count) {
	const unsigned char *_src = src;

```

mykernel/lib/digit/hexdump.c:90-93；Blob短12 44e5a2adf92a；行尾 LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/hexdump.c#L90-L93)

## HO167-E008

[VERIFIED mykernel/lib/digit/hexdump.c::bin2hex]
```c
	while (count--)
		dst = hex_byte_pack(dst, *_src++);
	return dst;
}
```

mykernel/lib/digit/hexdump.c:94-97；Blob短12 44e5a2adf92a；行尾 LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/hexdump.c#L94-L97)

## HO167-E009

[VERIFIED mykernel/lib/digit/hexdump.c::hex_dump_to_buffer]
```c
int
hex_dump_to_buffer(const void *buf, size_t len, int rowsize,
		int groupsize, char *linebuf, size_t linebuflen, bool ascii) {
	const u8 *ptr = buf;
	int ngroups;
```

mykernel/lib/digit/hexdump.c:130-134；Blob短12 44e5a2adf92a；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/hexdump.c#L130-L134)

## HO167-E010

[VERIFIED mykernel/lib/digit/hexdump.c::hex_dump_to_buffer]
```c
	u8 ch;
	int j, lx = 0;
	int ascii_column;
	int ret;
```

mykernel/lib/digit/hexdump.c:135-138；Blob短12 44e5a2adf92a；行尾 LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/hexdump.c#L135-L138)

## HO167-E011

[VERIFIED mykernel/lib/digit/hexdump.c::hex_dump_to_buffer]
```c
	if (rowsize != 16 && rowsize != 32)
		rowsize = 16;

	if (len > rowsize)		/* limit to one line at a time */
		len = rowsize;
```

mykernel/lib/digit/hexdump.c:140-144；Blob短12 44e5a2adf92a；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/hexdump.c#L140-L144)

## HO167-E012

[VERIFIED mykernel/lib/digit/hexdump.c::hex_dump_to_buffer]
```c
	if (!is_power_of_2(groupsize) || groupsize > 8)
		groupsize = 1;
	if ((len % groupsize) != 0)	/* no mixed size output */
		groupsize = 1;
```

mykernel/lib/digit/hexdump.c:145-148；Blob短12 44e5a2adf92a；行尾 LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/hexdump.c#L145-L148)

## HO167-E013

[VERIFIED mykernel/lib/digit/hexdump.c::hex_dump_to_buffer]
```c
	ngroups = len / groupsize;
	ascii_column = rowsize * 2 + rowsize / groupsize + 1;

	if (!linebuflen)
		goto overflow1;
```

mykernel/lib/digit/hexdump.c:150-154；Blob短12 44e5a2adf92a；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/hexdump.c#L150-L154)

## HO167-E014

[VERIFIED mykernel/lib/digit/hexdump.c::hex_dump_to_buffer]
```c
	if (!len)
		goto nil;

	if (groupsize == 8) {
```

mykernel/lib/digit/hexdump.c:156-159；Blob短12 44e5a2adf92a；行尾 LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/hexdump.c#L156-L159)

## HO167-E015

[VERIFIED mykernel/lib/digit/hexdump.c::hex_dump_to_buffer]
```c
	} else if (groupsize == 4) {
```

mykernel/lib/digit/hexdump.c:170-170；Blob短12 44e5a2adf92a；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/hexdump.c#L170)

## HO167-E016

[VERIFIED mykernel/lib/digit/hexdump.c::hex_dump_to_buffer]
```c
	} else if (groupsize == 2) {
```

mykernel/lib/digit/hexdump.c:181-181；Blob短12 44e5a2adf92a；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/hexdump.c#L181)

## HO167-E017

[VERIFIED mykernel/lib/digit/hexdump.c::hex_dump_to_buffer]
```c
		for (j = 0; j < len; j++) {
			if (linebuflen < lx + 2)
				goto overflow2;
			ch = ptr[j];
			linebuf[lx++] = hex_asc_hi(ch);
```

mykernel/lib/digit/hexdump.c:193-197；Blob短12 44e5a2adf92a；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/hexdump.c#L193-L197)

## HO167-E018

[VERIFIED mykernel/lib/digit/hexdump.c::hex_dump_to_buffer]
```c
			if (linebuflen < lx + 2)
				goto overflow2;
			linebuf[lx++] = hex_asc_lo(ch);
```

mykernel/lib/digit/hexdump.c:198-200；Blob短12 44e5a2adf92a；行尾 LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/hexdump.c#L198-L200)

## HO167-E019

[VERIFIED mykernel/lib/digit/hexdump.c::hex_dump_to_buffer]
```c
			if (linebuflen < lx + 2)
				goto overflow2;
			linebuf[lx++] = ' ';
		}
```

mykernel/lib/digit/hexdump.c:201-204；Blob短12 44e5a2adf92a；行尾 LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/hexdump.c#L201-L204)

## HO167-E020

[VERIFIED mykernel/lib/digit/hexdump.c::hex_dump_to_buffer]
```c
		if (j)
			lx--;
	}
	if (!ascii)
		goto nil;
```

mykernel/lib/digit/hexdump.c:205-209；Blob短12 44e5a2adf92a；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/hexdump.c#L205-L209)

## HO167-E021

[VERIFIED mykernel/lib/digit/hexdump.c::hex_dump_to_buffer]
```c
	while (lx < ascii_column) {
		if (linebuflen < lx + 2)
			goto overflow2;
		linebuf[lx++] = ' ';
	}
```

mykernel/lib/digit/hexdump.c:211-215；Blob短12 44e5a2adf92a；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/hexdump.c#L211-L215)

## HO167-E022

[VERIFIED mykernel/lib/digit/hexdump.c::hex_dump_to_buffer]
```c
	for (j = 0; j < len; j++) {
		if (linebuflen < lx + 2)
			goto overflow2;
		ch = ptr[j];
		linebuf[lx++] = (isascii(ch) && isprint(ch)) ? ch : '.';
```

mykernel/lib/digit/hexdump.c:216-220；Blob短12 44e5a2adf92a；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/hexdump.c#L216-L220)

## HO167-E023

[VERIFIED mykernel/lib/digit/hexdump.c::hex_dump_to_buffer]
```c
nil:
	linebuf[lx] = '\0';
	return lx;
```

mykernel/lib/digit/hexdump.c:222-224；Blob短12 44e5a2adf92a；行尾 LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/hexdump.c#L222-L224)

## HO167-E024

[VERIFIED mykernel/lib/digit/hexdump.c::hex_dump_to_buffer]
```c
overflow2:
	linebuf[lx++] = '\0';
overflow1:
	return ascii ? ascii_column + len : (groupsize * 2 + 1) * ngroups - 1;
}
```

mykernel/lib/digit/hexdump.c:225-229；Blob短12 44e5a2adf92a；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/hexdump.c#L225-L229)

## HO167-E025

[VERIFIED mykernel/include/linux/kernel/log2.h::is_power_of_2]
```c
	static inline __attribute__((const)) bool
	is_power_of_2(ulong n) {
		return (n != 0 && ((n & (n - 1)) == 0));
	}
```

mykernel/include/linux/kernel/log2.h:38-41；Blob短12 2a356cdf8877；行尾 LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/log2.h#L38-L41)

## HO167-E026

[VERIFIED mykernel/include/linux/kernel/ctype.h::__ismask]
```c
	#define __ismask(x) (_ctype[(int)(unsigned char)(x)])
```

mykernel/include/linux/kernel/ctype.h:23-23；Blob短12 52d748164a42；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/ctype.h#L23)

## HO167-E027

[VERIFIED mykernel/include/linux/kernel/ctype.h::isprint]
```c
	#define isprint(c)	((__ismask(c)&(_P|_U|_L|_D|_SP)) != 0)
```

mykernel/include/linux/kernel/ctype.h:30-30；Blob短12 52d748164a42；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/ctype.h#L30)

## HO167-E028

[VERIFIED mykernel/include/linux/kernel/ctype.h::isascii]
```c
	#define isascii(c) (((unsigned char)(c))<=0x7f)
```

mykernel/include/linux/kernel/ctype.h:37-37；Blob短12 52d748164a42；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/ctype.h#L37)

## HO167-E029

[VERIFIED mykernel/include/linux/kernel/ctype.h::_U]
```c
	#define _U	0x01	/* upper */
```

mykernel/include/linux/kernel/ctype.h:12-12；Blob短12 52d748164a42；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/ctype.h#L12)

## HO167-E030

[VERIFIED mykernel/include/linux/kernel/ctype.h::_L]
```c
	#define _L	0x02	/* lower */
```

mykernel/include/linux/kernel/ctype.h:13-13；Blob短12 52d748164a42；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/ctype.h#L13)

## HO167-E031

[VERIFIED mykernel/include/linux/kernel/ctype.h::_D]
```c
	#define _D	0x04	/* digit */
```

mykernel/include/linux/kernel/ctype.h:14-14；Blob短12 52d748164a42；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/ctype.h#L14)

## HO167-E032

[VERIFIED mykernel/include/linux/kernel/ctype.h::_C]
```c
	#define _C	0x08	/* cntrl */
```

mykernel/include/linux/kernel/ctype.h:15-15；Blob短12 52d748164a42；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/ctype.h#L15)

## HO167-E033

[VERIFIED mykernel/include/linux/kernel/ctype.h::_P]
```c
	#define _P	0x10	/* punct */
```

mykernel/include/linux/kernel/ctype.h:16-16；Blob短12 52d748164a42；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/ctype.h#L16)

## HO167-E034

[VERIFIED mykernel/include/linux/kernel/ctype.h::_S]
```c
	#define _S	0x20	/* white space (space/lf/tab) */
```

mykernel/include/linux/kernel/ctype.h:17-17；Blob短12 52d748164a42；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/ctype.h#L17)

## HO167-E035

[VERIFIED mykernel/include/linux/kernel/ctype.h::_X]
```c
	#define _X	0x40	/* hex digit */
```

mykernel/include/linux/kernel/ctype.h:18-18；Blob短12 52d748164a42；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/ctype.h#L18)

## HO167-E036

[VERIFIED mykernel/include/linux/kernel/ctype.h::_SP]
```c
	#define _SP	0x80	/* hard space (0x20) */
```

mykernel/include/linux/kernel/ctype.h:19-19；Blob短12 52d748164a42；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/ctype.h#L19)

## HO167-E037

[VERIFIED mykernel/scripts/options_flags.cmake::CMAKE_C_FLAGS]
```cmake
set(CMAKE_C_FLAGS
	"${CMAKE_C_FLAGS} ${RELEASE_FLAG} \
	-m64 -mcmodel=kernel -fno-pie -fno-pic \
	-ffreestanding -nostartfiles \
	-nostdinc -nostdlib \
```

mykernel/scripts/options_flags.cmake:39-43；Blob短12 6019436417ad；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L39-L43)

## HO167-E038

[VERIFIED mykernel/scripts/options_flags.cmake::CMAKE_C_FLAGS]
```cmake
	-fdata-sections -ffunction-sections \
	-ggdb \
	-mabi=sysv \
	-mno-red-zone \
")
```

mykernel/scripts/options_flags.cmake:47-51；Blob短12 6019436417ad；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L47-L51)

## HO167-E039

[VERIFIED mykernel/scripts/options_flags.cmake::CMAKE_C_FLAGS]
```cmake
set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} ${UNUSED_MACRO} \
	-D__KERNEL__ \
	-D__x86_64__ \
	-DCONFIG_FLATMEM -DCONFIG_NR_CPUS=256 \
	-DCONFIG_64BIT -DCONFIG_PHYS_ADDR_T_64BIT \
```

mykernel/scripts/options_flags.cmake:58-62；Blob短12 6019436417ad；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L58-L62)

## HO167-E040

[VERIFIED mykernel/scripts/options_flags.cmake::CMAKE_C_FLAGS]
```cmake
	-DCONFIG_ZONE_DMA -DCONFIG_ZONE_DMA32 \
	-DCONFIG_SLUB \
	-DCONFIG_ARCH_HAS_SYSCALL_WRAPPER \
	-DCONFIG_BUG \
	-DGRUB2_BOOTUP_SUPPORT \
```

mykernel/scripts/options_flags.cmake:63-67；Blob短12 6019436417ad；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L63-L67)

## HO167-E041

[VERIFIED mykernel/scripts/options_flags.cmake::CMAKE_C_FLAGS]
```cmake
	-DCONFIG_HYPERVISOR_GUEST \
	-DCONFIG_KVM_GUEST \
")
```

mykernel/scripts/options_flags.cmake:68-70；Blob短12 6019436417ad；行尾 LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L68-L70)

## HO167-E042

[VERIFIED mykernel/scripts/options_flags.cmake::INCLUDE_DIRS]
```cmake
set(INCLUDE_DIRS
	${PROJECT_SOURCE_DIR}
	${PROJECT_SOURCE_DIR}/include
	${PROJECT_SOURCE_DIR}/include/linux/kernel
	${PROJECT_SOURCE_DIR}/arch/${ARCH}
```

mykernel/scripts/options_flags.cmake:78-82；Blob短12 6019436417ad；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L78-L82)

## HO167-E043

[VERIFIED mykernel/scripts/options_flags.cmake::INCLUDE_DIRS]
```cmake
	${PROJECT_SOURCE_DIR}/arch/${ARCH}/include
	${PROJECT_SOURCE_DIR}/arch/${ARCH}/include/uapi
)
```

mykernel/scripts/options_flags.cmake:83-85；Blob短12 6019436417ad；行尾 LF,LF,NONE。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L83-L85)

## HO167-E044

[VERIFIED mykernel/scripts/options_flags.cmake::RELEASE_FLAG]
```cmake
	set(RELEASE_FLAG "-DDEBUG")
```

mykernel/scripts/options_flags.cmake:17-17；Blob短12 6019436417ad；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L17)

## HO167-E045

[VERIFIED mykernel/scripts/options_flags.cmake::RELEASE_FLAG]
```cmake
	set(RELEASE_FLAG "-DRELEASE")
```

mykernel/scripts/options_flags.cmake:21-21；Blob短12 6019436417ad；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L21)

## HO167-E046

[VERIFIED mykernel/debug/panic.c::panic]
```c
	this_cpu = smp_processor_id();
```

mykernel/debug/panic.c:79-79；Blob短12 2e9d5b195559；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/debug/panic.c#L79)

## 普通读取索引（不计P6）

|ID|路径|Blob短12|字节/LF/物理行/EOF|范围|
|---|---|---|---|---|
|CT|[mykernel/include/linux/kernel/ctype.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/ctype.h)|52d748164a42|1990/77/77/LF|全文同席实际读取，当前固定身份重取|
|CO|[mykernel/include/linux/compiler/compiler.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/compiler/compiler.h)|776d8cf51de2|7840/248/248/LF|全文同席实际读取，当前固定身份重取|
|I|[mykernel/include/linux/kernel/asm-generic/int-ll64.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/int-ll64.h)|101d49bbd30f|906/41/42/NONE|全文同席实际读取，当前固定身份重取|
|TY|[mykernel/include/linux/kernel/types.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/types.h)|ef531baa8317|6524/240/241/NONE|全文同席实际读取，当前固定身份重取|
|UI|[mykernel/include/uapi/asm-generic/int-ll64.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/int-ll64.h)|14802a5ae5f4|874/38/39/NONE|全文同席实际读取，当前固定身份重取|
|UT|[mykernel/include/uapi/linux/types.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/linux/types.h)|a4b78ee2a072|1984/66/67/NONE|全文同席实际读取，当前固定身份重取|
|SD|[mykernel/include/linux/kernel/stddef.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/stddef.h)|73e39f650fb0|3449/99/100/NONE|全文同席实际读取，当前固定身份重取|
|KH|[mykernel/include/linux/kernel/kernel.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/kernel.h)|427f61c87a95|17837/509/510/NONE|全文同席实际读取，当前固定身份重取|
|F|[mykernel/scripts/options_flags.cmake](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake)|6019436417ad|2658/84/85/NONE|全文同席实际读取，当前固定身份重取|
|P|[mykernel/debug/panic.c](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/debug/panic.c)|2e9d5b195559|6472/213/214/NONE|全文同席实际读取，当前固定身份重取|
|H|[mykernel/lib/digit/hexdump.c](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/hexdump.c)|44e5a2adf92a|8661/295/295/LF|全文同席实际读取，当前固定身份重取|
|HX|[mykernel/include/linux/kernel/hex.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/hex.h)|595df1c69486|891/35/35/LF|全文同席实际读取，当前固定身份重取|
|L|[mykernel/include/linux/kernel/log2.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/log2.h)|2a356cdf8877|6968/250/250/LF|全文同席实际读取，当前固定身份重取|
|T|[mykernel/lib/ctype.c](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/ctype.c)|cc61818186e2|1392/35/35/LF|全文同席实际读取，当前固定身份重取|

H17/H19两全局表16字符及末NUL；T11–35完整256项，T16的32为_S|_SP=160，T27的127为_C=8。本组不读128。CT12–19各自单宏，CT23/30/37各定义；isprint mask151，最终!=0为int。H9→KH38→HX5、29–31；TY6→UT5（字面<asm-generic/int-ll64.h>）→候选I11→UI20–21，I14–15别名；TY46/71/105分别bool/size_t/ulong普通定位，实际include搜索及底层宽度仍为GIVEN。L11–12包含；H130–229完整定义。H153/156先于159/170/181；C13在前置门直达overflow1，grouped snprintf/get_unaligned未到；print_hex_dump不选。H193与216实际j<len，按u64通常转换。F39–70、78–85、17/21仅源码配置，实际配置未知；P79金丝雀和直接master反验另见MANIFEST。全局、声明、typedef及guard不凑P6。
