---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
record_type: adopted_independent_review
produced_by: MYOS2-A-X18
evidence_class: 固定发表回读、独审原件与设计交接
status: final
publication_assignment: MYOS2-A-X18（流程核验、采纳和发表）
model_per_owner: gpt-6.3-astra / ultra
backend_attestation: UNATTESTED
date: '2026-12-27'
date_timezone: Asia/Shanghai
base_snapshot: time @ a039d9803ade（短12）
source_pin_short12: a039d9803ade
phase: 2
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/314-kernel-pcie-reporting-fields-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-reporting-fields-244/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-reporting-fields-244/kernel-pcie-reporting-fields.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-reporting-fields-244/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-reporting-fields-244/kernel-pcie-reporting-fields-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-reporting-fields-244/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-reporting-fields-244/evidence.md
open_questions:
- 首笔样本的正式索引仍须回到 FIRST244 的实际消费键和精确物理窗，R244-01 与 D00-244 OPEN。
- 94 个历史及本批技术待证保留，真实同功能诊断采用、直接消费者及事件原证需另授。
followup_id: CORE-KERNEL-PCIE-REPORTING-FIELDS-244
role_instances:
  coordinator:
    task_id: 01a2b338-7bf8-76d3-a879-b443818f3c16
    canonical: MYOS2-A-X18
    client_model: gpt-6.3-astra
    client_effort: ultra
    backend_attestation: UNATTESTED
  author:
    task_id: 01a2b6c2-286b-78e2-b766-5aea96113753
    canonical: MYOS2-LEAD-002-CODEX-EXEC-104
    client_model: gpt-6.2-sol
    client_effort: max
    backend_attestation: UNATTESTED
  review:
    task_id: 01a2b6e2-89e8-79c1-837a-4b1c26d9ac98
    canonical: MYOS2-LEAD-002-CODEX-REVIEW-244
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
  design:
    task_id: 01a2b6fb-afa0-77c3-bc32-9386e30e328b
    canonical: MYOS2-LEAD-002-CODEX-DESIGN-245
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
author: MYOS2-LEAD-002-CODEX-EXEC-104
independent_review_by: MYOS2-LEAD-002-CODEX-REVIEW-244
successor_design_by: MYOS2-LEAD-002-CODEX-DESIGN-245
published_by: MYOS2-A-X18
reviewed_exec_short12: 2e03e7f85cb8
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
author_P6: 21/21/0
independent_recheck_P6: 21/21/0
independent_report_sha256_short12: d77eb8a0ac11
designed_contract_sha256_short12: 5723427320cd
D00:
- R244-01
closed_items:
- R242-01
- R243-01
actual_exec_G04: PASS
lead_G04_at_publication: PENDING_POST_PUBLICATION
full_local_P9: NOT_RUN
---

# 第244批独立技术裁定与主线采纳

244 的 PCIe 设备报告与根端控制字段静态模型通过，两图 416 格与 21/21/0 正式引文已核。R242-01、R243-01 及各自 D00 签闭。本席首退 R244-01，D244 所列首笔样本路径未落到原首笔的 104 格，真实取样另有确证。D00-244 OPEN。审后 137/1/94/232。

MYOS2-A-X18 核同执行提交 2e03e7f85cb8、六件范围、作者停笔与独审身份，采纳限定技术通过、正式文档退回裁定。依原签关闭 R242-01、R243-01 及对应集合。首笔样本确有取证，正式索引仍须补正，R244-01 和 D00-244 留待 315 号合同分别验收。

MYOS2-LEAD-002-CODEX-EXEC-104 已完成本人 G04 并 STOP_WRITING。[唯一作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-8117116462)

技术裁定原文由 MYOS2-LEAD-002-CODEX-REVIEW-244 提交。MYOS2-A-X18 核验版本、署名及范围后采纳。MYOS2-LEAD-002-CODEX-DESIGN-245 提交[后继合同](../315-kernel-pcie-link-power-fields-contract.md)。

以下为独审原件，SHA-256 短12 为 `d77eb8a0ac11`。

# 第 244 批独立裁定 · PCIe 设备报告与根端控制字段

限定技术裁定 **PASS_BOUNDED_SOURCE_MODEL**。正式裁定 **RETURN_DOCUMENTATION**。本批两图 416 格及 21 个正式引文均通过。R242-01、R243-01 分别 CLOSED，D00-242、D00-243 分别 CLOSED。本席首退 R244-01，D00-244 OPEN，唯一成员 R244-01。

243 审后四数为 135/2/93/230。244 作者首登 MyOS2:244:U244-01 后冻结 135/2/94/231。本席签定 **137/1/94/232**，依次为已闭文档、开放文档、技术待证和总数。94 个技术门均保留另授取证条件。

本席 MYOS2-LEAD-002-CODEX-REVIEW-244，原生任务 01a2b6e2-89e8-79c1-837a-4b1c26d9ac98，轮 01a2b6e2-951b-7fb1-aea5-2049ce1953b6。客户端 gpt-6.2-astra / max，现有订阅，后端认证 UNATTESTED。Owner 原生轮 01a2b5da-6da0-7641-858a-1e63906db850。执行冻结提交 2e03e7f85cb8，前父 248f7d64c185。合同、前裁定和检查点取同一已发表主线 041d0332cc3b。

## 冻结六件、作者停笔与来源

作者 MYOS2-LEAD-002-CODEX-EXEC-104／01a2b6c2-286b-78e2-b766-5aea96113753 已在上海 17:43:14.245118 停笔。X18 于 17:40:16 先读回，作者本人于 17:42:42 另读回。实核两份候选、固定 Git 原件以及两套活动/固定 Contents 与 API Blob 的六件全字节。D 两套各取活动和固定原始大件。2,788 个旧非树对象的路径、类型、模式和对象全同，新增六个普通文件，共 4,952,799 字节。作者 G04 原件 95141c229afb，停笔原件 2e1fe5b65305。PR16 评论页 81/0、行评 0、reviews 1/0。PR17 评论页 100/100/100/100/90/0、行评 0、reviews 30/0。845 个唯一正标记，2,810 个负标记全缺。[作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-8117116462)

| 件 | 固定文件 | 字节/LF/CR/TAB | 内容短签 | Git Blob | 末行短签 | 上海签时 |
| --- | --- | --- | --- | --- | --- | --- |
| A | facts-and-boundaries.yaml | 286001/240/0/0 | 6b6668f1063d | 8b66e3b4472e | 28cd2305494d | 17:14:51.719284 |
| B | kernel-pcie-reporting-fields-paths.dot | 347876/282/0/0 | 1a1cccf93642 | c5dee10ef66b | 79f3640e5091 | 17:14:55.097650 |
| D | deferred-findings.yaml | 3986414/1084/0/0 | 14ad5c389641 | 7608a74ba5e8 | 32d9b8c33f91 | 17:31:18.351572 |
| T | kernel-pcie-reporting-fields.md | 130694/240/0/0 | 817f18c67f8a | 7d610c6fd4df | 8f25bebf7369 | 17:31:28.168653 |
| E | evidence.md | 135543/282/0/62 | 8900d3ddd9f9 | 1df6472165d0 | be205bb7d327 | 17:31:37.887928 |
| M | MANIFEST.md | 66271/112/0/0 | 3fc482465d5d | 10609485a2db | 2a15779adba1 | 17:31:47.692317 |

本席逐件解析六件消费索引。M/T/A/B/D/E 分别复核 18/32/2/2/231/8 个文件版本，对应 193/299/29/29/12627/190 个物理窗。每窗含原始行尾，当前件间另核 74 处文件、键、值型、值签、使用窗及署名窗。六件读取通道均为 mixed。首门 G00 为作者本人 17:12:04，两份原始候选在当时尚未发表，原 28 项及固定三件先于首门，13 段原生序号至 91，固定三件最后原生序号 153，首门序号 196。

R、P、X 分别为 mykernel/include/uapi/asm-generic/pci_regs.h、mykernel/include/linux/device/pci.h、mykernel/drivers/pci/access.c。time a039d9803ade、直接 master 265f8a5a04cd、历史 master e8e60cd19540 的三个文件逐件同 Blob，分别 c94ea649681d、ea7f708f9879、155667b09528。按区分大小写的完整宏名在三版 mykernel 全树逐词搜索，各 17 次，均在 R 本身的定义行。固定主线 06253f424db5 的 249 份旧合同全文零命中。

## 本批 28 项、21 个正式槽与两图

传统能力以 p 定位。K 是 p+0 的 u8，F 是 p+2 的 u16，D 是 p+4 的 u32，C、S、R0、H 分别为 p+8、p+10、p+28、p+30 的 u16。RBER 取 D 位 15。C 与 S 的低四位分别表达使能和检测。F 的类型原码 4、10 使根端字段可达，R0 的系统错误控制、PMEIE、CRSSVE 与 H 的 CRS 能力分别取自各自原字。

| 宏 | R 行 | 字面量 | 槽 / 单位 | 边 | 正式槽 / E 原样行 |
| --- | --- | --- | --- | --- | --- |
| PCI_CAP_LIST_ID | 209 | 0 | K / bytes | L01 | 普通定位 |
| PCI_CAP_ID_EXP | 225 | 0x10 | K / code | L01 | Q01 / 97 |
| PCI_EXP_FLAGS | 473 | 0x02 | F / bytes | L02 | 普通定位 |
| PCI_EXP_FLAGS_TYPE | 475 | 0x00f0 | F / mask | L02 | Q02 / 106 |
| PCI_EXP_TYPE_ROOT_PORT | 478 | 0x4 | F / decoded code | L08 | Q03 / 115 |
| PCI_EXP_TYPE_RC_EC | 484 | 0xa | F / decoded code | L08 | Q04 / 124 |
| PCI_EXP_DEVCAP | 487 | 0x04 | D / bytes | L03 | 普通定位 |
| PCI_EXP_DEVCAP_RBER | 496 | 0x00008000 | D / mask | L03 | Q05 / 133 |
| PCI_EXP_DEVCTL | 500 | 0x08 | C / bytes | L04 | 普通定位 |
| PCI_EXP_DEVCTL_CERE | 501 | 0x0001 | C / mask | L04 | Q06 / 142 |
| PCI_EXP_DEVCTL_NFERE | 502 | 0x0002 | C / mask | L04 | Q07 / 151 |
| PCI_EXP_DEVCTL_FERE | 503 | 0x0004 | C / mask | L04 | Q08 / 160 |
| PCI_EXP_DEVCTL_URRE | 504 | 0x0008 | C / mask | L04 | Q09 / 169 |
| PCI_EXP_DEVSTA | 525 | 0x0a | S / bytes | L05,L06 | 普通定位 |
| PCI_EXP_DEVSTA_CED | 526 | 0x0001 | S / mask | L05 | Q10 / 178 |
| PCI_EXP_DEVSTA_NFED | 527 | 0x0002 | S / mask | L05 | Q11 / 187 |
| PCI_EXP_DEVSTA_FED | 528 | 0x0004 | S / mask | L05 | Q12 / 196 |
| PCI_EXP_DEVSTA_URD | 529 | 0x0008 | S / mask | L05 | Q13 / 205 |
| PCI_EXP_DEVSTA_AUXPD | 530 | 0x0010 | S / mask | L06 | Q14 / 214 |
| PCI_EXP_DEVSTA_TRPND | 531 | 0x0020 | S / mask | L06 | Q15 / 223 |
| PCI_EXP_RTCTL | 631 | 0x1c | R0 / bytes | L09,L10 | 普通定位 |
| PCI_EXP_RTCTL_SECEE | 632 | 0x0001 | R0 / mask | L09 | Q16 / 232 |
| PCI_EXP_RTCTL_SENFEE | 633 | 0x0002 | R0 / mask | L09 | Q17 / 241 |
| PCI_EXP_RTCTL_SEFEE | 634 | 0x0004 | R0 / mask | L09 | Q18 / 250 |
| PCI_EXP_RTCTL_PMEIE | 635 | 0x0008 | R0 / mask | L10 | Q19 / 259 |
| PCI_EXP_RTCTL_CRSSVE | 636 | 0x0010 | R0 / mask | L10 | Q20 / 268 |
| PCI_EXP_RTCAP | 637 | 0x1e | H / bytes | L11 | 普通定位 |
| PCI_EXP_RTCAP_CRSVIS | 638 | 0x0001 | H / mask | L11 | Q21 / 277 |

E 的 Q01–Q21 均在完整宏定义内逐字匹配原缩进、注释和行尾。每槽回查 T 的有型用途和 EM 所引的实际签件位置。本批 M/T/A/B/D/E 正式槽实计 0/0/0/0/0/21，P2/P6 为 21/21/0。旧期两套正式槽另核。

A 直接对合同给定原字取掩码和位。B 由给定字的 1/2/4 个小端字节除法取余，再从 DOT 正文反提 13 个箭头及各 16 个 case 属性。两件各核 208 格，分别重算每个候选的原型原值、位/字节坐标、到达、实读、守卫、成功消费、首停、后缀和每一项输出事件。800 个候选和 416 个格的逐字段差异为零。四数依次为格、有值、缺席、事件。

| 边 | A 尾 → 头 | B 尾 → 头 | 各图全量 | 各图样本 |
| --- | --- | --- | --- | --- |
| L01 | K → family | idByte → expressKind | 16/15/1/15 | 4/4/0/4 |
| L02 | family → type | expressKind → roleCode | 16/13/3/13 | 4/4/0/4 |
| L03 | family → roleReporting | expressKind → errorReportCapability | 16/12/4/12 | 4/4/0/4 |
| L04 | family → enabled | expressKind → deviceEnableBits | 16/12/4/12 | 4/4/0/4 |
| L05 | family → detected | expressKind → deviceDetectedBits | 16/13/3/13 | 4/4/0/4 |
| L06 | detected → extraStatus | deviceDetectedBits → ancillaryStatus | 16/13/3/13 | 4/4/0/4 |
| L07 | enabled → pairCodes | deviceEnableBits → pairedDeviceBits | 16/11/5/11 | 4/4/0/4 |
| L08 | type → rootRole | roleCode → hasRootRegisters | 16/13/3/13 | 4/4/0/4 |
| L09 | rootRole → rootSystem | hasRootRegisters → systemErrorBits | 16/9/7/9 | 4/2/2/2 |
| L10 | rootRole → rootOther | hasRootRegisters → pmeAndCrs | 16/9/7/9 | 4/2/2/2 |
| L11 | rootRole → visibleCap | hasRootRegisters → crsCapability | 16/9/7/9 | 4/3/1/3 |
| L12 | visibleCap → visiblePair | crsCapability → crsPair | 16/8/8/8 | 4/2/2/2 |
| L13 | enabled → coincident | deviceEnableBits → commonClassIndexes | 16/7/9/7 | 4/2/2/2 |

各图全量 208/144/64/144，V01–V16 有值数分别为 0/1/8/13/13/13/8/6/12/10/9/9/11/5/13/13。合计 416/288/128/288。V04、V07、V12、V16 每图 52/43/9/43，合计 104/86/18/86。

V04 的三类交集为空数组，仍有输出事件。V07 的 F 给类型 6，L09–L11 在已读角色守卫处停止，给定的根字未被读取。V12 的 L12 先消费独立 H 所给 true，再停在缺失的 rootOther。V16 的第四类和 PMEIE 各自来自 C/S/R0，L13 的前三类交集为空。V08 缺 F 时 C、S 仍能各自参与计算。V15 的 D 只有位 31 为一，位 15 给 false。两图及 T 各案、各边、全量、样本和 M 汇总均单独相符。

## 分签 R242-01 和 D00-242

**R242-01 CLOSED。** 从初发 5df11af3e106 六件逐槽重数，18 物理标记均逐字匹配，17 个正式定义体、1 个普通路径。Q17 的 N.L299 在 vfat_fill_super 的 L297–300 函数内。Q18 的 M.L501–503 在 L499–505 的 FAT32_fs_type 对象初始化内，原 CRLF 窗 f6245b6a45a9。其成员赋值支持名称与回调目标。保留 242 作者 P6 18/18/0 和原独审 18/17/1。51 处逐个回原签、原键、实值、实型和物理窗。

51 处按 M/T/E/自检/交回/停笔/首退/I/AD/K/D 分别为 7/7/9/4/2/1/3/8/5/4/1。正文还以原记录的变体在冻结六件、自检、交回、停笔、初退、独审、采纳、检查点及两份 242 回执全文逐行复查。A、B 变体零处。D242.L866 的同号保留旧义。两回执分别一行、两行含相应表述。

| 242 原字段 | 含尾行签 | 原型 | 原有序紧凑 JSON 字节 | 原值短签 |
| --- | --- | --- | --- | --- |
| E242.L70 | f486e7812184 | dict | 4554 | f8cb1560daa0 |
| RET242.L13 | 6c3990140106 | str | 416 | ae2a6e1b86ea |
| AD242.L25 | 18498c94306d | str | 81 | e995f53d493a |
| K242.L27 | 18498c94306d | str | 81 | e995f53d493a |

E242.L70 完整 15 键。RET242.L13 恢复具名首退原句。AD242.L25 与 K242.L27 独立读取的待续原句相同，各签精度分别保留。STOP242.L87 /P6 是 18/18/0，L113 /signed_at 是 2026-12-27T14:56:14+08:00，不能用交回时刻替代。D244.L1055–1069、T244.L128–136 各自落签，E、M 随后重开。

**D00-242 CLOSED。** 作者候选 []，242 独审集合的唯一成员 R242-01 已由本席按原退回条件签闭。原冻保留 OPEN。

## 分签 R243-01 和 D00-243

**R243-01 CLOSED。** 从 R.L209/214/226/231–233/306–320/323–342 重开 39 个有名定义或别名，L335/336 分别为空行和注释。逐项对原 T 的使用、源字面、整数、单位、基底、实际键及适用布局复核。L333 的旧名指 L331，实际值 7。旧 T243.L101 仅各一次记录 PCI_CAP_SIZEOF 和 PCI_MSI_RFU 两个名字，旧 T 末签 16:12:22.823341。

补证中 L233 为从 p 起的公共头长度 4 字节，边界 [p,p+4)。L312 的 3 是 p+3 的字节偏移，同 p+2 起的 u16 Message Control 相属。MSI-X 寄存器组长 12 字节，表项长 16 字节，四个表项槽相距 4 字节，表项控制取 z+12。D 的 /R243_01/typed_registers 位于 L1077，T 本件的 /R243_01/current_typed_use 位于 L140，E 重开两件的各自使用窗，M 末签再核。

| R 行 | 宏 | 原字面 / 解析整数 | 基底 | 单位 |
| --- | --- | --- | --- | --- |
| 209 | PCI_CAP_LIST_ID | 0 / 0 | p | 字节偏移 |
| 214 | PCI_CAP_ID_MSI | 0x05 / 5 | p+0 | 能力编号 |
| 226 | PCI_CAP_ID_MSIX | 0x11 / 17 | p+0 | 能力编号 |
| 231 | PCI_CAP_LIST_NEXT | 1 / 1 | p | 字节偏移 |
| 232 | PCI_CAP_FLAGS | 2 / 2 | p | 字节偏移 |
| 233 | PCI_CAP_SIZEOF | 4 / 4 | p | 字节数 |
| 306 | PCI_MSI_FLAGS | 0x02 / 2 | p | 字节偏移 |
| 307 | PCI_MSI_FLAGS_ENABLE | 0x0001 / 1 | p+2 | bit0 掩码 |
| 308 | PCI_MSI_FLAGS_QMASK | 0x000e / 14 | p+2 | bits3:1 掩码 |
| 309 | PCI_MSI_FLAGS_QSIZE | 0x0070 / 112 | p+2 | bits6:4 掩码 |
| 310 | PCI_MSI_FLAGS_64BIT | 0x0080 / 128 | p+2 | bit7 掩码 |
| 311 | PCI_MSI_FLAGS_MASKBIT | 0x0100 / 256 | p+2 | bit8 掩码 |
| 312 | PCI_MSI_RFU | 3 / 3 | p | 字节偏移 |
| 313 | PCI_MSI_ADDRESS_LO | 0x04 / 4 | p | 字节偏移 |
| 314 | PCI_MSI_ADDRESS_HI | 0x08 / 8 | p | 字节偏移 |
| 315 | PCI_MSI_DATA_32 | 0x08 / 8 | p | 字节偏移 |
| 316 | PCI_MSI_MASK_32 | 0x0c / 12 | p | 字节偏移 |
| 317 | PCI_MSI_PENDING_32 | 0x10 / 16 | p | 字节偏移 |
| 318 | PCI_MSI_DATA_64 | 0x0c / 12 | p | 字节偏移 |
| 319 | PCI_MSI_MASK_64 | 0x10 / 16 | p | 字节偏移 |
| 320 | PCI_MSI_PENDING_64 | 0x14 / 20 | p | 字节偏移 |
| 323 | PCI_MSIX_FLAGS | 2 / 2 | p | 字节偏移 |
| 324 | PCI_MSIX_FLAGS_QSIZE | 0x07FF / 2047 | p+2 | bits10:0 掩码 |
| 325 | PCI_MSIX_FLAGS_MASKALL | 0x4000 / 16384 | p+2 | bit14 掩码 |
| 326 | PCI_MSIX_FLAGS_ENABLE | 0x8000 / 32768 | p+2 | bit15 掩码 |
| 327 | PCI_MSIX_TABLE | 4 / 4 | p | 字节偏移 |
| 328 | PCI_MSIX_TABLE_BIR | 0x00000007 / 7 | t | bits2:0 掩码 |
| 329 | PCI_MSIX_TABLE_OFFSET | 0xfffffff8 / 4294967288 | t | bits31:3 掩码 |
| 330 | PCI_MSIX_PBA | 8 / 8 | p | 字节偏移 |
| 331 | PCI_MSIX_PBA_BIR | 0x00000007 / 7 | u | bits2:0 掩码 |
| 332 | PCI_MSIX_PBA_OFFSET | 0xfffffff8 / 4294967288 | u | bits31:3 掩码 |
| 333 | PCI_MSIX_FLAGS_BIRMASK | PCI_MSIX_PBA_BIR / 7 | u | bits2:0 掩码别名 |
| 334 | PCI_CAP_MSIX_SIZEOF | 12 / 12 | p | 字节数 |
| 337 | PCI_MSIX_ENTRY_SIZE | 16 / 16 | 表 BAR 内表起点 | 字节数 |
| 338 | PCI_MSIX_ENTRY_LOWER_ADDR | 0x0 / 0 | z | 字节偏移 |
| 339 | PCI_MSIX_ENTRY_UPPER_ADDR | 0x4 / 4 | z | 字节偏移 |
| 340 | PCI_MSIX_ENTRY_DATA | 0x8 / 8 | z | 字节偏移 |
| 341 | PCI_MSIX_ENTRY_VECTOR_CTRL | 0xc / 12 | z | 字节偏移 |
| 342 | PCI_MSIX_ENTRY_CTRL_MASKBIT | 0x00000001 / 1 | z+12 | bit0 掩码 |

旧 E 二十个正式窗均实核。Q20 在 P.L500–709 的 pci_dev 定义内，所引 P.L527–528 保留原字节。另从 C313 十六案重算两图全部 416 格的整数、守卫、消费、停止、输出和事件，各 208/79/129/79，原样本各 52/29/23/29。

**D00-243 CLOSED。** D243.L488–490 的作者候选 []。I243.L150/463/466 的当期唯一成员是 R243-01，本次已闭。242 的旧开放项按 D00-242 单列。

## 当前签序、技术首笔与 R244-01

A、B 的全文件先签且均无本期技术预号。A、B 署于 17:14:51.719284、17:14:55.097650，另次重开为 17:14:59.641005，93 门比较署于 17:19:05.453152。93 个初发技术根的 1,248 个直属字段分别为 816 字符串、81 映射、219 布尔、99 数组、33 整数。324 个原序判据均对照初发值和阻断。比较为 0 等价、13 相关、80 独立。相关的原号为 U182-02, U217-01, U222-01, U232-01, U234-01, U235-01, U236-01, U237-01, U238-01, U239-01, U240-01, U241-01, U243-01。

同一 PCI 功能和采样时点可与配置头、地址、根操作、扩展能力、链路、BAR、桥、PM、负载、插槽、预算、MSI/MSI-X 共享部分背景。旧门没有同时要求本批 F 端口角色、C 与 S 的同类位、R0 与 H 的各自原字及实际直接消费者。固定编译、ATA 设备、文件系统、CPU、时钟等其余各门仍依其本身原物和重开条件。故保留技术首笔 **MyOS2:244:U244-01**。首笔原序二十键与 D 原根一致，真实时点 17:19:14.366661，首笔 5af4a351fbc1，原生序号 287。

| 签件 | 取样开始（上海） | 取样结束（上海） | 署时（上海） | A/B 实格 |
| --- | --- | --- | --- | --- |
| FIRST | 17:19:13.844969 | 17:19:14.366647 | 17:19:14.366661 | 52/52 |
| D | 17:31:03.071550 | 17:31:03.594430 | 17:31:18.351572 | 52/52 |
| T | 17:31:22.128766 | 17:31:22.650015 | 17:31:28.168653 | 52/52 |
| E | 17:31:32.880807 | 17:31:33.417686 | 17:31:37.887928 | 52/52 |
| M | 17:31:41.997777 | 17:31:42.518297 | 17:31:47.692317 | 52/52 |

五签各有独立原始取样，总计 520 次。本席核到原生 234、279、287、464、488、498、508 与实际签件，逐格对照 A/B 的原行、定义行、方向、值、坐标、消费前缀、首停和事件。

**R244-01 OPEN，正式文档首退。** D244.L1047（含尾 5e38ef5bd1cd）的 /first_signature_and_sample/sample_references_literal 指向 D 本件 /new_technical_gap/graph_origins。打开 L1044 的目标，只含两图各自文件名、五数、签时、末行、汇总，逐格样本数为 0，紧凑值签 88ee4f36473b。同一 L1047 给的 sample_record_short12 为 45d589d09e1d。它实际匹配 FIRST244 的 /sample_reopen（L679–7974，含尾窗签 03145e383eac），其中 A、B 各 52 格，并有首笔采样的开始、结束。D244 对 FIRST244 的 source_ranges 登记全件及末行，未给出这个实际消费键。D244.L1048 起的 104 格属于 D 自己在 17:31 的重开。

本席于 2026-12-27T18:07:03.045177+08:00 原处首次具名留证，原首退值签 5fd17d8cb303。判闭取首笔原件、实际键和原物理窗，逐一对应两图四案的 104 格、两端时点、首签与 D 本身再取样。现有首笔与位值可实证，差错限于首笔样本的正式索引。

**D00-244 OPEN。** 原作者当期候选 []。独审当期集合 [R244-01]，闭合布尔为 false。

## 历史冻结与原签

70 份初发 D 覆盖 174–243。450 个早期字段、150 个后期头字段、113 个尾签字段按原处和原时代核对，保留未给字段和时间原精度。44 组旧图含 224 对 223 的两份修正，原样 5,622 格、1,574 个样本。每组回原 YAML 或 DOT 原箭头及属性，核逻辑边与物理边、方向、整格值签和事件，分别按原分案、分边、样本重数。224 补 B 的 L1_R223、L4_R223 维持原逻辑边。236–243 的 FIRST/D/T/E/M 共 40 份签后消费，分别 420/390/360/360/360/390/390/520，合计 3,190 次。

按原根回查 38 组旧退回、补证及集合记录。R232-01 的 27/27/16/30，R233-01 的 1518=1484+34 和 28 个补窗，R234-01 五签，R237-01 的 45 处/12 版本/42 列/35 欠精窗/9 欠版本与 16 引文，R237-02 的 C307 空 L320、实 L321 及 D236.L441–461，均保留原精度与后判。R239-01 的 88 门/299 项与首二十键、R239-02 的十九槽、R241-01 的 222 初发四键与六签、R241-02 的 78 个 DISTINCT 和其外 12 个 RELATED 均追到具名原笔。R231-01、R232-02、R236-01 与当期 D00 亦按原件判词登记。D00-232/233/234/236/237 CLOSED，235/238/240 EMPTY，239/241 各自经历 OPEN 后 CLOSED。

下列四数在每期的原冻结和独审各取一次，逐行重数当期六列处置。217 于实读末段前取 G00，原 AD217.L189。218 于实读后取，原 AD218.L214。

| 批 | 作者原冻 | 原审后 | 原审六列物理行 | 原签末行 / 短签 |
| --- | --- | --- | --- | --- |
| 216 | 89/6/66/161 | 94/3/66/163 | AD216.L311–473 | AD216.L477 / 8ba3fb029ff1 |
| 217 | 94/3/67/164 | 97/3/67/167 | AD217.L300–466 | AD217.L470 / a30828a307cc |
| 218 | 97/3/68/168 | 100/3/68/171 | AD218.L322–492 | AD218.L496 / eb031003a0d9 |
| 219 | 100/3/69/172 | 103/3/69/175 | AD219.L254–428 | AD219.L432 / 5b574924bdc6 |
| 220 | 103/3/70/176 | 106/3/70/179 | AD220.L371–549 | AD220.L557 / b16489ed874c |
| 221 | 106/3/71/180 | 109/2/71/182 | AD221.L373–554 | AD221.L562 / 47544d5e6d73 |
| 222 | 109/2/72/183 | 111/1/72/184 | AD222.L405–588 | AD222.L738 / 14905e338469 |
| 223 | 111/1/73/185 | 112/1/73/186 | AD223.L407–592 | AD223.L747 / 4f71a7882651 |
| 224 | 112/1/74/187 | 113/1/74/188 | AD224.L425–612 | AD224.L790 / a8f1f213ebec |
| 225 | 113/1/75/189 | 114/1/75/190 | AD225.L469–658 | AD225.L763 / 11fb54909172 |
| 226 | 114/1/76/191 | 115/2/76/193 | AD226.L455–647 | AD226.L772 / e41921add542 |
| 227 | 115/2/77/194 | 117/1/77/195 | AD227.L410–604 | AD227.L765 / 3b412a4eab3a |
| 228 | 117/1/78/196 | 118/3/78/199 | AD228.L467–665 | AD228.L868 / 19849ea51747 |
| 229 | 118/3/79/200 | 121/1/79/201 | I229.L489–689 | I229.L782 / f2a5b1209873 |
| 230 | 121/1/80/202 | 122/1/80/203 | I230.L378–580 | I230.L677 / 4d4e54965a32 |
| 231 | 122/1/81/204 | 123/1/81/205 | I231.L366–570 | I231.L799 / 834a12ce24c9 |
| 232 | 123/1/82/206 | 124/2/82/208 | I232.L500–707 | I232.L958 / 15873018067c |
| 233 | 124/2/83/209 | 126/1/83/210 | I233.L630–839 | I233.L896 / 98229210bda6 |
| 234 | 126/1/84/211 | 127/1/84/212 | I234.L518–729 | I234.L787 / c6b2a8f7bfc2 |
| 235 | 127/1/85/213 | 128/0/85/213 | I235.L469–681 | I235.L751 / a72b57bc9675 |
| 236 | 128/0/86/214 | 128/1/86/215 | I236.L499–713 | I236.L764 / fb54b3b359fb |
| 237 | 128/1/87/216 | 129/2/87/218 | I237.L545–762 | I237.L812 / 6489d207d4a3 |
| 238 | 129/2/88/219 | 131/0/88/219 | I238.L551–769 | I238.L823 / 6dc979ff04ef |
| 239 | 131/0/89/220 | 131/2/89/222 | I239.L532–753 | I239.L805 / 6c3bd7a94cd8 |
| 240 | 131/2/90/223 | 133/0/90/223 | I240.L553–775 | I240.L828 / 2e02777e5c66 |
| 241 | 133/0/91/224 | 133/2/91/226 | I241.L517–742 | I241.L826 / 25544a03d0f5 |
| 242 | 133/2/92/227 | 135/1/92/228 | I242.L381–608 | I242.L662 / 5314f607ffe3 |
| 243 | 135/1/93/229 | 135/2/93/230 | I243.L234–463 | I243.L526 / 0a3221cc08a6 |

## 完整六列逐笔原账

前 230 行按 I243.L234–463 的签署顺序保留上期六栏的原词、原定位和判断，各行列出 244 处置及其直达签窗。前 228 行另实核 I242.L381–608 与 AD242.L466–693，具备再前一期原签的项目继续核 I241/AD241。D244.L504–733 的每行均保留 old_six_columns。I243 末签 L526，AD243 外层末签 L611。最后两行分别登记本批技术首笔和本席文档首退。

| 限定 ID | 244 实际处置与 243 原处置 | 243 原判词 / 本期初发者 | 原定位及签行 | 原批出处及本期复核处 | 原签判断及本次判闭依据 |
| --- | --- | --- | --- | --- | --- |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-01 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L381 / AD242.L466；I243.L234 / AD243.L319 / 380c9290701a，I241.L517 / 2ea068d5fbfa | D243.L496；D244.L504 | 537bcf89cc40。I241.L517 / AD241.L603。D242.L447。I241 六列原签 2ea068d5fbfa |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-02 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L382 / AD242.L467；I243.L235 / AD243.L320 / 08142d5c64ed，I241.L518 / 4869ae3dfb8b | D243.L497；D244.L505 | a9a19a95e545。I241.L518 / AD241.L604。D242.L448。I241 六列原签 4869ae3dfb8b |
| CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173::R173-01 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L383 / AD242.L468；I243.L236 / AD243.L321 / af3863ae61d9，I241.L519 / 8a9044e3eed8 | D243.L498；D244.L506 | 14f779131ef4。I241.L519 / AD241.L605。D242.L449。I241 六列原签 8a9044e3eed8 |
| CORE-KERNEL-PACKED-BCD-174::R174-01 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L384 / AD242.L469；I243.L237 / AD243.L322 / c86548b5b3c3，I241.L520 / 1f54dac75827 | D243.L499；D244.L507 | 97d9cc05c626。I241.L520 / AD241.L606。D242.L450。I241 六列原签 1f54dac75827 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-01 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L385 / AD242.L470；I243.L238 / AD243.L323 / 34bd5b09b4a4，I241.L521 / fa7a71b05860 | D243.L500；D244.L508 | bf070293f6bf。I241.L521 / AD241.L607。D242.L451。I241 六列原签 fa7a71b05860 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-02 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L386 / AD242.L471；I243.L239 / AD243.L324 / 7ef3f9d48617，I241.L522 / 1eefa4417846 | D243.L501；D244.L509 | 42e12678b2b2。I241.L522 / AD241.L608。D242.L452。I241 六列原签 1eefa4417846 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-01 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L387 / AD242.L472；I243.L240 / AD243.L325 / b95e166d4d89，I241.L523 / 069d8b8dd097 | D243.L502；D244.L510 | 6db7b7a860e5。I241.L523 / AD241.L609。D242.L453。I241 六列原签 069d8b8dd097 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-02 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L388 / AD242.L473；I243.L241 / AD243.L326 / 6ed272dde425，I241.L524 / 1f0b1a62ee8f | D243.L503；D244.L511 | b9840cd553ea。I241.L524 / AD241.L610。D242.L454。I241 六列原签 1f0b1a62ee8f |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-01 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L389 / AD242.L474；I243.L242 / AD243.L327 / dea643cde362，I241.L525 / 4e6a3fa9410d | D243.L504；D244.L512 | 725f2538aac7。I241.L525 / AD241.L611。D242.L455。I241 六列原签 4e6a3fa9410d |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-02 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L390 / AD242.L475；I243.L243 / AD243.L328 / ac39af22ddb6，I241.L526 / 4ec7ef3440a9 | D243.L505；D244.L513 | f0de64ee1567。I241.L526 / AD241.L612。D242.L456。I241 六列原签 4ec7ef3440a9 |
| CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183::R183-01 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L391 / AD242.L476；I243.L244 / AD243.L329 / 67bbab45ae41，I241.L527 / 542fee9ec8ff | D243.L506；D244.L514 | 662b2f52d07a。I241.L527 / AD241.L613。D242.L457。I241 六列原签 542fee9ec8ff |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-01 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L392 / AD242.L477；I243.L245 / AD243.L330 / 6330d59a79e5，I241.L528 / 72eacb545f1c | D243.L507；D244.L515 | eec006c47645。I241.L528 / AD241.L614。D242.L458。I241 六列原签 72eacb545f1c |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-02 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L393 / AD242.L478；I243.L246 / AD243.L331 / 29c444156cee，I241.L529 / f2ed9c2095f0 | D243.L508；D244.L516 | 3ce3b06917d2。I241.L529 / AD241.L615。D242.L459。I241 六列原签 f2ed9c2095f0 |
| CORE-KERNEL-ERRNO-NAME-LOOKUP-185::R185-01 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L394 / AD242.L479；I243.L247 / AD243.L332 / cd78bf5caaf7，I241.L530 / 557bf8bf977b | D243.L509；D244.L517 | c827511178d7。I241.L530 / AD241.L616。D242.L460。I241 六列原签 557bf8bf977b |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-01 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L395 / AD242.L480；I243.L248 / AD243.L333 / 4a8b5116cdde，I241.L531 / 08d2ec86454d | D243.L510；D244.L518 | 5549216a7082。I241.L531 / AD241.L617。D242.L461。I241 六列原签 08d2ec86454d |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-02 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L396 / AD242.L481；I243.L249 / AD243.L334 / 41ba5f15c038，I241.L532 / 95a2c25bc26c | D243.L511；D244.L519 | fe870ef4a09d。I241.L532 / AD241.L618。D242.L462。I241 六列原签 95a2c25bc26c |
| CORE-KERNEL-FAT-ALIAS-CHECKSUM-187::R187-01 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L397 / AD242.L482；I243.L250 / AD243.L335 / 48d93a5f6f83，I241.L533 / 397b200d307a | D243.L512；D244.L520 | f521e7d0df3d。I241.L533 / AD241.L619。D242.L463。I241 六列原签 397b200d307a |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-01 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L398 / AD242.L483；I243.L251 / AD243.L336 / fcb890d467c2，I241.L534 / 45abd71a9cbe | D243.L513；D244.L521 | 2ba0d8d72845。I241.L534 / AD241.L620。D242.L464。I241 六列原签 45abd71a9cbe |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-02 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L399 / AD242.L484；I243.L252 / AD243.L337 / eb680c74ac3b，I241.L535 / 1731bfa12af7 | D243.L514；D244.L522 | 3be42936fbad。I241.L535 / AD241.L621。D242.L465。I241 六列原签 1731bfa12af7 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-03 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L400 / AD242.L485；I243.L253 / AD243.L338 / 55cd23c7c147，I241.L536 / ae4731ce45fc | D243.L515；D244.L523 | f2fa84dad7ee。I241.L536 / AD241.L622。D242.L466。I241 六列原签 ae4731ce45fc |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-01 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L401 / AD242.L486；I243.L254 / AD243.L339 / 6e742cff7b4b，I241.L537 / ed6ffe3947aa | D243.L516；D244.L524 | f5f1906ddc86。I241.L537 / AD241.L623。D242.L467。I241 六列原签 ed6ffe3947aa |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-02 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L402 / AD242.L487；I243.L255 / AD243.L340 / 52e056834c5e，I241.L538 / bb01cbdc3d60 | D243.L517；D244.L525 | a61109136430。I241.L538 / AD241.L624。D242.L468。I241 六列原签 bb01cbdc3d60 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-03 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L403 / AD242.L488；I243.L256 / AD243.L341 / 0bd5de4104db，I241.L539 / f3c1ba4e9eb6 | D243.L518；D244.L526 | 02ebd358a4e5。I241.L539 / AD241.L625。D242.L469。I241 六列原签 f3c1ba4e9eb6 |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-01 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L404 / AD242.L489；I243.L257 / AD243.L342 / d4dd841e3e84，I241.L540 / c236b4ec97b8 | D243.L519；D244.L527 | 2e9e2180ddaf。I241.L540 / AD241.L626。D242.L470。I241 六列原签 c236b4ec97b8 |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-02 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L405 / AD242.L490；I243.L258 / AD243.L343 / 4db36fab05cd，I241.L541 / a828555813c4 | D243.L520；D244.L528 | 8d7ec7682579。I241.L541 / AD241.L627。D242.L471。I241 六列原签 a828555813c4 |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-01 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L406 / AD242.L491；I243.L259 / AD243.L344 / ba8945b9706c，I241.L542 / 51e791c49e4a | D243.L521；D244.L529 | 19e2fc6e4cfb。I241.L542 / AD241.L628。D242.L472。I241 六列原签 51e791c49e4a |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-02 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L407 / AD242.L492；I243.L260 / AD243.L345 / 48b230eefcf6，I241.L543 / c921c8df4c7b | D243.L522；D244.L530 | a87f0bb266c1。I241.L543 / AD241.L629。D242.L473。I241 六列原签 c921c8df4c7b |
| CORE-KERNEL-ATA-FLUSH-CAPABILITY-193::R193-01 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L408 / AD242.L493；I243.L261 / AD243.L346 / 2986ad8185d9，I241.L544 / 72bc9f1fbf4b | D243.L523；D244.L531 | 0e864459330d。I241.L544 / AD241.L630。D242.L474。I241 六列原签 72bc9f1fbf4b |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-01 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L409 / AD242.L494；I243.L262 / AD243.L347 / 5fa235ebc3a7，I241.L545 / f7bb2600f354 | D243.L524；D244.L532 | 455bf1c7f518。I241.L545 / AD241.L631。D242.L475。I241 六列原签 f7bb2600f354 |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-02 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L410 / AD242.L495；I243.L263 / AD243.L348 / 5535f8776d86，I241.L546 / 9800f91f9f44 | D243.L525；D244.L533 | 6f225c7187ba。I241.L546 / AD241.L632。D242.L476。I241 六列原签 9800f91f9f44 |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-01 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L411 / AD242.L496；I243.L264 / AD243.L349 / 5f28bc0cae09，I241.L547 / f76bba80c4c8 | D243.L526；D244.L534 | d9a71482a453。I241.L547 / AD241.L633。D242.L477。I241 六列原签 f76bba80c4c8 |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-02 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L412 / AD242.L497；I243.L265 / AD243.L350 / 397d084540ab，I241.L548 / 0bcfbbdc240b | D243.L527；D244.L535 | cd697e991de8。I241.L548 / AD241.L634。D242.L478。I241 六列原签 0bcfbbdc240b |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-01 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L413 / AD242.L498；I243.L266 / AD243.L351 / 0695360622ca，I241.L549 / df409d3a4bc4 | D243.L528；D244.L536 | 5819a43e4a41。I241.L549 / AD241.L635。D242.L479。I241 六列原签 df409d3a4bc4 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-02 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L414 / AD242.L499；I243.L267 / AD243.L352 / 4301e2643af0，I241.L550 / 88fe51922239 | D243.L529；D244.L537 | 378bc4173ebd。I241.L550 / AD241.L636。D242.L480。I241 六列原签 88fe51922239 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-03 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L415 / AD242.L500；I243.L268 / AD243.L353 / 4a5c0660c276，I241.L551 / 49a297def039 | D243.L530；D244.L538 | d934c7d948e3。I241.L551 / AD241.L637。D242.L481。I241 六列原签 49a297def039 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-01 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L416 / AD242.L501；I243.L269 / AD243.L354 / e7a771b69a4d，I241.L552 / 83579859c656 | D243.L531；D244.L539 | a7667aae0ad3。I241.L552 / AD241.L638。D242.L482。I241 六列原签 83579859c656 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-02 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L417 / AD242.L502；I243.L270 / AD243.L355 / 21b49e2337d0，I241.L553 / 10f9ef94286a | D243.L532；D244.L540 | 79167e9e07c3。I241.L553 / AD241.L639。D242.L483。I241 六列原签 10f9ef94286a |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-03 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L418 / AD242.L503；I243.L271 / AD243.L356 / b3b91027fea7，I241.L554 / 3257be1e4e2f | D243.L533；D244.L541 | 068888cc2309。I241.L554 / AD241.L640。D242.L484。I241 六列原签 3257be1e4e2f |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-04 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L419 / AD242.L504；I243.L272 / AD243.L357 / 85e4fa4d568b，I241.L555 / 99d4aaf62389 | D243.L534；D244.L542 | 3366371716b8。I241.L555 / AD241.L641。D242.L485。I241 六列原签 99d4aaf62389 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-05 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L420 / AD242.L505；I243.L273 / AD243.L358 / bc3b3540698d，I241.L556 / 35c0c07ae34e | D243.L535；D244.L543 | 090235720e34。I241.L556 / AD241.L642。D242.L486。I241 六列原签 35c0c07ae34e |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-01 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L421 / AD242.L506；I243.L274 / AD243.L359 / 3725bad99ffc，I241.L557 / 76662a5a3bcd | D243.L536；D244.L544 | 32c7ef79c553。I241.L557 / AD241.L643。D242.L487。I241 六列原签 76662a5a3bcd |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-02 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L422 / AD242.L507；I243.L275 / AD243.L360 / 417d17433a38，I241.L558 / 6ccc6ed0185c | D243.L537；D244.L545 | b2847d4d9e18。I241.L558 / AD241.L644。D242.L488。I241 六列原签 6ccc6ed0185c |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-03 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L423 / AD242.L508；I243.L276 / AD243.L361 / ff9b5d3f1261，I241.L559 / df335143c118 | D243.L538；D244.L546 | d88493a8de1f。I241.L559 / AD241.L645。D242.L489。I241 六列原签 df335143c118 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-04 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L424 / AD242.L509；I243.L277 / AD243.L362 / acf7b74a64cf，I241.L560 / 7b40496615ae | D243.L539；D244.L547 | 51fdbba42fe6。I241.L560 / AD241.L646。D242.L490。I241 六列原签 7b40496615ae |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-01 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L425 / AD242.L510；I243.L278 / AD243.L363 / a1c929f2b885，I241.L561 / 567735d9662c | D243.L540；D244.L548 | 992e4d411e3b。I241.L561 / AD241.L647。D242.L491。I241 六列原签 567735d9662c |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-02 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L426 / AD242.L511；I243.L279 / AD243.L364 / 880f4581574a，I241.L562 / 52efafb90272 | D243.L541；D244.L549 | f63d75459324。I241.L562 / AD241.L648。D242.L492。I241 六列原签 52efafb90272 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-03 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L427 / AD242.L512；I243.L280 / AD243.L365 / d82ab9e4d169，I241.L563 / 7c9667e19b3d | D243.L542；D244.L550 | 3a87c6243872。I241.L563 / AD241.L649。D242.L493。I241 六列原签 7c9667e19b3d |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-04 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L428 / AD242.L513；I243.L281 / AD243.L366 / 1cf35136d16e，I241.L564 / 141edd9e3f95 | D243.L543；D244.L551 | ddfbe97245fb。I241.L564 / AD241.L650。D242.L494。I241 六列原签 141edd9e3f95 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-05 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L429 / AD242.L514；I243.L282 / AD243.L367 / 8c8f9caece59，I241.L565 / f47e7ca93cd1 | D243.L544；D244.L552 | 4e160ae1c231。I241.L565 / AD241.L651。D242.L495。I241 六列原签 f47e7ca93cd1 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-01 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L430 / AD242.L515；I243.L283 / AD243.L368 / a1c120528461，I241.L566 / 3b7ef8428a61 | D243.L545；D244.L553 | b446c50b091b。I241.L566 / AD241.L652。D242.L496。I241 六列原签 3b7ef8428a61 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-02 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L431 / AD242.L516；I243.L284 / AD243.L369 / 9faa4f10b751，I241.L567 / 7d0695287e01 | D243.L546；D244.L554 | 73dee3aa72c0。I241.L567 / AD241.L653。D242.L497。I241 六列原签 7d0695287e01 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-03 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L432 / AD242.L517；I243.L285 / AD243.L370 / 91d93c2cc79c，I241.L568 / 063d4b486190 | D243.L547；D244.L555 | b32e8380c02b。I241.L568 / AD241.L654。D242.L498。I241 六列原签 063d4b486190 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-04 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L433 / AD242.L518；I243.L286 / AD243.L371 / abaf3e570e74，I241.L569 / 09a7e3d53658 | D243.L548；D244.L556 | 3086c70a8694。I241.L569 / AD241.L655。D242.L499。I241 六列原签 09a7e3d53658 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-01 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L434 / AD242.L519；I243.L287 / AD243.L372 / 856cc056daf0，I241.L570 / 7ac155819b52 | D243.L549；D244.L557 | 9897ad2cf40e。I241.L570 / AD241.L656。D242.L500。I241 六列原签 7ac155819b52 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-02 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L435 / AD242.L520；I243.L288 / AD243.L373 / 61dc09bfbb0c，I241.L571 / 7bdfa806d8c0 | D243.L550；D244.L558 | 8441b961dc60。I241.L571 / AD241.L657。D242.L501。I241 六列原签 7bdfa806d8c0 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-03 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L436 / AD242.L521；I243.L289 / AD243.L374 / d8a6872ed40e，I241.L572 / e086b94c4b48 | D243.L551；D244.L559 | f0310b8e61a6。I241.L572 / AD241.L658。D242.L502。I241 六列原签 e086b94c4b48 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-04 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L437 / AD242.L522；I243.L290 / AD243.L375 / 045c764f3c63，I241.L573 / ac4aadc8c315 | D243.L552；D244.L560 | 7dec3cf83286。I241.L573 / AD241.L659。D242.L503。I241 六列原签 ac4aadc8c315 |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-05 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L438 / AD242.L523；I243.L291 / AD243.L376 / 61b7a070fa52，I241.L574 / 31676c33871f | D243.L553；D244.L561 | 9856499acf75。I241.L574 / AD241.L660。D242.L504。I241 六列原签 31676c33871f |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-01 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L439 / AD242.L524；I243.L292 / AD243.L377 / d96d02664452，I241.L575 / 5b5c2b1959df | D243.L554；D244.L562 | 1f033a766997。I241.L575 / AD241.L661。D242.L505。I241 六列原签 5b5c2b1959df |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-02 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L440 / AD242.L525；I243.L293 / AD243.L378 / 382d8ddbc3ac，I241.L576 / 2c5da4fb8e93 | D243.L555；D244.L563 | 8edbaa0273e7。I241.L576 / AD241.L662。D242.L506。I241 六列原签 2c5da4fb8e93 |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-03 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L441 / AD242.L526；I243.L294 / AD243.L379 / 166cdd1733e4，I241.L577 / 09a1d076ddc0 | D243.L556；D244.L564 | 906328d15bae。I241.L577 / AD241.L663。D242.L507。I241 六列原签 09a1d076ddc0 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-01 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L442 / AD242.L527；I243.L295 / AD243.L380 / 738f799a99cc，I241.L578 / 3ea8fc48cf03 | D243.L557；D244.L565 | 5ea0f9a28491。I241.L578 / AD241.L664。D242.L508。I241 六列原签 3ea8fc48cf03 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-02 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L443 / AD242.L528；I243.L296 / AD243.L381 / 371a48ff8cb1，I241.L579 / 5e6cc7a6ba8d | D243.L558；D244.L566 | 6071793bb4fe。I241.L579 / AD241.L665。D242.L509。I241 六列原签 5e6cc7a6ba8d |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-03 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L444 / AD242.L529；I243.L297 / AD243.L382 / 5a1addc449d5，I241.L580 / aa2bf8b02090 | D243.L559；D244.L567 | 72c3195b8e30。I241.L580 / AD241.L666。D242.L510。I241 六列原签 aa2bf8b02090 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-04 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L445 / AD242.L530；I243.L298 / AD243.L383 / e6ff89ff57e3，I241.L581 / 8078f66551b3 | D243.L560；D244.L568 | bb23e779323c。I241.L581 / AD241.L667。D242.L511。I241 六列原签 8078f66551b3 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-05 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L446 / AD242.L531；I243.L299 / AD243.L384 / 4b9e90343c09，I241.L582 / 53840dbdc6fd | D243.L561；D244.L569 | ebd0f0783d31。I241.L582 / AD241.L668。D242.L512。I241 六列原签 53840dbdc6fd |
| CORE-KERNEL-CPU-CAPABILITY-WORDS-204::R204-01 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L447 / AD242.L532；I243.L300 / AD243.L385 / fb3c0dc1277b，I241.L583 / ca7322fe204c | D243.L562；D244.L570 | 5121dd8df495。I241.L583 / AD241.L669。D242.L513。I241 六列原签 ca7322fe204c |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-01 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L448 / AD242.L533；I243.L301 / AD243.L386 / f61ce5d1ae14，I241.L584 / cb4d5b72e436 | D243.L563；D244.L571 | 757f76b4252e。I241.L584 / AD241.L670。D242.L514。I241 六列原签 cb4d5b72e436 |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-02 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L449 / AD242.L534；I243.L302 / AD243.L387 / de4142d4bca6，I241.L585 / 6b4f9d43568c | D243.L564；D244.L572 | 8f572df086cc。I241.L585 / AD241.L671。D242.L515。I241 六列原签 6b4f9d43568c |
| CORE-KERNEL-PACKED-BCD-174::U174-01 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L450 / AD242.L535；I243.L303 / AD243.L388 / 76d79e7a0ed3，I241.L586 / 863e944d53b3 | D243.L565；D244.L573 | 84b0e9e69698。I241.L586 / AD241.L672。D242.L516。I241 六列原签 863e944d53b3。OD174.L51–67。独立，packed BCD 活动头、常量探针、诊断与链接。BCD 编译产物不能给出同功能实际传统能力号或控制字。 |
| CORE-KERNEL-PACKED-BCD-174::U174-02 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L451 / AD242.L536；I243.L304 / AD243.L389 / 8bcfac820058，I241.L587 / 064544478e74 | D243.L566；D244.L574 | e01426b49c86。I241.L587 / AD241.L673。D242.L517。I241 六列原签 064544478e74。OD174.L68–82。独立，RTC 同时点的 BCD 字节和模式。日历字段没有 MSI 控制码或 MSI-X 两个描述字，RTC 模式也不选择其中一支。 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L452 / AD242.L537；I243.L305 / AD243.L390 / cf8da411ff40，I241.L588 / c5f4a9fa49a2 | D243.L567；D244.L575 | 58f7d1905e83。I241.L588 / AD241.L674。D242.L518。I241 六列原签 c5f4a9fa49a2。OD175.L527–546。独立，十个正常正秒的日期换算编译选体。正秒转换的活动声明和目标代码没有传统能力起点与地址槽原值。 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L453 / AD242.L538；I243.L306 / AD243.L391 / 25b007a61b4c，I241.L589 / 27e63c0d16eb | D243.L568；D244.L576 | fb3076da983d。I241.L589 / AD241.L675。D242.L519。I241 六列原签 27e63c0d16eb。OD175.L547–562。独立，负秒、年代映射、时区与日历设备值。外部日历状态不能读出同一 PCI 功能上的表 BIR 和 PBA BIR。 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L454 / AD242.L539；I243.L307 / AD243.L392 / b13e9805513d，I241.L590 / 768f07425598 | D243.L569；D244.L577 | 7b1e281651e7。I241.L590 / AD241.L676。D242.L520。I241 六列原签 768f07425598。OD176.L474–493。独立，宽乘积定义选路和联合体 ABI。宽乘积联合体的 ABI 不提供配置空间控制字或 MSI-X 表项原字。 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L455 / AD242.L540；I243.L308 / AD243.L393 / b908c079b313，I241.L591 / 355d351190dc | D243.L570；D244.L578 | 2fbb8b93e570。I241.L591 / AD241.L677。D242.L521。I241 六列原签 355d351190dc。OD176.L494–508。独立，宽乘积位移、s64 幅值与除数域。移位/缩放的题外结果无法见证 V09 的真实 BAR 配属或表项消费者。 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-01 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L456 / AD242.L541；I243.L309 / AD243.L394 / f7f40433eab7，I241.L592 / 3dc83d808a42 | D243.L571；D244.L579 | 1a934aea6692。I241.L592 / AD241.L678。D242.L522。I241 六列原签 3dc83d808a42。OD177.L841–875。独立，活动整数取整宏、实际编译与机器指令。取整指令不观察 MSI-X PBA 描述字，即使都有整除。 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-02 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L457 / AD242.L542；I243.L310 / AD243.L395 / 90d2b2337219，I241.L593 / ea1677884e8e | D243.L572；D244.L580 | e5b198e82012。I241.L593 / AD241.L679。D242.L523。I241 六列原签 ea1677884e8e。OD177.L876–898。独立，负数、零步长、宽商及副作用实参。倍数和除数边界无法决定 PCI 描述字是否存在或索引是否为实际采用值。 |
| MyOS2:178:U178-01 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L458 / AD242.L543；I243.L311 / AD243.L396 / 4a7920eda2b4，I241.L594 / 877db32fe475 | D243.L573；D244.L581 | 32280a78f49d。I241.L594 / AD241.L680。D242.L524。I241 六列原签 877db32fe475。OD178.L472–506。独立，旋转头、typedef、宏以及活动翻译单元。旋转宏的机器代码不能定位某功能传统 05/11 能力和控制槽。 |
| MyOS2:178:U178-02 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L459 / AD242.L544；I243.L312 / AD243.L397 / 8eea3789a497，I241.L595 / 037fb22fe383 | D243.L574；D244.L582 | 597782d9e5eb。I241.L595 / AD241.L681。D242.L525。I241 六列原签 037fb22fe383。OD178.L507–540。独立，超范围 unsigned 到 signed 转换的语言约定。V09 的 BAR 相对和以非负整数保存，不是旧门的同宽有符号转换，更不能从后者取实际 BAR 字节。 |
| MyOS2:178:U178-03 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L460 / AD242.L545；I243.L313 / AD243.L398 / c2d1314fa818，I241.L596 / 28701dbfaca0 | D243.L575；D244.L583 | 200936125180。I241.L596 / AD241.L682。D242.L526。I241 六列原签 28701dbfaca0。OD178.L541–569。独立，负有符号右移及符号位填充。负值补位与 MSI 控制字的无符号掩码分离，旧移位产物无法验证所观察的控制字。 |
| MyOS2:178:U178-04 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L461 / AD242.L546；I243.L314 / AD243.L399 / 3e8a3772d372，I241.L597 / 013521cf7602 | D243.L576；D244.L584 | 8e3970b11da8。I241.L597 / AD241.L683。D242.L527。I241 六列原签 013521cf7602。OD178.L570–602。独立，旋转索引和值的调用、副作用及头件。宏索引的活动调用不含 MSI-X 选项和该功能的向量控制消费者。 |
| MyOS2:179:U179-01 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L462 / AD242.L547；I243.L315 / AD243.L400 / 5b5a06345061，I241.L598 / 2073ae5b2c40 | D243.L577；D244.L585 | 7feb83f2fb80。I241.L598 / AD241.L684。D242.L528。I241 六列原签 2073ae5b2c40。OD179.L733–773。独立，GUID 活动头、有效对齐、填充及端序。GUID 内存对象的 ABI 不能推出 PCI 功能的两个独立描述字或 BAR 归属。 |
| MyOS2:179:U179-02 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L463 / AD242.L548；I243.L316 / AD243.L401 / 568bcd34fce4，I241.L599 / a52fca7e97cb | D243.L578；D244.L586 | c628ced88046。I241.L599 / AD241.L685。D242.L529。I241 六列原签 a52fca7e97cb。OD179.L774–814。独立，GUID 高低段调用、分区和固件来源。磁盘/固件 GUID 字节不能提供同一功能配置读或同索引表项。 |
| MyOS2:180:U180-01 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L464 / AD242.L549；I243.L317 / AD243.L402 / 8133facae89e，I241.L600 / 6d6bb5b2d8cf | D243.L579；D244.L587 | 64e1895a5007。I241.L600 / AD241.L686。D242.L530。I241 六列原签 6d6bb5b2d8cf。OD180.L507–545。独立，ELF 头选择、真实 ABI 和对象表示。ELF 头布局和 PCI 传统控制布局属于不同对象，旧加载器的构建不能提供实际功能控制槽。 |
| MyOS2:180:U180-02 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L465 / AD242.L550；I243.L318 / AD243.L403 / ccef6d74a17d，I241.L601 / 1a98dc2fd057 | D243.L580；D244.L588 | 8590769afd1b。I241.L601 / AD241.L687。D242.L531。I241 六列原签 1a98dc2fd057。OD180.L546–568。独立，ELF 符号字节、实际装载和重定位。符号表与重定位项不携带 MSI-X 表、PBA 和向量控制原字。 |
| MyOS2:181:U181-01 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L466 / AD242.L551；I243.L319 / AD243.L404 / 002764d7601d，I241.L602 / 242201ac51a0 | D243.L581；D244.L589 | 103f20dc228a。I241.L602 / AD241.L688。D242.L532。I241 六列原签 242201ac51a0。OD181.L799–853。独立，内核/UAPI dev_t 活动头与用户空间采用。设备号的主次拆分不等同于 PCI 功能或两个 BIR，也不能给能力起点。 |
| MyOS2:181:U181-02 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L467 / AD242.L552；I243.L320 / AD243.L405 / 69186284f955，I241.L603 / 700317867ee1 | D243.L582；D244.L590 | b0394e3854f5。I241.L603 / AD241.L689。D242.L533。I241 六列原签 700317867ee1。OD181.L854–904。独立，磁盘登记及节点号、分区扫描和回调。磁盘节点/登记结果没有 PCI 控制字或 MSI-X 表项的原值和源事务。 |
| MyOS2:182:U182-01 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L468 / AD242.L553；I243.L321 / AD243.L406 / 6fdb32b2b365，I241.L604 / 8d2661a520d3 | D243.L583；D244.L591 | 33d4e8c37051。I241.L604 / AD241.L690。D242.L534。I241 六列原签 8d2661a520d3。OD182.L777–793。独立，PCI 类分派的活动头、类型、诊断和产物。类分派编译见证没有实际 BDF 和配置数据，更无法绑定 05/11 及其专属字段。 |
| MyOS2:182:U182-02 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L469 / AD242.L554；I243.L322 / AD243.L407 / 2ad10168a286，I241.L605 / d1ee34e01eff | D243.L584；D244.L592 | 314a17d737e5。I241.L605 / AD241.L691。D242.L535。I241 六列原签 d1ee34e01eff。OD182.L794–809。相关，PCI 同设备 BDF、VH/Hword/S 和表状态。设备识别/头型/类分派的三个读数及注册和实际中断字段是不同入口，要另见 05/11 起点、控制、支路原字与直接消费。 |
| MyOS2:183:U183-01 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L470 / AD242.L555；I243.L323 / AD243.L408 / 6a97e40994fd，I241.L606 / d37f0a4109bb | D243.L585；D244.L593 | 796e3ceff973。I241.L606 / AD241.L692。D242.L536。I241 六列原签 d37f0a4109bb。OD183.L736–754。独立，键码表与执行字符集的活动选择。键码表和 ASCII 约定不能提供同 PCI 功能传统能力读取。 |
| MyOS2:183:U183-02 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L471 / AD242.L556；I243.L324 / AD243.L409 / 3e54dac3539c，I241.L607 / fbdff11d4076 | D243.L586；D244.L594 | 33f86fc1c39f。I241.L607 / AD241.L693。D242.L537。I241 六列原签 fbdff11d4076。OD183.L755–770。独立，键盘底层注册、IRQ 和 copy_to_user 耗时与结果。键盘 IRQ 取码/用户复制不证明中断采用 MSI 或 MSI-X，更无表与位数组各自地址。 |
| MyOS2:184:U184-01 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L472 / AD242.L557；I243.L325 / AD243.L410 / d526fa9109b5，I241.L608 / 0e410e1e269a | D243.L587；D244.L595 | 0d866daa6c7d。I241.L608 / AD241.L694。D242.L538。I241 六列原签 0e410e1e269a。OD184.L1088–1098。独立，TTY 位置输出的编译、字符集和真实对象。字符位置类型不解释配置空间宽址数据槽或 BAR 内表项。 |
| MyOS2:184:U184-02 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L473 / AD242.L558；I243.L326 / AD243.L411 / 8fd41b998fd9，I241.L609 / 59e6d16380f8 | D243.L588；D244.L596 | d631d58e80c9。I241.L609 / AD241.L695。D242.L539。I241 六列原签 59e6d16380f8。OD184.L1099–1109。独立，TTY IRQ 投递、线程调度和端到端输出字节。TTY 输出轨迹没有功能级使能、全屏蔽、向量位的对应。 |
| MyOS2:184:U184-03 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L474 / AD242.L559；I243.L327 / AD243.L412 / 2614e6a1428e，I241.L610 / c288e45b423c | D243.L589；D244.L597 | acdd5275e16b。I241.L610 / AD241.L696。D242.L540。I241 六列原签 c288e45b423c。OD184.L1110–1120。独立，帧缓冲真实地址、容量、pitch 与图像。帧缓冲对象及 stride 记录没有 PCI 表/PBA 各自描述原字的证据。 |
| MyOS2:185:U185-01 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L475 / AD242.L560；I243.L328 / AD243.L413 / 636ce8ef990f，I241.L611 / 7d6c7eeb61b1 | D243.L590；D244.L598 | 4324a6b16264。I241.L611 / AD241.L697。D242.L541。I241 六列原签 7d6c7eeb61b1。OD185.L1869–1892。独立，errno 平台宏、诊断及实际链接符号。错误表选路不能证明传统 MSI 能力位置和布局开关。 |
| MyOS2:185:U185-02 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L476 / AD242.L561；I243.L329 / AD243.L414 / 4915858a5089，I241.L612 / a65e36ff4686 | D243.L591；D244.L599 | 9e48856d50c5。I241.L612 / AD241.L698。D242.L542。I241 六列原签 a65e36ff4686。OD185.L1893–1908。独立，err_ptr 调用、格式缓冲和日志观察。错误日志返回不携带 MSI-X 功能/向量两个屏蔽位的来源。 |
| MyOS2:186:U186-01 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L477 / AD242.L562；I243.L330 / AD243.L415 / 9dfeb49fb11e，I241.L613 / 50124f8bffee | D243.L592；D244.L600 | 8bb8676fbddb。I241.L613 / AD241.L699。D242.L543。I241 六列原签 50124f8bffee。OD186.L3733–3748。独立，位图补集的活动宏、类型与编译对象。内存位图补集无 BAR/PBA 描述字和索引归属。 |
| MyOS2:186:U186-02 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L478 / AD242.L563；I243.L331 / AD243.L416 / 92a89040f7bf，I241.L614 / 39eb4d0e228c | D243.L593；D244.L601 | 8007ec0fdbd4。I241.L614 / AD241.L700。D242.L544。I241 六列原签 39eb4d0e228c。OD186.L3749–3764。独立，位图常量传播、内联路线与同址实参。补集实参副作用不能说明同功能 PBA 相对字节和位号被读。 |
| MyOS2:186:U186-03 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L479 / AD242.L564；I243.L332 / AD243.L417 / f2bb1c8efef4，I241.L615 / 73531f1c6895 | D243.L594；D244.L602 | 8a50a7f53279。I241.L615 / AD241.L701。D242.L545。I241 六列原签 73531f1c6895。OD186.L3765–3781。独立，位图清零与活动 DEBUG、位操作实态。软件集合位 0 写入与 PBA 题给定位不同，旧门也无向量控制字 v。 |
| MyOS2:187:U187-01 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L480 / AD242.L565；I243.L333 / AD243.L418 / 3f652eec9e07，I241.L616 / aa3315bc37e8 | D243.L595；D244.L603 | 228ef9487b0e。I241.L616 / AD241.L702。D242.L546。I241 六列原签 aa3315bc37e8。OD187.L908–923。独立，短别名校验所选头、宏和链接产物。FAT 校验字节函数不使用传统 PCI 能力偏移和 MSI 队列原码。 |
| MyOS2:187:U187-02 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L481 / AD242.L566；I243.L334 / AD243.L419 / 96e0db8f5a62，I241.L617 / 7376d3ea0184 | D243.L596；D244.L604 | 4334956d9864。I241.L617 / AD241.L703。D242.L547。I241 六列原签 7376d3ea0184。OD187.L924–939。独立，目录项短别名槽的调用、盘面字节及长度。FAT 短名槽证据不定位配置字及表所在 BAR。 |
| MyOS2:188:U188-01 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L482 / AD242.L567；I243.L335 / AD243.L420 / a11f044ad206，I241.L618 / fd154439f3d6 | D243.L597；D244.L605 | 7965b7f0d649。I241.L618 / AD241.L704。D242.L548。I241 六列原签 fd154439f3d6。OD188.L930–940。独立，ATA 容量类型的有效编译及整数 ABI。容量选体没有 PCI MSI/MSI-X 字段读取原证。 |
| MyOS2:188:U188-02 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L483 / AD242.L568；I243.L336 / AD243.L421 / 74a1f5fda5b3，I241.L619 / 86e28bb3be85 | D243.L598；D244.L606 | 01b3a86aef85。I241.L619 / AD241.L705。D242.L549。I241 六列原签 86e28bb3be85。OD188.L941–951。独立，ATA IDENTIFY 容量和 n_sectors 三时点。扇区数的旧值/清零/回填不读取 MSI-X 表项或 PBA 描述字。 |
| MyOS2:189:U189-01 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L484 / AD242.L569；I243.L337 / AD243.L422 / 60061c5175c8，I241.L620 / f507a30d596f | D243.L599；D244.L607 | 107f02dad71c。I241.L620 / AD241.L706。D242.L550。I241 六列原签 f507a30d596f。OD189.L2126–2160。独立，ATA 命名实现的编译和链接。设备名称翻译单元与传统中断能力的选择字无同次证据。 |
| MyOS2:189:U189-02 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L485 / AD242.L570；I243.L338 / AD243.L423 / 25c4cee6a8a0，I241.L621 / b2bef2a35132 | D243.L600；D244.L608 | cf2733fa9409。I241.L621 / AD241.L707。D242.L551。I241 六列原签 b2bef2a35132。OD189.L2161–2189。独立，ATA 探测 j、源名及用户可见复制结果。从名字和 j 无法还原控制字 c、BAR 编号及直接消费。 |
| MyOS2:190:U190-01 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L486 / AD242.L571；I243.L339 / AD243.L424 / b3313c816a37，I241.L622 / 26655e0b2ccb | D243.L601；D244.L609 | 395dd9e2cc9e。I241.L622 / AD241.L708。D242.L552。I241 六列原签 26655e0b2ccb。OD190.L913–928。独立，ATA 扇区几何的活动定义和链接映射。几何算式的产物不读 PCI 控制槽和表/PBA 原字。 |
| MyOS2:190:U190-02 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L487 / AD242.L572；I243.L340 / AD243.L425 / cb7a7bdae462，I241.L623 / bf41b3d03733 | D243.L602；D244.L610 | 7be9c59d59bb。I241.L623 / AD241.L709。D242.L553。I241 六列原签 bf41b3d03733。OD190.L929–943。独立，ATA 几何调用实际 qc、IDENTIFY、宏与长度。命令长度与扇区标识字没有 MSI 布局标志或描述字。 |
| MyOS2:191:U191-01 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L488 / AD242.L573；I243.L341 / AD243.L426 / ab9f912c69c8，I241.L624 / 5fce6b0fdb87 | D243.L603；D244.L611 | 2667ca056589。I241.L624 / AD241.L710。D242.L554。I241 六列原签 5fce6b0fdb87。OD191.L1920–1936。独立，ATA 多扇区候选标志的实际装入定义。多扇区构建信息无法确认 05/11、起点或地址/数据槽存在。 |
| MyOS2:191:U191-02 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L489 / AD242.L574；I243.L342 / AD243.L427 / 49529ab12703，I241.L625 / cab5a03219ce | D243.L604；D244.L612 | 1149eaaae669。I241.L625 / AD241.L711。D242.L555。I241 六列原签 cab5a03219ce。OD191.L1937–1951。独立，ATA W47/W59 和同次多扇区计数消费。W47/W59 的传输消费没有 MSI-X BIR 或同一索引的控制字。 |
| MyOS2:192:U192-01 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L490 / AD242.L575；I243.L343 / AD243.L428 / 09118bc68577，I241.L626 / 59275813f78f | D243.L605；D244.L613 | ffa288dfc5dd。I241.L626 / AD241.L712。D242.L556。I241 六列原签 59275813f78f。OD192.L3353–3399。独立，ATA taskfile 活动符号、宏和装入对象。任务文件代码选路无 MSI/MSI-X 控制字及真实使用字段。 |
| MyOS2:192:U192-02 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L491 / AD242.L576；I243.L344 / AD243.L429 / 9fadc4834d35，I241.L627 / 9551edc0f9a4 | D243.L606；D244.L614 | 66f3bcdb470f。I241.L627 / AD241.L713。D242.L557。I241 六列原签 9551edc0f9a4。OD192.L3400–3434。独立，同一 ATA 命令的 HOB 高段和时序。ATA 高位读取条件不同于 MSI c[7]，不能推出 p+8 当次作为地址高槽。 |
| MyOS2:193:U193-01 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L492 / AD242.L577；I243.L345 / AD243.L430 / 5b23421108d3，I241.L628 / 60db254194b7 | D243.L607；D244.L615 | 6ee5d6f48f6e。I241.L628 / AD241.L714。D242.L558。I241 六列原签 60db254194b7。OD193.L266。独立，ATA IDENTIFY 和 flush 前后 flags。缓存刷新支持条件不是 MSI 能力号、屏蔽槽宽度或 MSI-X 表 BIR。 |
| MyOS2:194:U194-01 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L493 / AD242.L578；I243.L346 / AD243.L431 / 4c8f39d6651e，I241.L629 / 1e8f7067343c | D243.L608；D244.L616 | 0d391255008f。I241.L629 / AD241.L715。D242.L559。I241 六列原签 1e8f7067343c。OD194.L315。独立，ATA qc->tf.protocol 与被调入口。ATA 命令发起的被调者不能给 PCI 控制字、表/位数组位置。 |
| MyOS2:195:U195-01 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L494 / AD242.L579；I243.L347 / AD243.L432 / fb3c7718b4ee，I241.L630 / 9594efc239a3 | D243.L609；D244.L617 | ec581c0af6b6。I241.L630 / AD241.L716。D242.L560。I241 六列原签 9594efc239a3。OD195.L233。独立，ATA W86/W119/W120 三字与函数实返。三枚 ATA 诊断字不提供 PCI MSI 配置槽或 MSI-X 描述字。 |
| MyOS2:196:U196-01 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L495 / AD242.L580；I243.L348 / AD243.L433 / 4683ac54b59e，I241.L631 / d4d780d021c6 | D243.L610；D244.L618 | cd49ccf72ce9。I241.L631 / AD241.L717。D242.L561。I241 六列原签 d4d780d021c6。OD196.L175。独立，SATA W76/W78 和活动入口的实际返回。SATA 传输特性和启用态与 MSI/MSI-X 使能不是同一字或消费者。 |
| MyOS2:197:U197-01 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L496 / AD242.L581；I243.L349 / AD243.L434 / 0f6dd5f58179，I241.L632 / 8b24982bef09 | D243.L611；D244.L619 | d169dfaee5f9。I241.L632 / AD241.L718。D242.L562。I241 六列原签 8b24982bef09。OD197.L252。独立，ATA W206 与消费返回的装入对象。W206 值不观察 PCI 05/11 或表项的向量屏蔽位。 |
| MyOS2:198:U198-01 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L497 / AD242.L582；I243.L350 / AD243.L435 / 8c7f06851d6e，I241.L633 / 316ae5391459 | D243.L612；D244.L620 | 53e4c8f32fa1。I241.L633 / AD241.L719。D242.L563。I241 六列原签 316ae5391459。OD198.L418。独立，ATA 状态 u8 和三定义实际入口/返回。ATA 返回路径没读 PCI 控制或 BAR；数值状态相等不替代本题字段归属。 |
| MyOS2:199:U199-01 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L498 / AD242.L583；I243.L351 / AD243.L436 / d4a4361000b3，I241.L634 / 50cbd0e454f4 | D243.L613；D244.L621 | c82c85c741cd。I241.L634 / AD241.L720。D242.L564。I241 六列原签 50cbd0e454f4。OD199.L170。独立，ATA 四字、缓存状态与同次函数消费。缓存设置不包含 PCI MSI-X 索引和两种屏蔽位的来源。 |
| MyOS2:200:U200-01 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L499 / AD242.L584；I243.L352 / AD243.L437 / 25b3fde7aedb，I241.L635 / 6c40a0437cc1 | D243.L614；D244.L622 | cd75d39c6498。I241.L635 / AD241.L721。D242.L565。I241 六列原签 6c40a0437cc1。OD200.L166。独立，大小写映射、活动分类表和调用原字节。字节大小写转换结果无法定位 PCI 描述字和选定表项。 |
| MyOS2:201:U201-01 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L500 / AD242.L585；I243.L353 / AD243.L438 / b7fb7c43e3ea，I241.L636 / f37a40045b61 | D243.L615；D244.L623 | 0194f43c1d05。I241.L636 / AD241.L722。D242.L566。I241 六列原签 f37a40045b61。OD201.L174。独立，页阶、零输入和实际装入的内联/分支。页粒度及阶不证明 PCI BAR 编号、MSI 地址槽或向量控制原字。 |
| MyOS2:202:U202-01 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L501 / AD242.L586；I243.L354 / AD243.L439 / 98030a81b388，I241.L637 / f7d5c0cd7a8b | D243.L616；D244.L624 | 7409a31f9c90。I241.L637 / AD241.L723。D242.L567。I241 六列原签 f7d5c0cd7a8b。OD202.L148。独立，CPU 查询叶、四寄存器原字及结构初末态。CPU 输出槽并非 PCI 配置空间，旧证缺 05/11 和两个独立描述字。 |
| MyOS2:203:U203-01 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L502 / AD242.L587；I243.L355 / AD243.L440 / 3940c376625b，I241.L638 / e35f835f92a0 | D243.L617；D244.L625 | 2cb32b49ab10。I241.L638 / AD241.L724。D242.L568。I241 六列原签 e35f835f92a0。OD203.L152。独立，CPU 叶 08 四槽、页数容量写入和回调。页数/位宽字符串与缓存线字段无法证明同功能表项及位数组坐标。 |
| MyOS2:204:U204-01 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L503 / AD242.L588；I243.L356 / AD243.L441 / e6a77897023c，I241.L639 / 84c10a67fa02 | D243.L618；D244.L626 | c9923b05d1c0。I241.L639 / AD241.L725。D242.L569。I241 六列原签 84c10a67fa02。OD204.L158。独立，CPU 两次叶/子叶、掩码和同结构前后态。CPU 特性掩码不能代替 c[14] 与 v[0] 两个分别来源的实际字。 |
| MyOS2:205:U205-01 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L504 / AD242.L589；I243.L357 / AD243.L442 / be84a07d8379，I241.L640 / 7063d11b614f | D243.L619；D244.L627 | ed7c89e8bbbe。I241.L640 / AD241.L726。D242.L570。I241 六列原签 7063d11b614f。OD205.L167。独立，dentry/inode 的操作指针、模式和有序读者。文件类型操作和观察位不涉及 PCI 配置槽、表及 PBA。 |
| MyOS2:206:U206-01 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L505 / AD242.L590；I243.L358 / AD243.L443 / 9ac76a42dc95，I241.L641 / e24ae0c06269 | D243.L620；D244.L628 | e8307cfaa7cb。I241.L641 / AD241.L727。D242.L571。I241 六列原签 e24ae0c06269。OD206.L683。独立，文件系统类型表、名字、链槽和登记时点。文件系统名称和注册的读者不观察 PCI MSI 使能或 MSI-X 表位置。 |
| MyOS2:207:U207-01 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L506 / AD242.L591；I243.L359 / AD243.L444 / 7e6c51d6f2ec，I241.L642 / 4174f3985e00 | D243.L621；D244.L629 | 3e1e92cc46fe。I241.L642 / AD241.L728。D242.L572。I241 六列原签 4174f3985e00。OD207.L1209–1328。独立，statfs 回调与同一超块及输出字段。statfs 输出和 shmem 配额不是配置或 BAR 空间，也没有中断索引。 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-01 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L507 / AD242.L592；I243.L360 / AD243.L445 / 0ad0d952f66f，I241.L643 / 9a87f8246d95 | D243.L622；D244.L630 | 16f4e44bf927。I241.L643 / AD241.L729。D242.L573。I241 六列原签 9a87f8246d95 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-02 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L508 / AD242.L593；I243.L361 / AD243.L446 / 84b7007685f5，I241.L644 / d538375dc798 | D243.L623；D244.L631 | 7bde8a1397da。I241.L644 / AD241.L730。D242.L574。I241 六列原签 d538375dc798 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-03 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L509 / AD242.L594；I243.L362 / AD243.L447 / 04e80def6387，I241.L645 / 9fbfa086a45a | D243.L624；D244.L632 | 4ff309c80c94。I241.L645 / AD241.L731。D242.L575。I241 六列原签 9fbfa086a45a |
| MyOS2:208:U208-01 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L510 / AD242.L595；I243.L363 / AD243.L448 / d3e95a6cc277，I241.L646 / ce61168dce29 | D243.L625；D244.L633 | aeb90e2eb26e。I241.L646 / AD241.L732。D242.L576。I241 六列原签 ce61168dce29。OD208.L5841。独立，tmpfs 创建、父子 inode 和私有字段配额。新 inode 的设备值不是 PCI 功能配置字，无法确定 05/11 动作。 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-01 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L511 / AD242.L596；I243.L364 / AD243.L449 / 3509ee77699f，I241.L647 / 071a8ed9717a | D243.L626；D244.L634 | e71f292e2a8a。I241.L647 / AD241.L733。D242.L577。I241 六列原签 071a8ed9717a |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-02 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L512 / AD242.L597；I243.L365 / AD243.L450 / 2b0eb3fee58c，I241.L648 / 094318149d0f | D243.L627；D244.L635 | 7e024073fff7。I241.L648 / AD241.L734。D242.L578。I241 六列原签 094318149d0f |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-03 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L513 / AD242.L598；I243.L366 / AD243.L451 / b4289cc87e6b，I241.L649 / 5814adc211b8 | D243.L628；D244.L636 | 9ddcd8abd93a。I241.L649 / AD241.L735。D242.L579。I241 六列原签 5814adc211b8 |
| MyOS2:209:U209-01 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L514 / AD242.L599；I243.L367 / AD243.L452 / 69e3fe5eef6c，I241.L650 / 76f1223e4e77 | D243.L629；D244.L637 | da027d2d09d3。I241.L650 / AD241.L736。D242.L580。I241 六列原签 76f1223e4e77。OD209.L1210。独立，两份 file、游标、ctx 和回调六参及返回。目录游标位置不对应 MSI-X 同索引表项与 PBA 字节内位。 |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-01 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L515 / AD242.L600；I243.L368 / AD243.L453 / a58d4232aad5，I241.L651 / adfbcf74b0b9 | D243.L630；D244.L638 | e26a13d44a06。I241.L651 / AD241.L737。D242.L581。I241 六列原签 adfbcf74b0b9 |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-02 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L516 / AD242.L601；I243.L369 / AD243.L454 / 2cf8df924951，I241.L652 / c02668ea3db8 | D243.L631；D244.L639 | 858bcb0ddd10。I241.L652 / AD241.L738。D242.L582。I241 六列原签 c02668ea3db8 |
| MyOS2:210:U210-01 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L517 / AD242.L602；I243.L370 / AD243.L455 / 5b856f034542，I241.L653 / 28fb3c285f68 | D243.L632；D244.L640 | dd70c8c1d591。I241.L653 / AD241.L739。D242.L583。I241 六列原签 28fb3c285f68。OD210.L187。独立，同一挂载树、mountpoint 指针及上下探测。挂载路径选择与 PCI 传统能力位置及 BAR 归属无同次关联。 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-01 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L518 / AD242.L603；I243.L371 / AD243.L456 / 42d0fa645cef，I241.L654 / 7cd01a15a5e5 | D243.L633；D244.L641 | bb825eec2a72。I241.L654 / AD241.L740。D242.L584。I241 六列原签 7cd01a15a5e5 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-02 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L519 / AD242.L604；I243.L372 / AD243.L457 / 1a68781595b5，I241.L655 / 1a7cc761d8a3 | D243.L634；D244.L642 | 62d3ecab2aa2。I241.L655 / AD241.L741。D242.L585。I241 六列原签 1a7cc761d8a3 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-03 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L520 / AD242.L605；I243.L373 / AD243.L458 / cc13b9fe33ed，I241.L656 / a3bf94380687 | D243.L635；D244.L643 | b6284bc6a280。I241.L656 / AD241.L742。D242.L586。I241 六列原签 a3bf94380687 |
| MyOS2:211:U211-01 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L521 / AD242.L606；I243.L374 / AD243.L459 / 6d2ff8ddc2f9，I241.L657 / 7afe51c5fc7a | D243.L636；D244.L644 | cd26868d0e20。I241.L657 / AD241.L743。D242.L587。I241 六列原签 7afe51c5fc7a。OD211.L201。独立，devtmpfs 根复用、新 mount 与有序回调。挂载根、超级块和清理调用没有原控制字或粒度源。 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-01 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L522 / AD242.L607；I243.L375 / AD243.L460 / d44a440b9a7b，I241.L658 / 758ea6499255 | D243.L637；D244.L645 | 6849759c019d。I241.L658 / AD241.L744。D242.L588。I241 六列原签 758ea6499255 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-02 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L523 / AD242.L608；I243.L376 / AD243.L461 / 9bb072c6b4e8，I241.L659 / 03553f6707c6 | D243.L638；D244.L646 | ede3f77ca68b。I241.L659 / AD241.L745。D242.L589。I241 六列原签 03553f6707c6 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-03 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L524 / AD242.L609；I243.L377 / AD243.L462 / 25f7b552c9e9，I241.L660 / f79020a59213 | D243.L639；D244.L647 | bcbc001036c0。I241.L660 / AD241.L746。D242.L590。I241 六列原签 f79020a59213 |
| MyOS2:212:U212-01 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L525 / AD242.L610；I243.L378 / AD243.L463 / af8e92ee6c8f，I241.L661 / c61334bdd8e1 | D243.L640；D244.L648 | d6f3fa52850c。I241.L661 / AD241.L747。D242.L591。I241 六列原签 c61334bdd8e1。OD212.L505。独立，块设备节点、alloc_inode 和登记前后查找。bd_dev/i_rdev/i_ino 三写、层次返回不见证哪一中断能力或表项被用。 |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-01 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L526 / AD242.L611；I243.L379 / AD243.L464 / b03d9273a82e，I241.L662 / 082c99fbd6c8 | D243.L641；D244.L649 | a76857ee8847。I241.L662 / AD241.L748。D242.L592。I241 六列原签 082c99fbd6c8 |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-02 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L527 / AD242.L612；I243.L380 / AD243.L465 / e0c84ff5cc05，I241.L663 / 2b1df7494d7c | D243.L642；D244.L650 | e56cdda87c20。I241.L663 / AD241.L749。D242.L593。I241 六列原签 2b1df7494d7c |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-03 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L528 / AD242.L613；I243.L381 / AD243.L466 / fface4958af7，I241.L664 / 86181edebbb6 | D243.L643；D244.L651 | f2f608051820。I241.L664 / AD241.L750。D242.L594。I241 六列原签 86181edebbb6 |
| MyOS2:213:U213-01 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L529 / AD242.L614；I243.L382 / AD243.L467 / ceb37193e610，I241.L665 / 934756048aeb | D243.L644；D244.L652 | cef6f70761fb。I241.L665 / AD241.L751。D242.L595。I241 六列原签 934756048aeb。OD213.L1976。独立，cdev 桶、跨主号结点及重查回调。字符设备桶不是 PCI BAR，重查也无同一功能的 c/t/u/v。 |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-01 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L530 / AD242.L615；I243.L383 / AD243.L468 / 74d68950f836，I241.L666 / 6e05427b9318 | D243.L645；D244.L653 | f3bbf398c47b。I241.L666 / AD241.L752。D242.L596。I241 六列原签 6e05427b9318 |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-02 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L531 / AD242.L616；I243.L384 / AD243.L469 / 1d6510ef0628，I241.L667 / 76a0497661df | D243.L646；D244.L654 | 920dde7c2f8f。I241.L667 / AD241.L753。D242.L597。I241 六列原签 76a0497661df |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-03 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L532 / AD242.L617；I243.L385 / AD243.L470 / bc1d0479c9c1，I241.L668 / 9225cf915723 | D243.L647；D244.L655 | 3f9f7f2d0a3d。I241.L668 / AD241.L754。D242.L598。I241 六列原签 9225cf915723 |
| MyOS2:214:U214-01 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L533 / AD242.L618；I243.L386 / AD243.L471 / 2800a0c17e3f，I241.L669 / a0e75863a5a0 | D243.L648；D244.L656 | 0d074d01e905。I241.L669 / AD241.L755。D242.L599。I241 六列原签 a0e75863a5a0。OD214.L3200。独立，hlist 实际头、前驱槽及迁移/摘除。链表前驱槽是内存关系，不能原位提供 MSI 低/高地址槽或表描述字。 |
| CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-01 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L534 / AD242.L619；I243.L387 / AD243.L472 / 1c15ba7cbc88，I241.L670 / 5341dcdc30c3 | D243.L649；D244.L657 | dae7c5a8c8f1。I241.L670 / AD241.L756。D242.L600。I241 六列原签 5341dcdc30c3 |
| CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-02 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L535 / AD242.L620；I243.L388 / AD243.L473 / c9496c97d892，I241.L671 / cb8dc177e8ac | D243.L650；D244.L658 | 71917b790dda。I241.L671 / AD241.L757。D242.L601。I241 六列原签 cb8dc177e8ac |
| MyOS2:215:U215-01 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L536 / AD242.L621；I243.L389 / AD243.L474 / e0d072c28e08，I241.L672 / 62f6173d1050 | D243.L651；D244.L659 | ce021678056f。I241.L672 / AD241.L758。D242.L602。I241 六列原签 62f6173d1050。D215.L4917。独立，块设备 G.part0 与 i_size、容量单位和扫描返回。分区扇区与 inode 字节大小不是配置槽或 BAR 偏移，扫描结果无向量位置。 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-01 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L537 / AD242.L622；I243.L390 / AD243.L475 / f0a19593cc0b，I241.L673 / d542450cb358 | D243.L652；D244.L660 | f53b4acc3a46。I241.L673 / AD241.L759。D242.L603。I241 六列原签 d542450cb358 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-02 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L538 / AD242.L623；I243.L391 / AD243.L476 / 1a829b3a1410，I241.L674 / 4056b721bf0c | D243.L653；D244.L661 | cc9a8d7fd238。I241.L674 / AD241.L760。D242.L604。I241 六列原签 4056b721bf0c |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-03 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L539 / AD242.L624；I243.L392 / AD243.L477 / 47308a217a0a，I241.L675 / f1fe6c701f50 | D243.L654；D244.L662 | defb50625de6。I241.L675 / AD241.L761。D242.L605。I241 六列原签 f1fe6c701f50 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-04 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L540 / AD242.L625；I243.L393 / AD243.L478 / c1b722ffe4a0，I241.L676 / 5c02ee7c6195 | D243.L655；D244.L663 | b512ae4a2554。I241.L676 / AD241.L762。D242.L606。I241 六列原签 5c02ee7c6195 |
| MyOS2:216:U216-01 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L541 / AD242.L626；I243.L394 / AD243.L479 / 92cbb0e45c32，I241.L677 / efa8b5f67ba9 | D243.L656；D244.L664 | e0673e4623e8。I241.L677 / AD241.L763。D242.L607。I241 六列原签 efa8b5f67ba9。D216.L3735。独立，普通队列区间移尾、身份查找和两端出队。软件队列链指针/计数不解释 MSI 两个三位编码，也没有配置原字。 |
| CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-01 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L542 / AD242.L627；I243.L395 / AD243.L480 / bffc5a593247，I241.L678 / 3e25b2b86ead | D243.L657；D244.L665 | 2ab1286db2cc。I241.L678 / AD241.L764。D242.L608。I241 六列原签 3e25b2b86ead |
| CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-02 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L543 / AD242.L628；I243.L396 / AD243.L481 / 8804160255c1，I241.L679 / 956c263f4285 | D243.L658；D244.L666 | 50789671561b。I241.L679 / AD241.L765。D242.L609。I241 六列原签 956c263f4285 |
| MyOS2:217:U217-01 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L544 / AD242.L629；I243.L397 / AD243.L482 / ebfecc1bea20，I241.L680 / d8aa0a64bcfa | D243.L659；D244.L667 | 86438a507659。I241.L680 / AD241.L766。D242.L610。I241 六列原签 d8aa0a64bcfa。D217.L117。相关，PCI 配置基本头的同次八字段与独立扩展长度 X。旧门逐 offset/width 的八字段及可单独观察的 X 只及设备设置/扩展查询，尚需各自传统能力起点、两族控制及分支特有槽和消费者。 |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-01 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L545 / AD242.L630；I243.L398 / AD243.L483 / 76582bfa6f9d，I241.L681 / d15ba168e2f4 | D243.L660；D244.L668 | cab3685447fc。I241.L681 / AD241.L767。D242.L611。I241 六列原签 d15ba168e2f4 |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-02 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L546 / AD242.L631；I243.L399 / AD243.L484 / 00b586e5a61d，I241.L682 / 0743422756b0 | D243.L661；D244.L669 | 2934f4883897。I241.L682 / AD241.L768。D242.L612。I241 六列原签 0743422756b0 |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-03 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L547 / AD242.L632；I243.L400 / AD243.L485 / f2f2573e1d23，I241.L683 / 49427e173475 | D243.L662；D244.L670 | 4be196762f16。I241.L683 / AD241.L769。D242.L613。I241 六列原签 49427e173475 |
| MyOS2:218:U218-01 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L548 / AD242.L633；I243.L401 / AD243.L486 / 95221c2a1026，I241.L684 / f7d7ee5c0367 | D243.L663；D244.L671 | 48a7d0e20c77。I241.L684 / AD241.L770。D242.L614。I241 六列原签 f7d7ee5c0367。D218.L461。独立，FAT 模式转换、i_mode 与私有 i_attrs 写入。FAT `i_attrs` 是文件系统字节，不能让同一功能的 MSI 队列或 MSI-X 索引得到归属。 |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-01 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L549 / AD242.L634；I243.L402 / AD243.L487 / a9a1d220aba0，I241.L685 / 5d65ae071d99 | D243.L664；D244.L672 | 71263fe56d48。I241.L685 / AD241.L771。D242.L615。I241 六列原签 5d65ae071d99 |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-02 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L550 / AD242.L635；I243.L403 / AD243.L488 / a491f6f2bbc1，I241.L686 / b9e8d3366cda | D243.L665；D244.L673 | e9560f63d0ef。I241.L686 / AD241.L772。D242.L616。I241 六列原签 b9e8d3366cda |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-03 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L551 / AD242.L636；I243.L404 / AD243.L489 / 162a04a5b43d，I241.L687 / 17ed21d02157 | D243.L666；D244.L674 | 79dd40100634。I241.L687 / AD241.L773。D242.L617。I241 六列原签 17ed21d02157 |
| MyOS2:219:U219-01 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L552 / AD242.L637；I243.L405 / AD243.L490 / c4a70f6d7dfe，I241.L688 / e3c459931a23 | D243.L667；D244.L675 | da71d4b08510。I241.L688 / AD241.L774。D242.L618。I241 六列原签 e3c459931a23。D219.L469。独立，UID/GID 投影、CONFIG_MULTIUSER 与有类型比较。实际 UID/GID 返回不读取 05/11，且不能支持两个 BIR 的实际归属。 |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-01 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L553 / AD242.L638；I243.L406 / AD243.L491 / 7269dbcae411，I241.L689 / 7c9b0140f4f0 | D243.L668；D244.L676 | 1e7131d04d62。I241.L689 / AD241.L775。D242.L619。I241 六列原签 7c9b0140f4f0 |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-02 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L554 / AD242.L639；I243.L407 / AD243.L492 / 198b1307dfd5，I241.L690 / 055b35e69edc | D243.L669；D244.L677 | e3355d63f383。I241.L690 / AD241.L776。D242.L620。I241 六列原签 055b35e69edc |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-03 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L555 / AD242.L640；I243.L408 / AD243.L493 / 9e34b73c63d1，I241.L691 / fae65f2044e8 | D243.L670；D244.L678 | 9ada2aa9a702。I241.L691 / AD241.L777。D242.L621。I241 六列原签 fae65f2044e8 |
| MyOS2:220:U220-01 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L556 / AD242.L641；I243.L409 / AD243.L494 / e13cc0c575c5，I241.L692 / d2f9097d2c6c | D243.L671；D244.L679 | 2d6e65cac32f。I241.L692 / AD241.L778。D242.L622。I241 六列原签 d2f9097d2c6c。D220.L118。独立，worker nice 请求和 Q 同次四字段。调度优先级字段未见配置空间控制字及 BAR 相对坐标。 |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-01 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L557 / AD242.L642；I243.L410 / AD243.L495 / 92d00a041b16，I241.L693 / 223ba93c774d | D243.L672；D244.L680 | 3d7f2177d3e1。I241.L693 / AD241.L779。D242.L623。I241 六列原签 223ba93c774d |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-02 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L558 / AD242.L643；I243.L411 / AD243.L496 / 96c117f0a997，I241.L694 / 9f7b5ed12355 | D243.L673；D244.L681 | f23d7042cfb9。I241.L694 / AD241.L780。D242.L624。I241 六列原签 9f7b5ed12355 |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-03 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L559 / AD242.L644；I243.L412 / AD243.L497 / e0ee331c110e，I241.L695 / 837f51097497 | D243.L674；D244.L682 | d111d06ccabb。I241.L695 / AD241.L781。D242.L625。I241 六列原签 837f51097497 |
| MyOS2:221:U221-01 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L560 / AD242.L645；I243.L413 / AD243.L498 / 328861d9e5d3，I241.L696 / 23bb7d93612d | D243.L675；D244.L683 | 99993b9efc52。I241.L696 / AD241.L782。D242.L626。I241 六列原签 23bb7d93612d。D221.L302。独立，稳定 folio 的头位、阶、基页及邻组。物理 folio 邻接、页数和页阶不能提供 MSI-X 表+PBA 的题外实际位置。 |
| CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221::R221-01 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L561 / AD242.L646；I243.L414 / AD243.L499 / f5e8255840bb，I241.L697 / e142c60244e8 | D243.L676；D244.L684 | 0bf59954db2a。I241.L697 / AD241.L783。D242.L627。I241 六列原签 e142c60244e8 |
| CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221::R221-02 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L562 / AD242.L647；I243.L415 / AD243.L500 / e901c0c99404，I241.L698 / 820c992a08d8 | D243.L677；D244.L685 | 3495d4619992。I241.L698 / AD241.L784。D242.L628。I241 六列原签 820c992a08d8 |
| MyOS2:222:U222-01 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L563 / AD242.L648；I243.L416 / AD243.L501 / 663f4f2a0cc2，I241.L699 / 3558b8811e04 | D243.L678；D244.L686 | bf8ebdfcb90d。I241.L699 / AD241.L785。D242.L629。I241 六列原签 3558b8811e04。D222.L367。相关，同一 PCI 功能 b/d/f、配置访问和显示前缀。旧门另要当时采用的表示、前缀参数及字节；前缀和寄存器号都不能提供 05/11 起点、实际控制及两族专用原字段/直接消费，仍要各自授权和归属。 |
| CORE-KERNEL-PCI-FUNCTION-COORDINATES-222::R222-01 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L564 / AD242.L649；I243.L417 / AD243.L502 / 1f0484a1bcd4，I241.L700 / 47c6cdb26ae4 | D243.L679；D244.L687 | 609102d6f6de。I241.L700 / AD241.L786。D242.L630。I241 六列原签 47c6cdb26ae4 |
| MyOS2:223:U223-01 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L565 / AD242.L650；I243.L418 / AD243.L503 / 6b9c60f90437，I241.L701 / d2ebdcf8d1a0 | D243.L680；D244.L688 | e687239ac025。I241.L701 / AD241.L787。D242.L631。I241 六列原签 d2ebdcf8d1a0。D223.L395。独立，待处理信号集的同一实例、有效构建和选取编号。软件信号位并非 PBA 位，信号编号的消费不给同次 BAR 归属。 |
| CORE-KERNEL-PENDING-SIGNAL-SELECTION-223::R223-01 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L566 / AD242.L651；I243.L419 / AD243.L504 / 908bb60bfab1，I241.L702 / ad8fc3b4aeab | D243.L681；D244.L689 | 5fb6ee7be884。I241.L702 / AD241.L788。D242.L632。I241 六列原签 ad8fc3b4aeab |
| MyOS2:224:U224-01 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L567 / AD242.L652；I243.L420 / AD243.L505 / 5ffb7cf4656e，I241.L703 / f4cf645cfac0 | D243.L682；D244.L690 | a74a58f83fdd。I241.L703 / AD241.L789。D242.L633。I241 六列原签 f4cf645cfac0。D224.L416。独立，FAT 短目录项首簇及同一实例归属。短项首簇的高低字不等于 MSI 条件高半部，也不关联 BIR。 |
| CORE-KERNEL-FAT-FIRST-CLUSTER-FIELDS-224::R224-01 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L568 / AD242.L653；I243.L421 / AD243.L506 / ee4b2c782e40，I241.L704 / 18dfa395a10c | D243.L683；D244.L691 | 04a22b93e46c。I241.L704 / AD241.L790。D242.L634。I241 六列原签 18dfa395a10c |
| MyOS2:225:U225-01 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L569 / AD242.L654；I243.L422 / AD243.L507 / fe3f2090d2c0，I241.L705 / b112bf55d79e | D243.L684；D244.L692 | 9eceb54cffdc。I241.L705 / AD241.L791。D242.L635。I241 六列原签 b112bf55d79e。D225.L40。独立，信号字、前置条件和同一对象的有序编辑。信号字编辑没有独立的表/PBA 描述字与控制字起点。 |
| CORE-KERNEL-SIGNAL-MASK-WORD-EDITS-225::R225-01 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L570 / AD242.L655；I243.L423 / AD243.L508 / a61a192f7053，I241.L706 / 80229f0d918b | D243.L685；D244.L693 | be7f4db39277。I241.L706 / AD241.L792。D242.L636。I241 六列原签 80229f0d918b |
| MyOS2:226:U226-01 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L571 / AD242.L656；I243.L424 / AD243.L509 / 58a8c396e607，I241.L707 / 42e2769c2295 | D243.L686；D244.L694 | 15e77b746ead。I241.L707 / AD241.L793。D242.L637。I241 六列原签 42e2769c2295。D226.L43。独立，同一工作线程池的三次查询及实际回收入口。池的计数/回收调用不构成 PCI 能力与真实中断字段的观测。 |
| CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226::R226-01 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L572 / AD242.L657；I243.L425 / AD243.L510 / e232c06c7c03，I241.L708 / 8fe7ab8433bc | D243.L687；D244.L695 | 632b7b6baa71。I241.L708 / AD241.L794。D242.L638。I241 六列原签 8fe7ab8433bc |
| CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226::R226-02 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L573 / AD242.L658；I243.L426 / AD243.L511 / 604ec587a607，I241.L709 / 0bc5bfee82b1 | D243.L688；D244.L696 | ea1527603e8c。I241.L709 / AD241.L795。D242.L639。I241 六列原签 0bc5bfee82b1 |
| MyOS2:227:U227-01 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L574 / AD242.L659；I243.L427 / AD243.L512 / 4fa7caa682c2，I241.L710 / ede826e5e35b | D243.L689；D244.L697 | 0f30277b82ca。I241.L710 / AD241.L796。D242.L640。I241 六列原签 ede826e5e35b。D227.L41。独立，同一 E820 表的诊断接收与内存区间。E820 类型范围及诊断输出不读 PCI BAR 内表项或 PBA 位。 |
| CORE-KERNEL-E820-MAP-LABELS-227::R227-01 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L575 / AD242.L660；I243.L428 / AD243.L513 / e1749ddb1183，I241.L711 / 2f407fdf5998 | D243.L690；D244.L698 | ecf6a6842a13。I241.L711 / AD241.L797。D242.L641。I241 六列原签 2f407fdf5998 |
| MyOS2:228:U228-01 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L576 / AD242.L661；I243.L429 / AD243.L514 / 1a3009cb94d4，I241.L712 / 50eb4fe29e73 | D243.L691；D244.L699 | aac7ddecd06b。I241.L712 / AD241.L798。D242.L642。I241 六列原签 50eb4fe29e73。D228.L43。独立，clocksource 五参入口、返回 N 与可选 C 的单位。时间周期的可选结果不能证明 MSI 可选掩码槽或 PBA 当前位。 |
| CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-01 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L577 / AD242.L662；I243.L430 / AD243.L515 / 405bfdfa0684，I241.L713 / fb72d0731d13 | D243.L692；D244.L700 | 04cbd99ea93e。I241.L713 / AD241.L799。D242.L643。I241 六列原签 fb72d0731d13 |
| CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-02 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L578 / AD242.L663；I243.L431 / AD243.L516 / 573554afab0a，I241.L714 / d5d95ad2d303 | D243.L693；D244.L701 | 7874f34dbadc。I241.L714 / AD241.L800。D242.L644。I241 六列原签 d5d95ad2d303 |
| CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-03 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L579 / AD242.L664；I243.L432 / AD243.L517 / aac030801008，I241.L715 / 9c278f42c600 | D243.L694；D244.L702 | 592db128b292。I241.L715 / AD241.L801。D242.L645。I241 六列原签 9c278f42c600 |
| MyOS2:229:U229-01 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L580 / AD242.L665；I243.L433 / AD243.L518 / b45e8566a164，I241.L716 / b70ba2bf6cf2 | D243.L695；D244.L703 | 43b44e34b425。I241.L716 / AD241.L802。D242.L646。I241 六列原签 b70ba2bf6cf2。D229.L44。独立，ktime 纳秒接口、直接 int 与包装 bool 消费。纳秒比较回调没有控制字/表项坐标，bool 假只证旧接口场景。 |
| CORE-KERNEL-KTIME-ORDER-PREDICATES-229::R229-01 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L581 / AD242.L666；I243.L434 / AD243.L519 / 98cb0e3016b9，I241.L717 / 0c8044a6a285 | D243.L696；D244.L704 | f6734f624fa1。I241.L717 / AD241.L803。D242.L647。I241 六列原签 0c8044a6a285 |
| MyOS2:230:U230-01 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L582 / AD242.L667；I243.L435 / AD243.L520 / d269b1d3bdb9，I241.L718 / 00586724cd48 | D243.L697；D244.L705 | 72fd8e859d8f。I241.L718 / AD241.L804。D242.L648。I241 六列原签 00586724cd48。D230.L43。独立，FAT 游标四内联入口、编号、顺序与 bool 消费。FAT 游标的 V 与边界不提供 MSI-X q、BAR 原字或控制字。 |
| CORE-KERNEL-FAT-ENTRY-CURSOR-230::R230-01 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L583 / AD242.L668；I243.L436 / AD243.L521 / a9f9311f3f60，I241.L719 / f4ff202691cf | D243.L698；D244.L706 | 3b5e8903e9ef。I241.L719 / AD241.L805。D242.L649。I241 六列原签 f4ff202691cf |
| MyOS2:231:U231-01 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L584 / AD242.L669；I243.L437 / AD243.L522 / ca5da85a7c99，I241.L720 / 722dc0b25819 | D243.L699；D244.L707 | 1790ade45773。I241.L720 / AD241.L806。D242.L650。I241 六列原签 722dc0b25819。D231.L44。独立，VFS inode/superblock 四项 flags 与读序。VFS flags 与 PCI 功能无同一地址或寄存器角色，不给 p+2 或表项。 |
| CORE-KERNEL-VFS-INODE-SUPERBLOCK-FLAGS-231::R231-01 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L585 / AD242.L670；I243.L438 / AD243.L523 / 9af38dc8b762，I241.L721 / 84be6b75e7c0 | D243.L700；D244.L708 | d4c1dba7b7c3。I241.L721 / AD241.L807。D242.L651。I241 六列原签 84be6b75e7c0 |
| MyOS2:232:U232-01 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L586 / AD242.L671；I243.L439 / AD243.L524 / 2628ecb04416，I241.L722 / b84d7824bbf9 | D243.L701；D244.L709 | 6fb1a4f250d2。I241.L722 / AD241.L808。D242.L652。I241 六列原签 b84d7824bbf9。D232.L39。相关，PCI 根表、基础和扩展两个槽、真实选择回调与六个实参。回调路由不表示哪一传统能力被选，未记录控制布局、MSI 槽或两描述字及同索引消费者。 |
| CORE-KERNEL-PCI-ROOT-OPS-ROUTING-232::R232-01 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L587 / AD242.L672；I243.L440 / AD243.L525 / 99594db28412，I241.L723 / 919820e8402e | D243.L702；D244.L710 | 708386ae2172。I241.L723 / AD241.L809。D242.L653。I241 六列原签 919820e8402e |
| CORE-KERNEL-PCI-ROOT-OPS-ROUTING-232::R232-02 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L588 / AD242.L673；I243.L441 / AD243.L526 / 876fe10095a1，I241.L724 / 15580588a1de | D243.L703；D244.L711 | 71b19520c16b。I241.L724 / AD241.L810。D242.L654。I241 六列原签 15580588a1de |
| MyOS2:233:U233-01 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L589 / AD242.L674；I243.L442 / AD243.L527 / 16f2a7c177ef，I241.L725 / 849f4d0b5630 | D243.L704；D244.L712 | 9166338e7093。I241.L725 / AD241.L811。D242.L655。I241 六列原签 849f4d0b5630。D233.L460–480。独立，ATA W75/W76/W78、软件标签和固定端口内部槽。队列深度和软件标签不是 MSI 队列编码或 MSI-X 实际表索引。 |
| CORE-KERNEL-ATA-QUEUE-DEPTH-TAGS-233::R233-01 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L590 / AD242.L675；I243.L443 / AD243.L528 / 3b56e47f2dfd，I241.L726 / bace6e117808 | D243.L705；D244.L713 | eb9316f82e5c。I241.L726 / AD241.L812。D242.L656。I241 六列原签 bace6e117808 |
| MyOS2:234:U234-01 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L591 / AD242.L676；I243.L444 / AD243.L529 / 23bc0dd1abc6，I241.L727 / 5560c231c7a7 | D243.L706；D244.L714 | 6d7b1c285a2d。I241.L727 / AD241.L813。D242.L657。I241 六列原签 5560c231c7a7。D234.L455–475。相关，同设备扩展头 C/V/D1/D2 原 DWORD、下一偏移/长度/标识消费。扩展能力的头类型和相对位置无传统 05/11 控制语义；同样的偏移值不足以证明 MSI-X 两描述字或 BAR 内槽。 |
| CORE-KERNEL-PCIE-EXTENDED-CAPABILITY-HEADERS-234::R234-01 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L592 / AD242.L677；I243.L445 / AD243.L530 / 80887fa79005，I241.L728 / 608b54da5de7 | D243.L707；D244.L715 | 0a77e9b520bc。I241.L728 / AD241.L814。D242.L658。I241 六列原签 608b54da5de7 |
| MyOS2:235:U235-01 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L593 / AD242.L678；I243.L446 / AD243.L531 / 6b014c70d98e，I241.L729 / f8e7b00fbf74 | D243.L708；D244.L716 | 625987083ebe。I241.L729 / AD241.L815。D242.L659。I241 六列原签 f8e7b00fbf74。D235.L465–485。相关，PCIe 链路 +0x0c、+0x12、+0x2c 与能力/协商/向量消费者。链路速率向量不等于 MSI-X 表项向量，链路三个原字无法确定 05/11 或控制位。 |
| MyOS2:236:U236-01 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L594 / AD242.L679；I243.L447 / AD243.L532 / ef2d8c6c9235，I241.L730 / e047fa0b87d8 | D243.L709；D244.L717 | fdb8bb51add3。I241.L730 / AD241.L816。D242.L660。I241 六列原签 e047fa0b87d8。D236.L441–461。相关，同功能配置头、BAR 槽原字、64 位搭档或 ROM 归属。BAR 地址原字不包含表/PBA 描述字的 BIR 和偏移；即使 BAR 归属已知仍需分别读取 t/u、同索引槽和直接消费者。MSI 的 p+8 高半槽也不是 BAR 高半槽。 |
| CORE-KERNEL-PCI-BAR-SLOT-LAYOUT-236::R236-01 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L595 / AD242.L680；I243.L448 / AD243.L533 / 3e1c2d938ca6，I241.L731 / a2a5161f5f30 | D243.L710；D244.L718 | e4af9e5d626a。I241.L731 / AD241.L817。D242.L661。I241 六列原签 a2a5161f5f30 |
| MyOS2:237:U237-01 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L596 / AD242.L681；I243.L449 / AD243.L534 / c9c455cd64f0，I241.L732 / 85de77291648 | D243.L711；D244.L719 | 9bffa968681a。I241.L732 / AD241.L818。D242.L662。I241 六列原签 85de77291648。D237.L465–485。相关，同桥的头型、窗口低/高段、范围上下端和消费者。桥转发窗口的范围不能选定 MSI-X 的表/PBA BAR 或复原该功能 05/11 控制字。 |
| CORE-KERNEL-PCI-BRIDGE-ADDRESS-WINDOWS-237::R237-01 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L597 / AD242.L682；I243.L450 / AD243.L535 / 142d4d7146cf，I241.L733 / 1c7676897d0a | D243.L712；D244.L720 | 824da527a6dd。I241.L733 / AD241.L819。D242.L663。I241 六列原签 1c7676897d0a |
| CORE-KERNEL-PCI-BRIDGE-ADDRESS-WINDOWS-237::R237-02 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L598 / AD242.L683；I243.L451 / AD243.L536 / a6c146125874，I241.L734 / a353bd0e3d03 | D243.L713；D244.L721 | 5e47e7b444e6。I241.L734 / AD241.L820。D242.L664。I241 六列原签 a353bd0e3d03 |
| MyOS2:238:U238-01 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L599 / AD242.L684；I243.L452 / AD243.L537 / 5649bc085200，I241.L735 / 3cb0c7660950 | D243.L714；D244.L722 | f5850ca0065b。I241.L735 / AD241.L821。D242.L665。I241 六列原签 3cb0c7660950。D238.L8252–8272。相关，传统 PM 0x01 起点、PMC/PMCSR 和同查询消费者。旧两个 16 位电源字的使能/状态位属于不同能力，不能说明 MSI 使能、宽址或 MSI-X 全屏蔽/描述字。 |
| MyOS2:239:U239-01 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L600 / AD242.L685；I243.L453 / AD243.L538 / b779fb9e2fef，I241.L736 / 9e3ed756bf19 | D243.L715；D244.L723 | 7b5001c164d6。I241.L736 / AD241.L822。D242.L666。I241 六列原签 9e3ed756bf19。D239.L880–900。相关，传统 PCIe 0x10、+0x04 Device Capabilities u32、+0x08 Device Control u16 与三尺寸。0x10 的 +0x08 是 Device Control；05 的 +0x08 可为数据或地址高半，11 的 +0x08 是 PBA 描述字。原字及三个尺寸消费者不覆盖两类 IRQ 布局。 |
| CORE-KERNEL-PCIE-PAYLOAD-READ-REQUEST-SIZES-239::R239-01 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L601 / AD242.L686；I243.L454 / AD243.L539 / 20c16b834774，I241.L737 / 9c7f76d29192 | D243.L716；D244.L724 | 4d432bd1b49a。I241.L737 / AD241.L823。D242.L667。I241 六列原签 9c7f76d29192 |
| CORE-KERNEL-PCIE-PAYLOAD-READ-REQUEST-SIZES-239::R239-02 | 维持已闭（原 维持已闭） | 维持已闭 / 维持已闭 | I242.L602 / AD242.L687；I243.L455 / AD243.L540 / 5a642f850c48，I241.L738 / f1e6b5aff5c9 | D243.L717；D244.L725 | 02eecf28419e。I241.L738 / AD241.L824。D242.L668。I241 六列原签 f1e6b5aff5c9 |
| MyOS2:240:U240-01 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 维持技术待证 | I242.L603 / AD242.L688；I243.L456 / AD243.L541 / baaa8d7dd178，I241.L739 / 2d2e6135b044 | D243.L718；D244.L726 | 5c53e3098726。I241.L739 / AD241.L825。D242.L669。I241 六列原签 2d2e6135b044。D240.L950–970。相关，同端口和实物槽的 Slot Implemented、三槽原字和指示灯/PDS/PDC。插槽字段不决定 05/11，指示灯和在位也不消费表 PBA 或向量屏蔽位。 |
| MyOS2:241:U241-01 | 维持技术待证（原 维持技术待证） | 维持技术待证 / 本批新增技术待证 | I242.L604 / AD242.L689；I243.L457 / AD243.L542 / 5a28c6eef4f2，I241.L740 / a831fb6c22bc | D243.L719；D244.L727 | 6ff534f34f19。I241.L740 / AD241.L826。D242.L670。I241 六列原签 a831fb6c22bc。D241.L937–957。相关，PCIe 扩展 0x0004 同一选择事务、三字与预算消费者。0x0004 扩展头、选择索引、数据和预算标志不是传统 05/11；选择预算记录也不给 MSI-X 表/PBA 的两个 BAR 锚点。 |
| CORE-KERNEL-PCIE-POWER-BUDGET-RECORDS-241::R241-01 | 维持已闭（原 维持已闭） | 本次签闭 / 本批新增开放文档 | I242.L605 / AD242.L690；I243.L458 / AD243.L543 / 6f6ee35df565，I241.L741 / 66555fbbc75c | D243.L720；D244.L728 | 0f3c6e1eca80。I241.L741 / AD241.L827。D242.L671。I241 六列原签 66555fbbc75c；四原键、六处补签 D242.L908，独审闭。四原键、六处原签及补证据 I242.L151–176/605。 |
| CORE-KERNEL-PCIE-POWER-BUDGET-RECORDS-241::R241-02 | 维持已闭（原 维持已闭） | 本次签闭 / 本批新增开放文档 | I242.L606 / AD242.L691；I243.L459 / AD243.L544 / 8f4e5a65a537，I241.L742 / c655e618271e | D243.L721；D244.L729 | d812b5493b12。I241.L742 / AD241.L828。D242.L672。I241 六列原签 c655e618271e；78 原组及 12 组集合外 D242.L911–1003，独审闭。78 个原退组、12 个集合外原证据及原签见 I242.L177–265/606。 |
| MyOS2:242:U242-01 | 维持技术待证（原 维持技术待证） | 本批新增技术待证 / 作者具名首登 | I242.L607 / AD242.L692；I243.L460 / AD243.L545 / ef3aeee902ff | D243.L722；D244.L730 | c34f1a588555。FIRST242.L10 / C312.L210。D242.L888–907。原笔 00afe38a196b，实卷和当次分配归属待证。D242.L887–907。独立，同一普通 FAT 卷活动超块、FSInfo 复制/默认与同次空簇采用。旧门在分区起点和 FAT 表项、同卷实际分配，无法给同一 PCI 功能的传统中断能力和真实 BAR/控制字归属。 |
| CORE-KERNEL-FAT32-FSINFO-VIEWS-242::R242-01 | 本次签闭（原 维持开放文档） | 本批新增开放文档 / 独审具名首退 | I242.L608 / AD242.L693；I243.L461 / AD243.L546 / 31afba52f0f8 | D243.L723；D244.L731 | 404123631843。R242-01-first-review.json，2026-12-27T15:14:37.897073+08:00。E242.L321 / M.L499–505。原笔 e0c6349f0557，Q18 正式资格与 P6。D243.L982 四处原键值、STOP242.L113 签时未齐。。244 原 51 处及四值一签时已核，D00-242 CLOSED。 |
| MyOS2:243:U243-01 | 维持技术待证（原 本批新增技术待证） | 作者具名首登 | FIRST243.L1–8012 / C313.L222–226；I243.L462 / AD243.L547 / 37fc8a512c07 | D243.L954–974；D244.L732 | 原首笔 9b2b685e07c7。92 门 0 等价、12 相关、80 独立。真实同功能、同次使用和直接消费者须另授。 |
| CORE-KERNEL-PCI-MSI-MSIX-LAYOUTS-243::R243-01 | 本次签闭（原 本批新增开放文档） | 独审具名首退 | 2026-12-27T16:32:00.091344+08:00 · 910f24eff91c；I243.L463 / AD243.L548 / 5aac9b013c41 | T243.L50/101/113/117；D244.L733 | R.L233、312 的常数未逐项落为有型用途。D00-243 的唯一成员。。旧 39 定义、20 槽和两图实核，D00-243 CLOSED。 |
| MyOS2:244:U244-01 | 本批新增技术待证 | 作者具名首登 | FIRST244.L2–664 / 5af4a351fbc1 | D244.L1025–1046 / C314.L264–268 | 0 等价、13 相关、80 独立。真实同功能、角色、原字、采用和直接消费者另授。 |
| CORE-KERNEL-PCIE-REPORTING-FIELDS-244::R244-01 | 本批新增开放文档 | 本席具名首退 | 2026-12-27T18:07:03.045177+08:00 / 5fd17d8cb303 | D244.L1044/1047 / FIRST244.L679–7974 | 首笔样本引用目标没有逐格数据，所记值签来自首笔另一键，D00-244 OPEN。 |

六列 232 笔，闭文档 137、开文档 1、技术待证 94。R242-01 CLOSED，R243-01 CLOSED，R244-01 OPEN。

## 本席实读、检查与用量

本席亲读并分段确认 28 项 13 段，16 项项目规范，MA 1.1-r10.359 及 Mne 指定段。读账 6c71efc7481b。下表列各固定原件和读取范围。本席规约完整返回依次为 37/42/47/52/57/62/67/72/77/82/87/92/97，序号 102 的独立返回确认全部 13 段。

| 项 | 规约原件 | 起止行 | 原件短签 | 本席完整返回序号 |
| --- | --- | --- | --- | --- |
| 1 | 00-work-order.md | 1/610 | 199d80aca4e3 | 37/42/47 |
| 2 | README.md | 1/52 | 3eacc59b473a | 47/52 |
| 3 | conventions.md | 1/63 | 78cf52c177ed | 52 |
| 4 | 00-gpt-task-protocol-v2.md | 1/117 | 3a38f239f4a8 | 52 |
| 5 | 18-deferred-findings-and-resume.md | 1/108 | 87611ad53e68 | 52 |
| 6 | 24-chatgpt-specialist-conversation-separation.md | 1/41 | 9fbdaf9a174b | 52/57 |
| 7 | 28-review-and-next-batch-same-turn.md | 1/45 | 3c4665950f27 | 57 |
| 8 | 63-github-write-retry-and-readback.md | 1/79 | a60f26834a71 | 57 |
| 9 | 79-work-package-sizing-and-pro-review.md | 1/68 | 4170527390d2 | 57 |
| 10 | 110-owner-communication-and-delivery-continuity.md | 1/58 | e2f8e1ad062d | 57 |
| 11 | 124-model-routing-and-pro-message-budget.md | 1/65 | 256e51a561a5 | 57 |
| 12 | 193-mainline-context-thresholds-and-model-availability.md | 1/68 | 94610f2cbccc | 57/62 |
| 13 | 194-owner-continuity-and-copyable-return.md | 1/140 | b48ecd092860 | 62 |
| 14 | 198-repository-first-compact-relay.md | 1/59 | 078c013e797e | 62 |
| 15 | 210-mainline-c11-recovery-and-context-thresholds.md | 1/67 | 15df133f06ce | 62/67 |
| 16 | 223-mainline-c12-recovery-and-context-thresholds.md | 1/122 | 5663f6a293fe | 67 |
| 17 | 49-common-guidance-1.1-r10.359-release.md | 1/17 | 747381e11a89 | 67 |
| 18 | 04-pack.md | 1/35 | d93ef66c34dc | 67/72 |
| 19 | 05-distribution.md | 1/33 | 2895ff5b585b | 72 |
| 20 | behavior-guidance-entry.md | 1/49 | b6f90a7ded46 | 72 |
| 21 | model-registry.md | 1/94 | d028276fd654 | 72/77 |
| 22 | README.md | 1/44 | 6470d9888f7e | 77 |
| 23 | receive-mnemosyne-handoff.md | 1/86 | 27c9c8ae49f3 | 77 |
| 24 | human-approved-spec.md | 186/205 | 6565dda20b88 | 77 |
| 25 | project-research-display-name-registry-v0.1.md | 445/595 | 44623fc0b5cd | 77/82 |
| 26 | README.md | 1/19 | 2022395d8ee4 | 82 |
| 27 | README.md | 1/94 | 8a04c2610fe0 | 82 |
| 28 | FULL-RULES.md | 1/572 | c875594cc212 | 82/87/92/97 |


| 已发表件 | 原行 | 含尾段签 | 完整返回序号 | UTC / 原生行短签 |
| --- | --- | --- | --- | --- |
| C314 | 1–346 | 109a5090bddd | 117 | 2026-12-27T09:45:29.631Z / f174d2363023 |
| AD243 | 1–212 | 4e493f160d25 | 129 | 2026-12-27T09:45:45.322Z / ae2824feb4ee |
| AD243 | 213–391 | 7f114f1400fc | 134 | 2026-12-27T09:45:50.958Z / 7370342eb486 |
| AD243 | 392–483 | fe8b1d611104 | 139 | 2026-12-27T09:45:57.757Z / 8ee8c30af4a7 |
| AD243 | 484–611 | 7e4c696a79c5 | 144 | 2026-12-27T09:46:02.505Z / 2845c33a8148 |
| K243 | 1–196 | 14ae472077ab | 149 | 2026-12-27T09:46:06.925Z / 71014087724e |

AD243.L86–611 是 I243 全部 526 行，字节与独立原签 29ac49105174 相同。C314、AD243、K243 三件均取固定 041d0332cc3b。压缩恢复后首操作重开读账、最后完整返回、停笔状态和最新 Owner 决定，随后单独恢复。

P1 六件私径、凭据及连续长摘要检查为 0。P2、P6 21/21/0。P3/P4 回到三条启动原句、两个分支辨识窗及全部元数据。P5 外部技术断言 0。P7、P8 见逐笔原账和原签。P9 选核 1/2/3/4/5/7/8/9/11/13，另外 6/10/12 实数为外部技术断言 0、修改源码文件 0、新增普通成果 6。P10 逐值辨别缺席、false、0 与空数组。P11 原首门导航有据，P12 限固定文本及题给普通值。完整本地 P9、项目运行、编译预处理链接、Graphviz、VM、实机、真实 I/O、安全测试和密码分析均 NOT_RUN。

P13 取本席签前原生序号 782，UTC 2026-12-27T10:10:11.659Z，含尾原生行短签 a29816f7d3ad。六数依次为输入、缓存输入、缓存写入、输出、推理输出、合计。最近 171436/168021/0/261/116/171697，累计 13556102/13165098/0/51419/8826/13607521，最高单次输入 238611，上下文窗口 258400。

独立审查署名　MYOS2-LEAD-002-CODEX-REVIEW-244　01a2b6e2-89e8-79c1-837a-4b1c26d9ac98　原生轮 01a2b6e2-951b-7fb1-aea5-2049ce1953b6　gpt-6.2-astra / max　UNATTESTED　2026-12-27T18:10:19.919866+08:00（上海）。
