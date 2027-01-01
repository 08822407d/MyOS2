# 166 固定源码证据

正式短窗独立重取逐字核对；普通读取另账。末行无LF者显式标NONE。

## BH166-E001

[VERIFIED mykernel/lib/digit/kstrtox.c::kstrtobool]
```c
	if (!s)
		return -EINVAL;
```

mykernel/lib/digit/kstrtox.c:343-344；Blob短12 9c2dce912b90；行尾 LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/kstrtox.c#L343-L344)

## BH166-E002

[VERIFIED mykernel/lib/digit/kstrtox.c::kstrtobool]
```c
	switch (s[0]) {
	case 'y':
	case 'Y':
	case 't':
	case 'T':
```

mykernel/lib/digit/kstrtox.c:346-350；Blob短12 9c2dce912b90；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/kstrtox.c#L346-L350)

## BH166-E003

[VERIFIED mykernel/lib/digit/kstrtox.c::kstrtobool]
```c
	case '1':
		*res = true;
		return 0;
```

mykernel/lib/digit/kstrtox.c:351-353；Blob短12 9c2dce912b90；行尾 LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/kstrtox.c#L351-L353)

## BH166-E004

[VERIFIED mykernel/lib/digit/kstrtox.c::kstrtobool]
```c
	case 'n':
	case 'N':
	case 'f':
	case 'F':
	case '0':
```

mykernel/lib/digit/kstrtox.c:354-358；Blob短12 9c2dce912b90；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/kstrtox.c#L354-L358)

## BH166-E005

[VERIFIED mykernel/lib/digit/kstrtox.c::kstrtobool]
```c
		*res = false;
		return 0;
```

mykernel/lib/digit/kstrtox.c:359-360；Blob短12 9c2dce912b90；行尾 LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/kstrtox.c#L359-L360)

## BH166-E006

[VERIFIED mykernel/lib/digit/kstrtox.c::kstrtobool]
```c
	case 'o':
	case 'O':
		switch (s[1]) {
		case 'n':
		case 'N':
```

mykernel/lib/digit/kstrtox.c:361-365；Blob短12 9c2dce912b90；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/kstrtox.c#L361-L365)

## BH166-E007

[VERIFIED mykernel/lib/digit/kstrtox.c::kstrtobool]
```c
			*res = true;
			return 0;
```

mykernel/lib/digit/kstrtox.c:366-367；Blob短12 9c2dce912b90；行尾 LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/kstrtox.c#L366-L367)

## BH166-E008

[VERIFIED mykernel/lib/digit/kstrtox.c::kstrtobool]
```c
		case 'f':
		case 'F':
			*res = false;
			return 0;
```

mykernel/lib/digit/kstrtox.c:368-371；Blob短12 9c2dce912b90；行尾 LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/kstrtox.c#L368-L371)

## BH166-E009

[VERIFIED mykernel/lib/digit/kstrtox.c::kstrtobool]
```c
		default:
			break;
		}
		break;
```

mykernel/lib/digit/kstrtox.c:372-375；Blob短12 9c2dce912b90；行尾 LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/kstrtox.c#L372-L375)

## BH166-E010

[VERIFIED mykernel/lib/digit/kstrtox.c::kstrtobool]
```c
	default:
		break;
	}

	return -EINVAL;
```

mykernel/lib/digit/kstrtox.c:376-380；Blob短12 9c2dce912b90；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/kstrtox.c#L376-L380)

## BH166-E011

[VERIFIED mykernel/lib/digit/hexdump.c::hex_to_bin]
```c
	unsigned char cu = ch & 0xdf;
	return -1 +
		((ch - '0' +  1) & (unsigned)((ch - '9' - 1) & ('0' - 1 - ch)) >> 8) +
		((cu - 'A' + 11) & (unsigned)((cu - 'F' - 1) & ('A' - 1 - cu)) >> 8);
```

mykernel/lib/digit/hexdump.c:51-54；Blob短12 44e5a2adf92a；行尾 LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/hexdump.c#L51-L54)

## BH166-E012

[VERIFIED mykernel/lib/digit/hexdump.c::hex2bin]
```c
	while (count--) {
		int hi, lo;
```

mykernel/lib/digit/hexdump.c:68-69；Blob短12 44e5a2adf92a；行尾 LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/hexdump.c#L68-L69)

## BH166-E013

[VERIFIED mykernel/lib/digit/hexdump.c::hex2bin]
```c
		hi = hex_to_bin(*src++);
		if (unlikely(hi < 0))
			return -EINVAL;
```

mykernel/lib/digit/hexdump.c:71-73；Blob短12 44e5a2adf92a；行尾 LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/hexdump.c#L71-L73)

## BH166-E014

[VERIFIED mykernel/lib/digit/hexdump.c::hex2bin]
```c
		lo = hex_to_bin(*src++);
		if (unlikely(lo < 0))
			return -EINVAL;
```

mykernel/lib/digit/hexdump.c:74-76；Blob短12 44e5a2adf92a；行尾 LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/hexdump.c#L74-L76)

## BH166-E015

[VERIFIED mykernel/lib/digit/hexdump.c::hex2bin]
```c
		*dst++ = (hi << 4) | lo;
	}
	return 0;
```

mykernel/lib/digit/hexdump.c:78-80；Blob短12 44e5a2adf92a；行尾 LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/hexdump.c#L78-L80)

## BH166-E016

[VERIFIED mykernel/include/uapi/asm-generic/errno-base.h::EINVAL]
```c
	#define	EINVAL		22	/* Invalid argument */
```

mykernel/include/uapi/asm-generic/errno-base.h:28-28；Blob短12 8705e60aee51；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/errno-base.h#L28)

## BH166-E017

[VERIFIED mykernel/include/linux/compiler/compiler.h::unlikely]
```c
# define unlikely(x)	__builtin_expect(!!(x), 0)
```

mykernel/include/linux/compiler/compiler.h:77-77；Blob短12 776d8cf51de2；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/compiler/compiler.h#L77)

## BH166-E018

[VERIFIED mykernel/scripts/options_flags.cmake::CMAKE_C_FLAGS]
```cmake
set(CMAKE_C_FLAGS
	"${CMAKE_C_FLAGS} ${RELEASE_FLAG} \
	-m64 -mcmodel=kernel -fno-pie -fno-pic \
	-ffreestanding -nostartfiles \
	-nostdinc -nostdlib \
```

mykernel/scripts/options_flags.cmake:39-43；Blob短12 6019436417ad；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L39-L43)

## BH166-E019

[VERIFIED mykernel/scripts/options_flags.cmake::CMAKE_C_FLAGS]
```cmake
	-fdata-sections -ffunction-sections \
	-ggdb \
	-mabi=sysv \
	-mno-red-zone \
")
```

mykernel/scripts/options_flags.cmake:47-51；Blob短12 6019436417ad；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L47-L51)

## BH166-E020

[VERIFIED mykernel/scripts/options_flags.cmake::CMAKE_C_FLAGS]
```cmake
set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} ${UNUSED_MACRO} \
	-D__KERNEL__ \
	-D__x86_64__ \
	-DCONFIG_FLATMEM -DCONFIG_NR_CPUS=256 \
	-DCONFIG_64BIT -DCONFIG_PHYS_ADDR_T_64BIT \
```

mykernel/scripts/options_flags.cmake:58-62；Blob短12 6019436417ad；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L58-L62)

## BH166-E021

[VERIFIED mykernel/scripts/options_flags.cmake::CMAKE_C_FLAGS]
```cmake
	-DCONFIG_ZONE_DMA -DCONFIG_ZONE_DMA32 \
	-DCONFIG_SLUB \
	-DCONFIG_ARCH_HAS_SYSCALL_WRAPPER \
	-DCONFIG_BUG \
	-DGRUB2_BOOTUP_SUPPORT \
```

mykernel/scripts/options_flags.cmake:63-67；Blob短12 6019436417ad；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L63-L67)

## BH166-E022

[VERIFIED mykernel/scripts/options_flags.cmake::CMAKE_C_FLAGS]
```cmake
	-DCONFIG_HYPERVISOR_GUEST \
	-DCONFIG_KVM_GUEST \
")
```

mykernel/scripts/options_flags.cmake:68-70；Blob短12 6019436417ad；行尾 LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L68-L70)

## BH166-E023

[VERIFIED mykernel/scripts/options_flags.cmake::INCLUDE_DIRS]
```cmake
set(INCLUDE_DIRS
	${PROJECT_SOURCE_DIR}
	${PROJECT_SOURCE_DIR}/include
	${PROJECT_SOURCE_DIR}/include/linux/kernel
	${PROJECT_SOURCE_DIR}/arch/${ARCH}
```

mykernel/scripts/options_flags.cmake:78-82；Blob短12 6019436417ad；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L78-L82)

## BH166-E024

[VERIFIED mykernel/scripts/options_flags.cmake::INCLUDE_DIRS]
```cmake
	${PROJECT_SOURCE_DIR}/arch/${ARCH}/include
	${PROJECT_SOURCE_DIR}/arch/${ARCH}/include/uapi
)
```

mykernel/scripts/options_flags.cmake:83-85；Blob短12 6019436417ad；行尾 LF,LF,NONE。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L83-L85)

## BH166-E025

[VERIFIED mykernel/scripts/options_flags.cmake::RELEASE_FLAG]
```cmake
	set(RELEASE_FLAG "-DDEBUG")
```

mykernel/scripts/options_flags.cmake:17-17；Blob短12 6019436417ad；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L17)

## BH166-E026

[VERIFIED mykernel/scripts/options_flags.cmake::RELEASE_FLAG]
```cmake
	set(RELEASE_FLAG "-DRELEASE")
```

mykernel/scripts/options_flags.cmake:21-21；Blob短12 6019436417ad；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L21)

## BH166-E027

[VERIFIED mykernel/debug/panic.c::panic]
```c
	this_cpu = smp_processor_id();
```

mykernel/debug/panic.c:79-79；Blob短12 2e9d5b195559；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/debug/panic.c#L79)

## 普通读取索引（不计P6）

|ID|路径|Blob短12|字节/LF/物理行/EOF|实读范围|
|---|---|---|---|---|
|K|[mykernel/lib/digit/kstrtox.c](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/kstrtox.c)|9c2dce912b90|11275/424/424/LF|全文|
|CT|[mykernel/include/linux/kernel/ctype.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/ctype.h)|52d748164a42|1990/77/77/LF|全文|
|CO|[mykernel/include/linux/compiler/compiler.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/compiler/compiler.h)|776d8cf51de2|7840/248/248/LF|全文|
|KI|[mykernel/include/linux/lib/kstrtox.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/lib/kstrtox.h)|ab2e76a8f634|7252/155/155/LF|全文|
|I|[mykernel/include/linux/kernel/asm-generic/int-ll64.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/int-ll64.h)|101d49bbd30f|906/41/42/NONE|全文|
|TY|[mykernel/include/linux/kernel/types.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/types.h)|ef531baa8317|6524/240/241/NONE|全文|
|EL|[mykernel/include/linux/lib/errno.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/lib/errno.h)|e58cab61b391|1556/35/35/LF|全文|
|EG|[mykernel/include/uapi/asm-generic/errno.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/errno.h)|300dd57bc24b|5944/123/123/LF|全文|
|UI|[mykernel/include/uapi/asm-generic/int-ll64.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/int-ll64.h)|14802a5ae5f4|874/38/39/NONE|全文|
|EU|[mykernel/include/uapi/linux/errno.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/linux/errno.h)|73481623d27e|36/1/1/LF|全文|
|UT|[mykernel/include/uapi/linux/types.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/linux/types.h)|a4b78ee2a072|1984/66/67/NONE|全文|
|EB|[mykernel/include/uapi/asm-generic/errno-base.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/errno-base.h)|8705e60aee51|1665/42/42/LF|全文|
|H|[mykernel/lib/digit/hexdump.c](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/hexdump.c)|44e5a2adf92a|8661/295/295/LF|全文|
|HX|[mykernel/include/linux/kernel/hex.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/hex.h)|595df1c69486|891/35/35/LF|全文|
|SD|[mykernel/include/linux/kernel/stddef.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/stddef.h)|73e39f650fb0|3449/99/100/NONE|全文|
|M|[mykernel/include/linux/kernel/math64.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/math64.h)|597ff38492e5|8278/319/319/LF|全文|
|KH|[mykernel/include/linux/kernel/kernel.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/kernel.h)|427f61c87a95|17837/509/510/NONE|全文|
|F|[mykernel/scripts/options_flags.cmake](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake)|6019436417ad|2658/84/85/NONE|全文|
|P|[mykernel/debug/panic.c](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/debug/panic.c)|2e9d5b195559|6472/213/214/NONE|全文|

候选链：K15–23、H6–15；H9→KH38→HX5/29–31，KH18、19、20及CT5。errno EL5→EU1→EG5→EB28。TY6→UT5→I11→UI20–21；I14–15为s8/u8别名；TY46 bool，TY71 size_t，SD10–13枚举false/true。UT5搜索路径仅候选，非实际解析。NULL为A01输入GIVEN；SD8及UT的NULL候选普通定位。KI98注释声明，K340–381活动定义；HX29–31活动声明，H49–55、66–81活动定义；HX8–16和H90–97普通定位，未进入16行。KH264–288旧注释不取消KH38活动include；get_option等声明不构成定义证明。K其它转换、H其它输出/转码、CT分类、M算术均非本合同入口或所列路径，无全局缺失/裁剪结论。CO17–80 guard普通，选CO77。P4 F39–70、78–85、17/21为源配置文本，实际生效配置未知。双time金丝雀反验见MANIFEST。无真实预处理、编译、运行或时间性质认证。
