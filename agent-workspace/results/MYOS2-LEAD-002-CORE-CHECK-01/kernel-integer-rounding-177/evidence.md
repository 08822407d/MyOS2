---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-INTEGER-ROUNDING-177
record_type: kernel_integer_rounding_evidence
evidence_class: 固定 Git 原字节、源定义内窗口、历史字段回读和独立整数验算
produced_by: gpt-6.2-sol
model_per_owner: gpt-6.2-sol / max
date: '2026-12-02'
date_timezone: Asia/Shanghai
base_snapshot: time（分支名）
source_pin_short12: a039d9803ade
direct_master_short12: e8e60cd19540
lead_release_short12: 1e1ef89a2ac8
exec_parent_short12: bebc77514916
phase: 2
authored_by: MYOS2-LEAD-002-CODEX-EXEC-37
author_instance_id: 01a23612-48c1-77f3-b65f-7003f448af23
author_agent_path: /root/author_177
client_selected_effort: max
publisher_designated: MYOS2-A-X14
actual_backend_model: UNATTESTED
actual_reasoning_effort: UNATTESTED
backend_attestation: UNATTESTED
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/247-kernel-integer-rounding-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/246-kernel-wide-product-scaling-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-WIDE-PRODUCT-SCALING-176-review.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/kernel-wide-product-scaling-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-direct-map-range-82/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-percpu-bootstrap-86/evidence.md
- mykernel/drivers/rtc/lib.c
- mykernel/include/linux/kernel/kernel.h
- mykernel/include/linux/kernel/math.h
- mykernel/include/linux/kernel/asm-generic/div64.h
- mykernel/include/linux/kernel/math64.h
- mykernel/include/linux/kernel/types.h
- mykernel/include/linux/kernel/asm-generic/int-ll64.h
- mykernel/include/uapi/asm-generic/int-ll64.h
- agent-workspace/conventions.md
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
input_identities:
- key: contract177
  path: agent-workspace/lead/MYOS2-LEAD-002/247-kernel-integer-rounding-contract.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: 1e1ef89a2ac8
  blob_short12: b8299bdda6bf
  read_lines:
  - - 1
    - 282
- key: contract176
  path: agent-workspace/lead/MYOS2-LEAD-002/246-kernel-wide-product-scaling-contract.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: a2dbc69c5058
  blob_short12: b826b0f04ff8
  read_lines:
  - - 154
    - 183
  - - 250
    - 263
- key: review176
  path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-WIDE-PRODUCT-SCALING-176-review.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: 1e1ef89a2ac8
  blob_short12: faa7e197ef6c
  read_lines:
  - - 1
    - 316
- key: facts176
  path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/facts-and-boundaries.yaml
  branch: claude/dazzling-cori-q0dnyt
  commit_short12: bebc77514916
  blob_short12: ee09154ccf62
  read_lines:
  - - 330
    - 350
  - - 727
    - 774
- key: dot176
  path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/kernel-wide-product-scaling-paths.dot
  branch: claude/dazzling-cori-q0dnyt
  commit_short12: bebc77514916
  blob_short12: 5ca2d2d50424
  read_lines:
  - - 267
    - 282
  - - 681
    - 690
- key: evidence176
  path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/evidence.md
  branch: claude/dazzling-cori-q0dnyt
  commit_short12: bebc77514916
  blob_short12: 75b999bf0d6e
  read_lines:
  - - 414
    - 531
  - - 533
    - 559
  - - 596
    - 615
- key: evidence175
  path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/evidence.md
  branch: claude/dazzling-cori-q0dnyt
  commit_short12: 3221fd6694e9
  blob_short12: 795418c125bc
  read_lines:
  - - 232
    - 256
  - - 323
    - 397
  - - 399
    - 408
  - - 410
    - 419
  - - 433
    - 459
- key: evidence82
  path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-direct-map-range-82/evidence.md
  branch: claude/dazzling-cori-q0dnyt
  commit_short12: bebc77514916
  blob_short12: 6dbfe3a74983
  read_lines:
  - - 215
    - 227
- key: evidence86
  path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-percpu-bootstrap-86/evidence.md
  branch: claude/dazzling-cori-q0dnyt
  commit_short12: bebc77514916
  blob_short12: 250bcc6f94bd
  read_lines:
  - - 325
    - 358
- key: rtc
  path: mykernel/drivers/rtc/lib.c
  branch: time
  commit_short12: a039d9803ade
  blob_short12: 7403f071caae
  read_lines:
  - - 42
    - 45
  - - 48
    - 54
  - - 55
    - 144
- key: rtc_word_h
  path: mykernel/include/linux/kernel/kernel.h
  branch: time
  commit_short12: a039d9803ade
  blob_short12: 427f61c87a95
  read_lines:
  - - 77
    - 83
- key: math_h
  path: mykernel/include/linux/kernel/math.h
  branch: time
  commit_short12: a039d9803ade
  blob_short12: a83a89133d87
  read_lines:
  - - 5
    - 6
  - - 16
    - 34
  - - 48
    - 97
- key: div64_h
  path: mykernel/include/linux/kernel/asm-generic/div64.h
  branch: time
  commit_short12: a039d9803ade
  blob_short12: 0bfc03b66e5f
  read_lines:
  - - 26
    - 27
  - - 30
    - 50
- key: math64_h
  path: mykernel/include/linux/kernel/math64.h
  branch: time
  commit_short12: a039d9803ade
  blob_short12: 597ff38492e5
  read_lines:
  - - 5
    - 7
- key: types_h
  path: mykernel/include/linux/kernel/types.h
  branch: time
  commit_short12: a039d9803ade
  blob_short12: ef531baa8317
  read_lines:
  - - 122
    - 125
- key: int_ll64_h
  path: mykernel/include/linux/kernel/asm-generic/int-ll64.h
  branch: time
  commit_short12: a039d9803ade
  blob_short12: 101d49bbd30f
  read_lines:
  - - 11
    - 11
  - - 18
    - 21
- key: uapi_int_ll64_h
  path: mykernel/include/uapi/asm-generic/int-ll64.h
  branch: time
  commit_short12: a039d9803ade
  blob_short12: 14802a5ae5f4
  read_lines:
  - - 26
    - 35
- key: startup
  path: agent-workspace/conventions.md
  branch: master
  commit_short12: e8e60cd19540
  blob_short12: ca21465d1319
  read_lines:
  - - 6
    - 6
- key: options_time
  path: mykernel/scripts/options_flags.cmake
  branch: time
  commit_short12: a039d9803ade
  blob_short12: 6019436417ad
  read_lines:
  - - 41
    - 41
- key: options_master
  path: mykernel/scripts/options_flags.cmake
  branch: master
  commit_short12: e8e60cd19540
  blob_short12: 69f129d529fe
  read_lines:
  - - 40
    - 40
- key: panic_time
  path: mykernel/debug/panic.c
  branch: time
  commit_short12: a039d9803ade
  blob_short12: 2e9d5b195559
  read_lines:
  - - 79
    - 79
- key: panic_master
  path: mykernel/debug/panic.c
  branch: master
  commit_short12: e8e60cd19540
  blob_short12: a66882bf491d
  read_lines:
  - - 79
    - 79
status: final
open_questions:
- R176-01 和 R176-02 已提交定点补录，分别待第 177 批独立裁定。
- 活动头、实际预处理选路、编译器诊断、ABI 和生成产物待证。
- 范围为合同十个普通输入。题外实参和真实运行效果待证。
supersedes:
- key: evidence176
  path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/evidence.md
  branch: claude/dazzling-cori-q0dnyt
  commit_short12: bebc77514916
  blob_short12: 75b999bf0d6e
  read_lines:
  - - 414
    - 531
  - - 533
    - 559
  - - 596
    - 615
  physical_lines:
  - 596
  - 615
  scope: R176-01 补取五条边的原字段与双出处
ordinary_locators:
  MyOS2:177:O01:
    source:
      object: math_h
      physical_lines:
      - 48
      - 77
    kind: ordinary
    description: 任意倍数接口用途和最近商的混合符号限制。正步长取自合同第三节。
  MyOS2:177:O02:
    source:
      object: math64_h
      physical_lines:
      - 5
      - 7
    kind: ordinary
    description: 同处直接包含 types.h、math.h、asm-generic/div64.h。
  MyOS2:177:O03:
    source:
      object: types_h
      physical_lines:
      - 122
      - 125
    kind: ordinary
    description: uint32_t 指 u32，__GNUC__ 支路的 uint64_t 指 u64。L123 为空行。
  MyOS2:177:O04:
    source:
      object: int_ll64_h
      physical_lines:
      - 18
      - 21
    kind: ordinary
    description: s32/u32/s64/u64 各取对应 __s32/__u32/__s64/__u64。
  MyOS2:177:O05:
    source:
      object: uapi_int_ll64_h
      physical_lines:
      - 26
      - 35
    kind: ordinary
    description: __s32 和 __u32 经 signed/unsigned int 声明。两支的 __s64 和 __u64 是 long long 基础类型。
  MyOS2:177:O06:
    source:
      object: div64_h
      physical_lines:
      - 30
      - 50
    kind: ordinary
    description: 文档列双输出与 n 多次出现的实参约束，所选定义在 L44–50。
  MyOS2:177:O07:
    source:
      object: math_h
      physical_lines:
      - 88
      - 91
    kind: ordinary
    description: u64 分子入口的说明与 32 位除数限制。
  MyOS2:177:O08:
    source:
      object: math_h
      physical_lines:
      - 5
      - 6
    kind: ordinary
    description: math.h 引入 types.h 与同名内核 UAPI 路径。
  MyOS2:177:O09:
    source:
      object: div64_h
      physical_lines:
      - 26
      - 27
    kind: ordinary
    description: 通用头引入 types.h 和 compiler.h。
  MyOS2:177:O10:
    source:
      object: int_ll64_h
      physical_lines:
      - 11
      - 11
    kind: ordinary
    description: 内核定宽类型头转引 UAPI 定义。
formal_window_account:
  labels: 6
  bytes: 856
  LF: 26
  TAB: 180
  sha256_short12: fb222394d427
---

# 第 177 批源窗、历史边和复算记录

新窗的路径、符号、定义与取引行均可独立回到固定 time Git Blob。各摘要以原物理行计算，含末尾 LF。历史 RTC 定位保留第 175 批命名空间。第 176 批作者 P6 和独审复核 P6 分别为 13/13/0，取同次主审 L59–87、L199–205，本批 P6 单独统计。

## 本批六个定义内窗口

### MyOS2:177:E01

用 typeof(y) 缓存步长 __y，将 x 加上 __y−1，先整除 __y 再乘 __y。

time@a039d9803ade，Blob `a83a89133d87`。完整定义 L56–59，原字节摘要 `dac7697ddd41`。引文 L56–59，107 B、4 LF、24 TAB，摘要 `dac7697ddd41`。

[VERIFIED mykernel/include/linux/kernel/math.h::roundup]
```c
	#define roundup(x, y) ({						\
				typeof(y) __y = y;					\
				(((x) + (__y - 1)) / __y) * __y;	\
			})
```

### MyOS2:177:E02

用 typeof(x) 缓存原值 __x，再减去 __x 除以 y 的余数。

time@a039d9803ade，Blob `a83a89133d87`。完整定义 L68–71，原字节摘要 `184b7651e424`。引文 L68–71，91 B、4 LF、18 TAB，摘要 `184b7651e424`。

[VERIFIED mykernel/include/linux/kernel/math.h::rounddown]
```c
	#define rounddown(x, y) ({			\
				typeof(x) __x = (x);	\
				__x - (__x % (y));		\
			})
```

### MyOS2:177:E03

两个形参按各自类型保存。逻辑或先试原 x 的类型，再试 divisor 的类型。

time@a039d9803ade，Blob `a83a89133d87`。完整定义 L79–87，原字节摘要 `227c8fbefdc0`。引文 L79–83，186 B、5 LF、37 TAB，摘要 `c8f08dceb0b6`。

[VERIFIED mykernel/include/linux/kernel/math.h::DIV_ROUND_CLOSEST]
```c
	#define DIV_ROUND_CLOSEST(x, divisor) ({			\
				typeof(x) __x = x;						\
				typeof(divisor) __d = divisor;			\
				(((typeof(x))-1) > 0 ||					\
				((typeof(divisor))-1) > 0 ||			\
```

### MyOS2:177:E04

前两项皆假时才比较两个严格大于零谓词是否相等。条件真选加半除数的一支，条件假选减半除数的一支，两支均以 __d 作除数。

time@a039d9803ade，Blob `a83a89133d87`。完整定义 L79–87，原字节摘要 `227c8fbefdc0`。引文 L84–86，121 B、3 LF、19 TAB，摘要 `f3e0d88ca1c4`。

[VERIFIED mykernel/include/linux/kernel/math.h::DIV_ROUND_CLOSEST]
```c
				(((__x) > 0) == ((__d) > 0))) ?			\
					(((__x) + ((__d) / 2)) / (__d)) :	\
					(((__x) - ((__d) / 2)) / (__d));	\
```

### MyOS2:177:E05

原除数存入 __d，半除数加入 x 初始化无符号长长整数 _tmp。以 _tmp 为第一实参展开 do_div，外围语句表达式末项取 _tmp。

time@a039d9803ade，Blob `a83a89133d87`。完整定义 L92–97，原字节摘要 `dab16de417f0`。引文 L92–96，191 B、5 LF、42 TAB，摘要 `776490104ac8`。

[VERIFIED mykernel/include/linux/kernel/math.h::DIV_ROUND_CLOSEST_ULL]
```c
	#define DIV_ROUND_CLOSEST_ULL(x, divisor) ({			\
				typeof(divisor) __d = divisor;				\
				unsigned long long _tmp = (x) + (__d) / 2;	\
				do_div(_tmp, __d);							\
				_tmp;										\
```

### MyOS2:177:E06

base 转入 uint32_t。先用 uint64_t 分子求余存入 uint32_t __rem，再写回商，最后以 __rem 为本层表达式值。

time@a039d9803ade，Blob `0bfc03b66e5f`。完整定义 L44–50，原字节摘要 `eb07a43e870a`。引文 L45–49，160 B、5 LF、40 TAB，摘要 `fcf6bd00eea6`。

[VERIFIED mykernel/include/linux/kernel/asm-generic/div64.h::do_div]
```c
				uint32_t __base = (base);			\
				uint32_t __rem;						\
				__rem = ((uint64_t)(n)) % __base;	\
				(n) = ((uint64_t)(n)) / __base;		\
				__rem;								\
```

六窗按 ID 合计 856 B、26 LF、180 TAB，拼接摘要 `fb222394d427`。

## 普通定位和范围

| 定位 | 来源对象及物理行 | 说明 |
| --- | --- | --- |
| MyOS2:177:O01 | `mykernel/include/linux/kernel/math.h`，Blob `a83a89133d87`，L48–77 | 任意倍数接口用途和最近商的混合符号限制。正步长取自合同第三节。 |
| MyOS2:177:O02 | `mykernel/include/linux/kernel/math64.h`，Blob `597ff38492e5`，L5–7 | 同处直接包含 types.h、math.h、asm-generic/div64.h。 |
| MyOS2:177:O03 | `mykernel/include/linux/kernel/types.h`，Blob `ef531baa8317`，L122–125 | uint32_t 指 u32，__GNUC__ 支路的 uint64_t 指 u64。L123 为空行。 |
| MyOS2:177:O04 | `mykernel/include/linux/kernel/asm-generic/int-ll64.h`，Blob `101d49bbd30f`，L18–21 | s32/u32/s64/u64 各取对应 __s32/__u32/__s64/__u64。 |
| MyOS2:177:O05 | `mykernel/include/uapi/asm-generic/int-ll64.h`，Blob `14802a5ae5f4`，L26–35 | __s32 和 __u32 经 signed/unsigned int 声明。两支的 __s64 和 __u64 是 long long 基础类型。 |
| MyOS2:177:O06 | `mykernel/include/linux/kernel/asm-generic/div64.h`，Blob `0bfc03b66e5f`，L30–50 | 文档列双输出与 n 多次出现的实参约束，所选定义在 L44–50。 |
| MyOS2:177:O07 | `mykernel/include/linux/kernel/math.h`，Blob `a83a89133d87`，L88–91 | u64 分子入口的说明与 32 位除数限制。 |
| MyOS2:177:O08 | `mykernel/include/linux/kernel/math.h`，Blob `a83a89133d87`，L5–6 | math.h 引入 types.h 与同名内核 UAPI 路径。 |
| MyOS2:177:O09 | `mykernel/include/linux/kernel/asm-generic/div64.h`，Blob `0bfc03b66e5f`，L26–27 | 通用头引入 types.h 和 compiler.h。 |
| MyOS2:177:O10 | `mykernel/include/linux/kernel/asm-generic/int-ll64.h`，Blob `101d49bbd30f`，L11–11 | 内核定宽类型头转引 UAPI 定义。 |

82 的证据 L215–227 分别定位 `round_up` 和 `round_down` 的二幂掩码。86 的证据 L325–358 定位 `roundup_pow_of_two` 的常量枝和通用枝。176 的证据 L495–531 将同一 `do_div` 叶子用于宽乘积求商。此处 C 的外围入口用一次调整后的分子和一次局部写回。

## R176-01

按 247 合同 §一和 176 主审 L220，以下补录可从本件独取。目标原段为 176 证据件 L596–615（Blob `75b999bf0d6e`）。五条记录各从两个冻结载体读取，解码后相合。表中的历史 E08、E10–E12 来源见 175 证据 L323–383。

- **F** · `claude/dazzling-cori-q0dnyt@bebc77514916:agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/facts-and-boundaries.yaml`，Blob `ee09154ccf62`。按 YAML 的 graph.edges 映射取 ID 与字段。
- **D** · `claude/dazzling-cori-q0dnyt@bebc77514916:agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/kernel-wide-product-scaling-paths.dot`，Blob `5ca2d2d50424`。从 DOT 的引号端点和边属性分别取值。

比对按 ID，统一将 DOT 的 `locators` 空格串拆成有序定位列表。表中空串是两个载体的实际 `operand` 字段。余下字段按原值比对。

| ID | F 行 | D 行 | 源端 | 目标端 | 边种 | 值式 | 守卫 | 加数角色 operand | 原定位 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `year.leap_yoc` | L727–735 | L684 | `rtc.yoc` | `rtc.is_leap_year_local` | `CONDITIONAL_VALUE` | `year_of_century % 4 == 0` | `year_of_century != 0` | `""` | `MyOS2:175:E08` |
| `year.leap_century` | L736–744 | L685 | `rtc.century` | `rtc.is_leap_year_local` | `CONDITIONAL_VALUE` | `century % 4 == 0` | `year_of_century == 0` | `""` | `MyOS2:175:E08` |
| `normalize.year_guard` | L745–754 | L686 | `rtc.jan_feb` | `gregorian.year` | `VALUE_FLOW` | `year + is_Jan_or_Feb` | `always` | `is_Jan_or_Feb` | `MyOS2:175:E10`, `MyOS2:175:E11` |
| `normalize.month_guard` | L755–764 | L687 | `rtc.jan_feb` | `gregorian.mon0` | `GUARD_CONTROL` | `is_Jan_or_Feb ? month - 12 : month` | `is_Jan_or_Feb` | `""` | `MyOS2:175:E10`, `MyOS2:175:E11` |
| `normalize.yday_guard` | L765–774 | L688 | `rtc.jan_feb` | `gregorian.yday0` | `GUARD_CONTROL` | `is_Jan_or_Feb ? day_of_year - 306 : day_of_year + 31 + 28 + is_leap_year` | `is_Jan_or_Feb` | `""` | `MyOS2:175:E10`, `MyOS2:175:E12` |

F 实取 5/5，D 实取 5/5。缺边 0，增边 0，对应字段差异 0。两份各从自己的原秒数行取样，分别命中两种闰年守卫 2/2。176 的全图统计为每件 52 节点、71 边（旧证据 L615）。

F 的原秒数在 L339–343，D 的在 L269–273。按固定 RTC（`rtc`，Blob `7403f071caae`，定义 L55–144）的 L99–108、111–112、114–116、122、125–127、129–130、133–136，先从天数算世纪、世纪内年、三月起日和计算月，再以各份图所取守卫及完整表达式计算。以纪元整日推公历日期作为参照，逐份得到同一结果。按 176 旧证据 L600–615 保留以下数值和方向。

| 例 | 输入秒／整日 | 世纪／世纪内年 | 取模数／余数／等零 | 三月日起日／计算年／月／加数 | 公历年／零基月／零基日序／一基日序 | 旧简写一基日序 | 旧简写减正确 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MyOS2:175:T04 | 946684799／10956 | 19／99 | 99／3／假 | 305／1999／11／0 | 1999／11／364／365 | 366 | +1 |
| MyOS2:175:T05 | 946684800／10957 | 19／99 | 99／3／假 | 306／1999／12／1 | 2000／0／0／1 | 1 | +0 |
| MyOS2:175:T07 | 951868800／11017 | 20／0 | 20／0／真 | 0／2000／2／0 | 2000／2／60／61 | 60 | -1 |
| MyOS2:175:T10 | 4107542400／47541 | 21／0 | 21／1／假 | 0／2100／2／0 | 2100／2／59／60 | 61 | +1 |

F 和 D 各自的 T04、T07、T10 一基日序正确／旧简写为 365／366、61／60、60／61，旧简写减正确为 +1、−1、+1。T04、T05 的三月起日跨 305→306，计算年各为 1999，分别加 0、1。两份图的 T04、T05 各四个输出，减对应公历参照所得都是 (0, 0, 0, 0)。补录状态为 `SUBMITTED_FOR_177_REVIEW`。

## 取整样例的独立验算

A 从原输入商余求相邻倍数。B 对两个绝对值作整商和余数，以两倍余数比较除数幅值，再按商符号恢复。C 从原分子作阈值比较，以调整后恒等式另核商写回和表达式余数。表中差量均为源码模型结果减独立参照，B 的短路与中间类型见事实件。

| 例 | 独立参照取值 | 差量 |
| --- | --- | --- |
| MyOS2:177:A01 | 原商余 2、4，下界 10、上界 15。 | 上界 0，下界 0 |
| MyOS2:177:A02 | 原商余 3、0，下界 15、上界 15。 | 上界 0，下界 0 |
| MyOS2:177:B01 | 幅值商余 3、1，2r=2，除数幅值=2，商符号 1，得 4。 | 商 0 |
| MyOS2:177:B02 | 幅值商余 3、1，2r=2，除数幅值=2，商符号 -1，得 -4。 | 商 0 |
| MyOS2:177:B03 | 幅值商余 3、1，2r=2，除数幅值=2，商符号 -1，得 -4。 | 商 0 |
| MyOS2:177:B04 | 幅值商余 3、1，2r=2，除数幅值=2，商符号 1，得 4。 | 商 0 |
| MyOS2:177:B05 | 幅值商余 0、0，2r=0，除数幅值=5，商符号 0，得 0。 | 商 0 |
| MyOS2:177:B06 | 幅值商余 0、0，2r=0，除数幅值=5，商符号 0，得 0。 | 商 0 |
| MyOS2:177:C01 | 原商余 4294967296、2，2r=4 与 5 比较，最近商 4294967296。调整后分子 21474836484 = 5×4294967296+4。 | 商 0，等式余差 0 |
| MyOS2:177:C02 | 原商余 4294967296、3，2r=6 与 5 比较，最近商 4294967297。调整后分子 21474836485 = 5×4294967297+0。 | 商 0，等式余差 0 |

## 两份新图的回读

将 YAML 图和 DOT 引号边分别解析。事实件与 DOT 均取出 43 个节点、60 条边，每图有 68 次来源定位。以稳定 ID 对齐，缺边 0、增边 0、端点／种类／值式／守卫／定位字段差量 0。节点缺、增、字段差量为 0、0、0。

边义回源时，E01 的整商乘回与 E02 的取余相减各到自己的返回端。E03、E04 的两个类型测试和随后符号比较按源码短路。E05 的调用点与 E06 的通用宏体以展开边连接，E06 的写回边和余数表达式边分别到 E05 的外围返回与丢弃端。4 条虚线边对应独立数学验算。

## 启动原句与分支对照

直接 master 的公约 §1 第 2 条 L6，Blob `ca21465d1319`。

> 2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。

time@a039d9803ade 的 `mykernel/scripts/options_flags.cmake` L41，Blob `6019436417ad`。含 LF 的整行摘要 `cbbe2a0a6613`，本侧整行命中 1，对侧 0。

```
	-m64 -mcmodel=kernel -fno-pie -fno-pic \
```

master@e8e60cd19540 的 `mykernel/scripts/options_flags.cmake` L40，Blob `69f129d529fe`。含 LF 的整行摘要 `c507a180ec1d`，本侧整行命中 1，对侧 0。

```
	-m64 -mcmodel=large -fPIE \
```

time@a039d9803ade 的 `mykernel/debug/panic.c` L79，Blob `2e9d5b195559`。含 LF 的整行摘要 `fbc05cdd7f27`，本侧整行命中 1，对侧 0。

```
	this_cpu = smp_processor_id();
```

master@e8e60cd19540 的 `mykernel/debug/panic.c` L79，Blob `a66882bf491d`。含 LF 的整行摘要 `274d8814828a`，本侧整行命中 1，对侧 0。

```
	this_cpu = raw_smp_processor_id();
```
