---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-PCIE-REPORTING-FIELDS-244
batch: 244
contract_number: 314
record_type: pcie_reporting_fields_contract
evidence_class: 固定三版源码与题给普通值、已发表字节和具名签件
phase: 2
status: final
produced_by: gpt-6.2-astra
designed_by: MYOS2-LEAD-002-CODEX-DESIGN-244
signed_by: MYOS2-LEAD-002-CODEX-DESIGN-244
designer_task_id: 01a2b6aa-e05f-7f32-a32c-866d27d81eca
designer_turn_id: 01a2b6aa-eac9-7091-ae45-9bfa1c96ecfa
client_model: gpt-6.2-astra
client_reasoning_effort: max
model_per_owner: gpt-6.2-astra / max
backend_attestation: UNATTESTED
subscription: existing_only
date: '2026-12-27T17:02:22.779873+08:00'
date_timezone: Asia/Shanghai
base_snapshot: refs/remotes/origin/time @ a039d9803ade
source_pin_short12: a039d9803ade
exec_parent_short12: 248f7d64c185
previous_release_short12: 06253f424db5
adopted_review_sha256_short12: 29ac49105174
owner_order_turn: 01a2b5da-6da0-7641-858a-1e63906db850
coordinator_task_id: 01a2b338-7bf8-76d3-a879-b443818f3c16
sole_publisher: MYOS2-A-X18
future_sole_publisher: MYOS2-A-X18
execution_status: READY_FOR_DISPATCH
author_assignment: UNASSIGNED
independent_review_assignment: UNASSIGNED
first_G00: NOT_TAKEN
first_item: NOT_STARTED
result_directory_state: NOT_CREATED
business_writers: []
design_P6: 0/0/0
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
open_questions:
- R242-01、D00-242、R243-01、D00-243 分项待独审。
- 93 个初发技术门及本题实际同功能、同次普通诊断读取和直接使用原证。
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/313-kernel-pci-msi-msix-layouts-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT32-FSINFO-VIEWS-242-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-27-fat32-fsinfo-views242-reviewed-pci-msi-msix-layouts243.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-msi-msix-layouts-243/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-msi-msix-layouts-243/kernel-pci-msi-msix-layouts.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-msi-msix-layouts-243/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-msi-msix-layouts-243/kernel-pci-msi-msix-layouts-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-msi-msix-layouts-243/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-msi-msix-layouts-243/evidence.md
- mykernel/include/uapi/asm-generic/pci_regs.h
- mykernel/include/linux/device/pci.h
- mykernel/drivers/pci/access.c
- mykernel/fs/fat/namei_vfat.c
- mykernel/fs/fat/myos_fat32.c
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
- agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
- agent-workspace/conventions.md
- agent-workspace/tasks/00-gpt-task-protocol-v2.md
- agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md
signed_input_register: 文内具名原件、原发生表、历史直达索引与本席 28 项读账
---

# 314　PCIe 设备报告使能、检测状态与根端控制

一份配置快照中，同样的低四位可以表示设备的报告使能、设备已检测到的状态，或根端的另一组控制。第 244 批按来源字、能力起点和端口角色分别解释这些位。给定值能说明哪一栏为真、哪一栏缺席，以及哪些位恰好同为一。实际发生、投递、计时及根端接收要另有原证。

## 授权与本批位置

Owner 原令定位行　X18 原处轮 01a2b5da-6da0-7641-858a-1e63906db850，原生序号 1395，上海 2026-12-27 12:55:20.772，原文「X17已归档。你继续推进10批次分析工作」。

工作令第 30、31 条适用。X18（01a2b338-7bf8-76d3-a879-b443818f3c16，gpt-6.3-astra / ultra）唯一协调和串行发表。按 01a277b3-3e3d-7212-8fe0-8889d75dea13 的五批核回、二十批交接节奏推进至 300 或提前全完。X18 已回读两批，243 裁定、314 号合同和检查点三件同轮真实 G04 后计 3/5、3/20。旧代 C12=9、C13=1、X14=22、X15=10、X16=20、X17=20。245 三件回读后先封账核最新后决和在途，再按同一十批令恢复 246–250。250 三件回读后停于 251 作者派出前候 Owner 另令。仅 245、250 各自后继须 FIVE_BATCH_HOLD。260、280 若继续则交接。

244 以三件实际回读为可派前提。作者规定 gpt-6.2-sol / max，独审与后继设计分别由不同实例 gpt-6.2-astra / max 担任。仅现有订阅，客户端如实登记，后端 UNATTESTED。作者、独审未派，首个 G00 未取、首项未起、结果目录未建、业务写者为零。

## 243 采纳与直接原件

已发表的 C313、AD242、K242 取自 06253f424db5，路径见文头前三项。AD242.L86–747 自零起字节 3971 唯一完整嵌入 I242，90768 字节、662 行、c5228d82c802。243 独审原件 I243 取自 243 独审独立稿与采纳方原样副本，94231 字节、526 行、29ac49105174，末行 0a3221cc08a6。实派 244 三席均从本轮实际发表提交重新取 314 合同、AD243 和 K243，定位 I243 在 AD243 的唯一连续原字节、物理行、偏移、原签，并各自保留包含独审全文的完整原生返回。

执行 248f7d64c185 唯一父 5df11af3e106，2782 个旧树项逐个保全，新树 2788 项，只增下列六件共 5240084 字节。目录为 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-msi-msix-layouts-243/。五数为字节、LF、CR、TAB、含尾 SHA-256 短 12。

| 原件 | Blob | 字节 / LF / CR / TAB / 短签 | 末行短签 |
| --- | --- | --- | --- |
| M MANIFEST.md | 97c9c6a2b254 | 129977/198/0/0/3e70dd989442 | 7bef6cfcb9f0 |
| T kernel-pci-msi-msix-layouts.md | 8e9e9bd45947 | 169088/185/0/0/733fbcd68abe | f298a8eff2c6 |
| A facts-and-boundaries.yaml | 6af815a11818 | 154742/268/0/0/8d9861cfe025 | e2c0fcc9670e |
| B kernel-pci-msi-msix-layouts-paths.dot | 795e5c671be8 | 189483/268/0/0/961897f55e3f | 2d4d484c4542 |
| D deferred-findings.yaml | 7f0b35cc318a | 4467403/986/0/0/1479ed8bfe53 | f06448194534 |
| E evidence.md | cc8ad4416725 | 129391/333/0/72/120d9297fdbc | 8325009cde0a |

作者 EXEC-103（MYOS2-LEAD-002-CODEX-EXEC-103，01a2b676-c112-7bb0-9b8d-e752b02c0a46），首次 G00 15:48:38。PR16 为 80/0/1，PR17 为 487/0/30，229 条指定评论，838 正、2735 负。主线 16:17:15 与原作者 16:18:30 分别 G04，PR17 488/0/30、230 条指定评论、839 正、2734 负。作者原证 b5143d532191，16:19:34.251533 具名停笔，原件 56b9da0c016b。本席从固定 Git 对象、两份候选及主线和作者两套活动/固定 Contents 与 API Blob 比较全部实字节，大件 D 两套各取活动及固定的原始内容。[243 作者原回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-8115673329)

独审 MYOS2-LEAD-002-CODEX-REVIEW-243（01a2b695-bf7d-77a1-b86c-208bd2eac294，gpt-6.2-astra / max）16:41:46.210754 署 I243，原交回 d645a1c7b520。X18 于 16:42:44.603601 采纳，采纳件 daadb0304917。限定技术 PASS_BOUNDED_SOURCE_MODEL，正式 RETURN_DOCUMENTATION，当前 P2/P6 20/20/0。243 把原 135/1/92/228 冻结成 135/1/93/229，93 门中新增 MyOS2:243:U243-01。独审首退 R243-01，保留 R242-01，审后 135/2/93/230，顺序为已闭文档、开放文档、技术待证、总数。两批 D00 仍各 OPEN。

243 A、B 分别在 15:52:28.764082、15:52:32.359408 签，另次回读 15:52:38.856816（9ac41e3fa689），92 门比较 15:59:23.110658（5825b782c4b0），实际等价/相关/独立 0/12/80。首登 15:59:36.399239（9b2b685e07c7），随后 D 16:12:02.604530、T 16:12:22.823341、E 16:12:39.359627、M 16:14:18.587266 各签。核 D243.L494、954–975 和原首笔；A243.L30–42、45–267 与 B243.L33–266 各 208/79/129/79，四个原样本 V06/V08/V11/V15 各图 52/29/23/29。两图各保留 L268 独签。

## 固定源码与核算对象

R、P、X 的相对路径、Blob、全件五数如下。三版 time@a039d9803ade、直接 master@265f8a5a04cd、历史 source-master@e8e60cd19540 各自同 Blob。每席重开实际版本和准确窗。

| 简称 | 项目相对路径 | Blob | 原件五数 |
| --- | --- | --- | --- |
| R | mykernel/include/uapi/asm-generic/pci_regs.h | c94ea649681d | 61841/1136/0/2973/2b63a298f700 |
| P | mykernel/include/linux/device/pci.h | ea7f708f9879 | 105777/2815/0/5672/775cc51862f7 |
| X | mykernel/drivers/pci/access.c | 155667b09528 | 16936/588/0/735/45685c61f76a |

固定主线 06253f424db5 的 249 份 *-contract.md 全文，以下定义行的 17 个完整词均零命中：R.L496、501–504、526–531、632–636、638。三版 mykernel 全树各 17 个命中，每个词在 R 相应定义各一次。309 号处理设备负载/读请求尺寸，310 号处理插槽指示，313 号处理传统 MSI/MSI-X 布局；本批同时取设备使能和状态、根端三种系统错误控制及 PME/CRS 的独立来源。按各词、版本、相对路径、精确行和性质实际重数。大小写、完整词均固定。

R 指定的 28 个宏为下表全部行。T 每个宏用有型条目登记原符号、精确源行、文字字面型与数值、角色、单位、相对起点或位序、题给槽宽、实际使用边及具体用处。偏移是配置字节，类型编码是去掉低四位后的原码，掩码作用于其所属输入。只要求指定的离散行。P.L500–709 为 struct pci_dev，L532 的 pcie_flags_reg 是 u16 缓存字段；P.L2563–2566、2572–2575 只给被注释的取缓存及右移文脉。X.L364–370、372–383、392–395 的角色/寄存器分派亦全在注释中。以它们解释题给角色门时记为普通源路径。题设中的 K、F、D、C、S、R0、H 分别是同一功能的一个候选快照里的能力号、能力 flags、Device Capabilities、Device Control、Device Status、Root Control、Root Capabilities。每个来自自己给定的位置，候选字出现不证明入口曾读该字。

| R 原行 | 宏名 | 源码整数字面量 | 类型化用途 | P2 槽 | 含尾行短签 |
| --- | --- | --- | --- | --- | --- |
| L209 | PCI_CAP_LIST_ID | 0 | K 起点 p+0 | 普通定位 | 9912d3d9e0af |
| L225 | PCI_CAP_ID_EXP | 0x10 | L01 传统能力号 | Q01 | 95506c036354 |
| L473 | PCI_EXP_FLAGS | 0x02 | F 槽 p+2 | 普通定位 | 3b0803b3e564 |
| L475 | PCI_EXP_FLAGS_TYPE | 0x00f0 | L02 F 类型掩码 | Q02 | a60142073d6f |
| L478 | PCI_EXP_TYPE_ROOT_PORT | 0x4 | L08 根端口码 | Q03 | 213566dcd5fa |
| L484 | PCI_EXP_TYPE_RC_EC | 0xa | L08 根复合体事件收集器码 | Q04 | 47d815277022 |
| L487 | PCI_EXP_DEVCAP | 0x04 | D 槽 p+4 | 普通定位 | 70886ad0fea8 |
| L496 | PCI_EXP_DEVCAP_RBER | 0x00008000 | L03 D 的角色报告能力位 | Q05 | 0f21e694c927 |
| L500 | PCI_EXP_DEVCTL | 0x08 | C 槽 p+8 | 普通定位 | 2557c863e66f |
| L501 | PCI_EXP_DEVCTL_CERE | 0x0001 | L04 C 的可纠正报告使能 | Q06 | 03cd8ed3c1a1 |
| L502 | PCI_EXP_DEVCTL_NFERE | 0x0002 | L04 C 的非致命报告使能 | Q07 | c9c4c84ce04e |
| L503 | PCI_EXP_DEVCTL_FERE | 0x0004 | L04 C 的致命报告使能 | Q08 | 316ceb3e58e6 |
| L504 | PCI_EXP_DEVCTL_URRE | 0x0008 | L04 C 的不支持请求报告使能 | Q09 | 918965c6119b |
| L525 | PCI_EXP_DEVSTA | 0x0a | S 槽 p+10 | 普通定位 | 457bf50811ee |
| L526 | PCI_EXP_DEVSTA_CED | 0x0001 | L05 S 的可纠正检测状态 | Q10 | 51c20db79387 |
| L527 | PCI_EXP_DEVSTA_NFED | 0x0002 | L05 S 的非致命检测状态 | Q11 | 12edcd0aac2a |
| L528 | PCI_EXP_DEVSTA_FED | 0x0004 | L05 S 的致命检测状态 | Q12 | 1cc5b8e18326 |
| L529 | PCI_EXP_DEVSTA_URD | 0x0008 | L05 S 的不支持请求检测状态 | Q13 | ee8239fe0a6d |
| L530 | PCI_EXP_DEVSTA_AUXPD | 0x0010 | L06 辅助电源检测 | Q14 | 2850d844fe48 |
| L531 | PCI_EXP_DEVSTA_TRPND | 0x0020 | L06 尚有事务 | Q15 | b0f9bad6d23a |
| L631 | PCI_EXP_RTCTL | 0x1c | R0 槽 p+28 | 普通定位 | a12d7827a9f2 |
| L632 | PCI_EXP_RTCTL_SECEE | 0x0001 | L09 根端可纠正系统错误控制 | Q16 | cf0c4ddb12ae |
| L633 | PCI_EXP_RTCTL_SENFEE | 0x0002 | L09 根端非致命系统错误控制 | Q17 | 2fea50e9c8be |
| L634 | PCI_EXP_RTCTL_SEFEE | 0x0004 | L09 根端致命系统错误控制 | Q18 | 8cc782d34e63 |
| L635 | PCI_EXP_RTCTL_PMEIE | 0x0008 | L10 PME 中断使能 | Q19 | b0d5b34d4dfb |
| L636 | PCI_EXP_RTCTL_CRSSVE | 0x0010 | L10 CRS 软件可见使能 | Q20 | 550def967141 |
| L637 | PCI_EXP_RTCAP | 0x1e | H 槽 p+30 | 普通定位 | db27d58efd40 |
| L638 | PCI_EXP_RTCAP_CRSVIS | 0x0001 | L11 H 的 CRS 软件可见能力位 | Q21 | f096ad28364b |

上表 21 个 Q 槽各取 R 所列行的单一完整宏定义，属于 1–5 行定义体内逐字窗；E 原样保留缩进、注释及行尾，在 T 分别落实用途。其他七个精确定位仍须有型，不计正式引用。旧 R242 补正、旧 39 宏核对和新 P2 分三账，M/T/A/B/D/E 的新正式槽分布为 0/0/0/0/0/21，逐槽实字节及正式类别都通过才可报 21/21/0。普通说明、头件声明、源码注释以及旧槽不能垫数。

## 16 个给定快照

每个数是十六进制普通整数，缺表示未给，初值零与缺席有别。p 是本案传统能力给定起点，p、K、F、D、C、S、R0、H 各列物理坐标独立。K 为 p+0 的 u8，F 为 p+2 的 u16，D 为 p+4 的 u32，C 与 S 为 p+8 与 p+10 的 u16，R0 与 H 为 p+28 与 p+30 的 u16，以上偏移均十进制。表末是每图 13 格中的有值格数，事件数与有值数相同。

| 案 | p | K | F | D | C | S | R0 | H | 有值 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| V01 | 40 | 缺 | 0041 | 8000 | 000f | 003f | 001f | 0001 | 0 |
| V02 | 40 | 11 | 0042 | 8000 | 000f | 003f | 001f | 0001 | 1 |
| V03 | 40 | 10 | 0001 | 0000 | 0000 | 0000 | 001f | 0001 | 8 |
| V04 | 40 | 10 | 0042 | 8000 | 0005 | 003a | 001b | 0001 | 13 |
| V05 | 40 | 10 | 00a1 | 0000 | 000f | 000f | 0017 | 0000 | 13 |
| V06 | 40 | 10 | 0041 | 8000 | 0000 | 0007 | 0000 | 0001 | 13 |
| V07 | 80 | 10 | 0062 | 8000 | 700a | 8015 | 001f | 0001 | 8 |
| V08 | 40 | 10 | 缺 | 0000 | 0002 | 0002 | 001f | 0001 | 6 |
| V09 | 40 | 10 | 00a2 | 缺 | 0000 | 0000 | 0008 | 0000 | 12 |
| V10 | 40 | 10 | 0041 | 8000 | 缺 | 0029 | 0015 | 0001 | 10 |
| V11 | 40 | 10 | 00a2 | 0000 | 0009 | 缺 | 0004 | 0000 | 9 |
| V12 | 80 | 10 | 0042 | 0000 | 000c | 000f | 缺 | 0001 | 9 |
| V13 | 40 | 10 | 0041 | 0000 | 0003 | 0033 | 0013 | 缺 | 11 |
| V14 | 40 | 10 | 0012 | 缺 | 缺 | 0010 | 0018 | 0001 | 5 |
| V15 | 40 | 10 | 00a1 | 80000000 | ffff | ffff | ffff | ffff | 13 |
| V16 | 60 | 10 | 0042 | 00008000 | 0008 | 0008 | 0008 | 0001 | 13 |

u4、u2 是题设值域标记，分别取 0–15、0–3。源字宽按上表保留。四元组按可纠正、非致命、致命、不支持请求排列，三元组只取前三类。bool 只表该输入位。每条有值边写一次 OUTPUT 事件，空数组、整数零、false 或全假元组均是有值。每条缺席边只记首停、没有输出事件。L13 的类号从 0 开始，只有 0、1、2 三个可能值。

A 从原字以掩码/位运算求值；B 独立从题给数按 1/2/4 字节小端拆列、按 byte 与位内整除余数提取，另算所有格，不读 A 的结果作输入。各图节点分别命名。下列每行的首候选是有向边的尾节点，输出是头节点；后续候选按列从左至右。逗号分隔候选，括号是该候选读到后的守卫。首个根输入缺、上游缺或守卫假立即停；先前成功消费仍记，未达项不伪读。对守卫假的当前项，标记已读、已核为假，和成功消费分列。无守卫值的失败保留 null。输出的位、槽/坐标、值、型及实际消费来源都从本案原列或本图本边得。L01 的 K 缺席时停，其他身份返回 OTHER。L08 的 false 是输出，在 L09–L11 核根角色守卫时可停。

| 边 | 候选（顺序） | 输出头 | 运算、来源及约束 | 输出类型 | 16 案有值数 |
| --- | --- | --- | --- | --- | --- |
| L01 | K | family | K=10h 为 EXP，其余 OTHER | enum | 15 |
| L02 | family(EXP), F | type | (F & 00f0h) >> 4 | u4 原码 | 13 |
| L03 | family(EXP), D | roleReporting | D bit15，不作为其他边的开关 | bool | 12 |
| L04 | family(EXP), C | enabled | C bits 0,1,2,3 | bool[4] | 12 |
| L05 | family(EXP), S | detected | S bits 0,1,2,3 | bool[4] | 13 |
| L06 | detected, S | extraStatus | 同一 S 的 bit4 辅助电源、bit5 尚有事务 | bool[2] | 13 |
| L07 | enabled, detected | pairCodes | 每类 2×检测+使能，0/1/2/3 单纯是题给组合编码 | u2[4] | 11 |
| L08 | type | rootRole | type 为 4 或 10（十进制） | bool | 13 |
| L09 | rootRole(true), R0 | rootSystem | R0 bits 0,1,2 | bool[3] | 9 |
| L10 | rootRole(true), R0 | rootOther | R0 bit3 PMEIE、bit4 CRSSVE | bool[2] | 9 |
| L11 | rootRole(true), H | visibleCap | H bit0 CRS 软件可见能力 | bool | 9 |
| L12 | visibleCap, rootOther | visiblePair | [H 能力，R0 的 CRS 使能]，从 rootOther 取第二项 | bool[2] | 8 |
| L13 | enabled, detected, rootSystem | coincident | 按序列同时有设备使能、检测和根端系统错误控制为真的前三类号 | list[u2] | 7 |

独审从两件成品反向走真实箭头及所有候选，包括 L06 重读同一 S、L12 含两个各自门控上游、L13 首停时后续未读。B 必有 13 个真实 DOT 箭头，每条各有 16 个可独立解析的 case 属性，逐条核方向及端点，禁止用旁注/平行摘要假代箭头。每图 208/144/64/144，合计 416/288/128/288，顺序为格/有值/缺席/事件。各图全量、分案、分边、规定样本及样本分案/分边均分别复算。每格重开候选值、坐标、型、可达与守卫、成功消费前缀、首停位置及原因、未读后缀、输出型值和坐标、实际事件。真实未达的候选保留原有型来源，实际消费清单只列已消费者。

样本 V04、V07、V12、V16 在每图共 52 格，两图合计 104 格；每图 52/43/9/43。V04 虽三类求交为空仍发 OUTPUT；V07 端口类型 6，根字虽给也停在角色守卫；V12 根控缺，独立 H 为真，L12 先读到 H 再停；V16 两个第四位分别为真且 PMEIE 为真，前三类交集仍是空数组。以下是样本 L01→L13 的准值，全量可由原表复算。

| 案 | 依次 13 格有型准值（null 表示缺） |
| --- | --- |
| V04 | ["EXP",4,true,[true,false,true,false],[false,true,false,true],[true,true],[1,2,1,2],true,[true,true,false],[true,true],true,[true,true],[]] |
| V07 | ["EXP",6,true,[false,true,false,true],[true,false,true,false],[true,false],[2,1,2,1],false,null,null,null,null,null] |
| V12 | ["EXP",4,false,[false,false,true,true],[true,true,true,true],[false,false],[2,2,3,3],true,null,null,true,null,null] |
| V16 | ["EXP",4,true,[false,false,false,true],[false,false,false,true],[false,false],[0,0,0,3],true,[false,false,false],[true,false],true,[true,false],[]] |

V05 同时涵盖根端角色 a、CRS 能力 false 且使能 true、三类交集非空；V15 仅 D 的最高位为一，RBER 为 false，其他给定字的题外位不改命名字段。V08 未给 F，设备两字及其组合仍可取。V10、V11 分别只缺 C 或 S。逐案保留这些来源差异。以上仅是设计验收基数，实际计算和签署属后继实派作者与独审。

## 两次文档退回与两个 D00 集合

以下四项分别签。执行者可补证，原审判词、冻结字节和签时保留原状。244 独审从实际已签补件和原发生处独立复算，逐项给 OPEN/CLOSED、必要成员真假、决定性的物理窗、原值、新值、签人及当次签时。任一必要原值、原门、可复开的签时或独立复算缺失，该项仍 OPEN。D00-244 单列当期文档，技术待证不进入任一文档集合。

**R242-01。** 原首退为 242 独审封存的 R242-01-first-review.json（RET242，e0c6349f0557，L2–13、66–76，署时 2026-12-27T15:14:37.897073+08:00）。回 C312.L163/184/235、工作令 L543、协议 P2 L28，与 I242.L120–149/608/610/662、I243.L104–141 对照。执行 5df11af3e106 的 kernel-fat32-fsinfo-views-242 原目录下的六件对应 M242/T242/A242/B242/D242/E242。D243.L23–249 的 source_versions 各给不可变版本、仓库相对路径或原封存文件名、Blob、五数。下文的旧窗均按该直接定位再开原物；实派席在本窗回到相应批号、作者/独审原目录的具名原笔。AD242、K242 固定在 06253f424db5，I242 即其上述完整内嵌。

Q17 为 mykernel/fs/fat/namei_vfat.c 的 vfat_fill_super 定义 L297–300 内 L299，支持函数实际调用，含尾 27db136c82e7。Q18 为 mykernel/fs/fat/myos_fat32.c 的 FAT32_fs_type 对象 L499–505，L501–503 三项成员初值 f6245b6a45a9，保留 CRLF。原对象以已定义类型给文件系统名称、标志和 read_super 回调，保留普通路径命题。回 D243.L981 与 I243.L110–127 的 18 槽及 E242 原围栏、T242 原用途逐一重数。物理 18、逐字相同 18、正式 17、普通 1；旧作者 P6 18/18/0、独审 18/17/1，六件旧物理和旧正式均只在 E 有 18 和 17。若主张新正式证据，另给支持同一命题的合规 1–5 行定义体及现行规范，另署证据时间，不追改原 Q18 资格。

D243.L982 的 51 处（行签 63b1b6d32a60）逐项解回原件真实物理字节，分别保留原键、原型、原有序值、原实际签人、原任务号、原签时及这处的用途、来源窗与含尾签。下表是完整原发生范围；每个小窗是独立验收项。旧有直接签值可按原文件和键指针一次索引，244 签自己的核实结果。

| 原件 | 各独立原物理行 | 发生数 | 用途 |
| --- | --- | --- | --- |
| M242 | 151、152、172、178、183、187、191 | 7 | 交付的逐件计数、索引、汇总、签尾 |
| T242 | 105、106、137、189、209、210、212 | 7 | 两个源窗、原路径陈述、Q17/Q18 使用、尾签 |
| E242 | 49、70、79、315、317、319、321、324-326、330 | 9 | 原引/标签、Q18 引用映射、P6 与签尾 |
| ASC242 | 27-31、32-39、1007、1016 | 4 | 原作者 selfcheck.json 的自检及有型汇总 |
| HB242 | 17、18 | 2 | 原作者 author-handback.json 的交付数与 P6 |
| STOP242 | 87 | 1 | 原作者 author-stop.json 的停笔 P6 及真实签时 |
| RET242 | 13、66-75、76 | 3 | R242-01-first-review.json 的原 finding、重开要求和原尾 |
| I242 | 5、120、122、143、145-149、608、610、662 | 8 | 原独审分类、判词、六列与具名签 |
| AD242 | 25、60、61、76、78 | 5 | X18 原采纳的问题、判词、汇总和再查 |
| K242 | 27、62、63、79 | 4 | X18 同轮检查点的问题、汇总和待查 |
| D242 | 866 | 1 | 同号旧说明，分开记录原义 |

再按 D243.L983 的同义/变体搜索覆盖冻结六件、自检、交回、停笔、RET/I/AD/K 及两笔 242 正式回执 8114259119、8115126541，单列未发生处和同词异义。以下四个原值及一个签时是 I243.L130–141 认定未齐的部分；不能直接承接 L982 所称 original_value 或 original_signature。值签对原有键序 UTF-8 紧凑 JSON 取短 12，物理窗签含行尾。

1. E242.L70，Blob b91310349216，行签 f486e7812184。/consumption_index/quotes/Q18 的原值为 15 键映射，紧凑 JSON 4554 字节、f8cb1560daa0。原键有序为 T_use、T_sign、T_tail、T_tail_sha256_short12、exact、definition、type_or_use、origin_line_sha256_short12、source_revision、claim、typed_value、source_link、source_path、definition_symbol、actually_consumed_graph_ranges；T_use 内含 T242.L106 的完整原用途，T_sign 内含 T 的签名映射，末键含双图格、实际消费及坐标。typed_value 这一子映射只有 kind=FAT32、callback=read_super、callee=read_fat32_superblock，单值签 465bdd81ddbd。244 将整映射作为原值，保留数组序、嵌入值及 null，并验证完整键值等同直接原物；D243.L981 的 E_use 可对照。原签 EXEC-102／01a2b626-4a23-7f73-85c6-e1a08bb4b93e，2026-12-27T14:47:29.948774+08:00。该发生处证明 E 如何消费 T 与两个图并记录普通途径。
2. RET242.L13，行签 6c3990140106。/finding 的原字符串为「Q18 的三个成员赋值在文件作用域 FAT32_fs_type 对象的聚合初始化器中。M.L499 以已定义的 fs_type_s 创建对象，M.L501–503 支持注册名称和回调目标。此处没有结构类型定义、函数体或宏定义。C312.L184 指定这一普通路径证据，L163/L235 同时要求正式 P2 与逐槽计数。E242.L321 和 M、E 自检把它列入 18/18/0，未解决该形式冲突。」。原字符串 414 个 UTF-8 字节，JSON 值签 ae2a6e1b86ea；D243 写入值签 88858220d817。此处给出原首退的完整依据和资格冲突。原签 REVIEW-242／01a2b649-8c17-7002-baba-86b5e82018f4，2026-12-27T15:14:37.897073+08:00。
3. AD242.L25，Blob 88e127c54bf8，含尾 18498c94306d。/open_questions/0 原字符串是「R242-01 的 Q18 路径证据正式分类与两套计数待补，D00-242 OPEN。」，原值签 e995f53d493a；D243 所填「Q18」签 3cb2061e4e43。它记录采纳后待补的分类、两套计数及 D00-242 原态。原头日期 2026-12-27，X18 采纳时间 15:22:55.967075+08:00，主线三件实读回执 15:45:44+08:00。采纳、发表回读、内嵌独审末签各记自己的时点。
4. K242.L27，Blob 9c895739edde，含尾 18498c94306d。/open_questions/0 原字符串同为「R242-01 的 Q18 路径证据正式分类与两套计数待补，D00-242 OPEN。」，原值签 e995f53d493a；D243 填值签 3cb2061e4e43。独立重开 K，此处是检查点的待续条件。X18／01a2b338-7bf8-76d3-a879-b443818f3c16，原头日期 2026-12-27（仅日期），同轮发表回读 15:45:44+08:00。保留日精度，不挪用 AD 的采纳秒数为 K 署时。
5. STOP242.L87 /P6 的原字符串 18/18/0，含尾 524c86877658；同一 author-stop.json 末段 L113 /signed_at 的原字符串 2026-12-27T14:56:14+08:00，含尾 38b791b8b636。原件短签 6d01f7e1e05c，签人同 EXEC-102。原冻结 P6 是作者对外停笔所陈口径。244 在对应行写出真实原签时和再次取证时点，替换 D243 在签名第三项所给的说明文字。

R242-01 的 18 槽、上述 51 处每个实际原值/签时、同义检索、旧/新计数、Q17/Q18 的各自证据种类须齐。作者把补证落实到 D 与 T，E、M 按各自签时从此前真实签件复取；独审分别从原件和补证双向解回，再签该项。**D00-242** 原作者候选为空，D242.L440/442；I242.L149/608/610、I243.L141/461/466 证审后唯一成员 R242-01，原成员闭合布尔 false。原 D242 由 EXEC-102 于 14:45:57.292713+08:00 实签（L1004）；I242 于 15:21:24.560323+08:00 署（L662），I243 的再判在 L141（f2d452e2e1be），16:41:46.210754+08:00 署（L526）。独审另列成员 ID、原集合、实闭布尔及决定；仅原成员实闭才能判 CLOSED。

**R243-01。** 243 独审首退载于 243 独审 selfcheck.json L13089–13188 的 /R243-01_first_review，17 键原对象短签 910f24eff91c，上海 2026-12-27T16:32:00.091344+08:00，身份同 I243。核 I243.L144–150/463/466/526，折回 C313.L117（be604ddef028）原要求，R 为 time@a039d9803ade 的 pci_regs.h，固定提交的作者及提交者时间均为 2026-04-19T22:12:39+08:00；这与 12 月的落签是各自的时间来源。T243 为 248f7d64c185 的已签正文，EXEC-103 于 2026-12-27T16:12:22.823341+08:00 签，末行 L185，f298a8eff2c6。普通索引 L101（aba349979088）的 /ordinary_source_positions/register_macros/R/233 与 /ordinary_source_positions/register_macros/R/312（末级均为字符串键） 原值分别是字符串 PCI_CAP_SIZEOF 和 PCI_MSI_RFU，各完整词在 T 只出现此一次。核 T243.L50/101/113/117/127 真实窗口、原键、原上下文、真实签时；与旧 E 的二十个正式槽分列。

| R 原行 / 含尾签 | 原定义、型值、单位 | 补证须落入的具体用途 |
| --- | --- | --- |
| L233 / 4027cf4ec16c | PCI_CAP_SIZEOF，整数 4，字节数 | 公共传统能力头以 p 为起点，长度 4，范围 [p,p+4)。列出公共起点、边界及与后接字段的关系，区别于 R.L334 的 12 字节 MSI-X 寄存器组、L337 的 16 字节表项及 L338–341 的四字节间隔。 |
| L312 / 9c0d575e5907 | PCI_MSI_RFU，整数 3，从 MSI 能力起点 p 起的字节偏移 | p+3 是 flags 剩余部分的位置；L306 的完整 Message Control 从 p+2 起按 u16 取。保留 rest of capability flags 原注释的作用域。缺独立原值时只记位置。MSI-X 向量控制在表项自己的 z+12，另有来源。 |

244 D/T 逐个复开 R.L209、214、226、231–233、306–320、323–342 的 39 个实定义或别名，另记空行/注释（335/336）。每项给原名、原始字面或别名、解析整数或目标/目标值、精确槽语义、单位和基底、适用布局、有型消费键与固定使用原行/物理窗，区分数值相同的不同对象。含 L333 的弃用别名须走到 L331。逐项重开 T 原用途及 E 相关逐字窗；其余 37 个也须有实际校验。补签给两个漏项各自的原值、原签时、两种用途和本批真实消费签时。E、M 重开已签补证。独审从新旧签件验证全部 39 项、两项在原 T 的实况和补证的有型用途，以及旧 20 个正式引用/两图 416 格原结论，才单签 R243-01。若仍只给宏名、整页链接或未绑定的整数，继续 OPEN。

**D00-243。** D243.L488–490 的原作者候选 []；I243.L150/463/466 的正式文档集合唯一成员 R243-01，闭合布尔 false，OPEN。D243 的作者原签在 L986，2026-12-27T16:12:02.604530+08:00。原独审 I243.L150（5c5eac517499）在 16:41:46.210754+08:00 签定当期集合。按旧审与实际补证另签集合，R243-01 实闭才可签 D00-243 CLOSED。242 与 243 两个集合分别取各自原始成员，243 原先携带的 R242-01 不归入 D00-243。244 作者冻结仍保持两原项开放，独审可根据两份实际补证分别作不同判词。

## 历史原账与本批实比

根目录为 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/。前述 D243.L23–249 的 227 个 source_versions 给出每个别名的原始路径、不可变提交或具名首笔、Blob 及短签；有嵌入时还给独立件与外层的真实位置。D243 路径、版本、六件行数和尾签见本合同原件表。下列大表只作直接原物定位；244 每个消费点保存实际原值或无损可解的“路径/固定版本/精窗/键/类型/值签/含尾窗签”，并当次验证。图的定义、实际使用、原签和后来判词各有各的窗。每个新签件各列自己实用的旧原物，结论出自本次复核。避免把旧聚合 JSON 或多代整篇文字嵌进新签件。缺键、空、false、0、数组和映射的顺序按当时签件保留。

| 原账 | 直取方法与核对量 |
| --- | --- |
| 230 个限定 ID | I243.L234–463 每行六原列，末签 L526，四数 L466。保持签词原句、旧处置、前一/再前一具名判词、来源窗/行签与初发位置。前 228 行按 j=0..227 对 I242.L(381+j)、AD242.L(466+j)、D243.L(496+j)。最末两行分别追作者 FIRST243 与独审首退原笔；R242-01 在 I243.L461。每行另给 244 实际处置，按新旧确切身份重数。 |
| 70 份初发 D（174–243） | C311 在 286e07656387 的 agent-workspace/lead/MYOS2-LEAD-002/311-kernel-pcie-power-budget-records-contract.md，L201–267 直给 174–240 的目录/提交/签。241/242 分别为 3dbc6507b24f 的 kernel-pcie-power-budget-records-241 与 5df11af3e106 的 kernel-fat32-fsinfo-views-242，均取原 deferred-findings.yaml。前 69 件名册 D243.L725–793，各自取初发原件，逐个核 450 早期历史字段、140 后期头、105 尾签。第 70 件 D243.L7–16 另有十个显式头（含 subscription，未给 sole_publisher），L986 八个尾签字段（含 subscription）。逐时代保留实际在位/缺席键、精度、原作者与路由。 |
| 93 个技术根 | C311.L273–362 直给前 90 根。D241.L937–957、D242.L887–907、D243.L954–974 的 /new_technical_gap 给最后三根。D243.L795–886 每个先前限定 ID 给 root 及 fields 的原指针、物理窗、型、值签和行签，并给 criteria_order。243 首登 U243-first-record.json（9b2b685e07c7）L2–7984 的首二十键与 D243 原根同序同型同值，五个原序判据为 scope、authorization_needed、evidence_needed、reopen_when、related_prior_scope。93 根直属原字段共 1248（816 字符串、81 映射、219 布尔、99 数组、33 整数），原序判据 324 项。逐项从初发原窗解出原值、旧阻断与重开条件。 |
| 28 期冻结、审后（216–243） | 216–240 当期审件窗及末签在 C311.L370–394。D243.L888–914、I243.L167–193 给前 27 期的实际冻结、独审及直达原行。243 原冻 D243.L483–490、末签 L986，独审 I243.L7/466/526。原四数、签人、签时与各原行签分别列。217 原 AD217.L189 为首次 G00 早于实读末段，218 原 AD218.L214 为实读后 G00，保留原序。 |
| 44 组冻结图 | C311.L400–437 对 223–240 原图及 224 补 223 两图，241、242 的 A/B 直接路径取 D243./source_versions，原格与末签由 D243.L917 的 groups 定位。回原件逐格核候选实读、方向、物理与逻辑边、输出终点、值/事件、坐标和样本。原 42 组 5206 实格、1470 原样本。加 243 两组 416/104 后为 5622 个实格、1574 个原样本。243 A 定义 L30–42、格 L45–267，B 真实箭头及 case L33–266，各自末签 L268。224 补 223 B 的 L1_R223/L4_R223 保留对应的逻辑边及初次修正。旧期有单格多个事件，按原规则分别还原总/分案/分边/样本四数。 |
| 40 份已签后的样本消费 | 236–242 的 FIRST/D/T/E/M 直接路径、签时、样本原格、键和发生窗从 D243.L918–919 找到原笔，原期 420/390/360/360/360/390/390 合计 2670。243 在 FIRST243.L96–7983、D243.L973/975（根保留与 D 自身再次消费各核其用）、T243.L100、E243.L52、M243.L174，各签独立重开两图、每签 104 次，共 520。八批五署名位置合计 3190 次。每个消费点回原图坐标、值及当时原签；当前独立比较随后另作。 |
| 旧退回及判闭 | D243.L921–953、I243.L223/225，C313.L220 与 C311 的直接索引。R231-01；R232-01 的 27/27/16/30 及 R232-02；R233-01 的 1518=1484+34 与 28 个补窗；R234-01 五签；R236-01；R237-01 的 45 处/12 版本/42 列/35 欠精窗/9 欠版本及十六引文，R237-02 的 C307 空 L320、正 L321 和 D236.L441–461；R239-01 的图提前编号、88 门/299 项与首二十键，R239-02 的十九槽原 E/T 与新补。R241-01 的 222 初发四原键及六处实签，R241-02 的 78 个 DISTINCT 逐门实差及 12 个 RELATED 集合外原证，各追 D242.L908–1003 与 I242.L151–265/605–606。逐个回首退、原补、具名判闭、原范围和各签。D00-232/233/234/236/237 CLOSED，235/238/240 EMPTY，239、241 的先开后闭，242、243 当期开放分开记。 |

授权观察行　若要归属到一次真实普通诊断，需 Owner 另授特定构建、同一 PCI 功能、同一能力定位和一次有序读取及实际直接消费者的只读原证。需有功能标识、传统 0x10 与基址、每个实际取得字的偏移/宽度/原始字节和先后、该版本/端口角色来源及其采用路径。按所主张字段收证：D、C、S 解释各自能力/使能/状态；根端主张另取同一角色 F 与各自 R0、H 并见同一次消费。若主张设备报告或根端事件的实际生成、传递或接收，普通寄存器快照也不构成这条证据。此轮只做给定字段的静态比较。

逐门比较行　作者对 93 个初发门的 324 项有序判据逐条比较上行观察门，在图回读以后、任何本期新技术编号之前署比较原笔。每项给初发限定 ID、原根物理路径/版本/行、原键和值/类型、原证取得条件、能共用以及不能替代的上下文、本题给出的或缺失的同功能/同时点/端口角色/寄存器原数/实际消费者和两个阻断。每门结合该门具体对象独立给等价/相关/独立及实差和理由。尤其核 182 设备分派、217 配置头、222 坐标、232 根操作、234 扩展头、238 电源状态、239 Device Control 的不同位、240 插槽指示、241 扩展预算和 243 MSI/MSI-X 控制与实际向量。逐一说明共有观测是否足以取代旧的条件。其余各门同样逐原判据取证。分类数量由实比较产生；不能用“其余均不同”、名字、前席分类或不可解的摘要代替具体差异。

首次登记行　先各自冻结 A、B，二者的全文件都不得提前写本期拟新增技术号。在另次工具调用重新打开两图实物、全格和规定的四案 104 格、原签/末签及真实返回，才署本批逐门比较。若原观察门完全同义则复用、有据零新增；仅旧门无法完整涵盖且确有差异才在发现者原处首次署名登记最多一个技术门。首笔给原生身份及轮、实际时点、型别/原值、授权与取证、原序判据、两个阻断、重开条件、实际比较、所引图原物及署时。首次决定或复用、D、T、E、M 五次各自在签前对两图实取四案样本，104 格/次、共 520 次，分别记录本签的真实取证时点/原生定位。五次只是消费量，不能把同一次复制记成五次独立取数。D、T、E、M 依序签；上一签的完整正文、原签、值与行可直达。Owner 原令、授权、逐门比较、首登要求各在本合同独立唯一定位行，按实际出版版记录原行和含尾签。244 作者冻结在两原文档都待判下，复用为 135/2/93/230 或实增一门为 135/2/94/231。244 独审方能以确切原证更新两个原项及各自集合。

## 六件成果与各门回读

244 唯一结果目录 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-reporting-fields-244/。下列六件都以作者真实规范身份、原生任务 UUID、可见模型/档位、UNATTESTED、上海实签时间及实际原物落款。逐件有 task_id、track_id、followup_id、record_type、produced_by、model_per_owner、date、base_snapshot、evidence_class、status、open_questions、inputs_read、source_versions、source_ranges、本件有型消费索引和末签。各件只列本件实用来源；重开原件后同时记定义、精确使用、导航、签名时点，位于不同位置时分窗。

| 原文件 | 实际验收 |
| --- | --- |
| facts-and-boundaries.yaml | A 独签，题给原列、13 条有向定义、16×13 格源坐标、逐格守卫、原输出及分计。 |
| kernel-pcie-reporting-fields-paths.dot | B 独签，另命名节点、定宽小端字节和除法复算，物理箭头及 208 个各带坐标的 case 属性，可直接解析。 |
| deferred-findings.yaml | D 登录原冻结、逐笔技术与文档，重开历史原根、样本和退回原笔、当期实际首登/复用、两项补证与两个独立待判集合。 |
| kernel-pcie-reporting-fields.md | T 按 28 宏逐项明列有型用途、16 案与 13 边，全量准值/实算对照、Q 槽和普通注释出处、R242 与 R243 的原值/原签和本件补证。T 签时 E 尚未签。 |
| evidence.md | E 首部重开两个已签图的真实摘要、格窗、末行与四样本；逐槽对已签 T 的实际使用行、原键、实值、签时与 21 个正式定义体原字节。另列旧门及题外路径。 |
| MANIFEST.md | M 最后重开其他五个成品全字节及各自末签，核 Blob/五数、逐件 P6、原样本、两退回的补证。按完成后实物重算各处汇总和署时，记录首次 G00、当时 P13、另次真实 G04。 |

G00　每席先独立按实际现行版读 28 项 13 段（16 项项目规范，工作令 L1–610、MA 1.1-r10.359 共用全文及 Mne 局部等），取各段原生完整返回、另次确认至末段，再重开 314、同轮 AD243 含独审全文、K243。压缩恢复首操作只读核本人进度、最后完整返回、实际断点、最新 Owner 后决，单独返回。只有正式实派作者在这些条件满足后本人首次 G00。核 243 原作者停笔、在途、占锁、243 三件同轮 G04、当前完整 refs/remotes/origin/time、refs/remotes/origin/master、refs/remotes/origin/agent/MYOS2-LEAD-002、refs/remotes/origin/claude/dazzling-cori-q0dnyt 的 ref 与提交。执行唯一前父为 248f7d64c185，2788 旧项原路径/对象/模式/类型全同，六件全缺。PR16/17 本文及 issue 正文、issue 评论、行评、reviews 均不带 since 翻至空页，逐条保存 id/body/created_at/updated_at、UTF-16 正文长度、指纹、指定评论及唯一正/全缺负。三件读回前的 243 数额不能充当 244 首门基线。

G01　读取三份启动原句。agent-workspace/conventions.md 在 265f8a5a04cd 的 L6（35a326e1d050）；agent-workspace/tasks/00-gpt-task-protocol-v2.md 在 06253f424db5 的 L22（face5cd8d85d）；agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md 同版 L74（5b7332ae86e9），原文为“GitHub暂态异常不因一次失败直接停工；先核远端是否已写成，再按63号间隔重试，通常首次加三次。保持expected-head/force=false；未知并行写入不覆盖。记录实际重试和回读结果，不能把工具缺失推断成没有仓库权限。”从实际基线取逐字原句，保留六件的真实 read_channel。mykernel/scripts/options_flags.cmake 完整 2658/84/0/87/67d64e8ae02f，末行无 LF，CMAKE_C_FLAGS 文脉 L57–70，赋值 L58。time 和直接 master 的 L41 对历史 L40（Blob 6019436417ad/69f129d529fe，行签 cbbe2a0a6613/c507a180ec1d）。mykernel/debug/panic.c 两版 L79（Blob 2e9d5b195559/a66882bf491d，行签 fbc05cdd7f27/274d8814828a）。两个金丝雀各核当前、历史的命中和交叉缺席 1/1/0/0，列三版完整 ref/提交、原始字节和真实来源。固定源码和给定原值仅支持阶段 2。

G02/G03　按两图→另次重开→逐门实比→首登或复用→D→T→E→M 的真实顺序签证。每次从成品反向提取全部图值、候选、行坐标、原签与各汇总，与独立模型和所有派生汇总逐项对照。正反源笔、签时、旧原值与新判断分别保存。P1 逐件查私径、凭据及连续长摘要。P2 只计合规逐字窗，P3/P4 给分支与三条启动原文、读取通道和配置，P5 列实际外部技术断言，P6 逐件从最终文本实计。M 的 read_channel、branch_canary_quotes、startup_selfcheck_quote、symbols_referenced、self_check.verified_claims / quotes_reconfirmed / downgraded_to_inferred 逐字段可验。P7 未结、P8 旧签、P9 选核 1/2/3/4/5/7/8/9/11/13，另将 6/10/12 的外部断言、源码差分及六个普通新增文件按实计。P10 类型、P11 第一波导航、P12 实际能力边界、P13 本席实际可见型号/档位、原生六类用量、峰值和窗口。完整本地 P9、项目及脚本、预处理/编译/链接、Graphviz、VM/实机、真实 I/O、安全测试、密码分析均 NOT_RUN。

G04　X18 单写，核 expected-head、force=false 单父快进、全旧树逐对象不变、只增六个普通文件；候选、活动与固定提交 Contents、API Blob 和必要的活动/固定原始大件实字节逐一核。PR17 作者回执完整且标记唯一。写后状态不明先读远端原据，证实未写且具条件方依 Retry-After 或 63 号 10/20/40 秒退避，保留各次响应与真实恢复。作者本人另次 G04 并具名停笔，独审才接单。独审独立复算并分别签技术、正式、两单项、两集合和新期 D00。X18 采纳后将裁定、后继合同和检查点三件同轮发表、独立真实回读，才计一批。

243 同轮前基线 839 正、2734 负。拟新增 243 的 INDEPENDENT_REVIEW、PASS_BOUNDED_SOURCE_MODEL、RETURN_DOCUMENTATION、DOCUMENTATION_RETURN_R243_01 与 244 的 TASK_RELEASE，共五个。另核 85 个负项：243 的 PASS_PENDING_LOCAL、两种 HOLD 和四个假关闭，244 的派任、正式、独审、技术/正式判词、两种 HOLD 以及同四个假关闭，另有 EXEC-39 至 EXEC-104 各自对 244 的 FORMAL_DELIVERY。正负集合与旧正逐项比对；242 的原回执不重发。244 无暂停正项，243 的作者交付已由其本人另次 G04。

## 设计实读与落签

28 项 13 段已分别实读并确认。下表给原始阅读条目、物理窗、原件短签及本席完整返回序号。读账短签 570626820247。

| 项 | 原件 | 实读行 | 短签 | 原生返回 |
| --- | --- | --- | --- | --- |
| 1 | 00-work-order.md | 1–610 | 199d80aca4e3 | 29/34/39 |
| 2 | README.md | 1–52 | 3eacc59b473a | 39/44 |
| 3 | conventions.md | 1–63 | 78cf52c177ed | 44 |
| 4 | 00-gpt-task-protocol-v2.md | 1–117 | 3a38f239f4a8 | 44 |
| 5 | 18-deferred-findings-and-resume.md | 1–108 | 87611ad53e68 | 44 |
| 6 | 24-chatgpt-specialist-conversation-separation.md | 1–41 | 9fbdaf9a174b | 44/49 |
| 7 | 28-review-and-next-batch-same-turn.md | 1–45 | 3c4665950f27 | 49 |
| 8 | 63-github-write-retry-and-readback.md | 1–79 | a60f26834a71 | 49 |
| 9 | 79-work-package-sizing-and-pro-review.md | 1–68 | 4170527390d2 | 49 |
| 10 | 110-owner-communication-and-delivery-continuity.md | 1–58 | e2f8e1ad062d | 49 |
| 11 | 124-model-routing-and-pro-message-budget.md | 1–65 | 256e51a561a5 | 49 |
| 12 | 193-mainline-context-thresholds-and-model-availability.md | 1–68 | 94610f2cbccc | 49/54 |
| 13 | 194-owner-continuity-and-copyable-return.md | 1–140 | b48ecd092860 | 54 |
| 14 | 198-repository-first-compact-relay.md | 1–59 | 078c013e797e | 54 |
| 15 | 210-mainline-c11-recovery-and-context-thresholds.md | 1–67 | 15df133f06ce | 54/59 |
| 16 | 223-mainline-c12-recovery-and-context-thresholds.md | 1–122 | 5663f6a293fe | 59 |
| 17 | 49-common-guidance-1.1-r10.359-release.md | 1–17 | 747381e11a89 | 59 |
| 18 | 04-pack.md | 1–35 | d93ef66c34dc | 59/64 |
| 19 | 05-distribution.md | 1–33 | 2895ff5b585b | 64 |
| 20 | behavior-guidance-entry.md | 1–49 | b6f90a7ded46 | 64 |
| 21 | model-registry.md | 1–94 | d028276fd654 | 64/69 |
| 22 | README.md | 1–44 | 6470d9888f7e | 69 |
| 23 | receive-mnemosyne-handoff.md | 1–86 | 27c9c8ae49f3 | 69 |
| 24 | human-approved-spec.md | 186–205 | 6565dda20b88 | 69 |
| 25 | project-research-display-name-registry-v0.1.md | 445–595 | 44623fc0b5cd | 69/74 |
| 26 | README.md | 1–19 | 2022395d8ee4 | 74 |
| 27 | README.md | 1–94 | 8a04c2610fe0 | 74 |
| 28 | FULL-RULES.md | 1–572 | c875594cc212 | 74/79/84/89 |

下表每一段已用本席完整原生工具输出与原件同窗逐字节比对，含行尾。三份已发表文件和已采纳独审全文均覆盖首尾。

| 原件 | 物理行 | 段短签 | 本席原生序号 | UTC / 原生行短签 |
| --- | --- | --- | --- | --- |
| C313 | 1–221 | 5909ed421a46 | 115 | 2026-12-27T08:44:35.721Z / 51af137e1e3b |
| C313 | 222–306 | 86b2e48c82ac | 120 | 2026-12-27T08:44:38.252Z / d12aea598ed3 |
| AD242 | 1–280 | 3fe553f7a681 | 125 | 2026-12-27T08:44:40.543Z / 7c6624d30894 |
| AD242 | 281–464 | 5f47e842fa33 | 130 | 2026-12-27T08:44:43.078Z / 1bf1fb822698 |
| AD242 | 465–662 | a3734b6f9bc5 | 135 | 2026-12-27T08:44:46.644Z / e30205e84ecf |
| AD242 | 663–747 | 832a7610ac92 | 140 | 2026-12-27T08:44:49.646Z / dc08b2a807c2 |
| K242 | 1–194 | 773324944695 | 145 | 2026-12-27T08:44:52.071Z / 4eef2053a3c2 |
| I243 | 1–175 | 930560032681 | 158 | 2026-12-27T08:45:04.988Z / 43207e5964de |
| I243 | 176–285 | 43485db2a272 | 163 | 2026-12-27T08:45:08.717Z / 5d0c08a4f64a |
| I243 | 286–405 | b47d7bcaa44d | 191 | 2026-12-27T08:48:00.862Z / 793e6356d913 |
| I243 | 406–526 | 22e30ef06799 | 196 | 2026-12-27T08:48:03.846Z / c2a0dc7d69ac |

P13 取本席签前原生序号 463，UTC 2026-12-27T09:01:37.693Z，含尾行短签 7ea1215a0dbc。六数依次为输入、缓存输入、缓存写入、输出、推理输出、合计。最近 194905/193047/0/548/353/195453，累计 8910388/8508024/0/39823/5126/8950211；最高单次输入 241256，窗口 258400。设计 P6 0/0/0。实际配置之外的认证 UNATTESTED，未发生后继派任或执行。

独立设计署名　MYOS2-LEAD-002-CODEX-DESIGN-244／01a2b6aa-e05f-7f32-a32c-866d27d81eca，原生轮 01a2b6aa-eac9-7091-ae45-9bfa1c96ecfa，gpt-6.2-astra / max，UNATTESTED，仅现有订阅。上海 2026-12-27T17:02:22.779873+08:00。
