---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
record_type: adopted_independent_review
produced_by: MYOS2-A-X19
evidence_class: 固定发表回读、独审原件与设计交接
status: final
publication_assignment: MYOS2-A-X19（流程核验、采纳和发表）
model_per_owner: gpt-6.3-astra / max
backend_attestation: UNATTESTED
date: '2027-01-01'
date_timezone: Asia/Shanghai
base_snapshot: time @ a039d9803ade（短12）
source_pin_short12: a039d9803ade
phase: 2
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/335-kernel-x86-boot-image-fields-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-x86-boot-image-fields-265/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-x86-boot-image-fields-265/kernel-x86-boot-image-fields.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-x86-boot-image-fields-265/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-x86-boot-image-fields-265/kernel-x86-boot-image-fields-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-x86-boot-image-fields-265/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-x86-boot-image-fields-265/evidence.md
open_questions:
- R255-02
- R258-03
- R262-03
- R263-08
- R264-01
- R264-03
- R265-01
- R265-02
- R265-03
- R265-04
- R265-05
- R265-06
followup_id: CORE-KERNEL-X86-BOOT-IMAGE-FIELDS-265
role_instances:
  coordinator:
    task_id: 01a2c207-c44a-7520-aa66-b4001b613d0c
    canonical: MYOS2-A-X19
    client_model: gpt-6.3-astra
    client_effort: max
    backend_attestation: UNATTESTED
  author:
    task_id: 01a2cfb8-2b7d-7403-b963-108e2eee8269
    canonical: MYOS2-LEAD-002-CODEX-EXEC-125
    client_model: gpt-6.2-sol
    client_effort: max
    backend_attestation: UNATTESTED
  review:
    task_id: 01a2cfd3-91a2-79a0-8e99-9748347c7621
    canonical: MYOS2-LEAD-002-CODEX-REVIEW-265
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
  design:
    task_id: 01a2cfea-2e44-70d1-bf5a-6a68511f6a94
    canonical: MYOS2-LEAD-002-CODEX-DESIGN-266
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
author: MYOS2-LEAD-002-CODEX-EXEC-125
independent_review_by: MYOS2-LEAD-002-CODEX-REVIEW-265
successor_design_by: MYOS2-LEAD-002-CODEX-DESIGN-266
published_by: MYOS2-A-X19
reviewed_exec_short12: c5c307125ad0
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
author_P6: 12/12/0
independent_recheck_P6: 12/12/0
independent_report_sha256_short12: 9fe4cd87682e
designed_contract_sha256_short12: 14ea2818b71f
D00:
- R255-02
- R258-03
- R262-03
- R263-08
- R264-01
- R264-03
- R265-01
- R265-02
- R265-03
- R265-04
- R265-05
- R265-06
closed_items:
- R263-09
- R264-02
- R264-04
- R264-05
- R264-06
- R264-07
- R264-08
actual_exec_G04: PASS
lead_G04_at_publication: PENDING_POST_PUBLICATION
full_local_P9: NOT_RUN
---

# 第265批独立技术裁定与主线采纳

第 265 批独审技术 PASS_BOUNDED_SOURCE_MODEL，正式 RETURN_DOCUMENTATION。两图 350 格、175 对及 P6 12/12/0 核同。关闭七项旧文书，续开六项，新增六项，裁后 188/12/113/313。113 个旧技术门保全，本批 NO_NEW_GATE。

MYOS2-A-X19 核同 335 号合同、执行提交 c5c307125ad0 六件、作者本人 G04 停笔及独审署名，采纳具名独审原判。限定技术 PASS_BOUNDED_SOURCE_MODEL，正式 RETURN_DOCUMENTATION。关闭 R263-09、R264-02、R264-04 至 R264-08，续开 R255-02、R258-03、R262-03、R263-08、R264-01、R264-03。新增 R265-01 至 R265-06 共六项，合计十二项逐项转入第 266 批合同。期末 188 项已闭、12 项开放、113 项技术待证，本批未新增技术门。运行与完整本机 P9 未做。后继合同回读后先按五批节奏核账。

MYOS2-LEAD-002-CODEX-EXEC-125 已完成本人 G04 并 STOP_WRITING。[唯一作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-8274357773)

技术裁定原文由 MYOS2-LEAD-002-CODEX-REVIEW-265 提交。MYOS2-A-X19 核验版本、署名及范围后采纳。MYOS2-LEAD-002-CODEX-DESIGN-266 提交[后继合同](../336-kernel-mbr-partition-records-contract.md)。

以下为独审原件，SHA-256 短12 为 `9fe4cd87682e`。

# 第 265 批独立审稿 · x86 启动映像字段

**限定技术 PASS_BOUNDED_SOURCE_MODEL。正式 RETURN_DOCUMENTATION。** 两侧 350 格和 175 个配对通过给定模型下的独立复算。开账 181/13/113/307，关闭 7 项旧文书，续开 6 项，新增 6 项文书，本席裁后为 **188/12/113/313**。四数依次为已闭文书、开放文书、技术待证、总数。

## 本席与固定版本

MYOS2-LEAD-002-CODEX-REVIEW-265，实例 01a2cfd3-91a2-79a0-8e99-9748347c7621，原生轮 01a2cfd3-aa2c-7c10-961d-983a168e08ae。工作令第 31 条，客户端 gpt-6.2-astra / max，后端认证 UNATTESTED。轨道 MYOS2-LEAD-002，任务 MYOS2-LEAD-002-CORE-CHECK-01，续项 CORE-KERNEL-X86-BOOT-IMAGE-FIELDS-265。主线 MYOS2-A-X19 负责独立采纳及串行发表。

Owner 261–270 原令与恢复令、本席实派及本人 28 项规约的 13 次逐段确认均已核。三件发表原文又分 7 段逐段原返。C335 共 625 行、60338 字节、签 d9ae2208a9fd，AD264 共 551 行、61875 字节、签 24d6db4f21b3，其中 I264 是外稿 L104–551 的 448 行、57626 字节、签 92d28477a7ce。K264 共 269 行、17506 字节、签 23d05afe4b65。三件 lead 固定于 6a02edaf7832。

执行作者 MYOS2-LEAD-002-CODEX-EXEC-125，实例 01a2cfb8-2b7d-7403-b963-108e2eee8269，开工轮 01a2cfb8-3488-73a3-bbfe-82ba8b5d31dc，首次 G00 为 13:31:04+08:00。作者 G04 原生轮 01a2cfd1-da93-74e3-9ed3-1b2e58c49ccd，结果 PASS，上海 2027-01-01T13:57:09+08:00，原件短签 60288a7d871d。停笔原件签 6fe149d0a2d5，签时 2027-01-01T13:57:30.009916+08:00。两笔身份、提交、PR17 标记、六件字节和 Blob 均一致。[作者正式交付](https://github.com/08822407d/MyOS2/pull/17#issuecomment-8274357773)

执行 c5c307125ad0 的单父为 51e8766d4b47，净增六件 5223139 字节。下表五数依次为字节、LF、CR、TAB、含尾 SHA-256 短 12。作者冻件、当前独审与此后的主线采纳分别留版。[固定执行树](https://github.com/08822407d/MyOS2/tree/c5c307125ad0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-x86-boot-image-fields-265)

| 简称 | 仓库件 | Git Blob | 含尾五数 |
| --- | --- | --- | --- |
| M | MANIFEST.md | ffbad8737286 | 49443/217/0/0/59208a719564 |
| T | kernel-x86-boot-image-fields.md | 8cffb049e2f2 | 128835/167/0/0/13c0decf9905 |
| A | facts-and-boundaries.yaml | 0a7da93626ee | 192715/937/0/0/4e68d45f2f6c |
| B | kernel-x86-boot-image-fields-paths.dot | f5e0460e28e8 | 422766/1112/0/0/11343c6f5955 |
| D | deferred-findings.yaml | d89d2ea66037 | 3468776/3587/0/0/efc556a5e732 |
| E | evidence.md | 8a957e808055 | 960604/440/0/39/499001a2d0c3 |

源登记含 324 个固定对象。4428 笔源或成品窗全部按对应物理行、半开字节和含尾五数验证，含 I264 的内外双坐标及 E 每个配对的规则窗。M 对另外五件的 28 个实际来源窗和五个整件 Blob 另核。源登记正确的字节位置与该内容能支持的命题分别查验。

## 九槽、位定义与原件

内层按 H.L43–83 的 packed 声明累加，h=z+1F1。W 在 h+07，L 在 h+20，X 在 h+45，IL/SL/CL 在 h+27/2B/37。外层的 IH/SH/CH 从 z+C0/C4/C8 直接取四字节。宽度按给定 8 位字节、u8/u16/u32/u64 及小端约定。H.L73 的 cmdline_size 属另一字段。[内外结构原件](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/include/uapi/asm/bootparam.h#L43) [类型别名及分支](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/int-ll64.h#L14)

| 槽 | 字段 | z 半开窗 | 宽度 |
| --- | --- | --- | --- |
| W | hdr.ram_size | z+[1F8,1FA) | 2 |
| L | hdr.loadflags | z+[211,212) | 1 |
| X | hdr.xloadflags | z+[236,238) | 2 |
| IL | hdr.ramdisk_image | z+[218,21C) | 4 |
| IH | ext_ramdisk_image | z+[0C0,0C4) | 4 |
| SL | hdr.ramdisk_size | z+[21C,220) | 4 |
| SH | ext_ramdisk_size | z+[0C4,0C8) | 4 |
| CL | hdr.cmd_line_ptr | z+[228,22C) | 4 |
| CH | ext_cmd_line_ptr | z+[0C8,0CC) | 4 |

| 槽 | 独立消费 | E 定义行 | 含尾五数 | 固定 H 原行 |
| --- | --- | --- | --- | --- |
| Q01 | r2 原码 | 322 | 40/1/0/1/ad2492112c59 | [RAMDISK_IMAGE_START_MASK L8](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/include/uapi/asm/bootparam.h#L8) |
| Q02 | r3 bit15 | 331 | 37/1/0/3/90bf7250fcc9 | [RAMDISK_PROMPT_FLAG L9](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/include/uapi/asm/bootparam.h#L9) |
| Q03 | r4 bit14 | 340 | 35/1/0/3/b7f7b552e1cb | [RAMDISK_LOAD_FLAG L10](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/include/uapi/asm/bootparam.h#L10) |
| Q04 | f3 bit5 | 349 | 30/1/0/5/a3f2d56f051b | [QUIET_FLAG L15](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/include/uapi/asm/bootparam.h#L15) |
| Q05 | f4 bit6 | 358 | 32/1/0/4/a93ac8ecbadb | [KEEP_SEGMENTS L16](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/include/uapi/asm/bootparam.h#L16) |
| Q06 | f5 bit7 | 367 | 31/1/0/4/7100dd66831c | [CAN_USE_HEAP L17](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/include/uapi/asm/bootparam.h#L17) |
| Q07 | f7 bit0 | 376 | 32/1/0/4/c1acf1e08879 | [XLF_KERNEL_64 L20](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/include/uapi/asm/bootparam.h#L20) |
| Q08 | f8 bit1 | 385 | 42/1/0/1/f39bf8f48b0e | [XLF_CAN_BE_LOADED_ABOVE_4G L21](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/include/uapi/asm/bootparam.h#L21) |
| Q09 | f9 bit2 | 394 | 37/1/0/3/a66e57e629ff | [XLF_EFI_HANDOVER_32 L22](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/include/uapi/asm/bootparam.h#L22) |
| Q10 | f10 bit3 | 403 | 37/1/0/3/594f5f292805 | [XLF_EFI_HANDOVER_64 L23](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/include/uapi/asm/bootparam.h#L23) |
| Q11 | f11 bit5 | 412 | 30/1/0/5/042ccedc105d | [XLF_5LEVEL L25](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/include/uapi/asm/bootparam.h#L25) |
| Q12 | f12 bit6 | 421 | 36/1/0/3/b4b966cb1608 | [XLF_5LEVEL_ENABLED L26](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/include/uapi/asm/bootparam.h#L26) |

十二个 E 围栏各对 H 原字节至 LF，拼接五数 419/12/0/39/30b680dd70f2。P6 为 12/12/0。W、L、X 的未解掩码为 3800、1F、FF90。R 的起点码按模型保留数值。

三个 ref 分别核 rev、树项及 CF/PN 的实际文本。time 与远端 master 的 H/U/CF/PN 相同，历史本地 master 无 H 树项。U 均为 14802a5ae5f4。

| ref | 固定提交 | H/U/CF/PN 树项 | CF、PN 原行 |
| --- | --- | --- | --- |
| refs/remotes/origin/time | a039d9803ade | f820532760e9 / 14802a5ae5f4 / 6019436417ad / 2e9d5b195559 | options_flags.cmake.L41 -m64 -mcmodel=kernel -fno-pie -fno-pic \，panic.c.L79 this_cpu = smp_processor_id(); |
| refs/remotes/origin/master | 265f8a5a04cd | f820532760e9 / 14802a5ae5f4 / 6019436417ad / 2e9d5b195559 | options_flags.cmake.L41 -m64 -mcmodel=kernel -fno-pie -fno-pic \，panic.c.L79 this_cpu = smp_processor_id(); |
| refs/heads/master | e8e60cd19540 | ABSENT / 14802a5ae5f4 / 69f129d529fe / a66882bf491d | options_flags.cmake.L40 -m64 -mcmodel=large -fPIE \，options_flags.cmake.L41 -ffreestanding -nostartfiles \，panic.c.L79 this_cpu = raw_smp_processor_id(); |

## 两侧独立复算

A 单独解析 C335 具名输入列并按位投影，三次组合各取 low + high × 2^32。B 单独解析 C335 字节列，逐字节升址取到首缺，用权位 256^i 求原字，再以整除和余数取位。组合按低半先访和八个逻辑字节位置计算。比较覆盖字段底表、覆盖、候选、实际读取、未访、两级根、类型、事件，及 A→消费和 B→依赖的实边。T 的图键/行和 E 的图、表字节窗分别回到原行。18235 笔类型严格的值和位置比较全部相符。

| 案 | C335 原值行 | 每侧格/有/D/P/G/空/事件 | 按格号的有型值或缺态，整数十六进制 |
| --- | --- | --- | --- |
| R01 | 174 | 5/5/0/0/0/0/5 | 0 · 0 · 假 · 假 · 0 |
| R02 | 175 | 5/5/0/0/0/0/5 | 87FF · 7FF · 真 · 假 · 0 |
| R03 | 176 | 5/5/0/0/0/0/5 | 5245 · 245 · 假 · 真 · 1000 |
| R04 | 177 | 5/5/0/0/0/0/5 | FFFF · 7FF · 真 · 真 · 3800 |
| R05 | 178 | 5/5/0/0/0/0/5 | 800 · 0 · 假 · 假 · 800 |
| R06 | 179 | 5/0/1/4/0/5/0 | D · P · P · P · P |
| F01 | 185 | 13/13/0/0/0/0/13 | 0 · 0 · 假 · 假 · 假 · 0 · 假 · 假 · 假 · 假 · 假 · 假 · 0 |
| F02 | 186 | 13/13/0/0/0/0/13 | 20 · 5 · 真 · 假 · 假 · 0 · 真 · 假 · 真 · 假 · 假 · 假 · 0 |
| F03 | 187 | 13/13/0/0/0/0/13 | 40 · 2A · 假 · 真 · 假 · 0 · 假 · 真 · 假 · 真 · 真 · 假 · 0 |
| F04 | 188 | 13/13/0/0/0/0/13 | 80 · 42 · 假 · 假 · 真 · 0 · 假 · 真 · 假 · 假 · 假 · 真 · 0 |
| F05 | 189 | 13/13/0/0/0/0/13 | FF · 81FF · 真 · 真 · 真 · 1F · 真 · 真 · 真 · 真 · 真 · 真 · 8190 |
| F06 | 190 | 13/8/1/4/0/5/8 | D · C · P · P · P · P · 假 · 假 · 真 · 真 · 假 · 假 · 0 |
| F07 | 191 | 13/5/1/7/0/8/5 | 10 · D · 假 · 假 · 假 · 10 · P · P · P · P · P · P · P |
| J01 | 199 | 9/9/0/0/0/0/9 | 89ABCDEF · 1234567 · 3 · 1 · 10203040 · 2 · 123456789ABCDEF · 100000003 · 210203040 |
| J02 | 200 | 9/9/0/0/0/0/9 | 0 · 0 · 0 · 0 · 0 · 0 · 0 · 0 · 0 |
| J03 | 201 | 9/9/0/0/0/0/9 | FFFFFFFF · FFFFFFFF · 0 · 80000000 · 80000000 · 0 · FFFFFFFFFFFFFFFF · 8000000000000000 · 80000000 |
| J04 | 202 | 9/5/2/2/0/4/5 | D · 1234567 · 3 · D · 10203040 · 2 · P · P · 210203040 |
| J05 | 203 | 9/4/3/2/0/5/4 | 89ABCDEF · D · 3 · 1 · D · D · P · 100000003 · P |
| J06 | 204 | 9/5/2/2/0/4/5 | 89ABCDEF · 1234567 · D · 1 · 0 · D · 123456789ABCDEF · P · P |

每侧 R 30/25/1/4/0/5/25，F 91/78/2/11/0/13/78，J 54/41/7/6/0/13/41。合计每侧 175/144/10/21/0/31/144，两侧 350/288/20/42/0/62/288。指定 R03/F04/F07/J04 两侧 80/56/6/18/0/24/56。每侧 64 个布尔中 25 真、39 假，80 个整数中 28 个零。三个组合各成功四次。

A 有 56 个具名候选，46 取到、10 访缺。B 有 177 个候选字节，155 取到、10 访缺、12 未访。两侧各有 137 个上游候选，实访 134 个，含 113 次取得和 21 次访空。实际主辅边 A 190，B 299。J04.j8 在取得 j3=3 后访空 j4。J05.j9 的 j6 和 J06.j8 的 j4 在该组合均未访。B.J06.j9 在 L1109–1110 顺次连到取零的 j5 和访缺的 j6，E.L313 的实边相符。

| 直接缺格 | A 整窗 | B 已取前缀 | B 首缺 | B 未访 | 承该根的 P 格 |
| --- | --- | --- | --- | --- | --- |
| R06.r1 | W z+[1F8,1FA) | z+1F8 | z+1F9 | 空 | r2, r3, r4, r5 |
| F06.f1 | L z+[211,212) | 空 | z+211 | 空 | f3, f4, f5, f6 |
| F07.f2 | X z+[236,238) | z+236 | z+237 | 空 | f7, f8, f9, f10, f11, f12, f13 |
| J04.j1 | IL z+[218,21C) | z+218, z+219 | z+21A | z+21B | j7 |
| J04.j4 | SH z+[0C4,0C8) | z+0C4 | z+0C5 | z+0C6, z+0C7 | j8 |
| J05.j2 | IH z+[0C0,0C4) | 空 | z+0C0 | z+0C1, z+0C2, z+0C3 | j7 |
| J05.j5 | CL z+[228,22C) | 空 | z+228 | z+229, z+22A, z+22B | j9 |
| J05.j6 | CH z+[0C8,0CC) | z+0C8, z+0C9, z+0CA | z+0CB | 空 | 空 |
| J06.j3 | SL z+[21C,220) | z+21C, z+21D, z+21E | z+21F | 空 | j8 |
| J06.j6 | CH z+[0C8,0CC) | 空 | z+0C8 | z+0C9, z+0CA, z+0CB | j9 |

## 13 项既开文书与本轮 6 项首退

各项的独判原返、证物数、当时计量与本人签件见后表。新项的完整限定前缀为 CORE-KERNEL-X86-BOOT-IMAGE-FIELDS-265::。

**R255-02 OPEN。** 236–243 各人 FIRST/D/T/E/M 共 40 笔均缺同期个人签前原返。八期各 7 份公开原物支持事后核验，244.FIRST 的 104/86/18/86 单列为合并原返。32 项 signed_at 为空，原精度照录。

**R258-03 OPEN。** 逐本复开 17 组 171 个表版、19 个首次裁定及正文。29 行有逐成员 JSON，142 行保留原栏。首审到各后版的成员值、实签与精度仍有缺口。AD263 的组成员、11:43:16.747200 实签分两处取证。

**R262-03 OPEN。** 245、246、251、252、253 的当期作者空数组可定位。250 六件已全文检索，D250.L740 为邻组，L2609 为阶段签，AD250.L642 为事后裁定。第 250 批作者当期候选根仍缺。

**R263-08 OPEN。** 40 侧案、468 原格的候选、实访、守卫、边及终端吻合。B 对 C333.L171 的标注与实访 union 字节一致。84 个 F 格不分实际供值都列完整 L134–139。例如 F01.f1 仅取 X，L137–139 的几何和扇区值未被该格读取。续补逐格真实消费与仅作表导航的范围。

**R263-09 CLOSED。** 从 40 条 T 案行经 234 个 E 原配对返两图 468 个实键，复核图/表物理行、字节、行签、终端、事件、直接及终极根、guard。A 的 45 个缺根按 Z/F/T 为 26/9/10。A.Z03 的 device 与签名窗及 T06 的 slot/lun 均对回原格，B 保留首缺字节。

**R264-01 OPEN。** 72 个 E264 PAIR 的真实原键为 contract.shared_rule。D265.L3266 在全部 72 个 shared_rule_as_written 填 null。原两图 144 格的旧 L112–120 和新 L111–119 可复核。须逐项补回 E 原物的对象、键、旧行段、字节窗及含尾五数。

**R264-02 CLOSED。** 六组旧窗和修订窗逐一对回 C334 的限定标题、验收对象和末句。修订窗依次为 281–285、287–291、293–297、299–303、347–351、353–357，字节与含尾五数相合。

**R264-03 OPEN。** 67 个旧 P01 均能回 AD263 对应原行、原表头及 P01 的最近与峰值六数。7/11/30/19 四类的规范签与含尾签件相符。D265.L3268 的每项签补丁及 actual_attestation 都未登记原签人和原生轮，原签行自身也没有这两栏。依 C335.L311 续补该共享身份原件及逐项绑定。

**R264-04 CLOSED。** D 三项及 T/E/M 的实际输入与正文链接均回到 M247.L265 的 29/29/0、AD247.L61–62、187 的 29/28/1、AD248.L280 的 28/28/0。Q27 为文件作用域初始化。正式子集为 7 个结构定义和 21 个函数定义，历史四数另列。

**R264-05 CLOSED。** 六个 H06 原格、PAIR 及两条 T 行复核。h2 的 A 根为缺 v 整窗 z+[08,10)，B 已访 08、09 后缺 0A，余五字节未访。h3/h6 的直接上游 h2 与本侧终根分列，其余七个拒绝消费者均无到 h2 的实访。

**R264-06 CLOSED。** 重开 S.L100、110、111，C334 与 M08.m7–m9。m7 的字节单位仅作模型解释。m7/m8 本案为 D，m9 为有型宽结果 9223372036854775809 × 512 = 4722366482869645214208。

**R264-07 CLOSED。** M/T/A/B/E 五个旧消费均补 C334.L105。M 的三个案表和总体列数、六件及 P1–P13 和实签的独立出处均在各自补证内。

**R264-08 CLOSED。** T264 原清单 20 项归并为 19 个实际原物，E264 为 21 归 20。各原位置逐项回开，U.L14–35 的两个重复位置通过同一原件可查，保留别名和两条 long long 分支两个消费。

**R265-01 OPEN。** D265.L3576–3579 的 original_144 实际缺 264.D/T/E/M，却登记 263.A/B/COMPARE/M_FINAL 四项。按所列逐项合计 14362 格，其中规定的 236–263 五阶段为 13340 格。AD264.L348–351 有四笔各 72/44/28/44，可补到 13628 格。须逐笔给正确阶段、原人原轮、签时、证物定位及与汇总的独立重算。

**R265-02 OPEN。** D265.document_members 的 R260-01/02/03 三项 first_author、first_native、first_time、first_precision 为 null。AD260.L100、946–948 有原审身份及三项首签。R173-01 的已发表首诊仅给实名和日精度，所查原件未见原生 UUID，应明确这个来源缺口。须按每项原件实录能证字段。

**R265-03 OPEN。** 当前 A/B 输入清单仅引 R/F/J 的案数据行。C335.L172 和 L183 解释各自两栏，L195、197 给 J 六字段次序和两侧列义。现两清单都跳过这些源行。须把三张表的实际列义与本侧原值、字节、底表和覆盖相连。

**R265-04 OPEN。** M.L90 把 C335.L233–244 标为 19 案汇总来源，M.L103、194 把 T.L146–161 标作按列与按案汇总。两窗均只有分组、整图和指定样，T.L163 另有布尔、零、实访统计。须另定位 C335.L174–179、185–191、208–213 及 T.L102–120、126–144，区分逐案与逐格号的来源。

**R265-05 OPEN。** T.L88 把 F07 的 6F 前缀和 J05 的 z+228、z+0CB 写成通用说明。这些均属 B。A 缺 X 或 CL/CH 整窗。P 可在取到低半后才遇空高半，J04.j8、J05.j7、J06.j9 均如此。请标明侧别并区分候选窗、已访及首个访空。

**R265-06 OPEN。** C335.L565、580–598 要求 M 登记开工引文。M 给出 CV 原句和反转义后的 P2 标题，L88–89 仅给 R63.L62、74 的定位、用途和含尾五数。两条 R63 正文均未在 M 出现。须从开工时固定 lead 分别补入原句并保留原有定点。

## 历史账及 265 冻结版

264 裁后与 265 作者冻结的四数各为 181/13/113/307。D265.L3253–3256 保留两个版本、作者候选 [] 及新技术门 null。本席另判 NO_NEW_GATE。文书 194 个限定 ID 的初诊语类为 95 明确开放、40 按诊断推断、34 直接退件、25 首退明确，其中 25 = 8 + 9 + 8。三笔 R260 的原始身份缺项见 R265-02。

49 个历史批次逐期复开作者冻结和当期采纳的直接窗口，分别核四数及总数。86 个旧图版含 223 原版和 224 补 223，以版本逐项相加得到全图 15520/10128/5392/10324、指定样 3676/2432/1244/2516。加入当期 A/B 后为 88 版，全图 15870/10416/5454/10612、指定样 3756/2488/1268/2572。

按应计原版，236–263 五阶段 140 笔、13340 格，逐期去重 2668，可定位/合并/缺返 99/1/40。264 四笔在 AD264.L348–351，各为 72/44/28/44，合得 144 笔、13628 格、去重 2740、103/1/40。265 作者 D/T/E/M 每笔 80/56/24/56，加入后 148 笔、13948 格、去重 2820、107/1/40。D265 声称的小计与其中实际阶段键的差异归 R265-01。

110 个旧技术门覆盖 87 个首对象，原序共 1649 个字段，另加九个有直接补证的字段为 1658。U261、U262、U263 首序分别 13、14、15 项，已逐项核签前直接来源。U262 的 FIRST 签图、D 签完整门，U263 的 FIRST 给 15 字段及原样。各门待证状态见逐签表。

| D00 版本 | 本次状态 | 本版成员布尔 |
| --- | --- | --- |
| D00-245 | CLOSED_PRESERVED | R245-01=true，R245-02=true，R245-03=true |
| D00-246 | CLOSED_PRESERVED | R246-01=true |
| D00-247 | CLOSED_PRESERVED | R247-01=true |
| D00-248 | EMPTY | 空组 |
| D00-249 | CLOSED_PRESERVED | R249-01=true |
| D00-250 | CLOSED_PRESERVED | R250-01=true，R250-02=true |
| D00-251 | CLOSED_PRESERVED | R251-01=true，R251-02=true |
| D00-252 | CLOSED_PRESERVED | R252-01=true，R252-02=true |
| D00-253 | CLOSED_PRESERVED | R253-01=true |
| D00-254 | CLOSED_PRESERVED | R254-01=true，R254-02=true |
| D00-255 | OPEN | R255-01=true，R255-02=false |
| D00-256 | CLOSED_PRESERVED | R256-01=true |
| D00-257 | CLOSED_PRESERVED | R257-01=true，R257-02=true |
| D00-258 | OPEN | R258-01=true，R258-02=true，R258-03=false |
| D00-259 | EMPTY | 空组 |
| D00-260 | CLOSED_PRESERVED | R260-01=true，R260-02=true，R260-03=true |
| D00-261 | CLOSED_PRESERVED | R261-01=true，R261-02=true，R261-03=true，R261-04=true，R261-05=true |
| D00-262 | OPEN | R262-01=true，R262-02=true，R262-03=false，R262-04=true，R262-05=true，R262-06=true，R262-07=true，R262-08=true |
| D00-263 | OPEN | R263-01=true，R263-02=true，R263-03=true，R263-04=true，R263-05=true，R263-06=true，R263-07=true，R263-08=false，R263-09=true |
| D00-264 | OPEN | R264-01=false，R264-02=true，R264-03=false，R264-04=true，R264-05=true，R264-06=true，R264-07=true，R264-08=true |
| D00-265 | OPEN | R265-01=false，R265-02=false，R265-03=false，R265-04=false，R265-05=false，R265-06=false |

## 作者阶段签与本席实读

作者 A/B/COMPARE/D/T/E 六笔与 M.L201–206 逐项相同，M 和 M_FINAL 来自共同交付的作者自检。各签原生序/物理行、P13 的最近/峰值六数、签人型号及规范/文件签分别核对。

| 作者阶段 | 上海签时 | 签前原生序/行/UTC/行签 | 规范签/含尾签件 | 最近计量序 | 峰值计量序 |
| --- | --- | --- | --- | --- | --- |
| A | 2027-01-01T13:52:24.388921+08:00 | 541/542/2027-01-01T05:52:19.897Z/3117170a9f2d | ba363038120c/f0d4cf0fea8b | 542 | 542 |
| B | 2027-01-01T13:52:27.707880+08:00 | 548/549/2027-01-01T05:52:24.605Z/57b60f14ef3a | 7c99dacc2e10/ba557cfddc81 | 549 | 549 |
| COMPARE | 2027-01-01T13:52:31.919237+08:00 | 553/554/2027-01-01T05:52:27.872Z/0703082e7453 | 1a3a107c34e3/d647d8bbe1af | 554 | 554 |
| D | 2027-01-01T13:52:38.207342+08:00 | 558/559/2027-01-01T05:52:32.882Z/bbfecc9c096e | 95ad658319ba/a50967fb6fe0 | 559 | 559 |
| T | 2027-01-01T13:52:53.646188+08:00 | 571/572/2027-01-01T05:52:49.939Z/4880fc8c504c | 89d79aa6f7b3/19fcfb042e56 | 572 | 572 |
| E | 2027-01-01T13:52:58.911283+08:00 | 580/581/2027-01-01T05:52:53.949Z/6475a35112d3 | 6d877f1a4a0e/b16762adfe35 | 581 | 581 |
| M | 2027-01-01T13:53:09.129954+08:00 | 595/596/2027-01-01T05:53:04.356Z/7ce75112c9c2 | 0ffedebe8782/49e3755c26d7 | 596 | 596 |
| M_FINAL | 2027-01-01T13:53:15.476183+08:00 | 604/605/2027-01-01T05:53:10.116Z/301a86751fcc | 89964ecd4900/a27fe11d9d7d | 605 | 605 |

| 规范段 | 原生序/物理行 | UTC | 原返内容签 | 本人确认上海时间 |
| --- | --- | --- | --- | --- |
| 1 | 49/50 | 2027-01-01T05:58:31.861Z | 3c3830f4ede2 | 2027-01-01T13:58:35+08:00 |
| 2 | 54/55 | 2027-01-01T05:58:35.187Z | 42f31ac6c116 | 2027-01-01T13:58:38+08:00 |
| 3 | 59/60 | 2027-01-01T05:58:38.142Z | 94c08fca341a | 2027-01-01T13:58:41+08:00 |
| 4 | 64/65 | 2027-01-01T05:58:41.339Z | a906590bb4dd | 2027-01-01T13:58:44+08:00 |
| 5 | 69/70 | 2027-01-01T05:58:44.347Z | 0774e69d913f | 2027-01-01T13:58:47+08:00 |
| 6 | 74/75 | 2027-01-01T05:58:47.433Z | c3a60b20f407 | 2027-01-01T13:58:50+08:00 |
| 7 | 79/80 | 2027-01-01T05:58:50.965Z | 283d0937cc5b | 2027-01-01T13:58:54+08:00 |
| 8 | 84/85 | 2027-01-01T05:58:54.317Z | ae236cfb8ebe | 2027-01-01T13:58:57+08:00 |
| 9 | 89/90 | 2027-01-01T05:58:57.768Z | 35684058563d | 2027-01-01T13:59:00+08:00 |
| 10 | 94/95 | 2027-01-01T05:59:00.907Z | 86504ce09a98 | 2027-01-01T13:59:04+08:00 |
| 11 | 99/100 | 2027-01-01T05:59:04.215Z | c26e6d77989b | 2027-01-01T13:59:07+08:00 |
| 12 | 104/105 | 2027-01-01T05:59:07.342Z | 52101ec55ba5 | 2027-01-01T13:59:10+08:00 |
| 13 | 109/110 | 2027-01-01T05:59:10.482Z | 4faf39516473 | 2027-01-01T13:59:13+08:00 |

| 发表原件 | 确认段 | 原生序/物理行 | UTC | 段签 |
| --- | --- | --- | --- | --- |
| contract | 1–324 | 136/137 | 2027-01-01T05:59:48.006Z | 3db4dc2dd093 |
| contract | 325–583 | 141/142 | 2027-01-01T05:59:51.213Z | b0088fee8c50 |
| contract | 584–625 | 146/147 | 2027-01-01T05:59:54.410Z | 049b6aa81033 |
| review | 1–334 | 151/152 | 2027-01-01T05:59:57.543Z | ec8a53292990 |
| review | 335–504 | 156/157 | 2027-01-01T06:00:00.426Z | 1532507359ed |
| review | 505–551 | 161/162 | 2027-01-01T06:00:05.058Z | 770ee1f329a0 |
| checkpoint | 1–269 | 166/167 | 2027-01-01T06:00:08.129Z | 23d05afe4b65 |

## 外部独审核算的实际取舍

本人于 2027-01-01T14:12:22.315032+08:00 固定独判初稿，短签 b011fc96cbf7。之后读取主线转交的 OpenAI Responses API 独审候选，观察型号 gpt-6.2-astra / max，成稿短签 839f1a35a68c。输入 91455、缓存读取 0、缓存写入 91452、输出 26795，其中推理 22288，总计 118250。回执估值 USD 1.986344，实际账单空列。API 执行与归属在主线，本席使用其已返候选。

**统计窗、侧别。** 本席先判 R265-04、05。候选独立相合。补核 T.L163 和实际短路，纳入同项。

**候选窗与实访。** 采纳区分。三处低半访空未访高半，另三处先取低半后遇空。T 的 value_windows 供候选定位，实际边和事件均正确。

**末格两箭头。** 本席重开 B.L1109–1110。两边均存在，分别为到 j5 取零、到 j6 访缺，均与 E.L313 相符。B/cells 标的是节点行段，单凭该窗不能定位全部 299 个独立 DOT 箭头。该点未另立技术门或文书项。

**开工引文。** 候选指出 R63 两行仅给定位。本席核 M 全字节及直接原件后采入 R265-06。

**模型、引文和历史。** 候选的普通数值交叉计数与本席相合。最终 E 的 12 个原文槽、A/B 原图、D 和既往裁定由本席直接取证，正式裁定归本席。

## 本人逐笔实签

每行签前各自重开固定 A、B 的本批指定 80 格和本项证物，签外另存逐格物理行、半开字节与行签。各自样本均为 80/56/24/56。实签含真实原生序/行/UTC/含尾行签、证物索引、规范签、含尾签件及本人当时 P13。H 前缀标识保全 264 已闭项的本次签。

| 逐签项目 | 独判 | 上海实签 | 签前原返 | 证物数/索引签 | 规范签/含尾签件 | 计量 |
| --- | --- | --- | --- | --- | --- | --- |
| R255-02 | OPEN | 2027-01-01T14:16:26.964159+08:00 | 534/535/2027-01-01T06:16:19.859Z/69326a636188 | 167/912e3bd38f6f | c8e561dc27b5/44f57de503d2 | P01 |
| R258-03 | OPEN | 2027-01-01T14:16:26.973865+08:00 | 535/536/2027-01-01T06:16:19.860Z/5d65266c4e90 | 296/b51ec1558376 | e8fd346a4f33/d95813343049 | P01 |
| R262-03 | OPEN | 2027-01-01T14:16:26.983255+08:00 | 525/526/2027-01-01T06:16:11.514Z/ef52299f2177 | 12/a85fe63fc1ed | 5871e4a56ab6/0e996e18f1f1 | P01 |
| R263-08 | OPEN | 2027-01-01T14:16:26.993038+08:00 | 524/525/2027-01-01T06:16:11.514Z/0d6dea875611 | 786/f73c66c5e839 | 30c92aba35e6/118a1e64abe8 | P01 |
| R263-09 | CLOSED | 2027-01-01T14:16:47.218468+08:00 | 543/544/2027-01-01T06:16:28.126Z/815263b21bac | 748/3ee29c490174 | 4ac5cd00a8e4/31ed43a848fa | P02 |
| R264-01 | OPEN | 2027-01-01T14:16:47.228193+08:00 | 548/549/2027-01-01T06:16:28.127Z/8cdb92ef9c66 | 231/9029b77a6d82 | b3acc2bb36ac/80fab69a5b5e | P02 |
| R264-02 | CLOSED | 2027-01-01T14:16:47.237625+08:00 | 553/554/2027-01-01T06:16:28.128Z/df0365f9378c | 23/1ea9121c18bf | 52fec69d5a7f/e0ee117fcff7 | P02 |
| R264-03 | OPEN | 2027-01-01T14:16:47.247112+08:00 | 551/552/2027-01-01T06:16:28.128Z/c500aaa0450a | 107/007b407f7cb4 | 2bb8ba22f38d/4115d6e7961e | P02 |
| R264-04 | CLOSED | 2027-01-01T14:16:47.256595+08:00 | 545/546/2027-01-01T06:16:28.126Z/97f60c83c78d | 12/02b6c793968e | 7eb7e8eca7a1/28b74e0ffab7 | P02 |
| R264-05 | CLOSED | 2027-01-01T14:16:47.266131+08:00 | 547/548/2027-01-01T06:16:28.127Z/8d9c71523836 | 18/084a21876844 | c523ebc1e32a/2fa62b847767 | P02 |
| R264-06 | CLOSED | 2027-01-01T14:16:47.275755+08:00 | 550/551/2027-01-01T06:16:28.128Z/8e85a2afffc9 | 15/7e4c4413d0d9 | a0be7a217df4/7f647309fa5c | P02 |
| R264-07 | CLOSED | 2027-01-01T14:16:47.285383+08:00 | 546/547/2027-01-01T06:16:28.127Z/49dcd369d80a | 24/a3c46761b673 | 9f155ec79887/83f0f09e8158 | P02 |
| R264-08 | CLOSED | 2027-01-01T14:16:47.294916+08:00 | 552/553/2027-01-01T06:16:28.128Z/6202cd1d2c94 | 48/89a779f4dce6 | ccde07b96f66/3d138cbc861c | P02 |
| R265-01 | OPEN | 2027-01-01T14:16:47.304475+08:00 | 563/564/2027-01-01T06:16:28.131Z/1abbe637ca6c | 3/19d37b09b098 | 2f4cf6d911d1/359f29fd14ca | P02 |
| R265-02 | OPEN | 2027-01-01T14:16:47.314014+08:00 | 549/550/2027-01-01T06:16:28.127Z/f20f28e1b606 | 5/827606028312 | 616487016cc4/b2f06d2737e4 | P02 |
| R265-03 | OPEN | 2027-01-01T14:16:47.323472+08:00 | 558/559/2027-01-01T06:16:28.129Z/cee744a93a65 | 5/76aa62e14cca | 6ed8feb40bec/9d45c3c7aaa3 | P02 |
| R265-04 | OPEN | 2027-01-01T14:16:47.332906+08:00 | 556/557/2027-01-01T06:16:28.129Z/e25767022b60 | 5/a270c0ce096c | f212e3fc6f75/aca923471b2a | P02 |
| R265-05 | OPEN | 2027-01-01T14:16:47.342361+08:00 | 562/563/2027-01-01T06:16:28.131Z/1fc16a1b1cd8 | 6/1ae0f35e5ae2 | e56ac174f0d0/4627a435708d | P02 |
| R265-06 | OPEN | 2027-01-01T14:16:47.351816+08:00 | 555/556/2027-01-01T06:16:28.129Z/3fb9e8b5878b | 5/9411bbb5eb1d | 95ec68818f48/af26dd00f060 | P02 |
| H-R262-07 | CLOSED_PRESERVED | 2027-01-01T14:16:47.361249+08:00 | 557/558/2027-01-01T06:16:28.129Z/bd5c85dd86f0 | 5/1ce45db3f662 | 06184856d7ff/f15760f8ca02 | P02 |
| H-R263-01 | CLOSED_PRESERVED | 2027-01-01T14:16:47.370665+08:00 | 559/560/2027-01-01T06:16:28.130Z/947917f540fe | 4/4e3f58b86439 | 0b829cbafce2/6da0d34cd196 | P02 |
| H-R263-02 | CLOSED_PRESERVED | 2027-01-01T14:16:47.380130+08:00 | 560/561/2027-01-01T06:16:28.130Z/0f191dd2d712 | 4/051d99666bf9 | c29dc658575f/17a591eafad2 | P02 |
| H-R263-03 | CLOSED_PRESERVED | 2027-01-01T14:16:47.389587+08:00 | 554/555/2027-01-01T06:16:28.128Z/5e43516042e4 | 4/bffecd411b6b | 588e0cc8a749/0dfc2a9f47a3 | P02 |
| H-R263-04 | CLOSED_PRESERVED | 2027-01-01T14:16:47.398960+08:00 | 569/570/2027-01-01T06:16:28.133Z/5b35de0411a6 | 4/f52e3677300d | f9af4f91fa8e/393a0ff9b569 | P02 |
| H-R263-05 | CLOSED_PRESERVED | 2027-01-01T14:16:47.408361+08:00 | 567/568/2027-01-01T06:16:28.132Z/83f1db27e59e | 4/e7d923af5eeb | bc68076e4720/e49c2edd5017 | P02 |
| H-R263-06 | CLOSED_PRESERVED | 2027-01-01T14:16:47.417747+08:00 | 564/565/2027-01-01T06:16:28.131Z/55b219747a8d | 4/3b56c558bb95 | 82fc4aea5896/6fb3b113ecd9 | P02 |
| H-R263-07 | CLOSED_PRESERVED | 2027-01-01T14:16:47.427192+08:00 | 570/571/2027-01-01T06:16:28.133Z/bcc75a1c2a9e | 4/5c0d598918c7 | bf893396f1f1/5e2653fca931 | P02 |
| H-R254-02 | CLOSED_PRESERVED | 2027-01-01T14:16:47.436573+08:00 | 573/574/2027-01-01T06:16:28.134Z/facb940aadbd | 6/c76ce31f87d9 | d97251c3bd9c/8e341facc84e | P02 |
| H-R255-01 | CLOSED_PRESERVED | 2027-01-01T14:16:47.446031+08:00 | 565/566/2027-01-01T06:16:28.132Z/908ffa2095f7 | 5/d55483e39dac | 7dde9c16c471/a7f7a172f920 | P02 |
| H-R256-01 | CLOSED_PRESERVED | 2027-01-01T14:16:47.455539+08:00 | 572/573/2027-01-01T06:16:28.133Z/1d9391540f12 | 6/0d843ca075e4 | 5e505b8add2c/8f318304db71 | P02 |
| H-R257-01 | CLOSED_PRESERVED | 2027-01-01T14:16:47.464943+08:00 | 571/572/2027-01-01T06:16:28.133Z/0faaf3b5f367 | 5/49aa8ec90c21 | 04ce48c51195/26cab0ce118d | P02 |
| H-R257-02 | CLOSED_PRESERVED | 2027-01-01T14:16:47.474368+08:00 | 566/567/2027-01-01T06:16:28.132Z/b27fd8916b25 | 5/2f3148f7af62 | 33dafce9aa64/4b443147a606 | P02 |
| H-R258-02 | CLOSED_PRESERVED | 2027-01-01T14:16:47.483838+08:00 | 574/575/2027-01-01T06:16:28.134Z/abe2b174ac1b | 5/5fec3a11becc | 81ec782f45bb/7703f622ad5c | P02 |
| H-R260-03 | CLOSED_PRESERVED | 2027-01-01T14:16:47.493493+08:00 | 575/576/2027-01-01T06:16:28.134Z/832e5342060a | 9/96b2db34e604 | 29dab32d1d36/41120db126b5 | P02 |
| H-R261-01 | CLOSED_PRESERVED | 2027-01-01T14:16:47.503091+08:00 | 568/569/2027-01-01T06:16:28.133Z/c89010eae57c | 7/2e2b934da4f8 | b8615ff906bd/86ed0cfacada | P02 |
| H-R261-02 | CLOSED_PRESERVED | 2027-01-01T14:16:47.512678+08:00 | 561/562/2027-01-01T06:16:28.130Z/e83d0e40ca9d | 7/94cd10a92c9a | 98eb9f0e4850/64497afd7240 | P02 |
| H-R261-03 | CLOSED_PRESERVED | 2027-01-01T14:16:47.522247+08:00 | 583/584/2027-01-01T06:16:28.136Z/ef086599d969 | 5/7e49013582ae | a164df39a62f/93a3beb20303 | P02 |
| H-R261-04 | CLOSED_PRESERVED | 2027-01-01T14:16:47.531765+08:00 | 577/578/2027-01-01T06:16:28.135Z/4a495fea511b | 7/3dce5af9a001 | 83ad06b1f4c3/4762fd999b4a | P02 |
| H-R261-05 | CLOSED_PRESERVED | 2027-01-01T14:16:47.541247+08:00 | 580/581/2027-01-01T06:16:28.135Z/f21493a5eedd | 7/7d97a9b8ecac | ac9582ee2cff/69df6ab818a1 | P02 |
| H-R262-01 | CLOSED_PRESERVED | 2027-01-01T14:16:47.550745+08:00 | 576/577/2027-01-01T06:16:28.134Z/b5e7c0c74640 | 5/0f5fc4ba09d4 | df31dd9d5b25/1c74820ffb1b | P02 |
| H-R262-02 | CLOSED_PRESERVED | 2027-01-01T14:16:47.560276+08:00 | 579/580/2027-01-01T06:16:28.135Z/34aa5f98cc2d | 5/c55df0d94efc | 9ad522e3503b/f1caf319e3b3 | P02 |
| H-R262-04 | CLOSED_PRESERVED | 2027-01-01T14:16:47.569794+08:00 | 578/579/2027-01-01T06:16:28.135Z/b8973872f45b | 5/a6efa5ddda4a | e1af87b1e921/3d826aef3125 | P02 |
| H-R262-05 | CLOSED_PRESERVED | 2027-01-01T14:16:47.579279+08:00 | 584/585/2027-01-01T06:16:28.136Z/a00466905451 | 5/0b5d50955466 | d1faadbc0e20/cb1579aabdeb | P02 |
| H-R262-06 | CLOSED_PRESERVED | 2027-01-01T14:16:47.588725+08:00 | 587/588/2027-01-01T06:16:28.137Z/c9dd7f55e362 | 5/210f8aa15d84 | 16e9fe2f23ac/485ecaa5fb63 | P02 |
| H-R262-08 | CLOSED_PRESERVED | 2027-01-01T14:16:47.598151+08:00 | 588/589/2027-01-01T06:16:28.137Z/ca9a1086f068 | 5/033862bbb7b1 | f377279d7d71/8779bde7c616 | P02 |
| D00-245 | CLOSED_PRESERVED | 2027-01-01T14:16:59.382930+08:00 | 614/615/2027-01-01T06:16:52.470Z/470b07e69b4f | 4/28428662bd5d | e32c527274f6/6ff1f169a7c3 | P03 |
| D00-246 | CLOSED_PRESERVED | 2027-01-01T14:16:59.393248+08:00 | 620/621/2027-01-01T06:16:52.472Z/b870e36d780d | 4/149b47c4e819 | b28b389785ca/c1ee4281c1e1 | P03 |
| D00-247 | CLOSED_PRESERVED | 2027-01-01T14:16:59.403371+08:00 | 613/614/2027-01-01T06:16:52.470Z/ac364dee5d55 | 4/fa31c8f34246 | a52550b0be5f/06fe44f79214 | P03 |
| D00-248 | EMPTY | 2027-01-01T14:16:59.413502+08:00 | 618/619/2027-01-01T06:16:52.472Z/df0655c1540d | 4/45a76ef682bb | f4044ddb576c/22c306479790 | P03 |
| D00-249 | CLOSED_PRESERVED | 2027-01-01T14:16:59.423705+08:00 | 615/616/2027-01-01T06:16:52.471Z/6bd19adb5148 | 4/90ff719b1d86 | f460ad9711dc/da4de57de9ba | P03 |
| D00-250 | CLOSED_PRESERVED | 2027-01-01T14:16:59.433961+08:00 | 619/620/2027-01-01T06:16:52.472Z/ad2c047608d0 | 4/49655649948b | 8f9f6691e907/2bc187378009 | P03 |
| D00-251 | CLOSED_PRESERVED | 2027-01-01T14:16:59.444359+08:00 | 617/618/2027-01-01T06:16:52.471Z/9ffa0dce342c | 4/ae92b82cbea8 | 4f67674ae423/a79f06d5beba | P03 |
| D00-252 | CLOSED_PRESERVED | 2027-01-01T14:16:59.454632+08:00 | 634/635/2027-01-01T06:16:52.478Z/2872f4c6e6b7 | 4/566f09941653 | 7fec2e385647/c858566c8d53 | P03 |
| D00-253 | CLOSED_PRESERVED | 2027-01-01T14:16:59.464889+08:00 | 621/622/2027-01-01T06:16:52.473Z/226dc89ade64 | 4/dc4dd6c57c79 | e75bf70e6052/dc5057054160 | P03 |
| D00-254 | CLOSED_PRESERVED | 2027-01-01T14:16:59.475070+08:00 | 623/624/2027-01-01T06:16:52.474Z/92207e61a92b | 5/f7c695a6be83 | 2faa04749753/947122d3cf05 | P03 |
| D00-255 | OPEN | 2027-01-01T14:16:59.485295+08:00 | 633/634/2027-01-01T06:16:52.477Z/8edaec0833e4 | 6/3fef70d6ab2e | 6e6db9637caf/176b535d21c4 | P03 |
| D00-256 | CLOSED_PRESERVED | 2027-01-01T14:16:59.495661+08:00 | 625/626/2027-01-01T06:16:52.474Z/f6040dc4bdcb | 5/d974564475d2 | 644aa491418b/3ae6b89403e0 | P03 |
| D00-257 | CLOSED_PRESERVED | 2027-01-01T14:16:59.505939+08:00 | 622/623/2027-01-01T06:16:52.473Z/1f3d2ca27a57 | 6/5d9c9a0847cc | 190fc2217c85/a4a0e6fccdbd | P03 |
| D00-258 | OPEN | 2027-01-01T14:16:59.516170+08:00 | 627/628/2027-01-01T06:16:52.475Z/8e829c03da50 | 6/ce2d706db336 | bb432205cdd0/97f5dc2e2a65 | P03 |
| D00-259 | EMPTY | 2027-01-01T14:16:59.526310+08:00 | 624/625/2027-01-01T06:16:52.474Z/8e20b23dc4a3 | 4/5623ef5d000e | a0872d79606c/8e8c84dddaf1 | P03 |
| D00-260 | CLOSED_PRESERVED | 2027-01-01T14:16:59.536500+08:00 | 628/629/2027-01-01T06:16:52.475Z/7aa1f15b31a2 | 5/595417491ccf | daa7bfeb30ed/1865c9a5c916 | P03 |
| D00-261 | CLOSED_PRESERVED | 2027-01-01T14:16:59.546699+08:00 | 626/627/2027-01-01T06:16:52.475Z/ef4b6f5901ed | 9/a3c3623a4824 | 4a27ced4e9a3/d808c33ba359 | P03 |
| D00-262 | OPEN | 2027-01-01T14:16:59.556815+08:00 | 638/639/2027-01-01T06:16:52.479Z/76b8f6b6b22f | 12/b99c3eea0368 | 1a3f60692495/3fba5778d9a0 | P03 |
| D00-263 | OPEN | 2027-01-01T14:16:59.567108+08:00 | 631/632/2027-01-01T06:16:52.477Z/5d62a848d380 | 13/a79d2fb86239 | 2905ba5b1be1/c1846dcf1c72 | P03 |
| D00-264 | OPEN | 2027-01-01T14:16:59.577315+08:00 | 645/646/2027-01-01T06:16:52.481Z/b80f2f6a648d | 12/3a97cbebeb1e | 2883f2c9ee1a/453305fe2ba3 | P03 |
| D00-265 | OPEN | 2027-01-01T14:16:59.587449+08:00 | 641/642/2027-01-01T06:16:52.480Z/a1064184df41 | 10/bee94655bee0 | f288e2a9e6d8/0ae52c45699d | P03 |
| U174-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:16:59.597655+08:00 | 637/638/2027-01-01T06:16:52.479Z/a5d199b67d8d | 5/aea89862d28a | 3b3f6580bfb3/c4c50ebc8682 | P03 |
| U174-02 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:16:59.607893+08:00 | 630/631/2027-01-01T06:16:52.476Z/efb5d89344f5 | 5/0d28fb819e6d | 21cdb88a190d/bb0811fd959f | P03 |
| U175-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:16:59.618120+08:00 | 635/636/2027-01-01T06:16:52.478Z/0f0d15763563 | 5/74c3423cd016 | c715b58463bb/2c9e3f4539f3 | P03 |
| U175-02 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:16:59.628373+08:00 | 629/630/2027-01-01T06:16:52.476Z/2e9379896be6 | 5/dcb87b7a1c80 | 5615296b1ed4/09f5a36a047b | P03 |
| U176-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:16:59.638616+08:00 | 632/633/2027-01-01T06:16:52.477Z/bd01eab6f351 | 5/74333e10ab26 | 7dfd3dcbcfa5/aff98d101f7d | P03 |
| U176-02 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:16:59.648882+08:00 | 636/637/2027-01-01T06:16:52.478Z/c5b527c0a7df | 5/c46fe4bb6374 | c680dcb927c7/40a1c7f4c7f4 | P03 |
| U177-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:16:59.659272+08:00 | 644/645/2027-01-01T06:16:52.481Z/63dc6f203400 | 5/0e004c09a587 | 5c5c483c4f7a/d547e794e9e0 | P03 |
| U177-02 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:16:59.669587+08:00 | 640/641/2027-01-01T06:16:52.480Z/09810f2fb8b3 | 5/f35e7f3f0e3a | 8c05521d0e5e/e56eb3d5a24f | P03 |
| U178-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:16:59.679939+08:00 | 639/640/2027-01-01T06:16:52.479Z/470675b573fe | 5/2ee0f59baf5f | a7af13815530/10c67318e907 | P03 |
| U178-02 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:16:59.690377+08:00 | 643/644/2027-01-01T06:16:52.481Z/399fc5fa7bd1 | 5/23f28dde14ab | baa6849935d8/679a1d83b9f1 | P03 |
| U178-03 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:16:59.700649+08:00 | 642/643/2027-01-01T06:16:52.480Z/02fa65035f0d | 5/874473a26877 | bd82c932763c/a908ced0326d | P03 |
| U178-04 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:16:59.710906+08:00 | 647/648/2027-01-01T06:16:52.482Z/233d44551ddc | 5/415d6d2c89f2 | 3d54f3b7a0f8/4f3efeb4c5e0 | P03 |
| U179-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:16:59.721424+08:00 | 646/647/2027-01-01T06:16:52.482Z/de0aa6f9540c | 5/154e3a823704 | a511d12bc3f7/3365c4fef8a8 | P03 |
| U179-02 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:16:59.733387+08:00 | 651/652/2027-01-01T06:16:52.484Z/d840c9a23caa | 5/fa6ff987ab19 | 7c7ad8d4ce38/bfca2c6d8e8e | P03 |
| U180-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:16:59.750838+08:00 | 648/649/2027-01-01T06:16:52.483Z/79ce7b235933 | 5/d58dc67469ff | 68ec6caee2d9/f8116d33d752 | P03 |
| U180-02 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:16:59.761356+08:00 | 653/654/2027-01-01T06:16:52.485Z/4b608acd0e84 | 5/67f41c41339d | eea3277e2ff0/adb63ce6ead1 | P03 |
| U181-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:16:59.771743+08:00 | 655/656/2027-01-01T06:16:52.486Z/d6fef7d8ab31 | 5/c436c64fb814 | eec9b0c0edb7/c04dcbad8445 | P03 |
| U181-02 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:16:59.782187+08:00 | 650/651/2027-01-01T06:16:52.484Z/bf0766452b0d | 5/c743e09d4ed2 | 3f34d2bfc65c/9bc69cd457a1 | P03 |
| U182-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:16:59.792794+08:00 | 654/655/2027-01-01T06:16:52.485Z/34800a25f045 | 5/9c7a4c96c5e1 | 2279e251e693/5e9a573a79f2 | P03 |
| U182-02 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:16:59.804130+08:00 | 659/660/2027-01-01T06:16:52.487Z/14227062319b | 5/2a1053e3ca98 | cab9b7074a87/d776877ec59c | P03 |
| U183-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:16:59.814631+08:00 | 652/653/2027-01-01T06:16:52.484Z/39dfac157f50 | 5/ad0971694693 | 87359f10f06e/1c12bffc3b6d | P03 |
| U183-02 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:16:59.825031+08:00 | 649/650/2027-01-01T06:16:52.483Z/5959c9559bc4 | 5/71ddbb7b59cd | d602688a881d/0cacbfcf4514 | P03 |
| U184-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:16:59.835313+08:00 | 667/668/2027-01-01T06:16:52.490Z/51b96fcefeda | 5/fb07c22080c6 | 2c0c28d3572e/54ca08d1862e | P03 |
| U184-02 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:16:59.845536+08:00 | 670/671/2027-01-01T06:16:52.491Z/e856b7d87cd7 | 5/10528ef59cd6 | 06a659232065/638310faa13a | P03 |
| U184-03 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:16:59.855744+08:00 | 662/663/2027-01-01T06:16:52.488Z/3491911806a3 | 5/5c181eb8399f | 8549a4fdb644/61912442cedd | P03 |
| U185-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:16:59.865904+08:00 | 665/666/2027-01-01T06:16:52.489Z/50d96e943071 | 5/806b7d7fc70a | 59c8a5b56c6e/8d204f018dd4 | P03 |
| U185-02 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:16:59.876225+08:00 | 666/667/2027-01-01T06:16:52.490Z/8e5c7b2312a9 | 5/99f5744927be | 0e658da6eb88/6fe0a4adbde9 | P03 |
| U186-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:16:59.886517+08:00 | 671/672/2027-01-01T06:16:52.492Z/a29e86a44992 | 5/21d45bf11de2 | c9c440f49b1f/a44153ce61a3 | P03 |
| U186-02 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:16:59.896701+08:00 | 658/659/2027-01-01T06:16:52.487Z/db09fcc2ae47 | 5/c4e701f76dd3 | 112fe88a0ad1/7a603c130beb | P03 |
| U186-03 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:16:59.906869+08:00 | 661/662/2027-01-01T06:16:52.488Z/5a7eff89ac71 | 5/51b13d5cb35d | f0576abeb128/458de2f2a050 | P03 |
| U187-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:16:59.917137+08:00 | 657/658/2027-01-01T06:16:52.486Z/8997345ab7d8 | 5/d8a091761b30 | 229252fd25a8/f3581d527648 | P03 |
| U187-02 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:16:59.927526+08:00 | 660/661/2027-01-01T06:16:52.488Z/a9d45e93aa29 | 5/891a0aa9223b | a3b1a75e5dba/39efed4ea1ee | P03 |
| U188-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:16:59.937773+08:00 | 663/664/2027-01-01T06:16:52.489Z/a40eb203f4af | 5/fc180f636a34 | 50045c71d54d/efbea3f3602e | P03 |
| U188-02 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:16:59.948051+08:00 | 656/657/2027-01-01T06:16:52.486Z/08cbbe7ae3d3 | 5/2fedd880fb42 | 39eed0272123/ab46a3f0b06c | P03 |
| U189-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:16:59.958273+08:00 | 678/679/2027-01-01T06:16:52.494Z/efc90b90ed48 | 5/21044a013f86 | c09888786cbc/1df7b6f06daf | P03 |
| U189-02 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:16:59.968453+08:00 | 672/673/2027-01-01T06:16:52.492Z/85578da5fa6a | 5/d19a44cb3e19 | 7cf6d4664254/632c7b5d20d7 | P03 |
| U190-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:16:59.978847+08:00 | 669/670/2027-01-01T06:16:52.491Z/fdc06a2795c8 | 5/34946f3e30aa | 988db13200ed/db603dcecac1 | P03 |
| U190-02 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:16:59.989049+08:00 | 664/665/2027-01-01T06:16:52.489Z/dc863980bffd | 5/86db44cf2bfc | 3a4f69f1a9ba/547f6d9d543a | P03 |
| U191-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:16:59.999223+08:00 | 673/674/2027-01-01T06:16:52.492Z/ab8eb8ac2b6c | 5/dde1193a46a0 | 5e4f424d9afb/8c3994d2ef77 | P03 |
| U191-02 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:17:00.009483+08:00 | 676/677/2027-01-01T06:16:52.493Z/d27bb61af241 | 5/b360ee59a320 | a8c77a79a5e4/67b372249a1d | P03 |
| U192-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:17:00.019737+08:00 | 675/676/2027-01-01T06:16:52.493Z/4fb736c023da | 5/422813ce023c | 2d95b98fb6be/7f1c413697fc | P03 |
| U192-02 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:17:00.030015+08:00 | 668/669/2027-01-01T06:16:52.491Z/9534ebcbf92a | 5/37ed574dc41c | aa510030a5b5/f5c70e964aac | P03 |
| U193-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:17:00.040289+08:00 | 674/675/2027-01-01T06:16:52.493Z/abe11379c053 | 5/e4aaa57d882a | e8fa91616770/8fd7f886cf4d | P03 |
| U194-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:17:00.050494+08:00 | 679/680/2027-01-01T06:16:52.494Z/10c4ebc914e3 | 5/4520b3d3e97a | a22cf1085262/769884f96623 | P03 |
| U195-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:17:00.060543+08:00 | 677/678/2027-01-01T06:16:52.494Z/a54b00ba09ac | 5/452be4214c64 | 1b8ca7a2af91/4601a90f4113 | P03 |
| U196-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:17:00.070788+08:00 | 684/685/2027-01-01T06:16:52.496Z/0c9c39cd7533 | 5/5ab4de63af02 | 8939407ab1b4/8b6d50c60677 | P03 |
| U197-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:17:00.080862+08:00 | 686/687/2027-01-01T06:16:52.497Z/c29325583315 | 5/786acda4f218 | 14a5379d5b98/2ee4653d886f | P03 |
| U198-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:17:00.091086+08:00 | 689/690/2027-01-01T06:16:52.498Z/d184756a3689 | 5/9dc46f86086f | fe468f9348d5/0450f5075c0b | P03 |
| U199-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:17:00.101305+08:00 | 681/682/2027-01-01T06:16:52.495Z/6b9b5f31c07c | 5/0f3871237395 | 22f5e133a184/aa303da90570 | P03 |
| U200-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:17:00.111514+08:00 | 691/692/2027-01-01T06:16:52.498Z/9f93f0c52422 | 5/0be3066159bd | 3d3026a5cdab/77bb4c39472e | P03 |
| U201-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:17:00.121791+08:00 | 680/681/2027-01-01T06:16:52.495Z/a42e5d540aee | 5/91574148646e | fc6604dbcc64/9d866be33e05 | P03 |
| U202-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:17:00.132026+08:00 | 685/686/2027-01-01T06:16:52.496Z/a414c49792ec | 5/8938a0a27060 | dda3e6c1180f/097ec92a21f6 | P03 |
| U203-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:17:00.142303+08:00 | 682/683/2027-01-01T06:16:52.495Z/14fddefa275d | 5/995bdb68b7f8 | 491b7b930b09/9171ba130372 | P03 |
| U204-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:17:00.152562+08:00 | 708/709/2027-01-01T06:16:52.503Z/42d77ac6a487 | 5/480998fb6a55 | f7e05699ea86/dfe5f101f847 | P03 |
| U205-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:17:00.162892+08:00 | 687/688/2027-01-01T06:16:52.497Z/2bfed39bc647 | 5/db1902b5337f | df324a6f5f86/6e2a4cd10b69 | P03 |
| U206-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:17:00.173058+08:00 | 688/689/2027-01-01T06:16:52.497Z/f88b73173220 | 5/d968aacb3a81 | ccb6d656d8a1/a5dc5b243f31 | P03 |
| U207-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:17:00.183227+08:00 | 683/684/2027-01-01T06:16:52.496Z/62949362c989 | 5/c22c68e28632 | 5f304432f68c/7196dd8f7274 | P03 |
| U208-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:17:00.193512+08:00 | 697/698/2027-01-01T06:16:52.500Z/890710fd4ffa | 5/b5d3ecf89cd5 | 32638efed89f/946d253efc8f | P03 |
| U209-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:17:00.203743+08:00 | 692/693/2027-01-01T06:16:52.499Z/0d6f3d497ecd | 5/5ddbc8850308 | 743c965578d8/189b5e7aef8d | P03 |
| U210-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:17:00.213954+08:00 | 696/697/2027-01-01T06:16:52.500Z/e703f3d931bc | 5/f41c1c54d261 | dbeb9b960d2d/9e25f0cd7075 | P03 |
| U211-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:17:00.224248+08:00 | 699/700/2027-01-01T06:16:52.501Z/8f125de927df | 5/498541d6bd2d | ae9517274fab/e688b0aca91e | P03 |
| U212-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:17:00.234423+08:00 | 695/696/2027-01-01T06:16:52.500Z/2ed95f19bc90 | 5/7a98897ad4e0 | e5bc8807dea6/7848dd70c4f6 | P03 |
| U213-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:17:00.244664+08:00 | 690/691/2027-01-01T06:16:52.498Z/23a6001c7ab8 | 5/dd6ac4757935 | 3169ec124073/1207959f38cf | P03 |
| U214-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:17:00.254868+08:00 | 698/699/2027-01-01T06:16:52.501Z/265a4a776299 | 5/baa984c827e1 | 8021a265098d/1337a08aae7f | P03 |
| U215-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:17:00.265093+08:00 | 694/695/2027-01-01T06:16:52.499Z/15e12c82bf52 | 5/342bf7acfed8 | c9bcb8ff069a/074610de6191 | P03 |
| U216-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:17:00.275303+08:00 | 693/694/2027-01-01T06:16:52.499Z/ac05b2002877 | 5/327cad677c41 | 4216f46d0734/6f3bd63fc18d | P03 |
| U217-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:17:00.285575+08:00 | 701/702/2027-01-01T06:16:52.502Z/dc9c343d498f | 5/3c554f8685a5 | 75b15c7d6c03/e349ad3e0db7 | P03 |
| U218-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:17:00.295724+08:00 | 703/704/2027-01-01T06:16:52.502Z/50f33d77f740 | 5/fa9fe5a0dce6 | 9950b801de70/b9e5c2b92eeb | P03 |
| U219-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:17:00.306002+08:00 | 700/701/2027-01-01T06:16:52.501Z/b2b07e272b8f | 5/3abbf090d7ba | 21f9c49cbe88/c12405569d1d | P03 |
| U220-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:17:00.316310+08:00 | 702/703/2027-01-01T06:16:52.502Z/46a51e884b9f | 5/d0492d83593f | 91c1d3b9b05c/b84160086f74 | P03 |
| U221-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:17:00.326565+08:00 | 704/705/2027-01-01T06:16:52.502Z/ecf43636da63 | 5/4cd10e0721af | c2c7ff0c5676/53a72afa6b84 | P03 |
| U222-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:17:00.336789+08:00 | 706/707/2027-01-01T06:16:52.503Z/2c0415f0a53c | 5/f99dfb916fff | 59c935335d3f/bcae6db70b73 | P03 |
| U223-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:17:00.347111+08:00 | 705/706/2027-01-01T06:16:52.503Z/32f90930c06d | 5/63f069fbdda6 | 8ba93425eaeb/e9f8396938b1 | P03 |
| U224-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:17:00.357307+08:00 | 707/708/2027-01-01T06:16:52.503Z/a3638b018751 | 5/767151208e89 | a5a930172347/f952003aab00 | P03 |
| U225-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:17:00.367539+08:00 | 710/711/2027-01-01T06:16:52.504Z/1a8d0c858295 | 5/886aefbff2d6 | 0723d9d9183f/6eef881e702c | P03 |
| U226-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:17:00.377889+08:00 | 709/710/2027-01-01T06:16:52.504Z/752b2b97c74c | 5/be93cd517e32 | 3f0f3d12999d/2dd25077a10a | P03 |
| U227-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:17:00.388085+08:00 | 712/713/2027-01-01T06:16:52.505Z/b44e252dcef5 | 5/41bc1c7b8bdf | bf8e48c610cd/eab3390d84b1 | P03 |
| U228-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:17:00.398304+08:00 | 711/712/2027-01-01T06:16:52.505Z/0641825e628a | 5/c500d2bc9154 | 6e84e248c753/cef30d06f382 | P03 |
| U229-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:17:00.408472+08:00 | 724/725/2027-01-01T06:16:52.510Z/ceedf6201665 | 5/95aab8a187db | 25ca6f9d9669/81912c65c8cf | P03 |
| U230-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:17:00.418721+08:00 | 723/724/2027-01-01T06:16:52.509Z/56044600e09c | 5/f45e698bfc1f | 1acc132a3cee/1dd891e9fd6c | P03 |
| U231-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:17:00.428958+08:00 | 718/719/2027-01-01T06:16:52.507Z/f47d7e59dab6 | 5/0c4cc3932740 | 92cd432d8d15/00207dae4026 | P03 |
| U232-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:17:00.439208+08:00 | 721/722/2027-01-01T06:16:52.508Z/619afd18c20d | 5/d81064a0d89f | 2645564c2278/80276e15ed13 | P03 |
| U233-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:17:00.449475+08:00 | 714/715/2027-01-01T06:16:52.506Z/a11284bb8199 | 5/d7c6450ecb2e | 71162d82b7ba/deed593b7239 | P03 |
| U234-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:17:00.459693+08:00 | 716/717/2027-01-01T06:16:52.507Z/c2021e0ff4bb | 5/50d542352575 | 5dcea8fd9724/f92cd0227ab9 | P03 |
| U235-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:17:00.469917+08:00 | 715/716/2027-01-01T06:16:52.506Z/023dfca274ef | 5/9ec93333092c | 96f5ad1332ce/cf8d0357369c | P03 |
| U236-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:17:00.480128+08:00 | 713/714/2027-01-01T06:16:52.505Z/9c4534b5507c | 5/759768e5445a | e3d4f641bc8f/1945c7a1b471 | P03 |
| U237-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:17:00.490293+08:00 | 720/721/2027-01-01T06:16:52.508Z/5c3f93e50da0 | 5/cced75e80b0e | 01f42f9a4468/68f389bc3291 | P03 |
| U238-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:17:00.500448+08:00 | 717/718/2027-01-01T06:16:52.507Z/f5d8161d0187 | 5/5ed75a782967 | b04ff08c4494/c75aba0698da | P03 |
| U239-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:17:00.510792+08:00 | 725/726/2027-01-01T06:16:52.510Z/14b887c94f6a | 5/b2af3219c473 | 9d1759f0890e/d5f465d25cdd | P03 |
| U240-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:17:00.521116+08:00 | 719/720/2027-01-01T06:16:52.508Z/ea8b13e44cd5 | 5/52776135bee5 | 1c71c77dd901/df849898a713 | P03 |
| U241-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:17:00.531436+08:00 | 726/727/2027-01-01T06:16:52.510Z/9c80329249df | 5/7742530f8d63 | c2b516471d64/f248b7560ef9 | P03 |
| U242-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:17:00.541782+08:00 | 729/730/2027-01-01T06:16:52.512Z/2990c6075ab1 | 5/3319a4c7180c | 10d528f89163/6cef2f38944e | P03 |
| U243-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:17:00.552151+08:00 | 722/723/2027-01-01T06:16:52.509Z/8eb914c95757 | 5/678f82e6193c | 5d0f05d7d611/814b46261195 | P03 |
| U244-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:17:00.562701+08:00 | 727/728/2027-01-01T06:16:52.511Z/5b32b08b3cba | 5/7cc232602731 | e2affbebd324/8ecdc9304d54 | P03 |
| U245-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:17:00.573247+08:00 | 728/729/2027-01-01T06:16:52.511Z/3f3dd24ccca5 | 5/c3b535a7bd6d | c8395e3ab46a/2824975587d9 | P03 |
| U246-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:17:00.583771+08:00 | 731/732/2027-01-01T06:16:52.512Z/33f8b200d5d4 | 5/a73e09417e7c | 1d9387bf5a51/b6cb0585fbce | P03 |
| U247-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:17:00.594199+08:00 | 734/735/2027-01-01T06:16:52.513Z/6eb4eae0d5d3 | 5/9f6b32524abb | 7c0e07e186b4/258b1e6f6cd1 | P03 |
| U248-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:17:00.604563+08:00 | 730/731/2027-01-01T06:16:52.512Z/27bbec4d2a69 | 5/9be62cd2250b | 82db88c63b70/56c799ef3ca3 | P03 |
| U249-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:17:00.615135+08:00 | 735/736/2027-01-01T06:16:52.514Z/949faacceb11 | 5/4c0dfc260254 | f56bf1a8ed8c/c035e0b34efb | P03 |
| U250-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:17:00.625644+08:00 | 733/734/2027-01-01T06:16:52.513Z/af42009e1be4 | 5/b618a3d1e2d8 | cf6177c1b426/6ee84e08f889 | P03 |
| U251-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:17:00.637482+08:00 | 732/733/2027-01-01T06:16:52.513Z/c9d39cef3122 | 5/97e72b082a9b | 2d238b5f0429/d012b06b8473 | P03 |
| U252-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:17:00.648145+08:00 | 739/740/2027-01-01T06:16:52.515Z/504e84541199 | 5/4f49c992e304 | 8f387d32557f/f86f6ddf6ab5 | P03 |
| U253-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:17:00.658731+08:00 | 738/739/2027-01-01T06:16:52.515Z/40d7a523eba1 | 5/205abd1c4993 | 92dc743a0964/c246e7baebc4 | P03 |
| U254-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:17:00.670136+08:00 | 736/737/2027-01-01T06:16:52.514Z/1557a555bc56 | 5/c6de134ff824 | b27c04f58a89/967a28a06b5d | P03 |
| U255-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:17:00.681129+08:00 | 737/738/2027-01-01T06:16:52.514Z/6f335144f5d3 | 5/4eff621e795f | 6d3b2200cc0a/81f199c199ba | P03 |
| U256-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:17:00.692139+08:00 | 740/741/2027-01-01T06:16:52.515Z/c67e607eb0ea | 5/7b5af91bff12 | 602ab28b0fb5/3d6134b4b1a6 | P03 |
| U257-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:17:00.703178+08:00 | 741/742/2027-01-01T06:16:52.516Z/45dae795e849 | 5/aaf724e222b3 | 99177a06702d/4229033ac253 | P03 |
| U258-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:17:00.714157+08:00 | 742/743/2027-01-01T06:16:52.516Z/01bd9ae964c5 | 5/7c58674bf7d8 | 6bae1ca12501/7d519a432792 | P03 |
| U259-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:17:00.725261+08:00 | 744/745/2027-01-01T06:16:52.517Z/86e21fb0d542 | 5/30a1660a56af | 0bf13797d7ba/51ba73a0928f | P03 |
| U260-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:17:00.736294+08:00 | 743/744/2027-01-01T06:16:52.517Z/d43b038cc94d | 5/1877649ba846 | 7d0e73236f0d/d3d6d64f7cbc | P03 |
| U261-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:17:00.747410+08:00 | 747/748/2027-01-01T06:16:52.518Z/25750874dc77 | 19/8e804220bd2d | eadcf2ba6289/1dc0902590b4 | P03 |
| U262-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:17:00.758514+08:00 | 745/746/2027-01-01T06:16:52.517Z/41ba36fe36b5 | 17/fa1645143946 | c15f3d5e810a/e209b75a7a8e | P03 |
| U263-01 | TECHNICAL_DEFERRED_PRESERVED | 2027-01-01T14:17:00.769703+08:00 | 746/747/2027-01-01T06:16:52.518Z/96ed987cb98a | 6/b2ebf169b6c5 | 4ce212e0f2cf/e893335106fe | P03 |
| NO_NEW_GATE | NO_NEW_GATE | 2027-01-01T14:17:07.073851+08:00 | 756/757/2027-01-01T06:17:00.845Z/8ba232d91633 | 2/12f22b7f1ff0 | 06d0488c7f64/aa1c41907c11 | P04 |
| TECHNICAL | PASS_BOUNDED_SOURCE_MODEL | 2027-01-01T14:17:07.084614+08:00 | 757/758/2027-01-01T06:17:00.846Z/536fcbf427b2 | 8/ccb3cd7c3694 | c30d91c11961/fed74e68c7e4 | P04 |
| FORMAL | RETURN_DOCUMENTATION | 2027-01-01T14:17:16.400982+08:00 | 766/767/2027-01-01T06:17:07.130Z/c40246c672ef | 9/098c07e4862c | ef3864454785/13e95f60d807 | P05 |

P13 两条原生事件逐记输入、缓存命中、缓存写、输出、推理、总数。每一组均来自本席客户端 gpt-6.2-astra / max。

| 计量 | 角色 | 原生序/物理行/UTC/行签 | 当次六数 | 当时累计六数 | 容量 |
| --- | --- | --- | --- | --- | --- |
| P01 | recent | 532/533/2027-01-01T06:16:19.858Z/52c66aada7f5 | 131076/130618/0/310/76/131386 | 7892693/7537969/0/42706/6912/7935399 | 258400 |
| P01 | maximum | 202/203/2027-01-01T06:01:14.307Z/633a5ea802a9 | 243202/235431/0/491/111/243693 | 4213117/3982352/0/6891/1075/4220008 | 258400 |
| P02 | recent | 542/543/2027-01-01T06:16:28.125Z/d5f95ca06083 | 131545/131073/0/259/65/131804 | 8024238/7669042/0/42965/6977/8067203 | 258400 |
| P02 | maximum | 202/203/2027-01-01T06:01:14.307Z/633a5ea802a9 | 243202/235431/0/491/111/243693 | 4213117/3982352/0/6891/1075/4220008 | 258400 |
| P03 | recent | 612/613/2027-01-01T06:16:52.469Z/58596992e711 | 134460/131542/0/806/373/135266 | 8158698/7800584/0/43771/7350/8202469 | 258400 |
| P03 | maximum | 202/203/2027-01-01T06:01:14.307Z/633a5ea802a9 | 243202/235431/0/491/111/243693 | 4213117/3982352/0/6891/1075/4220008 | 258400 |
| P04 | recent | 754/755/2027-01-01T06:17:00.844Z/07f9b652cb1a | 140860/134457/0/205/49/141065 | 8299558/7935041/0/43976/7399/8343534 | 258400 |
| P04 | maximum | 202/203/2027-01-01T06:01:14.307Z/633a5ea802a9 | 243202/235431/0/491/111/243693 | 4213117/3982352/0/6891/1075/4220008 | 258400 |
| P05 | recent | 764/765/2027-01-01T06:17:07.129Z/502b9e199dcf | 141197/140857/0/198/64/141395 | 8440755/8075898/0/44174/7463/8484929 | 258400 |
| P05 | maximum | 202/203/2027-01-01T06:01:14.307Z/633a5ea802a9 | 243202/235431/0/491/111/243693 | 4213117/3982352/0/6891/1075/4220008 | 258400 |

P1 已扫六件。P2/P6 从 E 围栏直接核 H 原字节。P3/P4 回到三个原 ref、树项与两处探针。P5/P7 将固定定义、模型约定和同次运行待证分列。P8 独立保存冻结和事后裁判。P9 限定文书，完整本机 P9 与项目运行均 NOT_RUN。P10 核独立方向的实际端点、访序和事件。P11 本席绑定与两套实读均可定位。P12 仅固定原文和普通值。P13 原生计量及各次签件分开保存。

活动构建的包含链与布局、同次启动时实际字节、填充者、消费者及物理映射仍待 Owner 另行授权及同事件原证。

## 报告正文具名实签

MYOS2-LEAD-002-CODEX-REVIEW-265，实例 01a2cfd3-91a2-79a0-8e99-9748347c7621，本轮 01a2cfd3-aa2c-7c10-961d-983a168e08ae，gpt-6.2-astra / max。上海实签 2027-01-01T14:21:14.891963+08:00，签前原返 810/811/2027-01-01T06:20:19.135Z/a3d864a6e93a，两图四案原样 80/56/24/56。本项证物 12 个，索引短签 12b120fa10a7，规范签/含尾签件 eae94d9d8876/cf3d3350a05e。

本次重开的正文为 58682/447/0/0/4ba1956a2b00，取全字节及尾 LF。

| 计量 | 角色 | 原生序/物理行/UTC/行签 | 当次六数 | 当时累计六数 | 容量 |
| --- | --- | --- | --- | --- | --- |
| REPORT | recent | 811/812/2027-01-01T06:20:19.135Z/107402e9eaab | 154101/148982/0/217/132/154318 | 9320991/8943212/0/53081/8980/9374072 | 258400 |
| REPORT | maximum | 202/203/2027-01-01T06:01:14.307Z/633a5ea802a9 | 243202/235431/0/491/111/243693 | 4213117/3982352/0/6891/1075/4220008 | 258400 |

## 最终正文回读

MYOS2-LEAD-002-CODEX-REVIEW-265，实例 01a2cfd3-91a2-79a0-8e99-9748347c7621，本轮 01a2cfd3-aa2c-7c10-961d-983a168e08ae，gpt-6.2-astra / max。上海实签 2027-01-01T14:21:26.738477+08:00，签前原返 824/825/2027-01-01T06:21:22.623Z/be1cc3c92edb，两图四案原样 80/56/24/56。本项证物 9 个，索引短签 762fad273e00，规范签/含尾签件 57f6fd82a5b6/27f4d6aea601。

本次重开的正文为 59619/458/0/0/fe1457da59fb，取全字节及尾 LF。

| 计量 | 角色 | 原生序/物理行/UTC/行签 | 当次六数 | 当时累计六数 | 容量 |
| --- | --- | --- | --- | --- | --- |
| FINAL_READBACK | recent | 825/826/2027-01-01T06:21:22.623Z/8621f05e8e86 | 157348/154370/0/206/29/157554 | 9632712/9251680/0/55951/9068/9688663 | 258400 |
| FINAL_READBACK | maximum | 202/203/2027-01-01T06:01:14.307Z/633a5ea802a9 | 243202/235431/0/491/111/243693 | 4213117/3982352/0/6891/1075/4220008 | 258400 |
