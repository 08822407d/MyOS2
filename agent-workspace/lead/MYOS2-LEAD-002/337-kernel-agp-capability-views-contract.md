---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-AGP-CAPABILITY-VIEWS-267
record_type: kernel_agp_capability_views_contract
produced_by: gpt-6.2-astra
evidence_class: 固定 AGP 声明、独立普通值及本版已采纳原件
signed_by: MYOS2-LEAD-002-CODEX-DESIGN-267
designer_task_id: 01a2d035-d625-7f21-ab7e-6ad42c69be73
designer_turn_id: 01a2d035-d9d6-7670-89d1-7d32d92593e5
model_per_owner: gpt-6.2-astra / max
client_model: gpt-6.2-astra
client_reasoning_effort: max
backend_attestation: UNATTESTED
date: '2027-01-01'
date_timezone: Asia/Shanghai
status: final
phase: 2
batch: 267
contract_number: 337
base_snapshot: time
source_pin_short12: a039d9803ade
exec_parent_short12: 21354341682b
previous_release_short12: e8705ca5b9a1
owner_order_turn: 01a2cd1e-1ecf-7280-bfc2-ca857dae1d3e
owner_continuation_turn: 01a2cf01-c299-7161-82eb-86ebf709cc2b
coordinator_task_id: 01a2c207-c44a-7520-aa66-b4001b613d0c
execution_status: READY_FOR_DISPATCH
author_assignment: UNASSIGNED
independent_review_assignment: UNASSIGNED
first_G00: NOT_TAKEN
first_item: NOT_STARTED
result_directory_state: NOT_CREATED
business_writers: []
future_sole_publisher: MYOS2-A-X19
release_boundary: IN_WINDOW
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md L1–610 199d80aca4e3
- agent-workspace/README.md L1–52 3eacc59b473a
- agent-workspace/conventions.md L1–63 78cf52c177ed
- agent-workspace/tasks/00-gpt-task-protocol-v2.md L1–117 3a38f239f4a8
- agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md L1–108 87611ad53e68
- agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md L1–41 9fbdaf9a174b
- agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md L1–45 3c4665950f27
- agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md L1–79 a60f26834a71
- agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md L1–68 4170527390d2
- agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md L1–58 e2f8e1ad062d
- agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md L1–65 256e51a561a5
- agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md L1–68 94610f2cbccc
- agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md L1–140 b48ecd092860
- agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md L1–59 078c013e797e
- agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md L1–67 15df133f06ce
- agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md L1–122 5663f6a293fe
- Meta-Agent @ 016ab9422da4 / reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/06-independent-design/49-common-guidance-1.1-r10.359-release.md L1–17 747381e11a89
- Meta-Agent @ 590e4eb16508 / reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/04-pack.md L1–35
  d93ef66c34dc
- Meta-Agent @ 590e4eb16508 / reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/05-distribution.md
  L1–33 2895ff5b585b
- Meta-Agent @ b234c6c91a2e / current/behavior-guidance-entry.md L1–49 b6f90a7ded46
- Meta-Agent @ b234c6c91a2e / agent-guidance/model-registry.md L1–94 d028276fd654
- Mnemosyne @ 273f02080353 / README.md L1–44 6470d9888f7e
- Mnemosyne @ 273f02080353 / commands/receive-mnemosyne-handoff.md L1–86 27c9c8ae49f3
- Mnemosyne @ 273f02080353 / current/human-approved-spec.md L186–205 6565dda20b88
- Mnemosyne @ 273f02080353 / notes/registries/project-research-display-name-registry-v0.1.md L445–595 44623fc0b5cd
- review-kit/README.md L1–19 2022395d8ee4
- review-kit/archive/agent-guidance/norm-candidates/README.md L1–94 8a04c2610fe0
- review-kit/FULL-RULES.md L1–572 c875594cc212
- mykernel/include/uapi/asm-generic/pci_regs.h @ a039d9803ade 2b63a298f700
- agent-workspace/lead/MYOS2-LEAD-002/336-kernel-mbr-partition-records-contract.md @ e8705ca5b9a1 14ea2818b71f
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-X86-BOOT-IMAGE-FIELDS-265-review.md @ e8705ca5b9a1 c76c5235c607
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2027-01-01-x86-boot-image-fields265-reviewed-mbr-partition-records266.md @ e8705ca5b9a1 f0d7032f851b
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mbr-partition-records-266/MANIFEST.md @ 21354341682b d640ce6ddcf6
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mbr-partition-records-266/kernel-mbr-partition-records.md @ 21354341682b abcdf0e993cc
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mbr-partition-records-266/facts-and-boundaries.yaml @ 21354341682b 69168763b4aa
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mbr-partition-records-266/kernel-mbr-partition-records-paths.dot @ 21354341682b 37847e511db7
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mbr-partition-records-266/deferred-findings.yaml @ 21354341682b 4584734aa58a
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mbr-partition-records-266/evidence.md @ 21354341682b 585d3028c55c
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-LINK-POWER-FIELDS-245-review.md @ e8705ca5b9a1 f88f3eb4f472
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-LTR-L12-THRESHOLDS-246-review.md @ e8705ca5b9a1 16f124b6f74c
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-DIRECTORY-TIME-FIELDS-247-review.md @ e8705ca5b9a1 45db09bc585a
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-SRIOV-VF-GEOMETRY-250-review.md @ 6a02edaf7832 a5c6376db0f9
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-IDENTIFY-CHS-ROUTING-260-review.md @ 6a02edaf7832 13a54f20645f
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-EDD-BOOT-DISK-FIELDS-263-review.md @ 6a02edaf7832 2534fdf27946
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173-review.md @ 6a02edaf7832 99f271467166
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-power-fields-245/deferred-findings.yaml @ 65de55f7a5ef 7c0c9c2ff009
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-ltr-l12-thresholds-246/deferred-findings.yaml @ ac55374e0122 8bf078e0201b
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-gpt-entry-extents-251/deferred-findings.yaml @ da8485a61841 b8afb50f102a
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-bpb-geometry-252/deferred-findings.yaml @ 89d77ef909b3 77ab9b1e12d5
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bridge-bus-numbers-253/deferred-findings.yaml @ fdcd684858e9 9bc347a59e16
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-sriov-vf-geometry-250/deferred-findings.yaml @ c5c307125ad0 ed62a2b04864
- agent-workspace/lead/MYOS2-LEAD-002/335-kernel-x86-boot-image-fields-contract.md @ 6a02edaf7832 d9ae2208a9fd
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-x86-boot-image-fields-265/facts-and-boundaries.yaml @ c5c307125ad0 4e68d45f2f6c
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-x86-boot-image-fields-265/kernel-x86-boot-image-fields-paths.dot @ c5c307125ad0 11343c6f5955
- agent-workspace/lead/MYOS2-LEAD-002/244-kernel-packed-bcd-contract.md @ e8705ca5b9a1 731623176fe8
- agent-workspace/lead/MYOS2-LEAD-002/287-kernel-pci-header-fields-contract.md @ e8705ca5b9a1 71b935743999
- agent-workspace/lead/MYOS2-LEAD-002/305-kernel-pcie-link-speed-width-contract.md @ e8705ca5b9a1 2ce5e441d3dc
- agent-workspace/lead/MYOS2-LEAD-002/324-kernel-pcix-read-split-limits-contract.md @ e8705ca5b9a1 4d61c59bb5d3
- agent-workspace/lead/MYOS2-LEAD-002/328-kernel-pcie-link-target-speed-contract.md @ e8705ca5b9a1 5b876a84c6de
- mykernel/scripts/options_flags.cmake 和 mykernel/debug/panic.c，实际三版文字观察位置见正文
- 同发 266 裁定中具名独审，内层原件 L1–626 d035ed49d8ab
open_questions:
- R255-02
- R258-03
- R262-03
- R265-01
- R265-02
- R265-03
- R266-01
- R266-02
- R266-03
- R266-04
- R266-05
- 本路径的编译采用、同次实采、硬件实际速率及后续消费者均待另准原证。
---

# 第 267 批　传统 PCI AGP 能力记录的状态与控制对照

给定一条合成能力记录，显示状态位宣告的支持集合、控制位所载的选择，以及两集合共同、仅状态、仅控制的部分。对请求队列分别展示状态编码及其数量、控制原码；控制字的 AGP 位单列。本合同用于读懂配置记录。证据限于声明和普通值。

在固定 lead e8705ca5b9a1 的 272 份直接命名合同内核过 PCI_AGP_STATUS_RQ_MASK、PCI_AGP_COMMAND_RATE 和 PCI_CAP_ID_AGP，均未见消费。244 号给压缩 BCD 数值，287 号给配置头和空间长度，305/328 号分别给 PCIe 链路速率、目标速率及支持集合，324 号给 PCI-X 读和拆分上限。本题消费传统 AGP ID 02 的专用状态/控制定义。在此模型中 0E 是 AGP Target PCI-PCI bridge，10 是 PCI Express，两者走其他 ID 路径。新批发布状态 READY_FOR_DISPATCH，实际作者与独审均未派，首 G00 未取。

## 两份独立输入

z 表示本题合成记录的起点。相对窗用十六进制半开区间，普通标量无符号，字节八位，B 侧按题给的小端顺序取值。A 的五个标量是材料键。i、n、h 分别来自 I:u8@[00,01)、N:u8@[01,02)、H:u16@[02,04)，s、c 的整叶分别为 S:u32@[04,08)、C:u32@[08,0C)。头记录长 4，专项记录总长 12；两字节 flags 的低字节与高字节分别与 VERSION、RFU 重叠。每侧只从本侧行供值，M 案只在本侧复制指定 W 行再作唯一覆盖。横线表示此案只选头部；“缺”表示本来选定的输入无值。

| 案 | 选定 | A 依次 I N H S C | B 依次从 z+00 的升址字节 |
| --- | --- | --- | --- |
| H01 | 头 | `01 34 A521 — —` | `01 34 21 A5` |
| H03 | 全 | `0E 34 A521 FFFFFFFF 12345678` | `0E 34 21 A5 / FF FF FF FF / 78 56 34 12` |
| H05 | 头 | `10 34 A521 — —` | `10 34 21 A5` |
| W01 | 全 | `02 00 0000 00000000 00000000` | `02 00 00 00 / 00 00 00 00 / 00 00 00 00` |
| W02 | 全 | `02 5C A521 125A0225 12A00313` | `02 5C 21 A5 / 25 02 5A 12 / 13 03 A0 12` |
| W03 | 全 | `02 34 7E3A FF000102 FF000034` | `02 34 3A 7E / 02 01 00 FF / 34 00 00 FF` |
| W04 | 全 | `02 FC 0030 01000237 00000334` | `02 FC 30 00 / 37 02 00 01 / 34 03 00 00` |
| W05 | 全 | `02 00 0010 80000000 00000100` | `02 00 10 00 / 00 00 00 80 / 00 01 00 00` |
| M01 | 全 | A.W02，缺 `I` | B.W02，缺 `+00` |
| M02 | 全 | A.W02，缺 `S` | B.W02，缺 `+06` |
| M03 | 全 | A.W01，缺 `C` | B.W01，缺 `+0B` |
| M04 | 全 | A.W02，缺 `H` | B.W02，缺 `+03` |

## 格、取序与坐标

头案选四格 i,n,h,g，全案按下表顺序选十八格。有型 V 触发一次 STATIC_DISPLAY，包括零、假与全零元组。实访原叶缺记 D；上游格为空记 P；守卫 g 为有型假而止记 G。D/P/G 均无展示。若 g 已空，门控格立即记 P，向上保留最终根。每个专项格先独立访问 g，再访本行依赖；g 以外的依赖固定按书写次序，首缺/空即停。p 只展示控制字位。

| 格 | 返回类型、依赖和算法 | 本格主坐标 |
| --- | --- | --- |
| i | u8，按本侧 I 或 +00 取能力 ID | [00,01) |
| n | u8，按本侧 N 或 +01 取 next，原值直接展示 | [01,02) |
| h | u16，A 访 H；B 依次 +02、+03 | [02,04) |
| g | bool，访 i，求 i 等于 02。每个非 02 值均为有型假 | [00,01) |
| v | (u8,u8,u8)，访 g,h。低字节 v0 与其高低半字节构成 (v0,v0>>4,v0&0F)。高低半字节照原值展示 | 投影 [02,03)，取数 h[02,04) |
| u | u8，访 g,h。取高字节 RFU 原值 | 投影 [03,04)，取数 h[02,04) |
| s | u32，访 g 后取 A.S 或 B.+04,+05,+06,+07 | [04,08) |
| x | u8，访 g,s，取 (s>>24)&FF | 投影 [07,08)，上游 [04,08) |
| m | u16，访 g,x，状态队列数量为 u16(x)+1 | [07,08) |
| rs | u8，访 g,s，s&7，权重 1/2/4 分别表示 1x/2x/4x | 投影 [04,05)，上游 [04,08) |
| fs | u8，访 g,s。原掩码 0010/0020/0200 分别映为权 1/2/4（FW/64BIT/SBA） | 投影 [04,06)，上游 [04,08) |
| c | u32，访 g 后取 A.C 或 B.+08,+09,+0A,+0B | [08,0C) |
| y | u8，访 g,c，取 (c>>24)&FF，保留控制 RQ 原码 | 投影 [0B,0C)，上游 [08,0C) |
| rc | u8，访 g,c，c&7，三个 Use rate 位各自显示 | 投影 [08,09)，上游 [08,0C) |
| fc | u8，访 g,c。Force FW、Allow 64 位地址、SBA enabled 分别映为权 1/2/4 | 投影 [08,0A)，上游 [08,0C) |
| p | bool，访 g,c，求 (c & 0100) 非零；其唯一数据来源为控制字 | 投影 [09,0A)，上游 [08,0C) |
| dR | (u8,u8,u8)，访 g,rs,rc，依次为两侧同置、仅状态、仅控制三个速率码 | [04,05) 和 [08,09) |
| dF | (u8,u8,u8)，访 g,fs,fc，以同样顺序逐特性归类 | [04,06) 和 [08,0A) |

A 每个原叶一次提供全标量，箭头从叶或上游格指向消费格。B 从低地址到高地址逐字节实访，完整时取 b₀+256b₁+…；箭头从消费格指向字节或上游格。A 以掩码取位，B 可分别用整除/取余取位。A 三码为 (a&b, a&((~b)&7), b&((~a)&7))；B 独立遍历权 1、2、4，检两位并累入各槽。每格对同一直接输入只访一次。两侧分别保留候选、原顺序、实访（含访缺、访空、访假守卫）、未访后缀、立即因、最终叶、实际箭头方向及物理行。B 首缺后保留已取前缀。头案根本未选择的 14 格不计入分母。

版本注释写 BCD，故将 3A 展示为原字节与半字节 (3,A)，不赋十进制小版本。状态 RQ 注释明确为数量减一，原码 00、FF 分别应得到 1、256；控制 RQ 的原注只称主方最大请求数，保留原码。多速率位逐位展示；速率码 3 是 1x、2x 同置。特性码 6 是原掩码 0020、0200 同置。寄存器值、集合对照、设备实际启用/协商、驱动包含/使用路径各自有独立证据边界。

## 期望值和可复算分母

| W 案 | v 原字节及两半 / u（十六进制） | x / m（十进制） / y | rs,rc → dR | fs,fc → dF | p |
| --- | --- | --- | --- | --- | --- |
| W01 | 00:(0,0) / 00 | 00 / 1 / 00 | 0,0 → (0,0,0) | 0,0 → (0,0,0) | 假 |
| W02 | 21:(2,1) / A5 | 12 / 19 / 12 | 5,3 → (1,4,2) | 6,5 → (4,2,1) | 真 |
| W03 | 3A:(3,A) / 7E | FF / 256 / FF | 2,4 → (0,2,4) | 0,3 → (0,0,3) | 假 |
| W04 | 30:(3,0) / 00 | 01 / 2 / 00 | 7,4 → (4,3,0) | 7,7 → (7,0,0) | 真 |
| W05 | 10:(1,0) / 00 | 80 / 129 / 00 | 0,0 → (0,0,0) | 0,0 → (0,0,0) | 真 |

### 逐案结果与停止点

| 案 | 单侧 格/V/D/P/G/空/事件 | 实边 A/B | 可检停止点 |
| --- | --- | --- | --- |
| H01 | 4/4/0/0/0/0/4 | 4/5 | PM 邻项，四头格，g 为假 |
| H03 | 18/4/0/0/14/14/4 | 18/19 | 0E 桥 ID，14 个专项格各遇 g=false，后八字节未访 |
| H05 | 4/4/0/0/0/0/4 | 4/5 | PCIe ID 10，g 为假 |
| W01 | 18/18/0/0/0/0/18 | 34/41 | 全零字与有型假，m=1 |
| W02 | 18/18/0/0/0/0/18 | 34/41 | 两个速率可同时被选，特性两侧各有独有位 |
| W03 | 18/18/0/0/0/0/18 | 34/41 | 状态 RQ FF 得 256；状态 0100 不决定 p |
| W04 | 18/18/0/0/0/0/18 | 34/41 | 三种支持位与单选控制位同读 |
| W05 | 18/18/0/0/0/0/18 | 34/41 | p 为真而两个速率码均为有型零 |
| M01 | 18/2/1/15/0/16/2 | 18/19 | i 原缺；g 访 i 空，14 专项各访 g 空；n,h 仍有型 |
| M02 | 18/11/1/6/0/7/11 | 32/38 | s 为原缺，x,m,rs,fs 传播；dR,dF 各停于第一输入 |
| M03 | 18/11/1/6/0/7/11 | 34/41 | c 为原缺，y,rc,fc,p 传播；dR,dF 先取有型零 rs,fs，再访空 rc,fc |
| M04 | 18/15/1/2/0/3/15 | 34/41 | h 原缺，v,u 均访 h 空；s、c 与两个对照仍完整 |

M01 的最终根为 A.I、B.+00。M02 是 A.S 整叶缺，B 先取 25、02，再在 +06 首缺、+07 未访。M03 是 A.C 整叶缺，B 先取 00、00、00，+0B 首缺；两种 d 格取得的第一个零仍是有型值。M04 是 A.H 整叶缺，B 在 +02 先取 21、+03 后缺；即便 v 只投影低字节，本题两格都消费已空的 h。每个直接根和上游传播另指实际底案行及其覆盖行。

### 分组、全体与指定样

| 范围 | 单侧 格/V/D/P/G/空/事件 | A/B 实边 |
| --- | --- | --- |
| 头部/守卫 H | 26/12/0/0/14/14/12 | 26/29 |
| 完整 W | 90/90/0/0/0/0/90 | 170/205 |
| 缺值 M | 72/39/4/29/0/33/39 | 118/139 |
| 全体 | 188/141/4/29/14/47/141 | 314/373 |
| 指定样 H03、W03、M02、M03 | 72/44/2/12/14/28/44 | 118/139 |

两图各 188/141/47/141，即全体 376/282/94/282，188 对，A/B 共 687 条实边；指定样各 72/44/28/44、合计 144/88/56/88。全体 A 原叶/上游 52/262，B 字节/上游 111/262。按列 i,n,h,g 各 12 格，有型 11/12/11/11；其余十四列各 10 格，dR、dF 各有型 6，其余十二列各 7。样本含一案 AGP3 假守卫、一案原码 FF、两个先缺/后缺的交叉对照。重算原型、有型假、有型零、各元组的分量、首缺/空、未访与事件；有型格和多分量元组均各计一次展示。

## 定义引文、固定版本与探针

P 为 mykernel/include/uapi/asm-generic/pci_regs.h。源文件全件 61841/1136/0/2973/2b63a298f700，固定 Git Blob c94ea649681d。Q01–Q12 各取定义内连续 1–5 原行，保留原 TAB 和末 LF。每槽配 path::symbol、命题、含该符号的固定 GitHub 行锚、原字节围栏及实际消费格。L266 是段标题，仅作导航。

| 槽 | P::实际定义 | 消费 | 固定定义窗与含尾五数 |
| --- | --- | --- | --- |
| Q01 | PCI_CAP_LIST_ID、PCI_CAP_ID_PM、PCI_CAP_ID_AGP | i 的位置与 01/02 的分类，H01 和各 W/M | [L209–211 [9420,9584) 164/3/0/12/0e7d5d880b9b](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L209-L211) |
| Q02 | PCI_CAP_ID_AGP3、PCI_CAP_ID_EXP | H03、H05 的 0E、10 身份，g 为假 | [L223–225 [10232,10397) 165/3/0/10/3bf09e3955f9](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L223-L225) |
| Q03 | PCI_CAP_LIST_NEXT、PCI_CAP_FLAGS、PCI_CAP_SIZEOF | n、h 的坐标及四字节通用头 | [L231–233 [10657,10814) 157/3/0/10/f092f0f5f567](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L231-L233) |
| Q04 | PCI_AGP_VERSION、PCI_AGP_RFU | v、u 所投影的两字节与 BCD 注 | [L268–269 [12605,12713) 108/2/0/8/43cf79442186](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L268-L269) |
| Q05 | PCI_AGP_STATUS、PCI_AGP_STATUS_RQ_MASK | s、x、m 的位置、掩码和数量减一的源注 | [L270–271 [12713,12843) 130/2/0/7/3559f97b75df](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L270-L271) |
| Q06 | PCI_AGP_STATUS_SBA、PCI_AGP_STATUS_64BIT、PCI_AGP_STATUS_FW | fs 与 dF 中状态侧三位 | [L272–274 [12843,13051) 208/3/0/9/95d310e1a538](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L272-L274) |
| Q07 | PCI_AGP_STATUS_RATE4、PCI_AGP_STATUS_RATE2、PCI_AGP_STATUS_RATE1 | rs 和 dR 中支持位 | [L275–277 [13051,13264) 213/3/0/9/68657392857f](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L275-L277) |
| Q08 | PCI_AGP_COMMAND、PCI_AGP_COMMAND_RQ_MASK | c、y 的位置、掩码和控制 RQ 原注 | [L278–279 [13264,13402) 138/2/0/5/7eb54f3246c5](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L278-L279) |
| Q09 | PCI_AGP_COMMAND_SBA、PCI_AGP_COMMAND_AGP | fc 中 SBA 与 p 的独立来源 | [L280–281 [13402,13553) 151/2/0/6/5bf4763e73d0](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L280-L281) |
| Q10 | PCI_AGP_COMMAND_64BIT、PCI_AGP_COMMAND_FW | fc 与 dF 中另外两位 | [L282–283 [13553,13696) 143/2/0/6/0c26b816f876](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L282-L283) |
| Q11 | PCI_AGP_COMMAND_RATE4、PCI_AGP_COMMAND_RATE2、PCI_AGP_COMMAND_RATE1 | rc 和 dR 中控制速率三位 | [L284–286 [13696,13867) 171/3/0/9/2ec52f1f2109](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L284-L286) |
| Q12 | PCI_AGP_SIZEOF | 专项总长 12 及 c 的右端 | [L287–287 [13867,13895) 28/1/0/3/3f1be84959d5](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h#L287) |

CF = mykernel/scripts/options_flags.cmake；PN = mykernel/debug/panic.c。下表逐 ref 解析提交对象及树项；活动跟踪 master 和历史本地 master 各自按全名核。两探针只读文字。

| 完整 ref 与提交 | P Blob | CF Blob、文字观察位置 | PN Blob、文字观察位置 |
| --- | --- | --- | --- |
| refs/remotes/origin/time @ a039d9803ade | c94ea649681d | 6019436417ad [L41](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L41) -m64 -mcmodel=kernel -fno-pie -fno-pic · cbbe2a0a6613 | 2e9d5b195559 [L79](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/debug/panic.c#L79) this_cpu = smp_processor_id(); · fbc05cdd7f27 |
| refs/remotes/origin/master @ 265f8a5a04cd | c94ea649681d | 6019436417ad [L41](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/scripts/options_flags.cmake#L41) -m64 -mcmodel=kernel -fno-pie -fno-pic · cbbe2a0a6613 | 2e9d5b195559 [L79](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/debug/panic.c#L79) this_cpu = smp_processor_id(); · fbc05cdd7f27 |
| refs/heads/master @ e8e60cd19540 | c94ea649681d | 69f129d529fe [L40](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/scripts/options_flags.cmake#L40) -m64 -mcmodel=large -fPIE · c507a180ec1d；[L41](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/scripts/options_flags.cmake#L41) -ffreestanding -nostartfiles · 194af5c04f16 | a66882bf491d [L79](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/debug/panic.c#L79) this_cpu = raw_smp_processor_id(); · 274d8814828a |

## 266 裁定、十一项补证与判闭

按 336 合同，266 作者固封为 188 已闭文书、12 开放文书、113 技术待证，合计 313。作者的 D00 候选为空数组，技术候选为 null。独审 MYOS2-LEAD-002-CODEX-REVIEW-266（实例 01a2d01d-7764-7802-a04a-ec1ad700b78e，原生轮 01a2d01d-7fc0-7343-bda0-d2e361220a60）裁技术 PASS_BOUNDED_SOURCE_MODEL，正式 RETURN_DOCUMENTATION，NO_NEW_GATE。X19 已逐项采纳。R263-08、R264-01、R264-03、R265-04、R265-05、R265-06 本版新闭。D00-263、D00-264 全员已闭。裁后 194/11/113/318 为 267 开账。六项原签在 I266 L449、451、453、462–464，组在 L229–230、488–489。267 作者只交补证，后续独审逐项作本期裁定。

M/T/A/B/D/E 指本批上一期已发的六件，版本和文件名见下表。I266 指原独审正文自首行起计的坐标，逐字嵌在本轮同发裁定内；外层文本有另行编号。AD265 则按已经发表的 265 外层裁定行号计。文书首诊、后期保全、作者候选与采纳各记原签和时点。

### R255-02　八期原返与原签

D.L379.stage_rows 是 236–243 八期各自 FIRST/D/T/E/M 的 40 笔。原签时缺 32 笔；56 原件来自后期补取。244.FIRST 的 104/86/18/86 为另一笔合并返回。逐阶段对原人、实例、轮、签时及精度、原生序/物理行/UTC/行短签、样本和规范/含尾签，给固定时期实际可重开的原物；缺项保留 null 和已查版本/键。逐笔同期证据齐才判本项闭，后期回看另记。I266 L104、419。

### R258-03　D00 历期成员表

D.L380 中 17 组 171 版有 29 笔逐员 JSON、142 笔原栏文字；87 版 native_as_written 为空。另有 19 个首诊版本。用每版的原表头、原行、成员全集/各布尔、实签人/实例/轮、时间精度、两签、前版与本版键对齐。保留文字原列的表达，不明的成员值留空。AD263.L107 是原人和轮，L734 是成员，L814 是签。旧散文另核 AD245.L225、AD246.L279/287、AD247.L127/131/297–301，264、265、266 逐版分别收。空组 248、259 保持 EMPTY，各版逐员实证和原签齐全才闭。I266 L106、128、425。

### R262-03　250 当期作者候选

D.L381 给出 250 六件逐行检索及五期已定位空数组。本席复搜全部六件，M/D/E/A/B/T 命中行数为 4/38/13/3/3/4。D245.L31、D246.L41、D251.L459、D252.L404、D253.L1461 各自确为当期空数组。250 对照 D250.L740 为相邻资料，L2609 是作者签时，AD250.L642 是事后组判。本期要找同批作者冻结的候选根、原字段和值及时间；无可定位的同期原物就留该项开放。I266 L108、128、436。

### R265-01　阶段全集、格数与签署人

D.L385.corrected_schedule 的集合应以 236–263 五阶段、264 的 D/T/E/M、265 的 D/T/E/M 分层。逐层阶段数/总格/期内去重格/可定位/合并/缺返为 140/13340/2668/99/1/40、144/13628/2740/103/1/40、148/13948/2820/107/1/40。148 笔中 30 笔缺原人或实例，135 笔缺原生轮，含 94 笔标 LOCATED_PUBLIC，其中 245.D 三字段均空。分别回开原人、原轮、当时证物和签名，补可得字段，空值不继承后期保全人。266 D/T/E/M 各为 62 个指定格，加入后为 152/14196/2882/111/1/40，由 I266.L246–249 和各作者原签验算。A、B、COMPARE、M_FINAL 单列。原阶段成员、实数、身份及其缺口逐笔满足原合同才闭。I266 L116、132、459。

### R265-02　文书首次诊断

D.L386 首诊仅列四个点名例，D.L393–394 的全体历史限定 ID 为 194+6=200。保留每项原诊断原句、首证版本、原人/实例/轮、原签及时间精度、后来版本和接续签。AD260.L100/946–948 的三笔上海 2026-12-29 分别为 20:23:56.416467、20:34:39.721188、20:36:34.466012。AD173.L63/244–246 的 MYOS2-A-X14b 与 2026-12-01 仅具日精度，实例或轮未载则据实留空。AD263.L107/784–792 的九笔首签均有六位小数，逐一落入各自 first_precision；D266.L393 所存后期签独存。五个 R266 新首退从 I266.L136–144、465–469 另列，共 205 个文书 ID。每成员复开首写物和可核精度，四笔例证不覆盖其余成员。I266 L118、132、460。

### R265-03　两侧原登记的真实范围

D.L387 保存的两侧 38 案、350 格，顺含上游展开的实际底表供值共 649 次。A 190 次，B 459 次。原登记各十个窗均截在头六行，落在窗外的 line、byte_window、line_five、consumption 要实引。下面给出二十个完整窗。A 首条 L33–46 才载消费，B 从 L34–47。用这些原登记另连 C335 的行头 L172、183、195、197 以及每个供值的独立 A/B 底数、覆盖、未给值和坐标。逐格保持 38/350/649，全部登记及内层真实字段可达才闭。I266 L120、461。

### R266-01　证据中每次 B 字节终点

E.L24 的 B 输入范围为 L1–35、277–421、422–725。E.L36–180 的 145 对实际消费 B.L36–276 的 241 个叶，原字节 [14105,100200)。首个 E.L36 → B.L36，末个叶见 E.L179 → B.L276。为每次实访列 PAIR、格键、顺序、端点键、节点行、真实箭头行、字节终点行、原默认/覆盖、半开字节窗和含尾五数，并证明恰好覆盖 241 次。未访端点只列候选，分开 B 头、结果、实边。E 的每个实际消费直接入表且双向能回到原物才闭。I266 L136、162、465。

### R266-02　MANIFEST 引文窗末端

M.L24 的十二个 formal proof quotation 登记按四行定长，九个未到闭围栏，六个未读完原 C 行。E 的十二个引文本身与固定源均合。逐个以实际标签、开围栏、完整原文和闭围栏为窗，保留 TAB、LF 与源五数。下表逐槽给原登记和正窗。十二个源命题、所引 C 行、完整 E 窗和本期 M 勘误全部可独立对字节才闭。I266 L138、149–160、162、466。

### R266-03　T04 的两种直接缺值

T.L34 的“表尾高字节缺失”只适用于 B。A 缺整块 signature[1FE,200)，B 在 1FE 先取有型 55，再在 1FF 首缺；两侧 t 的直接缺向 c 传播，另有 36 个有型格。按 C336.L165/178、A.L76/228/229、B.L106/107/319/320 和 L511–513 的实际终点与箭头、T.L49/65、E.L78/79 和 I266.L610 的补签逐一核两类根、末根、先后及剩余格。固定旧文不改，本期在 T 与 D 明列两侧原句和勘误、E 收双向证位才闭。I266 L140、162、467、610。

### R266-04　开工 P2 题名的原字节

PR.L22 的左方括号是单字节 5B。M.L29/L65 实存 5C 75 30 30 35 62，JSON 解码才能见括号。以 C336.L478、484–486 以及开工的真实协议 Blob 对齐原题名、含行尾证位及用途。267 的 M 内只放一份原样逐字单行，其他索引引用该行。原样引文可从 M 直接逐字取得，P6 也须在六件原字节上结账。两处旧事实和本期原样题名分别取证才闭。I266 L142、162、468。

### R266-05　三个历史统计原行

D.L399.period_265.adopted_original、L402.through_265_graph_88_numbers.source、L404.declared_field_order_number.original 的旧窗原字节可核，但所指语义分别为外层题头、空行及阶段账、单 LF。本期逐键保留旧窗并另存 AD265 的真实统计窗（下表）。裁后数、图全量/样本和尚待技术首序分别从原句复算，原值、源键、行和语义四者均对齐才闭。I266 L144、162、469。

下列登记以原件物理行和半开字节表示。五数依次为字节、LF、CR、TAB、原字节 SHA-256 短十二。分母按实际消费；下期公开稿可按同 Blob/窗只登记一次，每个消费键引用该条。

| 265 侧与登记次序 | 旧行 | 完整登记，含实际消费 |
| --- | --- | --- |
| A01 | 23–28 | [L23–46 [698,1145) 447/24/0/0/ba76684936a9](https://github.com/08822407d/MyOS2/blob/c5c307125ad0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-x86-boot-image-fields-265/facts-and-boundaries.yaml#L23-L46) |
| A02 | 47–52 | [L47–70 [1145,1585) 440/24/0/0/e7854524c494](https://github.com/08822407d/MyOS2/blob/c5c307125ad0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-x86-boot-image-fields-265/facts-and-boundaries.yaml#L47-L70) |
| A03 | 71–76 | [L71–94 [1585,2029) 444/24/0/0/e98c9b127e07](https://github.com/08822407d/MyOS2/blob/c5c307125ad0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-x86-boot-image-fields-265/facts-and-boundaries.yaml#L71-L94) |
| A04 | 95–100 | [L95–118 [2029,2481) 452/24/0/0/0763a7cabd91](https://github.com/08822407d/MyOS2/blob/c5c307125ad0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-x86-boot-image-fields-265/facts-and-boundaries.yaml#L95-L118) |
| A05 | 119–124 | [L119–142 [2481,2931) 450/24/0/0/11638c7ff5f9](https://github.com/08822407d/MyOS2/blob/c5c307125ad0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-x86-boot-image-fields-265/facts-and-boundaries.yaml#L119-L142) |
| A06 | 143–148 | [L143–166 [2931,3379) 448/24/0/0/61468dfc2e70](https://github.com/08822407d/MyOS2/blob/c5c307125ad0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-x86-boot-image-fields-265/facts-and-boundaries.yaml#L143-L166) |
| A07 | 167–172 | [L167–190 [3379,3836) 457/24/0/0/262a0e5ac623](https://github.com/08822407d/MyOS2/blob/c5c307125ad0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-x86-boot-image-fields-265/facts-and-boundaries.yaml#L167-L190) |
| A08 | 191–196 | [L191–214 [3836,4265) 429/24/0/0/a74486d3ae2e](https://github.com/08822407d/MyOS2/blob/c5c307125ad0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-x86-boot-image-fields-265/facts-and-boundaries.yaml#L191-L214) |
| A09 | 215–220 | [L215–238 [4265,4694) 429/24/0/0/4afa00b48f0a](https://github.com/08822407d/MyOS2/blob/c5c307125ad0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-x86-boot-image-fields-265/facts-and-boundaries.yaml#L215-L238) |
| A10 | 239–244 | [L239–262 [4694,5123) 429/24/0/0/4f3b29e44f0e](https://github.com/08822407d/MyOS2/blob/c5c307125ad0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-x86-boot-image-fields-265/facts-and-boundaries.yaml#L239-L262) |
| B01 | 24–29 | [L24–47 [700,1147) 447/24/0/0/07941278e7b4](https://github.com/08822407d/MyOS2/blob/c5c307125ad0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-x86-boot-image-fields-265/kernel-x86-boot-image-fields-paths.dot#L24-L47) |
| B02 | 48–53 | [L48–71 [1147,1587) 440/24/0/0/c41c9f9fa1a9](https://github.com/08822407d/MyOS2/blob/c5c307125ad0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-x86-boot-image-fields-265/kernel-x86-boot-image-fields-paths.dot#L48-L71) |
| B03 | 72–77 | [L72–95 [1587,2031) 444/24/0/0/2a19fb269c3b](https://github.com/08822407d/MyOS2/blob/c5c307125ad0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-x86-boot-image-fields-265/kernel-x86-boot-image-fields-paths.dot#L72-L95) |
| B04 | 96–101 | [L96–119 [2031,2483) 452/24/0/0/57d66c3385bc](https://github.com/08822407d/MyOS2/blob/c5c307125ad0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-x86-boot-image-fields-265/kernel-x86-boot-image-fields-paths.dot#L96-L119) |
| B05 | 120–125 | [L120–143 [2483,2933) 450/24/0/0/92b25152bc25](https://github.com/08822407d/MyOS2/blob/c5c307125ad0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-x86-boot-image-fields-265/kernel-x86-boot-image-fields-paths.dot#L120-L143) |
| B06 | 144–149 | [L144–167 [2933,3381) 448/24/0/0/e53d09ef3e3a](https://github.com/08822407d/MyOS2/blob/c5c307125ad0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-x86-boot-image-fields-265/kernel-x86-boot-image-fields-paths.dot#L144-L167) |
| B07 | 168–173 | [L168–191 [3381,3838) 457/24/0/0/16689caef8d9](https://github.com/08822407d/MyOS2/blob/c5c307125ad0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-x86-boot-image-fields-265/kernel-x86-boot-image-fields-paths.dot#L168-L191) |
| B08 | 192–197 | [L192–215 [3838,4267) 429/24/0/0/c55861921879](https://github.com/08822407d/MyOS2/blob/c5c307125ad0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-x86-boot-image-fields-265/kernel-x86-boot-image-fields-paths.dot#L192-L215) |
| B09 | 216–221 | [L216–239 [4267,4696) 429/24/0/0/3bff5f3ff15e](https://github.com/08822407d/MyOS2/blob/c5c307125ad0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-x86-boot-image-fields-265/kernel-x86-boot-image-fields-paths.dot#L216-L239) |
| B10 | 240–245 | [L240–263 [4696,5125) 429/24/0/0/6edafcee8e3b](https://github.com/08822407d/MyOS2/blob/c5c307125ad0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-x86-boot-image-fields-265/kernel-x86-boot-image-fields-paths.dot#L240-L263) |

#### 十二个引文登记

| 266 槽 | M 原窗 | E 实际标签至围栏末和五数 | 所引正式源行与含尾五数 |
| --- | --- | --- | --- |
| Q01 | 190–193 | [L190–193 [665066,665165) 99/4/0/3/eab8fbb06482](https://github.com/08822407d/MyOS2/blob/21354341682b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mbr-partition-records-266/evidence.md#L190-L193) | [L23–23](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/efi.h#L23) 37/1/0/3/0323a90f2c62 |
| Q02 | 199–202 | [L199–202 [665467,665594) 127/4/0/5/b3844133f601](https://github.com/08822407d/MyOS2/blob/21354341682b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mbr-partition-records-266/evidence.md#L199-L202) | [L95–95](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/efi.h#L95) 69/1/0/5/6f688e038887 |
| Q03 | 208–211 | [L208–213 [665916,666114) 198/6/0/15/51602cc2dbc6](https://github.com/08822407d/MyOS2/blob/21354341682b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mbr-partition-records-266/evidence.md#L208-L213) | [L96–98](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/efi.h#L96-L98) 140/3/0/15/69ca37a5596d |
| Q04 | 219–222 | [L219–222 [666378,666497) 119/4/0/5/08f146ce3297](https://github.com/08822407d/MyOS2/blob/21354341682b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mbr-partition-records-266/evidence.md#L219-L222) | [L99–99](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/efi.h#L99) 61/1/0/5/e14c74f6ef86 |
| Q05 | 228–231 | [L228–233 [666815,667047) 232/6/0/15/fea9dfa79ec3](https://github.com/08822407d/MyOS2/blob/21354341682b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mbr-partition-records-266/evidence.md#L228-L233) | [L100–102](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/efi.h#L100-L102) 174/3/0/15/7f01c3c0441a |
| Q06 | 239–242 | [L239–243 [667350,667547) 197/5/0/8/b5e640f0552b](https://github.com/08822407d/MyOS2/blob/21354341682b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mbr-partition-records-266/evidence.md#L239-L243) | [L103–104](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/efi.h#L103-L104) 139/2/0/8/9f201d8e7d05 |
| Q07 | 249–252 | [L249–254 [667876,668004) 128/6/0/13/29bf2ee9219f](https://github.com/08822407d/MyOS2/blob/21354341682b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mbr-partition-records-266/evidence.md#L249-L254) | [L109–111](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/efi.h#L109-L111) 74/3/0/13/03cdf45b3c8d |
| Q08 | 260–263 | [L260–264 [668333,668446) 113/5/0/7/870d67e3e813](https://github.com/08822407d/MyOS2/blob/21354341682b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mbr-partition-records-266/evidence.md#L260-L264) | [L112–113](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/efi.h#L112-L113) 59/2/0/7/94ce573a8e85 |
| Q09 | 270–273 | [L270–276 [668762,668927) 165/7/0/13/29ffc643a236](https://github.com/08822407d/MyOS2/blob/21354341682b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mbr-partition-records-266/evidence.md#L270-L276) | [L16–19](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/MBR.h#L16-L19) 85/4/0/13/566705a2cfb5 |
| Q10 | 282–285 | [L282–288 [669240,669399) 159/7/0/14/418bbd91960d](https://github.com/08822407d/MyOS2/blob/21354341682b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mbr-partition-records-266/evidence.md#L282-L288) | [L20–23](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/MBR.h#L20-L23) 79/4/0/14/af6a57485439 |
| Q11 | 294–297 | [L294–298 [669708,669824) 116/5/0/4/b561aeb53a26](https://github.com/08822407d/MyOS2/blob/21354341682b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mbr-partition-records-266/evidence.md#L294-L298) | [L24–25](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/MBR.h#L24-L25) 36/2/0/4/7b543cd6f3bd |
| Q12 | 304–307 | [L304–309 [670142,670280) 138/6/0/6/44b7fe15f053](https://github.com/08822407d/MyOS2/blob/21354341682b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mbr-partition-records-266/evidence.md#L304-L309) | [L30–32](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/MBR.h#L30-L32) 64/3/0/6/958a4cf8bf58 |

#### 三个统计窗的勘误

| 266 登记处 | AD265 旧窗 | AD265 实际统计窗 |
| --- | --- | --- |
| D.L399 | L116–116 [4704,4729) 25/1/0/0/5b0c7e1e0185 | [L114–114 [4366,4703) 337/1/0/0/e538e462b5d6](https://github.com/08822407d/MyOS2/blob/e8705ca5b9a1/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-X86-BOOT-IMAGE-FIELDS-265-review.md#L114) |
| D.L402 | L268–269 [22017,22405) 388/2/0/0/8159fb7cc52e | [L267–267 [21679,22017) 338/1/0/0/3f981571b3df](https://github.com/08822407d/MyOS2/blob/e8705ca5b9a1/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-X86-BOOT-IMAGE-FIELDS-265-review.md#L267) |
| D.L404 | L272–272 [22723,22724) 1/1/0/0/01ba4719c80b | [L271–271 [22406,22723) 317/1/0/0/5b73a2a866aa](https://github.com/08822407d/MyOS2/blob/e8705ca5b9a1/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-X86-BOOT-IMAGE-FIELDS-265-review.md#L271) |

## 原档保全与出处

D.L393–405 分列 194 份旧文书、265 新六项、各版组表、历史期次、旧图和技术门。266 新退五项与上述六个新闭分开登；其余旧闭逐原 ID 保全。本期五个开放组 D00-255、258、262、265、266，历史空组 248、259，22 组按逐成员原判重算。按“当期作者冻结、后审原签、X19 采纳、267 待审”记 216–266 共 51 期。旧 86 图含 223 原版和 224 对 223 的修订，合入 265 双图为 88 版、266 双图为 90 版。88 版全量 15870/10416/5454/10612、选样 3756/2488/1268/2572；加 266 的 290/260/30/260 与 62/44/18/44 得 16160/10676/5484/10872、3818/2532/1286/2616。四数为格、有型、空、展示事件。依据 AD265.L267、I266.L32–73、166、D.L398–402 及真实 A/B 图。

113 个技术待证用原轨道、首期和完整原名逐一保全。110 个旧门的首序来自 87 物、1649 字段，另有 9 项直接补证共 1658 字段；U261、U262、U263 三序分别 13、14、15。根据 AD265.L271、D.L403–404 与 I266.L170、492–604，逐门给首对象、原键序、确证/未证、来源和本版签。只有本题固定材料实际产生独立新缺且具备合法门时才立首门，并登记当次原返、签时、字段顺序和来源；其余据实留空，另列 NO_NEW_GATE 或独审实际判。

本席从 266 固定 D 的对象清单重开 345 份原物，按版本、路径、Git Blob 与全件五数核 5781 个已登记用途。仅按清单三元组（原对象、首行、末行）物理去重为 3917 窗。I266.L168 另外报告其完整独审所核的 3933 个不同窗。两种登记各保留本身范围。在 267 的每件 inputs_read 中给固定 ref/提交/Blob、文件、真用的行与半开字节、含尾五数、原键及本件目的；同物同窗只保留一份物理定位。

| 件 | 固定路径 | Git Blob | 全件五数 |
| --- | --- | --- | --- |
| M266 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mbr-partition-records-266/MANIFEST.md](https://github.com/08822407d/MyOS2/blob/21354341682b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mbr-partition-records-266/MANIFEST.md#L1) | e92df4e88d65 | 54801/234/0/0/d640ce6ddcf6 |
| T266 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mbr-partition-records-266/kernel-mbr-partition-records.md](https://github.com/08822407d/MyOS2/blob/21354341682b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mbr-partition-records-266/kernel-mbr-partition-records.md#L1) | 22a6b7bbdb79 | 111668/247/0/0/abcdf0e993cc |
| A266 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mbr-partition-records-266/facts-and-boundaries.yaml](https://github.com/08822407d/MyOS2/blob/21354341682b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mbr-partition-records-266/facts-and-boundaries.yaml#L1) | 2c3fa5292859 | 161933/331/0/0/69168763b4aa |
| B266 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mbr-partition-records-266/kernel-mbr-partition-records-paths.dot](https://github.com/08822407d/MyOS2/blob/21354341682b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mbr-partition-records-266/kernel-mbr-partition-records-paths.dot#L1) | f1117fa7bb95 | 347176/727/0/0/37847e511db7 |
| D266 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mbr-partition-records-266/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/21354341682b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mbr-partition-records-266/deferred-findings.yaml#L1) | dcfdbe47ba70 | 3776079/411/0/0/4584734aa58a |
| E266 | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mbr-partition-records-266/evidence.md](https://github.com/08822407d/MyOS2/blob/21354341682b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mbr-partition-records-266/evidence.md#L1) | e1af938f6d6f | 673784/449/0/108/585d3028c55c |

I266 的具名原稿全件五数 91673/626/0/0/d035ed49d8ab，逐字嵌入同发的 agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-MBR-PARTITION-RECORDS-266-review.md。交回和采纳移交原文件同字节，短签 93912f4d04d8；主线状态另核 REVIEW_ADOPTED。266 执行提交 21354341682b，唯一父 c5c307125ad0，六件合计 5125441 字节。作者 MYOS2-LEAD-002-CODEX-EXEC-126 实例 01a2d001-0d6e-7aa2-b14c-5f290835f1ac，交稿轮 01a2d001-1714-7ef1-a2f0-5b58b508a975，G04 轮 01a2d01b-7a0d-7501-b882-957483a3a325；作者 G04 在 2027-01-01T15:17:44+08:00，停笔 15:18:13.397992，主线 G04 15:16:26，三者按原精度分别记。

### 直接引用的早期原物

各别名均解析为下面的固定 Git 树项。A265、B265 的二十个完整输入登记已逐窗列在上表。邻题合同只用于核题域。

| 别名 | 固定提交、仓库路径、Git Blob | 本合同的实际行与含尾短签 |
| --- | --- | --- |
| AD245 | e8705ca5b9a1 · [agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-LINK-POWER-FIELDS-245-review.md](https://github.com/08822407d/MyOS2/blob/e8705ca5b9a1/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-LINK-POWER-FIELDS-245-review.md#L225) · 79d6e7fabe27 | 225–225 a31118302884 |
| AD246 | e8705ca5b9a1 · [agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-LTR-L12-THRESHOLDS-246-review.md](https://github.com/08822407d/MyOS2/blob/e8705ca5b9a1/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-LTR-L12-THRESHOLDS-246-review.md#L279) · 1ce26bc394dd | 279–279 2a7e26f3d7c4，287–287 4102f21551a1 |
| AD247 | e8705ca5b9a1 · [agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-DIRECTORY-TIME-FIELDS-247-review.md](https://github.com/08822407d/MyOS2/blob/e8705ca5b9a1/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-DIRECTORY-TIME-FIELDS-247-review.md#L127) · b7c6bb58f22e | 127–127 728385386821，131–131 3c5c166820fb，297–301 2b855aaaf18f |
| AD250 | 6a02edaf7832 · [agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-SRIOV-VF-GEOMETRY-250-review.md](https://github.com/08822407d/MyOS2/blob/6a02edaf7832/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-SRIOV-VF-GEOMETRY-250-review.md#L642) · ea5c3bb6a5bf | 642–642 66487fe0acfe |
| AD260 | 6a02edaf7832 · [agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-IDENTIFY-CHS-ROUTING-260-review.md](https://github.com/08822407d/MyOS2/blob/6a02edaf7832/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-IDENTIFY-CHS-ROUTING-260-review.md#L100) · 71cd82e50906 | 100–100 46f33b9dcd1c，946–948 21e2e4e1be75 |
| AD263 | 6a02edaf7832 · [agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-EDD-BOOT-DISK-FIELDS-263-review.md](https://github.com/08822407d/MyOS2/blob/6a02edaf7832/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-EDD-BOOT-DISK-FIELDS-263-review.md#L107) · 8820fae01dda | 107–107 d8248b77f1ef，734–734 b7183da5a3a9，784–792 e2b108bab40c，814–814 d6e491520565 |
| AD173 | 6a02edaf7832 · [agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173-review.md](https://github.com/08822407d/MyOS2/blob/6a02edaf7832/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173-review.md#L63) · a4396779acd4 | 63–63 1e3d9e59ddfd，244–246 6dbe76ac132d |
| D245 | 65de55f7a5ef · [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-power-fields-245/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/65de55f7a5ef/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-power-fields-245/deferred-findings.yaml#L31) · 9e9a2d64b995 | 31–31 39aa2357cd34 |
| D246 | ac55374e0122 · [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-ltr-l12-thresholds-246/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/ac55374e0122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-ltr-l12-thresholds-246/deferred-findings.yaml#L41) · e42c1a0a24d7 | 41–41 39aa2357cd34 |
| D251 | da8485a61841 · [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-gpt-entry-extents-251/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/da8485a61841/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-gpt-entry-extents-251/deferred-findings.yaml#L459) · b780abccb88e | 459–459 c4d247c32f08 |
| D252 | 89d77ef909b3 · [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-bpb-geometry-252/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/89d77ef909b3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-bpb-geometry-252/deferred-findings.yaml#L404) · e1b528266625 | 404–404 985538ae41e0 |
| D253 | fdcd684858e9 · [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bridge-bus-numbers-253/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/fdcd684858e9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bridge-bus-numbers-253/deferred-findings.yaml#L1461) · 43c08a41257b | 1461–1461 4cbdd88d97c5 |
| D250 | c5c307125ad0 · [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-sriov-vf-geometry-250/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/c5c307125ad0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-sriov-vf-geometry-250/deferred-findings.yaml#L740) · a4894c368943 | 740–740 2a93c9d12f1c，2609–2609 68da07de9fbe |
| C335 | 6a02edaf7832 · [agent-workspace/lead/MYOS2-LEAD-002/335-kernel-x86-boot-image-fields-contract.md](https://github.com/08822407d/MyOS2/blob/6a02edaf7832/agent-workspace/lead/MYOS2-LEAD-002/335-kernel-x86-boot-image-fields-contract.md#L172) · acbf58a9d2ed | 172–172 313acad4e1f5，183–183 8e01b7ec1def，195–195 2fd5f66800f7，197–197 c8c2378338d9 |
| A265 | c5c307125ad0 · [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-x86-boot-image-fields-265/facts-and-boundaries.yaml](https://github.com/08822407d/MyOS2/blob/c5c307125ad0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-x86-boot-image-fields-265/facts-and-boundaries.yaml#L23-L46) · 0a7da93626ee | 见上文该侧十窗 |
| B265 | c5c307125ad0 · [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-x86-boot-image-fields-265/kernel-x86-boot-image-fields-paths.dot](https://github.com/08822407d/MyOS2/blob/c5c307125ad0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-x86-boot-image-fields-265/kernel-x86-boot-image-fields-paths.dot#L24-L47) · f5e0460e28e8 | 见上文该侧十窗 |
| C244 | e8705ca5b9a1 · [agent-workspace/lead/MYOS2-LEAD-002/244-kernel-packed-bcd-contract.md](https://github.com/08822407d/MyOS2/blob/e8705ca5b9a1/agent-workspace/lead/MYOS2-LEAD-002/244-kernel-packed-bcd-contract.md#L37) · 9b289dcf8025 | 37–37 01fa8f6123d0 |
| C287 | e8705ca5b9a1 · [agent-workspace/lead/MYOS2-LEAD-002/287-kernel-pci-header-fields-contract.md](https://github.com/08822407d/MyOS2/blob/e8705ca5b9a1/agent-workspace/lead/MYOS2-LEAD-002/287-kernel-pci-header-fields-contract.md#L219) · dc995d8c48d3 | 219–219 a58a8f696a63 |
| C305 | e8705ca5b9a1 · [agent-workspace/lead/MYOS2-LEAD-002/305-kernel-pcie-link-speed-width-contract.md](https://github.com/08822407d/MyOS2/blob/e8705ca5b9a1/agent-workspace/lead/MYOS2-LEAD-002/305-kernel-pcie-link-speed-width-contract.md#L74) · 3648d0d16427 | 74–74 42a61c7da23c |
| C324 | e8705ca5b9a1 · [agent-workspace/lead/MYOS2-LEAD-002/324-kernel-pcix-read-split-limits-contract.md](https://github.com/08822407d/MyOS2/blob/e8705ca5b9a1/agent-workspace/lead/MYOS2-LEAD-002/324-kernel-pcix-read-split-limits-contract.md#L80) · 04bce91d0e16 | 80–80 37b946fe3943 |
| C328 | e8705ca5b9a1 · [agent-workspace/lead/MYOS2-LEAD-002/328-kernel-pcie-link-target-speed-contract.md](https://github.com/08822407d/MyOS2/blob/e8705ca5b9a1/agent-workspace/lead/MYOS2-LEAD-002/328-kernel-pcie-link-target-speed-contract.md#L186) · 0736506c3bf9 | 186–186 4edfa616fcfa |

## 六件、签署及发表边界

唯一成果目录 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-agp-capability-views-267/。stage 2 只读固定文字与普通合成值。完整本机 P9 与项目运行 NOT_RUN。作者首次 G00 先亲读本席 28 项规范及接收材料并逐段确认，再亲读实际已发的 337、266 裁定内全篇具名独审及同轮检查点；由实际受派作者在其原处另取首次 G00。保留 217 原时序，自 218 起依本规则逐席实行。压缩恢复首操作先核本人进度、最后完整原返及最新后决，单独返回后方能续办。

| 文件 | 成品必须提供的可复开证据 |
| --- | --- |
| MANIFEST.md | 列目录和完整六名，另五件各自冻结 Blob 和五数、阶段签、实际版本、开工原句、P1–P13、P6 全域实数、全体和指定样。取本件实消费的 E 十二处完整围栏，原处与后继勘误分开。按完整、固定对象登记 G00/G04 所处时点。 |
| kernel-agp-capability-views.md | 解释支持/控制、码与数量和首缺差异，分别给 12 个侧案的实际输入、单格结果与访问次序。逐案/按列各自的分母、V/D/P/G/空、事件、原字与元组、真假、零值。全体、四案指定样及各侧边数从成图实取。对 266.T04 的两种根单列勘误。 |
| facts-and-boundaries.yaml | 完整 A 图，载 A 五标量、底案/独立覆盖/未取，依赖→消费格的真实箭头、各节点、原型、坐标、候选、访序、未访、直接/最终根、事件。每格可定位；含有向边的字段和行必须重开。 |
| kernel-agp-capability-views-paths.dot | 完整 B 图，以升址独立字节和覆盖建立消费格→上游/字节的实边。自持 188 个节点格、端点键、守卫、实序和坐标；分行画边时给边本身的行窗。按文本查验。 |
| deferred-findings.yaml | 十一项分别留原诊、采纳、当期追加、已查缺栏、照料人和独判条件。历史 205 文书 ID、113 技术门、截至 266 的 51 期、90 图与 22 组按原版保全，六个当版闭与既闭分列。A/B/COMPARE/M_FINAL 与规定四阶段单列。本期作者冻结数和候选按事实填，不预判关闭。 |
| evidence.md | 每个 188 对从两张实图与 T 原案行重新取双方节点/真实箭头/终点、输入和底案/本案覆盖行、格规则与源 Q 槽。登记节点及箭头分开的原键、字节窗、含尾五数、取序、未访和输出。十二个定义引文给完整原围栏；历史 241 叶的真实消费逐端点补回。冻结图后才在 E 头填两件真实五数及消费范围。 |

各件文件头具 task_id、track_id、followup_id、record_type、evidence_class、produced_by、model_per_owner、date、status、phase、base_snapshot、inputs_read、open_questions 及实际批期与原签。逐件从成品解析 inputs_read，核每个来源确为本件所用。行号和字节窗按该 Blob 的物理坐标，记录含尾五数和原始键。申明“见上一期索引”不能替代本件的直接出典。同一原物可在该件登记一次，再按具体消费引用。

A/B 冻结各自拍取本侧 188 格；COMPARE 另次取两张原图 376 格、188 对及 314/373 实边。D、T、E、M 各次实签前，独立从冻结的两图取 H03、W03、M02、M03 全部指定 144 格及本件实物，每侧 72/44/28/44，实边 118/139。另有合法新技术门时 FIRST 取同一指定样及其完整首序，否则登记当期实际。M_FINAL 独立重开 M 全文和指定样；真实发表后同一作者另取活动与固定 Contents、原 API Blob、提交与旧树、讨论至空页、唯一回执，亲作 G04 并 STOP_WRITING。

本期独审先核作者原稿、作者 G04 与停笔及固定六件，独立重算全体、样本、图、引用、台账分类、档案与逐项原件。各条文书、原闭、D00 版、技术门、有无新门、技术判/正式判、正文/最终重开、自检与交回，各次签前实际取指定样及对应证物。未来后继设计者在合同、交回两次各自重开本期六件、G04、作者停笔、原始独审、实际采纳及指定样。所有新签只由实际受派人签，保留原人/实例/轮、上海微秒签时、原生序/物理行/UTC/行签、原样本和两签；规范载荷为排序键、无空格 UTF-8 JSON、无尾 LF，含规范签原键序两空格缩进 UTF-8 JSON 后加一 LF。

P1 对每件、公开摘要和供发表字段实扫。P2 在固定定义内重取每个原行和路径锚，核 1–5 行字节。P3/P4 固定三个原 ref 及 lead、exec、time、direct master 的提交树项，四类条目逐一与期初核；既有内容先核再记，配对两处文本探针。P5/P7 把源码声明、模型推论与实际包含、ABI、设备行为及运行待证分别列出。P8 保全历史版本和独立实判。P9 完整本机及项目运行 NOT_RUN。P10 从原图逐对核箭头、坐标、输出和事件。P11 实际各席在本席原处独立实读及签署，按 §31 记录真实客户端配置，后台 UNATTESTED。P12 只作普通静态核算；项目程序/脚本、预处理、编译链接、Graphviz、VM、实机、真实 I/O、安全测试与密码分析均在范围外。P13 每笔计量取本人原生最近一条、按单次 input 最大的一条，各自记录序/物理行/UTC/行签、客户端、容量及当次六数/截至当次累计六数（输入、缓存命中、缓存写、输出、其中推理、总量）。

P6 按协议 L55–65 实扫最终全部六件。技术槽目标 12 个，E 中每个具名引文锚只出现一次。另在 M 的开工原句区逐字保留 PR.L22 原标题一次，逐字回源并将该项作为一笔非技术的原句复核；M 头引用这一个证位。原题名内同样含计数前缀。因此这组约定的全域 verified_claims/quotes_reconfirmed/downgraded 为 13/13/0，其中技术引文 12/12/0、开工原句 1/1/0。交付以实际原字节为准，逐件列命中位置；若实数不同，先厘清重复或实际降级再结账。D 对 266 原错题名用行窗与十六进制字节举证，可引用 M 的唯一原句。不可为影响计数改动原字节。

## 开工原句与节奏

CV 在固定 lead 的 [L6–6 [264,460) 196/1/0/0/35a326e1d050](https://github.com/08822407d/MyOS2/blob/e8705ca5b9a1/agent-workspace/conventions.md#L6)

> 2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。

PR 在固定 lead 的 [L22–22 [1763,1824) 61/1/0/0/face5cd8d85d](https://github.com/08822407d/MyOS2/blob/e8705ca5b9a1/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L22)

> ## P2 · 引文锚定（每条 [VERIFIED] 的最低要求）

R63 在固定 lead 的 [L62–62 [4520,4638) 118/1/0/0/faa48cf6310b](https://github.com/08822407d/MyOS2/blob/e8705ca5b9a1/agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md#L62)

> 多个不同文件的顺序写入不得假装原子完成；最终以整体净差异和完整回读为交付标准。

R63 在固定 lead 的 [L74–74 [5487,5776) 289/1/0/0/5b7332ae86e9](https://github.com/08822407d/MyOS2/blob/e8705ca5b9a1/agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md#L74)

> “GitHub暂态异常不因一次失败直接停工；先核远端是否已写成，再按63号间隔重试，通常首次加三次。保持expected-head/force=false；未知并行写入不覆盖。记录实际重试和回读结果，不能把工具缺失推断成没有仓库权限。”

上述为 266 真正开工所据 lead e8705ca5b9a1 的原句。267 开工时从当时新发布的固定 lead 另取四窗，以真实提交、Blob、原题名/原句、行/字节和实际用途为准。

266 作者 G04 后两 PR 的讨论分别查至空页，PR17 标记实账 1052/4780。同发包拟增 12 个正项，其中 11 个移出原负账；零命中复核 131 项，其中 119 项新增，独立发布回读后预期 1064/4888。266 已有 TASK_RELEASE、FIVE_BATCH_HOLD 和真实作者交付均保全。267 的正项只有 TASK_RELEASE。新旧两批按 11 个未闭事项与 5 个开放组分别查禁冒领判闭，267 的派席/交付/裁定/暂停记号和 EXEC-39 至 EXEC-127 具名交付皆待实际。

X19 为唯一协调和未来串行发表人。266 三件尚待 X19 发表，回读后本五批窗计 1/5，换代计 6/20。每五批先封账，270 裁定、检查点及 271 合同发表回读后暂停；271 等 Owner 在 X19 原处另令。280 后工作尚存时办理二十批交接，300 或提前全完即止。267 作者/独审 UNASSIGNED，G00 NOT_TAKEN，首项 NOT_STARTED，结果目录 NOT_CREATED，当前业务写者为空。

## 本席实读与附加技术设计

MYOS2-LEAD-002-CODEX-DESIGN-267 亲读 28 项、13 段；每段收到完整原返后另次逐段确认。原返序为 39、44、49、54、59、64、69、74、79、84、89、94、99，读账短签 528e8a60b0de。336、265 采纳裁定含具名原审全文、同轮检查点、266 具名独审及本期交回与采纳又逐段核完整原字节。

| 实读原件 | 起止行 | 段原字节短签 | 本席原返序/物理行/UTC/行短签 |
| --- | --- | --- | --- |
| C336 | 1–260 | 8b41d3858b01 | 129/130/2027-01-01T07:46:45.043Z/fb089d045ccc |
| C336 | 261–529 | 7b52aebb3230 | 134/135/2027-01-01T07:46:50.519Z/98ec46bae1d0 |
| AD265 | 1–314 | 5f56243a7d23 | 141/142/2027-01-01T07:47:03.701Z/90d30fe07910 |
| AD265 | 315–489 | d89daebb5297 | 146/147/2027-01-01T07:47:09.991Z/112b2f850ebf |
| AD265 | 490–580 | d3996c4e0a83 | 151/152/2027-01-01T07:47:13.094Z/93c953230c59 |
| K265 | 1–278 | f0d7032f851b | 156/157/2027-01-01T07:47:16.123Z/2d13976c08c3 |
| I266 | 1–247 | 1238ee68a7ce | 161/162/2027-01-01T07:47:18.103Z/21623b970c41 |
| I266 | 248–395 | 5c4c27be7e9b | 166/167/2027-01-01T07:47:20.347Z/878de1e44b38 |
| I266 | 396–539 | f06bd68b856d | 171/172/2027-01-01T07:47:22.727Z/2b2fe1121c50 |
| I266 | 540–626 | 95b5e9c61559 | 190/191/2027-01-01T07:49:38.457Z/0e694fcdc9c8 |
| 266 独审交回与采纳移交 | 1–181 | 93912f4d04d8 | 195/196/2027-01-01T07:49:40.407Z/acc25afdc5d6 |

专题选自本席对 272 份旧合同及固定 AGP 定义的检索。MYOS2-A-X19 依 Owner 令将整项技术设计交 OpenAI Responses API，实际 gpt-6.2-astra / max，候选 ea702eee9f72、收据 1daf01f51488。输入 45837，其中缓存命中 0、缓存写入 45834，输出 25058（含推理 20699），总计 70895；收据估算 1.460684 美元，实际扣款未载。本席 API 调用零。

候选含十四案及十二组定义。本席独立从 Git 对象取出源行、所有掩码和三个 ref；从候选两份底表用两种取位方式分别复核全部结果与访问序。原案每侧 196/149/47/149，A/B 实边 322/383。采用了双表、假守卫、状态加一及控制原码、多位对照与四种首缺；删去只重复非 AGP 头部路径的 H02、H04，保留邻项 H01、AGP3 桥 H03 和 PCIe H05 的可区分性。缩减后逐案/逐列重算本合同 188 对与 687 条实边。指定四案、历史十一项、P6 全域计量、新旧冻结与本席双次签均由本席据原证另定。

## 设计者原稿署名

MYOS2-LEAD-002-CODEX-DESIGN-267，实例 01a2d035-d625-7f21-ab7e-6ad42c69be73，原生轮 01a2d035-d9d6-7670-89d1-7d32d92593e5。客户端 gpt-6.2-astra / max，后台 UNATTESTED。上海实签 2027-01-01T16:04:06.598975+08:00。签前正文含尾五数 63758/454/0/0/de1dd65558cc。本席重开上一期已发六件、作者本人 G04、停笔、正式交回、主线 G04 对象、原始独审及实际采纳，并从 A、B 固定原图取 T02、H02、N03、N04 共 62/44/18/44，A/B 实边 44/59。原生 521/522/2027-01-01T08:03:43.508Z/63027a2c2470，实际完整样本短签 388475513cb3，证物集合短签 f198d7cbcf6b。规范/含尾签件 cedd8b46b333/51b8d59a4eda。

| P13 | 本人原生序/物理行/UTC/行签 | 本次六数 | 当时累计六数 | 容量 |
| --- | --- | --- | --- | --- |
| 最近 | 522/523/2027-01-01T08:03:43.510Z/36ef1c82788f | 156006/154200/0/135/74/156141 | 8345089/7971571/0/42072/6344/8387161 | 258400 |
| 单次输入最大 | 172/173/2027-01-01T07:47:22.728Z/36a450c6d309 | 250917/237199/0/34/0/250951 | 3562848/3331897/0/3797/512/3566645 | 258400 |
