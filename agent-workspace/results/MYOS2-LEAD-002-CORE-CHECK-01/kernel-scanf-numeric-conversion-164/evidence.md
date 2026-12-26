# 164 固定源码证据

短窗据已读完整定义，逐字复制；普通读取索引与P6分账。

## SN164-E001

[VERIFIED mykernel/lib/printf/vsprintf.c::vsscanf]
```c
	const char *str = buf;
	char *next;
	char digit;
	int num = 0;
	u8 qualifier;
```

mykernel/lib/printf/vsprintf.c:3324-3328；Blob短12 7a3786ed49c0；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L3324-L3328)

## SN164-E002

[VERIFIED mykernel/lib/printf/vsprintf.c::vsscanf]
```c
	unsigned int base;
	union {
		long long s;
		unsigned long long u;
	} val;
```

mykernel/lib/printf/vsprintf.c:3329-3333；Blob短12 7a3786ed49c0；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L3329-L3333)

## SN164-E003

[VERIFIED mykernel/lib/printf/vsprintf.c::vsscanf]
```c
	s16 field_width;
```

mykernel/lib/printf/vsprintf.c:3334-3334；Blob短12 7a3786ed49c0；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L3334)

## SN164-E004

[VERIFIED mykernel/lib/printf/vsprintf.c::vsscanf]
```c
	bool is_sign;

	while (*fmt) {
```

mykernel/lib/printf/vsprintf.c:3335-3337；Blob短12 7a3786ed49c0；行尾 LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L3335-L3337)

## SN164-E005

[VERIFIED mykernel/lib/printf/vsprintf.c::vsscanf]
```c
		if (isspace(*fmt)) {
			fmt = skip_spaces(++fmt);
			str = skip_spaces(str);
		}
```

mykernel/lib/printf/vsprintf.c:3342-3345；Blob短12 7a3786ed49c0；行尾 LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L3342-L3345)

## SN164-E006

[VERIFIED mykernel/lib/printf/vsprintf.c::vsscanf]
```c
		if (*fmt != '%' && *fmt) {
			if (*fmt++ != *str++)
				break;
			continue;
		}
```

mykernel/lib/printf/vsprintf.c:3348-3352；Blob短12 7a3786ed49c0；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L3348-L3352)

## SN164-E007

[VERIFIED mykernel/lib/printf/vsprintf.c::vsscanf]
```c
		if (!*fmt)
			break;
		++fmt;
```

mykernel/lib/printf/vsprintf.c:3354-3356；Blob短12 7a3786ed49c0；行尾 LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L3354-L3356)

## SN164-E008

[VERIFIED mykernel/lib/printf/vsprintf.c::vsscanf]
```c
		if (*fmt == '*') {
			if (!*str)
				break;
```

mykernel/lib/printf/vsprintf.c:3361-3363；Blob短12 7a3786ed49c0；行尾 LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L3361-L3363)

## SN164-E009

[VERIFIED mykernel/lib/printf/vsprintf.c::vsscanf]
```c
		field_width = -1;
		if (isdigit(*fmt)) {
			field_width = skip_atoi(&fmt);
			if (field_width <= 0)
				break;
```

mykernel/lib/printf/vsprintf.c:3376-3380；Blob短12 7a3786ed49c0；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L3376-L3380)

## SN164-E010

[VERIFIED mykernel/lib/printf/vsprintf.c::vsscanf]
```c
		qualifier = -1;
		if (*fmt == 'h' || _tolower(*fmt) == 'l' ||
		    *fmt == 'z') {
			qualifier = *fmt++;
			if (unlikely(qualifier == *fmt)) {
```

mykernel/lib/printf/vsprintf.c:3384-3388；Blob短12 7a3786ed49c0；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L3384-L3388)

## SN164-E011

[VERIFIED mykernel/lib/printf/vsprintf.c::vsscanf]
```c
				if (qualifier == 'h') {
					qualifier = 'H';
					fmt++;
				} else if (qualifier == 'l') {
					qualifier = 'L';
```

mykernel/lib/printf/vsprintf.c:3389-3393；Blob短12 7a3786ed49c0；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L3389-L3393)

## SN164-E012

[VERIFIED mykernel/lib/printf/vsprintf.c::vsscanf]
```c
					fmt++;
```

mykernel/lib/printf/vsprintf.c:3394-3394；Blob短12 7a3786ed49c0；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L3394)

## SN164-E013

[VERIFIED mykernel/lib/printf/vsprintf.c::vsscanf]
```c
		if (!*fmt)
			break;

		if (*fmt == 'n') {
```

mykernel/lib/printf/vsprintf.c:3399-3402；Blob短12 7a3786ed49c0；行尾 LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L3399-L3402)

## SN164-E014

[VERIFIED mykernel/lib/printf/vsprintf.c::vsscanf]
```c
			*va_arg(args, int *) = str - buf;
			++fmt;
			continue;
		}
```

mykernel/lib/printf/vsprintf.c:3404-3407；Blob短12 7a3786ed49c0；行尾 LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L3404-L3407)

## SN164-E015

[VERIFIED mykernel/lib/printf/vsprintf.c::vsscanf]
```c
		if (!*str)
			break;

		base = 10;
		is_sign = false;
```

mykernel/lib/printf/vsprintf.c:3409-3413；Blob短12 7a3786ed49c0；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L3409-L3413)

## SN164-E016

[VERIFIED mykernel/lib/printf/vsprintf.c::vsscanf]
```c

		switch (*fmt++) {
```

mykernel/lib/printf/vsprintf.c:3414-3415；Blob短12 7a3786ed49c0；行尾 LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L3414-L3415)

## SN164-E017

[VERIFIED mykernel/lib/printf/vsprintf.c::vsscanf]
```c
		case 'o':
			base = 8;
			break;
		case 'x':
		case 'X':
```

mykernel/lib/printf/vsprintf.c:3495-3499；Blob短12 7a3786ed49c0；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L3495-L3499)

## SN164-E018

[VERIFIED mykernel/lib/printf/vsprintf.c::vsscanf]
```c
			base = 16;
```

mykernel/lib/printf/vsprintf.c:3500-3500；Blob短12 7a3786ed49c0；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L3500)

## SN164-E019

[VERIFIED mykernel/lib/printf/vsprintf.c::vsscanf]
```c
		case 'i':
			base = 0;
			fallthrough;
		case 'd':
			is_sign = true;
```

mykernel/lib/printf/vsprintf.c:3502-3506；Blob短12 7a3786ed49c0；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L3502-L3506)

## SN164-E020

[VERIFIED mykernel/lib/printf/vsprintf.c::vsscanf]
```c
			fallthrough;
		case 'u':
			break;
```

mykernel/lib/printf/vsprintf.c:3507-3509；Blob短12 7a3786ed49c0；行尾 LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L3507-L3509)

## SN164-E021

[VERIFIED mykernel/lib/printf/vsprintf.c::vsscanf]
```c
		str = skip_spaces(str);

		digit = *str;
		if (is_sign && digit == '-') {
			if (field_width == 1)
```

mykernel/lib/printf/vsprintf.c:3523-3527；Blob短12 7a3786ed49c0；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L3523-L3527)

## SN164-E022

[VERIFIED mykernel/lib/printf/vsprintf.c::vsscanf]
```c
				break;

			digit = *(str + 1);
```

mykernel/lib/printf/vsprintf.c:3528-3530；Blob短12 7a3786ed49c0；行尾 LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L3528-L3530)

## SN164-E023

[VERIFIED mykernel/lib/printf/vsprintf.c::vsscanf]
```c
		if (!digit
		    || (base == 16 && !isxdigit(digit))
		    || (base == 10 && !isdigit(digit))
		    || (base == 8 && (!isdigit(digit) || digit > '7'))
		    || (base == 0 && !isdigit(digit)))
```

mykernel/lib/printf/vsprintf.c:3533-3537；Blob短12 7a3786ed49c0；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L3533-L3537)

## SN164-E024

[VERIFIED mykernel/lib/printf/vsprintf.c::vsscanf]
```c
			break;

		if (is_sign)
			val.s = simple_strntoll(str,
						field_width >= 0 ? field_width : INT_MAX,
```

mykernel/lib/printf/vsprintf.c:3538-3542；Blob短12 7a3786ed49c0；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L3538-L3542)

## SN164-E025

[VERIFIED mykernel/lib/printf/vsprintf.c::vsscanf]
```c
						&next, base);
```

mykernel/lib/printf/vsprintf.c:3543-3543；Blob短12 7a3786ed49c0；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L3543)

## SN164-E026

[VERIFIED mykernel/lib/printf/vsprintf.c::vsscanf]
```c
			val.u = simple_strntoull(str,
						 field_width >= 0 ? field_width : INT_MAX,
						 &next, base);
```

mykernel/lib/printf/vsprintf.c:3545-3547；Blob短12 7a3786ed49c0；行尾 LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L3545-L3547)

## SN164-E027

[VERIFIED mykernel/lib/printf/vsprintf.c::vsscanf]
```c
		switch (qualifier) {
		case 'H':	/* that's 'hh' in format */
			if (is_sign)
				*va_arg(args, signed char *) = val.s;
			else
```

mykernel/lib/printf/vsprintf.c:3549-3553；Blob短12 7a3786ed49c0；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L3549-L3553)

## SN164-E028

[VERIFIED mykernel/lib/printf/vsprintf.c::vsscanf]
```c
				*va_arg(args, unsigned char *) = val.u;
			break;
```

mykernel/lib/printf/vsprintf.c:3554-3555；Blob短12 7a3786ed49c0；行尾 LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L3554-L3555)

## SN164-E029

[VERIFIED mykernel/lib/printf/vsprintf.c::vsscanf]
```c
		case 'h':
			if (is_sign)
				*va_arg(args, short *) = val.s;
			else
				*va_arg(args, unsigned short *) = val.u;
```

mykernel/lib/printf/vsprintf.c:3556-3560；Blob短12 7a3786ed49c0；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L3556-L3560)

## SN164-E030

[VERIFIED mykernel/lib/printf/vsprintf.c::vsscanf]
```c
			break;
```

mykernel/lib/printf/vsprintf.c:3561-3561；Blob短12 7a3786ed49c0；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L3561)

## SN164-E031

[VERIFIED mykernel/lib/printf/vsprintf.c::vsscanf]
```c
		case 'l':
			if (is_sign)
				*va_arg(args, long *) = val.s;
			else
				*va_arg(args, unsigned long *) = val.u;
```

mykernel/lib/printf/vsprintf.c:3562-3566；Blob短12 7a3786ed49c0；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L3562-L3566)

## SN164-E032

[VERIFIED mykernel/lib/printf/vsprintf.c::vsscanf]
```c
			break;
```

mykernel/lib/printf/vsprintf.c:3567-3567；Blob短12 7a3786ed49c0；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L3567)

## SN164-E033

[VERIFIED mykernel/lib/printf/vsprintf.c::vsscanf]
```c
		case 'L':
			if (is_sign)
				*va_arg(args, long long *) = val.s;
			else
				*va_arg(args, unsigned long long *) = val.u;
```

mykernel/lib/printf/vsprintf.c:3568-3572；Blob短12 7a3786ed49c0；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L3568-L3572)

## SN164-E034

[VERIFIED mykernel/lib/printf/vsprintf.c::vsscanf]
```c
			break;
```

mykernel/lib/printf/vsprintf.c:3573-3573；Blob短12 7a3786ed49c0；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L3573)

## SN164-E035

[VERIFIED mykernel/lib/printf/vsprintf.c::vsscanf]
```c
		case 'z':
			*va_arg(args, size_t *) = val.u;
			break;
```

mykernel/lib/printf/vsprintf.c:3574-3576；Blob短12 7a3786ed49c0；行尾 LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L3574-L3576)

## SN164-E036

[VERIFIED mykernel/lib/printf/vsprintf.c::vsscanf]
```c
		default:
			if (is_sign)
				*va_arg(args, int *) = val.s;
			else
				*va_arg(args, unsigned int *) = val.u;
```

mykernel/lib/printf/vsprintf.c:3577-3581；Blob短12 7a3786ed49c0；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L3577-L3581)

## SN164-E037

[VERIFIED mykernel/lib/printf/vsprintf.c::vsscanf]
```c
			break;
```

mykernel/lib/printf/vsprintf.c:3582-3582；Blob短12 7a3786ed49c0；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L3582)

## SN164-E038

[VERIFIED mykernel/lib/printf/vsprintf.c::vsscanf]
```c
		num++;

		if (!next)
			break;
		str = next;
```

mykernel/lib/printf/vsprintf.c:3584-3588；Blob短12 7a3786ed49c0；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L3584-L3588)

## SN164-E039

[VERIFIED mykernel/lib/printf/vsprintf.c::vsscanf]
```c
	return num;
```

mykernel/lib/printf/vsprintf.c:3591-3591；Blob短12 7a3786ed49c0；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L3591)

## SN164-E040

[VERIFIED mykernel/lib/printf/vsprintf.c::simple_strntoull]
```c
	const char *cp;
	unsigned long long result = 0ULL;
	size_t prefix_chars;
	unsigned int rv;
```

mykernel/lib/printf/vsprintf.c:55-58；Blob短12 7a3786ed49c0；行尾 LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L55-L58)

## SN164-E041

[VERIFIED mykernel/lib/printf/vsprintf.c::simple_strntoull]
```c
	cp = _parse_integer_fixup_radix(startp, &base);
	prefix_chars = cp - startp;
	if (prefix_chars < max_chars) {
		rv = _parse_integer_limit(cp, base, &result, max_chars - prefix_chars);
```

mykernel/lib/printf/vsprintf.c:60-63；Blob短12 7a3786ed49c0；行尾 LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L60-L63)

## SN164-E042

[VERIFIED mykernel/lib/printf/vsprintf.c::simple_strntoull]
```c
		cp += (rv & ~KSTRTOX_OVERFLOW);
```

mykernel/lib/printf/vsprintf.c:65-65；Blob短12 7a3786ed49c0；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L65)

## SN164-E043

[VERIFIED mykernel/lib/printf/vsprintf.c::simple_strntoull]
```c
		cp = startp + max_chars;
	}
```

mykernel/lib/printf/vsprintf.c:68-69；Blob短12 7a3786ed49c0；行尾 LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L68-L69)

## SN164-E044

[VERIFIED mykernel/lib/printf/vsprintf.c::simple_strntoull]
```c
	if (endp)
		*endp = (char *)cp;

	return result;
```

mykernel/lib/printf/vsprintf.c:71-74；Blob短12 7a3786ed49c0；行尾 LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L71-L74)

## SN164-E045

[VERIFIED mykernel/lib/printf/vsprintf.c::simple_strntoll]
```c
	if (*cp == '-' && max_chars > 0)
		return -simple_strntoull(cp + 1, max_chars - 1, endp, base);

	return simple_strntoull(cp, max_chars, endp, base);
```

mykernel/lib/printf/vsprintf.c:130-133；Blob短12 7a3786ed49c0；行尾 LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L130-L133)

## SN164-E046

[VERIFIED mykernel/lib/printf/vsprintf.c::skip_atoi]
```c
	int i = 0;

	do {
		i = i*10 + *((*s)++) - '0';
	} while (isdigit(**s));
```

mykernel/lib/printf/vsprintf.c:152-156；Blob短12 7a3786ed49c0；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L152-L156)

## SN164-E047

[VERIFIED mykernel/lib/printf/vsprintf.c::skip_atoi]
```c
	return i;
```

mykernel/lib/printf/vsprintf.c:158-158；Blob短12 7a3786ed49c0；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L158)

## SN164-E048

[VERIFIED mykernel/lib/printf/vsprintf.c::sscanf]
```c
	va_start(args, fmt);
	i = vsscanf(buf, fmt, args);
	va_end(args);

	return i;
```

mykernel/lib/printf/vsprintf.c:3606-3610；Blob短12 7a3786ed49c0；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c#L3606-L3610)

## SN164-E049

[VERIFIED mykernel/lib/digit/kstrtox.c::_parse_integer_fixup_radix]
```c
	if (*base == 0) {
		if (s[0] == '0') {
			if (_tolower(s[1]) == 'x' && isxdigit(s[2]))
				*base = 16;
```

mykernel/lib/digit/kstrtox.c:27-30；Blob短12 9c2dce912b90；行尾 LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/kstrtox.c#L27-L30)

## SN164-E050

[VERIFIED mykernel/lib/digit/kstrtox.c::_parse_integer_fixup_radix]
```c
			else
				*base = 8;
		} else
			*base = 10;
```

mykernel/lib/digit/kstrtox.c:31-34；Blob短12 9c2dce912b90；行尾 LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/kstrtox.c#L31-L34)

## SN164-E051

[VERIFIED mykernel/lib/digit/kstrtox.c::_parse_integer_fixup_radix]
```c
	if (*base == 16 && s[0] == '0' && _tolower(s[1]) == 'x')
		s += 2;
	return s;
```

mykernel/lib/digit/kstrtox.c:36-38；Blob短12 9c2dce912b90；行尾 LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/kstrtox.c#L36-L38)

## SN164-E052

[VERIFIED mykernel/lib/digit/kstrtox.c::_parse_integer_limit]
```c
	res = 0;
	rv = 0;
	while (max_chars--) {
		unsigned int c = *s;
		unsigned int lc = c | 0x20; /* don't tolower() this line */
```

mykernel/lib/digit/kstrtox.c:56-60；Blob短12 9c2dce912b90；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/kstrtox.c#L56-L60)

## SN164-E053

[VERIFIED mykernel/lib/digit/kstrtox.c::_parse_integer_limit]
```c
		if ('0' <= c && c <= '9')
			val = c - '0';
		else if ('a' <= lc && lc <= 'f')
			val = lc - 'a' + 10;
		else
```

mykernel/lib/digit/kstrtox.c:63-67；Blob短12 9c2dce912b90；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/kstrtox.c#L63-L67)

## SN164-E054

[VERIFIED mykernel/lib/digit/kstrtox.c::_parse_integer_limit]
```c
			break;
```

mykernel/lib/digit/kstrtox.c:68-68；Blob短12 9c2dce912b90；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/kstrtox.c#L68)

## SN164-E055

[VERIFIED mykernel/lib/digit/kstrtox.c::_parse_integer_limit]
```c
		if (val >= base)
			break;
```

mykernel/lib/digit/kstrtox.c:70-71；Blob短12 9c2dce912b90；行尾 LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/kstrtox.c#L70-L71)

## SN164-E056

[VERIFIED mykernel/lib/digit/kstrtox.c::_parse_integer_limit]
```c
		if (unlikely(res & (~0ull << 60))) {
			if (res > div_u64(ULLONG_MAX - val, base))
				rv |= KSTRTOX_OVERFLOW;
```

mykernel/lib/digit/kstrtox.c:76-78；Blob短12 9c2dce912b90；行尾 LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/kstrtox.c#L76-L78)

## SN164-E057

[VERIFIED mykernel/lib/digit/kstrtox.c::_parse_integer_limit]
```c
		res = res * base + val;
		rv++;
		s++;
	}
	*p = res;
```

mykernel/lib/digit/kstrtox.c:80-84；Blob短12 9c2dce912b90；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/kstrtox.c#L80-L84)

## SN164-E058

[VERIFIED mykernel/lib/digit/kstrtox.c::_parse_integer_limit]
```c
	return rv;
```

mykernel/lib/digit/kstrtox.c:85-85；Blob短12 9c2dce912b90；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/kstrtox.c#L85)

## SN164-E059

[VERIFIED mykernel/lib/string/string_helpers.c::skip_spaces]
```c
	while (isspace(*str))
		++str;
	return (char *)str;
```

mykernel/lib/string/string_helpers.c:853-855；Blob短12 413b94ed6939；行尾 LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/string/string_helpers.c#L853-L855)

## SN164-E060

[VERIFIED mykernel/include/linux/kernel/ctype.h::isdigit]
```c
		isdigit(int c) {
			return '0' <= c && c <= '9';
		}
```

mykernel/include/linux/kernel/ctype.h:44-46；Blob短12 52d748164a42；行尾 LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/ctype.h#L44-L46)

## SN164-E061

[VERIFIED mykernel/include/linux/kernel/ctype.h::_tolower]
```c
	static inline char _tolower(const char c) {
		return c | 0x20;
	}
```

mykernel/include/linux/kernel/ctype.h:68-70；Blob短12 52d748164a42；行尾 LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/ctype.h#L68-L70)

## SN164-E062

[VERIFIED mykernel/include/linux/kernel/ctype.h::_U]
```c
	#define _U	0x01	/* upper */
```

mykernel/include/linux/kernel/ctype.h:12-12；Blob短12 52d748164a42；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/ctype.h#L12)

## SN164-E063

[VERIFIED mykernel/include/linux/kernel/ctype.h::_L]
```c
	#define _L	0x02	/* lower */
```

mykernel/include/linux/kernel/ctype.h:13-13；Blob短12 52d748164a42；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/ctype.h#L13)

## SN164-E064

[VERIFIED mykernel/include/linux/kernel/ctype.h::_D]
```c
	#define _D	0x04	/* digit */
```

mykernel/include/linux/kernel/ctype.h:14-14；Blob短12 52d748164a42；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/ctype.h#L14)

## SN164-E065

[VERIFIED mykernel/include/linux/kernel/ctype.h::_C]
```c
	#define _C	0x08	/* cntrl */
```

mykernel/include/linux/kernel/ctype.h:15-15；Blob短12 52d748164a42；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/ctype.h#L15)

## SN164-E066

[VERIFIED mykernel/include/linux/kernel/ctype.h::_P]
```c
	#define _P	0x10	/* punct */
```

mykernel/include/linux/kernel/ctype.h:16-16；Blob短12 52d748164a42；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/ctype.h#L16)

## SN164-E067

[VERIFIED mykernel/include/linux/kernel/ctype.h::_S]
```c
	#define _S	0x20	/* white space (space/lf/tab) */
```

mykernel/include/linux/kernel/ctype.h:17-17；Blob短12 52d748164a42；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/ctype.h#L17)

## SN164-E068

[VERIFIED mykernel/include/linux/kernel/ctype.h::_X]
```c
	#define _X	0x40	/* hex digit */
```

mykernel/include/linux/kernel/ctype.h:18-18；Blob短12 52d748164a42；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/ctype.h#L18)

## SN164-E069

[VERIFIED mykernel/include/linux/kernel/ctype.h::_SP]
```c
	#define _SP	0x80	/* hard space (0x20) */
```

mykernel/include/linux/kernel/ctype.h:19-19；Blob短12 52d748164a42；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/ctype.h#L19)

## SN164-E070

[VERIFIED mykernel/include/linux/kernel/ctype.h::__ismask]
```c
	#define __ismask(x) (_ctype[(int)(unsigned char)(x)])
```

mykernel/include/linux/kernel/ctype.h:23-23；Blob短12 52d748164a42；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/ctype.h#L23)

## SN164-E071

[VERIFIED mykernel/include/linux/kernel/ctype.h::isspace]
```c
	#define isspace(c)	((__ismask(c)&(_S)) != 0)
```

mykernel/include/linux/kernel/ctype.h:33-33；Blob短12 52d748164a42；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/ctype.h#L33)

## SN164-E072

[VERIFIED mykernel/include/linux/kernel/ctype.h::isxdigit]
```c
	#define isxdigit(c)	((__ismask(c)&(_D|_X)) != 0)
```

mykernel/include/linux/kernel/ctype.h:35-35；Blob短12 52d748164a42；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/ctype.h#L35)

## SN164-E073

[VERIFIED mykernel/lib/kstrtox.h::KSTRTOX_OVERFLOW]
```c
	#define KSTRTOX_OVERFLOW	(1U << 31)
```

mykernel/lib/kstrtox.h:5-5；Blob短12 f8810320d4b6；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/kstrtox.h#L5)

## SN164-E074

[VERIFIED mykernel/include/linux/kernel/limits.h::INT_MAX]
```c
	#define INT_MAX			((int)(~0U >> 1))
```

mykernel/include/linux/kernel/limits.h:30-30；Blob短12 6cf9b01e4068；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/limits.h#L30)

## SN164-E075

[VERIFIED mykernel/include/linux/lib/stdarg.h::va_arg]
```c
	#define va_arg(v, T)	__builtin_va_arg(v, T)
```

mykernel/include/linux/lib/stdarg.h:8-8；Blob短12 9a5ad455ce16；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/lib/stdarg.h#L8)

## SN164-E076

[VERIFIED mykernel/include/linux/compiler/compiler.h::unlikely]
```c
# define unlikely(x)	__builtin_expect(!!(x), 0)
```

mykernel/include/linux/compiler/compiler.h:77-77；Blob短12 776d8cf51de2；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/compiler/compiler.h#L77)

## SN164-E077

[VERIFIED mykernel/include/linux/compiler/compiler_attributes.h::fallthrough]
```c
# define fallthrough                    __attribute__((__fallthrough__))
```

mykernel/include/linux/compiler/compiler_attributes.h:208-208；Blob短12 84864767a56a；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/compiler/compiler_attributes.h#L208)

## SN164-E078

[VERIFIED mykernel/include/linux/compiler/compiler_attributes.h::fallthrough]
```c
# define fallthrough                    do {} while (0)  /* fallthrough */
```

mykernel/include/linux/compiler/compiler_attributes.h:210-210；Blob短12 84864767a56a；行尾 LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/compiler/compiler_attributes.h#L210)

## SN164-E079

[VERIFIED mykernel/scripts/options_flags.cmake::CMAKE_C_FLAGS]
```cmake
set(CMAKE_C_FLAGS
	"${CMAKE_C_FLAGS} ${RELEASE_FLAG} \
	-m64 -mcmodel=kernel -fno-pie -fno-pic \
	-ffreestanding -nostartfiles \
	-nostdinc -nostdlib \
```

mykernel/scripts/options_flags.cmake:39-43；Blob短12 6019436417ad；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L39-L43)

## SN164-E080

[VERIFIED mykernel/scripts/options_flags.cmake::CMAKE_C_FLAGS]
```cmake
	-fdata-sections -ffunction-sections \
	-ggdb \
	-mabi=sysv \
	-mno-red-zone \
")
```

mykernel/scripts/options_flags.cmake:47-51；Blob短12 6019436417ad；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L47-L51)

## SN164-E081

[VERIFIED mykernel/scripts/options_flags.cmake::CMAKE_C_FLAGS]
```cmake
set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} ${UNUSED_MACRO} \
	-D__KERNEL__ \
	-D__x86_64__ \
	-DCONFIG_FLATMEM -DCONFIG_NR_CPUS=256 \
	-DCONFIG_64BIT -DCONFIG_PHYS_ADDR_T_64BIT \
```

mykernel/scripts/options_flags.cmake:58-62；Blob短12 6019436417ad；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L58-L62)

## SN164-E082

[VERIFIED mykernel/scripts/options_flags.cmake::CMAKE_C_FLAGS]
```cmake
	-DCONFIG_ZONE_DMA -DCONFIG_ZONE_DMA32 \
	-DCONFIG_SLUB \
	-DCONFIG_ARCH_HAS_SYSCALL_WRAPPER \
	-DCONFIG_BUG \
	-DGRUB2_BOOTUP_SUPPORT \
```

mykernel/scripts/options_flags.cmake:63-67；Blob短12 6019436417ad；行尾 LF,LF,LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L63-L67)

## SN164-E083

[VERIFIED mykernel/scripts/options_flags.cmake::CMAKE_C_FLAGS]
```cmake
	-DCONFIG_HYPERVISOR_GUEST \
	-DCONFIG_KVM_GUEST \
")
```

mykernel/scripts/options_flags.cmake:68-70；Blob短12 6019436417ad；行尾 LF,LF,LF。[固定定位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L68-L70)

## 普通读取索引（不计P6）

|路径|Blob短12|字节/LF/物理行|实读范围|
|---|---|---|---|
|[mykernel/lib/printf/vsprintf.c](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/printf/vsprintf.c)|7a3786ed49c0|92585/3612/3612|1–170,3322–3611|
|[mykernel/lib/digit/kstrtox.c](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/digit/kstrtox.c)|9c2dce912b90|11275/424/424|1–136|
|[mykernel/lib/kstrtox.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/kstrtox.h)|f8810320d4b6|415/12/12|全文|
|[mykernel/include/linux/lib/kstrtox.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/lib/kstrtox.h)|ab2e76a8f634|7252/155/155|全文|
|[mykernel/lib/string/string_helpers.c](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/string/string_helpers.c)|413b94ed6939|27216/1030/1030|1–40,851–857|
|[mykernel/include/linux/kernel/ctype.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/ctype.h)|52d748164a42|1990/77/77|全文|
|[mykernel/lib/ctype.c](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/ctype.c)|cc61818186e2|1392/35/35|全文|
|[mykernel/include/linux/kernel/limits.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/limits.h)|6cf9b01e4068|1237/40/41|全文|
|[mykernel/include/linux/lib/stdarg.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/lib/stdarg.h)|9a5ad455ce16|319/11/11|全文|
|[mykernel/include/linux/compiler/compiler.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/compiler/compiler.h)|776d8cf51de2|7840/248/248|1–80|
|[mykernel/include/linux/compiler/compiler_attributes.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/compiler/compiler_attributes.h)|84864767a56a|15066/381/381|1–32,197–211|
|[mykernel/scripts/options_flags.cmake](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake)|6019436417ad|2658/84/85|全文|
|[mykernel/debug/panic.c](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/debug/panic.c)|2e9d5b195559|6472/213/214|全文（分支金丝雀）|

_ctype L11–35 全256表项实际解析；每次查表索引、值、行见facts。_parse_integer L88–91、_kstrtoull L93–111、kstrtoull L128–133、simple_strtoull/toll只辨别；声明/EXPORT/guard/表不计正式窗。limits L41、options L85、panic L214 EOF NONE普通定位。选项非实际构建；ABI、宏展开、链接未知。
