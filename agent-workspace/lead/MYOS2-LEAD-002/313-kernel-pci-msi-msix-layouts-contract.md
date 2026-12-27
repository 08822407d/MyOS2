---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-PCI-MSI-MSIX-LAYOUTS-243
batch: 243
contract_number: 313
record_type: pci_msi_msix_layout_contract
evidence_class: 固定源码字段、题给普通值、已发表六件及具名原笔
phase: 2
status: final
produced_by: gpt-6.2-astra
designed_by: MYOS2-LEAD-002-CODEX-DESIGN-243
signed_by: MYOS2-LEAD-002-CODEX-DESIGN-243
designer_task_id: 01a2b661-da61-7bb2-a15f-cabdf41cf1ee
designer_turn_id: 01a2b661-debb-7d63-b94a-878cf632e8c2
client_model: gpt-6.2-astra
client_reasoning_effort: max
model_per_owner: gpt-6.2-astra / max
backend_attestation: UNATTESTED
subscription: existing_only
date: '2026-12-27T15:40:05.759232+08:00'
date_timezone: Asia/Shanghai
base_snapshot: refs/remotes/origin/time @ a039d9803ade
source_pin_short12: a039d9803ade
exec_parent_short12: 5df11af3e106
previous_release_short12: 552830d984fc
adopted_review_sha256_short12: c5228d82c802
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
- R242-01 与 D00-242 各自等 243 独审签结。
- 92 个既有技术门保留。实际设备所用能力、槽位归属及消费者等另授同一实例原证。
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/312-kernel-fat32-fsinfo-views-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-POWER-BUDGET-RECORDS-241-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-27-pcie-power-budget-records241-reviewed-fat32-fsinfo-views242.md
- agent-workspace/lead/MYOS2-LEAD-002/311-kernel-pcie-power-budget-records-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat32-fsinfo-views-242/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat32-fsinfo-views-242/kernel-fat32-fsinfo-views.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat32-fsinfo-views-242/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat32-fsinfo-views-242/kernel-fat32-fsinfo-views-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat32-fsinfo-views-242/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat32-fsinfo-views-242/evidence.md
- mykernel/include/uapi/asm-generic/pci_regs.h
- mykernel/include/linux/device/pci.h
- mykernel/drivers/pci/common.c
- mykernel/fs/fat/myos_fat32.c
- mykernel/fs/fat/namei_vfat.c
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
- agent-workspace/conventions.md
- agent-workspace/tasks/00-gpt-task-protocol-v2.md
- agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
- agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md
additional_signed_inputs:
- 已采纳 I242、作者冻结原笔及停笔、两次实际发表回读、具名首登及首退和独审交回。
- 28 项本人读账与文末实读表。历史原物限文内直接索引及实际取证处。
---

# 313　PCI 的 MSI 配置槽与 MSI-X 表项坐标

相同的能力内偏移 +8，在三种布局中分别指向 32 位 MSI 的数据、64 位 MSI 的地址高半部和 MSI-X 的待决位数组描述字。本批从给定的能力号和控制字判断其含义，再把 MSI-X 的表描述字与待决位数组描述字分开追到各自的 BAR 相对坐标。十六个案只使用普通整数和缺席值。真实设备归属另记证据门。

## 授权与本批起点

Owner 原令定位行　X18 原处轮 01a2b5da-6da0-7641-858a-1e63906db850，原生 1395，上海 2026-12-27 12:55:20.772，原文「X17已归档。你继续推进10批次分析工作」。

X18 为唯一协调人与串行发表人，01a2b338-7bf8-76d3-a879-b443818f3c16，gpt-6.3-astra / ultra。工作令第 30、31 条及本轮 241–250 直接授权适用。每五批核回、二十批交接的原轮 01a277b3-3e3d-7212-8fe0-8889d75dea13，至 300 或提前全完。当前 X18 已回读 1 批，242 裁定、本件和检查点三件同轮 G04 后计 X18=2、本窗 2/5、本代 2/20。历史 C12=9、C13=1、X14=22、X15=10、X16=20、X17=20。245 三件完成后暂停封账核回并核最新决定、在途，再按十批令续至 250。250 三件完成后停于 251 作者前候 Owner 另令。仅 245、250 的后继要求 FIVE_BATCH_HOLD。至 260、280 若仍在办，回读后交接。

243 可派的前提是本轮三件完成正式回读。作者及独审均未指派，首次 G00 未取，首项未起，未建结果目录，业务写者零。工作令规定作者 gpt-6.2-sol / max，独审与后继设计各以不同实例 gpt-6.2-astra / max，均仅现有订阅，按各自实际配置具名记 UNATTESTED。

## 第 242 批具名原件

C312、AD241、K241 均在主线 552830d984fc，文头前三路径依序对应。AD241 外 L87–912、零起字节 4209 唯一嵌入 I241 的 90988 字节、826 行，整件短签 48100fbcfb90。本席分别取得 C312、AD241 含独审全文及 K241 全件。I242 为本轮被采纳的具名独审原件，90768 字节、662 行，短签 c5228d82c802，L662 末签 5314f607ffe3。正式三件发出后，从实际 AD242（agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT32-FSINFO-VIEWS-242-review.md）重新定位 I242 全字节，记唯一出现、外部物理行、字节偏移和末签。

242 作者 MYOS2-LEAD-002-CODEX-EXEC-102／01a2b626-4a23-7f73-85c6-e1a08bb4b93e，gpt-6.2-sol / max。执行 5df11af3e106 唯一父 3dbc6507b24f。原 2776 项路径、类型、模式及对象逐项相同，新增以下六件到 2782，共 2449325 字节。原件目录为 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat32-fsinfo-views-242/。表中含尾签均为 SHA-256 短 12。

| 代号及原文件 | Blob | 字节 / LF / CR / TAB | 全件短签 | 末行及含尾短签 |
| --- | --- | --- | --- | --- |
| M242 MANIFEST.md | 606f572940d1 | 100170/191/0/0 | 4fcac47c03d2 | L191 · 2e77bd2fed6b |
| T242 kernel-fat32-fsinfo-views.md | 963b7169ed38 | 120074/212/0/0 | 959443660844 | L212 · 9da8900560f4 |
| A242 facts-and-boundaries.yaml | 4b059946ecca | 85452/230/0/0 | 259be31181a2 | L230 · 00edf4719017 |
| B242 kernel-fat32-fsinfo-views-paths.dot | 796bbeaa1d07 | 116301/256/0/0 | 6107c7322b7a | L256 · 9ef73d93394d |
| D242 deferred-findings.yaml | b598ce42ceb0 | 1896309/1004/0/0 | bd6ab465a98b | L1004 · 9bd1f8f38a8a |
| E242 evidence.md | b91310349216 | 131019/330/30/120 | e60eb46c8d46 | L330 · da5fbd93c437 |

作者首次 G00 在 14:21:28，PR16 79/0/1，PR17 485/0/30，226 条定评、正 829 负 2665。X18 于 14:53:59、作者本人 14:55:36 各自完成 G04，PR17 486/0/30，227 条定评、正 830 负 2664。两套固定与活动 Contents、API Blob、D242 两组各两份原始内容均与固定六件相合。作者 14:56:14 具名停笔，G04 原件 e114d3ffcd65，停笔原件 6d01f7e1e05c。后继首门以三件真实发表后的新回读为准。[242 作者交付](https://github.com/08822407d/MyOS2/pull/17#issuecomment-8114259119)

独审 MYOS2-LEAD-002-CODEX-REVIEW-242／01a2b649-8c17-7002-baba-86b5e82018f4，gpt-6.2-astra / max，上海 15:21:24.560323 署 I242，主线 15:22:55.967075 采纳。原交回 fc32cb085cbf，采纳件 ec1b39d9b35d。静态技术 PASS_BOUNDED_SOURCE_MODEL，正式 RETURN_DOCUMENTATION。242 原冻 133/2/92/227，独审按原签闭 R241-01、R241-02 与 D00-241，首退 R242-01，D00-242 OPEN。审后 135/1/92/228。四数依次为已闭文档、开放文档、技术待证、合计。

242 原签顺序见 I242.L24–41。A、B 14:27:15.758794、14:27:19.236672 先后签，另次回读 14:27:22.668596（6060c4693c4d），91 门比较 14:36:59.185026（649f174a17a6），U242 首登 14:37:12.645596（00afe38a196b），随后 D、T、E、M。A242.L61–229 和 B242.L73–254 各 156/113/43/113，三案 V02/V03/V12 各图合计 39/28/11/28。既有技术门的原比较为 0 等价、19 相关、72 独立。

## 固定源码、题设和用途

本题取 time 提交 a039d9803ade，同查直接 master 265f8a5a04cd、历史 master e8e60cd19540。三版分别由完整 ref、提交对象区分。下表三版 Blob 对应一致。

| 简称 | 仓库相对路径 | Blob | 字节 / LF / 短签 |
| --- | --- | --- | --- |
| R | mykernel/include/uapi/asm-generic/pci_regs.h | c94ea649681d | 61841/1136/2b63a298f700 |
| P | mykernel/include/linux/device/pci.h | ea7f708f9879 | 105777/2815/775cc51862f7 |
| C | mykernel/drivers/pci/common.c | 7269327c8910 | 19874/737/4df8fe14f758 |

固定主线 552830d984fc 的 248 份现存后缀 -contract.md 全文中，七个完整词 PCI_MSIX_TABLE_BIR、PCI_MSIX_PBA_BIR、PCI_MSIX_FLAGS_QSIZE、PCI_MSI_FLAGS_QMASK、PCI_MSI_FLAGS_QSIZE、PCI_MSIX_ENTRY_VECTOR_CTRL、PCI_MSIX_TABLE_OFFSET 均为零命中。306 号讨论 BAR 槽布局，309 号讨论 PCIe 负载及读请求，311 号讨论功率预算三槽。本题的对象是两种传统能力的控制布局和描述字各自导出的坐标。查三版 mykernel 全树，以七词加 msi_cap、msix_cap 九词逐词、逐版列实际路径、行、性质与各自次数。三版并集各十处，R.L308/309/324/328/329/331/333/341 和 P.L527/528。R.L333 是废弃别名对 PBA_BIR 的真实再次出现。

P.L500–709 为 struct pci_dev 的类型定义，L527–528 是两个 u8 位置字段，L607–608 是另外两个单比特成员。P.L906–913 的条件与函数、P.L1771–1785 的条目及 API、C.L694–710 的调用均取其行注释性质作普通路径材料。列出具体定义、声明、注释和使用各自支持的命题，分别登记。硬件能力原字与 C 结构成员之间的实测赋值、向量分配及中断交付不在普通模型内。P2 正式引文仅用下列二十处。R.L209/214/226/231–233、306–320、323–342 的常数和精确槽语义逐个绑定到 T 的有型用途，包括 +8 的三义、+12 的不同坐标、两描述字各自的低三位和偏移、高半部的条件、MSI 数据宽度、表项四个相对子槽和 12 字节能力头。使能和屏蔽都作为原位事实保留。

w=8 位字节，k、p 为 u8，c 为 u16，t、u、v 为 u32，i 为非负整数。p 是题给能力的配置空间起点，t、u 分别是 MSI-X 表和 PBA 的两个独立给定描述字，v 是同一题给表项的向量控制字。三者各有存在位。计算使用无截断普通非负整数，输出表坐标及位坐标只以 BAR 编号和 BAR 内相对值给出。题设把 MSI-X 的 q 当成最后一个可取索引，试算容量 q+1。BIR 0–5 可继续取抽象坐标，6/7 停在原描述。PBA 取每字节八索引、低位起数。这三项为题给规则，源码掩码与步长另行取证。MSI 两个队列编码只报原码，分别保留能力码与配置码。举 V09 说明数学加法何时超 u32。输入表与方向表为唯一固定题材。给定值以外的真实配置、BAR 内容或待决位值均留未结。

### 十六案

k/p/c/t/u/v 栏按十六进制读取，i 栏十进制。— 表示该输入缺席。取值为零、字段假和缺席分别编码。每一行独立。

| 案 | k | p | c | t | u | i | v | 覆盖 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| V01 | — | 40 | c03f | 00001000 | 00002001 | 1 | 00000001 | 能力号缺席，其余槽仍有值 |
| V02 | 10 | 40 | 0000 | 00000000 | 00000000 | 0 | 00000000 | 另一传统能力号 |
| V03 | 05 | 50 | 0000 | 00000000 | 00000000 | 0 | 00000000 | 32 位，两个控制编码为零 |
| V04 | 05 | 50 | 0093 | — | — | — | — | 64 位，逐向量掩码槽缺席 |
| V05 | 05 | 60 | 0157 | — | — | — | — | 32 位且有掩码槽，比较两个队列编码 |
| V06 | 05 | 60 | 01c5 | 00001002 | 00002001 | 0 | 00000000 | 64 位且有掩码槽，异族输入齐备 |
| V07 | 11 | 70 | 0000 | 00000000 | 00000000 | 0 | 00000000 | 表、待决位数组与控制位均含零 |
| V08 | 11 | 70 | c03f | 00001002 | 00002081 | 63 | 00000005 | 末项，两个 BAR 编号不同 |
| V09 | 11 | 70 | 87ff | fffffffd | 00000107 | 2047 | 00000002 | 末项加法超 u32，待决位数组编号 7 |
| V10 | 11 | 70 | 4007 | 00000201 | 00000302 | 8 | 00000001 | 索引首个越界，布尔假仍有值 |
| V11 | 11 | 70 | 8008 | — | 00000403 | 8 | 00000000 | 表描述字缺席，只给待决位数组 |
| V12 | 11 | 70 | 4007 | 00000506 | — | 7 | 00000001 | 表编号 6，另一描述字缺席 |
| V13 | 11 | 70 | 4007 | 00000503 | 00000601 | — | 00000001 | 索引缺席 |
| V14 | 05 | 50 | — | 00001000 | 00000000 | 0 | 00000000 | 控制字缺席 |
| V15 | 11 | 70 | 0003 | 00000400 | 00000801 | 1 | — | 表项坐标齐全，向量控制值缺席 |
| V16 | 11 | — | 0003 | 00000400 | 00000801 | 2 | 00000001 | 能力基址缺席 |

### 十三条方向、守卫和类型

A 从数值、位掩码及字段坐标正向计算，B 从每个给定原数的独立定宽小端字节及其位权、余数/整除重建，各具独立实现和原始输入。i 为普通索引。B 用自己的节点名和 case 属性，从 DOT 原文本重取十三条实际有向箭头。B 从固定输入表的小端字节独立解位。比如 MSI-X 的 q 由 c 的低字节及高字节最低三位组成，BIR 与对齐偏移由描述字最低字节的余数和高字节权值重建。表项内四个坐标由每项两组各八字节的跨度和四个字段次序复算。编号对应两图同一语义，不能从 A 的结果转写 B。表中取最左候选为实箭头尾，输出为头。每格按左到右**先核该候选和紧随的条件，再接触下一候选**。对派生节点先核有值，再核括号中的条件。遇首个不可用或不通过即停，分别记原输入缺席、上游缺席与条件不成立。两个描述字可独立到达。第 11、12 边读取同一第 10 边的索引判断，两个 BIR 检查各属自己的描述字。

| 边 | 有序候选（含条件）→ 输出 | 输出原型与规则 |
| --- | --- | --- |
| E01 | k → kind | 枚举 MSI(05)、MSIX(11)、OTHER(其余)。缺席 k 停。 |
| E02 | kind(为 MSI 或 MSIX),p,c → ctl | 元组 (kind,p,p+2,c)，控制槽是能力相对 +2。 |
| E03 | ctl(kind=MSI) → m | 元组 (p,使能 bool,能力码,配置码,宽址 bool,有掩码槽 bool)，分别取 c 的 0、1–3、4–6、7、8 位。 |
| E04 | m → m_slots | 二元组 (低地址槽 p+4,16 位数据槽 p+(宽址时 12 否则 8))。输出是坐标。 |
| E05 | m(宽址) → high | 非负整数 p+8，高地址槽坐标。 |
| E06 | m(有掩码槽) → mask_slots | 二元组 (掩码槽,待决槽)，窄址用 p+(12,16)，宽址用 p+(16,20)。 |
| E07 | ctl(kind=MSIX) → x | 元组 (p,使能 bool,全屏蔽 bool,q)，依次取 p、c 的 15 位、14 位、低 11 位。 |
| E08 | x,t → table | 三元组 (p+4,t 的低三位,t 清低三位)，保留所有原 BIR。 |
| E09 | x,u → pba | 三元组 (p+8,u 的低三位,u 清低三位)，两槽原料分别核。 |
| E10 | x,i → bound | 三元组 (i,q,i≤q)。先核 x，x 缺席即停。x 已到但 i 缺席也停。两者都有值时，比较为假仍输出该元组。 |
| E11 | table(BIR≤5),bound(判断为真) → entry | 五元组 (表 BIR,z,z+4,z+8,z+12)，z=表偏移+16×i。四个坐标依次为低地址、高地址、数据和向量控制。 |
| E12 | pba(BIR≤5),bound(判断为真) → bitpos | 三元组 (PBA BIR,PBA 偏移+⌊i/8⌋,i mod 8)，给相对字节和字节内位号。 |
| E13 | entry,x,v → mask_pair | 四元组 (表 BIR,向量控制槽相对坐标,全屏蔽 bool,v 低一位 bool)，记录两个各自来源的位。 |

A、B 每案每边各有一格，保留有序候选的类型/值/原坐标、各守卫的到达与布尔、首次停止坐标和原因、已消费的有序前缀、类型化输出与坐标及事件。完整候选表是静态清单。实际消费只记通过可用性并读了值的候选（包括读值后布尔门失败的那一项），缺席项不计消费，失败项之后的候选为未达。按边、案、样本分别从最终文件再算，四数为格/有值/缺席/输出事件，每个有值产生一次事件。两图分别共 208/79/129/79。16 案有值数依次 0/1/4/5/5/6/9/9/8/6/6/5/5/1/8/1，13 边有值数 15/12/4/4/2/2/8/7/7/7/4/4/3。V06、V08、V11、V15 每图样本 52/29/23/29，各边样本有值 4/4/1/1/1/1/3/2/3/3/2/3/1。两图全量 416 格、样本 104 格。每案、每边及样本交叉格仍逐一对值、端点和首停。计数相同不能替代比较。

### 二十处正式定义体及普通路径

Q01–Q19 的完整定义就是 R 中所列单行宏，Q20 的完整定义 P.L500–709，精窗位于 struct pci_dev 定义体内。T 按 Q 记录命题、源路径/版本、完整定义和精确物理窗、固定链接、原型/原值及使用坐标。E 从已签 T 的逐个实际键、原值、对应物理行和末签取证，逐处给路径与符号、逐字 1–5 行、原行尾短签、实际用途、支持到何处。引文以 byte/LF/CR/TAB 含原行尾校核。普通注释、文件作用域初始化及题给的索引、BIR、位图约定各另列普通证据与边界，均不进入 Q 计数。正式标签只在 E 具名取证处出现，其他五件各为零。历史 Q18 的补证以原文位置、标签的行短签和原类别登记，避免在新六件复制旧标签。

| 槽 | 符号 | 正式精窗 | 含尾短签 | 具体命题 |
| --- | --- | --- | --- | --- |
| Q01 | PCI_CAP_ID_MSI | R.L214 | 08098f255393 | MSI 的传统能力号 |
| Q02 | PCI_CAP_ID_MSIX | R.L226 | 1ddfaff172ce | MSI-X 的传统能力号 |
| Q03 | PCI_MSI_FLAGS_ENABLE | R.L307 | a80c92511036 | MSI 使能位掩码 |
| Q04 | PCI_MSI_FLAGS_QMASK | R.L308 | 81c2f944815c | 能力队列编码掩码 |
| Q05 | PCI_MSI_FLAGS_QSIZE | R.L309 | 2173a965a1e0 | 配置队列编码掩码 |
| Q06 | PCI_MSI_FLAGS_64BIT | R.L310 | 7af011c112fd | 地址布局选择位 |
| Q07 | PCI_MSI_FLAGS_MASKBIT | R.L311 | 13d26ec997ec | 逐向量屏蔽布局位 |
| Q08 | PCI_MSI_DATA_32 | R.L315 | d23d5bab7a21 | 32 位布局的数据槽 |
| Q09 | PCI_MSI_DATA_64 | R.L318 | f3d2fdb8ce38 | 64 位布局的数据槽 |
| Q10 | PCI_MSIX_FLAGS_QSIZE | R.L324 | 248132e312c8 | 表大小原字段掩码 |
| Q11 | PCI_MSIX_FLAGS_MASKALL | R.L325 | 6e14f9f5b97c | 功能级屏蔽位掩码 |
| Q12 | PCI_MSIX_FLAGS_ENABLE | R.L326 | ee4cc954e069 | MSI-X 使能位掩码 |
| Q13 | PCI_MSIX_TABLE_BIR | R.L328 | da3474aaed37 | 表描述字低三位 |
| Q14 | PCI_MSIX_TABLE_OFFSET | R.L329 | 847562f9c6d2 | 表描述字的 BAR 内偏移掩码 |
| Q15 | PCI_MSIX_PBA_BIR | R.L331 | b314ccb57b03 | 待决位数组描述字低三位 |
| Q16 | PCI_MSIX_PBA_OFFSET | R.L332 | 2629637e957c | 待决位数组描述字的偏移掩码 |
| Q17 | PCI_MSIX_ENTRY_SIZE | R.L337 | dd729685ac79 | 每表项步长 |
| Q18 | PCI_MSIX_ENTRY_VECTOR_CTRL | R.L341 | 73d313f6b310 | 表项内控制字偏移 |
| Q19 | PCI_MSIX_ENTRY_CTRL_MASKBIT | R.L342 | 206cb7628796 | 控制字逐项屏蔽位掩码 |
| Q20 | pci_dev | P.L527–528 | d0b2e231ab4b | 结构体内两个 u8 能力位置字段 |

## R242-01 的补证与 D00-242 的独立判词

R242-01 首退原件为 R242-01-first-review.json，SHA 短值 e0c6349f0557，MYOS2-LEAD-002-CODEX-REVIEW-242 在上海 15:14:37.897073 首签。其 L13、14–35、36–65、66–75 各为发现、五项要求、七组原证及计数和重开条件。公开原处 I242.L120–149、608、610、662。原规范以 PROTO.L28、工作令 L543 判正式定义体。原合同 C312.L163/L184/L235 的含尾短签为 1dac8cc7cfd1/6e991dfbbc85/54dc4403ea96，要同时保留原合同指定的路径槽和正式 P2 口径。

| 证据 | 直接原物及窗口 | 应签明的事项 |
| --- | --- | --- |
| Q17 | time@a039d9803ade 的 mykernel/fs/fat/namei_vfat.c，完整 L297–300，L299 为 27db136c82e7。T242.L105、209，E242.L303–313。 | vfat_fill_super 的函数体中出现调用。路径与正式槽各自有据。 |
| Q18 | 同提交 mykernel/fs/fat/myos_fat32.c，完整 L499–505 为 7d9b6c799d51，L501–503 为 f6245b6a45a9。T242.L106、210 的行签为 18527455027b、9185528ce7f7。 | 已定义的 fs_type_s 用来定义 FAT32_fs_type 对象。花括号内给名称、标志和 read_super 初值。保留名称/回调的普通路径命题，只据该原窗的正式资格为否。 |
| 源文到标签 | E242.L70、79、315–327，尤核 L319（e15f3ba49701）、L321（130b794ec5d1）、L324–326 含 CRLF（f6245b6a45a9），与 T 的 Q18 原键和 T242.L212 末签并读。 | 分别记录命题、分类、原标签、实物比对及形式效力。Q18 为真实逐字命中。 |
| 消费与汇总 | E242.L49/70，M242.L151–152/172/178/183/187，及两件实际末签。作者 selfcheck.json L27–39、author-handback.json L17–18、author-stop.json L87，具名独审 I242.L5/120–149/608/610/662、原首退 L66–75。 | 给表中每个实际出现的固定原行、原类型/原值、含尾短签、原签人及时间、此次复核类别。区分物理引文数、路径陈述、正式通过、原自检或原发表收据。对全部六件及交回、停笔、采纳做同义搜索。发现其他派生出现逐项补入，不把同词异义当错。 |

243 作者对冻结的 18 个旧槽逐槽重开 I242.L126–143 的对应窗、E 原逐字标签与 T 原用途，保留物理 18、逐字匹配 18、正式通过 17、普通路径 1、旧作者 P6 18/18/0、独审 18/17/1 六项。D 给逐出现补签与总账，T 显示 Q17/Q18 对照，E、M 由已签文件再验。对每个有自检汇总的出现分别从来源分类重算。M/T/A/B/D/E 的旧物理标签分布 0/0/0/0/0/18，按正式通过为 0/0/0/0/0/17。新六件独计 M/T/A/B/D/E 的 0/0/0/0/0/20。若有人主张原 Q18 具正式资格，须另列同一命题合规则定义体的实际 1–5 行或明确覆盖该对象的有效规范，签明新证与旧窗效力。不得把其他符号的一般类型定义或一段未消费的注册代码拿来替代原命题。

R242-01 的闭合条件为原判据、逐槽结果、各实际出现、前后计数及两个来源命题全部对上，作者只交补证。243 具名独审独立复开补证、逐个发生处、源体及原回执，在自己的签时据实给 OPEN 或 CLOSED 并列决定性原窗。D00-242 的原冻结候选为空（D242.L440、442），原独审集合 OPEN、成员恰 R242-01（I242.L149、608、610）。独审另签集合成员、各布尔、集合原判据与本次决定，全部原成员实闭才签 D00-242 CLOSED。D00-243 单列本期自己的文档集合，技术门不作其成员。以上均不改写原件或倒签。

## 历代原签与 243 的逐门比较

统一结果根为 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/。C311 是主线 286e07656387 的 agent-workspace/lead/MYOS2-LEAD-002/311-kernel-pcie-power-budget-records-contract.md，Blob 0c775f574de8。D242 的 /source_versions/<原别名>（L26–228）直给 path、version、ref、原物五数和 Blob。为内嵌独审时还给 embedded_in、outer_lines、byte_offset_zero_based。用原别名在此读直达原件的路径和版本，再在该版本取原字节。私有首笔在具名原作者或独审的当批封存件中按本合同给的全文件名、签人、时间和摘要直取。243 各成品分别列本件实际消费的原物、版本、定义/用处精窗、原值类型及含尾签。允许共用去重的直接索引。每个消费点保留自己的来源键、原始位置、用途、签时与取证结论。

| 对象 | 初发原路径、定位与验收 |
| --- | --- |
| 228 个限定 ID | I242.L381–608 每行六原列，保留完整原句和两代具名签词、限定 ID、物理行/行尾、行短签及末签 L662。前 226 行顺序 j=0..225 对 I241.L(517+j)、AD241.L(603+j)、D242.L(447+j) 的原六列，前 223 行兼对 I240.L553–775、AD240.L637–859、D241.L432–654。I242.L605–606 取 R241 原退和本次实闭，L607 追 FIRST242.L10、D242.L888–907，L608 追 RET242 的 L2–13 及真实 E242.L321。按现行位序从原行重数 135/1/92/228。每个 ID 另写 243 处置，不用汇总代各签词。 |
| 69 份初发 D | C311.L201–267 给 174–240 每份目录、提交、Blob 与短签，均取该目录的 deferred-findings.yaml。241 为执行 3dbc6507b24f 的 kernel-pcie-power-budget-records-241/deferred-findings.yaml，Blob 797d9ad2d5f1。242 用上表 D242。D242.L674–741 可逐份进入原字段。242 的本时代十个显式头字段在 L9–17、19，八个尾签字段在 L1004。直接比原件共 450 个早期历史字段、140 个后期显式头字段、105 个尾签字段。保留各时代的缺键、真实署名、签时、路由和首笔。 |
| 92 个初发技术根 | C311.L273–362 列 90 个限定 ID、原根键、原物行窗、键序与门据。91、92 分别是 D241.L937–957、D242.L887–907 的 /new_technical_gap。D242.L743–833 的 /technical_gates/<ID>/source、original_fields、ordered_criteria 直指前 91 根的实际字段和键序。第 92 根首二十键与 FIRST242.L2–5061 的原头二十键逐项同序同型同值，比较键依次为 scope、authorization_needed、evidence_needed、reopen_when、related_prior_scope。92 根有 1228 个直属字段（803 字符串、79 映射、216 布尔、98 数组、32 整数），319 项原序比较判据。直接回初发读出值，不把前批比较当本批判断。 |
| 27 期冻结及审后签 | 216–240 的原审行与末签 C311.L370–394，241 与 242 从 I242.L276–301 及 I242.L381–608/610/662 追到分期初发 D 实际作者冻结、当期具名独审全文和各自末签。前 26 期在 D242.L835–860，新增 242 作者四数 D242.L437–438，独审 I242.L7/610。逐期原行签和四数各存。保留 AD217.L189 首 G00 早于末段及 AD218.L214 实读后才取 G00 两个实际时序。 |
| 42 组签定原图 | C311.L400–437 指 223–240 及 224 补 223 两图的原提交、相对路径及图窗。241 的 A241.L75–243、B241.L81–262 加各自末签 L244/L264，242 的 A242.L44/47–229、B242.L45/73–254 及末签 L230/L256。I242.L307–346、D242.L862–866 给前 40 组，执行版本由上列别名直取。42 组共 5206 个原格、1470 个样本格。逐组复提实际方向、端点、候选/实际消费、输出坐标、值与事件以及全量、分案、分边、原样本四数。224 补 223 的 B 物理边 L1_R223、L4_R223 与逻辑边另列，保留首次修正。 |
| 35 份签后消费 | 236–240 从 C311.L439，241 从 FIRST241./graph_origins、D241.L956、T241.L47、E241.L90、M241.L132，242 从 U242-first-record.json L51–5060、D242.L906、T242.L107、E242.L51、M242.L167。D242./retained_historical_graphs/prior_consumers（L864）给前六期原针。七批各 5 份，逐期 420/390/360/360/360/390/390，共 2670 格。每一份重取其确实消费的原图、原样本值与坐标、原签、先后、用途及物理行，样本与图格互证。 |
| 历史具名退回与判闭 | 直接取 D242.L868–886、I242.L350–372 给的原退、原补、原判及末签。保留 R231-01，R232-01 的 27/27/16/30 及 R232-02，R233-01 的 1518=1484+34 和补窗 28，R234-01 五签，R236-01，R237-01 的旧 45 次/12 版本/42 列/35 欠精窗/9 欠版本及十六引文，R237-02 的 C307 空 L320/正 L321 与 D236.L441–461，R239-01 图提前编号、88 门/299 判据及首二十键，R239-02 十九槽旧 E/T 和新补。R241-01 的 222 初发原四键、六旧签及新补在 D242.L908、I242.L151–176。R241-02 按 D242.L911–1003 的 78 条 DISTINCT 逐门实差与 12 项 RELATED 集合外原证，并对 I242.L151–265 原签、I242.L605–606 的签闭。D00-235/238/240 EMPTY、239 先开后闭、241 先开后闭和 242 当时态各保留。 |

授权观察行　若要把表算出的 MSI 配置槽或 MSI-X 相对坐标归于某次实际使用，须 Owner 单独授权指定构建和同一 PCI 功能的一次普通观察。证据须有功能、构建、所选传统能力身份与实际起点、原控制字。按实际所选格式核存在性、宽度和来源。MSI 支路须见地址布局、数据与可选掩码/待决槽的实际归属。MSI-X 支路须见两个描述字各自的原值与 BAR 归属、同一实际索引的表项及位数组坐标、控制位出典。另须有同次直接消费者对相关字段的实际采用与具名独立复核。按所选支路签。未获授权或缺原物即留待证。本合同给定坐标不提供观察许可。

逐门比较行　作者以本行及上行对 92 个初发根逐笔比 319 项有序原判据。每项写旧键、原型、原值或无损直达针、所读原行、该值对两门是否相同的具体含义，逐门说明旧对象、可共用与不能共用的证据、另授范围、实际缺口、两项阻断与重开条件，归为等价/相关/独立。特别回原物核 217 的配置头、222 的 b/d/f 坐标与实际访问、232 的根路由、234 的扩展头、236 的 BAR 槽、239 的能力及控制原字、241 的扩展预算选择、242 的 FAT 卷提示与真实分配。传统 05/11 的配置空间字、各自的 BAR 内坐标和同次直接消费者须逐门说明为何能或不能由旧证覆盖。取掉 ID、文件名、行号和摘要后，理由仍须能对应具体旧证。若旧条件含同构建、活动宏/路径、实读取值、先后或独审，要逐项保其原义。不得为省篇幅把原门缩写成一句或按主题批量判同类。

首次登记行　先具名完成无本期拟新增编号的 A、B，全件全部字节内均不得预号。另次重新打开二图实际原签、全部格和四案样本，保存真实原生返回与 104 格来源。完成 92 门比较，原比较笔具名留时。等价则复用原门，零新增。实际有独立差异且原门无法涵盖时方由发现者在本人原处首次登记最多一个技术限定 ID，记原身份、任务号、时间、配置、类型、事实、条件、两个阻断、比较和图签。授权/比较/首次登记/Owner 原令各定位本合同实在的唯一行及原行短签。FIRST、D、T、E、M 五个后签位置均按各自落笔时点实取原图，不把别人或上一签的复核记作本席重开。若复用，保留第一次等价决定的独立原笔与同样 104 格复核，不造首登。D、T、E、M 依序署名，真实新增首笔有序直属键、值、类型、引用及原签都可无损重开。五签共 520 次样本格消费，每签回原图而非逐代嵌套。作者冻结只可按实为 135/1/92/228 或 135/1/93/229，原开放文档和原集合待独立判闭。

## 六件交付与实际回读

第 243 批指定唯一结果目录 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-msi-msix-layouts-243/。实派作者完成本人阅读及首次 G00 后，一次交六件。各件完整元数据 task_id、track_id、followup_id、record_type、evidence_class、produced_by、本人规范身份/原生 UUID、模型与档位、UNATTESTED、上海时点、固定基线、状态、未结、该件 inputs_read、source_versions、source_ranges、实际消费索引及末签。每件从其最终文字按用处反查实际输入。导航窗、精确引用、全件版本、原签分别保存。可用含尾五数和有型直接指针压缩重复资料。旧 D 的聚合历史、旧 FIRST 的全量比较与旧 A/B 原格各保留在初发，不递归附进新根。长值的直接原针含固定提交/路径/物理窗、原键和原型、值签与行签，须在自检及独审阶段真正解回原值，并核键序/数组序、缺键/空、整数/布尔区别。各签件共同使用一个原物时，每件索引都记该物、所用精窗与本件用途。

| 文件 | 具名交付内容 |
| --- | --- |
| facts-and-boundaries.yaml | A，题给输入与候选坐标、13 条有向边、16×13 个原格、四类分计、独立首签。 |
| kernel-pci-msi-msix-layouts-paths.dot | B，重建小端表达并另算，保留 13 条真实箭头及 208 个可解析 case 属性、各守卫及分计、独立首签。 |
| deferred-findings.yaml | D，原冻与挂账、全部六列/技术根/历史图/判闭原笔、R242-01 补正和 D00-242 待判、实际首登或复用及 104 个原样本。 |
| kernel-pci-msi-msix-layouts.md | T，解释三种 +8 坐标，逐案/逐边算例、二十个有型用途、两种屏蔽位、普通路径、R242-01 补证、实物限证及本件已消费证据。T 签时 E 尚未成件。 |
| evidence.md | E，首部取已签 A/B 实物摘要、原样本、签时与行窗。重开先签 T 的有型键、使用行、原值、末签和本件输入索引。20 处正式引文各有独立固定原窗和实际用途，普通路径与原退回记录分开。 |
| MANIFEST.md | M 最后重开其他五件完整已签字节，列各 Blob、五数、末签与实际签文，原样本、逐件 P6、来源和阶段账。从最终原件再算全部汇总及 R242 补证。本人 G00、签前 P13 与后续另取 G04 各按实记。 |

G00。实派作者、独审和后继设计各自分段实读 28 项（含 16 项项目规范、MA 1.1-r10.359 及 Mne 所需局部），全段完整原生返回，另次确认含末段。三席分别重开实际发表版本的 C313、AD242（含 I242 全文）和同轮 K242，核原签与全文。压缩后首操作只读核私有进度、最后完整返回、实际断点与最新后决，单独返回后再续。仅实派作者在这些步骤完成后亲取首个 G00，不得提前取得或补造。核 242 停笔、在途与占锁、三件同轮 G04、四条完整远端 ref 及各自提交对象、执行唯一前父 5df11af3e106、2782 个旧树非目录项、目标六件全缺。四 ref 为 refs/remotes/origin/time、refs/remotes/origin/master、refs/remotes/origin/agent/MYOS2-LEAD-002 及 refs/remotes/origin/claude/dazzling-cori-q0dnyt。PR16/17 的两种正文、issue 评论/行评/评审全量无 since 翻至空页。字段 id/body/created_at/updated_at、UTF-16 正文长度、指纹及唯一正项、应缺负项逐一核实。

G01。三条启动原句均须重开逐字取原。agent-workspace/conventions.md 于 265f8a5a04cd L6 短签 35a326e1d050，agent-workspace/tasks/00-gpt-task-protocol-v2.md 于 552830d984fc L22 为 face5cd8d85d，agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md 同提交 L74 为 5b7332ae86e9。读取 mykernel/scripts/options_flags.cmake 全件 2658/84/0/87/67d64e8ae02f，末行无 LF，CMAKE_C_FLAGS 文脉 L57–70 的赋值 L58。该文件当前 L41/历史 L40，Blob 6019436417ad/69f129d529fe、行签 cbbe2a0a6613/c507a180ec1d。mykernel/debug/panic.c 两版 L79，Blob 2e9d5b195559/a66882bf491d、行签 fbc05cdd7f27/274d8814828a。time、直接 master 各同历史版核两对原句命中与交叉缺席 1/1/0/0。直接 master 与历史 master 的身份不得互换。各案仅签固定源和题设。

G02、G03。执行图签→重开→逐门实比→按需首登或复用→D→T→E→M 的先后。按真实落笔时间和原生位置核各环节。两图及每一后签件从冻结成品和直接原件逐案/逐边/逐样本复算。重开全部元数据与有型键、R242-01 逐出现补证及 D00。P1 扫逐件私径、凭据及长 SHA。P2 逐槽原定义内 1–5 行。P3/P4 给分支、配置、实际读取通道和原句。P5 列实际外部技术断言数。P6 从成品重数标签与类别，足额通过才签本批 20/20/0。M 写 read_channel、branch_canary_quotes、startup_selfcheck_quote、symbols_referenced、self_check.verified_claims/quotes_reconfirmed/downgraded_to_inferred。P7 写未结，P8 维持旧签，P9 选核 1/2/3/4/5/7/8/9/11/13。6/10/12 分别核外部断言、固定源差分、六件实际普通文件。P10 核交付类型，P11 第一波只作结构导航，P12 明列本题范围，P13 按本人实际可见模型和最近签前原生用量、最高单次输入、窗口署名。缺项写真实影响。阶段 2 仅固定源码文本与普通值。完整本地 P9、项目及项目脚本、预处理/编译/链接、Graphviz、VM/实机、实际设备及系统 I/O、安全测试、密码分析均 NOT_RUN。

G04。唯一发表人 X18 核预期头、force=false、单父快进，逐项保全旧树，只增六份普通文件。主线首先、原作者另次分别对固定提交、活动及固定 Contents、API Blob、候选原字节及原回执逐件核对，Contents 无内容的大件另取对应活动及固定原始字节。PR17 作者交付标记只许实际唯一一次。写后不明先核原笔，确未落盘才依 Retry-After 或第 63 号 10/20/40 秒退避，并记录原始响应。作者本人实际 G04 并具名停笔后才办独审。独审从普通原数及固定源另算，逐笔复开原签、原根与旧补证，分别签技术、正式判词、各原文档及集合。X18 采纳后将裁定、检查点与下一合同同轮发表并重取真实三件 G04 才入计数。

242 同轮新增标记对实有正 830、负 2664 的基线逐项核。主线本期提出 242 独审、限定技术通过、正式文档退回、首退 R242-01、上批 R241-01/R241-02/D00-241 实闭及 243 首发，合计八个新增正项。独立交回列出 80 个须缺席的标记。历史正项照原回执，不重发或列负。243 首发不配作者，不带暂停正项。

## 本席实读及签署

下表的序号均为本席原生返回的零起序号。规则共 28 项、13 段，末段亦经另次确认。本席具名读账 089214992a7c。每个序号均能定位上游原文与真实完整返回，范围含两端。

| 读项 | 原件 | 实读原行 | 含尾原物短签 | 本席原生序号 |
| --- | --- | --- | --- | --- |
| 01 | 00-work-order.md | 1–610 | 199d80aca4e3 | 29/34/39 |
| 02 | README.md | 1–52 | 3eacc59b473a | 39/44 |
| 03 | conventions.md | 1–63 | 78cf52c177ed | 44 |
| 04 | 00-gpt-task-protocol-v2.md | 1–117 | 3a38f239f4a8 | 44 |
| 05 | 18-deferred-findings-and-resume.md | 1–108 | 87611ad53e68 | 44 |
| 06 | 24-chatgpt-specialist-conversation-separation.md | 1–41 | 9fbdaf9a174b | 44/49 |
| 07 | 28-review-and-next-batch-same-turn.md | 1–45 | 3c4665950f27 | 49 |
| 08 | 63-github-write-retry-and-readback.md | 1–79 | a60f26834a71 | 49 |
| 09 | 79-work-package-sizing-and-pro-review.md | 1–68 | 4170527390d2 | 49 |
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

三份同轮发表物和本轮被采纳的独审原件按实际字节、物理行、含尾短签从本席原生返回复验。以下原生序号各自保留完整片段。AD241 的全部内嵌范围已计入。

| 原件 | 起止行 | 含尾片段短签 | 本席原生序号 | 实收 UTC / 原生行短签 |
| --- | --- | --- | --- | --- |
| C312 | 1–204 | adea3946ec80 | 117 | 2026-12-27T07:25:01.520Z / 0d4346f04d9b |
| C312 | 205–291 | f34ae1706dce | 122 | 2026-12-27T07:25:05.710Z / 7de29df54987 |
| AD241 | 1–307 | 7bdf3a51ebd4 | 127 | 2026-12-27T07:25:08.767Z / 8b306cc642da |
| AD241 | 308–513 | fa6ec7e607b4 | 132 | 2026-12-27T07:25:11.755Z / e0b87c15bbf0 |
| AD241 | 514–712 | a63d5c2ddd57 | 137 | 2026-12-27T07:25:14.586Z / 736677aaba1d |
| AD241 | 713–912 | 092e9d7d206e | 142 | 2026-12-27T07:25:17.895Z / 2bee0bce8de4 |
| K241 | 1–193 | d801ef86cf9c | 147 | 2026-12-27T07:25:22.924Z / 522b289d36fa |
| I242 | 1–193 | 4fac8013277d | 152 | 2026-12-27T07:25:26.393Z / 72695a89402c |
| I242 | 194–318 | 0f12693caab2 | 157 | 2026-12-27T07:25:29.259Z / 3768ec538ac5 |
| I242 | 319–511 | bfc3923a1e47 | 162 | 2026-12-27T07:25:33.054Z / 8af6e1a3ee78 |
| I242 | 512–662 | b0f281417413 | 186 | 2026-12-27T07:27:40.880Z / 597b6aee2605 |

本席另从 5df11af3e106、两套 G04 的固定与活动 Contents/API Blob、D 的两套原始通道、作者冻结原件及主线副本逐字节比对六件。对 69 个初发 D 的署名字段和 92 个技术根直属值按初发字节/原类型重核，复计本合同给出的各类基数。I242 的 228 行与前 226 个对照点均已定位。本席核算的是合同验收量，243 的业务结果与各未结门交由后续实派实例取证。

P13 取本席签前原生 token_count 第 374 项，UTC 2026-12-27T07:39:36.675Z，原生行短签 5a1d90bc82ff。累计 6511804/6127680/0/36242/5766/6548046，最近 179018/171714/0/74/0/179092，六数顺序为输入、缓存输入、缓存写入、输出、推理输出、总数。观测最高单次输入 240702，窗口 258400。

独立设计署名　MYOS2-LEAD-002-CODEX-DESIGN-243／01a2b661-da61-7bb2-a15f-cabdf41cf1ee，本轮 01a2b661-debb-7d63-b94a-878cf632e8c2，gpt-6.2-astra / max，UNATTESTED，仅现有订阅。上海 2026-12-27T15:40:05.759232+08:00。本席签设计合同，发表及正式接收由 X18 办理。
