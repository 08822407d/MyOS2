# 第162批固定源码证据（新P6与旧组合分账）

固定time@a039d9803ade。本批9份固定源已读取合同范围并重新取全文件核Blob/物理行；正式窗仅真实函数体、单行宏定义或P4明示特例，外层guard、声明、include、注释均普通定位。全部新正式窗1–5连续物理行，原TAB与行尾保留。尤其PATH_MAX和EIO各只取单行define，不含定义外guard。旧161两宏窗的精确替换和迟补记录在facts.D00_correction，不复制旧正式标签到本批证据。

## KS162-E001 · 首匹配比较、第二次NUL读、前增及两出口

[VERIFIED mykernel/lib/string/string.c::strchr]
```c
		for (; *s != (char)c; ++s)
			if (*s == '\0')
				return NULL;
		return (char *)s;
```

mykernel/lib/string/string.c:389-392；blob短12 cbb2752bc8b2；行尾 LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/string/string.c#L389-L392)

## KS162-E002 · last初始化/更新、比较和条件读后增

[VERIFIED mykernel/lib/string/string.c::strrchr]
```c
		const char *last = NULL;
		do {
			if (*s == (char)c)
				last = s;
		} while (*s++);
```

mykernel/lib/string/string.c:440-444；blob短12 cbb2752bc8b2；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/string/string.c#L440-L444)

## KS162-E003 · 返回last而非s

[VERIFIED mykernel/lib/string/string.c::strrchr]
```c
		return (char *)last;
```

mykernel/lib/string/string.c:445-445；blob短12 cbb2752bc8b2；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/string/string.c#L445)

## KS162-E004 · p初始化、无符号后减、转换、读后增、命中返回

[VERIFIED mykernel/lib/string/string.c::memchr]
```c
		const unsigned char *p = s;
		while (n-- != 0) {
				if ((unsigned char)c == *p++) {
				return (void *)(p - 1);
			}
```

mykernel/lib/string/string.c:883-887；blob短12 cbb2752bc8b2；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/string/string.c#L883-L887)

## KS162-E005 · 循环退出、NULL返回

[VERIFIED mykernel/lib/string/string.c::memchr]
```c
		}
		return NULL;
```

mykernel/lib/string/string.c:888-889；blob短12 cbb2752bc8b2；行尾 LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/string/string.c#L888-L889)

## KS162-E006 · 直接调用及条件表达式消费

[VERIFIED mykernel/include/linux/lib/string_helpers.h::string_is_terminated]
```c
		return memchr(s, '\0', len) ? true : false;
```

mykernel/include/linux/lib/string_helpers.h:16-16；blob短12 a10a8655652a；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/lib/string_helpers.h#L16)

## KS162-E007 · 完整长度门、斜线比较和两出口

[VERIFIED mykernel/fs/vfs/readdir.c::verify_dirent_name]
```c
	if (len <= 0 || len >= PATH_MAX)
		return -EIO;
	if (memchr(name, '/', len))
		return -EIO;
	return 0;
```

mykernel/fs/vfs/readdir.c:85-89；blob短12 89c17eb48a64；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/readdir.c#L85-L89)

## KS162-E008 · PATH_MAX单行定义

[VERIFIED mykernel/include/uapi/linux/limits.h::PATH_MAX]
```c
	#define PATH_MAX		4096	/* # chars in a path name including nul */
```

mykernel/include/uapi/linux/limits.h:13-13；blob短12 bddfd09e4be2；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/linux/limits.h#L13)

## KS162-E009 · EIO单行定义

[VERIFIED mykernel/include/uapi/asm-generic/errno-base.h::EIO]
```c
	#define	EIO			5	/* I/O error */
```

mykernel/include/uapi/asm-generic/errno-base.h:11-11；blob短12 8705e60aee51；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/errno-base.h#L11)

## KS162-E010 · P4活动C配置、金丝雀

[VERIFIED mykernel/scripts/options_flags.cmake::CMAKE_C_FLAGS]
```cmake
set(CMAKE_C_FLAGS
	"${CMAKE_C_FLAGS} ${RELEASE_FLAG} \
	-m64 -mcmodel=kernel -fno-pie -fno-pic \
	-ffreestanding -nostartfiles \
	-nostdinc -nostdlib \
```

mykernel/scripts/options_flags.cmake:39-43；blob短12 6019436417ad；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L39-L43)

## KS162-E011 · P4活动内核配置

[VERIFIED mykernel/scripts/options_flags.cmake::CMAKE_C_FLAGS]
```cmake
set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} ${UNUSED_MACRO} \
	-D__KERNEL__ \
	-D__x86_64__ \
	-DCONFIG_FLATMEM -DCONFIG_NR_CPUS=256 \
	-DCONFIG_64BIT -DCONFIG_PHYS_ADDR_T_64BIT \
```

mykernel/scripts/options_flags.cmake:58-62；blob短12 6019436417ad；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L58-L62)

## KS162-E012 · P4活动内核配置续

[VERIFIED mykernel/scripts/options_flags.cmake::CMAKE_C_FLAGS]
```cmake
	-DCONFIG_ZONE_DMA -DCONFIG_ZONE_DMA32 \
	-DCONFIG_SLUB \
	-DCONFIG_ARCH_HAS_SYSCALL_WRAPPER \
	-DCONFIG_BUG \
	-DGRUB2_BOOTUP_SUPPORT \
```

mykernel/scripts/options_flags.cmake:63-67；blob短12 6019436417ad；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L63-L67)

## KS162-E013 · P4活动内核配置结尾

[VERIFIED mykernel/scripts/options_flags.cmake::CMAKE_C_FLAGS]
```cmake
	-DCONFIG_HYPERVISOR_GUEST \
	-DCONFIG_KVM_GUEST \
")
```

mykernel/scripts/options_flags.cmake:68-70；blob短12 6019436417ad；行尾 LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L68-L70)

## 普通定位/读取账

| 文件 | Blob短12 | 字节 / LF / 物理行 | 合同范围 |
|---|---|---:|---|
| [mykernel/lib/string/string.c](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/string/string.c) | cbb2752bc8b2 | 23528/958/958 | 1–29; 378–395; 432–448; 871–892 |
| [mykernel/include/linux/lib/string_helpers.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/lib/string_helpers.h) | a10a8655652a | 3681/141/141 | 1–17 |
| [mykernel/fs/vfs/readdir.c](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/readdir.c) | 89c17eb48a64 | 4436/168/169 | 54–105 |
| [mykernel/include/linux/lib/string.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/lib/string.h) | b99203323327 | 10180/308/308 | 1–10; 58–70; 153–157 |
| [mykernel/include/uapi/linux/string.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/linux/string.h) | b7051acd53ce | 302/11/11 | 1–11 |
| [mykernel/include/uapi/linux/limits.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/linux/limits.h) | bddfd09e4be2 | 911/20/21 | 1–21 |
| [mykernel/include/uapi/asm-generic/errno-base.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/errno-base.h) | 8705e60aee51 | 1665/42/42 | 1–42 |
| [mykernel/scripts/options_flags.cmake](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake) | 6019436417ad | 2658/84/85 | 1–85 |
| [mykernel/debug/panic.c](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/debug/panic.c) | 2e9d5b195559 | 6472/213/214 | 1–214 |

| 普通位置 | 角色 |
|---|---|
| [mykernel/lib/string/string.c:1–29](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/string/string.c#L1-L29) | 文件头、includes与FORTIFY说明，不认证编译选择 |
| [mykernel/lib/string/string.c:378–395](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/string/string.c#L378-L395) | 完整strchr和外层guard |
| [mykernel/lib/string/string.c:432–448](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/string/string.c#L432-L448) | 完整strrchr和外层guard |
| [mykernel/lib/string/string.c:871–892](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/string/string.c#L871-L892) | 完整memchr和外层guard |
| [mykernel/include/linux/lib/string_helpers.h:1–17](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/lib/string_helpers.h#L1-L17) | 头文件、声明与完整helper |
| [mykernel/fs/vfs/readdir.c:54–90](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/readdir.c#L54-L90) | 注释与完整verify；注释不是活动体 |
| [mykernel/fs/vfs/readdir.c:92–105](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/readdir.c#L92-L105) | filldir64调用定位，不纳入事件 |
| [mykernel/include/linux/lib/string.h:1–10](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/lib/string.h#L1-L10) | includes |
| [mykernel/include/linux/lib/string.h:58–70](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/lib/string.h#L58-L70) | strcmp族声明/guard（仅定位） |
| [mykernel/include/linux/lib/string.h:153–157](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/lib/string.h#L153-L157) | memchr声明区 |
| [mykernel/include/uapi/linux/string.h:1–11](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/linux/string.h#L1-L11) | 用户头条件包含 |
| [mykernel/include/uapi/linux/limits.h:1–21](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/linux/limits.h#L1-L21) | 宏头全文，PATH_MAX正式锚仅L13 |
| [mykernel/include/uapi/asm-generic/errno-base.h:1–42](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/errno-base.h#L1-L42) | errno头全文，EIO正式锚仅L11 |
| [mykernel/scripts/options_flags.cmake:1–85](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L1-L85) | 活动配置全文，P4特例 |
| [mykernel/debug/panic.c:79–79](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/debug/panic.c#L79) | panic金丝雀 |

三个外层guard依次为 string.c L378/L395、L432/L448、L871/L892；真实编译选择没有认证。memchr头声明 L155，用户头L7–9条件包含，仅普通位置。P4配置不是本次实际编译结果。filldir64 L103–105仅证明静态调用位置，不把其reclen/写入放入本模型。双金丝雀：time options L41、panic L79逐字命中，直接master e8e60cd19540两行均不命中；master反验和公约整句已实核。完整本地P9/编译链接/Graphviz/真实运行 NOT_RUN。

## D00 源与身份（非本批新正式窗）

固定旧161 evidence ddd0037e1a46；两个源单行define分别在 [strcmp.c L23](https://github.com/08822407d/MyOS2/blob/a039d9803ade/myinitramfs/mylib/myglibc/string/strcmp.c#L23)、[strncmp.c L24](https://github.com/08822407d/MyOS2/blob/a039d9803ade/myinitramfs/mylib/myglibc/string/strncmp.c#L24)，本轮实际重读、唯一命中四处替换。组合旧32正式窗、106物理引文行=104 LF+2 NONE，不把旧32并入新13。旧MANIFEST原字节前缀与完整追加串见facts，其他四旧文件字节不变。R161-01/02 SUBMITTED_PENDING_MAINLINE。
