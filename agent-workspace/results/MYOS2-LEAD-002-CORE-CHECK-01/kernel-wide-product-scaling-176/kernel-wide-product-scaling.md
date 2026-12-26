---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-WIDE-PRODUCT-SCALING-176
record_type: wide_product_scaling_main
evidence_class: 固定源事实、历史勘误、有限整数推导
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
- mykernel/include/linux/kernel/math64.h
- mykernel/include/linux/kernel/math.h
- mykernel/include/linux/kernel/asm-generic/div64.h
- mykernel/include/linux/kernel/types.h
- mykernel/include/linux/kernel/asm-generic/int-ll64.h
- mykernel/include/uapi/asm-generic/int-ll64.h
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
---

# 宽乘积怎样缩成 64 位结果

固定源码的三个入口先保留会影响结果的乘积高位。无符号右移从宽积取得位段，带符号入口在幅值缩放后恢复符号，乘除入口用第一次余数接续第二次除法。下文用 11 组普通整数核算实际返回的位模式，并补正 175 对局部闰年和年份加数的两处记录。

## 175 年历记录的两处补正

### R175-01 · 局部闰年检查余数是否为零

在 `rtc_time64_to_tm` 内，局部 `is_leap_year` 取 `year_of_century != 0 ? year_of_century % 4 == 0 : century % 4 == 0`。当世纪内年非零，`year.leap_yoc` 把 `year_of_century % 4 == 0` 送至局部布尔量。当世纪内年等于零，`year.leap_century` 把 `century % 4 == 0` 送至同一处。两条边都为 `CONDITIONAL_VALUE`。三例均按所选数的余数比较等零。年内日的三月至十二月分支加上 31、28 和该布尔量，最后再加 1 写入 `tm_yday`。

| 旧例 | 原秒数 | 世纪／世纪内年 | 取模操作数／余数 | 局部布尔 | `tm_yday` | 直接把余数转布尔所得 `tm_yday` |
| --- | ---: | --- | --- | --- | ---: | ---: |
| T04 | 946684799 | 19／99 | 世纪内年 99／3 | 假 | 365 | 366 |
| T07 | 951868800 | 20／0 | 世纪 20／0 | 真 | 61 | 60 |
| T10 | 4107542400 | 21／0 | 世纪 21／1 | 假 | 60 | 61 |

补正对象是 175 正文 L215 的简写及其事实件和 DOT 中的两条值边。固定 `time@a039d9803ade` 的定义为 `mykernel/drivers/rtc/lib.c::rtc_time64_to_tm` L55–144，Blob `7403f071caae`，局部条件在 L111–112。旧证据 `MyOS2:175:E08` 保留。[旧正文](../kernel-rtc-calendar-fields-175/kernel-rtc-calendar-fields.md#L215) · [旧两条值边](../kernel-rtc-calendar-fields-175/facts-and-boundaries.yaml#L1517) · [固定裁定](https://github.com/08822407d/MyOS2/blob/a2dbc69c5058/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-RTC-CALENDAR-FIELDS-175-review.md#L255)

### R175-02 · 年份重标的第二个加数

`is_Jan_or_Feb = day_of_year >= 306` 提供 0 或 1。给定样例每次都求 `year + is_Jan_or_Feb`，计算年和布尔加数都到同一次加法。两份图保留旧 ID `normalize.year_guard` 便于定位，边种改为无条件 `VALUE_FLOW`。同一布尔量作为两条 `GUARD_CONTROL` 的判别量。`normalize.month_guard` 选择 `is_Jan_or_Feb ? month - 12 : month` 到公历零起月。`normalize.yday_guard` 选择 `is_Jan_or_Feb ? day_of_year - 306 : day_of_year + 31 + 28 + is_leap_year` 到公历零起年内日。旧图两条年份分情况可说明加数的两值。新图用统一加法表示二者。

| 旧例 | 原秒数 | 计算年／三月日起算 d | 布尔加数 | 公历年／零起月 | 零起／一基年内日 |
| --- | ---: | --- | ---: | --- | --- |
| T04 | 946684799 | 1999／305 | 0 | 1999／11 | 364／365 |
| T05 | 946684800 | 1999／306 | 1 | 2000／0 | 0／1 |

来源是同一定义 L122、125–127、129–130、133–136，继承 `MyOS2:175:E10` 至 `MyOS2:175:E13`。两条退回分别以 `CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-01`、`CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-02` 提交本批独审。 [旧图对应边](../kernel-rtc-calendar-fields-175/kernel-rtc-calendar-fields-paths.dot#L214) · [旧证据](../kernel-rtc-calendar-fields-175/evidence.md#L349) · [新证据](evidence.md)

## 三个入口的计算前提

合同使用无副作用的普通整数。设 `W = 2^32`、`MASK64 = 2^64 - 1`，`lo32(x) = x % W`，`hi32(x) = x // W`（对 64 位无符号值）。模型取 `u32` 为 32 位，`u64` 和 `s64` 为 64 位，`s64` 经 `__s64` 对应 `signed long long`。`uint32_t` 是 `u32`，`uint64_t` 在 `__GNUC__` 一侧是 `u64`。题域采用所列通用定义及源码所用的 GNU 类型选择和语句表达式。A、B 位移均取 0–127 位，B 的绝对值和移位后幅值在 0 到 `s64` 最大值之间。C 的倍率和除数是正 `u32`，最终整数商可用 `u64` 表示。

软件 A 和 C 的分字联合体在 `__BIG_ENDIAN` 已定义时按 `u32 high, low` 声明，否则按 `u32 low, high`。计算以所选布局的具名成员对应数值高低字为前提。两种声明和实际布局分属固定文本和题设。A 的宽类型定义依自己的前提直接计算，软件 A 和 C 共用叶子 `mul_u32_u32`，先扩第一个因子到 `u64`。 [类型、成员次序及覆盖范围](evidence.md)

## A · 两个 u64 相乘，再取右移所得的 64 位

固定 `math64.h` L156 的配置判断要求 `CONFIG_ARCH_SUPPORTS_INT128` 和 `__SIZEOF_INT128__` 同时已定义。真侧 L164 的 `#ifndef mul_u64_u64_shr` 容许该通用定义时，先转换 `a` 到 `unsigned __int128` 再乘 `b`（此定义的形参名为 `mul`）。对 128 位乘积 `P=a×b` 右移 `s`，最后转 `u64`，结果是 `(P >> s) & MASK64`。外层 L170 的 `#else` 则到 L188 的同名覆盖门及软件定义。配置判断决定可见的定义，函数内部的位移量决定返回式。

软件定义写入 `a0.ll=a`、`b0.ll=b`，用 `al,ah,bl,bh` 表示两因子的低、高字。顺次求 `rl=al×bl`、`rm=al×bh`、`rn=ah×bl`、`rh=ah×bh`。两次链式赋值各先保存完整的 `u64 c`，再收成 32 位成员。

1. `c1 = hi32(rl) + lo32(rm) + lo32(rn)`。把 `lo32(c1)` 写入 `rl.l.high`，其低字仍为原 `rl.l.low`。第一次进位为 `c1 >> 32`。
2. `c2 = (c1 >> 32) + hi32(rm) + hi32(rn) + lo32(rh)`。把 `lo32(c2)` 写入 `rh.l.low`，把 `(c2 >> 32) + hi32(rh原值)` 写入 `rh.l.high`。
3. 得到 `H:L = rh.ll:rl.ll`。以 `W` 为底，`P = rl原值 + W×(rm+rn) + W²×rh原值`。两次和都小于 `3W`，可保存进 `u64`。四个 32 位系数按位权合成 `P < W⁴`，所以最后的最高系数也能写回一个 32 位字。

A01–A04 共用 `a=0x0000ffffffffffff`、`b=0x00010001fffffffd`。`al/ah/bl/bh` 依次为 `ffffffff/0000ffff/fffffffd/00010001`。原 `rl/rm/rn/rh` 为 `fffffffc00000003 / 00010000fffeffff / 0000fffefffd0003 / 00000000ffffffff`。`c1=00000002fffbfffe` 写 `fffbfffe` 并进位 2，`c2=000000010001ffff` 写 `0001ffff` 并进位 1，`rh.l.high` 最终为 `00000001`。重组 `H:L=000000010001ffff:fffbfffe00000003`。

| 例 | s（位） | 软件返回式 | 结果 u64（两定义） |
| --- | ---: | --- | --- |
| A01 | 0 | `L（低半）` | `0xfffbfffe00000003` |
| A02 | 4 | `(L >> 4) \| ((H << 60) & MASK64)` | `0xffffbfffe0000000` |
| A03 | 64 | `H >> 0` | `0x000000010001ffff` |
| A04 | 68 | `H >> 4` | `0x0000000010001fff` |

当 `0 < s < 64`，`L >> s` 填低 `64-s` 位，高半左移产生的低 64 位填其上方 `s` 位，二者按位或。较大位移下，`s & 63` 在模型内等于 `s−64`。零位移直接取 `L`。 [新证据 E01–E05](evidence.md#myos2176e01)

## B · 先缩放幅值，再恢复符号

`mul_s64_u64_shr(s64 a, u64 b, unsigned int shift)` 返回 `u64`。`abs(a)` 的首个候选 `__abs_choose_expr(a, long long, other)` 比较 `typeof(a)` 是否与该候选的 signed 或 unsigned 类型兼容。本题的 `a` 匹配 `signed long long`，赋给 `signed long long __x` 后计算 `__x < 0 ? -__x : __x`。幅值转为 A 的 `u64` 第一实参，第二、三实参沿用原 `b` 和 `shift`。A 的返回赋到 `u64 ret`。原 `a < 0` 时执行 `ret = -((s64) ret)`，先把幅值转为 `s64`，再取负，最后赋回 `u64`。赋值后的位模式由数学整数按 `2^64` 取模得到。其余情况直接返回该幅值。

| 例 | a（s64）、b（u64）、s（位） | 幅值乘积／右移后幅值 | a < 0 | 数学有符号结果 | 返回 u64 |
| --- | --- | --- | --- | ---: | --- |
| B01 | 5, 3, 1 | 15／7 | 假 | 7 | `0x0000000000000007` |
| B02 | -5, 3, 1 | 15／7 | 真 | -7 | `0xfffffffffffffff9` |
| B03 | -3, 2, 3 | 6／0 | 真 | 0 | `0x0000000000000000` |

B02 的幅值 15 先右移为 7，恢复符号得 −7。直接对 `−15 / 2` 向下取整会得 −8。B03 的幅值 6 右移 3 位成 0，负号分支仍返回全零。 [新证据 E06–E09](evidence.md#myos2176e06)

## C · 一段乘积拆成两次商和余数

`mul_u64_u32_div` 先以 `u.ll=a` 取高低字。初始 `rl.ll=lo32(a)×m`，`rh.ll=hi32(a)×m+hi32(rl原值)`。若 `P=a×m`，这时 `rh.ll=P//W`，`rl.l.low=P%W`。`do_div(n,base)` 把除数赋给局部 `uint32_t __base`，以原 `n` 求余，再写回 `n` 的整数商。宏表达式的值是此前保留的 `uint32_t` 余数。

1. 第一次展开以 `N1=rh.ll` 为被除数。宏把 `QH=N1//d` 写回 `rh.ll`，外围赋值把 `R1=N1%d` 写入 `rl.l.high`。
2. 第二次展开以 `N2=R1×W+lo32(rl原值)` 为被除数。宏把 `QL=N2//d` 写回 `rl.ll`，独立成句丢弃宏表达式的余数 `R2=N2%d`。
3. `rl.l.high = rh.l.low` 把 `QH` 的低字写入终商高字。低字保留 `QL`。函数返回 `rl.ll = QH×W+QL`。由 `R1<d` 得 `N2<d×W`，所以 `QL<W`。合同限定总商适配 `u64`，因此 `QH<W`。逐例可查 `P=d×Q+R2` 且 `0≤R2<d`。

| 例 | a（u64 十六进制） | m／d（u32） | N1 → QH／R1 | N2 → QL／R2 | 返回 u64 |
| --- | --- | --- | --- | --- | --- |
| C01 | `0x0000000000000011` | 5／4 | 0 → 0／0 | 85 → 21／1 | `0x0000000000000015` |
| C02 | `0x00000001fffffffb` | 5／4 | 9 → 2／1 | 8589934567 → 2147483641／3 | `0x000000027ffffff9` |
| C03 | `0x00000001fffffffb` | 5／7 | 9 → 1／2 | 12884901863 → 1840700266／1 | `0x000000016db6db6a` |
| C04 | `0x8000000000000005` | 3／4 | 6442450944 → 1610612736／0 | 15 → 3／3 | `0x6000000000000003` |

C02→C03 只把除数从 4 改到 7。`N1=9` 保持，第一次余数由 1 变 2，`N2` 因此增加 `2^32`。C04 的积为 `0x00000001800000000000000f`，跨过 64 位，除以 4 的 u64 商为 `0x6000000000000003`。使用相同的 `a`、倍率 3 及右移 2 位，A 也得到这一位模式。若先把积收成 64 位再除以 4，则为 `0x2000000000000003`。图中连接两者的是 `MODEL_COMPARE`。C 的源文实际调用分字叶子和两次 `do_div` 展开各有单独入口。 [新证据 E10–E13 与 C04 验算](evidence.md#myos2176e10)

固定接口和给定值域外的工具链选路、实际 ABI、生成代码及其他输入场景列在[待证账](deferred-findings.yaml)。证据件记下两种序列化的独取结果和作者静态复核。
