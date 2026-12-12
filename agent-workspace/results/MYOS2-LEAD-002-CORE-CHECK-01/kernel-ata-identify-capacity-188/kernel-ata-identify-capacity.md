---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188
record_type: ata_capacity_maintainer_report
evidence_class: 固定源码语义、普通值两路复算、历史表旁定位
produced_by: gpt-6.2-sol
model_per_owner: gpt-6.2-sol / max
authored_by: MYOS2-LEAD-002-CODEX-EXEC-48
author_task_id: 01a269f9-12ad-77a1-a5f2-760fbd8f70ce
client_model: gpt-6.2-sol
client_reasoning_effort: max
backend_attestation: UNATTESTED
publication_assignment: MYOS2-A-X14
publication_status_at_freeze: PENDING
publication_exec_commit: PENDING_AT_FREEZE
author_G04: PENDING_POST_PUBLICATION
mainline_acceptance: PENDING
date: '2026-12-12'
date_timezone: Asia/Shanghai
phase: 2
base_snapshot: time（分支名）
source_pin_short12: a039d9803ade
release_lead_short12: 831878d0be43
exec_parent_short12: c7ec472fb901
status: final
inputs_read: [agent-workspace/lead/MYOS2-LEAD-002/258-kernel-ata-identify-capacity-contract.md, agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-ALIAS-CHECKSUM-187-review.md,
  agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/kernel-fat-alias-checksum.md, agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/facts-and-boundaries.yaml,
  mykernel/include/linux/drivers/ata.h, mykernel/drivers/ata/libata-core.c, mykernel/include/linux/drivers/libata.h, mykernel/include/linux/kernel/asm-generic/int-ll64.h,
  mykernel/include/uapi/asm-generic/int-ll64.h, agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/facts-and-boundaries.yaml]
input_identities:
  I258:
    path: agent-workspace/lead/MYOS2-LEAD-002/258-kernel-ata-identify-capacity-contract.md
    version: 831878d0be43
    commit_short12: 831878d0be43
    blob_short12: fe76ea68b23b
    sha256_short12: 414671a75c22
    bytes: 35453
    identity:
    - line: 4
      text: 'followup_id: CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188'
    use: 本题输入、判断、表旁定位及阶段范围
    use_lines:
    - - 162
      - 187
    - - 193
      - 211
    - - 229
      - 244
  R187:
    path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-ALIAS-CHECKSUM-187-review.md
    version: 831878d0be43
    commit_short12: 831878d0be43
    blob_short12: d8acff64ffe7
    sha256_short12: f42f2a1dc6b8
    bytes: 28932
    identity:
    - line: 29
      text: CORE-KERNEL-FAT-ALIAS-CHECKSUM-187
    - line: 91
      text: CORE-KERNEL-FAT-ALIAS-CHECKSUM-187
    - line: 94
      text: MYOS2-LEAD-002-CODEX-REVIEW-187
    use: 判退及采纳、文档判闭条件、187 已有技术裁定
    use_lines:
    - - 76
      - 86
    - - 200
      - 210
  Main187:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/kernel-fat-alias-checksum.md
    version: c7ec472fb901
    commit_short12: c7ec472fb901
    blob_short12: fabccb98618e
    sha256_short12: 89134dc7deba
    bytes: 17955
    identity:
    - line: 4
      text: 'followup_id: CORE-KERNEL-FAT-ALIAS-CHECKSUM-187'
    use: 原七案与原合计行
    use_lines:
    - - 314
      - 322
    - - 330
      - 332
  Facts187:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/facts-and-boundaries.yaml
    version: c7ec472fb901
    commit_short12: c7ec472fb901
    blob_short12: 9b85d338e083
    sha256_short12: 0f882f9f65e0
    bytes: 36774
    identity:
    - line: 3
      text: 'followup_id: CORE-KERNEL-FAT-ALIAS-CHECKSUM-187'
    use: 与七案和十二项合计对照的定点
    use_lines:
    - - 195
      - 237
    - - 238
      - 280
    - - 281
      - 365
    - - 366
      - 450
    - - 451
      - 535
    - - 536
      - 620
    - - 621
      - 715
    - - 717
      - 728
  A:
    path: mykernel/include/linux/drivers/ata.h
    version: a039d9803ade
    commit_short12: a039d9803ade
    blob_short12: 3914125da6b4
    sha256_short12: 5a395f378934
    bytes: 35708
    identity:
    - line: 39
      text: ATA_ID_WORDS
    - line: 51
      text: ATA_ID_CAPABILITY
    - line: 54
      text: ATA_ID_FIELD_VALID
    - line: 74
      text: ATA_ID_COMMAND_SET_2
    - line: 82
      text: ATA_ID_LBA_CAPACITY_2
    - line: 558
      text: ata_id_has_lba
    - line: 575
      text: ata_id_u32
    - line: 579
      text: ata_id_u64
    - line: 686
      text: ata_id_has_lba48
    - line: 939
      text: ata_id_current_chs_valid
    use: 字下标、能力短路及合成
    use_lines:
    - - 39
      - 82
    - - 558
      - 558
    - - 575
      - 584
    - - 686
      - 692
    - - 939
      - 948
  C:
    path: mykernel/drivers/ata/libata-core.c
    version: a039d9803ade
    commit_short12: a039d9803ade
    blob_short12: 7a887ba536b6
    sha256_short12: 024bf7b1c0ed
    bytes: 14040
    identity:
    - line: 66
      text: ata_id_n_sectors
    - line: 220
      text: ata_dev_configure
    use: 容量函数与两次写入
    use_lines:
    - - 66
      - 81
    - - 220
      - 225
    - - 291
      - 299
    - - 333
      - 333
  D:
    path: mykernel/include/linux/drivers/libata.h
    version: a039d9803ade
    commit_short12: a039d9803ade
    blob_short12: 5dc4e0c52afc
    sha256_short12: 6f97920a0ea2
    bytes: 72567
    identity:
    - line: 953
      text: n_sectors
    - line: 979
      text: id[ATA_ID_WORDS]
    use: 容量字段和 id 数组
    use_lines:
    - - 953
      - 979
  T:
    path: mykernel/include/linux/kernel/asm-generic/int-ll64.h
    version: a039d9803ade
    commit_short12: a039d9803ade
    blob_short12: 101d49bbd30f
    sha256_short12: e169e4f1c4f8
    bytes: 906
    identity:
    - line: 17
      text: u16
    - line: 19
      text: u32
    - line: 21
      text: u64
    use: 候选位宽别名
    use_lines:
    - - 11
      - 21
  U:
    path: mykernel/include/uapi/asm-generic/int-ll64.h
    version: a039d9803ade
    commit_short12: a039d9803ade
    blob_short12: 14802a5ae5f4
    sha256_short12: 99eec9bd74a3
    bytes: 874
    identity:
    - line: 24
      text: __u16
    - line: 27
      text: __u32
    - line: 31
      text: __u64
    use: 候选基础类型
    use_lines:
    - - 23
      - 35
  Facts188:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/facts-and-boundaries.yaml
    version: FROZEN_AUTHOR_BYTES_BEFORE_PUBLICATION
    blob_short12: 371fd1e7ff5f
    sha256_short12: 1a6b548308fe
    bytes: 28395
    identity:
    - line: 3
      text: 'followup_id: CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188'
    use: 主表逐案取值及合计
    use_lines:
    - [243, 324]
    - [325, 394]
    - [395, 483]
    - [484, 573]
    - [574, 641]
    - [642, 708]
    - [709, 772]
    - - 774
      - 783
open_questions: [R187-01 的两张补正表已提交作者自检，待本批独审分别判定。, 'MyOS2:188:U188-01，活动头文件、有效整数环境及编译链接证据待取。', 'MyOS2:188:U188-02，实参识别字及设备字段两次写入的运行观察待取。']
D00: [R187-01]
---

# ATA 识别字怎样确定扇区数

七个固定输入覆盖四种取值路径。字 49 的第 9 位决定先走 LBA 还是柱面／磁头／扇区数（CHS）。进入 LBA 后，字 83 的有效标记、四字合成非零和支持位依次决定使用哪组容量。进入 CHS 后，当前几何的五项条件全部为真才使用当前组。设备字段在 L295 清零，L333 写回所选的扇区数。 [容量选择](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L66-L81) · [清零](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L295) · [回填](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L333)

## 模型范围

每案从有效静止的 256 个已解码 `u16` 值和 `n_sectors=9` 起算。`u16/u32/u64` 按 16/32/64 位，`int` 按 32 位。两种 LBA 合成把各字先转换到相应无符号类型，按相隔 16 位的位段合并。CHS 的 `u16` 在题设下提升为 `int`，乘法按左结合求中间值，题给两步中间值均可表示，然后返回 `u64`。独算由位号和除余确定能力真值，用 65,536 进位累加高低字，或对每道及每柱面分组相加。独算仅用来对照数值和选择。源码求值次数按实际分支计。 [合同题设](https://github.com/08822407d/MyOS2/blob/831878d0be43/agent-workspace/lead/MYOS2-LEAD-002/258-kernel-ata-identify-capacity-contract.md#L193-L211) · [字段定义](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L953-L979) · [候选整数别名](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/int-ll64.h#L11-L21) · [候选基础类型](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/int-ll64.h#L23-L35)

## ATA 七案

判断列按字 49 第 9 位、字 83 高两位有效、四字容量非零、字 83 第 10 位、字 53 第 0 位、当前柱面非零、当前磁头非零、当前磁头至多 16、每道扇区非零排列。A02 在字 83 标记处转两字，A03 在四字为零处转两字，A04 在字 83 的支持位处转两字。A05、A06 在相同有效位下用磁头数 16 和 17 分出当前与默认几何。A07 在当前几何有效位处提前转默认。 [能力判断](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L686-L692) · [CHS 判断](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L939-L948)

| 案 | 九项判断 | 容量来源和下标 | 源码值（扇区） | 独算值（扇区） | n_sectors 三态 | 事实原行 |
| --- | --- | --- | --- | --- | --- | --- |
| A01 | 真／真／真／真／未求值／未求值／未求值／未求值／未求值 | 四字 100/101/102/103 | 4600387192 | 4600387192 | 9 → 0 → 4600387192 | [cases.A01 L243–324](facts-and-boundaries.yaml#L243-L324) |
| A02 | 真／假／未求值／未求值／未求值／未求值／未求值／未求值／未求值 | 两字 60/61 | 19084374 | 19084374 | 9 → 0 → 19084374 | [cases.A02 L325–394](facts-and-boundaries.yaml#L325-L394) |
| A03 | 真／真／假／未求值／未求值／未求值／未求值／未求值／未求值 | 两字 60/61 | 19084374 | 19084374 | 9 → 0 → 19084374 | [cases.A03 L395–483](facts-and-boundaries.yaml#L395-L483) |
| A04 | 真／真／真／假／未求值／未求值／未求值／未求值／未求值 | 两字 60/61 | 19084374 | 19084374 | 9 → 0 → 19084374 | [cases.A04 L484–573](facts-and-boundaries.yaml#L484-L573) |
| A05 | 假／未求值／未求值／未求值／真／真／真／真／真 | 当前 CHS 54/55/56 | 40320 | 40320 | 9 → 0 → 40320 | [cases.A05 L574–641](facts-and-boundaries.yaml#L574-L641) |
| A06 | 假／未求值／未求值／未求值／真／真／真／假／未求值 | 默认 CHS 1/3/6 | 1360 | 1360 | 9 → 0 → 1360 | [cases.A06 L642–708](facts-and-boundaries.yaml#L642-L708) |
| A07 | 假／未求值／未求值／未求值／假／未求值／未求值／未求值／未求值 | 默认 CHS 1/3/6 | 1360 | 1360 | 9 → 0 → 1360 | [cases.A07 L709–772](facts-and-boundaries.yaml#L709-L772) |

## ATA 合计

四字在能力判断中求一次合成，若选中四字路径，再在返回式求一次。CHS 每个实际选中的三因数返回式计为一个乘积。两次字段写分别计数，计量单位是源码求值或赋值。 [四字探测](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L687-L691) · [取值路径](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L68-L79)

| 范围 | 案例 | 四字 | 两字 | 当前 CHS | 默认 CHS | 四字合成求值 | 两字合成求值 | CHS 返回乘积 | 清零写 | 结果写 | 事实原行 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| A01–A07 合计 | 7 | 1 | 3 | 1 | 2 | 4 | 3 | 3 | 7 | 7 | [totals L774–783](facts-and-boundaries.yaml#L774-L783) |

## R187-01 七案原行

旧批技术裁定为 `PASS_BOUNDED_SOURCE_MODEL`，正式裁定为 `RETURN_DOCUMENTATION`。本批在两张表中补上每处实际取数行。作者处置为 `OPEN / 已补正，待独审`。 [187 具名裁定与采纳](https://github.com/08822407d/MyOS2/blob/831878d0be43/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-ALIAS-CHECKSUM-187-review.md#L200-L210)

| 187 固定原件 | 提交（短 12） | Git Blob 短 12 | SHA-256 短 12 | 字节 | 身份行 |
| --- | --- | --- | --- | --- | --- |
| `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/kernel-fat-alias-checksum.md` | `c7ec472fb901` | `fabccb98618e` | `89134dc7deba` | 17955 | L4 |
| `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/facts-and-boundaries.yaml` | `c7ec472fb901` | `9b85d338e083` | `0f882f9f65e0` | 36774 | L3 |

长槽括号依次列物理槽下标、最终 id、校验字节。后两项为十六进制，初始 id 为十进制。短槽按该行原别名复制 11 个字节。每行同时给出旧主件和同案事实段。

| 案 | 原别名（十六进制） | len | A/B 返回（十六进制） | A/B 最高进位 | 校验读字节 | 递推次数 | 构槽内校验次数 | 长槽初始 id | 长槽终态（下标,十六进制 id,十六进制校验） | 短槽下标 | 总槽 | 两端原行 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| C01 | `00 00 00 00 00 00 00 00 00 00 00` | — | `00/00` | 0/0 | 11 | 10 | 0 | 不适用 | 不适用 | 不适用 | 不适用 | [旧主件 L316](https://github.com/08822407d/MyOS2/blob/c7ec472fb901/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/kernel-fat-alias-checksum.md#L316) · [cases.C01 L195–237](https://github.com/08822407d/MyOS2/blob/c7ec472fb901/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/facts-and-boundaries.yaml#L195-L237) |
| C02 | `FE FF 80 7F 01 7E 81 00 20 2E 41` | — | `2C/2C` | 3/3 | 11 | 10 | 0 | 不适用 | 不适用 | 不适用 | 不适用 | [旧主件 L317](https://github.com/08822407d/MyOS2/blob/c7ec472fb901/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/kernel-fat-alias-checksum.md#L317) · [cases.C02 L238–280](https://github.com/08822407d/MyOS2/blob/c7ec472fb901/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/facts-and-boundaries.yaml#L238-L280) |
| C03 | `41 42 20 20 20 20 20 20 20 20 20` | 2 | `91/91` | 0/0 | 11 | 10 | 1 | 1 | `(0,41,91)` | 1 | 2 | [旧主件 L318](https://github.com/08822407d/MyOS2/blob/c7ec472fb901/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/kernel-fat-alias-checksum.md#L318) · [cases.C03 L281–365](https://github.com/08822407d/MyOS2/blob/c7ec472fb901/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/facts-and-boundaries.yaml#L281-L365) |
| C04 | `42 41 20 20 20 20 20 20 20 20 20` | 2 | `51/51` | 0/0 | 11 | 10 | 1 | 1 | `(0,41,51)` | 1 | 2 | [旧主件 L319](https://github.com/08822407d/MyOS2/blob/c7ec472fb901/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/kernel-fat-alias-checksum.md#L319) · [cases.C04 L366–450](https://github.com/08822407d/MyOS2/blob/c7ec472fb901/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/facts-and-boundaries.yaml#L366-L450) |
| C05 | `41 2E 42 20 20 20 20 20 20 20 20` | 3 | `29/29` | 1/1 | 11 | 10 | 1 | 1 | `(0,41,29)` | 1 | 2 | [旧主件 L320](https://github.com/08822407d/MyOS2/blob/c7ec472fb901/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/kernel-fat-alias-checksum.md#L320) · [cases.C05 L451–535](https://github.com/08822407d/MyOS2/blob/c7ec472fb901/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/facts-and-boundaries.yaml#L451-L535) |
| C06 | `4B 45 52 4E 45 4C 7E 31 54 58 54` | 13 | `F4/F4` | 3/3 | 11 | 10 | 1 | 1 | `(0,41,F4)` | 1 | 2 | [旧主件 L321](https://github.com/08822407d/MyOS2/blob/c7ec472fb901/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/kernel-fat-alias-checksum.md#L321) · [cases.C06 L536–620](https://github.com/08822407d/MyOS2/blob/c7ec472fb901/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/facts-and-boundaries.yaml#L536-L620) |
| C07 | `4B 45 52 4E 45 4C 7E 31 54 58 54` | 14 | `F4/F4` | 3/3 | 11 | 10 | 1 | 2,1 | `(0,42,F4) (1,01,F4)` | 2 | 3 | [旧主件 L322](https://github.com/08822407d/MyOS2/blob/c7ec472fb901/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/kernel-fat-alias-checksum.md#L322) · [cases.C07 L621–715](https://github.com/08822407d/MyOS2/blob/c7ec472fb901/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/facts-and-boundaries.yaml#L621-L715) |

## R187-01 汇总原行

旧主件一行的十二项按 187 事实件中的字段名列出。

| 范围 | `cases` | `checksum_evaluations` | `builder_checksum_calls` | `input_byte_reads` | `initialization_assignments` | `recurrence_assignments` | `a_low8_add_carries` | `b_low8_add_carries` | `long_checksum_writes` | `short_name_copies` | `short_name_bytes_copied` | `slots_total` | 两端原行 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| C01–C07 合计 | 7 | 7 | 5 | 77 | 7 | 70 | 10 | 10 | 6 | 5 | 55 | 11 | [旧主件 L332](https://github.com/08822407d/MyOS2/blob/c7ec472fb901/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/kernel-fat-alias-checksum.md#L332) · [totals L717–728](https://github.com/08822407d/MyOS2/blob/c7ec472fb901/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/facts-and-boundaries.yaml#L717-L728) |
