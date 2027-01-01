---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-PCIE-LTR-L12-THRESHOLDS-246
batch: 246
contract_number: 316
record_type: pcie_ltr_l12_thresholds_contract
evidence_class: 固定源码原字、具名原件与普通数值
phase: 2
status: final
produced_by: gpt-6.2-astra
designed_by: MYOS2-LEAD-002-CODEX-DESIGN-246
signed_by: MYOS2-LEAD-002-CODEX-DESIGN-246
designer_task_id: 01a2b74b-765b-7232-bd08-383135369cc2
designer_turn_id: 01a2b74b-88a2-70e3-bc39-c05c0e59024d
client_model: gpt-6.2-astra
client_reasoning_effort: max
model_per_owner: gpt-6.2-astra / max
backend_attestation: UNATTESTED
subscription: existing_only
date: '2026-12-27T19:53:05.561519+08:00'
date_timezone: Asia/Shanghai
base_snapshot: refs/remotes/origin/time @ a039d9803ade
source_pin_short12: a039d9803ade
exec_parent_short12: 65de55f7a5ef
previous_release_short12: 4909d7899add
adopted_review_sha256_short12: 1efef241212e
owner_order_turn: 01a2b5da-6da0-7641-858a-1e63906db850
coordinator_task_id: 01a2b338-7bf8-76d3-a879-b443818f3c16
sole_publisher: MYOS2-A-X18
future_sole_publisher: MYOS2-A-X18
execution_status: HOLD_UNTIL_OWNER_RESUMES
author_assignment: UNASSIGNED
independent_review_assignment: UNASSIGNED
first_G00: NOT_TAKEN
first_item: NOT_STARTED
result_directory_state: NOT_CREATED
business_writers: []
design_P6: 0/0/0
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/315-kernel-pcie-link-power-fields-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-REPORTING-FIELDS-244-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-27-pcie-reporting-fields244-reviewed-pcie-link-power-fields245.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-power-fields-245/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-power-fields-245/kernel-pcie-link-power-fields.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-power-fields-245/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-power-fields-245/kernel-pcie-link-power-fields-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-power-fields-245/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-power-fields-245/evidence.md
- mykernel/include/uapi/asm-generic/pci_regs.h
- mykernel/include/linux/device/pci.h
- mykernel/drivers/pci/access.c
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
- agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
- agent-workspace/conventions.md
- agent-workspace/tasks/00-gpt-task-protocol-v2.md
- agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md
open_questions:
- R245-01、R245-02、R245-03 与 D00-245 四笔分别待判。
- 95 项技术门维持其原条件。实际 LTR 两类报告、L1.2 阈值的硬件采用需另授原证。
---

# 316　PCIe 的 LTR 容忍值与 L1.2 阈值

维护者在同一个 PCI 功能的配置快照中会遇到三组相近的字段。传统 PCIe 能力给 LTR 的支持和启用，扩展能力 0x18 分开记录 Max Snoop / Max No-Snoop，扩展能力 0x1e 的 Control 1 给 L1.2 的阈值及两种启用位。本批按三个独立基址追溯原字，保留两个容忍值、一个阈值及其各自的尺度码。在尺度相等时比较数值码的大小，明确等于、较小和较大三种结果。不同尺度只登记码差异。

## 办理次序与固定原件

Owner 原令定位行　X18 本端轮 01a2b5da-6da0-7641-858a-1e63906db850，原生 1395，上海 2026-12-27 12:55:20.772，「X17已归档。你继续推进10批次分析工作」。结合五批核回、二十批交接原令 01a277b3-3e3d-7212-8fe0-8889d75dea13 及工作令第 30、31 条。X18 唯一协调、唯一串行发表，gpt-6.3-astra / ultra。各席独立实例、仅原订阅、后端认证 UNATTESTED。

245 的裁定（逐字嵌入 I245）、检查点及本合同三件在同轮正式发表并全部实际 G04 后，241–245 窗才到 5/5、本代 5/20、X18=5。先停笔封账，保留 FIVE_BATCH_HOLD。X18 在本人原处另核最新 Owner 后决、实际回执、在途与单写锁，方可依同一十批原令另组 246–250，无需换代。现在 246 作者/独审均未派，首 G00 未取、首项未发起、成果目录未建、业务写者 []。250 三件实回读后停在 251 作者派出前，等 Owner 新令。若仍有工作，260、280 交接，300 或此前全完即止。历史 C12=9、C13=1、X14=22、X15=10、X16=20、X17=20。

lead@4909d7899add 固定发表 C315、AD244、K244，完整路径为 inputs_read 前三项。本席独立完整原生返回分别为 2、5、1 段，SHA-256 短 12 分别为 5723427320cd, 96552e505a6c, 074bdb56cf53。AD244.L86–592 的 507 行是原审 I244，短签 d77eb8a0ac11。I245 是 REVIEW-245 于上海 19:37:25.933442 具名的 524 行、139082 字节、短签 1efef241212e 的原件，五段完整。独审 UUID 和轮为 01a2b733-7b61-71a2-94b7-8c681afc1d9d、01a2b733-965c-7480-ad9f-7c1eb662dd7c。X18 于 19:38:04.639538 采纳。发表后用实际 AD245 提交、完整路径、内外偏移及原字重核同一 I245，不预填新提交。

245 六件在 exec@65de55f7a5ef，唯一父 2e03e7f85cb8，公共目录 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-power-fields-245/。本表五数为字节/LF/CR/TAB/全件 SHA-256 短 12，末行核含原行尾。全件逐一比固定 Git、作者冻结原件、主线冻结原件及 X18 和原作者两套 G04 的活动/固定 Contents 和 API Blob。D 在两套的活动/固定 Contents 均分别取保留的原始字节。

| 代号 | 文件 | Blob 短 12 | 五数 | 末行／含尾签 |
| --- | --- | --- | --- | --- |
| M | MANIFEST.md | 41c6b2cb81ed | 65491/73/0/0/0ebcc3ce5b63 | 73/66736d828e75 |
| T | kernel-pcie-link-power-fields.md | a33aa378f59d | 66039/131/0/0/b639ce3eff3b | 131/96aa969267a7 |
| A | facts-and-boundaries.yaml | f49254b636de | 372600/323/0/0/83bfdb736f53 | 323/a030cd180d0b |
| B | kernel-pcie-link-power-fields-paths.dot | 6256f56448c8 | 450327/383/0/0/73d7c93f4af7 | 383/e04a03935e5e |
| D | deferred-findings.yaml | 9e9a2d64b995 | 4357478/617/0/0/7c0c9c2ff009 | 617/29e33702e4ad |
| E | evidence.md | 63135f1fc8f7 | 80703/249/0/54/2631aa958e1e | 249/a5ec9ac86894 |

EXEC-105 的首 G00 在 18:45:18。六件共 5392638 字节，2794 个旧非树项同路径/模式/类型/对象，仅增六件至 2800。唯一正式回执 PR17 issuecomment-8118826645。X18 G04 为 19:08:17，作者另次 G04 为 19:11:15，停笔为 19:11:49.738810；作者 G04 原件 2e079e63a2d9、停笔件 8d0ba5f4ee0f。两套 PR16 评论/行评/reviews 页均为 82/0、0、1/0；PR17 为 100/100/100/100/92/0、0、30/0。原作者冻结 137/1/95/233、D00=[]；R244-01 于 19:29:37.390818 签闭，D00-244 于 19:29:46.008236 单签 true。限定技术 PASS_BOUNDED_SOURCE_MODEL，P6 21/21/0；正式 RETURN_DOCUMENTATION。审后 138/3/95/236，四数依次为已闭文档、开放文档、技术待证、总计。

## 246 普通值、定义与消费

固定 R＝mykernel/include/uapi/asm-generic/pci_regs.h @ a039d9803ade，五数 61841/1136/0/2973/2b63a298f700，Blob c94ea649681d。此前 251 份编号合同的固定目录已按文件名和正文整词检索核题界，表内 15 个 LTR/L1SS 专用名称在这些合同中整词命中为零。234 是扩展头，235 是速率与宽度，238 是传统 PMCSR，241 是电源预算选择，245 是两端 ASPM 与 CLKREQ。此题读取同一功能的三套字段。R.L642–649 对传统 v2 寄存器的文字是导航；本批只为题给版本码恰为 2 计算这组传统字段。所有输入是诊断算例给定的快照，未在硬件取值。

K(u8)、F(u16)、C(u32)、T(u16) 相对传统基址 B0 的偏移为 0、2、0x24、0x28。H(u32)、S(u16)、N(u16) 相对扩展基址 B1 为 0、4、6。J(u32)、Q(u32) 相对另一扩展基址 B2 为 0、8。每案三组都属于题给同一功能；C16/C17 用 B0/B1/B2=0x80/0x300/0x380，其余为 0x60/0x180/0x240。区分三者的地址空间内基址和宽度，显示有效字节范围和算术地址。LTR 结构长 8 字节，S 和 N 的末字节为相对 +5/+7。H、J 的高位保留原样，低 16 位独立认号；不追下一能力。F 的高位保持原始字。∅ 表示未给，0 是实值。

下列逐行定义是 23 个候选正式 P2 槽。按 R 的未展开定义行保留字节、制表符、尾 LF、独立短签。对三版整棵 mykernel 作精确整词检索，保留命中文件/行、逐字定义、活动/注释/别名及同名干扰。R 的掩码定义能支持字段几何；调用点出现情况另据固定源码实际归类，表中用处为本合同规定的具体有型消费。

| 槽 | 原符号 | R 物理行 / 含尾签 | 本题使用位置 |
| --- | --- | --- | --- |
| Q01 | PCI_CAP_LIST_ID | 209 / 9912d3d9e0af | K 的相对偏移，为零 |
| Q02 | PCI_CAP_ID_EXP | 225 / 95506c036354 | 传统 K 的识别值 |
| Q03 | PCI_EXP_FLAGS | 473 / 3b0803b3e564 | F 的相对偏移 |
| Q04 | PCI_EXP_FLAGS_VERS | 474 / 710b8e200c3d | F 版本码 |
| Q05 | PCI_EXP_DEVCAP2 | 650 / 509575639454 | C 的四字节位置 |
| Q06 | PCI_EXP_DEVCAP2_LTR | 657 / 7a80427cddde | C 的支持位 |
| Q07 | PCI_EXP_DEVCTL2 | 662 / 697546173a4e | T 的二字节位置 |
| Q08 | PCI_EXP_DEVCTL2_LTR_EN | 670 / 68e7f9a08a7a | T 的启用位 |
| Q09 | PCI_EXT_CAP_ID | 704 / efa5b88867b2 | H 与 J 各自的低 16 位 |
| Q10 | PCI_EXT_CAP_ID_LTR | 731 / 0b9e1f0d8883 | H 识别 LTR |
| Q11 | PCI_EXT_CAP_ID_L1SS | 736 / 642b093b06c4 | J 识别 L1SS |
| Q12 | PCI_LTR_MAX_SNOOP_LAT | 972 / 03a8f79aebac | S 的起点 |
| Q13 | PCI_LTR_MAX_NOSNOOP_LAT | 973 / 7adf38bf8f2d | N 的起点 |
| Q14 | PCI_LTR_VALUE_MASK | 974 / fd9f9f233dcd | S、N 各自的十位值 |
| Q15 | PCI_LTR_SCALE_MASK | 975 / cfb061e4e45c | S、N 各自尺度掩码 |
| Q16 | PCI_LTR_SCALE_SHIFT | 976 / 93b0ed5f2970 | S、N 尺度移位 |
| Q17 | PCI_EXT_CAP_LTR_SIZEOF | 977 / fe32ed96c369 | LTR 可定位窗口末字节与大小 |
| Q18 | PCI_L1SS_CTL1 | 1079 / a287d674e1be | Q 起点 |
| Q19 | PCI_L1SS_CTL1_PCIPM_L1_2 | 1080 / f9b5ba72435d | Q PCI-PM L1.2 启用位 |
| Q20 | PCI_L1SS_CTL1_ASPM_L1_2 | 1082 / 70645a4d1226 | Q ASPM L1.2 启用位 |
| Q21 | PCI_L1SS_CTL1_L1_2_MASK | 1084 / fa8cdc21f66a | Q 两个 L1.2 位的联合掩码 |
| Q22 | PCI_L1SS_CTL1_LTR_L12_TH_VALUE | 1087 / dcd1aab5f38f | Q 的十位阈值 |
| Q23 | PCI_L1SS_CTL1_LTR_L12_TH_SCALE | 1088 / 76082ada18e0 | Q 的三位尺度 |

两图为等价的独立表示。A 用掩码及右移；B 从自有整数按宽度拆为小端字节，由各字节逐位取数，用加权和重组并保留未用位。不得用 A 的案例结果填 B。S、N 各输出三元 (value10,scale3,other16)，A 分别取 w&0x03ff、(w&0x1c00)>>10、w&0xe000。Q 的阈值三元用 (q&0x03ff0000)>>16、(q&0xe0000000)>>29、q&0x1c00ffff；第三项保留低部启用位，另行读取两个模式。所有字段为题给无符号码，尺度码 0–7 原样保留；LT/EQ/GT 是同一尺度下左值与右值的码比较，DIFFERENT_SCALE 是已产生的枚举。这里没有尺度到纳秒的换算，也没有给出实际启用或进入 L1.2 的事件。

逐格从左向右考虑候选节点。先取节点的有型值；缺失记录 MISSING:节点，守卫不合记 GUARD:节点，两者都在该节点停止，后续列为未访问。依赖上游的缺失须回指原停点。有值者发出一个到目标的 OUTPUT，并留真值，即使值为 false、0 或 DIFFERENT_SCALE。失败格 output=null、actual_events=[]。每格显示依赖列表、访问前缀、未访问尾段、角色/宽度、直接源字/物理坐标、守卫和每个实际读、公式、产生的类型值与实箭头方向。两图每一条箭头由第一候选指向目标，其余操作数用有序属性列全。

| 边 | 按序操作数 → 目标 | 守卫、实际结果 |
| --- | --- | --- |
| E01 | K,F → version | K=0x10 后才取 F，给 F&15 版本码。 |
| E02 | version,C → support | version=2 后取 C，给 bool(C&0x800)。 |
| E03 | version,T → enable | version=2 后取 T，给 bool(T&0x400)。 |
| E04 | support,enable → devView | 依次实取两个布尔，输出有序支持、启用对。 |
| E05 | H → ltrID | H 的低 16 位，返回 u16，包括非 0x18 的已知值。 |
| E06 | ltrID,S → snoop | ltrID=0x18 后读 S，核 +4..+5，输出三码。 |
| E07 | ltrID,N → nosnoop | ltrID=0x18 后读 N，核 +6..+7，输出三码。 |
| E08 | snoop,nosnoop → snoopVsNon | 左 S 右 N，返回两者的码比较枚举。 |
| E09 | J → ssID | J 的低 16 位，返回 u16，包括非 0x1e 的已知值。 |
| E10 | ssID,Q → threshold | ssID=0x1e 后取 Q，在 +8..+11 拆出阈值三码。 |
| E11 | ssID,Q → modes | ssID=0x1e 后取 Q，输出 (bool(q&1),bool(q&4),q&5)，依次为 PCI-PM、ASPM、原掩码。 |
| E12 | snoop,threshold → snoopVsTh | 左 S 右阈值，只按两个尺度和两个值码比较。 |
| E13 | nosnoop,threshold → nonVsTh | 左 N 右阈值，规则相同。 |
| E14 | devView,modes → controlView | 依次实取消费的两个上游值，展平为 (support,enable,pcipm,aspm,masked)，其余槽独立。 |

18 案全部给原字。表末是该案每图应产生的输出数。B 须由表内原字独立还原小端字节；同时报告未消费的已给原字及其物理坐标，避免把未给或短路填作零。

| 案 | K | F | C | T | H | S | N | J | Q | 输出数 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| C01 | 0x10 | 0x0002 | 0x00000800 | 0x0400 | 0x20010018 | 0x0c2a | 0x0c28 | 0x0001001e | 0x60290005 | 14 |
| C02 | 0x10 | 0x0002 | 0x00000000 | 0x0000 | 0x20010018 | 0x0000 | 0x0000 | 0x0001001e | 0x00000000 | 14 |
| C03 | 0x10 | 0x0002 | 0x00000000 | 0x0400 | 0x20010018 | 0x0c2a | 0x042a | 0x0001001e | 0x20010001 | 14 |
| C04 | 0x10 | 0x0002 | 0x00000800 | 0x0000 | 0x20010018 | 0xffff | 0xfc00 | 0x0001001e | 0xe3ff0004 | 14 |
| C05 | 0x01 | 0x0002 | 0x00000800 | 0x0400 | 0x20010018 | 0x0c2a | 0x0c28 | 0x0001001e | 0x60290005 | 9 |
| C06 | 0x10 | 0x0041 | 0x00000800 | 0x0400 | 0x20010018 | 0x0c2a | 0x0c28 | 0x0001001e | 0x60290005 | 10 |
| C07 | ∅ | 0x0002 | 0x00000800 | 0x0400 | ∅ | 0x0c2a | 0x0c28 | ∅ | 0x60290005 | 0 |
| C08 | 0x10 | ∅ | 0x00000800 | 0x0400 | 0x20010018 | 0x0401 | ∅ | 0x0001001e | 0x60290005 | 6 |
| C09 | 0x10 | 0x0002 | ∅ | 0x0400 | 0x20010018 | ∅ | 0x0c28 | 0x12340018 | 0x60290005 | 5 |
| C10 | 0x10 | 0x0002 | 0x00000800 | ∅ | 0x0001001e | 0x0c2a | 0x0c28 | 0x0001001e | 0x00000000 | 6 |
| C11 | 0x10 | 0x0002 | 0x00000800 | 0x0400 | 0x00000000 | 0x0c2a | 0x0c28 | ∅ | 0x60290005 | 5 |
| C12 | 0x10 | 0x0002 | 0x00000800 | 0x0400 | ∅ | 0x0c2a | 0x0c28 | 0x0001001e | 0x40110003 | 8 |
| C13 | 0x10 | 0xfff2 | 0x00000800 | 0x0400 | 0x20010018 | 0x1800 | 0x1bff | 0x0001001e | ∅ | 9 |
| C14 | 0x10 | 0x0002 | 0x00000800 | 0x0400 | 0x20010018 | ∅ | 0x1400 | 0x0001001e | 0xa0000005 | 11 |
| C15 | 0x10 | 0x0002 | 0x00000800 | 0x0400 | 0x20010018 | 0x1011 | ∅ | 0x0001001e | 0x80110004 | 11 |
| C16 | 0x10 | 0x0002 | 0xffffffff | 0xffff | 0x00000018 | 0xfffe | 0xffff | 0xfffa001e | 0xffffffff | 14 |
| C17 | 0x10 | 0x0002 | 0x00000800 | 0x0400 | 0xabc10018 | 0xa800 | 0x0bff | 0xabc1001e | 0x48ff00fa | 14 |
| C18 | 0x10 | 0x0003 | 0x00000800 | 0x0400 | ∅ | 0x0c2a | 0x0c28 | 0x0001001e | ∅ | 2 |

全表每图 18×14＝252 格，格/有输出/缺席/实际输出＝252/166/86/166；按 E01..E14 输出数 15,12,12,11,15,11,11,9,16,13,13,10,9,9。独立四案 C03、C07、C14、C16 每图 56/39/17/39，按边输出数 3,3,3,3,3,2,3,2,3,3,3,2,3,3。双图合计 504/332/172/332，四案合计 112/78/34/78。检查两图各自的分案、分边、全量、样本与两种值模型，对照逐格重算的有型值、缺席原因和实际方向。

| 案 | E06 S / E07 N / E10 阈值 | E08 / E12 / E13 | E14 |
| --- | --- | --- | --- |
| C01 | (42,3,0) / (40,3,0) / (41,3,5) | GT / GT / LT | (true,true,true,true,5) |
| C02 | (0,0,0) / (0,0,0) / (0,0,0) | EQ / EQ / EQ | (false,false,false,false,0) |
| C03 | (42,3,0) / (42,1,0) / (1,1,1) | DIFFERENT_SCALE / DIFFERENT_SCALE / GT | (false,true,true,false,1) |
| C04 | (1023,7,57344) / (0,7,57344) / (1023,7,4) | GT / EQ / LT | (true,false,false,true,4) |
| C07 | ∅ / ∅ / ∅ | ∅ / ∅ / ∅ | ∅ |
| C09 | ∅ / (40,3,0) / ∅ | ∅ / ∅ / ∅ | ∅ |
| C13 | (0,6,0) / (1023,6,0) / ∅ | LT / ∅ / ∅ | ∅ |
| C14 | ∅ / (0,5,0) / (0,5,5) | ∅ / ∅ / EQ | (true,true,true,true,5) |
| C16 | (1022,7,57344) / (1023,7,57344) / (1023,7,469827583) | LT / LT / EQ | (true,true,true,true,5) |
| C17 | (0,2,40960) / (1023,2,0) / (255,2,134217978) | LT / LT / GT | (true,true,false,false,0) |
| C18 | ∅ / ∅ / ∅ | ∅ / ∅ / ∅ | ∅ |

C07 的三个能力来源均不能起算；C09 的传统 C 与 LTR 的 S 均缺失，H 仍为 LTR，N 可独立给值，而 J 低半字为 0x18。C10 的 H 是错误的 0x1e，J 正常且 Q=0；阈值全零与未取得阈值有不同记录。C14 的 N 与阈值尺度均为 5，S 缺失不妨碍 E13；C16 的两个数值接近上界，三个余数字段分别保留高/低杂位。C17 的 Q[28:26] 保留在第三项，两种 L1.2 位均为 false。

## 245 三笔补证及集合，各自判定

以下四笔都从尚未改动的原件出发。补证落在 246 六件的实际使用处。作者标各笔 PENDING_INDEPENDENT_REVIEW，具名独审自己查原值，在四个不同的实刻签 R245-01、R245-02、R245-03 和 D00-245。每笔列独立原证、旧值、补正值、实际判据、是否满足以及签人/签时。任一材料不足则该笔继续 OPEN，既有文档签闭和技术账保留原含义。I245.L133–136、513–515、517、524 给本期原判和落款。原独审 selfcheck.json 固定全件短签 89a565e76992，四原键及精窗如下。

| 原键 | 物理起止 / 含尾签 | 实际原判 |
| --- | --- | --- |
| R245-01_first_review | 2/181/375e17f3948b | 19:26:18.287257 / 8b1bf384741b |
| R245-02_first_review | 182/439/f84b50fe3dc6 | 19:28:04.538877 / 02506e3f5705 |
| R245-03_first_review | 3196/4678/21f5960c4a6b | 19:31:40.621903 / 6a341ef06e5e |
| D00_245_decision | 5044/5084/fa8fa9576ede | 19:32:02.455154 / OPEN，集合 false |

**R245-01　签时与计量。** 直接从 M245.L28 / e072a1bd6d9e 和 L73 / 66736d828e75 读到同一上海签时 19:03:23.147180。M245.L42 / ebbc422e9e32 的 /P13/native 指向作者原生 775（物理 776），UTC 11:03:23.406Z / 2f2d8d2f2a86，即晚 258820 微秒。原作者身份 01a2b717-2832-70b0-853d-176c536013ec，原轮 01a2b717-3e6b-74c3-a4b4-b33fb4d3eb6b。本席对原登记的 770、771、772、774、775、783、785 逐条按本人原生序号、原时和含行尾签比对。实际来源定位表如下。

| 作者原生序号 / 物理行 | UTC 时刻 / 原行签 | 当时可证明的动作 |
| --- | --- | --- |
| 770 / 771 | 2026-12-27T11:03:17.901Z / 96d247f63116 | 完整 M 样本返回 |
| 771 / 772 | 2026-12-27T11:03:17.911Z / 3694f32237d5 | 此前原生计量 |
| 772 / 773 | 2026-12-27T11:03:22.238Z / 325480360f77 | 开始成稿调用 |
| 774 / 775 | 2026-12-27T11:03:23.405Z / ddee46250f99 | 中间原生返回 |
| 775 / 776 | 2026-12-27T11:03:23.406Z / 2f2d8d2f2a86 | M 引用的计量 |
| 783 / 784 | 2026-12-27T11:03:34.546Z / 24675bbc17bb | 后续实际写件调用 |
| 785 / 786 | 2026-12-27T11:03:34.774Z / 2689d0ce5977 | 原生完整写件返回 |

六数顺序统一为输入、缓存输入、缓存写入、输出、推理输出、合计。771 的最近六数 403251/402723/0/125/33/403376，累计 32781278/32375763/0/62759/11417/32844037；775 的最近为 409292/403218/0/85/0/409377，累计 33190570/32778981/0/62844/11417/33253414。原窗口 475000。M 的样本取完、开始成稿、计量产生、署称时间和完整写件返回依次按绝对时转换和排序。保留 785 的真实返回边界；若当年的精确落签瞬间无法单独见证，留下未知。D、T 给旧签前可得的独立数和每项本次补证依据；E 回取相同原生行，M 只报本次实取完成后新的真实签时。每个新签事先独立冻结当刻可得原生 last/total 全六数、最高单次输入及序号/窗口、取数上下界、完整返回与原件键，再实际取时署名。独审独立重算时间差、数值、次序，保证声明用量原行真实存在于所称时间点前，核真实签人。

**R245-02　E/M 各件的真实来源用途。** E、M 各自 L14–16 的 inputs_read/source_versions/source_ranges 指称 P 和 X。P＝mykernel/include/linux/device/pci.h，X＝mykernel/drivers/pci/access.c，固定 a039d9803ade。每项先从该件头部和按件正文逆查，复核直接声明、署名、准确原键型值和本件消费处。

| 原件 | L14 / L15 / L16 含尾签 | P 窗 | X 窗 | 本件复查 |
| --- | --- | --- | --- | --- |
| E | 8242dfd1c6f5 / a77baa35bf6f / f6e62426df60 | 1913/1922/1834dff26a8e, 1924/1942/395ab7e8f54c | 339/351/06d6ed4278e3, 372/387/9fc7ea5a68e5, 413/422/4550d6fe7570, 448/457/3a132c344e11 | E.L29–32、37–249 原样本与 Q；T 的背景另在 T.L47 |
| M | cd791379c4d9 / 535c9a54b6fe / 05bd2aa21f57 | 1913/1922/1834dff26a8e, 1924/1942/395ab7e8f54c | 339/351/06d6ed4278e3, 372/387/9fc7ea5a68e5, 413/422/4550d6fe7570, 448/457/3a132c344e11 | M.L38、39、42、48、58–73 五件回读/计量/定义/正文 |

按 E←P、E←X、M←P、M←X 四个组合分别判，合计 12 个原窗次。T245.L47 / 68817baa7010 有逐窗实义：P.L1913–1922 是状态名注释、1924–1942 是接口/返回注释；X.L339–351 是注释角色分派、372–387 是注释寄存器分派、413–422 和 448–457 是注释 word/dword 宽度与对齐稿。原 E 与 M 的 P/X 直接消费均未定位，E 的 21 个正式槽都来自 R；M 的全件回读或索引是另一种用途。补证须逐对给实际直接字段及本件含尾行，或纠正为导航/间接并列有效中介（实际消费件、固定版、字段、类型、精窗）；不能另造旧用途。新六件从成品逐件反查所有直接来源，分开定义、应用、导航、全件回读的精确位置及原字符。D/T 写四对逐窗台账，E 独核表与定义槽，M 对照最终五件及自己的声明。独审须四对及十二窗分清、原 T/21 槽不混、新六件各自可回源才签此项。

**R245-03　回到实际首次发行的文档裁定。** 旧 138 笔历史文档来自 63 份当批原发审件。D245.L133–364 的历史行按原键定位。173–215 的 95 笔跨 37 份，旧 D 的引用实际止于 I/AD241–244 和 D244；其余 43 笔跨 26 份虽可从来源表命中文件名，还需逐笔读判词。保留在旧账时的状态。下表从实际固定对象直接核每个原审及内嵌独审、末行和逐笔原行；保留 I245 导航和本席另外查到的实质诊断窗。遇原定位只为目录、标题或一组 ID，总须另取该笔的原主张、当时材料、原处置与条件，不能把多笔列名当成分别作出的裁定。

下表路径均为 agent-workspace/lead/MYOS2-LEAD-002/reviews/〈原任务〉-review.md。每行先给原版、内嵌首末行/含尾签、全件尾行签。末列每段依次是该期 R 序号、D245 的行、原审物理导航行、独立定位的实质窗及其带尾签，均为实际发表外层物理行。内层行＝外层行−内嵌首行+1。外围原件版本和嵌入摘要逐份核，使用时另验每份头和实际具名落款。

| 期 | 原任务 | 首次发表 | 嵌入窗 / 尾行签 | 该期逐笔直达 |
| --- | --- | --- | --- | --- |
| 173 | CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173 | 9f88faad1f52 | 55–287/166997edb0d8，2a547796978b | 01:135:244→244–246/6dbe76ac132d |
| 174 | CORE-KERNEL-PACKED-BCD-174 | 1f892c961e2c | 86–413/f953f0327499，14053aa00d42 | 01:136:243→243/aec66a272b0d |
| 175 | CORE-KERNEL-RTC-CALENDAR-FIELDS-175 | a2dbc69c5058 | 89–354/dee71269161b，b2ecab96bb19 | 01:137:257→257/f83df07467eb；02:138:259→259/5b982096b2eb |
| 176 | CORE-KERNEL-WIDE-PRODUCT-SCALING-176 | 1e1ef89a2ac8 | 89–316/454de2fd7e12，8034b917bb36 | 01:139:220→220/0143815deb74；02:140:222→222/b20f3387abd8 |
| 179 | CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179 | ee2b7f4f92fc | 88–267/ff279f847f44，3e6b17149d33 | 01:141:193→193/27b00f6dd0ab；02:142:195→195/9890ed8282d7 |
| 181 | CORE-KERNEL-DEVICE-NUMBER-FIELDS-181 | 09e2f34ac907 | 88–295/f5884e8ee90d，31331478f485 | 01:133:192→192/2644d8b50cdb；02:134:194→194/d519e98273f2 |
| 183 | CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183 | bb6bf400ba90 | 85–282/53dda0c32d53，5bfd99da3482 | 01:143:195→195–197/47c4e5449bd0 |
| 184 | CORE-KERNEL-TTY-POSITIONED-OUTPUT-184 | ac29315d3aa9 | 88–311/b85b924093c5，f00c9dcdaac5 | 01:144:230→228/ba8038c65042；02:145:240→238/309ba8d25122 |
| 185 | CORE-KERNEL-ERRNO-NAME-LOOKUP-185 | 8a9405be31cf | 87–278/e9fefa43d774，2d5376c481f9 | 01:146:262→262–264/103667144fc6 |
| 186 | CORE-KERNEL-BITMAP-COMPLEMENT-186 | 0887d2907f15 | 88–326/c561cf431e62，2cd8fceb5cca | 01:147:308→308–310/3828d51bb025；02:148:314→314–316/93f95bc5d0b8 |
| 187 | CORE-KERNEL-FAT-ALIAS-CHECKSUM-187 | 831878d0be43 | 88–285/add4ad286260，22b14ca9d2d8 | 01:149:191→206–208/0dee064b8889 |
| 188 | CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188 | 476080339aea | 91–271/c2eb61aee662，21b879b66c71 | 01:150:251→251/340d89fd0581；02:151:255→255/5fbc4cbd9cff；03:152:259→259/399550f4bbdc |
| 190 | CORE-KERNEL-ATA-SECTOR-GEOMETRY-190 | fd514e880535 | 87–272/8a71f009927e，9dca2792a0f9 | 01:153:239→239/35c0d1313273；02:154:243→243/ee80a424f084；03:155:247→247/770699ad6b2a |
| 191 | CORE-KERNEL-ATA-MULTIPLE-COUNT-191 | 5390b44ae1b7 | 89–277/bf5ccb9b97eb，3b0a40c3390c | 01:156:263→263/a8f5ccd426d9；02:157:267→267/1408b3e48fef |
| 192 | CORE-KERNEL-ATA-TASKFILE-ADDRESS-192 | 6187c9b07a86 | 88–283/4c038717dc43，4a7cd33becda | 01:158:268→268/aab82aa92b57；02:159:279→279/06f0c3cdbc7f |
| 193 | CORE-KERNEL-ATA-FLUSH-CAPABILITY-193 | 9fd9d54f51f3 | 86–268/0769a9790356，3faaedaa2c6d | 01:160:264→264/6eddc732473b |
| 194 | CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194 | 8ee2bf4e7572 | 86–265/21d2e37ea505，873efd308737 | 01:161:255→255/0aceca4ee197；02:162:259→259/ae2d3adaa11c |
| 195 | CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195 | caebeb9420c1 | 87–310/8a29c2de3e27，656c67717d43 | 01:163:183→294/c619a0a8b31a；02:164:184→306/4eea4d1e264f |
| 196 | CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196 | 5b549d906a7a | 88–319/480d6a22d0da，340292cf5f79 | 01:165:182→289/7a151b149eee；02:166:183→313/5f0f6d86a26b；03:167:184→315/8534fba0b001 |
| 197 | CORE-KERNEL-ATA-SCT-CAPABILITIES-197 | dcf12cf07ceb | 91–240/f5bc8b5821d8，40ad56cc8ceb | 01:168:173→228/b02dc2a4692c；02:169:174→230/9828cfdc55eb；03:170:175→232/4e27f3507e26；04:171:176→234/446f578ce899；05:172:177→236/e3d3042929af |
| 198 | CORE-KERNEL-ATA-STATUS-RETURNS-198 | 5777d7682374 | 92–276/9e7147d8928e，d9b93e67ea72 | 01:173:136→266/5fc3247752f4；02:174:137→268/556d6ecfc2ee；03:175:138→270/962c9803f48a；04:176:139→272/368d6258130e |
| 199 | CORE-KERNEL-ATA-CACHE-SETTINGS-199 | 42ee771ca3c9 | 92–261/ca42d132c2fd，ebaf6bc75761 | 01:177:136→251/19fc0df4c88a；02:178:137→253/4bedbf211227；03:179:138→255/d36c5c539f34；04:180:139→257/4a9f6234642b；05:181:140→259/c384d04ec58e |
| 200 | CORE-KERNEL-BYTE-CASE-MAPPING-200 | d2e3f4811b40 | 92–241/44b52e167054，30038388e512 | 01:182:138→233/d9d6df141e07；02:183:139→235/705bfad82f4c；03:184:140→237/63295df35f57；04:185:141→239/f7e70c22ec6f |
| 201 | CORE-KERNEL-COUNT-PAGE-ORDERS-201 | 17cb6029fc54 | 92–257/a57734828cdd，cfc2c26da74e | 01:186:162→231/57aae903829b；02:187:232→232/d7aacfdbccdd；03:188:233→233/e875bbd4dd30；04:189:234→234/79b10483344c；05:190:235→235/be9e03c2b5d6 |
| 202 | CORE-KERNEL-CPU-IDENTITY-FIELDS-202 | 76ec37945991 | 91–285/901fc5f289b5，8acf2a6372a0 | 01:191:264→264/4b134f3834d2；02:192:265→265/6af74244276b；03:193:266→266/e04a468f53a0 |
| 203 | CORE-KERNEL-CPU-CACHE-GEOMETRY-203 | 966254729c45 | 95–273/faa0515f82b9，a1b9cfeac7a4 | 01:194:265→265/b33eaca2c8a9；02:195:266→266/cb4debd6c601；03:196:267→267/af2795739b19；04:197:268→268/67becfce931b；05:198:269→269/a67025239f9b |
| 204 | CORE-KERNEL-CPU-CAPABILITY-WORDS-204 | 53e9f690119e | 89–395/f998758c71dc，1e00c1cbc889 | 01:199:207→207/c90f6cc0bd63 |
| 205 | CORE-KERNEL-DENTRY-TYPE-STATE-205 | ab7c231e3cc5 | 87–494/3536dbbc42e1，8d666c000e53 | 01:200:341→285/fc8014fa84b9；02:201:303→303/5066e4cd8fba |
| 207 | CORE-KERNEL-SUPERBLOCK-STATFS-207 | f29e226b2445 | 87–408/643094b06afe，97e998753a23 | 01:259:266→161/3bfd5f5acb41；02:260:165→165/01ddc03e3429；03:261:266→169/d92700f9962d |
| 208 | CORE-KERNEL-TMPFS-INODE-CREATION-208 | e3dbed8061ab | 90–484/25fe0e8a833b，a3b63fcfcef3 | 01:263:157→318/d05ef54bc05c；02:264:322→322/ca807cc7ce1c；03:265:326→326/7992ece20ab8 |
| 209 | CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209 | c851c1021562 | 89–498/1821dd9c383f，f607d20d32a5 | 01:267:301→299/92561c08ad87；02:268:307→303/76154929a59a |
| 210 | CORE-KERNEL-MOUNT-TREE-PATHWALK-210 | 5e5f8bf45a27 | 90–498/9e7c827d35ab，867296ee2a8b | 01:270:299→297/62100499cb14；02:271:303→301/bc979a4145b3；03:272:307→305/82257232c17f |
| 211 | CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211 | 435d601a7cec | 92–447/71fd23fdcca5，60e6073c842a | 01:274:260→258/a94f7b55a98a；02:275:262→262/1c7c6fb34f9a；03:276:266→266/e889ad3f8d62 |
| 212 | CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212 | c65c97b5e1a8 | 94–479/9d4655d36cee，f88535bcf92d | 01:278:272→272/5e7eb91df8b1；02:279:287→287/7a8082bfae7c；03:280:291→291/c977d8e5341c |
| 213 | CORE-KERNEL-CDEV-RANGE-MAP-213 | 00e629e46a3a | 95–433/ca7d5728b991，0b053e48baae | 01:282:264→264/2a996c00091b；02:283:266→266/49438d40a6d0；03:284:268→268/28e11067c637 |
| 214 | CORE-KERNEL-HLIST-MEMBERSHIP-214 | 37b5348b63c1 | 92–430/d3e6b8bd40ba，831b27e90909 | 01:286:262→262/1b30894f23d3；02:287:264→264/0835db67c110 |
| 215 | CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215 | 10d0cab62e60 | 95–493/f32bd6017059，f5d13492ba92 | 01:289:301→301/f3d70f07312c；02:290:303→303/ca5c342c28a8；03:291:305→305/df738465767f；04:292:307→307/036e46a32931 |
| 216 | CORE-KERNEL-LIST-RANGE-DEQUEUE-216 | fb4ade2a42e6 | 93–477/3a80aea1dbf5，8ba3fb029ff1 | 01:294:158→280/1e7a30c90db5；02:295:159→282/b2f2c7ebb4de |
| 217 | CORE-KERNEL-PCI-HEADER-FIELDS-217 | 9f65da6ac127 | 92–470/e323736c187a，a30828a307cc | 01:297:272→272/29fee60cecc9；02:298:274→274/d5f59ce6774b；03:299:276→276/103cf0d73b21 |
| 218 | CORE-KERNEL-FAT-MODE-ATTRS-218 | 4efb1ded810c | 91–496/f5b4c63283e7，eb031003a0d9 | 01:301:293→293/6a3115fd872f；02:302:297→297/9ef82aeeafc4；03:303:299→299/cfd32a3ebf4c |
| 219 | CORE-KERNEL-UID-GID-PROJECTIONS-219 | 4b8a76aaa23b | 91–432/656f7706c54e，5b574924bdc6 | 01:305:238→238/f6c6ad8a273f；02:306:240→240/b02fcf1d181e；03:307:242→242/421ece9462c8 |
| 220 | CORE-KERNEL-NICE-PRIORITY-SCALES-220 | 0de5284423b3 | 91–557/04db3f37d1dc，b16489ed874c | 01:309:347→347/67516b299f9a；02:310:349→349/7b1b5b105f54；03:311:351→351/cc207fb15896 |
| 221 | CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221 | 2fd93f4a9be7 | 91–562/6f5976eb51bf，47544d5e6d73 | 01:313:338→338/54e4a67a5d8b；02:314:344→344/1d77cc601441 |
| 222 | CORE-KERNEL-PCI-FUNCTION-COORDINATES-222 | d5076b113920 | 87–738/2a33ce521b1c，14905e338469 | 01:316:237→237–239/da571303de76 |
| 223 | CORE-KERNEL-PENDING-SIGNAL-SELECTION-223 | 030112e58c5a | 86–747/66d7db4ed521，4f71a7882651 | 01:318:235→235–237/3238be2c1c4a |
| 224 | CORE-KERNEL-FAT-FIRST-CLUSTER-FIELDS-224 | f7e839029ad0 | 86–790/ad0304d79eaf，a8f1f213ebec | 01:320:316→316/aaef8157cfc4 |
| 225 | CORE-KERNEL-SIGNAL-MASK-WORD-EDITS-225 | 189fa8eb9d48 | 85–763/860d2d1093a2，11fb54909172 | 01:322:327→327–329/44f789e363f7 |
| 226 | CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226 | f136ed264db4 | 88–772/d5b0b7eaff65，e41921add542 | 01:324:335→315/bb8cf887cee8；02:325:325→325/143b8f31d06b |
| 227 | CORE-KERNEL-E820-MAP-LABELS-227 | 9f45df56fa73 | 86–765/b82777a8f338，3b412a4eab3a | 01:327:286→277–286/f13018491258 |
| 228 | CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228 | 4ebd588472de | 89–868/8c174a1b815b，19849ea51747 | 01:329:343→335/ccab1745561d；02:330:343→339/3f962ccb981c；03:331:341→341/f3b708bd47e0 |
| 229 | CORE-KERNEL-KTIME-ORDER-PREDICATES-229 | 4196f1a33f6c | 87–868/bf3a63f294f9，f2a5b1209873 | 01:333:373→375/4be5691ebe90 |
| 230 | CORE-KERNEL-FAT-ENTRY-CURSOR-230 | cc53830f3725 | 85–761/14c1d321eb04，4d4e54965a32 | 01:335:666→132/ce9e909184f7 |
| 231 | CORE-KERNEL-VFS-INODE-SUPERBLOCK-FLAGS-231 | eedaccd8a4c3 | 86–884/ea0b80afdeaf，834a12ce24c9 | 01:337:153→133–135/57baea905937 |
| 232 | CORE-KERNEL-PCI-ROOT-OPS-ROUTING-232 | 54addc3422bf | 87–1044/2c769b4ee5fa，15873018067c | 01:339:162→162–164/ce0667f3cd1a；02:340:127→280–282/072c8fda31ca |
| 233 | CORE-KERNEL-ATA-QUEUE-DEPTH-TAGS-233 | 32f69d0dab5a | 88–983/93ca053352bc，98229210bda6 | 01:342:127→163–165/eb0daa5cfdde |
| 234 | CORE-KERNEL-PCIE-EXTENDED-CAPABILITY-HEADERS-234 | 5921852b2a59 | 86–872/77d35209fa8d，c6b2a8f7bfc2 | 01:344:175→159–161/cd7d52e3f634 |
| 236 | CORE-KERNEL-PCI-BAR-SLOT-LAYOUT-236 | 1746af8b7482 | 84–847/a0c478fcb06e，fb54b3b359fb | 01:347:153→153–155/c8695fc94e83 |
| 237 | CORE-KERNEL-PCI-BRIDGE-ADDRESS-WINDOWS-237 | 5c0d1e365d34 | 87–898/785b89570ade，6489d207d4a3 | 01:349:177→177–179/764bb8e008b8；02:350:209→209–211/7fc166ba3af2 |
| 239 | CORE-KERNEL-PCIE-PAYLOAD-READ-REQUEST-SIZES-239 | 66a504e80238 | 86–890/695621c57499，6c3bd7a94cd8 | 01:353:163→163/e57bd06da93d；02:354:169→167–169/f829f264a33b |
| 241 | CORE-KERNEL-PCIE-POWER-BUDGET-RECORDS-241 | 552830d984fc | 87–912/48100fbcfb90，25544a03d0f5 | 01:357:164→164/6d65b85ab3a3；02:358:184→184/a527c6dad99b |
| 242 | CORE-KERNEL-FAT32-FSINFO-VIEWS-242 | 06253f424db5 | 86–747/c5228d82c802，5314f607ffe3 | 01:360:230→230/c6c664524fb8 |
| 243 | CORE-KERNEL-PCI-MSI-MSIX-LAYOUTS-243 | 041d0332cc3b | 86–611/29ac49105174，0a3221cc08a6 | 01:362:231→229–231/0b2c3de738df |
| 244 | CORE-KERNEL-PCIE-REPORTING-FIELDS-244 | 4909d7899add | 86–592/d77eb8a0ac11，fbca3834dbeb | 01:364:255→255/aa24ef05ade7 |

例 R181-01：D245.L133 / caa30e1d1cbc → AD181@09e2f34ac907.L192 / 2644d8b50cdb，尾签 L295 / 31331478f485。题给 C04 数学余量 16 与零数量早返后未求值的量分列。例 R195-01：AD195 的 L183 只列 ID，真正的 14 处字号来源在 L294；原表 R201-01 的 L162 同列五项，本项原诊断在 L231。246 的 D 每笔保留全限定 ID、原始版本、源文件、内外行段/字节签、真实初发判词、签名和当时处置、后来的结论、当前已闭/开放状态。对需用近邻原行解释的项增列实质行和判闭原句。以这 95 笔为补证主体，另复查 43 笔与当期三笔。T 至少从两种入账年代实抽并另举 R181-01；E 独立取原审及 D 的消费行，M 清点 95+43、37+26 与 236 总账。独审逐项回查实际原发表，逐笔勾稽 95/37、43/26 及原判语义才作 R245-03 判定。

**D00-245　集合单签。** D245.L31 原作者 []（M245.L32 亦 []），I245.L136 是 19:32:02.455154 另作的当期集合判定。原生三笔依次 R245-01、02、03，均 OPEN，集合对应 false。U245-01 属技术门。246 作者在 D 抄实原候选及三笔独审原签与时刻，独立保留待审状态。须独审先对三笔分别具名实判，再从原成员和本期决定重新构造集合、重数、逐项给闭合布尔和本次集合实签时刻；全闭才可另签 D00-245 CLOSED。三份单项、空候选或任一布尔都不能单独代替这次集合判定。

## 历史技术门、六列账与签证

I245.L280–515 的 236 条六列原签行及末签 L524 是本期全量起点。前 232 条另查 I244.L221–452、AD244.L306–537、D245.L133–364，以及各自初发文档或技术根。末四条由 I245.L512–515 逐条回 U245 作者首登和上述 R245 三原笔。每行按全限定 ID 保存上期实际处置/再前原判/签行和末签/初发/当前证据/当时语义，并给本期实际处置，合计 141 文档（138 已闭、3 开放）与 95 技术。旧项历史冻结不回填新结论。

技术原件路径为 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/〈目录〉/deferred-findings.yaml。表中每门给原末号、直接键、实际物理窗、含尾短签。每行固定提交能打开原文件；原 ID（包括早期不同命名）、完整键名、值和类型均以该版本为准。D245.L14/15 可反查原路径与范围，L38–131 给 94 门根、原字段与判据序，L586–606 给本期第 95 门原根。禁止以转抄的上期分类替代本期实比。

| 直接目录 | 固定版 | 文件短签 | 该件技术根 |
| --- | --- | --- | --- |
| kernel-packed-bcd-174 | b1399c949365 | 398b6196d06c | U174-01 /evidence_boundaries/0 L51–67/56456540ca82；U174-02 /evidence_boundaries/1 L68–82/4777fd42503f |
| kernel-rtc-calendar-fields-175 | 3221fd6694e9 | 5ecce74e398f | U175-01 /evidence_boundaries/0 L527–546/f9ae19f9c959；U175-02 /evidence_boundaries/1 L547–562/c29f337548a2 |
| kernel-wide-product-scaling-176 | bebc77514916 | 28dcd06f772c | U176-01 /evidence_boundaries/0 L474–493/81d43d608ab2；U176-02 /evidence_boundaries/1 L494–508/3cbbccd83692 |
| kernel-integer-rounding-177 | b96fa017a84c | f79eb0bea32a | U177-01 /evidence_boundaries/0 L841–875/1adf4dc58399；U177-02 /evidence_boundaries/1 L876–898/9202cfcf5af9 |
| kernel-bit-rotation-sign-extension-178 | 44222d7c168a | e3422e41eb11 | U178-01 /evidence_boundaries/0 L472–506/588cf47ee207；U178-02 /evidence_boundaries/1 L507–540/a8b895ad6c59；U178-03 /evidence_boundaries/2 L541–569/8cabcfcb68b4；U178-04 /evidence_boundaries/3 L570–602/8660d3953c3f |
| kernel-uuid-guid-field-layout-179 | 6ffe327fdab7 | 1aa7483a310e | U179-01 /current_evidence_boundaries/0 L733–773/b693c5f7f138；U179-02 /current_evidence_boundaries/1 L774–814/731c3e534b2f |
| kernel-elf-info-fields-180 | 341c0ed276d6 | f493b3e6e9e5 | U180-01 /new_technical_items/0 L507–545/697552d90a76；U180-02 /new_technical_items/1 L546–568/26e503ca2de4 |
| kernel-device-number-fields-181 | f604678d9ef1 | aa103613d1de | U181-01 /new_technical_gaps/0 L799–853/1ec50249dd4a；U181-02 /new_technical_gaps/1 L854–904/589d566503fe |
| kernel-pci-class-dispatch-182 | 792c5000c8c5 | cc9d65f15dd7 | U182-01 /new_technical_gaps/0 L777–793/2b2c5cde6d76；U182-02 /new_technical_gaps/1 L794–809/111b38787c92 |
| kernel-keyboard-scancode-consumption-183 | e6afac9fce0a | f90cf6343285 | U183-01 /new_technical_gaps/0 L736–754/416366a97e86；U183-02 /new_technical_gaps/1 L755–770/f4db8f7a5d4a |
| kernel-tty-positioned-output-184 | 2c5f2b3a0c4c | ecb6348da76a | U184-01 /new_technical_gaps/0 L1088–1098/f067e1e05d03；U184-02 /new_technical_gaps/1 L1099–1109/ecd7329838b4；U184-03 /new_technical_gaps/2 L1110–1120/7955c3a7a7f2 |
| kernel-errno-name-lookup-185 | 3e453ef865ee | ac18921c7d91 | U185-01 /new_technical_gaps/0 L1869–1892/bcd81c7cf655；U185-02 /new_technical_gaps/1 L1893–1908/3e5c74b88cf8 |
| kernel-bitmap-complement-186 | a920ec4d1014 | f10fc78cfaee | U186-01 /new_technical_gaps/0 L3733–3748/559cc037ee23；U186-02 /new_technical_gaps/1 L3749–3764/742018361e7a；U186-03 /new_technical_gaps/2 L3765–3781/deff99067b86 |
| kernel-fat-alias-checksum-187 | c7ec472fb901 | ccc0bdf06a36 | U187-01 /new_technical_gaps/0 L908–923/171c4102cb71；U187-02 /new_technical_gaps/1 L924–939/7017848c1caf |
| kernel-ata-identify-capacity-188 | 40460128d004 | 40c213b784e2 | U188-01 /new_technical_gaps/0 L930–940/61798bf7a2ff；U188-02 /new_technical_gaps/1 L941–951/52a8c694e7f2 |
| kernel-ata-disk-naming-189 | e8a607809191 | 9a332a0f31e3 | U189-01 /new_technical_gaps/0 L2126–2160/7d91989865cc；U189-02 /new_technical_gaps/1 L2161–2189/1bdccdb849c3 |
| kernel-ata-sector-geometry-190 | 06c13a4e7176 | 4c0e6b702b99 | U190-01 /new_technical_gaps/0 L913–928/cf4b5504dec9；U190-02 /new_technical_gaps/1 L929–943/e1e5e305c849 |
| kernel-ata-multiple-count-191 | bca848e9ff22 | e15fc8599a69 | U191-01 /new_technical_gaps/0 L1920–1936/b6d773508bb7；U191-02 /new_technical_gaps/1 L1937–1951/a0a4c1a9adc5 |
| kernel-ata-taskfile-address-192 | 5d728b2a17cd | b01ced01cebc | U192-01 /new_technical_gaps/0 L3353–3399/61ecd11e0dca；U192-02 /new_technical_gaps/1 L3400–3434/e9505acc85e7 |
| kernel-ata-flush-capability-193 | 6d5a42f56122 | 63c4238d7a8d | U193-01 /new_technical_gaps/0 L266–266/a9a5c78a2bc6 |
| kernel-ata-protocol-classification-194 | 1c334a46913b | e1bf4828b866 | U194-01 /new_technical_gaps/0 L315–315/68bcd3d05fbc |
| kernel-ata-diagnostic-capabilities-195 | 5609a30d6b6b | 920039973601 | U195-01 /new_technical_gaps/0 L233–233/3ac724bd08d8 |
| kernel-ata-sata-feature-validity-196 | c1f4a50dcee0 | b2bebf2b1a83 | U196-01 /new_technical_gaps/0 L175–175/93e9c6b2e554 |
| kernel-ata-sct-capabilities-197 | cc6afad68774 | 0a54c8e9ff91 | U197-01 /new_technical_gaps/0 L252–252/44a31fb5f001 |
| kernel-ata-status-returns-198 | b726e21576be | fea5f53d413e | U198-01 /new_technical_gaps/0 L418–418/9850985475bc |
| kernel-ata-cache-settings-199 | e0e958f2f59d | 638b82133d74 | U199-01 /new_technical_gaps/0 L170–170/48c16976fc83 |
| kernel-byte-case-mapping-200 | 1e3cea1b4afd | 6668aecdfb02 | U200-01 /new_technical_gaps/0 L166–166/cbcc3514c58f |
| kernel-count-page-orders-201 | 98129d5da5ed | 54578677248f | U201-01 /new_technical_gaps/0 L174–174/c6c452515dd3 |
| kernel-cpu-identity-fields-202 | 477102a8ac40 | 2c80d3477f0d | U202-01 /new_technical_gaps/0 L148–148/871cf9a129ed |
| kernel-cpu-cache-geometry-203 | a057d8d960e4 | 24636fd04f4a | U203-01 /new_technical_gaps/0 L152–152/e3c29607255d |
| kernel-cpu-capability-words-204 | 37f4f7283f87 | 0ac02c128bf1 | U204-01 /new_technical_gaps/0 L158–158/84abf0e32ef0 |
| kernel-dentry-type-state-205 | 8a36a195b4bd | 617f39ab4f3c | U205-01 /new_technical_gaps/0 L167–167/e8652db29612 |
| kernel-fs-type-registry-206 | f0a53e9be8cc | 18777c307309 | U206-01 /new_technical_gaps/0 L683–683/7e915d0869d8 |
| kernel-superblock-statfs-207 | b95a7b943914 | 1e38ed4e0226 | U207-01 /new_technical_gaps/0 L1209–1328/8ed20b9ab9c6 |
| kernel-tmpfs-inode-creation-208 | 00c3e397cfe8 | dda1739f0f24 | U208-01 /history_records/129 L5841–5841/dfd7258f4f33 |
| kernel-dcache-directory-cursor-209 | c1aa06f3db5c | 8272de7c57d6 | U209-01 /new_technical_gaps/0 L1210–1210/3e8e152ad43e |
| kernel-mount-tree-pathwalk-210 | 70ec23a6e021 | 88d0507a6ab3 | U210-01 /new_technical_gaps/0 L187–187/dc942d988a7c |
| kernel-devtmpfs-mount-context-211 | 65bdd0f9361d | 7614e8786fd1 | U211-01 /new_technical_gap L201–201/21e8c5561356 |
| kernel-block-device-inode-lookup-212 | 3c125777367a | 94b0e5417ead | U212-01 /new_technical_gap L505–505/619b032fd771 |
| kernel-cdev-range-map-213 | ec37b2660cd3 | f3fd0791c6dc | U213-01 /new_technical_gap L1976–1976/3bf4e4068767 |
| kernel-hlist-membership-214 | ab5082b86f47 | 11a17f1313d4 | U214-01 /new_technical_gap/gates L3200–3200/7c7ff8eb5892 |
| kernel-block-capacity-views-215 | db74f81d30f9 | 57a495c5ff25 | U215-01 /new_technical_gap/gate L4917–4917/694ff0864d25 |
| kernel-list-range-dequeue-216 | d4b4805b5cd6 | 72272935a77f | U216-01 /new_technical_gap L3735–3735/f5251389869a |
| kernel-pci-header-fields-217 | aac6ed240413 | c3314f23ade2 | U217-01 /new_technical_gap L117–117/7bfa733e546e |
| kernel-fat-mode-attrs-218 | de0a3519c60a | 97c844b52a87 | U218-01 /new_technical_gap L461–461/4f0134a95f8c |
| kernel-uid-gid-projections-219 | 10f03c00a907 | 5a34a8435425 | U219-01 /new_technical_gap L469–469/c4fbd28055fc |
| kernel-nice-priority-scales-220 | b66fb134d84a | 94222f59b7f4 | U220-01 /new_technical_gap L118–118/1f37f2fb67bd |
| kernel-folio-extent-geometry-221 | 9810123f7254 | d35909090da6 | U221-01 /new_technical_gap L302–302/f2f9f8742b97 |
| kernel-pci-function-coordinates-222 | bff88e261b48 | 0bf61f3694bb | U222-01 /new_technical_gap L367–367/83d85f2133a7 |
| kernel-pending-signal-selection-223 | f87b6085b1a0 | 2ccea048c790 | U223-01 /new_technical_gap L395–395/7aa15f6b03a5 |
| kernel-fat-first-cluster-fields-224 | 1031eea0aeac | 1610699ef7b1 | U224-01 /new_technical_gap L416–416/6e3d503a5491 |
| kernel-signal-mask-word-edits-225 | edd14796a535 | b84050d1fb73 | U225-01 /new_technical_gap L40–40/f7ae2f8afa7d |
| kernel-workqueue-idle-threshold-226 | 24f58445072b | 49286b5fe879 | U226-01 /new_technical_gap L43–43/bc1f93b071ab |
| kernel-e820-map-labels-227 | 4e2486c25b41 | c9e509f884dc | U227-01 /new_technical_gap L41–41/5a277a45ec9c |
| kernel-clocksource-conversion-span-228 | 653a77340578 | f63fa756cd49 | U228-01 /new_technical_gap L43–43/b6be043c02b3 |
| kernel-ktime-order-predicates-229 | bbab61ed8fc5 | 5da6ab1ea563 | U229-01 /new_technical_gap L44–44/982ee9bada3a |
| kernel-fat-entry-cursor-230 | a17d072bca0f | 46d728d0b888 | U230-01 /new_technical_gap L43–43/7842da0ce81f |
| kernel-vfs-inode-superblock-flags-231 | 93e971b89b89 | 8d2acea289e4 | U231-01 /new_technical_gap L44–44/4a1db84c7b3b |
| kernel-pci-root-ops-routing-232 | 96d61c257a5b | 239a9e9833bb | U232-01 /new_technical_gap L39–39/b68a07fa1147 |
| kernel-ata-queue-depth-tags-233 | 1887885a9b4a | 1cfc0387a14b | U233-01 /new_technical_gap L460–480/3e204b809a49 |
| kernel-pcie-extended-capability-headers-234 | 18df5fdb3297 | e8a6b775ae1d | U234-01 /new_technical_gap L455–475/297e975d3efc |
| kernel-pcie-link-speed-width-235 | 86f1323a969d | 3de898fd7ce3 | U235-01 /new_technical_gap L465–485/eb5296da3e9c |
| kernel-pci-bar-slot-layout-236 | 360b02f915bb | 639257b28dd8 | U236-01 /new_technical_gap L441–461/df6bdd331424 |
| kernel-pci-bridge-address-windows-237 | e355cab05900 | 59620916def3 | U237-01 /new_technical_gap L465–485/3ba99d4f6807 |
| kernel-pci-pme-state-fields-238 | 4d0667cc35aa | 0efae57de1e3 | U238-01 /new_technical_gap L8252–8272/561780e99b54 |
| kernel-pcie-payload-read-request-sizes-239 | 543c9318f48f | d58db525a9a0 | U239-01 /new_technical_gap L880–900/3520b25f958c |
| kernel-pcie-slot-indicators-240 | d061f4e639bd | 4b6ade1640fd | U240-01 /new_technical_gap L950–970/677afdf239e6 |
| kernel-pcie-power-budget-records-241 | 3dbc6507b24f | ed67d0c7e51f | U241-01 /new_technical_gap L937–957/627b27fbe2c7 |
| kernel-fat32-fsinfo-views-242 | 5df11af3e106 | bd6ab465a98b | U242-01 /new_technical_gap L887–907/570d4abb6335 |
| kernel-pci-msi-msix-layouts-243 | 248f7d64c185 | 1479ed8bfe53 | U243-01 /new_technical_gap L954–974/2258f5677dab |
| kernel-pcie-reporting-fields-244 | 2e03e7f85cb8 | 14ad5c389641 | U244-01 /new_technical_gap L1025–1045/1e824de5c4f6 |
| kernel-pcie-link-power-fields-245 | 65de55f7a5ef | 7c0c9c2ff009 | U245-01 /new_technical_gap L586–606/3c5aa8b4f6e9 |

72 份原 D、95 根共 1288 个直接字段。按原型为 844 字符串、83 映射、225 布尔、101 数组、35 整数；有序判据 334 项。前 71 份原签 450 个早期字段、160 个实有后期头字段、121 个末签字段（D245.L365–436）；D245 自身另实取头部 L5–8、20–28 中实际有关字段与末签 L617，缺键保持缺席，不共用前版默认字段。U245 首二十键从 FIRST245 与 D245.L586–606 同序有型比较，最后三处 L604–606 是原 related_prior_scope、graph_origins、sample_count=128；L607 是另一键 first_signature_and_sample。FIRST245 为 EXEC-105 的 U245-first-record.json，整件短签 a0c9bb4660bb，L10 原签时、L772 起判据原序、L786 起 /sample_reopen、L7298 取样版本、L7304 逐门比较版本、L7317 起末签。旧比较 94 门 329 项，等价/相关/独立为 0/14/80；这组数只属 245。

授权观察行　要将题给字段归到实际使用，需要 Owner 另授指定构建、同一时间窗内一个可区分功能的只读原证，含 BDF/路径、传统能力及版本、两个独立扩展能力的真实位置、K/F/C/T、H/S/N、J/Q 的偏移宽度、原字节、顺序、相同快照归属、实际读者和它采用了哪个字段。对 LTR 消息是否发出/接受、L1.2 是否进入或时延量值，另须可关联的直接观察与有来源的尺度解释。本批普通数值无需上述采样。

逐门比较行　两图冻结并在另次工具调用全格重开后、任何新技术 ID 出现前，逐门读上述原件。每门给真实初发建设/观察的授权对象、所需证据、重开、两个阻断位及原型，按本门 criterion_order 的每个原键逐份复开精窗/类型/原值，再逐条写本题共用样本、缺的特定证据及实比理由，独立裁为等价/相关/独立。U245 的五项依次 scope、authorization_needed、evidence_needed、reopen_when、related_prior_scope；实际阻断 false/true。特别实比 182/217/222/232 的身份与访问、234 的公共扩展头、235/239/240/243/244 的相邻寄存器、236/237/238/241 的配置或独立事务、245 的双端电源字。一功能三个独立基址与两端配对是不同观察，逐项分清可共享部分与仍需的实际读者。其余所有门也必须按本次对象实比，不预定新分类数。

首次登记行　A/B 首次冻结前不得含拟新增的当期技术号。先在独立调用重新打开两份冻结图，实读两图全体格、定义和末签及各四案 56 格，再签 95 门/334 判据的逐门比较原笔。随后先重新取样，再判断能否复用既有门；确有独立缺证才由发现者本人在当期原处首登，最多一门。首笔带原问题、实际授权/证据/次序、重开、两个阻断、真实身份与时间、所取原样本。比较预取和首次实签取样为两次；首次决定（首登或复用）、D、T、E、M 五个实签之前，每次各自重开原图两份，实取该次 112 格，五签 560 格。各次样本含 case/edge、两个真实取值路径、原键、数组或属性所在物理窗、定义窗、方向、候选序、前缀/首停、坐标、有型结果/事件、整格与整件签及取数开始/完成、原生完整返回，之后才实签。D 各自登记首笔用的数组和自己用的样本。作者冻结无人签闭 R，复用时 138/3/95/236，真新增一门时 138/3/96/237；独审以后按当期实际另算。

## 历史图、五签及各期原账

旧图按组直接定位，见下表。每组从自己的定义、格载荷、实际箭头及签处重取，不把上次的整张数据表再次包入正文。目录前缀与前表相同；A 文件固定为 facts-and-boundaries.yaml，B 文件名逐行给出。224 的补组保留逻辑边与实际箭头（含 L1_R223、L4_R223）。每组按原 A/B、原定义/坐标/格/样本/总数及签名分账。

| 图组／目录 | 固定版 | A 精窗 / 签 | B 文件及精窗 / 签 | A/B 各自全/样本格 |
| --- | --- | --- | --- | --- |
| original_223 / kernel-pending-signal-selection-223 | f87b6085b1a0 | 48–126/d86f97f6a5ad | kernel-pending-signal-selection-paths.dot L57–145/c9ff5a3e23fa | 72/27、72/27 |
| original_224 / kernel-fat-first-cluster-fields-224 | 1031eea0aeac | 50–128/56d37c177e4b | kernel-fat-first-cluster-fields-paths.dot L58–146/1e1c6911f992 | 72/27、72/27 |
| correction_224_of_223 / kernel-fat-first-cluster-fields-224 | 1031eea0aeac | 132–154/fd360627b49d | kernel-fat-first-cluster-fields-paths.dot L154–172/cbf73d19b242 | 16/6、16/6 |
| original_225 / kernel-signal-mask-word-edits-225 | edd14796a535 | 45–123/54d0b343006f | kernel-signal-mask-word-edits-paths.dot L44–132/829ada72ed37 | 72/27、72/27 |
| original_226 / kernel-workqueue-idle-threshold-226 | 24f58445072b | 55–152/68fc91667d4b | kernel-workqueue-idle-threshold-paths.dot L52–160/fe2145bdf024 | 90/30、90/30 |
| original_227 / kernel-e820-map-labels-227 | 4e2486c25b41 | 61–187/062c80164c8b | kernel-e820-map-labels-paths.dot L52–186/1f4970f19188 | 120/45、120/45 |
| original_228 / kernel-clocksource-conversion-span-228 | 653a77340578 | 66–152/f4ddb727ed82 | kernel-clocksource-conversion-span-paths.dot L52–141/e6571adaf476 | 80/30、80/30 |
| original_229 / kernel-ktime-order-predicates-229 | bbab61ed8fc5 | 71–199/32b41c81618f | kernel-ktime-order-predicates-paths.dot L65–207/4511a9d1409b | 120/36、120/36 |
| original_230 / kernel-fat-entry-cursor-230 | a17d072bca0f | 55–233/6cbc25edd492 | kernel-fat-entry-cursor-paths.dot L39–220/5797ef285347 | 168/42、168/42 |
| original_231 / kernel-vfs-inode-superblock-flags-231 | 93e971b89b89 | 58–186/89f72fdff0e0 | kernel-vfs-inode-superblock-flags-paths.dot L59–190/d75858b36b36 | 120/36、120/36 |
| original_232 / kernel-pci-root-ops-routing-232 | 96d61c257a5b | 53–211/2d9617a111a0 | kernel-pci-root-ops-routing-paths.dot L38–202/1ec613787eeb | 150/45、150/45 |
| original_233 / kernel-ata-queue-depth-tags-233 | 1887885a9b4a | 61–200/44b35ce14027 | kernel-ata-queue-depth-tags-paths.dot L48–190/d682e59eb4c8 | 130/39、130/39 |
| original_234 / kernel-pcie-extended-capability-headers-234 | 18df5fdb3297 | 53–201/9c2eeefbe462 | kernel-pcie-extended-capability-headers-paths.dot L37–190/1c7ce2951aae | 140/42、140/42 |
| original_235 / kernel-pcie-link-speed-width-235 | 86f1323a969d | 36–192/a0cea498f4fd | kernel-pcie-link-speed-width-paths.dot L37–180/096eaae466ee | 132/36、132/36 |
| original_236 / kernel-pci-bar-slot-layout-236 | 360b02f915bb | 38–248/684905a21e5e | kernel-pci-bar-slot-layout-paths.dot L40–235/6a2e40bed320 | 182/42、182/42 |
| original_237 / kernel-pci-bridge-address-windows-237 | e355cab05900 | 38–248/e6dab407c58f | kernel-pci-bridge-address-windows-paths.dot L41–261/a85ad878ece5 | 195/39、195/39 |
| original_238 / kernel-pci-pme-state-fields-238 | 4d0667cc35aa | 143–298/b25ffab2ad68 | kernel-pci-pme-state-fields-paths.dot L145–312/45ff56daa108 | 144/36、144/36 |
| original_239 / kernel-pcie-payload-read-request-sizes-239 | 543c9318f48f | 85–240/5fc7bbd57c03 | kernel-pcie-payload-read-request-sizes-paths.dot L102–269/7fba3bc17d60 | 144/36、144/36 |
| original_240 / kernel-pcie-slot-indicators-240 | d061f4e639bd | 85–240/c5826a5bd4fe | kernel-pcie-slot-indicators-paths.dot L102–269/6c85a0f13b0b | 144/36、144/36 |
| original_241 / kernel-pcie-power-budget-records-241 | 3dbc6507b24f | 75–243/a096c73c152c | kernel-pcie-power-budget-records-paths.dot L81–262/0cc876e3f685 | 156/39、156/39 |
| original_242 / kernel-fat32-fsinfo-views-242 | 5df11af3e106 | 61–229/1bef758050e6 | kernel-fat32-fsinfo-views-paths.dot L73–254/7494e3a619a3 | 156/39、156/39 |
| original_243 / kernel-pci-msi-msix-layouts-243 | 248f7d64c185 | 30–267/31237222aff3 | kernel-pci-msi-msix-layouts-paths.dot L33–266/4dcb4901611b | 208/52、208/52 |
| original_244 / kernel-pcie-reporting-fields-244 | 2e03e7f85cb8 | 29–239/8662347c5912 | kernel-pcie-reporting-fields-paths.dot L34–279/cdd5172bef98 | 208/52、208/52 |
| original_245 / kernel-pcie-link-power-fields-245 | 65de55f7a5ef | 32–322/b1627d3beac1 | kernel-pcie-link-power-fields-paths.dot L62–381/470a55fa7839 | 288/64、288/64 |

223–244 含 46 个原组、6038 格及 1678 个样本。245 A/B 各增 288/64，合 48 组、6614 格、1806 样本。245 A 的格为 L35–322，定义 L32，末签 L323；B 的实际物理箭头及 case 属性为 L62–381，定义 L33、末签 L383。245 两图样本都是 V04/07/12/16，各 64 格。每次的实际取值处须核发生顺序、版本和具体单元；只报总数不够。

236–245 各期 FIRST/D/T/E/M 的 50 份实际签证共回取 4350 次：420、390、360、360、360、390、390、520、520、640。D245.L515–523 的逐期签证登记给 236–244 的原文件/原键和实际窗；用 D245.L14–15 将别名还原后直开原件。245 首次比较前另有一次预取 128 格（FIRST-sample.json，c6c19ba8c31a），该次在 640 之外。五签从原作者下面五个原笔及正式件的真实消费处重取；原签说明所称时间，M 的计量时序按 R245-01 独核。

| 具名取样原件 | 版本 | 取样开始 | 取样完成 | 所记署时 | 实件落点 |
| --- | --- | --- | --- | --- | --- |
| FIRST-sign-sample.json | 2692f2cb6c58 | 18:50:44.357257+08:00 | 18:50:44.486456+08:00 | 18:50:54.359942+08:00 | FIRST245.L786 起 /sample_reopen；L7317 起末签 |
| D-sample.json | 567cb5b37944 | 18:59:37.645023+08:00 | 18:59:37.770294+08:00 | 19:02:16.934359+08:00 | D245.L608–616 /sample_snapshot_at_D；L617 |
| T-sample.json | 0fddccb9b09b | 19:02:26.298481+08:00 | 19:02:26.419794+08:00 | 19:02:35.289144+08:00 | T245.L37 /graph_sample_origins；L131 |
| E-sample.json | 0f77d020ce3d | 19:02:59.775364+08:00 | 19:02:59.900678+08:00 | 19:03:03.802056+08:00 | E245.L29 /graph_full_and_sample；L249 |
| M-sample.json | d8ca7069a827 | 19:03:17.668972+08:00 | 19:03:17.791602+08:00 | 19:03:23.147180+08:00 | M245.L39 /current_graph_samples；L73 |

216–244 的 29 期各自原冻/审后/末签由 D245.L438–466 的 author_original、review_rows、review_end 逐期直达；原文件名及固定版解 D245.L14，物理精窗解 L15，再打开当时 D 与实际发表审件。补入 245 自身 D.L28–32、617，原作者停笔、I245.L5、280–517、524。共 30 期。保留 217 的 G00 早于末段（AD217.L189/efece52d2865），218 起改为末段确认后由作者亲取 G00（AD218.L214/87c6f17d923d）。各期分别保留闭合、待审、待证四数和签时，不倒签、重置或代造。

各期作者原 D 的绝对仓库路径由上表同批目录唯一确定。审件为 agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-〈同一目录名全部大写〉-review.md。下列审件行号全部换回正式发表文件的外层物理行；245 是独审原件的内层行，待三件实际发表再定外层行。

| 期 | 原冻 | 审后 | 原 D 冻结数所在窗 | 实际首发裁定六列窗及末行 |
| --- | --- | --- | --- | --- |
| 216 | 89/6/66/161 | 94/3/66/163 | d4b4805b5cd6 L3480–3480/0f8c69a23cf9 | fb4ade2a42e6 L311–473/30fd0336eb30，末 L477/8ba3fb029ff1 |
| 217 | 94/3/67/164 | 97/3/67/167 | aac6ed240413 L25–25/fabe5fb0a5c6 | 9f65da6ac127 L300–466/f311df14a706，末 L470/a30828a307cc |
| 218 | 97/3/68/168 | 100/3/68/171 | de0a3519c60a L202–202/b58ed7be8cc4 | 4efb1ded810c L322–492/005b88ae156a，末 L496/eb031003a0d9 |
| 219 | 100/3/69/172 | 103/3/69/175 | 10f03c00a907 L201–201/84b56fa6e192 | 4b8a76aaa23b L254–428/d0759f4a8c69，末 L432/5b574924bdc6 |
| 220 | 103/3/70/176 | 106/3/70/179 | b66fb134d84a L33–33/5edff3a4e1f5 | 0de5284423b3 L371–549/678b918d5843，末 L557/b16489ed874c |
| 221 | 106/3/71/180 | 109/2/71/182 | 9810123f7254 L37–37/f3f44c2140ef | 2fd93f4a9be7 L373–554/b7ded3b833b3，末 L562/47544d5e6d73 |
| 222 | 109/2/72/183 | 111/1/72/184 | bff88e261b48 L39–39/9f5b3c1692c8 | d5076b113920 L405–588/f5293da3885f，末 L738/14905e338469 |
| 223 | 111/1/73/185 | 112/1/73/186 | f87b6085b1a0 L39–39/04eca9c3d612 | 030112e58c5a L407–592/602f2ece3b94，末 L747/4f71a7882651 |
| 224 | 112/1/74/187 | 113/1/74/188 | 1031eea0aeac L38–38/493a9a52dbae | f7e839029ad0 L425–612/7849ca1a2208，末 L790/a8f1f213ebec |
| 225 | 113/1/75/189 | 114/1/75/190 | edd14796a535 L32–32/656724f3dfcd | 189fa8eb9d48 L469–658/82f9a78920e1，末 L763/11fb54909172 |
| 226 | 114/1/76/191 | 115/2/76/193 | 24f58445072b L337–337/71a9aeea8e87 | f136ed264db4 L455–647/afdc4c48c5a5，末 L772/e41921add542 |
| 227 | 115/2/77/194 | 117/1/77/195 | 4e2486c25b41 L380–380/051a86676eb5 | 9f45df56fa73 L410–604/26681aa606a5，末 L765/3b412a4eab3a |
| 228 | 117/1/78/196 | 118/3/78/199 | 653a77340578 L389–389/b5914c84958f | 4ebd588472de L467–665/f73a1e97a9fe，末 L868/19849ea51747 |
| 229 | 118/3/79/200 | 121/1/79/201 | bbab61ed8fc5 L396–396/81fb41c919ab | 4196f1a33f6c L575–775/3719a2bd777e，末 L868/f2a5b1209873 |
| 230 | 121/1/80/202 | 122/1/80/203 | a17d072bca0f L401–401/383d4d3432e4 | cc53830f3725 L462–664/5b2a8e852744，末 L761/4d4e54965a32 |
| 231 | 122/1/81/204 | 123/1/81/205 | 93e971b89b89 L410–410/ab182cc5915d | eedaccd8a4c3 L451–655/40a74a984117，末 L884/834a12ce24c9 |
| 232 | 123/1/82/206 | 124/2/82/208 | 96d61c257a5b L30–30/18e456508cc2 | 54addc3422bf L586–793/4d45aebde0c2，末 L1044/15873018067c |
| 233 | 124/2/83/209 | 126/1/83/210 | 1887885a9b4a L30–30/58a5cf816bbf | 32f69d0dab5a L717–926/f5105615c567，末 L983/98229210bda6 |
| 234 | 126/1/84/211 | 127/1/84/212 | 18df5fdb3297 L32–32/12b2eafd074f | 5921852b2a59 L603–814/9d4a5afc33a2，末 L872/c6b2a8f7bfc2 |
| 235 | 127/1/85/213 | 128/0/85/213 | 86f1323a969d L32–32/c9e87ccaef1a | 1f153e2b6b2f L552–764/b2544505da29，末 L834/a72b57bc9675 |
| 236 | 128/0/86/214 | 128/1/86/215 | 360b02f915bb L32–32/f3e354c5f107 | 1746af8b7482 L582–796/a504ad8b511c，末 L847/fb54b3b359fb |
| 237 | 128/1/87/216 | 129/2/87/218 | e355cab05900 L32–32/baa14fc630fe | 5c0d1e365d34 L631–848/af2f52412aa9，末 L898/6489d207d4a3 |
| 238 | 129/2/88/219 | 131/0/88/219 | 4d0667cc35aa L7822–7822/991235f908b9 | cbee12f2797d L635–853/0d1ffac59cab，末 L907/6dc979ff04ef |
| 239 | 131/0/89/220 | 131/2/89/222 | 543c9318f48f L378–378/5f91016bc4c7 | 66a504e80238 L617–838/a6b187eb30f9，末 L890/6c3bd7a94cd8 |
| 240 | 131/2/90/223 | 133/0/90/223 | d061f4e639bd L404–404/3c4dc190c251 | 286e07656387 L637–859/7d87803ae773，末 L912/2e02777e5c66 |
| 241 | 133/0/91/224 | 133/2/91/226 | 3dbc6507b24f L420–420/e922c412f1bf | 552830d984fc L603–828/0147aa53c4a1，末 L912/25544a03d0f5 |
| 242 | 133/2/92/227 | 135/1/92/228 | 5df11af3e106 L437–437/16449caf4703 | 06253f424db5 L466–693/3214552cb49f，末 L747/5314f607ffe3 |
| 243 | 135/1/93/229 | 135/2/93/230 | 248f7d64c185 L485–485/a7d2da2b5386 | 041d0332cc3b L319–548/6b484be3a806，末 L611/0a3221cc08a6 |
| 244 | 135/2/94/231 | 137/1/94/232 | 2e03e7f85cb8 L490–490/5b2d0b13fa21 | 4909d7899add L306–537/f3125764adbe，末 L592/fbca3834dbeb |
| 245 | 137/1/95/233 | 138/3/95/236 | 65de55f7a5ef L28/9dfb3dab8a9b | I245 L280–515/1c5ca520fb3b，末 L524/4607c9e16687 |

历史 38 组收据与退回从 D245.L525–562 的原笔定位返回初发、实补及后判。逐项实核 R231-01；R232-01（27/27/16/30）与 02；R233-01（1518=1484+34，28 补窗）；R234-01（五签）；R236-01；R237-01（45/12/42/35/9 与 16 引文）、02（C307.L320 空、321 真，D236.L441–461）；R239-01（88 门/299 判据、首 20 键）、02（19 槽）；R241-01（四原键、六原签）、02（78 组原退及 12 组集合外实差）。D00-232/233/234/236/237 原 CLOSED、235/238/240 原 EMPTY、239/241 原 OPEN 后 CLOSED。R242-01 的 18 物理/17 正式/1 普通、51 处及四键；R243-01 的 39 定义/别名、20 槽及 MSI 保留位置；回到 D245.L563 起和 I244.L85–152/448/450，分别查在 244 的两单项与两集合已闭。

R244-01 补正在 I245.L115–129、511、517 用 FIRST244 与 D244 自取的两个 104 格数组分路，各开 A244/B244 实格核源与物理窗；首次与 D 自取、T/E/M 后取的版本、时间、类型值、原签都分别保留。R244-01 与 D00-244 后判为两签，依 245 独审 /R244_01_decision 和 /D00_244_decision 的原键另核。本期 D245.L567–585 给补正实件，I245.L133–136 给新三项与集合。技术 U245-01 的首次比较及原样本见前节。

## 六件交付、独审与回读

唯一将来结果目录为 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-ltr-l12-thresholds-246/。六件均须用实际语言约定的头部元数据，包含 task_id、track_id、record_type、evidence_class、produced_by、model_per_owner、date、base_snapshot、inputs_read、status、open_questions。另列逐件具名原生实例/轮、阶段/订阅、UNATTESTED、实际源路径/固定版/物理窗及含尾短签、当前图的定义和实际消费处。每份只列本件确实消费的来源；导航或全件回读按真实类别登记。冻结后另开原字反向逐项核头的每个来源与实际字段，核正文每次取数都能返回其自己的原件。

| 件 | 独立交付与签名时点 |
| --- | --- |
| facts-and-boundaries.yaml | A。18 原输入、14 定义、252 个实格、每格源字/物理坐标、有型值/短路、按案/边及四样复算；冻结身分、末签。 |
| kernel-pcie-ltr-l12-thresholds-paths.dot | B。另名节点，小端八位数组逐位提取，14 个合法定向箭头、每箭头 18 个分别可解析的 case 属性。每端点、前缀、结果可与 A 的语义坐标一一配对。冻结后再重开两个文件核全部 504 格。 |
| deferred-findings.yaml | D。实际 95 旧技术根/334 判据、逐门分类、236 旧行、初发原据、旧图/五签及四个分别待审的文档补证；独取新题 112 格、留直接样本量与首签/本件两处数组；再签。 |
| kernel-pcie-ltr-l12-thresholds.md | T。维护者表含物理原字和每个字段、18×14 的结果、按案按边的复算；给不同尺度、拒绝与独立读取确信的边界。逐源列实际消费，R245 三项至少给可逆实证；本件另取 112 格后签。 |
| evidence.md | E。头部是两图实际版本、Blob/五数、定义/全部格及四案取数位置、真末签时。独提两图及 T/D，正式槽 Q01..23 各留整词定义/物理窗与精确的有型使用。P/X 的旧历史用途独列，在 E 自身表中实际消费才列直接来源。独取 112 格后签。 |
| MANIFEST.md | M。最后重新取自身 112 格，重开其余五件全部原字，报文件名/Blob/五数/签人/签时、真实字段/窗口/类型与计数。逐件比对正式引文、两图与历史、四个补证，P13 以签前已存在的原生事件计量。G00 已实取，G04 待实际发表后由同一作者另取并具名停笔。 |

G00　246 在五批复核且本人实派后才由原生作者承担（gpt-6.2-sol / max）。参与者先亲读新窗当期 28 项、逐段收到且另次确认含末段。工作令第 30/31 条、16 项现行工程规范、MA 1.1-r10.359 共用及配套与 Mne 指定局部均按当期清单实读；固定发表提交的本合同、同轮 245 裁定含独审全文及检查点完整返回原生存证。恢复/压缩后的首操作只读核本人进度、最后完整返回、实际断点和最新后决，单独返回后续办。实派前也无首笔。首 G00 核作者真正首取、已停笔与主线三件正式回读、最新原处决定、空目标、单写锁及执笔人。四完整 ref 分别核提交对象，exec 唯一父 65de55f7a5ef，2800 个旧非树项待全量保存、目标六件全缺，阶段 2。

G01　读 refs/remotes/origin/time、refs/remotes/origin/master、refs/remotes/origin/agent/MYOS2-LEAD-002、refs/remotes/origin/claude/dazzling-cori-q0dnyt。time@a039d9803ade、实时 direct master@265f8a5a04cd、历史 source-master@e8e60cd19540 分开记。两个金丝雀在前两版同 Blob。下表的两段分别为 time/历史；按每版所有逐字原行重数，本版两组与两次交叉各为 1/1/0/0。options_flags.cmake 的 L57–70 是导航，实际 CMAKE_C_FLAGS 赋值 L58。

| 路径 | time 行 / Blob / 行签 | 历史行 / Blob / 行签 | 各版原行的可见内容（制表符和行尾按行签复开） |
| --- | --- | --- | --- |
| mykernel/scripts/options_flags.cmake | 41/6019436417ad/cbbe2a0a6613 | 40/69f129d529fe/c507a180ec1d | -m64 -mcmodel=kernel -fno-pie -fno-pic \ ／ -m64 -mcmodel=large -fPIE \ |
| mykernel/debug/panic.c | 79/2e9d5b195559/fbc05cdd7f27 | 79/a66882bf491d/274d8814828a | this_cpu = smp_processor_id(); ／ this_cpu = raw_smp_processor_id(); |

三条启动原句必须以相应固定原件原字回取，两个 lead 文件在随后合同的真正发表版本再核是否同 Blob、同行。

| 启动原件 | 版 / L / 行签 | 逐字原句 |
| --- | --- | --- |
| agent-workspace/conventions.md | 265f8a5a04cd/6/35a326e1d050 | 2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。 |
| agent-workspace/tasks/00-gpt-task-protocol-v2.md | 4909d7899add/22/face5cd8d85d | ## P2 · 引文锚定（每条 [VERIFIED] 的最低要求） |
| agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md | 4909d7899add/74/5b7332ae86e9 | “GitHub暂态异常不因一次失败直接停工；先核远端是否已写成，再按63号间隔重试，通常首次加三次。保持expected-head/force=false；未知并行写入不覆盖。记录实际重试和回读结果，不能把工具缺失推断成没有仓库权限。” |

G02/G03　P1 六件及公开摘要逐件扫连续 40 位及以上十六进制、私径及凭据模式，报零或真实异常；公开签只用短 12。P2 每条 [VERIFIED] 独立给 1–5 行原定义逐字窗、文件/固定版、上下文、使用处及证据范围。P3–P4 查读取渠道、完整 ref/对象、金丝雀及三原句。P5 单列外部技术断言；P6 从最终原件回算，M/T/A/B/D/E 正式配额 0/0/0/0/0/23，只有全合格才报 23/23/0，降类另记实际。P7 给待证和另授权限。P8 回原账。P9 选核 1/2/3/4/5/7/8/9/11/13，6/10/12 按实际外部断言、源码修改与六个普通新增件补记。P10 解析布尔/零/null/数组、字典类型及有序字段；P11 给首次材料的唯一可逆导航，P12 如实列限度，P13 原生六数、峰值/序号及窗口先取后签。M 的 read_channel、branch_canary_quotes、startup_selfcheck_quote、symbols_referenced、self_check.verified_claims/quotes_reconfirmed/downgraded_to_inferred 均用实值。完整本地 P9、项目程序或脚本、预处理、编译、链接、Graphviz、VM、实机、真实 I/O、安全测试、密码分析均 NOT_RUN。

G04　X18 独占发表。expected-head、force=false、单父快进、六个新普通文件；重对旧项和新件、实际固定/活动 Contents、API Blob、必要的大件原始字节、本地 Git 对象及两套冻结源字。每次正式回执核 PR16/17 的 PR/issue 主体、issue-comments、inline-comments、reviews 逐页至空页，不设 since；逐条 ID/正文/时刻/UTF-16 长度及指纹与直达评论复查。正项各唯一，负项零，新旧树和实际 URL 可复开。状态不明先核远端，再按 Retry-After 或 63 号 10/20/40 秒处理暂态，记录实际尝试。作者本人另次 G04、具名 STOP_WRITING 后才交独审。独审以 gpt-6.2-astra / max 自立实例，亲自复读 28 项、固定原件、六件、受限两算法、逐门和四笔判定，技术与正式分别实签。X18 实采纳，同轮出裁定/检查点/后继合同并实际三件回读后计批。

245 after-exec 实基线 855 正、2881 负。当前新增 10 正：245 的 INDEPENDENT_REVIEW、PASS_BOUNDED_SOURCE_MODEL、RETURN_DOCUMENTATION、DOCUMENTATION_RETURN_R245_01、DOCUMENTATION_RETURN_R245_02、DOCUMENTATION_RETURN_R245_03、R244_01_CLOSED、D00_244_CLOSED；246 的 TASK_RELEASE 和 FIVE_BATCH_HOLD。负控 86：245 的 PASS_PENDING_LOCAL、两种 HOLD 与三笔 R245 及 D00-245 假闭合（7）；246 的派任/正式交付/独审/技术通过/待本地/文档退回/SEVEN_BATCH_HOLD 与四种假闭合（11）；EXEC-39…106 对 246 的 FORMAL_DELIVERY 各 1（68）。无旧正重发或列负，去除升正并集后期望 865 正、2959 负。以 X18 后续正式三件回读为准。

## 本席实读与署名

实派 MYOS2-LEAD-002-CODEX-DESIGN-246，原生 01a2b74b-765b-7232-bd08-383135369cc2，本轮 01a2b74b-88a2-70e3-bc39-c05c0e59024d，父 01a2b338-7bf8-76d3-a879-b443818f3c16。只用现有订阅，按 §31 可见 gpt-6.2-astra / max，后端 UNATTESTED。本人 28 项规范的 13 段逐段实读并逐次确认，读账短签 447195a985ef。C315、AD244（内含 I244）、K244、I245 的完整返回、版本和原生定位如下，表内简称 AD244 对应本人工具返回标签 I244，全件含已嵌入的独审。

| 原件 | 各段物理行 → 原生序号 / 原生日志行签 |
| --- | --- |
| C315 | 1–267→136/c8aa85ecdd94；268–441→141/1a626ef492a5 |
| AD244 | 1–318→146/8314d50a9ed0；319–398→151/7c9f10a0e673；399–471→156/75a0c74db46f；472–587→161/d1c15c2ed916；588–592→166/4d8616a0f191 |
| K244 | 1–197→171/f564c87af827 |
| I245 | 1–223→176/2c7367755c6b；224–338→195/c7437a6a268c；339–403→200/5da10c54f1c3；404–471→205/af8231a35bb5；472–524→210/1cc80a300bb6 |

核设计用的普通值模型、两图各 252 格/四案 56 格、23 个候选正式槽、固定原字查询、旧材料原字与签时。设计稿实际正式引文计数 0/0/0。源码版本控制写入及远端写入各零。待 X18 同轮发表与实际 G04；本席只交合同，246 处于五批暂停。

P13 签前取本席原生序号 497（物理 498），2026-12-27T11:52:34.824Z / 58679b50f0cd。最近六数 237918/236360/0/146/0/238064，累计 10125093/9680433/0/40773/6054/10165866，实见最高单次输入 242146（序号 177），上下文窗 258400。

签署　MYOS2-LEAD-002-CODEX-DESIGN-246　01a2b74b-765b-7232-bd08-383135369cc2　01a2b74b-88a2-70e3-bc39-c05c0e59024d　gpt-6.2-astra / max　UNATTESTED　2026-12-27T19:53:05.561519+08:00（上海）。
