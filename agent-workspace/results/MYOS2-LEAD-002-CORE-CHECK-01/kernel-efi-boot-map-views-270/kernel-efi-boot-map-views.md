---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-EFI-BOOT-MAP-VIEWS-270
batch: 270
phase: 2
record_type: kernel_efi_boot_map_views
evidence_class: 固定声明及普通整数复算
produced_by: gpt-6.2-sol
model_per_owner: gpt-6.2-sol / max
client_model: gpt-6.2-sol
client_reasoning_effort: max
signed_by: MYOS2-LEAD-002-CODEX-EXEC-130
author_task_id: 01a2d120-6aa7-7771-8149-0c48d83275df
author_turn_id: 01a2d120-722b-70c2-8477-0577fed07cc9
backend_attestation: UNATTESTED
date: '2027-01-01'
date_timezone: Asia/Shanghai
base_snapshot: time
source_pin_short12: a039d9803ade
release_short12: 4082b4409303
exec_parent_short12: 367d0fc19dec
publication_commit: PENDING_PUBLICATION
status: final
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
inputs_read:
- path: agent-workspace/lead/MYOS2-LEAD-002/340-kernel-efi-boot-map-views-contract.md
  commit_short12: 4082b4409303
  git_blob_short12: d76702807cf2
  physical_lines: 419
  five:
  - 46834
  - 419
  - 0
  - 0
  - 8f9bb8515320
  last_byte_hex: 0a
  windows:
  - lines:
    - 112
    - 138
    byte_window:
    - 8589
    - 11421
    five:
    - 2832
    - 27
    - 0
    - 0
    - a3c9a4840ba5
    use:
    - 字段与边界口径
  - lines:
    - 144
    - 180
    byte_window:
    - 12034
    - 14201
    five:
    - 2167
    - 37
    - 0
    - 0
    - 1380cd106221
    use:
    - 两份独立题给值
  - lines:
    - 184
    - 198
    byte_window:
    - 14234
    - 16797
    five:
    - 2563
    - 15
    - 0
    - 0
    - 31436b9f9aef
    use:
    - 运算、停因、型与箭头
  - lines:
    - 206
    - 241
    byte_window:
    - 17246
    - 20958
    five:
    - 3712
    - 36
    - 0
    - 0
    - b8bf9b8e1ab7
    use:
    - 验算基准和样本
- path: mykernel/arch/x86_64/include/uapi/asm/bootparam.h
  commit_short12: a039d9803ade
  git_blob_short12: f820532760e9
  physical_lines: 220
  five:
  - 7223
  - 220
  - 0
  - 340
  - ba366b10effb
  last_byte_hex: 0a
  windows:
  - lines:
    - 98
    - 107
    byte_window:
    - 2249
    - 2458
    five:
    - 209
    - 10
    - 0
    - 16
    - 1636cd4af76c
    use:
    - 八原词
  - lines:
    - 121
    - 121
    byte_window:
    - 2805
    - 2826
    five:
    - 21
    - 1
    - 0
    - 0
    - 6bb5c8bc61dd
    use:
    - 外层父定义
  - lines:
    - 139
    - 140
    byte_window:
    - 3560
    - 3634
    five:
    - 74
    - 2
    - 0
    - 9
    - e55263a1f760
    use:
    - 起止模型注记
  - lines:
    - 167
    - 168
    byte_window:
    - 4797
    - 4858
    five:
    - 61
    - 2
    - 0
    - 5
    - 01b1c02c7ad6
    use:
    - 外层尾
- path: mykernel/include/uapi/asm-generic/int-ll64.h
  commit_short12: a039d9803ade
  git_blob_short12: 14802a5ae5f4
  physical_lines: 39
  five:
  - 874
  - 38
  - 0
  - 53
  - 99eec9bd74a3
  last_byte_hex: 2f
  windows:
  - lines:
    - 14
    - 14
    byte_window:
    - 296
    - 318
    five:
    - 22
    - 1
    - 0
    - 1
    - 740c8ad71275
    use:
    - 汇编条件行
  - lines:
    - 27
    - 27
    byte_window:
    - 594
    - 624
    five:
    - 30
    - 1
    - 0
    - 3
    - f9ff53293ba0
    use:
    - __u32 typedef
- path: mykernel/arch/x86_64/include/asm/byteorder.h
  commit_short12: a039d9803ade
  git_blob_short12: 5b4b28d5abc9
  physical_lines: 7
  five:
  - 207
  - 7
  - 0
  - 0
  - 159cc072739c
  last_byte_hex: 0a
  windows:
  - lines:
    - 5
    - 5
    byte_window:
    - 122
    - 172
    five:
    - 50
    - 1
    - 0
    - 0
    - 59d265cb0c79
    use:
    - 原 include 字面
- path: mykernel/include/uapi/linux/byteorder/little_endian.h
  commit_short12: a039d9803ade
  git_blob_short12: 22ef935d42e7
  physical_lines: 106
  five:
  - 4099
  - 106
  - 0
  - 184
  - c85936e1e04e
  last_byte_hex: 0a
  windows:
  - lines:
    - 34
    - 35
    byte_window:
    - 1661
    - 1775
    five:
    - 114
    - 2
    - 0
    - 8
    - c1b361d345c6
    use:
    - 独立宏文本
open_questions:
- 编译器 ABI 与实际包含链
- 实际启动、固件字段、表地址与映射
- 签名字义、版本兼容、描述符有效性及实际条数
same_delivery_reads:
- path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-efi-boot-map-views-270/facts-and-boundaries.yaml
  commit_short12: PENDING_PUBLICATION
  git_blob_short12: 45910867e3e6
  whole:
    lines:
    - 1
    - 846
    byte_window:
    - 0
    - 244752
    five:
    - 244752
    - 846
    - 0
    - 0
    - 31614781dc85
  node_ranges:
    declarations:
    - 285
    - 404
    cells:
    - 406
    - 585
    edges:
    - 587
    - 816
  use: 原叶正向图、案列与汇总
- path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-efi-boot-map-views-270/kernel-efi-boot-map-views-paths.dot
  commit_short12: PENDING_PUBLICATION
  git_blob_short12: '855225588468'
  whole:
    lines:
    - 1
    - 835
    byte_window:
    - 0
    - 370589
    five:
    - 370589
    - 835
    - 0
    - 0
    - 09e92a5e5e93
  node_ranges:
    declarations:
    - 158
    - 337
    cells:
    - 338
    - 517
    edges:
    - 518
    - 805
  use: 消费格反向 DOT、案列与汇总
---

# x86 EFI 启动记录的字段、整数合成与大小商余

两份独立题给输入在 180 个案列键上得到相同的列型、值和停因。每侧 157 个有型结果、23 个空格、157 次展示，含 27 个整数零。A 有 230 条实边，B 有 288 条实边。值是下列固定声明上的普通整数模型。

## 八个声明与模型坐标

Z L98–107 的 efi_info 有八个 __u32 成员。I L14 是条件边界，L27 的 typedef 拼写为 unsigned int。Z L139–140 的外层连续注记为 0x1c0 和 0x1e0。按每个词四个逻辑字节，从 0x1c0 依次排布下列八窗，末窗恰止于 0x1e0。efi_info 在 L107 收尾，packed 标在外层 boot_params 的 L168。

[efi_info 定义](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/include/uapi/asm/bootparam.h#L98-L107) · [外层锚点](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/include/uapi/asm/bootparam.h#L139-L140) · [外层收尾](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/include/uapi/asm/bootparam.h#L167-L168) · [类型原行](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/int-ll64.h#L27)

| 键 | 成员 | Z 行 | 相对模型半开窗 | 外层模型半开窗 |
| --- | --- | --- | --- | --- |
| g | efi_loader_signature | 99 | [0,4) | [0x1c0,0x1c4) |
| s0 | efi_systab | 100 | [4,8) | [0x1c4,0x1c8) |
| b | efi_memdesc_size | 101 | [8,12) | [0x1c8,0x1cc) |
| v | efi_memdesc_version | 102 | [12,16) | [0x1cc,0x1d0) |
| m0 | efi_memmap | 103 | [16,20) | [0x1d0,0x1d4) |
| n | efi_memmap_size | 104 | [20,24) | [0x1d4,0x1d8) |
| s1 | efi_systab_hi | 105 | [24,28) | [0x1d8,0x1dc) |
| m1 | efi_memmap_hi | 106 | [28,32) | [0x1dc,0x1e0) |

A 读取十六进制整词。B 的字面表先按侧内列名取数，四个合成原词分别取 lo16、hi16 后按 lo16＋65536×hi16 求值。整词、低半词、高半词的逻辑位区间依次为 [0,32)、[0,16)、[16,32)。表中半开字节窗属于模型坐标，证据件的字节窗属于 UTF-8 文件原文。

S 使用 s0 与 s1 的两段窗，M 使用 m0 与 m1 的两段窗。每对原词在外层记录中相隔。A 分别零扩展并移位取或，B 以 4294967296×高词＋低词合成。合成结果的低、高词分别在位 [0,32) 和 [32,64)。

Q、R 分别独立访 b 再访 n。A 在 b 正时各自整除、取模，B 各自折半查找满足 k×b≤n<(k＋1)×b 的非负整数 k，再取 k 或 n−k×b。查找上端独占 4294967296，乘积与端点比较采用数学整数。F1 的 S 为 81985529216486895，99＝4×24＋3。所有可得合成值均用 2^32 的商余反拆，两图共有 52 笔。所有可得商余均回代 Q×b＋R＝n 和 0≤R<b，两图共 20 对。

g 和 v 各自显示原词。X L5 的字面 include 指向 linux/kernel/byteorder/little_endian.h。L L34–35 在另一固定源文件给出两条标量转换宏。各自的文本证据见下。实际包含链和编译器 ABI 待证。

[X 的 include](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/include/asm/byteorder.h#L5) · [L 的两条宏](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/linux/byteorder/little_endian.h#L34-L35)

## 各案十二格

有值的 S 和 M 以固定十六位十六进制表示 u64。其余列均为 u32，Q 和 R 表为十进制。其他 u32 值用八位十六进制。D、P、G 的列型保留，value 和 display 为空。有值零仍恰有一次展示。

| 案 | g | s0 | b | v | m0 | n | s1 | m1 | S | M | Q | R |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| F1 | 0x80000001 | 0x89abcdef | 0x00000018 | 0x00000007 | 0x76543210 | 0x00000063 | 0x01234567 | 0xfedcba98 | 0x0123456789abcdef | 0xfedcba9876543210 | 4 | 3 |
| F2 | 0x80000001 | 0x89abcdef | 0x00000018 | 0x00000007 | 0x76543210 | 0x00000060 | 0x00000000 | 0x00000000 | 0x0000000089abcdef | 0x0000000076543210 | 4 | 0 |
| F3 | 0x80000001 | 0x00000000 | 0x00000018 | 0x00000007 | 0x00000000 | 0x00000000 | 0x00000001 | 0x00000000 | 0x0000000100000000 | 0x0000000000000000 | 0 | 0 |
| F4 | 0x80000001 | 0xffffffff | 0xffffffff | 0x00000007 | 0x00000000 | 0x00000001 | 0xffffffff | 0x80000000 | 0xffffffffffffffff | 0x8000000000000000 | 0 | 1 |
| F5 | 0x00000000 | 0x89abcdef | 0x00000001 | 0x00000000 | 0x76543210 | 0xffffffff | 0x01234567 | 0xfedcba98 | 0x0123456789abcdef | 0xfedcba9876543210 | 4294967295 | 0 |
| F6 | 0x80000001 | 0x89abcdef | 0x00000000 | 0x00000007 | 0x76543210 | 0x00000063 | 0x01234567 | 0xfedcba98 | 0x0123456789abcdef | 0xfedcba9876543210 | G(ZERO_STEP) | G(ZERO_STEP) |
| F7 | 0x00000000 | 0x00000000 | 0x00000000 | 0x00000000 | 0x00000000 | 0x00000000 | 0x00000000 | 0x00000000 | 0x0000000000000000 | 0x0000000000000000 | G(ZERO_STEP) | G(ZERO_STEP) |
| M1 | 0x80000001 | D | 0x00000018 | 0x00000007 | 0x76543210 | 0x00000063 | 0x01234567 | 0xfedcba98 | P(s0) | 0xfedcba9876543210 | 4 | 3 |
| M2 | 0x80000001 | 0x89abcdef | 0x00000018 | 0x00000007 | 0x76543210 | 0x00000063 | D | 0xfedcba98 | P(s1) | 0xfedcba9876543210 | 4 | 3 |
| M3 | 0x80000001 | 0x89abcdef | 0x00000018 | 0x00000007 | D | 0x00000063 | 0x01234567 | 0xfedcba98 | 0x0123456789abcdef | P(m0) | 4 | 3 |
| M4 | 0x80000001 | 0x89abcdef | 0x00000018 | 0x00000007 | 0x76543210 | 0x00000063 | 0x01234567 | D | 0x0123456789abcdef | P(m1) | 4 | 3 |
| M5 | 0x80000001 | 0x89abcdef | D | 0x00000007 | 0x76543210 | 0x00000063 | 0x01234567 | 0xfedcba98 | 0x0123456789abcdef | 0xfedcba9876543210 | P(b) | P(b) |
| M6 | 0x80000001 | 0x89abcdef | 0x00000018 | 0x00000007 | 0x76543210 | D | 0x01234567 | 0xfedcba98 | 0x0123456789abcdef | 0xfedcba9876543210 | P(n) | P(n) |
| M7 | D | 0x89abcdef | 0x00000018 | D | 0x76543210 | 0x00000063 | 0x01234567 | 0xfedcba98 | 0x0123456789abcdef | 0xfedcba9876543210 | 4 | 3 |
| M8 | 0x80000001 | 0x89abcdef | 0x00000000 | 0x00000007 | 0x76543210 | D | 0x01234567 | 0xfedcba98 | 0x0123456789abcdef | 0xfedcba9876543210 | G(ZERO_STEP) | G(ZERO_STEP) |

## 实访、守卫与缺根

D 是实访一枚缺原叶。P 是实访到空上游格，直接停点是该格，最终根取该格对应的原叶。G 的第一边取得有值零的 b，直接停于该守卫并保留未访 n，最终缺根为 null。A 的箭头从供应者到消费格，B 的箭头从消费格到供应者。两图都按局部一基序号保留致停实边。候选由实访前缀和未访后缀组成，未访后缀保留自己的给定值或缺标。

F4 的 S 两个输入原词都是 0xffffffff，结果全一。M 的高词为 0x80000000，低词为零，合成值只有位 63 置位。b=4294967295、n=1，各商余格实访两个格，Q 为有型零，R 为 1。

M1 的 B.s0 先访缺的 lo16，给定 35243 的 hi16 保留为未访。S 的实访在 s0 停，仍可独立取得 s1 与 M。A 的直接缺根覆盖整词，B 的直接缺根只占其低半词。

M6 的 Q、R 分别实访 b=24 和缺 n。两份格的直接停点都是 n，缺根追至各自同侧的整叶。

M8 的 n 本身是 D。Q、R 的第 1 边各取得有值 b=0，随后以 ZERO_STEP 停止。各自的 n 留在候选后缀，守卫的最终缺根为空。

M2 的 B.s1 先取 17767 再缺高半，M3 的 B.m0 先取 12816 再缺高半。M4 的 B.m1 首访缺的低半，高半 65244 留在未访后缀。M5 缺 b 时 Q、R 都在首访 b 停，各自保留未访 n=99。M7 的签名和版本各缺一整叶，S、M、Q、R 均完整。

## 案、列、端点和抽样汇总

格账列的顺序为格/V/D/P/G/空/展示/整数零。实边列依原叶边/上游边/实边排列。每侧单独聚合后对齐。

| 案 | 每侧格账 | A 边 | B 边 |
| --- | --- | --- | --- |
| F1 | 12/12/0/0/0/0/12/0 | 8/8/16 | 12/8/20 |
| F2 | 12/12/0/0/0/0/12/3 | 8/8/16 | 12/8/20 |
| F3 | 12/12/0/0/0/0/12/7 | 8/8/16 | 12/8/20 |
| F4 | 12/12/0/0/0/0/12/2 | 8/8/16 | 12/8/20 |
| F5 | 12/12/0/0/0/0/12/3 | 8/8/16 | 12/8/20 |
| F6 | 12/10/0/0/2/2/10/1 | 8/6/14 | 12/6/18 |
| F7 | 12/10/0/0/2/2/10/10 | 8/6/14 | 12/6/18 |
| M1 | 12/10/1/1/0/2/10/0 | 8/7/15 | 11/7/18 |
| M2 | 12/10/1/1/0/2/10/0 | 8/8/16 | 12/8/20 |
| M3 | 12/10/1/1/0/2/10/0 | 8/7/15 | 12/7/19 |
| M4 | 12/10/1/1/0/2/10/0 | 8/8/16 | 11/8/19 |
| M5 | 12/9/1/2/0/3/9/0 | 8/6/14 | 12/6/18 |
| M6 | 12/9/1/2/0/3/9/0 | 8/8/16 | 12/8/20 |
| M7 | 12/10/2/0/0/2/10/0 | 8/8/16 | 12/8/20 |
| M8 | 12/9/1/0/2/3/9/1 | 8/6/14 | 12/6/18 |

| 列或范围 | 每侧格账 | A 边 | B 边 |
| --- | --- | --- | --- |
| g | 15/14/1/0/0/1/14/2 | 15/0/15 | 15/0/15 |
| s0 | 15/14/1/0/0/1/14/2 | 15/0/15 | 29/0/29 |
| b | 15/14/1/0/0/1/14/3 | 15/0/15 | 15/0/15 |
| v | 15/14/1/0/0/1/14/2 | 15/0/15 | 15/0/15 |
| m0 | 15/14/1/0/0/1/14/3 | 15/0/15 | 30/0/30 |
| n | 15/13/2/0/0/2/13/2 | 15/0/15 | 15/0/15 |
| s1 | 15/14/1/0/0/1/14/2 | 15/0/15 | 30/0/30 |
| m1 | 15/14/1/0/0/1/14/3 | 15/0/15 | 29/0/29 |
| S | 15/13/0/2/0/2/13/1 | 0/29/29 | 0/29/29 |
| M | 15/13/0/2/0/2/13/2 | 0/29/29 | 0/29/29 |
| Q | 15/10/0/2/3/5/10/2 | 0/26/26 | 0/26/26 |
| R | 15/10/0/2/3/5/10/3 | 0/26/26 | 0/26/26 |
| whole | 180/157/9/8/6/23/157/27 | 120/110/230 | 178/110/288 |
| sample | 48/40/3/3/2/8/40/3 | 32/29/61 | 47/29/76 |

| 侧 | 声明叶 | 实访原叶 | 未访原叶 | 消费格 | 上游供应 s0/s1/m0/m1/b/n | 上游合计 |
| --- | --- | --- | --- | --- | --- | --- |
| A | 120 | 120 | 0 | 180 | 15/14/15/14/30/22 | 110 |
| B | 180 | 178 | 2 | 180 | 15/14/15/14/30/22 | 110 |

整数零按原词、合成、商余分为 19、3、5。抽取 F4、M1、M6、M8 得到 48 对、96 格、80 有型、16 空和 80 次展示，A 的实边为 61 条，B 的实边为 76 条。

待证项包括真机布局、启动环境、地址能否使用、签名或版本含义、固件供应的真实映射和描述符。这里的商表示题给整数能分成的完整单位数。完整本机 P9 与项目运行的状态为 NOT_RUN。
