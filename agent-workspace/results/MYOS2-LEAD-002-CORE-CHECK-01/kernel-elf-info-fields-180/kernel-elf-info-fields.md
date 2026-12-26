---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-ELF-INFO-FIELDS-180
record_type: bounded_elf_field_analysis
evidence_class: 固定源码定位、两路数学复算及 179 正式勘误的历史原件
produced_by: gpt-6.2-sol
model_per_owner: gpt-6.2-sol / max
authored_by: MYOS2-LEAD-002-CODEX-EXEC-40
author_task_id: 01a26888-461a-78c2-95af-461bf6baf941
client_model: gpt-6.2-sol
client_reasoning_effort: max
backend_attestation: UNATTESTED
published_by: MYOS2-A-X14
publication_status: PENDING_PUBLICATION_AND_ACTUAL_G04
mainline_acceptance: PENDING
date: '2026-12-12'
date_timezone: Asia/Shanghai
phase: 2
base_snapshot: time（分支名）
source_pin_short12: a039d9803ade
inputs_read:
- mykernel/include/uapi/linux/elf.h
- mykernel/include/linux/kernel/types.h
- mykernel/include/uapi/asm-generic/int-ll64.h
- agent-workspace/lead/MYOS2-LEAD-002/250-kernel-elf-info-fields-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/249-kernel-uuid-guid-field-layout-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/kernel-uuid-guid-field-layout.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BIT-ROTATION-SIGN-EXTENSION-178-review.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bit-rotation-sign-extension-178/deferred-findings.yaml
input_identities:
  H:
    branch: time
    commit_short12: a039d9803ade
    path: mykernel/include/uapi/linux/elf.h
    blob_short12: eff5e1ff56b8
    physical_lines:
    - - 1
      - 6
    - - 8
      - 23
    - - 119
      - 137
    - - 159
      - 210
  K:
    branch: time
    commit_short12: a039d9803ade
    path: mykernel/include/linux/kernel/types.h
    blob_short12: ef531baa8317
    physical_lines:
    - - 5
      - 8
    - - 101
      - 102
  T:
    branch: time
    commit_short12: a039d9803ade
    path: mykernel/include/uapi/asm-generic/int-ll64.h
    blob_short12: 14802a5ae5f4
    physical_lines:
    - - 14
      - 14
    - - 26
      - 35
  contract:
    branch: agent/MYOS2-LEAD-002
    commit_short12: ee2b7f4f92fc
    path: agent-workspace/lead/MYOS2-LEAD-002/250-kernel-elf-info-fields-contract.md
    blob_short12: f1afed8f778e
    physical_lines:
    - - 1
      - 307
  contract249:
    branch: agent/MYOS2-LEAD-002
    commit_short12: 35b0e04ffff8
    path: agent-workspace/lead/MYOS2-LEAD-002/249-kernel-uuid-guid-field-layout-contract.md
    blob_short12: 10e014e37363
    physical_lines:
    - - 171
      - 180
    - - 240
      - 249
  old_main:
    branch: claude/dazzling-cori-q0dnyt
    commit_short12: 6ffe327fdab7
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/kernel-uuid-guid-field-layout.md
    blob_short12: 0e289d4a7ebd
    physical_lines:
    - - 1
      - 60
    - - 224
      - 228
  review179:
    branch: agent/MYOS2-LEAD-002
    commit_short12: ee2b7f4f92fc
    path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179-review.md
    blob_short12: 5b9b564cd19d
    physical_lines:
    - - 1
      - 267
  review178:
    branch: agent/MYOS2-LEAD-002
    commit_short12: 35b0e04ffff8
    path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BIT-ROTATION-SIGN-EXTENSION-178-review.md
    blob_short12: 8653f1ffce60
    physical_lines:
    - - 54
      - 84
    - - 363
      - 369
  deferred178:
    branch: claude/dazzling-cori-q0dnyt
    commit_short12: 44222d7c168a
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bit-rotation-sign-extension-178/deferred-findings.yaml
    blob_short12: c55110b0bba0
    physical_lines:
    - - 472
      - 506
    - - 507
      - 540
    - - 541
      - 569
read_channel: 本人取固定 Git 提交与 Blob 原字节、只读 GitHub 首次 G00 原始回读及本机固定规范。
status: final
open_questions:
- 活动头、语言模式、位宽、工具链、ABI 及实际对象布局待证。
- 真实 ELF 对象、调用点、题外参数、文件读写及装载或重定位处理待证。
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
anchor_index:
  E01:
    object: H
    symbol: ELF_ST_BIND
    physical_lines:
    - - 132
      - 132
  E02:
    object: H
    symbol: ELF_ST_TYPE
    physical_lines:
    - - 133
      - 133
  E03:
    object: H
    symbol: ELF32_ST_BIND
    physical_lines:
    - - 134
      - 134
  E04:
    object: H
    symbol: ELF32_ST_TYPE
    physical_lines:
    - - 135
      - 135
  E05:
    object: H
    symbol: ELF64_ST_BIND
    physical_lines:
    - - 136
      - 136
  E06:
    object: H
    symbol: ELF64_ST_TYPE
    physical_lines:
    - - 137
      - 137
  E07:
    object: H
    symbol: ELF64_R_SYM
    physical_lines:
    - - 163
      - 163
  E08:
    object: H
    symbol: ELF64_R_TYPE
    physical_lines:
    - - 164
      - 164
  O01:
    object: H
    physical_lines:
    - - 1
      - 6
    - - 8
      - 23
    supports: 头守卫、包含拼写及 ELF64 基础别名
  O02:
    object: H
    physical_lines:
    - - 119
      - 130
    supports: 三个具名绑定号、七个具名符号类型号
  O03:
    object: H
    physical_lines:
    - - 192
      - 210
    supports: Elf32_Sym 注释块及 Elf64_Sym 声明，包括 unchar st_info
  O04:
    object: K
    physical_lines:
    - - 5
      - 8
    - - 101
      - 102
    supports: 非汇编守卫和 unchar 的 unsigned char 候选定义
  O05:
    object: T
    physical_lines:
    - - 14
      - 14
    - - 26
      - 35
    supports: 条件及候选 32 位 int、unsigned int 与 64 位 long long 拼写
  O06:
    object: H
    physical_lines:
    - - 159
      - 176
    supports: 注释的 ELF32 重定位宏及 Elf32_Rel，实际 Elf64_Rel 的 r_info 与 r_offset
  O07:
    object: H
    physical_lines:
    - - 178
      - 190
    supports: 注释的 Elf32_Rela，实际 Elf64_Rela 的 r_info、r_offset、r_addend
  G01:
    object: contract
    physical_lines:
    - - 208
      - 222
    supports: 题给稳定实参、整数模型、五个字节及数字键
  G02:
    object: contract
    physical_lines:
    - - 212
      - 212
    - - 224
      - 232
    supports: 题给五个 Rel/Rela 值、加数、定宽逆式和键比较范围
review_item: CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-01
---

# ELF 符号属性与重定位信息字段

五个 `st_info` 字节的高四位给绑定号，低四位给符号类型号。五个 `r_info` 值的高半部给符号索引，低半部给重定位类型号。两条算法对十例的对应字段都得出相同结果，定宽回拼都还原原值。C05 的索引 `00000003` 在题给五键中无匹配。

## A / B　符号字节的类型和转交

H L202–210 的 `Elf64_Sym` 在 L205 以 `unchar` 声明 `st_info`。K L5–8、101–102 给出非汇编范围内的 `typedef unsigned char unchar`。按合同取 8 位无符号字节、32 位 `int` 与 `unsigned int`，实参均为稳定单变量。E01 的 `x >> 4` 先把字节提升为能表示 0–255 的 `int`，移位的结果为 `int`。E02 先显式把 `x` 转成 `unsigned int`。`0xf` 的字面类型为 `int`，经通常算术转换参与按位与时变成 `unsigned int`，结果亦为 `unsigned int`。

H L134–137 的四个包装只转交原变量。H L192–200 的 `Elf32_Sym` 各行有注释符，L202–210 给出 ELF64 成员声明。因此 B 的 ELF32 一列由该拼写的宏入口和同一题给字节算得。H L120–130 的值名按两组分别比较。B03 的绑定号 15 与 `STB_LOCAL=0`、`STB_GLOBAL=1`、`STB_WEAK=2` 逐项不等，符号类型号 5 对应 `STT_COMMON`。

## C　两个重定位记录的共同信息

H L172–176 与 L185–190 各以 `Elf64_Xword` 声明 `r_info`。H L22–23 给出 `__u64` 和 `__s64` 两个别名。T L26–35 的两种预处理支路分别保留同样的 `unsigned long long` 和 `signed long long` 拼写。合同规定对应模型宽度均为 64 位。E07 的右移左操作数保持 `unsigned long long`，结果同型。E08 的无后缀 `0xffffffff` 在此模型中能由 `unsigned int` 表示，超出 `int`。与 64 位操作数按位与时，掩码转为 `unsigned long long`，结果为 `unsigned long long`。输出的八个十六进制字符固定显示了每个 32 位字段值，表达式结果类型仍为 64 位。

两条宏的实参均来自给定的 `r_info`。结构另列的 `r_offset` 及 Rela 的 `Elf64_Sxword r_addend` 无传入边。C01/C02 的信息值相同，C02 另有题给加数 −3。C03 高、低半部的首位均为 1，C04 低半部全 1。H L160–161 的两个 ELF32 重定位宏拼写在逐行注释中。C01 的符号类型号 2 来自命中 A02 后读取其题给 `st_info=0x12` 低四位，名称为 `STT_FUNC`。C01 的重定位类型号 2 来自 `r_info=0x0000000100000002` 的低半部，表中保留数号。

## 十行复算

符号字节第一路按源码移位和掩码，第二路直接把原两字符各转一个十六进制位。按 `16×绑定号+符号类型号` 回拼。重定位信息第一路按源码移位和与掩码，第二路从原 16 个字符切成两个八字符组并各自转数。按 `索引×2^32+重定位类型号` 回拼。高半部只和表中的五个模型键作数值相等比较，事实件逐键保留布尔结果。反拼是合同比对的数学值式。

| 例 | 题给键 | 原字节 | 源式 绑定／类型 | 字符法 | 源式减字符法 | 反拼／差 | 源码具名项 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| A01 | `00000000` | `00` | 0／0 | 0／0 | 0／0 | `00`／0 | STB_LOCAL、STT_NOTYPE |
| A02 | `00000001` | `12` | 1／2 | 1／2 | 0／0 | `12`／0 | STB_GLOBAL、STT_FUNC |
| B01 | `00000002` | `21` | 2／1 | 2／1 | 0／0 | `21`／0 | STB_WEAK、STT_OBJECT |
| B02 | `00000007` | `26` | 2／6 | 2／6 | 0／0 | `26`／0 | STB_WEAK、STT_TLS |
| B03 | `80000001` | `f5` | 15／5 | 15／5 | 0／0 | `f5`／0 | 三项均不匹配、STT_COMMON |

| 例 | Rel／Rela 与题给加数 | 原 `r_info` | 源式 高／低 | 分组法 高／低 | 源式减分组法 | 反拼／差 | 高半部命中 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| C01 | `Elf64_Rel` | `0000000100000002` | `00000001`／`00000002` | `00000001`／`00000002` | 0／0 | `0000000100000002`／0 | A02 |
| C02 | `Elf64_Rela`／-3 | `0000000100000002` | `00000001`／`00000002` | `00000001`／`00000002` | 0／0 | `0000000100000002`／0 | A02 |
| C03 | `Elf64_Rela`／9 | `8000000180000000` | `80000001`／`80000000` | `80000001`／`80000000` | 0／0 | `8000000180000000`／0 | B03 |
| C04 | `Elf64_Rel` | `00000007ffffffff` | `00000007`／`ffffffff` | `00000007`／`ffffffff` | 0／0 | `00000007ffffffff`／0 | B02 |
| C05 | `Elf64_Rela`／0 | `0000000300000001` | `00000003`／`00000001` | `00000003`／`00000001` | 0／0 | `0000000300000001`／0 | 给定集合无匹配 |

### B 三路结果和四条源转交

以下每格按绑定号与类型号排列。其结果类型依次为 `int` 与 `unsigned int`。输入为同一字节的稳定变量。

| 例 | ELF32 包装 | ELF64 包装 | 通用入口 | 两组包装分别减通用入口 |
| --- | --- | --- | --- | --- |
| B01 | 2／1 | 2／1 | 2／1 | ELF32 0／0、ELF64 0／0 |
| B02 | 2／6 | 2／6 | 2／6 | ELF32 0／0、ELF64 0／0 |
| B03 | 15／5 | 15／5 | 15／5 | ELF32 0／0、ELF64 0／0 |

实际定义的转交按原实参 `x` 保序。

- `ELF32_ST_BIND(x) → ELF_ST_BIND(x)`（E03，H L134）。
- `ELF32_ST_TYPE(x) → ELF_ST_TYPE(x)`（E04，H L135）。
- `ELF64_ST_BIND(x) → ELF_ST_BIND(x)`（E05，H L136）。
- `ELF64_ST_TYPE(x) → ELF_ST_TYPE(x)`（E06，H L137）。

## 179 主件 L226 勘误

`CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-01` 由 179 具名独审在 L193 登记。旧主件 `old_main` L226 消费了三项边界。`contract249` L180 规定逐件保留历史条目标识及来源。下表逐项从 `deferred178` 原件解出，`review178` L367 提供交叉定位。

| 原全限定 ID | L226 所用边界 | 原状态 | 固定执行原件及行 |
| --- | --- | --- | --- |
| `MyOS2:178:U178-01` | 实际活动头、工具链、语言模式和 ABI | `needs_evidence` | `exec@44222d7c168a`，Blob `c55110b0bba0`，L472–506 |
| `MyOS2:178:U178-02` | 超出目标有符号类型可表示范围的转换及实现处理 | `needs_evidence` | `exec@44222d7c168a`，Blob `c55110b0bba0`，L507–540 |
| `MyOS2:178:U178-03` | 负有符号数右移的实现语义 | `needs_evidence` | `exec@44222d7c168a`，Blob `c55110b0bba0`，L541–569 |

三项继续沿原件的重开条件。勘误已提交第 180 批独审，R179-01 仍开放。

[179 旧主件 L226](https://github.com/08822407d/MyOS2/blob/6ffe327fdab7/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/kernel-uuid-guid-field-layout.md#L226) · [179 正式退回依据](https://github.com/08822407d/MyOS2/blob/ee2b7f4f92fc/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179-review.md#L193) · [178 三项原件](https://github.com/08822407d/MyOS2/blob/44222d7c168a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bit-rotation-sign-extension-178/deferred-findings.yaml#L472-L569)

## 结论适用范围

以上结论适用于固定声明、给定整数模型及合同十例。实际活动头、语言模式、工具链、对象布局和 ABI 需要构建证据。查键仅对应题给数据，真实符号表访问、文件解析、加载及重定位处理待证。完整本地 P9 与项目运行为 `NOT_RUN`。
