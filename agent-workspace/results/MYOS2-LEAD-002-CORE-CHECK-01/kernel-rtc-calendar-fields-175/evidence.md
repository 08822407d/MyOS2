---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-RTC-CALENDAR-FIELDS-175
record_type: rtc_calendar_fields_evidence
evidence_class: 在定义内的固定引文、普通定位、历史字段和静态回读
produced_by: gpt-6.2-sol
model_per_owner: gpt-6.2-sol / max
date: '2026-12-02'
date_timezone: Asia/Shanghai
base_snapshot: time（分支名）
phase: 2
source_pin_short12: a039d9803ade
lead_release_short12: 1f892c961e2c
exec_parent_short12: b1399c949365
direct_master_short12: e8e60cd19540
authored_by: MYOS2-LEAD-002-CODEX-EXEC-35
author_instance_id: 01a235ba-0fb1-7d93-a5eb-d3a5dfae9a76
author_agent_path: /root/author_175
publisher_designated: MYOS2-A-X14
client_selected_effort: max
actual_backend_model: UNATTESTED
actual_reasoning_effort: UNATTESTED
backend_attestation: UNATTESTED
read_channel: 隔离副本的固定本地 Git 对象。本人采集的 Git/GitHub CLI 只读 API 原页及 174 留存 API 原件
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/245-kernel-rtc-calendar-fields-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-endian-arith-arrays-173/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-endian-arith-arrays-173/kernel-endian-arith-arrays-paths.dot
- agent-workspace/lead/MYOS2-LEAD-002/148-user-rtc-wall-clock-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PACKED-BCD-174-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-USER-SHELL-DATETIME-FORMAT-129-review.md
- agent-workspace/tasks/00-gpt-task-protocol-v2.md
- mykernel/debug/panic.c
- mykernel/drivers/rtc/lib.c
- mykernel/include/linux/kernel/asm-generic/int-ll64.h
- mykernel/include/linux/kernel/bcd.h
- mykernel/include/linux/kernel/kernel.h
- mykernel/include/linux/kernel/math64.h
- mykernel/include/linux/kernel/rtc.h
- mykernel/include/linux/kernel/time_type_declaration.h
- mykernel/include/linux/kernel/types.h
- mykernel/include/uapi/asm-generic/int-ll64.h
- mykernel/include/uapi/linux/rtc.h
- mykernel/lib/bcd.c
- mykernel/scripts/options_flags.cmake
- mykernel/time/time_type_declaration.h
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/facts-and-boundaries.yaml
- agent-workspace/lead/MYOS2-LEAD-002/244-kernel-packed-bcd-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-USER-RTC-WALL-CLOCK-104-review.md
- agent-workspace/conventions.md
input_identities:
- path: agent-workspace/lead/MYOS2-LEAD-002/245-kernel-rtc-calendar-fields-contract.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: 1f892c961e2c
  blob_short12: 84a88ebb67ff
  source_eof_lines: 255
- path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-endian-arith-arrays-173/facts-and-boundaries.yaml
  branch: claude/dazzling-cori-q0dnyt
  commit_short12: 1cd9d0d67812
  blob_short12: 67436182e088
  source_eof_lines: 6482
- path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-endian-arith-arrays-173/kernel-endian-arith-arrays-paths.dot
  branch: claude/dazzling-cori-q0dnyt
  commit_short12: 1cd9d0d67812
  blob_short12: eccc04d24dc0
  source_eof_lines: 398
- path: agent-workspace/lead/MYOS2-LEAD-002/148-user-rtc-wall-clock-contract.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: 1f892c961e2c
  blob_short12: 6c46cca7c91f
  source_eof_lines: 150
- path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PACKED-BCD-174-review.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: 1f892c961e2c
  blob_short12: 0adca1c82aec
  source_eof_lines: 413
- path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-USER-SHELL-DATETIME-FORMAT-129-review.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: 1f892c961e2c
  blob_short12: 0efb1b0ae64b
  source_eof_lines: 74
- path: agent-workspace/tasks/00-gpt-task-protocol-v2.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: 1f892c961e2c
  blob_short12: ebb0e304cf48
  source_eof_lines: 117
- path: mykernel/debug/panic.c
  branch: time
  commit_short12: a039d9803ade
  blob_short12: 2e9d5b195559
  source_eof_lines: 214
- path: mykernel/drivers/rtc/lib.c
  branch: time
  commit_short12: a039d9803ade
  blob_short12: 7403f071caae
  source_eof_lines: 200
- path: mykernel/include/linux/kernel/asm-generic/int-ll64.h
  branch: time
  commit_short12: a039d9803ade
  blob_short12: 101d49bbd30f
  source_eof_lines: 42
- path: mykernel/include/linux/kernel/bcd.h
  branch: time
  commit_short12: a039d9803ade
  blob_short12: bd6628b4b74c
  source_eof_lines: 26
- path: mykernel/include/linux/kernel/kernel.h
  branch: time
  commit_short12: a039d9803ade
  blob_short12: 427f61c87a95
  source_eof_lines: 510
- path: mykernel/include/linux/kernel/math64.h
  branch: time
  commit_short12: a039d9803ade
  blob_short12: 597ff38492e5
  source_eof_lines: 319
- path: mykernel/include/linux/kernel/rtc.h
  branch: time
  commit_short12: a039d9803ade
  blob_short12: 3a509442e3e7
  source_eof_lines: 264
- path: mykernel/include/linux/kernel/time_type_declaration.h
  branch: time
  commit_short12: a039d9803ade
  blob_short12: d00774717c6c
  source_eof_lines: 1
- path: mykernel/include/linux/kernel/types.h
  branch: time
  commit_short12: a039d9803ade
  blob_short12: ef531baa8317
  source_eof_lines: 241
- path: mykernel/include/uapi/asm-generic/int-ll64.h
  branch: time
  commit_short12: a039d9803ade
  blob_short12: 14802a5ae5f4
  source_eof_lines: 39
- path: mykernel/include/uapi/linux/rtc.h
  branch: time
  commit_short12: a039d9803ade
  blob_short12: 193dee902701
  source_eof_lines: 152
- path: mykernel/lib/bcd.c
  branch: time
  commit_short12: a039d9803ade
  blob_short12: 34d7c90a9361
  source_eof_lines: 11
- path: mykernel/scripts/options_flags.cmake
  branch: time
  commit_short12: a039d9803ade
  blob_short12: 6019436417ad
  source_eof_lines: 85
- path: mykernel/time/time_type_declaration.h
  branch: time
  commit_short12: a039d9803ade
  blob_short12: 6e3f96d148ec
  source_eof_lines: 41
- path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/MANIFEST.md
  branch: claude/dazzling-cori-q0dnyt
  commit_short12: b1399c949365
  blob_short12: 9b070f41adbf
  source_eof_lines: 271
- path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/deferred-findings.yaml
  branch: claude/dazzling-cori-q0dnyt
  commit_short12: b1399c949365
  blob_short12: c81b9a45724b
  source_eof_lines: 84
- path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/evidence.md
  branch: claude/dazzling-cori-q0dnyt
  commit_short12: b1399c949365
  blob_short12: f72e71770127
  source_eof_lines: 481
- path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/facts-and-boundaries.yaml
  branch: claude/dazzling-cori-q0dnyt
  commit_short12: b1399c949365
  blob_short12: f5d096a1b3f5
  source_eof_lines: 3084
- path: agent-workspace/lead/MYOS2-LEAD-002/244-kernel-packed-bcd-contract.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: cdd563294349
  blob_short12: 9b289dcf8025
  source_eof_lines: 70
- path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173-review.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: cdd563294349
  blob_short12: a4396779acd4
  source_eof_lines: 287
- path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-USER-RTC-WALL-CLOCK-104-review.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: cdd563294349
  blob_short12: f50c9a10ec95
  source_eof_lines: 155
- path: agent-workspace/conventions.md
  branch: master
  commit_short12: e8e60cd19540
  blob_short12: ca21465d1319
  source_eof_lines: 63
- path: mykernel/debug/panic.c
  branch: master
  commit_short12: e8e60cd19540
  blob_short12: a66882bf491d
  source_eof_lines: 214
- path: mykernel/scripts/options_flags.cmake
  branch: master
  commit_short12: e8e60cd19540
  blob_short12: 69f129d529fe
  source_eof_lines: 79
branch_canary_ref:
  O15: MyOS2:175:O15
  O16: MyOS2:175:O16
  O17: MyOS2:175:O17
  O18: MyOS2:175:O18
status: final
open_questions:
- R174-01 补录由 175 独审判定、X14 采纳。
- 实际 C 工具链对余数指针形参的诊断、接受状态和产物待证。
- 真实 RTC、时区、负秒和全域年代映射在此包模型之外。
full_local_P9: NOT_RUN
runtime: NOT_RUN
---

# 固定引文、逐件来源与 R174-01

先读 245 号合同的强制窗表，再取原定义及其物理行。定义与引用行按 Git Blob 原始字节回取。所有定位使用 `MyOS2:批号:ID`，例如本批 `MyOS2:175:E01` 和历史 `MyOS2:174:E01` 指不同的窗。路径、类型、行界和原窗同步载于 [结构化事实](facts-and-boundaries.yaml)。

## 175 年历分析的十六个正式窗

### MyOS2:175:E01

通过指针存入有符号余数，再返回有符号整日商。

固定 time@a039d9803ade，Blob `597ff38492e5`。完整定义 L55–59，定义原文 SHA-256 短12 `ebbac2b5b39f`。引文 L57–58、64 B、2 LF、4 TAB、2 个行首 TAB 行、SHA-256 短12 `63c976b2892e`。

[VERIFIED mykernel/include/linux/kernel/math64.h::div_s64_rem]
```c
		*remainder = dividend % divisor;
		return dividend / divisor;
```

### MyOS2:175:E02

商进入 days，余数写入 secs 所在位置，星期用整日加四后模七。

固定 time@a039d9803ade，Blob `7403f071caae`。完整定义 L55–144，定义原文 SHA-256 短12 `cc6203e3613e`。引文 L66–69、123 B、4 LF、3 TAB、3 个行首 TAB 行、SHA-256 短12 `384d22c06aea`。

[VERIFIED mykernel/drivers/rtc/lib.c::rtc_time64_to_tm]
```c
	days = div_s64_rem(time, 86400, &secs);

	/* day of the week, 1970-01-01 was a Thursday */
	tm->tm_wday = (days + 4) % 7;
```

### MyOS2:175:E03

初始日内秒供小时除法，扣除整小时后供分钟和秒。

固定 time@a039d9803ade，Blob `7403f071caae`。完整定义 L55–144，定义原文 SHA-256 短12 `cc6203e3613e`。引文 L138–141、120 B、4 LF、4 TAB、4 个行首 TAB 行、SHA-256 短12 `1874f1522aef`。

[VERIFIED mykernel/drivers/rtc/lib.c::rtc_time64_to_tm]
```c
	tm->tm_hour = secs / 3600;
	secs -= tm->tm_hour * 3600;
	tm->tm_min = secs / 60;
	tm->tm_sec = secs - tm->tm_min * 60;
```

### MyOS2:175:E04

历元整日加偏移，第一项 u32tmp 确定世纪、世纪内日。

固定 time@a039d9803ade，Blob `7403f071caae`。完整定义 L55–144，定义原文 SHA-256 短12 `cc6203e3613e`。引文 L99–103、131 B、5 LF、14 TAB、4 个行首 TAB 行、SHA-256 短12 `ab9b9a35877e`。

[VERIFIED mykernel/drivers/rtc/lib.c::rtc_time64_to_tm]
```c
	udays			= ((u32) days) + 719468;

	u32tmp			= 4 * udays + 3;
	century			= u32tmp / 146097;
	day_of_century	= u32tmp % 146097 / 4;
```

### MyOS2:175:E05

第二项 u32tmp 经宽乘积，高半取世纪内年，低半经两次整除取三月起算日。

固定 time@a039d9803ade，Blob `7403f071caae`。完整定义 L55–144，定义原文 SHA-256 短12 `cc6203e3613e`。引文 L105–108、164 B、4 LF、13 TAB、4 个行首 TAB 行、SHA-256 短12 `c8cec7d8387e`。

[VERIFIED mykernel/drivers/rtc/lib.c::rtc_time64_to_tm]
```c
	u32tmp			= 4 * day_of_century + 3;
	u64tmp			= 2939745ULL * u32tmp;
	year_of_century	= upper_32_bits(u64tmp);
	day_of_year		= lower_32_bits(u64tmp) / 2939745 / 4;
```

### MyOS2:175:E06

对无符号宽值连续右移十六位两次，再收为 u32。

固定 time@a039d9803ade，Blob `427f61c87a95`。完整定义 L77–77，定义原文 SHA-256 短12 `367f4b09945a`。引文 L77–77、53 B、1 LF、1 TAB、1 个行首 TAB 行、SHA-256 短12 `367f4b09945a`。

[VERIFIED mykernel/include/linux/kernel/kernel.h::upper_32_bits]
```c
	#define upper_32_bits(n) ((u32)(((n) >> 16) >> 16))
```

### MyOS2:175:E07

用低 32 位掩码取得供日序整除的余量，再收为 u32。

固定 time@a039d9803ade，Blob `427f61c87a95`。完整定义 L83–83，定义原文 SHA-256 短12 `f3e08b8fbaef`。引文 L83–83、52 B、1 LF、1 TAB、1 个行首 TAB 行、SHA-256 短12 `f3e08b8fbaef`。

[VERIFIED mykernel/include/linux/kernel/kernel.h::lower_32_bits]
```c
	#define lower_32_bits(n) ((u32)((n) & 0xffffffff))
```

### MyOS2:175:E08

计算年由世纪与世纪内年合成。世纪内年非零时查该年四年周期，零时查世纪号四年周期。

固定 time@a039d9803ade，Blob `7403f071caae`。完整定义 L55–144，定义原文 SHA-256 短12 `cc6203e3613e`。引文 L110–112、133 B、3 LF、12 TAB、3 个行首 TAB 行、SHA-256 短12 `b7e1d253ccb8`。

[VERIFIED mykernel/drivers/rtc/lib.c::rtc_time64_to_tm]
```c
	year			= 100 * century + year_of_century;
	is_leap_year	= year_of_century != 0 ?
						year_of_century % 4 == 0 : century % 4 == 0;
```

### MyOS2:175:E09

第三项 u32tmp 的右移结果给计算月。低 16 位除以 2141 给零起月内日。

固定 time@a039d9803ade，Blob `7403f071caae`。完整定义 L55–144，定义原文 SHA-256 短12 `cc6203e3613e`。引文 L114–116、99 B、3 LF、13 TAB、3 个行首 TAB 行、SHA-256 短12 `051ed78aa825`。

[VERIFIED mykernel/drivers/rtc/lib.c::rtc_time64_to_tm]
```c
	u32tmp			= 2141 * day_of_year + 132377;
	month			= u32tmp >> 16;
	day				= ((u16) u32tmp) / 2141;
```

### MyOS2:175:E10

三月起算日达到 306 才走一二月重标路径。

固定 time@a039d9803ade，Blob `7403f071caae`。完整定义 L55–144，定义原文 SHA-256 短12 `cc6203e3613e`。引文 L122–122、37 B、1 LF、2 TAB、1 个行首 TAB 行、SHA-256 短12 `9ba624f9ed61`。

[VERIFIED mykernel/drivers/rtc/lib.c::rtc_time64_to_tm]
```c
	is_Jan_or_Feb	= day_of_year >= 306;
```

### MyOS2:175:E11

守卫真时年份加一、月份减十二。月内日两支都加一。

固定 time@a039d9803ade，Blob `7403f071caae`。完整定义 L55–144，定义原文 SHA-256 短12 `cc6203e3613e`。引文 L125–127、98 B、3 LF、13 TAB、3 个行首 TAB 行、SHA-256 短12 `f31434339d45`。

[VERIFIED mykernel/drivers/rtc/lib.c::rtc_time64_to_tm]
```c
	year			= year + is_Jan_or_Feb;
	month			= is_Jan_or_Feb ? month - 12 : month;
	day				= day + 1;
```

### MyOS2:175:E12

自然年零起日序在一二月减 306，三月至十二月加当年一、二月天数。

固定 time@a039d9803ade，Blob `7403f071caae`。完整定义 L55–144，定义原文 SHA-256 短12 `cc6203e3613e`。引文 L129–130、96 B、2 LF、9 TAB、2 个行首 TAB 行、SHA-256 短12 `777df7a8cbe7`。

[VERIFIED mykernel/drivers/rtc/lib.c::rtc_time64_to_tm]
```c
	day_of_year		= is_Jan_or_Feb ?
						day_of_year - 306 : day_of_year + 31 + 28 + is_leap_year;
```

### MyOS2:175:E13

四次字段赋值采用年减 1900、零起月、一基月内日、一基年内日。

固定 time@a039d9803ade，Blob `7403f071caae`。完整定义 L55–144，定义原文 SHA-256 短12 `cc6203e3613e`。引文 L133–136、127 B、4 LF、8 TAB、4 个行首 TAB 行、SHA-256 短12 `1fc4dc60a2b9`。

[VERIFIED mykernel/drivers/rtc/lib.c::rtc_time64_to_tm]
```c
	tm->tm_year	= (int) (year - 1900);
	tm->tm_mon	= (int) month;
	tm->tm_mday	= (int) day;
	tm->tm_yday	= (int) day_of_year + 1;
```

### MyOS2:175:E14

tm_isdst 直接赋整数 0。

固定 time@a039d9803ade，Blob `7403f071caae`。完整定义 L55–144，定义原文 SHA-256 短12 `cc6203e3613e`。引文 L143–143、19 B、1 LF、1 TAB、1 个行首 TAB 行、SHA-256 短12 `e5af493b041e`。

[VERIFIED mykernel/drivers/rtc/lib.c::rtc_time64_to_tm]
```c
	tm->tm_isdst = 0;
```

### MyOS2:175:E15

用同名独立函数的闰年结果与零起月份选行、选列，加一基月内日减一。

固定 time@a039d9803ade，Blob `7403f071caae`。完整定义 L42–45，定义原文 SHA-256 短12 `4a4e862f809e`。引文 L44–44、56 B、1 LF、1 TAB、1 个行首 TAB 行、SHA-256 短12 `152675f05076`。

[VERIFIED mykernel/drivers/rtc/lib.c::rtc_year_days]
```c
	return rtc_ydays[is_leap_year(year)][month] + day - 1;
```

### MyOS2:175:E16

公历规则为四的倍数但排除普通世纪年，四百的倍数例外。

固定 time@a039d9803ade，Blob `3a509442e3e7`。完整定义 L223–225，定义原文 SHA-256 短12 `6c2423a7e614`。引文 L224–224、57 B、1 LF、2 TAB、1 个行首 TAB 行、SHA-256 短12 `f40e00b591cc`。

[VERIFIED mykernel/include/linux/kernel/rtc.h::is_leap_year]
```c
		return (!(year % 4) && (year % 100)) || !(year % 400);
```


## 普通定位

| 定位 | 分支 @ 短提交 | 完整路径与符号 | Blob | 原行 | 作用 |
| --- | --- | --- | --- | --- | --- |
| MyOS2:175:O01 | time@a039d9803ade | `mykernel/drivers/rtc/lib.c::rtc_time64_to_tm` | 7403f071caae | 55–63 | 签名与局部对象实际类型 |
| MyOS2:175:O02 | time@a039d9803ade | `mykernel/include/linux/kernel/math64.h::div_s64_rem` | 597ff38492e5 | 55–56 | 返回与余数指针签名 |
| MyOS2:175:O03 | time@a039d9803ade | `mykernel/drivers/rtc/lib.c::rtc_days_in_month` | 7403f071caae | 19–21 | 月长初值 |
| MyOS2:175:O04 | time@a039d9803ade | `mykernel/drivers/rtc/lib.c::rtc_ydays` | 7403f071caae | 23–28 | 正常年与闰年两套月前缀 |
| MyOS2:175:O05 | time@a039d9803ade | `mykernel/include/linux/kernel/rtc.h::rtc_year_days / rtc_time64_to_tm` | 3a509442e3e7 | 16–26 | 入口声明及头文件连接 |
| MyOS2:175:O06 | time@a039d9803ade | `mykernel/include/uapi/linux/rtc.h::rtc_time_s` | 193dee902701 | 25–35 | 九个 int 字段与别名 |
| MyOS2:175:O07 | time@a039d9803ade | `mykernel/include/linux/kernel/time_type_declaration.h::time_type_declaration.h` | d00774717c6c | 1–1 | 声明头转引 |
| MyOS2:175:O08 | time@a039d9803ade | `mykernel/time/time_type_declaration.h::time64_t` | 6e3f96d148ec | 4–11 | time64_t 的实际别名 |
| MyOS2:175:O09 | time@a039d9803ade | `mykernel/include/linux/kernel/asm-generic/int-ll64.h::u16/u32/u64/s32/s64` | 101d49bbd30f | 11–21 | 内核与 UAPI 的别名对应 |
| MyOS2:175:O10 | time@a039d9803ade | `mykernel/include/uapi/asm-generic/int-ll64.h::__u16/__u32/__u64/__s32/__s64` | 14802a5ae5f4 | 14–35 | 定宽类型所用的基础整数类型 |
| MyOS2:175:O11 | time@a039d9803ade | `mykernel/include/linux/kernel/types.h::bool` | ef531baa8317 | 46–46 | 局部与函数返回所用布尔类型 |
| MyOS2:175:O12 | time@a039d9803ade | `mykernel/drivers/rtc/lib.c::rtc_month_days` | 7403f071caae | 33–36 | 既有月长助手按二月和闰年决定是否加一 |
| MyOS2:175:O13 | time@a039d9803ade | `mykernel/drivers/rtc/lib.c::rtc_time64_to_tm` | 7403f071caae | 48–54 | 源码接口的正秒输入与输出对象描述 |
| MyOS2:175:O14 | master@e8e60cd19540 | `agent-workspace/conventions.md::写入公约 §1 第 2 条` | ca21465d1319 | 6–6 | 启动原句 |
| MyOS2:175:O15 | time@a039d9803ade | `mykernel/scripts/options_flags.cmake::CMAKE_C_FLAGS` | 6019436417ad | 41–41 | time 选项指纹 |
| MyOS2:175:O16 | master@e8e60cd19540 | `mykernel/scripts/options_flags.cmake::CMAKE_C_FLAGS` | 69f129d529fe | 40–40 | master 选项指纹 |
| MyOS2:175:O17 | time@a039d9803ade | `mykernel/debug/panic.c::panic` | 2e9d5b195559 | 79–79 | time panic 指纹 |
| MyOS2:175:O18 | master@e8e60cd19540 | `mykernel/debug/panic.c::panic` | a66882bf491d | 79–79 | master panic 指纹 |
| MyOS2:175:O19 | agent/MYOS2-LEAD-002@1f892c961e2c | `agent-workspace/lead/MYOS2-LEAD-002/148-user-rtc-wall-clock-contract.md::RTC 方向与有界历法` | 6c46cca7c91f | 119–119 | 历史正向链与反向接口的界限 |
| MyOS2:175:O20 | agent/MYOS2-LEAD-002@cdd563294349 | `agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-USER-RTC-WALL-CLOCK-104-review.md::可以消费的源码结论` | f50c9a10ec95 | 55–61 | 设备字段到秒数的历史裁定 |
| MyOS2:175:O21 | agent/MYOS2-LEAD-002@1f892c961e2c | `agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-USER-SHELL-DATETIME-FORMAT-129-review.md::日期文本与微秒` | 0efb1b0ae64b | 49–53 | 用户层日期打印的既有范围 |

O01 的 `unsigned int secs` 和 O02 的 `s32 *remainder` 分别是调用者与被调用者的声明。O09–O10 追到 `s32` 经 `__s32` 即 `signed int`，O07–O10 追到 `time64_t` 的有符号类型。固定类型文本支撑接口差异，题设的数学余数支撑十例字段，真实工具链诊断留待证。O04 的两行十三列原值可与事实件解码文本和月份累计对读。

## R174-01 的原件与独取检验

固定原件 `exec@b1399c949365`，Git Blob `c81b9a45724b`、SHA-256 短12 `398b6196d06c`，3,411 B、84 LF。本人比较 Git 固定对象、同头隔离副本及下列留存原始 API 对象三路解码字节。旧 facts、evidence、MANIFEST 的 Git Blob 分别为 `f5d096a1b3f5`、`f72e71770127`、`9b070f41adbf`。同次发表的 174 主审限定勘误范围。 [旧待证清单](https://github.com/08822407d/MyOS2/blob/b1399c949365/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/deferred-findings.yaml#L22-L67) · [174 主审](https://github.com/08822407d/MyOS2/blob/1f892c961e2c/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PACKED-BCD-174-review.md)

| 取回通道 | 原页证据相对隔离根 | 原页摘要短12 | 解码字节 |
| --- | --- | --- | --- |
| fixed_commit_contents | `snapshots/window-174-178/round-174/after-exec/objects/fixed-4.json` | aa879e4a5bb4 | MATCH |
| active_exec_contents_at_174 | `snapshots/window-174-178/round-174/after-exec/objects/active-4.json` | 32c41c1dadbd | MATCH |
| git_blob_api | `snapshots/window-174-178/round-174/after-exec/objects/blob-4.json` | 32bc53b1a149 | MATCH |

| 原行或新增依据 | 分支 @ 短提交 | 路径 | 短 Blob |
| --- | --- | --- | --- |
| L23 | agent/MYOS2-LEAD-002@cdd563294349 | `agent-workspace/lead/MYOS2-LEAD-002/244-kernel-packed-bcd-contract.md` | 9b289dcf8025 |
| L24 | agent/MYOS2-LEAD-002@cdd563294349 | `agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173-review.md` | a4396779acd4 |
| L25 | claude/dazzling-cori-q0dnyt@1cd9d0d67812 | `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-endian-arith-arrays-173/facts-and-boundaries.yaml` | 67436182e088 |
| L26 | claude/dazzling-cori-q0dnyt@1cd9d0d67812 | `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-endian-arith-arrays-173/kernel-endian-arith-arrays-paths.dot` | eccc04d24dc0 |
| L27 | time@a039d9803ade | `mykernel/include/linux/kernel/bcd.h` | bd6628b4b74c |
| L28 | time@a039d9803ade | `mykernel/lib/bcd.c` | 34d7c90a9361 |
| L29 | agent/MYOS2-LEAD-002@cdd563294349 | `agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-USER-RTC-WALL-CLOCK-104-review.md` | f50c9a10ec95 |
| MyOS2:174:O05 | time@a039d9803ade | `mykernel/include/linux/kernel/asm-generic/int-ll64.h` | 101d49bbd30f |
| MyOS2:174:O06 | time@a039d9803ade | `mykernel/include/uapi/asm-generic/int-ll64.h` | 14802a5ae5f4 |

上表也在 [175 待证清单](deferred-findings.yaml)的 `effective_inputs_read_174` 逐项给出。已有 173 facts L4696 首行和 DOT L308 是旧来源列项的对读点，173 主审 L244–269 保存由来。244 记载 174 的工作范围，104 主审 L55–61 支撑旧 U174-02 的设备边界。BCD 头及实现给出原候选入口和库公式。

| 旧定位 | 固定源码 | 旧事实起行／旧证据引文行 | 字节／LF／TAB | 首行空 |
| --- | --- | --- | --- | --- |
| MyOS2:174:E01 | `mykernel/include/linux/kernel/bcd.h::bcd2bin` L8–9 | L2428／L58–59 | 77／2／11 | 否 |
| MyOS2:174:E02 | `mykernel/include/linux/kernel/bcd.h::bin2bcd` L13–14 | L2448／L70–71 | 77／2／11 | 否 |
| MyOS2:174:O05 | `mykernel/include/linux/kernel/asm-generic/int-ll64.h::u8` L11–15 | L2641／L181–185 | 100／5／7 | 否 |
| MyOS2:174:O06 | `mykernel/include/uapi/asm-generic/int-ll64.h::__u8` L19–21 | L2658／L195–197 | 60／3／7 | 是 |

实际引用见旧待证件 L54–61 和旧 facts L3055–3062。两份类型头同时出现在旧 MANIFEST L259–260。旧 facts 解码、旧证据正文的围栏原始字节与固定源码分别相等。E01/E02 各读整段宏确认边界。四窗尾 LF 均保留，O06 另含首空行，合计 314 B、12 LF、36 TAB。四项历史引文另账。

独取检验从最终序列化的 175 待证 YAML 读取 `corrections_174`。按其中 `supersedes` 及固定提交重取旧件，再核原七项同序、后两项恰为类型头、四个定位依其完整路径／符号／物理行分别回到固定 Blob、两条 U174 的全部原字段值原样沿用。原件身份与三份留存 API 比较一致。作者已提交补录，判闭待 175 独审和 X14 采纳。

## 逐件序列化复核

| 文件 | P1 命中 | 正式窗 | 回读范围 |
| --- | --- | --- | --- |
| MANIFEST.md | 0 | 0 | 来源头、启动原句、双分支指纹、本人 G00 及读账 |
| kernel-rtc-calendar-fields.md | 0 | 0 | 十例三专题、六例计算差量、R174-01 入口 |
| facts-and-boundaries.yaml | 0 | 0 | 十例九字段、六例差量、21 个普通位置、47 节点、66 边 |
| kernel-rtc-calendar-fields-paths.dot | 0 | 0 | 开头 YAML、端点、分类、守卫、定位和虚线筛选 |
| deferred-findings.yaml | 0 | 0 | 逐件来源头、旧九路及四定位独取 |
| evidence.md | 0 | 16 | 正式标签与紧邻围栏的逐窗原始字节 |

六件解析后，逐件核必备头及来源路径的固定对象身份。正式标签仅在本件。冻结内容的正式围栏和 facts 解码引文与源码逐字一致，共 1,429 B、40 LF、101 TAB。强制窗 16/16，P6 为 16/16/0。无外部结论标签。公约启动原句取直接 master L6，双侧选项和 panic 四个整行均只命中各自一侧。DOT 只作文本结构解析。完整本地 P9 和真实运行均为 `NOT_RUN`。
