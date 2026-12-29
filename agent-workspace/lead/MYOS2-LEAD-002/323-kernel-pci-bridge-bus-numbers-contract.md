---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-PCI-BRIDGE-BUS-NUMBERS-253
batch: 253
contract_number: 323
record_type: pci_bridge_bus_number_fields_contract
evidence_class: 固定文本、普通配置字节、原件回读和具名独审
phase: 2
status: final
produced_by: gpt-6.2-astra
designed_by: MYOS2-LEAD-002-CODEX-DESIGN-253
signed_by: MYOS2-LEAD-002-CODEX-DESIGN-253
designer_task_id: 01a2bf93-0e83-71c3-94a6-458641e4a301
designer_turn_id: 01a2bf93-13df-7b00-8802-1906e98ebd79
model_per_owner: gpt-6.2-astra / max
client_model: gpt-6.2-astra
client_reasoning_effort: max
backend_attestation: UNATTESTED
subscription: existing_only
date: '2026-12-29T10:26:13.312562+08:00'
date_timezone: Asia/Shanghai
base_snapshot: refs/remotes/origin/time @ a039d9803ade
source_pin_short12: a039d9803ade
exec_parent_short12: 89d77ef909b3
previous_release_short12: 23427e714412
adopted_review_sha256_short12: f54748ad76a7
owner_order_turn: 01a2bf23-8e6e-7c83-bd01-0322ee910370
coordinator_task_id: 01a2b338-7bf8-76d3-a879-b443818f3c16
sole_publisher: MYOS2-A-X18
execution_status: READY_FOR_DISPATCH
author_assignment: UNASSIGNED
independent_review_assignment: UNASSIGNED
first_G00: NOT_TAKEN
first_item: NOT_STARTED
result_directory_state: NOT_CREATED
business_writers: []
future_sole_publisher: MYOS2-A-X18
design_P6: 0/0/0
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/322-kernel-fat-bpb-geometry-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-GPT-ENTRY-EXTENTS-251-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-29-gpt-entry-extents251-reviewed-fat-bpb-geometry252.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-bpb-geometry-252/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-bpb-geometry-252/kernel-fat-bpb-geometry.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-bpb-geometry-252/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-bpb-geometry-252/kernel-fat-bpb-geometry-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-bpb-geometry-252/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-bpb-geometry-252/evidence.md
- mykernel/include/uapi/asm-generic/pci_regs.h
- mykernel/drivers/pci/probe.c
- mykernel/include/linux/device/pci.h
- mykernel/fs/fat/inode.c
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
- mykernel/include/linux/kernel/asm-generic/int-ll64.h
- mykernel/include/uapi/asm-generic/int-ll64.h
- 251首发延期件 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-gpt-entry-extents-251/deferred-findings.yaml
- 252具名独审 f54748ad76a7
- 252采纳 ef3a1dc574fd
- 252作者本人回读 4c2e032f4265、停笔 7def2ec1aaaa
- 原令第31条与本席28项逐段确认
- 78版101项技术首件、148份逐项文档原诊定位及 U252 本人首笔
open_questions:
- R252-01 两组历史索引完整复写。
- R252-02 三槽40处源操作适用标记。
- D00-252 两员均开放。
- 102项技术待证及本题真实观察的独立证据。
---

# 第253批 PCI 桥总线编号与同址字段解释

Owner 在 X18 原处轮 01a2bf23-8e6e-7c83-bd01-0322ee910370 授权第251至260批。第252批三件经 X18 串行发表和实际回读，方计本窗 2/5、本代 12/20，再实派253。本合同交回时两席均未派，首项未发起，首次 G00 未取，结果目录未建，业务写者为空。第255批及256合同同轮回读后五批暂停封账，核最新后决、在途和停笔后依同一十批令办理256至260。第260批与261合同同轮回读后停在261派工前，等 Owner 新令。260、280若仍有工作，批末核回并交接。300或更早全部完成即止。

## 固定原件与设计者实读

本席28项共13段逐段收到再确认，读账 20a2d3329071。固定主线 refs/heads/agent/MYOS2-LEAD-002 @ 23427e714412 的 C322、AD251 与 K251，以及已采纳 I252，逐段原文可与本席原生返回逐字复比。AD251.L90–632 只嵌一次 I251，全543行、179359字节、0c1ea1332c5b。I252 的252行历史索引是 L273–524。X18 已于上海 2026-12-29T10:13:24.031626+08:00 采纳 I252。与本稿同轮的 AD252 真实提交、I252 嵌入位置及 K252 待发表时实取。

| 原件 | 字节/行/含尾短签 | 完整返回原生序号 |
| --- | --- | --- |
| contract | 58085/496/fc97879a98e5 | 139,148,148 |
| review | 183697/632/37279a355de9 | 154,154,161,166,195,200,205 |
| checkpoint | 14222/213/c151334ac4ac | 148 |
| adopted | 172224/550/f54748ad76a7 | 210,215,220,225,230,235,240 |

252作者 MYOS2-LEAD-002-CODEX-EXEC-112 原生 01a2bf6d-2caf-76e0-b8ed-8b9642bce006，首轮 01a2bf6d-35b1-7ac3-9a34-37c5e7d22c53，交回 8633a863bb1f。执行 refs/heads/claude/dazzling-cori-q0dnyt @ 89d77ef909b3，单父 da8485a61841，2836项路径、模式、类型及对象保留，仅新增六件至2842项，合计8264938字节。X18 在09:53:43完成执行回读。作者同人另轮 01a2bf80-f4aa-7b03-83e1-60246a5071f2 于09:55:02取得本人 G04，09:55:31.566833 具名停笔。PR17 唯一作者回执 8170987508，正文754个 UTF-16 单元，ff155dd1f8e8，创建和更新时间同为 2026-12-29T01:52:45Z。

M/T/A/B/D/E 对应下表六件。此处和后文的五数依次为原字节数、LF、CR、TAB、含行尾 SHA-256 短12。行从1起，字节区间从0起、左闭右开。表中 Git Blob 与内容短签分列。

| 来源 | 文件与本件用途 | Blob | 全文五数 | 末行短签 |
| --- | --- | --- | --- | --- |
| M | MANIFEST.md · 署名、累计与复核五件 | 0cd120b670da | 212440/333/0/0/80ca874fa612 | 82d1deaea517 |
| T | kernel-fat-bpb-geometry.md · 普通值与首因 | f81cf0fdec18 | 303417/2626/0/0/298dbb1f6885 | 912304dbfb72 |
| A | facts-and-boundaries.yaml · 正向图原格及步骤 | 7664a0795ddf | 288392/2358/0/0/01ca4664f0a5 | 87094d922866 |
| B | kernel-fat-bpb-geometry-paths.dot · 箭头属性与原格 | b4c75cda68c4 | 342129/2368/0/0/ce91c4d7fab5 | 412ca345ccf7 |
| D | deferred-findings.yaml · 两组旧索引和技术首根 | e1b528266625 | 5106268/10619/0/0/77ab9b1e12d5 | a77323fe5e73 |
| E | evidence.md · 31条原文及三槽适用标记 | bcf2076259ec | 2012292/3498/0/274/58d18221da75 | 8c3aa41aab2b |

本席从作者冻结稿、执行检出、固定 Git 和双方留存的活动/固定 Contents、API Blob 重开六件。两份大件的 Contents 走所留原始字节。A/B 各216格实际输出、已访步和首因相同，各162有值/54空/162事件。另把 E 的31条正式引文逐字与固定 time 对齐。具名独审 MYOS2-LEAD-002-CODEX-REVIEW-252 原生 01a2bf82-c712-76a2-9146-502bb145d27e，轮 01a2bf82-d094-7aa3-a901-fcc085e29c3b，原交075d2f1ef48b。其限定技术签26049bc61b6c为 PASS_BOUNDED_SOURCE_MODEL，正式签0a46529ce90b为 RETURN_DOCUMENTATION，报告签9ee95af11be1。

## 工程问题与取数范围

当同一组配置字节处在普通 PCI 桥、CardBus 桥和普通设备头中时，调试记录应如何解释总线编号？本题合包三件事。先依 0x0e 分离头类型和多功能位，再按头布局解释 0x18–0x1b，最后用给定上游总线号和目标总线号对三编号作有界比较。第四个字节始终独立登记。0型头只给 BAR2 原始小端整字；桥两型分别给各自命名的编号与延迟字段。

在固定主线258份编号合同全文中对 Q07–Q14 八个符号作 ASCII 完整词检索，各为0。在三个固定源提交的 mykernel 文本中，这八个完整词每版各只命中 R 对应的一行定义。P 的头字节读取与两项赋值提供源码行为证据，后续四字节解释与包含关系是合同观察模型。不得因文字检索断言设备不支持此功能，也不得称普通模型产生实际配置读、转发或枚举。

| 邻题 | 原件短签 | 那里解决的问题 |
| --- | --- | --- |
| 287-kernel-pci-header-fields-contract.md | 71b935743999 | 287 号合同　PCI 设备配置头字段与配置空间长度 |
| 292-kernel-pci-function-coordinates-contract.md | 2cc0622c606f | 292 号合同 · 第 222 批 PCI 功能坐标、选择字与显示前缀 |
| 306-kernel-pci-bar-slot-layout-contract.md | 58e0008adf07 | 306　PCI 基址寄存器的槽位、地址和扩展 ROM |
| 307-kernel-pci-bridge-address-windows-contract.md | d11fd6d2f757 | 307　PCI 桥后地址窗口的基址、包含式限址与地址归属 |
| 322-kernel-fat-bpb-geometry-contract.md | fc97879a98e5 | 第252批 FAT 引导参数校验、簇大小与分配表长度选择 |

固定源码分为 refs/remotes/origin/time @ a039d9803ade、refs/remotes/origin/master @ 265f8a5a04cd 和历史 refs/heads/master @ e8e60cd19540。每件按自己实际使用的定义列路径、完整 ref 字符串、短提交、Blob、物理范围及本件消费位置。R 是寄存器定义，P 是探测前缀，H 是对象声明，I 是上批补证源。TY、UT 给出本题 u8 的选定声明。OPT 与 PAN 是来源探针。

| 别名 | 仓库路径 | time / 直接master / 历史master Blob |
| --- | --- | --- |
| R | mykernel/include/uapi/asm-generic/pci_regs.h | c94ea649681d/c94ea649681d/c94ea649681d |
| P | mykernel/drivers/pci/probe.c | e808a2e9aa98/e808a2e9aa98/e808a2e9aa98 |
| H | mykernel/include/linux/device/pci.h | ea7f708f9879/ea7f708f9879/ea7f708f9879 |
| I | mykernel/fs/fat/inode.c | bd107a4e31a2/bd107a4e31a2/bd107a4e31a2 |
| OPT | mykernel/scripts/options_flags.cmake | 6019436417ad/6019436417ad/69f129d529fe |
| PAN | mykernel/debug/panic.c | 2e9d5b195559/2e9d5b195559/a66882bf491d |
| TY | mykernel/include/linux/kernel/asm-generic/int-ll64.h | 101d49bbd30f/101d49bbd30f/101d49bbd30f |
| UT | mykernel/include/uapi/asm-generic/int-ll64.h | 14802a5ae5f4/14802a5ae5f4/14802a5ae5f4 |

选定普通 8 位字节、u8 和小端配置视图，u32 可表示完整 BAR2，比较运算提升后可表示 256。P.L96 以 dev、PCI_HEADER_TYPE、&hdr_type 为实参。仅读到返回成功且写出有效普通字节时才采用它，P.L97 返回原 u8，L120 保存到局部，L125 存低七位到 u8 字段，L126 双逻辑非产生的 int 0/1 赋给 unsigned int 一位成员。本题只核该段。P.L282 的整函数结束和未观测的驱动发号、性能、计时换算均在题外。H.L840–841 是软件对象字段声明，输入 U 和 Q 由合同给出，未经同一对象观测不得绑定。

### 源码窗与 P6

Q01–Q19 是作者逐根重取后可使用的 P6 候选。每个宏各自为单行定义；P 的两个定义体分别在 L93–98 与 L111–283，H 的 pci_dev 在 L500–709。逐条在自己的 E 原字摘1至5行，登记符号、左右定义界、固定版本、五数和本案真实用途。若重开后支持不足则实降并给原因。以下设计引文均为普通原字定位，设计 P6 为0/0/0。O01–O08 和 TY/UT 两条合计10个普通定位，单计。

| 槽 | 别名与符号或用途 | 原行 | 原窗五数 |
| --- | --- | --- | --- |
| Q01 | R.PCI_HEADER_TYPE | 78/78 | 46/1/0/6/c8c21370b9cc |
| Q02 | R.PCI_HEADER_TYPE_MASK | 79/79 | 37/1/0/5/86d10b4749c3 |
| Q03 | R.PCI_HEADER_TYPE_NORMAL | 80/80 | 36/1/0/5/6319303acb34 |
| Q04 | R.PCI_HEADER_TYPE_BRIDGE | 81/81 | 36/1/0/5/3a9bf7b829a5 |
| Q05 | R.PCI_HEADER_TYPE_CARDBUS | 82/82 | 37/1/0/5/13f06b1a8b51 |
| Q06 | R.PCI_BASE_ADDRESS_2 | 97/97 | 65/1/0/6/d88d6522dde4 |
| Q07 | R.PCI_PRIMARY_BUS | 130/130 | 56/1/0/4/fd44b78f94d0 |
| Q08 | R.PCI_SECONDARY_BUS | 131/131 | 59/1/0/3/fd88bac4f587 |
| Q09 | R.PCI_SUBORDINATE_BUS | 132/132 | 77/1/0/3/2ebf0abb2361 |
| Q10 | R.PCI_SEC_LATENCY_TIMER | 133/133 | 80/1/0/3/dc1fbf1ad54f |
| Q11 | R.PCI_CB_PRIMARY_BUS | 173/173 | 54/1/0/3/dd7f2ec1d459 |
| Q12 | R.PCI_CB_CARD_BUS | 174/174 | 56/1/0/4/6478b59d0bd4 |
| Q13 | R.PCI_CB_SUBORDINATE_BUS | 175/175 | 66/1/0/3/3760e3d724dc |
| Q14 | R.PCI_CB_LATENCY_TIMER | 176/176 | 63/1/0/3/7848cef489a2 |
| Q15 | P.pci_hdr_type | 93/97 | 129/5/0/3/7f0542d0c079 |
| Q16 | P.pci_setup_device | 120/120 | 31/1/0/1/d958037d0240 |
| Q17 | P.pci_setup_device | 125/126 | 77/2/0/2/305e06f0ea9e |
| Q18 | H.pci_dev | 516/516 | 68/1/0/9/c134aaf00a6f |
| Q19 | H.pci_dev | 599/599 | 61/1/0/5/96667057eacf |
| O01 | R.layout-1 caption | 129/129 | 42/1/0/1/ee15693c7064 |
| O02 | R.layout-2 caption | 169/169 | 39/1/0/1/5b4e368bfba9 |
| O03 | R.primary latency contrast | 77/77 | 47/1/0/5/4400adacf9bb |
| O04 | R.I/O windows adjacent | 134/135 | 89/2/0/7/cd7d911fc147 |
| O05 | R.CardBus memory base/limit | 177/178 | 71/2/0/4/d0db7dfc1420 |
| O06 | H.software bus members | 840/841 | 100/2/0/11/818653b89a33 |
| O07 | H.commented busn_res | 834/834 | 68/1/0/3/3ceb53c38d6c |
| O08 | P.comment context | 127/128 | 75/2/0/2/7e6780a624cb |
| O09 | TY 类型声明 | 15 | 19/1/0/3/4e780d090f6e |
| O10 | UT 类型声明 | 21 | 30/1/0/3/a6024bffdfca |

两组位置定义和遮罩赋值直接原文如下。R.L130–133、R.L173–176、P.L125–126，作者逐件按实际采用的单槽再取。

R.L130–133，272/4/0/13/558109fa1cc5。

~~~c
	#define PCI_PRIMARY_BUS		0x18	/* Primary bus number */
	#define PCI_SECONDARY_BUS	0x19	/* Secondary bus number */
	#define PCI_SUBORDINATE_BUS	0x1a	/* Highest bus number behind the bridge */
	#define PCI_SEC_LATENCY_TIMER	0x1b	/* Latency timer for secondary interface */
~~~

R.L173–176，239/4/0/13/b2e4fe5b4913。

~~~c
	#define PCI_CB_PRIMARY_BUS	0x18	/* PCI bus number */
	#define PCI_CB_CARD_BUS		0x19	/* CardBus bus number */
	#define PCI_CB_SUBORDINATE_BUS	0x1a	/* Subordinate bus number */
	#define PCI_CB_LATENCY_TIMER	0x1b	/* CardBus latency timer */
~~~

P.L125–126，77/2/0/2/305e06f0ea9e。

~~~c
	dev->hdr_type = hdr_type & 0x7f;
	dev->multifunction = !!(hdr_type & 0x80);
~~~

两份构建探针各自回到三版原行并保存真实比较时刻。OPT 的 time/直接 master L41 均 cbbe2a0a6613，历史 L40 为 c507a180ec1d。PAN 的 time/直接 master L79 均 fbc05cdd7f27，历史同 L79 为274d8814828a。两版相同 Blob 仍按各自 ref 区分。不能用探针证明活动编译参数或实际映像。

## 输入、观察图与验收数

每案提供两个有身份的普通观察视图 V0、V1，每个元组为 [H,B18,B19,B1A,B1B,U,Q]。表列的为所选视图，另一视图统一为 [1,0,1,4,32,0,1]。全部十进制，? 表示该选定观察没有此项。H 为原头字节，U 为给定上游总线号，Q 为给定目标总线号，均在0至255。所有已给的字节由各自视图提供，不能跨视图补齐。空是证据或条件的状态，数0和布尔 false 都是实得结果。

| 案 | 视图 | H / 18 / 19 / 1a / 1b / U / Q | 每侧有值数 | E12 设计对照 |
| --- | --- | --- | --- | --- |
| C01 | V0 | 1/0/1/4/32/0/1 | 12 | ["BRIDGE",0,1,4,32,true,4,true] |
| C02 | V0 | 129/2/3/7/128/2/7 | 12 | ["BRIDGE",2,3,7,128,true,5,true] |
| C03 | V0 | 1/2/3/7/0/9/2 | 12 | ["BRIDGE",2,3,7,0,false,5,false] |
| C04 | V0 | 2/4/5/5/16/4/5 | 12 | ["CARDBUS",4,5,5,16,true,1,true] |
| C05 | V0 | 130/9/10/12/42/9/13 | 12 | ["CARDBUS",9,10,12,42,true,3,false] |
| C06 | V0 | 1/1/8/4/0/1/? | 12 | ["BRIDGE",1,8,4,0,true,0,false] |
| C07 | V0 | 1/7/0/255/255/7/128 | 12 | ["BRIDGE",7,0,255,255,true,256,true] |
| C08 | V0 | 0/120/86/52/18/10/10 | 5 | ["BAR2",305419896] |
| C09 | V0 | 128/0/192/254/202/1/1 | 5 | ["BAR2",3405692928] |
| C10 | V0 | 3/0/1/8/4/0/1 | 5 | ["OTHER",3] |
| C11 | V0 | ?/0/1/4/32/0/1 | 1 | ∅ |
| C12 | V0 | 1/0/1/4/?/0/2 | 10 | ∅ |
| C13 | V0 | 2/?/1/3/17/0/3 | 9 | ∅ |
| C14 | V0 | 129/2/?/5/20/2/5 | 8 | ∅ |
| C15 | V0 | 0/52/?/120/86/0/7 | 4 | ∅ |
| C16 | V1 | 130/8/9/11/0/8/8 | 12 | ["CARDBUS",8,9,11,0,true,3,false] |
| C17 | V0 | 1/2/3/5/8/?/3 | 10 | ∅ |
| C18 | V1 | 2/5/6/7/32/5/? | 10 | ∅ |

每侧图固定12条正向边，每个格给定义、输入来源、有序步骤、实到值/未访/已访无值、输出类型和含单位的事件。A 用层级键与逐字节位掩码；B 另从原定义与原输入用 DOT 实箭头和本侧 case 属性建表，头字节按 divmod(H,128) 得多功能与低部，BAR2 以两半字合并，闭区间通过列举整数复算。图 B 先依共同观察顺序登记原字节，再作其独立算式。各自签冻并重新解析；任何一侧的格不能借另一侧的实键或原值段。

| 边 | 尾 → 头 | 按次序访问的量与该格输出 |
| --- | --- | --- |
| E01 | scenario → view | 材料指定的 V0 或 V1。结果为视图ID。 |
| E02 | view → raw_header | 先E01，再取所选视图0x0e。缺H只阻断本格与赖它的后继。 |
| E03 | raw_header → header_fields | 先E02。输出 [H & 127, int(!!(H & 128))]。两存储目标及表达式类型分别记。 |
| E04 | header_fields → layout | 先E03低部，0给 BAR2，1给 BRIDGE，2给 CARDBUS，其他给 OTHER。 |
| E05 | layout → primary | 先E04。仅桥两型按本布局的符号取0x18，输出主总线字节。 |
| E06 | layout → secondary | 同一守卫后独取0x19。普通桥为 secondary，CardBus 为 card bus。 |
| E07 | layout → subordinate | 同一守卫后独取0x1a，输出从属上界。无需 E05、E06 成功。 |
| E08 | layout → latency | 同一守卫后独取0x1b，保留未换算的 timer 字节。与 H.L840 及 R.L77 分开。 |
| E09 | primary → parent_equal | 先E05，再取同视图 U，输出 p==U 的模型 bool，不读取其他编号。 |
| E10 | secondary → interval | 先E06，再E07。输出 [s,t,w]，s<=t 时 w=t-s+1，否则 w=0。保留 s,t。 |
| E11 | interval → member | 先E10。w=0 立即返回 false，跳过 Q。否则读 Q，先做 s<=Q，仅真时再做 Q<=t，输出 bool。 |
| E12 | layout → observation | 先E04；OTHER用E03低部，给 ["OTHER",k]。BAR2依18、19、1a、1b顺序读原字，给 ["BAR2",raw32]。桥分支按E05、06、07、08、09、10、11取，给 [layout,p,s,t,lat,parent_equal,w,member]。首个缺项停其余依赖。 |

E05–E08 的桥守卫不成立，各自空且原字节未访；E12 的0型直接从同一视图读原字节，不使用这四个空格。每格执行自己的依赖顺序。某格未访不抹去其他独立格已经取得的值。向 E10、E11、E12 等多输入格给有序辅助端点、边/属性原键、首次未给的原偏移或控制格、传播来源和类型。源宏规定布局；E09–E12 的比较与选择逻辑源自本合同，绝不能登记成 P/H 中发生的真实运算。

A 的 216 格由18×12展开。B 独读的216格另计。每侧格/实值/空/结果事件为216/163/53/163，合计432/326/106/326。固定样为 C02、C06、C15、C18，每侧48/38/10/38，两侧96/76/20/76。结果非空恰有一项结果事件；步骤读取另账。C02 在上界7仍命中，C04 的[5,5]宽1，C06 即使 Q 未给仍得 false，C07 的[0,255]宽256；C12 缺延迟，E11仍真而E12空。C13 缺0x18不阻断 s,t，C14 缺0x19 时不推成空区间，C15 在0型组字先得0x18、在0x19停，C16/V1 的 CardBus 目标8低于9，C18/V1 只在取得非空区间后缺Q。独审从最终两图的定义、箭头、每个格原字与单位重取全数；不能用合同对照表代替另一侧的结果。

## 252 文档退项与逐项判闭

作者按“已补证、待独审”登记每项。以下原件保留在各自首次版本。后继独审逐项取成品、历史首证、当时 P13，再签各自结论；一项若证据不足就留 OPEN 并列出实际缺处。

**R252-01**　I252 首诊至条件 L234–241，1059/8/0/0/8a0329567c95。D252 在新键下逐字带入前件两份完整表。设计席按各版原始字节对比，合计2060065字节。成员原签 3a12a56f5ea8。

| D251 首键、原行、字节段 | D252 键、原行、字节段 | 同序含尾五数 |
| --- | --- | --- |
| historical_375_editions 4906/5280 [3896327,4720207] | historical_source_catalog 1768/2142 [2894491,3718371] | 823880/375/0/0/aaee804933da |
| historical_prior_edges 5357/13720 [4883413,6119598] | historical_source_uses 2144/10507 [3718395,4954580] | 1236185/8364/0/0/fb8447996b5f |

补证需在 D253 列两组实际比对和定位，逐个从375个首版目录项、18354个去重窗和8364条前序消费回开所需原件。版本、源键、物理窗与值段签、上代行、这次具体使用处各自可逆。只给各组固定原件和稳定成员键，允许连续且意义一致的段共用一行，要求有明确展开规则，首末及每个实用成员能逐个回到原值。E253 在 D253 冻结后重新解析实际成品及相关件用处，须找出全部当前使用者。单列真正新取的来源与252六件和待发表三件。独审按原序比较两个旧块的字节和解码结构，检查六件、内嵌 JSON、DOT 属性、改名键及跨段连载中是否仍复写整表。验证原资料可回开、每个当前直接用处有证、六件中完整再现数为0，方可单签 CLOSED。禁止复制旧整表给两张图或新索引作为证明。

**R252-02**　I252 首诊至条件 L243–251，1366/9/0/0/5cb74a139399。E252 的三行把空访问登记为 SOURCE_OPERATION 且 operation_value_applies 为真。成员原签 dad8a388982d。D253、E253 对每一个原命中给该侧真键、原行/值半开段、返回/首因、投影/已访/实得步骤、符合源码的修订分类和本件消费。以下每行并列 A/B 成对坐标；末列是 E252 两个 true 值段的起点，长度各4，未含行尾。

| 槽、案、边 | E252 原行 | A 原格行/短签 | B 原格行/短签 | true 起点 A/B |
| --- | --- | --- | --- | --- |
| Q13 C06.E06 | 3044 | 2195/4864270bf931 | 2227/3004528b7f20 | 463317/476167 |
| Q13 C07.E06 | 3044 | 2208/fd0d7f9a1081 | 2228/b72562c3ff76 | 464056/476916 |
| Q19 C06.E12 | 3050 | 2201/323d8827ac4e | 2353/992234c5a22b | 701736/715361 |
| Q19 C07.E12 | 3050 | 2214/268cf7287a93 | 2354/fb52c42fed55 | 702497/716131 |
| Q19 C08.E12 | 3050 | 2227/a5675d386cb2 | 2355/e799d891d611 | 703258/716901 |
| O14 C01.E12 | 3076 | 2136/4fb63d8a7a69 | 2348/a9c75476568a | 1511936/1526358 |
| O14 C02.E12 | 3076 | 2149/81c1a146084f | 2349/ec9c658fd690 | 1512722/1527157 |
| O14 C03.E12 | 3076 | 2162/f9c4981fff6a | 2350/df67f0d47cc9 | 1513509/1527957 |
| O14 C04.E12 | 3076 | 2175/c42e4efc1614 | 2351/a56b3a456991 | 1514296/1528757 |
| O14 C05.E12 | 3076 | 2188/7c43af000449 | 2352/97d31e150526 | 1515078/1529552 |
| O14 C06.E12 | 3076 | 2201/323d8827ac4e | 2353/992234c5a22b | 1515864/1530347 |
| O14 C07.E12 | 3076 | 2214/268cf7287a93 | 2354/fb52c42fed55 | 1516674/1531166 |
| O14 C08.E12 | 3076 | 2227/a5675d386cb2 | 2355/e799d891d611 | 1517484/1531985 |
| O14 C09.E12 | 3076 | 2240/da4a2ac0c3d9 | 2356/c0e137f21938 | 1518304/1532814 |
| O14 C10.E12 | 3076 | 2253/95b4d919da46 | 2357/b7b3e420522b | 1519149/1533668 |
| O14 C11.E12 | 3076 | 2266/1f2a0a54d642 | 2358/cdb9d40dda4d | 1519938/1534466 |
| O14 C12.E12 | 3076 | 2279/9fc981e74a9d | 2359/291882fd8fc1 | 1520728/1535265 |
| O14 C13.E12 | 3076 | 2292/49091efd6a9c | 2360/32a189e00167 | 1521521/1536067 |
| O14 C16.E12 | 3076 | 2331/cc7945f9024b | 2363/9ae916e054d8 | 1523962/1538535 |
| O14 C17.E12 | 3076 | 2344/95c39a5ecb7d | 2364/b6d845c801ab | 1524747/1539329 |

Q13 对照 I.L397–400，82/4/0/4/4bbf6e48c16a。E252.L3044 原行 51873/1/0/0/22c532d7bbac。

~~~c
	if (bpb->fat_fat_length == 0 && bpb->fat32_length == 0)
		goto out;

	error = 0;
~~~

Q19 对照 I.L459–461，76/3/0/4/b72ccf5d3bdd。E252.L3050 原行 53737/1/0/0/852ba818a6ce。

~~~c
	error = -EIO;
	if (logical_sector_size < sb->s_blocksize)
		goto out_fail;
~~~

O14 对照 I.L600–603，101/4/0/5/41aeeaf467f2。E252.L3076 原行 29111/1/0/0/e13a7dbcb098。

~~~c
	root_inode = new_inode(sb);
	if (!root_inode)
		goto out_fail;
	root_inode->i_ino = MSDOS_ROOT_INO;
~~~

Q13 四处是两侧 C06/C07 E06，早返 R 或 F，未访长度双零及其后的成功赋值。Q19 六处是两侧 C06/C07/C08 E12，直接到 OUT_INVALID。O14 三十处是两侧 C01–13、C16、C17 的 E12，11个几何观察已截断在 I.L515，4个错误案提前分流。O14 留后继入口普通定位，不能以格本身有输出推定该源码操作实到。三处的其余格、未给的案、全部31个正式加14个普通槽都须按原件复开；这40个原错值、其余合法用法、注释、条件未访及访问缺值分别计。D/E及 M、T、A、B 实际转述按真实存在逐件回读，列本件的键、行、五数与用途；不消费该项的件给实际检查范围。独审核四十处一一成立，额外核未改语义的正常/缺证格、当批槽及转述一致，方可单签 CLOSED。保留252的31/31/0另14，不能通过降低引文总数补正文书。

**D00-252**　作者冻结是 []，独审后有序成员 R252-01=false、R252-02=false。I252.L217–218 两个成员规范摘要 3a12a56f5ea8、dad8a388982d；L539–541 登记两次原签和组签 08f981e2ff32。新作者保留原值，并给两笔分别修订的实物。新独审先取得两个具名成员实际签、核实际字节和规范化签及真假，再另取集合样本、P13、上海实刻单独签集合。两成员实闭才可闭组，部分闭合须保留真假顺序和未达成员。集合不进入文档或技术总数；253作者的本批新退项集合按当时实际情况列，未来独审首诊另记。

到252独审 R250-01 单签579824b9e031、R251-01 单签b6b5719938d0、R251-02 单签f3561e7785d7，组签 D00-250 f2d668d9885d 及 D00-251 10e697afd01f，均为闭合。R250-02 的251原签 babfc8a61702 独立保留。245从 [] 经三 false、false/true/false 至三 true；246、247各一 true，248是具名空组，249一 true、250/251各两 true。原首笔、每次处置与实际组签分别回开，各期状态按其当时的结论留存。

## 逐门实比与新证据条件

I252.L273–524 的252个唯一限定 ID 分六列留据。冻结时145/3/102/250，独审后148/2/102/252，顺序为已闭文档/开放文档/技术待证/合计。253从后者承接。148个此前首次文档诊断已按 D252.L1002–1149 返回相应原件，含后十项嵌入首诊；加 I252 两个首次文档共150。作者不能自判闭。252项逐笔保存限定ID、前判与时序、当时签者/原生轮/时刻精度、本期处置、首版证据/当前消费、实际判据和阻断。后继独审保留签前原账与签后计数。技术待证、开放文档、具名空组和仍有成员的集合分开。

技术首件从直接父树的缺位起逐版回开。D252.L548–648 与 L650–750 给251以前101个首根及比较指引，设计席已核78个首次版本、1408个直接字段及359个有序实质判据的原值窗。加第252批首版，共79个首次版本、102门。D252.L420–444 实根7901字节/25 LF/8a931d876be0，含24个直接键；去掉存放首笔文件摘要的 first_receipt_short12 后，23个直接值与原作者首笔 a7b95020c19f 解码完全相同。旧101加本次按完整根为1432字段，按23项原记录值另算为1431，分母标清。359加本门 scope/authorization_needed/evidence_needed/reopen_when 四判据为363；evidence_needed 内的五条原顺序保留。七字段、helper、块大小、几何实际采用的原授权句取 C322.L452/a76600523591。

每一旧技术门都从其首次 D 冻结版、Blob、真实根键与直接字段重取，并按原顺序逐判据比新题。把题域、许可范围、需取得的非敏感原证、同次对象和重开条件逐记为相同、条件共用或不同，并标具体事实。两种方向各自保留独缺证以及阻断项。复杂值可以保留可逆短定位，不复制整份 P13、首笔、样本或成套索引。逐门可读的比较须由当次线程完成，不能将252的84不同、17部分、0等价照搬作253结果。

U217-01 的头字节与类型须在同一功能和同一观察时点才可能共用，原八字段与扩展查询仍待证。U222-01 需域、总线、devfn、选择字和格式前缀，上游号与其软件对象须有同一实例才可关联。U236-01 的0型BAR2可在同一视图共用原 dword，地址、配对、ROM和用途分别需要。U237-01 需地址窗口的类型、寄存器、地址单位和转发对象；总线号闭区间不会提供地址窗或真实转发。U232-01 是根操作表和实参/返回，U234-01 是扩展能力链，两者均须独立比较。U251 的分区登记、U252 的 FAT 引导参数与本题的桥头/区间分属不同观察。所有102门的实际结果以首根实比为准。

若要将本次字段解释归于真实采用，须由 Owner 另授指定构建、目标 PCI 功能及同次非敏感只读观察。重开依次需有效功能身份和选中视图、所用配置来源与实际读序/返回、头字节和两项存值、两型相应的四个原字节、可归属的上游/下游软件总线及目标号、实际消费者与采用边界。模型中的 U、Q 和区间比较无权证明真实树关系。做完最终两图全比和102旧门实比后，如某旧门充分涵盖则用原门说明；确有不同缺口，由实际发现者另读两图四案、本人 P13 再取当时上海时刻首签 MyOS2:253:U253-01。首根保留全部有型字段、原序判据、原签人和两种阻断。当前设计席未登记此号。

重开216至252共37期冻结与独审后账。217保留先发 G00 后完成末段实读的原时序，218按本人读完后发 G00 的新序。历史 60组图的9366/5716/3650/5860及样2430/1602/828/1678加252双图，62组为9798/6040/3758/6184，样2526/1662/864/1738。236至251五次分件样80笔7470格，加252五笔各96格为85笔7950格；252另有全比432，含签前样共912。245至252全比分期128、504、448、504、432、432、432、432，各自按实际冻结件读。旧图224对223两组更正、217时序例外、247作者29/29/0与独审29/28/1及正式子集28/28/0，如实留源。248至252分别36/36/0另1、22/22/0另2、16/16/0另2、9/9/0另11、31/31/0另14。

## 成品、签署与发表

六件目标为 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bridge-bus-numbers-253/ 。作者在本次正式发表的 C323、AD252 内嵌 I252、K252 全文与28项完整段末确认后，才以本人身份首取 G00。冻结清单、同批三件、六件所引原件与实际采用义均可按各自固定版和真实行开出。

| 件 / 后继文件 | 必须能从该件独立检查的内容 |
| --- | --- |
| MANIFEST.md | 最后核其余五件的五数及真实签时，六件逐一登记实际来源、P1–P13、自检和发表边界。 |
| kernel-pci-bridge-bus-numbers.md | 18案显示实际取数与解释，区分两型字段、上游对应、闭区间及末字节。逐案列源、已给/缺证/跳过、两路实格与首因。 |
| facts-and-boundaries.yaml | 层级图对12边逐案列有序输入、来源、定义与结果原位置、类型、单位、实到/跳过、输出事件及终点。 |
| kernel-pci-bridge-bus-numbers-paths.dot | DOT 本体保存12条方向正确的箭头、各自定义、直接依赖和18案可独立解码的属性。核引号、转义、字段及所在字节；只读文本。 |
| deferred-findings.yaml | 102个原门的直接原窗及当次实比、150项文档逐笔定位，两退项源证、修订与组处置；本次真实新首笔另记。 |
| evidence.md | 按冻结 A/B 实物回取，含图全文短签、每个定义和格的原键与值段，Q/O按实到语义，另回开冻结 D 及逐件历史用途。 |

各件自行列实际 inputs_read、版与用途。每项用本件消费键/物理行、原版与仓库路径或具名原件、原键、起尾行、字节半开段、五数追到实值。图区别原属性字符串/解码内值/外层箭头。短定位须可直接重开最终源，不得只链到上一代清单；范围和类型必须贴合其内容。163个实值含0、false，53个空各有原因。相同原窗可共享稳定编号，当前每个实用处保持独立指向；旧字段须查首版，当前键必须查当前最终件。最终五件单独冻结后 M 回读，避免使用 M 自身待定摘要。

作者、独审各自独立取数。先分别真实取得 A/B 定义、原格和 P13，签冻 A，再签冻独立的 B。随后在冻稿上 COMPARE 全432格及102旧门，记录同次返回，按真实时刻签结论。若需新技术首笔，FIRST 另取四案96格后再签。D、T、E、M 各自签前另从两图重取96格，E 另从冻 D 回开真实键，M 回开五件。无 FIRST 时为全432加384样，合816；有 FIRST 时合912。每份按实键、定义/箭头/案例行、半开原载荷、分母、首次失效/传播、类型和当次签使用，不能把旧样充新样或嵌入上次整张取数表。独审本人从两件独立解码重做全比后，在两成员和集合各自签前再开96格和相应原证；技术/正式/报告/交回各取本人 P13 并另签。样本及原件先返回，署时随后取，不在同一预填计划里生成未来收据。

P1 检成品、摘要、公开字段、解码文本及文件名；P2/P6 逐条定义体内原文复比，候选不能充作实得；P3/P4 给出固定 ref、活动/注释、构建分支与三版全词检索；P5 区分源码、设计模型与真实观察；P7/P8 按签者权限保留待证；P10 列实参、单位与表达式/存储类型；P11 逐项、逐段与逐件复读；P12 阶段2；P13 分别取本席原生近次、累计六数、峰值事件、上下文限及原时间。P9 的1/2/3/4/5/7/8/9/11/13限静态文书，6按外引回执，10按六件新增及旧树比对，12按交付类别。完整本地 P9、项目程序与脚本、编译、预处理、链接、Graphviz、VM/模拟器、实机、真实 I/O、安全测试及密码分析均 NOT_RUN。

X18 唯一串行发表。先核 Owner 最新后决、在途、实际前头与单父追加；禁止覆盖旧件。执行六件及主线三件各自回读固定 Git、活动与固定 Contents、API Blob、实际检出、原稿、前树路径/类型/模式/对象。大文件取得完整原始字节。PR16/17 三类讨论逐页到空，核正文 UTF-16 长度、正文签、评论四字段与唯一回执。取得真实发布后回执才记 G04；原作者同人另轮回读停笔。失败先核是否已生效，再按63号实况处理。

252执行后从冻结标记账实际读得914正、3432负。本次新增11个正标与92个零命中要求，8个旧负拟转正，集合推算925正、3513负，实数须等发表后回读。252本轮正项是独审、限定技术、正式处置、两个首次文档、三个已闭成员及两个已闭集合；253本轮仅 TASK_RELEASE。旧正项及既有正式交付不重发、不列负。本次为正常批，未发 FIVE_BATCH_HOLD。

## 设计署名

本人 MYOS2-LEAD-002-CODEX-DESIGN-253，原生 01a2bf93-0e83-71c3-94a6-458641e4a301，本轮 01a2bf93-13df-7b00-8802-1906e98ebd79，gpt-6.2-astra / max，后台 UNATTESTED，仅现有订阅。19个正式候选、10个普通窗、18案12边与上述格数均是设计校准。模型采用独立 A/B 算法，非公开代码只用于固定文字和普通值。作者、独审、实际发表和真实观察另按当时证据办理。

本席签前 P13，依次输入/缓存输入/缓存写入/输出/推理输出/总数。最近原生样本 477/478/2026-12-29T02:26:00.463Z/bd0a4e98ce3e，近次 233158/222359/0/1850/1474/235008，累计 9677468/9239776/0/38866/6840/9716334，上下文限 258400。峰值样本 167/168/2026-12-29T02:15:30.916Z/d19d56fb124c，近次 240388/229029/0/34/0/240422，累计 2962745/2742646/0/4758/1561/2967503，上下文限 258400。

设计署名 MYOS2-LEAD-002-CODEX-DESIGN-253，上海 2026-12-29T10:26:13.312562+08:00。
