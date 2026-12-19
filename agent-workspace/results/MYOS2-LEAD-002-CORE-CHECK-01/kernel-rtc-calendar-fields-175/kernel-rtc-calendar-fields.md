---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-RTC-CALENDAR-FIELDS-175
record_type: rtc_calendar_fields_analysis
evidence_class: 固定源码结构、十例有限整数结果和独立历法对照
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
- agent-workspace/lead/MYOS2-LEAD-002/148-user-rtc-wall-clock-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PACKED-BCD-174-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-USER-SHELL-DATETIME-FORMAT-129-review.md
- mykernel/debug/panic.c
- mykernel/drivers/rtc/lib.c
- mykernel/include/linux/kernel/asm-generic/int-ll64.h
- mykernel/include/linux/kernel/kernel.h
- mykernel/include/linux/kernel/math64.h
- mykernel/include/linux/kernel/rtc.h
- mykernel/include/linux/kernel/time_type_declaration.h
- mykernel/include/linux/kernel/types.h
- mykernel/include/uapi/asm-generic/int-ll64.h
- mykernel/include/uapi/linux/rtc.h
- mykernel/scripts/options_flags.cmake
- mykernel/time/time_type_declaration.h
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/deferred-findings.yaml
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-USER-RTC-WALL-CLOCK-104-review.md
input_identities:
- path: agent-workspace/lead/MYOS2-LEAD-002/245-kernel-rtc-calendar-fields-contract.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: 1f892c961e2c
  blob_short12: 84a88ebb67ff
  source_eof_lines: 255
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
- path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/deferred-findings.yaml
  branch: claude/dazzling-cori-q0dnyt
  commit_short12: b1399c949365
  blob_short12: c81b9a45724b
  source_eof_lines: 84
- path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-USER-RTC-WALL-CLOCK-104-review.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: cdd563294349
  blob_short12: f50c9a10ec95
  source_eof_lines: 155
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

# 从历元秒数得到公历字段

在十个正秒样本中，整日商决定星期和日期，日内余数决定时分秒。2000 年 2 月 29 日距当年 1 月 1 日 59 天，所以 `rtc_year_days(29, 1, 2000)` 返回 59，`tm_yday` 写入 60。

R174-01 的可独取补录见 [待证清单](deferred-findings.yaml)。原七条路径顺序保留，两份实际使用的类型头各有固定身份和定位。174 的正式裁定沿用，补录提交给 175 独审。

分析按 245 给定的正常正秒、一天 86,400 秒、周日编号 0、历元周四、公历和普通输出对象。三个专题使用同一组案例。表中的数字由固定源码的表达式和独立的公历月长／整日累计对照所得。104 追的是设备字段到秒数，129 追的是给定日期文本的打印，174 追的是 BCD 两位数值变化。 [104 正向合同](https://github.com/08822407d/MyOS2/blob/1f892c961e2c/agent-workspace/lead/MYOS2-LEAD-002/148-user-rtc-wall-clock-contract.md#L119) · [104 主审](https://github.com/08822407d/MyOS2/blob/cdd563294349/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-USER-RTC-WALL-CLOCK-104-review.md#L55-L61) · [129 主审](https://github.com/08822407d/MyOS2/blob/1f892c961e2c/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-USER-SHELL-DATETIME-FORMAT-129-review.md#L49-L53) · [174 主审](https://github.com/08822407d/MyOS2/blob/1f892c961e2c/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PACKED-BCD-174-review.md)

## A．整日、星期和日内时间

`rtc_time64_to_tm(time64_t time, rtc_time_s *tm)` 返回 `void`。`div_s64_rem(s64 dividend, s32 divisor, s32 *remainder)` 返回 `s64` 商，把有符号余数写经 `*remainder`。调用传的是 `&secs`，而 `secs` 声明为 `unsigned int`。在固定类型头中 `s32` 经 `__s32` 是 `signed int`。这里采用题设提供的数学余数，编译器对这两个指针类型的实际诊断、接受状态和生成代码待证。`time64_t` 经 `__s64` 是 `signed long long`，T09/T10 保留完整秒数，`int days` 接收的只是商。九个结果字段均为 `int`。 [E01–E03、E14，O01–O02、O05–O11](evidence.md)

逐行满足 `t = 86400 * days + initial_secs`、`0 ≤ initial_secs < 86400`。初余量经整除取小时，扣除完整小时后的 `secs` 再供分钟和秒。时分秒列依次对应 `tm_hour`、`tm_min`、`tm_sec`。重组列是 `3600*h + 60*m + s`。`tm_wday = (days + 4) % 7`。T02→T03 穿过星期六到星期日，T08 由 45296 秒取 12 小时，剩 2096 秒，再取 34 分 56 秒。

| 例 | 输入秒 | 整日 | 初始余秒 | 星期被除数 | tm_wday | 时:分:秒 | 整小时后余秒 | 重组日内秒 | tm_isdst |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T01 | 1 | 0 | 1 | 4 | 4 | 00:00:01 | 1 | 1 | 0 |
| T02 | 259199 | 2 | 86399 | 6 | 6 | 23:59:59 | 3599 | 86399 | 0 |
| T03 | 259200 | 3 | 0 | 7 | 0 | 00:00:00 | 0 | 0 | 0 |
| T04 | 946684799 | 10956 | 86399 | 10960 | 5 | 23:59:59 | 3599 | 86399 | 0 |
| T05 | 946684800 | 10957 | 0 | 10961 | 6 | 00:00:00 | 0 | 0 | 0 |
| T06 | 951868799 | 11016 | 86399 | 11020 | 2 | 23:59:59 | 3599 | 86399 | 0 |
| T07 | 951868800 | 11017 | 0 | 11021 | 3 | 00:00:00 | 0 | 0 | 0 |
| T08 | 962454896 | 11139 | 45296 | 11143 | 6 | 12:34:56 | 2096 | 45296 | 0 |
| T09 | 4107542399 | 47540 | 86399 | 47544 | 0 | 23:59:59 | 3599 | 86399 | 0 |
| T10 | 4107542400 | 47541 | 0 | 47545 | 1 | 00:00:00 | 0 | 0 | 0 |

## B．从三月首日的计算历还原公历

十例的 `tm_year` 为公历年减 1900，`tm_mon` 为零起月，`tm_mday` 为一基月内日。

| 例 | 公历日期 | tm_year | tm_mon | tm_mday |
| --- | --- | --- | --- | --- |
| T01 | 1970-01-01 | 70 | 0 | 1 |
| T02 | 1970-01-03 | 70 | 0 | 3 |
| T03 | 1970-01-04 | 70 | 0 | 4 |
| T04 | 1999-12-31 | 99 | 11 | 31 |
| T05 | 2000-01-01 | 100 | 0 | 1 |
| T06 | 2000-02-29 | 100 | 1 | 29 |
| T07 | 2000-03-01 | 100 | 2 | 1 |
| T08 | 2000-07-01 | 100 | 6 | 1 |
| T09 | 2100-02-28 | 200 | 1 | 28 |
| T10 | 2100-03-01 | 200 | 2 | 1 |

偏移日为 `udays = (u32)days + 719468`。第一项 `u32tmp = 4*udays + 3` 除以 146097 取世纪，再取余并除以 4 得世纪内日。第二项 `u32tmp = 4*day_of_century + 3` 乘 `2939745ULL` 得 `u64tmp`。高半是右移 16 位两次再转 `u32`，直接给世纪内年。低半经 `0xffffffff` 掩码转 `u32`，先除 2939745，再除 4，得到三月起算日 `d`。这些非负整数的除法向下取整。样本内的三项 `u32tmp` 与宽乘积均在对应的无符号范围。 [E04–E08，O09–O10](evidence.md)

| 例 | udays | u32tmp① | 世纪 | ① % 146097 | 世纪内日 | u32tmp② | u64tmp | 高32／世纪内年 | 低32 | 低32 / 2939745 | 三月起算日 d |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T04 | 730424 | 2921699 | 19 | 145856 | 36464 | 145859 | 428788265955 | 99 | 3586503651 | 1220 | 305 |
| T05 | 730425 | 2921703 | 19 | 145860 | 36465 | 145863 | 428800024935 | 99 | 3598262631 | 1224 | 306 |
| T06 | 730484 | 2921939 | 19 | 146096 | 36524 | 146099 | 429493804755 | 99 | 4292042451 | 1460 | 365 |
| T07 | 730485 | 2921943 | 20 | 3 | 0 | 3 | 8819235 | 0 | 8819235 | 3 | 0 |
| T09 | 767008 | 3068035 | 20 | 146095 | 36523 | 146095 | 429482045775 | 99 | 4280283471 | 1456 | 364 |
| T10 | 767009 | 3068039 | 21 | 2 | 0 | 3 | 8819235 | 0 | 8819235 | 3 | 0 |

第三项 `u32tmp = 2141*d + 132377`。右移 16 得计算月，先转 `u16` 得低 16 位，再除以 2141 得零起月内日。模型中这个低半经整型提升为 `int` 再除。计算年为 `100*century + year_of_century`，标志按世纪内年非零取其模 4，等于零则取世纪号模 4。仅 `d >= 306` 时计算年加一和计算月减十二，月内日总加一。一二月的一月起算日序为 `d - 306`，其余月份为 `d + 31 + 28 + local_leap`。 [E08–E13，O09–O11](evidence.md)

| 例 | 计算年 | 局部闰年 | d ≥ 306 | u32tmp③ | 计算月 | 低16 | 计算日零起 | 重标后年／零起月／一基日 | 自然年零起日 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T04 | 1999 | 假 | 假 | 785382 | 11 | 64486 | 30 | 1999/11/31 | 364 |
| T05 | 1999 | 假 | 真 | 787523 | 12 | 1091 | 0 | 2000/0/1 | 0 |
| T06 | 1999 | 假 | 真 | 913842 | 13 | 61874 | 28 | 2000/1/29 | 59 |
| T07 | 2000 | 真 | 假 | 132377 | 2 | 1305 | 0 | 2000/2/1 | 60 |
| T09 | 2099 | 假 | 真 | 911701 | 13 | 59733 | 27 | 2100/1/28 | 58 |
| T10 | 2100 | 假 | 假 | 132377 | 2 | 1305 | 0 | 2100/2/1 | 59 |

T04→T05 的 d 从 305 到 306，首次进入一二月重标。T06→T07 从 365 跳到 0。T09→T10 从 364 跳到 0。T07、T10 都走世纪分支，世纪内年同为 0，世纪号分别为 20 和 21，局部闰年值分别真、假。独立对照按公历年长累计至年首，再加实际月份长度和月内经过的天数，与十例整日商和重标日期一致。逐案的累计、各中间值和字段见 [结构化事实](facts-and-boundaries.yaml)。

## C．两种一月起算日序

`rtc_time64_to_tm` 将自然年零起日序加一写入 `tm_yday`。另用同一公历日期取一基日、零起月、完整公历年三个参数，以独立 `is_leap_year(year)` 的 0／1 选平／闰行，再以月份 0–11 选列。`rtc_year_days` 返回 `prefix + day - 1`。独立的月长累计也给出相同前缀。 [E12–E13、E15–E16，O03–O06](evidence.md)

| 例 | rtc_year_days(day, month, year) | 表行 | 表列 | 月前缀 | 二月长度 | 零起返回 | tm_yday |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T01 | 1, 0, 1970 | 平 0 | 0 | 0 | 28 | 0 | 1 |
| T02 | 3, 0, 1970 | 平 0 | 0 | 0 | 28 | 2 | 3 |
| T03 | 4, 0, 1970 | 平 0 | 0 | 0 | 28 | 3 | 4 |
| T04 | 31, 11, 1999 | 平 0 | 11 | 334 | 28 | 364 | 365 |
| T05 | 1, 0, 2000 | 闰 1 | 0 | 0 | 29 | 0 | 1 |
| T06 | 29, 1, 2000 | 闰 1 | 1 | 31 | 29 | 59 | 60 |
| T07 | 1, 2, 2000 | 闰 1 | 2 | 60 | 29 | 60 | 61 |
| T08 | 1, 6, 2000 | 闰 1 | 6 | 182 | 29 | 182 | 183 |
| T09 | 28, 1, 2100 | 平 0 | 1 | 31 | 28 | 58 | 59 |
| T10 | 1, 2, 2100 | 平 0 | 2 | 59 | 28 | 59 | 60 |

T05 的日期跨年，日序回到 0／1。T06 二月 29 天，T09 二月 28 天。T07 与 T10 三月前缀为 60 与 59。T06 的局部 `is_leap_year` 按计算年 1999 为假，独立函数却用公历年 2000 选闰行。两个过程的相等关系由本包逐例比对。[图](kernel-rtc-calendar-fields-paths.dot)的虚线表达本包供参和结果比较，实线中实际函数调用、字段写入和数值流有各自种类。

阶段 2 证据限固定文本和十例整数。完整本地 P9、工具链、运行和硬件 I/O 状态为 `NOT_RUN`。真实设备读数、时区、负秒和超出样本的年代映射见 [待证清单](deferred-findings.yaml)。
