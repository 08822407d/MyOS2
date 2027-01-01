---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-MBR-PARTITION-RECORDS-266
record_type: kernel_mbr_partition_records_contract
evidence_class: 固定声明、双侧合成普通值及已采纳的直接原件
produced_by: gpt-6.2-astra
signed_by: MYOS2-LEAD-002-CODEX-DESIGN-266
designer_task_id: 01a2cfea-2e44-70d1-bf5a-6a68511f6a94
designer_turn_id: 01a2cfea-31f4-7c11-9ba7-000e6df12ffe
model_per_owner: gpt-6.2-astra / max
client_model: gpt-6.2-astra
client_reasoning_effort: max
backend_attestation: UNATTESTED
date: '2027-01-01'
date_timezone: Asia/Shanghai
base_snapshot: time
source_pin_short12: a039d9803ade
exec_parent_short12: c5c307125ad0
previous_release_short12: 6a02edaf7832
phase: 2
batch: 266
contract_number: 336
status: final
owner_order_turn: 01a2cd1e-1ecf-7280-bfc2-ca857dae1d3e
owner_continuation_turn: 01a2cf01-c299-7161-82eb-86ebf709cc2b
coordinator_task_id: 01a2c207-c44a-7520-aa66-b4001b613d0c
execution_status: HOLD_UNTIL_OWNER_RESUMES
author_assignment: UNASSIGNED
independent_review_assignment: UNASSIGNED
first_G00: NOT_TAKEN
first_item: NOT_STARTED
result_directory_state: NOT_CREATED
business_writers: []
future_sole_publisher: MYOS2-A-X19
release_boundary: FIVE_BATCH_HOLD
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
- mykernel/block/efi.h · 14ec5a746f96
- mykernel/include/linux/fs/MBR.h · db39c839af1a
- agent-workspace/lead/MYOS2-LEAD-002/335-kernel-x86-boot-image-fields-contract.md · d9ae2208a9fd
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-STATX-METADATA-VIEWS-264-review.md · 24d6db4f21b3
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-x86-boot-image-fields-265/MANIFEST.md · 59208a719564
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-x86-boot-image-fields-265/kernel-x86-boot-image-fields.md · 13c0decf9905
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-x86-boot-image-fields-265/facts-and-boundaries.yaml · 4e68d45f2f6c
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-x86-boot-image-fields-265/kernel-x86-boot-image-fields-paths.dot · 11343c6f5955
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-x86-boot-image-fields-265/deferred-findings.yaml · efc556a5e732
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-x86-boot-image-fields-265/evidence.md · 499001a2d0c3
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2027-01-01-statx-metadata-views264-reviewed-x86-boot-image-fields265.md · 23d05afe4b65
- reviews/CORE-KERNEL-X86-BOOT-IMAGE-FIELDS-265-review.md 中的署名原件 · 9fe4cd87682e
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
- 实际包含链、ABI、同次真实记录及消费者待另授权与原证。
---

# 第 266 批　MBR 四槽分区记录的两种静态视图

给定一张合成的四槽记录，分别按具名字段和按地址排列的字节读出表尾、分区标志、两组三字节、类型、起始 LBA 和扇区数。这让阅读磁盘格式的人能区分表尾相等、标志恰好为 80、标志高位置位和字段缺失。范围是记录展示。321 号 C321.L92 将保护 MBR 排在 GPT 项区间之外，330 号取 ATA IDENTIFY 的 CHS 路由，333 号读 EDD BIOS 盘，335 号读启动映像。本题直接消费 EFI 的 MBR 记录及旧 MBR 声明。磁介质、枚举、装载、启动和实际 ABI 另待证。

**FIVE_BATCH_HOLD。** 336 为 265 裁后后继合同。265 裁定、检查点和本合同经唯一发表人实际回读后，先结 261–265 的五批账。X19 随后独立核最新 Owner 后决、在途、额度和实配，依同一 261–270 十批令另次续办。当前 HOLD_UNTIL_OWNER_RESUMES，266 作者及独审均未派，首次 G00 未取，首项未发起。

## 两个独立输入

Efi 指 mykernel/block/efi.h，Old 指 mykernel/include/linux/fs/MBR.h。Efi.L94–105 给具名记录的八个 u8 和两个 __le32，L108–114 给前缀、四槽和末尾 signature，L23 的比较常量是 0xaa55。Old.L14–26 的 flags、两套 6/10 位域及两个 u32，L28–33 的 446 字节前缀、DPTE[4] 和尾标志作为声明对照。OLD 的位宽及注释不能证明磁盘 CHS 的位序。Efi.L110 的 unique_mbr_signature 仅参与前缀宽度解释；本题的表尾是 L113。

模型给定 8 位字节，u8、__le16、__le32 分别取 1、2、4 字节，小端排列。z 是合成记录首字节。前缀宽 440+4+2=446（十进制），一槽宽 8+4+4=16。槽号、序号、行号和计数用十进制。原值和相对 z 的偏移用十六进制。窗为半开区间。前缀 [000,1B8)、[1B8,1BC)、[1BC,1BE) 只供定位，未给值，禁止当作实访。槽3末端和表尾起点共用 1FE，表尾另占 [1FE,200)。

| 槽 | 槽窗 | f / s | y / e | a | n |
| --- | --- | --- | --- | --- | --- |
| 0 | [1BE,1CE) | 1BE / [1BF,1C2) | 1C2 / [1C3,1C6) | [1C6,1CA) | [1CA,1CE) |
| 1 | [1CE,1DE) | 1CE / [1CF,1D2) | 1D2 / [1D3,1D6) | [1D6,1DA) | [1DA,1DE) |
| 2 | [1DE,1EE) | 1DE / [1DF,1E2) | 1E2 / [1E3,1E6) | [1E6,1EA) | [1EA,1EE) |
| 3 | [1EE,1FE) | 1EE / [1EF,1F2) | 1F2 / [1F3,1F6) | [1F6,1FA) | [1FA,1FE) |

A 的底表含具名标量。f=boot_indicator，y=os_type，sh/ss/st=start_head/start_sector/start_track，eh/es/et 为对应 end_ 成员，a=starting_lba，n=size_in_lba，t=signature。s 和 e 各有三个独立具名键，不能视为一个已打包的整数。t 默认 AA55。

| 槽 | f | sh | ss | st | y | eh | es | et | a | n |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | 80 | 01 | C2 | 7D | 83 | FE | 3F | FF | 01234567 | 00000020 |
| 1 | 00 | 00 | 00 | 00 | 00 | 00 | 00 | 00 | 00000000 | 00000000 |
| 2 | 81 | 12 | 80 | 34 | EE | 56 | C1 | 78 | 80000000 | FFFFFFFF |
| 3 | 7F | A5 | FF | 00 | EF | 5A | 00 | FF | FFFFFFFF | 80000001 |

B 直接取下面的字节，表内斜线分组仅供阅读。各案分别复制本侧底表再覆写。本侧的行即其原始输入，B 不从 A 序列化，A 不从 B 还原。

| 相对 z 起点 | 依次给定的字节 |
| --- | --- |
| 1BE | 80 01 C2 7D / 83 FE 3F FF / 67 45 23 01 / 20 00 00 00 |
| 1CE | 00 00 00 00 / 00 00 00 00 / 00 00 00 00 / 00 00 00 00 |
| 1DE | 81 12 80 34 / EE 56 C1 78 / 00 00 00 80 / FF FF FF FF |
| 1EE | 7F A5 FF 00 / EF 5A 00 FF / FF FF FF FF / 01 00 00 80 |
| 1FE | 55 AA |

## 按格定义、实际端点与值

A 从具名键/上游格指向消费格。B 从消费格指向字节/上游格。叶端和结果格须有不同 ID，同名 f 或 t 可加 leaf、cell 限定。每格以候选顺序实际访问，出现首缺或空上游即停，之后的候选标为未访。第一条实边为主边，随后实边为辅边，访缺或访空也有实边；未访不生成箭头。具名叶、B 的独立单字节叶与两个方向的已成上游端点分别记载。原叶直接缺记 D，上游空传播记 P，守卫栏一律 NONE。每个有型值 V 产生一个 STATIC_DISPLAY 事件；零、假和全零元组均有事件，D/P 无事件。本期不设 G。只计算下节指定的表尾和槽。

| 格 | 类型 | A 直接消费 | B 直接消费 | 形成值或消费顺序 |
| --- | --- | --- | --- | --- |
| t | u16 | 具名 signature 整槽 | z+1FE、1FF | A 原值；B 低字节加高字节的 256 倍 |
| c | bool | t | t | A 与 AA55 比较；B 比低字节 55、高字节 AA |
| i.f | u8 | boot_indicator | 槽首字节 | 展示原标志 |
| i.k | bool | i.f | i.f | A 比 f==80；B 以十进制 128 取商、余，等于 (1,0) 为真 |
| i.m | bool | i.f | i.f | A 映射 (f & 80) != 0；B 商为 1；算术投影 |
| i.s | (u8,u8,u8) | sh→ss→st | 槽首加 1、2、3 | 逐一保留 head、sector、track 三个原字节 |
| i.y | u8 | os_type | 槽首加 4 | 原类型字节；EE、EF 不作设备分类 |
| i.e | (u8,u8,u8) | eh→es→et | 槽首加 5、6、7 | 有序三元组，不解几何 |
| i.a | u32 | starting_lba | 槽首加 8 至 B | B 逐字节升址，以十进制 256 的 0–3 次方计权 |
| i.n | u32 | size_in_lba | 槽首加 C 至 F | B 与 a 同宽同序；A 取具名无符号量 |
| i.q | (u32,u32) | i.a→i.n | i.a→i.n | 两个有型上游才展示 (a,n)；遇 a=0 仍访 n |

这组规则允许原值 AA55 和交换后的 55AA 分开报告，80、81、7F、FF 均有独立标志语义。c、k、m 均不门控其他格。q 只给起始与长度两项，不拓展到末 LBA 或扇区换算。

## 十一案与点取样本

有表尾时先读 t、c，再按槽号升序逐槽读 f、k、m、s、y、e、a、n、q。表中“尾”即 t、c。未选择的槽为合同外消费，不生成空格或事件。结果栏给出相对本侧底表的变化；本案选择而未改写的格均依两张底表和上表规则取值。“缺”表示 A 的整具名标量或 B 的指定单字节；其他输入保持各自底值。向 B 给多字节时升址从标出的地址起连续写在纸面。T01、T04 逐槽检验表尾完整/缺失时四个分区各自的展示。

| 案 | 选定 | A 独立覆盖 | B 独立覆盖 | 该案关键结果 | 格/V/D/P/空/事件 |
| --- | --- | --- | --- | --- | --- |
| T01 | 尾、0–3 | 无 | 无 | 底表全部。c 真；0.k/0.m 真/真，2.k/2.m 假/真 | 38/38/0/0/0/38 |
| T02 | 尾 | t=55AA | 1FE=AA 55 | t=55AA，c 假 | 2/2/0/0/0/2 |
| T03 | 尾 | t=0000 | 1FE=00 00 | t=0，c 假，各有事件 | 2/2/0/0/0/2 |
| T04 | 尾、0–3 | t 缺 | 缺 1FF | t=D，c=P(t)，四槽均完整 | 38/36/1/1/2/36 |
| H01 | 1 | f/sh/ss/st/y/eh/es/et=FF/FE/00/9A/80/11/C0/02 | 1CE=FF FE 00 9A 80 11 C0 02 | k 假、m 真，y=80，s=(FE,00,9A)，e=(11,C0,02) | 9/9/0/0/0/9 |
| H02 | 2 | f、ss 缺 | 缺 1DE、1E0 | f、s 为 D，k、m 为 P(f)；y、e、a、n、q 有值 | 9/5/2/2/4/5 |
| H03 | 0 | y、eh 缺 | 缺 1C2、1C3 | y、e 各为 D | 9/7/2/0/2/7 |
| N01 | 1 | a=01000000，n=00000001 | 1D6=00 00 00 01；1DA=01 00 00 00 | f=y=0，q=(01000000,00000001) | 9/9/0/0/0/9 |
| N02 | 0 | a 缺 | 缺 1C8 | a=D，q=P(a)，有型 n=20 | 9/7/1/1/2/7 |
| N03 | 3、尾 | a=0，n 缺 | 1F6=00 00 00 00；缺 1FD | a 有型零，q=P(n)，t=AA55，c 真 | 11/9/1/1/2/9 |
| N04 | 2 | a、n 缺 | 缺 1E6、1EB | a、n 各为 D，q=P(a)，q 未访 n | 9/6/2/1/3/6 |

基准 q 按槽依次为 (01234567,00000020)、(0,0)、(80000000,FFFFFFFF)、(FFFFFFFF,80000001)。T01 槽 3 的 01 00 00 80 是数量，槽 0 的 67 45 23 01 是起点。H01 把 80 给 y，f 为 FF。A/B 应逐格保留原型、当前格、立即上游、最终首根、物理坐标和事件。

| 直接缺格 | A 首个缺键及窗 | B 已取前缀 | B 首缺 | B 未访后缀 | 影响上游消费 |
| --- | --- | --- | --- | --- | --- |
| T04.t | t [1FE,200) | 55 | 1FF | 无 | c 访空 t |
| H02.2.f | f [1DE,1DF) | 无 | 1DE | 无 | k、m 分别访空 f |
| H02.2.s | ss [1E0,1E1) | 12 | 1E0 | 1E1 | A 已取 sh、未访 st |
| H03.0.y | y [1C2,1C3) | 无 | 1C2 | 无 | 无 |
| H03.0.e | eh [1C3,1C4) | 无 | 1C3 | [1C4,1C6) | A 未访 es、et |
| N02.0.a | a [1C6,1CA) | 67 45 | 1C8 | 1C9 | q 访空 a，未访 n |
| N03.3.n | n [1FA,1FE) | 01 00 00 | 1FD | 无 | q 先取 a=0，再访空 n |
| N04.2.a | a [1E6,1EA) | 无 | 1E6 | [1E7,1EA) | q 访空 a，未访 n |
| N04.2.n | n [1EA,1EE) | FF | 1EB | [1EC,1EE) | 本格独立失值 |

A 的 u16/u32 整键缺失时没有已取前缀。N04.2.q 的直接上游是 a，B 的最终根为 1E6，同案 n 的 1EB 另计。N03.3.n 的实访止于 1FD，不能从 n 画到相邻 t 的 1FE。派生传播按访序取实际端点，候选与已访分列。

| 本合同预期 | 格 | V | D | P | G | 空 | 事件 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T 组单侧 | 80 | 78 | 1 | 1 | 0 | 2 | 78 |
| H 组单侧 | 27 | 21 | 4 | 2 | 0 | 6 | 21 |
| N 组单侧 | 38 | 31 | 4 | 3 | 0 | 7 | 31 |
| 单侧全图 | 145 | 130 | 9 | 6 | 0 | 15 | 130 |
| 两侧全图、145 对 | 290 | 260 | 18 | 12 | 0 | 30 | 260 |
| T02/H02/N03/N04 单侧 | 31 | 22 | 5 | 4 | 0 | 9 | 22 |
| 两侧指定样 | 62 | 44 | 10 | 8 | 0 | 18 | 44 |

各侧按列有型数：t/c 各 4；f/k/m/s/y/e 各 14；a/n 各 13；q 为 12。布尔 14 真、18 假，整数零 14，全零三元组 6、全零有序对 3。q 共 15 个，15 次访 a，13 次继续访 n，12 对完整。按“候选/取得/首缺或访空/未访”计，A 叶 155/143/9/3，B 字节 250/232/9/9，上游两侧各 65/57/6/2。故实际有向边 A 为 215，B 为 304，包含访缺/访空。重开的 B 图必须核原箭头逐条的物理行与窗；只有节点行不能覆盖外置箭头。上述是合同复算期望，本期成品须从当时成图逐项取数。

## 正式原文槽与三个固定 ref

Q01–Q12 各有一个独立命题。EFI 的三个字段组按其直接定义命名，旧定义中的位宽仅用于声明对照。E 原围栏保留原 TAB 及行尾，按下表短签与各文件整件值复查。普通坐标、合成值和应用规则另列。

| 槽 | path::symbol 与直接命题 | 固定证位 |
| --- | --- | --- |
| Q01 | Efi::MSDOS_MBR_SIGNATURE，宏给比较右值 0xaa55，T01、T02 的 c | [L23](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/efi.h#L23) · [722,759) 37/1/0/3/0323a90f2c62 |
| Q02 | Efi::_gpt_mbr_record，boot_indicator 声明、注释的 0x80，f 和 k | [L95](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/efi.h#L95) · [3076,3145) 69/1/0/5/6f688e038887 |
| Q03 | Efi::_gpt_mbr_record，start_head/sector/track 依次为三个 u8，s | [L96–98](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/efi.h#L96-L98) · [3145,3285) 140/3/0/15/69ca37a5596d |
| Q04 | Efi::_gpt_mbr_record，os_type 单独一字节，y | [L99](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/efi.h#L99) · [3285,3346) 61/1/0/5/e14c74f6ef86 |
| Q05 | Efi::_gpt_mbr_record，end_head/sector/track 三个 u8，e | [L100–102](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/efi.h#L100-L102) · [3346,3520) 174/3/0/15/7f01c3c0441a |
| Q06 | Efi::_gpt_mbr_record，starting_lba、size_in_lba 均声明为 __le32，a、n | [L103–104](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/efi.h#L103-L104) · [3520,3659) 139/2/0/8/9f201d8e7d05 |
| Q07 | Efi::_legacy_mbr，前缀三个成员的形状，四槽起点推导 | [L109–111](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/efi.h#L109-L111) · [3719,3793) 74/3/0/13/03cdf45b3c8d |
| Q08 | Efi::_legacy_mbr，四项 partition_record 后单列 signature，尾与槽3末界 | [L112–113](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/efi.h#L112-L113) · [3793,3852) 59/2/0/7/94ce573a8e85 |
| Q09 | Old::Disk_Partition_Table_Entry，flags、start_head 及 6/10 位域的旧声明，s 的解释边界 | [L16–19](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/MBR.h#L16-L19) · [442,527) 85/4/0/13/566705a2cfb5 |
| Q10 | Old::Disk_Partition_Table_Entry，type、end_head 及 6/10 位域的旧声明，e 的解释边界 | [L20–23](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/MBR.h#L20-L23) · [527,606) 79/4/0/14/af6a57485439 |
| Q11 | Old::Disk_Partition_Table_Entry，start_LBA、sectors_limit 声明为 u32，对照 a、n | [L24–25](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/MBR.h#L24-L25) · [606,642) 36/2/0/4/7b543cd6f3bd |
| Q12 | Old::Disk_Partition_Table，446 字节前缀、四项 DPTE 与 BS_TrailSig 的旧声明 | [L30–32](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/MBR.h#L30-L32) · [722,786) 64/3/0/6/958a4cf8bf58 |

S 表示 refs/remotes/origin/time。原对象库的实时 master 远端跟踪引用与历史本地 master 工作树分开。CF 为 mykernel/scripts/options_flags.cmake，PN 为 mykernel/debug/panic.c。两者作为文字探针。

| 完整 ref | 固定提交 | Efi / Old Blob | CF，实际原位及行签 | PN，实际原位及行签 |
| --- | --- | --- | --- | --- |
| refs/remotes/origin/time | a039d9803ade | 1b37e8e462de / 3ae0c4942635 | 6019436417ad · L41 cbbe2a0a6613 -m64 -mcmodel=kernel -fno-pie -fno-pic \ | 2e9d5b195559 · L79 fbc05cdd7f27 this_cpu = smp_processor_id(); |
| refs/remotes/origin/master | 265f8a5a04cd | 1b37e8e462de / 3ae0c4942635 | 6019436417ad · L41 cbbe2a0a6613 -m64 -mcmodel=kernel -fno-pie -fno-pic \ | 2e9d5b195559 · L79 fbc05cdd7f27 this_cpu = smp_processor_id(); |
| refs/heads/master | e8e60cd19540 | 1b37e8e462de / 3ae0c4942635 | 69f129d529fe · L40 c507a180ec1d -m64 -mcmodel=large -fPIE \ / L41 194af5c04f16 -ffreestanding -nostartfiles \ | a66882bf491d · L79 274d8814828a this_cpu = raw_smp_processor_id(); |

## 第 265 批裁定和十二项逐项验收

固定 335 号、264 裁定及检查点的 lead 为 6a02edaf7832。265 执行 c5c307125ad0 的唯一父提交为 51e8766d4b47，净增六件共 5223139 字节。作者 MYOS2-LEAD-002-CODEX-EXEC-125 为 01a2cfb8-2b7d-7403-b963-108e2eee8269，原生轮 01a2cfb8-3488-73a3-bbfe-82ba8b5d31dc，已作本人 G04 和停笔。独审 MYOS2-LEAD-002-CODEX-REVIEW-265 为 01a2cfd3-91a2-79a0-8e99-9748347c7621，原生轮 01a2cfd3-aa2c-7c10-961d-983a168e08ae。X19 已采纳其具名原稿，技术 PASS_BOUNDED_SOURCE_MODEL，正式 RETURN_DOCUMENTATION，P6 为 12/12/0。两图各 175/144/31/144，175 对。R03、F04、F07、J04 每侧 40/28/12/28。265 作者固封与 264 裁后分别为 181/13/113/307；265 裁后为 188/12/113/313。四数顺序为已闭文书、开放文书、技术待证、总数。265 当期作者候选 []、技术候选 null，独审 NO_NEW_GATE。

以下各项以 I265 的对应判行和具名签为起点。266 作者逐项提交证据或保留具体缺口，独审逐项判定并实签；审定前维持 265 裁后状态。全部版本以轨道、完整事项名、首次诊断和当期载体关联。下列“含尾五数”为字节数、LF、CR、TAB、原字节 SHA-256 短 12；同一原物只登记一次，多个消费分别给直达键及物理窗。

### R255-02　八期签前原返

I265.L114、247 和 D265.L3261 的 one_receipt_per_required_stage 指向 236–243 八期各 FIRST/D/T/E/M。按实际作者、原生实例和轮逐项列 40 笔，同笔的实际签前采样、原生序/物理行/UTC/行签、签件、签时及精度分别核。各期七件公开材料给 56 件事后旁证，32 项原 signed_at 为空，244.FIRST 合并原返 104/86/18/86 单列。只有同人、同轮、同阶段的同期原返和对应签件均能定位的行才可补齐。其余逐行保留 ORIGINAL_RETURN_UNLOCATED，事后重读仍按事后计。

### R258-03　各版 D00 成员与实签

I265.L116、248，D265.L3262 的 table_editions、initial_editions、prose_editions 和 adopted_264。按组及版本重开原裁定、表头、原成员行和原签行。17 组 171 个表版中 29 行有逐成员 JSON，其余 142 行逐一按原栏核，另取 19 个组首判及同期正文。AD245.L225、AD246.L279/287、AD247.L127/131/297–301 是散文或实签的不同载体；AD263.L734 给成员布尔，L814 给 11:43:16.747200+08:00 签及 05688e1bd4a0/e13ba2ea6bef，L107 给身份。续接 AD264 内稿及 I265.L164–184 的各组与本轮各自签行。逐成员逐版留值、原句、案时、实际签人/轮、签时与原精度、原生位置及两签。缺栏按原精度留空。有表、散文、拆行或合并签各自可定位后再逐项判闭。

### R262-03　第 250 批当期作者候选

I265.L118、249，D265.L3263。D245.L31、D246.L41、D251.L459、D252.L404、D253.L1461 分别是相应作者的空候选。按第 250 批原六件的固定文件、Blob、整件五数、候选/D00/限定 ID/同义键、原表头与签尾记录逐件检索，保留实际窗口与无命中范围。D250.L740 是邻组，L2609 是作者阶段签，AD250.L642 属后续裁定。要把 D00-250 后审成员、候选与当期作者的原始数组分开。可定位当期作者原根及其归属方可判闭，此前记 AUTHOR_ORIGINAL_UNLOCATED。

### R263-08　EDD 中 84 格的实际供值

I265.L120、250，D265.L3264 的 40 个侧案、468 格、234 对。对 A/B 的 F01–F06 各 f1–f7 共 84 格，从图行、实际箭头、T/E 原案回到 C333 的本侧默认成员和逐案覆盖。L132 是列义；L136 的 X/I、L137 的 lc/lh/lt、L138 的 c/h/t、L139 的 n/b 各有具体值、偏移和字节。L141 是访序/守卫，L145–150 给案覆盖。F01.f1 仅取 X=0005 或 r+02 的 05 00；F02.f4 守卫假不访 c，F03.f4 已取 c、访缺 h、余 t 未访，F05.f7 取 f5 零后访空 f6。对上游格亦追到本侧实际叶；分别登记候选、曾取、首次访空、未访及只作导航的表头。保留 Z/F/T 其余格原验收、45 个旧 A 侧直接/传播缺因及 C333.L171 的 union 表示。每一格所列实际原值、分量及物理窗都能从原文重建，方可判闭。

### R264-01　72 对 PAIR 的共同条款

I265.L124、252，E264 各 PAIR 的实际 JSON 键为 contract.shared_rule，内有 object、key、lines、bytes、five。D265.L3266 的 individual_pairs[案格].shared_rule_as_written 72 笔全为 null。M01–M08 各 m2–m10 的 72 对、A/B 共 144 格，依每个 E 原行和两侧图键逐笔取所写旧值，再取 C334 真正规则。旧 L112–120、新 L111–119；m1/m2 共用 L111。M01.m2 原对在 E264.L591，末项 M08.m10 在 L690，原 L120 确为单一 LF。给出每对 E 的对象/键/行/字节/含尾五数、每侧旧图键/typed 值或根/事件、原 shared_rule 全字段与更正窗，保留原版。按 72＋144 核齐且逐格反查一致方可判闭。

### R264-03　旧签行缺原签人和原生轮

I265.L128、254，D265.L3268 的 signature_patch 共 67 项。按 7 个当期新闭、11 个保全、30 个文书成员、19 个组版回到 AD263 原表头、原签行及计量行。AD263.L107 明载原签人 MYOS2-LEAD-002-CODEX-REVIEW-263，实例 01a2cf48-d8c6-7bf3-b4c0-376b111987be，轮 01a2cf48-e14e-79a3-8f69-b90a4252d151。每笔以该身份外证联结自身 entity、当时签时/精度、原生序与两项真实规范/含尾签。P01 单列为计量索引，原 recent/maximum 位置和当次及累计各六数各自入列。例 R261-03 原签 L764 的两签为 2c4407001cb6/ed553050249f。67 批注、身份外证及各自两签和计量均能独立配对方可判闭。

### R265-01　历史阶段集合与格数必须相符

I265.L140、158、260。D265.L3576–3579 的 original_144 实列 14362 格，含 263.A/B/COMPARE/M_FINAL，漏 264.D/T/E/M。按期、作者、原生轮、签时、阶段、实际原返、两签和原物逐笔列原版与勘误。236–263 五阶段应为 140 笔、13340 格、逐期去重 2668，可定位/合并/缺返 99/1/40。AD264.L348–351 的 D/T/E/M 各 72/44/28/44，原阶段不含 FIRST，加至 144 笔、13628 格、去重 2740、103/1/40。I265.L195–198 与 M265.L201–206 及作者签件对应，265 四笔各 80/56/24/56，再得 148 笔、13948 格、去重 2820、107/1/40。A/B、COMPARE、M_FINAL 单列。阶段键集合、每笔原人原轮和两套实际累加均一致方可判闭。

### R265-02　文书首诊的身份、签时和精度

I265.L142、261。D265.document_members 的 R260-01/02/03 位于 L3468/3469/3470，原四栏未填。AD260.L100 与 L946–948 给同一首审 MYOS2-LEAD-002-CODEX-REVIEW-260，实例 01a2c1bb-6ec1-75c1-8c57-453ecac208ab，轮 01a2c1bb-78f3-7343-a0b1-b586f614c132。三笔上海时间 2026-12-29T20:23:56.416467、20:34:39.721188、20:36:34.466012，各为微秒原精度、+08:00。旧 R173-01 在 D265.L3309；AD173 内稿 L63、66 及首诊具名 MYOS2-A-X14b、2026-12-01，日精度，已查首诊未载原生 UUID。逐成员记录原件实际可证的身份、时间、精度、字段缺口及首退原文，区分该批后来的裁定/保全签。逐项直达原首诊并保留不可得字段即可供判，禁止用后人信息补空。

### R265-03　A/B 三张案表的列义

I265.L144、262。两图 inputs_read 各自反查 C335.L172（R）、183（F）、195/197（J 的六字段次序与两侧列义）和同案、底表、覆盖列。为 R01–06、F01–07、J01–06 每侧建案/列/格的实读关系，A 登记所取具名值/整槽缺，B 登记独立字节和实际首缺/未访后缀，覆盖、默认、字段坐标、合成组合顺序分别可追。逐格只引实际用过的列与规则，列头另列为语义依据。两个清单的每项直接消费均可反查方可判闭。

### R265-04　逐案、按列、总体的证位

I265.L146、263。M265.L90 将 C335.L233–244 记为 19 案总目，M265.L103/194 将 T265.L146–161 记为逐案、按列。补正 R/F/J 的 19 个案行到 C335.L174–179、185–191、208–213，及 T265.L102–120（A）、126–144（B）。C335.L233–244 与 T265.L146–161 标明其分组、整图和指定样；T265.L163 为另列的布尔/零/实访统计。按格号的列统计由实际 350 个原格按侧分组累加，列出参与键、公式、分母和结果。每项旧标签和真实证明范围均对上，逐案和按列各有可重算原料，方可判闭。

### R265-05　两侧首缺及低高半的短路

I265.L148、264。T265.L88 中 F07 的 6F 前缀和 J05 的 z+228、z+0CB 均属 B。A.F07 的 X 是整个具名槽缺；A.J05 的 CL/CH 各按各自整窗据实。按两个方向成品、E265 对行和 C335 访序，分别登记所有 J 组合的候选低/高、实际低/高及次序、首个访空、后续未访、当前直接因及本侧最终根。J04.j8、J05.j7、J06.j9 已取得低半才在高半遇空，低半为零也记实取。B265.L1109–1110 与 E265.L313 分别可查 J06.j9 两条实边。补全部相关行而非只修一例，区分低先缺与高后缺、相应事件为零，方可判闭。

### R265-06　开工时的两条 R63 原句

I265.L150、265，C335.L565、580–598。M265.L88–89 原有 R63.L62、74 的用途、定位和含尾五数，正文原句未出现。以 265 开工固定 lead 6a02edaf7832 的 R63 原始字节取两句，逐句附固定链接、物理行、字节窗、含尾五数和实际消费。CV 原句、PR 的 P2 标题各有自身来源。266 开工时另核届时实际 lead；旧版补正和新开工引文各用各自提交。两条完整原句、原定位与用途均在相应成果实字节可查后，再判本项。

### 版本账与延期技术

在第 265 批本版闭合 R263-09、R264-02/04/05/06/07/08 共七项；逐项保留 I265 本版状态、实签和原初证。另保全原闭 R262-07、R263-01 至 07、R254-02、R255-01、R256-01、R257-01/02、R258-02、R260-03、R261-01 至 05、R262-01/02/04/05/06/08 共 26 项。D00-245 至 265 各组各成员按 I265 组表与本版签另计，255、258、262、263、264、265 六组仍开；248、259 为空。265 六项首退分别以具名首签入账。194 个旧文书的诊断原语类 95/40/34/25，另列 265 新六项首退。200 个限定文书 ID 分别回到首诊与各期裁后，113 个技术门独立。49 期旧冻/裁加本期成 50 期；不得用后判覆盖原冻结。

两图 86 个旧版合计 15520/10128/5392/10324、指定样 3676/2432/1244/2516。265 A/B 入账为 88 版的 15870/10416/5454/10612 与 3756/2488/1268/2572，保留 223 原版和 224 补 223。旧技术前 110 项首序涵盖 87 个物、1649 字段，加直接补证九项到 1658；U261/262/263 的首序另为 13/14/15。113 项各自保留限定 ID、候选、首取人、原顺序、实际原返与技术待证状态。本期若真的出现新技术门，实际 COMPARE 后才由本期作者取 FIRST 原返回应有字段；无门据实记候选/独判，各与既有文书分列。

## 原件目录与实际证位

L 表示 refs/heads/agent/MYOS2-LEAD-002 在 6a02edaf7832 的冻结树，X 表示 refs/heads/claude/dazzling-cori-q0dnyt 在 c5c307125ad0 的冻结树，S 为上述 time。这些提交能直接读出表内 Blob。I265 指署名原稿的内部物理行，其行 1 是原稿标题；265 外稿发表后另核内稿起点，再换算外稿行及字节。全件与局部的五数都保留原尾。

| 原件 | ref/提交 | 仓库路径 | Git Blob | 含尾五数 |
| --- | --- | --- | --- | --- |
| Efi | S a039d9803ade | mykernel/block/efi.h | 1b37e8e462de | 3884/116/0/370/14ec5a746f96 |
| Old | S a039d9803ade | mykernel/include/linux/fs/MBR.h | 3ae0c4942635 | 840/34/0/39/db39c839af1a |
| CF | S a039d9803ade | mykernel/scripts/options_flags.cmake | 6019436417ad | 2658/84/0/87/67d64e8ae02f |
| PN | S a039d9803ade | mykernel/debug/panic.c | 2e9d5b195559 | 6472/213/0/210/08104a5fa836 |
| CV | L 6a02edaf7832 | agent-workspace/conventions.md | ca21465d1319 | 6041/63/0/0/78cf52c177ed |
| PR | L 6a02edaf7832 | agent-workspace/tasks/00-gpt-task-protocol-v2.md | ebb0e304cf48 | 10239/117/0/0/3a38f239f4a8 |
| R63 | L 6a02edaf7832 | agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md | 2dd70d822b3b | 6281/79/0/0/a60f26834a71 |
| C321 | L 6a02edaf7832 | agent-workspace/lead/MYOS2-LEAD-002/321-kernel-gpt-entry-extents-contract.md | 8e38eed80aaf | 55338/473/0/7/d97fdfcced7b |
| C333 | L 6a02edaf7832 | agent-workspace/lead/MYOS2-LEAD-002/333-kernel-edd-boot-disk-fields-contract.md | 295f1e903430 | 58096/447/0/0/3db251d6fc04 |
| C334 | L 6a02edaf7832 | agent-workspace/lead/MYOS2-LEAD-002/334-kernel-statx-metadata-views-contract.md | 55305e8a9a1c | 60577/645/0/0/999920e502be |
| C335 | L 6a02edaf7832 | agent-workspace/lead/MYOS2-LEAD-002/335-kernel-x86-boot-image-fields-contract.md | acbf58a9d2ed | 60338/625/0/0/d9ae2208a9fd |
| AD173 | L 6a02edaf7832 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173-review.md | a4396779acd4 | 30736/287/0/0/99f271467166 |
| AD245 | L 6a02edaf7832 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-LINK-POWER-FIELDS-245-review.md | 79d6e7fabe27 | 143409/613/0/0/f88f3eb4f472 |
| AD246 | L 6a02edaf7832 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-LTR-L12-THRESHOLDS-246-review.md | 1ce26bc394dd | 205720/625/0/0/16f124b6f74c |
| AD247 | L 6a02edaf7832 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-DIRECTORY-TIME-FIELDS-247-review.md | b7c6bb58f22e | 238736/589/0/0/45db09bc585a |
| AD250 | L 6a02edaf7832 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-SRIOV-VF-GEOMETRY-250-review.md | ea5c3bb6a5bf | 177918/649/0/0/a5c6376db0f9 |
| AD260 | L 6a02edaf7832 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-IDENTIFY-CHS-ROUTING-260-review.md | 71cd82e50906 | 368923/1100/0/0/13a54f20645f |
| AD263 | L 6a02edaf7832 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-EDD-BOOT-DISK-FIELDS-263-review.md | 8820fae01dda | 92165/832/0/0/2534fdf27946 |
| AD264 | L 6a02edaf7832 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-STATX-METADATA-VIEWS-264-review.md | 73975f5f4d05 | 61875/551/0/0/24d6db4f21b3 |
| D245 | X c5c307125ad0 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-power-fields-245/deferred-findings.yaml | 9e9a2d64b995 | 4357478/617/0/0/7c0c9c2ff009 |
| D246 | X c5c307125ad0 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-ltr-l12-thresholds-246/deferred-findings.yaml | e42c1a0a24d7 | 7398884/800/0/0/8bf078e0201b |
| D250 | X c5c307125ad0 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-sriov-vf-geometry-250/deferred-findings.yaml | a4894c368943 | 4863308/2609/0/0/ed62a2b04864 |
| D251 | X c5c307125ad0 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-gpt-entry-extents-251/deferred-findings.yaml | b780abccb88e | 6317915/13758/0/0/b8afb50f102a |
| D252 | X c5c307125ad0 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-bpb-geometry-252/deferred-findings.yaml | e1b528266625 | 5106268/10619/0/0/77ab9b1e12d5 |
| D253 | X c5c307125ad0 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bridge-bus-numbers-253/deferred-findings.yaml | 43c08a41257b | 1546227/2035/0/0/9bc347a59e16 |
| A263 | X c5c307125ad0 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-edd-boot-disk-fields-263/facts-and-boundaries.yaml | a3f2f1a67d67 | 503298/283/0/0/dcfaa7d94f15 |
| B263 | X c5c307125ad0 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-edd-boot-disk-fields-263/kernel-edd-boot-disk-fields-paths.dot | 098ba80e4235 | 824395/1992/0/0/79e099a2c0a2 |
| E263 | X c5c307125ad0 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-edd-boot-disk-fields-263/evidence.md | 032c8949cf11 | 253202/610/0/17/22d2c751e915 |
| A264 | X c5c307125ad0 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-statx-metadata-views-264/facts-and-boundaries.yaml | d5f13ca30863 | 187039/779/0/0/a0c822b14342 |
| B264 | X c5c307125ad0 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-statx-metadata-views-264/kernel-statx-metadata-views-paths.dot | f230d1951d9d | 397278/1938/0/0/0d50a5515f82 |
| E264 | X c5c307125ad0 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-statx-metadata-views-264/evidence.md | 34e23b25ff8c | 567127/1161/0/168/46fb433e5e78 |
| M265 | X c5c307125ad0 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-x86-boot-image-fields-265/MANIFEST.md | ffbad8737286 | 49443/217/0/0/59208a719564 |
| T265 | X c5c307125ad0 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-x86-boot-image-fields-265/kernel-x86-boot-image-fields.md | 8cffb049e2f2 | 128835/167/0/0/13c0decf9905 |
| A265 | X c5c307125ad0 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-x86-boot-image-fields-265/facts-and-boundaries.yaml | 0a7da93626ee | 192715/937/0/0/4e68d45f2f6c |
| B265 | X c5c307125ad0 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-x86-boot-image-fields-265/kernel-x86-boot-image-fields-paths.dot | f5e0460e28e8 | 422766/1112/0/0/11343c6f5955 |
| D265 | X c5c307125ad0 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-x86-boot-image-fields-265/deferred-findings.yaml | d89d2ea66037 | 3468776/3587/0/0/efc556a5e732 |
| E265 | X c5c307125ad0 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-x86-boot-image-fields-265/evidence.md | 8a957e808055 | 960604/440/0/39/499001a2d0c3 |
| K264 | L 6a02edaf7832 | agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2027-01-01-statx-metadata-views264-reviewed-x86-boot-image-fields265.md | 736870dad296 | 17506/269/0/0/23d05afe4b65 |
| I265 | 具名内稿 采纳 | reviews/CORE-KERNEL-X86-BOOT-IMAGE-FIELDS-265-review.md 中的署名原件 | 未发表 | 60564/469/0/0/9fe4cd87682e |

针对六项续开，直接沿 D265.L3261、3262、3263、3264、3266、3268 的实际消费索引回原件。本席按登记提交、Git Blob、内外物理行与字节重新核了 94 个固定版本原物的 1567 个所列原窗。另从 E264 的 72 个实际 PAIR 重取 contract.shared_rule，与 C334 两个不同规则行逐对核。下表给十二项新增或仍需订正的原位，旧索引只用于找到原件。

| 原件 | 实取物理行、半开字节与五数 |
| --- | --- |
| Efi | L23–28 [722,892) 170/6/0/15/3f981f734cdc |
| Efi | L94–105 [3042,3687) 645/12/0/50/dc11be9a5207 |
| Efi | L108–114 [3689,3876) 187/7/0/22/5c5a45d7c33b |
| Old | L14–26 [398,683) 285/13/0/31/b114ffb5a972 |
| Old | L28–33 [684,819) 135/6/0/6/74186a7707bf |
| CV | L6 [264,460) 196/1/0/0/35a326e1d050 |
| PR | L22 [1763,1824) 61/1/0/0/face5cd8d85d |
| R63 | L62 [4520,4638) 118/1/0/0/faa48cf6310b |
| R63 | L74 [5487,5776) 289/1/0/0/5b7332ae86e9 |
| C321 | L92 [6522,6998) 476/1/0/0/5daa5e25dc35 |
| C333 | L93 [5699,6229) 530/1/0/0/db7b6e61287f |
| C333 | L95 [6230,6906) 676/1/0/0/6a12575c44ef |
| C333 | L111 [8917,9154) 237/1/0/0/fe99b53e5087 |
| C333 | L132 [10855,10984) 129/1/0/0/2a887d08c977 |
| C333 | L134–139 [10985,11557) 572/6/0/0/40f4e0fb39ca |
| C333 | L143–150 [12176,13103) 927/8/0/0/cb5c304c0517 |
| C333 | L171 [14919,15237) 318/1/0/0/8f2f71eae985 |
| C334 | L111–120 [8740,10166) 1426/10/0/0/e8b9377a43f8 |
| C335 | L172 [10194,10269) 75/1/0/0/313acad4e1f5 |
| C335 | L183 [10661,10739) 78/1/0/0/8e01b7ec1def |
| C335 | L195 [11593,11799) 206/1/0/0/2fd5f66800f7 |
| C335 | L197 [11800,11900) 100/1/0/0/c8c2378338d9 |
| C335 | L174–179 [10301,10634) 333/6/0/0/18ebef03fe16 |
| C335 | L185–191 [10771,11554) 783/7/0/0/cf56df3e4f75 |
| C335 | L208–213 [12836,13101) 265/6/0/0/b08cc5aa7be9 |
| C335 | L233–244 [14566,15410) 844/12/0/0/de4b57a68404 |
| C335 | L311 [25281,25889) 608/1/0/0/0b57e59c360a |
| C335 | L565 [50241,50518) 277/1/0/0/43180be38821 |
| C335 | L580–598 [54922,56703) 1781/19/0/0/7f7c8ec9eeec |
| AD173 | L63 [4278,4301) 23/1/0/0/1e3d9e59ddfd |
| AD173 | L66 [4366,4385) 19/1/0/0/4a3e6c5fca9a |
| AD173 | L148 [8714,9420) 706/1/0/0/78f3f36d511f |
| AD245 | L225 [23167,23403) 236/1/0/0/a31118302884 |
| AD246 | L279 [25286,25659) 373/1/0/0/2a7e26f3d7c4 |
| AD246 | L287 [26766,26999) 233/1/0/0/4102f21551a1 |
| AD247 | L127 [5899,6138) 239/1/0/0/728385386821 |
| AD247 | L131 [6174,6546) 372/1/0/0/3c5c166820fb |
| AD247 | L297–301 [22923,23368) 445/5/0/0/2b855aaaf18f |
| AD250 | L642 [176721,176953) 232/1/0/0/66487fe0acfe |
| AD260 | L100 [5377,5708) 331/1/0/0/46f33b9dcd1c |
| AD260 | L946–948 [234864,237113) 2249/3/0/0/21e2e4e1be75 |
| AD263 | L107 [4729,5148) 419/1/0/0/d8248b77f1ef |
| AD263 | L734 [78888,79055) 167/1/0/0/b7183da5a3a9 |
| AD263 | L814 [90382,90535) 153/1/0/0/d6e491520565 |
| AD264 | L112 [4901,5341) 440/1/0/0/05f0c31435a7 |
| AD264 | L348–351 [29015,29539) 524/4/0/0/9decaca84c6f |
| D245 | L31 [424335,424345) 10/1/0/0/39aa2357cd34 |
| D246 | L41 [470775,470785) 10/1/0/0/39aa2357cd34 |
| D250 | L740 [12435,12444) 9/1/0/0/2a93c9d12f1c |
| D250 | L2609 [4863163,4863308) 145/1/0/0/68da07de9fbe |
| D251 | L459 [32285,32304) 19/1/0/0/c4d247c32f08 |
| D252 | L404 [32195,32214) 19/1/0/0/985538ae41e0 |
| D253 | L1461 [53747,53759) 12/1/0/0/4cbdd88d97c5 |
| A264 | L610 [15286,16118) 832/1/0/0/e7328f140297 |
| A264 | L688 [90569,91424) 855/1/0/0/e659ce7dc3ef |
| B264 | L1203 [48119,49969) 1850/1/0/0/1a7588dc5d1c |
| B264 | L1547 [203244,204172) 928/1/0/0/3a175ff59c7f |
| E264 | L591 [15229,18289) 3060/1/0/0/53b3d270f31c |
| E264 | L690 [256653,259147) 2494/1/0/0/2fd885771df0 |
| M265 | L88–90 [4023,5105) 1082/3/0/0/64d9a6c8a72d |
| M265 | L103 [8792,9104) 312/1/0/0/ecc0150b6715 |
| M265 | L194 [29833,37818) 7985/1/0/0/6204e377750b |
| M265 | L201–206 [38023,47329) 9306/6/0/0/d6001f356818 |
| T265 | L88 [14048,14558) 510/1/0/0/397a9d383236 |
| T265 | L102–120 [15970,71861) 55891/19/0/0/dc101c398266 |
| T265 | L126–144 [71984,127397) 55413/19/0/0/91cbb1f33e42 |
| T265 | L146–161 [127398,128075) 677/16/0/0/eeef37023041 |
| T265 | L163 [128076,128508) 432/1/0/0/1152113ed789 |
| A265 | L762–766 [28983,33241) 4258/5/0/0/87e52efb99cf |
| B265 | L1109–1110 [421344,421757) 413/2/0/0/ba1addb6271d |
| D265 | L3253–3256 [1476117,1476259) 142/4/0/0/c76c10d8052a |
| D265 | L3261 [1476672,1506384) 29712/1/0/0/a690563f2f6c |
| D265 | L3262 [1506384,1623985) 117601/1/0/0/f8207b9c2382 |
| D265 | L3263 [1623985,1628316) 4331/1/0/0/36961e581f6b |
| D265 | L3264 [1628316,2338829) 710513/1/0/0/f80452212215 |
| D265 | L3266 [2844414,2886008) 41594/1/0/0/5abe44ba6a4f |
| D265 | L3268 [2889592,2960542) 70950/1/0/0/1a44a85cbbe1 |
| D265 | L3576–3579 [3208530,3279594) 71064/4/0/0/6200fe293470 |
| D265 | L3309 [3016346,3017019) 673/1/0/0/de018e08ec51 |
| D265 | L3468 [3136903,3137568) 665/1/0/0/b4a591face15 |
| D265 | L3469 [3137568,3138233) 665/1/0/0/ac81ce7fd5a8 |
| D265 | L3470 [3138233,3139347) 1114/1/0/0/3c0f3cfebb2a |
| E265 | L313 [947791,953646) 5855/1/0/0/0fed65fb9105 |
| I265 | L114 [11655,11893) 238/1/0/0/adbdaf89893e |
| I265 | L116 [11894,12153) 259/1/0/0/e16061d44981 |
| I265 | L118 [12154,12380) 226/1/0/0/3caf6f05ccbf |
| I265 | L120 [12381,12719) 338/1/0/0/9b73b290d98e |
| I265 | L124 [13035,13323) 288/1/0/0/1c6de919c5a1 |
| I265 | L128 [13553,13899) 346/1/0/0/47401cfb4e69 |
| I265 | L140 [15059,15426) 367/1/0/0/ede30d70a36a |
| I265 | L142 [15427,15775) 348/1/0/0/339f203618a2 |
| I265 | L144 [15776,16058) 282/1/0/0/25408e118ad1 |
| I265 | L146 [16059,16402) 343/1/0/0/7f76f0636702 |
| I265 | L148 [16403,16680) 277/1/0/0/c73898dfb27d |
| I265 | L150 [16681,16975) 294/1/0/0/9c1b88f4699e |
| I265 | L158 [17705,18092) 387/1/0/0/6d7daa16d780 |
| I265 | L166–184 [18604,19999) 1395/19/0/0/8d3e42a556b1 |
| I265 | L190–199 [20253,21461) 1208/10/0/0/d8de664a3722 |
| C333 | L141 [11558,12175) 617/1/0/0/3b0115cc2fcd |
| C333 | L145–150 [12298,13103) 805/6/0/0/e1e098679c0e |
| AD263 | L764 [82351,82508) 157/1/0/0/7b7aac1d2410 |
| AD263 | L820 [90860,91165) 305/1/0/0/8a7ffccf80cb |
| I265 | L247–250 [25159,25778) 619/4/0/0/dc548fc89141 |
| I265 | L252 [25935,26090) 155/1/0/0/735bca94973c |
| I265 | L254 [26246,26401) 155/1/0/0/23679473ada5 |
| I265 | L260–265 [27181,28099) 918/6/0/0/d9371035492e |
| I265 | L292–312 [32441,35816) 3375/21/0/0/df3e8815b820 |
| A265 | L871 [124104,125108) 1004/1/0/0/152d0792c2d3 |
| A265 | L917 [169768,171194) 1426/1/0/0/af9394c915ab |
| A265 | L925 [178127,179571) 1444/1/0/0/f180bc2ff317 |
| A265 | L936 [190293,191719) 1426/1/0/0/3a6b91d6c0c4 |
| B265 | L867 [227914,229786) 1872/1/0/0/74e0d99d4f05 |
| B265 | L1038 [361551,363230) 1679/1/0/0/103a63e78722 |
| B265 | L1068 [386925,388622) 1697/1/0/0/9555504a43c9 |
| B265 | L1108–1110 [419665,421757) 2092/3/0/0/f1c6562f1d07 |

## 成果六件与复核时点

待另核恢复、实派作者后，唯一结果目录为 `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mbr-partition-records-266/`。六件的独立头部各含 task_id、track_id、followup_id、record_type、evidence_class、produced_by、model_per_owner、上海日期、固定提交、状态、实际 inputs_read、open_questions、本人规范名/原生实例与原生轮。以固定对象、文件、Blob、原键、行、半开字节、含尾五数定位，Git Blob 与内容短签分列。每件仅列实际消费，给真实范围和本侧值、覆盖与原始默认列，整表导航与实际取用单列。

| 文件 | 开工后的成品验收 |
| --- | --- |
| MANIFEST.md | 列目录及六名、另五件真实冻结 Blob/全字节数/五数、本人首 G00 和阶段签。保留本合同与实际裁定/检查点、三 ref/两探针、开工原句及 P1–P13 结果。对 11 案、各组、整图、指定样及按列汇总分别登记真实出处。 |
| kernel-mbr-partition-records.md | A/B 各 11 行案表，按选定槽、尾、格列本侧图键/实坐标/类型/结果/根/事件、E 对应 PAIR。在独立面板给按格号、按案与按组计数及分母。 |
| facts-and-boundaries.yaml | 自持 A 具名默认和覆盖输入，145 格分别记录叶/上游候选、顺序、实取/访空及未访、主辅实边、全字段坐标、直接与最终首因和有型事件。 |
| kernel-mbr-partition-records-paths.dot | 自持 B 升址底字节和本侧覆盖。145 格、每个用到的物理端点与上游，逐条实箭头为消费→依赖。对节点及分行箭头分别标原键、实际行和物理窗，保持原序、前缀、缺字节和未访后缀。作为文本复核。 |
| deferred-findings.yaml | 接 265 裁后 188/12/113/313，另列真实 266 作者冻结的独立四数。十二项逐案证据/缺口、7 个本版新闭、26 个原闭保全、各组各版及 113 个技术门均保留各自原人原签。索引一件多键，多消费直达对应原行/子对象；阶段和当期作者候选分列。 |
| evidence.md | 从已冻 A/B 实际重开 145 个 PAIR，逐对列双方源键、图行和实际箭头行、半开字节与五数、T 原案行、合同共同规则、本侧底表与本案覆盖、原类型与值或根/事件。有首缺时同时给每侧实际第一原因和物理终根。E 的 inputs_read 指实际已冻的两图及实用位置。十二个正式 Q 槽与普通坐标各列。 |

P1 对各成品及发布摘要扫私人路径、凭据和连续长摘要。P2 按 Q01–Q12 从定义内部逐字实取，列 path::symbol、锚链、命题、实际消费、1–5 行原文和末 LF/TAB 确证。P3/P4 亲核三个原 ref 与树项、两处文字探针及实际读取通道。P5/P7 分列固定声明、模型推断、外部事实和同次运行待证。P6 从完工的 E 原围栏逐个核原字节，合同目标 12/12/0；漏项或引文不支持命题时按实降级。P8 分列原冻结、追加勘误、受方独判和主线采纳。P9 仅允许阶段二文书复核，完整本机 P9 与项目运行记 NOT_RUN。P10 从两件原图核每格真实箭头、候选、实访与展示事件。P11 由实际独立各席在其原处阅读、取证及签署。P12 限固定文本与普通值；项目程序脚本、预处理、编译链接、Graphviz、VM、实机、真实 I/O、安全测试与密码分析不在授权内。P13 的每笔原生计量给最近和最大单次输入两条，各记原生序/物理行/UTC/行签、当次及当时累计六数、容量、可见型号/档位。六数依输入、缓存读、缓存写、输出、推理、总数；缓存写取 cache_write_input_tokens。

266 作者只有在 X19 五批核账后另次恢复实派、本席逐段原返全 28 项并确认末段、亲读实际新发 336、265 裁定（含 I265 全文）和本轮检查点之后，才由本人首次 G00。217 原时序保留，218 起读完再取首 G00。发生压缩，首操作只读本席读账、最后完整原返、最新后决、实际断点，独立返回再续。第 63 号实办时，各席按授权时点分别核 refs、固定/活动对象、旧树、单父六件净差、两 PR 正文及讨论/审查/行评各页直到空页，评论直取、唯一标记、Blob 和 Contents 各自回读。

形成 A、B 冻结时分别签本侧全部 145 格。COMPARE 另次亲取 290 格、145 对和实际双向箭头。若有合法新技术门，FIRST 取指定 62 格、首门原字段顺序与原签前载荷。D/T/E/M 各次签前另从已冻两图亲取 T02、H02、N03、N04 的全部指定样，双侧分别 31/22/9/22，合计 62/44/18/44，另核本件实际输入与输出。M 最终全文另次独立重开，发表后由同一作者作本人 G04 和停笔。各笔记实际采样、案格/边/端点/访序、原生序/物理行/UTC/行签、签时/精度、P13 两笔、规范载荷及含尾签件两签。规范载荷键序、UTF-8、分隔符和尾 LF 处理须可复算。

266 实际独审重算全图、各侧按列/案与指定样，逐项裁定文书、保全原闭、逐组各版、113 个技术待证及有无新门。每项独判、技术判/正式判、REPORT 正文/最终重开、自检与交回签前各自重取指定 62 格和当项证物。本批未来后继设计者在合同与交回两次分别重开本批六件、本人作者停笔与 G04、原始独审和真正采纳及两图指定样，只对本人的实际取得署名。主线独自采纳及串行发表。

## 开工固定原句和五批核账

265 开工时的以下四个直接原窗，固定于 lead 6a02edaf7832。266 的 MANIFEST 在实际开工时另取当时真实 lead，保留同一现场和当时字节。

CV.L6 · [L6](https://github.com/08822407d/MyOS2/blob/6a02edaf7832/agent-workspace/conventions.md#L6) · [264,460) 196/1/0/0/35a326e1d050

> 2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。

PR.L22 · [L22](https://github.com/08822407d/MyOS2/blob/6a02edaf7832/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L22) · [1763,1824) 61/1/0/0/face5cd8d85d

> ## P2 · 引文锚定（每条 [VERIFIED] 的最低要求）

R63.L62 · [L62](https://github.com/08822407d/MyOS2/blob/6a02edaf7832/agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md#L62) · [4520,4638) 118/1/0/0/faa48cf6310b

> 多个不同文件的顺序写入不得假装原子完成；最终以整体净差异和完整回读为交付标准。

R63.L74 · [L74](https://github.com/08822407d/MyOS2/blob/6a02edaf7832/agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md#L74) · [5487,5776) 289/1/0/0/5b7332ae86e9

> “GitHub暂态异常不因一次失败直接停工；先核远端是否已写成，再按63号间隔重试，通常首次加三次。保持expected-head/force=false；未知并行写入不覆盖。记录实际重试和回读结果，不能把工具缺失推断成没有仓库权限。”

265 作者 G04 后 PR17 实账 1039/4671。本次三件拟发 12 个正项，其中 10 项移出原负账；零命中复核 134 项，其中 120 项新增。实际发表且独立回读后预期 1051/4781。历史正项不重发，不回填为负。266 只预列 TASK_RELEASE 和 FIVE_BATCH_HOLD 为正。具体作者与独审均未派，未开始执行。

本次发表前窗计 4/5，X19 换代计 4/20。265 三件实际回读后才记 5/5、5/20，先对本窗五批的各次发表、实配、进度、API 与全量实际用量核账。X19 随后核实 Owner 后决及在途，依同一 261–270 十批令另轮办理 266–270。270 裁定、检查点及 271 合同发表回读后再暂停，271 等 Owner 在 X19 原处另令。若 280 后仍有工作，办二十批交接；300 或提前完成即止。X19 为唯一协调和未来串行发表人，业务写者目前为空。

## 设计者实读与技术设计来源

本人规范实读 28 项、13 段，末段至第 572 行；读账含尾短签 ed311eabfabf。各段原生序依次为 47, 52, 57, 62, 67, 72, 77, 82, 87, 92, 97, 102, 107。正式三件的七段、265 原审的三段、独审交回与采纳移交的共同全文又计十一段；两份移交记录逐字一致，主线决定另读 REVIEW_ADOPTED。

| 原件 | 实读行 | 段签 | 实返原生序/物理行/UTC/行签 |
| --- | --- | --- | --- |
| C335 | 1/314 | 86ee936420df | 147/148/2027-01-01T06:24:46.340Z/8f58c9feae28 |
| C335 | 315/569 | f6aa0e4dd0cc | 152/153/2027-01-01T06:24:48.497Z/c250e6f57d49 |
| C335 | 570/625 | 497f3d331d78 | 157/158/2027-01-01T06:24:50.444Z/e88530cad11e |
| AD264 | 1/315 | 7b51c3b670db | 162/163/2027-01-01T06:24:52.318Z/ced985f50350 |
| AD264 | 316/487 | c24c7ab40bfb | 167/168/2027-01-01T06:24:54.820Z/3b5d1a8024d0 |
| AD264 | 488/551 | 40a2a314e77b | 172/173/2027-01-01T06:24:58.045Z/8c22a2eb8532 |
| K264 | 1/269 | 23d05afe4b65 | 177/178/2027-01-01T06:25:00.317Z/6cdfeb711321 |
| I265 | 1/251 | 825c99e453ad | 182/183/2027-01-01T06:25:02.286Z/c9a8b31a7b6c |
| I265 | 252/403 | 9db1e29bfc46 | 187/188/2027-01-01T06:25:04.399Z/63f50d3b02cc |
| I265 | 404/469 | c03ef24330eb | 210/211/2027-01-01T06:26:51.903Z/82db8264e244 |
| 独审交回及采纳移交 | 1/763 | 174b78bbaf2a | 215/216/2027-01-01T06:26:54.593Z/f08ef43baa0c |

MYOS2-A-X19 委托 OpenAI Responses API 整项技术设计，候选 c91a2a1fa572、收据 4c652f62f3c3，gpt-6.2-astra / max。收据载输入 27141、命中 0、缓存写 27138、输出 25157（含推理 20172）、总计 52298，估算 1.277684 美元，未载实际扣款。本设计席自身 API 调用为零。

本人采用候选的两份独立底表、十一案覆盖、九处直接缺值、低位后缺处理以及对两份 MBR 声明的边界。先按原方案独立算出每侧 418/403/15/403、9 个直接缺和 6 个传播，再仅保留本合同指定的槽或表尾。T01、T04 全读四槽，N03 仍另读紧邻的尾签。这样每侧去掉 273 个重复的有型展示，保住九处直接缺、六个传播及四个槽位。按新矩阵分别从具名和字节表重算 145 对、各列的布尔和零、所有访问及 62 格指定样。十二个正式槽的位置、265 独审采纳、十二项补证、签署流程及五批时点均按本人所读原证独立确定。

## 合同原稿署名

MYOS2-LEAD-002-CODEX-DESIGN-266，实例 01a2cfea-2e44-70d1-bf5a-6a68511f6a94，原生轮 01a2cfea-31f4-7c11-9ba7-000e6df12ffe。客户端 gpt-6.2-astra / max，后台 UNATTESTED。上海实签 2027-01-01T14:39:58.920597+08:00。签前独立重开 265 已发六件、作者交回和本人 G04 停笔凭据、具名独审原稿及交回和 X19 实际采纳，并重开两图 R03、F04、F07、J04 共 80/56/24/56。签前正文为 54532/520/0/0/320b5017a7c4，含原行和外置箭头的样本短签 69f96705ca4e，签前原返 528/529/2027-01-01T06:39:47.771Z/4dd4475540b5。规范签 bfa233c417d6、含尾签件 473d1a36059b。规范载荷取排序键、紧凑 UTF-8 JSON、无尾 LF；签件加规范签后取原键序缩进两格 UTF-8 JSON 并留一尾 LF。

| P13 | 原生序/物理行/UTC/行签 | 当次六数 | 当时累计六数 | 容量 |
| --- | --- | --- | --- | --- |
| 最近 | 529/530/2027-01-01T06:39:47.772Z/5d892cb6562c | 156711/155834/0/56/11/156767 | 8717964/8356103/0/40897/5646/8758861 | 258400 |
| 最大单次输入 | 188/189/2027-01-01T06:25:04.400Z/61c1ab2b4f7f | 240250/229373/0/34/0/240284 | 3964453/3744083/0/4777/637/3969230 | 258400 |
