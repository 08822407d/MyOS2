---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-PCI-BRIDGE-ADDRESS-WINDOWS-237
batch: 237
contract_number: 307
phase: 2
record_type: kernel_pci_bridge_address_windows_contract
evidence_class: 固定源码字段、题给区间运算、实发原件与具名裁定
status: final
produced_by: gpt-6.2-astra
designed_by: MYOS2-LEAD-002-CODEX-DESIGN-237
signed_by: MYOS2-LEAD-002-CODEX-DESIGN-237
designer_task_id: 01a2b215-0a61-7da3-a7ee-b0b2eecc8ce7
client_model: gpt-6.2-astra
client_reasoning_effort: max
model_per_owner: gpt-6.2-astra / max
backend_attestation: UNATTESTED
subscription: existing_only
date: '2026-12-26T19:34:51.262938+08:00'
date_timezone: Asia/Shanghai
base_snapshot: refs/remotes/origin/time @ a039d9803ade
source_pin_short12: a039d9803ade
exec_parent_short12: 360b02f915bb
preceding_release: 1f153e2b6b2f
adopted_review_sha256_short12: a0c478fcb06e
sole_publisher: MYOS2-A-X17
coordinator_task_id: 01a291e4-a608-7b33-b178-45ff34624829
owner_order_turn: 01a2b1e6-6634-76b0-8e4b-093e7e191f5b
execution_status: READY_FOR_DISPATCH_AFTER_MAINLINE_READBACK
activation: 236 裁定、检查点和本合同实际发表回读后由 X17 另行实派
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
- agent-workspace/lead/MYOS2-LEAD-002/306-kernel-pci-bar-slot-layout-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-LINK-SPEED-WIDTH-235-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-26-pcie-link-speed-width235-reviewed-pci-bar-slot-layout236.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bar-slot-layout-236/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bar-slot-layout-236/kernel-pci-bar-slot-layout.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bar-slot-layout-236/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bar-slot-layout-236/kernel-pci-bar-slot-layout-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bar-slot-layout-236/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bar-slot-layout-236/evidence.md
- mykernel/include/uapi/asm-generic/pci_regs.h
- mykernel/include/linux/device/pci.h
- mykernel/drivers/pci/probe.c
- mykernel/include/linux/kernel/asm-generic/int-ll64.h
- mykernel/include/uapi/asm-generic/int-ll64.h
- agent-workspace/lead/MYOS2-LEAD-002/287-kernel-pci-header-fields-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/292-kernel-pci-function-coordinates-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/302-kernel-pci-root-ops-routing-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/304-kernel-pcie-extended-capability-headers-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/305-kernel-pcie-link-speed-width-contract.md
- I236 独审原签、X17 采纳、作者停写与双回读、两份具名首笔
- 表列 63 份技术门初发物和 215 条具名签词
- 28 项规范及表列分支对照、启动原句
source_versions: 下表按提交、逻辑路径、Blob 和整件摘要取原物，I236 另绑定实际发表外层。
source_ranges: 物理行从一计，含原行尾。类型值按原键序、紧凑 UTF-8 JSON。
open_questions:
- R236-01 单项文档补正与 D00-236 分别待后继具名独审。
- 86 项技术待证逐项保留原权限、取证与重开条件。
- 将桥头区间关联到实际设备、同次寄存器组及直接消费者，须另有授权和原证。
---

# 307　PCI 桥后地址窗口的基址、包含式限址与地址归属

同一个配置头偏移 0x20，在普通头可表示 BAR4，在桥头可以表示后方内存窗口的基址。这个包让维护者从已归属的两个低段字段、可选的一对高段和一个查询地址，判断能否形成闭区间、边界是否有序、跨度有多少字节，以及查询值是否在内。I/O、普通内存和可预取内存共享区间判定，采用各自字段宽度、粒度和高段规则。

## 第 236 批实况与本轮入口

Owner 在 X17 原生轮 01a2b1e6-6634-76b0-8e4b-093e7e191f5b，直接用户序号 4706 要求“你继续推进下一个5批任务，完成第240批后按原令办理新老对话交接。” 原 20 批交接、每次 5 批至 300 或提前完成的指令在 X16 原生轮 01a277b3-3e3d-7212-8fe0-8889d75dea13。工作令第 30、31 条和现有订阅适用。X17 是唯一协调和发表人，客户端 gpt-6.3-astra / ultra，后台认证 UNATTESTED。作者 EXEC-96、独审 REVIEW-236、设计 DESIGN-237 各自署名。

第 236 批有界技术裁定 PASS_BOUNDED_SOURCE_MODEL，正式文档 RETURN_DOCUMENTATION。13 案 BAR、搭档和扩展 ROM，两图各 182/99/83/99，V03/V05/V09 各图合计 42/20/22/20，作者、独审 P6 均 15/15/0。具名独审原稿 I236 整件短12 a0c478fcb06e，经 X17 采纳。作者冻结 128/0/86/214，独审后 128/1/86/215，四数依次为已闭文档、开放文档、技术待证、限定 ID 总数。D00-236 独立为 OPEN，名下只有 R236-01。

源根 time a039d9803ade。实发执行提交 360b02f915bb 唯一父 86f1323a969d，2740 个旧非树对象均保留，六新增 2812504 字节，得到 2746 项。首次 G00 为上海 18:35:49，正/负 783/2251。X17 的 G04 为 18:59:31，作者本人 G04 为 19:00:41，两次 784/2250。作者 01a2b1e9-05f3-7bf2-a8ed-0aac9b4e4b00，gpt-6.2-sol / max，UNATTESTED，于 19:01:34.527542 停写。独审 01a2b203-d90b-73c1-b5e8-184a87518297，gpt-6.2-astra / max，UNATTESTED，于 19:19:16.089 署名。原 G04 证明短12 0705de940e62。[第 236 批作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-8091319453)

236 裁定、检查点与 307 合同同次实际发表并经 X17 回读之前，本窗 0/5，本代 15/20，X17=15。该回读成立才计 1/5、16/20、X17=16。237 属同一授权窗，作者及独审等 X17 分别实派，作者序列下一个为 97，本件没有指定执行者。首次 G00 未取，首项未发起，结果目录未建，业务写者 0。240 裁定、检查点与 241 合同回读成立才计 5/5、20/20、X17=20，后台和在途核清后办理新老对话交接。241 停在派作者前，等 Owner 在接续端另令。历史 C12=9、C13=1、X14=22、X15=10、X16=20。

## 版本、原件和技术范围

本任务适用 agent-workspace/tasks/00-gpt-task-protocol-v2.md 全部十三条。公开 Git 定位使用短12。B/LF/CR/TAB 为字节、换行、回车与制表符数。文档中的结构导航与字段用处分别登记。

| 别名 | 固定来源 | 版本 / Blob | B/LF/CR/TAB · SHA-256 短12 |
| --- | --- | --- | --- |
| C306 | [agent-workspace/lead/MYOS2-LEAD-002/306-kernel-pci-bar-slot-layout-contract.md](https://github.com/08822407d/MyOS2/blob/1f153e2b6b2f/agent-workspace/lead/MYOS2-LEAD-002/306-kernel-pci-bar-slot-layout-contract.md) | 1f153e2b6b2f / 6e4015e08eef | 63296/550/0/0 · 58e0008adf07 |
| AD235 | [agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-LINK-SPEED-WIDTH-235-review.md](https://github.com/08822407d/MyOS2/blob/1f153e2b6b2f/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-LINK-SPEED-WIDTH-235-review.md) | 1f153e2b6b2f / c147150955a2 | 83696/834/0/0 · 8bbde9c376f8 |
| K235 | [agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-26-pcie-link-speed-width235-reviewed-pci-bar-slot-layout236.md](https://github.com/08822407d/MyOS2/blob/1f153e2b6b2f/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-26-pcie-link-speed-width235-reviewed-pci-bar-slot-layout236.md) | 1f153e2b6b2f / 841bb6698bf1 | 12284/184/0/0 · ea89e41a3d29 |
| REG | [mykernel/include/uapi/asm-generic/pci_regs.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h) | a039d9803ade / c94ea649681d | 61841/1136/0/2973 · 2b63a298f700 |
| DEV | [mykernel/include/linux/device/pci.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/device/pci.h) | a039d9803ade / ea7f708f9879 | 105777/2815/0/5672 · 775cc51862f7 |
| PROBE | [mykernel/drivers/pci/probe.c](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/pci/probe.c) | a039d9803ade / e808a2e9aa98 | 8664/301/0/389 · 95278ad0ab1f |
| KT | [mykernel/include/linux/kernel/asm-generic/int-ll64.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/int-ll64.h) | a039d9803ade / 101d49bbd30f | 906/41/0/79 · e169e4f1c4f8 |
| UT | [mykernel/include/uapi/asm-generic/int-ll64.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/int-ll64.h) | a039d9803ade / 14802a5ae5f4 | 874/38/0/53 · 99eec9bd74a3 |

I235 在 AD235.L84–834 逐字唯一嵌入，零起始字节 3743，全文 b31bf20164ce。I236 为同轮待由主线逐字嵌入的具名原件，76518/764/0/0 · a0c478fcb06e。后继作者从实发 236 裁定反查唯一内层起始字节和内外行差，再登记正式提交和外层 Blob。两份源稿各按当时评审签署。[上次主线发令](https://github.com/08822407d/MyOS2/pull/17#issuecomment-8086004640)

下列六件均来自执行提交 360b02f915bb，路径前缀 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bar-slot-layout-236/。各自的签名字段连同原行尾计。

| 别名 | 文件 | Blob | B/LF/CR/TAB · 整件 SHA | 原签行 · 行 SHA |
| --- | --- | --- | --- | --- |
| A236 | facts-and-boundaries.yaml | a40b19c7ed1d | 133033/248/0/0 · 783129c3ea50 | L37 · 7d522ba74765 |
| B236 | kernel-pci-bar-slot-layout-paths.dot | 1d47597772b4 | 151213/236/0/0 · c24ed8b685c1 | L37 · 5a702162b1e1 |
| D236 | deferred-findings.yaml | 4ec1186c6baf | 2110718/464/0/0 · 639257b28dd8 | L464 · 74958982dc18 |
| T236 | kernel-pci-bar-slot-layout.md | 437f43780698 | 103376/99/0/0 · 5cfcf4e1fb42 | L33 · d517d5d12216 |
| E236 | evidence.md | 26da79bdc339 | 151005/215/0/90 · 55e45c955d7d | L34 · 5a97019aed9c |
| M236 | MANIFEST.md | 2d3d9385af99 | 163159/87/0/0 · e98bc9b3cd72 | L52 · 59a6df45fa50 |

既有合同按固定 lead 版 1f153e2b6b2f 检索。本次三个窗口的成对端点、条件高半、包含式跨度和地址成员关系是新的交付。下表给相邻原包的标题证据，可各自重开。

| 原合同 | 相对主线的文件名 | Blob | 标题原行 | 原分析对象 |
| --- | --- | --- | --- | --- |
| C287 | 287-kernel-pci-header-fields-contract.md | dc995d8c48d3 | L219 · a58a8f696a63 | 287 号合同　PCI 设备配置头字段与配置空间长度 |
| C292 | 292-kernel-pci-function-coordinates-contract.md | 07697a8febaa | L176 · 6ccc57867a4c | 292 号合同 · 第 222 批 PCI 功能坐标、选择字与显示前缀 |
| C302 | 302-kernel-pci-root-ops-routing-contract.md | a0c0ee3ff816 | L106 · 3559238eedd5 | 302　PCI 根总线的操作表初始化与读写回调选择 |
| C304 | 304-kernel-pcie-extended-capability-headers-contract.md | 00f50aa9ad50 | L77 · 75893fa57ea9 | 304　PCIe 扩展能力头的标识、版本、长度与下一偏移 |
| C305 | 305-kernel-pcie-link-speed-width-contract.md | 3648d0d16427 | L74 · 42a61c7da23c | 305　PCIe 链路速率与宽度的离线解读 |
| C306 | 306-kernel-pci-bar-slot-layout-contract.md | 6e4015e08eef | L73 · 15aa5aec8bdf | 306　PCI 基址寄存器的槽位、地址和扩展 ROM |

REG.L79、L81 与 PROBE.L120、L125–126 约束桥头选择。DEV.L114–212 为活动结构定义，L156–170 的类型 1 联合体成员提供所选字段的类型。DEV.L69–112 是另一段注释。PROBE.L242–251 的桥分支与读取窗口调用均在行注释中。合同中两个区间算法、标签一致性和查询规则均为明列的 GIVEN 普通整数模型。选定字段及宏来自固定源码。只有头型两行可直接对应实际赋值文本。

## 输入和两种独立核算

每案给 H:u8、K∈{IO,MEM,PREF}、归属于该类的两个低原值 B、L、可选高段 UB、UL 及同类字节地址 Q。所有数是输入常数。源位宽按 u8/u16/u32/u64=8/16/32/64，端点按对应地址宽度无符号表示，跨度按可容纳 2^64 的数学整数，偏移与长度均以字节计。H 的最高位另存，H&0x7f 为 1 时才解释桥字段。以明确寄存器偏移关联源码成员，编译布局、物理转发、空间分配、命令寄存器使能和真实 I/O 均不在计算内。IO 只取 REG.L139 的标准 4 KiB 窗。L140 的 1 KiB 为另一个有名掩码，题给未选。

| K | 低段偏移及类型 B/L | 宽模式另取 UB/UL | 给定粒度 G | 接受的成对标签（低四位） |
| --- | --- | --- | --- | --- |
| IO | 0x1c、0x1d，各 u8 | 0x30、0x32，各 u16 | 4096 | 0/0 为 IO16，1/1 为 IO32 |
| MEM | 0x20、0x22，各 u16 | 无 | 1048576 | 本包只接受 0/0，得 MEM32 |
| PREF | 0x24、0x26，各 u16 | 0x28、0x2c，各 u32 | 1048576 | 0/0 为 PREF32，1/1 为 PREF64 |

图 A 从源码字段顺推。给定 H 和 K，读两标签。标签不同先报 TYPE_MISMATCH，相同而不在本表则报 TYPE_UNMODELED。标准 IO 的低块为 (B & 0xf0)<<8，普通或可预取内存为 (B & 0xfff0)<<16，限址低块从 L 同式求。两掩码将源码 UL 掩码投影到实际输入宽度。窄模式高贡献为零。宽模式两高段各自保留“有这个字段”和“原值等于零”；缺任一则报 UPPER_MISSING。高段分别提升后左移 16（IO32）或 32（PREF64）。低端点为高贡献与基址低块的按位或，包含式高端点再并上 G−1。端点完整即比较，两者逆序只给 REVERSED 与两个原端点。有序时给跨度 hi−lo+1 和 lo≤Q≤hi，后者可以为假。

图 B 从同组原始数重新起算。将正整数或零按 16 作商余，余数为标签，商保留块索引。每个高段单位含 16 个 I/O 块或 4096 个内存块。窄模式块号直接取商，宽模式基址和限址各自用高段乘每单位块数再加低段商。对两块整数比较，以 first·G 和 (last+1)·G−1 得端点。若有序，跨度为 (last−first+1)·G，查询用 Q 除 G 后的商判是否落入块号区间。B 直接取案表报自身类型和中间值。图 A/B 均不得把模 2^64 的零写作全域跨度。类型门、缺席、逆序和正常不命中是不同结局。

## 十五组题值与十三条数据依赖

下表从左至右是唯一案号、H、K、B/L、UB/UL、Q 及预期比较端点。十六进制以 0x 表示，∅ 为未提供，真假为有序区间内的判定。终态只有六种，优先级依次为 HEADER、TYPE_MISMATCH、TYPE_UNMODELED、UPPER_MISSING、REVERSED 和 ORDERED。

| 案 | H | K | B / L | UB / UL | Q | 终态 · 模式 · 两端、跨度、归属 | 每图正格 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| V01 | 0x1 | IO | 0x20 / 0x30 | ∅ / ∅ | 0x3fff | ORDERED · IO16 · 0x2000..0x3fff，8192 B，真 | 11 |
| V02 | 0x81 | IO | 0x41 / 0x61 | 0x1 / 0x2 | 0x17000 | ORDERED · IO32 · 0x14000..0x26fff，77824 B，真 | 12 |
| V03 | 0x1 | IO | 0xf1 / 0xf1 | 0xffff / 0xffff | 0xffffffff | ORDERED · IO32 · 0xfffff000..0xffffffff，4096 B，真 | 12 |
| V04 | 0x1 | IO | 0x30 / 0x20 | ∅ / ∅ | 0x3000 | REVERSED · IO16 · 0x3000..0x2fff | 9 |
| V05 | 0x1 | IO | 0x11 / 0x20 | 0x1 / 0x2 | 0x0 | TYPE_MISMATCH · — | 4 |
| V06 | 0x1 | MEM | 0x8000 / 0x8010 | ∅ / ∅ | 0x80200000 | ORDERED · MEM32 · 0x80000000..0x801fffff，2097152 B，假 | 11 |
| V07 | 0x1 | MEM | 0x0 / 0xfff0 | ∅ / ∅ | 0x0 | ORDERED · MEM32 · 0x0..0xffffffff，4294967296 B，真 | 11 |
| V08 | 0x1 | PREF | 0x2000 / 0x2000 | 0x9 / 0x8 | 0x1fffffff | ORDERED · PREF32 · 0x20000000..0x200fffff，1048576 B，假 | 11 |
| V09 | 0x81 | PREF | 0xfff1 / 0x1 | 0x0 / 0x1 | 0x100000000 | ORDERED · PREF64 · 0xfff00000..0x1000fffff，2097152 B，真 | 12 |
| V10 | 0x1 | PREF | 0xfff1 / 0xfff1 | 0xffffffff / 0xffffffff | 0xffffffffffffffff | ORDERED · PREF64 · 0xfffffffffff00000..0xffffffffffffffff，1048576 B，真 | 12 |
| V11 | 0x1 | PREF | 0x1 / 0x11 | 0x0 / ∅ | 0x0 | UPPER_MISSING · PREF64 · — | 7 |
| V12 | 0x1 | PREF | 0x1222 / 0x1242 | ∅ / ∅ | 0x0 | TYPE_UNMODELED · — | 4 |
| V13 | 0x82 | PREF | 0x1 / 0xfff1 | 0x0 / 0xffffffff | 0x0 | HEADER · — | 2 |
| V14 | 0x1 | MEM | 0x1003 / 0x1013 | ∅ / ∅ | 0x10000000 | TYPE_UNMODELED · — | 4 |
| V15 | 0x1 | PREF | 0x1 / 0xfff1 | 0x0 / 0xffffffff | 0xffffffffffffffff | ORDERED · PREF64 · 0x0..0xffffffffffffffff，18446744073709551616 B，真 | 12 |

V04 须保留逆序端点而不作无符号相减。V08 的两个额外整数随输入保留，窄模式消费数为零。V09 的两高段有不同值，端点跨越 4 GiB。V11 的 UB 确实为零，UL 缺席。V13 即使材料齐全也止于 CardBus 头型。V07 全 32 位、V15 全 64 位的跨度都要比最大地址多一字节。

| 边 | 有序来源→目标 | 成立条件 | 实际取用 / 终点 | 出典或题给 | 每图正格 |
| --- | --- | --- | --- | --- | --- |
| E01 | H→layout | 每案 | 归一头型、记录多功能位 | REG.L79/L81、PROBE.L125–126 | 15 |
| E02 | layout→fields | type 1 | 按种类选成对低段偏移与字段宽 | REG.L134–155、DEV.L156–170 | 14 |
| E03 | fields→tags | 已选字段 | 分别记录低原值和低四位 | REG.L136/L144/L148 | 14 |
| E04 | tags→mode | 两标签相等且属本类题给集合 | 确定 IO16、IO32、MEM32、PREF32 或 PREF64 | REG.L137/L138/L149/L150；MEM32 为题给 | 11 |
| E05 | mode→low_parts | 模式成立 | 分别保留基础块地址和限址块起始地址 | REG.L139/L145/L151、题给粒度 | 11 |
| E06 | mode→upper_presence | IO32 或 PREF64 | 点名两个高段偏移、类型和分别的存在标志 | REG.L152–155、DEV.L166–170 | 6 |
| E07 | upper_presence→high_parts | 宽模式且高段均存在 | 分别取无符号高段并提升宽度 | DEV.L166–170、KT.L17/L19/L21 | 5 |
| E08 | mode→high_parts | 窄模式 | 高贡献为零，题给冗余高段只记忽略 | REG.L137/L149、普通内存题给 | 5 |
| E09 | low_parts+high_parts→endpoints | 低高贡献完整 | 保留基址及包含式限址两个数 | 本节两种构造、上列粒度 | 10 |
| E10 | endpoints→order | 端点完整 | 显式比较基址与限址 | 题给整数关系 | 10 |
| E11 | order+endpoints→span | 端点有序 | 数学整数求包含式跨度 | 题给字节单位 | 9 |
| E12 | order+endpoints+Q→member | 端点有序 | 求 Q 是否落在闭区间，布尔真或假均消费一次 | 题给同类地址 | 9 |
| E13 | case_evidence→outcome | 每案 | 记录唯一终态并引用本案最后已达的字段 | 题给优先级 | 15 |

每图逐案展开 15×13=195 个候选格。一个“+”连结多个有序输入的边算一格，真实输入坐标完整记录。每格次数限 0 或 1，两图各有 134 正、61 零、134 次。E13 每案恰一次，随终态记录本案最后存在的证据。E06 即使一高段缺席仍须给该对存在状态。E10 在逆序案比较一次。E12 在有序但查询落外时仍取一次。结构箭头按两图各自声明端点；B 可以用自身块号等中间名，须显式给与逻辑边的一对一映射。

抽 V02（跨高位 I/O）、V11（高段缺席）、V15（64 位全域）。每图三案 39/31/8/31。V02、V15 各有 12 正 1 零，E08 未取。V11 有 7 正 6 零，只取 E01–06、E13。逐案给两图候选来源、实际有序坐标、真假/未取理由、类型和值、次数及全量和，先从各自格子还原逐边、逐案、三案及全表，再核摘要。数值零、字段缺席、布尔假、空列表各自有独立类型。禁止由摘要生成明细。

## P2 定义内引文

十六个正式引文槽集中于 evidence.md，引用各自的定义范围内所指原行。源文件版本、末端定位和 SHA 均按固定源码含原行尾。每槽保留完整原文、具名定义、真实链接、围栏及本件独立出典。实现的字段和常量对应原引，题给算式在两图注明。

| 槽 | 有名定义 | 导航行 | 正式原引 | 用途 | B/LF/CR/TAB · 原引 SHA |
| --- | --- | --- | --- | --- | --- |
| Q01 | pci_setup_device | PROBE.L111–283 | [mykernel/drivers/pci/probe.c L125–126](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/pci/probe.c#L125-L126) | E01 | 77/2/0/2 · 305e06f0ea9e |
| Q02 | PCI_base_configuration_space | DEV.L114–212 | [mykernel/include/linux/device/pci.h L156–157](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/device/pci.h#L156-L157) | E02 | 35/2/0/12 · 6074ad8b3acd |
| Q03 | PCI_base_configuration_space | DEV.L114–212 | [mykernel/include/linux/device/pci.h L160–161](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/device/pci.h#L160-L161) | E02 | 45/2/0/12 · 76d6afea32f9 |
| Q04 | PCI_base_configuration_space | DEV.L114–212 | [mykernel/include/linux/device/pci.h L163–164](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/device/pci.h#L163-L164) | E02 | 71/2/0/12 · ae5fab9cfe56 |
| Q05 | PCI_base_configuration_space | DEV.L114–212 | [mykernel/include/linux/device/pci.h L166–167](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/device/pci.h#L166-L167) | E06/E07 | 99/2/0/12 · bddfbbe5ef1a |
| Q06 | PCI_base_configuration_space | DEV.L114–212 | [mykernel/include/linux/device/pci.h L169–170](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/device/pci.h#L169-L170) | E06/E07 | 65/2/0/12 · 392bb6fc7994 |
| Q07 | PCI_IO_RANGE_TYPE_MASK | REG.L136–136 | [mykernel/include/uapi/asm-generic/pci_regs.h L136](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L136) | E03 | 64/1/0/3 · de60b2d30310 |
| Q08 | PCI_IO_RANGE_TYPE_16 | REG.L137–137 | [mykernel/include/uapi/asm-generic/pci_regs.h L137](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L137) | E04/E08 | 36/1/0/2 · bf0632175a5e |
| Q09 | PCI_IO_RANGE_TYPE_32 | REG.L138–138 | [mykernel/include/uapi/asm-generic/pci_regs.h L138](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L138) | E04/E06 | 36/1/0/2 · ba6a23c0d599 |
| Q10 | PCI_IO_RANGE_MASK | REG.L139–139 | [mykernel/include/uapi/asm-generic/pci_regs.h L139](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L139) | E05 | 68/1/0/2 · 065aa4bd3b1e |
| Q11 | PCI_MEMORY_RANGE_TYPE_MASK | REG.L144–144 | [mykernel/include/uapi/asm-generic/pci_regs.h L144](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L144) | E03 | 44/1/0/1 · cfbd7f7065ff |
| Q12 | PCI_MEMORY_RANGE_MASK | REG.L145–145 | [mykernel/include/uapi/asm-generic/pci_regs.h L145](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L145) | E05 | 42/1/0/2 · e8ab02c2e561 |
| Q13 | PCI_PREF_RANGE_TYPE_MASK | REG.L148–148 | [mykernel/include/uapi/asm-generic/pci_regs.h L148](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L148) | E03 | 42/1/0/1 · 0428258fb4f0 |
| Q14 | PCI_PREF_RANGE_TYPE_32 | REG.L149–149 | [mykernel/include/uapi/asm-generic/pci_regs.h L149](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L149) | E04/E08 | 38/1/0/2 · 343205656cdd |
| Q15 | PCI_PREF_RANGE_TYPE_64 | REG.L150–150 | [mykernel/include/uapi/asm-generic/pci_regs.h L150](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L150) | E04/E06 | 38/1/0/2 · 7f03fb2bae29 |
| Q16 | PCI_PREF_RANGE_MASK | REG.L151–151 | [mykernel/include/uapi/asm-generic/pci_regs.h L151](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L151) | E05 | 40/1/0/2 · 3c738a93d801 |

设计稿 P6 0/0/0。实派作者预计在 E 件形成 16 条正式引文，其他五件以证据槽、实物键和原窗索引组织行文。签前按六个最终文件逐条重取并据实记 P6 三数。源码注释和 GIVEN 关系均保留各自证据级别。

## R236-01 的独立文档补正

R236-01 首见上海 19:14:01.574，独审原生返回 386；首退 R236-01-first-review.json 短12 5f3beaee95c2，签于 19:15:22.448。I236.L70–85 为具名裁定，L713 为限定 ID 签行，L715 单列 D00。D236.L459 的 /new_technical_gap/related_prior_scope/implementation_rule 是字符串 C306.L450，原行 786/1/0/0 · a4e8e78ae077。D236.L27 的 /source_ranges 有 6416 键，原行 1150501/1/0/0 · d2a08582889b。逐键取 /source_ranges/C306.L450 缺席。D236.L26 已登记 C306 的提交、Blob、全文摘要。FIRST236.L37 是首笔的同一字符串，40/1/0/0 · 628d2de5aa21。D236.L462 的原指针指向 FIRST236.L23–49 的 /related_prior_scope，七键对象值摘要 39dc01ceb412。

D237 新增补正记录，写入 R236-01 限定 ID、首退签者/实例/时点和实物、冻结 D 的版本、原键及类型、缺键查询和 6416 的实际基数。再从固定 C306 和 FIRST236 分别读下表四个位置，区分唯一授权、宽窗、比较实施规则与实施边界。D237 本件的 source_versions 登记 C306 的实际固定版、Blob、整件度量及逻辑路径。source_ranges 逐一登记各实际使用的精确键，尤其是独立 C306.L450。补正行直接消费本件这一精确键。FIRST236 的已存单行原键、值、用途和作者签时另作交叉证据。

| C306 原窗 | 含尾 B/LF/CR/TAB · SHA | 作用 | 实发 D236 单独键 | FIRST236 物理登记与含尾 SHA |
| --- | --- | --- | --- | --- |
| L448 | 364/1/0/0 · 904f9052db32 | 唯一精确授权 | 有 | L6399–6413 · 2403753f6d9a |
| L448–452 | 1404/5/0/0 · e0179d824865 | 授权和说明宽窗 | 有 | L6414–6428 · a27e9f709bda |
| L450 | 783/1/0/0 · 5ecb84b8cccf | 原门比较、签署、冻结条件 | 缺 | L6429–6443 · c73755a7d0f6 |
| L452 | 255/1/0/0 · d8b7896a402c | 实施边界 | 有 | L6444–6458 · 260daa5538fa |

D237 签署后 T237、E237、M237 按各自引用使用 D237 新补正之实际键、冻结签行与 C306 本件所需单行。各自有用的原名字段和直接引用也各查本件索引。G03 从新成品实际解析这些消费者，验证精确键能取值、首笔同型内容和含尾字节相合，冻结 D236 的旧缺键仍可重现。后继具名独审据此先逐项签 R236-01，另查 D00-236 名下完整清单并单签 D00-236。若证据不足，给真实退回原件、地点与缺项。作者无签闭权。补正不改变 U236-01 的技术待证判据。

## 逐限定 ID、原技术门与历史原图的重开索引

D236 固定于表列执行提交和路径，其 L26 为别名至初发路径、固定提交和 Blob，L27 按物理原窗列行尾摘要。使用有类型对象时，从本件用到的命名键直接追至初发，函数式取值保留原键序、列表序、标量类型和缺键。长度与真假分别比较。历史原文都可按下表直接定位，不在每一代结果里再嵌套上一代整个出典表。

| 固定原件和物理窗 | B/LF/CR/TAB · 原窗 SHA | 可重开的记录 |
| --- | --- | --- |
| I236.L499–713 | 27028/215/0/0 · a504ad8b511c | 215 个不同限定 ID，按六列原序。文件+行+整行 SHA 定位，第一列为唯一检索键 |
| I236.L712–713 | 366/2/0/0 · f14f86955635 | 新增 U236-01 和 R236-01，各自首笔与文档/技术类别 |
| I236.L715–715 | 158/1/0/0 · 65d530467810 | D00-236 单签与审前、审后四数 |
| I236.L764–764 | 168/1/0/0 · fb54b3b359fb | 本次独审具名末签 |
| D236.L41–254 | 126318/214/0/0 · 603b2eb4a371 | /historical_signed_rows/{限定ID}，213 条前序六列与 I235/AD235 原行 |
| D236.L255–340 | 306201/86/0/0 · c086e338134b | /technical_gates/{限定ID}，85 个初发根、类型、原比较键与每个字段坐标 |
| D236.L341–403 | 97149/63/0/0 · 6162b7c2c775 | /original_source_signatures/{别名}，62 份原签字段、明确末签和原物 |
| D236.L404–424 | 7108/21/0/0 · b679af894256 | /historical_ledger/{216..235}，分别记录作者冻结、具名审后、原签窗与末签 |
| D236.L425–427 | 212599/3/0/0 · 528c6cd74e39 | /retained_historical_graphs/A 与 /B，223–235 的原图及 224 的独立补丁 |
| D236.L428–440 | 72811/13/0/0 · 963be3e52f38 | /retained_closed/ 原修正、原闭签、各首笔的精确/导航窗及其原定位 |
| D236.L441–461 | 33974/21/0/0 · df6bdd331424 | /new_technical_gap，U236-01 的 20 个原字段、首证与用处 |
| D236.L462–464 | 37652/3/0/0 · 3e9ef12d1f5b | 首笔、两图原三案和 D236 本人末签 |
| I236.L266–283 | 1847/18/0/0 · a3d44f62d813 | 先前单独签闭、首末行映射和真实初发图 |
| I236.L284–300 | 1988/17/0/0 · 8bd95f4f29d3 | 223–235 两图与补丁，逐案、逐边及合计回到初发 |
| I236.L301–325 | 1874/25/0/0 · b2aa0e0d3830 | 历次冻结/具名审后、真实签字，217 与 218 首次 G00 顺序 |
| I236.L328–391 | 5167/64/0/0 · 2b461f5770bd | 初发别名与原签字段 |
| I236.L393–479 | 7608/87/0/0 · cc3bf88ce242 | 原门根坐标、原键、字段数、根值和判据数 |
| I236.L481–493 | 1777/13/0/0 · 6897e7e4cb58 | U236-01、作者首时及相邻七门 |
| I236.L126–186 | 6180/61/0/0 · 88a92bdb298d | 236 两图的边、原三案各格签词、原消费 |

D237 按 I236.L499–713 的原行读取 215 条。每条保存六个原列及当时签字身份、原行、原行摘要与同轮实发外层行，另记本次状态。旧 213 项是 D236.L42–254 的前次签词投影，当前具名裁定在 I236。I236.L712 的 U236-01 源于作者 FIRST236，L713 的 R236-01 源于独审 R0，分别增加。历史冻结和审后时点分记。R234-01 原闭词 I235.L101/AD235.L184，D00-234 另闭于 I235.L103/AD235.L186，D00-235 的空数组与独审确认为 I235.L28、L683/AD235.L766。D00-236 是当前一项开放清单。R231-01、R232-01、R232-02、D00-232、R233-01、D00-233 沿用各自原签。R232-01 的四组 DOT 属性为 27、27、16、30。R233-01 的 1518 处关联含后补 34 处、28 个不同物理窗，直接索引见 D236.L436、L439 和 I236.L280。

下表每行一个实际初发物。目录列接在 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/ 后，文件名均为 deferred-findings.yaml。根列由限定号、原物根窗、字段数与有类型根值短12组成。同批多门分别列。完整限定 ID、原键、原行各字段和比较键由 D236.L256–340 相应限定号取得。第 236 批由 D236.L441–461 直接取得。表中每一根、每一字段都可直达初发文件。

| 初发 | 结果目录末级 | 提交 / Blob / 全文 SHA | 实际门根 |
| --- | --- | --- | --- |
| OD174 | kernel-packed-bcd-174 | b1399c949365 / c81b9a45724b / 398b6196d06c | U174-01 L51–67 10键 8f7f3b7c4389；U174-02 L68–82 10键 dd82110248ee |
| OD175 | kernel-rtc-calendar-fields-175 | 3221fd6694e9 / a66a6c581707 / 5ecce74e398f | U175-01 L527–546 11键 f61fb0ce4690；U175-02 L547–562 10键 47066cde47cb |
| OD176 | kernel-wide-product-scaling-176 | bebc77514916 / 77c1375c5c4a / 28dcd06f772c | U176-01 L474–493 10键 54a253f60c28；U176-02 L494–508 10键 8df9cbf6797d |
| OD177 | kernel-integer-rounding-177 | b96fa017a84c / 49c4f06742a6 / f79eb0bea32a | U177-01 L841–875 11键 8ca506a36211；U177-02 L876–898 11键 9171b2985fd6 |
| OD178 | kernel-bit-rotation-sign-extension-178 | 44222d7c168a / c55110b0bba0 / e3422e41eb11 | U178-01 L472–506 12键 2bd643613bef；U178-02 L507–540 12键 116441e01f78；U178-03 L541–569 12键 e72d0750ef4d；U178-04 L570–602 12键 bfa745a2b46e |
| OD179 | kernel-uuid-guid-field-layout-179 | 6ffe327fdab7 / 0366cee79d7c / 1aa7483a310e | U179-01 L733–773 11键 4a7a30f5305e；U179-02 L774–814 11键 39b9bd87383a |
| OD180 | kernel-elf-info-fields-180 | 341c0ed276d6 / 441fb44a45b7 / f493b3e6e9e5 | U180-01 L507–545 11键 995ce3ec923b；U180-02 L546–568 11键 e924ed2b54f8 |
| OD181 | kernel-device-number-fields-181 | f604678d9ef1 / 3dc3a8a1770b / aa103613d1de | U181-01 L799–853 12键 9c8e65a25001；U181-02 L854–904 11键 c7e1dbd6eae1 |
| OD182 | kernel-pci-class-dispatch-182 | 792c5000c8c5 / e4507e5d6c53 / cc9d65f15dd7 | U182-01 L777–793 11键 f9f47b6a7550；U182-02 L794–809 11键 3d3788020dbc |
| OD183 | kernel-keyboard-scancode-consumption-183 | e6afac9fce0a / e9a32ec83af6 / f90cf6343285 | U183-01 L736–754 11键 0afb35d5afb4；U183-02 L755–770 11键 ca4b72d80ce2 |
| OD184 | kernel-tty-positioned-output-184 | 2c5f2b3a0c4c / 54639bb4ce70 / ecb6348da76a | U184-01 L1088–1098 11键 8606b5863a0a；U184-02 L1099–1109 11键 722b5a6623c7；U184-03 L1110–1120 11键 f149f8e51306 |
| OD185 | kernel-errno-name-lookup-185 | 3e453ef865ee / b0868cf01fcd / ac18921c7d91 | U185-01 L1869–1892 11键 bb24931b2e8d；U185-02 L1893–1908 11键 1d3bf9bb6518 |
| OD186 | kernel-bitmap-complement-186 | a920ec4d1014 / 56094b21993c / f10fc78cfaee | U186-01 L3733–3748 11键 59eb2c2532dc；U186-02 L3749–3764 11键 e186bf0abdf6；U186-03 L3765–3781 11键 4616ba43d896 |
| OD187 | kernel-fat-alias-checksum-187 | c7ec472fb901 / 9e1ff679245e / ccc0bdf06a36 | U187-01 L908–923 11键 b663144fe8c9；U187-02 L924–939 11键 35096968716b |
| OD188 | kernel-ata-identify-capacity-188 | 40460128d004 / a7234c53395b / 40c213b784e2 | U188-01 L930–940 11键 38f414ec9979；U188-02 L941–951 11键 d2ef394cb780 |
| OD189 | kernel-ata-disk-naming-189 | e8a607809191 / cbf9e9cb4833 / 9a332a0f31e3 | U189-01 L2126–2160 11键 637a16f5c419；U189-02 L2161–2189 11键 5f438cc55ea1 |
| OD190 | kernel-ata-sector-geometry-190 | 06c13a4e7176 / d96df92b3c61 / 4c0e6b702b99 | U190-01 L913–928 11键 b8d34f9f2787；U190-02 L929–943 11键 140f472a0385 |
| OD191 | kernel-ata-multiple-count-191 | bca848e9ff22 / d4d815625f1d / e15fc8599a69 | U191-01 L1920–1936 11键 bb9c87e3c93e；U191-02 L1937–1951 11键 5e438a401f48 |
| OD192 | kernel-ata-taskfile-address-192 | 5d728b2a17cd / 58841c9fb573 / b01ced01cebc | U192-01 L3353–3399 11键 27fa5756e9f5；U192-02 L3400–3434 11键 a6d53dc8e1b7 |
| OD193 | kernel-ata-flush-capability-193 | 6d5a42f56122 / f88a0a4333ba / 63c4238d7a8d | U193-01 L266 11键 7706402024c7 |
| OD194 | kernel-ata-protocol-classification-194 | 1c334a46913b / f7244bcd63b3 / e1bf4828b866 | U194-01 L315 11键 490b3f3690c5 |
| OD195 | kernel-ata-diagnostic-capabilities-195 | 5609a30d6b6b / cf9118a9a75f / 920039973601 | U195-01 L233 11键 a0cc8aa31ed4 |
| OD196 | kernel-ata-sata-feature-validity-196 | c1f4a50dcee0 / 6a73a3eb70f8 / b2bebf2b1a83 | U196-01 L175 11键 aedf8ebdd52e |
| OD197 | kernel-ata-sct-capabilities-197 | cc6afad68774 / 76c29ce79ada / 0a54c8e9ff91 | U197-01 L252 12键 e8ee4ff11fdf |
| OD198 | kernel-ata-status-returns-198 | b726e21576be / 2e987252e037 / fea5f53d413e | U198-01 L418 14键 2513944c48ee |
| OD199 | kernel-ata-cache-settings-199 | e0e958f2f59d / 7ec8b1f35322 / 638b82133d74 | U199-01 L170 13键 343279a3e580 |
| OD200 | kernel-byte-case-mapping-200 | 1e3cea1b4afd / beebd5fe6c80 / 6668aecdfb02 | U200-01 L166 9键 8b256f7bd3bd |
| OD201 | kernel-count-page-orders-201 | 98129d5da5ed / 3275c3664b30 / 54578677248f | U201-01 L174 10键 14e2fa89b303 |
| OD202 | kernel-cpu-identity-fields-202 | 477102a8ac40 / 92c677039d6b / 2c80d3477f0d | U202-01 L148 9键 29f61b4e34aa |
| OD203 | kernel-cpu-cache-geometry-203 | a057d8d960e4 / c5be26050255 / 24636fd04f4a | U203-01 L152 11键 0bbd90029865 |
| OD204 | kernel-cpu-capability-words-204 | 37f4f7283f87 / 0c80e8b70623 / 0ac02c128bf1 | U204-01 L158 12键 1a4c5948d3ad |
| OD205 | kernel-dentry-type-state-205 | 8a36a195b4bd / 5c86e7df9055 / 617f39ab4f3c | U205-01 L167 12键 61720fa0d28d |
| OD206 | kernel-fs-type-registry-206 | f0a53e9be8cc / 82d096df3a93 / 18777c307309 | U206-01 L683 12键 c32441ab899a |
| OD207 | kernel-superblock-statfs-207 | b95a7b943914 / 52d13a9cc2a1 / 1e38ed4e0226 | U207-01 L1209–1328 10键 6845e27c2a60 |
| OD208 | kernel-tmpfs-inode-creation-208 | 00c3e397cfe8 / b57b7087955b / dda1739f0f24 | U208-01 L5841 10键 d33f818b71f6 |
| OD209 | kernel-dcache-directory-cursor-209 | c1aa06f3db5c / 688599f4a9fc / 8272de7c57d6 | U209-01 L1210 9键 f1b39a7eff9f |
| OD210 | kernel-mount-tree-pathwalk-210 | 70ec23a6e021 / e92eca9bbbae / 88d0507a6ab3 | U210-01 L187 10键 004ea9dcd936 |
| OD211 | kernel-devtmpfs-mount-context-211 | 65bdd0f9361d / d9c39d4bd39f / 7614e8786fd1 | U211-01 L201 10键 8c43b93fa768 |
| OD212 | kernel-block-device-inode-lookup-212 | 3c125777367a / 929aa725b8da / 94b0e5417ead | U212-01 L505 11键 fa51fb59e969 |
| OD213 | kernel-cdev-range-map-213 | ec37b2660cd3 / 9353dd80a875 / f3fd0791c6dc | U213-01 L1976 10键 db310495dc9a |
| OD214 | kernel-hlist-membership-214 | ab5082b86f47 / 44c196272970 / 11a17f1313d4 | U214-01 L3200 10键 79308c4196e0 |
| D215 | kernel-block-capacity-views-215 | db74f81d30f9 / a7db623e07f0 / 57a495c5ff25 | U215-01 L4917 10键 b66822d9a2f5 |
| D216 | kernel-list-range-dequeue-216 | d4b4805b5cd6 / cbb2c3667c7d / 72272935a77f | U216-01 L3735 11键 7b4d3df48b24 |
| D217 | kernel-pci-header-fields-217 | aac6ed240413 / 522770f17858 / c3314f23ade2 | U217-01 L117 14键 60fb208fa4f6 |
| D218 | kernel-fat-mode-attrs-218 | de0a3519c60a / 34dcb3a025d1 / 97c844b52a87 | U218-01 L461 15键 a4b5f1e9db81 |
| D219 | kernel-uid-gid-projections-219 | 10f03c00a907 / 299336a5d1dc / 5a34a8435425 | U219-01 L469 15键 867cf2a232e8 |
| D220 | kernel-nice-priority-scales-220 | b66fb134d84a / 43586e51f037 / 94222f59b7f4 | U220-01 L118 15键 a315c367aeaf |
| D221 | kernel-folio-extent-geometry-221 | 9810123f7254 / 1e92fd7efea2 / d35909090da6 | U221-01 L302 20键 6f925db0a783 |
| D222 | kernel-pci-function-coordinates-222 | bff88e261b48 / 6162a2c185ce / 0bf61f3694bb | U222-01 L367 20键 a6084042f26a |
| D223 | kernel-pending-signal-selection-223 | f87b6085b1a0 / 62bc7bbd29f8 / 2ccea048c790 | U223-01 L395 22键 05a2b4941f9f |
| D224 | kernel-fat-first-cluster-fields-224 | 1031eea0aeac / 03eb91bfa6d5 / 1610699ef7b1 | U224-01 L416 22键 73074900d600 |
| D225 | kernel-signal-mask-word-edits-225 | edd14796a535 / 44f958b07364 / b84050d1fb73 | U225-01 L40 22键 1084b4edd2c7 |
| D226 | kernel-workqueue-idle-threshold-226 | 24f58445072b / bd9fe22ce6c9 / 49286b5fe879 | U226-01 L43 22键 211c5fea6056 |
| D227 | kernel-e820-map-labels-227 | 4e2486c25b41 / aea4ec745128 / c9e509f884dc | U227-01 L41 20键 9251654122be |
| D228 | kernel-clocksource-conversion-span-228 | 653a77340578 / 3dd9c3427c38 / f63fa756cd49 | U228-01 L43 20键 03c696df0804 |
| D229 | kernel-ktime-order-predicates-229 | bbab61ed8fc5 / fd3b4d568a2e / 5da6ab1ea563 | U229-01 L44 20键 b09ec91bb14f |
| D230 | kernel-fat-entry-cursor-230 | a17d072bca0f / 459cf9b5ac2b / 46d728d0b888 | U230-01 L43 20键 0055965cf4e1 |
| D231 | kernel-vfs-inode-superblock-flags-231 | 93e971b89b89 / 9fb8afaa2820 / 8d2acea289e4 | U231-01 L44 20键 2e93a17c455e |
| D232 | kernel-pci-root-ops-routing-232 | 96d61c257a5b / 850cb82bdc8b / 239a9e9833bb | U232-01 L39 20键 b5d39ecf57b4 |
| D233 | kernel-ata-queue-depth-tags-233 | 1887885a9b4a / 907ed5d9a69c / 1cfc0387a14b | U233-01 L460–480 20键 940ec51ef5c9 |
| D234 | kernel-pcie-extended-capability-headers-234 | 18df5fdb3297 / b7e19df11492 / e8a6b775ae1d | U234-01 L455–475 20键 ec1c9aa3eefe |
| D235 | kernel-pcie-link-speed-width-235 | 86f1323a969d / 6b8123553def / 3de898fd7ce3 | U235-01 L465–485 20键 5d4196bf0a55 |
| D236 | kernel-pci-bar-slot-layout-236 | 360b02f915bb / 4ec1186c6baf / 639257b28dd8 | U236-01 L441–461 20键 14b06fb8400e |

63 份初发物包含 86 门、1108 个有序根字段，字符串 725、字典 67、布尔 198、数组 92、整数 26。初发字段类型及语义照原式保留。最早 55 份的 448 个历史签字段与 D229 的另两项各归原物；D229 至 D236 分别具有十个明确头字段和七键尾签。先前 85 门在 D236.L256–340 的 comparison_criteria 共有 284 个原判据。U236-01 加 scope、authorization_needed、evidence_needed、reopen_when、related_prior_scope 五键。未来实录须以这 86 门的 289 个判据逐项比较。新门不由累计数推出。

U236-01 固定根 /new_technical_gap 值短12 14b06fb8400e，物理窗 df6bdd331424。作者于上海 18:45:51.761595 首签 FIRST236（全文 29d5bcfe6825，Blob 5b91821db318，11744 行），在 A、B 成稿后及 D 前。其 20 个字段与实发根同型同序。保留另授指定构建、同一 PCI 功能同次配置头布局、槽号、原字和搭档或 ROM 及直接消费者原证；blocks_bounded_source_model=false、blocks_real_execution_inference=true、author_closed=false。R236-01 文档补正后仍依该门原证判断。

A236.L38–52 为 14 边定义，L53–248 为各案格的分组和原行。B236.L40–235 按箭头和 case_Vnn 命名属性重开。I236 的 V03/V05/V09 各有 14 行对照。首笔、D、T、E、M 合计 420 次消费，按固定文件与本件内命名原格解析。历史两图以 D236.L426–427 的初发指针，原 14 组含 224 对 223 独立修正，合计 2964 个原格；另加 236 两图 364 格。若需数量，按组和图分别汇总，224 修正覆盖后的 223 视图另列。只重开本件实际消费的原物，勿把原图的 0 次漏作缺格。历史冻结范围、原签名与原始用量均不推定为本题取证。

## 本批技术证据门

把本合同的桥后闭区间归属到实际设备，须由 Owner 另授指定构建、同一桥功能及一次同源观察，取得该次头型和窗口种类、成对低段寄存器及适用高段的偏移、存在性与原字，并取同一窗口的直接消费者对两端、跨度或地址归属所用类型、值及用途的原证。

上段是本包唯一实质授权句。一物理行单独寻址。D237 及若实际产生的 FIRST237 各自登记其精确单行，以及本件确有用途的说明宽窗、具体实施原行；每个直接使用的命名行都在本件注册。先复开 86 门的原授权和 289 个实际判据，重点查 U182-01/02 构建和类分派、U217-01 基本头字段、U222-01 功能坐标、U232-01 根回调、U234-01 扩展头、U235-01 链路字段及 U236-01 BAR 槽/搭档/ROM 的直接消费者。逐项解释已有门可否覆盖“同一桥的两低段、对应两高段和同一区间消费”；相同缺证沿用原限定 ID。

该段为实施边界。未来实派作者在本人首次 G00 后签定 A、B。若确有单独新证据门，由该作者在当时首见处签新的首笔，记本人实例、配置、首时、精确授权、原比较键、同次取证、重开及阻断、两方向的真实三案与格子。D237 随后锁定首笔整件身份与准确指针，再核所有原字段与两图。新门 0 或 1 时，作者冻结分别为 128/1/86/215 或 128/1/87/216，R236-01 及 D00-236 仍待独审。后继具名审后另计。此项不授权运行代码、取得现场数据或代签既有技术门。

## 六件和 G00–G04

目标目录为 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bridge-address-windows-237/。在 X17 实际发令和作者本人首次 G00 后另办。

| 文件 | 签署和独立验收责任 |
| --- | --- |
| facts-and-boundaries.yaml | A。含 15 案、五模式、13 条依赖与 195 格。每格给端点、方向、候选及真实有序输入、值类型、条件/缺席、次数。先签实际原物。 |
| kernel-pci-bridge-address-windows-paths.dot | B。按块号路径独立得值。每个箭头有稳定边号，每案一个可解析的命名属性；显式记录多源坐标、真实方向及端点。直接按冻结文本解析，不渲染。 |
| deferred-findings.yaml | D。215 条既有具名签词、86 门直达索引、63 件初发来源、R236-01 本件单行补正、D00-236、冻结/审后分计。显式索引具有语义的原文件、原键、真正物理范围，含跨行导航及每个直接单行用途。 |
| kernel-pci-bridge-address-windows.md | T。从已签两图、D 和其真正使用的原物回读 15 个结局、13 边、3 个样本的实格/箭头与端点，说明逆序与域外、0 与缺席、满域 2^64 字节、补正和待证。 |
| evidence.md | E。16 个实际定义内引文；头部先给两图签定原字节、原取数窗和两方三案来源，另列实际消费的 D237 补正及 D 件、首笔和既有资料的原位。 |
| MANIFEST.md | M。最后签署。重开各件终签，列五件版本、实际字节、本人身份和签时，原三案各图各格、G00、P1–P13 实况、每件 P6、D00、冻结与保留原门。 |

每件独立登记本件消费的逻辑文件、固定版本/Blob/整件 SHA、本件原键、准确源窗及含尾计数和摘要、真正用途；导航与所引精确行分开登记。对 D237 补正和若有新首笔的每一个命名行，从本件最终字节做一次直接引用→本件 source_ranges 查找，不能仅按“落入已登记宽窗”判合格。结构化键/取值范围和直接字符串原行分两次扫描。同一物理窗多个用处合并并保留每个角色。逐项核原字段的值、类型、顺序、是否存在，给当时签字；旧原物用直接固定指针，不逐代拷贝全树。两图仅依已知源码及案表，不预引未来首笔或 D。先签 A/B，实有新门再签首笔，D 后 T/E，M 最后。后签者应能从各自文件独立复开所消费的两图三案各 39 格。产物上限为指定六个常规文件；超长历史资料保持原件索引和逐项核验，同一份成品内复用原窗。

1. X17 在 236 裁定、检查点和 307 的实际 G04 后核 Owner 最新后决、两处断点、在途及锁，再另行实派。实际作者先建阅读进度、亲读并逐段确认 28 项以及同轮 C307、AD236（含 I236 全文）和 K236。压缩先只读核本人进度、最后完整返回、当前断点和最新后决，独立返回后续办。217 原首取时序见 AD217.L189，218 起按 AD218.L214。
2. 作者本人首次 G00 独立核当前四 ref、固定 commit、唯一执行父及旧树、前作者停写、空目标目录。原两 PR 的正文、issue 评论、行评、reviews 无 since 分页到空，旧评论四字段及既有标记和唯一原回执逐一核。G01 核分支和启动原句、来源、成品索引及题表。首次 G00 与其后回读取真实原笔。
3. G02 逐件签名并冻结。六件均标本人的规范身份、真实 UUID、可见型号及推理档、UNATTESTED、独立上海签时、范围、来源、证据级别与开放问题。G03 从磁盘解析六件，原格与 DOT 属性、各摘要各自重算，按案、按边、三案和全量分别核；P1 查公开私径、凭据形态、连续四十位十六进制。P6 复开每条实引、原链接、定义内 1–5 行与数量。P7 记录待证，P8 冻结旧版。完整本地 P9、项目程序、编译、预处理、链接、Graphviz、VM、真实 I/O 均 NOT_RUN。
4. P9 选核 1/2/3/4/5/7/8/9/11/13，分别按规范对身份、源、逐字引文、原分支与命令文本、真实符号、模型和原生用量核实。其余 6/10/12 分别记外部技术断言数、源码差分和新常规文件数。P13 取发稿前本人原生计数并注明可见边界。P4 如有否定式源码结论先以真实选项文本、分支原句和有名定义限定范围。
5. 仅 X17 在原 exec 用真实 expected-head、force=false、唯一父，一次快进净六新增；活动/固定 Contents 与 API Blob 回读，旧树 2746 项逐一核，PR17 写前查重。暂态按 63 先查原效果、Retry-After 或 10/20/40 秒间隔，到位只补缺。回读原两 PR 至空页、旧评论四字段与唯一作者回执。正式作者再独立取本人 G04、核候选和实发，另签停写，X17 此后另行派独审。独审逐项签技术、正式、R236-01 和 D00-236，主线采纳后才可能记下一批。

## 分支自检、启动原句和本人实读

固定 time 与直接 master 对历史 master 的两个金丝雀分别取整行，核新版新行、旧版旧行、旧版在新版、新版在旧版的数目。直接 master 两处恰与 time 同 Blob。完整对象连同对应 ref 才确定分支身份。

| 原文件 | 现行 / 历史 | Blob 对 | 现行 / 历史行 SHA | 四格 | 实际行（JSON 转义） |
| --- | --- | --- | --- | --- | --- |
| [mykernel/scripts/options_flags.cmake L41](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L41) | a039d9803ade / e8e60cd19540 | 6019436417ad / 69f129d529fe | cbbe2a0a6613 / c507a180ec1d | 1/1/0/0 | "\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\" / "\t-m64 -mcmodel=large -fPIE \\" |
| [mykernel/scripts/options_flags.cmake L41](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/scripts/options_flags.cmake#L41) | 265f8a5a04cd / e8e60cd19540 | 6019436417ad / 69f129d529fe | cbbe2a0a6613 / c507a180ec1d | 1/1/0/0 | "\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\" / "\t-m64 -mcmodel=large -fPIE \\" |
| [mykernel/debug/panic.c L79](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/debug/panic.c#L79) | a039d9803ade / e8e60cd19540 | 2e9d5b195559 / a66882bf491d | fbc05cdd7f27 / 274d8814828a | 1/1/0/0 | "\tthis_cpu = smp_processor_id();" / "\tthis_cpu = raw_smp_processor_id();" |
| [mykernel/debug/panic.c L79](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/debug/panic.c#L79) | 265f8a5a04cd / e8e60cd19540 | 2e9d5b195559 / a66882bf491d | fbc05cdd7f27 / 274d8814828a | 1/1/0/0 | "\tthis_cpu = smp_processor_id();" / "\tthis_cpu = raw_smp_processor_id();" |

以下原引按已读实物逐字保留，含尾摘要另计。公约取 direct master，P2 和 63 号取同轮已发 lead 版。

> 2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。

CONV 196/1/0/0 · 35a326e1d050。[agent-workspace/conventions.md L6](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/agent-workspace/conventions.md#L6)

> ## P2 · 引文锚定（每条 [VERIFIED] 的最低要求）

PROTO 61/1/0/0 · face5cd8d85d。[agent-workspace/tasks/00-gpt-task-protocol-v2.md L22](https://github.com/08822407d/MyOS2/blob/1f153e2b6b2f/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L22)

> “GitHub暂态异常不因一次失败直接停工；先核远端是否已写成，再按63号间隔重试，通常首次加三次。保持expected-head/force=false；未知并行写入不覆盖。记录实际重试和回读结果，不能把工具缺失推断成没有仓库权限。”

RETRY 289/1/0/0 · 5b7332ae86e9。[agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md L74](https://github.com/08822407d/MyOS2/blob/1f153e2b6b2f/agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md#L74)

| 项 | 规范逻辑路径 · 固定版 | 实读 | 全文 / 原窗 SHA | 本人完整原生返回 |
| --- | --- | --- | --- | --- |
| 1 | agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md · 1f153e2b6b2f | L1–610 | 199d80aca4e3 / 199d80aca4e3 | 39/44/49 |
| 2 | agent-workspace/README.md · 1f153e2b6b2f | L1–52 | 3eacc59b473a / 3eacc59b473a | 49/54 |
| 3 | agent-workspace/conventions.md · 1f153e2b6b2f | L1–63 | 78cf52c177ed / 78cf52c177ed | 54 |
| 4 | agent-workspace/tasks/00-gpt-task-protocol-v2.md · 1f153e2b6b2f | L1–117 | 3a38f239f4a8 / 3a38f239f4a8 | 54 |
| 5 | agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md · 1f153e2b6b2f | L1–108 | 87611ad53e68 / 87611ad53e68 | 54 |
| 6 | agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md · 1f153e2b6b2f | L1–41 | 9fbdaf9a174b / 9fbdaf9a174b | 54/59 |
| 7 | agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md · 1f153e2b6b2f | L1–45 | 3c4665950f27 / 3c4665950f27 | 59 |
| 8 | agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md · 1f153e2b6b2f | L1–79 | a60f26834a71 / a60f26834a71 | 59 |
| 9 | agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md · 1f153e2b6b2f | L1–68 | 4170527390d2 / 4170527390d2 | 59 |
| 10 | agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md · 1f153e2b6b2f | L1–58 | e2f8e1ad062d / e2f8e1ad062d | 59 |
| 11 | agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md · 1f153e2b6b2f | L1–65 | 256e51a561a5 / 256e51a561a5 | 59 |
| 12 | agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md · 1f153e2b6b2f | L1–68 | 94610f2cbccc / 94610f2cbccc | 59/64 |
| 13 | agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md · 1f153e2b6b2f | L1–140 | b48ecd092860 / b48ecd092860 | 64 |
| 14 | agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md · 1f153e2b6b2f | L1–59 | 078c013e797e / 078c013e797e | 64 |
| 15 | agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md · 1f153e2b6b2f | L1–67 | 15df133f06ce / 15df133f06ce | 64/69 |
| 16 | agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md · 1f153e2b6b2f | L1–122 | 5663f6a293fe / 5663f6a293fe | 69 |
| 17 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/06-independent-design/49-common-guidance-1.1-r10.359-release.md · 016ab9422da4 | L1–17 | 747381e11a89 / 747381e11a89 | 69 |
| 18 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/04-pack.md · 590e4eb16508 | L1–35 | d93ef66c34dc / d93ef66c34dc | 69/74 |
| 19 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/05-distribution.md · 590e4eb16508 | L1–33 | 2895ff5b585b / 2895ff5b585b | 74 |
| 20 | current/behavior-guidance-entry.md · b234c6c91a2e | L1–49 | b6f90a7ded46 / b6f90a7ded46 | 74 |
| 21 | agent-guidance/model-registry.md · b234c6c91a2e | L1–94 | d028276fd654 / d028276fd654 | 74/79 |
| 22 | README.md · 273f02080353 | L1–44 | 6470d9888f7e / 6470d9888f7e | 79 |
| 23 | commands/receive-mnemosyne-handoff.md · 273f02080353 | L1–86 | 27c9c8ae49f3 / 27c9c8ae49f3 | 79 |
| 24 | current/human-approved-spec.md · 273f02080353 | L186–205 | 6565dda20b88 / 2bdde7d5727a | 79 |
| 25 | notes/registries/project-research-display-name-registry-v0.1.md · 273f02080353 | L445–595 | 44623fc0b5cd / cac638b16b60 | 79/84 |
| 26 | 07-review-kit.tar.gz!README.md · 590e4eb16508 | L1–19 | 2022395d8ee4 / 2022395d8ee4 | 84 |
| 27 | 07-review-kit.tar.gz!archive/agent-guidance/norm-candidates/README.md · 590e4eb16508 | L1–94 | 8a04c2610fe0 / 8a04c2610fe0 | 84 |
| 28 | 07-review-kit.tar.gz!FULL-RULES.md · 590e4eb16508 | L1–572 | c875594cc212 / c875594cc212 | 84/89/94/99 |

本席实读 28 项、13 段，末段本人原生序号 99，另次确认 104，读账短12 bcbc98338a13。16 项项目规范、工作令 L1–610、正式采用的 MA 1.1-r10.359 共用全文与接收配套、Mne 指定局部及同轮原件分别登记。

| 同轮原件 | 完整物理窗 | 含尾 SHA | 本席原生返回（UTC） |
| --- | --- | --- | --- |
| C306 | L1–290 | 8c81f4e9adf6 | 120 · 2026-12-26T11:22:26.364Z |
| C306 | L291–550 | b8e127fb19ab | 125 · 2026-12-26T11:22:32.346Z |
| AD235 | L1–375 | 6cfac9ab8856 | 132 · 2026-12-26T11:22:38.275Z |
| AD235 | L376–650 | 9f6acb24823c | 137 · 2026-12-26T11:22:42.427Z |
| AD235 | L651–834 | f91a688faf3b | 143 · 2026-12-26T11:22:48.181Z |
| K235 | L1–184 | ea89e41a3d29 | 143 · 2026-12-26T11:22:48.181Z |
| I236 | L1–320 | e4320f12394f | 151 · 2026-12-26T11:23:00.572Z |
| I236 | L321–558 | caa735dc7dad | 159 · 2026-12-26T11:23:10.581Z |
| I236 | L559–764 | 9cb59c7677ef | 178 · 2026-12-26T11:25:13.319Z |

P13 署名前本席原生 token_count 序号 332，UTC 2026-12-26T11:34:44.418Z，事件去尾短12 9d89228c5981。输入、其中缓存、输出、其中推理、总计依次为累计 5038594/4671689/31296/3942/5069890，最近一笔 161324/155162/5682/69/167006。此前已见单次最高输入 240988，事件窗口 258400。设计仅限阶段 2 固定文本和题给值。237 发令、派工、首次 G00 及实际业务须由相应席位另办。

合同设计签署　MYOS2-LEAD-002-CODEX-DESIGN-237　01a2b215-0a61-7da3-a7ee-b0b2eecc8ce7　gpt-6.2-astra / max　UNATTESTED　2026-12-26T19:34:51.262938+08:00（上海）。
