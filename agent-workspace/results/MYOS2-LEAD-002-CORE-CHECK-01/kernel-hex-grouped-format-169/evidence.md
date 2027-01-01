---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-HEX-GROUPED-FORMAT-169
record_type: source_evidence_169
conversation_display_name: MYOS2-A-X14a 代码分析执行
authored_by: MYOS2-LEAD-002-CODEX-EXEC-33
produced_by: Codex／gpt-6.2-sol／max（客户端派发）
model_per_owner: Sol／Max
actual_backend_model: UNATTESTED
actual_reasoning_effort: UNATTESTED
date: '2026-12-01'
date_timezone: Asia/Shanghai
phase: 2
base_snapshot: time（分支名）
source_pin_short12: a039d9803ade
status: final
inputs_read:
- mykernel/lib/digit/hexdump.c
- mykernel/include/linux/kernel/asm-generic/unaligned.h
- mykernel/lib/printf/vsprintf.c
- mykernel/include/linux/kernel/log2.h
- mykernel/include/linux/kernel/ctype.h
- mykernel/include/linux/kernel/kernel.h
- mykernel/include/uapi/asm-generic/int-ll64.h
- mykernel/include/uapi/linux/types.h
- mykernel/include/linux/kernel/types.h
- mykernel/include/linux/kernel/asm-generic/int-ll64.h
- mykernel/lib/ctype.c
- mykernel/include/linux/lib/stdarg.h
- mykernel/include/linux/compiler/compiler_attributes.h
- mykernel/include/linux/kernel/hex.h
- mykernel/include/linux/kernel/err.h
- mykernel/include/linux/kernel/asm-generic/bug.h
- mykernel/scripts/options_flags.cmake
- agent-workspace/lead/MYOS2-LEAD-002/238-kernel-hex-grouped-format-contract.md
open_questions: []
---

# 169 固定源码引文

正式定义体短窗以文件路径与符号锚定。证据中的行号用于回读固定对象。普通定位和 168 勘误均保存原字节及行尾信息。

## 正式定义体短窗

### G001 · group归一

`mykernel/lib/digit/hexdump.c` 第 145–148 行，Blob `44e5a2adf92a`。原文 139 字节，片段终止 LF 有，抵达源 EOF 否，文件终止 LF 有。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/hexdump.c#L145-L148)

[VERIFIED mykernel/lib/digit/hexdump.c::hex_dump_to_buffer]
```c
	if (!is_power_of_2(groupsize) || groupsize > 8)
		groupsize = 1;
	if ((len % groupsize) != 0)	/* no mixed size output */
		groupsize = 1;
```

### G002 · 组数、ASCII列与零容量门

`mykernel/lib/digit/hexdump.c` 第 150–154 行，Blob `44e5a2adf92a`。原文 120 字节，片段终止 LF 有，抵达源 EOF 否，文件终止 LF 有。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/hexdump.c#L150-L154)

[VERIFIED mykernel/lib/digit/hexdump.c::hex_dump_to_buffer]
```c
	ngroups = len / groupsize;
	ascii_column = rowsize * 2 + rowsize / groupsize + 1;

	if (!linebuflen)
		goto overflow1;
```

### G003 · group8调用及截断

`mykernel/lib/digit/hexdump.c` 第 163–167 行，Blob `44e5a2adf92a`。原文 171 字节，片段终止 LF 有，抵达源 EOF 否，文件终止 LF 有。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/hexdump.c#L163-L167)

[VERIFIED mykernel/lib/digit/hexdump.c::hex_dump_to_buffer]
```c
			ret = snprintf(linebuf + lx, linebuflen - lx,
					   "%s%16.16llx", j ? " " : "",
					   get_unaligned(ptr8 + j));
			if (ret >= linebuflen - lx)
				goto overflow1;
```

### G004 · group8推进

`mykernel/lib/digit/hexdump.c` 第 168–169 行，Blob `44e5a2adf92a`。原文 18 字节，片段终止 LF 有，抵达源 EOF 否，文件终止 LF 有。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/hexdump.c#L168-L169)

[VERIFIED mykernel/lib/digit/hexdump.c::hex_dump_to_buffer]
```c
			lx += ret;
		}
```

### G005 · group4调用及截断

`mykernel/lib/digit/hexdump.c` 第 174–178 行，Blob `44e5a2adf92a`。原文 167 字节，片段终止 LF 有，抵达源 EOF 否，文件终止 LF 有。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/hexdump.c#L174-L178)

[VERIFIED mykernel/lib/digit/hexdump.c::hex_dump_to_buffer]
```c
			ret = snprintf(linebuf + lx, linebuflen - lx,
					   "%s%8.8x", j ? " " : "",
					   get_unaligned(ptr4 + j));
			if (ret >= linebuflen - lx)
				goto overflow1;
```

### G006 · group4推进

`mykernel/lib/digit/hexdump.c` 第 179–180 行，Blob `44e5a2adf92a`。原文 18 字节，片段终止 LF 有，抵达源 EOF 否，文件终止 LF 有。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/hexdump.c#L179-L180)

[VERIFIED mykernel/lib/digit/hexdump.c::hex_dump_to_buffer]
```c
			lx += ret;
		}
```

### G007 · group2调用及截断

`mykernel/lib/digit/hexdump.c` 第 185–189 行，Blob `44e5a2adf92a`。原文 167 字节，片段终止 LF 有，抵达源 EOF 否，文件终止 LF 有。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/hexdump.c#L185-L189)

[VERIFIED mykernel/lib/digit/hexdump.c::hex_dump_to_buffer]
```c
			ret = snprintf(linebuf + lx, linebuflen - lx,
					   "%s%4.4x", j ? " " : "",
					   get_unaligned(ptr2 + j));
			if (ret >= linebuflen - lx)
				goto overflow1;
```

### G008 · group2推进

`mykernel/lib/digit/hexdump.c` 第 190–191 行，Blob `44e5a2adf92a`。原文 18 字节，片段终止 LF 有，抵达源 EOF 否，文件终止 LF 有。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/hexdump.c#L190-L191)

[VERIFIED mykernel/lib/digit/hexdump.c::hex_dump_to_buffer]
```c
			lx += ret;
		}
```

### G009 · 逐字节尾空格门

`mykernel/lib/digit/hexdump.c` 第 199–203 行，Blob `44e5a2adf92a`。原文 127 字节，片段终止 LF 有，抵达源 EOF 否，文件终止 LF 有。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/hexdump.c#L199-L203)

[VERIFIED mykernel/lib/digit/hexdump.c::hex_dump_to_buffer]
```c
				goto overflow2;
			linebuf[lx++] = hex_asc_lo(ch);
			if (linebuflen < lx + 2)
				goto overflow2;
			linebuf[lx++] = ' ';
```

### G010 · ASCII前补齐

`mykernel/lib/digit/hexdump.c` 第 211–215 行，Blob `44e5a2adf92a`。原文 101 字节，片段终止 LF 有，抵达源 EOF 否，文件终止 LF 有。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/hexdump.c#L211-L215)

[VERIFIED mykernel/lib/digit/hexdump.c::hex_dump_to_buffer]
```c
	while (lx < ascii_column) {
		if (linebuflen < lx + 2)
			goto overflow2;
		linebuf[lx++] = ' ';
	}
```

### G011 · ASCII读取门

`mykernel/lib/digit/hexdump.c` 第 216–220 行，Blob `44e5a2adf92a`。原文 149 字节，片段终止 LF 有，抵达源 EOF 否，文件终止 LF 有。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/hexdump.c#L216-L220)

[VERIFIED mykernel/lib/digit/hexdump.c::hex_dump_to_buffer]
```c
	for (j = 0; j < len; j++) {
		if (linebuflen < lx + 2)
			goto overflow2;
		ch = ptr[j];
		linebuf[lx++] = (isascii(ch) && isprint(ch)) ? ch : '.';
```

### G012 · nil与overflow2

`mykernel/lib/digit/hexdump.c` 第 222–226 行，Blob `44e5a2adf92a`。原文 72 字节，片段终止 LF 有，抵达源 EOF 否，文件终止 LF 有。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/hexdump.c#L222-L226)

[VERIFIED mykernel/lib/digit/hexdump.c::hex_dump_to_buffer]
```c
nil:
	linebuf[lx] = '\0';
	return lx;
overflow2:
	linebuf[lx++] = '\0';
```

### G013 · overflow1

`mykernel/lib/digit/hexdump.c` 第 227–228 行，Blob `44e5a2adf92a`。原文 83 字节，片段终止 LF 有，抵达源 EOF 否，文件终止 LF 有。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/hexdump.c#L227-L228)

[VERIFIED mykernel/lib/digit/hexdump.c::hex_dump_to_buffer]
```c
overflow1:
	return ascii ? ascii_column + len : (groupsize * 2 + 1) * ngroups - 1;
```

### G014 · packed原生取值

`mykernel/include/linux/kernel/asm-generic/unaligned.h` 第 12–15 行，Blob `7afeb6f4eb15`。原文 145 字节，片段终止 LF 有，抵达源 EOF 否，文件终止 LF 有。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/unaligned.h#L12-L15)

[VERIFIED mykernel/include/linux/kernel/asm-generic/unaligned.h::__get_unaligned_t]
```c
	#define __get_unaligned_t(type, ptr) ({						\
		const struct { type x; } __packed *__pptr = (typeof(__pptr))(ptr);	\
		__pptr->x;								\
	})
```

### G015 · 类型选择

`mykernel/include/linux/kernel/asm-generic/unaligned.h` 第 22 行，Blob `7afeb6f4eb15`。原文 69 字节，片段终止 LF 有，抵达源 EOF 否，文件终止 LF 有。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/unaligned.h#L22)

[VERIFIED mykernel/include/linux/kernel/asm-generic/unaligned.h::get_unaligned]
```c
	#define get_unaligned(ptr)	__get_unaligned_t(typeof(*(ptr)), (ptr))
```

### G016 · 包装返回

`mykernel/lib/printf/vsprintf.c` 第 2842–2846 行，Blob `7a3786ed49c0`。原文 87 字节，片段终止 LF 有，抵达源 EOF 否，文件终止 LF 有。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L2842-L2846)

[VERIFIED mykernel/lib/printf/vsprintf.c::snprintf]
```c
	va_start(args, fmt);
	i = vsnprintf(buf, size, fmt, args);
	va_end(args);

	return i;
```

### G017 · 逻辑边界

`mykernel/lib/printf/vsprintf.c` 第 2651–2652 行，Blob `7a3786ed49c0`。原文 31 字节，片段终止 LF 有，抵达源 EOF 否，文件终止 LF 有。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L2651-L2652)

[VERIFIED mykernel/lib/printf/vsprintf.c::vsnprintf]
```c
	str = buf;
	end = buf + size;
```

### G018 · 字符串取参

`mykernel/lib/printf/vsprintf.c` 第 2709–2711 行，Blob `7a3786ed49c0`。原文 89 字节，片段终止 LF 有，抵达源 EOF 否，文件终止 LF 有。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L2709-L2711)

[VERIFIED mykernel/lib/printf/vsprintf.c::vsnprintf]
```c
		case FORMAT_TYPE_STR:
			str = string(str, end, va_arg(args, char *), spec);
			break;
```

### G019 · long long取参

`mykernel/lib/printf/vsprintf.c` 第 2739–2741 行，Blob `7a3786ed49c0`。原文 77 字节，片段终止 LF 有，抵达源 EOF 否，文件终止 LF 有。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L2739-L2741)

[VERIFIED mykernel/lib/printf/vsprintf.c::vsnprintf]
```c
			case FORMAT_TYPE_LONG_LONG:
				num = va_arg(args, long long);
				break;
```

### G020 · unsigned int取参与number

`mykernel/lib/printf/vsprintf.c` 第 2772–2776 行，Blob `7a3786ed49c0`。原文 94 字节，片段终止 LF 有，抵达源 EOF 否，文件终止 LF 有。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L2772-L2776)

[VERIFIED mykernel/lib/printf/vsprintf.c::vsnprintf]
```c
			default:
				num = va_arg(args, unsigned int);
			}

			str = number(str, end, num, spec);
```

### G021 · 终止写

`mykernel/lib/printf/vsprintf.c` 第 2781–2785 行，Blob `7a3786ed49c0`。原文 76 字节，片段终止 LF 有，抵达源 EOF 否，文件终止 LF 有。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L2781-L2785)

[VERIFIED mykernel/lib/printf/vsprintf.c::vsnprintf]
```c
	if (size > 0) {
		if (str < end)
			*str = '\0';
		else
			end[-1] = '\0';
```

### G022 · 需求返回

`mykernel/lib/printf/vsprintf.c` 第 2788–2789 行，Blob `7a3786ed49c0`。原文 79 字节，片段终止 LF 有，抵达源 EOF 否，文件终止 LF 有。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L2788-L2789)

[VERIFIED mykernel/lib/printf/vsprintf.c::vsnprintf]
```c
	/* the trailing null byte doesn't count towards the total */
	return str-buf;
```

### G023 · width

`mykernel/lib/printf/vsprintf.c` 第 2475–2478 行，Blob `7a3786ed49c0`。原文 85 字节，片段终止 LF 有，抵达源 EOF 否，文件终止 LF 有。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L2475-L2478)

[VERIFIED mykernel/lib/printf/vsprintf.c::format_decode]
```c
	spec->field_width = -1;

	if (isdigit(*fmt))
		spec->field_width = skip_atoi(&fmt);
```

### G024 · precision

`mykernel/lib/printf/vsprintf.c` 第 2487–2491 行，Blob `7a3786ed49c0`。原文 113 字节，片段终止 LF 有，抵达源 EOF 否，文件终止 LF 有。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L2487-L2491)

[VERIFIED mykernel/lib/printf/vsprintf.c::format_decode]
```c
	spec->precision = -1;
	if (*fmt == '.') {
		++fmt;
		if (isdigit(*fmt)) {
			spec->precision = skip_atoi(&fmt);
```

### G025 · ll资格

`mykernel/lib/printf/vsprintf.c` 第 2507–2511 行，Blob `7a3786ed49c0`。原文 130 字节，片段终止 LF 有，抵达源 EOF 否，文件终止 LF 有。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L2507-L2511)

[VERIFIED mykernel/lib/printf/vsprintf.c::format_decode]
```c
		if (unlikely(qualifier == *fmt)) {
			if (qualifier == 'l') {
				qualifier = 'L';
				++fmt;
			} else if (qualifier == 'h') {
```

### G026 · s分派

`mykernel/lib/printf/vsprintf.c` 第 2525–2527 行，Blob `7a3786ed49c0`。原文 67 字节，片段终止 LF 有，抵达源 EOF 否，文件终止 LF 有。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L2525-L2527)

[VERIFIED mykernel/lib/printf/vsprintf.c::format_decode]
```c
	case 's':
		spec->type = FORMAT_TYPE_STR;
		return ++fmt - start;
```

### G027 · 小写x

`mykernel/lib/printf/vsprintf.c` 第 2542–2544 行，Blob `7a3786ed49c0`。原文 50 字节，片段终止 LF 有，抵达源 EOF 否，文件终止 LF 有。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L2542-L2544)

[VERIFIED mykernel/lib/printf/vsprintf.c::format_decode]
```c
	case 'x':
		spec->flags |= SMALL;
		fallthrough;
```

### G028 · base16

`mykernel/lib/printf/vsprintf.c` 第 2546–2548 行，Blob `7a3786ed49c0`。原文 39 字节，片段终止 LF 有，抵达源 EOF 否，文件终止 LF 有。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L2546-L2548)

[VERIFIED mykernel/lib/printf/vsprintf.c::format_decode]
```c
	case 'X':
		spec->base = 16;
		break;
```

### G029 · LL类型

`mykernel/lib/printf/vsprintf.c` 第 2571–2572 行，Blob `7a3786ed49c0`。原文 61 字节，片段终止 LF 有，抵达源 EOF 否，文件终止 LF 有。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L2571-L2572)

[VERIFIED mykernel/lib/printf/vsprintf.c::format_decode]
```c
	if (qualifier == 'L')
		spec->type = FORMAT_TYPE_LONG_LONG;
```

### G030 · 默认UINT

`mykernel/lib/printf/vsprintf.c` 第 2586–2589 行，Blob `7a3786ed49c0`。原文 129 字节，片段终止 LF 有，抵达源 EOF 否，文件终止 LF 有。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L2586-L2589)

[VERIFIED mykernel/lib/printf/vsprintf.c::format_decode]
```c
	} else {
		BUILD_BUG_ON(FORMAT_TYPE_UINT + SIGN != FORMAT_TYPE_INT);
		spec->type = FORMAT_TYPE_UINT + (spec->flags & SIGN);
	}
```

### G031 · 四位取数

`mykernel/lib/printf/vsprintf.c` 第 413–417 行，Blob `7a3786ed49c0`。原文 131 字节，片段终止 LF 有，抵达源 EOF 否，文件终止 LF 有。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L413-L417)

[VERIFIED mykernel/lib/printf/vsprintf.c::number]
```c
		if (spec.base == 16)
			shift = 4;
		do {
			tmp[i++] = (hex_asc_upper[((unsigned char)num) & mask] | locase);
			num >>= shift;
```

### G032 · 条件写与推进

`mykernel/lib/printf/vsprintf.c` 第 471–475 行，Blob `7a3786ed49c0`。原文 67 字节，片段终止 LF 有，抵达源 EOF 否，文件终止 LF 有。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L471-L475)

[VERIFIED mykernel/lib/printf/vsprintf.c::number]
```c
	while (--i >= 0) {
		if (buf < end)
			*buf = tmp[i];
		++buf;
	}
```

### G033 · 指针门与下游

`mykernel/lib/printf/vsprintf.c` 第 633–636 行，Blob `7a3786ed49c0`。原文 98 字节，片段终止 LF 有，抵达源 EOF 否，文件终止 LF 有。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L633-L636)

[VERIFIED mykernel/lib/printf/vsprintf.c::string]
```c
	if (check_pointer(&buf, end, s, spec))
		return buf;

	return string_nocheck(buf, end, s, spec);
```

### G034 · 源读取

`mykernel/lib/printf/vsprintf.c` 第 553–557 行，Blob `7a3786ed49c0`。原文 71 字节，片段终止 LF 有，抵达源 EOF 否，文件终止 LF 有。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L553-L557)

[VERIFIED mykernel/lib/printf/vsprintf.c::string_nocheck]
```c
	while (lim--) {
		char c = *s++;
		if (!c)
			break;
		if (buf < end)
```

### G035 · 输出及widen

`mykernel/lib/printf/vsprintf.c` 第 558–562 行，Blob `7a3786ed49c0`。原文 77 字节，片段终止 LF 有，抵达源 EOF 否，文件终止 LF 有。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L558-L562)

[VERIFIED mykernel/lib/printf/vsprintf.c::string_nocheck]
```c
			*buf = c;
		++buf;
		++len;
	}
	return widen_string(buf, len, end, spec);
```

### G036 · 无补齐早返

`mykernel/lib/printf/vsprintf.c` 第 530–531 行，Blob `7a3786ed49c0`。原文 50 字节，片段终止 LF 有，抵达源 EOF 否，文件终止 LF 有。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L530-L531)

[VERIFIED mykernel/lib/printf/vsprintf.c::widen_string]
```c
	if (likely(n >= spec.field_width))
		return buf;
```

### G037 · 错误门

`mykernel/lib/printf/vsprintf.c` 第 620–624 行，Blob `7a3786ed49c0`。原文 121 字节，片段终止 LF 有，抵达源 EOF 否，文件终止 LF 有。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L620-L624)

[VERIFIED mykernel/lib/printf/vsprintf.c::check_pointer]
```c
	err_msg = check_pointer_msg(ptr);
	if (err_msg) {
		*buf = error_string(*buf, end, err_msg, spec);
		return -EFAULT;
	}
```

### G038 · 正常门

`mykernel/lib/printf/vsprintf.c` 第 626 行，Blob `7a3786ed49c0`。原文 11 字节，片段终止 LF 有，抵达源 EOF 否，文件终止 LF 有。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L626)

[VERIFIED mykernel/lib/printf/vsprintf.c::check_pointer]
```c
	return 0;
```

### G039 · 地址筛查

`mykernel/lib/printf/vsprintf.c` 第 606–610 行，Blob `7a3786ed49c0`。原文 102 字节，片段终止 LF 有，抵达源 EOF 否，文件终止 LF 有。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L606-L610)

[VERIFIED mykernel/lib/printf/vsprintf.c::check_pointer_msg]
```c
	if (!ptr)
		return "(null)";

	if ((ulong)ptr < PAGE_SIZE || IS_ERR_VALUE(ptr))
		return "(efault)";
```

### G040 · 正常NULL

`mykernel/lib/printf/vsprintf.c` 第 612 行，Blob `7a3786ed49c0`。原文 14 字节，片段终止 LF 有，抵达源 EOF 否，文件终止 LF 有。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L612)

[VERIFIED mykernel/lib/printf/vsprintf.c::check_pointer_msg]
```c
	return NULL;
```

### G041 · 小字面解析

`mykernel/lib/printf/vsprintf.c` 第 154–156 行，Blob `7a3786ed49c0`。原文 61 字节，片段终止 LF 有，抵达源 EOF 否，文件终止 LF 有。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L154-L156)

[VERIFIED mykernel/lib/printf/vsprintf.c::skip_atoi]
```c
	do {
		i = i*10 + *((*s)++) - '0';
	} while (isdigit(**s));
```

### G042 · group合法性

`mykernel/include/linux/kernel/log2.h` 第 40 行，Blob `2a356cdf8877`。原文 43 字节，片段终止 LF 有，抵达源 EOF 否，文件终止 LF 有。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/log2.h#L40)

[VERIFIED mykernel/include/linux/kernel/log2.h::is_power_of_2]
```c
		return (n != 0 && ((n & (n - 1)) == 0));
```

### G043 · ASCII门

`mykernel/include/linux/kernel/ctype.h` 第 37 行，Blob `52d748164a42`。原文 49 字节，片段终止 LF 有，抵达源 EOF 否，文件终止 LF 有。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/ctype.h#L37)

[VERIFIED mykernel/include/linux/kernel/ctype.h::isascii]
```c
	#define isascii(c) (((unsigned char)(c))<=0x7f)
```

### G044 · 可打印分类

`mykernel/include/linux/kernel/ctype.h` 第 30 行，Blob `52d748164a42`。原文 59 字节，片段终止 LF 有，抵达源 EOF 否，文件终止 LF 有。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/ctype.h#L30)

[VERIFIED mykernel/include/linux/kernel/ctype.h::isprint]
```c
	#define isprint(c)	((__ismask(c)&(_P|_U|_L|_D|_SP)) != 0)
```

### G045 · 表索引

`mykernel/include/linux/kernel/ctype.h` 第 23 行，Blob `52d748164a42`。原文 55 字节，片段终止 LF 有，抵达源 EOF 否，文件终止 LF 有。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/ctype.h#L23)

[VERIFIED mykernel/include/linux/kernel/ctype.h::__ismask]
```c
	#define __ismask(x) (_ctype[(int)(unsigned char)(x)])
```

## 普通定位

`facts-and-boundaries.yaml` 的 `ordinary_locators` 保存原始 `quote`。O19 的固定文件最后一行没有 LF，可读围栏使用一个框架 LF 关闭，由机器 `quote` 的尾部状态还原原字节。

### O01 · 活动函数签名及 linebuf 许可长度

`mykernel/lib/digit/hexdump.c` 第 130–132 行，Blob `44e5a2adf92a`。原文 130 字节，片段终止 LF 有，抵达源 EOF 否，文件终止 LF 有。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/hexdump.c#L130-L132)

```c
int
hex_dump_to_buffer(const void *buf, size_t len, int rowsize,
		int groupsize, char *linebuf, size_t linebuflen, bool ascii) {
```

### O02 · include 和十六进制字符表

`mykernel/lib/digit/hexdump.c` 第 1–20 行，Blob `44e5a2adf92a`。原文 473 字节，片段终止 LF 有，抵达源 EOF 否，文件终止 LF 有。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/hexdump.c#L1-L20)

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

### O03 · 活动 snprintf 和 vsnprintf 声明

`mykernel/include/linux/kernel/kernel.h` 第 210–213 行，Blob `427f61c87a95`。原文 178 字节，片段终止 LF 有，抵达源 EOF 否，文件终止 LF 无。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/kernel.h#L210-L213)

```c
	extern __printf(3, 4)
	int snprintf(char *buf, size_t size, const char *fmt, ...);
	extern __printf(3, 0)
	int vsnprintf(char *buf, size_t size, const char *fmt, va_list args);
```

### O04 · 基础 __u* typedef 的候选背景

`mykernel/include/uapi/asm-generic/int-ll64.h` 第 20–34 行，Blob `14802a5ae5f4`。原文 353 字节，片段终止 LF 有，抵达源 EOF 否，文件终止 LF 无。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/int-ll64.h#L20-L34)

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
```

### O05 · UAPI types 的同名 include 文本

`mykernel/include/uapi/linux/types.h` 第 1–6 行，Blob `a4b78ee2a072`。原文 156 字节，片段终止 LF 有，抵达源 EOF 否，文件终止 LF 无。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/linux/types.h#L1-L6)

```c
/* SPDX-License-Identifier: GPL-2.0 WITH Linux-syscall-note */
#ifndef _UAPI_LINUX_TYPES_H
#define _UAPI_LINUX_TYPES_H

	#include <asm-generic/int-ll64.h>

```

### O06 · 内核 types 到 UAPI 的头文件文本

`mykernel/include/linux/kernel/types.h` 第 1–8 行，Blob `ef531baa8317`。原文 170 字节，片段终止 LF 有，抵达源 EOF 否，文件终止 LF 无。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/types.h#L1-L8)

```c
/* SPDX-License-Identifier: GPL-2.0 */
#ifndef _LINUX_TYPES_H
#define _LINUX_TYPES_H

	#define __EXPORTED_HEADERS__
	#include <uapi/linux/types.h>

	#ifndef __ASSEMBLY__
```

### O07 · size_t 与 ptrdiff_t 在内核头中的条件 typedef

`mykernel/include/linux/kernel/types.h` 第 69–82 行，Blob `ef531baa8317`。原文 262 字节，片段终止 LF 有，抵达源 EOF 否，文件终止 LF 无。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/types.h#L69-L82)

```c
	#	ifndef _SIZE_T
	#		define _SIZE_T
			typedef __kernel_size_t		size_t;
	#	endif

	#	ifndef _SSIZE_T
	#		define _SSIZE_T
			typedef __kernel_ssize_t	ssize_t;
	#	endif

	#	ifndef _PTRDIFF_T
	#		define _PTRDIFF_T
			typedef __kernel_ptrdiff_t	ptrdiff_t;
	#	endif
```

### O08 · 同名内核头到 UAPI typedef 的候选别名链

`mykernel/include/linux/kernel/asm-generic/int-ll64.h` 第 8–21 行，Blob `101d49bbd30f`。原文 291 字节，片段终止 LF 有，抵达源 EOF 否，文件终止 LF 无。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/int-ll64.h#L8-L21)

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

### O09 · 实际表项覆盖 0x41 至 0x60

`mykernel/lib/ctype.c` 第 20–24 行，Blob `cc61818186e2`。原文 233 字节，片段终止 LF 有，抵达源 EOF 否，文件终止 LF 有。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/ctype.c#L20-L24)

```c
_P,_U|_X,_U|_X,_U|_X,_U|_X,_U|_X,_U|_X,_U,		/* 64-71 */
_U,_U,_U,_U,_U,_U,_U,_U,				/* 72-79 */
_U,_U,_U,_U,_U,_U,_U,_U,				/* 80-87 */
_U,_U,_U,_P,_P,_P,_P,_P,				/* 88-95 */
_P,_L|_X,_L|_X,_L|_X,_L|_X,_L|_X,_L|_X,_L,		/* 96-103 */
```

### O10 · ctype 类别位和表声明

`mykernel/include/linux/kernel/ctype.h` 第 12–21 行，Blob `52d748164a42`。原文 309 字节，片段终止 LF 有，抵达源 EOF 否，文件终止 LF 有。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/ctype.h#L12-L21)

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
```

### O11 · formatter 旗标数值

`mykernel/lib/printf/vsprintf.c` 第 321–327 行，Blob `7a3786ed49c0`。原文 356 字节，片段终止 LF 有，抵达源 EOF 否，文件终止 LF 有。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L321-L327)

```c
#define SIGN		1		/* unsigned/signed, must be 1 */
#define LEFT		2		/* left justified */
#define PLUS		4		/* show plus */
#define SPACE		8		/* space if plus */
#define ZEROPAD		16		/* pad with zero, must be 16 == '0' - ' ' */
#define SMALL		32		/* use lowercase in hex (must be 32 == 0x20) */
#define SPECIAL		64		/* prefix hex with "0x", octal with "0" */
```

### O12 · printf_spec 规格字段

`mykernel/lib/printf/vsprintf.c` 第 355–361 行，Blob `7a3786ed49c0`。原文 291 字节，片段终止 LF 有，抵达源 EOF 否，文件终止 LF 有。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L355-L361)

```c
struct printf_spec {
	unsigned int	type:8;		/* format_type enum */
	signed int	field_width:24;	/* width of output field */
	unsigned int	flags:8;	/* flags to number() */
	unsigned int	base:8;		/* number base, 8, 10 or 16 only */
	signed int	precision:16;	/* # of digits/chars */
} __packed;
```

### O13 · 变参宏的源码候选入口

`mykernel/include/linux/lib/stdarg.h` 第 5–9 行，Blob `9a5ad455ce16`。原文 217 字节，片段终止 LF 有，抵达源 EOF 否，文件终止 LF 有。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/lib/stdarg.h#L5-L9)

```c
	typedef __builtin_va_list va_list;
	#define va_start(v, l)	__builtin_va_start(v, l)
	#define va_end(v)		__builtin_va_end(v)
	#define va_arg(v, T)	__builtin_va_arg(v, T)
	#define va_copy(d, s)	__builtin_va_copy(d, s)
```

### O14 · packed 的属性定义

`mykernel/include/linux/compiler/compiler_attributes.h` 第 285 行，Blob `84864767a56a`。原文 68 字节，片段终止 LF 有，抵达源 EOF 否，文件终止 LF 有。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/compiler/compiler_attributes.h#L285)

```c
#define __packed                        __attribute__((__packed__))
```

### O15 · 有效 group=1 时所选高低半字节宏

`mykernel/include/linux/kernel/hex.h` 第 5–9 行，Blob `595df1c69486`。原文 155 字节，片段终止 LF 有，抵达源 EOF 否，文件终止 LF 有。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/hex.h#L5-L9)

```c
#include <linux/kernel/types.h>

extern const char hex_asc[];
#define hex_asc_lo(x)	hex_asc[((x) & 0x0f)]
#define hex_asc_hi(x)	hex_asc[((x) & 0xf0) >> 4]
```

### O16 · kernel.h 里的 hex.h include

`mykernel/include/linux/kernel/kernel.h` 第 35–38 行，Blob `427f61c87a95`。原文 65 字节，片段终止 LF 有，抵达源 EOF 否，文件终止 LF 无。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/kernel.h#L35-L38)

```c
	#include <uapi/linux/kernel.h>


	#include <linux/kernel/hex.h>
```

### O17 · 地址筛查所见 IS_ERR_VALUE 定义文本

`mykernel/include/linux/kernel/err.h` 第 15–20 行，Blob `7cef4a3857f9`。原文 139 字节，片段终止 LF 有，抵达源 EOF 否，文件终止 LF 无。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/err.h#L15-L20)

```c
	#define MAX_ERRNO	4095

	#ifndef __ASSEMBLY__
	#	define IS_ERR_VALUE(x) (								\
					(size_t)(void *)(x) >= (size_t)-MAX_ERRNO	\
				)
```

### O18 · CONFIG_BUG 条件背景下所见容量前置门宏

`mykernel/include/linux/kernel/asm-generic/bug.h` 第 113 行，Blob `82c62cfc07a3`。原文 47 字节，片段终止 LF 有，抵达源 EOF 否，文件终止 LF 有。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/bug.h#L113)

```c
	#		define WARN_ON_ONCE(condition) (condition)
```

### O19 · 固定配置文本，保留全件 EOF 状态

`mykernel/scripts/options_flags.cmake` 第 1–85 行，Blob `6019436417ad`。原文 2658 字节，片段终止 LF 无，抵达源 EOF 是，文件终止 LF 无。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L1-L85)

```cmake
set(PROMPT "======>>>")
set(PROMPT_END "<<<======")

#===============================================================================================#
#										global options											#
#===============================================================================================#
if (NOT DEFINED ${ARCH})
	set(ARCH x86_64)
endif()
message("${PROMPT} ARCH : ${ARCH} ${PROMPT_END}")


#===============================================================================================#
#                                   compile options                                             #
#===============================================================================================#
if (${CMAKE_BUILD_TYPE} STREQUAL "Debug")
	set(RELEASE_FLAG "-DDEBUG")
	message("${PROMPT} DEBUG ${PROMPT_END}")
else ()
	message("${PROMPT} RELEASE  ${PROMPT_END}")
	set(RELEASE_FLAG "-DRELEASE")
	set(UNUSED_MACRO "-Wunused-macros")
endif()

execute_process(COMMAND bash -c "gcc --print-file-name=include | tr -d '\n\r'"
				OUTPUT_VARIABLE CC_INC_PATH)


# kernel common ASM make flags
set(CMAKE_ASM_FLAGS
	"${CMAKE_ASM_FLAGS} ${RELEASE_FLAG} ${UNUSED_MACRO} \
	-m64 -mcmodel=kernel -fverbose-asm \
	-fno-pie -fno-pic \
	-D__KERNEL__ \
	-D__ASSEMBLY__ -DASM_FILE \
")

# kernel common C make flags
set(CMAKE_C_FLAGS
	"${CMAKE_C_FLAGS} ${RELEASE_FLAG} \
	-m64 -mcmodel=kernel -fno-pie -fno-pic \
	-ffreestanding -nostartfiles \
	-nostdinc -nostdlib \
	-fno-stack-protector \
	-fno-unwind-tables \
	-static \
	-fdata-sections -ffunction-sections \
	-ggdb \
	-mabi=sysv \
	-mno-red-zone \
")
	# -Wextra

#===============================================================================================#
#										kernel settings											#
#===============================================================================================#
# define kernel internal option macros
set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} ${UNUSED_MACRO} \
	-D__KERNEL__ \
	-D__x86_64__ \
	-DCONFIG_FLATMEM -DCONFIG_NR_CPUS=256 \
	-DCONFIG_64BIT -DCONFIG_PHYS_ADDR_T_64BIT \
	-DCONFIG_ZONE_DMA -DCONFIG_ZONE_DMA32 \
	-DCONFIG_SLUB \
	-DCONFIG_ARCH_HAS_SYSCALL_WRAPPER \
	-DCONFIG_BUG \
	-DGRUB2_BOOTUP_SUPPORT \
	-DCONFIG_HYPERVISOR_GUEST \
	-DCONFIG_KVM_GUEST \
")
# 	-DROOTBLK_NVME \
# ")


set(CMAKE_EXE_LINKER_FLAGS "-Wl,--build-id=none,--gc-sections")
set(EXECUTABLE_OUTPUT_PATH ${CMAKE_BINARY_DIR}) # Force generate binaries to ${CMAKE_BINARY_DIR}

set(INCLUDE_DIRS
	${PROJECT_SOURCE_DIR}
	${PROJECT_SOURCE_DIR}/include
	${PROJECT_SOURCE_DIR}/include/linux/kernel
	${PROJECT_SOURCE_DIR}/arch/${ARCH}
	${PROJECT_SOURCE_DIR}/arch/${ARCH}/include
	${PROJECT_SOURCE_DIR}/arch/${ARCH}/include/uapi
)
```

## corrections_168

`CORE-KERNEL-PRINT-HEX-DUMP-WRAPPER-168::R168-01`。E014–E018 补原可读片段及机器 quote，S08 恢复行首 TAB，S04 补齐原说明所指的第 294–295 行。其原第 295 行单行正文准确。这七段均以 LF 终止，合计 26 个物理行，其中 20 行以 TAB 起首。CMake 段均早于文件 EOF。S04 抵达固定源 EOF 并保留终止 LF。168 的 OFFSET 字符串仅承担格式意图。原重锚、类型、格式、导出和声明候选按原审阅范围消费。 [168 主线裁定](https://github.com/08822407d/MyOS2/blob/ba933ff28b44/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PRINT-HEX-DUMP-WRAPPER-168-review.md#L64-L92)

### E014

`mykernel/scripts/options_flags.cmake` 第 39–43 行，Blob `6019436417ad`。原文 152 字节，片段终止 LF 有，抵达源 EOF 否，文件终止 LF 无。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L39-L43)

`supersedes` 针对旧 `ordinary_locators/E014` 和 `evidence.md` 同名段，旧源范围 39–43。补齐原可读片段及缺少的机器 quote。 [固定原段](https://github.com/08822407d/MyOS2/blob/5d08046a99f2/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-print-hex-dump-wrapper-168/evidence.md#L178)

```cmake
set(CMAKE_C_FLAGS
	"${CMAKE_C_FLAGS} ${RELEASE_FLAG} \
	-m64 -mcmodel=kernel -fno-pie -fno-pic \
	-ffreestanding -nostartfiles \
	-nostdinc -nostdlib \
```

### E015

`mykernel/scripts/options_flags.cmake` 第 47–51 行，Blob `6019436417ad`。原文 82 字节，片段终止 LF 有，抵达源 EOF 否，文件终止 LF 无。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L47-L51)

`supersedes` 针对旧 `ordinary_locators/E015` 和 `evidence.md` 同名段，旧源范围 47–51。补齐原可读片段及缺少的机器 quote。 [固定原段](https://github.com/08822407d/MyOS2/blob/5d08046a99f2/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-print-hex-dump-wrapper-168/evidence.md#L186)

```cmake
	-fdata-sections -ffunction-sections \
	-ggdb \
	-mabi=sysv \
	-mno-red-zone \
")
```

### E016

`mykernel/scripts/options_flags.cmake` 第 58–62 行，Blob `6019436417ad`。原文 172 字节，片段终止 LF 有，抵达源 EOF 否，文件终止 LF 无。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L58-L62)

`supersedes` 针对旧 `ordinary_locators/E016` 和 `evidence.md` 同名段，旧源范围 58–62。补齐原可读片段及缺少的机器 quote。 [固定原段](https://github.com/08822407d/MyOS2/blob/5d08046a99f2/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-print-hex-dump-wrapper-168/evidence.md#L194)

```cmake
set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} ${UNUSED_MACRO} \
	-D__KERNEL__ \
	-D__x86_64__ \
	-DCONFIG_FLATMEM -DCONFIG_NR_CPUS=256 \
	-DCONFIG_64BIT -DCONFIG_PHYS_ADDR_T_64BIT \
```

### E017

`mykernel/scripts/options_flags.cmake` 第 63–67 行，Blob `6019436417ad`。原文 137 字节，片段终止 LF 有，抵达源 EOF 否，文件终止 LF 无。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L63-L67)

`supersedes` 针对旧 `ordinary_locators/E017` 和 `evidence.md` 同名段，旧源范围 63–67。补齐原可读片段及缺少的机器 quote。 [固定原段](https://github.com/08822407d/MyOS2/blob/5d08046a99f2/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-print-hex-dump-wrapper-168/evidence.md#L202)

```cmake
	-DCONFIG_ZONE_DMA -DCONFIG_ZONE_DMA32 \
	-DCONFIG_SLUB \
	-DCONFIG_ARCH_HAS_SYSCALL_WRAPPER \
	-DCONFIG_BUG \
	-DGRUB2_BOOTUP_SUPPORT \
```

### E018

`mykernel/scripts/options_flags.cmake` 第 68–70 行，Blob `6019436417ad`。原文 54 字节，片段终止 LF 有，抵达源 EOF 否，文件终止 LF 无。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L68-L70)

`supersedes` 针对旧 `ordinary_locators/E018` 和 `evidence.md` 同名段，旧源范围 68–70。补齐原可读片段及缺少的机器 quote。 [固定原段](https://github.com/08822407d/MyOS2/blob/5d08046a99f2/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-print-hex-dump-wrapper-168/evidence.md#L210)

```cmake
	-DCONFIG_HYPERVISOR_GUEST \
	-DCONFIG_KVM_GUEST \
")
```

### S08

`mykernel/scripts/options_flags.cmake` 第 52 行，Blob `6019436417ad`。原文 11 字节，片段终止 LF 有，抵达源 EOF 否，文件终止 LF 无。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L52)

`supersedes` 针对旧 `supplementary_locators/S08` 和 `evidence.md` 同名段，旧源范围 52。补回原第 52 行前导 TAB。 [固定原段](https://github.com/08822407d/MyOS2/blob/5d08046a99f2/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-print-hex-dump-wrapper-168/evidence.md#L317)

```cmake
	# -Wextra
```

### S04

`mykernel/lib/digit/hexdump.c` 第 294–295 行，Blob `44e5a2adf92a`。原文 33 字节，片段终止 LF 有，抵达源 EOF 是，文件终止 LF 有。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/hexdump.c#L294-L295)

`supersedes` 针对旧 `supplementary_locators/S04` 和 `evidence.md` 同名段，旧源范围 295。将旧范围说明所指的 294–295 两行完整列出；原 S04 单行 295 引文本身成立。 [固定原段](https://github.com/08822407d/MyOS2/blob/5d08046a99f2/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-print-hex-dump-wrapper-168/evidence.md#L269)

```c
}
EXPORT_SYMBOL(print_hex_dump);
```

## 跨件回读

正式 45 窗，普通定位 19 项，勘误 7 项。从 Markdown 围栏和 YAML 的已序列化文本分别取出引文，按固定 Git 对象、行范围、TAB、空行和 EOF 状态比对。所列案例覆盖 12 行、23 次分组格式化和 396 次模型 OUT 字节写。图和事实表共用 41 个节点及 69 条带类型边。逐组、逐字节和最终可见像见 [结构化事实](facts-and-boundaries.yaml)。
