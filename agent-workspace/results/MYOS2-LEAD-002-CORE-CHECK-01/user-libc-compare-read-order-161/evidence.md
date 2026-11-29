# 第161批固定源码证据

固定time@a039d9803ade；全文读取13源。新正式窗32条，每窗连续1–5物理行；原TAB/LF/CRLF/NONE据重新读取固定源与独算Blob；NONE后围栏分隔LF不属于源。P4活动内核配置按特例；typedef、全局命令表、声明、include及用户CMake仅普通定位。旧批正式窗不计入本P6。

## CR161-E001 · default macro

[VERIFIED myinitramfs/mylib/myglibc/string/strcmp.c::STRCMP]
```c
#ifndef STRCMP
	#define STRCMP strcmp
#endif
```

myinitramfs/mylib/myglibc/string/strcmp.c:22-24；blob短12 b8debb965bf9；行尾 LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/myinitramfs/mylib/myglibc/string/strcmp.c#L22-L24)

## CR161-E002 · signature and local initial state

[VERIFIED myinitramfs/mylib/myglibc/string/strcmp.c::STRCMP]
```c
int STRCMP(const char *p1, const char *p2)
{
	const unsigned char *s1 = (const unsigned char *)p1;
	const unsigned char *s2 = (const unsigned char *)p2;
	unsigned char c1, c2;
```

myinitramfs/mylib/myglibc/string/strcmp.c:29-33；blob短12 b8debb965bf9；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/myinitramfs/mylib/myglibc/string/strcmp.c#L29-L33)

## CR161-E003 · loop and left then right

[VERIFIED myinitramfs/mylib/myglibc/string/strcmp.c::STRCMP]
```c
	do
	{
		c1 = (unsigned char)*s1++;
		c2 = (unsigned char)*s2++;
```

myinitramfs/mylib/myglibc/string/strcmp.c:35-38；blob短12 b8debb965bf9；行尾 LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/myinitramfs/mylib/myglibc/string/strcmp.c#L35-L38)

## CR161-E004 · NUL then equality

[VERIFIED myinitramfs/mylib/myglibc/string/strcmp.c::STRCMP]
```c
		if (c1 == '\0')
			return c1 - c2;
	} while (c1 == c2);
```

myinitramfs/mylib/myglibc/string/strcmp.c:39-41；blob短12 b8debb965bf9；行尾 LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/myinitramfs/mylib/myglibc/string/strcmp.c#L39-L41)

## CR161-E005 · difference return and end

[VERIFIED myinitramfs/mylib/myglibc/string/strcmp.c::STRCMP]
```c
	return c1 - c2;
}
```

myinitramfs/mylib/myglibc/string/strcmp.c:43-44；blob短12 b8debb965bf9；行尾 LF,NONE。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/myinitramfs/mylib/myglibc/string/strcmp.c#L43-L44)

## CR161-E006 · default macro

[VERIFIED myinitramfs/mylib/myglibc/string/strncmp.c::STRNCMP]
```c
#ifndef STRNCMP
	#define STRNCMP strncmp
#endif
```

myinitramfs/mylib/myglibc/string/strncmp.c:23-25；blob短12 304a684bac23；行尾 LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/myinitramfs/mylib/myglibc/string/strncmp.c#L23-L25)

## CR161-E007 · signature and zero initialized bytes

[VERIFIED myinitramfs/mylib/myglibc/string/strncmp.c::STRNCMP]
```c
int STRNCMP(const char *s1, const char *s2, size_t n)
{
	unsigned char c1 = '\0';
	unsigned char c2 = '\0';
```

myinitramfs/mylib/myglibc/string/strncmp.c:31-34；blob短12 304a684bac23；行尾 LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/myinitramfs/mylib/myglibc/string/strncmp.c#L31-L34)

## CR161-E008 · group entry and n4

[VERIFIED myinitramfs/mylib/myglibc/string/strncmp.c::STRNCMP]
```c
	if (n >= 4)
	{
		size_t n4 = n >> 2;
		do
		{
```

myinitramfs/mylib/myglibc/string/strncmp.c:36-40；blob短12 304a684bac23；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/myinitramfs/mylib/myglibc/string/strncmp.c#L36-L40)

## CR161-E009 · group pair 1

[VERIFIED myinitramfs/mylib/myglibc/string/strncmp.c::STRNCMP]
```c
			c1 = (unsigned char)*s1++;
			c2 = (unsigned char)*s2++;
			if (c1 == '\0' || c1 != c2)
				return c1 - c2;
```

myinitramfs/mylib/myglibc/string/strncmp.c:41-44；blob短12 304a684bac23；行尾 LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/myinitramfs/mylib/myglibc/string/strncmp.c#L41-L44)

## CR161-E010 · group pair 2

[VERIFIED myinitramfs/mylib/myglibc/string/strncmp.c::STRNCMP]
```c
			c1 = (unsigned char)*s1++;
			c2 = (unsigned char)*s2++;
			if (c1 == '\0' || c1 != c2)
				return c1 - c2;
```

myinitramfs/mylib/myglibc/string/strncmp.c:45-48；blob短12 304a684bac23；行尾 LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/myinitramfs/mylib/myglibc/string/strncmp.c#L45-L48)

## CR161-E011 · group pair 3

[VERIFIED myinitramfs/mylib/myglibc/string/strncmp.c::STRNCMP]
```c
			c1 = (unsigned char)*s1++;
			c2 = (unsigned char)*s2++;
			if (c1 == '\0' || c1 != c2)
				return c1 - c2;
```

myinitramfs/mylib/myglibc/string/strncmp.c:49-52；blob短12 304a684bac23；行尾 LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/myinitramfs/mylib/myglibc/string/strncmp.c#L49-L52)

## CR161-E012 · group pair 4

[VERIFIED myinitramfs/mylib/myglibc/string/strncmp.c::STRNCMP]
```c
			c1 = (unsigned char)*s1++;
			c2 = (unsigned char)*s2++;
			if (c1 == '\0' || c1 != c2)
				return c1 - c2;
```

myinitramfs/mylib/myglibc/string/strncmp.c:53-56；blob短12 304a684bac23；行尾 LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/myinitramfs/mylib/myglibc/string/strncmp.c#L53-L56)

## CR161-E013 · group decrement, remainder, scope

[VERIFIED myinitramfs/mylib/myglibc/string/strncmp.c::STRNCMP]
```c
		} while (--n4 > 0);
		n &= 3;
	}
```

myinitramfs/mylib/myglibc/string/strncmp.c:57-59；blob短12 304a684bac23；行尾 LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/myinitramfs/mylib/myglibc/string/strncmp.c#L57-L59)

## CR161-E014 · tail guard and left/right

[VERIFIED myinitramfs/mylib/myglibc/string/strncmp.c::STRNCMP]
```c
	while (n > 0)
	{
		c1 = (unsigned char)*s1++;
		c2 = (unsigned char)*s2++;
```

myinitramfs/mylib/myglibc/string/strncmp.c:61-64；blob短12 304a684bac23；行尾 LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/myinitramfs/mylib/myglibc/string/strncmp.c#L61-L64)

## CR161-E015 · tail test and decrement

[VERIFIED myinitramfs/mylib/myglibc/string/strncmp.c::STRNCMP]
```c
		if (c1 == '\0' || c1 != c2)
			return c1 - c2;
		n--;
	}
```

myinitramfs/mylib/myglibc/string/strncmp.c:65-68；blob短12 304a684bac23；行尾 LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/myinitramfs/mylib/myglibc/string/strncmp.c#L65-L68)

## CR161-E016 · final return and end

[VERIFIED myinitramfs/mylib/myglibc/string/strncmp.c::STRNCMP]
```c
	return c1 - c2;
}
```

myinitramfs/mylib/myglibc/string/strncmp.c:70-71；blob短12 304a684bac23；行尾 LF,NONE。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/myinitramfs/mylib/myglibc/string/strncmp.c#L70-L71)

## CR161-E017 · structure members (not typedef)

[VERIFIED myinitramfs/myshell/myshell.c::builtincmd]
```c
	char *name;
	int (*function)(int,char**);
```

myinitramfs/myshell/myshell.c:24-25；blob短12 5e177066dc16；行尾 LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/myinitramfs/myshell/myshell.c#L24-L25)

## CR161-E018 · entry and loop bound

[VERIFIED myinitramfs/myshell/myshell.c::find_cmd]
```c
int find_cmd(char *cmd)
{
	// printf("parsing command: %s ... ", cmd);
	int i = 0;
	for(i = 0;i<sizeof(shell_internal_cmd)/sizeof(builtincmd_s);i++)
```

myinitramfs/myshell/myshell.c:144-148；blob短12 5e177066dc16；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/myinitramfs/myshell/myshell.c#L144-L148)

## CR161-E019 · comparison, index return, own miss return

[VERIFIED myinitramfs/myshell/myshell.c::find_cmd]
```c
		if(!strcmp(cmd,shell_internal_cmd[i].name))
			return i;
	return -1;
}
```

myinitramfs/myshell/myshell.c:149-152；blob短12 5e177066dc16；行尾 LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/myinitramfs/myshell/myshell.c#L149-L152)

## CR161-E020 · buffer declaration

[VERIFIED myinitramfs/myshell/myshell.c::main]
```c
	char buf[SZ_4K];
```

myinitramfs/myshell/myshell.c:78-78；blob短12 5e177066dc16；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/myinitramfs/myshell/myshell.c#L78)

## CR161-E021 · clear buffer

[VERIFIED myinitramfs/myshell/myshell.c::main]
```c
		memset(buf, 0, SZ_4K);
```

myinitramfs/myshell/myshell.c:88-88；blob短12 5e177066dc16；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/myinitramfs/myshell/myshell.c#L88)

## CR161-E022 · read_line call

[VERIFIED myinitramfs/myshell/myshell.c::main]
```c
		read_line(buf);
```

myinitramfs/myshell/myshell.c:92-92；blob短12 5e177066dc16；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/myinitramfs/myshell/myshell.c#L92)

## CR161-E023 · caller branch only, not modeled

[VERIFIED myinitramfs/myshell/myshell.c::main]
```c
		index = parse_command(buf, &__argc, &__argv);
		if(index < 0)
			printf("Input Error, No Command Found!\n");
		else
			run_cmd(index, __argc, __argv);	//argc,argv
```

myinitramfs/myshell/myshell.c:98-102；blob短12 5e177066dc16；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/myinitramfs/myshell/myshell.c#L98-L102)

## CR161-E024 · skip leading spaces

[VERIFIED myinitramfs/myshell/myshell.c::parse_command]
```c
	while(buf[j] == ' ')
		j++;
```

myinitramfs/myshell/myshell.c:159-160；blob短12 5e177066dc16；行尾 LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/myinitramfs/myshell/myshell.c#L159-L160)

## CR161-E025 · count scan boundary

[VERIFIED myinitramfs/myshell/myshell.c::parse_command]
```c
	for(i = j;i<256;i++)
	{
		if(!buf[i])
			break;
		if(buf[i] != ' ' && (buf[i+1] == ' ' || buf[i+1] == '\0'))
```

myinitramfs/myshell/myshell.c:162-166；blob短12 5e177066dc16；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/myinitramfs/myshell/myshell.c#L162-L166)

## CR161-E026 · argument construction boundary

[VERIFIED myinitramfs/myshell/myshell.c::parse_command]
```c
	for(i = 0; i < *argc && j < 256; i++)
	{
		*((*argv)+i) = &buf[j];

		while(buf[j] && buf[j] != ' ')
```

myinitramfs/myshell/myshell.c:174-178；blob短12 5e177066dc16；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/myinitramfs/myshell/myshell.c#L174-L178)

## CR161-E027 · insert terminator

[VERIFIED myinitramfs/myshell/myshell.c::parse_command]
```c
			j++;
		buf[j++] = '\0';
```

myinitramfs/myshell/myshell.c:179-180；blob短12 5e177066dc16；行尾 LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/myinitramfs/myshell/myshell.c#L179-L180)

## CR161-E028 · find_cmd call site only

[VERIFIED myinitramfs/myshell/myshell.c::parse_command]
```c
	return find_cmd(**argv);
```

myinitramfs/myshell/myshell.c:185-185；blob短12 5e177066dc16；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/myinitramfs/myshell/myshell.c#L185)

## CR161-E029 · P4 active kernel C flags

[VERIFIED mykernel/scripts/options_flags.cmake::CMAKE_C_FLAGS]
```cmake
set(CMAKE_C_FLAGS
	"${CMAKE_C_FLAGS} ${RELEASE_FLAG} \
	-m64 -mcmodel=kernel -fno-pie -fno-pic \
	-ffreestanding -nostartfiles \
	-nostdinc -nostdlib \
```

mykernel/scripts/options_flags.cmake:39-43；blob短12 6019436417ad；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L39-L43)

## CR161-E030 · P4 kernel ABI flag

[VERIFIED mykernel/scripts/options_flags.cmake::CMAKE_C_FLAGS]
```cmake
	-mabi=sysv \
	-mno-red-zone \
")
```

mykernel/scripts/options_flags.cmake:49-51；blob短12 6019436417ad；行尾 LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L49-L51)

## CR161-E031 · P4 active kernel macros

[VERIFIED mykernel/scripts/options_flags.cmake::CMAKE_C_FLAGS]
```cmake
set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} ${UNUSED_MACRO} \
	-D__KERNEL__ \
	-D__x86_64__ \
	-DCONFIG_FLATMEM -DCONFIG_NR_CPUS=256 \
	-DCONFIG_64BIT -DCONFIG_PHYS_ADDR_T_64BIT \
```

mykernel/scripts/options_flags.cmake:58-62；blob短12 6019436417ad；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L58-L62)

## CR161-E032 · P4 active kernel macros continued

[VERIFIED mykernel/scripts/options_flags.cmake::CMAKE_C_FLAGS]
```cmake
	-DCONFIG_ZONE_DMA -DCONFIG_ZONE_DMA32 \
	-DCONFIG_SLUB \
	-DCONFIG_ARCH_HAS_SYSCALL_WRAPPER \
	-DCONFIG_BUG \
	-DGRUB2_BOOTUP_SUPPORT \
```

mykernel/scripts/options_flags.cmake:63-67；blob短12 6019436417ad；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L63-L67)

## 普通定位及全文读取账

| 源文件 | Blob短12 | 物理行/LF | 位置 | 角色 |
|---|---|---:|---|---|
| [myinitramfs/mylib/myglibc/string/strcmp.c](https://github.com/08822407d/MyOS2/blob/a039d9803ade/myinitramfs/mylib/myglibc/string/strcmp.c) | b8debb965bf9 | 44/43 | 20,22–24,29–44 | undef及完整定义；正式锚另列 |
| [myinitramfs/mylib/myglibc/string/strncmp.c](https://github.com/08822407d/MyOS2/blob/a039d9803ade/myinitramfs/mylib/myglibc/string/strncmp.c) | 304a684bac23 | 71/70 | 19,21,23–25,31–71 | include memcopy.h；未消费复制宏；完整定义 |
| [myinitramfs/myshell/myshell.c](https://github.com/08822407d/MyOS2/blob/a039d9803ade/myinitramfs/myshell/myshell.c) | 5e177066dc16 | 381/381 | 22–26,44–56,78,88,92,98–102,144–152,159–180,185 | 表/typedef普通定位；不重做119；十项表全文见下 |
| [myinitramfs/mylib/myglibc/string/string.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/myinitramfs/mylib/myglibc/string/string.h) | 23305a96a57a | 536/536 | 157,161 | strcmp/strncmp公开声明 |
| [myinitramfs/mylib/myglibc/include/string.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/myinitramfs/mylib/myglibc/include/string.h) | 962bf46c48d6 | 204/204 | 62,136,140,163 | 内部include；隐藏宏注释非已执行调用 |
| [myinitramfs/mylib/myglibc/sysdeps/generic/memcopy.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/myinitramfs/mylib/myglibc/sysdeps/generic/memcopy.h) | 61d668720747 | 206/206 | 1–206 | 全文读；仅包含来源，不画宏调用 |
| [mykernel/scripts/options_flags.cmake](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake) | 6019436417ad | 85/84 | 39–70 | P4内核配置不推定用户目标 |
| [mykernel/debug/panic.c](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/debug/panic.c) | 2e9d5b195559 | 214/213 | 79 | P3反验，不扩展panic |
| [myinitramfs/CMakeLists.txt](https://github.com/08822407d/MyOS2/blob/a039d9803ade/myinitramfs/CMakeLists.txt) | 6757d21bc64c | 51/50 | 40–41,47–48 | musl-gcc路径、myinit/myshell子目录 |
| [myinitramfs/myshell/CMakeLists.txt](https://github.com/08822407d/MyOS2/blob/a039d9803ade/myinitramfs/myshell/CMakeLists.txt) | dcdac0564c0e | 10/9 | 1–4,7–10 | sh目标、链接选项，无mylibc连接证明 |
| [myinitramfs/mylib/CMakeLists.txt](https://github.com/08822407d/MyOS2/blob/a039d9803ade/myinitramfs/mylib/CMakeLists.txt) | 8f6abc24095a | 3/2 | 1–3 | myglibc/csu/util |
| [myinitramfs/mylib/myglibc/CMakeLists.txt](https://github.com/08822407d/MyOS2/blob/a039d9803ade/myinitramfs/mylib/myglibc/CMakeLists.txt) | b956957a602a | 29/29 | 1,20 | mylibc STATIC、string子目录 |
| [myinitramfs/mylib/myglibc/string/CMakeLists.txt](https://github.com/08822407d/MyOS2/blob/a039d9803ade/myinitramfs/mylib/myglibc/string/CMakeLists.txt) | 3b2073525ead | 3/2 | 1–3 | glob C/ASM与target_sources |

### 全局表原文（非正式锚）

```c
builtincmd_s shell_internal_cmd[] = 
{
	{"cd",		cd_command},
	{"ls",		ls_command},
	{"pwd",		pwd_command},
	{"cat",		cat_command},
	{"touch",	touch_command},
	{"rm",		rm_command},
	{"mkdir",	mkdir_command},
	{"rmdir",	rmdir_command},
	{"exec",	exec_command},
	{"reboot",	reboot_command},
};
```

[44–56](https://github.com/08822407d/MyOS2/blob/a039d9803ade/myinitramfs/myshell/myshell.c#L44-L56)；13行LF，44尾随空格保留。十名字和顺序从表原文逐项解析；ASCII及NUL是模型GIVEN，不是实际执行字符集鉴定。

### 金丝雀与来源隔离

- time配置L41原行与panic L79原行均命中；直接master@e8e60cd19540两原行均不命中，其配置L40是-mcmodel=large -fPIE，panic L79是raw_smp_processor_id()。
- [直接master配置](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/scripts/options_flags.cmake#L40)、[直接master panic](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/debug/panic.c#L79)。
- 内核flags不能证明sh真实ABI/链接；用户CMake只证明所读静态目标与外部工具路径，未生成实际link map。
