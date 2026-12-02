---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-WIDE-PRODUCT-SCALING-176
record_type: wide_product_scaling_evidence
evidence_class: 定义内原窗、普通定位、旧证据及作者静态复核
produced_by: gpt-6.2-sol
model_per_owner: gpt-6.2-sol / max
date: '2026-12-02'
date_timezone: Asia/Shanghai
base_snapshot: time（分支名）
phase: 2
source_pin_short12: a039d9803ade
lead_release_short12: a2dbc69c5058
exec_parent_short12: 3221fd6694e9
direct_master_short12: e8e60cd19540
authored_by: MYOS2-LEAD-002-CODEX-EXEC-36
author_instance_id: 01a235e6-b118-7e41-bbda-3a254d9d0298
author_agent_path: /root/author_176
client_selected_effort: max
publisher_designated: MYOS2-A-X14
actual_backend_model: UNATTESTED
actual_reasoning_effort: UNATTESTED
backend_attestation: UNATTESTED
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/246-kernel-wide-product-scaling-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-RTC-CALENDAR-FIELDS-175-review.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/kernel-rtc-calendar-fields.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/kernel-rtc-calendar-fields-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/evidence.md
- mykernel/drivers/rtc/lib.c
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/deferred-findings.yaml
- mykernel/include/linux/kernel/math64.h
- mykernel/include/linux/kernel/math.h
- mykernel/include/linux/kernel/asm-generic/div64.h
- mykernel/include/linux/kernel/types.h
- mykernel/include/linux/kernel/asm-generic/int-ll64.h
- mykernel/include/uapi/asm-generic/int-ll64.h
- mykernel/include/linux/kernel/kernel.h
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
- agent-workspace/conventions.md
- agent-workspace/tasks/00-gpt-task-protocol-v2.md
input_identities:
- path: agent-workspace/lead/MYOS2-LEAD-002/246-kernel-wide-product-scaling-contract.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: a2dbc69c5058
  blob_short12: b826b0f04ff8
  read_lines:
  - - 1
    - 275
- path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-RTC-CALENDAR-FIELDS-175-review.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: a2dbc69c5058
  blob_short12: a4b8ad10abdf
  read_lines:
  - - 74
    - 94
  - - 251
    - 274
  - - 280
    - 306
  - - 336
    - 354
- path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/kernel-rtc-calendar-fields.md
  branch: claude/dazzling-cori-q0dnyt
  commit_short12: 3221fd6694e9
  blob_short12: 5e0f29fcbda5
  read_lines:
  - - 204
    - 240
- path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/facts-and-boundaries.yaml
  branch: claude/dazzling-cori-q0dnyt
  commit_short12: 3221fd6694e9
  blob_short12: fd7e9221dc2d
  read_lines:
  - - 493
    - 514
  - - 533
    - 554
  - - 613
    - 634
  - - 733
    - 754
  - - 774
    - 799
  - - 800
    - 825
  - - 852
    - 877
  - - 904
    - 929
  - - 1517
    - 1532
  - - 1567
    - 1602
  - - 1621
    - 1629
- path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/kernel-rtc-calendar-fields-paths.dot
  branch: claude/dazzling-cori-q0dnyt
  commit_short12: 3221fd6694e9
  blob_short12: 7cf9387634c3
  read_lines:
  - - 208
    - 209
  - - 214
    - 217
  - - 220
    - 220
- path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/evidence.md
  branch: claude/dazzling-cori-q0dnyt
  commit_short12: 3221fd6694e9
  blob_short12: 795418c125bc
  read_lines:
  - - 232
    - 256
  - - 323
    - 397
  - - 433
    - 459
- path: mykernel/drivers/rtc/lib.c
  branch: time
  commit_short12: a039d9803ade
  blob_short12: 7403f071caae
  read_lines:
  - - 55
    - 144
- path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/MANIFEST.md
  branch: claude/dazzling-cori-q0dnyt
  commit_short12: 3221fd6694e9
  blob_short12: eb33f48db5d2
  read_lines:
  - - 1
    - 25
  - - 319
    - 438
- path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/deferred-findings.yaml
  branch: claude/dazzling-cori-q0dnyt
  commit_short12: 3221fd6694e9
  blob_short12: a66a6c581707
  read_lines:
  - - 218
    - 250
  - - 507
    - 562
- path: mykernel/include/linux/kernel/math64.h
  branch: time
  commit_short12: a039d9803ade
  blob_short12: 597ff38492e5
  read_lines:
  - - 5
    - 7
  - - 55
    - 59
  - - 128
    - 136
  - - 156
    - 170
  - - 188
    - 277
- path: mykernel/include/linux/kernel/math.h
  branch: time
  commit_short12: a039d9803ade
  blob_short12: a83a89133d87
  read_lines:
  - - 119
    - 140
- path: mykernel/include/linux/kernel/asm-generic/div64.h
  branch: time
  commit_short12: a039d9803ade
  blob_short12: 0bfc03b66e5f
  read_lines:
  - - 26
    - 27
  - - 44
    - 50
- path: mykernel/include/linux/kernel/types.h
  branch: time
  commit_short12: a039d9803ade
  blob_short12: ef531baa8317
  read_lines:
  - - 46
    - 46
  - - 122
    - 125
- path: mykernel/include/linux/kernel/asm-generic/int-ll64.h
  branch: time
  commit_short12: a039d9803ade
  blob_short12: 101d49bbd30f
  read_lines:
  - - 11
    - 21
- path: mykernel/include/uapi/asm-generic/int-ll64.h
  branch: time
  commit_short12: a039d9803ade
  blob_short12: 14802a5ae5f4
  read_lines:
  - - 26
    - 35
- path: mykernel/include/linux/kernel/kernel.h
  branch: time
  commit_short12: a039d9803ade
  blob_short12: 427f61c87a95
  read_lines:
  - - 77
    - 83
- path: mykernel/scripts/options_flags.cmake
  branch: time
  commit_short12: a039d9803ade
  blob_short12: 6019436417ad
  read_lines:
  - - 38
    - 51
- path: mykernel/scripts/options_flags.cmake
  branch: master
  commit_short12: e8e60cd19540
  blob_short12: 69f129d529fe
  read_lines:
  - - 40
    - 40
- path: mykernel/debug/panic.c
  branch: time
  commit_short12: a039d9803ade
  blob_short12: 2e9d5b195559
  read_lines:
  - - 79
    - 79
- path: mykernel/debug/panic.c
  branch: master
  commit_short12: e8e60cd19540
  blob_short12: a66882bf491d
  read_lines:
  - - 79
    - 79
- path: agent-workspace/conventions.md
  branch: master
  commit_short12: e8e60cd19540
  blob_short12: ca21465d1319
  read_lines:
  - - 6
    - 6
- path: agent-workspace/tasks/00-gpt-task-protocol-v2.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: a2dbc69c5058
  blob_short12: ebb0e304cf48
  read_lines:
  - - 22
    - 37
  - - 71
    - 84
status: final
open_questions:
- R175-01、R175-02 待本批独审。
- 实际构建选路、联合体布局、工具链产物及题外输入待证。
supersedes:
  CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-01:
    scope: 局部 is_leap_year 的两个完整分支值
    targets:
    - path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/kernel-rtc-calendar-fields.md
      branch: claude/dazzling-cori-q0dnyt
      commit_short12: 3221fd6694e9
      blob_short12: 5e0f29fcbda5
      read_lines:
      - - 215
        - 215
    - path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/facts-and-boundaries.yaml
      branch: claude/dazzling-cori-q0dnyt
      commit_short12: 3221fd6694e9
      blob_short12: fd7e9221dc2d
      read_lines:
      - - 1517
        - 1532
      edge_ids:
      - year.leap_yoc
      - year.leap_century
    - path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/kernel-rtc-calendar-fields-paths.dot
      branch: claude/dazzling-cori-q0dnyt
      commit_short12: 3221fd6694e9
      blob_short12: 7cf9387634c3
      read_lines:
      - - 208
        - 209
      edge_ids:
      - year.leap_yoc
      - year.leap_century
    fixed_source:
      path: mykernel/drivers/rtc/lib.c
      branch: time
      commit_short12: a039d9803ade
      blob_short12: 7403f071caae
      read_lines:
      - - 111
        - 112
      definition: rtc_time64_to_tm
      definition_lines:
      - 55
      - 144
      evidence:
      - MyOS2:175:E08
  CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-02:
    scope: 年份加布尔量的数值边及月份／年内日相邻守卫
    targets:
    - path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/facts-and-boundaries.yaml
      branch: claude/dazzling-cori-q0dnyt
      commit_short12: 3221fd6694e9
      blob_short12: fd7e9221dc2d
      read_lines:
      - - 1567
        - 1602
      - - 1621
        - 1629
      edge_ids:
      - normalize.year_guard
      - normalize.month_guard
      - normalize.yday_guard
      - normalize.year_jan_feb
      - normalize.year_mar_dec
    - path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/kernel-rtc-calendar-fields-paths.dot
      branch: claude/dazzling-cori-q0dnyt
      commit_short12: 3221fd6694e9
      blob_short12: 7cf9387634c3
      read_lines:
      - - 214
        - 217
      - - 220
        - 220
      edge_ids:
      - normalize.year_guard
      - normalize.month_guard
      - normalize.yday_guard
      - normalize.year_jan_feb
      - normalize.year_mar_dec
    fixed_source:
      path: mykernel/drivers/rtc/lib.c
      branch: time
      commit_short12: a039d9803ade
      blob_short12: 7403f071caae
      read_lines:
      - - 122
        - 122
      - - 125
        - 127
      - - 129
        - 130
      - - 133
        - 136
      definition: rtc_time64_to_tm
      definition_lines:
      - 55
      - 144
      evidence:
      - MyOS2:175:E10
      - MyOS2:175:E11
      - MyOS2:175:E12
      - MyOS2:175:E13
read_channel: 隔离副本的固定 Git 对象。首次 G00 及发表资料取 Git/GitHub CLI 的只读原页。
full_local_P9: NOT_RUN
runtime: NOT_RUN
---

# 第 176 批的源码窗与作者复核

13 个窗口依合同次序从固定 time Git 对象复制。表中的物理行供核对；正式定位使用完整路径与符号。源内操作归入各自的窗口，数值及布局解释沿题设单列。

### MyOS2:176:E01

先把第一个 u32 因子转换成 u64，再与第二个因子相乘并返回。

固定 `time@a039d9803ade`，Blob `597ff38492e5`。完整定义 L132–134，定义摘要 `e2f440080aee`。引文 L133–133，22 B、1 LF、3 TAB，SHA-256 短12 `7001aa8c2cb7`。

[VERIFIED mykernel/include/linux/kernel/math64.h::mul_u32_u32]
```c
			return (u64)a * b;
```

### MyOS2:176:E02

在相乘前把 a 扩成 unsigned __int128。宽积先右移，之后才转为 u64。

固定 `time@a039d9803ade`，Blob `597ff38492e5`。完整定义 L165–168，定义摘要 `321974828bec`。引文 L167–167，57 B、1 LF、4 TAB，SHA-256 短12 `a522ea919d32`。

[VERIFIED mykernel/include/linux/kernel/math64.h::mul_u64_u64_shr]
```c
				return (u64)(((unsigned __int128)a * mul) >> shift);
```

### MyOS2:176:E03

四次实际调用依次取低低、低高、高低、高高，结果分别写入 rl.ll、rm.ll、rn.ll、rh.ll。

固定 `time@a039d9803ade`，Blob `597ff38492e5`。完整定义 L189–229，定义摘要 `29b93b8244bf`。引文 L206–209，184 B、4 LF、16 TAB，SHA-256 短12 `ec3354935d3c`。

[VERIFIED mykernel/include/linux/kernel/math64.h::mul_u64_u64_shr]
```c
				rl.ll = mul_u32_u32(a0.l.low, b0.l.low);
				rm.ll = mul_u32_u32(a0.l.low, b0.l.high);
				rn.ll = mul_u32_u32(a0.l.high, b0.l.low);
				rh.ll = mul_u32_u32(a0.l.high, b0.l.high);
```

### MyOS2:176:E04

两次链式赋值保存完整的 c，再将低 32 位写入 rl.l.high 和 rh.l.low。随后的 c 高字加到 rh.l.high。

固定 `time@a039d9803ade`，Blob `597ff38492e5`。完整定义 L189–229，定义摘要 `29b93b8244bf`。引文 L216–218，162 B、3 LF、12 TAB，SHA-256 短12 `1b666ef1b2f7`。

[VERIFIED mykernel/include/linux/kernel/math64.h::mul_u64_u64_shr]
```c
				rl.l.high = c = (u64)rl.l.high + rm.l.low + rn.l.low;
				rh.l.low = c = (c >> 32) + rm.l.high + rn.l.high + rh.l.low;
				rh.l.high = (c >> 32) + rh.l.high;
```

### MyOS2:176:E05

先处理 shift 为零，再处理其小于 64 的路径，剩余路径取高半并按 shift & 63 右移。

固定 `time@a039d9803ade`，Blob `597ff38492e5`。完整定义 L189–229，定义摘要 `29b93b8244bf`。引文 L224–228，149 B、5 LF、22 TAB，SHA-256 短12 `c1b718d55bc9`。

[VERIFIED mykernel/include/linux/kernel/math64.h::mul_u64_u64_shr]
```c
				if (shift == 0)
					return rl.ll;
				if (shift < 64)
					return (rl.ll >> shift) | (rh.ll << (64 - shift));
				return rh.ll >> (shift & 63);
```

### MyOS2:176:E06

abs 开头将参数传入 long long 这一候选。

固定 `time@a039d9803ade`，Blob `a83a89133d87`。完整定义 L119–134，定义摘要 `3945d4d5fcf9`。引文 L119–120，85 B、2 LF、36 TAB，SHA-256 短12 `577cdae68769`。

[VERIFIED mykernel/include/linux/kernel/math.h::abs]
```c
	#define abs(x)																			\
				__abs_choose_expr(x, long long,												\
```

### MyOS2:176:E07

比较 typeof(x) 与候选的 signed 或 unsigned 类型。匹配时先赋给带符号临时值，再依其正负取幅值。

固定 `time@a039d9803ade`，Blob `a83a89133d87`。完整定义 L136–140，定义摘要 `7ac8c5be670a`。引文 L136–139，260 B、4 LF、19 TAB，SHA-256 短12 `4b4f082bff6e`。

[VERIFIED mykernel/include/linux/kernel/math.h::__abs_choose_expr]
```c
	#define __abs_choose_expr(x, type, other) __builtin_choose_expr(		\
				__builtin_types_compatible_p(typeof(x),   signed type) ||	\
				__builtin_types_compatible_p(typeof(x), unsigned type),		\
				({ signed type __x = (x); __x < 0 ? -__x : __x; }), other	\
```

### MyOS2:176:E08

将 abs(a)、原 b 和 shift 实参传给 A，返回的幅值赋给 ret。

固定 `time@a039d9803ade`，Blob `597ff38492e5`。完整定义 L234–247，定义摘要 `00b32159019d`。引文 L241–241，44 B、1 LF、3 TAB，SHA-256 短12 `da0df98484ef`。

[VERIFIED mykernel/include/linux/kernel/math64.h::mul_s64_u64_shr]
```c
			ret = mul_u64_u64_shr(abs(a), b, shift);
```

### MyOS2:176:E09

a 小于零时先将 ret 转为 s64 再取负，写回局部 ret，最后返回 ret。

固定 `time@a039d9803ade`，Blob `597ff38492e5`。完整定义 L234–247，定义摘要 `00b32159019d`。引文 L243–246，54 B、4 LF、10 TAB，SHA-256 短12 `1c3872444e4e`。

[VERIFIED mykernel/include/linux/kernel/math64.h::mul_s64_u64_shr]
```c
			if (a < 0)
				ret = -((s64) ret);

			return ret;
```

### MyOS2:176:E10

将 a 写入 u.ll，低字乘积写 rl.ll，高字乘积与 rl 的高字相加写 rh.ll。

固定 `time@a039d9803ade`，Blob `597ff38492e5`。完整定义 L251–276，定义摘要 `5af95a6871c0`。引文 L264–266，102 B、3 LF、9 TAB，SHA-256 短12 `0a94245eb597`。

[VERIFIED mykernel/include/linux/kernel/math64.h::mul_u64_u32_div]
```c
			u.ll = a;
			rl.ll = mul_u32_u32(u.l.low, mul);
			rh.ll = mul_u32_u32(u.l.high, mul) + rl.l.high;
```

### MyOS2:176:E11

对当前 n 先求余数，再把商写回 n，语句表达式的值是保存的余数。

固定 `time@a039d9803ade`，Blob `0bfc03b66e5f`。完整定义 L44–50，定义摘要 `eb07a43e870a`。引文 L47–49，99 B、3 LF、23 TAB，SHA-256 短12 `e6799c3363d9`。

[VERIFIED mykernel/include/linux/kernel/asm-generic/div64.h::do_div]
```c
				__rem = ((uint64_t)(n)) % __base;	\
				(n) = ((uint64_t)(n)) / __base;		\
				__rem;								\
```

### MyOS2:176:E12

第一次展开以 rh.ll 为第一个实参，把表达式值写入 rl.l.high。

固定 `time@a039d9803ade`，Blob `597ff38492e5`。完整定义 L251–276，定义摘要 `5af95a6871c0`。引文 L269–269，39 B、1 LF、3 TAB，SHA-256 短12 `bbc963e4fa6d`。

[VERIFIED mykernel/include/linux/kernel/math64.h::mul_u64_u32_div]
```c
			rl.l.high = do_div(rh.ll, divisor);
```

### MyOS2:176:E13

第二次展开以 rl.ll 为第一个实参，调用单独成句。其后把 rh.l.low 写入 rl.l.high，再返回 rl.ll。

固定 `time@a039d9803ade`，Blob `597ff38492e5`。完整定义 L251–276，定义摘要 `5af95a6871c0`。引文 L272–275，70 B、4 LF、9 TAB，SHA-256 短12 `40ff6405a2b9`。

[VERIFIED mykernel/include/linux/kernel/math64.h::mul_u64_u32_div]
```c
			do_div(rl.ll, divisor);

			rl.l.high = rh.l.low;
			return rl.ll;
```

## 定义周边、类型和旧出处

普通定位均为 `time@a039d9803ade`。这些位置与继承窗各沿自己的定位消费。

| 定位 | 固定源码及意义 | 物理行 | 短 Blob |
| --- | --- | --- | --- |
| MyOS2:176:O01 | `mykernel/include/linux/kernel/math64.h::math64.h 的直接头部`。直接包含 types.h、math.h 与 asm-generic/div64.h。 | L5–7 | `597ff38492e5` |
| MyOS2:176:O02 | `mykernel/include/linux/kernel/math64.h::mul_u32_u32`。通用叶子的覆盖门、参数和返回类型。 | L128–136 | `597ff38492e5` |
| MyOS2:176:O03 | `mykernel/include/linux/kernel/math64.h::mul_u64_u64_shr`。双宏同时定义时的分支、内置宽类型定义与该定义前的覆盖门。 | L156–170 | `597ff38492e5` |
| MyOS2:176:O04 | `mykernel/include/linux/kernel/math64.h::mul_u64_u64_shr`。否则分支的覆盖门、分字联合体、两个输入的写入。 | L188–204 | `597ff38492e5` |
| MyOS2:176:O05 | `mykernel/include/linux/kernel/math64.h::mul_u64_u64_shr`。软件入口覆盖门和最外层选择的收束。 | L230–231 | `597ff38492e5` |
| MyOS2:176:O06 | `mykernel/include/linux/kernel/math64.h::mul_s64_u64_shr`。覆盖门、s64/u64/unsigned int 形参、u64 返回与局部 ret。 | L233–236 | `597ff38492e5` |
| MyOS2:176:O07 | `mykernel/include/linux/kernel/math64.h::mul_u64_u32_div`。前一覆盖门结束，C 自己的覆盖门、参数、返回、分字与初始写入。 | L248–264 | `597ff38492e5` |
| MyOS2:176:O08 | `mykernel/include/linux/kernel/math64.h::mul_u64_u32_div`。C 的覆盖门结束。 | L277–277 | `597ff38492e5` |
| MyOS2:176:O09 | `mykernel/include/linux/kernel/math.h::abs / __abs_choose_expr`。完整候选链及内宏。题设 s64 的 signed long long 资格由 O13、O14 支撑。 | L119–140 | `a83a89133d87` |
| MyOS2:176:O10 | `mykernel/include/linux/kernel/asm-generic/div64.h::do_div`。两条包含指令。 | L26–27 | `0bfc03b66e5f` |
| MyOS2:176:O11 | `mykernel/include/linux/kernel/asm-generic/div64.h::do_div`。完整语句表达式，正除数经 uint32_t 局部 __base。 | L44–50 | `0bfc03b66e5f` |
| MyOS2:176:O12a | `mykernel/include/linux/kernel/types.h::bool`。bool 是 _Bool。 | L46–46 | `ef531baa8317` |
| MyOS2:176:O12b | `mykernel/include/linux/kernel/types.h::uint32_t / uint64_t`。uint32_t 由 u32；__GNUC__ 一侧的 uint64_t 由 u64。 | L122–125 | `ef531baa8317` |
| MyOS2:176:O13 | `mykernel/include/linux/kernel/asm-generic/int-ll64.h::s32/u32/s64/u64`。非汇编分支的定宽别名和直接 UAPI 引用。 | L11–21 | `101d49bbd30f` |
| MyOS2:176:O14 | `mykernel/include/uapi/asm-generic/int-ll64.h::__s32/__u32/__s64/__u64`。底层 signed/unsigned int 和 long long。 | L26–35 | `14802a5ae5f4` |
| MyOS2:176:O15 | `mykernel/drivers/rtc/lib.c::rtc_time64_to_tm`。旧样例从原秒数到局部判别和输出。只取定点补正相关计算。 | L55–144 | `7403f071caae` |
| MyOS2:176:O16 | `mykernel/include/linux/kernel/kernel.h::upper_32_bits / lower_32_bits`。普通 RTC 重算按高字双右移和低字掩码。 | L77–83 | `427f61c87a95` |
| MyOS2:176:O17 | `mykernel/include/linux/kernel/math64.h::div_s64_rem`。旧例的数学日商和余数。形参诊断保留 U175-01。 | L55–59 | `597ff38492e5` |

`mykernel/drivers/rtc/lib.c::rtc_time64_to_tm` 的 Blob 为 `7403f071caae`，完整定义 L55–144。以下各窗与 `exec@3221fd6694e9` 的 175 原证据同字节。175 的两条闰年旧边和三条重标边来自同一固定旧对象，各目标和行界见来源头的 `supersedes`。

| 175 继承 ID | 固定 RTC 源行 | 175 证据件行 | 引文 SHA-256 短12 |
| --- | --- | --- | --- |
| MyOS2:175:E08 | L110–112 | L323–334 | `b7e1d253ccb8` |
| MyOS2:175:E10 | L122–122 | L349–358 | `9ba624f9ed61` |
| MyOS2:175:E11 | L125–127 | L360–371 | `f31434339d45` |
| MyOS2:175:E12 | L129–130 | L373–383 | `777df7a8cbe7` |
| MyOS2:175:E13 | L133–136 | L385–397 | `1fc4dc60a2b9` |

### 开工原句与两边分支指纹

直接 `master@e8e60cd19540` 公约 §1 第 2 条 L6

> 2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。

`mykernel/scripts/options_flags.cmake::CMAKE_C_FLAGS，time@a039d9803ade` L41，Blob `6019436417ad`，整行 SHA-256 短12 `cbbe2a0a6613`。
```
	-m64 -mcmodel=kernel -fno-pie -fno-pic \
```

`mykernel/scripts/options_flags.cmake::CMAKE_C_FLAGS，master@e8e60cd19540` L40，Blob `69f129d529fe`，整行 SHA-256 短12 `c507a180ec1d`。
```
	-m64 -mcmodel=large -fPIE \
```

`mykernel/debug/panic.c::panic，time@a039d9803ade` L79，Blob `2e9d5b195559`，整行 SHA-256 短12 `fbc05cdd7f27`。
```
	this_cpu = smp_processor_id();
```

`mykernel/debug/panic.c::panic，master@e8e60cd19540` L79，Blob `a66882bf491d`，整行 SHA-256 短12 `274d8814828a`。
```
	this_cpu = raw_smp_processor_id();
```

四个整行各有 1 个行首 TAB 和 1 个末尾 LF。本侧全文按整行查到一次，对侧零次。

## 两份图各自读回及 RTC 补正复算

我分别读取冻结候选的 YAML 映射和 DOT 引号属性。两份各自恢复五条旧边的 ID、端点、类型、完整值式、守卫、加数角色与证据定位，并用各自头部的原秒数重算。固定 RTC 的 L111–112、L122、L125–127、L129–130、L133–136 提供源判断。L125 两个输入同到加法，L126 与 L129–130 各使用条件表达式，L136 才把后者转换到一基日序。记录按冻结文件回读，逐份统计如下。

| 载体 | 五条旧边 | 守卫执行数 | 闰年命中／差量 | 年／月／零基及一基日序 | 图差量 |
| --- | --- | --- | --- | --- | --- |
| `facts-and-boundaries.yaml` | 5/5 | 2/2 | 3/3，旧简写差量 +1／-1／+1 | T04 与 T05 各四值相合，差 0 | 0 缺／0 增／0 字段 |
| `kernel-wide-product-scaling-paths.dot` | 5/5 | 2/2 | 3/3，旧简写差量 +1／-1／+1 | T04 与 T05 各四值相合，差 0 | 0 缺／0 增／0 字段 |

两份各自从原始秒数按 `floor(t/86400)` 得整日，依 L99–108 取得世纪、世纪内年与三月日起算日，依 L114–116 取得计算月。两支求余都做等零判别。下表是两次独取各自得出的同一组值。

| 例 | 世纪／世纪内年 | 取模数／余数 | 所选分支 | 局部布尔 | 正确／旧简写日序 | 旧简写减正确 |
| --- | --- | --- | --- | --- | --- | --- |
| T04 | 19／99 | 99／3 | `year_of_century != 0` | false | 365／366 | 1 |
| T07 | 20／0 | 20／0 | `year_of_century == 0` | true | 61／60 | -1 |
| T10 | 21／0 | 21／1 | `year_of_century == 0` | false | 60／61 | 1 |

T04、T05 的三月日起算日分别为 305、306。计算年各为 1999，选到的一二月布尔加数为 0、1，计算月为 11、12。分别得到年／零起月／零起和一基日序 1999／11／364／365 与 2000／0／0／1。同案的差量为 0。旧年份分情况只在 supersedes 留路径与 ID，新图每份均用一个年份加法表达。

两份图各实取 52 个节点和 71 条边，按 ID 匹配端点、种类、运算、守卫、加数和定位。差量为缺边 0、额外边 0、边字段差量 0，节点差量 0。每份包含 39 项源守卫、边种及算式精确复核，累计回源解析 230 个边定位。按固定源码核配置两侧和有序位移守卫，核两级进位所读和写入的三个成员，核 B 的真实调用及符号条件，核 C 的两次商写回与余数去向，模型对照单列为虚线 `MODEL_COMPARE`。

## 11 例的纯算术复算

A 用任意精度宽积及独立分字式各算一遍。B 从数学商的绝对值取整，再核 64 位编码和原符号守卫。C 从完整乘积直接求整数商余，另算局部的两次商余及终商高低字，逐例核 `a*m == d*Q + R2`。给定的共享迹、分支以及 11 个最终值与事实件相合。

| 例 | 固定算术复算 |
| --- | --- |
| A01 | 位移 0，low，宽积除以 2 的相应次幂与分字结果均为 0xfffbfffe00000003。 |
| A02 | 位移 4，join，宽积除以 2 的相应次幂与分字结果均为 0xffffbfffe0000000。 |
| A03 | 位移 64，high，宽积除以 2 的相应次幂与分字结果均为 0x000000010001ffff。 |
| A04 | 位移 68，high，宽积除以 2 的相应次幂与分字结果均为 0x0000000010001fff。 |
| B01 | 幅值积 15 → 幅值 7 → 有符号值 7 → u64 0x0000000000000007。 |
| B02 | 幅值积 15 → 幅值 7 → 有符号值 -7 → u64 0xfffffffffffffff9。 |
| B03 | 幅值积 6 → 幅值 0 → 有符号值 0 → u64 0x0000000000000000。 |
| C01 | 0 → 0／0，85 → 21／1，拼商 0x0000000000000015。 |
| C02 | 9 → 2／1，8589934567 → 2147483641／3，拼商 0x000000027ffffff9。 |
| C03 | 9 → 1／2，12884901863 → 1840700266／1，拼商 0x000000016db6db6a。 |
| C04 | 6442450944 → 1610612736／0，15 → 3／3，拼商 0x6000000000000003。 |

C02 到 C03 的第一次余数由 1 到 2，`N2` 加 4294967296。C04 的完整积为 `0x00000001800000000000000f`，两次除法得 `0x6000000000000003`，`R2=3`。A 的宽积右移 2 位和软件右移 2 位各得相同结果。先把乘积收成 64 位再除以 4 得 `0x2000000000000003`。

## 流程复核记录

每窗在正式标签后逐字独取，重开固定源，核完整符号定义与原有行界。13 窗按序拼接为 1,327 B、36 LF、169 TAB，SHA-256 短12 `de345e5e5a97`。六件的正式标签数依清单为 0／0／0／0／0／13。P6 为 13/13/0。每件 P1 长串数为零。175 的继承窗给出旧定位和独立比对，另计旧账。

| P9 项 | 本席的静态核对 |
| --- | --- |
| 1 | 六件逐文件长串扫描，各 0。 |
| 2、13 | 13 个必需窗逐一回到固定对象和对应定义。物理行及原始字节逐一相合。 |
| 3、4 | 六件来源头逐项到对应分支短提交查 Blob、完整路径与行界，并核勘误所列边 ID。 |
| 5 | 六件标签计数、MANIFEST 的 self_check 与实取窗口数一致。 |
| 6 | 内部检索句柄、外部类型标签均为 0。 |
| 7、8 | 两侧金丝雀逐字对读，本侧命中一次、对侧零。启动引用取直接 master 原句，清单说明实际只读通道。 |
| 9 | 交付为六件分析材料，新增代码件条件不适用。 |
| 10 | 改动块及补丁条件不适用。 |
| 11 | 逐份核措辞和静态证据的边界。 |
| 12 | 交接采用定稿文件，聊天降级拆件条件不适用。 |

完整本地 P9 与项目程序、项目脚本、预处理、编译链接、Graphviz、QEMU、实机和真实 I/O 为 `NOT_RUN`。
