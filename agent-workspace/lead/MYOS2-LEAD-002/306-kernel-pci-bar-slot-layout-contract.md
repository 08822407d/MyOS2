---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-PCI-BAR-SLOT-LAYOUT-236
batch: 236
contract_number: 306
phase: 2
record_type: kernel_pci_bar_slot_layout_contract
evidence_class: 固定定义、假定已归属的普通整数、同轮原签与原始字节
status: final
produced_by: gpt-6.2-astra
designed_by: MYOS2-LEAD-002-CODEX-DESIGN-236
signed_by: MYOS2-LEAD-002-CODEX-DESIGN-236
designer_task_id: 01a2b0d9-1116-7cc0-8aa2-84b631a5adb6
client_model: gpt-6.2-astra
client_reasoning_effort: max
model_per_owner: gpt-6.2-astra / max
backend_attestation: UNATTESTED
subscription: existing_only
date: '2026-12-26T13:50:25.009173+08:00'
date_timezone: Asia/Shanghai
base_snapshot: refs/remotes/origin/time @ a039d9803ade
source_pin_short12: a039d9803ade
exec_parent_short12: 86f1323a969d
preceding_release: 5921852b2a59
adopted_review_sha256_short12: b31bf20164ce
sole_publisher: MYOS2-A-X17
coordinator_task_id: 01a291e4-a608-7b33-b178-45ff34624829
owner_order_turn: 01a2afdb-b5a9-7420-8285-46916593c667
stop_marker: FIVE_BATCH_HOLD
activation: FRESH_DIRECT_OWNER_ORDER_IN_X17_AND_SEPARATE_ASSIGNMENT
first_item: NOT_STARTED
execution_status: HOLD_UNTIL_OWNER_RESUMES
author_assignment: UNASSIGNED
independent_review_assignment: UNASSIGNED
first_G00: NOT_TAKEN
result_directory_state: NOT_CREATED
business_writers: []
design_P6: 0/0/0
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
inputs_read:
- mykernel/include/uapi/asm-generic/pci_regs.h
- mykernel/include/linux/device/pci.h
- mykernel/arch/x86_64/myos/MineOS_PCI.c
- mykernel/arch/x86_64/myos/MineOS_PCI.h
- mykernel/include/linux/kernel/asm-generic/int-ll64.h
- mykernel/include/uapi/asm-generic/int-ll64.h
- agent-workspace/lead/MYOS2-LEAD-002/305-kernel-pcie-link-speed-width-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-EXTENDED-CAPABILITY-HEADERS-234-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-26-pcie-extended-capability-headers234-reviewed-pcie-link-speed-width235.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-speed-width-235/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-speed-width-235/kernel-pcie-link-speed-width.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-speed-width-235/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-speed-width-235/kernel-pcie-link-speed-width-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-speed-width-235/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-speed-width-235/evidence.md
- 第 235 批具名独审、采纳、作者首笔与停写、同次双方回读
- 表列 62 份实际初发文档、85 门对象、213 条具名签词及规范原文
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
- agent-workspace/conventions.md
- agent-workspace/tasks/00-gpt-task-protocol-v2.md
- agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md
source_versions: 固定提交、相对路径、Blob 及 SHA-256 短12 见各原件表。I235 发表后另绑定实际外层。
source_ranges: 物理行含两端及原行尾。键值按保序紧凑 UTF-8 JSON。
open_questions:
- 85 项技术待证各依原始授权、取证与再审条件。
- 将题给槽位、原字和直接用途关联到实际 PCI 功能，须另授来源并取得对应原证。
- 第 236 批等 Owner 在 X17 原处另令。
---

# 306　PCI 基址寄存器的槽位、地址和扩展 ROM

维护者看到一个配置头偏移和一个 32 位数时，首先要确认它在该布局中属于哪个字段。同样的 0x18 可以是普通设备的 BAR2，也可以是桥的总线号区。同样的末位 1 可以来自 I/O 起始字、64 位地址的高半，或 ROM 启用位。第 236 批拟把布局、槽位归属、位掩码和双字拼接合为一次普通静态功能分析，所有地址均为题给整数。

## 235 已采纳的原件和五批停点

Owner 在 X17 原生轮 01a2afdb-b5a9-7420-8285-46916593c667 直接决定“你继续推进下一个5批任务。” 原消息序号 3806，UTC 2026-12-26T00:59:01.477Z。截至本设计署名时，核至 X17 已落盘的最新原生记录，该消息之后的直接用户改令为 0。X16 原轮 01a277b3-3e3d-7212-8fe0-8889d75dea13 定每五批推进、每二十批交接、至 300 或提前全部完成。工作令第 30、31 条，阶段 2，仅现有订阅。唯一协调、采纳和发表人为 MYOS2-A-X17，01a291e4-a608-7b33-b178-45ff34624829，gpt-6.3-astra / ultra，UNATTESTED。

235 作者 MYOS2-LEAD-002-CODEX-EXEC-95，01a2b0aa-f251-7f13-942b-d99dc2c13315，gpt-6.2-sol / max。独审 MYOS2-LEAD-002-CODEX-REVIEW-235，01a2b0c5-60f3-7630-8219-5d6d95684ac8，gpt-6.2-astra / max。二者后台认证均为 UNATTESTED。主线已采纳技术 PASS_BOUNDED_SOURCE_MODEL，正式 PASS_PENDING_LOCAL。两图每图 132/87/45/95，V03、V04、V07 每图 36/28/8/34。作者和独审 P6 各 13/13/0。

235 执行提交 86f1323a969d 的唯一父 18df5fdb3297，旧树 2734 个非树项，新添六件 4544731 字节，现 2740 项。G00 正/负 775/2187。X17 于上海 13:11:50 回读，作者 13:13:06 独立回读，两笔均 776/2186。PR16 issue 评论、reviews、行评尾页序列分别为 72/0、1/0、0。PR17 的 G04 为 100/100/100/100/72/0、30/0、0。原作者 13:13:51.096132 停笔，回读件短12 464102c6ea6c。[第 235 批作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-8085241318)。

本次同轮三件为 agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-LINK-SPEED-WIDTH-235-review.md、agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-26-pcie-link-speed-width235-reviewed-pci-bar-slot-layout236.md、agent-workspace/lead/MYOS2-LEAD-002/306-kernel-pci-bar-slot-layout-contract.md。235 主线裁定、检查点及本合同发表并由 X17 实际 G04 前，本窗 4/5、本代 14/20、X17=14。回读成立后才计 5/5、15/20、X17=15。第 236 批停在作者前，FIVE_BATCH_HOLD。执行条件 HOLD_UNTIL_OWNER_RESUMES，作者及独审均 UNASSIGNED，首次 G00 为 NOT_TAKEN，首项未发起，结果目录 NOT_CREATED，实际业务写者为零。

此停点等 Owner 在 X17 原处另令。若仍有任务，240、260、280 各席收尾、落盘和回读后交接。至 300 或全部分析提前完成即止。历史 C12=9、C13=1、X14=22、X15=10、X16=20。

## 固定来源与去重

仓库为 08822407d/MyOS2。固定 time 为 a039d9803ade，直接 master 为 265f8a5a04cd，历史 master 为 e8e60cd19540。B/LF/CR/TAB 依次为字节、换行、回车、制表符数，SHA 为 SHA-256 短12，Git Blob 单列。
| 代号 | 固定版 / 逻辑路径 | Blob | B/LF/CR/TAB · SHA |
| --- | --- | --- | --- |
| REG | [a039d9803ade · mykernel/include/uapi/asm-generic/pci_regs.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h) | c94ea649681d | 61841/1136/0/2973 · 2b63a298f700 |
| DEV | [a039d9803ade · mykernel/include/linux/device/pci.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/device/pci.h) | ea7f708f9879 | 105777/2815/0/5672 · 775cc51862f7 |
| PC | [a039d9803ade · mykernel/arch/x86_64/myos/MineOS_PCI.c](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/MineOS_PCI.c) | 94adb94f7e6f | 8235/224/0/299 · db477a34d249 |
| PH | [a039d9803ade · mykernel/arch/x86_64/myos/MineOS_PCI.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/MineOS_PCI.h) | 2196214e9d7c | 1703/77/0/99 · 018d336147b5 |
| YT | [a039d9803ade · mykernel/include/linux/kernel/asm-generic/int-ll64.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/int-ll64.h) | 101d49bbd30f | 906/41/0/79 · e169e4f1c4f8 |
| UX | [a039d9803ade · mykernel/include/uapi/asm-generic/int-ll64.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/int-ll64.h) | 14802a5ae5f4 | 874/38/0/53 · 99eec9bd74a3 |
| C305 | [5921852b2a59 · agent-workspace/lead/MYOS2-LEAD-002/305-kernel-pcie-link-speed-width-contract.md](https://github.com/08822407d/MyOS2/blob/5921852b2a59/agent-workspace/lead/MYOS2-LEAD-002/305-kernel-pcie-link-speed-width-contract.md) | 3648d0d16427 | 66438/576/0/0 · 2ce5e441d3dc |
| AD234 | [5921852b2a59 · agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-EXTENDED-CAPABILITY-HEADERS-234-review.md](https://github.com/08822407d/MyOS2/blob/5921852b2a59/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-EXTENDED-CAPABILITY-HEADERS-234-review.md) | 0f10930d4173 | 90544/872/0/0 · 7936936712d2 |
| K234 | [5921852b2a59 · agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-26-pcie-extended-capability-headers234-reviewed-pcie-link-speed-width235.md](https://github.com/08822407d/MyOS2/blob/5921852b2a59/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-26-pcie-extended-capability-headers234-reviewed-pcie-link-speed-width235.md) | 2b39925207df | 12697/185/0/0 · c25a617ea3b8 |

I234 逐字嵌入 AD234.L86–872，从零计起始字节 4005，原件 86539/787/0/0 · 77d35209fa8d，Blob 34f802e3bbd3。I235 为已采纳的 235 独审整件 79953/751/0/0 · b31bf20164ce，Blob a0c5c2dec01d。I235.L751 的原签 SHA 为 a72b57bc9675。235 作者的 U235-first-record.json 整件 350443/12672/0/0 · 0b3e8b18bd91，Blob 12421fce82d6。AD235 和 K235 在 X17 同轮发表后以真实提交、Blob、I235 原字节和偏移再绑定。

| 实发代号 | 86f1323a969d 相对文件 | Blob | B/LF/CR/TAB · SHA | 原签行 · 行 SHA | 原签时（上海） |
| --- | --- | --- | --- | --- | --- |
| M235 | [MANIFEST.md](https://github.com/08822407d/MyOS2/blob/86f1323a969d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-speed-width-235/MANIFEST.md#L49) | a58f7499ead4 | 187295/72/0/0 · f10c19eae073 | L49 · b872a37b3e2c | 2026-12-26T13:04:27.831449+08:00 |
| T235 | [kernel-pcie-link-speed-width.md](https://github.com/08822407d/MyOS2/blob/86f1323a969d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-speed-width-235/kernel-pcie-link-speed-width.md#L33) | e235b8b4f25f | 103334/77/0/0 · 7f6dcece6541 | L33 · 49d1b8f7d300 | 2026-12-26T13:02:24.218509+08:00 |
| A235 | [facts-and-boundaries.yaml](https://github.com/08822407d/MyOS2/blob/86f1323a969d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-speed-width-235/facts-and-boundaries.yaml#L35) | b530f43a3701 | 219394/192/0/0 · 2dafe603bb29 | L35 · 8d372071fafc | 2026-12-26T12:53:04.666756+08:00 |
| B235 | [kernel-pcie-link-speed-width-paths.dot](https://github.com/08822407d/MyOS2/blob/86f1323a969d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-speed-width-235/kernel-pcie-link-speed-width-paths.dot#L35) | 43d6c8151f81 | 242778/181/0/0 · 418fbdeb23d6 | L35 · a7903c331875 | 2026-12-26T12:53:04.675525+08:00 |
| D235 | [deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/86f1323a969d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-speed-width-235/deferred-findings.yaml#L490) | 6b8123553def | 3608166/490/0/0 · 3de898fd7ce3 | L490 · 1402728775d4 | 2026-12-26T13:02:23.579354+08:00 |
| E235 | [evidence.md](https://github.com/08822407d/MyOS2/blob/86f1323a969d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-speed-width-235/evidence.md#L34) | ab83dbbe8904 | 183764/140/0/34 · c9b508c87dd6 | L34 · e236189a6f09 | 2026-12-26T13:04:27.527647+08:00 |

按整词逐项搜索下列十五个 P2 符号。固定三棵内核树范围为 mykernel，固定两棵主线树范围为本主线目录，两棵执行树范围为本工单结果目录。每格按“命中文件/行”计，含注释命中。该口径把同名函数在早批用到的其它行保留下来。

| 符号 | time / direct / 历史 master | 主线 5921852b2a59 / 32f69d0dab5a | 执行 86f1323a969d / 18df5fdb3297 |
| --- | --- | --- | --- |
| PCI_HEADER_TYPE_MASK | 1/1 · 1/1 · 1/1 | 0/0 · 0/0 | 0/0 · 0/0 |
| PCI_BASE_ADDRESS_SPACE | 1/1 · 1/1 · 1/1 | 0/0 · 0/0 | 0/0 · 0/0 |
| PCI_BASE_ADDRESS_MEM_TYPE_MASK | 1/1 · 1/1 · 1/1 | 0/0 · 0/0 | 0/0 · 0/0 |
| PCI_BASE_ADDRESS_MEM_TYPE_32 | 1/1 · 1/1 · 1/1 | 0/0 · 0/0 | 0/0 · 0/0 |
| PCI_BASE_ADDRESS_MEM_TYPE_1M | 1/1 · 1/1 · 1/1 | 0/0 · 0/0 | 0/0 · 0/0 |
| PCI_BASE_ADDRESS_MEM_TYPE_64 | 1/1 · 1/1 · 1/1 | 0/0 · 0/0 | 0/0 · 0/0 |
| PCI_BASE_ADDRESS_MEM_PREFETCH | 1/1 · 1/1 · 1/1 | 0/0 · 0/0 | 0/0 · 0/0 |
| PCI_BASE_ADDRESS_MEM_MASK | 1/1 · 1/1 · 1/1 | 0/0 · 0/0 | 0/0 · 0/0 |
| PCI_BASE_ADDRESS_IO_MASK | 1/1 · 1/1 · 1/1 | 0/0 · 0/0 | 0/0 · 0/0 |
| PCI_ROM_ADDRESS | 2/3 · 2/3 · 2/3 | 0/0 · 0/0 | 0/0 · 0/0 |
| PCI_ROM_ADDRESS_ENABLE | 2/2 · 2/2 · 2/2 | 0/0 · 0/0 | 0/0 · 0/0 |
| PCI_ROM_ADDRESS_MASK | 1/1 · 1/1 · 1/1 | 0/0 · 0/0 | 0/0 · 0/0 |
| PCI_ROM_ADDRESS1 | 2/2 · 2/2 · 2/2 | 0/0 · 0/0 | 0/0 · 0/0 |
| analysis_PCI_Config | 2/3 · 2/3 · 2/3 | 4/7 · 4/7 | 6/23 · 6/23 |
| PCI_base_configuration_space | 1/1 · 1/1 · 1/1 | 0/0 · 0/0 | 0/0 · 0/0 |

在 252 号合同 L308–309，analysis_PCI_Config 只消费厂商、设备及类别字段。292 号 L331 取该函数的 BDF 写入。这里的 Q14 取同函数另一处双字合成表达式。287、302、304、305 号合同分别覆盖基本头字段、根操作表、扩展能力头和链路速度宽度。下面的源窗与这些已分析用途分别定位。

| 相邻合同 | 原题 | 含尾原题行 |
| --- | --- | --- |
| 252 | [第 182 批合同　PCI 类别字段、名称表与驱动入口](https://github.com/08822407d/MyOS2/blob/5921852b2a59/agent-workspace/lead/MYOS2-LEAD-002/252-kernel-pci-class-dispatch-contract.md#L226) | L226 · 8c7d16eb6474 |
| 287 | [287 号合同　PCI 设备配置头字段与配置空间长度](https://github.com/08822407d/MyOS2/blob/5921852b2a59/agent-workspace/lead/MYOS2-LEAD-002/287-kernel-pci-header-fields-contract.md#L219) | L219 · a58a8f696a63 |
| 292 | [292 号合同 · 第 222 批 PCI 功能坐标、选择字与显示前缀](https://github.com/08822407d/MyOS2/blob/5921852b2a59/agent-workspace/lead/MYOS2-LEAD-002/292-kernel-pci-function-coordinates-contract.md#L176) | L176 · 6ccc57867a4c |
| 302 | [302　PCI 根总线的操作表初始化与读写回调选择](https://github.com/08822407d/MyOS2/blob/5921852b2a59/agent-workspace/lead/MYOS2-LEAD-002/302-kernel-pci-root-ops-routing-contract.md#L106) | L106 · 3559238eedd5 |
| 304 | [304　PCIe 扩展能力头的标识、版本、长度与下一偏移](https://github.com/08822407d/MyOS2/blob/5921852b2a59/agent-workspace/lead/MYOS2-LEAD-002/304-kernel-pcie-extended-capability-headers-contract.md#L77) | L77 · 75893fa57ea9 |
| 305 | [305　PCIe 链路速率与宽度的离线解读](https://github.com/08822407d/MyOS2/blob/5921852b2a59/agent-workspace/lead/MYOS2-LEAD-002/305-kernel-pcie-link-speed-width-contract.md#L74) | L74 · 42a61c7da23c |

## 槽位和数值口径

模型输入为已给的 Header_Type 字节 H、候选槽号 i、给出的 32 位槽字，以及可选的〈偏移, ROM 原字〉。除明确给出前槽的 V05 外，题主指明 i 是待判的独立起始位置。V05 的前一槽是已知起点，给出原字并属于同一配置头。空格表示输入缺席，整数 0 是实给值。本包支持普通头和桥头。其它头仅返回类别。输入均稳定、无副作用。

取 H & 0x7f。普通头槽 0..5，桥槽 0..1。二者前两槽位于 0x10、0x14，每槽 4 字节。普通头列出的 Bar2..Bar5 在 DEV.L135–138，桥同一联合体的总线字段起于 DEV.L148–154，REG.L130–133 给出其四个偏移。多功能标志可与支持的布局共存。DEV.L114–212 是已命名结构的导航范围。本包按寄存器宏的偏移和具名字段配角色。实际编译布局另证。

给定合法的独立起始字 L，I/O 取 L & 0xfffffffc，原 bit 1 另记。内存字段取 L & 6 与布尔 (L & 8) != 0。原编码 0、2、4 的名字分别是 32 位、低于 1 MiB 的历史类型和 64 位。编码 6 只保留原值及未命名状态。0 和 2 取 L & 0xfffffff0。本包的低兆样例本身位于该范围，模型不据名称对其它位额外截断。已给低字和同布局相邻高字 U 才可产生 64 位结果。PC.L124 展示先将高字提升 u64 再移 32 位并与低字合并，PC.L126 的算式清低四位。此处只引用指定操作数的算式。本包槽位归属由题给布局与已知起点产生。

普通头扩展 ROM 的偏移 0x30，桥头为 0x38，类型 1 的 0x30 另有用途。偏移匹配时分别求 R & 0xfffff800、bool(R & 1) 和原保留位 R & 0x7fe。使能位与基值独立，基值为零也保留。REG 的 BAR 掩码原类型为 unsigned long，ROM 为 unsigned int。在本包按 u32 输入零扩展后分别取其低 32 位。PC.L124 的高半在 u64 域移位。YT.L15、19、21 与 UX.L21、27、31–34 作 8/32/64 位模型的源别名旁证，PH.L43、46 是分别存放原字与解析数值的类型旁证。

正推 A 从掩码、输入角色和位移得到类型、偏移、布尔及整数。复算 B 从相邻槽的有效编号、除法余数与十六进制分组恢复各结果：I/O 按 4 的整倍数、单字内存按 16 的整倍数、双字按 U×4294967296 加低字的该倍数、ROM 按 2048 的整倍数。使能位取奇偶，预取位取低半字节在 8..15。B 从实际输入独立落格并与 A 比较。

## 十三案、十四条依赖与三案复核

数值列均以十六进制表达。高/前指同一配置头的相邻槽。前表示已知起始槽 i−1。ROM 输入列为偏移/字，输出列为基值/使能/原保留位。下表最后一列为正到达边数。每条命中的边一次，结果为零仍属于命中。

| 案 | H | i | L | 高 / 前 | ROM 输入 | 槽角色 | 预取 | BAR 基值 | 配对状态 | ROM 输出 | 正边 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| V01 | 0x0 | 0 | 0x1 | — / — | 0x30/0x0 | I/O | — | 0x0 | — | 0x0/0/0x0 | 9 |
| V02 | 0x80 | 5 | 0xa00b | — / — | 0x30/0x1c01 | I/O | — | 0xa008 | — | 0x1800/1/0x400 | 9 |
| V03 | 0x0 | 1 | 0x1234500c | 0x3 / — | 0x30/0xa001 | 内存64 | 1 | 0x312345000 | 双字齐 | 0xa000/1/0x0 | 11 |
| V04 | 0x1 | 0 | 0xc004 | 0x7 / — | 0x38/0x800 | 内存64 | 0 | 0x70000c000 | 双字齐 | 0x800/0/0x0 | 11 |
| V05 | 0x81 | 1 | 0x7 | — / 0xc004 | 0x38/0x801 | 前槽续字 | — | — | — | 0x800/1/0x0 | 7 |
| V06 | 0x0 | 4 | 0xf2002 | — / — | — | 内存低兆 | 0 | 0xf2000 | — | 未给 | 7 |
| V07 | 0x80 | 2 | 0x5008 | — / — | 0x30/0x7ff | 内存32 | 1 | 0x5000 | — | 0x0/1/0x7fe | 10 |
| V08 | 0x1 | 1 | 0x8004 | — / — | 0x38/0x800 | 内存64 | 0 | — | 无相邻槽 | 0x800/0/0x0 | 10 |
| V09 | 0x81 | 2 | 0x4101 | — / — | 0x30/0x9001 | 布局外 | — | — | — | 偏移不符 | 2 |
| V10 | 0x2 | 0 | 0x1201 | — / — | 0x30/0x9001 | 不支持布局 | — | — | — | 无本包布局 | 1 |
| V11 | 0x0 | 3 | 0x6006 | — / — | 0x30/0x1000 | 内存未命名 | 0 | — | — | 0x1000/0/0x0 | 9 |
| V12 | 0x0 | 0 | 0xb004 | — / — | — | 内存64 | 0 | — | 高字缺席 | 未给 | 7 |
| V13 | 0x0 | 4 | — | — / — | 0x30/0x2801 | 起始原字缺席 | — | — | — | 0x2800/1/0x0 | 6 |

V02 的 I/O 原 bit 1 为 1，地址低两位仍清零。V03 的高字最低位为 1，但它只构成双字高半。V04 的低槽与 V05 观察的相邻高槽采用同一对原值，各案按各自指定观测位置结算。V08 与 V12 分别给出布局中没有伙伴位置、伙伴位置存在而原字未给。V09 的候选槽落在桥的总线号字，另给的 ROM 偏移也不属于该桥 ROM。V13 没有 BAR 原字，仍给出有效 ROM。

| 边 | 起点 → 终点 | 进入条件 | 输出含义 | 十三案次数 |
| --- | --- | --- | --- | --- |
| E01 | H → layout | 每案一次 | H & 0x7f，0/1 对应两种布局 | 13 |
| E02 | layout → position | 支持布局且 i 落在主槽数内 | 偏移 0x10+4i | 11 |
| E03 | prev → continuation | 位置存在且题给前一已知起始槽是 64 位内存低字 | 返回前槽身份，高字不再解释 | 1 |
| E04 | position → low | 位置存在、未由前槽占用且给出原字 | 绑定一个 u32 起始字 | 9 |
| E05 | low → space | 有起始字 | 取 bit 0，保留原字 | 9 |
| E06 | low → io_base | 起始字为 I/O | 清低两位，保留 bit 1 的原样旁证 | 2 |
| E07 | low → mem_fields | 起始字为内存 | 取 0x06 和 0x08，区分类型与预取 | 7 |
| E08 | mem_fields → single_base | 类型 0x00 或 0x02 | 清低四位。下兆字样只限命名 | 2 |
| E09 | mem_fields → partner | 类型 0x04 | 分别标记同布局后一槽的越界、原字缺席或已给 | 4 |
| E10 | partner → paired_base | 后一槽合法且给出高字 | 记录两字身份、合成 u64 后清低四位 | 2 |
| E11 | layout → rom_position | 布局为 0 或 1 | 只选该布局的 ROM 偏移 | 12 |
| E12 | rom_position → rom_word | 已给 R 的偏移与所选完全相等 | 独立取得一个 u32 ROM 原字 | 9 |
| E13 | rom_word → rom_base | 取得 ROM 原字 | 清低十一位，保留宽度和单位 | 9 |
| E14 | rom_word → rom_enable | 取得 ROM 原字 | 取 bit 0，单独保留 bits 10..1 | 9 |

两图各 13×14=182 格。四数依次为候选格、正格、零格、总访问数，全量各 182/99/83/99。V03、V05、V09 各图共 42/20/22/20。两图各自登记 13 个案行、14 条实边、逐边汇总、三案逐格和全量。两图间的对应关系用真实案名、边号与方向建立。A 的每个实格给出进入条件、实取字段/回避理由、类型与值。B 以 DOT 的真实有向箭头和每案实际命名属性保存复算数。零次与数值 0、false、缺席、未命名分别保留。

## 定义内的十五个 P2 槽

P2 槽按固定 time 对象复读，E 件用 1–5 条原物理行作引，每个围栏只含所列原行和行尾。导航范围、实引用途及每条所属定义独立登记。Q14 所在函数 PC.L57–176，Q15 的具名结构 DEV.L114–212。其它槽各为单行宏定义。
| 槽 | 有名定义 | 用处 | 原行与固定链接 | B/LF/CR/TAB · SHA |
| --- | --- | --- | --- | --- |
| Q01 | PCI_HEADER_TYPE_MASK | E01 | [REG.L79](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L79) | 37/1/0/5 · 86d10b4749c3 |
| Q02 | PCI_BASE_ADDRESS_SPACE | E05 | [REG.L101](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L101) | 66/1/0/7 · 882f85b184e5 |
| Q03 | PCI_BASE_ADDRESS_MEM_TYPE_MASK | E03/E07 | [REG.L104](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L104) | 46/1/0/4 · 8a68f3ec5e21 |
| Q04 | PCI_BASE_ADDRESS_MEM_TYPE_32 | E08 | [REG.L105](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L105) | 65/1/0/5 · 717e7a2ec134 |
| Q05 | PCI_BASE_ADDRESS_MEM_TYPE_1M | E08 | [REG.L106](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L106) | 70/1/0/5 · 57a5f21a0f85 |
| Q06 | PCI_BASE_ADDRESS_MEM_TYPE_64 | E03/E09 | [REG.L107](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L107) | 65/1/0/5 · 5d78585c7cad |
| Q07 | PCI_BASE_ADDRESS_MEM_PREFETCH | E07 | [REG.L108](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L108) | 65/1/0/5 · 16994cd230d3 |
| Q08 | PCI_BASE_ADDRESS_MEM_MASK | E08/E10 | [REG.L109](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L109) | 47/1/0/5 · 8f5c41d7f122 |
| Q09 | PCI_BASE_ADDRESS_IO_MASK | E06 | [REG.L110](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L110) | 46/1/0/5 · 90294262c739 |
| Q10 | PCI_ROM_ADDRESS | E11 | [REG.L117](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L117) | 79/1/0/6 · d17e789ab4b9 |
| Q11 | PCI_ROM_ADDRESS_ENABLE | E14 | [REG.L118](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L118) | 39/1/0/5 · df15e869e9a8 |
| Q12 | PCI_ROM_ADDRESS_MASK | E13 | [REG.L119](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L119) | 41/1/0/3 · b18dd6026ae7 |
| Q13 | PCI_ROM_ADDRESS1 | E11 | [REG.L158](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L158) | 78/1/0/3 · 7878681a835a |
| Q14 | analysis_PCI_Config | E10 | [PC.L124](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/MineOS_PCI.c#L124) | 88/1/0/3 · ace077531108 |
| Q15 | PCI_base_configuration_space | E02 | [DEV.L135–138](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/device/pci.h#L135-L138) | 60/4/0/24 · ec24b17321d0 |

REG.L37、78–82、95–111、117–119、130–133、154–158，DEV.L124–138、145、148–154、185–190，PC.L124、126，PH.L43、46 及 YT/UX 上列别名是各自独立的旁证或导航。作者按实际消费分别记录行，不将一处大窗计作若干引文。计划证据件十五槽，最终 P6 由未来具名作者和独审从实物核数。设计原稿 P6 为 0/0/0。

## 已签闭的文档与仍待原证的技术门

I235.L469–681 的六列分别是限定 ID、本次签词、前序签词或来源、内外行或首笔、D235 原行及复核依据。原窗共 213 条按原序唯一，26757/213/0/0 · b2544505da29。前 212 项逐项连接 D235.L40–251 的实际键。末行连接 FIRST235 和 D235.L465–485。下面的窗口索引保留每一行六列及行尾原字节，定位任一项目时仍须核其真实限定 ID、原键、原签者和时间。

| 序号 | 具名原窗 | 首尾限定 ID | B/LF/CR/TAB · SHA |
| --- | --- | --- | --- |
| 1–20 | I235.L469–488 | CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-01 / CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-03 | 2594/20/0/0 · 23e0d836568a |
| 21–40 | I235.L489–508 | CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-01 / CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-05 | 2636/20/0/0 · 5cee74557109 |
| 41–60 | I235.L509–528 | CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-01 / CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-02 | 2553/20/0/0 · 5d4056ab8f77 |
| 61–80 | I235.L529–548 | CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-03 / MyOS2:178:U178-03 | 2621/20/0/0 · 87f215223b85 |
| 81–100 | I235.L549–568 | MyOS2:178:U178-04 / MyOS2:187:U187-01 | 2300/20/0/0 · 97d43b4617b8 |
| 101–120 | I235.L569–588 | MyOS2:187:U187-02 / MyOS2:201:U201-01 | 2300/20/0/0 · 8544ea2e0a77 |
| 121–140 | I235.L589–608 | MyOS2:202:U202-01 / CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-03 | 2470/20/0/0 · 62a62219df69 |
| 141–160 | I235.L609–628 | MyOS2:211:U211-01 / CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-04 | 2535/20/0/0 · 0036b9d0d396 |
| 161–180 | I235.L629–648 | MyOS2:216:U216-01 / MyOS2:221:U221-01 | 2490/20/0/0 · 9bfe2f2bde3b |
| 181–200 | I235.L649–668 | CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221::R221-01 / MyOS2:229:U229-01 | 2532/20/0/0 · 01d69afe8468 |
| 201–213 | I235.L669–681 | CORE-KERNEL-KTIME-ORDER-PREDICATES-229::R229-01 / MyOS2:235:U235-01 | 1726/13/0/0 · aa164f984397 |

D235 的作者冻结 127/1/85/213，审后为 128/0/85/213。四数依次为已闭文档、开放文档、技术待证、限定 ID 总数。R234-01 的五项已由 I235.L101 单独签闭，D00-234 在 I235.L103 另签 CLOSED_BY_REVIEW_235。D00-235 清单为空，见 I235.L683，开放文档为 0。此批没有 R235-01。原件各自保留作者修正待审、独审签闭和空清单三种状态。

| 旧格身份入口 | 保留的旧误指 | 具名校正 | D235 已签补正 | I235 同一格 |
| --- | --- | --- | --- | --- |
| A226.L152 | I233.L443 / AD233.L530 | I233.L442 / AD233.L529 | D235.L454 · 81d3aba7adb2 | I235.L76 · 769abe3f78b9 |
| A227.L61 | I233.L444 / AD233.L531 | I233.L443 / AD233.L530 | D235.L455 · e27241d12aee | I235.L77 · c1b5bda0dfb0 |
| A227.L62 | I233.L445 / AD233.L532 | I233.L444 / AD233.L531 | D235.L456 · 4d77c1d9bd37 | I235.L78 · 4839726b72b0 |
| A227.L63 | I233.L446 / AD233.L533 | I233.L445 / AD233.L532 | D235.L457 · 84952626486c | I235.L79 · 341b9a8a8a03 |
| A228.L152 | I233.L447 / AD233.L534 | I233.L446 / AD233.L533 | D235.L458 · 99fa3a7d6211 | I235.L80 · 6d1acda9d360 |

D234.L423 为原误指列表。I233 内方正确窗 L442–446，AD233 外方 L529–533，含尾 SHA 8a23350c9bb5。原误指窗 L443–447 / L530–534 的含尾 SHA d2e379dbe579。I234.L82–86、L729 为前审的逐格与首退，I234.L787 为其末签。235 结果三个后签件 T/E/M 在各自 L29 通过实际下标与键消费 D235 五项，D235 的末签为 L490。五行原型值及单格独审归属均可从表中直接复开。

以下每个字母代号绑定一份实际初发文件。路径从 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/ 起，均以 /deferred-findings.yaml 结尾。D235.L338–398 的 original_source_signatures 分别保留先前 61 件的实际签署字段、类型、原位置及存在情况。前 55 件的原签关联为 448 项，D229 另有两个历史关联，合计 450。D229–D235 分别打开 L9–18 十个文件头字段与各自实际末签七键，按原有签名格式计数。早批没有的键维持缺席。

| 初发 | 结果子目录 | 固定提交 / Blob | 整件 SHA | 签名入口 | 原关联 |
| --- | --- | --- | --- | --- | --- |
| OD174 | kernel-packed-bcd-174 | b1399c949365 / c81b9a45724b | 398b6196d06c | D235.L338 | 5 |
| OD175 | kernel-rtc-calendar-fields-175 | 3221fd6694e9 / a66a6c581707 | 5ecce74e398f | D235.L339 | 6 |
| OD176 | kernel-wide-product-scaling-176 | bebc77514916 / 77c1375c5c4a | 28dcd06f772c | D235.L340 | 6 |
| OD177 | kernel-integer-rounding-177 | b96fa017a84c / 49c4f06742a6 | f79eb0bea32a | D235.L341 | 6 |
| OD178 | kernel-bit-rotation-sign-extension-178 | 44222d7c168a / c55110b0bba0 | e3422e41eb11 | D235.L342 | 6 |
| OD179 | kernel-uuid-guid-field-layout-179 | 6ffe327fdab7 / 0366cee79d7c | 1aa7483a310e | D235.L343 | 9 |
| OD180 | kernel-elf-info-fields-180 | 341c0ed276d6 / 441fb44a45b7 | f493b3e6e9e5 | D235.L344 | 9 |
| OD181 | kernel-device-number-fields-181 | f604678d9ef1 / 3dc3a8a1770b | aa103613d1de | D235.L345 | 9 |
| OD182 | kernel-pci-class-dispatch-182 | 792c5000c8c5 / e4507e5d6c53 | cc9d65f15dd7 | D235.L346 | 9 |
| OD183 | kernel-keyboard-scancode-consumption-183 | e6afac9fce0a / e9a32ec83af6 | f90cf6343285 | D235.L347 | 9 |
| OD184 | kernel-tty-positioned-output-184 | 2c5f2b3a0c4c / 54639bb4ce70 | ecb6348da76a | D235.L348 | 9 |
| OD185 | kernel-errno-name-lookup-185 | 3e453ef865ee / b0868cf01fcd | ac18921c7d91 | D235.L349 | 9 |
| OD186 | kernel-bitmap-complement-186 | a920ec4d1014 / 56094b21993c | f10fc78cfaee | D235.L350 | 9 |
| OD187 | kernel-fat-alias-checksum-187 | c7ec472fb901 / 9e1ff679245e | ccc0bdf06a36 | D235.L351 | 9 |
| OD188 | kernel-ata-identify-capacity-188 | 40460128d004 / a7234c53395b | 40c213b784e2 | D235.L352 | 9 |
| OD189 | kernel-ata-disk-naming-189 | e8a607809191 / cbf9e9cb4833 | 9a332a0f31e3 | D235.L353 | 9 |
| OD190 | kernel-ata-sector-geometry-190 | 06c13a4e7176 / d96df92b3c61 | 4c0e6b702b99 | D235.L354 | 9 |
| OD191 | kernel-ata-multiple-count-191 | bca848e9ff22 / d4d815625f1d | e15fc8599a69 | D235.L355 | 9 |
| OD192 | kernel-ata-taskfile-address-192 | 5d728b2a17cd / 58841c9fb573 | b01ced01cebc | D235.L356 | 9 |
| OD193 | kernel-ata-flush-capability-193 | 6d5a42f56122 / f88a0a4333ba | 63c4238d7a8d | D235.L357 | 9 |
| OD194 | kernel-ata-protocol-classification-194 | 1c334a46913b / f7244bcd63b3 | e1bf4828b866 | D235.L358 | 9 |
| OD195 | kernel-ata-diagnostic-capabilities-195 | 5609a30d6b6b / cf9118a9a75f | 920039973601 | D235.L359 | 9 |
| OD196 | kernel-ata-sata-feature-validity-196 | c1f4a50dcee0 / 6a73a3eb70f8 | b2bebf2b1a83 | D235.L360 | 9 |
| OD197 | kernel-ata-sct-capabilities-197 | cc6afad68774 / 76c29ce79ada | 0a54c8e9ff91 | D235.L361 | 9 |
| OD198 | kernel-ata-status-returns-198 | b726e21576be / 2e987252e037 | fea5f53d413e | D235.L362 | 9 |
| OD199 | kernel-ata-cache-settings-199 | e0e958f2f59d / 7ec8b1f35322 | 638b82133d74 | D235.L363 | 9 |
| OD200 | kernel-byte-case-mapping-200 | 1e3cea1b4afd / beebd5fe6c80 | 6668aecdfb02 | D235.L364 | 9 |
| OD201 | kernel-count-page-orders-201 | 98129d5da5ed / 3275c3664b30 | 54578677248f | D235.L365 | 9 |
| OD202 | kernel-cpu-identity-fields-202 | 477102a8ac40 / 92c677039d6b | 2c80d3477f0d | D235.L366 | 9 |
| OD203 | kernel-cpu-cache-geometry-203 | a057d8d960e4 / c5be26050255 | 24636fd04f4a | D235.L367 | 9 |
| OD204 | kernel-cpu-capability-words-204 | 37f4f7283f87 / 0c80e8b70623 | 0ac02c128bf1 | D235.L368 | 9 |
| OD205 | kernel-dentry-type-state-205 | 8a36a195b4bd / 5c86e7df9055 | 617f39ab4f3c | D235.L369 | 9 |
| OD206 | kernel-fs-type-registry-206 | f0a53e9be8cc / 82d096df3a93 | 18777c307309 | D235.L370 | 9 |
| OD207 | kernel-superblock-statfs-207 | b95a7b943914 / 52d13a9cc2a1 | 1e38ed4e0226 | D235.L371 | 9 |
| OD208 | kernel-tmpfs-inode-creation-208 | 00c3e397cfe8 / b57b7087955b | dda1739f0f24 | D235.L372 | 9 |
| OD209 | kernel-dcache-directory-cursor-209 | c1aa06f3db5c / 688599f4a9fc | 8272de7c57d6 | D235.L373 | 9 |
| OD210 | kernel-mount-tree-pathwalk-210 | 70ec23a6e021 / e92eca9bbbae | 88d0507a6ab3 | D235.L374 | 9 |
| OD211 | kernel-devtmpfs-mount-context-211 | 65bdd0f9361d / d9c39d4bd39f | 7614e8786fd1 | D235.L375 | 9 |
| OD212 | kernel-block-device-inode-lookup-212 | 3c125777367a / 929aa725b8da | 94b0e5417ead | D235.L376 | 9 |
| OD213 | kernel-cdev-range-map-213 | ec37b2660cd3 / 9353dd80a875 | f3fd0791c6dc | D235.L377 | 9 |
| OD214 | kernel-hlist-membership-214 | ab5082b86f47 / 44c196272970 | 11a17f1313d4 | D235.L378 | 9 |
| D215 | kernel-block-capacity-views-215 | db74f81d30f9 / a7db623e07f0 | 57a495c5ff25 | D235.L379 | 9 |
| D216 | kernel-list-range-dequeue-216 | d4b4805b5cd6 / cbb2c3667c7d | 72272935a77f | D235.L380 | 9 |
| D217 | kernel-pci-header-fields-217 | aac6ed240413 / 522770f17858 | c3314f23ade2 | D235.L381 | 10 |
| D218 | kernel-fat-mode-attrs-218 | de0a3519c60a / 34dcb3a025d1 | 97c844b52a87 | D235.L382 | 10 |
| D219 | kernel-uid-gid-projections-219 | 10f03c00a907 / 299336a5d1dc | 5a34a8435425 | D235.L383 | 9 |
| D220 | kernel-nice-priority-scales-220 | b66fb134d84a / 43586e51f037 | 94222f59b7f4 | D235.L384 | 9 |
| D221 | kernel-folio-extent-geometry-221 | 9810123f7254 / 1e92fd7efea2 | d35909090da6 | D235.L385 | 10 |
| D222 | kernel-pci-function-coordinates-222 | bff88e261b48 / 6162a2c185ce | 0bf61f3694bb | D235.L386 | 10 |
| D223 | kernel-pending-signal-selection-223 | f87b6085b1a0 / 62bc7bbd29f8 | 2ccea048c790 | D235.L387 | 10 |
| D224 | kernel-fat-first-cluster-fields-224 | 1031eea0aeac / 03eb91bfa6d5 | 1610699ef7b1 | D235.L388 | 1 |
| D225 | kernel-signal-mask-word-edits-225 | edd14796a535 / 44f958b07364 | b84050d1fb73 | D235.L389 | 2 |
| D226 | kernel-workqueue-idle-threshold-226 | 24f58445072b / bd9fe22ce6c9 | 49286b5fe879 | D235.L390 | 2 |
| D227 | kernel-e820-map-labels-227 | 4e2486c25b41 / aea4ec745128 | c9e509f884dc | D235.L391 | 2 |
| D228 | kernel-clocksource-conversion-span-228 | 653a77340578 / 3dd9c3427c38 | f63fa756cd49 | D235.L392 | 2 |
| D229 | kernel-ktime-order-predicates-229 | bbab61ed8fc5 / fd3b4d568a2e | 5da6ab1ea563 | D235.L393，原末 L397 | 2 |
| D230 | kernel-fat-entry-cursor-230 | a17d072bca0f / 459cf9b5ac2b | 46d728d0b888 | D235.L394，原末 L402 | 原末签 |
| D231 | kernel-vfs-inode-superblock-flags-231 | 93e971b89b89 / 9fb8afaa2820 | 8d2acea289e4 | D235.L395，原末 L411 | 原末签 |
| D232 | kernel-pci-root-ops-routing-232 | 96d61c257a5b / 850cb82bdc8b | 239a9e9833bb | D235.L396，原末 L4141 | 原末签 |
| D233 | kernel-ata-queue-depth-tags-233 | 1887885a9b4a / 907ed5d9a69c | 1cfc0387a14b | D235.L397，原末 L500 | 原末签 |
| D234 | kernel-pcie-extended-capability-headers-234 | 18df5fdb3297 / b7e19df11492 | e8a6b775ae1d | D235.L398，原末 L496 | 原末签 |
| D235 | kernel-pcie-link-speed-width-235 | 86f1323a969d / 6b8123553def | 3de898fd7ce3 | D235.L9–18、490 | 原末签 |

85 项技术门分别在 62 份初发文档中占 1088 个有序字段，表末为新首登的 U235-01。下表的原窗含完整根。根 SHA 按实际 YAML/JSON 类型、原键顺序、无额外空白的 UTF-8 JSON 计算，原窗 SHA 按物理行连同原行尾计算。D235.L253–336 的 technical_gates 还对前 84 门逐字段保存寻址方式。D235.L465–485 的末门与具名首笔的 20 个原字段逐一相同。

| 限定 ID | 初发原窗 | 根键 | 有序字段 | 原类型值 / 原窗 SHA |
| --- | --- | --- | --- | --- |
| CORE-KERNEL-PACKED-BCD-174::U174-01 | OD174.L51-67 | /evidence_boundaries/0 | 10 | 8f7f3b7c4389 / 56456540ca82 |
| CORE-KERNEL-PACKED-BCD-174::U174-02 | OD174.L68-82 | /evidence_boundaries/1 | 10 | dd82110248ee / 4777fd42503f |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | OD175.L527-546 | /evidence_boundaries/0 | 11 | f61fb0ce4690 / f9ae19f9c959 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | OD175.L547-562 | /evidence_boundaries/1 | 10 | 47066cde47cb / c29f337548a2 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01 | OD176.L474-493 | /evidence_boundaries/0 | 10 | 54a253f60c28 / 81d43d608ab2 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02 | OD176.L494-508 | /evidence_boundaries/1 | 10 | 8df9cbf6797d / 3cbbccd83692 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-01 | OD177.L841-875 | /evidence_boundaries/0 | 11 | 8ca506a36211 / 1adf4dc58399 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-02 | OD177.L876-898 | /evidence_boundaries/1 | 11 | 9171b2985fd6 / 9202cfcf5af9 |
| MyOS2:178:U178-01 | OD178.L472-506 | /evidence_boundaries/0 | 12 | 2bd643613bef / 588cf47ee207 |
| MyOS2:178:U178-02 | OD178.L507-540 | /evidence_boundaries/1 | 12 | 116441e01f78 / a8b895ad6c59 |
| MyOS2:178:U178-03 | OD178.L541-569 | /evidence_boundaries/2 | 12 | e72d0750ef4d / 8cabcfcb68b4 |
| MyOS2:178:U178-04 | OD178.L570-602 | /evidence_boundaries/3 | 12 | bfa745a2b46e / 8660d3953c3f |
| MyOS2:179:U179-01 | OD179.L733-773 | /current_evidence_boundaries/0 | 11 | 4a7a30f5305e / b693c5f7f138 |
| MyOS2:179:U179-02 | OD179.L774-814 | /current_evidence_boundaries/1 | 11 | 39b9bd87383a / 731c3e534b2f |
| MyOS2:180:U180-01 | OD180.L507-545 | /new_technical_items/0 | 11 | 995ce3ec923b / 697552d90a76 |
| MyOS2:180:U180-02 | OD180.L546-568 | /new_technical_items/1 | 11 | e924ed2b54f8 / 26e503ca2de4 |
| MyOS2:181:U181-01 | OD181.L799-853 | /new_technical_gaps/0 | 12 | 9c8e65a25001 / 1ec50249dd4a |
| MyOS2:181:U181-02 | OD181.L854-904 | /new_technical_gaps/1 | 11 | c7e1dbd6eae1 / 589d566503fe |
| MyOS2:182:U182-01 | OD182.L777-793 | /new_technical_gaps/0 | 11 | f9f47b6a7550 / 2b2c5cde6d76 |
| MyOS2:182:U182-02 | OD182.L794-809 | /new_technical_gaps/1 | 11 | 3d3788020dbc / 111b38787c92 |
| MyOS2:183:U183-01 | OD183.L736-754 | /new_technical_gaps/0 | 11 | 0afb35d5afb4 / 416366a97e86 |
| MyOS2:183:U183-02 | OD183.L755-770 | /new_technical_gaps/1 | 11 | ca4b72d80ce2 / f4db8f7a5d4a |
| MyOS2:184:U184-01 | OD184.L1088-1098 | /new_technical_gaps/0 | 11 | 8606b5863a0a / f067e1e05d03 |
| MyOS2:184:U184-02 | OD184.L1099-1109 | /new_technical_gaps/1 | 11 | 722b5a6623c7 / ecd7329838b4 |
| MyOS2:184:U184-03 | OD184.L1110-1120 | /new_technical_gaps/2 | 11 | f149f8e51306 / 7955c3a7a7f2 |
| MyOS2:185:U185-01 | OD185.L1869-1892 | /new_technical_gaps/0 | 11 | bb24931b2e8d / bcd81c7cf655 |
| MyOS2:185:U185-02 | OD185.L1893-1908 | /new_technical_gaps/1 | 11 | 1d3bf9bb6518 / 3e5c74b88cf8 |
| MyOS2:186:U186-01 | OD186.L3733-3748 | /new_technical_gaps/0 | 11 | 59eb2c2532dc / 559cc037ee23 |
| MyOS2:186:U186-02 | OD186.L3749-3764 | /new_technical_gaps/1 | 11 | e186bf0abdf6 / 742018361e7a |
| MyOS2:186:U186-03 | OD186.L3765-3781 | /new_technical_gaps/2 | 11 | 4616ba43d896 / deff99067b86 |
| MyOS2:187:U187-01 | OD187.L908-923 | /new_technical_gaps/0 | 11 | b663144fe8c9 / 171c4102cb71 |
| MyOS2:187:U187-02 | OD187.L924-939 | /new_technical_gaps/1 | 11 | 35096968716b / 7017848c1caf |
| MyOS2:188:U188-01 | OD188.L930-940 | /new_technical_gaps/0 | 11 | 38f414ec9979 / 61798bf7a2ff |
| MyOS2:188:U188-02 | OD188.L941-951 | /new_technical_gaps/1 | 11 | d2ef394cb780 / 52a8c694e7f2 |
| MyOS2:189:U189-01 | OD189.L2126-2160 | /new_technical_gaps/0 | 11 | 637a16f5c419 / 7d91989865cc |
| MyOS2:189:U189-02 | OD189.L2161-2189 | /new_technical_gaps/1 | 11 | 5f438cc55ea1 / 1bdccdb849c3 |
| MyOS2:190:U190-01 | OD190.L913-928 | /new_technical_gaps/0 | 11 | b8d34f9f2787 / cf4b5504dec9 |
| MyOS2:190:U190-02 | OD190.L929-943 | /new_technical_gaps/1 | 11 | 140f472a0385 / e1e5e305c849 |
| MyOS2:191:U191-01 | OD191.L1920-1936 | /new_technical_gaps/0 | 11 | bb9c87e3c93e / b6d773508bb7 |
| MyOS2:191:U191-02 | OD191.L1937-1951 | /new_technical_gaps/1 | 11 | 5e438a401f48 / a0a4c1a9adc5 |
| MyOS2:192:U192-01 | OD192.L3353-3399 | /new_technical_gaps/0 | 11 | 27fa5756e9f5 / 61ecd11e0dca |
| MyOS2:192:U192-02 | OD192.L3400-3434 | /new_technical_gaps/1 | 11 | a6d53dc8e1b7 / e9505acc85e7 |
| MyOS2:193:U193-01 | OD193.L266 | /new_technical_gaps/0 | 11 | 7706402024c7 / a9a5c78a2bc6 |
| MyOS2:194:U194-01 | OD194.L315 | /new_technical_gaps/0 | 11 | 490b3f3690c5 / 68bcd3d05fbc |
| MyOS2:195:U195-01 | OD195.L233 | /new_technical_gaps/0 | 11 | a0cc8aa31ed4 / 3ac724bd08d8 |
| MyOS2:196:U196-01 | OD196.L175 | /new_technical_gaps/0 | 11 | aedf8ebdd52e / 93e9c6b2e554 |
| MyOS2:197:U197-01 | OD197.L252 | /new_technical_gaps/0 | 12 | e8ee4ff11fdf / 44a31fb5f001 |
| MyOS2:198:U198-01 | OD198.L418 | /new_technical_gaps/0 | 14 | 2513944c48ee / 9850985475bc |
| MyOS2:199:U199-01 | OD199.L170 | /new_technical_gaps/0 | 13 | 343279a3e580 / 48c16976fc83 |
| MyOS2:200:U200-01 | OD200.L166 | /new_technical_gaps/0 | 9 | 8b256f7bd3bd / cbcc3514c58f |
| MyOS2:201:U201-01 | OD201.L174 | /new_technical_gaps/0 | 10 | 14e2fa89b303 / c6c452515dd3 |
| MyOS2:202:U202-01 | OD202.L148 | /new_technical_gaps/0 | 9 | 29f61b4e34aa / 871cf9a129ed |
| MyOS2:203:U203-01 | OD203.L152 | /new_technical_gaps/0 | 11 | 0bbd90029865 / e3c29607255d |
| MyOS2:204:U204-01 | OD204.L158 | /new_technical_gaps/0 | 12 | 1a4c5948d3ad / 84abf0e32ef0 |
| MyOS2:205:U205-01 | OD205.L167 | /new_technical_gaps/0 | 12 | 61720fa0d28d / e8652db29612 |
| MyOS2:206:U206-01 | OD206.L683 | /new_technical_gaps/0 | 12 | c32441ab899a / 7e915d0869d8 |
| MyOS2:207:U207-01 | OD207.L1209-1328 | /new_technical_gaps/0 | 10 | 6845e27c2a60 / 8ed20b9ab9c6 |
| MyOS2:208:U208-01 | OD208.L5841 | /history_records/129 | 10 | d33f818b71f6 / dfd7258f4f33 |
| MyOS2:209:U209-01 | OD209.L1210 | /new_technical_gaps/0 | 9 | f1b39a7eff9f / 3e8e152ad43e |
| MyOS2:210:U210-01 | OD210.L187 | /new_technical_gaps/0 | 10 | 004ea9dcd936 / dc942d988a7c |
| MyOS2:211:U211-01 | OD211.L201 | /new_technical_gap | 10 | 8c43b93fa768 / 21e8c5561356 |
| MyOS2:212:U212-01 | OD212.L505 | /new_technical_gap | 11 | fa51fb59e969 / 619b032fd771 |
| MyOS2:213:U213-01 | OD213.L1976 | /new_technical_gap | 10 | db310495dc9a / 3bf4e4068767 |
| MyOS2:214:U214-01 | OD214.L3200 | /new_technical_gap/gates | 10 | 79308c4196e0 / 7c7ff8eb5892 |
| MyOS2:215:U215-01 | D215.L4917 | /new_technical_gap/gate | 10 | b66822d9a2f5 / 694ff0864d25 |
| MyOS2:216:U216-01 | D216.L3735 | /new_technical_gap | 11 | 7b4d3df48b24 / f5251389869a |
| MyOS2:217:U217-01 | D217.L117 | /new_technical_gap | 14 | 60fb208fa4f6 / 7bfa733e546e |
| MyOS2:218:U218-01 | D218.L461 | /new_technical_gap | 15 | a4b5f1e9db81 / 4f0134a95f8c |
| MyOS2:219:U219-01 | D219.L469 | /new_technical_gap | 15 | 867cf2a232e8 / c4fbd28055fc |
| MyOS2:220:U220-01 | D220.L118 | /new_technical_gap | 15 | a315c367aeaf / 1f37f2fb67bd |
| MyOS2:221:U221-01 | D221.L302 | /new_technical_gap | 20 | 6f925db0a783 / f2f9f8742b97 |
| MyOS2:222:U222-01 | D222.L367 | /new_technical_gap | 20 | a6084042f26a / 83d85f2133a7 |
| MyOS2:223:U223-01 | D223.L395 | /new_technical_gap | 22 | 05a2b4941f9f / 7aa15f6b03a5 |
| MyOS2:224:U224-01 | D224.L416 | /new_technical_gap | 22 | 73074900d600 / 6e3d503a5491 |
| MyOS2:225:U225-01 | D225.L40 | /new_technical_gap | 22 | 1084b4edd2c7 / f7ae2f8afa7d |
| MyOS2:226:U226-01 | D226.L43 | /new_technical_gap | 22 | 211c5fea6056 / bc1f93b071ab |
| MyOS2:227:U227-01 | D227.L41 | /new_technical_gap | 20 | 9251654122be / 5a277a45ec9c |
| MyOS2:228:U228-01 | D228.L43 | /new_technical_gap | 20 | 03c696df0804 / b6be043c02b3 |
| MyOS2:229:U229-01 | D229.L44 | /new_technical_gap | 20 | b09ec91bb14f / 982ee9bada3a |
| MyOS2:230:U230-01 | D230.L43 | /new_technical_gap | 20 | 0055965cf4e1 / 7842da0ce81f |
| MyOS2:231:U231-01 | D231.L44 | /new_technical_gap | 20 | 2e93a17c455e / 4a1db84c7b3b |
| MyOS2:232:U232-01 | D232.L39 | /new_technical_gap | 20 | b5d39ecf57b4 / b68a07fa1147 |
| MyOS2:233:U233-01 | D233.L460-480 | /new_technical_gap | 20 | 940ec51ef5c9 / 3e204b809a49 |
| MyOS2:234:U234-01 | D234.L455-475 | /new_technical_gap | 20 | ec1c9aa3eefe / 297e975d3efc |
| MyOS2:235:U235-01 | D235.L465-485 | /new_technical_gap | 20 | 5d4196bf0a55 / eb5296da3e9c |

对 84 个早门，D235.L487 的 per_gate 逐门对应 279 个当时原键判据。U235-01 再按其 scope、authorization_needed、evidence_needed、reopen_when、related_prior_scope 原键纳入。共 85 门、284 个比较入口。首次进入 236 时据实检查每一原门的授权、待取证据、阻断范围与重开条件。布尔 false、数字 0、空列表、缺键分别核对。技术门保持待证，原文档签闭状态据 235 独审维持。

U235-first-record.json 的首时为 2026-12-26T12:58:37.533612+08:00，首署 MYOS2-LEAD-002-CODEX-EXEC-95，01a2b0aa-f251-7f13-942b-d99dc2c13315。原判据取同一端口、同一采集时点的 PCIe 能力起点、三个链路寄存器原值及直接消费者。精确授权句 C305.L471 为 325/1/0/0 · dd638c13c9de，上下文 L471–475 为 1420/5/0/0 · 6962843a6b20，实施说明在 L473。D235.L486 对应首笔 20 字段、首签和精确句，L487 为判据，L488 为前批首笔核验。其 blocks_bounded_source_model=false、blocks_real_execution_inference=true、author_closed=false。

R233-01 与 D00-233 维持 I234.L727、L156 的两条原闭词。R232-01、R232-02 及 D00-232 按 I233.L836、L837、L417 / AD233.L504 的实际原签重开定位，R231-01 按 I232.L704 保留当时裁定。D235.L420 保存各原键、版本与实际范围。34 处后来复得的关联分属 28 个物理窗，归并后 1518 处原关联，见 I235.L399–414。R232-01 的四组原属性按 27、27、16、30 查回各自 100 个真实 DOT 属性中的对应一组。已签项目沿用原时点的结论。

## 原图、时序和逐件反查

D235.L26–29 的 source_versions、source_ranges、consumption_index 提供初发版、Blob、原键及实际原行。L421–449 的 retained_historical_graphs 分 A、B，逐条回到 223–234 原图和 224 对 223 的独立修正。I235.L415–438 内的摘要直接列各图原窗与校正、实样和数目。碰到相同物理窗的不同用途，在各自的有名键上附使用角色，原窗只保存一份。

235 的 A.L36–48 列实边，A.L49–192 为案格。B.L37–180 的箭头与 case 属性在原行解析。I235.L133–144 给出十二条原边方向与实数，L150–185 为三案各 36 条独审原签。D235.L489 的 frozen_graph_origins 分 A/B，可直接取已签两图、三案原终点和两方逐格。FIRST235、D235、T235、E235、M235 的 360 次后签消费见 I235.L187。读证时在每个实际使用件按其真正用到的键核查实例、行、方向、真假及零次。

| 原批 | 原作者冻结 | 原具名审后 | 原位置 | 审后索引行 SHA |
| --- | --- | --- | --- | --- |
| 216 | 89/6/66/161 | 94/3/66/163 | D235.L400 · I235.L443 | ffef0ec499a0 |
| 217 | 94/3/67/164 | 97/3/67/167 | D235.L401 · I235.L444 | 3c3d6580f8c5 |
| 218 | 97/3/68/168 | 100/3/68/171 | D235.L402 · I235.L445 | 259ef6292a9b |
| 219 | 100/3/69/172 | 103/3/69/175 | D235.L403 · I235.L446 | eafee977ea87 |
| 220 | 103/3/70/176 | 106/3/70/179 | D235.L404 · I235.L447 | 9f0eb0ddb349 |
| 221 | 106/3/71/180 | 109/2/71/182 | D235.L405 · I235.L448 | ff30ba1b476e |
| 222 | 109/2/72/183 | 111/1/72/184 | D235.L406 · I235.L449 | 544a2e04b432 |
| 223 | 111/1/73/185 | 112/1/73/186 | D235.L407 · I235.L450 | c48f3e1b14cd |
| 224 | 112/1/74/187 | 113/1/74/188 | D235.L408 · I235.L451 | c849c8b64f79 |
| 225 | 113/1/75/189 | 114/1/75/190 | D235.L409 · I235.L452 | c4bae3d26e0a |
| 226 | 114/1/76/191 | 115/2/76/193 | D235.L410 · I235.L453 | 39a099033e5d |
| 227 | 115/2/77/194 | 117/1/77/195 | D235.L411 · I235.L454 | e9c9524b622d |
| 228 | 117/1/78/196 | 118/3/78/199 | D235.L412 · I235.L455 | 4d15dd7bc554 |
| 229 | 118/3/79/200 | 121/1/79/201 | D235.L413 · I235.L456 | 91abda7689ac |
| 230 | 121/1/80/202 | 122/1/80/203 | D235.L414 · I235.L457 | 1901caa1e2ce |
| 231 | 122/1/81/204 | 123/1/81/205 | D235.L415 · I235.L458 | 7dfe6eaf2d79 |
| 232 | 123/1/82/206 | 124/2/82/208 | D235.L416 · I235.L459 | 7fefdcfed8bf |
| 233 | 124/2/83/209 | 126/1/83/210 | D235.L417 · I235.L460 | d558a87be39c |
| 234 | 126/1/84/211 | 127/1/84/212 | D235.L418 · I235.L461 | 20ee13a64447 |
| 235 | 127/1/85/213 | 128/0/85/213 | D235.L32–35 · I235.L680–683、751 | df384fd19860 |

217 原 G00 次序按 AD217.L189 保留。218 起采用 AD218.L214 的次序。历史档案以固定提交、文件、原路径或规范键、原始签词为主索引。每个新结果只记录本件真实消费的位置及可重开的版本，将已有整窗、逐格数据和第一手签名留在原物。

## 本批技术证据门

将本合同的普通整数结论归属到实际设备，须由 Owner 另授指定构建、PCI 功能及一次同源观察的范围，取得该功能同次配置头布局、槽号、各原字的角色和存在性、64 位搭档或扩展 ROM 的实际偏移与原值，并取得直接消费者使用所归属地址或 ROM 字段的类型、数值和用途原证。

上一自然段是本批唯一实质授权句，单独一物理行。与实际说明宽窗分别按原文、行号、字节及行尾登记。作者以 85 个原门的真实判据比较相同及相邻缺证。重点区分 U182-01/02 的编译归属和类分派、U217-01 的基本头读宽、U222-01 的功能坐标与配置选择、U232-01 的根操作回调、U234-01 的扩展能力头、U235-01 的链路三寄存器。相同证据门保留原号。若实有独立缺证，先签两图后由正式作者具名留首笔，记录实际身份、实例、上海首时、精确授权、证据、重开、阻断作用和两图三案端点及原格，随后实发 D 独立指回。新门为零或一时，作者冻结分别为 128/0/85/213 或 128/0/86/214，最终具名审后另计。

本段为实施说明。真实登记只在另获新令、完成实派及首次 G00 后发生。能力来源、UI 架构、物理映射、资源长度和运行态并非本次离线数值证据所能判定。完整本地 P9 与项目运行保持 NOT_RUN。

## 六件交付、本人回读与停点

目标目录为 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bar-slot-layout-236/。仅在 Owner 恢复、X17 实派和作者首次 G00 后办理。
| 正式文件 | 可从该件单独验证的内容 |
| --- | --- |
| MANIFEST.md | 最后具名。重开 T/A/B/D/E 五件已签原物、签时和实际内容摘要，保存原树和 G00 证据，以及两图原三案。 |
| kernel-pci-bar-slot-layout.md | 解释十三案的布局、偏移、类型、保留位、零值与缺席、合成数及 ROM 字段，逐项指到真实已签的 A、B、D。 |
| facts-and-boundaries.yaml | A 正推，十三案十四边逐格，一案一边列角色、源及终点、进入条件、类型与数值、零或一次及实际依据。 |
| kernel-pci-bar-slot-layout-paths.dot | B 从独立算术重建，箭头及其命名属性可解析。逐边、逐案、三案及全量四数自洽，保留多输入的有序坐标。 |
| deferred-findings.yaml | 213 条本轮前签和 85 门/62 件的直接首笔索引、历史旧签名、当时冻结与审后及本批新门的实际情况。D00-235 为空，R234-01 与 D00-234 均有独立闭词。 |
| evidence.md | 十五槽定义内逐字引文、实际围栏源行和各件 P6，实引文件/窗/注释情况、历史分支差别和启动原句。反查已签图及 D 的实际消费。 |

1. 235 的裁定、检查点与 306 合同同轮发表和 G04。当前五批窗口在此停。Owner 在 X17 原处明确恢复后，X17 再核双方后决、无在途、锁和零业务写者，依工作令另行实派。作者本人建立阅读进度、逐段完整收到 28 项并另次确认末段，再全文核已发 306、同次 AD235（含 I235 全文）及 K235。遇压缩先只读核进度、最后完整原生返回、断点、最新后决，结果单独返回。

2. 首次 G00 由实际作者本人完成。独立读四个固定 ref、执行父及原树、空结果目录、原作者停写，核两 PR 正文及 issue 评论、reviews、行评直至空页、旧评论四字段、原回执与正负标记。G01 核版本、原索引、原图与固定原句，以普通数值建立独立验算。

3. G02 先分别签定 A/B，实有新技术门才据两图签署原始首笔。再签 D，T/E 从已签两图、D 和本件确实使用的原物取数，最后签 M。六件均具规范身份、实际 UUID、可见客户端/档位、UNATTESTED、上海独立签时、范围、证据级别、输入、固定版本和原窗、状态与开放问题。G03 从磁盘成品解析各个原键和 DOT 真属性，按案、边、三案与全量逐项比对，保留 false、0、空集、缺席和存在时的原值。

4. P1 查公开路径和凭据形态及四十位连续十六进制，P2 在真实定义内核原句，P6 分件核可复引数、重核引文与降级数。P7 留待证原门，P8 冻结精确字节。P9 的 1/2/3/4/5/7/8/9/11/13 取实际身份、来源、引文、原分支和命令文字、实名符号、模型及原生用量。6/10/12 据实给外部断言、源码差分与新增常规文件数。P13 取本人原生计数，不据估算补计。阶段 2 限固定文本和普通值，完整本地 P9、项目运行均 NOT_RUN。

5. X17 为唯一发表者，按 63 号 expected-head、force=false 与原回执执行业务。暂态先查原笔效果，恢复按原规定 10/20/40 秒及 Retry-After。G04 逐一对父、旧树和新增目录，活动/固定 Contents 与 API Blob、两 PR 各通道至空页、旧评论四字段及唯一新回执，保留实际原始响应。实际作者另次亲取 G04 才签停笔。X17 此后另派独审，分别签技术、正式结论和各真实文档项，再决定后续五批内进度。

## 分支、启动原引和本席实读

以下两行固定差别各自核 time 对历史 master、直接 master 对历史 master。四格为现行行在新版、旧行在旧版、旧行在新版、现行行在旧版的整行数。
| 源文件 | 现行 / 历史 | 两 Blob | 两原行含尾 SHA | 四格 | 实际行（JSON 转义） |
| --- | --- | --- | --- | --- | --- |
| [mykernel/scripts/options_flags.cmake L41](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L41) | a039d9803ade / e8e60cd19540 | 6019436417ad / 69f129d529fe | L41 cbbe2a0a6613 / L40 c507a180ec1d | 1/1/0/0 | "\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\\n" / "\t-m64 -mcmodel=large -fPIE \\\n" |
| [mykernel/scripts/options_flags.cmake L41](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/scripts/options_flags.cmake#L41) | 265f8a5a04cd / e8e60cd19540 | 6019436417ad / 69f129d529fe | L41 cbbe2a0a6613 / L40 c507a180ec1d | 1/1/0/0 | "\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\\n" / "\t-m64 -mcmodel=large -fPIE \\\n" |
| [mykernel/debug/panic.c L79](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/debug/panic.c#L79) | a039d9803ade / e8e60cd19540 | 2e9d5b195559 / a66882bf491d | L79 fbc05cdd7f27 / L79 274d8814828a | 1/1/0/0 | "\tthis_cpu = smp_processor_id();\n" / "\tthis_cpu = raw_smp_processor_id();\n" |
| [mykernel/debug/panic.c L79](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/debug/panic.c#L79) | 265f8a5a04cd / e8e60cd19540 | 2e9d5b195559 / a66882bf491d | L79 fbc05cdd7f27 / L79 274d8814828a | 1/1/0/0 | "\tthis_cpu = smp_processor_id();\n" / "\tthis_cpu = raw_smp_processor_id();\n" |

> 2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件。不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。

CONV 196/1/0/0 · 35a326e1d050。[agent-workspace/conventions.md L6](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/agent-workspace/conventions.md#L6)

> ## P2 · 引文锚定（每条 [VERIFIED] 的最低要求）

PROTO 61/1/0/0 · face5cd8d85d。[agent-workspace/tasks/00-gpt-task-protocol-v2.md L22](https://github.com/08822407d/MyOS2/blob/5921852b2a59/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L22)

> “GitHub暂态异常不因一次失败直接停工。先核远端是否已写成，再按63号间隔重试，通常首次加三次。保持expected-head/force=false。未知并行写入不覆盖。记录实际重试和回读结果，不能把工具缺失推断成没有仓库权限。”

RETRY 289/1/0/0 · 5b7332ae86e9。[agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md L74](https://github.com/08822407d/MyOS2/blob/5921852b2a59/agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md#L74)

下表为本席 28 项实读，前十六项为正式 MyOS2 规范，采用 MA 1.1-r10.359，共用全文和接收配套及 Mne 局部依指定范围。原次返回序号取本席逐段回执。
| 项 | 固定版与逻辑原件 | 范围 | 全文 / 原段 SHA | 本席完整返回序号 |
| --- | --- | --- | --- | --- |
| 1 | agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md · 5921852b2a59 | L1–610 | 199d80aca4e3 / 199d80aca4e3 | 41/46/51 |
| 2 | agent-workspace/README.md · 5921852b2a59 | L1–52 | 3eacc59b473a / 3eacc59b473a | 51/56 |
| 3 | agent-workspace/conventions.md · 5921852b2a59 | L1–63 | 78cf52c177ed / 78cf52c177ed | 56 |
| 4 | agent-workspace/tasks/00-gpt-task-protocol-v2.md · 5921852b2a59 | L1–117 | 3a38f239f4a8 / 3a38f239f4a8 | 56 |
| 5 | agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md · 5921852b2a59 | L1–108 | 87611ad53e68 / 87611ad53e68 | 56 |
| 6 | agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md · 5921852b2a59 | L1–41 | 9fbdaf9a174b / 9fbdaf9a174b | 56/61 |
| 7 | agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md · 5921852b2a59 | L1–45 | 3c4665950f27 / 3c4665950f27 | 61 |
| 8 | agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md · 5921852b2a59 | L1–79 | a60f26834a71 / a60f26834a71 | 61 |
| 9 | agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md · 5921852b2a59 | L1–68 | 4170527390d2 / 4170527390d2 | 61 |
| 10 | agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md · 5921852b2a59 | L1–58 | e2f8e1ad062d / e2f8e1ad062d | 61 |
| 11 | agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md · 5921852b2a59 | L1–65 | 256e51a561a5 / 256e51a561a5 | 61 |
| 12 | agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md · 5921852b2a59 | L1–68 | 94610f2cbccc / 94610f2cbccc | 61/66 |
| 13 | agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md · 5921852b2a59 | L1–140 | b48ecd092860 / b48ecd092860 | 66 |
| 14 | agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md · 5921852b2a59 | L1–59 | 078c013e797e / 078c013e797e | 66 |
| 15 | agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md · 5921852b2a59 | L1–67 | 15df133f06ce / 15df133f06ce | 66/71 |
| 16 | agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md · 5921852b2a59 | L1–122 | 5663f6a293fe / 5663f6a293fe | 71 |
| 17 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/06-independent-design/49-common-guidance-1.1-r10.359-release.md · 016ab9422da4 | L1–17 | 747381e11a89 / 747381e11a89 | 71 |
| 18 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/04-pack.md · 590e4eb16508 | L1–35 | d93ef66c34dc / d93ef66c34dc | 71/76 |
| 19 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/05-distribution.md · 590e4eb16508 | L1–33 | 2895ff5b585b / 2895ff5b585b | 76 |
| 20 | current/behavior-guidance-entry.md · b234c6c91a2e | L1–49 | b6f90a7ded46 / b6f90a7ded46 | 76 |
| 21 | agent-guidance/model-registry.md · b234c6c91a2e | L1–94 | d028276fd654 / d028276fd654 | 76/81 |
| 22 | README.md · 273f02080353 | L1–44 | 6470d9888f7e / 6470d9888f7e | 81 |
| 23 | commands/receive-mnemosyne-handoff.md · 273f02080353 | L1–86 | 27c9c8ae49f3 / 27c9c8ae49f3 | 81 |
| 24 | current/human-approved-spec.md · 273f02080353 | L186–205 | 6565dda20b88 / 2bdde7d5727a | 81 |
| 25 | notes/registries/project-research-display-name-registry-v0.1.md · 273f02080353 | L445–595 | 44623fc0b5cd / cac638b16b60 | 81/86 |
| 26 | 07-review-kit.tar.gz!README.md · 590e4eb16508 | L1–19 | 2022395d8ee4 / 2022395d8ee4 | 86 |
| 27 | 07-review-kit.tar.gz!archive/agent-guidance/norm-candidates/README.md · 590e4eb16508 | L1–94 | 8a04c2610fe0 / 8a04c2610fe0 | 86 |
| 28 | 07-review-kit.tar.gz!FULL-RULES.md · 590e4eb16508 | L1–572 | c875594cc212 / c875594cc212 | 86/91/96/101 |

十三段均完整返回并在下一次调用确认。末段序号 101，另次确认 106，本席读账短12 703a2a745e5b。同轮固定三件与本批独审原件另按各自全窗重取。

| 原件 | 实际完整返回窗 | 本席原生序号 | 原窗含尾 SHA |
| --- | --- | --- | --- |
| C305 | L1–300 | 128 | d355923eca43 |
| C305 | L301–576 | 133 | 98d00404e75d |
| AD234 | L1–376 | 138 | 4650934a2918 |
| AD234 | L377–684 | 143 | e9ddcf791cb2 |
| AD234 | L685–872 | 148 | f41b8b362386 |
| K234 | L1–185 | 148 | c25a617ea3b8 |
| I235 | L1–322 | 155 | 9d047512795c |
| I235 | L323–540 | 174 | 259e30add3ea |
| I235 | L541–751 | 179 | bd82e89648b3 |

P13 设计签署前的本人原生计数事件 368，UTC 2026-12-26T05:50:19.491Z，事件原行含尾短12 50e11e391245。下列五数依次为输入、其中缓存、输出、其中推理及总计。

累计 5895069 / 5521449 / 32545 / 6554 / 5927614。最近一笔 170897 / 165339 / 469 / 286 / 171366。本席此前已见单次最高输入 238306，事件窗口 258400。

本合同止于后继设计。第 236 批恢复需 Owner 在 X17 原处另令。

设计签署　MYOS2-LEAD-002-CODEX-DESIGN-236　01a2b0d9-1116-7cc0-8aa2-84b631a5adb6　gpt-6.2-astra / max　UNATTESTED　2026-12-26T13:50:25.009173+08:00（上海）。
