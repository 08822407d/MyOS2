---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
record_type: adopted_independent_review
produced_by: MYOS2-A-X19
evidence_class: 固定发表回读、独审原件与设计交接
status: final
publication_assignment: MYOS2-A-X19（流程核验、采纳和发表）
model_per_owner: gpt-6.3-astra / max
backend_attestation: UNATTESTED
date: '2027-01-01'
date_timezone: Asia/Shanghai
base_snapshot: time @ a039d9803ade（短12）
source_pin_short12: a039d9803ade
phase: 2
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/340-kernel-efi-boot-map-views-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-efi-boot-map-views-270/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-efi-boot-map-views-270/kernel-efi-boot-map-views.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-efi-boot-map-views-270/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-efi-boot-map-views-270/kernel-efi-boot-map-views-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-efi-boot-map-views-270/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-efi-boot-map-views-270/evidence.md
open_questions:
- R255-02
- R258-03
- R262-03
- R265-01
- R265-02
- R270-01
- R270-02
- R270-03
followup_id: CORE-KERNEL-EFI-BOOT-MAP-VIEWS-270
role_instances:
  coordinator:
    task_id: 01a2c207-c44a-7520-aa66-b4001b613d0c
    canonical: MYOS2-A-X19
    client_model: gpt-6.3-astra
    client_effort: max
    backend_attestation: UNATTESTED
  author:
    task_id: 01a2d120-6aa7-7771-8149-0c48d83275df
    canonical: MYOS2-LEAD-002-CODEX-EXEC-130
    client_model: gpt-6.2-sol
    client_effort: max
    backend_attestation: UNATTESTED
  review:
    task_id: 01a2d138-c095-7f31-b089-c1853c0ed8bc
    canonical: MYOS2-LEAD-002-CODEX-REVIEW-270
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
  design:
    task_id: 01a2d14f-5d66-7ec2-9d99-34de1ffd5937
    canonical: MYOS2-LEAD-002-CODEX-DESIGN-271
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
author: MYOS2-LEAD-002-CODEX-EXEC-130
independent_review_by: MYOS2-LEAD-002-CODEX-REVIEW-270
successor_design_by: MYOS2-LEAD-002-CODEX-DESIGN-271
published_by: MYOS2-A-X19
reviewed_exec_short12: b999d3a6c0d0
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
author_P6: 13/13/0
independent_recheck_P6: 13/13/0
independent_report_sha256_short12: f3c169bfad24
designed_contract_sha256_short12: 05bd5aa42eb1
D00:
- R255-02
- R258-03
- R262-03
- R265-01
- R265-02
- R270-01
- R270-02
- R270-03
closed_items: []
actual_exec_G04: PASS
lead_G04_at_publication: PENDING_POST_PUBLICATION
full_local_P9: NOT_RUN
---

# 第270批独立技术裁定与主线采纳

EFI 普通整数模型 180 对相符，A/B 各 180 格、157 有型、23 空、157 次展示，实际边 230/288；P6 13/13/0，技术定义体 12/12。旧五项文书续开；本批 R270-01、R270-02、R270-03 为开放文书，D00-270 OPEN。裁后 205/8/113/326，NO_NEW_GATE。

MYOS2-A-X19 已核对 340 号合同、b999d3a6c0d0 六件、作者本人 G04 与停笔、独审原件及其另签归类说明 63c8e3d16ef2，采纳独审原判。限定技术 PASS_BOUNDED_SOURCE_MODEL，正式 RETURN_DOCUMENTATION。R268-01、R268-02 在 269 已闭，本期保全，新增关闭零项。五项续开，新增 R270-01 至 R270-03。期末文档已闭 205 项、开放 8 项、技术待证 113 项。项目运行和完整本机 P9 均未做。第 271 批仅发布合同，等待 Owner 另令。

MYOS2-LEAD-002-CODEX-EXEC-130 已完成本人 G04 并 STOP_WRITING。[唯一作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-8280940989)

技术裁定原文由 MYOS2-LEAD-002-CODEX-REVIEW-270 提交。MYOS2-A-X19 核验版本、署名及范围后采纳。MYOS2-LEAD-002-CODEX-DESIGN-271 提交[后继合同](../341-kernel-nvme-queue-config-views-contract.md)。

以下为独审原件，SHA-256 短12 为 `f3c169bfad24`。

# 第 270 批 x86 EFI 启动记录独立审查

具名 MYOS2-LEAD-002-CODEX-REVIEW-270，原生实例 01a2d138-c095-7f31-b089-c1853c0ed8bc，原生轮 01a2d138-c847-7542-a9f9-465b55b8d110。客户端 gpt-6.2-astra / max，后台认证 UNATTESTED。主线 MYOS2-LEAD-002，跟进 MYOS2-LEAD-002-CORE-CHECK-01，本批 CORE-KERNEL-EFI-BOOT-MAP-VIEWS-270。以下时间采用上海时区，原生事件定位保留 UTC。

**限定技术 PASS_BOUNDED_SOURCE_MODEL。正式 RETURN_DOCUMENTATION。** 我从两套题给底表独立求值，核同 180 对查询、两侧 314 次有型展示以及 A/B 全部 230/288 条实际边。原有五项文书仍开，本批新增三项。裁后已闭文书 205、开放文书 8、技术待证 113，共 326 项。

D00-270 作者初冻为 `[]`，具名独判为 `[[R270-01,false],[R270-02,false],[R270-03,false]]`，合取为 OPEN。NO_NEW_GATE，FIRST 为 NOT_APPLICABLE_NO_CANDIDATE。旧 25 组为 18 闭、3 空、4 开；加入本期后 26 组为 18 闭、3 空、5 开。正式采纳交 MYOS2-A-X19。

## 本批三项文书退回

**R270-01 OPEN。** 五项补证和历版所用的 593 个固定对象、6,347 个物理窗均能回到原字节。我逐窗重算行号、UTF-8 半开字节区间及五数，并逐条检查 15,567 笔用途。9,608 笔承自 268、269 两套索引。本期新增 5,959 笔中，5,536 笔只有 `case_id` 与 `purpose`，423 笔只有 `period` 与 `purpose`，均缺逐用途的实际消费字段清单。这批用途分布在 565 个对象版、4,404 个不同物理窗，其中 997 窗没有同窗继承用途可供比较。合同要求原期、原键、实际字段和本期用途同时可追。

D L33 里 339 合同 L421 那一窗的本期用途只写 R262-03 后审及旧索引与逐项核证；D L617 里 269 A 图整件另列 269/270 和实际图版全文。前者的 D 原行 3,185 字节、短签 704ca22f8cf6，源窗 736 字节、短签 d4224c07ac7b；后者的 D 原行 575 字节、短签 6369ae991389，源窗 342,115 字节、短签 98cf356c01b5。判闭须逐用途接上当期来源、原键和实际字段，重新核两类用途与旧索引的对应；允许多用途共用同一物理窗。双签 34a55f31a0c0/011eaa8a0b4e。 [340 号合同 L297](https://github.com/08822407d/MyOS2/blob/4082b4409303/agent-workspace/lead/MYOS2-LEAD-002/340-kernel-efi-boot-map-views-contract.md#L297) [D 的合同用途](https://github.com/08822407d/MyOS2/blob/b999d3a6c0d0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-efi-boot-map-views-270/deferred-findings.yaml#L33) [D 的图版用途](https://github.com/08822407d/MyOS2/blob/b999d3a6c0d0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-efi-boot-map-views-270/deferred-findings.yaml#L617)

**R270-02 OPEN。** 合同 L142 定义本侧 BASE、点号、缺标及另一半词保留规则。T 的合同窗落在 L112–138、144–180、184–198、206–241；A 取 L144–161 与 184–198；B 取 L163–180 与 184–198；E 在 T 的四段外另取 L243–264。四件现行合同用源都跨过 L142。该行原字节 [11445,12033)，588 字节、1 LF、0 CR、0 TAB，短签 e10ead45438c。本席独算已按其语义识别两处给定未访高半及直接缺叶。判闭须让四件对该输入语义的实际用途分别定位到这行原字节；已有表头、原值、覆盖和物理行继续保留。双签 922493aa475c/564e6e812df0。 [340 号合同 L142](https://github.com/08822407d/MyOS2/blob/4082b4409303/agent-workspace/lead/MYOS2-LEAD-002/340-kernel-efi-boot-map-views-contract.md#L142) [340 号合同 L335](https://github.com/08822407d/MyOS2/blob/4082b4409303/agent-workspace/lead/MYOS2-LEAD-002/340-kernel-efi-boot-map-views-contract.md#L335) [T 合同用源](https://github.com/08822407d/MyOS2/blob/b999d3a6c0d0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-efi-boot-map-views-270/kernel-efi-boot-map-views.md#L28) [A 合同用源](https://github.com/08822407d/MyOS2/blob/b999d3a6c0d0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-efi-boot-map-views-270/facts-and-boundaries.yaml#L27) [B 合同用源](https://github.com/08822407d/MyOS2/blob/b999d3a6c0d0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-efi-boot-map-views-270/kernel-efi-boot-map-views-paths.dot#L28) [E 合同用源](https://github.com/08822407d/MyOS2/blob/b999d3a6c0d0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-efi-boot-map-views-270/evidence.md#L28)

**R270-03 OPEN。** 合同 L262 要求数值推演标明为 `MODEL`。T L319 已说明是普通整数模型，L338、340、342 给出具体推演，整篇 T 的 `MODEL` 字面命中为零。A L134、B L135 已各有该值。对 T 的推演段补一个范围清楚的 `MODEL` 标记并复扫即可判闭。T 已准确限定实机布局和固件观察，逐格数学结论成立。双签 4d575059848b/fa0339528f29。 [340 号合同 L262](https://github.com/08822407d/MyOS2/blob/4082b4409303/agent-workspace/lead/MYOS2-LEAD-002/340-kernel-efi-boot-map-views-contract.md#L262) [模型范围](https://github.com/08822407d/MyOS2/blob/b999d3a6c0d0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-efi-boot-map-views-270/kernel-efi-boot-map-views.md#L319) [数值推演](https://github.com/08822407d/MyOS2/blob/b999d3a6c0d0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-efi-boot-map-views-270/kernel-efi-boot-map-views.md#L338)

## 固定版本、停止回执与实物

本席重开 340 号合同、269 采纳所含上轮署名全文以及同发检查点，主线均固定于 4082b4409303。执行固定 b999d3a6c0d0，唯一父 367d0fc19dec。逐路径比对 2,944 项旧非树条目的模式和对象号，新增六件后为 2,950 项。主线固定树 2,199 项，time 为 1,107 项，直连 master 为 1,256 项。

| 件 | 实际文件 | Git Blob 短12 | 字节/LF/CR/TAB/SHA 短12 | 来源对象/窗/用途 |
| --- | --- | --- | --- | --- |
| M | [MANIFEST.md](https://github.com/08822407d/MyOS2/blob/b999d3a6c0d0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-efi-boot-map-views-270/MANIFEST.md) | cb06378f9912 | 54467/2303/0/0/79bf766e2050 | 23/93/93 |
| T | [kernel-efi-boot-map-views.md](https://github.com/08822407d/MyOS2/blob/b999d3a6c0d0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-efi-boot-map-views-270/kernel-efi-boot-map-views.md) | 872314cd263a | 15003/430/0/0/72bb921b4fdf | 5/12/12 |
| A | [facts-and-boundaries.yaml](https://github.com/08822407d/MyOS2/blob/b999d3a6c0d0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-efi-boot-map-views-270/facts-and-boundaries.yaml) | 45910867e3e6 | 244752/846/0/0/31614781dc85 | 3/5/5 |
| B | [kernel-efi-boot-map-views-paths.dot](https://github.com/08822407d/MyOS2/blob/b999d3a6c0d0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-efi-boot-map-views-270/kernel-efi-boot-map-views-paths.dot) | 855225588468 | 370589/835/0/0/09e92a5e5e93 | 3/5/5 |
| D | [deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/b999d3a6c0d0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-efi-boot-map-views-270/deferred-findings.yaml) | fc8045a4de83 | 5898429/1933/0/0/f5abb6f2160a | 593/6347/15567 |
| E | [evidence.md](https://github.com/08822407d/MyOS2/blob/b999d3a6c0d0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-efi-boot-map-views-270/evidence.md) | cee184adf4e5 | 1057243/663/0/33/40536cb2c095 | 5/13/13 |

X19 发表后回读为 20:26:26。EXEC-130 本人 20:27:28 另取 G04，20:27:34.362800 停笔。两套回执绑定同一固定提交、活动提交及 API Blob，六件相等；PR16 讨论/行评/review 为 107/0/1，PR17 为 542/0/30，三类都至空页。本人核的是这两套已取回的回执和本机 Git 对象；实际远端检查由各自回执签名者执行。作者回执短签 b58315550b31，停笔回执短签 1b18b9bca5c1。 [唯一交付评论](https://github.com/08822407d/MyOS2/pull/17#issuecomment-8280940989)

## 两个固定输入与可复算的数值

A 按十六进制整词解析合同 L144–161。B 单读 L163–180 自己的列头、十进制整叶和有序半词；整词恢复为低半＋65536×高半。八个原词、Q、R 为 u32，S、M 为 u64。A 用高词左移 32 位后取或，B 另算 4294967296×高词＋低词。A 对正步长求整除、余数；B 为 Q、R 分别在 [0,4294967296) 折半求 k，以数学整数比较 k×b≤n<(k＋1)×b，每次最多 32 步。52 笔有值合成均可反拆，20 对有值商余均满足 Q×b＋R＝n、0≤R<b。

F1 的 S=81985529216486895，99=4×24＋3。F4 的 S=18446744073709551615、M=9223372036854775808、Q=0、R=1；F5 的商为 4294967295。F7 的 S/M 都是显示一次的数值零，Q/R 在有值零 b 停。B.M1.s0 与 B.M4.m1 的低半缺，分别保留未访的高半 35243、65244；B.M3.m0 先访低半 12816，第二条实边止于缺失高半。M5 首访缺 b，M6 取正 b 后访缺 n，二者是 P；M8 的 n 自身为 D，Q、R 仅访 b=0，各自为 G，最终缺根均为 null。

A 从供应端到消费格，B 按 DOT 文字箭头从消费格到供应端。我逐个比较原叶模型位/字节窗、实体节点、候选序、已访前缀、未访后缀、直接停点、终叶、带值守卫、实际起终点及本格一基边序。E 的 180 行都与两图和 T 本案行相合，核实 A/B 物理窗共 870/1,102 次引用。各侧 27 个数值零来自 19 个原词、3 次合成、5 个商余。D/P/G 均保留声明型，值和展示为空，展示事件为零。 [配对原行](https://github.com/08822407d/MyOS2/blob/b999d3a6c0d0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-efi-boot-map-views-270/evidence.md#L369) [逐案结果](https://github.com/08822407d/MyOS2/blob/b999d3a6c0d0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-efi-boot-map-views-270/kernel-efi-boot-map-views.md#L354)

| 侧与范围 | 格/有值/直接缺/传播缺/零步长/空/展示/零值 | 原叶边/上游边/实边 | 声明叶数 | 物理窗 |
| --- | --- | --- | --- | --- |
| A whole | 180/157/9/8/6/23/157/27 | 120/110/230 | 120 | 530 |
| A sample | 48/40/3/3/2/8/40/3 | 32/29/61 | 32 | 141 |
| B whole | 180/157/9/8/6/23/157/27 | 178/110/288 | 180 | 648 |
| B sample | 48/40/3/3/2/8/40/3 | 47/29/76 | 48 | 172 |

指定 F4/M1/M6/M8 共 48 对。A/B 的 141/172 个原叶、格和实边原窗按各图物理序连接，再接 E 的 48 行，字节短签 fdf60dc21063。两侧全域共 360 格、314 有值、46 空、314 次展示。按上游供应 s0/s1/m0/m1/b/n 归并，两侧均为 15/14/15/14/30/22。

## 来源与技术引文

time a039d9803ade 和直连 master 265f8a5a04cd 的 Z、I、X、L、CF、PN 六件按路径等字节。历史 e8e60cd19540 无 Z，I/X/L 三件同 Blob；CF L40–41 在历史取 large、fPIE 与 freestanding，现行 L41 取 kernel、fno-pie、fno-pic。PN L79 历史取 raw_smp_processor_id()，现行取 smp_processor_id()。三版 I 完整 874 字节、38 个 LF、39 个物理行，尾字节 2f；CF 和 PN 的实际尾字节为 29、7d。

Z 内层 efi_info L98–107 有八个 __u32，外层 boot_params L121–168 的 packed 在外层结尾，L139 与下一成员 L140 的注记分别为 0x1c0、0x1e0。I L14 为条件行，L27 为 unsigned int 的 __u32 类型声明。X L5 另有自己的 include 路径，L34、35 的两个宏位于给定 UAPI 头。八个四字节模型窗自 [0x1c0,0x1c4) 连至 [0x1dc,0x1e0)。S/M 各由两段不相邻的原词窗合成。签名与版本仅按原词展示；ABI、实际包含链、固件地址、真实描述符与条目数都待证。

P6 按 M/T/A/B/D/E 原字节分别为 1/0/0/0/0/12。M 的 L2206 是规程题名，E 的十二个技术槽均在所称定义体内。实扫 13/13/0，定义体 12/12。下面两列 SHA 都包含对应原窗的尾 LF。

| 槽及支持的类型 | 父定义 | 源码行/字节半开窗/短签 | E 标签至闭栏/短签 |
| --- | --- | --- | --- |
| Q01 成员声明 | efi_info | 99/99 [2267, 2296] 925332eaeccd | 557/560 a3959f067e79 |
| Q02 成员声明 | efi_info | 100/100 [2296, 2315] 0a6a25d92878 | 566/569 1e59dbee924f |
| Q03 成员声明 | efi_info | 101/101 [2315, 2340] c28ac73f37e0 | 575/578 0f26a71fefa1 |
| Q04 成员声明 | efi_info | 102/102 [2340, 2368] ae1f45bcacdd | 584/587 000591e6d3e2 |
| Q05 成员声明 | efi_info | 103/103 [2368, 2387] 16cf28ad83f7 | 593/596 8bf405f92948 |
| Q06 成员声明 | efi_info | 104/104 [2387, 2411] 8478d5856869 | 602/605 1d8d1b0111bb |
| Q07 成员声明 | efi_info | 105/105 [2411, 2433] 84809d296779 | 611/614 62f7e727c536 |
| Q08 成员声明 | efi_info | 106/106 [2433, 2455] 0f937de1a9b2 | 620/623 72d9e2b9b551 |
| Q09 外层注记 | boot_params | 139/139 [3560, 3601] 4024f9ed7ded | 629/632 69fcfa8f4950 |
| Q10 外层注记 | boot_params | 140/140 [3601, 3634] ba8e52280a01 | 638/641 3f56d7198467 |
| Q11 标量宏 | __cpu_to_le32 | 34/34 [1661, 1718] f9ed5d6e2310 | 647/650 9ba21c3d5cb1 |
| Q12 标量宏 | __le32_to_cpu | 35/35 [1718, 1775] a7358ccd70df | 656/659 45589d1f10fa |

## 五项历史文书及旧判

**R255-02 OPEN。** 236–243 各期的 FIRST/D/T/E/M 共 40 笔。32 笔缺原时，40 笔缺同期原返和两签。56 份后期旁证、244.FIRST 的合并原值 104/86/18/86 均已复开。判闭须逐笔补原人、轮、可证时间、实际两图样本、原返和同阶段配对签。

**R258-03 OPEN。** 17 组 171 版的原行、表头、原列顺序和原序链均从固定发布字节复取。29 版为直接 JSON，142 版按原列文字留存，87 版没有原生栏。19 份首判另核；判闭须逐版补同期签者、时间、原返和缺少的两签，保留当时解释精度。

**R262-03 OPEN。** 固定 9bb78cf23db5 的 M/D/E/A/B/T 原索引命中分别为 4/38/13/3/3/4；我用七个原字面词扫相同六件，得到 2/1/0/0/0/1。245、246、251、252、253 的初空实例及 250 的后审分期保留。250 作者初冻的独立候选根、原字段型值和同阶段签时仍均为 null，须由原版同期证物补齐。

**R265-01 OPEN。** 265 版缺原人或实例 30、缺原轮 135，其中 94 笔已有定位。40 个原阶段尚缺。至 268 的四阶段账 160/15252/3146/119/1/40；按 269 的 D/T/E/M 各 208 格、有四个实定位，加指定组 208，得 164/16084/3354/123/1/40。旧 266.M 与 M_FINAL 回原审 L357、358 两处；269 的 A、B、COMPARE、M_FINAL 单列。判闭须补每个原期所缺的身份、时间、原返和两签。

269.M_FINAL 取 EXEC-129 正式共享自检的 `stage_signatures.M_FINAL`。签时 19:04:28.230611，原返 590/591/2027-01-01T11:04:24.181Z/c14e6e7702c1，规范签/含尾签件 e6f780621c53/bb927077e85b。该项绑定 M 的 60,898 字节与短签 672b0b05c38e。269 指定图样 A/B 原作者口径为 263/285 窗，本次全声明口径为 263/286；额外一窗是 B.M5.d.high 的给定未访分量。该取证核的是正式共享字段和固定目标，分离的旧签件原文未由本席另取。

**R265-02 OPEN。** 210 个文书逐员回源；205 个旧员内有 185 份空首数组，另有 267/268 新增 3/2 员。219 个不同首诊物理窗覆盖 210 员。199 员至少缺一项，同期签引用/原身份证物/时间精度/独立首证定位分别为 192/13/6/8，可重叠。R181-02 在 09e2f34ac907 的 35ba6a779da5 L194，820 字节、短签 d519e98273f2；L192 属 R181-01。R173 首时仅有日期；R260、R263 保留能从原件定位的微秒。单份公开措辞掩去的诊断原行由固定源窗复核，1,519 字节、短签 962c9803f48a。判闭须逐员补齐所缺同期栏。

**R268-01、R268-02 继续 CLOSED。** 269 原审已分别核强制引文原期与现行定义体、三版源文件前缀加末物理行的完整复合。D269 L485–486 保留作者当时记录，M269 L204–214、E269 L508–520 和 269 具名原判给出判闭依据。269 作者冻账 203/7/113/323，原审与 X19 采纳为 205/5/113/323。270 作者初冻承接 205/5/113/323。照料人 MYOS2-A-X19。

D269 的原直接索引 426 对象/2529 窗/3531 用途，D268 的存档索引 363/4178/6077。54 期、96 图版至 269 的全域合计 17464/11806/5658/12002，指定样 4290/2882/1408/2966。113 个技术待证逐员保留，原始门/首物 110/87，字段原序 1649＋9＝1658；U261-01、U262-01、U263-01 各 13、14、15 项。

## 分工与实读

本席先独判冻结，短签 b381ce01ce19，上海 20:42:08.959195，初判 R270-01 OPEN。随后实读 X19 交来的 79 行 OpenAI Responses API 独审候选，gpt-6.2-astra / max，正文短签 856c53841e8b，回执短签 83423d04b888。输入 56,418，缓存命中 0、写入 56,415，输出 28,267，内含推理 24,363，总量 84,685，回执估算 1.694854 美元，实扣未载。本席 API 调用为零。

候选独算的 15 案与按列合计经本席的真实双图核同。采纳候选指出的 L142 用源、L262 文字差别，亲查 T 并把 L142 核到 A、B、E，形成 R270-02、R270-03。I14/I27 的提醒已从原文确认，T 的区别准确。候选未获实图、D、E 及实际停笔回执，本文的图端点、P6、历史与发表结论均来自本地固定对象及双方回执。

规范与接收材料共 28 项、13 段。另从 4082b4409303 重取合同、含原审全文的裁定和检查点共八段。每次原文返回后另次确认，包括末段；以下短签基于含尾 LF 的原生日志行。

| 材料 | 原文范围 | 原文短签 | 原返序/物理行/UTC/含尾短签 |
| --- | --- | --- | --- |
| 规程 1 | 1.L1–294 | 2572866c50dd | 53/54/2027-01-01T12:28:36.462Z/8194297fcbed |
| 规程 2 | 1.L295–466 | 50a39cde6a89 | 58/59/2027-01-01T12:28:39.747Z/928e99f86000 |
| 规程 3 | 1.L467–610, 2.L1–7 | b8ab956abde1 | 63/64/2027-01-01T12:28:43.577Z/1fbab58d0560 |
| 规程 4 | 2.L8–52, 3.L1–63, 4.L1–117, 5.L1–108, 6.L1–5 | 5c307745f758 | 70/71/2027-01-01T12:28:48.694Z/3e339764c8d6 |
| 规程 5 | 6.L6–41, 7.L1–45, 8.L1–79, 9.L1–68, 10.L1–58, 11.L1–65, 12.L1–14 | 5a2b779fcd61 | 77/78/2027-01-01T12:28:52.168Z/c032ee480958 |
| 规程 6 | 12.L15–68, 13.L1–140, 14.L1–59, 15.L1–43 | 12e362f6ea25 | 82/83/2027-01-01T12:28:55.517Z/6f6e8a2874c6 |
| 规程 7 | 15.L44–67, 16.L1–122, 17.L1–17, 18.L1–26 | 1f1527b19171 | 87/88/2027-01-01T12:28:59.044Z/857983393c2d |
| 规程 8 | 18.L27–35, 19.L1–33, 20.L1–49, 21.L1–86 | 0fe61cdf115e | 92/93/2027-01-01T12:29:02.459Z/27d9a88eb6b6 |
| 规程 9 | 21.L87–94, 22.L1–44, 23.L1–86, 24.L186–205, 25.L445–586 | 06faebed264a | 97/98/2027-01-01T12:29:05.735Z/b645d4a29903 |
| 规程 10 | 25.L587–595, 26.L1–19, 27.L1–94, 28.L1–140 | 20662661e420 | 102/103/2027-01-01T12:29:08.968Z/c21c367b92e7 |
| 规程 11 | 28.L141–289 | 545aa9bcdad5 | 107/108/2027-01-01T12:29:12.524Z/d84f110f2452 |
| 规程 12 | 28.L290–438 | 71a18cd67781 | 112/113/2027-01-01T12:29:16.008Z/2b047379f2bf |
| 规程 13 | 28.L439–572 | 85b77ee3a047 | 117/118/2027-01-01T12:29:19.304Z/bc83e8264aa6 |
| 340 | L1–280 | 7887999eb2e6 | 151/152/2027-01-01T12:30:04.628Z/a44ff45a89b1 |
| 340 | L281–419 | fb8c3e193799 | 156/157/2027-01-01T12:30:08.342Z/56b08b6dcdd8 |
| 269 采纳及原审 | L1–268 | ec799660354f | 161/162/2027-01-01T12:30:12.062Z/e899bbbb3bc3 |
| 269 采纳及原审 | L269–508 | e5b77e6c5136 | 166/167/2027-01-01T12:30:15.459Z/7b1decdfe4e4 |
| 269 采纳及原审 | L509–741 | 5e89648839de | 171/172/2027-01-01T12:30:18.911Z/0a71fcd21351 |
| 269 采纳及原审 | L742–950 | 89bd1cb71d95 | 176/177/2027-01-01T12:30:22.259Z/4d40addc2bf3 |
| 269 采纳及原审 | L951–1048 | c16712496421 | 181/182/2027-01-01T12:30:25.685Z/92d3cbe43c3c |
| 检查点 | L1–240 | 7cb321d9daa6 | 186/187/2027-01-01T12:30:29.123Z/f647f598880a |

核实作者 A、B、COMPARE、D、T、E、M、M_FINAL 八签的规范 JSON 和含尾签件字节。A/B 的首次实物与原返各自独立。D/T/E/M 与 M_FINAL 的指定样各取 141/172 个 A/B 物理窗；末签另绑定 M 的完整 54,467 字节。

| 作者阶段 | 签时上海 | 原返序 | 规范签/含尾签件 |
| --- | --- | --- | --- |
| A | 2027-01-01T20:10:24.709362+08:00 | 254 | 6140abbcb4da/693342d90866 |
| B | 2027-01-01T20:10:24.790931+08:00 | 259 | 3a4ea94954dd/57044db613fd |
| COMPARE | 2027-01-01T20:10:38.012466+08:00 | 266 | 90432d3ca6b7/7ed8888136fc |
| D | 2027-01-01T20:22:23.648146+08:00 | 495 | 4e89ee6526da/eb5fa3980df4 |
| T | 2027-01-01T20:22:27.695566+08:00 | 502 | 07e435f29538/94773ed9eec0 |
| E | 2027-01-01T20:22:31.872808+08:00 | 507 | 3e7f65ba482d/e4a59eae3898 |
| M | 2027-01-01T20:22:36.242527+08:00 | 512 | fdcd010e3936/122c59a9936f |
| M_FINAL | 2027-01-01T20:23:54.137555+08:00 | 517 | 6edb96c1949a/56918785fab8 |

## 逐员与逐版签

各行关联本席正文阶段实取的对应原证物。D 行号指固定执行 b999d3a6c0d0 的 deferred-findings.yaml。原窗以提交、Blob、物理行标识；状态保留各版当期口径。阶段时序、证物集合和当期原返在逐员签内绑定。

### 文书现判

| 项 | 状态 | 270 D 行 | 本次直接出处数 / 首例 | 核证材料短签 | 本席规范签/含尾签件 |
| --- | --- | --- | --- | --- | --- |
| R255-02 | OPEN | 本轮判词 | 3 / 367d0fc19dec:411f9aad541d#L480-480 | 1ffd50ec36ed | 66f04cfa42e1/3884667a6f41 |
| R258-03 | OPEN | 本轮判词 | 3 / 367d0fc19dec:411f9aad541d#L481-481 | e87ef9284bb2 | 63078da3b7f7/48dd42b5bd34 |
| R262-03 | OPEN | 本轮判词 | 3 / 367d0fc19dec:411f9aad541d#L482-482 | 305c4472402f | 59862fbdb26f/ab0fa80c3b27 |
| R265-01 | OPEN | 本轮判词 | 3 / 367d0fc19dec:411f9aad541d#L483-483 | 90aac6dc09cc | 0dab7c9ba757/3019e4129709 |
| R265-02 | OPEN | 本轮判词 | 3 / 367d0fc19dec:411f9aad541d#L484-484 | f41df6d6c577 | a08b29a538f2/17c84129912c |
| R270-01 | OPEN | 本轮判词 | 3 / D270.L33 | 09dcd6f61a35 | 34a55f31a0c0/011eaa8a0b4e |
| R270-02 | OPEN | 本轮判词 | 6 / 340.L142 | 9cd6242eec71 | 922493aa475c/564e6e812df0 |
| R270-03 | OPEN | 本轮判词 | 5 / 340.L262 | 25bf0a7d9965 | 4d575059848b/fa0339528f29 |
| R268-01 | CLOSED | 本轮判词 | 5 / 367d0fc19dec:411f9aad541d#L485-485 | 7958b30bf09c | ced8a12d9db6/4e9b48b28ecd |
| R268-02 | CLOSED | 本轮判词 | 5 / 367d0fc19dec:411f9aad541d#L486-486 | 2d354696a173 | ace7a60f7fe0/0cb29576ac9e |

### 技术、形式、FIRST 与本期组判

| 项 | 状态 | 270 D 行 | 本次直接出处数 / 首例 | 核证材料短签 | 本席规范签/含尾签件 |
| --- | --- | --- | --- | --- | --- |
| TECHNICAL | PASS_BOUNDED_SOURCE_MODEL | 本轮判词 | 3 / A270.L285-816 | fed540f6eeca | 3b209a2b19aa/65e105df684f |
| FORMAL | RETURN_DOCUMENTATION | 本轮判词 | 8 / R255-02 | ae449890daf7 | aa421b34612d/e14834f1d394 |
| FIRST | NOT_APPLICABLE_NO_CANDIDATE | 本轮判词 | 1 / D270.L649-651 | 74234e98afe7 | baa60b1be10b/2b913477690c |
| D00-270 | OPEN | 本轮判词 | 14 / D270.L33 | 9c24fa6ba82d | d7ee3c7fb1a9/f185535304fd |

### 269 组的原成员序

| 项 | 状态 | 270 D 行 | 本次直接出处数 / 首例 | 核证材料短签 | 本席规范签/含尾签件 |
| --- | --- | --- | --- | --- | --- |
| D00-245 R245-01=true,R245-02=true,R245-03=true | CLOSED | L1905 | 2 / 4082b4409303:0e0c00f2e4db#L198-198 | 557623c39d06 | 455f745702ba/23696886a6be |
| D00-246 R246-01=true | CLOSED | L1906 | 2 / 4082b4409303:0e0c00f2e4db#L199-199 | 24ef53d12e8d | d7133242d578/32f7072ea336 |
| D00-247 R247-01=true | CLOSED | L1907 | 2 / 4082b4409303:0e0c00f2e4db#L200-200 | 889113c06360 | e67d273eae64/f4c2a6e7e92b |
| D00-248 [] | EMPTY | L1908 | 2 / 4082b4409303:0e0c00f2e4db#L201-201 | 68b6bc318196 | 533ff568ab3a/d102836a93f2 |
| D00-249 R249-01=true | CLOSED | L1909 | 2 / 4082b4409303:0e0c00f2e4db#L202-202 | 6a00d2adff18 | bef6f34d7bf5/88de66fca31b |
| D00-250 R250-01=true,R250-02=true | CLOSED | L1910 | 2 / 4082b4409303:0e0c00f2e4db#L203-203 | 54a060c8c682 | 3cc30f1b329f/8391ce724d6d |
| D00-251 R251-01=true,R251-02=true | CLOSED | L1911 | 2 / 4082b4409303:0e0c00f2e4db#L204-204 | 634d50eb9076 | 361aaaec70d5/bf534c79ef12 |
| D00-252 R252-01=true,R252-02=true | CLOSED | L1912 | 2 / 4082b4409303:0e0c00f2e4db#L205-205 | 09948e6b81c9 | 89ddadb9de4b/fa7328421523 |
| D00-253 R253-01=true | CLOSED | L1913 | 2 / 4082b4409303:0e0c00f2e4db#L206-206 | 7e9434b25cc7 | c434ee8244ae/004a83a4f9c0 |
| D00-254 R254-01=true,R254-02=true | CLOSED | L1914 | 2 / 4082b4409303:0e0c00f2e4db#L207-207 | d5b5396b8a2a | 1c51a5fe4d68/d2eaabefd110 |
| D00-255 R255-01=true,R255-02=false | OPEN | L1915 | 2 / 4082b4409303:0e0c00f2e4db#L208-208 | defc64f83405 | c0ff880dcc26/0dc31276a113 |
| D00-256 R256-01=true | CLOSED | L1916 | 2 / 4082b4409303:0e0c00f2e4db#L209-209 | 166390319291 | 1b3c431f7073/db7cb1633cc5 |
| D00-257 R257-01=true,R257-02=true | CLOSED | L1917 | 2 / 4082b4409303:0e0c00f2e4db#L210-210 | 3e15716ad0c3 | af2d129f74c9/97d48d9ad8a8 |
| D00-258 R258-01=true,R258-02=true,R258-03=false | OPEN | L1918 | 2 / 4082b4409303:0e0c00f2e4db#L211-211 | c073b6abe760 | a6d3f53052a1/6c0d5e74e4ec |
| D00-259 [] | EMPTY | L1919 | 2 / 4082b4409303:0e0c00f2e4db#L212-212 | 6f69b902f742 | 7adac2f9849d/9efacc2b995f |
| D00-260 R260-01=true,R260-02=true,R260-03=true | CLOSED | L1920 | 2 / 4082b4409303:0e0c00f2e4db#L213-213 | b8e7aac3f382 | 977a0184c6a2/7440c5650833 |
| D00-261 R261-01=true,R261-02=true,R261-03=true,R261-04=true,R261-05=true | CLOSED | L1921 | 2 / 4082b4409303:0e0c00f2e4db#L214-214 | e63cf8671601 | 7353686a82b8/ab7bd9db47f9 |
| D00-262 R262-01=true,R262-02=true,R262-03=false,R262-04=true,R262-05=true,R262-06=true,R262-07=true,R262-08=true | OPEN | L1922 | 2 / 4082b4409303:0e0c00f2e4db#L215-215 | e085be469906 | d461064282cb/094e23c208b9 |
| D00-263 R263-01=true,R263-02=true,R263-03=true,R263-04=true,R263-05=true,R263-06=true,R263-07=true,R263-08=true,R263-09=true | CLOSED | L1923 | 2 / 4082b4409303:0e0c00f2e4db#L216-216 | 260490c2f9cd | 37e825f17626/7800b677b921 |
| D00-264 R264-01=true,R264-02=true,R264-03=true,R264-04=true,R264-05=true,R264-06=true,R264-07=true,R264-08=true | CLOSED | L1924 | 2 / 4082b4409303:0e0c00f2e4db#L217-217 | 66cbc9bdf10b | 5891456e1349/c7e537f722be |
| D00-265 R265-01=false,R265-02=false,R265-03=true,R265-04=true,R265-05=true,R265-06=true | OPEN | L1925 | 2 / 4082b4409303:0e0c00f2e4db#L218-218 | 410dfd728421 | dcaa3353e9cf/6180443a671f |
| D00-266 R266-01=true,R266-02=true,R266-03=true,R266-04=true,R266-05=true | CLOSED | L1926 | 2 / 4082b4409303:0e0c00f2e4db#L219-219 | 4d1e67cdf59d | 2ce86153978b/5a7d60798c93 |
| D00-267 R267-01=true,R267-02=true,R267-03=true | CLOSED | L1927 | 2 / 4082b4409303:0e0c00f2e4db#L220-220 | 70f282416965 | 7c3fef4b12c2/05172c4e582d |
| D00-268 R268-01=true,R268-02=true | CLOSED | L1928 | 2 / 4082b4409303:0e0c00f2e4db#L221-221 | e9a3eca4fc4c | 6b2697a41064/84ae12791b07 |
| D00-269 [] | EMPTY | L1929 | 2 / 4082b4409303:0e0c00f2e4db#L222-222 | 1e87c8d55098 | 816fd0cf560a/a47977cbab6e |

### 216–269 期原账

| 项 | 状态 | 270 D 行 | 本次直接出处数 / 首例 | 核证材料短签 | 本席规范签/含尾签件 |
| --- | --- | --- | --- | --- | --- |
| 216 | RETAINED_EDITION | L1638 | 3 / d4b4805b5cd6:cbb2c3667c7d#L3480-3480 | 0a67920cb8ad | 3e944604f677/e679523177b5 |
| 217 | RETAINED_EDITION | L1639 | 3 / aac6ed240413:522770f17858#L25-25 | 2a5277d563d9 | a543abf535ae/a5f257cb12f3 |
| 218 | RETAINED_EDITION | L1640 | 3 / de0a3519c60a:34dcb3a025d1#L202-202 | 355b0023c592 | 596f93eb9caf/80e1be7db566 |
| 219 | RETAINED_EDITION | L1641 | 3 / 10f03c00a907:299336a5d1dc#L201-201 | d66124a63b3b | e3b4639a8cf5/b5a08aefaa41 |
| 220 | RETAINED_EDITION | L1642 | 3 / b66fb134d84a:43586e51f037#L33-33 | e0fea355d9d7 | 3c9da5957de7/f165c1f60136 |
| 221 | RETAINED_EDITION | L1643 | 3 / 9810123f7254:1e92fd7efea2#L37-37 | 3a4791f74a8f | 34e17a1b0993/5627ea31477a |
| 222 | RETAINED_EDITION | L1644 | 3 / bff88e261b48:6162a2c185ce#L39-39 | a52b322823e8 | 7a30a976936d/457e173f7553 |
| 223 | RETAINED_EDITION | L1645 | 3 / f87b6085b1a0:62bc7bbd29f8#L39-39 | e1e27b755459 | 6a80e9a09c58/7ee5e6e3084a |
| 224 | RETAINED_EDITION | L1646 | 3 / 1031eea0aeac:03eb91bfa6d5#L38-38 | 0c40dba94e2a | a6f7508c49fc/2f09860c805e |
| 225 | RETAINED_EDITION | L1647 | 3 / edd14796a535:44f958b07364#L32-32 | d15c2f348655 | e9f3604800e4/257d973023bd |
| 226 | RETAINED_EDITION | L1648 | 3 / 24f58445072b:bd9fe22ce6c9#L337-337 | 6ee67c2f15e8 | e135927f6c5b/6e6fd2fc5069 |
| 227 | RETAINED_EDITION | L1649 | 3 / 4e2486c25b41:aea4ec745128#L380-380 | 2ebf974e53b3 | 49cbc856f5e9/f7982a610f90 |
| 228 | RETAINED_EDITION | L1650 | 3 / 653a77340578:3dd9c3427c38#L389-389 | c6eab654f14b | 1ec9f9ef8d97/429c703d7fde |
| 229 | RETAINED_EDITION | L1651 | 3 / bbab61ed8fc5:fd3b4d568a2e#L396-396 | 00740ded42a4 | dc5ae6507a1e/0b927af7ddbc |
| 230 | RETAINED_EDITION | L1652 | 3 / a17d072bca0f:459cf9b5ac2b#L401-401 | 1d99b545bcaa | ed7b64e67674/20c7904d0e18 |
| 231 | RETAINED_EDITION | L1653 | 3 / 93e971b89b89:9fb8afaa2820#L410-410 | 7ed9bceb0e67 | 1782ad9a1de1/4f40c614bfbd |
| 232 | RETAINED_EDITION | L1654 | 3 / 96d61c257a5b:850cb82bdc8b#L30-30 | 875079812e3e | beb24d92112d/0dabbc2e8b89 |
| 233 | RETAINED_EDITION | L1655 | 3 / 1887885a9b4a:907ed5d9a69c#L30-30 | 347ebc5df2df | f8c3ccfaee24/bfc6a0991c59 |
| 234 | RETAINED_EDITION | L1656 | 3 / 18df5fdb3297:b7e19df11492#L32-32 | 20ebb5d3f92d | e1a5350e33b7/bfcd61b5dede |
| 235 | RETAINED_EDITION | L1657 | 3 / 86f1323a969d:6b8123553def#L32-32 | 61bc0b7b514c | a824b1852c3c/d654783fa42c |
| 236 | RETAINED_EDITION | L1658 | 3 / 360b02f915bb:4ec1186c6baf#L32-32 | d70c9d30cabb | 23f6e9011349/bd9a7f41f046 |
| 237 | RETAINED_EDITION | L1659 | 3 / e355cab05900:c0d0467dc143#L32-32 | 9304d6e6b65d | e67367777caf/418209f17c4f |
| 238 | RETAINED_EDITION | L1660 | 3 / 4d0667cc35aa:e52b0c25856c#L7822-7822 | 72c1edfe3e65 | c254d2f98a79/b5f515472751 |
| 239 | RETAINED_EDITION | L1661 | 3 / 543c9318f48f:89b0ab70df72#L378-378 | 45a7388f1850 | b6ada90d1fd7/09f5b0e30189 |
| 240 | RETAINED_EDITION | L1662 | 3 / d061f4e639bd:647877a061ad#L404-404 | 813264fef9a3 | 17c8536b9bc5/d65967edf404 |
| 241 | RETAINED_EDITION | L1663 | 3 / 3dbc6507b24f:797d9ad2d5f1#L420-420 | 5962bb613d46 | 2157bbec8c7a/0ca8e57a6cbb |
| 242 | RETAINED_EDITION | L1664 | 3 / 5df11af3e106:b598ce42ceb0#L437-437 | a3fcbcb52482 | 30a708583558/020282ddbd1e |
| 243 | RETAINED_EDITION | L1665 | 3 / 248f7d64c185:7f0b35cc318a#L485-485 | 91859f0c76a9 | 908d10c25bd4/49aa7327d197 |
| 244 | RETAINED_EDITION | L1666 | 3 / 2e03e7f85cb8:7608a74ba5e8#L490-490 | 01660435827c | 994f02fe8cc0/4ce539152aa7 |
| 245 | RETAINED_EDITION | L1667 | 3 / 65de55f7a5ef:9e9a2d64b995#L28-28 | 3a0793989c4d | 1012a74f5297/1c1670331b22 |
| 246 | RETAINED_EDITION | L1668 | 3 / ac55374e0122:e42c1a0a24d7#L38-38 | b415cc7fd962 | 10ff03307921/c50fbc6899c7 |
| 247 | RETAINED_EDITION | L1669 | 3 / 2d007caa6834:d075ff8e0d87#L6507-6511 | 1d22c64c40ef | 13739e177072/9421d8b3024b |
| 248 | RETAINED_EDITION | L1670 | 3 / 773ea4f31cef:78eadfdae6f5#L338-342 | da9d6357ebbc | 0e168bf96484/dabe7acee5a7 |
| 249 | RETAINED_EDITION | L1671 | 3 / bd9bffee224a:80041aa1c29f#L338-342 | 48c75d82c921 | 554583f26a5f/fcd8823a8c77 |
| 250 | RETAINED_EDITION | L1672 | 3 / 9bb78cf23db5:a4894c368943#L747-773 | fdc6500bc743 | ae6a3af09698/60c49abb064a |
| 251 | RETAINED_EDITION | L1673 | 3 / da8485a61841:b780abccb88e#L460-464 | 644839018199 | 1c3b10d2d7d4/f9ad084f758e |
| 252 | RETAINED_EDITION | L1674 | 3 / 89d77ef909b3:e1b528266625#L395-397 | f9abd807cb6b | 3810dfb1ee56/1e3371d93b57 |
| 253 | RETAINED_EDITION | L1675 | 3 / fdcd684858e9:43c08a41257b#L1456-1460 | 5e3b0bfd13e0 | 88efd6377049/6336cc930471 |
| 254 | RETAINED_EDITION | L1676 | 3 / bb1d67b47a45:04b3cd391ee6#L27220-27224 | f35a3cb15963 | 4349067d2048/e1d0ff144118 |
| 255 | RETAINED_EDITION | L1677 | 3 / b4b1e59d86a4:218fecdbb8f0#L26581-26585 | 64388dfc8ec8 | 13c4d228e538/8ca9306a7e80 |
| 256 | RETAINED_EDITION | L1678 | 3 / 4adde1f6674e:23173cb97657#L26108-26112 | 7fd3a451b452 | 17cba37c383c/301fd4d14f39 |
| 257 | RETAINED_EDITION | L1679 | 3 / 6d8e66c01b2e:e97715296c4f#L587-591 | 701dac665902 | 2eea1f58a4a7/b19be8079755 |
| 258 | RETAINED_EDITION | L1680 | 3 / 27a59c9b4da0:2d9e4ed4b6ea#L426-426 | 8b66049f7fe7 | 056547ebbe7b/f43deb806021 |
| 259 | RETAINED_EDITION | L1681 | 3 / d868bdc308dc:7f3d2d1d8780#L427-427 | cc401087fa6c | 06c53fdb0c5e/f12459f97532 |
| 260 | RETAINED_EDITION | L1682 | 3 / addbf1b71ada:d5ac81cbec04#L441-445 | c8ba658c8ee3 | 0388b5005fd0/41aec9c7e4e1 |
| 261 | RETAINED_EDITION | L1683 | 3 / 4522ca84c753:6cf9cb1fdc73#L363-366 | bf3ec87d62e9 | e1c614fb75b1/15a3ed7a7cc4 |
| 262 | RETAINED_EDITION | L1684 | 3 / 9c2161d386f5:a1230dec4266#L461-464 | 862b666fb632 | 6007bfa9ef72/47bde3048568 |
| 263 | RETAINED_EDITION | L1685 | 3 / 0d1e9e578631:215ebbc6949e#L25-25 | 439454891dc8 | 21ffebbb7173/bf7773348925 |
| 264 | RETAINED_EDITION | L1686 | 2 / 51e8766d4b47:9e5f574dc974#L2628-2630 | 1964e2cc12c8 | 19d0c3882d79/9a6aa03c5f95 |
| 265 | RETAINED_EDITION | L1687 | 6 / c5c307125ad0:ffbad8737286#L8-8 | 6c64550494e4 | 849769fae4c5/9c18225ea89e |
| 266 | RETAINED_EDITION | L1688 | 2 / 21354341682b:dcfdbe47ba70#L373-377 | 8b3d50bd062c | cf19e544f907/c47d7514d035 |
| 267 | RETAINED_EDITION | L1689 | 9 / 56dcebd6e3ef:ab4a79e470c6#L147-147 | 1ccdace13d63 | dcfad41eb8e3/2cdd047aee2b |
| 268 | RETAINED_EDITION | L1690 | 2 / 54b869d0e361:174072d45d96#L89-96 | 3aab0562b2b4 | 1c118e8faa8a/1882ff1f186d |
| 269 | RETAINED_EDITION | L1691 | 4 / 367d0fc19dec:411f9aad541d#L452-470 | d5a680e822b4 | c4fcbfbdd1d5/39bd170854a9 |

### 独立图版

| 项 | 状态 | 270 D 行 | 本次直接出处数 / 首例 | 核证材料短签 | 本席规范签/含尾签件 |
| --- | --- | --- | --- | --- | --- |
| A/original_223 | RETAINED_GRAPH | L1693 | 2 / f87b6085b1a0:76dc2f7e2855#L48-126 | c99a6a000d66 | b703a9428735/4729e8a5aacd |
| A/original_224 | RETAINED_GRAPH | L1694 | 2 / 1031eea0aeac:b3039cec8ecd#L50-128 | b38dff550b20 | be908eaa29d3/8d77eba77f5c |
| A/correction_224_of_223 | RETAINED_GRAPH | L1695 | 2 / 1031eea0aeac:b3039cec8ecd#L132-154 | 1b59f9976bad | b203a302c9d7/7cef03484377 |
| A/original_225 | RETAINED_GRAPH | L1696 | 2 / edd14796a535:ac3ced3f9b49#L45-123 | 2fd1b9a70c23 | 8f69ff2fe9db/80cab6905dfb |
| A/original_226 | RETAINED_GRAPH | L1697 | 2 / 24f58445072b:14adb0316843#L55-152 | 87d5245a79e2 | 87d35f9b7368/20a954091d83 |
| A/original_227 | RETAINED_GRAPH | L1698 | 2 / 4e2486c25b41:e68da1ed93f2#L61-187 | a7c4506ba76c | 868e6b73f373/0335f7d3ba50 |
| A/original_228 | RETAINED_GRAPH | L1699 | 2 / 653a77340578:a5f1fdca3e7f#L66-152 | 3314f910ffa4 | 9ef71e309185/352805152bc4 |
| A/original_229 | RETAINED_GRAPH | L1700 | 2 / bbab61ed8fc5:57830d111610#L71-199 | 04e9d06b207f | 8c608c80bea2/7c484e21acf2 |
| A/original_230 | RETAINED_GRAPH | L1701 | 2 / a17d072bca0f:ab639fdb29da#L55-233 | 0380549f098a | 484f562b170d/404e7ed40aa8 |
| A/original_231 | RETAINED_GRAPH | L1702 | 2 / 93e971b89b89:5d336f2b289e#L58-186 | 365acdf7da64 | 697219b79d70/830d6bd05834 |
| A/original_232 | RETAINED_GRAPH | L1703 | 2 / 96d61c257a5b:dd5e41c76aa5#L53-211 | 924edf00d884 | 7a5a5316c575/e0265b651a1d |
| A/original_233 | RETAINED_GRAPH | L1704 | 2 / 1887885a9b4a:b3d408232433#L61-200 | b160c56f5d8e | 43dcdc8f64cf/5927e69df9ae |
| A/original_234 | RETAINED_GRAPH | L1705 | 2 / 18df5fdb3297:1e868c43d4b4#L53-201 | cbd72f259062 | 49aa4438bd2a/847399e7f2ba |
| A/original_235 | RETAINED_GRAPH | L1706 | 2 / 86f1323a969d:b530f43a3701#L36-192 | 3cd02298a2b3 | b063497ef39c/fdcd82979c4e |
| A/original_236 | RETAINED_GRAPH | L1707 | 2 / 360b02f915bb:a40b19c7ed1d#L38-248 | 4f3514144cfd | c8d5bb5d569a/6bd9da2e5ca9 |
| A/original_237 | RETAINED_GRAPH | L1708 | 2 / e355cab05900:1cabfae56530#L38-248 | 38862e1cfc37 | aeff8c245c5c/a0026b5a7305 |
| A/original_238 | RETAINED_GRAPH | L1709 | 2 / 4d0667cc35aa:6a479e285ceb#L143-298 | 14912e107d21 | 5f6020c30ad5/7e3fcf7c142c |
| A/original_239 | RETAINED_GRAPH | L1710 | 2 / 543c9318f48f:2e0deb527e86#L85-240 | ca40f6459266 | f10535fe7b79/fc9b360d2fe4 |
| B/original_223 | RETAINED_GRAPH | L1711 | 2 / f87b6085b1a0:fefa87fcdca2#L57-145 | 636a284ac781 | 35bc2e0d4ebc/333930e10db6 |
| B/original_224 | RETAINED_GRAPH | L1712 | 2 / 1031eea0aeac:467724c2489a#L58-146 | 7524ec73f4da | 45893850a82d/eb36c5abfcf5 |
| B/correction_224_of_223 | RETAINED_GRAPH | L1713 | 2 / 1031eea0aeac:467724c2489a#L154-172 | f58f384bf83b | 61dc5f03762e/de0ecb3e2cd5 |
| B/original_225 | RETAINED_GRAPH | L1714 | 2 / edd14796a535:79116dac9f26#L44-132 | 529ba5c1b134 | adbb2b59abf5/6d74acfefc20 |
| B/original_226 | RETAINED_GRAPH | L1715 | 2 / 24f58445072b:0da279ca48d8#L52-160 | bcb1bdbe750f | 15085bfea1f8/32d4d28ee37f |
| B/original_227 | RETAINED_GRAPH | L1716 | 2 / 4e2486c25b41:c366129cf989#L52-186 | 993257d92eb6 | 023b37ac4a82/df657c50669d |
| B/original_228 | RETAINED_GRAPH | L1717 | 2 / 653a77340578:40adea97009d#L52-141 | 9ca6f4337a35 | a6d50d0aa4bf/02af0e4199c6 |
| B/original_229 | RETAINED_GRAPH | L1718 | 2 / bbab61ed8fc5:5c028e70db94#L65-207 | 823cbaf6229c | 3da9742194b0/7a916f731b65 |
| B/original_230 | RETAINED_GRAPH | L1719 | 2 / a17d072bca0f:80668f1f5ce2#L39-220 | ee9652635761 | f49a08a6dbec/789325f7e55c |
| B/original_231 | RETAINED_GRAPH | L1720 | 2 / 93e971b89b89:134ce42624ab#L59-190 | 97b1e36c287e | d42946bbef8e/fbf1a01166e2 |
| B/original_232 | RETAINED_GRAPH | L1721 | 2 / 96d61c257a5b:7dc96a15eb1c#L38-202 | c24be786f132 | fb763450e595/8045e0b6f6b1 |
| B/original_233 | RETAINED_GRAPH | L1722 | 2 / 1887885a9b4a:545e6d3639c6#L48-190 | f8fd1abc469b | bacf04bc19f8/c5ca97dd852e |
| B/original_234 | RETAINED_GRAPH | L1723 | 2 / 18df5fdb3297:5a7b76f766da#L37-190 | be8efc5bf11b | 57a8187d4114/ecc8147a01df |
| B/original_235 | RETAINED_GRAPH | L1724 | 2 / 86f1323a969d:43d6c8151f81#L37-180 | 49e8e6abf4e7 | b6d96d1b1b00/483e9cbdd382 |
| B/original_236 | RETAINED_GRAPH | L1725 | 2 / 360b02f915bb:1d47597772b4#L40-235 | cf7f773327b6 | 19e49e352e97/a88b9f596e27 |
| B/original_237 | RETAINED_GRAPH | L1726 | 2 / e355cab05900:568ccd39cf60#L41-261 | ef8f594adeb4 | 937c20498c16/8cec873b4240 |
| B/original_238 | RETAINED_GRAPH | L1727 | 2 / 4d0667cc35aa:8bedc78138a4#L145-312 | 83e5b60734b2 | add160c260d1/b1f3449a022c |
| B/original_239 | RETAINED_GRAPH | L1728 | 2 / 543c9318f48f:fa95e1935292#L102-269 | 3978c60efdbe | 6f5022e8bcdd/9d8667b40ff6 |
| A/original_240 | RETAINED_GRAPH | L1729 | 2 / d061f4e639bd:9e1a4c9d7a9c#L85-240 | 9f3e17968675 | 38f4c8b572e7/82ba63e6d36e |
| B/original_240 | RETAINED_GRAPH | L1730 | 2 / d061f4e639bd:d379ad25f384#L102-269 | c062087474e7 | 7a04be218011/8607018a8956 |
| A/original_241 | RETAINED_GRAPH | L1731 | 2 / 3dbc6507b24f:8e2f17e67a05#L75-243 | 0039b9a4a0cc | 62e87100effe/5a66611eda1e |
| B/original_241 | RETAINED_GRAPH | L1732 | 2 / 3dbc6507b24f:470e627d9c32#L81-262 | 050efe96de99 | 6f1b35fad356/329a81decb1b |
| A/original_242 | RETAINED_GRAPH | L1733 | 2 / 5df11af3e106:4b059946ecca#L61-229 | 1df67d4e5936 | f02c13cef45f/403f05fe92ce |
| B/original_242 | RETAINED_GRAPH | L1734 | 2 / 5df11af3e106:796bbeaa1d07#L73-254 | 5639d1f6ede3 | 3ca5c02843a5/11aef927c1d0 |
| A/original_243 | RETAINED_GRAPH | L1735 | 2 / 248f7d64c185:6af815a11818#L30-267 | 43dcab8708f5 | 4031d05478f7/2359f752e3ff |
| B/original_243 | RETAINED_GRAPH | L1736 | 2 / 248f7d64c185:795e5c671be8#L33-266 | 459515ee0d74 | 5e695e201cc5/e19d0743fc47 |
| A/original_244 | RETAINED_GRAPH | L1737 | 2 / 2e03e7f85cb8:8b66e3b4472e#L29-239 | ff3669f745f7 | 14e94d8cf382/6b57db660e29 |
| B/original_244 | RETAINED_GRAPH | L1738 | 2 / 2e03e7f85cb8:c5dee10ef66b#L34-279 | df005903f7c2 | 5cd9b7e98feb/35808c96c8f8 |
| A/original_245 | RETAINED_GRAPH | L1739 | 2 / 65de55f7a5ef:f49254b636de#L32-322 | 456a0fd06498 | b3ae85864117/cd3ded11c9b8 |
| B/original_245 | RETAINED_GRAPH | L1740 | 2 / 65de55f7a5ef:6256f56448c8#L62-381 | c4222a2aefa0 | 750bbccf8821/5f22213d3ac3 |
| A/original_246 | RETAINED_GRAPH | L1741 | 2 / ac55374e0122:3934e7562507#L206-494 | a0ae829a68e5 | c0e600d37ba4/8e258e234865 |
| B/original_246 | RETAINED_GRAPH | L1742 | 2 / ac55374e0122:c7cc573ecb31#L235-501 | 6ebc98e9845d | 950e92aba9ab/f5c04f9181be |
| A/original_247 | RETAINED_GRAPH | L1743 | 2 / 2d007caa6834:72e26f6e2368#L443-699 | 67010048154d | a0d1009cbee4/f6543a3300a9 |
| B/original_247 | RETAINED_GRAPH | L1744 | 2 / 2d007caa6834:4dedc68a6a44#L446-684 | 38f5f551c242 | f8464258be13/048ead81845f |
| A/original_248 | RETAINED_GRAPH | L1745 | 2 / 773ea4f31cef:a9a9365af4a4#L416-700 | 5645f47cfdc1 | ea82341082a7/4dd07ebf2cf6 |
| B/original_248 | RETAINED_GRAPH | L1746 | 2 / 773ea4f31cef:1a76299bfb92#L418-684 | aa119d78ad02 | 304c9fa8f0ca/70b2ddc6271e |
| A/original_249 | RETAINED_GRAPH | L1747 | 2 / bd9bffee224a:d4a0faf71714#L1-1400 | fad9c3db5277 | 4759b4cde6ca/073a9624911c |
| B/original_249 | RETAINED_GRAPH | L1748 | 2 / bd9bffee224a:67d181cb39eb#L1-1384 | 623b8d190ed6 | 15ce34c04605/2187f232d866 |
| A/original_250 | RETAINED_GRAPH | L1749 | 2 / 9bb78cf23db5:8a2ac7ab3805#L1-715 | 855f806ade56 | 45823e91ff64/5b15ecbbf1ea |
| B/original_250 | RETAINED_GRAPH | L1750 | 2 / 9bb78cf23db5:9bb4cda5aae6#L1-708 | 99ced83e7ceb | c8ccfd4e3f9d/711cae94fb16 |
| A/original_251 | RETAINED_GRAPH | L1751 | 2 / da8485a61841:29d2743cb010#L1-1013 | 68b7a994a5ae | 50f696ece5a3/2104f1d7a2d1 |
| B/original_251 | RETAINED_GRAPH | L1752 | 2 / da8485a61841:f515f8a2d137#L1-996 | f632906ac879 | cd1ae2906f70/c4aa76cddd2b |
| A/original_252 | RETAINED_GRAPH | L1753 | 2 / 89d77ef909b3:7664a0795ddf#L1-2358 | 072e4dfd4beb | 2bdc0754fff0/49e6382ed121 |
| B/original_252 | RETAINED_GRAPH | L1754 | 2 / 89d77ef909b3:b4c75cda68c4#L1-2368 | 69584e31e99a | 0dd601027e2c/b28cfce478e5 |
| A/original_253 | RETAINED_GRAPH | L1755 | 2 / fdcd684858e9:006814fab794#L1-1443 | 75a50fc6b049 | 4c0693d1e81b/8911795712bf |
| B/original_253 | RETAINED_GRAPH | L1756 | 2 / fdcd684858e9:dea43b0a4179#L1-1442 | db51e391e334 | d0dd35bfdfce/745cdaf66894 |
| A/original_254 | RETAINED_GRAPH | L1757 | 2 / bb1d67b47a45:c27b5e21bb43#L1-2804 | 229650f694e8 | 15440a6b4787/60c5d8656aad |
| B/original_254 | RETAINED_GRAPH | L1758 | 2 / bb1d67b47a45:0884b986269f#L1-2787 | e87e5099a296 | 682f972adc35/e6be80bfcf4b |
| A/original_255 | RETAINED_GRAPH | L1759 | 2 / b4b1e59d86a4:2d9171234347#L1-2520 | 187bff11eb2b | 29fa7e61e0be/0d2b520ca4f6 |
| B/original_255 | RETAINED_GRAPH | L1760 | 2 / b4b1e59d86a4:707b33e73e38#L1-2528 | 09be2c807970 | 70128d08fa18/51af7dff0703 |
| A/original_256 | RETAINED_GRAPH | L1761 | 2 / 4adde1f6674e:8ca2489000c4#L525-740 | d927fef42594 | 197ff86cbb59/72e6325e668c |
| B/original_256 | RETAINED_GRAPH | L1762 | 2 / 4adde1f6674e:649f48f9a66f#L528-743 | 980136f6db0f | fd504a6561dc/0d36605f865a |
| A/original_257 | RETAINED_GRAPH | L1763 | 2 / 6d8e66c01b2e:9e7373d949a6#L1517-1804 | b559ea68dfa5 | c4490b26d073/4f3a43173492 |
| B/original_257 | RETAINED_GRAPH | L1764 | 2 / 6d8e66c01b2e:70e0e05dfe1b#L1805-2092 | 9e3feb1fee48 | 74853d549846/438c7993738a |
| A/original_258 | RETAINED_GRAPH | L1765 | 2 / 27a59c9b4da0:9b314b0336a5#L241-480 | 92880f1996a0 | 1dc07ff53e7c/c1916da45e6f |
| B/original_258 | RETAINED_GRAPH | L1766 | 2 / 27a59c9b4da0:1e4787b3770e#L556-795 | 9081f5f55ce6 | 224b3ebb0458/ab6fe0571a08 |
| A/original_259 | RETAINED_GRAPH | L1767 | 2 / d868bdc308dc:0c48fcf23ad7#L1185-1443 | f940d4fed744 | a68375fdb91b/5224212bf301 |
| B/original_259 | RETAINED_GRAPH | L1768 | 2 / d868bdc308dc:800be8cddfab#L1168-1426 | 464d989105e8 | 5a170553bd24/adf66f544d64 |
| A/original_260 | RETAINED_GRAPH | L1769 | 2 / addbf1b71ada:995ee062c076#L1324-1603 | cc194fb78bb5 | f38d97dec579/2894f707fee1 |
| B/original_260 | RETAINED_GRAPH | L1770 | 2 / addbf1b71ada:7769a681899e#L1319-1598 | 1630c9c1d348 | 2575006eb16e/43f6bab5f700 |
| A/original_261 | RETAINED_GRAPH | L1771 | 2 / 4522ca84c753:9f061edb1190#L552-815 | 2aa55e0997bb | dd66e4808acc/418c3c2960b1 |
| B/original_261 | RETAINED_GRAPH | L1772 | 2 / 4522ca84c753:47709ba5c8e0#L706-969 | 7634cc424d05 | f44a63ae32c0/488239d5a7d3 |
| A/original_262 | RETAINED_GRAPH | L1773 | 2 / 9c2161d386f5:c9ae1acb2ba1#L1742-2040 | 8d8a2e9857aa | d62d6648a886/b1ac3c2ea949 |
| B/original_262 | RETAINED_GRAPH | L1774 | 2 / 9c2161d386f5:e920f3c98166#L1232-2341 | 79dda923c079 | e50bb8faeb7f/0cb528945a43 |
| A/original_263 | RETAINED_GRAPH | L1775 | 2 / 0d1e9e578631:a3f2f1a67d67#L49-282 | 8208cc9f004c | db55bed701b2/78b2f30a507e |
| B/original_263 | RETAINED_GRAPH | L1776 | 2 / 0d1e9e578631:098ba80e4235#L1062-1988 | ba4636e6af45 | 902d370507b2/c8a1057e1785 |
| A/original_264 | RETAINED_GRAPH | L1777 | 2 / 51e8766d4b47:d5f13ca30863#L1-779 | d8754b4fae8e | 861be1699c7a/f9c08fa4b65c |
| B/original_264 | RETAINED_GRAPH | L1778 | 2 / 51e8766d4b47:f230d1951d9d#L1-1938 | 1699923c62e7 | de132800665b/400ba047abfb |
| A/original_265 | RETAINED_GRAPH | L1779 | 1 / c5c307125ad0:0a7da93626ee#L1-937 | adce95c8f0e7 | d0c7e2e84f6e/f7999465f1c0 |
| A/original_266 | RETAINED_GRAPH | L1780 | 1 / 21354341682b:2c3fa5292859#L1-331 | a77ffde12434 | a0fd63a42a53/cf28d6ea8c9f |
| B/original_265 | RETAINED_GRAPH | L1781 | 1 / c5c307125ad0:f5e0460e28e8#L1-1112 | d18be409386f | 0db3bd1d4c58/4bff1455fbcf |
| B/original_266 | RETAINED_GRAPH | L1782 | 1 / 21354341682b:f1117fa7bb95#L1-727 | ace8c32d1ab8 | 3b1334960789/84df67defda1 |
| A/original_267 | RETAINED_GRAPH | L1783 | 1 / 0344a9484b11:827b9c378856#L1-605 | 104f57221dcc | e4f4e820148b/3e463004dd82 |
| B/original_267 | RETAINED_GRAPH | L1784 | 1 / 0344a9484b11:bc719e6c718a#L1-737 | 416d687953db | e04f34c86bde/7d4467e1d888 |
| A/original_268 | RETAINED_GRAPH | L1785 | 0 / ∅ | 78a628ee1457 | 95c71fd4a4f9/aebd629083a9 |
| B/original_268 | RETAINED_GRAPH | L1786 | 0 / ∅ | b16b3c979886 | b3a7220fa6c9/56420de7b605 |
| A/original_269 | RETAINED_GRAPH | L1787 | 1 / 367d0fc19dec:1cec68cb69cf#L1-891 | 5b05d1079f1b | 84ca31ed0bf8/28d78cc9ea70 |
| B/original_269 | RETAINED_GRAPH | L1788 | 1 / 367d0fc19dec:6fa156e244ad#L1-942 | bb2fbc94d436 | a0b223aefe3d/227f7bdeb3fe |

### 既有文书

| 项 | 状态 | 270 D 行 | 本次直接出处数 / 首例 | 核证材料短签 | 本席规范签/含尾签件 |
| --- | --- | --- | --- | --- | --- |
| R181-01 | CLOSED | L1207 | 11 / 09e2f34ac907:35ba6a779da5#L192-192 | b7c8d362c572 | 3c1beb7b6aeb/6425572b5d16 |
| R181-02 | CLOSED | L1208 | 10 / 09e2f34ac907:35ba6a779da5#L194-194 | d9b70dbe10bb | f12e1a7172fc/4ea1ba88edd6 |
| R173-01 | CLOSED | L1209 | 12 / 9f88faad1f52:a4396779acd4#L244-246 | ee0d8149501e | f6df5d9fdfdf/1d240fc092d8 |
| R174-01 | CLOSED | L1210 | 11 / 1f892c961e2c:0adca1c82aec#L243-243 | 186134ab35c7 | 8fb0a3522825/c8b7404867bf |
| R175-01 | CLOSED | L1211 | 12 / a2dbc69c5058:a4b8ad10abdf#L257-257 | 6c5f71e11fbb | 5f78f051f1d0/3744d5cb4159 |
| R175-02 | CLOSED | L1212 | 11 / a2dbc69c5058:a4b8ad10abdf#L259-259 | bffacc4492e0 | 739fda79a721/8c575e65b88a |
| R176-01 | CLOSED | L1213 | 10 / 1e1ef89a2ac8:faa7e197ef6c#L220-220 | 5e811d2cf366 | 93a84a937c20/25c7e25a14a5 |
| R176-02 | CLOSED | L1214 | 11 / 1e1ef89a2ac8:faa7e197ef6c#L222-222 | 7c6fbda242b1 | 5eaf69708f2d/2bfad232c5a9 |
| R179-01 | CLOSED | L1215 | 11 / ee2b7f4f92fc:5b9b564cd19d#L193-193 | 54338ed3d5de | 7f028490136e/a7cd323035e6 |
| R179-02 | CLOSED | L1216 | 11 / ee2b7f4f92fc:5b9b564cd19d#L195-195 | 5aa7a945450d | 8951997a718b/6927242daa10 |
| R183-01 | CLOSED | L1217 | 14 / bb6bf400ba90:592bce451de7#L195-197 | 029d6db3c1be | df252733c421/3415980845d7 |
| R184-01 | CLOSED | L1218 | 11 / ac29315d3aa9:241be1c4ed04#L228-228 | 4545fb5826eb | 605688cb7620/76e513a88f2f |
| R184-02 | CLOSED | L1219 | 12 / ac29315d3aa9:241be1c4ed04#L238-238 | 917b597a58e3 | 0bc2fd20295c/29e63f3b16a1 |
| R185-01 | CLOSED | L1220 | 11 / 8a9405be31cf:acac50c0ae36#L262-264 | 59c4b661a889 | b780c08cc131/312013947049 |
| R186-01 | CLOSED | L1221 | 12 / 0887d2907f15:2da8cfcd5815#L308-310 | 340a22d31331 | 524289e78e33/62b5303d0260 |
| R186-02 | CLOSED | L1222 | 12 / 0887d2907f15:2da8cfcd5815#L314-316 | 2b8c0435dfdf | ed700e2c24d5/62f025235dd6 |
| R187-01 | CLOSED | L1223 | 11 / 831878d0be43:d8acff64ffe7#L206-208 | e0ae57773285 | a2695d973499/7993b7782828 |
| R188-01 | CLOSED | L1224 | 13 / 476080339aea:a3f3d9e92faf#L251-251 | e6f38999c8cd | 8fcba97e963d/3c51f4217ccd |
| R188-02 | CLOSED | L1225 | 14 / 476080339aea:a3f3d9e92faf#L255-255 | 5cff9efd27b2 | b34b0fe8d402/7512866b32ed |
| R188-03 | CLOSED | L1226 | 15 / 476080339aea:a3f3d9e92faf#L259-259 | bbaccd163aca | 3de5e3cec49f/0ef7a828567e |
| R190-01 | CLOSED | L1227 | 14 / fd514e880535:5c9b2e4223ce#L239-239 | cb09f3215f2a | 6719339ab916/333e2718f811 |
| R190-02 | CLOSED | L1228 | 12 / fd514e880535:5c9b2e4223ce#L243-243 | eb143b964faf | 9c3fb08e5e6e/25416b4ef3cc |
| R190-03 | CLOSED | L1229 | 14 / fd514e880535:5c9b2e4223ce#L247-247 | 023077f79386 | 65758d1438f6/ee910b790c95 |
| R191-01 | CLOSED | L1230 | 12 / 5390b44ae1b7:293a5dd82c8a#L263-263 | 04738ddaac50 | de4be8488b4c/d1a015714c10 |
| R191-02 | CLOSED | L1231 | 13 / 5390b44ae1b7:293a5dd82c8a#L267-267 | 30355db39c2c | 24b8da092bdf/7c6ed06d6612 |
| R192-01 | CLOSED | L1232 | 10 / 6187c9b07a86:a2be7b9cf7eb#L268-268 | 3f6330bc7224 | 205625ce9c9f/dad38b24201a |
| R192-02 | CLOSED | L1233 | 12 / 6187c9b07a86:a2be7b9cf7eb#L279-279 | fc6aca7fc8f7 | f1f806f391bc/19f79794ad6e |
| R193-01 | CLOSED | L1234 | 13 / 9fd9d54f51f3:ad3a61f8b018#L264-264 | ff6e6a96beef | d2d69119d696/dbe32757bb13 |
| R194-01 | CLOSED | L1235 | 11 / 8ee2bf4e7572:6a34321756c6#L255-255 | 44b2128ed99b | 3f1a1b766fe6/e698fb0db798 |
| R194-02 | CLOSED | L1236 | 13 / 8ee2bf4e7572:6a34321756c6#L259-259 | ca409a15a22f | b6b54aec03cc/68e1c5131fb1 |
| R195-01 | CLOSED | L1237 | 13 / caebeb9420c1:38d8dbf8de5a#L294-294 | 0f3255f9fcbf | babfb2a8d0a6/6003e30abc99 |
| R195-02 | CLOSED | L1238 | 12 / caebeb9420c1:38d8dbf8de5a#L306-306 | 53eef8f80022 | f40c90b6a272/da40ce3e3640 |
| R196-01 | CLOSED | L1239 | 12 / 5b549d906a7a:8c744286ab5f#L289-289 | 788c375863d4 | 621ac6531b83/682f6fc1d0ea |
| R196-02 | CLOSED | L1240 | 12 / 5b549d906a7a:8c744286ab5f#L313-313 | c6d22147efa6 | 7f26cec01adc/ecda55392e45 |
| R196-03 | CLOSED | L1241 | 12 / 5b549d906a7a:8c744286ab5f#L315-315 | 7a7be179860e | a7a7aff8f551/f4a3fd897369 |
| R197-01 | CLOSED | L1242 | 15 / dcf12cf07ceb:7ed0cf7a9c5f#L228-228 | a9bbaac06a5e | 9955af0df4e9/dc4e9ed2578a |
| R197-02 | CLOSED | L1243 | 13 / dcf12cf07ceb:7ed0cf7a9c5f#L230-230 | 33b339004975 | a07956e468d5/5b2ff61ff13d |
| R197-03 | CLOSED | L1244 | 13 / dcf12cf07ceb:7ed0cf7a9c5f#L232-232 | 7a3251d7cba9 | 54996c3eb705/b41cdc0f6219 |
| R197-04 | CLOSED | L1245 | 12 / dcf12cf07ceb:7ed0cf7a9c5f#L234-234 | c998af14b9ec | 16f080d738ef/366c36ee8d8a |
| R197-05 | CLOSED | L1246 | 14 / dcf12cf07ceb:7ed0cf7a9c5f#L236-236 | 0b313a7fe2e7 | 10ae7e64474f/8802a4c443a7 |
| R198-01 | CLOSED | L1247 | 12 / 5777d7682374:18f5b80a8c95#L266-266 | 5c8e4c1ea2b9 | a7125b12826b/8eda27811500 |
| R198-02 | CLOSED | L1248 | 12 / 5777d7682374:18f5b80a8c95#L268-268 | 8bcc43855c47 | 607eaa6ff7dc/a3bc2a515333 |
| R198-03 | CLOSED | L1249 | 8 / 5777d7682374:18f5b80a8c95#L270-270 | 9072e0988a84 | ad14c4dc0a01/92e04b0dbfc4 |
| R198-04 | CLOSED | L1250 | 15 / 5777d7682374:18f5b80a8c95#L272-272 | c167da42972f | 91973f5d6f8b/7956fbaa8ee6 |
| R199-01 | CLOSED | L1251 | 15 / 42ee771ca3c9:c3d3ef903e06#L251-251 | 652c75274933 | fea7da32898c/41acbc84a13a |
| R199-02 | CLOSED | L1252 | 10 / 42ee771ca3c9:c3d3ef903e06#L253-253 | 577062e64ca9 | 7f748aa0d6a4/7a1f936d9ab9 |
| R199-03 | CLOSED | L1253 | 12 / 42ee771ca3c9:c3d3ef903e06#L255-255 | 925f62e0d316 | 40fbe5ea9717/3ca6e8a19e23 |
| R199-04 | CLOSED | L1254 | 16 / 42ee771ca3c9:c3d3ef903e06#L257-257 | 9814757d7e55 | 3e1d5430d667/c83f016b39d5 |
| R199-05 | CLOSED | L1255 | 17 / 42ee771ca3c9:c3d3ef903e06#L259-259 | 85c2377b4633 | 39c0738327f5/5dd17485d7f9 |
| R200-01 | CLOSED | L1256 | 12 / d2e3f4811b40:9371b610718c#L233-233 | 316b5358376f | a3378b043ed9/7c4776f93c22 |
| R200-02 | CLOSED | L1257 | 11 / d2e3f4811b40:9371b610718c#L235-235 | 2ffa7b0fc37b | 7380395d4d11/f3e9900d4e5f |
| R200-03 | CLOSED | L1258 | 10 / d2e3f4811b40:9371b610718c#L237-237 | 5898cb8e5a0e | 6dc94de97d0a/c574272be8e4 |
| R200-04 | CLOSED | L1259 | 12 / d2e3f4811b40:9371b610718c#L239-239 | a0623d243d7c | 134be745718f/72813eef74fe |
| R201-01 | CLOSED | L1260 | 12 / 17cb6029fc54:6be8f1f700b3#L231-231 | 1a384e36c9ea | 1039252e4ea3/789f4c69416d |
| R201-02 | CLOSED | L1261 | 12 / 17cb6029fc54:6be8f1f700b3#L232-232 | 432e3d295931 | 738928b92849/c1d9ef3ac35f |
| R201-03 | CLOSED | L1262 | 11 / 17cb6029fc54:6be8f1f700b3#L233-233 | 0e567e79d982 | c7e9b55e5811/4bd3075824ad |
| R201-04 | CLOSED | L1263 | 13 / 17cb6029fc54:6be8f1f700b3#L234-234 | 20457760c914 | 2e8a9182874d/e3efeb24620f |
| R201-05 | CLOSED | L1264 | 13 / 17cb6029fc54:6be8f1f700b3#L235-235 | 6c994775cfd2 | 23e048d2c68e/c04cdbe0b648 |
| R202-01 | CLOSED | L1265 | 14 / 76ec37945991:ef0476943f59#L264-264 | 00a1edd2495b | 9be74d1f9e3f/4a85c6c8fa51 |
| R202-02 | CLOSED | L1266 | 14 / 76ec37945991:ef0476943f59#L265-265 | 161b20d86f13 | e72c7885d402/7fd3f6237148 |
| R202-03 | CLOSED | L1267 | 15 / 76ec37945991:ef0476943f59#L266-266 | f822eedb63b9 | f25f79aab414/795dadf14893 |
| R203-01 | CLOSED | L1268 | 15 / 966254729c45:011774eefa07#L265-265 | 75a83dba72aa | f8050a315a45/ae6ab369a33c |
| R203-02 | CLOSED | L1269 | 11 / 966254729c45:011774eefa07#L266-266 | 2dd90c604ef7 | b5a3946ea72d/3dbbd2efeeb3 |
| R203-03 | CLOSED | L1270 | 16 / 966254729c45:011774eefa07#L267-267 | be39fa716757 | 37e3268692cb/8204097ce2ed |
| R203-04 | CLOSED | L1271 | 14 / 966254729c45:011774eefa07#L268-268 | 70150f88b229 | 57babd93f03e/daf1be622a9a |
| R203-05 | CLOSED | L1272 | 12 / 966254729c45:011774eefa07#L269-269 | 1d17e8635e64 | bdfae183f7bb/d99eedbfa2e2 |
| R204-01 | CLOSED | L1273 | 11 / 53e9f690119e:c3b0f8cdbf09#L207-207 | 9b3e6eaede08 | 65b7171d8025/05f4b2cf9965 |
| R205-01 | CLOSED | L1274 | 11 / ab7c231e3cc5:3c65bd5eecca#L285-285 | 6b946691d372 | 276cae1684c1/42569274d4fa |
| R205-02 | CLOSED | L1275 | 11 / ab7c231e3cc5:3c65bd5eecca#L303-303 | 35636d7af967 | 4c29fa127809/2232c0b4c288 |
| R207-01 | CLOSED | L1276 | 14 / f29e226b2445:3056d3feb7d0#L161-161 | 820d62315e4c | 231d1192883a/bef5591f0888 |
| R207-02 | CLOSED | L1277 | 12 / f29e226b2445:3056d3feb7d0#L165-165 | c1626af92ff3 | 9557de4fcbab/af4cfbd0dba2 |
| R207-03 | CLOSED | L1278 | 13 / f29e226b2445:3056d3feb7d0#L169-169 | 158e242b37e2 | f3bb410178e0/4c1c92458ac3 |
| R208-01 | CLOSED | L1279 | 13 / e3dbed8061ab:dea239f9cca0#L318-318 | d07b00f9c6c4 | 8b9836c2e07f/e8867abef172 |
| R208-02 | CLOSED | L1280 | 12 / e3dbed8061ab:dea239f9cca0#L322-322 | 8dd866c68676 | 96c641cccb88/54298a7aa50f |
| R208-03 | CLOSED | L1281 | 13 / e3dbed8061ab:dea239f9cca0#L326-326 | cc1d5e34ef4a | 1ef868914c3e/d4b7f9d4de1a |
| R209-01 | CLOSED | L1282 | 12 / c851c1021562:79ffcaaee10b#L299-299 | 0663253c33f4 | edf05a9e51fb/4e1d7d1bbf9a |
| R209-02 | CLOSED | L1283 | 13 / c851c1021562:79ffcaaee10b#L303-303 | 6ddbdc431f38 | 8a3066c99a31/f36169e20694 |
| R210-01 | CLOSED | L1284 | 16 / 5e5f8bf45a27:ebb1b27b39db#L297-297 | 1735727d942e | 5349e87dc300/1d8fe7f8e8e1 |
| R210-02 | CLOSED | L1285 | 16 / 5e5f8bf45a27:ebb1b27b39db#L301-301 | a090af61dded | 9282bf9cb0cd/ec3f89175991 |
| R210-03 | CLOSED | L1286 | 16 / 5e5f8bf45a27:ebb1b27b39db#L305-305 | 5587dcd2121d | 9baceeab45d7/d6d94bd748f5 |
| R211-01 | CLOSED | L1287 | 20 / 435d601a7cec:e4ba0b1ba871#L258-258 | eed481dd8a42 | 06374f36bd66/92226abeb3db |
| R211-02 | CLOSED | L1288 | 20 / 435d601a7cec:e4ba0b1ba871#L262-262 | af02e8e75334 | d1044d0a8013/f57f84533457 |
| R211-03 | CLOSED | L1289 | 14 / 435d601a7cec:e4ba0b1ba871#L266-266 | cb65fc904596 | 1fb5fd42d823/5b123da16d6f |
| R212-01 | CLOSED | L1290 | 14 / c65c97b5e1a8:4a910f0ea337#L272-272 | 30634e30254e | 4a28383f7cfb/4b59a0ea8eca |
| R212-02 | CLOSED | L1291 | 16 / c65c97b5e1a8:4a910f0ea337#L287-287 | 296154424654 | c92d1dfb2320/e497a4b3f5f8 |
| R212-03 | CLOSED | L1292 | 17 / c65c97b5e1a8:4a910f0ea337#L291-291 | 11fea1347a6c | 1adf57a74777/11d55f3d51b4 |
| R213-01 | CLOSED | L1293 | 16 / 00e629e46a3a:e1447e2002b2#L264-264 | c70d2ea03acb | ce9eec651dc5/099b8ed86523 |
| R213-02 | CLOSED | L1294 | 15 / 00e629e46a3a:e1447e2002b2#L266-266 | edf77f39c337 | 8d713f15c2e1/95e5bbe0ebb3 |
| R213-03 | CLOSED | L1295 | 14 / 00e629e46a3a:e1447e2002b2#L268-268 | 4962b4bf5d3a | f276b8630870/ed580931c17d |
| R214-01 | CLOSED | L1296 | 15 / 37b5348b63c1:31535ef4d036#L262-262 | 8df654fbbee5 | 9efab776519b/11b4744a0e77 |
| R214-02 | CLOSED | L1297 | 13 / 37b5348b63c1:31535ef4d036#L264-264 | 028ada7d16e3 | 57d0d6ca0076/5d7f95540455 |
| R215-01 | CLOSED | L1298 | 12 / 10d0cab62e60:270de851754f#L301-301 | 7b845cf3b573 | 2ba8ad318e09/a9145a70aa4c |
| R215-02 | CLOSED | L1299 | 12 / 10d0cab62e60:270de851754f#L303-303 | e09bf81aa0f4 | 40d270878fa0/aeceb0293cde |
| R215-03 | CLOSED | L1300 | 13 / 10d0cab62e60:270de851754f#L305-305 | 3f89b2b3518b | 831fd0e25d6e/d6fd4f9f8161 |
| R215-04 | CLOSED | L1301 | 12 / 10d0cab62e60:270de851754f#L307-307 | 2ecf6fd08e60 | 6b65b5e8c574/1df57ade6530 |
| R216-01 | CLOSED | L1302 | 8 / fb4ade2a42e6:5d0b2f18055f#L280-280 | 1c11afa17bdf | 75ca437df0b9/3cdf1cf29f71 |
| R216-02 | CLOSED | L1303 | 8 / fb4ade2a42e6:5d0b2f18055f#L282-282 | 7e59dc60cd7e | fd2331af26de/8f610972bbb0 |
| R217-01 | CLOSED | L1304 | 8 / 9f65da6ac127:9121304edeb8#L272-272 | 5a8c7d800fe9 | a0e761dd41d8/3d48b09c2e57 |
| R217-02 | CLOSED | L1305 | 8 / 9f65da6ac127:9121304edeb8#L274-274 | 930f8ea7015f | 95be8c135987/21d3c5f45015 |
| R217-03 | CLOSED | L1306 | 8 / 9f65da6ac127:9121304edeb8#L276-276 | d49aec5432ab | 09691d140613/49a666a407f5 |
| R218-01 | CLOSED | L1307 | 8 / 4efb1ded810c:436d056b89aa#L293-293 | b79c54df57a4 | c46ca6382e8a/007e47abe472 |
| R218-02 | CLOSED | L1308 | 10 / 4efb1ded810c:436d056b89aa#L297-297 | 1045b45b86f3 | e82eaf9ac60d/ba0955cf1279 |
| R218-03 | CLOSED | L1309 | 10 / 4efb1ded810c:436d056b89aa#L299-299 | de6735838c74 | 1de3102013c4/156949d6de0f |
| R219-01 | CLOSED | L1310 | 11 / 4b8a76aaa23b:f2c41e3637b9#L238-238 | 894bae8ea099 | 4e012cef6387/8861854db743 |
| R219-02 | CLOSED | L1311 | 14 / 4b8a76aaa23b:f2c41e3637b9#L240-240 | c74a1841d6b4 | 4bc430f1e344/9f1fc8de86c4 |
| R219-03 | CLOSED | L1312 | 10 / 4b8a76aaa23b:f2c41e3637b9#L242-242 | 3fc597ba2ee6 | 62568e123a50/e75940da62d0 |
| R220-01 | CLOSED | L1313 | 11 / 0de5284423b3:64be0b268f72#L347-347 | 6e3e90d41717 | 624c962eb12b/e6f9b8f983f8 |
| R220-02 | CLOSED | L1314 | 10 / 0de5284423b3:64be0b268f72#L349-349 | 3047feccddd1 | ce83e5c62185/474f4bc7f1d1 |
| R220-03 | CLOSED | L1315 | 11 / 0de5284423b3:64be0b268f72#L351-351 | e5362f27841b | 9b8b97189c1e/6f7b6196e239 |
| R221-01 | CLOSED | L1316 | 14 / 2fd93f4a9be7:263cbabaad1c#L338-338 | abd6ebbc987d | 3f9101a73262/79ce2e769a03 |
| R221-02 | CLOSED | L1317 | 11 / 2fd93f4a9be7:263cbabaad1c#L344-344 | b29be73a4d29 | 98895bdd3aed/cb56a8140ab5 |
| R222-01 | CLOSED | L1318 | 16 / d5076b113920:be1000e11558#L237-239 | 8e1b574d2274 | e9d4ca81734b/8274ad174334 |
| R223-01 | CLOSED | L1319 | 14 / 030112e58c5a:5e9a02bd6940#L235-237 | f6c75a7e80e5 | 228162ed402a/7de3cfcf8223 |
| R224-01 | CLOSED | L1320 | 14 / f7e839029ad0:720915410e09#L316-316 | f4721b33c7ca | 76d882146e51/f02a07351a5a |
| R225-01 | CLOSED | L1321 | 12 / 189fa8eb9d48:5e72aa415134#L327-329 | bbb9ea3f1f66 | 694f924eaad0/7cf3a62e60fd |
| R226-01 | CLOSED | L1322 | 8 / f136ed264db4:c1926bb0d6ab#L315-315 | 2f17cc64c611 | 4c0724ef6839/e6cde7ea8dfd |
| R226-02 | CLOSED | L1323 | 8 / f136ed264db4:c1926bb0d6ab#L325-325 | 4ddbd3f958c5 | f3486618f7fc/4f7497438bb9 |
| R227-01 | CLOSED | L1324 | 8 / 9f45df56fa73:be16a45c9bb1#L277-286 | 2a2f43a1b49e | 1b681549495f/88951083b39a |
| R228-01 | CLOSED | L1325 | 8 / 4ebd588472de:06d5971f2012#L335-335 | fe30d28ac0b2 | e81149d153ac/dbaa46788b43 |
| R228-02 | CLOSED | L1326 | 8 / 4ebd588472de:06d5971f2012#L339-339 | f83280be133e | c39a21a6112d/c669bb93af1e |
| R228-03 | CLOSED | L1327 | 8 / 4ebd588472de:06d5971f2012#L341-341 | 70404ece3de4 | e179abe4629c/08fe08ab5894 |
| R229-01 | CLOSED | L1328 | 8 / 4196f1a33f6c:2258dbcbfac9#L375-375 | 549390a779b8 | 7241f56feca8/bd1a5cf3db55 |
| R230-01 | CLOSED | L1329 | 8 / cc53830f3725:b8d5866bdd9f#L132-132 | d0ebef10c5df | 587c56dfd865/aad8e50e64b2 |
| R231-01 | CLOSED | L1330 | 10 / eedaccd8a4c3:d450540538dd#L133-135 | 2ada95fa2f0a | dfb3466cea4d/a8b802432ef4 |
| R232-01 | CLOSED | L1331 | 8 / 54addc3422bf:f4a36b28a065#L162-164 | b46341245a26 | fb4d37051a88/19175f661e78 |
| R232-02 | CLOSED | L1332 | 8 / 54addc3422bf:f4a36b28a065#L280-282 | 66c5d9f7be94 | b7167db36eb6/92d06faaf9db |
| R233-01 | CLOSED | L1333 | 8 / 32f69d0dab5a:21670cf4c61f#L163-165 | 851cecf40c76 | 3f6baf57ebef/eb5e11242079 |
| R234-01 | CLOSED | L1334 | 8 / 5921852b2a59:0f10930d4173#L159-161 | dc02a18eb343 | c7722cf1342e/e189ca19a00c |
| R236-01 | CLOSED | L1335 | 8 / 1746af8b7482:a7d12dd6dbc3#L153-155 | ed75702a02d3 | 4e3f623bbf9c/510c201d1121 |
| R237-01 | CLOSED | L1336 | 8 / 5c0d1e365d34:32db96860460#L177-179 | 033f945b92e3 | a236c8850c0b/834537204de8 |
| R237-02 | CLOSED | L1337 | 8 / 5c0d1e365d34:32db96860460#L209-211 | f37c048d13c5 | 56e34db455ad/cfefbae52929 |
| R239-01 | CLOSED | L1338 | 8 / 66a504e80238:72ff0816e4c4#L163-163 | ddcb640ce8cd | 43b270642cba/38e6b4ba38a5 |
| R239-02 | CLOSED | L1339 | 8 / 66a504e80238:72ff0816e4c4#L167-169 | 7088a7c88086 | 4aa50f81bcc8/7711fa6ca9a8 |
| R241-01 | CLOSED | L1340 | 8 / 552830d984fc:ab2c0aa2b58f#L164-164 | d6e40e40f00c | 39a9f55ef8b4/9d7962b7c533 |
| R241-02 | CLOSED | L1341 | 8 / 552830d984fc:ab2c0aa2b58f#L184-184 | 39b479ef7463 | 319efbf1cc68/b3a501db8c61 |
| R242-01 | CLOSED | L1342 | 11 / 06253f424db5:88e127c54bf8#L230-230 | 593331edd217 | ec0252991b36/84774de2f787 |
| R243-01 | CLOSED | L1343 | 9 / 041d0332cc3b:e3fec1f57ba6#L229-231 | 1dff0a42f16b | d70ee194ee9a/bf565b184a31 |
| R244-01 | CLOSED | L1344 | 8 / 4909d7899add:bee5d0f4515a#L255-255 | da97d9711909 | 9c711f4e60fb/5d34c6b89054 |
| R245-01 | CLOSED | L1345 | 8 / 05c34fc66ec7:79d6e7fabe27#L222-222 | 5e6369ce3cb7 | 338509be0662/77625d8d9a81 |
| R245-02 | CLOSED | L1346 | 8 / 05c34fc66ec7:79d6e7fabe27#L223-223 | 38aa8073c261 | 141e27086b9f/12bbcd54b07d |
| R245-03 | CLOSED | L1347 | 8 / 05c34fc66ec7:79d6e7fabe27#L224-224 | 2fb8e12e2a83 | 1c04a0aa3510/214bb9581d26 |
| R246-01 | CLOSED | L1348 | 9 / 69bb35cdb2b7:1ce26bc394dd#L283-283 | a7c010d5a80b | d6eb909bbcf1/f838a8e2f007 |
| R247-01 | CLOSED | L1349 | 8 / 2d92b602ff1a:b7c6bb58f22e#L187-187 | 783b13634e6f | 98566648ef1f/b5ec0b9bb1a9 |
| R249-01 | CLOSED | L1350 | 9 / f21383539878:cea3062261ef#L604-604 | a57e0d1c6b92 | 68a9eaf5ed2d/20c1a0d7c30d |
| R250-01 | CLOSED | L1351 | 9 / 91e36d796a73:ea5c3bb6a5bf#L286-286 | a92ee1dbe010 | 1bdae6b17e9a/9175a6fbc092 |
| R250-02 | CLOSED | L1352 | 9 / 91e36d796a73:ea5c3bb6a5bf#L330-330 | 70fb9e416509 | 8838cf3083c2/a9b79719107c |
| R251-01 | CLOSED | L1353 | 8 / 23427e714412:3d62518a2c5c#L319-319 | 01e6fc9f90cd | 5088506586ee/872ff0b80135 |
| R251-02 | CLOSED | L1354 | 8 / 23427e714412:3d62518a2c5c#L335-335 | ba2ae861ecd9 | 2392666b3977/a69fbfa43a90 |
| R252-01 | CLOSED | L1355 | 8 / 2c9f6ef2068c:97cb126e184f#L322-329 | f1f5020cb5b5 | 6822dd435439/553736c92bf4 |
| R252-02 | CLOSED | L1356 | 8 / 2c9f6ef2068c:97cb126e184f#L331-339 | 7e6d610dc39f | 0ff6e8b5c3db/efa161725dcf |
| R253-01 | CLOSED | L1357 | 9 / e0837647b02d:ba8eed7dcf0a#L238-247 | 25177f5ebdd9 | 866537e4709b/795e90b5b541 |
| R254-01 | CLOSED | L1358 | 9 / 3fbb4955681e:419a0ae6a55a#L253-253 | 8d9d8efd20d3 | b5962d3d6a8b/1c6211df8f88 |
| R254-02 | CLOSED | L1359 | 11 / 3fbb4955681e:419a0ae6a55a#L255-255 | 3d618c089faf | 4f9328f83526/6f0552bfe2ad |
| R255-01 | CLOSED | L1360 | 10 / 22362563ee97:f0862c177dce#L236-236 | 71049eecff21 | 498a3a847de0/2dc8fb8501f4 |
| R255-02 | OPEN | L1361 | 10 / 22362563ee97:f0862c177dce#L238-248 | e37c404cb2ea | 24709ff5d40c/da562140ae55 |
| R256-01 | CLOSED | L1362 | 11 / b33d4ac74bd1:f3b1949a99cd#L207-207 | a6336856f6b3 | 2d5e57bec698/c1e1a82c527c |
| R257-01 | CLOSED | L1363 | 10 / 9d7768a63e9a:3188adce5dae#L313-313 | 6f9be422fef9 | b76d712f5b43/a698a5fc9ef5 |
| R257-02 | CLOSED | L1364 | 10 / 9d7768a63e9a:3188adce5dae#L315-315 | 384422f1dc5a | 67e66f2cd25f/091b7d0cc48e |
| R258-01 | CLOSED | L1365 | 8 / 245bc71e301a:c8d1915acd3d#L279-293 | 3e8cd2efc43d | ca458c91f9c6/af1a5ce8cc76 |
| R258-02 | CLOSED | L1366 | 10 / 245bc71e301a:c8d1915acd3d#L294-294 | 867c97812da8 | ff58e0d566fc/e71ef363ba7a |
| R258-03 | OPEN | L1367 | 11 / 245bc71e301a:c8d1915acd3d#L296-296 | 9334d8ea61e3 | 1529ad6d5be0/27e80536766d |
| R260-01 | CLOSED | L1368 | 13 / 1847ed96246d:71cd82e50906#L282-282 | ee70beed851b | f7865a870baf/f5fc3cb6a53a |
| R260-02 | CLOSED | L1369 | 13 / 1847ed96246d:71cd82e50906#L284-284 | 69af98da1dfb | ae831f43d9e6/92ce132ec418 |
| R260-03 | CLOSED | L1370 | 17 / 1847ed96246d:71cd82e50906#L286-286 | 7b2886e3acd3 | 49c1ffaf6a86/3c95d618c593 |
| R261-01 | CLOSED | L1371 | 12 / 2c2bee720590:4bcf530567a6#L417-434 | 83863913ebf3 | c00edd1d1e68/7f256a826e93 |
| R261-02 | CLOSED | L1372 | 12 / 2c2bee720590:4bcf530567a6#L437-450 | 754193d04156 | 7dbc8f8030f7/aba7bc4e718b |
| R261-03 | CLOSED | L1373 | 10 / 2c2bee720590:4bcf530567a6#L453-469 | 13560b096cc5 | f69983380d32/3886bed33f2c |
| R261-04 | CLOSED | L1374 | 12 / 2c2bee720590:4bcf530567a6#L472-486 | 7cd8211421de | 1cb554233bc0/87450cc8288d |
| R261-05 | CLOSED | L1375 | 12 / 2c2bee720590:4bcf530567a6#L489-503 | 70526f863d49 | fe488c5724f6/0dc8e38fac52 |
| R262-01 | CLOSED | L1376 | 10 / 6418f5aa35f7:b1fd11854dd8#L327-327 | 88c5ec6fe2bb | d8addd83cbbc/53e839969be0 |
| R262-02 | CLOSED | L1377 | 10 / 6418f5aa35f7:b1fd11854dd8#L329-329 | bc72ad1140a7 | a19a8072ae97/81ca174d4d60 |
| R262-03 | OPEN | L1378 | 11 / 6418f5aa35f7:b1fd11854dd8#L331-331 | fb2c1882cce2 | 23205634dd88/2a2d35a299fe |
| R262-04 | CLOSED | L1379 | 10 / 6418f5aa35f7:b1fd11854dd8#L333-333 | 8a2b73acbcdb | f55065cc651b/468e9aa06ebb |
| R262-05 | CLOSED | L1380 | 10 / 6418f5aa35f7:b1fd11854dd8#L335-335 | 0d056853bdbb | 1c906c0493c8/d40d1e421c2e |
| R262-06 | CLOSED | L1381 | 10 / 6418f5aa35f7:b1fd11854dd8#L337-337 | cab2060ab368 | f980326b55e6/f762ad360154 |
| R262-07 | CLOSED | L1382 | 11 / 6418f5aa35f7:b1fd11854dd8#L339-339 | 2f1f900b11d0 | 3791b2b1f22d/ef435ad8b6de |
| R262-08 | CLOSED | L1383 | 10 / 6418f5aa35f7:b1fd11854dd8#L341-341 | bf31b78a4c4d | a54a9755a9cd/41b451abfc86 |
| R263-01 | CLOSED | L1384 | 12 / d8fa3dc37ac5:8820fae01dda#L683-684 | 86e1b810b201 | 309882224518/b6179dbac930 |
| R263-02 | CLOSED | L1385 | 12 / d8fa3dc37ac5:8820fae01dda#L686-687 | 9479211fa9a8 | 6f2c6d8975a4/e95759975ec7 |
| R263-03 | CLOSED | L1386 | 12 / d8fa3dc37ac5:8820fae01dda#L689-690 | f7ea70ea3f31 | 49cc1e49a3f7/e216a2dbcd57 |
| R263-04 | CLOSED | L1387 | 12 / d8fa3dc37ac5:8820fae01dda#L692-693 | 356048218d44 | 31de54d98d7e/f0183dd87385 |
| R263-05 | CLOSED | L1388 | 12 / d8fa3dc37ac5:8820fae01dda#L695-696 | 1b6e9f3f6f70 | c0c31eb0a925/d70924aa23ee |
| R263-06 | CLOSED | L1389 | 12 / d8fa3dc37ac5:8820fae01dda#L698-699 | a44ff4a078af | 854116571213/e0fcbed0a92f |
| R263-07 | CLOSED | L1390 | 12 / d8fa3dc37ac5:8820fae01dda#L701-702 | 731d7f05c01c | a1b8b7405396/5cd3c8201757 |
| R263-08 | CLOSED | L1391 | 12 / d8fa3dc37ac5:8820fae01dda#L704-705 | 10699cd39229 | e6ef0cb47bbf/89a2b397c171 |
| R263-09 | CLOSED | L1392 | 12 / d8fa3dc37ac5:8820fae01dda#L707-708 | b71b062befbf | a0c1c06c130f/c1998cb61b2b |
| R264-01 | CLOSED | L1393 | 7 / 6a02edaf7832:73975f5f4d05#L237-238 | 86d3a8a6e105 | 2db846c249f4/2d391405f73a |
| R264-02 | CLOSED | L1394 | 7 / 6a02edaf7832:73975f5f4d05#L240-241 | 9a020732971b | 97414fb943ec/df4483d93836 |
| R264-03 | CLOSED | L1395 | 7 / 6a02edaf7832:73975f5f4d05#L243-244 | a0dba0819987 | 270dc9ee98fb/21c35107e621 |
| R264-04 | CLOSED | L1396 | 7 / 6a02edaf7832:73975f5f4d05#L246-247 | e3e8fe9c8059 | f381eef91938/a556967b18c5 |
| R264-05 | CLOSED | L1397 | 7 / 6a02edaf7832:73975f5f4d05#L249-250 | 1f37014ba753 | 384e452a297e/a5fe09cef9eb |
| R264-06 | CLOSED | L1398 | 7 / 6a02edaf7832:73975f5f4d05#L252-253 | ff53f87eb123 | 37741dd8e243/a85d3d4e0617 |
| R264-07 | CLOSED | L1399 | 7 / 6a02edaf7832:73975f5f4d05#L255-256 | ad9f573f2511 | dc7c9f0e26c3/e96e4f8ce829 |
| R264-08 | CLOSED | L1400 | 7 / 6a02edaf7832:73975f5f4d05#L258-259 | d7e5316827ea | 2d3d7a3ec100/064bc863f0a1 |
| R265-01 | OPEN | L1401 | 8 / e8705ca5b9a1:8a460378c9fc#L251-251 | 4a8829071612 | 312e566c6a41/d6114d820571 |
| R265-02 | OPEN | L1402 | 8 / e8705ca5b9a1:8a460378c9fc#L253-253 | 54336db69cb8 | 56a48eb03e67/b25d3e5625fe |
| R265-03 | CLOSED | L1403 | 8 / e8705ca5b9a1:8a460378c9fc#L255-255 | 031e67537ce8 | 56f14e03f329/aba9a99fe226 |
| R265-04 | CLOSED | L1404 | 8 / e8705ca5b9a1:8a460378c9fc#L257-257 | 69c261a8bc79 | 0dac11ac0777/93fd0a18ef19 |
| R265-05 | CLOSED | L1405 | 8 / e8705ca5b9a1:8a460378c9fc#L259-259 | 18268764b737 | 6c8ab7782796/213d41574173 |
| R265-06 | CLOSED | L1406 | 8 / e8705ca5b9a1:8a460378c9fc#L261-261 | 356070507432 | 33f6c4b5fbdd/390f5f478b7b |
| R266-01 | CLOSED | L1407 | 6 / a6f4d8b179b1:84927ed812b2#L244-244 | b78bf69953d1 | 9c35770d9c1e/1a44813ca3f4 |
| R266-02 | CLOSED | L1408 | 6 / a6f4d8b179b1:84927ed812b2#L246-246 | 62e2de131279 | 8a238b848a88/fdd17bce048f |
| R266-03 | CLOSED | L1409 | 6 / a6f4d8b179b1:84927ed812b2#L248-248 | 15e2ce528bb8 | 143b3c377357/873eeeffbff8 |
| R266-04 | CLOSED | L1410 | 6 / a6f4d8b179b1:84927ed812b2#L250-250 | 539dcb142a91 | 3e6875c2f4e4/443c0abc50a0 |
| R266-05 | CLOSED | L1411 | 6 / a6f4d8b179b1:84927ed812b2#L252-252 | 32cfa3d27d98 | 0b161127f881/084080af7f78 |
| R267-01 | CLOSED | L1412 | 6 / 56dcebd6e3ef:ab4a79e470c6#L233-233 | 63ddbc62768d | d0a56322aa6b/227ece5b6456 |
| R267-02 | CLOSED | L1413 | 6 / 56dcebd6e3ef:ab4a79e470c6#L235-235 | bef6de988a9e | be434ca3899a/19beace44fa9 |
| R267-03 | CLOSED | L1414 | 6 / 56dcebd6e3ef:ab4a79e470c6#L237-237 | 039474c361c2 | d36d51763116/1d7a4eb647de |
| R268-01 | CLOSED | L1415 | 5 / 54b869d0e361:174072d45d96#L167-167 | 5017d024c302 | 1d37610301d9/be24437c2915 |
| R268-02 | CLOSED | L1416 | 4 / 54b869d0e361:174072d45d96#L169-169 | ef16f647e04c | c6325daff470/911ca5c28cf1 |

### 技术待证

| 项 | 状态 | 270 D 行 | 本次直接出处数 / 首例 | 核证材料短签 | 本席规范签/含尾签件 |
| --- | --- | --- | --- | --- | --- |
| U174-01 | DEFERRED_NEEDS_EVIDENCE | L1790 | 9 / b1399c949365:c81b9a45724b#L51-67 | 3b80eb782564 | f4e25651b5dc/6c67adfced78 |
| U174-02 | DEFERRED_NEEDS_EVIDENCE | L1791 | 9 / b1399c949365:c81b9a45724b#L68-82 | d5ac17c98484 | 0c5e584bc06f/d9714e4c2374 |
| U175-01 | DEFERRED_NEEDS_EVIDENCE | L1792 | 9 / 3221fd6694e9:a66a6c581707#L527-546 | e6386c16faa9 | 76e40383c28b/72cc23645302 |
| U175-02 | DEFERRED_NEEDS_EVIDENCE | L1793 | 9 / 3221fd6694e9:a66a6c581707#L547-562 | c2b700244a22 | 537f8d807926/7e4553705ce7 |
| U176-01 | DEFERRED_NEEDS_EVIDENCE | L1794 | 9 / bebc77514916:77c1375c5c4a#L474-493 | ee03633f469b | 19e19281112b/e38019ac0992 |
| U176-02 | DEFERRED_NEEDS_EVIDENCE | L1795 | 9 / bebc77514916:77c1375c5c4a#L494-508 | e0a7625ccd40 | 368a31e87b3d/aade9aa8de6c |
| U177-01 | DEFERRED_NEEDS_EVIDENCE | L1796 | 9 / b96fa017a84c:49c4f06742a6#L841-875 | 132ef051ec9f | 4414e236e1cd/1b53d77e9e0c |
| U177-02 | DEFERRED_NEEDS_EVIDENCE | L1797 | 9 / b96fa017a84c:49c4f06742a6#L876-898 | 5d18db0d219e | 390a9ddadee7/a8454f4eb59e |
| MyOS2:178:U178-01 | DEFERRED_NEEDS_EVIDENCE | L1798 | 9 / 44222d7c168a:c55110b0bba0#L472-506 | ee147a125557 | d34fdef3ec2a/db3dd2a5e990 |
| MyOS2:178:U178-02 | DEFERRED_NEEDS_EVIDENCE | L1799 | 9 / 44222d7c168a:c55110b0bba0#L507-540 | 816a34fa2f43 | bfbe81f21002/157118d0ede4 |
| MyOS2:178:U178-03 | DEFERRED_NEEDS_EVIDENCE | L1800 | 9 / 44222d7c168a:c55110b0bba0#L541-569 | 5234c05c9198 | dd2e1caa2961/4bc683ad9966 |
| MyOS2:178:U178-04 | DEFERRED_NEEDS_EVIDENCE | L1801 | 9 / 44222d7c168a:c55110b0bba0#L570-602 | f181b009d7bc | 42ee1c9804ed/a00ff7b30940 |
| MyOS2:179:U179-01 | DEFERRED_NEEDS_EVIDENCE | L1802 | 9 / 6ffe327fdab7:0366cee79d7c#L733-773 | 84337bf834cd | b4f92fee4c60/916a9a186677 |
| MyOS2:179:U179-02 | DEFERRED_NEEDS_EVIDENCE | L1803 | 9 / 6ffe327fdab7:0366cee79d7c#L774-814 | 63ba96a281e0 | 0e1b09f0b568/b8cb3c1ce232 |
| MyOS2:180:U180-01 | DEFERRED_NEEDS_EVIDENCE | L1804 | 9 / 341c0ed276d6:441fb44a45b7#L507-545 | 618079b41af0 | 58808de9a34f/43d5c6111eb9 |
| MyOS2:180:U180-02 | DEFERRED_NEEDS_EVIDENCE | L1805 | 9 / 341c0ed276d6:441fb44a45b7#L546-568 | 0729ecdf0aa5 | 4afaa064f4f2/f91d00a65567 |
| MyOS2:181:U181-01 | DEFERRED_NEEDS_EVIDENCE | L1806 | 9 / f604678d9ef1:3dc3a8a1770b#L799-853 | b3145009663b | 2fd6c491273b/176aaa4a0402 |
| MyOS2:181:U181-02 | DEFERRED_NEEDS_EVIDENCE | L1807 | 9 / f604678d9ef1:3dc3a8a1770b#L854-904 | a301ccb40544 | 4a9c93abbc11/c1976088b129 |
| MyOS2:182:U182-01 | DEFERRED_NEEDS_EVIDENCE | L1808 | 9 / 792c5000c8c5:e4507e5d6c53#L777-793 | b5848b0f118e | dccb3e1d8993/86cdcd674c40 |
| MyOS2:182:U182-02 | DEFERRED_NEEDS_EVIDENCE | L1809 | 9 / 792c5000c8c5:e4507e5d6c53#L794-809 | 7e1e2c086921 | d4308fb29127/31d58472ca27 |
| MyOS2:183:U183-01 | DEFERRED_NEEDS_EVIDENCE | L1810 | 9 / e6afac9fce0a:e9a32ec83af6#L736-754 | f7f0ec0304dc | 98fad5352ded/6e8b5d0fd062 |
| MyOS2:183:U183-02 | DEFERRED_NEEDS_EVIDENCE | L1811 | 9 / e6afac9fce0a:e9a32ec83af6#L755-770 | f744244f6e04 | 2540bebc1f0b/fe7d5104248f |
| MyOS2:184:U184-01 | DEFERRED_NEEDS_EVIDENCE | L1812 | 9 / 2c5f2b3a0c4c:54639bb4ce70#L1088-1098 | 791cb96adc73 | e16d258145be/2d17c8dfb540 |
| MyOS2:184:U184-02 | DEFERRED_NEEDS_EVIDENCE | L1813 | 9 / 2c5f2b3a0c4c:54639bb4ce70#L1099-1109 | 079c4208ce63 | f3f05c71b707/44496e13a8f1 |
| MyOS2:184:U184-03 | DEFERRED_NEEDS_EVIDENCE | L1814 | 9 / 2c5f2b3a0c4c:54639bb4ce70#L1110-1120 | 695c6d81afd0 | a300855a10cd/acbc7ff30b0e |
| MyOS2:185:U185-01 | DEFERRED_NEEDS_EVIDENCE | L1815 | 9 / 3e453ef865ee:b0868cf01fcd#L1869-1892 | eca6be72b474 | 68edf389e9c5/3bba77b3ab2d |
| MyOS2:185:U185-02 | DEFERRED_NEEDS_EVIDENCE | L1816 | 9 / 3e453ef865ee:b0868cf01fcd#L1893-1908 | 22ee98171bbc | 0fa042a39ac6/1a184cbe35f5 |
| MyOS2:186:U186-01 | DEFERRED_NEEDS_EVIDENCE | L1817 | 9 / a920ec4d1014:56094b21993c#L3733-3748 | 4fa4d0822365 | 08556cf2874d/a3534e07257c |
| MyOS2:186:U186-02 | DEFERRED_NEEDS_EVIDENCE | L1818 | 9 / a920ec4d1014:56094b21993c#L3749-3764 | 63f0d0484809 | 578ae8a6cbb5/2f8f820ac342 |
| MyOS2:186:U186-03 | DEFERRED_NEEDS_EVIDENCE | L1819 | 9 / a920ec4d1014:56094b21993c#L3765-3781 | 43ae26f19425 | d6e7ea9ac92a/ac442e7e4599 |
| MyOS2:187:U187-01 | DEFERRED_NEEDS_EVIDENCE | L1820 | 9 / c7ec472fb901:9e1ff679245e#L908-923 | cf40248261e4 | 1425fc07f2a6/98a9e98c1690 |
| MyOS2:187:U187-02 | DEFERRED_NEEDS_EVIDENCE | L1821 | 9 / c7ec472fb901:9e1ff679245e#L924-939 | bf20d78dfcfd | a1e13f8ed328/a7f3e24ae5ff |
| MyOS2:188:U188-01 | DEFERRED_NEEDS_EVIDENCE | L1822 | 9 / 40460128d004:a7234c53395b#L930-940 | 17aa0633d9b7 | edd01d4a948b/a80d65745fb1 |
| MyOS2:188:U188-02 | DEFERRED_NEEDS_EVIDENCE | L1823 | 9 / 40460128d004:a7234c53395b#L941-951 | 9ecd085b2c7a | db426a6b9dbb/3d9cf944f1ea |
| MyOS2:189:U189-01 | DEFERRED_NEEDS_EVIDENCE | L1824 | 9 / e8a607809191:cbf9e9cb4833#L2126-2160 | a73c11034a03 | 528341b46313/bd8667d84cb7 |
| MyOS2:189:U189-02 | DEFERRED_NEEDS_EVIDENCE | L1825 | 9 / e8a607809191:cbf9e9cb4833#L2161-2189 | 9285375bd083 | dca10d91d6da/3588f0f79dc0 |
| MyOS2:190:U190-01 | DEFERRED_NEEDS_EVIDENCE | L1826 | 9 / 06c13a4e7176:d96df92b3c61#L913-928 | 52b66334c754 | 252dd139b6c8/050ca69325e0 |
| MyOS2:190:U190-02 | DEFERRED_NEEDS_EVIDENCE | L1827 | 9 / 06c13a4e7176:d96df92b3c61#L929-943 | 11de0d3bc1be | 226bd51a0e3f/7b4cf9f61981 |
| MyOS2:191:U191-01 | DEFERRED_NEEDS_EVIDENCE | L1828 | 9 / bca848e9ff22:d4d815625f1d#L1920-1936 | 62091a8be117 | 240ea4fdfcc4/5f0c67276347 |
| MyOS2:191:U191-02 | DEFERRED_NEEDS_EVIDENCE | L1829 | 9 / bca848e9ff22:d4d815625f1d#L1937-1951 | 667ba960129e | 72e9968b15b9/b66525a75d97 |
| MyOS2:192:U192-01 | DEFERRED_NEEDS_EVIDENCE | L1830 | 9 / 5d728b2a17cd:58841c9fb573#L3353-3399 | acb98810c19c | d86f5d308406/9a6e7f45d7fd |
| MyOS2:192:U192-02 | DEFERRED_NEEDS_EVIDENCE | L1831 | 9 / 5d728b2a17cd:58841c9fb573#L3400-3434 | 0fc909594b6d | 98b53db89366/67bb4192f482 |
| MyOS2:193:U193-01 | DEFERRED_NEEDS_EVIDENCE | L1832 | 9 / 6d5a42f56122:f88a0a4333ba#L266-266 | b7a0b188ccdd | 5adec5085da5/3f308d873f61 |
| MyOS2:194:U194-01 | DEFERRED_NEEDS_EVIDENCE | L1833 | 9 / 1c334a46913b:f7244bcd63b3#L315-315 | 8ea8503ee56d | aa51795f1fce/40143a282846 |
| MyOS2:195:U195-01 | DEFERRED_NEEDS_EVIDENCE | L1834 | 9 / 5609a30d6b6b:cf9118a9a75f#L233-233 | 679e2b7ad389 | b525345cec9c/a575f3fdb233 |
| MyOS2:196:U196-01 | DEFERRED_NEEDS_EVIDENCE | L1835 | 9 / c1f4a50dcee0:6a73a3eb70f8#L175-175 | 4c8dcfba87a1 | 14e41e8157bf/8738745e70d9 |
| MyOS2:197:U197-01 | DEFERRED_NEEDS_EVIDENCE | L1836 | 9 / cc6afad68774:76c29ce79ada#L252-252 | 8fc1659a9321 | d62338fce15c/35c7028e746a |
| MyOS2:198:U198-01 | DEFERRED_NEEDS_EVIDENCE | L1837 | 9 / b726e21576be:2e987252e037#L418-418 | a1985c7cea01 | b1420519aa32/9f90b0ab2208 |
| MyOS2:199:U199-01 | DEFERRED_NEEDS_EVIDENCE | L1838 | 9 / e0e958f2f59d:7ec8b1f35322#L170-170 | b2f8a4e62944 | 7b145e15fd12/736829b39cfc |
| MyOS2:200:U200-01 | DEFERRED_NEEDS_EVIDENCE | L1839 | 9 / 1e3cea1b4afd:beebd5fe6c80#L166-166 | a7b049900290 | 8a554a3da418/a62f51758fb6 |
| MyOS2:201:U201-01 | DEFERRED_NEEDS_EVIDENCE | L1840 | 9 / 98129d5da5ed:3275c3664b30#L174-174 | 96d6b545f080 | 46f49bdf3762/6ea16cc5bb5c |
| MyOS2:202:U202-01 | DEFERRED_NEEDS_EVIDENCE | L1841 | 9 / 477102a8ac40:92c677039d6b#L148-148 | 3e530bf23f77 | f73ab9cbf92a/3e1ce27b19cd |
| MyOS2:203:U203-01 | DEFERRED_NEEDS_EVIDENCE | L1842 | 9 / a057d8d960e4:c5be26050255#L152-152 | a78d3a40806e | 0934f421e056/415cde4bb5ef |
| MyOS2:204:U204-01 | DEFERRED_NEEDS_EVIDENCE | L1843 | 9 / 37f4f7283f87:0c80e8b70623#L158-158 | b2701402f665 | 755403825429/6428ff613c17 |
| MyOS2:205:U205-01 | DEFERRED_NEEDS_EVIDENCE | L1844 | 9 / 8a36a195b4bd:5c86e7df9055#L167-167 | fe0a83e0553e | 8f2259dc7de6/9cfed4336b10 |
| MyOS2:206:U206-01 | DEFERRED_NEEDS_EVIDENCE | L1845 | 9 / f0a53e9be8cc:82d096df3a93#L683-683 | 6605bfbea70c | 886e23ff2eb3/3c971255e1d9 |
| MyOS2:207:U207-01 | DEFERRED_NEEDS_EVIDENCE | L1846 | 9 / b95a7b943914:52d13a9cc2a1#L1209-1328 | 96df82eab2e8 | f7d8dbc108d9/e3f7db7cd343 |
| MyOS2:208:U208-01 | DEFERRED_NEEDS_EVIDENCE | L1847 | 9 / 00c3e397cfe8:b57b7087955b#L5841-5841 | 59156f4e6a2a | 2e859824eb66/db1a30a6dac4 |
| MyOS2:209:U209-01 | DEFERRED_NEEDS_EVIDENCE | L1848 | 9 / c1aa06f3db5c:688599f4a9fc#L1210-1210 | e690f0ca6aa4 | 99222006e45e/cde6a485fd17 |
| MyOS2:210:U210-01 | DEFERRED_NEEDS_EVIDENCE | L1849 | 9 / 70ec23a6e021:e92eca9bbbae#L187-187 | cf1868e1fa8e | efc75b772be5/0c532035014a |
| MyOS2:211:U211-01 | DEFERRED_NEEDS_EVIDENCE | L1850 | 9 / 65bdd0f9361d:d9c39d4bd39f#L201-201 | 34c987c86ee1 | 0bc04688d7cc/65c7c2794388 |
| MyOS2:212:U212-01 | DEFERRED_NEEDS_EVIDENCE | L1851 | 9 / 3c125777367a:929aa725b8da#L505-505 | 66d3911f99fd | 246eab879604/51b9fed3d2ca |
| MyOS2:213:U213-01 | DEFERRED_NEEDS_EVIDENCE | L1852 | 9 / ec37b2660cd3:9353dd80a875#L1976-1976 | b2fd51347232 | 6967f8c42b1a/9c75a7e6100b |
| MyOS2:214:U214-01 | DEFERRED_NEEDS_EVIDENCE | L1853 | 9 / ab5082b86f47:44c196272970#L3200-3200 | 634aa4ce7f50 | 3c744c682176/52ed5b076e03 |
| MyOS2:215:U215-01 | DEFERRED_NEEDS_EVIDENCE | L1854 | 9 / db74f81d30f9:a7db623e07f0#L4917-4917 | 8067351f8da3 | 6d05637bb37b/484fbf01d5d4 |
| MyOS2:216:U216-01 | DEFERRED_NEEDS_EVIDENCE | L1855 | 9 / d4b4805b5cd6:cbb2c3667c7d#L3735-3735 | 644237174b34 | 1026ca0c461f/25b796dc528f |
| MyOS2:217:U217-01 | DEFERRED_NEEDS_EVIDENCE | L1856 | 9 / aac6ed240413:522770f17858#L117-117 | 32b04cd4dab5 | 66813bac635b/399e3c501475 |
| MyOS2:218:U218-01 | DEFERRED_NEEDS_EVIDENCE | L1857 | 9 / de0a3519c60a:34dcb3a025d1#L461-461 | ccf285c1fa91 | 27ab0e2b3b50/efb8a0696ada |
| MyOS2:219:U219-01 | DEFERRED_NEEDS_EVIDENCE | L1858 | 9 / 10f03c00a907:299336a5d1dc#L469-469 | 25e5344f5f3c | 7a954fdeb4b9/27a5cf72a729 |
| MyOS2:220:U220-01 | DEFERRED_NEEDS_EVIDENCE | L1859 | 9 / b66fb134d84a:43586e51f037#L118-118 | 694113c19eeb | b284039a054b/c8dfc8542d38 |
| MyOS2:221:U221-01 | DEFERRED_NEEDS_EVIDENCE | L1860 | 9 / 9810123f7254:1e92fd7efea2#L302-302 | e815c6bd0e44 | 9e038c02ec33/792c9f159b85 |
| MyOS2:222:U222-01 | DEFERRED_NEEDS_EVIDENCE | L1861 | 9 / bff88e261b48:6162a2c185ce#L367-367 | 6d3e04c3f751 | d0e6bbdc127c/2c369257b76d |
| MyOS2:223:U223-01 | DEFERRED_NEEDS_EVIDENCE | L1862 | 9 / f87b6085b1a0:62bc7bbd29f8#L395-395 | 10168d20576a | 7dd6931e25f7/ae3337a829e2 |
| MyOS2:224:U224-01 | DEFERRED_NEEDS_EVIDENCE | L1863 | 9 / 1031eea0aeac:03eb91bfa6d5#L416-416 | ec7e3003e761 | 73c4b58e7419/364828160ede |
| MyOS2:225:U225-01 | DEFERRED_NEEDS_EVIDENCE | L1864 | 9 / edd14796a535:44f958b07364#L40-40 | 140bce0699a3 | 7cdb0ad6cca6/668937a20972 |
| MyOS2:226:U226-01 | DEFERRED_NEEDS_EVIDENCE | L1865 | 9 / 24f58445072b:bd9fe22ce6c9#L43-43 | b2768928f3ca | 209e59eedf5e/1c81f1f6d4e7 |
| MyOS2:227:U227-01 | DEFERRED_NEEDS_EVIDENCE | L1866 | 9 / 4e2486c25b41:aea4ec745128#L41-41 | a5a57365374b | 30e51cdb3534/d95514a37c5a |
| MyOS2:228:U228-01 | DEFERRED_NEEDS_EVIDENCE | L1867 | 9 / 653a77340578:3dd9c3427c38#L43-43 | 4b0ad2b29f3c | a68d9d9d3661/8cb38f4de98a |
| MyOS2:229:U229-01 | DEFERRED_NEEDS_EVIDENCE | L1868 | 9 / bbab61ed8fc5:fd3b4d568a2e#L44-44 | 25b88b837158 | 7499f6c51027/9c025a942495 |
| MyOS2:230:U230-01 | DEFERRED_NEEDS_EVIDENCE | L1869 | 9 / a17d072bca0f:459cf9b5ac2b#L43-43 | bd6c75f8eaf0 | 8a900dccf726/b4cf580ad5b2 |
| MyOS2:231:U231-01 | DEFERRED_NEEDS_EVIDENCE | L1870 | 9 / 93e971b89b89:9fb8afaa2820#L44-44 | bd0847177dae | 173eb2a7d72a/44b4f25058cb |
| MyOS2:232:U232-01 | DEFERRED_NEEDS_EVIDENCE | L1871 | 9 / 96d61c257a5b:850cb82bdc8b#L39-39 | 88f2885cc9ab | b25575f5f14c/fdaae7ca1e34 |
| MyOS2:233:U233-01 | DEFERRED_NEEDS_EVIDENCE | L1872 | 9 / 1887885a9b4a:907ed5d9a69c#L460-480 | d87d580fab0d | 16d617460d14/5b67ad9f2e2d |
| MyOS2:234:U234-01 | DEFERRED_NEEDS_EVIDENCE | L1873 | 9 / 18df5fdb3297:b7e19df11492#L455-475 | 91a7bb628812 | 48286d23724c/f6a5d22293dc |
| MyOS2:235:U235-01 | DEFERRED_NEEDS_EVIDENCE | L1874 | 9 / 86f1323a969d:6b8123553def#L465-485 | 5076fce272e0 | bc72ab4099bc/10ff4e42f320 |
| MyOS2:236:U236-01 | DEFERRED_NEEDS_EVIDENCE | L1875 | 9 / 360b02f915bb:4ec1186c6baf#L441-461 | 23ed14301df1 | 63e5f127c61c/1b94638be659 |
| MyOS2:237:U237-01 | DEFERRED_NEEDS_EVIDENCE | L1876 | 9 / e355cab05900:c0d0467dc143#L465-485 | 63ab6a71dd84 | 2bcbcdd79ef7/be1c789bc8fb |
| MyOS2:238:U238-01 | DEFERRED_NEEDS_EVIDENCE | L1877 | 9 / 4d0667cc35aa:e52b0c25856c#L8252-8272 | 1a196343c9eb | 77b9c734c0b7/e8352a612569 |
| MyOS2:239:U239-01 | DEFERRED_NEEDS_EVIDENCE | L1878 | 9 / 543c9318f48f:89b0ab70df72#L880-900 | 3888b1cb0bd5 | abbe4651f1c1/e83e1396aac4 |
| MyOS2:240:U240-01 | DEFERRED_NEEDS_EVIDENCE | L1879 | 9 / d061f4e639bd:647877a061ad#L950-970 | 85a95fbc93b3 | 97db0fa5ee37/a1279d018598 |
| MyOS2:241:U241-01 | DEFERRED_NEEDS_EVIDENCE | L1880 | 9 / 3dbc6507b24f:797d9ad2d5f1#L937-957 | ff80ff89c9a5 | 36a0fe296264/82678e976441 |
| MyOS2:242:U242-01 | DEFERRED_NEEDS_EVIDENCE | L1881 | 9 / 5df11af3e106:b598ce42ceb0#L887-907 | 662321d43fe8 | 83f7143edbb6/cdc2f7d00998 |
| MyOS2:243:U243-01 | DEFERRED_NEEDS_EVIDENCE | L1882 | 9 / 248f7d64c185:7f0b35cc318a#L954-974 | 64bd66430b8f | 4095fde842f9/7a51128a09f8 |
| MyOS2:244:U244-01 | DEFERRED_NEEDS_EVIDENCE | L1883 | 9 / 2e03e7f85cb8:7608a74ba5e8#L1025-1045 | b21b29240b19 | 9a563ad16145/8bb279db3223 |
| MyOS2:245:U245-01 | DEFERRED_NEEDS_EVIDENCE | L1884 | 9 / 65de55f7a5ef:9e9a2d64b995#L586-606 | 225a1940442f | f7b76901c6d6/3968b4c1bd51 |
| MyOS2:246:U246-01 | DEFERRED_NEEDS_EVIDENCE | L1885 | 9 / ac55374e0122:e42c1a0a24d7#L47-47 | 7ef81979dde1 | e983f1ac9d3b/2714d30b089e |
| MyOS2:247:U247-01 | DEFERRED_NEEDS_EVIDENCE | L1886 | 9 / 2d007caa6834:d075ff8e0d87#L6519-6519 | 09f292bddba9 | e3f6882c1ed7/e2fbfaad72b7 |
| MyOS2:248:U248-01 | DEFERRED_NEEDS_EVIDENCE | L1887 | 9 / 773ea4f31cef:78eadfdae6f5#L1767-2534 | 761f542bd6f6 | 56e26eb67d21/8dc79ca2a4ba |
| MyOS2:249:U249-01 | DEFERRED_NEEDS_EVIDENCE | L1888 | 9 / bd9bffee224a:80041aa1c29f#L5488-5650 | 55da77b4e411 | 54e1fc311374/fc9e41aebac2 |
| MyOS2:250:U250-01 | DEFERRED_NEEDS_EVIDENCE | L1889 | 9 / 9bb78cf23db5:a4894c368943#L914-1017 | 6ef1684de8bb | c4d8694c13e3/b944724beef7 |
| MyOS2:251:U251-01 | DEFERRED_NEEDS_EVIDENCE | L1890 | 9 / da8485a61841:b780abccb88e#L573-2022 | a951584534d0 | f93d4760860d/213c4a89fcdc |
| MyOS2:252:U252-01 | DEFERRED_NEEDS_EVIDENCE | L1891 | 9 / 89d77ef909b3:e1b528266625#L420-444 | 3e29f664310a | c9a1aeeb66d8/404f48f9f2dc |
| MyOS2:253:U253-01 | DEFERRED_NEEDS_EVIDENCE | L1892 | 9 / fdcd684858e9:43c08a41257b#L1554-1554 | bac7e02d2dd3 | 0bbebea245ef/8e4a4feb357b |
| MyOS2:254:U254-01 | DEFERRED_NEEDS_EVIDENCE | L1893 | 9 / bb1d67b47a45:04b3cd391ee6#L27430-27430 | 22313be5b110 | fbc22f849e1a/235e9ac7918d |
| MyOS2:255:U255-01 | DEFERRED_NEEDS_EVIDENCE | L1894 | 9 / b4b1e59d86a4:218fecdbb8f0#L26722-26860 | 489eb386e39a | 09497429c0d5/07defb46d331 |
| MyOS2:256:U256-01 | DEFERRED_NEEDS_EVIDENCE | L1895 | 9 / 4adde1f6674e:23173cb97657#L26527-26670 | 1bbfda759ad1 | 81ac2b2a2f03/9bcdeddb03e2 |
| MyOS2:257:U257-01 | DEFERRED_NEEDS_EVIDENCE | L1896 | 9 / 6d8e66c01b2e:e97715296c4f#L607-768 | a0dc68b63d89 | 509daf807c96/37c72f4ec32c |
| MyOS2:258:U258-01 | DEFERRED_NEEDS_EVIDENCE | L1897 | 9 / 27a59c9b4da0:2d9e4ed4b6ea#L881-910 | 622f7ade5d86 | c24d3003ddfd/d939d91fc7ec |
| MyOS2:259:U259-01 | DEFERRED_NEEDS_EVIDENCE | L1898 | 9 / d868bdc308dc:7f3d2d1d8780#L891-915 | 58efb84828bb | 756a0728561e/194d9846e9d5 |
| MyOS2:260:U260-01 | DEFERRED_NEEDS_EVIDENCE | L1899 | 9 / addbf1b71ada:d5ac81cbec04#L593-593 | 7a15b47c160e | b25c16344e9c/c4562427e50f |
| MyOS2:261:U261-01 | DEFERRED_NEEDS_EVIDENCE | L1900 | 23 / 4522ca84c753:6cf9cb1fdc73#L1093-1107 | 18b2f107860a | 784d807de60a/8bc639cd7db0 |
| MyOS2:262:U262-01 | DEFERRED_NEEDS_EVIDENCE | L1901 | 21 / 2c2bee720590:eccca5d65c5a#L257-257 | 953b405548d9 | cbb7df0e7af9/3fd8b7853253 |
| MyOS2:263:U263-01 | DEFERRED_NEEDS_EVIDENCE | L1902 | 10 / 0d1e9e578631:215ebbc6949e#L31-31 | f10a4beb40a2 | eb34638216de/7fb25ad5a554 |

### 原阶段与后来旁证分列的 40 笔

| 项 | 状态 | 270 D 行 | 本次直接出处数 / 首例 | 核证材料短签 | 本席规范签/含尾签件 |
| --- | --- | --- | --- | --- | --- |
| 236.FIRST | ORIGINAL_RETURN_UNLOCATED | L734 | 6 / 360b02f915bb:2d3d9385af99#L11-11 | bb66137bab8f | a8cbe945e3cf/aaf00fee153e |
| 236.D | ORIGINAL_RETURN_UNLOCATED | L735 | 5 / 360b02f915bb:2d3d9385af99#L11-11 | ff2d550a9a46 | 45cbe7ef34d2/cd90c0d8e2c4 |
| 236.T | ORIGINAL_RETURN_UNLOCATED | L736 | 5 / 360b02f915bb:2d3d9385af99#L11-11 | 954b0e6283bf | 58ecc115d6db/82f78f172708 |
| 236.E | ORIGINAL_RETURN_UNLOCATED | L737 | 5 / 360b02f915bb:2d3d9385af99#L11-11 | d20b49ea8a89 | 13d532bd66da/0a1718528611 |
| 236.M | ORIGINAL_RETURN_UNLOCATED | L738 | 5 / 360b02f915bb:2d3d9385af99#L11-11 | a0816280ffc3 | 5e55b736d326/482fba0c58df |
| 237.FIRST | ORIGINAL_RETURN_UNLOCATED | L739 | 6 / e355cab05900:245e8a5bc2e4#L11-11 | c563f84b4af7 | 9342449d30ec/297a0654b843 |
| 237.D | ORIGINAL_RETURN_UNLOCATED | L740 | 5 / e355cab05900:245e8a5bc2e4#L11-11 | 473be28206e5 | 53baab3c314d/abd41889c417 |
| 237.T | ORIGINAL_RETURN_UNLOCATED | L741 | 5 / e355cab05900:245e8a5bc2e4#L11-11 | 80b9aaa64f8a | 0331333d0e9b/23b2ea8f6a7a |
| 237.E | ORIGINAL_RETURN_UNLOCATED | L742 | 5 / e355cab05900:245e8a5bc2e4#L11-11 | 08b2828a0c74 | 39d92b8f3b92/f20fcd0c26dc |
| 237.M | ORIGINAL_RETURN_UNLOCATED | L743 | 5 / e355cab05900:245e8a5bc2e4#L11-11 | 0aaa9b3f2b6f | 3d107cce7a53/d96057e9ebc1 |
| 238.FIRST | ORIGINAL_RETURN_UNLOCATED | L744 | 6 / 4d0667cc35aa:fb94ec6c1465#L11-11 | f3a31147f455 | a12db8a221ce/0170242d0d89 |
| 238.D | ORIGINAL_RETURN_UNLOCATED | L745 | 5 / 4d0667cc35aa:fb94ec6c1465#L11-11 | 4372a8f353e7 | b31c2f107186/5c802828236c |
| 238.T | ORIGINAL_RETURN_UNLOCATED | L746 | 5 / 4d0667cc35aa:fb94ec6c1465#L11-11 | ba2ec8dc874d | 6ac9188cc265/b54ea6af2f61 |
| 238.E | ORIGINAL_RETURN_UNLOCATED | L747 | 5 / 4d0667cc35aa:fb94ec6c1465#L11-11 | c9049afb74cb | 12aa66deb90b/b88e29fe3381 |
| 238.M | ORIGINAL_RETURN_UNLOCATED | L748 | 5 / 4d0667cc35aa:fb94ec6c1465#L11-11 | adcba635b8a0 | 9116c70b6052/51f9d4674369 |
| 239.FIRST | ORIGINAL_RETURN_UNLOCATED | L749 | 6 / 543c9318f48f:160ea92f5665#L11-11 | bae368735922 | f65c73de271d/cd145a59212d |
| 239.D | ORIGINAL_RETURN_UNLOCATED | L750 | 5 / 543c9318f48f:160ea92f5665#L11-11 | 48e79d3c0991 | 674d831ae41a/7013f21aff51 |
| 239.T | ORIGINAL_RETURN_UNLOCATED | L751 | 5 / 543c9318f48f:160ea92f5665#L11-11 | 698ee5ad3101 | 6f6e8cfe3fd1/00e27ff07d06 |
| 239.E | ORIGINAL_RETURN_UNLOCATED | L752 | 5 / 543c9318f48f:160ea92f5665#L11-11 | c76e4d722888 | 5bad69a94cd2/cc9c99efae32 |
| 239.M | ORIGINAL_RETURN_UNLOCATED | L753 | 5 / 543c9318f48f:160ea92f5665#L11-11 | 8d6f6a4a277c | f5dc6b233b79/e333505b3974 |
| 240.FIRST | ORIGINAL_RETURN_UNLOCATED | L754 | 6 / d061f4e639bd:874f031084dd#L11-11 | 2da8f2cff967 | ad83059e2d84/0e54e2f7bf6f |
| 240.D | ORIGINAL_RETURN_UNLOCATED | L755 | 5 / d061f4e639bd:874f031084dd#L11-11 | c29fdcbfa74f | 5b4317569176/dec4a5b33e7f |
| 240.T | ORIGINAL_RETURN_UNLOCATED | L756 | 5 / d061f4e639bd:874f031084dd#L11-11 | d80bc28f1ad4 | b6645ac99df1/e609f4f83bc0 |
| 240.E | ORIGINAL_RETURN_UNLOCATED | L757 | 5 / d061f4e639bd:874f031084dd#L11-11 | a072ef9c583d | eafe8f1f2d36/a01d8aa3ee16 |
| 240.M | ORIGINAL_RETURN_UNLOCATED | L758 | 5 / d061f4e639bd:874f031084dd#L11-11 | d3fbf3ee0b67 | 492192dc9cbe/f75591f2bd4c |
| 241.FIRST | ORIGINAL_RETURN_UNLOCATED | L759 | 6 / 3dbc6507b24f:bd06d5199693#L11-11 | 71508b3e3439 | 8375ba0ede8c/f25254ab49a1 |
| 241.D | ORIGINAL_RETURN_UNLOCATED | L760 | 5 / 3dbc6507b24f:bd06d5199693#L11-11 | 64fd08c01ed8 | 483a914d07a4/4db0b532ddfe |
| 241.T | ORIGINAL_RETURN_UNLOCATED | L761 | 5 / 3dbc6507b24f:bd06d5199693#L11-11 | 91f7cd288aff | 76c33e216f96/b2111b5abc04 |
| 241.E | ORIGINAL_RETURN_UNLOCATED | L762 | 5 / 3dbc6507b24f:bd06d5199693#L11-11 | 0982da55579c | effb3857d877/c27f24fed5b8 |
| 241.M | ORIGINAL_RETURN_UNLOCATED | L763 | 5 / 3dbc6507b24f:bd06d5199693#L11-11 | ca50f681919f | d6acad3e28dd/49ffe069185f |
| 242.FIRST | ORIGINAL_RETURN_UNLOCATED | L764 | 6 / 5df11af3e106:606f572940d1#L11-11 | a71c8e6d4663 | 5d6680381022/9f50022cf4b8 |
| 242.D | ORIGINAL_RETURN_UNLOCATED | L765 | 5 / 5df11af3e106:606f572940d1#L11-11 | 5271ad8e13c3 | 758c4ed3b09c/4ca35dc05acc |
| 242.T | ORIGINAL_RETURN_UNLOCATED | L766 | 5 / 5df11af3e106:606f572940d1#L11-11 | 425d28682f6f | 68298e486148/085a22c4b267 |
| 242.E | ORIGINAL_RETURN_UNLOCATED | L767 | 5 / 5df11af3e106:606f572940d1#L11-11 | 375d7e8317cf | 5517269e71f9/ac1f73dfb329 |
| 242.M | ORIGINAL_RETURN_UNLOCATED | L768 | 5 / 5df11af3e106:606f572940d1#L11-11 | ca6784c0e781 | 5227b8e05d2a/082203dc49e0 |
| 243.FIRST | ORIGINAL_RETURN_UNLOCATED | L769 | 6 / 248f7d64c185:97c9c6a2b254#L10-10 | c10c3de42846 | d952f20448fc/001eb9d52e45 |
| 243.D | ORIGINAL_RETURN_UNLOCATED | L770 | 5 / 248f7d64c185:97c9c6a2b254#L10-10 | ca05c70fc1e7 | e13b244d6b3a/7322b1f33df8 |
| 243.T | ORIGINAL_RETURN_UNLOCATED | L771 | 5 / 248f7d64c185:97c9c6a2b254#L10-10 | 7a413513710a | 9e8fb6467098/83f70de605d9 |
| 243.E | ORIGINAL_RETURN_UNLOCATED | L772 | 5 / 248f7d64c185:97c9c6a2b254#L10-10 | b3c24b1a265e | 3c84027d7a62/faf7d255ff3c |
| 243.M | ORIGINAL_RETURN_UNLOCATED | L773 | 5 / 248f7d64c185:97c9c6a2b254#L10-10 | 84d3f9bffbe4 | f941e12a9c83/cb58023e4b65 |

### 17 组 171 版

| 项 | 状态 | 270 D 行 | 本次直接出处数 / 首例 | 核证材料短签 | 本席规范签/含尾签件 |
| --- | --- | --- | --- | --- | --- |
| D00-245.1 | DIRECT_JSON | L833 | 3 / 2c2bee720590:4bcf530567a6#L515-515 | f887f86f276f | e583a28651e5/8709b4ca26ec |
| D00-245.2 | SEE_ORIGINAL_COLUMNS | L834 | 3 / 2c2bee720590:4bcf530567a6#L1343-1343 | ea4784c21dcc | 4aa3097fe7ca/73cfbd4ffe88 |
| D00-245.3 | SEE_ORIGINAL_COLUMNS | L835 | 3 / 1847ed96246d:71cd82e50906#L752-752 | 221d6869815a | b29e44ada256/8bf355e0a0b4 |
| D00-245.4 | SEE_ORIGINAL_COLUMNS | L836 | 3 / 2d92b602ff1a:b7c6bb58f22e#L299-299 | 8984e5057609 | d6214a3a0d74/864fc4aa16b0 |
| D00-245.5 | SEE_ORIGINAL_COLUMNS | L837 | 3 / 22ba66977526:fdf994784d69#L363-363 | 491e84a14f28 | 165e7a8193a7/29d71117d4c6 |
| D00-245.6 | SEE_ORIGINAL_COLUMNS | L838 | 3 / 22ba66977526:fdf994784d69#L628-628 | eca6f186b3ba | db25bc9a8888/68ee434a65b3 |
| D00-245.7 | DIRECT_JSON | L839 | 3 / f21383539878:cea3062261ef#L601-601 | 214d89feba0e | d1ffb0a5b3ed/3f82a2d7ed76 |
| D00-245.8 | DIRECT_JSON | L840 | 3 / 91e36d796a73:ea5c3bb6a5bf#L636-636 | c0c0f5047e7f | e079a602cf46/826c2f11e7f2 |
| D00-245.9 | SEE_ORIGINAL_COLUMNS | L841 | 3 / 23427e714412:3d62518a2c5c#L617-617 | dfe8738203c3 | d981fccb27e3/d6aeb965305e |
| D00-246.10 | DIRECT_JSON | L842 | 3 / 2c2bee720590:4bcf530567a6#L516-516 | dea6b8972548 | 5c43b61171dc/8b42b62819d6 |
| D00-246.11 | SEE_ORIGINAL_COLUMNS | L843 | 3 / 2c2bee720590:4bcf530567a6#L1344-1344 | 89e450408e71 | 8a5fa2a3d5ef/950a6601de36 |
| D00-246.12 | SEE_ORIGINAL_COLUMNS | L844 | 3 / 1847ed96246d:71cd82e50906#L753-753 | be01fb2a80c1 | 5d318a15a06d/42e39a0226a4 |
| D00-246.13 | SEE_ORIGINAL_COLUMNS | L845 | 3 / 2d92b602ff1a:b7c6bb58f22e#L300-300 | 4c121e46ec0b | 4a16602e6776/da1cdd37d979 |
| D00-246.14 | SEE_ORIGINAL_COLUMNS | L846 | 3 / 22ba66977526:fdf994784d69#L364-364 | 22a7fae9c737 | 36eb8977b9e0/af218a7904cc |
| D00-246.15 | SEE_ORIGINAL_COLUMNS | L847 | 3 / 22ba66977526:fdf994784d69#L629-629 | e56c7c3317c9 | 801054ae4460/fc5101846fef |
| D00-246.16 | DIRECT_JSON | L848 | 3 / f21383539878:cea3062261ef#L602-602 | 80f9c5da37f4 | 12280e92bac9/62d4599e649f |
| D00-246.17 | DIRECT_JSON | L849 | 3 / 91e36d796a73:ea5c3bb6a5bf#L637-637 | f38cb566958e | e0bb4229be3b/2c2a1bb7b1a5 |
| D00-246.18 | SEE_ORIGINAL_COLUMNS | L850 | 3 / 23427e714412:3d62518a2c5c#L618-618 | bfd470b83cc9 | 349919042f92/22e5b9674036 |
| D00-247.19 | SEE_ORIGINAL_COLUMNS | L851 | 3 / 2c2bee720590:4bcf530567a6#L349-349 | f8e7cfce23b5 | c9614b1c26a5/495819b47720 |
| D00-247.20 | DIRECT_JSON | L852 | 3 / 2c2bee720590:4bcf530567a6#L517-517 | 4a185373b0c9 | 3380a74058c1/6a1f37d8b19b |
| D00-247.21 | SEE_ORIGINAL_COLUMNS | L853 | 3 / 2c2bee720590:4bcf530567a6#L1345-1345 | f79988afdb41 | 6ea4d8cc211c/4edf362391c9 |
| D00-247.22 | DIRECT_JSON | L854 | 3 / 1847ed96246d:71cd82e50906#L754-754 | 4df3819aaa26 | 085dd26ab830/fc647ebf86a0 |
| D00-247.23 | SEE_ORIGINAL_COLUMNS | L855 | 3 / 2d92b602ff1a:b7c6bb58f22e#L301-301 | f3513efae908 | 23fa0fbcc9b6/bdf1a67d5878 |
| D00-247.24 | SEE_ORIGINAL_COLUMNS | L856 | 3 / 22ba66977526:fdf994784d69#L365-365 | bd5273412771 | 18684c0818c0/902d7ddf56d8 |
| D00-247.25 | SEE_ORIGINAL_COLUMNS | L857 | 3 / 22ba66977526:fdf994784d69#L627-627 | e6aab5427ecb | 5aff41882cb4/12861ee6288a |
| D00-247.26 | DIRECT_JSON | L858 | 3 / f21383539878:cea3062261ef#L600-600 | 0b6cb5528ae2 | ca38f8ef923a/cd07e6c6c008 |
| D00-247.27 | DIRECT_JSON | L859 | 3 / 91e36d796a73:ea5c3bb6a5bf#L638-638 | 3343ea3a9d78 | b8597955d679/77aac0dbef4d |
| D00-247.28 | SEE_ORIGINAL_COLUMNS | L860 | 3 / 23427e714412:3d62518a2c5c#L619-619 | 1fd90350e30b | 139a311aa04b/2d3dc281dd86 |
| D00-248.29 | DIRECT_JSON | L861 | 3 / 2c2bee720590:4bcf530567a6#L518-518 | ed36be1836f4 | 902beb72c424/7bb500aa050f |
| D00-248.30 | SEE_ORIGINAL_COLUMNS | L862 | 3 / 2c2bee720590:4bcf530567a6#L1346-1346 | f483824536ba | a0c2f529ea2e/19801d8549cd |
| D00-248.31 | SEE_ORIGINAL_COLUMNS | L863 | 3 / 1847ed96246d:71cd82e50906#L755-755 | 451aed733f74 | 8bd31ef0672c/bbe9b1d3e47f |
| D00-248.32 | SEE_ORIGINAL_COLUMNS | L864 | 3 / 22ba66977526:fdf994784d69#L366-366 | ac1b7841a5fc | 4dc86f81b92b/50313fcca499 |
| D00-248.33 | SEE_ORIGINAL_COLUMNS | L865 | 3 / 22ba66977526:fdf994784d69#L630-630 | 5939a2ba202a | e462b1787aad/f79fd250fd8a |
| D00-248.34 | SEE_ORIGINAL_COLUMNS | L866 | 3 / f21383539878:cea3062261ef#L603-603 | 266d675ac2d3 | 25022c0ae4d3/705d8f470d03 |
| D00-248.35 | SEE_ORIGINAL_COLUMNS | L867 | 3 / 91e36d796a73:ea5c3bb6a5bf#L639-639 | 0355be7eb847 | 258db7ea1ddf/c209ec2932a2 |
| D00-248.36 | SEE_ORIGINAL_COLUMNS | L868 | 3 / 23427e714412:3d62518a2c5c#L620-620 | 5a44041cdecd | 974ed7b6e290/2fdf7c726d68 |
| D00-249.37 | DIRECT_JSON | L869 | 3 / 2c2bee720590:4bcf530567a6#L350-350 | 57a64c3f0b5d | 7003760830fd/cc5eabe003ce |
| D00-249.38 | DIRECT_JSON | L870 | 3 / 2c2bee720590:4bcf530567a6#L519-519 | 87d314a8133d | 1e22176a8ad9/5cf2777b1b7a |
| D00-249.39 | SEE_ORIGINAL_COLUMNS | L871 | 3 / 2c2bee720590:4bcf530567a6#L1347-1347 | fa68f8477095 | 655ea8e4d761/75d01abd517c |
| D00-249.40 | SEE_ORIGINAL_COLUMNS | L872 | 3 / 1847ed96246d:71cd82e50906#L756-756 | cefd9f553f2e | 43ee64b20c11/0b6e33c988be |
| D00-249.41 | DIRECT_JSON | L873 | 3 / f21383539878:cea3062261ef#L605-605 | 203369f02437 | 0f769de48f44/a05fecf633d4 |
| D00-249.42 | DIRECT_JSON | L874 | 3 / 91e36d796a73:ea5c3bb6a5bf#L635-635 | ea6096097854 | b6637045c7d8/d5c364d38fd1 |
| D00-249.43 | SEE_ORIGINAL_COLUMNS | L875 | 3 / 23427e714412:3d62518a2c5c#L328-328 | 9958183a5c2d | eea42e126b75/738ee8d5e7b3 |
| D00-249.44 | SEE_ORIGINAL_COLUMNS | L876 | 3 / 23427e714412:3d62518a2c5c#L329-329 | d29e7cd47a06 | 93a42211ef9f/cd7c35212397 |
| D00-249.45 | SEE_ORIGINAL_COLUMNS | L877 | 3 / 23427e714412:3d62518a2c5c#L330-330 | a31b9675f4e8 | acdd062db2c3/5e4d0d9d43cd |
| D00-249.46 | SEE_ORIGINAL_COLUMNS | L878 | 3 / 23427e714412:3d62518a2c5c#L331-331 | 9dada962b8c0 | 5e17825b528a/7a1f56b8d4ba |
| D00-249.47 | SEE_ORIGINAL_COLUMNS | L879 | 3 / 23427e714412:3d62518a2c5c#L610-610 | 57df001e1da4 | a3efd3a72267/d25f3ca429ee |
| D00-249.48 | SEE_ORIGINAL_COLUMNS | L880 | 3 / 2c9f6ef2068c:97cb126e184f#L290-290 | 15d1e86b220b | 07afcbac2168/6938f7c3361e |
| D00-249.49 | SEE_ORIGINAL_COLUMNS | L881 | 3 / 2c9f6ef2068c:97cb126e184f#L291-291 | 5471c43f6a7f | 91479c8e0e37/84fb1b099d32 |
| D00-249.50 | SEE_ORIGINAL_COLUMNS | L882 | 3 / 2c9f6ef2068c:97cb126e184f#L292-292 | bd2bb8aee1ef | aeb7a3d6e195/236d7257532a |
| D00-249.51 | SEE_ORIGINAL_COLUMNS | L883 | 3 / 2c9f6ef2068c:97cb126e184f#L293-293 | 5bc101c12461 | c78f7aaf9a83/3db57c334cf6 |
| D00-250.52 | DIRECT_JSON | L884 | 3 / 2c2bee720590:4bcf530567a6#L351-351 | db1e7ba9527a | 9417743b2cff/cbb2a03c6380 |
| D00-250.53 | DIRECT_JSON | L885 | 3 / 2c2bee720590:4bcf530567a6#L520-520 | 0d17318fc26f | b1993d0826c6/06063805e276 |
| D00-250.54 | SEE_ORIGINAL_COLUMNS | L886 | 3 / 2c2bee720590:4bcf530567a6#L1348-1348 | 7ed768ecc881 | b960a6d1157e/66d669792bed |
| D00-250.55 | SEE_ORIGINAL_COLUMNS | L887 | 3 / 1847ed96246d:71cd82e50906#L757-757 | aa5db18ffb0f | 2d46953047e7/1f11679f107f |
| D00-250.56 | DIRECT_JSON | L888 | 3 / 91e36d796a73:ea5c3bb6a5bf#L642-642 | c92db30c88d7 | 7612d6c0e86d/b77a638d03ba |
| D00-250.57 | SEE_ORIGINAL_COLUMNS | L889 | 3 / 23427e714412:3d62518a2c5c#L613-613 | 4c3cdd455a74 | d35136ae37fb/6039ef889bec |
| D00-250.58 | SEE_ORIGINAL_COLUMNS | L890 | 3 / 2c9f6ef2068c:97cb126e184f#L301-301 | 05c71c82e21c | a44846ebbda3/ccdf06f853e6 |
| D00-250.59 | SEE_ORIGINAL_COLUMNS | L891 | 3 / 2c9f6ef2068c:97cb126e184f#L302-302 | eced98e87a34 | 15b46404f29e/5ad3dc772571 |
| D00-250.60 | SEE_ORIGINAL_COLUMNS | L892 | 3 / 2c9f6ef2068c:97cb126e184f#L625-625 | 7de70089424d | 38c10fc44054/c1925bd862e1 |
| D00-251.61 | SEE_ORIGINAL_COLUMNS | L893 | 3 / 2c2bee720590:4bcf530567a6#L352-352 | 26354c6866ef | 6756d68fe64e/50d73b51670b |
| D00-251.62 | DIRECT_JSON | L894 | 3 / 2c2bee720590:4bcf530567a6#L521-521 | 0a7649d3f7b3 | 739f7e22d8ec/a7e5f52bde42 |
| D00-251.63 | SEE_ORIGINAL_COLUMNS | L895 | 3 / 2c2bee720590:4bcf530567a6#L1349-1349 | 6764e3a58d87 | 6ecf2076e93c/72b4b94d59fd |
| D00-251.64 | SEE_ORIGINAL_COLUMNS | L896 | 3 / 1847ed96246d:71cd82e50906#L758-758 | 5cdc271721b5 | 1520829dcddd/c50655483447 |
| D00-251.65 | SEE_ORIGINAL_COLUMNS | L897 | 3 / 23427e714412:3d62518a2c5c#L616-616 | 2d1035b7fa54 | 0ecea5509380/6e250add8ece |
| D00-251.66 | SEE_ORIGINAL_COLUMNS | L898 | 3 / 2c9f6ef2068c:97cb126e184f#L303-303 | f09abee8f812 | eddb2f56f3b1/7bbf881d0059 |
| D00-251.67 | SEE_ORIGINAL_COLUMNS | L899 | 3 / 2c9f6ef2068c:97cb126e184f#L304-304 | 994961d241cb | e7c199cad97b/a2db1a826bf8 |
| D00-251.68 | SEE_ORIGINAL_COLUMNS | L900 | 3 / 2c9f6ef2068c:97cb126e184f#L626-626 | 85da60be22ad | 5a077b93ea49/c9e425265721 |
| D00-252.69 | SEE_ORIGINAL_COLUMNS | L901 | 3 / 2c2bee720590:4bcf530567a6#L353-353 | d2aa131dad5c | 33ceb0084f00/196ef59b4690 |
| D00-252.70 | DIRECT_JSON | L902 | 3 / 2c2bee720590:4bcf530567a6#L522-522 | e48999c845db | c158f3a01515/c9c0f558426d |
| D00-252.71 | SEE_ORIGINAL_COLUMNS | L903 | 3 / 2c2bee720590:4bcf530567a6#L1350-1350 | 9131897ba3ca | 2a3186aae9c7/6b8be313c8a4 |
| D00-252.72 | SEE_ORIGINAL_COLUMNS | L904 | 3 / 1847ed96246d:71cd82e50906#L759-759 | 485c47aef496 | 3161b16bd696/384acdc4e0f0 |
| D00-252.73 | SEE_ORIGINAL_COLUMNS | L905 | 3 / 2c9f6ef2068c:97cb126e184f#L305-305 | 3f79e8502df5 | e20b64a8a4c5/bd6cbb1a9ce7 |
| D00-252.74 | SEE_ORIGINAL_COLUMNS | L906 | 3 / 2c9f6ef2068c:97cb126e184f#L306-306 | c8250d7b3f2b | 61330078a636/c7f812b9b629 |
| D00-252.75 | SEE_ORIGINAL_COLUMNS | L907 | 3 / 2c9f6ef2068c:97cb126e184f#L629-629 | 9c6cf75cb9bd | 94776cf39804/723f6f9c1fd7 |
| D00-252.76 | SEE_ORIGINAL_COLUMNS | L908 | 3 / e0837647b02d:ba8eed7dcf0a#L568-568 | ee4577d22acf | e7fd0b0b3248/b542e66c075e |
| D00-252.77 | SEE_ORIGINAL_COLUMNS | L909 | 3 / e0837647b02d:ba8eed7dcf0a#L580-580 | 528588bf5d2c | d033b567a7f6/690ca8256c78 |
| D00-252.78 | SEE_ORIGINAL_COLUMNS | L910 | 3 / 3fbb4955681e:419a0ae6a55a#L263-263 | 887b34080eba | 3e05f2af6b8b/5d6ecf8190ca |
| D00-252.79 | SEE_ORIGINAL_COLUMNS | L911 | 3 / 3fbb4955681e:419a0ae6a55a#L570-570 | 4ec8fff34b16 | 898fab5f293a/7ef45e6bba6f |
| D00-253.80 | SEE_ORIGINAL_COLUMNS | L912 | 3 / 2c2bee720590:4bcf530567a6#L354-354 | 4935efc70181 | 82870ce54581/8dc0c7a897de |
| D00-253.81 | DIRECT_JSON | L913 | 3 / 2c2bee720590:4bcf530567a6#L523-523 | a0c396b494c3 | c92aedc34ca2/d5ba8b684678 |
| D00-253.82 | SEE_ORIGINAL_COLUMNS | L914 | 3 / 2c2bee720590:4bcf530567a6#L1351-1351 | a27c3e97d0cb | 20252c45c3f5/cb79acf70b8f |
| D00-253.83 | SEE_ORIGINAL_COLUMNS | L915 | 3 / 1847ed96246d:71cd82e50906#L760-760 | 0b36cce7488b | 41784ea39000/cf1085c5690d |
| D00-253.84 | SEE_ORIGINAL_COLUMNS | L916 | 3 / 245bc71e301a:c8d1915acd3d#L263-263 | 752855a51482 | 21b589b5a126/eae8bf18394b |
| D00-253.85 | SEE_ORIGINAL_COLUMNS | L917 | 3 / 22362563ee97:f0862c177dce#L254-254 | 313031b52ffe | dfa8476cbc42/3c3c244da18a |
| D00-253.86 | SEE_ORIGINAL_COLUMNS | L918 | 3 / 22362563ee97:f0862c177dce#L547-547 | 8f13225f8bc1 | c771421ddabd/9121b9b84407 |
| D00-253.87 | SEE_ORIGINAL_COLUMNS | L919 | 3 / e0837647b02d:ba8eed7dcf0a#L570-570 | c510ce0860d3 | b48c17e86c36/ed19794a543e |
| D00-253.88 | SEE_ORIGINAL_COLUMNS | L920 | 3 / e0837647b02d:ba8eed7dcf0a#L582-582 | ec4a16ba2993 | 9e066f95cfd3/c226a9c49e77 |
| D00-253.89 | SEE_ORIGINAL_COLUMNS | L921 | 3 / 3fbb4955681e:419a0ae6a55a#L264-264 | a43e6230c14c | 64ec3dd2426c/d0c9294b60fc |
| D00-253.90 | SEE_ORIGINAL_COLUMNS | L922 | 3 / 3fbb4955681e:419a0ae6a55a#L571-571 | 3e4bb2935d4c | dbfeb463bdb3/4b39627ceff5 |
| D00-253.91 | SEE_ORIGINAL_COLUMNS | L923 | 3 / b33d4ac74bd1:f3b1949a99cd#L262-262 | b0880b662a93 | 192529452c45/f7a02d32b34f |
| D00-253.92 | SEE_ORIGINAL_COLUMNS | L924 | 3 / b33d4ac74bd1:f3b1949a99cd#L549-549 | 40260b288a68 | 969f3a547cbc/fb38074e2b60 |
| D00-254.93 | SEE_ORIGINAL_COLUMNS | L925 | 3 / 2c2bee720590:4bcf530567a6#L355-355 | 4d17b16776d9 | 91bc04c51ca5/51b75123ab26 |
| D00-254.94 | DIRECT_JSON | L926 | 3 / 2c2bee720590:4bcf530567a6#L524-524 | b455c6adb780 | b865502fd85d/95e2dc756191 |
| D00-254.95 | SEE_ORIGINAL_COLUMNS | L927 | 3 / 2c2bee720590:4bcf530567a6#L1352-1352 | 3d7f6208af23 | a88fac6b4d88/53965b21ab4d |
| D00-254.96 | SEE_ORIGINAL_COLUMNS | L928 | 3 / 1847ed96246d:71cd82e50906#L770-770 | f22cfd45b79e | 2597afcbff4e/c64ceb362185 |
| D00-254.97 | SEE_ORIGINAL_COLUMNS | L929 | 3 / 1847ed96246d:71cd82e50906#L1081-1081 | 4055d5875a8d | 15e7200121c7/64f51dff8a4b |
| D00-254.98 | SEE_ORIGINAL_COLUMNS | L930 | 3 / f908be6058f9:931b6dca7f92#L312-312 | 725c5b6e75aa | 2ffe7f1ee513/9c1e8f153236 |
| D00-254.99 | SEE_ORIGINAL_COLUMNS | L931 | 3 / f908be6058f9:931b6dca7f92#L868-868 | 48b4502870d6 | 5b6882ccd79d/6cb70efe6e70 |
| D00-254.100 | SEE_ORIGINAL_COLUMNS | L932 | 3 / 245bc71e301a:c8d1915acd3d#L264-264 | c8f0a79fe662 | a37818f64bdd/9462a8d2c549 |
| D00-254.101 | SEE_ORIGINAL_COLUMNS | L933 | 3 / 245bc71e301a:c8d1915acd3d#L302-302 | dc13526bd572 | d52241b6e7b1/ba8a1a4e5a3a |
| D00-254.102 | SEE_ORIGINAL_COLUMNS | L934 | 3 / 245bc71e301a:c8d1915acd3d#L843-843 | a790197f4ec5 | cfc3aae94225/527ce5bb7908 |
| D00-254.103 | SEE_ORIGINAL_COLUMNS | L935 | 3 / 245bc71e301a:c8d1915acd3d#L854-854 | 594e43ecf0f1 | 7baebc2f9c26/6a1bca30e659 |
| D00-254.104 | SEE_ORIGINAL_COLUMNS | L936 | 3 / 22362563ee97:f0862c177dce#L255-255 | 3bf4c1284e5d | ed4d0a866088/a9bd86beda77 |
| D00-254.105 | SEE_ORIGINAL_COLUMNS | L937 | 3 / 22362563ee97:f0862c177dce#L548-548 | 71e7aec61e4f | 376768b62489/3968fb00e30b |
| D00-254.106 | SEE_ORIGINAL_COLUMNS | L938 | 3 / 3fbb4955681e:419a0ae6a55a#L265-265 | 4a3bf4e7adea | b8a8887871a1/a01bba85bf3c |
| D00-254.107 | SEE_ORIGINAL_COLUMNS | L939 | 3 / 3fbb4955681e:419a0ae6a55a#L572-572 | 7653de5ce658 | 81adbba09b99/e0b99de6720a |
| D00-254.108 | SEE_ORIGINAL_COLUMNS | L940 | 3 / b33d4ac74bd1:f3b1949a99cd#L263-263 | 985028e665a0 | 683ecf5f3173/f2556570bddb |
| D00-254.109 | SEE_ORIGINAL_COLUMNS | L941 | 3 / b33d4ac74bd1:f3b1949a99cd#L550-550 | 751d49a2516e | c5d9a92f691e/2bddb7add71c |
| D00-254.110 | SEE_ORIGINAL_COLUMNS | L942 | 3 / 9d7768a63e9a:3188adce5dae#L642-642 | 926efd152406 | 3557fec4fd0e/39f844bf4ccf |
| D00-255.111 | DIRECT_JSON | L943 | 3 / 2c2bee720590:4bcf530567a6#L525-525 | 01a52afa2f5a | af2c93a4be75/e94d867e20bf |
| D00-255.112 | SEE_ORIGINAL_COLUMNS | L944 | 3 / 2c2bee720590:4bcf530567a6#L1353-1353 | d76fcaa60004 | f6374b85ae7f/4c0e7a6160e1 |
| D00-255.113 | SEE_ORIGINAL_COLUMNS | L945 | 3 / 1847ed96246d:71cd82e50906#L771-771 | 1a1066168e58 | 6612e9636e8a/47ca72fce13b |
| D00-255.114 | SEE_ORIGINAL_COLUMNS | L946 | 3 / 1847ed96246d:71cd82e50906#L1082-1082 | f38d18d1787f | 8196fd3cec10/b98ca3e609a7 |
| D00-255.115 | SEE_ORIGINAL_COLUMNS | L947 | 3 / f908be6058f9:931b6dca7f92#L313-313 | f67a40918668 | 782181060024/a2695430a849 |
| D00-255.116 | SEE_ORIGINAL_COLUMNS | L948 | 3 / f908be6058f9:931b6dca7f92#L869-869 | 743a963b5029 | 2652c2452159/d4c6b197d352 |
| D00-255.117 | SEE_ORIGINAL_COLUMNS | L949 | 3 / 245bc71e301a:c8d1915acd3d#L265-265 | 2c678c571867 | 01539615c5f9/566d9320e2ba |
| D00-255.118 | SEE_ORIGINAL_COLUMNS | L950 | 3 / 245bc71e301a:c8d1915acd3d#L269-269 | 6765ffa19a3a | 2b1612d1a0d4/17238db005d5 |
| D00-255.119 | SEE_ORIGINAL_COLUMNS | L951 | 3 / 245bc71e301a:c8d1915acd3d#L272-272 | 2d6022bb0ece | e3a09bff59aa/3d132546a2ae |
| D00-255.120 | SEE_ORIGINAL_COLUMNS | L952 | 3 / 245bc71e301a:c8d1915acd3d#L303-303 | b5cce04af5b4 | 9320bb7e8230/c045b59087e4 |
| D00-255.121 | SEE_ORIGINAL_COLUMNS | L953 | 3 / 245bc71e301a:c8d1915acd3d#L844-844 | b9305808b958 | c5a0bb8dad02/48c39ccbc337 |
| D00-255.122 | SEE_ORIGINAL_COLUMNS | L954 | 3 / 22362563ee97:f0862c177dce#L256-256 | 5ca16bc7834a | 962d8fb43732/55dc2db89310 |
| D00-255.123 | SEE_ORIGINAL_COLUMNS | L955 | 3 / 22362563ee97:f0862c177dce#L549-549 | 6c026a505df4 | dbc1dcec0ac9/ac6eb50b01de |
| D00-255.124 | SEE_ORIGINAL_COLUMNS | L956 | 3 / 22362563ee97:f0862c177dce#L553-553 | 33ac32dcf11b | cee33620fb69/c212da34df92 |
| D00-255.125 | SEE_ORIGINAL_COLUMNS | L957 | 3 / 22362563ee97:f0862c177dce#L556-556 | 5f2eb67861c9 | b174bc8b644f/fcb0d261fe9c |
| D00-255.126 | SEE_ORIGINAL_COLUMNS | L958 | 3 / b33d4ac74bd1:f3b1949a99cd#L264-264 | 995e19274f96 | 0735a7a7316b/e77d06b214b5 |
| D00-255.127 | SEE_ORIGINAL_COLUMNS | L959 | 3 / b33d4ac74bd1:f3b1949a99cd#L551-551 | bbaf9c89b798 | 85c3467cf188/0fef8b3b2332 |
| D00-255.128 | SEE_ORIGINAL_COLUMNS | L960 | 3 / 9d7768a63e9a:3188adce5dae#L643-643 | f29c77a47c83 | ca48e64cdbc7/eaec432d5fcc |
| D00-256.129 | SEE_ORIGINAL_COLUMNS | L961 | 3 / 2c2bee720590:4bcf530567a6#L356-356 | a5fee4ef61d8 | 0c4ce19a96b1/0dc0766b12f4 |
| D00-256.130 | DIRECT_JSON | L962 | 3 / 2c2bee720590:4bcf530567a6#L526-526 | 830458f0d5b9 | 0d8f7a9c7d24/0d414e25f64c |
| D00-256.131 | SEE_ORIGINAL_COLUMNS | L963 | 3 / 2c2bee720590:4bcf530567a6#L1354-1354 | 9df2ec0526e6 | 45be60ac5975/7e4df9cf0bf8 |
| D00-256.132 | SEE_ORIGINAL_COLUMNS | L964 | 3 / 1847ed96246d:71cd82e50906#L772-772 | 4dbb84a6d191 | f5482ca56d3a/dfcf36f84644 |
| D00-256.133 | SEE_ORIGINAL_COLUMNS | L965 | 3 / 1847ed96246d:71cd82e50906#L1083-1083 | ceac99a9febc | 538ec069934b/b3d2aa8165d9 |
| D00-256.134 | SEE_ORIGINAL_COLUMNS | L966 | 3 / f908be6058f9:931b6dca7f92#L314-314 | 55f49a6ae6a4 | dfa3f7e925b6/0ea42fd59248 |
| D00-256.135 | SEE_ORIGINAL_COLUMNS | L967 | 3 / f908be6058f9:931b6dca7f92#L870-870 | 053546c359fa | 5bd0e13b5489/4cee2ec57722 |
| D00-256.136 | SEE_ORIGINAL_COLUMNS | L968 | 3 / 245bc71e301a:c8d1915acd3d#L304-304 | d8fd887c2a37 | 4fdc16e51902/beb09c5f0eca |
| D00-256.137 | SEE_ORIGINAL_COLUMNS | L969 | 3 / 245bc71e301a:c8d1915acd3d#L845-845 | 3566ed1d1d61 | db6116d5b4d1/25b6ff63a450 |
| D00-256.138 | SEE_ORIGINAL_COLUMNS | L970 | 3 / b33d4ac74bd1:f3b1949a99cd#L265-265 | 496c6d8b62c2 | 6a1ce5c259ae/99e80b7337dd |
| D00-256.139 | SEE_ORIGINAL_COLUMNS | L971 | 3 / b33d4ac74bd1:f3b1949a99cd#L552-552 | d27427dc058b | 0ab16bca23b0/578a600bcf2e |
| D00-256.140 | SEE_ORIGINAL_COLUMNS | L972 | 3 / 9d7768a63e9a:3188adce5dae#L644-644 | 13e80360ac97 | 22f2ad4779f0/86ca341ba5bb |
| D00-257.141 | SEE_ORIGINAL_COLUMNS | L973 | 3 / 2c2bee720590:4bcf530567a6#L357-357 | 5eb349a7ecd3 | cf9b5ed54f4b/ca64606b9af6 |
| D00-257.142 | DIRECT_JSON | L974 | 3 / 2c2bee720590:4bcf530567a6#L527-527 | 0be838c923ce | f1d5da7ee8ff/3409b58e8645 |
| D00-257.143 | SEE_ORIGINAL_COLUMNS | L975 | 3 / 2c2bee720590:4bcf530567a6#L1355-1355 | 23f60153eb59 | dfa5f2354076/8e2993f1e080 |
| D00-257.144 | SEE_ORIGINAL_COLUMNS | L976 | 3 / 1847ed96246d:71cd82e50906#L773-773 | b96a1048a0aa | 597f208788f2/6cb84bb7bffe |
| D00-257.145 | SEE_ORIGINAL_COLUMNS | L977 | 3 / 1847ed96246d:71cd82e50906#L1084-1084 | b3caf730bd93 | 91b541064806/c921a3150a6b |
| D00-257.146 | SEE_ORIGINAL_COLUMNS | L978 | 3 / f908be6058f9:931b6dca7f92#L315-315 | 8e23d2256103 | 67ee1cf400dd/b4c4b1652af7 |
| D00-257.147 | SEE_ORIGINAL_COLUMNS | L979 | 3 / f908be6058f9:931b6dca7f92#L871-871 | 737a01b8f65e | b965f542619c/bb45468b6c3a |
| D00-257.148 | SEE_ORIGINAL_COLUMNS | L980 | 3 / 245bc71e301a:c8d1915acd3d#L305-305 | 3d69a56178cb | 1cf1c50e9abd/cdcc64c17708 |
| D00-257.149 | SEE_ORIGINAL_COLUMNS | L981 | 3 / 245bc71e301a:c8d1915acd3d#L846-846 | deaa965ae13a | 08230dbcb6a4/396ddef97adb |
| D00-257.150 | SEE_ORIGINAL_COLUMNS | L982 | 3 / 9d7768a63e9a:3188adce5dae#L645-645 | ae281c57199d | 5bb45122abff/4493ae7ccc26 |
| D00-258.151 | DIRECT_JSON | L983 | 3 / 2c2bee720590:4bcf530567a6#L528-528 | c825eb1302c2 | fc975d544937/7a6880281bee |
| D00-258.152 | SEE_ORIGINAL_COLUMNS | L984 | 3 / 2c2bee720590:4bcf530567a6#L1356-1356 | a45f6674aa78 | 5a8754d486d9/8ab61a6ec54a |
| D00-258.153 | SEE_ORIGINAL_COLUMNS | L985 | 3 / 1847ed96246d:71cd82e50906#L774-774 | 6c5bd33ff5f4 | 04103498730a/35a7507a6edd |
| D00-258.154 | SEE_ORIGINAL_COLUMNS | L986 | 3 / 1847ed96246d:71cd82e50906#L1085-1085 | f88af3eac4ae | e21195d85a1c/54e08555cef3 |
| D00-258.155 | SEE_ORIGINAL_COLUMNS | L987 | 3 / f908be6058f9:931b6dca7f92#L316-316 | e2cb0e209314 | 6f094004c34a/c68523695e70 |
| D00-258.156 | SEE_ORIGINAL_COLUMNS | L988 | 3 / f908be6058f9:931b6dca7f92#L872-872 | d8c89c57123d | 424a7736bd3c/e3a12c8d65ba |
| D00-258.157 | SEE_ORIGINAL_COLUMNS | L989 | 3 / 245bc71e301a:c8d1915acd3d#L306-306 | a4338293050f | 304311a36f49/e0ad29e18812 |
| D00-258.158 | SEE_ORIGINAL_COLUMNS | L990 | 3 / 245bc71e301a:c8d1915acd3d#L849-849 | 3ae2161cd226 | 5e1484f3a5b8/3ef8e136af71 |
| D00-258.159 | SEE_ORIGINAL_COLUMNS | L991 | 3 / 245bc71e301a:c8d1915acd3d#L855-855 | 495d946e2492 | a6832bd5652d/7d78477b5917 |
| D00-259.160 | DIRECT_JSON | L992 | 3 / 2c2bee720590:4bcf530567a6#L529-529 | 5b531e0ab8ca | 3aa540488976/0aa86764f4ea |
| D00-259.161 | SEE_ORIGINAL_COLUMNS | L993 | 3 / 2c2bee720590:4bcf530567a6#L1357-1357 | a0073df0ca4c | 5aa6dab64f11/c739948d4f95 |
| D00-259.162 | SEE_ORIGINAL_COLUMNS | L994 | 3 / 1847ed96246d:71cd82e50906#L775-775 | 28adde2e760c | 1561603482c7/d0b34b308723 |
| D00-259.163 | SEE_ORIGINAL_COLUMNS | L995 | 3 / 1847ed96246d:71cd82e50906#L1086-1086 | a8e2a0102428 | a7110b0e1bcf/1458be3ab3c4 |
| D00-259.164 | SEE_ORIGINAL_COLUMNS | L996 | 3 / f908be6058f9:931b6dca7f92#L317-317 | 7d83981c5332 | 45c73b44bb61/654a6a4cbcdb |
| D00-259.165 | SEE_ORIGINAL_COLUMNS | L997 | 3 / f908be6058f9:931b6dca7f92#L873-873 | 9ce9dc2320ae | 091da01e0387/32da0c1f92c4 |
| D00-260.166 | DIRECT_JSON | L998 | 3 / 2c2bee720590:4bcf530567a6#L530-530 | fbf781c1b269 | 73af87f0f296/e04723a99c0e |
| D00-260.167 | SEE_ORIGINAL_COLUMNS | L999 | 3 / 2c2bee720590:4bcf530567a6#L1358-1358 | c2a55f5ab1cf | 5bb5249ae1db/868e1a01e7de |
| D00-260.168 | SEE_ORIGINAL_COLUMNS | L1000 | 3 / 1847ed96246d:71cd82e50906#L776-776 | 7a2fa2291825 | 3be019cc2440/2ce93c85a527 |
| D00-260.169 | SEE_ORIGINAL_COLUMNS | L1001 | 3 / 1847ed96246d:71cd82e50906#L1087-1087 | 6f642c36c9b0 | 8a8cdf7c3e81/b8802af10ab5 |
| D00-261.170 | DIRECT_JSON | L1002 | 3 / 2c2bee720590:4bcf530567a6#L531-531 | 290dc5947e16 | 9592df01c210/6e7d031b2679 |
| D00-261.171 | SEE_ORIGINAL_COLUMNS | L1003 | 3 / 2c2bee720590:4bcf530567a6#L1359-1359 | b50eb30af1b4 | b135f2fe3945/e98d15688b0b |

### 19 份首判

| 项 | 状态 | 270 D 行 | 本次直接出处数 / 首例 | 核证材料短签 | 本席规范签/含尾签件 |
| --- | --- | --- | --- | --- | --- |
| D00-245 | FIRST_AS_WRITTEN | L1005 | 4 / 05c34fc66ec7:79d6e7fabe27#L28-28 | bd6b0c7cf10b | 6cc96051970b/8871566a4c45 |
| D00-246 | FIRST_AS_WRITTEN | L1006 | 4 / 69bb35cdb2b7:1ce26bc394dd#L28-28 | aa051059f1fe | 97760135b022/b4cbe3fed43e |
| D00-247 | FIRST_AS_WRITTEN | L1007 | 1 / 2d92b602ff1a:b7c6bb58f22e#L301-301 | 7c45334f8f4e | c7b5e007fdd3/e15310732eab |
| D00-248 | FIRST_AS_WRITTEN | L1008 | 5 / 22ba66977526:fdf994784d69#L26-26 | bdab47b495d4 | 5fc49ec78543/bfc12f93c0e4 |
| D00-249 | FIRST_AS_WRITTEN | L1009 | 2 / f21383539878:cea3062261ef#L341-341 | 25165d4d1a7e | 89a0e42a6e50/05c0da9d6614 |
| D00-250 | FIRST_AS_WRITTEN | L1010 | 2 / 91e36d796a73:ea5c3bb6a5bf#L145-145 | 5939b6781fee | 215d3d7a3c01/4c1ec15a58bb |
| D00-251 | FIRST_AS_WRITTEN | L1011 | 2 / 23427e714412:3d62518a2c5c#L335-335 | d0b3d30e6994 | 65a315d4e996/058ff6ba6012 |
| D00-252 | FIRST_AS_WRITTEN | L1012 | 4 / 2c9f6ef2068c:97cb126e184f#L297-297 | 392027fd7458 | ee252cbc629c/9dac55eade60 |
| D00-253 | FIRST_AS_WRITTEN | L1013 | 3 / e0837647b02d:ba8eed7dcf0a#L247-247 | c95c5a8ff01f | 1c7c7297dd59/a8a8338f45a9 |
| D00-254 | FIRST_AS_WRITTEN | L1014 | 2 / 3fbb4955681e:419a0ae6a55a#L265-265 | 5937070eaa1a | e2200a7f0a36/bec941b7ee3e |
| D00-255 | FIRST_AS_WRITTEN | L1015 | 4 / 22362563ee97:f0862c177dce#L256-256 | b40e67a0d2de | a001a3ccc4db/da392ce918e1 |
| D00-256 | FIRST_AS_WRITTEN | L1016 | 3 / b33d4ac74bd1:f3b1949a99cd#L207-207 | 69212a9ace20 | 2fc227977435/5984ae94bd19 |
| D00-257 | FIRST_AS_WRITTEN | L1017 | 1 / 9d7768a63e9a:3188adce5dae#L645-645 | 3d2ec98b8c50 | eab2a665b113/763d2b700985 |
| D00-258 | FIRST_AS_WRITTEN | L1018 | 4 / 245bc71e301a:c8d1915acd3d#L298-298 | 69882451e1aa | d7c469b0ffe5/eaec615bc5a7 |
| D00-259 | FIRST_AS_WRITTEN | L1019 | 4 / f908be6058f9:931b6dca7f92#L81-81 | 870cafabb676 | a4fa0a84a99e/1f5c14dec347 |
| D00-260 | FIRST_AS_WRITTEN | L1020 | 4 / 1847ed96246d:71cd82e50906#L88-88 | b97e4cbdd2b1 | bb3bd1b290a5/d207f1229825 |
| D00-261 | FIRST_AS_WRITTEN | L1021 | 2 / 2c2bee720590:4bcf530567a6#L531-531 | e8ba7ff9bff7 | f71082a1a717/baa3e4112c8b |
| D00-262 | FIRST_AS_WRITTEN | L1022 | 4 / 6418f5aa35f7:b1fd11854dd8#L522-522 | 66fed54e56cc | 871d48c76e97/243317773837 |
| D00-263 | FIRST_AS_WRITTEN | L1023 | 2 / d8fa3dc37ac5:8820fae01dda#L734-734 | 6c4a25f1dd4b | 4c2594a0d6ae/4628f74628eb |

### 阶段来源按原版

| 项 | 状态 | 270 D 行 | 本次直接出处数 / 首例 | 核证材料短签 | 本席规范签/含尾签件 |
| --- | --- | --- | --- | --- | --- |
| 236.FIRST | ORIGIN_AS_WRITTEN | L1027 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | 2f1aeeac32e6 | 8498edea61e0/596e8575d0b9 |
| 236.D | ORIGIN_AS_WRITTEN | L1028 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | 0be0dddea569 | 5ecfca64c1bd/153fad219d7a |
| 236.T | ORIGIN_AS_WRITTEN | L1029 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | 60cec778bf93 | 5cd42a5e998d/185c9547a778 |
| 236.E | ORIGIN_AS_WRITTEN | L1030 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | df9a415fb6e3 | c35d43ce6a28/28e3751630d2 |
| 236.M | ORIGIN_AS_WRITTEN | L1031 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | 28facbed2c56 | e1791d0671bd/ebc4d5b00727 |
| 237.FIRST | ORIGIN_AS_WRITTEN | L1032 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | 36925f7f6401 | 60bff6c7a7b7/83ce0506036e |
| 237.D | ORIGIN_AS_WRITTEN | L1033 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | f5bb5ea7b3ba | adb9a058d1bd/48e3b6830fcb |
| 237.T | ORIGIN_AS_WRITTEN | L1034 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | 643c1e34fafd | f85694f6aaf4/41d4f1aaa929 |
| 237.E | ORIGIN_AS_WRITTEN | L1035 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | 8ffb0000e358 | 75177412dc3e/a521adf75a89 |
| 237.M | ORIGIN_AS_WRITTEN | L1036 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | 519dc731f07d | a0f22e626136/c5d04ef8a788 |
| 238.FIRST | ORIGIN_AS_WRITTEN | L1037 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | b282af5330b4 | d25f205a9df8/b47c00c13d57 |
| 238.D | ORIGIN_AS_WRITTEN | L1038 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | 7572b5c8b250 | 52f712a2c024/b3f1c1efa5a2 |
| 238.T | ORIGIN_AS_WRITTEN | L1039 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | bdc903f3bb30 | 2ce0e55f3b37/fa51690e25df |
| 238.E | ORIGIN_AS_WRITTEN | L1040 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | 0d1c49eb5953 | c2143afb590e/b04295501f52 |
| 238.M | ORIGIN_AS_WRITTEN | L1041 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | a190bee125ca | b22dc298fd33/42cc709f99d8 |
| 239.FIRST | ORIGIN_AS_WRITTEN | L1042 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | d38067596276 | 6b846f455f2a/193f536a97d8 |
| 239.D | ORIGIN_AS_WRITTEN | L1043 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | ca362e00e03b | 5cb1677639bf/e2d94bead787 |
| 239.T | ORIGIN_AS_WRITTEN | L1044 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | 411afb830f0e | 4a4c6a2fb34c/8875c6903cc9 |
| 239.E | ORIGIN_AS_WRITTEN | L1045 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | 85ee21a22c30 | 2b91ca574e0c/52cf8cce6ac0 |
| 239.M | ORIGIN_AS_WRITTEN | L1046 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | e481996a58ea | 4420a92708af/73ff2bd7d084 |
| 240.FIRST | ORIGIN_AS_WRITTEN | L1047 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | ed8ea323817e | e8365da17d03/e3cc69fc2faf |
| 240.D | ORIGIN_AS_WRITTEN | L1048 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | bafb91b31705 | a2f938692026/96b3c9cc6dc1 |
| 240.T | ORIGIN_AS_WRITTEN | L1049 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | 1dc166bce338 | 5ec5efbb5f0b/2f29fa80fa65 |
| 240.E | ORIGIN_AS_WRITTEN | L1050 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | 68afa4da6ea8 | fc1fcc6e61c9/ca0e92d12779 |
| 240.M | ORIGIN_AS_WRITTEN | L1051 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | f2e1d9c31684 | cf25e6fe40ea/908ca07a79c4 |
| 241.FIRST | ORIGIN_AS_WRITTEN | L1052 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | f98b735480b7 | 9730df27065c/5d42fa1970ae |
| 241.D | ORIGIN_AS_WRITTEN | L1053 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | f73c40495f40 | 2a10846ea439/f91c1b1e60d6 |
| 241.T | ORIGIN_AS_WRITTEN | L1054 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | 9dbf9759fc69 | e26b7187a57d/752f9a8cd2f0 |
| 241.E | ORIGIN_AS_WRITTEN | L1055 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | 4163882265fe | 07f6961529aa/0ceabb5fea4f |
| 241.M | ORIGIN_AS_WRITTEN | L1056 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | bc87f008c64b | 4b89eb57390b/03bf06cbcfd5 |
| 242.FIRST | ORIGIN_AS_WRITTEN | L1057 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | 118a8ec420d1 | 229697564247/9eb6b3ddbec3 |
| 242.D | ORIGIN_AS_WRITTEN | L1058 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | 0fe649806592 | ae7dd4faec14/e35b0ed36148 |
| 242.T | ORIGIN_AS_WRITTEN | L1059 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | fdca0520fef5 | d70cd66f9bdd/cf4ddec6371f |
| 242.E | ORIGIN_AS_WRITTEN | L1060 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | 40742fa3bea1 | e5fb551b1518/9f224e3fce1a |
| 242.M | ORIGIN_AS_WRITTEN | L1061 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | 9a479cd820c4 | 3dae15006200/28ec610e20a0 |
| 243.FIRST | ORIGIN_AS_WRITTEN | L1062 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | 2a509c36f889 | eb74d2865d43/0574e447d596 |
| 243.D | ORIGIN_AS_WRITTEN | L1063 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | 7f85e69a9a69 | 46c55692c05e/6b630295c1fc |
| 243.T | ORIGIN_AS_WRITTEN | L1064 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | d2d8b6f136a2 | b2da75deae0a/bac675398b03 |
| 243.E | ORIGIN_AS_WRITTEN | L1065 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | bf8130fd32ed | 31e1aab3e946/06fe7d7efec4 |
| 243.M | ORIGIN_AS_WRITTEN | L1066 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | 5eedf8a1b9ce | 221b850fb0e2/c24d1985f0a3 |
| 244.FIRST | ORIGIN_AS_WRITTEN | L1067 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | 476b07a7cbd8 | 70bc13a3f7c7/f2c1a014fe3c |
| 244.D | ORIGIN_AS_WRITTEN | L1068 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | 0dcabb78aac8 | e26cae0ddc9e/c80c0d9c65d2 |
| 244.T | ORIGIN_AS_WRITTEN | L1069 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | cee11a0b0b2e | 624bf036d5aa/dec85c7c9393 |
| 244.E | ORIGIN_AS_WRITTEN | L1070 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | 31e8347c07a8 | d9a733ee07a3/56fd22ee9dca |
| 244.M | ORIGIN_AS_WRITTEN | L1071 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | a80a9b5432e9 | 6ed42454bf60/f950124dd2d6 |
| 245.FIRST | ORIGIN_AS_WRITTEN | L1072 | 2 / 0d1e9e578631:215ebbc6949e#L35-35 | 4f2341c0ed5d | 23175b76a5c2/b742fbed1423 |
| 245.D | ORIGIN_AS_WRITTEN | L1073 | 2 / 0d1e9e578631:215ebbc6949e#L35-35 | 5a8b44075867 | 32d25e07097c/33342b97f1c4 |
| 245.T | ORIGIN_AS_WRITTEN | L1074 | 2 / 0d1e9e578631:215ebbc6949e#L35-35 | babd73ae1ad1 | 6ed31f0f0190/e323ba54def9 |
| 245.E | ORIGIN_AS_WRITTEN | L1075 | 2 / 0d1e9e578631:215ebbc6949e#L35-35 | 8c75945b3f1d | d1d272255e79/b92eb574585a |
| 245.M | ORIGIN_AS_WRITTEN | L1076 | 2 / 0d1e9e578631:215ebbc6949e#L35-35 | 54096ef9b52d | 1f9d96c1ca03/2bd8a7b91b4a |
| 246.FIRST | ORIGIN_AS_WRITTEN | L1077 | 2 / 0d1e9e578631:215ebbc6949e#L35-35 | 5d404994e32d | 6cd864198c5e/97dec6ba3f44 |
| 246.D | ORIGIN_AS_WRITTEN | L1078 | 2 / 0d1e9e578631:215ebbc6949e#L35-35 | cb46e6d5ed06 | 2f9a07f79c38/904702f4c4e9 |
| 246.T | ORIGIN_AS_WRITTEN | L1079 | 2 / 0d1e9e578631:215ebbc6949e#L35-35 | 6518993eddb1 | ff6ca40bdb56/c0a086f47071 |
| 246.E | ORIGIN_AS_WRITTEN | L1080 | 2 / 0d1e9e578631:215ebbc6949e#L35-35 | 8b924e007476 | 03796ad40cbe/b3264c21a47e |
| 246.M | ORIGIN_AS_WRITTEN | L1081 | 2 / 0d1e9e578631:215ebbc6949e#L35-35 | 7b5894d33de8 | 12c2b3f84ecd/f7c93e55f73c |
| 247.FIRST | ORIGIN_AS_WRITTEN | L1082 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | 8bba99557d2e | e9893675ce0a/fcc8d95c9e56 |
| 247.D | ORIGIN_AS_WRITTEN | L1083 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | 700bdc76305a | 77fbb93acfe4/520c0422ac9f |
| 247.T | ORIGIN_AS_WRITTEN | L1084 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | 1c4c2e8666fa | 028776c511c6/fa9b200861d2 |
| 247.E | ORIGIN_AS_WRITTEN | L1085 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | a183fc878cfd | aca70389179a/9299b47f1d76 |
| 247.M | ORIGIN_AS_WRITTEN | L1086 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | 8e20e5066c06 | 1666af87aea7/1ceff0e34aa7 |
| 248.FIRST | ORIGIN_AS_WRITTEN | L1087 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | d62a5f38b33f | 9f8a28f7ba16/2dae75e09b69 |
| 248.D | ORIGIN_AS_WRITTEN | L1088 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | 1a203007b244 | 92a23d052c63/c7acab053d35 |
| 248.T | ORIGIN_AS_WRITTEN | L1089 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | 280694196897 | 09aa616c5a15/c297378e61e4 |
| 248.E | ORIGIN_AS_WRITTEN | L1090 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | ecf0bb7767c7 | faa75f4a2d60/4ec69e263a26 |
| 248.M | ORIGIN_AS_WRITTEN | L1091 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | ebcc6be81af7 | 71907e9d2e58/746431636729 |
| 249.FIRST | ORIGIN_AS_WRITTEN | L1092 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | 914873f3ca8d | 0c0d7abd86da/52fd43f6bbee |
| 249.D | ORIGIN_AS_WRITTEN | L1093 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | 41aeca1bd42e | 507566815b6c/ff926be0422d |
| 249.T | ORIGIN_AS_WRITTEN | L1094 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | 32a3fbe815aa | cdd8bbb99b12/04d66ff6ef67 |
| 249.E | ORIGIN_AS_WRITTEN | L1095 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | d35ef82dee6d | 8022a53a24ae/d51d3298116b |
| 249.M | ORIGIN_AS_WRITTEN | L1096 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | ec3bb84b6c9e | 73df1ff8b5b0/43d9fc95c6f0 |
| 250.FIRST | ORIGIN_AS_WRITTEN | L1097 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | ab5b09338f6d | 8b33e72f4f35/3b5b143199e6 |
| 250.D | ORIGIN_AS_WRITTEN | L1098 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | c0bc213f4a30 | 9f989561c28d/3d4191e2f666 |
| 250.T | ORIGIN_AS_WRITTEN | L1099 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | cec135cf03c6 | 51a728d523ef/22c1f5c8db70 |
| 250.E | ORIGIN_AS_WRITTEN | L1100 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | dca952fd63de | 267d2abab72d/4054849a40da |
| 250.M | ORIGIN_AS_WRITTEN | L1101 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | da9baf4cb0fd | a516b1422e99/6e1b8979fe40 |
| 251.FIRST | ORIGIN_AS_WRITTEN | L1102 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | 72cec7e325a7 | 065fde108cd2/3af433dfe562 |
| 251.D | ORIGIN_AS_WRITTEN | L1103 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | e27ef5a9154e | a3707fa5adac/37de43cdd66a |
| 251.T | ORIGIN_AS_WRITTEN | L1104 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | 4d4e057a18ca | 5e1d697b727b/01c4cd282408 |
| 251.E | ORIGIN_AS_WRITTEN | L1105 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | fb88920accd1 | 1ebfd155f58b/351c4849860e |
| 251.M | ORIGIN_AS_WRITTEN | L1106 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | fad96bb9e061 | d3542918811d/ab06dff81fc2 |
| 252.FIRST | ORIGIN_AS_WRITTEN | L1107 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | 07c2df52e39f | fd7a93b6ee82/f12b4bfde82c |
| 252.D | ORIGIN_AS_WRITTEN | L1108 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | e4e09d752a39 | d46fc2e10189/352486068de2 |
| 252.T | ORIGIN_AS_WRITTEN | L1109 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | 88e0690be99e | 910f9d88da48/d9cb733a488e |
| 252.E | ORIGIN_AS_WRITTEN | L1110 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | 96fc1c6d541e | a0d33d1b599b/b82436581ea0 |
| 252.M | ORIGIN_AS_WRITTEN | L1111 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | 74f501d69153 | de2f5373d88c/bf6a4acb9bfe |
| 253.FIRST | ORIGIN_AS_WRITTEN | L1112 | 2 / 0d1e9e578631:215ebbc6949e#L35-35 | ce02dbf936e7 | 4543f2dd241d/a695e97e3e82 |
| 253.D | ORIGIN_AS_WRITTEN | L1113 | 2 / 0d1e9e578631:215ebbc6949e#L35-35 | d6e406d46702 | 0b6184bd0b24/86e70bfb8faa |
| 253.T | ORIGIN_AS_WRITTEN | L1114 | 2 / 0d1e9e578631:215ebbc6949e#L35-35 | 4c2b9f44b6f9 | 10c77931342f/de77fa5547f2 |
| 253.E | ORIGIN_AS_WRITTEN | L1115 | 2 / 0d1e9e578631:215ebbc6949e#L35-35 | 2d77c3dd2731 | 1c7e03e17717/f87a35b0f507 |
| 253.M | ORIGIN_AS_WRITTEN | L1116 | 2 / 0d1e9e578631:215ebbc6949e#L35-35 | 0f7a2108589d | dbc49a7efde6/db1d7466c874 |
| 254.FIRST | ORIGIN_AS_WRITTEN | L1117 | 2 / 0d1e9e578631:215ebbc6949e#L35-35 | c58e398505fe | 86ca81b40c67/0bf5445839bd |
| 254.D | ORIGIN_AS_WRITTEN | L1118 | 2 / 0d1e9e578631:215ebbc6949e#L35-35 | aaa0f3e858d6 | 3f387426f1b0/cd79372e11fc |
| 254.T | ORIGIN_AS_WRITTEN | L1119 | 2 / 0d1e9e578631:215ebbc6949e#L35-35 | 66da3fb291fb | 44bd8faaa038/b34b8e5890bf |
| 254.E | ORIGIN_AS_WRITTEN | L1120 | 2 / 0d1e9e578631:215ebbc6949e#L35-35 | 346baa6b4170 | e2259744fbfc/dbdd9b2315d2 |
| 254.M | ORIGIN_AS_WRITTEN | L1121 | 2 / 0d1e9e578631:215ebbc6949e#L35-35 | 8efaba5e312e | 1a43ecf60030/a91aec57859e |
| 255.FIRST | ORIGIN_AS_WRITTEN | L1122 | 2 / 0d1e9e578631:215ebbc6949e#L35-35 | d8217009a686 | e2e9eed401b6/a5aca2044726 |
| 255.D | ORIGIN_AS_WRITTEN | L1123 | 2 / 0d1e9e578631:215ebbc6949e#L35-35 | aa10915989f8 | 9440663095c9/51d821ee8c82 |
| 255.T | ORIGIN_AS_WRITTEN | L1124 | 2 / 0d1e9e578631:215ebbc6949e#L35-35 | 9841853de5a2 | b86fd8785b7a/3105f5edcbc9 |
| 255.E | ORIGIN_AS_WRITTEN | L1125 | 2 / 0d1e9e578631:215ebbc6949e#L35-35 | 29aeed51b2b6 | 6a014aab8d7a/bd18eb4f2908 |
| 255.M | ORIGIN_AS_WRITTEN | L1126 | 2 / 0d1e9e578631:215ebbc6949e#L35-35 | a1d81de30e82 | 4d372e22cb35/22d38322832b |
| 256.FIRST | ORIGIN_AS_WRITTEN | L1127 | 2 / 0d1e9e578631:215ebbc6949e#L35-35 | 2d0c712d1c52 | fe22a93baac3/9fb0767f0c33 |
| 256.D | ORIGIN_AS_WRITTEN | L1128 | 2 / 0d1e9e578631:215ebbc6949e#L35-35 | 987d6a579219 | 1ecf509d7a7c/cb55b7486048 |
| 256.T | ORIGIN_AS_WRITTEN | L1129 | 2 / 0d1e9e578631:215ebbc6949e#L35-35 | 01c9a9b4d9f7 | 238d97d77acc/da3471d883dd |
| 256.E | ORIGIN_AS_WRITTEN | L1130 | 2 / 0d1e9e578631:215ebbc6949e#L35-35 | e63d6c337072 | a8b9215aa302/d773eb5f8ede |
| 256.M | ORIGIN_AS_WRITTEN | L1131 | 2 / 0d1e9e578631:215ebbc6949e#L35-35 | c82222324ffb | e0d3c71edc76/9cadef607cad |
| 257.FIRST | ORIGIN_AS_WRITTEN | L1132 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | 631e631714b8 | f1382c593256/368acef37071 |
| 257.D | ORIGIN_AS_WRITTEN | L1133 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | f8de96604071 | a75ae7a67f65/575c2abd9cc2 |
| 257.T | ORIGIN_AS_WRITTEN | L1134 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | 14febe88a2ca | fb82baf6e1f8/9bc5f8064767 |
| 257.E | ORIGIN_AS_WRITTEN | L1135 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | 79f8519df926 | 9d128cb60f86/de01e68395fd |
| 257.M | ORIGIN_AS_WRITTEN | L1136 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | 48cbdd5e056e | 11f13325a8b7/7270bf6e608e |
| 258.FIRST | ORIGIN_AS_WRITTEN | L1137 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | 47fae9545204 | 8726aec8549f/7373fda82aa0 |
| 258.D | ORIGIN_AS_WRITTEN | L1138 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | 9053ded354aa | 74a1c18ec87b/1e402e168c25 |
| 258.T | ORIGIN_AS_WRITTEN | L1139 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | 4043b0e82188 | 025c00392ea5/d80ee3e94a6a |
| 258.E | ORIGIN_AS_WRITTEN | L1140 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | 6205b088e25a | 7419c68dfff9/6c2f0f78a26f |
| 258.M | ORIGIN_AS_WRITTEN | L1141 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | be92b8432439 | b1b24d9658ef/1d66521e82e2 |
| 259.FIRST | ORIGIN_AS_WRITTEN | L1142 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | 2aaad9bdf5a4 | 6a507e99b013/6b746f00c01e |
| 259.D | ORIGIN_AS_WRITTEN | L1143 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | 8a41f95e4782 | e6c60c00db44/2f0143c80585 |
| 259.T | ORIGIN_AS_WRITTEN | L1144 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | 2d79bebb7274 | 1fa3a5a7b5e2/b19eb758ee21 |
| 259.E | ORIGIN_AS_WRITTEN | L1145 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | 76af42385503 | 27b5ef7fed01/84620df9831e |
| 259.M | ORIGIN_AS_WRITTEN | L1146 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | 69af98ec9288 | e1ac400e5c12/05bb99344571 |
| 260.FIRST | ORIGIN_AS_WRITTEN | L1147 | 3 / 0d1e9e578631:215ebbc6949e#L35-35 | 6f32b8d80200 | 186cb463ea42/5ed72f26d03c |
| 260.D | ORIGIN_AS_WRITTEN | L1148 | 3 / 0d1e9e578631:215ebbc6949e#L35-35 | d1f8b80e2a2e | 0824fade40a7/c7d73baedee4 |
| 260.T | ORIGIN_AS_WRITTEN | L1149 | 3 / 0d1e9e578631:215ebbc6949e#L35-35 | 77d8d370b632 | c358541fc8eb/456af0c03d61 |
| 260.E | ORIGIN_AS_WRITTEN | L1150 | 3 / 0d1e9e578631:215ebbc6949e#L35-35 | b0854d3d322f | b4c1c953e270/2a51d21f4f33 |
| 260.M | ORIGIN_AS_WRITTEN | L1151 | 3 / 0d1e9e578631:215ebbc6949e#L35-35 | 34c5256ce7f9 | d8792d58b3b0/51574dc64787 |
| 261.FIRST | ORIGIN_AS_WRITTEN | L1152 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | 2e72a02dce8c | d06e343f576f/ca4cdbafc1ea |
| 261.D | ORIGIN_AS_WRITTEN | L1153 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | f2b7b1adb436 | 027f0155ea1c/0f026bf8a155 |
| 261.T | ORIGIN_AS_WRITTEN | L1154 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | 84a228231dcf | cd30de4006a0/bcf711120c35 |
| 261.E | ORIGIN_AS_WRITTEN | L1155 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | 5a8572a50cee | 85b4a593a4eb/caeb04a06cbb |
| 261.M | ORIGIN_AS_WRITTEN | L1156 | 4 / 0d1e9e578631:215ebbc6949e#L35-35 | db72a34f7167 | ee18558ecbaa/f7d703dfe6ee |
| 262.FIRST | ORIGIN_AS_WRITTEN | L1157 | 5 / 9c2161d386f5:1190fa5f7a75#L4633-4633 | e9024df2d4f5 | c7eb6222d46c/088849242698 |
| 262.D | ORIGIN_AS_WRITTEN | L1158 | 5 / 9c2161d386f5:1190fa5f7a75#L4634-4634 | 8290ce67d229 | 4596075eea3c/9b0ee5571550 |
| 262.T | ORIGIN_AS_WRITTEN | L1159 | 5 / 9c2161d386f5:1190fa5f7a75#L4635-4635 | 7990f7abc542 | 26db5f4902bb/a9fc37a99a53 |
| 262.E | ORIGIN_AS_WRITTEN | L1160 | 5 / 9c2161d386f5:1190fa5f7a75#L4636-4636 | fc91ff22465e | 198ecbf520dc/7b6147ffdb9b |
| 262.M | ORIGIN_AS_WRITTEN | L1161 | 4 / 9c2161d386f5:1190fa5f7a75#L4641-4641 | 548cce16dd54 | 55d67fdac5ce/7a0a686c5a1c |
| 263.FIRST | ORIGIN_AS_WRITTEN | L1162 | 4 / d8fa3dc37ac5:8820fae01dda#L597-597 | 03d3b030c96c | 4c2a3b6b1e26/e3511b762ac7 |
| 263.D | ORIGIN_AS_WRITTEN | L1163 | 4 / d8fa3dc37ac5:8820fae01dda#L598-598 | 10e553ee9c88 | e9be2ccd1f49/886609de2b81 |
| 263.T | ORIGIN_AS_WRITTEN | L1164 | 4 / d8fa3dc37ac5:8820fae01dda#L599-599 | c19208ba26b1 | 187b4752681c/701ccff8a413 |
| 263.E | ORIGIN_AS_WRITTEN | L1165 | 4 / d8fa3dc37ac5:8820fae01dda#L600-600 | 208927172aff | 2f4ecba2436e/08ca1368e2b5 |
| 263.M | ORIGIN_AS_WRITTEN | L1166 | 4 / d8fa3dc37ac5:8820fae01dda#L601-601 | 042944898469 | eda6c8070336/d3ccdf77977d |
| 264.D | ORIGIN_AS_WRITTEN | L1167 | 2 / 6a02edaf7832:73975f5f4d05#L112-112 | 93bc10c16387 | e2d72af1d8ba/5db710c3e158 |
| 264.T | ORIGIN_AS_WRITTEN | L1168 | 2 / 6a02edaf7832:73975f5f4d05#L112-112 | 74452a32e96b | 400dae274a81/227ea408825d |
| 264.E | ORIGIN_AS_WRITTEN | L1169 | 2 / 6a02edaf7832:73975f5f4d05#L112-112 | 351df0b738e0 | 05c714dfee42/4f85e1526bfc |
| 264.M | ORIGIN_AS_WRITTEN | L1170 | 2 / 6a02edaf7832:73975f5f4d05#L112-112 | 29258604f95f | a58d755ee586/5de556643e02 |
| 265.D | ORIGIN_AS_WRITTEN | L1171 | 4 / c5c307125ad0:ffbad8737286#L8-8 | 86598018ea54 | fcd5a1668ff3/bea0d47c2b65 |
| 265.T | ORIGIN_AS_WRITTEN | L1172 | 4 / c5c307125ad0:ffbad8737286#L8-8 | 94df7e3b978e | 2acb05cba539/b58a56b0c0e1 |
| 265.E | ORIGIN_AS_WRITTEN | L1173 | 4 / c5c307125ad0:ffbad8737286#L8-8 | f5db2d4829ca | 1501d431989f/3d327e7833be |
| 265.M | ORIGIN_AS_WRITTEN | L1174 | 4 / c5c307125ad0:ffbad8737286#L8-8 | f43125f831e3 | c41278e90a7e/52605735fd2f |
| 266.D | ORIGIN_AS_WRITTEN | L1175 | 1 / 21354341682b:e92df4e88d65#L96-96 | 759f471f1c2a | 0056c99548b7/d85f53149532 |
| 266.T | ORIGIN_AS_WRITTEN | L1176 | 1 / 21354341682b:e92df4e88d65#L97-97 | 05e4b56bc4d1 | 401637346774/a608af74e4e0 |
| 266.E | ORIGIN_AS_WRITTEN | L1177 | 1 / 21354341682b:e92df4e88d65#L98-98 | f2f644146485 | 6afc88c0bb9d/2d4910a61d9b |
| 266.M | ORIGIN_AS_WRITTEN | L1178 | 2 / 21354341682b:e92df4e88d65#L107-226 | 1c036dbb1516 | 23c6e1865884/d2004e5ea36e |
| 267.A | ORIGIN_AS_WRITTEN | L1179 | 1 / 56dcebd6e3ef:ab4a79e470c6#L147-147 | 2d831165e6a6 | 73098885a1b9/89f8fac2e338 |
| 267.B | ORIGIN_AS_WRITTEN | L1180 | 1 / 56dcebd6e3ef:ab4a79e470c6#L148-148 | ac351937dedb | 2b85f6677c3b/c7ea89057eea |
| 267.COMPARE | ORIGIN_AS_WRITTEN | L1181 | 1 / 56dcebd6e3ef:ab4a79e470c6#L149-149 | 157a7b34bbf0 | b613c958cc2a/097895c962ad |
| 267.D | ORIGIN_AS_WRITTEN | L1182 | 1 / 56dcebd6e3ef:ab4a79e470c6#L150-150 | adc7c737345d | 412b5ccacace/d0fa2ca3d94c |
| 267.T | ORIGIN_AS_WRITTEN | L1183 | 1 / 56dcebd6e3ef:ab4a79e470c6#L151-151 | 3a70d139bcf3 | 4d6bc492bd5c/bb41eece4697 |
| 267.E | ORIGIN_AS_WRITTEN | L1184 | 1 / 56dcebd6e3ef:ab4a79e470c6#L152-152 | 6f9ef6002514 | a841c5daa35b/25a82a85f7ac |
| 267.M | ORIGIN_AS_WRITTEN | L1185 | 1 / 56dcebd6e3ef:ab4a79e470c6#L153-153 | 015162a510e1 | 50c17c5dbde6/be035b5785a5 |
| 267.M_FINAL | ORIGIN_AS_WRITTEN | L1186 | 1 / 56dcebd6e3ef:ab4a79e470c6#L154-154 | 9c709aa2a8fd | 7d35f4d2f6f2/d194c66a48c1 |
| 268.A | ORIGIN_AS_WRITTEN | L1187 | 1 / 54b869d0e361:174072d45d96#L263-263 | 5ce422257849 | 982b279103f7/bdb9fe1d2cbb |
| 268.B | ORIGIN_AS_WRITTEN | L1188 | 1 / 54b869d0e361:174072d45d96#L264-264 | 9dc1c4d31dfd | 8c60b6ea043d/27de39f58b04 |
| 268.COMPARE | ORIGIN_AS_WRITTEN | L1189 | 1 / 54b869d0e361:174072d45d96#L265-265 | 174d0b2e60ee | 77ace1f36b4d/4d57b93eb107 |
| 268.D | ORIGIN_AS_WRITTEN | L1190 | 1 / 54b869d0e361:174072d45d96#L266-266 | 6f983073298c | 739501ba78ae/cf3e0faf0d71 |
| 268.T | ORIGIN_AS_WRITTEN | L1191 | 1 / 54b869d0e361:174072d45d96#L267-267 | c4f050ae5586 | 0a2de4c2b4d6/c4e51fbeee57 |
| 268.E | ORIGIN_AS_WRITTEN | L1192 | 1 / 54b869d0e361:174072d45d96#L268-268 | f944fbe53c0c | 29fd657f17d4/3085edbf900a |
| 268.M | ORIGIN_AS_WRITTEN | L1193 | 1 / 54b869d0e361:174072d45d96#L269-269 | 77f0aed9834e | 7a0ee8812eeb/ccfc1f4a76fb |
| 268.M_FINAL | ORIGIN_AS_WRITTEN | L1194 | 1 / 54b869d0e361:174072d45d96#L270-270 | 5ba66dbef646 | 5b2500cda510/e5eb2d1135b5 |

## 正文签与执行边界

正文签前另开固定六件、两侧的指定样全部原叶/格/实边、48 个 E 配对行及逐项历史证物。来源原返 538/539/2027-01-01T12:44:28.092Z/e599a7155c8a，双签 6c4796a084f8/27b4f1d7f285，上海 2027-01-01T20:44:45.371866+08:00。

正文最近 P13 为 539/540，UTC 2027-01-01T12:44:28.093Z，含尾短签 d07b2e9065d9，容量 258400，当次 142157/140856/0/43/0/142200，累计 8148804/7767239/0/35167/5080/8183971。单次输入峰值为 187/188，UTC 2027-01-01T12:30:29.123Z，含尾短签 dff15294f415，容量 258400，当次 245319/239855/0/88/0/245407，累计 3470791/3224901/0/4589/935/3475380。六数依次是输入、缓存命中、缓存写入、输出、其中推理、总量。

P1 六件扫公开边界；P2/P6 逐槽核定义体与逐字原引；P3/P4 复开三版源件和发布回执；P5/P7/P10 固定文字与普通整数独算。P8 保留原期并逐员复核；P11 实读与逐段原返已列；P12 限本阶段来源与数值，P13 留本席观测。完整本机 P9 和项目运行均为 NOT_RUN。第 271 批执行待 Owner 另令。

## 终审具名冻结

MYOS2-LEAD-002-CODEX-REVIEW-270 于上海 2027-01-01T20:49:10.073534+08:00 另开已签正文、六件、双方 G04、作者停笔、269.M_FINAL、历史逐项证物和本期指定样。A/B/E 实物 141/172/48 窗，双侧合计 96 格、80 有值、16 空、80 次展示、61/76 条边，样本短签 fdf60dc21063。正文冻结 137319 字节，短签 c092d70a0a30。终审原返 632/633/2027-01-01T12:49:07.104Z/23a06d927300，终审规范签/含尾签件 881e161de704/df1a1114e58a。

最近 P13 633/634/2027-01-01T12:49:07.104Z/7f2f81986090，容量 258400，当次 158691/158156/0/56/0/158747，累计 10114915/9716727/0/47480/6316/10162395。单次输入峰值 P13 187/188/2027-01-01T12:30:29.123Z/dff15294f415，容量 258400，当次 245319/239855/0/88/0/245407，累计 3470791/3224901/0/4589/935/3475380。

技术 PASS_BOUNDED_SOURCE_MODEL，正式 RETURN_DOCUMENTATION。新开 R270-01、R270-02、R270-03；继承 R255-02、R258-03、R262-03、R265-01、R265-02，裁后 205/8/113/326。D00-270 OPEN。完整本机 P9 与项目运行均为 NOT_RUN。
