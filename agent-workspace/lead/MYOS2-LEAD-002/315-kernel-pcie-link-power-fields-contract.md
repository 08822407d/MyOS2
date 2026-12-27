---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-PCIE-LINK-POWER-FIELDS-245
batch: 245
contract_number: 315
record_type: pcie_link_power_fields_contract
evidence_class: 固定源码、题给普通值、正式提交字节与具名原笔
phase: 2
status: final
produced_by: gpt-6.2-astra
designed_by: MYOS2-LEAD-002-CODEX-DESIGN-245
signed_by: MYOS2-LEAD-002-CODEX-DESIGN-245
designer_task_id: 01a2b6fb-afa0-77c3-bc32-9386e30e328b
designer_turn_id: 01a2b6fb-c377-75a3-838d-5661ab6943d6
client_model: gpt-6.2-astra
client_reasoning_effort: max
model_per_owner: gpt-6.2-astra / max
backend_attestation: UNATTESTED
subscription: existing_only
date: '2026-12-27T18:32:44.192060+08:00'
date_timezone: Asia/Shanghai
base_snapshot: refs/remotes/origin/time @ a039d9803ade
source_pin_short12: a039d9803ade
exec_parent_short12: 2e03e7f85cb8
previous_release_short12: 041d0332cc3b
adopted_review_sha256_short12: d77eb8a0ac11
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
- R244-01 与唯一成员集合 D00-244 仍分别待独审。
- 94 个已登技术门待证。链路两端的真实归属、读取、采用及状态转换需另授原证。
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/314-kernel-pcie-reporting-fields-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-MSI-MSIX-LAYOUTS-243-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-27-pci-msi-msix-layouts243-reviewed-pcie-reporting-fields244.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-reporting-fields-244/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-reporting-fields-244/kernel-pcie-reporting-fields.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-reporting-fields-244/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-reporting-fields-244/kernel-pcie-reporting-fields-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-reporting-fields-244/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-reporting-fields-244/evidence.md
- mykernel/include/uapi/asm-generic/pci_regs.h
- mykernel/include/linux/device/pci.h
- mykernel/drivers/pci/access.c
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
- agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
- agent-workspace/conventions.md
- agent-workspace/tasks/00-gpt-task-protocol-v2.md
- agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md
signed_input_register: 四件已读原文、六件 244 实物、各签原笔、下文 71 个初发路径及本席 28 项读账
---

# 315　PCIe 链路两端的 ASPM、时延与时钟请求字段

端点和根端口各有一份传统能力表。一次普通诊断需要分别标出哪个端支持 L0s/L1、哪个端的控制字选择了什么，以及两个时延字段分别描述谁。把两端能力比较后，仍须保留原始的两组选择。第 245 批把这几项放在同一个定宽快照中，给出可从两个配置起点反查的记录。实际的链路状态、时延和电源策略仍待另证。

## 工作依据与办理次序

Owner 原令定位行　X18 原处轮 01a2b5da-6da0-7641-858a-1e63906db850，原生序号 1395，上海 2026-12-27 12:55:20.772，原文「X17已归档。你继续推进10批次分析工作」。

工作令第 30、31 条和 Owner 五批核回、二十批交接的原令 01a277b3-3e3d-7212-8fe0-8889d75dea13 适用。X18 是唯一协调与串行发表人，gpt-6.3-astra / ultra，原生身份见头。阶段 2 仅固定文本及给定普通值。244 之前已回读三批。244 裁定、检查点与本合同经 X18 同轮正式发表并实际 G04 后为 4/5、4/20，245 可按原令正常派单。当前作者、独审均 UNASSIGNED，首 G00 NOT_TAKEN，首项 NOT_STARTED，目录 NOT_CREATED，业务写者 []。

245 裁定、246 合同及检查点三件回读后计 5/5、5/20，先封账、查最新后决、占锁与在途，再依同一十批令恢复 246–250。250 三件回读后停于 251 作者派出前，等 Owner 新令。245、250 的后继才立 FIVE_BATCH_HOLD。X18 自本代零起，C12=9、C13=1、X14=22、X15=10、X16=20、X17=20。若持续至 260、280 依令办理交接，300 或提前全完即止。实派作者 gpt-6.2-sol / max，独审及后继设计 gpt-6.2-astra / max，各自独立实例，只用现有订阅，后端 UNATTESTED。

## 第 244 批的固定原件

lead@041d0332cc3b 同轮实际发表 C314、AD243、K243。三件完整路径在 inputs_read 前三项，SHA-256 短签分别为 109a5090bddd、0419094cfe15、14ae472077ab，行数 346、611、196。AD243.L86–611 的 526 行逐字重开，具名独审 I243 原签 29ac49105174。244 六件取 exec@2e03e7f85cb8，唯一父 248f7d64c185。目录为 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-reporting-fields-244/。五数依次为字节、LF、CR、TAB、SHA-256 短 12，行窗含原行尾。

| 244 件 | 原文件 | Git Blob 短 12 | 五数 | 末行含尾签 |
| --- | --- | --- | --- | --- |
| M | MANIFEST.md | 10609485a2db | 66271 / 112 / 0 / 0 / 3fc482465d5d | 112 / 112 / 2a15779adba1 |
| T | kernel-pcie-reporting-fields.md | 7d610c6fd4df | 130694 / 240 / 0 / 0 / 817f18c67f8a | 240 / 240 / 8f25bebf7369 |
| A | facts-and-boundaries.yaml | 8b66e3b4472e | 286001 / 240 / 0 / 0 / 6b6668f1063d | 240 / 240 / 28cd2305494d |
| B | kernel-pcie-reporting-fields-paths.dot | c5dee10ef66b | 347876 / 282 / 0 / 0 / 1a1cccf93642 | 282 / 282 / 79f3640e5091 |
| D | deferred-findings.yaml | 7608a74ba5e8 | 3986414 / 1084 / 0 / 0 / 14ad5c389641 | 1084 / 1084 / 32d9b8c33f91 |
| E | evidence.md | 1df6472165d0 | 135543 / 282 / 0 / 62 / 8900d3ddd9f9 | 282 / 282 / be205bb7d327 |

EXEC-104 本人 G00 于 17:12:04。冻结六件共 4,952,799 字节。2788 个旧非树项按路径、模式、类型与对象均保留，仅增六件至 2794。本席对冻结件、固定提交、两次 G04 各自留存的活动与固定 Contents、API Blob、两份大件原字节逐件比对。D 的活动及固定 Contents 均实际使用原始字节。X18 G04 17:40:16，作者另次 G04 17:42:42，停笔 17:43:14.245118，原证短签 95141c229afb。PR16 评论 81/0、行评 0、review 1/0；PR17 评论 100/100/100/100/90/0、行评 0、review 30/0。原作者回执 8117116462。独审先验真停笔再复算。

I244 为 MYOS2-LEAD-002-CODEX-REVIEW-244（01a2b6e2-89e8-79c1-837a-4b1c26d9ac98，轮 01a2b6e2-951b-7fb1-aea5-2049ce1953b6，gpt-6.2-astra / max，UNATTESTED）于 18:10:19.919866 署的 507 行、115735 字节原件，d77eb8a0ac11。X18 于 18:11:00.467192 采纳。独审原交回 0058a9d7d642，含采纳件 b66b256515e5。审件直达同轮 reviews/CORE-KERNEL-PCIE-REPORTING-FIELDS-244-review.md 中的这一份逐字原件。发表后实际定位嵌入范围并复验原签。

244 限定技术 PASS_BOUNDED_SOURCE_MODEL，正式 RETURN_DOCUMENTATION。21 个正式槽均复引，P6 为 21/21/0。两图各 208/144/64/144，合计 416/288/128/288。244 作者冻结 135/2/94/231、原作者当期 D00=[]，未闭旧项。独审核签 R242-01、D00-242、R243-01、D00-243 CLOSED。首退 R244-01、D00-244 OPEN。审后 137/1/94/232，四数为已闭文档、开放文档、技术待证、总数。U244-01 为另一类技术记录，来自原作者，并留两个阻断的原布尔。

## 245 的源码、读者与原值

源码 R 为 mykernel/include/uapi/asm-generic/pci_regs.h（Blob c94ea649681d），P 为 mykernel/include/linux/device/pci.h（ea7f708f9879），X 为 mykernel/drivers/pci/access.c（155667b09528）。time@a039d9803ade、历史 source-master@e8e60cd19540 与直接 origin/master@265f8a5a04cd 在这三个文件分别同 Blob。R 为固定技术出典。P.L1913–1922 的软件状态名字、L1924–1942 的接口与返回，以及 X.L339–351、372–387、413–422、448–457 的寄存器分派和读调用均按原行的注释状态登记。这些只是普通路径。题给的两端角色、配对及消费并不见证运行时启用了 ASPM。

在 lead@041d0332cc3b 的 250 份已发表直属编号合同逐份按完整标识符查阅，Q08、09、11–16、18–21 共 12 个本题专用定义命中 0。235 取同一 Link Capabilities 中的速率和宽度，238 分析传统 PM 装置状态，239 取设备负载尺寸，244 取设备/根端报告位。此处同时处理两个配置空间、两个支持字、两个控制字和端点容忍字段，给出端别清楚的比较结果。

约定同一对普通、配对的函数坐标 E（候选端点）和 Rport（候选根端口，下简称 RP）。E 和 RP 的坐标空间始终不同，即便 pE=pR 也各自保留 function 键。基址 p 为传统能力在该函数的配置字节起点。每端 K=u8@p+0、F=u16@p+2、C=u32@p+0x0c、T=u16@p+0x10；仅 E 的 D=u32@p+4。字段宽度是题给输入的类型。普通宏的整数原字面按实际 C 文本登记。所有偏移以字节计，位从低位 0 起。每一值是一个候选，∅ 表示本案未给。两条只读证据路径均只接收表中普通数。

下表每一行是一个单一完整宏定义。T 为 21 个定义分别给出确切固定路径、定义行、逐字原字面及 C 字面类型、整数、字段宽度、掩码/偏移/角色/单位、实际案边与使用行。掩码中成对命名的 L0s/L1 位分别显示 true/false；其低位分别对应代码 bit0/bit1。E 按相同顺序列 21 个独立正式槽，逐一引用定义体内本行的原始字节、行尾、源 Blob、窗口签和已签 T 的实际使用。

| 槽 | R 行与含尾签 | 宏 | 原字面 | 本题实际用处 | 边 L |
| --- | --- | --- | --- | --- | --- |
| Q01 | 209 / 9912d3d9e0af | PCI_CAP_LIST_ID | 0 | u8 字节偏移 0，取两端 K | 01/02 |
| Q02 | 225 / 95506c036354 | PCI_CAP_ID_EXP | 0x10 | 传统能力 ID，0x10 | 01/02 |
| Q03 | 473 / 3b0803b3e564 | PCI_EXP_FLAGS | 0x02 | u16 F 的字节偏移 2 | 01/02 |
| Q04 | 475 / a60142073d6f | PCI_EXP_FLAGS_TYPE | 0x00f0 | F[7:4] 右移 4 | 01/02 |
| Q05 | 476 / 7a77ca1d25c7 | PCI_EXP_TYPE_ENDPOINT | 0x0 | 去位移后的端点类型码 0 | 01 |
| Q06 | 478 / 213566dcd5fa | PCI_EXP_TYPE_ROOT_PORT | 0x4 | 去位移后的根端口类型码 4 | 02 |
| Q07 | 487 / 70886ad0fea8 | PCI_EXP_DEVCAP | 0x04 | 仅 E.D 的字节偏移 4 | 03 |
| Q08 | 491 / d8b5e787e24a | PCI_EXP_DEVCAP_L0S | 0x000001c0 | D[8:6] 容忍原码 | 03/15 |
| Q09 | 492 / 63b457606f92 | PCI_EXP_DEVCAP_L1 | 0x00000e00 | D[11:9] 容忍原码 | 03/15 |
| Q10 | 533 / 970f5aa5e107 | PCI_EXP_LNKCAP | 0x0c | u32 C 的字节偏移 12 | 04/05/07/08/09/11 |
| Q11 | 542 / 0dfc538aa87e | PCI_EXP_LNKCAP_ASPMS | 0x00000c00 | C[11:10] 双位支持码 | 04/08/12 |
| Q12 | 543 / b6db4ceeae43 | PCI_EXP_LNKCAP_ASPM_L0S | 0x00000400 | C[10] L0s 支持 | 04/08 |
| Q13 | 544 / 4c1a2727e6a2 | PCI_EXP_LNKCAP_ASPM_L1 | 0x00000800 | C[11] L1 支持 | 04/08 |
| Q14 | 545 / 44d47eb472d6 | PCI_EXP_LNKCAP_L0SEL | 0x00007000 | C[14:12] L0s 退出原码 | 05/09/15 |
| Q15 | 546 / 283e2650466e | PCI_EXP_LNKCAP_L1EL | 0x00038000 | C[17:15] L1 退出原码 | 05/09/15 |
| Q16 | 547 / 37de619f518e | PCI_EXP_LNKCAP_CLKPM | 0x00040000 | C[18] 时钟电源能力 bool | 07/11/16 |
| Q17 | 552 / a6ae03630a38 | PCI_EXP_LNKCTL | 0x10 | u16 T 的字节偏移 16 | 06/07/10/11 |
| Q18 | 553 / c14b949d8306 | PCI_EXP_LNKCTL_ASPMC | 0x0003 | T[1:0] 双位控制码 | 06/10/13 |
| Q19 | 554 / 79bd0c337159 | PCI_EXP_LNKCTL_ASPM_L0S | 0x0001 | T[0] L0s 控制 | 06/10 |
| Q20 | 555 / 5cf2a0904f18 | PCI_EXP_LNKCTL_ASPM_L1 | 0x0002 | T[1] L1 控制 | 06/10 |
| Q21 | 561 / 444f64fbd2b2 | PCI_EXP_LNKCTL_CLKREQ_EN | 0x0100 | T[8] CLKREQ 使能 bool | 07/11/16 |

## 18 案与两幅定向图

所有输入十六进制，前导零也按上述固定宽度解析。每案两端标识分别为同案 E、RP。F 的版号与题外位保持原值，此表限定模型仅用其类型位。

| 案 | pE | pR | K_E | F_E | K_R | F_R | D_E | C_E | T_E | C_R | T_R |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| V01 | 40 | 80 | ∅ | 0002 | 10 | 0042 | 00000fc0 | 0007fc00 | 0103 | 0007fc00 | 0103 |
| V02 | 48 | 88 | 11 | 0002 | 10 | 0042 | 00000fc0 | 0007fc00 | 0103 | 0007fc00 | 0103 |
| V03 | 40 | 80 | 10 | 0002 | 10 | 0042 | 00000000 | 00000000 | 0000 | 00000000 | 0000 |
| V04 | 60 | 40 | 10 | 0002 | 10 | 0042 | 00000a40 | 0005b400 | 0103 | 0002e800 | 0002 |
| V05 | 50 | 90 | 10 | 0001 | 10 | 0041 | 00000fc0 | 0007fc00 | 0103 | 0007fc00 | 0103 |
| V06 | 40 | 40 | 10 | 0002 | 10 | 0042 | 00000040 | 00000400 | 0001 | 00000800 | 0002 |
| V07 | 70 | b0 | 10 | ∅ | 10 | 0042 | 00000240 | 00000400 | 0001 | 00040800 | 0102 |
| V08 | 40 | 80 | 10 | 0012 | 10 | 0042 | 00000240 | 00000400 | 0001 | 00040800 | 0102 |
| V09 | 48 | 88 | 10 | 0002 | 10 | 0062 | 00000240 | 00000400 | 0001 | 00040800 | 0102 |
| V10 | 50 | 90 | 10 | 0002 | 01 | 0042 | 00000240 | 00000400 | 0001 | 00040800 | 0102 |
| V11 | 60 | 40 | 10 | 0002 | 10 | 0042 | ∅ | 00005400 | 0102 | 0000cc00 | 0001 |
| V12 | 70 | b0 | 10 | 0002 | 10 | 0042 | 00000a00 | ∅ | 0103 | 00040800 | 0100 |
| V13 | 40 | 80 | 10 | 0002 | 10 | 0042 | 00000240 | 00040400 | ∅ | 00000800 | 0003 |
| V14 | 48 | 88 | 10 | 0002 | 10 | 0042 | 00000e00 | 0007fc00 | 0002 | ∅ | 0103 |
| V15 | 50 | 90 | 10 | 0002 | 10 | 0042 | fffff03f | fff803ff | fefc | fff803ff | fefc |
| V16 | 60 | 40 | 10 | 0002 | 10 | 0042 | 000005c0 | 0002ac00 | 0101 | 00057c00 | ∅ |
| V17 | 40 | 80 | 10 | 0002 | ∅ | 0042 | 00000000 | 00040c00 | 0103 | 0007fc00 | 0103 |
| V18 | 50 | 90 | 10 | 0002 | 10 | ∅ | 00000e00 | 00000800 | 0002 | 00040800 | 0103 |

每格逐候选记原型、给定值、绝对与相对坐标、来源格/原行、是否到达、是否读到及守卫。按表自左向右短路。遇缺值止于该槽；守卫读到的已给值仍入已读前缀，守卫失败后的候选入未读后缀。L01/L02 有一个给定的非 0x10 时，在 K 处分出 OTHER_CAP 并产出，F 仍未读。若 K=0x10 而 F 缺则无输出。F 角色不合标为 OTHER_ROLE，也只产一次。输出缺席时事件数零，false、零和全零元组均为已给，产一次 typed OUTPUT 事件。每格最多一次。下表左首候选为 DOT 箭头实际尾，目标为实际头；附加候选依次列于属性。派生的元组逐分量保留所用端、槽、地址、宽度、字段 bit 和小端 byte/bit 上游。

| 边 | 有序候选（含守卫） | 目标 | 类型与运算 |
| --- | --- | --- | --- |
| L01 | K_E,F_E | eKind | ID 与类型按上段；E 型 0 得 ENDPOINT。 |
| L02 | K_R,F_R | rKind | RP 型 4 得 ROOT_PORT，同样分别保留 OTHER_CAP/OTHER_ROLE。 |
| L03 | eKind=ENDPOINT,D_E | eTolerance | [(D>>6)&7,(D>>9)&7]，按 L0s、L1 排列。 |
| L04 | eKind=ENDPOINT,C_E | eSupport | (C>>10)&3，同列两个命名位。 |
| L05 | eKind=ENDPOINT,C_E | eExit | [(C>>12)&7,(C>>15)&7]，退出原码。 |
| L06 | eKind=ENDPOINT,T_E | eControl | T&3，同列两个命名位。 |
| L07 | eKind=ENDPOINT,C_E,T_E | eClock | [bool(C bit18),bool(T bit8)]。 |
| L08 | rKind=ROOT_PORT,C_R | rSupport | (C>>10)&3，RP 两个命名位。 |
| L09 | rKind=ROOT_PORT,C_R | rExit | [(C>>12)&7,(C>>15)&7]。 |
| L10 | rKind=ROOT_PORT,T_R | rControl | T&3，RP 两个命名位。 |
| L11 | rKind=ROOT_PORT,C_R,T_R | rClock | [bool(C bit18),bool(T bit8)]。 |
| L12 | eSupport,rSupport | shared | 两端支持码按位与，输出 u2。 |
| L13 | eControl,rControl | orderedControl | [端点控制码,根端口控制码]。 |
| L14 | shared,eControl,rControl | qualifiedControls | [shared & eControl,shared & rControl,shared & eControl & rControl]，三个 u2。 |
| L15 | eTolerance,eExit,rExit | latencyCodes | 按 L0s、L1 各给 [端点容忍、端点退出、根端口退出] 三个 u3 原码。 |
| L16 | eClock,rClock | clockViews | 按 E、RP 各给 [能力、请求使能] 两个 bool。 |

A 直接用定宽位掩码与位移。B 将每个给定槽拆成固定宽度的小端字节，按字节位置、整除和余数取位；集合交按各位成员分别判。B 自建节点名与原始候选，如 eIdByte、eFlagBytes、endRole、portRole、endToleranceCodes、commonSupportBits，列出 16 个对应关系及不同物理端点。每条真实 DOT 箭头各有 18 个可独立解析的 case 属性，方向、输出终点、读前缀和首停原因须与 A 按语义一一对应。每格有物理行/键/值签。图的头、尾分别签署，保留两个独立文件版本，实际方向和格数据由成品解析。

两图各 288/182/106/182，合计 576/364/212/364。指定 V04、V07、V12、V16 各自取齐 L01–L16。每图样本 64/41/23/41，两图 128/82/46/82。下表列准值；整矩阵另用本题公式从原值独立计算。四数依次为格、有值、缺席、事件。

| 范围 | 按案或边顺序列有值数（事件数相同） |
| --- | --- |
| 18 案，各 16 格 | 5 / 6 / 16 / 16 / 16 / 16 / 5 / 6 / 7 / 7 / 14 / 9 / 11 / 9 / 16 / 11 / 6 / 6 |
| 16 边，各 18 格 | 16 / 16 / 13 / 13 / 13 / 13 / 12 / 13 / 13 / 13 / 12 / 8 / 8 / 6 / 7 / 6 |
| 四样本，每案 16 格 | 16 / 5 / 9 / 11 |
| 四样本，每边 4 格 | 3 / 4 / 3 / 2 / 2 / 3 / 2 / 4 / 4 / 3 / 3 / 2 / 2 / 1 / 2 / 1 |

| 抽查 | L01–L16 的有型输出（JSON，null 为缺） |
| --- | --- |
| V04 | ["ENDPOINT","ROOT_PORT",[1,5],1,[3,3],3,[true,true],2,[6,5],2,[false,false],0,[3,2],[0,0,0],[[1,3,6],[5,3,5]],[[true,true],[false,false]]] |
| V07 | [null,"ROOT_PORT",null,null,null,null,null,2,[0,0],2,[true,true],null,null,null,null,null] |
| V12 | ["ENDPOINT","ROOT_PORT",[0,5],null,null,3,null,2,[0,0],0,[true,true],null,[3,0],null,null,null] |
| V16 | ["ENDPOINT","ROOT_PORT",[7,2],3,[2,5],1,[false,true],3,[7,2],null,null,3,null,null,[[7,2,7],[2,5,2]],null] |

V03 的零支持、零控制、全 false 时钟对仍各自有值。V04 两端分别支持不同位且控制不对称。V05 全字段边界；V06 两端基址同数仍分函数。V07 与 V08 分开缺角色字和角色不符，V09 与 V10 分开 RP 错角色和错能力。V11 只缺容忍字，V12–14/16 分别只缺一端一个 C 或 T，V15 保留题外高位，电源与时延字段为零，两端角色码仍分别为 0、4。V17/18 分别是 RP 缺 K 和缺 F。两端的支持交集、控制码交集仅是数值列。退出编码和容忍编码的单位是各自的原码，题中不提供换算表、切换时刻或策略决定。

## R244-01 与 D00-244 的分项验收

R244-01 限于首笔样本的正式索引。245 作者先按原样抄清 D244.L1047 的 /first_signature_and_sample/sample_references_literal、同记录的 sample_record_short12、original_first_short12 和原签定位；打开它所写的 /new_technical_gap/graph_origins（L1044），按原型列 A/B 的 file、five、signed_at、last_line、totals 五键，各无逐格数组。错误目标值签 88ee4f36473b，含尾窗签 4a60176d6e81。声明所在行含尾 5e38ef5bd1cd。原签文本和错误指向均保留。

在第 244 批具名作者封存原处取 U244-first-record.json，原版 5af4a351fbc1，154026 字节、8024 行。正确来源是这份首笔的 /sample_reopen，L679–7974 含尾窗签 03145e383eac，有序紧凑 JSON 值签 45d589d09e1d。两者用途分别为原物理窗和解码值。FIRST244 的完整键 /sample_reopen/A/samples 在 L994–4325（419b95afa062），/sample_reopen/B/samples 在 L4640–7971（0ecede3b09ea）。下列各窗含相应 13 条记录；索引从零起，记录的 [0] 是案/边，另有原格行签、定义行签、实际方向、输出、坐标、实读前缀、首停、事件数和整格值签。用精确的数组及索引回原图。

| 索引与案例（两数组相同） | FIRST244 A 物理窗 / 含尾签 | FIRST244 B 物理窗 / 含尾签 |
| --- | --- | --- |
| 0–12 / V04 | 995 / 1945 / bc99e25361ef | 4641 / 5591 / 0a0a13673703 |
| 13–25 / V07 | 1946 / 2649 / df59d20c4d6c | 5592 / 6295 / f86e4a228240 |
| 26–38 / V12 | 2650 / 3373 / 347351fab447 | 6296 / 7019 / bd27b1fcd80f |
| 39–51 / V16 | 3374 / 4324 / 1714d399a842 | 7020 / 7970 / 02970efc2536 |

原 A、B 位于上述 exec@2e03e7f85cb8 的两个正式图文件。A 用 /cells/Vnn〔斜线〕Ljj 的原单键（JSON Pointer 为 /cells/Vnn~1Ljj），定义在 L29，格在 L[31+13×(n−1)+j]，末签 L240。B 的 Ljj 箭头在 L[34+19×(j−1)]，该箭头的 case_Vnn 在箭头行数加 1+n 的行上，末签 L282。n=4,7,12,16，j=1…13。V04/L01 原 A.L71（c85f3cb1967a）、定义 A.L29（1e208cb14289）、整格 2248f5c8cb7a；B.L39（c41f3278216c）、箭头 B.L34（648c2bdc3055）、整格 949035304582。A、B 的实际节点名各取原值。分别从 YAML 和真实 DOT 属性重读其余 102 格，附准确的直接路径、键/行窗、原节点/字段、值及原签。全 104 格重数 86 有值、18 缺席、86 事件，不得靠等总数判相等。

原首笔 L680、7973 的取样开始 17:19:13.844969、结束 17:19:14.366647；L8014–8023 的具名末签 17:19:14.366661，原生返回 287。原写者 EXEC-104，原生轮 01a2b6c2-3daf-7101-8ee7-2e3b2e2bb055。D244.L1048–1054（逐格完整键为 /sample_snapshot_at_D/sample_originals/A/samples 和 /sample_snapshot_at_D/sample_originals/B/samples）的独立再取是 D-samples.json 自身的 104 格。下面五签各从当时原件重开；首签内的索引错误与 D 自己的再取分开保存。

| 原签位 | 真实取样原版 | 再取开始（上海） | 再取结束 | 具名签时 | 正式消费位置 |
| --- | --- | --- | --- | --- | --- |
| FIRST | 5af4a351fbc1 | 17:19:13.844969 | 17:19:14.366647 | 17:19:14.366661 | FIRST244.L679–7974 / L8014–8023 |
| D | a1d186aefbcb | 17:31:03.071550 | 17:31:03.594430 | 17:31:18.351572 | D244.L1048–1054 / L1084 |
| T | 0dec8eea4c36 | 17:31:22.128766 | 17:31:22.650015 | 17:31:28.168653 | T244.L127 / L145 |
| E | 023b713e0f0c | 17:31:32.880807 | 17:31:33.417686 | 17:31:37.887928 | E244.L45 / L80 |
| M | 0447e0d499f8 | 17:31:41.997777 | 17:31:42.518297 | 17:31:47.692317 | M244.L77 / L94 |

从 C314.L268/272、I244.L154–174/452/454/507、原独审 selfcheck.json 的 /R244-01_first_review（L17999–18101，含尾 754e82860ccc，原值 5fd17d8cb303，18:07:03.045177）、交回、停笔及同轮裁定回执检查声明、转述与实际采纳。旧六件中错误字段名与其所记的值签都精确命中 D244.L1047 一次；旧门或历史图中出现同名 graph_origins 时逐个核实际所指，记录变体、同词异义与实缺。245 在 D 和 T 明列首取与 D 自取的两个文件/版本、两个键、原窗、值签、起止与当时署名，用 E 的独立对照和 M 的反读检验每个新声明，并列 245 实际签时。无需改动 244 冻稿。

R244-01 的判闭行　独审本人从上述固定首笔和两张真实原图重算四案、逐笔核 104 格和两组五数、分别复核 D 再取的 104 格、原首退与 245 新索引所有实际出现处。给具名、原生轮、当时签时、决定性路径/版本/物理窗、原值与新实值，以及 OPEN 或 CLOSED。若读者仍会被引到空有图件信息的键、样本误归到另一次重取、任一端签时或逐格依据缺失，则该项 OPEN。旧首笔取数已实际发生；技术原结论单计。

D00-244 的判闭行　244 作者冻结当期候选 []（D244.L493–496，逐键取值），独审当期集合恰为 [R244-01]、闭合布尔 false（I244.L174 与原独审 /R244-01_first_review/original_D00、/R244-01_first_review/independent_D00，原审末签 L507）。245 作者仅给补正和待判状态。245 独审另一次独立签集合来源和原/新成员、每个成员当次具名决定、布尔原值与新值、集合判时、决定性窗。成员仍 OPEN 时集合 OPEN；唯一成员经该独审正式 CLOSED 后才可另签 D00-244 CLOSED。技术项与 245 当期新文档集合分别计，旧期 EMPTY、OPEN、CLOSED 以及首次发生时点均保留。

## 初发原件和逐门比较

历史计数基线用 I244.L221–452 的 232 个六列原签行，末签 L507、重数 L454。各行保存限定 ID、244 原处置、243 及再前判词、原始定位与实际行签、初发/本期来源及具名判断，另列 245 实际处置；不要把完整旧表层层抄入新表。对 j=0…229，从 I244.L(221+j) 取原行，经 I243.L(234+j)、AD243.L(319+j)、D244.L(504+j) 核旧签，并返回初发文档。末两行 L451、452 分别回 U244 的作者首笔及 R244 的独审首退。固定 D244.L15–246 是 231 个别名到直接原始路径/固定提交或具名原版的表；D244.L247–478 给物理出处，遇嵌入独审须同时注明外层发表提交和内层逐字窗口。各新件仅列自己实际用到的原签。

下表是本批重开过的 71 份初发 D 和 94 个技术根的直接目录。每行文件为 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/〈目录〉/deferred-findings.yaml。每个根列限定号末段、原物理窗、窗签。原全限定 ID 及直接键按 D244.L807–899 的 root/fields/order 查回同一原件；244 的原根为 D244./new_technical_gap。所有路径各跳一次直接到原件；逐字段照原键序读出有型值，不把早期文档的键名改成后期形式。

| 初发件 | 目录 | 固定提交 / 文件 SHA-256 短 12 | 技术根与含尾签 |
| --- | --- | --- | --- |
| OD174 | kernel-packed-bcd-174 | b1399c949365 / 398b6196d06c | U174-01 L51–67 56456540ca82<br>U174-02 L68–82 4777fd42503f |
| OD175 | kernel-rtc-calendar-fields-175 | 3221fd6694e9 / 5ecce74e398f | U175-01 L527–546 f9ae19f9c959<br>U175-02 L547–562 c29f337548a2 |
| OD176 | kernel-wide-product-scaling-176 | bebc77514916 / 28dcd06f772c | U176-01 L474–493 81d43d608ab2<br>U176-02 L494–508 3cbbccd83692 |
| OD177 | kernel-integer-rounding-177 | b96fa017a84c / f79eb0bea32a | U177-01 L841–875 1adf4dc58399<br>U177-02 L876–898 9202cfcf5af9 |
| OD178 | kernel-bit-rotation-sign-extension-178 | 44222d7c168a / e3422e41eb11 | U178-01 L472–506 588cf47ee207<br>U178-02 L507–540 a8b895ad6c59<br>U178-03 L541–569 8cabcfcb68b4<br>U178-04 L570–602 8660d3953c3f |
| OD179 | kernel-uuid-guid-field-layout-179 | 6ffe327fdab7 / 1aa7483a310e | U179-01 L733–773 b693c5f7f138<br>U179-02 L774–814 731c3e534b2f |
| OD180 | kernel-elf-info-fields-180 | 341c0ed276d6 / f493b3e6e9e5 | U180-01 L507–545 697552d90a76<br>U180-02 L546–568 26e503ca2de4 |
| OD181 | kernel-device-number-fields-181 | f604678d9ef1 / aa103613d1de | U181-01 L799–853 1ec50249dd4a<br>U181-02 L854–904 589d566503fe |
| OD182 | kernel-pci-class-dispatch-182 | 792c5000c8c5 / cc9d65f15dd7 | U182-01 L777–793 2b2c5cde6d76<br>U182-02 L794–809 111b38787c92 |
| OD183 | kernel-keyboard-scancode-consumption-183 | e6afac9fce0a / f90cf6343285 | U183-01 L736–754 416366a97e86<br>U183-02 L755–770 f4db8f7a5d4a |
| OD184 | kernel-tty-positioned-output-184 | 2c5f2b3a0c4c / ecb6348da76a | U184-01 L1088–1098 f067e1e05d03<br>U184-02 L1099–1109 ecd7329838b4<br>U184-03 L1110–1120 7955c3a7a7f2 |
| OD185 | kernel-errno-name-lookup-185 | 3e453ef865ee / ac18921c7d91 | U185-01 L1869–1892 bcd81c7cf655<br>U185-02 L1893–1908 3e5c74b88cf8 |
| OD186 | kernel-bitmap-complement-186 | a920ec4d1014 / f10fc78cfaee | U186-01 L3733–3748 559cc037ee23<br>U186-02 L3749–3764 742018361e7a<br>U186-03 L3765–3781 deff99067b86 |
| OD187 | kernel-fat-alias-checksum-187 | c7ec472fb901 / ccc0bdf06a36 | U187-01 L908–923 171c4102cb71<br>U187-02 L924–939 7017848c1caf |
| OD188 | kernel-ata-identify-capacity-188 | 40460128d004 / 40c213b784e2 | U188-01 L930–940 61798bf7a2ff<br>U188-02 L941–951 52a8c694e7f2 |
| OD189 | kernel-ata-disk-naming-189 | e8a607809191 / 9a332a0f31e3 | U189-01 L2126–2160 7d91989865cc<br>U189-02 L2161–2189 1bdccdb849c3 |
| OD190 | kernel-ata-sector-geometry-190 | 06c13a4e7176 / 4c0e6b702b99 | U190-01 L913–928 cf4b5504dec9<br>U190-02 L929–943 e1e5e305c849 |
| OD191 | kernel-ata-multiple-count-191 | bca848e9ff22 / e15fc8599a69 | U191-01 L1920–1936 b6d773508bb7<br>U191-02 L1937–1951 a0a4c1a9adc5 |
| OD192 | kernel-ata-taskfile-address-192 | 5d728b2a17cd / b01ced01cebc | U192-01 L3353–3399 61ecd11e0dca<br>U192-02 L3400–3434 e9505acc85e7 |
| OD193 | kernel-ata-flush-capability-193 | 6d5a42f56122 / 63c4238d7a8d | U193-01 L266–266 a9a5c78a2bc6 |
| OD194 | kernel-ata-protocol-classification-194 | 1c334a46913b / e1bf4828b866 | U194-01 L315–315 68bcd3d05fbc |
| OD195 | kernel-ata-diagnostic-capabilities-195 | 5609a30d6b6b / 920039973601 | U195-01 L233–233 3ac724bd08d8 |
| OD196 | kernel-ata-sata-feature-validity-196 | c1f4a50dcee0 / b2bebf2b1a83 | U196-01 L175–175 93e9c6b2e554 |
| OD197 | kernel-ata-sct-capabilities-197 | cc6afad68774 / 0a54c8e9ff91 | U197-01 L252–252 44a31fb5f001 |
| OD198 | kernel-ata-status-returns-198 | b726e21576be / fea5f53d413e | U198-01 L418–418 9850985475bc |
| OD199 | kernel-ata-cache-settings-199 | e0e958f2f59d / 638b82133d74 | U199-01 L170–170 48c16976fc83 |
| OD200 | kernel-byte-case-mapping-200 | 1e3cea1b4afd / 6668aecdfb02 | U200-01 L166–166 cbcc3514c58f |
| OD201 | kernel-count-page-orders-201 | 98129d5da5ed / 54578677248f | U201-01 L174–174 c6c452515dd3 |
| OD202 | kernel-cpu-identity-fields-202 | 477102a8ac40 / 2c80d3477f0d | U202-01 L148–148 871cf9a129ed |
| OD203 | kernel-cpu-cache-geometry-203 | a057d8d960e4 / 24636fd04f4a | U203-01 L152–152 e3c29607255d |
| OD204 | kernel-cpu-capability-words-204 | 37f4f7283f87 / 0ac02c128bf1 | U204-01 L158–158 84abf0e32ef0 |
| OD205 | kernel-dentry-type-state-205 | 8a36a195b4bd / 617f39ab4f3c | U205-01 L167–167 e8652db29612 |
| OD206 | kernel-fs-type-registry-206 | f0a53e9be8cc / 18777c307309 | U206-01 L683–683 7e915d0869d8 |
| OD207 | kernel-superblock-statfs-207 | b95a7b943914 / 1e38ed4e0226 | U207-01 L1209–1328 8ed20b9ab9c6 |
| OD208 | kernel-tmpfs-inode-creation-208 | 00c3e397cfe8 / dda1739f0f24 | U208-01 L5841–5841 dfd7258f4f33 |
| OD209 | kernel-dcache-directory-cursor-209 | c1aa06f3db5c / 8272de7c57d6 | U209-01 L1210–1210 3e8e152ad43e |
| OD210 | kernel-mount-tree-pathwalk-210 | 70ec23a6e021 / 88d0507a6ab3 | U210-01 L187–187 dc942d988a7c |
| OD211 | kernel-devtmpfs-mount-context-211 | 65bdd0f9361d / 7614e8786fd1 | U211-01 L201–201 21e8c5561356 |
| OD212 | kernel-block-device-inode-lookup-212 | 3c125777367a / 94b0e5417ead | U212-01 L505–505 619b032fd771 |
| OD213 | kernel-cdev-range-map-213 | ec37b2660cd3 / f3fd0791c6dc | U213-01 L1976–1976 3bf4e4068767 |
| OD214 | kernel-hlist-membership-214 | ab5082b86f47 / 11a17f1313d4 | U214-01 L3200–3200 7c7ff8eb5892 |
| D215 | kernel-block-capacity-views-215 | db74f81d30f9 / 57a495c5ff25 | U215-01 L4917–4917 694ff0864d25 |
| D216 | kernel-list-range-dequeue-216 | d4b4805b5cd6 / 72272935a77f | U216-01 L3735–3735 f5251389869a |
| D217 | kernel-pci-header-fields-217 | aac6ed240413 / c3314f23ade2 | U217-01 L117–117 7bfa733e546e |
| D218 | kernel-fat-mode-attrs-218 | de0a3519c60a / 97c844b52a87 | U218-01 L461–461 4f0134a95f8c |
| D219 | kernel-uid-gid-projections-219 | 10f03c00a907 / 5a34a8435425 | U219-01 L469–469 c4fbd28055fc |
| D220 | kernel-nice-priority-scales-220 | b66fb134d84a / 94222f59b7f4 | U220-01 L118–118 1f37f2fb67bd |
| D221 | kernel-folio-extent-geometry-221 | 9810123f7254 / d35909090da6 | U221-01 L302–302 f2f9f8742b97 |
| D222 | kernel-pci-function-coordinates-222 | bff88e261b48 / 0bf61f3694bb | U222-01 L367–367 83d85f2133a7 |
| D223 | kernel-pending-signal-selection-223 | f87b6085b1a0 / 2ccea048c790 | U223-01 L395–395 7aa15f6b03a5 |
| D224 | kernel-fat-first-cluster-fields-224 | 1031eea0aeac / 1610699ef7b1 | U224-01 L416–416 6e3d503a5491 |
| D225 | kernel-signal-mask-word-edits-225 | edd14796a535 / b84050d1fb73 | U225-01 L40–40 f7ae2f8afa7d |
| D226 | kernel-workqueue-idle-threshold-226 | 24f58445072b / 49286b5fe879 | U226-01 L43–43 bc1f93b071ab |
| D227 | kernel-e820-map-labels-227 | 4e2486c25b41 / c9e509f884dc | U227-01 L41–41 5a277a45ec9c |
| D228 | kernel-clocksource-conversion-span-228 | 653a77340578 / f63fa756cd49 | U228-01 L43–43 b6be043c02b3 |
| D229 | kernel-ktime-order-predicates-229 | bbab61ed8fc5 / 5da6ab1ea563 | U229-01 L44–44 982ee9bada3a |
| D230 | kernel-fat-entry-cursor-230 | a17d072bca0f / 46d728d0b888 | U230-01 L43–43 7842da0ce81f |
| D231 | kernel-vfs-inode-superblock-flags-231 | 93e971b89b89 / 8d2acea289e4 | U231-01 L44–44 4a1db84c7b3b |
| D232 | kernel-pci-root-ops-routing-232 | 96d61c257a5b / 239a9e9833bb | U232-01 L39–39 b68a07fa1147 |
| D233 | kernel-ata-queue-depth-tags-233 | 1887885a9b4a / 1cfc0387a14b | U233-01 L460–480 3e204b809a49 |
| D234 | kernel-pcie-extended-capability-headers-234 | 18df5fdb3297 / e8a6b775ae1d | U234-01 L455–475 297e975d3efc |
| D235 | kernel-pcie-link-speed-width-235 | 86f1323a969d / 3de898fd7ce3 | U235-01 L465–485 eb5296da3e9c |
| D236 | kernel-pci-bar-slot-layout-236 | 360b02f915bb / 639257b28dd8 | U236-01 L441–461 df6bdd331424 |
| D237 | kernel-pci-bridge-address-windows-237 | e355cab05900 / 59620916def3 | U237-01 L465–485 3ba99d4f6807 |
| D238 | kernel-pci-pme-state-fields-238 | 4d0667cc35aa / 0efae57de1e3 | U238-01 L8252–8272 561780e99b54 |
| D239 | kernel-pcie-payload-read-request-sizes-239 | 543c9318f48f / d58db525a9a0 | U239-01 L880–900 3520b25f958c |
| D240 | kernel-pcie-slot-indicators-240 | d061f4e639bd / 4b6ade1640fd | U240-01 L950–970 677afdf239e6 |
| D241 | kernel-pcie-power-budget-records-241 | 3dbc6507b24f / ed67d0c7e51f | U241-01 L937–957 627b27fbe2c7 |
| D242 | kernel-fat32-fsinfo-views-242 | 5df11af3e106 / bd6ab465a98b | U242-01 L887–907 570d4abb6335 |
| D243 | kernel-pci-msi-msix-layouts-243 | 248f7d64c185 / 1479ed8bfe53 | U243-01 L954–974 2258f5677dab |
| D244 | kernel-pcie-reporting-fields-244 | 2e03e7f85cb8 / 14ad5c389641 | U244-01 L1025–1045 1e824de5c4f6 |

71 份签名按各自时代留原样。前 70 份的 450 个早期字段、150 个后期头字段、113 个末签字段由 D244.L734–805 指至原件。D244 的头部 L5–8、479–484 实有十项；按旧键集合可直接匹配 9 项，另有原键 signed_by。authored_by、sole_publisher 未给。L1084 末签实有八项。71 件共 450 个早期字段、160 个实有后期头字段、121 个末签字段；原字段名称的变化单列。原版所无不补造。

94 个技术根共 1268 个直接字段（830 字符串、82 映射、222 布尔、100 数组、34 整数），原序判据共 329 项。U244 的首二十键与 D244.L1025–1045 同序同型同值，首笔比较 93 门、324 项，原数等价/相关/独立为 0/13/80。第 94 门需用 scope、authorization_needed、evidence_needed、reopen_when、related_prior_scope 五个原键，实际数据来自 FIRST244 与同版 D244 的原根，两个阻断原值 false/true。245 的比较另签。逐门保留原阻断、相关对象、已授权材料及仍须另取的具体证据。

授权观察行　若要归属到一次真实的普通链路诊断，需 Owner 另授指定构建、同一时段、同一物理连接上两个可区分 PCI 功能的只读原证。需要两端 BDF/端点与根端口角色、配对归属、各自传统能力 0x10 与基址、实际取用 D/C/T 字的端别、偏移宽度、原始字节和先后，以及哪个直接消费者使用每一组字段。涉及实际状态进入/退出、CLKREQ 或实测时延须有同一链路的对应时序原证。这一附加门只就实际主张适用。

逐门比较行　两个新图分别冻结并另次全格重开后、任何本期新编号前，作者对上述 94 个初发技术门、全部 329 个有序判据逐项回原物实比，每个门给原 ID、原路径/提交/原键型值/含尾窗及值签、真实比较时点、两侧授权与证据差异、实际共用及缺失的功能/物理配对/读序/原槽/直接消费者、两个阻断与重开条件，独立归为等价、相关、独立。逐一对 182 分派、217 头、222 坐标、232 回调、234 扩展表、235 速率宽度、236 BAR、237 桥窗口、238 PM、239 设备大小、240 槽、241 预算、243 MSI 及 244 设备报告说明双方具体门。235 原 link cap 低十位及链路宽速观察不能提供两端的三个电源槽；244 的 D/C/S 名称按该批实际设备寄存器与本批的 D/C/T 分字核实；其余每门也须独立写该门实际对象和差异。不得复用上批结论或预定分类数。

首次登记行　A、B 的全文件均不提前出现拟新增的当期技术 ID。在独立调用重新打开两图、两份完整格/末签和两图各四案 64 格后署逐门比较原笔；随后依实情复用旧门，或仅在新观察事实有实差时由发现者本人于原处首次登记最多一个技术门。首笔保留原问题与授权、所需证据、顺序比较、重开、技术/真实两个阻断、原身份/轮/签时、直接路径/版本/键/精窗/值签以及本次样本实际数据。首次决定或复用、D、T、E、M 各自签前分别重新打开并实际取齐两图 128 个样本，共五次 640 格；留每次实际首末、完成在前署名在后、原生完整返回、原键及物理窗。上一签的文件/版本/键、取数实际内容必须吻合，不许把图件概况当样本。245 作者冻结保持 R244-01 待审，复用时 137/1/94/232，确增一个时 137/1/95/233；独审另按实数更新单项、集合和当期账。

## 旧图、各期冻结和正式退回

223–244 含 224 对 223 的两份修正，共 46 组图。下表的目录以初发 D 目录为短名（224 对 223 的修正在 224 的实际文件），文件名和版本、精确窗均列在格内。旧组指原始图文件而非转述。逐组复核定义、实箭头/逻辑边、方向、全部原格的候选、读序、守卫、事件/坐标与输出终点、样本原案及末行具名实签。早期单格可能多事件，按各期原义分别重数全量/分边/分案/样本及其子计。

| 组 | 目录 | A 原件与格窗 | B 原件与格窗 |
| --- | --- | --- | --- |
| original_223 | kernel-pending-signal-selection-223 | facts-and-boundaries.yaml @ f87b6085b1a0 L48–126 / d86f97f6a5ad | kernel-pending-signal-selection-paths.dot @ f87b6085b1a0 L57–145 / c9ff5a3e23fa |
| original_224 | kernel-fat-first-cluster-fields-224 | facts-and-boundaries.yaml @ 1031eea0aeac L50–128 / 56d37c177e4b | kernel-fat-first-cluster-fields-paths.dot @ 1031eea0aeac L58–146 / 1e1c6911f992 |
| correction_224_of_223 | kernel-fat-first-cluster-fields-224 | facts-and-boundaries.yaml @ 1031eea0aeac L132–154 / fd360627b49d | kernel-fat-first-cluster-fields-paths.dot @ 1031eea0aeac L154–172 / cbf73d19b242 |
| original_225 | kernel-signal-mask-word-edits-225 | facts-and-boundaries.yaml @ edd14796a535 L45–123 / 54d0b343006f | kernel-signal-mask-word-edits-paths.dot @ edd14796a535 L44–132 / 829ada72ed37 |
| original_226 | kernel-workqueue-idle-threshold-226 | facts-and-boundaries.yaml @ 24f58445072b L55–152 / 68fc91667d4b | kernel-workqueue-idle-threshold-paths.dot @ 24f58445072b L52–160 / fe2145bdf024 |
| original_227 | kernel-e820-map-labels-227 | facts-and-boundaries.yaml @ 4e2486c25b41 L61–187 / 062c80164c8b | kernel-e820-map-labels-paths.dot @ 4e2486c25b41 L52–186 / 1f4970f19188 |
| original_228 | kernel-clocksource-conversion-span-228 | facts-and-boundaries.yaml @ 653a77340578 L66–152 / f4ddb727ed82 | kernel-clocksource-conversion-span-paths.dot @ 653a77340578 L52–141 / e6571adaf476 |
| original_229 | kernel-ktime-order-predicates-229 | facts-and-boundaries.yaml @ bbab61ed8fc5 L71–199 / 32b41c81618f | kernel-ktime-order-predicates-paths.dot @ bbab61ed8fc5 L65–207 / 4511a9d1409b |
| original_230 | kernel-fat-entry-cursor-230 | facts-and-boundaries.yaml @ a17d072bca0f L55–233 / 6cbc25edd492 | kernel-fat-entry-cursor-paths.dot @ a17d072bca0f L39–220 / 5797ef285347 |
| original_231 | kernel-vfs-inode-superblock-flags-231 | facts-and-boundaries.yaml @ 93e971b89b89 L58–186 / 89f72fdff0e0 | kernel-vfs-inode-superblock-flags-paths.dot @ 93e971b89b89 L59–190 / d75858b36b36 |
| original_232 | kernel-pci-root-ops-routing-232 | facts-and-boundaries.yaml @ 96d61c257a5b L53–211 / 2d9617a111a0 | kernel-pci-root-ops-routing-paths.dot @ 96d61c257a5b L38–202 / 1ec613787eeb |
| original_233 | kernel-ata-queue-depth-tags-233 | facts-and-boundaries.yaml @ 1887885a9b4a L61–200 / 44b35ce14027 | kernel-ata-queue-depth-tags-paths.dot @ 1887885a9b4a L48–190 / d682e59eb4c8 |
| original_234 | kernel-pcie-extended-capability-headers-234 | facts-and-boundaries.yaml @ 18df5fdb3297 L53–201 / 9c2eeefbe462 | kernel-pcie-extended-capability-headers-paths.dot @ 18df5fdb3297 L37–190 / 1c7ce2951aae |
| original_235 | kernel-pcie-link-speed-width-235 | facts-and-boundaries.yaml @ 86f1323a969d L36–192 / a0cea498f4fd | kernel-pcie-link-speed-width-paths.dot @ 86f1323a969d L37–180 / 096eaae466ee |
| original_236 | kernel-pci-bar-slot-layout-236 | facts-and-boundaries.yaml @ 360b02f915bb L38–248 / 684905a21e5e | kernel-pci-bar-slot-layout-paths.dot @ 360b02f915bb L40–235 / 6a2e40bed320 |
| original_237 | kernel-pci-bridge-address-windows-237 | facts-and-boundaries.yaml @ e355cab05900 L38–248 / e6dab407c58f | kernel-pci-bridge-address-windows-paths.dot @ e355cab05900 L41–261 / a85ad878ece5 |
| original_238 | kernel-pci-pme-state-fields-238 | facts-and-boundaries.yaml @ 4d0667cc35aa L143–298 / b25ffab2ad68 | kernel-pci-pme-state-fields-paths.dot @ 4d0667cc35aa L145–312 / 45ff56daa108 |
| original_239 | kernel-pcie-payload-read-request-sizes-239 | facts-and-boundaries.yaml @ 543c9318f48f L85–240 / 5fc7bbd57c03 | kernel-pcie-payload-read-request-sizes-paths.dot @ 543c9318f48f L102–269 / 7fba3bc17d60 |
| original_240 | kernel-pcie-slot-indicators-240 | facts-and-boundaries.yaml @ d061f4e639bd L85–240 / c5826a5bd4fe | kernel-pcie-slot-indicators-paths.dot @ d061f4e639bd L102–269 / 6c85a0f13b0b |
| original_241 | kernel-pcie-power-budget-records-241 | facts-and-boundaries.yaml @ 3dbc6507b24f L75–243 / a096c73c152c | kernel-pcie-power-budget-records-paths.dot @ 3dbc6507b24f L81–262 / 0cc876e3f685 |
| original_242 | kernel-fat32-fsinfo-views-242 | facts-and-boundaries.yaml @ 5df11af3e106 L61–229 / 1bef758050e6 | kernel-fat32-fsinfo-views-paths.dot @ 5df11af3e106 L73–254 / 7494e3a619a3 |
| original_243 | kernel-pci-msi-msix-layouts-243 | facts-and-boundaries.yaml @ 248f7d64c185 L30–267 / 31237222aff3 | kernel-pci-msi-msix-layouts-paths.dot @ 248f7d64c185 L33–266 / 4dcb4901611b |
| original_244 | kernel-pcie-reporting-fields-244 | facts-and-boundaries.yaml @ 2e03e7f85cb8 L29–239 / 8662347c5912 | kernel-pcie-reporting-fields-paths.dot @ 2e03e7f85cb8 L34–279 / cdd5172bef98 |

原 44 组 5622 格、1574 个样本，244 加 416 格、104 个样本，合计 6038 格、1678 个样本。D244.L932–975 给前 44 组的每格物理行、箭头定义与原签直达定位。224 补 B 的 L1_R223、L4_R223 保留逻辑边与实际物理箭头。D244.L976–985 列 236–243 的 FIRST/D/T/E/M 原笔，五签逐次回源，原消费按期为 420、390、360、360、360、390、390、520。新增 244 五签 520，九期共 45 份、3710 次。每个消费位置给真值、实际文件/键/版本/物理窗及当时签名和时序；244 五签用本合同上列直接原件补正索引。历史签名只作证据，不借作本次独立签名。

216–243 的冻结和审后逐期四数由 D244.L902–929 的 old_freeze / review_rows / review_end 提供直接原件，I244.L186–213 给审签窗，D244./source_versions 含各原路径、版本、嵌入偏移。第 29 期 244 原冻取 D244.L490–497/1084 与其原作者停笔，独审取 I244.L221–452/454/507。每期回原 D、原审的签人签时和六列，原冻与后来处置分别重数。217 首 G00 早于实读末段（AD217.L189），218 起先实读再首 G00（AD218.L214）。保留实时时序及原退回。

38 组旧退回、收据与集合由 D244.L987–1024 给直接出处。按原首退、实补、后判逐笔核 R231-01、R232-01（27/27/16/30）及 02、R233-01（1518=1484+34、28 补窗）、R234-01（五签）、R236-01、R237-01（45/12/42/35/9、16 引文）和 02（C307 空 L320、真 L321、D236.L441–461）、R239-01（88 门/299 项和首二十键）、02（19 槽）、R241-01（四原键、六原签）、02（78 组原退加 12 组集合外实差）。D00-232/233/234/236/237 各自 CLOSED、235/238/240 各自 EMPTY、239/241 原 OPEN 后 CLOSED，按发生期恢复。

242/243 文档历史再从 D244.L1055–1069 和 I244.L85–100/L448、D244.L1070–1083 和 I244.L102–152/L450 回初发：R242-01 的 18 物理槽、17 正式/1 普通、51 个原发生处、四个原键值和停笔签时；R243-01 的 39 个具名定义与别名、20 个正式槽、两个原图及公共头大小和 MSI 保留位置。分别核 R242-01 与 D00-242、R243-01 与 D00-243 由 244 独审签闭的原文、成员布尔、决定时点和原签。R244-01 与 D00-244 的待判另见本合同分项验收。旧六列的判词保持其时代实义。

## 六件交付及首门、终门

245 唯一结果目录为 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-power-fields-245/。每件保留 task_id、track_id、followup_id、record_type、evidence_class、produced_by、model_per_owner、date、base_snapshot、status、open_questions、inputs_read、source_versions、source_ranges、真实 read_channel、具名原生身份与轮、实签时间及可重开的末签。每件自列的每条来源须有本件的实际使用点、固定路径/提交/Blob 或具名原版、物理行、精窗含尾签、原键/型值。定义、使用、导航、签名各自定位。来源按使用去重；需要复用大历史数据时存原物直接引用和可解版本，不逐层嵌入旧全文。

| 签件 | 交付与独立回读条件 |
| --- | --- |
| facts-and-boundaries.yaml | A。含 18 份定宽原表、16 个有向定义、全部 288 格与逐格实际候选/坐标，实签并封存。 |
| kernel-pcie-link-power-fields-paths.dot | B。独立命名、定宽小端原字节和逐位取值，16 个实箭头、每箭头 18 个实际 case 属性。验证箭头端点及首停后未读槽，实签并封存。 |
| deferred-findings.yaml | D。在另次打开两图、逐门比较与首登/复用之后签。含 232 原行、94 根的逐判据比较、旧签回到初发、R244-01 的 104 格直接定位/旧值新值、两类 104 格的不同取数时序与 D00-244 待判，本件再独取 245 两图 128 格。 |
| kernel-pcie-link-power-fields.md | T。给 21 个宏及具体有型使用、18×16 全准值与实际结果、全部聚合算例及 R244 两个索引的补正，另次取自身 128 格并签；E 此时尚未签。 |
| evidence.md | E。头部列两图最终 Blob、五数、末行与签时、格与定义的真实消费窗及自己取的 128 格。重开 T、原 R 与两图，逐槽列证据种类、原/用物理窗、值/段签、可证边界；区分旧补正和本批正式引文。 |
| MANIFEST.md | M 最后独取 128 格并回读其余五件的全字节、五数、Blob 与各自末签。各件实际消费、两图全量/样本/分案/分边、P6、R/D00 补证与实签相互一致，M 冻结时记录 G00、P13 及待办 G04，实际独立 G04 原始定位随后另记在停笔件。 |

G00　每席先独立实读当期 28 项 13 段，工作令 L1–610、16 项项目规范、MA 1.1-r10.359 共用全文及配套、Mne 指定局部；逐段另次确认含末段。重开实际发表提交的本合同、同轮 244 裁定（含 I244 独审全文）及检查点，逐字完整返回保存在本席原生记录。压缩或恢复后的第一操作只读核查本人实际进度、最后完整返回、断点和最新后决，单独返回后续办。只在实派后由作者亲取首次 G00，不补造、不重置。核 244 作者正式停笔、主线三件 G04、最新 Owner 后决、在途及锁；实际 refs/remotes/origin/time、refs/remotes/origin/master、refs/remotes/origin/agent/MYOS2-LEAD-002、refs/remotes/origin/claude/dazzling-cori-q0dnyt 与完整提交对象分别核。245 执行唯一前父 2e03e7f85cb8，2794 个旧非树项需全存、六件全缺、无竞写，先保存基线；主线尚未真实回读的预计计数不得充作首 G00。

G01　核三条启动原句的固定原字、版本、Blob 和行尾。两个分支辨识点按完整 ref 及提交辨明。time 与直接 master 的 options_flags.cmake（6019436417ad，2658/84/0/87/67d64e8ae02f，末行无 LF）L41 对历史 L40（69f129d529fe），分别为 cbbe2a0a6613/c507a180ec1d；CMAKE_C_FLAGS 导航 L57–70、实赋值 L58。panic.c 当前和历史 L79，Blob 2e9d5b195559/a66882bf491d，行签 fbc05cdd7f27/274d8814828a。各组本版命中/历史命中/两个交叉均实数 1/1/0/0。前两者同 Blob 的事实不能替代分支来源。

| 启动原件 | 固定版 / 物理行 / 含尾签 | 应重新读取的原行 |
| --- | --- | --- |
| agent-workspace/conventions.md | 265f8a5a04cd / 6 / 35a326e1d050 | 2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。 |
| agent-workspace/tasks/00-gpt-task-protocol-v2.md | 041d0332cc3b / 22 / face5cd8d85d | ## P2 · 引文锚定（每条 [VERIFIED] 的最低要求） |
| agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md | 041d0332cc3b / 74 / 5b7332ae86e9 | “GitHub暂态异常不因一次失败直接停工；先核远端是否已写成，再按63号间隔重试，通常首次加三次。保持expected-head/force=false；未知并行写入不覆盖。记录实际重试和回读结果，不能把工具缺失推断成没有仓库权限。” |

G02/G03　P1 对最终六件逐一核本机私径、凭据模式、连续 40 位及以上十六进制为零。P2 只计 1–5 行定义体内的合规逐字窗；P3、P4 实记渠道、分支与启动三原句；P5 外部技术断言另计；P6 只从最终六件实际回算。M/T/A/B/D/E 的新正式槽分别为 0/0/0/0/0/21。每槽原字行、精确条件、原件内使用行、证据种类和范围均合格时才是 21/21/0，有不合格者如实降类计数。M 的 read_channel、branch_canary_quotes、startup_selfcheck_quote、symbols_referenced、self_check.verified_claims / quotes_reconfirmed / downgraded_to_inferred 均有明确可查原值。P7 记录未结及另授边界，P8 按历史原簿实签，P9 选核 1/2/3/4/5/7/8/9/11/13，另按实数填 6/10/12 的外部断言、修改源码数、六个普通新增成果。P10 经解析区别缺席/false/0/数组，P11 首批材料与唯一导航，P12 实际工作限度，P13 各自原生输入、缓存输入、缓存写入、输出、推理输出、合计、最高单次输入和窗口。完整本地 P9、项目运行或脚本、预处理/编译/链接、Graphviz、VM/实机、真实 I/O、安全测试、密码分析均 NOT_RUN。

G04　只由 X18 发表，expected-head、force=false、单父快进；只许本批六个新普通文件，原非树项全量同路径/模式/类型/对象。活动与固定 Contents、API Blob（必要时活动及固定原始大件字节）、Git 固定对象和冻结的本机原件逐字相等。PR16、PR17 的 PR 本身、issue 正文、issue 评论、行评、reviews 无 since 翻至空页；列逐条 id、正文、创建及更新时间、UTF-16 正文长度、指纹、指定评论与预期正项唯一/负项零命中。最终实际读回两处回执 URL、完整页形及树对象。状态不明先查原据，满足条件再依 Retry-After 或 63 号 10/20/40 秒间隔重试，记录真实次数。作者本人另次 G04 并具名停笔才交独审。独审独立重开固定合同、六件与时序，分别签技术/正式/单项/集合；X18 实采纳后同轮发布审件、后继合同和检查点，三件均实际回读才计本批。

244 的 after-exec 实账 845 正、2810 负。244 此次新增 INDEPENDENT_REVIEW、PASS_BOUNDED_SOURCE_MODEL、RETURN_DOCUMENTATION、DOCUMENTATION_RETURN_R244_01、R242_01_CLOSED、D00_242_CLOSED、R243_01_CLOSED、D00_243_CLOSED，另有 245 的 TASK_RELEASE，共 9 正。另取 82 个全缺项目。244 的 PASS_PENDING_LOCAL、两种 HOLD、R244/D00-244 假关闭为 5；245 派任/正式交付/独审/技术通过/待本地/文档退回/两种 HOLD/同两项假关闭为 10；EXEC-39…105 对 245 的 FORMAL_DELIVERY 各一为 67。无旧正重发或转列负。按此次差集预期 854 正、2882 负，实际基线和本轮三件回读另由 X18 取得。

## 本席实读及签署

本席亲读 28 项、13 段。以下原生序号从零起，对应本席每次工具完整返回。第 13 段亦另次确认，真实末次确认序号 94。本人读账 SHA-256 短 12 为 d5d99b0c6449。

| 项 | 原件 | 起止行 | 原件签 | 完整返回序号 |
| --- | --- | --- | --- | --- |
| 1 | 00-work-order.md | 1 / 610 | 199d80aca4e3 | 29/34/39 |
| 2 | README.md | 1 / 52 | 3eacc59b473a | 39/44 |
| 3 | conventions.md | 1 / 63 | 78cf52c177ed | 44 |
| 4 | 00-gpt-task-protocol-v2.md | 1 / 117 | 3a38f239f4a8 | 44 |
| 5 | 18-deferred-findings-and-resume.md | 1 / 108 | 87611ad53e68 | 44 |
| 6 | 24-chatgpt-specialist-conversation-separation.md | 1 / 41 | 9fbdaf9a174b | 44/49 |
| 7 | 28-review-and-next-batch-same-turn.md | 1 / 45 | 3c4665950f27 | 49 |
| 8 | 63-github-write-retry-and-readback.md | 1 / 79 | a60f26834a71 | 49 |
| 9 | 79-work-package-sizing-and-pro-review.md | 1 / 68 | 4170527390d2 | 49 |
| 10 | 110-owner-communication-and-delivery-continuity.md | 1 / 58 | e2f8e1ad062d | 49 |
| 11 | 124-model-routing-and-pro-message-budget.md | 1 / 65 | 256e51a561a5 | 49 |
| 12 | 193-mainline-context-thresholds-and-model-availability.md | 1 / 68 | 94610f2cbccc | 49/54 |
| 13 | 194-owner-continuity-and-copyable-return.md | 1 / 140 | b48ecd092860 | 54 |
| 14 | 198-repository-first-compact-relay.md | 1 / 59 | 078c013e797e | 54 |
| 15 | 210-mainline-c11-recovery-and-context-thresholds.md | 1 / 67 | 15df133f06ce | 54/59 |
| 16 | 223-mainline-c12-recovery-and-context-thresholds.md | 1 / 122 | 5663f6a293fe | 59 |
| 17 | 49-common-guidance-1.1-r10.359-release.md | 1 / 17 | 747381e11a89 | 59 |
| 18 | 04-pack.md | 1 / 35 | d93ef66c34dc | 59/64 |
| 19 | 05-distribution.md | 1 / 33 | 2895ff5b585b | 64 |
| 20 | behavior-guidance-entry.md | 1 / 49 | b6f90a7ded46 | 64 |
| 21 | model-registry.md | 1 / 94 | d028276fd654 | 64/69 |
| 22 | README.md | 1 / 44 | 6470d9888f7e | 69 |
| 23 | receive-mnemosyne-handoff.md | 1 / 86 | 27c9c8ae49f3 | 69 |
| 24 | human-approved-spec.md | 186 / 205 | 6565dda20b88 | 69 |
| 25 | project-research-display-name-registry-v0.1.md | 445 / 595 | 44623fc0b5cd | 69/74 |
| 26 | README.md | 1 / 19 | 2022395d8ee4 | 74 |
| 27 | README.md | 1 / 94 | 8a04c2610fe0 | 74 |
| 28 | FULL-RULES.md | 1 / 572 | c875594cc212 | 74/79/84/89 |

| 实际原文 | 原行 | 含尾窗签 | 本席完整返回序号 / UTC / 原生行签 |
| --- | --- | --- | --- |
| C314 | 1 / 346 | 109a5090bddd | 119 / 2026-12-27T10:13:04.273Z / ad2267c9db40 |
| AD243 | 1 / 263 | aaacdacacf4b | 140 / 2026-12-27T10:13:37.265Z / c85d5d89c309 |
| AD243 | 264 / 394 | 672036313f73 | 145 / 2026-12-27T10:13:40.128Z / 574e14677489 |
| AD243 | 395 / 462 | 99290fcef9cb | 150 / 2026-12-27T10:13:42.876Z / 0e3f44aec72f |
| AD243 | 463 / 542 | 60e2a33a989c | 155 / 2026-12-27T10:13:46.160Z / 37bac24e3795 |
| AD243 | 543 / 611 | fae4e6101fc7 | 160 / 2026-12-27T10:13:49.264Z / c3fb4765bbed |
| K243 | 1 / 196 | 14ae472077ab | 165 / 2026-12-27T10:13:51.925Z / 9bbc9226df2d |
| I244 | 1 / 224 | 3e397757c107 | 170 / 2026-12-27T10:13:55.164Z / 05bc21288adf |
| I244 | 225 / 293 | 17ebc2ac7464 | 175 / 2026-12-27T10:13:57.582Z / eb2db836fe6c |
| I244 | 294 / 341 | a5af651dd8a2 | 180 / 2026-12-27T10:14:00.572Z / 84eb267391e0 |
| I244 | 342 / 403 | 3a41f051e447 | 199 / 2026-12-27T10:16:03.270Z / 26d30db90d54 |
| I244 | 404 / 498 | 542c4605941c | 204 / 2026-12-27T10:16:06.510Z / 1c64e782f9ea |
| I244 | 499 / 507 | 321016d3709b | 209 / 2026-12-27T10:16:08.751Z / fe0215db32b0 |

设计实签的 P6 为 0/0/0，本席校准不能抵作 245 作者与独审的 P6。本人验过 250 份已发合同、71 个初发 D 的各时代签名、94 个技术根、329 项原序判据和 232 六列原始判词；核固定 244 六件、两图 416 格与 104 个实际首取坐标、五处签时的 520 格消费；核旧 44 组 5622 个原图格及 1574 个历史样本定位。两个独立普通数算法对 18×16 个设计准值逐型一致。本席仅提交设计原件，未执行新题、无 Git 或远端写。下一停点为 X18 采纳本设计并实际发表回读。

P13 取本席签前原生序号 520（物理行 521），2026-12-27T10:32:17.544Z，原生行签 fc501d4cbacb。六数为输入/缓存输入/缓存写入/输出/推理输出/合计。最近 186607/184954/0/1431/1295/188038，累计 9495871/9097211/0/44958/8467/9540829，本席最高单次输入 247442，上下文窗 258400。

设计署名　MYOS2-LEAD-002-CODEX-DESIGN-245　01a2b6fb-afa0-77c3-bc32-9386e30e328b　原生轮 01a2b6fb-c377-75a3-838d-5661ab6943d6　gpt-6.2-astra / max　UNATTESTED　2026-12-27T18:32:44.192060+08:00（上海）。
